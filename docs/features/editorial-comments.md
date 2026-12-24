---
title: Editorial comments
description: "Discuss an entry in comment threads beside it, with replies, resolve and reopen. Mentions email the people you name."
sidebar:
  order: 18
capability_of: content
covers:
  console: ["/admin/content/[schema]"]
  api: ["GET /api/admin/content/entries/{id}/comments", "GET /api/admin/users", "POST /api/admin/content/entries/{id}/comments", "POST /api/admin/content/entries/{id}/comments/{commentID}/reopen", "POST /api/admin/content/entries/{id}/comments/{commentID}/resolve"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `content-pro` feature. See [pricing](https://lyeve.com/pricing/).

Editorial comments let your team talk about an entry where the entry is. A
first comment opens a thread, and replies stay under it, one level deep.
Resolve a thread when it is settled and reopen it if it is not. Mention a
colleague and they get an email.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **Asking for a change on one entry.** "Can we shorten the second paragraph?"
  sits beside the entry, not in a chat nobody can find later.
- **Pulling someone in.** Mention the legal reviewer and they get an email
  that points at the entry.
- **Knowing what is still open.** List only the open threads of an entry before
  you publish it.
:::

:::note[Use something else when]
- Changes need a recorded approval before they go live.
  [Editorial review](editorial-review.md) has stages, a role per stage and a
  comment at each decision. One review workflow per tenant is free.
:::

## How it works

| Part | What it does |
|---|---|
| Thread | A first comment, sent with no `parent_id`. You resolve a thread when it is settled and reopen it if it is not. |
| Reply | A comment whose `parent_id` is the thread's first comment. A reply to a reply lands in the same thread. |
| Mention | A user id in `mentions`. Each person mentioned gets an email when [email](email.md) is set up, except the comment's author. Without email the comment is still saved and nobody is mailed. |

Threads belong to the entry and are deleted with it. When a person's data is
erased, their comments keep the text and lose the author.

:::caution[Mentions reach accounts of the tenant only]
A mention must name an account of the tenant you are working in. The first
super admin of an install started without `MULTI_TENANT=true` belongs to no
tenant. Mentioning that account through the API answers `400` with
`a mentioned person has no account here`. The console's **Mention** list
leaves that account out.
:::

## Try it

Before you start:

- The install's license carries `content-pro`.
- For the console steps, you are signed in to the console as an `admin` or `super_admin`.
- For the API steps, you have a token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to get one.
- You have an entry to comment on. [Content lifecycle](content-lifecycle.md#try-it) creates
  a `story` entry. For the API steps, copy the entry's `id` into `ENTRY_ID`. The `id` is in
  the answer that created the entry. In the console, it is the last part of the entry's
  **API address**.

**1. Open a thread.**

<div class="paths">
<div data-path="console">

1. Open **Content**, pick **story** and choose the entry's title.
2. Scroll to the **Comments** card below the entry's fields.
3. Write `Can we shorten the second paragraph?` in **New thread**.
4. Choose **Comment**.

The thread shows under **Open**, and the card's title reads **Comments (1 open)**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/entries/$ENTRY_ID/comments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "Can we shorten the second paragraph?"}'
```

The answer is `201` with the new comment. `author_id` is your own account's id:

```json
{
  "id": "e5d2065f-ef86-475c-b7d4-0ec6e4b2ea70",
  "entry_id": "a4a1aa32-f07f-4c28-8c9c-11191fc7b367",
  "author_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "body": "Can we shorten the second paragraph?",
  "mentions": [],
  "resolved": false,
  "created_at": "2026-12-19T07:42:17.325051658Z",
  "updated_at": "2026-12-19T07:42:17.325051658Z"
}
```

Copy its `id` into `THREAD_ID`.

</div>
</div>

**2. Reply to it.**

<div class="paths">
<div data-path="console">

1. Choose **Reply** under the thread. A **Reply** box opens.
2. Write `Done, it is two sentences now.` in the **Reply** box.
3. Choose **Reply** below the box.

The reply shows under the thread, indented.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/entries/$ENTRY_ID/comments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "Done, it is two sentences now.", "parent_id": "'"$THREAD_ID"'"}'
```

The answer is `201` with the reply. Its `parent_id` is the thread's first comment:

```json
{
  "id": "cd9728fb-8d53-4fc3-ba7d-51fd224d2f61",
  "entry_id": "a4a1aa32-f07f-4c28-8c9c-11191fc7b367",
  "parent_id": "e5d2065f-ef86-475c-b7d4-0ec6e4b2ea70",
  "author_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "body": "Done, it is two sentences now.",
  "mentions": [],
  "resolved": false,
  "created_at": "2026-12-19T07:42:17.341355627Z",
  "updated_at": "2026-12-19T07:42:17.341355627Z"
}
```

</div>
</div>

**3. Resolve the thread.**

<div class="paths">
<div data-path="console">

Choose **Resolve** beside the thread.

The thread leaves the **Open** view, which now reads `No open threads`. The card's title
drops its count and reads **Comments**.

![A thread is opened on a story entry, a reply follows under it, and Resolve leaves no open threads.](./media/editorial-comments-thread.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/entries/$ENTRY_ID/comments/$THREAD_ID/resolve \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the thread's first comment. `resolved_by` is the account that
resolved it, and `resolved_at` is when:

```json
{
  "id": "e5d2065f-ef86-475c-b7d4-0ec6e4b2ea70",
  "entry_id": "a4a1aa32-f07f-4c28-8c9c-11191fc7b367",
  "author_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "body": "Can we shorten the second paragraph?",
  "mentions": [],
  "resolved": true,
  "resolved_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "resolved_at": "2026-12-19T07:42:17.34907Z",
  "created_at": "2026-12-19T07:42:17.325051Z",
  "updated_at": "2026-12-19T07:42:17.34907Z"
}
```

To reopen the thread, send the same request to `.../reopen` instead of `.../resolve`.
The answer then has `"resolved": false` and no `resolved_by` or `resolved_at`.

</div>
</div>

**4. List the resolved threads.**

<div class="paths">
<div data-path="console">

Choose **Resolved** at the top of the **Comments** card.

The card lists the thread with its reply. The thread has a **Reopen** button that brings it
back to **Open**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/content/entries/$ENTRY_ID/comments?state=resolved" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200`. `data` holds each resolved thread, with its replies under `replies`:

```json
{
  "data": [
    {
      "id": "e5d2065f-ef86-475c-b7d4-0ec6e4b2ea70",
      "body": "Can we shorten the second paragraph?",
      "resolved": true,
      "resolved_at": "2026-12-19T07:42:17.34907Z",
      "replies": [
        {
          "id": "cd9728fb-8d53-4fc3-ba7d-51fd224d2f61",
          "parent_id": "e5d2065f-ef86-475c-b7d4-0ec6e4b2ea70",
          "body": "Done, it is two sentences now.",
          "resolved": false
        }
      ]
    }
  ]
}
```

Each comment also carries the other fields from steps 1 and 3. A reply reads
`"resolved": false` even in a resolved thread, because the state belongs to the thread's
first comment.

</div>
</div>

**5. Mention a colleague.** Mention an account of your tenant, such as a user you add as in
[Manage users](../guides/user/roles-and-permissions.md#manage-users). With [email](email.md)
set up, the person gets an email with the subject `You were mentioned on "<entry title>"`.

<div class="paths">
<div data-path="console">

1. Write `Can you check the claim in the first line?` in **New thread**.
2. Open **Mention** and choose the person's email address. The list holds the accounts of
   your tenant.
3. Choose **Comment**.

The new thread shows the person's address as a badge, such as `@mira.costa@example.com`.

</div>
<div data-path="api">

List the accounts to find the person's id:

```bash
curl http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a list with one object per account. This is the one for the person to
mention:

```json
[
  {
    "created_at": "2026-12-17T14:35:11.775273Z",
    "disabled": false,
    "email": "mira.costa@example.com",
    "id": "4ab72a45-8f77-43fd-9d58-626cca33d451",
    "roles": ["editor"],
    "tenant_id": "default",
    "tenant_local": false
  }
]
```

Pick an account whose `tenant_id` is your tenant, here `default`. Copy its `id` into
`USER_ID`, then put it in `mentions`:

```bash
curl -X POST http://localhost:3001/api/admin/content/entries/$ENTRY_ID/comments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "Can you check the claim in the first line?", "mentions": ["'"$USER_ID"'"]}'
```

The answer is `201` with the new thread. `mentions` lists the person's id:

```json
{
  "id": "b403e735-9b5b-4e7b-892f-08c056381e96",
  "entry_id": "a4a1aa32-f07f-4c28-8c9c-11191fc7b367",
  "author_id": "59086821-48e8-48e8-bc9b-ed367570f029",
  "body": "Can you check the claim in the first line?",
  "mentions": ["4ab72a45-8f77-43fd-9d58-626cca33d451"],
  "resolved": false,
  "created_at": "2026-12-19T07:42:17.374387893Z",
  "updated_at": "2026-12-19T07:42:17.374387893Z"
}
```

</div>
</div>

![The Comments card of an entry, titled Comments (1 open) and showing all threads. A resolved thread with one reply has Reopen, an open thread with one reply has Resolve and Reply, and the New thread box with Mention and Comment sits below.](images/editorial-comments.png)

## Comment, reply and mention

| Field | Meaning |
|---|---|
| `body` | The comment text. Required, at most 10,000 bytes. |
| `parent_id` | The first comment of the thread to reply to. Leave it out to open a thread. |
| `mentions` | Up to 20 user ids of accounts in your tenant. |

`GET .../comments` takes `?state=open`, `resolved` or `all`. Without `state`, it lists
all threads. Threads come oldest first, and so do the replies in each. `.../resolve` and
`.../reopen` work on the first comment of a thread only.

## If the license lapses

Your threads stay. Reading, resolving and reopening stay free. Writing a new
comment or a reply needs `content-pro` again.

## Routes

Every route needs the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) can list with the `content:read` grant
and write with `content:write`.

| Method | Path | Purpose | Needs `content-pro` |
|---|---|---|---|
| `GET` | `/api/admin/content/entries/{id}/comments` | The entry's threads. | No |
| `POST` | `/api/admin/content/entries/{id}/comments` | Open a thread or reply. Answers `201`. | Yes |
| `POST` | `/api/admin/content/entries/{id}/comments/{commentID}/resolve` | Resolve a thread. | No |
| `POST` | `/api/admin/content/entries/{id}/comments/{commentID}/reopen` | Reopen a thread. | No |

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON body` | The body does not parse. |
| `400` | `validation failed on field "body": failed on 'max=10000'` | `body` is longer than 10,000 characters. The answer also lists the field under `fields`. |
| `400` | `validation failed on field "mentions": failed on 'max=20'` | More than 20 mentions. The answer also lists the field under `fields`. |
| `400` | `state must be open, resolved or all` | An unknown `state`. |
| `400` | `a mentioned person has no account here` | A mention is not an account of your tenant. |
| `400` | `the comment replied to is not on this entry` | `parent_id` is not a comment of this entry. |
| `400` | `only the first comment of a thread can be resolved or reopened` | You sent a reply's id. Resolve the thread's first comment. |
| `402` | `payment_required`, naming `feature:content-pro` | Writing a comment without `content-pro`. |
| `404` | `content not found` | No such entry in your tenant. |
| `404` | `entry or comment not found` | No such comment on the entry. |
| `422` | `body is required and at most 10000 bytes` | `body` is empty or only spaces, or is over 10,000 bytes. |

## Related

- [Content lifecycle](content-lifecycle.md): the entries comments belong to.
- [Content releases](content-releases.md): another capability of `content-pro`.
- [Editorial review](editorial-review.md): approvals in stages, with a comment
  at each decision.
- [Content editing](../guides/user/content-editing.md): the entry page in the console.
