---
title: Alerts
description: "Get an email, chat message, PagerDuty incident or signed webhook call when a job fails or errors spike. Watch log volume and probes too."
sidebar:
  order: 20
capability_of: cron
covers:
  console: ["/admin/observability/errors/alerts"]
  api:
    - "DELETE /api/admin/cron/jobs/{id}"
    - "DELETE /api/admin/logging/alerts/{id}"
    - "GET /api/admin/cron/jobs/{id}"
    - "GET /api/admin/error-tracking/alert-settings"
    - "GET /api/admin/logging/alerts"
    - "GET /api/admin/synthetic-monitoring/probes"
    - "POST /api/admin/cron/jobs"
    - "POST /api/admin/cron/jobs/{id}/trigger"
    - "POST /api/admin/logging/alerts"
    - "PUT /api/admin/error-tracking/alert-settings"
    - "PUT /api/admin/logging/alerts"
    - "PUT /api/admin/synthetic-monitoring/probes/{id}/alert-channels"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with alerts by email. Slack, Discord, PagerDuty and signed webhook channels, a tenant's own error spike threshold and error events older than 30 days need a license with the `alerts-pro` feature. See [pricing](https://lyeve.com/pricing/).

Four features watch your instance and tell people when something breaks:

- a [scheduled job](scheduled-jobs.md) that keeps failing
- an [error](error-tracking.md) rate that spikes
- a [log](logs.md) volume that passes a limit
- an [uptime probe](synthetic-monitoring.md) that goes down

Each one sends its alert to the channels you set on it. A channel is a place
an alert goes, such as an email list or a Slack webhook. Email works on every
install. With `alerts-pro`, the same alert also reaches Slack, Discord,
PagerDuty or a webhook of yours. Your webhook can check that the alert came
from your instance.

:::caution[Beta]
The paid channels are in beta. They work as this page describes, and their
fields can still change before they are marked stable.
:::

:::tip[Best for]
- **A nightly export nobody watches.** Email the team when it fails three
  nights running, and again when it works.
- **An on-call rotation.** A failing job or a probe that goes down opens a
  PagerDuty incident, and the recovery resolves it.
- **The channel your team already reads.** Post error spikes and log floods
  to Slack or Discord.
- **Opening a ticket automatically.** Send a signed webhook to your incident
  tool, which can verify that it came from your instance.
:::

:::note[Use something else when]
- You want to react with logic of your own, such as retrying in another way.
  A [flow](flows.md) can start on the `cron.job.failed` event on every
  install.
- You want a message when content changes, not when something breaks.
  [Webhooks](webhooks.md) do that.
:::

## How it works

| What is watched | When it alerts | Where you set the channels | Who sets them |
|---|---|---|---|
| A scheduled job | After a number of failed runs in a row that you choose, from 1 to 100. The first run that works sends a recovery notice. | The job's `alerts` object | An admin of the job's tenant |
| Error spikes | When the tenant's error count over the last five minutes stands well above the six windows before it. At most one alert every 15 minutes per tenant. | `PUT /api/admin/error-tracking/alert-settings` | An admin of the tenant |
| Log volume | When the entries a rule watches pass its `max_count` within its window. At most once per `cooldown`. | Each rule's `channels` | A super admin |
| An uptime probe | When the probe raises an alert after repeated failures, three by default. The next passing run sends a recovery notice. | `PUT /api/admin/synthetic-monitoring/probes/{id}/alert-channels` | An admin of the probe's tenant |

Every alert also stays where its feature keeps it: the job's history, the
error alert list, the live log tail and the probe's alert list. Those need no
channel and no license.

| Channel | Field | Free or `alerts-pro` | What it receives |
|---|---|---|---|
| Email | `email` | Free | A message to up to 10 addresses, through the instance's [email](email.md). |
| Slack | `slack_url` | `alerts-pro` | `{"text": "..."}` on a Slack incoming webhook. |
| Discord | `discord_url` | `alerts-pro` | `{"content": "..."}` on a Discord webhook. |
| PagerDuty | `pagerduty_routing_key` | `alerts-pro` | An event on the PagerDuty Events API v2. |
| Your webhook | `webhook_url` | `alerts-pro` | A signed JSON body, described below. |

