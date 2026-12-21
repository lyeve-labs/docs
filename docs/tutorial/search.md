---
title: "7. Search"
description: "Search the travel guide from LyEve Console, see what readers search for, make one word match another, weigh title matches, and let visitors search trips with no credential."
sidebar:
  order: 7
covers:
  console:
    - "/admin/search"
    - "/admin/search/synonyms"
    - "/admin/search/settings"
  api:
    - "GET /api/admin/search"
    - "GET /api/admin/search/analytics"
    - "POST /api/admin/search/synonyms"
    - "GET /api/admin/search/synonyms"
    - "DELETE /api/admin/search/synonyms/{id}"
    - "GET /api/admin/search/public-schemas"
    - "PUT /api/admin/search/public-schemas"
    - "PUT /api/admin/search/ranking"
    - "POST /api/admin/search/reindex"
    - "GET /api/v1/search/{schema}"
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Requires** a license with the `search` feature.

In this lesson you search the trips and stops you wrote. You teach search that two words mean
the same, and you open trip search to the visitors of your site. You need the entries from
[lesson 4](write-and-publish.md), and the session token from lesson 1's sign-in in `TOKEN` for
the API steps.

**Search** in the sidebar has three tabs: **Search**, **Synonyms** and **Settings**. An admin or
a super admin sees it. Without the license, each part of these tabs says **Not included in your
license**, and the public search route answers `402`.

![Search with a license: a query for Lisbon lists the trip and the stop with their rank.](./media/search-licensed.mp4)

## Search the content

Entries are indexed when they are saved, so the trips and stops are already searchable.

<div class="paths">
<div data-path="console">

1. Open **Search** in the sidebar. Before you search, the tab says **Search the content
   library**.
2. Type `lisbon` in **Search content** and choose **Search**.
3. The heading says **2 results for "lisbon"**. Each result shows its title, its content type,
   its status, its slug and its rank. The stop named Lisbon ranks first, and the trip that names
   Lisbon in its summary second.

The address keeps the query (`/admin/search?q=lisbon`), so you can reload or share the results.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/search?q=lisbon&limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `results`, each with its `schema`, `slug`, `title`, `status` and `rank`. It
also holds `total`, the number of matches in all, here `2`. Without `limit`, a page holds 20
results.

</div>
</div>

![The Search tab with 2 results for lisbon: the Lisbon stop and the Portugal by train trip, with the Last 30 days card beside them.](./images/search-results.png)

A search that finds nothing says **No results for "zeppelin".** and suggests a broader term or
another spelling.

## See what readers search for

Every search that holds words is counted, from the console, the API and your site alike.

<div class="paths">
<div data-path="console">

The **Last 30 days** card beside the results shows **Searches**, the number of searches, and
**No results**, the share of them that found nothing. Below them it lists up to ten of the most
searched terms, each with its count. A term people look for and never find is a page you have
not written yet.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/search/analytics \
  -H "Authorization: Bearer $TOKEN"
```

The answer covers the last 30 days. It holds `total_searches`, `zero_result_pct` and
`top_queries`, each with its `query_text` and `count`.

</div>
</div>

## Make one word match another

A visitor who searches `railway` should find the trip that says `train`. A synonym group makes
a search for exactly its term also match the other terms in the group. It works one way: a
search for `train` does not match `railway`.

<div class="paths">
<div data-path="console">

1. Open the **Synonyms** tab and choose **New synonym**.
2. Enter `railway` in **Term** and `train, rail` in **Also matches**. Separate the terms with
   commas.
3. Choose **Create**. The panel closes, and the list shows **railway** with **train, rail**
   beside it.
4. Open the **Search** tab and search for `railway`. The heading says **2 results for
   "railway"**: the trip **Portugal by train** and the stop **Sintra**, whose notes say train.

To remove a group, choose the trash button on its row, then **Delete**. Searches for its term
then match only the term itself.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/search/synonyms \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "railway", "base_term": "railway", "synonyms": ["train", "rail"]}'
```

The answer is `201` with the group and its `id`. `GET /api/admin/search/synonyms` lists the
groups, and `DELETE /api/admin/search/synonyms/{id}` removes one with `204`.

</div>
</div>

![The Synonyms tab with one group: railway matches train and rail.](./images/search-synonyms.png)

![A search for railway finds the trip Portugal by train and the stop Sintra.](./images/search-railway.png)

![New synonym opens a panel, railway is entered with train and rail as matches, and Create adds the group to the list.](./media/search-synonym.mp4)

## Let visitors search trips

The **Settings** tab decides what anyone may search on your site, with no credential. It also
sets how results rank.

| Part | What it does |
|---|---|
| **Searchable by anyone** | The content types a visitor may search, by their machine names |
| **Example GET request** | A request your site can send, ready to copy |
| **Ranking weights** | How much a match in **Title**, **Body** and **Tags** counts, for every content type without its own |
| **Rebuild index** | Indexes every entry again, which you need only after data changed outside the engine |

A visitor sees the title, slug, tags and a snippet of each published entry. A query matches
every field, and the snippet can quote any of them. So choose only a content type whose fields
can all be public.

<div class="paths">
<div data-path="console">

1. Open the **Settings** tab.
2. Under **Public search**, pick `trip` in **Searchable by anyone** and choose **Save**. The card
   says **Saved.**
3. **Example GET request** shows `/api/v1/search/trip?q=kettle`. Choose **Copy the request** to
   copy it, and put your own words after `q=`.
4. Under **Ranking weights**, the defaults are `1` for **Title**, `0.4` for **Body** and `0.2`
   for **Tags**. Set **Title** to `2` so a match in a trip's title counts even more, and choose
   **Save**. The card says **Saved.** Each weight runs from 0 to 10.

Only a super admin sees the **Index** card. **Rebuild index** says how many entries it indexed,
for example **rebuilt: 10 indexed, 0 skipped, 0 errors**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/search/public-schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schemas": ["trip"]}'

curl -X PUT http://localhost:3001/api/admin/search/ranking \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema_name": "*", "title_weight": 2, "body_weight": 0.4, "tag_weight": 0.2}'
```

The first answer repeats the list, `{"schemas":["trip"]}`. The second answers the saved
weights. `"schema_name": "*"` sets the weights for every content type without its own. Only
the API sets weights for one type, with its name in `schema_name`.

`POST /api/admin/search/reindex` rebuilds the index. It takes a super admin's token and answers
how many entries it indexed.

</div>
</div>

![The Settings tab with trip picked for public search, its example request shown, and Title set to 2 under Ranking weights.](./images/search-settings.png)

![Trip is made searchable by anyone and saved, the example request is copied, and the title weight is raised above the body weight.](./media/search-settings.mp4)

Now try it as a visitor. The request takes no credential:

```bash
curl "http://localhost:3002/api/v1/search/trip?q=porto&limit=10"
```

The answer holds `hits`, here the trip `portugal-by-train` with its title and a snippet that
marks `<mark>Porto</mark>` in its summary. It also holds `total`, here `1`. A synonym works here
too, so `q=railway` finds the same trip.

A visitor sees published trips only. A content type you did not pick answers `404`, as a type
that does not exist does. A request with no `q` answers `400` with `q is required`.

[Search](../features/search.md) covers instant search, facets, Elasticsearch and Meilisearch,
and the limits on public search.

## Next

- [8. Languages and activity](languages-and-activity.md): translate a trip and see who changed
  what.
- [Search](../features/search.md): every search route and setting.
- [Search and organization for editors](../guides/user/search-and-organization.md): finding
  content day to day.
