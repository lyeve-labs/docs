---
title: Engine on Railway
description: "Deploy the engine image to Railway and publish both of its APIs from one service."
sidebar:
  order: 7
covers:
  api: ["GET /.well-known/jwks.json", "GET /api/admin/setup"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

Railway runs the engine as a service built from a Docker image. One service can publish both
engine ports, each on its own domain. New accounts get a one-time trial credit. After that,
Railway charges a monthly plan fee plus the resources the service uses. A service keeps running
unless you turn on Railway's Serverless setting, which lets it sleep. Check Railway's current
pricing before you leave it unattended.

:::tip[Faster]
[A template](templates.md) starts the engine and LyEve Console on Railway with five short steps. This page
wires the engine image alone, by hand.
:::

:::tip[Best for]
- **Both APIs public from one service**, each on its own domain.
- **An engine that stays warm**, with a Railway volume for the signing key.
:::

## Before you start

- A Railway account and a project.
- A database. A Railway Postgres service in the same project works, or
  [Supabase](database-supabase.md) or [Neon](database-neon.md).

The engine serves two APIs, each on its own port:

| Port | API | What you use it for |
|---|---|---|
| `3001` | Admin API | Create the first administrator, define content types, manage users and settings |
| `3002` | Content API | Read and write content from your sites and apps |

## Deploy

1. In the project, add a service from the Docker image `ghcr.io/lyeve-labs/lyeve-core:latest`.
   In production, pin a release tag instead. [Docker images](docker.md#images-and-tags) lists
   the tags.
2. Add the variables from [Secrets](#secrets) to the service's variables.
3. Attach a volume to the service with the mount path `/var/lib/lyeve`. The engine keeps its
   signing key there, the key that signs every sign-in token.
4. In the service's settings, under **Networking**, generate a public domain and pick port
   `3001`. This is the Admin API domain.
5. Generate a second domain and pick port `3002`. This is the Content API domain.
6. Set the service's health check path to `/readyz`. [Health checks](#health-checks) says why.
7. Deploy the service.

Railway pulls the image and starts the engine. The engine creates its tables in the database
on the first start.

Without the volume, every redeploy creates a new signing key, and every token issued before it
stops working. The volume keeps the key, but not the sessions. Refresh tokens, which renew a
sign-in, live in the engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a
Redis. Without one, a redeploy signs everyone out once their access token expires. An access
token lasts 15 minutes by default.

## Secrets

Set these in the service's variables:

```text
DATABASE_URL=postgres://<user>:<password>@<host>:5432/<dbname>?sslmode=require
JWT_SECRET=<openssl rand -hex 32>
ENCRYPTION_KEY=<a different openssl rand -hex 32>
LYEVE_AUDIT_HMAC_KEY=<a third openssl rand -hex 32>
RATE_LIMIT_RPS=100
SECURE_COOKIE=true
CORS_ORIGINS=https://your-app.example.com
RAILWAY_RUN_UID=0
PORT=3002
```

Run `openssl rand -hex 32` three times, and give each of the three keys its own value.

| Variable | What it does |
|---|---|
| `DATABASE_URL` | Where the engine's database is. [Database](#database) says which form to use |
| `JWT_SECRET` | The fallback token signing secret. The engine refuses to start without it |
| `ENCRYPTION_KEY` | Encrypts the data the engine stores. At least 32 characters, and different from `JWT_SECRET` |
| `LYEVE_AUDIT_HMAC_KEY` | Keys the audit log's hash chain. Exactly 64 hex characters |
| `RATE_LIMIT_RPS` | The most requests per second one IP address may send |
| `SECURE_COOKIE` | Marks cookies Secure and redirects plain HTTP to HTTPS |
| `CORS_ORIGINS` | The origins of the browser apps that call the engine, comma-separated |
| `RAILWAY_RUN_UID` | Runs the container as root, so the engine can write to the volume |
| `PORT` | The port Railway sends its health check to |

The engine runs in production mode, and production refuses to start without the first six
variables. [Configuration](../reference/configuration.md#what-production-refuses) lists every
check.

The engine runs as the non-root user `65532`. Railway documents that a non-root image cannot
write to an attached volume, and `RAILWAY_RUN_UID=0` is its fix. Without it the engine cannot
write its signing key, and in production it then refuses to start.

Railway checks health on the port that `PORT` names. When you do not set it, Railway picks a
port of its own, and the engine does not listen there. The engine listens on `3001` and `3002`,
so set `PORT` to one of them. Otherwise the health check answers `service unavailable` and the
deploy fails.

## Database

For a Railway Postgres service, use the internal connection string Railway generates. It
stays on Railway's network. Use the public one only when something outside Railway reaches the
database. [Supported databases](index.md#supported-databases) lists the URL forms.

Railway generates the database's user and shows it as `PGUSER` on the database's
**Variables** tab. Give the engine a user of its own instead:

1. Connect to the database as `PGUSER` with a SQL client.
2. Run the PostgreSQL block in [Create a database user](database-user.md#postgresql).
3. Build `DATABASE_URL` from the internal connection string, with the new user and its
   password in place of `PGUSER` and `PGPASSWORD`.

Production refuses the database user `postgres`, so this step is required when `PGUSER`
reads `postgres`.

## Health checks

Use `/readyz` as the health check path. Both ports serve `/healthz`, `/readyz` and `/startup`
without authentication. `/readyz` answers `200` once the engine is ready to take traffic.

Do not use `/api/admin/health` or `/api/v1/health`. They need authentication, so a health check
gets `401` there and marks a healthy service down.
[Health endpoints](docker.md#health-endpoints) says what each probe checks.

## Verify

Fetch the signing keys from the Content API domain, and the setup state from the Admin API
domain:

```bash
curl https://<content-api-domain>/.well-known/jwks.json
curl https://<admin-api-domain>/api/admin/setup
```

The first call answers the public key that checks sign-in tokens:

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
```

On a new install, the second call answers:

```json
{"setup_required":true,"token_source":"log"}
```

`setup_required` is `true` until the first administrator exists. `token_source` says where the
setup token is. The setup token is a one-time password for creating that first account:

- `log`: the engine wrote it to its standard error. Open the service's logs in Railway and
  search for `setup_token`. The line reads `setup_token=7e07d3eb...`, and the token is the
  48 characters after the `=`.
- `env`: you set it yourself in the `LYEVE_SETUP_TOKEN` variable.

The [quickstart](../getting-started/quickstart.md#2-create-the-first-administrator) continues
from step 2. Use your Admin API domain in place of `http://localhost:3001`.

## LyEve Console

This page sets up the engine alone. The console runs as its own service, from the image
`ghcr.io/lyeve-labs/lyeve-console`. [The console image](docker.md#the-console-image) lists its
settings and the routing it needs.
[Run the engine and the console together](../getting-started/engine-and-console.md) shows the
two side by side on one address.

## Next

- [Engine on Fly.io](engine-fly.md): another host that publishes both APIs.
- [Production checklist](production-checklist.md): what to confirm before real traffic.
