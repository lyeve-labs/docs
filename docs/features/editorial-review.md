---
title: Editorial review
description: Send content entries through staged editorial review, with a role per stage. Set deadlines, comment, and publish on final approval.
sidebar:
  order: 62
---

> **Included free** on every install, with one review workflow per tenant. More workflows, escalation, approvals from several reviewers and stages that apply only to some entries need a license with the `review-pro` feature. See [pricing](https://lyeve.com/pricing/).

Editorial review puts an entry through sign-off before it goes live. You define a review for a
content type as an ordered list of stages. Each stage names the role allowed to approve it and
can have a deadline. Reviewers approve, reject or ask for changes, and they can leave a comment
each time. The last approval publishes the entry.

:::tip[Best for]
- **Copy edit, then legal.** A post passes an editor, then a lawyer, before it goes live.
- **Deadlines on review.** Give each stage a time limit and see which reviews are overdue.
- **Publishing on approval.** The last approval publishes the entry, with no separate step.
- **An audit trail of sign-off.** Every approval, rejection and comment is kept with who made
  it.
- **Automating the next step.** Start a flow when an entry moves stage or misses its deadline.
- **Two lawyers out of three.** With `review-pro`, a stage waits for a set number of approvals
  from the people assigned to it.
:::

:::note[Use something else when]
- You only need to publish, unpublish and schedule. [Content lifecycle](content-lifecycle.md)
  does that without stages.
:::

:::caution[Beta]
Editorial review is in beta. Three limits apply:

- Stages run one after another. A stage can collect several approvals, but there are no
  parallel stages.
- A review covers the whole entry, not single fields.
- Deadlines are checked every five minutes, so an assignment is marked overdue up to five
  minutes after its due time.
:::

In LyEve Console, **Reviews** has two tabs. **Assignments** lists every entry under review.
**Definitions** holds the reviews you have defined, and only an `admin` or `super_admin` sees
it. The **Review** card on each entry's page moves that entry through its stages.

## How it works

| Part | What it is |
|---|---|
| Definition | A named review for one content type, with its stages in order and whether the last approval publishes. |
| Stage | One step, with the role that may approve it and an optional deadline. |
| Assignment | One entry under review: its current stage, status, assignee and due time. |
| Assignee | The account the assignment is given to. It has to be an account of the tenant. |
| Transition | An action on an assignment, recorded in its log with the actor and an optional comment. |

An assignment's status is one of `draft`, `pending_review`, `in_review`, `changes_requested`,
`approved`, `rejected` or `published`. A new one starts as `pending_review`.

| Action | Effect |
|---|---|
| `approve` | Moves to the next stage, with the status `in_review`. At the last stage, approves the entry. When the definition has `publish_on_approve`, it also publishes the entry and sets the status to `published`. |
| `reject` | Sets the status to `rejected`. The entry's own status is left as it was. |
| `request_changes` | Sends the assignment back to the first stage, with the status `changes_requested`. |
| `publish` | Publishes an `approved` assignment, for a definition with `publish_on_approve` off. |
| `unpublish` | Takes a `published` assignment back to `approved`, and returns the entry to draft. |

`publish_on_approve` is `true` unless you turn it off. Publishing changes the entry's status
everywhere at once, the Content API included.

:::caution
Publishing needs a content type with drafts and publishing turned on (`with_draft_publish`). On
a content type without them, every entry is live from the moment it is created, so review comes
too late to hold it back. The last approval still answers `200`, but the status stays
`approved`. A `publish` action on that assignment then answers `400`
`failed to transition assignment`.
:::

## Try it

You need an account with the `admin` or `super_admin` role. For the console steps, sign in to
the console with it. For the API steps, put a token for it in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

**1. Create a `blog_post` content type with drafts and publishing.**

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**.
2. Enter `Blog post` in **Display name** and `blog_post` in **Machine name**.
3. Choose **Add field** and enter `title` as its name. Keep the type `text`.
4. Choose **Add field** again and enter `text`. Keep the type `text`.
5. Under **Table settings**, tick **Draft and publish**.
6. Choose **Save**.

The toolbar marks **Blog post** as **Saved**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "blog_post", "display_name": "Blog post", "with_draft_publish": true, "fields": [{"name": "title", "field_type": "text"}, {"name": "text", "field_type": "text"}]}'
```

The answer is `200` with the content type as stored, `"with_draft_publish": true` included.

</div>
</div>

**2. Create the account that reviews.** An assignee has to belong to the tenant. A super admin
belongs to no tenant, so the first account of an install cannot be an assignee. This step adds
an `admin` of the tenant.

<div class="paths">
<div data-path="console">

1. Open **Access**, then **Users**, and choose **New user**.
2. Enter `reviewer@example.com` in **Email** and `Reviewer-Account-2026` in **Password**.
3. Under **Roles**, clear **Viewer** and tick **Admin**.
4. On an install with several tenants the drawer also shows **Tenant**. Pick the tenant
   whose content you review there.
5. Choose **Create**.

The account appears in the **Users** list with the role `admin`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "reviewer@example.com", "password": "Reviewer-Account-2026", "roles": ["admin"]}'
```

