---
title: Recommendations
description: "Show readers similar entries, trending entries and a personal feed built from their views, likes, shares and bookmarks."
sidebar:
  order: 59
covers:
  console: ["/admin/settings/recommendations"]
  api:
    - "GET /api/admin/content"
    - "GET /api/admin/recommendations/ab-stats"
    - "GET /api/v1/recommendations/ab-test"
    - "GET /api/v1/recommendations/feed"
    - "GET /api/v1/recommendations/similar"
    - "GET /api/v1/recommendations/trending"
    - "POST /api/admin/recommendations/generate-feed/{userID}"
    - "POST /api/admin/recommendations/refresh"
    - "POST /api/v1/recommendations/behavior"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `recommendations` feature. See [pricing](https://lyeve.com/pricing/).

Recommendations learns from what signed-in readers do with your entries: what they view,
like, share and bookmark. From that it answers three questions: which entries are similar to
this one, which are trending, and what this reader should see next. Scores are recomputed every
day on their own, and when you ask from LyEve Console or the API.

:::tip[Best for]
- **"Readers also viewed" blocks.** Show the entries the same readers engaged with under an
  article or a product.
- **Trending lists.** Rank what drew the most activity in the last week.
- **A personal home feed.** Give each signed-in reader entries close to what they liked and
  bookmarked.
- **Checking it is worth it.** Split readers into two groups and show recommendations to one
  of them only.
:::

:::note[Use something else when]
- You want to test two versions of a page, a headline or a price. [A/B testing](ab-testing.md)
  splits traffic by your own variants and reports which converts.
- You want counts of views and visitors. [Analytics](analytics.md) reports them.
:::

## How it works

| Step | What happens |
|---|---|
| Record | Your front end reports each action a reader takes on an entry, with the reader's own token. |
| Recompute | A recompute pairs entries the same readers acted on in the last 30 days. It also ranks the last seven days' activity for trending. It runs every day on its own, and a super admin can run one at any time. |
| Read | Your front end asks for similar entries, trending entries or the reader's feed, and gets entry ids back. Read the entries through the Content API to show them. |

An action is a `view`, `like`, `share` or `bookmark`. Each has a weight, which sets how much
it counts in a reader's feed:

| Action | Weight |
|---|---|
| `view` | 1 |
| `like` | 2 |
| `share` | 3 |
| `bookmark` | 5 |

## Find the screen

The console screen is **Settings** > **Recommendations**. The sidebar lists it to a super admin
only, and so does the **Settings** page, under **Tenant**.

An admin does not see the entry but can open the screen at its address,
`/admin/settings/recommendations`. An admin sees less than a super admin:

- **Recompute** is not shown.
- **What one reader would see** holds a notice instead of the form. It says that only a super
  admin can generate a feed for a named reader, because it shows what that person has done.
- **Trending now**, **The split** and **Wire it into your application** show as they do for a
  super admin.

The screen has three empty states:

| Shown | What it means |
|---|---|
| No trending entries yet | No recompute has ranked an entry. Record actions, then recompute. |
| No recommendations for this reader | The feed you generated is empty. The reader acted on nothing, or nothing is close enough to rank. |
| No readers assigned yet | No reader has asked for their group. See [Show recommendations to half your readers](#show-recommendations-to-half-your-readers). |

The [console reference](../console/locales-and-recommendations.md) lists every control on the
screen.

## Try it

You need a token in `TOKEN` for a `super_admin`. The first account on an install is one, and
it also counts as a reader here. The [quickstart](../getting-started/quickstart.md) shows how
to sign in and get the token. For the console steps, sign in to the console with the same
account. The commands use `jq` to read values out of each answer.

**1. Pick two published entries.** List two of them and keep their ids in `A` and `B`:

```bash
ENTRIES=$(curl -s "http://localhost:3001/api/admin/content?status=published&limit=2" \
  -H "Authorization: Bearer $TOKEN")
A=$(echo "$ENTRIES" | jq -r '.data[0].id')
B=$(echo "$ENTRIES" | jq -r '.data[1].id')
echo "$A $B"
```

The command prints the two ids. If it prints `null`, publish two entries first, as
[Content lifecycle](content-lifecycle.md) shows.

**2. Record that you liked both entries.** Recording is API only, because your front end sends
it with the reader's own token:

```bash
curl -X POST http://localhost:3002/api/v1/recommendations/behavior \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"content_id\": \"$A\", \"action\": \"like\"}"

curl -X POST http://localhost:3002/api/v1/recommendations/behavior \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"content_id\": \"$B\", \"action\": \"like\"}"
```

Each call answers `201` with the recorded action. The first one reads:

```json
{
  "id": "4924a180-f5c5-4691-8188-b8b975d3e215",
  "user_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "content_id": "a8dab669-0fa5-4dd3-bb54-1c2938431e0e",
  "action": "like",
  "created_at": "2026-12-19T07:17:04.53155683Z"
}
```

`user_id` is your own account's id. Recommendations calls it the reader's id.

**3. Recompute the scores.**

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Recommendations**.
2. Choose **Recompute** at the top right. It runs at once, with no confirmation.

A green message reports the result, such as "Recomputed in 11 ms: 21 similarity pairs, 7
trending items and 0 feeds."

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/recommendations/refresh \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "similarity_pairs_computed": 21, "trending_items_computed": 7, "feeds_generated": 0, "duration_ms": 11 }
```

</div>
</div>

The counts cover every action recorded on the install, not only yours. With only the two likes
from step 2, they read 1 pair and 2 trending items. The feed count stays 0, because a feed is
built when a reader asks for it.

**4. Ask what is similar to the first entry.** Similar entries are API only, since your front
end asks for them:

```bash
curl "http://localhost:3002/api/v1/recommendations/similar?content_id=$A&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

If no reader acted on `A` and another entry in the last 30 days, the answer names only `B`:

```json
{ "similar": ["cc3349ed-23af-4de6-a76f-ede874788c55"] }
```

Each other entry that a reader of `A` also acted on in that time is listed too, most similar
first.

**5. Read the trending list.**

<div class="paths">
<div data-path="console">

On **Settings** > **Recommendations**, the **Trending now** table lists both entries. Each row
shows the entry's title and slug, with its **Score** and **Views**. A like scores 1 and adds no
views. An entry that is not published shows only its id.

</div>
<div data-path="api">

```bash
curl "http://localhost:3002/api/v1/recommendations/trending?limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the entries highest score first. The two from step 2 read:

```json
{
  "items": [
    { "content_id": "cc3349ed-23af-4de6-a76f-ede874788c55", "title": "Note Three", "slug": "note-three", "score": 1, "view_count": 0 },
    { "content_id": "a8dab669-0fa5-4dd3-bb54-1c2938431e0e", "title": "Desk lamp", "slug": "desk-lamp", "score": 1, "view_count": 0 }
  ]
}
```

</div>
</div>

![The Recommendations settings page. Trending now lists five entries with their score and views. The first, with a score of 12.0 and 6 views, shows only its id, and the other four show a title and slug. Recompute sits at the top right.](images/recommendations.png)

## Wire it into your application

The **Wire it into your application** card on **Settings** > **Recommendations** lists the
calls your front end makes, in the order it needs them:

1. `POST /api/v1/recommendations/behavior` with a body such as
   `{"content_id": "<entry id>", "action": "view"}`, to record what a reader did.
2. `GET /api/v1/recommendations/similar?content_id=<entry id>&limit=10`, for a "more like
   this" block.
3. `GET /api/v1/recommendations/trending?limit=20`, for what is read most this week.
4. `GET /api/v1/recommendations/feed?limit=20`, for the reader's own feed.

Choose **Copy the calls** to put all four on your clipboard, with a comment line above each.
The card names no address and no token, so add your engine's address and a token to each call.

The card says to send the reader's token or an API key, and that the tenant comes from that
token or key. A recorded action and a feed belong to whoever calls. So send `behavior` and
`feed` with the reader's own token, as the sections below do. An admin sees the card too.

## Record what readers do

`POST /api/v1/recommendations/behavior` takes two fields:

- `content_id`: the id of the entry the reader acted on.
- `action`: one of `view`, `like`, `share` or `bookmark`.

Send it with the reader's own token, so the action is recorded against them. Any signed-in
reader may record.

Two cases answer `201` like any other:

- An action on an entry of a type the reader may not read is not counted.
- An id that names no entry is recorded. Trending then shows it by its id.

## Show recommendations

Every route under `/api/v1/recommendations` needs a signed-in caller. Each answers entry ids.

| To show | Call | Answer |
|---|---|---|
| Entries similar to one entry | `GET /api/v1/recommendations/similar?content_id=<id>` | `{"similar": ["<id>", ...]}`, most similar first. `limit` is 10 by default, at most 100. |
| What is trending | `GET /api/v1/recommendations/trending` | `{"items": [{"content_id", "title", "slug", "score", "view_count"}]}`, highest score first. `limit` is 20 by default, at most 100. |
| The caller's feed | `GET /api/v1/recommendations/feed` | `{"entries": [{"id", "user_id", "content_id", "score", "source", "created_at"}], "total": n}`. `limit` is 20 by default, at most 100, and `offset` at most 10000. |

A `limit` or `offset` above its maximum is lowered, not refused.

Two entries are similar when the same readers acted on both in the last 30 days. Any action
counts, a view included.

In trending, `title` and `slug` name a published entry. They are empty for an entry that is
not published, was deleted, or does not exist.

The feed skips entries the reader already acted on. Each feed entry's `source` says why it is
there:

- `similar`: it is close to an entry the reader acted on. Its `score` is half the weight of
  that action.
- `collaborative`: other readers who liked or bookmarked the same entries liked or bookmarked
  it. Its `score` is 3.

The `similar` entries come first. The feed is built when it is requested, from the scores of
the last recompute. `total` counts every entry in the feed, not only this page.

A super admin can see the feed one reader would get. A reader's id is the `user_id` each
behavior call answers, as in step 2 of [Try it](#try-it). Keep it in `USER_ID` for the API
call.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Recommendations** and go to **What one reader would see**.
2. Type the reader's email in **Find a reader** and pick them, or paste their id in **User id**.
3. Choose **Generate**.

A table lists each entry with its **Content** id, **Why** it is there and its **Score**. A
reader with nothing to recommend shows "No recommendations for this reader".

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/recommendations/generate-feed/$USER_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer has the same shape as the feed: `{"entries": [...], "total": n}`. A reader with
nothing to recommend gets `{"entries": [], "total": 0}`.

</div>
</div>

## Recompute scores

Pairs and scores recompute on a schedule. Every hour, one instance recomputes each tenant whose
newest result is more than a day old, the oldest first. It also recomputes a tenant that has
activity in the last 30 days and no results yet. The first pass runs five minutes after start,
and a pass stops starting tenants after 30 minutes. The rest wait for the next pass.

Recompute sooner after a batch of activity with **Recompute** on **Settings** >
**Recommendations**, or call `POST /api/admin/recommendations/refresh` signed in as a super
admin. One tenant recomputes once at a time. A second recompute of the same tenant on the same
instance answers `409` while the first runs.

A recompute writes the new pairs and scores, then deletes the tenant's pairs and scores that no
longer qualify. An entry whose activity has aged out of the window drops out of similar and
trending.

:::caution
Trending counts each action in the last seven days as 1, and a view as 1.5. It does not weigh
recent days more.
:::

## Show recommendations to half your readers

`GET /api/v1/recommendations/ab-test` puts the calling reader in one of two groups,
`recommendation` or `random`. The group is chosen at random on the first call and stays the
same after. Your front end calls it with the reader's own token:

```bash
curl http://localhost:3002/api/v1/recommendations/ab-test \
  -H "Authorization: Bearer $TOKEN"
```

The answer names the caller's group and the split so far:

```json
{ "bucket": "recommendation", "recommendation_pct": 100, "random_pct": 0, "total_users": 1 }
```

The group is a label your front end reads. LyEve serves the same answers to both groups. Show
recommendation blocks only to readers in `recommendation`, and compare how the two groups
engage. A reader who never calls `ab-test` is in neither group.

To see how readers divide:

<div class="paths">
<div data-path="console">

On **Settings** > **Recommendations**, **The split** shows **Readers assigned**, **Getting
recommendations** and **Control arm, random**. An admin and a super admin both see it.

Until a reader is in a group, it shows "No readers assigned yet". A reader joins a group the
first time a call with their own token asks `ab-test`. Generating a feed with **Generate**
assigns no one.

When one group holds less than 10 percent of the readers, a warning reads "The two arms are far
apart." Either the control arm is too small to measure against, or many readers get random
content. With one reader assigned, the split reads 0.0% and 100.0%, and the warning shows.
Each new reader lands in either group with even odds, so the warning usually clears once more
readers are assigned.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/recommendations/ab-stats \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "recommendation_count": 1, "random_count": 0, "total_users": 1, "recommendation_pct": 100, "random_pct": 0 }
```

</div>
</div>

## Settings

| Variable | What it does | Default |
|---|---|---|
| `RECOMMENDATIONS_BEHAVIOR_RETENTION_DAYS` | Days of recorded reader actions to keep. | keep every action |

Every view, like, share and bookmark is kept until you set a retention period. With
`RECOMMENDATIONS_BEHAVIOR_RETENTION_DAYS` set above zero, the instance deletes older actions
at start and every hour after, for every tenant. Unset, `0`, a negative value or a value that
is not a number keeps every action. A recompute reads the last 30 days of actions for similar
entries and the last seven for trending, so a period under 30 days leaves it less to work with.
Scores already computed are not deleted with the actions.

If you set `LYEVE_PLUGINS` to choose which features start, include `recommendations` in it.
See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The admin routes take a signed-in session. An [admin token](../how-to/admin-tokens.md) cannot
call them.

<details>
<summary>Recommendation routes</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/recommendations/behavior` | signed in | Record a view, like, share or bookmark. |
| `GET` | `/api/v1/recommendations/similar` | signed in | Entries similar to `content_id`. |
| `GET` | `/api/v1/recommendations/trending` | signed in | Trending entries. |
| `GET` | `/api/v1/recommendations/feed` | signed in | The caller's feed. |
| `GET` | `/api/v1/recommendations/ab-test` | signed in | The caller's group and the split. |
| `GET` | `/api/admin/recommendations/ab-stats` | `admin` | Group counts and percentages. |
| `POST` | `/api/admin/recommendations/refresh` | `super_admin` | Recompute every score. |
| `POST` | `/api/admin/recommendations/generate-feed/{userID}` | `super_admin` | Build and return one user's feed. |

</details>

## Errors

Without a license that carries `recommendations`, the routes answer `404`. A license that lapses
while the instance runs makes them answer `402` `payment_required`.

An error answers JSON with the message in `error`, such as
`{"code": "bad_request", "error": "invalid action"}`.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `content_id is required`, `action is required` | A field is missing. |
| `400` | `invalid action` | The action is not `view`, `like`, `share` or `bookmark`. |
| `400` | `invalid JSON body` | The body is not JSON, or `content_id` is not a UUID on `behavior`. |
| `400` | `invalid content_id` | `content_id` is not a UUID on `similar`. |
| `400` | `invalid user ID` | The id in `generate-feed` is not a UUID. |
| `401` | `authentication required` | The caller is not signed in. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `409` | `a refresh is already in progress` | A recompute of the same tenant is still running on this instance. |
| `422` | `user ID must not be the nil UUID` | The id in `generate-feed` is all zeros. |
| `503` | `recommendations is not available` | The feature is not ready. |

</details>

## Related

- [A/B testing](ab-testing.md): test your own variants and measure conversions.
- [Analytics](analytics.md): views and visitors.
- [Content lifecycle](content-lifecycle.md): the entries recommendations point at.
