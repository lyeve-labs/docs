---
title: Slow query analysis
description: Find the requests that are slow because of the database and read their query plans. Get index suggestions on PostgreSQL, MySQL and SQL Server.
sidebar:
  order: 55
covers:
  console: ["/admin/observability/queries"]
  api: ["GET /api/admin/query-log", "GET /api/admin/query-log/analyze-mssql", "GET /api/admin/query-log/analyze-mysql", "GET /api/admin/query-log/analyze-pg", "POST /api/admin/audit-log/sinks/{id}/test"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `query-monitor` feature. See [pricing](https://lyeve.com/pricing/).

Slow query analysis times every request. When a request takes longer than the
threshold, LyEve records it. It then reads the statements that cost the
database the most and stores each one with its query plan. A query plan is
the database's description of how it runs a statement: which tables it reads,
in what order, and whether it uses an index. From the plans, LyEve suggests
indexes. Use it to find out why a content type or an endpoint got slow, and
what to index.

:::tip[Best for]
- **Finding out why a listing got slow.** Each slow request is stored with
  its method, path and time. The database's most expensive statements are
  stored beside it with their plans.
- **Deciding what to index.** On PostgreSQL and MySQL, a plan that reads a
  whole table comes with a ready `CREATE INDEX` statement.
- **Finding the heaviest statements on SQL Server.** The SQL Server analysis
  ranks cached queries by CPU time, reads, duration and executions. It also
  lists the indexes the server itself says are missing.
:::

:::note[Use something else when]
- The time is spent in the instance, not in the database.
  [Request profiling](request-profiling.md) ranks endpoints and records CPU
  profiles.
- You want query latency over time in your own dashboards.
  [Metrics export](metrics-export.md) sends the database pool metrics there.
:::

## How it works

- Timing a request adds no database work. The analysis runs after the answer
  is sent, so it never slows the request it records.
- LyEve does not intercept single queries. It times whole requests and
  analyzes them after the fact.
- A slow request makes two kinds of entry:
  - A **request entry** holds the method and path, the time the request
    took, and the caller `http`. It belongs to the tenant the request ran in.
  - A **statement entry** holds a statement's SQL, its time and its plan.
    On PostgreSQL and MySQL the time is the statement's average and the
    entry also holds a row count. On SQL Server the time is the statement's
    last run. A statement entry has no caller and belongs to no tenant.
- The statements are the three with the highest average time since the
  database's statistics were last reset. PostgreSQL ranks them by
  `mean_exec_time` in `pg_stat_statements`, and MySQL by `AVG_TIMER_WAIT` in
  `performance_schema`. They are the most expensive statements overall, not
  the ones the slow request ran. SQL Server stores the statement it ran most
  recently instead.
- Each statement is stored once. When LyEve reads it again, it updates the
  plan, time, row count and capture time of the entry already there.
- A plan is read with `EXPLAIN`, which plans a statement without running it.
  On PostgreSQL, `pg_stat_statements` replaces every value with a placeholder
  such as `$1`. LyEve plans such a statement as a generic plan in a read-only
  transaction, so nothing runs it.
- A server-sent event stream or a WebSocket is never recorded. It stays open
  as long as its client does, so its time measures the client.
  [Request profiling](request-profiling.md) leaves streams out of its timings
  too.
- Values are removed from stored SQL and plans. A string becomes `'?'` and a
  number becomes `?`, so no customer data or secret is kept.
- Deleting a tenant deletes its request entries. Statement entries belong to
  no tenant, so they stay until the retention period below ends.
- Every entry older than 30 days is deleted. LyEve checks once an hour, and
  `QUERY_MONITOR_RETENTION_DAYS` changes the period.

A content type's table is its name with a leading underscore, so the `post`
type is stored in `_post`. That is the table name you see in plans and
suggestions.

## Prepare the database

The database has to report its expensive statements. Without that, a slow
request is still recorded with its method, path and time, but no statement
and no plan are stored beside it.

| Database | What to do |
|---|---|
| PostgreSQL | Install `pg_stat_statements` with the steps below. |
| MySQL | Turn on `performance_schema`. MySQL 8 turns it on by default. |
| SQL Server | Nothing. |

To install `pg_stat_statements` on PostgreSQL:

1. Add `pg_stat_statements` to `shared_preload_libraries` in the PostgreSQL
   configuration.
2. Restart PostgreSQL.
3. In the database LyEve connects to, run
   `CREATE EXTENSION pg_stat_statements;`.
4. Restart LyEve. LyEve checks for the extension once after it starts, so
   until it restarts it keeps reporting that the extension is missing.

## In the console

Open **Insight > Observability > Slow queries**. Only a super admin sees the
page in the menu and can open it.

- **Sampled** counts every recorded entry.
- **Slowest on this page** and **Median on this page** read the entries
  listed below them.
- **Captured statements** lists each entry with its **Statement**, the time
  it **Took**, its **Rows**, its **Caller** and when it was **Captured**.
- **Analyze postgres**, **Analyze mysql** and **Analyze mssql** run the plan
  analysis when you press one. What they find appears under
  **Index suggestions**.

![The Slow queries page with the sampled count, the slowest and median times, the three Analyze buttons and the captured statements, each with the time it took.](images/slow-query-analysis.png)

In the picture every entry is a request entry. Its **Statement** is the
method and path, and its **Caller** is `http`. A statement entry shows its SQL
in **Statement**, a count in **Rows**, and no caller.

## Try it

For the console steps, sign in to LyEve Console as a super admin. For the API
steps, put a super admin token in `TOKEN`.
[Sign in](../getting-started/quickstart.md#3-sign-in) in the quickstart shows
how to get one.

**1. List the recorded slow requests.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Slow queries**.
2. Read **Captured statements**. The newest entries come first.
3. To find one entry, type part of its path or SQL in the box that reads
   **Statement, caller or tenant**.

The list narrows as you type.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/query-log?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the newest entries first. This run returned five entries,
and the first one reads:

```json
{
  "data": [
    {
      "id": "804a7271-ab68-49fa-9215-22db1f16de46",
      "tenant_id": "default",
      "query_hash": "3bf91302c54db140",
      "query_text": "POST /api/admin/audit-log/sinks/2508e1b9-9132-463c-8c7a-4a2407d6b2cc/test",
      "duration_ms": 1207.217,
      "caller_file": "http",
      "engine": "postgres",
      "captured_at": "2026-12-19T06:26:44.748383Z"
    }
  ],
  "limit": 5,
  "offset": 0,
  "total_count": 71
}
```

- `query_text` is the method and path of a request entry, or the SQL of a
  statement entry.
- `duration_ms` is the time in milliseconds.
- `caller_file` is `http` on a request entry and absent on a statement entry.
- `engine` is the database the instance runs.
- `total_count` counts every entry, not only this page.

A quiet instance answers an empty `data`.

</div>
</div>

**2. Read the plan analysis** on PostgreSQL or MySQL.

<div class="paths">
<div data-path="console">

1. Press **Analyze postgres** on PostgreSQL, or **Analyze mysql** on MySQL.
2. Read the table under **Index suggestions**. Each row lists its **Table**,
   **Columns**, **Why**, and the **DDL** statement that creates the index.
3. Press **Clear** to hide the result.

When no entry carries a plan, the panel says why instead. On a PostgreSQL
database without the extension, it reads "No plans were read. Plans come from
pg_stat_statements, and the extension is not installed in this database."

![The Slow queries page after Analyze postgres, with Clear beside the three Analyze buttons and the panel explaining why no plans were read.](images/slow-query-analysis-analyze.png)

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/query-log/analyze-pg?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

On MySQL, call `analyze-mysql` instead. This run used a PostgreSQL database
without `pg_stat_statements`, and the answer reads:

```json
{
  "engine": "postgres",
  "plans_read": 0,
  "no_plans_reason": "source_missing"
}
```

The answer also carries `entries`, the newest entries in the shape of step 1.
An entry with a plan also carries `analysis`, described in
[Read a plan and its suggestions](#read-a-plan-and-its-suggestions).
`plans_read` counts the entries that carry a plan. When it is `0`,
`no_plans_reason` says why:

| `no_plans_reason` | Meaning |
|---|---|
| `other_dialect` | The instance runs another database. |
| `capture_disabled` | `QUERY_MONITOR_DISABLE_PG_STAT_CAPTURE` is set. |
| `source_missing` | `pg_stat_statements` is not installed, or MySQL's `performance_schema` digest table is missing. |
| `source_unreadable` | Checking for the source failed. |
| `none_captured` | The source is there, and no recorded statement carries a plan yet. |

</div>
</div>

**3. Read SQL Server's own ranking.**

<div class="paths">
<div data-path="console">

1. Press **Analyze mssql**.
2. Read the indexes listed under **Index suggestions**. They come from SQL
   Server's own missing-index views.

The rankings by CPU time, reads, duration and executions are in the API
answer only. On an instance that runs another database, the panel reads "SQL
Server suggested no index."

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/query-log/analyze-mssql?top_n=10" \
  -H "Authorization: Bearer $TOKEN"
```

The answer has five lists and the time it was read. `top_cpu_time`,
`top_io_reads`, `top_duration` and `top_executions` rank the cached queries.
`missing_indexes` lists SQL Server's suggestions. On another database, every
list is empty, as in this run on PostgreSQL:

```json
{
  "top_cpu_time": [],
  "top_io_reads": [],
  "top_duration": [],
  "top_executions": [],
  "missing_indexes": [],
  "captured_at": "2026-12-19T06:41:06.273945112Z"
}
```

</div>
</div>

## Read a plan and its suggestions

This example is a statement entry from `analyze-pg`. It is one of the most
expensive statements on average when a slow content list was recorded. The
content list did not run it. `plan_text` is PostgreSQL's JSON plan, shortened
here:

```json
{
  "id": "aa2cf2f8-5185-4b61-8a0d-aacee020a44c",
  "query_hash": "3d6957c1be2d2e8f",
  "query_text": "SELECT id, title FROM _post WHERE updated_at >= current_date ORDER BY updated_at DESC",
  "plan_text": "[\n  {\n    \"Plan\": {\n      \"Node Type\": \"Gather Merge\", ...",
  "duration_ms": 1367.786,
  "rows_returned": 3159,
  "engine": "postgres",
  "captured_at": "2026-10-23T17:34:23.982351Z",
  "analysis": {
    "has_seq_scan": true,
    "rows_estimated": 836,
    "index_suggestions": [
      {
        "table": "_post",
        "columns": ["updated_at"],
        "reason": "Seq scan on _post with filter \"(updated_at >= CURRENT_DATE)\" (est. rows: 418)",
        "ddl": "CREATE INDEX CONCURRENTLY IF NOT EXISTS idx__post_updated_at ON _post (updated_at)"
      },
      {
        "table": "_post",
        "columns": ["updated_at"],
        "reason": "Sort on _post (updated_at DESC): index would eliminate sort step",
        "ddl": "CREATE INDEX CONCURRENTLY IF NOT EXISTS idx__post_updated_at ON _post (updated_at DESC)"
      }
    ]
  }
}
```

- `duration_ms` is the statement's average time in milliseconds.
- `rows_returned` is the total of rows the statement returned or changed
  since the statistics were reset. On MySQL it is the rows the statement examined.
- `has_seq_scan` means the database read the whole table.
- Each suggestion names the `table`, the `columns` and the `reason`. `ddl` is
  the statement that creates the index.

Here the first suggestion is the one to act on. The statement filters `_post`
on `updated_at`, and an index on that column lets the database read only the
recent rows. The second suggestion covers the sort on the same column. Both
carry the same index name, so create only one of them.

A suggestion for a sort names the table read below the sort. A sort over a
join, a subquery or an expression gets no suggestion.

:::caution
Review a suggested index before you create it. A suggestion reads one plan
and does not know your write load, and every index slows writes to its table.
:::

## Settings

| Variable | What it does | Default |
|---|---|---|
| `QUERY_MONITOR_SLOW_THRESHOLD` | A request that takes this long or longer is recorded. Write a duration with its unit, such as `250ms` or `1s`. | `100ms` |
| `QUERY_MONITOR_DISABLE_PG_STAT_CAPTURE` | Set `true` to stop reading `pg_stat_statements` on PostgreSQL. | `false` |
| `QUERY_MONITOR_RETENTION_DAYS` | Days an entry is kept. `0` keeps every entry. | `30` |

LyEve reads the threshold and the PostgreSQL switch when it starts, so
restart it after you change either one. A threshold without a unit, such as `250`, is ignored, and the default applies.

On PostgreSQL, `pg_stat_statements` covers every statement the database
server ran, for every tenant. LyEve stores those statements with no tenant,
and only a super admin can read them. Their text keeps table and column
names, with the values replaced. To keep even that out of the log, set
`QUERY_MONITOR_DISABLE_PG_STAT_CAPTURE=true`.

If you set `LYEVE_PLUGINS` to choose which features start, include
`query-monitor` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Troubleshooting

- **No statement is ever stored beside a request.** The database is not
  reporting its statements. Install `pg_stat_statements` on PostgreSQL or turn
  on `performance_schema` on MySQL, then restart LyEve.
- **The analysis says `source_missing` after you installed the extension.**
  LyEve checked before the extension was there. Restart LyEve.
- **Nothing is recorded.** No request has reached the threshold. Lower
  `QUERY_MONITOR_SLOW_THRESHOLD` while you investigate, and restart LyEve.

## Routes

All routes are read-only and need a super admin.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/query-log` | Recorded entries, newest first. `limit` (default 50, at most 500) and `offset`. `q` keeps the entries whose statement, caller or tenant contains it, without regard to case. A `q` over 200 characters answers `400`. |
| `GET` | `/api/admin/query-log/analyze-pg` | The newest entries, with plan analysis and index suggestions on the PostgreSQL ones. `limit` (default 20, at most 500). |
| `GET` | `/api/admin/query-log/analyze-mysql` | The same for MySQL. `limit` (default 20, at most 500). |
| `GET` | `/api/admin/query-log/analyze-mssql` | SQL Server's most expensive cached queries and missing indexes. `top_n` (default 20, at most 500). |

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `reqparse: invalid pagination parameter "limit": -1` | `limit`, `offset` or `top_n` is negative, or the list's `limit` or `offset` is not a number. |
| `400` | `reqparse: invalid integer for query parameter "top_n": abc` | An analyze route's `limit` or `top_n` is not a number. |
| `400` | `q is longer than 200 characters` | The search text is too long. |
| `402` | `payment_required` | The license no longer carries `query-monitor`. |
| `503` | `failed to load query log`, `failed to analyze queries`, `failed to analyze MySQL slow queries` or `failed to analyze MSSQL query store` | The database could not be read. |
| `503` | `no database connection available` | The instance has no database connection to read from. |

## Related

- [Request profiling](request-profiling.md): when the time is spent in the
  instance.
- [Scale and tune](../scaling/index.md): the connection pool and read
  replicas.
- [Metrics export](metrics-export.md): pool and latency metrics in your
  dashboards.
