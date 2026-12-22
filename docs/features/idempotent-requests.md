---
title: Idempotent requests
description: Send an Idempotency-Key header so a retried write runs once and the retry gets the original response. Inspect or clear stored keys.
sidebar:
  order: 34
---

> **Included free** on every install, including keys shared across instances through Redis.

Clients retry. Load balancers replay timed-out requests. Users double-click.
Any of these can run a write twice and create two orders or two records.

An idempotency key prevents that. It is a value your client picks for one
operation and sends in the `Idempotency-Key` header. The first request with the
key runs. A repeat with the same key gets the stored answer and runs nothing.

:::tip[Best for]
- **Retrying a write after a timeout without creating a duplicate.** Send the
  same key again and you get the first answer back.
- **Checkout and payment steps.** A double-clicked submit creates one record.
- **Background jobs that retry on failure.** A job that crashed after the
  write but before it saw the answer can safely try again.
:::

:::note[Use something else when]
- You want to stop a client sending too many requests.
  [Rate limiting](rate-limiting.md) does that.
- You want to repeat a recorded call on purpose to test a fix.
  [Request capture](request-capture.md) replays it.
:::

## How it works

A key is honored on `POST` requests to the Admin API and the Content API, for a
signed-in caller. It belongs to that user in that tenant, so another user or
tenant sending the same key never sees your answer. Requests with no key, or
with no signed-in caller, pass through unchanged.

