---
title: Developer guide
description: "Pick a credential, write and read an entry with curl or the TypeScript client, serve content publicly, retry safely and find every route."
sidebar:
  order: 1
verified:
  engine: v0.70.1
  console: v0.36.0
covers:
  api: ["GET /api/admin/openapi/public.json", "GET /api/v1/content/{schema}", "GET /api/v1/content/{schema}/{id}", "GET /api/v1/delivery/{schema}", "POST /api/admin/schemas", "POST /api/v1/auth/token", "POST /api/v1/content/{schema}", "POST /api/v1/graphql"]
---

This guide is for developers who call LyEve from their own code: a website, a mobile app, a
backend job or another service. The APIs take and return JSON over HTTP, so any language works.
The guide takes one content type from a first write to a public read. Each section links the
page that covers its job in full.

LyEve serves two APIs:

- The **Admin API** listens on port 3001 under `/api/admin/`. It manages content types, users
  and settings.
- The **Content API** listens on port 3002 under `/api/v1/`. It reads and writes entries.

Behind a proxy that routes both paths, the two APIs share one address. An **entry** is one piece
of content, such as one blog post. The examples call a local install on the default ports.

## Pick a credential

Every call except public delivery sends a credential. Pick it by who is calling.

| Caller | Credential | Send it as | Get it from |
|---|---|---|---|
| Code acting as a person | Session token | `Authorization: Bearer <token>` | `POST /api/v1/auth/token` with an email and password. It works on both APIs |
| A site, app or service | API key | `X-API-Key: ly_...` | **Access** > **API keys**, for a super admin. See [API keys](../../features/api-keys.md) |
| A script or CI job on the Admin API | Admin token | `Authorization: Bearer lyat_...` | **Access** > **Admin tokens**, for an admin. See [Admin tokens](../../how-to/admin-tokens.md) |

A credential acts in one tenant and reaches only what its role allows. The Content API refuses
an admin token with `401` and `Admin tokens are accepted on the admin API only.`
[API access and credentials](../../console/api-access-and-credentials.md) describes the console
screens for all three.

### Get a session token

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API access**. Every signed-in role can open it.
2. Under **Get an API token**, enter the account's **Email** and **Password**.
3. Choose **Generate token**.

The token appears under **Bearer token**, masked. **Copy the token** copies it.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "password": "<your password>"}'
```

The answer is `200` (token shortened):

```json
{"expires_in": 900, "token": "eyJhbGciOiJFZERTQSIsImtp..."}
```

Keep the token in `TOKEN`. `expires_in` counts the seconds it stays valid, 15 minutes by default.

</div>
</div>

The route allows five failed attempts per address in 15 minutes. Its answers say
so in `RateLimit-Policy: 5;w=900`. Sign in once and reuse the token until it expires.

## Write and read an entry

The examples use a content type named `field_note`. It has a required text field `title` and a
text field `body`. Create it first.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**.
2. Enter `Field note` in **Display name** and `field_note` in **Machine name**.
3. Choose **Add field**. Type `title`, keep the type `text` and tick the box under **Req**.
4. Choose **Add field** again and type `body`. Keep the type `text`.
5. Choose **Save**.

The console shows **Saved Field note**, and the type appears in the **Content types** list.

</div>
<div data-path="api">

You need an admin's token in `TOKEN`.

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "field_note", "display_name": "Field note",
       "fields": [{"name": "title", "field_type": "text", "required": true},
                  {"name": "body", "field_type": "text"}]}'
```

The answer is `200` with the stored definition, including the `id` field the engine adds.

</div>
</div>

### With curl

Write an entry. The field values go under `data`:

```bash
curl -X POST http://localhost:3002/api/v1/content/field_note \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Heron at the north pond", "body": "Two adults, one juvenile."}}'
```

The answer is `201` with the new entry (ids shortened):

