---
title: Webhooks
description: "Call your HTTP endpoint with a signed request when content changes, and retry what fails. Turn payloads from other services into entries."
sidebar:
  order: 78
covers:
  console: ["/admin/webhooks", "/admin/webhooks/incoming"]
  api:
    - "DELETE /api/admin/incoming-webhooks/{id}"
    - "DELETE /api/admin/webhook-dead-letters/{id}"
    - "DELETE /api/admin/webhooks/{id}"
    - "GET /api/admin/incoming-webhooks"
    - "GET /api/admin/webhook-dead-letters"
    - "GET /api/admin/webhooks"
    - "GET /api/admin/webhooks/health"
    - "GET /api/admin/webhooks/{id}/attempts"
    - "GET /api/admin/webhooks/{id}/deliveries"
    - "GET /api/admin/webhooks/{id}/deliveries/search"
    - "GET /api/admin/webhooks/{id}/deliveries/stats"
    - "GET /api/admin/webhooks/{id}/health"
    - "GET /api/admin/webhooks/{id}/retry-config"
    - "POST /api/admin/incoming-webhooks"
    - "POST /api/admin/webhook-dead-letters/{id}/dismiss"
    - "POST /api/admin/webhook-dead-letters/{id}/replay"
    - "POST /api/admin/webhooks"
    - "POST /api/admin/webhooks/{id}/deliveries/{delivery_id}/retry"
    - "POST /api/admin/webhooks/{id}/preview"
    - "POST /api/admin/webhooks/{id}/rotate-secret"
    - "POST /api/admin/webhooks/{id}/test"
    - "POST /api/v1/webhooks/in/{id}"
    - "PUT /api/admin/incoming-webhooks/{id}"
    - "PUT /api/admin/webhooks/{id}"
    - "PUT /api/admin/webhooks/{id}/retry-config"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, up to 25 outbound webhooks per tenant with signed delivery and the default retry policy. More webhooks, payload templates, filters, retry policies, dead-letter replay, delivery search and incoming webhooks need a license with the `webhook-pro` feature. See [pricing](https://lyeve.com/pricing/).

A webhook calls a URL you choose each time an entry is created, updated or
deleted. A build, a cache purge or a sync then starts on its own. Each
request is signed with your secret and recorded, and a failed one is retried.

An incoming webhook works the other way. Another service posts JSON to
LyEve, and LyEve creates an entry from it.

:::tip[Best for]
- **Rebuilding a static site.** Call your build hook when a `post` is
  published, updated or removed.
- **Keeping another system in sync.** Send the changed fields of a `product`
  to your search index, CRM or cache layer as soon as they are saved.
- **Chat notifications.** Reshape the body with a payload template so a chat
  service's incoming-webhook URL accepts it as a message.
- **Taking data in from another service.** Point a shop or a form service at an
  incoming webhook, and each signed payload becomes an entry.
- **Your own events from a flow.** The `webhook.deliver` node sends a payload
  you build, such as `order.paid`, through the same signing and retries.
:::

:::note[Use something else when]
- Several systems consume every change, or you already run a broker.
  [Message broker events](message-broker-events.md) publish each change once
  to NATS, Kafka or RabbitMQ.
- A browser or app should update live. [Realtime](realtime.md) pushes changes
  over Server-Sent Events or WebSocket.
- A receiver was down and missed a window of changes.
  [Event replay](event-replay.md) sends the stored events again.
- The call needs logic, several steps or a response. [Flows](flows.md) do that.
:::

## In the console

Open **Delivery > Webhooks**. The table lists each webhook with its **Name**,
**URL**, **Events**, **Content types** and **Status**. The search box finds a
webhook by name, URL, event or content type. **All**, **Enabled** and
**Disabled** narrow the list by status.

Each row ends with six buttons. Hold the pointer over one to see its name:

| Button | Icon | What it does |
|---|---|---|
| **Test webhook** | flask | Sends a test delivery now. |
| **Delivery history** | clock | Lists the webhook's recent deliveries. |
| **Rotate signing secret** | key | Replaces the secret after you confirm. |
| **Edit** | pencil | Opens the webhook's form. |
| **Duplicate** | two pages | Opens a copy, disabled and without the secret. |
| **Delete** | trash can | Deletes the webhook after you confirm. |

**Dead letters**, at the top of the page, opens the **Dead letter queue**. It
holds the deliveries that failed on every attempt.

![The Webhooks page listing two webhooks, Rebuild site enabled for post and Search index sync disabled for post and author, each with its URL, its after_create, after_update and after_delete events and its action buttons.](images/webhooks.png)

**New webhook** opens a form with **Name**, **URL**, **Signing secret**,
**Events**, **Content types** and **Enabled**. Below them, **Delivery
options** holds the payload template, the filters and the retry settings. The
**Events** boxes are `after_create`, `after_update` and `after_delete`.

Open **Delivery > Incoming webhooks** for the endpoints other services post
to. Each card shows the webhook's name, whether it is enabled, its content
type and the address to post to. **New incoming webhook** adds one.

![The Incoming webhooks page with one enabled webhook, Guest posts, which creates post entries from payloads sent to its POST /api/v1/webhooks/in address.](images/webhooks-incoming.png)

The sections below cover the same tasks with the Admin API. They also show the
payload your endpoint receives and how retries work.

## How it works

![After an entry is saved, each matching webhook sends a POST to its URL. A 2xx is delivered, a failure is retried after growing waits, and a delivery that runs out of attempts waits in the dead-letter queue.](images/webhook-delivery.svg)

| Step | What happens |
|---|---|
| Change | An entry is created, updated or deleted, and the write is saved. |
| Match | Each enabled webhook of the tenant checks the event, the content type and its filters. |
| Deliver | A `POST` goes to the URL, signed when the webhook has a secret. Your endpoint has 10 seconds to answer. Any `2xx` status is a success. |
| Retry | A failure is retried in the background by the webhook's retry policy. A retry has 30 seconds to answer. |
| Dead letter | A delivery that fails on its last attempt moves to the dead-letter queue. You can read or delete it there. With `webhook-pro` you can also replay or dismiss it. |

A webhook fires after the change is saved, so a slow or failing endpoint never
delays or blocks a write. A tenant's webhooks see only that tenant's content.

## Try it

Before you start:

- For the console steps, sign in to LyEve Console as a super admin.
- For the API steps, put an admin token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.
- Creating a webhook needs the `super_admin` role.
- The steps use a content type named `post`, such as the one in
  [Create your first content type](../getting-started/first-content-type.md).

**1. Create a webhook.** Use an HTTPS address you control. Its host must
resolve to a public address when you save.

<div class="paths">
<div data-path="console">

1. Open **Delivery > Webhooks** and choose **New webhook**.
2. Enter `Rebuild site` in **Name** and your endpoint's address in **URL**.
3. Enter a long random value in **Signing secret**, and keep a copy for your
   receiver.
4. Under **Events**, tick `after_create`, `after_update` and `after_delete`.
5. Open **Content types**, which reads **Every content type**, and pick `post`.
6. Choose **Create**.

The new webhook appears in the table as **Enabled**. The console form has no
field list, so this webhook sends every field of the entry.

</div>
<div data-path="api">

Replace the example URL with your endpoint's address. The example host does
not resolve, so it answers `400` with `invalid input` until you change it:

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Rebuild site",
        "url": "https://build.example.com/hooks/lyeve",
        "events": ["after_create", "after_update", "after_delete"],
        "schemas": ["post"],
        "include_fields": ["id", "title", "slug"],
        "secret": "replace-with-a-long-random-secret"
      }'
