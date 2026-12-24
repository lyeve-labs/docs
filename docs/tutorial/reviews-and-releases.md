---
title: "6. Reviews and releases"
description: "Define an editorial review for trips, approve a trip through it, then group entries into a release and publish them together, now or later."
sidebar:
  order: 6
covers:
  console:
    - "/admin/reviews"
    - "/admin/reviews/definitions"
    - "/admin/releases"
    - "/admin/releases/[id]"
  api:
    - "POST /api/admin/review/definitions"
    - "DELETE /api/admin/review/definitions/{id}"
    - "GET /api/admin/review/assignments"
    - "POST /api/admin/review/assignments"
    - "POST /api/admin/review/assignments/{id}/transition"
    - "GET /api/admin/content/releases"
    - "POST /api/admin/content/releases"
    - "POST /api/admin/content/releases/{id}/items"
    - "POST /api/admin/content/releases/{id}/schedule"
    - "POST /api/admin/content/releases/{id}/publish"
    - "GET /api/admin/content/releases/{id}/conflicts"
verified:
  engine: v0.69.2
  console: v0.35.1
---

In this lesson a trip waits for a second pair of eyes before it goes live, and then several
entries go live at once. You need the trip from [lesson 4](write-and-publish.md) in `TRIP_ID`,
and the session token from lesson 1's sign-in in `TOKEN` for the API steps.

## Define a review

> **Included free** on every install, with one review definition per tenant. More definitions,
> and approvals from several reviewers, escalation and conditions on a stage, need a license
> with the `review-pro` feature.

A review definition names the content type it reviews and the stages an entry moves through.
Each stage can name the role that may act on it and a deadline.

<div class="paths">
<div data-path="console">

1. Open **Reviews** in the sidebar, choose the **Definitions** tab, then **New definition**.
2. Enter `Trip review` in **Name**. Leave **Slug** empty, and the console makes `trip-review`
   from the name. The slug cannot change later.
3. Pick `trip` in **Content type**. The list shows each type by its machine name.
4. Leave **Publish on approval** on. The last approval then publishes the trip.
5. Under **Stages, in order**, enter `Fact check` in **Stage name**, `editor` in **Required
   role** and `24` in **SLA, hours**. **New stage** adds another stage.
6. Choose **Create**. The page says **Definition created.**, and the list shows the name, the
   slug, the stage with its role and its 24 hours, and **Publishes** under **On approval**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/review/definitions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Trip review",
        "slug": "trip-review",
        "content_schema": "trip",
        "stages": [
          {"name": "Fact check", "required_role": "editor", "sla_duration_seconds": 86400}
        ]
      }'
```

The answer is `201` with the definition and `"publish_on_approve": true`, which is the default.
Keep its `id`:

```bash
export DEF="<the id from the answer>"
```

`DELETE /api/admin/review/definitions/{id}` removes a definition and answers `204`.

</div>
</div>

![The New definition panel filled in: Trip review, the trip content type, Publish on approval on, and a Fact check stage for the editor role with a 24 hour SLA.](./images/reviews-and-releases-definition.png)

![A review definition is created: the name and content type are set, a Fact check stage is given the editor role and a 24 hour SLA, and Create adds it to the list.](./media/reviews-and-releases-definition.mp4)

Each stage also holds **Approvals needed**, **Escalate to** and **Condition field**. On a free
install those fields are turned off and marked **Not included in your license**. Once a tenant
holds its one definition, the list counts **1 of 1 workflow** and **New definition** turns off.
With the license, the fields take values and the count goes away.

## Send a trip through review

> **Included free** on every install.

The assignee has to be an account of the tenant. The account made at setup is not one, so the
engine refuses it with `assignee_id must name an account of this tenant`. Add a reviewer
first. [Lesson 16](users-and-roles.md) covers accounts in full.

<div class="paths">
<div data-path="console">

1. Open **Access** > **Users** and choose **New user**. Enter `ines.silva@example.com` in
   **Email** and a password in **Password**. Under **Roles**, tick **Editor** and clear
   **Viewer**, then choose **Create**. The account joins the list with the `editor` role.
2. Open **Content** > **Trip** > **Portugal by train** and choose **Unpublish**, so the trip is
   a draft again.
3. In the trip's **Review** card, pick **Trip review (trip)** in **Definition**. **Assignee**
   offers only the accounts of the trip's tenant. Your setup account is not one of them, so the
   field starts on **Choose a user**. Pick `ines.silva@example.com`, then choose **Start
   review**.
4. The card now shows the stage, **1 of 1: Fact check**, the status **Pending review**, the
   assignee and when the review is due, 24 hours from now.
5. Open **Reviews**. The **Assignments** list shows the trip with its definition, stage,
   status, assignee and due time.
6. Back on the trip, write a **Comment** and choose **Approve**. The trip is published, and the
   card's status reads **Published**. **Request changes** sends the trip back to the first
   stage, and **Reject** ends the review. The trip stays a draft either way.

</div>
<div data-path="api">

Add the reviewer and keep its `id`:

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "ines.silva@example.com", "password": "Reviewer-Account-2026", "roles": ["editor"]}'

export REVIEWER_ID="<the id from the answer>"
```

Unpublish the trip, which answers `204`. Then start the review with the reviewer as assignee:

```bash
curl -X PUT http://localhost:3002/api/v1/content/trip/$TRIP_ID/unpublish \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/review/assignments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"entry_id\": \"$TRIP_ID\", \"definition_id\": \"$DEF\", \"assignee_id\": \"$REVIEWER_ID\"}"
```

The answer is `201` with `"status": "pending_review"` and a `due_at` one day ahead. Keep the
assignment's `id`, then approve it:

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments/<assignment id>/transition \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "approve", "comment": "Dates checked."}'
```

The answer is `200` with `"status": "published"`, and the trip is published.
`GET /api/admin/review/assignments` lists every assignment.

</div>
</div>

You approve as a super admin here, and a super admin can always act on a stage. The reviewer's
own approval is refused with `permission denied: activate on review:trip-review` until a rule
grants their role `read` and `activate` on `reviews` or `review:trip-review`.
[Who may act](../features/editorial-review.md#who-may-act) explains those rules, and
[lesson 16](users-and-roles.md) shows how to write one.

![Reviews with the Assignments tab: Portugal by train under Trip review at the Fact check stage, Published, assigned to ines.silva@example.com.](./images/reviews-and-releases-assignments.png)

![A review starts from the trip's review card, the trip appears under Assignments, and Approve with a comment publishes it.](./media/reviews-and-releases-review.mp4)

The status chips above the list, from **Pending review** to **Published**, narrow it. A review
past its due time reads **Overdue**. [Editorial review](../features/editorial-review.md) covers
who may act, deadlines, events and reviews in a flow.

## Build a release

> **Requires** a license with the `content-pro` feature.

A release groups entries and publishes or unpublishes them together. If one entry fails, every
entry is put back. Write a second trip first, `Danube by bike`, and leave it as a draft.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Releases** and choose **New release**.
2. Enter `Spring trips` in **Name** and a **Description**, then choose **Create**. The release
   opens as a **Draft**.
3. Choose **Include entry**. Pick **Portugal by train** in **Entry**, keep **Publish it** under
   **When the release publishes**, and choose **Include**. The page says **Entry added to the
   release.** Include **Danube by bike** the same way.
4. **Entries (2)** lists both trips with their content type and **Publishes**.

You can also add an entry from its editor. The **Release** card there offers each open release
under **Release**, with **When it goes out** and **Add to release**.

</div>
<div data-path="api">

Keep the id of the second trip in `TRIP2_ID`, then:

```bash
curl -X POST http://localhost:3001/api/admin/content/releases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Spring trips", "items": [{"entry_id": "'"$TRIP_ID"'", "action": "publish"}]}'

export RELEASE_ID="<the id from the answer>"

curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/items \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entry_id": "'"$TRIP2_ID"'", "action": "publish"}'
```

The first answer is `201` with `"status": "draft"` and one item. The second is `200`, and its
`item_count` is `2`. `GET /api/admin/content/releases` lists the releases.

</div>
</div>

![A release named Spring trips is created, and two trips are included in it, each to be published.](./media/reviews-and-releases-build-release.mp4)

On a free install, **Releases** opens and lists releases, but **Create** in **New release** is
refused with a notice that your license does not include it. The entry editor's **Release**
card then says **No release is open for changes.**

## Schedule it or publish it now

> **Requires** a license with the `content-pro` feature.

<div class="paths">
<div data-path="console">

1. On the release, pick a date and a time in **Publish at** and choose **Schedule**. The page
   says **Release scheduled.**, the badge reads **Scheduled**, and the card reads **Goes out**
   with the time.
2. **Unschedule** takes it back. The page says **Schedule removed. The release is a draft
   again.**
3. To ship it at once, choose **Publish now**. The console asks **Publish release Spring trips
   now?** Choose **Publish now** again.
4. The page says **Release published.** Each entry shows its **Outcome**: **applied** for
   Danube by bike, and **unchanged** for the trip the review already published.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/schedule \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"publish_at": "2027-04-01T09:00:00Z"}'

curl http://localhost:3001/api/admin/content/releases/$RELEASE_ID/conflicts \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/content/releases/$RELEASE_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The schedule answers `200` with `"status": "scheduled"`. A release with no conflicts answers
`{"data": []}`. The publish answers `200` with `"status": "published"`, and each item carries
its `outcome`, `applied` or `unchanged`.

</div>
</div>

![The Spring trips release after Publish now: Published, the time it went out, and two trips that each publish, one applied and one unchanged.](./images/reviews-and-releases-release.png)

![A publish time is set and Schedule marks the release with when it goes out, then Publish now publishes both trips and each shows its outcome.](./media/reviews-and-releases-publish.mp4)

Two scheduled releases cannot move the same entry. While another scheduled release holds a
trip, this release's **Conflicts** card lists it as **Blocks**, with **Another scheduled release
also moves it.** and **Open the other release**. **Schedule** and **Publish now** stay off until
you resolve it or remove the entry. Over the API, each conflict carries
`"kind": "other_release"` and the other release's `release_id`.

The chips on **Releases** show **Draft**, **Scheduled**, **Published**, **Failed** or
**Canceled** releases. [Content releases](../features/content-releases.md) explains conflicts
and what happens when a license lapses.

## Next

- [7. Search](search.md): let editors and visitors find trips.
- [Editorial review](../features/editorial-review.md): deadlines, quorum, escalation and
  conditions.
- [Content releases](../features/content-releases.md): the release routes in full.
