---
title: "23. Logs, errors and alerts"
description: "Find one request in the log, follow the live log, get an alert when log volume climbs, triage a recorded failure and choose where error spike alerts go."
sidebar:
  order: 23
covers:
  console:
    - "/admin/logs"
    - "/admin/logs/alerts"
    - "/admin/observability/log-tail"
    - "/admin/observability/errors"
    - "/admin/observability/errors/alerts"
  api:
    - "GET /api/admin/logs/search"
    - "GET /api/admin/logs/stream"
    - "PUT /api/admin/logging/alerts"
    - "POST /api/admin/error-tracking/codes"
    - "POST /api/admin/error-tracking/events/stack"
    - "GET /api/admin/error-tracking/alerts"
    - "POST /api/admin/error-tracking/alerts/{id}/resolve"
    - "PUT /api/admin/error-tracking/alerts/{id}/assignee"
    - "PUT /api/admin/error-tracking/alert-settings"
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install, with alerts by email. Slack, Discord, PagerDuty and HTTPS webhook alerts, and a tenant's own error spike threshold, need a license with the `alerts-pro` feature. See [pricing](https://lyeve.com/pricing/).

In this lesson you trace one request through the log and watch the log as it is written. Then
you set up the alerts that tell you something is wrong before a reader does.

Sign in as a super admin. The API steps need the session token from [lesson 1](run-lyeve.md)'s
sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again when a call answers `401`.
[Lesson 22](tenants-and-costs.md) is the one before this.

## Find one request in the log

Every request is logged with a request ID. The engine makes one up, or keeps the one you send in
`X-Request-ID`. Send a read of the trips with an ID of your own:

```bash
curl -s -o /dev/null http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Request-ID: tutorial-trips-1"
```

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Logs**.
2. Under **Entries**, type `tutorial-trips-1` in the search box. The list narrows as you type to
   one **INFO** entry whose message reads `request`.
3. To see one level only, pick it in the box beside the search, which reads **All levels**. The
   level badges under **Volume and levels**, such as **ERROR**, do the same.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/logs/search?request_id=tutorial-trips-1" \
  -H "Authorization: Bearer $TOKEN"
```

The entry's `fields` hold the method, the route, the status and how long it took, such as
`"method": "GET"`, `"status": 200` and `"duration_ms": 2`. A request reaches the search a few
seconds after it is answered, so search again if `results` is empty.

</div>
</div>

The search box also finds a trace ID, or words in a message. **Volume and levels** at the top
shows the **Volume (24h)**, the **Default level** and the **Sinks** the log is shipped to.
[Find a line](../features/logs.md#find-a-line) lists every filter.

![The Logs page searched for the request ID tutorial-trips-1, with one INFO entry.](./images/logs-and-errors-search.png)

## Follow the live log

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** and choose the **Live log tail** tab. The badge beside
   the heading reads **Connected**.
2. Keep **INFO** as the lowest level shown, or pick another one beside **Pause**.
3. Type `tutorial-trips` in **Keyword** and press Enter. The keyword is matched in each line's
   message and its fields, such as the request ID.
4. Send the read from the last section again, with `X-Request-ID: tutorial-trips-2`. Its line
   appears at once.

**Pause** holds the list still while you read. The lines that arrive meanwhile join the list
when you choose **Pause** again. **Clear** empties the list.

</div>
<div data-path="api">

Start with the lines the engine still holds, and press Ctrl+C to stop:

```bash
curl -N "http://localhost:3001/api/admin/logs/stream?min_level=INFO&from_head=true" \
  -H "Authorization: Bearer $TOKEN"
```

Each line arrives as an `event: log` with the entry as JSON. Add `&keyword=tutorial-trips` to keep
only the lines that hold that word.

</div>
</div>

![The live log tail connecting, filtering on a keyword, and a new line arriving when a trip is read.](./media/logs-and-errors-live-tail.mp4)

## Get an alert when log volume climbs

A volume rule watches one level, or every level, and counts its entries over a window. Every rule
is checked once a minute. A fresh install has two rules. The rule on **ERROR** entries past 100
in 5 minutes is on. The rule on all entries past 10,000 in an hour is off. Neither notifies anyone
until you give it a channel. A rule that fires still adds an `ALERT` entry to the live log tail
and a warning to the log. Only a super admin writes rules.

<div class="paths">
<div data-path="console">

1. On **Insight** > **Logs**, choose **Volume alerts**, then **New rule**.
2. Pick `WARN` in **Level**. Enter `500` in **Ceiling** and keep `5m` in **Window**.
3. Leave **Tenant** and **Plugin** empty to count every entry, and keep **On**.
4. Under **Channels**, enter your address in **Email** and choose **Create**. The new row reads
   **WARN entries**, **500 in 5m**, **On** and **1 email**.

The pencil and trash buttons on a row edit or delete that rule. **Cooldown** below the
list sets the **Quiet time after a rule fires**, `10m` on a fresh install, with its own **Save**.

</div>
<div data-path="api">

`PUT` replaces every rule and the cooldown at once. Read them first, then send them back with
your rule added:

```bash
curl http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN"

