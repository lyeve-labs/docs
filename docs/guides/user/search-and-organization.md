---
title: Search and organization
description: "Find entries in LyEve Console by browsing content types and paging their lists. Where search is licensed, use full-text search, synonyms and ranking."
sidebar:
  order: 6
---

There are two ways to find content in LyEve Console. Browsing works on every install:
narrow the list of content types, open one, and page through its entries. Full-text search
finds entries by the words in them, and needs a license with the [Search](../../features/search.md)
feature. This page covers both in the console. You need the `admin` or `super_admin` role.

To filter and page entries from your own code, see
[Content lifecycle](../../features/content-lifecycle.md#find-and-read-entries) for the Admin
API and [the data model](../../concepts/data-model.md#entries) for the Content API.

## Browse content types

> **Included free** on every install.

Open **Content**. The page lists every content type in your tenant.

![The Content page: every content type with its rows, fields, relations and last change, a search box and filter chips.](images/collections.png)

- **Find a content type.** Type part of its name in **Search by name or machine name** and
  choose **Search**.
- **Narrow the list.** The chips above the table show **All**, **With rows**, **Empty**,
  **Draft and publish**, **Localized** or **Soft delete** content types.
- **Sort.** Choose the **Content type**, **Rows**, **Fields** or **Last change** column header
  to sort by it.

## Page through entries

Open a content type to see its entries, the most recently changed first.

- The **Entry** column shows each entry's name with the start of its id. A content type with
  draft and publish also has a **Status** column.
- The pager under the table moves between pages and shows the total.
- The **Content type** box at the top jumps to another content type without going back.

Narrow and order the list from the controls above it:

- **Search entries.** Type in the search box. The list keeps the entries whose title, slug or
  text fields contain your words, in any case.
- **Status.** On a content type with draft and publish, choose **All**, **Draft**,
  **Published** or **Archived**.
- **Add filter.** Pick a **Field**, a **Condition** such as **is**, **contains**, **is any
  of**, **is after** or **is empty**, and a **Value**. The list updates as soon as the row is
  complete. A relation field also offers the fields of the content type it points to, such as
  `author.name`. With two or more filters, **Show entries that match** chooses **All filters**
  or **Any filter**. **Clear filters** removes them.
- **Sort.** Choose a column header to sort by it, and choose it again to reverse the order.
  The list starts with the most recently updated entry.
- **Columns.** Choose which fields show as columns.

The address of the page holds the whole view, so a link you share opens the same list. The
console also remembers the last view of each content type in your browser, and **Reset view**
goes back to the plain list. Search, filters and sort skip the fields your role may not read.

## Search by words

> **Requires** a license with the `search` feature. See [pricing](https://lyeve.com/pricing/).

Open **Search**, type in **Search content** and choose **Search**. Search looks in every
entry's title, body and tags, in every content type and every status.

Each result shows the entry's title, its content type and status, its slug and its tags, with
the matching words marked. A `rank` number shows how well it matched: higher is better, and a
match in the title counts more than one in the body. The page shows the best 20 matches. If
nothing matches, it says **No results for** and your words.

Without the license, **Search** is not in the sidebar.

## Make search understand your words

The **Search** page holds the settings that shape every search in your tenant.

- **Synonyms.** Choose **New synonym**, enter a **Term** and what it **Also matches**, and
  choose **Create**. A search for exactly the term then finds the other words too, but not the
  other way round. Enter terms in lower case.
- **Ranking weights.** Set how much a match in the **Title**, the **Body** and the **Tags**
  counts, from 0 to 10, and choose **Save**. These apply to every content type that has no
  weights of its own.
- **Public search.** Under **Searchable by anyone**, check each content type your site may search
  without signing in, and choose **Save**. Your site's developer then calls the public search
  route described on [Search](../../features/search.md#let-anyone-search-your-site). A public
  search matches every field of a listed content type except the fields marked private, and its
  snippets can quote any field it matches, so list only content types whose other fields may all
  be public.

**Last 30 days** shows how many searches ran and how many found nothing. A `super_admin` also
sees **Rebuild index**, which is needed once after your operator moves search to
Elasticsearch or Meilisearch.

## Where to go next

- [Search](../../features/search.md): the API, analytics and the search backends.
- [Creating and editing content](content-editing.md): open and edit what you find.
- [Drafts and publishing](drafts-and-publishing.md): what each status means.
