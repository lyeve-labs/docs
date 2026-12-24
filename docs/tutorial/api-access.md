---
title: "10. API access and keys"
description: "Choose a credential for each caller: a token for an app that signs in, an API key for a website, an admin token for a script, and the API reference."
sidebar:
  order: 10
covers:
  console:
    - "/admin/api-access"
    - "/admin/api-keys"
    - "/admin/admin-tokens"
    - "/admin/api-reference"
  api:
    - "POST /api/v1/auth/token"
    - "POST /api/admin/permissions"
    - "GET /api/admin/api-keys"
    - "POST /api/admin/api-keys"
    - "PATCH /api/admin/api-keys/{id}/limits"
    - "POST /api/admin/api-keys/{id}/revoke"
    - "GET /api/admin/admin-tokens/grants"
    - "POST /api/admin/admin-tokens"
    - "GET /api/admin/admin-tokens/{id}/requests"
    - "POST /api/admin/admin-tokens/{id}/rotate"
    - "DELETE /api/admin/admin-tokens/{id}"
    - "GET /api/admin/openapi.json"
verified:
  engine: v0.69.2
  console: v0.35.2
---

So far every API step used your own session token. In this lesson each caller gets the
credential that fits it. The travel guide's website reads trips with an API key, and a deploy
script calls the Admin API with an admin token. You need the content from
[lesson 4](write-and-publish.md), the super admin from [lesson 1](run-lyeve.md), and the
session token from lesson 1's sign-in in `TOKEN`.

| Caller | Credential | Header |
|---|---|---|
| A person, or an app acting as one | Session token from email and password | `Authorization: Bearer <token>` |
| A website, app or service reading content | API key | `X-API-Key: ly_...` |
| A script or CI job calling the Admin API | Admin token | `Authorization: Bearer lyat_...` |

## Get a token for an app

> **Included free** on every install.

**API access** says how an app authenticates and what each role may do. It also hands out a
token to try it. Every role sees the page.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API access**. **Role capabilities** shows, per role, whether it may
   **Read content**, **Write content** and **Manage content types**. A viewer and an editor
   say **With a rule**, because they reach only the content types an access rule opens.
2. Under **Get an API token**, **Email** already holds your own address. Enter the account's
   **Password** and choose **Generate token**.
3. The **Bearer token** field appears under the form, masked. **Show value** reveals it, and
   **Copy the token** copies it. The **Example** above the form shows a request that sends it.

A wrong password answers **Invalid email or password.** Use an account without two-factor
authentication here. For an account with it, the form gives back no token.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "password": "<your password>"}'
```

The answer carries `token` and `expires_in`, in seconds. On a default install `expires_in` is
`900`, so the token lasts 15 minutes. An account with a second factor answers
`{"mfa_required": true, "challenge_token": "..."}` instead, which [lesson 2](find-your-way.md) shows how to finish.

</div>
</div>

![API access after Generate token: the Role capabilities table, the Example request, and the Bearer token field filled in and masked.](./images/api-access-token.png)

![API access: the role capabilities table, then an email and password exchanged for a bearer token with Generate token.](./media/api-access-bearer-token.mp4)

Give an app that signs in its own account with the `viewer` or `editor` role, never a person's.
Lesson 16 creates accounts.

## Give the website an API key

> **Included free** on every install, up to five active keys per tenant.

A key reads only what its roles may read. The `viewer` role reads nothing until an access rule
opens a content type to it, so open `trip` and `trip_stop` first. Lesson 16 explains access
rules.

<div class="paths">
<div data-path="console">

1. Open **Access** > **Permissions**. If no `viewer` row is listed, choose **New role**, enter
   `viewer` in **Role name** and choose **Create**.
2. Choose **Add a content type rule for viewer**, the plus button on its row. Pick `trip` in
   **Resource**, tick **Read** and choose **Create**. Do the same for `trip_stop`. The row now
   says **3 rules**. [Access rules](../features/access-rules.md#try-it) walks each control.
3. Open **Access** > **API keys** and choose **New key**. Enter `travel-site` in **Name** and
   keep **viewer** ticked under **Roles**.
4. Under **Access**, **Content** opens on **Every content type**. Choose **Chosen content
   types**, then tick **Read** on the `trip` row and on the `trip_stop` row.
5. Open **Content type catalog** and tick **Discover content types**. The key can then list
   the two content types and their fields.
6. Leave **Expires** empty and every **Request limits** field at `0`.
7. Enter your own sign-in password in **Your password**, which confirms it is you. With
   two-factor authentication on your account, the field reads **Authentication code** and takes
   the current code from your authenticator app. Then choose **Create**.
8. **API key created** shows the key once. Copy it with **Copy key**, then choose **Close**.

</div>
<div data-path="api">

```bash
for type in trip trip_stop; do
  curl -X POST http://localhost:3001/api/admin/permissions \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"role": "viewer", "schema_name": "'"$type"'", "actions": ["read"]}'
