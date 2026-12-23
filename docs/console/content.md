---
title: Content screens
description: What each content screen in the console shows, who can open it, and what every button, filter and field on it does.
sidebar:
  order: 7
covers:
  console: ["/admin/content", "/admin/content/[schema]", "/admin/content/[schema]/new", "/admin/content/[schema]/[id]", "/admin/content-activity"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

These screens are where you write entries. You open a content type, filter
its entries, create one, edit it and publish it. **Content** sits near the
top of the sidebar, under **Dashboard**. **Content activity**, the log of
every change to an entry, sits under **Insight**.

The content screens are included free on every install. A few panels on an
entry need more:

- Adding an entry to a release and writing a comment or a reply need a
  license with the `content-pro` feature. Without it the **Release** and
  **Comments** panels still show, and resolving or reopening a thread still
  works.
- Without `content-pro`, **Revision history** lists the revisions of the last
  30 days and the newest one.
- The **Locale** picker on **New entry** shows only on a content type with
  localization on. The **Translations** panel shows on every entry while
  localization runs on the engine.
- The **Review** panel shows while editorial review runs on the engine.

You define the content types themselves in the
[schema builder](schema-builder.md).

## Who sees each screen

| Screen | Menu | Super admin or admin | Editor, viewer or a custom role |
|---|---|---|---|
| **Content** | **Content** | Yes | No sidebar entry |
| A content type's entries | A name on **Content** | Yes | No |
| **New entry** | **New entry** on a content type | Yes, when the access rules let the role create in the type | No |
| An entry | An entry's title in the list | Yes | No |
| **Content activity** | **Insight** > **Content activity** | Yes. A super admin reads every tenant. | No |

[Access rules](../features/access-rules.md) narrow these screens further for
a role. A rule decides which fields the role sees, and whether it may create,
change or delete entries of a type. A button the rules do not allow is not
drawn. A role that may read entries but not change them sees the entry as a
read-only card with **Your role can view entries of** the type **but cannot
change them.**

## Content

**Content** in the sidebar.

![The Content index searched for trail. Trail guide has 8 rows with draft and publish and localized, Trail permit has 0 rows and is dimmed, Trail region has 3 rows. A line above the table says 1 of 3 on this page has no entries, with a Hide them link.](images/console-content-index.png)

The index lists every content type in your tenant, 50 to a page. Each row
shows the display name with the machine name under it. The columns are:

- **Rows**: how many entries the type holds.
- **Fields**: how many fields you defined, without the system fields.
- **Relations**: how many relations join the type to others.
- **Last change**: when an entry last changed.
- **Options**: **draft and publish**, **soft delete** and **localized**, for
  each one the type has on.

A type with no entries is dimmed, not hidden, because that is where its first
entry gets made. A line above the table counts them, such as **1 of 3 on this
page has no entries.**

| Control | What it does | Who can use it |
|---|---|---|
| **Releases** | Opens the content releases screen. | Admin, super admin |
| **Activity** | Opens **Content activity**. | Admin, super admin |
| **Schema builder** | Opens the schema builder. | Admin, super admin |
| Search box (**Search by name or machine name**) | Narrows the list as you type. It matches the display name and the machine name. | Admin, super admin |
| **All**, **With rows**, **Empty**, **Draft and publish**, **Localized**, **Soft delete** | Keeps only the types that match. The chip goes in the address, so a reload keeps it. | Admin, super admin |
| **Content type**, **Rows**, **Fields**, **Last change** | Sorts by that column. A second click reverses the order. | Admin, super admin |
| **Hide them** | Switches to **With rows**, which hides the empty types. | Admin, super admin |
| A content type's name | Opens that type's entries. | Admin, super admin |
| Plus button (**New entry in** the type) | Opens the **New entry** form for that type. | Roles the access rules let create in the type |
| **Show every content type** | Shows when nothing matches. It clears the search and the chip. | Admin, super admin |
| **Go to the schema builder** | Shows when the tenant has no content type yet. | Admin, super admin |
| Pager | Turns the pages of the list. | Admin, super admin |

To find a type step by step, see
[Browse content types](../guides/user/search-and-organization.md#browse-content-types).

## A content type's entries

**Content** > a content type's name. The page title is the type's display
name.

![Trail guide's entries with two filter rows. Region is any of Lake District and Cascade Range, and Distance Km is at least 5. Below them sit Show entries that match with All filters chosen, Clear filters, and Columns. Three entries match: Old Mill River Walk, Larch Pass Traverse and Ridge Loop above Silver Lake.](images/console-content-entries.png)

The table lists the entries, 100 to a page. **Entry** shows each title with
the first characters of its id under it. An entry with no title shows its id
with **Untitled entry** under it. The other columns are the ones you choose
under **Columns**: the fields, then **Status**, **Created** and **Updated**.
**Status** is offered on a type with draft and publish, and **Updated** on a
type that records it.

The list remembers its view for each content type: the filters, the order,
the columns and the status. When you come back to the type, the list opens on
that view. **Reset view** returns to the default.

| Control | What it does | Who can use it |
|---|---|---|
| **Content** | The breadcrumb back to the index. | Admin, super admin |
| **New entry** | Opens the **New entry** form. | Roles the access rules let create in the type |
| **Content type** | Opens another content type by name, without going back. It shows when the tenant has more than one type. | Admin, super admin |
| Search box | Finds entries by words in the title, the slug and the text fields. | Admin, super admin |
| **All**, **Draft**, **Published**, **Archived** | Shows only the entries of one status. It shows on a type with draft and publish. | Admin, super admin |
| **Add filter** | Adds a filter row. | Admin, super admin |
| **Field** | Picks the field to filter on. A relation also offers the fields of the type it points to, such as **Region, Title**. | Admin, super admin |
| **Condition** | Picks the comparison. The choices follow the field: **is**, **is not**, **contains**, **is any of**, **is at least**, **is after**, **is empty** and more. | Admin, super admin |
| **Value** or **Values** | What the filter compares against. A date has a date picker, a date and time field asks for **Value (UTC)**, and **is any of** takes several values. | Admin, super admin |
| **Entry ID** with **Use ID** or **Add ID** | Filters a relation on an entry the list of choices does not show. | Admin, super admin |
| Cross button (**Remove filter** 1, 2 and on) | Deletes that filter row. | Admin, super admin |
| **Show entries that match**: **All filters**, **Any filter** | Keeps the entries that pass every filter, or any one of them. It shows once there are two filter rows. | Admin, super admin |
| **Clear filters** | Removes every filter row. | Admin, super admin |
| **Reset view** | Returns to the default filters, order and columns. It shows when the view differs from the default. | Admin, super admin |
| **Columns** | Chooses which fields show as columns. | Admin, super admin |
| A column header | Sorts by that column. A second click reverses the order. | Admin, super admin |
| An entry's title | Opens the entry. | Admin, super admin |
| Trash can (**Delete** the entry) | Asks **Delete** the entry's title**?**, and says its revisions and translations are deleted too. **Delete** removes it, and the page confirms with a line such as **Granite Creek Falls deleted.** | Roles the access rules let delete |
| **Show every entry** or **Clear filters** | Shows when no entry matches. It clears the status or the filters. | Admin, super admin |
| Pager | Turns the pages of the list. | Admin, super admin |

A filter takes effect as soon as its row is complete, with no button to
press. The filters go in the address, so you can keep a filtered list as a
link.

### Select entries

A check box starts each row, and the one in the header selects every entry on
the page. Once an entry is selected, the toolbar shows the count, such as
**1 selected**, and these buttons:

| Control | What it does | Who can use it |
|---|---|---|
| **Clear** | Clears the selection. | Admin, super admin |
| **Publish** | Publishes the selected entries. The page confirms with a line such as **1 entry published.** | Admin, super admin, on a type with draft and publish |
| **Undo** | Shows on the line after a publish. It puts each entry back to the status it had, and confirms with **1 entry restored to its earlier status.** | Admin, super admin |
| **Unpublish** | Takes the selected entries back to draft. | Roles the access rules let update, on a type with draft and publish |
| **Delete** | Asks to confirm, such as **Delete 2 entries?**, then deletes them with their revisions and translations. | Roles the access rules let delete |

When an entry cannot be changed, a message above the table names it with the
reason. A failed entry the list still shows stays selected, so you can try
again. An entry someone deleted in the meantime is no longer in the list, and
the message says so, such as **1 entry published. Could not publish 1 entry.
It is no longer in the list.** When no failed entry is left in the list, focus
moves to the box that selects every entry on the page.

To page, sort and filter step by step, see
[Page through entries](../guides/user/search-and-organization.md#page-through-entries).
To delete one, see
[Delete an entry](../guides/user/content-editing.md#delete-an-entry).

## New entry

**New entry** on a content type's page, or the plus button on **Content**.

![The New entry form of Trail guide. Locale shows en (en) at the top right. The form holds Title with Granite Creek Falls typed in, Slug, Summary, Distance km, Cover with Choose from library, and Region. Under the form a note says a new entry starts as a draft, beside the Create button.](images/console-content-new.png)

The form shows one input per field, in the order the content type defines
them. A field marked with a red star is required. A field the access rules
hide from your role is not on the form.

| Control | What it does | Who can use it |
|---|---|---|
| **Locale** | Chooses the locale the entry is written in. It starts on the default locale. It shows on a content type with localization on. | Admin, super admin |
| The field inputs | Take the entry's values. Each field type has its own input. | Admin, super admin |
| **Choose from library** | On a media field. Opens **Choose a file**, which lists the published files of the media library. Pick one to fill the field, or type the address of a file hosted elsewhere. | Admin, super admin |
| **Create** | Creates the entry and returns to the list of entries. | Roles the access rules let create in the type |
| **Open the entry** | Takes the place of **Create** when the entry was created but one of its relations was not saved. | Admin, super admin |

On a type with draft and publish, a note beside **Create** says **A new
entry starts as a draft, which you publish from its page.** If you leave a
required field empty, the form marks it and sends nothing.

To fill in each kind of field, see
[Fill in each kind of field](../guides/user/content-editing.md#fill-in-each-kind-of-field).
To walk a first entry, see
[Create an entry](../guides/user/content-editing.md#create-an-entry).

## An entry

An entry's title in the list. The page title is the entry's title, or
**Untitled entry**, with the entry's id under it.

![The Ridge Loop above Silver Lake entry, published, with Unpublish and History (4) at the top. The Revision history panel is open on the right with the second revision selected and its Restore button. The Review panel shows Choose a definition, Choose a user and Start review turned off. Below it sit the API address, the form with Save, the Release panel, Comments with one open thread and its reply, and Translations with a pt tab.](images/console-content-entry.png)

The top of the page shows the entry's status on a type with draft and
publish. Beside it are **Created** and, on a type that records it,
**Updated**.

| Control | What it does | Who can use it |
|---|---|---|
| **Content** and the type's name | The breadcrumb back to the index or to the type's list. | Admin, super admin |
| **Publish** | Publishes the entry. It publishes what is saved, so a note asks you to save unsaved changes first. | Admin, super admin, on a type with draft and publish |
| **Unpublish** | Takes a published entry back to draft. | Roles the access rules let update, on a type with draft and publish |
| **History** (and the number of revisions) | Opens or closes the **Revision history** panel. It shows once the entry has revisions. | Admin, super admin |
| **Turn it on in settings** | Shows beside **History is off for this type.** It opens the content history settings. | Admin, super admin |
| **API address** | The address of this entry in the Content API. The copy button copies it. | Admin, super admin |
| The field inputs | Change the entry's values. | Roles the access rules let update |
| **Choose from library** | On a media field. Opens **Choose a file** to pick a published file. | Roles the access rules let update |
| **Save** | Saves the entry and returns to the list of entries. | Roles the access rules let update |

A role that may update but not publish reads **Only an admin or a super admin
can publish entries.** under the status.

To edit and publish step by step, see
[Edit an entry](../guides/user/content-editing.md#edit-an-entry) and
[Publish an entry](../guides/user/drafts-and-publishing.md#publish-an-entry).

### Revision history

The panel lists the entry's revisions, newest first. Each row shows when it
was saved and the names of the fields it holds. Revisions are kept only for
the content types the [content history](../features/content-history.md#choose-the-content-types)
settings cover.

| Control | What it does | Who can use it |
|---|---|---|
| A revision | Selects that revision. A second click clears the selection. | Admin, super admin |
| **Restore** | Shows under the selected revision. It puts back that revision's values and its status, and the page confirms with a line such as **Revision 3 restored.** | Roles the access rules let update |
| **Revision number** with **Open** | Opens an older revision the panel does not list, by its number. It shows when the entry has more revisions than the panel lists. | Admin, super admin |

Restore brings back the status the revision was saved with. Restoring a
revision saved before the entry was published takes the entry back to draft,
so publish it again if it should stay public. See
[Restore an earlier version](../guides/user/drafts-and-publishing.md#restore-an-earlier-version).

### Review

The **Review** panel shows **Not under review.** until someone starts a
review. Its controls are walked in
[Editorial review](../features/editorial-review.md).

| Control | What it does | Who can use it |
|---|---|---|
| **Definition** | Picks the review workflow to run. | Roles the review permissions allow |
| **Assignee** | Picks the first reviewer from the accounts of the entry's tenant. | Roles the review permissions allow |
| **More assignees** | Adds reviewers for a stage that needs several approvals, from the same accounts. | Roles the review permissions allow |
| **Start review** | Starts the review. | Roles the review permissions allow |
| **Comment** | A note saved in the stage log when you move the review. | Roles the review permissions allow |
| **Approve**, **Request changes**, **Reject**, **Publish**, **Unpublish** | Move the review to its next stage. Each stage offers only its own actions. | Roles the review permissions allow |

The first account of an install belongs to no tenant, so the pickers never
offer it. For that account **Assignee** starts on **Choose a user**, and
**Start review** stays off until you pick a reviewer.

A started review shows its **Stage**, **Status**, **Assignee** and **Due**
date instead of the form.

### Release

The **Release** panel shows to a role that may update the entry. **Add to
release** needs the `content-pro` feature.

| Control | What it does | Who can use it |
|---|---|---|
| **Release** | Picks a release that is still open for changes. | Roles the access rules let update |
| **When it goes out**: **Publish it**, **Unpublish it** | Says what the release does to this entry. | Roles the access rules let update |
| **Add to release** | Adds the entry. The panel confirms with **Added to the release.** and names the release it is in. | Roles the access rules let update |
| **Create one** | Shows when no release is open. It opens the releases screen. | Admin, super admin |

To build and schedule a release, see
[Build a release](../features/content-releases.md#build-a-release).

### Comments

**Comment** and **Reply** need the `content-pro` feature. The panel's heading
counts the open threads, such as **Comments (1 open)**.

| Control | What it does | Who can use it |
|---|---|---|
| **Open**, **Resolved**, **All** | Shows the threads of one state. It starts on **Open**. | Admin, super admin |
| **New thread** | The text of a new thread. | Admin, super admin |
| **Mention** | Picks accounts of the entry's tenant to notify by email. | Admin, super admin |
| **Comment** | Starts the thread. | Admin, super admin |
| **Reply** | Opens a reply box under an open thread. A second **Reply** sends it, and **Cancel** closes the box. | Admin, super admin |
| **Resolve** or **Reopen** | Closes a thread, or opens a resolved one again. | Admin, super admin |

See [Comment, reply and mention](../features/editorial-comments.md#comment-reply-and-mention).

### Translations

The **Translations** panel shows on every entry while localization runs on
the engine. It has one tab for each locale besides the default. Each tab shows the
translation's status, such as **Not started**, **Draft** or **Translated**,
and how many fields are written.

| Control | What it does | Who can use it |
|---|---|---|
| **Locales** | Opens the locale settings. | Admin, super admin |
| A locale tab | Shows that locale's translation. | Admin, super admin |
| The text fields | Take the translated values. An empty field reads from the source. | Roles the access rules let update |
| **Save** | Saves the translation for that locale. A new one starts as **Draft**. | Roles the access rules let update |
| **Mark translated** | Marks the translation as done. It shows while the status is not **Translated**. | Roles the access rules let update |

See [Manage translations](../features/localization.md#manage-translations).

## Content activity

**Insight** > **Content activity**, or **Activity** on **Content**.

![Content activity narrowed to Trail guide, as a super admin, with the Tenant, Content type, Action, Source, From and To filters and Apply. The table lists created, updated, published, restored and deleted rows. Most come from console, Coastal Bluff Path from api, and two entries from import.](images/console-content-activity.png)

The log lists who created, changed, published, restored or deleted which
entry, newest first, 50 to a page. The description under the title counts the
changes, such as **24 changes**. The columns are **When**, **Who**,
**Entry**, **Type**, **Action**, **Source**, **Changed fields** and
**Version**. A super admin also sees **Tenant**.

**Source** says where a change came from: `console` for the console,
`api` for the Content API, `graphql` for a GraphQL mutation and `import` for
a bulk import. A version shows only for a type that keeps history. A row
appears while activity is on in the content history settings. Saving those
settings adds a row too. It names no entry, its action reads
`history_settings`, and **Changed fields** lists the settings that changed.

| Control | What it does | Who can use it |
|---|---|---|
| **Tenant** | Narrows the log to one tenant. It starts on **All tenants**. | Super admin |
| **Content type** | Narrows the log to one type. It starts on **All types**. | Admin, super admin |
| **Action** | Narrows the log to one action, such as **Published** or **Restored**. | Admin, super admin |
| **Source** | Narrows the log to one source, such as `console` or `import`. | Admin, super admin |
| **From** and **To** | The first and last day shown. | Admin, super admin |
| **Apply** | Reloads the log with the filters you chose. | Admin, super admin |
| **Clear filters** | Removes every filter. It shows once a filter is set. | Admin, super admin |
| A name in **Who** | Shows only the changes by that person or API key. | Admin, super admin |
| A title in **Entry** | Shows only the changes to that entry. | Admin, super admin |
| **Version** and its number | Opens the entry. A super admin reads every tenant, so the version is plain text for them. | Admin |
| **Go to the first page** | Shows when the page you are on is past the end. | Admin, super admin |
| **Content** | The link back to the index. | Admin, super admin |
| Pager | Turns the pages of the log. | Admin, super admin |

The filters go in the address, so a filtered log is a link you can keep. To
follow one entry or one person, see
[Follow one entry or one person](../features/content-history.md#follow-one-entry-or-one-person).

## Where each task is walked

| Task | Page |
|---|---|
| Find a content type and create an entry | [Content editing](../guides/user/content-editing.md) |
| Publish, unpublish and restore | [Drafts and publishing](../guides/user/drafts-and-publishing.md) |
| Search, sort and page through entries | [Search and organization](../guides/user/search-and-organization.md) |
| Keep revisions and read the activity log | [Content history](../features/content-history.md) |
| Group entries into a release | [Content releases](../features/content-releases.md) |
| Review an entry before it goes out | [Editorial review](../features/editorial-review.md) |
| Discuss an entry | [Editorial comments](../features/editorial-comments.md) |
| Translate an entry | [Localization](../features/localization.md) |
| Load many entries from a file | [Bulk import](../features/bulk-import.md) |
| Decide what each role may do | [Access rules](../features/access-rules.md) |
