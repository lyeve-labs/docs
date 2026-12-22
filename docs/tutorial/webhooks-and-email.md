---
title: "12. Webhooks, events and email"
description: "Send trip changes to another service with a webhook, take in payloads from outside, replay the event log, and send mail through a provider, a template and a trigger."
sidebar:
  order: 12
covers:
  console:
    - "/admin/webhooks"
    - "/admin/webhooks/incoming"
    - "/admin/events"
    - "/admin/settings/email"
    - "/admin/settings/email/templates"
    - "/admin/settings/email/triggers"
  api:
    - "POST /api/admin/webhooks"
    - "POST /api/admin/webhooks/{id}/test"
    - "GET /api/admin/webhooks/{id}/deliveries/stats"
    - "POST /api/admin/incoming-webhooks"
    - "POST /api/v1/webhooks/in/{id}"
    - "GET /api/admin/events"
    - "POST /api/admin/events/replay"
    - "POST /api/admin/email/providers"
    - "POST /api/admin/email-templates"
    - "POST /api/admin/email/triggers"
verified:
  engine: v0.68.0
  console: v0.34.0
---

A change to a trip can reach other services on its own. In this lesson you send each trip
change to an address you control, and take a payload from another service in as a new trip.
Then you replay what was published, and send mail when a trip changes. You need the `trip` content
type from [lesson 3](model-content.md) and the trips from [lesson 4](write-and-publish.md).
The API steps need the session token from [lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That
token lasts 15 minutes, so sign in again when a call answers `401`.

Creating and changing a webhook or an incoming webhook takes the `super_admin` role. An admin
can read both kinds and test a webhook, and each page says that only a super admin can change
them.

## Send trip changes to another service

> **Included free** on every install, up to 25 webhooks per tenant.

Use an HTTPS address you control. Its host must resolve to a public address when you save.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Webhooks** and choose **New webhook**.
2. Enter `Trip changes` in **Name** and your address in **URL**.
3. Enter a long random value in **Signing secret**. It is optional, and with it each payload
   is signed with HMAC-SHA256.
4. Under **Events**, tick `after_create`, `after_update` and `after_delete`.
5. In **Content types**, which reads **Every content type**, pick `trip`.
6. Keep **Enabled** on and choose **Create**.

The new row shows **Trip changes**, its URL, the three events, `trip` and **Enabled**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Trip changes",
        "url": "https://hooks.example.com/lyeve",
        "events": ["after_create", "after_update", "after_delete"],
        "schemas": ["trip"],
        "secret": "replace-with-a-long-random-secret"
      }'
```

Put your receiver's address in `url`. The answer is `201` with the webhook and its `id`. It
never shows the secret:

```json
{"id": "85693b12-...", "name": "Trip changes", "url": "https://hooks.example.com/lyeve", "tenant_id": "default", "events": ["after_create", "after_update", "after_delete"], "schemas": ["trip"], "enabled": true, ...}
```

The `id` and the timestamps are shortened here. Copy the `id` into `WEBHOOK_ID`. A URL whose
host does not resolve, such as `hooks.example.com` itself, answers `400` with `invalid input`.

</div>
</div>

![Opening New webhook, filling in the name, URL and secret, ticking three events, picking trip and creating it.](./media/webhooks-and-email-new-webhook.mp4)

The form has more than the basics:

| Part | What it does |
|---|---|
| **Events** | Which writes send a delivery |
| **Content types** | Which content types it watches. Empty means every one |
| **Enabled** | Off keeps the webhook and sends nothing |
| **Delivery options** | **Payload template**, **JSONPath filter**, **Field filters**, **Retries** and **Retry delay (seconds)**. Empty uses the default |

The delivery options need the `webhook-pro` feature. On a free install the form still shows
them, and an option your license does not include cannot be saved.

## Test it and read the history

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. On the webhook's row, choose **Test webhook**, the flask icon. The outcome shows under
   the row's buttons.
2. Choose **Delivery history**, the clock icon. A drawer lists each delivery with its time,
   event, content type, status, duration and result.

A receiver that answers with a status from 200 to 299 shows in green, such as
`HTTP 204: No Content`. Any other answer shows in red, such as `HTTP 405: webhook test failed`,
and the history marks that delivery **Failed**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with what your receiver answered, such as
`{"success": true, "status_code": 204, "message": "No Content"}`. When the receiver refuses the
test, `success` is `false`.

```bash
curl http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/deliveries/stats \
  -H "Authorization: Bearer $TOKEN"
