---
title: Deploy with Docker Compose
description: "Run the engine, LyEve Console, Postgres and a TLS proxy on one host with one Compose file."
sidebar:
  order: 14
covers:
  api:
    - "GET /api/admin/content/rich-text-repairs"
    - "GET /api/admin/openapi.json"
    - "POST /api/admin/auth/mfa-verify"
    - "POST /api/admin/debug/gc-config"
    - "POST /api/admin/gdpr/erase"
    - "POST /api/admin/gdpr/export"
    - "POST /api/admin/gdpr/subject-digests"
    - "POST /api/admin/mcp"
    - "POST /api/admin/migrate/apply"
    - "POST /api/admin/schemas/migrate"
    - "POST /api/admin/schemas/{name}/preview"
    - "POST /api/admin/schemas/{name}/preview-ddl"
    - "POST /api/admin/setup"
    - "POST /api/admin/users"
    - "POST /api/v1/auth/token"
    - "POST /api/v1/mcp"
    - "PUT /api/admin/mcp/settings"
    - "PUT /api/admin/schemas/form-erasure"
    - "PUT /api/admin/schemas/{name}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

This page gives you the whole stack in two files. The stack has four parts:

- the engine (`ghcr.io/lyeve-labs/lyeve-core`), which serves the APIs,
- LyEve Console (`ghcr.io/lyeve-labs/lyeve-console`), the web screens you manage it from,
- a Postgres database,
- a Caddy proxy, which obtains TLS certificates for your domain.

You copy both files, write a `.env` file with the secrets, and run `docker compose up -d`.

:::tip[Best for]
- **Production on one server**, with the console and TLS included.
- **Evaluating everything** on a machine you control, the console's screens included.
:::

:::note[Use something else when]
You need more than one engine replica or failover. Use [Kubernetes](kubernetes.md), and read
[Scaling](../scaling/index.md).
:::

## Before you start

- A server with Docker and Docker Compose, which gives you the `docker compose` command.
- Ports 80 and 443 open to the internet. Caddy needs both to obtain certificates.
- Two DNS names pointing at the server, such as `admin.yourdomain.com` and `api.yourdomain.com`.
  The first serves the console. The second serves the Content API to your sites and apps.
- `openssl`, to generate the secrets.

## The Compose file

1. Make a directory for the stack on the server, and work inside it.
2. Save this file there as `docker-compose.yml`:

   ```yaml
   # docker-compose.yml
   services:
     db:
       image: postgres:16
       restart: unless-stopped
       # The database serves TLS so the engine connects with sslmode=require.
       # The Debian-based image ships a self-signed certificate, which
       # sslmode=require accepts.
       command:
         - -c
         - ssl=on
         - -c
         - ssl_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
         - -c
         - ssl_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
       environment:
         POSTGRES_USER: lyeve
         POSTGRES_PASSWORD: ${DB_PASSWORD}
         POSTGRES_DB: lyeve
       volumes:
         - db-data:/var/lib/postgresql/data
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U lyeve -d lyeve"]
         interval: 10s
         timeout: 5s
         retries: 5

     engine:
       image: ghcr.io/lyeve-labs/lyeve-core:latest
       restart: unless-stopped
       mem_limit: 1g
       environment:
         DATABASE_URL: postgres://lyeve:${DB_PASSWORD}@db:5432/lyeve?sslmode=require
         JWT_SECRET: ${JWT_SECRET}
         ENCRYPTION_KEY: ${ENCRYPTION_KEY}
         LYEVE_AUDIT_HMAC_KEY: ${AUDIT_HMAC_KEY}
         LYEVE_CONSOLE_KEY: ${LYEVE_CONSOLE_KEY}
         RATE_LIMIT_RPS: "100"
         SECURE_COOKIE: "true"
         CORS_ORIGINS: https://admin.yourdomain.com
         LYEVE_CONSOLE_URL: https://admin.yourdomain.com
         TRUSTED_PROXIES: 172.28.0.0/24
         LYEVE_LICENSE_KEY: ${LYEVE_LICENSE_KEY:-}
         LYEVE_PLUGINS: ${LYEVE_PLUGINS:-}
       volumes:
         - engine-state:/var/lib/lyeve
         - uploads-data:/app/uploads
       depends_on:
         db:
           condition: service_healthy

     admin:
       image: ghcr.io/lyeve-labs/lyeve-console:latest
       restart: unless-stopped
       environment:
         ORIGIN: https://admin.yourdomain.com
         CORE_INTERNAL_URL: http://proxy:8080
         CORE_API_INTERNAL_URL: http://proxy:8080
         LYEVE_CONSOLE_KEY: ${LYEVE_CONSOLE_KEY}
         ADDRESS_HEADER: X-Forwarded-For
         XFF_DEPTH: "1"
       depends_on:
         - proxy

     proxy:
       image: caddy:2
       restart: unless-stopped
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./Caddyfile:/etc/caddy/Caddyfile:ro
         - caddy-data:/data
       depends_on:
         - engine

   networks:
     default:
       ipam:
         config:
           - subnet: 172.28.0.0/24

   volumes:
     db-data:
     engine-state:
     uploads-data:
     caddy-data:
   ```

3. Save this file next to it as `Caddyfile`. The proxy reads it:

   ```text
   # Caddyfile

   # Reachable inside the Compose network only. The console's server sends its
   # engine calls here. The hop is plain HTTP, so the proxy tells the engine the
   # browser's side was HTTPS. Without that, SECURE_COOKIE=true answers every
   # call with a redirect.
   http://proxy:8080 {
     handle /api/admin/* {
       reverse_proxy engine:3001 {
         header_up X-Forwarded-Proto https
       }
     }
     handle {
       reverse_proxy engine:3002 {
         header_up X-Forwarded-Proto https
       }
     }
   }

   # The console. The browser also calls the engine's APIs on this origin.
   admin.yourdomain.com {
     handle /api/admin/* {
       reverse_proxy engine:3001
     }
     handle /api/* {
       reverse_proxy engine:3002
     }
     handle /.well-known/* {
       reverse_proxy engine:3002
     }
     handle {
       reverse_proxy admin:3002
     }
   }

   # The Content API for your sites and apps.
   api.yourdomain.com {
     reverse_proxy engine:3002
   }
   ```

4. Replace `yourdomain.com` with your domain in both files. Caddy then obtains a certificate for
   each public name.

The engine listens on two ports inside the network. Port 3001 serves the admin API under
`/api/admin/`, and port 3002 serves the Content API. The console also listens on 3002, in its
own container.

What the engine settings in the Compose file do:

- `DATABASE_URL` points the engine at the `db` service.
- `LYEVE_CONSOLE_KEY` is a key the console and the engine share. The console signs its calls to
  the engine with it, so both services read the same value.
- `RATE_LIMIT_RPS` caps the requests each client address makes per second. Production refuses
  to start without it.
- `SECURE_COOKIE` marks the sign-in cookies as HTTPS only.
- `CORS_ORIGINS` and `LYEVE_CONSOLE_URL` name the console's public address. Mail for password
  resets and sign-in links points at `LYEVE_CONSOLE_URL`.
- `TRUSTED_PROXIES` names the network the engine trusts to report a client's address. It is the
  subnet the Compose file gives its network. If you change one, change the other. If Docker
  refuses to create the network because the subnet overlaps one it already has, choose another
  private subnet and write it in both places.

`mem_limit` caps the engine's memory. The engine sets Go's soft memory limit to 85% of it. Near
the cap it collects garbage harder instead of being killed. Raise the cap if the engine serves
large lists or many tenants. Without a container limit, the soft limit is 85% of the host's
memory. Set `MEMORY_LIMIT_BYTES` or `GOMEMLIMIT` to choose another.

:::note[PostgreSQL 18]
From PostgreSQL 18, the official image keeps its data one level deeper and refuses to start
with a volume at `/var/lib/postgresql/data`. A new install on 18 mounts the volume at
`/var/lib/postgresql` instead. An existing install keeps its path while it stays on its
PostgreSQL version.
:::

## Secrets and the `.env` file

Compose fills each `${VAR}` in the Compose file from a `.env` file in the same directory. Keep
every secret there, and keep that file out of version control.

