---
title: Create sites and pages
description: "Make sites in LyEve Builder, start one from a preset and give each page a path. Share sections between pages and keep a page's earlier versions."
sidebar:
  order: 3
---

LyEve Builder keeps each site in your engine as a set of entries: the site, its pages, its
shared sections and its theme. This page says what each one holds and the rules a save follows.
The builder signs every call with its connection, so you may do here what your role may do. A
role that may not change a site's pages is refused with "Your role cannot edit this site."

## Sites

A site starts empty or from a preset. A preset is a sample site: its pages, shared sections and
a theme, created together. Every page it creates is a draft. On the free tier, a preset needs
room for one more site and for all of its pages, or nothing is created. See
[what is free](index.md#what-is-free).

### Sample entries

Some presets have pages that list entries, such as a restaurant's menu items, a portfolio's
projects or a conference's team members. Such a preset also makes the content types those lists
read, and fills them with sample entries. Each entry carries a picture and the picture's alt
text. Where the preset has an entry page, each entry gets a page of its own, such as a
portfolio's `/work/[slug]`.

After the create, **Pages** shows a note that names what was added, such as "Added 3 sample
projects." The sample content types are open for public delivery and their entries are
published. Anyone can read them through the delivery routes while the site's pages are still
drafts. Each type also joins the [Open to the builder](content.md#open-it-to-the-builder) list.

A preset adds sample entries only when all of these hold:

- **The site is not a draft the assistant proposed.** A site the assistant starts shows fixed
  examples in place of each list.
- **An admin or a super admin approved the connection.** Any other connection gets the same
  pages with fixed examples in place of each list.
- **Open to the builder has room.** The list holds at most 50 content types. A type that does
  not fit is left out, and its lists show fixed examples.
- **The tenant has no content type of that name.** A type of your own that fits the pages is
  used as it is, and no sample entries are written into it. It fits when it is open for public
  delivery, holds every field the pages show and has a unique text field for each entry page's
  address. A type of that name that does not fit refuses the whole create with "This preset
  needs a content type that your tenant already has in another form. Choose another preset."

To remove the samples:

1. Open the site's **Pages**. The **Get this site ready** card shows the step **Replace the
   sample entries**, with how many sample entries are still unchanged.
2. Choose **Delete sample entries**. Only a connection that an admin or a super admin approved
   sees this button.
3. Confirm in the dialog. It deletes every sample entry nobody has edited, and edited entries
   stay. You cannot undo it.

You can also edit or replace the entries in LyEve Console, like any other entries.

A site you no longer use can be archived and restored. A site can be deleted only once it holds
no pages and no sections. Otherwise the delete is refused with "This site still holds pages or
sections. Archive it instead."

## Pages

Each page has a title and a path. The path is unique in its site. The builder adds a leading
slash and drops a trailing one. A path follows these rules:

- It is at most 255 bytes long.
- It holds no percent sign, question mark, hash, backslash or invisible character.
- It holds no `..`, no part that is only `.`, and no two slashes in a row.
- It is not a path the site serves itself: `/_image`, or a path under `/__lyeve/`, `/_astro/`
  or `/_next/`.

A path that breaks a rule is refused with a message that names the rule, such as "A path cannot
hold two slashes in a row." A path another page of the site uses is refused with "Another page of
this site already uses this path."

A page keeps a draft apart from its live version. Saving changes the draft only, so what
visitors see changes when you [publish](publishing.md). **Discard draft** takes the page back to
what is live. A published page cannot be deleted: unpublish or archive it first. **Restore**
brings an archived page back as a draft.

A page holds at most 1,000 KB (1,024,000 bytes), and each rich text value in it at most 256 KB
(262,144 bytes). A save past either limit is refused with "The page is over 1,000 KB." or "This
text is over 256 KB." A refused save names each field the page format refused, at most 50 of
them.

### Search title and description

Every page has a **Search title** and a **Search description** in **Page settings**. A search
title holds up to 255 characters, and a description up to 500. Each is kept on one line, so a
line break you type becomes a space. A longer value is refused with "Enter a search title of 255
characters or fewer." or "Enter a search description of 500 characters or fewer."

Under the search title, a hint reads "Leave it empty to show the page title in search results
and the browser tab." Under the description, it reads "Shown under the title in search results."
On an [entry page](content.md#give-each-entry-a-page), the title and the description can each
come from a field of the entry instead.

### Versions

A version is a saved copy of a page's draft. The builder keeps versions only while
[content history](../features/content-history.md) covers the builder's drafts. Their content
type is named `lyeve_builder_drafts`. An admin or a super admin turns it on once for the tenant:

<div class="paths">
<div data-path="console">

1. Open **Settings** and choose **Content history**.
2. Under **History**, set **Keep versions for** to **All types**.
3. Choose **Save**. A notice reads "Content history settings saved."

</div>
<div data-path="api">

Send `history_mode` as `selected`, with `lyeve_builder_drafts` in `schemas`. The list replaces
the one stored, so name every content type that already keeps history as well. Here
`landing_page` stands for those types.

```bash
curl -X PUT http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"history_mode": "selected", "schemas": ["landing_page", "lyeve_builder_drafts"]}'
```

The answer is `200` with the stored settings:

```json
{"settings":{"history_mode":"selected","schemas":["landing_page","lyeve_builder_drafts"],"keep_days":0,"keep_versions":0,"activity_enabled":true,"activity_keep_days":0,"updated_by":"59086821-48e8-48e8-bc9b-ed367570f029","updated_at":"2026-12-19T07:52:03.068315Z"},"locked":[],"env":{"history":"console","activity":"console"},"defaults":{"keep_days":0,"keep_versions":0,"activity_keep_days":0}}
```

`locked` names each setting the server's environment fixes, which the console cannot change.

</div>
</div>

From then on, every save of a page's draft is kept as a version. In the page editor, choose
**History** to open **Page history**. There you can save the draft as a named version with
**Save version**, see each version with **What changed**, and bring one back with **Restore**.
Without the `content-pro` feature, versions older than 30 days are hidden, and the panel says
"This engine's license does not include versions older than 30 days."

### Translations

A site has a default locale, the language its pages are written in first. A translation is a
copy of a page or section in the default locale, made once for each other locale. It keeps a
link to the page or section it came from. On **Pages**, choose **Add a translation** on a page's
row to make one.

## Sections

A section is a part you place on many pages, such as a header or a footer. Changing it changes
every page that places it, once you publish. A section that is placed on pages cannot be
deleted. The delete is refused with "This section is placed on other pages. Remove it from them
first." A section can be archived and restored.

## The theme

Each site has one theme: the colors, fonts and spacing it draws with. Your site's own build can
report default colors, which the builder shows until the theme sets its own.

## Free ceiling

Without the `builder-pro` feature, a tenant keeps 2 sites, 10 pages in each site and 20 pages
in all. Moving a page to another site leaves the tenant's total as it was. A move into a site
that already holds 10 pages is refused like a create there. Archived pages and drafts count
until they are deleted. [What is free](index.md#what-is-free) lists the refusal each ceiling
answers.

## Related

- [Publish](publishing.md): make a draft live and rebuild the site.
- [Connect the builder](connect.md): who may approve a connection, and for how long.
