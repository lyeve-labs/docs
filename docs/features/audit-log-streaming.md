---
title: Audit log streaming
description: "Stream the audit log as it is written to Splunk, Datadog or any HTTPS endpoint. Entries arrive in order, with retries and a signature you can verify."
sidebar:
  order: 7
capability_of: audit
covers:
  console: ["/admin/audit-log/sinks"]
  api: ["DELETE /api/admin/audit-log/sinks/{id}", "GET /api/admin/audit-log/sinks", "POST /api/admin/audit-log/sinks", "POST /api/admin/audit-log/sinks/{id}/test", "PUT /api/admin/audit-log/sinks/{id}"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with both the `audit` and `audit-pro` features. A license with `audit` alone does not include streaming. See [pricing](https://lyeve.com/pricing/).

A stream sends every new [audit log](audit-log.md) entry to a destination you
choose, so your security team reads it in the tools they already use. Entries
arrive in order, usually 10 to 30 seconds after they are written. A stream
moves on only once your receiver has accepted a batch. Each tenant can have
up to ten streams.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **Keeping a copy in your SIEM.** Send every entry to Splunk or Datadog, where
  your security team already searches and alerts.
- **A copy the instance cannot change.** What a stream delivered stays in your
  receiver, whatever later happens to the log here.
- **Feeding your own pipeline.** An `https` stream posts JSON lines with a
  signature, for a collector or a function of yours.
- **Catching up a new destination.** `backfill` sends the whole log from the
  start, not only what is written next.
:::

:::note[Use something else when]
- You need a one-off file for an auditor. An
  [export](audit-log.md#export-the-log) writes a range as JSON or CSV, or to
  S3.
- You want what the instance logged while handling requests, such as errors and
  timings. [Logs](logs.md) can ship those to Loki or Elasticsearch.
:::

## How it works

A stream sends to one of three kinds of destination. You pick the kind with
the `kind` field, or under **Destination** in the console.

| `kind` | Destination | Format | Authentication |
|---|---|---|---|
| `https` | Any HTTPS endpoint you run | JSON lines, one entry per line (`application/x-ndjson`) | An HMAC-SHA256 signature in `X-Lyeve-Signature` |
| `splunk` | Splunk HTTP Event Collector (HEC) | HEC events with `source` `lyeve` and `sourcetype` `lyeve:audit` | Your HEC token, sent as `Authorization: Splunk <token>` |
| `datadog` | Datadog logs intake | Logs with `ddsource` `lyeve`, the entry as JSON in `message` | Your Datadog API key, sent as `DD-API-KEY` |

- Each entry carries its `id`, `sequence` and `chain_hash`. The `sequence`
  is the entry's place in your log, so your receiver can see that nothing
  between two entries is missing.
- IP addresses and user agents are masked as in an export. The before and
  after snapshots arrive as JSON.
- Entries go out in `sequence` order, up to 500 in one request.
- A stream moves past a batch only once your receiver answers `2xx`.
- A batch that gets no answer, or an answer of `408`, `429` or `5xx`, is tried
  three times. A batch that still fails is sent again on later passes. The
  wait between passes doubles after each failure, up to 15 minutes.
- Delivery is at least once. A receiver that stored a batch but failed to
  answer gets that batch again, so deduplicate on the entry `id`.
- A stream may not point at a private, loopback or link-local address, and
  redirects are not followed. To reach a collector inside your network, put a
  public HTTPS endpoint in front of it.

## In the console

Open **Insight > Audit log** and choose the **Streaming** tab. Each stream is
a row with:

- its name, its kind (such as **HTTPS endpoint**) and its URL
- how far behind it is, such as **Up to date** or **1 entry waiting, 0s
  behind**, or **Paused** when the stream is turned off
- **Last delivered**, the time of the last batch your receiver accepted
- **Send a test**, an edit button and a delete button

**New destination** opens a form with **Name**, **Destination**, **URL**,
the secret field, **Enabled** and **Send the existing log too**. The secret
field is **Signing secret** for an HTTPS endpoint, **HEC token** for Splunk
and **API key** for Datadog.

![The Streaming tab of the audit log with one paused HTTPS stream named security-team, pointed at https://example.com/audit and never delivered, with Send a test, edit and delete buttons.](images/audit-log-streaming.png)

## Try it

Run this on an install whose license carries `audit` and `audit-pro`. Sign
in as an `admin` or `super_admin`.

You also need a receiver: an HTTPS endpoint of yours that answers `2xx` to a
`POST`, such as a request inspector. Its URL has to start with `https://` and
resolve to a public address. The steps use `https://receiver.example.com/audit`.
Replace it with your receiver's address.

Create an `https` stream:

<div class="paths">
<div data-path="console">

1. Open **Insight > Audit log**.
2. Choose the **Streaming** tab, then **New destination**.
3. Enter `try-it` in **Name**.
4. Leave **Destination** on **HTTPS endpoint**.
5. Enter your receiver's address in **URL**.
6. Leave **Signing secret** blank, so one is generated, and leave **Enabled**
   on.
7. Choose **Create**.

A **Signing secret** dialog shows the secret once. Copy it to your receiver,
then choose **Close**. The page says **try-it created. It now receives the
audit log.**

</div>
<div data-path="api">

You need a session token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to sign in and get
one.

```bash
curl -X POST http://localhost:3001/api/admin/audit-log/sinks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "try-it", "kind": "https", "url": "https://receiver.example.com/audit"}'
```

The answer is `201` with the new stream:

```json
{
  "id": "49cdee7c-8ef8-425d-b5c2-1daec0d0f86b",
  "tenant_id": "default",
  "name": "try-it",
  "kind": "https",
  "url": "https://receiver.example.com/audit",
  "enabled": true,
  "has_secret": true,
  "cursor_sequence": 1449,
  "consecutive_failures": 0,
  "pending_entries": 0,
  "lag_seconds": 0,
  "created_at": "2026-12-19T06:22:43.73151383Z",
  "updated_at": "2026-12-19T06:22:43.73151383Z",
  "secret": "136c5ec3..."
}
```

- `secret` is the generated signing secret, 64 hex characters. This answer
  is the only place it appears, so copy it to your receiver now.
- `cursor_sequence` is the last entry the stream counts as sent. A new stream
  starts at the current end of your log.
- Copy `id` into `SINK_ID` for the next steps.

</div>
</div>

Send one test event:

<div class="paths">
<div data-path="console">

On the **try-it** row, choose **Send a test**. The row says **The test entry
was delivered.**

A receiver that refuses shows its answer instead, for example **The test
entry was not delivered: receiver answered HTTP 405**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/audit-log/sinks/$SINK_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"delivered": true}
```

A receiver that refuses gives, for example,
`{"delivered": false, "error": "receiver answered HTTP 405"}`.

</div>
</div>

Your receiver gets one line with `"action": "audit.sink.test"`. The test does
not move the stream forward.

Creating the stream wrote an entry of its own, `audit.sink.create`. Within
about 30 seconds that entry reaches your receiver, and every entry written
after it follows. Watch the stream's progress:

<div class="paths">
<div data-path="console">

On the **Streaming** tab, the **try-it** row reads **1 entry waiting, 0s
behind** while an entry is on its way. It then reads **Up to date**, and
**Last delivered** shows the time.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/audit-log/sinks \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists every stream of your tenant under `data`. Once the receiver
has accepted the new entry, the **try-it** stream reads:

```json
{
  "name": "try-it",
  "cursor_sequence": 1468,
  "consecutive_failures": 0,
  "last_shipped_at": "2026-12-19T06:25:14.04886Z",
  "pending_entries": 0,
  "lag_seconds": 0
}
```

Each stream also carries the fields of the create answer, except `secret`.
A stream whose receiver refuses also shows `last_error`, `last_error_at` and
`next_attempt_at`.

</div>
</div>

Delete the test stream when you are done:

<div class="paths">
<div data-path="console">

1. Choose the delete button on the **try-it** row.
2. The dialog asks **Delete destination try-it?** Choose **Delete**.

The page says **Destination deleted.** Entries already sent stay in your
receiver.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/audit-log/sinks/$SINK_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

## Create a stream

<div class="paths">
<div data-path="console">

1. On the **Streaming** tab, choose **New destination**.
2. Enter a **Name**.
3. Under **Destination**, pick **HTTPS endpoint**, **Splunk HEC** or
   **Datadog logs**.
4. Enter the **URL**. The console requires it for every kind, so for Datadog
   enter the intake URL of your Datadog site.
5. Enter the secret: **HEC token** for Splunk, **API key** for Datadog. For
   an HTTPS endpoint, **Signing secret** is optional.
6. For Splunk, **Index** is optional. For Datadog, **Service** and **Tags**
   are optional.
7. Turn on **Send the existing log too** to send every entry from the start
   of your log.
8. Choose **Create**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/audit-log/sinks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "splunk-prod",
    "kind": "splunk",
    "url": "https://splunk.example.com:8088/services/collector/event",
    "secret": "<your-hec-token>",
    "splunk_index": "audit"
  }'
```

The answer is `201` with the stream, in the shape the try-it step shows,
without `secret`.

</div>
</div>

| Field | Meaning | Default |
|---|---|---|
| `name` | 1 to 255 characters, unique within your tenant. | required |
| `kind` | `https`, `splunk` or `datadog`. It cannot change later. | required |
| `url` | An `https://` URL that resolves to a public address, up to 2048 characters. | required, except Datadog |
| `secret` | The HEC token, the Datadog API key, or the signing secret of an `https` stream, up to 1024 characters. Leave it out of a `PUT` to keep it. | required for Splunk and Datadog |
| `splunk_index` | The Splunk index. | the token's default |
| `datadog_service` | The Datadog `service` tag. | `lyeve-audit` |
| `datadog_tags` | A comma-separated list, added after `tenant:<your tenant>`. | none |
| `enabled` | Whether the stream ships. | `true` |
| `backfill` | Start from the beginning of your log. Read on create only. | `false` |

- A Datadog stream with no `url` uses the US1 intake,
  `https://http-intake.logs.datadoghq.com/api/v2/logs`. If your Datadog
  account is on another site, name that site's intake.
- Leave `secret` out of an `https` stream and one is generated. It appears
  once, in the answer to the create. A later read reports only `has_secret`.
- Without `backfill`, a new stream starts at the current end of the log and
  sends only what is written afterward.
- Secrets are stored encrypted with the `ENCRYPTION_KEY` setting. An instance
  without it refuses to store one.

## Verify an HTTPS delivery

Every request to an `https` stream carries three headers:

| Header | Value |
|---|---|
| `X-Lyeve-Timestamp` | The time of sending, in Unix seconds |
| `X-Lyeve-Sink-Id` | The stream's `id` |
| `X-Lyeve-Signature` | `sha256=<hex>` |

The signature is the HMAC-SHA256 of three parts joined in order: the
timestamp, a period and the raw body. Its key is the stream's secret as
text. A generated secret is used as its 64 characters, not decoded from hex.
Recompute it, compare in constant time, and refuse a timestamp more than a
few minutes old:

```python
import hashlib, hmac

def verify(secret: str, timestamp: str, body: bytes, header: str) -> bool:
    expected = hmac.new(secret.encode(), timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest("sha256=" + expected, header)
```

## Watch and manage streams

Every route needs the `admin` or `super_admin` role and a signed-in session.
An [admin token](../how-to/admin-tokens.md) cannot read or change a stream,
because a stream decides where the whole log goes.

| Method | Path | Purpose | Needs `audit-pro` |
|---|---|---|---|
| `GET` | `/api/admin/audit-log/sinks` | Your tenant's streams with their delivery state. | No |
| `POST` | `/api/admin/audit-log/sinks` | Create a stream. Answers `201`. | Yes |
| `PUT` | `/api/admin/audit-log/sinks/{id}` | Change a stream. Send only the fields to change. Leave `secret` out to keep it. | Yes |
| `DELETE` | `/api/admin/audit-log/sinks/{id}` | Remove a stream. Answers `204`. | No |
| `POST` | `/api/admin/audit-log/sinks/{id}/test` | Send one `audit.sink.test` event. | No |

A listed stream reports how far it has got:

| Field | Meaning |
|---|---|
| `cursor_sequence` | The `sequence` of the last entry delivered |
| `pending_entries` | Entries written and not yet delivered |
| `lag_seconds` | The age of the oldest undelivered entry |
| `last_shipped_at` | The time of the last accepted delivery |
| `last_error`, `last_error_at` | What the receiver or the connection last reported, and when |
| `consecutive_failures`, `next_attempt_at` | Failed passes in a row, and when the next one runs |

## If the license lapses

Streams you already configured keep shipping after `audit-pro` leaves the
license. Listing, testing and removing a stream stay open. Creating or
changing one needs `audit-pro` again, and a license with `audit` does not
include it.

Your SIEM keeps its own copy. A retention prune, a tenant deletion or a
data-subject erasure here does not reach what a stream already delivered.

## Errors

An error answers with a JSON body that names it in `error`, for example
`{"code": "http_422", "error": "kind must be https, splunk or datadog"}`.

| Status | `error` | Cause |
|---|---|---|
| `400` | `invalid JSON body` | The body does not parse. |
| `400` | `invalid sink id` | The id in the path is not a UUID. |
| `402` | `payment_required`, naming `feature:audit-pro` | A create or change without `audit-pro`. Nothing is stored. |
| `403` | `This route needs a signed-in session.` | The call used an admin token. |
| `404` | `audit sink not found` | No stream with that id in your tenant. |
| `409` | `another audit sink already has this name` | Pick another `name`. |
| `422` | `kind is required: https, splunk or datadog` | A create without `kind`. |
| `422` | `kind must be https, splunk or datadog` | An unknown `kind`. |
| `422` | `name and url are required` | `name` is missing, or `url` is missing on a Splunk or HTTPS stream. |
| `422` | `name must be 1 to 255 characters` | `name` is empty or too long. |
| `422` | `url must be an https URL with a host and no credentials` | The URL is not `https://`, or carries a user name or password. |
| `422` | `url resolves to an address that is not allowed, or does not resolve` | The host does not resolve, or resolves to a private address. |
| `422` | `secret is required: the Splunk HEC token or the Datadog API key` | A Splunk or Datadog stream without a token. |
| `422` | `secret cannot be empty: leave it out to keep the current one` | A `PUT` with an empty `secret`. |
| `422` | `kind cannot change: create a new sink instead` | A `PUT` that changes `kind`. |
| `422` | `a tenant can have at most 10 audit sinks` | Remove a stream first. |
| `503` | `this engine has no encryption key, so it cannot store a sink secret` | Set `ENCRYPTION_KEY`. |

The 402 body in full:

```json
{"error": "payment_required", "plugin": "audit-pro", "feature": "feature:audit-pro", "upgrade_url": ""}
```

## Related

- [Audit log](audit-log.md): what is recorded, search, export, retention and
  legal holds.
- [Logs](logs.md): the instance's own logs, and shipping them elsewhere.
- [Security controls](../trust/security-controls.md): the audit trail in a
  security review.
