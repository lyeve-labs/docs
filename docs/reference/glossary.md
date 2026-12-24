---
title: Glossary
description: "Look up what a LyEve term means where you meet it in LyEve Console, the APIs and these docs."
sidebar:
  order: 4
covers:
  api: ["GET /.well-known/jwks.json", "GET /api/admin/entitlements"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

Each term below says what it means in LyEve and links the page that covers it.

**Access rule**
A rule that says what one role may do with a content type, a flow or a review. It also names
the fields that role does not see when it reads. See [Access rules](../features/access-rules.md).

**Admin API**
The HTTP API on port `3001`, under `/api/admin/`, that manages the instance: sign-in, content
types, users and settings. See [the two APIs](../concepts/index.md#the-two-apis).

**Admin token**
A credential for scripts that call the Admin API. It starts with `lyat_`. It acts in one
tenant, opens only the routes its grants name, and lives at most 90 days. See
[Admin tokens](../how-to/admin-tokens.md).

**API key**
A credential for programs that call the Content API. It starts with `ly_` and is sent in the
`X-API-Key` header. It can do only what the roles and scopes you grant it allow. See
[API keys](../features/api-keys.md).

**Capability**
A paid part of a free feature, licensed on its own. For example, flows are free up to twenty
per tenant, and the `flow-pro` capability lifts that limit and adds paid triggers and nodes.
See [Licensing and tiers](../concepts/licensing-and-tiers.md).

**Content API**
The HTTP API on port `3002`, under `/api/v1/`, that your sites, apps and services use to read
and write entries. See [the two APIs](../concepts/index.md#the-two-apis).

**Content type**
The shape of one kind of content: a name, its fields and options such as draft and publish.
The API calls a content type's definition a schema. See
[The data model](../concepts/data-model.md).

**Database dialect**
Which database an install runs on: PostgreSQL, MySQL or SQL Server. The scheme of the
`DATABASE_URL` setting decides it. See
[Installation](../getting-started/installation.md#choose-a-database).

**Draft and publish**
An option on a content type. Its entries then carry a status of `draft`, `published` or
`archived`. A list on the Content API holds only published entries. A caller who may read
drafts can filter on the status to see the others. See
[The data model](../concepts/data-model.md).

**Entitlements**
What your license grants, as `GET /api/admin/entitlements` reports it to an `admin` or
`super_admin`. It lists the plan, the license state, the features that run, the limits, the
expiry and the grace period. It never shows the license itself. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

**Entry**
One item of a content type, such as one post or one product. Its values sit under `data`.
See [The data model](../concepts/data-model.md).

**Feature**
A part of the product that can run or not, such as webhooks, search or multi-factor
authentication. Some are included free on every install. The rest need a license that names
them. See [Features](../features/index.md).

**Field**
One value in a content type. It has a `field_type` such as `text`, `number` or `relation`,
and flags such as `required` or `unique`. See [The data model](../concepts/data-model.md).

**Flow**
An automation or custom endpoint drawn on a canvas: a trigger, then the steps it runs. See
[Flows](../features/flows.md).

**Free tier**
An install with no license. Every feature marked "Included free" runs on it, with no time
limit. See [Licensing and tiers](../concepts/licensing-and-tiers.md).

**JWKS**
JSON Web Key Set. The Content API serves it at `GET /.well-known/jwks.json` with no sign-in.
It publishes the engine's public signing key, so another service can check a LyEve session
token without a shared secret.

**License key**
The value of the `LYEVE_LICENSE_KEY` setting. It is either a signed token or a key that
starts with `lyeve_live_` (`lyeve_test_` for a test key). The engine checks a signed token
on the instance with no network call. It exchanges a key for a signed token with the license
server, keeps that token, and exchanges again only when it nears expiry. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

**LyEve Builder**
Design and publish your site's pages, while the content stays in your own engine. See
[LyEve Builder](../builder/index.md).

**LyEve Console**
The browser app your team works in. You write and publish content, manage users and roles,
and configure the engine there. It signs you in and calls the Admin API for you, so a script
can do anything it does. See [LyEve Console](../console/index.md).

**LyEve Core**
The engine. It stores your content, accounts and tenants on PostgreSQL, MySQL or SQL Server,
and serves them over the Admin API and the Content API. MIT licensed. See
[Concepts](../concepts/index.md).

**Preset**
A ready-made set of content types created in one call. Once created, the content types are
yours to change. See [Schema presets](schema-presets.md).

**Relation**
A field that links an entry to entries of another content type, such as a post to its author.
See [The data model](../concepts/data-model.md).

**Revision**
A stored earlier version of an entry. Content history is off by default. Once you turn it on
for a content type, every save that changes an entry keeps a revision. You can compare
revisions and restore one. See [Content history](../features/content-history.md).

**Role**
A name on an account or a key that decides what it may do. Three are built in: `super_admin`,
`admin` and `editor`. See [Roles and permissions](../guides/user/roles-and-permissions.md).

**Setup token**
The one-time secret that creates the first administrator. While no account exists, the
engine prints one to its standard error at startup. You can set your own in the
`LYEVE_SETUP_TOKEN` setting instead, at least 16 characters long. It stops working once the
first administrator exists. See the
[Quickstart](../getting-started/quickstart.md#2-create-the-first-administrator).

**Super admin**
The highest role. It can act in any tenant by naming it in the `X-Tenant-ID` header. The
routes that affect the whole instance require it. See
[Roles and permissions](../guides/user/roles-and-permissions.md).

**Tenant**
An isolated customer, brand or site within one install. A slug names it: lower-case letters,
digits and `_`, starting with a letter, at most 63 characters. A session and an API key each
act in one tenant and see only its data. A user can belong to several tenants. See
[Tenants](../features/tenants.md).

## See also

- [Core concepts](../concepts/index.md): how these terms fit together.
- [API endpoints](api-endpoints.md): where these terms appear in the HTTP APIs.
