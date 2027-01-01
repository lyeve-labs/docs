---
title: Engine on Google Cloud Run
description: "Deploy the engine image to Google Cloud Run, publish one of its two APIs, and keep its secrets in Secret Manager."
sidebar:
  order: 8
covers:
  api: ["GET /.well-known/jwks.json"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

Cloud Run runs the engine image as a request-driven service that can scale to zero. Its free
monthly allotment of requests, CPU and memory covers a low-traffic engine.

:::tip[Faster]
[A template](templates.md) starts the engine and LyEve Console on Cloud Run with one button. This page
wires the engine image alone, by hand.
:::

:::tip[Best for]
- **A staging or demo engine** that costs nothing while nobody uses it.
- **An engine inside Google Cloud**, next to a Cloud SQL database.
:::

:::caution[What you give up]
- A Cloud Run service publishes one port. It serves the Admin API or the Content API, not
  both. For both, use [Railway](engine-railway.md) or [Fly.io](engine-fly.md).
- An instance has no persistent disk, so every new instance creates its own signing key. After
  a scale to zero, users sign in again.
- Refresh tokens live in the engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point
  at a Redis. Without Redis, a new instance cannot renew a session, so users sign in again.
:::

## Before you start

- A Google Cloud project with Cloud Run, Artifact Registry and Secret Manager turned on.
- The `gcloud` CLI, signed in to that project.
- A Postgres database: Cloud SQL, or [Supabase](database-supabase.md) or
  [Neon](database-neon.md) for a free one. See [Database](#database) for the connection
  string.
- An Artifact Registry remote repository whose upstream is `https://ghcr.io`. Cloud Run deploys
  images from Artifact Registry or Docker Hub, not from `ghcr.io` directly. The engine image is
  `ghcr.io/lyeve-labs/lyeve-core`, so through the remote repository it is
  `<region>-docker.pkg.dev/<project>/<remote-repo>/lyeve-labs/lyeve-core`.

## Store the secrets

The engine reads four secrets. Keep them in Secret Manager so they stay out of the service's
visible configuration:

| Secret | Engine setting | What it holds |
|---|---|---|
| `lyeve-database-url` | `DATABASE_URL` | Your database's connection string |
| `lyeve-jwt-secret` | `JWT_SECRET` | A fallback token signing secret. The engine refuses to start without it |
| `lyeve-encryption-key` | `ENCRYPTION_KEY` | The key that encrypts sensitive data the engine stores. It must differ from `JWT_SECRET` |
| `lyeve-audit-hmac-key` | `LYEVE_AUDIT_HMAC_KEY` | The key that signs the audit log. It must be exactly 64 hex characters |

1. Create the four secrets. `openssl rand -hex 32` prints 64 random hex characters, which fits
   all three keys. Replace `<your connection string>` with the string from your database.

   ```bash
   printf %s "$(openssl rand -hex 32)" | gcloud secrets create lyeve-jwt-secret --data-file=-
   printf %s "$(openssl rand -hex 32)" | gcloud secrets create lyeve-encryption-key --data-file=-
   printf %s "$(openssl rand -hex 32)" | gcloud secrets create lyeve-audit-hmac-key --data-file=-
   printf %s "<your connection string>" | gcloud secrets create lyeve-database-url --data-file=-
   ```

   Each command prints `Created version [1] of the secret [<name>].`

2. Let the service read them. A Cloud Run service runs as the Compute Engine default service
   account unless you choose another. Replace `<project-number>` with your project's number,
   shown on the Google Cloud console's dashboard.

   ```bash
   for s in lyeve-database-url lyeve-jwt-secret lyeve-encryption-key lyeve-audit-hmac-key; do
     gcloud secrets add-iam-policy-binding "$s" \
       --member="serviceAccount:<project-number>-compute@developer.gserviceaccount.com" \
       --role="roles/secretmanager.secretAccessor"
   done
   ```

## Deploy

1. Choose the port. `--port=3001` publishes the Admin API. You need it to create the first
   administrator and define content types. `--port=3002` publishes the Content API, which your
   sites and apps read from.
2. Deploy the service. Replace `<region>`, `<project>` and `<remote-repo>` with your Artifact
   Registry values.

   ```bash
   gcloud run deploy lyeve-engine \
     --image=<region>-docker.pkg.dev/<project>/<remote-repo>/lyeve-labs/lyeve-core:0.70.1 \
     --port=3001 \
     --allow-unauthenticated \
     --min-instances=0 \
     --max-instances=1 \
     --set-env-vars="SECURE_COOKIE=true,RATE_LIMIT_RPS=100,DATABASE_MAX_CONNECTIONS=5" \
     --set-secrets="DATABASE_URL=lyeve-database-url:latest,JWT_SECRET=lyeve-jwt-secret:latest,ENCRYPTION_KEY=lyeve-encryption-key:latest,LYEVE_AUDIT_HMAC_KEY=lyeve-audit-hmac-key:latest"
   ```

   When the deploy finishes, `gcloud` prints the service URL, in the form
   `https://lyeve-engine-<hash>-<region>.a.run.app`.

The engine runs in production mode unless you set `APP_ENV`. Production refuses to start
without the four secrets, `SECURE_COOKIE=true` and a non-zero `RATE_LIMIT_RPS`. `RATE_LIMIT_RPS`
is the number of requests per second the engine accepts from one address.
`DATABASE_MAX_CONNECTIONS` caps the engine's database connections, which default to 25.
[Configuration](../reference/configuration.md#what-production-refuses) lists every check.

Keep `--max-instances=1`, and do not deploy a second service from the image for the other port.
Each instance signs with a key of its own, so a token from one is refused by another.

With `--min-instances=0`, the first request after a scale to zero waits for a cold start.
Cloud Run starts an instance, then the engine starts. The engine logs its part of the wait as
`boot_ms` on its `serving` line. `--min-instances=1` removes cold starts but keeps an instance
running, which is billed.

The command pins release `0.70.1`. Pin a release tag rather than `latest` in production. See
[Docker images](docker.md#images-and-tags).

## Database

- **Cloud SQL for PostgreSQL** keeps the database in the same cloud. Connect it with
  `--add-cloudsql-instances` or the Cloud SQL Auth Proxy. Cloud SQL is billed separately.
- **Supabase or Neon** connect over the internet. Both have a free plan, which makes them the
  path for a $0 stack. Each page says which connection string to use.

In production the engine refuses a connection string that signs in as `postgres`, the default
superuser. On Cloud SQL, create a database user of your own and put it in the string.

Keep `DATABASE_MAX_CONNECTIONS` small on a free database plan.

## Health checks

By default Cloud Run checks that the container accepts connections on `--port`. For HTTP checks,
set a startup probe on `/startup` and a liveness probe on `/healthz`.

Both APIs serve `/healthz`, `/readyz` and `/startup` without authentication and over plain
HTTP. Do not use `/api/admin/health` or `/api/v1/health`. They need authentication, so a probe
gets `401` and marks a healthy instance down. [Health endpoints](docker.md#health-endpoints)
says what each one checks.

## Verify

With `--port=3001`:

1. Ask the engine whether setup is still open. Use the service URL `gcloud` printed.

   ```bash
   curl https://lyeve-engine-<hash>-<region>.a.run.app/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   `setup_required` is `true` until the first administrator exists. `token_source` is `log`,
   so the engine wrote a setup token to its standard error.

2. Find the setup token. It is a one-time password for creating the first administrator.
   Cloud Run's logs show standard error. Open the service's **Logs** in the Google Cloud console
   and search for `setup_token`. The line reads `setup_token=` followed by 48 hex characters.
   Each new instance prints a new token, so use the newest line.
3. Create the first administrator. The [quickstart](../getting-started/quickstart.md) continues
   from step 2. Replace `http://localhost:3001` there with your service URL.

To choose the token yourself, store it as one more secret and pass it as `LYEVE_SETUP_TOKEN`,
with 16 characters or more. `token_source` is then `env`, and the token stays the same on
every instance.

With `--port=3002`, fetch `/.well-known/jwks.json` instead. Only the Content API serves it:

```bash
curl https://lyeve-engine-<hash>-<region>.a.run.app/.well-known/jwks.json
```

It answers the public key the engine signs tokens with:

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
```

## Next

- [Free-tier stack](free-tier-overview.md): the $0 recipe and its limits.
- [Run the engine and LyEve Console together](../getting-started/engine-and-console.md): the console in front of the engine, on one address.
- [Production checklist](production-checklist.md): what to confirm before real traffic.
