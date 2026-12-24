---
title: Event replay
description: "Keep a log of every content change and publish a past window again. Webhooks, flows and other listeners catch up after an outage."
sidebar:
  order: 28
covers:
  console: ["/admin/events"]
  api: ["GET /api/admin/events", "GET /api/admin/events/replay", "GET /api/admin/events/replay/{id}", "POST /api/admin/events/prune", "POST /api/admin/events/replay"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `events` feature. See [pricing](https://lyeve.com/pricing/).

Event replay keeps a log of every entry created, updated or deleted, with its
fields. A listener is anything that reacts to a content change, such as a
webhook or a flow. When a listener missed changes, you pick a start time.
LyEve then publishes the logged events from that time again, and each
listener runs as if the events had just happened.

:::tip[Best for]
- **Catching up a receiver that was down.** A webhook endpoint was offline
  longer than its retries lasted, and replay sends the missed window.
- **Backfilling a new integration.** A webhook or broker consumer added today
  gets the last week of changes.
- **Rebuilding something that listens.** A search index or cache fed by
  content events is filled again from the log.
- **Auditing what changed.** The log lists each change with its fields and
  tenant, newest first.
:::

:::note[Use something else when]
- One delivery to one webhook failed. Retry it or replay its dead letter on
  [Webhooks](webhooks.md), which touches nothing else.
- You want changes as they happen. [Webhooks](webhooks.md),
  [message broker events](message-broker-events.md) and [realtime](realtime.md)
  push them live.
:::

## In the console

Open **Insight > Events**. Three counters sit at the top:

- **Recorded** is the number of events in the log.
- **With errors** counts the events on the current page of the log whose
  publish recorded an error.
- **Replays** is the number of replay runs so far.

To replay:

1. Under **Replay**, pick a day in **Replay from**, then type the hour and
   minute beside it. The time is in your browser's time zone.
2. Type a name in **Run name**. A later run under the same name skips the
   events this name already replayed. Left empty, the run takes one shared
   name, listed as **Shared name**.
3. Leave **Rehearse without publishing** ticked and choose **Rehearse**. A
   rehearsal counts the events in the window and publishes nothing.
4. Untick **Rehearse without publishing**. The button now reads **Replay**.
5. Choose **Replay**. A dialog names the start time and the run name, because
   nothing undoes a replay. Choose **Replay** in the dialog, and every
   listener gets the events.

The form keeps **Replay from**, **Run name** and the checkbox after each run.

Each run is listed under the form with its **Started** time, **Run name**,
**Status**, **Progress** and **Result**. A rehearsal carries a **rehearsal**
badge. **Published** lists the log, with a search box and a choice between
**All** and **With errors**.

![The Events page with its three counters, the Replay form, one completed search-rebuild rehearsal of 26 events and the newest logged events.](images/event-replay.png)

## How it works

| Part | What it does |
|---|---|
| **Log** | Every create, update and delete is stored from the moment the feature runs, with its fields, content type, tenant and time. Content type changes are logged too, under the content type `sys_schemas`. Nothing earlier can be replayed. |
| **Replay run** | Takes the logged events from a start time, oldest first, and publishes each one again in the tenant it came from. |
| **Run name** | The name you give a run, sent as `handler` in the API. A later run under the same name skips every event that name already replayed. |

A replay publishes to everything that listens to content changes: webhooks,
flows, message broker events, realtime clients and the email triggers. It does
not write the events back into the log, so a second replay does not see
copies.

## Try it

For the console steps, you are signed in to LyEve Console as an admin.
For the API steps, you need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

The log holds only changes made while the feature runs. If it is empty,
create or edit an entry first.

**1. Read the newest entries of the log.**

<div class="paths">
<div data-path="console">

Open **Insight > Events**. **Published** lists the log, newest first. Each row
shows when the event was published, its **Topic**, **Type**, **Source** and
**Content type**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/events?limit=1" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "data": [
    {
      "id": "5071c29d-dba9-4b19-a6c9-08ff519564f4",
      "source": "hookbus",
      "topic": "cms.tenant.default.replay_note.after_create",
      "schema_name": "replay_note",
      "event_type": "after_create",
      "payload": {
        "id": "cc3349ed-23af-4de6-a76f-ede874788c55",
        "title": "Note Three"
      },
      "published_at": "2026-12-19T06:19:56.088168Z",
      "tenant_id": "default"
    }
  ],
  "limit": 1,
  "offset": 0,
  "total_count": 444
}
```

Each event has these fields:

- `schema_name` is the content type, and `event_type` is the change.
- `payload` holds the entry's fields after the change.
- `published_at` is when the change happened.
- `total_count` is the number of events in the log.

</div>
</div>

Pick a time from before the outage as your start time. The samples below
start at `2026-12-19T06:19:55Z`, and three entries were created after it.

**2. Count what a replay from that time would send, without sending it.**

<div class="paths">
<div data-path="console">

Under **Replay**, pick the day in **Replay from** and type the hour and
minute beside it. Type `search-rebuild` in **Run name**. Leave
**Rehearse without publishing** ticked and choose **Rehearse**. A banner reads
**Rehearsal started**.

</div>
<div data-path="api">

Set `since` to your start time, in RFC 3339 form. `dry_run: true` makes the
run a rehearsal.

```bash
curl -i -X POST http://localhost:3001/api/admin/events/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"since": "2026-12-19T06:19:55Z", "handler": "search-rebuild", "dry_run": true}'
```

The answer is `202 Accepted`. These are its status line, its `Location`
header and its body. The other headers are left out.

```text
HTTP/1.1 202 Accepted
Location: /api/admin/events/replay/0c4503fb-4034-4e57-80e1-1a5edc856bfa

