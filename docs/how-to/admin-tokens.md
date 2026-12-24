---
title: Automate the Admin API with admin tokens
description: Give a script or CI job its own Admin API credential, limited to chosen grants, one tenant and a list of addresses. It expires within 90 days.
sidebar:
  order: 14
covers:
  console: ["/admin/admin-tokens"]
  api: ["DELETE /api/admin/admin-tokens/{id}", "GET /api/admin/admin-tokens/grants", "GET /api/admin/admin-tokens/{id}/requests", "GET /api/admin/flows", "GET /api/admin/schemas/export", "POST /api/admin/admin-tokens", "POST /api/admin/admin-tokens/{id}/rotate"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install.

An admin token is a credential for a machine that calls the Admin API
(`/api/admin/*`). Examples are a CI job that pulls the content model, a
script that publishes entries, or an integration that reads logs. The token
keeps automation away from a person's password.

A token can do less than the person who created it:

- It acts in one tenant only.
- It reaches only the routes its grants open. A grant names one kind of work,
  such as `schemas:read`.
- It stops working on a date at most 90 days away.
- It can be limited to a list of client addresses.
- Every call it makes is logged, refused calls included.

:::note[Use something else when]
- A site or app reads content. Use an [API key](../features/api-keys.md) on the
  Content API.
- You need to manage users, roles, keys, sign-in providers or the license.
  Those routes take a signed-in person, never a token. See
  [what never takes a token](#what-never-takes-a-token).
:::

## Before you start

- You hold the `admin` or `super_admin` role in the tenant the token will act
  in.
- You know your sign-in password. If your account has
  [MFA](../features/multi-factor-auth.md) with an authenticator app, have the
  app at hand instead. Creating and rotating a token ask for it again.
- An account whose only second factor is a passkey cannot create or rotate a
  token. Add an authenticator app first.

## 1. Create the token

<div class="paths">
<div data-path="console">

1. Open **Access > Admin tokens**.

   ![Access > Admin tokens before any token exists, with the New token button.](images/admin-tokens.png)

2. Choose **New token**. The **New admin token** panel opens.

   ![The New admin token panel with the Name field and the Grants list grouped by area.](images/admin-tokens-new.png)

3. In **Name**, type what uses the token, such as `ci-schema-pull`.
4. Under **Grants**, tick only what the job calls, such as `schemas:read`.
   Open **Routes** under a group to see the routes its grants open on your
   instance.
5. Under **Expires**, choose **7 days**, **30 days** or **90 days**, or
   **Choose a day** to pick a date. The form starts on 30 days.
6. Optional: in **Allowed addresses**, enter one IP address or CIDR range per
   line. Leave it empty to accept the token from any address.
7. **Tenant** shows only for a super admin when more than one tenant exists.
   Pick the tenant the token acts in.
8. In **Your password**, enter your sign-in password. An account with MFA sees
   **Authentication code** instead: enter the current code from your app.
9. Choose **Create**.

The dialog **Token ci-schema-pull issued** shows the token under
**Admin token**, once. Copy it and store it as `ADMIN_TOKEN` where the job
runs, such as a CI secret. The dialog also shows a **Try it** command you can
copy.

</div>
<div data-path="api">

You need a session token in `TOKEN`. A session token is what the sign-in
answer returns. The [quickstart](../getting-started/quickstart.md) shows how
to get one.

Set `expires_at` to a time at most 90 days from now, in RFC 3339 format
(UTC). Replace `<your password>` with your sign-in password.

```bash
curl -X POST http://localhost:3001/api/admin/admin-tokens \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ci-schema-pull",
    "grants": ["schemas:read"],
    "expires_at": "2027-03-01T00:00:00Z",
    "password": "<your password>"
  }'
```

An account with MFA sends `"mfa_code": "123456"` in place of `password`,
with the current code from its authenticator app. To limit the token to some
addresses, add `"allowed_ips": ["203.0.113.0/24"]`. A super admin can add
`"tenant_id"` to bind the token to another tenant.

The answer is `201`:

```json
{
  "id": "129c06b4-c4c6-4201-8332-d71f82f6492d",
  "tenant_id": "default",
  "owner_user_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "owner_email": "you@example.com",
  "name": "ci-schema-pull",
  "display_prefix": "H3mlnqau",
  "grants": ["schemas:read"],
  "allowed_ips": [],
  "expires_at": "2027-03-01T00:00:00Z",
  "created_at": "2026-12-19T06:08:41.993773Z",
  "last_used_at": null,
  "revoked_at": null,
  "rotated_from": null,
  "replaced_by": null,
  "token": "lyat_H3m..."
}
```

The full `token` is longer than shown here. It starts with `lyat_` and then
the `display_prefix`. Store `token` as `ADMIN_TOKEN` and `id` as `TOKEN_ID`.

</div>
</div>

![An admin token named ci-schema-pull gets one grant and a 30 day expiry, and the token is shown once with a command to try it.](./media/admin-tokens-create.mp4)

The instance keeps only a hash of the token and its short display prefix. A
lost token cannot be shown again: rotate it or create a new one.

## 2. Use it

Send the token as a bearer token. This call exports the content model:

```bash
curl http://localhost:3001/api/admin/schemas/export \
  -H "Authorization: Bearer $ADMIN_TOKEN" > schemas.yaml
```

The answer is `200`, and `schemas.yaml` holds the content model as YAML. The
file starts with `schemas:`.

In a CI job, keep the token in the CI system's secret store. A GitHub Actions
step looks like this:

```yaml
- name: Pull the content model
  env:
    ADMIN_URL: ${{ vars.ADMIN_URL }}
    ADMIN_TOKEN: ${{ secrets.LYEVE_ADMIN_TOKEN }}
  run: |
    curl -sf "$ADMIN_URL/api/admin/schemas/export" \
      -H "Authorization: Bearer $ADMIN_TOKEN" > schemas.yaml
```

## 3. See what it may not do

Call a route the token holds no grant for:

```bash
curl http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

The answer is `403`:

```json
{"code":"forbidden","error":"This token is not granted flows:read.","request_id":"75e07b547af372bba5934b518d6e3db8"}
```

Two more refusals show the limits:

- A route that takes no grant, such as `/api/admin/users`, answers `403`
  with `This route needs a signed-in session.`
- The Content API answers `401` with
  `Admin tokens are accepted on the admin API only.`

## 4. Read its request log

<div class="paths">
<div data-path="console">

1. Open **Access > Admin tokens**.
2. On the token's row, choose the log icon (**Request log of
   ci-schema-pull**).

The **Request log** panel lists each call, newest first. Its columns are
**Time**, **Method**, **Route**, **Status** and **Address**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/admin-tokens/$TOKEN_ID/requests?limit=50" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200`, with one row for each call in steps 2 and 3:

```json
{
  "data": [
    {"id": "1528e27d-dd42-4fb0-bed5-b1a7966c5fb9", "token_id": "129c06b4-c4c6-4201-8332-d71f82f6492d", "tenant_id": "default", "method": "GET", "route_pattern": "/api/admin/flows", "status": 403, "client_ip": "10.39.0.4", "created_at": "2026-12-19T06:08:42.069714Z"},
    {"id": "c0b74aa2-d1cf-4719-8b4a-cd25c662f420", "token_id": "129c06b4-c4c6-4201-8332-d71f82f6492d", "tenant_id": "default", "method": "GET", "route_pattern": "/api/admin/schemas/export", "status": 200, "client_ip": "10.39.0.4", "created_at": "2026-12-19T06:08:42.06231Z"}
  ],
  "limit": 50,
  "offset": 0,
  "total_count": 2
}
```

`total_count` is the number of rows the token has. `limit` takes 1 to 100 and
`offset` pages through the rest.

</div>
</div>

A row records the route pattern, such as `/api/admin/schemas/{name}`, not
the path with its values. A call to a path no route matches is logged with
an empty route.

## 5. Rotate it before it expires

Rotation issues a successor with the same name, grants, tenant and address
list, and a new expiry. Only the owner can rotate a token. Rotation asks for
the same password or MFA code as creation.

<div class="paths">
<div data-path="console">

1. Open **Access > Admin tokens**.
2. On the token's row, choose the rotate icon (**Rotate ci-schema-pull**).
   It shows only on your own active tokens.
3. The **Rotate ci-schema-pull** panel says until when the old token keeps
   working. Choose an expiry under **Expires**.
4. Enter **Your password**, or the **Authentication code** with MFA.
5. Choose **Rotate**.

The dialog **Rotated ci-schema-pull** shows the new token once. Copy it into
the job's secret. The old token's status turns to **Replaced**, and its
expiry moves to the date the panel named.

</div>
<div data-path="api">

Set `expires_at` to at most 90 days from now.

```bash
curl -X POST http://localhost:3001/api/admin/admin-tokens/$TOKEN_ID/rotate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"expires_at": "2027-03-15T00:00:00Z", "password": "<your password>"}'
```

The answer is `201`, with the same fields as creation. These fields tell the
new token from the old one:

```json
{
  "id": "cc0303b3-d182-4612-9d30-f080a6ad99f7",
  "display_prefix": "9ZiGr8il",
  "expires_at": "2027-03-15T00:00:00Z",
  "rotated_from": "129c06b4-c4c6-4201-8332-d71f82f6492d",
  "token": "lyat_9Zi..."
}
```

`rotated_from` is the old token's `id`. The new `token` is shown once.

</div>
</div>

The old token keeps working for seven days, or until its own expiry if that
comes first. A job can switch to the new token without a gap. A revoked or
expired token cannot be rotated: that answers `409` with
`A revoked or expired admin token cannot be rotated.`

## 6. Revoke it

<div class="paths">
<div data-path="console">

1. Open **Access > Admin tokens**.
2. On the token's row, choose the revoke icon (**Revoke ci-schema-pull**).
3. The dialog asks **Revoke token ci-schema-pull (lyat_H3mlnqau)?**, with the
   token's prefix. Choose **Revoke**.

The token's status turns to **Revoked**.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/admin-tokens/$TOKEN_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. A token that is already revoked answers
`409` with `This admin token is already revoked.`

</div>
</div>

From then on, a call with the token answers `401` with
`This admin token has been revoked.` A revoked token stays in the list with
its request log. The owner or a super admin can revoke a token.

## How a token is checked

- **It acts for its owner.** The owner's account is read again on every
  request. The token answers `401` when the owner is deleted, disabled, past
  their account expiry or erased. It also answers `401` when the owner no
  longer holds `admin` or `super_admin` in the token's tenant. Signing out or
  changing the owner's password does not end a token.
- **It never carries `super_admin`.** An owner who is a super admin acts
  through the token as an admin of its tenant. Routes that need `super_admin`
  refuse every token.
- **It is bound to one tenant.** A request whose `X-Tenant-ID` header names
  another tenant is refused with `403`, whoever the owner is. Sending no
  `X-Tenant-ID` is the normal case.
- **Addresses.** A bare address is stored as a one-address range, so
  `127.0.0.1` becomes `127.0.0.1/32`. A list holds at most 100 entries, and
  an empty list allows any address. The address checked is the connection's
  peer. When the peer is in `TRUSTED_PROXIES`, the forwarded address is
  checked instead. Behind a load balancer or reverse proxy, set
  `TRUSTED_PROXIES`, or every request appears to come from the proxy.
- **Logging.** Every request made with a token writes one row, refused ones
  included. Under heavy load some rows can be dropped, and they are counted.
  Such a row has status `0`, an empty method and the route `dropped:<n>`,
  where `n` is the number of requests not logged. Rows older than 90 days
  are deleted.
- **Last used** is updated at most once a minute.
- **Audit log.** It records each creation, rotation and revocation as
  `admin_token.create`, `admin_token.rotate` and `admin_token.revoke`.

## Grants

A grant names one kind of work. The catalog is closed: a token asking for a
name outside it is refused at creation.

| Grant | What it opens |
|---|---|
| `content:read` | Read content entries, their revisions, comments, relationships and releases, the content activity log and how much content history stores. The content history settings take a signed-in session. |
| `content:write` | Create, update, publish, schedule and delete content entries, and work their comments, relationships and releases. |
| `media:read` | List, search and download media files. |
| `media:write` | Upload, import, edit and delete media files. |
| `schemas:read` | Read content type definitions, their row counts and the schema export. |
| `flows:read` | Read flows and their runs. |
| `flows:write` | Create, change, publish, disable, run and delete flows. |
| `webhooks:read` | Read webhooks, incoming webhooks, deliveries and dead letters. |
| `webhooks:write` | Send a test delivery, retry a delivery, change a webhook's retry settings, and replay, dismiss and delete dead letters. Creating, changing and deleting a webhook take a super admin, so no token can. |
| `jobs:read` | Read scheduled jobs and their runs. |
| `jobs:write` | Create, change, trigger, enable, disable and delete scheduled jobs. |
| `logs:read` | Read and export the instance logs. |
| `audit:read` | Read and export the audit log. |

Each grant opens routes of one feature. Where that feature is not running,
the grant opens nothing. For example, `webhooks:read` does nothing without
[webhooks](../features/webhooks.md). `audit:read` does nothing without a
license that carries the [audit log](../features/audit-log.md).

To see the routes each grant opens on your instance:

- In the console, open **Routes** under a group in the **New admin token**
  panel. A group that opens nothing says **No routes use these grants yet.**
- With the API, call `GET /api/admin/admin-tokens/grants` with a session
  token.
- The admin OpenAPI document marks each route with an `x-admin-grant`
  extension.

## What never takes a token

Whatever grants a token holds, two kinds of route serve only a signed-in
person: a route that declares no grant, and a route that needs `super_admin`.
That covers:

- **Who can get in.** Users and their roles, tenant memberships, access rules,
  API keys, admin tokens themselves, MFA, account links, and the OAuth, SAML
  and SCIM providers.
- **What the install is.** The license, the configuration and a feature's
  configuration.
- **Destruction across tenants.** Schema import, and deleting, archiving and
  restoring a tenant.
- **Personal data in bulk.** Privacy export and erasure.
- **Process internals.** The profiling routes and the garbage collector
  settings.

Run those as a signed-in person, in the console or with a session token. For
schema import, see
[keep the content model and flows in git](schema-and-flows-as-code.md).

## Refusals

A `401` means the token itself is not usable. A `403` means the token is fine
and this request is not one it may make.

<details>
<summary>Every refusal a token can meet</summary>

| Status | Message | Meaning |
|---|---|---|
| `401` | `This admin token is not valid.` | No such token: mistyped, or never issued here. |
| `401` | `This admin token has expired.` | Past its expiry. Rotate before it lapses. |
| `401` | `This admin token has been revoked.` | Revoked in the console or through the API. |
| `401` | `The owner of this admin token can no longer use it.` | The owner is deleted, disabled, expired or erased, or no longer an admin of the token's tenant. |
| `401` | `Admin tokens are accepted on the admin API only.` | Sent to the Content API or a public route. |
| `403` | `This route needs a signed-in session.` | The route declares no grant. |
| `403` | `This token is not granted <grant>.` | The route needs a grant the token does not hold. |
| `403` | `An admin token acts only in the tenant it was issued for.` | `X-Tenant-ID` names another tenant. |
| `403` | `This admin token is not allowed from this address.` | The client address is outside the token's list. |
| `404` | `not found` | No route matches the path. |

</details>

<details>
<summary>Why creating or rotating can fail</summary>

| Status | When |
|---|---|
| `403` | The password or MFA code is missing or wrong, or the MFA code was already used once. |
| `403` | The account's only second factor is a passkey. |
| `403` | You are not an admin of the token's tenant, or you name another tenant without being a super admin. |
| `403` | You rotate a token you do not own. |
| `409` | You rotate a revoked or expired token. |
| `429` | Too many wrong passwords or codes. The account's sign-in lockout applies here too. |
| `422` | No name, no grants, a grant outside the catalog, or no expiry. |
| `422` | An expiry in the past or more than 90 days away. |
| `422` | More than 100 addresses, or an address entry that is not an IP address or CIDR range. |

</details>

## API keys with an admin role

The Admin API refuses an API key that holds `admin` or `super_admin`. It
answers `401` with
`API keys with an admin role are not accepted on the admin API. Use an admin token.`
The answer carries a `Link` header with `rel="deprecation"` that points at
this page. The instance logs the key's id, its tenant and the route, at most
once an hour per key. Use that log line to find the automation still sending
one, and move it to an admin token.

## Next

- [Harden your instance](secure-your-instance.md): the settings a production
  instance needs.
- [Roles and permissions](../guides/user/roles-and-permissions.md): which
  credential fits which job.
- [API keys](../features/api-keys.md): the credential for the Content API.
