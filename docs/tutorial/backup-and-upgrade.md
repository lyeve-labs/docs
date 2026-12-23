---
title: "28. Back up, upgrade and scale"
description: "Back up the database and test a restore, export one tenant, upgrade the engine and the console in order, and add replicas."
sidebar:
  order: 28
covers:
  console: []
  api:
    - "POST /api/admin/tenant-backup/export"
    - "GET /readyz"
    - "GET /api/admin/pool/health"
verified:
  engine: v0.69.2
  console: v0.35.1
---

A running install needs three habits: a backup you have restored once, upgrades taken in the
right order, and a plan for when one replica is not enough. This lesson gives the order and
links the pages that hold each step. You need the deployment from
[lesson 27](configure-and-deploy.md) and an admin's token in `TOKEN` for the API steps. The
console has no screen for backups or upgrades, so steps 1 to 3 run in a shell.

## 1. Back up the database and the media

> **Included free** on every install.

Everything the engine stores is in its database, so back it up with your database's own tools
or your host's managed backups. Uploaded files are not in the database. Back them up with it,
or keep them in a bucket with its own retention, as [Storage](../features/object-storage.md)
describes. Keep `ENCRYPTION_KEY` with the backup, because the stored credentials cannot be read
without it.

With the Compose stack on PostgreSQL, the database service is `db` and both the user and the
database are named `lyeve`. Dump the database and copy the file off the container:

```bash
docker compose exec db pg_dump -U lyeve -d lyeve -Fc -f /tmp/lyeve.dump
docker compose cp db:/tmp/lyeve.dump ./lyeve.dump
```

Store `lyeve.dump` somewhere other than the host it came from.

A backup is proven only by a restore. Load your copy into a separate database, `lyeve_restore`:

```bash
docker compose cp ./lyeve.dump db:/tmp/restore.dump
docker compose exec db createdb -U lyeve lyeve_restore
docker compose exec db pg_restore -U lyeve -d lyeve_restore --no-owner /tmp/restore.dump
```

