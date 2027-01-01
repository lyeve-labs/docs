---
title: API keys
description: Give a site, app or service its own Content API key, limited to the content types and endpoints it needs. Cap it by hour, day or month and see each call.
sidebar:
  order: 5
covers:
  console: ["/admin/api-keys"]
  api:
    - "DELETE /api/admin/api-keys/{id}"
    - "GET /api/admin/api-key-scopes"
    - "GET /api/admin/api-keys"
    - "GET /api/admin/api-keys/{id}/audit"
    - "GET /api/admin/usage/api-key/{id}"
    - "GET /api/admin/usage/api-keys"
    - "PATCH /api/admin/api-keys/{id}/limits"
    - "PATCH /api/admin/api-keys/{id}/monthly-limit"
    - "POST /api/admin/api-keys"
    - "POST /api/admin/api-keys/{id}/revoke"
    - "POST /api/admin/permissions"
    - "POST /api/v1/flows/{slug}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, up to five active keys per tenant and the last thirty days of each key's request history. A license with the `apikey-pro` feature lifts both and lets you set or raise a key's request limits. See [pricing](https://lyeve.com/pricing/).

An API key lets a program call the Content API (`/api/v1/*`) without a person
signing in. The program sends the key in the `X-API-Key` header of each
request.

Each key carries:

- **Scopes**, which say what the key may read, create, update and delete. A
  scope can cover a whole area, one content type or one endpoint.
- **Roles**, which the [access rules](access-rules.md) check, the same way
  they check a person's roles.
- An optional expiry date.
- Optional request limits per hour, day and month.

Every request a key makes is recorded against it, refused ones included.

:::tip[Best for]
- **A website or app that reads content.** Give its build or server a
  `content:read` key with the `viewer` role. If the key leaks, revoke it
  without touching anything else.
- **An importer that writes entries.** A key with the `editor` role,
  `content:write` and an access rule that lets `editor` create the entries.
- **A blog that only reads its posts.** `content.post:read`, and the key is
  refused every other content type.
- **A service that calls one flow endpoint.** `flows.order-sync:create`, and
  the key reaches that endpoint and no other route.
- **A partner integration with a budget.** With `apikey-pro`,
  [request limits](api-key-request-limits.md) per hour, day and month, so one
  client cannot run up unlimited traffic.
- **Finding out what a key did.** Each key keeps its own request history with
  method, path, status and address. Free installs read the last thirty days of
  it, and `apikey-pro` reads all of it.
:::

:::note[Use something else when]
- A script or CI job calls the Admin API (`/api/admin/*`). Use an
  [admin token](../how-to/admin-tokens.md).
:::

## In the console

Open **Access > API keys**. The menu shows it to a super admin. The list
shows every key in the tenant with these columns: **Name**, **Roles**,
**Scopes**, **Content types**, **Status**, **Created**, **Expires** and
**Usage (this month)**. **All**, **Active** and **Revoked** above the list
narrow it.

To create a key:

1. Choose **New key**. A drawer opens.
2. Type a label in **Name**.
3. Under **Roles**, choose the roles the key acts with. **viewer** starts
   ticked. A key that creates, updates or deletes content needs **editor**.
   Without it the form shows an error and **Create** stays off.
4. Under **Access**, choose what the key may reach. The line at the bottom
   of the section lists the scopes the key will get.
5. Set **Expires** and the **Request limits** if the key needs them.
6. Enter your own sign-in password in **Your password**, which confirms it
   is you. If your account has two-factor authentication, the field reads
   **Authentication code** and takes the current code from your
   authenticator app. **Create** stays off while the field is empty.
7. Choose **Create**. The **API key created** dialog shows the key.
8. Choose **Copy key** and store the key. It is not shown again.

A wrong password or code keeps the drawer open with its reason under the
field, such as **That password is not right.**

The drawer reminds you that a viewer or editor key uses only the content
types that a rule on the **Permissions** page allows.

