---
title: Content history
description: Choose which content types keep earlier versions of their entries and for how long. Read who changed what in the content activity log.
sidebar:
  order: 15
capability_of: content
covers:
  console: ["/admin/content-activity", "/admin/settings/content-history"]
  api:
    - "DELETE /api/admin/content/history"
    - "GET /api/admin/content/activity"
    - "GET /api/admin/content/activity/all"
    - "GET /api/admin/content/history/settings"
    - "GET /api/admin/content/history/usage"
    - "GET /api/admin/content/{id}/diff"
    - "GET /api/admin/content/{id}/revisions"
    - "GET /api/v1/content/{schema}/{id}/revisions"
    - "POST /api/admin/content/history/prune"
    - "POST /api/admin/content/{id}/rollback"
    - "PUT /api/admin/content/history/settings"
    - "PUT /api/admin/content/{id}"
    - "PUT /api/v1/content/{schema}/{id}/revisions/{rev_id}/restore"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

Content history keeps earlier versions of an entry, so you can compare two and bring an old
one back. It is off by default. You turn it on for every content type, for the types you
choose, or for one, and you decide how long versions are kept. Beside it, the content
activity log records who changed which entry, when, from where and which fields.

:::tip[Best for]
- **Undoing a bad edit.** Compare the current entry with the version before it and restore
  the good one.
- **Keeping history only where it matters.** Keep every version of your legal pages and none
  of a high-traffic type your app rewrites every minute.
- **Bounding what history stores.** Keep 90 days, or the last 20 versions of each entry, and
  let the daily run remove the rest.
- **Answering "who changed this?"** Read every change to an entry, a content type or a
  person's work, across every tenant when you are a super admin.
:::

:::note[Use something else when]
- You need a tamper-evident record of every action on the instance. The
  [audit log](audit-log.md) chains its entries and exports them.
- You want to publish many entries at once and take them back together. Use
  [content releases](content-releases.md).
:::

## In the console

Open **Settings > Content history**. You need the `admin` or `super_admin` role.

![The Content history settings page, with Keep versions for set to Selected types and the Landing page type ticked.](images/content-history-settings.png)

- Under **History**, **Keep versions for** is **Off**, **All types** or **Selected types**.
  With **Selected types**, tick the types in **Content types that keep history**.
- **Keep each version for** is **Forever** or **A number of days**.
- **Keep at most, per entry** is **Unlimited** or **A number of versions**.
- Under **Activity**, **Record who changed which entry** turns the activity log **On** or
  **Off**. **Keep activity for** sets how long its rows stay.
- **Storage** shows how much the stored versions take. It also offers **Prune now**, and
  **Delete history** for one content type.

When the server's environment fixes a setting, a banner says so, and you cannot change that
control. On an entry whose type keeps no history, the entry page shows
the note **History is off for this type**. An administrator also sees **Turn it on in settings**, a
link to this page.

Read the activity log under **Insight > Content activity**.

## How it works

A version is recorded when an entry of a type that keeps history changes. That covers these
writers:

- a save in the console, or a write on the Admin API
- a write on the Content API, GraphQL or gRPC
- a bulk import, a flow, a release or a scheduled publish

