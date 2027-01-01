---
title: Analytics
description: Collect daily usage per tenant and forward events to GA4, Mixpanel, Plausible, Segment and more with a delivery log. Users can export or erase their data.
sidebar:
  order: 3
covers:
  console: ["/admin/analytics-destinations"]
  api:
    - "DELETE /api/admin/analytics/providers/{id}"
    - "GET /api/admin/analytics/daily"
    - "GET /api/admin/analytics/daily/{date}"
    - "GET /api/admin/analytics/dashboard"
    - "GET /api/admin/analytics/deliveries"
    - "GET /api/admin/analytics/events"
    - "GET /api/admin/analytics/events/{id}"
    - "GET /api/admin/analytics/export"
    - "GET /api/admin/analytics/gdpr/erasures"
    - "GET /api/admin/analytics/gdpr/export-roles"
    - "GET /api/admin/analytics/gdpr/export-sections"
    - "GET /api/admin/analytics/gdpr/export-step-up"
    - "GET /api/admin/analytics/providers"
    - "GET /api/admin/analytics/providers/{id}"
    - "GET /api/admin/analytics/summary"
    - "GET /api/admin/analytics/tenants"
    - "GET /api/admin/analytics/{slug}"
    - "GET /api/v1/analytics"
    - "GET /api/v1/gdpr/export/sections"
    - "POST /api/admin/analytics/aggregate"
    - "POST /api/admin/analytics/aggregate-all"
    - "POST /api/admin/analytics/deliveries/{id}/replay"
    - "POST /api/admin/analytics/events"
    - "POST /api/admin/analytics/gdpr/erasures/{user_id}/rerun"
    - "POST /api/admin/analytics/providers"
    - "POST /api/admin/analytics/refresh"
    - "POST /api/admin/analytics/{slug}/refresh"
    - "POST /api/v1/gdpr/erase"
    - "POST /api/v1/gdpr/erase/step-up/email"
    - "POST /api/v1/gdpr/export"
    - "POST /api/v1/gdpr/export/step-up/email"
    - "PUT /api/admin/analytics/gdpr/export-roles"
    - "PUT /api/admin/analytics/gdpr/export-sections"
    - "PUT /api/admin/analytics/gdpr/export-step-up"
    - "PUT /api/admin/analytics/providers/{id}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, with the GA4, Mixpanel, Plausible and Segment destinations and a delivery log on every event. Retries, replaying a failed delivery, and the PostHog, Amplitude and webhook destinations need a license with the `analytics-pro` feature. See [pricing](https://lyeve.com/pricing/).

Analytics answers "how is this tenant using the product". It also passes what
happens in your content on to the analytics service you already use. It does
four things:

- It keeps one row of figures per tenant per day.
- It forwards every content change as an event to the services you connect.
- It records whether each event arrived.
- It lets a signed-in user download or erase their own data.

:::tip[Best for]
- **Reporting usage per tenant.** Daily active users, storage and new users
  are computed for each tenant after each day ends. You can read totals over
  any range and download the rows as CSV. Daily active users are counted from
  the [audit log](audit-log.md).
- **Seeing content activity in the analytics tool your team already reads.**
  Each content create, update and delete becomes an event. It goes to the
  services you connect.
- **Tracking product events of your own.** Send events such as
  `checkout_started` through the same connections.
- **Not losing events when a service is down.** With `analytics-pro`, a
  failed delivery is retried with a growing wait. One that still fails waits
  in a queue for you to send again.
- **Self-service privacy requests.** A signed-in user downloads their data or
  asks for it to be erased, with no admin involved.
:::

:::note[Use something else when]
- You want request volume, errors and latency per endpoint.
  [API analytics](api-analytics.md) breaks those down by hour.
- You want what a tenant has used against its plan limits.
  [Usage and quotas](usage-and-quotas.md) tracks that.
:::

## How it works

| Part | What it gives you | Where |
|---|---|---|
| **Daily figures** | `dau` (daily active users), `storage` and `new_users` for one tenant and one day, computed after the day ends. | Admin API |
| **Event forwarding** | Content events and your own events, saved and sent to each service you connect, with the outcome kept on each event. | Admin API and LyEve Console |
| **Tenant usage** | A super admin's view of usage and activity across tenants, and each tenant's own view. | Admin and Content API |
| **Privacy requests** | A user's own export and erasure. | Content API |

A connection to an analytics service is called a destination in the console
and a provider in the API. This page calls it a destination.

## In the console

Open **Insight** > **Analytics destinations**. The page has two sections:

- **Destinations** lists the services this tenant's events go to. Each row
  shows the **Name**, the **Type**, the **Status** (**On** or **Off**) and the
  **Retries**. A destination that is off is kept and receives nothing.
- **Deliveries owed** lists the events a destination refused. Narrow the list
  with **All**, **Retrying** or **Failed**.

**New destination** at the top of the page connects a service. The pencil
button on a row (**Edit** and the name) edits that destination, and the trash
button (**Delete** and the name) deletes it.

Some tasks have no page in console 0.35.0, so you do them with the API:

- the daily figures
- sending and listing events
- usage across tenants
- a person's own export and erasure

## Try it

For the console steps, sign in to the console as an admin. For the API
steps, sign in as an admin and put the `token` from the answer in `TOKEN`.
Step 3 of the [quickstart](../getting-started/quickstart.md) shows how.

**1. Send an event of your own.** This is API only on console 0.35.0.

```bash
curl -X POST http://localhost:3001/api/admin/analytics/events \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_name": "checkout_started", "event_category": "store", "properties": {"cart_value": 49}}'
```

