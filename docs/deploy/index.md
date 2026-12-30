---
title: Choose where to run LyEve
description: "Compare the hosts LyEve runs on, pick a supported database, and find the step-by-step guide for each one."
sidebar:
  order: 1
---

LyEve ships as two container images. You run each one on a host of your choice, next to a
database you provide.

| Image | What it is | Port inside the container |
|---|---|---|
| `ghcr.io/lyeve-labs/lyeve-core` | The engine. It serves the Admin API and the Content API | `3001` (Admin API), `3002` (Content API) |
| `ghcr.io/lyeve-labs/lyeve-console` | LyEve Console, the web screens for administrators. Its Node server calls the engine for the browser | `3002` |

The Admin API is where you manage content types, users and settings. The Content API is
where your sites and apps read and write entries. [Concepts](../concepts/index.md) explains
each one.

The engine is a long-running server. It keeps a pool of database connections open and holds
the key that signs sign-in tokens. It also updates its database tables each time it starts.
A platform that starts a process per request cannot host it. Vercel Functions, Cloudflare
Workers and Netlify Functions are such platforms.

## Start from a template

[Deploy from a template](templates.md) starts the engine and LyEve Console with a button on Render,
DigitalOcean, Google Cloud Run or Azure, one command on AWS, or one script on any Ubuntu server.
Most templates bring a database too. The guides below wire the images by hand.

## Compare the hosts

| Host | Best for | What you give up | Guide |
|---|---|---|---|
| A template | A running LyEve in a few minutes, on ten hosts | One replica | [Templates](templates.md) |
| Docker | Trying LyEve, or one server you manage yourself | You wire the database, the proxy and TLS | [Docker images](docker.md) |
| Docker Compose | The whole stack on one server: engine, console, Postgres and TLS | One machine, so no failover | [Docker Compose](docker-compose.md) |
| Kubernetes | Several replicas, rolling deploys and a cluster you already run | More than one replica needs Redis, an S3 bucket and a shared signing key | [Kubernetes](kubernetes.md) |
| Google Cloud Run | An engine that scales to zero and bills per request | One API per service, cold starts, and a new signing key per instance | [Cloud Run](engine-cloud-run.md) |
| Fly.io | Both APIs public from one small Machine | Usage is billed, and the Admin API answers on port 8443. A Machine start signs everyone out unless a volume keeps the signing key and a Redis keeps the sessions | [Fly.io](engine-fly.md) |
| Railway | Both APIs from one service, with a volume for the signing key | No lasting free plan, usage is billed | [Railway](engine-railway.md) |
| Render | A free engine for a demo or staging | One API per service, and a free service spins down and signs everyone out | [Render](engine-render.md) |
| Free-tier stack | An engine and a database at $0 a month | Cold starts, tight connection limits, and no free host for the console | [Free-tier stack](free-tier-overview.md) |
| Stateless mode | A webhook relay in one container, with no database | No console, one tenant, and nothing kept across a restart | [Stateless mode](stateless-mode.md) |

:::tip[Not sure?]
- **Evaluating on a laptop:** [Docker Compose](docker-compose.md) runs everything, the console included.
- **Production on one server:** Docker Compose with your own Postgres backups.
- **Production with failover:** [Kubernetes](kubernetes.md), and read
  [Scaling](../scaling/index.md) first.
- **Spending nothing:** the [free-tier stack](free-tier-overview.md), for a demo or staging.
:::

## Supported databases

The engine stores everything in one database. You give it the address in the `DATABASE_URL`
setting. The engine picks the database type from the start of that URL, its scheme, and
creates its tables on first start.

| Database | `DATABASE_URL` form |
|---|---|
| PostgreSQL 15 to 18 | `postgres://user:pass@host:5432/lyeve?sslmode=require` (or `postgresql://`) |
| MySQL 8.0.14 or later, or 8.4 | `mysql://user:pass@tcp(host:3306)/lyeve`, with the host in `tcp(...)` |
| SQL Server 2019 or later, and Azure SQL | `sqlserver://user:pass@host:1433?database=lyeve` |

