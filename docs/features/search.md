---
title: Search
description: "Add full-text and instant search to the admin and your public site, on your database or an external engine. Tune it with synonyms and ranking weights."
sidebar:
  order: 64
covers:
  console: ["/admin/search", "/admin/search/settings", "/admin/search/synonyms"]
  api:
    - "DELETE /api/admin/search/ranking/{id}"
    - "DELETE /api/admin/search/synonyms/{id}"
    - "GET /api/admin/search"
    - "GET /api/admin/search/analytics"
    - "GET /api/admin/search/instant"
    - "GET /api/admin/search/public-schemas"
    - "GET /api/admin/search/ranking"
    - "GET /api/admin/search/synonyms"
    - "GET /api/v1/search/{schema}"
    - "POST /api/admin/search"
    - "POST /api/admin/search/analytics/click"
    - "POST /api/admin/search/analytics/log"
    - "POST /api/admin/search/reindex"
    - "POST /api/admin/search/synonyms"
    - "PUT /api/admin/search/public-schemas"
    - "PUT /api/admin/search/public-schemas/{schema}/rule"
    - "PUT /api/admin/search/ranking"
    - "PUT /api/admin/search/synonyms/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `search` feature. See [pricing](https://lyeve.com/pricing/).

Search finds entries by the words in them, ranks the best matches first and marks where each
match is. It runs in your database with nothing else to install, and can move to
Elasticsearch or Meilisearch for large catalogs. You choose which content types your public
site may search, and you can see what readers look for.

:::tip[Best for]
- **The search box on your site.** Let anyone search your articles or products, with no
  credential, on the content types you choose.
- **Autocomplete.** Suggest titles while the reader types.
- **Editors finding entries.** Search every entry in the tenant by its words, with facets
  for content type, status and tags.
- **Matching the words readers use.** Make a search for `laptop` also find `notebook`.
- **Learning what readers want.** See the top queries and the share of searches that found
  nothing.
:::

