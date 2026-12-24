---
title: Add a webhook
description: "Run a receiver that checks LyEve's signature, register it, and send a test and a real event. Read the history and recover missed deliveries."
sidebar:
  order: 6
covers:
  api: ["GET /api/admin/webhooks/{id}/attempts", "GET /api/admin/webhooks/{id}/deliveries", "POST /api/admin/webhooks", "POST /api/admin/webhooks/{id}/test", "POST /api/v1/content/{schema}"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, up to 25 webhooks per tenant. Step 6 sets retry settings and resends a delivery, which need a license with the `webhook-pro` feature, and step 7 needs `events`. See [pricing](https://lyeve.com/pricing/).

This walkthrough connects LyEve to an endpoint of your own. A webhook is an
address LyEve sends an HTTP `POST` to each time content changes. You run a
small receiver that refuses any request LyEve did not sign. You register it as
a webhook and watch a test delivery and a real content event arrive. Then you
read the history and recover what failed. Every field, header and route is
described on [Webhooks](../features/webhooks.md). This page is the path
through them.

## Before you start

- An account with the `super_admin` role, such as the first administrator.
  For the console steps, sign in to LyEve Console with it. For the API
  steps, keep its token in `TOKEN`.
  [Sign in](../getting-started/quickstart.md#3-sign-in) shows how to get one.
- A content type to watch. The steps use `post` from
  [Create your first content type](../getting-started/first-content-type.md).
- Node.js 18 or later, or Python 3.8 or later. Neither receiver needs a
  package.
- A place the instance can reach your receiver. The URL's host must resolve to
  a public address, or to a private range the operator lists in
  `WEBHOOK_ALLOWED_PRIVATE_NETWORKS`.

## 1. Run a receiver

The receiver checks three headers on every delivery:

- `X-Webhook-Signature` is `sha256=` followed by an HMAC-SHA256 of the
  timestamp, the nonce and the raw body, keyed with the webhook's signing
  secret.
- `X-Webhook-Timestamp` is the send time in Unix seconds. The receiver refuses
  one older than five minutes.
- `X-Webhook-Nonce` is a one-time value. The receiver refuses one it has
  already seen.

Together they stop a captured request from being replayed.

1. Save one of the two receivers below.

   Node.js, saved as `receiver.mjs`:

   ```javascript
   import http from "node:http";
   import crypto from "node:crypto";

   const SECRET = process.env.WEBHOOK_SECRET;
   if (!SECRET) throw new Error("WEBHOOK_SECRET is not set");
   const PORT = Number(process.env.PORT ?? 8787);
   const MAX_AGE_SECONDS = 300;
   const seenNonces = new Map(); // nonce -> time it may be forgotten

   function verify(headers, rawBody) {
     const timestamp = headers["x-webhook-timestamp"];
     const nonce = headers["x-webhook-nonce"];
     const signature = headers["x-webhook-signature"];
     if (!timestamp || !nonce || !signature) return "unsigned request";

     const now = Date.now() / 1000;
     if (Math.abs(now - Number(timestamp)) > MAX_AGE_SECONDS) return "stale timestamp";

     for (const [seen, forgetAt] of seenNonces) if (forgetAt < now) seenNonces.delete(seen);
     if (seenNonces.has(nonce)) return "nonce already used";

     const expected = "sha256=" + crypto
       .createHmac("sha256", SECRET)
       .update(`${timestamp}.${nonce}.`)
       .update(rawBody)
       .digest("hex");
     const a = Buffer.from(signature);
     const b = Buffer.from(expected);
     if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) return "bad signature";

     seenNonces.set(nonce, now + 2 * MAX_AGE_SECONDS);
     return null;
   }

   http.createServer((req, res) => {
     const chunks = [];
     req.on("data", (chunk) => chunks.push(chunk));
     req.on("end", () => {
       const rawBody = Buffer.concat(chunks);
       const problem = verify(req.headers, rawBody);
       if (problem) {
         console.log("refused:", problem);
         res.writeHead(401).end(problem);
         return;
       }
       const delivery = JSON.parse(rawBody);
       console.log("accepted:", delivery.event, delivery.schema, JSON.stringify(delivery.data));
       res.writeHead(204).end();
     });
   }).listen(PORT, () => console.log(`listening on http://localhost:${PORT}`));
   ```

   Python, saved as `receiver.py`:

   ```python
   import hashlib
   import hmac
   import json
   import os
   import time
   from http.server import BaseHTTPRequestHandler, HTTPServer

   SECRET = os.environ["WEBHOOK_SECRET"].encode()
   PORT = int(os.environ.get("PORT", "8787"))
   MAX_AGE_SECONDS = 300
   seen_nonces = {}  # nonce -> time it may be forgotten


   def verify(headers, raw_body):
       timestamp = headers.get("X-Webhook-Timestamp")
       nonce = headers.get("X-Webhook-Nonce")
       signature = headers.get("X-Webhook-Signature")
       if not (timestamp and nonce and signature):
           return "unsigned request"

       now = time.time()
       if abs(now - int(timestamp)) > MAX_AGE_SECONDS:
           return "stale timestamp"

       for seen in [n for n, forget_at in seen_nonces.items() if forget_at < now]:
           del seen_nonces[seen]
       if nonce in seen_nonces:
           return "nonce already used"

       signed = f"{timestamp}.{nonce}.".encode() + raw_body
       expected = "sha256=" + hmac.new(SECRET, signed, hashlib.sha256).hexdigest()
       if not hmac.compare_digest(expected, signature):
           return "bad signature"

       seen_nonces[nonce] = now + 2 * MAX_AGE_SECONDS
       return None


   class Receiver(BaseHTTPRequestHandler):
       def do_POST(self):
           raw_body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
           problem = verify(self.headers, raw_body)
           if problem:
               print("refused:", problem, flush=True)
               self.send_response(401)
               self.end_headers()
               self.wfile.write(problem.encode())
               return
           delivery = json.loads(raw_body)
           data = json.dumps(delivery["data"], separators=(",", ":"), ensure_ascii=False)
           print("accepted:", delivery["event"], delivery["schema"], data, flush=True)
           self.send_response(204)
           self.end_headers()

       def log_message(self, *args):
           pass


   print(f"listening on http://localhost:{PORT}", flush=True)
   HTTPServer(("", PORT), Receiver).serve_forever()
   ```

2. Pick a signing secret of at least 16 characters and keep it in
   `WEBHOOK_SECRET`. The command below makes a random one.
3. Start the receiver:

   ```bash
   export WEBHOOK_SECRET=$(openssl rand -hex 32)
   node receiver.mjs        # or: python3 receiver.py
   ```

   It prints the port it listens on, 8787 unless you set `PORT`:

   ```text
   listening on http://localhost:8787
   ```

The receiver keeps this terminal. Run the API steps below in a second one.
Export `TOKEN` there, and `WEBHOOK_SECRET` with the same value. In a terminal
where `WEBHOOK_SECRET` is unset, step 2 registers the webhook with no secret.
The receiver then prints `refused: unsigned request` for every delivery.

Both receivers print the fields of the standard body: `event`, `schema` and
`data`. If you give the webhook a `payload_template`, the body is your own
JSON, so change the line that prints it.

Both check the raw bytes. If you move the check into a framework, read the
body before any JSON parser touches it. In Express, that is
`express.raw({ type: "application/json" })`. A re-serialized body no longer
matches the signature. When you run more than one receiver, keep the nonce
list in a shared store such as Redis.

## 2. Register the receiver

Use the address the instance reaches your receiver at, and the same secret.

<div class="paths">
<div data-path="console">

1. Open **Delivery > Webhooks** and choose **New webhook**.
2. Enter `My receiver` in **Name** and the receiver's address in **URL**.
3. Enter the value of `WEBHOOK_SECRET` in **Signing secret**.
4. Under **Events**, tick `after_create`, `after_update` and `after_delete`.
5. In **Content types**, which reads **Every content type**, pick `post`.
6. Choose **Create**. The webhook's row shows its events, `post` and
   **Enabled**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "My receiver",
        "url": "https://hooks.example.com/lyeve",
        "events": ["after_create", "after_update", "after_delete"],
        "schemas": ["post"],
        "secret": "'"$WEBHOOK_SECRET"'"
      }'
```

The answer is `201` with the webhook. The secret is not in it:

```json
{
  "id": "29bb7467-7c6a-405b-8cac-243639bc6a04",
  "name": "My receiver",
  "url": "https://hooks.example.com/lyeve",
  "tenant_id": "default",
  "events": ["after_create", "after_update", "after_delete"],
  "schemas": ["post"],
  "enabled": true,
  "created_at": "2026-12-19T06:04:24.737663Z",
  "updated_at": "2026-12-19T06:04:24.737663Z"
}
```

Copy its `id` into `WEBHOOK_ID`. A URL whose host does not resolve, or
resolves to a private address, answers `400` with `invalid input`.

</div>
</div>

## 3. Send a test

<div class="paths">
<div data-path="console">

Choose **Test webhook**, the flask icon, on the webhook's row. The outcome
shows under the row: `HTTP 204: No Content`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"success": true, "status_code": 204, "message": "No Content"}
```

`status_code` is what your receiver answered.

</div>
</div>

The receiver prints:

```text
accepted: test * {"message":"webhook test from LyEve"}
```

If the receiver prints `refused: bad signature`, the two secrets differ. The
test then answers `"success": false` with `"status_code": 401`.

## 4. Fire a real event

<div class="paths">
<div data-path="console">

1. Open **Content** and pick **Post**.
2. Choose **New entry**.
3. Enter `Webhook check` in **Title** and `Hello` in **Body**.
4. Choose **Create**.

Within a moment the receiver prints an `after_create` line. The entry's
fields arrive in alphabetical order. They include its `id` and its status
under `_status`. A new entry in the console starts as a draft, and a field you
left empty arrives as `null`:

```text
accepted: after_create post {"_status":"draft","author_id":null,"body":"<p>Hello</p>","id":"8c00a0f0-3a69-49a6-ab58-081399404459","slug":null,"title":"Webhook check"}
```

</div>
<div data-path="api">

Create a `post` on the Content API:

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Webhook check", "slug": "webhook-check", "body": "Hello"}}'
```

Within a moment the receiver prints an `after_create` line. The entry's
fields arrive in alphabetical order. They include its `id` and its status
under `_status`. A field you left out arrives as `null`, and the rich-text
body arrives as HTML:

```text
accepted: after_create post {"_status":"published","author_id":null,"body":"<p>Hello</p>","id":"b3e1027a-8743-48c0-8a15-0db7e01340db","slug":"webhook-check","title":"Webhook check"}
```

</div>
</div>

## 5. Read the history

<div class="paths">
<div data-path="console">

Choose **Delivery history**, the clock icon, on the webhook's row. The
**Delivery history for My receiver** panel lists the test and the
`after_create` delivery, newest first. Each row shows its **Time**,
**Event**, **Content type**, **Status**, **Duration** and **Result**, which
reads **OK** for a delivery the receiver took.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/deliveries?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the latest deliveries, newest first. The `after_create`
delivery reads:

```json
[
  {
    "id": "78250f27-e74c-4a6d-b75c-62f59861dce5",
    "webhook_id": "29bb7467-7c6a-405b-8cac-243639bc6a04",
    "tenant_id": "default",
    "event_type": "after_create",
    "schema_name": "post",
    "status_code": 204,
    "success": true,
    "duration_ms": 0,
    "attempted_at": "2026-12-19T06:04:25.83059Z",
    "retry_count": 0
  }
]
```

Each delivery also carries `request_body`, the exact body that was sent, and
`original_payload`, the event before any template. The test follows as a
second entry, with `event_type` `test`. A failed delivery carries
`success: false`, the `status_code` or an `error`, and `next_retry_at`.

</div>
</div>

## 6. Recover a failed delivery

Without retry settings of its own, a webhook retries a failed delivery after
30, 60, 120 and 240 seconds, as [Retry policy](../features/webhooks.md#retry-policy)
explains. A background worker sends due retries every 30 seconds. For shorter
waits while you test, give the webhook settings of its own. Those settings,
the manual retry and the dead-letter replay below need `webhook-pro`.

A delivery whose last retry fails moves to the dead-letter queue, a list of
deliveries LyEve gave up on, where you can send each one again.

<div class="paths">
<div data-path="console">

1. Choose **Edit** on the webhook's row. Under **Delivery options**, enter `2`
   in **Retries** and `5` in **Retry delay (seconds)**. Choose **Save**. A
   failed delivery now gets two retries after the first attempt.
2. Stop the receiver and create another `post`. The delivery fails, and its
   two retries follow at the worker's 30-second checks. Within about two
   minutes of the failure, the delivery moves to the dead-letter queue.
3. Start the receiver again. Choose **Delivery history** on the webhook's row.
   The failed delivery shows **No response** under **Status** and the
   connection error under **Result**.
4. Choose **Retry this delivery**, the arrow on the failed delivery. The
   result shows under the arrow, `No Content` for the receivers above. A new
   row at the top reads **OK**, and the receiver prints the delivery.
5. Close the panel and choose **Dead letters**. The **Dead letter queue**
   lists the delivery with `3` under **Attempts** and the status `pending`.
6. Choose **Replay**, the arrow on that row. The row reads
   **Delivered (HTTP 204)**, and the receiver prints the delivery again.

</div>
<div data-path="api">

1. Set a retry policy. A policy wins over the console's **Retries** and
   **Retry delay** once a webhook has one:

   ```bash
   curl -X PUT http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/retry-config \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"max_attempts": 5, "base_delay_ms": 5000, "max_delay_ms": 20000, "strategy": "exponential"}'
   ```

   The answer is `200` with the stored policy, `"enabled": true` included.
   `max_attempts` counts the first delivery, so four retries follow a failure.

2. Stop the receiver and create another `post`. The delivery fails. Each
   retry waits for the worker's next 30-second check, because every wait here
   is shorter. In a test run the last of the four retries went out about two
   and a half minutes after the failure.
   `GET /api/admin/webhooks/$WEBHOOK_ID/attempts` lists them.
3. Keep the receiver stopped until the delivery runs out of attempts, about
   three minutes after the failure. It then waits in the dead-letter queue:

   ```bash
   curl "http://localhost:3001/api/admin/webhook-dead-letters?status=pending" \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {
     "data": [
       {
         "id": "0638df2b-6390-477a-8db1-672b63ace129",
         "webhook_id": "29bb7467-7c6a-405b-8cac-243639bc6a04",
         "webhook_name": "My receiver",
         "event_type": "after_create",
         "schema_name": "post",
         "total_attempts": 5,
         "status": "pending",
         "dead_at": "2026-12-19T06:07:19.638108Z"
       }
     ],
     "licensed": true,
     "limit": 50,
     "offset": 0,
     "total_count": 1
   }
   ```

   Each entry also carries the `webhook_url`, the `request_body` that was
   sent and the `last_error`. Copy the entry's `id` into `DEAD_LETTER_ID`.

4. Read the history again with
   `GET /api/admin/webhooks/$WEBHOOK_ID/deliveries?limit=5`. Copy the `id` of
   the delivery with `success: false` into `DELIVERY_ID`.
5. Start the receiver again and send the delivery yourself:

   ```bash
   curl -X POST http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID/deliveries/$DELIVERY_ID/retry \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"success": true, "status_code": 204, "message": "No Content", "delivery_id": "fc5d3ded-aa11-48e5-8542-1e07dfb154f7"}
   ```

   `delivery_id` is the failed delivery's id, and the receiver prints the
   delivery.

6. Send the dead letter again too:

   ```bash
   curl -X POST http://localhost:3001/api/admin/webhook-dead-letters/$DEAD_LETTER_ID/replay \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"http_status": 204, "id": "0638df2b-6390-477a-8db1-672b63ace129", "status": "replayed"}
   ```

   `http_status` is what your receiver answered, and the receiver prints the
   delivery again.

</div>
</div>

![A failed delivery to My receiver is retried from its history, then its dead letter is replayed and reads delivered.](./media/add-a-webhook-retry.mp4)

The retry and the replay send the same delivery, so the receiver gets it
twice. Use one of them for a given delivery.
[Replay or dismiss a dead letter](../features/webhooks.md#replay-or-dismiss-a-dead-letter)
covers the queue in full.

## 7. Recover a missed window

The receiver can be down for longer than its retries last. Then send every
content event of that window again with [event replay](../features/event-replay.md).
This step needs a license with the `events` feature. Start with a rehearsal,
a dry run that counts what would be sent and sends nothing.

<div class="paths">
<div data-path="console">

1. Open **Insight > Events**. Under **Replay**, open **Replay from** and pick
   the day the receiver went down. Then type the hour and minute it went down,
   in your own time zone.
2. Enter `my-receiver-catchup` in **Run name**. A later run under the same
   name skips the events this one sends.
3. Keep **Rehearse without publishing** ticked and choose **Rehearse**. The
   page says **Rehearsal started**. The run's row shows how many events it
   counted, such as **100% of 7**, marked **rehearsal** and
   **(nothing was posted)**.
4. Clear **Rehearse without publishing**. The button now reads **Replay**.
   Choose it.
5. A confirmation names the window and the run name. Choose **Replay**.
6. The page says **Replay started.** The row reads, for example,
   **3 replayed, 4 skipped, 0 failed**, and the receiver prints each replayed
   event.

</div>
<div data-path="api">

1. Start a rehearsal. Set `since` to the time the receiver went down, in
   RFC 3339:

   ```bash
   curl -i -X POST http://localhost:3001/api/admin/events/replay \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"since": "2026-12-19T06:04:23Z", "handler": "my-receiver-catchup", "dry_run": true}'
   ```

   The answer is `202` with a `Location` header naming the run:

   ```text
   HTTP/1.1 202 Accepted
   Location: /api/admin/events/replay/4a241b6e-3676-4ab4-a415-cc350ecec8c6
   ```

   Its body carries the same id as `run_id`. Copy it into `RUN_ID`.

2. Read the run until `status` is `completed`:

   ```bash
   curl http://localhost:3001/api/admin/events/replay/$RUN_ID \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"run_id": "4a241b6e-3676-4ab4-a415-cc350ecec8c6", "status": "completed", "handler": "my-receiver-catchup", "since": "2026-12-19T06:04:23Z", "dry_run": true, "tenant_id": "default", "total_events": 4, "replayed": 4, "skipped": 0, "failed": 0, "started_at": "2026-12-19T06:07:22.582375Z", "completed_at": "2026-12-19T06:07:22.585059Z"}
   ```

   `total_events` is how many events the window holds. A rehearsal reports
   the same counts a real run would and sends nothing.

3. Send the same request without `dry_run` to replay for real. Read the new
   run the same way. It counts each event it sent in `replayed`.

</div>
</div>

![A rehearsal counts the events of a missed window without sending them, then a replay under the same run name sends them again.](./media/add-a-webhook-replay.mp4)

Each event is published again, and the webhook matches it as it matched the
original. The receiver gets it with a fresh timestamp and nonce. A rehearsal
marks nothing as replayed. Running the same name for real again skips the
events it already replayed and counts them in `skipped`.

:::caution
A replay publishes the events to everything that listens, not only this
webhook. Other webhooks, flows, a message broker and realtime clients see
them too. The receiver may get an event it already processed, so deduplicate
on the entry's `id` and the event.
:::

## Next

- [Webhooks](../features/webhooks.md): filters, payload templates, health and
  incoming webhooks.
- [Event replay](../features/event-replay.md): the event log and how replays
  run.
- [Flows](../features/flows.md): send your own events with `webhook.deliver`.
- [Rebuild a static site when content changes](https://lyeve.com/blog/rebuild-static-site-with-webhooks/):
  a guide on the blog. It points a webhook at a receiver that starts one build
  on Cloudflare, Netlify or Vercel after each burst of edits.
