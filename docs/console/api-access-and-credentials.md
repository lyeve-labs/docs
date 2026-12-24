---
title: API access, API keys and admin tokens
description: Every control on the console screens that give a program its credential, a Bearer token, an API key or an admin token, and who can use each one.
sidebar:
  order: 20
covers:
  console: ["/admin/api-access", "/admin/api-keys", "/admin/admin-tokens"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

These three screens give a program a way to call LyEve without a person at
the keyboard. **API access** sits in the **Delivery** group of the sidebar.
**API keys** and **Admin tokens** sit in the **Access** group.

All three are included free on every install. API keys are free up to five
active keys per tenant, and each key's request history reads back thirty
days. A license with the `apikey-pro` feature lifts both limits and lets you
set or raise a key's request limits.

## Which credential for which job

| Credential | Sent as | Calls | Made on |
|---|---|---|---|
| Bearer token | `Authorization: Bearer` header | The content API under `/api/v1` and the admin API under `/api/admin`, as the account it was issued for | **API access**, or `POST /api/v1/auth/token` |
| API key | `X-API-Key` header | The content API under `/api/v1`, limited to the content types and routes you tick | **API keys** |
| Admin token | `Authorization: Bearer` header | The admin API under `/api/admin`, limited to the grants you tick | **Admin tokens** |

A Bearer token from **API access** lasts 15 minutes. An API key lasts until
you revoke it, unless you give it an expiry. An admin token always expires,
at most 90 days after it is issued.

The admin API refuses an API key that holds the `admin` or `super_admin`
role. It answers `401` with **API keys with an admin role are not accepted
on the admin API. Use an admin token.** Such a key still works on the
content API.

## Who sees what

| Screen | Super admin | Admin | Editor, viewer or a custom role |
|---|---|---|---|
| **API access** | Yes, with all three header buttons | Yes, without the **API keys** button | Yes, with only the **API reference** button |
| **API keys** | Yes | No | No |
| **Admin tokens** | Yes, every token in the tenant | Yes, only the tokens they own | No |

A screen a role cannot open is not in its sidebar. Typed as an address, it
shows **No access** and a reason:

| Screen | What the page says |
|---|---|
| **API keys** | **Only a super admin can open this page.** |
| **Admin tokens** | **Only an admin or a super admin can open this page.** |

Both pages answer `403` and offer **Dashboard** and **Go back**.

## API access

**Delivery** > **API access**. Every signed-in role can open it.

![API access after Generate token: the How an app authenticates card with the Role capabilities table, and the Get an API token form with the masked Bearer token field below it.](images/console-api-access-and-credentials-api-access.png)

The **How an app authenticates** card explains the two ways into the
content API and the admin token for the admin API. Its **Role
capabilities** table says what each built-in role can do through the
content API:

| Role | Read content | Write content | Manage content types |
|---|---|---|---|
| `viewer` | With a rule | Not allowed | Not allowed |
| `editor` | With a rule | With a rule | Not allowed |
| `admin` | Allowed | Allowed | Allowed |

"With a rule" means a rule on the **Permissions** page has to allow that
content type. A rule that names `admin` narrows what an admin can do. See
[Access rules](../features/access-rules.md).

The **Get an API token** form exchanges an account's email and password for
a Bearer token, the same way an outside program does.

| Control | What it does | Who can use it |
|---|---|---|
| **API reference** | Opens the API reference. See [API reference and API labs](api-reference-and-labs.md). | Every role sees it. |
| **API keys** | Opens **API keys**. | Super admin |
| **Admin tokens** | Opens **Admin tokens**. | Admin, super admin |
| **admin token** link in the card | Opens **Admin tokens**. For any other role it is plain text. | Admin, super admin |
| **Permissions** link | Opens the access rules. | Every role sees it. The page opens for a super admin. |
| **Users** link | Opens **Users**, where a service account gets its role. For any other role it is plain text. | Super admin |
| **Email** | The account whose token you want. It starts filled with your own address. | Every role |
| **Password** | That account's password. **Generate token** stays off until both fields hold something. | Every role |
| **Generate token** | Asks the engine for a token and shows it below the form. | Every role |
| **Bearer token** | Shows the token, masked. The eye icon (**Show value**) shows it in full. | Every role |
| **Copy the token** | Copies the token. | Every role |

When the engine refuses the email or password, the reason shows below the
form and no token appears.

### Get a Bearer token

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API access**.
2. Under **Get an API token**, check the **Email** and type the account's
   **Password**.
3. Choose **Generate token**. The **Bearer token** field appears.
4. Choose **Copy the token**.

Send it as `Authorization: Bearer <token>` on each request. After 15
minutes, generate a new one.

</div>
<div data-path="api">

Send the account's email and password:

```bash
curl -X POST http://localhost:3002/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"<password>"}'
```

The engine answers `200` with the token and its lifetime in seconds. The
token is shortened here:

```json
{"expires_in":900,"token":"eyJhbGciOiJF..."}
```

A wrong password answers `401` with **Invalid email or password.**

</div>
</div>

![API access: the role capabilities table, then an email and password exchanged for a bearer token with Generate token.](../tutorial/media/api-access-bearer-token.mp4)

To check such a token in your own service, see
[Validate tokens with JWKS](../integrations/validate-tokens-jwks.md).

## API keys

**Access** > **API keys**. Only a super admin can open it, and every action
on it needs a super admin.

![API keys searched for larkspur: three keys, the warning 1 key carries an admin role above the list, the badge Admin API: refused on larkspur-reindex, a usage bar on larkspur-site, and the row buttons.](images/console-api-access-and-credentials-api-keys.png)

The list shows these columns:

| Column | What it shows |
|---|---|
| **Name** | The key's name. A key the site builder made for a site's server also shows **Server key of** and the site's name. |
| **Roles** | The key's roles. A key with `admin` or `super_admin` also shows **Admin API: refused**. |
| **Scopes** | What the key may do, one line per area, such as `content.trip: read`. |
| **Content types** | The content types the key is held to, or **all**. |
| **Status** | **Active** or **Revoked**. |
| **Created** | The day the key was made. |
| **Expires** | The expiry day, or **Never**. An admin key with no expiry shows **No expiry**. |
| **Usage (this month)** | The requests the key made since the first of the month, in UTC. With a monthly limit it is a bar. **Also 50/h, 500/day** below it names the hourly and daily limits. |

Two warnings can show above the list. **1 key carries an admin role** counts
the active keys with an admin role. **1 admin key never expires** counts the
admin keys with no expiry. The engine refuses to make such a key now, so
that warning shows only for a key made by an earlier release. Both count
the keys on the page you see. [Warnings and badges](../features/api-keys.md#warnings-and-badges)
says what each one means and what to do.

| Control | What it does | Who can use it |
|---|---|---|
| **New key** | Opens the **New key** drawer. It also shows on the empty list. | Super admin |
| **admin token** and **admin tokens** links | Open **Admin tokens**, from the line under the title and from the admin role warning. | Super admin |
| **Search API keys** (**Name, role or content type**) | Finds keys whose name, role or content type holds what you type. It searches every key in the tenant. | Super admin |
| **All**, **Active**, **Revoked** | Show every key, or only one status. | Super admin |
| **Clear filters** | Shows when no key matches. It clears the search and the status. | Super admin |
| Gauge icon (**Request limits for** the key) | Opens the **Request limits** drawer for that key. | Super admin. Setting or raising a limit needs `apikey-pro`. |
| Circle with a line (**Revoke** the key) | Asks **Revoke key larkspur-site?**, then turns the key off. The row stays, as **Revoked**. It shows on an active key only. | Super admin |
| Red trash can (**Delete** the key) | Asks **Delete API key larkspur-site?**, then removes the key. This cannot be undone. | Super admin |
| Pager | Pages through the keys, fifty at a time. | Super admin |

The search and the status live in the page address, so a reload or the pager
keeps them. The console has no view of a key's request history. The API
reads it, as [Read a key's history](../features/api-keys.md#read-a-keys-history)
shows.

### New key

The **New key** drawer makes a key. A key cannot be edited once it is made.
Only its request limits change later. **Create** asks you to confirm it is
you, in the field at the end of the drawer.

![The whole New key drawer for larkspur-flow-caller: Chosen content types with Read on trip and trip_stop, Flows read for latest_trips only, the request limits at 0, and Your password filled in.](images/console-api-access-and-credentials-new-key.png)

| Control | What it does |
|---|---|
| **Name** (**my-service**) | Names the key. It is required. |
| **Roles** | **viewer**, **editor**, **admin** and **super_admin**. **viewer** starts ticked. A key that creates, updates or deletes content needs **editor**, **admin** or **super_admin**. Without one the drawer says **Writing content needs the editor role.** and **Create** stays off. |
| **Permissions page** link | Opens the access rules, which still limit a viewer or editor key. |
| **Content**: **Every content type** or **Chosen content types** | Chooses whether the content actions cover every content type or only the ones you tick. The fold's badge sums it up, such as **All content types: read** or **2 content types**. |
| **Read**, **Create**, **Update**, **Delete** | With **Every content type**, one row of boxes for all of them. **Read** starts ticked. |
| **Actions by content type** | With **Chosen content types**, one row per content type with the same four boxes. A box in a column heading ticks the whole column. Past eight content types, a search field narrows the rows. |
| **Content type catalog** > **Discover content types** | Lets the key list the content types and their fields at `/api/v1/schemas`. It starts off. |
| One fold per route group, such as **Flows**, **GraphQL** or **Realtime** | Ticks the actions the key may take on that group. Each fold lists its routes. Its badge reads **Off**, the actions, or the actions and **named only** when **Only these** is filled in. **GraphQL** warns that it reads every content type, whatever you chose above. |
| **Only these** | Shows in a group whose routes take a name, such as **Flows**. Type the names the key may call, separated by commas, such as `latest_trips`. Leave it empty for every name. A name holds only letters, digits, hyphens and underscores. |
| Scope line | The line under the folds counts the scopes and lists them, such as **3 scopes: content.trip:read, content.trip_stop:read, flows.latest_trips:read**. **No scope chosen.** means the key could call nothing. **Create** then stays off, unless **admin** or **super_admin** is ticked. |
| **Expires** | An optional expiry day. With **admin** or **super_admin** ticked, a day within 90 days is required. |
| **Per hour**, **Per day**, **Per month** | The key's request limits. 0 means no limit. A shorter window above a longer one shows **Keep this at or below the daily limit, or it never takes effect**, or the same for the monthly limit. A limit needs `apikey-pro`. |
| **Your password** | Your sign-in password, to confirm it is you. An account with two-factor authentication sees **Authentication code** instead and enters the current code from its authenticator app. A wrong answer shows its reason under the field, such as **That password is not right.** |
| **Cancel** | Closes the drawer without making the key. |
| **Create** | Makes the key and opens the **API key created** dialog. It stays off while the confirmation field is empty. |

With **admin** or **super_admin** ticked, the **Access** section reads **A key
with the admin or super admin role gets the access of its role. These
choices do not limit it.**

The routes behind each scope are in
[Hold a key to one content type or one endpoint](../features/api-keys.md#hold-a-key-to-one-content-type-or-one-endpoint).

### API key created

The dialog says **Your API key larkspur-site is ready. Copy it now. It is
not shown again.**

| Control | What it does |
|---|---|
| **Copy key** | Copies the key. If the copy fails, select the key and copy it yourself. |
| **Close** | Closes the dialog. The key cannot be shown again. |

Send the key in the `X-API-Key` header of each request.

### Request limits

The drawer is titled **Request limits for** the key's name. It holds
**Per hour**, **Per day** and **Per month**, with **Cancel** and **Save**. A
key over a limit gets a `429` with a `Retry-After` header until its hour,
day or month ends in UTC. Lowering a limit or setting it to 0 is free.
Setting a first limit or raising one needs `apikey-pro`. See
[API key request limits](../features/api-key-request-limits.md).

## Admin tokens

**Access** > **Admin tokens**. An admin or a super admin can open it.

![Admin tokens searched for larkspur-deploy, with the Status chips All, Active, Replaced, Expired and Revoked: one token Active and expiring in 30 days, the other Replaced and expiring in 7, each with its row buttons.](images/console-api-access-and-credentials-admin-tokens.png)

An admin token lets a script or a CI job call the admin API. It acts as the
person who made it, limited to the grants they ticked. Every request made
with it is logged.

| Column | What it shows |
|---|---|
| **Name and prefix** | The name, and the token's first characters, such as `lyat_xnXY2nZ6`. |
| **Owner** | Who made the token, or **You**. Only a super admin sees this column. |
| **Grants** | The grants, such as `content:read`. |
| **Allowed addresses** | The addresses the token works from, or **Any**. |
| **Expires** | How long is left, such as **in 30 days**, and the date. It turns amber in the last seven days and red once expired. A revoked token shows the date only. |
| **Last used** | When the token last made a request, or **Never**. |
| **Status** | **Active**, **Replaced**, **Expired** or **Revoked**. A replaced token was rotated and works until its shortened expiry. |

| Control | What it does | Who can use it |
|---|---|---|
| **New token** | Opens the **New admin token** drawer. It also shows on the empty list. | Admin, super admin |
| **Search admin tokens** (**Name, prefix, owner or grant**) | Finds tokens by name, prefix, owner or grant, across every page. | Admin, super admin |
| **Status**: **All**, **Active**, **Replaced**, **Expired**, **Revoked** | Shows every token, or only one status. | Admin, super admin |
| **Clear filters** | Shows when no token matches. It clears the search and the status. | Admin, super admin |
| Scroll icon (**Request log of** the token) | Opens the **Request log** drawer. | Anyone who sees the row |
| Arrows icon (**Rotate** the token) | Opens the **Rotate** drawer. It shows on an active token you own. | The owner |
| Red circle with a line (**Revoke** the token) | Asks **Revoke token larkspur-deploy (lyat_xnXY2nZ6)?**, then refuses the token from then on. The row stays, as **Revoked**. It shows on an active or replaced token. | The owner, or a super admin |
| Pager | Pages through the tokens, fifty at a time. | Admin, super admin |

A token cannot be deleted. A revoked token stays in the list. The search and
the status live in the page address, so a reload, the pager and the request
log keep them.

### New admin token

The drawer says **The token acts as you, limited to the grants you choose.**

| Control | What it does |
|---|---|
| **Name** (**ci-deploy**) | Names what uses the token, in at most 255 characters. |
| **Grants** | One box group per area: **Content**, **Media**, **Schemas**, **Flows**, **Webhooks**, **Jobs**, **Logs** and **Audit**. Each grant, such as `content:read`, says what it allows. Tick at least one. |
| **Routes** | A fold under each area that lists the routes its grants open, with their count. |
| **Expires**: **7 days**, **30 days**, **90 days**, **Choose a day** | Sets when the token stops working. **30 days** is the default. |
| **Expiry day** | Shows with **Choose a day**. The token stops working at the end of that day, in your time zone, at most 90 days away. |
| **Allowed addresses** | One IP address or CIDR range per line, such as `203.0.113.7` or `198.51.100.0/24`. Empty accepts the token from any address. |
| **Tenant** | Shows to a super admin on an engine with more than one tenant. The token acts in that tenant only. **Your current tenant** is the default. |
| **Your password** | Your sign-in password, to confirm it is you. An account with two-factor sign-in sees **Authentication code** instead. |
| **Cancel** | Closes the drawer without making the token. |
| **Create** | Makes the token and opens the issued dialog. It stays off until the name, a grant and the password are filled in. |

A token can call only the routes its grants cover. Users, keys, settings and
every other route need a signed-in session. Wrong passwords count toward the
sign-in lockout. Each grant and its routes are listed in
[Grants](../how-to/admin-tokens.md#grants).

### Rotate

The drawer is titled **Rotate** and the token's name. It says **A new token
replaces this one, with the same grants and addresses. The old token keeps
working until** a date, **seven days at most, so a deployment can switch
without a gap.**

| Control | What it does |
|---|---|
| **Expires** and **Expiry day** | The new token's expiry, as on **New admin token**. **30 days** is the default. |
| **Your password** or **Authentication code** | Confirms it is you. |
| **Cancel** | Closes the drawer. Nothing changes. |
| **Rotate** | Issues the new token. The old one shows **Replaced** and expires within seven days. |

### The issued dialog

After **Create** the dialog is titled **Token larkspur-deploy issued**. After
**Rotate** it is titled **Rotated larkspur-deploy**. A warning says **Copy it
now**, because the token is not shown again.

| Control | What it does |
|---|---|
| **Admin token** with **Copy the token** | Shows the token, masked, and copies it. The eye icon (**Show value**) shows it in full. A line below it gives the expiry. After a rotation it also says when the old token stops working. |
| **Try it** with **Copy the example** | Copies a `curl` line that lists the content types. It works when the token has `schemas:read`. Set `LYEVE_ADMIN_TOKEN` to the token first. |
| **Close** | Closes the dialog and drops the token from the page. |

### Request log

The drawer is titled **Request log**, with the token's name and prefix. It
lists every request made with the token, refused ones included, fifty to a
page.

![The Request log of larkspur-deploy (lyat_f-Fn7oKu): a GET of /api/admin/schemas answered 403 and a GET of /api/admin/content answered 200.](images/console-api-access-and-credentials-request-log.png)

| Column | What it shows |
|---|---|
| **Time** | When the request came in. |
| **Method** | The HTTP method, such as `GET`. |
| **Route** | The route it matched, such as `/api/admin/content`. |
| **Status** | The answer, such as `200`, or `403` for a route the grants do not cover. |
| **Address** | The address the request came from. |

A token with no requests shows **No requests yet**. When the log falls
behind, a row says so, such as **12 requests not logged (the log queue was
full)**. The drawer has its
own pager.

For each task in full, see [Admin tokens](../how-to/admin-tokens.md): create,
read the log, rotate and revoke.