The answer is `201` with the new account. Copy its `id` into `REVIEWER`:

```json
{
  "created_at": "2026-12-18T03:41:44.067172Z",
  "disabled": false,
  "email": "reviewer@example.com",
  "id": "8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108",
  "roles": ["admin"],
  "tenant_id": "default",
  "tenant_local": false
}
```

`tenant_id` is the tenant the account belongs to, here the one your token works in.

</div>
</div>

**3. Create a draft entry.**

<div class="paths">
<div data-path="console">

1. Open **Content** and choose **Blog post**.
2. Choose **New entry**.
3. Enter `Draft post` in **Title** and `Body.` in **Text**.
4. Choose **Create**.

The console returns to the list of entries, which shows **Draft post** with the status `draft`.
Choose **Draft post** to open it.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "blog_post", "slug": "draft-post-review", "title": "Draft post", "body": {"text": "Body."}}'
```

The answer is `201` with the entry and `"status": "draft"`. Copy its `id` into `ENTRY`.

A slug is unique across every content type of the tenant. A slug another entry holds answers
`409`, so pick another one.

</div>
</div>

**4. Define a review with two stages.** The first stage, Copy edit, has a deadline of one day.
The second stage, Legal, has none.

<div class="paths">
<div data-path="console">

1. Open **Reviews**, choose the **Definitions** tab, then choose **New definition**.
2. Enter `Blog review` in **Name** and `blog` in **Slug**.
3. Pick **blog_post** in **Content type**. Leave **Publish on approval** on.
4. Under **Stages, in order**, enter `Copy edit` in **Stage name**, `editor` in
   **Required role** and `24` in **SLA, hours**.
5. Choose **New stage**. Enter `Legal` in its **Stage name** and `legal` in its
   **Required role**.
6. Choose **Create**.

The page says **Definition created.** The table lists **Blog review** with its content type,
its stages in order and **Publishes** under **On approval**.

</div>
<div data-path="api">

`sla_duration_seconds` is the stage's deadline in seconds. 86400 is one day.

```bash
curl -X POST http://localhost:3001/api/admin/review/definitions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Blog review",
        "slug": "blog",
        "content_schema": "blog_post",
        "stages": [
          {"name": "Copy edit", "required_role": "editor", "sla_duration_seconds": 86400},
          {"name": "Legal", "required_role": "legal"}
        ]
      }'
```

The answer is `201`. Copy its `id` into `DEF`:

```json
{
  "id": "ea9ab166-48ac-464d-a951-5a9a1405cccc",
  "name": "Blog review",
  "slug": "blog",
  "tenant_id": "default",
  "content_schema": "blog_post",
  "publish_on_approve": true,
  "created_at": "2026-12-18T03:41:44.093695055Z",
  "updated_at": "2026-12-18T03:41:44.093695055Z"
}
```

</div>
</div>

**5. Put the entry into review.**

<div class="paths">
<div data-path="console">

Open the entry. Its **Review** card shows **Not under review.**

1. Pick **Blog review (blog_post)** in **Definition**.
2. Pick **reviewer@example.com** in **Assignee**. The field starts on your own account. Change
   it when you are a super admin, or the start is refused with
   **assignee_id must name an account of this tenant**.
3. Leave **More assignees** empty. It is for a stage that needs several approvals.
4. Choose **Start review**.

The card shows **Stage** as **1 of 2: Copy edit** and **Status** as **Pending review**. It also
shows the assignee and the due time, one day from now. The **Assignments** tab of **Reviews**
lists the entry, and its status chips filter the list.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"entry_id\": \"$ENTRY\", \"definition_id\": \"$DEF\", \"assignee_id\": \"$REVIEWER\"}"
```

The answer is `201`. `due_at` is one day from now. Copy its `id` into `ASSIGNMENT`:

