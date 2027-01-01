---
title: Public content delivery
description: Serve published entries of chosen content types to anyone without a credential, in answers a CDN and browser may cache. Purge the CDN when content changes.
capability_of: content
covers:
  console: ["/admin/schema"]
  api: ["GET /api/admin/schemas/{name}", "GET /api/v1/delivery/{schema}", "GET /api/v1/delivery/{schema}/{id}", "POST /api/admin/schemas", "POST /api/admin/webhooks", "POST /api/v1/content/{schema}", "PUT /api/v1/content/{schema}/{id}/publish"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install.

Public content delivery serves the published entries of the content types you
mark to anyone. The caller sends no token, API key or session cookie. An
answer depends only on the host name and the URL. A CDN (content delivery
network) in front of the API can therefore keep each answer and serve your
visitors without reaching the instance.

The Content API's own reads at `/api/v1/content/` need a credential. They are
always answered `Cache-Control: private, no-store`, so no shared cache keeps
them. Use the delivery routes for content meant for everyone. Keep the
Content API for drafts, unmarked types and callers who sign in.

:::tip[Best for]
- **A public site or app behind a CDN.** Pages, posts and product data that
  every visitor sees the same way.
- **Reading content from the browser.** Any site may read a delivery answer,
  with no token in the page.
:::

:::note[Use something else when]
- A reader must sign in, or sees drafts. Use the
  [Content API](../reference/api-endpoints.md#read-and-write-content) with a
  credential.
- You need search, a language other than the stored one, a sort on a field
  other than `created_at`, or a filter on a related entry's fields. The
  delivery routes take none of these in this release.
:::

## How it works

| Step | What happens |
|---|---|
| Mark | A content type's definition carries `"public_delivery": true`. Unmarked is the default, so nothing becomes public on upgrade. |
| Resolve | The tenant (the organization that owns the content) comes from the request's host, as for every public route. Nothing in the request can name another tenant. |
| Refuse | A request that carries an `Authorization` header, an `X-API-Key` header or a session cookie answers `400`. |
| Read | Only published entries are served. A field marked `"private": true` is left out, and so is a relation into a type that is not marked. |
| Answer | The answer is public, with a lifetime for browsers, a longer one for shared caches and a strong `ETag`. |

## Try it

You need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.
The example runs on a single-tenant install on `localhost`, where every
request belongs to the one tenant. The commands use `jq` to read values out
of the answers.

**1. Create a marked content type.** This step uses the API. To do it in the
console, or to mark a type you already have, see
[Mark a content type](#mark-a-content-type). Send this definition:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "press_release",
        "display_name": "Press release",
        "with_draft_publish": true,
        "public_delivery": true,
        "fields": [
          { "name": "title", "field_type": "text", "required": true },
          { "name": "slug", "field_type": "text", "indexed": true },
          { "name": "body", "field_type": "rich_text" },
          { "name": "embargo_note", "field_type": "text", "private": true }
        ]
      }'
```

- `with_draft_publish` lets an entry be saved as a draft before it is
  published.
- `public_delivery` marks the type for the delivery routes.
- `"private": true` on `embargo_note` keeps that field off the delivery
  routes. Your editors still see it in the console and on the Content API.

The answer is `200` with the stored definition. These are the parts this step
set:

```json
{
  "name": "press_release",
  "with_draft_publish": true,
  "public_delivery": true
}
```

The `fields` array of the answer also lists the `id` field the type gets on
its own, and `embargo_note` carries `"private": true`. Neither
`public_delivery` nor `private` changes the database tables.

**2. Save an entry as a draft.** `"_status": "draft"` saves it unpublished.
Without it, a new entry is published at once.

```bash
curl -s -X POST http://localhost:3002/api/v1/content/press_release \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Spring launch", "slug": "spring-launch", "body": "<p>Out now.</p>", "embargo_note": "Hold until 9:00", "_status": "draft"}}' \
  | tee entry.json
ID=$(jq -r .id entry.json)
```

The answer is the new entry. The command keeps it in `entry.json` and puts
its `id` in `ID`:

```json
{
  "id": "1ab92d4c-28b2-47d9-b60c-b4897fbecd8f",
  "data": {
    "_status": "draft",
    "body": "<p>Out now.</p>",
    "embargo_note": "Hold until 9:00",
    "id": "1ab92d4c-28b2-47d9-b60c-b4897fbecd8f",
    "slug": "spring-launch",
    "title": "Spring launch"
  },
  "created_at": "2026-12-18T09:22:54.494104Z",
  "updated_at": "2026-12-18T09:22:54.494104Z"
}
```

**3. Read the draft with no credential.**

```bash
curl http://localhost:3002/api/v1/delivery/press_release/$ID
```

The answer is `404`, the same answer an id that does not exist gets:

```json
{"code": "not_found", "error": "not found", "request_id": "88141942646b3b3a84427ea78e97506f"}
```

**4. Publish the entry.**

```bash
curl -X PUT http://localhost:3002/api/v1/content/press_release/$ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

**5. Read it again with no credential.**

```bash
curl -i http://localhost:3002/api/v1/delivery/press_release/$ID
```

The answer is `200`. These are the headers that matter for caching, and the
entry follows them:

```text
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=60, stale-if-error=600
Etag: "c2d452426020c8436442253ad4c843cb53a7852499787849d94c539202bb404e"
```

```json
{
  "id": "1ab92d4c-28b2-47d9-b60c-b4897fbecd8f",
  "data": {
    "_status": "published",
    "body": "<p>Out now.</p>",
    "slug": "spring-launch",
    "title": "Spring launch"
  },
  "created_at": "2026-12-18T09:22:54.494104Z",
  "updated_at": "2026-12-18T09:22:54.513061Z"
}
```

`embargo_note` is not in the entry. The answer also carries the instance's
security headers, which do not affect caching.

The list is at `/api/v1/delivery/press_release`. It answers a bare JSON array
of the published entries, newest first. A draft is not in the list.

**6. Revalidate.** A cache that holds the answer sends its `Etag` back in
`If-None-Match`. This command reads the `Etag` header into `ETAG` and does
the same:

```bash
ETAG=$(curl -s -D - -o /dev/null http://localhost:3002/api/v1/delivery/press_release/$ID \
  | awk -F': ' 'tolower($1) == "etag" {print $2}' | tr -d '\r')
curl -i http://localhost:3002/api/v1/delivery/press_release/$ID \
  -H "If-None-Match: $ETAG"
```

The answer is `304` with no body while the entry is unchanged:

```text
HTTP/1.1 304 Not Modified
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=60, stale-if-error=600
Etag: "c2d452426020c8436442253ad4c843cb53a7852499787849d94c539202bb404e"
```

## Mark a content type

<div class="paths">
<div data-path="console">

1. Open **Schema builder** in the sidebar.
2. Choose the content type in the **Content types** list. To start a new one,
   choose **New content type** instead.
3. Open **Table settings**. Under **Public delivery**, tick
   **Serve on public delivery**. A type without **Draft and publish** shows a
   warning, because every one of its entries is then served.
4. Tick **Draft and publish**, among the columns at the top of
   **Table settings**, if editors must hold entries back as drafts. On a saved
   type the entries it already holds stay published.
5. In the field list, tick the **Private** box in the row of each field the
   delivery routes must never serve.
6. Choose **Save** in the toolbar.

The console confirms with "Saved" and the type's display name.

![Schema builder with Table settings open, showing the Draft and publish box, the Serve on public delivery box under Public delivery, and the Private column in the field list.](images/content-delivery-public-delivery.png)

</div>
<div data-path="api">

1. Read the type's current definition from
   `GET /api/admin/schemas/<name>`.
2. Add `"public_delivery": true` to it, and `"private": true` to each field
   the delivery routes must never serve.
3. Send the whole definition back to `POST /api/admin/schemas`, as step 1 of
   [Try it](#try-it) does. The definition you send replaces the stored one,
   so keep every field in it.

The answer is `200` with the stored definition.

</div>
</div>

Turning the mark off stops new answers at once. A CDN or a cache rule keeps
the answers it already holds until they expire or are purged.

## What is served

- **Published entries only.** On a type with draft and publish, an entry is
  served once its `_status` is `published`. A draft, an archived or a deleted
  entry is not served. On a type without draft and publish, every entry is
  served.
- **No private fields.** A field marked `"private": true` is never in an
  answer. A filter on it gets the same `400` as a filter on a field that does
  not exist. The Content API still serves the field to callers who may read
  it.
- **Relations into marked types only.** A relation into a type that is not
  marked is left out of the entry. A related entry that is not published reads
  as `null`.
- **The tenant from the host.** On a multi-tenant install a visitor reaches a
  tenant through a [domain mapped to it](tenants.md#serve-a-tenant-on-its-own-domain).
  A host that resolves to no tenant answers `404`, and so does a type the
  tenant has not marked.

## The URL grammar

Each entry and each list has exactly one URL, so a cache holds one copy of
each answer. The routes take these parameters and nothing else:

| Parameter | On | Does |
|---|---|---|
| `limit` | The list | Entries per page, 1 to 200. Default 25. |
| `offset` | The list | Entries to skip, 0 to 10000. Default 0. |
| `filters[<field>]=<value>` | The list | Keep entries whose field equals the value, or meets the operator in `filters[<field>][<op>]=<value>`. At most 4 filters, each value at most 255 characters. |
| `sort` | The list | `sort=created_at` for oldest first, or `sort=-created_at` for newest first, which is also the order without it. |
| `populate` | The list and the read by id | Relations to return inline, comma-separated, at most 8 paths. |
| `depth` | The list and the read by id | Levels of relations to return inline, 0 to 2. |
| `fields` | The list and the read by id | Return only the named fields of each entry, comma-separated, such as `fields=title,slug`. |

- **Filters** work on `id` and on fields of the types `text`, `email`, `url`,
  `uid`, `relation`, `integer`, `decimal`, `boolean`, `date` and `datetime`.
  The value must be in the field's own form:
  - an id or a relation: a UUID in lower case with hyphens
  - a boolean: `true` or `false`
  - a date: `2026-11-04`

  Filter a `belongs_to` relation by its column, such as
  `filters[author_id]=<uuid>`. Use `curl -g` so curl does not read the
  brackets itself.
- **Operators** are the ones the Content API's list takes on each field type,
  as [Filter and sort a list](../reference/api-endpoints.md#filter-and-sort-a-list)
  lists them. An equality is written `filters[<field>]=<value>` only, so
  `filters[<field>][eq]` answers `400`. `in` and `nin` repeat the key once for
  each value, up to 50, and count as one of the four filters. A value given
  twice in one `in` or `nin` answers `400`. The bounds `gt`, `gte`, `lt` and
  `lte` work on `created_at` only, and each counts as one filter. A path
  through a relation, such as `filters[author.name]`, answers `400`.
- **Sort** takes `created_at` only, the one field every page can read in index
  order. A sort on any other field answers `400`.
- **Populate and depth** follow `belongs_to` relations into marked types only.
  A path has at most two segments, such as `author` or `author.company`, and
  each segment names a relation. A wildcard, a field list, a to-many relation
  or a path into a type that is not marked answers `400`. `depth` skips
  to-many relations.
- **Fields** name each field once, with no space around a name. `id`,
  `created_at` and `updated_at` are in every entry and cannot be named. A name
  the type does not have, or a private field, answers `400`.
- **An id** must be written in lower case with hyphens. Any other spelling,
  such as upper case or braces, answers `404`.
- **The type's name** must be spelled exactly as it is stored. Another
  spelling answers `404`.
- **No language.** An entry is served as it is stored, and `Accept-Language`
  is not read. A request with a `locale` such as `fr` answers `404`, and one
  whose `locale` is not a language tag answers `400`.

Any other parameter not in the table, a parameter sent twice, or a value out
of its range answers `400`. Nothing is clamped or ignored, because each would be a
second URL for the same answer.

This list keeps the entries whose `slug` is `spring-launch`:

```bash
curl -g "http://localhost:3002/api/v1/delivery/press_release?limit=10&filters[slug]=spring-launch"
```

The answer is a JSON array of every published entry whose `slug` matches.
After [Try it](#try-it) it holds that one entry. An empty array means no
published entry matches.

```json
[
  {
    "id": "1ab92d4c-28b2-47d9-b60c-b4897fbecd8f",
    "data": {
      "_status": "published",
      "body": "<p>Out now.</p>",
      "slug": "spring-launch",
      "title": "Spring launch"
    },
    "created_at": "2026-12-18T09:22:54.494104Z",
    "updated_at": "2026-12-18T09:22:54.513061Z"
  }
]
```

## The headers

| Header | Value |
|---|---|
| `Cache-Control` | `public, max-age=60, s-maxage=300, stale-while-revalidate=60, stale-if-error=600` |
| `ETag` | A strong tag, the SHA-256 of the body. A matching `If-None-Match` gets `304`. |
| `Access-Control-Allow-Origin` | `*`, whatever `CORS_ORIGINS` names. Credentials are never allowed. |

- `max-age` is how long a browser keeps an answer. Set it with
  `DELIVERY_MAX_AGE`.
- `s-maxage` is how long a CDN or another shared cache keeps it. Set it with
  `DELIVERY_SHARED_MAX_AGE`.
- `stale-while-revalidate` and `stale-if-error` are fixed. A cache may serve
  an answer 60 seconds past its lifetime while it fetches a new one, and up to
  10 minutes past it while the instance fails.

Both settings take whole seconds from 1 to 86400 and are read once at boot.
See [configuration](../reference/configuration.md#caching-and-redis).

A browser's preflight (`OPTIONS`) to a delivery path is answered `204` for
any origin. It allows `GET` requests with the `If-None-Match` and
`If-Modified-Since` headers. `Access-Control-Max-Age: 86400` lets the browser
keep the preflight answer for a day.

An error answer (`400`, `404`, `429` or `503`) carries
`Cache-Control: no-store`, so no cache keeps it. A `404` for an entry that is
not yet published is therefore never cached, and the entry shows as soon as
it is published.

### Fetch from a browser

A browser sends no cookie on a cross-origin fetch by default. On the same
origin as LyEve Console it sends the console's session cookie, and the
request answers `400`. Fetch with `credentials: "omit"` there:

```js
const res = await fetch("https://api.example.com/api/v1/delivery/press_release?limit=10", {
  credentials: "omit",
});
const releases = await res.json();
```

## Put a CDN in front

1. **Forward the host.** The instance picks the tenant from the `Host` the
   request arrives with. Configure the CDN to send the visitor's host to the
   origin, or the host of a domain mapped to the tenant, not the origin's own
   address. A host that resolves to no tenant answers `404`.
2. **Send no credential.** Strip `Authorization`, `X-API-Key` and cookies on
   the delivery paths, or a request answers `400`.
3. **Name the CDN's addresses.** Behind a CDN the instance sees the CDN's
   addresses. Set `TRUSTED_PROXIES` to the CDN's published ranges, so the
   rate limit counts each visitor by the address in `X-Forwarded-For`.
   Without it, every visitor behind one edge shares one limit, and a busy
   edge gets `429`.
4. **Purge after a change.** Set up the purge below, or accept the delay
   without one.

The delivery routes run on the general per-address limit for public routes.
`PUBLIC_RATE_LIMITS` gives them a limit of their own, with entries for
`GET:/api/v1/delivery/{schema}` and `GET:/api/v1/delivery/{schema}/{id}`.

### Without a purge

A change shows within `s-maxage` plus `stale-while-revalidate`, six minutes
with the defaults. A browser that already holds an answer keeps it for its
own `max-age` on top, because no purge reaches a browser. If that delay is
acceptable, skip the purge.

### Purge with a webhook

A [webhook](webhooks.md) is free on every install. It can call a purge
endpoint you run, such as a small function at your CDN. That function checks
the webhook's signature and purges the delivery prefix with your CDN's own
API. Creating a webhook needs the `super_admin` role.

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Purge delivery cache",
        "url": "https://purge.example.com/lyeve",
        "events": ["after_create", "after_update", "after_delete"],
        "secret": "replace-with-a-long-random-secret"
      }'
```

- `url` is your purge endpoint. Its host must resolve to a public address,
  or the answer is `400` with `invalid input`.
- `secret` signs each delivery, so your endpoint can check it came from your
  instance. It needs at least 16 characters.

The answer is `201` with the new webhook. The secret is not in it:

```json
{
  "id": "c3bb17f3-cc52-4851-8990-23fab2e978cd",
  "name": "Purge delivery cache",
  "url": "https://purge.example.com/lyeve",
  "events": ["after_create", "after_update", "after_delete"],
  "schemas": [],
  "enabled": true
}
```

The answer also carries `tenant_id`, `created_at` and `updated_at`.

The request names no `schemas`, so the webhook fires for every content type.
It also fires when a type's definition changes. That delivery has
`"schema": "sys_schemas"` and the type's name in `data`. Your endpoint
receives the body and headers [webhooks](webhooks.md) describes, and decides
what to purge.

With `flow-pro`, the `cdn-purge-delivery`
[flow template](../how-to/flow-templates.md#cdn-purge-delivery) is the other
way. It purges the whole delivery prefix from Cloudflare after an entry or a
content type changes, with no endpoint of your own to run.

## Response cache on the instance

The [response cache](caching.md#cache-the-answers-of-public-routes) can keep
delivery answers on the instance too, so a request that reaches the origin
skips the database. One rule on `/api/v1/delivery/**` covers every type.

## Errors

Each error answer is JSON with `code`, `error` and `request_id`. The `error`
text says which rule refused the request.

| Status | `error` | When |
|---|---|---|
| `400` | `the delivery routes take no credential, so send the request without one` | The request carries an `Authorization` header, an `X-API-Key` header or a session cookie. |
| `400` | `unknown query parameter` | A parameter is not in the grammar. |
| `400` | `a query parameter is repeated` | A parameter is sent twice. |
| `400` | `invalid query parameter: <name>` | A value is out of range, or a filter, sort, populate path or field name is refused. `<name>` is the parameter, such as `filters` or `limit`. |
| `404` | `not found` | No such entry, an entry that is not published, an id not in lower case with hyphens, a type that is not marked, a request with a `locale`, or a host that resolves to no tenant. |
| `404` | `content delivery is unavailable` | A content type name that does not exist on the tenant. |
| `429` | `rate limit exceeded` | Too many requests from one address. |
| `503` | `content delivery is unavailable` | The type's definition or a related entry could not be read. Try again. |

## Related

- [API endpoints](../reference/api-endpoints.md): the Content API with a
  credential.
- [Caching](caching.md): the response cache on the instance.
- [Tenants](tenants.md): serve a tenant on its own domain.
