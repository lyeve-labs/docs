---
title: Users, roles and permissions
description: Create accounts, choose each person's role and see what every role may do. Choose the right credential for a person, an app, a script or a service.
sidebar:
  order: 5
---

Every request LyEve receives answers one question first: may this caller do
this? For a person, the answer comes from their **role**. A role is a name
stored on the account, such as `editor`. For content, the answer also needs
an [access rule](../../features/access-rules.md): a rule that says which
actions one role may take on one content type or flow. For a program, the
answer comes from the credential it holds.

This page says which credential to use, what each role may do, and how to
manage accounts.

## Which credential do I need?

| Who is calling | Use | Sent as | Home page |
|---|---|---|---|
| A person in LyEve Console, or code acting for them | A session from signing in | The console's cookie, or `Authorization: Bearer <token>` | [Quickstart](../../getting-started/quickstart.md) |
| A site or app reading content | An API key with a role and scopes | `X-API-Key: ly_...` | [API keys](../../features/api-keys.md) |
| A script or CI job on the Admin API | An admin token with grants | `Authorization: Bearer lyat_...` | [Admin tokens](../../how-to/admin-tokens.md) |
| A service checking who a caller is | The public key, to verify a session token | `GET /.well-known/jwks.json` | [Validate tokens](../../integrations/validate-tokens-jwks.md) |

A scope limits what an API key may call. A grant limits what an admin token
may call. People can also sign in through an identity provider or a magic
link. See [sign-in options](../../integrations/oauth-sso.md).

## Roles

LyEve Console offers four built-in roles. A **tenant** is one customer,
brand or site on a shared instance, and every account belongs to one.

| Role | Reach | What it may do |
|---|---|---|
| `super_admin` | Every tenant | Everything: users and their roles, access rules, sign-in providers, API keys in the console, the license, tenants and every setting. Never limited by an access rule. |
| `admin` | Its own tenant | Runs the tenant in the console: content types, content, media, flows and its own admin tokens. It can also manage API keys through the Admin API. It reads and writes every content type until an access rule names `admin`. From then on that rule decides. |
| `editor` | Its own tenant | Reads and writes entries through the Content API, only where an access rule allows the action. |
| `viewer` | Its own tenant | Reads entries through the Content API, only where an access rule allows it. The console offers it for accounts and keys that only read. |

Any other role name is yours to define. It opens no admin route on its own.
It reaches content only through the access rules written for it. Like
`viewer`, it can read entries through the Content API but not write them.

