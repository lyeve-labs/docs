---
title: Install LyEve
description: "Install the LyEve headless CMS on PostgreSQL, MySQL or SQL Server from the engine and LyEve Console images. See what production requires."
sidebar:
  order: 3
covers:
  console: ["/setup"]
  api: ["GET /api/admin/setup", "GET /api/admin/setup/status", "GET /healthz", "GET /readyz"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

LyEve runs from two container images, the engine and LyEve Console, against a database
you provide. These images are the supported install. See [Source code](../trust/source-code.md)
for what is published.

This page covers the choices: which database, how to run the console beside the
engine, what production refuses, and how to start before you have every setting. To try
LyEve on your laptop first, the [Quickstart](quickstart.md) starts a database and the engine
for you.

## Choose a database

The engine stores everything in one database:

| Database | `DATABASE_URL` starts with |
|---|---|
| PostgreSQL 15 to 18 | `postgres://` |
| MySQL 8.0.14 or later, or 8.4 | `mysql://` |
| SQL Server and Azure SQL | `sqlserver://` |

The engine picks the database from that scheme. It creates its tables on first start. For a
managed database, [Deployment](../deploy/index.md) covers Supabase and Neon.

Use a dedicated database user. A production engine refuses to start as the database's
default superuser: `postgres` on PostgreSQL, `root` on MySQL and `sa` on SQL Server.

On PostgreSQL, add `sslmode=require` to the URL unless the database is on a private network.
Without it, a production engine logs a warning on every start, because the connection can
run without TLS.

### What the engine sets on MySQL

LyEve needs MySQL 8.0.14 or later and is tested on MySQL 8.0 and 8.4. MySQL 9 is not
supported yet.

The engine's tables need the `utf8mb4_unicode_ci` collation. A collation is the rule set
MySQL uses to compare and sort text. MySQL gives a new database `utf8mb4_0900_ai_ci` unless
the statement names another, and so does the official container image.

On its first start, the engine switches the default collation of a database that holds none
of its tables yet. A stock server or container therefore works as it is. The database user
needs the `ALTER` privilege on the database for that. Without it, the engine stops, and its
error names the collation to create the database with. You can also create the database
with that collation yourself:

```sql
CREATE DATABASE lyeve CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

On a database that already holds the engine's tables, the engine never changes the
collation. A change would leave its existing tables and its new ones on different
collations. When the default differs, the engine starts and logs the warning "database
default collation differs from the engine's tables". The warning names the current
collation and the one the engine wants. The fix is a database created with
`utf8mb4_unicode_ci`.

The engine also adds `parseTime=true` to a MySQL URL and replaces `parseTime=false`. The URL
therefore needs no options:

```
mysql://lyeve:password@tcp(db:3306)/lyeve
```

### SQL Server needs one setting first

On SQL Server, turn on read committed snapshot isolation before you take traffic:

```sql
ALTER DATABASE [your_db] SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;
ALTER DATABASE [model] SET READ_COMMITTED_SNAPSHOT ON;
```

Without it, a read can lose a deadlock against a concurrent write, and the request fails.
The engine checks the setting at start. When it is off, the engine logs the statements it
still needs, and the one for your database carries that database's name.

The engine does not run them itself. The first one disconnects every other session on the
database, so pick a maintenance window. The second one sets it on `model`, the template SQL
Server copies, so a database created later already has it.

## Run the engine

```bash
docker run -d --name lyeve-engine \
  -e APP_ENV=development \
  -e DATABASE_URL="postgres://lyeve:secret@db.example.com:5432/lyeve?sslmode=require" \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -e ENCRYPTION_KEY="$(openssl rand -hex 32)" \
  -v lyeve-state:/var/lib/lyeve \
  -v lyeve-uploads:/app/uploads \
  -p 3001:3001 \
  -p 3002:3002 \
  ghcr.io/lyeve-labs/lyeve-core:latest
```

Replace the `DATABASE_URL` value with your own database's address, user and password.

- Port 3001 serves the Admin API, which the console and your administrators use.
- Port 3002 serves the Content API, which your sites and apps read from.
- The `lyeve-state` volume keeps the engine's signing key across restarts. Without it, every
  new container makes a new key and signs everyone out.
- The `lyeve-uploads` volume keeps uploaded media files.

The engine refuses to start without `DATABASE_URL`, `JWT_SECRET` and `ENCRYPTION_KEY`, in
every environment. `APP_ENV` defaults to `production`, which refuses a weak configuration.
The command above sets `development` for a first run.

The image pulls from GitHub's container registry with no login. If a pull fails,
[Pull the LyEve images from ghcr.io](https://lyeve.com/blog/pull-from-ghcr/) on the blog
gives the fix for each error, and how to pin a tag or a digest.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | required | Connection string for PostgreSQL, MySQL or SQL Server |
| `JWT_SECRET` | required | Fallback signing secret, at least 16 characters. Sessions are signed with an Ed25519 key the engine creates on first start and keeps at `JWT_KEY_PATH`, `/var/lib/lyeve/jwt_key.json` by default. Outside production, an engine that cannot write that key signs with this secret instead |
| `ENCRYPTION_KEY` | required | Key for encrypting stored secrets. At least 32 characters and different from `JWT_SECRET` |
| `APP_ENV` | `production` | `development` or `production` |
| `ADMIN_LISTEN_ADDR` | `0.0.0.0:3001` | Address of the Admin API |
| `API_LISTEN_ADDR` | `0.0.0.0:3002` | Address of the Content API |
| `LYEVE_LICENSE_KEY` | empty | Your license token or key. Empty runs the free tier. See [Licensing and tiers](../concepts/licensing-and-tiers.md) |
| `LYEVE_PLUGINS` | empty | Comma-separated list of features to start. Empty starts every feature your license covers |
| `LYEVE_SETUP_TOKEN` | empty | A setup token you choose, 16 characters or more. The setup token proves you may create the first administrator. Empty, the engine prints a one-time token at start. Set it when more than one replica runs, because each replica prints its own |

[Configuration](../reference/configuration.md) lists every variable.

### Production settings

With `APP_ENV` unset or `production`, the engine also requires:

| Variable | Requirement |
|---|---|
| `SECURE_COOKIE` | `true`, so session cookies are only sent over HTTPS |
| `RATE_LIMIT_RPS` | A per-client request ceiling above zero. Unset turns the limiter off, which production refuses |
| `LYEVE_AUDIT_HMAC_KEY` | Exactly 64 hex characters. Generate one with `openssl rand -hex 32` |
| `JWT_EXPIRY_SECS` | 3600 or less |
| `LYEVE_CONSOLE_URL` | An `https` address when set |

A refused start prints every problem at once. The
[Production checklist](../deploy/production-checklist.md) covers the rest of a production
setup.

## Run the console

The console reaches the engine through a reverse proxy. The proxy sends every path under
`/api/admin/` to the engine's port 3001 and every other path under `/api/` to port 3002.
Replace `<proxy-host>:8080` with that proxy's address:

```bash
docker run -d --name lyeve-console \
  -e CORE_INTERNAL_URL=http://<proxy-host>:8080 \
  -e CORE_API_INTERNAL_URL=http://<proxy-host>:8080 \
  -e ORIGIN=http://localhost:3000 \
  -p 3000:3002 \
  ghcr.io/lyeve-labs/lyeve-console:latest
```

| Variable | Purpose |
|---|---|
| `CORE_INTERNAL_URL` | Where the console reaches the engine. It sends both `/api/admin` and `/api/v1` calls to this one address, so put a proxy in front of the two engine ports |
| `CORE_API_INTERNAL_URL` | Where the console sends the `/api/v1` calls it makes itself, such as the ones the **API reference** page runs: the engine's port 3002 or the proxy in front of it. The console refuses to start without it, because its fallback is the console's own port |
| `ORIGIN` | The URL you open in the browser. It has to match exactly, or sign-in fails its CSRF check |
| `PORT` | The port the console listens on inside the container, `3002` by default. Map it to another host port with `-p`, as above, rather than change it, because the image's health check calls port 3002 |
| `ADDRESS_HEADER`, `XFF_DEPTH` | `ADDRESS_HEADER` is required when `ORIGIN` starts with `https`, or the console refuses to start. It names the header your proxy puts the browser's address in, such as `x-forwarded-for`. With that header, set `XFF_DEPTH` to the number of proxies in front of the console |
| `LYEVE_CONSOLE_KEY` | Optional. The same value, at least 32 characters, on the engine and the console. The console then signs each call with the browser's address, so sign-in limits count each person rather than the console |

[Docker Compose](../deploy/docker-compose.md) runs both images with the proxy already
configured, and is the shortest path to a working console.

Create the first administrator in the console:

1. Open `http://localhost:3000`. A new install sends you to `/setup`, titled **Set up LyEve**.
2. In **Setup token**, paste the setup token. It is the value of `LYEVE_SETUP_TOKEN` when you
   set one. Otherwise the engine printed it at start, on the line that begins
   `setup_token=`. Read it with `docker logs lyeve-engine 2>&1 | grep setup_token`.
3. Fill in **Email**, **Password** and **Confirm password** for your administrator account.
4. Choose **Create super admin account**. The console signs you in and opens the dashboard.

![The console's setup page asks for the setup token, an email address and a password for the first super admin.](images/setup-first-admin.png)

![The setup form is filled in with the token, an email address and the password twice, then submitted, and the console opens the dashboard.](../tutorial/media/run-lyeve-first-admin.mp4)

[Run the engine and the console together](engine-and-console.md) does all of this on your
computer with one Compose file, then walks through the console's screens.

## Setup mode

You can start the engine before you have chosen its database and secrets. With
`LYEVE_SETUP_MODE=true`, a missing `DATABASE_URL`, `JWT_SECRET` or `ENCRYPTION_KEY` no
longer stops the start:

```bash
docker run -d --name lyeve-engine \
  -e LYEVE_SETUP_MODE=true \
  -p 3001:3001 -p 3002:3002 \
  ghcr.io/lyeve-labs/lyeve-core:latest
```

In setup mode the engine connects to no database and serves only setup:

| Request | Answer |
|---|---|
| `GET /healthz`, `GET /startup` | `200`, so an orchestrator keeps the container running |
| `GET /readyz` | `503` with `"mode":"setup"`, so a load balancer sends it no traffic |
| `GET /api/admin/setup` | `200` with `"setup_required":true`, `"mode":"setup"` and `token_source`, which is `log` when the engine printed the token and `env` when you set it |
| `GET /api/admin/setup/status` | What is missing, with the `X-Setup-Token` header. Without a valid token, `401` with the code `AUTH_SETUP_TOKEN_INVALID` |
| Anything else | `503` with the code `SETUP_REQUIRED` |

To see what is missing, you need the setup token. It is `LYEVE_SETUP_TOKEN` when you set
it. Otherwise the engine printed it at start, on the line that begins `setup_token=`:

```bash
docker logs lyeve-engine 2>&1 | grep setup_token
```

<div class="paths">
<div data-path="console">

1. Open the console. The setup page shows **The engine is missing settings**.
2. Paste the token into **Setup token**.
3. Choose **Show what to set**.

The page lists each missing setting under **Set these, then restart the engine**. Below the
list, **Environment variables** and **Or in lyeve.yaml** hold the lines to paste, and
**Restart the engine** gives the restart command for Docker Compose, Kubernetes, systemd and
`docker run`.

![The setup page lists DATABASE_URL, JWT_SECRET and ENCRYPTION_KEY under Set these, then restart the engine, with the environment lines, a lyeve.yaml snippet and the restart commands to copy.](images/setup-mode-missing-settings.png)

</div>
<div data-path="api">

```bash
curl -H "X-Setup-Token: <your-setup-token>" http://localhost:3001/api/admin/setup/status
```

```json
{
  "mode": "setup",
  "missing": [
    { "env": "DATABASE_URL", "yaml": "database.url", "generated": false },
    { "env": "JWT_SECRET", "yaml": "jwt.secret", "generated": true },
    { "env": "ENCRYPTION_KEY", "yaml": "encryption.key", "generated": true }
  ],
  "secrets_included": true,
  "env": "DATABASE_URL=postgres://USER:PASSWORD@HOST:5432/lyeve?sslmode=require\nJWT_SECRET=5ae5cc1e...\nENCRYPTION_KEY=ced69fba...\n"
}
```

Each entry in `missing` names a setting by its environment variable (`env`) and its
`lyeve.yaml` key (`yaml`). `generated` is `true` when the engine made a value for it. `env`
holds the lines to paste, with a placeholder for the database URL. The response also carries
the same values as a `lyeve.yaml` snippet in `yaml`, and a restart command for each way to
run the engine in `restart`.

</div>
</div>

For a missing secret, the engine generates a value at this start and shows it once. A later
read shows `<shown once; restart the engine for new values>` in its place, and
`secrets_included` is `false`. Set the values where your deployment keeps them and restart the
engine.

The setup page then moves on to creating the first administrator. Over the API,
`GET /api/admin/setup` then reports `"setup_required":true` without `"mode":"setup"`.

Setup mode covers those three settings only. A production engine still refuses to start on
the other checks above, and the error names them. The engine never writes the values
anywhere and cannot restart its own container.

## Next

Your engine is running. Continue with step 1 of the [Quickstart](quickstart.md#1-check-that-the-engine-is-up)
to create the first administrator, get a token and write your first entry.