```json
{"id": "620c1255-...", "data": {"body": "Two adults, one juvenile.", "id": "620c1255-...", "title": "Heron at the north pond"}, "created_at": "2026-12-21T23:12:58.748646Z", "updated_at": "2026-12-21T23:12:58.748646Z"}
```

Read it back by its `id` with `GET /api/v1/content/field_note/<id>`. The answer is `200` with
the same entry. `GET /api/v1/content/field_note` lists every entry as a JSON array. Without a
credential, both answer `401` with `authentication required`.

A site that only reads sends an API key instead. Create one as
[API keys](../../features/api-keys.md#try-it) shows, with the `viewer` role and the scope
`content.field_note:read`. Give `viewer` an access rule that lets it read `field_note` too. The
key then reads the list with `-H "X-API-Key: $KEY"`. A write with it answers `403` with
`insufficient scope`.

### With the TypeScript client

The client packages are for TypeScript and JavaScript. From any other language, call the routes
as above.

1. Install the core package and the REST functions:

   ```bash
   pnpm add @lyeve-labs/client @lyeve-labs/client-rest
   ```

2. Save this as `notes.mts`:

   ```ts
   import { createClient } from "@lyeve-labs/client";
   import { createContent, getContent } from "@lyeve-labs/client-rest";

   const base = process.env.LYEVE_URL ?? "http://localhost:3002";
   const lyeveFetch: typeof fetch = (input, init) =>
     fetch(typeof input === "string" ? base + input : input, init);

   const client = createClient(lyeveFetch, { Authorization: `Bearer ${process.env.TOKEN}` });

   const note = await createContent("field_note", { title: "Kingfisher on the weir" }, client);
   const back = await getContent("field_note", note.id, client);

   console.log(note.id);
   console.log(back.data.title);
   ```

   The functions call paths only, so `lyeveFetch` adds the Content API's address to each one.
   `createContent` wraps the fields in `data` for you.

3. Run it with your token:

   ```bash
   TOKEN=<your-token> node notes.mts
   ```

   It prints the new entry's id and then `Kingfisher on the weir`.

[TypeScript SDK](../../sdk/index.md) lists every package and how errors are thrown.

## Serve published content publicly

The delivery routes serve a content type's published entries to anyone, with no credential. A
CDN and the browser may keep each answer. Mark the type first.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **Field note** in the **Content types** list.
2. Under **Table settings** > **Public delivery**, tick **Serve on public delivery**.
3. Choose **Save**.

The console shows **Saved Field note**. A type without **Draft and publish** shows a warning,
because public delivery then serves every entry.

</div>
<div data-path="api">

Send the whole definition back with `"public_delivery": true`. The definition you send replaces
the stored one, so keep every field in it.

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "field_note", "display_name": "Field note", "public_delivery": true,
       "fields": [{"name": "title", "field_type": "text", "required": true},
                  {"name": "body", "field_type": "text"}]}'
```

The answer is `200`, and the stored definition carries `"public_delivery": true`.

</div>
</div>

Then read it with no credential at all:

```bash
curl -i "http://localhost:3002/api/v1/delivery/field_note?limit=5"
```

The answer is `200` with a JSON array of entries. Its headers let a shared cache keep it:

```text
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=60, stale-if-error=600
Etag: "5c85c384b579..."
```

A browser on any site may fetch it, because the answer carries `Access-Control-Allow-Origin: *`.
A request that sends a token or a key answers `400` with
`the delivery routes take no credential, so send the request without one`.
[Public content delivery](../../features/content-delivery.md) covers filters, private fields and
putting a CDN in front.

## Query GraphQL and call gRPC

Both carry the same content as the REST routes. Each needs a license that names it.

**GraphQL** needs the `graphql` feature. Ask for exactly the fields you want:

```bash
curl -X POST http://localhost:3002/api/v1/graphql \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ field_note(limit: 5) { id title } }"}'
```

The answer is `200` with `{"data": {"field_note": [...]}}`, one object per entry. An API key also
needs the `graphql:read` scope, or the call answers `403` with `insufficient scope`. See the
[GraphQL API](../../features/graphql-api.md).

**gRPC** needs the `grpc` feature. It runs on a listener of its own, and a second listener
serves every method as a plain JSON route. That one listens on port 3004 on the engine's own
host by default:

```bash
curl "http://localhost:3004/api/content/field_note?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the entries under `items`. These routes take a session token only. An
API key answers `401`. See the [gRPC API](../../features/grpc-api.md).