1. Generate the file once, in the stack's directory:

   ```bash
   cat > .env <<SECRETS
   DB_PASSWORD=$(openssl rand -hex 24)
   JWT_SECRET=$(openssl rand -hex 32)
   ENCRYPTION_KEY=$(openssl rand -hex 32)
   AUDIT_HMAC_KEY=$(openssl rand -hex 32)
   LYEVE_CONSOLE_KEY=$(openssl rand -hex 32)
   LYEVE_LICENSE_KEY=
   LYEVE_PLUGINS=
   SECRETS
   ```

   The command prints nothing. The file holds one random value for each secret.

2. Copy `JWT_SECRET` and `ENCRYPTION_KEY` to a durable place, such as a password manager.
   `ENCRYPTION_KEY` encrypts stored secrets such as MFA seeds and OAuth client secrets. A new
   value makes them unreadable.

What each value is for:

- `DB_PASSWORD` is the database password. The `db` and `engine` services both read it.
- `JWT_SECRET` and `ENCRYPTION_KEY` are required. `ENCRYPTION_KEY` must differ from
  `JWT_SECRET` and hold at least 32 characters.
- `AUDIT_HMAC_KEY` keys the audit log's hash chain. It must be exactly 64 hex characters, which
  `openssl rand -hex 32` gives.
- `LYEVE_CONSOLE_KEY` is the key the console and the engine share.
- `LYEVE_LICENSE_KEY` holds your license key. Leave it empty to run the free features only.
- `LYEVE_PLUGINS` limits which features start. Empty starts every feature the license allows.

