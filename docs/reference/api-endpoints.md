---
title: API endpoints reference
description: "Find the route for any job on the Admin API and the Content API, and the role it needs. Then open the page that documents its request and response."
sidebar:
  order: 2
covers:
  console: ["/admin/device"]
  api:
    - "DELETE /api/admin/admin-tokens/{id}"
    - "DELETE /api/admin/graphql/persisted-queries/*"
    - "DELETE /api/admin/schemas/presets/{id}"
    - "DELETE /api/admin/schemas/{name}"
    - "DELETE /api/admin/schemas/{name}/rename"
    - "DELETE /api/admin/users/{id}"
    - "DELETE /api/admin/users/{id}/memberships/{tenant}"
    - "DELETE /api/v1/builder/connection"
    - "DELETE /api/v1/builder/sites/{site}"
    - "DELETE /api/v1/builder/sites/{site}/deploy-hook"
    - "DELETE /api/v1/builder/sites/{site}/pages/{page}"
    - "DELETE /api/v1/builder/sites/{site}/pages/{page}/draft"
    - "DELETE /api/v1/builder/sites/{site}/samples"
    - "DELETE /api/v1/builder/sites/{site}/sections/{section}"
    - "DELETE /api/v1/content/{schema}/{id}"
    - "GET /.well-known/jwks.json"
    - "GET /api/admin/admin-tokens"
    - "GET /api/admin/admin-tokens/grants"
    - "GET /api/admin/admin-tokens/{id}/requests"
    - "GET /api/admin/analytics/gdpr/export-sections"
    - "GET /api/admin/analytics/gdpr/export-step-up"
    - "GET /api/admin/auth/brand"
    - "GET /api/admin/auth/device/{user_code}"
    - "GET /api/admin/auth/me"
    - "GET /api/admin/auth/memberships"
    - "GET /api/admin/auth/sign-in-routes"
    - "GET /api/admin/config"
    - "GET /api/admin/debug/gc-config"
    - "GET /api/admin/debug/goroutines"
    - "GET /api/admin/debug/latency"
    - "GET /api/admin/debug/pprof/"
    - "GET /api/admin/entitlements"
    - "GET /api/admin/graphql/persisted-queries"
    - "GET /api/admin/graphql/persisted-queries/*"
    - "GET /api/admin/health"
    - "GET /api/admin/license"
    - "GET /api/admin/metrics"
    - "GET /api/admin/migrate"
    - "GET /api/admin/openapi.json"
    - "GET /api/admin/openapi/admin.json"
    - "GET /api/admin/openapi/public.json"
    - "GET /api/admin/plugins/running"
    - "GET /api/admin/plugins/status"
    - "GET /api/admin/plugins/{name}/config"
    - "GET /api/admin/plugins/{name}/schema"
    - "GET /api/admin/pool/health"
    - "GET /api/admin/schemas"
    - "GET /api/admin/schemas/canvas-layout"
    - "GET /api/admin/schemas/export"
    - "GET /api/admin/schemas/form-erasure"
    - "GET /api/admin/schemas/json-schema"
    - "GET /api/admin/schemas/presets"
    - "GET /api/admin/schemas/{name}"
    - "GET /api/admin/schemas/{name}/history"
    - "GET /api/admin/schemas/{name}/stats"
    - "GET /api/admin/security/controls"
    - "GET /api/admin/setup"
    - "GET /api/admin/setup/status"
    - "GET /api/admin/tenant-features/{tenant}"
    - "GET /api/admin/tenant-members/{tenant}"
    - "GET /api/admin/users"
    - "GET /api/admin/users/{id}/memberships"
    - "GET /api/v1/builder/connect"
    - "GET /api/v1/builder/connection"
    - "GET /api/v1/builder/forms/refusals/{ticket}"
    - "GET /api/v1/builder/forms/static/{site}"
    - "GET /api/v1/builder/limits"
    - "GET /api/v1/builder/presets"
    - "GET /api/v1/builder/preview/page"
    - "GET /api/v1/builder/sheets/{site}"
    - "GET /api/v1/builder/sites"
    - "GET /api/v1/builder/sites/{site}"
    - "GET /api/v1/builder/sites/{site}/deploy-hook"
    - "GET /api/v1/builder/sites/{site}/folders"
    - "GET /api/v1/builder/sites/{site}/form-targets"
    - "GET /api/v1/builder/sites/{site}/forms"
    - "GET /api/v1/builder/sites/{site}/media"
    - "GET /api/v1/builder/sites/{site}/pages"
    - "GET /api/v1/builder/sites/{site}/pages/{page}"
    - "GET /api/v1/builder/sites/{site}/pages/{page}/steps"
    - "GET /api/v1/builder/sites/{site}/pages/{page}/versions"
    - "GET /api/v1/builder/sites/{site}/pages/{page}/versions/{version}/changes"
    - "GET /api/v1/builder/sites/{site}/publishes"
    - "GET /api/v1/builder/sites/{site}/registry"
    - "GET /api/v1/builder/sites/{site}/samples"
    - "GET /api/v1/builder/sites/{site}/schemas"
    - "GET /api/v1/builder/sites/{site}/sections"
    - "GET /api/v1/builder/sites/{site}/sections/{section}"
    - "GET /api/v1/builder/sites/{site}/sections/{section}/pages"
    - "GET /api/v1/builder/sites/{site}/sheet"
    - "GET /api/v1/builder/sites/{site}/theme"
    - "GET /api/v1/content/{schema}"
    - "GET /api/v1/content/{schema}/aggregate"
    - "GET /api/v1/content/{schema}/cursor"
    - "GET /api/v1/content/{schema}/stream"
    - "GET /api/v1/content/{schema}/{id}"
    - "GET /api/v1/content/{schema}/{id}/relations/{field}"
    - "GET /api/v1/content/{schema}/{id}/revisions"
    - "GET /api/v1/delivery/{schema}"
    - "GET /api/v1/delivery/{schema}/{id}"
    - "GET /api/v1/gdpr/export/sections"
    - "GET /api/v1/health"
    - "GET /api/v1/schemas"
    - "GET /api/v1/schemas/{name}"
    - "GET /healthz"
    - "GET /readyz"
    - "PATCH /api/admin/graphql/persisted-queries/*"
    - "POST /api/admin/admin-tokens"
    - "POST /api/admin/admin-tokens/{id}/rotate"
    - "POST /api/admin/auth/device"
    - "POST /api/admin/auth/device/token"
    - "POST /api/admin/auth/device/{user_code}/approve"
    - "POST /api/admin/auth/device/{user_code}/deny"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/auth/logout"
    - "POST /api/admin/auth/mfa-verify"
    - "POST /api/admin/auth/refresh"
    - "POST /api/admin/config-sync/export"
    - "POST /api/admin/content/{id}/schedule-conflicts"
    - "POST /api/admin/debug/gc-config"
    - "POST /api/admin/gdpr/erase"
    - "POST /api/admin/gdpr/export"
    - "POST /api/admin/gdpr/subject-digests"
    - "POST /api/admin/graphql/persisted-queries"
    - "POST /api/admin/graphql/persisted-queries/*"
    - "POST /api/admin/license/renew"
    - "POST /api/admin/migrate/apply"
    - "POST /api/admin/plugins/{name}/config/reset"
    - "POST /api/admin/schemas"
    - "POST /api/admin/schemas/import"
    - "POST /api/admin/schemas/migrate"
    - "POST /api/admin/schemas/presets"
    - "POST /api/admin/schemas/presets/{id}"
    - "POST /api/admin/schemas/{name}/apply-pending"
    - "POST /api/admin/schemas/{name}/preview"
    - "POST /api/admin/setup"
    - "POST /api/admin/users"
    - "POST /api/v1/auth/token"
    - "POST /api/v1/builder/connections"
    - "POST /api/v1/builder/forms/submit"
    - "POST /api/v1/builder/preview/verify"
    - "POST /api/v1/builder/sites"
    - "POST /api/v1/builder/sites/draft"
    - "POST /api/v1/builder/sites/media"
    - "POST /api/v1/builder/sites/preset"
    - "POST /api/v1/builder/sites/{site}/archive"
    - "POST /api/v1/builder/sites/{site}/assistant"
    - "POST /api/v1/builder/sites/{site}/deploy-hook/test"
    - "POST /api/v1/builder/sites/{site}/media/{id}/publish"
    - "POST /api/v1/builder/sites/{site}/pages"
    - "POST /api/v1/builder/sites/{site}/pages/{page}/archive"
    - "POST /api/v1/builder/sites/{site}/pages/{page}/preview-token"
    - "POST /api/v1/builder/sites/{site}/pages/{page}/versions"
    - "POST /api/v1/builder/sites/{site}/pages/{page}/versions/{version}/restore"
    - "POST /api/v1/builder/sites/{site}/preview-key/rotate"
    - "POST /api/v1/builder/sites/{site}/publish"
    - "POST /api/v1/builder/sites/{site}/sections"
    - "POST /api/v1/builder/sites/{site}/sections/{section}/archive"
    - "POST /api/v1/content/{schema}"
    - "POST /api/v1/content/{schema}/bulk"
    - "POST /api/v1/gdpr/erase"
    - "POST /api/v1/gdpr/erase/step-up/email"
    - "POST /api/v1/gdpr/export"
    - "POST /api/v1/gdpr/export/step-up/email"
    - "PUT /api/admin/analytics/gdpr/export-sections"
    - "PUT /api/admin/analytics/gdpr/export-step-up"
    - "PUT /api/admin/config"
    - "PUT /api/admin/plugins/{name}/config"
    - "PUT /api/admin/schemas/canvas-layout"
    - "PUT /api/admin/schemas/form-erasure"
    - "PUT /api/admin/schemas/{name}"
    - "PUT /api/admin/schemas/{name}/fields/{field}/rename"
    - "PUT /api/admin/schemas/{name}/rename"
    - "PUT /api/admin/tenant-features/{tenant}"
    - "PUT /api/admin/users/{id}/memberships"
    - "PUT /api/admin/users/{id}/password"
    - "PUT /api/admin/users/{id}/roles"
    - "PUT /api/admin/users/{id}/state"
    - "PUT /api/v1/builder/registry"
    - "PUT /api/v1/builder/sites/sheet"
    - "PUT /api/v1/builder/sites/{site}"
    - "PUT /api/v1/builder/sites/{site}/deploy-hook"
    - "PUT /api/v1/builder/sites/{site}/pages/{page}"
    - "PUT /api/v1/builder/sites/{site}/pages/{page}/blocks/{block}"
    - "PUT /api/v1/builder/sites/{site}/pages/{page}/steps"
    - "PUT /api/v1/builder/sites/{site}/sections/{section}"
    - "PUT /api/v1/builder/sites/{site}/theme"
    - "PUT /api/v1/content/{schema}/{id}"
    - "PUT /api/v1/content/{schema}/{id}/publish"
    - "PUT /api/v1/content/{schema}/{id}/relations/{field}"
    - "PUT /api/v1/content/{schema}/{id}/revisions/{rev_id}/restore"
    - "PUT /api/v1/content/{schema}/{id}/unpublish"
