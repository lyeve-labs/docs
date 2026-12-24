---
title: Concurrency tuning
description: See how busy the instance's background workers are. With a license, resize the worker pool, the parallel width and the async hook queue while it runs.
sidebar:
  order: 31
covers:
  console: ["/admin/observability/goroutines"]
  api:
    - "GET /api/admin/debug/goroutines/async-hooks"
    - "GET /api/admin/debug/goroutines/parallel"
    - "GET /api/admin/debug/goroutines/pool"
    - "GET /api/admin/debug/goroutines/status"
    - "GET /api/admin/debug/goroutines/tuning"
    - "GET /api/admin/runtime/recommendations"
    - "GET /api/admin/runtime/settings"
    - "PUT /api/admin/debug/goroutines/async-hooks"
    - "PUT /api/admin/debug/goroutines/parallel"
    - "PUT /api/admin/debug/goroutines/pool"
    - "PUT /api/admin/runtime/settings"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with every view of the worker pool, the parallel engine, async hooks and task status. Changing them on a running server, and the four settings that set them at start, need a license with the `goroutine-engine-pro` feature. See [pricing](https://lyeve.com/pricing/).

:::caution[Beta]
`goroutine-engine-pro` is in beta. It works as this page describes, and its
fields can still change before it is marked stable.
:::

Your instance hands background work to a shared pool of workers. It runs some
work in parallel, such as cache warmup and dashboard queries. It can also run
the hooks that follow a save in the background. Concurrency tuning shows how
busy each of these is. With `goroutine-engine-pro`, a super admin can resize
them without a restart.

:::tip[Best for]
- **Explaining slow requests when the database is not the cause.** See whether
  the pool has no free workers, or work is waiting for one.
- **Finding work that never ran.** `dropped` counts tasks whose caller gave up
  before a worker was free.
- **Taking after-save hooks out of the request.** Switch async hooks on and
  watch the queue.
- **Sizing for a traffic event.** Grow the pool for the day, then set it
  back.
:::

:::note[Use something else when]
- You want to know which endpoint is slow, or where its CPU time goes.
  [Request profiling](request-profiling.md) answers that.
- The instance itself is overloaded. Shedding load and adding replicas are on
  [scale and tune](../scaling/index.md).
- You want to change the CPU threads, the soft memory limit, the GC target or
  the database pool. [Runtime settings](runtime-settings.md) does that, for
  every replica.
:::

## How it works

| Part | What it does | Default |
|---|---|---|
| **Worker pool** | Runs the background work that features hand off. | 100 workers, 30 second task timeout |
| **Parallel engine** | Runs a batch of tasks side by side, such as cache warmup and dashboard queries. | 4 at once, 30 second timeout |
| **Async hooks** | Runs after-save hooks on the pool instead of inside the request. | Off, 8 workers, a queue of 1024, 5 second timeout |
| **Tracker** | Counts the background tasks the instance runs, by name and by feature. | |

An after-save hook is work a feature runs after a record is saved. Each
replica (one running copy of the engine) has its own pool, parallel engine
and hook queue. A change made over the API is stored
and reaches every replica. Each replica applies it again when it starts.
There are no per-tenant limits.

## In the console

Open **Insight** > **Observability** and select the **Goroutine engine** tab.
Every admin can open the tab and read it. Only a super admin can change it.

![The Goroutine engine tab with the Tracker, Worker pool, Parallel engine and Async hooks cards.](images/features-concurrency-tuning-readings.png)

The tab shows these parts, from the top:

| Part | What it shows | Who sees it |
|---|---|---|
| **Tracker** | **Tracked** tasks, the **Runtime** total, the **Ceiling** and the **Leak threshold**. | Every admin |
| **Worker pool** | **Size**, **Active**, **Waiting**, **Completed**, **Failed**, **Dropped**, **Avg latency** and **Task timeout**. | Every admin |
| **Parallel engine** | **Max concurrent** and **Timeout**. | Every admin |
| **Async hooks** | **Enabled**, **Workers**, **Queue size**, **Timeout**, **Queued**, **Running**, **Overflow** and **Dropped**. | Every admin |
| **Goroutines by owner** | The live tasks of each feature, with the age of the oldest. | Every admin |
| The three forms | **Resize the pool**, **Parallel engine** and **Async hooks**, each with its own **Apply**. | Every admin sees them. A super admin with the license can use them. |
| **Runtime and scaling** | The CPU threads, memory limit, GC target and database pool. See [Runtime and scaling](#runtime-and-scaling). | Super admin |

**Refresh**, at the top right, reads every number again.

The forms open on the values in force. Each form sends all of its fields, so
a field you leave alone keeps its value.

![The Resize the pool, Parallel engine and Async hooks forms, with Applied. under Resize the pool.](images/features-concurrency-tuning-forms.png)

| Control | What it does | Allowed values |
|---|---|---|
| **Pool size** | Sets how many workers run at the same time. | 1 to 4096 |
| **Max concurrent** | Sets how many tasks the parallel engine runs at the same time. | 1 to 1024 |
| **Timeout** (parallel engine) | Sets how long one task may run, as a duration such as `30s`. | Up to `1h` |
| **Workers** | Sets how many workers run async hooks. | 1 to 1024 |
| **Queue size** | Sets how many hooks can wait for a worker. When the queue is full, the next hook runs inside the request. | 1 to 65536 |
| **Timeout** (async hooks) | Sets how long one hook may run, as a duration such as `5s`. | Up to `10m` |
| **Run hooks asynchronously** | When checked, hooks run in the background. When clear, each hook runs inside the request that saved the record. | On or off |
| **Apply** | Saves that form's fields. | |

The forms are turned off when you cannot change these settings, and the tab
says why:

- An admin who is not a super admin sees **Only a super admin can change these.**
- Without the license, the tab shows **Your license does not include tuning the goroutine engine. You can still see the readings above.**

## Try it

For the console steps, sign in to the console as an admin. For the API steps,
put an admin token in `TOKEN`. The [quickstart](../getting-started/quickstart.md)
shows how to get one. Step 4 needs a super admin and a license with
`goroutine-engine-pro`.

**1. Read the worker pool.**

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability**.
2. Select the **Goroutine engine** tab.

The **Worker pool** card shows **Size** `100` and **Task timeout** `30 s`. It
also shows **Active**, **Waiting**, **Completed**, **Failed**, **Dropped** and
**Avg latency**. [Read the numbers](#read-the-numbers) says what each one means.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"size":100,"active":0,"waiting":0,"completed":0,"failed":0,"dropped":0,"avg_latency":"0s","task_timeout":"30s"}
```

`size` is the number of workers. The counters count from the last start of
this replica, so yours show the work your instance has done.

</div>
</div>

**2. Read the parallel engine.**

<div class="paths">
<div data-path="console">

On the same tab, the **Parallel engine** card shows **Max concurrent** `4` and
**Timeout** `30 s`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/parallel \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"max_concurrent":4,"timeout":"30s","lifecycle":false}
```

`max_concurrent` is how many tasks run at once. `lifecycle` is `true` when
features warm their caches and stop in parallel, which
`GOROUTINE_ENGINE_ENABLED` turns on at start.

</div>
</div>

**3. Read the async hook queue.**

<div class="paths">
<div data-path="console">

On the same tab, the **Async hooks** card shows **Enabled** `Off`, **Workers**
`8`, **Queue size** `1024` and **Timeout** `5 s`. It also shows **Queued**,
**Running**, **Overflow** and **Dropped**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/async-hooks \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"enabled":false,"workers":8,"queue_size":1024,"timeout":"5s","queued":0,"running":0,"overflow":0,"dropped":0}
```

`enabled` is `false`, so after-save hooks run inside the request that saved
the record.

</div>
</div>

**4. Grow the pool.**

<div class="paths">
<div data-path="console">

1. On the **Goroutine engine** tab, find the **Resize the pool** form.
2. Enter `200` in **Pool size**.
3. Select **Apply**.

The form shows **Applied.** and then **The change applies to every replica and
stays after a restart.** The **Worker pool** card now shows **Size** `200`.

The **Parallel engine** and **Async hooks** forms work the same way. The
controls of each are in [In the console](#in-the-console).

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"size": 200}'
```

```json
{"size":200,"active":0,"waiting":0,"completed":0,"failed":0,"dropped":0,"avg_latency":"0s","task_timeout":"30s"}
```

The answer is `200 OK` with the pool's new state. A size above 4096 answers
`422` with `worker pool size must be between 1 and 4096`. Without the license
the answer is `402`.

</div>
</div>

**5. Set the pool back.** Repeat step 4 with `100`, the default size.

## Read the numbers

| Field | Means |
|---|---|
| Pool `active`, `waiting` | Tasks running now, and tasks waiting for a free worker. A steady `waiting` above 0 means the pool is too small. |
| Pool `failed` | Tasks that ran and failed. A bigger pool does not help. |
| Pool `dropped` | Tasks that never started, because their caller gave up before a worker was free. Read this before you raise the size. |
| Async hooks `overflow` | Hooks that found the queue full and ran inside the request instead. |
| Async hooks `dropped` | Hooks that waited longer than the timeout for a worker and never ran. |
| Status `by_owner` | Live tasks and the oldest one's age, per feature. A count that only grows is a leak. |

## Change a setting

Writes need a super admin and a license with `goroutine-engine-pro`. In the
console, the three forms on the **Goroutine engine** tab make these writes.
Over the API, the pool write needs `size`. In the other two writes, a field you leave out keeps
its value. Durations are strings such as `30s` or `5m`. Each write answers the
new state. Each write is also recorded in the [audit log](audit-log.md) with
the values before and after.

| Request | Body | Allowed values |
|---|---|---|
| `PUT /api/admin/debug/goroutines/pool` | `{"size": 200}` | `size` from 1 to 4096. |
| `PUT /api/admin/debug/goroutines/parallel` | `{"max_concurrent": 8, "timeout": "30s"}` | `max_concurrent` from 1 to 1024. `timeout` above 0, at most `1h`. |
| `PUT /api/admin/debug/goroutines/async-hooks` | `{"workers": 8, "queue_size": 1024, "timeout": "5s", "enabled": true}` | `workers` from 1 to 1024. `queue_size` from 1 to 65536. `timeout` above 0, at most `10m`. |

Growing the pool lets waiting work start at once. Shrinking it lets running
work finish. Switching async hooks on or off applies from the next hook.

A change made over the API is stored, so it outlasts a restart and reaches
every replica. With [replication](replication.md), each other replica takes
it within about a second. Without it, each replica takes it within a minute.

At start, an environment variable wins over a stored value for the same
setting. That holds for `GOROUTINE_ENGINE_POOL_SIZE`, `ASYNC_HOOKS_ENABLED`
and `ASYNC_HOOK_TIMEOUT`. An engine that runs without a database stores
nothing, so there a change lasts until it restarts.

## Runtime and scaling

Below the forms, the **Runtime and scaling** panel sets how the engine uses
its CPU, memory and database. Only a super admin sees it. Another admin sees
**Only a super admin can see the runtime settings.**

![The Runtime and scaling panel with Recommendations, Start from, and the CPU threads and Soft memory limit cards.](images/features-concurrency-tuning-runtime.png)

| Part | What it does |
|---|---|
| **Recommendations** | Shows any warnings about the database pool, the replicas or the cache. It asks for **Replicas** when the engine cannot count them, and for **Database cores** when the database does not report them. **Recalculate** works the recommendations out again. |
| **Start from** | **In force**, **One server** or **Replicas**. A preset fills the fields below and saves nothing. |
| **CPU threads** | **Automatic** or **Fixed**, with the value in force and where it came from. |
| **Soft memory limit** | **Automatic**, **Share**, **Fixed** or **None**. |
| **GC target** | **Target (%)**. `100` is the default. |
| **Database pool** | **Connections per replica**, from 5 to 10,000. |
| **Save settings** | Saves the fields you changed, on every replica. |
| **Applied when the engine starts** | **Replica database pool**, **Backpressure** and **Connection pooler**. These are read only, and change only when the engine starts. |
| **Machine and database** | What the engine read from the machine and the database, such as **Host memory** and **Database connection limit**. |

Under each card, a **Recommended:** line gives a value and why it fits. On
one server with a soft memory limit, the **GC target** card recommends
`200%`.

Saving, the presets and the recommendations need `goroutine-engine-pro`, as
the forms above do. [Runtime settings](runtime-settings.md) walks the panel,
the presets and how each value is picked.

## Without the license

Every view keeps working. The changes do not:

- Each `PUT` answers `402` with `payment_required`, naming
  `feature:goroutine-engine-pro`, and nothing changes.
- `GET /api/admin/debug/goroutines/tuning` answers `{"licensed": false}`, so a
  script can check before it writes.
- The four variables under [settings](#settings) are ignored. The instance
  logs a warning naming `goroutine-engine-pro` and starts with the defaults.
  The pool has 100 workers, and after-save hooks run inside the request.
  Features warm their caches and stop one at a time.

When a license lapses, the running settings stay until the next restart. The
next write answers `402`.

## Settings

These environment variables set the starting values. The first four need a
license with `goroutine-engine-pro`. Without it they are ignored with a
warning in the log, and the defaults apply. With it, a value that does not
parse or is out of range is logged and skipped. The others still apply.

| Variable | What it does | Default | Needs |
|---|---|---|---|
| `GOROUTINE_ENGINE_ENABLED` | Warms feature caches and stops features in parallel, instead of one at a time. | `false` | `goroutine-engine-pro` |
| `GOROUTINE_ENGINE_POOL_SIZE` | Workers in the pool, from 1 to 4096. | `100` | `goroutine-engine-pro` |
| `ASYNC_HOOKS_ENABLED` | Runs after-save hooks in the background from the start. | `false` | `goroutine-engine-pro` |
| `ASYNC_HOOK_TIMEOUT` | How long one async hook may run. | `5s` | `goroutine-engine-pro` |
| `DB_WARMUP_PARALLELISM` | How many tasks the parallel engine runs at once. Must be positive. | `4` | Free |

A `DB_WARMUP_PARALLELISM` that does not parse, or is not positive, stops the
boot with a message naming the variable.

Concurrency tuning runs on every install. If you set `LYEVE_PLUGINS` to
choose which features start, include `goroutine-engine` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

| Method | Path | Who | Answers |
|---|---|---|---|
| `GET` | `/api/admin/debug/goroutines/status` | Admin | `total`, `runtime_total`, `by_source`, `by_owner`, `max_goroutines`, `leak_threshold`. |
| `GET` | `/api/admin/debug/goroutines/pool` | Admin | `size`, `active`, `waiting`, `completed`, `failed`, `dropped`, `avg_latency`, `task_timeout`. |
| `GET` | `/api/admin/debug/goroutines/parallel` | Admin | `max_concurrent`, `timeout`, `lifecycle`. |
| `GET` | `/api/admin/debug/goroutines/async-hooks` | Admin | `enabled`, `workers`, `queue_size`, `timeout`, `queued`, `running`, `overflow`, `dropped`. |
| `GET` | `/api/admin/debug/goroutines/tuning` | Admin | `licensed`: whether the writes below are allowed. |
| `PUT` | `/api/admin/debug/goroutines/pool` | Super admin, with `goroutine-engine-pro` | Resize the pool. |
| `PUT` | `/api/admin/debug/goroutines/parallel` | Super admin, with `goroutine-engine-pro` | Change the parallel engine. |
| `PUT` | `/api/admin/debug/goroutines/async-hooks` | Super admin, with `goroutine-engine-pro` | Change async hooks. |
| `GET` | `/api/admin/runtime/settings` | Super admin | The runtime values in force and where each came from. |
| `PUT` | `/api/admin/runtime/settings` | Super admin, with `goroutine-engine-pro` | Change the runtime values. |
| `GET` | `/api/admin/runtime/recommendations` | Super admin, with `goroutine-engine-pro` | The presets and recommended values. |

The three runtime routes are described in full on
[runtime settings](runtime-settings.md#routes).

## Errors

| Status | Message |
|---|---|
| `400` | `invalid JSON`, also sent for a field the route does not take. |
| `402` | `payment_required`, naming `feature:goroutine-engine-pro`, on any write without the license. |
| `409` | The engine runs without the part the route changes, such as `this engine runs without a worker pool`. |
| `422` | `nothing to change: set max_concurrent or timeout`, or `nothing to change: set workers, queue_size, timeout or enabled` on the async hooks route. |
| `422` | `timeout must be a duration such as 30s` on the parallel route, and `such as 5s` on the async hooks route. |
| `422` | A value outside the allowed range. The message states the range. |
| `503` | `the change applies to this replica but could not be stored, so it lasts until the engine restarts` |

## Related

- [Request profiling](request-profiling.md): goroutine counts, CPU profiles
  and the slowest endpoints.
- [Scale and tune](../scaling/index.md): load shedding, replicas and the
  connection pool.
- [Runtime settings](runtime-settings.md): the CPU threads, memory limit, GC
  target and database pool, with presets for one server or replicas.
- [Troubleshooting](../guides/developer/troubleshooting.md): logs, request ids
  and tracing.
