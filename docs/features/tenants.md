---
title: Multi-tenancy
description: Run several customers, brands or sites on one multi-tenant instance, each with its own content, users and settings. Choose which tenant a request reaches.
sidebar:
  order: 48
covers:
  console: ["/admin", "/admin/media", "/admin/pages/[slug]", "/admin/settings/customization", "/admin/settings/customization/dashboard", "/admin/tenants", "/admin/tenants/costs"]
  api:
    - "DELETE /api/admin/cost-monitor/budgets/{id}"
    - "DELETE /api/admin/cost-monitor/entries/{id}"
    - "DELETE /api/admin/cost-monitor/prices/{resource_type}"
    - "DELETE /api/admin/customization/dashboard"
    - "DELETE /api/admin/customization/pages/{slug}"
    - "DELETE /api/admin/tenant-domains/{id}"
    - "DELETE /api/admin/tenants/{id}"
    - "DELETE /api/admin/users/{id}/memberships/{tenant}"
    - "GET /api/admin/auth/brand"
    - "GET /api/admin/auth/memberships"
    - "GET /api/admin/cost-monitor/anomalies"
    - "GET /api/admin/cost-monitor/anomalies/{id}"
    - "GET /api/admin/cost-monitor/budgets"
    - "GET /api/admin/cost-monitor/budgets/alerts"
    - "GET /api/admin/cost-monitor/budgets/{id}"
    - "GET /api/admin/cost-monitor/dashboard"
    - "GET /api/admin/cost-monitor/entries"
    - "GET /api/admin/cost-monitor/entries/{id}"
    - "GET /api/admin/cost-monitor/prices"
    - "GET /api/admin/cost-monitor/recommendations"
    - "GET /api/admin/cost-monitor/recommendations/{id}"
    - "GET /api/admin/cost-monitor/summary"
    - "GET /api/admin/customization"
    - "GET /api/admin/customization/dashboard"
    - "GET /api/admin/customization/pages/{slug}"
    - "GET /api/admin/tenant-domains"
    - "GET /api/admin/tenant-domains/{id}"
    - "GET /api/admin/tenant-features/{tenant}"
    - "GET /api/admin/tenant-members/{tenant}"
    - "GET /api/admin/tenants"
    - "GET /api/admin/tenants/provisioning"
    - "GET /api/admin/tenants/{id}"
    - "GET /api/admin/tenants/{id}/archives"
    - "GET /api/admin/users"
    - "GET /api/admin/users/{id}/memberships"
    - "GET /api/v1/content/{schema}"
    - "PATCH /api/admin/cost-monitor/anomalies/{id}"
    - "PATCH /api/admin/cost-monitor/recommendations/{id}"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/cost-monitor/aggregate"
    - "POST /api/admin/cost-monitor/anomalies/detect"
    - "POST /api/admin/cost-monitor/budgets"
    - "POST /api/admin/cost-monitor/entries"
    - "POST /api/admin/cost-monitor/recommendations/generate"
    - "POST /api/admin/schemas"
    - "POST /api/admin/tenant-domains"
    - "POST /api/admin/tenants"
    - "POST /api/admin/tenants/{id}/archive"
    - "POST /api/admin/tenants/{id}/archives/{archiveID}/restore"
    - "POST /api/admin/tenants/{id}/cold-archive"
    - "POST /api/admin/tenants/{id}/restore"
    - "POST /api/v1/auth/token"
    - "POST /api/v1/content/{schema}"
    - "PUT /api/admin/cost-monitor/budgets/{id}"
    - "PUT /api/admin/cost-monitor/prices/{resource_type}"
    - "PUT /api/admin/customization"
    - "PUT /api/admin/customization/dashboard"
    - "PUT /api/admin/customization/pages/{slug}"
    - "PUT /api/admin/tenant-domains/{id}"
    - "PUT /api/admin/tenant-features/{tenant}"
    - "PUT /api/admin/tenants/{id}"
    - "PUT /api/admin/users/{id}/memberships"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, with the `default` tenant, domain mapping, the JSON Lines and dump migrate routes, and the cost ledger. Creating more tenants needs `multitenant-provisioning`, backup, restore and clone need `tenant-backup`, the database migrator needs `migration-toolkit`, and per-tenant admin branding needs `multitenant-customization`. See [pricing](https://lyeve.com/pricing/).

A tenant is one customer, brand or site on a shared instance. Each tenant has
its own content types, entries, media, users, API keys and settings. A request
in one tenant never reads another tenant's data. A free install runs one
tenant, `default`. With a license you create as many as your plan allows.

A tenant's **slug** is its short name, such as `acme`. Every route, header and
domain mapping names a tenant by its slug.

:::tip[Best for]
- **An agency running client sites.** Each client gets a tenant, and their
  editors and API keys see only their own content.
- **A product that gives every customer a CMS.** Create a tenant when a customer
  signs up, and every call made with that customer's key stays inside it.
- **Several brands under one team.** Give each brand its own domain, users and
  admin branding while one team runs the instance.
- **A staging copy of real content.** Clone a tenant into a new one on the same
  instance and try a change there first.
- **Offboarding a customer.** Archive a tenant to freeze it read-only, or delete
  its data in one step.
:::

:::note[Use something else when]
- You only need to keep some editors away from some content types. Roles and
  [access rules](access-rules.md) do that inside one tenant.
:::

## How a request picks its tenant

![Four requests reach one instance with three tenants. The visitor's domain, the app's API key, the editor's membership and the super admin's X-Tenant-ID header each pick one tenant.](images/tenant-resolution.svg)

Every request runs in exactly one tenant, decided before it is handled:

| Caller | Tenant the request runs in |
|---|---|
| A signed-in user | Their home tenant, or the tenant they named when signing in, if they hold a membership there. |
| An [API key](api-keys.md) | The tenant the key was created in. |
| An [admin token](../how-to/admin-tokens.md) | The tenant the token was issued for. An `X-Tenant-ID` header naming another tenant answers `403`. |
| A super admin | Their own tenant, or any tenant they name with `X-Tenant-ID`. An unknown or disabled slug answers `404` with `{"error":"tenant not found"}`. |
| A request with no credential | The tenant mapped to the `Host` header's domain. With one tenant on the install, that tenant. With `MULTI_TENANT=true`, several tenants and no mapping for the host, `404` with `{"error":"not found"}`. |

Only a super admin picks a tenant with `X-Tenant-ID`. From anyone else the
header is ignored, so a client cannot reach another tenant by sending one.
Every read and write is then limited to the resolved tenant.

## In the console

Open **Operations > Tenants**. Only a super admin sees this entry. The page
lists every tenant with its slug, name, plan, status and creation date. The
buttons on a row edit, disable or delete the tenant.

Without `multitenant-provisioning`, the page shows **Tenant provisioning**
marked **Not included in your license**, and it has no **New tenant** button.

Choose a tenant's name to open its page. It shows **Archive** at the top, then
**Features** and **Members**.

The console has no tenant switcher. A super admin's own session stays in its
home tenant, so steps 3 to 5 of [Try it](#try-it) use the API on console
0.35.0.

To create an account in another tenant:

1. Open **Access > Users** and choose **New user**.
2. Enter the account's **Email** and a **Password**. No email is sent, so
   give the person this password yourself.
3. Pick the tenant in **Tenant**. The field appears once the install holds
   more than one tenant.
4. Under **Roles**, **Viewer** is already ticked. Untick it and tick the role
   the account needs.
5. Choose **Create**. The account signs in to that tenant only.

An account with a membership in another tenant signs in to it by typing the
tenant's slug in **Organization (optional)** on the sign-in page. The console
shows that field only when it runs with `SIGN_IN_ORGANIZATION=true`.

Admins open **Operations > Tenant costs** too. It shows what the tenant's usage
costs this month, in total and by resource. Its **Budgets** and **Prices** tabs
hold the budgets and prices. [Tenant costs](#tenant-costs) has its tasks.

## Try it

This creates a second tenant, writes an entry into it and shows that the
`default` tenant cannot see it.

Before you start:

- Creating a tenant needs a license with `multitenant-provisioning`. On a free
  install, step 2 answers `402`.
- For the console steps, sign in to the console as a super admin.
- For the API steps, put a super admin's session token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Check that this install may create tenants.**

<div class="paths">
<div data-path="console">

Open **Operations > Tenants**. The page has a **New tenant** button when this
install may create tenants. When it may not, it shows **Tenant provisioning**
marked **Not included in your license**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/tenants/provisioning \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"enabled":true}
```

A free install answers `"enabled": false`, with an `upgrade_url` that links to
the pricing page.

</div>
</div>

**2. Create the tenant.**

<div class="paths">
<div data-path="console">

1. Choose **New tenant**.
2. Enter `acme` in **Slug** and `Acme Inc.` in **Display name**. Leave **Plan**
   empty.
3. Choose **Create**. The page confirms **Acme Inc. created.**

![The New tenant form open over the Tenants page, with the slug acme and the display name Acme Inc. filled in and the plan left empty.](images/tenants.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/tenants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "acme", "name": "Acme Inc."}'
```

The answer is `201` with the tenant. Copy its `id` if you want to follow the
archive and delete tasks later on this page.

```json
{
  "id": "eb10a0e7-34d3-4c96-aa1f-43728cb84c77",
  "slug": "acme",
  "name": "Acme Inc.",
  "plan": "free",
  "enabled": true,
  "created_at": "2026-12-17T16:16:21.62806Z",
  "updated_at": "2026-12-17T16:16:21.62806Z",
  "archived": false
}
```

</div>
</div>

The plan is a label you choose. Left empty, it is `free`.

**3. Define a content type inside `acme`.** This step uses the API, because the
console has no tenant switcher. As a super admin, the `X-Tenant-ID` header
picks the tenant:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Tenant-ID: acme" \
  -H "Content-Type: application/json" \
  -d '{"name": "ticket", "fields": [{"name": "title", "field_type": "text", "required": true}]}'
```

The answer is `200` with the stored definition. The engine adds an `id`
field of its own:

```json
{
  "name": "ticket",
  "display_name": "",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false}
  ],
  "version": "beccc8625408c58da6f2fe987074ce84",
  "format_version": 1
}
```

**4. Write an entry into `acme`.** This step uses the API.

```bash
curl -X POST http://localhost:3002/api/v1/content/ticket \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Tenant-ID: acme" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Only in Acme"}}'
```

The answer is `201` with the entry:

```json
{
  "id": "ccaff5f0-4217-4d6d-9cea-cab57fafc4a9",
  "data": {"id": "ccaff5f0-4217-4d6d-9cea-cab57fafc4a9", "title": "Only in Acme"},
  "created_at": "2026-12-17T16:16:21.659602Z",
  "updated_at": "2026-12-17T16:16:21.659602Z"
}
```

**5. Read `ticket` from each tenant.** This step uses the API.

```bash
curl http://localhost:3002/api/v1/content/ticket \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: acme"

