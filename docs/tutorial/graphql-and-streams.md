---
title: "11. GraphQL, gRPC, streams and realtime"
description: "Send real requests from API labs, query trips over GraphQL, register a persisted query, check the gRPC listener, watch content events arrive on a stream, and see the message broker's state."
sidebar:
  order: 11
covers:
  console:
    - "/admin/api-labs"
    - "/admin/api-labs/graphql"
    - "/admin/api-labs/grpc"
    - "/admin/api-labs/streams"
    - "/admin/settings/graphql"
    - "/admin/settings/graphql/persisted"
    - "/admin/settings/grpc"
    - "/admin/realtime"
    - "/admin/settings/message-broker"
  api:
    - "GET /api/admin/openapi.json"
    - "GET /api/v1/content/{schema}"
    - "POST /api/v1/graphql"
    - "POST /api/admin/graphql/persisted-queries"
    - "GET /api/admin/grpc/status"
    - "GET /api/v1/realtime/events"
    - "GET /api/admin/realtime/metrics"
    - "GET /api/admin/messagebroker/status"
verified:
  engine: v0.68.0
  console: v0.34.0
---

The REST Content API is one way to read your content. In this lesson you send requests from
**API labs**, read the `trip` entries over GraphQL and gRPC, and watch a change arrive on a
live stream. You need the `trip` content type from [lesson 3](model-content.md) and the trips
from [lesson 4](write-and-publish.md). The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`, as [lesson 10](api-access.md) used it. That
token lasts 15 minutes, so sign in again when a call answers `401`.

Every request in **API labs** goes to the engine you are signed in to, as you. There is no
sandbox, so a write changes data and a delete removes it.

## Send a request from API labs

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API labs**. The **REST** tab lists every endpoint this engine serves.
2. Type `content` in **Search endpoints**. Choose **Select** on the row for
   `GET /api/v1/content/{schema}`, which reads **List content**. The button then reads
   **Selected**.
3. Enter `trip` in **schema (in the path)** and choose **Send**.

The answer appears under **Response**. It shows `200 OK`, the time it took, the response
headers and the body. The body lists the published trips from lesson 4, such as
`Danube by bike` and `Portugal by train`. **Copy the response** copies the body.

</div>
<div data-path="api">

```bash
curl http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with an array of trips. Each one carries `id`, `data`, `created_at` and
`updated_at`.

</div>
</div>

![Searching the endpoint list in API labs, selecting the content list route, entering trip and sending it.](./media/graphql-and-streams-rest-send.mp4)

The list comes from the engine's own API document, so a route a feature adds appears here
while that feature runs. When that document cannot be read, the page says so in red and falls
back to the catalog built into the console.

Below **schema (in the path)**, each query parameter of the route has its own field. Enter
`-starts_on` in **sort (query)** and send again: the trips come back with the latest start date
first. In the API, that is `?sort=-starts_on` on the same URL.

## Query trips over GraphQL

> **Requires** a license with the `graphql` feature.

GraphQL builds its schema from your content types. So `trip` already has a `trip` query, a
`trip_one` query and a `createTrip` mutation.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **GraphQL**. **Endpoints** gives the address for queries and
   mutations, and the one for subscriptions. **Schema** lists the **Queries**, **Mutations**
   and **Subscriptions** built from your content types.
2. Choose **Try it in API labs**, which opens the **GraphQL** tab.
3. Replace the text in **Query or mutation** with this, and choose **Send**:

   ```graphql
   { trip(limit: 5) { id title } }
   ```

The answer is `200 OK`, with each trip's `id` and `title` under `data.trip`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ trip(limit: 5) { id title } }"}'
```

The answer is `{"data":{"trip":[...]}}`, with an `id` and a `title` for each trip.

</div>
</div>

GraphQL answers `200` even when a query fails, so read the body. Send
`{ trip(limit: 5) { id name } }` and the body says `Cannot query field "name" on type "Trip".`
in an `errors` array. The lab warns you when a `200` answer carries one.

On an install without the `graphql` feature, **GraphQL** shows a locked card in place of the
endpoints and the schema.

![The GraphQL page on a free install, with the locked card.](./images/graphql-and-streams-graphql-free.png)

![The GraphQL page on a licensed install, with the endpoints and the schema built from the install's content types, trip and trip_stop among them.](./images/graphql-and-streams-graphql-licensed.png)

## Register a persisted query

> **Requires** a license with the `graphql` feature.

A client can send the hash of a query instead of its text. Only queries on this list run by
hash.

<div class="paths">
<div data-path="console">

1. On **Delivery** > **GraphQL**, open the **Persisted queries** tab.
2. Choose **New persisted query**.
3. Enter `{ trip(limit: 10) { id title } }` in **Query** and `LatestTrips` in
   **Operation name**. Add a line in **Description**, such as `The trip list`, then choose
   **Create**.

The query is listed with the first 16 characters of its **Hash**. Under **Actions**, the
buttons copy the full hash, disable the query and delete it. A disabled query shows **off**
and is refused until you enable it again with the same button.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/graphql/persisted-queries \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ trip(limit: 10) { id title } }", "operation_name": "LatestTrips", "description": "The trip list"}'
```

The answer is `201` with `query_hash`, the SHA-256 of the query text. For this query it
starts with `3badf484`. Sending a query that is already listed replaces its operation name and
description, so a field you leave out is cleared.

</div>
</div>

![Opening New persisted query, entering the trip query and its operation name, and creating it.](./media/graphql-and-streams-persisted-query.mp4)