:::note[Use something else when]
- You only need entries of one content type with a field equal to a value. A Content API list
  with `?filters[<field>]=<value>` does that on every install. See
  [the data model](../concepts/data-model.md#entries).
:::

## How it works

A content type is the definition an entry follows, such as `story` or `product`. A tenant is
one site or customer on the instance, with its own entries.

| Part | What it does |
|---|---|
| Index | Every entry's title, body and tags, kept up to date as entries change. On PostgreSQL the tags are searched too. On MySQL and SQL Server only the title and the body are, matched with `LIKE` and no full-text index. Each search there reads every entry, so it slows as entries grow, and SQL Server logs this once at start. An external search engine keeps its own index. |
| Full-text search | Ranks entries by how well they match, with filters, facets and marked snippets. Admins search every status. |
| Instant search | Titles that start with what the reader has typed so far, published entries only. |
| Public search | Published entries of the content types you list, for anyone, on your tenant's own host. A rule per type can narrow which fields and entries it matches. |
| Synonyms and weights | Widen a search to other words, and count a title match above a body match. |
| Analytics | Each search's text, result count and time. |

## Try it

You need one published entry. The [content lifecycle](content-lifecycle.md#try-it) steps
create a `story` entry titled `Hello`. Their rollback leaves it a draft, so publish it again
before you start.

For the console steps, sign in to LyEve Console as an `admin` or `super_admin`. For the API
steps, sign in as one and keep the `token` from the answer in `TOKEN`, as the
[quickstart](../getting-started/quickstart.md#3-sign-in) shows. The search routes take a
signed-in session only, so an admin token is refused.

**1. Search for a word in the entry.**

<div class="paths">
<div data-path="console">

1. Open **Search** in the sidebar. The page opens on its **Search** tab.
2. Type `hello` in **Search content**.
3. Choose **Search**.

A heading reads `1 result for "hello"`. Each result card shows the title and its rank, the
content type and status as badges, and the slug. The console searches every status, drafts
included.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"q": "hello", "schema": "story", "highlight": true, "facets": ["tags"], "limit": 10}'
```

The answer lists the matching entries in `results`, best first:

```json
{
  "results": [
    {
      "entry_id": "11f69690-2660-4012-8a75-44e72ba0bfca",
      "schema": "story",
      "slug": "hello",
      "title": "Hello",
      "status": "published",
      "rank": 0.4007382094860077,
      "snippets": { "body": "First story. <mark>Hello</mark>", "title": "<mark>Hello</mark>" }
    }
  ],
  "total": 1,
  "limit": 10,
  "offset": 0,
  "facets": { "tags": [] },
  "query": "hello"
}
```

`rank` is how well the entry matched, higher first. `snippets` holds the matched text of each
field, with each match in `<mark>` tags. curl prints `<` and `>` as `\u003c` and `\u003e`,
which is the same JSON. `facets` counts the entries per tag, empty here because the entry
has no tags. Each hit also carries the entry's `body`, `meta`, `tags`, `tenant_id`,
`published_at`, `created_by`, `created_at` and `updated_at`.

</div>
</div>

**2. Try autocomplete with the first letters.** Autocomplete is API only. The console's
**Search** tab runs a full search.

```bash
curl "http://localhost:3001/api/admin/search/instant?q=hel&schema=story&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the published entries whose title starts with `hel`:

```json
{"results":[{"entry_id":"11f69690-2660-4012-8a75-44e72ba0bfca","title":"Hello","slug":"hello","schema":"story"}],"query":"hel","took_ms":0}
```

`took_ms` is how long the lookup took, in milliseconds.

**3. Add a synonym group, then search for it.** A synonym group makes a search for one term,
the base term, also match other words.

<div class="paths">
<div data-path="console">

1. On **Search**, open the **Synonyms** tab.
2. Choose **New synonym**. A **New synonym** drawer opens.

   ![The Synonyms tab of Search with the New synonym drawer open, showing the Term and Also matches fields with their hints and the Cancel and Create buttons.](images/search-synonyms.png)

3. Enter `hi` in **Term**.
4. Enter `hello` in **Also matches**. Separate several words with commas.
5. Choose **Create**. The group shows in the list as `hi`, an arrow, then `hello`.
6. Open the **Search** tab and search for `hi`. The `Hello` entry is found.

![A synonym group makes hi also match hello, and a search for hi then finds the Hello entry.](./media/search-synonym-hi.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/search/synonyms \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Greetings", "base_term": "hi", "synonyms": ["hello"]}'
```

The answer is `201` with the stored group. Keep its `id` to change or delete the group later:

```json
{"id":"1003c934-3ccc-41e5-96d7-733773f1cbe6","tenant_id":"default","name":"Greetings","base_term":"hi","synonyms":["hello"],"created_at":"2026-12-18T04:52:20.522935278Z","updated_at":"2026-12-18T04:52:20.522935278Z"}
```

Search for `hi`:

```bash
curl -X POST http://localhost:3001/api/admin/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"q": "hi", "schema": "story", "limit": 10}'
```

The `Hello` entry is in `results`, and `total` is `1`.

</div>
</div>

**4. Read the analytics.**

<div class="paths">
<div data-path="console">

Open the **Search** tab. The **Last 30 days** card shows **Searches**, the number of searches,
and **No results**, the share that found nothing. Below them it lists the top ten queries
with a count each. `hello` and `hi` are among them. The card can take up to 30 seconds to
count a new search.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/search/analytics \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "total_searches": 23,
  "unique_queries": 9,
  "avg_result_count": 1.391304347826087,
  "avg_duration_ms": 2.5217391304347827,
  "top_queries": [
    { "query_text": "hello", "count": 8 },
    { "query_text": "first", "count": 5 },
    { "query_text": "hi", "count": 3 }
  ],
  "zero_result_pct": 17.391304347826086
}
```

`total_searches` counts every search in the tenant over the last 30 days, so your numbers
depend on what you ran. `top_queries` lists up to 20 queries, most frequent first, and this
sample shows the first three. `zero_result_pct` is the share that found nothing, as a percentage.

</div>
</div>

The autocomplete in step 2 is not counted. Each full search is, from the console, the API or
your public site.

![The Search tab with three results for catalog: Winter catalog, Spring catalog as a draft, and Customer stories, each with its content type, status, slug and rank. Beside them, the Last 30 days card shows 5 searches, 40.0% with no results and the top queries.](images/search.png)

[Search and organization](../guides/user/search-and-organization.md) walks through searching
from the console step by step.

## Search as an admin

`POST /api/admin/search` takes these fields. `GET /api/admin/search` takes the same ones as
query parameters, with `tags` and `facets` comma-separated and `highlight=true`.

| Field | Meaning | Default |
|---|---|---|
| `q` | The search text, at most 1024 characters | none |
| `schema` | Limit to one content type | all |
| `status` | Limit to `draft`, `published` or another status | all |
| `tags` | Entries with any of these tags | none |
| `published_after`, `published_before` | RFC 3339 times | none |
| `facets` | Any of `schema`, `status` and `tags`, to count the matches by | none |
| `highlight` | Return `snippets` with matches marked | `false` |
| `limit`, `offset` | Paging. `limit` is at most 200 | `20`, `0` |

At least one of `q`, `schema`, `status` or `tags` is required.

Facet counts follow `q` alone, not the other filters, and are kept for 30 seconds. They are
left out when nothing matched.

A search answers only from the content types your
[access rules](access-rules.md) let you read. A field the rules hide from you is left out of
each hit, and text never matches a type whose rules hide a field.

`GET /api/admin/search/instant` takes `q`, an optional `schema` and `limit`, which is 10 by
default and at most 50. With no `q` it answers an empty `results` list.

## Let anyone search your site

List the content types anyone may search. A public search matches the published entries of
those types only. By default it matches every field except the fields the content type marks
private, which it never matches, quotes or indexes. Its snippets can quote any other field,
so list a type only when its other fields may be public, or narrow it with a
[rule](#limit-what-a-public-search-matches).

<div class="paths">
<div data-path="console">

1. On **Search**, open the **Settings** tab.
2. In the **Public search** card, choose content types in **Searchable by anyone**. Each one
   shows as a chip.
3. Choose **Save**. A **Saved.** notice shows.

Under the list, **Example GET request** shows the public route for the first type you chose,
such as `/api/v1/search/story?q=kettle`. **Copy the request** copies it.

![The Settings tab of Search with three cards: Public search with landing_page chosen under Searchable by anyone and an Example GET request below it, Ranking weights with Title 1, Body 0.4 and Tags 0.2, and Index with a Rebuild index button.](images/search-settings.png)

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/search/public-schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schemas": ["story"]}'
```

The answer repeats the list, sorted:

```json
{"schemas":["story"]}
```

The list replaces the one stored before. Send an empty list to make search admin only again.
`GET` on the same path answers the list and each type's rule.

</div>
</div>

Your site then calls the public route with no credential, on the tenant's own host. On an
install with one tenant that is the Content API's address:

```bash
curl "http://localhost:3002/api/v1/search/story?q=hello&limit=10"
```

```json
{
  "hits": [
    {
      "id": "11f69690-2660-4012-8a75-44e72ba0bfca",
      "schema": "story",
      "slug": "hello",
      "title": "Hello",
      "published_at": "2026-12-18T04:48:38.39129Z",
      "snippets": { "body": "First story. <mark>Hello</mark>", "title": "<mark>Hello</mark>" }
    }
  ],
  "total": 1,
  "limit": 10,
  "offset": 0,
  "query": "hello",
  "took_ms": 1
}
```

- Public search returns published entries only, and only the fields a result needs: no body
  and no author. A hit carries `tags` when the entry has any. Snippets are always on.
- A snippet, here and in the admin search, is HTML. Its text is escaped and each match is
  wrapped in `<mark>` tags, so it is safe to render as HTML. Every other field in a hit is
  plain text. A `body` snippet holds the body's text without its markup, such as
  `First story. <mark>Hello</mark>`.
- `q` is required and at most 256 characters. `tags` filters by up to 10 comma-separated
  tags, and any beyond 10 are dropped.
- `limit` is 10 by default and at most 50, and `offset` is at most 1000.
- A content type that is not public answers `404`, the same as one that does not exist.
- Browsers and caches in front of your site may keep a result for 30 seconds. A
  [response cache rule](caching.md) can keep it on the instance as well. A search answered
  from that cache is not counted in the analytics, and it does not see a rule change until
  the cached copy expires.

## Limit what a public search matches

Each public content type has a rule, set with the API only. Console v0.35.0 shows no rule
settings. A rule has one of three sources:

| `source` | What a public search of the type matches |
|---|---|
| `all` | Every field the content type does not mark private. A newly listed type starts here. |
| `search` | The title, the tags and the body fields you list in `fields`. `condition` can also keep only the entries whose fields hold given values. |
| `permissions` | What your [access rules](access-rules.md) let a visitor who is not signed in read. A type those rules do not let them read answers `404`. |

This rule lets a public search of `story` match the title and `body` only, and only in
entries whose `title` is `Hello`:

```bash
curl -X PUT http://localhost:3001/api/admin/search/public-schemas/story/rule \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"source": "search", "fields": ["body"], "condition": {"title": ["Hello"]}}'
```

```json
{"source":"search","fields":["body"],"condition":{"title":["Hello"]},"effective":{"answers":true,"restricted":true,"fields":["body"],"condition":{"title":["Hello"]}}}
```

`effective` is the rule a public search applies now. `answers` is `false` when the type
answers `404`, and `restricted` is `false` when the search matches every public field.

- `fields` names body fields of the content type, at most 200.
- `condition` maps a field to the values it must hold, at most 8 fields of 20 values each,
  each value at most 255 characters. It can name text and boolean fields only. A field with
  an empty list of values admits no entry.
- A field the content type marks private is left out, whatever the rule says.
- The type must be listed first. A rule for an unlisted type answers `404`.
- On the database backend a change applies at once. On Elasticsearch and Meilisearch the
  type answers no hits until its documents are written again, which starts on its own. A
  search engine that cannot apply rules refuses a restriction.

## Match other words with synonyms

<div class="paths">
<div data-path="console">

1. On **Search**, open the **Synonyms** tab.
2. Choose **New synonym**.
3. Enter `laptop` in **Term** and `notebook, ultrabook` in **Also matches**.
4. Choose **Create**.

The console names the group after its term. To remove a group, choose the delete button on
its row. A dialog asks **Delete the synonyms of laptop?**, and **Delete** removes the group.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/search/synonyms \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Computers", "base_term": "laptop", "synonyms": ["notebook", "ultrabook"]}'
```

`PUT` and `DELETE` on `/api/admin/search/synonyms/{id}` change or remove a group, where `id`
is the group's `id` from this answer. `GET /api/admin/search/synonyms` lists the groups.

</div>
</div>

A search whose whole text is the base term also matches its synonyms. It works one way: a
search for `notebook` does not match `laptop`. A search uses the text and the first 7
synonyms of the group. A second group with the same base term answers `409`.

The text is looked up as typed, then in lower case. So `Laptop` finds a group stored as
`laptop`, but `laptop` does not find one stored as `Laptop`. Store base terms in lower case.
Synonyms apply on the database backend and on Elasticsearch. On Meilisearch, set synonyms in
the index settings.

## Weigh title, body and tags

A weight says how much a match in a field counts toward the rank.

<div class="paths">
<div data-path="console">

1. On **Search**, open the **Settings** tab.
2. In the **Ranking weights** card, set **Title**, **Body** and **Tags**, each from 0 to 10.
3. Choose **Save**. A **Saved.** notice shows.

The card sets the weights for every content type that has no weights of its own.

</div>
<div data-path="api">

Name a content type in `schema_name`, or `*` for every content type with no weights of its
own:

```bash
curl -X PUT http://localhost:3001/api/admin/search/ranking \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema_name": "story", "title_weight": 1.0, "body_weight": 0.3, "tag_weight": 0.5}'
```

The answer is the stored weights, with an `id` that `DELETE /api/admin/search/ranking/{id}`
takes to remove them:

```json
{"id":"52f8a799-998d-42b0-a5c4-6b2afd8aab41","tenant_id":"default","schema_name":"story","title_weight":1,"body_weight":0.3,"tag_weight":0.5,"boost_rules":[],"created_at":"2026-12-18T04:52:20.576088Z","updated_at":"2026-12-18T04:52:20.576088006Z"}
```

</div>
</div>

Weights for one content type are API only. Console v0.35.0 sets the `*` row.

A search uses the weights saved for its content type, then the ones saved under `*`, then
the defaults: title 1.0, body 0.4, tags 0.2. A negative weight counts as 0, and all three at
0 count as the defaults. `GET /api/admin/search/ranking?schema=story` answers the weights
saved under that exact name. When none are, it answers the defaults, even if a `*` row
exists.

| Backend | How weights apply |
|---|---|
| PostgreSQL | Title, body and tags are weighted separately. |
| MySQL and SQL Server | A title match adds the title weight and a body match the body weight. Tags are not searched, so `tag_weight` has no effect. |
| Elasticsearch | Field boosts on title, body and tags. |
| Meilisearch | Not applied. Meilisearch uses its own ranking rules. |

`boost_rules` are saved and returned, but no backend applies them.

## See what readers search for

The **Last 30 days** card on the **Search** tab shows the searches, the share that found
nothing and the top ten queries.

`GET /api/admin/search/analytics` answers more:

- `total_searches` and `unique_queries`
- `avg_result_count` and `avg_duration_ms`
- `top_queries`, the 20 most frequent
- `zero_result_pct`, the share that found nothing

By default it covers the last month, and `?since=` with an RFC 3339 time sets the start.

Every full search with a `q` is recorded, filtered or not, public or admin. A search with no
`q` is a listing and is not recorded.

A search answers without waiting for its record, which is written in the background. A search
made while the database cannot keep up is left out of the analytics rather than slowed down.
The summary can lag a search by up to 30 seconds.

Reporting searches and clicks yourself is API only. Both routes answer `202`:

- `POST /api/admin/search/analytics/log` records a search your front end ran. It takes
  `query_text` (required), `result_count`, `duration_ms` and `session_id`.
- `POST /api/admin/search/analytics/click` records a result the reader clicked. It takes
  `entry_id` (required), `query_text` and `session_id`.

A click is kept only when it matches a logged search with the same `query_text` and
`session_id`. The summary does not count clicks.

The instance keeps every recorded search until you set a retention period. Set
`SEARCH_ANALYTICS_RETENTION_DAYS` to the number of days to keep, and older
searches are deleted at start and every hour after, for every tenant. A click
goes with the search it belongs to. Unset, `0`, a negative value or a value that
is not a number keeps every search.

## Use Elasticsearch or Meilisearch

1. Set `SEARCH_PROVIDER` and the settings for that backend from [Settings](#settings).
2. Restart the engine.
3. Rebuild the index once, as below. A rebuild needs `super_admin`.

The instance refuses to call a private, loopback or link-local address unless you list it.
A search engine on your own network or on the same machine needs its network in
`SEARCH_ALLOWED_PRIVATE_NETWORKS`, such as `10.0.0.0/8` or `127.0.0.1`. The list opens that
network to search and to nothing else.

<div class="paths">
<div data-path="console">

1. On **Search**, open the **Settings** tab. The **Index** card shows only to a
   `super_admin`.
2. Choose **Rebuild index**. It runs at once, with no confirmation.

When it ends, a notice in the card shows what was indexed.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/search/reindex \
  -H "Authorization: Bearer $TOKEN"
```

</div>
</div>

The answer reports what was indexed, such as
`"message": "elasticsearch: 1840 indexed, 0 skipped, 0 errors"`. After that, creates,
updates and deletes reach the external index within about five seconds. A person's
[erasure](../trust/data-protection.md#right-to-erasure) reaches it too. The document of an
erased comment or form submission is removed, or indexed again as its row now reads.

On the database backend a rebuild is rarely needed. On PostgreSQL it answers:

```json
{"indexed":28,"skipped":0,"errors":0,"message":"rebuilt: 28 indexed, 0 skipped, 0 errors"}
```

## Settings

| Variable | What it does | Default |
|---|---|---|
| `SEARCH_PROVIDER` | `native`, `elasticsearch` or `meilisearch`. | `native` |
| `SEARCH_ES_URLS` | Elasticsearch node URLs, comma-separated. | `http://localhost:9200` |
| `SEARCH_ES_INDEX_PREFIX` | Prefix for Elasticsearch index names. | `lyeve` |
| `SEARCH_ES_API_KEY` | Elasticsearch API key. | unset |
| `SEARCH_ES_USERNAME`, `SEARCH_ES_PASSWORD` | Elasticsearch basic auth. | unset |
| `SEARCH_MEILI_URL` | Meilisearch URL. | `http://localhost:7700` |
| `SEARCH_MEILI_INDEX_PREFIX` | Prefix for Meilisearch index names. | `lyeve` |
| `SEARCH_MEILI_API_KEY` | Meilisearch API key. | unset |
| `SEARCH_REINDEX_BATCH_SIZE` | Changes sent to the external index per batch. | `200` |
| `SEARCH_ANALYTICS_RETENTION_DAYS` | Days of recorded searches to keep. Older ones are deleted at start and then every hour. Zero, a negative number or a value that is not a number keeps every record. See [See what readers search for](#see-what-readers-search-for). | keep every search |
| `SEARCH_ALLOWED_PRIVATE_NETWORKS` | Private, loopback or link-local networks the search engine may be reached on, as CIDRs or addresses, comma-separated. | unset |

Search needs a license with `search`. If you set `LYEVE_PLUGINS` to choose which features
start, include `search` in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The admin routes take a signed-in session. An admin token is refused with `403`.

<details>
<summary>Search routes</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/v1/search/{schema}` | public | Search a public content type. |
| `POST`, `GET` | `/api/admin/search` | `admin` | Full-text search. |
| `GET` | `/api/admin/search/instant` | `admin` | Autocomplete. |
| `GET`, `PUT` | `/api/admin/search/public-schemas` | `admin` | Read or set the public content types. |
| `PUT` | `/api/admin/search/public-schemas/{schema}/rule` | `admin` | Set a public content type's rule. |
| `GET`, `POST` | `/api/admin/search/synonyms` | `admin` | List or add synonym groups. |
| `PUT`, `DELETE` | `/api/admin/search/synonyms/{id}` | `admin` | Change or remove a synonym group. |
| `GET`, `PUT` | `/api/admin/search/ranking` | `admin` | Read or set ranking weights. |
| `DELETE` | `/api/admin/search/ranking/{id}` | `admin` | Remove saved weights. |
| `POST` | `/api/admin/search/analytics/log` | `admin` | Report a search. |
| `POST` | `/api/admin/search/analytics/click` | `admin` | Report a click. |
| `GET` | `/api/admin/search/analytics` | `admin` | Analytics summary. |
| `POST` | `/api/admin/search/reindex` | `super_admin` | Rebuild the index. |

</details>

## Errors

Without a license that carries `search`, the routes answer `404`. A license that lapses while
the instance runs makes them answer `402` `payment_required`.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `at least one search criterion is required (q, schema, status, or tags)` | `POST` with no `q`, `schema`, `status` or `tags`. `GET` answers `at least one search criterion is required`. |
| `400` | `q is required` | A public search had no text. |
| `400` | `q is too long or contains invalid characters` | A public search over 256 characters. |
| `400` | `limit must be a positive number`, `offset must be zero or more` | Bad paging on a public search. |
| `400` | `base_term is required`, `at least one synonym is required`, `invalid synonym ID` | A synonym request is incomplete. |
| `400` | `schema_name is required` | Ranking weights named no content type. |
| `400` | `entry_id is required`, `query_text is required` | An analytics report is incomplete. |
| `400` | `validation failed on field "source": failed on 'required'` | A rule named no `source`. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `403` | `reindex requires super_admin role` | A reindex by someone else. |
| `403` | `This route needs a signed-in session.` | An admin token called a search route. |
| `404` | `not found` | The content type is not public, or a rule named a type that is not listed. |
| `404` | `synonym not found`, `ranking config not found` | Unknown id. |
| `409` | `failed to create synonym` | A group with that base term exists. |
| `409` | `a full reindex is already running` | A rebuild on an external engine is still running. |
| `409` | `a full reindex is running, so the public list cannot change until it ends` | The public list changed during a rebuild. |
| `409` | `a type being removed is waiting for its search index to be repaired, so try again shortly` | On an external engine, the list dropped a type whose index is being repaired. |
| `422` | `"<name>" is not a content type name` | A public content type name is not valid. |
| `422` | `source must be all, search or permissions` | A rule named another source. |
| `422` | `"<name>" is not a field of this content type` | A rule named a field the type does not have. |
| `422` | `a condition may name text and boolean fields only, and "<name>" is neither` | A rule's condition named another field type. |
| `422` | `a rule may list at most 200 fields`, `a condition may name at most 8 fields`, `a condition field may hold at most 20 values`, `a condition value may be at most 255 characters` | A rule is over a limit. |
| `422` | `access rules for anyone not signed in are not available on this engine` | A `permissions` rule on an install without access rules. |
| `422` | `restricting public search needs a search provider that applies public rules` | A `search` or `permissions` rule on a search engine that cannot apply it. |

</details>

## Related

- [Search and organization](../guides/user/search-and-organization.md): finding entries in
  the console.
- [Content lifecycle](content-lifecycle.md): statuses and the entries search reads.
- [Access rules](access-rules.md): who may read which content types and fields.
- [Localization](localization.md): translated entries.
