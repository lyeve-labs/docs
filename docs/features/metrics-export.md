---
title: Metrics export
description: Send your instance's metrics to Prometheus Pushgateway, an OTLP collector, Datadog or New Relic. Let each tenant scrape its own request metrics.
sidebar:
  order: 72
covers:
  console: ["/admin/observability/telemetry", "/admin/observability/telemetry/export"]
  api: ["DELETE /api/admin/telemetry/destination", "GET /api/admin/metrics", "GET /api/admin/telemetry/destination", "GET /api/admin/telemetry/exporters", "GET /api/admin/telemetry/metrics", "POST /api/admin/telemetry/exporters/{name}/export", "PUT /api/admin/telemetry/destination"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, scheduled export included. A metrics destination of a tenant's own needs a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

Metrics export sends your instance's request, database pool and runtime
metrics to the monitoring backend you already run. It sends every 30 seconds
by default. It also serves a scrape route, a URL a monitoring tool reads
metrics from. A super admin reads every metric there, and a tenant admin
reads only their own tenant's request metrics.

:::tip[Best for]
- **Dashboards in the stack you already run.** Push to Prometheus
  Pushgateway, an OTLP collector, Datadog or New Relic without opening a
  scrape port.
- **Alerting on error rate and latency.** `lyeve_requests_total` counts
  requests by status class, and `lyeve_request_duration_seconds` is a latency
  histogram.
- **Catching a database pool before it runs dry.** The `lyeve_db_pool_*`
  metrics show connections in use, waits and utilization.
- **Giving each tenant its own numbers.** A tenant admin scrapes only the
  samples labeled with their tenant. With `multitenant-customization`, those
  samples can also be pushed to the tenant's own collector.
:::

:::note[Use something else when]
- You want to know which endpoint is slow right now, and where the time goes.
  [Request profiling](request-profiling.md) ranks routes by latency.
- You want traffic per endpoint, tenant and client in LyEve Console.
  [API analytics](api-analytics.md) charts it.
- You want to know why one request failed. [Logs](logs.md) find it by
  request id.
:::

## How it works

There are four ways to get the same metrics out.

| Way | Who reads it | Use it when |
|---|---|---|
| Prometheus scrapes `GET /api/admin/metrics` | Prometheus, with `METRICS_TOKEN` or a super admin token | You run Prometheus and it can reach the instance. `METRICS_TOKEN` is in the [configuration reference](../reference/configuration.md#observability). |
| Scrape `GET /api/admin/telemetry/metrics` | A super admin sees everything, a tenant admin sees their tenant | Each tenant needs its own view. |
| An exporter pushes on a schedule | Your backend | The backend cannot scrape the instance, or it is a hosted service. |
| A tenant destination pushes on the same schedule | The tenant's own collector | A tenant wants its numbers in its own monitoring. Needs `multitenant-customization`. |

An exporter is the instance's connection to one backend. A tenant
destination is one tenant's own collector, saved by that tenant's admin.

Every export carries the same metrics:

- Process and Go runtime metrics.
- Database pool metrics, `lyeve_db_pool_*`.
- Request metrics: `lyeve_requests_total`, `lyeve_request_duration_seconds`
  and `lyeve_requests_in_flight`. Each carries a `tenant` label with the
  tenant slug, or `-` when the request named no tenant.
- Content cache counters, `lyeve_content_list_cache_hits_total` and
  `lyeve_content_list_cache_misses_total`.
- `lyeve_build_info`, labeled with version and database dialect,
  `lyeve_plugin_count` and `lyeve_runtime_seconds`.

Traces are not part of this feature. To send traces, see
[tracing under load](../scaling/index.md#tracing-under-load).

In the console, metrics export is under **Insight > Observability > Telemetry**.
The page has two tabs:

- **Metrics** lists every metric family the instance serves, with its current samples. Type
  part of a name in **Filter families**, or pick a type in the list beside it, which reads
  **Every type**, to narrow the list.
- **Export** holds two sections. **Tenant destination** saves where the tenant's own series
  are pushed. **Exporters** lists the backends the instance ships to, and only a super admin
  sees it. You configure a backend with settings, as step 3 shows.

## Try it

For the console steps, sign in to the console as a super admin. For the API steps, you need a
super admin token in `TOKEN`. The [quickstart](../getting-started/quickstart.md) shows how to
get one.

**1. Read the request metrics.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Telemetry**. The **Metrics** tab opens.
2. Type `lyeve_requests_total` in **Filter families**.

The counter lists one sample per status class, method and tenant.

![The Telemetry page filtered to lyeve_requests_total, a counter with one sample per status class, method and tenant.](images/metrics-export.png)

</div>
<div data-path="api">

```bash
curl -s http://localhost:3001/api/admin/telemetry/metrics \
  -H "Authorization: Bearer $TOKEN" | grep '^lyeve_requests_total'
```

Each line is one sample. The labels say which status class (`code`), method and tenant it
counts, and the number at the end is the count since the instance started:

```text
lyeve_requests_total{code="2xx",method="GET",plugin="core",tenant="-"} 136
lyeve_requests_total{code="2xx",method="GET",plugin="core",tenant="default"} 1790
lyeve_requests_total{code="4xx",method="GET",plugin="core",tenant="default"} 32
```

</div>
</div>

**2. List the exporters.** On a fresh install none is configured.

<div class="paths">
<div data-path="console">

Choose the **Export** tab. Under **Exporters** the page reads **No exporters configured**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/telemetry/exporters \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[],"limit":50,"offset":0,"total_count":0}
```

</div>
</div>

**3. Configure a backend.** Set `METRICS_PUSHGATEWAY_URL` to your Pushgateway, such as
`https://pushgateway.example.com`, and restart the instance. A Pushgateway on your own network
also needs its range in `METRICS_ALLOWED_PRIVATE_NETWORKS`, as
[Reach a collector on your own network](#reach-a-collector-on-your-own-network) describes.

**4. Export once without waiting for the schedule.**

<div class="paths">
<div data-path="console">

1. On the **Export** tab, find `pushgateway` under **Exporters**. Its state reads **Healthy**,
   beside its last export and its counts of exports and failures.
2. Choose the upload button at the end of its row. Screen readers announce it as
   **Export pushgateway now**.

The page confirms `export triggered for pushgateway`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/telemetry/exporters/pushgateway/export \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"status":"ok","message":"export triggered for pushgateway"}
```

Without a configured Pushgateway the answer is `404`:

```json
{"code":"not_found","error":"exporter not found"}
```

</div>
</div>

Manual exports to one backend are at least 5 seconds apart. A second one inside that window
answers `429` with the code `rate_limited`. The console then says to wait five seconds and try
again.

## Choose a backend

| Name | Transport | What is sent |
|---|---|---|
| `pushgateway` | HTTP `PUT /metrics/job/<job>`, Prometheus text format, optional basic auth | Every metric, labels intact. Each push replaces the job's group. |
| `otlp` | OTLP over gRPC | Gauges as gauges, counters as cumulative sums, histograms as cumulative histograms, summaries as summaries. Labels become attributes. |
| `newrelic` | OTLP over HTTP, `api-key` header | The same as `otlp`, posted to the region's `/v1/metrics`. |
| `statsd` | DogStatsD over UDP | Gauges as `g`. Counters as `c`, with the change since the last export. A histogram as `.sum`, `.count` and one `.bucket` gauge per bound tagged `le:`. A summary as `.sum`, `.count` and one gauge per quantile tagged `quantile:`. Labels become tags. Packets are at most 8 KiB. |

A backend runs when its address or key is set. Each one runs on its own. One
that fails is marked unhealthy and turns healthy again on its next successful
export, without affecting the others.

## Reach a collector on your own network

Exporters refuse loopback, link-local and private addresses. A collector on
your own network, such as `10.0.4.12:4317`, needs its range in
`METRICS_ALLOWED_PRIVATE_NETWORKS`, for example `10.0.4.0/24`. Until then:

- A `pushgateway` or `statsd` exporter starts, and a manual export answers
  `422` and names the setting.
- An `otlp` or `newrelic` exporter does not start. **Exporters** lists it as
  **Unhealthy** with the reason, and no export reaches it.

## Send a tenant its own metrics

With `multitenant-customization`, a tenant admin saves one destination for
the tenant. Every export then also pushes that destination the series
labeled with the tenant. These are the same samples the tenant's scrape
shows, and nothing else.

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Telemetry** and choose the **Export** tab.
2. Under **Tenant destination**, pick **OTLP** or **Pushgateway** in **Protocol**.
3. Enter your collector's address in **URL**, such as `https://otlp.example.com/v1/metrics`.
4. Choose **Add header**. Enter `Authorization` in **Header** and `Bearer <collector key>` in
   **Value**. The key comes from your collector.
5. Choose **Save**. The page says **Destination saved.**

**Headers** then offers **Keep the stored headers** or **Replace them**, and reads **Stored:
Authorization. Their values are never shown.** After the next export, the section shows
**Healthy** or **Failing**, the time of the last push, and how many pushes worked and failed.

![The Export tab of the Telemetry page: Tenant destination with Protocol, URL and Add header, and the Exporters list below it.](images/metrics-export-destination.png)

To remove the destination, choose **Delete destination**. The console asks **Delete the
destination**, followed by its URL. Choose **Delete**.

</div>
<div data-path="api">

1. Save the destination. Replace the URL with your collector's address and the key with
   your collector's key:

   ```bash
   curl -X PUT http://localhost:3001/api/admin/telemetry/destination \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"kind": "otlp", "url": "https://otlp.example.com/v1/metrics", "headers": {"Authorization": "Bearer <collector key>"}}'
   ```

   The answer is `200`. It names the header but never shows its value. `health` stays `null`
   until the first push:

   ```json
   {"destination":{"kind":"otlp","url":"https://otlp.example.com/v1/metrics","header_names":["Authorization"],"health":null},"licensed":true}
   ```

2. After the next export, read it back with `GET` on the same path. `health` then carries
   `healthy`, `exports` and `failures`, the time of the last successful push in
   `last_export`, and after a failure `last_failure`, `last_error` and `last_error_class`.
3. To remove it, send `DELETE` to the same path. The answer is `204` with no body.

</div>
</div>

| Field | Meaning |
|---|---|
| `kind` | `otlp`, sent as OTLP over HTTP to the URL exactly as saved, or `pushgateway`, sent to `<url>/metrics/job/lyeve-core/tenant/<slug>`. |
| `url` | An `http` or `https` URL of at most 2,048 characters, with no credentials in it. Send those as a header. |
| `headers` | Up to 16 headers, 8 KiB in all. Left out, the stored headers stay while the URL keeps its scheme and host. `{}` sends none. |

- The URL and the headers are encrypted at rest. The answer, like `GET` on the
  same path, shows the `kind`, the `url`, the `header_names` alone and the
  `health` of the last push, beside `licensed`.
- The host has to resolve to a public address. A host that does not resolve,
  or one on a private or internal network, is refused.
  `METRICS_ALLOWED_PRIVATE_NETWORKS` never opens a network for a tenant.
- A destination moved to another host must send its headers again, so a
  stored key never follows a URL somebody else chose.
- `DELETE` removes the destination and stays free. If the license lapses, the
  stored destination keeps receiving, and a new or changed one answers `402`.

## Check exporter health

`GET /api/admin/telemetry/exporters` lists each configured backend:

```json
{
  "data": [
    { "name": "pushgateway", "healthy": true, "last_export": "2026-12-18T09:51:28.211780854Z", "exports": 120, "failures": 0 }
  ],
  "limit": 50,
  "offset": 0,
  "total_count": 1
}
```

`last_export` appears after the first successful export. A backend that has
failed also shows `last_failure`, the time of its last failure, with
`last_error` and `last_error_class`. Addresses and URLs in the error text are
redacted. In the console, **Exporters** on the **Export** tab shows the same
state, counts and last error.

## Settings

Set these as environment variables, or in the console under
**Settings > Configuration**. They are read when the instance starts, so
restart it after a change.

| Variable | What it does | Default |
|---|---|---|
| `METRICS_EXPORT_INTERVAL` | How often to export, such as `30s` or `1m`. `0` turns the schedule off and leaves manual export. | `30s` |
| `METRICS_ENABLED_EXPORTERS` | Comma-separated backends to run. Empty or `all` runs every backend that is configured. | `all` |
| `METRICS_PUSHGATEWAY_URL` | Pushgateway base URL. | unset |
| `METRICS_PUSHGATEWAY_JOB` | Pushgateway job name. Slashes and `..` are refused. | `lyeve-core` |
| `METRICS_PUSHGATEWAY_USERNAME`, `METRICS_PUSHGATEWAY_PASSWORD` | Pushgateway basic auth. | unset |
| `METRICS_OTLP_ENDPOINT` | OTLP gRPC endpoint as `host:port`. | unset |
| `METRICS_OTLP_INSECURE` | Connect to the OTLP endpoint without TLS. | `false` |
| `METRICS_OTLP_HEADERS` | Comma-separated `key=value` headers for OTLP. | unset |
| `METRICS_STATSD_ADDRESS` | DogStatsD address as `host:port`. | unset |
| `METRICS_STATSD_PREFIX` | Prefix for every StatsD metric name. | `lyeve` |
| `METRICS_STATSD_TAGS` | Comma-separated tags sent with every StatsD metric. | unset |
| `METRICS_NEWRELIC_API_KEY` | New Relic license key. | unset |
| `METRICS_NEWRELIC_ENDPOINT` | New Relic OTLP URL for your region. For the EU use `https://otlp.eu01.nr-data.net:4318`. | `https://otlp.nr-data.net:4318` |
| `METRICS_ALLOWED_PRIVATE_NETWORKS` | Comma-separated CIDR ranges or addresses an exporter may reach. | unset |

Metrics export runs on every install. If you set `LYEVE_PLUGINS` to choose
which features start, include `telemetry` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

:::caution[Beta]
Metrics export is in beta. Plan around these limits:

- Histograms keep the instance's own buckets for every backend.
- There is one set of exporters per instance. A tenant adds at most one
  destination of its own.
- The `tenant` label holds the tenant slug.
:::

## Routes

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/telemetry/metrics` | Admin | Prometheus text format. A super admin gets every metric, a tenant admin only the samples labeled with their tenant. |
| `GET` | `/api/admin/telemetry/exporters` | Super admin | Health of each backend, with `limit` (default 50, at most 500) and `offset`. |
| `POST` | `/api/admin/telemetry/exporters/{name}/export` | Super admin | Export to one backend now. |
| `GET` | `/api/admin/telemetry/destination` | Admin | The tenant's own destination, or `null`, and `licensed`. |
| `PUT` | `/api/admin/telemetry/destination` | Admin | Save it: `kind`, `url`, `headers`. Needs `multitenant-customization`. |
| `DELETE` | `/api/admin/telemetry/destination` | Admin | Remove it. `204`. |

## Errors

| Status | Message | Cause |
|---|---|---|
| `402` | `payment_required`, naming `feature:multitenant_customization` | A new or changed tenant destination without the license. |
| `422` | `kind must be otlp or pushgateway`, `url is required and at most 2048 characters`, `url must be an absolute http or https URL`, `url must not carry credentials, send them as a header`, `at most 16 headers`, `headers are at most 8 KiB in all` | The destination is not valid. |
| `422` | `the destination moved to another host, send its headers again`, code `telemetry.headers_required` | A new host with the headers left out. |
| `422` | `the destination is on a network this engine does not send to` | A private or internal address, or a host that does not resolve. |
| `422` | `the engine has no encryption key to seal the destination with` | Set `ENCRYPTION_KEY`. |
| `403` | `request blocked by WAF`, code `waf_blocked` | With the [web application firewall](web-application-firewall.md) on, a destination body that names a private address can be refused before the destination check. |
| `403` | `engine-wide metrics need super_admin` | The caller is not a super admin and the request named no tenant. |
| `404` | `exporter not found` | No backend by that name is running. |
| `422` | `export target is on a private network the guard refuses; list it under metrics_allowed_private_networks` | Add the range to `METRICS_ALLOWED_PRIVATE_NETWORKS`. |
| `429` | `export cooldown active; minimum 5 seconds between manual exports`, code `rate_limited` | Wait five seconds between manual exports to one backend. |
| `502` | `export target did not accept the push; see the exporter's health row` | The backend could not be reached or refused the data. |
| `503` | `metrics not initialized` | The instance is still starting. |

## Related

- [Operator guide](../guides/operator/index.md#watch-a-running-instance):
  scrape `/api/admin/metrics` with Prometheus.
- [Scale and tune](../scaling/index.md): trace sampling and the database pool.
- [Request profiling](request-profiling.md): which route is slow, and why.
- [Logs](logs.md): what one request did.