Every watched feature takes the same channel fields, so a setting you write
for one works on the others.

## In the console

Each watched feature has its own channel form in LyEve Console. Every form
has the same five fields: **Email**, **Slack webhook URL**,
**Discord webhook URL**, **HTTPS webhook URL** and **PagerDuty routing key**.

| What is watched | Where to open it |
|---|---|
| A scheduled job | **Operations > Scheduled jobs**. The job's form has **Failure alerts**, with **Alert after this many failures in a row**. |
| Error spikes | **Insight > Observability > Errors**, then **Spike alerts**. With `alerts-pro`, **Threshold** under **What counts as a spike** switches between **Default** and **Custom**. |
| Log volume | **Insight > Logs**, then **Volume alerts**. Each rule from **New rule** has its own **Channels**. |
| An uptime probe | **Insight > Observability > Synthetic monitoring**, then the bell button, **Notice channels**, on the probe's row. |

![The Spike alerts page with two addresses in Email and a Slack webhook URL typed in, above the empty Discord, HTTPS webhook and PagerDuty fields.](images/alerts.png)

## Try it

For the console steps, sign in to the console as a super admin. Only a super
admin sees **Scheduled jobs** in the menu. For the API steps, you need an
admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

Email needs a working [email](email.md) transport. Without one, the email
channel is skipped and everything else still works.

**1. Create a job that fails on every run and emails you after the second
failure.**

The job calls `https://httpbin.org/status/500`, a public test address that
always answers `500`.

<div class="paths">
<div data-path="console">

The console cannot run a job on demand, so this job runs every minute.

1. Open **Operations > Scheduled jobs** and choose **New job**.
2. Enter `always-fails` in **Name**.
3. Enter `* * * * *` in **Cron schedule**. That means every minute.
4. Enter `https://httpbin.org/status/500` in **Endpoint URL**.
5. Under **Failure alerts**, enter your address in **Email**.
6. Enter `2` in **Alert after this many failures in a row**.
7. Choose **Create**.

The job joins the list, and **Last run** reads **Never**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "always-fails",
        "schedule": "0 3 * * *",
        "endpoint": "https://httpbin.org/status/500",
        "alerts": {"email": ["you@example.com"], "failure_threshold": 2}
      }'
```

The answer is `201` with the new job:

```json
{"id": "4b98bf2a-edb4-4098-9112-0c9e3fe23fa1", "tenant_id": "default", "name": "always-fails", "schedule": "0 3 * * *", "endpoint": "https://httpbin.org/status/500", "enabled": true, "created_at": "2026-12-17T16:36:56.503243Z", "updated_at": "2026-12-17T16:36:56.503243Z", "alerts": {"email": ["you@example.com"], "failure_threshold": 2}, "consecutive_failures": 0}
```

Copy its `id` into `JOB_ID`. The schedule `0 3 * * *` runs once a day at
03:00, so the next step runs the job by hand.

</div>
</div>

**2. Let it fail twice.**

<div class="paths">
<div data-path="console">

Wait two minutes. The job runs at the start of each minute. After each
failed run, **Last run** shows a red cross beside the time.

</div>
<div data-path="api">

Run the job now, twice, a few seconds apart:

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs/$JOB_ID/trigger \
  -H "Authorization: Bearer $TOKEN"
```

Each answer is `202` with `{"message": "job triggered"}`. The run itself
takes a few seconds. Read the job afterward with
`GET /api/admin/cron/jobs/$JOB_ID`:

```json
{"last_status": "error", "consecutive_failures": 2, "alerts": {"email": ["you@example.com"], "failure_threshold": 2}}
```

`consecutive_failures` counts the failed runs since the last one that worked.
The answer also carries the job's other fields, as in step 1.

</div>
</div>

After the second failure the email arrives with the subject
`Cron job "always-fails" failed 2 runs in a row. The endpoint answered 500.`

**3. Check whether this install may add a paid channel.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Errors** and choose **Spike alerts**.
2. Look below **Email**. On an install without `alerts-pro`, a badge reads
   **Not included in your license**. The empty Slack, Discord, HTTPS webhook
   and PagerDuty fields below it take no input.
3. Open **Operations > Scheduled jobs**. Choose the pencil button on the
   `always-fails` row to edit the job.