![The New key drawer with website-build in Name and viewer ticked under Roles. A note links the Permissions page. Under Access, Content reaches every content type with Read ticked, and the sections below it are Off.](images/api-keys-new-key.png)

**Access** has these sections:

- **Content** chooses **Every content type** or **Chosen content types**.
  With every content type, tick **Read**, **Create**, **Update** and
  **Delete** once for all of them. With chosen content types, a table lists
  each content type with the same four boxes.
- **Content type catalog** has one box, **Discover content types**. It lets
  the key list the content types and their fields at `/api/v1/schemas`.
- Each other route group your instance opens to keys has its own section,
  which lists its routes. A group whose path takes a name, such as **Flows**,
  also has an **Only these** field. Type the names the key may call there,
  separated by commas. Leave it empty for every name.

Each row in the list has up to three buttons on the right:

- **Request limits**, a gauge, changes the key's limits later.
- **Revoke**, a circle with a line through it, turns the key off. It shows
  only on an active key.
- **Delete**, a red trash can, removes the key and its history.

![Access > API keys listing five keys with their roles, scopes, content types, status and requests this month, one of them revoked.](images/api-keys-list.png)

### Find a key

Type in the search field above the list, which reads **Name, role or
content type**. The list keeps the keys whose name, roles or content types
contain what you typed, without regard to case. It narrows as you type, and
it searches every key in the tenant, not only the page you see. **All**,
**Active** and **Revoked** narrow it further. The address bar keeps both
filters, so a reload or the pager keeps them too.

When no key matches, the page shows **No keys match these filters**. Choose
**Clear filters** to see every key again.

The API takes the same filters as `q` and `status`:

```bash
curl "http://localhost:3001/api/admin/api-keys?q=trip_stop&status=active" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the matching keys under `data`, with their count in
`total_count`.

### Warnings and badges

![Access > API keys with the warning 1 key carries an admin role above the list, and the key nightly-reindex marked admin and Admin API: refused, at 3 requests and 15% of its monthly limit.](images/features-api-keys-admin-key.png)

Two warnings can show above the list. Each one counts the active keys on the
page you see, after the search and the status filter.

| Warning | What it counts | What to do |
|---|---|---|
| **1 key carries an admin role** | Keys with the `admin` or `super_admin` role. The Admin API refuses them, and they still work on the Content API. | Move automation that calls the Admin API to an [admin token](../how-to/admin-tokens.md). |
| **1 admin key never expires** | Keys with an admin role and no expiry date. Each one works until you revoke it. | Create a key that expires, move the program to it, then revoke the old key. |

The number in each warning is the count of keys it found.

A row can carry these badges:

| Badge | Column | What it means |
|---|---|---|
| **Admin API: refused** | **Roles** | The key holds `admin` or `super_admin`. The Admin API answers it `401`. |
| **No expiry** | **Expires** | The key holds an admin role and has no expiry date. |
| **Server key of** and a site's name | **Name** | The site builder made this key for that site's server. |
| **Active** or **Revoked** | **Status** | Whether the key still works. |

A server key is the key a builder site's server reads its pages and its
refused form posts with. If you revoke or delete that key, the site's server
stops reading them. Make a new server key with the `editor` role instead, as
[Give the site its server key](../builder/forms.md#give-the-site-its-server-key)
shows. The badge
reads **Server key** alone when the console cannot read the site names.

### Usage (this month)

This column counts each key's requests since the first day of the month, in
UTC. The engine's usage counter adds one for each request once it accepts
the key. A request refused after that, for its scope, roles or access rules,
still counts. A key with an admin role is refused at the Admin API before the
count, so those calls do not show here. The cell takes one of these forms:

| The cell shows | When |
|---|---|
| A bar with a count and a percent, such as **3 req** and **15%** | The key has a monthly limit. The bar shows the share of it used, and changes color at 70% and again at 90%. |
| A count alone, such as **27 req** | The key has no monthly limit. |
| **Also 10/h** or **Also 1,000/h, 10,000/day** below the count | The key also has an hourly or daily limit. |
| **None** | No count came back for the key. An install that does not count usage shows this on every row. |
| **Could not load usage** | The counts could not be read. Reload the page to try again. |

[API key request limits](api-key-request-limits.md) shows how to set the
limits. The same counts come from the API, for up to 500 keys at once:

```bash
curl "http://localhost:3001/api/admin/usage/api-keys?ids=$KEY_ID&period=2026-12" \
  -H "Authorization: Bearer $TOKEN"
