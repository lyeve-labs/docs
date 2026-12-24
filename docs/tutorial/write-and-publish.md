---
title: "4. Write and publish"
description: "Write trips and stops in LyEve Console or over the Content API, publish and unpublish them, restore an earlier version and discuss an entry."
sidebar:
  order: 4
covers:
  console:
    - "/admin/content"
    - "/admin/content/[schema]"
    - "/admin/content/[schema]/new"
    - "/admin/content/[schema]/[id]"
    - "/admin/settings/content-history"
  api:
    - "GET /api/admin/content/history/settings"
    - "PUT /api/admin/content/history/settings"
    - "GET /api/admin/content/history/usage"
    - "POST /api/admin/content/history/prune"
    - "POST /api/v1/content/{schema}"
    - "GET /api/v1/content/{schema}"
    - "PUT /api/v1/content/{schema}/{id}/publish"
    - "PUT /api/v1/content/{schema}/{id}/unpublish"
    - "GET /api/v1/content/{schema}/{id}/revisions"
    - "PUT /api/v1/content/{schema}/{id}/revisions/{rev_id}/restore"
verified:
  engine: v0.69.2
  console: v0.35.2
---

In this lesson you write the first trip of the travel guide and its stops, publish it, and
bring back an earlier version. You need the `trip` and `trip_stop` content types from
[lesson 3](model-content.md), with drafts turned on for `trip`. The API steps need the session
token from lesson 1's sign-in in `TOKEN`.

## Keep earlier versions

> **Included free** on every install. Reading versions older than 30 days needs a license with
> the `content-pro` feature.

Turn history on before you write, so every change to a trip keeps a version.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Content history** in the sidebar.
2. Under **History**, set **Keep versions for** to **Selected types**.
3. In **Content types that keep history**, tick **Trip** and **Trip stop**.
4. Keep **Keep each version for** at **Forever** and **Keep at most, per entry** at
   **Unlimited**. To set a limit, choose **A number of days** or **A number of versions** and
   enter the number.
5. Under **Activity**, keep **Record who changed which entry** at **On**. Lesson 8 reads it.
6. Choose **Save**. The console says **Content history settings saved.**, and **Last changed**
   appears beside **Save**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"history_mode": "selected", "schemas": ["trip", "trip_stop"], "keep_days": 0, "keep_versions": 0}'
```

The answer is `200` with the settings. A `keep_days` or `keep_versions` of `0` sets no limit.
`GET` on the same route reads the settings back.

</div>
</div>

![Content history with Selected types chosen, Trip and Trip stop ticked, the retention left at Forever and Unlimited, and Activity on.](./images/write-and-publish-history-settings.png)

**Storage** below the settings says how much the stored versions take, which
`GET /api/admin/content/history/usage` also answers. **Prune now** runs the daily retention at
once (`POST /api/admin/content/history/prune`). The route answers `200` with `"done": true`
when it finished, or `202` with the counts so far while it goes on in the background.
**Delete history** removes every stored version of the type you pick in **Content type**, and
leaves its entries as they are. [Content history](../features/content-history.md) explains what
retention keeps.

## Find a content type

> **Included free** on every install.

Open **Content** in the sidebar. It lists every content type with its **Rows**, **Fields**,
**Relations**, **Last change** and **Options**. Choose the **Content type**, **Rows**,
**Fields** or **Last change** heading to sort by it, and choose it again to reverse the order. **Find a content type** narrows the list by name. The
chips beside it keep **All**, **With rows**, **Empty**, **Draft and publish**, **Localized** or
**Soft delete** types. When some types have no entries, **Hide them** hides those. The buttons
at the top lead to **Releases**, **Activity** and **Schema builder**.

![The Content screen filtered to trip, listing Trip and Trip stop with their row, field and relation counts.](./images/write-and-publish-content-list.png)

Choose **Trip** to see its entries. **Search entries** searches them. The status control shows
**All**, **Draft**, **Published** or **Archived** entries, and it appears only on a type with
drafts. **Add filter** narrows the list by a field, and **Columns** picks the fields shown.

## Write a trip

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. In **Content** > **Trip**, choose **New entry**.
2. Enter `Portugal by train` in **Title**, `portugal-by-train` in **Slug** and a sentence in
   **Summary**.
3. In **Starts on**, choose **Choose a date**, move to May 2027 with **Next month**, and pick
   the 1st.
4. Enter `Portugal` in **Country**. Leave **Cover** empty until lesson 5.
5. Choose **Create**. The list opens, and the trip shows the status `draft`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "data": {
          "title": "Portugal by train",
          "slug": "portugal-by-train",
          "summary": "<p>Lisbon to Porto in a week, by rail.</p>",
          "starts_on": "2027-05-01",
          "country": "Portugal",
          "_status": "draft"
        }
      }'
```

The answer is `201` with the entry, and its `data` holds `"_status":"draft"`. An entry written
through the Content API is published unless its `data` names a `_status`. Keep its id for the
next steps:

```bash
export TRIP_ID="<the id from the answer>"
```

</div>
</div>

![A new trip is written: the title, slug, summary, start date and country are filled in, and after Create the trip is listed as a draft.](./media/write-and-publish-new-trip.mp4)

The form says that a new entry starts as a draft, which you publish from its page. Where
locales are set up, **New entry** also asks for the **Locale** of the entry. Lesson 8 adds a
second one.

## Add the stops

> **Included free** on every install.

| Name | Day | Notes |
|---|---|---|
| `Lisbon` | 1 | Trams and the river |
| `Sintra` | 2 | A day trip by train |
| `Porto` | 4 | The last stop |

<div class="paths">
<div data-path="console">