| Situation | Result |
|---|---|
| First request with the key | Runs, with the header `Idempotency-Replayed: false`. The answer is stored for 24 hours. |
| Same key, first request finished | The stored status, headers and body, with `Idempotency-Replayed: true`. Nothing runs. |
| Same key, first request finished, its answer no longer held | `409` with `"error": "conflict"` and the message `the request completed, and its response is no longer held`. Nothing runs again. Only keys held in memory reach this. See [Share keys across instances](#share-keys-across-instances). |
| Same key, first request still running | `409` with `"error": "conflict"` and the message `a request with this idempotency key is already in progress`. Retry shortly. |
| Same key, first request finished, its answer no longer held | `409` with `"error": "conflict"` and the message `the request completed, and its response is no longer held`. Nothing runs. This happens only with keys in memory, as [Share keys across instances](#share-keys-across-instances) explains. |
| Same key, another body | `422` `idempotency key reused with different request parameters`. A body over 64 KiB is not compared, so a different large body gets the stored answer. |
| Same key, another method or path | `422` `idempotency key already used for a different endpoint`, with `original_method` and `original_path`. |
| A `GET`, `HEAD` or `OPTIONS` with a key used for a write | `422`, naming the original endpoint. |
| The first request failed with a `5xx` | Nothing is stored, so a retry runs again. Any `2xx`, `3xx` or `4xx` is stored. |
| Key over 255 characters | `400` `idempotency key too long (max 255 chars)`. |
| The key store cannot be reached | `503` `idempotency store unavailable`. Nothing runs. |

Credential headers such as `Authorization`, `Cookie` and `Set-Cookie` are never
stored or replayed.

In LyEve Console, the keys are under **Insight > Observability > Idempotency**.
The page counts the **Keys held**, the keys **With a stored response** and the
requests **In flight**. The **Keys** table lists each key with its **Request**,
**State**, **Replays** and **Age**. The **All**, **Not finished** and **Stored**
filters narrow it.

A key whose request has not finished has a release button on its row. Releasing
it lets the next request with the key run again. To clear a key that holds a
stored answer, or to see which store holds the keys, use the API.

## Try it

You need two things from the [quickstart](../getting-started/quickstart.md):

- The `post` content type it creates.
- A token in the `TOKEN` variable. The quickstart's
  [sign-in step](../getting-started/quickstart.md#3-sign-in) returns it in the
  `token` field. A key is honored only for a signed-in caller.

Steps 1 to 3 are requests your client sends to the Content API on port `3002`.

**1. Create an entry with a key.** Pick a new unique value for each operation,
such as a UUID. This example uses `checkout-7f3c9a2e-001`:

```bash
curl -i -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: checkout-7f3c9a2e-001" \
  -d '{"data": {"title": "Launch post"}}'
```

The answer is `201` with `Idempotency-Replayed: false` and the new entry (other
headers left out):

```text
HTTP/1.1 201 Created
Content-Type: application/json
Idempotency-Replayed: false

{"id":"d557d600-e963-42f0-9be2-41fc84b0fd23","data":{"_status":"published","author_id":null,"body":null,"cover":null,"id":"d557d600-e963-42f0-9be2-41fc84b0fd23","slug":null,"summary":null,"title":"Launch post"},"created_at":"2026-12-19T07:34:28.487437Z","updated_at":"2026-12-19T07:34:28.487437Z"}
```

**2. Send exactly the same request again.**

```bash
curl -i -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: checkout-7f3c9a2e-001" \
  -d '{"data": {"title": "Launch post"}}'
```

The answer is the same `201` with the same entry `id`, now with
`Idempotency-Replayed: true`. Nothing ran, so no second entry exists.

**3. Send the same key with a different body.**

```bash
curl -i -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: checkout-7f3c9a2e-001" \
  -d '{"data": {"title": "Other post"}}'
```

The answer is `422`, and no entry is created:

```json
{"error":"idempotency key reused with different request parameters"}
```

**4. See the key the instance holds.**

<div class="paths">
<div data-path="console">

Open **Insight > Observability > Idempotency**. The **Keys** table lists
`checkout-7f3c9a2e-001` with the request `POST /api/v1/content/post`, the state
**Stored** and **Replays** `1`, the repeat from step 2.

![The Idempotency page with its three counters above the Keys table, where each key shows its request, state, replay count and age.](images/idempotent-requests.png)

</div>
<div data-path="api">

List the keys on the Admin API, on port `3001`. `q` keeps the keys whose key,
method or path contains the text:

```bash
curl "http://localhost:3001/api/admin/idempotency?q=checkout-7f3c" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[{"key":"checkout-7f3c9a2e-001","method":"POST","path":"/api/v1/content/post","completed":true,"replay_count":1,"created_at":"2026-12-19T07:34:28.487019923Z"}],"limit":50,"offset":0,"total_count":1}
```

`completed` is `true` because the first request finished and its answer is
stored. `replay_count` is `1`, the repeat from step 2.

</div>
</div>

**5. Clear the key.** The console releases only a key whose request has not
finished, so clear a stored key with the API:

```bash
curl -i -X DELETE http://localhost:3001/api/admin/idempotency/checkout-7f3c9a2e-001 \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. The key is gone, so the next request with
`checkout-7f3c9a2e-001` runs again and creates a new entry.

## Share keys across instances

With one instance, keys live in memory. With several, a retry can reach a
different instance than the first request. The keys must then be shared
through a Redis every instance can reach, set with `REDIS_URL`. The other
things replicas share are on [scale and tune](../scaling/index.md).

The store is chosen at start:

| At start | Result |
|---|---|
| Redis answers | Keys are shared. |
| No Redis at the default local address | Keys stay in memory. This is the normal single-instance setup. |
| Another local address does not answer | Keys stay in memory and `degraded` is `true`. The readiness report lists the feature as not ready until a restart finds Redis, without taking the instance out of service. |
| A remote address does not answer, or the URL is invalid | Idempotent requests do not start. The instance still serves, but it ignores every key, so a retried write runs again. The readiness report names the failure. |

A Redis that comes up later is used after the next restart. In memory, at most
50,000 keys are kept. Past that, expired keys go first, then the finished one
used least recently. A running request's key is never dropped. The keys share
256 MiB, counting each key's record and its stored answer. Past that, the
finished key used least recently keeps its record and drops its answer, and
an answer larger than 256 MiB is never held. A retry of such a key answers `409` rather than running the write again.

Stored answers in memory share a budget of 256 MiB. Past it, the finished key
used least recently drops its answer and keeps its record, and so does an
answer larger than the whole budget. A retry of that key answers `409`, and the
write does not run again. Use Redis when clients send many keyed writes with
large answers.

To see which store holds the keys, read the counters:

```bash
curl http://localhost:3001/api/admin/idempotency/stats \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"total":0,"completed":0,"in_flight":0,"backend":{"backend":"memory","shared":false,"reason":"no Redis answered on the default local address","degraded":false}}
```

The counts are `0` here because step 5 cleared the only key.
`backend.backend` is `redis` or `memory`. `shared` is `true` when a retry on
another instance finds the key. `reason` says why the keys are not shared.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `REDIS_URL` | The shared store. | `redis://localhost:6379/0` |
| `IDEMPOTENCY_AUTO_METHODS` | Comma-separated methods that honor a key, such as `POST,PUT,PATCH`. Other methods ignore it. | `POST` |
| `IDEMPOTENCY_DATA_TTL` | How long a finished answer is kept for replay. | `24h` |
| `IDEMPOTENCY_LOCK_TTL` | How long a running request holds its key. Raise it if the log warns that a request outlived its lock. | `30s` |
| `IDEMPOTENCY_AUTO_GENERATE` | `true` makes a key for requests that send none, from the tenant, user, method, path and body. Bodies over 64 KiB are refused with `413`. | `false` |
| `IDEMPOTENCY_KEYSPACE` | Prefix for stored keys. | `idem` |

The TTLs and the two auto settings apply without a restart. Changing
`IDEMPOTENCY_KEYSPACE` or the store needs a restart. See
[configuration](../reference/configuration.md#idempotency). Idempotent requests
run on every install. If you set `LYEVE_PLUGINS` to choose which features
start, include `idempotency` in it.

## Routes

Every route needs an admin or super admin and covers your tenant only.

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/admin/idempotency` | Stored keys with `key`, `method`, `path`, `completed`, `replay_count` and `created_at`, oldest first, with `limit` and `offset`. `q` keeps the keys whose key, method or path contains it, without regard to case. `show` is `all`, the default, `open` for the keys whose first request has not finished, or `stored` for the keys holding a response to replay. A `q` over 200 characters, or another `show`, answers `400`. |
| `GET` | `/api/admin/idempotency/stats` | `total`, `completed`, `in_flight`, and `backend` with `backend` (`redis` or `memory`), `shared`, `reason` and `degraded`. |
| `GET` | `/api/admin/idempotency/{key}` | The stored answer for one key: `status_code`, `headers`, and `body` in base64. `404` for an unknown key. |
| `DELETE` | `/api/admin/idempotency/{key}` | Removes the key, so the next request with it runs again. `204`, also for an unknown key. Recorded in the audit log. |

URL-encode a key that holds `/` or `+` in the path.

## Related

- [Rate limiting](rate-limiting.md): cap how often a client may call.
- [Scale and tune](../scaling/index.md): what more than one replica shares
  through Redis.
- [Caching](caching.md): faster reads, shared the same way.
