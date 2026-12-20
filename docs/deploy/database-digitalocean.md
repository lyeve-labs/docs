---
title: Database on DigitalOcean
description: "Connect the engine to a DigitalOcean managed PostgreSQL or MySQL cluster as a user of its own, not doadmin."
sidebar:
  order: 13
---

DigitalOcean runs managed PostgreSQL and MySQL clusters. The engine treats each as a plain
server of its kind, so you need a user for the engine and its connection string.

:::caution[What you give up]
DigitalOcean has no free plan for managed databases. The smallest PostgreSQL or MySQL
cluster has 1 vCPU and 1 GiB of memory, and is billed by the hour.
:::

## Before you start

- A DigitalOcean managed PostgreSQL or MySQL cluster.
- The cluster's connection details from its **Overview** page in the control panel: the
  host, the port and the password. They sign in as `doadmin`, the user DigitalOcean creates
  with the cluster. It has full access to every database you create.
- Your engine host and your own machine in the cluster's trusted sources.
- `psql` or `mysql` on your machine.

## Create the app user on PostgreSQL

`doadmin` is not a superuser, because managed PostgreSQL gives no one superuser access. It
can create roles and databases. Connect as `doadmin` with the connection string from the
control panel, then run:

```sql
CREATE ROLE lyeve WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<a-strong-password>';
GRANT lyeve TO doadmin;
CREATE DATABASE lyeve OWNER lyeve;
```

The second line lets `doadmin` hand the new database to the role. Then connect the engine
as that role:

```text
DATABASE_URL=postgres://lyeve:<a-strong-password>@<cluster-host>:<port>/lyeve?sslmode=require
```

## Create the app user on MySQL

`doadmin` can create users and grant them rights with SQL, but DigitalOcean lets you create
no second admin user. Connect as `doadmin`, then run:

```sql
CREATE DATABASE lyeve;
CREATE USER 'lyeve'@'%' IDENTIFIED BY '<a-strong-password>';
GRANT ALL PRIVILEGES ON lyeve.* TO 'lyeve'@'%';
GRANT ALL PRIVILEGES ON `tenant\_%`.* TO 'lyeve'@'%';
```

Then connect the engine as that user:

```text
DATABASE_URL=mysql://lyeve:<a-strong-password>@tcp(<cluster-host>:<port>)/lyeve?tls=true
```

`tls=true` encrypts the connection and checks the cluster's certificate against the
authorities your engine host trusts. If the check fails because the certificate comes from
DigitalOcean's own authority, `tls=skip-verify` still encrypts the connection but does not
check the certificate.

DigitalOcean requires a primary key on every MySQL table by default, and the engine gives
every table one, so you need not change that setting.

[Create a database user](database-user.md) explains the rights on each database and how to
check what a user holds.

## Connection limits

`DATABASE_MAX_CONNECTIONS` caps the engine's pool, and its default is `25`. A small cluster
accepts few connections, and a redeploy runs the old and the new engine side by side for a
moment. Keep both pools under the cluster's limit, which the cluster's settings show. The
engine logs a warning at start when its pool takes more than a third of the connections the
database accepts.

## Verify

1. Start the engine with `DATABASE_URL` set.
2. Ask the Admin API whether setup is needed:

   ```bash
   curl https://<admin-api-url>/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   The answer means the engine connected as `lyeve` and created its tables.

## Next

- [Create a database user](database-user.md): the rights the engine needs on each database.
- [Production checklist](production-checklist.md): every setting to confirm before go-live.