The answer is `201` with the saved event:

```json
{"id":"301c23ba-6579-4e14-b798-20836f725461","tenant_id":"default","event_name":"checkout_started","event_category":"store","properties":{"cart_value":49},"provider_types":null,"processed":false,"created_at":"2026-12-18T03:47:23.308314695Z"}
```

- `event_name` is required. `event_category` and `properties` are your own.
- `provider_types` is `null`, so the event goes to every destination that is
  on. Send a list such as `["segment"]` to reach only those types.
- `processed` is `false` until every destination has accepted the event.

**2. List the events in that category.** This is API only on console 0.35.0.

```bash
curl "http://localhost:3001/api/admin/analytics/events?category=store&limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the newest events first:

```json
{"data":[{"id":"301c23ba-6579-4e14-b798-20836f725461","tenant_id":"default","event_name":"checkout_started","event_category":"store","properties":{"cart_value":49},"provider_types":null,"processed":true,"processed_at":"2026-12-18T03:47:23.310348Z","created_at":"2026-12-18T03:47:23.308314Z"}],"limit":10,"offset":0,"total_count":1}
```

The event is now `processed`, because no destination was owed it.
`total_count` counts the events on this page, not every stored event.

**3. Connect a service, switched off for now.**

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Analytics destinations** and choose **New destination**.
   A drawer opens.
2. Enter `main-ga4` in **Name**. Keep **Google Analytics 4** as the **Type**.
3. Turn **On** off. A new destination starts on, and
   [Pause a destination](#pause-a-destination) says what off does.
4. Under **Settings**, fill in **Measurement id** and **API secret**. Google
   Analytics shows both on the web data stream's page: the measurement ID at
   the top, and the API secret under **Measurement Protocol API secrets**.
5. Choose **Create**.

The drawer closes, and **Destinations** lists `main-ga4`.

![Opening New destination, picking Google Analytics 4, filling in its settings and creating it.](../tutorial/media/experiments-and-analytics-destination.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/analytics/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "main-ga4", "type": "ga4", "enabled": false, "config": {"measurement_id": "G-XXXXXXX", "api_secret": "<secret>"}}'
```

The answer is `201` with the saved destination. Its `config` comes back as
`{"redacted": true}`, so a secret is never returned. A name is unique within
a tenant, and a second `main-ga4` answers `409`.

</div>
</div>

Saving a destination needs `ENCRYPTION_KEY` set on the server, because its
secrets are encrypted at rest. Without it the answer is `503` with the code
`analytics.secrets_unavailable`.

**4. List your destinations.**

<div class="paths">
<div data-path="console">

**Destinations** lists `main-ga4` as **Google Analytics 4**, **Off**, with
**One attempt** under **Retries**. **Deliveries owed** reads **No deliveries
owed**.

![The Analytics destinations page with one Google Analytics 4 destination named main-ga4, switched off, with one attempt per event and nothing owed.](images/analytics.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/analytics/providers \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[{"id":"1fb70aff-872a-4faf-94d4-914e0d7bce38","tenant_id":"default","name":"main-ga4","type":"ga4","enabled":false,"config":{"redacted":true},"retry_policy":{"max_attempts":1,"backoff_seconds":0},"created_at":"2026-12-18T03:47:23Z","updated_at":"2026-12-18T03:47:23Z"}],"licensed":true}
```

- `retry_policy` with `max_attempts` at `1` means one attempt and no retry.
- `licensed` says whether this install may use the paid options below.

</div>
</div>

**5. Remove it again.**

<div class="paths">
<div data-path="console">

1. Choose the trash button on the `main-ga4` row.
2. The dialog asks **Delete main-ga4?** and says events stop going to it and
   its queued deliveries are deleted. Choose **Delete**.

The page confirms **Destination deleted.** and the row is gone.

</div>
<div data-path="api">

Read the destination's `id` from the list in step 4 into `PROVIDER_ID`, then
delete it:

```bash
PROVIDER_ID=$(curl -s http://localhost:3001/api/admin/analytics/providers \
  -H "Authorization: Bearer $TOKEN" | jq -r '.data[] | select(.name == "main-ga4") | .id')

curl -X DELETE http://localhost:3001/api/admin/analytics/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

## Compute daily figures

The figures for a UTC day are computed for every tenant on their own. That
happens within 15 minutes after midnight. When the instance was down at
midnight, it happens within 15 minutes of the next start. Only the day that
just ended is computed this way.

:::caution
On engine v0.68.0 this schedule skips the `default` tenant of an install
that runs without `MULTI_TENANT=true`. Compute that tenant's days by hand, as
shown below. Tenants created through the [tenant routes](tenants.md) are
computed on schedule.
:::

To compute a day by hand, such as one when the instance was down, call the
aggregate route with the day in `date`. It computes the tenant of your
token:

```bash
curl -X POST http://localhost:3001/api/admin/analytics/aggregate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-12-16"}'
```

The answer is `201`:

```json
{"id":"bb4dddbd-3bc0-454d-bc25-03fec1c61b74","tenant_id":"default","date":"2026-12-16","dau":0,"api_calls":null,"storage":1161527,"new_users":0,"computed_at":"2026-12-18T03:47:23Z"}
```

| Field | Meaning |
|---|---|
| `dau` | Daily active users: the accounts that wrote an audit log entry that day. |
| `storage` | Bytes of every file in the tenant's media library when the day was computed. |
| `new_users` | Accounts created that day. |
| `api_calls` | Always `null`, because nothing collects API calls for these figures. |
| `computed_at` | When the row was computed. |