4. Enter a Slack URL in **Slack webhook URL** and choose **Save**.

Without `alerts-pro`, the form shows **Not included in your license** with
**Your license does not include this. Nothing was changed.** With the
license, the job saves.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/error-tracking/alert-settings \
  -H "Authorization: Bearer $TOKEN"
```

On an install licensed for `alerts-pro` the answer is:

```json
{"channels": {}, "spike_min_count": null, "spike_z_score": null, "defaults": {"spike_min_count": 10, "spike_z_score": 2.5}, "licensed": true, "free_event_window_days": 30}
```

`licensed` is `false` on an install without `alerts-pro`. There, adding a
Slack URL to the job answers `402` naming `feature:alerts-pro`, and the job
keeps its email alert.

</div>
</div>

**4. Delete the job when you are done.**

<div class="paths">
<div data-path="console">

1. Choose the trash button on the `always-fails` row.
2. Choose **Delete** in the dialog.

The page says **Job deleted.** The schedule stops, and the run history is
deleted with the job.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/cron/jobs/$JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

## Alert on a failing job

Send `alerts` in the body of any route that creates or updates a job:
`POST` and `PUT` on `/api/admin/cron/jobs` and on `/api/admin/jobs`. For
example, this part of a body sends to email, Slack and PagerDuty after three
failures:

```json
{
  "alerts": {
    "email": ["ops@example.com"],
    "slack_url": "https://hooks.slack.com/services/T000/B000/XXXX",
    "pagerduty_routing_key": "R0123456789abcdef0123456789abcde",
    "failure_threshold": 3
  }
}
```

| Field | Meaning | Default |
|---|---|---|
| `email`, `slack_url`, `discord_url`, `webhook_url`, `pagerduty_routing_key` | The channels, described above. Any one is enough. | none |
| `failure_threshold` | Failed runs in a row before the alert, from 1 to 100. | `1` |

- A run fails when the endpoint answers `400` or above, or cannot be reached.
- Each channel hears once per streak of failures, not once per failed run.
  The first run that works sends the recovery notice to the same channels.
- An update that leaves `alerts` out keeps the job's current setting.
  `"alerts": null`, or an object naming no channel, removes them.

The line a chat channel receives reads
`Cron job "nightly-export" failed 3 runs in a row. The endpoint answered 500.`,
or `Cron job "nightly-export" recovered after 3 failed runs in a row.`

With `alerts-pro`, the same alert can go to a signed webhook of yours. Use
your endpoint's `https://` address in place of
`https://hooks.example.com/lyeve-alerts`. The address must resolve to a
public host, or the save answers `422`.

<div class="paths">
<div data-path="console">

1. Open **Operations > Scheduled jobs**. Choose **New job**, or the pencil
   button on a job's row.
2. Under **Failure alerts**, enter your endpoint's address in
   **HTTPS webhook URL**.
3. Enter the count in **Alert after this many failures in a row**.
4. Choose **Create**, or **Save** on an existing job.

A dialog, **Alert signing secret**, shows the secret the job signs its alerts
with. Copy it to your endpoint now, because it is not shown again. The next
failure that reaches the count posts a signed `cron.job.failed` call to the
address.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "always-fails",
        "schedule": "0 3 * * *",
        "endpoint": "https://httpbin.org/status/500",
        "alerts": {"webhook_url": "https://hooks.example.com/lyeve-alerts", "failure_threshold": 2}
      }'
```

The answer is `201`. These fields are the ones that matter here:

```json
{"alerts": {"webhook_url": "https://hooks.example.com/...erts", "webhook_signed": true, "failure_threshold": 2}, "alert_signing_secret": "d97eaa06..."}
```

- `alert_signing_secret` is the secret, 64 hex characters, in this answer
  only. Store it with your endpoint.
- `webhook_url` comes back masked, and `webhook_signed` says the job signs
  its calls.

The answer also carries the job's other fields, as in step 1. Copy its `id`
into `JOB_ID`. The schedule runs once a day, so run the job twice instead of
waiting two days. Each call answers `202`:

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs/$JOB_ID/trigger \
  -H "Authorization: Bearer $TOKEN"
```

After the second failed run, your endpoint gets:

```json
{"event": "cron.job.failed", "job_id": "ff562196-4361-4c7c-b59c-24cb30b5c80f", "job_name": "always-fails", "tenant_id": "default", "status_code": 500, "error": "endpoint returned 500", "consecutive_failures": 2, "time": "2026-12-17T16:38:35.85761Z"}
```

The first run that works sends `cron.job.recovered` to the same address.

</div>
</div>

[Verify a webhook alert](#verify-a-webhook-alert) shows how to check the
signature.

## Alert on an error spike

Each tenant sets where its spike alerts go.

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Errors** and choose **Spike alerts**.
2. Enter `ops@example.com` in **Email**. Separate several addresses with a
   comma or a new line.
3. Choose **Save**.

The page says **Spike alerts saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/error-tracking/alert-settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"channels": {"email": ["ops@example.com"]}}'
```

The answer is `200` with the setting, as `GET` on the same path returns it:

```json
{"channels": {"email": ["ops@example.com"]}, "spike_min_count": null, "spike_z_score": null, "defaults": {"spike_min_count": 10, "spike_z_score": 2.5}, "licensed": true, "free_event_window_days": 30}
```

A `null` threshold means the tenant uses the value in `defaults`.

</div>
</div>

| Field | Meaning | Free or `alerts-pro` |
|---|---|---|
| `channels` | The channels, described above. | Email free |
| `spike_min_count` | The fewest errors in a window that can count as a spike, from 1 to 1,000,000. Default `10`. | `alerts-pro` |
| `spike_z_score` | How many standard deviations above the earlier windows a count must stand, from 0.5 to 20. Default `2.5`. | `alerts-pro` |

- A field left out keeps what is stored, and `null` clears it. A cleared
  threshold goes back to the default.
- The check runs every minute and compares each tenant's errors on their own.
- The alert names the tenant, the count, the window and how far above the
  baseline it stands.

With `alerts-pro`, set a threshold of the tenant's own:

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Errors** and choose **Spike alerts**.
2. Under **What counts as a spike**, choose **Custom** in **Threshold**.
3. Enter `5` in **Minimum errors in a window**.
4. Enter `3` in **Z-score**.
5. Choose **Save**.

The page says **Spike alerts saved.**

A new **HTTPS webhook URL** saved on the same form first opens a
**Webhook signing secret** dialog, with the secret shown once. The field then
shows a **Signed** badge.

![The What counts as a spike card on the Spike alerts page, with Custom chosen in Threshold, 5 in Minimum errors in a window and 3 in Z-score.](images/alerts-threshold.png)

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/error-tracking/alert-settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"spike_min_count": 20, "spike_z_score": 3.5}'
```

The answer is `200`:

```json
{"channels": {"email": ["ops@example.com"]}, "spike_min_count": 20, "spike_z_score": 3.5, "defaults": {"spike_min_count": 10, "spike_z_score": 2.5}, "licensed": true, "free_event_window_days": 30}
```

A z-score of `30` answers `422` with
`spike_z_score must be null or a number from 0.5 to 20`. A new `webhook_url`
in `channels` adds `webhook_signing_secret` to the answer once. Sending the
masked URL back keeps the secret and answers none.

</div>
</div>

