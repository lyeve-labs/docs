---
title: Show content entries
description: "List a content type's entries on a builder page and give each entry a page of its own. Draw a block's text, links and images from the entry."
sidebar:
  order: 6
covers:
  console: ["/admin/settings/connected-editors/builder"]
  api: ["GET /api/admin/schemas/{name}", "PUT /api/admin/builder/settings", "PUT /api/admin/schemas/{name}"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

LyEve Builder pages can show the entries of your content types. A page can list entries, and an
entry page can give each entry an address of its own. Your site reads entries through the
engine's public delivery routes, which take no key. So a page shows only published entries that
anyone may read.

## What a content type needs

A content type has to pass three gates before a published page can show it:

- An administrator opens it to the builder, for every site in the tenant.
- The person editing a site chooses it for that site.
- A super admin turns on its public delivery, so your site can read it.

### Open it to the builder

An admin or a super admin does this once for the tenant:

<div class="paths">
<div data-path="console">

1. Open **Settings** and choose **Builder connections**.
2. Choose the **Builder settings** tab.
3. Under **Open to the builder**, choose the content types pages may show. With up to 12
   content types this is a row of checkboxes, and with more it is a list you can search.
4. Choose **Save**. The card shows "Settings saved."

![Settings > Builder connections > Builder settings, with author and post chosen under Open to the builder and the Save button below.](images/builder-open-to-the-builder.png)

</div>
<div data-path="api">

Send the content type names in `show_schemas`, at most 50. Replace `product` and `brand` with
your own content types. The route takes a session token from a sign-in, and an API key or an
admin token is refused.

```bash
curl -X PUT http://localhost:3001/api/admin/builder/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"show_schemas": ["product", "brand"]}'
```

The answer is the builder's settings, with your list in `show_schemas`:

```json
{"allowed":false,"lifetime_days":90,"show_schemas":["product","brand"],"writes_per_minute":120,"max_writes_per_minute":120,"form_schemas":[],"form_flows":[],"form_static_sites":[]}
```

A field you leave out keeps its value, and an empty list clears `show_schemas`. A name that is
not a content type answers `422` with the code `settings_invalid`, such as "No content type
named product."

</div>
</div>

### Choose it for the site

The person editing the site does this in the builder:

1. Open **Site settings**.
2. Find the **Content** card. It reads "Choose the content types this site's pages can show."
3. Under **Content types**, choose the ones this site uses. Up to eight show as checkboxes, and
   more show as a list you can search.
4. Choose **Save**.

A site can choose at most 50 content types. A 51st choice says "Choose at most 50 content
types." A content type that is not open for public delivery yet says "Pages that show it cannot
go live until an administrator opens it for public delivery."

An administrator can later close a content type the site chose. It then stays chosen, and the
card names it, such as "This content type stays chosen but is not open to the builder: brand."

When the builder has no content type to offer, it says which gate is missing:

| What is missing | What the builder says |
|---|---|
| No content type is open to the builder | No content type is open to the builder yet. Ask an administrator to open one in LyEve Console under Settings, then Builder connections, then Builder settings. |
| The site chose none of the open content types | No content type is chosen for this site yet. Choose one in Site settings. |
| No chosen content type is open for public delivery | None of the content types chosen for this site is open for public delivery yet. Pages can show one only after an administrator opens it in LyEve Console. |

### Turn on public delivery

Public delivery is the only way your site reads content, so a published page needs it. A super
admin turns it on:

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose the content type.
2. Open **Table settings**.
3. Under **Public delivery**, tick **Serve on public delivery**.
4. Under **Transports**, leave **REST** on **Read and write** or **Read only**. Public delivery
   reads through it.
5. Choose **Save**.

</div>
<div data-path="api">

Read the content type's definition, set `public_delivery` to `true`, and send it back with
`PUT /api/admin/schemas/{name}`. The example edits the definition with `jq`. Replace `product`
with your content type's name:

```bash
curl -s http://localhost:3001/api/admin/schemas/product \
  -H "Authorization: Bearer $TOKEN" \
  | jq '.public_delivery = true' \
  | curl -X PUT http://localhost:3001/api/admin/schemas/product \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d @-
```

The answer is the saved definition, with `"public_delivery":true`.

</div>
</div>

A field marked **Private** is never served on public delivery, so the builder never offers it.

The builder offers lists, entry pages and entry fields only when your site's build says it can
draw them. Every build of the builder's Astro starter says so.

## List entries

The **Entry list** block lists the site's pages until you point it at a content type:

1. Select the block and open **Properties**.
2. Under **Source**, choose **Content type** in place of **Pages**.
3. Under **Content type**, choose the content type.
4. To show only some entries, choose **Add filter**. Pick a **Field** and type the value it
   **Equals**. Repeat for each condition.
5. Set **Entries to show**, from 1 to 48.

The list shows the newest entries first. A content type with a `position` field lists by that
field instead, lowest first, with entries that have no position at the end. The sample types a
[preset](sites-and-pages.md#sample-entries) makes have that field. The list takes no other
sort. The block's **How many** setting applies only to a list of pages.

Filters follow these rules:

- A list takes up to four filters, and each names a different field.
- A filter matches one field to one value of up to 255 bytes.
- You type the value the way the field's type reads it, such as `true` for a `boolean` or
  `2026-10-01` for a `date`.
- A filter can name `id`, or a field of type `text`, `email`, `url`, `uid`, `integer`,
  `decimal`, `boolean`, `date` or `datetime`.
- A belongs-to relation is filtered by its key column, such as `brand_id`. The content type it
  points to needs public delivery too.

A site can draw its pages when a visitor asks for them (request mode), or write them all at
build time (build mode). In request mode, a list the site cannot read shows "Could not load
this list. Reload the page to try again." and the rest of the page still draws. In build mode,
the build stops instead, so your last deploy stays live.

## Give each entry a page

An entry page draws one entry of a content type, at an address of its own. To make one:

1. Open the page in the builder and choose **Page settings**.
2. Under **Content type**, choose the content type.
3. Under **Path segment**, choose the field that names each entry in the address. Only a unique
   text field is offered. Choose **Entry id** to use each entry's id instead.
4. End the page's **Path** in that field's name in brackets, such as `/products/[slug]`. With
   **Entry id**, end it in `[id]`.
5. Choose **Save**.

A path that ends in anything else is refused, such as "End the path with [slug], such as
/products/[slug]."

Each entry's address is its path segment value, such as `/products/blue-shoe`. That value must
be a lower-case slug of up to 120 letters, digits and hyphens, or the entry's id. Your site
answers its not-found page for any other address, a draft, a deleted entry and an unknown
address.

**Page settings** has more choices on an entry page:

- **Search title** and **Search description** each offer **Written** or **From the entry**.
  **Written** works as on [any page](sites-and-pages.md#search-title-and-description).
  **From the entry** takes a field that can fill a text property, as the table under
  [Draw a block from the entry](#draw-a-block-from-the-entry) lists.
- **Social image** offers **Image source**: **One image** for every entry, or **Image field**
  to share each entry's own `media` field.

A form on an entry page sends the visitor back to that entry's address.

In build mode, the site writes one page for each published entry, up to 1,000 for each entry
page. The build log names the content type and how many entries it left out past that. In
request mode, an entry published or withdrawn in the engine can take up to two minutes to show.

### The preview

The builder's preview draws an entry page with the first published entry your site can show.
It never draws an unpublished entry. A note over the preview says which entry it drew, or why it
drew none:

| When | The note |
|---|---|
| An entry was drawn | Showing *title*. The title is the entry's `title`, `name` or `heading` field, the first that holds text |
| An entry was drawn, and it has no title, name or heading | Showing the first published entry of *content type*. |
| The content type has no published entry | No published *content type* entries yet. Publish one in LyEve Console to preview this page with it. |
| The content type is not open for public delivery | No entry to show, because *content type* is not open for public delivery. Ask an administrator to open it in LyEve Console. |
| The entry could not be read | Could not load an entry for the preview. |

The last note offers **Try again**. When no entry was drawn, every field from the entry is
empty. A block that needs one shows "This block shows entry fields, and the preview has no entry
to show." in its place.

## Draw a block from the entry

On an entry page, a block property can show a field of the entry:

1. Select the block and open **Properties**.
2. Under the property, choose **Draw from the entry**, then the field.

The published page then draws that field of each entry in the property's place. **Remove
binding** takes the field off the property, and the property shows what you typed again.

A field inside a list item, such as one card of a card grid, offers **Draw from the entry** too.
The list then says "Draw from the entry fills an item's field from the one entry this page
shows. To show a list of entries, use an Entry list block." Every item draws from that same
entry, so use an [Entry list](#list-entries) block to show many entries.

A block in a shared section cannot draw from an entry, because no one entry owns a section. A
page with no content type in **Page settings** cannot either.

| Property | Fields that fill it |
|---|---|
| Text, on one line or several | `text`, `uid`, `email`, `url`, `integer`, `number`, `decimal`, `date`, `datetime` |
| Rich text | `text`, `rich_text` |
| A number | `integer`, `number`, `decimal` |
| Yes or no | `boolean` |
| A link | `url` |
| An image | `media` |

No field fills a list itself, a choice, a form's destination or an entry list's source. A `json`
or `relation` field fills no property.

A `rich_text` field keeps the parts a page can draw:

- Headings, paragraphs, bulleted and numbered lists, quotes, callouts, tables, code blocks,
  dividers and formulas.
- Bold, italic, underline, strikethrough, inline code and line breaks.
- A link with a safe address. A link whose address is not safe shows as plain text.
- An image from your media library. Any other image shows only its description.

Scripts, styles and embedded frames are left out, and any other part keeps only its text.

## What publish refuses

[Publish](publishing.md) checks what each page and section draws from your content. The first
problem refuses the whole action with `422`:

| Code | Why |
|---|---|
| `page_invalid`, with the field code `field_not_listed` | A content type or field is not open to this site, a field is marked private, or a block draws from an entry outside an entry page. The answer names each place under `fields` |
| `page_invalid`, with the field code `schema_not_delivered` | A content type the page shows is not open for public delivery, or a filter or field names a relation into a content type that is not. The page would show nothing, so ask an administrator to turn on public delivery |
| `props_invalid`, with the rule `x-lyeve-prop` | A block property is bound to a field that cannot fill it, as the table above lists. The builder asks you to choose a field the property can show |
| `image_alt_missing` | An image is bound to a `media` field, and the content type has no `title`, `name` or `heading` text field |

A bound image takes its description from the entry's `title`, `name` or `heading` field, the
first that holds text. Without one, every image the page draws would have no description. Give
the content type one of those fields before you bind an image.

A save checks the same content types and fields. So the builder refuses a binding this site
cannot show before you publish. Public delivery is checked only at publish, so an administrator
who turns it off blocks no one's save.

## Related

- [Take form posts](forms.md): put a form on a page, an entry page included.
- [Sites and pages](sites-and-pages.md): paths, drafts and versions.
- [Publish](publishing.md): the other checks a publish runs.
