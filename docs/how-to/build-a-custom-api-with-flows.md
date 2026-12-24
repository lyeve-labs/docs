---
title: Build a custom API with flows
description: "Join three content types into one GET endpoint with a flow. Then test it, cache it, rate limit it, call it with an API key and copy it."
sidebar:
  order: 10
covers:
  console: ["/admin/flows"]
  api:
    - "GET /api/admin/flows/{id}"
    - "GET /api/admin/flows/{id}/export"
    - "GET /api/v1/flows/{slug}"
    - "POST /api/admin/api-keys"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/flows/import"
    - "POST /api/admin/flows/{id}/publish"
    - "POST /api/admin/flows/{id}/test"
    - "POST /api/admin/permissions"
    - "POST /api/admin/schemas"
    - "POST /api/admin/users"
    - "POST /api/v1/content/{schema}"
    - "PUT /api/admin/flows/{id}"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. A custom path, other protocols and the outbound nodes require a license with the `flow-pro` feature. See [pricing](https://lyeve.com/pricing/).

Your frontend wants every open order with its customer and its shipments in
one call. This guide builds that endpoint as a [flow](../features/flows.md).
A flow is a set of connected steps that the engine runs when something starts
it, here a request to `GET /api/v1/flows/orders-with-customer`.

The flow reads three content types and joins them. You test it on real entries
before it goes live. Then you cache its answer, rate limit it, call it with an
API key and export it as a file. Everything here runs on the free tier. Every
step works in LyEve Console or with the API.

## Before you start

- A running instance. The [quickstart](../getting-started/quickstart.md) starts
  one and creates the first administrator.
- For the console steps, the console signed in as that administrator.
- For the API steps, `curl`, `jq` and an admin token in `TOKEN`.
  [Sign in](../getting-started/quickstart.md#3-sign-in) shows how to get one.
- Admin calls go to the Admin API on port `3001`. The finished endpoint is
  served by the Content API on port `3002`. See
  [the two APIs](../concepts/index.md#the-two-apis).

## 1. Create the three content types

An order belongs to a customer, and a shipment belongs to an order.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**. Enter `Customer` in
   **Display name** and `customers` in **Machine name**.
2. Choose **Add field**, name it `name`, keep the type `text` and tick **Req**.
   Choose **Add field** again, name it `email` and pick the type `email`.
   Choose **Save**.
3. Choose **New content type** for `Order`, machine name `orders`. Choose
   **Add relation** and name the field `customer`. Under **Relation**, keep
   **Belongs to one**, pick **Customer** in **Target content type** and tick **Req**.
4. Add a `text` field named `state` and tick **Idx**, then a `number` field
   named `total`. Choose **Save**.
5. Choose **New content type** for `Shipment`, machine name `shipments`. Add a
   relation named `order` that belongs to one **Order**, with **Req** ticked.
   Then add two `text` fields, `carrier` and `tracking_number`. Choose **Save**.

The schema builder has no switch for a unique field, so `email` is not unique
on this path. Nothing below depends on it.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "customers", "display_name": "Customer", "fields": [
        {"name": "name", "field_type": "text", "required": true},
        {"name": "email", "field_type": "email", "unique": true}]}'

curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "orders", "display_name": "Order", "fields": [
        {"name": "customer", "field_type": "relation", "relation_to": "customers", "relation_type": "belongs_to", "required": true},
        {"name": "state", "field_type": "text", "indexed": true},
        {"name": "total", "field_type": "number"}]}'

curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "shipments", "display_name": "Shipment", "fields": [
        {"name": "order", "field_type": "relation", "relation_to": "orders", "relation_type": "belongs_to", "required": true},
        {"name": "carrier", "field_type": "text"},
        {"name": "tracking_number", "field_type": "text"}]}'
