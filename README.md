# Self-Healing MariaDB Galera Cluster Lab

A hands-on lab building a highly available MariaDB Galera cluster from scratch, fronted by ProxySQL for automatic failover, with chaos testing to validate the setup. Built on Podman (Docker-CLI compatible) on a personal Linux workstation.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Environment](#environment)
3. [Step 1 — Standalone MariaDB Node](#step-1--standalone-mariadb-node)
4. [Step 2 — 3-Node Galera Cluster](#step-2--3-node-galera-cluster)
5. [Step 3 — ProxySQL Front-End](#step-3--proxysql-front-end)
6. [Step 4 — Chaos Testing](#step-4--chaos-testing)
7. [Issues Encountered — Summary](#issues-encountered--summary)
8. [Key Takeaways](#key-takeaways)
9. [Next Steps](#next-steps)

## Architecture Overview

```
                        ┌─────────────┐
              App  ───► │  ProxySQL   │  (ports 6032 admin / 6033 client)
                        └──────┬──────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
        ┌──────────┐    ┌──────────┐    ┌──────────┐
        │ galera1  │◄──►│ galera2  │◄──►│ galera3  │
        └──────────┘    └──────────┘    └──────────┘
              Galera Cluster (multi-master, synchronous replication)
              network: galera-net (Podman user-defined bridge)
```

ProxySQL sits between the application and the cluster, routing writes to a single designated node (to avoid Galera certification conflicts) and distributing reads across all healthy nodes, while continuously health-checking every node via `wsrep_*` status variables.

## Environment

| Item | Detail |
|---|---|
| Host OS | Pop!_OS 22.04 |
| Runtime | Podman 3.4.4 (with Docker CLI emulation via `podman-docker`) |
| Database image | `mariadb:lts` (official image, Ubuntu Noble base) |
| Proxy image | `proxysql/proxysql` (official image) |

**Note**: on this machine, the `docker` command is actually Podman emulating the Docker CLI. Behavior is largely identical, with a few rootless-Podman-specific quirks documented below.

## Step 1 — Standalone MariaDB Node

**Goal**: validate the full container chain (pull → run → persistent volume) before introducing cluster complexity.

```bash
docker run --detach --name DBA1 \
  -v db1:/var/lib/mysql \
  --env MARIADB_ROOT_PASSWORD=<your_root_password> \
  mariadb:lts
```

| Option | Role |
|---|---|
| `--detach` | Runs the container in the background |
| `--name DBA1` | Human-readable container name |
| `-v db1:/var/lib/mysql` | Named volume mounted at MariaDB's data directory — makes data survive container removal |
| `--env MARIADB_ROOT_PASSWORD=<your_root_password>` | Sets the root password on first startup (lab-only password, never for production) |
| `mariadb:lts` | Official image; must always come after all flags |

**Verification**:
```bash
docker ps
```
A `STATUS: Up ...` (not `Exited`) confirms `mariadbd` started without crashing.

## Step 2 — 3-Node Galera Cluster

### 2.1 Dedicated network

On Docker/Podman's default bridge network, containers can only reach each other by IP — not by name. A user-defined network runs an embedded DNS server so containers can resolve each other by their `--name`, which lets the Galera config reference nodes like `gcomm://galera1,galera2,galera3` instead of hardcoded IPs.

```bash
docker network create galera-net
```

### 2.2 Galera configuration files

Galera (wsrep) support is built into the standard MariaDB binary but stays disabled until explicitly configured via a `.cnf` file mounted at `/etc/mysql/conf.d/`.

```bash
mkdir -p ~/galera-lab/node1 ~/galera-lab/node2 ~/galera-lab/node3
```

```bash
cat > ~/galera-lab/node1/galera.cnf << 'EOF'
[mariadb]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_address=gcomm://galera1,galera2,galera3
wsrep_cluster_name=galera-lab
wsrep_node_name=galera1
wsrep_node_address=galera1
binlog_format=ROW
default_storage_engine=InnoDB
EOF
```

Same structure for `node2.cnf` / `node3.cnf` — only `wsrep_node_name` and `wsrep_node_address` change.

| Variable | Role |
|---|---|
| `wsrep_on` | Master switch — `ON` enables Galera |
| `wsrep_provider` | Path to the Galera replication library |
| `wsrep_cluster_address` | `gcomm://` list of cluster members, resolved by name |
| `wsrep_cluster_name` | Arbitrary cluster identifier, prevents cross-cluster mixups |
| `binlog_format` | Must be `ROW` — Galera doesn't support statement-based replication |
| `default_storage_engine` | Must be `InnoDB` — the only engine Galera supports |

### 2.3 Bootstrap and join

Exactly **one** node bootstraps a new cluster (`--wsrep-new-cluster`, used only once, ever); the others join an existing one.

```bash
# Node 1 — bootstrap
docker run -d --name galera1 --network galera-net \
  -v ~/galera-lab/node1/galera.cnf:/etc/mysql/conf.d/galera.cnf \
  -v galera1-data:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=<your_root_password> \
  mariadb:lts --wsrep-new-cluster
```

```bash
# Nodes 2 & 3 — join (no --wsrep-new-cluster)
docker run -d --name galera2 --network galera-net \
  -v ~/galera-lab/node2/galera.cnf:/etc/mysql/conf.d/galera.cnf \
  -v galera2-data:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=<your_root_password> \
  mariadb:lts

docker run -d --name galera3 --network galera-net \
  -v ~/galera-lab/node3/galera.cnf:/etc/mysql/conf.d/galera.cnf \
  -v galera3-data:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=<your_root_password> \
  mariadb:lts
```

Joining nodes receive a full **SST (State Snapshot Transfer)** from a donor node (`Member X requested state transfer ... Selected donor`), since they start out empty.

### 2.4 Verification

```bash
docker exec -it galera1 mariadb -uroot -p<your_root_password> -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```
```
+--------------------+-------+
| Variable_name      | Value |
+--------------------+-------+
| wsrep_cluster_size | 3     |
+--------------------+-------+
```

## Step 3 — ProxySQL Front-End

### 3.1 Why a proxy

Without a proxy, the application itself would need failover logic ("if galera1 doesn't respond, retry galera2"). ProxySQL acts as a single entry point, presenting itself as a normal MySQL server while transparently routing to whichever Galera node is actually healthy.

ProxySQL exposes two distinct interfaces:
- **Port 6032 — Admin**: where the operator configures backends, hostgroups, routing rules.
- **Port 6033 — MySQL/client**: where the application actually sends queries.

### 3.2 Launch

```bash
docker run -d --name proxysql --network galera-net \
  -p 6032:6032 -p 6033:6033 \
  -v ~/galera-lab/proxysql.cnf:/etc/proxysql.cnf \
  proxysql/proxysql
```

A custom `proxysql.cnf` is needed because **the default `admin` user can only connect from inside the same container** (a deliberate ProxySQL security restriction), and the image ships with no SQL client at all. The fix is a secondary remote-capable admin user, defined at startup:

```bash
cat > ~/galera-lab/proxysql.cnf << 'EOF'
datadir="/var/lib/proxysql"

admin_variables=
{
    admin_credentials="admin:admin;radmin:<your_radmin_password>"
    mysql_ifaces="0.0.0.0:6032"
}

mysql_variables=
{
    interfaces="0.0.0.0:6033"
}
EOF
```

Connecting from another container (e.g. `galera1`, which already has the `mariadb` client):
```bash
docker exec -it galera1 mariadb -h proxysql -P 6032 -u radmin -p<your_radmin_password> --disable-ssl-verify-server-cert
```

The `--disable-ssl-verify-server-cert` flag is needed because recent MariaDB clients verify TLS certificates by default, and ProxySQL's self-signed cert isn't trusted by any CA — fine to disable for an internal lab network, never for production over an untrusted network.

### 3.3 Monitor user

ProxySQL needs a MySQL account on the cluster itself to continuously check node health (`wsrep_*` variables). Created once, on any node — Galera replicates it everywhere:

```bash
docker exec -it galera1 mariadb -uroot -p<your_root_password> -e "CREATE USER 'proxysql_monitor'@'%' IDENTIFIED BY '<your_monitor_password>'; GRANT USAGE, REPLICATION CLIENT ON *.* TO 'proxysql_monitor'@'%';"
```

```sql
UPDATE global_variables SET variable_value='proxysql_monitor' WHERE variable_name='mysql-monitor_username';
UPDATE global_variables SET variable_value='<your_monitor_password>' WHERE variable_name='mysql-monitor_password';
LOAD MYSQL VARIABLES TO RUNTIME;
SAVE MYSQL VARIABLES TO DISK;
```

### 3.4 Galera-aware hostgroups

```sql
INSERT INTO mysql_galera_hostgroups (writer_hostgroup, backup_writer_hostgroup, reader_hostgroup, offline_hostgroup, active, max_writers, writer_is_also_reader, max_transactions_behind)
VALUES (10, 20, 30, 9999, 1, 1, 1, 10);

INSERT INTO mysql_servers (hostgroup_id, hostname, port) VALUES
(10, 'galera1', 3306),
(10, 'galera2', 3306),
(10, 'galera3', 3306);

LOAD MYSQL SERVERS TO RUNTIME;
SAVE MYSQL SERVERS TO DISK;
```

`max_writers=1` means only one node accepts writes at a time, avoiding Galera certification conflicts on concurrent writes to the same rows. ProxySQL dynamically classifies every node into writer (10), backup writer (20), or reader (30) based on real-time health checks — no manual designation needed.

### 3.5 Application user and read/write split

```bash
docker exec -it galera1 mariadb -uroot -p<your_root_password> -e "CREATE USER 'appuser'@'%' IDENTIFIED BY '<your_app_password>'; GRANT ALL PRIVILEGES ON *.* TO 'appuser'@'%';"
```
```sql
INSERT INTO mysql_users (username, password, default_hostgroup) VALUES ('appuser', '<your_app_password>', 10);
LOAD MYSQL USERS TO RUNTIME;
SAVE MYSQL USERS TO DISK;
```

Without a routing rule, every query from `appuser` goes to the writer hostgroup (10) by default — including `SELECT`s, defeating the purpose of read distribution. A query rule fixes this:

```sql
INSERT INTO mysql_query_rules (rule_id, active, match_digest, destination_hostgroup, apply)
VALUES (1, 1, '^SELECT', 30, 1);
LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL QUERY RULES TO DISK;
```

**Verification** — repeated `SELECT @@hostname` through the client port returns different container IDs, confirming reads are load-balanced across all 3 nodes:
```bash
docker exec -it galera1 mariadb -h proxysql -P 6033 -u appuser -p<your_app_password> --disable-ssl-verify-server-cert -e "SELECT @@hostname;"
```

## Step 4 — Chaos Testing

**Goal**: verify the application experiences zero downtime when the active writer node fails.

### 4.1 Baseline

```bash
docker exec -it galera1 mariadb -h proxysql -P 6032 -u radmin -p<your_radmin_password> --disable-ssl-verify-server-cert -e "SELECT hostgroup_id, hostname, status FROM runtime_mysql_servers WHERE hostgroup_id=10;"
```
Confirms which node currently holds the writer role.

### 4.2 Continuous load while killing the writer

```bash
for i in $(seq 1 30); do
  docker exec galera1 mariadb -h proxysql -P 6033 -u appuser -p<your_app_password> --disable-ssl-verify-server-cert -e "SELECT NOW();" 2>&1
  sleep 1
done
```

While this loop runs, the active writer is stopped (simulating a real failure — `stop`, not `rm`, keeps the container and its volume intact for a later restart):
```bash
docker stop galera3
```

**Result**: all 30 queries succeeded — zero failed requests, even though the writer was killed mid-test.

### 4.3 Verification

```bash
docker exec -it galera1 mariadb -h proxysql -P 6032 -u radmin -p<your_radmin_password> --disable-ssl-verify-server-cert -e "SELECT hostgroup_id, hostname, status FROM runtime_mysql_servers WHERE hostgroup_id IN (10,20,30);"
docker ps -a --filter name=galera
```

`galera3` shows `Exited (0)` at the OS level; ProxySQL automatically promoted `galera2` to the writer role (hostgroup 10), with `galera1` still in standby (hostgroup 20) ready to take over if needed.

### 4.4 Recovery behavior

```bash
docker start galera3
```

After resynchronizing via SST, `galera3` rejoins as reader/backup-writer. Once healthy again, ProxySQL's **deterministic node selection** (`ORDER BY weight DESC, hostname DESC, port DESC`) re-promotes `galera3` back to writer, demoting `galera2` — even though `galera2` had been working fine as a stand-in writer. This is documented, intentional ProxySQL behavior, not a bug: the same node is always preferred once it's healthy again, for predictable, consistent failover transitions.

## Issues Encountered — Summary

| Issue | Cause | Fix |
|---|---|---|
| `short-name "mariadb:lts" did not resolve` | Podman requires explicit unqualified-search registry config (unlike Docker) | `unqualified-search-registries = ["docker.io"]` in `~/.config/containers/registries.conf` |
| `CNI config file ... does not support config version "1.0.0"` | Known Podman 3.4.4 / Ubuntu 22.04 bug — generated configs use CNI 1.0.0, installed plugins only support 0.4.0 | `sed` the `cniVersion` field in the generated `.conflist` to `0.4.0` |
| `exec: "mysql": executable file not found` | Recent MariaDB images renamed the CLI client from `mysql` to `mariadb` | Use `mariadb` instead of `mysql` |
| `User 'admin' can only connect locally` | ProxySQL's default admin user is restricted to local connections by design | Define a secondary remote-capable user via `admin_credentials` in a mounted `proxysql.cnf` |
| `TLS/SSL error: Certificate verification failure` | Recent MariaDB clients verify TLS certs by default; ProxySQL's self-signed cert isn't CA-trusted | `--disable-ssl-verify-server-cert` (lab-only; never bypass cert checks over untrusted networks) |
| All reads hitting the same node | New ProxySQL users default to the writer hostgroup for every query unless told otherwise | Add a `mysql_query_rules` entry routing `^SELECT` to the reader hostgroup |

## Key Takeaways

- Galera/wsrep is built into stock MariaDB but stays inert without explicit `.cnf` configuration — it's not a separate package to install.
- Container name resolution requires a user-defined network; the default bridge network only supports IP-based addressing.
- ProxySQL's native Galera support (`mysql_galera_hostgroups`) removes the need for external health-check scripts that older Galera+ProxySQL setups relied on.
- `SHUNNED` in ProxySQL doesn't mean "down" — it can simply mean "capable, but excluded by a configured policy" (e.g. `max_writers`).
- A working chaos test (zero failed queries across a real node failure) is far more convincing evidence of HA than describing the architecture on paper.

## Next Steps

- Automate the full setup with a `docker-compose.yml` / Podman Compose file for one-command reproducibility.
- Add a second ProxySQL instance for proxy-level redundancy (single ProxySQL is itself a single point of failure).
- Script the chaos test (random node kill + automated pass/fail reporting) for repeatable validation.