done
```

Each answer is `200` with the rule. Writing the same rule again changes nothing. Then create
the key:

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "travel-site",
    "roles": ["viewer"],
    "schemas": ["trip", "trip_stop"],
    "scopes": ["content.trip:read", "content.trip_stop:read", "schemas:read"],
    "current_password": "<your password>"
  }'
```

`current_password` confirms it is you. With two-factor authentication, send the current code
from your authenticator app as `mfa_code` instead. The answer is `201` and carries the key once,
as `raw_key`. It starts with `ly_`. Without the confirmation the answer is `403` with
`password is required to confirm this change.`

</div>
</div>

![The New key drawer for travel-site: Chosen content types with Read ticked on trip and trip_stop, and Discover content types ticked under Content type catalog.](./images/api-access-new-key.png)

![A new API key named travel-site is created with the viewer role and read access to Trip and Trip stop, and the key is shown once to copy.](./media/api-access-new-key.mp4)

Read the published trips with it, the way the website will:

```bash
export KEY="<the key>"

curl http://localhost:3002/api/v1/content/trip \
  -H "X-API-Key: $KEY"
```

The answer lists the two published trips, Danube by bike and Portugal by train. A content type
the key does not hold answers `403`. `GET /api/v1/schemas` with the key lists only `trip` and
`trip_stop`.

The list shows each key's **Roles**, **Scopes**, **Content types**, **Status**, **Created**,
**Expires** and **Usage (this month)**. Search it by name, role or content type, and narrow it
to **Active** or **Revoked** keys. `GET /api/admin/api-keys` takes the same filters as `q` and
`status`, such as `?status=active&q=travel`.

A key with an admin role is marked **Admin API: refused**. The Admin API answers such a key
with `401` and asks for an admin token instead.

To retire a key, choose **Revoke travel-site** on its row and confirm **Revoke**. The key stops
working at once and stays in the list as **Revoked**. The API does the same with
`POST /api/admin/api-keys/{id}/revoke`, which answers `204`, with the `id` from
`GET /api/admin/api-keys`. Keep `travel-site` active for the rest of this lesson.

## Cap a key's requests

> **Requires** a license with the `apikey-pro` feature.

<div class="paths">
<div data-path="console">

1. On **Access** > **API keys**, choose **Request limits for travel-site** on the key's row.
2. Enter `1000` in **Per hour**, `10000` in **Per day** and `200000` in **Per month**. `0`
   means no limit.
3. Choose **Save**.

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/api-keys/<key id>/limits \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hourly_limit": 1000, "daily_limit": 10000, "monthly_limit": 200000}'
```

The answer is `200` with the key and its three limits.

</div>
</div>

The row's usage bar now measures the monthly limit, and under it the row says **Also
1,000/h, 10,000/day**. A shorter window cannot hold more than a longer one. An hourly limit
above the daily one is refused with **Keep this at or below the daily limit, or it never
takes effect**.

A key over a limit gets `429` with a `Retry-After` header until its hour, day or month ends, in
UTC. The body names the window, such as `{"error":"hourly request limit (1) exceeded","window":"hourly"}`.

![The API keys list narrowed to travel-site: viewer, its three scopes, trip and trip_stop, Active, and its usage with the hourly and daily limits under it.](./images/api-access-keys.png)

![Request limits on a free install: Save is refused with a notice that the license does not include it.](./media/api-access-limits-free.mp4)

![Request limits with a license: an hourly, daily and monthly limit are saved and show on the key's row.](./media/api-access-limits-licensed.mp4)

[API keys](../features/api-keys.md) and [API key request limits](../features/api-key-request-limits.md)
cover scopes, writing keys and each key's request history.

## Give a deploy script an admin token

> **Included free** on every install.

An admin token calls the Admin API as you, limited to the grants you choose. It acts in one
tenant, expires within 90 days and answers only from the addresses you allow. Every call it
makes is logged. An admin and a super admin can create one.

<div class="paths">
<div data-path="console">

1. Open **Access** > **Admin tokens** and choose **New token**.
2. Enter `deploy-content-types` in **Name**.
3. Under **Grants**, tick `schemas:read` in the **Schemas** group. Open **Routes** under a
   group to see what its grants open. `schemas:read` opens five routes, the content type
   export among them.
4. **Expires** offers **7 days**, **30 days**, **90 days** and **Choose a day**. Keep **30
   days**.
5. On a server, list the addresses the script runs from in **Allowed addresses**, one per line.
   Leave it empty while you try the token on your own computer.
6. Enter **Your password** and choose **Create**. An account with two-factor authentication
   enters an **Authentication code** instead.
7. **Token deploy-content-types issued** shows the token once, under **Admin token**. Copy it
   with **Copy the token**. **Try it** holds a request that lists the content types with it.

</div>
<div data-path="api">

`GET /api/admin/admin-tokens/grants` lists the grants, each with its routes. Create the token:

```bash
curl -X POST http://localhost:3001/api/admin/admin-tokens \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "deploy-content-types",
    "grants": ["schemas:read"],
    "expires_at": "2027-01-31T00:00:00Z",
    "password": "<your password>"
  }'
