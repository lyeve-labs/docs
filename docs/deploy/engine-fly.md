---
title: Engine on Fly.io
description: "Deploy the engine image to Fly.io with both APIs published over TLS from one Machine."
sidebar:
  order: 5
---

Fly.io runs the engine image as a long-lived container, which Fly calls a Machine. Fly bills
for the resources you use, and its pricing page lists the free allowance. A Machine with
`auto_stop_machines` set stops when idle and starts again on the next request.

:::tip[Faster]
[A template](templates.md) starts the engine and LyEve Console on Fly.io with two commands. This page
wires the engine image alone, by hand.
:::

:::tip[Best for]
- **Both APIs public from one app**, the Content API on port 443 and the Admin API on 8443.
- **A small engine close to your users**, in the region you pick.
:::

:::caution[What you give up]
- Fly gives a Machine a fresh copy of the image's file system each time it starts. The engine
  then creates a new signing key, so every start signs everyone out, an automatic stop and
  start included.
- A Fly volume mounted at `/var/lib/lyeve` keeps the key, provided uid `65532` can write to
  it. The engine runs as that uid, and Fly has no setting for a volume's owner. In production
  the engine refuses to start when it cannot write the key, and the error names the uid.
- The volume keeps the key, not the sessions. Refresh tokens live in the engine's memory
  unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis, as
  [Caching](../features/caching.md#share-the-cache-through-redis) shows. Without one, a start
  still signs everyone out once their access token expires, 15 minutes by default.
:::

## Before you start

- A Fly.io account, and the `fly` CLI signed in with `fly auth login`.
- A PostgreSQL, MySQL or SQL Server database the Machine can reach. On
  [Supabase](database-supabase.md) or [Neon](database-neon.md), use the connection string each
  page recommends.

## Deploy

1. Create the app. Its name becomes the address `https://<name>.fly.dev`, so it has to be
   unused on Fly:

   ```bash
   fly apps create your-lyeve-engine
   ```

2. Save this as `fly.toml` in the current directory, with your app's name on the first line:

   ```toml
   app = "your-lyeve-engine"
   primary_region = "iad"

   [build]
     image = "ghcr.io/lyeve-labs/lyeve-core:latest"

   # Content API: /api/v1 and /.well-known/jwks.json
   [[services]]
     internal_port = 3002
     protocol = "tcp"

     [[services.ports]]
       port = 443
       handlers = ["tls", "http"]

     [[services.http_checks]]
       interval = "15s"
       timeout = "2s"
       grace_period = "20s"
       method = "get"
       path = "/readyz"

   # Admin API: /api/admin
   [[services]]
     internal_port = 3001
     protocol = "tcp"

     [[services.ports]]
       port = 8443
       handlers = ["tls", "http"]

     [[services.http_checks]]
       interval = "15s"
       timeout = "2s"
       grace_period = "20s"
       method = "get"
       path = "/readyz"
   ```

   `primary_region` is the Fly region the Machine runs in. `fly platform regions` lists them.

The engine listens on port `3001` for the Admin API and `3002` for the Content API. The image
already binds both on all interfaces. Two services in one app cannot share external port 443,
so the Content API takes 443 and the Admin API takes 8443.

Pin a release tag such as `0.69.2` instead of `latest` in production. See
[Docker images](docker.md#images-and-tags).

## Secrets

Fly hands each secret to the Machine as an environment variable. Set every setting with
`fly secrets set` rather than in `[env]`, which `fly.toml` would keep in plain text.

1. Generate the three keys and print them:

   ```bash
   JWT_SECRET="$(openssl rand -hex 32)"
   ENCRYPTION_KEY="$(openssl rand -hex 32)"
   LYEVE_AUDIT_HMAC_KEY="$(openssl rand -hex 32)"
   printf '%s\n' "JWT_SECRET=$JWT_SECRET" "ENCRYPTION_KEY=$ENCRYPTION_KEY" \
     "LYEVE_AUDIT_HMAC_KEY=$LYEVE_AUDIT_HMAC_KEY"
   ```

   Save the three printed lines in a password manager, because Fly never shows a secret's
   value again. Keep `ENCRYPTION_KEY` for the life of the install. A new value makes stored
   secrets, such as MFA seeds, unreadable.

2. In the same shell, set them with the rest of the settings:

   ```bash
   fly secrets set \
     DATABASE_URL="postgres://<user>:<password>@<host>:5432/<dbname>?sslmode=require" \
     JWT_SECRET="$JWT_SECRET" \
     ENCRYPTION_KEY="$ENCRYPTION_KEY" \
     LYEVE_AUDIT_HMAC_KEY="$LYEVE_AUDIT_HMAC_KEY" \
     SECURE_COOKIE=true \
     RATE_LIMIT_RPS=100 \
     CORS_ORIGINS="https://your-app.example.com"
   ```

   `DATABASE_URL` is your database's connection string, described under
   [Database](#database). `CORS_ORIGINS` lists the sites, comma-separated, whose pages call
   the engine from a browser. `RATE_LIMIT_RPS` is the most requests per second one address
   may send.

The image runs in production mode. Production refuses to start without `JWT_SECRET`,
`ENCRYPTION_KEY`, `LYEVE_AUDIT_HMAC_KEY`, `SECURE_COOKIE=true` and a `RATE_LIMIT_RPS` above
zero. [Configuration](../reference/configuration.md#what-production-refuses) lists every
check, and every other variable. Add `LYEVE_LICENSE_KEY` for paid features.

## Database

Point `DATABASE_URL` at your database. The engine reads the type from the scheme, as
[supported databases](index.md#supported-databases) shows. Use `sslmode=require` for a
PostgreSQL database outside Fly's private network, or the engine logs a warning on every start.

Connect the engine as a user of its own, not the one the provider created with the
database. [Create a database user](database-user.md) has the SQL for each database.

Fly Managed Postgres has no free plan. Its users each hold one of three roles: Schema Admin,
Writer or Reader. The engine creates and changes tables when it starts, and a Writer cannot
change a table's structure, so the engine needs Schema Admin. The cluster's first user,
`fly-user`, holds that role too. A user of the engine's own still keeps its password apart
from the one you sign in with:

1. Open the cluster's **Users** tab in the Fly dashboard.
2. Create a user for the engine, and give it the Schema Admin role.
3. Use that user and its password in `DATABASE_URL`.

## Health checks

The checks in `fly.toml` use `/readyz`. Both listeners serve `/healthz`, `/readyz` and
`/startup` without authentication, and over plain HTTP even with `SECURE_COOKIE=true`. Do not
use `/api/admin/health` or `/api/v1/health`. They need authentication, so a check gets `401`
and marks a healthy Machine down. [Health endpoints](docker.md#health-endpoints) says what each
one checks.

## Verify

1. Deploy one Machine:

   ```bash
   fly deploy --ha=false
   ```

   Run one Machine only. Without `--ha=false`, Fly adds a spare Machine. A second Machine signs
   with a key of its own and refuses the first one's tokens.

2. Check that the Machine started and its health checks pass:

   ```bash
   fly status
   ```

3. Read the engine's public signing key from the Content API:

   ```bash
   curl https://your-lyeve-engine.fly.dev/.well-known/jwks.json
   ```

   The answer lists one key. Your `x` and `kid` values differ:

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
   ```

4. Ask the Admin API on port 8443 whether setup is pending:

   ```bash
   curl https://your-lyeve-engine.fly.dev:8443/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   `"token_source":"log"` means the engine wrote a one-time setup token to its standard
   error. It says `"env"` when you set `LYEVE_SETUP_TOKEN` yourself.

5. Find the setup token in the Machine's output, which `fly logs` shows:

   ```bash
   fly logs --no-tail | grep setup_token
   ```

   ```text
   setup_token=<your-setup-token>
   ```

   Fly starts each line with the time, the Machine and the region. Copy the value after
   `setup_token=`.

Create the first administrator with the token, as
[step 2 of the quickstart](../getting-started/quickstart.md#2-create-the-first-administrator)
shows. Use its Engine API tab, with `https://your-lyeve-engine.fly.dev:8443` in place of
`http://localhost:3001`.

## Next

- [Free-tier stack](free-tier-overview.md): the $0 recipe and its limits.
- [Run the engine and LyEve Console together](../getting-started/engine-and-console.md): the console in front of the engine, on one address.
- [Production checklist](production-checklist.md): what to confirm before real traffic.
