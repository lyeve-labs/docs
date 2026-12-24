---
title: Content lifecycle
description: Move entries through draft, published and archived in LyEve Console or Admin API. Compare and roll back revisions, schedule publishing and link entries.
sidebar:
  order: 16
covers:
  console: ["/admin/content/[schema]"]
  api:
    - "DELETE /api/admin/content/{id}"
    - "DELETE /api/admin/content/{id}/entry-schedule"
    - "DELETE /api/admin/content/{id}/relationships/{relID}"
    - "DELETE /api/admin/content/{id}/schedules/{scheduleID}"
    - "GET /api/admin/content"
    - "GET /api/admin/content/access"
    - "GET /api/admin/content/daily-counts"
    - "GET /api/admin/content/rich-text-repairs"
    - "GET /api/admin/content/scheduled"
    - "GET /api/admin/content/slug/{slug}"
    - "GET /api/admin/content/{id}"
    - "GET /api/admin/content/{id}/audit"
    - "GET /api/admin/content/{id}/diff"
    - "GET /api/admin/content/{id}/graph"
    - "GET /api/admin/content/{id}/preview"
    - "GET /api/admin/content/{id}/relationships"
    - "GET /api/admin/content/{id}/relationships/reverse"
    - "GET /api/admin/content/{id}/relationships/{relID}"
    - "GET /api/admin/content/{id}/revisions"
    - "GET /api/admin/content/{id}/revisions/{revNum}"
    - "GET /api/admin/content/{id}/schedules"
    - "POST /api/admin/content"
    - "POST /api/admin/content/{id}/relationships"
    - "POST /api/admin/content/{id}/rollback"
    - "POST /api/admin/content/{id}/schedule"
    - "POST /api/admin/schemas"
    - "PUT /api/admin/content/history/settings"
    - "PUT /api/admin/content/{id}"
    - "PUT /api/admin/content/{id}/entry-schedule"
    - "PUT /api/admin/content/{id}/relationships/{relID}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with revisions kept for the content types you choose and the last 30 days of them readable. Older revisions, content releases and editorial comment threads need a license with the `content-pro` feature. See [pricing](https://lyeve.com/pricing/).

An entry is one piece of content of a content type, such as one blog post. LyEve Console's
**Content** screens and the Admin API work on the same entries. Both create and edit entries
and move them between draft and published.

When [content history](content-history.md) is on for a content type, every change saves a
numbered copy of the entry, called a revision. You can roll back to any revision. Over the
API an entry can also be archived, compared with an earlier revision, published and archived
at times you set, and linked to other entries.

:::tip[Best for]
- **Publishing from a script.** Create drafts from a CI job or an import, and publish them
  when a person or a check says they are ready.
- **Undoing a bad edit.** With history on for the type, see what changed between two
  revisions and roll back to the good one. The rollback is itself a revision, so nothing is
  lost.
- **Timed launches and embargoes.** Publish a page at 09:00 Paris time and archive it a
  month later, with no one at a keyboard.
