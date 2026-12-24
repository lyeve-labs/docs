---
title: Create your first content type
description: "Model a blog with Post and Author content types, then preview and apply the change. Write, publish and read posts with their author."
sidebar:
  order: 5
covers:
  console: ["/admin/schema"]
  api: ["GET /api/v1/content/{schema}", "GET /api/v1/content/{schema}/{id}", "POST /api/admin/schemas", "POST /api/admin/schemas/{name}/preview-ddl", "POST /api/v1/content/{schema}", "PUT /api/v1/content/{schema}/{id}/publish", "PUT /api/v1/content/{schema}/{id}/relations/{field}", "PUT /api/v1/content/{schema}/{id}/unpublish"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

This tutorial grows the `post` content type from the [Quickstart](quickstart.md) into a small
blog. A content type is one kind of content, such as a post, and each item of it is an entry.

You add an `author` content type and link each post to its author. You turn on drafts and
publishing. Then you read a post back with its author in one call. Along the way you preview a
change before you apply it, the way you would on a live site.

You describe the shape of the content, and the engine creates the storage for it in your
database. You never write SQL or a migration file. The same definition works on PostgreSQL,
MySQL and SQL Server.

## Before you start

- You did step 4 of the Quickstart, which created `post`. On the API path you can also start
  here: applying the definition in step 4 below creates `post` when it does not exist yet.
- Changing content types takes the `admin` or `super_admin` role. Writing entries also works
  with the `editor` role.
- For the console steps, you are signed in to LyEve Console. Its **Schema builder** is the
  screen where you define content types, and every step here uses its **List** view. Its
  **Canvas** view, a diagram of every content type, needs a license with the `schema-pro`
  feature ([Schema changes](../features/schema-changes.md#work-on-the-schema-canvas)).
- For the API steps, the shell variable `TOKEN` holds a token for an `admin` or `super_admin`
  account. Steps 2 and 3 of the [Quickstart](quickstart.md#2-create-the-first-administrator)
  get one. Run the commands from one directory, because step 2 saves a file there.

## 1. Add the Author content type

<div class="paths">
<div data-path="console">

1. Open **Schema builder** in the menu and choose **New content type** in the toolbar. The
   **New content type** button on the **Dashboard** opens the same blank content type.
2. Enter `Author` in **Display name** and `author` in **Machine name**. Below them the builder
   shows the path the content type will answer on: `API path: /api/v1/content/author`.
3. Choose **Add field**. Type `name` in the new row, keep the type `text` and tick the box
   under **Req**, which makes the field required. The line under the row, `Plain text of any
   length.`, says what the type holds.
4. Choose **Add field** again. Type `bio` and keep the type `text`.
5. Choose **Save** in the toolbar.

A **Saved** badge appears beside the name, and the list on the left shows **Author**.

</div>
<div data-path="api">

Send the definition to the Admin API:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "author",
        "display_name": "Author",
        "fields": [
          { "name": "name", "field_type": "text", "required": true },
          { "name": "bio", "field_type": "text" }
        ]
      }'
```

The answer is `200` with the stored definition:

```json
{
  "name": "author",
  "display_name": "Author",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "name", "field_type": "text", "required": true, "unique": false, "indexed": false},
    {"name": "bio", "field_type": "text", "required": false, "unique": false, "indexed": false}
  ],
  "version": "db1b0cce370d651ac5cf526db19768e1",
  "format_version": 1
}
```

</div>
</div>

The display name is the label the console shows. The machine name is the name the APIs use.
Because `name` is required, an author with no name is refused with `422` and the message
`The field name is required.`

## 2. Describe the new Post

The new Post keeps the Quickstart's two fields, `title` and `body`, and adds two:

| What is new | What it does |
|---|---|
| `slug`, indexed | A slug is the short name in a post's address. The index keeps a search by slug fast as the blog grows. |
| `author` | A relation: a field that points at entries of another content type. As a `belongs_to` relation, it points each post at one `author` entry. |

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the list of content types.
2. Choose **Add field**. Type `slug`, keep the type `text` and tick the box under **Idx**,
   which indexes the field.
3. Choose **Add relation** and type `author` as the field name. A panel opens under the row.
4. Under **Relation**, keep **Belongs to one**. In **Target content type**, pick **Author**.

The panel now says what saving creates: a column `author_id` on the Post table, a foreign key
to Author and an index.

![The schema builder with the Post content type open: the slug field with Idx ticked, and the author relation field with Belongs to one chosen and Author as the target content type, with the lines below them that say what saving creates.](images/first-content-type-relation.png)

</div>
<div data-path="api">

Save this as `post-schema.json`:

```json
{
  "name": "post",
  "display_name": "Post",
  "with_draft_publish": true,
  "fields": [
    { "name": "title", "field_type": "text", "required": true },
    { "name": "body", "field_type": "rich_text" },
    { "name": "slug", "field_type": "text", "indexed": true },
    { "name": "author", "field_type": "relation", "relation_type": "belongs_to", "relation_to": "author" }
  ]
}
```

The file also sets `with_draft_publish`, which turns on drafts and publishing. Step 5
explains them.

</div>
</div>

![A slug field with an index is added to Post, then an author relation that belongs to one Author shows the column and key that saving creates.](./media/first-content-type-post-relation.mp4)

[The data model](../concepts/data-model.md) lists every field type, every flag such as
`unique` and `default`, the validation rules and the other kinds of relation.

## 3. Preview the change

A preview lists the SQL statements that applying the change would run, without running them.

<div class="paths">
<div data-path="console">

1. Choose **Preview DDL** in the toolbar. DDL is the SQL that creates and changes tables.
2. Read the statements. Under each one, **Down SQL** shows the SQL that undoes it.
3. Choose **Close**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas/post/preview-ddl \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @post-schema.json
```

The answer is `200` with a list of `statements`. Each one has a `description`, the `sql` an
apply would run, and the `down_sql` that undoes it. The first one reads:

```json
{
  "statements": [
    {
      "description": "add column _post.slug",
      "sql": "ALTER TABLE \"_post\" ADD COLUMN IF NOT EXISTS \"slug\" TEXT",
      "down_sql": "ALTER TABLE \"_post\" DROP COLUMN IF EXISTS \"slug\""
    }
  ]
}
```

Six more statements follow. Because the file also turns on drafts, one of them adds a
`_status` column.

</div>
</div>

For this change the statements:

- add a `slug` column and its index,
- add an `author_id` column,
- clear any `author_id` that points at an author that does not exist,
- add a foreign key from `author_id` to Author, and an index on it.

Nothing changes until you apply.

## 4. Apply it

<div class="paths">
<div data-path="console">

Choose **Save** in the toolbar. The badge beside the name reads **Saved**. Post has no drafts
yet, and step 5 turns them on.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @post-schema.json
```

The answer is `200` with the definition as stored:

```json
{
  "name": "post",
  "display_name": "Post",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false},
    {"name": "body", "field_type": "rich_text", "required": false, "unique": false, "indexed": false},
    {"name": "slug", "field_type": "text", "required": false, "unique": false, "indexed": true},
    {"name": "author", "field_type": "relation", "required": false, "unique": false, "indexed": false, "relation_to": "author", "relation_type": "belongs_to"},
    {"name": "author_id", "field_type": "uid", "required": false, "unique": false, "indexed": true, "system": true}
  ],
  "with_draft_publish": true,
  "version": "e941a95b88bff840c859af445bda4970",
  "format_version": 1
}
```

The engine added the system field `author_id`, which holds the `id` of each post's author.
The Quickstart's first post, written before drafts were on, is now `published`. Applying the
same file again changes nothing.

</div>
</div>

The engine compares the new definition with the stored one and changes only what differs.
Existing entries keep their values.

Removing a field later does not delete its data right away. The removal waits until a super
admin applies it, so a mistaken edit loses nothing. [The data model](../concepts/data-model.md)
covers renames and removals.

## 5. Turn on drafts and publishing

With drafts on, each post carries a status: `draft`, `published` or `archived`. Only published
entries are served to readers who cannot read drafts. If you followed the API steps,
`post-schema.json` turned drafts on in step 4, so go on to step 6.

In the console:

1. In **Schema builder**, choose **Post** in the list of content types.
2. Open **Table settings** and tick **Draft and publish**.
3. Choose **Save**.

Entries already saved stay published, so the Quickstart's first post is now `published`. Once
Post is saved with drafts, the box stays ticked and cannot be cleared, because turning drafts
off would serve every draft.

## 6. Write an author and a post

<div class="paths">
<div data-path="console">

1. Open **Content** in the menu, choose **Author** in the list of content types, and choose
   **New entry**.
2. Enter `Ada Lovelace` in **Name** and `Writes about engines.` in **Bio**. Choose **Create**.
3. Open **Content**, choose **Post**, and choose **New entry**.
4. Enter a **Title**, a **Slug** such as `notes-on-the-engine`, and some text in **Body**.
5. In **Author**, type part of the name and pick **Ada Lovelace**.
6. Choose **Create**.

The Post list shows the new post with the status `draft`, because a post created in the
console starts as a draft. Open it and choose **Publish** to publish it.

</div>
<div data-path="api">

Create the author through the Content API:

```bash
curl -X POST http://localhost:3002/api/v1/content/author \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"name": "Ada Lovelace", "bio": "Writes about engines."}}'
```

The answer is `201` with the new entry:

```json
{
  "id": "89e03de1-e456-460e-b773-3c751b0cd57c",
  "data": {
    "bio": "Writes about engines.",
    "id": "89e03de1-e456-460e-b773-3c751b0cd57c",
    "name": "Ada Lovelace"
  },
  "created_at": "2026-12-19T06:48:22.742016Z",
  "updated_at": "2026-12-19T06:48:22.742016Z"
}
```

Copy the `id` from your answer into a shell variable:

```bash
export AUTHOR_ID="<the id from the answer>"
```

Create a post that points at the author. A `belongs_to` field takes the other entry's `id`:

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "data": {
          "title": "Notes on the engine",
          "slug": "notes-on-the-engine",
          "body": "<p>A first look.</p>",
          "author": "'"$AUTHOR_ID"'"
        }
      }'
```

