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

In LyEve Console, open **Insight > Observability** and select the
**Goroutine engine** tab. Its **Tracker**, **Worker pool**, **Parallel
engine** and **Async hooks** cards show the same numbers as the API reads
below. **Goroutines by owner** lists the live tasks of each feature, with the
age of the oldest. Below them, the **Resize the pool**, **Parallel engine**
and **Async hooks** forms change the settings, each with its own **Apply**.

## Try it

For the console steps, sign in to the console as an admin. For the API steps,
put an admin token in `TOKEN`. The [quickstart](../getting-started/quickstart.md)
shows how to get one. Step 4 needs a super admin and a license with
`goroutine-engine-pro`.

**1. Read the worker pool.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability**.
2. Select the **Goroutine engine** tab.

The **Worker pool** card shows **Size** `100` and **Task timeout** `30 s`. It
also shows **Active**, **Waiting**, **Completed**, **Failed**, **Dropped** and
**Avg latency**. [Read the numbers](#read-the-numbers) says what each one means.

![The Goroutine engine tab with the tracker, a worker pool of 100 with nothing waiting, the parallel engine at 4 at once, and async hooks off.](images/concurrency-tuning.png)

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

The **Parallel engine** form takes **Max concurrent** and **Timeout**. The
**Async hooks** form takes **Workers**, **Queue size**, **Timeout** and **Run
hooks asynchronously**.

The forms are turned off when you cannot change these settings, and the tab
says why:

- An admin who is not a super admin sees **Only a super admin can change these.**
- Without the license, the tab shows **Your license does not include tuning the goroutine engine. You can still see the readings above.**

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

Writes need a super admin and a license with `goroutine-engine-pro`. The
pool write needs `size`. In the other two writes, a field you leave out keeps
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
