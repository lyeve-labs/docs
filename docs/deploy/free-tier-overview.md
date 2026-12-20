---
title: Run LyEve on free hosting
description: "Run the engine and its database for $0 a month on free hosting plans, and know the limits before you rely on it."
sidebar:
  order: 2
---

This recipe runs the engine and a Postgres database for $0 a month. You use two free accounts:
one host runs the engine, and another runs the database. A handful of environment variables
connect them.

The result is a headless engine over HTTPS. Headless means it has no web screens: you manage
it with `curl` or your own tooling. It suits a demo, a staging environment or a low-traffic
project. To compare it with the other ways to run LyEve, see
[Choose where to run LyEve](index.md).

The engine serves two APIs, each on its own port:

- The **Admin API**, port `3001`, is where you manage content types, users and settings.
- The **Content API**, port `3002`, is where your sites and apps read and write entries.

## Before you start

- An account on an engine host with a free plan: [Render](engine-render.md) or
  [Google Cloud Run](engine-cloud-run.md). Each publishes one of the two APIs.
  [Railway](engine-railway.md) and [Fly.io](engine-fly.md) publish both, but they bill by
  usage after a trial.
- An account on [Supabase](database-supabase.md), [Neon](database-neon.md) or
  [Aiven](database-aiven.md) for a Postgres database. For SQL Server, use
  [Azure SQL](database-azure-sql.md).
- `openssl` and `curl` on your machine.

## Steps

1. **Create the database and its user.** Make a free database, then create a user for the
   engine that holds rights on that database only. The host gives you an administrator, and
   the engine should not run as it. Each host's page has the SQL, and
   [Create a database user](database-user.md) explains it. Then copy the connection string
   the host's page recommends, with the new user in it. On
   [Supabase](database-supabase.md) that is the session pooler string. On
   [Neon](database-neon.md) it is the direct string, whose host has no `-pooler`.

2. **Generate the secrets.** Run this command three times:

   ```bash
   openssl rand -hex 32
   ```

   Each run prints a new random value of 64 characters, such as `9f2c41d0...`. Keep all three
   somewhere durable, such as a password manager. Step 3 uses them.

3. **Deploy the engine image** `ghcr.io/lyeve-labs/lyeve-core` on your engine host. Follow the
   host's page, and give the service these variables:

   ```text
   DATABASE_URL=<the connection string from step 1>
   DATABASE_MAX_CONNECTIONS=5
   JWT_SECRET=<first secret>
   ENCRYPTION_KEY=<second secret>
   LYEVE_AUDIT_HMAC_KEY=<third secret>
   RATE_LIMIT_RPS=100
   SECURE_COOKIE=true
   CORS_ORIGINS=https://your-app.example.com
   ```

   What each one sets:

   - `DATABASE_MAX_CONNECTIONS` caps the engine's database connections. The default is 25. A
     small value such as 5 keeps the engine under a free plan's connection limit.
   - `JWT_SECRET`, `ENCRYPTION_KEY` and `LYEVE_AUDIT_HMAC_KEY` take the three secrets from
     step 2. `ENCRYPTION_KEY` must differ from `JWT_SECRET`. `LYEVE_AUDIT_HMAC_KEY` must be
     exactly 64 hex characters, which `openssl rand -hex 32` prints.
   - `RATE_LIMIT_RPS` is the most requests per second one IP address may send.
   - `SECURE_COOKIE=true` marks cookies as HTTPS-only and turns on the redirect to HTTPS.
   - `CORS_ORIGINS` names the browser apps that call the Content API, separated by commas.
     Replace the example with your app's address.

   On a host that publishes one API, publish the Admin API, port `3001`. Step 5 needs it. The
   host's page names the setting that picks the port.

   The engine starts in production mode, because `APP_ENV` defaults to `production`.
   Production refuses to start without the three secrets, a `RATE_LIMIT_RPS` above 0 and
   `SECURE_COOKIE=true`. When it refuses, its log names the variable.
   [Configuration](../reference/configuration.md#what-production-refuses) lists every check.

4. **Check the engine.** Ask the API your host publishes. Replace `<admin-api-url>` or
   `<content-api-url>` with the HTTPS address the host gave the service.

   On the Admin API, ask whether setup is needed:

   ```bash
   curl https://<admin-api-url>/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   `setup_required` stays `true` until the first administrator exists. `token_source` is `log`
   because the engine wrote a one-time setup token to its standard error at startup. Your
   host's logs show standard error. Search them for `setup_token=`, and copy the value after
   the equals sign. The line looks like `setup_token=7e07d3eb...`.

   On the Content API, ask for the public key the engine signs tokens with:

   ```bash
   curl https://<content-api-url>/.well-known/jwks.json
   ```

   It answers with one key:

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
   ```

   Your `x` and `kid` differ, because each install makes its own key.

5. **Create the first administrator.** Follow
   [step 2 of the quickstart](../getting-started/quickstart.md#2-create-the-first-administrator)
   in its Engine API tab. Send the request to `https://<admin-api-url>` in place of
   `http://localhost:3001`, with the setup token from step 4.

## Limits of the free stack

- **Cold starts.** Both free engine hosts stop the container after a period with no traffic:
  Render free web services, and Cloud Run with `--min-instances=0`. The first request after
  that waits for three things:
  - the host starting the container
  - the database resuming, if it slept (Neon does)
  - the engine's own start

  The engine logs its share as `boot_ms` on its `serving` line. That number shows how much of
  a slow first request was the engine.
- **Signing out on restart.** The engine keeps its signing key in a file at `JWT_KEY_PATH`,
  `/var/lib/lyeve/jwt_key.json` by default. It creates a new key when the file is missing. On
  a host with no persistent disk, every cold start or redeploy makes a new key. Every token
  issued before it then stops working.
- **A volume keeps the key, not the sessions.** Where the host offers a volume, mount it at
  `/var/lib/lyeve`, writable by uid `65532`. Refresh tokens still live in the engine's memory,
  unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis. So a restart signs everyone
  out once their access token expires, after 15 minutes by default.
- **One engine service.** Two services started from the image each create their own key, so a
  token from one is refused by the other. Do not run a second service to publish the other
  port.
- **Connection limits.** Free Postgres plans cap connections. Keep `DATABASE_MAX_CONNECTIONS`
  small, because a redeploy can briefly run the old and new engine side by side.
- **No disk for media.** Uploads go to local disk by default, and a cold start or a redeploy
  loses them. Store them in a bucket instead, such as Amazon S3 or an S3-compatible store. See
  [Object storage](../features/object-storage.md).
- **No LyEve Console.** The console is a second long-running container, and it needs a proxy
  that reaches both engine ports. See
  [The console needs a server](index.md#the-console-needs-a-server-not-vercel-or-cloudflare-pages).
- **No SQLite.** SQLite, Turso and libSQL cannot replace the database. See
  [supported databases](index.md#supported-databases).

## Next

- [Production checklist](production-checklist.md) before real data goes behind it.
- [Docker Compose](docker-compose.md) to add the console on a server you control.