{"run_id":"0c4503fb-4034-4e57-80e1-1a5edc856bfa","status":"running","handler":"search-rebuild","since":"2026-12-19T06:19:55Z","dry_run":true,"tenant_id":"default","total_events":0,"replayed":0,"skipped":0,"failed":0,"started_at":"2026-12-19T06:19:57.108801206Z"}
```

The run starts in the background. Copy `run_id` from the body into
`RUN_ID`, for example `RUN_ID=0c4503fb-4034-4e57-80e1-1a5edc856bfa`.

</div>
</div>

**3. Read the run.**

<div class="paths">
<div data-path="console">

The run is listed under the form. Its **Status** reads **completed** with a
**rehearsal** badge, and its **Result** reads
**3 replayed, 0 skipped, 0 failed (nothing was posted)**. If it still reads
**running**, choose **Refresh**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/events/replay/$RUN_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "run_id": "0c4503fb-4034-4e57-80e1-1a5edc856bfa",
  "status": "completed",
  "handler": "search-rebuild",
  "since": "2026-12-19T06:19:55Z",
  "dry_run": true,
  "tenant_id": "default",
  "total_events": 3,
  "replayed": 3,
  "skipped": 0,
  "failed": 0,
  "started_at": "2026-12-19T06:19:57.108801Z",
  "completed_at": "2026-12-19T06:19:57.111096Z"
}
```

`total_events` is the number of events in the window. In a rehearsal,
`replayed` counts the events a real run would send.

</div>
</div>

A rehearsal marks nothing as replayed, so the real run that follows still
sends the whole window.

**4. Send the window for real.** The run publishes every event, and your
listeners react. A webhook watching the content type gets a delivery for each
one.

:::caution
The console asks before a real replay. The API starts one at once, with no
question first.
:::

<div class="paths">
<div data-path="console">

Keep the time and `search-rebuild` in the form. Untick
**Rehearse without publishing**, and the button reads **Replay**. Choose it,
then choose **Replay** in the dialog. The new run's **Result** reads
**3 replayed, 0 skipped, 0 failed**.

</div>
<div data-path="api">

Send the request of step 2 without `"dry_run": true`.

```bash
curl -X POST http://localhost:3001/api/admin/events/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"since": "2026-12-19T06:19:55Z", "handler": "search-rebuild"}'
```

The answer carries a new `run_id`. Read that run as in step 3. Once it
completes, it reads:

```json
{ "status": "completed", "dry_run": false, "total_events": 3, "replayed": 3, "skipped": 0, "failed": 0 }
```

The rest of the run is shaped like the one in step 3.

</div>
</div>

**5. Send it once more.** The new run reports the events as skipped, because
`search-rebuild` already replayed them.

<div class="paths">
<div data-path="console">

Choose **Replay** again, then **Replay** in the dialog. The result reads
**0 replayed, 3 skipped, 0 failed (nothing was posted)**.

</div>
<div data-path="api">

Send the request of step 4 again, and read the new run as in step 3. Once it
completes, it reads:

```json
{ "status": "completed", "dry_run": false, "total_events": 3, "replayed": 0, "skipped": 3, "failed": 0 }
```

</div>
</div>

## Start a replay

The API takes these fields. The console sets `since`, `handler` and `dry_run`
from the form, and replays its own tenant.

| Field | Meaning | Default |
|---|---|---|
| `since` | Required. RFC 3339. Events published at or after it are replayed. | |
| `handler` | The run name. Events this name already replayed are skipped. | one shared name |
| `limit` | Most events in this run. Larger values are cut to 10000. | `1000` |
| `dry_run` | `true` counts what would be replayed and publishes nothing. | `false` |
| `tenant_id` | Another tenant to replay. Super admin only: a tenant admin's `tenant_id` is ignored, and the run replays their own tenant. | your tenant |
| `all_tenants` | `true` replays every tenant. Super admin only, and never with `tenant_id`. | `false` |

A tenant admin manages one tenant. A super admin manages the whole install.