```json
{
  "id": "523d4d5c-9915-4975-9e1c-8c8003fd0c1e",
  "entry_id": "e8648845-aefe-4787-a5cf-01100727c814",
  "definition_id": "ea9ab166-48ac-464d-a951-5a9a1405cccc",
  "current_stage_id": "a0ba3b8d-517d-4ea6-83fa-eb2bb1607e9f",
  "assignee_id": "8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108",
  "assigned_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "assigned_at": "2026-12-18T03:41:44.106292408Z",
  "status": "pending_review",
  "due_at": "2026-12-19T03:41:44.106292408Z",
  "overdue": false,
  "required_approvals": 1,
  "created_at": "2026-12-18T03:41:44.106292408Z",
  "updated_at": "2026-12-18T03:41:44.106292408Z"
}
```

An assignee from outside the tenant answers `422`
`assignee_id must name an account of this tenant`.

</div>
</div>

**6. Approve the first stage.** You act as the approver here. An `admin` or `super_admin` may
approve any stage, whatever its required role.

<div class="paths">
<div data-path="console">

1. In the **Review** card, enter `Copy is clean.` in **Comment**.
2. Choose **Approve**.

**Stage** reads **2 of 2: Legal** and **Status** reads **In review**. **Due** reads
**No SLA**, because Legal has no deadline. The card still offers **Approve**,
**Request changes** and **Reject**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/transition \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "approve", "comment": "Copy is clean."}'
```

The answer is `200`. `current_stage_id` now names the Legal stage, and `due_at` is gone
because Legal has no deadline:

```json
{
  "id": "523d4d5c-9915-4975-9e1c-8c8003fd0c1e",
  "entry_id": "e8648845-aefe-4787-a5cf-01100727c814",
  "definition_id": "ea9ab166-48ac-464d-a951-5a9a1405cccc",
  "current_stage_id": "1b144d99-9bfb-46c2-8a08-e212b501352c",
  "assignee_id": "8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108",
  "assigned_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "assigned_at": "2026-12-18T03:41:44.106292Z",
  "status": "in_review",
  "overdue": false,
  "created_at": "2026-12-18T03:41:44.106292Z",
  "updated_at": "2026-12-18T03:41:44.11949684Z"
}
```

</div>
</div>

**7. Approve the last stage.**

<div class="paths">
<div data-path="console">

Choose **Approve** again. **Status** reads **Published**, and the card offers only
**Unpublish**. The status at the top of the entry's page reads `published`.

</div>
<div data-path="api">

Send the same request again:

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/transition \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "approve"}'
```

Legal is the last stage, so the answer is `200` with `"status": "published"`.

</div>
</div>

The entry is published.

**8. Read the log.** Only the API shows the log. Console 0.34.0 shows the current stage
and status, not the transitions before them.

