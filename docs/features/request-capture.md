---
title: Request capture
description: Record API requests and responses, inspect and compare them, and replay one or a saved set. Choose which routes to keep and for how long.
sidebar:
  order: 60
covers:
  console: ["/admin/observability/captures", "/admin/observability/captures/rules", "/admin/observability/captures/sets"]
  api:
    - "DELETE /api/admin/request-captures/rules/{id}"
    - "DELETE /api/admin/request-captures/sets/{id}"
    - "DELETE /api/admin/request-captures/{id}"
    - "GET /api/admin/logging/levels"
    - "GET /api/admin/request-captures"
    - "GET /api/admin/request-captures/rules"
    - "GET /api/admin/request-captures/sets"
    - "GET /api/admin/request-captures/sets/{id}"
    - "GET /api/admin/request-captures/{id1}/diff/{id2}"
    - "GET /api/admin/request-captures/{id}"
    - "PATCH /api/admin/request-captures/rules/{id}"
    - "POST /api/admin/request-captures/prune"
    - "POST /api/admin/request-captures/rules"
    - "POST /api/admin/request-captures/sets"
    - "POST /api/admin/request-captures/sets/{id}/replay"
    - "POST /api/admin/request-captures/{id}/replay"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, replay and diff included, with every request kept for 24 hours. Capture rules, retention up to 30 days and saved replay sets need a license with the `request-capture-pro` feature. See [pricing](https://lyeve.com/pricing/).

Request capture records each request to the Admin API and the Content API,
with its response, for 24 hours. A record of one request is called a
capture. You can see exactly what a client sent and what it got back,
compare a failing call with a working one, and send a call again after a
fix. Sending a captured request again is called a replay.

:::tip[Best for]
- **Seeing what a client really sent.** A capture holds the method, URL,
  headers and body of the request, and the status and headers of the answer.
  It keeps the body of the answer when the status is 400 or above, or when a
  capture rule chose the request.
- **Finding what changed between a working call and a failing one.** A diff
  compares two captures. It shows the status and the response headers. When
  both captures hold a response body, it also shows a line diff of the bodies.
- **Checking a fix.** Replay the failing call after you deploy and compare the
  new answer with the old one.
- **A regression suite from real traffic.** With `request-capture-pro`, save
  the calls that matter as a replay set and replay them all after each deploy.
- **Keeping one noisy route for longer.** With `request-capture-pro`, keep
  only the checkout routes, sample them, and hold them for a week.
:::

:::note[Use something else when]
- You want every line a request wrote while it ran. [Logs](logs.md) find them
  by request id.
- You want to know which endpoint is slow, not what one call carried.
  [Request profiling](request-profiling.md) ranks routes by latency.
- You need a lasting record of who changed what. The
  [audit log](audit-log.md) keeps that.
:::

## What is recorded

| Kept | Left out or masked |
|---|---|
| Method, URL, status, duration in milliseconds, tenant. | Credential headers such as `Authorization` and `X-Api-Key`, stored as `[REDACTED]`. Sensitive query parameters in the URL are masked the same way. |
| Request and response headers. | Sensitive values in JSON, XML, form and plain-text bodies, redacted before they are stored. |
| The request body, up to 64 KiB, so the capture can be replayed. | Both bodies of a route that carries a credential or settings, such as a password, a secret shown once or a plugin's settings. |
| The response body, up to 64 KiB, when the status is 400 or above, or when a capture rule chose the request. | The response body of an answer below 400 that no capture rule chose. |

Captures expire after 24 hours, or after the retention of the capture rule
that kept them. Expired captures are deleted within ten minutes. A replay is
kept as long as the capture it replays.

Capturing never slows a request down. Captures are written in batches, so a
capture shows in the list within two seconds of its request. Under heavy
load, some captures are dropped rather than queued, and the server log
counts them.

Deleting a tenant deletes its captures. A privacy erasure request for a
person deletes the captures that name them.

## Find it in the console

In LyEve Console, open **Insight > Observability > Request capture**. The
page has three tabs:

- **Captures** lists the newest requests. Each row shows the method and path,
  the **Status**, how long the request **Took** and when it was **Captured**.
  A super admin sees the list as **Captures from every tenant**, with a
  **Tenant** column, and its total covers every tenant.
- **Capture rules** lists each rule's **Route**, **Method**, **Sample**,
  **Kept for** and **State**. **New rule** adds one.
- **Replay sets** lists the saved sets. You save a set from the **Captures**
  tab: tick captures, then choose **New replay set**.

Without the `request-capture-pro` feature, each tab shows **Capture rules and
replay sets are not included**, and **New rule** and **New replay set** are
turned off.

On console v0.35.0, the console cannot show one capture in full, replay one
capture or compare two captures. Use the API for those, as in the steps
below.

## Try it

The console step needs you signed in to the console as an admin. Every other
step is an API call, so you need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Send a request to capture.** Read the server's log levels:

```bash
curl http://localhost:3001/api/admin/logging/levels \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"default_level":"INFO","tenants":{},"plugins":{}}
```

The answer itself does not matter here. The engine captures the request, and
the next steps read that capture.

**2. Find the capture.**

<div class="paths">
<div data-path="console">

Open **Insight > Observability > Request capture**. The **Captures** tab lists
each request, newest first. The row `GET /api/admin/logging/levels` is the
request from step 1, with status `200`.

![The Captures tab of Request capture for a super admin: each request with its tenant, status, time taken and capture time, newest first.](images/request-capture.png)

</div>
<div data-path="api">

List the latest `GET` requests:

```bash
curl "http://localhost:3001/api/admin/request-captures?method=GET&limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds the captures in `data`, newest first, and `total_count`,
the number of captures in the list. This is the capture from step 1, with
its headers, response body and `created_at` left out:

```json
{
  "id": "9bfcdee7-d00d-4113-97bd-c8aec89279a0",
  "captured_at": "2026-12-18T04:38:53.905283Z",
  "method": "GET",
  "url": "/api/admin/logging/levels",
  "status_code": 200,
  "duration_ms": 2.37,
  "tenant_id": "default",
  "ttl_seconds": 86400,
  "listener": "admin"
}
```

`ttl_seconds` is how long the capture is kept, here one day. The answer
also carries `limit`, `offset` and `licensed`, which says whether this
install may create capture rules and replay sets.

</div>
</div>

The next steps need the capture's `id`, which the console does not show.
Take it from the API list. This command saves the id of the newest capture
of step 1 in `CAPTURE_ID`:

```bash
CAPTURE_ID=$(curl -s "http://localhost:3001/api/admin/request-captures?method=GET&limit=20" \
  -H "Authorization: Bearer $TOKEN" \
  | jq -r '[.data[] | select(.url == "/api/admin/logging/levels")][0].id')
```

**3. Read the capture in full.**

```bash
curl http://localhost:3001/api/admin/request-captures/$CAPTURE_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer has the fields of step 2, plus `request_headers` and
`response_headers`. Your token shows as `"Authorization": ["[REDACTED]"]`.
It also holds `response_body` when the capture kept one.

**4. Replay it.** A `GET` needs only `confirm_replay`:

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/$CAPTURE_ID/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"confirm_replay": true}'
```

The answer holds three objects:

- `original` is the capture you replayed.
- `replay` is the new answer, stored as a new capture. Its id is `replay.id`.
- `diff` compares the two, as in step 5.

Copy `replay.id` into `REPLAY_ID`.

**5. Compare the two captures.**

```bash
curl http://localhost:3001/api/admin/request-captures/$CAPTURE_ID/diff/$REPLAY_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"id1":"9bfcdee7-d00d-4113-97bd-c8aec89279a0","id2":"fe8d762f-028b-4d22-ae0c-2df22520e2d2","status_match":true,"status_code1":200,"status_code2":200,"body_compared":true,"body_withheld":false,"duration1_ms":2.37,"duration2_ms":1.926}
```

`status_match` is `true`, so both answers had the same status. The answer
carries neither `body_diff` nor `headers_diff`, so nothing else changed.

Here `body_compared` is `true`, because a capture rule on the install this
ran on kept the response body. On an install with no capture rule, a `200`
capture holds no response body, so `body_compared` is `false`.
[Read a diff](#read-a-diff) describes every field.

**6. Delete the replay when you are done.** The answer is `204`, with no
body:

```bash
curl -X DELETE http://localhost:3001/api/admin/request-captures/$REPLAY_ID \
  -H "Authorization: Bearer $TOKEN"