The answer is `201` with the new post:

```json
{
  "id": "d439e120-482e-46e2-8691-ae2903ef0a42",
  "data": {
    "_status": "published",
    "author_id": "89e03de1-e456-460e-b773-3c751b0cd57c",
    "body": "<p>A first look.</p>",
    "id": "d439e120-482e-46e2-8691-ae2903ef0a42",
    "slug": "notes-on-the-engine",
    "title": "Notes on the engine"
  },
  "created_at": "2026-12-19T06:48:22.767049Z",
  "updated_at": "2026-12-19T06:48:22.767049Z"
}
```

The link to the author is stored as `author_id`. `_status` is the post's status. A post
created through the Content API takes the `_status` its `data` names, such as
`"_status": "draft"`, and is published when it names none.

Copy the post's `id` into a shell variable too:

```bash
export POST_ID="<the id from the answer>"
```

</div>
</div>

![A post gets a title, a slug and a body, Ada Lovelace is picked as its author, and it is listed as a draft.](./media/first-content-type-author-and-post.mp4)

## 7. Take it back to draft, then publish it

<div class="paths">
<div data-path="console">

1. Open **Content**, choose **Post**, and open the post. Choose **Unpublish**. The post's
   status in the list reads `draft`.
2. Above the list, choose **Draft** or **Published** to see only the entries in that status.
   **All** shows every entry again.