```

`schemas` lists the content types to fire for. `include_fields` keeps only
those fields in the payload. The answer is `201` with the webhook, which never
shows the secret:

```json
{"id": "8a3420ae-0f6f-4d5d-ae18-aac951c46a1b", "name": "Rebuild site", "url": "https://build.example.com/hooks/lyeve", "tenant_id": "default", "events": ["after_create", "after_update", "after_delete"], "schemas": ["post"], "enabled": true, "include_fields": ["id", "title", "slug"], "created_at": "2026-12-17T14:59:21.919668Z", "updated_at": "2026-12-17T14:59:21.919668Z"}
```

Copy `id` into `WEBHOOK_ID` for the next steps.

</div>
</div>

**2. Send a test delivery to your endpoint.**

<div class="paths">
<div data-path="console">

On the webhook's row, choose **Test webhook**, the flask icon. The result
appears under the row's buttons. A success reads like `HTTP 200: OK`. An
endpoint that refuses the request reads like `HTTP 405: webhook test failed`.

![A webhook named Rebuild site is created for post changes, and a test delivery answers HTTP 200.](./media/webhooks-new-webhook.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

This answer came from an endpoint that refuses `POST`:

```json
{"success": false, "status_code": 405, "message": "webhook test failed"}
```

`status_code` is your endpoint's answer. When it is a `2xx`, `success` is
`true` and `message` is the status text, such as `OK`.

</div>
</div>

The test body is `{"event": "test", "schema": "*", "data": {"message":
"webhook test from LyEve"}}` with a `timestamp`. The field lists trim it too.
With the `include_fields` of the API example, `data` arrives as `{}`. A failed
test is retried like any other delivery.

**3. Read how deliveries have gone.**

<div class="paths">
<div data-path="console">

On the webhook's row, choose **Delivery history**, the clock icon. The
**Delivery history for Rebuild site** panel lists each delivery with its
**Time**, **Event**, **Content type**, **Status**, **Duration** and
**Result**. A failed delivery has a **Retry this delivery** button in its
**Retry** column. The panel shows no totals.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/deliveries/stats \
  -H "Authorization: Bearer $TOKEN"
```

After the refused test above, the totals read:

```json
{"total": 1, "success_count": 0, "failure_count": 1, "success_rate": 0, "avg_latency_ms": 146, "last_24h": 1}
```

`success_rate` is a percentage. `avg_latency_ms` is the average time your
endpoint took to answer, in milliseconds.

</div>
</div>

To write the receiver that checks the signature, follow
[Add a webhook](../how-to/add-a-webhook.md).

## Free and webhook-pro