An operator can also send every tenant's spikes to one place with
`SLACK_WEBHOOK_URL` and `DISCORD_WEBHOOK_URL`, described on
[error tracking](error-tracking.md#settings). Those belong to the instance's
configuration and send on every install.

## Alert on log volume

A super admin writes the volume rules, and each rule carries its own
channels. A new install lists two starting rules: **ERROR entries** past
**100 in 5m**, which is on, and **All entries** past **10,000 in 1h**, which
is off.

<div class="paths">
<div data-path="console">

1. Open **Insight > Logs** and choose **Volume alerts**, then **New rule**.
2. Keep `ERROR` in **Level**.
3. Enter `100` in **Ceiling**, the entry count that fires the rule.
4. Enter `5m` in **Window**, the span the entries are counted over.
5. Leave **Tenant** empty to count every tenant's entries.
6. Under **Channels**, enter `ops@example.com` in **Email**.
7. Choose **Create**.

The rule joins the list. It reads **ERROR entries** under **Watches**,
**100 in 5m** under **Fires past** and **1 email** under **Channels**.

The **Cooldown** card below the list sets
**Quiet time after a rule fires**, such as `10m`. It has its own **Save**.

</div>
<div data-path="api">

`PUT` replaces every rule, so send each rule you want to keep:

```bash
curl -X PUT http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "thresholds": [{
          "id": "errors",
          "level": "ERROR",
          "max_count": 100,
          "window": "5m",
          "enabled": true,
          "channels": {"email": ["ops@example.com"]}
        }],
        "cooldown": "10m"
      }'
```

The answer is `200` with the rules as stored:

```json
{"thresholds": [{"id": "errors", "level": "ERROR", "max_count": 100, "window": "5m", "enabled": true, "channels": {"email": ["ops@example.com"]}}], "cooldown": "10m", "licensed": true}
```

</div>
</div>

- The rules are checked every minute in the background, whether or not
  anyone reads the volume.
- A rule keeps its `id` across writes, and a rule sent without one gets one.
- A rule with a `tenant_id` counts only that tenant's entries. One without
  counts every tenant's.
- Every firing also reaches the live log tail as an `ALERT` entry.

`POST /api/admin/logging/alerts` adds a single rule.
`GET`, `PUT` and `DELETE /api/admin/logging/alerts/{id}` handle one rule at a
time. `GET /api/admin/logging/alerts` answers `licensed` beside the rules. A
super admin reads every rule. A tenant admin reads only the rules scoped to
their own tenant, with each email address shortened.
[Logs](logs.md#watch-log-volume) covers the rule fields.

## Alert when a probe goes down

Each probe has its own channels. The steps use a probe named `Public site`.
Use the name of one of your probes.

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Synthetic monitoring**.
2. Choose the bell button, **Notice channels**, on the probe's row.
3. Enter `ops@example.com` in **Email**.
4. Choose **Save**.

</div>
<div data-path="api">

Look up the probe's id by its name:

```bash
PROBE_ID=$(curl -s http://localhost:3001/api/admin/synthetic-monitoring/probes \
  -H "Authorization: Bearer $TOKEN" \
  | jq -r '.[] | select(.name == "Public site") | .id')
```

Then set its channels:

```bash
curl -X PUT http://localhost:3001/api/admin/synthetic-monitoring/probes/$PROBE_ID/alert-channels \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": ["ops@example.com"]}'
```

The body is the channels object itself, or `null` to clear it. The answer is
`200`, the same as `GET` on the path returns:

```json
{"channels": {"email": ["ops@example.com"]}, "licensed": true}
```

</div>
</div>

When the probe raises an alert, the channels receive
`Probe "Public site" is down: 3 failed checks in a row.` The first passing
run after that resolves the alert and sends `Probe "Public site" recovered.`

## Rules every channel follows

- Every URL must be an absolute `https://` URL of at most 2,048 characters.
- A URL that points at a private, loopback or link-local address answers
  `422` when you save it. So does a name that resolves to one, or a name that
  does not resolve. Every delivery checks the address again.
- A PagerDuty routing key is the 32-character integration key of an Events
  API v2 integration.
- The URLs and the routing key are credentials. They are encrypted at rest
  and masked in every answer, keeping the host and the last four characters.
  Storing one needs `ENCRYPTION_KEY`.
- Email addresses are stored readable, so a privacy erasure request finds
  them.
- Sending a masked value back keeps the stored one, so a form that resends
  what it read changes nothing.
- A Slack, Discord, PagerDuty or webhook delivery that fails is retried once.
  A channel that still cannot be reached misses that alert. The other
  channels still receive theirs.

## Verify a webhook alert

The write that sets a new `webhook_url` answers its signing secret once.
It is `alert_signing_secret` on a job and `webhook_signing_secret` on the
other three. An unchanged URL keeps its secret, and a new URL gets a new one.
Each call to the webhook carries two headers:

| Header | Value |
|---|---|
| `X-Lyeve-Timestamp` | Unix seconds |
| `X-Lyeve-Signature` | `sha256=` and the hex HMAC-SHA256 of the timestamp, a `.` and the raw body, keyed with the signing secret |

To check a call:

1. Recompute the signature over the raw body before you parse it.
2. Compare it with the header in constant time.
3. Refuse a timestamp more than a few minutes old.

| `event` | Other fields |
|---|---|
| `cron.job.failed`, `cron.job.recovered` | `job_id`, `job_name`, `tenant_id`, `status_code`, `error`, `consecutive_failures`, `time` |
| `error_tracking.spike` | `tenant_id`, `count`, `baseline_mean`, `baseline_stddev`, `z_score`, `window_start`, `window_end`, `top_fingerprint`, `top_fingerprint_count`, `sample`, `detected_at` |
| `logging.volume.exceeded` | `rule_id`, `level`, `tenant_id`, `plugin`, `window`, `count`, `max_count`, `exceeded_by`, `time` |
| `synthetic.probe.down`, `synthetic.probe.recovered` | `probe_id`, `probe_name`, `probe_type`, `tenant_id`, `consecutive_failures`, `error`, `time` |

A job, log or probe event leaves out a field with no value. A spike event
always carries every field.

## PagerDuty incidents

A failing job and a probe that goes down each open one incident, and their
recovery resolves it. An error spike opens one incident per tenant, and a log
volume rule one per rule. Repeated alerts fold into the open incident.
Resolve spike and log volume incidents in PagerDuty.

## A license from before Alerts Pro

A license bought when these alerts covered scheduled jobs alone may carry the
name `cron-pro`. The engine accepts `cron-pro` as `alerts-pro`, so that
license opens every channel on this page. A license issued now carries
`alerts-pro` in its place.

## If the license lapses

Channels set while the license was active keep sending, so you keep hearing
about problems. These changes stay free:

- changing the email list
- removing a channel
- clearing a threshold
- sending back the stored setting

Adding or changing a Slack, Discord, PagerDuty or webhook channel, or setting
a spike threshold, needs `alerts-pro` again. Error event reads go back to the
last 30 days, and the lapse deletes nothing. A super admin can also withhold
`alerts-pro` from one tenant, as
[Tenants](tenants.md#choose-what-each-tenant-may-use) describes. That tenant
then meets the same `402`.

## Errors

| Status | Message | Cause |
|---|---|---|
| `402` | `payment_required`, naming `feature:alerts-pro` | The request adds or changes a paid channel or a spike threshold without `alerts-pro`. Nothing is stored. |
| `422` | `invalid alerts: failure_threshold must be between 1 and 100` | A job's threshold is out of range. |
| `422` | `invalid alert channels: at most 10 email recipients` | Too many addresses. |
| `422` | `invalid alert channels: "<value>" is not an email address` | An address does not parse. |
| `422` | `invalid alert channels: slack_url must be an absolute https:// URL` | A URL is not `https://`. The message names the field. |
| `422` | `invalid alert channels: webhook_url must point to a public address this engine sends to` | The URL points at a private address, or its name does not resolve. |
| `422` | `invalid alert channels: pagerduty_routing_key must be the 32 character key of an Events API v2 integration` | The routing key has the wrong shape. |
| `422` | `... is a masked value that is not stored here, so send the whole value` | A masked value that does not match the stored one. |
| `422` | `spike_min_count must be null or a whole number from 1 to 1000000`, `spike_z_score must be null or a number from 0.5 to 20` | A spike threshold is out of range. |
| `503` | `alert channels other than email cannot be stored right now` | The instance has no `ENCRYPTION_KEY`. Email still saves. |

With the [web application firewall](web-application-firewall.md) on, a URL
with a private IP address written in it can answer `403` with
`request blocked by WAF` before these checks run.

A malformed field answers `422` before the license is read, so fix the
fields first. The check that a URL reaches a public address runs after the
license check. The 402 body in full:

```json
{"error": "payment_required", "plugin": "cron", "feature": "feature:alerts-pro", "upgrade_url": ""}
```

`plugin` names the feature that answered: `cron`, `error-tracking`, `logging`
or `synthetic-monitoring`.

## Related

- [Scheduled jobs](scheduled-jobs.md): schedules, runs, history and the
  `cron.job.failed` event.
- [Error tracking](error-tracking.md): grouping, triage and the spike check.
- [Logs](logs.md): volume rules and the live tail.
- [Synthetic monitoring](synthetic-monitoring.md): probes and their alerts.
- [Email](email.md): the transport the email channel sends through.
