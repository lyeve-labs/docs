---
title: Realtime
description: "Push content changes to browsers and apps over Server-Sent Events or WebSocket. Show who is online, broadcast to a tenant and run flows over a socket."
sidebar:
  order: 58
covers:
  console: ["/admin/api-labs/streams", "/admin/realtime"]
  api: ["GET /api/admin/realtime/metrics", "GET /api/admin/realtime/metrics/platform", "GET /api/admin/ws/metrics", "GET /api/v1/realtime/events", "GET /api/v1/realtime/presence", "GET /api/v1/ws/connect", "POST /api/v1/realtime/presence/heartbeat", "POST /api/v1/ws/broadcast"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Requires** a license with the `realtime` feature. See [pricing](https://lyeve.com/pricing/).

Realtime pushes a notice to connected browsers and apps the moment content
changes, so a page updates without polling. A client subscribes to topics over
Server-Sent Events (SSE) or a WebSocket, and receives only its own tenant's
events. A client that reconnects picks up the events it missed.

:::tip[Best for]
- **Live previews and dashboards.** Refetch an entry the moment an editor
  saves it.
- **Showing who is online.** List the users of the tenant who hold a stream
  open, and hear them join and leave.
- **Announcements to every open session.** Broadcast a maintenance notice to
  the tenant's sockets.
- **Request and answer over one socket.** A client runs a published flow and
  reads its answer on the same connection.
- **Your own live topics.** A flow publishes `orders:paid`, and subscribed
  clients get it at once.
:::

:::note[Use something else when]
- A server, not a browser, should hear about changes. [Webhooks](webhooks.md)
  call it with a signed request and keep a history.
- Many backend services consume every change.
  [Message broker events](message-broker-events.md) publish to your broker.
- A client already speaks GraphQL. The [GraphQL API](graphql-api.md) has a
  `contentChanged` subscription.
:::

## In the console

Open **Insight** > **Realtime** to see who is connected right now. **Refresh**
reads the counts again.

- **Server-sent events** shows the streams **Open now** in your tenant and
  those accepted since the counters started (**Accepted in** a time span).
  **Events pushed, whole engine** and **Rejected, whole engine** count every
  tenant.
- **WebSocket** shows the sockets **Open now** in your tenant.
  **Broadcasts, whole engine** and **Reconnections, whole engine** count every
  tenant. **Sockets by state** splits the open sockets.
- **Connections by tenant** appears for a super admin only. It lists each
  tenant that holds a stream open, with its share.

![The Realtime page with two server-sent event streams and two WebSocket connections open, all held by the default tenant, and the events pushed and broadcasts sent so far.](images/realtime.png)

**Delivery** > **API labs**, on its **Streams** tab, opens a stream and shows
what arrives, as [Try it](#try-it) shows. The menu offers it to an `admin` or
`super_admin`.
Console v0.35.0 has no screen to broadcast or to list who is online, so those
sections use the engine API.

## How it works

| Piece | What it does |
|---|---|
| **Topic** | A name a client subscribes to, such as `content:article`. An SSE stream keeps the first 32. |
| **SSE** | `GET /api/v1/realtime/events`, a one-way stream. Browsers reconnect on their own. |
| **WebSocket** | `/api/v1/ws/connect`, both ways: events in, flow runs and their answers over the same socket. |
| **Replay** | Each topic keeps its last 256 events in memory. A client that reconnects with `Last-Event-ID` gets what it missed. |

| Topic | Carries |
|---|---|
| `content:<schema>` | Creates, updates and deletes of entries of that content type, such as `content:article` |
| `schema:changed` | A content type was created or changed. Deleting one sends nothing here. |
| `presence` | Users joining and leaving the list of who is online |
| `*` | Every event of the tenant. The default when no topic is given. |
| any other name | Messages a flow or a broadcast publishes |

A content event carries a notice, not the entry. Read the fields through the
Content API when you need them:

```json
{"action":"create","record_id":"19725b2f-a794-45c5-9786-c78de3590dd2","schema":"post"}
```

`action` is `create`, `update` or `delete`. A `schema:changed` event carries
`{"action":"create","schema":"<name>"}`, and its `action` reads `create` for a
change too.

On a content type with drafts, only published entries send events. Creating
or editing a draft sends nothing. Publishing an entry sends `update`, and so
does unpublishing it.

A notice reaches only a caller who may read that content type, by the same
rules as reading its entries.

When a token or API key carries scopes, each topic is checked against them,
on both transports:

- A `content:<schema>` topic needs `content:read`, or `content.<schema>:read`
  for that one type.
- `schema:changed` needs `schema:read`.
- Another topic needs `read` on the part before its colon, such as
  `orders:read` for `orders:paid`.
- `*` needs `*:read`.

A topic the scopes do not cover is dropped. A connection left with no topic
answers `403`. An API key whose access names a list of content types cannot
subscribe to `*` or `schema:changed`, because both carry other types. An API
key with scopes also needs `realtime:read` to open a stream and `ws:read` to
open a WebSocket.

A browser connection must come from an allowed origin. The `Origin` header
must name the instance's own host or appear in `CORS_ORIGINS`.

- A WebSocket always needs an allowed `Origin`. Browsers send one on every
  socket.
- An SSE stream checks `Origin` when the request carries one. A stream with no
  `Origin` is served, unless the browser marks it as sent from another origin.
  So a page on the instance's own address, and a client outside a browser,
  need not set one.

## Try it

You need a content type named `post` with drafts on, such as the one in
[Create your first content type](../getting-started/first-content-type.md).

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API labs** and choose the **Streams** tab.
2. Leave **Transport** on **Server-sent events**. Replace the `*` in
   **Topics** with `content:post` and choose **Connect**. The badge beside
   the button reads **open**.

   **Topics** takes up to 20 names, separated by commas. Leave it empty to
   receive every topic. **Stream URL** shows the address the page opens, and
   **Copy the stream URL** copies it for a client of your own. With
   **WebSocket** chosen, the address starts with `ws://` or `wss://`.
3. In a second browser tab, open **Content** > **Post** and choose **New entry**.
4. Enter `Realtime check` in **Title**, and a slug no other post uses in
   **Slug**. Choose **Create**.

   The entry is saved as a draft, so nothing arrives in the first tab yet.

5. Open the entry from the list and choose **Publish**.

   The first tab lists the event under **What arrives**. Its topic is
   `content:post`, and its payload is
   `{"action":"update","record_id":"188c45f6-b717-4811-9943-5ac39929bbc2","schema":"post"}`.
   The `record_id` is the entry's id, shown under its title.

   ![The Streams tab of API labs with Transport on Server-sent events, content:post in Topics, the badge reading open, and one content:post event under What arrives.](images/features-realtime-streams-lab.png)

6. Choose **Clear** to empty the table. The button shows only while the
   table holds an event. **Disconnect** closes the stream, and the badge
   reads **closed**.

The table keeps the newest 200 events, newest first. A stream the engine
refuses turns the badge to **failed**. The page then names the two usual
causes: the realtime feature is not running, or the page's origin is not
allowed.

</div>
<div data-path="api">

You need a session token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

1. Open a stream on the topic of `post`:

   ```bash
   curl -N "http://localhost:3002/api/v1/realtime/events?topic=content:post" \
     -H "Authorization: Bearer $TOKEN"
   ```

   The stream opens with a `:ok` comment line and stays open.

2. In a second terminal, set `TOKEN` to the same token. Create an entry with
   a slug no other post uses:

   ```bash
   curl -X POST http://localhost:3002/api/v1/content/post \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"data": {"title": "Realtime check", "slug": "realtime-check"}}'
   ```

   An entry created through the API with no `_status` is published, so the
   first terminal prints its event:

   ```text
   id: 16
   event: content:post
   data: {"action":"create","record_id":"19725b2f-a794-45c5-9786-c78de3590dd2","schema":"post"}
   ```

   `record_id` is the `id` in the create answer.

3. While the stream is open, list who is online:

   ```bash
   curl "http://localhost:3002/api/v1/realtime/presence?limit=20" \
     -H "Authorization: Bearer $TOKEN"
   ```

   You are on the list, with `"connection_count":1`. The list counts SSE
   streams only.

</div>
</div>

## Server-Sent Events

`GET /api/v1/realtime/events`, with `topic` repeated for each topic. Each
message has three fields:

- `id` is what a reconnect sends back as `Last-Event-ID`. A browser's
  `EventSource` sends it on its own.
- `event` is the topic.
- `data` is the notice as JSON.

A comment line keeps the stream open every 10 seconds. That is inside the
usual idle timeout of a proxy in front of the instance.

A page served from the instance's own address can open a stream with its
signed-in session. A page on another origin cannot send that session, because
the API does not accept credentials from another origin. Such a page uses a
WebSocket. A server, or any client that sets its own headers, can use SSE from
anywhere.

## WebSocket

Connect to `/api/v1/ws/connect`, with `topic` in the query as for SSE. A
WebSocket takes every topic it names. A browser cannot set an `Authorization`
header on a WebSocket, so it sends the credential as a subprotocol:

```javascript
const ws = new WebSocket(
  "wss://lyeve.example.com/api/v1/ws/connect?topic=content:article",
  ["lyeve.v1", `lyeve.bearer.${token}`],
);
ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  console.log(msg.type, msg.topic, msg.data);
};
```

The server answers with the `lyeve.v1` subprotocol. The subprotocol carries a
session token, not an API key. A client that can set headers sends
`Authorization: Bearer <token>` or `X-API-Key: <key>`, with an `Origin`,
instead. A `?token=` parameter is ignored, because query strings end up in
proxy logs and browser history.

Every message is JSON with `type`, `id`, `data` and `ts`, plus `topic` on an
event. The first message has the type `ack`. Its `data` names the connection
(`conn_id`) and the topics it holds:

```json
{"type":"ack","id":0,"data":{"conn_id":"Ar5coJsylML7Xxt6I2Pi4g","topics":["content:post","maintenance"]},"ts":"2026-12-18T08:29:39.411186855Z"}
```

An event has the type `event`:

```json
{"type":"event","topic":"content:post","id":567,"data":{"action":"create","record_id":"26ca412d-7a01-47a8-ad1f-0ad3e3a75ac5","schema":"post"},"ts":"2026-12-18T08:29:42.36151307Z"}
```

A broadcast to the whole tenant has the type `broadcast` and no topic. A
client that can set headers sends `Last-Event-ID` on the handshake to replay
what it missed. A browser cannot.

The server pings every 30 seconds, and browsers answer on their own. A socket
that sends nothing for 120 seconds, not even a pong, is closed. A client
message is at most 64 KB, and a larger one closes the socket.

### Run a flow over the socket

A client runs a published flow of its tenant and reads the answer on the same
socket:

```json
{"type": "flow.run", "ref": "r1", "slug": "order-totals", "input": {"order": 7}}
```

```json
{"type": "flow.result", "id": 0, "data": {"ref": "r1", "slug": "order-totals", "run_id": "...", "status": 200, "body": {"total": 42}}, "ts": "..."}
```

`ref` comes back, cut at 128 characters, so you can match answers to
requests. `data` also carries the flow's `headers` when it sets any. `input`
must be an object or absent.

The flow's HTTP trigger must list `realtime` in its protocols. Its `auth`
setting decides whether this caller may run it: `public` and `auth` flows
answer, `admin` flows do not. The flow's rate limit and cache apply. Starting
a flow this way needs the `flow-pro` capability.

Runs on one socket are served one at a time, in order. A refusal comes back as
an `error` message whose data carries the `ref`, a `code` and a `message`:

```json
{"type":"error","id":0,"data":{"ref":"r1","code":"NOT_FOUND","message":"flow not found"},"ts":"2026-12-18T08:34:31.004676299Z"}
```

| Code | Meaning |
|---|---|
| `NOT_FOUND` | No published flow has that slug, its trigger does not list `realtime`, or its `auth` setting excludes the caller |
| `PAYMENT_REQUIRED` | The license does not carry `flow-pro` |
| `RATE_LIMITED` | The flow's rate limit refused the call |
| `LOOP_DETECTED` | The call would nest flows too deep |
| `BAD_REQUEST` | `input` is not an object |
| `UNAVAILABLE` | The flow could not run |
| `BUSY` | Eight runs are already waiting on this socket |

Any other message a client sends is ignored.

## Broadcast to a tenant

```bash
curl -X POST http://localhost:3002/api/v1/ws/broadcast \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"topic": "maintenance", "payload": {"message": "Publishing pauses at 18:00 UTC"}}'
```

With one socket open on `content:post` and `maintenance`, the answer is:

```json
{"connections_reached":2,"total_connections":1}
```

With a `topic`, sockets subscribed to it receive the message as an `event` on
that topic. Without one, every socket of the tenant receives it as a
`broadcast`, once for each topic it holds.

- `connections_reached` counts the tenant's topic subscriptions, whatever
  topic you named. The socket above holds two topics, so it counts twice.
- `total_connections` is the number of sockets open on this instance, in
  every tenant.

Both counts cover this instance only. With `REALTIME_BACKEND` set, the message
also reaches sockets on the other instances. The body is at most 64 KB.
Broadcast needs the `admin` role and reaches WebSocket clients only.

## Show who is online

A signed-in user is on the presence list while they hold an SSE stream open.
Each join and leave is published on the `presence` topic. Keep a user listed
with a heartbeat at least every 60 seconds, because a user without one drops
off:

```bash
curl -X POST http://localhost:3002/api/v1/realtime/presence/heartbeat \
  -H "Authorization: Bearer $TOKEN"
```

The heartbeat answers `{"status":"ok"}`. `GET /api/v1/realtime/presence`
lists the users, paginated with `limit` and `offset`:

```json
{
  "data": [
    {
      "connected_at": "2026-12-18T08:28:57.964553968Z",
      "connection_count": 1,
      "display_name": "a***@example.com",
      "last_heartbeat_at": "2026-12-18T08:28:57.964553968Z",
      "user_id": "59086821-48e8-48e8-bc9b-ed367570f029"
    }
  ],
  "limit": 20,
  "offset": 0,
  "total_count": 1
}
```

`connection_count` is the number of streams the user holds open.
`display_name` is the user's address masked, such as `a***@example.com`, so
users can be told apart without reading the address. An account with no
address reads `Signed-in user`. An admin and a super admin also get `email`,
the user's full address. Every other role sees the list as above.

A join or leave event on the `presence` topic carries `action`, `user_id`
and `display_name`. It never carries the full address, whatever the role of
the subscriber.

## Publish from a flow

The `realtime.publish` node sends one event to a topic in the run's tenant.
Subscribers to that topic and to `*` receive it like any other event, with an
id they can replay from. Its config is `topic` (required, at most 255
characters, no line breaks) and `payload` (an object of at most 64 KB as JSON):

```json
{"type": "realtime.publish", "config": {"topic": "orders:paid", "payload": {"order_id": "{{ input.id }}"}}}
```

The node's output is what it published: `topic`, `tenant_id`, `payload` and
`published_at`. The event is not stored, and webhooks and other flows do not
see it. With `REALTIME_BACKEND` set, it reaches clients on every instance. A
test run publishes nothing. See [Flows](flows.md).

## Settings

| Variable | What it does | Default |
|---|---|---|
| `CORS_ORIGINS` | Origins a browser may connect from, comma-separated | `http://localhost:5173` |
| `REALTIME_BACKEND` | Set `redis` so an event reaches clients on every instance behind a load balancer. Read from the environment only. | unset, so events stay on one instance |
| `REALTIME_REDIS_URL` | The Redis for realtime. Read from the environment only. | `REDIS_URL` |
| `REDIS_URL` | The Redis the instances already share | `redis://localhost:6379/0` |

When the Redis cannot be reached, each instance keeps delivering its own events
and retries the connection in the background. If you set `LYEVE_PLUGINS` to
choose which features start, include `realtime`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md) and
[Scaling](../scaling/index.md).

## Routes

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/v1/realtime/events` | signed in | Open an SSE stream |
| `GET` | `/api/v1/ws/connect` | signed in | Open a WebSocket |
| `POST` | `/api/v1/ws/broadcast` | `admin` | Send a message to the tenant's sockets |
| `GET` | `/api/v1/realtime/presence` | signed in | List online users, paginated |
| `POST` | `/api/v1/realtime/presence/heartbeat` | signed in | Keep the caller on the list |
| `GET` | `/api/admin/realtime/metrics` | `admin` | SSE connection counts for the tenant |
| `GET` | `/api/admin/ws/metrics` | `admin` | WebSocket connection counts for the tenant |
| `GET` | `/api/admin/realtime/metrics/platform` | `super_admin` | SSE connection counts for every tenant |

The metrics routes answer with these fields:

- `total_connections`: connections accepted since the counters started
- `active_connections`: connections open now
- `connections_by_tenant`: open connections per tenant
- `events_dispatched`, `reconnections` and `connections_rejected`
- `since`: when the counters started

The SSE metrics add `heartbeats_sent`. The WebSocket metrics add
`idle_connections`, `connections_by_state`, `broadcasts_sent`, `pings_sent`,
`pongs_received` and `uptime_secs`.

## Limits and errors

| Limit | Value |
|---|---|
| SSE streams per tenant | 1000 |
| SSE streams per client address | 100 |
| WebSockets per tenant | 1000 |
| Topics per SSE stream | 32 |
| Replayed events per topic | 256 |
| WebSocket message and broadcast body | 64 KB |

| Status | Message | Cause |
|---|---|---|
| `402` | `payment_required` | The license does not carry `realtime` |
| `403` | `origin not allowed` | An SSE stream's `Origin` is not the instance's host and not in `CORS_ORIGINS`, or it has no `Origin` and the browser marks it as sent from another origin |
| `403` | `Forbidden` | A WebSocket's `Origin` is missing, or is not the instance's host and not in `CORS_ORIGINS` |
| `403` | `insufficient scope for requested topics` | The caller's scopes cover none of the requested topics |
| `403` | `insufficient scope` | An API key with scopes lacks `realtime:read` or `ws:read` |
| `400` | `invalid topic parameter: empty topic` | An SSE topic is empty, too long or holds a line break. The text after the colon names which. |
| `429` | `max connections (1000) reached for tenant "acme"` | The tenant is at its connection limit |
| `413` | `broadcast payload exceeds maximum size` | A broadcast body is over 64 KB |
| `400` | `payload is required` | A broadcast had no payload |

:::caution
Replay keeps events in memory. After a restart, a reconnecting client starts
from new events.
:::

## Related

- [Webhooks](webhooks.md): signed calls to your servers for the same changes.
- [GraphQL API](graphql-api.md): the `contentChanged` subscription.
- [Client libraries](../sdk/index.md): `@lyeve-labs/client-realtime` wraps
  both transports.
- [Flows](flows.md): run flows over the socket and publish to topics.
