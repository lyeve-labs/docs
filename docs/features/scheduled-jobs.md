---
title: Scheduled jobs
description: Call an HTTP endpoint of yours on a cron schedule, run a job by hand, and read the outcome of every run.
sidebar:
  order: 19
covers:
  console: ["/admin/jobs"]
  api:
    - "DELETE /api/admin/cron/jobs/{id}"
    - "GET /api/admin/cron/jobs"
    - "GET /api/admin/cron/jobs/{id}"
    - "GET /api/admin/cron/jobs/{id}/history"
    - "POST /api/admin/cron/jobs"
    - "POST /api/admin/cron/jobs/{id}/disable"
    - "POST /api/admin/cron/jobs/{id}/enable"
    - "POST /api/admin/cron/jobs/{id}/trigger"
    - "PUT /api/admin/cron/jobs/{id}"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with email alerts for a failing job. Slack, Discord, PagerDuty and webhook alerts need a license with the `alerts-pro` feature. See [pricing](https://lyeve.com/pricing/).

A scheduled job calls a URL of yours on a timetable. A cron schedule is a
short expression such as `0 2 * * *` that names when to run. On each tick
the job sends a `POST` with a JSON body you choose. It records whether the
call worked, how long it took and what went wrong. Jobs belong to a tenant.
When the engine runs as several replicas, each tick fires once, never once
per replica.

:::tip[Best for]
- **Starting nightly work in your own service.** Call your export or cleanup
  endpoint at 02:00 every day.
- **Rebuilding a static site.** Post to your host's build hook every hour, so
  entries scheduled to publish appear on the site.
- **Heartbeats.** Post to a monitoring service's heartbeat URL every five
  minutes, so you hear about it when the calls stop.
- **A fixed message on a timetable.** Send the same JSON to a partner's
  endpoint every Monday morning.
:::

:::note[Use something else when]
- The work happens inside LyEve: reading or writing entries, branching, or
  shaping what you send. A [flow](flows.md) with a cron trigger does that. See
  [Scheduled job or flow](#scheduled-job-or-flow).
- You want a call when content changes rather than on a clock. A
  [webhook](webhooks.md) does that.
:::

## Scheduled job or flow

Both run on a cron schedule. Choose by what has to happen on each tick.

| | Scheduled job | Flow with a cron trigger |
|---|---|---|
| What a tick does | One `POST` to one URL with a fixed JSON body | Any steps: read and write entries, branch, loop, call outside APIs, send email |
| Calling a URL outside the instance | Free | Needs the `flow-pro` feature for the `http.request` node |
| Retries | Built in, see [What a run does](#what-a-run-does) | Set on each request node with `retries` |
| Time zone | The engine's time zone | Any IANA zone you name, UTC by default |
| Schedule | Five fields, or six with seconds, at most once a minute | Five or six fields, or a descriptor such as `@hourly` |
| What a run records | Status, HTTP status code, duration, error | Every step's input, output, timing and error |
| Counts toward the free limit of 20 flows | No | Yes |

Pick a scheduled job when your own service does the work and only needs to be
told when. Pick a flow when the work is in LyEve's content or needs several
steps. See [flows](flows.md#how-a-flow-works).

## In the console

Sign in to LyEve Console as a super admin and open **Operations > Scheduled
jobs**. The table lists each job's **Name**, **Schedule**, **Endpoint**,
**Status** and **Last run**.

- The search box finds a job by name, schedule or endpoint.
- **All**, **Enabled** and **Disabled** narrow the list by status.
- The pencil button on a row edits the job, and the trash button deletes it.
- **New job** opens a form with **Name**, **Description**, **Cron schedule**,
  **Endpoint URL**, **JSON payload (optional)** and an **Enabled** switch.
  While **Enabled** is on, the job runs on its schedule.
- Under **Failure alerts**, the same form takes the alert channels and **Alert
  after this many failures in a row**.

![The Scheduled jobs page with two jobs that have not run yet: nightly-export, enabled, every day at 02:00, and weekly-partner-feed, disabled, every Monday at 08:00.](images/scheduled-jobs.png)

## Try it

For the console steps, you are signed in to LyEve Console as a super admin.
For the API steps, you need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.
Replace the endpoint with a public URL of yours that accepts a `POST`. A
request inspector works well, because you can watch the calls arrive.

**1. Create a job that runs every day at 02:00.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Scheduled jobs** and choose **New job**.
2. Enter `nightly-export` in **Name**.
3. Enter `0 2 * * *` in **Cron schedule**.
4. Enter your URL in **Endpoint URL**.
5. Enter `{"format": "csv"}` in **JSON payload (optional)**.
6. Leave **Enabled** on and choose **Create**.

The job joins the list as **Enabled**, and its **Last run** reads **Never**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "nightly-export",
        "schedule": "0 2 * * *",
        "endpoint": "https://hooks.example.com/export",
        "payload": {"format": "csv"}
      }'
```

The answer is `201` with the job. `id` is the job's id, which the next steps
use.

```json
{
  "id": "df20e64f-e413-4804-a8a2-cc679ee3d7b8",
  "tenant_id": "default",
  "name": "nightly-export",
  "schedule": "0 2 * * *",
  "endpoint": "https://hooks.example.com/export",
  "payload": {"format": "csv"},
  "enabled": true,
  "created_at": "2026-12-19T06:02:47.430273Z",
  "updated_at": "2026-12-19T06:02:47.430273Z",
  "consecutive_failures": 0
}
```

</div>
</div>

**2. Run it now instead of waiting for 02:00.** Only the API runs a job on
demand: console v0.35.0 has no button for it. If you took the console path,
get a token for your console account as
[Sign in](../getting-started/quickstart.md#3-sign-in) shows. Then look up the
job's id by its name and trigger the job:

```bash
JOB_ID=$(curl -s http://localhost:3001/api/admin/cron/jobs \
  -H "Authorization: Bearer $TOKEN" \
  | jq -r '.data[] | select(.name == "nightly-export") | .id')

curl -X POST http://localhost:3001/api/admin/cron/jobs/$JOB_ID/trigger \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `202` with `{"message": "job triggered"}`. The call runs in the
background, and your endpoint receives `{"format": "csv"}` within a few
seconds.

**3. Read the run.**

<div class="paths">
<div data-path="console">

Reload **Operations > Scheduled jobs**. **Last run** on the job's row shows
when the job last ran. A check marks a run that worked, and a cross marks
one that failed. Console v0.35.0 shows no status code or error, so read
those with the API.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/cron/jobs/$JOB_ID/history \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the job's runs, newest first:

```json
[
  {
    "id": "132644ef-27b4-4c8a-86d7-f7e2c66037e6",
    "job_id": "df20e64f-e413-4804-a8a2-cc679ee3d7b8",
    "tenant_id": "default",
    "status": "ok",
    "status_code": 200,
    "duration_ms": 1252,
    "started_at": "2026-12-19T06:02:47.448013Z",
    "finished_at": "2026-12-19T06:02:48.700719Z"
  }
]
```

`status_code` is the code your endpoint answered. A run that failed has
`"status": "error"` and the reason in `error_message`, such as
`endpoint returned 404`.

</div>
</div>

**4. Pause the schedule.**

<div class="paths">
<div data-path="console">

1. Choose the pencil button on the job's row. The **Edit nightly-export**
   form opens.
2. Turn **Enabled** off and choose **Save**.

The row's status reads **Disabled**. To resume, turn **Enabled** on again.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs/$JOB_ID/disable \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the job, now with `"enabled": false`. A
`POST` to `/api/admin/cron/jobs/$JOB_ID/enable` turns it back on.

</div>
</div>

## Write a schedule

A five-field expression is `minute hour day-of-month month day-of-week`:

| Expression | Runs |
|---|---|
| `0 2 * * *` | Every day at 02:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1` | Every Monday at 09:00 |
| `0 0 1 * *` | At midnight on the first of each month |

A six-field expression adds seconds in front, such as `30 0 9 * * *` for
09:00:30 every day. A schedule that would fire more than once a minute is
refused. So is a descriptor such as `@hourly`.

Times are read in the engine's time zone. The engine's container image runs
in UTC unless you set the `TZ` variable on the engine.

## What a run does

Each run sends `POST <endpoint>` with `Content-Type: application/json`. The
body is the job's payload, or empty when the job has no payload.

- An answer below `400` marks the run `ok` and records the status code.
- An answer of `400` or above marks the run `error`. `error_message` names
  the code, such as `endpoint returned 404`.
- A call that gets no answer also marks the run `error`, with `status_code`
  `0` and the reason in `error_message`. A host name that does not resolve is
  one such call.
- A refused or dropped connection, a `429` or a `5xx` is retried up to three
  times, waiting longer each time.
- Each attempt times out after 30 seconds, and a run gives up after 60.
- A call to a private, loopback or link-local address fails. Point jobs at a
  public address.
- A run reads at most 64 KiB of the endpoint's answer, then closes the
  connection.

Each instance sends at most 64 scheduled runs at once, and at most 16 of them
for one tenant. A run that finds no free slot waits for one. When the job's
next run comes due first, the waiting run is recorded with the status
`skipped` and never sent. A skipped run does not count as a failure and
publishes no event. A run you start by hand does not wait for a slot.

Once a job has run, the job itself carries `last_run_at` and `last_status`,
which reads `ok`, `error` or `skipped`.
`consecutive_failures` counts the failed runs since its last success. Run
history is kept for 30 days. Deleting a job deletes its history at once.

## React when a run fails

On every install, each failed run publishes the `cron.job.failed` event. A
[flow](flows.md) can act on it, for example to open a ticket. Give the flow an
event trigger of `kind: system` with that event name. The event's data holds
these fields:

- `job_id`, `job_name` and `tenant_id` name the job.
- `execution_id` is the `id` of the run in the job's history.
- `status_code` is the code your endpoint answered, or `0` when it gave no
  answer.
- `error` is the reason the run failed.
- `attempt` is the run's place in the current streak of failures, `1` for the
  first.
- `time` is when the run finished, in RFC 3339.

## Get told when a job keeps failing

A job can email people once it fails a number of runs in a row. It sends a
recovery notice when it works again. Both work on every install. With
`alerts-pro` it can also post to Slack or Discord, open a PagerDuty incident
or call a signed webhook. The `alerts` object goes in the job's body. Channels
set while a license covered them keep firing after it lapses. See
[Alerts](alerts.md).

## Change or remove a job

`PUT /api/admin/cron/jobs/{id}` replaces the job. Send `name`, `schedule` and
`endpoint` every time, along with each optional field you want to keep:

- A `PUT` that leaves out `description` or `payload` clears it.
- A `PUT` that leaves out `enabled` turns the job on.
- A `PUT` that leaves out `alerts` keeps the stored channels.

`DELETE` removes the job and its history and answers `204`. A changed or
deleted job takes effect without a restart, on every replica.

In the console, the pencil button on a job's row opens its form. If you clear
**JSON payload (optional)** there, each run sends an empty JSON object. The
trash button asks **Delete nightly-export?**, because the job's run history
goes with it. Choose **Delete** to confirm.

## Errors

The ones you are most likely to meet:

- `409` when another job in the tenant already has that `name`.
- `422` with `invalid cron expression: <reason>` when the schedule does not parse.
- `422` when the schedule fires more than once a minute.
- `413` when the payload is over 64 KiB.

<details>
<summary>Every error the job routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON` | The body is not JSON, or has a top-level field the job does not take. |
| `400` | `invalid input` | `name`, `schedule` or `endpoint` is missing. |
| `400` | `reqparse: invalid UUID for parameter "id": <reason>` | The id in the path is not a UUID. |
| `402` | `payment_required` | Adding or changing a Slack, Discord, PagerDuty or webhook channel without `alerts-pro`. See [Alerts](alerts.md). |
| `404` | `failed to get cron job`, or `failed to update cron job` and the like | No job with that id in your tenant. |
| `409` | `failed to create job` | Another job in the tenant has that `name`. |
| `413` | `payload exceeds maximum size: payload is <n> bytes, maximum is 65536 bytes` | The payload is over 64 KiB. |
| `422` | `invalid cron expression: <reason>` | The schedule does not parse, or is a descriptor such as `@hourly`. |
| `422` | `schedule interval <interval> is below minimum 1m0s; sub-minute dispatch is not allowed` | The schedule fires more than once a minute. |
| `422` | `endpoint must be an absolute http:// or https:// URL` | The endpoint is relative or uses another scheme. |
| `422` | `endpoint must include a host` | The endpoint has no host. |
| `422` | `invalid alerts: ...` or `invalid alert channels: ...`, such as `invalid alerts: failure_threshold must be between 1 and 100` | An `alerts` value breaks a rule on [Alerts](alerts.md#errors). The message names the field. |
| `503` | `alert channels other than email cannot be stored right now` | A Slack, Discord, PagerDuty or webhook channel on an instance without `ENCRYPTION_KEY`. |

</details>

## Settings

Scheduled jobs have no settings of their own. If you set `LYEVE_PLUGINS` to
choose which features start, include `cron` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The `/api/admin/cron/jobs` routes need the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) with the `jobs:read` or `jobs:write`
grant can call them too.

<details>
<summary>Job routes</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/cron/jobs` | The tenant's jobs as `{"data": [...], "total_count": n, "limit": l, "offset": o}`. `limit` defaults to 50, at most 500. |
| `GET` | `/api/admin/cron/jobs/{id}` | One job. |
| `POST` | `/api/admin/cron/jobs` | Create a job: `name`, `schedule`, `endpoint`, optional `description`, `payload`, `enabled` (default `true`) and `alerts`. Answers `201`. |
| `PUT` | `/api/admin/cron/jobs/{id}` | Replace a job. Send every field you want to keep. |
| `DELETE` | `/api/admin/cron/jobs/{id}` | Delete a job and its history. Answers `204`. |
| `POST` | `/api/admin/cron/jobs/{id}/trigger` | Run the job now. Answers `202`. |
| `POST` | `/api/admin/cron/jobs/{id}/enable` | Turn the schedule on. Answers `200` with the job. |
| `POST` | `/api/admin/cron/jobs/{id}/disable` | Turn the schedule off. Answers `200` with the job. |
| `GET` | `/api/admin/cron/jobs/{id}/history` | The job's runs as a list, paginated with `limit` and `offset`. |

The instance also serves `/api/admin/jobs` and `/api/admin/jobs/{id}` with
`GET`, `POST`, `PUT` and `DELETE`, for super admins only. These differ from
the routes above:

- The list is a plain array of every job, unless you send `limit`.
- The list takes `q`, which searches name, description, schedule and endpoint
  without regard to case, and `status`, which is `enabled` or `disabled`. A
  `q` over 200 characters, or another status, answers `400`.
- `PUT` changes only the fields you send.
- A missing `name`, `schedule` or `endpoint` answers `400` with
  `name, schedule, and endpoint are required`.

</details>

## Related

- [Flows](flows.md): scheduled work that runs inside LyEve, step by step.
- [Webhooks](webhooks.md): a call to your URL when content changes.
- [Admin tokens](../how-to/admin-tokens.md): call the job routes from a script.