```

The answer is `201` and carries the token once, as `token`. It starts with `lyat_`. Set
`expires_at` to a date within the next 90 days. An account with two-factor authentication
sends `"mfa_code"` instead of `"password"`.

On a server, add `"allowed_ips"` with the addresses the script runs from, such as
`["203.0.113.0/24"]`. A call from any other address answers `403` with
`This admin token is not allowed from this address.`

</div>
</div>

![The New admin token drawer: schemas:read ticked in the Schemas group, with its five routes listed under Routes.](./images/api-access-admin-token.png)

![A new admin token named deploy-content-types gets one grant, an expiry and an address range, the password confirms it, and the token is shown once with a request to try it.](./media/api-access-admin-token.mp4)

The script sends the token like a session token:

```bash
export ADMIN_TOKEN="<the admin token>"

curl http://localhost:3001/api/admin/schemas/export \
  -H "Authorization: Bearer $ADMIN_TOKEN" > travel-guide.yaml
```

The file holds every content type as YAML. A route outside the token's grants, such as
`GET /api/admin/users`, answers `403` with `This route needs a signed-in session.`

Each row has a **Request log** button. The log lists every call, refused ones included, with
its **Time**, **Method**, **Route**, **Status** and **Address**. The API reads it at
`GET /api/admin/admin-tokens/{id}/requests`.

![The request log of deploy-content-types: the content type export and the content type list answered 200, and the users list was refused with 403.](./images/api-access-request-log.png)

**Rotate** issues a replacement with the same grants and addresses, and asks for an expiry and
your password again. The old token keeps working for up to seven days, so a deployment can
switch without a gap. The API rotates with `POST /api/admin/admin-tokens/{id}/rotate` and a
body of `{"expires_at": "...", "password": "..."}`, which answers `201` with the new token.

Revoking ends a token. Choose **Revoke** on its row and confirm, or call
`DELETE /api/admin/admin-tokens/{id}`, which answers `204`. A revoked token stays in the list
as **Revoked**. [Automate the Admin API with admin tokens](../how-to/admin-tokens.md) walks
each of these and what a token may never do.

## Try a route in the API reference

> **Included free** on every install.

The API reference lists every route this instance serves right now, the routes of the features
it runs included. An admin and a super admin see it.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API reference**. It opens on **Public API**: the content API, sign-in
   and every route outside `/api/admin`. **Admin API** lists the `/api/admin` routes, and only
   a super admin sees it.
2. Type `content` in **Search endpoints**, and open `GET /api/v1/content/{schema}`. It shows
   the **Gate**, which names the credential the route takes, then **Try it**, the
   **Parameters**, an example **Response** and a `curl` **Request** to copy.
3. Open **Try it**. In **Path**, replace `{schema}` with `trip`, so it reads
   `/api/v1/content/trip`, and choose **Send**. The request goes to this engine, signed in as
   you.
4. The answer appears under **Send** with its status, here `200`, and the two published trips.
   **Path** shows `{schema}` again once the answer is in.
5. **OpenAPI spec** downloads the document on screen for your own tools.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/openapi.json \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the OpenAPI 3.1 document of every route your roles may call.

</div>
</div>

![The API reference with GET /api/v1/content/{schema} open: its Gate, and Try it sent for trip with a 200 answer listing the trips.](./images/api-access-reference.png)

![The API reference is filtered to content routes, the list route for a content type is opened, trip is filled in, and Send shows the answer.](./media/api-access-reference.mp4)

Only a super admin can send a request other than `GET` from the page, and only after ticking
that it changes data on this engine. For anyone else, the page shows the complete `curl` line
to run instead. Lesson 11 sends requests of every kind from **API labs**.

## Next

- [11. GraphQL, gRPC, streams and realtime](graphql-and-streams.md): read the trips over other
  transports.
- [API endpoints](../reference/api-endpoints.md): every route, its role and its page.
- [Developer guide](../guides/developer/index.md): the order to learn the APIs in.
