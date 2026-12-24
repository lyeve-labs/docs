---
title: Drafts, publishing and revisions
description: "Publish and unpublish entries in LyEve Console, look back through an entry's revisions, and restore an earlier version."
sidebar:
  order: 3
covers:
  console: ["/admin/content/[schema]"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

A **content type** is a kind of content, such as a post or a product, and an **entry** is one
item of it. In a content type that uses draft and publish, every entry has a status:

- **draft**: work in progress, which your site does not show.
- **published**: live, which your site shows.
- **archived**: retired but kept.

You save work as a draft and publish it when it is ready. When history is on for the content
type, LyEve keeps a **revision**, a copy of the entry, at each change. You can look back through
those revisions and bring an earlier one back.

This page covers those steps in LyEve Console. You need the `admin` or `super_admin` role to
publish. [Roles and permissions](roles-and-permissions.md) explains roles.

What each status means, and how revisions are kept, is explained on
[the data model](../../concepts/data-model.md#statuses) page. The same steps over the Admin
API, with archiving and scheduling, are in [Content lifecycle](../../features/content-lifecycle.md).

Your site shows a draft only when its credential may also edit the content type. A site that
reads with a read-only API key shows published entries only.

## See an entry's status

1. Open **Content** in the sidebar.
2. Choose the content type.

   The list of entries has a **Status** column with each entry's status. The buttons
   **All**, **Draft**, **Published** and **Archived** above the list show only the entries
   with that status. If the content type has a field of its own named `status`, the column is
   called **Entry status**.

3. Open an entry.

   A badge at the top of the entry page shows its status, beside a **Publish** or
   **Unpublish** button.

![The Post content type's entries. The Status column shows one draft and three published entries.](images/entry-list.png)

A content type without draft and publish shows no status and no publish buttons. Its entries
are live as soon as they are saved.

To turn draft and publish on, an administrator does this:

1. Open **Schema builder** in the sidebar and choose the content type.
2. Open **Table settings** and tick **Draft and publish**.
3. Save the content type.

Entries saved before stay published. Once the content type is saved with draft and publish,
the box stays ticked and cannot be cleared. Its hint says why: turning it off would serve
every draft.

## Publish an entry

1. Open the entry.
2. If you changed a field, choose **Save**. Saving keeps the current status, so a draft stays a
   draft. The console then goes back to the list of entries.
3. Open the entry again and choose **Publish**.

The badge changes to `published`, and the button changes to **Unpublish**. LyEve records the
time as the entry's publish time, which the API returns as `published_at`.

![The Post list is narrowed to drafts, the draft style guide is opened, and Publish changes its badge to published.](./media/drafts-and-publishing-publish.mp4)

## Take an entry back to draft

1. Open a published entry.
2. Choose **Unpublish**.

The badge changes to `draft`, and your site stops showing the entry. You can keep editing
before it goes live again. Publishing it again records a new publish time.

## Look back through the history

History is off until an administrator turns it on:

1. Open **Settings** in the sidebar, then **Content history**.
2. Under **Keep versions for**, choose **All types**, or choose **Selected types** and tick the
   content types under **Content types that keep history**.
3. Choose **Save**.

[Content history](../../features/content-history.md) explains the other settings and how
long revisions are kept.

When the content type keeps no history, the entry page says **History is off for this type**.
An administrator also sees a link, **Turn it on in settings**, that opens the settings above.

When history is on, LyEve keeps a revision at each save, publish and unpublish that changes
the entry, and at each restore. A save that changes nothing keeps none. History starts with the
first change after it is turned on. What the entry held before that is not kept.

To read the revisions:

1. Open the entry.
2. Choose **History**, at the top of the page. The number beside it counts the revisions. The
   button appears once the entry has a revision.

   The **Revision history** panel opens beside the entry. It lists the revisions newest
   first. Each row shows when the revision was saved and the names of the fields it held.

   ![An entry page with the Revision history panel open beside the form. The History button shows the count, and each row shows a date and the fields it held.](images/entry-history.png)

A revision never changes once written. Retention may remove older revisions after the time or
the count your administrator set, and it always keeps the newest.

Without a license that includes `content-pro`, the panel lists the revisions of the last 30
days and the newest revision, however old. A note at the end of the panel counts the older ones, which stay stored.

## Restore an earlier version

1. In **Revision history**, choose the revision you want. Its row opens a **Restore** button.
2. Choose **Restore**. If the form holds changes you have not saved, the console asks you to
   confirm, because restoring discards them.

The page says **Revision 2 restored.**, with the number of the revision you chose. The
entry takes that revision's content and its status, so restoring a published revision
publishes the entry again. The restore is kept as a new revision. A restore erases nothing,
so you can undo it by restoring the revision before it.

## What the console does not do

These are on the Admin API, in [Content lifecycle](../../features/content-lifecycle.md):

- **Archive** an entry you want to retire but keep.
- **Schedule** one entry to publish or archive itself at a set time.
- **Compare** two revisions field by field.
- **Write a change note** with a save, shown later in the history.

To publish or unpublish several entries together, open **Delivery** in the sidebar, then
**Releases**. You can also use the **Release** card on each entry page. A release can go out at
once or at a set time. Releases need a license with `content-pro`, and
[Content releases](../../features/content-releases.md) explains how they go out.

To put entries through sign-off before they go live, use
[editorial review](../../features/editorial-review.md). Its **Review** card on the entry page
moves an entry through each stage and can publish it on final approval.

## Where to go next

- [Creating and editing content](content-editing.md): the fields you work with day to day.
- [Roles and permissions](roles-and-permissions.md): who may publish.
- [Content lifecycle](../../features/content-lifecycle.md): archiving, scheduling and
  revisions over the API.