curl http://localhost:3002/api/v1/content/ticket \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: default"
```

The first lists the entry:

```json
[{"id":"ccaff5f0-4217-4d6d-9cea-cab57fafc4a9","data":{"title":"Only in Acme"},"created_at":"2026-12-17T16:16:21.659602Z","updated_at":"2026-12-17T16:16:21.659602Z"}]
```

The second answers `404`, because the `ticket` content type exists only in
`acme`:

```json
{"code":"not_found","error":"failed to list content","request_id":"b8ee7268d0ee039422e63c101f607e78"}
```

**6. Open the tenant in the console.** In **Operations > Tenants**, `acme` is in
the list. Choose **Acme Inc.** to see its features and members.

![A tenant with the slug acme and the name Acme Inc. is created, and its page opens on its features and members.](./media/tenants-new-tenant.mp4)

## Run more than one tenant

Set `MULTI_TENANT=true` before you add a second tenant. An account or API key
acts in the tenant it belongs to either way. The setting changes what a public
site sees on a shared instance. Once the install holds several tenants, a
request with no credential on a host that maps to no tenant answers `404`.

With `MULTI_TENANT=true`, first-run setup creates the `default` tenant and puts
the first super admin in it. An install that turns the setting on later creates
`default` itself. Send `POST /api/admin/tenants` with the slug `default`, which
needs no license. Without the setting, that slug answers `400`.

## Create and manage tenants

Tenant routes need the `super_admin` role. Anyone else gets `403` with
`insufficient permissions`. On the domain routes, an admin who is not a super
admin gets `403` with `super_admin role required`.

A slug follows these rules:

| Rule | Value |
|---|---|
| Pattern | `^[a-z][a-z0-9_]{0,62}$` |
| First character | A lower-case letter |
| Other characters | Lower-case letters, digits and underscores. No hyphens. |
| Length | 1 to 63 characters |

`PUT /api/admin/tenants/{id}` changes `name`, `plan` or `enabled`. A field you
leave out keeps its value. A disabled tenant is refused as an `X-Tenant-ID`
target. On a public request it no longer counts as a tenant to serve.

**Edit or disable a tenant.** The slug never changes after the create. You
can change the display name and the plan, and turn the tenant off and on.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants**.
2. Choose the pencil on the tenant's row (**Edit Acme Inc.**). The drawer
   **Edit Acme Inc.** shows **Slug** grayed out, then **Display name** and
   **Plan**.
3. Change **Display name** or **Plan**, and choose **Save**. The page confirms
   **Acme Inc. saved.**
4. To turn the tenant off, choose the power button on its row
   (**Disable Acme Inc.**). It asks no confirmation. The page confirms
   **Acme Inc. disabled.**, and **Status** reads **Disabled**.
5. To turn it back on, choose the same button, now **Enable Acme Inc.**
   **Status** reads **Enabled** again.

Use **Status** above the list to show only **Enabled** or **Disabled**
tenants.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/tenants/$TENANT_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

The answer is `200` with the tenant, now with `"enabled": false`. Name the
tenant with `X-Tenant-ID` now, and the answer is `404` with
`{"error":"tenant not found"}`. Send `{"enabled": true}` to turn it back on.

</div>
</div>

The license sets how many tenants you may hold. Past that, a create answers
`402` with `tenant quota reached (<n>); upgrade your plan to add more tenants`.
If a license lapses, every tenant you already have stays readable, editable,
archivable and deletable. Only creating new ones is refused.

A deleted tenant's slug can still hold rows in some tables. A create with that
slug answers `409` and names those tables, so a new tenant never inherits old
data. Purge those rows or choose another slug.

## Archive, restore and delete

- **Archive** (`POST /api/admin/tenants/{id}/archive`) makes a tenant read-only
  and keeps its data. Every write to it answers `423` with
  `{"error":"tenant is archived - read-only"}`. Reads still work.
- **Restore** (`POST /api/admin/tenants/{id}/restore`) makes it writable again.
- **Delete** (`DELETE /api/admin/tenants/{id}`) removes the tenant's rows across
  every feature, its media records included, in one transaction. Once the
  delete commits, the tenant's stored files go too: each original, its
  thumbnails and its transformed versions. A file the storage provider refuses
  is tried again, after a restart too, until it is gone. If any part fails,
  nothing is deleted and the tenant stays. The answer is `204`. There is no
  undo. A tenant under an active legal hold answers `409` until the hold is
  released.

These routes take a signed-in session. An admin token or an API key cannot call
them.

**Archive a tenant and restore it.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants** and choose the tenant's name.
2. Choose **Archive**. The dialog asks **Archive Acme Inc.?** and says the
   tenant stays readable, but every change is refused until you restore it.
3. Choose **Archive** in the dialog. **Status** now reads **Archived**.
4. Choose **Restore** to make it writable again. It asks no confirmation, and
   **Status** reads **Enabled**.

</div>
<div data-path="api">

Copy the tenant's `id` from the create answer, or from `GET /api/admin/tenants`,
into `TENANT_ID`. Then archive it:

```bash
curl -X POST http://localhost:3001/api/admin/tenants/$TENANT_ID/archive \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the tenant, now with `"archived": true` and an
`archived_at` time. `POST /api/admin/tenants/$TENANT_ID/restore` makes it
writable again. It answers `200` with `"archived": false` and a `restored_at`
time.