```bash
curl http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/logs \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a list with one item for each transition, oldest first. Starting the review is
the first item, with the action `submit`. The approval from step 6 reads:

```json
{
  "id": "5df5a2ff-58a4-4188-9846-0ab46b61dca7",
  "assignment_id": "523d4d5c-9915-4975-9e1c-8c8003fd0c1e",
  "stage_id": "1b144d99-9bfb-46c2-8a08-e212b501352c",
  "from_stage_id": "a0ba3b8d-517d-4ea6-83fa-eb2bb1607e9f",
  "action": "approve",
  "actor_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "comment": "Copy is clean.",
  "created_at": "2026-12-18T03:41:44.120604Z"
}
```

`actor_id` is the account that acted. `stage_id` is the stage the assignment moved to, and
`from_stage_id` the stage it left.

## Who may act

Reviews follow the same rules as the rest of the instance. You set them on the **Permissions**
page or through [access rules](access-rules.md). Two resources name reviews:

- `reviews`: every review definition in the tenant.
- `review:<slug>`: one definition, by its slug.

A rule grants `read` to see assignments, logs and comments, and to comment. It grants
`activate` to make a transition. A rule for one definition wins over the rule for `reviews`.

- A super admin is always allowed.
- An admin is allowed until a rule names `admin` for the resource. An install with no rules
  works for admins out of the box.
- Any other role needs a rule.

`approve`, `reject` and `request_changes` also need the stage's `required_role`, or the `admin`
or `super_admin` role. A refusal answers `403`, such as
`permission denied: stage requires role legal`. Reading and changing definitions, starting an
assignment and reassigning need `admin` or `super_admin`.

A review publishes and unpublishes its entry under these checks alone. The caller needs no
`update` rule on the entry's content type.

## Set deadlines

A stage's `sla_duration_seconds` sets the assignment's `due_at` when the entry enters the stage.
In the console, **SLA, hours** takes 0 to 240 hours, and 0 means no deadline. Once the due time
passes and the assignment is still open, three things happen:

- The assignment gets `overdue_at`, and its `overdue` flag turns `true`.
- The console marks the due time **Overdue**, in the queue and on the entry's **Review** card.
- `review.sla.breached` is published once for that stage.

A transition clears the mark. `GET /api/admin/review/assignments/{id}/sla` shows the time spent
in each stage against its deadline.

## Follow the review queue

The **Assignments** tab of **Reviews** is the review queue. It lists every entry under review in
the tenant, newest first, 50 to a page. Each row shows six things:

- **Entry**: the entry's title, which opens the entry.
- **Definition**: the review the entry is going through.
- **Stage**: the stage the entry is in. A stage that needs several approvals adds a badge such
  as **0 of 2 approvals**.
- **Status**: where the assignment stands, such as **Pending review** or **Rejected**.
- **Assignee**: the account the assignment is given to. When the stage has several assignees,
  **and 1 more** follows it.
- **Due**: the due time of the current stage, in UTC. It shows a dash when the stage has no
  deadline, and once the review is approved, rejected or published.

<div class="paths">
<div data-path="console">

1. Open **Reviews**. The **Assignments** tab opens first.
2. Choose **Pending review** in the status chips above the list. The list keeps only the
   reviews with that status. The address now ends in `?status=pending_review`, so a bookmark
   or a shared link opens the same list. **All** shows every status again.
3. Read the **Due** column. A red **Overdue** badge marks a review whose due time has passed.

   ![The Assignments tab of Reviews narrowed to Pending review, which is the chosen status chip. Two reviews are listed. Spring catalog note, in the Copy edit stage of News desk review, shows its due time with an Overdue badge.](images/features-editorial-review-queue.png)

4. Choose the entry's title in **Entry**. The entry opens. Its **Review** card shows the same
   stage, status, assignee and due time, with **Overdue** beside the due time.

   ![The Review card of Spring catalog note: stage 1 of 2, Copy edit, status Pending review, two assignees, a due time in red with an Overdue badge, a Comment box and the Approve, Request changes and Reject buttons.](images/features-editorial-review-entry.png)

A status that no review has, such as **Changes requested**, shows **No assignments match these
filters**. Choose **Clear filters** to see every review again.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/review/assignments?status=pending_review" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the reviews under `data`, newest first, and their number in
`total_count`. An overdue one reads like this, with the ids shortened:

```json
{
  "id": "6e8204f5-...",
  "entry_id": "a1f9942a-...",
  "status": "pending_review",
  "due_at": "2026-12-21T05:52:43.303326Z",
  "overdue_at": "2026-12-21T05:56:05.193717Z",
  "overdue": true,
  "required_approvals": 1
}
```

The answer also carries the assignment's other ids and times. `overdue_at` is when the deadline
check marked it.

`status` takes the seven statuses listed under [How it works](#how-it-works). Any other value
matches nothing, so the list comes back empty.

To see the reviews given to one account, add `assignee_id` with the account's id. It matches
the account in `assignee_id` only, not the other accounts in `assignee_ids`.

```bash
curl "http://localhost:3001/api/admin/review/assignments?assignee_id=$REVIEWER" \
  -H "Authorization: Bearer $TOKEN"
```

</div>
</div>

The console marks a review **Overdue** as soon as its due time passes. The `overdue` field turns
`true` at the next deadline check, up to five minutes later.

### What a reviewer without the admin role sees

A reviewer needs neither the `admin` nor the `super_admin` role. Give their role a rule on
`reviews` that grants `read` to see the queue, and `activate` to act on it. The rule for a
`copy-desk` role, sent with an admin's token:

```bash
curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "copy-desk", "schema_name": "reviews", "actions": ["read", "activate"]}'
```

The answer is `200` with the rule. [Access rules](access-rules.md) shows the same rule on the
**Permissions** page.

Every role finds **Reviews** in the menu. A reviewer without the admin role sees the queue,
with less in it than an admin sees:

- There are no tabs. Opening the **Definitions** address shows **No access**.
- Entries, definitions and stages appear as the first eight characters of their ids. A line
  above the list says **Entries, definitions and stages are shown by ID, because only an
  administrator can see their names.**
- **Assignee** shows the reviewer's own email address, and every other account by its short id.
- The entry is not a link. Its page says **Your role cannot open entries of**, followed by the
  content type's name.
- A role with no `read` rule on `reviews` sees **You cannot see reviews** instead of the list.

![The Assignments tab as Sam, who holds only the copy-desk role. There are no tabs. A line says entries, definitions and stages are shown by ID. Each row shows short ids, Sam's own address on the Spring catalog note row, and its Overdue badge.](images/features-editorial-review-reviewer.png)

So a reviewer without the admin role acts through the API. Only the API can do it on these
releases. The steps below create such a reviewer and act as them.

1. As an admin, create the account with the `copy-desk` role alone:

   ```bash
   curl -X POST http://localhost:3001/api/admin/users \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"email": "sam.ruiz@example.com", "password": "Sam-Copy-Desk-2026x", "roles": ["copy-desk"]}'
   ```

   The answer is `201` with the new account. Start a review with it as the assignee, as in
   step 5 of [Try it](#try-it). The stage it approves needs `copy-desk` as its required role,
   or no required role.

2. Sign in as the reviewer, and copy `token` from the answer into `REVIEWER_TOKEN`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "sam.ruiz@example.com", "password": "Sam-Copy-Desk-2026x"}'
   ```