To see it work, send the hash in place of the query:

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"extensions": {"persistedQuery": {"version": 1, "sha256Hash": "<query_hash>"}}}'
```

The answer lists the trips. While the query is disabled, the same call answers an error whose
code is `PERSISTED_QUERY_NOT_FOUND`.
[GraphQL API](../features/graphql-api.md#lock-clients-to-persisted-queries) shows how to refuse
every query that is not on the list.

## Check the gRPC listener

> **Requires** a license with the `grpc` feature.

Only a super admin sees this screen and the **gRPC** tab in **API labs**, because they show
the addresses the engine listens on.

<div class="paths">
<div data-path="console">

Open **Delivery** > **gRPC**. **Listeners** gives the **gRPC** address and the
**Health and REST** address, and says whether **Reflection** is on. **Services** lists each
service with its health status, such as **Serving**. **REST, without a gRPC client** lists the
JSON routes the health listener serves. **Refresh** reads the status again.

To call one, open **Delivery** > **API labs** and choose the **gRPC** tab. Pick
`GET /api/content/{schema}` in **Transcoded route**, enter `trip` in **schema** and choose
**Run**. The answer is `200` with the trips under `items`. Unlike the REST list, it holds the
drafts too, because your account may read them.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/grpc/status \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries `listening`, `address`, `health_address`, `reflection`, each service with
its `status`, and the `transcoded_routes`.

</div>
</div>

When the feature runs but no listener started, the page says to check the engine's start-up
log for a bind failure. The listeners are set in the engine's environment, as
[gRPC API](../features/grpc-api.md#try-it) shows.

![The gRPC page with both listeners, reflection, and the services each reported as serving.](./images/graphql-and-streams-grpc.png)

## Watch content events arrive

> **Requires** a license with the `realtime` feature.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API labs** and choose the **Streams** tab.
2. Choose **Server-sent events** in **Transport**. **Topics** holds `*`, which is every event.
   Replace it with `content:trip`. **Stream URL** shows the address a client would open.
3. Choose **Connect**. The state next to the button changes from **idle** to **open**.
4. In a second browser tab, open a trip and choose **Save**.

The event appears under **What arrives** with its **Time**, **Topic**, **Id** and **Payload**.
The payload names the `action`, the `record_id` and the `schema`, such as
`{"action":"update","record_id":"7f5e6b34...","schema":"trip"}` (the id is shortened here).
**Disconnect** closes the stream and **Clear** empties the list.

</div>
<div data-path="api">

Open the stream and leave it running:

```bash
curl -N "http://localhost:3002/api/v1/realtime/events?topic=content:trip" \
  -H "Authorization: Bearer $TOKEN"
```

Save a trip in another terminal or in the console. The stream prints an
`event: content:trip` block with its `id` and a `data` line that names the action, the record
id and the content type.

</div>
</div>

![Connecting a stream on content:trip, saving a trip in a second tab, and the event arriving in the list.](./media/graphql-and-streams-stream.mp4)

A browser page whose origin is not the engine's own host, or one of its allowed origins, is
refused with `403` and `origin not allowed`. A refused stream can also mean the feature is not
running.

## See who is connected

> **Requires** a license with the `realtime` feature.

<div class="paths">
<div data-path="console">

Open **Insight** > **Realtime** while the stream from the last section is open.
**Server-sent events** shows **Open now** at `1`. **Open now** and **Accepted in**, which
covers the time since the engine started, count your tenant's connections.
**Events pushed, whole engine** and **Rejected, whole engine** count across every tenant.
**WebSocket** counts sockets the same way. Only a super admin sees **Connections by tenant**,
which lists each tenant holding a stream open, with its share. **Refresh** reads the counts
again.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/realtime/metrics \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries `active_connections`, `total_connections`, `events_dispatched`,
`connections_rejected` and `connections_by_tenant`.

</div>
</div>

![The Realtime page with one open stream counted under server-sent events and under the default tenant.](./images/graphql-and-streams-realtime.png)

## Check the message broker

> **Requires** a license with the `messagebroker` feature.

The message broker publishes every content create, update and delete to NATS, Kafka or
RabbitMQ. Only a super admin sees this screen, because it covers every tenant.

<div class="paths">
<div data-path="console">

Open **Settings** > **Message broker**. A badge says how publishing goes. The counters show
what was **Published**, the **Attempts refused by the broker**, what had **Nowhere to send**,
what is **Waiting in the outbox** and what was **Lost after every attempt**. They count since
the engine last started. **Connection** names the **Backend** and the **Target**, and says
whether it is **Connected** and whether **TLS** is on.

On an install with no broker set, the badge reads **No broker, events are discarded**. The page
then says `EVENT_BUS` is unset, and **Published** counts the events that were discarded.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/messagebroker/status \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries `backend`, `connected`, `tls`, the `published`, `failed` and `dropped`
counts, and the outbox's `pending` and `dead` counts. An empty `backend` means no broker is
set.

</div>
</div>

The broker is set in the engine's environment, never on this page.
[Message broker events](../features/message-broker-events.md#settings) lists the settings.

![The Message broker page on an install with no broker set: the counters and the Connection table.](./images/graphql-and-streams-message-broker.png)

## Next

[12. Webhooks, events and email](webhooks-and-email.md) sends a trip change to another
service. For depth, read [GraphQL API](../features/graphql-api.md),
[gRPC API](../features/grpc-api.md), [Realtime](../features/realtime.md) and
[Message broker events](../features/message-broker-events.md).
