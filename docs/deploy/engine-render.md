---
title: LyEve on Render
description: "Deploy the engine, LyEve Console and a Postgres database to Render from one Blueprint, with both APIs and the console on one address."
sidebar:
  order: 6
---

Render deploys the whole of LyEve from a Blueprint: the engine, LyEve Console and a Render
Postgres database. The console and both engine APIs share one HTTPS address. The Blueprint is
public in [`lyeve-render`](https://github.com/lyeve-labs/lyeve-render).

[Deploy to Render](https://render.com/deploy?repo=https://github.com/lyeve-labs/lyeve-render)

:::tip[Best for]
- **A complete install on a managed host, the console included, with no server to run.**
:::

:::caution[What you give up]
- Every resource the Blueprint creates is on a paid plan. Render bills them until you delete
  them, and [Render's pricing](https://render.com/pricing) lists what each costs.
- One engine instance on one disk, so no failover. For more than one replica, see
  [Scaling](../scaling/index.md).
:::

## What it creates

| Resource | What it is |
|---|---|
| `lyeve` | A web service and the public address. It sends `/api/admin` to the Admin API, the rest of `/api` and `/.well-known` to the Content API, and every other path to LyEve Console |
| `lyeve-engine` | A private service that runs the engine, with a 1 GB disk |
| `lyeve-console` | A private service that runs LyEve Console |
| `lyeve-db` | Render Postgres 16, reachable over private connections only |

The engine keeps its signing key and uploaded media on the disk, so a redeploy keeps the key.
Refresh tokens live in the engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point at
a Redis, so a redeploy of `lyeve-engine` still signs everyone out once their access token
expires, 15 minutes by default.

## Before you start

- A Render account with a payment method.
- `openssl` on your machine.

## Deploy

1. Run `openssl rand -hex 32` and keep the 64 characters it prints.
2. Open [Deploy to Render](https://render.com/deploy?repo=https://github.com/lyeve-labs/lyeve-render).
   Render lists the four resources and asks for `LYEVE_AUDIT_HMAC_KEY`. Paste the value from
   step 1. Render generates every other secret.
3. Wait until all four resources are live, then open the `lyeve` service's URL. It shows the
   setup page.

`https://<your lyeve URL>/readyz` answers `{"status":"ok", ...}` once the engine is ready.

## Create the first administrator

The setup page asks for a one-time setup token. The engine writes it to its standard error at
first start, and the `lyeve-engine` service's logs show standard error. Search them for
`setup_token`, then enter that token with your email and a password. That account is the first
administrator, and the console signs you in. The
[quickstart](../getting-started/quickstart.md#4-define-a-content-type) continues from defining
a content type.

## After you deploy

- **Your own domain.** Add it to the `lyeve` service. Then set `LYEVE_CONSOLE_URL`,
  `LYEVE_BASE_URL` and `CORS_ORIGINS` on `lyeve-engine` to `https://` and the new name.
- **Your sites.** Add each origin that calls the API from a browser to `CORS_ORIGINS`,
  separated by commas.
- **A license key.** Set `LYEVE_LICENSE_KEY` on `lyeve-engine` to turn on paid features.
  [What a license adds](../concepts/licensing-and-tiers.md#what-a-license-adds) lists them.
- **Upgrades.** The Blueprint pins one engine release and one console release. A push to its
  repository redeploys nothing. When the repository moves to newer releases, choose
  **Manual Deploy > Deploy latest commit** on `lyeve-engine` and on `lyeve-console`. Neither
  upgrades on its own.

## The engine alone on a free web service

A free Render web service runs the engine image with no console, which suits a demo or a
staging engine you drive with `curl`.

:::caution[What you give up]
- Render routes one public port per service, so the engine publishes the Admin API or the
  Content API, not both. For both, use the Blueprint above, [Railway](engine-railway.md) or
  [Fly.io](engine-fly.md).
- A free web service spins down after a period with no traffic. The next request waits for
  Render to start the container, then for the engine to start and connect to the database.
- A free web service has no persistent disk, so every start creates a new signing key and users
  sign in again. Refresh tokens also live in the engine's memory unless `CACHE_DRIVER=redis` and
  `REDIS_URL` point at a Redis. Without Redis, a new instance cannot renew a session, so users
  sign in again.
:::

### What you need

- A Render account.
- A Postgres database. On [Supabase](database-supabase.md) or [Neon](database-neon.md), use the
  connection string each page recommends.

### Choose the API to publish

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

### Create the service

1. In Render, create a web service that deploys an existing image.
2. Enter the image `ghcr.io/lyeve-labs/lyeve-core:latest`. In production, pin a release tag
   instead. [Docker images](docker.md#images-and-tags) lists the tags.
3. Add the environment variables from [Secrets](#secrets), with `PORT` set to the API you chose.
4. Set the service's health check path to `/readyz`. [Health checks](#health-checks) says why.
5. Create the service.

Render pulls the image and starts the engine. The engine creates its tables in the database on
the first start.

### Secrets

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
| `RATE_LIMIT_RPS` | The most requests per second the engine accepts from one IP address |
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

### Database

Free Postgres plans have tight connection limits. An engine that restarts after every
spin-down also reconnects each time, so keep `DATABASE_MAX_CONNECTIONS` small.
[Supported databases](index.md#supported-databases) lists the URL forms.

Render's own free Postgres suits a short trial only. It expires 30 days after you create it,
and Render deletes it with its data 14 days later unless you upgrade it. It has 1 GB of
storage and no backups, and a workspace holds one at a time. For a database that lasts, use
[Supabase](database-supabase.md), [Neon](database-neon.md) or [Aiven](database-aiven.md).

Whichever database you use, connect the engine as a user of its own, not the one the
provider created with the database. [Create a database user](database-user.md) has the SQL.

### Health checks

Set the service's health check path to `/readyz`. Both APIs serve `/healthz`, `/readyz` and
`/startup` without authentication. Do not use `/api/admin/health` or `/api/v1/health`. They
need authentication, so a check gets `401` and marks a healthy service down.
[Health endpoints](docker.md#health-endpoints) says what each one checks.

### Verify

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

## Next

- [Free-tier stack](free-tier-overview.md): the $0 recipe and its limits.
- [Production checklist](production-checklist.md): what to confirm before real traffic.
