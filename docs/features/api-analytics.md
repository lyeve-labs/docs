---
title: API analytics
description: See request volume, error rates and latency for your API by endpoint, tenant, method and client. Spot the hours that stand out.
sidebar:
  order: 4
covers:
  console: ["/admin/analytics"]
  api:
    - "GET /api/admin/apianalytics/config"
    - "GET /api/admin/apianalytics/metrics/agents"
    - "GET /api/admin/apianalytics/metrics/anomalies"
    - "GET /api/admin/apianalytics/metrics/endpoints"
    - "GET /api/admin/apianalytics/metrics/methods"
    - "GET /api/admin/apianalytics/metrics/summary"
    - "GET /api/admin/apianalytics/metrics/tenants"
    - "GET /api/admin/apianalytics/metrics/trend"
    - "PUT /api/admin/apianalytics/config"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `apianalytics` feature. See [pricing](https://lyeve.com/pricing/).

API analytics counts every request to the Content API and the Admin API. It
rolls the numbers up by hour. You can read totals and break them down by
endpoint, tenant, method or client. You can chart them hour by hour, and list
the hours that stand out from the rest.

:::tip[Best for]
- **Finding your busiest and most failing endpoints.** The endpoint breakdown
  ranks paths by request count, with each one's error rate and latency.
- **Seeing which clients call you.** The client breakdown groups requests by
  user agent family, such as `Chrome` or `curl`.
- **Comparing tenants.** A super admin sees request volume and errors per
  tenant.
- **Spotting an unusual hour.** The anomaly list flags hours whose request
  count, error rate or p95 latency sits well away from the average.
:::

:::note[Use something else when]
- You want these numbers in your own Grafana or Datadog.
  [Metrics export](metrics-export.md) sends request counts and latency there,
  and is free.
- You want the slowest routes right now, with a profile of where the time
  goes. [Request profiling](request-profiling.md) does that.
- You want daily active users and new users per tenant.
  [Analytics](analytics.md) computes those, and is free.
:::

## How it works

LyEve holds each request in memory, then writes the counts to the database
every 60 seconds by default. The numbers can lag by that much.

The numbers use these terms:

- **Error rate** is the share of requests that answered a 4xx or 5xx status.
  `0.07` means 7 percent.
- **p50, p95 and p99 latency** are percentiles. A p95 of 142 ms means 95 of
  every 100 requests in that hour finished within 142 ms.
- **Size** is the size of the request body the client sent, in bytes.

LyEve groups paths before it counts them. So `/api/v1/content/post/42` and
`/api/v1/content/post/43` both count as `/api/v1/content/post/{id}`:

| A path segment that is | Counts as |
|---|---|
| A UUID, with or without dashes | `{uuid}` |
| A ULID (26 characters) | `{ulid}` |
| A number | `{id}` |
| A hex digest of 8 to 64 characters | `{hash}` |
| 16 or more letters, digits, dashes or underscores | `{token}` |

The last rule also catches long readable words. So
`/api/admin/synthetic-monitoring/probes` counts as `/api/admin/{token}/probes`.

A tenant admin always sees their own tenant. A `tenant_id` they pass is
ignored. A super admin sees every tenant, or one tenant when they pass
`tenant_id`.

## In the console

Open **Insight > API analytics** in LyEve Console. The page always covers the
last 24 hours.

- The top row gives **Total requests**, **Server errors** (5xx), **Client
  errors** (4xx) and the **P50 latency**, **P95 latency** and **P99
  latency**.
- **Responses** splits the requests into 2xx, 4xx and 5xx.
- **Where the errors are** appears when any of the twenty busiest paths
  returned errors. It names up to three of them, the ones with the most error
  responses. So a busy path with a low rate can rank above a quiet path with a
  high one.
- **Top endpoints** ranks the twenty busiest paths.
- **HTTP methods**, **Top user agents** and **Anomalies** follow.

![The API analytics page for the last 24 hours, with the request total, the error rates and the latency percentiles at the top, the responses split by status class, three paths under Where the errors are, and the top endpoints ranked by request count.](images/api-analytics.png)

The console has no filters and no range picker. The breakdown by tenant, the
hourly trend, a chosen range or filter, and the settings are read and changed
through the API.

## Try it

You need a license with `apianalytics`. For the console steps, sign in to
LyEve Console as an admin. For the API steps, put an admin token in the
`TOKEN` variable. [Sign in](../getting-started/quickstart.md#3-sign-in) in the
quickstart shows how to get one.

**1. Read the totals for the last 24 hours.**

<div class="paths">
<div data-path="console">

1. Open **Insight > API analytics**.
2. Read the top row: **Total requests**, **Server errors**, **Client
   errors**, **P50 latency**, **P95 latency** and **P99 latency**.
3. Read **Responses**. It shows the count of 2xx, 4xx and 5xx answers. Its
   right side shows how many endpoints were served and the highest p99, such
   as **504 endpoints served, max P99 1m 38s**.

</div>
<div data-path="api">

Call the summary route:

```bash
curl http://localhost:3001/api/admin/apianalytics/metrics/summary \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "from": "2026-12-18T07:32:36Z",
  "to": "",
  "total_requests": 11250,
  "total_2xx": 10438,
  "total_4xx": 809,
  "total_5xx": 3,
  "error_rate": 0.07217777777777777,
  "avg_latency_p50_ms": 100.516812735849,
  "avg_latency_p95_ms": 142.05961226415096,
  "avg_latency_p99_ms": 145.58769416037734,
  "max_latency_p99_ms": 98171.33623,
  "avg_request_size_bytes": 618.0739555555556,
  "max_request_size_bytes": 4300000,
  "unique_endpoints": 504,
  "unique_tenants": 2,
  "unique_methods": 6,
  "unique_user_agents": 4
}
```

- `from` is the start the query used. With no `from`, it is 24 hours ago.
- `to` stays empty when you did not set one, which means now.
- LyEve keeps one percentile per hour for each tenant, path, method and client. The
  `avg_latency_` fields average those, each counted once whatever its traffic.
  `max_latency_p99_ms` is the highest of them in the range.
- The `unique_` fields count the distinct endpoints, tenants, methods and
  client families in the range.

</div>
</div>

**2. Rank the endpoints.**

<div class="paths">
<div data-path="console">

1. Scroll to **Top endpoints**. It lists the twenty busiest paths.
2. Read each row's **Requests**, **Error rate**, **P95**, **Max P99** and
   **Avg size**.
3. Read **Where the errors are**, above the table, for the paths to open
   first.

</div>
<div data-path="api">

Ask for the three busiest paths:

```bash
curl "http://localhost:3001/api/admin/apianalytics/metrics/endpoints?limit=3" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "items": [
    { "key": "/api/admin/setup", "request_count": 3210, "error_rate": 0.0006230529595015577, "avg_latency_p95_ms": 3.1792833333333337, "max_latency_p99_ms": 6.831620000000001, "request_size_avg_bytes": 0.0012461059190031153 },
    { "key": "/api/admin/users", "request_count": 658, "error_rate": 0.016717325227963525, "avg_latency_p95_ms": 16.08726, "max_latency_p99_ms": 49.59108, "request_size_avg_bytes": 1.7583586626139818 },
    { "key": "/api/admin/auth/me", "request_count": 555, "error_rate": 0.016216216216216217, "avg_latency_p95_ms": 1.612538888888889, "max_latency_p99_ms": 2.60321, "request_size_avg_bytes": 0 }
  ],
  "total": 3
}
```

`key` is the grouped path. `total` is the number of rows in `items`, not the
number of paths that exist.

</div>
</div>

**3. Chart the hours.** The hourly trend is read through the API only. This
call asks for the last three hours that had traffic:

```bash
curl "http://localhost:3001/api/admin/apianalytics/metrics/trend?limit=3" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "points": [
    { "hour": "2026-12-19T05:00:00Z", "request_count": 87, "error_rate": 0, "avg_latency_p95_ms": 3.8413749999999998, "max_latency_p99_ms": 6.62275 },
    { "hour": "2026-12-19T06:00:00Z", "request_count": 3818, "error_rate": 0.09559979046621268, "avg_latency_p95_ms": 10.376464122137417, "max_latency_p99_ms": 1207.203 },
    { "hour": "2026-12-19T07:00:00Z", "request_count": 777, "error_rate": 0.17117117117117117, "avg_latency_p95_ms": 5.435077358490566, "max_latency_p99_ms": 60.966 }
  ]
}
```

The points run from oldest to newest. An hour with no requests has no point.

**4. List the hours that stand out.**

<div class="paths">
<div data-path="console">

1. Scroll to **Anomalies**. Its heading shows the window and the threshold,
   such as **window 24h, z threshold 2.5**.
2. Read each row's **Hour**, **Metric**, **Severity**, **Actual**,
   **Expected** and **Z-score**.

An even day shows **No anomalies detected** instead of the table.

</div>
<div data-path="api">

Call the anomalies route:

```bash
curl http://localhost:3001/api/admin/apianalytics/metrics/anomalies \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "anomalies": [
    { "hour": "2026-12-19T06:00:00Z", "metric_name": "request_count", "actual_value": 3818, "expected_avg": 750, "z_score": 2.82, "severity": "low" },
    { "hour": "2026-12-19T07:00:00Z", "metric_name": "error_rate", "actual_value": 0.17117117117117117, "expected_avg": 0.028384500706339924, "z_score": 2.87, "severity": "low" },
    { "hour": "2026-12-18T08:00:00Z", "metric_name": "latency_p95_ms", "actual_value": 733.8690307453413, "expected_avg": 58.94017366866823, "z_score": 3.715, "severity": "low" }
  ],
  "window_hours": 24,
  "z_threshold": 2.5
}
```

- `metric_name` is `request_count`, `error_rate` or `latency_p95_ms`.
- `actual_value` is that hour's value, and `expected_avg` is the average over
  the window.
- `window_hours` and `z_threshold` echo the settings the check used.

An even day answers `{"anomalies": [], "window_hours": 24, "z_threshold": 2.5}`.

</div>
</div>

## Filter what you read

Every `metrics` route takes these query parameters. The console has no
filters, so this is API only.

| Parameter | Meaning | Default |
|---|---|---|
| `from` | Start of the range, RFC 3339, inclusive. | 24 hours ago |
| `to` | End of the range, RFC 3339, inclusive. | now |
| `endpoint` | Only this grouped path, such as `/api/admin/users`. | all |
| `method` | Only this HTTP method, in capitals, such as `GET`. | all |
| `user_agent_family` | Only this client family: `Chrome`, `Firefox`, `Safari`, `Edge`, `curl`, `python-requests`, `Go-http-client`, `Postman`, `other`, or `unknown` for no user agent. | all |
| `tenant_id` | Only this tenant, by its slug, such as `default`. Super admin only. | all, or your own |
| `limit` | Rows in a breakdown, or hours in the trend, 1 to 500. Any other value uses the default. | `30` |

Microsoft Edge sends a user agent that also names Chrome, so its requests
count as `Chrome`.

## How an hour is flagged

The anomaly check reads the most recent hours that had traffic, up to
`anomaly_window_hours` of them, inside the range you read. With no `from`,
that range is the last 24 hours. It needs at least four such hours, and
answers an empty list with fewer.

For each of request count, error rate and p95 latency, it compares every hour
with the average of those hours. The distance is measured in standard
deviations, which is the `z_score`. An hour is flagged when its `z_score` is
at least `anomaly_z_threshold`. Severity is:

| Severity | `z_score` |
|---|---|
| `low` | From the threshold |
| `medium` | From 1.5 times the threshold |
| `high` | From twice the threshold |

## Change how it records

The settings are changed through the API only, and only by a super admin.

1. Read the current settings with `GET /api/admin/apianalytics/config`.
2. Send the fields to change with `PUT` to the same path. Fields you leave out
   keep their value.

```bash
curl -X PUT http://localhost:3001/api/admin/apianalytics/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"retention_days": 30, "anomaly_z_threshold": 3}'
```

Both routes answer every setting:

```json
{"config":{"retention_days":30,"anomaly_window_hours":24,"anomaly_z_threshold":3,"aggregation_enabled":true,"metrics_buffer_size":10000,"flush_interval_seconds":60,"max_distinct_endpoints":10000}}
```

| Setting | Meaning | Default | Allowed |
|---|---|---|---|
| `retention_days` | Hourly rows older than this are deleted once a day. | `90` | 1 or more |
| `anomaly_window_hours` | The most hours the anomaly check reads. | `24` | 4 or more |
| `anomaly_z_threshold` | Standard deviations that flag an hour. | `2.5` | above 0 |
| `aggregation_enabled` | Saved, but this release records requests whatever it holds. | `true` | `true` or `false` |
| `metrics_buffer_size` | Requests held in memory between writes. | `10000` | 100 to 1,000,000 |
| `flush_interval_seconds` | Seconds between writes to the database. | `60` | 5 or more |
| `max_distinct_endpoints` | Distinct paths counted in one write. Past it, new paths count as `__overflow__`. | `10000` | 100 to 100,000 |

A new `flush_interval_seconds` takes effect at once. A new `metrics_buffer_size`
takes effect when the engine next starts.

## Settings

There are no environment variables. The settings above are saved in the
database. If you set `LYEVE_PLUGINS` to choose which features start, include
`apianalytics` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

Without a license that includes `apianalytics`, the routes are not served and
answer `404`. If the license lapses while the instance runs, they answer `402`:

```json
{"error": "payment_required", "plugin": "apianalytics", "feature": "feature:apianalytics", "upgrade_url": ""}
```

## Routes

All routes are on the Admin API and need an admin.

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/admin/apianalytics/metrics/summary` | Totals, error rate, latency percentiles and distinct counts. |
| `GET` | `/api/admin/apianalytics/metrics/endpoints` | Breakdown by endpoint. |
| `GET` | `/api/admin/apianalytics/metrics/tenants` | Breakdown by tenant. |
| `GET` | `/api/admin/apianalytics/metrics/methods` | Breakdown by method. |
| `GET` | `/api/admin/apianalytics/metrics/agents` | Breakdown by client family. |
| `GET` | `/api/admin/apianalytics/metrics/trend` | One point per hour that had traffic. |
| `GET` | `/api/admin/apianalytics/metrics/anomalies` | Hours that stand out. |
| `GET` | `/api/admin/apianalytics/config` | Current settings. Super admin. |
| `PUT` | `/api/admin/apianalytics/config` | Change some or all settings. Super admin. |

The four breakdowns answer the same shape as the endpoint breakdown in step 2.
`key` is the endpoint, the tenant slug, the method or the client family.

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON body` | The settings body is not JSON, or names a setting that does not exist. |
| `400` | `retention_days must be >= 1`, and a message like it for each setting | A setting is outside its allowed range. |
| `400` | `metrics_buffer_size exceeds maximum`, `max_distinct_endpoints exceeds maximum` | A setting is above its allowed range. |
| `401` | `authentication required` | The request carries no token, or the token expired. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `403` | `super_admin required` | A tenant admin called a settings route. |
| `403` | `tenant scope required` | The token carries no tenant and is not a super admin. |
| `503` | `database error` | The database did not answer. Retry. |

## Related

- [Metrics export](metrics-export.md): the same kind of numbers in your own
  monitoring stack.
- [Request profiling](request-profiling.md): the slowest routes, and where the
  time goes.
- [Usage and quotas](usage-and-quotas.md): what each tenant has used against
  its limits.
