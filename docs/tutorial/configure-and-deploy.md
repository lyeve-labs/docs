---
title: "27. Configure and deploy the engine"
description: "Move from the laptop install to a server: pick a host and a database, set what the engine needs to start, run both images, check the engine answers, and choose which features start."
sidebar:
  order: 27
covers:
  console: []
  api:
    - "GET /readyz"
    - "GET /api/admin/setup"
    - "GET /api/admin/entitlements"
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install.

The console lessons ran on your computer. This lesson and the three after it are about the
engine on its own. They cover where it runs, how it is set up, how it is kept safe and how
you reach it from code. Each step names the order to work in and the page that holds the
detail, so keep those pages open beside this one. You need a shell on the host you deploy to.
[Lesson 26](customize-the-console.md) is the one before this.

## 1. Pick a host and a database

Read [Choose where to run LyEve](../deploy/index.md). It compares the hosts and lists the
supported databases with their versions. It also explains why the console needs a server of
its own rather than a static host. Settle three things before you go on:

- where the engine runs, and where the console runs beside it
- which database you use (PostgreSQL, MySQL or SQL Server), and who backs it up
- whether you start with one replica. [Scale and tune](../scaling/index.md#when-one-replica-is-enough)
  says when one is enough.

## 2. Write the settings the engine needs to start

Open [Configuration](../reference/configuration.md#start-here) and set its seven variables first.
Generate each secret once and store it where your deployment keeps secrets. A new
`ENCRYPTION_KEY` makes every stored credential unreadable.

Leave `APP_ENV` unset on a server. The engine then runs as production and refuses a weak
configuration. [What production refuses](../reference/configuration.md#what-production-refuses)
lists each refusal with its fix. Read it now, because a refusal stops the start.

## 3. Run the engine and the console

Follow the guide for your host:

| You run on | Read |
|---|---|
| One server with Docker | [Docker Compose](../deploy/docker-compose.md), the shortest path to a working console |
| Containers you orchestrate yourself | [Docker images](../deploy/docker.md) |
| Kubernetes | [Kubernetes](../deploy/kubernetes.md) |
| A platform such as Fly.io, Render, Railway or Cloud Run | The engine guide for it under [Deployment](../deploy/index.md#compare-the-hosts) |
| No database, as a webhook relay | [Stateless mode](../deploy/stateless-mode.md) |

Each guide puts a TLS proxy in front. With a database, the engine runs every pending migration
when it starts.

## 4. Check that the engine answers

From the host, ask the readiness probe on the engine's admin port, 3001:

```bash
curl -s http://localhost:3001/readyz
```

Once the engine is ready, the probe answers with `"status":"ok"` and one entry per check:

```json
{"status":"ok","checked_at":"2026-12-21T09:10:17Z","checks":[{"name":"database","passed":true,"took":"105.19µs"},{"name":"disk","passed":true,"took":"6.69µs"},{"name":"goroutines","passed":true,"took":"470ns"},{"name":"pool_utilization","passed":true,"took":"630ns"},{"name":"plugins","passed":true,"took":"17.49µs"}]}
```

Then ask whether the install still needs its first account:

```bash
curl -s -H 'X-Forwarded-Proto: https' http://localhost:3001/api/admin/setup
```

The header stands in for your TLS proxy. Production requires `SECURE_COOKIE=true`, so a plain HTTP
call without it gets a `301` redirect to HTTPS. The probe needs no header.
[Verify](../deploy/docker.md#verify) runs the same checks.

A new install answers:

```json
{"setup_required":true,"token_source":"log"}
```

`token_source` says where the setup token is. It is `log` when the engine printed one at start,
and `env` when you set `LYEVE_SETUP_TOKEN`. Create the first administrator on the console's
**Set up LyEve** page, as lesson 1 did. You can also send the setup token to the engine, as the
[quickstart](../getting-started/quickstart.md) shows. Once an account exists, the route answers
`{"setup_required":false}`.

## 5. Choose which features start

A feature runs when the image includes it, the license carries it and `LYEVE_PLUGINS` asks for
it. Every feature is in the published image, so two settings decide:

- `LYEVE_LICENSE_KEY` holds your license, if you have one. Lesson 26 applied one from the
  console instead.
- `LYEVE_PLUGINS` narrows what starts, for a smaller deployment. Leave it empty to run every
  feature the license allows.

[Choose which features start](../concepts/licensing-and-tiers.md#choose-which-features-start)
explains both. Then check what the license allows, with an admin's token in `TOKEN`:

```bash
curl -s -H 'X-Forwarded-Proto: https' http://localhost:3001/api/admin/entitlements \
  -H "Authorization: Bearer $TOKEN"
```

The answer starts like this, with the feature list shortened:

```json
{"plan":"dev","plan_label":"dev","state":"active","features":["ab-testing","ai","ai-pro","..."],"tenant_quota":0,"license_source":"token","expires_at":"2036-12-17T16:44:27Z","withheld":[],"caps":{"admin.seats":0},"license_module":true}
```

Your plan and dates are your own license's. Read three fields:

- `state` is `free` with no license, `active` while it is valid, `grace` for up to seven days
  after it expires, and `expired` after that.
- `features` lists every feature the install may run: the free ones and the ones your license
  carries.
- `expires_at` is when the license ends.

`features` does not shrink when `LYEVE_PLUGINS` leaves a feature out. To see which features
started, read [Check what is running](../concepts/licensing-and-tiers.md#check-what-is-running).

## 6. Keep the configuration where you can review it

Environment variables suit secrets. Everything else can live in a YAML file that you keep in
version control. The engine reads the file `LYEVE_CONFIG` names. Without it, the engine looks
for `lyeve.yaml` in its working directory and in `/etc/lyeve`.
[The YAML file](../reference/configuration.md#the-yaml-file) shows the shape.
[Change a setting](../how-to/change-a-setting.md) shows how a change applies in each deployment
and how to confirm the value the engine uses.

## Next

[28. Back up, upgrade and scale](backup-and-upgrade.md) keeps the install safe as it grows. For
depth, read the [Operator guide](../guides/operator/index.md) and
[Installation](../getting-started/installation.md).
