---
title: Runtime settings
description: "See the CPU threads, memory limit, GC target and database pool the engine runs with and why, and with a license change them on every replica."
sidebar:
  order: 33
capability_of: goroutine-engine
---

> **Included free** on every install, with every value in force and where it comes from, for a super admin. Saving a change, the presets and the recommendations need a license with the `goroutine-engine-pro` feature. See [pricing](https://lyeve.com/pricing/).

:::caution[Beta]
`goroutine-engine-pro` is in beta. It works as this page describes, and its
fields can still change before it is marked stable.
:::

The engine picks four runtime values from the machine it runs on: how many CPU
threads it schedules on, its soft memory limit, the garbage collector's target
and the size of its database pool. Runtime settings show each value in force
and where it came from. With `goroutine-engine-pro`, a super admin can change
them while the engine runs, start from a preset for one server or for
replicas, and read recommendations worked out from the machine and the
database.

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

Each value names its source:

| Source | Means |
|---|---|
| Environment variable | A variable the deployment sets, such as `GOMEMLIMIT`. The value is pinned. |
| Configuration file | A key in `lyeve.yaml`. The value is pinned. |
| Console setting | A value saved in the console or with the API. |
| Container limit | The container's CPU or memory limit. |
| This machine | The machine's CPUs or memory, with no container limit below them. |
| Default | The engine's default. |
| Changed on the running engine | Something changed the value after the engine applied it, such as a [collector change](request-profiling.md) made over the API. |

A pinned value cannot be saved from the console or the API. The console shows
the field read only and names the variable or the key, and says to change it
where the engine is deployed and restart. `GOMAXPROCS`, `GOMEMLIMIT` and `GOGC`
always pin their value, because Go reads them itself. `CPU_QUOTA`,
`MEMORY_LIMIT_BYTES` and `DATABASE_MAX_CONNECTIONS` pin theirs unless you name
them in `LYEVE_OVERRIDABLE`, or mark the key `!overridable` in the file. See
[change a setting](../how-to/change-a-setting.md).

## Try it

For the console steps, you are signed in to LyEve Console as a super
admin. For the API steps, you need a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. See the values in force.**

<div class="paths">
<div data-path="console">

Open **Insight > Observability** and find **Runtime and scaling**. **CPU
threads**, **Soft memory limit**, **GC target** and **Database pool** each show
the value **In force**, with its source below it. **Machine and database** shows
what the engine read: **CPU limit**, **Host cores**, **Memory limit**, **Host
memory**, **Database connection limit**, **Database connections open**,
**Database cores** and **Shared cache**. A value the engine could not read says
why instead of showing 0.

An admin who is not a super admin sees **Only a super admin can see the
runtime settings.** in place of the panel.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/runtime/settings \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries `revision`, `licensed`, `settings`, `facts` and `replicas`.
Each setting names its `source`, and its `variable` when the deployment set it.
On a container with a 2 CPU limit, the CPU threads read:

```json
{ "value": 2, "mode": "automatic", "source": "container", "pinned": false, "live": true, "start_only": false }
```

`source` is one of `environment`, `file`, `console`, `container`, `machine`,
`default` or `running`.

</div>
</div>

**2. Change a value.** This needs a license with `goroutine-engine-pro`.

<div class="paths">
<div data-path="console">

Under **Soft memory limit**, choose **Share** and enter `80` in **Share of limit
(%)**. Under **Database pool**, enter `40` in **Connections per replica**.
Choose **Save settings**. The panel says **Settings saved.**, and each value
**In force** shows **Console setting** as its source.

Without the license, the panel says that changing these settings needs a
license, and the fields stay read only.

</div>
<div data-path="api">

Send the `revision` you read with the values you change. A setting you leave
out keeps its value, and `null` puts the default back.

```bash
curl -X PUT http://localhost:3001/api/admin/runtime/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"revision": 0, "memory": {"mode": "ratio", "ratio": 0.8}, "database_max_connections": 40}'
```

The answer is `200` with the same body as the read, with the new revision.
Without the license it is `402`.

</div>
</div>

## The settings

| Setting | Choices | Key and value in the `PUT` |
|---|---|---|
| **CPU threads** | **Automatic**, or **Fixed** from 1 to the machine's cores. | `"cpu": {"mode": "automatic"}` or `"cpu": {"mode": "fixed", "threads": 4}` |
| **Soft memory limit** | **Automatic** (85% of the limit), **Share** from 50% to 95% of the limit, **Fixed** at 64 MiB or more, or **None**. | `"memory": {"mode": "automatic"}`, `{"mode": "ratio", "ratio": 0.8}`, `{"mode": "bytes", "bytes": 1073741824}` or `{"mode": "none"}` |
| **GC target** | `-1` or more. `100` is the default. | `"gc_percent": 200` |
| **Database pool** | 5 to 10,000 connections per replica. | `"database_max_connections": 40` |

**Automatic** and **Share** follow the container's or the machine's memory as
it changes. A **Fixed** size is capped at that memory, and a size at or above
it counts as no limit, because the system stops the engine before Go's limit
is reached.

The GC target and the soft memory limit work together. A target of `-1` turns
collection off, and a target above `1000` lets the heap grow far past what it
uses. Both need a soft memory limit below the container's or the machine's
memory, and removing the limit is refused while either is set.

The panel also shows the replica database pool, backpressure and the
connection pooler under **Applied when the engine starts**. Those apply only
at start, and are set with their variables. See
[scale and tune](../scaling/index.md).

## Saving and replicas

A saved setting applies at once on the replica that saved it, and again every
time a replica starts, after the environment and the file are read. A pinned
value keeps the deployment's value.

Every replica that shares the database takes the change:

- With [replication](replication.md), each replica applies it within about a
  second, and the panel says **Applied on 2 of 3 replicas** until all of them
  have.
- Without it, each replica picks the change up within a minute.

An engine that runs without a database applies the change and stores nothing,
so the change lasts until it restarts. The panel says so when you save.

## Presets and recommendations

With the license, **Start from** offers three choices:

| Choice | Fills the fields with |
|---|---|
| **In force** | The values in force now. |
| **One server** | Values for one engine on its own server. |
| **Replicas** | Values for each of several replicas. |

A preset fills the fields and saves nothing. A pinned field keeps its value.
Review the values and choose **Save settings**.

**Recommendations** says why each value fits. They are worked out from:

- **The machine.** CPU threads stay **Automatic**, and the soft memory limit is
  85% of the container's limit or the machine's memory.
- **The database.** Each replica's pool is a share of 80% of the database's
  connection limit, split across the replicas, plus one more for a rolling
  update when there are several, less two for the engine's own sessions. It is capped at what the
  database's cores can serve, and it is never below 5.
- **The number of replicas.** On one server with a memory limit, the GC target
  is `200`, so the collector runs less often while the limit still caps memory.
  With several replicas it stays at `100`.

When the engine cannot read the database's cores, or does not know how many
replicas run, the panel asks for them in **Database cores** and **Replicas**.
Choose **Recalculate** to update the recommendations. Without the replica
count, the recommendations assume one replica.

The recommendations also warn when each replica's share falls below 5
connections, when a pool takes more than a third of the database's connections,
when several replicas run without [replication](replication.md), and when each
replica keeps its own cache.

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

When a license lapses, the values a replica applied stay until it restarts, and
the next save answers `402`.

## Routes

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/runtime/settings` | Super admin | The values in force with their sources, the machine and database figures, the revision, and how many replicas applied it. |
| `PUT` | `/api/admin/runtime/settings` | Super admin, with `goroutine-engine-pro` | Save one or more settings. The body carries the `revision` it read and is at most 4 KiB. |
| `GET` | `/api/admin/runtime/recommendations` | Super admin, with `goroutine-engine-pro` | The `one_server` and `several_replicas` presets, the `recommended` values and `warnings`. Takes `replicas` and `database_cores`, both optional whole numbers above 0. |

Another admin gets `403`. Every value in `presets` and `recommended` has the
shape the `PUT` takes, with a `reason`.

## Errors

A refusal below that names a `code` carries it beside an English `error`, and
the code does not change.

| Status | `code` | When |
|---|---|---|
| `400` | `unknown_field` | The body has a key the route does not take. `field` names it. |
| `402` | | Saving or reading the recommendations without the license. `error` is `payment_required` and `feature` is `feature:goroutine-engine-pro`. |
| `409` | `stale_revision` | Someone saved after you read. Read again and send the new revision. |
| `409` | `setting_pinned` | The deployment pins a value you sent. `variable` names it, and `source` is `environment` or `file`. |
| `409` | `runtime_settings_unavailable` | This engine offers no runtime settings. |
| `409` | `scaling_primitive_missing` | You sent a database pool to an engine without a database. |
| `413` | | The body is larger than 4 KiB. |
| `422` | `revision_required` | The body has no revision. |
| `422` | `nothing_to_change` | The body names no setting. |
| `422` | `setting_shape_invalid`, `setting_mode_unknown` | A setting has the wrong shape or an unknown `mode`. `field` names it. |
| `422` | `setting_out_of_bounds` | A value is outside its range. `field`, `min` and `max` give the range. |
| `422` | `cpu_threads_above_cores` | More threads than the machine has cores. |
| `422` | `gc_off_needs_memory_limit`, `gc_above_max_needs_memory_limit` | A GC target of `-1` or above `1000` without a soft memory limit below the memory. |
| `422` | `setting_refused` | The running engine refused a value the checks above passed. `field` names it. |
| `422` | | `replicas` or `database_cores` on the recommendations is not a whole number of 1 or more. |
| `503` | | The stored settings could not be read or saved. |

```json
{ "error": "database_max_connections must be between 5 and 10000", "code": "setting_out_of_bounds", "field": "database_max_connections", "min": 5, "max": 10000 }
```

## Related

- [Concurrency tuning](concurrency-tuning.md): the worker pool, the parallel
  engine and async hooks.
- [Scale and tune](../scaling/index.md): one replica or several, and the
  connection pool.
- [Configuration](../reference/configuration.md#concurrency-and-resources):
  the variables that set these values at start.
