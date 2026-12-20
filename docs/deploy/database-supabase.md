---
title: Database on Supabase
description: "Connect the engine to a free Supabase Postgres database through the session pooler or a direct connection."
sidebar:
  order: 9
---

Supabase offers a free managed PostgreSQL database. The engine needs only a standard Postgres
connection string and uses no Supabase feature beyond the database.

:::tip[Best for]
- **A free database for a demo or staging engine**, with backups and a dashboard handled for
  you.
:::

## Before you start

- A Supabase account with a project.
- Access to the project's SQL editor in the Supabase dashboard.

## Create the app user

The project comes with the user `postgres`, which Supabase gives admin rights. Give the
engine a role of its own. Open the project's **SQL Editor** in the Supabase dashboard and
run:

```sql
create role lyeve with login nosuperuser nocreatedb nocreaterole password '<a-strong-password>';
grant create on database postgres to lyeve;
grant usage, create on schema public to lyeve;
```

The engine creates its tables in the `public` schema, and one schema for each tenant you
add. [Create a database user](database-user.md) explains these rights and how to check
them.

Through the session pooler, a role you created signs in as its name, a dot and the project
ref, such as `lyeve.<project-ref>`. On a direct connection, it signs in as `lyeve` alone.

The engine runs in production mode unless `APP_ENV` says otherwise. In production mode it
refuses to start when the database user is `postgres`, and the error says the URL "uses
default/dev credentials". It accepts the pooler's `postgres.<project-ref>`, which still signs
in with admin rights, so use the role above in its place.

## Get the connection string

The Supabase dashboard offers three connection strings for each project:

| String | Host and port | Use it |
|---|---|---|
| Session pooler | `aws-0-<region>.pooler.supabase.com:5432`, user `<role>.<project-ref>` | Yes, from any engine host. |
| Direct connection | `db.<project-ref>.supabase.co:5432` | Only when your host can reach IPv6. |
| Transaction pooler | port `6543` | No. It is built for short-lived serverless clients. |

A pooler is a Supabase server that sits between the engine and the database and shares
connections out. `<project-ref>` is your project's id, the part of its dashboard URL after
`/project/`.

1. Open your project in the Supabase dashboard and click **Connect** at the top.
2. Copy the **Session pooler** string.
3. Replace the user with `lyeve.<project-ref>`, and the password placeholder with the
   role's password. URL-encode any character such as `@`, `:` or `/` in it.
4. Add `?sslmode=require` to the end.

The result looks like this, with the host Supabase showed you:

```text
postgres://lyeve.<project-ref>:<a-strong-password>@aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require
```

### Why the session pooler

The engine keeps its own pool of long-lived connections. While it applies its migrations at
startup, it holds a session lock. The transaction pooler hands each transaction to whichever
server connection is free, so it loses that lock. The session pooler gives each engine
connection a server connection of its own, so the lock holds.

## Secrets

Set the string as `DATABASE_URL` on the engine, through your host's secret store.

Keep `?sslmode=require`. Without it the driver may connect without TLS. A production engine then
logs a warning on every start that begins "DATABASE_URL sets no sslmode".

## Connection limits

The session pooler serves a fixed number of server connections. The dashboard's connection
pooling settings show this number as the pool size.

`DATABASE_MAX_CONNECTIONS` caps the engine's own pool, and its default is `25`. Set it well
under the pool size, such as `5`. A redeploy runs the old and new engine side by side for a
moment, and both pools must fit.

## Health checks

The engine serves `/readyz` and `/healthz` on both of its ports: `3001` for the admin API and
`3002` for the content API. Both answer `503` while the database cannot be reached.

Point your host's health check at `/readyz`, as each engine host page shows.

## Verify

1. Start the engine with `DATABASE_URL` set.
2. Ask for readiness on either port:

   ```bash
   curl https://<engine-url>/readyz
   ```

A `200` with `"status":"ok"` means the engine connected and applied its migrations:

```json
{"status":"ok","checked_at":"2026-12-19T12:26:38Z","checks":[{"name":"database","passed":true,"took":"43.4µs"},{"name":"disk","passed":true,"took":"6.64µs"},{"name":"goroutines","passed":true,"took":"490ns"},{"name":"pool_utilization","passed":true,"took":"1.07µs"},{"name":"plugins","passed":true,"took":"17.94µs"}]}
```

Each entry in `checks` is one test the engine ran. While the database cannot be reached, the
engine answers `503`, `status` reads `"degraded"`, and the `database` entry shows
`"passed":false`.

## Next

- [Database on Neon](database-neon.md): another free managed Postgres.
- [Free-tier stack](free-tier-overview.md): the $0 recipe with an engine host.
- [Run the engine and LyEve Console together](../getting-started/engine-and-console.md): the console in front of the engine, on one address.
- [Supported databases](index.md#supported-databases): why SQLite, Turso and libSQL are not an
  option.
