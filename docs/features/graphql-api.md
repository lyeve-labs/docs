---
title: GraphQL API
description: "Query and change your content over a GraphQL schema built from your content types. Subscribe to changes and lock clients to approved queries."
sidebar:
  order: 31
covers:
  console: ["/admin/api-labs/graphql", "/admin/settings/graphql", "/admin/settings/graphql/persisted"]
  api:
    - "DELETE /api/admin/graphql/persisted-queries/*"
    - "GET /api/admin/graphql/persisted-queries"
    - "GET /api/admin/graphql/persisted-queries/*"
    - "GET /api/v1/graphql"
    - "GET /api/v1/graphql/ws"
    - "PATCH /api/admin/graphql/persisted-queries/*"
    - "POST /api/admin/graphql/persisted-queries"
    - "POST /api/admin/graphql/persisted-queries/*"
    - "POST /api/v1/graphql"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `graphql` feature. See [pricing](https://lyeve.com/pricing/).

The GraphQL API serves your content types as one GraphQL schema at
`/api/v1/graphql`, beside the REST Content API. Every content type gets a list
query, a single-entry query, and create, update and delete mutations. The
schema follows your content types without a restart. A client asks for exactly
the fields it needs, and subscriptions tell it when content changes.

:::tip[Best for]
- **Frontends that need several content types in one request.** A home page
  fetches the latest posts and the navigation in one round trip.
- **Typed clients.** Introspection gives code generators the exact types of
  your content model.
- **Locking production clients to known queries.** Persisted queries let only
  the operations you approved run.
- **Live updates in an app that already speaks GraphQL.** `contentChanged`
  pushes each change over a WebSocket.
- **Starting flows from a GraphQL client.** `runFlow` calls a published flow.
:::

:::note[Use something else when]
- A script or server reads and writes a few entries. The REST
  [Content API](../reference/api-endpoints.md#read-and-write-content) needs no
  license and no query language.
- A service calls LyEve at high volume from inside your network. The
  [gRPC API](grpc-api.md) suits generated clients over HTTP/2.
- A browser needs change notices without GraphQL. [Realtime](realtime.md)
  streams them over Server-Sent Events or WebSocket.
:::

## In the console

Open **Delivery** > **GraphQL**. The page has two tabs.

- **Schema** opens first. Its **Endpoints** table gives the address for
  queries and mutations (`POST /api/v1/graphql`) and the one for
  subscriptions (`GET /api/v1/graphql/ws`). **A first request** is a `curl`
  command, and the copy button beside it copies the command. Below it,
  **Schema** lists
  every root field generated from your content types under **Queries**,
  **Mutations** and **Subscriptions**, each with its arguments and what it
  does.
- **Persisted queries** lists the queries clients may send by hash. A row
  shows the **Operation**, the first 16 characters of the **Hash** and the
  **Query** text. Under **Actions**, three buttons copy the full hash, disable
  or enable the query, and delete it. **New persisted query** registers one.

![The Schema tab of the GraphQL page, with the Endpoints table, A first request, and the Queries, Mutations and Subscriptions generated from the content types.](images/graphql-api.png)

On the **Persisted queries** tab, each row carries more than its query:

- The **Operation** cell shows the operation name, or `unnamed`. The
  description you gave sits under it.
- An **off** badge marks a query you disabled. A client that sends its hash
  is refused until you enable it again.
- An **automatic** badge marks a query a client registered itself. That
  happens only when auto register is on, as described under
  [Lock clients to persisted queries](#lock-clients-to-persisted-queries).
- The list shows 50 queries a page, with page links below it.
- The delete button asks **Delete persisted query LatestPosts?** first, with
  the name of the row. Clients that send only its hash are refused after
  that.

![The Persisted queries tab with LatestPosts and PostBySlug enabled, and PostTitles marked off. Each row shows its description, the first 16 characters of its hash, its query and the copy, enable and delete buttons.](images/features-graphql-api-persisted.png)

**Try it in API labs**, at the top of the **Schema** tab, opens **Delivery** > **API labs**
on its **GraphQL** tab. There you run a query or a mutation as yourself.
A subscription and a request by hash come from a client, so the console does
not send them. The persisted query rules are settings, listed under
[Settings](#settings).

## How the schema is built

The schema is generated from your content types. It is rebuilt when a content
type is created or changed. For a content type named `post`:

| Field | Arguments | Returns |
|-------|-----------|---------|
| `post` | `limit` (default 50, 1 to 500), `offset`, `where`, `locale` | A list of `Post` |
| `post_one` | `id`, `locale` | One `Post`, or `null` when it does not exist |
| `createPost` | `input` | The created `Post` |
| `updatePost` | `id`, `input` | The updated `Post`, or `null` when it does not exist |
| `deletePost` | `id` | `true` when an entry was deleted |

A list comes newest first when the content type sets `with_created_at`.
Without it, a list comes in `id` order.

The field names follow the content type's name:

| Content type name | List | Single | Type and mutation suffix |
|---|---|---|---|
| `post` | `post` | `post_one` | `Post` |
| `articles` | `articles` | `article` | `Articles` |
| `blog-post` | `blog_post` | `blog_post_one` | `BlogPost` |
| `news` | `news` | `news_one` | `News` |

- The list field is the name with each `-` turned into `_`.
- The single field drops a final `s` when at least three characters remain
  and the name does not end in `ss`, `us`, `is` or `ws`. Otherwise it adds
  `_one`.
- Types and mutations use the name in PascalCase, never singularized, so
  `articles` gives `createArticles`.

Introspection, or the **Schema** tab in the console, shows the exact names.

Every type has `id`. It also has `created_at` and `updated_at` when the
content type sets `with_created_at` and `with_updated_at`. Fields map by
`field_type`:

| `field_type` | GraphQL type |
|--------------|--------------|
| `number` | `Float` |
| `integer` | `Int64`, a 64-bit integer sent as a JSON number |
| `decimal` | `Decimal`, a string with the field's scale, such as `"19.90"` |
| `boolean` | `Boolean` |
| `datetime` | `DateTime`, an RFC 3339 string |
| `json` | `JSON`, passed through |
| `rich_text` with `"format": "document"` | `JSON`, an object holding `document` and `html` |
| `uid` | `ID` |
| every other type, such as `text`, `rich_text`, `email`, `url` and `media` | `String` |

Every content field can be `null` on output, required ones included. An
access rule can hide any field, and a hidden field reads as `null`. If you
generate typed clients from the schema, generate them again.

On input:

- A required field is non-null in a create input unless it declares a
  `default`.
- Every field of an update input is optional.
- A `belongs_to` relation appears as `<field>_id`, the related entry's id.
  You can filter on it, and a create or update input sets it under the same
  name. An entry you read can be written back as it reads.
- A relation kept on the other content type, such as `has_many`, is not part
  of an input.

Every relation field is also served under its own name as the entries it
points at:

- A `belongs_to` or `has_one` relation is one object.
- A `has_many` or `many_to_many` relation is a list, newest first. It takes
  `limit` (default 25, at most 100) and `offset`.
- Each related entry is read in your tenant under the same access rules and
  field mask as a query of its own type.
- Deleted entries are left out. So are drafts, unless you may read that
  type's drafts.
- A relation into a content type GraphQL does not serve is left out.
- So is a `has_one` or `has_many` with no key to read, and a `many_to_many`
  from a type to itself.

Every type also has `resolved_locale`. It is set when the read asked for a
locale.

A content type's `transports` block decides whether GraphQL serves it. `r`
gives queries only, and `w` gives mutations only. `off` removes the type from
the schema and from subscriptions. See
[Transports](../reference/api-endpoints.md#serve-a-content-type-over-some-transports-only).

## Try it

You need a content type named `post` with the fields `title`, `slug` and
`body`, such as the one in
[Create your first content type](../getting-started/first-content-type.md).
For the console steps, you are signed in to the console as an admin.
For the API steps, you need an admin's token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Check the endpoint is on.**

<div class="paths">
<div data-path="console">

Open **Delivery** > **GraphQL**. The **Endpoints** table shows
`POST /api/v1/graphql` for queries and mutations and `GET /api/v1/graphql/ws`
for subscriptions.

</div>
<div data-path="api">

Send a `GET` to the endpoint. It only reports whether the endpoint is ready.

```bash
curl http://localhost:3002/api/v1/graphql -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"GraphQL endpoint ready. POST a query to this URL.","plugin":"graphql","version":"v0.68.0"}
```

`version` is the engine's release.

</div>
</div>

**2. Create an entry.** A mutation needs the `editor`, `admin` or
`super_admin` role.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API labs** and choose the **GraphQL** tab.
2. Paste this in **Query or mutation**:

   ```graphql
   mutation { createPost(input: {title: "From GraphQL", slug: "from-graphql"}) { id title } }
   ```

   The badge **This document mutates** appears beside **Send**.
3. Choose **Send**. The console asks **Send this mutation?**
4. Choose **Send it**.

The notice **That was a mutation, so its changes are already applied.**
appears above **Response**. **Response** shows `200 OK` and the body.
`createPost.id` is the new entry's id. The text you sent stays in the box, so
a second **Send** creates a second entry.

![API labs on its GraphQL tab after the createPost mutation. The badge This document mutates sits beside Send, the notice says the changes are already applied, and Response shows 200 OK with the new entry's id and title.](images/features-graphql-api-mutation.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "mutation { createPost(input: {title: \"From GraphQL\", slug: \"from-graphql\"}) { id title } }"}'
```

```json
{"data":{"createPost":{"id":"68f9b277-787f-4821-beba-07fe4a61fd1c","title":"From GraphQL"}}}
```

`createPost.id` is the new entry's id.

</div>
</div>

**3. Query it with a filter.**

<div class="paths">
<div data-path="console">

1. In **API labs** on the **GraphQL** tab, replace the text in
   **Query or mutation** with this query:

   ```graphql
   { post(limit: 5, where: {slug: "from-graphql"}) { id title } }
   ```

2. Choose **Send**. A query runs without asking first.

**Response** lists the entry from step 2 under `data.post`. Each time you ran
step 2 added one more entry with that slug.

![A createPost mutation is confirmed and sent from API labs, then a query filtered on its slug returns the new entry.](./media/graphql-api-mutation.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ post(limit: 5, where: {slug: \"from-graphql\"}) { id title } }"}'
```

```json
{"data":{"post":[{"id":"68f9b277-787f-4821-beba-07fe4a61fd1c","title":"From GraphQL"}]}}
```

</div>
</div>

**4. Pass the slug as a variable.** A client rarely writes a value into the
query text. It declares a variable in the query and sends the value beside
it.

<div class="paths">
<div data-path="console">

1. In **API labs** on the **GraphQL** tab, replace the text in
   **Query or mutation** with this query:

   ```graphql
   query PostBySlug($slug: String!) {
     post(limit: 5, where: {slug: $slug}) { id title }
   }
   ```

2. Enter this in **Variables**:

   ```json
   {"slug": "from-graphql"}
   ```

3. Choose **Send**.

**Response** shows `200 OK` and the same entries as step 3.

Now clear **Variables** and choose **Send** again. **Response** still shows
`200 OK`, and the console warns **The status is 200, but the body has an
errors array.** The body reads:

```json
{"data":null,"errors":[{"message":"Variable \"$slug\" of required type \"String!\" was not provided.","locations":[{"line":1,"column":18}]}]}
```

A GraphQL request that fails on its document answers `200`, so read the
body, never the status alone.

**Variables** takes a JSON object or nothing. The console does not send
anything else:

- Text that is not JSON shows **Variables are not valid JSON:** followed by
  where it stopped.
- A JSON value that is not an object, such as a list, shows
  **Variables are a JSON object, such as {"id": "abc"}.**

</div>
<div data-path="api">

Send the value in `variables`, beside `query`:

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "query PostBySlug($slug: String!) { post(limit: 5, where: {slug: $slug}) { id title } }", "variables": {"slug": "from-graphql"}}'
```

The answer is the same as step 3:

```json
{"data":{"post":[{"id":"68f9b277-787f-4821-beba-07fe4a61fd1c","title":"From GraphQL"}]}}
```

Leave out `variables` and send it again. The status is still `200`, and the
body holds the failure:

```json
{"data":null,"errors":[{"message":"Variable \"$slug\" of required type \"String!\" was not provided.","locations":[{"line":1,"column":18}]}]}
```

A GraphQL request that fails on its document answers `200`, so check the
body for `errors`, never the status alone.

</div>
</div>

**5. Register a query as persisted.** A persisted query is a query stored on
the engine, so a client can send its hash instead of its text.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **GraphQL** and choose the **Persisted queries** tab.
2. Choose **New persisted query**.
3. Enter `{ post(limit: 10) { id title } }` in **Query**.
4. Enter `LatestPosts` in **Operation name**.
5. Optionally, enter a note for your team in **Description**, such as
   `Home page list of the ten newest posts.`
6. Choose **Create**.

The query is listed with the first 16 characters of its hash, and the
description under its name. The copy button under **Actions** copies the
whole hash.

</div>
<div data-path="api">

The persisted query routes take a person's sign-in only. `TOKEN` is the
token you got by signing in, and your account needs the `admin` or
`super_admin` role. An [admin token](../how-to/admin-tokens.md) and an
[API key](api-keys.md) are refused here.

```bash
curl -X POST http://localhost:3001/api/admin/graphql/persisted-queries \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ post(limit: 10) { id title } }", "operation_name": "LatestPosts"}'
```

The answer is `201`:

```json
{"query_hash":"3dcad57a95db75a0630fe999ef98d93935d16725f1177c90219aff68c42e3662","query":"{ post(limit: 10) { id title } }","operation_name":"LatestPosts","description":"","enabled":true}
```

`query_hash` is the SHA-256 of the query text, so the same text always gives
the same hash. Registering the same text again answers `201` too, and its
`operation_name` and `description` replace the ones stored.

</div>
</div>

**6. Run it by hash alone.** Only a client sends a hash, so this step is an
API call. Take the hash from the copy button on the **Persisted queries** tab
or from `query_hash` in step 5:

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"extensions": {"persistedQuery": {"version": 1, "sha256Hash": "3dcad57a95db75a0630fe999ef98d93935d16725f1177c90219aff68c42e3662"}}}'
```

The answer is the same `data` as sending the text: up to ten posts, the one
from step 2 among them. On an install with three other posts it reads:

```json
{"data":{"post":[{"id":"0a6563a8-ccc8-45f7-867e-0f0e1ab78079","title":"Five ways to reuse a long article"},{"id":"4581a6e0-4dc1-497b-b5db-47744214afb7","title":"Planning a content calendar"},{"id":"68836590-70bd-41f0-bc75-42559a3cca52","title":"Writing for skimmers"},{"id":"68f9b277-787f-4821-beba-07fe4a61fd1c","title":"From GraphQL"}]}}
```

## Query and filter

- `limit` defaults to 50 and is held between 1 and 500. A negative `offset`
  counts as 0.
- `where` matches fields by equality, combined with AND. `id` and `<field>_id`
  relations can always be filtered. Media and JSON fields cannot.
- On a content type with draft and publish, a list holds published entries
  unless `where` names `_status`. A status other than `published` is refused
  unless you may read drafts.
- `locale`, or an `Accept-Language` header, serves translated fields. See
  [Localization](localization.md).

Mutations follow these rules:

- An update input needs at least one field. An empty one is refused with
  `update input must contain at least one field`.
- On a content type with soft delete, a delete sets `deleted_at` instead of
  removing the row. An update then answers `null` for that entry.
- A content type with no fields of its own gets no create mutation.
- Queries and mutations only reach the caller's tenant.

Creates and updates follow the content type's validation rules, as REST writes
do. A create fills in each field's `default` first, so a required field with a
default can be left out. An update checks only the fields it sets. It checks a
rule across two fields against the stored entry. A refusal answers
`INVALID_INPUT` with the message REST gives. `field` and `rule` sit beside the
code, and `extensions.validation` lists every failure, each with `field`,
`rule`, `code` and `message`.

To clear a field, send `null` for it in a variable. A field the input leaves
out keeps its value, and a required field refuses `null` with `INVALID_INPUT`.
A `null` written in the query text is refused as a syntax error, so pass it in
a variable. Replace the `id` value in `variables` with `createPost.id` from
step 2:

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "mutation($id: ID!, $input: PostUpdateInput!) { updatePost(id: $id, input: $input) { id body } }", "variables": {"id": "68f9b277-787f-4821-beba-07fe4a61fd1c", "input": {"body": null}}}'
```

```json
{"data":{"updatePost":{"body":null,"id":"68f9b277-787f-4821-beba-07fe4a61fd1c"}}}
```

## Who may call it

Every `/api/v1/graphql` route needs a signed-in caller or an API key, with the
same token you use for REST. A request without one answers `401`.

- **Mutations** need the `editor`, `admin` or `super_admin` role. An API key
  needs the `graphql:read` scope for the route and the `graphql:write` scope
  for a mutation.
- **Introspection** is open to admins only by default.
  `GRAPHQL_INTROSPECTION` changes that. An API key limited to some content
  types cannot introspect at all.
- **The body** must be `Content-Type: application/json`, or the answer is
  `415`. Browser forms cannot send that type. Cross-origin JSON needs a
  preflight that LyEve refuses, which closes cross-site requests.

## Subscribe to changes

Connect a WebSocket to `/api/v1/graphql/ws` with the `graphql-transport-ws`
subprotocol, the protocol of the `graphql-ws` client library. A connection that
does not offer it is closed with `1008` right after the upgrade.

- Authenticate the upgrade request itself, with an `Authorization` header or
  the session cookie, like any other call. An upgrade without one answers
  `401`.
- Send `connection_init` within 10 seconds. The server answers
  `connection_ack`. The payload can be empty, or carry `Authorization` with a bearer token. That token
  must belong to the same tenant as the upgrade.
- The upgrade needs an `Origin` header that is in `CORS_ORIGINS` or matches the
  instance's own host. Any other origin is refused with
  `403 origin not allowed`.
- The socket carries subscriptions only. A query or a mutation sent over it is
  refused with an `error` message whose `extensions.code` is
  `OPERATION_NOT_SUPPORTED`. Send those as a POST to `/api/v1/graphql`.
- Each instance holds at most 1,000 open sockets per tenant and 100 per client
  address. An upgrade past either answers `429` before the socket opens.
  Close a socket you no longer use.
- One socket runs at most 32 subscriptions at once. One more is refused with
  an `error` message whose `extensions.code` is `TOO_MANY_SUBSCRIPTIONS`, and
  the others carry on. Complete one before you start another.
- With `GRAPHQL_REQUIRE_PERSISTED=true`, a subscription has to be an approved
  persisted query too. See
  [Lock clients to persisted queries](#lock-clients-to-persisted-queries).
- The server answers a `ping` with a `pong` that carries the same payload, so a
  client's keep-alive works.
- A subscriber that reads too slowly is dropped, and the server sends
  `complete` for it. Subscribe again to continue.
- When the connection itself is at fault, the server closes the socket with the
  protocol's code, which the `graphql-ws` client reads:

  | Code | Cause |
  |------|-------|
  | `4400` | A message the protocol does not allow, such as an unknown `type`. |
  | `4401` | A `subscribe` before `connection_ack`. |
  | `4403` | The server refused `connection_init`, such as for a token that does not verify. |
  | `4408` | No `connection_init` within 10 seconds of the upgrade. |
  | `4409` | A `subscribe` whose `id` is already running. |
  | `4429` | A second `connection_init`. |

| Subscription | Fires when | Fields |
|--------------|------------|--------|
| `schemaChanged` | A content type is created or changed. | `schema`, `action`, `timestamp` |
| `contentChanged(schema: "post")` | An entry of that type is created, updated or deleted. Leave out `schema` for every type. | `schema`, `action`, `recordId`, `data`, `timestamp` |

`data` is the stored entry with its system fields. It is the entry after the
change, or as it was on a delete. An update to the entry from step 2 sends:

```json
{"type":"next","id":"1","payload":{"data":{"contentChanged":{"action":"update","data":{"_status":"published","author_id":null,"body":null,"cover":null,"id":"68f9b277-787f-4821-beba-07fe4a61fd1c","slug":"from-graphql","summary":"Changed over GraphQL","title":"From GraphQL","updated_at":"2026-12-17T16:36:55.337145+00:00"},"recordId":"68f9b277-787f-4821-beba-07fe4a61fd1c","schema":"post","timestamp":"2026-12-17T16:36:55.338758376Z"}}}}
```

`schemaChanged` reports every change with the `action` value `create`.
Deleting a content type sends nothing.

## Lock clients to persisted queries

Persisted queries follow the Automatic Persisted Queries protocol. A client
sends `extensions.persistedQuery.sha256Hash` instead of the query text. Each
tenant has its own list.

- An unknown hash, or one you disabled, answers an error whose
  `extensions.code` is `PERSISTED_QUERY_NOT_FOUND`.
- With `GRAPHQL_REQUIRE_PERSISTED=true`, a request without a hash answers
  `PERSISTED_QUERY_REQUIRED`. A hash that is not on the list, or that you
  disabled, answers `PERSISTED_QUERY_NOT_FOUND` even when the text comes with
  it. Only approved operations run.
- With `GRAPHQL_ALLOW_AUTO_REGISTER=true`, a client that sends the hash and the
  text together adds the query itself, up to `GRAPHQL_MAX_AUTO_REGISTERED` per
  tenant. Past that cap it answers `PERSISTED_QUERY_AUTO_REGISTER_LIMIT`. Keep
  auto register off in production.
- The same rules hold for subscriptions. Over the WebSocket, put the hash in
  the `extensions` of the `subscribe` payload, with the text or with an empty
  `query`.

<details>
<summary>Persisted query routes</summary>

Every persisted query route takes the sign-in token of a person with the
`admin` or `super_admin` role, the `TOKEN` of step 5. Other credentials are
refused:

- An [admin token](../how-to/admin-tokens.md) answers `403` with
  `This route needs a signed-in session.`
- An [API key](api-keys.md) answers `401` when it carries the `admin` or
  `super_admin` role, and `403` with `insufficient permissions` otherwise.

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/admin/graphql/persisted-queries` | List, with `search`, `limit` (default 50, at most 200) and `offset`. Answers `{"data", "total", "limit", "offset"}`. |
| `POST` | `/api/admin/graphql/persisted-queries` | Register `query`, with `operation_name` and `description`. Answers `201`. |
| `GET` | `/api/admin/graphql/persisted-queries/{hash}` | One query. |
| `DELETE` | `/api/admin/graphql/persisted-queries/{hash}` | Remove a query. Answers `204`. |
| `PATCH` | `/api/admin/graphql/persisted-queries/{hash}/toggle` | Turn a query on or off. Answers `{"query_hash", "enabled"}`. |

</details>

## Run flows

When [flows](flows.md) run beside GraphQL, the schema gains a `runFlow`
mutation and a `flows` query. Neither exists otherwise.

```graphql
mutation {
  runFlow(slug: "order-totals", input: { order: 7 }) { runId status headers body }
}
```

- `runFlow` starts a published flow of the caller's tenant whose HTTP trigger
  lists `graphql` in `protocols`. `input` is the trigger body. It answers the
  run id, the status, the headers and the body. The run id is empty when the
  flow's cache answered.
- `flows` lists the flows callable here: `slug`, `name`, `description`, `auth`
  and `inputSchema`.
- The flow's `auth` setting decides who may run it. `public` and `auth` flows
  answer, and `admin` flows do not.
- The flow's rate limit and cache count GraphQL callers apart from REST
  callers.
- `runFlow` does not need the editor role. A document that also selects a
  content mutation still does.
- Starting a flow over GraphQL needs the `flow-pro` capability in your
  license.

A refusal is a GraphQL error whose `extensions.code` is one of these:

| `extensions.code` | Message |
|---|---|
| `NOT_FOUND` | `flow not found` |
| `PAYMENT_REQUIRED` | `starting a flow over GraphQL needs the flow-pro capability` |
| `RATE_LIMITED` | `flow rate limit exceeded` |
| `LOOP_DETECTED` | `flow call depth exceeded` |
| `INVALID_INPUT` | `input must be an object`, followed by the type sent |
| `UNAVAILABLE` | `flow unavailable` |

The `graphql.query` node runs a query against the tenant's own schema from a
flow. It takes `query`, `variables` and `operation_name`, and outputs
`{ data, errors }`. It refuses mutations, so writes from a flow go through its
content node. When the schema cannot be read, as while the database is down,
the step fails with `the GraphQL schema is unavailable`. The flow can run
again later.

## Settings

Each setting can also be written in the configuration file under `graphql`,
such as `graphql.max_query_depth`.

| Variable | What it does | Default |
|----------|---------|---------|
| `GRAPHQL_INTROSPECTION` | `on`, `off` or `admin-only`. Another value means `admin-only`. | `admin-only` |
| `GRAPHQL_MAX_QUERY_DEPTH` | Deepest allowed nesting | `7` |
| `GRAPHQL_MAX_QUERY_COST` | Highest allowed query cost, where list fields cost more | `1000` |
| `GRAPHQL_QUERY_TIMEOUT` | Longest a query may run, such as `10s` | `30s` |
| `GRAPHQL_REQUIRE_PERSISTED` | Refuse every query that is not persisted | `false` |
| `GRAPHQL_ALLOW_AUTO_REGISTER` | Let clients register persisted queries themselves | `false` |
| `GRAPHQL_MAX_AUTO_REGISTERED` | Most self-registered queries per tenant | `1000` |
| `CORS_ORIGINS` | Origins a browser may open a subscription from, comma-separated | `http://localhost:5173` |

A query may select at most 500 fields, and a request body is at most 256 KiB.
If you set `LYEVE_PLUGINS` to choose which features start, include `graphql`.
See [Licensing and tiers](../concepts/licensing-and-tiers.md).

## Errors

Most errors arrive as `{"errors": [{"message": "..."}]}`.

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `max query depth 7 exceeded: 9` | The query nests too deeply. |
| `400` | `max query cost 1000 exceeded: 1450` | The query costs too much. |
| `403` | `mutation requires editor, admin, or super_admin role` | A viewer sent a mutation. |
| `415` | `Content-Type must be application/json` | The body is `multipart/form-data`. |
| `415` | `{"error": "unsupported media type, expected application/json or multipart/form-data"}` | The body has another type, such as `text/plain`. This one has its own shape. |

A query or mutation that fails on the content itself still answers `200`, with
an error whose `extensions.code` says why. The message never names a table, a
column or the database.

| `extensions.code` | Message | Cause |
|---|---|---|
| `INVALID_INPUT` | The rule's message, such as `The field title is required.` | A value breaks a validation rule of the content type. |
| `INVALID_INPUT` | `a value in the input was refused` | The database refused a value, such as a relation to an entry that does not exist. |
| `INVALID_INPUT` | `invalid id` | An `id` argument that is not a UUID. |
| `CONFLICT` | `the input conflicts with an existing entry` | A unique field already holds the value. |
| `NOT_FOUND` | `content type not found` | The content type has no table, as while it is being deleted. |
| `UNAVAILABLE` | `content is unavailable` | The database could not be reached. Try again. |
| `UNAVAILABLE` | `the entry was saved but could not be read back` | The write went through. Read the entry rather than sending the write again. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `max field count 500 exceeded: 612` | The query selects too many fields. |
| `400` | `introspection requires admin authentication` | Introspection by a non-admin in `admin-only` mode. |
| `400` | `introspection is disabled` | Introspection with `GRAPHQL_INTROSPECTION=off`. |
| `400` | `introspection is not available to a credential limited to content types` | Introspection with an API key limited to some content types. |
| `400` | `invalid request body`, `query is required` | The body does not parse, or has no query. |
| `401` | `{"code": "unauthorized", "error": "authentication required", "request_id": "..."}` | No token or API key. This one has its own shape. |
| `200` | code `PERSISTED_QUERY_REQUIRED` | A plain query while persisted queries are required. |
| `200` | code `PERSISTED_QUERY_NOT_FOUND`, message `persisted query resolution failed` | A hash alone that is unknown or disabled. With persisted queries required, also a hash sent with its text that is not on the list or is disabled. |
| `200` | code `PERSISTED_QUERY_HASH_MISMATCH` | A hash sent with a text it is not the hash of. |
| `200` | code `PERSISTED_QUERY_AUTO_REGISTER_LIMIT` | A client tried to register a query past `GRAPHQL_MAX_AUTO_REGISTERED`. |
| `404` | `The requested endpoint does not exist.` | The license does not include `graphql`, so the feature does not start. |
| `403` | `mutation requires the graphql:write scope` | An API key without write scope sent a mutation. |
| `404` | `persisted query not found` | A wrong hash on the admin routes. |
| `429` | `max connections reached for this tenant`, `max connections reached for this address` | A subscription socket past the caps in [Subscribe to changes](#subscribe-to-changes). |

</details>

## Related

- [Content API](../reference/api-endpoints.md#read-and-write-content): the REST
  version of these queries and mutations.
- [Data model](../concepts/data-model.md): the content types the schema is
  built from.
- [Client libraries](../sdk/index.md): `@lyeve-labs/client-graphql` wraps
  queries and subscriptions.
- [Flows](flows.md): the flows `runFlow` starts.
