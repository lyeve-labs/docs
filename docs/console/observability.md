---
title: Observability screens
description: Every control on the console's Observability, Profiler, Slow queries and Telemetry screens, what each one does and who can use it.
sidebar:
  order: 24
covers:
  console: ["/admin/observability", "/admin/observability/goroutines", "/admin/observability/log-tail", "/admin/observability/profiler", "/admin/observability/profiler/memory", "/admin/observability/profiler/capture", "/admin/observability/queries", "/admin/observability/telemetry", "/admin/observability/telemetry/export"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. Changing the goroutine engine and the runtime settings needs a license with the `goroutine-engine-pro` feature. **Slow queries** needs the `query-monitor` feature. A tenant's own metrics destination needs `multitenant-customization`. See [pricing](https://lyeve.com/pricing/).

These screens show how your instance is running. They cover the database
connection pool, the slowest routes, the engine's background workers and the
live log. They also hold the request profiler, slow SQL and the metrics the
engine records. They sit under **Insight** > **Observability**, and an admin
and a super admin both see that entry.

**Observability** opens on three tabs: **Overview**, **Goroutine engine** and
**Live log tail**. Below it in the menu are **Telemetry**, **Profiler** and
**Slow queries**. **Profiler** and **Slow queries** appear only for a super
admin. The other entries under **Observability** are described in
[Monitoring and errors](monitoring-and-errors.md) and
[Cache and requests](cache-and-requests.md).

## Who sees each screen

| Screen | Menu | Super admin | Admin |
|---|---|---|---|
| **Overview** | **Insight** > **Observability** | Every part | The pool card, with a dash for **Goroutines**. No latency ranking. |
| **Goroutine engine** | **Observability**, **Goroutine engine** tab | Every part. Changes need `goroutine-engine-pro`. | The worker pool, parallel engine and async hook readings. No changes, no tracker, no runtime settings. |
| **Live log tail** | **Observability**, **Live log tail** tab | Every tenant's lines | Their own tenant's lines |
| **Profiler** | **Observability** > **Profiler** | Every part | Cannot open it |
| **Slow queries** | **Observability** > **Slow queries** | Every part, with `query-monitor` | Cannot open it |
| **Telemetry**, **Metrics** tab | **Observability** > **Telemetry** | Every series the engine records | Their own tenant's series |
| **Telemetry**, **Export** tab | **Telemetry**, **Export** tab | The tenant destination and **Exporters** | The tenant destination only |

An admin who opens **Profiler** or **Slow queries** by its address sees **No
access** and **Only a super admin can open this page.**

## Overview

**Insight** > **Observability**. An admin or a super admin can open it.

![The Overview tab of Observability: the Connection pool card marked Healthy with its seven figures, and Latency rankings at Top 20.](images/console-observability-overview.png)

The **Connection pool** card shows the last health check of the database
pool. Its badge reads **Healthy** or **Unhealthy**. Seven figures follow:
**Engine**, **Ping latency**, **Goroutines**, **Open**, **In use**, **Idle**
and **Wait count**. A **Pool errors** box under them names each failed check.

**Latency rankings** lists the slowest routes by p95, one row per route. The
line beside the choice, such as **20 endpoints tracked**, counts the rows.
Each row shows **Method**, **Path**, **Count**, **Min**, **Avg**, **P50**,
**P95**, **P99** and **Max**. The **P95** badge is green at 10 ms or less,
gray up to 100 ms, amber from 100 ms and red from 1 second. An admin reads
**Your role cannot open the latency rankings. Ask a super admin if you need it.** in its place.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the pool and the ranking again. | Admin, super admin |
| **Overview**, **Goroutine engine**, **Live log tail** | Open each tab. Each tab has its own address. | Admin, super admin |
| **Top 10**, **Top 20**, **Top 50**, **Top 100** | Sets how many routes the ranking lists. It opens on **Top 20**, and the choice stays in the address as `?top=`. | Super admin |

To read each figure and each check, see
[Read the overview](../features/request-profiling.md#read-the-overview).

## Goroutine engine

**Insight** > **Observability**, then the **Goroutine engine** tab. An admin
or a super admin can open it. A **Beta** badge sits beside its heading.

![The Goroutine engine tab: the Tracker, Worker pool, Parallel engine and Async hooks cards, Goroutines by owner, and the Resize the pool, Parallel engine and Async hooks forms.](images/console-observability-goroutines.png)

The tab shows four cards:

- **Tracker**: **Tracked**, **Runtime**, **Ceiling** and **Leak threshold**.
  An admin reads **Could not load the tracker.** here.
- **Worker pool**: **Size**, **Active**, **Waiting**, **Completed**,
  **Failed**, **Dropped**, **Avg latency** and **Task timeout**.
- **Parallel engine**: **Max concurrent** and **Timeout**.
- **Async hooks**: **Enabled**, **Workers**, **Queue size**, **Timeout**,
  **Queued**, **Running**, **Overflow** and **Dropped**.

**Goroutines by owner** lists each feature's live tasks under **Owner**, with
**Goroutines** and the age of the **Oldest**. An admin sees it empty.

Three forms follow, each with its own **Apply**. They open on the values in
force. After a save the form reads **Applied.** and **The change applies to
every replica and stays after a restart.** The forms are turned off for an
admin, who reads **Only a super admin can change these.** Without the
license, the tab reads **Your license does not include tuning the goroutine
engine. You can still see the readings above.**

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads every figure on the tab again. | Admin, super admin |
| **Pool size** | Workers that run at the same time, 1 to 4096. | Super admin with `goroutine-engine-pro` |
| **Apply** (**Resize the pool**) | Saves the pool size. | Super admin with `goroutine-engine-pro` |
| **Max concurrent** | Items the parallel engine runs at the same time, 1 to 1024. | Super admin with `goroutine-engine-pro` |
| **Timeout** (**Parallel engine**) | How long one item may run, such as `30s`, up to `1h`. | Super admin with `goroutine-engine-pro` |
| **Apply** (**Parallel engine**) | Saves both parallel engine fields. | Super admin with `goroutine-engine-pro` |
| **Workers** | Workers that run async hooks, 1 to 1024. | Super admin with `goroutine-engine-pro` |
| **Queue size** | Hooks that may wait for a worker, 1 to 65536. When it is full, the next hook runs inside the request. | Super admin with `goroutine-engine-pro` |
| **Timeout** (**Async hooks**) | How long one hook may run, such as `5s`, up to `10m`. | Super admin with `goroutine-engine-pro` |
| **Run hooks asynchronously** | When checked, hooks run in the background. When clear, each hook runs inside the request that fired it. | Super admin with `goroutine-engine-pro` |
| **Apply** (**Async hooks**) | Saves the four async hook fields. | Super admin with `goroutine-engine-pro` |

To change a value and check it, see
[Change a setting](../features/concurrency-tuning.md#change-a-setting).

### Runtime and scaling

The lower half of the tab sets how the engine uses its CPU, memory and
database. Only a super admin sees it. An admin reads **Only a super admin can
see the runtime settings.**

- **Recommendations** shows warnings, and a form when the engine cannot
  count the replicas or the database cores.
- **CPU threads**, **Soft memory limit**, **GC target** and **Database pool**
  each show the value **In force** and where it comes from, such as **This
  machine** or **Default**. A **Recommended** line follows each one.
- **Applied when the engine starts** shows **Replica database pool**,
  **Backpressure** and **Connection pooler**. They change only at a restart.
- **Machine and database** shows what the engine read about its host and
  its database, such as **Host cores** and **Database connection limit**.

A field set by an environment variable or the configuration file is locked.
A line under it names the variable or key and says where to change it.

| Control | What it does | Who can use it |
|---|---|---|
| **Replicas** | The replica count the recommendations assume. Shown only when the engine cannot count them. | Super admin |
| **Database cores** | The database cores the recommendations assume. Shown only when the database does not report them. | Super admin |
| **Recalculate** | Reads the recommendations again with the two values. | Super admin with `goroutine-engine-pro` |
| **Start from**: **In force**, **One server**, **Replicas** | Fills the fields from the values in force or a preset. Nothing changes until you save. | Super admin with `goroutine-engine-pro` |
| **CPU threads**: **Automatic**, **Fixed** | **Automatic** follows the CPU limit of the container or machine. **Fixed** opens **Threads**. | Super admin with `goroutine-engine-pro` |
| **Threads** | The thread count when **Fixed** is chosen. | Super admin with `goroutine-engine-pro` |
| **Soft memory limit**: **Automatic**, **Share**, **Fixed**, **None** | **Automatic** uses 85% of the memory limit. **Share** opens **Share of limit (%)**, and **Fixed** opens **Size (MB)**. | Super admin with `goroutine-engine-pro` |
| **Share of limit (%)** | The limit as a share of the memory limit, 50 to 95. | Super admin with `goroutine-engine-pro` |
| **Size (MB)** | The limit in megabytes. | Super admin with `goroutine-engine-pro` |
| **Target (%)** | The garbage collection target. 100 is the default, and -1 turns collection off. | Super admin with `goroutine-engine-pro` |
| **Connections per replica** | The database pool on each replica, 5 to 10,000. | Super admin with `goroutine-engine-pro` |
| **Save settings** | Saves only the fields you changed. The page reads **Settings saved.** | Super admin with `goroutine-engine-pro` |

To pick values and save them, see
[Runtime settings](../features/runtime-settings.md#try-it).

## Live log tail

**Insight** > **Observability**, then the **Live log tail** tab. An admin or
a super admin can open it. An admin sees only their own tenant's lines.

![The Live log tail tab, Connected at INFO, with WARN lines the firewall wrote for blocked requests.](images/console-observability-log-tail.png)

The badge beside the heading says where the stream stands:

- **Connected**: lines arrive as the engine writes them.
- **Connecting**: the stream dropped, and the browser is opening it again.
- **Refused**: the engine refused the stream. A **Could not connect to the
  live log tail** box shows **Try again**.
- **Not running**: logging is not running on this engine.

The tab shows only lines written while it is open. It keeps the newest 200,
with the newest at the bottom. The list follows new lines until you scroll up,
and follows them again once you scroll back down. Each row shows **Time**,
**Level**, **Message** and **Source**. **Source** names the tenant and the
feature that wrote the line. Until a line arrives, the tab reads **Waiting for
log entries**.

| Control | What it does | Who can use it |
|---|---|---|
| **Keyword** | Keeps lines that contain the word. It applies when you press Enter or stop typing. | Admin, super admin |
| **DEBUG**, **INFO**, **WARN**, **ERROR** | Sets the lowest level shown. It opens on **INFO**. A change empties the list and opens the stream again. | Admin, super admin |
| **Pause** | Holds the list still. Lines that arrive wait. Press it again and they join the list. | Admin, super admin |
| **Clear** | Empties the list on screen. The log itself is not changed. | Admin, super admin |
| **Try again** | Opens the stream again after a refusal. | Admin, super admin |

To search older lines or follow the log from the API, see
[Watch the live log](../features/logs.md#watch-the-live-log).

## Profiler

**Insight** > **Observability** > **Profiler**. Only a super admin can open
it, because the profiler samples every tenant's requests. It has three tabs:
**Timings**, **Memory** and **Profiles**. **Observability**, above the title,
goes back to the overview.

### Timings

![The Timings tab of the Profiler: Slowest endpoints, then /api/admin/auth/me selected with its Recent GET requests table, Clear selection, and Reset at the top.](images/console-observability-profiler.png)

- **Slowest endpoints** lists the 20 slowest paths by p95, with how many
  paths were sampled. A path keeps its ids, so the same route called with
  two ids takes two rows. Each row shows **Method**, **Path**, **Count**,
  **Avg**, **P50**, **P95**, **P99**, **Max** and **Avg alloc**.
- Choose a path to open its detail below the list. The detail shows a row for
  each method and a table of its recent requests, such as **Recent GET
  requests**. Each request shows **Captured**, **Status**, **Duration**,
  **Alloc**, **Goroutines** and **Plugin**.
- **By plugin** sums the timings of each feature: **Count**, **Avg**, **Max**
  and **Allocated**.

The **P95** badge uses the same colors as the overview.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads every table again. | Super admin |
| **Reset** | Asks **Reset the profiler?**, then deletes the sampled requests and memory snapshots and takes a new snapshot. It cannot be undone. The page reads **Profiler reset.** | Super admin |
| A path in **Slowest endpoints** | Opens that route's detail. The choice stays in the address as `?endpoint=`. | Super admin |
| **Clear selection** | Closes the detail. | Super admin |

To read the ranking from the API, see
[Rank the slowest endpoints](../features/request-profiling.md#rank-the-slowest-endpoints).

### Memory

The **Memory** tab shows heap snapshots over time. A badge reads **Steady**
or **Leak likely**, beside the number of snapshots. Six figures follow:
**Heap in use**, **Heap objects**, **Allocated total**, **GC cycles**,
**Goroutines** and **Heap slope**. A line under them gives the time of the
last snapshot, and the reason when a leak is likely.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the snapshots again. | Super admin |
| **Reset** | The same reset as on **Timings**. | Super admin |

To judge a leak, see
[Check for a memory leak](../features/request-profiling.md#check-for-a-memory-leak).

### Profiles

The **Profiles** tab reads nothing until you ask. It has two cards:
**pprof export** and **Flamegraph**. A heap or allocations profile contains
raw process memory, so each export is logged, and the engine can refuse it.

| Control | What it does | Who can use it |
|---|---|---|
| **CPU window** | Seconds the CPU profile samples, 1 to 25. It starts at 5. | Super admin |
| **CPU** | Downloads a gzipped CPU profile after the window ends. | Super admin |
| **Goroutines** | Downloads a goroutine profile. | Super admin |
| **Heap** | Downloads a heap profile. | Super admin |
| **Allocations** | Downloads an allocations profile. | Super admin |
| **Endpoint** | A label for the flamegraph, such as `/api/v1/content`. It does not limit what is sampled. | Super admin |
| **Window** | Seconds the flamegraph samples, 1 to 25. It starts at 5. | Super admin |
| **Capture** | Samples the CPU for the window and draws the flamegraph below the cards. | Super admin |

The flamegraph covers every task in the process, not only the endpoint you
named. To read it, see
[See where the CPU time goes](../features/request-profiling.md#see-where-the-cpu-time-goes).
To open a download, see
[Profile with the standard pprof tools](../features/request-profiling.md#profile-with-the-standard-pprof-tools).

## Slow queries

**Insight** > **Observability** > **Slow queries**. Only a super admin can
open it, because a captured statement carries the text of a tenant's query.
It needs the `query-monitor` feature.

The page opens with three figures: **Sampled**, **Slowest on this page** and
**Median on this page**. Two sections follow:

- **Index suggestions** lists what the plan analysis found, with **Table**,
  **Columns**, **Why** and **DDL**. When it finds nothing, a line says why,
  such as **No plans were read, because the database is not MySQL.**
- **Captured statements** lists 50 entries a page, with **Statement**,
  **Took**, **Rows**, **Caller** and **Captured**. **Took** is amber from
  250 ms and red from 1 second. A badge under a statement can name what its
  plan does: **sequential scan**, **nested loop** or **hash join**.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the page again. | Super admin |
| **Analyze postgres**, **Analyze mysql**, **Analyze mssql** | Runs the plan analysis for that database and fills **Index suggestions**. Choose the one your database uses. | Super admin with `query-monitor` |
| **Clear** | Hides the analysis. | Super admin |
| **Search captured statements** | Keeps entries whose statement, caller or tenant matches. The search stays in the address. | Super admin |
| **Clear search** | Removes the search when nothing matches. | Super admin |
| The page numbers | Page through the entries. | Super admin |
| **Try again** | Reads the page again after the log could not be read. | Super admin |

To get plans and suggestions, see
[Prepare the database](../features/slow-query-analysis.md#prepare-the-database)
and [Read a plan and its suggestions](../features/slow-query-analysis.md#read-a-plan-and-its-suggestions).

## Telemetry

**Insight** > **Observability** > **Telemetry**. An admin or a super admin
can open it. It has two tabs: **Metrics** and **Export**. A **Beta** badge
sits above the list.

### Metrics

![The Metrics tab of Telemetry, filtered to the lyeve_requests_total family, with the Type select at Every type.](images/console-observability-telemetry.png)

The tab lists each metric family the engine records. A super admin sees the
process, the pool, every tenant's request series and the telemetry metrics.
An admin sees only series labeled with their tenant. Each family shows its
name, its type, its help text and a table of **Series** and **Value**. A
family longer than 12 rows is folded.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the metrics again. | Admin, super admin |
| **Filter families** | Keeps families whose name, help text or label values match, as you type. | Admin, super admin |
| **Type** | Keeps one type: **Every type**, **Counters**, **Gauges**, **Histograms** or **Summaries**. | Admin, super admin |
| **Show all** _N_, **Show fewer** | Unfolds or folds a family's rows. | Admin, super admin |

To scrape the same metrics, see [Metrics export](../features/metrics-export.md#try-it).

### Export

The **Export** tab has two sections.

**Tenant destination** pushes this tenant's series to a collector of your
own, beside the engine's exporters. After a push, it shows **Healthy** or
**Failing**, the last push, and how many pushes worked and failed. Without
the license, the fields are turned off. A saved destination keeps receiving
metrics, and you can still delete it.

**Exporters** lists the engine's exporters with **Exporter**, **State**,
**Last export**, **Exports**, **Failures** and **Last error**. Only a super
admin sees this section. Exporters are set in the engine's settings and
start at a restart. With none set, it reads **No exporters configured**.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads both sections again. | Admin, super admin |
| **Protocol**: **OTLP**, **Pushgateway** | Chooses how the series are sent. | Admin, super admin with `multitenant-customization` |
| **URL** | The collector's http or https address. Credentials go in a header, never in the URL. | Admin, super admin with `multitenant-customization` |
| **Headers**: **Keep the stored headers**, **Replace them** | Keeps the stored headers, or replaces them on save. Shown once headers are stored. A new host needs new headers. | Admin, super admin with `multitenant-customization` |
| **Add header** | Adds a **Header** and **Value** row. | Admin, super admin with `multitenant-customization` |
| **Header** | A header name, such as `Authorization`. | Admin, super admin with `multitenant-customization` |
| **Value** | The header's value. It is never shown again. | Admin, super admin with `multitenant-customization` |
| **Remove header** | The trash button on a row removes that header. | Admin, super admin with `multitenant-customization` |
| **Save** | Saves the destination. A message reads **Destination saved.** | Admin, super admin with `multitenant-customization` |
| **Delete destination** | Shown once a destination is saved. Asks **Delete the destination** with its URL, then stops the pushes and deletes the stored headers. | Admin, super admin |
| The export button on an exporter's row | Runs one export now. A second press within five seconds is refused. | Super admin |

To set a destination, see
[Send a tenant its own metrics](../features/metrics-export.md#send-a-tenant-its-own-metrics).
To set up an exporter and read its health, see
[Choose a backend](../features/metrics-export.md#choose-a-backend) and
[Check exporter health](../features/metrics-export.md#check-exporter-health).

## Where each task is walked

| Task | Page |
|---|---|
| Read the pool health and the latency ranking | [Request profiling](../features/request-profiling.md#read-the-overview) |
| Resize the worker pool, the parallel engine or async hooks | [Concurrency tuning](../features/concurrency-tuning.md#change-a-setting) |
| Set CPU threads, the memory limit, the GC target and the database pool | [Runtime settings](../features/runtime-settings.md#try-it) |
| Follow the log live | [Logs](../features/logs.md#watch-the-live-log) |
| Find a slow route and its recent requests | [Request profiling](../features/request-profiling.md#rank-the-slowest-endpoints) |
| Capture a flamegraph or download a profile | [Request profiling](../features/request-profiling.md#see-where-the-cpu-time-goes) |
| Check for a memory leak | [Request profiling](../features/request-profiling.md#check-for-a-memory-leak) |
| Find slow SQL and get index suggestions | [Slow query analysis](../features/slow-query-analysis.md#try-it) |
| Send metrics to a collector | [Metrics export](../features/metrics-export.md#send-a-tenant-its-own-metrics) |
