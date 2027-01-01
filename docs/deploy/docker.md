---
title: Docker images
description: "Run the engine and LyEve Console images on your own hosts: tags, ports, volumes, settings, TLS and health checks."
sidebar:
  order: 12
covers:
  api: ["GET /api/admin/openapi.json", "PUT /api/admin/mcp/settings"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

LyEve ships as two container images. Run them on any host that runs containers. This page
describes each image on its own. For a complete single-host stack with a database and a TLS
proxy, copy the files on [Docker Compose](docker-compose.md).

:::tip[Best for]
- **Trying the engine** on your machine in one command.
- **Your own servers or orchestrator**, when you want to know exactly what each image needs.
:::

## Images and tags

| Image | What it runs | Platforms |
|---|---|---|
| `ghcr.io/lyeve-labs/lyeve-core` | The engine: the Admin API, the Content API and every feature | `linux/amd64`, `linux/arm64` |
| `ghcr.io/lyeve-labs/lyeve-console` | LyEve Console, the web screens you manage LyEve from. It is a Node server that calls the engine for the browser | `linux/amd64`, `linux/arm64` |

The Admin API is where you manage content types, users and settings. The Content API is where
your sites and apps read and write content.

Each release publishes three tags per image:

| Tag | Moves? |
|---|---|
| `0.68.0` | Never. One release, exactly |
| `0.68` | To the latest patch of that minor release |
| `latest` | To every new release |

Tags carry no `v` prefix: release `v0.70.1` is the image tag `0.70.1`. Pin an exact version in
production and upgrade on purpose.

### Release candidates

Before a release, the engine and the console publish one or more release candidates. A
candidate is tagged `X.Y.Z-rc.N`. It is the build we intend to ship. We publish it so you can
try the upgrade on a copy of your own deployment before the release is final. An urgent fix can
ship without one.

| Tag | Moves? |
|---|---|
| `X.Y.Z-rc.1`, `X.Y.Z-rc.2`, ... | Never. One candidate, exactly |

A candidate is published under its exact tag and nothing else. It never moves `latest` or the
minor tag, so you only run one by naming it:

```bash
docker pull ghcr.io/lyeve-labs/lyeve-core:X.Y.Z-rc.N
```

What a candidate promises:

- The release `X.Y.Z` is the last candidate, with no other change.
- A database that ran a candidate upgrades to `X.Y.Z` and to every later release.
- There is no downgrade from a candidate to an earlier release. Run candidates on a copy of your
  data, never on the only one.

Report a problem with a candidate as you would with a release. A fix produces the next candidate.

## The engine image

| | |
|---|---|
| Ports | `3001` Admin API (`/api/admin`). `3002` Content API (`/api/v1`) and `/.well-known/jwks.json`. `3003` and `3004` are for the [gRPC API](../features/grpc-api.md) and stay closed unless you turn it on |
| User | uid `65532`, no shell in the image |
| Writable paths | `/var/lib/lyeve` for the signing key and the cached license. `/app/uploads` for media on local disk |
| Health check | Built in. `/app/lyeve healthcheck` asks `/healthz` on port `3002`, or on `PORT` when set |

The image sets `ADMIN_LISTEN_ADDR=0.0.0.0:3001`, `API_LISTEN_ADDR=0.0.0.0:3002`,
`STORAGE_LOCAL_PATH=/app/uploads` and `MIGRATIONS_PATH=/app/migrations`. Leave them as they are
unless you move a port or a path.

Mount a volume at `/var/lib/lyeve`. The engine creates its Ed25519 signing key there on first
boot, and signs every session token with it. Without the volume, a replaced container creates a
new key, and every token issued before it stops working. A named Docker volume is writable by
uid `65532`, because the image prepares the directory with that owner.

The volume keeps the key, not the sessions. Refresh tokens live in the engine's memory unless
`CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis. So a new container still signs everyone
out once their access token expires, 15 minutes by default.

Mount a second volume at `/app/uploads` if media stays on local disk, or send media to an
S3-compatible bucket. See [Object storage](../features/object-storage.md).

### Run it

You need a PostgreSQL, MySQL or SQL Server database the container can reach. The engine creates
its tables on first start.

1. Replace `<password>` and `db.internal` in `DATABASE_URL` with your database's password and
   host. Replace `https://admin.example.com` with the address your console will have.
2. Run the command:

   ```bash
   docker run -d --name lyeve-engine \
     -e DATABASE_URL="postgres://lyeve:<password>@db.internal:5432/lyeve?sslmode=require" \
     -e JWT_SECRET="$(openssl rand -hex 32)" \
     -e ENCRYPTION_KEY="$(openssl rand -hex 32)" \
     -e LYEVE_AUDIT_HMAC_KEY="$(openssl rand -hex 32)" \
     -e RATE_LIMIT_RPS=100 \
     -e SECURE_COOKIE=true \
     -e LYEVE_CONSOLE_URL=https://admin.example.com \
     --memory 1g \
     -v lyeve-state:/var/lib/lyeve \
     -v lyeve-uploads:/app/uploads \
     -p 3001:3001 -p 3002:3002 \
     ghcr.io/lyeve-labs/lyeve-core:0.70.1
   ```

   Docker prints the new container's id. After about 15 seconds, `docker ps` shows the
   container's status as `(healthy)`.

What each setting does:

| Setting | Meaning |
|---|---|
| `DATABASE_URL` | Where the database is. The engine reads the dialect from the URL scheme |
| `JWT_SECRET` | A fallback signing secret. The engine refuses to start without it |
| `ENCRYPTION_KEY` | The key that encrypts the secrets the engine stores. At least 32 characters, and different from `JWT_SECRET` |
| `LYEVE_AUDIT_HMAC_KEY` | The key that chains the audit log's entries together. Exactly 64 hex characters, which `openssl rand -hex 32` prints |
| `RATE_LIMIT_RPS` | Requests per second each client address may send |
| `SECURE_COOKIE` | `true` marks cookies Secure and redirects plain HTTP to HTTPS |
| `LYEVE_CONSOLE_URL` | The console's public URL, `https` in production. Password reset and magic-link emails link to it. Without it in production, those two features do not start and device sign-in answers `503` |
| `--memory` | Caps the container's memory. The engine sets Go's soft memory limit to 85% of it, so it collects garbage harder near the cap instead of being killed at it |

Generate the secrets once and store them. A new `ENCRYPTION_KEY` makes stored secrets
unreadable. `APP_ENV` defaults to `production`, which refuses a weak configuration. There,
the engine refuses to start without each `-e` setting in the command above except
`LYEVE_CONSOLE_URL`, which it only warns about.
[Configuration](../reference/configuration.md#what-production-refuses) lists every check.

### Settings most deployments add

| Variable | Purpose |
|---|---|
| `CORS_ORIGINS` | Browser origins allowed to call the APIs cross-origin, comma-separated |
| `TRUSTED_PROXIES` | CIDRs of your reverse proxies, so the engine reads the client address from `X-Forwarded-For`. Without it every request counts as the proxy's, and the per-address limits apply to all users together |
| `LYEVE_CONSOLE_KEY` | A secret of 32 characters or more, shared with the console, so sign-in limits count each browser |
| `LYEVE_SETUP_TOKEN` | The token the first-run setup asks for, 16 characters or more. Without it, the engine makes one at first start |
| `LYEVE_LICENSE_KEY` | Your license, for the paid features |

Email has its own settings on [Email](../features/email.md). Every variable, with its default,
is on [Configuration](../reference/configuration.md).

## The console image

| | |
|---|---|
| Port | `3002` by default, set with `PORT` |
| User | `node` |
| Health check | Built in, an HTTP request to `/readyz` on port `3002`. It answers `503` while the console cannot reach the engine |

| Variable | Purpose |
|---|---|
| `ORIGIN` | The public URL the browser uses, such as `https://admin.example.com`. Required, for the cross-site check on form posts and for cookies |
| `CORE_INTERNAL_URL` | Where the console's server reaches the engine. Every server-side `/api` call goes to this one base URL, so it must route `/api/admin` to the engine's port 3001 and the rest of `/api` to port 3002 |
| `CORE_API_INTERNAL_URL` | Where the API reference page sends the calls it runs under `/api/v1`. Set it to the same base as `CORE_INTERNAL_URL`, or to the engine's port 3002. The console refuses to start when it is unset or points at the console itself |
| `LYEVE_CONSOLE_KEY` | The same value the engine holds |
| `ADDRESS_HEADER`, `XFF_DEPTH` | Behind a proxy, `X-Forwarded-For` and the number of proxies, usually `1`, so the console sees the browser's address. With an `https` `ORIGIN` the console refuses to start without `ADDRESS_HEADER` |
| `SIGN_IN_ORGANIZATION` | `true` shows **Organization (optional)** on the sign-in, password reset and email link pages. Set it for a console that serves more than one organization on an address that names none. Off by default |
| `PORT` | Listen port. Default `3002` |

A base URL such as `http://engine:3001` sends Content API calls to the wrong listener, and they
answer `404`. Put a small proxy in front of both engine ports and point the console at it, as
the [Compose file](docker-compose.md) does.

## Reverse proxy and TLS

Terminate TLS at a reverse proxy in front of both images. The browser loads the console and
also calls the engine on the console's origin, so the console's public site routes by path:

| Path | Goes to |
|---|---|
| `/api/admin/*` | engine `:3001` |
| `/api/*` and `/.well-known/*` | engine `:3002` |
| everything else | console `:3002` |

A Content API host for your sites and apps sends everything to engine `:3002`. Give the Admin
API no public host of its own unless a tool outside your network needs it.

With `SECURE_COOKIE=true` the engine answers a plain-HTTP request with a `301` redirect to
HTTPS, unless the request carries `X-Forwarded-Proto: https`. A proxy that terminates TLS sets
that header. A plain-HTTP hop inside your network, such as the console's own calls, has to set
it too. The [Caddyfile](docker-compose.md#the-compose-file) shows both.

## Health endpoints

Both engine listeners serve three probes at the root. They need no authentication, and they
answer over plain HTTP even with `SECURE_COOKIE=true`. Each answers JSON listing the checks it
ran.

| Path | Use | Answers `503` when |
|---|---|---|
| `/healthz` | Liveness | The database does not answer a ping. A restart can clear a stuck connection pool |
| `/readyz` | Readiness | The engine is still starting or is shutting down, the database does not answer, or less than 100 MiB is free on the uploads path |
| `/startup` | Startup | The checks have not all passed once yet. After that it always answers `200` |

Point every orchestrator probe and uptime monitor at these. `/api/admin/health` and
`/api/v1/health` also exist, but they need authentication. A prober gets `401` there and marks
a healthy engine down. The thresholds are on
[Configuration](../reference/configuration.md#health-checks-and-shutdown).

## Verify

Run these checks on the host after [Run it](#run-it).

1. Ask the readiness probe:

   ```bash
   curl -s http://localhost:3001/readyz
   ```

   It answers `200` with `"status":"ok"` and one entry per check:

   ```json
   {"status":"ok","checked_at":"2026-12-17T16:18:26Z","checks":[{"name":"database","passed":true,"took":"49.8µs"},{"name":"disk","passed":true,"took":"7.49µs"},{"name":"goroutines","passed":true,"took":"460ns"},{"name":"pool_utilization","passed":true,"took":"620ns"},{"name":"plugins","passed":true,"took":"23.28µs"}]}
   ```

   A failed `goroutines`, `pool_utilization` or `plugins` check shows `"passed":false`, but the
   status stays `ok`, because those checks only inform you.

2. Read the engine's public signing key:

   ```bash
   curl -s -H 'X-Forwarded-Proto: https' http://localhost:3002/.well-known/jwks.json
   ```

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"frsnx2bP_0kjHiUuuYgU2prOhr77s21FMfm-9xOfLkw","use":"sig","alg":"EdDSA","kid":"JyEoD3ZGiZU"}]}
   ```

   Your `x` and `kid` differ, because the key is the one your engine created in the volume.
   The header stands in for your proxy: without it, `SECURE_COOKIE=true` answers `301`.

3. Ask whether the install still needs its first account:

   ```bash
   curl -s -H 'X-Forwarded-Proto: https' http://localhost:3001/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   `token_source` says where the setup token is. The setup token is a one-time password that
   creates the first account. `log` means the engine made one at start and wrote it to its
   standard error. Print it:

   ```bash
   docker logs lyeve-engine 2>&1 | grep setup_token
   ```

   ```text
   setup_token=be40dcbb...
   ```

   The line holds the whole token after `setup_token=`. With `LYEVE_SETUP_TOKEN` set,
   `token_source` is `env`, and the token is the value you set.

The [quickstart](../getting-started/quickstart.md#2-create-the-first-administrator) continues
from here with the first account.

## Upgrading to engine 0.70

Go straight to 0.70.1. It is 0.70.0 with one fix, for text made of links inside links, which could
hold a processor for seconds. It adds no step of its own.

Before you upgrade, rename `ADMIN_CONSOLE_KEY` to `LYEVE_CONSOLE_KEY` on both images, and
`ADMIN_CONSOLE_KEY_PREVIOUS` to `LYEVE_CONSOLE_KEY_PREVIOUS` on the engine. Keep their values. The
engine no longer reads the old names. With only an old name set, it starts with no console key and
logs a warning. Sign-in limits then count everyone who uses the console as one client. Console
0.26.0 and later reads the new name.

Rename a custom role called `site_member` before the upgrade too. The engine now reserves that
name, and an account that holds it and no other role cannot sign in.

What else changes:

- Every caller below admin needs read access to a content type to set a relation to it, or the
  write answers `422`. An API key needs a scope such as `content.category:read`, the type in its
  `schemas` list when it has one, and a role that may read the type.
- On MySQL and SQL Server, a filter on a text field with options matches the exact value, as on
  PostgreSQL.
- An OpenAI-compatible AI provider has to accept the `stream_options` field.
- `POST /api/admin/ai/assist/flow` and `POST /api/admin/ai/assist/flow/explain` are removed and
  answer `404`.
- With `BACKPRESSURE_ENABLED`, a refusal for want of a database connection carries
  `X-Shedding-Reason: database_wait` and the code `DATABASE_BUSY`, where it carried
  `pool_pressure`. `BACKPRESSURE_POOL_PRESSURE_THRESHOLD` has no effect.
- A public delivery request with a language tag in `locale` answers `404`, where it answered
  `400`.
- Changing an account's roles ends its sessions.

After the upgrade, have an admin check the **Preview address** and **Allowed origin** of each
builder site once, because an address stored earlier stays as it was. The site setting
`preview_ttl_seconds` has no effect, and a preview token lives ten minutes.
[Docker Compose](docker-compose.md#upgrading-to-engine-070) explains each step.

## Upgrading to engine 0.69.2

Engine 0.69.2 fixes the relay settings saved from the **Email** feature's settings. An earlier
release stored them under names the relay never read, so that relay sent no mail. At start,
0.69.2 moves them to `SMTP_HOST` and the other relay settings, and encrypts the user name and
password. The relay uses the moved settings after the next restart, or after you next save a
setting.

When a relay is already set, in the environment or under **Fallback transport**, the engine
removes the old settings and keeps that relay. Without `ENCRYPTION_KEY` the engine cannot
encrypt a saved password, so it removes the password and logs a warning. Enter the password
again after you set the key.

## Upgrading to engine 0.69.1 and console 0.35.0

Upgrade the engine image to 0.69.0 or later before the console image, or with it. From 0.69.0
the engine asks the signed-in person to confirm these writes, and console 0.35.0 sends that
confirmation:

- creating an API key
- creating a SCIM connection or rotating its token
- deleting a tenant
- creating a super admin or granting the role
- setting another account's password

An older engine refuses the confirmation on the API key and SCIM writes. A script that makes
one of these writes adds `current_password` to its request body, or `mfa_code` when its account
has two-factor authentication. A request made with an API key or an admin token cannot make
them.

Engine 0.69.0 and later log one warning at start when the database user holds rights beyond its
own database. [Create a database user](database-user.md#the-warning-at-start) shows how to give
the engine a user of its own.

## Upgrading to engine 0.68.0 and console 0.34.0

Upgrade the engine image first, then the console image. Console 0.34.0 sets field keys that
only engine 0.68.0 knows, such as the slug type, Read-only and indexes over several fields.

Before you upgrade, check `LYEVE_AUDIT_HMAC_KEY`. In production the engine refuses to start
when it is 64 characters that are not hexadecimal, such as a base64 key. Engine 0.67.0 accepted
such a key and signed the audit chain with a key of zeros. Set a key from
`openssl rand -hex 32`, then rehash the chain with 64 zeros as `previous_key`.

What else changes:

- The engine answers `431` when a request line and its headers pass 64 KiB. No setting changes
  it.
- Five optional settings delete old rows: `BULK_IMPORT_ROW_RETENTION_DAYS`,
  `RECOMMENDATIONS_BEHAVIOR_RETENTION_DAYS`, `SEARCH_ANALYTICS_RETENTION_DAYS`,
  `WAF_VIOLATION_RETENTION_DAYS` and `WEBHOOK_DELIVERY_RETENTION_DAYS`. Unset, every row stays.
- Content type saves refuse validation rules no write can pass, relations toward a type with no
  table and preset keys a save does not take. A definition stored before is logged at start.
- A public search rule that names a private field answers `422`.
- A console role that may read a content type but not update it sees published entries only.
- Email templates and `template` exports refuse `range`, `template` and `block`.
- The Loki sink labels a stream by tenant, level and plugin only.
- On MySQL, the A/B testing migration copies its tables. On SQL Server, the first start rebuilds
  each unique field index beside the old one.
- Console 0.34.0 allows 10 sign-in attempts a minute from one address and no longer reads
  `RATE_LIMIT_AUTH_WINDOW_MS` or `RATE_LIMIT_AUTH_MAX_ATTEMPTS`.
- Engine 0.68.0 and console 0.34.0 still read `ADMIN_CONSOLE_KEY`, and console 0.34.0 is also
  published under `ghcr.io/lyeve-labs/lyeve-admin`.

[Docker Compose](docker-compose.md#upgrading-to-engine-0680-and-console-0340) explains each step.

## Upgrading to engine 0.67.0 and console 0.33.1

Upgrade the engine image first, then the console image. Console 0.33.1 drafts flows in the
assistant panel only with engine 0.67.0. An older engine refuses every assistant prompt sent
while a flow is open.

Console 0.33.1 is console 0.33.0 built on Node 26.15.1, which fixes a critical flaw in JSON
parsing that a crafted request could use to run code. A console already on 0.33.0 moves to
0.33.1 by its image tag alone.

Before you upgrade, find each published flow whose public API request trigger reaches an
`api.call` or `content.fill` node with `auth: caller`. Switch the node to `auth: none` or
`auth: variable`, and publish the flow again. Such a flow fails when it runs on 0.67.0.

What else changes:

- The engine adds one optional setting, `FLOW_EXPRESSION_MEMORY_BYTES`. It is the memory the
  flow expressions of every run on a server share, 256 MiB by default.
- A flow answer keeps the engine's security headers and passes on only the headers that
  describe it. It is served under a sandboxed content security policy.
- Testing or publishing a flow that reaches a datasource or a secret needs an admin signed in,
  not a token.
- The upgrade removes the `before_` events from stored webhooks. A stateless engine does not
  start while a webhook it declares names one.
- A `many_to_many` field in an entry's data is now written with the entry.
- Content type saves refuse repeated field names, relations with no target and a few reserved
  names.
- With search on Elasticsearch or Meilisearch, rebuild the index once, so a field marked
  private leaves it.
- Since console 0.32.0 the console also reaches the engine through its own public address. A
  proxy inside your network stays the shorter hop.
- Engine 0.67.0 still reads `ADMIN_CONSOLE_KEY`, and console 0.33.1 is also published under
  `ghcr.io/lyeve-labs/lyeve-admin`.

[Docker Compose](docker-compose.md#upgrading-to-engine-0670-and-console-0331) explains each step.

## Upgrading to console 0.31.0

Console 0.31.0 runs in front of engine 0.66.0, so only the console image changes, and from an
older engine the 0.66.0 section below comes first. It adds no setting and refuses none that
0.30.0 accepts. The console still cannot reach the engine through its own public address, so
keep `CORE_INTERNAL_URL` and `CORE_API_INTERNAL_URL` on a proxy inside your network. The email
template preview now loads in a frame from the console's address, under a policy of its own.
A proxy that sets `X-Frame-Options: DENY`, or a `Content-Security-Policy` with
`frame-ancestors 'none'`, on every console response leaves the preview empty. The console
refuses every style element, so one a proxy writes into its pages no longer applies. The
webhook form offers only the `after_` events, because a webhook saved with a `before_` event
never sent a delivery. Give any such webhook the `after_` event it was meant for. Console 0.31.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`.
[Docker Compose](docker-compose.md#upgrading-to-console-0310) explains each step.

## Upgrading to 0.66.0

Console 0.30.0 also runs in front of engine 0.66.0, so this step changes only the engine image,
and [console 0.31.0](#upgrading-to-console-0310) follows it. The release adds no setting,
refuses none that 0.65.0 accepts and adds no migration. It is built
with Go 1.27.5, which fixes six standard library advisories the engine reaches. With
`DATABASE_REPLICA_URL` set, the replica now serves the reads that tolerate lag, where earlier
releases sent every read to the primary, so check that it is reachable and keeps up. With
`OTEL_EXPORTER_OTLP_ENDPOINT` set, every database query adds a span to its trace. With
`RATE_LIMIT_BACKEND=redis`, the engine logs its start line at Info in place of a warning. A
builder site made from a preset can now add content types and published
[sample entries](../builder/sites-and-pages.md#sample-entries). From 0.64.0 or earlier, the next
section still applies. The engine still reads `ADMIN_CONSOLE_KEY`, and console 0.30.0 is also
published under `ghcr.io/lyeve-labs/lyeve-admin`, so finish the moves the 0.62.0 section names
if you have not. [Docker Compose](docker-compose.md#upgrading-to-0660) explains each step.

## Upgrading to 0.65.0 and console 0.30.0

Upgrade the engine before the console. Console 0.30.0 also runs in front of engine 0.64.0, and
its tenant limit page then reads the global limit as before. Neither release adds a setting.
A tenant's own [rate limit](../features/rate-limiting.md#give-a-tenant-its-own-limit) now
replaces `RATE_LIMIT_RPS` and the global limit for that tenant's requests, where it applied
beside them, so review the tenants that set one. Remove `RATE_LIMIT_PER_TENANT`, which 0.65.0
no longer reads and warns about at start. Health probes are never rate limited. The first
start indexes every content entry, so on an install with many entries it takes longer. From
0.63.2 or earlier, the next section still applies, with 0.65.0 in place of 0.64.0.
[Docker Compose](docker-compose.md#upgrading-to-0650-and-console-0300) explains each step.

## Upgrading to 0.64.0 and console 0.29.1

Upgrade the engine before the console. Console 0.29.1 also runs in front of engine 0.63.2. Only
engine 0.64.0 states how long a licensed install blocks an address and account pair, which lets
the sign-in page name those minutes. Neither release adds a setting or refuses one that
0.63.2 and 0.29.0 accept. On MySQL, stop the engine of the earlier release before the 0.64.0
engine starts. The two name the engine's own locks differently, and the leader lock of
[scheduled jobs](../features/scheduled-jobs.md) too. Until the earlier one stops, both can run
the same scheduled job. From 0.62.0 or earlier, go straight to 0.64.0. Its first start
puts back rich text that 0.55 to 0.62 rewrote, such as a link's `&region` stored as `®ion`.
It changes a value only where it is exactly what that rewrite made of it. Everything in the next section
still applies, with 0.64.0 in place of 0.63.2. Clients that read the
[rate-limit headers](../features/rate-limiting.md#what-a-limited-client-sees) see new values,
and a content type's `GET` answer can be sent back unchanged with
[`PUT`](../features/schema-changes.md#save-a-change).
[Docker Compose](docker-compose.md#upgrading-to-0640-and-console-0291) explains each step.

## Upgrading to 0.63.2 and console 0.29.0

Upgrade the engine before the console, because console 0.29.0 calls routes that only engine
0.63.0 and later serve. Neither release adds a setting or refuses one that 0.63.0 and 0.28.0
accept. From 0.62.0 or earlier, go straight to 0.63.2 and skip 0.63.0 and 0.63.1. Each of those
mishandles rich text stored as plain text when its first start cleans the stored values. Engine
0.63.0 joins the paragraphs, and 0.63.1 shows `&lt;` where a `<` was written. Engine 0.63.2
keeps the paragraphs and the characters as written, but it leaves the values an earlier 0.63
release already cleaned, so restore those from a backup taken before the upgrade, or edit them.
Everything in the next section still applies. Console 0.29.0 creates and binds a builder site's
server key on the **Builder settings** tab of **Settings > Builder connections**, and turns the
MCP server on under **Settings > MCP server**. Both releases still read `ADMIN_CONSOLE_KEY`, and
console 0.29.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`, so finish the moves
the 0.62.0 section names if you have not.
[Docker Compose](docker-compose.md#upgrading-to-0632-and-console-0290) explains each step.

## Upgrading to 0.63.0

Console 0.28.0 stays the console for engine 0.63.0, so only the engine changes. The release adds
no setting and refuses none that 0.62.0 accepts, and the engine applies its new migrations on its
first start. The MCP server now starts on every install, and each tenant's server stays off until
an administrator turns it on with `PUT /api/admin/mcp/settings`. Without `ai-pro` a tenant holds
one connected agent. AI also starts on every install: without a license a tenant connects one AI
provider and keeps transcripts for 30 days, and a license that includes `ai` counts as `ai-pro`.
A `LYEVE_PLUGINS` that names features has to include `mcp` and `ai` to start them. Every write
now cleans an `html` rich text value, and the first start cleans the values already stored in
the background. An admin reaches every content type until an access rule names `admin` there.
A builder site's forms read a refused post back only with the site's server key, which console
0.28.0 cannot create, so bind it with the API before you deploy the site. The engine
still reads `ADMIN_CONSOLE_KEY`, and console 0.28.0 is also published under
`ghcr.io/lyeve-labs/lyeve-admin`, so finish the moves the next section names if you have not.
An install on a release before 0.62.0 reads the next section first.
[Docker Compose](docker-compose.md#upgrading-to-0630) explains each step.

## Upgrading to 0.62.0 and console 0.28.0

Upgrade the engine before the console. Neither release adds a setting or refuses one that
0.61.0 and 0.27.0 accept, and the engine applies its new migrations on its first start. The
builder now starts on every install, free with 2 sites per tenant, 10 pages in each and 20 in
all, and a `LYEVE_PLUGINS` that names features has to include `builder` to start it. With a
license that includes `ai`, every signed-in role sees the assistant in the console's header.
`GET /api/admin/openapi.json` answers every signed-in role with the operations that role may
call. Under a CPU limit of one core or less, the engine runs its scheduler on one thread unless
`GOMAXPROCS` or `CPU_QUOTA` says otherwise. Engine 0.62.0 is built with Go 1.27.4, which fixes
a crash a client could cause in its HTTP server. As with 0.61.0, both releases still read
`ADMIN_CONSOLE_KEY`, and a later minor release stops, so rename it to `LYEVE_CONSOLE_KEY` if
you have not. Console 0.28.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`, but run
`ghcr.io/lyeve-labs/lyeve-console`. An install on 0.60.2 also reads the 0.61.0 changes, which
still apply: content entries without `schema_name`, list filters on numbers and relations that
answer `400`, and messages that say content type where they said schema. An install on a
release before 0.60.2 reads the next section first.
[Docker Compose](docker-compose.md#upgrading-to-0620-and-console-0280) explains each step.

## Upgrading to 0.60.2 and console 0.26.0

Engine 0.60.0 and 0.60.1 have no published image, so run 0.60.2. Upgrade the engine before the
console. Engine 0.60.0 refuses to start with an `APP_ENV` other than `production` or
`development`, a `METRICS_TOKEN` shorter than 32 characters, or a `JWT_SECRETS` entry shorter
than 16, and with a placeholder in either secret. Rename `ADMIN_CONSOLE_KEY` to
`LYEVE_CONSOLE_KEY` on both images, and `ADMIN_CONSOLE_KEY_PREVIOUS` to
`LYEVE_CONSOLE_KEY_PREVIOUS` on the engine. The old names work for one more minor release. A
console with an `https` `ORIGIN` refuses to start without `ADDRESS_HEADER`. A Loki or
Elasticsearch log sink on your own network needs that network in
`LOGGING_ALLOWED_PRIVATE_NETWORKS`.
[Docker Compose](docker-compose.md#upgrading-to-0602-and-console-0260) explains each step, a
SAML change in 0.60.2, and two changes your clients see: cached reads made with a credential
and a realtime key's content scope.

## Upgrading to console 0.25.0

Console 0.25.0 is published as `ghcr.io/lyeve-labs/lyeve-console`, so run that image from now
on. Every 0.25 release is also published under `ghcr.io/lyeve-labs/lyeve-admin` with the same
tags and digests. The old name has received every release through 0.35.1 so far, and the tags
already published there stay.
[Docker Compose](docker-compose.md#upgrading-to-console-0250) has the details.

## Upgrading to 0.58.0 and console 0.24.0

Upgrade the engine before the console, and back up the database first. A new install's setup
token is on the engine's standard error, outside the log. With implicit TLS off, a send to a
mail relay that does not offer STARTTLS fails, so fix the relay before you upgrade. A quota's
grace period now delays its block. Console 0.24.0 asks for an organization at sign-in only with
`SIGN_IN_ORGANIZATION=true`.
[Docker Compose](docker-compose.md#upgrading-to-0580-and-console-0240) explains each step and
the changes your API clients and your directory see.

## Upgrading to 0.57.0 and console 0.23.0

Upgrade the engine before the console, and back up the database first. On MySQL or SQL Server,
stop every engine container before you start 0.57.0: its first start rebuilds the accounts
table, which took about 18 seconds per million accounts on MySQL and about 3 seconds per
million on SQL Server on a test host, and an older engine must not run beside it. Content
events about entries saved in the console now carry their fields at the top level of `data`.
[Docker Compose](docker-compose.md#upgrading-to-0570-and-console-0230) explains each step and
the changes your API clients, webhook receivers and flows see.

## Upgrading to 0.56.0 and console 0.22.0

Upgrade the engine before the console: console 0.22.0 reads content history from engine 0.56.0.
Back up the database first, because an engine before 0.56.0 refuses to start on a database
0.56.0 has upgraded. A tenant that already holds content keeps content history on for every
content type. [Docker Compose](docker-compose.md#upgrading-to-0560-and-console-0220) explains
each step and the changes your API clients see.

## Upgrading to 0.55.0 and console 0.21.0

Upgrade the engine before the console: console 0.21.0 needs engine 0.55.0 or later. Stop every
engine container before you start 0.55.0, because an older engine beside it breaks the audit
hash chain. Review your retention policies first, because the first boot enforces them. A tenant
with an active legal hold can no longer be deleted and answers `409`. A mail relay on loopback or
a private network needs every address its name resolves to in `SMTP_ALLOWED_PRIVATE_NETWORKS`,
both `127.0.0.1` and `::1` for `localhost`. Run one console container, or give your proxy cookie
affinity when you run several. [Docker Compose](docker-compose.md#upgrading-to-0550-and-console-0210)
explains each step and the changes your API clients see.

## Next

- [Docker Compose](docker-compose.md): the whole stack in two files.
- [Kubernetes](kubernetes.md): the same images on a cluster.
- [Production checklist](production-checklist.md): what to confirm before go-live.