</div>
</div>

**Delete a tenant.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants**.
2. Choose the trash can on the tenant's row (**Delete Acme Inc.**). The dialog
   asks **Delete Acme Inc.?** It says that all of the tenant's data and users
   are deleted and that this cannot be undone. The dialog also says the stored
   files stay in your storage backend. The engine removes them once the
   delete commits.
3. Enter your own sign-in password in **Your password**, which confirms it is
   you. With two-factor authentication on your account, the field reads
   **Authentication code** and takes the current code from your
   authenticator app. **Delete** stays off while the field is empty.
4. Choose **Delete** in the dialog. The page confirms **Acme Inc. deleted.**

A wrong answer keeps the dialog open with its reason under the field, such as
**That password is not right.**

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/tenants/$TENANT_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you.
The route also reads it from `password`. If your account has two-factor
authentication, send the current code from your authenticator app as
`mfa_code` instead. The answer is `204` with no body. A delete without the
body answers `403` with `password is required to confirm this change.`

</div>
</div>

Archive a tenant if you may need it back. Take a
[backup](../how-to/backup-and-restore.md) first if you need its content after it
is gone.

:::caution[Cold storage holds the tenant record, not its content]
`POST /api/admin/tenants/{id}/cold-archive` writes the tenant's record (slug,
name, plan and dates) as JSON to the configured storage. The tenant must be
archived first. A tenant that is not archived answers `409` with
`tenant is not archived`. Restoring from that archive checks that the file is
readable and makes the tenant writable again. It loads no content. To keep a
copy of the content, export a backup.
:::

## Serve a tenant on its own domain

Map a hostname to a tenant, and a request to that host runs in that tenant
without any credential naming it. This is how a public site reaches its own
content on an install with several tenants.

A mapping resolves only once it is verified. Send `"verified": true` when you
have already proved control of the domain, or set it later with `PUT`. These
routes need a super admin. Console 0.35.0 has no screen for them, so use
the API.

```bash
curl -X POST http://localhost:3001/api/admin/tenant-domains \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domain": "cms.acme.com", "tenant_id": "acme", "verified": true}'
```

The answer is `201` with the mapping:

```json
{
  "id": "f2e7cc8a-aec4-4da5-ad2f-2e0b514d59e0",
  "domain": "cms.acme.com",
  "tenant_id": "acme",
  "verified": true,
  "created_at": "2026-12-17T16:16:34.293131127Z",
  "updated_at": "2026-12-17T16:16:34.293131127Z"
}
```

`tenant_id` is the tenant's slug. `domain` is a hostname with no scheme and no
port. A domain already mapped to a tenant answers `409`.

## Give an account more than one tenant

An account belongs to the tenant it was created in, its home tenant. A super
admin can grant it roles in other tenants.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants** and choose **Acme Inc.**
2. Under **Members**, choose **New member**.
3. Enter the account's address in **Account email**. The account must exist
   already.
4. Under **Roles in this tenant**, **viewer** starts ticked. **editor** and
   **admin** are the other choices.