```

## Replay a call safely

A replay sends the stored request again. Your own `Authorization` and
`X-Api-Key` take the place of the redacted ones. You confirm that with
`"confirm_replay": true`. Replaying a `POST`, `PUT`, `PATCH` or `DELETE`
changes data again, so it also needs `"confirm_mutating": true`.

A captured call to this instance is replayed to the engine itself, never to
the host a request header names. A path under `/api/admin` goes to the
engine's Admin API port and every other path to its Content API port. Behind
a proxy, the replay therefore skips the proxy. A redirect in the answer is
recorded as the replay's result and is not followed.

Your credentials go to this engine only. A capture whose request line named
an outside host is replayed there without `Authorization` or `X-Api-Key`.

A super admin's replay of another tenant's capture runs in that tenant. A
capture that belongs to no tenant runs without a credential. If it carried
one and you send yours, the replay answers `422`, because it would run in
your own tenant.

`override_url` sends the request to a different path. It is a full URL with
the original scheme and host, such as
`http://localhost:3001/api/admin/logging/levels`.

## Read a diff

| Field | Meaning |
|---|---|
| `status_match` | Whether the two statuses agree. `status_code1` and `status_code2` are the statuses. |
| `body_compared` | Whether the response bodies were compared. |
| `body_withheld` | Whether the engine kept the bodies of either capture out, because its route carries a credential or settings. Withheld bodies are never compared. |
| `body_diff` | A line diff of the response bodies. It appears only when they were compared and differ. |
| `headers_diff` | The response headers that differ, sorted by name. It appears only when they differ. |
| `duration1_ms`, `duration2_ms` | How long each request took, in milliseconds. |

