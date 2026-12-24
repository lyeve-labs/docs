---
title: "24. Performance"
description: "Read the connection pool and the slowest endpoints, capture a flame graph, check the heap, size the goroutine engine and cache public reads."
sidebar:
  order: 24
covers:
  console:
    - "/admin/observability"
    - "/admin/observability/profiler"
    - "/admin/observability/profiler/capture"
    - "/admin/observability/profiler/memory"
    - "/admin/observability/goroutines"
    - "/admin/observability/queries"
    - "/admin/observability/cache"
    - "/admin/observability/cache/rules"
    - "/admin/observability/cache/stored"
    - "/admin/observability/idempotency"
  api:
    - "GET /api/admin/pool/health"
    - "GET /api/admin/debug/latency"
    - "GET /api/admin/debug/profiler/slowest"
    - "POST /api/admin/debug/profiler/flamegraph/{endpoint}"
    - "GET /api/admin/debug/profiler/memory"
    - "GET /api/admin/debug/goroutines/pool"
    - "PUT /api/admin/debug/goroutines/pool"
    - "GET /api/admin/query-log"
    - "GET /api/admin/query-log/analyze-pg"
    - "GET /api/admin/cache/stats"
    - "POST /api/admin/cache/rules"
    - "POST /api/admin/cache/flush"
    - "POST /api/v1/content/{schema}"
    - "GET /api/admin/idempotency/stats"
    - "DELETE /api/admin/idempotency/{key}"
verified:
  engine: v0.69.2
  console: v0.35.2
---

In this lesson you look for what makes the engine slow: the database pool, the slowest
endpoints, where the CPU time goes, the heap and the slow requests. Then you see what the cache
and the idempotency store hold.

Sign in as a super admin, because the profiler and slow queries open only for one. An admin
sees the other screens. The API steps need the session token from [lesson 1](run-lyeve.md)'s
sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again when a call answers `401`.
[Lesson 23](logs-and-errors.md) is the one before this.

Read the trips a few times first, so the screens have something to show. A trip read needs a
credential, so the loop sends your token:

```bash
for i in 1 2 3 4 5; do
  curl -s -o /dev/null http://localhost:3002/api/v1/content/trip \
    -H "Authorization: Bearer $TOKEN"
done
```

## Read the overview

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open **Insight** > **Observability**. The **Overview** tab opens first.

- **Connection pool** shows **Engine**, **Ping latency** and **Goroutines**, then the
  connections **Open**, **In use** and **Idle**, with a **Healthy** or **Unhealthy** badge.
- **Wait count** counts the requests that waited for a free connection. A count that keeps
  growing means requests queue for the database.
- **Latency rankings** lists the endpoints with their **Count** and the **Min**, **Avg**,
  **P50**, **P95**, **P99** and **Max** time. **Top 10**, **Top 20**, **Top 50** and
  **Top 100** set how many rows it shows. It shows 20 at first.

**Refresh** reads the pool and the rankings again.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/pool/health \
  -H "Authorization: Bearer $TOKEN"

curl "http://localhost:3001/api/admin/debug/latency?top=10" \
  -H "Authorization: Bearer $TOKEN"
```

The pool answer carries `engine`, `healthy`, `open_connections`, `in_use`, `idle` and
`wait_count`. A super admin's answer also carries `slow_queries`. The rankings come in
`slowest`, one row per method and path, with times in microseconds such as `p95_us`.

</div>
</div>

![The Observability overview, with a healthy connection pool and the latency rankings.](./images/performance-overview.png)

## Find the slowest endpoints

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Profiler**. The **Timings** tab lists the 20
   slowest endpoints by p95 under **Slowest endpoints**.
2. Choose a path in the list. The page adds its methods and its recent requests. Each request
   shows when it was **Captured**, its **Status**, **Duration**, **Alloc**, **Goroutines** and
   **Plugin**.
3. The list holds only the 20 slowest, so your trip reads may not be in it. To open them, add
   `?endpoint=api/v1/content/trip` to the page address. **Clear selection** closes the detail.
4. **By plugin** at the bottom shows where the time went by feature.

**Alloc** and **Goroutines** read `0` unless the `PROFILER_CAPTURE_MEMSTATS` setting is on.
[Request profiling](../features/request-profiling.md#settings) explains it. **Reset** asks
**Reset the profiler?** and then deletes the sampled requests and the memory snapshots.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/profiler/slowest \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists 20 rows in `slowest`, each with its `endpoint`, `method`, `count` and times in
nanoseconds such as `p95_duration_ns`.

</div>
</div>

![The trip route opened on the Timings tab, with its POST and GET rows and the recent requests for each.](./images/performance-endpoint.png)

## Capture a flame graph

> **Included free** on every install.

A flame graph shows where the CPU time goes while you send traffic.

<div class="paths">
<div data-path="console">

1. On **Profiler**, choose the **Profiles** tab.
2. Under **Flamegraph**, enter `/api/v1/content/trip` in **Endpoint**. Keep `5` in **Window**,
   which takes 1 to 25 seconds.
3. Choose **Capture**. Run the read loop from the top of this lesson in a terminal while it
   samples. The graph appears below the cards when the window ends, headed by the endpoint and
   "5s CPU".

The endpoint is a label only, because the profile covers the whole process. Under
**pprof export**, **CPU**, **Goroutines**, **Heap** and **Allocations** download a profile for
the standard Go tools. **CPU window** sets how long the CPU profile samples.

</div>
<div data-path="api">

```bash
curl -X POST "http://localhost:3001/api/admin/debug/profiler/flamegraph/api/v1/content/trip?duration_sec=5" \
  -H "Authorization: Bearer $TOKEN" \
  | jq -r .svg > trip-flamegraph.svg
