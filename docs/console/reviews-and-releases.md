---
title: Reviews and releases
description: Every control on the Reviews and Releases screens of LyEve Console, what it does, and which role and license can use it.
sidebar:
  order: 11
covers:
  console: ["/admin/reviews", "/admin/reviews/definitions", "/admin/releases", "/admin/releases/[id]"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

Two groups of screens decide when content goes live. **Reviews** sends an
entry through sign-off stages before it publishes. **Releases** groups
entries so they publish or unpublish together, now or at a set time.

| Screen | Where it is | Who can open it | License |
|---|---|---|---|
| **Reviews**, **Assignments** tab | **Reviews** in the sidebar, below **Flows** | Every role. Access rules on `reviews` decide what it lists. | Included free |
| **Reviews**, **Definitions** tab | The second tab of **Reviews** | Admin, super admin | Free for one definition per tenant. More need `review-pro`. |
| **Releases** | **Delivery** > **Releases** | Admin, super admin | Reading, canceling and deleting are free. Building, scheduling and publishing need `content-pro`. |
| A release's page | A release's name on **Releases** | Admin, super admin | As for **Releases** |

Both review tabs carry a **Beta** badge. The console shows every time in
UTC.

## Reviews: Assignments

**Reviews**. Every role finds it in the sidebar. The **Assignments** tab
opens first.

![The Assignments tab of Reviews as an admin. Five reviews in Pending review, In review, Rejected and Published. Harbor store opening, in the Legal stage, shows 0 of 2 approvals. Spring catalog note shows its due time with an Overdue badge.](images/console-reviews-and-releases-assignments.png)

The tab is the review queue. It lists every entry under review in the
tenant, newest first, 50 to a page. Each row shows six columns:

| Column | What it shows |
|---|---|
| **Entry** | The entry's title. It opens the entry, whose **Review** card moves it through the stages. An entry deleted since shows the first eight characters of its id. |
| **Definition** | The review the entry goes through. |
| **Stage** | The stage the entry is in. A stage that needs several approvals adds a badge such as **0 of 2 approvals**. |
| **Status** | **Pending review**, **In review**, **Changes requested**, **Approved**, **Rejected** or **Published**. |
| **Assignee** | The account the review is given to. **and 1 more** follows it when the stage has several assignees. |
| **Due** | When the current stage is due. A red **Overdue** badge marks a time that has passed. A dash means no deadline, or a finished review. |

| Control | What it does | Who can use it |
|---|---|---|
| **Assignments** and **Definitions** tabs | Switch between the queue and the definitions. Only an admin or a super admin sees the tabs. | Admin, super admin |
| **Status** chips | **All**, **Pending review**, **In review**, **Changes requested**, **Approved**, **Rejected** and **Published**. Each keeps only the reviews in that status. The address keeps the chip, such as `?status=pending_review`. | Every role that can read reviews |
| **Clear filters** | Shows when no review has the chosen status, under **No assignments match these filters**. It brings back every review. | Every role that can read reviews |
| An entry's title | Opens the entry. | Admin, super admin |
| Pager | Moves through the queue, 50 reviews a page. | Every role that can read reviews |

With nothing under review, the tab reads **Nothing under review**. A review
starts from the entry's page. To walk it, see
[Follow the review queue](../features/editorial-review.md#follow-the-review-queue).

### What a reviewer without the admin role sees

A role needs a rule on `reviews` that grants `read` to see the queue. A
reviewer without the `admin` role sees less than an admin:

- There are no tabs. Opening `/admin/reviews/definitions` shows **No
  access** with **Only an admin or a super admin can open this page.**
- A line above the list reads **Entries, definitions and stages are shown by
  ID, because only an administrator can see their names.** Each appears as
  the first eight characters of its id.
- **Assignee** shows the reviewer's own email address, and every other
  account by its short id.
- The entry is not a link.
- A role with no `read` rule on `reviews` sees **You cannot see reviews**
  instead of the list.

Such a reviewer approves through the API. See
[What a reviewer without the admin role sees](../features/editorial-review.md#what-a-reviewer-without-the-admin-role-sees).

## Reviews: Definitions

**Reviews** > **Definitions**. An admin or a super admin can open it.

![The New definition drawer over the Definitions tab. Name reads Reference desk check and Content type is news_brief. Stage 1, Fact check, is for editor with SLA, hours at 24. Stage 2, Desk sign-off, is for copy-desk with SLA, hours at 0, so its Escalate to is off. Each stage has a drag handle beside its title and a trash icon at its right. Add stage, Cancel and Create sit below.](images/console-reviews-and-releases-definition.png)

A definition names a content type and the stages its entries pass, in order.
The table lists each one:

| Column | What it shows |
|---|---|
| **Name** | The definition's name, with its slug beside it. |
| **Content type** | The content type whose entries it reviews. |
| **Stages** | Each stage's number, name, required role and deadline in hours. A violet note names a `review-pro` setting, such as **2 approvals**, **escalates to legal-lead** or **when category is product**. |
| **On approval** | **Publishes** when the last approval publishes the entry, **No change** when it does not. |

| Control | What it does | Who can use it |
|---|---|---|
| **New definition** | Opens the **New definition** drawer. | Admin, super admin |
| Trash icon on a row | Asks **Delete** and the definition's name. It warns that the definition's assignments, history and comments go with it. **Delete** confirms, and the page says **Definition deleted.** | Admin, super admin |

Without `review-pro`, a tenant holds one definition. A count such as **1 of 1
workflow** shows above the table. At that ceiling **New definition** is off
and **No more workflows** shows. Deleting the definition frees its place.

### The New definition drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Names the definition. Required. | Admin, super admin |
| **Slug** | The name access rules use, as `review:<slug>`. Left empty, it is made from the name. It cannot change later. | Admin, super admin |
| **Content type** | The content type whose entries it reviews. A text field takes its place when the list cannot be read. | Admin, super admin |
| **Publish on approval** | On by default. The last approval then publishes the entry. Off, you publish it separately. | Admin, super admin |
| **Stage name** | Names the stage. Required. | Admin, super admin |
| Handle beside a stage | Drag it to move the stage, or choose **Move up** or **Move down** from its menu. Alt with an arrow key moves the stage too. | Admin, super admin |
| Trash icon on a stage | Removes the stage. A single stage cannot be removed. | Admin, super admin |
| **Required role** | The role that may act on the stage. Empty allows anyone the access rules allow. An admin can always act. | Admin, super admin |
| **SLA, hours** | The stage's deadline, from 0 to 240 hours. 0 means none. | Admin, super admin |
| **Approvals needed** | How many assignees must approve, from 1 to 100. | `review-pro` |
| **Escalate to** | **Nobody**, **A user** or **A role** takes over when the deadline passes. Off while **SLA, hours** is 0. | `review-pro` |
| **User** or **Role** | The account or role that takes over. **User id** replaces **User** when the account list cannot be read. | `review-pro` |
| **Condition field** | An entry field that decides whether the stage runs. Empty runs it for every entry. | `review-pro` |
| **Compares** | **Is**, **Is not**, **One of** or **Is set**. Shows once **Condition field** has a value. | `review-pro` |
| **Value** or **Values** | What the field is compared with. **One of** takes up to 100 values, separated by commas. | `review-pro` |
| **Add stage** | Adds a stage at the end. | Admin, super admin |
| **Cancel** | Closes the drawer. | Admin, super admin |
| **Create** | Saves the definition. The page says **Definition created.** | Admin, super admin. A second definition needs `review-pro`. |

Without `review-pro`, the six controls marked `review-pro` above are off,
under a **Not included in your license** notice. Only the API changes a definition after it is
created. To walk these tasks, see
[Define a review](../features/editorial-review.md#define-a-review) and
[Escalate, ask for several approvals, and skip stages](../features/editorial-review.md#escalate-ask-for-several-approvals-and-skip-stages).

## Releases

**Delivery** > **Releases**. An admin or a super admin can open it. Any
other role reads **Your role cannot open releases. Ask a super admin if you
need it.**

![The Releases list with four releases: Reference desk swap and Partner FAQ refresh as Draft, Partner launch as Scheduled for 2027-04-06 09:00 UTC, and Partner preview as Published.](images/console-reviews-and-releases-releases.png)

The list shows every release, newest first:

| Column | What it shows |
|---|---|
| **Name** | The release's name, which opens it. A failed release shows its reason in red below. |
| **Status** | **Draft**, **Scheduled**, **Publishing**, **Published**, **Failed** or **Canceled**. |
| **Entries** | How many entries the release holds. |
| **Goes out** | When it went out, or when it is scheduled to. Otherwise **Not scheduled**. |
| **Updated** | When the release last changed. |

| Control | What it does | Who can use it |
|---|---|---|
| **New release** | Opens the **New release** drawer. | Admin, super admin |
| **Status** chips | **All**, **Draft**, **Scheduled**, **Published**, **Failed** and **Canceled**. Each keeps only the releases in that status. | Admin, super admin |
| **Clear filters** | Shows under **No releases match these filters**. It brings back every release. | Admin, super admin |
| A release's name | Opens the release's page. | Admin, super admin |
| Pager | Shows past 50 releases, and moves through them 50 a page. | Admin, super admin |
| **Name**, in the drawer | Names the release, such as `Spring launch`. Required. | Admin, super admin |
| **Description**, in the drawer | An optional description. | Admin, super admin |
| **Cancel**, in the drawer | Closes the drawer. | Admin, super admin |
| **Create**, in the drawer | Creates an empty draft release and opens its page. Off until **Name** has a value. | `content-pro` |

To walk these tasks, see
[Find a release](../features/content-releases.md#find-a-release) and
[Try it](../features/content-releases.md#try-it).

## A release's page

A release's name on **Releases**. An admin or a super admin can open it.

![The Reference desk swap release, a Draft. The Conflicts card says 1 conflict stops this release from publishing, and lists Partner pricing with a Blocks badge, Another scheduled release also moves it, and Open the other release. Publish now and Schedule are off.](images/console-reviews-and-releases-release.png)

The page has a status badge and buttons at the top, then three cards:

- **Schedule** sets when the release goes out.
- **Conflicts** shows only when something else would move the release's
  entries.
- **Entries** lists what the release changes.

The buttons depend on the release's status:

| Status | Buttons shown |
|---|---|
| **Draft** | **Edit**, **Publish now**, **Cancel release**, **Delete**, **Include entry**, the **X** on each entry, and **Schedule** |
| **Scheduled** | The same, with **Unschedule** in place of **Schedule** |
| **Publishing** | None |
| **Published**, **Failed**, **Canceled** | **Delete** only |

A failed release shows **The release did not publish** with the reason. To
send it again, see
[Fix a failed release](../features/content-releases.md#fix-a-failed-release).

### The buttons at the top

| Control | What it does | Who can use it |
|---|---|---|
| **Releases** | Returns to the list. | Admin, super admin |
| **Edit** | Opens the **Edit release** drawer, with **Name** and **Description**. **Save** keeps them, and the page says **Release saved.** | `content-pro` |
| **Publish now** | Asks **Publish release** and the name **now?** **Publish now** confirms, and every entry changes at once. Off while a conflict blocks or the release has no entries. | `content-pro` |
| **Cancel release** | Asks **Cancel release** and the name. **Cancel release** confirms. Nothing in it changes, and it can no longer be edited. The page says **Release canceled.** | Admin, super admin |
| **Delete** | Asks **Delete release** and the name. **Delete** confirms and returns to the list. The entries themselves stay. | Admin, super admin |

### Schedule

| Control | What it does | Who can use it |
|---|---|---|
| **Publish at** | Picks the day, the hour and the minute, in your local time. It reads **Choose a date** until you pick one. | `content-pro` |
| **Schedule** | Schedules the release. The card then shows **Goes out** with the time in UTC, and the page says **Release scheduled.** Off until a time is picked, and while a conflict blocks. | `content-pro` |
| **Unschedule** | Shows on a scheduled release. It makes the release a draft again. | `content-pro` |

A published release's card reads **Published** with the time. A canceled
or failed one reads **This release will not be published.** To walk it, see
[Schedule it](../features/content-releases.md#schedule-it).

### Conflicts

A line counts the conflicts that stop the release, such as **1 conflict
stops this release from publishing.** Each row shows:

- A badge. **Blocks** stops the release. **Skipped** marks an entry that was
  deleted, which the release skips when it publishes.
- The entry's title, and what the conflict is:
  - **Another scheduled release also moves it.**
  - **Has its own publish or unpublish date.**
  - **A scheduled transition will move it on its own.**
  - **Deleted since it was added. The release skips it.**
- The time the other change is due, when it has one.
- **Open the other release**, which opens the release that also moves the
  entry.

Resolve each blocking conflict, or remove the entry, before you schedule or
publish. See [Conflicts](../features/content-releases.md#conflicts).

### Entries

The card's title counts the entries, such as **Entries (1)**. Each row shows
the entry's title, its content type, **Publishes** or **Unpublishes**, and
the outcome once the release has gone out. A conflict on an entry shows under
its title, in red when it blocks.

| Control | What it does | Who can use it |
|---|---|---|
| **Include entry** | Opens the **Include an entry** drawer. | `content-pro` |
| An entry's title | Opens the entry. | Admin, super admin |
| **X** at the end of a row | Takes the entry out at once, with no question. The page says **Entry removed from the release.** | `content-pro` |
| **Entry**, in the drawer | Picks one of the 200 most recently changed entries, grouped by content type. Type a title, slug or id to find one. | `content-pro` |
| **Entry ID**, in the drawer | Replaces **Entry** when the entry list cannot be read. Enter the id shown under the entry's title on its page. | `content-pro` |
| **When the release publishes** | **Publish it** or **Unpublish it**. **Publish it** is chosen first. | `content-pro` |
| **Cancel**, in the drawer | Closes the drawer. | Admin, super admin |
| **Include** | Adds the entry. The page says **Entry added to the release.** | `content-pro` |

An entry older than the 200 most recent is added from its own page. To
change what an entry does, remove it and include it again. See
[Build a release](../features/content-releases.md#build-a-release).
