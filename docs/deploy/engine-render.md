---
title: Engine on Render
description: "Deploy the engine image to a Render web service and publish one of its two APIs."
sidebar:
  order: 6
---

Render runs the engine image as a web service. The free instance type works for a demo or a
staging engine.

:::tip[Faster]
[A template](templates.md) starts the engine and LyEve Console on Render with one button. This page
wires the engine image alone, by hand.
:::

:::tip[Best for]
- **A free engine for evaluation, staging or a low-traffic internal tool.**
:::

:::caution[What you give up]
- Render routes one public port per service, so the engine publishes the Admin API or the
  Content API, not both. For both, use [Railway](engine-railway.md) or [Fly.io](engine-fly.md).
- A free web service spins down after a period with no traffic. The next request waits for
  Render to start the container, then for the engine to start and connect to the database.
- A free web service has no persistent disk, so every start creates a new signing key and users
  sign in again. Refresh tokens also live in the engine's memory unless `CACHE_DRIVER=redis` and
  `REDIS_URL` point at a Redis. Without Redis, a new instance cannot renew a session, so users
  sign in again.
- All visitors share one rate limit, and a stranger's wrong passwords can keep everyone from
  signing in. [Rate limits](#rate-limits) says why, and what to use instead.
:::

## Before you start

- A Render account.
- A Postgres database. On [Supabase](database-supabase.md) or [Neon](database-neon.md), use the
  connection string each page recommends.

## Choose the API to publish

The engine serves two APIs, each on its own port:

| `PORT` | API | What you use it for |
|---|---|---|
| `3001` | Admin API | Create the first administrator, define content types, manage users and settings |
| `3002` | Content API | Read and write content from your sites and apps |

Render sends public traffic only to the port the `PORT` variable names. The image's built-in
health check probes that port too. Start with `PORT=3001`, because a new install needs the
Admin API to create its first administrator.

Do not run a second Render service from the image for the other port. Each service creates its
own signing key, so a token issued by one is refused by the other.

## Deploy

1. In Render, create a web service that deploys an existing image.
2. Enter the image `ghcr.io/lyeve-labs/lyeve-core:latest`. In production, pin a release tag
   instead. [Docker images](docker.md#images-and-tags) lists the tags.
3. Add the environment variables from [Secrets](#secrets), with `PORT` set to the API you chose.
4. Set the service's health check path to `/readyz`. [Health checks](#health-checks) says why.
5. Create the service.

Render pulls the image and starts the engine. The engine creates its tables in the database on
the first start.

## Secrets

Set these in the service's environment:

```text
DATABASE_URL=postgres://<user>:<password>@<host>:5432/<dbname>?sslmode=require
DATABASE_MAX_CONNECTIONS=5
JWT_SECRET=<openssl rand -hex 32>
ENCRYPTION_KEY=<a different openssl rand -hex 32>
LYEVE_AUDIT_HMAC_KEY=<a third openssl rand -hex 32>
RATE_LIMIT_RPS=100
SECURE_COOKIE=true
CORS_ORIGINS=https://your-app.example.com
PORT=3001
```

What each value is and where it comes from:

| Variable | Value |
|---|---|
| `DATABASE_URL` | The connection string from your Postgres provider |
| `DATABASE_MAX_CONNECTIONS` | The most connections the engine opens. The default is `25`, too many for a free database plan |
| `JWT_SECRET` | The output of `openssl rand -hex 32`, run on your own machine |
| `ENCRYPTION_KEY` | A second run of the same command. It must differ from `JWT_SECRET` |
| `LYEVE_AUDIT_HMAC_KEY` | A third run of the same command, exactly 64 hex characters |
| `RATE_LIMIT_RPS` | The most requests per second the engine accepts from one IP address. On this setup [all visitors count as one](#rate-limits) |
| `SECURE_COOKIE` | `true` marks cookies secure and sends browsers to HTTPS, which Render serves |
| `CORS_ORIGINS` | The web addresses of your browser apps that call the engine, separated by commas |
| `PORT` | `3001` for the Admin API or `3002` for the Content API |

The engine runs in production mode unless you set `APP_ENV=development`. In production mode it
refuses to start in these cases, among others:

- `JWT_SECRET`, `ENCRYPTION_KEY` or `LYEVE_AUDIT_HMAC_KEY` is empty.
- `ENCRYPTION_KEY` equals `JWT_SECRET`.
- `DATABASE_URL` signs in as the user `postgres`. Use the user your provider's page names.
- `SECURE_COOKIE` is not `true`.
- `RATE_LIMIT_RPS` is unset or `0`.
- `CORS_ORIGINS` contains `*`.

[Configuration](../reference/configuration.md#what-production-refuses) lists every check.

## Rate limits

Render's proxy passes each request to your service, so the engine sees the proxy's address and
not the visitor's. Every limit that counts by address then counts all visitors together:

- `RATE_LIMIT_RPS=100` allows 100 requests per second for everyone together. Most public routes,
  such as search and media reads, stop at
  [50 per second](../features/rate-limiting.md#give-a-public-route-its-own-limit).
- The [sign-in protections](../features/rate-limiting.md#the-sign-in-protections) allow five
  failed attempts for everyone together. After that everyone gets `429`, and one attempt comes
  back every 3 minutes. A stranger who keeps sending wrong passwords can keep everyone out.
- Five wrong passwords for one account lock it for everyone for up to 15 minutes. Its correct
  password then gets the same `401` as a wrong one.

Audit entries show the proxy's address too, and a rule that denies that address denies everyone
in the tenant.

If you stay on this setup, set `RATE_LIMIT_RPS` and `PUBLIC_RATE_LIMIT_GLOBAL` for the traffic of
all your visitors together. `PUBLIC_RATE_LIMIT_GLOBAL` takes a rate and a burst, such as
`200:400`. Neither changes the sign-in limits above.

Leave `TRUSTED_PROXIES` unset, even where another page suggests a private range. Render's
documentation names no range for its proxy. With a range that misses it, the engine redirects
every request except the health checks, so Render still shows the service as healthy.

To give each visitor a limit of their own, start a new install from
[the Render template](templates.md) instead. It puts a proxy in front of the engine that reads the
visitor's address from the `CF-Connecting-IP` header and passes it on. With
[`LYEVE_RUN`](templates.md#choose-what-is-public) set to `engine` or `content`, it runs without
LyEve Console. The template's resources on Render are paid, and it creates its own database and
keys.

Check the result from two networks, such as your computer and a phone on mobile data. Within three
minutes, send six sign-ins from one of them with an email address that has no account. The sixth
gets `429`, which LyEve Console shows as a wait. A sign-in to your own account from the other
network still works. If it gets `429` too, visitors still share one limit.

## Database

Free Postgres plans have tight connection limits. An engine that restarts after every
spin-down also reconnects each time, so keep `DATABASE_MAX_CONNECTIONS` small.
[Supported databases](index.md#supported-databases) lists the URL forms.

Render's own free Postgres suits a short trial only. It expires 30 days after you create it,
and Render deletes it with its data 14 days later unless you upgrade it. It has 1 GB of
storage and no backups, and a workspace holds one at a time. For a database that lasts, use
[Supabase](database-supabase.md), [Neon](database-neon.md) or [Aiven](database-aiven.md).

Whichever database you use, connect the engine as a user of its own, not the one the
provider created with the database. [Create a database user](database-user.md) has the SQL.

## Health checks

Set the service's health check path to `/readyz`. Both APIs serve `/healthz`, `/readyz` and
`/startup` without authentication. Do not use `/api/admin/health` or `/api/v1/health`. They
need authentication, so a check gets `401` and marks a healthy service down.
[Health endpoints](docker.md#health-endpoints) says what each one checks.

## Verify

Your service's address is on its page in Render, such as `https://your-service.onrender.com`.

With `PORT=3001`:

1. Ask the engine whether it needs setup:

   ```bash
   curl https://your-service.onrender.com/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   `"token_source":"log"` means the engine wrote a one-time setup token to its standard error.
   Once an administrator exists, the answer is `{"setup_required":false}`.
2. Open the service's logs in Render and search them for `setup_token`. The line looks like
   `setup_token=7e07d3eb...`, and the token is everything after the `=`. Each start prints a
   new token while no administrator exists, so after a spin-down use the newest line. To choose
   the token yourself, set `LYEVE_SETUP_TOKEN` to a value of 16 characters or more. The answer
   in step 1 then reads `"token_source":"env"`.
3. Create the first administrator with
   [step 2 of the quickstart](../getting-started/quickstart.md#2-create-the-first-administrator).
   Use your service's address where it shows `http://localhost:3001`.

With `PORT=3002`:

1. Ask for the engine's public signing keys:

   ```bash
   curl https://your-service.onrender.com/.well-known/jwks.json
   ```

   The engine answers with the key that verifies the tokens it issues:

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
   ```

   On a free instance, `x` and `kid` change after every start, because the engine creates a new
   key.

The first request after idle time is slow, and the next ones are fast until the service spins
down again. Part of that wait is Render starting the container. The rest is the engine's own
start, which it logs as `boot_ms` on its `serving` line.

## LyEve Console

This page sets up the engine alone. The console runs as its own service, from the image
`ghcr.io/lyeve-labs/lyeve-console`. [The console image](docker.md#the-console-image) lists its
settings and the routing it needs.
[Run the engine and the console together](../getting-started/engine-and-console.md) shows the
two side by side on one address.

## Next

- [Free-tier stack](free-tier-overview.md): the $0 recipe and its limits.
- [Production checklist](production-checklist.md): what to confirm before real traffic.