```

The call answers after the window, with `endpoint`, `duration_sec`, `profile_type` `cpu` and the
graph in `svg`. The command saves the graph to `trip-flamegraph.svg`. Open it in a browser.

</div>
</div>

![Entering the trip endpoint and a five second window on the Profiles tab, choosing Capture and the flame graph appearing.](./media/performance-flamegraph.mp4)

## Check the heap for a leak

> **Included free** on every install.

<div class="paths">
<div data-path="console">

On **Profiler**, choose the **Memory** tab. The badge reads **Steady** or **Leak likely**. The
figures are **Heap in use**, **Heap objects**, **Allocated total**, **GC cycles**,
**Goroutines** and **Heap slope**. Snapshots are taken on a schedule, so the trend fills in over
time. The line below the figures gives the time of the last snapshot.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/profiler/memory \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the `snapshots`, with `slope_bytes_per_sec` and `leak_likely`.

</div>
</div>

![The Memory tab with a steady heap and its snapshot figures.](./images/performance-memory.png)

## Size the goroutine engine

> **Included free** on every install, to read. Changing a setting needs a super admin and a license with the `goroutine-engine-pro` feature. See [pricing](https://lyeve.com/pricing/).

<div class="paths">
<div data-path="console">

1. On **Insight** > **Observability**, choose the **Goroutine engine** tab.
2. Read **Worker pool**: **Size**, **Active**, **Waiting**, **Completed**, **Failed**,
   **Dropped**, **Avg latency** and **Task timeout**. A **Waiting** count that stays above
   zero means the pool is too small.
3. Under **Resize the pool**, enter `200` in **Pool size**, which takes 1 to 4096. Choose
   **Apply**.

The card reads **Applied.** and says the change applies to every replica and stays after a
restart. **Size** under **Worker pool** now reads 200. Set it back to `100`, the default size,
the same way.

The tab also shows the **Tracker**, the **Parallel engine**, the **Async hooks** and
**Goroutines by owner**. The **Parallel engine** and the **Async hooks** each have a form beside
**Resize the pool**. **Runtime and scaling** below
them sets CPU threads, the memory limit, the garbage collection target and the database pool.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN"
```

With the license, resize the pool:

```bash
curl -X PUT http://localhost:3001/api/admin/debug/goroutines/pool \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"size": 200}'
```

The answer is the pool with `"size":200`. Send `{"size": 100}` to set it back. A size outside 1
to 4096 answers `422` with `worker pool size must be between 1 and 4096`.

</div>
</div>

On a free install the readings are the same and the forms are turned off. A note says your
license does not include tuning the goroutine engine. An admin who is not a super admin sees the
forms turned off with **Only a super admin can change these.** That admin also sees
**Could not load the tracker.** and **Only a super admin can see the runtime settings.**
[Concurrency tuning](../features/concurrency-tuning.md) explains each setting.

![The Goroutine engine tab on a free install, with the numbers and the resize controls not enabled.](./images/performance-goroutines-free.png)

![The Goroutine engine tab on a licensed install, with Resize the pool ready to change the pool size of 100.](./images/performance-goroutines-licensed.png)

## Analyze slow requests