verified:
  engine: v0.70.1
  console: v0.36.0
---

This page lists the routes LyEve serves, grouped by what you do with them. A route that no
feature page covers is listed here in full. For a feature's own routes, this page gives the
paths and links the feature's page, which holds the request and response shapes.

Paths under `/api/admin/` are on the Admin API, port `3001` by default. Paths under `/api/v1/`
are on the Content API, port `3002`. [Core concepts](../concepts/index.md) explains the two.

A route of a feature your license does not cover answers `404` with
`The requested endpoint does not exist.`, the same as a path that was never there. A paid
part of a free feature answers `402` and names the feature it needs. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

An error answer carries `error`, a message for people, and often `code`, a stable value for
code. For example, a full address list answers
`{"error": "a tenant holds at most 500 address entries", "code": "rate_limit.list_full"}`.
Branch on the code, not the message. Each feature page lists its codes.

The examples on this page use `$TOKEN`, a session token from sign-in (see
[Authenticate](#authenticate)). They read and write a content type named `article`, with the
text fields `title` and `body` and the integer field `views`.
[Schema changes](../features/schema-changes.md) shows how to create a content type.

:::tip[Ask the instance]
Each instance describes its own routes as OpenAPI documents. Each one lists what this
instance runs right now.

- `GET /api/admin/openapi/public.json` covers the Content API and every route outside
  `/api/admin`, including the URLs your flows answer on. It takes the `admin` or `super_admin`
  role.
- `GET /api/admin/openapi/admin.json` covers the `/api/admin` routes and takes `super_admin`.
- `GET /api/admin/openapi.json` answers every signed-in role. A super admin gets the whole
  document. Anyone else gets the routes outside `/api/admin` and the `/api/admin` operations
  their role may call.

In LyEve Console, an admin opens **Delivery > API reference** to browse them.
:::

## Authenticate

| Credential | Send it as | Use it for |
|---|---|---|
| Session token | `Authorization: Bearer <token>` | A person, or code acting as one. It works on both APIs. The [quickstart](../getting-started/quickstart.md) shows how to get one |
| Session cookie | `__Host-sys_session` when `SECURE_COOKIE=true`, `sys_session` over plain HTTP | A browser, such as the console. A request that changes data also sends `X-CSRF-Token` with the `csrf_token` from sign-in |
| API key | `X-API-Key: ly_...` | A site, app or service calling the Content API. The Admin API answers a key that holds the `admin` or `super_admin` role with `401`. See [API keys](../features/api-keys.md) |
| Admin token | `Authorization: Bearer lyat_...` | A script or CI job calling the Admin API. Every other listener answers it with `401`. See [admin tokens](../how-to/admin-tokens.md) |

A super admin picks a tenant with `X-Tenant-ID: <slug>`. A slug that names no tenant answers
`404` with `tenant not found`. The header has no effect for any other caller, who always acts in
the tenant their credential belongs to. See [Tenants](../features/tenants.md).

| Method | Path | Who | Does |
|---|---|---|---|
| `POST` | `/api/admin/auth/login` | Anyone, rate limited | Sign in with `email`, `password` and an optional `tenant`. Answers `user`, `token`, `csrf_token` and `refresh_token`, and sets the session cookie. With [trusted devices](../features/trusted-devices.md) on, it also answers `risk`, the sign-in's risk assessment |
| `POST` | `/api/admin/auth/mfa-verify` | Anyone, rate limited | Finish a sign-in that answered `{"mfa_required": true, "challenge_token": "..."}`. Send `challenge_token` and `code` |
| `POST` | `/api/admin/auth/refresh` | Anyone, rate limited | Trade `refresh_token` for a new `token`, `refresh_token`, `csrf_token` and `expires_in`. A refresh token lasts `REFRESH_TOKEN_TTL_SECS`, 30 days by default. Within ten seconds, a second trade of the same `refresh_token` answers the same new token. A third answers `409` with the code `AUTH_TOKEN_ROTATED`, and the session stays. A trade after the ten seconds ends the session with `401` |
| `POST` | `/api/admin/auth/logout` | Signed in | End the session. An optional `refresh_token` in the body is revoked too |
| `GET` | `/api/admin/auth/me` | Signed in | The caller's `id`, `email` and `roles` |
| `GET` | `/api/admin/auth/memberships` | Signed in | The tenants the caller belongs to |
| `GET` | `/api/admin/auth/sign-in-routes` | Anyone | The ways in that features add under `/api/admin/auth/`, such as a sign-in link by email. Answers `routes`, each with `method` and `path`. A feature withheld from the tenant is left out |
| `GET` | `/api/admin/auth/brand` | Anyone, rate limited | The tenant's `name`, `logo_url`, `accent` and `favicon_url`, for a sign-in page. Each is empty until the tenant saves its brand, and without the `multitenant-customization` feature |
| `POST` | `/api/v1/auth/token` | Anyone, rate limited | Sign in on the Content API with `email`, `password` and an optional `tenant`. Answers `token` and `expires_in`, in seconds. An account with a second factor gets the `mfa_required` challenge instead, finished at `mfa-verify` |

A session token lasts `JWT_EXPIRY_SECS`, 900 seconds by default. Five failed sign-ins for one
account within 15 minutes lock it for the rest of the window. A locked account answers exactly
like a wrong password.

## Read and write content

These are the Content API routes your sites and apps call. Every one takes a credential: a
session token, or an API key whose scopes allow the action (`read` for `GET`, `write` for
`POST` and `PUT`, `delete` for `DELETE`). A write also needs one of the roles in the **Who**
column, on the token or on the key. `{schema}` is the content type's name. Field values
travel under `data`.

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/v1/schemas` | Any credential | List the content types the caller may read, with their fields. The others are left out |
| `GET` | `/api/v1/schemas/{name}` | A caller who may read the type | One content type. Any other caller gets `403` |
| `GET` | `/api/v1/content/{schema}` | Any credential | List entries. Answers a bare array |
| `GET` | `/api/v1/content/{schema}/cursor` | Any credential | List with a cursor, for walking a large set |
| `GET` | `/api/v1/content/{schema}/stream` | Any credential | Follow the content type's changes as Server-Sent Events. See [Follow changes](#follow-changes) |
| `GET` | `/api/v1/content/{schema}/aggregate` | Any credential | Count the entries, or the entries for each value of one field. See [Count entries](#count-entries) |
| `GET` | `/api/v1/content/{schema}/{id}` | Any credential | One entry. An entry that is not published answers `404` unless the caller may read drafts |
| `POST` | `/api/v1/content/{schema}` | `editor`, `admin`, `super_admin` | Create an entry from `{"data": {...}}` |
| `POST` | `/api/v1/content/{schema}/bulk` | `editor`, `admin`, `super_admin` | Create several entries in one call |
| `PUT` | `/api/v1/content/{schema}/{id}` | `editor`, `admin`, `super_admin` | Update the fields the body carries |
| `DELETE` | `/api/v1/content/{schema}/{id}` | `editor`, `admin`, `super_admin` | Delete an entry |
| `PUT` | `/api/v1/content/{schema}/{id}/publish` | `editor`, `admin`, `super_admin` | Publish an entry |
| `PUT` | `/api/v1/content/{schema}/{id}/unpublish` | `editor`, `admin`, `super_admin` | Take an entry back to draft |
| `GET` | `/api/v1/content/{schema}/{id}/relations/{field}` | Any credential | The entries linked through a relation field, as `{"data": [...], "total": n}` |
| `PUT` | `/api/v1/content/{schema}/{id}/relations/{field}` | `editor`, `admin`, `super_admin` | Replace the linked entries with `{"ids": [...]}`, at most 1,000 ids. More answers `422` |
| `GET` | `/api/v1/content/{schema}/{id}/revisions` | Any credential | An entry's revisions, kept when [content history](../features/content-history.md) is on for the type. Empty when none are stored |
| `PUT` | `/api/v1/content/{schema}/{id}/revisions/{rev_id}/restore` | `editor`, `admin`, `super_admin` | Restore a revision as a new one |

[Access rules](../features/access-rules.md) can narrow any of these per role and content type.
A write that sets a relation also needs read access to the content type the relation points at.
See [Relations](../concepts/data-model.md#relations).

On a content type with draft and publish, a caller may read drafts when it holds both the read
and the update permission on that type. An API key with no `admin` or `super_admin` role also
needs the read and the update scope on it, which `content:read` with `content:write`, or
`content.<schema>:read` with `content.<schema>:update`, grant. Every other caller gets
published entries only. A read by id of a draft or an archived entry answers `404`, and
revisions and related entries leave them out. For a caller who may read drafts, the cursor list
holds entries of every status. A response that can carry drafts is served with
`Cache-Control: private, no-store`, so no shared cache keeps it.

```bash
curl -X POST http://localhost:3002/api/v1/content/article \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Hello", "body": "First post"}}'
```

The answer is `201` with the new entry. `id` is the entry's id, which the routes above take as
`{id}`. A field the body left out holds `null`.

```json
{
  "id": "129efd36-afc2-469c-8e81-182bac04d987",
  "data": {
    "body": "First post",
    "id": "129efd36-afc2-469c-8e81-182bac04d987",
    "title": "Hello",
    "views": null
  },
  "created_at": "2026-12-17T15:48:27.786735Z",
  "updated_at": "2026-12-17T15:48:27.786735Z"
}
```

### Query parameters

| Parameter | On | Does |
|---|---|---|
| `limit`, `offset` | The list | Page by offset. `limit` runs from 1 to 200 and defaults to 25 |
| `limit`, `cursor` | The cursor list | Page by cursor. `limit` defaults to 20 and is held between 1 and 200, so a value over 200 gives 200 and a value under 1 gives 1. A value that is not a number answers `400` |
| `filters[<field>]=<value>` | The list | Keep entries whose field equals the value. `filters[<field>][<op>]=<value>` compares with another operator. See [Filter and sort a list](#filter-and-sort-a-list). On a content type with draft and publish, the list holds published entries unless you name `filters[_status]`. A status other than `published` answers `403` unless the caller may read drafts |
| `sort` | The list and the cursor list | Order by a field, `sort=field` or `sort=-field` for the reverse order. See [Filter and sort a list](#filter-and-sort-a-list) |
| `populate`, `depth` | The list, the cursor list and single reads | Return related entries inline. `depth` runs from 0 to 10. One read serves at most 5,000 related entries and 32 MiB of them. See [the data model](../concepts/data-model.md#relations) |
| `fields` | The list, the cursor list and single reads | Return only the named fields in each entry's `data`, such as `fields=title,slug`. A relation field returns both its `<field>_id` and, with `populate`, the related entry. Every entry keeps `id`, `created_at` and `updated_at`. A field you cannot read answers `400`, whether the content type has no such field or an access rule hides it from you |
| `locale` | The list, the cursor list and single reads | Read the entry in a language, such as `fr` or `pt-BR`. Without it, the `Accept-Language` header decides. It takes effect when [localization](../features/localization.md) runs, which it does on every install unless `LYEVE_PLUGINS` leaves it out |

Use `curl -g` when a URL carries `filters[...]`, so curl does not read the brackets itself.

The cursor list answers `{"data": [...], "next_cursor": "..."}`. Send `next_cursor` back as
`cursor` for the next page. `next_cursor` is empty on the last page. A full page always carries
one, so a set whose size is a multiple of `limit` ends on an empty page. Cursor paging stays
fast deep into a large set and never repeats an entry when rows change during the walk. Offset
paging lets you jump to a page number.

### Filter and sort a list

A filter written `filters[<field>]=<value>` keeps the entries whose field equals the value, and
`filters[<field>][eq]=<value>` means the same. Any other operator goes in the second bracket,
such as `filters[title][contains]=launch`. Conditions combine with AND. Filter a `belongs_to`
relation by its column, such as `filters[author_id]=<uuid>`.

| Operator | Keeps the entries whose field |
|---|---|
| `ne` | does not equal the value, or holds no value |
| `gt`, `gte`, `lt`, `lte` | is above, at or above, below, or at or below the value |
| `contains` | contains the text, without regard to case |
| `ncontains` | does not contain the text, or holds no value |
| `in` | equals one of the values |
| `nin` | equals none of the values, or holds no value |
| `empty` | holds no value, with `true`, or holds one, with `false` |

Each field type takes these operators besides equality:

| Field | Operators |
|---|---|
| `text`, `rich_text`, `email`, `url`, `uid` and `id` | `ne`, `contains`, `ncontains`, `in`, `nin`, `empty` |
| `number`, `integer`, `decimal` | `ne`, `in`, `nin`, `empty`, `gt`, `gte`, `lt`, `lte` |
| `belongs_to` relation, by its column | `ne`, `in`, `nin`, `empty` |
| `boolean` | `ne`, `empty` |
| `date`, `datetime`, `created_at`, `updated_at` | `ne`, `empty`, `gt`, `gte`, `lt`, `lte` |
| `media`, `json` | `empty` |
| `_status` | equality only |

- `in` and `nin` repeat the key once for each value, up to 50:
  `filters[status][in]=open&filters[status][in]=held`. A list binds at most 200 values across
  all its conditions.
- `contains` reads `%`, `_` and the backslash as themselves. A `contains` or `ncontains` value
  takes at most 255 characters.
- `empty=true` matches a field with no value at all. It also matches an empty string in a text
  or media field and an empty list in a media field. In a json field, it matches a JSON null, an
  empty string, an empty list and an empty object.
- A text field with `options` matches the exact value on every database. Other text follows the
  database's collation. On SQL Server, and on MySQL with a PAD SPACE collation, such a
  comparison ignores trailing spaces.
- An operator the field's type does not take, a value the field cannot hold, or a field the
  content type does not have answers `400`. A field an access rule hides from you answers `403`
  for every operator.

**Filter on a related entry's fields.** A key can be a path of relation fields that ends in a
field of the last related type: `filters[author.name][contains]=Ann`, `filters[tags.slug]=go`
or `filters[author.company.name]=Acme`. A path crosses at most two relations, counting one it
ends on, and the last field takes the operators its type takes. A positive operator keeps an
entry with at least one related entry for which it holds. `ne`, `ncontains` and `nin` keep an
entry with none, an entry with no related entry included. A related entry counts only when you
could read it: in your tenant, not deleted, and a draft only when you may read that type's
drafts. A list takes at most four path conditions. A path cannot sort. A longer path, a step
that is not a relation, a field the related type does not have, and a type or field you may not
read answer `400`.

**Sort.** `sort=<field>` orders the list and the cursor list from the lowest value, and
`sort=-<field>` from the highest. It takes `created_at`, `updated_at` and `number`, `integer`,
`decimal`, `date` and `datetime` fields. Entries with no value come last in both directions on
every database, and entries with equal values follow their id, so pages neither repeat nor skip
an entry. Without `sort` the list is newest first and the cursor list follows the entry id. On
the cursor list, `next_cursor` stays the id of the last entry. A sorted page answers `400` when
its cursor names an entry you could not read or one that no longer exists. A sort on any other
field answers `400`, and a sort on a field an access rule hides from you answers `403`. The
cursor list takes no filters.

```bash
curl -g "http://localhost:3002/api/v1/content/article?filters[title][contains]=launch&filters[views][gte]=100&sort=-views" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a bare array of the entries whose title contains "launch" in any case and whose
`views` is 100 or more, highest first:

```json
[
  {
    "id": "02e5abe8-6081-4fcf-bc3b-b80b2e77e1a1",
    "data": { "body": "x", "title": "Our launch plan", "views": 250 },
    "created_at": "2026-12-17T15:48:27.795279Z",
    "updated_at": "2026-12-17T15:48:27.795279Z"
  },
  {
    "id": "bf47e991-b1c8-4454-a4a5-74e776d12162",
    "data": { "body": "y", "title": "Launch day", "views": 120 },
    "created_at": "2026-12-17T15:48:27.803151Z",
    "updated_at": "2026-12-17T15:48:27.803151Z"
  }
]
```

### Count entries

`GET /api/v1/content/{schema}/aggregate` counts the entries the list serves you, and takes the
same filters. With `group_by`, it also counts the entries for each value of one field:

```bash
curl "http://localhost:3002/api/v1/content/ticket/aggregate?group_by=status" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"count": 41, "groups": [{"value": "open", "count": 30}, {"value": "closed", "count": 9}, {"value": null, "count": 2}], "more": false}
```

`group_by` takes a `text` field with `options`, a `boolean` field or a `belongs_to` relation. Any
other field answers `422`, and a field an access rule hides from you answers `403`. Entries with
no value are counted under `null`. `groups` holds the 200 largest groups, and `more` is `true`
when there are others. Without `group_by`, `groups` is empty.

### Public delivery

The delivery routes serve the published entries of the content types marked
with `"public_delivery": true` to anyone, with no credential, in answers a CDN
may cache. The tenant comes from the host, and a request that carries a token,
an API key or a session answers `400`. See
[public content delivery](../features/content-delivery.md).

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/v1/delivery/{schema}` | Anyone, rate limited | List the published entries. Answers a bare array. Takes `limit`, `offset`, `filters[<field>]`, `sort`, `populate`, `depth` and `fields` |
| `GET` | `/api/v1/delivery/{schema}/{id}` | Anyone, rate limited | One published entry. Takes `populate`, `depth` and `fields`. An entry that is not published, or an id not in lower case with hyphens, answers `404` |

### Follow changes

`GET /api/v1/content/{schema}/stream` keeps the connection open and sends one Server-Sent
Event for each entry created, updated or deleted in the content type, in your tenant. It
replays nothing written before it opened.

```bash
curl -N http://localhost:3002/api/v1/content/article/stream \
  -H "Authorization: Bearer $TOKEN"
```

```text
: connected to article stream

data: {"data":{"body":"First post","id":"ca209afd-5e98-415b-b206-2e9639a47bbe","title":"Hello","views":null},"event":"after_create","schema":"article"}

: heartbeat
```

- `event` is `after_create`, `after_update` or `after_delete`. `data` is the entry after the
  change, or as it was before a delete, without the fields a read withholds from the caller.
  Relations are not populated and translations are not applied. A change to a draft reaches
  only a caller who may read drafts.
- A `: heartbeat` comment line arrives every 10 seconds, so a proxy keeps an idle stream open.
- The stream ends when the token expires, the credential is revoked, or the caller can no
  longer read the content type. It sends one last event named `error`, such as
  `{"error": "credential expired or revoked"}`, and closes.
- A change carries no event `id`, so a client that reconnects cannot resume where it stopped.
  Reconnect with a valid credential, then read the list once to pick up what changed in
  between. A client that reads more slowly than changes arrive misses some of them.
- One credential holds at most 8 open streams and one tenant at most 128. The next one answers
  `429` `too many open change streams` with `Retry-After: 10`.
- A browser's `EventSource` cannot send an `Authorization` header, so read the stream with
  `fetch` or from your server.

### Updating an entry

`PUT /api/v1/content/{schema}/{id}` writes only the fields the body carries. Every other field
keeps its stored value and no default is filled in. A field that is present gets every rule of
the content type. A `null` or empty value for a required field answers `422`, and a unique
value another entry holds answers `409`. A rule that spans fields is checked against the stored
entry with the update laid over it, whenever the body names one of its fields.

An update body of `{"data": {"title": null}}` on the `article` example answers `422`, with one
item in `errors` for each field that failed:

```json
{"errors":[{"field":"title","message":"The field title is required.","code":"VALIDATION_REQUIRED","rule":"required"}]}
```

An update, or a restored revision, never changes an entry's `_status`. A `_status` in an update
body is ignored. A client that writes back a body it read earlier cannot publish an entry that
an editor has since taken back to draft. Move an entry between draft and published with the
`publish` and `unpublish` routes.

### Serve a content type over some transports only

A content type is served over REST, and over [GraphQL](../features/graphql-api.md) and
[gRPC](../features/grpc-api.md) when those features run. An optional `transports` block on the
content type narrows that. Set it when you create or save the content type with
`POST /api/admin/schemas` or `PUT /api/admin/schemas/{name}`:

```json
{
  "name": "article",
  "fields": [{ "name": "title", "field_type": "text" }],
  "transports": { "rest": "rw", "graphql": "r", "grpc": "off" }
}
```

| Mode | Meaning |
|---|---|
| `rw` | Reads and writes. A transport you leave out of the block gets this |
| `r` | Reads only. A write over REST answers `405` with `content type is read-only over this transport` |
| `w` | Writes only. A read over REST answers `405` with `content type is write-only over this transport` |
| `off` | Not served. The Content API answers `404` with `content type not found`, GraphQL has no type for it, and the gRPC catalog leaves it out |

Over gRPC, the refused direction answers `FAILED_PRECONDITION`. An unknown transport name or mode
answers `422` when you save. A typo such as `"graphqll": "off"` is refused, so it cannot leave a
content type served where you meant to stop it:

```json
{"code":"http_422","error":"invalid content type: transports: unknown transport \"graphqll\": want \"rest\", \"graphql\" or \"grpc\"","request_id":"71458bb05397be03e2b72a2ec73839e7"}
```

## Admin API routes

Each group below is folded. Open the one you need.

<details>
<summary>First run</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/setup` | Anyone | `{"setup_required": true}` until the first account exists |
| `POST` | `/api/admin/setup` | The setup token | Create the first `super_admin` from `email`, `password` and `setup_token`. The token can come in the `X-Setup-Token` header instead. Answers `201` with `user`, `token` and `csrf_token` |
| `GET` | `/api/admin/setup/status` | The setup token, in `X-Setup-Token` | In setup mode only: which settings are missing, with the lines to set. See [Installation](../getting-started/installation.md) |

</details>

<details>
<summary>Content types</summary>

[Schema changes](../features/schema-changes.md) covers each of these with its body and answer.

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/schemas` | Signed in | List content types |
| `GET` | `/api/admin/schemas/{name}` | Signed in | One content type |
| `GET` | `/api/admin/schemas/{name}/stats` | Signed in | How many entries your tenant holds, and when one last changed |
| `GET` | `/api/admin/schemas/json-schema` | `admin` | The JSON Schema of a content type definition. See [Check a definition before you save it](../features/schema-changes.md#check-a-definition-before-you-save-it) |
| `POST` | `/api/admin/schemas` | `admin` | Create or save a content type |
| `PUT` | `/api/admin/schemas/{name}` | `admin` | Save a content type |
| `DELETE` | `/api/admin/schemas/{name}` | `admin` | Delete a content type |
| `PUT` | `/api/admin/schemas/{name}/rename` | `admin` | Rename a content type |
| `DELETE` | `/api/admin/schemas/{name}/rename` | `admin` | Abandon a rename that stopped partway, under either name. The content type goes back to its old name |
| `PUT` | `/api/admin/schemas/{name}/fields/{field}/rename` | `admin` | Rename a field to `{"new_name": "..."}` |
| `POST` | `/api/admin/schemas/{name}/preview`, `.../preview-ddl` | `admin` | Show the database statements a save would run, without running them. The body is the content type |
| `GET` | `/api/admin/schemas/{name}/history` | `super_admin` | What each save ran against the table, and what is still queued |
| `POST` | `/api/admin/schemas/{name}/apply-pending` | `super_admin`, signed-in session | Run the queued changes for one content type |
| `GET` | `/api/admin/migrate` | `super_admin` | Every queued change on the instance |
| `POST` | `/api/admin/migrate/apply` | `super_admin`, signed-in session | Run every queued change |
| `POST` | `/api/admin/schemas/migrate` | `super_admin`, signed-in session | Run every queued change |
| `GET` | `/api/admin/schemas/export` | `admin` | Download every content type as a bundle |
| `POST` | `/api/admin/schemas/import` | `super_admin` | Load a bundle. See [Moving content types between projects](content-type-portability.md) |
| `GET`, `POST` | `/api/admin/schemas/presets` | `admin` | List presets, or save one of your own. Saving needs the `schema-pro` feature |
| `POST` | `/api/admin/schemas/presets/{id}` | `admin` | Create the content types a preset holds. See [Schema presets](schema-presets.md) |
| `DELETE` | `/api/admin/schemas/presets/{id}` | `admin` | Delete a preset you saved |
| `GET`, `PUT` | `/api/admin/schemas/canvas-layout` | `admin` | The schema canvas layout. Saving it needs the `schema-pro` feature |
| `POST` | `/api/admin/config-sync/export`, `/api/admin/config-sync/diff`, `/api/admin/config-sync/apply` | `super_admin`, signed-in session | Export, compare or apply a configuration bundle. Needs the `config-sync` feature. See [Promote configuration](../features/promote-configuration.md) |

</details>

<details>
<summary>Users, memberships and admin tokens</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/users` | `super_admin` | List users, as a bare array. `limit` runs from 1 to 200 and defaults to 25. `q` keeps the accounts whose email address contains it, without regard to case, and `role` the accounts that hold that role, named exactly. Each takes at most 200 characters |
| `POST` | `/api/admin/users` | `super_admin` | Create a user from `email`, `password` and `roles`. A user with `super_admin` also takes your `current_password`, or an `mfa_code` with two-factor authentication |
| `PUT` | `/api/admin/users/{id}/roles` | `super_admin` | Replace a user's roles. Granting `super_admin` to an account that lacks it also takes your `current_password` or an `mfa_code` |
| `PUT` | `/api/admin/users/{id}/state` | `super_admin` | Disable or enable a user with `disabled` |
| `PUT` | `/api/admin/users/{id}/password` | `super_admin` | Set a password from `{"password": "...", "current_password": "..."}`, where `current_password` is yours. With two-factor authentication, send `mfa_code` instead. It must meet the password policy, or the answer is `422`. Every session the user held ends |
| `DELETE` | `/api/admin/users/{id}` | `super_admin` | Delete a user |
| `GET` | `/api/admin/users/{id}/memberships` | `super_admin`, signed-in session | The tenants a user belongs to, and the roles held in each |
| `PUT` | `/api/admin/users/{id}/memberships` | `super_admin`, signed-in session | Grant a tenant with `{"tenant_id": "...", "roles": [...]}`. Granting it again replaces the roles |
| `DELETE` | `/api/admin/users/{id}/memberships/{tenant}` | `super_admin`, signed-in session | Remove a membership |
| `GET` | `/api/admin/tenant-members/{tenant}` | `super_admin`, signed-in session | Every member of one tenant |
| `GET`, `POST` | `/api/admin/admin-tokens` | `admin`, signed-in session | List admin tokens, or create one. The list takes `q`, which matches a token's name, prefix, owner's email and grants without regard to case, and `status`: `active`, `expired`, `revoked` or `replaced`. Both narrow the list before it is paged, and the total counts what they keep |
| `GET` | `/api/admin/admin-tokens/grants` | `admin`, signed-in session | The grants a token can carry |
| `POST` | `/api/admin/admin-tokens/{id}/rotate` | `admin`, signed-in session | Issue a replacement token |
| `DELETE` | `/api/admin/admin-tokens/{id}` | `admin`, signed-in session | Revoke a token |
| `GET` | `/api/admin/admin-tokens/{id}/requests` | `admin`, signed-in session | The token's request log |

"Signed-in session" in the **Who** column means a person's session token or cookie. An API key
or an admin token is refused there with `403`. Creating and
rotating an admin token also take your `password`, or an `mfa_code` when you have a second
factor. [Users, roles and permissions](../guides/user/roles-and-permissions.md) explains roles
and memberships.

</details>

<details>
<summary>Sign in a command-line tool</summary>

A tool on a machine without a browser starts a sign-in, shows the person a code, and polls
until the person approves the code in the console.

| Method | Path | Who | Does |
|---|---|---|---|
| `POST` | `/api/admin/auth/device` | Anyone, rate limited | Start a sign-in from `{"client_name": "..."}`, the tool's name the person sees when approving, up to 64 characters. Answers `device_code`, `user_code`, `verification_uri`, `verification_uri_complete`, `expires_in` (600 seconds) and `interval` (5 seconds between polls) |
| `POST` | `/api/admin/auth/device/token` | Anyone, rate limited | Poll with `device_code` until the sign-in is approved |
| `GET` | `/api/admin/auth/device/{user_code}` | `admin`, signed-in session, rate limited | Look up a pending sign-in |
| `POST` | `/api/admin/auth/device/{user_code}/approve` | `admin`, signed-in session, rate limited | Approve it with your `password` or an `mfa_code` |
| `POST` | `/api/admin/auth/device/{user_code}/deny` | `admin`, signed-in session, rate limited | Refuse it |

`verification_uri` is the console page at `LYEVE_CONSOLE_URL` followed by `/admin/device`. A
production instance without `LYEVE_CONSOLE_URL` answers the start with `503` and
`Device sign-in is not configured on this engine.`

</details>

<details>
<summary>Features, license and configuration</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/plugins/status` | `admin` | Every feature with `compiled`, `entitled`, `requested` and `active`, its `phase`, a `reason` or `last_error` when it is off, a `manifest` with `label`, `description`, `category` and `maturity`, and the `routes` a running feature serves. An `admin` without `super_admin` gets `compiled` and `plugins` only, each row without `version`, `last_error` or a true `requested` |
| `GET` | `/api/admin/plugins/running` | Signed in | `plugins`, the features serving your tenant, and `withheld`, the ones that run but are withheld from it |
| `GET` | `/api/admin/plugins/{name}/schema` | `admin` | The JSON Schema of a feature's settings |
| `GET` | `/api/admin/plugins/{name}/config` | `admin` | A feature's saved settings |
| `PUT` | `/api/admin/plugins/{name}/config` | `super_admin` | Save a feature's settings. A key the feature's schema does not list answers `422` with `not a setting of plugin <name>: <keys>`, and nothing is saved. A feature with no settings answers `404` with `no configuration schema for plugin: <name>` |
| `POST` | `/api/admin/plugins/{name}/config/reset` | `super_admin` | Put a feature's settings back to the defaults |
| `GET` | `/api/admin/entitlements` | `admin` | What the license grants. See [Licensing and tiers](../concepts/licensing-and-tiers.md) |
| `GET` | `/api/admin/license` | Signed in | `links` for managing the license, and `renew`, whether the renew route accepts a key |
| `POST` | `/api/admin/license/renew` | `super_admin`, signed-in session | Apply a license with no restart, from `{"license_key": "..."}` |
| `GET`, `PUT` | `/api/admin/tenant-features/{tenant}` | `super_admin`, signed-in session | The features withheld from one tenant |
| `GET` | `/api/admin/config` | `super_admin` | Every setting and the layer it came from |
| `PUT` | `/api/admin/config` | `super_admin` | Store settings in the admin layer. A setting the environment or the file pins is refused and named. See [Configuration](configuration.md) |
| `GET` | `/api/admin/security/controls` | `super_admin` | Which security controls are enforcing. See [Security controls](../trust/security-controls.md) |
| `GET` | `/api/admin/openapi/public.json` | `admin` | OpenAPI for the Content API and every route outside `/api/admin` |
| `GET` | `/api/admin/openapi/admin.json` | `super_admin` | OpenAPI for the `/api/admin` routes |
| `GET` | `/api/admin/openapi.json` | Signed in | The whole document for a super admin. For any other role, every route outside `/api/admin` and the `/api/admin` operations that role may call |

A build without license support answers `404` on both license routes and reports
`"license_module": false` from the entitlements route.

</details>

<details>
<summary>Privacy requests</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `POST` | `/api/admin/gdpr/export` | `super_admin`, rate limited | Export everything the instance holds about one person. `503` with `the subject's addresses could not be read; export was not attempted` when nothing was read |
| `POST` | `/api/admin/gdpr/erase` | `super_admin`, rate limited | Erase it. `200` means every part was erased. `207` means part of it did not finish and a repeat finishes it, or that rows mixed with another account's data were kept. `503` means nothing was erased |
| `POST` | `/api/admin/gdpr/subject-digests` | `super_admin`, rate limited | From `{"identifier": "..."}`, every value an audit log entry about that person can carry, to filter the audit log by |
| `GET`, `PUT` | `/api/admin/schemas/form-erasure` | `admin` | What an erasure does with the tenant's form submissions: `auto`, `soft` or `hard` |
| `GET` | `/api/v1/gdpr/export/sections` | Signed-in session | The sections of their own data a person may export |
| `POST` | `/api/v1/gdpr/export` | Signed-in session, once an hour | A person's own data as NDJSON |
| `POST` | `/api/v1/gdpr/export/step-up/email` | Signed-in session | Mail the person a code their export asks for |
| `POST` | `/api/v1/gdpr/erase` | Signed in | Erase the caller's own account and data. Answers `202` and runs in the background |
| `POST` | `/api/v1/gdpr/erase/step-up/email` | Signed-in session | Mail the person a code their erasure asks for |
| `GET`, `PUT` | `/api/admin/analytics/gdpr/export-sections`, `/api/admin/analytics/gdpr/export-roles` | `admin`, signed-in session | The sections the tenant offers, and the roles that may export their data and erase their account |
| `GET`, `PUT` | `/api/admin/analytics/gdpr/export-step-up` | `super_admin`, signed-in session | What every person proves before exporting their own data or erasing their own account |

[Data protection](../trust/data-protection.md) has the bodies and what each one covers, and [Analytics](../features/analytics.md#let-users-export-or-erase-their-data) has a person's own export and erasure.

</details>

<details>
<summary>Health, metrics and debugging</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/healthz` | Anyone, on both ports | Liveness: the process is up and the database answers a ping. `503` when the ping fails |
| `GET` | `/readyz` | Anyone, on both ports | Readiness: `503` while starting, while shutting down, when the database is unreachable, or when free disk runs low |
| `GET` | `/startup` | Anyone, on both ports | The first start has finished, for platforms with a separate startup probe |
| `GET` | `/.well-known/jwks.json` | Anyone, Content API only | The public keys that verify LyEve tokens. See [Validate tokens with JWKS](../integrations/validate-tokens-jwks.md) |
| `GET` | `/api/admin/health`, `/api/admin/ready` | Signed in | Ping the database: `{"status": "ok"}`, or `503` with `database unreachable`. A prober without a credential gets `401`, so point probes at the three above |
| `GET` | `/api/v1/health`, `/api/v1/ready` | Signed in | The same on the Content API |
| `GET` | `/api/admin/metrics` | The `METRICS_TOKEN` bearer, or `super_admin` when it is unset | Prometheus metrics. See [Metrics export](../features/metrics-export.md) |
| `GET` | `/api/admin/pool/health` | `admin` | Database connection pool statistics. Only a `super_admin` gets `errors`, `slow_queries` and `per_tenant` |
| `GET` | `/api/admin/debug/latency` | `super_admin` | The slowest endpoints by p50, p95 and p99 |
| `GET` | `/api/admin/debug/goroutines` | `super_admin` | How many goroutines run, and which feature started them |
| `GET` | `/api/admin/debug/gc-config` | `admin` | The garbage collector percentage and the memory limit in force |
| `POST` | `/api/admin/debug/gc-config` | `super_admin` | Change the collector percentage with `{"gogc": <n>}`, with no restart. A negative value, or one above 1000, needs a memory limit below the machine's memory, or the answer is `422` |
| `GET` | `/api/admin/debug/pprof/` | `super_admin` | Go's profiler index. `heap`, `goroutine`, `goroutineleak`, `profile`, `allocs`, `block`, `mutex`, `threadcreate`, `trace`, `cmdline` and `symbol` sit under it |
| Any | `/api/admin/debug/pprof/allocs` | `super_admin` | Every allocation since the process started, as a profile. With `PROFILER_NO_HEAP_EXPORT=true` it answers `403` with `heap profile export is disabled`, the same as `heap` |
| Any | `/api/admin/debug/pprof/goroutine`, `/api/admin/debug/pprof/goroutineleak` | `super_admin` | The stack of every goroutine, or of the goroutines parked where nothing else can wake them |
| Any | `/api/admin/debug/pprof/block`, `/api/admin/debug/pprof/mutex` | `super_admin` | Where goroutines waited on a channel or a lock, and on a contended lock |
| Any | `/api/admin/debug/pprof/threadcreate` | `super_admin` | The stacks that created operating system threads |
| Any | `/api/admin/debug/pprof/trace` | `super_admin` | An execution trace for `seconds`, 1 by default, read with `go tool trace` |
| Any | `/api/admin/debug/pprof/cmdline` | `super_admin` | The command line the process started with |
| Any | `/api/admin/debug/pprof/symbol` | `super_admin` | The function names behind program counters, for `go tool pprof` |

[Request profiling](../features/request-profiling.md) shows how to read these, and adds its
own routes under `/api/admin/debug/profiler/`.

</details>

<details>
<summary>Content schedules</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `POST` | `/api/admin/content/{id}/schedule-conflicts` | `admin` | Check a proposed schedule for an entry from `scheduled_publish_at` or `scheduled_unpublish_at`. Answers `has_conflicts` and `conflicts`. A body with neither field answers `422` |

On this release the check answers `{"has_conflicts": false, "conflicts": []}` for every entry
you may read. [Content lifecycle](../features/content-lifecycle.md) shows how to set a schedule.

</details>

<details>
<summary>GraphQL persisted queries</summary>

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/admin/graphql/persisted-queries` | `admin`, signed-in session | List the persisted queries. `search`, `limit` and `offset` narrow and page the list |
| `POST` | `/api/admin/graphql/persisted-queries` | `admin`, signed-in session | Register a query from `query`, with an optional `operation_name` and `description`. Answers `201` with the stored query and its `query_hash` |
| `GET` | `/api/admin/graphql/persisted-queries/{hash}` | `admin`, signed-in session | One persisted query. An unknown hash answers `404` with `persisted query not found` |
| `DELETE` | `/api/admin/graphql/persisted-queries/{hash}` | `admin`, signed-in session | Delete a persisted query. Answers `204` |
| `PATCH` | `/api/admin/graphql/persisted-queries/{hash}/toggle` | `admin`, signed-in session | Turn a persisted query off, or back on. Answers `query_hash` and `enabled` |

These need the `graphql` feature. [GraphQL API](../features/graphql-api.md#lock-clients-to-persisted-queries)
shows how clients send a persisted query.

</details>

<details>
<summary>Builder</summary>

LyEve Builder calls these routes on the Content API. **The builder connection** in the **Who**
column means a call signed with the key of an approved builder connection. A person approves the
connection first, as [Connect the builder](../builder/connect.md) shows. That person's role
limits what the connection may do. [Draw builder pages in your own site](../builder/connect-your-own-site.md)
shows the routes a connected site calls and the keys it uses.

A signed route answers a call with no signature with `400` and the code `bad_headers`. A
signature that is not valid, or a connection that is not approved, answers `401`. While the
builder is off for the tenant, the answer is `403`. A write past the connection's write limit
answers `429`, and `Retry-After` says when to try again.

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/v1/builder/connect` | Anyone | What the engine offers a builder: the connection contracts and page formats it accepts, and the console's address |
| `POST` | `/api/v1/builder/connections` | Anyone, rate limited | Ask to connect a builder from `public_key`, `alg`, `label` and `contract`. Answers `201` with the code a person approves in the console |
| `GET` | `/api/v1/builder/connection` | The builder connection | Whether the connection waits for approval, is approved, expired or was revoked, and when it expires |
| `DELETE` | `/api/v1/builder/connection` | The builder connection | End the connection that signs the call, or cancel its waiting request |
| `GET` | `/api/v1/builder/limits` | The builder connection | Each limit of the free tier and what the tenant holds against it. A limit the license lifts reads `0` |
| `GET` | `/api/v1/builder/presets` | The builder connection, when it may create a site | The presets a site can start from |
| `GET`, `POST` | `/api/v1/builder/sites` | The builder connection | List the tenant's sites, or create one, blank or from a `preset` |
| `POST` | `/api/v1/builder/sites/draft` | The builder connection | Create a site that changes nothing a visitor sees |
| `POST` | `/api/v1/builder/sites/preset` | The builder connection | Create a site from a preset and its images, sent as one `multipart/form-data` body. Past the free tier's sites it answers `402` |
| `GET`, `PUT`, `DELETE` | `/api/v1/builder/sites/{site}` | The builder connection | Read a site, save its settings, or delete a site that holds no page and no section |
| `POST` | `/api/v1/builder/sites/{site}/archive`, `/api/v1/builder/sites/{site}/restore` | The builder connection | Archive a site, or return an archived site to use |
| `GET` | `/api/v1/builder/sites/{site}/schemas` | The builder connection | The content types the site's pages may bind, with the fields the Content API serves |
| `GET`, `DELETE` | `/api/v1/builder/sites/{site}/samples` | The builder connection | How many of a preset's sample entries are unedited, or delete them. Deleting takes an approver who may create content types |
| `GET` | `/api/v1/builder/sites/{site}/form-targets` | The builder connection | The content types and flows an admin listed for forms, with the fields a form can fill |
| `GET` | `/api/v1/builder/sites/{site}/forms` | The builder connection | Whether the forms preset is in place, what the production build reported, and where each form block sends |
| `GET`, `PUT`, `DELETE` | `/api/v1/builder/sites/{site}/deploy-hook` | The builder connection | Read the deploy hook's host and last outcome, store its address, or remove it. Storing takes the role that changes the site's production address |
| `POST` | `/api/v1/builder/sites/{site}/deploy-hook/test` | The builder connection | Call the deploy hook once in the background |
| `POST` | `/api/v1/builder/sites/{site}/publish`, `/api/v1/builder/sites/{site}/unpublish` | The builder connection | Make the named drafts live, or take the named items off the live site. A `publish_id` already used writes nothing |
| `GET` | `/api/v1/builder/sites/{site}/publishes` | The builder connection | The site's publishes and unpublishes, newest first, 50 a page |
| `GET` | `/api/v1/builder/sites/{site}/media` | The builder connection | The files in the site's media folder, newest first |
| `POST` | `/api/v1/builder/sites/media` | The builder connection | Upload one image as the raw `application/octet-stream` body. The query names `site`, `filename` and an optional `alt` |
| `POST` | `/api/v1/builder/sites/{site}/media/{id}/publish` | The builder connection | Make a file of the media folder reachable at its public path |
| `GET` | `/api/v1/builder/sites/{site}/folders` | The builder connection | The folders and pages under `parent`, or under `/` without it |
| `GET` | `/api/v1/builder/sites/{site}/sheet` | The builder connection | The site's draft stylesheet and its live one |
| `PUT` | `/api/v1/builder/sites/sheet` | The builder connection | Replace the draft stylesheet with a `text/css` body. The query names `site` |
| `GET`, `PUT` | `/api/v1/builder/sites/{site}/theme` | The builder connection | Read the theme's tokens, or save its draft on top of `base_revision` |
| `GET`, `POST` | `/api/v1/builder/sites/{site}/pages` | The builder connection | List the site's pages, or create an unpublished page |
| `GET`, `PUT`, `DELETE` | `/api/v1/builder/sites/{site}/pages/{page}` | The builder connection | Read a page with its draft, save the draft, or delete a page that is not published |
| `PUT` | `/api/v1/builder/sites/{site}/pages/{page}/blocks/{block}` | The builder connection | Save one block of the page's draft. `props` replaces the block's props whole |
| `DELETE` | `/api/v1/builder/sites/{site}/pages/{page}/draft` | The builder connection | Discard the draft. The page's history keeps it |
| `POST` | `/api/v1/builder/sites/{site}/pages/{page}/archive`, `/api/v1/builder/sites/{site}/pages/{page}/restore` | The builder connection | Take a page off the site, or return an archived page to draft |
| `GET`, `POST` | `/api/v1/builder/sites/{site}/pages/{page}/versions` | The builder connection | List the page's saved versions, or save the draft as a version |
| `GET` | `/api/v1/builder/sites/{site}/pages/{page}/versions/{version}/changes` | The builder connection | The changes a version made to the one before it |
| `POST` | `/api/v1/builder/sites/{site}/pages/{page}/versions/{version}/restore` | The builder connection | Write a version's document into the draft as a new version |
| `GET`, `PUT` | `/api/v1/builder/sites/{site}/pages/{page}/steps` | The builder connection | Read or store the caller's own undo steps on the page |
| `GET`, `POST` | `/api/v1/builder/sites/{site}/sections` | The builder connection | List the site's shared sections, or create an unpublished one |
| `GET`, `PUT`, `DELETE` | `/api/v1/builder/sites/{site}/sections/{section}` | The builder connection | Read a section with its draft, save the draft, or delete a section no page places |
| `GET` | `/api/v1/builder/sites/{site}/sections/{section}/pages` | The builder connection | The pages whose live document or draft places the section |
| `POST` | `/api/v1/builder/sites/{site}/sections/{section}/archive`, `/api/v1/builder/sites/{site}/sections/{section}/restore` | The builder connection | Take a section off the site, or return an archived section to draft |
| `POST` | `/api/v1/builder/sites/{site}/assistant`, `/api/v1/builder/sites/{site}/pages/{page}/assistant` | The builder connection | Ask the assistant about a site or a page. The answer streams as server-sent events. See [Build with the assistant](../builder/assistant.md) |
| `POST` | `/api/v1/builder/sites/{site}/pages/{page}/preview-token` | The builder connection | A short-lived token that shows the page's draft on the site's preview build |
| `POST` | `/api/v1/builder/sites/{site}/preview-key/rotate` | The builder connection | Move the site to a new preview key, so every earlier preview token stops working |
| `POST` | `/api/v1/builder/preview/verify` | Anyone. The token names its site | The site, page, revision, origin and expiry a preview token names |
| `GET` | `/api/v1/builder/preview/page`, `/api/v1/builder/preview/theme`, `/api/v1/builder/preview/sheet` | The preview token, in `Lyeve-Preview-Token` | The draft page, the theme as last saved, or the draft stylesheet of the token's site. A refused token answers `401` with `preview_token_invalid` |
| `GET` | `/api/v1/builder/sites/{site}/registry` | The builder connection, or an API key with `content.lyeve_builder_blocks:update` | The block registry the site's build last reported |
| `PUT` | `/api/v1/builder/registry` | An API key with `content.lyeve_builder_blocks:update`, or a person who may update the registry | Report the blocks a site's build renders |
| `GET` | `/api/v1/builder/sheets/{site}` | An API key with `builder.sheet:read` | The site's published stylesheet |
| `POST` | `/api/v1/builder/forms/submit` | Anyone, rate limited | A visitor's post of a published form, as `application/x-www-form-urlencoded`. Answers `303` back to the page |
| `GET` | `/api/v1/builder/forms/refusals/{ticket}` | The site's server key, with `builder.form_refusals:read` | A refused form post, once, so the site can show what to fix. Any other key gets `404`. See [Add a form to a builder page](../builder/forms.md) |
| `GET` | `/api/v1/builder/forms/static/{site}` | An API key with `builder.form_static:read` | Whether the site's forms take posts with no token, for a static build |

The routes under `/api/v1/builder/agent` serve some of the same reads and drafts to a person's
session token or an API key, with no signature. The caller needs the `editor` role or above, and
an admin token is refused. [Build with the assistant](../builder/assistant.md#call-them-with-an-api-key)
lists the scopes a key needs.

| Method | Path | Who | Does |
|---|---|---|---|
| `GET` | `/api/v1/builder/agent/sites`, `/api/v1/builder/agent/sites/{site}`, `/api/v1/builder/agent/sites/{site}/pages`, `/api/v1/builder/agent/sites/{site}/pages/{page}`, `/api/v1/builder/agent/sites/{site}/sections`, `/api/v1/builder/agent/sites/{site}/sections/{section}` | `editor`, session token or API key | The same reads as the signed routes without `/agent` |
| `GET` | `/api/v1/builder/agent/sites/{site}/theme`, `/api/v1/builder/agent/sites/{site}/schemas`, `/api/v1/builder/agent/sites/{site}/registry`, `/api/v1/builder/agent/sites/{site}/media`, `/api/v1/builder/agent/sites/{site}/form-targets`, `/api/v1/builder/agent/presets`, `/api/v1/builder/agent/limits` | `editor`, session token or API key | The same reads as the signed routes without `/agent` |
| `POST` | `/api/v1/builder/agent/sites/draft`, `/api/v1/builder/agent/sites/{site}/pages`, `/api/v1/builder/agent/sites/{site}/sections` | `editor`, session token or API key | Create a draft site, an unpublished page or an unpublished section |
| `PUT` | `/api/v1/builder/agent/sites/{site}/pages/{page}`, `/api/v1/builder/agent/sites/{site}/pages/{page}/blocks/{block}`, `/api/v1/builder/agent/sites/{site}/sections/{section}`, `/api/v1/builder/agent/sites/{site}/theme` | `editor`, session token or API key | Save the draft of a page, a block, a section or the theme |

While the builder is off for the tenant, every route under `/api/v1/builder/agent` answers `403`
with the code `builder_off`.

</details>

## Routes by feature

Each feature serves its routes under the paths below. Its page lists every route with its
body, answer and role.

<details>
<summary>Content, media and search</summary>

| Feature | Paths | Needs |
|---|---|---|
| [Content history](../features/content-history.md) | `/api/admin/content/history/settings`, `/api/admin/content/history/usage`, `/api/admin/content/history/prune`, `/api/admin/content/history?schema=`, and activity at `/api/admin/content/activity`, across tenants at `/api/admin/content/activity/all` | Free. Reading versions older than 30 days needs `content-pro` |
| [Content lifecycle](../features/content-lifecycle.md) | `/api/admin/content` and everything under it: revisions, diffs, schedules, relationships, previews | Free, with 30 days of revisions readable. Older revisions, [releases](../features/content-releases.md) and [comments](../features/editorial-comments.md) need `content-pro` |
| [Editorial review](../features/editorial-review.md) | `/api/admin/review/` | Free, with one workflow per tenant. More, and escalation, quorum and conditions on a stage, need `review-pro` |
| [Media](../features/media.md) | `/api/admin/media`, and `/api/v1/media/{id}/{name}` for a public file | Free, up to 1,000 [image transform](../features/image-transforms.md) variants per tenant. More need `media-pro` |
| [Object storage](../features/object-storage.md) | `/api/admin/storage/`, `/api/v1/storage/local/{provider}` | Free |
| [Bulk import](../features/bulk-import.md) | `/api/admin/imports`, and mapping templates at `/api/admin/imports/templates` | Free. Saving a template, and the date, split and lookup transforms, need `content-pro` |
| [Search](../features/search.md) | `/api/admin/search`, `/api/v1/search/{schema}` | `search` |
| [Localization](../features/localization.md) | `/api/admin/localization/locales`, `/api/admin/localization/rich-text-repairs`, `/api/admin/content/{id}/translations`, `/api/admin/translations/`, `/api/v1/localization/resolve` | Free, with two locales per tenant. More need `localization-pro` |
| [Recommendations](../features/recommendations.md) | `/api/admin/recommendations/`, `/api/v1/recommendations/` | `recommendations` |
| [A/B testing](../features/ab-testing.md) | `/api/admin/ab/experiments`, `/api/v1/ab/expose`, `/api/v1/ab/convert` | `ab-testing` |
| [AI](../features/ai.md) | `/api/admin/ai/`, `/api/admin/content/ai-assist`, `/api/admin/content/ai-usage`, and the support desk at `/api/admin/support/` | Free, with one provider per tenant and transcripts kept 30 days. More need `ai-pro`, and the desk needs `support` |
| [AI assistant](../features/ai-assistant.md) | `/api/admin/ai/assistant` | Free |
| [Connect AI agents through MCP](../features/connect-ai-agents.md) | `/api/v1/mcp`, `/api/admin/mcp`, `/api/admin/mcp/settings` | Free, with one connected agent per tenant. More need `ai-pro` |
| [Builder](../features/builder.md) | `/api/admin/builder/`, and the builder's own calls under `/api/v1/builder/` | Free, with 2 sites per tenant, 10 pages in each site and 20 in all. More need `builder-pro` |
| [Data export](../features/data-export.md) | `/api/admin/data-export/` | `data-export` |

</details>

<details>
<summary>Sign-in and access</summary>

| Feature | Paths | Needs |
|---|---|---|
| [Access rules](../features/access-rules.md) | `/api/admin/permissions` | Free, with rules for three roles. More need `rbac-pro` |
| [API keys](../features/api-keys.md) | `/api/admin/api-keys` | Free. A [monthly limit](../features/api-key-request-limits.md) per key needs `apikey-pro` |
| [Password reset](../features/password-reset.md) | `/api/admin/auth/password-reset/` | Free |
| [Magic link sign-in](../features/magic-link-sign-in.md) | `/api/admin/auth/magic-link/` | Free |
| [Rate limiting](../features/rate-limiting.md) | `/api/admin/rate-limits`, with a tenant's own limit at `/api/admin/rate-limits/tenant-global`, address lists at `/api/admin/rate-limits/ip-rules`, and refusals at `/api/admin/rate-limits/history` | Free. Custom rules, tenant limits, address entries and reading refusals need `rate-limit-pro` |
| [Captcha](../features/captcha.md) | `/api/admin/captcha/settings`, and `/api/admin/captcha/site-key`, which needs no credential | Free. Saving a tenant's own provider needs `multitenant-customization` |
| [Multi-factor authentication](../features/multi-factor-auth.md) | `/api/admin/mfa/`, and passkey sign-in at `/api/admin/auth/webauthn/` | Free. Enrolling a passkey needs `mfa-pro` |
| [OAuth sign-in](../features/oauth-sign-in.md) | `/api/admin/auth/oauth/`, `/api/admin/auth/oauth-providers`, `/api/admin/oauth-providers`, `/api/admin/oauth-templates`, `/api/admin/account-links` | Free, with one provider. More need `oauth-pro` |
| [SAML single sign-on](../features/saml-sso.md) | `/api/admin/auth/saml/`, `/api/admin/auth/saml-providers`, `/api/admin/saml-providers`, `/api/admin/saml-templates` | `saml` |
| [SCIM provisioning](../features/scim-provisioning.md) | `/api/admin/scim/providers`, and the SCIM 2.0 service at `/api/v1/scim/v2/` | `scim` |
| [Trusted devices](../features/trusted-devices.md) | `/api/admin/devices`, `/api/admin/session-anomaly/` | `device-fingerprint` |
| [Web application firewall](../features/web-application-firewall.md) | `/api/admin/waf/` | `waf` |
| [PII masking](../features/pii-masking.md) | `/api/admin/pii/` | `pii-mask` |

</details>

<details>
<summary>Tenants</summary>

| Feature | Paths | Needs |
|---|---|---|
| [Tenants](../features/tenants.md) | `/api/admin/tenants`, with cold-storage archives under `/api/admin/tenants/{id}/`, `/api/admin/tenant-domains`, `/api/admin/customization` | Free. Creating a tenant needs `multitenant-provisioning`, and saving customization needs `multitenant-customization` |
| [Tenants](../features/tenants.md) | `/api/admin/migrate/export`, `/api/admin/migrate/import`, `/api/admin/migrate/sqldump/`, `/api/admin/migrate/validate`, `/api/admin/migrate/schemas` | Free |
| [Back up and restore tenants](../how-to/backup-and-restore.md) | `/api/admin/tenant-backup/`, `/api/admin/tenant-clone/` | `tenant-backup` |
| [Migrate existing content](../how-to/migrate-existing-content.md) | `/api/admin/migration/` | `migration-toolkit` |
| [Tenants](../features/tenants.md) | `/api/admin/cost-monitor/` | Free |
| [Usage and quotas](../features/usage-and-quotas.md) | `/api/admin/usage/`, `/api/admin/quotas`, `/api/admin/quota-requests`, `/api/v1/quotas/status`, `/api/v1/quota-requests` | Free. Setting [a tenant's limits](../features/tenant-quotas.md) needs `usage-pro` |
| [Data residency](../features/data-residency.md) | `/api/admin/regions`, `/api/admin/residency/report`, `/api/admin/tenants/{id}/region`, `/api/admin/tenants/{id}/replication`, `/api/admin/tenants/{id}/migrate`, `/api/admin/tenants/{id}/migrations`, `/api/v1/regions` | `data-residency` |

</details>

<details>
<summary>Automation and delivery</summary>

| Feature | Paths | Needs |
|---|---|---|
| [Flows](../features/flows.md) | `/api/admin/flows`, and the flows you publish at `/api/v1/flows/` | Free up to its limit. More needs `flow-pro` |
| [Scheduled jobs](../features/scheduled-jobs.md) | `/api/admin/cron/jobs` (`admin`), `/api/admin/jobs` (`super_admin`) | Free, with email alerts. Slack, Discord, PagerDuty and webhook [alerts](../features/alerts.md) need `alerts-pro` |
| [Idempotent requests](../features/idempotent-requests.md) | `/api/admin/idempotency` | Free |
| [Webhooks](../features/webhooks.md) | `/api/admin/webhooks`, `/api/admin/webhook-dead-letters`, `/api/admin/incoming-webhooks`, and incoming calls at `/api/v1/webhooks/in/{id}` | Free, up to 25 webhooks per tenant. More, and the paid options, need `webhook-pro` |
| [Email](../features/email.md) | `/api/admin/email/`, `/api/admin/email-templates`, and provider callbacks and tracking under `/api/v1/email/` | Free, with one SMTP provider per tenant. More, and the paid routes, need `email-pro` |
| [Event replay](../features/event-replay.md) | `/api/admin/events` | `events` |
| [Message broker events](../features/message-broker-events.md) | `/api/admin/messagebroker/status` | `messagebroker` |
| [Realtime](../features/realtime.md) | `/api/v1/ws/connect`, `/api/v1/ws/broadcast`, `/api/v1/realtime/`, `/api/admin/realtime/metrics`, `/api/admin/ws/metrics` | `realtime` |
| [GraphQL API](../features/graphql-api.md) | `/api/v1/graphql`, `/api/v1/graphql/ws`, `/api/admin/graphql/persisted-queries` | `graphql` |
| [gRPC API](../features/grpc-api.md) | Its own listener, plus `/api/admin/grpc/status` and `/api/admin/grpc/invoke` | `grpc` |

</details>

<details>
<summary>Operations and observability</summary>

| Feature | Paths | Needs |
|---|---|---|
| [Logs](../features/logs.md) | `/api/admin/logs/`, `/api/admin/logging/`, with volume alert rules at `/api/admin/logging/alerts` and one rule at `/api/admin/logging/alerts/{id}` | Free. Paid [alert](../features/alerts.md) channels on a rule need `alerts-pro` |
| [Metrics export](../features/metrics-export.md) | `/api/admin/telemetry/`, with a tenant's own destination at `/api/admin/telemetry/destination` | Free. Saving a tenant destination needs `multitenant-customization` |
| [Error tracking](../features/error-tracking.md) | `/api/admin/error-tracking/`, with triage at `/api/admin/error-tracking/alerts/{id}/resolve`, `/ignore`, `/reopen` and `/assignee`, and spike alerts at `/api/admin/error-tracking/alert-settings` | Free, with 30 days of events. Paid alert channels, a tenant's own threshold and older events need `alerts-pro` |
| [Analytics](../features/analytics.md) | `/api/admin/analytics/`, with the delivery queue at `/api/admin/analytics/deliveries` and `/api/admin/analytics/deliveries/{id}/replay`, `/api/v1/analytics`, a person's own data at `/api/v1/gdpr/export`, `/api/v1/gdpr/export/sections`, `/api/v1/gdpr/export/step-up/email` and `/api/v1/gdpr/erase`, the export's settings at `/api/admin/analytics/gdpr/export-sections`, `/api/admin/analytics/gdpr/export-roles` and `/api/admin/analytics/gdpr/export-step-up`, and unfinished erasures at `/api/admin/analytics/gdpr/erasures` and `/api/admin/analytics/gdpr/erasures/{user_id}/rerun` | Free. Retry policies, replay and the PostHog, Amplitude and webhook destinations need `analytics-pro` |
| [Request capture](../features/request-capture.md) | `/api/admin/request-captures`, with rules at `/api/admin/request-captures/rules` and replay sets at `/api/admin/request-captures/sets` | Free, kept 24 hours. Creating rules and sets needs `request-capture-pro` |
| [Request profiling](../features/request-profiling.md) | `/api/admin/debug/profiler/` | Free |
| [Concurrency tuning](../features/concurrency-tuning.md) | `/api/admin/debug/goroutines/status`, `/pool`, `/parallel`, `/async-hooks`, `/tuning` | Free to read. Writes to `/pool`, `/parallel` and `/async-hooks` need `goroutine-engine-pro` |
| [Runtime settings](../features/runtime-settings.md) | `/api/admin/runtime/settings`, `/api/admin/runtime/recommendations` | `super_admin`. Free to read. The `PUT` and the recommendations need `goroutine-engine-pro` |
| [Caching](../features/caching.md) | `/api/admin/cache/`, with response cache rules at `/api/admin/cache/rules` | Free, with one provider and 10 rules per tenant. `/api/admin/cache/migrate`, `/api/admin/cache/benchmark` and more rules need `cache-pro` |
| [Audit log](../features/audit-log.md) | `/api/admin/audit-log`, `/api/admin/legal-holds`, `/api/admin/retention-policies`, `/api/admin/retention/` | `audit`. Creating or changing a [stream](../features/audit-log-streaming.md) at `/api/admin/audit-log/sinks` needs `audit-pro` |
| [API analytics](../features/api-analytics.md) | `/api/admin/apianalytics/` | `apianalytics` |
| [Slow query analysis](../features/slow-query-analysis.md) | `/api/admin/query-log` | `query-monitor` |
| [Synthetic monitoring](../features/synthetic-monitoring.md) | `/api/admin/synthetic-monitoring/`, with each probe's notice channels at `/api/admin/synthetic-monitoring/probes/{id}/alert-channels` | Free, with three probes per tenant. More, or intervals under 300 seconds, need `synthetic-monitoring-pro`, and paid notice channels need `alerts-pro` |
| [Replication](../features/replication.md) | `/api/admin/cluster/instances` | `cluster` |

</details>

## Paging on admin lists

| Route | Answers | Paged by |
|---|---|---|
| `GET /api/admin/users` | A bare array | `limit` 1 to 200, default 25, and `offset` |
| API keys, tenants, webhooks, media | `total_count`, `limit`, `offset` | `limit` up to 500, and `offset` |
| Flows and flow runs | `total_count`, `limit`, `offset` | `limit` up to 200, default 50, and `offset` |

## Related

- [Developer guide](../guides/developer/index.md): the order to learn these routes in.
- [Troubleshooting](../guides/developer/troubleshooting.md): what an error answer means.
- [SDK overview](../sdk/index.md): typed TypeScript functions for many of these routes.
