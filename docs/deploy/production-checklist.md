---
title: Production checklist
description: "Tick off the secrets, proxies, database, backups and monitoring of a LyEve deployment before it takes real traffic."
sidebar:
  order: 13
covers:
  api: ["GET /api/admin/metrics", "GET /api/admin/plugins/status"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

Work through this list before real users or real data reach a deployment. Each line names one
setting or check, and links to the page that explains it. Most lines are environment variables
of the engine.

The engine checks the lines marked **refused** when it starts. When one fails, the engine exits
with a `failed to load config` error that names each setting to fix. Most of these checks run
only in production. The engine is in production when `APP_ENV` is unset or set to `production`.
The only other value it accepts is `development`. A line marked **warned** lets the engine
start, and it logs a `production config` warning on every boot instead. A
[stateless engine](stateless-mode.md) has no database and no sessions, so its production check
covers only `CORS_ORIGINS`, `SECURE_COOKIE` and `RATE_LIMIT_RPS`.

Generate each secret below with `openssl rand -hex 32`. It prints 64 random hex characters,
which meets every length on this page. Run it once per secret, so no two share a value. The
engine also refuses a `JWT_SECRET`, `ENCRYPTION_KEY` or `METRICS_TOKEN` that holds a placeholder
word such as `example` or `change-me`. Never copy a value from a sample file.

## Secrets

- [ ] `JWT_SECRET` is set to a random value of at least 16 characters (refused). [Configuration](../reference/configuration.md#start-here)
- [ ] `ENCRYPTION_KEY` is a random value of at least 32 characters, different from `JWT_SECRET` (refused). It encrypts stored credentials, so keep a copy: a new value makes them unreadable. [Configuration](../reference/configuration.md#start-here)
- [ ] `LYEVE_AUDIT_HMAC_KEY` is exactly 64 hex characters (refused). It signs the audit log's chain. [Configuration](../reference/configuration.md#start-here)
- [ ] `LYEVE_CONSOLE_KEY` is at least 32 characters (refused shorter), and holds the same value on the engine and LyEve Console. [Configuration](../reference/configuration.md#sign-in-tokens-and-passwords)
- [ ] `LYEVE_SETUP_TOKEN` is set when more than one replica can answer first-run setup. It needs at least 16 characters (refused shorter). Unset, each replica prints its own one-time token to its standard error. [Configuration](../reference/configuration.md#sign-in-tokens-and-passwords)
- [ ] Secrets live in a secret store or an uncommitted `.env` file. [Secure your instance](../how-to/secure-your-instance.md#1-set-strong-separate-secrets)

## Tokens and cookies

- [ ] The signing key at `JWT_KEY_PATH` is on a volume, or the same file on every replica. Otherwise each restart signs everyone out. The default path is `/var/lib/lyeve/jwt_key.json`. [Kubernetes](kubernetes.md#the-signing-key)
- [ ] The signing key file is readable by its owner only, such as mode `0600` (refused). [Configuration](../reference/configuration.md#what-production-refuses)
- [ ] `JWT_EXPIRY_SECS` is `3600` or less (refused above). The default is `900`, which is 15 minutes. [Secure your instance](../how-to/secure-your-instance.md#3-keep-token-lifetimes-short)
- [ ] `SECURE_COOKIE=true`, and the deployment is served over HTTPS end to end (refused). The default is `false`. [Docker images](docker.md#reverse-proxy-and-tls)
- [ ] `PASSWORD_HASH_ALGO` (`bcrypt` by default, or `argon2id`) and the password rules are chosen on purpose. [Secure your instance](../how-to/secure-your-instance.md#9-tighten-the-password-policy)

## Network and proxies

- [ ] `LYEVE_CONSOLE_URL` is the console's public `https` URL, such as `https://admin.example.com` (refused over `http`). Unset is warned: password reset and magic-link sign-in then do not start, and device sign-in refuses every request. [Configuration](../reference/configuration.md#network-and-proxies)
- [ ] `LYEVE_BASE_URL` is the engine's public URL. OAuth and SAML callbacks use it. [Configuration](../reference/configuration.md#network-and-proxies)
- [ ] `CORE_INTERNAL_URL` and `CORE_API_INTERNAL_URL` are set on the console. They tell the console's server where to reach the engine. [Docker images](docker.md#the-console-image)
- [ ] `CORS_ORIGINS` lists the exact origins of your browser apps (`*` refused). [Secure your instance](../how-to/secure-your-instance.md#5-constrain-cors)
- [ ] `TRUSTED_PROXIES` names the address ranges of your proxy or load balancer, such as `10.0.0.0/8`. Rate limits and audit entries then see each client's real address. [Secure your instance](../how-to/secure-your-instance.md#6-pin-the-host-header-and-trust-proxies-on-purpose)
- [ ] `RATE_LIMIT_RPS` is set above `0`, such as `100` requests per second per client address (refused unset). [Secure your instance](../how-to/secure-your-instance.md#7-turn-on-rate-limiting)
- [ ] Your proxy sets `X-Forwarded-Proto: https`, on internal plain-HTTP hops too. Without it, the engine answers each request with a redirect to HTTPS. Once `TRUSTED_PROXIES` is set, the engine reads this header only from an address in those ranges. [Docker images](docker.md#reverse-proxy-and-tls)
- [ ] The Admin API on port 3001 has no public host of its own. Give it one only when a tool outside your network needs it. The console's site still forwards `/api/admin/*` to it. [Docker images](docker.md#reverse-proxy-and-tls)
- [ ] `super_admin` is held by as few accounts as possible. [Secure your instance](../how-to/secure-your-instance.md)

## Database

- [ ] A dedicated database user that holds rights on its own database only, and no superuser, server role or global privilege. [Create a database user](database-user.md)
- [ ] The database user is not the default superuser (refused): `postgres` on PostgreSQL, `root` on MySQL or `sa` on SQL Server. The check covers `DATABASE_URL` and `DATABASE_REPLICA_URL`. [Supported databases](index.md#supported-databases)
- [ ] On PostgreSQL, `DATABASE_URL` sets `sslmode=require` or stronger outside a private network (warned). [Configuration](../reference/configuration.md#what-production-refuses)
- [ ] `DATABASE_MAX_CONNECTIONS` times the replicas stays under the database's connection limit. The default is `25` per replica. [Scaling](../scaling/index.md#size-the-connection-pool)
- [ ] The database is backed up, and one restore has been tested. [Backup and restore](../how-to/backup-and-restore.md)
- [ ] Media is backed up with the database, or stored in a bucket with its own retention. [Object storage](../features/object-storage.md)

## More than one replica

- [ ] Every replica uses the same signing key file. [Kubernetes](kubernetes.md#the-signing-key)
- [ ] `CACHE_DRIVER=redis` and `REDIS_URL` are set. The engine's boot log then reads `refresh token store: shared cache backend, sessions are shared between replicas`. [Scaling](../scaling/index.md)
- [ ] `RATE_LIMIT_BACKEND=redis` is set, so the replicas share one rate limit. [Rate limiting](../features/rate-limiting.md#share-the-limits-across-replicas)
- [ ] Media goes to an S3-compatible bucket. [Object storage](../features/object-storage.md)

## Email

- [ ] Outbound email is configured if users rely on invitations, password resets or notifications. [Email](../features/email.md)

## Features and license

- [ ] `LYEVE_LICENSE_KEY` is set if you use paid features. [Licensing and tiers](../concepts/licensing-and-tiers.md#apply-a-license)
- [ ] `LYEVE_PLUGINS` is empty or names exactly the features you run. Empty starts every feature your license includes. [Licensing and tiers](../concepts/licensing-and-tiers.md#choose-which-features-start)
- [ ] **Operations > Plugins** in the console, or `GET /api/admin/plugins/status`, shows each feature you need as **Running**. [Licensing and tiers](../concepts/licensing-and-tiers.md#check-what-is-running)

## Monitoring

- [ ] Readiness probes and uptime checks use `/readyz`, and liveness probes use `/healthz`. Both need no sign-in. [Health endpoints](docker.md#health-endpoints)
- [ ] Your metrics scraper reads `GET /api/admin/metrics` and sends `Authorization: Bearer <token>`, where the token is the value of `METRICS_TOKEN`. The token needs at least 32 characters (refused shorter). Unset, only a super admin's session reaches the endpoint. [Configuration](../reference/configuration.md#observability)
- [ ] Logs go somewhere durable, not only to container output. [Logs](../features/logs.md)

## Free hosting

- [ ] If any part runs on a free plan, its limits are acceptable. [Free-tier stack](free-tier-overview.md#limits-of-the-free-stack)