```

The answer counts the deliveries, such as
`{"total": 1, "success_count": 0, "failure_count": 1, "success_rate": 0, "avg_latency_ms": 127, "last_24h": 1}`.

</div>
</div>

![The delivery history of Trip changes after a test sent to an address that is not a receiver: the test answered 405 and is marked Failed.](./images/webhooks-and-email-test.png)

Edit a trip and save it to send a real delivery. It appears in the history as `after_update`
on `trip`.

**Rotate signing secret**, the key icon, asks first. Choose **Rotate**, and the new secret is
shown once in **Signing secret**, with a button to copy it. The old one stops working at
once, so copy the new one to the receiver.

[Add a webhook](../how-to/add-a-webhook.md) writes the receiver that checks the signature.
**Dead letters**, at the top of the page, lists the deliveries that failed every retry. The
**Retry** button in the history needs `webhook-pro`.

## Take in a payload from another service

> **Requires** a license with the `webhook-pro` feature.

An incoming webhook turns a JSON payload from another service into a new entry.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Incoming webhooks** and choose **New incoming webhook**.
2. Enter `Partner trips` in **Name**. In **Target content type**, which starts on the first
   type in the list, pick `trip`.
3. Enter a long random secret in **Signing secret**, and give it to the other service.
4. **Field map** starts with an example. Replace it with `{"name": "title"}`, which maps the
   payload's `name` to the trip's `title`.
5. Leave **IP allowlist** empty to take requests from any address. Keep **Enabled** on and
   choose **Create**.

The new card shows **Partner trips** as **Enabled**, with **Content type: trip**. It also shows
the address the other service posts to: `POST /api/v1/webhooks/in/` and the webhook's id.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/incoming-webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Partner trips",
        "secret": "replace-with-a-long-random-secret",
        "schema_name": "trip",
        "field_map": {"name": "title"}
      }'
```

The answer is `201` with the webhook and its `id`, without the secret. Copy the `id` into
`INCOMING_ID`.

</div>
</div>

On a free install the page says your license does not include creating or changing incoming
webhooks. **New incoming webhook** is turned off, and you can still delete the ones you have.

![The Incoming webhooks page on a free install, with the notice and New incoming webhook turned off.](./images/webhooks-and-email-incoming-free.png)

![The Incoming webhooks page on a licensed install, with the Partner trips endpoint and its address.](./images/webhooks-and-email-incoming-licensed.png)

To see it work, send what the other service would send. Only the API can do this. In this
script, `SECRET` is the webhook's signing secret:

```bash
BODY='{"name": "Lisbon weekend"}'
TS=$(date +%s)
NONCE=$(openssl rand -hex 16)
SIG=$(printf '%s.%s.%s' "$TS" "$NONCE" "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | sed 's/^.* //')

curl -X POST "http://localhost:3002/api/v1/webhooks/in/$INCOMING_ID" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Timestamp: $TS" \
  -H "X-Webhook-Nonce: $NONCE" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$BODY"
```

The answer is `201` with `{"status": "accepted"}`. A new trip named `Lisbon weekend` is in the
`trip` list, published at once. The same request sent again answers `409` with
`replayed request`, because each nonce is accepted once. A request with no signature headers
answers `400`.

[Webhooks](../features/webhooks.md#take-in-webhooks-from-other-services) lists every check the
endpoint makes.

## Replay what was published

> **Requires** a license with the `events` feature.

The event log keeps every event published in your tenant. A replay publishes the events of a
time window again, to webhooks, flows, the message broker, realtime clients and email
triggers.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Events**. The counters show the events **Recorded**, those
   **With errors** on this page, and the **Replays**. **Published** lists the log, and
   **With errors** beside its search box narrows it.
2. Under **Replay**, choose the date in **Replay from**. Then type the hour and the minute in
   the box beside it, which starts at `00:00`.
3. Enter `trip-backfill` in **Run name**.
4. Keep **Rehearse without publishing** ticked and choose **Rehearse**. The run counts the
   events and publishes nothing.
5. Untick it, and the button reads **Replay**. Choose it. The console asks first, naming the
   start time and the run. Choose **Replay** again to publish for real.

Each run is listed with its start, its run name, its status, its progress and its result. A
rehearsal's result ends with `(nothing was posted)`, such as
`3 replayed, 0 skipped, 0 failed (nothing was posted)`. A later run under the same name skips
the events that name already replayed.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/events/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"since": "2026-12-21T03:48:00Z", "handler": "trip-backfill", "dry_run": true}'
```

Put the start of your window in `since`, as an RFC 3339 time. The answer is `202` with the run
and its `run_id`, `"status": "running"`. Read the result with
`GET /api/admin/events/replay/{run_id}`, which shows `total_events`, `replayed`, `skipped` and
`failed`. Here, after a real run under the same name, it answered `"skipped": 1`.
`GET /api/admin/events` lists the log.

</div>
</div>

A real replay cannot be undone, and every listener gets the events again. Set the start time
before you replay. A start left at `00:00` replays everything published since that midnight.

![The Replay section of Events with three runs of trip-backfill: a rehearsal and a real run that each covered 119 events from a start left at midnight, and a later rehearsal over a shorter window that skipped the one event the real run had replayed. Below them, the log searched for trip.](./images/webhooks-and-email-replay.png)

## Add an email provider

> **Included free** on every install, with one SMTP provider per tenant. More providers and
> the Provider API transport need a license with the `email-pro` feature.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Email** and choose **New provider**.
2. Enter `primary` in **Name**, keep **SMTP** as the **Transport** and enter
   `no-reply@example.com` in **From address**.
3. Under **SMTP server**, enter your relay's **Host**. Keep `587` in **Port**, and enter its
   **Username** and **Password**. Leave **Implicit TLS** off, because port 587 starts in
   plain text.
4. Keep **Priority** at `0`, **Max per hour** at `0` for no limit, and **Status** on
   **Active**. Choose **Create**.

The provider is listed under **Provider pool** with **SMTP**, its host, its from address and
`active`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "primary",
        "transport": "smtp",
        "host": "smtp.example.com",
        "port": 587,
        "username": "mailer",
        "password": "use-a-secret-manager",
        "from_addr": "no-reply@example.com",
        "priority": 0
      }'
```

