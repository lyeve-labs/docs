---
title: Run the engine and LyEve Console together
description: "Start the engine, LyEve Console and a database with one Compose file. Then sign in, tour the console and change a setting."
sidebar:
  order: 6
covers:
  console: ["/admin", "/admin/content/[schema]", "/admin/schema", "/admin/settings/configuration", "/login", "/setup"]
  api: ["GET /api/admin/config", "GET /api/admin/setup", "POST /api/admin/auth/login", "POST /api/admin/schemas", "POST /api/admin/setup", "POST /api/v1/content/{schema}"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

This page starts the whole product on your computer: the engine, the console, a
PostgreSQL database and a small proxy that puts all of them on one address. After the files are
written, everything happens in the browser. It takes about five minutes, reading included, and
most of the wait is the first download of the images.

You need Docker with Compose (Docker Desktop, or Docker Engine with the Compose plugin),
`openssl`, and port 8080 free on your computer. To run the same stack on a server with TLS,
[Docker Compose](../deploy/docker-compose.md) starts from what you build here.

## How the pieces fit

![The browser reaches the proxy on port 8080, which sends each path to the engine's Admin API, its Content API or the console. The engine keeps content and settings in Postgres.](images/stack.svg)

Your browser talks to one address, `http://localhost:8080`. The proxy sends each request to the
piece that answers it:

| Path | Answered by |
|---|---|
| `/api/admin/...` | The engine's Admin API |
| `/api/...` and `/.well-known/...` | The engine's Content API |
| Everything else | The console |

The console's own server calls the engine through the same proxy. Because the browser sees a
single address, sign-in cookies work with no extra settings.

## 1. Write the files

Make a folder for the stack and work inside it:

```bash
mkdir lyeve-local && cd lyeve-local
```

Save this as `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: lyeve
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: lyeve
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lyeve -d lyeve"]
      interval: 5s
      timeout: 5s
      retries: 10

  engine:
    image: ghcr.io/lyeve-labs/lyeve-core:latest
    restart: unless-stopped
    environment:
      APP_ENV: development
      DATABASE_URL: postgres://lyeve:${DB_PASSWORD}@db:5432/lyeve?sslmode=disable
      JWT_SECRET: ${JWT_SECRET}
      ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      LYEVE_CONSOLE_KEY: ${LYEVE_CONSOLE_KEY}
      LYEVE_SETUP_TOKEN: ${SETUP_TOKEN}
      LYEVE_CONSOLE_URL: http://localhost:8080
      TRUSTED_PROXIES: 172.28.0.0/24
      LYEVE_LICENSE_KEY: ${LYEVE_LICENSE_KEY:-}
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
      ORIGIN: http://localhost:8080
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
      - "8080:8080"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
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
```

:::note[PostgreSQL 18]
From PostgreSQL 18, the official image keeps its data one level deeper and refuses to start
with a volume at `/var/lib/postgresql/data`. A new install on 18 mounts the volume at
`/var/lib/postgresql` instead. An existing install keeps its path while it stays on its
PostgreSQL version.
:::

Save this as `Caddyfile` in the same folder:

```text
:8080 {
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
```

What the less obvious lines do:

| Line | Why it is there |
|---|---|
| `APP_ENV: development` | Skips the checks a production engine runs before it starts, such as Secure cookies and a rate limit, so the stack runs on plain `http` |
| `sslmode=disable` | The database is reachable only inside the Compose network, so the connection needs no TLS here |
| `LYEVE_SETUP_TOKEN` | You choose the token that guards the first administrator, so you do not have to find it in the engine's standard error |
| `ORIGIN` | The address you open in the browser. It has to match exactly, port included, or sign-in fails |
| `LYEVE_CONSOLE_URL` | The same address, for the engine. Password reset and sign-in link emails point there |
| `CORE_INTERNAL_URL`, `CORE_API_INTERNAL_URL` | Where the console's server reaches the engine: through the proxy, by its name inside the network |
| `LYEVE_CONSOLE_KEY` | The same value on both sides. The console signs each call with the browser's address, so sign-in limits count each person rather than the console |
| `TRUSTED_PROXIES` | The network's address range, which the `networks` block fixes. The engine then believes the client address the proxy passes on |
| `engine-state` volume | Keeps the engine's signing key, so the tokens it issued stay valid across a restart. A restart still signs you out once your access token expires. Refresh tokens live in the engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis, and this stack runs none |

## 2. Write the secrets

Compose fills each `${...}` from a file named `.env` in the same folder. The first five lines hold
random values: the database password, the token signing secret, the encryption key, the key the console
signs its calls with and the setup token. Generate the file once:

```bash
cat > .env <<SECRETS
DB_PASSWORD=$(openssl rand -hex 24)
JWT_SECRET=$(openssl rand -hex 32)
ENCRYPTION_KEY=$(openssl rand -hex 32)
LYEVE_CONSOLE_KEY=$(openssl rand -hex 32)
SETUP_TOKEN=$(openssl rand -hex 16)
LYEVE_LICENSE_KEY=
SECRETS
```

Keep `.env` out of version control. `ENCRYPTION_KEY` protects stored secrets such as
two-factor seeds and provider credentials, so a new value later makes them unreadable. Leave
`LYEVE_LICENSE_KEY` empty to run the free features, which make a complete CMS.

## 3. Start the stack

1. Start every service and wait until it is ready:

```bash
docker compose up -d --wait --wait-timeout 180
docker compose ps
```

The first start pulls four images, and then the engine creates its tables. `--wait` keeps the
command running until every service is up and the engine reports `(healthy)`. That takes
about half a minute after the containers start. If the engine turns unhealthy, or three
minutes pass, the command stops with an error.

2. Ask the engine whether it is ready for setup:

```bash
curl http://localhost:8080/api/admin/setup
```

```json
{"setup_required":true,"token_source":"env"}
```

`setup_required` stays `true` until the first administrator exists. `token_source` is `env`
because the setup token comes from the engine's environment, the `LYEVE_SETUP_TOKEN` line of
the Compose file.

If the wait stopped with an error, or `curl` cannot connect, read `docker compose logs engine`.

## 4. Create the first administrator

The first administrator is a super admin: an account with the `super_admin` role, which can do
everything, including creating the other accounts.

You need the setup token. It is the `SETUP_TOKEN` line of your `.env`:

```bash
grep SETUP_TOKEN .env
```

The line reads `SETUP_TOKEN=` followed by 32 hexadecimal characters. Copy those characters.

Choose a password that meets the default policy: at least 12 characters, with an upper-case
letter, a lower-case letter and a digit, and not a common password.

<div class="paths">
<div data-path="console">

1. Open `http://localhost:8080`. A new install sends you to the **Set up LyEve** page.

![The setup page asks for the setup token, an email address and a password, typed twice, for the first super admin.](images/setup-first-admin.png)

2. Paste the setup token into **Setup token**.
3. Enter your email address in **Email**.
4. Enter the password in **Password**, and again in **Confirm password**.
5. Choose **Create super admin account**.

The console signs you in and opens the **Dashboard**. Next time, sign in at the same address:

![The sign-in form, with email, password, a forgotten password link and a sign-in link by email.](images/sign-in.png)

</div>
<div data-path="api">

1. Send the setup token, your email address and the password:

```bash
curl -X POST http://localhost:8080/api/admin/setup \
  -H "Content-Type: application/json" \
  -d '{
        "email": "you@example.com",
        "password": "<a password that meets the policy>",
        "setup_token": "<the SETUP_TOKEN value>"
      }'
```

A success answers `201` with the new account under `user` and an access token under
`token`:

```json
{
  "user": {
    "id": "0f8b70ec-e918-4d50-9066-07442b10356b",
    "email": "you@example.com",
    "roles": ["super_admin"]
  },
  "token": "eyJhbGci...",
  "csrf_token": "zpNIZykb..."
}
```

The `user` object also carries `created_at`, `disabled` and the tenant fields.

2. Sign in for a token whenever you need a new one:

```bash
curl -X POST http://localhost:8080/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "password": "<your password>"}'
```

The answer has the same shape, plus a `refresh_token` that gets a new access token without
the password.

3. Keep the `token` value from the answer in a variable. The commands below send it:

```bash
export TOKEN="<the token from the answer>"
```

An access token lasts 15 minutes by default. The
[Quickstart](quickstart.md#2-create-the-first-administrator) lists the other answers setup can
give.

</div>
</div>

![The setup form is filled in with the token, an email address and the password twice, then submitted, and the console opens the dashboard.](../tutorial/media/run-lyeve-first-admin.mp4)

## 5. Find your way around

![The dashboard: what needs attention, counts of content types, entries, failed jobs, logged errors and failing webhooks, the license, and recent changes.](images/dashboard.png)

The **Dashboard** says what the instance holds and what needs attention. The sidebar groups
every other screen by the job it does:

| Sidebar | What you do there |
|---|---|
| **Content** | Browse collections, then write, publish and restore entries |
| **Schema builder** | Define content types and their fields, preview a change and apply it |
| **Flows** | Build custom API endpoints and automations on a canvas |
| **Reviews** | Send entries through an editorial review before they publish |
| **Media library** | Upload, describe, publish and find files |
| **Search** | Search the entries and see what readers search for |
| **Delivery** | Webhooks, the API reference, API access and releases: how other systems reach the content |
| **Access** | Users, API keys, admin tokens, permissions and sign-in providers |
| **Operations** | Scheduled jobs, the features that are running, tenants and quotas |
| **Insight** | The audit log, logs, errors, analytics and performance |
| **Settings** | Email, the license, configuration, security, rate limits and storage |

Your own account and color scheme are under **Account and appearance**, in the menu that opens
from your email address at the top right.

What appears depends on your role and on the features your license covers. A screen for a
feature that is not running says so and how to turn it on.

## 6. Create a content type and an entry

A content type defines one kind of entry: its name and its fields. The engine makes a database
table for it and serves its entries on the Content API.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**.
2. Enter `Post` in **Display name**, the name people see.
3. Enter `post` in **Machine name**, the name the APIs and the table use.
4. Choose **Add field**. Name the field `title`, keep the type `text` and tick **Req**, which
   makes the field required.
5. Choose **Add field** again. Name the field `body` and pick the type `rich_text`.
6. Choose **Preview DDL** to see the SQL the change will run on the database, then **Close**.
7. Choose **Save**. The header shows **Saved**.

![The schema builder with a Post content type open: its display name, machine name and fields with their types. This Post also has the slug and author fields that Your first content type adds.](images/schema-builder.png)

8. Open **Content**, pick **Post** and choose **New entry**.
9. Fill in **Title** and **Body**, then choose **Create**. The list of Post entries opens with
   your entry in it.

![An entry open in the editor, with its status, history, the review panel and its fields.](../guides/user/images/entry-editor.png)

</div>
<div data-path="api">

1. Define the content type on the Admin API:

```bash
curl -X POST http://localhost:8080/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "post",
        "display_name": "Post",
        "fields": [
          { "name": "title", "field_type": "text", "required": true },
          { "name": "body", "field_type": "rich_text" }
        ]
      }'
```

The engine answers `200` with the stored definition. It adds an `id` field of its own:

```json
{
  "name": "post",
  "display_name": "Post",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false},
    {"name": "body", "field_type": "rich_text", "required": false, "unique": false, "indexed": false}
  ],
  "version": "d7c77415878ae7ebd8b19b36db2a180f",
  "format_version": 1
}
```

2. Write an entry on the Content API, with the field values under `data`:

```bash
curl -X POST http://localhost:8080/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Hello, LyEve", "body": "<p>A first entry.</p>"}}'
```

The engine answers `201` with the entry and the id it gave it:

```json
{
  "id": "569c258f-d718-40b2-b354-ae78c176ac0a",
  "data": {
    "body": "<p>A first entry.</p>",
    "id": "569c258f-d718-40b2-b354-ae78c176ac0a",
    "title": "Hello, LyEve"
  },
  "created_at": "2026-12-18T09:09:21.65985Z",
  "updated_at": "2026-12-18T09:09:21.65985Z"
}
```

</div>
</div>

![A Post content type is built with a required title and a rich text body, and Save shows the Saved badge.](./media/quickstart-define-post.mp4)

Your entry is now readable over the Content API at `http://localhost:8080/api/v1/content/post`
with a token or an API key. [Your first content type](first-content-type.md) builds a blog with
authors and drafts, and [Creating and editing content](../guides/user/content-editing.md) covers
each kind of field.

## 7. Change a setting

The engine reads most settings when it starts, so a change is an edit and a restart. Try one:
make an access token last 30 minutes instead of 15. `JWT_EXPIRY_SECS` sets that lifetime in
seconds.

1. Add this line under the engine's `environment` in `docker-compose.yml`, below
   `LYEVE_LICENSE_KEY`, with the same indent:

```yaml
      JWT_EXPIRY_SECS: "1800"
```

2. Apply it:

```bash
docker compose up -d
```

Compose recreates the engine, because its settings changed, and leaves the other containers
running. Use `up -d` after every change. `docker compose restart` restarts a container with the
settings it already had, so it ignores the edit.

3. Check the value the engine uses.

<div class="paths">
<div data-path="console">

Open **Settings > Configuration** and type `JWT_EXPIRY_SECS` into the search box. The setting is
tagged **environment**, and its value reads `1800`.

![The Configuration page: how many settings come from the environment, the files and the console, and each setting with its value and where it came from.](../how-to/images/configuration.png)

</div>
<div data-path="api">

Ask for the configuration, and keep the line for this setting. Sign in again first if your
token is more than 15 minutes old:

```bash
curl -s http://localhost:8080/api/admin/config \
  -H "Authorization: Bearer $TOKEN" | grep -o '{"key":"JWT_EXPIRY_SECS"[^}]*}'
```

```json
{"key":"JWT_EXPIRY_SECS","source":"env","value":"1800","editable":false,"read_at_start":true,"description":"Access token lifetime, in seconds. Production rejects any value above 3600.","default":"900 (15 minutes)"}
```

`source` is `env`, so the value comes from the environment, and `editable` is `false`. A token
you get from now on lasts 30 minutes.

</div>
</div>

The configuration lists every setting, its value and where the value came from: the
environment, a file, the console or the default. A value the environment sets is read-only
there. [Change a setting](../how-to/change-a-setting.md) covers the other places a setting can
live, which changes take effect without a restart, and the settings to change with care.

## 8. Stop, start again or start over

| Command | What it does |
|---|---|
| `docker compose stop` | Stops every container. Your data stays |
| `docker compose start` | Starts them again as they were |
| `docker compose down` | Removes the containers. The volumes, and with them your data, stay |
| `docker compose down -v` | Removes the containers and the volumes. Everything is gone, and the next start is a new install |
| `docker compose pull && docker compose up -d` | Moves to the newest images. The engine updates its tables when it starts |

## When something goes wrong

| What you see | What to do |
|---|---|
| Port 8080 is already in use | Change the left side of `"8080:8080"`, for example to `"8090:8080"`, set `ORIGIN` and `LYEVE_CONSOLE_URL` to `http://localhost:8090`, run `docker compose up -d` and open the new address |
| Sign-in or setup fails with no clear reason | The address in the browser must match `ORIGIN` exactly. `127.0.0.1` and `localhost` are different addresses |
| The setup page says **Could not reach the engine** | The engine is still starting, or it stopped. The page continues by itself once the engine is up. `docker compose logs engine` shows which, and a refused start lists every problem at once |
| The setup page refuses the token | Copy the `SETUP_TOKEN` value again from `.env`, with nothing around it |
| A network address conflict when the stack starts | Another Docker network already uses `172.28.0.0/24`. Pick a free range and change it in both `networks` and `TRUSTED_PROXIES` |

## From your computer to a server

This stack is for trying the product and for development. A server needs more:

| Here | On a server |
|---|---|
| `APP_ENV: development` | The default, `production`, which refuses a weak configuration |
| Plain `http` on port 8080 | TLS on port 443, with a DNS name for the console and one for the Content API, and `LYEVE_CONSOLE_URL` on `https` |
| `sslmode=disable` | TLS to the database |
| `SECURE_COOKIE`, `RATE_LIMIT_RPS` and `LYEVE_AUDIT_HMAC_KEY` unset | All three set, because production refuses to start without them |

[Docker Compose](../deploy/docker-compose.md) is the same four services set up for a server, and
the [Production checklist](../deploy/production-checklist.md) is what to confirm before you take
traffic.
