---
title: Concurrency tuning
description: See how busy the instance's background workers are. With a license, resize the worker pool, the parallel width and the async hook queue while it runs.
sidebar:
  order: 31
---

> **Included free** on every install, with every view of the worker pool, the parallel engine, async hooks and task status. Changing them on a running server, and the four settings that set them at start, need a license with the `goroutine-engine-pro` feature. See [pricing](https://lyeve.com/pricing/).

:::caution[Beta]
`goroutine-engine-pro` is in beta. It works as this page describes, and its
fields can still change before it is marked stable.
:::

Your instance hands background work to a shared pool of workers, runs some
work in parallel, such as cache warmup and dashboard queries, and can run the
hooks that follow a save in the background. Concurrency tuning shows how busy
each of these is. With `goroutine-engine-pro`, a super admin can resize them
without a restart.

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

Each replica has its own set. A change made over the API is stored and
reaches every replica, and each replica applies it again when it starts.
There are no per-tenant limits.

In LyEve Console, these live under **Insight > Observability**, in the **Goroutine engine**
section. **Tracker**, **Worker pool**, **Parallel engine** and **Async hooks** give the same
numbers as the reads below, and **Goroutines by owner** lists the live tasks of each feature
with the age of the oldest. Below them, **Resize the pool**, **Parallel engine** and **Async
hooks** change the settings with **Apply**. The section notes that changes apply to every
replica and stay after a restart.

## Try it

For the console steps, you are signed in to the console. For the API steps, you need
an admin token in `TOKEN`. The [quickstart](../getting-started/quickstart.md) shows how to get
one.

**1. Read the worker pool.**

<div class="paths">
<div data-path="console">

Open **Insight > Observability** and find **Goroutine engine**. **Worker pool** shows
**Size** `100`, **Active**, **Waiting**, **Completed**, **Failed**, **Dropped**, **Avg
latency** and **Task timeout** `30 s`.

![The Goroutine engine section with the tracker, a worker pool of 100 with nothing waiting, the parallel engine at 4 at once, async hooks off, and the live tasks of the review feature.](images/concurrency-tuning.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "size": 100, "active": 0, "waiting": 0, "completed": 3, "failed": 0, "dropped": 0, "avg_latency": "127.377427ms", "task_timeout": "30s" }
```

</div>
</div>

**2. Read the parallel engine.**

<div class="paths">
<div data-path="console">

**Parallel engine** shows **Max concurrent** `4` and **Timeout** `30 s`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/parallel \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "max_concurrent": 4, "timeout": "30s" }
```

</div>
</div>

**3. Read the async hook queue.**

<div class="paths">
<div data-path="console">

**Async hooks** shows **Enabled** **Off**, **Workers** `8`, **Queue size** `1024`,
**Timeout** `5 s`, and **Queued**, **Running**, **Overflow** and **Dropped**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/async-hooks \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "enabled": false, "workers": 8, "queue_size": 1024, "timeout": "5s", "queued": 0, "running": 0, "overflow": 0, "dropped": 0 }
```

</div>
</div>

**4. Grow the pool.** This needs a super admin and a license with `goroutine-engine-pro`.

<div class="paths">
<div data-path="console">

Under **Resize the pool**, enter `200` in **Pool size** and choose **Apply**. The form says
**Applied.** and **The change applies to every replica and stays after a restart.**, and
**Worker pool** shows
**Size** `200`. The **Parallel engine** form beside it takes **Max concurrent** and
**Timeout**, and the **Async hooks** form takes **Workers**, **Queue size**, **Timeout** and
**Run hooks asynchronously**, each with its own **Apply**.

Without the license, the section says that changing these settings needs a license, and the
three forms are turned off.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"size": 200}'
```

The answer is `200` with the pool's new state, `"size": 200` among it. A size above 4096
answers `422` with `worker pool size must be between 1 and 4096`. Without the license the
answer is `402`.

</div>
</div>

## Read the numbers

| Field | Means |
|---|---|
| Pool `active`, `waiting` | Tasks running now, and tasks waiting for a free worker. A steady `waiting` above 0 means the pool is too small. |
| Pool `failed` | Tasks that ran and failed. A bigger pool does not help. |
| Pool `dropped` | Tasks that never started, because their caller gave up before a worker was free. Read this before you raise the size. |
| Async hooks `overflow` | Hooks that found the queue full and ran inside the request instead. |
| Status `by_owner` | Live tasks and the oldest one's age, per feature. A count that only grows is a leak. |

## Change a setting

Writes need a super admin and a license with `goroutine-engine-pro`. The
pool write needs `size`. In the other two, a
field you leave out keeps its value. Durations are strings such as `30s` or
`5m`. Each write answers the new state and is
recorded in the [audit log](audit-log.md) with the values before and after.

| Request | Body | Allowed values |
|---|---|---|
| `PUT /api/admin/debug/goroutines/pool` | `{"size": 200}` | `size` from 1 to 4096. |
| `PUT /api/admin/debug/goroutines/parallel` | `{"max_concurrent": 8, "timeout": "30s"}` | `max_concurrent` from 1 to 1024. `timeout` above 0, at most `1h`. |
| `PUT /api/admin/debug/goroutines/async-hooks` | `{"workers": 8, "queue_size": 1024, "timeout": "5s", "enabled": true}` | `workers` from 1 to 1024. `queue_size` from 1 to 65536. `timeout` above 0, at most `10m`. |

