---
title: Request profiling
description: Check the connection pool, find the slowest endpoints and watch heap growth. Download CPU, heap and goroutine profiles and tune garbage collection.
sidebar:
  order: 53
covers:
  console: ["/admin/observability", "/admin/observability/profiler", "/admin/observability/profiler/capture", "/admin/observability/profiler/memory"]
  api:
    - "GET /api/admin/auth/me"
    - "GET /api/admin/debug/gc-config"
    - "GET /api/admin/debug/goroutines"
    - "GET /api/admin/debug/goroutines/async-hooks"
    - "GET /api/admin/debug/goroutines/parallel"
    - "GET /api/admin/debug/goroutines/pool"
    - "GET /api/admin/debug/goroutines/status"
    - "GET /api/admin/debug/latency"
    - "GET /api/admin/debug/pprof/"
    - "GET /api/admin/debug/pprof/allocs"
    - "GET /api/admin/debug/pprof/block"
    - "GET /api/admin/debug/pprof/cmdline"
    - "GET /api/admin/debug/pprof/goroutine"
    - "GET /api/admin/debug/pprof/goroutineleak"
    - "GET /api/admin/debug/pprof/heap"
    - "GET /api/admin/debug/pprof/mutex"
    - "GET /api/admin/debug/pprof/profile"
    - "GET /api/admin/debug/pprof/symbol"
    - "GET /api/admin/debug/pprof/threadcreate"
    - "GET /api/admin/debug/pprof/trace"
    - "GET /api/admin/debug/profiler/endpoint/*"
    - "GET /api/admin/debug/profiler/endpoint/{endpoint}"
    - "GET /api/admin/debug/profiler/endpoints"
    - "GET /api/admin/debug/profiler/memory"
    - "GET /api/admin/debug/profiler/plugins"
    - "GET /api/admin/debug/profiler/slowest"
    - "GET /api/admin/pool/health"
    - "POST /api/admin/debug/gc-config"
    - "POST /api/admin/debug/profiler/flamegraph/*"
    - "POST /api/admin/debug/profiler/flamegraph/{endpoint}"
    - "POST /api/admin/debug/profiler/profile/allocs"
    - "POST /api/admin/debug/profiler/profile/cpu"
    - "POST /api/admin/debug/profiler/profile/goroutine"
    - "POST /api/admin/debug/profiler/profile/heap"
    - "POST /api/admin/debug/profiler/reset"
    - "PUT /api/admin/debug/goroutines/async-hooks"
    - "PUT /api/admin/debug/goroutines/parallel"
    - "PUT /api/admin/debug/goroutines/pool"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install.

Request profiling shows where your instance spends its time and memory. You
install no agent and redeploy nothing. It times every request to the Admin API
and the Content API and ranks endpoints by latency. It watches the heap for
signs of a leak. It also hands you profiles to open on your own computer.

:::tip[Best for]
- **Finding which endpoint is slow.** Rank every endpoint by p95, then look at
  one endpoint's requests.
- **Seeing where the CPU time goes.** Record a CPU profile or a flame graph for
  a few seconds while the slow traffic runs.
- **Telling a memory leak from normal growth.** The heap trend says whether
  the heap keeps growing, and how fast.
- **Finding a goroutine leak.** Goroutine counts are grouped by the feature
  that started them.
- **Checking the database connection pool.** The overview shows open, busy
  and idle connections, and whether the pool passes its health checks.
- **Trading memory for CPU.** Change how often garbage collection runs on the
  live process, with no restart.
:::

:::note[Use something else when]
- You want latency and error rates over days on a dashboard.
  [Metrics export](metrics-export.md) sends them to your monitoring stack.
- The time goes into the database. [Slow query analysis](slow-query-analysis.md)
  records the slow statements and their plans.
- You want to know why one request failed rather than why many are slow.
  [Logs](logs.md) find it by request id.
:::

## How it works

