---
title: Database on Neon
description: "Connect the engine to a free Neon Postgres database and pick the right connection string. Plan for compute that suspends when idle."
sidebar:
  order: 10
---

Neon offers a free serverless PostgreSQL database. The engine treats it as a plain Postgres
server, so the only thing to set up is the connection string.

:::tip[Best for]
- **A free database for a demo or staging engine**, with no server to run.
- **Branching a copy of the data** for a test environment, which Neon does on its side.
:::

:::caution[What you give up]
Neon's free plan suspends the database after a period with no queries. The data stays, but the
first query after that waits for it to resume. On an engine host that also spins down, the
first request after idle time pays for both.
:::

## Before you start

- A Neon account with a project. Neon creates a database and an owner role with each project,
  such as `neondb` and `neondb_owner`.
- `psql`, or the **SQL Editor** in the Neon console.

## Create the app user

The owner role Neon creates is a member of `neon_superuser`, so it can create roles and
databases. Give the engine a role of its own, with rights on its database only. Connected as
the owner role, in the SQL Editor or with `psql`, run:

```sql
CREATE ROLE lyeve WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<a-strong-password>';
GRANT CREATE ON DATABASE neondb TO lyeve;
GRANT USAGE, CREATE ON SCHEMA public TO lyeve;
```

Replace `neondb` with your database's name. Two things differ from a role you create in the
Neon console:

- A role created with SQL does not join `neon_superuser`. It starts with the rights a new
  role has on any Postgres server, and the grants above add what the engine needs.
- Neon refuses a password with less than 60 bits of entropy. The output of
  `openssl rand -base64 24 | tr '+/' '-_'` has 192.

[Create a database user](database-user.md) explains these rights and how to check them.

The engine runs in production mode unless `APP_ENV` says otherwise. In production it refuses to
start as `postgres`, and the start fails with a message that the URL "uses default/dev
credentials".

## Get the connection string

1. Open your project in the Neon console and select **Connect**.
2. Pick the database.
3. Turn off **Connection pooling**. The host in the string loses its `-pooler` suffix, which
   marks the direct string.
4. Copy the string, and put `lyeve` and its password in place of the role and password it
   shows. It has this shape:

   ```text
   postgresql://lyeve:<a-strong-password>@<endpoint>.<region>.aws.neon.tech/<dbname>?sslmode=require
   ```

   The engine accepts the string as Neon prints it, with `postgresql://` or `postgres://` at
   the start. Keep every parameter after the `?`.

The engine needs the direct string. The pooled one runs in transaction mode, which hands each
transaction to whichever server connection is free. The engine keeps its own pool of long-lived
connections. While it applies migrations at startup, it holds a session lock, and a
transaction-mode pooler does not keep that lock.

## Secrets

Set the string as `DATABASE_URL` on the engine, through your host's secret store. The string
carries the role's password, so keep it out of every file you commit.

Neon requires TLS, so keep `sslmode=require` in the string. In production the engine logs a
warning at every start when `sslmode` is missing or set to `disable`, `allow` or `prefer`.

## Connection limits

`DATABASE_MAX_CONNECTIONS` caps the connections the engine opens. The default is `25`.

Set it small, such as `5`. During a redeploy the old and the new engine run side by side, and
together they have to stay under your Neon compute's connection limit. The engine logs a warning
at start when its pool takes more than a third of the connections the database accepts.

## Health checks

The engine answers two probes on its API and admin addresses:

- `/readyz`, the readiness probe, answers `200` when the engine is ready. It answers `503` while
  the engine is still starting and while the database cannot be reached.
- `/healthz`, the liveness probe, checks only the database. It answers `503` while the database
  cannot be reached.

Each probe gives up after 5 seconds. A host that restarts the container on a failed liveness
check may restart it while Neon resumes. Give the check a grace period of at least the time
Neon takes to resume.

A restart also signs everyone out once their access token expires. An access token lasts
15 minutes by default, set by `JWT_EXPIRY_SECS`. The engine keeps refresh tokens in its own
memory, so a restart loses them. Set `CACHE_DRIVER=redis` and `REDIS_URL` to a Redis to keep
them across restarts.

## Verify

1. Start the engine with `DATABASE_URL` set.
2. Ask it for readiness. `<engine-url>` is the public address your host gives the engine.

   ```bash
   curl https://<engine-url>/readyz
   ```

3. Read the answer. A ready engine answers `200` with `"status":"ok"`:

   ```json
   {
     "status": "ok",
     "checked_at": "2026-12-19T12:26:17Z",
     "checks": [
       {"name": "database", "passed": true, "took": "49.21µs"},
       {"name": "disk", "passed": true, "took": "6.66µs"},
       {"name": "goroutines", "passed": true, "took": "1.09µs"},
       {"name": "pool_utilization", "passed": true, "took": "600ns"},
       {"name": "plugins", "passed": true, "took": "17.31µs"}
     ]
   }
   ```

   `"status":"ok"` means the engine connected to Neon and applied its migrations. `checks`
   lists each check the engine ran, and the list can differ on your install.

If the answer is `503`, read `status`:

- `"starting"` means the engine has not finished starting. Ask again after a few seconds.
- `"degraded"` means a check failed. The failed check carries `"passed": false` and an `error`,
  such as `"database unavailable"` when the engine cannot reach Neon.

If the first request after idle time is slow, check whether the container, Neon's compute, or
both were resuming.

## Next

- [Database on Supabase](database-supabase.md): another free managed Postgres.
- [Free-tier stack](free-tier-overview.md): the $0 recipe with an engine host.
- [Run the engine and LyEve Console together](../getting-started/engine-and-console.md): the console in front of the engine, on one address.
- [Supported databases](index.md#supported-databases): why SQLite, Turso and libSQL are not an
  option.