With no body, the date is today in UTC. Running it again for the same day
replaces that day's row. A super admin can compute one day for every tenant
the schedule reaches with `POST /api/admin/analytics/aggregate-all`.

:::caution
Daily active users are counted from the [audit log](audit-log.md), which needs
a license with the `audit` feature. Without it, a day is still computed with
`dau` at `0`, and the answer of the aggregate route lists it as
`"unavailable": ["dau"]`. Without the media feature, `storage` is `0` and
listed there the same way.
:::

Read the stored days back, newest first:

```bash
curl "http://localhost:3001/api/admin/analytics/daily?from=2026-12-01&to=2026-12-31&limit=30" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"data": [...], "limit": 30, "offset": 0, "total_count": n}`.
Each row has the fields above. Its `date` reads as a timestamp at midnight
UTC, such as `2026-12-16T00:00:00Z`.

Read the totals over the same range:

```bash
curl "http://localhost:3001/api/admin/analytics/summary?from=2026-12-01&to=2026-12-31" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"days":2,"total_dau":2,"total_api_calls":null,"total_storage":2323054,"total_new_users":1}
```

`days` counts the stored days in the range. Each total adds up that figure
over those days, `total_storage` included.

`from` and `to` take `YYYY-MM-DD`. `GET /api/admin/analytics/export` downloads
the same rows as CSV, or as NDJSON (one JSON object per line) with
`format=ndjson`.

## Forward events to an analytics service

Each tenant connects its own services. Content events use the names
`after_create`, `after_update` and `after_delete`, with the content type as the
category. Your own events go to every destination that is on, or only to the
types you list in `provider_types`, such as `["segment"]`.

In the console you choose the service in **Type**, and the drawer shows
that type's fields under **Settings**. The console refuses to create a
destination while a required field is empty. Each field sets one key of
`config` in the API.

| **Type** in the console | `type` | Fields, with the key each sets | License |
|---|---|---|---|
| **Google Analytics 4** | `ga4` | **Measurement id** (`measurement_id`) and **API secret** (`api_secret`), both required. **Endpoint** (`api_url`). | Free |
| **Mixpanel** | `mixpanel` | **Project token** (`project_token`), required. **Endpoint** (`api_url`). | Free |
| **Plausible** | `plausible` | **Site id** (`site_id`), required. **API token** (`api_token`). **Endpoint** (`api_url`). | Free |
| **Segment** | `segment` | **Write key** (`write_key`), required. **Endpoint** (`api_url`). | Free |
| **PostHog** | `posthog` | **Project API key** (`api_key`), required. **Endpoint** (`api_url`). | `analytics-pro` |
| **Amplitude** | `amplitude` | **API key** (`api_key`), required. **Endpoint** (`api_url`). | `analytics-pro` |
| **Signed webhook** | `webhook` | **HTTPS URL** (`url`), required. | `analytics-pro` |

- The API requires only a webhook's `url`. A destination of another type
  saved through the API without its id, token or key sends nothing, and its
  events still count as delivered. GA4 sends with `measurement_id` alone.
- Saved settings are write only, ids and addresses included. The API answers
  `config` as `{"redacted":true}`, and the edit drawer never shows them.
  Leaving every field empty keeps them.
- Filling in any field on an edit replaces every saved setting. A setting the
  drawer does not show, such as `timeout_seconds`, goes back to its default.
- An edit that fills in any field needs every required field too. Otherwise
  the drawer stays open and asks for the first one missing, such as
  **Enter the measurement id.**
- The **Type** of a saved destination cannot change. Delete it and create a
  new one.
- `timeout_seconds` has no field in the console. Set it with the API.
- `timeout_seconds` defaults to `10`. A webhook takes `0` to `30`.
- `api_url` is the service's address. It must be an `http://` or `https://`
  URL of at most 2048 characters.
- GA4's `api_url` defaults to the global endpoint. Set
  `https://region1.google-analytics.com/mp/collect` to keep collection in the
  EU.
- Mixpanel defaults to `https://api.mixpanel.com` and Segment to
  `https://api.segment.io`.
- Plausible has no default. Set **Endpoint** to `https://plausible.io`, or
  to your own Plausible server. Left empty, nothing is sent, yet the event
  still counts as delivered. The field's hint in console 0.35.0 says an
  empty **Endpoint** sends to the hosted service. It does not.
- PostHog defaults to `https://us.i.posthog.com` and Amplitude to
  `https://api2.amplitude.com/2/httpapi`. Point `api_url` at the EU endpoint or
  at your own PostHog. Both receive the event id as their deduplication key,
  so a retry that already arrived is dropped there.
- A `webhook` URL must be `https://`. Every address a destination sends to is
  checked when you save it and again on each delivery. A private or internal
  one answers `422` with `the destination address is not allowed`. With the
  [web application firewall](web-application-firewall.md) on, a body that
  names a private IP address can be refused first, with `403` and
  `request blocked by WAF`.
- `PUT /api/admin/analytics/providers/{id}` changes `name`, `enabled`,
  `config` or `retry_policy`.
- The secrets in `config` are encrypted at rest and never returned. Saving a
  destination needs `ENCRYPTION_KEY`.

## Check that events arrived

Every install records the delivery of every event.
`GET /api/admin/analytics/events/{id}` shows three fields about it:

| Field | Meaning |
|---|---|
| `processed` | `true` once every destination accepted the event. |
| `processed_at` | When the last attempt was recorded, whether it passed or failed. |
| `error` | Each destination still owed the event, with its last failure. Absent when nothing is owed. |