5. Choose **Create**. The account is listed under **Members** with its role.

</div>
<div data-path="api">

Copy the account's `id` from `GET /api/admin/users` into `USER_ID`. Then grant
the role:

```bash
curl -X PUT http://localhost:3001/api/admin/users/$USER_ID/memberships \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "acme", "roles": ["editor"]}'
```

The answer is `200`:

```json
{"tenant_id":"acme","roles":["editor"],"home":false}
```

`"home": false` means this is a membership, not the account's home tenant.

</div>
</div>

**Change or remove a member.** The **Members** list shows each account's
**Roles here** and its **Access**: **Membership** for a granted tenant, or
**Home tenant** for the tenant it was created in.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants** and choose **Acme Inc.**
2. Under **Members**, choose the pencil on the account's row
   (**Edit roles for editor@example.com**). The drawer
   **Roles for editor@example.com** opens.
3. Tick the roles the account needs under **Roles in this tenant**, and
   untick the rest.
4. Choose **Save**. The row's **Roles here** shows the new roles.
5. To take the tenant away, choose the trash can on the row
   (**Remove editor@example.com**). The dialog asks
   **Remove editor@example.com from Acme Inc.?** and says the account keeps
   its home tenant and every other membership.
6. Choose **Delete** in the dialog. The account leaves the **Members** list.
   Its open sessions in the tenant end at their next refresh.

![The Harbor Press tenant page with the Roles for lena.ortiz@example.com drawer open, editor ticked under Roles in this tenant.](images/features-tenants-member-roles.png)

</div>
<div data-path="api">

Send the full list of roles. It replaces the roles the account held in that
tenant:

```bash
curl -X PUT http://localhost:3001/api/admin/users/$USER_ID/memberships \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "acme", "roles": ["editor", "admin"]}'
```

The answer is `200` with `{"tenant_id":"acme","roles":["editor","admin"],"home":false}`.
To remove the membership:

```bash
curl -X DELETE http://localhost:3001/api/admin/users/$USER_ID/memberships/acme \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

A home tenant follows other rules, and the console says so on the row:

- A home row has no remove button. Over the API, a remove answers `409` with
  `the home tenant has no membership to revoke`.
- On a home row, the drawer's hint reads **These roles replace the account's
  own roles in its home tenant.** A save there changes what the account may
  do when it signs in.
- A super admin's home row cannot be edited here. The row reads
  **A super admin's home roles are managed on the Users page.**

The account then signs in to that tenant by naming it. On the console's sign-in
page, the account types the slug in **Organization (optional)**. The console
shows that field only when it runs with `SIGN_IN_ORGANIZATION=true`. Over the
API, send the slug in `tenant`:

```bash
curl -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "editor@example.com", "password": "<password>", "tenant": "acme"}'
```

Without `tenant`, a sign-in acts in the home tenant. A tenant the account holds
no membership in answers `401`, the same as a wrong password.
`POST /api/v1/auth/token` takes the same field.

A signed-in account lists the tenants it may act in with
`GET /api/admin/auth/memberships`. A client uses that list to build a tenant
switcher.

Granting and revoking need a super admin with a signed-in session.

A sign-in can arrive on a domain mapped to a tenant. That tenant then decides
which account the address reaches, and `tenant` in the body cannot point to
another tenant's account. The field still picks which of the account's own
memberships the session acts in.

A tenant's identity provider, its SCIM directory or a magic link sign-up can
create an account. Such an account belongs to that tenant alone. The same
address can be a different account in each tenant. Each tenant also sets how
long such an account may sign in without its provider. See
[accounts a tenant's provider creates](../integrations/oauth-sso.md#accounts-a-tenants-provider-creates).

## Choose what each tenant may use

A super admin can withhold features from one tenant while the rest of the
install keeps them. For example, keep a trial customer off the AI features.
The license stays the ceiling, and an empty list gives the tenant everything it
allows. These routes take a signed-in session.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants** and choose **Acme Inc.**
2. Under **Features**, **Available to this tenant** lists every feature the
   tenant may use. Choose **Remove flow** on the `flow` entry.
3. Choose **Save**. The page confirms **Features saved. They apply from the
   tenant's next request.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/tenant-features/acme \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"withheld": ["flow"]}'
```

The answer is `200`. `withheld` is what the tenant may no longer use:

```json
{"tenant":"acme","withheld":["flow"]}
```

The answer also carries `known`, every feature name the instance can withhold.

</div>
</div>

