---
title: Synthetic monitoring
description: Check your endpoints on a schedule with health checks, API round trips, login checks and webhook checks. Get an alert after repeated failures.
sidebar:
  order: 71
covers:
  console: ["/admin/observability/synthetic"]
  api:
    - "DELETE /api/admin/synthetic-monitoring/probes/{id}"
    - "GET /api/admin/synthetic-monitoring/alerts"
    - "GET /api/admin/synthetic-monitoring/limits"
    - "GET /api/admin/synthetic-monitoring/probes"
    - "GET /api/admin/synthetic-monitoring/probes/{id}"
    - "GET /api/admin/synthetic-monitoring/probes/{id}/alert-channels"
    - "GET /api/admin/synthetic-monitoring/probes/{id}/results"
    - "GET /api/admin/synthetic-monitoring/probes/{id}/trends"
    - "POST /api/admin/synthetic-monitoring/alerts/{id}/acknowledge"
    - "POST /api/admin/synthetic-monitoring/probes"
    - "POST /api/admin/synthetic-monitoring/probes/{id}/run"
    - "PUT /api/admin/synthetic-monitoring/probes/{id}"
    - "PUT /api/admin/synthetic-monitoring/probes/{id}/alert-channels"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, with three probes per tenant, each run at most every 300 seconds, and down and recovery notices by email. More probes and shorter intervals need a license with the `synthetic-monitoring-pro` feature, and Slack, Discord, PagerDuty and webhook notices need `alerts-pro`. See [pricing](https://lyeve.com/pricing/).

Synthetic monitoring calls your endpoints on a schedule, so you learn that
something broke before a user tells you. Each check you set up is a probe.
Every run of a probe is recorded with its outcome and response time. A probe
that fails several runs in a row raises an alert.

:::tip[Best for]
- **Knowing a site or API answers.** A `health_check` probe sends `GET` to a
  URL on a schedule and checks the status code.
- **Catching a deploy that broke your API.** An `api_canary` probe creates a
  resource, reads it, updates it, deletes it, and checks that it is gone.
- **Checking that sign-in still works.** A `login_flow` probe posts a
  username and password and expects a `2xx` answer.
- **Checking a webhook receiver accepts deliveries.** A `webhook_delivery`
  probe posts a payload and expects a `2xx` answer.
- **Watching response times drift.** Trends give the average, p50, p95 and
  p99 response time for each time bucket.
:::

:::note[Use something else when]
- You want to know why requests to this instance fail. [Logs](logs.md) and
  [error tracking](error-tracking.md) answer that.
- You want to know which of this instance's own routes is slow.
  [Request profiling](request-profiling.md) ranks them.
:::

## How it works

| Type | What one run does | Required `config` |
|---|---|---|
| `health_check` | Sends `GET` to a URL and checks the status code. The run passes on `200` unless you set `expected_status`. | `url` |
| `api_canary` | Creates a resource, reads it, updates it and deletes it. Then it checks that reading it again answers `404`. | `endpoint_base`, `resource_path` |
| `login_flow` | Posts `username` and `password` as JSON to a sign-in URL. The run passes on a `2xx` answer. | `login_url` |
| `webhook_delivery` | Posts a JSON payload to a URL. The run passes on a `2xx` answer. | `webhook_url` |

Every run is made from your instance, not from other parts of the world. A
region is only a label. A probe runs once for each region it lists, and each
request carries the label in the `X-Synthetic-Region` header. A probe that
lists no region runs under four labels: `us-east`, `us-west`, `eu-west` and
`ap-southeast`. A due probe runs once even when several replicas of the
instance are running.

In LyEve Console, open **Insight > Observability > Synthetic monitoring**.

- The top row counts the **Probes**, how many are **Failing** and how many
  are **Paused**.
- The **Probes** table gives each probe's name, type and target, its
  **State**, how often it **Runs** and its **Last run**. **All**,
  **Failing** and **Paused** above the table narrow the list.
- Four buttons end each row: run the probe now, **Notice channels**, edit
  it, and delete it.
- While a probe has an alert nobody acknowledged, an **Unacknowledged
  alerts** card lists it with an **Acknowledge** button.

**New probe** opens a form with these fields:

- **Name**.
- **What it checks**: **Health check**, **API canary**, **Sign-in flow** or
  **Webhook delivery**. The fields below it change with the type.
- **Interval, in seconds**, which starts at `300`.
- **Timeout, in seconds**, which starts at `10` and must be shorter than the
  interval.
- **Failures before an alert**, which starts at `3`.
- **Run on the schedule**, which is on. Turn it off to pause the probe.

![The New probe form with Name, What it checks set to Health check, URL, Expected status 200, Interval, in seconds 300, Timeout, in seconds 10, Failures before an alert 3 and Run on the schedule turned on.](images/synthetic-monitoring-new-probe.png)

The form has no region field, so a probe created there runs under all four
labels. On console v0.35.0, results and response time trends are read with
the API only.

![The Synthetic monitoring page with two probes: Checkout API, a health check that is failing, and Partner feed webhook, a webhook delivery that is paused.](images/synthetic-monitoring.png)

## Try it

This works on a free install. For the console steps, sign in to the console
as an admin. For the API steps, you need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Create a probe that checks a public site every 300 seconds.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Synthetic monitoring** and press **New
   probe**.
2. Enter `Public site` in **Name**.
3. Keep **What it checks** at **Health check**.
4. Enter `https://example.com/` in **URL**. Keep **Expected status** at
   `200`.
5. Keep the other fields as they are, and press **Create**.

The page confirms `Probe Public site created.` The new row reads **Never
run** and **Every 5 minutes**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/synthetic-monitoring/probes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Public site", "type": "health_check", "config": {"url": "https://example.com/", "expected_status": 200}, "interval_seconds": 300, "regions": ["eu-west"], "alert_threshold": 3}'
```

The answer is `201` with the probe:

```json
{
  "id": "41dce3c5-7809-4689-b384-d7d448acd754",
  "tenant_id": "default",
  "name": "Public site",
  "type": "health_check",
  "enabled": true,
  "config": {"url": "https://example.com/", "expected_status": 200},
  "interval_seconds": 300,
  "timeout_seconds": 30,
  "regions": ["eu-west"],
  "alert_threshold": 3,
  "install_probe": false,
  "created_at": "2026-12-18T04:45:20.223887574Z",
  "updated_at": "2026-12-18T04:45:20.223887574Z"
}
```

`timeout_seconds` took its default of `30`. Copy the `id` into `PROBE_ID`.
The later steps use it.

</div>
</div>

**2. Run the probe now instead of waiting.**

<div class="paths">
<div data-path="console">

1. On the probe's row, choose the run button, labeled **Run Public site
   now**.

The page reports `Public site passed in` and the response time, such as
`Public site passed in 51 ms`. The row's **State** turns **Passing** and
**Last run** shows the time.

A run against a target that does not answer can outlast the page's wait.
The page then says `Public site is still running. Its results appear in the
list when it finishes.`

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/run \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds one result for each region the probe lists:

```json
[
  {"id": "83acaa39-b6d2-43be-a65d-5898e105f23c", "tenant_id": "default", "probe_id": "41dce3c5-7809-4689-b384-d7d448acd754", "status": "pass", "status_code": 200, "response_time_ms": 142, "region": "eu-west", "detail": "GET https://example.com/ => 200", "created_at": "2026-12-18T04:45:20.462398931Z"}
]
```

`status` is `pass` or `fail`, and a failed result also carries an
`error_message`.

</div>
</div>

A run started by hand counts toward the alert threshold the same as a
scheduled run.

**3. Read the response time trend for the last hour.** This step is API
only. If you created the probe in the console, list the probes and copy its
`id` into `PROBE_ID`:

```bash
curl http://localhost:3001/api/admin/synthetic-monitoring/probes \
  -H "Authorization: Bearer $TOKEN"
```

Then read the trend in buckets of 15 minutes:

```bash
curl "http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/trends?bucket=15m" \
  -H "Authorization: Bearer $TOKEN"
```

Each bucket that holds a run gives its response times in milliseconds, how
many results it holds and how many of them failed:

```json
[
  {"time": "2026-12-18T04:45:00Z", "avg_ms": 142, "p50_ms": 142, "p95_ms": 142, "p99_ms": 142, "count": 1, "fail_count": 0}
]
```

**4. Look for open alerts.** A probe that passes has none.

<div class="paths">
<div data-path="console">

The page shows no **Unacknowledged alerts** card while no probe has an
alert. When a probe fails often enough to raise one, the card lists it with
an **Acknowledge** button.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/synthetic-monitoring/alerts?acknowledged=false" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `[]` while no probe has an alert.

</div>
</div>

**5. Delete the probe with its results and alerts.**

<div class="paths">
<div data-path="console">

1. On the probe's row, choose the delete button, labeled **Delete Public
   site**.
2. The dialog asks `Delete Public site?` and says `Its results and alert
   history are deleted. This cannot be undone.` Press **Delete**.

The page reports `Probe deleted.` and the row is gone.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

## Set up a probe

`POST /api/admin/synthetic-monitoring/probes` creates a probe and answers
`201`. `PUT /api/admin/synthetic-monitoring/probes/{id}` updates one and
answers `200`. Both take this body:

| Field | Meaning | Default |
|---|---|---|
| `name` | A name for the probe. | required |
| `type` | One of the four types. | required |
| `config` | Settings for the type, below. | required |
| `enabled` | Whether the schedule runs the probe. `false` pauses it. | `true` |
| `interval_seconds` | Seconds between runs. At least `300` on a free install, and at least `15` with `synthetic-monitoring-pro`. | `300` free, `60` with `synthetic-monitoring-pro` |
| `timeout_seconds` | Seconds before a run counts as failed. | `30` |
| `regions` | Labels for the runs. The probe runs once for each label. | empty, which runs under all four labels |
| `alert_threshold` | Failed runs in a row before an alert. A run fails when any of its regions fails. | `3` |
| `install_probe` | Lets a super admin's probe reach the private ranges the operator opened. See [Probe a private network](#probe-a-private-network). | `false` |

Set one region unless you want the same check repeated under several labels.

An update needs `name`, `type` and `config`. A field it leaves out keeps its
stored value, except `enabled`, which turns `true` when left out. Send
`enabled` on every update of a paused probe, or the update starts it again.

| Type | `config` fields |
|---|---|
| `health_check` | `url` (required), `expected_status` |
| `api_canary` | `endpoint_base` and `resource_path` (both required), `resource_id_field` (the field of the create answer that holds the new id, `id` when left out), `auth_token` (sent as a bearer token) |
| `login_flow` | `login_url` (required), `username`, `password`, `expected_redirect` (text the `Location` header of the `2xx` answer must contain) |
| `webhook_delivery` | `webhook_url` (required), `payload` (the JSON object to post, `{}` when left out), `expected_response` (stored, but a run checks only the status code) |

Every type also accepts `headers`, an object of extra request headers.

Every answer shows a token, a password and a secret header as `***`. An
update that leaves one out, or sends `***`, keeps the stored value. An
update that moves the probe to another host or port must send each secret
again or clear it with `""`.

### Free and synthetic-monitoring-pro

Every probe type, every read, trends, alerts and a manual run are free.
What `synthetic-monitoring-pro` adds is scale:

| | Free | With `synthetic-monitoring-pro` |
|---|---|---|
| Probes per tenant | 3, enabled or not | Unlimited |
| Shortest interval | 300 seconds | 15 seconds |

The license is read on every request. A probe keeps running at its stored
interval after a license lapses. An update that sends that same interval is
accepted, so you can still rename, pause or retarget the probe.

A fourth probe on a free install answers `402`:

```json
{"error": "cap_exceeded", "cap": "synthetic.probes", "limit": 3, "current": 3, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-synthetic-monitoring-pro&utm_campaign=synthetic.probes&utm_medium=product&utm_source=admin"}
```

An interval under 300 seconds on a free install answers `402`:

```json
{"error": "payment_required", "plugin": "synthetic-monitoring", "feature": "feature:synthetic-monitoring-pro", "upgrade_url": ""}
```

`GET /api/admin/synthetic-monitoring/limits` says what a create accepts.
`probes` counts the tenant's probes against their ceiling, and
`min_interval_seconds` is the shortest interval a new probe may have. On a
free install with one probe it answers:

```json
{"probes": {"limit": 3, "current": 1}, "min_interval_seconds": 300}
```

With `synthetic-monitoring-pro`, `limit` is `0`, which means no ceiling,
and `min_interval_seconds` is `15`.

To check a site every minute, which needs `synthetic-monitoring-pro`:

<div class="paths">
<div data-path="console">

1. Press **New probe** and fill in the probe as in step 1 of
   [Try it](#try-it).
2. Enter `60` in **Interval, in seconds**. Its hint starts with `At least
   15.` when the license allows it.
3. Press **Create**.

The probe's row reads **Every 1 minute**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/synthetic-monitoring/probes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Public site", "type": "health_check", "config": {"url": "https://example.com/", "expected_status": 200}, "interval_seconds": 60, "regions": ["eu-west"]}'
```

The answer is `201` with the probe, and its `interval_seconds` is `60`.
Copy its `id` into `PROBE_ID` for the notice channels below. An interval of
`10` answers `400` with `interval_seconds must be at least 15`.

</div>
</div>

## Probe a private network

A probe cannot reach a private or internal address, such as `localhost` or
a host name that resolves to a private address. Saving such a probe answers
`400` with `probe target "<url>" is not allowed:` and the reason.

To probe a service on your own network:

1. Set `SYNTHETIC_MONITORING_ALLOWED_TARGETS` to its range, such as
   `10.0.0.0/8`, and restart the instance.
2. Sign in as a super admin. The first account an install creates is one.
3. Create the probe with the API and add `"install_probe": true` to the
   body. The console has no field for it.
4. If the URL names a private IP address and the
   [web application firewall](web-application-firewall.md) is on, also list
   the range in `WAF_ALLOWED_PRIVATE_NETWORKS`. Otherwise the firewall
   refuses the save with `403` and `request blocked by WAF`.

The answer shows `"install_probe": true`. Send the flag again on every
update. A save without it, from the console or by a tenant admin, is
refused while the target is private.

## Read results, trends and alerts

- `GET /api/admin/synthetic-monitoring/probes/{id}/results` lists the
  probe's results, newest first. `limit` is 1 to 500 and defaults to `50`,
  and `offset` skips that many.
- `GET /api/admin/synthetic-monitoring/probes/{id}/trends` takes `bucket`, a
  duration such as `5m` or `1h`, at least `1m`, default `5m`. `since` and
  `until` take RFC 3339 times, and the default range is the last hour.
- A trend range wider than `SYNTHETIC_MONITORING_MAX_TREND_RANGE` is cut to
  that length, ending at `until`. When the range holds more than 100,000
  results, the trend covers the oldest 100,000 and the answer carries
  `X-Trend-Truncated: true`.
- `GET /api/admin/synthetic-monitoring/alerts` lists alerts, newest first.
  Add `acknowledged=false` for the ones nobody acknowledged. `limit` and
  `offset` work as for results.

A run fails when any of its regions fails. An alert is raised when two
things hold:

- The probe's failed runs in a row reach its `alert_threshold`.
- The probe has no alert that is both unacknowledged and unresolved.

The alert names the probe, the number of failed runs in a row
(`consecutive_failures`) and the last error (`last_failure_error`). The next
passing run resolves the alert and sets its `resolved_at`.

To acknowledge an alert, press **Acknowledge** on its card in the console,
or send `POST /api/admin/synthetic-monitoring/alerts/{id}/acknowledge`. The
API answers `{"status": "acknowledged"}`. While the probe keeps failing, its
next failed run then raises a new alert and sends a new down notice.

## Get told when a probe goes down

A probe sends a down notice when it raises an alert. It sends a recovery
notice when a passing run resolves that alert. Each probe has its own
notice channels. Email works on every install. Slack, Discord, PagerDuty
and a signed webhook need `alerts-pro`.

<div class="paths">
<div data-path="console">

1. On the probe's row, choose the bell button, labeled **Notice channels
   for Public site**.
2. Enter `ops@example.com` in **Email**. It takes one address per line or
   comma.
3. Press **Save**.

The drawer closes. The drawer also lists **Slack webhook URL**, **Discord
webhook URL**, **HTTPS webhook URL** and **PagerDuty routing key**, which
take a value only with `alerts-pro`.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/alert-channels \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": ["ops@example.com"]}'
```

The answer is `200` with the stored channels:

```json
{"channels": {"email": ["ops@example.com"]}, "licensed": true}
```

`licensed` says whether this install may add a paid channel. The paid keys
are `slack_url`, `discord_url`, `webhook_url` and `pagerduty_routing_key`.
A save that sets a new `webhook_url` also answers `webhook_signing_secret`,
once. Send `null` to clear every channel. `GET` on the same path answers the
same object without the secret.

</div>
</div>

A PagerDuty incident opened by the outage is resolved by the recovery.
[Alerts](alerts.md#alert-when-a-probe-goes-down) covers every channel.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `SYNTHETIC_MONITORING_HTTP_TIMEOUT` | The longest any probe request may take, in seconds, whatever the probe's `timeout_seconds`. Read from the environment only. | `30` |
| `SYNTHETIC_MONITORING_ALLOWED_TARGETS` | Comma-separated CIDR ranges a super admin's probe may reach although they are private. An invalid value stops the feature from starting. Read from the environment only. | unset |
| `SYNTHETIC_MONITORING_MAX_TREND_RANGE` | The widest range one trends query covers, as a duration. Read from the environment only. | `168h` |

If you set `LYEVE_PLUGINS` to choose which features start, include
`synthetic-monitoring` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

All routes need an admin and act on the caller's tenant.

<details>
<summary>Probes, results and alerts</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/synthetic-monitoring/probes` | List probes. |
| `POST` | `/api/admin/synthetic-monitoring/probes` | Create a probe. Answers `201`. |
| `GET` | `/api/admin/synthetic-monitoring/probes/{id}` | Read a probe. |
| `PUT` | `/api/admin/synthetic-monitoring/probes/{id}` | Update a probe. |
| `DELETE` | `/api/admin/synthetic-monitoring/probes/{id}` | Delete a probe with its results and alerts. Answers `204`. |
| `POST` | `/api/admin/synthetic-monitoring/probes/{id}/run` | Run a probe now. The run counts toward the alert threshold. |
| `GET` | `/api/admin/synthetic-monitoring/limits` | The tenant's probes against their ceiling, and the shortest interval allowed. |
| `GET` | `/api/admin/synthetic-monitoring/probes/{id}/results` | The probe's results. |
| `GET` | `/api/admin/synthetic-monitoring/probes/{id}/trends` | Response time trends. |
| `GET` | `/api/admin/synthetic-monitoring/alerts` | List alerts. |
| `POST` | `/api/admin/synthetic-monitoring/alerts/{id}/acknowledge` | Acknowledge an alert. |
| `GET` | `/api/admin/synthetic-monitoring/probes/{id}/alert-channels` | Where a probe's notices go, and `licensed`. |
| `PUT` | `/api/admin/synthetic-monitoring/probes/{id}/alert-channels` | Set them, or clear them with `null`. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `headers name the same header more than once` | A create or update listed one header twice, in any mix of capitals. |
| `400` | `a secret cannot be the mask a read returns` | A create sent `***`, the mask a read shows, as a token, a password or a secret header. |
| `400` | `the probe target moved, so send each secret again or clear it` | An update moved the probe to another host or port and kept a stored secret. |
| `400` | `name is required` | The probe has no name. |
| `400` | `type must be one of: health_check, api_canary, login_flow, webhook_delivery` | Unknown type. |
| `400` | `url is required for health_check probes` | A required setting for the type is missing. Each type names its own. |
| `400` | `probe target "<url>" is not allowed: ...` | The target is a private or internal address the probe may not reach. |
| `400` | `interval_seconds must be at least 15` | An interval shorter than the scheduler runs. |
| `402` | `cap_exceeded` | A fourth probe without `synthetic-monitoring-pro`. |
| `402` | `payment_required` | An interval under 300 seconds without `synthetic-monitoring-pro`, or a paid notice channel without `alerts-pro`. |
| `403` | `request blocked by WAF` | The web application firewall refused a target written as a private IP address. |
| `404` | `probe not found` or `alert not found` | No such id in the tenant. |
| `409` | `probe run already in progress for this probe` | The probe is already running. |
| `422` | `the body must be a channels object or null`, or a channel that breaks a rule on [Alerts](alerts.md#errors) | The notice channels are not valid. |
| `503` | `alert channels other than email cannot be stored right now` | A paid channel on an instance without `ENCRYPTION_KEY`. |

## Related

- [Alerts](alerts.md): every notice channel, and how to verify a signed one.
- [Error tracking](error-tracking.md): failures your own services report.
- [Metrics export](metrics-export.md): request rates and latency in your
  dashboards.
- [Request profiling](request-profiling.md): the slowest routes on this
  instance.