An event a webhook refused reads like this:

```json
{"id":"b07d6e5e-d8e4-4a5d-aa89-8d6e9c645bbb","tenant_id":"default","event_name":"checkout_started","event_category":"store","properties":{"cart_value":49},"provider_types":["webhook"],"processed":false,"processed_at":"2026-12-17T16:12:16.675106Z","error":"webhook (failed): webhook: unexpected status 503","created_at":"2026-12-17T16:12:13.198351Z"}
```

`GET /api/admin/analytics/deliveries` lists the deliveries still owed, newest
first. A delivered event leaves no row. Each row carries these fields:

- `event_id`, `provider_id` and `provider_type`: the event and the
  destination that owes it.
- `status`: `pending` while a retry waits, `failed` when no attempt is left.
- `attempts`: the attempts made so far.
- `last_error`: the last failure.
- `next_attempt_at`: when the next retry runs. A `failed` row has none.

Filter with `?status=pending` or `?status=failed`. `limit` defaults to 50 and
goes up to 200. A `failed` delivery is deleted 30 days after its last attempt,
and the event keeps its record. Deleting a destination deletes the deliveries
it owes.

Every install deletes tracked events 90 days after they were recorded, with
any delivery still owed for them. Set `ANALYTICS_EVENT_RETENTION_DAYS` to keep
them longer, or `0` to keep them forever. The daily figures are kept apart and
are not deleted.

## Retry and replay failed deliveries

Without `analytics-pro`, each event gets one attempt per destination. With it,
a destination takes a retry policy:

- `max_attempts` counts the first attempt and goes from 1 to 10.
- `backoff_seconds` is the wait before the first retry, from 1 to 3600.
- Each later retry waits twice as long as the one before, up to an hour.

**Give a destination retries.**

<div class="paths">
<div data-path="console">

1. On **Insight** > **Analytics destinations**, choose the pencil button on the
   destination's row. A drawer opens.
2. Leave the **Settings** fields empty. Saved settings are never shown, and
   empty fields keep them.
3. Under **Retries**, set **Attempts** to `5` and **First retry after,
   seconds** to `30`.
4. Choose **Save**.

The row's **Retries** column reads **5 attempts, first retry after 30s**.

</div>
<div data-path="api">

Send the policy with `PUT /api/admin/analytics/providers/{id}`, or in the body
that creates the destination:

```json
{"retry_policy": {"max_attempts": 5, "backoff_seconds": 30}}
```

The answer is `200` with the destination, its `retry_policy` changed.

</div>
</div>

A delivery that runs out of attempts stays in the list as `failed` until you
send it again.

**Send a failed delivery again.** A replay sends once, now.

<div class="paths">
<div data-path="console">

1. Under **Deliveries owed**, choose **Failed**.
2. Choose the **Send this delivery again** button on the delivery's row.

The page confirms **Delivery sent.** when the service accepts it, and the
delivery leaves the list. When it fails again, the page shows **The delivery
failed again:** with the service's error.

</div>
<div data-path="api">

Copy the delivery's `id` from `GET /api/admin/analytics/deliveries?status=failed`
into `DELIVERY_ID`, then:

```bash
curl -X POST http://localhost:3001/api/admin/analytics/deliveries/$DELIVERY_ID/replay \
  -H "Authorization: Bearer $TOKEN"
```

When the service accepts it, the answer is `{"delivered": true}`. When it
fails again, the answer carries the delivery as it now stands, its `attempts`
one higher:

```json
{"delivered":false,"delivery":{"id":"e2ef356a-21d2-4b26-990e-37c428e485fa","tenant_id":"default","event_id":"b07d6e5e-d8e4-4a5d-aa89-8d6e9c645bbb","provider_id":"959de697-7d1e-40f7-8286-f386f6447b65","provider_type":"webhook","status":"failed","attempts":3,"last_error":"webhook: unexpected status 503","created_at":"2026-12-17T16:12:14.445857Z","updated_at":"2026-12-17T16:13:00.645965328Z"}}
```

</div>
</div>

Without `analytics-pro`, three things answer `402` naming
`feature:analytics-pro`: creating a PostHog, Amplitude or webhook destination,
setting a retry policy, and a replay. If the license lapses, every stored
destination keeps delivering and every stored policy keeps retrying. Clearing
a policy, sending back the stored one and every other edit stay free.

## Pause a destination

Turn a destination off to stop sending to it and keep its settings. Use it
while a service is down for maintenance, or while you change its account.

<div class="paths">
<div data-path="console">

1. On **Insight** > **Analytics destinations**, choose the pencil button on
   the destination's row. The **Edit** drawer opens with the destination's
   name in its title.
2. Turn **On** off.
3. Choose **Save**.

The drawer closes, and the row's **Status** reads **Off**. To send to it
again, turn **On** back on the same way.

</div>
<div data-path="api">

Send `enabled` alone in the update, with the destination's id in
`PROVIDER_ID`:

```bash
curl -X PUT http://localhost:3001/api/admin/analytics/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

The answer is `200` with the destination, now `"enabled":false`. Every other
setting stays as it was. Send `{"enabled": true}` to turn it back on.

</div>
</div>

While a destination is off:

- An event is not sent to it, and nothing is kept to send later. An event
  whose only destination is off reads `processed` as `true` with nothing
  owed.
- A delivery it already owes fails when its next retry comes. The row under
  **Deliveries owed** moves to **Failed**, with `provider is disabled` as its
  last error.
- Sending that delivery again fails the same way. Turn the destination on
  first, then [send it again](#retry-and-replay-failed-deliveries).

## Verify a webhook delivery

Each webhook destination has a signing secret, a 64-character hex string
such as `0210845c...`. Your receiver uses it to prove a delivery came from
your install. It is shown once, so copy it to your receiver right away.

- In the console, the **Webhook signing secret** dialog opens after
  **Create**. Copy the **Signing secret** field, then choose **Close**.
- With the API, the answer that creates the destination carries it as
  `signing_secret`.

Changing the URL makes a new secret, shown the same way.

**Replace the signing secret.** Do this when the secret may have leaked, or
on your own schedule. Deliveries are signed with the new secret from the
moment you save, so have your receiver ready to take it.

<div class="paths">
<div data-path="console">

1. On **Insight** > **Analytics destinations**, choose the pencil button on
   the webhook's row. The **Edit** drawer opens.
2. Leave **HTTPS URL** empty, so the saved address stays.
3. Check **Make a new signing secret**. The box shows only on a signed
   webhook.
4. Choose **Save**.

![The Edit orders-hook drawer of a signed webhook that is switched off, with Make a new signing secret checked above the Retries fields.](images/features-analytics-webhook-edit.png)

The **Webhook signing secret** dialog opens with the new secret in
**Signing secret**. Copy it to your receiver, then choose **Close**. The box
is unchecked the next time you open the drawer.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/analytics/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rotate_secret": true}'
```

The answer is `200` with the destination and the new secret, shortened here:

```json
{"id":"6c8fca63-...","name":"orders-hook","type":"webhook","enabled":true,"config":{"redacted":true},"retry_policy":{"max_attempts":1,"backoff_seconds":0},"signing_secret":"0efe83a6..."}
```

An update without `rotate_secret` or a new `url` keeps the secret and
returns no `signing_secret`.

</div>
</div>

Each delivery is a JSON `POST` of `id`, `tenant_id`, `event_name`,
`event_category`, `properties` and `created_at`, with these headers:

| Header | Value |
|---|---|
| `X-Lyeve-Timestamp` | Unix seconds when the delivery was sent. |
| `X-Lyeve-Signature` | `sha256=` and the hex HMAC-SHA256, keyed by the secret, of the timestamp, a `.` and the raw body. |
| `X-Lyeve-Event-Id` | The event id, the same on every attempt, so you can drop a duplicate. |

Verify the signature over the raw body, and refuse a timestamp more than a few
minutes old. Your receiver must answer with a `2xx` status, or the delivery
counts as failed.

## Read usage across tenants

A super admin lists usage per tenant with `GET /api/admin/analytics/tenants`.
The answer is `{"tenants": [...], "total": n, "limit": 50, "offset": 0}`, and
each tenant carries its `slug`, `name`, `plan` and `enabled`.
`GET /api/admin/analytics/{slug}` reads one tenant's usage and activity.

These figures are computed in the background.
`POST /api/admin/analytics/refresh` recomputes them for every tenant and
answers `202`.

A signed-in user reads their own tenant's figures on the Content API with
`GET /api/v1/analytics`:

```json
{"tenant_id":"default","activity":{"tenant_id":"default","total_events":268,"unique_users":2}}
```

`usage` and `activity` appear once figures exist for the tenant. `activity`
counts the tenant's audit log entries and the people who wrote them. The
route allows 10 requests a minute per tenant.

## Let users export or erase their data

A signed-in user calls these on the Content API for their own account.

### Export your own data