:::caution
A fresh install has no access rules. Admins and super admins read and write
every content type. An `editor`, a `viewer` or a role of your own reaches
none. Write rules before you hand out accounts. Give `admin` a rule on any
content type an admin should not read and write in full. See
[access rules](../../features/access-rules.md#try-it).
:::

## Manage users

Only a super admin manages accounts. Do it in the console, or through the
Admin API with a token from signing in. An account can also belong to other
tenants through a **membership**, which holds its own roles. So one person can
be an `editor` in one tenant and an `admin` in another.

<div class="paths">
<div data-path="console">

Open **Access > Users**. The list shows each account with its roles and the
day it was created. The role filters above the list (**All**, **viewer**,
**editor**, **admin**, **super_admin**) narrow it.

![Access > Users: each account with its roles and creation date, filters by role and a New user button.](images/users.png)

To create an editor:

1. Choose **New user**. The **New user** drawer opens.
2. Enter `sam@example.com` in **Email**.
3. Enter a password in **Password**. The console sends the new account no
   email, so give the person their password yourself.
4. If the engine runs more than one tenant, choose the account's tenant in
   **Tenant**. The account signs in to that tenant only. With one tenant, the
   form has no **Tenant** field.
5. Under **Roles**, untick **Viewer**, which is ticked already, and tick
   **Editor**. Each role shows one line on what it may do. The custom roles
   your access rules name appear after the four built-in ones.
6. Choose **Create**.

   ![The New user drawer with Email, Password and the Roles list, Editor ticked.](images/new-user-drawer.png)

A message confirms the account and names the address the person signs in
at, such as `http://localhost:8080/login`. For a tenant other than `default`,
the address ends in `?tenant=<slug>`, which fills in the tenant on the sign-in
form. The account appears in the list with its roles.

A new user created with no role ticked gets **Viewer**. Only an admin or a
super admin can open **Content** and **Media** in the console. When the
engine refuses the email address, the form marks **Email**.

To change roles later, choose the pencil button on the account's row, change
the ticks, and choose **Save**. Saving keeps a custom role the account holds.

</div>
<div data-path="api">

| Method | Path | Does |
|---|---|---|
| `GET` | `/api/admin/users` | List users. Filter with `q` (part of the email address) and `role`, and page with `limit` (default 25, at most 200) and `offset`. |
| `POST` | `/api/admin/users` | Create a user: `email`, `password`, `roles`. Answers `201`. `roles` is required and names at least one role. |
| `PUT` | `/api/admin/users/{id}/roles` | Replace a user's roles: `{"roles": [...]}`. An empty list answers `400`. |
| `PUT` | `/api/admin/users/{id}/state` | Disable or enable a user, or set an account expiry: `disabled`, `expires_at`. Only the fields you send change. |
| `PUT` | `/api/admin/users/{id}/password` | Set a new password: `password`. It has to meet the password policy, and every session the user held ends. The account's passkeys are removed too, unless you send `"remove_passkeys": false`. |
| `DELETE` | `/api/admin/users/{id}` | Delete a user. Answers `204`. |
| `GET` | `/api/admin/users/{id}/memberships` | List the tenants a user belongs to, home tenant first. |
| `PUT` | `/api/admin/users/{id}/memberships` | Give a user membership of a tenant: `tenant_id` (the tenant's slug) and `roles`. |
| `DELETE` | `/api/admin/users/{id}/memberships/{tenant}` | Remove a membership. Answers `204`. The home tenant answers `409`. |

Create an editor. `$TOKEN` holds the `token` from signing in as a super
admin, as in the [Quickstart](../../getting-started/quickstart.md):

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "sam@example.com", "password": "Editor-Account-2026", "roles": ["editor"]}'
```

The answer is `201` with the new account. Keep its `id`, because every other
route on this account takes it:

```json
{"created_at":"2026-12-19T07:30:53.018706Z","disabled":false,"email":"sam@example.com","id":"d29b4424-b880-4332-a6bb-85c2536f7bf8","roles":["editor"],"tenant_id":"default","tenant_local":false}
```

A request with no `roles`, or an empty list, creates nothing. There is no
default role. The answer is `422`:

```json
{"error":"The field roles is required.","code":"VALIDATION_REQUIRED","request_id":"cb433764ba9bf74f342ab1508bcfef20"}
```

An email address that already has an account answers `409` with the code
`AUTH_USER_CREATE_FAILED`.

</div>
</div>

The password must meet the policy. By default it has at least 12 characters,
an upper-case letter, a lower-case letter and a digit, and it is not a common
password. A password that is too short answers `422` with
`Password must be at least 12 characters.`

A free install holds three admin seats. An admin seat is an account with the
`admin` or `super_admin` role, counted across every tenant. Creating a fourth,
or giving a fourth account one of those roles, answers `402` with
`"error": "cap_exceeded"` until a license is in force. Access rules cover
three roles until a license carries `rbac-pro`. See
[licensing and tiers](../../concepts/licensing-and-tiers.md#what-runs-free).

## `super_admin` and the tenant boundary

On an instance with several tenants, the difference between `admin` and
`super_admin` is the most important boundary.

- An `admin` works only inside the tenant its session belongs to. An
  `X-Tenant-ID` header has no effect on its requests.
- A `super_admin` may act in any tenant by sending `X-Tenant-ID` with the
  tenant's slug. A slug that names no tenant answers `404` with
  `{"error":"tenant not found"}`.
- Deleting a tenant, managing users, writing access rules and configuring
  sign-in providers take `super_admin`.

Treat `super_admin` like root and give it to as few people as possible. See
[tenants](../../features/tenants.md).

## How access is checked

![Access > Permissions: rules by role, with create, read, update, delete and activate for each content type or flow, and how the engine reads the rules.](images/permissions.png)

Every request goes through the same steps, in order:

1. **Who is calling.** The session, the API key or the admin token becomes a
   caller. No valid credential answers `401`.
2. **The route's role.** Each route is public, open to any signed-in caller,
   limited to `admin` and `super_admin`, or limited to `super_admin` alone.
   The Content API's writes are limited to `editor`, `admin` and
   `super_admin`. A caller without the role gets `403`.
3. **The tenant.** The request is held to the caller's tenant, or to the
   tenant a `super_admin` named.
4. **The credential's own limits.** An API key needs the scope the route
   needs. An admin token needs the grant the route declares.
5. **The access rule.** The Content API, the console's content screens, flows
   and reviews check the caller's roles against the access rules. One role
   with a rule that allows the action is enough. An admin needs a rule only
   once a rule names `admin` on that content type or flow. A super admin
   never needs one. An API key is judged by the roles it carries, so a key
   with no role reads no content.

`401` means "I do not know who you are": fix the credential. `403` means "I
know who you are, and you may not do this": fix the role, the rule, the scope
or the grant.

## Practical guidance

- **Grant the narrowest role that works.** Keep `super_admin` for the people
  who need every tenant.
- **Write access rules before you add editors.** Without a rule, an editor can
  sign in and reach no content.
- **Give programs their own credential.** A key or a token is logged and
  revoked on its own. A shared account is neither.
- **Set an expiry on every key and token.** A credential that has to be
  rotated cannot linger forgotten.

## Related pages

- [Access rules](../../features/access-rules.md): write and combine rules.
- [API keys](../../features/api-keys.md): credentials for the Content API.
- [Admin tokens](../../how-to/admin-tokens.md): credentials for scripts on the
  Admin API.
- [Harden your instance](../../how-to/secure-your-instance.md): the settings a
  production instance needs.
