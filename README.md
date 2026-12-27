# FireFlo releases

Built release artefacts for the FireFlo SMS Gateway, kept so that any version
ever handed to a customer can be recovered byte for byte and identified later.

FireFlo is commercial software, licensed per deployment, created and maintained
by [Remotiq](https://fireflo.au). Downloading a build from here grants no
licence to run it — see `LICENSE` inside the tarball. An unlicensed install
starts and carries traffic, but stops adopting configuration changes.

**New host?** Go straight to
[Install on a blank server](#install-on-a-blank-server) — every command from an
empty box to a running gateway, in order. **Want a durable queue?**
[Install and configure Kafka](#install-and-configure-kafka) — one command, on a
new box or one already running.

## Current

| | |
|---|---|
| **Version** | 0.23.1, with control panel 0.23.1.1. Control panel 0.23.1.1 prints the purge commands with their full path, as code with a copy button (see [the 0.23.1.1 notes](#0231-with-control-panel-02311)); a gateway already on 0.23.1 only needs the control panel updated. In 0.23.1: the call record purge previews what it will delete, runs in the background and can be followed and stopped; every move, summary and purge is logged to a file; new `fireflo cdr report`, `cdr days` and `usage check`; a database size warning; and the time the router waits for the queue server is measured and shown on the Connectivity monitor (see [the 0.23.1 notes](#0231-with-control-panel-02310)). Schema 1.143.0. |
| **File** | `fireflo-0.23.1-linux-x86_64.tar.gz` |
| **SHA-256** | `b928245826de062d0b3f959f9a58e78dc5b37f8e422cc9f2f5a077019503b4af` |
| **Built** | 2026-12-27, from gateway commit `5da2b6dd` (tag `v0.23.1`); re-cut 2026-12-28 with control panel `v0.23.1.1` (the gateway binary is unchanged), see [the 0.23.1.1 notes](#0231-with-control-panel-02311) and [the 0.23.1 notes](#0231-with-control-panel-02310) |
| **Control panel** | 0.23.1.1, included at `panel/`, from commit `4141695` (tag `v0.23.1.1`) |
| **SMPPSim** | included at `smppsim/` — third-party test SMSC, GPL-2, its licence and source beside it; installed only with `--with-smppsim` |
| **REST panel** | not included — unchanged at 0.11.0.0, see [the 0.11.3 notes](#earlier-builds) |
| **Platform** | linux-x86_64 — a native image, it will not run on another architecture |
| **ARM (aarch64)** | `fireflo-0.23.1-linux-jvm.tar.gz`, SHA-256 `5cd6aef832f6d5d3614ee14f626cab19d60b02d5f2fdea43e5eaed584a8b6aca`, checksummed in `SHA256SUMS-jvm` — the same release with the Java build of the gateway. Needs Java 25 installed first; see [ARM servers](#arm-servers-the-java-build) |



Verify before installing. The checksum proves the download is intact; the
signature proves it came from us:

```
gpg --import SIGNING-KEY.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

**Check the key fingerprint rather than trusting the file beside the tarball.**
A signing key published in the same place as the thing it signs is only worth
as much as that place — anyone who could replace the tarball could replace the
key. `gpg --verify` must name:

```
3A9B 256F DE50 75CA 5F76  ADAF 42D7 A01A ED0D 03BA
FireFlo Releases <anshusah@hotmail.com>
```

If it names any other fingerprint, stop and ask us before installing.

0.9.0 is the first signed release. Builds before it carry a checksum only.

## ARM servers: the Java build

The native gateway is compiled for x86-64; on an ARM server it fails at once with
`Exec format error`. `fireflo-0.23.1-linux-jvm.tar.gz` is the same release —
control panel, SMPPSim, scripts — with the **Java build** of the gateway in
`gateway/`, which runs on any 64-bit Linux.

**Install Java 25 before anything else.** The installer's own checks already run
the gateway's commands, so Java must be there before `fireflo-install check`:

```
sudo mkdir -p /etc/apt/keyrings
wget -qO- https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo tee /etc/apt/keyrings/adoptium.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/adoptium.asc] https://packages.adoptium.net/artifactory/deb $(. /etc/os-release; echo $VERSION_CODENAME) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt-get update && sudo apt-get install -y temurin-25-jdk
```

That is for Ubuntu and Debian. On a RHEL-family host, or on either if you would
rather not type it, `sudo ./setup.sh --with-java` adds the same Temurin 25 from
Adoptium's own apt or rpm repository.

Then verify it the same way, against its own checksum file:

```
gpg --verify SHA256SUMS-jvm.asc SHA256SUMS-jvm
sha256sum -c SHA256SUMS-jvm
tar xzf fireflo-0.23.1-linux-jvm.tar.gz && cd fireflo-0.23.1-linux-jvm
```

and follow [Install on a blank server](#install-on-a-blank-server) from step 3
with every command unchanged: `--from ./gateway` finds the Java build, and the
unit runs it with `java -jar`. Expect a start of a few seconds rather than a
fraction of one, and 1–2 GB more memory than the native build. Only the optional
Brotli response compression is x86-only; on ARM responses fall back to gzip.

## Install on a blank server

The whole sequence, in order, for a host with nothing on it. Each step points at
the section or the page that explains it in full; this exists so it can be
followed top to bottom without deciding what to read next.

Roughly twenty minutes, most of it waiting for the package manager. The commands
below are for one box carrying everything — the right shape for most
deployments; splitting it across hosts is
[Multi-host and clustering](#multi-host-and-clustering).

### Before you begin

Three of these decide whether the rest works, so they are worth reading rather
than discovering at step three.

| | Requirement |
|---|---|
| **Architecture** | **linux-x86_64** for the native release. On ARM (aarch64, e.g. AWS Graviton) use the Java build instead — see [ARM servers](#arm-servers-the-java-build) |
| **Operating system** | Ubuntu or Debian (`apt`), or RHEL-family 9 or newer — RHEL 9, CentOS Stream 9, Rocky Linux 9, AlmaLinux 9 (`dnf`). `setup.sh` refuses anything else, naming what `/etc/os-release` said |
| **Release** | Ubuntu focal, jammy, noble, plucky — Debian bullseye, bookworm, trixie — on RHEL-family hosts, 9 and newer |
| **PostgreSQL** | **14 or newer** |
| **Root** | Every step except `check` is run with `sudo` |

**Debian bullseye ships PostgreSQL 13 and is refused.** Add the
[PGDG repository](https://www.postgresql.org/download/linux/debian/) and upgrade
deliberately first. The refusal is on purpose: below 14 the schema migrations
fail partway, leaving a half-migrated database rather than a clean error.

**No Java is needed at any point.** The gateway carries its own runtime, and so
do the operator commands — `fireflo db migrate`, `fireflo license activate` and
the rest all run from the same executable. A JDK is only for building from
source. The optional SMPPSim test SMSC is the one exception: choosing it adds
the distribution's Java runtime, for SMPPSim alone.

**No RAM or CPU minimum is published.** Anything that comfortably runs
PostgreSQL is enough to install and evaluate; sizing for sustained high-rate
traffic depends on your message mix.

**Have your licence key to hand**, though not having it does not block the
install. An unlicensed gateway starts and carries traffic; what a missing
licence stops is picking up configuration changes.

### 1. Put the release on the host

```
scp fireflo-0.23.1-linux-x86_64.tar.gz SHA256SUMS SHA256SUMS.asc SIGNING-KEY.asc setup.sh root@newhost:/root/
```

### 2. Verify it before anything else

```
gpg --import SIGNING-KEY.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

**Read the fingerprint, not just "Good signature"** — it must be the one under
[Current](#current) above. The checksum only proves the file arrived whole;
anyone able to replace the tarball can replace the checksum beside it.

### 3. Prepare the host

```
sudo ./setup.sh --dry-run
sudo ./setup.sh
```

PostgreSQL, a single-node Redpanda broker on loopback, and Node 22 — the
default `--role all`. See [Preparing a host](#preparing-a-host) below for the
roles, the broker choice and what it deliberately leaves to you.

### 4. Create the database and role

Nothing does this for you. Installing a package is impersonal and reversible;
minting a credential is neither.

```
sudo -u postgres createuser --pwprompt fireflo
sudo -u postgres createdb --owner=fireflo fireflo
```

The broker gets no user either. On one box it listens on loopback only, so it
needs none; on a broker host of its own, firewall 9092 to the gateway subnet
before anything else (the summary `setup.sh` prints has the lines).

### 5. Unpack

```
tar xzf fireflo-0.23.1-linux-x86_64.tar.gz
cd fireflo-0.23.1-linux-x86_64
```

Read `MANIFEST`. It names the version, the commit and the platform this binary
was compiled for.

### 6. Install the gateway

Check first — it changes nothing.

```
./scripts/fireflo-install check
```

Three of its findings are worth understanding before you see them:

- **`psql` missing is fatal in database mode.** The operational tokens and the
  configuration rows are written with it. Without it the install runs the
  migrations and the bootstrap, then dies at the tokens — leaving a migrated,
  bootstrapped database behind a gateway the control panel cannot manage.
  `setup.sh` installs it.
- **A port already held is fatal on install** — 2775, 8080, 9000. A second
  instance given ports the first already holds completes, never binds, and then
  every check afterwards passes by answering from the *old* gateway.
- **`rsync` or `python3` missing are warnings only**, needed by `update` and by
  `fireflo send` and `verify` rather than by the install.

Put the database password in a file rather than on the command line — an
argument is a password in your shell history and in the output of `ps`.

```
umask 077 && printf '%s' 'THE-DB-PASSWORD' > /root/fireflo-db.pw

sudo ./scripts/fireflo-install install --from ./gateway \
    --config-source db --bootstrap \
    --db-name fireflo --db-user fireflo --db-password-file /root/fireflo-db.pw
```

It prints every decision before acting and waits. `--yes` skips the confirmation
for a scripted install; `--dry-run` shows the decisions without making them.

**`--bootstrap` writes the minimum a fresh database needs** — the default
routing table, one listener, one login. It refuses on a database that already
has rows, so it is only ever right on a new one. Coming from an existing
configuration, use `--import`.

**To see a message go all the way through first**, add `--with-smppsim` (and
`--balance` to try prepaid). It installs SMPPSim, the test SMSC in `smppsim/`,
as its own service, routes `MESSAGE` to it, asks for a cost on it and opening
credit for the first account, and ends by running `fireflo selftest`: one real
message, checked as routed, priced, delivered and debited. Run the self-test
again whenever you like. SMPPSim accepts everything and invents its delivery
receipts — replace it with a real vendor before real traffic. Its ports, 7775
and 7788, are never opened; it listens on every interface, so keep a firewall
in front of them.

Add `--smpp-port-range 2775-2799` if you expect more than one listener later: it
is the band the firewall opens and the band new listeners are allocated within,
so declaring it now covers every listener you will ever create. Add `--firewall`
to have the SMPP and HTTP ports opened for you, with OpenSSH allowed first.

### 7. Activate the licence

```
FIREFLO_LICENSE_KEY=your-key-here scripts/fireflo license activate
```

The key goes in the environment and never on the command line, so it stays out
of your shell history and out of `ps`.

### 8. Install the control panel

**After the gateway, not before** — the gateway owns the database schema and the
panel only reads and writes rows in it. Run it from the panel's own scripts
directory: it locates its source relative to itself, and there is no `--from`.

```
sudo ./panel/scripts/fireflo-panel-install install --gateway-conf-dir /etc/fireflo
```

That one flag gives it the ops URL, the metrics database and both operational
tokens.

### 9. Confirm it came up

```
cd /opt/fireflo && scripts/fireflo verify && systemctl is-active fireflo
```

`verify` exiting `4` on a brand-new install means the configuration is sound and
there is nothing to route to yet — expected before you add a vendor.

### Optional, once it is running

**Refused-login blocking.** Fill in `/etc/fireflo/fail2ban-ignore.conf` first: a
ban covers every port of the host, including SSH.

```
sudo ./scripts/fireflo-install fail2ban --fail2ban-ignore "YOUR.OFFICE.IP,YOUR.MONITOR.IP"
```

**A durable queue.** Without a broker the queue is in memory and a restart drops
whatever has not reached a vendor — the default, and a real trade rather than
an oversight. To use the broker `setup.sh` installed, give the install
`--kafka-bootstrap 127.0.0.1:9092 --node-id gw-1` (or, on an install that
already runs, `fireflo-install update --from ./gateway --kafka-bootstrap
127.0.0.1:9092 --node-id gw-1 --migrate`). A message is then acknowledged to the
customer only once the broker has it, and if the broker is down the gateway
refuses new messages (SMPP `ESME_RMSGQFUL`, HTTP `503`) rather than falling back
to memory. The gateway creates its topics when it starts; `fireflo broker init`
creates them ahead of time if your broker does not let clients do that. Every
form of this — one box, an install already running, a broker on its own host —
is in [Install and configure Kafka](#install-and-configure-kafka).

**The customer-facing REST panel** is optional and installs the same way from
`rest-panel/scripts/`. **0.18.1 does not carry it**: take it from the 0.11.0
tarball (commit `42d506e` of this repository), where it is 0.11.0.0 and
unchanged since. It needs its **own** database — never the gateway's,
whose schema is version-checked and would meet tables it does not know about.

### When the next release arrives

Verify it, unpack it, and:

```
sudo ./scripts/fireflo-install update --from ./gateway
```

`update` never touches your configuration directory, and keeps the previous
version so `fireflo-install rollback` is one command. The panel is upgraded
separately by its own installer.

On a Kafka install `update` needs to be told which node migrates: `--migrate`
on the first, `--no-migrate` on every other, after `fireflo-install service
stop` on all of them. **Coming from 0.13.x**, read
[Upgrading from 0.13.x](#upgrading-from-013x) first.

**Coming from 0.14.x to 0.15.x, or 0.15.0 to 0.15.1, take a database dump first** (`pg_dump -Fc`, or
the backup `fireflo-install` offers). The new schema cannot be run by the previous
gateway, so after this upgrade `fireflo-install rollback` alone is not enough:
stop every node, `FIREFLO_DB_RESTORE=true fireflo db restore DUMP`, then
`fireflo-install rollback`. Never `pg_restore --clean`, which fails part-way on
the partitioned tables (see [the 0.15.0 notes](#0150-with-control-panel-01500)).

### Multi-host and clustering

From 0.14 the database, the broker, the gateway nodes and the control panel can
each be a machine of their own, and the gateway can be two or more nodes behind
a TCP load balancer. Run `setup.sh` once per host with that host's role —
`db`, `broker`, `gateway`, `panel` — and it ends by printing the install
command and the firewall lines for that role:

```
sudo ./setup.sh --role db --allow-from 10.0.0.0/24      # PostgreSQL, reachable from the gateways
sudo ./setup.sh --role broker                           # one Redpanda node, or one of three with --ips
sudo ./setup.sh --role gateway                          # client tools only
sudo ./setup.sh --role panel                            # Node 22 and a PostgreSQL client
```

A cluster is what `--kafka-bootstrap` makes: every node shares one PostgreSQL
and one Kafka and has its own `--node-id`. The first node installs with
`--role gateway --bootstrap`; every further node with `--role gateway --join
--no-migrate --secrets-key-file <file>`, where the file holds the first node's
`FIREFLO_SECRETS_KEY` — without the same key a node cannot read the customer
passwords the first one sealed. Each vendor is held by one node at a time and
moves to another if that node dies; receipts reach the node holding the
customer's bind; credit and rate limits are shared out between nodes. A panel on
its own host is installed with `--gateway-ops-url`, `--gateway-base-url`, the
database flags with `--db-password-file`, the token files, and optionally
`--gateway-ops-urls gw-1=…,gw-2=…` to fail over between nodes;
`fireflo-panel-install --help` lists them.

The full guide — sizing, load balancer, failover, upgrading a cluster — is
[Clustering](https://docs.fireflo.au/platform/install/clustering) in the
documentation.

## Upgrading from 0.13.x

**Plan a maintenance window.** 0.14.0's migrations (schema 1.109.0; V1.105.0
moves held credit to a per-node owner) need every gateway on the database
stopped while they run. On one host `fireflo-install update` does that itself.
With several nodes: `fireflo-install service stop` on each, then `update
--migrate` on the first and `update --no-migrate` on the rest — the installer
refuses the wrong order rather than trusting it. Credit held under the old
host-name owner carries over.

**RabbitMQ is gone.** An install whose stored `smsg.queue.provider` is
`rabbitmq` will not start on 0.14, so `update` checks for it before stopping
anything and refuses, printing this procedure:

1. Stop customer intake — the load balancer, or the listeners.
2. Wait until `fireflo health` shows the broker queue and the router queue
   both at 0, so nothing is left in RabbitMQ.
3. Update with where the queue goes now: `update --from ./gateway --no-broker`
   for the in-memory queue, or `--kafka-bootstrap host:9092 --node-id gw-1
   --migrate` for Kafka.

`--broker-uri` and `--broker-queue` are refused, naming the replacement.
RabbitMQ itself is left installed; remove it when you are done with it.

## Install and configure Kafka

Without a broker the gateway queues in memory, and a restart drops whatever has
not reached a vendor. With Kafka a message is acknowledged only once the broker
has it — and Kafka is also cluster mode, so a second gateway node is an install
rather than a migration ([Clustering](https://docs.fireflo.au/platform/install/clustering)
in the documentation). This section is the commands.

`setup.sh --configure-gateway` does it in one run: it installs Apache Kafka (or
finds it installed), waits until the broker answers, then runs the gateway's
own `fireflo-install` with `--kafka-bootstrap` — `install` where there is no
gateway yet, `update` where there is one. It finds the release you unpacked
beside it (or take `--gateway-dir DIR`) and never unpacks or verifies a tarball
itself. Anything after a lone `--` goes to `fireflo-install` unchanged.
`sudo ./setup.sh --help` covers every flag; `--dry-run` prints the whole plan,
the `fireflo-install` line included, and changes nothing.

### One box from scratch

Gateway, database and Kafka on one host — the [blank server](#install-on-a-blank-server)
sequence with Kafka in place of Redpanda. Prepare the host, create the database
role, then let the same command point a new gateway at the broker:

```
sudo ./setup.sh --role all --broker kafka --with-java

sudo -u postgres createuser --pwprompt fireflo
sudo -u postgres createdb --owner=fireflo fireflo
umask 077 && printf '%s' 'THE-DB-PASSWORD' > /root/fireflo-db.pw

tar xzf fireflo-0.23.1-linux-x86_64.tar.gz      # after verifying it
sudo ./setup.sh --role all --broker kafka --configure-gateway -- \
    --config-source db --bootstrap \
    --db-name fireflo --db-user fireflo --db-password-file /root/fireflo-db.pw
```

The second run leaves what the first installed alone. Kafka listens on
127.0.0.1:9092 only, and the gateway becomes node `gw-1` (`--node-id` to name
it otherwise). `--with-java` is only for a host with no Java 17 or newer: Kafka
is a JVM, the gateway is not. Carry on from
[step 7](#7-activate-the-licence).

### An install that already runs on the in-memory queue

Switching restarts the gateway, and what is queued in memory when it stops is
lost. So drain it first, then switch:

1. Stop customer intake — suspend the listeners or take the node out of the
   load balancer, and pause anything that submits over HTTP.
2. Wait until `sudo /opt/fireflo/bin/fireflo health` shows `router_queue` at 0
   and every worker's `queue_depth` and `retry_queue_depth` at 0.
3. Then, from beside the unpacked release:

```
sudo ./setup.sh --role all --broker kafka --configure-gateway --yes-drained
```

`--yes-drained` is required while the gateway runs, and is checked rather than
trusted: `setup.sh` reads `fireflo health` before installing anything and again
just before the switch, and refuses while anything is queued. The update keeps
the node's existing id, needs the install to have a database (Kafka mode keeps
receipt correlation in PostgreSQL — receipts still awaited are imported from
the old store on the first start), and, if the release beside it is newer than
the running gateway, upgrades it in the same step; the plan it prints says so.
Reopen intake afterwards. A tenant install is named with
`--gateway-conf-dir /srv/fireflo/acme/gateway/conf`.

The same by hand, two steps — drained the same way first, since nothing checks
it for you on this path:

```
sudo ./setup.sh --role all --broker kafka
cd fireflo-0.23.1-linux-x86_64
sudo ./scripts/fireflo-install update --from ./gateway --kafka-bootstrap 127.0.0.1:9092 --migrate
```

### Kafka on its own host

On the broker host, with the address the gateways reach it on:

```
sudo ./setup.sh --role broker --broker kafka --advertise-ip 10.0.0.20 --with-java
```

It binds 9092 on every interface and advertises `10.0.0.20:9092`, PLAINTEXT
with no ACLs — so **firewall 9092 to the gateway subnet before anything else**
(the summary prints the `ufw` or `firewall-cmd` lines). Its controller port,
9093, is loopback-only.

Then on each gateway host, its own `--node-id` each time:

```
sudo ./setup.sh --role gateway --configure-gateway --kafka-bootstrap 10.0.0.20:9092 --node-id gw-1 -- \
    --config-source db --bootstrap \
    --db-host 10.0.0.10 --db-name fireflo --db-user fireflo --db-password-file /root/fireflo-db.pw
```

`--node-id` is required for a new install here: a default would give two hosts
the same id. Further nodes join instead of bootstrapping — after the `--`,
`--join --config-source db --secrets-key-file <file>` and the database flags,
as in [Multi-host and clustering](#multi-host-and-clustering). Without
`setup.sh`, the same is `fireflo-install install --from ./gateway --role
gateway --kafka-bootstrap 10.0.0.20:9092 --node-id gw-1 …`, or `fireflo-install
update --kafka-bootstrap 10.0.0.20:9092 --migrate` on a gateway that already
runs (drained, as above). If the broker does not answer within two minutes
(`--broker-wait` to change it), the gateway is not touched.

### Checking it worked

```
sudo /opt/fireflo/bin/fireflo health
sudo /opt/fireflo/bin/fireflo broker test --bootstrap 127.0.0.1:9092    # or 10.0.0.20:9092
```

In `health`, `backbone` is there with `"connected": true` and the bootstrap you
gave; `router_lag` is the router's backlog on the topic and should sit near 0.
No `backbone` at all means the gateway is still on the in-memory queue. `broker
test` dials the broker the way the gateway does and prints the cluster id, the
brokers and the controller.

### Redpanda or Kafka

- **Redpanda** (the default): one binary from Redpanda's package repository; sizes itself to the machine, so wants 4 GB and more, and is the one to choose for a three-node broker cluster (`--ips`).
- **Apache Kafka** (`--broker kafka`): one KRaft node from the apache.org tarball, a JVM with a fixed heap (`--kafka-heap`, 1g), so the better fit for a small VM; a Kafka cluster you build yourself (`--kafka-kraft-notes`).

## Preparing a host

`setup.sh` installs the services FireFlo talks to. It exists because the
gateway's own installer does not: `fireflo-install` adds the PostgreSQL
**client** and no server, and never installs a broker — so between unpacking the
tarball and running the installer there is a step that was only ever written
down in prose.

```
sudo ./setup.sh --dry-run     # read what it would do first
sudo ./setup.sh
sudo ./setup.sh --help        # every flag, and why each default is what it is
```

**Hosts.** Ubuntu focal, jammy, noble and plucky, and Debian bookworm and
trixie, through `apt`; RHEL 9, CentOS Stream 9, Rocky Linux 9 and AlmaLinux 9
(and newer), through `dnf`, from BaseOS and AppStream only — no EPEL. Debian
bullseye is recognised but refused, because its PostgreSQL is 13 (see
[Before you begin](#before-you-begin)). Anything else is refused by name.

**Roles.** `--role` says which machine this is:

| Role | Installs |
|---|---|
| `all` (default) | Everything on one box: PostgreSQL, a single broker node on 127.0.0.1, Node 22 for the control panel, the gateway's client tools. `--no-postgres` and `--no-node` leave either out |
| `gateway` | Client tools only — no database, no broker, no Node. Nothing on a gateway node holds state |
| `db` | The PostgreSQL server the gateway nodes share. `--allow-from CIDR` (repeatable) edits `listen_addresses` and `pg_hba.conf` for that subnet, backing each file up first; without it the lines are printed for you to apply |
| `broker` | One broker node, advertising `--advertise-ip` (default: the first non-loopback address, printed so you can check it). For a three-node Redpanda cluster, run it on each with `--ips A,B,C` |
| `panel` | Node 22 and a PostgreSQL client |

**The broker.** `--broker redpanda`, the default, is one binary from
Redpanda's own apt or rpm repository (`REDPANDA_VERSION` pins it).
`--broker kafka` is Apache Kafka in KRaft mode, one node, from the
downloads.apache.org tarball with its SHA-512 checked (4.4.0 unless
`KAFKA_VERSION` says otherwise), run by a systemd unit it writes — a JVM with a
fixed heap (`--kafka-heap`, 1g), which suits a small VM better, and needs
Java 17 or newer (`--with-java` if the host has none). Either is optional: a
gateway without `--kafka-bootstrap` uses its in-memory queue and never talks to
the broker. `--configure-gateway` points the gateway at it in the same run — see
[Install and configure Kafka](#install-and-configure-kafka).

Java is **not** installed unless you pass `--with-java`: the gateway is a native
binary and opens no JDK, so a JDK is only wanted for building from source, for
the Java build on ARM, or for `--broker kafka`.

**It creates no database, no role and no password**, and no broker user, ACL or
SASL. Installing a package is impersonal and reversible; minting a credential
and writing it to disk is neither, and it is not a decision a setup script
should take for you. It prints the commands to run instead.

**It writes no firewall rules and never changes SELinux.** Which hosts may
reach which port is a fact about your network, and a firewall on a host you are
ssh'd into is not something to change from a script. It prints the lines per
role — `ufw` on Ubuntu and Debian, `firewall-cmd` on RHEL-family hosts or
wherever firewalld runs — and, on an Enforcing host where a data directory has
moved, the `semanage` and `restorecon` lines.

**`setup.sh` is not signed**, unlike the release tarball — it is a plain script
in this repository rather than a build artefact. It is one readable file whose
only network fetches are the repositories it names (NodeSource, Adoptium,
Redpanda) and the Apache Kafka tarball, so read it before you run it as root.

## Removing an install

`cleanup.sh` removes a FireFlo install from a host — the systemd units, the
application directory and the configuration directory.

```
sudo ./cleanup.sh --list                    # what is on this host
sudo ./cleanup.sh --tenant acme --dry-run   # read what it would do first
sudo ./cleanup.sh --tenant acme
```

It reads every path out of the systemd unit rather than deriving it from a
naming convention, because an install that was relocated keeps its real paths
there and nowhere else. With more than one install on the host it refuses to act
without `--tenant` or `--service`, rather than guessing.

**It keeps your data.** The data and log directories survive unless you pass
`--purge-data` or `--purge-logs`, and it never drops a database or a role — a
CDR history outlives the software that wrote it. It also leaves PostgreSQL,
the broker and Node alone, because `setup.sh` installs those host-wide and a
second tenant is probably still using them.

**SMPPSim is not removed by it yet.** An install made with `--with-smppsim` has
its own unit and directory; remove them by hand:

```
sudo systemctl disable --now fireflo-acme-smppsim
sudo rm /etc/systemd/system/fireflo-acme-smppsim.service && sudo systemctl daemon-reload
sudo rm -rf /home/acme/smppsim        # or /srv/fireflo/acme/smppsim, /opt/fireflo-smppsim
```

**Release the licence in your account before running it, not after.** A licence
still bound to a host that no longer exists has to wait out the tolerance window
before another machine can take it.

## Earlier builds

**Only the current release is published here.** Builds before 0.12.10 have been
withdrawn and their tarballs removed from this tree. 0.23.1's first tarballs (with control panel 0.23.1.0) are in this
repository's history at commit `9b6ec1d`. 0.23.0 was cut but never published (0.23.1 carries
it). 0.22.0's last tarballs (with control panel 0.22.0.5) are in this
repository's history at commit `bab2976`. 0.22.0's fifth tarballs (with control panel 0.22.0.4) are in this
repository's history at commit `37d3cc8`. 0.22.0's fourth tarballs (with control panel 0.22.0.3) are in this
repository's history at commit `6dcffbf`. 0.22.0's third tarballs (with control panel 0.22.0.2) are in this
repository's history at commit `9577cd9`. 0.22.0's second tarballs (with control panel 0.22.0.1) are in this
repository's history at commit `b55af06`. 0.22.0's first tarballs (with control panel 0.22.0.0) are in this
repository's history at commit `5c2c210`. 0.19.0's last tarballs (with control panel 0.19.0.1) are in this
repository's history at commit `605b0a7`. 0.19.0's first tarballs (with control panel 0.19.0.0) are in this
repository's history at commit `5e27cb7`. 0.18.5's tarballs (with control panel 0.18.5.0) are in this
repository's history at commit `1dd07ff`. 0.18.4's tarballs (with control panel 0.18.4.0) are in this
repository's history at commit `ed15d5b`. 0.18.3's tarballs (with control panel 0.18.3.0) are in this
repository's history at commit `390968d`. 0.18.2's tarballs (with control panel 0.18.2.0) are in this
repository's history at commit `ce95ff0`. 0.18.1's tarballs (with control panel 0.18.1.0) are in this
repository's history at commit `c9dee7d`. 0.18.0's tarballs (with control panel 0.18.0.0) are in this
repository's history at commit `4c79c5e`. 0.17.3's tarballs (with control panel 0.17.3.0) are in this
repository's history at commit `83b3b03`. 0.17.2's tarballs (with control panel 0.17.2.0) are in this
repository's history at commit `948ff23`. 0.16.2's tarballs (with control panel 0.16.2.0) are in this
repository's history at commit `9633487`. 0.16.1's last tarballs (with control panel 0.16.1.1) are in this
repository's history at commit `ec8df96`; its first (with control panel 0.16.1.0) are in this
repository's history at commit `68e1715`. 0.16.0's tarballs (with control panel 0.16.0.0) are in this
repository's history at commit `4de324d`. 0.15.13's tarballs (with control panel 0.15.13.0) are in this
repository's history at commit `5e350c9`. 0.15.12's tarballs (with control panel 0.15.12.0) are in this
repository's history at commit `614940f`. 0.15.11's tarballs (with control panel 0.15.11.0) are in this
repository's history at commit `affa3f5`. 0.15.10's tarballs (with control panel 0.15.10.0) are in this
repository's history at commit `69e47a0`. 0.15.9's tarballs (with control panel 0.15.9.0) are in this
repository's history at commit `6ea31fd`. 0.15.7 and 0.15.8 were cut but never released (0.15.9 carries
both). 0.15.6's tarballs (with control panel 0.15.6.0) are in this repository's history at commit `c4461d3`.
0.15.5's (with control panel 0.15.5.0) at commit `9567ae4`. 0.15.4's (with control panel 0.15.4.0) at commit
`82119c5`. 0.15.2's last tarballs (with
control panel 0.15.2.0) are in this repository's history at commit `d94bdec`. 0.15.1's last tarballs (with
control panel 0.15.1.0) are in this repository's history at commit `248f76a`. 0.15.0's last tarballs (with
control panel 0.15.0.0) are in this repository's history at commit `52d90ac`. 0.14.4's last tarballs (with
control panel 0.14.4.0) are in this repository's history at commit `0080756`. 0.14.3's last tarballs (with
control panel 0.14.3.0) are in this repository's history at commit `c074d59`. 0.14.2's last tarballs (with
control panel 0.14.2.0) are in this repository's history at commit `a9743b9`. 0.14.1's last tarballs (with
control panel 0.14.1.0) are in this repository's history at commit `af6d022`. 0.14.0's last tarballs (with
control panel 0.14.0.0) are in this repository's history at commit `3c746ac`. 0.13.5's last tarballs (with
control panel 0.13.5.0) are in this repository's history at commit `e110799`. 0.13.4's last tarballs (with
control panel 0.13.4.4) are in this repository's history at commit `30ee812`. 0.13.0's last tarballs (with
control panel 0.13.0.2) are in this repository's history at commit `9102ba0`. 0.12.36's tarballs (with
control panel 0.12.36.0) are in this repository's history at commit `0821a8b`. 0.12.35's tarballs (with
control panel 0.12.35.0) are in this repository's history at commit `88159a1`. 0.12.34's last tarballs (with
control panel 0.12.34.6) are in this repository's history at commit `c95aa37`. 0.12.33's tarballs (with
control panel 0.12.33.0) are in this repository's history at commit `b35bfe6`. 0.12.32's tarballs (with
control panel 0.12.32.0) are in this repository's history at commit `ec03260`. 0.12.31's last tarballs (with
control panel 0.12.31.1) are in this repository's history at commit `d7b0f65`; its first (with
control panel 0.12.31.0) are in this repository's history at commit `4c0443a`. 0.12.30's tarballs (with
control panel 0.12.30.0) are in this repository's history at commit `edd265d`. 0.12.9's tarballs (with
control panel 0.12.9.0) are in this repository's history at commit `d39e2df`. 0.12.8's last tarballs (with
control panel 0.12.8.2) are in this repository's history at commit `0463a83`; its first
(with control panel 0.12.8.1) at commit `d1e0f81`. 0.12.7's tarballs (x86-64, and
the Java build for ARM) are in this repository's history at commit `3d945dc`. 0.12.6's tarball (with
control panel 0.12.6.1) is in this repository's history at commit `4f8cea3`. 0.12.5's last tarball (with
control panel 0.12.5.1) is in this repository's history at commit `23ca28b`; its first (with
control panel 0.12.5.0) at commit `1a8f540`. 0.12.4's tarball is in this
repository's history at commit `9d0ef1f`. 0.12.3's last tarball (with
control panel 0.12.3.1) is in this repository's history at commit `4bc5ec8`; its first (with
control panel 0.12.3.0) at commit `43d3446`. 0.12.2's tarball is in this
repository's history at commit `dc1022b`. 0.12.1's last tarball (with
control panel 0.12.1.1) is in this repository's history at commit `357f19b`. 0.12.0's tarball is in this
repository's history at commit `25983af`. 0.11.5's last tarball (with
control panel 0.11.5.3) is in this repository's history at commit `e33fd0e`.
0.11.4's last tarball is in
this repository's history at commit `adf5cca`. 0.11.3's last tarball is in
this repository's history at commit `2af1923`. 0.11.0's is still in this
repository's history, at commit `42d506e`, and is where the REST panel lives
for now.

### 0.23.1 with control panel 0.23.1.1

Same gateway (`5da2b6dd`, tag `v0.23.1`, schema 1.143.0); the tarballs carry the newer control panel
(`4141695`, tag `v0.23.1.1`). The gateway binary and the Java build are byte-for-byte those of the first 0.23.1
tarballs. A gateway already on 0.23.1 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.23.1.1. No schema change.

**What changes in control panel 0.23.1.1**

- **The purge commands carry their full path.** Reports → Archives → Call records listed `fireflo usage purge …`.
  The installer puts that command at `<the gateway's app directory>/bin/fireflo` and on nobody's PATH, so a line
  copied from the page answered "command not found". The page now prints the path, for example
  `/opt/fireflo/bin/fireflo usage purge --keep-days 60 --dry-run`: the five purge commands, the command in the
  size warning and the day check's command.
- **Shown as code.** Each command is its own block on one line, with a copy button. The list has the padding it
  was missing.
- **The Purge row above the list shows the preview.** It showed `FIREFLO_CDR_PURGE=true fireflo usage purge`,
  which skips the question 0.23.0 added. It now shows `… usage purge --dry-run` and points at the list.

**One new line in `panel.env`**

- `FIREFLO_GATEWAY_CLI`: the full path of the gateway's `fireflo` command on this host. `fireflo-panel-install`
  writes it on install, and on update when the file has none; a value already there is kept. Nothing to set by
  hand.
- A control panel whose gateway is on another host has no such command beside it: the line stays out, and the
  page prints `fireflo` and says where the command lives.

**Good to know**
- Run the commands with `sudo`, or as the gateway's own user: the gateway's settings file is not readable to
  anyone else.
- Still a command only. Nothing schedules a purge and the control panel cannot start one.

**Checked before release**
- Control panel unit tests, type check, lint and a production build.
- The installer's `update`, run for real against a test install: it built the panel and wrote the new line; a
  second run kept it. A new test runs the installer file on every test run.
- The tarballs: everything outside `panel/` is byte-for-byte the first 0.23.1 tarballs'.
- Not checked before signing: the page in a browser.

### 0.23.1 with control panel 0.23.1.0

Gateway `main` at the `chore(release): 0.23.1` commit, tag `v0.23.1`. Control panel `main` at `020f183`, tag
`v0.23.1.0`. Schema **1.143.0** (one migration: three new tables and two settings; nothing existing changes).

0.23.0 was cut and installed on two servers on 2026-12-27 but never published. 0.23.1 is 0.23.0 plus the router
hand-over timing below; everything else here is what 0.23.0 brought.

**New in 0.23.1: the router's hand-over time**
Every message on its way to a vendor, and every receipt on its way back to a customer, waits for Kafka to confirm
the router's batch. When that confirmation is slow, the gateway goes on accepting, sends nothing for some seconds
and then sends everything at once. Nothing recorded it.

- **Health** (`backbone.router.commit`): the typical and the longest hand-over in the last five seconds and five
  minutes, how long the one in progress has waited, and how many took a second or more since the gateway started.
- **The log**: `kafka.router.commit.slow` for a hand-over of a second or more, at most once every ten seconds.
- **The installer's check** prints the typical and worst figure, and warns while one has waited two seconds.
- **Control panel, Connectivity**: a strip while sending is paused waiting for Kafka, another for five minutes
  after such a pause, and otherwise one line with the typical and worst hand-over.
- No setting, no schema change.

**What changes**
The call record purge says what it will do before it does it, can be followed while it runs, and leaves a record.
A purge that crawled on a database whose oldest table could not be dropped whole is fixed.

**The purge**
- **The slow purge.** One step asked for the receipts of every old message and searched every archive table for
  them, batch after batch: ten thousand rows every two minutes on a large database. It now covers only the
  messages in the tables about to be dropped, and does not run when no table is dropped.
- **A preview first.** `fireflo usage purge` lists the days, which tables are dropped whole (their disk space
  returns at once) and which are only emptied row by row (the table keeps its space), and the first day a later
  purge would drop those whole. `--dry-run` shows the preview and deletes nothing.
- **A question.** It asks for the cut-off day to be typed. `FIREFLO_CDR_PURGE=true` answers it for a script, as
  before; `--yes` needs that variable too.
- **In the background.** The run is detached from the terminal, so a closed window or a dropped SSH session does
  not end it. `--status` shows the step, the rows gone, the pace and the time left from any session; `--stop`
  ends it after its current batch. What a stopped or killed purge deleted stays deleted; the next run carries on.
- **One at a time, and out of the way.** A second purge is refused while one runs. Between batches a purge waits
  while the archive move or the nightly summary is at work.
- **A floor.** A purge keeping fewer than 60 days is refused (`smsg.cdr.keep.days.min`).
- `--keep-days N` or `--before YYYY-MM-DD` name the window (`FIREFLO_CDR_KEEP_DAYS` still works).
- Still a command only. Nothing schedules a purge and the control panel cannot start one.

**What is left on file**
- **A log file.** Every archive move, summary run and purge writes one line per step to `archive-YYYY-MM.log` in
  the gateway's log directory: always on, one file a month, never deleted by the installer's log sweep.
- **Three tables.** `cdr_purge_run` (every purge, updated every few seconds while it runs), `usage_rollup_run`
  (every summary run) and `cdr_day` (one row per billing day, kept after the day's call records are purged: the
  summary's messages and outcomes, the call records' own count and whether the two agreed).
- **Three commands.** `fireflo cdr report` (the call records on one screen), `fireflo cdr days` (the register of
  days) and `fireflo usage check` (count each day's call records against its summary).

**A size warning**
- Set `smsg.cdr.size.budget.gb` and `fireflo health` and the control panel warn when the database is past that
  size, or within a week of it at the present growth. A warning only: nothing is deleted.

**Control panel**
- **Reports → Archives → Call records** gains a read-only block: the database's size against its budget, the
  newest purge (followed live while it runs), the summary runs, and the days with each day's check. It lists the
  purge commands; it has no control that runs one.

**Database and settings**
- Migration **V1.143.0**: tables `cdr_purge_run`, `usage_rollup_run` and `cdr_day` (filled from `usage_daily`,
  one row per day already summarised). No call record table, index or view changes.
- Two settings, neither given a value: `smsg.cdr.keep.days.min` (60 when not set) and `smsg.cdr.size.budget.gb`
  (no warning when not set).

**Upgrade**
From 0.22.0: `fireflo-install update … --migrate`, then the control panel (`fireflo-panel-install update`). The
migration is small and quick.
From 0.23.0: the gateway binary and the control panel; no migration.

**Check before upgrading if you purge with a window under 60 days.** Such a purge is refused from 0.23.0 until
`smsg.cdr.keep.days.min` is set to the window you mean.

**Good to know**
- The size warning reads the database's own size. It cannot see the free space on the disk, or anything else on
  it (a message broker's data, logs).
- A table that still holds newer rows keeps its disk space after a purge empties the old ones; the preview says
  when a later purge can drop it whole.
- The nightly summary now also counts two days of call records a night against their summaries (yesterday, and
  the oldest day whose outcomes could still change): two extra reads of one day each.

**Checked before release**
- Gateway unit suites; database-backed tests of the purge (rows deleted and tables dropped, late receipts, a stop,
  a second purge refused, the floor, a day not summarised), the day register and the size warning; the existing
  archive move and summary tests. The native build's start-up checks. Control panel unit tests, type check, lint.
- On a pre-production server: the update and migration, the new commands, a purge preview, the log file, the
  health warning field and the control panel's queries.
- The hand-over timing on a staging gateway with the queue server slowed and frozen on purpose: the figures, the
  log line and the installer's check all showed the pause.
- Not checked: a purge of a large database end to end with the new code (the fix is tested on small ones), and
  the control panel's new blocks in a browser.

### 0.22.0 with control panel 0.22.0.5

Same gateway (`2648d94b`, tag `v0.22.0`, schema 1.142.0); the tarballs carry the newer control panel
(`8633b6d`, tag `v0.22.0.5`). The gateway binary and the Java build are byte-for-byte those of the first 0.22.0
tarballs. A gateway already on 0.22.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.22.0.5. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.22.0.5**

- **The export's row estimate follows the outcome.** With an outcome chosen (Delivered, Failed, Expired, still
  waiting), "About N rows" showed the same figure as with no outcome, so the filter looked ignored. The estimate
  now reads that outcome's own count from the hourly usage figures. The exported file was always filtered
  correctly; only the estimate was wrong.

**Good to know**
- The hourly figures do not keep rejected and dropped messages apart: choosing either shows both together, so
  that estimate can be higher than the file.

### 0.22.0 with control panel 0.22.0.4

Same gateway (`2648d94b`, tag `v0.22.0`, schema 1.142.0); the tarballs carry the newer control panel
(`4da693f`, tag `v0.22.0.4`). The gateway binary and the Java build are byte-for-byte those of the first 0.22.0
tarballs. A gateway already on 0.22.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.22.0.4. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.22.0.4**

- **Download Center.** A new entry in the sidebar, under Reports, lists every export in one place: messages,
  refused messages and account statements, newest first. Each row shows what it is, its period and filters, when
  it was requested and by whom, its state with rows and size, and the actions that apply: Download, Continue,
  Try again, Cancel, Delete. Filters for kind, state, who requested it, account and text. The entry shows a count
  while your own exports are being prepared.
- **Customers' exports are listed too**, marked "Customer" with the account and login. An operator can download,
  cancel or delete one; each is written to the audit log with the account. The file is exactly the customer's own.
- **Messages and Refused pages** no longer carry the Downloads table. After Start export, a line shows the
  export's live state with a link to the Download Center.
- **Account statement:** "Prepared files" shows each file's period and when it was requested, with Download,
  Try again, Delete, Continue and Cancel. Before, a failed file showed only the database's own error and could not
  be removed.
- **Plain words for failures.** A timeout reads "The database was too busy to finish this. Try again." The
  original text is behind Details, for operators only.
- **Try again** starts the same export again with the same period, filters, time zone and rows per file.

**Customer portal**
- A **Downloads** page lists the customer's own exports; the Messages page shows the same short line and link.
- **Retry count is no longer shown or exported to customers**, and the portal lists one row per message. A
  customer could reach every attempt of a message, and filter by vendor, listener or tag, by editing the page's
  address; those are now ignored.
- A test now pins exactly which columns a customer can export, so a column added for operators cannot reach
  customers by accident.
- A customer is no longer told how much free disk the server has when an export cannot start, and never sees a
  database error.

**Good to know**
- Exports made before the update stay listed and can be downloaded and deleted. Try again is offered for an older
  statement file, but not for an older messages export: it did not record its request.
- Operators cannot continue or retry a customer's export; the customer can.

### 0.22.0 with control panel 0.22.0.3

Same gateway (`2648d94b`, tag `v0.22.0`, schema 1.142.0); the tarballs carry the newer control panel
(`c570090`, tag `v0.22.0.3`). The gateway binary and the Java build are byte-for-byte those of the first 0.22.0
tarballs. A gateway already on 0.22.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.22.0.3. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.22.0.3**

- **Lists and exports read much faster.** The control panel no longer lets PostgreSQL compile each query before
  running it (`jit=off` on the panel's own connections). The call records sit in one table per day, so a plan has
  hundreds of branches and the compiling took longer than the read: on a production server one page of an export
  went from about 1 second to under a tenth. Nothing changes for the gateway or for other users of the database.
- **A truer row estimate before an export.** When the filters are a period with an account, product, login or
  vendor, "About N rows" comes from the hourly usage figures and is close to exact. With other filters it reads
  "Rough guess" and says the real count shows as the export runs.
- **File sizes on exports.** The size written so far while an export runs; the zip's size and the size once
  unzipped when it is ready; and an estimated size before it starts.
- **A date without a time means the whole day.** From and To on Messages are a date with an optional time: a date
  alone gives 00:00 and 23:59, where before the browser filled in the current time of day.
- **Usage and statements follow the time zone chosen at the top.** Days are cut in that zone and the page says
  which zone its days are in; a period's total equals the Messages count for the same account and window.
  - In a zone that is not a whole number of hours from UTC (India, Nepal), days are exact for one account over
    up to seven days. For all accounts, or a longer period, days are cut on the hour and the page says so.
  - Days older than the hourly usage figures go back stay billing-zone days, with a notice.
  - Both statement CSVs gain a last column with the local time in the chosen zone.
- **Closing a period is unchanged:** it invoices billing-zone days, and the dialog says so when the screen is in
  another zone. A closed invoice is compared with the screen only in the billing zone.

**Good to know**
- Exports made before the update show their rows and final size as before.
- The estimate needs the hourly usage figures to be current (under three hours old); otherwise it is a rough guess.

### 0.22.0 with control panel 0.22.0.2

Same gateway (`2648d94b`, tag `v0.22.0`, schema 1.142.0); the tarballs carry the newer control panel
(`e3aecb4`, tag `v0.22.0.2`). The gateway binary and the Java build are byte-for-byte those of the first 0.22.0
tarballs. A gateway already on 0.22.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.22.0.2. From 0.21.1 or earlier, update as [the 0.22.0 notes](#0220-with-control-panel-02200) say,
gateway first, then the control panel. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.22.0.2**

- **Exports finish on a busy server.** An export of messages no longer fails when one read is slow. It reads
  through its own database connection (`fireflo-panel-export`, one connection, 60 seconds per read), retries a
  slow read with fewer rows, pauses between reads, and carries on. One export runs at a time; the others wait
  in order.
- **Rows per file, and one zip.** Choose 100,000, 250,000, 500,000 (the default) or 1,000,000 rows per file.
  The download is one zip: the numbered CSV files, each with the header row, and `export-summary.txt` with the
  filters, dates, time zone and row counts. An interrupted download resumes.
- **The export uses what the filter bar shows.** **Export…** sits beside Search and takes the filters and dates
  typed at that moment, applied or not. A panel on the right lists exactly what the file will contain, with an
  estimated row count, before it starts. Before, an export used the filters last applied, and a custom period
  was listed as "all time".
- **A custom "To" includes the minute typed.** A To of 23:59 now covers up to 23:59:59, in the Messages list
  and in exports. Before, that last minute was left out.
- **Continue and Cancel.** An export stopped by a panel restart, a full disk or 30 minutes of a busy database
  keeps what it wrote and shows **Continue**. A waiting or running export can be cancelled.
- **Larger exports.** Up to 10,000,000 rows for the operator (2,000,000 before). An export that reaches the
  limit still gives its zip and says it is incomplete. An export is refused when less than 1 GiB of disk would
  be left.
- **Refused messages** export the same way.
- **Customer portal.** A customer's Messages export is now prepared in the background and downloaded as a zip,
  up to 1,000,000 rows (100,000 before, as a direct download that could time out). A customer sees only the
  exports of their own account and only the columns a customer may see; one export per customer waits or runs
  at a time.

**Good to know**
- Exports made before the update stay listed and download as the single CSV they are.
- Account statements are unchanged: one CSV.
- The estimated row count comes from the database's statistics and can be well off; the list shows the real
  count as the export runs.
- Exports write into the existing `CDR_EXPORT_DIR`; zips are kept seven days, as before.
- A script that fetched `/api/mis/messages/export` as a CSV must change: that address now lists the customer's
  exports, and the file is a zip.

### 0.22.0 with control panel 0.22.0.1

Same gateway (`2648d94b`, tag `v0.22.0`, schema 1.142.0); the tarballs carry the newer control panel
(`c230529`, tag `v0.22.0.1`). The gateway binary and the Java build are byte-for-byte those of the first 0.22.0
tarballs. A gateway already on 0.22.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.22.0.1. From 0.21.1 or earlier, update as [the 0.22.0 notes](#0220-with-control-panel-02200) say,
gateway first, then the control panel. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.22.0.1**

- **Messages can be searched by country and by network code.** The operator's Messages page and the customer
  portal's Messages page have three new filters: **Country** (every mobile country code, MCC, the network data
  holds for that country), **Network** (the networks of the chosen country, shown as name and MCC-MNC, plus
  "Not known" for messages whose network could not be told), and a box for an **MCC+MNC** code typed by hand
  (five or six digits). Both exports take the same filters.
- **Each of the three needs a period**, as the network-name filter does: the search reads the messages of the
  chosen dates, so a search with no dates is refused with the reason.
- **Columns Country, Network and MCC+MNC** can be shown on both lists; the operator's CSV gains a `country`
  column. The customer portal never shows the vendor.
- The old filter on the network's name still works and now reads "Network name".
- A mobile country code shared by several countries (for example 310 to 316) is counted under the country most
  of its networks name.
- The filters read the network data that arrived with gateway 0.19.0 (schema 1.137.0). On an older database
  they are not shown.

### 0.22.0 with control panel 0.22.0.0

Gateway `main` at the `chore(release): 0.22.0` commit, tag `v0.22.0`. Control panel `main` at `9040d2d`, tag
`v0.22.0.0`. Schema **1.142.0** (unchanged).

#### What changes
A platform (such as OMNI) can now write what each vendor charges, and reads the cost of each message back.

##### Vendor costs set by a platform
- A platform writes the cost lines of one vendor at a time, by the same shared filters it uses for selling prices
  (a country's numbers, or one network). Needs the configuration in the database.
- The platform's costs for a vendor are tried before your own costs of the same kind. As for every cost, a line
  for one product comes before a line for any product, so your product-specific cost still comes before the
  platform's any-product cost.
- A cost applies to every message sent through that vendor, whichever account sent it.
- With a selling price and a cost both known, a message's margin is known, as before.

##### Cost on the records a platform reads
- The record stream and the platform's message read now carry the vendor's cost and its currency. A platform
  still reads only the accounts it owns.

##### Control panel
- **Pricing → Vendor costs** and a vendor's **Cost rates** tab show a read-only "Set by OMNI" block above your own
  costs: product, filter, what it matches, cost per segment, when it was written. Your own costs stay editable,
  and saving them never changes the platform's.
- Vendor lists say how many of a vendor's costs are the platform's. A vendor with only platform costs no longer
  reads as having none.

#### For a platform (API)
- Capabilities `vendor_costs` (database configuration only) and `cdr_cost`.
- `vendorCosts(ref, vendor)` and `setVendorCosts(ref, vendor, currency, rules)` on the platform API; REST
  `GET/PUT /manage/vendors/{vendor}/costs`. A rule is a product (or none for any), one of the caller's filters and
  a price. The vendor is named as the route targets name it.
- New refusal code `UNKNOWN_VENDOR`. A filter used by a cost line cannot be dropped (`IN_USE` names the vendor).
- gRPC `CdrMessage` gains `cost` (field 22) and `cost_currency` (field 23); the platform `Message` gains
  `costCurrency`.

#### Database and settings
No change.

#### Upgrade
From 0.21.1: the gateway binary and the control panel; no migration.
From 0.20.0 or earlier: as the 0.21.0 notes say (`fireflo-install update … --migrate`, then the control panel).

#### Not in this release
- The Python helper files of the staging load-test tool were not regenerated for the two new record fields. No
  customer tool uses them.

#### Checked before release
- Gateway unit suites and database-backed tests of each new call and of the cost on a rated message and on the
  record stream; control panel unit tests and build.
- On a staging pair and a pre-production server with OMNI 1.33.0: costs written, read back and removed; real
  sends to an SMPP simulator recorded with cost and margin.

### 0.21.1 with control panel 0.21.1.0

Gateway `main` at the `chore(release): 0.21.1` commit, tag `v0.21.1`. Control panel `main` at `39731a5`, tag
`v0.21.1.0`. Schema **1.142.0** (unchanged from 0.21.0).

#### What changes
In 0.21.0 a platform's prices under **Pricing → Everyone** were tried before the operator's own default prices
for **every** account on the gateway. An account you made on the gateway yourself would have been charged the
platform's prices. 0.21.0 was not published; 0.21.1 replaces it.

From 0.21.1 **a platform's prices under Everyone are for that platform's own customers only**.
- An account the platform made (OMNI's customers) is priced as in 0.21.0: its own prices, then its tags, then the
  platform's list under Everyone, then your default prices.
- An account you made on the gateway yourself is priced exactly as in 0.20.0: its own prices, its tags, your
  default prices. With no price of its own and none of yours, it is unpriced, as before.
- A units customer is priced as the account that pays for it.
- A price check with no account named answers your default prices only.

##### Control panel
- **Pricing → Everyone**: the block reads "Set by OMNI, for OMNI's customers only", says how many accounts it
  applies to, and that accounts you made yourself use your own default prices below.
- **An account's Tariff**: "Which price applies" and "Everyone's price" count the platform's lines only for an
  account that platform owns.
- The "accounts with no price" check no longer counts a platform's lines as cover for your own accounts.

#### Database and settings
No change. Everything else is as in the 0.21.0 notes.

#### Upgrade
From 0.21.0: the gateway binary and the control panel; no migration.
From 0.20.0 or earlier: as the 0.21.0 notes say (`fireflo-install update … --migrate`, then the control panel).

#### Checked before release
- Gateway unit suites, and database-backed tests of each kind of account against the same price lists.
- On a staging pair: an OMNI customer kept OMNI's price; another platform's account and a check with no account
  no longer got it; OMNI's price equalled the gateway's for every account, product and country.

### 0.21.0 with control panel 0.21.0.0

*Not published: replaced by 0.21.1. Kept because 0.21.1 is this release plus the change above.*

Gateway `main` at the `chore(release): 0.21.0` commit, tag `v0.21.0`. Control panel `main` at `37d79aa`, tag
`v0.21.0.0`. Schema **1.142.0**.

#### What changes
A platform (such as OMNI) could price a customer only by writing that account's whole price table, so one list
price was copied onto every account. From 0.21.0 a platform can write its price list **once**, under
**Pricing → Everyone**, and keep on each account only the prices that differ.

Needs the configuration in the database (`FIREFLO_CONFIG_SOURCE=db`). A gateway that reads its configuration from
files behaves as before and does not announce the new ability.

##### For the operator
- **Pricing → Everyone** shows a read-only block "Set by OMNI" above your own default prices. OMNI's lines are
  tried first, then yours. Saving your own lines never changes OMNI's.
- **Filters** shows OMNI's filters (named `omni-…`) marked and read-only. You can use them in your routing rules.
- **Accounts → an account → Tariff** shows the account's own prices set by OMNI, each with Everyone's price beside
  it.
- **Accounts → an account → Destinations** (new tab): the countries or networks the account may send to. Empty
  means no limit. A message to another destination is refused at submit; call records show the reason
  "destination not allowed".
- OMNI's default prices apply to **every account on the gateway**, including accounts you made by hand.

##### For a platform (API)
Capability `pricing_default`. All on the platform API (`POST /graphql` on the management port); the same calls
exist as REST under `/manage`.
- `pricingFilters` / `setPricingFilters`: the caller's filters, replaced whole.
- `defaultPricing` / `setDefaultPricing`: the caller's lines under Everyone, replaced whole, in the order given.
- `setTariff`: a rule may name a `filter` in place of prefixes or a network.
- `setAccountDestinations`, `Account.destinations`: an account's allowed destinations.
- New refusal codes: `OWNED`, `UNOWNED`, `IN_USE`, `CURRENCY`, `UNKNOWN_FILTER`, `UNKNOWN_PRODUCT`,
  `CONFIG_SOURCE`, and at submit `DESTINATION_NOT_ALLOWED`.

#### Database
Migration `V1.142.0` (applied by `fireflo-install update … --migrate`; nothing dropped or renamed):
- `app_filter.managed_by`: who owns a filter; empty means the operator.
- New table `app_account_destination` (account, filter).

A control panel that connects with its own writer role needs, once, run by the table owner:
`GRANT SELECT ON app_account_destination TO <that role>;`

#### Settings
None new.

#### Upgrade
1. Gateway: `sudo ./scripts/fireflo-install update --tenant <tenant> --from ./gateway --migrate` (with your usual
   options).
2. Control panel (from the package's `panel` folder):
   `sudo ./scripts/fireflo-panel-install update --tenant <tenant> --vhost <vhost>`.
3. OMNI 1.32.0 after the gateway.

#### Checked before release
- Gateway unit suites and the database-backed tests for every new call; control panel unit tests and build.
- Installed as previews on a staging pair and a pre-production server with OMNI 1.32.0: prices compared for every
  account before and after, refusals at submit, real sends to an SMPP simulator.
- Two older database-backed tests (`GraphQlPlatformScopeContainerTest`) fail the same way on 0.20.0; not caused
  by this release.

### 0.20.0 with control panel 0.20.0.0

**A platform (such as OMNI) can now see and manage its customers' SMPP logins: allowed IP addresses, the sessions
connected now, the listeners and limits, and refused binds. No schema change (1.141.0 on both sides) and no new
setting: from 0.19.2 or 0.19.3 update with `fireflo-install update`, gateway first, then the control panel (on an
install that uses Kafka the updater asks for `--migrate` or `--no-migrate` even with nothing pending; either is
safe); from 0.19.1 or earlier update with `--migrate` and read [the 0.19.2 notes](#0192-with-control-panel-01920)
first.** Rollback to 0.19.3 is the binary alone. Gateway `57136be4` (tag `v0.20.0`), control panel 0.20.0.0
(`a36f195`, tag `v0.20.0.0`). 0.20.0 contains everything in 0.19.3.

**What changes.** A platform could create, reset, switch off and switch on a customer's SMPP logins, but could not
see what the operator sees about them. From 0.20.0 it can, for the accounts it owns. Four new parts of the platform
API, each announced on its own capability name:

| Capability | What a platform can now do |
| :--- | :--- |
| `login_access` | Read each SMPP login's allowed IP addresses and its own limits (sessions in total and per bind type, messages a second). Replace a login's allowed addresses (`setLoginAccess`). |
| `login_sessions` | See who is connected now with the customer's logins: bind type, client address and port, how long bound, messages submitted, receipts sent back, rate now (`loginSessions`). Drop one session or all of a login's (`disconnectLoginSessions`). |
| `platform_listeners` | See the SMPP listeners and their plain and TLS ports (`platformStatus.listeners`), and the account's bind limit and messages-a-second ceiling on each, with the setting each comes from (`accountLimits`). |
| `login_refusals` | See the binds that were refused for the customer's logins: wrong password, address not on the list, login switched off, session limit reached — when last, from which address, how many times (`loginRefusals`). |

**Allowed addresses**

- Up to 50 exact IPv4 or IPv6 addresses per login; an empty list means any address. A range or a host name is
  refused with a message naming it. The same rules the reseller API already uses.
- The new list is used for the next bind straight away on the server that took the change, and on the other
  servers of a cluster at their next configuration check (every 30 seconds by default). No restart.
- **A client already connected from an address that is no longer listed stays connected.** To end it, drop its
  sessions with `disconnectLoginSessions`.
- A bind from an address not on the list is answered exactly like a wrong password, so the list cannot be used to
  find out whether a password was right.

**Sessions, listeners, limits and refusals**

- All four reads come from the memory of the server that answers the request. **On a cluster, each server shows
  its own sessions and its own refused binds**; a session on another server is not listed and cannot be dropped
  from this one.
- Dropping a session places no hold: the client may connect again at once. To keep it out, switch the login off or
  change its allowed addresses first.
- Refused binds are kept in memory (the last 50,000 on the server since it started), so a busy or restarted server
  may show less than the 24 hours asked for. At most 100 groups are answered, newest first, for up to 7 days back.

**Who sees what.** Every call is limited to the accounts the platform owns. An account another platform owns, a
login that is not the account's, and a session that is not the login's all answer "not found".

**What does not change**

- Nothing changes for an install whose platform does not call the new fields. The operator API, the reseller API
  and the control panel behave as before.
- **No database change**: the columns read and written (a login's allowed addresses and session limits) have
  existed since schema 1.66.0. **No new setting.**
- **Control panel 0.20.0.0:** version only. It expects schema 1.141.0, as 0.19.3.0 does.

**Checked before release**

- Gateway suite from a clean build, offline: network 13, core 3,184 (11 skipped), restapi 584 (1 skipped) and its
  149 integration tests, app 14 — no failures, no errors.
- Against a real database and a real SMPP listener: a login made by the platform binds, is listed and counted, is
  dropped by the platform with no hold and binds again, is locked to another address and refused, the refusal is
  listed as "address not allowed", allowing this address lets it bind again without a restart, and another
  platform sees none of it.
- Control panel: type check and lint clean; 2,122 tests pass.
- Native build and its smoke test passed.

### 0.19.3 with control panel 0.19.3.0

**The update's own check no longer says "no vendor is configured" while the vendors are still starting. No schema
change (1.141.0 on both sides): from 0.19.2 update with `fireflo-install update`, gateway first, then the control panel (on an install that
uses Kafka the updater asks for `--migrate` or `--no-migrate` even with nothing pending; either is safe); from 0.19.1 or earlier update with `--migrate` and read [the 0.19.2
notes](#0192-with-control-panel-01920) first.** Rollback to 0.19.2 is the binary alone. Gateway `64e59749` (tag
`v0.19.3`), control panel 0.19.3.0 (`14cd984`, tag `v0.19.3.0`). 0.19.3 contains everything in 0.19.2.

**What was wrong.** Since 0.19.2 each vendor starts on its own thread. `fireflo-install update` runs its check
(`fireflo verify`) a few seconds after the restart, and at that moment no vendor was in the health answer yet,
neither as running nor as starting. The check then said "no vendor is configured, so accepted messages route
nowhere" on a gateway whose vendors were all bound a moment later. Nothing was wrong with the gateway; the
sentence was.

**What changed**

- **`fireflo verify`**, and so the update's closing report, says "N vendor(s) starting, none bound yet — run
  'fireflo verify' again in a minute" when vendors are still starting, and names each one. "No vendor is
  configured" is kept for a gateway that really has none.
- **Health's `starting`** lists every enabled vendor from the moment a Kafka-mode gateway starts, not only once
  the start of each has begun. On a gateway with more than one node, a vendor that another node runs drops off
  this node's list after a minute.
- **Control panel 0.19.3.0:** version only. It expects schema 1.141.0, as 0.19.2.0 does.
- No setting, no database change.

**Checked before release**

- Gateway suite from a clean build, offline: network 13, core 3,178 (11 skipped), restapi 561 (1 skipped) and its
  149 integration tests, app 14 — no failures, no errors.
- The check's script tests 9 of 9, including vendors still starting and a gateway with no vendor; the installer's
  dry-run tests 42 of 42; the journal-limit tests 7 of 7; the diagnose tests 5 of 5.
- Control panel: type check and lint clean; tests pass.
- Native build and its smoke test passed.
- Not checked on a server before release: the new wording during a real update.

### 0.19.2 with control panel 0.19.2.0

A vendor that answers slowly no longer makes the gateway send messages twice or drop its own sessions. Each bind
now keeps only as many submits unanswered as the vendor answers in time, a busy session is not dropped for one
late keep-alive, a message the vendor accepted late is not submitted again, and an unanswered submit can go to
another vendor of its route group. The vendor reads "Answering slowly" with its real answer rate instead of "OK".

**Schema 1.141.0** (`V1.141.0__adaptive_window_keys.sql`). Update **with** `--migrate` from 0.19.1; control panel
0.19.2.0 pairs with it (it expects schema 1.141.0). Update the gateway first, then the control panel. Rollback to
0.19.1 is the binary alone; 0.19.1 runs on schema 1.141.0. Gateway `55abfb7f` (tag `v0.19.2`), control panel
0.19.2.0 (`789f5cd`, tag `v0.19.2.0`). 0.19.2 contains everything in 0.19.1.

#### Read before updating

- **The adaptive window is on by default.** A vendor whose answers get slow is sent fewer messages at once
  (`window.adaptive`, below). Messages it cannot take yet wait in the gateway's queue instead of at the vendor.
  A quick vendor is not affected. To keep 0.19.1's behaviour for a vendor, set `window.adaptive=false` on it.
- **A busy slow session is no longer dropped for one late keep-alive.** An unanswered `enquire_link` now drops a
  session only when nothing at all (an answer, a receipt, a request) arrived on it after the keep-alive was sent.
  A session that is really dead is dropped as before; a slow one is kept, so sessions are dropped later than in
  0.19.1. `enquire.link.consecutiveErrors` and `enquire.link.noTrafficOnly` keep their defaults and meaning.
- **An unanswered single-part submit may move to another vendor of its route group.** Before, it was retried on
  the same vendor until its tries were spent. This also happens when a vendor is stopped or restarted while
  submits are in flight on it. It follows the existing `retry.other.vendor` switch (per vendor, on by default);
  `retry.other.vendor=false` keeps 0.19.1's behaviour. The outcome of an unanswered submit is unknown, so a
  retry — on any vendor — can still duplicate.
- **Long messages are not protected against a resend after a late acceptance.** The new protection covers
  single-part messages only; the parts of a long message stay with their vendor and remain at-least-once, as
  before. A retry already on the wire when the late answer arrives also still duplicates.

#### What changes

**Send no more than the vendor answers in time (adaptive window).** Each bind measures how long the vendor takes
to answer a submit, over five-second periods. When the slowest answers (95th percentile) take more than half of
`request.tout`, or a submit expired, the bind keeps fewer submits unanswered (down to 70% each period, never below
`window.min`); when they take less than a quarter, it goes back up one step at a time (`windowSize` ÷ 20), never
above `windowSize`. The log says `smpp.window.shrunk` (WARN) when a vendor first runs below `windowSize` and
`smpp.window.restored` (INFO) when it is back, at most once a minute each. Throughput is still the vendor's: a
slow vendor takes the same messages a second, with fewer of them waiting long enough at the vendor to expire.

**A slow session is not a dead session.** See "Read before updating". Also: a dropped session's replacement bind
waits until the old connection has closed, and a bind refused "already in bound state" (`0x00000005`) ends that
round of binds and backs off (doubling wait, as for a vendor that is down) instead of retrying at once; logged
`smpp.bind.already.bound`, counted in `fireflo_smpp_bind_already_bound_total`.

**A message the vendor accepted late is not sent again (Kafka mode as well).** A late "accepted" already cancelled
a retry held in memory; in Kafka mode the retry is read back from the vendor's queue as a new object and went out
again. Each late-accepted single-part message is now remembered on the node (30 minutes, at most 50,000) and a
retry of it is settled as sent instead of submitted: no second record, no refund, no second receipt. Logged
`message.submit.resend.skipped`, counted in `fireflo_smpp_submit_resend_skipped_total`. Money is unchanged: the
message is priced once.

**An unanswered submit moves to another vendor of the group.** See "Read before updating". Each member of the
group gets it once, then it is retried on the vendor that has it, up to `maxRetries`. The final refusal reads
"… did not answer 0x000000FE". A late acceptance by the first vendor stops the moved copy if it has not been
submitted yet.

**Say when the vendor is the limit.**
- Health gives each vendor `window_effective`, `answer_ms_p95`, `answer_rate` and `answer_state` (`ok` or `slow`:
  bound, and either the adaptive window is below what the binds were given or the 95th-percentile answer is over
  half of `request.tout`). The vendor backlog's states (ok, throttling, refusing) are unchanged.
- The control panel shows "Answering slowly" on the vendor's card, its own page and the Health page, with one
  line of figures — e.g. "56/s of 1,000 configured · answers in 14 s · window 210 of 700" — and an explanation of
  each figure behind the info button. `fireflo verify` notes a slow vendor; it never fails an update for it.
- Health's `starting` lists the enabled vendors that are being started and are not running yet; the control panel
  says "Starting" for them instead of "Not loaded".
- New health warning `vendor-unrouted`: a vendor that is bound but that no enabled rule targets and that is in no
  enabled route group. The control panel shows it in the Status page's "Routing" card.

**Restart of a vendor whose provider does not answer.** Restart does not leave a vendor stopped. A vendor whose
provider accepts the connection but does not answer the bind is out of the gateway's live list while each of its
binds waits for an answer (`request.tout`, 30 s by default), one after another: two binds, about a minute. It
comes back by itself; `fireflo reload` is not needed. Changed:
- In Kafka mode each vendor now starts on its own thread. A start used to run on the thread that renews every
  vendor's lease, so while one vendor waited on its binds no other vendor could start and no lease was renewed.
- While a vendor's start is under way, Test bind, the sessions list and a second Restart answer
  `WORKER_RESTARTING` ("smppclient.NAME is restarting; try again in a moment") instead of "No such worker".
  Disable is never refused.
- The control panel shows the gateway's own sentence for a "not found" answer that carries one; the text about
  `smsg.ops.admin.token` and the ops allow-list appears only for the gateway's bare refusal.

**The journal keeps the gateway's lines.** The installer now gives the gateway's service unit its own journal rate
limit (`LogRateLimitIntervalSec=30s`, `LogRateLimitBurst=600000`, about 20,000 lines a second). journald's default
(10,000 lines per 30 s per service) dropped about 990,000 lines of a busy gateway in three hours. The server-wide
journald settings are not touched, and journald's size caps still bound the disk. Change it with
`FIREFLO_JOURNAL_RATE_INTERVAL` / `FIREFLO_JOURNAL_RATE_BURST` in the environment of the installer run (an interval
of `0` removes the limit for this service alone). `fireflo-install update` applies it; check with
`systemctl show fireflo-<tenant> -p LogRateLimitIntervalUSec -p LogRateLimitBurst`.

**`fireflo-diagnose`** finds the gateway's command-line tool by itself, stops at once in one line when it cannot
read what it needs ("… run it with sudo"), and names sessions the gateway closed because a keep-alive went
unanswered, pointing at `enquire.link.noTrafficOnly` and `enquire.link.consecutiveErrors`.

**Receipt replay search.** The search for the closed message of a receipt read back after a restart now runs only
when the gRPC receipt feed is in use (port configured, feed on, a login using it), no longer for any receipt more
than 30 s old (only one taken before this gateway started, or before this node got its share in Kafka mode), and
is bounded at 3 seconds (was the database pool's 30). A search cut short is logged
`dlr.replay.lookup.failed … (bounded at 3 s)` and the receipt is settled as before. Not changed: the search still
reads the receipt's three days of `dlr_message` partitions; making it an index lookup needs a migration and is not
in this release.

#### Settings

| Key | Scope | Default | What it does |
| :--- | :--- | :--- | :--- |
| `window.adaptive` (new) | one vendor; every vendor as `outSms.default.window.adaptive` | `true` | Each bind lowers the number of submits it keeps unanswered while the vendor answers slowly, and raises it again when answers are quick. Off: always `windowSize`, as in 0.19.1. Applied without a restart. |
| `window.min` (new) | one vendor, per bind | `10` | The fewest submits a bind keeps unanswered while lowered. At least 1; never above `windowSize`. Applied without a restart. |
| `windowSize` | one vendor, per bind | `100` | The most submits a bind keeps unanswered; the adaptive window's ceiling. Unchanged. |
| `request.tout` | one vendor | `30000` ms | How long a submit or keep-alive waits for its answer. The adaptive rule reads its answer times against it. Unchanged. |
| `retry.other.vendor` | one vendor (default for all: `outSms.default.retry.other.vendor`) | `true` | Now also covers an unanswered single-part submit. Off: retried on the same vendor, as in 0.19.1. |
| `enquire.link.consecutiveErrors` | one vendor | `1` | Keep-alives in a row that may go unanswered before the session is dropped; from 0.19.2 one counts only when nothing else arrived on the session meanwhile. |
| `enquire.link.noTrafficOnly` | one vendor | `false` | `true`: keep-alives only on a session with no other traffic. Unchanged. |
| `tps` | one vendor, all its binds | none | The most submits a second sent to the vendor. A ceiling: a slow vendor is sent at its own answer rate. Unchanged. |
| `FIREFLO_JOURNAL_RATE_INTERVAL`, `FIREFLO_JOURNAL_RATE_BURST` (new) | the installer run's environment (not `fireflo.env`) | `30s`, `600000` | The gateway unit's own journal rate limit. |

#### Database

One migration, `V1.141.0__adaptive_window_keys.sql`. It only registers the two new setting names in the settings
registry (`app_config_key`, scope `worker`, editable): `window.adaptive` (boolean, default `true`) and
`window.min` (number, default `10`), each with its label, so the control panel offers them in the vendor's Binds
section instead of under "Other settings". No table, no column, no index, and no stored value is written; a row
already present is updated in place, so running it twice is harmless.

**Rollback:** the binary alone. 0.19.1 runs on schema 1.141.0 (it reads neither key). Control panel 0.19.1.0
against schema 1.141.0 shows "the database schema is newer than this panel expects"; that notice is harmless.

#### Checked before release

- **Gateway suite**, from a clean build, offline: network 13, core 3,177 (11 skipped), restapi 561 (1 skipped) and
  its 149 integration tests, app 14 — no failures, no errors. The gRPC contract snapshot, which had missed the two
  record fields added in 0.19.0 (`mccmnc`, `network`), is regenerated and its check passes.
- **Native build:** built, and its smoke test passed (start, operator commands, gRPC login and send).
- **Control panel:** type check and lint clean; 2,122 tests, no failures.
- **Slow vendor on a test server** (Kafka mode, one node). Two test vendors in one round-robin route group, two
  binds each, pointing at a test SMSC that accepts every submit but answers only 5 a second per session, answers
  keep-alives in the same queue (as slowly), and sends a delivery receipt for each accepted message; it counts
  every submit it receives, so duplicates are counted at the vendor. `request.tout` was 10 s on the test vendors
  (instead of 30 s) to keep the runs short. Load: 16,200 single-part messages, each with a unique text, at 60 a
  second for 270 s — three times what the two vendors answer (20 a second together). Same load, same SMSC, fresh
  queue each run.

| | 0.19.1, defaults | 0.19.1, `windowSize` 30, `enquire.link.noTrafficOnly=true`, `enquire.link.consecutiveErrors=3` | 0.19.2, defaults |
| :--- | ---: | ---: | ---: |
| Accepted by the gateway | 16,097 | 16,099 | 16,200 |
| Refused at the door | 103 | 101 | 0 |
| Messages at the vendor (unique) | 16,094 | 16,099 | 16,200 |
| Submits the vendor received | 37,530 | 16,147 | 16,202 |
| **Duplicates at the vendor** (extra submits) | **21,436** | 48 | **2** |
| Messages the vendor received more than once | 12,112 (up to 5 times) | 48 | 2 |
| **Sessions dropped by the gateway** (failed keep-alives) | **76** (76 rebinds) | 0 | **0** |
| Submits unanswered within `request.tout` | 29,031 | 48 | 319 |
| Late "accepted" answers | 16,130 | 46 | 319 |
| Sent again / resend skipped after a late acceptance | 5,293 / — | 46 / — | 2 / 236 |
| Failed for good (tries spent) | 1,317 | 0 | 0 |
| Delivered (final record) | 14,631 | 16,097 | 16,200 |
| Queue drained after the load stopped | 23 min 08 s | 9 min 31 s | 9 min 12 s |
| One priced record per message | no (594 priced twice or three times, 164 not at all) | yes | yes |
| Charges = messages × price | no | yes (16,099 × price) | yes (16,200 × price) |
| Refunded although a vendor accepted a copy | 948 messages | 0 | 0 |

  On 0.19.2 the adaptive window lowered each bind from 100 to 15 within the first minute (`smpp.window.shrunk`
  12 s in, answers at 7.2 s for the 95th percentile); for the rest of the run the vendors read `answer_state:
  slow` with `window_effective` 30 of 200, `answer_ms_p95` about 3.2 s and `answer_rate` about 10 a second each,
  against a `tps` of 1,000. The 319 unanswered submits all fell in the seconds before the window came down; 236 of
  their retries were settled as sent instead of submitted again, 2 went out twice. Throughput was the SMSC's in
  all three runs (about 20 a second).
- **A vendor whose SMSC stops answering mid-run (0.19.2).** The vendor's sessions were dropped and it stayed
  unbound while the SMSC answered nothing; new messages went to the other member of the group. Messages already
  queued for the silent vendor waited for it (Kafka mode keeps them on its queue) and were sent once it was
  answering again. Every message was priced once and the charges equalled messages × price. The test server
  restarted itself during this run's drain (not traced to the gateway), so its vendor-side counts are incomplete.
- **Restart of a vendor whose SMSC does not answer binds (0.19.2):** the vendor was listed under `starting` for
  24 s (two binds at a 10 s `request.tout`), then rejoined the workers unbound; nothing else was needed.
- **The migration** applied on the test database in one step; the released 0.19.1 gateway then ran on schema
  1.141.0 with both vendors bound.
- **Not yet checked:** the control panel's "Answering slowly" and "Starting" on screen (checked through the health
  answer only); the idle-vendor correction to "Answering slowly" (tested in the suite, not on the test server).

### 0.19.1 with control panel 0.19.1.0

**Why a message was refused is now on its record: every vendor that was asked, and every submit that was made. A
vendor's retryable refusal goes to another vendor of the same route group. Every vendor-refused message gets its
failure receipt and final record. Schema 1.140.0: update from 0.19.0 with `fireflo-install update --migrate`,
gateway first, then the control panel.** Rollback to 0.19.0 is the binary alone; 0.19.0 runs on schema 1.140.0.
Gateway `825d813a` (tag `v0.19.1`), control panel 0.19.1.0 (`6046c8d`, tag `v0.19.1.0`). 0.19.1 contains everything
in 0.19.0.

**Read before updating: two things behave differently after the update**

- **A retryable refusal moves to another vendor.** When a vendor answers a retryable status (by default `0x14`,
  queue full, and `0x58`, throttled) for a single-part message, the message now goes to another usable vendor of
  the same route group, each vendor once, and only then is retried on the same vendor. Until 0.19.0 it was retried
  on the same vendor only. To keep the old behaviour for one vendor, switch off **Retry on another vendor of the
  group** on that vendor (`retry.other.vendor=false`); to keep it everywhere, set
  `outSms.default.retry.other.vendor=false`.
- **On Kafka, a backlog limit now means the number you set.** A vendor's waiting count read up to twice the real
  number of messages, so `smsg.vendor.backlog.max` and a vendor's own limit refused at about half the figure set.
  The count is now right, so a vendor holds up to its full limit before submits are refused. If a limit was chosen
  by trial against the old figure, halve it to keep the same behaviour.

**At a glance**

- Database: two migrations, each takes seconds. 1.139.0 adds one column, `vendors_checked` (jsonb), to the refused
  records and their archive. 1.140.0 adds one row to the settings catalogue (`retry.other.vendor`) and corrects
  the catalogue's stated default of `maxRetries` from 1 to 3. No existing table is rewritten.
- Settings, both optional, applied without a restart:
  - `retry.other.vendor` on a vendor. Scope: that vendor. Default `true`. On: a retryable refusal of a single-part
    message goes to another vendor of the route group first. Off: it is retried on this vendor only.
  - `outSms.default.retry.other.vendor`. Scope: the whole gateway. Default `true`. The value for every vendor that
    does not set its own.
  - `maxRetries` on a vendor (attempts per message on that vendor) is unchanged in behaviour: the gateway has
    always used 3 when none is set. Only the default shown in the catalogue and the control panel changes.
- Release tarball: a new file, `scripts/fireflo-diagnose`. Read-only: it reports what the log, the call records and
  the machine say about a time window, for the whole gateway, one vendor, one server port or one number.
- API and capabilities: no change.
- Control panel: 0.19.1.0 expects schema 1.140.0.

**New: every vendor a refusal asked**

- A submit refused because no vendor could take it (`vendorBacklog`, `vendorUnavailable`) used to name one vendor
  in its detail. With a route group of several vendors that read as one vendor's fault when all of them were over
  their limit. The detail now names none ("No vendor for this destination could take it: 6 checked, all over their
  backlog limit; try again later"), and the refused record lists each vendor that was asked with its reason, state,
  waiting count, limit, oldest waiting age and bind. Up to 16 vendors are listed, with counts over all of them.
- The answer the client receives is unchanged: the same status codes as before.

**New: a refusal goes round its route group**

- See "Read before updating" above. A message is offered to each vendor of the group at most once, then retried
  in place up to `maxRetries`. The final refusal says how far it went: "Refused by 3 vendors (5 submits); the last,
  X, answered 0x00000014".
- Not covered: least-cost tables, long (multi-part) messages, whose parts stay with their vendor, and copy-route
  copies.
- Part 1 of a long message refused with a status set to re-route now fails, with a refund and a failure receipt,
  instead of being routed again: its other parts had already gone to the first vendor.

**Fixed**

- **Vendor-refused messages with no failure receipt and no final record.** When a vendor refused several messages
  close together, some of them were refunded and listed as refused but sent no failure receipt to the customer and
  had no final record; the log named them under `dlr.receipt.unknown` with reasons `duplicate` or `not-recorded`.
  Every vendor-refused message now gets both. Present in every earlier release.
- **What the customer was told, on a vendor-refused record.** It said "told at submit" for a message the customer
  had been told was accepted. It now says what is owed: a failure receipt was queued (`queued`, a new value), the
  customer did not ask for one, or the send named nowhere to post it.
- **A vendor's waiting count on Kafka**: see "Read before updating" above. The age limit was never affected.
- **A round-robin route group favoured the vendor that was refusing.** A message moved on from a refusing vendor
  used up the other vendors' turns, so new messages landed on the refusing vendor far more often than its share.
  Moved messages now keep their own place in the rotation.

**Control panel 0.19.1.0**

- **Refused: a side panel for each row.** Click a row (or press Enter) to see why it was refused, every vendor
  that was checked with its waiting count against its limit, every submit that was made to a vendor before the
  message was given up, what the customer was told, the message and where it came in. Arrows in the header and
  the up and down keys move through the rows.
- A **Vendors checked** column, also in the CSV.
- "Receipt queued" for a vendor-refused message whose customer asked for failure receipts.
- Vendors: the switch **Retry on another vendor of the group**, and **Attempts per message** now shows the
  default the gateway really uses, 3.

**Checked before release**

- Gateway test suite: no failures. Native binary smoke check: every check passed.
- Control panel type check and lint clean; control panel tests, no failures.

### 0.19.0 with control panel 0.19.0.1

Same gateway (`b9f0b1c3`, tag `v0.19.0`, schema 1.138.0); the tarballs carry the newer control panel
(`035c5e4`, tag `v0.19.0.1`). The gateway binary and the Java build are byte-for-byte those of the first 0.19.0
tarballs. A gateway already on 0.19.0 needs nothing: `fireflo-panel-install update` brings an existing control
panel to 0.19.0.1. From 0.18.5 or earlier, update as [the 0.19.0 notes](#0190-with-control-panel-01900) say,
gateway first, then the control panel. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.19.0.1**

- **The guided "Destination network" condition matches the network's MCC+MNC code, not its name.** A network is
  identified by its MCC and MNC together; in 0.19.0.0 the guided condition matched the network's name. The
  guided condition in a route rule, price rule or filter now takes the network's code (for example 40410) and
  writes a condition on `mccmnc`: one network is matched exactly, several with "starts with any of". The code must
  be five or six digits; a name or a wrong length is refused with the reason. Where the code is in the network
  data, the network's name is shown beside it as a label only; the name is never what is matched.
- **Conditions saved in 0.19.0.0 keep working and are not rewritten.** A stored condition on the network's name
  still matches as before, reads "Destination network name is …" and opens in the condition editor. To move it
  to the code, replace it with a guided "Destination network" condition, or change it there to `mccmnc` equals the
  code.

**Known limit**

- Several networks in one guided condition use a "starts with any of" comparison, so a five-digit code also
  matches a six-digit code that begins with it. One network on its own is matched exactly. Where that matters,
  give each such network a rule of its own.

**Checked**

- Control panel type check and lint clean; control panel tests, no failures.

### 0.19.0 with control panel 0.19.0.0

**Every message now carries the network of the number it goes to (its MCC and MNC), so routes, prices and vendor
costs can follow the network. A platform (OMNI) can price a customer by network and keep routes of its own beside
the operator's. Schema 1.138.0: update from 0.18.5 with `fireflo-install update --migrate`, gateway first, then the
control panel.** Rollback to 0.18.5 is the binary alone; 0.18.5 runs on schema 1.138.0. Gateway `b9f0b1c3` (tag
`v0.19.0`), control panel 0.19.0.0 (`29459ec`, tag `v0.19.0.0`). 0.19.0 contains everything in 0.18.5.

**At a glance**

- Database: two migrations. 1.137.0 adds three tables for the network data (`network_operator`, `network_prefix`,
  `network_data_version`), two columns on the call records (`dest_mccmnc`, `dest_network`) and four rows in the
  settings catalogue. 1.138.0 adds one column, `managed_by`, to route tables and route rules. No existing table is
  rewritten; each takes seconds.
- Settings, all optional, applied without a restart:
  - `smsg.network.lookup.enabled`. Scope: the whole gateway. Default on. Off: nothing is looked up, the network
    fields stay empty and a rule on them never matches.
  - `smsg.network.data.path`. Scope: the whole gateway. Default `share/network-data.zip`. The data file a first
    start loads, and the one a gateway without a database reads.
  - `smsg.network.national.numbers`. Scope: the whole gateway. Default empty. Which numbers written without a
    country code belong to which country, as `countryCode:length` pairs: `91:10` reads every ten-digit number as an
    Indian one. Empty: only international numbers are looked up.
  - `network.tlv.submit` on a vendor. Scope: that vendor. Default empty. The TLV tag that carries the MCC+MNC to that
    vendor; empty sends none.
- Command line: `fireflo network status`, `fireflo network rebuild`, `fireflo network lookup NUMBER`.
- API: operator GraphQL `networkData`, `networkLookup`, `rebuildNetworkData`; health section `network_lookup`. On
  the platform API, new reads and writes for prices by network and platform routes (below), and the network on
  `messageAttributes` and the record feed. New capabilities: `message_network`, `tariff_network`, `platform_routes`.
- Release tarball: a new file, `share/network-data.zip`, the network data. `fireflo-install` puts it in place on
  install and on every update.
- Control panel: 0.19.0.0 expects schema 1.138.0.

**New: the network of the destination number**

- For every message, the gateway finds the network the destination's number range was issued to: country code,
  then the longest matching range, then the network and its MCC+MNC. It fills four message fields, `mcc`, `mnc`,
  `mccmnc` and `network`, as the message arrives and before it is priced. Route rules, price rules and vendor cost
  rules can use them as conditions.
- The data ships with the release. The first start of 0.19.0 loads it into the database in a few seconds; each
  gateway node then keeps a country in memory from the first message sent there. `fireflo network rebuild` loads a
  newer data file.
- A message is never refused or slowed because its network is not known: the fields stay empty.
- Call records: `dest_mccmnc` and `dest_network` are filled, and `mcc` and `mnc` now hold the real codes. Messages
  sent before 0.19.0 have no network.
- A vendor can be given the MCC+MNC as a TLV (`network.tlv.submit`).

**New: prices by network**

- A price rule in a platform tariff can name one network by its MCC+MNC instead of number ranges. A network price is
  tried before every other rule of the same scope, so it wins over the country price.

**New: routes a platform owns**

- A platform can keep its own routes on the gateway without touching anything the operator made. They live in one
  routing table named `platform`, reached by one rule in the entry table that takes outgoing messages only. A message
  that matches nothing there carries on with the operator's rules.
- Before saving, the platform can check a proposed set: what would change, what an existing rule already does, what
  overlaps and what would be removed. Nothing is written while a fault remains or a removal is unconfirmed, and only
  what differs is written. A line an existing rule already handles is not added.
- The platform can also ask how one number would be routed and priced now.
- In the control panel these routes show as "Set by the platform" and cannot be edited, switched off, moved or
  deleted there. A new table cannot be named `platform`.

**Control panel 0.19.0.0**

- Configuration → Gateway → the Networks tab: the data in use, the countries it covers, a box to test a number, and Rebuild.
- Messages: a Network column and filter, MCC/MNC and network on one message, and two export columns.
- Rules: conditions on `mcc`, `mnc`, `mccmnc` and `network`, with a guided "Destination network" condition. In 0.19.0.0 the guided condition matches the network's name (for example "Airtel"); to match a network by its MCC+MNC code, which is the surer way, write the condition on `mccmnc` by hand. Control panel 0.19.0.1 changes this: the guided condition matches the MCC+MNC code, see [the 0.19.0.1 notes](#0190-with-control-panel-01901).
- Vendors: the TLV tag that carries the network.
- Routing: routes set by the platform shown locked; "Recreate default routing" keeps the platform's rule in place.

**Known limits**

- The network is the one the number range was first issued to. A number moved to another network (ported) shows its
  first network.
- No data for the US and Canada mainland ranges: those messages carry no network.
- India has one code per operator, not one per circle.
- The check before saving platform routes uses sample numbers. It cannot see rules that depend on the sender, the
  login or the account.

**Checked**

- Full suite on the release commit, no failures. Control panel tests, no failures. Native smoke check passed.
- The network lookup, prices by network and platform routes were tried end to end on a test install against
  PostgreSQL before the release, with fixes made from what that found.

**Updating.** `fireflo-install update --migrate`, gateway first, then the control panel (see "Updating" in this
README). The control panel's Networks page reads the three new tables through its read-only reporting role. Where
that role is named `fireflo_ro`, the migration grants it; an install that chose another name runs, as the owner of
the tables:

```
GRANT SELECT ON network_operator, network_prefix, network_data_version TO <the panel's read role>;
```

After the update, `fireflo network status` should name the data in use, and `fireflo network lookup` with one of
your own numbers should answer its network.

### 0.18.5 with control panel 0.18.5.0

**A platform (OMNI) can ask what one message was sent with: coding, length, flags and optional parameters (TLVs),
whichever way the message came in, SMPP included. No database change: update from 0.18.4 with `fireflo-install
update`, gateway first, then the control panel.** Rollback to 0.18.4 is the binary alone. Gateway `3ccd6a5b` (tag
`v0.18.5`), control panel 0.18.5.0 (`711a7cd`, tag `v0.18.5.0`). 0.18.5 contains everything in 0.18.4.

**At a glance**

- Database: no change. Schema stays 1.136.0.
- Settings: none new.
- API: one new read on the platform GraphQL API, `messageAttributes(id, ref)`, and the capability
  `message_attributes` in `platformStatus.capabilities`. Nothing existing changes; the record feed is the same.
- Control panel: version only. 0.18.5.0 expects schema 1.136.0.

**Added**

- `messageAttributes(id, ref)` answers one message from its call record: `ingress` (how it came in), `parts`,
  `coding` (data_coding), `esmClass`, `registeredDelivery`, `encoding` (how the text was counted: `gsm7`, `ucs2`,
  `binary`), `chars`, `bytes`, `payload`, the TLVs as they arrived (`tlvsReceived`), as the message carried them
  after the account's defaults and registrations (`tlvs`), and as the vendor was given them (`tlvsSent`), with what
  went to the vendor (`codingSent`, `esmClassSent`, `bytesSent`, `operatorMessageId`, `routeRule`).
  - The message text is not answered.
  - Platform token only. It works without a licence, like the other platform reads.
  - A message refused at the door has no call record and answers null. A message that is not under the caller's
    `ref` answers `NOT_FOUND`.
- OMNI 1.27.4 uses it: a row of Gateway traffic opens with these details.

**What decides whether a TLV is there**

- An SMPP listener keeps only the tags named in its `registered.tlvs.submit` (format `name_0xTAG`, comma
  separated; scope: that listener) and discards the rest when the message arrives. A tag a customer sends that is
  not registered is never recorded, so it cannot be shown.
- A vendor is sent only the tags named in its own `registered.tlvs.submit` (scope: that vendor).

**Not in this release**

- The per-message state record still only records and compares (0.18.4 named 0.18.5 for letting it decide).
- The record feed can still pass over records while storage is more than two minutes behind; OMNI 1.27.3 and
  later find and fetch them by the hour.

**Checked**

- Full suite on the release commit: 3,018 + 535 + 12 tests, no failures. Native smoke check passed.
- The Java build of the same code ran on a two-server test install against PostgreSQL: three SMPP messages (GSM,
  Unicode, long) answered the right coding, length, receipt flag and flags; a registered TLV came back with its
  value and unregistered tags did not; a message outside the caller's scope was refused.
- Not done: the query's plan was not examined on a large call-record table.

### 0.18.4 with control panel 0.18.4.0

**One state record per message (recording only in this release), vendor send lanes that follow the vendor's speed, a
command that tells you what your `fireflo.env` is missing, and five fixes to money and duplicate sends. Schema
1.136.0: update from 0.18.3 with `fireflo-install update --migrate`, gateway first, then the control panel.**
Rollback to 0.18.3 is the binary alone; 0.18.3 runs on schema 1.136.0. Gateway `ea70d5c2` (tag `v0.18.4`), control
panel 0.18.4.0 (`60c1f45`, tag `v0.18.4.0`). 0.18.4 contains everything in 0.18.3.

**At a glance**

- Database: one new table, `message_fate`, with one partition per day, kept 8 days. Three new rows in the settings
  catalogue, and the catalogue row of the vendor setting `threadCount` is corrected. No existing table is rewritten.
- Settings, all optional:
  - `smsg.message.fate.mode`. Scope: the whole gateway. `shadow` (default) writes and compares the state record;
    `off` writes nothing. Read at start.
  - `smsg.message.fate.retention.days`. Scope: the whole gateway. How many days of state records are kept. Default 8.
  - `smsg.persist.linger.ms.fate`. Scope: the whole gateway. How long the state record's writer gathers a batch.
    Default 20 ms.
  - `threadCount` on a vendor. Scope: that vendor. It now means "send lanes". Not set: the gateway works it out.
    Set: your number is used, as before. A change applies without a restart.
- Control panel: 0.18.4.0 expects schema 1.136.0, and shows `threadCount` as "Send lanes" with the new meaning.
- Command line: `fireflo env`, `fireflo env check`.
- The state record and four of the fixes concern the Kafka backbone.

**New**

- **One state record per message, recording only.** For every message the gateway now keeps one row: SENT when a
  vendor accepts it, or RETURNED with the reason when its money goes back (expired, voided, refused). In this
  release the record decides nothing. The existing checks still decide; the record is compared with them, and every
  disagreement is counted.
  - Health: `message_fate` shows `mode`, `mismatches_1h`, `unsettled_returned` and `replaying`.
  - Metrics: `fireflo_message_fate_written_total`, `fireflo_message_fate_mismatch_total` (by check and kind).
  - Log at start: `message.fate mode=shadow retentionDays=8 …`, and `message.fate.replay.done records=N ms=T` once
    the records the previous run left behind are written.
  - Cost measured on staging at 500 messages a second: about 18% more rows written, about 300 bytes per message,
    no measurable change in latency.
  - The plan for 0.18.5 is to let this record decide. Before that, `mismatches_1h` should stay at 0 for a week on
    your gateway. Tell support if it does not.
- **Send lanes follow the vendor's speed.** A vendor sends through a number of lanes. Until now that number was 4
  unless you set `threadCount`, which capped a fast vendor well below its `tps`. Now, when `threadCount` is not set,
  the gateway uses one lane for every 40 messages a second of the vendor's `tps`: at least 4, at most 64, and never
  more than binds times window. It follows changes to `tps`, binds and `threadCount` without a restart.
  - Log: `send.lanes worker=… lanes=25 source=derived tps=1000 binds=5 window=100`.
  - Health, per vendor: `send_lanes`, `send_lanes_source`, `window_in_flight`, `window_capacity`.
  - If you set `threadCount` by hand in the past, your value still applies. Remove it to let the gateway choose.
- **`fireflo env check`.** Compares your `fireflo.env` with what this build reads. It lists entries that are needed
  and missing (exit code 1), and entries that are recommended: the five newest, with a count of the rest.
  `fireflo env check --print-missing` prints all of them ready to paste; `--file PATH` checks another file;
  `fireflo env` lists everything the build reads. Values are never printed.

**Fixed**

- **A message re-routed to a second vendor is priced once in the call records.** When the first vendor answered
  late and the second vendor also accepted the message, both call records carried the price. The customer was
  charged once, but revenue read from call records was too high. Now only the first acceptance carries the price.
- **A submit refused with "queue full" for an unclear hand-off is never both refunded and delivered.** The client
  still gets ESME_RMSGQFUL on SMPP, or `OUTCOME_UNKNOWN` on REST. What happens to the money has changed:
  - If the message had already reached a vendor, it is delivered and stays charged.
  - If it was still inside the gateway, it is stopped before it is sent and refunded within about a second.
  - If it never arrived inside the gateway, it is refunded about one minute after the refusal. Up to 0.18.3 this
    refund was immediate; that immediate refund is what allowed a refunded message to be delivered.
- **After the gateway is killed, a vendor waits for the call records the last run left behind** before it decides
  that a message it reads again was not sent. Before, such a message could be sent a second time.
  Log: `vendor.guard.backlog.wait`, `vendor.guard.backlog.written`.
- **A first send's priced call record is written when the vendor answers.** Before, a kill of the gateway in the
  instant after the answer could lose it.
- **A database writer that is stuck on one batch shows in health after 10 seconds** (`stalled_seconds`), not only
  after the watchdog's period.

**Tested**

- Staging, 2026-12-03, state record recording only, traffic to two simulators:

  | Case | Result |
  |---|---|
  | A vendor reads its queue again | Nothing refunded, nothing resent, no disagreement |
  | Gateway killed under load, 10 times | No priced call record without a state record; no message accepted twice |
  | Expiry, 1,000 messages | Every expiry has one RETURNED record; no disagreement |
  | Refusals for an unclear hand-off, 1,796 | None delivered; each refunded once, 69 to 89 seconds after the refusal |
  | Re-route with a late answer from the first vendor, 1,000 messages | 1,000 priced call records, each charged once |
  | The same `client_ref` sent three times, 40 references | 40 sent, 80 answered as duplicates with the same id |
  | Restart with 9,668 records still to write | All written; state records equal priced call records |

- Full suite: core 3,009, REST 529, app 12, no failures. Control panel: 2,045 tests, no failures.
- Not run: the same `client_ref` across two gateway nodes; send lanes above 500 messages a second (at 500 a second,
  lanes worked out by the gateway and `threadCount` 4 measured the same).

**Known in this release**

- After the gateway is killed (not after a normal stop), a message the vendor had taken but whose answer the gateway
  had not yet handled is sent again. On staging that was up to 49 messages per kill at 500 a second. A few two-part
  messages can lose the call record of part 1 the same way. Both are planned for 0.18.5.
- A refusal for an unclear hand-off is now refunded after about a minute when the message never arrived inside the
  gateway. A client that retries at once on a nearly empty balance can be refused for lack of credit until then.
- The state record changes no decision in this release.

**Updating.** `fireflo-install update --migrate`, gateway first, then the control panel (see "Updating" in this
README). After the update, run `fireflo env check` to see what your `fireflo.env` is missing. In the gateway's log,
`message.fate mode=shadow` at start and one `send.lanes` line per vendor are expected.

### 0.18.3 with control panel 0.18.3.0

**A vendor that reads its queue again no longer refunds, expires or resends messages it already sent. No schema
change (stays 1.135.0): update from 0.18.2 with `fireflo-install update`, without `--migrate`, gateway first, then the
control panel.** Rollback to 0.18.2 is the binary alone. One new, optional setting. Gateway `e2f64778` (tag
`v0.18.3`), control panel 0.18.3.0 (`28109ee`, tag `v0.18.3.0`). 0.18.3 contains everything in 0.18.2.

**At a glance**

- Database: no change. The gateway reads three tables it already had (`cdr_submit`, `cdr_final`,
  `vendor_queue_expiry`, and the archive views for messages older than 48 hours). Nothing is written or altered.
- Settings: one new key, `smsg.kafka.vendor.headofline.seconds`. Scope: the whole gateway, every vendor. Default 300.
  0 switches the check off. Read at start. It is not listed in the control panel's settings page; the gateway reads it
  from the settings table or the properties file all the same.
- Control panel: 0.18.3.0 differs from 0.18.2.0 in its version only, so the panel and the gateway show as a matched
  pair.
- Only the Kafka backbone is affected.

**Why.** On 2026-12-02 a production gateway and its broker restarted after a storage fault. Four vendors' saved
positions in Kafka were unusable on five of six partitions, so the gateway read 7 to 10 days of each vendor's queue
again. Every one of those messages had been sent. Because they were older than the 24-hour vendor expiry, the gateway
closed each one out as EXPIRED: 2,896,275 messages refunded, each with an EXPIRED receipt. Messages younger than 24
hours would have been sent a second time. While the gateway worked through the re-read, the vendors showed a backlog of
millions and customers were refused with `vendorBacklog`.

**What behaves differently**

- **A message read again is checked before anything is done with it.** Once per read, the gateway asks the call
  records about every message that may have been delivered before. A message that this vendor already accepted, that
  already ended, or that was already closed out is dropped: not sent, not refunded, no receipt, no call record.
  - Log: `kafka.vendor.replay.dropped worker=… records=N total=N`, at most once every ten seconds.
  - Metric: `fireflo_kafka_vendor_replay_dropped_total` per vendor.
- **When the database does not answer, nothing is sent unverified.** Those messages are held, and asked about again
  every five seconds (`kafka.vendor.replay.verify.failed`).
- **The expiry step asks the same question before it refunds**, including for a vendor that no gateway node is
  running (`vendor.expired.skipped`).
- **One unfinished message no longer holds a busy vendor's saved position for good.** If the first unfinished message
  of a partition stays unfinished for `smsg.kafka.vendor.headofline.seconds` while messages behind it are sent, the
  gateway logs it once with where it stopped (`kafka.vendor.headofline.stuck … state=…`), puts it back at the end of
  the vendor's queue, where it is checked as above before it is sent, and lets the saved position move on. Before,
  only an idle vendor was repaired this way.

**Tested**

- Staging, 2026-12-03: 4,000 messages sent through the simulator vendor, 2,000 of them older than a shortened expiry;
  the gateway was stopped, the vendor's saved position moved back to before all of them, and the gateway started.

  | After the rewind | 0.18.3 | 0.18.2 |
  |---|---|---|
  | Messages refunded | 0 | 2,000 |
  | Marked EXPIRED | 0 | 2,000 |
  | Sent to the simulator again | 0 | 2,000 |

  0.18.3 cleared the 4,000 in about ten seconds.
- Full suite: core 2,907, REST 525, app 12, no failures; 0 style violations. 20 of the core tests are new for this
  release.
- Not run live: the recovery of a stuck message, the database being away during a re-read, and a re-read of messages
  older than 48 hours. Those are covered by unit tests only.

**Known in this release**

- A long message is judged by its first part. If the gateway crashes in the instant between part 1 being accepted and
  the other parts going out, those parts are not sent after a re-read. 0.18.2 sent the whole message again.
- A message that was re-routed to another vendor and accepted there is not recognised at the first vendor, and may be
  sent there again after a re-read. It is charged once, as before.
- While a large re-read is being checked, the vendor's lag still counts as backlog, so customers may be refused
  `vendorBacklog` for that vendor until it has caught up. That now takes seconds to minutes, not hours.
- Call records still waiting in the gateway's local write-behind log right after a restart are not seen by the check.
- The test `theFeedWakesOnSettle` fails about one run in six on 0.18.2 as well; it is a timing race in the test.

**Updating.** As for any release without a schema change: `fireflo-install update` without `--migrate`, gateway
first, then the control panel (see "Updating" in this README). After the gateway starts, `kafka.vendor.replay.dropped`
lines for a few records are normal: they are the messages the previous run had in hand when it stopped.

### 0.18.2 with control panel 0.18.2.0

**A refused submit is now never sent and never charged. A submit whose hand-off timed out gets its money and units back
at once instead of after 26 hours. A send that carries a `client_ref` is never sent twice. Schema 1.135.0: update
from 0.18.1 with `fireflo-install update --migrate`, gateway first, then the control panel.** The 0.18.1 binary runs
against 1.135.0 unchanged, so a rollback is the binary alone. No new configuration key. Gateway `6144fa49` (tag
`v0.18.2`), control panel 0.18.2.0 (`3ceba7c`, tag `v0.18.2.0`). 0.18.2 contains everything in 0.18.1.

**Works with OMNI 1.26.1.** OMNI 1.26.1 retries a gateway refusal as a new send, charges every gateway message once,
and matches a hand-off it lost against the gateway's records instead of sending it again. An older OMNI keeps working
against 0.18.2. Its retries are no longer at risk of being sent twice, but it may wait longer before failing a send
the gateway refused.

**At a glance**

- Database: one nullable column, `ingress_outcome_unknown.voided_at`, and a partial index on it (V1.135.0). Nothing is
  rewritten. Update with `--migrate`.
- Settings: none new, none changed.
- Control panel: expects schema 1.135.0. The Refused page names four new reasons: `outcomeUnknown` (new meaning),
  `answerUndelivered`, `clientRefUnchecked` and `clientRefInFlight`.
- Only the Kafka backbone is affected. The in-memory queue never leaves a hand-off unanswered.

**Why.** In a load test on 2026-12-01 the staging server's disk stalled. Three things went wrong with money:
- **Refused, then sent and charged.** The gateway answered SMPP 0x14 (refused) to 300 submits. 83 of them were sent
  about 90 seconds later anyway, and charged.
- **Never answered, then sent and charged.** Hundreds of submits were sent minutes after the customer had
  disconnected, so the customer never got a message id for them.
- **Sent twice under one reference.** 45 OMNI messages were sent twice under the same `client_ref`.

Any customer retrying after these (as it should) got a duplicate and paid twice. Money and units for every such
refusal were held for 26 hours.

**What behaves differently**

- **A submit whose hand-off to the broker timed out** (the 10 s producer delivery timeout) is **cancelled**:
  - its money and units go back before the answer;
  - SMPP answers 0x14 with no message id, like every other refusal;
  - REST, gRPC and platform keep their answers (`503 OUTCOME_UNKNOWN`, gRPC `UNKNOWN`);
  - the router drops the message if the broker writes it late;
  - its `client_ref` is freed, so a retry is a new message.
  - Refused page: `outcomeUnknown`.
- **A submit whose OK could not reach the customer** (the SMPP session closed before the answer) is cancelled the
  same way. The router drops it and refunds it. If it had already been sent, it stays charged, because it was sent.
  - Refused page: `answerUndelivered`.
- **A send with a `client_ref`:**
  - It is refused with the retryable `DB_UNAVAILABLE` answer (REST 503, `Retry-After: 5`) when the gateway cannot
    check that reference. Refused page: `clientRefUnchecked`.
  - It is also refused that way while a first send under the same reference is still in flight after 6.5 s.
    Refused page: `clientRefInFlight`.
  - Before, both cases sent a second copy. A send without a `client_ref` is unaffected.
- **Refunds happen once.** Every refund of a cancelled submit is taken at most once (the `vendor_queue_expiry`
  claim), across restarts and nodes.
- **Refund timing.** A cancellation whose refund could not be taken at once (database down) is settled within about
  15 minutes, not 26 hours. Rows from before this release keep their old meaning and timing.

**Known limits**

- **A late write can still be sent.** If the broker writes a timed-out message and the router sends it before the
  cancellation is known, it is sent although the customer was told it was refused and refunded. The cost falls on
  the gateway, never the customer.
- **A crash can lose a cancellation.** A crash in the milliseconds between the answer and writing the cancellation
  loses it; the refund stands.
- **A dead node can strand a reference.** A `client_ref` whose first send's node died before the message reached a
  vendor stays refused (retryable) until its window passes (24 h).
- **A database outage blocks references.** While the gateway's database is down, every send that carries a
  `client_ref` is refused (retryable).
- **Multi-node installs.** With several nodes, each node learns the others' cancellations within about a second.
  Every install today is single-node.

**Checks.**
- Full suite on the release code: 3,424 pass (core 2,887, REST 525, app 12).
- Database-backed tests on PostgreSQL:
  - money under a slow database: 1,845 timed-out hand-offs, all refused and refunded once, charged = priced exactly;
  - `client_ref` claims, resolver, units refunds: all pass.
- Control panel: 2,045 tests, tsc, eslint.
- The staging load test is to be re-run on this build.

### 0.18.1 with control panel 0.18.1.0

**A platform can switch an SMPP login back on, a switched-off login no longer stays connected, and a reseller's
customer is kept to its own allowed countries. No schema change (1.134.0 on both sides): update from 0.18.0 with
`fireflo-install update` without `--migrate`, gateway first, then the control panel.** Rollback to 0.18.0 is the
binary alone. No new configuration key. Gateway `b0158044` (tag `v0.18.1`), control panel 0.18.1.0 (`0427bdb`,
tag `v0.18.1.0`). 0.18.1 contains everything in 0.18.0.

**Works with OMNI 1.24.1.** OMNI 1.24.1 uses the new capability `login_enable` to hold a business's SMPP logins
back while SMS is held for it and to switch them back on afterwards; on an older gateway it switches nothing off.
It also writes each reseller customer's allowed countries to the gateway, which 0.18.1 now enforces for SMPP
sends. An older OMNI keeps working against 0.18.1 unchanged.

**At a glance**

- Database: no change. Schema 1.134.0 on both sides, no migration, no `--migrate`.
- Settings: none new, none changed.
- Capabilities: `login_enable` (new, always announced).
- Control panel: version only. No new screen or button.

**What is new**

- **Switch an SMPP login back on** (`enableLogin`, capability `login_enable`, in the platform GraphQL API, and
  `POST /manage/accounts/{id}/logins/{systemId}/enable?ref=…` in the signed REST API). It undoes `disableLogin`:
  the login comes back with the same system id and password, so the customer's SMPP client binds again as it was.
  The gateway that takes the call accepts the next bind at once, with no restart; other gateway nodes follow at
  their next configuration check. Calling it for a login that is already on changes nothing and still succeeds.
  It is refused when the login does not exist on that account (or was deleted), when another login was given
  the same system id while this one was off (`SYSTEM_ID_TAKEN`), when the account is archived, and when the
  account belongs to another platform.

**What behaves differently**

- **Switching a login off now ends its live sessions.** Before, a customer already bound with a login stayed
  connected after the login was switched off, until it unbound by itself. Now the gateway that takes the call
  closes those sessions at once, and every other node closes its own at its next configuration check (the log
  shows `credential.switched_off`). This holds however the login is switched off: `disableLogin`, the reseller
  API, the control panel's login switch, or archiving the account. Suspending an account is unchanged: its
  sessions are not closed by this. A client that kept retrying while its login was off may be paused for up to
  30 seconds by the bind back-off after the login is switched back on; it clears by itself.
- **REST `DELETE /manage/accounts/{id}/logins/{systemId}` needs its `ref`.** Without one it answers 400 with the
  code `REF_REQUIRED`, like every other `/manage` route that names an account. Before, it was a 400 with no code.
- **A rate rule on a reseller's customer now restricts it.** A reseller's customer (a units account) is priced by
  its reseller's tariff, and rules on the customer's own account used to be ignored. Now, when a units account
  has any rate rule of its own, it may send only where one of those rules matches the product and destination.
  Anything else is refused at submit, before anything is charged or any unit taken: SMPP `0x418`, REST
  `UNRATED`, recorded as unrated, the same answer a direct customer gets outside its own tariff. A price quote
  and the control panel's message tester show no price there either. The rules never set the price; the
  reseller's tariff still does. A units account with no rule of its own may send anywhere its reseller's tariff
  prices, as before. **Check before updating:** a rule placed by hand on a units account was ignored until now
  and starts restricting it after the update.

**Known**

- A message a vendor accepted and then reported as rejected or undeliverable stays charged, as before. Refusals
  the gateway itself makes after accepting a message are refunded once, units included.
- A country whose numbers sit inside another country's prefix (Canada inside `+1`) is let through when only the
  wider country is allowed, because a rate rule cannot say "not".
- The control panel is unchanged apart from its version.

**How it was checked**

- The full test suite on the commit under the release commit: 3,544 tests, none failing (2,858 core, 525 REST and gRPC, 149 HTTP-level, 12 application). The native binary's smoke test. The control panel's type check, lint and 2,044 tests.
- Live on a staging gateway running a test build of the login switch (an SMPP simulator, a test build of
  OMNI 1.24.1): that run found the reseller's customer accepted for a country it was not allowed, which this
  release fixes. A second run on a test build of the same code (only the version differs) passed: the
  customer was refused when submitting to a country it isn't allowed, nothing was charged, and its allowed countries still sent.
- Not run: the gateway's database-backed test classes (they need a container). The new cases in them compile.

### 0.18.0 with control panel 0.18.0.0

**A platform can now follow every message of its accounts over one gRPC stream, and look at an account before it
takes it over. No schema change (1.134.0 on both sides): update from 0.17.3 with `fireflo-install update`
without `--migrate`, gateway first, then the control panel.** Rollback to 0.17.3 is the binary alone. Six new
configuration keys, every one with a default that needs no setting. Gateway `b7f44973` (tag `v0.18.0`), control
panel 0.18.0.0 (`93fe8e0`, tag `v0.18.0.0`). 0.18.0 contains everything in 0.17.3.

**Nothing changes for an install until a platform uses the new calls.** OMNI 1.22.0 uses both: its Gateway
traffic page needs the gateway capability `grpc_cdr`, and its gateway account mapping needs `account_peek`. An
older OMNI keeps working against 0.18.0 unchanged.

**What is new**

- **Message records over one gRPC stream** (`CdrService.Subscribe`, capability `grpc_cdr`). A platform session
  receives one record per message for every account the platform holds, however the message came in (SMPP,
  REST or gRPC): who sent it, to whom, the price charged and how it ended. Final states that arrive later
  follow on the same stream. The message text and the vendor cost are never sent.
- **It is not a queue.** Each batch carries two cursors. A platform stores them with the records and sends them
  back after a break; the stream starts again where it stopped, and nothing is lost. A record may come twice,
  never zero times.
- **The stream keeps the gateway safe.** Each read covers at most one day of history and uses the read-only
  database pool, not the one that stores messages. Only two such reads run at once on a node. A read that is
  slow does not end the stream: the stream waits, then reads less at a time, and speeds up again on its own.
  The log shows `grpc.cdr.read.slow` when this starts and `grpc.cdr.read.recovered` when it ends.
- **A caught-up stream** checks for new records every 2 seconds and sends an empty "still here" batch every
  10 seconds. New accounts of the platform join an open stream within 30 seconds.
- **A look at an account before a claim** (`peekAccount`, capability `account_peek`). Before a platform takes
  over an account made in the control panel, it can see that account's balance, products, logins (never a
  password or key) and tags, without changing anything. It is refused exactly where the claim itself would be
  refused: an account another platform holds shows nothing.
- **A scheduled REST batch never starts early.** It could start up to one millisecond before its time.

**New configuration keys**

None is in the settings registry yet, so the control panel does not list them: enter one by name (Gateway
settings → Add a key) or in the configuration file. All are read on use, so a change needs no restart. A value
of 0 or less means the default.

| Key | Applies to | Default | What it limits |
|---|---|---|---|
| `smsg.grpc.cdr.poll.millis` | each record stream (set for the whole gateway) | 2000 (100 to 60000) | How long a caught-up stream waits before it looks for new records again |
| `smsg.grpc.cdr.batch.max` | each batch (set for the whole gateway) | 500 (at most 1000) | The most messages, and the most final states, in one batch. A platform may ask for fewer, not more |
| `smsg.grpc.cdr.since.max.hours` | each new stream (set for the whole gateway) | 48 (at most 744) | How far back a new stream, with no cursor, may start. It is also where it starts if the platform names no time |
| `smsg.grpc.cdr.read.timeout.millis` | each database statement of a record read | 2000 (100 to 30000) | How long one statement may run before the database stops it. The stream then waits and reads less at a time |
| `smsg.grpc.cdr.reads.max` | each gateway node, all streams and platforms together | 2 (at most 16) | How many record reads run at once; the others wait their turn. Keep it below the read-only pool's size (4) |
| `smsg.grpc.session.max.cdrstreams` | each gRPC session, on each node | 2 | How many record streams one session may hold open. A third is refused with `TOO_MANY_CALLS`. Streams also count toward the 0.17.3 limits per connection and per client address |

**Known**

- The new keys have no field or help in the control panel yet.
- Final states recorded before schema 1.102.0 carry no account and are not on the stream.
- `peekAccount` shows no currency for an account whose balance was stored without one.
- The control panel is unchanged apart from its version.

**How it was checked**

- The full test suite on the release commit: 3,495 tests, none failing (2,819 core, 518 REST and gRPC, 146 HTTP-level, 12 application). The native binary's smoke test. The control panel's
  type check, lint and 2,044 tests.
- Live on a staging gateway running a build of this code (an SMPP simulator, a test build of OMNI):
  - Record stream: seven start points from 10 minutes to 48 hours back, each caught up within about 2 seconds,
    heartbeats every 10 seconds, and no slow-down of message storage. Two streams at once both ran; a third on
    the same session was refused `TOO_MANY_CALLS`.
  - Resume: a stream stopped part way and resumed from its cursors gave every record once, with no gap.
  - Every record OMNI showed matched the gateway's, by count and by id, for SMPP, REST and OMNI sends.
  - `peekAccount`: the platform's own account showed every fact, a made-up id answered not found, accounts held
    by others answered owned with nothing shown, and a control-panel account answered unowned with its facts.
- Not run: the gateway's database-backed test classes (they need a container).

### 0.17.3 with control panel 0.17.3.0

**Security: seven fixes from an audit of the REST, gRPC and platform APIs. No schema change (1.134.0 on both
sides): update from 0.17.2 with `fireflo-install update` without `--migrate`, gateway first, then the control
panel.** Rollback to 0.17.2 is the binary alone. Seventeen new configuration keys, every one with a default
that needs no setting on a single-host install. Gateway `eb901a47` (tag `v0.17.3`), control panel 0.17.3.0
(`9e9b122`, tag `v0.17.3.0`). 0.17.3 contains everything in 0.17.2.

**Read before updating: four changes can stop something that works today**

| If your install has | After the update | What to do |
|---|---|---|
| A proxy on **another host** in front of the REST or gRPC port, with proxy forwarding on | Every caller appears as the proxy: allowed-address lists fail, tokens bind to the proxy, fail2ban can ban it | List the proxy in `smsg.restapi.proxy.trusted`. The log line `proxy.untrusted` names the address to add |
| Callbacks (`dlr-url`, batch callbacks, a connector's MO target) to a **private or loopback address** | They are refused; a send carrying such a URL gets 400 where it got 200 | List the network in `smsg.webhook.private.allowed` (for an application on the gateway's own host: `127.0.0.1/32`) |
| Scripts calling REST `/manage` **without a `ref`** (`/token`, top-ups, debits, account read, tags, an account's quote) | 400 `REF_REQUIRED`; 404 for an account that does not carry the caller's reference | Send the account's reference. OMNI already does on every call |
| A vendor bound over **TLS** by IP address, or by a name its certificate does not carry | The bind fails the TLS handshake | Dial the vendor by its certificate's name, or set `ssl.verify.hostname=false` for that vendor |

A proxy on the gateway's own host, forwarding off, callbacks to public addresses, and vendors without TLS or
with a public certificate for the configured name: nothing changes.

**What was fixed**

- **Forwarded client addresses are believed only from your own proxies.** `X-Forwarded-For` and
  `X-Forwarded-Proto` (REST, gRPC) and an SMPP PROXY-protocol header were believed from any peer, so a client
  reaching the port directly chose its own address. They are now read only when the peer is loopback or a
  listed proxy; from anyone else the peer itself is the caller.
- **An over-long `X-Forwarded-For` keeps its right-hand end.** It was cut to its first 512 characters while the
  client address is counted from the right, so padding the header put a client-chosen address in the proxy's
  place.
- **A callback URL is judged when the message is accepted.** A URL the gateway would never call is refused
  with 400, code `CALLBACK_URL_REFUSED` (gRPC `INVALID_ARGUMENT`), where it was accepted and its receipt
  silently dropped. Only `http` and `https` are ever called. Never reachable, whatever is configured:
  link-local addresses (which hold the cloud metadata service), the unspecified address, and the gateway's
  own listening ports. A followed redirect is checked at each hop, at most 5 hops.
- **A platform reference is a boundary.** A platform is in scope only for an account carrying exactly its
  reference, on every platform GraphQL field and on REST `/manage`. An account with no reference belongs to
  no platform until it is claimed. A platform can create a child account only under a parent carrying its
  own reference.
- **TLS to a vendor checks the host name.** The certificate was checked for its chain and never for its
  name, so any valid certificate was accepted. A private CA can now be given in a truststore per vendor.
- **gRPC calls held open are capped** per session, per connection and per client address; over a cap the
  extra call is closed with `RESOURCE_EXHAUSTED`, code `TOO_MANY_CALLS`.
- **A reseller's account writes are capped**: accounts per reseller, logins per account (409 `LIMIT_REACHED`)
  and writes per minute (429 `RATE_LIMITED` with `Retry-After`). Concurrent writes share one configuration
  reload; a write still returns only after its change is live.

**New configuration keys**

None is in the settings registry yet, so the control panel does not list them: enter one by name (Gateway
settings → Add a key) or in the configuration file.

| Key | Applies to | Default | What it sets |
|---|---|---|---|
| `smsg.restapi.proxy.trusted` | the gateway | empty (loopback only) | The proxies whose forwarded-address headers are believed on the REST port: addresses or CIDR blocks |
| `smsg.grpc.proxy.trusted` | the gateway | unset (follows the REST list) | The same for the gRPC port |
| `srv.proxy.trusted` | one SMPP listener | empty (loopback only) | The proxies whose PROXY-protocol header is believed on that listener |
| `smsg.webhook.private.allowed` | the gateway | empty (no non-public target) | The non-public networks a callback may reach. Replaces `smsg.webhook.private.targets=allow`, which still works for private ranges but no longer opens loopback |
| `smsg.manage.claim.enabled` | the gateway | `true` | Whether a platform may claim an account that carries no reference. `false` closes it once every platform has claimed what it runs |
| `ssl.verify.hostname` | one vendor | `true` | Whether that vendor's certificate must name the host it is dialled by |
| `ssl.truststore.path`, `.password`, `.type` | one vendor | empty (the JVM's truststore) | A truststore holding that vendor's CA or certificate |
| `smsg.grpc.session.max.subscribes` | each gRPC session | 4 | Receipt streams one session may hold open at once |
| `smsg.grpc.session.max.pulls` | each gRPC session | 8 | Long-poll pulls one session may have waiting at once |
| `smsg.grpc.session.max.sendstreams` | each gRPC session | 16 | Send streams one session may hold open at once (messages inside a stream are not counted) |
| `smsg.grpc.connection.max.calls` | each gRPC connection | 1000 | Calls of any kind open at once on one connection |
| `smsg.grpc.ip.max.streams` | each client address | 256 | Receipt streams, pulls and send streams open at once from one address, all sessions together |
| `smsg.reseller.max.children` | each reseller | 500 | Live accounts one reseller may hold (archived not counted). It limits creating accounts, not traffic |
| `smsg.reseller.max.logins.per.account` | each reseller's account | 50 | Logins one such account may have (disabled ones counted) |
| `smsg.reseller.writes.per.minute` | each reseller, per node | 120 | Account-management writes in one minute (create, change, password, recharge, withdraw). Reads and message traffic are not counted |

The gRPC and reseller limits are read on each use, so a change needs no restart.

**Known**

- The new keys have no field or help in the control panel yet.
- A callback's address is checked and then connected to through the JVM's resolver cache; the check is not
  pinned to the connection. An egress firewall remains the real close for callbacks.
- The answers 409 `LIMIT_REACHED` and 429 `RATE_LIMITED` are not yet in the OpenAPI contract.
- The control panel is unchanged apart from its version.
- While the deprecated `smsg.webhook.private.targets=allow` is set, a callback can still reach other services
  on the gateway's own host through that host's private network address; only the gateway's own ports are
  refused there. Move to `smsg.webhook.private.allowed` and list only the networks callbacks need.
- A callback host written in a form that does not resolve when the message is accepted (a hexadecimal
  address, for example) passes that check; the send-time check then refuses it, so nothing is called, but
  the send was answered 200.

**How it was checked**

- The full test suite on the release commit: 3,433 tests, none failing (2,805 core, 470 REST and gRPC, 146
  HTTP-level, 12 application), with new tests for every fix. The native binary's smoke test. The control
  panel's type check, lint and 2,044 tests.
- Live on a staging gateway running this release's Java build (Kafka mode, an SMPP simulator):
  - Callback URLs: 17 refused forms (other schemes, loopback in five spellings, link-local, the unspecified
    address, the gateway's own four ports) on REST send, a batch's `callback_url`, a batch message's
    `dlr-url` and gRPC `Send`: every one refused with `CALLBACK_URL_REFUSED`; a public address and an allowed
    private one accepted.
  - Platform reference: no `ref` answered 400 `REF_REQUIRED`, and a made-up, foreign, unmarked or missing
    account the same 404, on `/token`, top-ups, debits, account read, tags and quote; the account's own
    reference worked. A reference prefix containing `_` or `%` matched nothing.
  - gRPC caps: the 5th receipt stream, 9th pull and 17th send stream on one session refused
    `TOO_MANY_CALLS`; closing one let a new one open.
  - Reseller write limit: 120 writes answered 200, the 121st 429 `RATE_LIMITED` with `Retry-After`; reads
    not counted.
  - Forwarded addresses, with forwarding off: forged headers from a direct caller were not believed.
  - Still working: 20 of 20 SMPP submits accepted with their receipts, a REST send, a platform sending over
    gRPC (5 of 5 delivered), the control panel.
- Not shown live, covered by unit tests only: the vendor TLS host-name check (no TLS vendor on staging), the
  account and login caps, and trusted proxies with forwarding on.
- Not run: the gateway's database-backed test classes for the reseller API and batch callbacks (they need a
  container).

### 0.17.2 with control panel 0.17.2.0

**A submit waits for its credit instead of being refused. Schema 1.134.0 (one migration: two rows in the
settings registry, no table, no column): update with `fireflo-install update --migrate`, gateway first, then
the control panel.** Two new configuration keys, both with defaults that need no setting. A 0.17.1 gateway
runs against schema 1.134.0 unchanged, so a rollback is the old binary alone. Gateway `9db9f0fe` (tag
`v0.17.2`), control panel 0.17.2.0 (`67ba154`, tag `v0.17.2.0`).

**Why**

Found on a customer's direct SMPP traffic: batches of about 1,000 submits a second every 30 seconds, with a
quarter to a third of each batch refused "credit could not be reserved in time" while the database answered
in 2 ms. Credit is reserved from the database in blocks and spent in memory; a submit that found the block
in hand empty was refused when the next block had not landed within 2 seconds (at once on 0.15.6 and
earlier), and refused at once when the last reservation could not reach the database. A busy or slow
database therefore cost the customer submissions, and the refusal shared the queue-full status.

**A funded account's submit is held until its credit is reserved**

- It waits up to `smsg.balance.park.seconds` on SMPP (new; gateway-wide; the longest a submit waits for its
  account's credit; default 10, from 1 to 30; keep it below your customers' SMPP response timer) and up to 5
  seconds of it on REST, gRPC and platform sends.
- While submits wait, a reservation that fails or lands short is retried, after 250 ms doubling to 2 s. When
  the database connection itself is failing, one such retry runs at a time across all accounts, so the node
  heartbeat always keeps a connection; a failure particular to one account does not hold others up.
- Nothing is charged or sent before its credit is reserved; a balance still never goes below zero.
- `smsg.balance.block.seconds` sizes blocks as before and no longer sets the wait.

**The refusals that remain each have their own name and answer**

| Case | Recorded as | SMPP | REST | gRPC / platform |
|---|---|---|---|---|
| Credit not confirmed within the wait | `creditPending` | `conf.status.creditPending` (new, per listener), default `0x58`; was `0x14` | `503`, code `CREDIT_PENDING`, `Retry-After: 2` | `UNAVAILABLE` / `CREDIT_PENDING`, retry after 2 s |
| Too many of the account's messages already waiting (10,000 per account, 100,000 per gateway) | `creditQueueFull` (new) | `0x14` | `503`, as a full queue | as a full queue |
| A real full queue | `queueFull` | `0x14` | unchanged | unchanged |

The text says the cause: "Your credit could not be confirmed within 10 s (the database did not answer);
nothing was charged. Send it again." REST, gRPC and platform refusals for credit are now recorded as
`creditPending`; they were recorded as `queueFull`.

**Also fixed**

- **Every refusal at the door is recorded.** A refusal made before a message has an id (a stop's `0x58`
  above all) was stored with an empty id, and since 0.15.1 two such refusals in the same microsecond were
  stored as one row. Measured at a stop under load on 0.17.1: 42 of 846 rows lost. Nothing was charged for
  them; only the record was missing.
- **At a stop, submits waiting for credit are answered before the listeners unbind** (`0x58`, uncharged,
  recorded `shuttingDown`); those answers used to be lost.
- A repeat of a `client_ref` that arrives while the first attempt is still waiting for its credit is
  answered from the first (the in-flight wait is 6.5 s, was 2 s).
- The installer's help, the installing guide and the changelog use a generic example tenant (`acme`).
- The warning `balance.credit.pending` names every refusal, and "Failed to reserve credit" carries its stack
  once per run of failures.

**What an install notices**

- An SMPP customer refused for credit not confirmed in time sees `0x58` where it saw `0x14`. To keep `0x14`
  on a listener, set `conf.status.creditPending` to `0x14` there.
- A platform client can receive the new send status `CREDIT_PENDING`; REST clients get a `code` and a
  `Retry-After` on this 503.
- The Refused page and reports on `cdr_rejected.reason` show `creditPending` for REST and gRPC rows that
  read `queueFull`, and the new `creditQueueFull`.
- The control panel shows "Longest wait for credit" on Gateway settings and "Status when credit is not
  confirmed in time" on a listener's Failure handling.

**Known**

- By default `0x58` on SMPP now means either the rate limit or credit not confirmed in time; the recorded
  reason (`throttled` or `creditPending`) tells them apart.
- A request-path send can take about 10.5 s in one rare case (its charge was taken and the answer is late on
  a stalled host).
- Units accounts wait and are refused exactly as in 0.17.1, except that at a stop they too are answered as
  the stop.
- Not changed by this release: a submit answered "outcome unknown" (the hand-off to Kafka timed out on an
  overloaded host) is charged and refunded later by the resolver. On an overloaded staging box 866 such
  submits were still unrefunded 100 minutes later.

**How it was checked**

- The full test suite (3,238 tests), with new tests for the hold, the retry, the caps, the stop, the
  codes and the recording fix; an independent review of the balance engine, with every finding fixed.
- Database-backed tests on PostgreSQL: 19 of 19 for the credit hold, the shutdown order and the migration.
  Two account-tags tests fail the same way on 0.17.1 (one compares version numbers as text, one needs
  routing data the scratch database lacks).
- End to end on a staging gateway in Kafka mode with an SMPP simulator: 3 × 500/s after idle, 15,000 of
  15,000 accepted; the balance row locked 8 s, every submit accepted after the lock; locked 15 s, the waiting
  submits refused `0x58` and recorded `creditPending`, sending resumed by itself; a stop mid-wait, 194
  answers and 194 records; a REST repeat answered as a duplicate; the REST 503 with its code and header; a
  listener set to `0x14` and back. The charge equalled accepted × price in every credit scenario.
- Not shown cleanly: 1,000/s on that staging box, which stalls at that rate for reasons unrelated to credit.

### 0.17.1 with control panel 0.17.1.0

**Two fixes found on an overload test of 0.17.0. No migration (schema stays 1.133.0): upgrade with
`fireflo-install update`, without `--migrate`.** No new configuration key. The control panel changes only its
version. Neither fix changes what a customer is charged, and neither fault is new in 0.17.0. Gateway
`38226e9a` (tag `v0.17.1`), control panel 0.17.1.0 (`6b8aadc`, tag `v0.17.1.0`).

**A stalled router clears a hanging transaction itself (Kafka mode)**

A Kafka transaction can be left *hanging* on the router group's offsets — typically after a broker starved of
memory or disk. The broker never ends it, the group's offsets stay unreadable, and the router partitions that
need them stop: their messages are accepted and charged but not sent, until someone runs
`kafka-transactions.sh find-hanging` and `abort` on the broker. The router's own recovery replaced its
producer, which cannot end a transaction the broker has lost track of.

The recovery now finds such a transaction and aborts it, with the same test `find-hanging` applies; a
transaction the broker still tracks is left alone. It logs `kafka.router.hanging.aborted` (one line per
transaction) and counts `fireflo_kafka_router_hanging_aborted_total`. It needs Kafka 3.0 or later; where ACLs
are on, the gateway's principal needs `Describe` and `Write` on `__consumer_offsets`, `Describe` on
transactional ids and `ClusterAction`. Without them it logs `kafka.router.hanging.failed` and the manual step
in the troubleshooting guide applies as before.

**A message a vendor accepted twice is priced on one record (Kafka mode)**

When a vendor answers a submit after `request.tout` and the retry has already gone, the vendor accepts both
copies — the documented case in which a message may arrive twice. The customer was always charged once, but
both call records could carry the price, so revenue, margin and postpaid figures read from the records
counted the message twice. Now only the first acceptance carries the price. Records already written are not
changed. A vendor that produces `smpp.submit.resp.late` lines still needs a longer `request.tout`.

**How it was checked**

- The full test suite (3,333 tests), with new tests for both fixes.
- Against a real Kafka broker: the gateway finds an open transaction on the right offsets partition and
  leaves it alone while the broker still tracks it.
- Not checked against a real hanging transaction: one cannot be made on purpose. If the broker refuses the
  abort, the gateway says so in its log and the manual step still works.
- The build ran on a staging gateway in Kafka mode before release.

### 0.17.0 with control panel 0.17.0.0

**Account tags for routing, pricing and filters. Schema 1.133.0 (two new, empty tables): upgrade with
`fireflo-install update --migrate`.** Control panel 0.17.0.0 expects schema 1.133.0, so update the gateway
first. No new configuration key. Nothing behaves differently until a tag is made, put on an account and named by
a rule or a price. Rolling back is the previous binary and control panel; the two tables can stay. Gateway
`8f57ae25` (tag `v0.17.0`), control panel 0.17.0.0 (`78d7aa8`, tag `v0.17.0.0`).

**One manual step when the control panel writes through its own database role.** The migration grants the
panel's roles nothing, because their names are an installation's own. After the update, as the owner of the
tables:

```
GRANT SELECT, INSERT, UPDATE, DELETE ON app_tag, app_account_tag TO <the panel's writing role>;
```

An installation whose panel connects as the tables' owner needs nothing. Without the grant the Tags page shows
a permission error; messages are unaffected.

**What a tag is**

A name the operator puts on accounts — "otp", "premium", "bank". An account can carry several. Only the
operator sets them: resellers and customers never see or change tags. A reseller's units sub-account also
carries its parent's tags, so tagging a reseller covers its customers. Database configuration only: with
configuration in files there are no accounts to tag and a rule on a tag matches nothing.

**Where a tag can be used**

- **Routing rules, price rules and named filters**: a new condition, "Account tag" — has this tag, has all of
  these, has any of these, has no tag, and each negated. So a rule that sends to a preprocessor can use it too.
- **Prices**: a new "Tag prices" level between an account's own prices and the default. The order is the
  account's own price, then its tags' prices, then the default. When an account has several tags with prices,
  the tag higher in the Tags list wins. The rate quote, the tester and an account's tariff page show which
  price applies and why.
- **Lists and reports**: filter accounts, usage and messages by tag. The filter reads the tags an account has
  now; a message does not record the tags its account had when it was sent.

A change to a tag or to who carries it is adopted at the next configuration poll (within 30 seconds), and
bound SMPP sessions are re-priced. The licence rule for configuration changes applies as for any change.

**Control panel 0.17.0.0**

- **Tags page** beside Filters: label, description, colour, order, enabled, how many accounts carry it and
  which rules, filters and prices name it. A tag still named somewhere cannot be deleted. A disabled tag
  matches nothing and prices nothing but stays on its accounts.
- Tags picker on an account, a Tags column and filter in the accounts list.
- "Account tag" in the guided conditions of the filter wizard, route rules and price rules; picking a tag
  where a filter is chosen adds the condition for you.
- "Tag prices" in pricing.
- Fixed: a duplicate price rule is found whatever order its conditions are in.
- Fixed: a bad filter on the usage API answers 400 with its reason, not 500.

**For integrations**

- Platform API (capability `account_tags`, announced with database configuration): `tags`, `Account.tags`,
  `Account.effectiveTags`, `accounts(tag:)`, `setAccountTags` (add and remove, never replace),
  `ProvisionInput.tags` (applied only when the account is created).
- Management REST: `tags` on `GET /manage/accounts/{id}`, `PUT /manage/accounts/{id}/tags`.
- The reseller API is unchanged. Preprocessors may be sent the read-only field `tags`.

**Also changed**

- A units sub-account is quoted the price it is charged: the quote and the tester price it as its paying
  parent, which is what the charge has always used.

**How it was checked**

- The full test suite (3,322 tests), with new tests for every condition form, the price order, adoption and
  the API.
- On a staging rig: the migration, assignment, all condition forms, the price order, SMPP re-pricing, and bad
  rules refused with the old configuration kept. At 300 messages a second (the rig's limit) no case with tags
  was slower than the same case without. 3,000 a second with tags has not been measured.
- The control panel's tag screens in a browser: 23 new cases (the Tags page, tags on an account, the "Account
  tag" condition in filters, route rules and price rules, tag prices and their order, tag filters on Usage
  and Messages), each checked against what the gateway then routes and charges; and the whole existing
  browser suite as a regression check.

### 0.16.5 with control panel 0.16.5.0

**A fix to how a long message is recorded. No schema change (1.132.0, unchanged): upgrade from 0.16.2,
0.16.3 or 0.16.4 with `fireflo-install update` without `--migrate`**; from 0.16.0 or 0.16.1 with
`--migrate` (1.131.0 → 1.132.0, as for 0.16.2 — read the 0.16.2 notes below first). Coming from 0.16.3 or
older, read the 0.16.4 notes too: that release refuses a few things on purpose. Rolling back to 0.16.4 is
the previous binary. Gateway `09477b3e` (tag `v0.16.5`), control panel 0.16.5.0 (`3f604fc`, tag
`v0.16.5.0`), which changes nothing but its version. No new configuration key.

**What was wrong**

A long message — one sent in two or more segments — has one record in the message list, written when its
first segment is accepted by the vendor, with the price for all segments. Sometimes that record was
written with **no price and no currency** (and no cost), and its margin shown as unknown, although the
vendor had accepted the message.

- **When:** the vendor answered a later segment before the first one, or the first segment was throttled
  and accepted on a retry after a later one. With vendors that answer in order it never happened.
- **The customer was charged correctly**, once, when the message was accepted. Balances and the ledger
  were right.
- **What was lost** was that message's price and cost in the message list, in exports, and in the revenue
  and margin figures.
- In every release from 0.15.1 to 0.16.4.

**What changes in 0.16.5**

- A long message's record carries its price and currency whichever segment the vendor answers first.
- The log line `message.submit.accepted.again billed=false` is no longer written for every long message.
  It was a warning about a message "accepted twice", logged once for each later segment of each long
  message. It now appears only when a message really was accepted twice.

**Records already written**

The update does not change them. To count the affected records on an installation:

```
SELECT count(*) FROM cdr_submit WHERE part_count > 1 AND price IS NULL AND submit_status = 0;
```

Those messages were charged at the time; only the record lacks the amount.

**How it was checked**

- A new test for "segment 2 accepted before segment 1": it fails on 0.16.4 (the record has no price) and
  passes on 0.16.5. Tests for segments accepted in order and for a first segment accepted twice.
- The full test suite (3,157 tests).
- On a staging gateway, 120 two- and three-part messages sent over SMPP: every one recorded once, with
  price and currency, and charged once. The staging vendor answers in order, so the out-of-order case
  itself is covered by the test, not by a live run.

**Who needs it**

Any installation on 0.15.1 or newer that sends long messages to vendors which answer segments out of
order or throttle — in practice, most real vendor connections.

**Control panel 0.16.5.0:** version only.

### 0.16.4 with control panel 0.16.4.0

**A security release. No schema change (1.132.0, unchanged): upgrade from 0.16.2 or 0.16.3 with
`fireflo-install update` without `--migrate`**; from 0.16.0 or 0.16.1 with `--migrate` (1.131.0 →
1.132.0, as for 0.16.2 — read the 0.16.2 notes below first). Rolling back to 0.16.3 is the previous
binary and the previous panel. Gateway `07674633` (tag `v0.16.4`), control panel 0.16.4.0 (`943ab2a`, tag
`v0.16.4.0`), which keeps `EXPECTED_SCHEMA_VERSION` 1.132.0. No new configuration key.

Upgrade the gateway and the control panel together. **Read "What you will notice" first**: a few things
that used to work are now refused on purpose.

**Gateway**

- **No example login is live.** The sample logins in `conf.example/credentials.yml` are commented out.
  A login whose password or key still starts with `REPLACE_WITH_` is disabled when the file is loaded,
  with an ERROR line `credential.disabled` naming it. `fireflo verify` fails while one is left.
- **The preprocessor folder and interpreters are set on the gateway host only.**
  `smsg.preprocessor.dir`, `.python`, `.java` and `.bash` are read from the host's own file or
  environment; a value in the configuration database is ignored, with a warning naming the key. The
  on/off and "editable" switches are unchanged.
- **A wrong token is recorded.** A wrong or missing read token on `GET /q/metrics`, and a token the
  operator API on the ops port did not accept, are written to `auth-failed.log` like any refused login,
  so fail2ban can act on it. The control panel's Security page shows them as "Metrics" and "Ops port".
- **One answer for every refused login.** An SMPP bind answers `ESME_RINVPASWD` (0x0E) for an unknown
  system id, a name that is not an SMPP login, an address that is not on the login's allowed list, and
  a wrong password alike. It used to answer 0x0F or 0x0D for the first three, which told a caller which
  names exist. The HTTP API gives one status and one body for all of them. The real reason is still in
  `auth-failed.log` and on the Security page.
- **Passwords inside a longer value are masked** in the configuration views of the operator API (a
  database or broker address that carries its password), not only keys named as secrets.
- **A capture does not carry bind passwords.** In a client watch's pcap file the password of a bind is
  written as asterisks; the rest of the capture is unchanged.

**Control panel 0.16.4.0**

- **Preprocessor settings:** the folder and interpreter fields are refused for everyone, with a message
  that they are set on the gateway host. The two switches need an admin.
- **A reseller cannot act on its own account** through the customer-management screens: changing its
  own credit, billing mode or suspension answers "not found".
- **Admin only:** pcap and capture downloads, the gateway configuration file viewer, the diagnostics
  bundle, and "Copy text" on connection instructions (each copy is recorded in the audit log).
- **Sign-in limits** keep counting under load instead of resetting, and an unknown client address no
  longer locks everyone out together. Set `TRUSTED_PROXY_HOPS` so the panel can see client addresses;
  it warns at startup when it cannot.
- **The operator login from environment variables** (`OPERATOR_USERNAME` / `OPERATOR_PASSWORD`) works
  only when no configuration database is set.
- **Sessions last 12 hours** and renew while in use. The panel sends the HSTS header on HTTPS.
- **Updated libraries:** Next.js 16.4.6, sharp 0.35.5, nodemailer 10.6.0.
- The panel source in the release no longer carries its test suite, design mock-ups or internal notes.

**What you will notice**

- **An example login left in `credentials.yml`** stops working, and `fireflo-install update` ends "did
  not verify" until the line is removed or given a real password. Check before updating:
  `grep -n REPLACE_WITH_ /etc/fireflo/credentials.yml` (your configuration folder, if it is elsewhere).
- **A preprocessor folder or interpreter set in the database** is ignored; the host's value, or the
  default folder, is used. Set it in the host's configuration.
- **SMPP clients that tell refusals apart by code** see 0x0E where they saw 0x0F or 0x0D.
- **A monitor polling `/q/metrics` without its token** leaves a line in `auth-failed.log` each time and
  can be banned by fail2ban. Give it the token.
- **Operators (not admins)** lose the downloads, the configuration viewer, diagnostics and the password
  copy listed above.
- **A panel with a configuration database that still signed in with `OPERATOR_PASSWORD`** can no longer
  do so. `fireflo-panel-install update` moves that account into the database; or add one with
  `fireflo user add --email … --role admin --generate`.
- **Everyone is signed out after 12 hours without use.**

**How it was checked**

- The full gateway test suite (3,154 tests) and the control panel's (2,016), with new tests for each
  change above.
- On a staging gateway: the bind answers for an unknown login, a wrong password and an HTTP-only name;
  the recorded lines for wrong tokens on both ports; one body for refused HTTP logins.
- The end-to-end suite of the control panel and gateway together (385 automated cases): no case that
  passes on 0.16.3 fails on 0.16.4.
- The native binary's start-up checks.
- Not exercised on a live installation: the address-restricted bind refusal, the database-set
  preprocessor keys, and the control panel's signed-in screens.

### 0.16.3 with control panel 0.16.3.0

**A fix to how a message waits for its credit or units. No schema change (1.132.0, unchanged):
upgrade from 0.16.2 with `fireflo-install update` without `--migrate`**; from 0.16.0 or 0.16.1 with
`--migrate` (1.131.0 → 1.132.0, as for 0.16.2 — and read the 0.16.2 notes below first, since that
release changes how a send with no `coding` is sent and counted). Rolling back to 0.16.2 is the previous
binary. Gateway `c178b87e` (tag `v0.16.3`), control panel 0.16.3.0 (`3070cf8`, tag `v0.16.3.0`), which
keeps `EXPECTED_SCHEMA_VERSION` 1.132.0 and changes nothing but its version. No new configuration key,
nothing an existing deployment has to set.

**What was wrong**

When an account's credit block or units block is not in hand, a message waits a moment for the next one:
it is parked, and a background step answers it — charged, or refused. The request waiting on that answer
gives up after the park time. If the background step had already taken the message off the queue but
had not yet delivered its answer, the request waited another half second and then failed with an
internal error (`parked credit charge was answered but not completed`).

- **It was seen once**, on a staging server that was overloaded and swapping, on a send over gRPC. That
  time the late answer was a refusal, so nothing was taken.
- **The risk:** had the late answer been a charge, the money or the units would have been taken for a
  message that was never sent, and nothing gave them back.
- It needs a server stalled for more than half a second at exactly that moment. It affects sends over
  the HTTP API, gRPC and the platform API; it has been possible for money since 0.15.7 and for units
  since 0.16.0. SMPP does not wait this way and was never affected.

**What changes in 0.16.3**

- A request whose message the background step has taken now waits up to 5 seconds for the answer. The
  step always answers what it took.
- If the answer still has not come, the request is refused as "pending", uncharged — the ordinary
  "send it again shortly" answer (HTTP `503`, gRPC `UNAVAILABLE`), not an internal error. When the answer
  does land, a charge in it is given back at once.
- The background step delivers its answers before it writes its warning to the log; a slow log write
  was part of what delayed the answer.

**What you may see in the log**

- ERROR `balance.park.late`: a request gave up on an answer that was more than 5 seconds late. The
  message was refused uncharged. The server is stalling: look at CPU, swap and the log disk.
- WARN `balance.park.late.refunded`: the late answer was a charge, and it was given back.
- ERROR `balance.park.late.refund.failed`: a late charge could not be given back. This should not
  happen; send the line to support.

**How it was checked**

- New tests for a late answer that is still taken, a late charge given back exactly once, a late
  refusal that gives nothing back, and the ordinary give-up.
- The full test suite (3,130 tests), and the units tests against a real PostgreSQL.
- Not reproduced on a live installation: it needs a stalled server. The staging allowance was checked
  after the original incident and added up exactly.

**Who needs it**

Any installation on 0.15.7 or newer that takes traffic over the HTTP API, gRPC or the platform API —
which includes every installation OMNI sends through. It matters most on servers that run close to
their memory or disk limits.

**Control panel 0.16.3.0:** version only.

### 0.16.2 with control panel 0.16.2.0

**A message sent with no coding goes as Unicode when its text needs it. Schema 1.131.0 → 1.132.0:
upgrade from 0.16.0 or 0.16.1 with `fireflo-install update --migrate`** (on a Kafka install `--migrate`
on the first node and `--no-migrate` on the others). The migration adds one settings-registry row and
nothing else: no table, no column, nothing rewritten. Gateway `edf993a3` (tag `v0.16.2`), control panel
0.16.2.0 (`7df5280`, tag `v0.16.2.0`), which expects schema 1.132.0: update the control panel with the
gateway, or it reports the schema newer than it expects. Rolling back to 0.16.1 is the previous binary;
0.16.1 runs against 1.132.0 unchanged.

**What was wrong**

The gateway never chose an alphabet. A `POST /secure/send` or `/secure/sendbatch`, a gRPC `Send` or
`SendStream`, or a platform send that named no `coding` was sent in the default (GSM) alphabet whatever
its text held, and every character that alphabet lacks went to the carrier as a question mark. A
99-character message in Hindi arrived as 99 question marks, and was counted as one part where a
readable Unicode message of that length is two.

**What changes in 0.16.2 — a behaviour change**

- A message with no `coding` whose text has a character the GSM alphabet cannot carry — another script,
  an emoji, a curly quote, a non-breaking space — is sent as Unicode (UCS-2, coding 8). It arrives
  readable.
- It is then counted, priced and charged as Unicode: 70 characters in a single message and 67 in each
  part of a longer one, instead of 160 and 153. **Such messages take more parts, and cost more, than they
  did** — what a readable message of that length always needed.
- Text that fits the GSM alphabet is unchanged.
- A `coding` the caller names is always kept, `0` included; in a batch, a `coding` in `globals` counts as
  named for every message.
- `GET /secure/rate` and the control panel's message tester count the same way, so a quote matches the
  send.
- SMPP is not affected: an SMPP client always names its own `data_coding`.

**The setting**

`smsg.restapi.coding.autodetect` — platform-wide (HTTP API, gRPC and the platform send), on by default,
changed from the control panel's Gateway settings page ("Send Unicode automatically") and read on every
send, so no restart. Off, a send with no `coding` goes out in the default alphabet as it did before
0.16.2.

**Before you update: tell the customers it affects**

A customer whose API integration sends non-GSM text without `coding` will see part counts and charges
rise for those messages. The gateway's customer-notices guide has the query that lists the accounts to
tell (those whose HTTP or gRPC traffic went out in the default alphabet in the last 30 days — the
candidates; the record does not keep enough to say which texts were affected) and the notice to send.
If you need time, update and switch the setting off, tell them, then switch it on.

**Also in 0.16.2**

- The published API documents no longer declare `coding` with a default of 0. A client generated from
  them would always send 0, which is kept as named, so it would never get Unicode automatically. The
  field itself is unchanged.
- `fireflo load` decides between GSM-7 and Unicode from the same tables the gateway encodes with.

**Control panel 0.16.2.0**

- "Send Unicode automatically" on the Gateway settings page, under the HTTP API.
- "Test a message", Pricing: under the message text, what it is as you type — "Unicode · 99 characters
  · 2 parts".

**How it was checked**

- The full test suite (3,126 tests) and the migration and platform tests against a real PostgreSQL.
- On a staging installation, sent through the platform API with no coding named: Hindi went out as
  Unicode in two parts; the same text with `coding: 0` named stayed as named; English stayed in the
  default alphabet; a curly apostrophe went as Unicode.
- Not checked on a live installation: the setting switched off, and a customer login over plain HTTP.
  Tests cover both.

### 0.16.1 with control panel 0.16.1.1

Same gateway (`4603b4de`, tag `v0.16.1`, schema 1.131.0); the tarballs carry the newer control panel
(`46321b8`, tag `v0.16.1.1`). Install or update as for any 0.16.1 build; `fireflo-panel-install update`
brings an existing panel to it. No schema change, no configuration key, nothing to set.

**What changes in control panel 0.16.1.1**

- **Long instructions move behind an info button.** The explanation under a setting's label is
  written to be complete, and in a settings row's narrow column it could run to ten or fifteen lines
  and push the value it explained off the screen. The page now shows one short line saying what the
  setting is, with an info button beside the label that opens the full text, unchanged. This covers
  the Gateway settings page, listener and vendor settings, and the login, account, product,
  sender ID, template, portal registration and call-record archive forms: 75 instructions.
- **Rate and limit fields answer four questions.** For a field that sets how fast or how much someone
  may send — a listener's Throughput limit and Default rate ceiling, a vendor's Throughput and backlog
  limits, the HTTP default rate limit, an account's own rate on a port, a units account's speed
  limits — the popover shows Scope, What it limits, Precedence and Over the limit, one under the
  other, instead of a paragraph.
- **Gateway settings:** the "More / Less" link that expanded a hint inline is now the same popover, so
  opening an explanation no longer moves the rows below it.
- A help text that still runs past two lines is cut there and gets the info button by itself. A
  setting's key name wraps anywhere instead of breaking mid-word.

Nothing a setting does has changed, and no explanation was removed.

### 0.16.1 with control panel 0.16.1.0

**A performance fix to one background job. No schema change (1.131.0, unchanged): upgrade from 0.16.0
with `fireflo-install update` without `--migrate`**; from 0.15.9 to 0.15.13 with `--migrate`
(1.129.0 → 1.131.0, as for 0.16.0). Rolling back to 0.16.0 is the previous binary. Gateway `4603b4de`
(tag `v0.16.1`), control panel 0.16.1.0 (`409d786`, tag `v0.16.1.0`), which keeps
`EXPECTED_SCHEMA_VERSION` 1.131.0 and changes nothing but its version. No new configuration key,
nothing an existing deployment has to set.

**What changes in 0.16.1**

The expiry sweep is the background job that closes message parts which never got a final outcome,
recording them as EXPIRED.

- **Before:** each batch of the sweep read and sorted its whole time window before taking its first
  10,000 rows, and a full batch then read the same window again from the start. The cost grew with
  the size of the call-record table and with every batch.
- **Now:** each batch reads the next 10,000 submits after where the last one stopped, straight off
  the existing time index, with no sort.
- **Unchanged:** which parts are closed and when. A retry of a part still counts, and each part is
  closed once.

**How it was checked**

- The full test suite (3,092 tests), and the sweep's own tests and the call-record tests against a
  real PostgreSQL (42 tests).
- It was not measured on a production-sized table for this release.

**Who needs it**

An installation with a large call-record table, where this job's query shows in the slow-query log.
Others can take it when convenient.

**Control panel 0.16.1.0:** version only.

### 0.16.0 with control panel 0.16.0.0

**Units accounts. Schema 1.129.0 → 1.131.0: upgrade from 0.15.9 or newer with `fireflo-install update
--migrate`** (on a Kafka install `--migrate` on the first node and `--no-migrate` on the others); from
0.15.6 the same command (1.127.0 → 1.131.0). Gateway `0257a680` (tag `v0.16.0`), control panel 0.16.0.0
(`d1ba86a`, tag `v0.16.0.0`), which expects schema 1.131.0: update the control panel with the gateway, or
it reports the schema newer than it expects. Rolling back to 0.15.13 is the previous binary: a 0.15.x
gateway runs against 1.131.0 unchanged. Roll back only before any units account exists — 0.15.x does not
know them.

**What an existing deployment notices: nothing, until a units account is created**, and one is created
only by a platform through the platform API. The two migrations add empty tables, one nullable column on
the call record (`cdr_submit.unit_account`, a catalogue-only change whatever the table's size), five
defaulted columns on `ingress_outcome_unknown`, and one registry row. One configuration key is added,
`conf.status.noUnits` (per listener, default `0x00000403`); nothing has to be set. Every login of an
ordinary account takes the 0.15.13 path.

**What is new in 0.16.0**

- **Units accounts.** A child account can be a *units account*: it holds message units per product and
  no money. One unit is one message part. Its logins send as usual, over SMPP, the HTTP API and gRPC;
  each part takes one unit from the units account and is charged in money, at the parent's prices, to
  the parent. A send needs both: a unit on the units account and credit on the parent.
- **Counted live, on the message path.** Units are counted by the same engine that counts prepaid
  credit: no database call on the message path, exact after a crash, and every refund of a message
  (vendor refusal, expiry, drop) gives its unit back once.
- **Its own refusal.** No units left: SMPP status `conf.status.noUnits` (default `0x403`, deliberately
  not the no-credit `0x402`), HTTP `402` code `NO_UNITS`, gRPC `FAILED_PRECONDITION` / `NO_UNITS`. A
  brief `unitsPending` (SMPP `0x14`, HTTP `503` with `Retry-After`) is answered while units held by
  another node come back; nothing is charged for either. Both are recorded with the refused messages
  under their own reason.
- **Platform API** (capability `unit_accounts`): create a units account under a parent, give, take back
  and move units by reference (safe to repeat), read balances, the unit ledger and usage, and set a
  units account's own speed limits. The capability is announced only while prepaid enforcement is on
  and every live node runs 0.16.0. Money top-ups and debits are refused for a units account.
- **A units login is not its parent on the self-service API.** Its balance answer shows its own units,
  never the parent's money; the rate quote, transfers and registrations answer `403` `UNITS_LOGIN`.

**Control panel 0.16.0.0**

- A units account's page shows units left and used per product, the account that pays, its logins, its
  speed limits and its unit ledger, and offers no money action.
- A parent account's Billing lists its sub-accounts, with units left per product and a "no units" state.
- The Refused page and the delivery check name `noUnits` and `unitsPending`; the listener settings show
  the new status.

**How it was checked**

- The full test suite (3,092 tests) and the units, balance and platform tests against a real PostgreSQL:
  two nodes on one allowance, kill and reconcile, refunds before, during and after settlement.
- Side by side with 0.15.13 at 3,000 messages a second for 150 seconds, twice each, and again through a
  units login: every message accepted, none refused.
- A full cycle on a staging installation over the panel, the API and SMPP: units given, passed on,
  spent one per part, refused at zero with nothing charged, given again and taken back.


### 0.15.13 with control panel 0.15.13.0

**An internal release with no behaviour change. No schema change (1.129.0, unchanged): upgrade from
0.15.9, 0.15.10, 0.15.11 or 0.15.12 with `fireflo-install update` without `--migrate`**; from 0.15.6 with
`--migrate` (1.127.0 → 1.129.0, as for 0.15.9). Rolling back to 0.15.12 is the previous binary. Gateway
`3d227132` (tag `v0.15.13`), control panel 0.15.13.0 (`21d088d`, tag `v0.15.13.0`), which keeps
`EXPECTED_SCHEMA_VERSION` 1.129.0 and changes nothing but its version. No new configuration key, nothing
an existing deployment has to set.

**What changes in 0.15.13**

The prepaid balance engine — reserving a block for a node, settling what was spent, refunds, the
reservation log and the reconcile after a crash — now reads and writes its tables through one internal
interface. The statements are the 0.15.12 statements, character for character, run in the same
transactions and the same order. Log lines, metrics, the REST, SMPP, gRPC and platform answers are all
unchanged. This is groundwork for a later release and adds nothing an installation can use yet.

**How it was checked**

- The full test suite (3,046 tests) and the balance tests against a real PostgreSQL, crash recovery
  included.
- Side by side with 0.15.12 at 3,000 messages a second for 150 seconds, twice each, with prepaid billing,
  PostgreSQL billing records and delivery receipts on: both versions accepted every message, refused
  none, priced every record, and funded = balance + reserved + spent held exactly after every run.

**Who needs it**

Nobody has to update for a fix or a feature. Update when convenient; it is the base later releases
build on.

**Control panel 0.15.13.0:** version only.

### 0.15.12 with control panel 0.15.12.0

**The platform balance answer now says the plain stored balance. No schema change (1.129.0, unchanged):
upgrade from 0.15.9, 0.15.10 or 0.15.11 with `fireflo-install update` without `--migrate`**; from 0.15.6
with `--migrate` (1.127.0 → 1.129.0, as for 0.15.9). Rolling back to 0.15.11 is the previous binary.
Gateway `9df6a75f` (tag `v0.15.12`), control panel 0.15.12.0 (`f7c0dcc`, tag `v0.15.12.0`), which keeps
`EXPECTED_SCHEMA_VERSION` 1.129.0 and changes nothing but its version. No new configuration key, nothing
an existing deployment has to set.

**What was wrong**

The platform `balance` query answers `balance`, `reserved` and `spent`. `balance` is what the account can
spend right now: for an account the answering node is serving, that is the stored balance *plus the
unspent part of the node's block* — and that block is also inside `reserved`. A platform that worked out
what an account has left as `balance + reserved` therefore counted the block twice while the account was
sending, and only then. OMNI 1.5.12 and 1.5.13 did exactly that: an account holding 199.9880 was shown as
200.0800, and OMNI's reconcile wrote the difference into its own records. Nothing in the answer said
whether the block was already inside `balance`, so a platform could not correct for it.

The gateway's own figures were right throughout: `credits − debits − spent = balance column + reserved`.

**What changes in 0.15.12**

- `Balance.free` on the platform `balance` query: `account_balance.balance` as stored, without any block.
  **`free + reserved` is what an account has left**, in every state of the node.
- Capability `balance_free`, so a platform asks for the field only where it exists.
- `balance`, `reserved`, `spent` and `enforced` are unchanged in name and meaning. `/secure/balance` is
  unchanged.

**Who needs it**

Installations where OMNI funds the gateway from an SMS pocket. OMNI 1.5.14 reads `free` where the gateway
announces `balance_free`; against an older gateway it shows the pocket figure as "about" and refuses to
reconcile. A gateway that no platform reads balances from gains nothing and loses nothing by updating.

**Control panel 0.15.12.0:** version only.

### 0.15.11 with control panel 0.15.11.0

**A fix release: a margin percentage past ±1000 no longer loses the billing record. No schema change
(1.129.0, unchanged): upgrade from 0.15.9 or 0.15.10 with `fireflo-install update` without `--migrate`**;
from 0.15.6 with `--migrate` (1.127.0 → 1.129.0, as for 0.15.9). Rolling back to 0.15.10 is the previous
binary. Gateway `9f7a476e` (tag `v0.15.11`), control panel 0.15.11.0 (`a11b7b1`, tag
`v0.15.11.0`), which keeps `EXPECTED_SCHEMA_VERSION` 1.129.0 and changes nothing but its version. No new
configuration key, nothing an existing deployment has to set.

**What was wrong**

`cdr_submit.margin_pct` is `numeric(7,4)`: it holds less than ±1000. The percentage the gateway records,
`(price − cost) / price × 100`, has no bound, so a message whose cost was eleven times its price or more
overflowed the column. PostgreSQL refused the whole row with `numeric field overflow`, and the record of a
message that had been sent and charged went to the spill directory with

```text
ERROR [au.remotiq.fireflo.cdr.CdrWriter] cdr.record.lost kind=CdrSubmit ... reasons=BatchUpdateException=1
```

It was in no message list and no report. Two ordinary ways to reach it: a sandbox or test product priced
at a token amount on a route with a real vendor cost, and a customer price list divided for a new currency
while the vendor costs were left as they were. The log line is said at most once per record kind per ten
seconds, so one line can stand for every message in that window.

**What changes in 0.15.11**

- The row is written. `margin_pct` saturates at ±999.9999 (a value that is not a number is stored as
  unknown); `margin`, the `bigint` beside it that profit and loss sums, is exact and untouched.
- `fireflo queue archive spill` writes through the same sink, so the records 0.15.10 and earlier spilled
  for this reason import after the update:

  ```bash
  fireflo queue archive spill
  ```

  It reads `<smsg.cdr.directory>/spill`, imports each file and deletes it once its records are in.
- A message recorded at the bound is one being sold for a small fraction of what it costs. Check the rate
  rule and the vendor cost; the fix only stops that from also costing the record.

**Documentation:** `docs/10-troubleshooting.md` gains "`cdr.record.lost` with a numeric
field overflow", "`smsg.rates.currency` will not change" (the two triggers that guard a platform currency
change, and the way through), "Three credentials, and which one the prompt is asking for" and "Rotating
the operator tokens" (they live in three places: the gateway's store, its environment file, and the control
panel's own).

**Upgrade from 0.15.10 or 0.15.9:** `fireflo-install update` (no `--migrate`; schema stays 1.129.0). From
0.15.6: `fireflo-install update --migrate`. Then `fireflo queue archive spill` if `cdr.record.lost` appeared
in the journal. Rollback to 0.15.10 is the binary alone.

**Control panel 0.15.11.0:** version only.

### 0.15.10 with control panel 0.15.10.0

Platform sessions on the gRPC port (OMNI 1.5.0 sends and collects receipts over gRPC without any account's
password) and a Kafka router that can no longer re-route its history after losing its offsets. **Schema
1.129.0, unchanged: upgrade from 0.15.9 with `fireflo-install update` without `--migrate`**; from 0.15.6 with
`--migrate` (1.127.0 → 1.129.0, as for 0.15.9). Rolling back to 0.15.9 is the previous binary. Gateway
`9cee4edb` (tag `v0.15.10`), control panel 0.15.10.0 (`7606bba`, tag `v0.15.10.0`), which keeps
`EXPECTED_SCHEMA_VERSION` 1.129.0.

**Platforms on the gRPC port: `PlatformLogin`.** A platform that provisions accounts with the management
token (OMNI) can now send and collect receipts over gRPC without holding any account's password.
`AuthService.PlatformLogin(PlatformLoginRequest{ref})` is signed with the management token exactly like a
`/manage/*` or `POST /graphql` call (HMAC-SHA256 over `POST`, the method path, timestamp, nonce and the
SHA-256 of the request bytes, in the `x-fireflo-timestamp` / `-nonce` / `-signature` metadata) and returns an
ordinary session token. `ref` is a prefix ending in `/`: the session owns every account whose
`external_ref` starts with it (OMNI logs in as `omni:<install>/<tenant>/`).

- **`SendRequest.account`** (field 17): on a platform session every `Send` and `SendStream` item names the
  account, and runs under that account's enabled HTTP login with its prices, sender IDs, templates, rate
  ceiling and `client_ref` dedupe — the platform's GraphQL `send`, over gRPC. An account the ref does not
  own is refused `PERMISSION_DENIED` / `UNOWNED`; `account` on a login session is refused.
- **The platform feed:** `Subscribe` / `Pull` / `Ack` on a platform session read the receipts of every owned
  account that asked for one without a `dlr_url`, whichever login and surface sent the message. Ack tokens
  are bound to the session kind; 0.15.9 login tokens keep working for their login.
- **Where it is accepted:** the management token's rules — token set, allow-list
  (`FIREFLO_MANAGEMENT_ALLOWED_IPS`), TLS or loopback (or plaintext from an allow-listed address with
  `smsg.restapi.token.plain.http.allowed`). A bad signature is a bannable `badPassword` refusal
  (`surface=grpc`, identity `platform:<ref>`), as for REST management. Sessions per ref are capped by
  `smsg.grpc.session.max.per.login` (64).
- **Health / capability:** `grpc.sessions` stays the total, `grpc.sessions_platform` is the platform part
  (GraphQL `sessionsPlatform`); new capability **`grpc_platform`** (`platformStatus.capabilities`,
  `/manage/status`, health `api`).


**Kafka mode: a router that lost its offsets no longer re-routes history.** On staging on 2026-11-09 a
broker under memory pressure lost the router group's committed offsets; up to 0.15.9 the router then read
every router partition from its beginning and routed a week of retained records again — every message
accepted in the last day was sent a second time, the rest expired at the vendors for hours, healthy binds
were recycled as "stalled", and a transaction left hanging on the broker froze one router thread with 1,108
charged messages unrouted. All of it is fixed here. Memory mode (`smsg.queue.provider=memory`) is unchanged.

**What changes in 0.15.10 (Kafka mode)**

- **A router partition without a committed offset is held, never read from its beginning.** The router's
  consumer runs `auto.offset.reset=none`. A partition the group has an offset for starts there; one with no
  offset and no records starts at its end (committed at once); one with no offset **and records waiting** is
  held: nothing of it is routed (the rest of the router is), health turns `backbone.state: DEGRADED` with the
  partition under `backbone.router.partitions_unanchored`, and `kafka.router.unanchored` is logged at ERROR
  once a minute. A router topic created by the gateway or `fireflo broker init` gets offset 0 committed for
  every partition, so a fresh install never meets a held partition.
- **You choose where a held partition starts** — `latest` (skip what waited), `earliest` (replay it,
  verified) or a time:
  - with every gateway stopped: `fireflo broker anchor --router --to latest|earliest|<time>
    [--partition 5,13] [--dry-run]` (refused while any gateway is in the router group);
  - on the running node holding them, no restart:
    `componentRestart(component: "kafka-router", target: "anchor:earliest")`.
- **A replay is verified.** An anchor before the end commits a verify mark with the offset; every router
  record below it is checked against the call records before it is routed: a message that already ended or
  reached a vendor (`cdr_final`, `cdr_submit`, or an expiry claim) is dropped, never sent twice
  (`kafka.router.replay.dropped`).
- **Expiry before routing.** A router record of a charged message accepted longer ago than
  `smsg.vendor.backlog.expire.seconds` (86,400 by default) or its own validity is closed out EXPIRED —
  refunded, EXPIRED receipt, `cdr_rejected` `expiredInQueue` — instead of being handed to a vendor; checked
  against the call records first, so a message delivered days ago is never refunded twice
  (`kafka.router.expired`). No new setting: it is the vendor expiry, off with
  `smsg.vendor.backlog.enabled=false`.
- **A slow commit is not an abort.** A router commit step that times out under broker stress is retried (up
  to three attempts, inside the transaction's life) instead of aborting and routing the batch again
  (`kafka.router.commit.retried`). A commit step may wait up to half of `smsg.kafka.router.txn.timeout.ms`
  (15 s at the default 30 s; up to 0.15.9, 5 s).
- **A partition stuck on an unreadable offset is reported and recovered.** A router partition whose committed
  offset cannot be read (an offset commit of a transaction left hanging keeps it unstable) no longer freezes
  its router thread: it stays paused, the rest routes, and after a minute it is listed under
  `backbone.router.stalled_partitions` (DEGRADED, `kafka.router.stalled` at ERROR once a minute). The router
  recovers the feed itself at most once every five minutes — a new epoch for its transactional id aborts what
  an earlier holder of the id left open — and a router thread stuck inside one Kafka call for a minute is woken
  and recovers the same way. A hanging transaction of another id: see "A hanging transaction" in
  the troubleshooting guide (`kafka-transactions.sh find-hanging` / `abort`).
- **The stall watchdog no longer recycles a vendor that is busy expiring.** Expired messages closed out count
  as progress, so a vendor working through a backlog of expiries keeps its binds.

**New meters:** `fireflo_kafka_router_commit_retried_total`, `fireflo_kafka_router_unanchored_total`,
`fireflo_kafka_router_recovered_total`, `fireflo_kafka_router_replay_dropped_total`,
`fireflo_kafka_router_expired_total`. **New health fields:** `backbone.state`, `backbone.router`
(`partitions_unanchored`, `stalled_partitions`); GraphQL `Backbone.state`, `Backbone.router`
(`BackboneRouter`). **New capability:** `router_anchor`.

- **A new router topic is anchored even on a slow broker.** The offsets committed for a router topic just
  created (`kafka.router.anchored ... reason=created`) are retried while the broker does not know the topic
  yet (UNKNOWN_TOPIC_OR_PARTITION, every 250 ms up to 15 s) instead of being skipped — a skipped anchor left
  a fresh install's router holding every partition a send reached before its first poll.

**Configuration and database:** none. No migration, no new key, nothing an existing deployment has to set.
What an existing Kafka deployment notices: its router group already has offsets for every partition that ever
carried traffic, so nothing is held on upgrade; a partition that never carried traffic is empty and starts at
its end. `smsg.kafka.router.txn.timeout.ms` now also sizes the router producer's `max.block.ms` (half of it).

**What an install notices (both parts):** two more names in the capability map (`grpc_platform`,
`router_anchor`); health `backbone.state` / `backbone.router` and `grpc.sessions_platform`; nothing changes for
SMPP, REST or login-session gRPC clients. A platform session needs the gRPC port on (`FIREFLO_GRPC_PORT`) and
a management token; OMNI uses it only from 1.5.0 and only when staff set a gRPC address on its connection.
Memory mode is unchanged.

**Upgrade from 0.15.9:** `fireflo-install update` (no `--migrate`; schema stays 1.129.0). From 0.15.6:
`fireflo-install update --migrate` (1.127.0 → 1.129.0). Kafka mode: drain nothing
special — the router group keeps its offsets, so nothing is held after the restart; check health
`backbone.state: OK` and an empty `backbone.router.partitions_unanchored`. Rollback to 0.15.9 is the binary
alone (same schema).

**Control panel 0.15.10.0:** the Queues page's Kafka backbone card turns **Degraded** and lists held
(unanchored) router partitions, with how to anchor them, and stalled ones; the gRPC card shows how many
sessions are platform sessions. Nothing else changes.

**Known issues** (carried): a stop under load records a few percent fewer `cdr_rejected` `shuttingDown` rows
than it refused; credit held by another node is not released by a debit; an account's first second at a new
port share can run about 10 % over it; the MVStore receipt store (memory mode) does not re-offer a receipt
lost to a crash between the store's close and the feed row; gRPC session tokens are node-local.

**Staging (2026-11-09):** the hanging transaction (producer id 3172, `__consumer_offsets-11` start offset
3177166, open ~430 min) was aborted with `kafka-transactions.sh abort` before the upgrade; router_lag 1,113 →
0 and the 1,108 stuck messages routed after one restart.

### 0.15.9 with control panel 0.15.9.0

A gRPC API for sending messages and collecting delivery receipts, on its own port and **off until you turn
it on**. It carries the same send fields as `POST /secure/send`, for clients that want a long-lived
connection and higher throughput, and a durable per-login receipt feed (a stream, or Pull + Ack) for HTTP
logins that have no webhook. **0.15.7 and 0.15.8 were cut in the repository (2026-11-05 and 2026-11-08) but
never released; 0.15.9 carries both** (the credit park and recent-rate blocks from 0.15.7; the reseller REST
API, V1.128.0, faster background SQL, the phantom vendor depth, rate override and lost-message-at-teardown
fixes from 0.15.8, listed below), so this is the update from 0.15.6. **Schema 1.129.0** (from 1.127.0:
V1.128.0 adds two audit event names to one CHECK, V1.129.0 two new empty tables and 13 settings registry rows;
nothing rewritten), so update with `--migrate`; a 0.15.6 gateway runs on 1.129.0 unchanged, so rolling back
is the previous binary. Gateway `970d6e35`, control panel 0.15.9.0 (`48f2f48`).

**What changes in 0.15.9**

- **The gRPC API (`fireflo.v1`), on its own port.** Set `FIREFLO_GRPC_PORT` (the installer's `--grpc` or
  `--grpc-port N`) and restart. Both services share that port; it is never the REST port and never the
  management port. The contract is the frozen file `api/fireflo.proto` (also published with the public
  docs): fields and numbers only ever get added.
  - **Login once, then a session token.** `AuthService.Login(system_id, password)` checks exactly what a REST
    send's Basic header is checked against: an HTTP-type login, its allowed addresses, a constant-time
    compare. It returns a session token (`ffg1.…`) that goes in `authorization: Bearer …` on every call. A
    token lives on the node that issued it: idle 1 hour (`smsg.grpc.session.idle.seconds`), at most 24 hours
    (`smsg.grpc.session.max.seconds`), at most 64 per login (`smsg.grpc.session.max.per.login`, the oldest
    idle one is dropped). A token is bound to the client's address. The login is checked again on every call,
    so a login that is switched off is cut off at its next call.
  - **`SessionExpired` is never a ban.** A restart forgets every token, so every connected client is refused
    `UNAUTHENTICATED` / `SESSION_EXPIRED` at once and must log in again. That refusal is logged
    `auth.refused surface=grpc reason=sessionExpired`, and the shipped fail2ban filter ignores it. Every other
    gRPC login refusal (`surface=grpc`) counts toward a ban exactly as a REST one does.
  - **`SendService.Send`** has the same fields as `POST /secure/send` (`to`, `from`, `content` or
    `hex_content`, `coding`, `priority`, `validity_period`, `sdt`, `dlr`, `dlr_level`, `custom_tlvs`,
    `client_ref`, `product`, `dlr_url`) and goes through the same checks, pricing and credit. It answers
    `message_id`, `duplicate`, `price`, `currency`, `segments`, `unrated`. **`SendService.SendStream`** is the
    same per message on one bidirectional stream: each request carries a `correlation_id` that comes back on
    its result, results come in any order, a refusal is a result rather than the end of the stream, and at
    most `smsg.grpc.stream.max.inflight` (256) sends are in progress per stream.
  - **Every refusal carries an `ErrorDetail`** with the REST status and code a REST client would have got
    (`http_status`, `code`, `message`, `retry_after_seconds`, `message_id`, `field`), plus `RetryInfo` where a
    retry makes sense. Mapping: 400 → `INVALID_ARGUMENT`; no credit → `FAILED_PRECONDITION`; rate limit →
    `RESOURCE_EXHAUSTED`; the 403 family → `PERMISSION_DENIED`; queue full, shutting down, vendor or database
    trouble → `UNAVAILABLE` with a retry time; outcome unknown → **`UNKNOWN`** with the `message_id`, so client
    retry policies do not resend it on their own (resend only with `client_ref`).
  - **The rate ceiling is shared with REST.** `smsg.restapi.maxRate.<account>` (then `.default`) is per
    account, in messages per second, counted across REST and gRPC together. Over it: REST 429, gRPC
    `RESOURCE_EXHAUSTED`. A burst on one transport can use the account's whole rate.
  - **Receipt feed, `ReceiptService`.** An HTTP-sent message (REST or gRPC) that asks for receipts and has
    no `dlr_url` has its receipts queued for its login: `Subscribe` (a server stream that sends what is
    unacknowledged first, then new receipts as they come, up to `smsg.grpc.receipts.window` (1000)
    unacknowledged on the stream), or `Pull` (up to 1000, long-poll up to 20 s), then `Ack` (up to 1000
    tokens per call; repeats are counted `already_gone`, not an error). **A message with a `dlr_url` gets the
    webhook and only the webhook.** Delivery is at least once: an unacknowledged receipt is delivered again
    after its lease (`smsg.grpc.receipts.lease.seconds`, 120 s) or as soon as its stream closes, with
    `delivery_count` up by one. A receipt fields match the webhook JSON, plus `ack_token` and
    `delivery_count`. Unacknowledged receipts are kept `smsg.grpc.receipts.retention.days` (the receipt
    retention, 7 days); a login holding `smsg.grpc.receipts.max.per.login` (1,000,000) gets no more queued
    until it reads its feed. The feed is the PostgreSQL table `dlr_grpc_queue` in Kafka mode and with
    `smsg.dlr.store=postgres`, and the receipt store's MVStore file in memory mode, so a Subscribe or Pull
    on any node sees every node's receipts.
  - **Receipts are not lost when a node crashes while it queues them.** The vendor's receipt is let go only
    once the feed holds the customer's. A node killed between its receipt store closing the message and the
    feed row being written queues that receipt again when the receipt is replayed. If the client had already
    acknowledged the first copy, it receives the receipt a second time (at least once).
  - Health gains a `grpc` block (`enabled`, `host`, `port`, `tls`, `sessions`, `streams {send}`,
    `receipts {enabled, store, depth, oldest_age_seconds, logins_at_cap, top[]}`), with metrics
    `fireflo.grpc.*` (sends and results by code, sessions, stream in-flight, receipts queued, delivered,
    acknowledged and redelivered, the oldest unacknowledged receipt's age). Capabilities `grpc_ingress` and
    `grpc_receipts`. Server reflection is on (`FIREFLO_GRPC_REFLECTION`), so `grpcurl list` works without the
    proto. Plain HTTP/2 (h2c) by default: TLS is the proxy's job, or set Quarkus's gRPC TLS variables.
  - A refusal before a message exists is written to `cdr_rejected` with `ingress = 'GRPC'`. Rows written
    later in a message's life still say `HTTP`, as for REST.
  - `fireflo load --protocol grpc|rest` drives the new API (and REST) with the same schedule and summary as
    an SMPP load run.
  - Documented in `docs/28-grpc-api.md` (with cross-links in 01, 03, 06, 07, 08, 09, 15, 27) and on the
    public docs site (gRPC page, en/es/fr/pt).

- **Behaviour change, REST: `dlr=yes` with no `dlr-url` is accepted when gRPC is on.** Until now that request
  was refused `400` (`Mandatory argument dlr-url is not found.`). With `FIREFLO_GRPC_PORT` set and
  `smsg.grpc.receipts.enabled` on (the default), it is accepted and its receipts go to the login's gRPC feed.
  With gRPC off it is still `400`, exactly as before. No request that was accepted before is answered
  differently.

- **Control panel 0.15.9.0.** Pairs with schema 1.129.0. The Queues page has a gRPC card (on or off, port,
  sessions, send streams, feed depth, oldest unacknowledged receipt, logins at their cap, the deepest
  logins). The API reference page and the operator API docs have a gRPC section. Security rows and the
  refused-ingress filter know the `grpc` surface. The new `smsg.grpc.*` keys appear on the settings pages
  with their kind, unit, default and label. The optional panel setting `GATEWAY_GRPC_ADDRESS` is the address
  the API docs show customers.

**Also in this release: 0.15.7 and 0.15.8 (cut, never released)**

- **A funded account is no longer refused `creditPending` while its next block is being reserved** (from
  0.15.7). The message read "Credit could not be reserved in time; nothing was charged. Send it again
  shortly" (SMPP `0x14`, REST 503).
  - **Before:** credit is spent from a block the gateway holds in memory. Straight after a start, or after a
    quiet spell, an account held only the smallest block (20 messages at its price), and the next block was
    sized from the account's average rate since the start, near zero then. A burst could use up the block
    before the database answered the reservation of the next one, and every message in that gap was
    refused, uncharged. A production customer was refused this way on its first burst after an upgrade
    restart.
  - **Now:** a message that finds the block empty while the next one is being reserved waits for it and is
    charged when it lands. Messages wait in arrival order and no thread waits. Nothing is spent before the
    money is reserved, so a balance never goes below zero.
    - **The longest wait:** half of `smsg.balance.block.seconds`, kept between 0.5 and 2 seconds (2 s at the
      default of 10). A message still waiting past that is refused `0x14` / 503, uncharged, as before.
    - **The limit:** more than 10,000 messages waiting on one account are refused at once (a memory guard,
      not a setting).
    - A message whose SMPP session closes while it waits is never charged. A stopping gateway refuses the
      waiting messages `ESME_RTHROTTLED` (`0x58`), uncharged.
  - **Blocks are sized from recent traffic:** the last 10 seconds, not the average since the start; an
    account with a TPS limit holds at least 2 seconds of its allowed rate from its bind (the TPS floor); the
    next block is reserved earlier when the database answered slowly last time.
  - **Staging** (an existing funded account, restart, idle, then a burst over 3 sessions at 300 to
    1,000/s): 0.15.6 refused 1–3 messages, all `creditPending`, in 5 of 7 runs; the fix refused none in 9
    runs, one after a 30-minute idle; charged = accepted × price in every run.
  - **Settings, unchanged:**
    - `smsg.balance.block.min.messages`: global, default 20. The smallest block, in messages at the
      account's price.
    - `smsg.balance.block.seconds`: global, default 10. Seconds of traffic per block; it also sets the
      longest wait above.
    - `smsg.balance.refill.watermark.percent`: global, default 50. The next block is reserved when this much
      of the block in hand is left.

- **The reseller REST API, `/secure/accounts`** (capability `reseller_api`). An account marked as a
  reseller manages the accounts beneath it with its own HTTP login (Basic, or a Bearer token from
  `POST /token`):
  - list and create accounts (each gets one HTTP login with a generated password, shown once, and optional
    opening credit); read, rename, suspend and resume one;
  - list, create and change an account's logins: switch on or off, allowed IP addresses (up to 50), session
    limits (`max_sessions`, `max_tx`, `max_rx`, `max_trx`), a chosen SMPP system id of up to 15 characters,
    a generated new password;
  - **recharge** moves credit down from the reseller's own spendable balance (`402` when it does not cover
    it; only the platform creates money), **withdraw** takes it back (releasing the child's held credit
    first), and the account's transfers are listed;
  - product, allowed products and `max_tps` stay operator-only (`400` if sent); an unknown field is `400`;
  - a caller that is not a reseller, or is suspended or archived, gets `404` on every route; another
    reseller's account is `404 No such account`; a repeated `idempotency_key` is `409` `DUPLICATE` naming the
    transfer already made;
  - every change is recorded in the customer access log (`detail.via = api`, with the caller's login).

  Documented in `docs/06-http-api.md` and `docs/reseller-api.md`; the OpenAPI file is regenerated.

- **The portal's Sub-accounts pages** (control panel 0.15.8.0, in 0.15.9.0). A reseller signed in to the customer portal
  sees **Sub-accounts** in place of Accounts: the list (held and sent totals, search, state filter), a
  new-account form, and each account's Balance tab (available, reserved, spent this month; recharge and
  withdraw; transfers) and Logins tab (enable, allowed IPs, session limits, new password; speed and message
  types read-only). The API reference page gains a reseller-only "Managing your accounts" section. The
  portal follows the same rules as the REST API.

- **Behaviour changes:**
  - **A credit transfer refuses a suspended or archived child in both directions** (`409`), on
    `/secure/transfers` as on the new routes; before, a transfer to or from one went through.
    `/secure/transfers` also answers `402` when the payer is short.
  - **Suspending an account, or switching a login off, drops its SMPP binds on the gateway node that
    answered only.** Other nodes refuse those logins' new binds from their next configuration poll and leave
    binds already open alone. Likewise a new password works at once on the answering node, and the old one
    stops on each other node at its next poll.
  - **In the portal**, a recharge or withdraw sent twice with the same idempotency key answers the
    transfer already made (`duplicate: true`) rather than an error, and the older portal routes (catalogue,
    credentials, transfer) now follow the same rules, so an HTTP login made there gets a password too.

- **Fixed: no accepted message is lost when a vendor's connection dies mid-send.** When a vendor's
  connection died with a full window, one message per vendor sending thread could be accepted and charged
  and then never sent, with no call record and no receipt: the message was being written as the dead
  connection was torn down, and the teardown's reclaim missed it. Such a message is now sent again; a
  reclaimed message is still never sent twice. Found by the panel e2e case TC-05.03.01-P04 (4 of 400
  messages on every run); present since 0.14.3.

- **Fixed: a raised or deleted rate override applies from the next submit.** After a submit at 2/s, deleting
  `conf.maxRate.<account>` (2/s → unlimited) still left the next permit 500 ms away, so a burst on the same
  bind met `0x58` until it ran out. A raise now takes effect at once; a cut still keeps the time the faster
  rate booked.

- **Fixed: no phantom vendor depth after a `kill -9` in Kafka mode** (known issue in 0.15.6/0.15.7). A
  restarted node showed a depth of 2 per vendor, `vendor.stalled` at ERROR every minute and every vendor
  connection recycled, until traffic flowed. Nothing was lost; it is gone now. A vendor whose feed is caught
  up is logged `vendor.depth.unreadable` at INFO at most once every 5 minutes, and not recycled.

- **Fixed: pre-warm gives a thin account one message and skips archived ones.** An account holding less
  than the 20-message floor failed its pre-warm at every start (`balance.prewarm ... failed=1`) and its
  first message was refused `creditPending`; it now gets a block of what it can afford, and one that cannot
  cover a single message is logged `short=`. Disabled accounts (every archived one is) are no longer
  pre-warmed, so a restart no longer reserves a block for each archived account.

- **Faster background SQL:** the hourly usage restate is one join on `cdr_final` instead of a lookup per
  message, and the receipt deadline sweep prunes old day partitions and runs in 1-hour slices. No index or
  setting changes.

**Configuration and database (what an install notices)**

- **Schema 1.128.0** (from 0.15.8). V1.128.0 replaces one CHECK constraint on `app_customer_access_log` (two
  event names added, `child_login_updated` and `child_transfer`); PostgreSQL checks the existing rows once,
  under a brief lock on that table. No data is rewritten and no setting is added.
- **Schema 1.129.0.** V1.129.0 creates:
  - `dlr_grpc_queue`, the receipt feed: one row per receipt owed to an HTTP login, with a unique dedupe key
    (message, state, progress or outcome, error), the webhook payload, and who holds it and since when.
    Indexes `(system_id, id)`, `(saved_at)` and `(claimed_by)` (partial). Fillfactor 90 and aggressive
    autovacuum settings on it.
  - `dlr_grpc_queue_key`: one row, the key acknowledgement tokens are signed with, written by the first
    gateway that needs it, so a token from one node is accepted on another and after a restart.
  - 13 settings registry rows (platform scope, read hot): `smsg.grpc.session.idle.seconds`,
    `smsg.grpc.session.max.seconds`, `smsg.grpc.session.max.per.login`, `smsg.grpc.proxy.forwarding`,
    `smsg.grpc.proxy.hops`, `smsg.grpc.stream.max.inflight`, `smsg.grpc.receipts.enabled`,
    `smsg.grpc.receipts.lease.seconds`, `smsg.grpc.receipts.window`, `smsg.grpc.receipts.pull.max`,
    `smsg.grpc.receipts.poll.ms`, `smsg.grpc.receipts.max.per.login`, `smsg.grpc.receipts.retention.days`.
    No setting value is written, so every key keeps its built-in default until you set it.
  - Nothing existing is rewritten. Both tables stay empty until gRPC is on and a message asks for receipts
    without a `dlr-url`.
- **New environment variables** (read at start; gRPC is off unless the first is set):
  - `FIREFLO_GRPC_PORT`: the gRPC port; setting it turns gRPC on (`8090` is the usual choice). Unset, the
    gateway holds an ephemeral port on loopback and answers every call `UNAVAILABLE` / `GRPC_DISABLED`, so an
    upgrade can never fail to start because a port is taken.
  - `FIREFLO_GRPC_HOST`: bind address, default `127.0.0.1` (a proxy on the same host). `0.0.0.0` for a proxy
    elsewhere or direct clients.
  - `FIREFLO_GRPC_MAX_MESSAGE_SIZE`: largest inbound message, default 1 MiB.
  - `FIREFLO_GRPC_REFLECTION`: server reflection, default on.
- **Behind a proxy:** `smsg.grpc.proxy.forwarding` and `smsg.grpc.proxy.hops` default to REST's proxy
  settings. A proxy that does not forward the client address makes every refusal carry the proxy's address,
  and fail2ban would ban the proxy: check the address in `auth-failed.log` after turning gRPC on.
- **An install that does not set `FIREFLO_GRPC_PORT` notices nothing in behaviour:** the two empty tables, the
  13 registry rows, health `grpc.enabled = false` and the panel's gRPC card showing Off.
- `fireflo-install update` refreshes the fail2ban filter (its `ignoreregex` gains `sessionExpired`). The
  installer gains `--grpc`, `--grpc-port N` and `--grpc-host H`; it prints the firewall port to open and, with
  a proxy, the forwarding setting to check.
- The panel must be 0.15.9.0 (it expects schema 1.129.0), and the platform API's status (`platformStatus`) expects 1.129.0.
- A new capability, `reseller_api`. Resellers see Sub-accounts in the portal and the reseller section in
  the API reference; nobody else sees a difference.
- From 0.15.7: no `0x14` `creditPending` on a burst from a funded account. New metrics `fireflo.balance.credit.parked`
  (how long messages waited) and `fireflo.balance.credit.parked.waiting` (how many wait now); a WARN
  `balance.credit.parked account=… waited_ms=… messages=…` at most once per account per 10 s, informational
  (those messages were accepted). `balance.credit.pending` now means a message waited the full time and was
  still refused.
- An account with a TPS limit holds a slightly larger block in `reserved` after a bind; it is returned on a
  clean stop, as before.
- After a `kill -9` in Kafka mode, no `vendor.stalled` lines and no vendor recycling while idle.
- `balance.prewarm` lines carry `short=`.

`0x14` (ESME_RMSGQFUL) still answers other transient refusals: a vendor backlog, the inbound queue full, the
database not answering. Those are told apart by `cdr_rejected.reason`. It is not a rate limit; that is
`0x58`.


**Upgrading:** from 0.15.6 (0.15.7 and 0.15.8 were never released): `fireflo-install update --migrate`
(schema 1.127.0 → 1.129.0), then the panel. Check the write-behind queue
is empty first (`fireflo health`: `persist_depth` all 0). A Kafka cluster stops every node first, as for
every migration. To turn gRPC on: `fireflo-install update --grpc` (or set `FIREFLO_GRPC_PORT` in
`fireflo.env`) and open the port, or route it through your proxy as h2c. **Rollback:** the previous binary
and panel (0.15.6 / 0.15.6.0); the schema can stay at 1.129.0 (receipts still queued in `dlr_grpc_queue` wait there until a
0.15.9 is back or retention removes them).

**Staging (192.168.1.101, Kafka mode, gRPC on at 8090):** gRPC smoke (Login; Send x10 with receipts, Pull + Ack 10/10; Send x10, Subscribe + Ack 10/10) and server
reflection (the three `fireflo.v1` services) pass. At 1,000/s for 60 s with receipts, gRPC (stream, 4
channels) and REST both held 1,000/s with nothing refused (gateway-side p50 50 ms over gRPC, 204 ms over
REST); SMPP managed 277/s that run, refused `0x14` while the box fell behind. At 3,000/s the staging box (8 GB,
swap full under the other services it hosts) could not keep up on any transport: gRPC 884/s, REST 139/s, SMPP
841/s, with `OUTCOME_UNKNOWN` answers from slow Kafka writes. Money: balance + reserved + spent unchanged
through every run, no message both charged and refused, and spent equals one price per accepted message
except the outcome-unknown charges, which the resolver settles after the deadline. A gateway restart in the
middle of a gRPC stream: the client got `SESSION_EXPIRED`, logged in again, and nothing bannable was written.
The two-node kill test (laptop nodes, the staging Kafka) lost and duplicated no receipt (400 of 400, each
queued once). The box stopped answering after the second kill -9 pass and needed a restart by hand, so the
reseller suite, the credit-park burst and the panel's gRPC e2e cases were not run on it.

**Throughput above 1,000/s is not proven for this release.** The design target for gRPC was 2,000–3,000/s;
the staging box could not host that load, and the owner chose to ship on the 1,000/s result (gRPC p50 50 ms
against REST's 204 ms at the same rate), the unit and two-node proofs. A bench on a larger host is a
follow-up.

**Known issues:**
- Carried from 0.15.8: a stop under load records a few percent fewer `cdr_rejected` `shuttingDown` rows than
  it answered `ESME_RTHROTTLED` (refused, uncharged and answered correctly; only the record is short).
- Carried from 0.15.4: credit held by another node is not released by a debit; it is counted once that node
  settles it.
- Carried from 0.15.2: an account's first second at a new port share can run about 10 % over it.
- In memory mode with the MVStore receipt store, a crash between the store's close and the feed row being
  written is not recovered the way the PostgreSQL store recovers it (that store keeps no closed single-part
  message to look up).
- gRPC session tokens live on the node that issued them: behind a load balancer that moves a client's calls
  to another node, the client gets `SESSION_EXPIRED` and must log in again.

### 0.15.6 with control panel 0.15.6.0

Fixes, no schema change (**schema 1.127.0**, as 0.15.4 and 0.15.5), an ordinary update. Control
panel 0.15.6.0 moves in step and has no screen changes. Gateway `b3f1c937`, control panel
0.15.6.0 (`20ff257`). Both defects were found by the 0.15.5 checks on staging.

**What changes**

- **A gateway killed outright no longer loses call records at its next start.**
  - **Before:** the call-record writer starts only when something first uses it. When the write-behind
    queue replayed a killed process's local log, nothing had claimed the call-record stream yet, so its
    records were released and acknowledged without being written. Staging lost one call-record row this
    way in a `kill -9` test.
  - **Now:** the writer starts before the queue releases anything, so those records are written.
  - **Not affected:** a clean stop or restart, and delivery receipts.
- **No phantom write-behind depth after a hard restart.** The same late start counted one of those
  released records again. `fireflo health` showed `persist_depth.cdr = 1` with nothing queued or in
  flight, an ERROR `persist.stream.stalled` every minute, and `persist_writer` reading `stalled` when
  idle. On 0.15.5 that also made `fireflo-install update` refuse ("write-behind queue not empty") on any
  gateway that had ever been killed. The count is now exact. A record found already gone is counted out
  with one WARN `persist.replay.gone`.
- **The first message after Release held credit or a debit is no longer refused `creditPending`.**
  - **Before:** a release (an operator's, or the one a debit makes so its amount counts) left nothing in
    hand. Nothing reserved the next block until a message or a bind asked, so a client that binds and
    submits at once raced the bind's reservation ("refill in flight") and got `0x14`.
  - **Now:** the next block is reserved straight after the release, and after a debit once it is
    written, from the balance as it is then.
  - **Setting, unchanged:** `smsg.balance.block.min.messages` (global, default 20) is the smallest block,
    in messages at the account's price.

**What an install notices**

- After a release or a debit, the account holds a block again at once: `reserved` rises by one block.
- After a hard restart, `persist_depth` falls to 0 once the replay finishes. A line
  `persist.replay.gone stream=… records=…` means records were found already removed from the local log
  (acknowledged) when their stream started; with 0.15.6 that should not happen.

**Upgrading:** `fireflo-install update`, then the panel. **On a 0.15.5 gateway that shows a phantom
`persist_depth.cdr = 1`** (it was killed or crashed since its start), the update's guard refuses. Restart
the gateway once (`systemctl restart`) and update, or pass `--allow-queued-writes`; the 1 is not a
record. **Rollback:** the previous binary and panel.

**Known issues:**
- A REST account's very first request after a start can still be refused `creditPending` once.
- Carried from 0.15.4: credit held by another node is not released by a debit.
- Carried from 0.15.2: an account's first second at a new port share can run about 10 % over it.

### 0.15.5 with control panel 0.15.5.0

Fixes, no schema change (**schema 1.127.0**, as 0.15.4), an ordinary update. Control panel 0.15.5.0
moves in step (no screen changes; it carries the 0.15 QA e2e suite). Gateway `75567129`,
control panel 0.15.5.0 (`5ef1f62`).

**What changes**

- **A fresh or just-funded account's first message is no longer refused `creditPending`** ("Credit
  could not be reserved in time… Send it again shortly": SMPP `0x14`, REST 503, nothing charged).
  - **Why it happened:** credit is spent from a block the gateway holds in memory. The start-up
    pre-warm and the warm after a top-up skipped any account with no priced message in the last 30 days.
    That is a new account, or every account of a database whose call records were emptied (every fresh
    test). Such an account's first message started its block and was refused while it landed.
  - **Now:** such an account is sized from the highest price its rate rules can charge, and is warmed
    at start and after a top-up. An SMPP bind reserves the account's first block before the bind
    response goes out.
  - **Still possible:** REST has no bind, so an account's very first REST request after a start can
    still get one 503. An account that no rate rule prices is never charged and is skipped as before.
  - **Settings, unchanged:**
    - `smsg.balance.block.min.messages`: global, default 20. The smallest block, in messages at the
      account's price.
    - `smsg.balance.block.seconds`: global, default 10. Seconds of the account's traffic per block.
    - `smsg.balance.refill.watermark.percent`: global, default 50. The next block is reserved when this
      much of the block in hand is left.

    `0x14` is a transient, uncharged "send it again"; clients should still retry it. It is not a rate
    limit (that is `0x58`, over the ceiling).
- **An SMPP `submit_sm` `validity_period` is honoured.**
  - **Before:** it was read but ignored. Only REST `validity-period` set a message's validity, so the
    vendor-queue expiry (`smsg.vendor.backlog.expire.seconds`, "or its own shorter validity") never
    applied to SMPP customers.
  - **Now:** both SMPP 3.4 forms are read: absolute `YYMMDDhhmmsstnnp` (with its ±quarter-hour
    offset) and relative `YYMMDDhhmmss000R`, rounded up to the minute. A message whose validity runs
    out while its vendor is not sending is not sent. It is refunded once, `cdr_final` EXPIRED,
    `cdr_rejected` `expiredInQueue`, and an EXPIRED receipt is sent where one was asked for.
- **The vendor is told what is left of a message's validity.** A `submit_sm` to a vendor carries
  `validity_period` in the relative form (at least 1 s, at most 99 days 23:59:59) for any message with
  an SMPP or REST validity. One with no validity sends the field empty, as before.
- **`cdr_submit.client_ref` is written.** The insert left the column out, so the platform GraphQL
  `messages` / `message` answered `clientRef` null for every message. The duplicate lookup's call-record
  fallback never matched (dedupe through `client_ref_claim` was unaffected). Rows written before 0.15.5
  stay empty.
- **`fireflo-install update` refuses to stop a gateway whose write-behind queue still holds records**
  (`persist_depth` above 0 in `fireflo health`), before anything is stopped. Wait until it drains and
  run the update again, or pass `--allow-queued-writes`.

**What an install notices**

- **Customers on SMPP:** a malformed `validity_period`, or an absolute one already past, is now
  refused **`ESME_RINVEXPIRY` (0x62)**, uncharged, where it used to be accepted and ignored. An empty
  field, or a relative period of all zeros, is still "no validity". Worth telling customers whose
  clients set the field.
- **Vendors** now see a `validity_period` on messages that have one. There is no per-vendor switch.
- **More credit sits in `reserved` right after a start and after each bind:** one block per funded,
  priced account, returned on a clean stop. The `balance.prewarm` start-up line counts fewer accounts
  `unpriced=` and more `warmed=`.
- One more installer pre-flight step: "Write-behind queue, before stopping anything".

**Upgrading:** `fireflo-install update` (no `--migrate` needed: no schema change), then the panel.
**Rollback:** the previous binary and panel.

**Known issues:**
- A REST account's very first request after a start can still be refused `creditPending` once.
- Carried from 0.15.4: credit held by another node is not released by a debit; the statement month
  picker decides the current month by the browser's calendar.
- Carried from 0.15.2: an account's first second at a new port share can run about 10 % over it.

### 0.15.4 with control panel 0.15.4.0

No delivery receipt and no call-record row is let go before PostgreSQL has it. A vendor's receipt is
taken into Kafka (or the local log in memory mode) before the vendor is answered, and matched at the
database's pace; rows the router and the vendors produce are on disk before their Kafka offset is
committed. An operator, or OMNI, can debit an account's balance. Operators can copy sender IDs and
templates to several accounts at once. **Schema 1.127.0** (from 1.125.0: one ledger entry type and two
registry rows, nothing rewritten): an update migrates in seconds and a 0.15.2 gateway runs on the new
schema, so rolling back is the previous binary (but do not debit after a rollback: 0.15.2 does not count
a debit in its reconciliation). 0.15.3 was cut in the repository but never released; everything it
carried is here. Gateway `0611f4ea`, control panel 0.15.4.0 (`420b69b`).

**Why.** A staging test at 100 submits/s found that when the database was slow for more than 10 s, the
gateway answered a vendor's receipt with `ESME_RTHROTTLED` so the vendor would send it again — and a
vendor that does not resend (SMPPSim, for one) lost that DLR. Restarting the gateway's PostgreSQL
connection lost nothing; a slow database lost receipts.

**What changes**

- **Receipt custody.** Each vendor receipt is appended to a new Kafka topic, `fireflo.receipts.in`
  (keyed vendor and operator message id, group `fireflo-receipts`), and the vendor is answered OK only
  once Kafka has it. A matcher records it in the receipt store and commits the offset only after the
  match and its rows are written. A slow or absent database delays DLRs; it no longer loses them. In
  memory mode the local log plays the same part. `ESME_RTHROTTLED` for a receipt is now sent only when
  Kafka or the local log itself cannot take it.
- **Write-ahead in Kafka mode.** The local log (`$FIREFLO_DATA_DIR/persist/log`) takes every
  persistence write before the router, vendor and deliver consumers commit their Kafka offsets, so a
  crash replays what PostgreSQL had not yet written. New setting `smsg.persist.log.mode`
  (`write-ahead`, the default in both modes; `spill-only` as before).
- **A database error never drops a row.** A write that fails because the database is unavailable is
  kept and retried, also inside the one-row-at-a-time fallback; the call-record writer no longer
  swallows an error; deadlocks and lock timeouts are retried. `fireflo restart db --hard` pauses the
  writers, waits for the batches in flight, restarts the pool and resumes.
- **Debit an account.** Platform GraphQL `debit(account, input: {amount, currency, reference, reason})`
  beside `topUp` (and `POST /manage/accounts/{id}/debits`), capability `account_debit`. Credit held by
  this node is released first so it counts; more than the available balance is refused and nothing is
  written; a postpaid or archived account is refused; the same reference again answers `duplicate`.
  One `DEBIT` ledger row (V1.126.0); the ledger feed returns it with a negative delta.
- **Health and GraphQL.** `receipts_in` (depth, oldest age, in and matched per second, per vendor, state
  OK / SLOW past 5 s / BACKING_UP past 60 s), `persist_log_mode`, GraphQL `receiptsIn`, capability
  `receipt_custody`.
- **Fixed: the nightly usage_daily rollup timed out** at every start and every night on a database with
  history (since 0.15.1), so daily usage was not rolled up. It now asks only from its retention floor
  (`FIREFLO_CDR_KEEP_DAYS`, 90), with the statement timeout lifted, grouping before the lookup. The first
  run after the update catches up every missed day.
- **Fixed:** the router's first transaction after a start committed at once instead of after its
  commit interval.
- **Control panel 0.15.4.0:**
  - **Debit** beside Add credit on Account › Billing (operators, prepaid accounts only): amount,
    reference and reason, a confirm step showing the balance before and after, the gateway's refusal
    shown as given. The money history shows "Debit · reason".
  - **Receipts waiting to be matched** on Queues, "waiting to match" on each vendor card, and the
    Database card saying what happens to receipts while the database is slow or away.
  - **Copy sender IDs and templates to several accounts** from Account › Approvals and from Assets ›
    Headers / Templates: tick rows, "Copy to accounts…", add target accounts in a typeahead. Approved
    rows stay approved (or copy as pending); nothing already in a target is overwritten; login-only
    rows are skipped unless widened to the whole account; a DLT template id is flagged; every copy is
    in the audit log.

**What an install notices**

- A new Kafka topic, `fireflo.receipts.in`, created by the gateway at start and by
  `fireflo broker init`.
- **In Kafka mode the local log now grows with traffic** and is trimmed as PostgreSQL catches up;
  `smsg.persist.log.max.mb` still caps it. Keep `FIREFLO_DATA_DIR` on a disk with room.
- Vendors no longer receive `ESME_RTHROTTLED` for receipts because the database is slow.
- **A platform that syncs the ledger (OMNI) must accept `entryType` `DEBIT` with a negative `delta`.**
- The nightly line `usage_daily rolled up … lines written or restated` again.
- The panel expects schema 1.127.0.

**Upgrading:** `fireflo-install update --migrate`, then the panel. Check the write-behind queue is empty
first (`fireflo health`: `persist_depth` all 0). A Kafka cluster stops every node first, as for every
migration. **Rollback:** the previous binary and panel; the schema can stay at 1.127.0.

**Known issues:**
- Credit held by another node is not released by a debit; it is counted once that node settles it.
- The statement month picker decides the current month by the browser's calendar.
- Carried from 0.15.2: an account's first second at a new port share can run about 10 % over it.

### 0.15.2 with control panel 0.15.2.0

A customer's rate now comes from the port it binds to, never from the vendor its traffic goes to.
A listener's Throughput limit becomes the port's submit budget, split between the customers sending
on it; a login's own TPS becomes a dedicated rate that comes first; a vendor's speed no longer caps
what customers may submit. One part of the gateway can now be restarted on its own (Kafka router or
consumers, the database pool, the write-behind store, a vendor's binds), and each SMPP worker counts
its delivery receipts. **Schema 1.125.0** (from 1.122.0: two registry rows and eight nullable
call-record columns, nothing rewritten): an update migrates in seconds, and a 0.15.1 gateway runs
unchanged on the new schema, so rolling back is the previous binary. Gateway `0a5b5572`,
control panel 0.15.2.0 (`8b08d8d`).

**The order at the door, per submit**

1. **The login's own TPS** (`app_credential.max_tps`, Account › Logins › TPS), when set: the login
   gets exactly that, from its own limiter. It is not drawn from the account's allowance, not
   counted in the port share, and it may be above the account's ceiling.
2. Else **the account's own ceiling** on that listener, `conf.maxRate.<account>`: exactly that,
   shared by the account's logins, outside the split, but counted as an active customer.
3. Else **the lower of** the listener's Default rate ceiling (`conf.maxRate.default`) and its
   **port share**: the listener's Throughput limit (`tps`) ÷ the customers active on it.

Over any of these a submit is answered `0x58` (`ESME_RTHROTTLED`) and not charged. 0 means
unlimited for every limit.

**What changes**

- **The port share.** A listener's `tps` ("Throughput limit") is the port's total submit budget.
  An active customer is an account bound to the listener that submitted within
  `smsg.port.share.active.seconds` (10 s, new, V1.123.0). With `tps = 1000` and five customers
  sending, each gets 200/s; when three stop, the two left get 500/s each within the window. Shares
  are recounted every second and at an account's first submit after a quiet spell; the cost per
  submit is one map write. In a cluster each node's listener has its own budget, and the cluster
  share applies to `conf.maxRate.*` only.
- **A login's TPS is dedicated** (it used to be able only to narrow the account's ceiling). In a
  cluster the login's rate is still shared by where its binds are.
- **A listener's `tps` no longer slows its receipts and MO** sent to customers.
- **A vendor never limits acceptance.** In memory mode a vendor's queue now holds its backlog limit
  (50,000 by default) instead of 10,000, so a slow vendor builds a backlog and is refused at that
  limit (`vendorBacklog`, `0x14`, before any charge) as in Kafka mode, instead of every customer
  being refused `queueFull` within seconds.
- **Restart one part, not the gateway:** `fireflo restart <part> [target] [--hard]` (and GraphQL
  `componentRestart`, admin token) restarts `persist`, `db`, `kafka-router`, `kafka-consumers`,
  `vendor-feed`, `vendor <name>`, `jobs` or `config` in the running process, with health before and
  after. Exempt from the licence: it works on an unlicensed gateway too.
- **The write-behind stall watchdog:** a persistence stream that holds records and writes nothing for
  `smsg.persist.stall.seconds` (new, V1.125.0) while the database answers is restarted in place, in
  one ERROR line; health shows `persist_streams` and a `stalled` writer state.
- **`FIREFLO_DB_SOCKET_TIMEOUT_MS`** (new environment variable, 120000 by default): a half-open
  database socket fails its statement instead of holding a connection for as long as the process runs.
- **The local log lives in the data directory** (`$FIREFLO_DATA_DIR/persist/log`), moved there at the
  first start (`persist.log.moved`), by copy when the two are separate mounts, as systemd's
  `ReadWritePaths=` makes them.
- **Receipts per worker:** each SMPP worker in health carries `receipts` beside `submitted`
  (received from the vendor on a vendor, sent to customers on a listener; never MO), capability
  `worker_receipts`.
- **The encoding of each exchange on the call record** (V1.124.0): received and sent `data_coding`,
  esm_class, characters and bytes per part, kept without the message body.
- **Fixed:** a Kafka vendor whose lag froze on one partition after an overload (a refused offset
  commit taken as made); an unpushed-receipt batch holding the same receipt twice failing whole
  and being rewritten row by row.
- **GraphQL:** `LimitSource` gains `PORT_SHARE`; `RateCeiling` and `ListenerThroughput` gain
  `portLimit` and `activeAccounts`; `componentRestart` is new. Additive.
- **Control panel 0.15.2.0:** every rate and limit field explains itself under the field (a
  listener's Throughput limit with its own wording, the Default rate ceiling, the per-account
  ceiling, binds per customer, a login's TPS, a vendor's Throughput limit, window, sending threads,
  backlog limits, the HTTP ceiling). Account › Limits names the source of each ceiling, such as
  "port share 1,000 ÷ 5" and "login (dedicated)". Sending threads show the gateway's default of 4.
  Every time on the panel follows one display zone: the billing zone (`smsg.billing.zone`) by
  default, or each viewer's choice from the clock in the top bar (platform, browser or UTC); day
  bars carry their billing day and chart tooltips are readable. The account overview shows its SMPP
  ceiling in the side card (Limits leaves the tab bar; its page is two columns with the ceiling form
  on the right). Servers and Vendors show MT beside DLR. Backlogs starts collapsed. /cp/queues
  restarts one gateway part (admins). The call record shows each exchange's encoding.

**What an install notices**

- **A listener with `tps > 0` now caps submits on its port** (split between its customers) **and
  no longer paces receipts.** A listener with `tps = 0`, the default, behaves as before. Check every
  listener's `tps` before upgrading; one set to pace receipts gains a submit ceiling of that size.
- **A login with a TPS may now exceed its account's ceiling** and no longer shares the account's
  allowance. Check logins whose TPS is above their account's.
- **Memory mode:** up to about 40 MB more heap per slow vendor can sit queued before
  `vendorBacklog` refuses.
- **The local log moves** from the working directory to `$FIREFLO_DATA_DIR/persist/log` at the first
  start (one INFO `persist.log.moved`).
- **Panel exports:** call-record and message CSV headers say `(UTC)` and three `_local` columns are
  added at the end in the requester's zone; tools reading columns by header name need updating.
  Panel timestamps use one fixed 24-hour format instead of the browser's locale.
- **The panel expects schema 1.125.0.**

**Upgrading:** an ordinary update: `fireflo-install update --migrate`, then the panel. **Check the
write-behind queue is empty first** (`fireflo health`: `persist_depth` all 0). A Kafka cluster stops
every node first, as for every migration. **Rollback:** the previous binary and panel; the schema can
stay at 1.125.0. A rolled-back 0.15.1 reads its log from the old directory: move
`$FIREFLO_DATA_DIR/persist/log` back first if it holds segments.

**Known issues:**
- The throttle log line says `limiter=account` when the port share is what refused.
- A vendor's in-memory queue size follows `backlog.max` from the vendor's next start or resume.
- An account's first second at a new share can run about 10 % over it (the rate limiter's
  one-second burst).
- A worker's MT figure (`submitted`) is summed over its current sessions and starts again when a bind
  is replaced; `receipts` counts since the gateway started.
- On a slow database an account's credit refill can land late and refuse submits `0x14`
  (creditPending, uncharged) for a few seconds; database speed, not the rate rules, is the limit.
- The statement month picker decides the current month by the browser's calendar.
- Carried from 0.15.1: a message accepted before a crash and sent after it can lack a price; a
  door refusal is outside the V1.122.0 unique key; 5,000 TPS is unmeasured on production-class
  hardware (the staging box tops out near 1,100/s).

### 0.15.1 with control panel 0.15.1.0

PostgreSQL taken off the SMSC path, so a slow database no longer stops traffic or blanks the
charts. Ingress and vendor threads never wait on the database, credit blocks grow while it is
slow, and the door admits only what it can write. Also: per-vendor backlog limits, a stop that
closes ingress first, operators can see why an account runs at N/s, the 1h and 24h charts served
from the gateway's memory, usage by login, a Connectivity page in the top bar, and `fireflo load`
to drive SMPP traffic into a gateway as one of its customers. **Schema
1.122.0** (from 1.114.0, in one migration run of eight migrations, V1.115.0 to V1.122.0).
**Take a dump first**, then `fireflo-install update` migrates. A Kafka cluster stops every node,
`--migrate` on the first and `--no-migrate` on the rest, as for 0.14.0. V1.122.0 builds unique keys
on the live `cdr_final` and `cdr_rejected` days `CONCURRENTLY`. That takes about 30 s per
five-million-row live day, and the live tables stay writable throughout. A 0.15.0 gateway cannot
write `usage_daily` after V1.115.0, so rolling back is `fireflo db restore` of that dump (below),
not swapping the binary back. Gateway `c0a3e65c`, control panel 0.15.1.0 (`454c235`).

**Billing and throughput**

- **A hand-off whose outcome is unknown is always recorded.** If a Kafka hand-off times out
  without a clear answer, the message is no longer refunded and then sent. It is answered with its
  message id (SMPP `0x14` + `message_id`, REST `503 OUTCOME_UNKNOWN`) and kept in
  `ingress_outcome_unknown` (V1.116.0). A resolver settles it after the deadline: landed if any call
  record exists, otherwise refunded once. The row is queued and written on a reserved connection
  with retries, and spilled to `data/persist/outcome-unknown` across a stop. So it is never lost when
  the main pool is saturated, which caused about 808 of the rc7 bench's 1,182 charged-but-unpriced
  messages. On staging the charged total now equals priced plus open unknown hand-offs.
- **Credit never waits on the database, and the block grows while it is slow.** A refill starts at
  half the block (`smsg.balance.block.seconds` 10, `smsg.balance.refill.watermark.percent` 50,
  were 5 and 20). The first blocks are reserved at start for up to 5,000 accounts, most active
  first (`smsg.balance.prewarm.max.accounts`). A block that is not in hand yet is refused at once,
  uncharged, as `creditPending` (SMPP `0x14`, REST 503); it is never waited for. While the database
  is degraded, or a refill was slow, the block doubles at each refill (10, 20, 40, 80, 120 s), and
  it halves back once refills are quick. `FIREFLO_BALANCE_BLOCK_MAX_SECONDS` (120) caps the growth
  and `FIREFLO_BALANCE_BLOCK_MAX_MESSAGES` (200000) caps a block in messages at the account's
  price. `smsg.balance.block.max` (currency) now applies only when an operator has set it. On rc7,
  122,917 submits were refused `creditPending` although only 1 of 101 refills failed. Health shows
  `blocks_grown` and `block_seconds_max_seen`; the log shows `balance.block.grow` / `.shrink`.
- **Accept and queue when PostgreSQL is slow.** A slow database no longer refuses new submits. A
  submit is accepted (debited from the in-memory credit block, handed to Kafka or the in-memory
  router) while the credit block has funds and the local log is under its cap; what it costs
  PostgreSQL queues in the persistence bus and the local log and is written as the database allows.
  The only database-driven refusal left is the log's cap: at 90 % of `smsg.persist.log.max.mb`
  (8192, about 45 minutes at 3,000/s) new submits are refused `dbUnavailable` before any charge
  (SMPP `0x14`, REST `503 DB_UNAVAILABLE`, GraphQL `DB_UNAVAILABLE`; `db_admission_reason`
  `logCap`). The latency monitor (`smsg.db.latency.lowwater.ms` 500, `.highwater.ms` 2000) still
  slows and pauses the bus's writers, paces the replay and grows the credit blocks;
  `smsg.persist.lag.max.seconds` (60) is now a WARN and health `persist_lag_over_max`, never a
  refusal. Exposure: unwritten rows are bounded by the log's cap, reports run behind by the
  persistence lag, and receipts for messages still in the log are held until their record lands.
  Health shows `db_admission` (the database's state; `REFUSING` no longer refuses),
  `db_admission_reason`, `persist_lag_over_max` and `db_write_rate`; capability
  `db_admission_queue`.
- **An outcome or refusal is never written twice (V1.122.0).** The live `cdr_final` and
  `cdr_rejected` gain unique keys: `uq_cdr_final_outcome` on (`gateway_msg_id`, `part_no`,
  `final_state`, `final_at`) and `uq_cdr_rejected_refusal` on (`gateway_msg_id`, `rejected_at`,
  `reason`). Every writer skips a copy (`ON CONFLICT DO NOTHING`), so a batch replayed after a lost
  commit, a kill or a spill import leaves one row. The migration removes copies it finds on the
  live days (lowest id kept, count logged as `v1.122.duplicates.removed`). The archives are not
  touched. The expiry sweep now closes a re-routed part once, not once per attempt.
- **Per-vendor backlog limits (V1.116.0).** A vendor that stops sending no longer makes the gateway
  accept, charge, and leave messages to expire on Kafka unread (staging lost 3,380 that way). Each
  vendor's backlog is judged against `smsg.vendor.backlog.max` (50000) and `.max.age.seconds` (600),
  which can be overridden per vendor. Past three quarters of a limit a group prefers another member.
  Past the limit, a submit with no usable failover is refused `vendorBacklog` before the charge.
  A message routed to an unbound vendor fails over at once if it can, or else waits
  `smsg.vendor.unbound.refuse.after.seconds` (600) and is then refused `vendorUnavailable`. A message
  that waits past `smsg.vendor.backlog.expire.seconds` (24 h) is expired, refunded once and never
  billed. An accepted message waits for an over-limit vendor rather than being given up. The panel
  shows each vendor's backlog against its limits and warns when one is in trouble. Health and
  GraphQL show `vendorBacklog`; metrics are `fireflo_vendor_backlog_*`.
- **A paused member of a route group is routed around.** Pausing one vendor of a group ("Pause
  sending, queue kept") used to leave it eligible: the router kept picking it and every pick parked
  in its held queue until the backlog limit. Now a paused member is left out while another member is
  up, so the rest of the group carries the traffic; its own queue stays held. With every member
  paused, messages wait on the first as before. Health and GraphQL report the state `PAUSED`, and
  Connectivity reads "paused · routed around". Suspend still stops a vendor and routes around it.
- **Stall watchdog.** In memory mode, a vendor worker whose send window filled could wait forever
  on its own queue, and resuming after Stop sending lost what did not fit. Both are fixed. A bound
  vendor with messages waiting that sends nothing for `smsg.vendor.stall.seconds` (30) is now
  recycled (rebound, queue kept), with an ERROR `vendor.stalled` and
  `fireflo_vendor_stalled_total`, in both modes.
- **A late `ESME_ROK` is priced once.** A vendor acceptance that arrives after the gateway gave up
  on the submit is recorded as sent and priced, unless it was already priced, and the waiting retry
  is not sent again. This accounted for 194 of 334 charged-without-a-price messages on staging.
- **A stop closes ingress first.** On a restart, submits in the last seconds were refused
  `ESME_RMSGQFUL` / `queueFull`. A stop now runs in a fixed order: batches finish to a boundary,
  then every ingress closes before any charge. SMPP binds are refused and `submit_sm` is answered
  `ESME_RTHROTTLED`; `/secure/send` and `/secure/sendbatch` answer `503` with `Retry-After` and code
  `SHUTTING_DOWN`; GraphQL `send` answers `SHUTTING_DOWN`; each is recorded `shuttingDown`. The
  router then drains for up to `smsg.shutdown.drain.seconds` (10; on Kafka until the router group's
  lag is 0), followed by the workers, routing, balances and the rest.
- **PostgreSQL commits per message fell from 3.7 to 0.05** (staging bench, 1,000/s, rc3 against
  rc7). Every write the message path makes goes through one persistence bus. The bus has a stream
  per kind of write, a short linger (50 ms for call records, 20 ms for receipts), batches of 200,
  idempotent SQL, and a spill to the local log when the database is slow or away. The receipt
  store writes behind and decides receipts in memory. Late receipts are decided in batches, and
  receipt updates are HOT (V1.119.0: `dlr_message` keeps one index the receipt does not touch,
  fillfactor 50 on new days). The router no longer waits per record on Kafka (`outSms.routing.threads`
  defaults to `auto`). Vendors get four send lanes, client event loops per core, and responses
  handled off the I/O thread. Unbound receipts leave the deliver thread, and the rollup restates
  in three passes with back-off. The laptop sustains 3,000/s with receipts.
- **A slow database never stops the vendors.** Vendor leases have reserved connections (`lease`
  lane); the heartbeat and credit refills have another (`control` lane), so the bus cannot starve
  them. The bus slows down when the database is degraded and pauses (spilling to the local log)
  when it is refusing. It never holds more than `smsg.persist.writers.max` (2) connections. A lone
  node whose lease store is unreachable no longer fences its own vendors
  (`vendor.lease.fence.deferred`); with another node alive, fencing is as before. On rc6 both
  vendors were fenced mid-traffic.
- **No log flood from refusals.** A refused submit is counted per listener and status and logged
  once per 10 s, not as a WARN with a stack trace each time (rc7 wrote 100 MB of log a minute).
  Real errors in the log files carry their stack traces again; those were missing since an earlier
  format change.

**Transparency: why is a client at N/s**

- **Account › Limits.** Per SMPP listener, this shows the account's ceiling and the setting that
  produced it (account override, listener default, all listeners, login, unlimited): configured ×
  share = effective. Alongside it are live TPS against the ceiling, binds against the bind limit,
  and throttles over 1 minute, 5 minutes, 1 hour and since start. Login rows show which limit
  binds, and settings that are ignored are named. "Set ceiling for this account on this listener…"
  writes `conf.maxRate.<id>`. The listener's settings tab has an overrides editor, and every ceiling
  on the sessions list carries its source ("≤250 · override"). Deleting an account's rate override
  now takes effect at once.
- **Listener Status tab.** Shows live clients, messages per second against the ceiling, a chart by
  account, login or total, one row per account × login, and Stop accepting / Resume. It makes no
  database read.
- **Connectivity, from the top bar.** A tiered live map of clients, listeners, the gateway and
  vendors, with flows, zoom, search, focus and box actions (pause, resume, disconnect). It is now in
  the top bar before the health pill, not in the sidebar. Every box shows MT and DLR counts over
  the last hour (from the gateway's memory) or since bind. The page reads nothing from PostgreSQL:
  routing comes from the router's own view (GraphQL `routing`, capability `routing_view`), and all
  of it restarts from zero with the gateway. Also on the map:
  - a node box that shows its queue, with ▲ while it rises and an orange face past its line;
  - route groups drawn as a frame around their vendors;
  - a Database box beside the node, coloured by the database's state, and red dashed edges back to
    the clients for refused MTs with their reasons;
  - three live counters in the card footer: MT total with ACK / NACK, DLR total with IN / OUT, and
    PostgreSQL rows written with the queue (GraphQL `liveCounters`, capability `live_counters`);
  - the totals line and the live / pause icons in the footer.

  A slow gateway no longer reads "could not reach gateway": the page keeps its last data and says
  "gateway slow, showing data from HH:MM:SS", and the counters poll backs off from 2 s to 5 s.
- **SMPP throttles on the Refused page.** `0x58` throttles are kept a minute at a time in the new
  `smpp_throttle_minute` (V1.118.0, kept 35 days, `smsg.throttle.retention.days`); there is no row
  per refused PDU. The Refused page shows them as a strip, and the delivery check names the key to
  raise. New refusal labels: `dbUnavailable`, `creditPending`, `vendorBacklog`, `vendorUnavailable`.
- **GraphQL `accountThroughput`** (capability `account_throughput`) answers the same question for
  API users. `Session.limitSource` / `loginTpsLimit` and `health.throttling` list the top accounts
  throttled in the last minute.

**Charts from memory**

- **The 1h and 24h charts no longer read PostgreSQL.** Each node keeps its last 25 hours minute by
  minute in memory and serves GraphQL `liveSeries`, `liveReceiptQuality` and `liveFailures`
  (capability `live_series`, READ access). After a restart, the hours before the start are filled
  from `usage_hourly`. The panel sums every node of a cluster and falls back to SQL when the gateway
  cannot answer. The Overview says which source answered and marks where the live series starts.
  7d and 30d stay on the daily summaries.
- **Deeper Overview sunbursts.** The failure ring goes five levels deep (account, vendor, state,
  receipt state, codes) and the vendor ring four (split by account), with zoom at every level.
- **Footer data-source stat.** The operator footer adds, beside "Page generated in", the database
  host and the time its reads took ("DB 10.0.0.2:5432 128 ms (3 reads)"), the gateway's, or "from
  cache". A page served from memory shows only the gateway.
- **The panel stays usable while the database is slow.** The per-request operator check is kept
  for 5 s and served stale for up to a minute when the database does not answer. GraphQL-only
  pages (health, Status, Connectivity) no longer hang behind it.

**Reporting and pages**

- **Usage by login on finished days (V1.115.0).** `usage_daily` gains `system_id` in its primary
  key. Days rolled up before keep `''`, which stands for every login; a re-roll splits such a day
  only when the call records reproduce its money exactly. The OMNI sync feed's daily rows still sum
  over logins. Two typeahead indexes serve the panel's new filters.
- **Statement split by product or by login**, in the chart and the table alike. **The Usage page
  is rebuilt** with these parts:
  - account and login typeahead, a product select and an optional From/To, applied with Go;
  - one row per account, login and product, paged 50 at a time, each opening to its hours or days;
  - summaries only, never the call records.
- **Node information on the Gateway page.** The Nodes table moves into a section under the Gateway
  title, and `/cp/nodes` redirects to it.
- **Queues cards.** The Kafka backbone card links to the Kafka topics page, and that sidebar row
  goes. The Database card shows three blocks: the gateway's connection, the panel's pools, and
  admission with its thresholds, refusals, receipt buffer and spill. Its Slow queries footer
  replaces the Slow queries sidebar row.

**Operations**

- **`fireflo load`: SMPP traffic into a running gateway as one of its customers.** It binds to the
  customer's listener with their login (`--system-id`, `--password` or `--password-file`, optional
  `--system-type`, a transceiver or a TX+RX pair) and submits at `--tps` for `--seconds` or
  `--count`. Content comes from `--body` or `--body-file` (one message per line, in turn), encoded
  GSM-7 or UCS-2 and split into parts as the gateway would. Destinations run from `--to` across
  `--to-spread` numbers. It answers receipts and sorts them by state, and prints a progress line
  every 10 s and a summary (text, or `--json`): refusals per SMPP status, latency and receipts. It
  speaks SMPP only and reads no database. **It is real traffic**: every accepted message is priced,
  charged to the account and routed by the normal rules, so `--to` has no default and the run waits
  for `y` unless `--yes`. Ships in the native binary and the JVM build. See docs/27.

**Durability and storage**

- **Memory mode keeps a local log.** Every accepted submit is appended to `data/persist/log`, and
  the log is replayed onto the router queue before the listeners open. A `kill -9` in memory mode
  no longer loses accepted messages. Settings:
  - `smsg.persist.log.enabled`: true in memory mode, false on Kafka;
  - `.fsync.ms`: 5;
  - `.segment.mb`: 64;
  - `.max.mb`: 8192 (past it the door refuses, uncharged).
  The submit is acknowledged **before** the group fsync.
- **Index diet on the live call records (V1.117.0).** The hot `cdr_submit` days drop the product
  and UTC billing-day indexes (eleven index entries per message to nine). `vendor_time` stays, for
  the Messages search by vendor. The mover builds the archive's indexes on a day before it
  detaches it, so the move's lock stays catalogue-sized. Inserts are 11-22 % faster.

**What an install notices**

- **New gateway environment variables**, read once at start:
  - `FIREFLO_BALANCE_BLOCK_MAX_SECONDS` (`120`)
  - `FIREFLO_BALANCE_BLOCK_MAX_MESSAGES` (`200000`)
  - `FIREFLO_TRAFFIC_LEDGER_MAX_KEYS` (`5000`; about 114 KB per active account/login/listener/
    product and 168 KB per vendor/account, so 50 accounts × 3 logins on one listener is about
    17 MB)
  - `FIREFLO_DB_STATEMENT_TIMEOUT_MS` (`30000`; any one statement on the main pool is cancelled at
    30 s, but migrations and the nightly whole-day jobs are not bound by it)

  The defaults are fine; `conf.example/fireflo.env` and docs/09 document each one.
- **Changed defaults:**
  - credit block `smsg.balance.block.seconds` 10, refill watermark 50 % (were 5 and 20);
  - `smsg.balance.block.max` is unset (it was 10,000,000 always; an install that set it keeps its
    cap and the old behaviour);
  - resident receipts `smsg.dlr.store.resident.seconds` 600 and `.resident.max` 500,000 (were 30 and
    50,000), capped at 128 MB;
  - router threads `outSms.routing.threads` `auto` (on Kafka, from the router partitions and
    cores; was 2);
  - vendor `threadCount` 4 (was 1);
  - `smsg.kafka.vendor.inflight` 500 (was 200).

  Registry rows for every new and changed key arrive with V1.116.0, V1.118.0, V1.120.0 and V1.121.0.
- **OMNI and any other API client must accept `SendStatus` `DB_UNAVAILABLE` and `SHUTTING_DOWN`**
  (REST `503` with `Retry-After`) as retryable answers.
- **A funded account that was not pre-warmed** gets one `0x14` `creditPending` on its first message
  after a gateway start, instead of a wait.
- **Up to 120 s of an account's spend may sit in `reserved` while the database is slow.** It shows
  as reserved, not available. It is returned on a clean stop; after a crash it waits for the next
  start's reconcile, which charges it exactly.
- **Receipt rows may lag one linger (about 20 ms) behind the receipt**, and call records about
  50 ms. In Kafka mode a `kill -9` loses at most one linger of database writes, all replayable.
- **Memory mode acknowledges before the fsync.** A process crash loses nothing. A power cut or
  kernel panic can lose up to one fsync interval (about 5 ms) of acknowledged submits. Expect a
  `data/persist/log` directory written to on every call record.
- **The hot `cdr_submit` days lose `idx_cdr_submit_product_time` and
  `idx_cdr_submit_billing_day_utc`** (V1.117.0). Anything outside FireFlo that filters live days by
  product should bound `submitted_at`.
- **`dlr_message` loses `dlr_message_deadline_idx` and `dlr_message_account_idx`** and gains
  `dlr_message_submitted_idx` (V1.119.0). New day partitions get fillfactor 50, so receipt updates
  write no index entry. `smsg.dlr.store.count.resync.seconds` and
  `smsg.usage.hourly.restate.minutes` are retired; an hour is now restated three times
  (`smsg.usage.restate.passes.minutes` `5,60,1560`).
- **Log files no longer carry a stack trace per refusal**; expect one line per listener and status
  every 10 s.
- **New tables:** `vendor_queue_expiry`, `ingress_outcome_unknown` (V1.116.0) and
  `smpp_throttle_minute` (V1.118.0).
- **Every Flyway run** (start-up, `fireflo db migrate`) takes PostgreSQL's session advisory lock.
  A transaction left open elsewhere in the database holds the V1.122.0 build up.
- **The panel expects schema 1.122.0.**
- **A new operator verb, `fireflo load`.** No environment variable, setting or schema change comes
  with it.

**Upgrading:** take a dump (`pg_dump -Fc`, or the backup `fireflo-install` offers), then stop every
gateway node. Update and migrate (1.114.0 to 1.122.0). Most of the run is catalogue changes and
registry rows. V1.122.0 takes about 30 s per five-million-row live `cdr_final` day on a 4-core
machine, roughly 1.5-2 minutes for a three-day hot window at 5.7 M a day; the live tables stay
writable and nothing is copied. Close long-open transactions first. Start gateway 0.15.1 and panel
0.15.1.0 together. A slow database is now accepted and queued rather than refused, so an install
still on PostgreSQL's default tuning shows it as a growing persistence lag and local log, not as
refusals. Tune `postgresql.conf` (`shared_buffers`, `effective_cache_size`, `work_mem`,
`max_wal_size`) in the same window. For the first days, watch these:
- `db_admission` / `db_admission_reason`, `persist_writer`, `persist_lag_over_max`,
  `persist_log_bytes` against the cap, and `fireflo_balance_credit_pending_total`;
- `vendor.lease.fence.deferred`;
- the daily charged-versus-priced query in docs/23.

**Rollback:** stop every node, `FIREFLO_DB_RESTORE=true fireflo db restore DUMP`,
`fireflo-install rollback`, start. Never `pg_restore --clean`. The 0.15.0 binary cannot write
`usage_daily` on schema 1.115.0 or later.

**Known issues:**
- The first real archive move on staging (0.15.0's nightly `cdr-archive` mover) is still pending
  verification: it has not been recorded as checked (move log, rows before = after, `lock_ms`,
  tiers equivalence). Until it is, `fireflo cdr tier move --dry-run` shows what it will do.
- From 0.14.4: after a crash, a message accepted before the crash and sent after it can be recorded
  with no price, when the call record that carried its price was lost with the crash. The charge
  stands (the message was sent), so the ledger can exceed priced call records by those few messages
  (3 of 49,995 over two `kill -9`s on staging). Planned for 0.15.2.
- When the database disk filled during a staging load test (0.15.0, 2026-10-28), 68 of ~473,000
  messages were sent and priced but not charged: an under-charge of 74,800, never an over-charge.
  It has not been reproduced, and a disk-free guard is planned for 0.15.2. Keep the database volume
  from filling. Call records spill to `~/gateway/data/cdr/spill` and must be re-imported with
  `fireflo queue archive spill --include-today --yes`.
- A refusal at the door carries no `gateway_msg_id`, so it stays outside the V1.122.0 unique key. A
  replayed door refusal can still be written twice.
- At 7d and 30d the failure ring cannot name the vendor for hours served from the summary
  (`usage_failure_hourly` keys on no vendor); those slices read vendor unknown.
- On the Connectivity page in "since bind" mode, vendor boxes show no DLR count (the gateway counts
  no receipts on a vendor session). "Last hour" has them.
- Charts on the live path show "not recorded" for the interim-receipt fields, and pending revenue
  as zero.
- 5,000 TPS has not yet been measured on production-class hardware. The staging box saturates its
  disk at about 900/s; the laptop sustains 3,000/s.
- While PostgreSQL is slower than the traffic, reports (usage, statements, the Messages page) run
  behind by the persistence lag, and receipts for messages whose record is still in the local log
  are held until it lands. Past the log's cap (90 % of `smsg.persist.log.max.mb`) new submits are
  refused `dbUnavailable`, uncharged.
- REST sends that carry a `client_ref` still make the reference's claim in PostgreSQL, so on a slow
  database they wait for that one statement (SMPP submits do not).

### 0.15.0 with control panel 0.15.0.0

Live and archive call-record tables, a redesigned Archives page, a rollback that works on this
schema (`fireflo db restore`), faster statements and lookups, and two-step sign-in for panel
operators. **Schema 1.114.0** (from 1.111.0: V1.112.0 splits the call records into live and
archive, V1.113.0 splits `usage_hourly` by login, V1.114.0 adds the operators' two-step sign-in).
**Take a dump first**, then `fireflo-install update` migrates; a Kafka cluster stops every node,
`--migrate` on the first and `--no-migrate` on the rest, as for 0.14.0. A 0.14 gateway cannot run
against the new schema, so rolling back is restoring that dump (below), not swapping the binary
back. Gateway `89b8099`, control panel 0.15.0.0 (`42a17cc`).

- **Live and archive call records (V1.112.0).** `cdr_submit`, `cdr_final`, `cdr_interim`,
  `cdr_event` and `cdr_rejected` become `<t>_archive` -- a rename, seconds on any size of database,
  nothing copied -- and new `<t>` tables partitioned by UTC day take live traffic, with `<t>_all`
  views over both. A mover (cluster job `cdr-archive`, **on by default**, `smsg.cdr.archive.schedule`
  `daily 01:30` UTC or `weekly DAY HH:MM`) moves every settled day older than `smsg.cdr.hot.days`
  (3, at least 3) to the archive by re-attaching its partition. **Nothing is deleted**: `fireflo
  usage purge` stays the only way call records are removed. Every reader picks live or all by its
  window, so statements, usage and the portal give the same figures. `fireflo cdr tier status` and
  `fireflo cdr tier move --dry-run` show where things stand; `cdrStorage` on the operator API. Every
  grant on the old tables is carried to the new live tables and, as `SELECT`, to the `_all` views,
  so `fireflo_sync` and other read-only roles keep working; anything outside FireFlo that reads old
  days from `cdr_submit` should read `cdr_submit_all`.
- **Archives page redesigned** (`/cp/archives`): call-record storage (live window, last moves,
  the four archive settings) and queue housekeeping on one page.
- **`fireflo db restore DUMP`, the rollback that works.** `pg_restore --clean` fails part-way on
  every 0.14+ schema (`cannot drop inherited constraint ...`, from the partitioned tables). The new
  verb drops the gateway role's objects and loads the dump in one transaction, so the database is
  the dump's or untouched; it refuses while a node is running and needs `FIREFLO_DB_RESTORE=true`.
  docs/20 has the same procedure in plain SQL for older builds.
- **Faster:** the account statement asks for the tier only when it needs to; the Accounts page's
  24 hours read whole hours from `usage_hourly`; every receipt and outcome lookup is bounded by the
  submit's time, so it skips partitions; OMNI sync reads never fall onto a generic plan.
- **The Accounts 24 hours keep their split by login (V1.113.0).** `usage_hourly` gains the login
  (`system_id`) in its key; hours summarised before the upgrade keep `''` until the next restate.
- **Two-step sign-in for panel operators (V1.114.0).** Admins and operators can add an
  authenticator app (the user menu, Two-factor authentication, at `/cp/two-factor`); customers are
  never asked. Opt-in: nobody is enrolled
  at the upgrade, and an admin can require it for every operator
  (`smsg.panel.operator.totp.required`, off). Five wrong codes lock that operator's code step for
  15 minutes, doubling up to 24 hours. `fireflo user totp-reset --email ADDR` clears a lost
  factor or a lockout. **Set `FIREFLO_SECRETS_KEY` on the panel before anyone enrols**, and make
  sure every admin knows the reset exists before turning the requirement on.
- **Security fixes in the panel.** A session's password stamp is refreshed only with the server's
  proof, so a cookie stolen before a password reset can no longer outlive it. The sign-in lockout
  counts an attempt before anything is awaited, so a parallel burst can no longer get past the
  limit.

**Upgrading:** take a dump (`pg_dump -Fc`, or the backup `fireflo-install` offers); stop every
gateway node; update and migrate (1.111.0 to 1.114.0); start gateway 0.15.0 and panel 0.15.0.0
together. The first archive move runs at the 01:30 UTC that first finds a settled day, about three
days after the upgrade. If `backfillOutcomeAccounts` has not been run since 0.14.4, run it (repeat
until it reports nothing left). **Rollback:** stop every node, `FIREFLO_DB_RESTORE=true fireflo db
restore DUMP`, `fireflo-install rollback`, start. Never `pg_restore --clean`.

**Known issues:**
- The first real archive move on staging is pending verification (2026-10-29 01:30 UTC). Until it
  has run, `fireflo cdr tier move --dry-run` shows what it will do.
- A gateway stopping or restarting refuses submits that arrive in its last seconds with
  `queueFull` (`ESME_RMSGQFUL`), in a short burst. Fixed in 0.15.1 (ingress closes first).
- In Kafka mode, a message routed to a vendor or route group with no bound member waits on its
  topic; if Kafka's retention deletes it first, it was charged and never sent. A fix is planned.
- From 0.14.4: after a crash, a message accepted before the crash and sent after it can be recorded
  with no price when the call record that carried its price was lost with the crash; the charge
  stands (the message was sent), so the ledger can exceed priced call records by those few messages
  (3 of 49,995 over two `kill -9`s on staging).

### 0.14.4 with control panel 0.14.4.0

A crash no longer leaves spending uncharged, statements that open instead of timing out, faster and
bounded usage rollups, and an OMNI sync feed that answers inside its timeout. **Schema 1.111.0**
(new tables `balance_generation`, `balance_settle_mark` and `balance_charge_tally`):
`fireflo-install update` migrates; a Kafka cluster stops every node, `--migrate` on the first and
`--no-migrate` on the rest, as for 0.14.0. Gateway `a638855`, control panel 0.14.4.0 (`7ff5172`).

- **Crash billing fixed.** A gateway killed outright (`kill -9`, the OOM killer, power loss) used to
  lose the spending it had not yet settled, and those messages went uncharged (472 after two kills
  on the 0.14.3 staging retest). Each prepaid charge is now tagged with the gateway run that took
  it, and the call-record writer counts every priced call record under its tag. When the node starts
  again, or another node's reaper declares it dead, what was priced after its last settlement is
  charged once, from the priced call records -- a `SPEND` row noted `crash reconcile:`, a WARN
  `balance.hold.reconciled`. A refund of an already settled charge is now made durable at once by a
  batching writer, so a crash can no longer lose it and leave the customer paying for an undelivered
  message. Every billing transaction is bounded (`idle_in_transaction_session_timeout`,
  `lock_timeout`, `statement_timeout`), so a frozen node cannot block the others. New metrics
  `fireflo_balance_hold_reconciled_total`, `fireflo_balance_hold_reconciled_amount_total`,
  `fireflo_balance_hold_reconcile_deferred_total`, `fireflo_balance_refunds_pending`,
  `fireflo_balance_refunds_written_total`, `fireflo_balance_refunds_fellback_total`,
  `fireflo_balance_refunds_unknown_total` and `fireflo_balance_tally_failed_total`. A normal stop
  settles first and reconciles nothing.
- **Statements open instead of timing out.** The account statement and the customer portal
  statement no longer read on every change of the dates: pick a period and press **Show**. A loading
  card shows while it reads, and the page has the Usage page's layout. The summary is split at a
  boundary day, and the last hours come from the hourly summary rather than every call record. Sent,
  Failed and Not billed can differ by one for a message retried across an hour boundary; money is
  exact.
- **Faster, bounded usage rollups.** The failure-reason rollup reads only the window's own messages
  (a one-minute tick from 0.9 s to well under a millisecond; restating an hour a day back from 9 s to
  under 2 s). Each rollup transaction is bounded at 120 s, so one slow statement cannot stall every
  node's tick, and a gateway catching up after an outage works through the gap in one-hour windows,
  keeping each one it finishes.
- **Late receipts reach the daily lines.** The nightly run now also settles the two days before
  yesterday, so receipts and expiries that arrived after midnight show in those days' delivery
  figures. Submitted, billed and money never move.
- **OMNI sync answers within its 5 s timeout.** `platform.sync.outcomes` used to be cancelled at the
  sync statement timeout on a large history (10.9 s for one page on staging; now 193 ms). A page may
  now be short, or empty, with `hasNextPage` true while outcomes without an account remain -- keep
  following `endCursor`. A read that still hits the timeout is refused with code `TIMED_OUT`, asking
  for a smaller `first`. The expiry sweep now records the account on the outcomes it writes, and the
  messages feed gives one outcome per message (a real receipt wins over a swept EXPIRED).
- **Operators: run `backfillOutcomeAccounts` once.** The admin GraphQL mutation fills in the account
  on older outcomes that have none; repeat it until it reports nothing left to update. Until then
  those outcomes take the slower path in the sync feed.

**Known limits:** after a crash, a message accepted before the crash and sent after it can be
recorded with no price when the call record that carried its price was lost with the crash; the
charge stands (the message was sent), so the ledger can exceed priced call records by those few
messages (3 of 49,995 over two `kill -9`s on staging). Call records spilled to file because the
database refused their batch are not reconciled. A crash on 0.14.3 or earlier cannot be recovered:
its charges were never tagged (docs/23 has the query to find the gap).

### 0.14.3 with control panel 0.14.3.0

Exactly-once routing on Kafka, REST batches that survive a restart, a Kafka topics page, and no
second copy of an SMPP submit whose outcome is unknown. **Schema 1.110.0** (new tables `rest_batch`
and `rest_batch_callback`, plus config-registry rows): `fireflo-install update` migrates; a Kafka
cluster stops every node, `--migrate` on the first and `--no-migrate` on the rest, as for 0.14.0.
Gateway `745db1b`, control panel 0.14.3.0 (`40b5aa4`).

- **Exactly-once routing on the Kafka backbone.** The router reads, routes and records its position
  in one Kafka transaction per router thread, and every consumer downstream reads committed records
  only, so a router that cannot commit its offsets (an overloaded host, a rebalance) no longer sends
  a message a second time. On by default (`smsg.kafka.router.transactions`); a broker without
  transactions is refused at start, naming the switch. Records the router produces carry an id
  derived from the router record, so a copy is recognised as one. Adds up to ~100 ms per message.
  Console consumers need `--isolation-level read_committed` to see what the gateway sees.
- **REST batches are durable.** `/secure/sendbatch` stores a batch before answering `200`; a
  scheduled batch runs at its time on whichever node is up, and a running one is carried on from
  where it stopped -- by another node if its node dies. New `GET /secure/batch/{id}`,
  `GET /secure/batches` and `DELETE /secure/batch/{id}` (cancel: what is unsent is neither sent nor
  billed). Callbacks go through an outbox (and the Kafka webhook topic in Kafka mode), so none is
  lost to a crash -- one may arrive twice; deduplicate on `batchId` and `to`. The one message in hand
  when a node dies is reported to `errback_url` as `outcome unknown after gateway restart; id=…`
  rather than sent again. `callback_url`, `errback_url` and `schedule_at` belong inside
  `batch_config`; put beside `messages` they are now refused with `400` (they used to be ignored).
- **An SMPP submit whose outcome is unknown is not sent twice.** A write to the vendor that timed out
  after the message was already on its way used to be retried at once, so the vendor got two copies.
  It is now held as outcome-unknown: a late answer is recorded once, and no answer within
  `request.tout` is handled like any unanswered request (`status.*` policy). New
  `smpp.submit.ambiguous` logs and meters. Only the first acceptance of a message is priced.
- **Kafka topics page** in the control panel (`/cp/kafka`) and a `kafkaTopics` GraphQL query: every
  topic with its role, the servers and vendors that use it, partitions, messages kept, consumer
  groups, lag and the node holding it -- read from the broker without consuming anything.
- `smsg.restapi.batch.queue.highwater` is editable in the panel again (it was listed as retired).

**Known issue, fixed in 0.14.4:** a gateway that is killed outright (`kill -9`, power loss -- not a
normal stop or restart, which settles first) loses the last few seconds of spending it had not yet
written to the database, and those messages are not charged. It never over-charges; the call records
are complete, so the difference can be reconciled from `cdr_submit`. Present since per-node credit
holds (0.14.0).

**Still at-least-once by nature:** an SMPP answer slower than `request.tout`, a vendor connection
that dies after the write, and a batch callback around a crash. See docs/04 and docs/06.

### 0.14.2 with control panel 0.14.2.0

Fixes found on a customer upgrade and by a 270,000-message REST batch load test on Kafka. **No
schema change** (1.109.0), no configuration change required: `fireflo-install update --from
./gateway` as for any fix release (a Kafka install adds `--migrate` on the first node, as before).
Gateway `65a3e82`, control panel 0.14.2.0 (`31a12de`).

- **The native gateway named itself after the machine it was built on.** The node id
  (`FIREFLO_INSTANCE_ID`, else the host name) was resolved while the native image was built, so every
  native 0.13 and 0.14 gateway called itself `thinkpad.local` whatever `FIREFLO_INSTANCE_ID` said --
  harmless on one node, broken for a native Kafka cluster (every node the same id).
  `FIREFLO_NODE_PORT_OFFSET` was frozen at 0 the same way. Both are now read when the gateway starts;
  a Kafka node whose id does not match `FIREFLO_INSTANCE_ID` refuses to start, and `fireflo verify`
  fails on a mismatch. **On upgrade a native node comes up under its real id**: what it held under
  `thinkpad.local` (credit holds, vendor leases, sessions) is released by the dead-node cleanup
  within seconds. The Java build was never affected. New `fireflo node self` prints the id.
- **Kafka mode no longer loses or strands messages when a vendor is down or restarting.**
  - A route group sent messages to a member whose vendor no node had bound, whenever that
    vendor's lease lapsed; they waited, charged, on its topic. A group now prefers a member some
    node reports bound.
  - A vendor worker restarted while records were waiting locally dropped them as duplicates when
    Kafka delivered them again. A redelivery is now decided by what the earlier take reached; an
    abandoned take is processed again.
  - Both have been present since 0.14.0, in Kafka mode only. How to find affected messages:
    see the gateway's customer-notices guide, section 0.14.2.
- **`FIREFLO_QUEUE_PROVIDER` and `FIREFLO_KAFKA_BOOTSTRAP` in `fireflo.env`** choose the queue and
  the broker, and win over `smsg.queue.provider` / `smsg.kafka.bootstrap.servers` in the database
  or `smsg.properties` -- the reverse of every other setting pair, on purpose: the backbone is the
  host's decision. Unset, the stored setting applies as before. Health reports
  `backbone.source` (`env`, `stored` or `default`); the control panel's Queues page shows it and
  locks the two fields when they come from `fireflo.env`. `fireflo-install --kafka-bootstrap` and
  `--no-broker` now write both variables as well as the stored rows. The provider is fixed at start;
  a node set to Kafka only in the database, with no `FIREFLO_INSTANCE_ID`, now refuses to start
  rather than quietly running on memory.
- **REST batches pace on the Kafka backlog.** In Kafka mode a batch never paused (it watched the
  in-memory queue), so a router running behind turned the rest of a batch into queue-full errbacks.
  A batch now waits while the router backlog is above `smsg.restapi.batch.queue.highwater`, and
  retries a transient queue-full refusal for up to `smsg.restapi.batch.wait.max.seconds` (300)
  before it goes to the errback.
- **SMPP sessions** pass the channel's real exception on, never null (a connection reset used to
  surface as a `NullPointerException` and hide the cause).
- **Installers:** `fireflo-panel-install --tenant` / `--vhost` finds the tenant's gateway (its
  `fireflo` command, ports and tokens) instead of looking in `/etc/fireflo`, fills in missing gateway
  tokens and the ops URL on update, and names `--config-url same` for a read-only panel;
  `fireflo-install --with-fail2ban` finds a tenant's panel; the configuration-drift notice no longer
  reports the example workers on a database-configured install.

**Known issue, fixed in the next release:** under heavy load in Kafka mode, if the router cannot
commit its offsets (an overloaded host), it re-routes records it already routed, and some messages
are sent twice -- usually charged once, though a few appear twice in call-record totals.

### 0.14.1 with control panel 0.14.1.0

Fixes found by running the full end-to-end suite against 0.14.0 in both queue modes. **No schema
change** (1.109.0) and no configuration change: `fireflo-install update --from ./gateway` as for any
fix release, on a Kafka install with `--migrate` on the first node as before. Gateway `b7468d2`,
control panel 0.14.1.0 (`af552a7`). Three SMPP submits that 0.14.0 accepted are now refused before
any charge; tell the customers who send them first -- the notice text and the queries that find
them are in the gateway's customer-notices guide (section 0.14.1).

- **A funded message is no longer refused `0x402` while a credit refill finishes.** With credit held
  per node, a message woken by a refill that had just completed could be handed the finished refill
  and refused with balance still there -- 9 of 30 concurrent sends on an exactly funded account in
  the test. Balance, reserved and spent still add up to what was funded.
- **Submits are no longer lost when a vendor session dies on a failed `enquire_link`.** A submit that
  expired in the same pass as the teardown was handed to nobody: no retry, no attempt row, no
  refund. All of them now go back through the retry policy.
- **A retry's wait no longer blocks the thread that reported the failure,** so a dead vendor with a
  full window drains in seconds instead of minutes.
- **Refused before any charge:** a `submit_sm` with an empty `source_addr` (`ESME_RINVSRCADR`,
  `0x0A`); a segment longer than its concatenation header allows -- 67 UCS-2 characters or 153 GSM
  septets under a 6-octet UDH, 66 and 152 with SAR TLVs -- (`ESME_RINVMSGLEN`, `0x01`). A message
  without a UDH keeps 70 and 160. HTTP is unchanged.
- **An unknown SMPP command id** is answered `generic_nack` `ESME_RINVCMDID` (`0x03`), not
  `ESME_RUNKNOWNERR`, and the session stays bound.
- **Per-account bind limits apply.** `conf.maxConnectionsPerUser.<accountId>` on a listener was never
  read; it now wins over the default, above or below it. List any overrides before updating: one
  lower than the default refuses binds (`0x040E`) the next time that customer reconnects.
- **Receipt logs** print `registeredDelivery=0x02`, two hex digits.
- **Control panel:** the customer portal's overview no longer answers 404 when an operator and a
  customer are signed in in the same browser.
- **`setup.sh --configure-gateway`** installs or verifies the broker, waits until it answers, then
  runs the gateway's own installer to point the gateway at it -- `install` on a new host, `update`
  on one already running, refused while the in-memory queue still holds messages unless drained
  (`--yes-drained`). See [Install and configure Kafka](#install-and-configure-kafka).

### 0.14.0 with control panel 0.14.0.0

**RabbitMQ is removed** (breaking). `smsg.queue.provider` is `memory` -- the default, one gateway,
behaviour unchanged -- or `kafka`. A stored `rabbitmq` refuses to start; `fireflo-install update`
finds it before stopping anything and prints the drain procedure (stop customer intake, wait until
the broker queue and the router queue are empty, then `update --no-broker` or `--kafka-bootstrap
host:9092`). `--broker-uri` and `--broker-queue` are refused. See
[Upgrading from 0.13.x](#upgrading-from-013x). Gateway `036a71f`, schema 1.109.0, control panel
0.14.0.0 (`8d83df4`).

- **Kafka backbone, optional.** With `--kafka-bootstrap`, every hand-off inside the gateway goes
  through Kafka (Apache Kafka 4.x in KRaft mode, or Redpanda). A message is acknowledged to the
  customer only after the broker has it; routing rules from the control panel are applied by the
  gateway's router reading the router topic; one topic per vendor; retries through delay topics; a
  dead-letter topic; webhooks that survive a restart. There is no fallback to memory: with the
  broker down the gateway answers SMPP `ESME_RMSGQFUL` and HTTP `503`. The gateway creates its
  topics at start, or ahead of time with `fireflo broker init`.
- **Kafka mode is cluster mode.** Several gateway nodes on one PostgreSQL and one Kafka, each with
  its own `FIREFLO_INSTANCE_ID` (`--node-id`). Each vendor is leased to one node at a time and moves
  automatically when that node dies; receipts are delivered to the node holding the customer's
  bind; credit is held per node; rate limits are split by where each customer is bound; dead nodes
  are cleaned up. See [Multi-host and clustering](#multi-host-and-clustering).
- **A message no rule routes is refused at the door.** It used to be accepted, retried and
  refunded; now SMPP answers `0x0000000B` by default (`conf.status.noRoute`, settable per listener)
  and HTTP `403`. `smsg.routing.ingress.check=false` restores the old behaviour.
- **Copy routes:** the first target owns the charge and the receipts; the copies are unbilled and
  send no receipts.
- **Upgrading from 0.13.x is a maintenance window.** Migration V1.105.0 (credit held per node)
  needs every gateway stopped. `fireflo-install update` handles one node; with several, stop each
  (`fireflo-install service stop`), then `--migrate` on the first and `--no-migrate` on the rest.
  Credit held under the old host-name owner carries over.
- **Installer flags.** `fireflo-install` gains `--kafka-bootstrap`, `--kafka-security`,
  `--kafka-sasl-mechanism`, `--kafka-sasl-user`, `--kafka-sasl-password-file`,
  `--kafka-truststore`, `--kafka-truststore-password-file`, `--kafka-topic-prefix`,
  `--kafka-partitions`, `--node-id`, `--role gateway`, `--join` (node 2 onwards, with
  `--secrets-key-file`), `--migrate`/`--no-migrate` and `service stop`. `fireflo-panel-install`
  gains `--gateway-ops-url`, `--gateway-base-url`, the `--db-*` flags with `--db-password-file`, the
  token and secret files, and `--gateway-ops-urls id=url,...`, for a panel on a host of its own.
- **`setup.sh` is new:** host roles (`--role all|gateway|db|broker|panel`), the broker choice
  (`--broker redpanda`, the default, or `--broker kafka` for Apache Kafka 4.4.0 in KRaft mode,
  SHA-512 checked), RHEL-family 9+ hosts through `dnf` beside Ubuntu and Debian through `apt`,
  `--allow-from` for the database host, and firewall and SELinux steps printed rather than applied.
  See [Preparing a host](#preparing-a-host).

### 0.13.5

**Billing and receipt fixes from a routing/billing/DLR audit.** No schema change (still 1.102.0);
update as for 0.13.4. Gateway `7f73b38`, control panel 0.13.5.0.

- **A long message is refunded once.** When the gateway split a message into parts and the vendor
  refused some of them, each refused part refunded the whole message price -- so a customer could
  be credited two or three times for one message. Now one refund per message, and none once the
  vendor has accepted any part of it (it carried that part and charged for it); the customer's
  receipt still says FAILED.
- **Late receipts reach the customers the deadline did not answer.** The 24-hour UNKNOWN job marked
  every overdue message, including those it then sent nothing to (excluded accounts, customers who
  asked for no such receipt, no listener or webhook). Their real receipt, arriving later, was then
  suppressed. Only messages actually told UNKNOWN are marked now.
- **Every part's receipt is counted.** Receipts for the parts of one message arriving together
  could lose a count, so a delivered message ended UNKNOWN and then EXPIRED. A message closed by a
  refused part can no longer be re-opened by a later part, which gave a second receipt and a second
  final record.
- **Billing zone:** a gateway that takes its zone from `FIREFLO_BILLING_ZONE` writes it to
  `smsg.billing.zone` in `app_config` at start-up when that row is missing, so the control panel
  cuts billing days in the same zone. A row that is already set is never changed; a mismatch is
  logged as `billing.zone.mismatch`.
- **Control panel 0.13.5.0:** Revenue, Usage and Accounts at 7 and 30 days no longer count the
  hours before the hourly summary began as empty.

### 0.13.4 with control panel 0.13.4.4

Same gateway (`b611256`, schema 1.102.0); the tarballs carry the newer control panel. Install or
update as for any 0.13.4 build -- `fireflo-panel-install update` brings an existing panel to it.

- **Heavy stats no longer time out.** Usage and Revenue read the gateway's hourly summary while it
  is current (a 24-hour window used to read every message of the day); Receipts finds its sample's
  receipts by index instead of scanning the window (30 days on a few million messages went from a
  timeout to about a second). Their answers are kept and shared for a while (5 min for a week or a
  month), at most three heavy reads run at once, and a read that takes long shows a "taking a
  breath" card and finishes in the background instead of "canceling statement due to statement
  timeout".
- **Charts:** Receipts (how each vendor's attempts ended; time to receipt) and Revenue (revenue by
  period as cost plus margin; top accounts).
- **The last hour first:** every traffic page opens on 1 hour, remembers the period its user last
  chose, and a listener page shows its traffic by account. Messages has a one-row filter bar, with
  a right-hand drawer on phones and its filters kept between visits.
- **Smaller things:** pin pages to the top bar; one stats API for the panel and the portal
  (`/api/stats/<metric>`, old routes kept); loading shown on the control that asked; copy buttons
  that work over plain HTTP; Space Grotesk / DM Sans on Tailwind's type steps.

### 0.13.4

**Native builds: the Security, Slow queries and whitelist tester pages work again.** On 0.13.0 to
0.13.3 a native gateway answered "The field at path '/refusalSummary[0]/byReason[0]/reason' was
declared as a non null type, but … returned a null value": the records behind `refusals`,
`refusalSummary`, `slowQueries`, `slowQuerySummary` and `whitelistTest` were never registered for
reflection, so the native image read every field as null. The Java build was unaffected.
**Security:** a customer's SMPP bind password no longer reaches `smsg.log` -- the SMPP library
(the EdgeServers fork, now 7.2.4) logged every bind PDU, password included, before any per-account
logging applied. Existing logs keep what was written: rotate or scrub `smsg.log` on gateways that
carried SMPP customers on 0.13.3 or earlier. No schema change (still 1.102.0). Control panel
0.13.4.0 is 0.13.3.3 renumbered to pair with it. Gateway `b611256`.

### 0.13.3

**The native build's management port works again.** On 0.13.0 to 0.13.2 the native gateway answered
500 to every GraphQL request on port 9000 -- graphql-java's message bundles were in the image but
not registered as bundles, so a document could not even be parsed. The Java build (the ARM tarball,
and the staging gateway) was never affected, which is how it went unnoticed. Nothing else changes;
control panel 0.13.3.0 is 0.13.2.0 renumbered to pair with it. Every native install on 0.13.x
should take this release. **Control panel 0.13.3.1** sets the panel in Noto Sans with a type scale built
for it -- page titles 28px, entity names 22px, card titles 17px, section titles 15px, body 14/22,
help text 13/20, figures 30px -- and retunes card, table, sidebar and dialog spacing to match; the
gateway is unchanged. **Control panel 0.13.3.2** darkens body text to near-black and
secondary text to slate-600, draws a listener's Disable as a danger button with Force disconnect
in the card footer and a session's Disconnect as an icon, and puts "Page generated in N s" in
every operator page's footer in place of the version. **Control panel 0.13.3.3** makes the Receipts page answer
within seconds on a busy gateway (counts from the hourly summary, timings from a fixed sample;
it used to hit the 10 s statement timeout past a day of traffic), and fixes "GATEWAY_BASE_URL and
GATEWAY_OPS_TOKEN must both be set" on panels upgraded to 0.13: `fireflo-panel-install update`
now writes `GATEWAY_BASE_URL` (the gateway's main port, where 0.13 serves its metrics) when it is
missing. Gateway `623e915`.

### 0.13.2

**`Session.receipts`.** Session rows on the management port (the `sessions` query and the health
snapshot) carry the deliver_sm the gateway sent down a bound customer's session since the bind --
delivery receipts and inbound messages -- beside what the customer submitted; declared as the
capability `session_receipts`. No schema change (still 1.102.0). **Control panel 0.13.2.0** uses it
on a listener's page: the Status tab gains *Traffic by account* (MT received and DLR delivered per
connected account and overall, live), and the Connections tab folds binds under their account --
one row per account with the binds counted by kind (2 TX · 2 RX), each bind under it identified by
address and source port with Capture and Disconnect on that row, and Expand all beside Refresh.
Gateway `575f623`.

### 0.13.1

**`health.currency`.** The management port's `health` now carries `smsg.rates.currency` as the
gateway reads it, file or database. The control panel (0.13.1.0) reads it when the key is not in
`app_config`, which is every file-mode gateway, so opening a balance never asks for a currency the
platform already has and statements and reconciliations name it. No schema change (still
1.102.0). Control panel 0.13.1.0 also lets an account's notes run across the whole settings row. **0.13.1.1 redesigns the Security page**: one time range for the whole page, one Refused logins card with By address, By server port and Every attempt tabs sharing a filter row, per-port and per-reason columns from the gateway's ledger merged into the address rows, Ban/Unban/Hold/Lift on the row with the fail2ban jail and duration chosen inline, automatic-ban rules as settings rows, and a uniform tools rail.
Gateway `cb84f11`.

### 0.13.0

**The management port is GraphQL-only** (breaking). Everything that was `GET`/`POST /ops/...` on
port 9000 is now a query or mutation at `POST /graphql` on the same port, with the same two bearer
tokens (the admin token now also answers reads); `/ops/*` answers 404. A new allow-list,
`FIREFLO_OPS_ALLOWED_IPS` (addresses or CIDR blocks; empty means loopback only), is checked before any
token, so `FIREFLO_OPS_HOST=0.0.0.0` on its own exposes nothing. `/q/metrics` moves to the main
port, behind the ops read token (`bearer_token` in your Prometheus scrape); it is gone from 9000.
**Update together:** the control panel (0.13.0.0, which needs schema 1.102.0), `scripts/fireflo`
(shipped here; `fireflo verify` now prints a licence line), and anything of yours that scraped
`/ops/health` or `/q/metrics` on 9000. The customer API (`/secure/*`) and `/manage/*` are unchanged.

**The platform API on the same port.** A platform such as FireFlo OMNI 1.1 manages its accounts
through `/graphql` only, signed with the management token: accounts, balances, ledger, usage,
messages and outcomes as paged feeds, sends under an account, provisioning, tariffs, logins and
registrations. OMNI 1.1 needs this release: upgrade gateways first, then OMNI, and allow-list OMNI's
address. One additive migration, **V1.102.0**: sync indexes on the call records (minutes per large
month partition -- run `update` in a quiet window), `cdr_final.account_id` (filled for old rows by the
`backfillOutcomeAccounts` mutation, otherwise found through a join), a `fireflo_sync` read-only role
when the migrating role may create one (else `conf.example/sql/fireflo_sync.sql`), and a new
`FIREFLO_SYNC_DB_*` datasource (pool 4, 5 s statement timeout) so sync traffic never starves sending.

**Slow query log.** Every statement the gateway runs is timed; those over `FIREFLO_DB_SLOW_MS`
(500) are kept in memory with their SQL shape (never a value) and shown on the control panel's new
Database → Slow queries page, with `fireflo_db_query` and `fireflo_db_slow` meters.

**Refused logins by server port.** Each refused bind now records its listener and port
(`auth-failed.log` gains `listener=... port=...` before `ip=`; the shipped fail2ban filter matches
both the old and the new line), the connection-limit and back-off refusals that were only counters
are recorded too, and the Security page gets a *By server port* view: per listener, by reason and
address, with **Ban in fail2ban** (the sudo wrapper gains a `ban` verb -- re-run
`fireflo-install fail2ban`) and rules that ban automatically after a dry run.

Control panel 0.13.0.2 (0.13.0.1 moved its Security and Slow queries pages under Reports; 0.13.0.2 stops asking for a currency when opening a balance wherever the gateway already holds one -- on a file-mode gateway the panel now reads the gateway's own `explicit_currencies` view, and asks only on a platform with nothing priced or funded yet; 0.13.0.0 was the first cut, all with the same gateway); gateway `272b619` (0.13.0 plus the native-image fix that follows it).

### 0.12.36

**The management API a platform needs** (V1.101.0, one additive migration: `app_account.external_ref`
and `app_rate_rule.managed_by`, both empty on existing rows -- `update` applies it in seconds). A
platform such as FireFlo OMNI now marks the accounts it created (`ref` on `POST /manage/accounts`;
an id another platform owns, or nobody does, is refused with `OWNED` / `UNOWNED`), lists the gateway's
products (`GET /manage/products`), asks what a destination costs (`POST /manage/quote`), writes a
**custom tariff** for one account (`PUT /manage/accounts/{id}/tariff`: only the rules it owns are
replaced, they sit ahead of yours, another currency is refused), sets which products an account's
login may send (`PUT …/products`) and creates **SMPP logins on request** (`POST …/logins`: an
8-character system id and password, shown once). Every accepted HTTP send and batch callback now says
what it cost (`price`, `currency`, `segments`, or `unrated`).

**Control panel 0.12.36.0.** An account a platform manages shows "Managed by" with its marker, and the
tariff rules the platform wrote are read-only ("Set in OMNI"). SMPP logins get an 8-character
generated system id (a typed one is capped at 15) and 8-character passwords, so they fit the
protocol. The panel needs schema 1.101.0. Gateway `d8ed07b`.

### 0.12.35

**Headers and Templates show each registration in full** (Assets). Over each list, how many there
are, how many wait for approval, are refused or withdrawn, and how many of the listed accounts
enforce it. Chips filter by status (all, waiting, refused, approved, withdrawn) with their counts,
beside an account picker and 25, 50 or 100 rows a page -- all done by the database. A sender ID
shows its account's name and whether it enforces, its product and login, its stamps and any change
the customer proposed, who asked for it, who reviewed it and why it was refused. A template shows
its text on its own line with the variables marked, how many variables and of what kind, and its
length as GSM-7 or Unicode with the number of SMS parts. Open a row for the request note, every
stamp on the wire (accept or dismiss proposed stamps there), missing stamps with their fixes, and
the history.

The gateway is unchanged apart from its version: no schema change (still 1.100.0), so `update` has
nothing to migrate. Everything else listed under 0.12.34 below -- archived accounts, moves, the
dashboard sunbursts, the account Overview fix -- is in this release too. Control panel 0.12.35.0;
gateway `c0581ec`.

### 0.12.34

**Archive an account** (Accounts → an account → Settings, admins). Archiving retires an account
without deleting it: its logins are switched off and any live SMPP binds dropped, nobody can sign in
to the portal for it (a sign-in link sent earlier stops working too), it leaves the account list for
an "Archived" view, and it becomes read-only. The credit the gateway holds for it goes back to its
balance; the balance, statement and call records stay. Unarchive switches back on exactly the logins
the archive switched off. A reseller with active customers cannot be archived. The gateway withholds
an archived account's logins, and its management API refuses to top up or re-provision one (409).

**Move a login, sender ID or template to another account** ("Move…" on the Logins tab, the move icon
on Approvals). A login moves alone: it is refused while sender IDs or templates are scoped to it,
and its live binds are dropped so it re-binds billing the new account. A sender ID or template keeps
its approval. What was already sent stays on the old account.

**Dashboard.** Two sunburst charts side by side: why messages failed (accounts inside, each split by
reason) and sent by vendor (vendors inside, each split into delivered, failed and pending), with
their tables on demand. Click a slice to zoom into it; the centre or the breadcrumb zooms back out. Both follow the 24 hours / 7 days / 30 days toggle with the tiles and the
traffic chart, and come from the same background snapshot: the hourly summary for whole hours,
the call records only past its watermark; each says which it read. The vendor figures (dashboard
and Vendors page) now read the call records by index -- 1.3 s became a few milliseconds on a
3.7-million-row test database. Measured TPS shows at most two decimal places. The routing and pricing rule
dialogs no longer stretch the When switch beside a squeezed condition editor.

**Accounts and assets.** An account's Overview tab reads only that account, and its 7 and 30 days
from the hourly summary: it no longer hits the statement timeout. The Headers and Templates pages
are paged, searched and filtered in the database, 25 rows at a time.

**Schema V1.100.0** adds three empty columns to `app_account` (`archived_at`, `archived_by`,
`archived_logins`); nothing existing changes. Update the control panel with the gateway: a panel
older than 0.12.34 warns that the schema is newer than it expects. Control panel 0.12.34.6; gateway
`11527cc`.

### 0.12.33

**Template variables written together are one variable.** Assets → Templates now accepts DLT-style
templates such as `Your OTP is {#var#}{#var#}{#var#}`. Placeholders of one type that touch, or are
separated only by spaces, act as one variable of their combined length: three `{#var#}` stand for 1
to 90 characters at the default limit of 30. A space between them is optional, so `{#num#} {#num#}`
accepts `1234 5678` and `12345678`. Digits next to letters (`{#num#}{#alp#}`) split where the type
changes. `{#var#}` touching `{#num#}` or `{#alp#}` is refused when the template is saved, because the
split point could not be known. The template form shows each group and its length under the preview.
An approved template like `Code {#var#} {#var#} end` now also accepts the two values written without
the space.

**Behaviour change: SMPP delivery receipts come from the handset.** Every receipt went out from the
customer's own sender ID to the handset -- the opposite of SMPP practice and of Kannel. It now goes
from the handset (the number the message was sent to) to the customer's sender ID. A customer whose
receipt parser was written against the old order can keep it: set `flag.reverseDlrSrcDst=true` on
that customer's listener. Routing rules are unaffected.

No database migration (the schema stays at V1.99.0).

### 0.12.32

**A funded account is no longer refused for credit.** An SMPP client sending back to back on a
prepaid account was told `0x402` "insufficient credit" on its last twenty messages' worth of balance
-- an account funded for thirty messages got twenty through and ten refused. The gateway reserves
credit in blocks; when what was left could not fill a block, it treated the account as empty for a
second, and the messages in that second were refused although the balance covered them. Now an
account is only treated as empty when it cannot pay for the message in hand. Small accounts, which
always held less than a block, were the most affected.

**A throttled client is named in the log.** A client over its rate used to put one line per refused
message in `smsg.log`, naming only a session number. Now one line per session, at most every ten
seconds, names the account, the login, the address, which limit tripped and how many were refused:
`smpp.throttled account=… systemId=… ip=… limiter=account rate=5/s throttled=54 …`. The new metric
`fireflo_smpp_throttled_total{limiter="account"|"login"}` counts every `0x58`.

**The insufficient-credit status, per listener.** `0x402` -- what the gateway has always answered --
is also the vendor code for "number unroutable, do not retry", so a client reading the usual tables
drops the message instead of retrying after a top-up. A listener can now answer `0x401`
("insufficient credits") with `conf.status.insufficientCredit=0x401`. The default stays `0x402` so no
client sees a different code on upgrade; we recommend moving each customer port to `0x401` once its
clients are ready, and the default will change in a later release, announced first. Refusals are
recorded as `insufficientCredit` either way.

No database migration (the schema stays at V1.99.0). Control panel 0.12.32.0 changes only its
version, to pair with this gateway.

### 0.12.31

**Control panel 0.12.31.1** (the gateway is unchanged; the tarballs were re-cut with the new panel).
An account's Settings tab showed *Name this account* for a moment on every account while the
catalogue loaded, and saving it sent a name alone -- which blanked the account's email and
description and, for an operator, reset reselling and the reseller it belongs to. A save now keeps
every field it does not carry, on the operator panel and the portal alike, and the tab waits for the
catalogue before offering either form. On the Gateway page switches, number boxes and lists keep
their own width instead of stretching across the column; the top bar's health, theme and account
menu sit at the right edge on a wide screen; and the TLVs a header, template or login stamps show as
an *N stamps* chip that opens the list, instead of widening the table.

**The control panel, redesigned.** A neutral palette (green is the mark and the success state, nothing
else); a top bar on every page with Messages, Vendors, Servers and Accounts as tabs, a jump box
(⌘K / Ctrl+K) that opens an account, a vendor, a server or a message by id, the gateway's health as
one word with its outbound rate, and an account menu holding Change password and Sign out; forms laid
out as settings rows -- the setting and its help on the left, the control on the right -- on the
Gateway, vendor, server, login, account, pricing, routing and TLV screens; stat tiles without icons;
cards without shadows. The customer portal runs on the same frame with its own map, its balance in
the sidebar and the top bar, and Accounts shown only to a reseller.

**Fixed with it.** A reseller's child-statement CSV was the reseller's whole book; it is the child's.
*Close this period* asked nothing; it confirms, naming the period and the amount. A white-labelled
portal showed FireFlo's mark; it shows the operator's logo (new optional `MIS_PANEL_LOGO_URL` beside
`MIS_PANEL_BRAND`) or the brand's initial. An operator could name a brand-new account with a vendor's
name or a malformed id; both are refused, and the Settings tab now shows a refusal instead of
swallowing it. A gateway setting the host supplies (an env var, or the shipped `application.properties`
line for keys such as `smsg.cdr.body`) was shown as *Set on the host* and locked, so message-text
retention could not be switched on from the panel; the gateway reads a saved value before the host's,
and the row is editable again.

**Gateway:** no functional change since 0.12.30 (one test). **No migration** -- the schema stays
1.99.0. Upgrading from 0.12.30 is the gateway binary, the panel source and `npm ci && npm run build`;
from 0.12.29 or earlier, apply the 0.12.30 notes below first.

### 0.12.30

**A message whose receipt never comes gets a final UNKNOWN receipt.** At the receipt deadline
(`smsg.cdr.deadline.hours`, 24 hours) a message still waiting for its outcome was closed as EXPIRED in
the call records and the customer was never told. It is now sent one final receipt, `stat:UNKNOWN` with
`err:000` by default: over SMPP through the listener it arrived on (held and replayed at the next bind
when the login is not bound), or to its webhook. `registered_delivery` decides whether it is owed. A
vendor receipt arriving later is recorded and shown in the panel, and not sent: the customer is never
told two outcomes for one message. Each node tells the messages it took. Settings, under Settings →
Receipts: `smsg.dlr.deadline.receipt.enabled` (true), `smsg.dlr.deadline.receipt.err` (`000`) and
`smsg.dlr.deadline.receipt.exclude.accounts`.

**Before upgrading:** within ten minutes of the first start, customers are sent UNKNOWN for every
message already past the deadline with no outcome and still in the receipt store (up to
`smsg.dlr.retention.days`, 7). List the accounts that must not get them, or switch the feature off,
beforehand. Messages taken before 0.12.25 are not reached.

**One migration, V1.99.0:** the three settings registered, and the registered default of
`smsg.cdr.deadline.hours` corrected from 48 to 24 -- what the gateway has always used. Carries 0.12.29
and 0.12.28, which were not published here; their notes follow.

### 0.12.29

**The home page's failures tile loads again on a busy gateway.** It grouped the last day's failed
messages from every call record in the window; at about a million records a day that ran past the
control panel's 10-second limit every minute and the tile showed "stale: failures". The gateway now
keeps failures per hour by state, receipt status and error code beside its hourly usage summary, and
the panel reads whole hours from it and only the last minutes from the records. The tile's counts move
when an hour is recomputed (every 15 minutes by default) and its window starts at the top of the hour.

**One migration, V1.98.0:** table `usage_failure_hourly`, backfilled during the upgrade from the call
records already there (about 40 seconds for ten days at a million a day). Run it with the gateway
stopped, as the installer does.

### 0.12.28

**Each vendor connection stays on its own link.** With two or more vendors, connections opened at the
same moment -- at start-up, or a reconnect overlapping another vendor's -- could be built on each
other's socket: messages routed to one vendor went out through another and were recorded under the
first ("Duplicate handler name: smppSessionThreadRenamer" in the log). A single-vendor install was
never affected. **A group re-route tries another member:** a message a vendor hands back for
re-routing (`status.retry.router`) no longer goes straight back to it while another member is up.
**The control panel confirms changes** on the vendor, server, account, pricing and routing screens, and
asks for DELETE before deleting. No migration.

The licence key in the binary is unchanged. 0.12.27's tarballs are in this repository's history at
commit `61e59b3`.

### 0.12.27

**Vendor attempts survive an hour's last summary pass.** 0.12.26 added per-vendor attempts to the
hourly usage summary and recounted them under the rule that stops a settled hour from changing --
right after the same pass had marked the hour as just recomputed. An hour past the receipt deadline
therefore read as settled and kept the zero the pass had cleared it to: every hour lost its attempts
at its last recount, and so did every hour `fireflo usage hourly --backfill` computed. Attempts are
call record rows that never change, so they are now recounted at any age. If you ran 0.12.26, run
`fireflo usage hourly --backfill 35` once after upgrading to repair the hours already affected.

**Hours before the summary began are no longer counted as empty.** On an install that enabled the
hourly summary late, the control panel's vendor figures read those hours from the call records (slower,
but right) until the backfill summarises them. On a staging gateway the 7- and 30-day figures had come
out equal, a week of records short.

**No migration** from 0.12.26; coming from 0.12.25 or earlier the 0.12.26 notes apply first (V1.97.0).
The licence key in the binary is unchanged. 0.12.26's tarballs are in this repository's history at
commit `46975b3`.

### 0.12.26

**Vendor traffic loads at once instead of timing out.** The vendor page and the Vendors list
computed their figures from every call record in the range on each load: a distinct count of message
ids, the representative attempt of every message, and a receipt lookup per message. On a few million
records that ran past the control panel's 10-second statement timeout ("canceling statement due to
statement timeout"). The gateway's hourly usage summary already held each message's count, outcome
and cost under the vendor that carried it; it now also counts **attempts by the vendor each attempt
went to** (a failover refusal is real load on the first vendor). The panel reads whole hours from the
summary and only the opening part-hour and the last minute or two from the records. Measured on 2.3
million records over two and a half days: the same figures for every vendor, in 0.1 s instead of
8.7 s. A gateway before 0.12.26, or a stalled rollup, keeps the old query.

The control panel also expects the right schema again: 0.12.25.0 still expected 1.95.0 and showed
"Database schema 1.96.0 is newer than this panel expects".

**One migration, V1.97.0:** adds `usage_hourly.attempts` and backfills it for the hours the summary
already covers (35 days by default), reading that range of call records once. Run it with the gateway
stopped, as the installer and `fireflo-install update` do. The licence key in the binary is unchanged.
0.12.25's tarballs are in this repository's history at commit `953cc3c`.

### 0.12.25

**Call record inserts stay flat as the tables grow.** Every call record table is indexed on the
message id, and the id was a random UUID, so each insert landed on a random page of each of those
indexes. While they fit in memory that is cheap; once they do not, every message costs random disk
reads and writes, and more of them as the table grows -- the limit at ten million records a day.
Message ids are now **UUID version 7**: the same 36-character form, ordered by time, so new ids land at
the end of every index keyed on them. Measured, 200,000 inserts into a 5-million-row id index: 3 pages
read from disk instead of 128,082, 4,267 dirtied instead of 129,779. Existing ids are untouched; a new
id reveals when it was made, to the millisecond.

The message body search and multipart lookup indexes now cover only the rows that have something to
index (almost every row has neither), and searches still use them. Three indexes left by the 0.12.10
partitioning that duplicated others on the current partition are dropped.

**One migration, V1.96.0:** rebuilds the two indexes, reading `cdr_submit` once while call record
inserts wait -- seconds on a few million rows, longer on hundreds of millions. Run it with the gateway
stopped, as the installer and `fireflo-install update` do. The licence key in the binary is unchanged.
0.12.24's tarballs are in this repository's history at commit `5b58e2a`.

### 0.12.24

**The ~500 messages a second ceiling, removed.** A vendor's delivery receipt was handed to the router
with a blocking put into the bounded router queue -- the queue new submits fill -- on the same
connection thread that reads the vendor's `submit_sm_resp`s. Under load the receipt waited for room,
the responses went unread and expired, the vendor's window stayed full, and the router could not hand
it anything. Throughput settled near 500/s whatever the hardware, and the listener refused the rest
as queue full (`ESME_RMSGQFUL`). Receipts and inbound messages from a vendor now never make that
thread wait: when the router queue is full they wait in an ordered overflow drained by its own thread.

Measured with a test vendor returning a receipt for every message, 3,000/s offered for 60 s: about
520/s accepted before; 3,000/s sustained after, every receipt delivered, the gateway using about one
core. The first seconds after a start still refuse some traffic while the JVM warms up.

**No migration** from 0.12.23; coming from 0.12.22 or earlier the 0.12.23 notes apply first (V1.95.0).
The licence key in the binary is unchanged. 0.12.23's tarballs are in this repository's history at
commit `bcb0625`.

### 0.12.23

**Prepaid spending is no longer refunded by a restart.** A gateway moves credit from `balance` into
`reserved` in blocks and spends it in memory, and nothing ever took the spending out of the database:
`reserved` held spent and unspent credit alike. The reclaim on start added in 0.12.10 (V1.79.0)
returned everything an instance held to `balance`, so **every restart from 0.12.10 to 0.12.22 refunded
the prepaid spending since the one before.** On a staging gateway an account was back at its starting
balance after about 120,000 charged messages and four restarts.

The gateway now settles its spending every `smsg.balance.settle.seconds` (default 5) and on release or
shutdown: `reserved` goes down by what was spent and the new `account_balance.spent` goes up, with a
`SPEND` row in `balance_reservation` each time. A restart returns only credit that was held and not
spent; a crash returns at most the last settlement interval's spending. The money identity is now
`credited = balance + reserved + spent`, and the control panel's reconciliation reads it that way.

**If you ran 0.12.10 to 0.12.22 with prepaid credit on,** account balances may be higher than what was
paid for, by the prepaid spending between restarts. Nothing in the database tells the refunded spending
apart from real top-ups; the call records (`cdr_submit.price`) are what was actually sent.

**One migration, V1.95.0:** adds `account_balance.spent`, lets `balance_reservation` hold `SPEND`, and
moves whatever is in `reserved` to `spent` -- under the old bookkeeping that amount is spending, since a
stopped gateway has already handed back what it had not spent. **Run it with every gateway stopped**
(the installer and `fireflo-install update` do): a gateway still running on an older release loses
what it holds unspent. The licence key in the binary is unchanged. 0.12.22's tarballs are in this
repository's history at commit `c826485`.

### 0.12.22

**SMPP refusals refund what they charged.** The price of an SMPP submit is taken before the listener
checks its queue and its filters, and three refusals there -- queue full (`ESME_RMSGQFUL`), dropped by
a filter, and a filter that failed and refuses -- answered the client without giving it back. The
REST ingress always refunded the same three. On a staging gateway under overload, 170,712 queue-full
refusals had been charged this way. Each now refunds, once. If you run with `smsg.queue.capacity` set,
or with filters on an SMPP listener, earlier releases charged for these: they are the `cdr_rejected`
rows with reason `queueFull`, `filtered` or `filterFailed`.

**Postpaid accounts can send from the moment the gateway starts.** Their credit limits were first
read by the recharge poll, which sleeps first, so for up to `smsg.balance.recharge.poll.seconds`
(30 s) after every start a postpaid account with an empty balance was refused "insufficient credit".
The limits are now read at start, and by the first message if it arrives sooner.

**Prepaid credit blocks are no longer inflated by a burst.** Since 0.12.21 a message that finds its
account between credit blocks waits for the next; each waiting message also counted a miss, and a
burst doubled the next block's size hundreds of times, pinning every block at
`smsg.balance.block.max`. A miss now counts once per reservation.

**No migration** from 0.12.20 or 0.12.21; coming from 0.12.19 or earlier the 0.12.20 notes apply
(V1.94.0). The licence key in the binary is unchanged. 0.12.21's tarballs are in this repository's
history at commit `0711b7f`.

### 0.12.21

**A funded prepaid account no longer refuses part of a burst between credit blocks.** Credit is spent
from a block held in memory, and when an account spent it faster than the next block was reserved,
every message until that reservation landed was refused "insufficient credit" on an account that
could pay. Right after a restart that was most of an opening burst: the pre-warmed first block covers
20 messages, which lasts 40 ms at 500/s. Measured on a staging gateway after the 0.12.20 cutover: 51 of
10,000 refused, all in the first 125 ms, on an account holding thousands of messages' worth.

A message now waits for the reservation already in flight -- one shared by every waiting message, so
no extra database work -- and spends from it, at most 500 ms from its first miss. An account whose
last reservation found no money refuses at once for a second, so an empty account is never slowed.

Also the RabbitMQ client 5.37.0. **No migration** from 0.12.20; coming from 0.12.19 or earlier the
0.12.20 notes apply (V1.94.0). The licence key in the binary is unchanged. 0.12.20's tarballs are in
this repository's history at commit `56cb78d`.

### 0.12.20

**Recipients in the form each vendor asks for.** Recipients used to reach a vendor exactly as the
customer wrote them. A vendor's new **Convert recipient automatically** (`dest.addr.convert`, under
Detect sender type in Addressing) rewrites each number after routing, with libphonenumber, into the
form its Recipient type of number asks for: type 1, country code and number in digits
(`0412 345 678` → `61412345678`); type 2, national digits (`+61412345678` → `0412345678`), with a
number of another country sent internationally as type 1. **Recipient default country**
(`dest.addr.country`, beside Address range) is the ISO code for numbers written without one; blank
converts only numbers written with `+`.

Numbers already in the vendor's form are recognised without being parsed (0.04 µs each; 6 µs for one
that needs converting), so throughput is unaffected. A number that cannot be read goes unchanged and
is counted in `fireflo_smpp_client_recipient_unconverted_total`; nothing is refused. Only the
`submit_sm` changes: call records, receipts, pricing and a re-route to another vendor keep the number
as the customer sent it. Off by default; a change applies live.

**One migration, V1.94.0:** two `app_config_key` rows, no table changes. Coming from 0.12.18 or
earlier, the 0.12.19 notes apply too (V1.93.0). The licence key in the binary is unchanged. 0.12.19's
tarballs are in this repository's history at commit `c51ff86`.

### 0.12.19

**Queue housekeeping: archive and clean, instead of "no flush".** Until now the gateway refused to
flush a queue, so work waiting behind a dead vendor or a removed login could only be left there. It
can now be taken off a live queue -- a worker, routing, receipts or callbacks -- and every entry is
archived and ended the way a router drop ends it: the price refunded, a failed receipt queued for the
client, nothing silently discarded. `fireflo queue dump` shows what is waiting (held work is called
held), `fireflo queue archive` cleans with a dry run first and gives a summary, a list and a purge
that is reconciled against the summary before it deletes, `fireflo queue archived` reads it back, and
a spill file can be imported into the archive. `fireflo receipts repush` re-sends an SMPP login's
delivery receipts for a period, including messages that ended before any vendor attempt.
`smsg.queue.archive.retention.days` (default 0) leaves the archive alone until a purge is run by hand.

**Control panel 0.12.19.0:** Reports → Archives reads the queue archive; Archive & clean from the
Queues page and the vendor and listener pages; Re-send receipts… on an SMPP login, with a dry run,
progress and cancel; archive retention on the Gateway settings page. The panel pairs with schema 1.93.0.

**One migration, V1.93.0:** `queue_archive_batch`, `queue_archive` (partitioned by month) and
`queue_archive_summary`, and one registry row. Nothing existing is altered and the tables stay empty
until housekeeping is used. Coming from 0.12.16 or earlier, the 0.12.17 notes apply too (V1.92.0).
The licence key in the binary is unchanged. 0.12.18's tarballs are in this repository's history at
commit `0bef6dc`.

### 0.12.18

**The opening-burst fix, completed.** 0.12.17 made messages wait for an account's first credit
block instead of being refused, but right after a gateway restart that path never ran: the startup
pre-warm had already reserved a first block of the currency minimum -- usually one message -- so the
account counted as warm and the rest of its opening burst was still refused "insufficient credit"
while a proper block was fetched. Pre-warm now sizes each account's first block from its most recent
priced message (`smsg.balance.block.min.messages` of it, 20 by default) and leaves an account with no
priced message in the last 30 days cold, so its first burst reserves at the real price with every
concurrent message waiting for that one reservation. Measured on a staging gateway after a restart:
three messages sent together on a funded account, all three accepted, where 0.12.17 accepted one.

**No migration** from 0.12.17. Coming from 0.12.16 or earlier, the 0.12.17 notes apply (V1.92.0).
The licence key in the binary is unchanged. 0.12.17's tarballs are in this repository's history at
commit `22df7b4`.

### 0.12.17

**A fresh prepaid account no longer refuses its opening burst, and message text has a switch.**
When an account has no credit block in memory -- after a gateway restart, or its first send after a
top-up from zero -- the first message reserves one on a database round trip. Every message for the
same account that arrived during it used to be refused "insufficient credit" on a funded account;
they now wait for that one reservation (at most 4 seconds) and spend from it. A busy account that has
spent its block is unchanged: refused at once and refilled in the background. `smsg.cdr.body`
(whether call records keep message text: `off`, `excerpt` or `full`) is now a registered setting, so
any other value is refused when saved instead of being read as off, and the control panel has a
switch for it under **Gateway settings → Call records → Keep message text**. The installer carried by
the 0.12.16 re-cut is here too: `update` from 0.12.15 repairs the corrected V1.87.0 checksum itself.

**One migration, V1.92.0** (one registry row). It stops with the key named if an invalid
`smsg.cdr.body` value is already stored; set it to `off`, `excerpt` or `full` (or delete the row) and
run the update again. The licence key in the binary is unchanged. 0.12.16's tarballs are in this
repository's history at commit `61f6cec`.

### 0.12.16

**What the 2,000-message-a-second runs found, and a home page that no longer queries live.**
Gateway: a vendor that stops reading no longer parks the worker's sender for good (the socket write
is bounded by `window.offer.timeout.ms`; the dead session is dropped and re-dialled); a vendor
restart under load no longer deadlocks the router (retries are offered back to the router queue,
never blocked on); a bind's `system_type` selects a product **only when the login may name it** (its
own product or one on its allowed list, the same rule as the HTTP `product` field) — otherwise it is
ignored with a `bind.system_type.ignored` log line and the login's product applies. Installs that
relied on per-session product selection without an allow list must list those products on the
login. **Usage summaries move into the gateway**: `usage_hourly` (UTC hours, per account, product and
vendor) is maintained every minute and restated every 15 minutes for late receipts; the daily rollup
runs in-process at 00:15 billing time (`smsg.usage.hourly.*`, `smsg.usage.daily.schedule`;
`fireflo usage hourly --backfill DAYS` for history; the CLI rollup still works). Control panel: the
home page and the portal landing page are built in the background once a minute and served from the
snapshot with an **as of** time (`OVERVIEW_REFRESH_SECONDS`); a listener gets a confirmed **Restart**,
offered on the saved-but-needs-a-restart card too; **Ingress server** and **Vendor** in the Messages
search row; a product's login list pages; TLV catalogue notes behind an info button; rebuild default
routing no longer preselects a listener for inbound.

**These 0.12.16 tarballs were re-cut on the evening of 2026-10-15** with an installer that does the
repair below itself when it meets exactly that mismatch (the first cut, at commit `3ecdc03` of this
repository, stopped with a bare Flyway error and the service down). Gateway and panel are the same
builds. **One migration, V1.91.0**, additive (two tables, six registered keys). **Before migrating a
database that ran 0.12.15 with the first cut's installer, run `fireflo db repair` once:** 0.12.15's V1.87.0 was corrected in place so it no
longer fails where a second FireFlo schema shares the database, and its checksum changed; the
gateway does not validate checksums at start, so a running 0.12.15 is unaffected until its next
migrate. The licence key in the binary is unchanged. 0.12.15's tarballs are in this repository's
history at commit `8c0c142`.

### 0.12.15

**The hardening release from the 0.13 readiness review.** Gateway: a vendor that will not bind is
retried with backoff and jitter, and its keepalives no longer share the reconnect thread; a full
vendor window waits `window.offer.timeout.ms` and is counted; a client address refused repeatedly
is held back before its next bind (`srv.bind.backoff.enabled`); webhook retries when the broker is
absent are capped (`smsg.webhook.retry.pending.max`); call records are written on several lanes
(`smsg.cdr.writers`); configuration is republished only when it changed; the daily usage rollup
summarises finished days only; `/secure/send` and batch entries accept a `client_ref`, so a retried
send is one message; `/ops/health` and `/manage/status` carry `schema_version` and an `api`
capability map; batch callbacks to private addresses are refused like receipt webhooks
(`smsg.webhook.private.targets=allow` for a rig); the Swagger UI is served only when
`smsg.restapi.swagger.enabled` is on; the customer API is frozen as `api/openapi-customer.json`.
Panel: pairs on the schema version; dashboards and account usage read the daily summary with a
live tail for today; every configuration write is in the operator log; **writes are refused from a
browser whose address is not `AUTH_URL`** (a 403 naming both); a password change signs that user's
other browsers out; the licence page is admin-only; the SMPP test tool connects only to the
gateway's own hosts. Also carries 0.12.14, which was cut on 2026-10-15 but never published here:
a bound SMPP session follows its login's product; `TRUSTED_PROXY_HOPS=1` is needed behind a proxy;
message-text, number and outcome filters need a period of at most 92 days.

**Nine migrations, V1.82.0 to V1.90.0.** Dump the database first. V1.87.0 validates four CHECK
constraints over the call record tables and leaves one unvalidated with a notice if a historic row
is out of set; V1.89.0 builds a partial index on `cdr_submit`. Rollback is the 0.12.13 binary over
the restored dump. The licence key in the binary is unchanged. 0.12.13's tarballs are in this
repository's history at commit `6f84b25`.

### 0.12.13

**Apply now on the rule pages.** The gateway picks up a saved routing table, price or filter
within thirty seconds. The **Apply now** button the Servers and Vendors pages already had now
sits on Routing, Pricing and Filters, and under a table or scope you have just saved, so a
change is read at once. The gateway's reload answer says whether the configuration was adopted
at all: on a gateway whose licence is not current, the panel says "reloaded, but not adopted"
instead of claiming success.

**No migration** from 0.12.10, 0.12.11 or 0.12.12. The licence key in the binary is unchanged.
0.12.12's tarballs are in this repository's history at commit `77e1d67`.

### 0.12.12

**Two more tester fixes on top of 0.12.11**, which was cut earlier the same day. With
no account entered, the Pricing tab shows what **Everyone** charges by default instead
of no price at all. A Test clicked before the dialog had loaded the route tables no
longer costs a routing table as if it were a vendor.

**No migration** from 0.12.10 or 0.12.11. The licence key in the binary is unchanged.
0.12.11's tarballs are in this repository's history at commit `314d0a5`.

### 0.12.11

**The message tester asks what a real message asks.** A price rule saved under a
product prices only messages carrying that product -- and every real message carries
one: its login's, or the `system_type` it bound with. The tester sent whatever was in
its Product box, blank by default, so "everything else on *product*" showed no price,
and a routing rule or filter on product missed the same way. It now fills a blank
Product from the account's login, says on every tab which product it tested as, and
when there is no price says whether rules exist for another product and what to do
about it. The **Everyone** pricing scope warns when a rule's product is carried by no
login on any account, as account scopes already did.

If live messages are recorded with a blank price under such a rule, the cause is the
same: they carry no product, or another one. Set the product on the login under
Accounts, or have the customer bind with that `system_type`; past rows stay unrated.

**No migration** from 0.12.10. The licence key in the binary is unchanged. 0.12.10's
tarballs are in this repository's history at commit `5895370`.

### 0.12.10

**Eight database migrations, V1.74.0 to V1.81.0.** Seven are additive. **V1.80.0 is
not: it turns `cdr_submit`, `cdr_final`, `cdr_interim` and `cdr_event` into tables
partitioned by month**, attaching the existing rows as the first partition without
copying them but building two indexes over all of them while the gateway is stopped
(seconds on a small install, up to an hour on a hundred million rows). The 0.12.9
binary cannot run against the result -- its INSERT names a unique key that no longer
exists -- so **rollback after this upgrade is a database restore.** `fireflo-install
update` says so before migrating and asks; take the backup it suggests. The licence
key in the binary is unchanged.

**Retention is a partition drop.** `fireflo usage purge` drops whole months (after the
same rollup check as before); `cdr_interim` and `cdr_event` are dropped by month on
their own windows (`smsg.cdr.event.retention.days`, 90); `cdr_rejected` is pruned by
age (`smsg.cdr.rejected.retention.days`, 90). The gateway creates the coming months'
partitions itself.

**Customer passwords encrypted at rest.** With `FIREFLO_SECRETS_KEY` set in the
gateway's `fireflo.env` *and* the control panel's `panel.env` (the same value), every
password either writes is stored as `enc:v1:...` (AES-256-GCM). A fresh install gets
a key from the installer; an upgraded install keeps plaintext until you set the key on
both, restart both, and run `fireflo db secrets seal` once. `fireflo db secrets
status|seal|open`; `FIREFLO_SECRETS_KEY_NEXT` for rotation. The API key of an HTTP login
is its name and stays readable.

**Listener and router.** `srv.out.threads` now runs as many out threads as it says
(it ran one), over a bounded queue (`srv.out.queue`, 100000); a receipt waits for a
slot in the customer's receive window for `conf.window.wait.ms` (2000) rather than the
30 s response timeout, so one full window no longer holds everyone else's responses;
the segments of one receipt go out as one task. The router defaults to two threads
and offers a message to its target for 250 ms before re-queueing it with the backoff
(`fireflo_routing_target_full_total`). The call record writer never blocks the message
path (200 ms, then spill or count; queue default 100000). A receipt's broker publish
is confirmed on a hand-off thread, never the vendor's I/O thread. The receipt store no
longer commits per receipt and sweeps in bounded passes every ten minutes.

**Also:** a prepaid block names the gateway holding it (`account_balance.reserved_by`,
`FIREFLO_INSTANCE_ID`) and is reclaimed by that gateway's next start; the inbound-message
webhook carries `messageId` (`message_id` in form encoding); name-keyed foreign keys
cascade on update and rule positions are deferrable, so the panel reorders in place;
`bind_hold` is `app_bind_hold`; `app_config` refuses new `outSms.instance.*` rows (the
worker's own table holds them); the address allow list is checked before the password on
SMPP and REST, the SMPP compare is constant-time, and four ops routes carry a body limit.

**Control panel 0.12.10.0**, included at `panel/`: writes and reads sealed passwords
(the installer copies the key from the gateway's `fireflo.env`); reorders rules under
the deferred constraint; the two new retention settings and the two new listener
settings on their forms.

### 0.12.9

**No database migration and no new setting.** Upgrading from 0.12.8 swaps the
binary and the panel. The licence key in the binary is unchanged.

**A receipt no routing rule placed goes back to its listener.** A delivery
receipt has exactly one correct destination: the SMPP listener its message
arrived on. Until now a receipt with no matching rule was retried twenty times
and dropped, so a customer on a listener added after the routing table was
built never got a receipt. The gateway now returns such a receipt to its own
listener, after the rules and never instead of them, so a receipt rule you wrote
on purpose still wins. It logs `routing.dlr.builtin listener=…` at most every ten
minutes per listener, so a table missing a rule is still visible. Inbound
messages from vendors are never sent back where they came from.

**Control panel 0.12.9.0**, included at `panel/`:
- **Receipt rules are created with each listener and locked.** Every SMPP
  listener gets a rule in the `default` table returning its receipts to it,
  written together with the listener; deleting the listener removes it. The
  rules show as **System** with a lock: they can be moved, but not edited,
  switched off or deleted. Outbound and inbound rules stay editable.
- **Existing listeners are repaired by saving them once** (Servers → the
  listener → Edit → Save). On a gateway with two or more listeners that also
  narrows the original receipt rule, which took every listener's receipts, to
  its own listener. Saving the `default` table does the same.
- **The receipt check on Routing → Start here** no longer reports a correct
  table as sending receipts to the wrong listener, or to none. It read the
  rule below the one that matched.

### 0.12.8

**These 0.12.8 tarballs were re-cut on 2026-10-14 with control panel 0.12.8.2;
the gateway in them is byte for byte the one first published.** The first
tarballs (x86-64 SHA-256 `91d513de…20a7`, ARM `6ad2d6cc…1d45`, panel 0.12.8.1 at
`2ec6e83`) are in this repository's history at commit `d1e0f81`. 0.12.8.2 changes
one thing:

- **A Fix link on the TLV-stamping warning.** When an approved sender ID or
  template carries a TLV a listener requires, and that listener has
  `whitelist.tlvs.mode` off, the warning now says **Fix on <listener>**. It
  opens that listener's edit form with the TLVs section expanded, where
  **Stamp approved TLVs** is set. On the account's Approvals tab and on the
  Headers and Templates pages.

**One database migration, `V1.73.0`, and it is additive:** a new, empty table,
`bind_hold`, for the hold-outs below. No existing data changes and no setting is
added. `fireflo-install update` migrates before starting the new binary; by hand,
run `fireflo db migrate` first. The licence key in the binary is unchanged.

**Force disconnect, and holding a client out.** Drop every SMPP session of an
IP address, an account or a login — matched exactly, never by prefix — on every
listener or one, with a preview of who would go first. Optionally refuse that
target's binds afterwards for 15 minutes, 1 hour, 24 hours or until lifted.
- Holds are kept in `bind_hold` and re-read by every node at most every ten
  seconds at bind time; the gateway fails open if it cannot read them.
- A held-out bind is refused and logged with `reason=heldOut`, which the
  fail2ban filter now ignores, so a client retrying against a hold is never
  turned into a host-wide ban. Installs with fail2ban pick up the new filter on
  their next `fireflo-install fail2ban`.
- Ops endpoints: `GET /ops/sessions/match` (read), `POST /ops/sessions/disconnect`
  (admin, `hold=SECONDS|forever`), `GET /ops/bind-holds` (read) and
  `DELETE /ops/bind-holds/{id}` (admin).

**`fireflo-install smppsim --tenant NAME [--account ID]`** adds SMPPSim to an
install that already exists: the simulator as its own service, the vendor
`smppsim`, a catch-all to it in `MESSAGE` **only when `MESSAGE` has none**, a test
login `fireflo-selftest`, a gateway restart, then `fireflo selftest`. Database
mode, safe to run again, and it refuses an SMPPSim folder it did not make. The
database half is the new `fireflo smppsim-setup`.

**Control panel 0.12.8.1**, included at `panel/`:
- **Force disconnect** on a server's page, on a connected login's live sessions,
  and on **Security**, which also lists the holds in force with **Lift**.
  Disabling a login now drops its sessions in one gateway call.
- **Receipts with two or more listeners.** The receipt rule bootstrap writes
  sends type 18 to the one listener with no listener condition, so after a
  second listener was added it took every receipt and clients on the second never
  got their DLRs — while **Rebuild default routing** reported nothing to fix. It
  now narrows that rule in place to its own listener and adds one for each
  listener still without, and the routing page flags the condition. **After
  upgrading a gateway with more than one SMPP listener, open Routing and run
  Rebuild default routing once.**

### 0.12.7

**No database migration.** From 0.12.6 this is a binary swap; `fireflo-install
update` handles it. The licence key in the binary is unchanged, so no new
licence is needed.

**SMPPSim, optionally.** The tarball now carries SMPPSim at `smppsim/` —
third-party software under the GPL-2, with its licence and complete source
beside it, and not part of FireFlo or its licence. `fireflo-install install
--bootstrap --with-smppsim` (off by default, never implied by `--yes`):
- installs the distribution's Java runtime for SMPPSim alone — the gateway
  still needs none;
- runs SMPPSim beside the gateway as its own unit, `<service>-smppsim`, with
  every message delivered, on ports 7775 and 7788 (`--smppsim-port`,
  `--smppsim-console-port`), outside the listener band and never opened in
  the firewall;
- has bootstrap add it as the vendor `smppsim` with a catch-all in `MESSAGE`,
  a cost on it (`--vendor-cost`, asked, default 0.0050) and prepaid credit on
  the first account (`--opening-balance`, asked, default 10.00);
- ends by running `fireflo selftest`.

SMPPSim accepts everything and invents delivery receipts: it is for trying
FireFlo out, never for customer traffic.

**`fireflo selftest`** sends one real message and reports PASS, FAIL or SKIP for
each of: accepted, routed (to which vendor, by which rule), billed (price, cost,
margin), delivered, and — with prepaid on — debited by exactly the price. The
debit is read from the account's own balance before and after, so it needs no
admin token and works on an unlicensed gateway. It signs in with
`FIREFLO_SEND_LOGIN`/`FIREFLO_SEND_PASSWORD`, or the login bootstrap saved.
Exit 0 when nothing failed, 1 when something did.

**`fireflo bootstrap`** gains `--vendor` (with `--vendor-host`, `--vendor-port`,
`--vendor-system-id`, `--vendor-password-file`), `--vendor-cost`,
`--opening-balance` and `--login-file`, which adds an HTTP login `fireflo-http`
on the same account and saves it owner-only for the self-test.

**Billed units and cost units are recorded on every message**, priced or not.
A gateway with no rate rules left both blank, and one whose rules matched
nothing dropped them with the price. Price, cost, the rates and margin status
are unchanged, nothing is charged without a price, and existing call records are
not touched.

**Control panel 0.12.7.0**, included at `panel/`: `update` no longer re-asks for
the public URL when `panel.env` already holds a public one; it asks only when
it is missing or a localhost value.

### 0.12.6

**0.12.6 carries two database migrations.**
- **`V1.71.0`** registers two REST settings, `smsg.restapi.token.ttl` (default
  3600 seconds) and `smsg.restapi.token.plain.http.allowed` (off). No data changes.
- **`V1.72.0`** rewrites prefix-list conditions. The control panel's "Any of these
  prefixes" saved a destination condition as `matches ^(\+91|91)`; the gateway's
  `matches` is a whole-value match, so it only ever matched a number that *was*
  `91` or `+91`, and every real number missed. The migration rewrites exactly
  that shape — in routing, filter and price conditions — to the new
  `startsWithAny` operator (`+91,91`). Hand-written regular expressions are left
  alone. **Rules that never matched start matching as written**: read your
  prefix rules before upgrading if any of them was worked around.

`fireflo-install update` migrates before starting the new binary; by hand, run
`fireflo db migrate` first. The licence key in the binary is unchanged, so no new
licence is needed.

**`startsWithAny`.** A comma-separated list of literal prefixes, matched with one
lookup per distinct prefix length rather than a regular expression. Numbers are
compared exactly as given: list `91` and `+91` if both arrive.

**Testing a message.** Three read-only endpoints on the read token answer what
the gateway would do with a message nobody sends: `GET /ops/rating/explain`
(the account's price, the vendor's cost and the margin), `GET /ops/filters/test`
(every named filter, and the rules that use it), and `/ops/routing/explain`,
which now takes `account`.

**Sessions per login.** `GET /ops/sessions/summary?system_id=a,b` reports each
login's sessions by bind type on every listener and per listener, with hosts
and the oldest bind. It matches system IDs exactly.

**A management API**, off unless `FIREFLO_MANAGEMENT_TOKEN` is set (at least 32
characters): HMAC-signed requests that provision an account with an HTTP login
and a prepaid balance, top it up idempotently, and issue short-lived bearer
tokens. Requests must arrive over TLS or loopback, or over plain HTTP from an
allow-listed address when that is switched on. Database configuration only.

**Control panel 0.12.6.1**, included at `panel/`, pairs with it.
- **Test a message** on the Routing, Pricing and Filters pages: which rule routes
  it, what the account pays and the vendor costs, which filters it meets — and,
  when nothing matches, the rule to create, pre-filled.
- **Logins**: an SMPP login shows Connected or Not connected, its sessions by TX,
  RX and TRX against its own limits, where they come from, and how long they
  have been bound. Every ten seconds.
- **Routing**: a table nothing routes to says so on its page, in the rail and in
  the tester. The rail uses the same cards as Pricing.
- **Products** is two columns: every product on the left, the open one on the
  right with a pricing summary and the logins that select it. **Pricing** can be
  narrowed to one product from a picker on its rail; the separate product
  pricing page is gone.
- "Any of these prefixes" now saves `startsWithAny`.

### 0.12.5

**Re-cut with control panel 0.12.5.1.** The gateway binary is the same as the
first 0.12.5 tarball, byte for byte, so a gateway already on 0.12.5 needs
nothing. Only the panel changed; upgrade it with its own installer.

**Control panel 0.12.5.1**: the Queues page's "Where messages are waiting" card
keeps its shape however many vendors there are. Only queues with messages
waiting or retries scheduled are listed, busiest first; the idle ones fold into
one line ("+ 15 idle vendors, 2 idle servers · show") that opens in place, in a
list that scrolls rather than stretching the card. Each row is one line, and the
arrows stay level with the Broker and Router tiles.

**0.12.5 carries two database migrations, and both are additive.**
- **`V1.69.0`** adds a table, `tps_peak`: the highest throughput each vendor and
  listener has reached, and every vendor and every listener together, with when.
  It starts empty and fills from the first SMPP traffic measured after the upgrade.
- **`V1.70.0`** registers one setting, `smsg.smpp.whitelist.first.bind`, off by
  default. No data changes.

`fireflo-install update` migrates before starting the new binary; by hand, run
`fireflo db migrate` first. The licence key in the binary is unchanged, so no new
licence is needed.

**Peak throughput is kept.** The gateway records the highest rate it measures,
over the same 5-second window as the live figure, and keeps it across restarts;
on a cluster the highest node's figure is kept. `/ops/health` reports it per
worker (`tps_peak`) and in total (`tps_peaks`), and the new admin endpoint
`DELETE /ops/tps-peaks` resets one or all. SMPP only, as the live figure is.

**An SMPP login can be locked to its first address.** With
`smsg.smpp.whitelist.first.bind` on, the first successful bind by a login that
has no allowed addresses saves that exact address as its only one, and binds
from anywhere else are refused. The first node to save wins on a cluster, and the
bind fails open if the database cannot be reached. **Switching it on applies to
existing logins at their next bind**: check first that no customer binds one
login from more than one address. Needs logins kept in the database.

**Control panel 0.12.5.0**, included at `panel/`, pairs with it.
- **Vendors and Servers**: a small "Peak 1,436/s · 13 Oct, 02:58" line on each
  card, on the Throughput card for the total, and on each vendor's and server's
  page, where an admin can reset it.
- **Messages**: a message the carrier has acknowledged with a progress receipt
  (ACCEPTD, BUFFRED) now reads "Accepted by the carrier" instead of "Awaiting
  receipt" — it used to look as if the list and the message's own page
  disagreed. The list has a **Refresh**, and the ingress server shows its port.
  The customer portal's Messages list gets the same badge.
- **Gateway settings**: the new lock is under **SMPP logins**.

### 0.12.4

**0.12.4 carries one database migration, `V1.68.0`, and it is additive.** It adds
one nullable column, `usage_daily.mt_parts`: how many SMS parts each day's
messages were sent as, per account and product. A three-part message counts
three; a message every vendor refused counts none. Existing rows get NULL,
meaning "not counted", not zero. No data changes and no configuration keys move.
`fireflo-install update` migrates before starting the new binary; by hand, run
`fireflo db migrate` first. The licence key in the binary is unchanged, so no new
licence is needed.

**After upgrading, fill the part counts for past days:**

```
fireflo usage rollup --catch-up
```

It fills every day whose call records are still kept, and a re-run never lowers
a count. Days already purged stay uncounted, and the control panel says how
many there are rather than counting them as zero. Nothing on the message path
changes.

**Control panel 0.12.4.0**, included at `panel/`, pairs with it.
- **Billing tab, rebuilt.** One card across the top: the balance and the
  actions that change it on the left, and MT parts sent on the right (lifetime,
  this month, last 7 days, today so far). Beneath it, MT parts per day over 7,
  30 or 90 days with a table by product (messages, parts, charged), beside the
  reconciliation, and the ledger across the full width. Resellers see the same
  for their own accounts.
- **Amounts without trailing zeros.** Every amount on screen keeps at least one
  decimal place and drops the zeros after it: `0.0000` reads `0.0`, `0.0100`
  reads `0.01`, a `0.0450` rate reads `0.045`. Display only: the API, the
  database and CSV exports keep all four places.
- Against a gateway older than 0.12.4 the panel still works; days already
  summarised then read as not counted.

### 0.12.3

**Re-cut with control panel 0.12.3.1.** The gateway binary is the same as the
first 0.12.3 tarball, byte for byte, so a gateway already on 0.12.3 needs
nothing. Only the panel changed. Upgrade it with its own installer.

**Control panel 0.12.3.1**, a look-and-feel release:
- **Sign-in pages, rebuilt.**
  - The operator sign-in is one card, with show/hide on the password and a
    proper Remember me checkbox.
  - The customer portal's sign-in is one wide card. Its left side says what the
    portal is for, and on a white-labelled portal it names no platform.
  - The password now has show/hide there too, and only "Email me a sign-in
    link" is a link.
- **One type scale across the panel.**
  - Tailwind's default font.
  - Body text and every control at 14px, labels and help at 12px, card titles at
    16px and page titles at 24px.
  - Every textarea matches the inputs.
  - Numbers are no longer set in monospace, and no monospace text is smaller
    than 12px.
- **Page sidebars are cards** on Pricing, Gateway, Error codes and Filters.
- **Refused:** the Why column's message opens in a popover, so each refusal is
  one line.
- **Accounts:** the stat cards and the id card are the same height, with bigger
  counts.
- **Dark mode:** browser-drawn controls (checkboxes, select menus, scrollbars)
  are dark too.

**0.12.3 carries one database migration, `V1.67.0`, and it changes no data.** It
updates one row of `app_config_key`: `smsg.queue.provider` now takes only
`memory` or `rabbitmq`, checked when it is written, and is marked as set on the
control panel's Queues page. **It refuses, and changes nothing, if
`smsg.queue.provider` already holds anything else** (the gateway reads such a
value as `memory` today): correct or remove it, then migrate again.
`fireflo-install update` migrates before starting the new binary; by hand, run
`fireflo db migrate` first. The licence key in the binary is unchanged, so no
new licence is needed.

**Testing a message broker from the gateway.** A new admin endpoint,
`POST /ops/queue/test`, takes an AMQP address and a queue name, connects once on
a connection of its own, and reports each step: TCP, login, virtual host, queue.
It changes nothing on the broker, and a queue that does not exist yet is
reported rather than failed, because the gateway creates it when it starts.

**The gateway says when a saved broker is waiting for a restart.** The broker
is connected once, at startup. `/ops/queues` now carries
`broker_restart_needed` when the saved provider, address, queue, prefetch or
channels differ from the ones in force. Health now reports the broker the
gateway is actually running on. Before, a broker that had been saved but not
yet restarted into could show as not answering.

**Control panel 0.12.3.0**, included at `panel/`, pairs with it.
- **Queues: edit and test the message broker** (admins). Choose in-process or
  RabbitMQ and set host, port, virtual host, queue, user, password, TLS and
  tuning. **Test connection** runs from the gateway with what is in the form,
  saved or not. The password never reaches the browser. A save says "restart
  the gateway to apply" until the gateway runs on it. With no broker in use,
  the Broker tile opens the same card to set one up.
- **Servers:** a listener has an optional **Public IP** beside its port, the
  address customers are told in connection instructions. The gateway does not
  bind to it. **Listener enabled** sits under the port.
- **Connection instructions** name one listener, at its Public IP, then its own
  address, then the panel's `FIREFLO_PUBLIC_HOST`. The password is masked in
  the preview and sent in full in the email and the copy.
- **Logins: an SMPP client test tool** (admins) binds as a login from the panel,
  sends a test message and shows the receipts.
- **Accounts:** counts, and "Open an account by id", above the table. **Portal
  access** uses the account's email instead of asking for another.
- **Messages:** the server a message arrived on, **Ingress server**, is shown
  by default.

### 0.12.2

**0.12.2 carries one database migration, `V1.66.0`, and it is additive.** It adds
five empty columns to `app_credential` for per-login limits; every existing login
gets none, which is today's behaviour. **The gateway reads those columns, so the
database must be migrated before the new binary starts** — `fireflo-install
update` does it in that order; by hand, run `fireflo db migrate` first. The
licence key in the binary is unchanged, so no new licence is needed.

**Per-login limits for SMPP logins.** Each login may now have its own:
- **sessions** in total, of any bind type, on one listener;
- **transmitter, receiver and transceiver** sessions, each separately;
- **TPS** across all of its sessions on one listener.

Empty means none of its own. They only narrow: the account's connection limit
and TPS still apply on top, so a login can be held below its account but never
lifted above it. A bind past a session limit is refused as too many sessions
(`ESME_RMAXCONSPERUSER`); a message past the TPS is answered throttled. A
changed TPS reaches the login's sessions from their next bind. In file mode they
are a `limits:` block in `credentials.yml`.

**Also in the gateway.**
- **The live SMPP watch downloads as a pcap** for Wireshark
  (`GET /ops/watches/{id}/watch.pcap`, admin token), each client connection its
  own TCP stream. Like a capture's, the TCP framing is rebuilt around the PDUs:
  it shows exactly what SMPP was said, not how the network carried it.

**Control panel 0.12.2.0**, included at `panel/`, pairs with it.
- **Logins:** session, bind-type and TPS limits in a login's form, and its
  address list, are edited only with **Advanced** on; with it off, one line says
  what is in force. The login card shows a login's limits when it has any. The
  portal never sets them.
- **Security, redesigned around who is attacking:**
  - one range for the whole page: 24 hours, 7 days or 30 days;
  - refused logins grouped by address (attempts, the names tried, last seen,
    blocked or not), with **Watch** and **Unban**, or every attempt; both page by
    25;
  - refusals over time, stacked by surface;
  - a rail with what is blocked, sign-ins for the same range, and the live watch.
- **The live SMPP watch** runs in a window that fits the screen, with **Download
  pcap**.

0.12.2 also carries control panel 0.12.1.1's installer change below: `update`
asks for the public URL.

### 0.12.1

**0.12.1 carries one database migration, `V1.65.0`, and it is additive.** It
lets the operator access log keep one more kind of event, `account_updated`,
which the control panel now writes when an operator changes an account. It
cannot refuse on existing data. `fireflo-install update` runs it before
starting the new binary; by hand it is `fireflo db migrate`. The licence key in
the binary is unchanged, so no new licence is needed.

**Sender IDs, templates and products now match whatever their case.** This
fixes messages being refused as "not an approved sender ID" when the sender ID
was approved.
- **The cause.** Approved sender IDs are filed by account *and product*, and
  the product a session sends under is its SMPP bind's `system_type`, or the
  product a REST call names. That was compared exactly, so a session bound as
  `otp` found nothing approved under the product `OTP`, and every message was
  refused. The sender ID itself already matched in any case.
- **Now.**
  - A `system_type` or REST product in any case is the catalogue's product of
    that name, and is recorded under its catalogue spelling in CDRs and rates.
  - A login allowed a product may name it in any case.
  - An approval given to one login applies to that login in any case.
  - Template wording matches in any case: `Your OTP is {#num#}` accepts
    `YOUR OTP IS 1234`. `{#num#}` still accepts only digits.
- **A refusal now names the product it looked under**, for example `'MYBANK' is
  not an approved sender ID for this account under product 'otp'`, so the next
  mismatch can be read off the error.
- Nothing is rewritten: stored sender IDs, templates and product names keep
  their case. Only the comparison changes.

**Also in the gateway.**
- **A live SMPP watch.** Watch one client address on a listener port and see
  every PDU it sends and is sent, as it happens, including binds refused for a
  wrong password, an address not allowed or a limit, which never become
  sessions. Admin token; at most three watches, 30 minutes each; starting one is
  logged.
- **A vendor's connection test reports each step:** name lookup, TCP connect,
  bind, three timed `enquire_link`s and unbind. A vendor that is already bound
  is no longer refused; its live sessions are timed instead of a second bind
  being opened.
- **Bash preprocessors.** `.sh` files run with `bash` (`smsg.preprocessor.bash`
  to change it), with a helper and a do-not-disturb example in
  `conf.example/preprocessors/`.
- **Fixed: a vendor could stop for good after its SMSC restarted under a large
  backlog.** A failed send that was retried while the vendor's queue was full
  could block the connection's own network thread, and reconnects never
  completed until the gateway was restarted. A retry now never waits for room.
- **Faster RabbitMQ intake.** Publisher confirms are shared and batched, acks
  are batched, and batch submissions skip a second broker hop. Measured locally
  on 20,000-message batches: acceptance went from about 800 to about 5,600
  messages a second, with RabbitMQ using a third of the CPU and nothing lost.

**Control panel 0.12.1.0**, included at `panel/`, pairs with it.
- **Portal passwords that show and work.**
  - An account's Settings tab has a **Portal access** card listing every
    portal login, how it signs in, its last sign-in, and set, change or remove
    password and on or off.
  - The **portal signs in with a password**, with the emailed link one click
    away, and ten failed attempts in a quarter of an hour lock that address out
    from that IP.
  - Customers set or change their own password at **Password** in the portal
    header.
- **Account activity.** An account's Settings tab shows portal sign-ins,
  changes made by operators and customers, and money movements, newest first.
  Changes to an account's name, notes, address or hierarchy are recorded with
  before and after.
- **Security** is two columns: refusals and bans on the left, the live SMPP
  watch on the right. **Fixed: the gateway's refused SMPP and REST logins never
  reached this page**; only the panel's and portal's did.
- **Vendors** show the connection test's steps. **Servers** keep Edit, Disable,
  Stop sending and Hold in the card's footer. The preprocessor workbench edits
  and checks bash.
- The footer reads **FireFlo by RemotIQ**.

**This 0.12.1 tarball was re-cut on 2026-10-13 with control panel 0.12.1.1; the
gateway binary in it is byte for byte the one first published.** The first
0.12.1 tarball (SHA-256 `bbb77565…50d054`, panel 0.12.1.0 at `d9e89db`) is in
this repository's history at commit `e01f068`. 0.12.1.1 changes the panel
installer and nothing else:

- **`fireflo-panel-install update` asks for the public URL (`AUTH_URL`).** A
  panel installed without `--public-url`, or with the development value
  `http://localhost:3000`, sends every sign-out to localhost and cannot finish a
  sign-in behind a proxy, and until now no update ever changed it. `update` now
  shows the current value, offers it back unless it is localhost (then the
  portal's `MIS_PANEL_BASE_URL`), refuses one with a path, and writes it before
  restarting. `--public-url https://…` answers without asking; `--yes` keeps
  what is there and warns when it is localhost or missing.
- **Already installed?** Nothing else changed, so you can fix it by hand
  instead: set `AUTH_URL=https://<the panel's host>` (no path, no trailing
  slash) in the panel's `panel.env`, remove any `AUTH_URL=http://localhost:3000`
  or `NEXTAUTH_URL` line, and restart the panel's service.

### 0.12.0

**0.12.0 carries three database migrations, `V1.62.0` to `V1.64.0`, and all
three are additive.**
- **`V1.62.0`** creates the empty table `app_preprocessor`. It also adds a column
  to routing rules that stays empty until a rule sends to a preprocessor.
- **`V1.63.0`** lets the operator access log keep three more kinds of event.
  One of them, `connection_instructions_sent`, the panel has written since it
  began mailing connection details, and until now the database refused it.
- **`V1.64.0`** registers the two new settings.

None of them can refuse on existing data, and nothing that routes today
changes. `fireflo-install update` runs them before starting the new binary;
by hand it is `fireflo db migrate`. **From 0.11.4 or earlier the update also
runs 0.11.5's nine migrations**, which can refuse. Read the 0.11.5 notes below
and take a backup first. All thirteen from 0.11.3's schema, `V1.52.0` to
`V1.64.0`, were rehearsed together on a copy of a real trial database: they
applied in two seconds with nothing refused.

**Preprocessors: your own program, for the messages a routing rule selects.**
A preprocessor is a Python, Java or other program the gateway keeps running
beside itself.
- **Wiring it in.** A routing rule hands messages to one by naming it with a
  leading `@` as its target, and only the messages that rule matches reach it.
- **What it can answer.**
  - carry on;
  - change fields (`from`, `to`, `product`, `field1`–`field10`);
  - attach or remove TLVs (vendor tags `0x1400`–`0x3FFF`; a vendor sends a tag
    only when its `registered.tlvs.submit` names it);
  - send to a specific vendor or table;
  - refuse, which is refunded and sends a failure receipt;
  - drop;
  - try again later.

  Routing then carries on below the rule.
- **It doesn't slow routing down.**
  - The router hands a message over without waiting, and the answer comes back
    through the router queue.
  - A program that is slow, full, not yet started or crashed gives its messages
    a fallback you choose. The default is to carry on as if the rule were not
    there.
  - A crashed program is restarted.
  - A program that is replaced finishes what it holds first.
  - Measured: a rule that doesn't select a message adds about 34 ns to routing
    it, and a Python answer takes 0.05–0.08 ms.
- **Where the program lives.** In `/etc/fireflo/preprocessors`
  (`smsg.preprocessor.dir`). Each file must be owned by root or the gateway's
  user and writable only by its owner.
  - `.py` runs with `python3`.
  - `.java` runs as a single-file program with `java`.
  - `.jar` runs with `java -jar`.
  - Anything else must be executable.

  The host needs that interpreter; the gateway itself still needs no Java.
- **Setting one up.**
  - **File mode:** a `[preprocessor:name]` block in `routingTable.conf`.
  - **Database mode:** the panel's Preprocessors page.

  The database only ever names a file and never holds code.
- **Off until switched on.** "Run preprocessors" under Gateway settings
  (`smsg.preprocessor.enabled`). Upgrading changes nothing until you turn it on.
- **Getting started.** `conf.example/preprocessors/` has a Python helper and
  two samples:
  - a do-not-disturb list in Python;
  - a sender rewrite in Java.

  The helper's notes show the TLV answer.

  `docs/05-routing-engine.md` has the guide.

**Control panel 0.12.0.0**, included at `panel/`, pairs with it.
- **A Preprocessors page** under Configuration. It shows each preprocessor's
  live state and its answer times, and the gateway's own reason when one
  cannot run.
- **A workbench for each one:**
  - the code in an editor on the left;
  - **Check**, which parses it with the gateway host's own `python3` or `javac`
    and marks the line at fault;
  - **Test**, which runs the draft against sample messages in a throwaway copy,
    never the live one;
  - **Save and run**, live within five seconds, with running copies finishing
    what they hold first;
  - **History**, with restore.
- **Who can change code.**
  - Saving and testing need an admin.
  - Every save is kept on the gateway host and recorded in the access log.
  - "Edit preprocessor code from the panel" (`smsg.preprocessor.editable`)
    turns editing off, for hosts where code is deployed by hand.
- **Routing.** Preprocessors are offered as rule targets, and rules that send
  to one read as "hands matching messages to …, then carries on".
- **Queues** shows what each preprocessor holds.
- **New grant:** `SELECT, INSERT, UPDATE, DELETE ON app_preprocessor` for the
  panel's database role. The panel README lists it.

0.12.0 also carries everything in control panel 0.11.5.1 to 0.11.5.3 below.

### 0.11.5

**0.11.5 CARRIES NINE DATABASE MIGRATIONS, `V1.53.0` to `V1.61.0`.** They
normalise the configuration tables: the references that were plain text become
foreign keys, so a mistyped account, product, vendor or route can no longer be
saved. `fireflo-install update` runs them before it starts the new binary; on a
gateway you migrate by hand it is `fireflo db migrate`.

**Take a backup first, and ideally rehearse on a copy.** Every migration that
could meet data it cannot keep **refuses** instead of rewriting it: the
upgrade stops, the old binary keeps running, and the message lists each row in
the way and what to do about it. Nothing is changed silently. They refuse on:

- account ids with leading or trailing spaces, or blank;
- product names with leading or trailing spaces;
- rows still in the legacy `app_route` or `app_rate` tables (the message prints
  the export and `fireflo import routing|rates` commands that move them);
- a vendor group member that names no vendor;
- a routing rule whose target is not a route table, a vendor group or a vendor;
- a rate rule or balance in a currency other than the platform's;
- a setting whose stored value its key does not accept.

What they do to an existing database:

- **Accounts and products are real rows.** Every account id and product named
  in the configuration tables gets an `app_account` or `app_product` row
  (products added this way are created disabled, so pricing is unchanged).
  Account and product references become foreign keys `ON DELETE RESTRICT`;
  deleting an account or product that is still in use is refused, and the
  panel says what is in the way.
- **A login's allowed products** move from an array to the table
  `app_credential_product`, kept in step by a trigger.
- **Routing rules point at typed targets** (`target_table`, `target_group` or
  `target_worker`, exactly one), and a vendor group member must name a vendor.
- **Who requested and reviewed** a sender ID or template, and who last changed
  a TLV, is also recorded as an `app_user` id.
- **One platform currency.** A rate rule or balance that restates it is stored
  as "the platform currency", and changing it while rules name another is
  refused.
- **`app_config_key`** lists every configuration key: its type, its allowed
  values, whether it is a secret, and whether the panel may edit it. The
  gateway and the panel both read it, and a value the key does not accept is
  refused when it is written.
- **The legacy tables `app_route` and `app_rate` are dropped**, and duplicate
  indexes are replaced by the ones the foreign keys need.

Call records (`cdr_*`) and `usage_daily` are not touched.

**Rolling the gateway back to 0.11.4 is not supported after migrating.** 0.11.4
still reads the dropped legacy tables. Restore the backup instead.

**THE PANEL'S DATABASE ROLE NEEDS ONE NEW GRANT.** Without it the panel cannot
read `app_config_key`, falls back to its built-in key list, and logs a warning:

```
GRANT SELECT ON app_config_key TO fireflo_rw;
```

A role built from an older copy of the grant block may also lack the vendor
group tables, without which Routing → Vendor groups cannot open:

```
GRANT SELECT, INSERT, UPDATE, DELETE ON app_route_group, app_route_group_member TO fireflo_rw;
```

(with your panel role in place of `fireflo_rw`; the full block is in
`panel/README.md`).

**Fixed: the native gateway discarded every message sent through RabbitMQ.**
With `smsg.queue.provider=rabbitmq`, every native build since 0.4.1 accepted
REST messages with a 200 and then dropped them on the way off the broker,
logging `Discarding an undecodable AMQP payload`. Nothing reached a vendor or
the call records. The in-memory queue was not affected. If you run RabbitMQ on
a native build, upgrade.

**Usage figures count messages, not vendor attempts.** A message that failed
over to a second vendor was counted, and its price summed, once per attempt in
the daily rollup and on several panel pages. Each message is now counted once,
with its money once.

**Control panel 0.11.5.0:**

- **Send connection instructions** on every login card mails the customer the
  server address, the chosen SMPP listeners' ports, their system ID and
  password (untick to leave it out), their allowed IP addresses and their
  limits. HTTP logins get the API address and a curl example. The preview masks
  the password, each send is in the operator audit log, and without SMTP the
  dialog offers Copy text instead. Two settings prefill the address:
  `FIREFLO_PUBLIC_HOST` (new) and `GATEWAY_API_URL` (existing).
- **Deleting something still in use is refused in a sentence** naming what
  uses it: an account, a product, a vendor, a route table or a vendor group.
- **Every sample env file is complete.** `conf.example/fireflo.env`,
  `panel/conf.example/panel.env` and `panel/.env.local.example` now list every
  setting the gateway and panel read, commented out at its default. Existing
  env files keep working unchanged.

The licence key compiled into the binary is unchanged, so no install upgrading
to 0.11.5 needs a new licence. The REST panel is still not in this tarball; the
0.11.3 notes below say where it is.

**This 0.11.5 tarball was re-cut on 2026-10-12 with control panel 0.11.5.1;
the gateway binary in it is byte for byte the one first published.** The first
0.11.5 tarball (SHA-256 `b5c5e097…7d26ea63`, panel 0.11.5.0 at `26a8a90`) is in
this repository's history at commit `5a6079c`. 0.11.5.1 changes three operator
screens and nothing else:

- **Gateway settings** are sections by task (approval and pricing, the REST
  API, receipts and callbacks, call records, diagnostics, vendor and listener
  defaults) of compact rows: switches, two- and three-way choices, numbers with
  their unit, lists as chips. Each row says where its value comes from, and
  whether the running gateway has picked up a saved value yet. Diagnostics moves
  from its own tab into Settings, and every edit waits for one Save bar.
- **Error codes** shows every list in a column on the left (the Every vendor
  list, and each vendor marked Inherits or Own list) beside the one being
  edited. A vendor's answer for unmapped codes is a three-way choice: inherit,
  as sent, or as 018. Edits, the passthrough switch included, wait for Save.
- **The bar above each page** no longer repeats the page's title and subtitle.

No migration, no new grant and no new setting. A panel on 0.11.5.0 upgrades
with `fireflo-panel-install update`; the gateway is not touched.

**And re-cut once more the same day, with control panel 0.11.5.2**; the gateway
binary is again the one first published. The 0.11.5.1 tarball (SHA-256
`3ab073eb…a28a754`) is in this repository's history at commit `9fbcecf`.
0.11.5.2 changes two operator screens and nothing else:

- **Filters** are grouped in a column on the left by what they match
  (destination, sender ID, product and login, account, message content), with
  Unused, Off or empty and Duplicates groups. Each filter reads as a sentence
  and is badged with the routing and pricing rules that use it. A new filter is
  made in three guided steps, and the panel says when one would test exactly
  what another already does.
- **Routing** lists the routing tables in a column on the left, beside the one
  open. Rules read as sentences ("When destination starts with +91 → smppsim"),
  the rules default routing wrote fold into one line, and a rule below a
  catch-all is marked as never reached. A rule is edited in a dialog using the
  same guided fields as filters; edits, reorders and on/off switches wait for
  one Save bar. Start here shows how a message travels from `default`, and the
  routing tester and the delivery check share one page.

No migration, no new grant and no new setting. A panel on 0.11.5.0 or 0.11.5.1
upgrades with `fireflo-panel-install update`; the gateway is not touched.

**And re-cut again on 2026-10-13, with control panel 0.11.5.3**; the gateway
binary is still the one first published. The 0.11.5.2 tarball (SHA-256
`a538dbb6…4955640`) is in this repository's history at commit `08467dc`.
0.11.5.3 changes operator screens and nothing else:

- **Vendors and Servers** open with a live traffic chart for the last fifteen
  minutes: MT/s and DLR/s from the call records, and messages queued from the
  gateway's live health, in three colours. It totals every vendor, or every
  account on Servers, and narrows to one; an account is found by typing part of
  its id or name. Queued is drawn from when the page is opened, because the
  gateway does not store queue depth.
- **Queues** is rebuilt as the path a message takes: broker, router, then each
  vendor with what is waiting and what is scheduled to retry, and whether it grew
  since the last read. Choosing a stage lists its messages below.
- **A vendor's page** keeps Messages, Error codes, Edit and Disable in the card's
  footer, with Stop sending and Restart at its right.
- **Pricing export and import** explain a header-only file: an export taken
  while nothing is priced has no rows, and is offered as a template to fill in.

No migration, no new grant and no new setting. The chart reads `cdr_submit`
and `cdr_final` through indexes they already have. A panel on 0.11.5.0 to
0.11.5.2 upgrades with `fireflo-panel-install update`; the gateway is not
touched.

### 0.11.4

**0.11.4 CARRIES A DATABASE MIGRATION, `V1.52.0`.** It is the first since
0.10.0. `fireflo-install update` runs it before it starts the new binary, as it
always has; on a gateway you migrate by hand it is `fireflo db migrate`. What
it does to an existing database:

- **New table `app_user`** — who may sign in, as `admin`, `operator` or
  `customer`, with a PBKDF2-SHA256 password hash. A reseller is not a role: it
  is a customer user on an account that resells.
- **Every account with an email address becomes a customer user** with no
  password, so the sign-in link it already had keeps working. Nothing else
  about the account changes.
- **`app_login_token` gains `user_id`** (required) and its `account_id` becomes
  optional, because operators can now be sent a link too. Unspent tokens for an
  account with no address are deleted; they were never redeemable and live
  fifteen minutes.
- **`app_customer_access_log` gains `user_id`** and accepts the new sign-in
  events; **new table `app_operator_access_log`** records operator sign-ins,
  failures and links. Both are insert-only by grant.

It is additive, so rolling the **gateway** back to 0.11.3 still works against a
migrated schema. **The control panel cannot go back**: a 0.11.3.x panel writes
sign-in links without a `user_id` and every one fails.

**THE PANEL'S DATABASE ROLE NEEDS NEW GRANTS, or nobody can sign in.** Run the
grant block in `panel/README.md` as the database owner, or at least:

```
GRANT SELECT, INSERT, UPDATE ON app_user TO fireflo_rw;
GRANT INSERT, SELECT ON app_operator_access_log TO fireflo_rw;
GRANT USAGE, SELECT ON SEQUENCE app_user_id_seq, app_operator_access_log_id_seq TO fireflo_rw;
```

(with your panel role in place of `fireflo_rw`).

**Upgrade the gateway first, then the panel.** `fireflo-panel-install update`
moves the operator from `OPERATOR_USERNAME` / `OPERATOR_PASSWORD` in
`panel.env` into `app_user` as an admin **with the same password**, and removes
the two keys. If the gateway has not migrated yet it says so and leaves them,
and the old sign-in keeps working until you run it again. A new install creates
the first admin itself and prints the password once.

**Users and passwords live in the gateway's database.** `fireflo user add`,
`passwd`, `list`, `disable` and `enable` manage them from the command line; an
admin manages them in the panel under Security → Users. An account can have
many users. The emailed link stays, as the way back in for anyone who forgets a
password, and operators can now ask for one from the sign-in page. Ten failed
attempts from one address for one user lock that pair out for fifteen minutes.
Every sign-in, failed or not, on either door, is under Reports → Access log.

**Control panel 0.11.4.7** is a reworked interface on the same pages: slate and
the FireFlo green, one type scale and one spacing scale on every page, vendors
and listeners as cards with a page each, routing and pricing organised under
tabs with an **Advanced** switch for the rarely-used fields, a date range on
Messages, and no page that scrolls sideways on a phone.

The licence key compiled into the binary is unchanged, so no install upgrading
to 0.11.4 needs a new licence. The REST panel is still not in this tarball;
the 0.11.3 notes below say where it is.

**This 0.11.4 tarball was re-cut on 2026-10-12 with control panel 0.11.4.6;
the gateway binary in it is byte for byte the one first published.** The first
0.11.4 tarball (SHA-256 `df32b47d…f0e86d7`, panel 0.11.4.5 at `59ccfb3`) had
the reworked operator pages but not yet the customer portal's. 0.11.4.6 brings
the portal to the same type and spacing, and fixes its phone layout: the
navigation and the account card no longer stack above every page, pushing the
page itself below the first screen — the navigation is behind a Menu button and
the balance stays in view as one line. The portal also **no longer shows the
platform's version** on its sign-in page or in its header, which a white-labelled
portal should never have done. A host on the first 0.11.4 tarball upgrades the
panel only, with `fireflo-panel-install update`; the gateway has nothing to do.

**And re-cut once more the same day, with control panel 0.11.4.7**, for one
portal fault. A customer whose account, or whose own user, had been disabled
still got the whole portal frame — navigation, balance, page titles — and only
the panels inside it failed to load. Nothing was exposed: every request for
data was already refused. The portal now answers such a session with a 404, as
its data routes did. The second tarball (SHA-256 `02b6cf50…18fea458`, panel
0.11.4.6 at `27630b9`) has that fault; the gateway binary is unchanged in all
three, and a host on either earlier tarball updates the panel only.

### 0.11.3

**0.11.3 CARRIES NO DATABASE MIGRATION**, and nor did 0.11.2 or 0.11.1, which
were never published here. From 0.11.0 it is a binary swap and the control
panel's own installer; coming from 0.10.0 or 0.9.x, read the 0.11.0 notes below
first.

**This 0.11.3 tarball was re-cut on 2026-10-09 to fix both installers; the
gateway binary in it is byte for byte the one first published.** The first
0.11.3 tarball (SHA-256 `76318825…eec50`, gateway commit `da4a838`, panel commit
`db0fcf9`) had three installer faults. A first `--vhost` install under `/home`
for a service account that did not exist yet was refused as "the application
directory is the account's home", by the gateway and the panel installer alike;
with `--vhost` already given, that refusal suggested a second one, nesting the
install. And the panel's `install` refused a host without Node, the very thing
its package step adds. A host already running the first 0.11.3 tarball has
nothing to update: only the installers changed.

**And re-cut once more the same day**, for one more panel installer fault:
`fireflo-panel-install passwd` used the default account rather than the one the
panel was installed with, so on an install made with `--user` it stopped with
`install: invalid user: 'fireflo'` and changed nothing. The second tarball
(SHA-256 `c159d6d9…0799b`, panel commit `1bf7a03`) has that fault; on a host
installed from it, `passwd --user <the panel's account>` works around it.

**And a third time, with control panel 0.11.3.2**, whose sign-in page says why
a sign-in failed when the password was never the cause. A panel reached over
plain `http://` with an `https://` `AUTH_URL` drops its sign-in cookie, and every
attempt was reported as "Check the credentials" — the real reason, `MissingCSRF`,
was only in the service log. It now says the password was not checked and, on
plain HTTP, names the two `panel.env` lines that fix it for that address. The
third tarball (SHA-256 `50892fe6…df79c`, panel 0.11.3.1 at `4fb90c8`) is
otherwise the same; the gateway binary is unchanged in all four.

**Ship the control panel with it; the REST panel is not in this tarball.**
`panel/` is the control panel 0.11.3.2, matched to this gateway. The REST panel
has not changed since 0.11.0.0, carries no version check against the gateway,
and keeps running beside 0.11.3 as it is. A host that does not have it yet takes
it from the 0.11.0 tarball.

**With RabbitMQ, accepted work now survives a restart.** With
`smsg.queue.provider=rabbitmq`, a `/secure/sendbatch` batch is published whole
to `fireflo.batch.in` and answered only once the broker confirms it; it is split
into one message per recipient on `fireflo.batch` and each is acknowledged after
it is sent and its caller called back. A receipt on its way to a customer sits
on `fireflo.dlr.forward` until it is delivered, given up on, or its retry is
safely queued. Before this, both lived in memory and a restart lost them — a
10,000-message pilot restarted once lost 1,139 receipts. **The gateway declares
these queues itself; its broker user needs configure rights on its vhost, as it
already does for `fireflo.submit`.** A batch the broker cannot take is refused
with 503 rather than accepted into memory. Without a broker nothing changes:
batches and receipts run in memory as before.

**A restart no longer sends anyone a message twice.** Shutdown used to close the
broker connection while each batch consumer still held a message it had sent
but not acknowledged; after the restart the broker handed those out again. The
batch service now stops first, and waits up to 15 seconds for what is in hand
to be sent and acknowledged before the connection closes. Receipts keep going
onto the broker for as long as the SMPP sessions hand them in.

**Batches really do run side by side.** They ran one after another on a single
thread whatever `smsg.restapi.batch.concurrency` said, so a sendbatch customer
was held to one message per callback round trip — about 15 a second against a
real web application. Each now runs on its own thread, up to that setting
(default 4). **A sendbatch caller will see its messages leave faster, and its
callback endpoint called faster**, after this upgrade.

**Bulk callbacks, opt in, per account.** Name an account in
`smsg.callback.bulk.accounts` and its JSON receipts and batch results go as one
POSTed JSON array per address — up to `smsg.callback.bulk.max` items (500), or
`smsg.callback.bulk.linger.ms` after the first (200) — instead of one request
each. Measured on a 10,000-message pilot against a web application: 50 seconds
where one-per-request took about 190, in 91 requests instead of about 20,000.
Each receipt keeps its own retry ladder and callback record. **Turn it on only
for a receiver that accepts a JSON array**; the list ships empty, so nothing
changes until you name an account, and the kannel format is never batched. The
control panel 0.11.3.1 and later shows the three keys under Settings.

**JSON MO forwarding works from the native binary.** Every JSON MO forward from
a native gateway failed with "Failed to serialize MoContext to JSON" and retried
until it gave up; FORM forwards and the JVM build were unaffected.

The licence key compiled into the binary is unchanged, so no install upgrading
to 0.11.3 needs a new licence.

**0.11.0 CARRIES NO DATABASE MIGRATION.** From 0.10.0 it is a binary swap and
each panel's own installer. Coming from 0.9.x you still owe `V1.51.0`, described
under 0.10.0 below, and that is still the first thing to plan for.

**TWO WEBHOOK DEFAULTS CHANGE, and both change what a stock install does.** Read
these before upgrading a gateway that posts receipts anywhere:

- **A receipt target that resolves to a private, loopback or link-local address
  is now refused.** `smsg.webhook.private.targets` ships as `deny`; it was
  `allow`. The case `allow` existed for — posting receipts to an application on
  your own network — is the same case that let any customer's `dlr-url` reach
  whatever the gateway can reach, including this host's own management port or a
  cloud metadata endpoint, on a stock install. **If you post receipts inward, set
  the key to `allow` before you upgrade, or those calls stop.** An estate that
  set it explicitly is untouched. Where you can, name the permitted targets in
  egress firewall rules and leave this at `deny`: resolving a name and then
  connecting to it raises the cost of the attack rather than closing it.
- **`smsg.webhook.retry.interval.ms` keeps its name and its `120000` default and
  changes meaning**, from the wait between every attempt to the wait before the
  first one. Each wait after it doubles, held at an hour, and is drawn with full
  jitter. Ten attempts now span up to 5h 2m — about two and a half on average —
  where the flat reading gave up 18 minutes after the first failure and lost
  every receipt for an endpoint that was down over a lunchtime deploy. A first
  wait set longer than an hour is honoured rather than cut down to the cap.

**A 3xx from a customer's endpoint no longer counts as delivered.** We do not
follow redirects — `smsg.webhook.redirects` defaults to `never` — so a 301 meant
the customer got no payload, no retry, and a delivered receipt in their CDR. The
success window is 2xx on both the DLR and MO paths. **An endpoint that redirects
will now show retries and failures where it used to show successes**, which is
what was happening all along.

**Callbacks to one host are capped at ten in flight**, so a single slow endpoint
no longer absorbs threads and sockets without limit. A receipt waiting out a
retry holds no slot.

**Messages in flight when a vendor's socket dies are no longer lost.** A
`submit_sm` sits in the bind's send window until the vendor answers it; when the
socket died abruptly — peer killed, crashed, network dropped — the window went
with the session and those messages were lost outright: no retry, no CDR row, no
refund, no receipt. At a full window that is everything in flight at that
instant; staging reproduced 22 of 1,199. They are now drained back through the
vendor's normal nack handling, so `maxRetries` and the `status.*` lists decide
what happens to them exactly as they would for an expiry, with the usual unbilled
`cdr_submit` row for the dead attempt. Look for `message.vendor.inflight.reclaimed`
in the log. Two new keys document the quiet-vendor case beside it:
`request.tout` and `window.monitor.interval.millis`, both per vendor instance.

**Delivery receipts are written once, at the provider's answer.** The centrepiece
of this release, and a throughput fix as much as a correctness one. A row was
written at ingress before the provider id was known, then read back to link that
id in — and at rate the vendor's `submit_sm_resp` regularly beat our own write:
a measured 1,532,933 links of 2,777,015 accepted, 55% of the traffic, abandoned,
while the sustained rate sagged from 3,000/s to about 2,350/s on the write
amplification alone. State and correlation are now created together when the
provider id returns, so there is no link step and no race to retry. **If you
alert on `dlr.link.abandoned`, that warning is gone**, along with the link retry
behind it.

**Margin stops being a subtraction across two currencies.** In database mode
`app_rate_rule.currency` is a per-row column, so a customer can be priced in one
currency while the vendor is costed in another. The CDR recorded the customer's
currency on both sides — price arrives first, at ingress — so a USD cost was
stored, rendered and subtracted as though it were AUD. Cost and price now each
carry their own currency, and margin refuses when the two disagree rather than
reporting a number. **Margin over mixed-currency rules was wrong before this and
is worth re-reading.**

**A vendor removed from a weighted group no longer leaves its credit behind.**
Weighted credit is held per member inside the group, and the prune cleared only
the outer map, so a member removed and later added back resumed on the credit it
had left rather than starting level. The timing is what made it bite: a member's
credit is at its most negative immediately after it has won a round, which is
also when an operator is most likely to pull it out. Put back a week later, it
owed that debt before carrying a single message.

**Two hot paths get cheaper.** The sell-side rate merge is memoised, so REST
ingress stops rebuilding it per message — SMPP was never affected, it holds a
binding — and two per-message configuration reads on the SMPP path become cached
fields.

**Both panels are 0.11.0.0, and the control panel carries two fixes past that
stamp.** The session cookie is no longer marked `Secure` on a panel served over
plain http, which is what stopped sign-in working on one; and a sign-in link that
has already been used stops reporting success. **The control panel is worth
upgrading with this gateway if you serve it over http or use emailed sign-in
links.**

**This tarball corresponds to commits, not to a disk.** The packager used to
rsync each panel's working directory in, carrying whatever happened to be
uncommitted on the machine that built it; each panel is now staged with
`git archive HEAD`, and anything uncommitted is named in the build output rather
than shipped. `MANIFEST` records uncommitted changes in the gateway checkout that
built this binary: they were that packaging script itself, still being written.
No gateway or panel source was among them — the only commits between `18d449c`
and this build's own history touch `scripts/make-release` and `docs/`.

**0.10.0 CARRIED A DATABASE MIGRATION, and coming from 0.9.x it is still the
first thing to plan for.**
`V1.51.0` moves the gateway's own credit-reservation bookkeeping out of
`balance_ledger` into a table of its own, **deleting those rows** as it goes, and
adds a trigger that refuses `DELETE` on `balance_ledger` from then on. The point
is that the record of money becomes append-only: nothing in it can be removed,
by anybody, without deliberately disabling that trigger.

Nothing is lost that anybody computes money from — the rows it removes net to
zero and no balance is derived from them — and `balance + reserved` is unchanged
on every account. But migrations are **forward-only**, so the rollback path is a
restore rather than a reverse migration. **Take the backup before, not after.**
`fireflo-install update` runs it.

**0.10.0 MOVED TWO SHIPPED DEFAULTS, and both change behaviour on an estate
that never set them.** Read these before upgrading a busy gateway from 0.9.x:

- **A vendor group now actually fails over.** Its liveness test never fired when
  a vendor lost its connections, so traffic kept queueing on a dead carrier while
  a healthy one sat idle — measured at 2,837 messages piled up against 0 delivered
  to the alternative. If you run more than one vendor in a group, this is the
  release to take.
- **`maxRetries` ships as 3, not 1.** At 1 the first refusal failed the message,
  so nothing retryable was ever retried; a carrier throttling at peak cost a fifth
  of the traffic offered to it. Expect slightly more submit_sm per message and
  materially fewer lost ones. An estate that set the key explicitly is untouched.

**0.10.0 also made the SMPP ingress rate limit bind where it did not.**
`conf.maxRate` was
enforced per *session*, so a customer with four binds got four times their limit.
It is now per account, and a throttled submit is answered with a proper
`submit_sm_resp ESME_RTHROTTLED` rather than a `generic_nack` their client
probably ignored. **If you sell a rate, check what your customers were actually
getting before this** — some may be sending above their plan today.

**0.10.0 gave resellers credit transfers over the API.** `POST /secure/transfers` and two
companions let an account that holds others fund them, or take credit back, with
the gateway credentials it already has. See
[Moving credit to your accounts](https://docs.fireflo.au/developers/billing/credit-transfers).

**0.9.23 is withdrawn on capability** — installs running it are fine, and nothing
in it is dangerous.

**0.9.22 is different from the retirements above it, and worth reading before you
skip this paragraph.** Those were retired on capability — installs running them
were fine. 0.9.22's headline feature did not work:

- **its blocking could not be switched on at all** on a gateway that already
  existed, which is every gateway that was updated rather than freshly installed;
- **`--dry-run` wrote to the host** in that step, so a run meant to preview
  changes made them;
- **a reboot did not release a ban**, and a ban covers every port — so a mistake
  that locked you out of your own SSH stayed locked after a restart.

**If you took 0.9.22 for the blocking, take 0.9.23.** If you took it for the
`X-Forwarded-For` fix, you already have that and this is not urgent.

**0.9.23 makes it work.** `fireflo-install fail2ban` turns blocking on for an
install that already exists, without reinstalling; `--dry-run` writes nothing;
and a boot-time unit releases FireFlo's bans while leaving the host's own `sshd`
and `postfix` jails alone.

**Bans cover every port of the host, deliberately** — somebody working through
SMPP passwords has no business anywhere on the box. The cost is that a false
positive costs that address everything, so
**fill in `/etc/fireflo/fail2ban-ignore.conf` before you enable a jail**, and know
where your provider's console is. Changes to that file apply on the next attempt
with no reload, which is what you want when you are undoing a lockout.

**0.9.22 recorded every refused login, showed them, and could block the address.**
A refused SMPP bind, a refused API password and a refused panel sign-in now each
write one line to a log of their own; a new Security page in the control panel
shows all of them beside whoever fail2ban is currently blocking; and
`fireflo-install --with-fail2ban` ships the jails that do the blocking — **off by
default**, because it edits host security configuration and grants the panel one
narrow sudo rule.

**It carries a security fix worth taking on its own.** With proxy forwarding
enabled, the REST API read the **left-most** `X-Forwarded-For` entry. The common
nginx recipe appends rather than overwrites, so that entry is whatever the client
sent — meaning a credential's allowed-addresses list could be satisfied with a
forged header. It now counts from the right under `smsg.restapi.proxy.hops`
(default 1) and otherwise uses the socket address, which cannot be forged. An
estate behind a single proxy needs no change; behind a CDN and a proxy, set the
key to 2.

**One new log file**, `auth-failed.log`, on by default and empty unless somebody
is failing to log in. It is deliberately not governed by `QUARKUS_LOG_FILE_ENABLE`
— a gateway with file logging off would otherwise record nothing and leave jails
that look configured and protect nothing.

**Nothing blocks anybody until you pass `--with-fail2ban`**, and before you do,
fill in `/etc/fireflo/fail2ban-ignore.conf`: a ban is on an address, and an
address usually carries a whole customer.

**0.9.21 made Stop sending and Hold act on a listener's own traffic.** On every
earlier build both controls paused only the delivery receipts going back to
bound customers: a listener you had told to stop kept accepting submits and kept
sending them out. **Upgrade if you rely on either control on a listener.** After
this release, Stop sending accepts and parks — the message is charged, held
un-routed, and delivered once when you resume, with receipts flowing throughout
— while Hold refuses at the door with `ESME_RMSGQFUL` before any charge is
taken. On a vendor, Stop sending now also stops its retries, and the Hold toggle
is replaced by a **Restart** that re-dials the connection. Nothing else changes:
no migration, no new configuration keys, and a vendor carrying a `pause`
property is still honoured.

**0.9.20 was the performance release.** The audited fix set (0.9.17) plus the
receipt-store rework (0.9.19-0.9.20): the ten-minute 3,000 msg/s sustained run
now holds flat with a p99 under 20 ms and a receipt store a third of its former
size, refused SMPP binds are counted by reason on the metrics endpoint, and the
postpaid credit poll is an order of magnitude lighter. **One default moved**:
`smsg.dlr.correlation.days` is now `2` (was `3`); an estate that set the key
explicitly is untouched. **Do not downgrade past 0.9.19 with a live receipt
store** — the store format gained a value-stamp form older builds cannot read.

**Do not install 0.9.2 if you still have it.** It bundled the control panel
for the first time but placed the panel's installer where it cannot find the
panel source, so installing the panel from that tarball fails with a message
about the checkout not looking like the control panel. 0.9.3 is that fix; the
gateway half of 0.9.2 was sound.

**THE CONTROL PANEL IS INCLUDED**, at `panel/`, as source with its own
installer inside its own tree. The customer-facing REST panel was included from
0.9.11 to 0.11.0 and is not in 0.11.3, 0.11.4 or 0.11.5 (see above). Neither is required: the
gateway installs and runs without them.

The control panel is paired by version — its first three numbers name the
gateway release it was built against — and the one in this tarball is
**0.12.10.0**, so it matches the gateway beside it. A panel you already have is **not** touched by
upgrading the gateway from here; it is upgraded by its own installer.

**0.9.8 corrected what the registration endpoints report**, and that is worth
upgrading for. 0.9.7 added customer-facing registration — a caller holding
ordinary gateway credentials can ask for a sender ID or a message template over
`/secure/senders` and `/secure/templates`, and what they write is stored
**awaiting approval and is not enforced**.

But a registration an operator had **withdrawn** still reported itself as
`APPROVED` over that API, while the gateway refused its traffic. A customer
asking "can I send from this" was told yes and then refused. From 0.9.8 the API
reports a fourth state, `WITHDRAWN`, and only `APPROVED` means usable.

**Upgrade from 0.9.7 if you have enabled those endpoints for anyone.** If nobody
is calling them the correction is inert, and 0.9.7 is otherwise sound.

**0.9.11 carries NO database migration**, and nor did 0.9.10, 0.9.9, 0.9.8 or 0.9.7. From 0.9.6
onwards this is a binary swap and nothing else.

Coming from **0.9.5 or earlier you still owe `V1.47.0`**, which arrived in 0.9.6
and adds `cdr_submit.route_rule`; from **0.9.1 or earlier you also owe
`V1.46.0`**, which arrived in 0.9.3. Both columns are additive and nothing reads
them back to make a decision, so the migrations are quick and a rollback to the
previous binary keeps working against the migrated schema.
`fireflo-install update` handles them.

- **Never install 0.8.6.** It rejects every licence this server issues, and the
  symptom reads as a licensing fault rather than as a broken build.
- **0.8.7 and 0.8.8 work.** If you are running one, upgrade when convenient —
  neither is dangerous, and neither needs an emergency change. 0.8.7 grants
  itself a resettable trial window; 0.8.8 cannot release a licence, so a machine
  cannot be transferred without waiting out the tolerance window.

If you need to identify a build you already hold, read its key with the command
below and ask us — we keep the record even though the file is no longer offered.

## Which signing key a build trusts

Each gateway binary has one Ed25519 public key compiled into it and accepts
licences signed only by the matching private key. That key is not configurable
at runtime, by design — an install that could be told which key to trust could
be told to trust a key its holder generated.

So the question "will this build accept our licences?" is answered by reading
the key out of the binary:

```
strings -a gateway/fireflo-gateway | grep -o 'MCowBQYDK2VwAyEA[A-Za-z0-9+/=]*'
```

0.12.10 answers `MCowBQYDK2VwAyEA7cEZKZae5xBb8uwIgvCmxBzW7ceOKl0YiFE1AburdAI=`, and
that is the only key in it — unchanged since 0.8.9, so an install upgrading from
any of those needs no new licence. That is a public value; publishing it is safe and is
what makes a build identifiable. A mismatch here presents as licences being
rejected as MALFORMED, which reads like a fault in the licence server rather
than in the binary — the reason it is worth checking directly.

## What is not here

The private signing key is **not in this repository and must never be**, in any
form, in any commit, including history. See `.gitignore`.

**The REST panel is not in this tarball.** The control panel is, at `panel/`;
the REST panel 0.11.0.0 is in the 0.11.0 tarball, in this repository's history
at `42d506e`. Neither is needed to install or run the gateway, and neither is
touched by upgrading the gateway — each is installed and upgraded by its own
installer, which lives inside its own directory.
