---
title: Cache, request capture and idempotency screens
description: Every control on the console's Cache, Request capture and Idempotency screens, what each one does and who can use it.
sidebar:
  order: 26
covers:
  console: ["/admin/observability/cache", "/admin/observability/cache/rules", "/admin/observability/cache/stored", "/admin/observability/captures", "/admin/observability/captures/rules", "/admin/observability/captures/sets", "/admin/observability/idempotency"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install, with one cache provider, up to 10 response cache rules per tenant and every request captured for a day. Several cache providers and more rules need a license with the `cache-pro` feature. Capture rules and saved replay sets need `request-capture-pro`. See [pricing](https://lyeve.com/pricing/).

These screens show what the engine keeps between requests. **Cache** shows
the cache providers, the response cache rules and the stored entries.
**Request capture** lists the requests the engine recorded, chooses which
ones it keeps and replays saved sets of them. **Idempotency** lists the keys
that stop a retried write from running twice.

All three sit under **Insight** > **Observability**, and an admin and a super
admin both see them. **Cache** has three tabs: **Overview**, **Response
cache rules** and **Stored**. **Request capture** has three tabs:
**Captures**, **Capture rules** and **Replay sets**. **Idempotency** is one
page.

## Who sees each screen

The cache counters and the stored keys describe every tenant, so only a
super admin reads them. Everything else is the same for both roles.

| Screen | Super admin | Admin |
|---|---|---|
| **Cache**, **Overview** | The counters and the providers | The providers only |
| **Cache**, **Response cache rules** | Every control, for the tenant they are in | Every control, for their own tenant |
| **Cache**, **Stored** | The stored keys, a flush and a flush for each tag | A flush of their own tenant's responses. No keys. |
| **Request capture**, **Captures** | Every tenant's captures | Their own tenant's captures |
| **Request capture**, **Capture rules** and **Replay sets** | Every control | Every control |
| **Idempotency** | Every control, over every tenant's keys when the session is in no tenant | Every control, over their own tenant's keys |

To learn how each feature works, see [Caching](../features/caching.md),
[Request capture](../features/request-capture.md) and
[Idempotent requests](../features/idempotent-requests.md). The other entries
under **Observability** are described in
[Observability screens](observability.md) and
[Monitoring and errors](monitoring-and-errors.md).

## Overview

**Insight** > **Observability** > **Cache**. An admin and a super admin can
open it.

A super admin sees four counters at the top:

- **Hit rate** is the share of cache lookups that found an entry. It reads
  **No requests yet** before the first lookup.
- **Entries** is the number of entries the cache holds.
- **Evicted** counts entries removed before they expired because the store
  was full. It turns amber above zero, and a warning names how full the
  store is.
- **Misses** counts lookups that found nothing.

**Providers** lists each cache provider with its kind, its **Circuit** and
its **Priority**. Priority `0` is tried first. **Circuit** reads one of
these:

- **Healthy**: the provider answers.
- **Taken out of use after failures**: its circuit breaker tripped, and the
  next provider takes its requests. A red warning above the counters says
  so, because the hit rate stays normal while this happens.
- **Testing whether it recovered**: the engine is trying it again.
- **Not reported**: the provider gave no state.

A line above the table says whether every provider runs with failover, or
whether the license allows one provider. A second table, **Not running**,
lists configured providers that did not start, with the reason in **Why**.

| Control | What it does | Who can use it |
|---|---|---|
| **Overview**, **Response cache rules**, **Stored** | Switch between the three cache tabs. | Admin, super admin |
| **Reset the circuit for** a provider | The circular arrow, titled **Try this provider again**. Shown only on a provider marked **Taken out of use after failures**. It puts the provider back in use at once. | Super admin |

To bring a provider back, see
[Bring a provider back](../features/caching.md#bring-a-provider-back).

## Response cache rules

**Cache** > **Response cache rules**. An admin and a super admin can open it.

![The Response cache rules tab: New rule, Purge all, the Purge by tag field with Purge tag, and a table of rules, each with its route, time to live, tags, state and its Purge, Edit and Delete buttons.](images/console-cache-and-requests-rules.png)

A response cache rule serves the answers of one public read route from the
cache, for the tenant you are in. A badge beside the heading counts the
rules. On an install without `cache-pro` it reads like **3 of 10 rules**.
At the limit, **New rule** is turned off and a warning says **All available
rules are in use**. The rules you already have keep serving.

Each row shows:

- **Route**, the path the rule matches.
- **Time to live**, in the largest whole unit, such as **5 min** or **2 h**.
- **Tags**, the content types whose changes clear the rule's answers. It
  reads **Every content change** for a rule with no tags.
- **State**, **Serving** or **Off**.

**Tags in use** beside the purge controls lists every tag the rules carry.

| Control | What it does | Who can use it |
|---|---|---|
| **New rule** | Opens the [New rule](#new-rule-and-edit-rule-drawer) drawer. The empty list shows it too. Turned off at the rule limit. | Admin, super admin |
| **Purge all** | Asks **Purge every cached response of this tenant?**, then removes them. The rules stay. | Admin, super admin |
| **Purge by tag** | The tag whose answers to remove, such as `posts`. | Admin, super admin |
| **Purge tag** | Turned on once **Purge by tag** holds a tag. Asks **Purge the responses tagged with this tag?**, then removes the answers of every rule with that tag. | Admin, super admin |
| **Purge** a route | The eraser in the rule's row. Asks **Purge what** the route **cached?**, then removes that rule's answers. | Admin, super admin |
| **Edit** a route | The pencil. Opens the rule in the **Edit rule** drawer. | Admin, super admin |
| **Delete** a route | The trash can. Asks **Delete the rule for** the route, then deletes the rule and its cached answers. The route is then answered without the cache. | Admin, super admin |

Every purged answer is computed again on its next request. To walk a rule
and a purge, see
[Cache the answers of public routes](../features/caching.md#cache-the-answers-of-public-routes)
and [Purge cached answers](../features/caching.md#purge-cached-answers).

### New rule and Edit rule drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Route** | A path under `/api/v1/` with no query, such as `/api/v1/delivery/{schema}`. A segment can be a glob such as `post-*` or a `{name}` for any one segment. `**` can only come last. It starts as `/api/v1/content/{schema}`. | Admin, super admin |
| **Time to live, in seconds** | How long an answer is served before it is computed again, from 1 second to a year. It starts at `300`. | Admin, super admin |
| **Tags** | Up to 32 content type names, separated by commas. Leave it empty to clear the rule on every content change. | Admin, super admin |
| **Serve from the cache** | On by default. A rule that is off caches nothing and keeps its place. | Admin, super admin |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |
| **Create**, or **Save** when editing | Saves the rule. A route the engine never caches, such as a sign-in route, is refused with its reason. | Admin, super admin |

## Stored

**Cache** > **Stored**. An admin and a super admin can open it.

![The Stored tab for a super admin: Flush the cache, a Flush button for each tag, and the stored entries with their key, size, tags and expiry.](images/console-cache-and-requests-stored.png)

A super admin sees the entries the cache holds, 50 to a page. While their
session is in a tenant, only that tenant's keys are listed. Each row shows
its **Key**, its **Size**, its **Tags** and when it **Expires**. The tab's
badge counts the entries. A provider that cannot list its entries shows a
notice instead, and the **Overview** counters still count them.

An admin sees only the flush button and the line **Only super admins can see
stored keys, because the store has every tenant's keys.**

The **Tags** column shows the names the cache files each answer under. An
answer a response cache rule stored carries several of them:

| Tag | Held by |
|---|---|
| `rc:all:tenant:<tenant>` | Every answer the tenant's rules cached |
| `rc:rule:<rule id>:tenant:<tenant>` | The answers of one rule |
| `rc:tag:<content type>:tenant:<tenant>` | The answers of every rule tagged with that content type |
| `rc:untagged:tenant:<tenant>` | The answers of every rule with no tags |

| Control | What it does | Who can use it |
|---|---|---|
| **Flush this tenant's responses** | Shown to an admin, and to a super admin whose session is in a tenant. Asks **Flush this tenant's cached responses?**, then removes every answer the tenant's rules cached. Other tenants' entries stay. | Admin, super admin |
| **Flush the cache** | Shown to a super admin whose session is in no tenant. Asks **Flush the cache?** The question warns that on an engine with many tenants it removes every key of every tenant. | Super admin |
| **Flush** a tag | One button for each tag on the listed entries. Asks **Flush everything tagged** the tag. It takes the tag off every entry that carries it. An entry is removed only when that was its last tag. | Super admin |
| Pager | Moves through the entries, such as **Entries 1 to 2 of 2**. | Super admin |

On engine v0.68.0 a flush by tag removes no cached answer. Each answer a rule
stored carries at least two other tags, so it stays and is still served. The
question says every entry with the tag is removed. To remove cached answers,
use **Purge** or **Purge tag** on the
[Response cache rules](#response-cache-rules) tab. The flush also takes the
tag off those answers, so a purge that works through the same tag no longer
finds them. After a flush of a content type's tag, use **Purge** on the
rule's row.

Every flushed key is computed again on its next request, which adds that
load to the database at once.

## Captures

**Insight** > **Observability** > **Request capture**. An admin and a super
admin can open it.

The list shows the requests the engine captured, newest first, 50 to a page.
The tab's badge counts them. Each row shows the **Request** (its method and
path), its **Status**, how long it **Took** and when it was **Captured**.

A super admin's heading reads **Captures from every tenant**, and a
**Tenant** column names who sent each request. A replay set holds only
captures from your own tenant. While your session is in a tenant, a row from
another tenant cannot be selected. An admin's heading reads **Captures**, and
the list holds their own tenant's requests.

| Control | What it does | Who can use it |
|---|---|---|
| **Captures**, **Capture rules**, **Replay sets** | Switch between the three tabs. | Admin, super admin |
| **Select** a request | The checkbox in its row. Adds the capture to the selection for a replay set. | Admin, super admin |
| **New replay set** | Reads **New replay set from 2** with two rows selected. Opens the **New replay set** drawer. A set holds at most 50 captures. | Admin, super admin, with `request-capture-pro` |
| **Name** | In the drawer: the set's name, unique in your tenant. The drawer says how many captures it holds, replayed in the order you selected them. | Admin, super admin, with `request-capture-pro` |
| **Cancel**, **Create** | In the drawer: close it, or save the set. The console confirms **Replay set** with its name **created.** | Admin, super admin, with `request-capture-pro` |
| Pager | Moves through the captures. | Admin, super admin |

Without `request-capture-pro`, a notice says **Capture rules and replay sets
are not included**, and **New replay set** stays off. The console has no
button to read one capture in full, replay a single capture, compare two
captures or delete old ones. Those are API calls, walked in
[Request capture](../features/request-capture.md#try-it).

## Capture rules

**Request capture** > **Capture rules**. An admin and a super admin can open
it.

A capture rule chooses which of your tenant's requests are kept, how many and
for how long. The line under the heading says which state the tenant is in:

- With no enabled rule, every request is kept for a day.
- Once a rule is enabled, only requests that match an enabled rule are kept.
  The first matching rule applies.

Each row shows the **Route**, the **Method** (**Every method** or one
method), the **Sample** as a percentage, how long requests are **Kept for**,
and the **State**: **Capturing** or **Off**.

| Control | What it does | Who can use it |
|---|---|---|
| **New rule** | Opens the **New rule** drawer. The empty list shows it too. | Admin, super admin, with `request-capture-pro` |
| **Edit** a route | The pencil. Opens the rule in the **Edit rule** drawer. Without `request-capture-pro` it is turned off on an enabled rule. | Admin, super admin |
| **Switch off** a route | Shown beside the turned-off **Edit** on an enabled rule when the license lacks `request-capture-pro`. Saves the rule switched off. | Admin, super admin |
| **Delete** a route | The trash can. Asks **Delete the rule for** the route. The captures it kept stay until their retention ends. | Admin, super admin |
| **Route** | In the drawer: an absolute path, such as `/api/v1/content/orders/**`. A segment can be `*` or a `{name}`, and `**` can only come last. It starts as `/api/v1/**`. | Admin, super admin |
| **Method** | In the drawer: **Every method**, or one of `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` and `OPTIONS`. | Admin, super admin |
| **Sample, as a percentage** | In the drawer: the share of matching requests kept, from 0 to 100. It starts at `100`, which keeps every one. | Admin, super admin |
| **Kept for** | In the drawer: **1 hour**, **6 hours**, **1 day**, **3 days**, **7 days**, **14 days** or **30 days**. It starts at **1 day**. Replays of a capture are kept as long. | Admin, super admin |
| **Apply this rule** | In the drawer: on by default. Without `request-capture-pro` it cannot be switched on. | Admin, super admin, with `request-capture-pro` to switch on |
| **Cancel**, **Create** or **Save** | In the drawer: close it, or save the rule. The console confirms **Rule for** the route **created.** | Admin, super admin |

Enabling the first rule changes what the tenant keeps: from then on, a
request no enabled rule matches is not captured. To walk a rule, see
[Choose what is captured](../features/request-capture.md#choose-what-is-captured).

## Replay sets

**Request capture** > **Replay sets**. An admin and a super admin can open
it.

![The Replay sets tab after a replay was refused: the warning This set includes a write, with its Replay including writes button, above three sets, kiosk-cache-check, settings smoke and Content smoke, each with its Replay and Delete buttons.](images/console-cache-and-requests-replay-write.png)

Each row shows the **Set**, how many **Captures** it holds and when it was
**Created**. With no sets, the tab links to **Captures**, where you build one.

A replay sends each request in the set again, against this engine, with your
credentials in place of the redacted ones. The results appear below the
table under **Replayed** and the set's name. A line says how many requests
returned the same response, such as **2 of 2 returned the same response as
when captured.** Each request then shows:

- its method and path, with a badge: **Same**, **Changed** or **Not
  replayed**.
- the status and the time before and after, such as **Status 200 then 200,
  1 ms then 2 ms**.
- the header and body differences, when there are any.
- the reason, for a capture that could not be replayed, such as one that
  expired.

A set that holds a write is refused before any of it runs. A warning then
says **This set includes a write** and **Nothing in the set has run yet.**

| Control | What it does | Who can use it |
|---|---|---|
| **Captures** | The link in the empty tab. Opens the **Captures** tab. | Admin, super admin |
| **Replay** a set | The play button. Asks **Replay** the set**?**, then replays it and shows the results. | Admin, super admin |
| **Replay including writes** | In the warning. Asks **Replay** the set**, writes included?**, then replays every request and repeats each write. | Admin, super admin |
| **Delete** a set | The trash can. Asks **Delete** the set**?** Its captures are kept. | Admin, super admin |

Replaying and deleting a saved set keep working without
`request-capture-pro`. To walk a set and read its results, see
[Replay a set of captures](../features/request-capture.md#replay-a-set-of-captures)
and [Read a diff](../features/request-capture.md#read-a-diff).

## Idempotency

**Insight** > **Observability** > **Idempotency**. An admin and a super admin
can open it.

Three counters count every key you can see, not only the ones on this page:
**Keys held**, **With a stored response** and **In flight**. An admin sees
their own tenant's keys. A super admin whose session is in no tenant sees
every tenant's keys. **In flight** turns amber above zero. A
line below counts the repeated requests on this page that got the stored
response instead of running again.

The **Keys** table lists each key, 50 to a page. Each row shows:

- **Key**, the value the client sent in the `Idempotency-Key` header.
- **Request**, the method and path it was sent with, such as
  `POST /api/v1/content/post`.
- **State**: **Stored** once the first request finished, **In flight** while
  it runs, or **Never finished** for a key still open after 60 seconds.
- **Replays**, how many repeats got the stored response.
- **Age**, such as **2m**. Point at it to read the time the key was made.

A red warning appears while a key has been open for more than 60 seconds.
Every retry with such a key is refused until the key expires, so release it
to let its next request run.

| Control | What it does | Who can use it |
|---|---|---|
| **Search keys** | Keeps the keys whose key, method or path holds the text. | Admin, super admin |
| **All**, **Not finished**, **Stored** | Keeps every key, the keys whose request has not finished, or the keys with a stored response. | Admin, super admin |
| **Clear filters** | Shown when nothing matches, under **No keys match these filters**. Removes the search and the filter. | Admin, super admin |
| **Release the key** | The open padlock, titled **Let the next request with this key run again**. Shown only on a key whose request has not finished. Asks **Release the key** with its value. If the original request is still running, the write then happens twice. | Admin, super admin |
| Pager | Moves through the keys, such as **Keys 1 to 1 of 1**. It keeps the search and the filter. | Admin, super admin |

The search, the filter and the page stay in the address, so a reload or a
shared link keeps them. To clear a key that holds a stored response, use the
API, as in [Idempotent requests](../features/idempotent-requests.md#try-it).
