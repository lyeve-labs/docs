---
title: Caching
description: Cache reads in memory or in Redis, Valkey or KeyDB, and serve public routes from cached responses. Fail over between cache servers and flush the cache.
sidebar:
  order: 11
covers:
  console: ["/admin/observability/cache", "/admin/observability/cache/rules", "/admin/observability/cache/stored"]
  api:
    - "DELETE /api/admin/cache/entries/{key}"
    - "DELETE /api/admin/cache/rules/{id}"
    - "GET /api/admin/cache/benchmark"
    - "GET /api/admin/cache/entries"
    - "GET /api/admin/cache/providers"
    - "GET /api/admin/cache/providers/{name}"
    - "GET /api/admin/cache/rules"
    - "GET /api/admin/cache/rules/{id}"
    - "GET /api/admin/cache/stats"
    - "GET /api/admin/cache/tags/{tag}"
    - "GET /api/v1/delivery/{schema}"
    - "POST /api/admin/cache/flush"
    - "POST /api/admin/cache/flush/{tag}"
    - "POST /api/admin/cache/migrate"
    - "POST /api/admin/cache/providers/{name}/reset-circuit"
    - "POST /api/admin/cache/rules"
    - "POST /api/admin/cache/rules/purge"
    - "POST /api/admin/cache/rules/{id}/purge"
    - "PUT /api/admin/cache/rules/{id}"
    - "PUT /api/v1/content/{schema}/{id}/publish"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with one cache provider of any kind and up to 10 response cache rules per tenant. Several providers with failover, moving entries between providers, the provider benchmark and more rules need a license with the `cache-pro` feature. See [pricing](https://lyeve.com/pricing/).

Caching keeps the answers to frequent reads, so repeated requests skip the
database. Content items, content lists and the content type list are cached
on every install. A response cache rule also keeps the answers of a public
route, such as [public content delivery](content-delivery.md). A content
change clears the affected entries, so readers do not see stale content
after a write.

A cache provider is the place entries are stored: the instance's own memory,
or a Redis, Valkey or KeyDB server.

:::tip[Best for]
- **Taking read load off the database.** Each replica keeps a content item or
  a content list in its own memory for `CACHE_TTL`, a minute by default. A
  write clears it sooner.
- **Sharing one cache across replicas.** Point every replica at the same
  Redis, Valkey or KeyDB.
- **Serving public pages faster.** A response cache rule keeps the answers of
  a public route, and a content change clears them.
- **Surviving a cache server outage.** With `cache-pro`, list several servers.
  Requests move to the next one while the first is down.
- **Moving to a new cache server.** With `cache-pro`, copy the entries across
  before you switch.
:::

:::note[Use something else when]
- You want to cache one custom endpoint's answer. A flow's HTTP trigger has its
  own response cache, described under [flows](flows.md).
- You are setting up more than one replica. Caching is one of several things
  they share through Redis, and [scale and tune](../scaling/index.md) lists
  them all.
:::

## How it works

| Setup | Where entries live | Use it when |
|---|---|---|
| Default | Each replica's memory. | You run one replica. |
| `CACHE_DRIVER=redis` | One Redis, Valkey or KeyDB. | You run more than one replica. |
| Listed providers | Several servers, tried in order. More than one needs `cache-pro`. | One cache server going down must not slow every read. |

A content write clears the cached reads it changes, in its own tenant.
Flushing the cache never signs anyone out, because sign-in sessions are kept
apart from it.

In LyEve Console, caching is under **Insight > Observability > Cache**. The
page has three tabs:

- **Overview** shows four counters: **Hit rate**, **Entries**, **Evicted**
  and **Misses**. Below them, **Providers** lists each provider with its
  **Circuit** state and its **Priority**.
- **Response cache rules** lists each rule's **Route**, **Time to live**,
  **Tags** and **State**. Above the table are **Purge all**, the **Purge by
  tag** field and its **Purge tag** button. **New rule** is at the top right.
- **Stored** has the flush button. A super admin also sees the stored entries
  a page at a time, with their **Key**, **Size**, **Tags** and **Expires**.
  Each tag those entries carry gets a button labeled **Flush** and the tag.
  A tenant admin sees no entries, because the store holds every tenant's
  keys.

## Try it

For the console steps, sign in to the console as a super admin. For the API
steps, you need a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get
one.

**1. List the cache providers and their state.**

<div class="paths">
<div data-path="console">

Open **Insight > Observability > Cache**. On the **Overview** tab,
**Providers** lists `memory-primary`, of kind `inmemory`, as **Healthy**, with
**Priority** `0`.

![The Overview tab of the Cache page: Hit rate reads No requests yet, Entries reads 10, and Evicted and Misses read 0. The memory-primary provider of kind inmemory is Healthy with priority 0.](images/caching.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/cache/providers \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "data": [
    { "name": "memory-primary", "kind": "inmemory", "priority": 0, "entries": 0, "max_size": 10000, "circuit_state": "closed", "connected": true, "active": true }
  ],
  "inactive": [],
  "licensed": true,
  "limit": 50,
  "offset": 0,
  "total_count": 1
}
```

Each provider also carries its hit, miss, set and failure counters.
`licensed` is `true` when the license has `cache-pro`, and `false` on a free
install.

</div>
</div>

`priority` is the provider's place in the failover order, and `0` is tried
first. `circuit_state` is `closed` while the provider answers, which the
console shows as **Healthy**.

**2. Read the cache counters.**

<div class="paths">
<div data-path="console">

The four counters at the top of the **Overview** tab give the **Hit rate**,
**Entries**, **Evicted** and **Misses**. Before the first cached read,
**Hit rate** reads **No requests yet**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/cache/stats \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"hits":9,"misses":7,"sets":12,"deletes":12,"flushes":0,"evictions":0,"entries":0,"max_size":10000}
```

This answer comes from an install that has already served a few cached
reads. On a new install every counter reads `0`.

</div>
</div>

`hits`, `misses`, `sets`, `deletes`, `flushes` and `evictions` are summed over
the providers. `entries` and `max_size` belong to the provider serving reads.
An eviction is an entry removed before it expired because the store was full.

**3. Cache the answers of a public route for five minutes.** You need a
content type marked for public delivery, with one published entry. The
[public content delivery](content-delivery.md#try-it) steps create the type
`press_release` and publish an entry in it. Its delivery route,
`/api/v1/delivery/press_release`, answers without a token.

<div class="paths">
<div data-path="console">

1. Open the **Response cache rules** tab and choose **New rule**.
2. In **Route**, replace the suggested `/api/v1/content/{schema}` with
   `/api/v1/delivery/**`. The final `**` matches every path below
   `/api/v1/delivery/`.
3. Keep `300` in **Time to live, in seconds**. Leave **Tags** empty, and
   keep **Serve from the cache** on.
4. Choose **Create**.

![The New rule drawer over the Response cache rules tab. Route holds /api/v1/delivery/**, Time to live, in seconds holds 300, Tags is empty, Serve from the cache is on, and Create is at the bottom.](images/features-caching-new-rule.png)

The console confirms **Rule for /api/v1/delivery/\*\* created.** The table
lists the route with **5 min** under **Time to live**, **Every content
change** under **Tags**, and **Serving** under **State**.

![The Response cache rules tab with one rule: /api/v1/delivery/**, 5 min, Every content change, Serving, and its Purge, Edit and Delete buttons.](images/features-caching-rules.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "/api/v1/delivery/**", "ttl_seconds": 300}'
```

The answer is `201` with the rule:

```json
{"id":"21276085-a80c-48ae-a8e9-4212f360769b","pattern":"/api/v1/delivery/**","ttl_seconds":300,"tags":[],"enabled":true,"created_at":"2026-12-17T17:03:19.237719Z","updated_at":"2026-12-17T17:03:19.237719Z"}
```

The final `**` matches every path below `/api/v1/delivery/`. `"tags": []`
means every content change in the tenant clears the rule's answers.

</div>
</div>

Load the delivery list twice with no token, and print the `X-Cache` header of
each answer:

```bash
curl -s -o /dev/null -D - http://localhost:3002/api/v1/delivery/press_release | grep -i '^x-cache'
curl -s -o /dev/null -D - http://localhost:3002/api/v1/delivery/press_release | grep -i '^x-cache'
```

```text
X-Cache: MISS
X-Cache: HIT
```

`MISS` means the instance computed the answer and stored it. `HIT` means it
came from the cache. The answer stays cached until its five minutes pass or a
content change clears it. A `HEAD` request carries no `X-Cache` header, so
`curl -I` shows neither.

**4. Flush the cache.**

<div class="paths">
<div data-path="console">

1. Open the **Stored** tab. It lists the entry the last step cached.
   The response cache names its keys and tags itself, so they start with
   `rc:`. Each tag also gets a button labeled **Flush** and the tag, such
   as **Flush rc:all:tenant:default**. It takes that tag off each entry
   and removes only an entry left with no tag. An answer a rule cached
   keeps its other tags, so it stays cached. To remove answers by tag, use
   [Purge tag](#purge-cached-answers) instead.
2. Choose **Flush the cache**.
3. In the **Flush the cache?** dialog, choose **Flush**.

![The Stored tab with one entry of 822 B. Flush the cache comes first, then one Flush button for each of the entry's three rc: tags.](images/features-caching-stored.png)

The console confirms **Cache flushed.**, and the tab reads **No cached
entries yet**. For a tenant admin, or a session that names a tenant, the
button reads **Flush this tenant's responses**, and the console confirms
**Cache flushed for this tenant.**

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/flush \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"cache flushed"}
```

</div>
</div>

On a single-tenant install, the flush clears that tenant's cached responses.
The next anonymous load of the list answers `X-Cache: MISS` again:

```bash
curl -s -o /dev/null -D - http://localhost:3002/api/v1/delivery/press_release | grep -i '^x-cache'
```

```text
X-Cache: MISS
```

## One provider, or several with cache-pro

Every install runs one cache provider of any kind: in-memory, Redis, Valkey
or KeyDB, with every caching feature on it. You may list several providers
without `cache-pro`. The instance then starts the first one that works and
logs each one it left out by name. `GET /api/admin/cache/providers` lists the
left-out ones under `inactive`, with the reason `provider_limit`. The
console's **Overview** tab lists them under **Not running**.

A license with `cache-pro` starts the rest without a restart. If the license
lapses, every running provider keeps running until the next restart. The
restart starts the first one only. The cache that holds sign-in sessions is
separate and never counts as a provider.

## Share the cache through Redis

```bash
CACHE_DRIVER=redis
REDIS_URL=redis://redis.internal:6379/0
```

If `CACHE_DRIVER=redis` is set without `REDIS_URL`, the instance connects to
`redis://localhost:6379/0`. The same Redis also shares sign-in sessions and
sign-in lockouts between replicas. See [scale and tune](../scaling/index.md).

## Fail over between cache servers

This needs `cache-pro`. List providers by number, starting at `0`. The
lowest number is tried first. When a provider stops answering, requests move
to the next one. The provider returns to service once it answers again.

```bash
CACHE_PROVIDER_0_KIND=redis
CACHE_PROVIDER_0_NAME=primary
CACHE_PROVIDER_0_URL=redis://redis-a.internal:6379/0
CACHE_PROVIDER_0_ENABLED=true
CACHE_PROVIDER_1_KIND=inmemory
CACHE_PROVIDER_1_NAME=local
CACHE_PROVIDER_1_ENABLED=true
```

| Variable | Meaning |
|---|---|
| `CACHE_PROVIDER_N_KIND` | `redis`, `valkey`, `keydb` or `inmemory`. The list ends at the first number with no kind. |
| `CACHE_PROVIDER_N_NAME` | A name for the console and the API. Defaults to `<kind>-<N>`. |
| `CACHE_PROVIDER_N_URL` | The server address. |
| `CACHE_PROVIDER_N_ENABLED` | Must be `true`, or the provider is skipped. |
| `CACHE_PROVIDER_N_DEFAULT_TTL` | Entry lifetime for this provider, such as `5m`. |
| `CACHE_PROVIDER_N_MAX_ENTRIES` | Entry ceiling for an `inmemory` provider. |

When `CACHE_PROVIDER_0_KIND` is set, `CACHE_DRIVER` and `REDIS_URL` are not
used for the cache. To use a skipped provider again before its timeout ends,
see [Bring a provider back](#bring-a-provider-back).

Sign-in sessions are kept on the server of the first Redis, Valkey or KeyDB
provider in the list, apart from the cache entries. Failover does not move
them. While that server does not answer, nobody can sign in.

### Skip a failing server faster

A circuit breaker stops sending requests to a provider that keeps failing,
and tries it again later.

| Variable | What it does | Default |
|---|---|---|
| `CACHE_CIRCUIT_ENABLED`, or `CACHE_PROVIDER_N_CIRCUIT_ENABLED` | Skip a provider after repeated failures. | `false` |
| `CACHE_CIRCUIT_MAX_FAILURES` | Failures in a row before it is skipped. | `5` |
| `CACHE_CIRCUIT_FAILURE_WINDOW` | The window those failures are counted in. | `120s` |
| `CACHE_CIRCUIT_OPEN_TIMEOUT` | How long it is skipped before a retry. | `30s` |
| `CACHE_CIRCUIT_HALF_OPEN_SUCCESSES` | Successful retries before it is used again. | `2` |

The `CACHE_CIRCUIT_*` names apply to `CACHE_DRIVER=redis`. With listed
providers, use the same names with the `CACHE_PROVIDER_N_` prefix, such as
`CACHE_PROVIDER_0_CIRCUIT_MAX_FAILURES`.

An in-memory provider has no circuit breaker, so it always reads
**Healthy**.

### Bring a provider back

A provider whose circuit breaker tripped takes no requests until its open
timeout passes. Once its server answers again, a super admin can put it
back at once.

The **Circuit** column of **Providers**, on the **Overview** tab, gives each
provider's state. The API returns the same state as `circuit_state`.

| **Circuit** | `circuit_state` | What it means |
|---|---|---|
| **Healthy** | `closed` | The provider takes requests. |
| **Taken out of use after failures** | `open` | The breaker tripped. Requests go to the next provider. |
| **Testing whether it recovered** | `half_open` | The open timeout passed, and a few requests try the provider again. |
| **Not reported** | none | The provider reports no state. |

While a provider is tripped, the tab also shows a red alert above the
counters. It reads **1 provider is switched off by their circuit breaker.**
The next provider takes over, so **Hit rate** looks normal and only the
alert shows the outage.

In this example, `primary` and `replica` are two Redis servers, and `local`
is in memory. The server behind `replica` stopped answering.

![The Overview tab with a red alert saying 1 provider is switched off by their circuit breaker. In Providers, primary and local read Healthy, replica reads Taken out of use after failures, and a circular arrow button ends replica's row.](images/features-caching-tripped.png)

Fix or restart the cache server first. Then:

<div class="paths">
<div data-path="console">

1. Open **Insight > Observability > Cache**.
2. In the tripped provider's row, choose the circular arrow button, titled
   **Try this provider again**. Only a super admin sees it, and only on a
   tripped row.

The console confirms **Circuit reset for replica.** The row reads
**Healthy**, and the alert goes away.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/providers/replica/reset-circuit \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"circuit breaker reset","provider":"replica"}
```

`GET /api/admin/cache/providers/replica` then answers `"circuit_state":
"closed"`. An unknown name answers `404`.

</div>
</div>

A reset does not test the server. If it still does not answer, the provider
trips again after its next run of failures. With `CACHE_PROBE_INTERVAL=2s`
and the server still down, `replica` read **Taken out of use after
failures** again within 15 seconds.

## Move to a new cache server

Copy entries from one provider to another before you switch. This needs a
super admin and `cache-pro`. Console 0.35.0 has no screen to move entries
or to time the providers, so both run over the API. In this example,
`primary` and `replacement` are the `CACHE_PROVIDER_N_NAME` values of the two
providers:

```bash
curl -X POST http://localhost:3001/api/admin/cache/migrate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"source": "primary", "destination": "replacement", "pattern": "*", "dry_run": true}'
```

```json
{"source":"primary","destination":"replacement","total_keys":1,"migrated_keys":0,"failed_keys":0,"skipped_keys":0,"duration":25880}
```

- `pattern` is a key glob and defaults to `*`.
- `dry_run` counts the keys and copies none.
- Without `overwrite`, a key the destination already holds is left as it is
  and counted in `skipped_keys`. With `"overwrite": true` it is replaced and
  counted in `migrated_keys`.
- `duration` is in nanoseconds.

`GET /api/admin/cache/benchmark?n=5` times each provider, and also needs
`cache-pro`. `n` is how many writes and reads each provider gets, at most
100. Its answer carries `providers_benchmarked` and, per provider in
`results`, the read and write rates and latencies.

Both routes answer `400` for a malformed request and `404` for an unknown
provider before the license is read. A `402` therefore means only that the
request needs `cache-pro`.

## Cache the answers of public routes

A response cache rule names a public read route and keeps its answers in the
cache. Each tenant holds 10 rules on every install, and `cache-pro` lifts the
limit.

| Field | Meaning |
|---|---|
| `pattern` | A path under `/api/v1/`, at most 255 characters. Each segment is literal, a glob such as `post-*`, or a parameter such as `{schema}` that matches any one segment. A final `**` matches whatever follows. One rule per pattern per tenant. |
| `ttl_seconds` | How long an answer is kept, in seconds. Any whole number from 1 to 2147483647. |
| `tags` | Up to 32 content type names whose changes clear what the rule cached. A rule with no tags is cleared by every content change in its tenant. |
| `enabled` | A rule that is off caches nothing and keeps its place. Default `true`. |

Rules serve anonymous public reads and nothing else. Such a read is a `GET`
under `/api/v1/` that carries no credential and that the instance resolved
to a tenant. A request with an `Authorization` header, an API key or a cookie
is never served from the cache and never stored. A signed-in caller may be
shown a different answer. The Content API's own content reads need a
credential, so rules serve the public routes that answer without one. Those
include [public content delivery](content-delivery.md) and
[search](search.md).

- On a single-tenant install every anonymous read belongs to that tenant, so
  any public route a rule names can be served.
- On a multi-tenant install an anonymous request reaches a tenant only through
  a [domain mapped to it](tenants.md). The tenant's public reads are served
  from the cache when they arrive on its own domain. The same read on the
  shared hostname passes through.

The cache does not warm itself, and no route fills it ahead of traffic. After
a clear, the next anonymous read of a path fills it again.

A search answered from the cache is not counted in the
[search analytics](search.md). An external search engine takes a change a few
seconds after the write. The cached searches of that content type are
cleared again once the engine has the change. An answer read in between
therefore does not stand for the rule's whole lifetime.

The first enabled rule whose pattern matches decides, oldest first. The cache
key is the tenant, the path, the query, `Accept-Language` and `Accept`. An
answer is stored only when all of these hold:

- It is a `200` that sets no cookie.
- It is not marked `no-store` or `private`.
- It is at most 1 MiB and is not compressed.
- Its `Vary` header names only `Accept`, `Accept-Language`,
  `Accept-Encoding` or the CORS request headers.

A hit answers with `X-Cache: HIT`, and a matching `If-None-Match` gets `304`.

### Cache public delivery

The [public delivery](content-delivery.md) routes answer without a
credential, so a rule can keep their answers. One rule on
`/api/v1/delivery/**`, as in step 3 of [Try it](#try-it), covers every marked
content type.

With no tags, every content change in the tenant clears the rule's answers.
So does a change to a content type's definition. That keeps fresh an entry
that populates a changed one. A rule tagged with content type names is
cleared only by changes to those types and to their definitions. The rule
keeps answers on the instance, and a CDN in front still needs its own purge.

### What is never cached

Whatever a rule names, these requests are never served from the cache or
stored in it. A pattern that can name only them is refused when you save it.

- Sign-in, sessions and second factors: `/api/v1/` followed by `auth`,
  `oauth`, `sso`, `saml`, `mfa`, `passkey`, `passkeys`, `webauthn`,
  `magic-link`, `password-reset`, `session`, `sessions`, `me`, `csrf` or
  `captcha`.
- Signed and expiring links: local storage downloads under
  `/api/v1/storage/local/`. Also any request whose query carries `sig`,
  `exp`, `expiry` or `token`, or a name containing `signature`, `expires`,
  `token` or `credential`.
- Media files under `/api/v1/media/`. Unpublishing or deleting a file would
  not clear a cached copy.
- Flow endpoints and incoming webhooks: `/api/v1/flows/` and
  `/api/v1/webhooks/`.
- Experiments and answers about the caller: `/api/v1/ab/`, the A/B test,
  feed and behavior routes of recommendations, `/api/v1/regions/nearest`,
  `/api/v1/quotas/`, `/api/v1/quota-requests`, `/api/v1/gdpr/` and
  `/api/v1/scim/`.
- Streams: `/api/v1/realtime/` and `/api/v1/ws/`.

### Clear cached answers

- A content create, update or delete clears, in its tenant, the answers of
  every rule tagged with that content type and of every rule with no tags.
  Publishing or unpublishing an entry through
  `PUT /api/v1/content/{schema}/{id}/publish` or `.../unpublish` is an update
  and clears the same answers.
- Changing or deleting a rule clears what it cached.
- A person's [erasure](../trust/data-protection.md#right-to-erasure) clears,
  in every tenant, the answers of every rule tagged `comments` or
  `form_submissions` and of every rule with no tags.
- A purge clears one rule's answers, the answers of every rule with a tag,
  or every answer the tenant has cached. The steps are in
  [Purge cached answers](#purge-cached-answers).

### Purge cached answers

A purge removes cached answers before their time to live ends. The rules
stay, and the next anonymous read stores each answer again. These steps use
the rule from step 3 of [Try it](#try-it). Step 1 gives it the tag
`press_release`, so a purge by tag can find it.

**1. Tag the rule.**

<div class="paths">
<div data-path="console">

1. On the **Response cache rules** tab, choose **Edit**, the pencil, in the
   rule's row.
2. In **Tags**, type `press_release`, and choose **Save**.

The console confirms **Rule for /api/v1/delivery/\*\* saved.** The rule's
**Tags** cell reads `press_release`, and **Tags in use: press_release**
appears beside the purge controls.

</div>
<div data-path="api">

Put the rule's `id`, from the answer in step 3 of [Try it](#try-it), in
`RULE`. A `PUT` replaces the whole rule, so send every field:

```bash
curl -X PUT http://localhost:3001/api/admin/cache/rules/$RULE \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "/api/v1/delivery/**", "ttl_seconds": 300, "tags": ["press_release"], "enabled": true}'
```

The answer is `200` with the rule.

</div>
</div>

Load the delivery list twice with no token, so the cache holds its answer
again. The first answer reads `X-Cache: MISS` and the second `X-Cache: HIT`.

**2. Purge by tag.**

<div class="paths">
<div data-path="console">

1. In **Purge by tag**, type `press_release`. **Purge tag** stays disabled
   while the field is empty.
2. Choose **Purge tag**.
3. In the confirmation dialog, choose **Purge**.

The console confirms **1 response purged.**

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/rules/purge \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tag": "press_release"}'
```

```json
{"purged":1,"tag":"press_release"}
```

</div>
</div>

The next anonymous read of the list answers `X-Cache: MISS`. `purged` counts
the cached answers the purge removed.

**3. Purge one rule.**

<div class="paths">
<div data-path="console">

1. In the rule's row, choose **Purge**, the eraser.
2. In the **Purge what /api/v1/delivery/\*\* cached?** dialog, choose
   **Purge**.

The console confirms **1 response purged.**

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/rules/$RULE/purge \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"purged":1,"rule":"6314600a-..."}
```

The `rule` id is shortened here.

</div>
</div>

**4. Purge every answer of the tenant.**

<div class="paths">
<div data-path="console">

1. Choose **Purge all**.
2. In the **Purge every cached response of this tenant?** dialog, choose
   **Purge**.

The console confirms how many responses it purged, such as **1 response
purged.**

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cache/rules/purge \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"purged":1,"tag":""}
```

</div>
</div>

To take the tag off again, edit the rule and empty **Tags**. Its **Tags**
cell then reads **Every content change**.

### Replicas and limits

Each replica reads the rules again at most every 10 seconds. With the
in-memory provider each replica keeps its own cached answers, so a clear
reaches only the replica that saw the change. A shared Redis gives every
replica one cache.

Rate limits, the firewall and quotas count a cache hit like any other request.
`GET /api/admin/cache/rules` answers the rules as `data`, with `licensed` and
`limits`. Without `cache-pro`, `limits` reads
`{"rules": {"limit": 10, "current": 3}}`, and with it `limit` is `null`. If
the license lapses, every rule keeps serving, and only a new rule past 10 is
refused.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `CACHE_DRIVER` | `memory` or `redis`, when no providers are listed. | `memory` |
| `REDIS_URL` | The Redis address for `CACHE_DRIVER=redis`. | `redis://localhost:6379/0` |
| `CACHE_TTL` | How long an entry is kept when it was stored without a lifetime of its own. Also how long each replica keeps a content item or list in its memory. | `60s` |
| `CACHE_MAX_ENTRIES` | Entry ceiling for the in-memory provider. It also caps each replica's content item and content list caches, which hold `1000` each when it is unset. | `10000` |
| `CACHE_PROBE_INTERVAL` | How often providers are checked, such as `10s`. | `15s` |

Caching runs on every install. If you set `LYEVE_PLUGINS` to choose which
features start, include `cache` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

<details>
<summary>Cache routes</summary>

| Method | Path | Who | Result |
|---|---|---|---|
| `GET` | `/api/admin/cache/stats` | Super admin | `hits`, `misses`, `sets`, `deletes`, `flushes` and `evictions` summed over the providers, with the `entries` and `max_size` of the provider serving reads. |
| `GET` | `/api/admin/cache/entries` | Super admin | A page of the current entries, ordered by key, as `data`, `total_count`, `limit` and `offset`. Each entry has `key`, `size`, `created_at`, `expires_at`, `ttl_mode` and `tags`. Only the in-memory provider can list its entries. Behind any other provider the page is empty and carries a `note`. |
| `GET` | `/api/admin/cache/tags/{tag}` | Super admin | Keys carrying a tag, as `tag` and `keys`. |
| `POST` | `/api/admin/cache/flush` | Admin | Clears the cached responses of the request's tenant. A request that resolves to no tenant clears the whole cache. |
| `POST` | `/api/admin/cache/flush/{tag}` | Admin | Clears every entry with a tag. |
| `DELETE` | `/api/admin/cache/entries/{key}` | Admin | Clears one entry. |
| `GET` | `/api/admin/cache/providers` | Admin | Providers with their state and `priority`, with `limit` and `offset`, plus `licensed` and the `inactive` providers. |
| `GET` | `/api/admin/cache/providers/{name}` | Admin | One provider, with its `priority`. |
| `POST` | `/api/admin/cache/providers/{name}/reset-circuit` | Super admin | Puts a skipped provider back in service now. |
| `POST` | `/api/admin/cache/migrate` | Super admin | Copies entries from one provider to another. Needs `cache-pro`. |
| `GET` | `/api/admin/cache/benchmark` | Super admin | Times each provider. Query: `provider`, `n` (at most 100, default 100). Needs `cache-pro`. |
| `GET` | `/api/admin/cache/rules` | Admin | Your tenant's response cache rules, with `licensed` and `limits`. |
| `POST` | `/api/admin/cache/rules` | Admin | Create a rule: `pattern`, `ttl_seconds`, `tags`, `enabled`. `201`. |
| `GET` | `/api/admin/cache/rules/{id}` | Admin | One rule. |
| `PUT` | `/api/admin/cache/rules/{id}` | Admin | Replace a rule and clear what it cached. |
| `DELETE` | `/api/admin/cache/rules/{id}` | Admin | Delete a rule and clear what it cached. `204`. |
| `POST` | `/api/admin/cache/rules/{id}/purge` | Admin | Clear one rule's cached answers. Answers `rule` and `purged`. |
| `POST` | `/api/admin/cache/rules/purge` | Admin | Clear the answers of every rule with `tag`, or all of your tenant's. Answers `tag` and `purged`. |

</details>

## Errors

| Status | Message |
|---|---|
| `400` | `tag is required`, `key is required`, `provider name is required`, `invalid rule id`, `invalid request body`, `a tenant is required` |
| `400` | `tag is not valid percent-encoding`, `key is not valid percent-encoding` |
| `400` | `source and destination are required` |
| `400` | `?n= must be a positive integer`, `?n= must not exceed 100` |
| `402` | `payment_required`, naming `feature:cache-pro`, on migrate or the benchmark |
| `402` | `cap_exceeded` with `"cap": "cache.rules"`, an 11th rule without `cache-pro` |
| `403` | `cannot query another tenant's tags`, `cannot flush another tenant's cache entries`, `cannot delete another tenant's cache entries` |
| `404` | `provider "<name>" not found`, `failed to reset circuit breaker` on reset-circuit, or `cache provider not found` on migrate |
| `409` | `the tenant already has a rule for this pattern` |
| `422` | `pattern must be a path under /api/v1/`, `pattern must be at most 255 characters`, `pattern is a path and carries no query or fragment`, `** may only end a pattern`, `pattern cannot hold an empty segment`, `pattern holds a malformed glob` |
| `422` | `pattern names routes the cache never serves: sign-in, signed downloads, media files, flows, experiments or answers about the caller` |
| `422` | `ttl_seconds must be a positive number of seconds`, `a rule carries at most 32 tags`, `each tag is 1 to 64 letters, digits, dots, dashes or underscores` |
| `429` | `a benchmark is already in progress: try again later` |

## Related

- [Scale and tune](../scaling/index.md): everything more than one replica
  shares, Redis included.
- [Public content delivery](content-delivery.md): public reads a CDN and the
  response cache can keep.
- [Flows](flows.md): a response cache for one custom endpoint.
- [Idempotent requests](idempotent-requests.md): safe retries, also shared
  through Redis.