```

Each call answers `200` with the content type as stored. The stored `orders`
type lists a `customer_id` field that the engine added for the relation.

</div>
</div>

The `customer` relation gives every order a `customer_id` field, and `order`
gives every shipment an `order_id` field. The flow reads those two fields.
[Data model](../concepts/data-model.md#relations) explains relations.

## 2. Add a customer, an order and a shipment

The test run in step 5 needs entries to return.

<div class="paths">
<div data-path="console">

1. Open **Content**, pick **Customer** and choose **New entry**. Enter
   `Ada Lovelace` in **Name** and `ada@example.com` in **Email**, then choose
   **Create**.
2. Pick **Order** and choose **New entry**. In **Customer**, type `Ada` and
   pick the customer. Enter `open` in **State** and `42` in **Total**, then
   choose **Create**.
3. Pick **Shipment** and choose **New entry**. Open **Order** and pick the
   order. An order has no name field, so the picker lists it by its state,
   `open`. Enter `DHL` in **Carrier** and `JD0001` in **Tracking number**,
   then choose **Create**.

</div>
<div data-path="api">

```bash
CUSTOMER_ID=$(curl -s -X POST http://localhost:3002/api/v1/content/customers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"name": "Ada Lovelace", "email": "ada@example.com"}}' | jq -r .id)

ORDER_ID=$(curl -s -X POST http://localhost:3002/api/v1/content/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"customer_id": "'"$CUSTOMER_ID"'", "state": "open", "total": 42}}' | jq -r .id)

curl -X POST http://localhost:3002/api/v1/content/shipments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"order_id": "'"$ORDER_ID"'", "carrier": "DHL", "tracking_number": "JD0001"}}'
```

The first two calls keep the new ids in `CUSTOMER_ID` and `ORDER_ID`. The last
call answers `201` with the shipment, its `order_id` set to the order:

```json
{"id":"412399d0-1e05-4974-927a-7ad7f69e9015","data":{"carrier":"DHL","id":"412399d0-1e05-4974-927a-7ad7f69e9015","order_id":"e9891d4a-916c-4b13-9920-c31257915d1a","tracking_number":"JD0001"},"created_at":"2026-12-18T05:08:40.930003Z","updated_at":"2026-12-18T05:08:40.930003Z"}
```

</div>
</div>

## 3. Create the account that publishes the flow

A published flow reads content as the account that published it. A test run
reads as the account that runs it. The first administrator is a super admin,
and no access rule limits a super admin.

To hold the flow to the access rules, publish it from a second account with the
`admin` role. An admin reads and writes every content type until a rule names
`admin` on that type. The three rules below let this account only read the
three content types the flow uses. A free install allows three accounts with
the `admin` or super admin role, the first administrator included.

<div class="paths">
<div data-path="console">

1. Open **Access > Users** and choose **New user**. Enter
   `flows@example.com` in **Email**. In **Password**, enter at least 12
   characters with upper case, lower case and a digit.
2. Under **Roles**, untick **Viewer** and tick **Admin**. If the instance has
   several tenants, pick yours in **Tenant**. Choose **Create**.
3. Open **Access > Permissions**. In the **admin** row, choose the **+**
   button, named **Add a content type rule for admin**.
4. Pick `customers` in **Resource**, tick **Read** and choose **Create**.
   Do the same for `orders` and `shipments`.
5. Sign out, and sign in again as `flows@example.com`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "flows@example.com", "password": "Flows-Publisher-2026", "roles": ["admin"]}'

for type in customers orders shipments; do
  curl -X POST http://localhost:3001/api/admin/permissions \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"role": "admin", "schema_name": "'"$type"'", "actions": ["read"]}'
done
```

The user call answers `201` and each rule `200`. Sign in as the new account.
This keeps the `token` field of its answer in `TOKEN` for the rest of the
guide:

```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "flows@example.com", "password": "Flows-Publisher-2026"}' | jq -r .token)
```

</div>
</div>

[Access rules](../features/access-rules.md) explains how rules combine.

## 4. Create the flow

A flow starts at its trigger, and each step after it is a node. This flow has
an HTTP trigger, which starts it when a request reaches its URL, and four
nodes:

| Node | Type | What it does |
|---|---|---|
| `orders` | `content.query` | Lists orders whose `state` is `?state=` from the URL, or `open`. `populate` embeds each order's customer. |
| `shipments` | `content.query` | Lists the shipments of every loaded order in one query. A list in `filters` matches any of its values, and `map(input, .id)` is the list of order ids. |
| `join` | `data.join` | Attaches each order's shipments to it as `shipments`. `how: left` keeps orders that have none yet. |
| `respond` | `response` | Answers the caller with the joined list. |

An edge connects two nodes. A node reads only what reaches it through an
edge, so the edge from `orders` to `shipments` is what lets `shipments` read
the orders as its `input`.

Save the definition as `orders-with-customer.json`:

```json
{
  "version": 1,
  "name": "Orders with customer and shipments",
  "slug": "orders-with-customer",
  "trigger": { "type": "trigger.http", "config": { "method": "GET", "auth": "auth" } },
  "nodes": [
    { "id": "orders", "type": "content.query", "position": { "x": 120, "y": 200 },
      "config": { "schema": "orders", "filters": { "state": "{{ trigger.query.state ?? \"open\" }}" },
                  "populate": ["customer"], "limit": 100, "sort": "-created_at" } },
    { "id": "shipments", "type": "content.query", "position": { "x": 420, "y": 420 },
      "config": { "schema": "shipments", "filters": { "order_id": "{{ map(input, .id) }}" } } },
    { "id": "join", "type": "data.join", "position": { "x": 420, "y": 300 },
      "config": { "left_key": "id", "right_key": "order_id", "how": "left", "as": "shipments", "many": true } },
    { "id": "respond", "type": "response", "position": { "x": 720, "y": 300 },
      "config": { "status": 200, "body": "{{ input }}" } }
  ],
  "edges": [
    { "from": "orders", "to": "shipments" },
    { "from": "orders", "to": "join", "to_port": "left" },
    { "from": "shipments", "to": "join", "to_port": "right" },
    { "from": "join", "to": "respond" }
  ]
}
```

Then import it as a draft.

<div class="paths">
<div data-path="console">

1. Open **Flows** and choose **Import**.
2. Upload `orders-with-customer.json` under **Definition file**.
3. Keep **Create a new flow** and choose **Import**.

The editor opens on the draft. The trigger, shown as **API request**, and the
four nodes are drawn on the canvas.

![The flow editor for Orders with customer and shipments: the API request trigger connected to the orders, shipments, join and respond nodes on the canvas, with the Inspector showing the trigger's settings.](images/build-a-custom-api-with-flows.png)

</div>
<div data-path="api">

This saves the answer in `flow.json`, prints the fields that matter here and
keeps the flow's `id` in `FLOW_ID`:

```bash
curl -s -X POST http://localhost:3001/api/admin/flows/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @orders-with-customer.json \
  | tee flow.json | jq -c '{id, slug, status, version, unresolved_datasources}'
FLOW_ID=$(jq -r .id flow.json)
```

The answer is `201`:

```json
{"id":"5cc0e3c0-4ca5-488b-a542-59511d0b0b3c","slug":"orders-with-customer","status":"draft","version":0,"unresolved_datasources":[]}
```

It also carries the name, the definition under `draft` and the timestamps. The
flow now appears under **Flows** in the console, drawn on the canvas.

</div>
</div>

![A flow definition is imported as a draft, and a test run for open orders succeeds on every step and returns the order with its customer and shipment.](./media/build-a-custom-api-with-flows-import-test.mp4)

## 5. Test it

A test run executes the draft with a trigger payload you supply. The payload
is the request the trigger would receive. Nothing is published.

<div class="paths">
<div data-path="console">

1. Open the **Test** tab below the canvas.
2. In the JSON under **Trigger**, change `"query": {}` to
   `"query": {"state": "open"}`.
3. Choose **Run test**.

The run reads **Succeeded**. The steps `trigger`, `orders`, `shipments`, `join`
and `respond` are listed beside it, each marked **Succeeded**. Choose a step to
see its input and its output.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"trigger": {"query": {"state": "open"}}}'
```

The answer is `200` with the run. The response body is under `output`, and
`steps` holds one entry per step. Trimmed, it looks like this:

```json
{
  "status": "succeeded",
  "is_test": true,
  "output": [
    {
      "id": "e9891d4a-916c-4b13-9920-c31257915d1a",
      "state": "open",
      "total": 42,
      "customer_id": "0dc4aed9-2ac2-46ef-a9f7-808748f27586",
      "customer": { "id": "0dc4aed9-2ac2-46ef-a9f7-808748f27586", "name": "Ada Lovelace", "email": "ada@example.com" },
      "shipments": [ { "id": "412399d0-1e05-4974-927a-7ad7f69e9015", "order_id": "e9891d4a-916c-4b13-9920-c31257915d1a", "carrier": "DHL", "tracking_number": "JD0001" } ]
    }
  ],
  "steps": [
    { "node_id": "trigger", "node_type": "trigger.http", "status": "succeeded" },
    { "node_id": "orders", "node_type": "content.query", "status": "succeeded" },
    { "node_id": "shipments", "node_type": "content.query", "status": "succeeded" },
    { "node_id": "join", "node_type": "data.join", "status": "succeeded" },
    { "node_id": "respond", "node_type": "response", "status": "succeeded" }
  ]
}
```

Each entry in `output` also carries `created_at` and `updated_at`. Each step
also carries its `input`, `output`, `error` and `duration_ms`. With
[PII masking](../features/pii-masking.md) licensed, `email` reads
`[redacted-email]`.

</div>
</div>

## 6. Add a cache and a rate limit

Both are settings of the trigger.

<div class="paths">
<div data-path="console">

1. Choose the **API request** node on the canvas. Its settings open in the
   **Inspector** on the right.
2. Under **Cache**, enter `30s` in **TTL**.
3. Under **Rate limit**, enter `120` in **Requests** and `1m` in **Per**.
4. Choose **Save**.

</div>
<div data-path="api">

This reads the draft, adds them, and saves it back:

```bash
curl -s http://localhost:3001/api/admin/flows/$FLOW_ID \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{definition: (.draft | .trigger.config += {
          cache: {ttl: "30s"},
          rate_limit: {requests: 120, per: "1m"}})}' \
  | curl -s -X PUT http://localhost:3001/api/admin/flows/$FLOW_ID \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d @- \
  | jq -c .draft.trigger.config