- **Answering "who changed this?"** Every create, edit, publish, rollback and schedule is
  recorded in the [content activity log](content-history.md#activity-log) with the account
  that made it.
- **Linking entries outside the content model.** Point an entry at related ones and walk the
  links as a graph.
:::

:::note[Use something else when]
- Changes need sign-off before they go live. [Editorial review](editorial-review.md) adds
  stages, a role per stage and publishing on final approval.
- Your site or app writes content. It uses the Content API, described on
  [the data model](../concepts/data-model.md#entries) page.
:::

## How it works

Beside the content type's field values, an entry has fields of its own:

| Field | What it holds |
|---|---|
| `schema` | The content type the entry belongs to. |
| `title`, `slug` | Required. A slug is unique across your tenant, not only within one content type. |
| `body` | The content type's field values. They are checked against its rules on every write. |
| `meta` | Any JSON you want to keep beside the entry. |
| `status` | `draft`, `published` or `archived`. A new entry is a `draft` unless you say otherwise. |
| `current_rev` | The entry's version number. It moves on every change, whether history is on or not. |
| `published_at` | When the entry was published. A publish in the console or with the Admin API sets it again. A release, a rollback or a Content API publish keeps an earlier time. |
| `scheduled_publish_at`, `scheduled_unpublish_at`, `timezone` | Its schedule, when one is set. |
| `allowed_actions` | What you may do with entries of this type: `create`, `read`, `update`, `delete`. |

The status holds on the Content API too. There, only a caller who may read drafts sees an
entry that is not published. See [the data model](../concepts/data-model.md#statuses).

Every route on this page needs the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) can call the read routes with the `content:read`
grant and the write routes with `content:write`.

## Try it

This walk-through creates a draft, publishes it, rolls it back and schedules it. For the
console steps, sign in to the console first. For the API steps, put an admin token in
`TOKEN`. The [quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Create a `story` content type with draft and publish.**

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**.
2. Enter `Story` in **Display name** and `story` in **Machine name**.
3. Under **Table settings**, tick **Draft and publish**.
4. Choose **Add field**. Name the field `title`, pick `text` as its type and tick **Req**.
5. Choose **Add field** again. Name the field `body` and pick `rich_text` as its type.
6. Choose **Save**.

A notice reads `Saved Story`, and **Story** joins the list of content types.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "story", "with_draft_publish": true, "fields": [{"name": "title", "field_type": "text", "required": true}, {"name": "body", "field_type": "rich_text"}]}'
```

The answer is the stored content type. The engine adds the `id` field itself:

```json
{
  "name": "story",
  "display_name": "",
  "fields": [
    { "name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true },
    { "name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false },
    { "name": "body", "field_type": "rich_text", "required": false, "unique": false, "indexed": false }
  ],
  "with_draft_publish": true,
  "version": "ef281df929cf16045a8b4e0bf12be2b0",
  "format_version": 1
}
```

</div>
</div>

**2. Keep history for the `story` type.** History is off on a new install. Without this
step, the entry keeps no revisions.

<div class="paths">
<div data-path="console">

1. Open **Settings > Content history**.
2. Under **History**, set **Keep versions for** to **Selected types**.
3. Tick **story** in **Content types that keep history**.
4. Choose **Save**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"history_mode": "selected", "schemas": ["story"]}'
```

The answer holds the saved settings under `settings`:

```json
{
  "settings": {
    "history_mode": "selected",
    "schemas": ["story"],
    "keep_days": 0,
    "keep_versions": 0,
    "activity_enabled": true,
    "activity_keep_days": 0,
    "updated_by": "59086821-48e8-48e8-bc9b-ed367570f029",
    "updated_at": "2026-12-17T16:18:28.81509Z"
  }
}
```

It also carries `locked`, `env` and `defaults`, which
[content history](content-history.md#settings) explains. The settings routes need the token
from a sign-in. An [admin token](../how-to/admin-tokens.md) cannot change them.

</div>
</div>

**3. Create an entry.**

<div class="paths">
<div data-path="console">

1. Open **Content** and pick **story**.
2. Choose **New entry**.
3. Enter `Hello` in **Title** and `First story.` in **Body**.
4. Choose **Create**.

The console goes back to the list. It shows the entry with the status `draft`. Choose the
entry's title to open it.

</div>
<div data-path="api">

The content type requires a `title` field, so `title` goes in `body` as well as beside it:

```bash
curl -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "story", "slug": "hello", "title": "Hello", "body": {"title": "Hello", "body": "<p>First story.</p>"}}'
```

The answer is the new entry:

```json
{
  "id": "5617563c-95ad-45b6-8ceb-b33a129a9c42",
  "schema": "story",
  "tenant_id": "default",
  "slug": "hello",
  "title": "Hello",
  "body": { "body": "<p>First story.</p>", "title": "Hello" },
  "meta": {},
  "status": "draft",
  "timezone": "UTC",
  "created_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "updated_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "current_rev": 1,
  "created_at": "2026-12-17T16:18:28.825009272Z",
  "updated_at": "2026-12-17T16:18:28.825009272Z",
  "allowed_actions": ["create", "delete", "read", "update"]
}
```

curl prints `<` and `>` in the body as `\u003c` and `\u003e`, which is the same JSON.
Copy the `id` from the answer into `ENTRY_ID`, as in
`ENTRY_ID=5617563c-95ad-45b6-8ceb-b33a129a9c42`. The next steps use it.

</div>
</div>

**4. Publish it.**

<div class="paths">
<div data-path="console">

On the entry's page, choose **Publish**.

The badge at the top reads `published`, and **Unpublish** takes the place of **Publish**.
**History (2)** counts the revisions.

</div>
<div data-path="api">

Publish it with a note for the history:

```bash
curl -X PUT http://localhost:3001/api/admin/content/$ENTRY_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "published", "change_note": "First release"}'
```

The answer is `200` with the whole entry. It now has `"status": "published"`, a
`published_at` time and `"current_rev": 2`.

</div>
</div>

**5. List the revisions.**

<div class="paths">
<div data-path="console">

Choose **History (2)**.

The **Revision history** panel opens beside the entry. It lists each revision, newest first.
Each row shows the time it was saved and the fields it holds, such as `body, title`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/content/$ENTRY_ID/revisions \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the revisions newest first. Here are the fields this step is about:

```json
{
  "data": [
    { "revision_num": 2, "status": "published", "change_note": "First release", "action": "published", "source": "console" },
    { "revision_num": 1, "status": "draft", "change_note": "initial revision", "action": "created", "source": "console" }
  ],
  "total_count": 2,
  "limit": 50,
  "offset": 0,
  "hidden_older": 0,
  "window_days": null,
  "history_enabled": true
}
```

Each revision also carries its `id`, `entry_id`, `tenant_id`, `title`, `body`, `meta`,
`created_by` and `created_at`. [How far back you can read](#how-far-back-you-can-read) explains
`hidden_older` and `window_days`.

</div>
</div>

**6. Roll back to the first revision.**

<div class="paths">
<div data-path="console">

1. In **Revision history**, choose the oldest revision, at the bottom of the list. A
   **Restore** button appears under it.
2. Choose **Restore**. If the form holds changes you have not saved, the console asks
   `Restore revision 1?` first. Choose **Restore** again to confirm.

![An entry's page with the Revision history panel open beside it. The entry is published, with Unpublish and History (3) at the top, and the oldest of its three revisions is selected with a Restore button under it.](images/content-lifecycle.png)

A notice reads `Revision 1 restored.` The entry takes that revision's fields and status, so
the badge reads `draft` and **Publish** is back.
**History (3)** counts the restore as a new revision.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/$ENTRY_ID/rollback \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"to_revision": 1}'
```

```json
{
  "message": "rolled back to revision 1",
  "new_revision": {
    "id": "10db4b49-ca11-4623-943d-7932471faf67",
    "entry_id": "5617563c-95ad-45b6-8ceb-b33a129a9c42",
    "tenant_id": "default",
    "revision_num": 3,
    "title": "Hello",
    "body": { "body": "<p>First story.</p>", "title": "Hello" },
    "meta": {},
    "status": "draft",
    "change_note": "rolled back to revision 1",
    "created_by": "59086821-48e8-48e8-bc9b-ed367570f029",
    "created_at": "2026-12-17T16:18:28.881614718Z",
    "action": "rollback",
    "source": "console"
  }
}
```

</div>
</div>

**7. Schedule it to publish and then archive.** Schedules are API only. Console v0.35.0
has no schedule control.

```bash
curl -X PUT http://localhost:3001/api/admin/content/$ENTRY_ID/entry-schedule \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"scheduled_publish_at": "2027-11-01T09:00:00+01:00", "scheduled_unpublish_at": "2027-12-01T09:00:00+01:00", "timezone": "Europe/Paris"}'
```

The answer is the whole entry. It stores both times in UTC and keeps the time zone:

```json
{
  "status": "draft",
  "scheduled_publish_at": "2027-11-01T08:00:00Z",
  "scheduled_unpublish_at": "2027-12-01T08:00:00Z",
  "timezone": "Europe/Paris"
}
```

[Drafts and publishing](../guides/user/drafts-and-publishing.md) walks through the console
steps in more detail.

## Find and read entries

<div class="paths">
<div data-path="console">

1. Open **Content** and pick a content type.
2. Read the list. It shows each entry's title, the fields picked in **Columns**, its status
   and its creation date, newest first.
3. To narrow it, choose **All**, **Draft**, **Published** or **Archived**. Type in the search box, or
   choose **Add filter** to filter by a field.
4. Choose a title to open the entry.

</div>
<div data-path="api">

`GET /api/admin/content` lists entries, newest change first. It answers 50 at a time by
default and at most 500. Narrow it with `?schema=story` and `?status=published`. Page with
`limit` and `offset`:

```bash
curl "http://localhost:3001/api/admin/content?schema=story&limit=2" \
  -H "Authorization: Bearer $TOKEN"
```

With a second entry, `second`, in the type, the answer reads as follows. Each item is
shortened here to a few of its fields:

```json
{
  "data": [
    { "id": "ded47a6c-bfee-4b92-aead-d299cd688152", "schema": "story", "slug": "second", "title": "Second story", "status": "draft", "current_rev": 1 },
    { "id": "5617563c-95ad-45b6-8ceb-b33a129a9c42", "schema": "story", "slug": "hello", "title": "Hello", "status": "draft", "current_rev": 3 }
  ],
  "limit": 2,
  "offset": 0,
  "total_count": 2
}
```

Each item in `data` is a whole entry with the fields listed under
[How it works](#how-it-works). `total_count` counts every entry that matches the filters, not
only the ones on this page. A call with `limit=1` tells you how many there are.

With `schema`, the list also filters by field:

- `filters[<field>]=<value>` keeps the entries whose field equals the value.
- `filters[<field>][<op>]=<value>` compares with another operator, as
  [Filter and sort a list](../reference/api-endpoints.md#filter-and-sort-a-list) describes.
- `match=any` keeps the entries that pass any one condition instead of all of them.
- `q` keeps the entries whose title or slug contains the text, without regard to case. With
  `schema`, it reads the type's text fields too.
- `sort=title` or `sort=-updated_at` orders the list.

A filter without `schema` answers `400`. A list takes up to 20 filter conditions.

To read a given set of entries of one content type, repeat `filters[id][in]` once for each
id, up to 50. Put your own ids in place of these:

```bash
curl -g "http://localhost:3001/api/admin/content?schema=story&filters[id][in]=5617563c-95ad-45b6-8ceb-b33a129a9c42&filters[id][in]=ded47a6c-bfee-4b92-aead-d299cd688152" \
  -H "Authorization: Bearer $TOKEN"
```

An id of another content type or another tenant is left out of the answer. These answer
`400`: a malformed id, an operator other than `eq` and `in`, and more than 50 ids.

Read one entry by id with `GET /api/admin/content/{id}`, or by slug with
`GET /api/admin/content/slug/{slug}`.

</div>
</div>

With [localization](localization.md), each read on the Admin API takes `?locale=fr` and
answers the translated fields.

## Edit, publish and archive

<div class="paths">
<div data-path="console">

1. Open the entry and change its fields.
2. Choose **Save**. Each save is a new revision, and the console goes back to the list.
3. To change the status, choose **Publish** or **Unpublish** at the top of the entry.
4. To delete an entry, choose the delete button on its row in the list. The console asks
   `Delete <title>?` and warns that its revisions and translations are deleted too. Choose
   **Delete**.

</div>
<div data-path="api">

`PUT /api/admin/content/{id}` changes only the top-level fields you send. So
`{"status": "published"}` leaves the title and body as they are. A `body` you send replaces
the whole body, so send every field value, not only the one that changed.

When history is on for the content type, every write that changes something saves a new
revision. A write that changes nothing saves none. Send `change_note` to describe the change.
When you leave it out, the note is `updated`.

Publishing, unpublishing and archiving are changes of `status` on the same route:

| To | Send |
|---|---|
| Publish | `{"status": "published"}` |
| Take back to draft | `{"status": "draft"}` |
| Archive | `{"status": "archived"}` |

To create an entry as published, send `"status": "published"` on the create.
`DELETE /api/admin/content/{id}` removes the entry and all its revisions, and answers `204`.

</div>
</div>

Archiving and change notes are API only. Console v0.35.0 has no archive control, and its
saves record no note.

## Compare and roll back revisions

In the console, **History** lists the revisions and **Restore** rolls back to the one you
choose, as in step 6 above. Comparing two revisions is API only:

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/admin/content/{id}/revisions` | The revisions you can read, newest first, with `limit` and `offset`. |
| `GET` | `/api/admin/content/{id}/revisions/{number}` | One revision: its title, body, meta, status and change note. |
| `GET` | `/api/admin/content/{id}/diff?from=1&to=3` | The fields that changed between two revisions, with their old and new values, as text in `diff`. |
| `POST` | `/api/admin/content/{id}/rollback` | `{"to_revision": 2}`. The entry takes that revision's title, body, meta and status. When history is on, this saves a new revision. |

### How far back you can read

Revisions are kept for as long as your [retention](content-history.md#retention) says. With
no retention set, they are kept forever.

Without `content-pro`, you can read the revisions of the last 30 days. You can also read
the newest revision of each entry, whatever its age. So a page nobody has touched in a year
still shows its current state. The same limit holds when you list, compare and roll back.

The revision list says what it left out. For example, an entry with 16 revisions, 12 of them
older than 30 days, answers these fields beside `data`:

```json
{"total_count": 4, "limit": 50, "offset": 0, "hidden_older": 12, "window_days": 30, "history_enabled": true}
```

`hidden_older` counts the older revisions. `total_count` counts only the ones you can page
through. Reading, comparing or rolling back to an older revision answers `402` naming
`feature:content-pro`, and writes nothing. The Content API's revision list and restore
follow the same limit.

With `content-pro`, `hidden_older` is `0` and `window_days` is `null`. Every revision reads
at once, however old. A license that lapses deletes nothing, and the older history comes
back when the license returns.

## Schedule a publish or an archive

Schedules are API only. Console v0.35.0 has no schedule control.

`PUT /api/admin/content/{id}/entry-schedule` sets `scheduled_publish_at`,
`scheduled_unpublish_at`, or both, with an optional `timezone`:

- Times are RFC 3339 and must be in the future.
- `timezone` is an IANA name such as `Europe/Paris`, kept with the schedule for display.
- At `scheduled_publish_at`, a draft becomes published.
- At `scheduled_unpublish_at`, a published entry becomes archived.
- Due changes are applied every 30 seconds, so an entry can change up to 30 seconds after
  its time.

`DELETE` on the same path clears the schedule.

`GET /api/admin/content/{id}/preview?at=2027-11-02T00:00:00Z` answers the status the entry
will have at that moment. The answer holds `effective_status`, `will_publish` and
`will_unpublish`. `GET /api/admin/content/scheduled` lists every entry with a schedule.

To queue one change on its own, send `POST /api/admin/content/{id}/schedule` with
`{"target_status": "published", "publish_at": "2027-11-01T08:00:00Z"}`. `target_status` is
`published` or `archived`. `GET /api/admin/content/{id}/schedules` lists the queued changes,
and `DELETE /api/admin/content/{id}/schedules/{schedule_id}` cancels one.

## Link entries to each other

Links are API only. Console v0.35.0 has no control for them.

A relationship links two entries directly, without a relation field in the content type. Use
it for links an editor decides case by case, such as "see also". For links every entry of a
type has, such as a post's author, use a [relation field](../concepts/data-model.md#relations).

Put the `id` of the entry to link to in place of `<another entry id>`:

```bash
curl -X POST http://localhost:3001/api/admin/content/$ENTRY_ID/relationships \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_id": "<another entry id>", "field_name": "see_also", "rel_type": "many_to_many", "cascade_policy": "none"}'
```

The answer is `201` with the new link:

```json
{
  "id": "58ac35a7-81c7-4b00-aa1f-6e1b6039041a",
  "source_id": "5617563c-95ad-45b6-8ceb-b33a129a9c42",
  "target_id": "ded47a6c-bfee-4b92-aead-d299cd688152",
  "field_name": "see_also",
  "rel_type": "many_to_many",
  "bidirectional": false,
  "cascade_policy": "none",
  "tenant_id": "default",
  "created_at": "2026-12-17T16:18:28.942648523Z",
  "updated_at": "2026-12-17T16:18:28.942648523Z"
}
```

| Field | Values |
|---|---|
| `target_id` | The linked entry. Required. |
| `field_name` | The name of the link. Required. |
| `rel_type` | `one_to_one`, `one_to_many` or `many_to_many`. |
| `bidirectional` | `true` to make the link visible from both ends. |
| `cascade_policy` | `none`, or `cascade` to delete the target when the source is deleted. |
| `sort_order` | Position among links with the same name. |

`GET /api/admin/content/{id}/relationships` lists the links from an entry. Narrow it to one
link name with `?field=`. `.../relationships/reverse` lists the links to the entry.
`.../graph?depth=3` answers the linked entries as `nodes` and `edges`, up to `depth` steps
away. `depth` is 3 by default and at most 10.

## See who changed an entry

The console's **Revision history** shows when each revision was saved. **Insight > Content
activity** lists who changed which entry, with the action, the source and the fields it
changed.

`GET /api/admin/content/{id}/audit` lists every change to the entry, newest first, while the
content activity log is on. Each item holds:

- `action`: `created`, `updated`, `published`, `unpublished`, `deleted`, `rollback`,
  `scheduled_publish` or `scheduled_unpublish`. The last two record that someone set a
  schedule, with a publish time or with an archive time alone.
- `actor_id`: the account that made the change.
- `revision_num`: the revision it saved, when history recorded one.
- `source`: where the write came from. It is `console` for the console and the Admin API,
  `api` for the Content API, and `release`, `schedule` or `import` for those writers.
- `fields`: the names of the fields that changed.

A change of `status` records `published` when the entry was not published before. Any other
change of status records `updated`, so archiving and unpublishing record `updated`. A
[release](content-releases.md) that takes a published entry to another status records
`unpublished`. A delete reads `deleted` on this route and on the activity log, including one
recorded before content history. An item recorded before content history can carry a `diff`
of the edit as text. For newer ones, compare two revisions with the `diff` route above.

[Content history](content-history.md#activity-log) covers the activity log across entries.
The instance-wide record is the [audit log](audit-log.md).

## Publish many entries at once

With a license that carries `content-pro`, a release groups up to 500 entries. They publish
or unpublish together, now or at a set time. If any entry fails, every entry goes back. A
release scheduled while the license covered it still goes out after a lapse. See
[Content releases](content-releases.md).

## Discuss an entry

With `content-pro`, editors can also keep comment threads on an entry. They reply, resolve
and reopen threads, and mention colleagues by email. Reading, resolving and reopening stay
free after a lapse. See [Editorial comments](editorial-comments.md).

## Settings

Which content types keep revisions, and for how long, is set under
[content history](content-history.md#settings). Content lifecycle runs on every install. If
you set `LYEVE_PLUGINS` to choose which features start, include `content` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

<details>
<summary>Entries, revisions, schedules, relationships and history</summary>

| Method | Path | Purpose | Grant |
|---|---|---|---|
| `GET` | `/api/admin/content` | List entries. `?schema=`, `?status=`, `filters[...]`, `match`, `q`, `sort`, `limit`, `offset`. | `content:read` |
| `GET` | `/api/admin/content/daily-counts` | How many entries of the content type named with `?schema=` last changed on each UTC day, as `data` with a `day` and a `count` each, oldest first, today included. `?days=` sets how many days, 14 by default and 1 to 90. Counts only the entries the caller may list. | `content:read` |
| `GET` | `/api/admin/content/access` | What you may do with one content type, named with `?schema=`: `allowed_actions` and `hidden_fields`. | `content:read` |
| `GET` | `/api/admin/content/rich-text-repairs` | Rich text repairs that have not finished after a field became `rich_text`. See [Schema changes](schema-changes.md#how-it-works). | `content:read` |
| `POST` | `/api/admin/content` | Create an entry. | `content:write` |
| `GET` | `/api/admin/content/{id}` | One entry. | `content:read` |
| `GET` | `/api/admin/content/slug/{slug}` | One entry by slug. | `content:read` |
| `PUT` | `/api/admin/content/{id}` | Change an entry, and save a revision when history is on. | `content:write` |
| `DELETE` | `/api/admin/content/{id}` | Delete an entry and its revisions. | `content:write` |
| `GET` | `/api/admin/content/{id}/revisions` | Revisions, newest first. | `content:read` |
| `GET` | `/api/admin/content/{id}/revisions/{number}` | One revision. | `content:read` |
| `GET` | `/api/admin/content/{id}/diff` | Compare two revisions: `from`, `to`. | `content:read` |
| `POST` | `/api/admin/content/{id}/rollback` | Restore a revision: `to_revision`. | `content:write` |
| `PUT`, `DELETE` | `/api/admin/content/{id}/entry-schedule` | Set or clear the publish and archive times. | `content:write` |
| `GET` | `/api/admin/content/{id}/preview` | The status at a moment: `at`. | `content:read` |
| `GET` | `/api/admin/content/scheduled` | Entries with a schedule. | `content:read` |
| `POST` | `/api/admin/content/{id}/schedule` | Queue one change of status. | `content:write` |
| `GET` | `/api/admin/content/{id}/schedules` | Queued changes. | `content:read` |
| `DELETE` | `/api/admin/content/{id}/schedules/{schedule_id}` | Cancel a queued change. | `content:write` |
| `GET` | `/api/admin/content/{id}/audit` | Every change to the entry. | `content:read` |
| `GET`, `POST` | `/api/admin/content/{id}/relationships` | List or add links from the entry. | read or write |
| `GET` | `/api/admin/content/{id}/relationships/reverse` | Links to the entry. | `content:read` |
| `GET`, `PUT`, `DELETE` | `/api/admin/content/{id}/relationships/{rel_id}` | Read, change or remove one link. `PUT` changes `cascade_policy` and `sort_order`. | read or write |
| `GET` | `/api/admin/content/{id}/graph` | Linked entries as a graph: `depth`. | `content:read` |

</details>

## Errors

The ones you meet most:

- `400` `slug is required` or `title is required` on a create.
- `409` when the slug is taken. The message names the content type that holds it, such as
  `slug is already taken by content type "page"; a slug is unique per tenant, not per content type`.
- `422` with an `errors` list when `body` breaks the content type's rules, such as a required
  field left out.

<details>
<summary>Every error these routes return</summary>

| Status | Message |
|---|---|
| `400` | `invalid JSON body` |
| `400` | `slug is required`, `title is required`, `slug must not contain control characters`, `slug must not contain a percent sign` |
| `400` | `filters need a content type: name it with schema`, and other messages naming the filter, operator or value the list could not read |
| `400` | `from and to query params required (positive integers)` |
| `400` | `invalid revision number`, `to_revision must be positive` |
| `400` | `target_status is required`, `publish_at is required`, `publish_at must be in the future`, `target_status must be published or archived` |
| `400` | `at least one of scheduled_publish_at or scheduled_unpublish_at is required` |
| `400` | `scheduled_publish_at must be in the future`, `scheduled_unpublish_at must be in the future` |
| `400` | `invalid timezone: <name>` |
| `400` | `` `at` query parameter is required (ISO 8601 timestamp) `` |
| `400` | `target_id is required`, `field_name is required`, `invalid target_id` |
| `402` | `payment_required`, naming `feature:content-pro`, for a revision older than 30 days without `content-pro` |
| `404` | `content not found`, also for a schedule set or cleared on an entry that does not exist. `revision not found`, `relationship not found`, `schedule not found or already fired` |
| `409` | `slug is already taken by another entry of this content type`, or by another content type as above |
| `422` | An `errors` list naming each field that breaks the content type's rules |

The release and comment errors are on [Content releases](content-releases.md#errors) and
[Editorial comments](editorial-comments.md#errors).

</details>

## Related

- [Drafts and publishing](../guides/user/drafts-and-publishing.md): the same lifecycle in the console.
- [Content history](content-history.md): which content types keep revisions, retention and
  the activity log.
- [Data model](../concepts/data-model.md): statuses, revisions and the Content API.
- [Editorial review](editorial-review.md): stages and approval before publishing.
- [Bulk import](bulk-import.md): create many entries from a file.