3. Read your own id from `/api/admin/auth/me`, and copy `id` into `ME`:

   ```bash
   curl http://localhost:3001/api/admin/auth/me \
     -H "Authorization: Bearer $REVIEWER_TOKEN"
   ```

   The answer carries `email`, `id` and `roles`, here `["copy-desk"]`.

4. List the reviews given to you, and copy the `id` of the one to act on into `ASSIGNMENT`:

   ```bash
   curl "http://localhost:3001/api/admin/review/assignments?assignee_id=$ME" \
     -H "Authorization: Bearer $REVIEWER_TOKEN"
   ```

5. Approve the stage, with a comment:

   ```bash
   curl -X POST http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/transition \
     -H "Authorization: Bearer $REVIEWER_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"action": "approve", "comment": "Copy is clean."}'
   ```

   The answer is `200` with the assignment in its next stage and `"status": "in_review"`. The
   reviewer acts only on a stage whose required role they hold. On a stage that requires
   another role, such as `legal`, they get `403` `permission denied: stage requires role legal`.

## Define a review

A definition takes `name`, `slug`, `content_schema`, `publish_on_approve` and `stages`.

- `slug` is a lower-case letter followed by up to 39 lower-case letters, digits, hyphens or
  underscores. Leave it out and it is made from the name. A slug already taken answers `409`.
- `content_schema` is the content type's machine name. It is `default` when you leave it out.
- `PUT` changes `name` or `publish_on_approve`, or replaces the stages. The slug never changes.
  The console creates and deletes definitions, and only the API changes one.

The **Definitions** tab of **Reviews** lists each definition with its slug, its content type, its
stages and what the last approval does. **Publishes** means the last approval publishes the
entry, and **No change** means it does not. Each stage shows its number, its name, its required
role and its deadline in hours. A violet note names a `review-pro` setting: the approvals it
needs, who it escalates to, or the condition that decides whether it runs.

![The Definitions tab of Reviews with three definitions. News desk review has Copy edit for copy-desk in 1h, then Legal for legal in 48h with the notes 2 approvals and escalates to legal-lead. Product note review has Product check for editor in 24h when category is product, then Sign-off for editor in 24h, escalating to a named account. Trip review has one stage, Fact check for editor in 24h.](images/features-editorial-review-definitions.png)

To delete a definition, choose the trash icon on its row. The console asks to confirm, with the
definition's name, and warns that its assignments, their history and their comments go with it.
Choose **Delete**. The page says **Definition deleted.**

Every install holds one definition per tenant, with as many stages as it needs. At that
ceiling the **Definitions** tab turns **New definition** off and shows **No more workflows**.
Over the API, a second definition answers `402`:

```json
{
  "error": "cap_exceeded",
  "cap": "review.workflows",
  "limit": 1,
  "current": 1,
  "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-review-pro&utm_campaign=review.workflows&utm_medium=product&utm_source=admin"
}
```

Deleting a definition frees its place. `GET /api/admin/review/definitions` carries `licensed`
and `limits`. `licensed` says whether the tenant holds `review-pro`. `limits` reads
`{"workflows": {"limit": 1, "current": 1}}`, where `limit` is `null` when there is no ceiling.

## Escalate, ask for several approvals, and skip stages

With `review-pro`, a tenant holds any number of definitions, and each stage can take three
more settings. The **New definition** form shows them on each stage as **Approvals needed**,
**Escalate to** and **Condition field**.