```

The answer is `200` with the flow, its draft saved. The trigger settings now
hold both:

```json
{"auth":"auth","cache":{"ttl":"30s"},"method":"GET","rate_limit":{"per":"1m","requests":120}}
```

</div>
</div>

The cache keeps each answer for 30 seconds, one entry per URL and caller, so
`?state=open` and `?state=paid` never share one. The rate limit gives each
caller 120 calls a minute from each IP address. To key either one on
something else, add a `key` expression, as
[Limit and cache an endpoint](../features/flows.md#limit-and-cache-an-endpoint)
explains.

## 7. Publish

<div class="paths">
<div data-path="console">

Choose **Publish**. The badge beside the slug at the top of the editor reads
**Published v1**.

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/publish \
  -H "Authorization: Bearer $TOKEN" | jq -c '{status, version}'
```

The answer is `200` with the flow:

```json
{"status":"active","version":1}
```

</div>
</div>

Later saves change only the draft, so the endpoint keeps serving version 1
until you publish again.

## 8. Create an API key for the frontend

An API key is a credential your frontend sends instead of a sign-in. A scope
names what the key may call, and a key that calls a flow's `GET` URL needs the
`flows:read` scope.

<div class="paths">
<div data-path="console">

The **API keys** page is open to a super admin, so sign in again as the first
administrator.