1. Open **Content** > **Trip stop** and choose **New entry**.
2. Enter `Lisbon` in **Name**, `1` in **Day** and the note in **Notes**.
3. In **Trip**, type `Portugal` and pick **Portugal by train** from the suggestions.
4. Choose **Create**. The list shows the stop with its trip. Add `Sintra` and `Porto` the same
   way.

</div>
<div data-path="api">

A relation field takes the other entry's id:

```bash
for stop in "Lisbon 1" "Sintra 2" "Porto 4"; do
  set -- $stop
  curl -X POST http://localhost:3002/api/v1/content/trip_stop \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"data": {"name": "'"$1"'", "day": '"$2"', "trip": "'"$TRIP_ID"'"}}'
done
```

Each answer is `201` and carries the link as `trip_id` under `data`.

</div>
</div>

![A stop is written: the name, day and notes are filled in, and typing in the Trip field offers Portugal by train, which is picked before Create.](./media/write-and-publish-stop-relation.mp4)

## Publish and unpublish

> **Included free** on every install.

A plain list from the Content API leaves drafts out. Publishing a trip puts it in the list.

<div class="paths">
<div data-path="console">

1. Open **Portugal by train** from **Content** > **Trip**. Its status reads `draft`.
2. Choose **Publish**. The status reads `published`, and the button turns into **Unpublish**.
3. To take it back, choose **Unpublish**. Publish it again before you go on.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3002/api/v1/content/trip/$TRIP_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`. Now a plain list returns the trip:

```bash
curl http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $TOKEN"
```

`PUT /api/v1/content/trip/$TRIP_ID/unpublish` takes it back to draft, and the same list
answers `[]` again. Publish it again before you go on. To list drafts, add
`?filters[_status]=draft` to the list, and pass `-g` to `curl` so it keeps the brackets.

</div>
</div>

![Publish is chosen on a draft trip, the status changes to published, and the trip shows as published in the list.](./media/write-and-publish-publish.mp4)

In the console only an admin or a super admin can publish. Over the Content API an editor can
publish too. **Publish** sends what is saved, so save your changes first. [Content lifecycle](../features/content-lifecycle.md) covers archiving,
scheduled publishing and publishing many entries at once.

## Restore an earlier version

> **Included free** on every install. Reading versions older than 30 days needs a license with
> the `content-pro` feature.

<div class="paths">
<div data-path="console">

1. Open the trip, change the **Title** to `Portugal by rail` and choose **Save**. The list
   opens with the new title.
2. Open the trip again and choose **History**. The count beside it says how many versions are
   kept. Creating, publishing, unpublishing and saving each keep one.
3. **Revision history** lists the versions, newest first. Each row shows when it was kept and
   the fields it holds. The top row is your save, so choose the row below it.
4. Choose **Restore**. The console names the revision it restored, as in
   **Revision 6 restored.**, and the title reads `Portugal by train` again. The restore is
   itself a new version.

</div>
<div data-path="api">

Change the title. A `PUT` keeps every field it does not name:

```bash
curl -X PUT http://localhost:3002/api/v1/content/trip/$TRIP_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Portugal by rail"}}'
```

List the versions. Each one holds an entry as it was before a change:

```bash
curl http://localhost:3002/api/v1/content/trip/$TRIP_ID/revisions \
  -H "Authorization: Bearer $TOKEN"
```

Pick the `id` of the revision whose `title` under `data` is `Portugal by train`, then restore
it:

```bash
curl -X PUT http://localhost:3002/api/v1/content/trip/$TRIP_ID/revisions/<rev_id>/restore \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the entry, titled `Portugal by train` again. The list now also holds
the `Portugal by rail` version the restore replaced.

</div>
</div>

![The trip's history panel opens, an earlier revision is picked, and Restore brings back the old title.](./media/write-and-publish-restore.mp4)

![The trip after the restore: the title reads Portugal by train again, History counts eight versions, and Revision history lists them newest first.](./images/write-and-publish-entry-history.png)

In the console a restore also brings back the status the version held, so restoring the
version before your save leaves the trip published. Over the Content API a restore keeps the trip's status. If the form
holds changes you have not saved, the console asks before it restores. A content type with
history off says **History is off for this type.** at the top of the entry, with **Turn it on
in settings**.

## Discuss an entry

> **Requires** a license with the `content-pro` feature.

Comment threads sit beside the entry, so a question about a trip stays with the trip. This is
a console task here, and [Editorial comments](../features/editorial-comments.md) shows the
routes behind it.

1. Open the trip. In the **Comments** card, write your question under **New thread**.
2. In **Mention**, pick the people to email about the thread. The list offers the accounts of
   the trip's tenant.
3. Choose **Comment**. The thread appears with your address, the time and the people
   mentioned, and the card heading counts it as open.
4. Choose **Reply** under the thread, write the answer and choose **Reply** again.
5. Choose **Resolve** once the question is settled. The thread leaves the **Open** view, and
   **Resolved** above the threads lists it. **Reopen** brings it back.

Without the license the card still lists the threads, and resolving and reopening still work.
Starting a thread or a reply is refused with a notice and a **View the license** button.

![A trip with the license: a new thread is written, a colleague is mentioned, and a reply follows.](./media/write-and-publish-comments-licensed.mp4)

The same editor holds three more cards that later lessons use: **Translations** in lesson 8,
and **Review** and **Release** in lesson 6.

## Next

- [5. Media](media.md): upload a cover photo for the trip.
- [Content lifecycle](../features/content-lifecycle.md): statuses, schedules, relations and
  bulk publishing.
- [Content history](../features/content-history.md): retention, restore and the activity log.
- [Editors](../guides/user/index.md): the console for people who write content every day.