Each engine and console variable in these files is explained on
[Docker images](docker.md), and every engine variable on
[Configuration](../reference/configuration.md). `APP_ENV` defaults to `production`, which
refuses a weak configuration, as
[Configuration](../reference/configuration.md#what-production-refuses) lists.

## Persistence

Four volumes hold state:

- `db-data` holds the database. Every tenant, entry and user lives here.
- `engine-state` holds the signing key and the cached license. Lose it and every issued token
  stops working, so every user signs in again.
- `uploads-data` holds uploaded media when storage is on local disk, the default.
- `caddy-data` holds the proxy's TLS certificates.

Keeping `engine-state` does not keep sessions through a restart. Refresh tokens live in the
engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis. So after a
restart, each person signs in again once their access token expires, 15 minutes by default.

Back up `db-data` and `uploads-data` together, and keep a copy of `engine-state`. To keep media
off the host, point storage at an S3-compatible bucket instead. See
[Object storage](../features/object-storage.md).

## Bring it up

1. Start the stack:

   ```bash
   docker compose up -d
   ```

   Compose starts the database first. Once its health check passes, it starts the engine, the
   proxy and the console, and prints `Started` for each container.

2. Watch the engine apply its migrations and boot. Press Ctrl+C to stop following the log. The
   engine keeps running.

   ```bash
   docker compose logs -f engine
   ```

3. Check that every container runs:

   ```bash
   docker compose ps
   ```

   The `STATUS` column reads `(healthy)` for `db`, `engine` and `admin` once each is ready. On
   a test host that took about 15 seconds. The `proxy` row reads `Up` with no health state.

   The engine waits for the database health check because it applies its migrations when it
   starts. Its image carries its own health check, which asks `/healthz`. The image has no
   shell, so do not replace that check with a `CMD-SHELL` one.

4. Ask the engine whether it is ready. The engine maps no host port, so ask from inside the
   network. The Caddy image has `wget`:

   ```bash
   docker compose exec proxy wget -qO- http://engine:3001/readyz
   ```

   A ready engine answers with `"status": "ok"` and each check it ran:

   ```json
   {
     "status": "ok",
     "checked_at": "2026-12-17T15:50:09Z",
     "checks": [
       {"name": "database", "passed": true, "took": "90.11µs"},
       {"name": "disk", "passed": true, "took": "6.39µs"},
       {"name": "goroutines", "passed": true, "took": "410ns"},
       {"name": "pool_utilization", "passed": true, "took": "650ns"},
       {"name": "plugins", "passed": true, "took": "14.45µs"}
     ]
   }
   ```

   [Health endpoints](docker.md#health-endpoints) says what each probe checks.

## Create the first administrator

The first administrator is a super admin, the role that manages the whole instance. Creating it
takes a setup token, a one-time code the engine prints at startup while no account exists.

1. Read the token from the engine's output:

   ```bash
   docker compose logs engine | grep setup_token
   ```

   The answer is one line. The value after `setup_token=` is the token, 48 hex characters:

   ```text
   engine-1  | setup_token=dda51eee...
   ```

   The engine writes the token to its standard error, not to its log, and
   `docker compose logs` shows both. The log carries a line that starts with
   `setup: no account exists yet` and says where the token went, without the token. The token
   works until the first super admin exists. A restart before then prints a new token, so use
   the latest line.

   To choose the token yourself, set `LYEVE_SETUP_TOKEN` on the engine, 16 characters or more.
   Set it when you run more than one engine, because each one prints its own token.

2. Create the account in the console or with the API.

<div class="paths">
<div data-path="console">

1. Open `https://admin.yourdomain.com`. A fresh instance sends you to `/setup`, a page titled
   **Set up LyEve**, at the step **Create the first super admin**.
2. Paste the token into **Setup token**.
3. Enter your email address in **Email**.
4. Enter a password in **Password**, and the same password in **Confirm password**.
5. Choose **Create super admin account**.

The console signs you in and opens the **Dashboard**.

</div>
<div data-path="api">

Send the token with your email address and password. Replace `<the token>` with the value after
`setup_token=`:

```bash
curl -X POST https://admin.yourdomain.com/api/admin/setup \
  -H "Content-Type: application/json" \
  -d '{"email": "you@yourdomain.com", "password": "<a password>", "setup_token": "<the token>"}'
```

A success answers `201` with the new account in `user`, a session token in `token` and a
`csrf_token`. Send the session token as `Authorization: Bearer <token>` on later admin calls:

```json
{
  "csrf_token": "uBdZ-uw8...",
  "token": "eyJhbGci...",
  "user": {
    "created_at": "2026-12-17T15:51:55.493846Z",
    "disabled": false,
    "email": "you@yourdomain.com",
    "id": "3bc199b1-396b-42c9-a8fb-4f9ee4c9c0b8",
    "roles": ["super_admin"],
    "tenant_id": "",
    "tenant_local": false
  }
}
```

A token that is wrong, or that a finished setup already retired, answers `401` with the code
`AUTH_SETUP_TOKEN_INVALID`.

</div>
</div>

The password has to meet the default policy: at least 12 characters, with an upper-case letter,
a lower-case letter and a digit. A password that breaks a rule is refused with a message that
names it, such as `Password must be at least 12 characters.`

Signing in to the console exercises the whole path: the proxy, the console, the engine and
Postgres.

## Upgrades

Pull the new images and recreate the containers. The engine applies any new migrations when it
starts:

```bash
docker compose pull engine admin
docker compose up -d
```

`latest` follows every stable release. For a deliberate upgrade, pin both images to a version
tag, such as `ghcr.io/lyeve-labs/lyeve-core:0.70.1` and `ghcr.io/lyeve-labs/lyeve-console:0.36.0`.
Then change the tags when you choose to.

Upgrade the engine before the console. A console release can call routes that only the engine
release beside it serves. A new console in front of an older engine shows errors on those
pages. Each section below names the releases it covers and what to do before you start.

### Upgrading to engine 0.70

Go straight to 0.70.1. It is 0.70.0 with one fix, for text made of links inside links, which could
hold a processor for seconds. It adds no step of its own. Read these before you start:

- **Set `LYEVE_CONSOLE_KEY` first.** The engine no longer reads `ADMIN_CONSOLE_KEY` or
  `ADMIN_CONSOLE_KEY_PREVIOUS`. An engine that holds only an old name starts with no console key
  and logs a warning. Sign-in limits then count everyone who uses the console as one client, so
  one person's failed attempts can lock out the rest. Rename the variables in `.env` and in the
  `environment` block of both `engine` and `admin`, and keep their values. Console 0.26.0 and
  later reads the new name.
- **Rename a custom role called `site_member`.** The engine now reserves that name. An account
  that holds it and no other role cannot sign in.
- **Give API keys read access to related types.** Every caller below admin now needs read access
  to a content type to set a relation to it, or the write answers `422`. A key needs a scope such
  as `content.category:read`, the type in its `schemas` list when it has one, and a role that may
  read the type. [Let a key write content](../features/api-keys.md#let-a-key-write-content) shows
  the steps.
- **Check clients that filter on a text field with options.** On MySQL and SQL Server such a
  filter now matches the exact value, as on PostgreSQL. A client that sends `Open` for the option
  `open` gets fewer entries from equality and `in`, and more from `ne` and `nin`.
- **Check your AI server.** An OpenAI-compatible provider has to accept the `stream_options`
  field, because the assistant asks for a streamed answer.
- **Move scripts off two AI routes.** `POST /api/admin/ai/assist/flow` and
  `POST /api/admin/ai/assist/flow/explain` are removed and answer `404`. The assistant route
  drafts and explains flows, as [Build a flow with the
  assistant](../how-to/build-a-flow-with-the-assistant.md) shows.
- **Update alerts on shed requests.** With `BACKPRESSURE_ENABLED`, a refusal for want of a
  database connection carries `X-Shedding-Reason: database_wait` and the code `DATABASE_BUSY`,
  where it carried `pool_pressure`. Remove `BACKPRESSURE_POOL_PRESSURE_THRESHOLD`, which has no
  effect. With no setting at all, a request that waits more than 5 seconds for a connection
  answers `503` with the same code.
- **Expect `404` for a `locale` on public delivery.** A request with a language tag in `locale`
  answered `400` before. Any other value still answers `400`.
- **Expect a role change to sign the person out.** Changing an account's roles ends its sessions.

After the upgrade, have an admin check the **Preview address** and **Allowed origin** of each
builder site once. From 0.70 only an admin or a super admin can change them, but an address stored
earlier stays as it was. The site setting `preview_ttl_seconds` has no effect, and a preview token
lives ten minutes.

```bash
docker compose pull engine admin
docker compose up -d
```

### Upgrading to engine 0.69.2

Engine 0.69.2 fixes the relay settings saved from the **Email** feature's settings. An earlier
release stored them under names the relay never read, so that relay sent no mail. At start,
0.69.2 moves them to `SMTP_HOST` and the other relay settings, and encrypts the user name and
password. The relay uses the moved settings after the next restart, or after you next save a
setting.

When a relay is already set, in the environment or under **Fallback transport**, the engine
removes the old settings and keeps that relay. Without `ENCRYPTION_KEY` the engine cannot
encrypt a saved password, so it removes the password and logs a warning. Enter the password
again after you set the key.

### Upgrading to engine 0.69.1 and console 0.35.0

Upgrade the engine to 0.69.0 or later before the console, or with it. From 0.69.0 the engine
asks the signed-in person to confirm these writes, and console 0.35.0 sends that confirmation:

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
own database. The `lyeve` user this page's Compose file creates holds them. [Create a database
user](database-user.md#the-warning-at-start) shows how to give the engine a user of its own. In
console 0.35.0, the header button and the dialog that Ctrl+K opens read **Go to**. The
**Search** page keeps its name.

```bash
docker compose pull engine admin
docker compose up -d
```

### Upgrading to engine 0.68.0 and console 0.34.0

Upgrade the engine first, then the console. Console 0.34.0 sets field keys that only engine
0.68.0 knows. They are the options of a text field, the slug type, Read-only, the fields of a
json field and indexes over several fields. Its AI usage period and its note on imports past their
retention need the plugin releases engine 0.68.0 carries. The engine adds five optional
settings and refuses an audit key that 0.67.0 accepted. Read these before you start:

- **Check the audit key first.** In production the engine refuses to start when
  `LYEVE_AUDIT_HMAC_KEY` is 64 characters that are not hexadecimal, such as a base64 key.
  Engine 0.67.0 accepted such a key and signed the audit chain with a key of zeros. Set a key
  from `openssl rand -hex 32`. Then have a super admin send the
  [rehash](../features/audit-log.md#verify-the-chain) with `previous_key` set to 64 zeros, the
  key the chain ran on, so the chain verifies under the new key.
- **Oversized request headers are refused.** The engine answers `431` when a request line and
  its headers pass 64 KiB, where it read up to 1 MB. No setting changes it. With the
  [web application firewall](../features/web-application-firewall.md) on, a path and query
  string past 16 KiB answers `414`, and headers past 32 KiB answer `431`, before any rule runs.
  A custom firewall rule whose pattern is too costly is refused with `422`. A stored one is
  skipped at start with a warning that names its tenant and id.
- **Five plugins can delete old rows.** `BULK_IMPORT_ROW_RETENTION_DAYS`,
  `RECOMMENDATIONS_BEHAVIOR_RETENTION_DAYS`, `SEARCH_ANALYTICS_RETENTION_DAYS`,
  `WAF_VIOLATION_RETENTION_DAYS` and `WEBHOOK_DELIVERY_RETENTION_DAYS` delete rows older than
  that many days, at start and then every hour. Unset, every row stays, as before.
- **Content type saves refuse more.** These saves answer `422`, naming the field:
  - a validation rule no write can pass, such as an unknown rule or a `regex` that does not
    compile,
  - an `enum` with no values, or a default the field's type refuses,
  - a `custom:<name>` rule whose validator no plugin registered and whose body is not a
    pattern,
  - a `belongs_to` or `many_to_many` toward a type that has no table yet,
  - a `many_to_many` to its own type,
  - a preset document with a key a save does not take.

  A key a save does not take answers `400` and names the key. A definition stored before is
  left as it is, and the engine logs each such field once at start. Its next save is refused
  until the field is fixed.
- **Public search rules cannot name a private field.** Setting a public search rule whose
  field list or condition names a field marked private answers `422`. A rule stored before
  keeps working without that field. A condition on a field turned private admits no entry until
  you change the rule. Public search also leaves out a title or slug the content type marks
  private. See [Search](../features/search.md).
- **A role that cannot update a type sees published entries only.** A console role that may
  read a content type but not update it no longer sees its drafts or archived entries, in the
  console lists, the counts or admin search. A draft it names by id or slug answers `404`.
- **Templates lose `range`, `template` and `block`.** An email template that uses one is
  refused on save. One stored before falls back to the next locale, then to the built-in body,
  and logs a warning that names the tenant and the key. A `template` export that uses one answers
  `400` when you start or schedule it.
- **Long-lived connections have limits.** The GraphQL subscription socket takes at most 1,000
  open sockets per tenant and 100 per client address, and answers `429` past either. A socket
  that sends no `connection_init` within 10 seconds is closed. The gRPC listener caps a
  connection at 250 concurrent streams and closes one with no stream after 5 minutes.
- **The token route meets the captcha.** With the [captcha](../features/captcha.md) on,
  `/api/v1/auth/token` counts toward the same threshold as the console's sign-in. Past it the
  route answers `400` with `captcha_verification_failed` until the request carries a solved
  `captcha_token`.
- **Loki streams carry three labels.** The Loki sink labels a stream by tenant, level and plugin
  only. Request, trace and span ids move into the log line, so a query that selected them as
  labels reads them with a line filter or the json parser instead.
- **Realtime events stay within one version during the rollout.** The realtime relay now names
  the install, so installs that share one Redis no longer receive each other's events. While old
  and new replicas run side by side, an event reaches only the replicas of its own version.
- **Tenant database addresses are checked whole.** A tenant database's PostgreSQL connection
  string can no longer replace its host. One with a second host, or with `host`, `hostaddr`,
  `port`, `service` or `servicefile` as a URL query key, is refused. A stored string is checked the
  same way. Name the host and port in the address itself.
- **Some migrations take time.** On MySQL, the A/B testing plugin copies its experiments,
  exposures and conversions tables to change two columns to `VARCHAR(255)`. A large exposures
  table needs time and room for a copy. It stops the start before it changes anything
  while a `tenant_id` or `user_id` there is longer than 255 characters. On SQL Server, the first
  start rebuilds each unique field index in the background, beside the old one, so the index
  needs room twice. Standard and Express build it offline and hold writes to the table until it
  commits. Search on MySQL no longer uses triggers, so it migrates on managed hosts that refuse
  them.
- **Some routes move.** `POST /api/admin/schemas/{name}/preview` and
  `POST /api/admin/schemas/migrate` still answer and are removed in the next minor release. Call
  `POST /api/admin/schemas/{name}/preview-ddl` and `POST /api/admin/migrate/apply` instead.
- **The console's sign-in limit is fixed.** Console 0.34.0 allows 10 sign-in, setup, password
  reset and magic link attempts a minute from one address. It no longer reads
  `RATE_LIMIT_AUTH_WINDOW_MS` or `RATE_LIMIT_AUTH_MAX_ATTEMPTS`, so remove them.
- **The console screens change.** The schema builder sets the new field keys, and the entry
  form follows them. The content list publishes, unpublishes or deletes many entries at once. A
  button in the header, or Ctrl+K, finds any page. It reads **Search** on console 0.34.0 and
  **Go to** from console 0.35.0. A warning or a failure stays until you dismiss it. An editor no
  longer sees **Publish** on a draft. The AI providers usage row covers the last 30 days, with a
  choice of 7, 30 or 90.
- **The console key and the image name still apply.** Engine 0.68.0 and console 0.34.0 still
  read `ADMIN_CONSOLE_KEY`, and console 0.34.0 is also published as
  `ghcr.io/lyeve-labs/lyeve-admin`. Move to `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0
  notes below say.

```bash
docker compose pull engine
docker compose up -d engine
docker compose pull admin
docker compose up -d admin
```

### Upgrading to engine 0.67.0 and console 0.33.1

Console 0.33.1 is console 0.33.0 built on Node 26.15.1, which fixes a critical flaw in JSON
parsing that a crafted request could use to run code. A console already on 0.33.0 moves to
0.33.1 by its image tag alone.

Upgrade the engine first, then the console. Console 0.33.1 drafts flows in the assistant panel
only with engine 0.67.0, and an older engine refuses every assistant prompt sent while a flow is
open. Console 0.32.0 also runs in front of engine 0.66.0. The engine adds one optional setting,
`FLOW_EXPRESSION_MEMORY_BYTES`, and refuses a few definitions that 0.66.0 accepted. Read these
before you start:

- **Switch public flows off caller credentials first.** Check each published flow whose API
  request trigger is public. If its `api.call` or `content.fill` node uses `auth: caller`, it
  fails each time it runs after the upgrade. It answers again once its author switches the node to
  `auth: none` or `auth: variable` and publishes it, so find such flows and switch them before
  you upgrade. Saving, testing or publishing one now answers `422`. A public URL, a webhook URL
  and a custom path forward no visitor's credential to a node.
- **Flow answers keep the engine's headers.** A response node passes on only `Content-Type`,
  `Cache-Control`, `Content-Disposition`, `Content-Language`, `ETag`, `Last-Modified`, `Vary`
  and `Location`. Every flow answer is served under a content security policy with `sandbox`, so
  an HTML page a flow serves runs no script, submits no form and applies no inline style. A
  flow redirects only to the host it was called at or to a host its trigger lists in
  `redirect_hosts`, and any other redirect fails the run. An answer a CDN cached before the
  upgrade keeps the old headers until it expires or you purge it.
- **Testing or publishing a flow that reaches credentials needs an admin session.** Such a flow
  names a datasource, reads a secret variable or calls with `auth: variable`. Only a signed-in
  admin or super admin tests and publishes it. An editor, an admin token or an API key
  gets `403`, so a pipeline that publishes such flows with a token signs in instead. A flow
  published before the upgrade keeps running.
- **Flow expressions share a memory ceiling.** The expressions of every run on a server share
  256 MiB. `FLOW_EXPRESSION_MEMORY_BYTES` sets another number of bytes. One tenant's runs hold
  at most half of it, and one run builds at most 64 MiB in at most 50 million steps.
  [Expressions](../reference/flow-definition.md#expressions) has the details.
- **A webhook trigger can require a signed timestamp.** A sender that signs `X-Flow-Timestamp`
  is refused more than five minutes from the server's clock. Turn on `require_timestamp` once
  every sender signs one. Senders without a timestamp keep working while it is off.
- **Webhooks name only the events they are sent.** The upgrade removes `before_create`,
  `before_update` and `before_delete` from stored webhooks. A webhook left with no event fires
  on nothing, as before. The admin routes answer `400` for any other event name. A
  configuration bundle that names one applies nothing. An engine in
  [stateless mode](stateless-mode.md) does not start while a webhook it declares names one.
- **A many-to-many field is written with the entry.** Before, the Content API dropped a
  `many_to_many` field. Now a create, an update or a bulk create writes its links, and an
  update replaces them. A client that sends such a field with old ids
  now changes the links, so check what it sends. A `has_one` or `has_many` value that differs
  from what a read returns answers `422`, where it was dropped.
  [Relations](../concepts/data-model.md#relations) has the rules.
- **Content type saves refuse more.** These saves answer `422`:
  - two fields with the same name, in any letter case,
  - a relation field with no `relation_to`,
  - a content type named `presets`, `export`, `import` or `migrate`,
  - a save that would take a table past the database's limits.

  A stored definition that repeats a field name is repaired at start, keeping the first field
  of the name. Each tenant has a budget of 2,000 content type changes in five minutes, presets
  and bundles included. A change past it answers `429`. See
  [Schema changes](../features/schema-changes.md#limits).
- **Public reads leave private fields out.** Public search never matches, quotes or indexes a
  field marked private, and the translation resolve route never serves one. With search on
  Elasticsearch or Meilisearch, choose **Rebuild index** under **Search > Settings** once after
  the upgrade.
- **The translation resolve route serves without a license again.** It serves what an
  `@anonymous` read rule opens, and writing that rule needs no license. See
  [Localization](../features/localization.md#resolve-an-entry-without-signing-in).
- **Behind a proxy that ends TLS, the engine's calls to itself work.** The engine calls its
  own API, for example when the console assistant reads the API description. With
  `SECURE_COOKIE=true` and a `TRUSTED_PROXIES` that leaves out loopback, such a call was
  redirected to HTTPS. It now reaches the engine with no change from you.
- **Two more fixes need nothing from you.** A confirmed password reset or a password change
  lifts the sign-in lockout on the account, on every replica. Two refreshes of the tenant usage
  and activity rollups that overlap no longer fail or store a tenant's row twice.
- **The console reaches the engine through its own public address again.** Since console
  0.32.0, a `CORE_INTERNAL_URL` that names the console's public address finishes setup and signs
  in. The Compose file's `http://proxy:8080` keeps the hop inside the network, so leave it.
- **The console screens change.** The flow editor's **Assistant** tab is gone, and the
  assistant panel in the header drafts and explains flows. **What's new** in the header lists
  each release. A quota saved with a blank grace period gets 24 hours, where it stored 0 and
  blocked a tenant at once, so check the quotas saved that way. A feature your license does not
  include reads **Not included in your license**.
- **The console key and the image name still apply.** Engine 0.67.0 still reads
  `ADMIN_CONSOLE_KEY`, and console 0.33.1 is also published as `ghcr.io/lyeve-labs/lyeve-admin`.
  Move to `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below say.

```bash
docker compose pull engine
docker compose up -d engine
docker compose pull admin
docker compose up -d admin
```

### Upgrading to console 0.31.0

Console 0.31.0 runs in front of engine 0.66.0, so only the console changes. It adds no setting
and refuses none that 0.30.0 accepts. Read these before you start:

- **Upgrade the engine to 0.66.0 first.** From an older engine, follow
  [the 0.66.0 section](#upgrading-to-0660) and the ones it names, then come back here.
- **Keep the engine address inside the network.** Console 0.31.0 cannot reach the engine
  through its own public address. Set `CORE_INTERNAL_URL` and `CORE_API_INTERNAL_URL` to the
  proxy's private address, as the Compose file's `http://proxy:8080` does.
- **Leave the console's own headers in place.** The email template preview now loads in a
  frame from the console's address, under a policy of its own. A proxy that sets
  `X-Frame-Options: DENY`, or a `Content-Security-Policy` with `frame-ancestors 'none'`, on
  every console response replaces them, and the preview then stays empty. The Caddyfile above sets neither.
- **A style element no longer applies.** The console's content security policy refuses every
  style element and allows inline style attributes only. A style element a proxy writes into
  console pages no longer changes them. Brand the console under
  [Settings > Customization](../features/tenants.md#brand-the-console-per-tenant) instead.
- **Check webhooks that name a before event.** The webhook form offers only `after_create`,
  `after_update` and `after_delete`. A webhook saved with `before_create`, `before_update` or
  `before_delete` never sent a delivery for that event, so give it the `after_` event it was
  meant for.
- **Sign out says when it fails.** Before, when the engine could not end a session, the console
  showed the sign-in page while the session still worked. Now it keeps the person signed in,
  says so and offers **Try again**.
- **The image name still applies.** Console 0.31.0 is also published as
  `ghcr.io/lyeve-labs/lyeve-admin`. Move to `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0
  notes below say.

```bash
docker compose pull admin
docker compose up -d admin
```

### Upgrading to 0.66.0

Console 0.30.0 also runs in front of engine 0.66.0, so this step changes only the engine, and
[console 0.31.0](#upgrading-to-console-0310) follows it. The release adds no setting, refuses
none that 0.65.0 accepts and adds no migration. Read these before you start:

- **Upgrade for the Go fixes.** Engine 0.66.0 is built with Go 1.27.5. It fixes six standard
  library advisories the engine reaches, in HTTP/2, host names, multipart forms, JSON decoding
  and media type parsing. Five of them are excessive CPU or memory use.
- **With `DATABASE_REPLICA_URL` set, the replica now serves reads.** Earlier releases logged a
  warning at start and sent every read to the primary. Engine 0.66.0 sends the reads that
  tolerate lag to the replica, as [Read replicas](../scaling/index.md#read-replicas) describes,
  so check that the replica is reachable and keeps up before you upgrade. Its connections close
  after an hour, or after five minutes idle.
- **With `OTEL_EXPORTER_OTLP_ENDPOINT` set, every database query adds a span.** Earlier releases
  recorded none, so the collector now receives more spans for the same traffic.
  [Tracing under load](../scaling/index.md#tracing-under-load) says what a span holds and how
  to sample fewer traces.
- **With `RATE_LIMIT_BACKEND=redis`, the start line is Info.** The engine no longer warns at
  every start that the setting needs a plugin. It logs at Info that its own per-address limit
  counts in each process, beside the limit shared in Redis. An alert on the old warning stops
  firing.
- **Builder presets add sample entries.** Some presets have pages that list entries. A site made
  from one also makes content types such as `menu_items`, `services` or `projects`. It fills them
  with published entries anyone can read through delivery. A tenant that already has a content
  type of that name in another form is refused.
  [Sample entries](../builder/sites-and-pages.md#sample-entries) lists the rules.
- **Two fixes need nothing from you.** On MySQL, a content type rename no longer deadlocks with
  another tenant's entry saves. With a replica attached, the DDL preview reads the definitions
  it compares from the primary, so a preview made just after a save matches what the next save
  does.
- **From 0.64.0 or earlier, read [the 0.65.0 section](#upgrading-to-0650-and-console-0300)
  too.** Its notes apply to 0.66.0 as well.
- **The console key and the image name still apply.** Engine 0.66.0 still reads
  `ADMIN_CONSOLE_KEY`, and console 0.30.0 is also published as `ghcr.io/lyeve-labs/lyeve-admin`.
  Move to `LYEVE_CONSOLE_KEY` and `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below
  say.

```bash
docker compose pull engine
docker compose up -d --wait engine
```

### Upgrading to 0.65.0 and console 0.30.0

Neither release adds a setting, and the engine applies its new migrations on its first start.
Read these before you start:

- **Upgrade the engine first, then the console.** Console 0.30.0 also runs in front of engine
  0.64.0. Its rate limit pages describe a tenant's own limit as engine 0.65.0 applies it, and
  in front of 0.64.0 the tenant limit page reads the global limit as before.
- **A tenant's own rate limit replaces the global one.** This applies with `RATE_LIMIT_RPS` set. A
  tenant that has its own limit is counted against that limit alone, per tenant and client
  address. It takes the place of `RATE_LIMIT_RPS` and the install-wide global limit. It never goes
  above `RATE_LIMIT_RPS` and `RATE_LIMIT_BURST`. Before, it applied beside both and could only be
  stricter. Review the tenants that set a limit before you upgrade.
  [Give a tenant its own limit](../features/rate-limiting.md#give-a-tenant-its-own-limit)
  explains it.
- **Remove `RATE_LIMIT_PER_TENANT`.** Engine 0.65.0 no longer reads it and logs a warning at
  start while it is set. A tenant without a limit of its own now shares its client address's
  allowance with the requests that name no tenant.
- **With `RATE_LIMIT_BACKEND=redis`, the shared limit refills at `RATE_LIMIT_RPS`.** It admitted
  `RATE_LIMIT_BURST` requests every second whatever the rate. A `RATE_LIMIT_BURST` well above
  `RATE_LIMIT_RPS` now refuses sooner, and with `RATE_LIMIT_BURST` unset the shared burst is
  twice `RATE_LIMIT_RPS`.
  [Share the limits across replicas](../features/rate-limiting.md#share-the-limits-across-replicas)
  describes it.
- **Health probes are never rate limited.** `GET` requests to `/healthz`, `/readyz` and
  `/startup` no longer spend an address's allowance.
- **With `device-fingerprint`, sign-in blocks count differently.** Every spelling of one email
  address counts as one account, and MFA verification, magic links and passkey sign-in are no
  longer counted. [Block brute force](../features/trusted-devices.md#block-brute-force) lists
  what each sign-in counts on.
- **The first start indexes every content entry.** It adds an index on the tenant, the change
  time and the id, and drops one that index replaces. On an install with many entries, that
  start takes longer.
- **From 0.63.2 or earlier, read [the 0.64.0 section](#upgrading-to-0640-and-console-0291) too**,
  with 0.65.0 in place of 0.64.0. On MySQL, stop every engine of a release before 0.64.0 before
  the first 0.65.0 engine starts.
- **The console key and the image name still apply.** Engine 0.65.0 still reads
  `ADMIN_CONSOLE_KEY`, and console 0.30.0 is also published as `ghcr.io/lyeve-labs/lyeve-admin`.
  Move to `LYEVE_CONSOLE_KEY` and `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below
  say.

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.64.0 and console 0.29.1

Neither release adds a setting or refuses one that 0.63.2 and 0.29.0 accept, and the engine
adds no migration. Read these before you start:

- **Upgrade the engine first, then the console.** Console 0.29.1 also runs in front of engine
  0.63.2. Its sign-in page reads the engine's `Retry-After` after too many attempts and names
  the minutes left. Engine 0.63.2 states that wait for the five-attempt limit only. When a
  licensed install blocks an address and account pair, 0.63.2 states no wait, and the page says
  sign-in is locked for a while. Engine 0.64.0 states the minutes left in that block too.
- **On MySQL, stop every engine of an earlier release before the first 0.64.0 engine starts.**
  Engine 0.64.0 names two kinds of lock for its database. One kind is the engine's own leader
  and scheduled job locks. The other is the leader lock that picks the one engine that runs
  your [scheduled jobs](../features/scheduled-jobs.md). Two installs whose databases share one MySQL
  server no longer take each other's locks. Before, the second install ran no scheduled jobs
  while the first held the leader lock. An earlier engine takes the old names. While engines of
  both releases run, each can take the leader locks and run the same scheduled job, so a job
  can run twice until the earlier engine stops. The commands below stop the engine first. If
  you run more than one engine, stop all of them.
- **Go straight to 0.64.0 from 0.62.0 or earlier.** Releases 0.55 to 0.62 rewrote some rich text
  soon after its content type was created. Engine 0.64.0 puts it back on its first start. Those
  releases read the text the way a browser reads HTML, so a link such as `?a=1&region=eu` was
  stored as `?a=1®ion=eu`. A value is restored as it was written only where the stored value is
  exactly what that rewrite, and the upgrade cleanups after it, would have made of it. A value
  edited since then, or one that differs for any other reason, is left as it is. An install on a
  0.63 release gets the same repair on its first 0.64.0 start. Every note in [the 0.63.2
  section](#upgrading-to-0632-and-console-0290) below still applies, with 0.64.0 in place of
  0.63.2, and so does [the 0.63.0 section](#upgrading-to-0630).
- **Clients that read the rate-limit headers see new values.** `RateLimit-Reset` stays a Unix
  timestamp in seconds, and now names when the whole allowance is back. `RateLimit-Remaining`
  counts the requests left after this one, so the last allowed request reads `0`. `Retry-After`
  rounds up to the whole second. `RateLimit-Policy` names the time the limit takes to refill,
  such as `5;w=900` on sign-in, where it read `w=1`. Where more than one limit counts a request,
  one set of headers comes from the limit nearest to refusing.
  [What a limited client sees](../features/rate-limiting.md#what-a-limited-client-sees)
  describes each header.
- **A content type read with `GET` can be sent back unchanged with `PUT`.**
  `PUT /api/admin/schemas/{name}` ignores the read-only `version` and `deprecations` fields,
  where it refused the whole body as `invalid JSON`. A body with any other field a definition
  does not have answers `400`, as [Save a change](../features/schema-changes.md#save-a-change)
  describes.
- **The console key and the image name still apply.** Engine 0.64.0 still reads
  `ADMIN_CONSOLE_KEY`, and console 0.29.1 is also published as `ghcr.io/lyeve-labs/lyeve-admin`.
  Move to `LYEVE_CONSOLE_KEY` and `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below
  say.

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.63.2 and console 0.29.0

Upgrade the engine first, then the console. Console 0.29.0's content list filters, its access
rule checks, its MCP server page and its builder server keys call routes that only engine
0.63.0 and later serve. Neither release adds a setting or refuses one that 0.63.0 and 0.28.0
accept. Read these before you start:

- **Go straight to 0.63.2 from 0.62.0 or earlier.** Skip 0.63.0 and 0.63.1. Both clean the
  stored rich text on their first start, and both mishandle a value stored as plain text, with
  no HTML tags. Engine 0.63.0 joins its paragraphs into one. Engine 0.63.1 shows `&lt;`, `&gt;`
  and `&amp;` where `<`, `>` and `&` were written in a value that 0.55 to 0.62 stored escaped.
  Engine 0.63.2 keeps each run of lines between blank lines as its own paragraph and shows
  those characters as written. Every note in [the 0.63.0 section](#upgrading-to-0630) below
  still applies.
- **Values an earlier 0.63 release cleaned stay as they are.** Neither 0.63.1 nor 0.63.2
  restores the paragraphs 0.63.0 joined. Engine 0.63.2 leaves the values 0.63.1 already
  cleaned, because an escaped `&lt;` there cannot be told apart from text that means those
  characters. Restore such values from a backup taken before the upgrade, or edit them. A value
  written as HTML, which includes everything typed in LyEve Console, was not affected.
- **Builder sites have a server keys card.** Console 0.29.0 adds a **Server keys** card under
  **Settings > Builder connections**, on the **Builder settings** tab. On console 0.35.0 its
  **Create server key** makes a key with no role, which the engine refuses when the site reads
  its pages. Create and bind the key with the API instead, as
  [Give the site its server key](../builder/forms.md#give-the-site-its-server-key) describes.
- **Turn on MCP in the console.** Console 0.29.0 adds **Settings > MCP server**. It turns the
  tenant's MCP server on or off and lists its connected agents. In 0.28.0 only the API did
  that.
- **The console key and the image name still apply.** Engine 0.63.2 and console 0.29.0 still
  read `ADMIN_CONSOLE_KEY`, and console 0.29.0 is also published as
  `ghcr.io/lyeve-labs/lyeve-admin`, with the same digest. Move to `LYEVE_CONSOLE_KEY` and
  `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below say.

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.63.0

Console 0.28.0 stays the console for engine 0.63.0, so only the engine changes. The release adds
no setting and refuses none that 0.62.0 accepts, and the engine applies its new migrations on its
first start. Read these before that start:

- **The MCP server starts on every install.** The first start creates its tables. Each
  tenant's server stays off until an administrator turns it on with
  `PUT /api/admin/mcp/settings`, as [Connect AI agents through MCP](../features/connect-ai-agents.md)
  shows. While it is off, `POST /api/v1/mcp` and `POST /api/admin/mcp` answer `403`. Without
  `ai-pro`, a tenant holds one connected agent, and a new agent past it answers `402` with
  `cap_exceeded`. A person who connects one with their own sign-in needs one of the tenant's
  agent roles, `admin` by default. If `LYEVE_PLUGINS` names the features to start, add `mcp` to it.
- **AI starts on every install.** Without a license, a tenant connects one AI provider and keeps
  transcripts for 30 days, whatever `AI_TRANSCRIPT_RETENTION` says. A second provider answers
  `402` with `cap_exceeded`. [AI](../features/ai.md#what-is-free-and-what-ai-pro-adds) lists what
  `ai-pro` adds. If `LYEVE_PLUGINS` names the features to start, add `ai` to it.
- **Keep a license that includes `ai`.** A license with `ai` counts as `ai-pro`. A tenant then
  keeps every provider it has, and its transcripts follow `AI_TRANSCRIPT_RETENTION`. Its MCP
  server connects any number of agents in any role.
- **Stored rich text is cleaned in the background.** From 0.63.0 every write cleans an `html`
  rich text value, as [Rich text](../concepts/data-model.md#rich-text) describes. The first
  start queues every tenant's rich text fields. The values entries already hold are then
  cleaned in the background by the same rules, without waiting for their next write. Until a
  field's turn comes, its values read as they were stored.
  `GET /api/admin/content/rich-text-repairs` lists the fields still being cleaned. A value the
  rules refuse, such as an object stored in an `html` field, keeps what it holds. Its repair
  reads `"phase": "refused"` with `"needs_attention": true` until someone writes that value
  again. From now on a write that sends an object or a list to an `html` field answers `422`.
- **Admins reach every content type until a rule names them.** While no access rule names
  `admin` on a content type or on `*`, an admin may take every action on that type and read
  every field. Once one does, the rule decides. See
  [Access rules](../features/access-rules.md#how-rules-combine).
- **Builder forms need the site's server key.** Only one API key reads back a refused form post:
  the key bound as the server key of the site that collected it. Until a key is bound, a site's
  forms come back empty after a refused post. Console 0.28.0 has no screen for it, so bind the key
  with the API, as [Give the site its server
  key](../builder/forms.md#give-the-site-its-server-key) shows. Bind
  the key the site already sets as `LYEVE_API_KEY` when it holds `builder.form_refusals:read`,
  and nothing on the site changes. Otherwise create a new key, bind it, set it as
  `LYEVE_API_KEY` on the site's server and deploy.
- **The console key and the image name still apply.** Engine 0.63.0 still reads
  `ADMIN_CONSOLE_KEY`, and console 0.28.0 is also published as `ghcr.io/lyeve-labs/lyeve-admin`.
  Move to `LYEVE_CONSOLE_KEY` and `ghcr.io/lyeve-labs/lyeve-console` as the 0.62.0 notes below
  say.

An install on a release before 0.62.0 reads
[the 0.62.0 section](#upgrading-to-0620-and-console-0280) below first.

### Upgrading to 0.62.0 and console 0.28.0

Upgrade the engine first, then the console. Console 0.28.0's assistant, help text and No AI
marks call routes and fields that only engine 0.62.0 serves. Neither release adds a setting or
refuses one that 0.61.0 and 0.27.0 accept, and the engine applies its new migrations on its
first start. Read these before that start:

- **The builder starts on every install.** It is free, with 2 sites per tenant, 10 pages in
  each site and 20 pages in all. A license with `builder-pro` lifts that ceiling. The first
  start creates the builder's tables. Each tenant's builder stays off until an administrator
  turns it on, as [Builder](../features/builder.md) shows. If `LYEVE_PLUGINS` names the
  features to start, add `builder` to it.
- **Expect the assistant where the license includes `ai`.** Every signed-in role sees
  **Assistant** in the console's header. A tenant admin turns it off for one tenant under
  **Operations > AI**, on the **Settings** tab, as [AI assistant](../features/ai-assistant.md)
  describes.
- **The OpenAPI document answers every role.** `GET /api/admin/openapi.json` answers every
  signed-in role with the operations that role may call, where it answered admins and super
  admins only. The two halves under `/api/admin/openapi/` keep their roles.
- **Check the CPU threads under a small limit.** Take a CPU limit of one core or less on a
  machine with two or more CPUs. There the engine runs its scheduler on one thread, where Go's
  default gave two. The engine also reads the container's CPU and memory limits again every second.
  `GOMAXPROCS` and `CPU_QUOTA` still set the thread count.
- **Set a memory limit before a garbage collector target above 1000.**
  `POST /api/admin/debug/gc-config` refuses a `gogc` above 1000 with `422`. Set a memory limit
  below the container's or the machine's memory first.
- **Upgrade for the Go fix.** Engine 0.62.0 is built with Go 1.27.4, which fixes a crash a
  client could cause in the engine's HTTP server on earlier builds.
- **Rename the console key if you have not.** This note also applied to 0.61.0. Engine 0.62.0
  and console 0.28.0 still read `ADMIN_CONSOLE_KEY` and `ADMIN_CONSOLE_KEY_PREVIOUS`, and the
  engine logs a deprecation warning when it reads one. A later minor release stops reading
  them, so move to `LYEVE_CONSOLE_KEY` as the 0.60.2 section explains.
- **Point the console at its new image name.** This note also applied to 0.61.0. Console
  0.28.0 is also published as `ghcr.io/lyeve-labs/lyeve-admin`, with the same digest. A file
  that still names it changes the console's `image:` line to `ghcr.io/lyeve-labs/lyeve-console`.

An install on 0.60.2 also reads these changes from 0.61.0, which still apply when it moves
straight to 0.62.0. An install on a release before 0.60.2 reads
[the 0.60.2 section](#upgrading-to-0602-and-console-0260) below first.

- **Stop reading `schema_name` from entries.** A content entry no longer carries
  `schema_name`. Every route that serves an entry names its content type in its path, so a
  client takes the type from the path it called.
- **Check filters on numbers and relations.** A content list filter on a number field compares
  by value on every database, so `10` and `10.0` find the same entries. A filter value that is
  not a finite number below 10^28 answers `400`. Before 0.61.0, PostgreSQL and SQL Server
  answered `422`, and MySQL compared it as `0`. A filter that names a has-one, has-many or
  many-to-many relation answers `400`, where it answered `503`.
- **Update anything that matches message text.** The API's messages call what a tenant defines
  with fields a content type, where they said schema, and call the server the engine. Routes,
  JSON keys, error codes and stored values keep their names, so a client that reads the error
  code needs no change.
- **Expect integer and decimal fields from a schema import.** An import from Strapi,
  Contentful, JSON Schema or OpenAPI maps a whole-number type to an integer field. A Strapi
  decimal becomes a decimal field of 18 digits with 2 after the point. Before 0.61.0, both
  imported as number. Importing the same source again over fields first imported as number
  changes their type, and the save answers `409` when stored values do not fit the new type.
- **Expect timestamps in UTC on PostgreSQL.** This applies with a `TZ` other than UTC. The
  answers about tenants, domains, memberships, admin tokens, backups, costs, customization and
  migration give their timestamps in UTC, as they already did on MySQL and SQL Server.
- **Find console pages under tabs.** Crowded console pages are split into tabs, one feature per
  tab with an address of its own. The settings groups once called Workspace and Instance are
  Tenant and Engine.

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.60.2 and console 0.26.0

Engine 0.60.0 and 0.60.1 have no published image, so an install moves straight to 0.60.2.
Upgrade the engine first, then the console. Read these before the first start of 0.60.2:

- **Check the settings the engine now refuses.** Three settings that booted before stop the
  boot of 0.60.0. The boot error names the setting and never prints its value.
  - `APP_ENV` accepts only `production` and `development`, so `staging` and `test` are
    refused. Set `development` for local work. Everywhere else leave it unset or set
    `production`, because unset means production.
  - A `METRICS_TOKEN` shorter than 32 characters, or one that reads as a placeholder, is
    refused in every environment. Generate one with `openssl rand -hex 32`, or leave it unset
    so the metrics route needs a super admin.
  - A `JWT_SECRETS` entry shorter than 16 characters, or one that reads as a placeholder, is
    refused, as `JWT_SECRET` already was. Replace it with a long random value.
- **Rename the console key on both services.** The engine reads the console's signing key from
  `LYEVE_CONSOLE_KEY` and the previous key it still accepts during a rotation from
  `LYEVE_CONSOLE_KEY_PREVIOUS`. The console reads `LYEVE_CONSOLE_KEY`, with the same value. The
  old names `ADMIN_CONSOLE_KEY` and `ADMIN_CONSOLE_KEY_PREVIOUS` still work for one more minor
  release, and the engine logs a deprecation warning when it reads one. A new name and an old
  name set to different values stop the engine's boot with an error that names both. Rename
  the variable in `.env` and in the `environment` block of both `engine` and `admin`, as the
  [Compose file](#the-compose-file) above does.
- **Tell the console which header carries the browser's address.** A console served over https
  behind a proxy refuses to start without two settings. `ADDRESS_HEADER` names the header, usually
  `x-forwarded-for`. `XFF_DEPTH` is the number of proxies in front of it. The Compose file above
  sets both.
- **List the network of a Loki or Elasticsearch you run yourself.** The log sinks now check
  the address they connect to and every redirect. They refuse a loopback, private or
  link-local address. Before, only the endpoint's spelling was checked, and only when it was
  saved. A sink on your own network stops sending until you list that network in
  `LOGGING_ALLOWED_PRIVATE_NETWORKS` on the engine, as [Logs](../features/logs.md#send-logs-to-loki-or-elasticsearch)
  explains.
- **Move to the new image name.** Console 0.26.0 is also published as
  `ghcr.io/lyeve-labs/lyeve-admin`, with the same tags and digest, but that name stops at a
  later minor release. A file that still names it changes the console's `image:` line to
  `ghcr.io/lyeve-labs/lyeve-console`.
- **Check how your identity provider signs SAML answers.** From 0.60.2, an answer that the
  provider did not sign as a whole may carry only one assertion. An assertion with no
  subject, no subject confirmation or no conditions is refused. A provider that signs the
  whole answer, or sends one complete assertion, keeps signing people in.
- **Expect credentialed reads to reach the instance.** A CDN or proxy in front of the API no
  longer caches a read made with a token, key or session. Those reads reach the instance.
- **Rename a realtime key's content scope.** An API key that names a content type as
  `content:blog:read` now opens a realtime stream that carries nothing. Change it to
  `content.blog:read`.

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to console 0.25.0

Console 0.25.0 is published as `ghcr.io/lyeve-labs/lyeve-console`, so change the console's
`image:` line to that name. Every 0.25 release is also published under the old name,
`ghcr.io/lyeve-labs/lyeve-admin`, with the same tags and the same digests, so a file that still
names it keeps updating. The old name has received every release through 0.35.1 so far, and
the tags already published under it stay. The
release changes the console's name and look, and adds no setting:

```bash
docker compose pull admin
docker compose up -d admin
```

### Upgrading to 0.58.0 and console 0.24.0

Upgrade the engine first, then the console. Read these before the first start of 0.58.0:

- **Back up the database.** The first start adds a column to the accounts table and runs new
  migrations for audit, media, storage, search, usage and access rules. On PostgreSQL, search
  rebuilds the rows of each content type a public search rule restricts, in the background.
- **Find the setup token on standard error.** A new install's one-time setup token is written
  to the engine's standard error, outside the log. A script that read `setup_token` from the
  log reads standard error instead, or sets `LYEVE_SETUP_TOKEN`.
- **Check your mail relay.** With implicit TLS off, through `SMTP_TLS` or the **TLS** switch on
  an SMTP provider, a send to a relay that does not offer STARTTLS fails. Before you upgrade,
  turn on implicit TLS, usually on port 465, or use a relay that offers STARTTLS. See
  [Email](../features/email.md).
- **Choose how SQL Server deletes a tenant.** On SQL Server a tenant delete removes the tenant's
  content rows in batches. Set `SCHEMA_MSSQL_PURGE_MODE=single` to keep the earlier behavior.
  The first start builds a tenant index on every relation table made before.
- **Decide how long slow query captures stay.** Captures older than 30 days are deleted every
  hour. Set `query_monitor_retention_days` to zero or less to keep them all.
- **Check your quota grace periods.** A tenant past a hard limit with blocking on is now blocked
  only once its grace period has passed. The API sets that period to 24 hours by default. Set the
  grace period to `0` for an immediate block. See
  [Tenant quotas](../features/tenant-quotas.md).
- **Update your directory and API clients.** A SCIM `PUT` keeps the attributes it leaves out,
  so send an attribute as null or empty to clear it. Saving a draft on a content type without
  draft and publish answers `422` with `VALIDATION_NO_DRAFTS`. Enabling or deleting an account
  whose erasure has not completed answers `409` with `USER_ERASURE_PENDING` until the erasure
  completes.
- **Filter the audit log by the digests the engine gives you.** From 0.58.0, an entry names the
  subject of an export, an erasure or a refused sign-in by a keyed digest. A tool that
  filters by a SHA-256 it computes finds only the older entries, so ask
  `POST /api/admin/gdpr/subject-digests` for every value to filter by.
- **Keep content with bulk import.** Bulk import refuses to start without the content feature,
  so an install that limits its features keeps both.
- **Turn history off before a downgrade.** On a content type with history on, a list of objects
  is stored one element at a time. An older release refuses such a version, and an edit of that
  entry, while history is on for its type.
- **Set `SIGN_IN_ORGANIZATION` where a console needs it.** From console 0.24.0 the sign-in,
  password reset and email link pages ask for an organization only when the console runs with
  `SIGN_IN_ORGANIZATION=true`. A console that serves several organizations on an address that
  names none sets it, or its sign-in pages stop asking.

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.57.0 and console 0.23.0

Upgrade the engine first, then the console. Read these before the first start of 0.57.0:

- **Back up the database.** The first start indexes every content table and, on MySQL and SQL
  Server, rebuilds the accounts table. The backup is the way back.
- **On MySQL or SQL Server, stop every engine first.** The first start rewrites every stored
  account address into one Unicode form and rebuilds the accounts table. An older engine must
  not run beside it. On a test host the rebuild took about 18 seconds per million accounts on
  MySQL, where account writes wait for it. It took about 3 seconds per million on SQL Server,
  where reads and writes both wait. Start the new release on every instance together.
- **Let the first start finish.** If it is stopped during the rebuild, the database rolls the
  change back and the next start refuses with `Dirty database version 12`. Set the recorded
  version back with `UPDATE engine_schema_migrations SET version = 11, dirty = false`
  (`dirty = 0` on SQL Server) and start again.
- **Upgrade large instances in a quiet window.** The first start builds an index on every
  content table, one table at a time, while the engine serves. Writes to a table pause while its
  index builds, from milliseconds on PostgreSQL to about 2 seconds on MySQL. SQL Server
  Standard and Express hold writes for the whole build. Until it ends, saving that content
  type's definition answers `503` with `Retry-After`. The first start also removes duplicate
  rows from the query log and indexes it, which took up to 35 seconds for a million rows on SQL
  Server.
- **Read the first start's log on MySQL or SQL Server.** It names each account that kept its
  address because another account already holds that address. A SCIM record
  whose user name now collides with an earlier record of the same directory is deactivated and
  renamed. The audit log records `scim_user.collision_rename` for it. Single sign-on through
  the directory is refused for that person until the directory renames or removes the record.
- **Update your webhook receivers and flows.** Some writes now reach webhooks, flows and the
  message broker in a new shape: an entry saved in the console, an import, a scheduled publish and
  a release. Each field sits at the top level of `data`, and the status under `data._status`, as a
  Content API write does. A receiver that read `data.body.title` reads `data.title`, and on a
  content type with drafts one that read `data.status` reads `data._status`. A flow that reads
  `trigger.data.status` for the publication status, one made from the `chat-notify` or `cdn-purge`
  template included, reads `trigger.data._status`. See [Webhooks](../features/webhooks.md).
- **Update your API clients.** `POST /api/admin/users` must name the account's roles, so send
  `"roles": ["editor"]` where a request with no roles used to create an editor. A data subject
  erasure through `POST /api/admin/gdpr/erase` reports `complete`: treat a `207` as unfinished
  and retry a `503`. An account under erasure cannot sign in until its erasure completes. A
  person's own data export answers only a signed-in session, once an hour per account. Move an
  API key or admin token that exported through it to a session or to
  `POST /api/admin/gdpr/export`.
- **Choose what an erasure does with form submissions.** An erasure deletes the files the
  person uploaded and, by default, each form submission that holds only the person's addresses.
  If submissions must stay, send `PUT /api/admin/schemas/form-erasure` with `{"mode": "soft"}`
  as a tenant admin before the next erasure.
- **Replace short flow secrets.** Saving a flow secret variable shorter than 8 bytes is
  refused. A shorter one saved before keeps working but is masked only where it appears whole,
  so replace it with a longer one.
- **Check your public search lists.** Public search on Elasticsearch and Meilisearch now finds
  entries published with the Content API and matches every field. List only content types whose
  fields may all be public. See [Search](../features/search.md#let-anyone-search-your-site).

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.56.0 and console 0.22.0

Console 0.22.0 reads content history from engine 0.56.0, so upgrade the engine first. Read these
before the first start of 0.56.0:

- **Back up the database.** 0.56.0 adds the tables content history keeps, and an engine before
  0.56.0 refuses to start on a database that holds them. The way back is the backup.
- **Choose where content history runs.** A tenant that already holds content keeps history on
  for every content type, and a new tenant starts with it off. Narrow it, or set how long
  versions are kept, under **Settings > Content history**. See
  [Content history](../features/content-history.md).
- **Name the tenants your event prune scripts mean.** A super admin's prune with no
  `tenant_id` now prunes the super admin's own tenant. Send `"all_tenants": true` to prune
  every tenant. See [Event replay](../features/event-replay.md#prune-the-log).
- **Finish second-factor sign-ins in your API clients.** `POST /api/v1/auth/token` answers an
  account with a second factor with a challenge, finished at
  `POST /api/admin/auth/mfa-verify`. See
  [Multi-factor authentication](../features/multi-factor-auth.md#how-it-works).
- **Expect the console to report unhealthy while the engine is down.** The console image's
  health check asks `/readyz`, which answers `503` while the console cannot reach the engine.

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

### Upgrading to 0.55.0 and console 0.21.0

Console 0.21.0 needs engine 0.55.0 or later, so upgrade the engine first. Read these before the
first start of 0.55.0:

- **Stop every engine replica first.** An older engine deletes and redacts audit entries
  without sealing the hash chain, so the chain breaks wherever it runs beside 0.55.0. Run
  `docker compose stop engine` before you pull.
- **Review your retention policies.** Scheduled retention enforces every tenant's policies from
  0.55.0, and the first pass runs at boot. Every entry a policy has kept past its period is
  deleted or archived then. See [Audit log](../features/audit-log.md#retention-policies-and-legal-holds).
- **Release legal holds before you delete a tenant.** A tenant with an active legal hold can no
  longer be deleted. The delete answers `409` and removes nothing.
- **List your mail relay's addresses.** The relay is checked at every send. If `SMTP_HOST`
  resolves to loopback or a private network, list every address the name resolves to in
  `SMTP_ALLOWED_PRIVATE_NETWORKS`, both `127.0.0.1` and `::1` for `localhost`, or every send
  is refused. See [Email](../features/email.md#send-through-one-relay).
- **Check your backup schedules.** Stored backup and restore test schedules run from 0.55.0.
  Remove any outside trigger first. See
  [Backup and restore](../how-to/backup-and-restore.md#back-up-to-s3).
- **Run one console replica.** Two requests that renew one session on different console
  replicas at the same moment can end that session. If you run several, give the proxy cookie
  affinity.
- **Update your API clients.** Content fields are nullable on
  [GraphQL](../features/graphql-api.md) output, so regenerate typed clients. A refused password
  on [password reset](../features/password-reset.md) answers `422` instead of `400`. Updating an
  entry no longer changes its status, so publish and unpublish through their own routes in
  [API endpoints](../reference/api-endpoints.md).
- **Expect new error alerts.** [Error tracking](../features/error-tracking.md) opens a new alert
  for each panic site after the upgrade. Resolve or ignore the old alerts once their panics
  have come back as new ones.

Then upgrade the engine, wait until it reports healthy, and upgrade the console:

```bash
docker compose stop engine
docker compose pull engine admin
docker compose up -d --wait engine
docker compose up -d admin
```

## Next

- [Production checklist](production-checklist.md): what to confirm before you take traffic.
- [Backup and restore](../how-to/backup-and-restore.md): tenant snapshots and restores.
- [Email](../features/email.md): outbound mail for invitations and password resets.
- [Kubernetes](kubernetes.md): the same images on a cluster.
- [Self-host on a VPS with Docker Compose](https://lyeve.com/blog/self-host-on-a-vps/): a
  guide on the blog from an empty Linux server to the console's sign-in page behind TLS,
  with Caddy and PostgreSQL.