```

```json
[{"api_key_id":"6aacac88-10a7-40ff-b02e-7153d8d5e186","tenant_id":"default","billing_period":"2026-12","requests":2,"bytes_in":0,"bytes_out":1430}]
```

`ids` takes key ids separated by commas. `period` is a month as `YYYY-MM`,
and it defaults to the current month in UTC. Another format answers `400`
with `period must be YYYY-MM`. An id that is not a key in your tenant is left
out of the answer.

## How a key is checked

| Check | What passes |
|---|---|
| The key | Sent in `X-API-Key`, enabled and not expired. Anything else answers `401`. |
| The scope | The scope the method and path need is one the key holds. |
| The content types | A key with a `schemas` list reaches only those content types. |
| The role | A write to content needs the `editor`, `admin` or `super_admin` role on the key. |
| The access rules | The key's roles go through [access rules](access-rules.md), the same rules as a person's. A read needs a rule that allows `read` on the content type, and a write one that allows the action. A field mask on a role hides those fields from the key too. |
| The request limits | The key has requests left this hour, this day and this calendar month, each in UTC. |

A scope is `<resource>:<action>`. The resource is the first path segment after
`/api/v1/`, so `/api/v1/content/post` is `content`. The action comes from the
method:

| Method | Action |
|---|---|
| `GET`, `HEAD`, `OPTIONS` | `read` |
| `POST` | `create` |
| `PUT`, `PATCH` | `update` |
| `DELETE` | `delete` |

`content:read` reads content. `content:write` grants `create` and `update`
together. `content:*` allows every action on content, `*:read` reads
everything, and `*:*` allows everything. Scopes ignore case. A key with no
scopes is refused everywhere.

### Hold a key to one content type or one endpoint

A resource can name one thing under it, after a dot. The name is the next path
segment, so `/api/v1/content/post/42` needs `content.post:<action>` and
`/api/v1/flows/order-sync` needs `flows.order-sync:<action>`.

| The key holds | It reaches |
|---|---|
| `content:read` | Every content type. |
| `content.post:read` | The `post` content type, and no other. |
| `content.post:read`, `content.post:create` | Reading and creating posts, and nothing else. |
| `flows.order-sync:create` | `POST /api/v1/flows/order-sync`, and no other flow. |

A scope on the bare resource always covers every name under it, so a key made
before named scopes keeps everything it reached.

GraphQL holds a key to the same content types and access rules as the content
routes. The key also needs `graphql:read` to reach `/api/v1/graphql`. A query
or mutation on a content type outside the key's `schemas` list, or one its
access rules refuse, answers a GraphQL error with the code `FORBIDDEN`.

To see every route a key can be scoped to on your instance, with the scope each
one needs, ask as an admin:

```bash
curl http://localhost:3001/api/admin/api-key-scopes \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists each route under `routes`. These are two of them:

```json
{
  "actions": ["read", "create", "update", "delete"],
  "routes": [
    { "method": "GET", "path": "/api/v1/content/{schema}", "resource": "content", "name": "{schema}", "action": "read", "scope": "content.{schema}:read", "owner": "engine" },
    { "method": "POST", "path": "/api/v1/flows/{slug}", "resource": "flows", "name": "{slug}", "action": "create", "scope": "flows.{slug}:create", "owner": "flow" }
  ]
}
```

`scope` is what a key needs for the route, and `name` is the path segment you
can put after the dot. A route marked `"declared": true` names its own scope,
which takes no name after a dot.

A key with the `admin` or `super_admin` role skips the scope check and reaches
every Content API route the role reaches. It must expire within 90 days, and
the Admin API refuses it.