| Stage setting | What it does |
|---|---|
| `escalate_to_user_id` or `escalate_to_role` | When the stage misses its deadline, hands the assignment to that person, or lets anyone with that role act on the stage. Needs `sla_duration_seconds`. Set one, never both. The person has to be an account of the tenant. |
| `quorum` | The number of approvals the stage needs, from the people assigned to it. `0` or `1` is a single approval. |
| `condition` | A test on one field of the entry. A stage whose test is false is skipped. |

```json
{
  "name": "Legal review",
  "required_role": "legal",
  "sla_duration_seconds": 86400,
  "escalate_to_role": "legal-lead",
  "quorum": 2,
  "condition": {"field": "category", "op": "equals", "value": "legal"}
}
```

- **Escalation.** The deadline check runs every five minutes. It hands the assignment over
  once per visit to the stage, records an `escalate` entry in the log and publishes
  `review.escalated`. Moving to another stage ends it.
- **Quorum.** Name the reviewers in `assignee_ids` when you start the assignment. Name at least
  as many as the largest quorum, or the start answers `422`. Each assignee approves once. The
  approval that reaches the quorum moves the assignment on. Until then it stays on the stage.
  A rejection or a request for changes ends the visit and drops the approvals collected. An
  assignment read carries `required_approvals`, and `assignee_ids` and `approvals` once there
  are several of them, so you can show progress without reading the definition.
- **Conditions.** `op` is `equals`, `not_equals`, `in` (with `values`, up to 100) or
  `exists`. A value is a string, a number or a boolean. The test runs when the assignment
  would enter the stage. A field the entry does not have reads as absent. An approval that
  skips every stage left approves the entry. A start that skips every stage answers `409`.

For example, a legal stage that two people approve. On a quorum stage only the assignees may
approve, even an admin or a super admin. Anyone else gets `403`
`only an assignee may approve a quorum stage`. This example adds a second admin of the tenant,
`legal@example.com`, beside `reviewer@example.com` from step 2.

<div class="paths">
<div data-path="console">

1. Create `legal@example.com` with the **Admin** role, the way step 2 created the reviewer.
2. Open **Reviews**, choose the **Definitions** tab, then choose **New definition**.
3. Enter `Legal sign-off` in **Name** and pick **blog_post** in **Content type**.
4. On the stage, enter `Legal` in **Stage name**, `editor` in **Required role** and `2` in
   **Approvals needed**.
5. Choose **Create**. The page says **Definition created.**, and the definition's row shows
   **2 approvals**.
6. Create a draft `blog_post` entry and open it, as in step 3.
7. In its **Review** card, pick **Legal sign-off (blog_post)** in **Definition**. Pick
   **reviewer@example.com** in **Assignee** and **legal@example.com** in **More assignees**.
8. Choose **Start review**. The card says **0 of 2 approvals on this stage.**
9. Sign in to the console as `reviewer@example.com`, open the entry and choose **Approve**. The
   card says **1 of 2 approvals on this stage, from You. You have approved it.** The status
   stays **Pending review**.
10. Sign in as `legal@example.com`, open the entry and choose **Approve**. The quorum is
    reached. **Status** reads **Published**, and **Unpublish** appears.

![The Review card of an entry on an install licensed for review-pro, in the Legal stage with two assignees and 1 of 2 approvals recorded, from you.](images/editorial-review-quorum.png)

</div>
<div data-path="api">

**1.** Create the definition:

```bash
curl -X POST http://localhost:3001/api/admin/review/definitions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Legal sign-off", "content_schema": "blog_post", "stages": [{"name": "Legal", "required_role": "editor", "quorum": 2}]}'
```

The answer is `201` with the new definition. Copy its `id` into `DEF`.

**2.** Create the second reviewer, and copy the `id` of the answer into `LEGAL`:

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "legal@example.com", "password": "Legal-Account-2026x", "roles": ["admin"]}'
```

**3.** The entry from step 3 is published by now, so create another draft. Copy its `id` into
`ENTRY`:

```bash
curl -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "blog_post", "slug": "legal-post-review", "title": "Legal post", "body": {"text": "Body."}}'
```

**4.** Start the assignment with both reviewers:

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"entry_id\": \"$ENTRY\", \"definition_id\": \"$DEF\", \"assignee_id\": \"$REVIEWER\", \"assignee_ids\": [\"$LEGAL\"]}"
```

The answer is `201`. Copy its `id` into `ASSIGNMENT`. The fields this step is about:

```json
{
  "assignee_id": "8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108",
  "assignee_ids": [
    "8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108",
    "96900a7a-d850-4d55-ae0f-ac6b6e37a230"
  ],
  "status": "pending_review",
  "required_approvals": 2
}
```

With only one assignee it answers `422`
`a quorum stage needs more approvals than the assignment names assignees`.

**5.** Sign in as the first reviewer, and copy `token` from the answer into `REVIEWER_TOKEN`:

```bash
curl -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "reviewer@example.com", "password": "Reviewer-Account-2026"}'
```

**6.** Approve as that reviewer:

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/transition \
  -H "Authorization: Bearer $REVIEWER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "approve", "comment": "Cleared by legal."}'
```

The answer is `200`. The status is still `pending_review`, and `approvals` holds the
reviewer's id. The fields this step is about:

```json
{
  "status": "pending_review",
  "approvals": ["8bc2221b-2ede-4bf5-8a9b-f9ca96f7d108"],
  "required_approvals": 2
}
```

The answer also carries the assignment's ids and times, but not `assignee_ids`. A second approval from the
same reviewer answers `409` `you have already approved this stage`.

**7.** Sign in as `legal@example.com`, and copy `token` from the answer into `LEGAL_TOKEN`:

```bash
curl -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "legal@example.com", "password": "Legal-Account-2026x"}'
```

**8.** Approve as the second reviewer:

```bash
curl -X POST http://localhost:3001/api/admin/review/assignments/$ASSIGNMENT/transition \
  -H "Authorization: Bearer $LEGAL_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "approve"}'
```

This approval reaches the quorum. The answer is `200` with `"status": "published"`.

A token from the sign-in lasts 15 minutes by default. Sign in again if a call answers `401`.

</div>
</div>

Without `review-pro`, a definition create or update that sets any of these answers `402`
naming `feature:review-pro`. If the license lapses, every definition keeps running as it is.
Stored escalations still escalate, quorums still count and conditions still skip stages. An
update that sends a stage's stored settings back unchanged stays free, and the stage is
matched by its name. Clearing a setting and deleting a definition are free too.

## In a flow

The `review.transition` node moves an entry's current assignment, the same way the transition
route does.

| Setting | Purpose |
|---|---|
| `entry_id` | Required. The entry, usually `{{ trigger.record_id }}`. |
| `action` | Required. `approve`, `reject`, `request_changes`, `publish` or `unpublish`. |
| `comment` | Optional. Recorded in the log. |
| `actor_id` | Optional. The user the transition is recorded against. Leave it empty to record the flow itself. |

The node is held to the same permissions as the transition route. They are checked against the
account that published the flow.

It outputs `assignment_id`, `entry_id`, `definition_id`, `definition_slug`, `content_schema`,
`action`, `from_stage`, `stage`, `status`, `assignee_id`, `due_at` and `dry_run`. A test run
reports the transition without making it. An entry with no assignment, or an action its status
does not allow, fails the step.

## Events

Three events can start a flow. `review.transitioned` and `review.sla.breached` appear in
`GET /api/admin/flows/event-types`. `review.escalated` is not listed there in v0.68.0, but a
flow can still name it.

`review.transitioned` fires on every transition, including the node's. It carries these
fields:

- `tenant_id`, `definition_id`, `definition_slug`, `content_schema`, `entry_id` and
  `assignment_id`.
- `action`, `actor_id`, `assignee_id` and `comment`.
- `from_stage_id`, `from_stage`, `to_stage_id`, `to_stage`, `from_status` and `to_status`.
- `skipped_stage_ids`, when a condition skipped stages.
- `approvals` and `approvals_needed`, when a quorum stage recorded an approval without moving.

`review.sla.breached` fires once per stage when an assignment becomes overdue there. It
carries `tenant_id`, `definition_id`, `definition_slug`, `content_schema`, `entry_id`,
`assignment_id`, `stage_id`, `stage`, `assignee_id`, `status`, `due_at` and `overdue_at`.

`review.escalated` fires right after it when the stage names an escalation. It carries
`tenant_id`, `definition_id`, `definition_slug`, `content_schema`, `entry_id`,
`assignment_id`, `stage_id`, `stage`, `from_assignee_id`, `assignee_id`, `escalated_role`
(empty for a person) and `escalated_at`.

## Settings

Editorial review has no settings of its own. It runs on every install. If you set
`LYEVE_PLUGINS` to choose which features start, include `review` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

Deleting a tenant deletes its reviews. A privacy erasure request removes the person's identity
from assignments, logs and comments.

## Routes

Every route takes a signed-in session. An [admin token](../how-to/admin-tokens.md) cannot
call them.

<details>
<summary>Definitions, assignments, logs and comments</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/review/definitions` | `admin` | List definitions, paginated, with `licensed` and `limits`. Filter with `?content_schema=`. |
| `POST` | `/api/admin/review/definitions` | `admin` | Create a definition with its stages. Past one per tenant, needs `review-pro`. |
| `GET` | `/api/admin/review/definitions/{id}` | `admin` | A definition with its stages, as `{"definition", "stages"}`. |
| `PUT` | `/api/admin/review/definitions/{id}` | `admin` | Change `name` or `publish_on_approve`, or replace the stages. |
| `DELETE` | `/api/admin/review/definitions/{id}` | `admin` | Delete a definition and its assignments. Answers `204`. |
| `POST` | `/api/admin/review/assignments` | `admin` | Put an entry into review: `entry_id`, `definition_id`, `assignee_id`, and `assignee_ids` for a quorum stage. |
| `GET` | `/api/admin/review/assignments` | `read` rule | List assignments, paginated. Filter with `?assignee_id=` and `?status=`. |
| `GET` | `/api/admin/review/assignments/{id}` | `read` rule | One assignment, with `required_approvals`, and `assignee_ids` and `approvals` when it has several. |
| `GET` | `/api/admin/review/entries/{entryID}/assignment` | `read` rule | The entry's current assignment, in the same shape. |
| `POST` | `/api/admin/review/assignments/{id}/transition` | `activate` rule | Make a transition: `action`, optional `comment`. |
| `POST` | `/api/admin/review/assignments/{id}/reassign` | `admin` | Give the assignment to someone else: `assignee_id`. |
| `GET` | `/api/admin/review/assignments/{id}/logs` | `read` rule | The assignment's transitions. |
| `GET` | `/api/admin/review/assignments/{id}/sla` | `read` rule | Time spent in each stage against its deadline. |
| `POST` | `/api/admin/review/entries/{entryID}/stages/{stageID}/comments` | `read` rule | Comment on an entry at a stage: `body`. |
| `GET` | `/api/admin/review/entries/{entryID}/comments` | `read` rule | The entry's comments. Filter with `?stage_id=`. |