> **Requires** a license with the `query-monitor` feature. See [pricing](https://lyeve.com/pricing/).

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Slow queries**. **Sampled** counts the entries, and
   **Slowest on this page** and **Median on this page** read the list below.
2. **Captured statements** lists each entry with its **Statement**, the time it **Took**, its
   **Rows**, its **Caller** and when it was **Captured**. A slow request shows its method and
   path as the statement and `http` as the caller. The flame graph you captured is there,
   because it took five seconds.
3. Type `flamegraph` in the search box, which reads **Statement, caller or tenant**. The list
   keeps only the flame graph capture.
4. Choose **Analyze postgres**, or the button for your database. **Index suggestions** lists
   each **Table**, its **Columns**, **Why**, and the **DDL** that would create the index.
   **Clear** hides the analysis.

On PostgreSQL without the `pg_stat_statements` extension, the analysis reads "No plans were
read. Plans come from pg_stat_statements, and the extension is not installed in this database."
[Prepare the database](../features/slow-query-analysis.md#prepare-the-database) says what each
database needs before plans can be read.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/query-log?limit=5&q=flamegraph" \
  -H "Authorization: Bearer $TOKEN"

curl "http://localhost:3001/api/admin/query-log/analyze-pg?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

`q` keeps the entries whose statement, caller or tenant holds the text. Each entry has its
`query_text`, `duration_ms`, `caller_file` and `captured_at`. The analysis counts the plans it
read in `plans_read`. When that is `0`, `no_plans_reason` says why, such as `source_missing`.

</div>
</div>

On an install without the feature, **Slow queries** shows a card that says the feature is not
included.

![Slow queries on a free install, with the card that says the feature is not included.](./images/performance-queries-free.png)

![Slow queries on a licensed install after Analyze postgres, with the captured requests.](./images/performance-queries-licensed.png)

## Cache public reads

> **Included free** on every install, with up to 10 response cache rules per tenant. More rules need a license with the `cache-pro` feature. See [pricing](https://lyeve.com/pricing/).

A rule keeps the answers of a public read route, one that answers without a credential. The
[public delivery](../features/content-delivery.md) routes are such routes. Once `trip` is
marked for public delivery, a rule can serve its trips from the cache.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Cache**. The **Overview** tab shows the **Hit rate**,
   **Entries**, **Evicted** and **Misses**. **Providers** lists each cache provider with its
   **Circuit**, such as **Healthy**.
2. Choose the **Response cache rules** tab, then **New rule**.
3. Enter `/api/v1/delivery/trip/**` in **Route**. The final `**` also matches the list itself.
4. Keep `300` in **Time to live, in seconds**. Enter `trip` in **Tags**, so a trip change clears
   what the rule cached. Keep **Serve from the cache** on.
5. Choose **Create**. The rule's row reads **Serving**.

The **Stored** tab lists what the cache holds, with each key's **Size**, **Tags** and
**Expires**. **Flush the cache** there empties it after you confirm.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "/api/v1/delivery/trip/**", "ttl_seconds": 300, "tags": ["trip"]}'
```

The answer is `201` with the rule and `"enabled":true`. A second rule with the same pattern
answers `409`. Read the counters and empty the cache:

```bash
curl http://localhost:3001/api/admin/cache/stats \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/cache/flush \
  -H "Authorization: Bearer $TOKEN"
```

The flush answers `{"message":"cache flushed"}`.

</div>
</div>

To see the rule work, mark `trip` for public delivery as
[Mark a content type](../features/content-delivery.md#mark-a-content-type) shows. Read the list
twice with no credential:

```bash
curl -s -o /dev/null -D - http://localhost:3002/api/v1/delivery/trip | grep -i x-cache
```

The first read answers `X-Cache: MISS` and the second `X-Cache: HIT`. A rule takes up to 10
seconds to reach every request. **Hit rate** on the **Overview** tab counts the hit. Turn
public delivery off again afterward if your trips should not be read without a credential.

![Opening New rule on Response cache rules, entering the trip delivery route, a time to live and the trip tag, and creating it.](./media/performance-cache-rule.mp4)

A request that carries a token, an API key or a cookie is never served from the cache.
[What is never cached](../features/caching.md#what-is-never-cached) lists the rest.

## See idempotency keys

> **Included free** on every install.

A client that sends an `Idempotency-Key` can retry a write without making it twice. Create a trip
with a key, with the fields your `trip` type requires:

```bash
curl -i -X POST http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: trip-lisbon-001" \
  -d '{"data": {"title": "Lisbon in four days"}}'
```

The answer is `201` with the new trip and `Idempotency-Replayed: false`. Send it again. The
answer is the same trip, with the same `id`, and `Idempotency-Replayed: true`.

<div class="paths">
<div data-path="console">

Open **Insight** > **Observability** > **Idempotency**. **Keys held**,
**With a stored response** and **In flight** count the keys.

- **Keys** lists `trip-lisbon-001` with its **Request** `POST /api/v1/content/trip`, the state
  **Stored**, one **Replays** and its **Age**.
- **All**, **Not finished** and **Stored** filter the list, and the search box finds a key,
  method or path.
- A key whose request never finished has a release button in its row. After you confirm, the
  next request with that key runs again.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/idempotency/stats \
  -H "Authorization: Bearer $TOKEN"
```

The answer reads `"total":1,"completed":1,"in_flight":0`. To let the next request with a key
run again, delete it. This works for a stored key too:

```bash
curl -X DELETE http://localhost:3001/api/admin/idempotency/trip-lisbon-001 \
  -H "Authorization: Bearer $TOKEN"
```

The delete answers `204`.

</div>
</div>

## Next

[25. Captures, synthetic checks and telemetry](captures-and-telemetry.md) records and replays
requests and watches the site from outside. For depth, read
[Request profiling](../features/request-profiling.md),
[Slow query analysis](../features/slow-query-analysis.md),
[Caching](../features/caching.md), [Idempotent requests](../features/idempotent-requests.md),
[Concurrency tuning](../features/concurrency-tuning.md) and [Scale and tune](../scaling/index.md).
