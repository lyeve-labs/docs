---
title: gRPC API
description: "Read and write content types and content over gRPC from typed clients on your network, or over the matching JSON routes. Run flows a gRPC call starts."
sidebar:
  order: 32
covers:
  console: ["/admin/api-labs/grpc", "/admin/settings/grpc"]
  api: ["GET /api/admin/grpc/status", "GET /healthz", "POST /api/admin/grpc/invoke"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Requires** a license with the `grpc` feature. See [pricing](https://lyeve.com/pricing/).

The gRPC API serves your content types and entries to gRPC clients. It runs on
a port of its own, with the same data, tenants, roles and data residency rules
as the REST APIs. A second port answers health checks. It also offers every
method as a plain JSON route, which you can call with `curl`. The gRPC API adds
no features over REST. It carries the same calls over HTTP/2.

:::tip[Best for]
- **Services on your own network that call LyEve often.** HTTP/2 keeps one
  connection open and sends many calls over it at once.
- **Languages with gRPC tooling.** Call the services from a gRPC client that
  sends JSON messages, without writing an HTTP wrapper.
- **Platform health checks.** Probes speak the standard gRPC health protocol
  with no token.
- **Starting flows from a backend.** `FlowService.Run` calls a published flow.
:::

:::note[Use something else when]
- The caller is a browser, an admin tool or a one-off script. The REST
  [Content API](../reference/api-endpoints.md#read-and-write-content) and the
  [client libraries](../sdk/index.md) are simpler and need no license.
- A frontend wants exactly the fields it asks for, from several content types
  at once. Use the [GraphQL API](graphql-api.md).
:::

## In the console

Only a super admin sees this page. Open **Delivery > gRPC**:

- A badge at the top reads **Serving** when every service answers.
- **Listeners** gives the **gRPC** address, with a button to copy it. It also
  gives the **Health and REST** address, and whether **Reflection** is **On**
  or **Off**. Reflection lets a client list and describe every service.
- Under an address on loopback, the page says **Loopback only, so nothing
  outside this host can reach it.**
- **Services** lists each service with its **Health status**.
- **REST, without a gRPC client** lists the JSON routes.
- **Refresh** reads the status again.

![The Services table of the gRPC page, with ContentService, FlowService and SchemaService each reported as Serving.](images/grpc-api.png)

## How it works

The gRPC API opens two listeners:

| Listener | Variable | Default | Serves |
|---|---|---|---|
| gRPC | `GRPC_ADDR` | `127.0.0.1:3003` | `SchemaService`, `ContentService`, `FlowService`, gRPC health, and reflection when `APP_ENV` is `development` |
| Health and JSON | `GRPC_HEALTH_ADDR` | `127.0.0.1:3004` | `/healthz`, and every method as a JSON route under `/api/` |

Both are separate from the Admin API (`3001`) and the Content API (`3002`).
Both default to loopback, so nothing outside the container reaches them until
you change the address. The gRPC listener is plaintext HTTP/2. Put TLS in
front of it, as you do for the Content API. The
[Kubernetes deployment](../deploy/kubernetes.md#grpc-ports) shows the container
ports and Service entries.

## Try it

For the console steps, sign in to LyEve Console as a super admin. For the API
steps, keep a signed-in user's token in `TOKEN`.
[Sign in](../getting-started/quickstart.md#3-sign-in) in the quickstart shows
how to get one. The steps read the `post` content type the quickstart creates.

**1. Open both listeners.** You set this in the environment of the engine, not
in the console or the API. The engine image exposes ports 3003 and 3004. In
your Compose file, add these lines to the engine service, then restart it:

```yaml
    environment:
      GRPC_ADDR: 0.0.0.0:3003
      GRPC_HEALTH_ADDR: 0.0.0.0:3004
    ports:
      - "127.0.0.1:3003:3003"
      - "127.0.0.1:3004:3004"
```

`0.0.0.0` makes each listener accept connections from outside the container.
The `ports` lines publish both ports on your machine's loopback address only.

**2. Check health.**

<div class="paths">
<div data-path="console">

Open **Delivery > gRPC**. The badge reads **Serving**. **Listeners** gives
the two addresses, and **Services** lists each service as **Serving**.

</div>
<div data-path="api">

The health route needs no token:

```bash
curl http://localhost:3004/healthz
```

```json
{"services":{"":"SERVING","lyeve.core.v1.ContentService":"SERVING","lyeve.core.v1.SchemaService":"SERVING"},"status":"SERVING"}
```

`status` is the health of the whole listener. The empty key means the same.
To check `FlowService`, add `?service=lyeve.core.v1.FlowService`.

</div>
</div>

**3. List entries of a content type through the JSON route.**

<div class="paths">
<div data-path="console">

1. Open **Delivery > API labs**, then the **gRPC** tab.
2. In **Transcoded route**, choose `GET /api/content/{schema}`.
3. In **schema**, type `post`.
4. Choose **Run**.

**Response** shows the status `200`, the path `GET /api/content/post` and the
entries as JSON. The console runs the route inside the engine with your own
token.

![The gRPC tab of API labs with GET /api/content/{schema} chosen, post in the schema box, and a Response of 200 for GET /api/content/post listing entries as JSON.](images/grpc-api-labs.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3004/api/content/post \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the entries under `items`. Each entry carries its `id` and
every field of the content type:

```json
{"items": [{"id": "0a6563a8-ccc8-45f7-867e-0f0e1ab78079", "title": "Five ways to reuse a long article"}]}
```

</div>
</div>

**4. Call the gRPC listener itself.** Only a gRPC client does this. The
`grpcurl` tool reads the services through reflection, and reflection needs a
token. So pass one even for the health service:

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" \
  localhost:3003 grpc.health.v1.Health/Check
```

```json
{
  "status": "SERVING"
}
```

`grpcurl list` and `grpcurl describe` read every LyEve service. `grpcurl`
cannot call them, though. The services take JSON messages, and `grpcurl` sends
binary ones, so the call fails with `Internal`.

Call the services from a client that sends JSON messages, as
[Call the services](#call-the-services) describes. This Go program lists your
content types. It needs `google.golang.org/grpc` in your `go.mod`:

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"os"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	"google.golang.org/grpc/encoding"
	"google.golang.org/grpc/metadata"
)

type jsonCodec struct{}

func (jsonCodec) Marshal(v any) ([]byte, error)   { return json.Marshal(v) }
func (jsonCodec) Unmarshal(b []byte, v any) error { return json.Unmarshal(b, v) }
func (jsonCodec) Name() string                    { return "json" }

func main() {
	encoding.RegisterCodec(jsonCodec{})
	conn, err := grpc.NewClient("localhost:3003",
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	defer conn.Close()
	ctx := metadata.AppendToOutgoingContext(context.Background(),
		"authorization", "Bearer "+os.Getenv("TOKEN"))
	var out json.RawMessage
	err = conn.Invoke(ctx, "/lyeve.core.v1.SchemaService/ListSchemas",
		json.RawMessage(`{}`), &out, grpc.CallContentSubtype("json"))
	if err != nil {
		panic(err)
	}
	fmt.Println(string(out))
}
```

Run it with `TOKEN` set. It prints your content types under `schemas`, each
with its `name` and its `definition`:

```json
{"schemas": [{"name": "author", "definition": {"display_name": "Author", "fields": [{"name": "id", "field_type": "uid"}, {"name": "name", "field_type": "text"}]}}]}
```

Each field in `definition` also carries its settings, such as `required` and
`unique`. Without a token, the call fails with `Unauthenticated` and
`invalid token`.

## Call the services

| Service | Methods | Role |
|---------|---------|------|
| `lyeve.core.v1.SchemaService` | `ListSchemas`, `GetSchema` | `viewer`, `editor` or `admin` |
| `lyeve.core.v1.ContentService` | `List`, `Get` | `viewer`, `editor` or `admin` |
| `lyeve.core.v1.ContentService` | `Create`, `Update`, `Delete` | `editor` or `admin` |
| `lyeve.core.v1.FlowService` | `Run`, `List` | any signed-in user, and the flow's own `auth` setting |
| `grpc.health.v1.Health` | `Check`, `List`, `Watch` | none |
| `grpc.reflection.v1.ServerReflection` | | a token, and `APP_ENV` set to `development`. It lists and describes each service. |

A super admin may call every method. The services belong to the package
`lyeve.core.v1`. With reflection on, `grpcurl describe` prints each service
and message.

Messages travel as JSON, so you call the services without generated message
types. Use the `json` content subtype, which sends
`Content-Type: application/grpc+json`. In Go, pass
`grpc.CallContentSubtype("json")`.

These fields hold a JSON object: `definition`, `items`, `item`, `data`,
`filters`, `input` and `input_schema`. The `body` of a flow run holds any JSON
value. On the wire, each key is the field's own name. Its value is the JSON
itself, never an encoded string.

| Method | Request | Answer |
|---|---|---|
| `ContentService.List` | `schema`, `limit`, `offset`, `filters`, `locale`, `fields`, `populate`, `depth` | `items` |
| `ContentService.Get` | `schema`, `id`, `locale`, `fields`, `populate`, `depth` | `item` |
| `ContentService.Create` | `schema`, `data` | `item` |
| `ContentService.Update` | `schema`, `id`, `data` | `item` |
| `ContentService.Delete` | `schema`, `id` | empty |
| `SchemaService.ListSchemas` | none | `schemas`, each `name` and `definition` |
| `SchemaService.GetSchema` | `name` | `name` and `definition` |
| `FlowService.Run` | `slug`, `input` | `run_id`, `status`, `headers`, `body` |
| `FlowService.List` | none | `flows`, each `slug`, `name`, `description`, `auth` and `input_schema` |

`limit` is 50 when you leave it out, and a value over 500 reads as 500.
`offset` skips that many entries. `data` holds the entry's fields. A key the
content type has no field for is dropped.

On content types that use soft delete, `List` and `Get` leave deleted entries
out, and `Delete` soft-deletes.

A content type's `transports` block decides what gRPC serves:

| Case | Answer |
|---|---|
| The content type is `off` for gRPC | `NOT_FOUND`, the answer a missing content type gets. `ListSchemas` leaves it out. |
| It is served, but not in this direction (`r` refuses writes, `w` refuses reads) | `FAILED_PRECONDITION` |

See [Transports](../reference/api-endpoints.md#serve-a-content-type-over-some-transports-only).

### Choose fields and related entries

`List` and `Get` take the read options the Content API takes:

- `fields` keeps only the named fields of each entry. Each entry keeps `id`,
  `created_at`, `updated_at` and `resolved_locale` whatever you name. A
  belongs-to relation keeps its key field and its related entry together. A
  name the content type does not have, or one you may not read, answers
  `INVALID_ARGUMENT`.
- `populate` serves a relation as the entries it points at. A belongs-to or
  has-one relation becomes an entry or `null`. A has-many or many-to-many
  relation becomes a list, newest first. `author.company` reaches a relation
  of the related entry. `*` populates every relation at its level.
  `author{name}` keeps only `id` and the named fields of each related entry.
  A name that is not a relation is skipped.
- `depth` populates every relation, to that many levels, from 0 to 10.
- `filters`, on `List`, keeps the entries whose fields equal the values you
  give. A value written as text is read by its field's type:
  - `true` or `false`
  - a number
  - a UUID with its dashes
  - a date written `2006-01-02`
  - a time in RFC 3339

  A value its field cannot hold answers `INVALID_ARGUMENT`. So does a filter
  on a JSON field or on a relation. A field name the content type does not
  have is ignored, so check the spelling.

A related entry is what a read of its own content type gives you. It comes
from your tenant, it is not deleted, and that type's field rules apply. It is
a draft only when you may read drafts there. A has-one relation serves the
newest entry you may read.

Some relations are left out of the entry:

- A relation into a content type you may not read, or one gRPC does not read.
- A has-one or has-many relation whose linking field is hidden from you.
- A has-one or has-many relation with no key to read, even when `populate`
  names it.

A has-one or has-many relation reads its key from the other content type, by
the rule in [Relations](../concepts/data-model.md#relations):

- the one `belongs_to` there that points back,
- or, when two point back, the one `relation_fk_name` names,
- or else a field there named after this content type with `_id`.

A read has three bounds. Past any of them it answers `INVALID_ARGUMENT`:

- 5000 related entries, counting an entry once under each entry it is served
  under.
- 32 MiB of related entries.
- 1000 database queries.

Say your `post` content type has a belongs-to relation `author` and a
relation `tags`. This request to `List` keeps two fields of each post. It
serves each author's name and each post's tags:

```json
{
  "schema": "post",
  "fields": ["title", "author"],
  "populate": ["author{name}", "tags"]
}
```

Send it from a JSON client as in [Try it](#try-it), to
`/lyeve.core.v1.ContentService/List`.

## Authenticate

Send a signed-in user's session token. On gRPC it goes in the `authorization`
metadata. On the JSON routes it goes in the `Authorization` header. API keys
are not accepted here. Neither is a sign-in that still waits for its second
factor. Only the health service and `/healthz` answer without a token.

The token's `tenant_id` claim decides the tenant, never a header the client
sends. See [Tenants](tenants.md).

Every gRPC call to a `lyeve.core.v1` service is rate limited, authenticated,
scoped to its tenant and checked for data residency before it runs. The JSON routes are authenticated
and scoped to the tenant the same way. Their writes and flow runs are checked
for data residency. The rate limit does not apply to them.

## Use the JSON routes

The health and JSON listener offers the same calls for clients without gRPC:

<details>
<summary>JSON routes on GRPC_HEALTH_ADDR</summary>

| Method | Path | Same as |
|--------|------|---------|
| `GET` | `/healthz` | Health summary. `?service=<name>` checks one service. No token needed. |
| `GET` | `/api/schemas` | `SchemaService.ListSchemas` |
| `GET` | `/api/schemas/{name}` | `SchemaService.GetSchema` |
| `GET` | `/api/content/{schema}` | `ContentService.List`. Takes `limit`, `offset`, `locale`, `filters[<field>]`, `fields`, `populate` and `depth`. |
| `GET` | `/api/content/{schema}/{id}` | `ContentService.Get`. Takes `locale`, `fields`, `populate` and `depth`. |
| `POST` | `/api/content/{schema}` | `ContentService.Create`. Answers `201`. |
| `PUT` | `/api/content/{schema}/{id}` | `ContentService.Update` |
| `DELETE` | `/api/content/{schema}/{id}` | `ContentService.Delete`. Answers `{"deleted": "<id>"}`. |
| `GET` | `/api/flows` | `FlowService.List` |
| `POST` | `/api/flows/{slug}` | `FlowService.Run`. The body is the input. |

`GET /` redirects to `/healthz`.

</details>

On these routes the whole body is the entry. The Content API on `3002` takes
`{"data": {...}}` instead. Do not send that envelope here. `data` is not a
field of your content type, so it is dropped, and the write carries no fields.

```bash
curl -X POST http://localhost:3004/api/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "From gRPC JSON", "body": "<p>Sent to the JSON route.</p>"}'
```

The answer is `201` with the new entry under `item`:

```json
{"item": {"id": "72865d9b-07a9-450b-9899-14bcc119e635", "title": "From gRPC JSON", "body": "<p>Sent to the JSON route.</p>"}}
```

The entry also carries the content type's other fields. A body is at most
1 MB. A body that is not JSON answers `400` with
`{"error": "invalid JSON body"}`.

The read options go in the query string. `fields` and `populate` are comma
lists. A comma inside a projection's braces stays in its path, so
`author{id,name}` is one path. Encode the braces as `%7B` and `%7D`, and the
filter brackets as `%5B` and `%5D`:

```bash
curl "http://localhost:3004/api/content/post?fields=title,author&populate=author%7Bid,name%7D&filters%5Bfeatured%5D=true" \
  -H "Authorization: Bearer $TOKEN"
```

A malformed parameter answers `400` with
`{"error": "invalid query parameter: <name>"}`. These are malformed:

- a `filters` key without its closing bracket
- two values for one filter
- an empty name in `fields`
- a brace in `populate` left open, or closed without opening
- a `limit`, `offset` or `depth` that is not a whole number

## Run flows

[Flows](flows.md) can be started over gRPC. `FlowService.Run` starts a
published flow of the caller's tenant. The flow's HTTP trigger must list
`grpc` in `protocols`. The request's `input` becomes the trigger body:

```json
{"slug": "order-totals", "input": {"order": 7}}
```

Send it from a JSON client as in [Try it](#try-it), to
`/lyeve.core.v1.FlowService/Run`. The same run is
`POST /api/flows/order-totals` on the JSON listener, with the input as the
body. The answer, for a flow whose `response` node returns the order and the
protocol:

```json
{"run_id":"f01bd56e-8327-4335-b20e-5f47b9602a7d","status":200,"headers":{},"body":{"order":7,"protocol":"grpc"}}
```

- `run_id` is the run's id. It is empty when the flow's cache answered.
- `status` is the status the flow set, or `200`.
- `headers` holds the headers the flow set, with its rate limit and cache
  headers.
- `body` is what the flow answered.

To run it in the console:

1. Open **Delivery > API labs**, then the **gRPC** tab.
2. In **Transcoded route**, choose `POST /api/flows/{slug}`.
3. Type the flow's slug in **slug** and the input in **Body**.
4. Choose **Run**. The console asks **Run this call?**
5. Choose **Run it**.

**Response** shows the same answer.

The flow's `auth` setting decides who may run it. `public` and `auth` flows
answer. `admin` flows answer `NOT_FOUND`. The flow's rate limit and cache count
gRPC callers apart from REST and GraphQL callers.

| Code | Meaning |
|---|---|
| `NOT_FOUND` | No published flow has that slug for this protocol and caller. |
| `PERMISSION_DENIED` | The license does not carry `flow-pro`, which starting a flow over gRPC needs. |
| `RESOURCE_EXHAUSTED` | The flow's rate limit refused the call. |
| `ABORTED` | The call would nest flows too deep. The JSON routes answer `508`. |
| `UNAVAILABLE` | The flow could not run. |
| `UNIMPLEMENTED` | Flows are not available on this instance. The JSON routes answer `501`. |

## Admin routes

Both routes need a super admin and live on the Admin API. The console's
**Delivery > gRPC** page reads the status route. **API labs** runs routes
through the invoke route.

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/admin/grpc/status` | The listeners, their services, what health reports and the JSON routes. |
| `POST` | `/api/admin/grpc/invoke` | Run one JSON route inside the engine with your own token and return its answer. |

```bash
curl -X POST http://localhost:3001/api/admin/grpc/invoke \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"route": "GET /api/content/{schema}", "params": {"schema": "post"}}'
```

`route` is one of the JSON routes, written as in the status route's
`transcoded_routes`. `params` fills its `{name}` parts. `body` is sent on a
write. The answer:

```json
{"route":"GET /api/content/{schema}","method":"GET","path":"/api/content/post","status":200,"duration_ms":0,"body":"{\"items\":[...]}\n","headers":{"content-type":"application/json"}}
```

`status`, `headers` and `body` are what the JSON route answered. `body` is the
route's answer as text. `duration_ms` is how long the call took. A route that
is not in the list answers `400` with
`that is not a route this plugin transcodes`.

## Settings

| Variable | What it does | Default |
|----------|---------|---------|
| `GRPC_ADDR` | Address of the gRPC listener | `127.0.0.1:3003` |
| `GRPC_HEALTH_ADDR` | Address of the health and JSON listener | `127.0.0.1:3004` |
| `GRPC_RATE_LIMIT` | Calls a second per gRPC method, shared by every caller. Only a positive number is taken, so the limit cannot be turned off. | `100` |
| `GRPC_RATE_BURST` | Burst per gRPC method | `200` |
| `JWT_SECRET`, `JWT_SECRETS` | The secrets tokens are checked against. Without one, every call except health is refused. | none |
| `APP_ENV` | Set to `development`, the gRPC listener serves reflection. Nothing else here changes. | `production` |
| `INSTANCE_REGION` | With [data residency](data-residency.md), writes from a tenant assigned to another region are refused. | empty, so off |

A gRPC request is at most 4 MiB. A larger one is refused with
`RESOURCE_EXHAUSTED` before it is read. A response is at most 32 MiB. Calls in
flight get up to 10 seconds to finish on shutdown.

If you set `LYEVE_PLUGINS` to choose which features start, include `grpc`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

:::caution
If `GRPC_ADDR` or `GRPC_HEALTH_ADDR` is already in use, the gRPC feature does
not start. Its admin routes answer `404`, and the startup log names the
address. The rest of the instance runs.
:::

## Errors

On the JSON routes, gRPC codes map to HTTP statuses. A `4xx` answer carries
the gRPC message in `error`, such as
`{"error": "rpc error: code = InvalidArgument desc = List: depth must be from 0 to 10"}`.
A `5xx` answer carries only the status text, except the `508` for
`ABORTED`.

| gRPC code | HTTP | Cause |
|-----------|------|-------|
| `UNAUTHENTICATED` | `401` | No token, a token that does not verify, or no JWT secret configured. |
| `PERMISSION_DENIED` | `403` | The caller's role does not allow it, or `FlowService` without `flow-pro`. |
| `PERMISSION_DENIED` | `402` | The license does not carry `grpc`. The gRPC message and the JSON `error` say `the license does not carry the grpc plugin`. |
| `INVALID_ARGUMENT` | `400` | A malformed request. |
| `NOT_FOUND` | `404` | No such content type or entry. |
| `ALREADY_EXISTS` | `409` | A conflicting entry. |
| `RESOURCE_EXHAUSTED` | `429` | `rate limit exceeded`. Slow down or raise `GRPC_RATE_LIMIT`. |
| `FAILED_PRECONDITION` | `421` | A write from a tenant that belongs in another region. The JSON answer is `{"error": "write routed to wrong region", "target_region": "<slug>"}`. |
| `FAILED_PRECONDITION` | `400` | A content type served over gRPC in the other direction only. The JSON answer's `error` says the content type is read-only or write-only over gRPC. |
| `ABORTED` | `508` | A flow would nest too deep. The JSON answer is `{"error": "flow call depth exceeded"}`. |
| `DEADLINE_EXCEEDED` | `504` | The call ran out of time. |
| `UNAVAILABLE` | `503` | The tenant's region could not be read, or the database did not answer or refused the write. A write that leaves out a required field, or sends a value its field cannot hold, gets this answer. |

## Related

- [GraphQL API](graphql-api.md): the same content for frontends that pick
  their fields.
- [API endpoints](../reference/api-endpoints.md): the REST routes and the
  transports block.
- [Validate tokens with JWKS](../integrations/validate-tokens-jwks.md): check
  LyEve tokens in your own services.
- [Flows](flows.md): the flows `FlowService.Run` starts.