On MySQL, the engine gives an empty database the `utf8mb4_unicode_ci` collation. It also adds
`parseTime=true` to the URL itself. See
[What the engine sets on MySQL](../getting-started/installation.md#what-the-engine-sets-on-mysql).

SQL Server needs read committed snapshot isolation turned on before it takes traffic. The
engine does not turn it on for you. When it is off, the engine logs the `ALTER DATABASE`
statement that turns it on. See [Installation](../getting-started/installation.md).

Use a dedicated database user that holds rights on its own database only. No database needs
a superuser:

| Database | The engine's user needs |
|---|---|
| PostgreSQL | To own its database, or CREATE on the database and on the `public` schema |
| MySQL | ALL on its own database, and ALL on `` `tenant\_%`.* `` when you add tenants |
| SQL Server | `db_owner` of its own database |

[Create a database user](database-user.md) has the SQL that creates the user on each database
and the query that checks it. The engine runs in production mode unless `APP_ENV` is set to
`development`. In production mode it refuses to start as `postgres` on PostgreSQL, `root` on
MySQL or `sa` on SQL Server.

The blog has a guide for each database, from creating it and its user to the first start:
[PostgreSQL](https://lyeve.com/blog/headless-cms-on-postgresql/),
[MySQL](https://lyeve.com/blog/headless-cms-on-mysql/) and
[SQL Server](https://lyeve.com/blog/headless-cms-on-sql-server/).

### SQLite, Turso and libSQL are not supported

The engine reads any URL whose scheme is not one of the above as PostgreSQL. A URL for SQLite,
Turso or libSQL therefore fails to connect, and the engine does not start. For a free database
with no server to run, use managed Postgres instead:

- [Supabase](database-supabase.md): free managed Postgres.
- [Neon](database-neon.md): free serverless Postgres that suspends when idle.
- [Aiven](database-aiven.md): free managed Postgres that does not sleep, with 20 connections.
- [Azure SQL](database-azure-sql.md): a free SQL Server database with a monthly allowance.

Each is a `DATABASE_URL` value and nothing more. For an engine with no database at all, see
[Stateless mode](stateless-mode.md).

### Hosts that cannot run LyEve

These hosts speak the PostgreSQL protocol, but each lacks something the engine relies on:

- **CockroachDB:** `pg_try_advisory_lock` reports success without taking a lock, as its
  [PostgreSQL compatibility page](https://docs.cockroachlabs.com/docs/stable/postgresql-compatibility)
  says. The engine takes that lock so that two engines never update the tables at once.
- **Nile:** it supports no triggers and no user-defined functions, as its
  [compatibility page](https://www.thenile.dev/docs/postgres/postgres-compatibility) says.
  The engine creates both when it starts.

A poor fit for production:

- **Prisma Postgres:** every credential has full access to its database, and none can be
  narrowed, as its
  [direct connections page](https://www.prisma.io/docs/postgres/database/direct-connections)
  says. The engine cannot get a user of its own there.

## The console needs a server, not Vercel or Cloudflare Pages

The console is a long-running Node server. It ships as the container image
`ghcr.io/lyeve-labs/lyeve-console`, and its source is public in
[`lyeve-console`](https://github.com/lyeve-labs/lyeve-console). Vercel and Cloudflare Pages run
neither a container image nor a long-running server, so neither runs the console as it ships.

Run the image as its own service on a host that runs containers. Then give it two settings
that say where the engine is:

- `CORE_INTERNAL_URL`: the base URL that takes every `/api` call from the console's server.
  It must route `/api/admin` to the engine's port `3001` and every other `/api` path to port
  `3002`.
- `CORE_API_INTERNAL_URL`: the base URL for the Content API calls the console's API reference
  page runs. Set it to the same URL. The console refuses to start when it is unset or names
  the console itself.

A small proxy inside your network gives both settings one URL. Never point them at the
console's own public address. Two guides set this up:

- [Docker Compose](docker-compose.md): the engine, the console, Postgres and a TLS proxy on one
  host.
- [Kubernetes](kubernetes.md): the same images on a cluster, routed with the Gateway API.

[The console image](docker.md#the-console-image) lists the console's settings.

## Before go-live

- [Production checklist](production-checklist.md): every setting to confirm, one line each.
- [Configuration](../reference/configuration.md): every variable and its default.
- [Scaling](../scaling/index.md): more than one replica, Redis and load shedding.