Use your own mail server in `host`. The answer is `201` with the provider, without the
password. The engine looks the name up when you save. A name that does not resolve, such as
`smtp.example.com` itself, answers `400` with `Invalid SMTP host: the name does not resolve`.

</div>
</div>

![Opening New provider, filling in the SMTP server and creating it.](./media/webhooks-and-email-provider.mp4)

The host must be a public address. **Fallback transport**, below the pool, holds the engine
settings used when the pool is empty or every provider fails. Only a super admin sees it, and
a change there applies at the next engine restart.

## Write a template

> **Included free** on every install, with five templates per tenant.

<div class="paths">
<div data-path="console">

1. On **Settings** > **Email**, choose **Templates**, then **New template**.
2. Keep **A blank template** in **Start from**, enter `trip-updated` in **Name** and keep
   **Active** in **Status**.
3. Enter `{{.Vars.title}} has changed` in **Subject**.
4. **Body** starts with a blank MJML layout. Write `{{.Vars.title}} was updated.` inside its
   `mj-text`, then choose **Create**.

The row shows `trip-updated`, its subject and `active`. **Preview trip-updated**, the eye
icon, renders the template with sample values such as a name. `title` is not one of them, so
it prints empty in the preview.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email-templates \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "trip-updated", "status": "active", "subject": "{{.Vars.title}} has changed", "mjml_source": "<mjml><mj-body><mj-section><mj-column><mj-text>{{.Vars.title}} was updated.</mj-text></mj-column></mj-section></mj-body></mjml>"}'
```

The answer is `201` with the template. A key that exists answers `409`. To preview it with your
own values, send them:

```bash
curl -X POST http://localhost:3001/api/admin/email-templates/key/trip-updated/preview \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"vars": {"title": "Danube by bike"}}'
```

The answer's `subject` is `Danube by bike has changed`, and its `html` holds the rendered
mail.

</div>
</div>

The two templates marked **Required**, `magic-link` and `password-reset`, are for sign-in
links and password resets. They cannot be deleted, and they count toward the five. The top
of the page shows how many slots are used, and when every slot is in use, the page says so.

## Mail when a trip changes

> **Requires** a license with the `email-pro` feature to create or edit a trigger. Listing
> and deleting are free.

<div class="paths">
<div data-path="console">

1. On **Settings** > **Email**, choose **Triggers**, then **New trigger**.
2. Enter `Trip updated` in **Name**, pick **A record is updated** in **When** and `trip` in
   **In**.
3. Pick `trip-updated` in **Template** and enter your address in **Send to**.
4. **Recipient field** starts as `email`, a field a trip does not have. Clear it.
5. Keep **Enabled** on and choose **Create**.

The row shows **Trip updated**, `A record is updated in trip`, `trip-updated` and your address.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email/triggers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Trip updated", "event": "after_update", "schema": "trip", "template_key": "trip-updated", "to_static": ["you@example.com"], "enabled": true}'
```

The answer is `201` with the trigger and its `id`.

</div>
</div>

Save a trip to send the mail. It goes through the first provider in the pool that can send.

On a free install the page says that triggers cannot be created or changed, and
**New trigger** is turned off. A tenant with no active template is told to create one first.

![The Email triggers page on a free install, with the notice and New trigger turned off.](./images/webhooks-and-email-triggers-free.png)

![Creating the Trip updated trigger on a licensed install.](./media/webhooks-and-email-triggers-licensed.mp4)

## Next

[13. Flows](flows.md) builds an endpoint that reads trips. For depth, read
[Webhooks](../features/webhooks.md), [Event replay](../features/event-replay.md) and
[Email](../features/email.md).