## Try it

This gives the `viewer` role read access to the `post` content type from the
[quickstart](../getting-started/quickstart.md). Then it creates a key with that
role that may only read content. A key reads only what its roles may read, and
a key with no role reads nothing. Sign in as a super admin first.

<div class="paths">
<div data-path="console">

1. Open **Access > Permissions**. If `viewer` has no rule on `post` yet, give
   it one that ticks **Read**. [Access rules](access-rules.md#try-it) shows
   the steps.
2. Open **Access > API keys** and choose **New key**.
3. Enter `website-build` in **Name**. Under **Roles**, keep **viewer**, which
   the form ticks for you.
4. Leave **Content** on **Every content type** with **Read** ticked.
5. Open **Content type catalog** and tick **Discover content types**. The line
   at the bottom of **Access** now reads **2 scopes: content:read,
   schemas:read**.
6. Leave **Expires** on **No expiry** and choose **Create**.
7. In **API key created**, choose **Copy key**, and keep the key in `KEY`.
   It is shown once. Only a hash is kept, so a lost key cannot be recovered.

![A key named website-build is created with the viewer role and read access, the scope line reads two scopes, and the key is shown once to copy.](./media/api-keys-website-build.mp4)

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. The quickstart shows how to get one.

1. Give `viewer` read access to `post`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/permissions \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"role": "viewer", "schema_name": "post", "actions": ["read"]}'
   ```

   The answer is `200` with the rule. [Access rules](access-rules.md) covers
   the rest of what a rule holds.

2. Create the key:

   ```bash
   curl -X POST http://localhost:3001/api/admin/api-keys \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "website-build", "roles": ["viewer"], "scopes": ["content:read"], "current_password": "<your password>"}'
   ```

   `current_password` is your own sign-in password, which confirms it is
   you. If your account has two-factor authentication, send the current
   code from your authenticator app as `mfa_code` instead.

   ```json
   {
     "id": "7a38fb8f-dba7-4a1b-ba99-34e2341099ff",
     "name": "website-build",
     "roles": ["viewer"],
     "schemas": [],
     "scopes": ["content:read"],
     "tenant_id": "default",
     "enabled": true,
     "monthly_limit": 0,
     "daily_limit": 0,
     "hourly_limit": 0,
     "created_at": "2026-12-18T04:20:24.992711Z",
     "created_by": "ce9f260b-ee47-4b4f-8c6c-e1f919dc38e3",
     "raw_key": "ly_73712..."
   }
   ```

   The answer is `201`. `raw_key` is the key itself, 67 characters that start
   with `ly_`. Copy it into `KEY`, and copy `id` into `KEY_ID`.
   `raw_key` is shown once. Only a hash is kept, so a lost key cannot be
   recovered.

</div>
</div>

Then use the key. The Content API is the same on both paths.

1. Read content with the key:

   ```bash
   curl http://localhost:3002/api/v1/content/post \
     -H "X-API-Key: $KEY"
   ```

   The answer is `200` with the list of posts. Reading a content type no rule
   opens to `viewer` answers `403` with `permission denied`.

2. Try to write with it:

   ```bash
   curl -X POST http://localhost:3002/api/v1/content/post \
     -H "X-API-Key: $KEY" \
     -H "Content-Type: application/json" \
     -d '{"data": {"title": "From a key"}}'
   ```

   ```json
   {"code":"forbidden","error":"insufficient scope","request_id":"d3bc6c96b5bce7abf28fe151ec2dfc4d"}
   ```

   The answer is `403`, because the key holds `content:read` and a `POST`
   needs `content:create`.

See how much the key was used this month:

<div class="paths">
<div data-path="console">

On **Access > API keys**, the key's row shows its requests under **Usage (this
month)**, such as **2 req**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/usage/api-key/$KEY_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"api_key_id":"7a38fb8f-dba7-4a1b-ba99-34e2341099ff","tenant_id":"default","billing_period":"2026-12","requests":2,"bytes_in":33,"bytes_out":2932}
```