1. Open **Access > API keys** and choose **New key**.
2. Enter `orders-frontend` in **Name**.
3. Under **Content**, untick **Read**.
4. Open the **Flows** section and tick **Read**. The summary below the
   sections reads `1 scope: flows:read`.
5. Enter your own sign-in password in **Your password**. With two-factor
   authentication, the field reads **Authentication code** and takes the
   current code from your authenticator app.
6. Choose **Create**.

The dialog shows the key once. Copy it into `API_KEY` for the next step.

</div>
<div data-path="api">

This saves the answer in `key.json` and keeps the key in `API_KEY`:

```bash
curl -s -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "orders-frontend", "scopes": ["flows:read"], "current_password": "<your password>"}' \
  | tee key.json | jq -c '{name, scopes, raw_key}'
API_KEY=$(jq -r .raw_key key.json)
```

`current_password` is your own sign-in password, which confirms it is you. If your
account has two-factor authentication, send the current code from your authenticator
app as `mfa_code` instead.

The answer is `201`. It carries the key once, as `raw_key`, and no later call
shows it again:

```json
{"name":"orders-frontend","scopes":["flows:read"],"raw_key":"ly_e49a5..."}
```

It also carries the key's `id`, its limits and when it was created.

</div>
</div>

See [API keys](../features/api-keys.md) for scopes and expiry.

