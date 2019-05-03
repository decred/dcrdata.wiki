CockroachDB is partially supported by dcrdata.

CockroachDB (CRDB) is nearly compatible with PostgreSQL, but there are many notable differences.  Some tips for PostgreSQL users are listed on this page.

## Creating a user

```sql
create user dcrdata;
alter user dcrdata with password 'muhpasswerd';
```

## Create a database (unsafe)

```sql
create database dcrdata;
grant all on database dcrdata to dcrdata; -- too liberal for production!
```

## Connect to a database

```sql
use dcrdata;
```

## Drop a database

```sql
drop database dcrdata cascade;
```

## SERIAL

```sql
SET experimental_serial_normalization = sql_sequence;
```