`status` moves from `running` to `completed`. It moves to `failed` instead
when any event failed to publish. A run stops after 30 minutes. One replay
runs at a time in a tenant, and a replay of every tenant runs alone. A second
start while one runs answers `409 a replay is already in progress`.

A replayed event carries the fields the log stored, which are the entry's
values after the change. A replayed `after_update` has no `old_data`.

`GET /api/admin/events/replay` lists past runs, newest first, paged like the
log.

:::caution
Receivers get each replayed event as a new delivery, so a receiver that
already handled an event before the outage gets it again. Make receivers
idempotent, and give each replay a run name that says what it is for.
:::

## Read the log

`GET /api/admin/events` lists events newest first. Four query parameters
narrow it:

- `limit` defaults to 50. A larger value is cut to 500.
- `offset` skips that many events, for paging.
- `q` keeps the events whose topic, type, source or content type contains
  it, without regard to case. It takes at most 200 characters.
- `failed=1` keeps the events that recorded an error. No other value is
  accepted.

A tenant admin sees their own tenant, and a super admin sees every tenant.

## Prune the log

Events older than 90 days are deleted every hour. To delete sooner, call the
API. The console has no prune control.

A prune with no `tenant_id` prunes your own tenant, for a super admin too. A
super admin prunes every tenant only with `"all_tenants": true`, and the answer
then reads `"tenant_id": ""`.

```bash
curl -X POST http://localhost:3001/api/admin/events/prune \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"days": 30, "tenant_id": "default"}'
```

```json
{"days":30,"deleted":0,"tenant_id":"default"}
```

`deleted` counts the events removed. None were removed here, because every
event was newer than 30 days. `days` defaults to 90.

A tenant admin prunes only their own tenant. Naming another tenant answers
them `403`. For a super admin, a `tenant_id` that names no tenant answers
`422`, on a prune and on a replay. A super admin whose session acts in no
tenant sends `tenant_id` or `all_tenants`, or the prune or replay answers
`400`.

## Use it in flows

- The **Store an event** node (`events.publish`) stores one event of your
  own, such as `order.paid`, in the log under the run's tenant. Later replays
  include it. It is not published live, so webhooks do not see it until a
  replay sends it.
- The **Event stored** trigger (`events.received`) starts a flow when an event
  is stored. It filters by event (such as `after_create`, `order.paid` or
  `*`), content type and topic. A replay never starts it, because a replay
  stores nothing.

See [Flows](flows.md).

## Privacy

Logged fields can hold personal data. A tenant's events go when the tenant is
deleted. A privacy erasure request empties the fields of every logged event
that mentions the person.

## Settings

The feature has no settings of its own. If you set `LYEVE_PLUGINS` to choose
which features start, include `events`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

All routes are on the Admin API and need the `admin` role.

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/admin/events` | List logged events |
| `POST` | `/api/admin/events/replay` | Start a replay. Answers `202`. |
| `GET` | `/api/admin/events/replay` | List replay runs |
| `GET` | `/api/admin/events/replay/{id}` | One run's progress |
| `POST` | `/api/admin/events/prune` | Delete old events |

## Errors

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `invalid JSON` | A replay or prune body that is not JSON. |
| `400` | `since is required (ISO 8601 timestamp)` | A replay without `since`. |
| `400` | `since must be a valid RFC 3339 timestamp` | `since` does not parse, such as a bare date. |
| `400` | `invalid request parameter` | A `limit` or `offset` that is not a whole number, or is below zero. |
| `400` | `q is longer than 200 characters` | A log search over 200 characters. |
| `400` | `failed must be 1` | A `failed` value other than `1`. |
| `400` | A message that names the id | A run id that is not a UUID. |
| `400` | `set tenant_id or all_tenants, not both` | A replay or prune sent both. |
| `400` | `tenant_id must name a tenant` | A super admin sent a `tenant_id` of only spaces. |
| `400` | `set tenant_id, or all_tenants to replay every tenant`, `set tenant_id, or all_tenants to prune every tenant` | A super admin whose session acts in no tenant sent neither field. |
| `403` | `cannot prune other tenants` | A tenant admin named another tenant. |
| `403` | `only a super admin may replay every tenant`, `only a super admin may prune every tenant` | A tenant admin sent `all_tenants`. |
| `404` | `The requested endpoint does not exist.` | The license does not include `events`, so the feature does not start. |
| `404` | `replay run not found` | No run has that id. |
| `409` | `a replay is already in progress` | Another replay is running. Wait for it. |
| `422` | `tenant_id names no tenant` | A super admin named a tenant that does not exist. |

## Related

- [Add a webhook](../how-to/add-a-webhook.md): recover a missed window for a
  receiver, step by step.
- [Webhooks](webhooks.md): retry or replay one delivery.
- [Message broker events](message-broker-events.md): a stream your consumers
  read live.