curl -X PUT http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"thresholds": [
        {"id": "<ERROR rule id>", "level": "ERROR", "max_count": 100, "window": "5m", "enabled": true, "channels": {}},
        {"id": "<all entries rule id>", "level": "", "max_count": 10000, "window": "1h", "enabled": false, "channels": {}},
        {"level": "WARN", "max_count": 500, "window": "5m", "enabled": true, "channels": {"email": ["ops@example.com"]}}
      ], "cooldown": "10m"}'
```

Copy each `id` from the answer to the `GET`. A rule you leave out of the `PUT` is deleted.

</div>
</div>

![Opening New rule on Volume alerts, setting the level, ceiling and window, adding an email channel and creating the rule.](./media/logs-and-errors-volume-rule.mp4)

![Volume alerts with the two rules a fresh install has and the WARN rule with one email channel.](./images/logs-and-errors-volume-alerts.png)

## Triage a failure

Error tracking groups recorded failures by where they came from. To have one to look at, register
a code and send an event. Both are API calls:

```bash
curl -X POST http://localhost:3001/api/admin/error-tracking/codes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "TRIP_IMPORT_FAILED", "title": "Trip import failed", "severity": "ERROR", "category": "network"}'
```

Copy the `id` from the answer into `CODE_ID`, then send the event:

```bash
curl -X POST http://localhost:3001/api/admin/error-tracking/events/stack \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"error_code_id": "'"$CODE_ID"'", "endpoint": "/imports/trips", "message": "Feed timed out", "http_status": 504, "stack_trace": "main.importTrips()\n\t/app/import/trips.go:42"}'
```

The answer is `201` with the event's `source_file` (`/app/import/trips.go`), its `source_line`
(`42`) and a `fingerprint`. Events with the same fingerprint are one failure.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** > **Errors** and choose **Open** above the **Failures**
   list. The row reads **Trip import failed** with **Still happening**, `Feed timed out` and
   `/app/import/trips.go:42`.
2. Choose **Assign** on the row, the button with a person and a plus. Enter `Dana` in
   **Assignee** and choose **Save**. The row reads **Assigned to Dana**.
3. Once the cause is fixed, choose **Resolve** on the row, the button with a check in a circle.
   The failure leaves **Open** and shows under **Resolved**.

**Acknowledge**, the button with two checks, marks a failure as seen. **Ignore**, the crossed-out
eye, keeps it out of **Open** when it happens again. **Recent events** below lists the latest
events with their endpoint and status.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/error-tracking/alerts?status=open" \
  -H "Authorization: Bearer $TOKEN"
```

Copy the failure's `id` into `ALERT_ID`, then assign it and resolve it:

```bash
curl -X PUT http://localhost:3001/api/admin/error-tracking/alerts/$ALERT_ID/assignee \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"assignee": "Dana"}'

curl -X POST http://localhost:3001/api/admin/error-tracking/alerts/$ALERT_ID/resolve \
  -H "Authorization: Bearer $TOKEN"
```

The first answers `{"assigned_to":"Dana"}` and the second `{"status":"resolved"}`.

</div>
</div>

**Assignee** takes a name, an email address or a user ID. On an install that masks personal
data, an address shows as `[redacted-email]`, so a name reads better there.

![Failures filtered to Open, with the trip import failure still happening and assigned to Dana.](./images/logs-and-errors-failures.png)

![Filtering Failures to Open, assigning the trip import failure and resolving it.](./media/logs-and-errors-triage.mp4)

The next matching event opens a resolved failure again. Send the event once more, and the
failure is back under **Open** with **Seen** at 2.

## Choose where spike alerts go

A spike is a sudden rise in a tenant's errors over the windows before it. A spike is always
logged. Each tenant chooses which channels also hear about it, at most once every fifteen minutes.

<div class="paths">
<div data-path="console">

1. On **Errors**, choose **Spike alerts**.
2. Under **Where alerts go**, enter your address in **Email**.
3. With `alerts-pro`, choose **Custom** in **Threshold** under **What counts as a spike**. Enter
   `20` in **Minimum errors in a window** and `3.5` in **Z-score**.
4. Choose **Save**. The page says **Spike alerts saved.**

By default, a window is a spike when it has at least 10 errors and its z-score against earlier
windows is above 2.5. A new **HTTPS webhook URL** opens a **Webhook signing secret** dialog once,
with the secret to copy.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/error-tracking/alert-settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"channels": {"email": ["ops@example.com"]}}'
```

With `alerts-pro`, add `"spike_min_count": 20` and `"spike_z_score": 3.5` to set a threshold of
the tenant's own. Send `null` for both to go back to the default.

</div>
</div>

On a free install the Slack, Discord, HTTPS webhook and PagerDuty fields are turned off, under a
badge that reads **Not included in your license**. A channel set before keeps sending. **Threshold**
gives way to a line that says **This tenant uses the default threshold.**

![Spike alerts on a free install, with an email address, the other channels turned off under Not included in your license, and the default threshold line.](./images/logs-and-errors-spike-alerts-free.png)

![Spike alerts on an install licensed for alerts-pro, with an email address and a custom threshold of 20 errors and a z-score of 3.5.](./images/logs-and-errors-spike-alerts-licensed.png)

## Next

[24. Performance](performance.md) finds what is slow. For depth, read
[Logs](../features/logs.md), [Error tracking](../features/error-tracking.md) and
[Alerts](../features/alerts.md).