A request in `acme` to a withheld feature then answers `403`, and a name the
instance does not serve answers `422`. [Errors](#errors) lists both messages.
The list holds features, not paid capabilities. A capability name such as
`alerts-pro`, `flow-pro` or `rate-limit-pro` answers `422` the same way.

## Back up, clone and move content

- To back up a tenant, restore one, or clone one into a new tenant, see
  [Back up and restore tenants](../how-to/backup-and-restore.md).
- To bring content in from files or other systems, move it between tenants, or
  move the whole database to another server, see
  [Migrate existing content](../how-to/migrate-existing-content.md).

The JSON Lines and portable dump routes under `/api/admin/migrate/` are free.
An admin works on their own tenant there, and naming another tenant answers
`403`. The content types have to exist in the target tenant before an import,
because neither route creates them. An imported record keeps its id when it
can, so relations survive a move.

The database migrator (`migration-toolkit`) copies a whole database from one
connection string to another. It works in any pairing of PostgreSQL, MySQL and
SQL Server. It copies tables and rows, not constraints, keys or indexes. A job
runs for at most 30 minutes, and a rollback drops only the tables the job
created. Private, loopback, link-local and cloud metadata addresses are refused
unless `MIGRATION_ALLOWED_PRIVATE_NETWORKS` lists them.

## Tenant costs

The cost ledger records what each tenant consumes, priced, by resource type:
`database`, `storage`, `bandwidth`, `compute` and `ai`. Every hour it reads the
instance's own meters. It writes one line per meter for the current and the
previous month, and updates those lines rather than adding new ones:

- Requests made with an API key become `compute`, and the bytes they receive
  and send become `bandwidth`. A signed-in session is not counted.
- The monthly usage snapshot becomes `storage`.
- AI usage becomes `ai`, at the cost recorded per model.

The ledger never writes that snapshot itself. Until you write one for a month,
that month has no `storage` line, and a budget on storage stays at zero unless
you post entries by hand. [Usage and quotas](usage-and-quotas.md#try-it) shows
the call, in step 2.

You can also post entries by hand. Until you set a tenant's own price on the
`prices` routes, these defaults apply, in USD:

| Resource | Default price |
|---|---|
| `compute` | 1.00 per million requests |
| `bandwidth` | 0.09 per GiB |
| `storage` | 0.023 per GiB |
| `database`, `ai` | 0 |

A budget names a resource type (or all), a period (`monthly`, `quarterly` or
`annual`), an amount and percentage thresholds. When spend crosses a threshold,
the `cost.budget.exceeded` event fires once per budget, period and threshold.
Thresholds are checked each time the meters are read, which is every hour or
when you choose **Update costs**. A budget whose window has ended fires nothing.
A [flow](flows.md) can listen for the event and notify someone. Its data carries
`tenant_id`, `budget_id`, `budget_name`, `resource_type`, `period`,
`period_start`, `period_end`, `amount`, `budget_amount`, `threshold` and
`currency`. `period_end` is exclusive: it is the first instant after the
budget's window, so a budget for December 2026 carries `2027-01-01T00:00:00Z`.

A budget covers one window and does not renew, so create the next one when it
ends. A cost line counts toward a budget only when its whole period falls
inside the window. A line read from the meters covers a whole calendar month in
UTC, so start a budget on the first day of a month and end it on the last day
of one.

Every cost route needs the `admin` role and works on the caller's tenant.

**Read the meters now and set a budget.** For the console steps, sign in as an
admin. For the API steps, put an admin token in `TOKEN`.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenant costs** and choose **Update costs**.
2. The page reports **Costs updated**, with a line such as
   **2 cost lines written, 0 budget events published, 0 anomalies opened.**
3. Open the **Budgets** tab and choose **New budget**.
4. Enter a **Name** and an **Amount**. Keep **USD** in **Currency**,
   **Monthly** in **Period** and **Every resource** in **Resource**.
5. **First day** and **Last day** start at the first and last day of this
   month. **Alert thresholds** starts at `50, 80, 100`, as percentages of the
   amount. Keep them or change them.
6. Choose **Create**. The page confirms **Budgets saved.**, and the budget's
   row shows its spend so far.

![The This month panel of Tenant costs, with 18.00 USD spent so far, all of it on the database, and no budget at risk.](images/tenants-costs.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cost-monitor/aggregate \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"tenant_id":"default","entries_saved":2,"budget_events":0,"anomalies":0}
```

`entries_saved` counts the cost lines written or updated.

Then create the budget. `amount` is a decimal, sent as a string or a JSON
number, and a number keeps the digits you sent. `period_start` and
`period_end` are RFC 3339 times. Leave both out for the current month, quarter
or year in UTC. The window stops just before `period_end`, so a budget for a
whole month ends at the first instant of the next month:

```bash
curl -X POST http://localhost:3001/api/admin/cost-monitor/budgets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Monthly cap", "period": "monthly", "amount": "25.00", "currency": "USD", "alert_thresholds": [50, 80, 100], "period_start": "2026-12-01T00:00:00Z", "period_end": "2027-01-01T00:00:00Z"}'
```

The answer is `201` with the budget. `current_spend` adds up the cost lines
that count toward it so far:

```json
{
  "id": "2d637489-8334-4cf6-a75b-0ad7b027cc93",
  "tenant_id": "default",
  "name": "Monthly cap",
  "period": "monthly",
  "amount": "25.00",
  "currency": "USD",
  "alert_thresholds": [50, 80, 100],
  "current_spend": "18.00",
  "period_start": "2026-12-01T00:00:00Z",
  "period_end": "2027-01-01T00:00:00Z",
  "created_at": "2026-12-17T16:21:33.768488619Z",
  "updated_at": "2026-12-17T16:21:33.768488679Z"
}
```

</div>
</div>

**Delete a budget.** Its threshold history goes with it.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenant costs** and the **Budgets** tab.
2. Choose the trash can on the budget's row (**Delete Monthly cap**). The
   dialog asks **Delete budget Monthly cap?**
3. Choose **Delete**. The page confirms **Budget Monthly cap deleted.**, and
   the row is gone.

</div>
<div data-path="api">

Copy the budget's `id` from the create answer, or from
`GET /api/admin/cost-monitor/budgets`, into `BUDGET_ID`:

```bash
curl -X DELETE http://localhost:3001/api/admin/cost-monitor/budgets/$BUDGET_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. A `GET` of the same id then answers `404`.

</div>
</div>

**Set a tenant's own price.** Each resource has a price for a block of units.
A tenant that sets none pays the default from the table above.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenant costs** and the **Prices** tab. It shows one
   card per resource: **Database**, **Storage**, **Bandwidth**, **Compute**
   and **AI**. Each card's badge reads **Default** until the tenant sets its
   own price.
2. On the **Compute** card, enter `2.50` in **Price**. Keep `1000000` in
   **Per units**, whose hint names the unit (here, requests), and `USD` in
   **Currency**.
3. Choose **Save** on that card. The page confirms **Price saved.** The badge
   reads **Set by this tenant**, with the time it was set.
4. To go back to the default, choose **Use default** on the card. The badge
   reads **Default** again.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/cost-monitor/prices/compute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"unit_price": "2.50", "per_units": 1000000, "currency": "USD"}'
```

The answer is `200`. `source` tells the tenant's own price from the default:

```json
{"resource_type":"compute","unit_price":"2.50","per_units":1000000,"currency":"USD","source":"tenant","updated_at":"2026-12-21T11:38:22.762709238Z"}
```

`DELETE /api/admin/cost-monitor/prices/compute` goes back to the default. It
answers `204`, and the compute price then reads `"source": "default"`.

</div>
</div>

## Brand the console per tenant

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

A tenant's admin can make the console their own, under
**Settings > Customization**. Everything is kept per tenant. The same license
also gives each tenant its own [captcha provider](captcha.md#give-a-tenant-its-own-captcha)
and its own [metrics destination](metrics-export.md#send-a-tenant-its-own-metrics).

- **Brand.** A name of up to 60 characters. It replaces the product name in the
  sidebar, on the sign-in pages and in every tab title. An accent color
  written `#RRGGBB`. A welcome line of up to 280
  characters. A logo and a tab icon, each a PNG, JPEG or WebP of up to 500 KB
  stored in the media library.
- **Menu.** Hide entries the team never uses, pin the daily ones at the top, and
  add links to the team's own tools, each optionally limited to roles. Hiding an
  entry does not change who may open the page behind it.
- **Dashboard.** Up to 24 widgets in your order, each a third, half or full row
  wide and optionally limited to roles. A widget shows only what its viewer
  could open anyway.
- **Pages.** Up to 50 pages of your own, each up to 40 blocks, optionally
  limited to roles. One page can open at the top of the dashboard.

**Set the brand.** For the console steps, sign in to the tenant as an admin.
For the API steps, put that admin's token in `TOKEN`.

<div class="paths">
<div data-path="console">

1. Open **Settings > Customization**.
2. Under **Brand**, enter `Acme Studio` in **Name** and `#0F766E` in
   **Accent color**. The hint under the color says when it is darkened or
   lightened to stay readable on a theme. Type a line in **Welcome line**.
3. Choose **Save** under those fields. The page confirms **Brand saved. Every
   page of this tenant's console now uses it.** The sidebar reads
   **Acme Studio**, and every tab title ends in **Acme Studio**. The welcome
   line shows at the top of the dashboard.

![The Brand card of Customization, with Acme Studio in Name, #0F766E in Accent color and a welcome line filled in.](images/features-tenants-brand.png)

**Logo** and **Tab icon** below each take an uploaded file, a library image or
an address, with a **Save** of their own.

</div>
<div data-path="api">

`PUT` replaces the whole of brand, menu and `home_page`, so a field you leave
out is cleared. Read the current settings with `GET /api/admin/customization` first.
Change them and send them back:

```bash
curl -X PUT http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"brand": {"name": "Acme Studio", "accent": "#0F766E", "welcome": "Publish before noon on Fridays."}, "menu": {"hidden": [], "pinned": [], "links": []}}'
```

The answer is `200` with the saved settings:

```json
{
  "brand": {"name": "Acme Studio", "logo_url": "", "accent": "#0F766E", "welcome": "Publish before noon on Fridays.", "favicon_url": ""},
  "menu": {"hidden": [], "pinned": [], "links": []},
  "home_page": ""
}
```

</div>
</div>

Without the license, reads answer `200` with `"entitled": false` and the stock
admin. Page reads answer `404`, and writes answer `402`. Saved settings are
kept and apply again when the license returns.

### Shape the menu

Hide the entries a team never opens, pin the ones it opens daily, and add
links to its own tools.

<div class="paths">
<div data-path="console">

1. Open **Settings > Customization** and the **Menu** tab.
2. In **Hidden**, pick the entries to hide, such as **Delivery: Experiments**.
   Each choice names its menu group first.
3. In **Pinned**, pick the entries to pin, such as **Media library**.
4. Choose **Save**. The page confirms **Menu saved.** The menu no longer shows
   **Experiments**, and a **Pinned** group at the top holds **Media library**.
5. Under **Links**, choose **New link**. Enter a **Label** and an **Address**.
   The address is an `https://` URL or a console path such as `/admin/media`.
6. Under **Seen by**, tick the roles that see the link, or leave it empty for
   everyone. Choose **Create**. The link shows in a **Links** group of the
   menu.
7. To remove a link, choose its trash can (**Delete Style guide**), then
   **Delete** in the dialog.

</div>
<div data-path="api">

`hidden` and `pinned` take menu entry ids, such as `experiments` and
`media`. Read the ids a saved menu uses with `GET /api/admin/customization`.
Send the brand and `home_page` with the menu, because `PUT` replaces all
three:

```bash
curl -X PUT http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"brand": {"name": "Acme Studio", "accent": "#0F766E", "welcome": "Publish before noon on Fridays."}, "menu": {"hidden": ["experiments"], "pinned": ["media"], "links": [{"label": "Style guide", "url": "https://wiki.example.com/style", "roles": ["editor"]}]}}'
```

The answer is `200` with the saved settings. A link address that is neither
`https://` nor `/admin/` answers `422`, for example
`the link "Bad" needs an https URL or a path starting /admin/`.

</div>
</div>

Hiding an entry takes it out of the menu only. A person who may open the
page still reaches it by its address.

### Build the dashboard per role

A custom dashboard replaces the stock one for everyone in the tenant. Each
widget can be limited to roles, so an editor and an admin see different
dashboards.

<div class="paths">
<div data-path="console">

1. Open **Settings > Customization** and the **Dashboard** tab. The line at
   the top says whether the tenant uses the stock dashboard or its own.
2. Choose **Start from the stock layout** to begin from a layout close to the
   stock dashboard. Or add widgets one at a time from **Add a widget**,
   such as **Add text** or **Add entry counts**.
3. Set each widget's **Heading**, its **Width** (**A third**, **Half** or
   **Full width**) and **Seen by**. Leave **Seen by** empty for everyone. A
   widget whose data only an admin may read starts with **admin** ticked.
4. Fill in the widget's own fields, such as **Content types** for entry
   counts or **Text** for a note. Reorder with **Move widget 2 up** and
   **Move widget 2 down**, or drop one with **Remove widget 2**.
5. Under **Preview**, pick **viewer**, **editor** or **admin** and choose
   **Preview**. The unsaved layout draws as that role would see it, with the
   numbers your own access reads.
6. Choose **Save**. The page confirms **Dashboard saved. Everyone in this
   tenant now sees the widgets their role allows.**
7. Open **Dashboard**. It shows the new widgets, with an **Edit dashboard**
   button that leads back here.

![The Dashboard tab with three widgets: Entry counts, Status breakdown seen by admin only, and a text note. Below them, Add a widget, then a preview as an editor that shows the counts and the note.](images/features-tenants-dashboard.png)

In that preview, an editor sees the entry counts and the note. The status
breakdown is missing, because only **admin** is ticked under its **Seen by**.

To go back, choose **Reset to the stock dashboard** and **Reset** in the
dialog. The page confirms **Dashboard reset. Everyone sees the stock dashboard
again.**

</div>
<div data-path="api">

`PUT` replaces the whole layout. Give each widget an `id` of your own, a
`type` and a `width` (`third`, `half` or `full`):

```bash
curl -X PUT http://localhost:3001/api/admin/customization/dashboard \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"widgets": [{"id": "counts", "type": "entry_counts", "width": "full", "schemas": ["author"]}, {"id": "activity", "type": "recent_activity", "width": "half", "limit": 5, "roles": ["admin"]}, {"id": "note", "type": "text", "width": "half", "body": "Publish before **noon** on Fridays.", "tone": "brand"}]}'
```

The answer is `200` with the layout and `"custom": true`.
`DELETE /api/admin/customization/dashboard` goes back to the stock dashboard.
It answers `204`, and a read then shows `"custom": false`. The preview is a
console feature with no route of its own.

</div>
</div>

### Add a page and open it above the dashboard

A page of your own gets an entry in a **Pages** group of the menu. One page
can also show at the top of the dashboard, above its widgets.

<div class="paths">
<div data-path="console">

1. Open **Settings > Customization** and the **Pages** tab, then choose
   **New page**.
2. Enter `Desk handbook` in **Title**. **Address** fills in as
   `desk-handbook`, and the page opens at `/admin/pages/desk-handbook`. Tick
   roles under **Seen by**, or leave it empty for everyone in the tenant.
3. Choose **Create**. The page editor opens, with **Title**, **Seen by** and
   **Description** at the top.
4. Add blocks with **Add text**, **Add callout**, **Add content list**,
   **Add counts** and **Add links**. Fill in each block's fields, such as
   **Text** and **Tone** for a callout or **Content types to count** for
   counts.
5. Choose **Save**. The page confirms **Page saved.** Choose **View page** to
   see it as your team will.
6. Open the **Dashboard** tab. In **Page above the dashboard**, pick
   **Desk handbook** and choose **Save** beside it. The page confirms
   **Dashboard page saved.**, and **Dashboard** now opens with the handbook
   on top.

A counts block with no content type picked is refused on save. The page
names the block, for example
`block 3: a stats block counts from 1 to 12 content types`.

To delete the page, choose **Delete page** in its editor, then **Delete** in
the dialog **Delete Desk handbook?** Its menu entry goes too, and the
dashboard stops showing it.

</div>
<div data-path="api">

`PUT` creates the page or replaces it. The slug in the path is its address:

```bash
curl -X PUT http://localhost:3001/api/admin/customization/pages/desk-handbook \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Desk handbook", "roles": [], "blocks": [{"type": "callout", "title": "Friday cutoff", "body": "Copy closes at noon on Fridays.", "tone": "warn"}, {"type": "content", "schema": "author", "limit": 5}]}'
```

The answer is `200` with the stored page. To show it above the dashboard,
send `"home_page": "desk-handbook"` in `PUT /api/admin/customization`,
together with the brand and menu. A slug that names no page answers `422`
with `the home page names a page that does not exist`.

`DELETE /api/admin/customization/pages/desk-handbook` answers `204`. If the
page was the one above the dashboard, `home_page` goes back to empty.

</div>
</div>

<details>
<summary>Page blocks and dashboard widgets</summary>

| Block | Shows |
|---|---|
| `markdown` | Formatted text, up to 20,000 characters. Raw HTML is not rendered. |
| `callout` | A title and short text in a tone: `neutral`, `brand`, `success`, `warn` or `danger`. |
| `content` | The latest 1 to 50 entries of a content type, optionally by status. |
| `stats` | An entry count for each of 1 to 12 content types. |
| `links` | A list of links. |

| Widget | Shows |
|---|---|
| `entry_counts` | Entry counts for 1 to 12 content types, with a recent trend. |
| `latest_entries` | The 1 to 20 most recently changed entries. |
| `status_breakdown` | How many entries are published, draft and archived. |
| `recent_activity` | The latest 1 to 20 audit entries. |
| `media_usage` | Files in the media library, their size and kinds. |
| `api_usage` | Requests, failure rate and latency over `6h`, `24h` or `7d`. Needs [API analytics](api-analytics.md). |
| `links` | A list of links. |
| `text` | Formatted text of up to 20,000 characters. |

</details>

## Settings

| Variable | What it does | Default |
|---|---|---|
| `MULTI_TENANT` | `true` lets first-run setup create `default` and allows the slug `default`. With several tenants, a request with no credential on an unmapped host then answers `404` instead of being served as `default`. | `false` |
| `MIGRATION_ALLOWED_PRIVATE_NETWORKS` | Comma-separated CIDR ranges or addresses the database migrator may connect to. It opens them to the migrator and to nothing else. | none |

Tenants run on every install. If you set `LYEVE_PLUGINS` to choose which
features start, include `multitenant`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

:::caution[Beta]
Tenants are in beta. Plan around these limits:

- The cost ledger does not convert currencies, and it attributes spend only as
  finely as the usage meters do.
- Cold storage keeps the tenant record only. Use a backup for content.
:::

## Routes

<details>
<summary>Tenants, domains and memberships</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/tenants` | List tenants by slug, paginated. `q` keeps the tenants whose slug, name or plan contains it, without regard to case, and `status` is `enabled` or `disabled`. A `q` over 200 characters, or another status, answers `400`. |
| `POST` | `/api/admin/tenants` | Create a tenant: `slug`, `name`, optional `plan`. Needs `multitenant-provisioning`. |
| `GET` | `/api/admin/tenants/provisioning` | `{"enabled": true}` when this install may create tenants. |
| `GET` | `/api/admin/tenants/{id}` | One tenant. |
| `PUT` | `/api/admin/tenants/{id}` | Change `name`, `plan` or `enabled`. |
| `DELETE` | `/api/admin/tenants/{id}` | Delete a tenant and its rows once `current_password` or `mfa_code` in the body confirms it is you. The tenant's stored files go once the delete commits. Session only. |
| `POST` | `/api/admin/tenants/{id}/archive` | Make a tenant read-only. Session only. |
| `POST` | `/api/admin/tenants/{id}/restore` | Make an archived tenant writable again. Session only. |
| `POST` | `/api/admin/tenants/{id}/cold-archive` | Write an archived tenant's record to storage. Session only. |
| `GET` | `/api/admin/tenants/{id}/archives` | The tenant's cold-storage archives. |
| `POST` | `/api/admin/tenants/{id}/archives/{archiveID}/restore` | Check a cold-storage archive and make the tenant writable. Session only. |
| `GET`, `POST` | `/api/admin/tenant-domains` | List or create domain mappings: `domain`, `tenant_id`, `verified`. |
| `GET`, `PUT`, `DELETE` | `/api/admin/tenant-domains/{id}` | One mapping. `PUT` takes `tenant_id` and `verified`. |
| `GET` | `/api/admin/users/{id}/memberships` | The tenants an account may act in. Session only. |
| `PUT` | `/api/admin/users/{id}/memberships` | Grant roles in a tenant: `tenant_id`, `roles`. Session only. |
| `DELETE` | `/api/admin/users/{id}/memberships/{tenant}` | Revoke a tenant. Session only. |
| `GET` | `/api/admin/tenant-members/{tenant}` | Every account that may act in a tenant. Session only. |
| `GET`, `PUT` | `/api/admin/tenant-features/{tenant}` | What is withheld from a tenant: `{"withheld": [...]}`. Session only. |
| `GET` | `/api/admin/auth/memberships` | The tenants the signed-in caller may act in. Any role. |

Every route above except the last needs the `super_admin` role.

</details>

<details>
<summary>Tenant costs</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET`, `POST` | `/api/admin/cost-monitor/entries` | List entries (`resource_type`, `from`, `to` in RFC 3339, paginated) or add one. A new entry needs `resource_type`, `amount`, `period_start` and `period_end`, and a missing one is a `400` that names it. |
| `GET`, `DELETE` | `/api/admin/cost-monitor/entries/{id}` | One entry. |
| `GET` | `/api/admin/cost-monitor/summary` | Spend over `from` and `to`. |
| `GET`, `POST` | `/api/admin/cost-monitor/budgets` | List or create budgets. |
| `GET`, `PUT`, `DELETE` | `/api/admin/cost-monitor/budgets/{id}` | One budget. |
| `GET` | `/api/admin/cost-monitor/budgets/alerts` | Thresholds crossed. |
| `GET` | `/api/admin/cost-monitor/anomalies` | Unusual spend, filtered by `resource_type`, `severity` and `status`. |
| `POST` | `/api/admin/cost-monitor/anomalies/detect` | Look for anomalies now. |
| `GET`, `PATCH` | `/api/admin/cost-monitor/anomalies/{id}` | One anomaly, or change its status. |
| `GET` | `/api/admin/cost-monitor/recommendations` | Ways to save, with the estimated saving. |
| `POST` | `/api/admin/cost-monitor/recommendations/generate` | Generate recommendations now. |
| `GET`, `PATCH` | `/api/admin/cost-monitor/recommendations/{id}` | One recommendation, or change its status. |
| `GET` | `/api/admin/cost-monitor/dashboard` | This month: spend so far, budgets at risk, open anomalies, top recommendations. |
| `POST` | `/api/admin/cost-monitor/aggregate` | Read the meters now instead of waiting for the hour. |
| `GET` | `/api/admin/cost-monitor/prices` | The price of each resource type, and whether it is yours or the default. |
| `PUT`, `DELETE` | `/api/admin/cost-monitor/prices/{resource_type}` | Set a price (`unit_price`, `per_units`, `currency`) or go back to the default. |

</details>

<details>
<summary>Admin branding</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/auth/brand` | none | The name, logo, accent and tab icon the sign-in pages draw. |
| `GET` | `/api/admin/customization` | signed in | Brand, menu and pages, filtered to the caller's roles. |
| `PUT` | `/api/admin/customization` | `admin` | Save brand, menu and dashboard page. Up to 256 KB. |
| `GET` | `/api/admin/customization/pages/{slug}` | signed in | One page. |
| `PUT` | `/api/admin/customization/pages/{slug}` | `admin` | Create or replace a page. Up to 512 KB. |
| `DELETE` | `/api/admin/customization/pages/{slug}` | `admin` | Delete a page. |
| `GET` | `/api/admin/customization/dashboard` | signed in | The dashboard. `"custom": false` means the stock one. |
| `PUT` | `/api/admin/customization/dashboard` | `admin` | Replace the dashboard, 1 to 24 widgets. Up to 256 KB. |
| `DELETE` | `/api/admin/customization/dashboard` | `admin` | Go back to the stock dashboard. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `402` | `payment_required` | Creating a tenant without `multitenant-provisioning`. |
| `402` | `tenant quota reached (<n>); upgrade your plan to add more tenants` | The plan's tenant ceiling is reached. |
| `404` | `tenant not found` | An `X-Tenant-ID` names a slug that is unknown or disabled. |
| `423` | `tenant is archived - read-only` | A write to an archived tenant. |

<details>
<summary>Every tenant and domain error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `slug and name are required` | A create field is missing. |
| `400` | `invalid slug: must be lowercase alphanumeric + underscore, 1-63 chars, starting with a letter` | Bad slug. |
| `400` | `tenant slug "default" requires multi-tenancy to be enabled` | The slug `default` without `MULTI_TENANT=true`. |
| `400` | `status must be enabled or disabled` | Another `status` on the tenant list. |
| `400` | `domain and tenant_id are required` | A mapping field is missing. |
| `400` | `domain must be a hostname, without a scheme or a port` | Bad domain. |
| `400` | `no tenant holds that slug` | A mapping names an unknown tenant. |
| `403` | `insufficient permissions` | A tenant, membership or feature route called without the `super_admin` role. |
| `403` | `super_admin role required` | A domain route called by an admin who is not a super admin. |
| `403` | `This feature is not available to this tenant.` | The feature is withheld from the caller's tenant. |
| `403` | `password is required to confirm this change.` | A tenant delete without `current_password` or `password`. |
| `403` | `The password is not valid.` | A tenant delete whose password is not your sign-in password. |
| `403` | `mfa_code is required: this account has MFA enrolled.` | A tenant delete from an account with two-factor authentication, without `mfa_code`. |
| `404` | `tenant not found` or `domain mapping not found` | Unknown id. |
| `409` | `tenant slug already exists` | Choose another slug. |
| `409` | `slug "<slug>" still holds data from a deleted tenant in: ...` | Purge those rows or choose another slug. |
| `409` | `that domain is already mapped to a tenant` | Remove the other mapping first. |
| `409` | `tenant is not archived` | Archive the tenant before a cold archive. |
| `409` | `the tenant has an active legal hold: release it before deleting the tenant` | Release the legal hold before you delete the tenant. |
| `422` | `<name> is not a plugin this engine serves.` | A withheld name the instance does not serve. |

</details>

## Related

- [Back up and restore tenants](../how-to/backup-and-restore.md): export,
  restore and clone one tenant.
- [Migrate existing content](../how-to/migrate-existing-content.md): bring
  content in, or move a tenant or the whole database.
- [Data residency](data-residency.md): keep each tenant's writes in its region.
- [Roles and permissions](../guides/user/roles-and-permissions.md): what each
  role may do inside a tenant.
- [Secure your instance](../how-to/secure-your-instance.md): hardening a
  multi-tenant deployment.
