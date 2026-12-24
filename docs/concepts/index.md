---
title: Core concepts
description: "Learn the ideas the rest of the docs assume: content types and entries, publishing, users and credentials. It covers tenants, licenses and both APIs too."
sidebar:
  order: 1
covers:
  api: ["GET /api/admin/openapi/admin.json", "GET /api/admin/openapi/public.json", "POST /api/admin/auth/login"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

LyEve is a headless CMS you run yourself. Six ideas cover almost everything you do with it,
and the rest of these docs assume them. Each one gets a few sentences here and a link to the
page that covers it in full.

| Idea | In one line | Home page |
|---|---|---|
| [Content types and entries](#content-types-and-entries) | You define the shape, then write items of that shape | [The data model](data-model.md) |
| [Drafts and publishing](#drafts-publishing-and-revisions) | An entry is live only once it is published | [The data model](data-model.md) |
| [Users, roles and credentials](#users-roles-and-credentials) | People sign in, programs use keys and tokens | [Roles and permissions](../guides/user/roles-and-permissions.md) |
| [Tenants](#tenants) | One install can hold several separate sets of content | [Tenants](../features/tenants.md) |
| [Features and licenses](#features-and-licenses) | Free features always run, a license adds the paid ones | [Licensing and tiers](licensing-and-tiers.md) |
| [The two APIs](#the-two-apis) | One API to manage the instance, one to read and write content | This page |

## Content types and entries

LyEve ships with no fixed content types. You define your own.

A **content type** describes one kind of content, such as an article, a product or a page.
It has a name and a list of fields. Each field has a type, such as text, number, date or a
relation to another content type. A field can also carry flags, such as required or unique.

You create content types while the engine runs, in LyEve Console under **Schema builder**
or with the Admin API. A change needs no code change and no deploy.

An **entry** is one item of a content type. Say you define a `post` content type with `title`
and `body` fields. Each post you write is then an entry with values for those two fields.
Your site, app or service fetches entries as JSON and renders them its own way. That split
between storing content and showing it is what makes LyEve headless.
[The data model](data-model.md) covers fields, relations and entries in detail, and
[Your first content type](../getting-started/first-content-type.md) builds one.

## Drafts, publishing and revisions

A content type can turn on draft and publish. Each of its entries then carries a status in
its `_status` field: `draft`, `published` or `archived`.

- A list on the Content API returns published entries only. Add `filters[_status]=draft` to
  the request to list drafts instead.
- A new entry made in the console starts as a draft. Publishing it is a separate step, and
  you can also schedule it.
- An entry created on the Content API takes the `_status` its body names. With no status in
  the body, it is published at once.
- Only a caller who may both read and update the content type sees its drafts. Everyone
  else gets published entries only, such as a site that reads with a `content:read` API key.

**Content history** keeps every change to an entry as a numbered revision. You can compare
two revisions and restore an earlier one. A restore adds a new revision and leaves the
older ones in place. History is off until an administrator turns it on, for every content
type or for the ones they choose. See [Content history](../features/content-history.md).

[The data model](data-model.md) covers statuses and revisions.
[Drafts and publishing](../guides/user/drafts-and-publishing.md) walks through them in the
console.

## Users, roles and credentials

People sign in with an email and a password. Single sign-on and other sign-in methods work
too, once an administrator sets them up.

Every account holds one or more **roles**. The engine knows three:

- `super_admin` runs the whole instance.
- `admin` runs one tenant.
- `editor` writes content where an access rule allows it.

Any other name you give is a role of your own. The console's user form also offers
`viewer`, and starts with it ticked. A `viewer` reads entries where an access rule allows
it. Every role other than `super_admin` and `admin` reaches a content type only through an
access rule. The Admin API refuses a new user with no role: it answers `422` with
`The field roles is required.`

**Access rules** say what a role may do with each content type, flow and review. A rule can
also hide fields from that role's reads.
[Roles and permissions](../guides/user/roles-and-permissions.md) says what each role may do,
and [Access rules](../features/access-rules.md) covers the rules.

Programs get credentials of their own instead of a person's login:

- An **API key** calls the Content API. It can do only what the roles and scopes you grant
  it allow. See [API keys](../features/api-keys.md).
- An **admin token** calls the Admin API from a script or a CI job. It opens only the
  routes its grants name, and it expires within 90 days. See
  [Admin tokens](../how-to/admin-tokens.md).

## Tenants

One installation can serve several **tenants**. A tenant is a separate customer, brand or
environment that must never see another tenant's data. Each tenant has its own content
types, entries, media, users and settings. A single-tenant install has one default tenant,
and you never need to name it.

Every request runs in exactly one tenant, the one its credential belongs to. A person can
belong to several tenants, such as an editor in one and an admin in another. They pick one
with the `tenant` field of the sign-in request.

Only a `super_admin` may act in a tenant other than their own. They send the tenant's slug
in the `X-Tenant-ID` header. A slug no tenant has answers `404` with
`{"error":"tenant not found"}`.

Running tenants is free. Creating tenants beyond the default one needs a license with the
`multitenant-provisioning` feature. Without it, a request to create a tenant answers `402`.
[Tenants](../features/tenants.md) covers creating tenants, their domains and moving content
between them.

## Features and licenses

Everything LyEve does beyond the core CMS is a **feature**, such as media, flows, search,
single sign-on or webhooks. Every feature ships in the same engine image, so there is
nothing extra to install. Two things decide whether a feature runs:

- **Your license.** Free features run on every install, with no license key and no time
  limit. A paid feature runs when your license names it.
- **Your configuration.** The `LYEVE_PLUGINS` setting takes a comma-separated list of
  names and starts only those your license covers. Left empty, it starts every feature your license covers.

Some free features have a ceiling or a paid part, sold as a feature of its own:

- Flows are free up to twenty per tenant, and `flow-pro` lifts that.
- Webhooks are free up to 25 outbound webhooks per tenant, and `webhook-pro` lifts that.
- Rate limiting is free, and custom rules need `rate-limit-pro`.
- Email, localization, OAuth sign-in, multi-factor authentication and synthetic monitoring
  work the same way, each with a `-pro` feature.

To apply a license, set the `LYEVE_LICENSE_KEY` environment variable. A super admin can
instead paste the key into **License token or key** under **Settings > License** in the
console. The button reads **Activate license** on an install with no license.

An expired license never takes a free feature away.
[Licensing and tiers](licensing-and-tiers.md) lists what is free, what a license adds and
what happens when one expires. [Features](../features/index.md) lists every feature with
its tier. Prices are at [lyeve.com/pricing](https://lyeve.com/pricing/).

## The two APIs

![The console and your scripts call the Admin API on port 3001, and your sites and apps call the Content API on port 3002. Both run in one engine over one database.](images/two-apis.svg)

The engine serves two HTTP APIs, each on its own port:

| API | Default port | Base path | Used for | Credential |
|---|---|---|---|---|
| Admin API | 3001 | `/api/admin/` | Sign-in, content types, users, permissions, media, settings and most console screens | A session token or an [admin token](../how-to/admin-tokens.md) |
| Content API | 3002 | `/api/v1/` | Reading and writing entries from your own sites, apps and services | A session token or an [API key](../features/api-keys.md) in `X-API-Key` |

The `ADMIN_LISTEN_ADDR` and `API_LISTEN_ADDR` settings move them. Their defaults are
`0.0.0.0:3001` and `0.0.0.0:3002`.

A **session token** is what `POST /api/admin/auth/login` returns in its `token` field, and
it works on both APIs. The [Quickstart](../getting-started/quickstart.md#3-sign-in) shows
how to get one.

The running engine documents its own routes:

- In the console, **Delivery > API reference** lists them.
- **Delivery > API labs** sends a real request to this engine, as you, and shows the
  response.
- An admin can download the OpenAPI document at `GET /api/admin/openapi/public.json`.
- A super admin can download the full one at `GET /api/admin/openapi/admin.json`.

A route of a feature that is not running answers `404`:

```json
{"code":"not_found","error":"The requested endpoint does not exist.","request_id":"485c4efcac5911f9be83e265b00592a3"}
```

GraphQL and gRPC are other ways to reach the same content. Each needs a license feature of
its own: see the [GraphQL API](../features/graphql-api.md) and the
[gRPC API](../features/grpc-api.md). The TypeScript packages on npm wrap both HTTP APIs:
see the [SDK overview](../sdk/index.md). [API endpoints](../reference/api-endpoints.md)
lists every route.

## Keep reading

- [The data model](data-model.md): fields, relations, statuses and revisions.
- [Licensing and tiers](licensing-and-tiers.md): what is free, what a license adds, and how
  to apply one.
- [Features](../features/index.md): every feature, what it is best for and where it lives in
  the console.
- [Glossary](../reference/glossary.md): short definitions of the terms these pages use.
