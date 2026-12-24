---
title: Content releases
description: "Group entries into a release and publish or unpublish them together, now or at a set time. If any entry fails, every entry is put back."
sidebar:
  order: 17
capability_of: content
covers:
  console: ["/admin/releases"]
  api:
    - "DELETE /api/admin/content/releases/{releaseID}"
    - "DELETE /api/admin/content/releases/{releaseID}/items/{entryID}"
    - "DELETE /api/admin/content/releases/{releaseID}/schedule"
    - "GET /api/admin/content/releases"
    - "GET /api/admin/content/releases/{releaseID}"
    - "GET /api/admin/content/releases/{releaseID}/conflicts"
    - "GET /api/admin/content/{id}"
    - "POST /api/admin/content"
    - "POST /api/admin/content/releases"
    - "POST /api/admin/content/releases/{releaseID}/cancel"
    - "POST /api/admin/content/releases/{releaseID}/items"
    - "POST /api/admin/content/releases/{releaseID}/publish"
    - "POST /api/admin/content/releases/{releaseID}/schedule"
    - "PUT /api/admin/content/releases/{releaseID}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `content-pro` feature. See [pricing](https://lyeve.com/pricing/).

A release is a named set of entries that change together. Use one for a launch:
the new product pages go live and the old ones go back to draft in one action.
Mark each entry `publish` or `unpublish`. Then publish the release now, or
schedule it for a set time. If any entry fails, every entry is put back where
it was.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **A product launch.** Publish the new pricing pages and unpublish the old
  ones at 09:00 on launch day, with nobody at a keyboard.
- **A campaign that ends.** Schedule a second release that takes every
  campaign page down at midnight.
- **A site section that must change at once.** A menu, its landing page and
  its articles go live together or not at all.
- **Spotting clashes before they happen.** A release is checked against every
  other schedule that would move its entries, and refused with the list.
:::

:::note[Use something else when]
- One entry has to publish or unpublish at a set time. An entry's own schedule
  does that for free. See [Content lifecycle](content-lifecycle.md).
- Entries need sign-off before they go live.
  [Editorial review](editorial-review.md) adds stages and approvals.
:::

## How it works

A release changes its entries in two stages:

| Stage | What happens |
|---|---|
| In the console and the Admin API | Every entry changes status in one transaction. Either all of them show the new status or none does. |
| In what the Content API and GraphQL serve | The entries follow one at a time, usually within seconds. During that window a reader can see some entries changed and others not yet. |

- If an entry fails in the second stage, every entry is put back where it was.
  That holds in the console, in the Admin API and in what the APIs serve. The
  release is marked `failed` with the reason. You can fix it and publish again.
- An entry someone changed again after the release started is left as they left
  it.
- If the instance stops partway, the release finishes going out a few minutes
  after it starts again.
- Each entry that changes gets a row in the content activity log while that
  log is on. It also gets a revision when [content history](content-history.md)
  is on for its content type.
- Each entry sends the same event a single publish sends, so webhooks, flows and
  search see every entry. A release that fails sends no events.

A release moves through these states:

| Status | Meaning |
|---|---|
| `draft` | Being built. Entries can be added and removed. |
| `scheduled` | Goes out at `scheduled_at`. |
| `publishing` | Going out now. |
| `published` | Gone out. Each item carries its `previous_status` and its `outcome`. |
| `failed` | Nothing changed, because every entry was put back. `failure_reason` says why. The API can still edit it, schedule it or publish it again. See [Fix a failed release](#fix-a-failed-release). |
| `canceled` | Canceled before it went out. |

When a release goes out, each item gets an `outcome`:

| `outcome` | Meaning |
|---|---|
| `applied` | The entry changed status. |
| `unchanged` | The entry already had the status the release asked for. |
| `skipped` | The entry was deleted after it was added to the release. |
| `skipped_no_drafts` | The entry was marked `unpublish`, but its content type has no draft and publish, so it was left as it is. |
| `refused` | A hook on the entry's content type refused the change. The rest of the release still went out. |
| `reverted` | The release failed, and the entry was put back. |

## Try it

You need an install whose license carries `content-pro`.

- For the console steps, sign in to LyEve Console as an `admin` or `super_admin`.
- For the API steps, put a token in `TOKEN`. The [quickstart](../getting-started/quickstart.md)
  shows how to get one.

You also need the `story` content type, with draft and publish on. Create it as in step 1 of
[Content lifecycle](content-lifecycle.md#try-it).

**1. Create two draft entries.**

<div class="paths">
<div data-path="console">

1. Open **Content** and choose the **story** content type.
2. Choose **New entry**.
3. Enter `Page A` in **Title** and choose **Create**.
4. Create a second entry the same way, with the title `Page B`.

The **story** list shows both entries. Their **Status** column reads `draft`.

</div>
<div data-path="api">

Each command creates one entry and saves its `id` in a variable. The commands use
[jq](https://jqlang.org/) to read the `id`.

```bash
PAGE_A=$(curl -s -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "story", "slug": "page-a", "title": "Page A", "body": {"title": "Page A"}}' | jq -r .id)
PAGE_B=$(curl -s -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "story", "slug": "page-b", "title": "Page B", "body": {"title": "Page B"}}' | jq -r .id)
echo "$PAGE_A $PAGE_B"
```

The last line prints the two ids.

</div>
</div>

**2. Build a release that publishes both.**

<div class="paths">
<div data-path="console">

1. Open **Delivery > Releases** and choose **New release**.
2. Enter `Spring launch` in **Name** and choose **Create**. The release's page opens.
3. Choose **Include entry**. The **Include an entry** drawer opens.
4. Open the **Entry** list and pick **Page A**. You can type part of the title to find it.
5. Keep **Publish it** under **When the release publishes**, and choose **Include**.
6. Include **Page B** the same way.

The page confirms **Entry added to the release.** after each one. **Entries (2)** lists
both entries, and their **Does** column reads **Publishes**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/releases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Spring launch", "items": [{"entry_id": "'"$PAGE_A"'", "action": "publish"}, {"entry_id": "'"$PAGE_B"'", "action": "publish"}]}'
```

The answer is `201` with the new release. These are its main fields:

```json
{"id":"0d93b5f2-7702-4670-a890-68ab6e62a208","tenant_id":"default","name":"Spring launch","description":"","status":"draft","item_count":2}
```

The answer also carries who created the release and when, and lists each entry under
`items`. Copy the `id` from your answer into `RELEASE_ID`.

</div>
</div>

**3. Publish it now.**

<div class="paths">
<div data-path="console">

1. Choose **Publish now**. A dialog asks **Publish release Spring launch now?**
2. Choose **Publish now** in the dialog.

The page reads **Release published.** The status badge reads **Published**, and the
**Outcome** column reads `applied` for both entries.

![A release named Spring launch takes in Page A and Page B, Publish now publishes it, and both entries read applied.](./media/content-releases-publish.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the release with `"status": "published"`. Each item reports the status its
entry had before (`previous_status`) and what happened to it (`outcome`):

```json
{"status":"published","published_at":"2026-12-19T06:29:04.476445Z","item_count":2,"items":[{"entry_id":"7b615c67-f4b8-4c94-a522-f9b7313d3de5","action":"publish","previous_status":"draft","outcome":"applied"},{"entry_id":"8fccad32-84c7-4a7c-9afe-25bf718a7c36","action":"publish","previous_status":"draft","outcome":"applied"}]}
```

Both entries now read `"status": "published"` on `GET /api/admin/content/{id}`.

</div>
</div>

**4. Build and publish a second release that takes Page A down.**

<div class="paths">
<div data-path="console">

1. In **Delivery > Releases**, create a release named `Retire page A`.
2. Choose **Include entry** and pick **Page A** under **Entry**.
3. Choose **Unpublish it** under **When the release publishes**, then choose **Include**.
   The **Does** column reads **Unpublishes**.
4. Choose **Publish now**, then **Publish now** in the dialog.

![A release named Retire page A is set to unpublish Page A and published at once, which takes the page down.](./media/content-releases-retire.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/releases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Retire page A", "items": [{"entry_id": "'"$PAGE_A"'", "action": "unpublish"}]}'
```

Copy the new release's `id` into `RELEASE_ID`. Then publish it with the command from
step 3. Its item reports `"previous_status": "published"` and `"outcome": "applied"`.

</div>
</div>

Page A is a draft again, and the Content API no longer serves it.

**5. See a conflict.** Build two more releases that each hold Page B. Schedule one of them,
then look at the other.

<div class="paths">
<div data-path="console">

1. Create two releases as in step 2, and include **Page B** in each.
2. Open the first one. Under **Schedule**, open the **Publish at** calendar, which reads
   **Choose a date**, and pick a future day.
3. Type the hour and the minute beside the date, then choose **Schedule**. The card reads
   **Goes out** with the time in UTC, and **Unschedule** appears beside it.
4. Open the second release. Its **Conflicts** card reads **1 conflict stops this release
   from publishing.**

The card names Page B, marks it **Blocks** and says **Another scheduled release also moves
it.** **Open the other release** links to the first release. **Publish now** and
**Schedule** stay off on the second release until you take Page B out of one of the two.

</div>
<div data-path="api">

Create the two releases. Run this twice. Copy the first answer's `id` into `OTHER_RELEASE_ID`
and the second one's into `THIRD_RELEASE_ID`:

```bash
curl -X POST http://localhost:3001/api/admin/content/releases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Page B release", "items": [{"entry_id": "'"$PAGE_B"'", "action": "publish"}]}'
```

Schedule the first one:

```bash
curl -X POST http://localhost:3001/api/admin/content/releases/$OTHER_RELEASE_ID/schedule \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"publish_at": "2027-11-01T09:00:00Z"}'
```

Then read the second one's conflicts:

```bash
curl http://localhost:3001/api/admin/content/releases/$THIRD_RELEASE_ID/conflicts \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[{"entry_id":"8fccad32-84c7-4a7c-9afe-25bf718a7c36","kind":"other_release","at":"2027-11-01T09:00:00Z","release_id":"9346a494-f123-457d-b2a2-8f414b5ad241","detail":"another scheduled release moves the entry"}]}
```

`entry_id` is Page B, and `release_id` is the first release. Scheduling or publishing the
second one answers `409` until you take Page B out of one of them.

</div>
</div>

![The Spring launch release, scheduled to go out on March 1, 2027 at 09:00 UTC. It unpublishes Winter catalog and publishes Spring catalog and Spring pricing, with Publish now, Cancel release and Unschedule.](images/content-releases.png)

## Build a release

`name` is required, at most 255 characters. `description` is optional, at most 4,096
characters. A release holds up to 500 entries.

<div class="paths">
<div data-path="console">

- **Include entry** lists the 200 most recently changed entries, grouped by content type.
  Type a title, slug or ID to find one.
- Add an older entry from its own page. On the entry's **Release** card, pick a
  **Release**, pick **When it goes out**, and choose **Add to release**.
- The **X** at the end of an entry's row takes the entry out. The page confirms **Entry
  removed from the release.**
- To change what an entry does, remove it and include it again.
- **Edit** changes the **Name** and the **Description**.

</div>
<div data-path="api">

`items` is optional when you create a release. This adds an entry later. For an entry already
in the release, it changes the action:

```bash
curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/items \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entry_id": "'"$ANOTHER"'", "action": "publish"}'
```

`DELETE .../items/{entryID}` takes an entry out, and `PUT .../{id}` changes `name` or
`description`.

</div>
</div>

The console offers **Edit**, **Include entry** and the **X** on each row only while the release
is a draft or scheduled. **Schedule** shows on a draft, and a scheduled release shows
**Unschedule** in its place. A published, failed or canceled release shows only **Delete**.
The API also changes a `failed` release. An entry whose content type has no draft and publish
cannot be added with `unpublish`.

## Find a release

The list shows every release, newest first. Narrow it to one status to find the release you
want.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Releases**.
2. Choose a status chip above the list: **All**, **Draft**, **Scheduled**, **Published**,
   **Failed** or **Canceled**.

The list shows only the releases in that status. The address keeps the chip, such as
`/admin/releases?status=scheduled`, so you can bookmark a filtered list. When nothing
matches, the page reads **No releases match these filters**. **Clear filters** brings back
the whole list.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/content/releases?status=scheduled" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the scheduled releases under `data`, with `total_count`, `limit` and
`offset`. The list shows 50 releases unless you set `limit`. A status the engine does not
know answers `400` with `unknown release status`.

To find the releases that hold one entry, add `?entry_id=` with the entry's id. The answer
repeats `entry_id` beside `total_count`, `limit` and `offset`. An id that is not a UUID
answers `400` with `invalid query parameter: entry_id`.

</div>
</div>

![The Releases list with the Scheduled chip chosen. It shows one release, Partner launch, with 2 entries, going out on 2027-04-06 at 09:00 UTC.](images/features-content-releases-scheduled.png)

Each row of the list shows:

| Column | What it shows |
|---|---|
| **Name** | The release's name. It opens the release. A failed release shows its reason in red under the name. |
| **Status** | The release's status, as in the table under [How it works](#how-it-works). |
| **Entries** | How many entries the release holds. |
| **Goes out** | When it went out, or when it is scheduled to. A release with neither reads **Not scheduled**. |
| **Updated** | When the release last changed. |

The console shows every time in UTC, and lists 50 releases a page.

## Schedule it

<div class="paths">
<div data-path="console">

1. Open a draft release.
2. Under **Schedule**, open the **Publish at** calendar, which reads **Choose a date**, and
   pick the day.
3. Type the hour and the minute beside it, in your local time.
4. Choose **Schedule**.

The page confirms **Release scheduled.** The card shows the time in UTC.

- **Unschedule** returns the release to draft.
- **Cancel release** cancels it before it goes out.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/schedule \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"publish_at": "2027-11-01T09:00:00Z"}'
```

The release reports the time as `scheduled_at`. `DELETE .../schedule` returns a scheduled
release to draft. `POST .../cancel` cancels it before it goes out.

</div>
</div>

The time must be in the future. Scheduling a `failed` release clears its `failure_reason`.

## Fix a failed release

A failed release changed nothing, because every entry was put back. In the console, the
release's page shows **The release did not publish** with the reason, and offers only
**Delete**. The **Failed** chip on the list finds every failed release.

To send it again, use the API:

1. Fix the cause the reason names.
2. Change its entries if you need to, with `POST .../items` and `DELETE .../items/{entryID}`
   as in [Build a release](#build-a-release).
3. Publish it now with `POST .../publish`, as in step 3 of [Try it](#try-it). Or schedule it
   with `POST .../schedule`, as in [Schedule it](#schedule-it).

Scheduling it clears `failure_reason` and sets its status to `scheduled`. From there the
console offers every control again.

## Conflicts

Before a release is scheduled or published, it is checked against anything else
that would move its entries. Each one is a conflict:

| `kind` | Meaning |
|---|---|
| `entry_schedule` | The entry has its own publish or unpublish date. |
| `scheduled_transition` | A scheduled status change is pending on the entry. |
| `other_release` | Another scheduled release holds the same entry. |
| `entry_missing` | The entry was deleted after it was added. It is skipped and does not block. |

Any conflict but `entry_missing` refuses the request with `409`:

```json
{
  "error": "the release has conflicts with other schedules",
  "conflicts": [
    {"entry_id": "8fccad32-84c7-4a7c-9afe-25bf718a7c36", "kind": "other_release", "at": "2027-11-01T09:00:00Z", "release_id": "9346a494-f123-457d-b2a2-8f414b5ad241", "detail": "another scheduled release moves the entry"}
  ]
}
```

`GET .../conflicts` lists them at any time, so you can clear them first.

## If the license lapses

Reading, canceling and deleting releases stay free, so a lapse never locks you
out of releases you already have. A release you scheduled while licensed still
goes out at its time. Building, changing, scheduling and publishing need
`content-pro` again.

## Routes

Every route needs the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) can call the read routes with the
`content:read` grant and the others with `content:write`.

<details>
<summary>Release routes</summary>

| Method | Path | Purpose | Needs `content-pro` |
|---|---|---|---|
| `GET` | `/api/admin/content/releases` | List releases, newest first. Filter with `?status=` and `?entry_id=`, page with `limit` and `offset`. | No |
| `POST` | `/api/admin/content/releases` | Create a release. Answers `201`. | Yes |
| `GET` | `/api/admin/content/releases/{id}` | A release with its entries. | No |
| `PUT` | `/api/admin/content/releases/{id}` | Change `name` or `description`. | Yes |
| `DELETE` | `/api/admin/content/releases/{id}` | Delete a release. Its entries keep their status. Answers `204`. | No |
| `POST` | `/api/admin/content/releases/{id}/items` | Add an entry or change its action. | Yes |
| `DELETE` | `/api/admin/content/releases/{id}/items/{entryID}` | Take an entry out. | Yes |
| `GET` | `/api/admin/content/releases/{id}/conflicts` | What else would move the entries. | No |
| `POST` | `/api/admin/content/releases/{id}/schedule` | Schedule it. | Yes |
| `DELETE` | `/api/admin/content/releases/{id}/schedule` | Return it to draft. | Yes |
| `POST` | `/api/admin/content/releases/{id}/publish` | Publish it now. | Yes |
| `POST` | `/api/admin/content/releases/{id}/cancel` | Cancel it before it goes out. | No |

</details>

## Errors

The ones you are most likely to meet:

- `409` with `conflicts` when another schedule would move an entry. See
  [Conflicts](#conflicts).
- `400` with `the release has no entries` when you publish an empty release.
- `402` when the license does not carry `content-pro`.

<details>
<summary>Every error the release routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON body` | The body does not parse. |
| `400` | `validation failed on field ...` | A field is too long, or a create lists more than 500 items. `fields` names each one. |
| `400` | `unknown release status` | `?status=` names no status above. |
| `400` | `invalid query parameter: entry_id` | `?entry_id=` is not a UUID. |
| `400` | `publish_at is required`, `publish_at must be in the future` | The schedule time is missing or has passed. |
| `400` | `the release has no entries` | Add an entry before you publish or schedule. |
| `400` | `a release holds at most 500 entries` | Split it into two releases. |
| `400` | `an entry in the release does not exist` | Check the `entry_id`. |
| `402` | `payment_required`, naming `feature:content-pro` | A write that needs `content-pro`. |
| `403` | `permission denied`, `insufficient scope`, `content type not allowed for this credential` | Your role or token may not change entries of that content type. |
| `404` | `release not found` | No release with that id in your tenant. |
| `409` | `the release has conflicts with other schedules` | See [Conflicts](#conflicts). |
| `409` | `the release has already gone out or was canceled` | Only a draft, scheduled or failed release changes. |
| `409` | `the release is being published` | Wait for it to finish. |
| `409` | `the release changed while it was being published, so publish it again` | The release or one of its entries changed as it started. Publish it again. |
| `422` | `name is required and at most 255 characters` | Fix the name. |
| `422` | `each item needs an entry_id and an action of publish or unpublish` | An item in a create is incomplete. |
| `422` | `entry_id and an action of publish or unpublish are required` | The item you add is incomplete. |
| `422` | `an entry appears twice in the release` | List each entry once. |
| `422` | `This content type has no draft and publish, so its entries cannot be unpublished.` | Use `publish` for that entry, or leave it out. |
| `503` | `the release could not be published and every entry was put back` | Every entry is back where it was. Read the reason on the release and publish again. |

The 402 body in full:

```json
{"error": "payment_required", "plugin": "content", "feature": "feature:content-pro", "upgrade_url": ""}
```

</details>

## Related

- [Content lifecycle](content-lifecycle.md): statuses, revisions and one entry's
  own schedule.
- [Editorial comments](editorial-comments.md): the other part of `content-pro`.
- [Drafts and publishing](../guides/user/drafts-and-publishing.md): releases in
  the console.
- [Webhooks](webhooks.md): hear about each entry a release changes.