Then start a second engine from the same image and settings, with `lyeve_restore` as the
database name in `DATABASE_URL`. When its `/readyz` answers `"status":"ok"`, sign in on it and
read a few trips. They match the trips on your running engine. Stop the second engine, and drop
the copy with `docker compose exec db dropdb -U lyeve lyeve_restore`. The
[production checklist](../deploy/production-checklist.md#database) holds this item.

While it runs, the second engine runs the scheduled jobs and the webhook retries stored in the
copy, with your settings. A webhook receiver or a job's alert address can then get the same call
or mail twice, so stop the second engine as soon as the check is done.

## 2. Export one tenant

> **Requires** a license with the `tenant-backup` feature. See [pricing](https://lyeve.com/pricing/).

A tenant export is one SQL file. It holds a table for each of the tenant's content types and a
row for each entry, and you can load it into another tenant or another database:

```bash
curl -X POST http://localhost:3001/api/admin/tenant-backup/export \
  -H 'X-Forwarded-Proto: https' \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"include_data": true, "target_dialect": "postgres"}' \
  -o tenant-backup.sql
```

On the [Docker Compose](../deploy/docker-compose.md) stack the engine maps no host port, so send
the same call from the proxy container, which has `wget`:

```bash
docker compose exec -T proxy wget -qO- \
  --header 'X-Forwarded-Proto: https' \
  --header "Authorization: Bearer $TOKEN" \
  --header 'Content-Type: application/json' \
  --post-data '{"include_data": true, "target_dialect": "postgres"}' \
  http://engine:3001/api/admin/tenant-backup/export > tenant-backup.sql
```

As in lesson 27, the `X-Forwarded-Proto` header stands in for your TLS proxy. The file opens
with comments that name the tenant and both database dialects:

```sql
-- LyEve Tenant Backup
-- Tenant: default
-- Source dialect: postgres
-- Target dialect: postgres
-- Generated: 2026-12-21T09:14:51Z
```

Then come a `CREATE TABLE` for each content type and an `INSERT` for each entry. The last line
counts what the file holds, for example
`-- Export summary: 16 tables, 10032 rows, elapsed 215.703755ms`. Your counts are your own.

[Back up and restore tenants](../how-to/backup-and-restore.md) goes on from here: check the
file, load it, run scheduled encrypted backups to a bucket, test restores and clone a tenant.

## 3. Upgrade the engine, then the console

> **Included free** on every install.

1. Read the upgrade section for the release you move to, in the guide you deployed with:
   [Docker images](../deploy/docker.md), [Docker Compose](../deploy/docker-compose.md#upgrades)
   or [Kubernetes](../deploy/kubernetes.md). Each guide has an **Upgrading to** section for
   each release that asks for a step. Moving across several releases, read each section in
   turn, oldest first.
2. Take a backup, as in step 1.
3. Upgrade the engine first. It applies its new migrations when it starts. Replicas that start
   together take turns under a database lock, so each migration runs once.
4. Wait until the engine is ready, then upgrade the console. A new console can call routes
   that only the engine of its own release serves.

   ```bash
   curl -s http://localhost:3001/readyz
   ```

   On the Docker Compose stack, ask from the proxy container:

   ```bash
   docker compose exec proxy wget -qO- http://engine:3001/readyz
   ```

   The probe answers `503` while the engine is still starting. Once it is ready, it answers
   `"status":"ok"` with one entry per check:

   ```json
   {"status":"ok","checked_at":"2026-12-21T09:15:07Z","checks":[{"name":"database","passed":true,"took":"78.57µs"},{"name":"disk","passed":true,"took":"6.95µs"},{"name":"goroutines","passed":true,"took":"450ns"},{"name":"pool_utilization","passed":true,"took":"610ns"},{"name":"plugins","passed":true,"took":"18.01µs"}]}
   ```

5. Check the version the engine runs. On the Compose stack, run the engine's binary in its
   container, as [lesson 29](cli-and-sdk.md) shows:

   ```bash
   docker compose exec engine /app/lyeve --version
   ```

   It prints the version, the commit and the build date. On 0.69.2 it printed, with the
   commit shortened: `lyeve v0.69.2 (commit 5edfa560, built 2026-12-23T10:01:19Z)`.

To try a release before it is stable, run its release candidate on a copy of your data, such as
the `lyeve_restore` database from step 1. A database that ran a candidate cannot go back to an
earlier release. [Release candidates](../deploy/docker.md#release-candidates) says how they are
tagged.

## 4. Add replicas when one is not enough

> **Included free** on every install. Listing the running replicas needs a license with the `cluster` feature. See [pricing](https://lyeve.com/pricing/).

Read [When one replica is enough](../scaling/index.md#when-one-replica-is-enough) first. Its
three numbers decide the next move. Pool waits are one of them:

<div class="paths">
<div data-path="console">

Open **Insight** > **Observability**. On the **Overview** tab, **Connection pool** shows
**Wait count** beside the **Open**, **In use** and **Idle** connections.
[Lesson 24](performance.md) reads the rest of this screen.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/pool/health \
  -H 'X-Forwarded-Proto: https' \
  -H "Authorization: Bearer $TOKEN"
```

On the Docker Compose stack, ask from the proxy container:

```bash
docker compose exec proxy wget -qO- \
  --header 'X-Forwarded-Proto: https' \
  --header "Authorization: Bearer $TOKEN" \
  http://engine:3001/api/admin/pool/health
```

The answer describes this engine's connection pool. Shortened, it reads:

```json
{"engine":"postgres","healthy":true,"open_connections":3,"in_use":1,"idle":2,"max_open_connections":25,"wait_count":38,"wait_duration_ms":74.058,"utilization":0.04,"utilization_warning":false}
```

A super admin's answer also carries `slow_queries`, the slowest query shapes on the install.
An admin who is not a super admin gets the counts and the verdict only.

</div>
</div>

The wait count counts each time a query waited for a free connection since the engine
started. A count that keeps growing means requests queue for a connection, so [size the
pool](../scaling/index.md#size-the-connection-pool) before you add a replica. When you do add
one, [Run more than one replica](../scaling/index.md#run-more-than-one-replica) lists what
every replica shares: one signing key, one Redis and one bucket for media. Then work down the
rest of [Scale and tune](../scaling/index.md) in its order: read replicas, caching, load
shedding and rolling deploys.

## Next

[29. The CLI and the SDK](cli-and-sdk.md) reaches the engine from a shell and from code. For
depth, read [Back up and restore tenants](../how-to/backup-and-restore.md),
[Scale and tune](../scaling/index.md) and [Replication](../features/replication.md).