The diff of two stored captures compares the bodies only when both hold
one. The `diff` in a replay's answer compares them whenever the original
holds a body, because a replay always keeps the answer it got. A replay that
comes back empty where the original held a body then reads as changed.

A replay is stored the way its original was. It does not forward
`Accept-Encoding`, so the answer comes back uncompressed. Its body is
redacted and re-encoded the same way before the two are compared, so a JSON
answer whose keys come back in another order reads as unchanged.

`headers_diff` skips the headers that change on every request:

- `Date`, `X-Request-Id`, `X-Response-Time`, `Retry-After` and `X-Csp-Nonce`.
- `ETag`, because the body comparison already catches a real change.
- The quota and rate limit counters.
- The transport headers: `Content-Length`, `Content-Encoding`,
  `Transfer-Encoding`, `Connection`, `Keep-Alive`, `Via` and `Alt-Svc`.

The nonce inside a `Content-Security-Policy` is masked before the two are
compared, so a change to the rest of the policy still shows.

## Choose what is captured

Capture rules need `request-capture-pro`. Without rules, every request is
captured and kept 24 hours. Once a tenant has at least one enabled rule, it
captures only the requests a rule matches. The first matching rule, oldest
first, decides how long each is kept.

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Request capture** and choose the
   **Capture rules** tab.
2. Choose **New rule**. The **New rule** panel opens.
3. Enter `/api/v1/content/orders/**` in **Route**.
4. Pick `POST` in **Method**.
5. Enter `50` in **Sample, as a percentage**.
6. Pick `7 days` in **Kept for**, and leave **Apply this rule** on.
7. Choose **Create**.

The **Capture rules** list shows the rule with its route, `POST`, `50%`,
`7 days` and **Capturing**.

