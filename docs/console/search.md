---
title: Search screens
description: Every control on the console's Search, Synonyms and Settings tabs, what each one does and which role can use it.
sidebar:
  order: 12
covers:
  console: ["/admin/search", "/admin/search/synonyms", "/admin/search/settings"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `search` feature. See [pricing](https://lyeve.com/pricing/).

The **Search** screens find entries by their words and set up how search
behaves. **Search** sits in the sidebar below **Media library**. It has three
tabs: **Search**, **Synonyms** and **Settings**. Running a query is daily
work. The other two tabs are setup.

| Screen | Super admin | Admin | Editor, viewer or a custom role |
|---|---|---|---|
| **Search** tab | Every control | Every control | No. The **Last 30 days** card and every search read that your role cannot open them. |
| **Synonyms** tab | Every control | Every control | No. It reads **Your role cannot open synonyms.** |
| **Settings** tab | Every control | Every card except **Index** | No. Each card reads that your role cannot open it. |

Only an admin and a super admin see **Search** in the sidebar. Without the
`search` feature in the license, the Search screens read **Not included in
your license.**

## Search

**Search** > **Search**. An admin or a super admin can open it.

![The Search tab: a search for lisbon lists two results with their rank, content type and status, and the Last 30 days card shows Searches, No results and the top queries.](images/console-search-results.png)

Type words in **Search content** and press **Search**. The search covers
entries of every status in the tenant you are signed in to. The address
carries the query as `?q=`, so you can reload or share a result page.

Before a search, the screen reads **Search the content library**. A search
that finds nothing reads **No results for** and the query. Otherwise a
heading counts the matches, such as **2 results for "lisbon"**.

Each result card shows:

- The entry's title. An entry with no title shows its slug.
- **rank** and a score to three decimals. A higher score is a better match.
  The best match comes first.
- Two badges: the content type's name, such as `trip_stop`, and the entry's
  status, such as **published**.
- The slug, after a slash.
- The entry's tags, one badge each, when it has tags.

The cards show no marked snippets. To get them, search through the API with
`highlight=true`. See [Search as an admin](../features/search.md#search-as-an-admin).

The **Last 30 days** card shows three things:

- **Searches** counts the searches in the last 30 days.
- **No results** is the share of them that found nothing.
- Below them are the top ten queries, each with how often it was run.

| Control | What it does | Who can use it |
|---|---|---|
| **Search** / **Synonyms** / **Settings** | Switches between the three tabs. | Admin, super admin |
| **Search content** | The words to search for. The cross clears them. | Admin, super admin |
| **Search** | Runs the search and lists the matches, 20 per page. | Admin, super admin |
| Pager | Moves through the pages of results. It reads the range shown, such as **1 to 2 of 2**. | Admin, super admin |

To read the numbers behind the card, see
[See what readers search for](../features/search.md#see-what-readers-search-for).

## Synonyms

**Search** > **Synonyms**. An admin or a super admin can open it.

![The Synonyms tab: two groups, ferry to boat and crossing, and railway to train and rail, each with a delete button.](images/console-search-synonyms.png)

A synonym group makes a search for one term also match other terms. Each row
shows the term, an arrow and the terms it also matches. With no group, the
screen reads **No synonym groups yet**.

The tab lists up to 500 groups. When the tenant holds more, a line reads
**Showing the first** and the counts, and the rest are reached through the
API. A group cannot be changed here. To change one, delete it and create it
again, or use the API.

| Control | What it does | Who can use it |
|---|---|---|
| **New synonym** | Opens the **New synonym** drawer. It shows in the header and on the empty screen. | Admin, super admin |
| **Delete the synonyms of** a term (trash icon) | Asks **Delete the synonyms of ferry?**, with the term in place of ferry. Searches for the term then match only the term itself. | Admin, super admin |
| **Delete** (in the dialog) | Deletes the group. **Cancel** keeps it. | Admin, super admin |

### The New synonym drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Term** | The term a search must equal. Required. | Admin, super admin |
| **Also matches** | The other terms, separated by commas. Required. A term typed twice is kept once. | Admin, super admin |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |
| **Create** | Saves the group, named after its term, and closes the drawer. A term that already has a group is refused, and the drawer reads **failed to create synonym**. | Admin, super admin |

To walk this task and learn how a group matches, see
[Match other words with synonyms](../features/search.md#match-other-words-with-synonyms).

## Settings

**Search** > **Settings**. An admin or a super admin can open it. Only a
super admin sees the **Index** card.

![The Settings tab as a super admin: the Public search card with trip chosen and its Example GET request, the Ranking weights card and the Index card with Rebuild index.](images/console-search-settings.png)

### Public search

This card chooses the content types anyone may search on your site, with no
credential. A public search covers only published entries. It answers on
your site's own host. With no content type built yet, the card reads **No
content types yet**.

| Control | What it does | Who can use it |
|---|---|---|
| **Go to the schema builder** | Shows only when no content type exists. It opens the [Schema builder](schema-builder.md). | Admin, super admin |
| **Searchable by anyone** | Picks the content types open to public search. Type to filter the list. Choose only types whose fields can all be public, because a query matches every field. | Admin, super admin |
| **Example GET request** | Shows the public search address for the first type you chose, such as `/api/v1/search/trip?q=kettle`. | Admin, super admin |
| **Copy the request** | Copies that address. | Admin, super admin |
| **Save** | Saves the list as shown, and a **Saved.** notice appears. A type you removed stops answering public searches. | Admin, super admin |

Narrowing which fields and entries a public search matches is API only. See
[Let anyone search your site](../features/search.md#let-anyone-search-your-site)
and [Limit what a public search matches](../features/search.md#limit-what-a-public-search-matches).

### Ranking weights

A weight says how much a match in a field counts toward the rank. These
weights apply to every content type that has no weights of its own. With
none saved, they read 1 for title, 0.4 for body and 0.2 for tags.

| Control | What it does | Who can use it |
|---|---|---|
| **Title** | The weight of a title match, from 0 to 10 in steps of 0.1. The minus and plus buttons step it. | Admin, super admin |
| **Body** | The weight of a body match, from 0 to 10. | Admin, super admin |
| **Tags** | The weight of a tag match, from 0 to 10. | Admin, super admin |
| **Save** | Saves the three weights, and a **Saved.** notice appears. A weight above 10 is refused before it is sent. | Admin, super admin |

After a save, the three fields show empty until you reload the page. The
weights are saved.

Weights for one content type are API only. See
[Weigh title, body and tags](../features/search.md#weigh-title-body-and-tags).

### Index

Entries are indexed when they are saved. A rebuild is needed only after data
changed outside the engine, or after you move search to another backend.

| Control | What it does | Who can use it |
|---|---|---|
| **Rebuild index** | Rebuilds the index from every entry at once, with no confirmation. It can take a while. A notice reports the count, such as **rebuilt: 10046 indexed, 0 skipped, 0 errors**. | Super admin |

To move search to another backend, see
[Use Elasticsearch or Meilisearch](../features/search.md#use-elasticsearch-or-meilisearch).
