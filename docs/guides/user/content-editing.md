---
title: Creating and editing content
description: "Create and edit entries in LyEve Console: choose a content type and fill in each kind of field. Fix what a save refuses and delete what you no longer need."
sidebar:
  order: 2
covers:
  console: ["/admin/content/[schema]"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

This guide is for people who write content in LyEve Console. It covers finding a
content type, creating an entry, filling in each kind of field and fixing what a save refuses.
You need no code. You do need the `admin` or `super_admin` role, because the content screens
are open to those roles only. See [Roles and permissions](roles-and-permissions.md).

A **content type**, such as Article or Product, is a kind of content. An **entry** is one item
of it, such as one article. Someone with the `admin` role defines each content type and its
fields in the **Schema builder**. A **field** is one value an entry holds, such as a title or a
price. [The data model](../../concepts/data-model.md) page explains all three. If the
**Content** screen says **No content types yet**, start with
[Your first content type](../../getting-started/first-content-type.md) or a
[schema preset](../../reference/schema-presets.md).

## Find a content type

1. Open **Content** in the sidebar.

   The page lists every content type in your tenant. Each row shows the content type's name and
   its machine name below it. The machine name is the name the API uses. The columns are
   **Rows** (its entries), **Fields**, **Relations**, **Last change** and **Options**.

2. To narrow the list, type in **Search by name or machine name**. The list narrows as you type.
3. To show only some content types, choose a chip above the table: **With rows**, **Empty**,
   **Draft and publish**, **Localized** or **Soft delete**. **All** shows them all again.
4. Choose a content type's name.

   Its page lists the entries, with a column per field and each entry's status. To switch to
   another content type, use the **Content type** box at the top of the page.

![A content type's entries, with a column per field and each entry's status.](images/entry-list.png)

## Create an entry

1. Open **Content** and choose the content type.
2. Choose **New entry**.

   The form shows one input per field. A field whose label ends in `*` is required.

3. Fill in the fields. [Fill in each kind of field](#fill-in-each-kind-of-field) says what
   each input takes.
4. Choose **Create**.

   You return to the content type's list, and the new entry is at the top.

In a content type that uses draft and publish, a new entry starts as a draft. The form says so
above **Create**: **A new entry starts as a draft, which you publish from its page.** See
[Drafts and publishing](drafts-and-publishing.md).

## How the console names an entry

The list and the entry page show an entry by its name, not its id. The console takes the name
from the entry's `title` field first, then its `slug` field. After those, it uses the first field
called `name`, `label`, `heading` or `subject`. In the list, an entry with none of them shows
the first eight characters of its id, with **Untitled entry** below. Its page is headed
**Untitled entry**.

Every entry also has a slug. A **slug** is a short name, such as `planning-a-content-calendar`,
that is unique across your tenant, even between content types. When the content type has a
`slug` field, the slug is what you type there. When it does not, the console makes one from
the entry's name and adds six random characters. Two entries called "Contact form" therefore
never collide.

## Fill in each kind of field

Each field shows an input that matches its type. The type is the name the **Schema builder**
shows for the field.

| Field type | What you see | What to enter |
|---|---|---|
| `text` | A text box | A line of text |
| `rich_text` | A rich text editor with a toolbar | Formatted text. Unsafe markup, such as scripts and `javascript:` links, is removed when you save, so a pasted snippet can come back slightly changed. |
| `email` | A box showing `user@example.com` | A valid email address |
| `url` | A box showing `https://` | A full link, starting with `https://` or `http://` |
| `number` | A number box | A number, whole or decimal |
| `integer` | A text box | A whole number, such as `42` |
| `decimal` | A text box showing the format, such as `0.00` | A number with up to that many digits after the point |
| `boolean` | A checkbox | Checked for yes |
| `date` | A date picker | A date without a time |
| `datetime` | A date picker and a time | A date and a time in your own time zone |
| `json` | A JSON editor | Structured data as JSON |
| `media` | A box for a link, and **Choose from library** | Choose a published file from the [media library](media-library.md), or paste the full URL of a file hosted elsewhere |
| `uid` | A read-only box showing **Assigned on save** | Nothing. You cannot edit this box. |

A `relation` field links the entry to entries of another content type. Its input depends on
the kind of relation:

| Relation kind | What you see | What to enter |
|---|---|---|
| To one entry | A search box, such as **Search author** | Type part of the related entry's name and choose it |
| To many entries | A list to choose from, such as **Select tag** | Choose every related entry |
| Stored on the other side | A read-only list of linked entries | Nothing. The list shows the entries that point here. To change a link, edit those entries. |

The related content type needs entries before you can choose one, so create the related entry
first, such as the author before the post. While the related content type has no entries, a
relation to one entry shows a box that takes the related entry's id instead.

A relation shows the first 50 entries of the related content type. When that content type holds
more, typing in the field searches all of its entries, not only the first 50. The field also
says how many it lists, such as **Showing 50 of 320 entries in author.**

If a search fails, the field lists the first 50 again and says **Could not search the entries
in author. Change the search to try again.**

When the related content type holds more than 50 entries, an **Entry ID** box also appears
below the field. It takes the id of any entry, including one the list does not show. You find
an entry's id on its page, under its name. Type the id, then choose **Use ID** for a relation
to one entry, or **Add ID** for a relation to many entries.

## When a save is refused

The console and your browser check the form before anything is sent, and the server checks it
again. If something is wrong, nothing is saved and you see what to fix. When the server
refuses a field, the form says **Check the highlighted fields.** above the fields and marks each one.

| Problem | What you see |
|---|---|
| A required field left empty | Your browser asks you to fill in the field, or the console shows a message such as **Enter title.** under it |
| A value in the wrong format, such as an email address without `@` | Your browser asks you to correct the field. If the server refuses it, the field shows a code such as `SCHEMA_VALIDATION_EMAIL` |
| A slug another entry of the same content type uses | **slug is already taken by another entry of this content type** above the form |
| A slug an entry of another content type uses | A message above the form naming that content type, such as `slug is already taken by content type "post"; a slug is unique per tenant, not per content type` |
| A value outside the content type's rules | A code under the field that names the rule, such as `SCHEMA_VALIDATION_ENUM` for a value that is not on the list |

A content type can carry stricter rules on a field: a pattern, a list of allowed values, a
minimum or a maximum. It can also compare two number fields, such as a sale price that must be
lower than the price. A refused save never writes part of the entry.

## Edit an entry

1. Open the content type and choose the entry's name in the list.

   The entry page opens. At the top it shows the entry's name and its id. In a content type
   that uses draft and publish, it also shows the entry's status. On the
   right it shows when the entry was created and, if the content type keeps it, when it was
   last updated.

2. Change the fields.
3. Choose **Save**.

When history is on for the content type, each save that changes something is kept as a
revision. A **revision** is a copy of the entry as it was after one save, which you can look at
and restore. The **History** button at the top opens the list of revisions. When history is off, the page says
**History is off for this type.** [Drafts and publishing](drafts-and-publishing.md) covers
publishing and the revision history.

The **API address** box holds the address your site or app reads this entry from, with a copy
button. It reads the entry from the Content API.

![An entry open in the editor: its status, the Unpublish button, the note that history is off, the Review card, the API address and the fields.](images/entry-editor.png)

Other cards on the entry page depend on the features your team uses:

- **Review** sits above the form when your team uses
  [editorial review](../../features/editorial-review.md). It shows where the entry is in its
  review.
- **Release**, below the form, adds the entry to a
  [release](../../features/content-releases.md) that publishes it together with other entries.
- **Comments** holds your team's [threads](../../features/editorial-comments.md) about the
  entry.
- **Translations** holds a tab per language when
  [localization](../../features/localization.md) is on.

Adding an entry to a release and starting a comment thread need a license with the
`content-pro` feature.

## Delete an entry

1. Open the content type.
2. In the entry's row, choose the delete button at the end of the row.

   A dialog asks to confirm, such as **Delete Planning a content calendar?** It shows the
   entry's id and says **Its revisions and translations are deleted too.**

3. Choose **Delete**.

   The list shows a confirmation, such as **Planning a content calendar deleted.**

## Where to go next

- [Drafts and publishing](drafts-and-publishing.md): publish, unpublish and restore earlier
  versions.
- [Media library](media-library.md): the files `media` fields point to.
- [Search and organization](search-and-organization.md): find entries once you have many.
- [Roles and permissions](roles-and-permissions.md): who may change content types and content.
