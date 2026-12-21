---
title: "25. Captures, synthetic checks and telemetry"
description: "Look at captured requests, choose what is captured, replay a saved set and compare the answers, check the site on a schedule, browse the metrics and send them to a collector."
sidebar:
  order: 25
covers:
  console:
    - "/admin/observability/captures"
    - "/admin/observability/captures/rules"
    - "/admin/observability/captures/sets"
    - "/admin/observability/synthetic"
    - "/admin/observability/telemetry"
    - "/admin/observability/telemetry/export"
  api:
    - "GET /api/admin/request-captures"
    - "POST /api/admin/request-captures/rules"
    - "POST /api/admin/request-captures/sets"
    - "POST /api/admin/request-captures/sets/{id}/replay"
    - "POST /api/admin/synthetic-monitoring/probes"
    - "POST /api/admin/synthetic-monitoring/probes/{id}/run"
    - "PUT /api/admin/synthetic-monitoring/probes/{id}/alert-channels"
    - "GET /api/admin/telemetry/metrics"
    - "PUT /api/admin/telemetry/destination"
verified:
  engine: v0.68.0
  console: v0.34.0
---

In this lesson you keep a record of real requests and replay them after a change. Then you
check the site from outside on a schedule, and send the engine's numbers to the tools you
already watch.

You need an admin account. A super admin also sees every tenant's captures, every metric and
the engine-wide exporters. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`. [Lesson 24](performance.md) is the one before this.

Read the trips a few times first, so there are captures to work with:

```bash
for i in 1 2 3; do
  curl -s -o /dev/null http://localhost:3002/api/v1/content/trip \
    -H "Authorization: Bearer $TOKEN"
