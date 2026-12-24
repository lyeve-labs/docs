---
title: Search and organization
description: "Find entries in LyEve Console by browsing content types and paging their lists. Where search is licensed, use full-text search, synonyms and ranking."
sidebar:
  order: 6
covers:
  console: ["/admin/content", "/admin/search"]
verified:
  engine: v0.69.2
  console: v0.35.1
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

A content type is a kind of entry you defined, such as a blog post or a product.

1. Choose **Content** in the sidebar. The page lists every content type in your tenant, 50 to a
   page.

![The Content page: every content type with its rows, fields, relations and last change, a search box and filter chips.](images/collections.png)

2. To find one content type, type part of its name in **Search by name or machine name**. The
   list narrows as you type. The machine name is the lower-case name under each display name,
   such as `post`.
3. To narrow the list, choose a chip above the table: **All**, **With rows**, **Empty**,
   **Draft and publish**, **Localized** or **Soft delete**. **With rows** keeps the content
   types that hold entries, and **Empty** keeps the ones that hold none. The last three keep the
   content types built with that option.
4. To sort, choose the **Content type**, **Rows**, **Fields** or **Last change** column header.
5. Choose a content type's name to open its entries.

## Page through entries

The entry list opens with the most recently updated entry first, 100 to a page.

- The **Entry** column shows each entry's title with the first eight characters of its id.
- A content type with draft and publish also has a **Status** column.
- The pager under the table moves between pages and shows the total, such as `1 to 14 of 14`.
- The **Content type** box at the top opens another content type without going back.

To narrow and order the list:

1. To search, type in **Search entries**. The list keeps the entries whose title, slug or text
   fields contain your words, in any case.
2. On a content type with draft and publish, choose **All**, **Draft**, **Published** or
   **Archived** to show one status.
3. To filter by a field, choose **Add filter**. Pick a **Field**, then a **Condition** such as
   **is**, **contains**, **is any of**, **is after** or **is empty**, then a **Value**. The
   list updates as soon as the row is complete.
4. To filter by a related entry, pick a field of the content type a relation points to. It shows
   as the relation and the field, such as **Author, Name**.
5. With two or more filters, set **Show entries that match** to **All filters** or **Any
   filter**. **Clear filters** removes every filter.
6. To sort, choose a column header. Choose it again to reverse the order.
7. To pick the columns, choose fields in **Columns**.

The page address holds the whole view, so a link you share opens the same list. Your browser
also remembers the last view of each content type. **Reset view** appears once you change the
view, and goes back to the plain list. A field your role may not read is never a column, a
filter or a sort.

## Search by words

> **Requires** a license with the `search` feature. See [pricing](https://lyeve.com/pricing/).

1. Choose **Search** in the sidebar. The page opens on its **Search** tab.
2. Type your words in **Search content** and choose **Search**.

![The Search page: the Search, Synonyms and Settings tabs, results for post with their rank, content type and status, and the Last 30 days panel.](images/search-results.png)

Search looks in every entry's title and body, in every content type you may read and every
status. On PostgreSQL it also matches the entry's tags. MySQL and SQL Server match the title and
the body only.

The heading over the results counts them, such as `5 results for "post"`. Each result shows:

- the entry's title and a `rank` number, such as `rank 0.401`
- its content type, its status and its slug
- the text around each match, with the matching words marked
- its tags, when it has any

A higher rank is a better match. With the default weights, a match in the title counts more
than one in the body. The page shows 20 results at a time, and the pager under them moves to the
next 20. When nothing matches, the page says **No results for** and your words.

The **Last 30 days** panel beside the results counts **Searches** and shows the share with **No
results**. Under them it lists the queries people ran most, each with its count.

Without the license, the console runs no search.

## Make search understand your words

The **Synonyms** and **Settings** tabs on the **Search** page hold the settings that shape every
search in your tenant.

### Add a synonym

A synonym group makes a search for one term also find other words.

1. Open the **Synonyms** tab and choose **New synonym**.
2. In **Term**, enter the word people search for, such as `catalog`.
3. In **Also matches**, enter the other words, separated by commas, such as
   `lookbook, collection`.
4. Choose **Create**. The group appears in the list with its term and its other words.

![A synonym group for catalog is created with lookbook and collection, and it joins the list.](./media/search-and-organization-synonym.mp4)

A search for exactly the term now finds the other words too, but a search for one of the other
words does not find the term. A search uses at most seven of the other words. Enter the term in
lower case: a lower-case term matches a search typed in any case.

### Set ranking weights

1. Open the **Settings** tab.
2. Under **Ranking weights**, set how much a match in the **Title**, the **Body** and the **Tags**
   counts, from 0 to 10.
3. Choose **Save**. The card shows **Saved.**

These weights apply to every content type that has no weights of its own.

### Let anyone search your site

1. Open the **Settings** tab.
2. Under **Public search**, choose each content type in **Searchable by anyone**. These are the
   content types your site may search without signing in. The card then shows an **Example GET
   request** for the first one, such as `/api/v1/search/landing_page?q=kettle`.
3. Choose **Save**. The card shows **Saved.**

Your site's developer then calls that public search route, described on
[Search](../../features/search.md#let-anyone-search-your-site). A public search finds published
entries only, and returns each one's title, slug, tags and the text around the match. It
matches every field of a listed content type except the fields marked private, and that text
can quote any field it matches. So list only content types whose other fields may all be public.

### Rebuild the index

The index is the copy of your entries that search reads. Entries are indexed when they are
saved, so a rebuild is needed only after data changed outside the engine, or once after your
operator moves search to Elasticsearch or Meilisearch.

1. Sign in as a `super_admin`. Only that role sees the **Index** card.
2. Open the **Settings** tab and choose **Rebuild index**.

## Where to go next

- [Search](../../features/search.md): the API, analytics and the search backends.
- [Creating and editing content](content-editing.md): open and edit what you find.
- [Drafts and publishing](drafts-and-publishing.md): what each status means.