## 9. Call your endpoint

This step is the same on both paths:

```bash
curl -i "http://localhost:3002/api/v1/flows/orders-with-customer?state=open" \
  -H "X-API-Key: $API_KEY"
```

Trimmed to the headers this guide set up, the answer starts like this:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Ratelimit-Limit: 120
Ratelimit-Policy: 120;w=60
Ratelimit-Remaining: 119
Ratelimit-Reset: 1797582257
X-Flow-Cache: miss
```

- `Ratelimit-Remaining` is how many calls this caller has left in the window.
- `Ratelimit-Reset` is the Unix time, in seconds, when the full limit is back.
- `X-Flow-Cache: miss` means the flow ran to make this answer.

The answer also carries `X-Ratelimit-*` copies of the limit headers and the
usual security headers. The body is the same list the test returned.

Send the call again within 30 seconds and `X-Flow-Cache` says `hit`, because
the answer came from the cache and the flow did not run. A cached answer still
counts toward the rate limit. Past 120 calls in a minute, a call answers `429`
with a `Retry-After` header. A call with no credentials answers `401`.

## 10. Export it and import a copy

Download the flow as YAML, then import it as a new draft under another slug.

<div class="paths">
<div data-path="console">

1. Open the flow and choose **More actions**, the `...` button just left of
   the flow's name at the top. Choose **Export**.
2. Choose **YAML**, then **Download YAML**. The file is named
   `orders-with-customer.yaml`.
3. Open **Flows**, choose **Import** and upload `orders-with-customer.yaml`.
4. Keep **Create a new flow**, enter `orders-v2` in **Slug** and choose
   **Import**.

The editor opens on `orders-v2` as a draft.

</div>
<div data-path="api">

```bash
curl -s "http://localhost:3001/api/admin/flows/$FLOW_ID/export?format=yaml" \
  -H "Authorization: Bearer $TOKEN" -o orders-with-customer.yaml

curl -s -X POST "http://localhost:3001/api/admin/flows/import?mode=create&slug=orders-v2" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@orders-with-customer.yaml" \
  | jq -c '{id, slug, status, version, unresolved_datasources}'
```

The import answers `201` with the new flow as a draft. Its
`unresolved_datasources` list is empty, because this flow uses no saved
connection:

```json
{"id":"a517cd5d-a82c-4033-b317-42778f98d060","slug":"orders-v2","status":"draft","version":0,"unresolved_datasources":[]}
```

</div>
</div>

The same file imports into another instance, which is how you promote a flow
from staging to production. To import into another tenant of this instance,
send the import as a super admin with `X-Tenant-ID` naming that tenant, as
[Tenants](../features/tenants.md#how-a-request-picks-its-tenant) explains. See
[Move flows between tenants and instances](../features/flows.md#move-flows-between-tenants-and-instances).

## Next

- [Flow templates](flow-templates.md): twenty-five starter flows, among them a
  larger version of this one. It filters on a `status` field. Change `status`
  to `state` in its `orders` filter to run it on the types from this guide.
- [Keep the content model and flows in git](schema-and-flows-as-code.md):
  review flow files in pull requests and promote them on release.
- [Flows](../features/flows.md#your-own-endpoint-path): serve the endpoint at a
  path of your own, or over GraphQL, gRPC and realtime, with `flow-pro`.
- [Flow definition format](../reference/flow-definition.md): every node, its
  settings and the expression language.
