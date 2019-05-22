[CockroachDB](https://www.cockroachlabs.com/) is partially supported by dcrdata.

CockroachDB (CRDB) is nearly compatible with PostgreSQL, but there are many notable differences.  Some tips for PostgreSQL users are listed on this page.

## Supported versions

CockroachDB v2.1.6 is supported.

The latest release (v19.1.0), has a bug affecting empty array inserts, but it is being fixed for a patch release: https://github.com/cockroachdb/cockroach/pull/37398

## Installation

Follow [the linked instructions to install the 2.1 series of the "Core" version](https://www.cockroachlabs.com/docs/v2.1/install-cockroachdb-linux.html) of CockroachDB.

Then start up a local cluster using your method of choice as described on https://www.cockroachlabs.com/docs/v2.1/start-a-local-cluster.html

## Useful queries

### Creating a user

```sql
create user dcrdata;
alter user dcrdata with password 'muhpasswerd';
```

### Create a database (unsafe)

```sql
create database dcrdata;
grant all on database dcrdata to dcrdata; -- too liberal for production!
```

### Connect to a database

```sql
use dcrdata;
```

### Drop a database

```sql
drop database dcrdata cascade;
```

### SERIAL

```sql
SET experimental_serial_normalization = sql_sequence;
```

### Disable WAL sync

2.1.x and earlier:

```sql
SET CLUSTER SETTING kv.raft_log.synchronize=false;
```

19.1.0 and later:

```sql
SET CLUSTER SETTING kv.raft_log.disable_synchronization_unsafe=true;
```