</details>

## Errors

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `name is required`, `name cannot be empty` or `at least one stage is required` | The definition is incomplete. |
| `400` | `slug must be a letter followed by up to 39 letters, digits, hyphens or underscores` | Bad slug, including one with capitals. |
| `400` | A message that starts with the stage's place, such as `stage 0: condition op must be equals, not_equals, in or exists` | A stage setting is malformed. The first stage is `stage 0`. |
| `400` | `action must be approve, reject, request_changes, publish or unpublish` | Unknown action. |
| `400` | `comment body is required` | A comment with no `body`. |
| `400` | `failed to transition assignment` | `publish` on a content type without drafts and publishing. |
| `400` | `invalid entry_id`, `invalid definition_id`, `invalid assignee_id` or `invalid assignee_ids` | An id is not a valid id. |
| `402` | `cap_exceeded` with `"cap": "review.workflows"` | A second definition without `review-pro`. |
| `402` | `payment_required`, naming `feature:review-pro` | Escalation, a quorum or a condition without `review-pro`. |
| `403` | A message naming the action and resource, such as `permission denied: activate on review:blog`, or the stage's role | No rule or stage role admits the caller. |
| `403` | `only an assignee may approve a quorum stage` | The caller is not one of the stage's reviewers. |
| `404` | `assignment not found` or `review definition not found` | No such assignment or definition in the tenant. |
| `409` | `failed to create review definition` | The slug is taken. |
| `409` | `definition has no stages` | The definition cannot take assignments. |
| `409` | `no stage of the definition applies to the entry` | Every stage's condition skipped the entry. |
| `409` | `you have already approved this stage` | A second approval from the same reviewer. |
| `409` | `failed to transition assignment` | The action does not fit the status, such as `publish` on an assignment that is not approved, or any stage action on a finished one. |
| `422` | `assignee_id must name an account of this tenant`, and the same for `assignee_ids` and `escalate_to_user_id` | The account belongs to no tenant or to another tenant. |
| `422` | `a quorum stage needs more approvals than the assignment names assignees` | Fewer assignees than the stage's quorum. |

</details>

## Related

- [Content lifecycle](content-lifecycle.md): statuses, revisions and scheduling.
- [Access rules](access-rules.md): how rules combine.
- [Flows](flows.md): act on review events.