An export is made of sections. A section is the data one feature keeps about
the person, named after that feature. The section `engine` is the account
itself. A section appears only while its feature runs on the install. A
paid feature adds its section only while the license includes it. The tenant
chooses which sections it offers, as
[described below](#choose-what-the-tenant-offers-and-who-may-export).

List the sections the tenant offers:

```bash
curl http://localhost:3002/api/v1/gdpr/export/sections \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"sections":["ai","analytics","builder","email","engine","flow","magic-link","schema"]}
```

Then export. With no body the file holds every offered section. `sections`
picks some of them:

```bash
curl -X POST http://localhost:3002/api/v1/gdpr/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sections": ["engine", "email"]}' \
  -o my-data.ndjson
```

A section the tenant does not offer is a `400`, and so is an empty list. When
the tenant offers no section at all, an export that names none answers `409`.

The download is NDJSON, one JSON object per line:

| Field | Meaning |
|---|---|
| `data_type` | What the line holds. `user` is the account. `content`, `media_metadata` and `audit_log` are the content entries the person created, the files they uploaded and their audit entries. A feature can name its own records, such as `outbox` or `flow_runs`. |
| `section` | The section the line belongs to. |
| `user_id` | The account that exported. |
| `data` | The record. |

The account line is in the `engine` section:

```json
{"data_type":"user","section":"engine","user_id":"d233e553-8019-4b84-aa9d-90f8ac5d8cfd","data":{"created_at":"2026-12-17T16:13:21.535814Z","disabled":false,"email":"ada@example.com","id":"d233e553-8019-4b84-aa9d-90f8ac5d8cfd","roles":["editor"],"tenant_id":"default","updated_at":"2026-12-17T16:13:21.535814Z"}}
```

`roles` is a list. The account also carries `expires_at` when it has an
expiry, and `provider_email` and `provider_seen_at` when an identity provider
asserted its address. The password hash is never exported. A section with no
records about the person, such as `email` here, adds no line.

The status goes out before the first line, so a failure after that cannot
change it. When part of the export failed, the file ends with a line that
names the sections missing rows:

```json
{"data_type": "incomplete", "user_id": "3e7cc859-1207-4c7c-9af2-363fa5079e0b", "data": {"sections": ["email"]}}
```

Treat a file that ends this way as partial. Export again once the hour
described below has passed.

Some features keep data under an email address rather than an account: mail,
sign-in links, comments and form submissions, and flow runs. A person's own
export keeps out two things that may belong to someone else, such as whoever
held the address before them:

- A row found through an address appears only when it was created in or after
  the second the account was created. A comment or form submission in a
  content type with no `created_at` field is left out, because its age cannot
  be read.
- The IP address of whoever asked for a sign-in link to the person's address
  reads `[withheld]`. The IP of a sign-in that used a link stays.

Some flow runs are ones the person may not read on the flow routes. Each of
those keeps only its shape: which flow ran, when and how it ended, and which
node each step ran. It is marked `"withheld": true`, with no input or output.
The export a super admin runs from
[data protection](../trust/data-protection.md#subject-access-export) keeps all
of this.

### Limits on an export

- Only a signed-in session exports, with the token from signing in. An
  [API key](api-keys.md) gets `403`. An
  [admin token](../how-to/admin-tokens.md) gets `401`, as on every Content
  API route.
- One export of an account runs at a time, and one is delivered an hour.
- A second request answers `429` with `Retry-After` in seconds. That happens
  while an export runs, and for an hour after the last delivered one started.
- An export that failed before its first line does not start the hour.
- A refusal of the role, the sections or the proof described below never
  spends the hour, because it comes before the export starts.

### Choose what the tenant offers and who may export

An admin of the tenant chooses which sections the tenant offers, and which
roles may export their own data and erase their own account. Both are on
**Settings** > **Privacy**, and
[Answer privacy requests](answer-privacy-requests.md#let-people-export-their-own-data)
walks each one in the console and with the API.

- Every section is offered until one is left out.
- Every role may export and erase its own data until the tenant lists the
  roles that may. Admins and super admins always may.
- A person whose role is not listed gets `403` on the sections, the export,
  the erasure and the emailed codes.

### Ask the person to prove it is them

An export hands one caller a person's whole history, and an erasure cannot be
undone. A super admin can require proof before either one runs, for every
tenant on the install. The proofs are a password, a code from an
authenticator app and a code sent by email. A super admin checks them under
**Required checks** on **Settings** > **Privacy requests**, as
[Answer privacy requests](answer-privacy-requests.md#require-proof-first)
shows. Nothing is required until one is checked. Every checked proof is then
required, for a person's own export and for their own erasure.

The person answers in the body of the export or the erasure:

| Checked | Field | Answer |
|---|---|---|
| `password` | `password` | The account's password. |
| `code` | `mfa_code` | A current code from the account's authenticator app. |
| `email` | `email_code` | The code mailed by `POST /api/v1/gdpr/export/step-up/email` for an export, or `POST /api/v1/gdpr/erase/step-up/email` for an erasure. |

For the emailed code, ask for it first, then send it with the export:

```bash
curl -X POST http://localhost:3002/api/v1/gdpr/export/step-up/email \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3002/api/v1/gdpr/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"password": "<your-password>", "email_code": "482913"}' \
  -o my-data.ndjson
```

The code route answers `204` and mails a six-digit code to the account's own
address.

- The code works once, for ten minutes.
- A code for an export does not work for an erasure, and the other way
  around.
- An account gets one code a minute and five an hour. Past that the route
  answers `429` with `Retry-After`.
- The route answers `409` when the install does not ask for an emailed code.

A refusal carries `error`, `code`, `factors` where it names any, and
`request_id`:

| Status | `code` | Meaning |
|---|---|---|
| `403` | `step_up_required` | A checked proof had no answer. `factors` names each one missing. |
| `403` | `step_up_password_unavailable`, `step_up_code_unavailable` | The account cannot give that proof. It has no password, for example because it signs in only through an identity provider. Or it has no authenticator app set up, or the request acts in a tenant other than the account's own. The person asks the tenant's admins instead. |
| `403` | `step_up_email_unavailable` | On a code route: the account has no address to send a code to. |
| `403` | `step_up_failed` | An answer was wrong. It names no proof. |
| `429` | `step_up_throttled` | Five answers were checked in 15 minutes without a pass, or the account's sign-in or two-factor lockout holds. Wait for `Retry-After`. |
| `503` | `step_up_mail_unavailable` | Email is checked and the install cannot send mail now. |

A wrong password counts against the account's sign-in lockout. A wrong
authenticator code counts against its two-factor lockout. The emailed code is
spent only when every other answer was right, and five wrong answers to it
spend it.

### Erase your own data

`POST /api/v1/gdpr/erase` erases the account that calls it. When the install
asks for proof, the body carries the answers from the table above. The answer
is `202`:

```json
{
  "erase_id": "5a0f9c2e-1b7d-4e3a-8c6f-2d9e0a4b7c15",
  "message": "GDPR erasure initiated. Your account is signed out and locked as the erasure starts, and it will be anonymized once the rest of your data is erased. The files you uploaded will be deleted. Content you wrote is kept, with you removed as its author."
}
```

Erasure checks for a legal hold first. An account under an active hold gets
`409`, and a hold check that fails answers `503`. Nothing is erased in either
case.

The erasure runs in the background. It is the same erasure an admin runs from
[data protection](../trust/data-protection.md#right-to-erasure): every feature
erases the person's data, and the account is anonymized last. A legal hold
placed after the `202` defers the erasure until the hold is released. A run
the hold stops is not counted as a failed one.

A run that does not finish is retried:

- Every 15 minutes the server looks for unfinished erasures. It runs again
  each one that has waited at least 15 minutes.
- An erasure runs at most three times, the first run and two retries.
- A legal hold check that cannot answer counts as a failed run.
- After the third failed run the erasure waits for a super admin to
  [run it again](#finish-an-erasure-that-stopped). With the
  [audit log](audit-log.md) licensed, it writes the entry
  `gdpr.erase_incomplete`.

:::danger
Erasure applies to the account that calls it. Never call it with your own
sign-in token unless you mean to erase your own account. The account is signed out and locked as the erasure starts. The
files the user uploaded in the tenants they belong to are deleted. Content
entries stay with the user removed as their author. Once everything else is
erased the account is anonymized: the email becomes
`erased-<user id>@localhost`, and the password and roles are cleared. API keys
belong to the tenant and are kept.
:::

### Finish an erasure that stopped

A super admin lists the erasures that have not finished, across every tenant,
oldest first and at most 500:

```bash
curl http://localhost:3001/api/admin/analytics/gdpr/erasures \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"erasures": [...]}`, and an empty list reads
`{"erasures":[]}`. Each erasure carries these fields:

| Field | Meaning |
|---|---|
| `id` | The erasure. |
| `user_id` | The account being erased. |
| `failed_erasers` | The parts that failed or never ran on the last run, named by the feature they belong to. When another part failed, the account is among them, because it is anonymized last. |
| `attempts` | The runs so far. An erasure that has not run yet shows `0`. |
| `requested_at` | When this run of the erasure was requested. |

Fix what failed, such as a storage provider that was down. Then run the
erasure again with the account's `user_id` from the list:

```bash
curl -X POST http://localhost:3001/api/admin/analytics/gdpr/erasures/3e7cc859-1207-4c7c-9af2-363fa5079e0b/rerun \
  -H "Authorization: Bearer $TOKEN"
```

It answers `202` with `{"erase_id": "..."}`, writes the audit entry
`gdpr.erase`, and runs in the background with three runs again. It answers
`404` with `no incomplete erasure for this account` for an account with no
unfinished erasure. It answers `409` while another run of that erasure is
going.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `ANALYTICS_TENANT_RATE_LIMIT` | Requests per minute per tenant on `GET /api/v1/analytics`. A missing, invalid or negative value uses the default. `0` lets one request through a minute. | `10` |
| `ANALYTICS_FAILED_DELIVERY_RETENTION_DAYS` | Days a `failed` delivery is kept after its last attempt. A value under `1`, or one that is not a number, uses the default. | `30` |
| `ANALYTICS_EVENT_RETENTION_DAYS` | Days a tracked event is kept. `0` keeps events forever. A negative value, or one that is not a number, uses the default. | `90` |
| `ENCRYPTION_KEY` | Encrypts the secrets of every destination. Without it, saving a destination answers `503`. | unset |

Analytics runs on every install. If you set `LYEVE_PLUGINS` to choose which
features start, include `analytics` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

"Admin" means an admin or super admin.

<details>
<summary>Every analytics route</summary>

| Method | Path | Who | Result |
|---|---|---|---|
| `GET` | `/api/admin/analytics/daily` | Admin | Stored days. Query: `from`, `to`, `limit`. |
| `GET` | `/api/admin/analytics/daily/{date}` | Admin | One day, or `404`. |
| `GET` | `/api/admin/analytics/summary` | Admin | Totals. Query: `from`, `to`. |
| `POST` | `/api/admin/analytics/aggregate` | Admin | Computes one day for your tenant. `201`. |
| `POST` | `/api/admin/analytics/aggregate-all` | Super admin | Computes one day for every tenant the schedule reaches: `{"date": "...", "aggregated": 12}`. |
| `GET` | `/api/admin/analytics/tenants` | Super admin | Usage per tenant. Query: `sort` (`slug`, `name`, `plan`, `enabled`), `order` (`asc`, `desc`), `limit` (50, at most 200), `offset`. |
| `GET` | `/api/admin/analytics/{slug}` | Super admin | One tenant's usage and activity. |
| `POST` | `/api/admin/analytics/refresh` | Super admin | Recomputes per-tenant usage in the background. `202`. |
| `POST` | `/api/admin/analytics/{slug}/refresh` | Super admin | The same for one tenant. `202`. |
| `GET` | `/api/admin/analytics/export` | Admin | Download. Query: `format` (`csv` default, or `ndjson`), `from`, `to`. |
| `GET` | `/api/admin/analytics/providers` | Admin | Your destinations, as `{"data": [...], "licensed": bool}`. |
| `POST` | `/api/admin/analytics/providers` | Admin | Connect a service. `201`. PostHog, Amplitude, webhook and a retry policy need `analytics-pro`. |
| `GET`, `PUT`, `DELETE` | `/api/admin/analytics/providers/{id}` | Admin | Read, change or remove one. |
| `GET`, `POST` | `/api/admin/analytics/events` | Admin | List or send events. List query: `category`, `event`, `limit`. |
| `GET` | `/api/admin/analytics/events/{id}` | Admin | One event, with its delivery outcome. |
| `GET` | `/api/admin/analytics/deliveries` | Admin | Deliveries still owed, as `{"data": [...], "licensed": bool}`. Query: `status` (`pending` or `failed`), `limit` (50, at most 200). |
| `POST` | `/api/admin/analytics/deliveries/{id}/replay` | Admin | Send one delivery again now. Needs `analytics-pro`. |
| `GET` | `/api/admin/analytics/dashboard` | Admin | Your tenant's own `total_content`, `total_media` and `total_users`. `total_content` or `total_media` is `null` when the content or media feature is not installed. `api_calls_24h` is always `null`. |
| `GET` | `/api/v1/analytics` | Signed in | Your tenant's usage and activity. |
| `GET` | `/api/v1/gdpr/export/sections` | Signed-in session | The sections your tenant offers, as `{"sections": [...]}`. |
| `POST` | `/api/v1/gdpr/export` | Signed-in session | Your data as NDJSON. Body: `sections`, and the answers the install's proof asks for. |
| `POST` | `/api/v1/gdpr/export/step-up/email` | Signed-in session | Mails you a code for the export. `204`. |
| `POST` | `/api/v1/gdpr/erase` | Signed in | Erases your data. Body: the answers the install's proof asks for. `202`. |
| `POST` | `/api/v1/gdpr/erase/step-up/email` | Signed-in session | Mails you a code for the erasure. `204`. |
| `GET` | `/api/admin/analytics/gdpr/erasures` | Super admin | Erasures that have not finished, as `{"erasures": [...]}`. |
| `POST` | `/api/admin/analytics/gdpr/erasures/{user_id}/rerun` | Super admin | Runs one again. `202`. |
| `GET`, `PUT` | `/api/admin/analytics/gdpr/export-sections` | Admin, signed-in session | The sections the tenant offers, and the ones it leaves out. |
| `GET`, `PUT` | `/api/admin/analytics/gdpr/export-roles` | Admin, signed-in session | The roles that may export and erase their own data. Empty means every role. |
| `GET`, `PUT` | `/api/admin/analytics/gdpr/export-step-up` | Super admin, signed-in session | What every person proves before their own export or erasure, out of `password`, `code` and `email`. |

</details>

## Errors

| Status | Message |
|---|---|
| `400` | `invalid JSON body`, `invalid request body` |
| `400` | `invalid 'from' date, expected YYYY-MM-DD` (or `'to'`, or `invalid date, expected YYYY-MM-DD`) |
| `400` | `type must be one of: ga4, mixpanel, plausible, segment, posthog, amplitude, webhook` |
| `400` | `name is required`, `name contains invalid characters` |
| `400` | `event_name is required` |
| `400` | `format must be 'csv' or 'ndjson'` |
| `400` | `sort must be one of slug, name, plan, enabled and order one of asc, desc` |
| `400` | `status must be pending or failed`, `invalid delivery ID`, `invalid provider ID`, `invalid event ID` |
| `400` | `invalid user ID` on a rerun |
| `400` | `a requested section is not offered`, `choose at least one section` on an export |
| `400` | `an excluded section is not known`, `a factor is not one of password, code and email` |
| `400` | `a role must be 1 to 64 characters`, `two roles differ only by case`, `at most 64 roles may be listed` |
| `402` | `payment_required`, naming `feature:analytics-pro` |
| `403` | `super_admin required` |
| `403` | `this route needs a signed-in session` on an export route, a code route or an export settings route, for an API key. An admin token gets the same on an export settings route |
| `403` | `your role may not export its data`, `your role may not erase its account` |
| `403` | `step_up_required`, `step_up_password_unavailable`, `step_up_code_unavailable`, `step_up_email_unavailable`, `step_up_failed`, as [listed above](#ask-the-person-to-prove-it-is-them) |
| `404` | `daily metric not found`, `provider not found`, `event not found`, `tenant not found`, `delivery not found` |
| `404` | `the delivery's provider or event no longer exists` on a replay |
| `404` | `no incomplete erasure for this account` on a rerun |
| `409` | `failed to create provider` with the code `conflict`, when the tenant already has a destination of that name |
| `409` | `erasure is deferred by a legal hold on this account` on `POST /api/v1/gdpr/erase` |
| `409` | `this erasure is running` on a rerun |
| `409` | `this tenant offers no data for export` on an export with no sections |
| `409` | `the export does not ask for an emailed code`, `the erasure does not ask for an emailed code` on a code route |
| `422` | `retry_policy.max_attempts must be between 1 and 10`, `retry_policy.backoff_seconds must be between 1 and 3600 when max_attempts is above 1` |
| `422` | `config.api_url must be an absolute http:// or https:// URL of at most 2048 characters` |
| `422` | `config.url must be an absolute https:// URL of at most 2048 characters`, `config must be an object with a url`, `config.timeout_seconds must be between 0 and 30` |
| `422` | `the destination address is not allowed` |
| `422` | `step_up_mail_unavailable` when email is checked on an install that cannot send mail |
| `429` | `an export of this account ran recently, try again later`, with `Retry-After` |
| `429` | `a code was sent recently, try again later`, with `Retry-After` |
| `429` | `step_up_throttled`, with `Retry-After` |
| `429` | `rate limit exceeded (<n> req/min per tenant)` on `GET /api/v1/analytics` |
| `503` | `aggregation failed` |
| `503` | `export is temporarily unavailable` on an export route, and `step_up_mail_unavailable` when the install cannot send mail now |
| `503` | `erasure is temporarily unavailable` on `POST /api/v1/gdpr/erase`, when the legal hold check fails, or on a rerun |
| `503` | `provider secrets cannot be stored right now`, code `analytics.secrets_unavailable`, when the instance has no `ENCRYPTION_KEY` |

## Related

- [API analytics](api-analytics.md): requests, errors and latency per endpoint.
- [Usage and quotas](usage-and-quotas.md): usage against plan limits.
- [Audit log](audit-log.md): the record daily active users are counted from.