![The New rule panel with Route, Method, Sample as a percentage, Kept for and Apply this rule filled in for a POST rule.](images/request-capture-new-rule.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"route_pattern": "/api/v1/content/orders/**", "method": "POST", "sample_rate": 0.5, "retention_seconds": 604800}'
```

The answer is `201` with the rule:

```json
{"id":"00341149-f1f7-4887-84d2-96a582b90cae","route_pattern":"/api/v1/content/orders/**","method":"POST","sample_rate":0.5,"retention_seconds":604800,"enabled":true,"created_at":"2026-12-18T04:37:09.708162872Z","updated_at":"2026-12-18T04:37:09.708162872Z"}
```

</div>
</div>

| Field | Meaning | Default |
|---|---|---|
| `route_pattern` | An absolute path. A segment is literal, a glob such as `report-*`, `*` or `{name}` for any one segment, or `**` as the last segment for everything below it. `/api/v1/**` also matches `/api/v1`. Required. | |
| `method` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` or `*`. The console shows `*` as **Every method**. | `*` |
| `sample_rate` | The share of matching requests to keep, from `0` to `1`. The console asks for a percentage. | `1` |
| `retention_seconds` | How long a capture is kept, from 3600 (one hour) to 2592000 (30 days). | `86400` |
| `enabled` | Whether the rule applies. | `true` |

`PATCH /api/admin/request-captures/rules/{id}` changes the fields you send,
and `DELETE` removes the rule. A change reaches every replica within 30
seconds.

If the license lapses, enabled rules keep applying with their retention.
Turning a rule off, editing a rule that is off and deleting a rule stay
free. Creating a rule, turning one on and changing one that is on answer
`402`.

## Replay a set of captures

Creating a set needs `request-capture-pro`. A replay set is a named list of
up to 50 of your tenant's captures. A set replays them in order and compares
each replay with its original.

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Request capture**. The **Captures** tab
   opens.
2. Tick the box on each capture the set should hold, such as the
   `GET /api/admin/logging/levels` from [Try it](#try-it). A set takes only
   your own tenant's captures, so the boxes on other tenants' rows are
   turned off.
3. Choose **New replay set from 1**. The number is how many captures you
   ticked.
4. Enter `settings smoke` in **Name**, and choose **Create**.
5. Open the **Replay sets** tab. It lists **settings smoke** with `1` under
   **Captures**.
6. Choose **Replay**, the play icon on the set's row. A dialog asks
   **Replay settings smoke?**.
7. Choose **Replay**.

The tab shows the heading **Replayed settings smoke** and the line
**1 of 1 returned the same response as when captured.**

Each call is listed with **Same** or **Changed**. Beside it are its status
then and now, and its time then and now.

![The Replay sets tab after a replay: Replayed settings smoke, 1 of 1 returned the same response as when captured, and one GET marked Same.](images/request-capture-replay-set.png)

</div>
<div data-path="api">

Create a set from the capture of [Try it](#try-it):

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/sets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "settings smoke", "capture_ids": ["'"$CAPTURE_ID"'"]}'
```

The answer is `201` with the set:

```json
{"id":"613846ea-467b-4a16-8ee4-455a32503a51","name":"settings smoke","capture_ids":["9bfcdee7-d00d-4113-97bd-c8aec89279a0"],"created_at":"2026-12-18T04:38:56.97818913Z"}
```

Copy its `id` into `SET_ID`, and replay the set:

```bash
curl -X POST http://localhost:3001/api/admin/request-captures/sets/$SET_ID/replay \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"confirm_replay": true}'
```

```json
{
  "results": [
    {
      "capture_id": "9bfcdee7-d00d-4113-97bd-c8aec89279a0",
      "method": "GET",
      "path": "/api/admin/logging/levels",
      "replay_id": "9c3de509-3e52-4456-9729-f0d4e6689396",
      "diff": {
        "id1": "9bfcdee7-d00d-4113-97bd-c8aec89279a0",
        "id2": "9c3de509-3e52-4456-9729-f0d4e6689396",
        "status_match": true,
        "status_code1": 200,
        "status_code2": 200,
        "body_compared": true,
        "body_withheld": false,
        "duration1_ms": 2.37,
        "duration2_ms": 1.242
      }
    }
  ],
  "set_id": "613846ea-467b-4a16-8ee4-455a32503a51"
}
```

</div>
</div>

`results` holds one entry per capture, in the set's order. An entry carries
the `replay_id` and `diff` of its replay. A capture that could not be
replayed carries an `error` instead, such as
`capture not found, it may have expired`, and the rest still run. Keep the
captures a set depends on with a rule whose retention outlasts the set.

A set that holds a write needs `"confirm_mutating": true` as well. Nothing in
the set runs until you send it. In the console, the tab then shows **This set
includes a write**, with a **Replay including writes** button.

A set's name is unique in its tenant. Listing, reading, replaying and
deleting sets stay free after a lapse. Deleting a set keeps its captures.

## Who can see captures

Every route needs an admin or a super admin.

- An admin sees only their own tenant's captures. An admin who names another
  tenant with `?tenant_id=` gets `403`.
- A super admin's list holds every tenant's captures. Pass
  `?tenant_id=<tenant>` to read one tenant, or `?tenant_id=*` to mix every
  tenant into each page.

Capture rules and replay sets always belong to your own tenant. The capture
list, the rule list and the set list each carry `licensed`, which says
whether this install may create rules and sets.

## Settings

There is nothing to configure. Request capture runs on every install. If you
set `LYEVE_PLUGINS` to choose which features start, include `request-capture`
in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/request-captures` | List captures, newest first, with `limit` and `offset`. Filter with `?method=`. |
| `GET` | `/api/admin/request-captures/{id}` | Fetch one capture. |
| `DELETE` | `/api/admin/request-captures/{id}` | Delete one capture. Answers `204`. |
| `POST` | `/api/admin/request-captures/{id}/replay` | Send the captured request again and compare the result. |
| `GET` | `/api/admin/request-captures/{id1}/diff/{id2}` | Compare two captures. |
| `POST` | `/api/admin/request-captures/prune` | Delete every expired capture now, and answer the count in `pruned`. Super admin only. |
| `GET` | `/api/admin/request-captures/rules` | Your tenant's capture rules, oldest first, and `licensed`. |
| `POST` | `/api/admin/request-captures/rules` | Create a rule. `201`. Needs `request-capture-pro`. |
| `PATCH` | `/api/admin/request-captures/rules/{id}` | Change a rule. Needs `request-capture-pro` unless the rule ends up off. |
| `DELETE` | `/api/admin/request-captures/rules/{id}` | Delete a rule. `204`. |
| `GET` | `/api/admin/request-captures/sets` | Your tenant's replay sets, newest first, and `licensed`. |
| `POST` | `/api/admin/request-captures/sets` | Create a set: `name` and `capture_ids`. `201`. Needs `request-capture-pro`. |
| `GET` | `/api/admin/request-captures/sets/{id}` | One set. |
| `DELETE` | `/api/admin/request-captures/sets/{id}` | Delete a set and keep its captures. `204`. |
| `POST` | `/api/admin/request-captures/sets/{id}/replay` | Replay every capture in the set. |

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `override_url must have the same scheme and host as the original capture` | The override points somewhere else. |
| `400` | `cannot parse override_url` | The override is not a full URL. |
| `402` | `payment_required`, naming `feature:request-capture-pro` | Creating a rule or a set, or turning on or changing an enabled rule, without the license. |
| `403` | `tenant_id mismatch` | An admin named another tenant. |
| `403` | `super_admin required` | An admin called prune. |
| `404` | `capture record not found` | Unknown id, or another tenant's capture. |
| `404` | `capture record 1 not found`, `capture record 2 not found` | A diff names an unknown capture, or another tenant's. |
| `404` | `capture rule not found`, `replay set not found` | Unknown id, or another tenant's rule or set. |
| `409` | `a replay set with this name already exists` | Your tenant already has a set with that name. |
| `422` | `a capture with no tenant cannot be replayed with your credential, because the replay would run in your own tenant` | The capture belongs to no tenant, carried a credential, and you sent yours. |
| `422` | `route_pattern must be an absolute path such as /api/v1/orders/{id} or /api/v1/**` | The pattern does not parse. `route_pattern may use ** only as its last segment` is the same cause. |
| `422` | `sample_rate must be between 0 and 1`, `retention_seconds must be between 3600 (one hour) and 2592000 (30 days)`, `method must be one of GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS or *` | A rule field is out of range. |
| `422` | `name must be 1 to 255 characters`, `capture_ids must hold 1 to 50 captures`, `every capture id must name a capture this tenant holds` | A set is not valid. |
| `428` | `replay requires confirm_replay: true, which acknowledges auth header substitution`, code `request_capture.confirm_replay` | `confirm_replay` is missing. |
| `428` | `replaying a POST request requires confirm_mutating: true`, code `request_capture.confirm_writes` | The capture changes data and `confirm_mutating` is missing. The message names the capture's method. |
| `428` | `the set holds a write, so replaying it requires confirm_mutating: true`, code `request_capture.confirm_writes` | A set replay without `confirm_mutating`. |
| `502` | `replay could not reach the target` | The replayed request failed to connect. |

## Related

- [Logs](logs.md): every line a request wrote.
- [Request profiling](request-profiling.md): which routes are slow.
- [PII masking](pii-masking.md): keep personal data out of what is stored.