Growing the pool lets waiting work start at once. Shrinking it lets running
work finish. Switching async hooks on or off applies from the next hook.

A change made over the API is stored, so it outlasts a restart and reaches
every replica. Each other replica takes it within about a second with
[replication](replication.md), and within a minute without. At start,
`GOROUTINE_ENGINE_POOL_SIZE`, `ASYNC_HOOKS_ENABLED` and `ASYNC_HOOK_TIMEOUT`
win over a stored value when the environment sets them. An engine that runs
without a database stores nothing, so there a change lasts until it
restarts.

## Without the license

Every view keeps working. The changes do not:

- Each `PUT` answers `402` with `payment_required`, naming
  `feature:goroutine-engine-pro`, and nothing changes.
- `GET /api/admin/debug/goroutines/tuning` answers `{"licensed": false}`, so a
  script can check before it writes.
- The four variables under [settings](#settings) are ignored. The instance
  logs a warning naming `goroutine-engine-pro` and starts with the defaults: a
  pool of 100 workers, after-save hooks run in order inside the request, and
  features warm their caches and stop one at a time.

When a license lapses, the running settings stay until the next restart, and
the next write answers `402`.

## Settings

These set the starting values. The first four need a license with
`goroutine-engine-pro`. Without it they are ignored with a warning in the log,
and the defaults apply. With it, a value that does not parse or is out of
range is logged and skipped, and the others still apply.

| Variable | What it does | Default | Needs |
|---|---|---|---|
| `GOROUTINE_ENGINE_ENABLED` | Warms feature caches and stops features in parallel, instead of one at a time. | `false` | `goroutine-engine-pro` |
| `GOROUTINE_ENGINE_POOL_SIZE` | Workers in the pool, from 1 to 4096. | `100` | `goroutine-engine-pro` |
| `ASYNC_HOOKS_ENABLED` | Runs after-save hooks in the background from the start. | `false` | `goroutine-engine-pro` |
| `ASYNC_HOOK_TIMEOUT` | How long one async hook may run. | `5s` | `goroutine-engine-pro` |
| `DB_WARMUP_PARALLELISM` | How many tasks the parallel engine runs at once. Must be positive. | `4` | Free |

A `DB_WARMUP_PARALLELISM` that does not parse, or is not positive, stops the
boot with a message naming the variable. Concurrency tuning runs on every install. If you set
`LYEVE_PLUGINS` to choose which features start, include `goroutine-engine` in
it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

| Method | Path | Who | Answers |
|---|---|---|---|
| `GET` | `/api/admin/debug/goroutines/status` | Admin | `total`, `runtime_total`, `by_source`, `by_owner`, `max_goroutines`, `leak_threshold`. |
| `GET` | `/api/admin/debug/goroutines/pool` | Admin | `size`, `active`, `waiting`, `completed`, `failed`, `dropped`, `avg_latency`, `task_timeout`. |
| `GET` | `/api/admin/debug/goroutines/parallel` | Admin | `max_concurrent`, `timeout`. |
| `GET` | `/api/admin/debug/goroutines/async-hooks` | Admin | `enabled`, `workers`, `queue_size`, `timeout`, `queued`, `running`, `overflow`, `dropped`. |
| `GET` | `/api/admin/debug/goroutines/tuning` | Admin | `licensed`: whether the writes below are allowed. |
| `PUT` | `/api/admin/debug/goroutines/pool` | Super admin, with `goroutine-engine-pro` | Resize the pool. |
| `PUT` | `/api/admin/debug/goroutines/parallel` | Super admin, with `goroutine-engine-pro` | Change the parallel engine. |
| `PUT` | `/api/admin/debug/goroutines/async-hooks` | Super admin, with `goroutine-engine-pro` | Change async hooks. |

## Errors

| Status | Message |
|---|---|
| `400` | `invalid JSON`, also sent for a field the route does not take. |
| `402` | `payment_required`, naming `feature:goroutine-engine-pro`, on any write without the license. |
| `409` | `async hooks need a worker pool, and this install runs without one` |
| `422` | `nothing to change: set max_concurrent or timeout` (or `workers, queue_size, timeout or enabled`) |
| `422` | `timeout must be a duration such as 30s` |
| `422` | A value outside the allowed range. The message states the range. |
| `503` | The change applied on this replica but could not be stored, so it lasts only until the restart. |

## Related

- [Request profiling](request-profiling.md): goroutine counts, CPU profiles
  and the slowest endpoints.
- [Scale and tune](../scaling/index.md): load shedding, replicas and the
  connection pool.
- [Runtime settings](runtime-settings.md): the CPU threads, memory limit, GC
  target and database pool, with presets for one server or replicas.
- [Troubleshooting](../guides/developer/troubleshooting.md): logs, request ids
  and tracing.