`billing_period` is the calendar month in UTC. `requests` counts every
request the key made in it, refused ones included. `bytes_in` and
`bytes_out` are the bytes it sent and received.

</div>
</div>

Each request the key made is also in its history.
[Read a key's history](#read-a-keys-history) shows how to read it.

Revoke the key when you are done:

<div class="paths">
<div data-path="console">

1. On **Access > API keys**, choose **Revoke** on the key's row.
2. The dialog asks **Revoke key website-build?** and says that anything using
   the key stops working at once. Choose **Revoke**.

The row's status turns to **Revoked**, and the row keeps only its **Request
limits** and **Delete** buttons.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/api-keys/$KEY_ID/revoke \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

From then on the key answers `401` with `authentication required`.

## Read a key's history

Each key keeps a history of its requests, one entry per request. The API
serves it, and LyEve Console has no view of it on this release.

The call needs a super admin token in `TOKEN`.
[Turn on drafts and publishing](../getting-started/first-content-type.md#5-turn-on-drafts-and-publishing)
shows how to get one with your console account. Keep the key's `id` in
`KEY_ID`. A key made in the console has its `id` in the list from
`GET /api/admin/api-keys`. Then ask:

```bash
curl "http://localhost:3001/api/admin/api-keys/$KEY_ID/audit?limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

```json
[
  {"id":"c698c1ea-a864-491e-a06d-ce791d41562a","api_key_id":"7a38fb8f-dba7-4a1b-ba99-34e2341099ff","method":"POST","path":"/api/v1/content/post","status":403,"ip":"10.39.0.4","ts":"2026-12-18T04:20:25.027375Z"},
  {"id":"844cc5ab-2140-4270-8845-45d697beed09","api_key_id":"7a38fb8f-dba7-4a1b-ba99-34e2341099ff","method":"GET","path":"/api/v1/content/post","status":200,"ip":"10.39.0.4","ts":"2026-12-18T04:20:25.013019Z"}
]
```

The newest request comes first. Each entry holds:

- `method` and `path`, the request the key sent.
- `status`, the answer it got. Refused requests are in the history too.
  That includes a call the key made to the Admin API. It shows as `401` for
  a key with an admin role and `403` for any other key.
- `ip`, the address the request came from.
- `ts`, when the request arrived, in UTC.

`limit` sets how many entries come back, 50 by default. `offset` skips
entries, so `offset=50` reads the second page.

How far back you can read depends on the license:

| License | What the history route returns |
|---|---|
| Without `apikey-pro` | The entries from the last thirty days. |
| With `apikey-pro` | Every entry the instance still keeps. |

The instance keeps each entry for `APIKEY_RETENTION_DAYS` days, 365 by
default. The thirty-day window only limits what the route returns. Older
entries stay stored, and they come back when a license with `apikey-pro`
is active.

Revoking a key keeps its history, so you can still read what it did.
Deleting a key removes its history with it.

## Cap a key's requests

A tenant holds five active keys without `apikey-pro`. A revoked key does not
count. If a license with `apikey-pro` ends while a tenant holds more than five,
every key keeps working. The tenant creates no new key until it is under
five again. The request history is not shortened when a license ends. The
history route reads the last thirty days, and the rest returns with
`apikey-pro`.

A key can carry an hourly, a daily and a monthly request limit. Past any of
them the key answers `429` until that window ends. Setting a first limit or
raising one needs a license with `apikey-pro`. Lowering or clearing one is
free. See [API key request limits](api-key-request-limits.md).

## Let a key write content

Give the key the `editor` role and the scopes for what it writes. Then give
`editor` an access rule that lets it do that on the content type. Only roles
you hold can be granted, unless you are a super admin.

The steps use a content type named `product`. Use one of your own in its
place.

<div class="paths">
<div data-path="console">

1. On **Access > Permissions**, give `editor` a rule on `product` that ticks
   **Read**, **Create** and **Update**.
2. On **Access > API keys**, choose **New key** and name it `catalog-import`.
3. Under **Roles**, untick **viewer** and tick **editor**.
4. Under **Content**, choose **Chosen content types**. In the `product` row
   of the table, tick **Read**, **Create** and **Update**. The line at the
   bottom of **Access** reads **3 scopes: content.product:read,
   content.product:create, content.product:update**, and the key's content
   types become `product` alone.
5. Choose **Create**, then **Copy key**.

</div>
<div data-path="api">

Write the rule:

```bash
curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "editor", "schema_name": "product", "actions": ["read", "create", "update"]}'
```

Then send this body to `POST /api/admin/api-keys`:

```json
{ "name": "catalog-import", "roles": ["editor"], "scopes": ["content.product:read", "content.product:create", "content.product:update"], "schemas": ["product"], "current_password": "<your password>" }
```

</div>
</div>

An entry that sets a relation needs one thing more. Say `product` has a
relation to `category`. The key then needs the scope `content.category:read`,
its role needs a rule that ticks **Read** on `category`, and `category` has
to be in the key's `schemas` list when it has one. Without all of them, a
write that sets the relation answers `422`, as it does for a category that
does not exist. A write that leaves the relation out is not affected.

A write is checked in this order:

| Missing | Answer |
|---|---|
| The scope for the action | `403` with `insufficient scope` |
| The `editor`, `admin` or `super_admin` role | `403` with `insufficient permissions` |
| A rule that allows the action on the content type | `403` with `permission denied` |

A `schemas` list on the key narrows it further. A key with
`"schemas": ["product"]` answers `403` with `content type not allowed for this
credential` on any other content type, whatever its roles and scopes allow.
The scopes already hold it there on the routes they gate, and the list holds
it on every route that reads content.

## Manage keys

An `admin` or `super_admin` manages keys from a signed-in session, in the
console or over the routes below. A request made with an API key or an
admin token cannot list, create, revoke or delete keys. Creating a key also
asks you to confirm it is you, with your password or the current code from
your authenticator app.

Revoking turns a key off and keeps its history. Deleting removes the key and
its history. To replace a leaked key, create a new one, move the program to
it, then revoke the old one.

<details>
<summary>Key routes</summary>

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/admin/api-keys` | Your tenant's keys, paginated with `limit` and `offset`. The secret is never shown. `q` keeps the keys whose name, roles or content types contain it, without regard to case, and `status` is `active` or `revoked`. A `q` over 200 characters, or another status, answers `400`. |
| `POST` | `/api/admin/api-keys` | Creates a key once `current_password` or `mfa_code` confirms it is you. `201`. Without `apikey-pro`, a tenant that already holds five active keys gets `402` with `"error": "cap_exceeded"` and `"cap": "apikey.keys"`. Revoke a key to free its place. |
| `POST` | `/api/admin/api-keys/{id}/revoke` | Turns the key off. `204`. |
| `DELETE` | `/api/admin/api-keys/{id}` | Deletes the key and its history. `204`. |
| `GET` | `/api/admin/api-keys/{id}/audit` | The key's requests, newest first, with `limit` (default 50) and `offset`. Without `apikey-pro`, the last thirty days. |
| `PATCH` | `/api/admin/api-keys/{id}/limits` | Sets any of `hourly_limit`, `daily_limit` and `monthly_limit`. `0` removes a limit. `200` with the key. See [API key request limits](api-key-request-limits.md). |
| `PATCH` | `/api/admin/api-keys/{id}/monthly-limit` | Sets `{"monthly_limit": 50000}` alone. `200` with the key. |
| `GET` | `/api/admin/api-key-scopes` | Every route a key can be scoped to, with its scope. |
| `GET` | `/api/admin/usage/api-key/{id}` | Requests and bytes this month. |

</details>

<details>
<summary>Fields of a new key</summary>

| Field | Default | Meaning |
|---|---|---|
| `name` | required | A label for the key. |
| `scopes` | `[]` | What the key may do, as `<resource>:<action>` or `<resource>.<name>:<action>`. |
| `roles` | `[]` | Roles the key acts with. |
| `schemas` | `[]` | The content types the key may reach. Empty means all. |
| `expires_at` | none | When the key stops working. Required within 90 days for an `admin` or `super_admin` key. |
| `hourly_limit` | `0` | Requests per clock hour in UTC. `0` means no limit. |
| `daily_limit` | `0` | Requests per day in UTC. `0` means no limit. |
| `monthly_limit` | `0` | Requests per calendar month in UTC. `0` means no limit. |
| `current_password` | required without two-factor authentication | Your own sign-in password, to confirm it is you. The route also reads it from `password`. |
| `mfa_code` | required with two-factor authentication | The current code from your authenticator app. A password does not stand in for it. |

Any limit above `0` needs `apikey-pro`. See
[API key request limits](api-key-request-limits.md).

</details>

## Settings

| Variable | What it does | Default |
|---|---|---|
| `APIKEY_RETENTION_DAYS` | Days a history entry, with its client address, is kept. `0` or less keeps it forever. A value that is not a whole number uses the default. | `365` |
| `API_KEY_PEPPER` | A server secret mixed into every stored key hash, so a copy of the database alone cannot check or forge keys. Read from the environment only. | unset |
| `ENFORCE_API_KEY_PEPPER` | `true` stops the instance from starting unless `API_KEY_PEPPER` is set. | `false` |

API keys run on every install. If you set `LYEVE_PLUGINS`, include `apikey`,
and `usage`, which counts each key's requests and enforces its limits.
See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Errors

| Status | Message | Cause |
|---|---|---|
| `401` | `authentication required` | The key is unknown, revoked or expired. |
| `403` | `insufficient scope` | The key's scopes do not cover the route. |
| `403` | `content type not allowed for this credential` | The content type is outside the key's `schemas` list. |
| `403` | `permission denied` | No access rule lets the key's roles do this on the content type. |
| `429` | `hourly request limit (1000) exceeded` | The key used up a limit. The message names the window, `hourly`, `daily` or `monthly`, and so does the `window` field. The answer carries `Retry-After` in seconds and `X-RateLimit-Exceeded: true`. |

<details>
<summary>Errors from the key routes</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON`, `name is required` | The body is malformed or has no name. |
| `401` | `API keys with an admin role are not accepted on the admin API. Use an admin token.` | A key with the `admin` or `super_admin` role called the Admin API. |
| `402` | `payment_required` | Setting a first request limit or raising one without `apikey-pro`. |
| `403` | `insufficient scope`, `insufficient permissions` | Another API key called a key route. |
| `403` | `This route needs a signed-in session.` | An admin token called a key route. |
| `403` | `cannot grant roles you do not possess` | The new key asks for a role you lack. |
| `403` | `password is required to confirm this change.` | The body carries no `current_password` or `password`. |
| `403` | `The password is not valid.` | The password is not your sign-in password. |
| `403` | `mfa_code is required: this account has MFA enrolled.` | Your account has two-factor authentication, and the body carries no `mfa_code`. |
| `403` | `The MFA code is not valid.` | The code is wrong, or it was already used. |
| `404` | `api key not found` | No key with that id in your tenant. |
| `422` | `scope "content" must be resource:action, for example content:read` | A scope is not `<resource>:<action>`. |
| `422` | `hourly_limit (500) is above daily_limit (100), so it can never be reached` | A shorter window's limit is above a longer one's. |
| `422` | `a key with the admin or super_admin role needs an expiry, at most 90 days away` | An admin-role key has no `expires_at`. |
| `422` | `a key with the admin or super_admin role expires at most 90 days away` | An admin-role key expires too late. |

</details>

## Related

- [Admin tokens](../how-to/admin-tokens.md): the credential for scripts on the
  Admin API.
- [Roles and permissions](../guides/user/roles-and-permissions.md): which
  credential fits which job.
- [Usage and quotas](usage-and-quotas.md): request counts per key and tenant.
- [Harden your instance](../how-to/secure-your-instance.md#8-harden-api-keys):
  the pepper and the rules every install enforces.