done
```

## Look at captured requests

> **Included free** on every install, with every request kept for 24 hours.

<div class="paths">
<div data-path="console">

Open **Insight** > **Observability** > **Request capture**. The **Captures** tab lists each
request with its method and path, its **Status**, how long it **Took** and when it was
**Captured**, newest first.

A super admin sees the list headed **Captures from every tenant**, with a **Tenant** column.
A note under the heading says a replay set can only include captures from your own tenant.
Your three trip reads show as `GET /api/v1/content/trip`. A capture can take a few seconds to
appear, so reload the page if they are not there yet.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/request-captures?method=GET&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

Each entry in `data` has its `id`, `method`, `url`, `status_code`, `duration_ms` and
`ttl_seconds`, which reads `86400` for a capture kept a day. `total_count` counts every match.
Copy the `id` of an entry whose `url` is `/api/v1/content/trip` into `CAPTURE_ID` for the
replay below.

</div>
</div>

Headers that carry credentials, such as `Authorization`, are stored as `[REDACTED]`.
[Replay a call safely](../features/request-capture.md#replay-a-call-safely) replays one capture
and shows the diff.

## Choose what is captured

> **Requires** a license with the `request-capture-pro` feature. See [pricing](https://lyeve.com/pricing/).

Without rules, every request is captured and kept for a day. Once a rule is on, only the
requests that match a rule are kept, for as long as the rule says. This rule keeps every trip
write for a week.

<div class="paths">
<div data-path="console">

1. On **Request capture**, choose the **Capture rules** tab, then **New rule**.
2. Replace `/api/v1/**` in **Route** with `/api/v1/content/trip/**`. The final `**` also
   matches `/api/v1/content/trip` itself, where a new trip is created.
3. Pick `POST` in **Method**, which starts at **Every method**.
4. Keep `100` in **Sample, as a percentage**, and pick `7 days` in **Kept for**, which starts at
   `1 day`. Keep **Apply this rule** on.
5. Choose **Create**. The rule's row reads `POST`, `100%`, `7 days` and **Capturing**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"route_pattern": "/api/v1/content/trip/**", "method": "POST", "sample_rate": 1, "retention_seconds": 604800}'
```

The answer is `201` with the rule and `"enabled":true`. `sample_rate` runs from 0 to 1, and
`retention_seconds` from an hour to 30 days.

</div>
</div>

Create a trip now and list the captures again. The new `POST /api/v1/content/trip` is there
with `"ttl_seconds":604800`. A trip read you send after it is not, because no rule matches it.

While the rule is on, the tenant keeps no other request. Delete it when you are done, with the
trash button on its row. The console asks before it deletes, and the captures the rule kept
stay until their week ends.

On a free install the tabs show **Capture rules and replay sets are not included**, and
**New rule** and **New replay set** are turned off. A rule saved earlier keeps working, and you
can still switch it off or delete it.

![The Capture rules tab on a free install, with the not included notice and New rule turned off.](./images/captures-and-telemetry-rules-free.png)

![The Capture rules tab on a licensed install, with a rule for trip writes kept seven days.](./images/captures-and-telemetry-rules-licensed.png)

## Replay a set and compare the answers

> **Requires** a license with the `request-capture-pro` feature. See [pricing](https://lyeve.com/pricing/).

A replay set is a named list of captures that you run again after a change, to see whether the
answers moved. Each name is used once per tenant.

<div class="paths">
<div data-path="console">

1. On the **Captures** tab, tick the box on three reads of `/api/v1/content/trip`.
2. Choose **New replay set from 3**. The button names how many you ticked. The drawer says
   "3 captures, replayed in the order they were selected."
3. Enter `trip reads` in **Name** and choose **Create**.
4. On the **Replay sets** tab, the set's row shows **3** under **Captures**. Choose the play
   button on the row, **Replay trip reads**.
5. The console asks **Replay trip reads?** and says your credentials take the place of the
   redacted ones. Choose **Replay**.

Under **Replayed trip reads** the page reads "3 of 3 returned the same response as when
captured." Each call shows **Same** or **Changed**, with its status and time before and after,
such as "Status 200 then 200, 1 ms then 1 ms". When the headers or the body differ, the
changed lines show below the call.

A set that holds a write runs nothing at first. It warns **This set includes a write** and
offers **Replay including writes**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/sets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trip reads", "capture_ids": ["'"$CAPTURE_ID"'"]}'
```

The answer is `201` with the set. A second set with the same name answers `409` with
`a replay set with this name already exists`. Copy the set's `id` into `SET_ID`, then replay
it:

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/sets/$SET_ID/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"confirm_replay": true}'
```

The answer lists one entry per capture in `results`, each with a `diff` that holds
`status_match`, `status_code1`, `status_code2` and both durations. Without `confirm_replay` the
call answers `428`, because a replay sends your credentials in place of the redacted ones. A
set that holds a write also needs `"confirm_mutating": true`.

`body_compared` reads `false` when a capture holds no response body, so the bodies were not
compared.

</div>
</div>

![Ticking three trip reads, saving them as a replay set, replaying it and reading Same on each call.](./media/captures-and-telemetry-replay-set.mp4)

A set takes only captures from the tenant you are signed in to, up to 50 of them. A capture
that expires before a replay is reported as not replayed, and the rest still run.

## Check the site on a schedule

> **Included free** on every install, with three probes per tenant, each run at most every 300 seconds. More probes and shorter intervals need a license with the `synthetic-monitoring-pro` feature. See [pricing](https://lyeve.com/pricing/).

A probe checks an address from the engine on a schedule and raises an alert after repeated
failures.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Synthetic monitoring** and choose **New probe**.
2. Enter `Travel site` in **Name**. Keep **Health check** under **What it checks**.
3. Enter your public site's address in **URL**, such as `https://example.com/`. Keep `200` in
   **Expected status**.
4. Keep `300` in **Interval, in seconds**, `10` in **Timeout, in seconds** and `3` in
   **Failures before an alert**. Keep **Run on the schedule** on, and choose **Create**.
5. The row reads **Never run**, **Alerts after 3** and **Every 5 minutes**. Choose the play
   button on the row, **Run Travel site now**, instead of waiting. The state turns to
   **Passing** and **Last run** shows the time.

The bell button on the row opens **Notice channels for Travel site**. It sets where the down and
recovery notices go: **Email**, **Slack webhook URL**, **Discord webhook URL**,
**HTTPS webhook URL** and **PagerDuty routing key**. Email is always available, and the other
channels need a license with the `alerts-pro` feature. **Unacknowledged alerts** above the list
shows a probe that is down, with **Acknowledge**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/synthetic-monitoring/probes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Travel site", "type": "health_check", "config": {"url": "https://example.com/", "expected_status": 200}, "interval_seconds": 300, "regions": ["eu-west"], "alert_threshold": 3}'
```

The answer is `201` with the probe and `"enabled":true`. Copy its `id` into `PROBE_ID`, run it
now and send its notices by email:

```bash
curl -X POST http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/run \
  -H "Authorization: Bearer $TOKEN"

curl -X PUT http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/alert-channels \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": ["ops@example.com"]}'
```

The run answers with one result per region, such as `"status":"pass"`, `"status_code":200`
and `"region":"eu-west"`. The channels answer is `{"channels":{"email":["ops@example.com"]},"licensed":true}`.

</div>
</div>

![Creating a health check probe for the travel site, running it now and the last run updating.](./media/captures-and-telemetry-new-probe.mp4)

A probe can also create and delete a record through the API, sign in, or deliver a webhook.
[Set up a probe](../features/synthetic-monitoring.md#set-up-a-probe) describes each kind.

## Browse the metrics

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open **Insight** > **Observability** > **Telemetry**. The **Metrics** tab lists each metric
family with its type, its help text and its series.

1. Type `lyeve_requests_total` in **Filter families**. The count above the list reads
   "1 of 58 families", or the count your engine has.
2. Read the series. Each counts requests by status class (`code`), `method`, `plugin` and
   `tenant`, such as `{code="2xx",method="GET",plugin="core",tenant="default"}`.
3. Choose **Show all 16**, or the number your family has, to see every series.

**Type** keeps one kind of family: **Every type**, **Counters**, **Gauges**, **Histograms** or
**Summaries**. A tenant admin sees only the series of their own tenant.

</div>
<div data-path="api">

```bash
curl -s http://localhost:3001/api/admin/telemetry/metrics \
  -H "Authorization: Bearer $TOKEN" | grep '^lyeve_requests_total'
```

The answer is in the Prometheus text format, one series per line, such as
`lyeve_requests_total{code="2xx",method="GET",plugin="core",tenant="default"} 22851`.

</div>
</div>

A scraper reads the same series with `METRICS_TOKEN`, as
[Metrics export](../features/metrics-export.md) shows.

## Send a tenant's metrics to a collector

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

The engine pushes the tenant's series to the destination about every 30 seconds. The address
has to be one the engine can reach on the public internet.

<div class="paths">
<div data-path="console">

1. On **Telemetry**, choose the **Export** tab.
2. Under **Tenant destination**, keep **OTLP** in **Protocol**, or pick **Pushgateway**. Enter
   your collector's address in **URL**.
3. Choose **Add header**. Enter `Authorization` in **Header** and the collector's key in
   **Value**.
4. Choose **Save**. The form now shows **Keep the stored headers** and **Replace them** under
   **Headers**, with "Stored: Authorization. Their values are never shown."

After the next push, a line above the form reads **Healthy** or **Failing**. It counts what
was pushed and what failed, and shows the last error. **Delete destination** asks first, then
stops the pushes and deletes the stored headers.

A super admin also sees **Exporters**, the engine-wide exporters set in the engine's settings.
Each row has an **Export now** button. With none set, the section reads
**No exporters configured**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/telemetry/destination \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"kind": "otlp", "url": "https://otlp.example.com/v1/metrics", "headers": {"Authorization": "Bearer <collector key>"}}'
```

Put your collector's address in `url`. The answer is `200` with the destination, its
`header_names` and `"health":null` until the first push. Read it again with
`GET /api/admin/telemetry/destination` to see `health`, with `healthy`, `exports`, `failures`
and `last_error`.

</div>
</div>

An address that does not resolve, or a name such as `localhost` that points at this machine or
a private network, answers `422` with
`the destination is on a network this engine does not send to`. Nothing is saved. With the
[web application firewall](../features/web-application-firewall.md) on, a private address
written as numbers, such as `10.0.0.5`, is refused first with `403` and
`request blocked by WAF`.

On a free install the destination form is turned off and reads **Not included in your
license.** beside its **Save** button. A destination saved earlier keeps receiving metrics, and
you can still delete it.

![The Export tab on a free install, with the tenant destination form turned off.](./images/captures-and-telemetry-export-free.png)

![The Export tab on a licensed install, with an OTLP destination, a stored header and a failed first push.](./images/captures-and-telemetry-export-licensed.png)

## Next

[26. Customize the console](customize-the-console.md) makes the console your team's own. For
depth, read [Request capture](../features/request-capture.md),
[Synthetic monitoring](../features/synthetic-monitoring.md) and
[Metrics export](../features/metrics-export.md).