The numbered revisions, comparing and restoring work as described in
[Content lifecycle](content-lifecycle.md#compare-and-roll-back-revisions).

History stays small:

- **A save that changes nothing stores nothing.** It records no version and does not move
  the entry's revision number.
- **An edit stores only the fields that changed.** Every field you did not touch is shared
  with the version before it. Changing the title of a long article stores the title.
- **A change of status alone stores no field values.** Publishing in LyEve Console, in a
  release or on a schedule records a version that points at values already stored. A publish
  or unpublish made by another writer, such as the Content API, GraphQL, gRPC, a flow or an
  approval, records no version. The activity log records who made it.
- **Restoring an old version stores no new values.** The restored version points at the
  values the old one held.
- **Values are compressed** when that makes them smaller.

An entry's `current_rev` is its revision number. It moves on every real change, whether
history is on or not, so version numbers can skip. They skip where history was off for the
type, where only the slug or the schedule changed, and where retention removed older
versions.

Turning history on records versions from the next change. The entry as it stood before is not
kept, so an entry's oldest version is its first change after history was turned on.

Turning history off stops recording new versions and keeps the ones already stored. They
stay readable and restorable until retention or **Delete history** removes them. Deleting an
entry deletes its versions with it.

## Choose the content types

| Mode | What keeps history |
|---|---|
| `off` | No content type. |
| `all` | Every content type, including ones created later. |
| `selected` | The content types named in `schemas`. |

To keep history for one type, choose `selected` and name only that type. A renamed content
type stays selected under its new name, and a deleted one leaves the list.

A new install and a new tenant start with history off. When you upgrade, a tenant that
already holds content keeps history on for every content type, so nothing it did before the
upgrade changes. Its retention values stay unset. Unset means the environment defaults
below, and forever when those are unset too.

## Settings

Five environment variables set history for the whole instance. Set them on the engine.

| Variable | Values | Default | Effect |
|---|---|---|---|
| `CONTENT_HISTORY` | `console`, `off`, `on` | `console` | `console` lets each tenant choose in the console. `off` turns history off for every tenant. `on` turns it on for every content type of every tenant. |
| `CONTENT_HISTORY_KEEP_DAYS` | A number of days, `0` for forever | `0` | How long a version is kept, for a tenant that has not chosen. |
| `CONTENT_HISTORY_KEEP_VERSIONS` | A number of versions, `0` for all | `0` | How many versions of each entry are kept, for a tenant that has not chosen. |
| `CONTENT_ACTIVITY` | `console`, `off`, `on` | `console` | The same three values, for the activity log. |
| `CONTENT_ACTIVITY_KEEP_DAYS` | A number of days, `0` for forever | `0` | How long an activity row is kept, for a tenant that has not chosen. |

`off` and `on` lock the matching control in the console. With `CONTENT_HISTORY=on`, a
tenant cannot turn history off or narrow it to some types, but it still sets its own
retention. A `PUT` that asks for a locked value other than the one in effect answers `409`.
The three `KEEP` variables are defaults and lock nothing, so a tenant's own choice wins over
them. The engine ignores a value it cannot read, such as `yes` or `-1`. It logs a warning,
and the default applies.

## Try it

This turns history on for one content type, edits an entry and reads what was kept. It uses
the `story` content type and the entry that [Content lifecycle](content-lifecycle.md#try-it)
creates, so run steps 1 to 3 of that page before this one.

For the console steps, sign in to the console with the `admin` or `super_admin` role.

For the API steps, the settings routes need a signed-in session. Sign in as the
[quickstart](../getting-started/quickstart.md) shows, and put the token from the sign-in
answer in `TOKEN`. An [admin token](../how-to/admin-tokens.md) cannot change these
settings.

**1. Read the settings.**

<div class="paths">
<div data-path="console">

Open **Settings > Content history**. On a new install, the page shows these values:

- **Keep versions for** reads **Off**.
- **Keep each version for** reads **Forever**.
- **Keep at most, per entry** reads **Unlimited**.
- **Record who changed which entry** reads **On**.

A banner names any setting the server's environment fixes.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN"
```

On a new install, the answer is:

```json
{
  "settings": {
    "history_mode": "off",
    "schemas": [],
    "keep_days": 0,
    "keep_versions": 0,
    "activity_enabled": true,
    "activity_keep_days": 0,
    "updated_by": null,
    "updated_at": null
  },
  "locked": [],
  "env": { "history": "console", "activity": "console" },
  "defaults": { "keep_days": 0, "keep_versions": 0, "activity_keep_days": 0 }
}
```

`locked` names the fields the environment fixes. `env` holds the values of
`CONTENT_HISTORY` and `CONTENT_ACTIVITY`. `defaults` holds the three `KEEP` variables.
After a save, `updated_by` is the id of the account that saved and `updated_at` is the
time.

</div>
</div>

**2. Keep history for the `story` type only, for 90 days and at most 20 versions an entry.**

<div class="paths">
<div data-path="console">

On **Settings > Content history**, under **History**:

1. Set **Keep versions for** to **Selected types**.
2. In **Content types that keep history**, tick **Story**. Each box shows a
   type's display name, and **Story** is the display name of the `story` type.
3. Set **Keep each version for** to **A number of days**, and enter `90` in **Days**.
4. Set **Keep at most, per entry** to **A number of versions**, and enter `20` in
   **Versions**.
5. Choose **Save**.

A notice reads **Content history settings saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"history_mode": "selected", "schemas": ["story"], "keep_days": 90, "keep_versions": 20}'
```

The answer has the same shape as the read, with the new values:

```json
{
  "settings": {
    "history_mode": "selected",
    "schemas": ["story"],
    "keep_days": 90,
    "keep_versions": 20,
    "activity_enabled": true,
    "activity_keep_days": 0,
    "updated_by": "59086821-48e8-48e8-bc9b-ed367570f029",
    "updated_at": "2026-12-17T16:26:45.31347Z"
  },
  "locked": [],
  "env": { "history": "console", "activity": "console" },
  "defaults": { "keep_days": 0, "keep_versions": 0, "activity_keep_days": 0 }
}
```

A field you leave out keeps its value.

</div>
</div>

**3. Edit a `story` entry and list its versions.**

<div class="paths">
<div data-path="console">

1. Open **Content** and pick **story**.
2. Choose the entry's title to open it.
3. Change **Title** to `Hello again` and choose **Save**. The list of story entries opens.
4. Choose `Hello again` to open the entry again, then choose **History**. The button shows the
   number of versions, such as **History (2)**.

The **Revision history** panel opens beside the entry and lists the new version first.
Each row shows when it was saved and the fields it holds. Saving the same title again adds
no version.

![History is kept for Story for 90 days and 20 versions, an entry's title is changed and saved, and its History panel lists the new version.](./media/content-history-keep-story.mp4)

</div>
<div data-path="api">

Put the entry's id in `ENTRY_ID`. It is the `id` in the answer that created the entry. The
console also shows it under the entry's title.

```bash
curl -X PUT http://localhost:3001/api/admin/content/$ENTRY_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello again"}'

curl http://localhost:3001/api/admin/content/$ENTRY_ID/revisions \
  -H "Authorization: Bearer $TOKEN"
```

The first call answers with the whole entry. The second lists the versions newest first.
Here are the fields this step is about:

```json
{
  "data": [
    { "revision_num": 2, "title": "Hello again", "action": "updated", "source": "console" },
    { "revision_num": 1, "title": "Hello", "action": "created", "source": "console" }
  ],
  "total_count": 2,
  "limit": 50,
  "offset": 0,
  "hidden_older": 0,
  "window_days": null,
  "history_enabled": true
}
```

`history_enabled` says the entry's type records new versions. `action` says what each
version did. `source` is `console`, because the Admin API records its writes as the console
does. Each version also carries its `id`, `entry_id`, `tenant_id`, `body`, `meta`, `status`,
`change_note`, `created_by` and `created_at`. Sending the same title again adds no version.

</div>
</div>

**4. See what history takes.**

<div class="paths">
<div data-path="console">

On **Settings > Content history**, **Storage** shows four figures:

- **Stored** is what the versions take.
- **As full copies** is what the same versions would take if each were stored whole.
- **Versions** counts the versions, with the time of the oldest.
- **Earlier revisions** counts the revisions recorded before your instance stored history
  this way.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/content/history/usage \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"commits": 4, "objects": 2, "stored_bytes": 896, "logical_bytes": 522, "legacy_rows": 0, "legacy_bytes": 0, "oldest_at": "2026-12-17T17:11:49.834241Z"}
```

- `commits` counts versions, and `oldest_at` is the time of the oldest one.
- `stored_bytes` is what the versions take, and `logical_bytes` is what they would take as
  full copies.
- `objects` counts the field values stored apart from the versions that point at them.
- `legacy_rows` and `legacy_bytes` count the revisions recorded before your instance stored
  history this way. Retention removes those too.

</div>
</div>

On a few short entries, as here, the stored size can be larger than the full copies. The
saving shows on long entries that change a little at a time.

## Retention

Retention decides how long versions are kept. Each tenant sets it in the console or with
`PUT /api/admin/content/history/settings`. A value of `0` means no limit.

| You want | Set |
|---|---|
| Keep every version forever | `keep_days` `0` and `keep_versions` `0` |
| Keep 90 days | `keep_days` `90` |
| Keep the last 20 versions of each entry | `keep_versions` `20` |
| Both | `keep_days` `90` and `keep_versions` `20`. A version is removed once it breaks either limit |

`activity_keep_days` does the same for the activity log. Retention past 30 days is allowed
on every install. Reading versions older than 30 days needs `content-pro`, as
[below](#how-far-back-you-can-read).

Retention never removes:

- The newest version of an entry, whatever its age.
- Any version of an entry that an unfinished release or a pending scheduled change names.
- A version written by a person an active [legal hold](audit-log.md#retention-policies-and-legal-holds)
  names, whichever tenant the hold was set in.
- Any version of an entry an active legal hold names.

A legal hold can cover the tenant's content as a whole. Such a hold names no actor and no
single resource id, and its resource type is empty or `content_entry`. It can still be
limited to an action or a time window. While one is active, retention deletes nothing in the
tenant, neither versions nor activity rows, and the daily run skips the tenant.

Retention runs on its own a minute after the engine starts and then every 24 hours. When you
run several engines, one runs it at a time. It also covers a tenant whose history is now
off, with that tenant's last retention values. It covers the revisions recorded before your
instance stored history this way too.

### Prune now

Prune now runs retention for your tenant at once, instead of waiting for the daily run.

<div class="paths">
<div data-path="console">

On **Settings > Content history**, under **Storage**, choose **Prune now**. The page says
how many versions, earlier revisions and activity rows it removed. A long run says how many
so far, and that pruning continues in the background.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/history/prune \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

It answers what it removed. Here nothing was old enough to remove:

```json
{"activity_rows": 0, "commits": 0, "done": true, "legacy_rows": 0}
```

`commits` counts the versions removed, and `activity_rows` the activity rows removed.
`legacy_rows` counts the revisions removed that were recorded before your instance stored
history this way.

</div>
</div>

`200` with `"done": true` means the run finished. A run that takes longer than about ten
seconds answers `202` with `"done": false` and the counts so far, and keeps going in the
background. Read the usage again later to see the result. A second prune while one runs
answers `409`. So does a prune while a legal hold covers the tenant's content as a whole, and
it deletes nothing.

### Delete one content type's history

Deleting one content type's history removes every stored version of that type. The entries
stay as they are. The deleted versions cannot be recovered.

<div class="paths">
<div data-path="console">

1. On **Settings > Content history**, under **Storage**, pick the type in **Content type**.
2. Choose **Delete history**.
3. The dialog asks **Delete every version of** the type. Choose **Delete** to confirm.

A notice says how many versions it deleted. When a legal hold kept some versions, the page
says how many.

</div>
<div data-path="api">

```bash
curl -X DELETE "http://localhost:3001/api/admin/content/history?schema=story" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"commits": 2, "held": 0}
```

`commits` counts the versions deleted, and `held` counts the versions a legal hold kept.

</div>
</div>

Versions a legal hold kept stay until the hold is lifted. The delete is recorded in the
activity log. While a legal hold covers the tenant's content as a whole, the delete removes
nothing and answers `409`.

## Compare and restore versions

To bring back an earlier version in the console:

1. Open the entry and choose **History**. The **Revision history** panel lists its versions.
2. Choose the version you want. A **Restore** button appears under it.
3. Choose **Restore**. When the entry holds unsaved changes, a dialog warns that they are
   lost. Choose **Restore** again to confirm.

A notice reads **Revision 2 restored.**, with the number of the version you chose.

The Admin API has three routes for this:

- `GET /api/admin/content/{id}/revisions` lists the versions.
- `GET /api/admin/content/{id}/diff?from=1&to=3` compares two.
- `POST /api/admin/content/{id}/rollback` restores one.

A restore takes the old version's title, body, meta and status. It is recorded as a new
version when history is on.
[Content lifecycle](content-lifecycle.md#compare-and-roll-back-revisions) covers each route.

The Content API keeps its own versions of an entry, each taken before an update when history
is on for the type. `GET /api/v1/content/{schema}/{id}/revisions` lists them and
`PUT /api/v1/content/{schema}/{id}/revisions/{rev_id}/restore` writes one back. The list is
empty when the type has no stored versions.

### How far back you can read

Without `content-pro`, you list, read, compare and restore the versions of the last 30 days.
You also read the newest version of each entry, whatever its age. Older versions are kept
for as long as your retention says:

- The list leaves them out. `hidden_older` counts them and `window_days` is `30`.
- Reading, comparing or restoring one answers `402` with `"error": "payment_required"` and
  `"feature": "feature:content-pro"`.

With `content-pro`, every kept version reads at once and `window_days` is `null`. A license
that lapses deletes nothing.

## Activity log

The activity log records each change to an entry: who made it, when, the content type and
entry, the action, the source and the names of the fields that changed. A row names the
version history recorded for that change, when there is one. Activity runs on its own,
apart from history, so it can stay on while history is off. It is on by default.

| Field | Values |
|---|---|
| `action` | `created`, `updated`, `published`, `unpublished`, `deleted`, `rollback`, `scheduled_publish`, `scheduled_unpublish`, and `history_settings` and `history_deleted` for the settings |
| `source` | Where the change came from. See the list below |
| `actor_id`, `actor_email` | Who made the change, or `null` when no one is known |
| `actor_kind` | How the writer signed in: `user` for a session, `admin_token` or `api_key`. `null` when the writer is unknown |
| `fields` | The names of the fields that changed |
| `revision_num` | The version history recorded, or `null` |

Each row also carries its `id`, `tenant_id`, `schema_name`, `entry_id`, `entry_title`,
`entry_exists` and `created_at`.

The `source` values:

- `console` for the console and the Admin API.
- `api` for the Content API, and for a status change another feature makes through it, such
  as an approval.
- `graphql` and `grpc`.
- `bulk-import` for a bulk import's direct writes.
- `import` for an entry another feature saves through the content screens' writer.
- `flow`, `release` and `schedule`.
- `backfill` for an entry the content screens picked up after another writer created it.

Who a row names:

- A change from the console or with a session names that person.
- A change with an [admin token](../how-to/admin-tokens.md) names the token's owner.
- A change with an [API key](api-keys.md) names the key's id. `actor_email` is `null`
  because no account matches it.
- A change a flow makes names no person yet. Its `source` is `flow`.

`actor_email` names an account of the row's tenant. An account that belongs to no tenant,
such as the first admin an install creates, reads `null` there. The super admin route below
names it.

`deleted` is a delete of the entry. Archiving an entry records `updated`, with `status` in
`fields`. A delete recorded before the upgrade is stored as `archived`. The activity routes
answer it as `deleted`, so `action=deleted` finds both. Rows recorded before the upgrade
have a `null` `actor_kind` and keep their `actor_id`.

A change to the history settings and a history delete are always recorded, even with
activity off. Turning activity off stops every other row.

<div class="paths">
<div data-path="console">

Open **Insight > Content activity**. The table shows **When**, **Who**, **Entry**, **Type**,
**Action**, **Source**, **Changed fields** and **Version**, newest first. Narrow it with the
filters above the table and choose **Apply**. A super admin also sees a **Tenant** column and
a tenant filter that starts on **All tenants**. A change to the settings or a history delete
names no entry, so its row shows a short id of zeros under **Entry**, and its action reads
`history_settings` or `history_deleted`.

</div>
<div data-path="api">

Read the log with `GET /api/admin/content/activity`. It takes these query parameters:

- `schema`, `entry_id`, `actor`, `action` and `source` filter the rows.
- `from` (inclusive) and `to` (exclusive) are RFC 3339 times.
- `limit` and `offset` page the list.

An `admin` or `super_admin` reads it, and so does an admin token with the `content:read`
grant.

```bash
curl "http://localhost:3001/api/admin/content/activity?schema=story&action=updated&limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the rows newest first:

```json
{
  "data": [
    {
      "id": "ac7e98c6-439b-4b52-9586-d95c928a4202",
      "tenant_id": "default",
      "schema_name": "story",
      "entry_id": "291b28fc-4086-4e6b-900a-0e11b1e8a123",
      "entry_title": "Hello again",
      "entry_exists": true,
      "action": "updated",
      "source": "console",
      "fields": ["title"],
      "actor_id": "59086821-48e8-48e8-bc9b-ed367570f029",
      "actor_kind": "user",
      "actor_email": null,
      "revision_num": 2,
      "created_at": "2026-12-17T16:26:45.339587Z"
    }
  ],
  "limit": 20,
  "offset": 0,
  "total_count": 1
}
```

Here the first admin made the change, so `actor_email` is `null` on this route.

A super admin reads every tenant's activity with `GET /api/admin/content/activity/all`. It
takes the same filters plus `tenant_id`. Leave `tenant_id` empty for every tenant.

</div>
</div>

With [PII masking](pii-masking.md) on, an admin reads `actor_email` masked. A super admin
reads it in full on both routes, and the masking access log records each of those reads.

The audit log, when your license carries `audit`, keeps receiving its own record of each
create, update and delete, and of each change to these settings.

### Follow one entry or one person

Narrow the log to the changes of one entry, or of one person, to answer who changed it.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Content activity**. The line under the title counts the changes,
   such as **151 changes**, and the table shows 50 a page.
2. In the **Entry** column, choose the entry's title. The table keeps that entry's rows,
   and a line above it reads **Changes to entry** with the start of the entry's id.
3. In the **Who** column, choose a person. The table keeps that person's rows, and the line
   adds **Changes by** with the start of their id. Both narrowings now apply.
4. Choose **Version** on a row, such as **Version 3**, to open the entry it changed.
5. Choose **Clear filters** to see every change again.

![Content activity is narrowed to one entry, then to one person.](./media/content-history-follow.mp4)

![Content activity narrowed to the Leave policy entry: four rows from Created to Published, each with a Version link.](images/features-content-history-activity.png)

The filters above the table keep these narrowings when you choose **Apply**. With **Action**
set to **Updated**, the entry's four rows became its two updates. The narrowed view lives in
the page address, so you can keep it as a link.

**Who** shows the person's email address, or the start of their id when no account of the
tenant matches. With PII masking on, an admin reads `[redacted-email]` there. A change made
with an API key reads **API key** with the start of the key's id. A change made with an
admin token adds **through an admin token** under the name.

**Version** is a link only when the change recorded a version and the entry still exists.
A super admin reads every tenant's rows, so their **Version** cells link nowhere.

</div>
<div data-path="api">

Put the entry's id in `ENTRY_ID`, and the `actor_id` of a row in `ACTOR_ID`.

```bash
curl "http://localhost:3001/api/admin/content/activity?entry_id=$ENTRY_ID" \
  -H "Authorization: Bearer $TOKEN"

curl "http://localhost:3001/api/admin/content/activity?actor=$ACTOR_ID" \
  -H "Authorization: Bearer $TOKEN"
```

The first call lists the entry's changes newest first. For an entry created, edited twice
and published, `total_count` is `4` and the rows carry `revision_num` `4`, `3`, `2` and `1`.
The second call lists every change that person made, across every entry. Send both
parameters to narrow to one person's changes to one entry. An `entry_id` that is not a UUID
answers `400` with `entry_id must be a UUID`.

</div>
</div>

## Upgrade and downgrade

Upgrading adds history's storage beside what your database holds and rewrites nothing, so
it runs quickly on a large database. The revisions your instance kept before stay readable
and restorable. They list in order with the new versions, and the same retention prunes
them.

There is no downgrade to an engine from before content history. An earlier engine refuses to
start on a database this release has upgraded, rather than run on data it cannot delete. The
way back is the backup you took before the upgrade. Back up your database before you
upgrade, as for every release.

## Routes

| Method | Path | Does | Who |
|---|---|---|---|
| `GET` | `/api/admin/content/history/settings` | The tenant's settings, what the environment locks, and the environment defaults | `admin`, signed-in session |
| `PUT` | `/api/admin/content/history/settings` | Change them. A field you leave out keeps its value | `admin`, signed-in session |
| `GET` | `/api/admin/content/history/usage` | What the tenant's history stores | `admin`, or `content:read` |
| `POST` | `/api/admin/content/history/prune` | Run retention for the tenant now | `admin`, signed-in session |
| `DELETE` | `/api/admin/content/history?schema=<name>` | Delete every version of one content type | `admin`, signed-in session |
| `GET` | `/api/admin/content/activity` | The tenant's activity | `admin`, or `content:read` |
| `GET` | `/api/admin/content/activity/all` | Every tenant's activity, or one tenant's with `tenant_id` | `super_admin` |

`admin` here also means `super_admin`.

## Errors

| Status | Message |
|---|---|
| `400` | `invalid JSON body` |
| `400` | `entry_id must be a UUID`, `actor must be a UUID`, `from must be an RFC 3339 time`, `to must be an RFC 3339 time` |
| `402` | `payment_required`, naming `feature:content-pro`, for a version older than 30 days without `content-pro` |
| `403` | `the admin role is required` on the settings, prune and delete routes |
| `403` | `super_admin required` on `/api/admin/content/activity/all` |
| `409` | `history_mode is locked by the engine's CONTENT_HISTORY setting` or `activity_enabled is locked by the engine's CONTENT_ACTIVITY setting` |
| `409` | `a history prune is already running`, while another prune runs for the tenant |
| `409` | `a legal hold covers this tenant's content, so history was not pruned`, or `so history was not deleted` on the delete |
| `422` | `history_mode must be off, all or selected` |
| `422` | `schemas holds too many names`, `each content type name is between 1 and 255 characters` |
| `422` | `keep_days must be between 0 and 36500`, `keep_versions must be between 0 and 1000000`, `activity_keep_days must be between 0 and 36500` |
| `422` | `schema is required and at most 255 characters` on the delete |
| `503` | `failed to prune history`, `failed to delete history`, `failed to save history settings` and the other `failed to` messages, when the database fails |
| `503` | `legal hold status is unavailable, so history was not pruned`, or `so history was not deleted` on the delete |

## Related

- [Content lifecycle](content-lifecycle.md): statuses, revisions, comparing and rolling back
  over the Admin API.
- [Drafts and publishing](../guides/user/drafts-and-publishing.md): the history panel in
  the console.
- [Audit log](audit-log.md): the instance-wide record, and legal holds.
