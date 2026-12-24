---
title: SCIM provisioning
description: Let Azure AD, Okta or another directory create, update and remove LyEve users and groups over SCIM 2.0. Access then follows your directory.
sidebar:
  order: 63
covers:
  console: ["/admin/settings/scim"]
  api:
    - "DELETE /api/admin/scim/providers/{id}"
    - "DELETE /api/v1/scim/v2/Groups/{id}"
    - "DELETE /api/v1/scim/v2/Users/{id}"
    - "GET /api/admin/scim/providers"
    - "GET /api/admin/scim/providers/{id}"
    - "GET /api/v1/scim/v2/Groups"
    - "GET /api/v1/scim/v2/Groups/{id}"
    - "GET /api/v1/scim/v2/ResourceTypes"
    - "GET /api/v1/scim/v2/Schemas"
    - "GET /api/v1/scim/v2/ServiceProviderConfig"
    - "GET /api/v1/scim/v2/Users"
    - "GET /api/v1/scim/v2/Users/{id}"
    - "PATCH /api/v1/scim/v2/Groups/{id}"
    - "PATCH /api/v1/scim/v2/Users/{id}"
    - "POST /api/admin/scim/providers"
    - "POST /api/admin/scim/providers/{id}/rotate"
    - "POST /api/v1/scim/v2/Groups"
    - "POST /api/v1/scim/v2/Users"
    - "PUT /api/v1/scim/v2/Groups/{id}"
    - "PUT /api/v1/scim/v2/Users/{id}"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `scim` feature. See [pricing](https://lyeve.com/pricing/).

SCIM provisioning lets your identity provider manage LyEve users for you.
SCIM 2.0 is the standard that Azure AD, Okta and other directories use for
this. When someone joins, changes or leaves in the directory, the directory
calls LyEve, and nobody has to open LyEve Console. SCIM signs nobody in. Pair it with
[SAML single sign-on](saml-sso.md), so the people your directory provisions
are the people who can sign in.

:::tip[Best for]
- **Onboarding without tickets.** A new hire assigned to the LyEve app in your
  directory gets an account at their first SAML sign-in, with no ticket and
  no invitation.
- **Offboarding from one place.** A user the directory deactivates or removes
  is refused at SAML sign-in, password reset and magic link from that moment.
  Their sessions end. With `"deprovision_action": "delete"`, a user the
  directory deletes loses their LyEve account. An account that holds `admin`
  or `super_admin` is the exception: the directory never adopts, disables or
  deletes it, so offboard it in LyEve.
- **Several directories on one instance.** Each connection has its own token
  and sees only the users and groups it created.
:::

:::note[Use something else when]
- You only need sign-in through your provider, and accounts can be created at
  first sign-in. [SAML](saml-sso.md) and [OAuth](oauth-sign-in.md) both do
  that on their own.
:::

## In the console

Open **Access > SCIM provisioning**. Under **Where the directory sends its
requests**, the page shows the base path to give your directory,
`/api/v1/scim/v2`, with **Copy base path**. Under **Connections**, each
connection shows its name, **Enabled**, and in **Deprovisioned accounts are**
what happens to an account the directory removes. The refresh button on a
connection replaces its token, and the trash button removes the connection.
Only a super admin sees these buttons and **New connection**. An admin sees
the list alone.

A connection is linked to a [SAML provider](saml-sso.md) when it is created,
as [Link a connection to SAML](#link-a-connection-to-saml) shows. No route
changes the link later, so to change it, create a new connection and remove
the old one.

![Access > SCIM provisioning with the base path and two connections, one that disables removed accounts and one that deletes them.](images/scim-provisioning.png)

## How it works

| Part | What it is |
|---|---|
| Connection | A name, a bearer token and what a delete does. A super admin creates it in LyEve. The bearer token is the secret your directory sends on every call. |
| SCIM base URL | `https://<your instance>/api/v1/scim/v2` on the Content API. The directory calls it with the token. |
| Account | A provisioned user gets a LyEve account at their first SAML sign-in through the linked provider, with `editor` when no other role is given. |
| Group | Stored with its members, so the directory can read it back. A group does not grant a role in LyEve. |

What you can rely on:

- Each connection authenticates with its own bearer token, and sees only the
  users and groups it created.
- A connection belongs to the tenant it was created in, and everything it
  provisions lands in that tenant. An account it creates belongs to that
  tenant alone, so an address another tenant holds is a separate account
  there. See
  [accounts a tenant's provider creates](../integrations/oauth-sso.md#accounts-a-tenants-provider-creates).
- Deactivating a user (`"active": false`) or removing one disables the account
  and ends its sessions at once, whatever the tenant's
  [sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider)
  says. This is the way to remove access immediately. Reactivating the user
  enables the account again.
- A SAML sign-in through a connection never signs in an account that holds
  `super_admin`.
- LyEve stores a hash of each token, never the token.
- A SCIM `password` attribute is never stored.
- A user whose address already has an account is linked to that account, unless the account holds `admin` or `super_admin` in any tenant.
  Then the create answers `409` with `scimType` `uniqueness`, the same answer
  as any duplicate, and nothing is stored. An account is linked to one
  directory user at most.
- The directory never deactivates, reactivates or deletes an account that
  holds `admin` or `super_admin`, including one promoted after it was linked.
  A change to `active` answers `409`. So does a delete, unless the connection
  has `deprovision_on_delete` off. The directory's copy of the user stays as
  it was.

## Turn it on

1. Run with a license that carries `scim`. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).
2. Restart the instance.
3. Create a connection in the console or with the API below.
4. In your identity provider, set the SCIM base URL to your instance's
   address followed by the base path, such as
   `https://lyeve.example.com/api/v1/scim/v2`.
5. Set the identity provider's token to the bearer token you gave the
   connection.

## Try it

Sign in as a super admin. Make a long random token first, in the shell that
runs the directory calls below. The token is any string of at least 32
characters, and you choose it:

```bash
SCIM_TOKEN=$(openssl rand -hex 32)
echo "$SCIM_TOKEN"
```

The shell prints 64 hexadecimal characters. Keep them, because LyEve stores
only a hash of the token and cannot show it to you again.

Create a connection with that token:

<div class="paths">
<div data-path="console">

1. Open **Access > SCIM provisioning** and choose **New connection**. A panel
   titled **New connection** opens.
2. Enter `azure-ad` in **Name**. The name only labels the connection on this
   screen, and no two connections on the instance can share one.
3. Paste the token into **Bearer token**.
4. Under **When the directory removes somebody**, leave **Disable the
   account**.
5. Enter your own sign-in password in **Your password**, which confirms it
   is you. With two-factor authentication on your account, the field reads
   **Authentication code** and takes the current code from your
   authenticator app. **Create** stays off while the field is empty.
6. Choose **Create**. The page says **Created azure-ad**, and the connection
   shows in the list.

A wrong answer keeps the panel open with its reason under the field, such as
**That password is not right.**

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

1. Create the connection:

   ```bash
   curl -X POST http://localhost:3001/api/admin/scim/providers \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "azure-ad", "bearer_token": "'"$SCIM_TOKEN"'", "current_password": "<your password>"}'
   ```

   `current_password` is your own sign-in password, which confirms it is
   you. The route also reads it from `password`. If your account has
   two-factor authentication, send the current code from your authenticator
   app as `mfa_code` instead.

   The answer is `201`:

   ```json
   {
     "bearer_token": "2adce3b6...",
     "provider": {
       "id": "1a7ab8b2-4544-477c-baca-8b2e81ab9386",
       "name": "azure-ad",
       "enabled": true,
       "tenant_id": "default",
       "attribute_map": { "userName": "userName", "displayName": "displayName", "externalId": "externalId", "active": "active", "groups": "groups" },
       "deprovision_on_delete": true,
       "deprovision_action": "disable",
       "created_at": "2026-12-18T09:05:46.327657621Z",
       "updated_at": "2026-12-18T09:05:46.327657621Z"
     }
   }
   ```

   `bearer_token` is the token you sent, in full. This is the only answer
   that returns it. `provider` holds the settings described in
   [Connection settings](#connection-settings).

2. Copy `provider.id` into `PROVIDER_ID`. The rotate and remove steps below
   use it.

</div>
</div>

The next steps are the calls your directory makes. They are the same on both
paths.

1. Read what the server supports. Discovery needs no token:

   ```bash
   curl http://localhost:3002/api/v1/scim/v2/ServiceProviderConfig
   ```

   The answer uses the `application/scim+json` content type. These are the
   fields that say what is supported:

   ```json
   {
     "patch": { "supported": true },
     "bulk": { "supported": false, "maxOperations": 0, "maxPayloadSize": 0 },
     "filter": { "supported": true, "maxResults": 200 },
     "changePassword": { "supported": false },
     "sort": { "supported": false },
     "etag": { "supported": false }
   }
   ```

   It also names the bearer token as the only way to authenticate.

2. Create a user the way a directory does:

   ```bash
   curl -X POST http://localhost:3002/api/v1/scim/v2/Users \
     -H "Authorization: Bearer $SCIM_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
       "userName": "ada@example.com",
       "active": true,
       "emails": [{"value": "ada@example.com", "primary": true}]
     }'
   ```

   The answer is `201` with the SCIM user:

   ```json
   {
     "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
     "id": "66986511-dd27-4ac3-bde1-ad70377e6f3c",
     "userName": "ada@example.com",
     "displayName": "ada@example.com",
     "active": true,
     "emails": [{ "value": "ada@example.com", "type": "work", "primary": true }],
     "meta": {
       "resourceType": "User",
       "created": "2026-12-18T09:05:46.348161476Z",
       "lastModified": "2026-12-18T09:05:46.348161476Z",
       "location": "/api/v1/scim/v2/Users/66986511-dd27-4ac3-bde1-ad70377e6f3c",
       "version": "20261218090546"
     }
   }
   ```

   `id` is the user's SCIM id, which the directory uses in later calls. With
   no `displayName` sent, the user name stands in for it. A directory that
   sends `application/scim+json` gets the same answer. The user has no LyEve
   account yet. It gets one at its first SAML sign-in, as
   [Link a connection to SAML](#link-a-connection-to-saml) explains.

3. Find the user by name:

   ```bash
   curl "http://localhost:3002/api/v1/scim/v2/Users?filter=userName%20eq%20%22ada%40example.com%22" \
     -H "Authorization: Bearer $SCIM_TOKEN"
   ```

   The answer is a SCIM list with one match:

   ```json
   {
     "schemas": ["urn:ietf:params:scim:api:messages:2.0:ListResponse"],
     "totalResults": 1,
     "startIndex": 1,
     "itemsPerPage": 100,
     "Resources": [
       {
         "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
         "id": "66986511-dd27-4ac3-bde1-ad70377e6f3c",
         "userName": "ada@example.com",
         "displayName": "ada@example.com",
         "active": true,
         "emails": [{ "value": "ada@example.com", "type": "work", "primary": true }],
         "meta": {
           "resourceType": "User",
           "created": "2026-12-18T09:05:46.348161Z",
           "lastModified": "2026-12-18T09:05:46.348161Z",
           "location": "/api/v1/scim/v2/Users/66986511-dd27-4ac3-bde1-ad70377e6f3c",
           "version": "20261218090546"
         }
       }
     ]
   }
   ```

   `itemsPerPage` is the page size asked for, 100 when the call sets no
   `count`.

4. Call with the wrong token to see the refusal:

   ```bash
   curl http://localhost:3002/api/v1/scim/v2/Users \
     -H "Authorization: Bearer wrong"
   ```

   The answer is `401` in the SCIM error shape:

   ```json
   { "schemas": ["urn:ietf:params:scim:api:messages:2.0:Error"], "detail": "invalid provider credentials", "status": 401, "scimType": "sensitive" }
   ```

## Connection settings

| Field | Meaning | Default |
|---|---|---|
| `name` | A name for the connection, unique on the instance. A name in use answers `409` | required |
| `bearer_token` | The token the directory sends as `Authorization: Bearer <token>`, at least 32 characters | required |
| `saml_provider_id` | The [SAML provider](saml-sso.md) the same directory signs users in through | none |
| `attribute_map` | Which SCIM attributes feed `userName`, `displayName`, `externalId`, `active` and `groups` | each attribute maps to itself |
| `deprovision_action` | What a SCIM delete does: `disable` disables the account and ends its sessions, and keeps its roles so reactivating the user restores them. `delete` removes the LyEve account. Any other value answers `400` | `disable` |
| `deprovision_on_delete` | `false` makes a SCIM delete remove only the directory's copy of the user and leave the LyEve account as it is. A deactivation (`"active": false`) still disables the account. The console always sends `true` | `true` |

With `saml_provider_id` set, the first SAML sign-in of a provisioned user
creates their LyEve account.

## Link a connection to SAML

The link is set only when the connection is created. To link a connection
that exists, create a new one with the link under another name, then remove
the old one. The steps below name the new connection `okta-directory`.

<div class="paths">
<div data-path="console">

1. On **Access > SCIM provisioning**, choose **New connection**.
2. Enter `okta-directory` in **Name**. Paste a new token into **Bearer
   token**, not the one another connection uses.
3. Under **SAML provider**, choose the provider your directory signs users in
   through. The list shows the providers set up on **Access > SAML SSO**. The
   field shows only while SAML SSO is turned on.
4. Choose **Create**. The page says **Created okta-directory**.

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. Give each connection a token of
its own, because the token is how LyEve tells connections apart.

1. Make a token for this connection:

   ```bash
   OKTA_SCIM_TOKEN=$(openssl rand -hex 32)
   ```

2. Find the SAML provider's id and copy it into `SAML_ID`. Here the provider
   is named `okta`:

   ```bash
   SAML_ID=$(curl -s http://localhost:3001/api/admin/saml-providers \
     -H "Authorization: Bearer $TOKEN" \
     | jq -r '.data[] | select(.name == "okta") | .id')
   ```

3. Create the connection with the link:

   ```bash
   curl -X POST http://localhost:3001/api/admin/scim/providers \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "okta-directory", "bearer_token": "'"$OKTA_SCIM_TOKEN"'", "saml_provider_id": "'"$SAML_ID"'", "current_password": "<your password>"}'
   ```

   The answer is `201`, in the same shape as a connection without the link,
   and `provider.saml_provider_id` holds the id:

   ```json
   {
     "bearer_token": "afcdc2ff...",
     "provider": {
       "id": "301e93aa-32c9-4034-b8bd-e7004ad853e8",
       "name": "okta-directory",
       "saml_provider_id": "2c104da1-367d-4583-9d1d-44106652f111",
       "deprovision_action": "disable"
     }
   }
   ```

   The provider also carries `enabled`, `tenant_id`, `attribute_map`,
   `deprovision_on_delete` and its two timestamps.

</div>
</div>

A user the directory then creates has no LyEve account until they first sign
in through that provider. That sign-in creates the account with `editor`.

## Rotate the token

<div class="paths">
<div data-path="console">

1. On **Access > SCIM provisioning**, choose the refresh button on the
   connection. A panel titled **Rotate the token for azure-ad** opens.
2. Paste a new token of at least 32 characters into **New bearer token**.
3. Enter your own sign-in password in **Your password**, or the current
   code in **Authentication code** when your account has two-factor
   authentication.
4. Choose **Save**. The page says **Rotated the token for azure-ad**.

</div>
<div data-path="api">

1. Make the new token, at least 32 characters, as for a new connection:

   ```bash
   NEW_SCIM_TOKEN=$(openssl rand -hex 32)
   ```

2. Send it:

   ```bash
   curl -X POST http://localhost:3001/api/admin/scim/providers/$PROVIDER_ID/rotate \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"new_token": "'"$NEW_SCIM_TOKEN"'", "current_password": "<your password>"}'
   ```

   As for a new connection, `current_password` or `mfa_code` confirms it is
   you.

   The answer is `200` and returns the new token in full:

   ```json
   { "bearer_token": "1a581b41..." }
   ```

</div>
</div>

The old token stops working at once, so update the identity provider right
after.

## Remove a connection

<div class="paths">
<div data-path="console">

1. On **Access > SCIM provisioning**, choose the trash button on the
   connection. The dialog asks **Delete SCIM connection azure-ad?**
2. Choose **Delete**. The page says **azure-ad deleted.**

Accounts the connection already created are left as they are.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/scim/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`. Accounts it already created are left as they are.

</div>
</div>

From then on the directory's calls with that token answer `401`.

## What the directory calls

The directory authenticates every call except discovery with its bearer
token. Responses use the `application/scim+json` content type and the SCIM 2.0
shapes. Lists take `filter`, `startIndex` and `count`. `count` defaults to 100
and is capped at 200. Filters accept `eq`, `ne`, `co`, `sw`, `ew`, `gt`, `ge`,
`lt`, `le` and `pr`.

<details>
<summary>SCIM routes</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/scim/v2/ServiceProviderConfig` | What this server supports. No token |
| `GET` | `/api/v1/scim/v2/Schemas` | The resource schemas. No token |
| `GET` | `/api/v1/scim/v2/ResourceTypes` | The resource types. No token |
| `GET` | `/api/v1/scim/v2/Users` | List users |
| `POST` | `/api/v1/scim/v2/Users` | Create a user. `201` |
| `GET` | `/api/v1/scim/v2/Users/{id}` | Read a user |
| `PUT` | `/api/v1/scim/v2/Users/{id}` | Replace a user |
| `PATCH` | `/api/v1/scim/v2/Users/{id}` | Change part of a user |
| `DELETE` | `/api/v1/scim/v2/Users/{id}` | Remove a user. `204` |
| `GET` | `/api/v1/scim/v2/Groups` | List groups |
| `POST` | `/api/v1/scim/v2/Groups` | Create a group |
| `GET` | `/api/v1/scim/v2/Groups/{id}` | Read a group |
| `PUT` | `/api/v1/scim/v2/Groups/{id}` | Replace a group |
| `PATCH` | `/api/v1/scim/v2/Groups/{id}` | Add or remove members |
| `DELETE` | `/api/v1/scim/v2/Groups/{id}` | Delete a group |

A group read carries `members` unless the request leaves them out. An
`attributes` list that does not name `members` leaves them out, and so does
an `excludedAttributes` list that names it. When a request sends both lists,
`attributes` decides.

</details>

## Manage connections

These routes take a signed-in session. An admin token is refused on them with
`403`.

<details>
<summary>Connection routes</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/scim/providers` | `admin` | List connections, paginated. `q` keeps the connections whose name contains it, without regard to case, as plain text and never as a SCIM filter. One over 200 characters answers `400` |
| `POST` | `/api/admin/scim/providers` | `super_admin` | Create a connection once `current_password` or `mfa_code` confirms it is you. `201` |
| `GET` | `/api/admin/scim/providers/{id}` | `admin` | Read a connection |
| `DELETE` | `/api/admin/scim/providers/{id}` | `super_admin` | Remove a connection. `204` |
| `POST` | `/api/admin/scim/providers/{id}/rotate` | `super_admin` | Replace the token once `current_password` or `mfa_code` confirms it is you |

</details>

If you set `LYEVE_PLUGINS`, include `scim` in it.

## Errors

Errors on the SCIM routes come back in the SCIM error shape, with `status` and
`detail`. The `415` comes back as `{"error": "..."}`, because it is refused
before SCIM reads the request.

| Status | Message | Cause |
|---|---|---|
| `400` | `userName is required` | A user was created or replaced without `userName`. |
| `401` | `invalid provider credentials` | The directory sent no token or an unknown one. |
| `404` | `user not found` | The user does not exist, or another connection created it. |
| `409` | `user already exists` | Another user holds the same identity, the address belongs to an account that holds `admin` or `super_admin`, or another directory user already links that account. |
| `409` | `the user's account is one the directory cannot manage` | The change would deactivate, reactivate or delete an account that holds `admin` or `super_admin`. |
| `409` | `the user's account cannot be reactivated or deleted until its erasure is complete` | The user's LyEve account is being erased. Send the change again once the erasure finishes. |
| `503` | `the user's account changed during the request` | A sign-in linked the user to a LyEve account while the request ran. Send the request again. |
| `415` | `unsupported media type, expected application/json or multipart/form-data` | The body is not `application/json`, `multipart/form-data` or `application/scim+json`, such as `text/plain`. |

<details>
<summary>Errors from the connection routes</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `name is required` or `bearer_token is required` | A connection field is missing. |
| `400` | `new_token is required` | A rotation had no new token. |
| `400` | `bearer_token must be at least 32 characters` | A new connection's token is shorter than 32 characters. |
| `400` | `new_token must be at least 32 characters` | A rotation's new token is shorter than 32 characters. |
| `400` | `invalid saml_provider_id` | The id is not a UUID. |
| `400` | `deprovision_action must be disable or delete` | A connection named another action. |
| `400` | `q is longer than 200 characters` | The list search is over 200 characters. |
| `403` | `This route needs a signed-in session.` | The call used an admin token instead of a signed-in session. |
| `403` | `password is required to confirm this change.` | A create or a rotation without `current_password` or `password`. |
| `403` | `The password is not valid.` | The password is not your sign-in password. |
| `403` | `mfa_code is required: this account has MFA enrolled.` | Your account has two-factor authentication, and the body carries no `mfa_code`. |
| `409` | `failed to create provider` | Another connection on the instance already has that name. |
| `404` | `provider not found` | No connection with that id in the tenant. |
| `404` | `The requested endpoint does not exist.` | The instance started without a license that carries `scim`. |
| `402` | `payment_required` | The license stopped carrying `scim` while the instance was running. |

</details>

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [SAML single sign-on](saml-sso.md): sign provisioned users in.
- [Roles and permissions](../guides/user/roles-and-permissions.md): what the
  `editor` role a new account gets may do.