| | Free | With `webhook-pro` |
|---|---|---|
| Outbound webhooks per tenant | 25, enabled or not | Unlimited |
| Each webhook | Create, update, delete, test, rotate the secret, `schemas`, `events`, `headers` and the field lists | Also `payload_template`, `field_filters`, `jsonpath_filter` and its own retry numbers |
| Retries | The default [retry policy](#retry-policy) | A policy of your own per webhook |
| Dead letters | List, read and delete | Also replay and dismiss |
| History | Deliveries, stats, attempts and health | Also delivery search, the payload preview and retrying one delivery |
| Incoming webhooks | List, read, delete, and receive on the ones you hold | Also create and update |

The license is checked on every request. When a license lapses:

- A webhook set up with `webhook-pro` keeps delivering with its template,
  filters and retry policy.
- Incoming webhooks keep receiving.
- An update that resends the paid values the webhook already stores is
  accepted.

Without `webhook-pro`, creating a 26th webhook answers `402`:

```json
{"error": "cap_exceeded", "cap": "webhook.endpoints", "limit": 25, "current": 25, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-webhook-pro&utm_campaign=webhook.endpoints&utm_medium=product&utm_source=admin"}
```

`upgrade_url` opens the pricing page on the `webhook-pro` capability. The
`X-Upgrade-URL` response header carries the same link.

Setting a paid option without the license also answers `402`:

```json
{"error": "payment_required", "plugin": "webhook", "feature": "feature:webhook-pro", "upgrade_url": ""}
```

## What your endpoint receives

Without a payload template, the body is a JSON envelope. This is the body an
`after_update` sent when a `post` titled `Pricing` was renamed
`Pricing update`:

```json
{
  "event": "after_update",
  "schema": "post",
  "data": {
    "_status": "published",
    "author_id": null,
    "body": "\u003cp\u003eHello\u003c/p\u003e",
    "cover": null,
    "id": "ffba8ebc-ef96-4e0e-86de-fa60f8d736cf",
    "slug": "pricing",
    "summary": null,
    "title": "Pricing update"
  },
  "old_data": {
    "_status": "published",
    "author_id": null,
    "body": "\u003cp\u003eHello\u003c/p\u003e",
    "cover": null,
    "slug": "pricing",
    "summary": null,
    "title": "Pricing"
  },
  "timestamp": "2026-12-17T15:00:07Z"
}
```

| Key | What it holds |
|---|---|
| `event` | `after_create`, `after_update` or `after_delete`, or `test` for a test delivery. A webhook that subscribes to a [content type event](#content-type-events) gets that event's name. |
| `schema` | The content type's name. |
| `data` | The entry as it is now. On `after_delete`, the entry as it was. |
| `old_data` | Every value the entry had before the change. Sent on `after_update` only. |
| `timestamp` | When the change was sent, in RFC 3339 format and UTC. |

`data` holds the entry's `id` and each field under its own name. It also holds
`_status` when the content type has drafts. A relation to one entry arrives
under its key column, such as `author_id`. A field with no value arrives as its
default, or as `null` when it has none. An entry saved in the console arrives
in the same shape as one saved with the API.

The field lists trim `data` only, so `old_data` always arrives whole. With the
`include_fields` of step 1, the same change sends
`"data": {"id": "ffba8ebc-ef96-4e0e-86de-fa60f8d736cf", "slug": "pricing", "title": "Pricing update"}`.

The body escapes `<`, `>` and `&` as `\u003c`, `\u003e` and `\u0026`. Any
JSON parser reads them back as the original characters, so `body` above
reads `<p>Hello</p>`.

[Access rules](access-rules.md) do not apply to a delivery. `data` and
`old_data` carry every field, including one a rule hides from a role. The
delivery history, the delivery search and the dead letters keep those bodies.
Reading them applies the reader's rules:

- A content type the reader may not read answers with no body.
- A field the reader's mask hides is left out.

Every delivery carries these request headers:

| Header | When | Value |
|---|---|---|
| `Content-Type` | always | `application/json` |
| `X-Webhook-Event` | always | The event, such as `after_create` |
| `X-Webhook-Schema` | always | The content type |
| `X-Webhook-Timestamp` | with a secret | Unix seconds when the request was signed |
| `X-Webhook-Nonce` | with a secret | A random UUID, new for every request |
| `X-Webhook-Algorithm` | with a secret | `sha256` |
| `X-Webhook-Signature` | with a secret | `sha256=` and the HMAC described below |
| `X-Webhook-Retry` | on a retry | `true` |
| `X-Webhook-Replay` | on a dead-letter replay | `true` |

**The signature** is an HMAC-SHA256 of one string, keyed with the secret's
bytes as you typed it. The string is `<timestamp>.<nonce>.<raw body>`:

1. The `X-Webhook-Timestamp` value.
2. A period.
3. The `X-Webhook-Nonce` value.
4. A period.
5. The body bytes exactly as received.

The header carries `sha256=` followed by the lowercase hex digest. Every
attempt, retry and replay is signed again with a fresh timestamp and nonce.
[Add a webhook](../how-to/add-a-webhook.md) has receivers in Node.js and
Python that check it.

Your endpoint has 10 seconds to answer, so reply first and do slow work
afterward. At most 3 redirects are followed. A delivery can arrive more than
once, so deduplicate on a stable key, such as `data.id` with `event` and
`timestamp`.

### Content type events

A webhook can also subscribe to what happens to a content type's definition:

| Event | Sent when |
|---|---|
| `schema.created` | A content type is created. |
| `schema.updated` | A save changes a content type's definition. |
| `schema.renamed` | A content type is renamed. |
| `schema.deleted` | A content type is deleted. |
| `schema.drop_queued` | A save removes fields, and dropping their values waits for a migration. |
| `schema.drop_applied` | The migration drops those values. |
| `schema.retype_refused` | A save that changes a field's type is refused. |
| `content.validation_refused` | Content writes were refused by a validation rule. Sent once a minute for each content type, with the count. |

These deliveries use the same envelope. `schema` is the content type's name,
so `schemas` filters them like content events. `data` carries the type's
`name` and other names, such as a version or the affected fields. It never
carries a value. `content.validation_refused` sends `schema`, `count` and
`window`, the length of the counted period in seconds.

## Webhook fields

`POST /api/admin/webhooks` creates a webhook. `PUT /api/admin/webhooks/{id}`
replaces it and takes the same body. A field the API does not know is refused
with `400` and `invalid JSON`.

<details>
<summary>Every field</summary>

| Field | Meaning | Default |
|---|---|---|
| `name` | A label. | required |
| `url` | Starts with `http://` or `https://`. The host must resolve to a public address. This is checked on save and again before every send. | required |
| `events` | Any of `after_create`, `after_update` and `after_delete`, and the [content type events](#content-type-events). Any other name is refused. A webhook with no events never fires. | none |
| `schemas` | Content types to fire for. Left empty, the webhook also fires when a content type itself changes. That delivery has `"schema": "sys_schemas"`, and `data` holds the type's `name` and an `action`. A deleted type sends `after_delete`, and every other change sends `after_create`. | every content type |
| `secret` | Signing secret, at least 16 characters. Encrypted at rest and never returned. | none, so requests are unsigned |
| `enabled` | Whether it fires. | `true` |
| `headers` | Extra request headers. Values are templates, like `payload_template`. A header whose name contains `auth`, `token`, `secret`, `key`, `signature`, `password`, `session` or `cookie` reads back as `[redacted]`. Send `[redacted]` back on update to keep the stored value. | none |
| `payload_template` | A template that replaces the envelope. It must render JSON. Needs `webhook-pro`. | the envelope |
| `field_filters` | Fire only when each named field equals the given string, such as `{"featured": "true"}`. Needs `webhook-pro`. | none |
| `jsonpath_filter` | Fire only when an expression on the envelope holds, such as `$.data.total > 100`. Needs `webhook-pro`. | none |
| `include_fields`, `exclude_fields` | Fields to keep in, or drop from, `data`. Use one or the other. | all fields |
| `max_response_size` | Bytes of your endpoint's answer to read. | 1 MiB |
| `max_retries`, `retry_delay_seconds` | The number of retries after the first delivery, and the wait in seconds before the first retry. They apply while the webhook has no [retry policy](#retry-policy) of its own. Once you set a policy, it wins. Needs `webhook-pro`. | the default policy |

An admin token sees every header value as `[redacted]`. It sees a URL with a
path or query as its scheme and host followed by `/[redacted]`.

</details>

## Send only what matters

You can narrow which changes fire and shape what is sent. The filters, the
template and the preview need `webhook-pro`. The rest is free:

- `schemas` and `events` pick the content types and the kinds of change.
- `field_filters` compares field values as text, so `{"featured": "true"}`
  fires only for featured entries.
- `jsonpath_filter` takes one comparison on the envelope: `==`, `!=`, `>`,
  `>=`, `<` or `<=`. The path before it starts with `$.event`, `$.schema`,
  `$.data`, `$.old_data` or `$.timestamp`. A path alone fires when its value
  is set and is not `false` or `0`.
- `include_fields` or `exclude_fields` trims `data`. Only the API sets them,
  because the console form has no field lists.

A `payload_template` replaces the envelope with your own JSON. It is a Go
template. It sees the entry as `.Data` and the previous values as `.OldData`.
It has the helpers `toJSON`, `defaultVal`, `ifSet`, `ifCond`, `ifEq`, `ifNeq`
and `dict`.

For example, this webhook posts a chat message for one title only:

<div class="paths">
<div data-path="console">

1. On **Delivery > Webhooks**, choose **New webhook**.
2. Enter `Chat notice` in **Name** and the chat service's address in **URL**.
3. Tick `after_create` under **Events**, and pick `post` in **Content types**.
4. Under **Delivery options**, enter `{"text": "New post: {{.Data.title}}"}`
   in **Payload template**.
5. Enter `title=Launch` in **Field filters**. Each line holds one
   `field=value`.
6. Choose **Create**.

A post titled `Launch` now sends `{"text":"New post: Launch"}`. A post with any
other title sends nothing. To filter on a condition instead, enter it in
**JSONPath filter**, such as `$.data.title == "Launch"`.

</div>
<div data-path="api">

Put the chat service's address in place of the example URL, which does not
resolve:

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Chat notice", "url": "https://chat.example.com/hooks/lyeve", "events": ["after_create"], "schemas": ["post"], "payload_template": "{\"text\": \"New post: {{.Data.title}}\"}", "field_filters": {"title": "Launch"}}'
```

The answer is `201` with the new webhook. Copy its `id` into `CHAT_ID`. A post
titled `Launch` now sends `{"text":"New post: Launch"}`. A post with any other
title sends nothing.

An update replaces the whole record, so send every writable field. A field you
leave out is cleared. Only `secret` keeps its stored value when left out. This
update swaps the field filter for a JSONPath condition. Its retry and size
values are the defaults:

```bash
curl -X PUT http://localhost:3001/api/admin/webhooks/$CHAT_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Chat notice",
        "url": "https://chat.example.com/hooks/lyeve",
        "events": ["after_create"],
        "schemas": ["post"],
        "enabled": true,
        "headers": {},
        "payload_template": "{\"text\": \"New post: {{.Data.title}}\"}",
        "field_filters": {},
        "jsonpath_filter": "$.data.title == \"Release\"",
        "include_fields": [],
        "exclude_fields": [],
        "max_retries": 4,
        "retry_delay_seconds": 30,
        "max_response_size": 1048576
      }'
```

The answer is `200` with the stored webhook. A post titled `Release` now sends
`{"text":"New post: Release"}`, and a post titled `Launch` sends nothing.

</div>
</div>

To see what a template renders, call the preview over the API. The console has
no preview. `POST /api/admin/webhooks/{id}/preview` renders the template and
the headers against the `event`, `schema`, `data` and `old_data` you send. It
applies the field lists but not the filters:

```bash
curl -X POST http://localhost:3001/api/admin/webhooks/$CHAT_ID/preview \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event": "after_create", "schema": "post", "data": {"title": "Release"}}'
```

```json
{"payload": "{\"text\": \"New post: Release\"}", "fields_used": ["title"]}
```

Send `{}` to render against sample values instead. A request with no body
answers `400` with `invalid JSON`.

## Retry policy

A delivery fails on an error, a timeout or a status outside `2xx`. A failed
delivery is retried in the background. The worker looks for due retries every
30 seconds.

With the default policy, a failed delivery is retried 30, 60, 120 and 240
seconds after each failed attempt. When the fifth attempt fails, the delivery
moves to the dead-letter queue.

With `webhook-pro` you can change this per webhook in two ways:

- In the console, **Delivery options** on the webhook's form has **Retries**
  and **Retry delay (seconds)**. They set the `max_retries` and
  `retry_delay_seconds` fields.
- Over the API, a retry policy sets every number. It wins over the two fields
  once a webhook has one.

```bash
curl -X PUT http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/retry-config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"max_attempts": 5, "base_delay_ms": 5000, "max_delay_ms": 20000, "strategy": "exponential", "enabled": true}'
```

The answer is `200` with the stored policy:

```json
{"id": "e2260b6d-6324-4e3d-9bb3-9f04bcb37c7b", "webhook_id": "8a3420ae-0f6f-4d5d-ae18-aac951c46a1b", "max_attempts": 5, "base_delay_ms": 5000, "max_delay_ms": 20000, "strategy": "exponential", "enabled": true, "created_at": "2026-12-17T14:59:43.85616Z", "updated_at": "2026-12-17T14:59:43.855736Z"}
```

| Field | Meaning | Default | Range |
|---|---|---|---|
| `max_attempts` | Attempts, the first delivery included, before the delivery moves to the dead-letter queue | `5` | 1 to 100 |
| `base_delay_ms` | The wait before the first retry, in milliseconds. The strategy grows it from there. | `30000` | up to 3600000 |
| `max_delay_ms` | The longest single wait, in milliseconds | `600000` | up to 86400000 |
| `strategy` | `exponential` doubles the wait each time, `linear` adds `base_delay_ms` each time, and `fixed` keeps it. No wait passes `max_delay_ms`. | `exponential` | |
| `enabled` | Whether failed deliveries are retried | `true` | |

A `0` or a missing number takes the default. A value above its range answers
`400` with `invalid input`. A negative value answers `400` with a
`validation failed` message that names the field.

`GET` on the same path reads the stored policy, or the defaults when there is
none. It does not show a webhook's own `max_retries` and
`retry_delay_seconds`. A retry goes out at the first check after its wait
ends, so the times in the history are rounded up to those checks.

## Replay or dismiss a dead letter

A delivery that fails on its last attempt moves to the dead-letter queue. To
see the queue:

<div class="paths">
<div data-path="console">

On **Delivery > Webhooks**, choose **Dead letters**. The **Dead letter queue**
panel lists each entry with its **Webhook**, **Event**, **Content type**,
**Last error**, **Status** and **Dead at** time. The number of attempts is
under the status. An empty queue reads **No dead letters**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/webhook-dead-letters?status=pending" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "data": [
    {
      "id": "239451c2-4aad-4d16-8ab7-26ccd35bd79d",
      "webhook_id": "8a3420ae-0f6f-4d5d-ae18-aac951c46a1b",
      "webhook_name": "Rebuild site",
      "webhook_url": "https://build.example.com/hooks/lyeve",
      "event_type": "test",
      "schema_name": "*",
      "request_body": "{\"event\":\"test\",\"schema\":\"*\",\"data\":{},\"timestamp\":\"2026-12-17T14:59:26Z\"}",
      "last_status_code": 405,
      "last_error": "non-2xx response: 405 Method Not Allowed",
      "total_attempts": 5,
      "status": "pending",
      "dead_at": "2026-12-17T15:02:15.583501Z",
      "created_at": "2026-12-17T15:02:15.583501Z"
    }
  ],
  "licensed": true,
  "limit": 50,
  "offset": 0,
  "total_count": 1
}
```

`request_body` is the body that was sent. `licensed` says whether this install
can replay and dismiss.

</div>
</div>

An entry's `status` is `pending`, `replayed` or `dismissed`. Replaying and
dismissing need `webhook-pro`. Reading and deleting an entry are free.

<div class="paths">
<div data-path="console">

Each pending entry in the **Dead letter queue** has three buttons:

- **Replay** sends the same body again. The row reads **Delivered (HTTP 200)**
  when the endpoint takes it. Otherwise it reads, for example, **The receiver
  returned HTTP 405. The entry is still pending.**
- **Dismiss** marks the entry handled without sending. The row reads
  **Dismissed**.
- **Delete permanently** removes the entry for good. It asks you to confirm
  first.

**Replay** and **Dismiss** do not ask for confirmation. Without the license,
the first replay or dismissal is refused. The queue then says your license
does not include them and that you can still delete entries.

</div>
<div data-path="api">

Replay an entry, with its `id` from the list in place of `$DEAD_LETTER_ID`:

```bash
curl -X POST http://localhost:3001/api/admin/webhook-dead-letters/$DEAD_LETTER_ID/replay \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"http_status": 405, "id": "239451c2-4aad-4d16-8ab7-26ccd35bd79d", "status": "replayed"}
```

The body is sent again and signed afresh. `status` always reads `replayed`, so
read `http_status`. The entry is marked replayed only when `http_status` is a
`2xx`. Otherwise it stays pending.

To mark an entry handled without sending, use `dismiss`:

```bash
curl -X POST http://localhost:3001/api/admin/webhook-dead-letters/$DEAD_LETTER_ID/dismiss \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"id": "239451c2-4aad-4d16-8ab7-26ccd35bd79d", "status": "dismissed"}
```

Either call answers `409` with `dead letter entry is not pending` once the
entry has left `pending`.

</div>
</div>

## Read the history

Every attempt is recorded with its status code, duration, request body, retry
count and error.

In the console, **Delivery history** on a webhook's row lists its deliveries.
On a failed one, **Retry this delivery** sends it again and shows the result
under the button. Retrying needs `webhook-pro`. Delivery search and the
payload preview have no screen in the console.

<details>
<summary>History and health routes</summary>

| Route | Returns |
|---|---|
| `GET /api/admin/webhooks/{id}/deliveries` | The latest deliveries as a list, newest first. `limit` defaults to 50, at most 500. With `offset`, it answers `{"data", "total_count", "limit", "offset"}` and `limit` is at most 200. |
| `GET /api/admin/webhooks/{id}/deliveries/search` | Needs `webhook-pro`. `{"total", "limit", "offset", "items"}`, filtered by `event`, `schema`, `q`, `success`, `since`, `until` (RFC 3339), `limit` (at most 200) and `offset`. |
| `GET /api/admin/webhooks/{id}/deliveries/stats` | `total`, `success_count`, `failure_count`, `success_rate`, `avg_latency_ms` and `last_24h`. `since` narrows it. |
| `GET /api/admin/webhooks/{id}/attempts` | Each attempt of a failed delivery's retry chain, with `attempt_num` and `status`, paginated. |
| `GET /api/admin/webhooks/{id}/health` | `total_attempts`, `success_count`, `failed_count`, `exhausted_count`, `dlq_pending`, `average_duration_ms` and `healthy`. |
| `GET /api/admin/webhooks/health` | `total_webhooks`, `healthy_webhooks`, `unhealthy_webhooks`, `pending_retries`, `total_dlq` and `pending_dlq`. |
| `POST /api/admin/webhooks/{id}/deliveries/{delivery_id}/retry` | Needs `webhook-pro`. Sends one delivery again now and answers `{"success", "status_code", "message", "delivery_id"}`. Refused with `400` on a disabled webhook. |

`healthy` turns `false` once a webhook has five or more recorded attempts and
fewer than 90% of them succeeded. Only failed deliveries start attempts, so a
webhook whose deliveries all succeed stays healthy.

</details>

The history keeps every delivery until its webhook is deleted. To delete old
deliveries on a schedule, set `WEBHOOK_DELIVERY_RETENTION_DAYS` to the number
of days to keep. The instance then deletes older deliveries at start and every
hour after, for every tenant. A failed delivery that still has retries to come
is never deleted, whatever its age, because a retry sends its payload again.
Unset, `0`, a negative value or a value that is not a number keeps every
delivery.

## Get told when a delivery fails

When a delivery moves to the dead-letter queue, the instance publishes a
`webhook.delivery_failed` event. A [flow](flows.md) starts on it with an event
trigger:

```json
{ "type": "trigger.event", "config": { "kind": "system", "name": "webhook.delivery_failed" } }
```

The event carries `tenant_id`, `webhook_id`, `webhook_name`, `dead_letter_id`,
`event_type`, `schema` and `total_attempts`. It also carries
`last_status_code` when the endpoint answered. Read the error text from the
dead letter itself.

## Rotate the secret

Rotating gives the webhook a new signing secret. The old secret stops working
at once, so update your receiver right after. Rotating needs the `super_admin`
role.

<div class="paths">
<div data-path="console">

1. On the webhook's row, choose **Rotate signing secret**, the key icon.
2. The console asks **Rotate the signing secret for Rebuild site?** Choose
   **Rotate**.
3. The **New signing secret for Rebuild site** dialog shows the new secret.
   Copy it with the copy button next to **Signing secret**.
4. Choose **Close**. The secret is not shown again.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/rotate-secret \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

`{}` generates a new secret. To set your own, send
`{"new_secret": "..."}` with at least 16 characters. The answer carries the
secret once, so save it now:

```json
{"new_secret": "e5c1485f-fc7b-41ff-9165-22eca3d14e64", "webhook": {"id": "8a3420ae-0f6f-4d5d-ae18-aac951c46a1b", "name": "Rebuild site", "secret_rotated_at": "2026-12-17T15:00:40.754588Z"}}
```

`webhook` also carries the webhook's other fields. The request body is
required, and a request with none answers `400` with `invalid JSON`.

</div>
</div>

## Take in webhooks from other services

An incoming webhook turns a JSON payload from another service into a new
entry. A field map says which payload key fills which field. Creating or
changing one needs the `super_admin` role and `webhook-pro`.

<div class="paths">
<div data-path="console">

1. Open **Delivery > Incoming webhooks** and choose **New incoming webhook**.
2. Enter `Guest notes` in **Name**, and pick `post` in **Target content type**.
3. Enter a long random value in **Signing secret**, and give it to the other
   service.
4. In **Field map**, enter `{"headline": "title", "text": "body"}`. This maps
   the payload's `headline` to the entry's `title`, and `text` to `body`.
5. Leave **IP allowlist** empty to take requests from any address. To limit
   them, enter one address or CIDR range per line.
6. Choose **Create**.

The new card shows **Guest notes** as **Enabled**, with **Content type:
post**. It also shows the address the other service posts to:
`POST /api/v1/webhooks/in/` followed by the webhook's id.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/incoming-webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Guest notes",
        "secret": "replace-with-a-long-random-secret",
        "schema_name": "post",
        "field_map": {"headline": "title", "text": "body"},
        "allowed_ips": []
      }'
```

`schema_name` is the target content type. `allowed_ips` takes addresses and
CIDR ranges, and an empty list takes requests from any address. The answer is
`201` with the webhook, without the secret:

```json
{"id": "94418776-8103-413c-a12c-b47f29777ee5", "name": "Guest notes", "schema_name": "post", "field_map": {"headline": "title", "text": "body"}, "allowed_ips": [], "tenant_id": "default", "enabled": true, "created_at": "2026-12-17T15:00:46.9354Z", "updated_at": "2026-12-17T15:00:46.9354Z"}
```

Copy `id` into `INCOMING_ID`.

</div>
</div>

The field map cannot be empty, and keys you do not map are ignored. A map that
targets `id` or `tenant_id` is refused, because the engine sets those.

The other service posts to `POST /api/v1/webhooks/in/{id}` on the Content API,
with no credential. With a secret, it signs the request the way LyEve signs
outbound deliveries. In this script, `SECRET` is the webhook's signing secret:

```bash
BODY='{"headline": "Guest note", "text": "Sent from another service"}'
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

A good request answers `201`:

```json
{"status": "accepted"}
```

The new `post` has `Guest note` as its title and is published at once. An
entry created this way does not fire outbound webhooks.

A field map target the content type does not define is left out of the
entry, and the rest is stored. The answer then names those targets in
`left_out`. For example, a map that sends `posted` to `created_at` on `post`
answers `{"status": "accepted", "left_out": ["created_at"]}`.

The endpoint checks each request:

- With a secret, `X-Webhook-Timestamp` and `X-Webhook-Nonce` are required. The
  signature may also come in `X-Hub-Signature-256`. A `sha384=` or `sha512=`
  prefix picks that hash.
- The timestamp may be at most 5 minutes old and 30 seconds ahead. A nonce is
  accepted once.
- With `allowed_ips`, any other address is refused.
- Only the first 1 MiB of the body is read. Each address may send 50 requests
  a second, with bursts of 100.
- The request's host decides the tenant, as on every public route. Post to the
  owning tenant's own domain. See [Tenants](tenants.md).
- An unknown or disabled id answers `404`.

Without a secret the endpoint accepts anyone who knows its id, so always set
one.

## Use it in flows

The `webhook.deliver` node posts a payload to one of the tenant's webhooks.
You name the webhook by id or name, and choose the event name. The webhook's
template, headers, field lists, signing, history and retries apply. A disabled
webhook is refused, and a test run sends nothing. The node needs `flow-pro`,
because it sends a payload of your own outside the instance. See
[Flows](flows.md).

## Settings

| Variable | What it does | Default |
|---|---|---|
| `WEBHOOK_ALLOWED_PRIVATE_NETWORKS` | Comma-separated CIDR ranges or addresses that webhooks may reach although they are private, such as an internal event sink. Checked on save and on every send. | none |
| `ENCRYPTION_KEY` | Encrypts signing secrets at rest, with the other stored credentials. At least 32 characters, and different from `JWT_SECRET`. | required |
| `WEBHOOK_DELIVERY_RETENTION_DAYS` | Days of delivery history to keep. Older deliveries are deleted at start and then every hour, except a failed one with retries still to come. Zero, a negative number or a value that is not a number keeps every delivery. See [Read the history](#read-the-history). | keep every delivery |

If you set `LYEVE_PLUGINS` to choose which features start, include `webhook`.
See [Licensing and tiers](../concepts/licensing-and-tiers.md).

:::caution
A host that does not resolve, or resolves to a private address, is refused on
save with `400` and `invalid input`.
:::

## Routes

Reads take the `admin` role. Creating, changing or deleting a webhook, and
rotating its secret, take `super_admin`. An admin token with `webhooks:read`
can call the read routes and the preview. With `webhooks:write` it can also
call the test, retry, retry policy and dead-letter routes. See
[Admin tokens](../how-to/admin-tokens.md).

<details>
<summary>Every webhook route</summary>

| Method | Path | Role |
|---|---|---|
| `GET` | `/api/admin/webhooks`, `/api/admin/webhooks/{id}` | `admin` |
| `POST` | `/api/admin/webhooks` | `super_admin` |
| `PUT`, `DELETE` | `/api/admin/webhooks/{id}` | `super_admin` |
| `POST` | `/api/admin/webhooks/{id}/rotate-secret` | `super_admin` |
| `POST` | `/api/admin/webhooks/{id}/test`, `/api/admin/webhooks/{id}/preview` | `admin` |
| `GET` | `/api/admin/webhooks/{id}/deliveries`, `.../deliveries/search`, `.../deliveries/stats` | `admin` |
| `POST` | `/api/admin/webhooks/{id}/deliveries/{delivery_id}/retry` | `admin` |
| `GET`, `PUT` | `/api/admin/webhooks/{id}/retry-config` | `admin` |
| `GET` | `/api/admin/webhooks/{id}/attempts` | `admin` |
| `GET` | `/api/admin/webhooks/health`, `/api/admin/webhooks/{id}/health` | `admin` |
| `GET` | `/api/admin/webhook-dead-letters`, `/api/admin/webhook-dead-letters/{id}` | `admin` |
| `POST` | `/api/admin/webhook-dead-letters/{id}/replay`, `.../dismiss` | `admin` |
| `DELETE` | `/api/admin/webhook-dead-letters/{id}` | `admin` |
| `GET` | `/api/admin/incoming-webhooks`, `/api/admin/incoming-webhooks/{id}` | `admin` |
| `POST` | `/api/admin/incoming-webhooks` | `super_admin` |
| `PUT`, `DELETE` | `/api/admin/incoming-webhooks/{id}` | `super_admin` |
| `POST` | `/api/v1/webhooks/in/{id}` | public |

The webhook list and the incoming webhook list take two filters:

- `q` searches without regard to case. On the webhook list it matches the
  name, the URL, an event or a content type.
- `status` is `enabled` or `disabled`.

A `q` over 200 characters, or any other `status`, answers `400`.

</details>

## Errors

An error answers with JSON that names it, such as
`{"code": "bad_request", "error": "invalid input"}`. The table lists the
`error` text.

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid input` | The URL is refused, or a retry policy value is out of range. |
| `400` | `unknown event "before_create", the accepted events are after_create, after_update, after_delete` | `events` names an event a webhook cannot subscribe to. |
| `400` | `validation failed on field "secret": failed on 'min=16'` | The secret is shorter than 16 characters. |
| `401` | `invalid signature` | An incoming request's signature did not verify. |
| `402` | `cap_exceeded` | The tenant already holds 25 webhooks and the license does not carry `webhook-pro`. |
| `402` | `payment_required` | The write sets an option that needs `webhook-pro`. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON` | The body is empty, malformed or has a field the API does not know. |
| `400` | `status must be enabled or disabled` | A list call named another `status`. |
| `400` | `cannot retry: webhook is disabled` | A manual retry on a disabled webhook. |
| `400` | `webhook destination is not an allowed address` | A dead-letter replay to a URL that is no longer allowed. |
| `400` | `field_map["k"] names "id", which the engine sets on every entry` | An incoming webhook's field map targets `id` or `tenant_id`. |
| `400` | `field_map is required and must not be empty: external payload keys must be explicitly mapped to content type fields` | An incoming webhook has no field map. |
| `400` | `X-Webhook-Timestamp header is required`, `X-Webhook-Nonce header is required` | A signed incoming webhook got a request without them. |
| `400` | `timestamp outside tolerance window` | An incoming timestamp is too old or too far ahead. |
| `403` | `ip not allowed` | An incoming request came from an address not in `allowed_ips`. |
| `404` | `not found` | An incoming webhook that does not exist, is disabled or belongs to another tenant. |
| `409` | `dead letter entry is not pending` | The entry was already replayed or dismissed. |
| `409` | `replayed request` | An incoming request reused a nonce. |
| `422` | `failed to create content record` | An incoming payload left out a required field, or a value did not fit its field. |
| `422` | `<field>: the related entry does not exist` | An incoming payload links a relation to an entry the webhook's tenant does not hold. |
| `422` | `<field>: the field map names this field twice` | The field map sends two values to one field, such as targets that differ only in case, or a relation and its key column. |
| `422` | `the webhook's content type is not defined` | The incoming webhook's content type does not exist in its tenant. |

</details>

## Related

- [Add a webhook](../how-to/add-a-webhook.md): a receiver that checks the
  signature, end to end.
- [Event replay](event-replay.md): send a missed window of changes again.
- [Message broker events](message-broker-events.md): one stream for many
  consumers.
- [Flows](flows.md): logic, custom events and alerts around deliveries.
- [Rebuild a static site when content changes](https://lyeve.com/blog/rebuild-static-site-with-webhooks/):
  a guide on the blog that starts one build on Cloudflare, Netlify or Vercel after each
  burst of edits.