## Retry a write without creating it twice

A client that times out cannot tell whether its write ran. Send an `Idempotency-Key` header with
a value you pick for that one operation, such as a UUID. Then send the same request again.

```bash
curl -i -X POST http://localhost:3002/api/v1/content/field_note \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: field-note-otter-001" \
  -d '{"data": {"title": "Otter tracks by the ford"}}'
```

| Send | Answer |
|---|---|
| The first time | `201` with `Idempotency-Replayed: false` and the new entry |
| The same request again | The same `201` and the same entry `id`, with `Idempotency-Replayed: true`. Nothing runs |
| The same key with another body | `422` with `idempotency key reused with different request parameters` |

The engine honors the key on a `POST` from a signed-in caller and keeps the answer for 24 hours.
[Idempotent requests](../../features/idempotent-requests.md) lists every case.

## When a call answers 429

A limit that refuses a request answers `429`. `Retry-After` gives the seconds to wait. This
answer came from a limit of two requests a second:

```text
HTTP/1.1 429 Too Many Requests
Ratelimit-Limit: 2
Ratelimit-Policy: 2;w=2
Ratelimit-Remaining: 0
Ratelimit-Reset: 1797894908
Retry-After: 1

{"error":"rate limit exceeded","limit":2,"remaining":0,"reset_at":"2026-12-21T23:15:08Z"}
```

An API key that has spent its own hourly, daily or monthly allowance answers differently. It
sends `X-RateLimit-Exceeded: true` and a body such as
`{"error":"hourly request limit (1) exceeded","window":"hourly"}`. Its `Retry-After` runs to the
end of that window, which can be most of an hour.

To back off, wait at least `Retry-After` before you send again. `createRetryFetch` from
`@lyeve-labs/client` 0.9.0 or later does that for you:

```ts
import { createClient, createRetryFetch } from "@lyeve-labs/client";
import { listContent } from "@lyeve-labs/client-rest";

const base = process.env.LYEVE_URL ?? "http://localhost:3002";
const retrying = createRetryFetch(fetch, {
  onRetry: (attempt, err, delay) => console.log(`retry ${attempt} in ${delay} ms`),
});
const lyeveFetch: typeof fetch = (input, init) =>
  retrying(typeof input === "string" ? base + input : input, init);

const client = createClient(lyeveFetch, { Authorization: `Bearer ${process.env.TOKEN}` });
const notes = await listContent("field_note", client);
```

Under the same limit, four calls to `listContent` in a row printed `retry 1 in 1000 ms` before
the third and the fourth. All four returned the entries. The wrapper retries a `429` for any
method. After a `5xx` or a dropped connection, it retries a `POST` or `PATCH` only when it
carries an `Idempotency-Key`. A `Retry-After` that runs past the client's 15-second timeout is
not waited out, so the `429` reaches your code. [Rate limiting](../../features/rate-limiting.md) and
[API key request limits](../../features/api-key-request-limits.md) set the limits.

## Browse every route

Each instance describes the routes it runs right now as OpenAPI 3.1 documents.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API reference**. An admin or a super admin can open it.
2. Type in **Search endpoints** to narrow the list, such as `content/{schema}`.
3. Choose a row to see its parameters and responses.
4. Open **Try it**, replace each `{name}` in **Path** with a real value and choose **Send**.