3. Open the post again and choose **Publish**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3002/api/v1/content/post/$POST_ID/unpublish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. The post is a draft now, so a plain list,
`GET /api/v1/content/post`, leaves it out. A plain list returns published entries only.

To see the drafts, filter on the status. The `-g` flag stops `curl` from reading the square
brackets as a pattern:

```bash
curl -g "http://localhost:3002/api/v1/content/post?filters[_status]=draft" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the drafts:

```json
[
  {
    "id": "d439e120-482e-46e2-8691-ae2903ef0a42",
    "data": {
      "_status": "draft",
      "author_id": "89e03de1-e456-460e-b773-3c751b0cd57c",
      "body": "<p>A first look.</p>",
      "slug": "notes-on-the-engine",
      "title": "Notes on the engine"
    },
    "created_at": "2026-12-19T06:48:22.767049Z",
    "updated_at": "2026-12-19T06:48:22.785466Z"
  }
]
```

Publish it again:

```bash
curl -X PUT http://localhost:3002/api/v1/content/post/$POST_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`, and the post is back in the plain list.

</div>
</div>

## 8. Read a post with its author

Reading a post together with its author is a Content API call, the one a site or an app
makes. In the console, the Post list shows the author's name in its **Author** column
instead.

Find the post by its slug, and ask for the author to come with it. `populate=author` puts the
author's entry into the answer:

```bash
curl -g "http://localhost:3002/api/v1/content/post?filters[slug]=notes-on-the-engine&populate=author" \
  -H "Authorization: Bearer $TOKEN"
```

```json
[
  {
    "id": "d439e120-482e-46e2-8691-ae2903ef0a42",
    "data": {
      "_status": "published",
      "author": {
        "bio": "Writes about engines.",
        "created_at": "2026-12-19T06:48:22.742016Z",
        "id": "89e03de1-e456-460e-b773-3c751b0cd57c",
        "name": "Ada Lovelace",
        "updated_at": "2026-12-19T06:48:22.742016Z"
      },
      "author_id": "89e03de1-e456-460e-b773-3c751b0cd57c",
      "body": "<p>A first look.</p>",
      "slug": "notes-on-the-engine",
      "title": "Notes on the engine"
    },
    "created_at": "2026-12-19T06:48:22.767049Z",
    "updated_at": "2026-12-19T06:48:22.809981Z"
  }
]
```

`GET /api/v1/content/post/$POST_ID` reads one post by its `id`, and takes `populate` too.
Your account may read drafts, so it reads a draft as well. A caller who may not read drafts
gets `404` for one.

:::tip[A post with several authors]
Give `author` the `relation_type` `many_to_many` instead. Send the authors' ids as a list in
`author`, such as `"author": ["<id>", "<id>"]`, when you create or update the post.

`PUT /api/v1/content/post/{id}/relations/author` with a body of `{"ids": [...]}` replaces the
list and answers `204`. `GET` on the same path reads it. [The data model](../concepts/data-model.md)
describes each kind of relation and what deleting an entry does to it.
:::

## Next

- [Drafts and publishing](../guides/user/drafts-and-publishing.md): how editors work with
  drafts, revisions and scheduled publishing in the console.
- [Content history](../features/content-history.md): turn on revisions for the content types
  that need them.
- [Schema changes](../features/schema-changes.md): presets, renames and the history of every
  change.
- [Webhooks](../features/webhooks.md): tell another system when a post is published.
- [API endpoints](../reference/api-endpoints.md): paging, cursors and every other route that
  reads and writes entries.
