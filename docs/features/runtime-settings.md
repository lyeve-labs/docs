---
title: Runtime settings
description: "See the CPU threads, memory limit, GC target and database pool the engine runs with and why, and with a license change them on every replica."
sidebar:
  order: 33
capability_of: goroutine-engine
covers:
  console: ["/admin/observability/goroutines"]
  api: ["GET /api/admin/runtime/recommendations", "GET /api/admin/runtime/settings", "PUT /api/admin/runtime/settings"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with every value in force and where it comes from, for a super admin. Saving a change, the presets and the recommendations need a license with the `goroutine-engine-pro` feature. See [pricing](https://lyeve.com/pricing/).

:::caution[Beta]
`goroutine-engine-pro` is in beta. It works as this page describes, and its
fields can still change before it is marked stable.
:::

The engine picks four runtime values from the machine it runs on:

- **CPU threads**: how many CPU threads it schedules work on.
- **Soft memory limit**: the memory size at which Go's garbage collector
  starts working harder to stay under it.
- **GC target**: how far the heap may grow before the next garbage
  collection, as a percentage.
- **Database pool**: how many database connections each replica opens.

A replica is one running copy of the engine. Several replicas can share one
database.

Runtime settings show each value in force and where it came from. With
`goroutine-engine-pro`, a super admin can also:

- change the values while the engine runs,
- start from a preset for one server or for several replicas,
- read recommendations worked out from the machine and the database.

:::tip[Best for]
- **Running on one large server.** Let the engine use the memory it has, with
  a collector target that suits a server with a memory limit.
- **Running several replicas.** Give each replica its share of the database's
  connections, so the replicas together stay under the database's limit.
- **Finding out why the engine uses what it uses.** Each value names the
  environment variable, the configuration file key, the container limit or the
  machine that set it.
:::

:::note[Use something else when]
- You want to resize the background worker pool or the async hook queue.
  [Concurrency tuning](concurrency-tuning.md) does that.
- You want to know which endpoint is slow, or where its memory goes.
  [Request profiling](request-profiling.md) answers that.
:::

## What the engine picks by default

With nothing set, the engine follows the machine, and every variable is an
override. [Concurrency and resources](../reference/configuration.md#concurrency-and-resources)
lists the variables and the order the engine reads them in.

| Setting | Default |
|---|---|
| **CPU threads** | Go's default, which follows the CPU limit of the container or the machine, and follows a change to that limit while the engine runs. Under a CPU limit of one core or less, the engine runs one thread. `GOMAXPROCS`, then `CPU_QUOTA`, fix the count instead. |
| **Soft memory limit** | 85% of the container's memory limit, or of the machine's memory when no container limit is set, and it follows a change to that limit. `GOMEMLIMIT` sets the limit itself, and `GOMEMLIMIT=off` turns it off. `MEMORY_LIMIT_BYTES` replaces the container's limit and the machine's memory. |
| **GC target** | `100`, Go's default. `GOGC` sets it. |
| **Database pool** | 25 connections per replica. `DATABASE_MAX_CONNECTIONS` sets it. |

## Where each value comes from

The console shows each value's source below it. The API answers it in
`source`, with the variable or key in `variable` when the deployment set it.

| Console shows | `source` | Means |
|---|---|---|
| **Environment variable** and its name | `environment` | A variable the deployment sets, such as `GOMEMLIMIT`. The value is pinned. |
| **Configuration file key** and its name | `file` | A key in `lyeve.yaml`. The value is pinned. |
| **Console setting** | `console` | A value saved in the console or with the API. |
| **Container limit** | `container` | The container's CPU or memory limit. |
| **This machine** | `machine` | The machine's CPUs or memory, with no container limit below them. |
| **Default** | `default` | The engine's default. |
| **Changed on the running engine** | `running` | Something changed the value after the engine applied it, such as a [collector change](request-profiling.md) made over the API. |

A pinned value cannot be saved from the console or the API. The console
shows the field read only and names the variable or the key. It tells you to
change the value where the engine is deployed, then restart the engine.

- `GOMAXPROCS`, `GOMEMLIMIT` and `GOGC` always pin their value, because Go
  reads them itself.
- `CPU_QUOTA`, `MEMORY_LIMIT_BYTES` and `DATABASE_MAX_CONNECTIONS` pin their
  value unless you name them in `LYEVE_OVERRIDABLE`, or tag the key
  `!overridable` in the file. See [change a
  setting](../how-to/change-a-setting.md).

## Try it

The console steps need you signed in to LyEve Console as a super admin. The
API steps need a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. See the values in force.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability**.
2. Choose the **Goroutine engine** tab.
3. Scroll to **Runtime and scaling**.

You see four cards: **CPU threads**, **Soft memory limit**, **GC target** and
**Database pool**. Each card shows its value under **In force**, with its
source below it, such as **This machine** or **Default**.

![The Runtime and scaling panel on the Goroutine engine tab: Recommendations with Database cores, Start from set to In force, and the CPU threads and Soft memory limit cards, each with its value in force and a Recommended line.](images/runtime-settings.png)

**Machine and database** shows what the engine read about where it runs:

- **CPU limit** and **Memory limit**: the container's limits.
- **Host cores** and **Host memory**: the machine's CPUs and memory.
- **Database connection limit**, **Database connections open** and
  **Database cores**: what the database reports about itself.
- **Shared cache**: whether every replica shares one cache.

A value the engine could not read shows **Not available** and the reason,
never 0.

An admin who is not a super admin sees **Only a super admin can see the
runtime settings.** in place of the panel.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/runtime/settings \
  -H "Authorization: Bearer $TOKEN"
```

On a machine with 16 cores, 60.7 GiB of memory and no container limits, the
answer starts like this:

```json
{
  "available": true,
  "licensed": true,
  "stored": true,
  "revision": 0,
  "settings": {
    "cpu": { "value": 16, "mode": "automatic", "source": "machine", "pinned": false, "live": true, "start_only": false },
    "memory": { "value": 55415234560, "mode": "automatic", "ratio": 0.85, "source": "machine", "pinned": false, "live": true, "start_only": false }
  },
  "replicas": { "count": 1, "known": false, "attached": true, "applied": 1 }
}
```

- `licensed` is `true` when your license lets you save changes.
- `revision` counts the saves so far. You send it back when you save.
- `settings` also holds `gc_percent`, `database_max_connections` and the
  three values that apply only at start.
- `source` says where a value came from. `variable` names the variable or
  key when the deployment set it.
- `facts` holds what the engine read about the machine and the database.
  An unread fact has `"known": false` and a `reason`.

</div>
</div>

**2. Read the recommendations.** This needs a license with
`goroutine-engine-pro`.

<div class="paths">
<div data-path="console">

1. In **Runtime and scaling**, read the line that starts with
   **Recommended:** under each of the four cards. It gives the value and the
   reason for it.
2. If the panel shows **Replicas** or **Database cores**, the engine could
   not read that number. Enter it and choose **Recalculate**.
3. Under **Start from**, choose **One server** or **Replicas**. The fields
   fill with that preset. Nothing is saved yet.

</div>
<div data-path="api">

Pass `replicas` and `database_cores` when the engine cannot read them. Both
are optional whole numbers of 1 or more.

```bash
curl "http://localhost:3001/api/admin/runtime/recommendations?replicas=3&database_cores=8" \
  -H "Authorization: Bearer $TOKEN"
```

The recommended pool for three replicas on a database with 8 cores and a
limit of 97 connections:

```json
{
  "value": 6,
  "rule": "R4",
  "reason": "The database's cores serve fewer connections than its connection limit leaves each replica, so the pool follows the cores.",
  "reason_code": "pool_cores_cap",
  "params": { "database_cores": 8, "pool": 6, "replicas": 3, "share": 17 },
  "inputs": { "connection_limit": 97, "database_cores": 8, "database_cores_typed": true, "replicas": 3, "share": 17 }
}
```

That object is `recommended.database_max_connections`. The answer also
carries `facts`, the `one_server` and `several_replicas` values under
`presets`, the other three `recommended` values, and `warnings`.

</div>
</div>

**3. Change a value.** This needs a license with `goroutine-engine-pro`.

<div class="paths">
<div data-path="console">

1. In the **Soft memory limit** card, choose **Share**.
2. Enter `80` in **Share of limit (%)**.
3. In the **Database pool** card, enter `40` in **Connections per replica**.
4. Choose **Save settings**.

The panel says **Settings saved.** The **Soft memory limit** and **Database
pool** cards show **Console setting** under **In force**. A pool that takes
more than a third of the database's connections also shows a warning.

Without the license, the panel says your license does not include tuning
the runtime settings. The fields stay read only and **Save settings** is
turned off.

</div>
<div data-path="api">

Send the `revision` from step 1 with only the values you change. A setting
you leave out keeps its value. `null` puts the default back.

```bash
curl -X PUT http://localhost:3001/api/admin/runtime/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"revision": 0, "memory": {"mode": "ratio", "ratio": 0.8}, "database_max_connections": 40}'
```

The answer is `200` with the same body as step 1 and the next revision:

```json
{
  "revision": 1,
  "settings": {
    "memory": { "value": 52155514880, "mode": "ratio", "ratio": 0.8, "source": "console", "pinned": false, "live": true, "start_only": false },
    "database_max_connections": { "value": 40, "source": "console", "pinned": false, "live": false, "start_only": false }
  },
  "warning": "a pool of 40 connections claims more than a third of the 97 the database accepts, so 2 replicas fill it"
}
```

`warning` appears only when the new pool takes more than a third of the
database's connections. Without the license, the answer is `402`.

</div>
</div>

## The settings

| Setting | Choices | Key and value in the `PUT` |
|---|---|---|
| **CPU threads** | **Automatic**, or **Fixed** from 1 to the machine's cores. | `"cpu": {"mode": "automatic"}` or `"cpu": {"mode": "fixed", "threads": 4}` |
| **Soft memory limit** | **Automatic** (85% of the limit), **Share** from 50% to 95% of the limit, **Fixed** at 64 MiB or more, or **None**. | `"memory": {"mode": "automatic"}`, `{"mode": "ratio", "ratio": 0.8}`, `{"mode": "bytes", "bytes": 1073741824}` or `{"mode": "none"}` |
| **GC target** | `-1` or more. `100` is the default. | `"gc_percent": 200` |
| **Database pool** | 5 to 10,000 connections per replica. | `"database_max_connections": 40` |

In the console, a **Fixed** memory size is entered in **Size (MB)**, and the
GC target in **Target (%)**.

**Automatic** and **Share** follow the container's or the machine's memory as
it changes. A **Fixed** size is capped at that memory. A size at or above it
counts as no limit, because the system stops the engine before Go's limit is
reached.

The GC target and the soft memory limit work together:

- A target of `-1` turns collection off.
- A target above `1000` lets the heap grow far past what it uses.
- Both need a soft memory limit below the container's or the machine's
  memory.
- While either is set, removing the limit is refused.

The panel also shows the replica database pool, backpressure and the
connection pooler under **Applied when the engine starts**. They apply only
at start, and their variables set them. See [scale and
tune](../scaling/index.md).

## Saving and replicas

A saved setting applies at once on the replica that saved it. It applies
again every time a replica starts, after the engine reads the environment
and the file. A pinned value keeps the deployment's value.

Every replica that shares the database takes the change:

- With [replication](replication.md), each replica applies it within about a
  second. Until all of them have, the panel says, for example, **Applied on 2
  of 3 replicas.**
- Without replication, each replica picks the change up within a minute.

An engine that runs without a database applies the change and stores
nothing, so the change lasts until it restarts. The panel says so when you
save.

## Presets and recommendations

With the license, **Start from** offers three choices:

| Choice | Fills the fields with |
|---|---|
| **In force** | The values in force now. |
| **One server** | Values for one engine on its own server. |
| **Replicas** | Values for each of several replicas. |

A preset fills the fields and saves nothing. A pinned field keeps its value.
Review the values and choose **Save settings**.

The **Recommended:** line under each card says why its value fits. The
values come from these rules:

- **CPU threads** stay **Automatic**.
- **Soft memory limit** is 85% of the container's limit or the machine's
  memory.
- **GC target** is `200` on one server with a memory limit, so the collector
  runs less often while the limit still caps memory. With several replicas it
  stays at `100`.
- **Database pool** starts from 80% of the database's connection limit. That
  is split across the replicas, counting one more replica for a rolling
  update when there are several. Two connections are kept back for the
  engine's own sessions.

The pool is then capped at what the database's cores can serve. When the
cores are unknown, the cap is the default of 25. The pool is never below 5.

When the engine cannot read the database's cores, or does not know how many
replicas run, the panel asks for them in **Database cores** and **Replicas**.
Choose **Recalculate** to update the recommendations. Without the replica
count, the recommendations assume one replica.

The **Recommendations** card shows a warning when:

- each replica's share of the database falls below 5 connections,
- a pool takes more than a third of the database's connections,
- several replicas run without [replication](replication.md),
- several replicas each keep their own cache.

Reading the database's figures can need a grant on the engine's database
account: `pg_read_all_stats` on PostgreSQL, or `VIEW SERVER STATE` on SQL
Server. The panel names the grant when one is missing.

## Without the license

The values in force, their sources and the machine and database figures stay
visible. The rest does not work:

- `PUT /api/admin/runtime/settings` and `GET /api/admin/runtime/recommendations`
  answer `402` with `payment_required`, naming `feature:goroutine-engine-pro`.
- The console shows no presets or recommendations, and **Save settings** is
  turned off.
- Saved settings are not applied when the engine starts, and the log names
  `goroutine-engine-pro`.

When a license lapses, each replica keeps the values it applied until it
restarts. The next save answers `402`.

## Routes

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/runtime/settings` | Super admin | The values in force with their sources, the machine and database figures, the revision, and how many replicas applied it. |
| `PUT` | `/api/admin/runtime/settings` | Super admin, with `goroutine-engine-pro` | Save one or more settings. The body carries the `revision` it read and is at most 4 KiB. |
| `GET` | `/api/admin/runtime/recommendations` | Super admin, with `goroutine-engine-pro` | The `one_server` and `several_replicas` presets, the `recommended` values and `warnings`. Takes `replicas` and `database_cores`, both optional whole numbers above 0. |

Another admin gets `403`. Every value in `presets` and `recommended` has the
shape the `PUT` takes, with a `reason`.

## Errors

A refusal below that names a `code` carries it beside an English `error`.
The code does not change from one release to the next.

| Status | `code` | When |
|---|---|---|
| `400` | `unknown_field` | The body has a key the route does not take. `field` names it. |
| `402` | | Saving or reading the recommendations without the license. `error` is `payment_required` and `feature` is `feature:goroutine-engine-pro`. |
| `409` | `stale_revision` | Someone saved after you read. Read again and send the new revision. |
| `409` | `setting_pinned` | The deployment pins a value you sent. `variable` names it, and `source` is `environment` or `file`. |
| `409` | `runtime_settings_unavailable` | This engine offers no runtime settings. |
| `409` | `scaling_primitive_missing` | You sent a database pool to an engine without a database. |
| `413` | `payload_too_large` | The body is larger than 4 KiB. |
| `422` | `revision_required` | The body has no revision. |
| `422` | `nothing_to_change` | The body names no setting. |
| `422` | `setting_shape_invalid`, `setting_mode_unknown` | A setting has the wrong shape or an unknown `mode`. `field` names it. |
| `422` | `setting_out_of_bounds` | A value is outside its range. `field` names it, `min` gives the lowest value, and `max` the highest when there is one. A memory value also carries `mode`. |
| `422` | `cpu_threads_above_cores` | More threads than the machine has cores. `threads` and `cores` give both numbers. |
| `422` | `gc_off_needs_memory_limit`, `gc_above_max_needs_memory_limit` | A GC target of `-1` or above `1000` without a soft memory limit below the memory. `gc_percent` names the target you sent, and the second code also carries `max_gc_percent`. |
| `422` | `setting_refused` | The running engine refused a value the checks above passed. `field` names it. |
| `422` | | `replicas` or `database_cores` on the recommendations is not a whole number of 1 or more. |
| `503` | | The stored settings could not be read or saved. |

A pool of `2` connections is refused like this:

```json
{ "code": "setting_out_of_bounds", "error": "database_max_connections must be between 5 and 10000", "field": "database_max_connections", "max": 10000, "min": 5 }
```

## Related

- [Concurrency tuning](concurrency-tuning.md): the worker pool, the parallel
  engine and async hooks.
- [Scale and tune](../scaling/index.md): one replica or several, and the
  connection pool.
- [Configuration](../reference/configuration.md#concurrency-and-resources):
  the variables that set these values at start.