The status and the answer appear under **Send**. The request goes out as you. A delivery
route therefore answers `400` here, because it takes no credential. **Public API** and
**Admin API** switch between the two documents, and only a super admin sees the second.
**OpenAPI spec** downloads the document shown.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/openapi/public.json \
  -H "Authorization: Bearer $TOKEN" > public.json
```

The answer is `200` with an OpenAPI `3.1.0` document. It covers the Content API and every route
outside `/api/admin`, and it takes the `admin` or `super_admin` role.
`/api/admin/openapi/admin.json` covers the Admin API and takes `super_admin`.

</div>
</div>

[API reference and API labs](../../console/api-reference-and-labs.md) describes every control on
both screens. [API endpoints](../../reference/api-endpoints.md) groups the routes by job.

## Connect a frontend

[Read your content from Astro, Next.js or SvelteKit](connect-a-frontend.md) puts these steps
into a site. It keeps the API key on the server, refreshes the site on publish and fetches from
the browser.

## Common jobs

Search needs a license that names the `search` feature. Every other row works on every install.

| I need to... | Read |
|---|---|
| Sign in from code and keep the session alive | [Authenticate](../../reference/api-endpoints.md#authenticate) |
| Give a site or service a credential of its own | [API keys](../../features/api-keys.md) |
| Script the Admin API from CI | [Admin tokens](../../how-to/admin-tokens.md) |
| Check a LyEve token inside my own service | [Validate tokens with JWKS](../../integrations/validate-tokens-jwks.md) |
| Page through entries, filter them, include related ones | [Query parameters](../../reference/api-endpoints.md#query-parameters) and [the data model](../../concepts/data-model.md) |
| Publish, unpublish or roll back to an earlier revision | [Content lifecycle](../../features/content-lifecycle.md) for the API, [Drafts and publishing](../user/drafts-and-publishing.md) for the console |
| Turn content history on, set its retention or read who changed what | [Content history](../../features/content-history.md) |
| Shape an endpoint the way my frontend wants it | [Build a custom API with flows](../../how-to/build-a-custom-api-with-flows.md) |
| Serve each reader in their language | [Localization](../../features/localization.md) |
| Add full-text search to my site | [Search](../../features/search.md) (`search`) |
| Keep the content model in my repository | [Schema and flows as code](../../how-to/schema-and-flows-as-code.md) |
| Find out why a call failed | [Troubleshooting](troubleshooting.md) |

## Hear about changes

The **Needs** column names the license feature each choice requires. **Free** means it runs on
every install with no license. A **flow** is a set of connected steps the engine runs when
something starts it, such as an entry being created. A **tenant** is one customer, brand or
environment with its own content and users. A single-tenant install has one default tenant.

| If you want to | Use | Needs |
|---|---|---|
| Run steps of your own when an entry changes, with no server to deploy | A [flow](../../features/flows.md) with an event trigger | Free up to twenty flows per tenant |
| Have another system called with a signed request when content changes | [Webhooks](../../features/webhooks.md) | Free up to 25 per tenant. More, and retry policies of your own, need `webhook-pro` |
| Push changes to browsers and apps that stay connected | [Realtime](../../features/realtime.md) | `realtime` |
| Feed every change into NATS, Kafka or RabbitMQ | [Message broker events](../../features/message-broker-events.md) | `messagebroker` |
| Send a window of past changes again | [Event replay](../../features/event-replay.md) | `events` |

## Related

- [Quickstart](../../getting-started/quickstart.md): start an engine and create the first
  administrator.
- [Your first content type](../../getting-started/first-content-type.md): model a post and its
  author, then publish it.
- [Core concepts](../../concepts/index.md): content types, publishing, roles, credentials,
  tenants and licenses.
- [API endpoints](../../reference/api-endpoints.md): every route on both APIs.
- [Configuration](../../reference/configuration.md): every setting, if you also run the instance.
- [Operator guide](../operator/index.md): deploying what you build against.
