---
title: Database on Aiven
description: "Connect the engine to Aiven's free PostgreSQL plan with a user of its own, and size its pool for the plan's 20 connections."
sidebar:
  order: 11
---

Aiven offers a free PostgreSQL plan with no time limit. The engine treats it as a plain
Postgres server, so you need a user for the engine and its connection string.

:::tip[Best for]
- **A free database that does not sleep** for a demo or staging engine.
:::

:::caution[What you give up]
The free plan has 1 CPU, 1 GB of memory, 1 GB of storage and 20 connections, with no
connection pooling. Aiven may power off a free service that sees no activity, and it tells
you first. Aiven also chooses the cloud and the region.
:::

## Before you start

- An Aiven account with a free PostgreSQL service. Free services need no payment card.
- The service's **Service URI**, from the service's overview page in the Aiven console. It
  signs in as `avnadmin`, the administrator Aiven creates with the service.
- `psql` on your machine, or another SQL client.

## Create the app user

`avnadmin` is not a superuser, because Aiven gives no one superuser access. It can create
databases and roles, so it can create the engine's own. Connect with the Service URI:

```bash
psql '<service-uri>'
```

Then run:

```sql
CREATE ROLE lyeve WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<a-strong-password>';
GRANT lyeve TO avnadmin;
CREATE DATABASE lyeve OWNER lyeve;
```

The second line lets `avnadmin` hand the new database to the role. As its owner, `lyeve`
holds every right the engine needs in it. [Create a database user](database-user.md)
explains those rights and how to check them.

## Get the connection string

Take the Service URI and replace three parts of it: the user `avnadmin` with `lyeve`, its
password with the role's password, and the database name after the port with `lyeve`. Keep
`sslmode=require`. The result has this shape:

```text
postgres://lyeve:<a-strong-password>@<service-host>:<port>/lyeve?sslmode=require
```

Set it as `DATABASE_URL` on the engine, through your host's secret store.

## Connection limits

The free plan allows 20 connections, and Aiven keeps up to six of them for its own
management and monitoring. About 14 remain for the engine.

`DATABASE_MAX_CONNECTIONS` caps the engine's pool, and its default is `25`, more than the
plan allows. A redeploy runs the old and the new engine side by side for a moment, and both
pools must fit. Set it to `7` or lower:

```text
DATABASE_MAX_CONNECTIONS=7
```

The free plan has no pooler, so the engine connects to the server directly, which is what
it needs.

## Verify

1. Start the engine with `DATABASE_URL` and `DATABASE_MAX_CONNECTIONS` set.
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
- [Free-tier stack](free-tier-overview.md): the $0 recipe with an engine host.
- [Database on Neon](database-neon.md) and [Supabase](database-supabase.md): other free
  managed Postgres.