Every tool on this page answers a super admin only, because each one describes
every tenant's traffic. A plain admin can read the connection pool, the garbage
collection settings and the concurrency views listed under [Routes](#routes).

| Tool | What it gives you |
|---|---|
| **Profiler** | The last 10,000 requests, ranked by endpoint, method and feature, a heap trend, profile downloads and flame graphs. |
| **Latency ranking** | The slowest routes by p50, p95 and p99, with each route's ids folded into one row. |
| **Standard profiles** | The usual Go pprof URLs, for tools that expect them. |
| **Goroutine counts and garbage collection** | Live goroutine counts, and the collector's settings. |

Everything here is held in memory. It covers the whole process, not one
tenant, and a restart clears it. With more than one replica, each replica
answers for itself.

The profiler counts each request path on its own row, ids included, and leaves
the query string out. Streams, such as a WebSocket or an event stream, are left
out, because their duration measures how long the client stayed.

A **profile** is a file that lists, by function, where the process spent CPU
time or what it holds in memory. You open it with `go tool pprof`, which comes
with the Go toolchain. You need Go on your own computer only, not on the
server. Reading the result needs no Go knowledge:
`go tool pprof -http=:8080 cpu.pb.gz` opens it in a browser, flame graph
included.

In LyEve Console, the profiler is under **Insight** > **Observability** > **Profiler**.
The menu entry shows for a super admin only. The page has three tabs:

- **Timings** ranks the twenty slowest endpoints by p95 under **Slowest
  endpoints**, with their count, average, p50, p99, maximum and average
  allocation. **By plugin** groups the same timings by the feature that served
  each request.
- **Memory** shows the heap in use, heap objects, the total allocated, garbage
  collection cycles, goroutines and the heap slope. A badge reads **Steady**
  or **Leak likely**.
- **Profiles** records a CPU flame graph under **Flamegraph**, and downloads a
  **CPU**, **Goroutines**, **Heap** or **Allocations** profile under **pprof
  export**.

**Reset** on the Timings and Memory tabs clears the recorded requests and heap
samples, then takes a new heap sample.

**Insight** > **Observability** opens on its **Overview** tab, with the health
of the database connection pool and the latency ranking.
[Read the overview](#read-the-overview) explains each figure.

## Try it

For the console steps, sign in to the console as a super admin. For the API
steps, put a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Send some traffic.** The profiler ranks the requests your instance has
served since it started. On a new install with no traffic yet, send twenty
requests from a terminal. Each one reads your own account:

```bash
for i in $(seq 1 20); do
  curl -s -o /dev/null http://localhost:3001/api/admin/auth/me \
    -H "Authorization: Bearer $TOKEN"
done
```

The loop prints nothing.

**2. Rank the slowest endpoints.**

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Profiler**. The **Timings** tab opens.
2. Read **Slowest endpoints**. Each row shows the method and path with its
   **Count**, **Avg**, **P50**, **P95**, **P99**, **Max** and **Avg alloc**,
   slowest p95 first. The line beside the heading says how many endpoints were
   sampled.

![The Timings tab of the Profiler page, with the slowest endpoints ranked by p95, each with its count, average and percentiles.](images/request-profiling.png)

</div>
<div data-path="api">

Ask for the twenty endpoints with the highest p95:

```bash
curl http://localhost:3001/api/admin/debug/profiler/slowest \
  -H "Authorization: Bearer $TOKEN"
```

Read `slowest`. Each entry is one path and method, slowest p95 first. This
is the first entry from a run:

```json
{
  "slowest": [
    {
      "endpoint": "/api/admin/auth/login",
      "method": "POST",
      "count": 3,
      "avg_duration_ns": 56256483.333333336,
      "p50_duration_ns": 56441780,
      "p95_duration_ns": 56441780,
      "p99_duration_ns": 56441780,
      "max_duration_ns": 57602986,
      "avg_alloc_bytes": 0,
      "total_alloc_bytes": 0,
      "last_seen": "2026-12-18T09:22:32.156212375Z"
    }
  ]
}
```

Durations are in nanoseconds, so `56441780` is 56.4 ms. The allocation fields
stay `0` unless `PROFILER_CAPTURE_MEMSTATS` is on (see [Settings](#settings)).

</div>
</div>

**3. Look at one endpoint's requests.**

<div class="paths">
<div data-path="console">

1. On the **Timings** tab, choose a path in **Slowest endpoints**. A section
   headed with the path opens below the table, with the number of samples
   recorded.
2. Read its table, one row per method, with the same columns as above.
3. Read **Recent GET requests**. It lists up to 20 requests with their
   **Captured** time, **Status**, **Duration**, **Alloc**, **Goroutines** and
   **Plugin**. Choose **Clear selection** to close the section.

![The Profiler page with /api/admin/auth/me selected: its GET row, then Recent GET requests with the captured time, status, duration, allocation, goroutines and plugin of each.](images/features-request-profiling-endpoint.png)

The section covers the oldest 100 requests to the path that the profiler
still holds. The line beside the path counts every request it
holds. With more than 100, the table counts those 100, and **Recent GET
requests** lists the last 20 of them, which can be hours old. **Reset**
starts the count over, for everyone who uses the profiler.

</div>
<div data-path="api">

Put the endpoint's path after `endpoint`, slashes included. `limit` says
how many requests to return:

```bash
curl "http://localhost:3001/api/admin/debug/profiler/endpoint/api/admin/auth/me?limit=2" \
  -H "Authorization: Bearer $TOKEN"
```

Read `methods`. Each method has its `stats`, in the same shape as step 2,
and its requests in `recent_entries`. `total_count` is every recorded
request to the path. This is the answer with the second request left out:

```json
{
  "endpoint": "/api/admin/auth/me",
  "limit": 2,
  "offset": 0,
  "total_count": 35,
  "methods": [
    {
      "method": "GET",
      "count": 2,
      "stats": {
        "endpoint": "/api/admin/auth/me",
        "method": "GET",
        "count": 2,
        "avg_duration_ns": 1639100.5,
        "p50_duration_ns": 1290386,
        "p95_duration_ns": 1290386,
        "p99_duration_ns": 1290386,
        "max_duration_ns": 1987815,
        "avg_alloc_bytes": 0,
        "total_alloc_bytes": 0,
        "last_seen": "2026-12-18T09:17:03.857950682Z"
      },
      "recent_entries": [
        {
          "plugin": "core",
          "endpoint": "/api/admin/auth/me",
          "method": "GET",
          "duration_ns": 1290386,
          "status_code": 200,
          "alloc_bytes": 0,
          "total_alloc": 0,
          "heap_alloc": 0,
          "heap_objects": 0,
          "num_gc": 0,
          "num_goroutine": 0,
          "captured_at": "2026-12-18T09:16:58.873081107Z"
        }
      ]
    }
  ]
}
```

`plugin` is the feature that served the request, and `core` means the instance
served it itself.

</div>
</div>

**4. See where the CPU time goes.** Do this while the slow traffic runs. On an
idle instance the profile holds no samples.

<div class="paths">
<div data-path="console">

1. Open the **Profiles** tab.
2. Under **Flamegraph**, type a path in **Endpoint**, such as
   `/api/admin/users`. The path only labels the result. The profile covers the
   whole process.
3. Set **Window** to `5`, the number of seconds to record, from 1 to 25.
4. Press **Capture**. The button waits for the window to end.
5. Read the graph that opens below. Its heading is the path you typed, and the
   line beside it says how many seconds of CPU it covers and when it was
   captured.

![The Profiles tab of the Profiler page, with the pprof export and Flamegraph cards and a CPU flame graph drawn below them.](images/request-profiling-flamegraph.png)

To open the profile on your own computer instead, set **CPU window** under
**pprof export** and press **CPU**. Your browser downloads
`profile.cpu.pb.gz` when the window ends.

</div>
<div data-path="api">

Record a CPU profile for five seconds and save it as `cpu.pb.gz`. The
request stays open for the whole time:

```bash
curl -X POST "http://localhost:3001/api/admin/debug/profiler/profile/cpu?duration_sec=5" \
  -H "Authorization: Bearer $TOKEN" -o cpu.pb.gz
```

List the functions that used the most CPU:

```bash
go tool pprof -top cpu.pb.gz
```

After the file name, build id and time, the list reads like this, busiest
function first:

```text
Type: cpu
Duration: 5s, Total samples = 370ms ( 7.40%)
Showing nodes accounting for 370ms, 100% of 370ms total
      flat  flat%   sum%        cum   cum%
      70ms 18.92% 18.92%       70ms 18.92%  internal/runtime/syscall/linux.Syscall6
      30ms  8.11% 27.03%       80ms 21.62%  regexp.(*Regexp).tryBacktrack
```

Use `-http=:8080` in place of `-top` for the browser view. `Total samples = 0`
means nothing ran during the window.

</div>
</div>

**5. Check the heap trend.**

<div class="paths">
<div data-path="console">

1. Open the **Memory** tab.
2. Read the badge beside **Memory**: **Steady**, or **Leak likely**. The line
   on the right counts the heap samples, which the tab calls snapshots.
3. Read **Heap in use**, **Heap objects**, **Allocated total**, **GC cycles**,
   **Goroutines** and **Heap slope**. Heap slope is how fast the heap grows,
   per second.
4. Read the line under the figures. It gives the time of the last sample. It
   also gives the reason for a likely leak, or says there is not enough data
   yet.

![The Memory tab of the Profiler page, with the Steady badge, the snapshot count, and the heap in use, heap objects, allocated total, GC cycles, goroutines and heap slope above the time of the last snapshot.](images/request-profiling-memory.png)

</div>
<div data-path="api">

Ask for the heap samples and the verdict:

```bash
curl http://localhost:3001/api/admin/debug/profiler/memory \
  -H "Authorization: Bearer $TOKEN"
```

Read `leak_likely`, `slope_bytes_per_sec` and `leak_reason`. `snapshots`
holds every sample, oldest first. This run had twelve, shown here with the
last one only:

```json
{
  "snapshots": [
    {
      "timestamp": "2026-12-18T09:22:28.058878073Z",
      "heap_alloc": 30896552,
      "heap_objects": 138412,
      "total_alloc": 253771248,
      "num_gc": 20,
      "num_goroutine": 111
    }
  ],
  "slope_bytes_per_sec": -12239.376223776224,
  "leak_likely": false
}
```

A negative slope means the heap shrank over the window. `leak_reason` is left
out when there is nothing to report.

</div>
</div>

## Read the overview

**Insight** > **Observability** opens on its **Overview** tab. An admin and a
super admin can open it. It shows whether the database connection pool is
healthy, and which routes are slowest. **Refresh** reads both again.

![The Overview tab of Observability: the Connection pool card marked Healthy, and the Latency rankings below it at Top 10.](images/features-request-profiling-overview.png)

### Connection pool

The instance checks its connection pool every 30 seconds, and the card shows
the last check. Each replica checks its own pool.

| Figure | What it shows |
|---|---|
| **Engine** | The database the instance runs on: `postgres`, `mysql` or `mssql`. |
| **Ping latency** | How long the database took to answer the check. |
| **Goroutines** | Every task running inside the process. A plain admin sees a dash. |
| **Open** | Connections open to the database, busy or idle. |
| **In use** | Connections running a query at the moment of the check. |
| **Idle** | Open connections waiting for work. |
| **Wait count** | Requests that waited for a free connection since the replica started. |

The badge beside **Connection pool** reads **Healthy** when every check
passed. It reads **Unhealthy** when one failed, and a **Pool errors** box
under the figures names each failure. The checks, with their defaults:

- The database answers. Otherwise the error starts with `ping failed`.
- It answers within 1 second (`POOL_HEALTH_MAX_LATENCY`).
- At least 1 connection is idle (`POOL_HEALTH_MIN_IDLE`).
- At most 90% of the open connections are in use (`POOL_HEALTH_MAX_UTIL`).

**Pool errors** can also show beside **Healthy**. It then reports churn:
more than 100 connections closed since the replica started, either because
too many sat idle or because they reached their age limit. The pool still
works, but its idle settings may be too tight.

To change a threshold or size the pool, see
[watching the pool](../scaling/index.md#watching-the-pool).

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability**. The **Overview** tab opens.
2. Read the badge beside **Connection pool**, then the figures under it.

</div>
<div data-path="api">

Ask for the last check. An admin can read it:

```bash
curl http://localhost:3001/api/admin/pool/health \
  -H "Authorization: Bearer $TOKEN"
```

Read `healthy`, and `errors` when it is present. Only a super admin's answer
carries `errors`. This is the start of a run's answer:

```json
{
  "engine": "postgres",
  "healthy": true,
  "latency_ms": 0.121,
  "open_connections": 3,
  "in_use": 1,
  "idle": 2,
  "max_open_connections": 25,
  "wait_count": 38,
  "wait_duration_ms": 74.058
}
```

`latency_ms` is the ping in milliseconds. The rest of the answer is
described under [watching the pool](../scaling/index.md#watching-the-pool).

</div>
</div>

### Latency rankings

**Latency rankings** lists the slowest routes by p95, with each route's ids
folded into one row. Only a super admin sees it. A plain admin reads **Your
role cannot open the latency rankings. Ask a super admin if you need it.** in
its place.

**Top 10**, **Top 20**, **Top 50** and **Top 100** set how many rows it
lists. It opens on **Top 20**. The choice is kept in the address, such as
`?top=50`, so a refresh or a shared link keeps it. The line under the
heading, such as **10 endpoints tracked**, counts the rows listed.

Each row shows **Method**, **Path**, **Count**, **Min**, **Avg**, **P50**,
**P95**, **P99** and **Max**. The **P95** badge is green at 10 ms or less,
amber from 100 ms and red from 1 second.

The ranking counts streams too, such as an event stream or a WebSocket. A
stream's time is how long its client stayed connected, so a stream can top
the list without being slow. The profiler leaves streams out. The same
ranking from the API is under
[rank the slowest endpoints](#rank-the-slowest-endpoints).

## Rank the slowest endpoints

- `GET /api/admin/debug/profiler/endpoints` lists every path and method with
  count, average, p50, p95, p99 and maximum duration, average and total
  allocation, and when it was last seen. `count` in the answer is the number
  of rows.
- `GET /api/admin/debug/profiler/slowest` gives the 20 with the highest p95.
- `GET /api/admin/debug/profiler/plugins` groups the requests by the feature
  that served each one, with count, average and maximum duration and total
  allocation. Requests the instance served itself are grouped as `core`.
- `GET /api/admin/debug/profiler/endpoint/{path}` gives one path with its
  requests. `{path}` is the request path as sent, slashes included, cut to its
  first 256 bytes. `limit` (default 100, at most 1000) and `offset` page
  through the path's requests, oldest first. `recent_entries` holds the last 20
  of that page for each method.

The latency ranking is a second view. It keeps its own samples and folds each
route's ids into one row, such as `/api/admin/webhooks/{id}`:

```bash
curl "http://localhost:3001/api/admin/debug/latency?top=10" \
  -H "Authorization: Bearer $TOKEN"
```

It ranks by p95 and reports `min_us`, `avg_us`, `p50_us`, `p95_us`, `p99_us`
and `max_us` in microseconds. `top` defaults to 20, at most 1000, and `total`
counts the rows returned. It tracks up to 200 routes with 500 samples each.
`tracker` in the answer says how full it is. This is that part of a run's
answer:

```json
{
  "tracker": {
    "tracked_endpoints": 71,
    "max_endpoints": 200,
    "samples_per_endpoint": 500,
    "total_requests": 346
  }
}
```

## See where the CPU time goes

`POST /api/admin/debug/profiler/profile/cpu?duration_sec=10` records for that
many seconds, from 1 to 25, default 5. A value outside that range is moved to
the nearest end. The request stays open for the whole time. One CPU profile or
flame graph runs at a time, and a second request waits for the first.

A flame graph comes back ready to view:

```bash
curl -X POST "http://localhost:3001/api/admin/debug/profiler/flamegraph/api/admin/users?duration_sec=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries the graph in `svg`, shortened here:

```json
{
  "endpoint": "/api/admin/users",
  "duration_sec": 5,
  "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"1200\" height=\"1000\">",
  "profile_type": "cpu",
  "captured_at": "2026-12-18T09:23:57.652711861Z"
}
```

Save `svg` to a file and open it in a browser. The path in the URL is a label
only: the graph covers everything the process did during the window. A window
with nothing running draws a graph that reads `No samples`.

## Check for a memory leak

The heap is sampled every 30 seconds, and a day of samples is kept.
`leak_likely` is `true` when two things hold over the last 60 samples, about
half an hour:

- The heap grows faster than 1 KiB per second.
- More than 70% of the samples are larger than the one before.

`leak_reason` explains a likely leak, or says there is not enough data yet.
The verdict needs five samples, about two minutes after a start or a reset.
The heap grows while a new instance warms up, so a likely leak in the first
half hour can be that warm-up. Look again once the instance has run for an
hour.

To see what holds the memory, download a heap profile:

```bash
curl -X POST http://localhost:3001/api/admin/debug/profiler/profile/heap \
  -H "Authorization: Bearer $TOKEN" -o heap.pb.gz
go tool pprof -top heap.pb.gz
```

`profile/allocs` gives every allocation since start, and `profile/goroutine`
every running goroutine with its stack.

:::danger
A heap or allocs profile holds raw process memory, which can include content,
credentials and personal data. Treat a downloaded profile like a database
dump. Every heap or allocs download, from the profiler or from the standard
pprof URLs below, is written to the server log with the caller's user id and
address. Set `PROFILER_NO_HEAP_EXPORT=true` in production to refuse them all.
:::

## Count goroutines

A goroutine is a task running inside the process. A count that only goes up is
a leak.

```bash
curl http://localhost:3001/api/admin/debug/goroutines \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "total": 3,
  "runtime_total": 115,
  "by_source": {
    "ai-transcript-sweeper": 1,
    "review-sla-check": 1,
    "runtime-follower": 1
  },
  "by_owner": {
    "ai": { "total": 1, "oldest": "6m33.729s" },
    "engine": { "total": 1, "oldest": "6m33.818s" },
    "review": { "total": 1, "oldest": "6m33.798s" }
  },
  "max_goroutines": 50000,
  "leak_threshold": "2m0s"
}
```

`runtime_total` counts every goroutine in the process. `total`, `by_source` and
`by_owner` count the background tasks the instance tracks, by name and by the
feature that started them, so a leak names its feature. `oldest` is how long
the oldest task of that feature has run. Only a super admin can read this. The
worker pool and the other concurrency views live under
[concurrency tuning](concurrency-tuning.md).

## Profile with the standard pprof tools

The standard Go profile URLs are served under `/api/admin/debug/pprof/` for a
super admin. The index there lists every profile:

```bash
curl http://localhost:3001/api/admin/debug/pprof/heap \
  -H "Authorization: Bearer $TOKEN" -o heap.pb.gz
curl "http://localhost:3001/api/admin/debug/pprof/profile?seconds=10" \
  -H "Authorization: Bearer $TOKEN" -o cpu.pb.gz
```

They give the same files as the profiler's exports, plus `block`, `mutex`,
`threadcreate`, `goroutineleak`, `trace`, `cmdline` and `symbol`.
`goroutineleak` lists goroutines stuck on a channel or lock that nothing else
can reach. Writing it runs one garbage collection.

`PROFILER_NO_HEAP_EXPORT` refuses `heap` and `allocs` here too, with the same
`403`, and each one served is logged. The other profiles take no setting, so
the super admin role is their only control.

## Tune garbage collection

`GET /api/admin/debug/gc-config` shows the settings in force. An admin can read
it:

```bash
curl http://localhost:3001/api/admin/debug/gc-config \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "gogc": 100, "memory_limit": 55415234560 }
```

`gogc` is the collector's target. `memory_limit` is the memory ceiling in
bytes, and `0` means no ceiling is set.

`GOGC` says how far the heap may grow before the next collection, as a
percentage of what survived the last one. The default, `100`, collects when
the heap doubles. A higher value uses more memory and less CPU, and a lower one
the reverse. A super admin can change it on the running process:

```bash
curl -X POST http://localhost:3001/api/admin/debug/gc-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"gogc": 200}'
```

```json
{ "previous_gogc": 100, "current_gogc": 200, "memory_limit": 55415234560 }
```

To go back, send the value from `previous_gogc`:

```bash
curl -X POST http://localhost:3001/api/admin/debug/gc-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"gogc": 100}'
```

```json
{ "previous_gogc": 200, "current_gogc": 100, "memory_limit": 55415234560 }
```

:::caution
The change applies to this replica until it restarts. Set the `GOGC`
environment variable to keep it. `gogc` is the only field the body takes.

Two values need a memory ceiling below the container's or the machine's
memory, and the engine refuses them with `422` without one:

- A negative value turns garbage collection off. The memory ceiling then is
  the only thing that starts a collection.
- A value above `1000` lets the heap grow past the machine.

For the memory ceiling the instance sizes itself against, see
[scale and tune](../scaling/index.md).
:::

## Settings

Set each profiler setting as an environment variable, or save it in the console
under **Settings > Configuration**. An environment variable wins over a saved
value. A saved value takes effect on the next request, with no restart.

| Variable | What it does | Default |
|---|---|---|
| `PROFILER_RING_SIZE` | How many recent requests are kept, from 1 to 100000. A value outside that range is ignored. A smaller size keeps the newest requests that fit. | `10000` |
| `PROFILER_CAPTURE_MEMSTATS` | Record allocations, heap and goroutine count for each request. This pauses the process for about 50 to 200 microseconds per request, so leave it off unless you are chasing memory. The allocation fields stay `0` while it is off. | `false` |
| `PROFILER_NO_HEAP_EXPORT` | Refuse every heap and allocs export, from the profiler and from `/api/admin/debug/pprof/`, with `403`. Recommended in production. | `false` |

The profiler runs on every install. If you set `LYEVE_PLUGINS` to choose which
features start, include `profiler` in it. The latency ranking, the goroutine
counts, garbage collection and the standard pprof URLs are always served. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

<details>
<summary>Profiler routes (super admin)</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/debug/profiler/endpoints` | Figures per path and method. |
| `GET` | `/api/admin/debug/profiler/endpoint/{path}` | One path with its requests, with `limit` and `offset`. |
| `GET` | `/api/admin/debug/profiler/plugins` | Figures per feature. |
| `GET` | `/api/admin/debug/profiler/slowest` | The 20 endpoints with the highest p95. |
| `GET` | `/api/admin/debug/profiler/memory` | Heap samples, growth rate and the leak verdict. |
| `POST` | `/api/admin/debug/profiler/profile/cpu` | Download a CPU profile. `duration_sec` from 1 to 25, default 5. |
| `POST` | `/api/admin/debug/profiler/profile/goroutine` | Download a goroutine profile. |
| `POST` | `/api/admin/debug/profiler/profile/heap` | Download a heap profile. |
| `POST` | `/api/admin/debug/profiler/profile/allocs` | Download an allocs profile. |
| `POST` | `/api/admin/debug/profiler/flamegraph/{path}` | Record CPU for `duration_sec` and return an SVG flame graph. |
| `POST` | `/api/admin/debug/profiler/reset` | Clear the recorded requests and heap samples. Answers `{"status":"reset"}`. |

</details>

<details>
<summary>Other debug routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/pool/health` | Admin | The last check of the database connection pool. |
| `GET` | `/api/admin/debug/latency` | Super admin | The slowest routes, with `top`. |
| `GET` | `/api/admin/debug/goroutines` | Super admin | Goroutine counts. |
| `GET` | `/api/admin/debug/gc-config` | Admin | Garbage collection settings. |
| `POST` | `/api/admin/debug/gc-config` | Super admin | Set `{"gogc": <n>}` on the running process. |
| `GET` | `/api/admin/debug/pprof/` | Super admin | The index of standard profiles. |
| `GET` | `/api/admin/debug/pprof/{heap,goroutine,goroutineleak,allocs,block,mutex,threadcreate,profile,trace,cmdline,symbol}` | Super admin | One standard profile. |
| `GET` | `/api/admin/debug/goroutines/{status,pool,parallel,async-hooks}` | Admin | See [concurrency tuning](concurrency-tuning.md). |
| `PUT` | `/api/admin/debug/goroutines/{pool,parallel,async-hooks}` | Super admin | See [concurrency tuning](concurrency-tuning.md). |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `reqparse: invalid integer for query parameter "<name>": <value>` | `duration_sec`, `limit` or `offset` is not a whole number. |
| `400` | `invalid JSON` | The garbage collection body is not JSON, or carries a field other than `gogc`. |
| `403` | `heap profile export is disabled` | `PROFILER_NO_HEAP_EXPORT` is on. |
| `404` | `no data for endpoint: <path>` | Nothing was recorded for that path since the last start or reset. |
| `422` | `gogc is required` | The garbage collection body has no `gogc`. |
| `422` | `gogc below zero turns the garbage collector off, which needs a memory limit below the container's or the machine's memory` | A negative `gogc` with no memory ceiling set. |
| `422` | `gogc above 1000 needs a memory limit below the container's or the machine's memory` | A `gogc` above `1000` with no memory ceiling set. |
| `500` | `flamegraph generation failed` | The profile could not be rendered. The server log has the cause. |

## Related

- [Slow query analysis](slow-query-analysis.md): when the time is spent in the
  database.
- [Concurrency tuning](concurrency-tuning.md): worker pools and their live
  views.
- [Metrics export](metrics-export.md): latency over time in your dashboards.
- [Scale and tune](../scaling/index.md): memory limits, the connection pool and
  more replicas.
