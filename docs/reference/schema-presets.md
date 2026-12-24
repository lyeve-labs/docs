---
title: Schema presets
description: "Create a ready-made set of content types in one call and save presets of your own. Add the flow templates that act on comments, forms and SEO metadata."
sidebar:
  order: 3
covers:
  api: ["DELETE /api/admin/schemas/presets/{id}", "GET /api/admin/schemas/presets", "POST /api/admin/schemas", "POST /api/admin/schemas/presets", "POST /api/admin/schemas/presets/import", "POST /api/admin/schemas/presets/{id}"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. Saving a preset of your own needs a license with the `schema-pro` feature. See [pricing](https://lyeve.com/pricing/).

A content type is a kind of entry, such as a post or a form, with the fields each entry
holds. A preset creates a small set of content types in one step, with their fields,
relations and validation already written.

A preset is a starting point you own. Once created, its content types are ordinary ones.
You edit, rename and delete them like any other, and nothing ties them back to the preset.
Three presets are built in and free on every install. With a `schema-pro` license you can
save presets of your own beside them.

## Pick a preset

| Preset | Creates | Good for |
|---|---|---|
| `comments` | `comments`, `comment_votes` | Threaded comments on any entry, with votes and a moderation status |
| `forms` | `forms`, `form_submissions` | Contact and sign-up forms whose fields you define as data, and the answers they collect |
| `seo` | `seo_metadata` | Page titles, descriptions, Open Graph and structured data for any entry |

To change a content type after it exists, see [Schema changes](../features/schema-changes.md).
To bring definitions from another instance or another CMS, see
[content type portability](content-type-portability.md).

## Apply a preset

<div class="paths">
<div data-path="console">

1. In the sidebar, open **Schema builder**.
2. Choose **Presets** in the toolbar. On an install with no content types yet, you can
   also choose **Use a preset** in the middle of the page.

   The **Use a preset** drawer opens. Each card shows a preset's name, what it is for and
   the content types it creates.
3. Choose **Create** on the card you want.

   The drawer closes. The page confirms **Preset created** and names the content types it
   created, for example `Created 2 content types: forms, form_submissions.` They are now
   in the content type list.

</div>
<div data-path="api">

Put a token for an `admin` or `super_admin` account in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one. Then send
`POST /api/admin/schemas/presets/<id>`, where `<id>` is the preset's id from the table
above:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/presets/forms \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `201` with the names of the content types it created, in order:

```json
{"created":["forms","form_submissions"]}
```

</div>
</div>

LyEve creates the content types in the order the preset lists them. Each one is created
exactly as if you had sent it to `POST /api/admin/schemas` yourself.

- **A name you already use.** If any content type the preset creates already exists,
  nothing is created. LyEve Console shows the error on the preset's card, and the API
  answers `409` with `a content type the preset creates already exists`. A preset never
  merges into an existing content type, because nothing can know whether the fields it
  would add are wanted. Rename or delete yours first, or copy the fields you want from the
  definitions below.
- **A failure part way.** Some databases cannot roll back a table change. A preset that
  fails after its first content type keeps the ones it already created. Check which exist
  before you try again.

### List the presets

`GET /api/admin/schemas/presets` lists every built-in and saved preset:

```bash
curl http://localhost:3001/api/admin/schemas/presets \
  -H "Authorization: Bearer $TOKEN"
```

Here are the fields that name each preset, trimmed from a real answer on an install with no
saved presets:

```json
{"presets":[{"id":"comments","name":"Comments","source":"builtin"},{"id":"forms","name":"Forms","source":"builtin"},{"id":"seo","name":"SEO metadata","source":"builtin"}],"can_save":true}
```

Each preset also carries its `description` and `schemas`. In full, a preset carries these
fields:

- `id`: the name you use to apply it.
- `name` and `description`: what the console shows on its card.
- `source`: `builtin` for one that ships with LyEve, `saved` for one your team saved.
- `schemas`: the full definition of each content type it creates, in the shape
  `POST /api/admin/schemas` accepts.
- `updated_at`: when a saved preset was last saved. Built-in presets have none.
- `source_url`: the address a saved preset was read from. It is absent for one pasted in.

`can_save` is `true` when this install's license lets you save a preset of your own.

## Save a preset of your own

A preset of your own carries your team's starting model, such as an events calendar. A
saved preset belongs to the tenant that saved it. To start another tenant from the same
model, save the preset in that tenant too, for example from the same URL. Saving one needs a license
with the `schema-pro` feature. Without it, `POST /api/admin/schemas/presets` answers `402`.
Listing, applying and deleting a saved preset stay free. A lapsed license keeps every preset
you saved and only stops you saving more.

A preset document is JSON or YAML with four keys:

- `id`: a lower-case slug that names the preset, such as `events`.
- `name` and `description`: what the console shows on the preset's card.
- `schemas`: the content types it creates, each in the shape `POST /api/admin/schemas`
  accepts.

This one is an events calendar. It creates a `venue` content type and an `event` content
type that points at a venue:

```json
{
  "id": "events",
  "name": "Events",
  "description": "Events at a venue.",
  "schemas": [
    { "name": "venue", "fields": [{ "name": "name", "field_type": "text", "required": true }] },
    { "name": "event", "fields": [
      { "name": "title", "field_type": "text", "required": true },
      { "name": "venue", "field_type": "relation", "relation_to": "venue", "relation_type": "belongs_to" }
    ] }
  ]
}
```

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Presets**.
2. In the **Use a preset** drawer, open **Save a preset from a URL or a file**.
3. Give the document in one of three ways:
   - Enter the address it is served from in **URL**.
   - Choose a JSON or YAML file in **Or a file**.
   - Paste the document in **Or paste the document**.
4. Choose **Save**.

   The console confirms **Preset saved**. The preset joins the list with a **Saved** badge
   and the content types it creates.
5. Choose **Create** on it, as on a built-in preset.

![The Use a preset drawer on an install licensed for schema-pro, with the saved Events preset listed under its Saved badge beside the built-in presets, creating venue and event.](images/schema-presets-saved.png)

Without `schema-pro`, the drawer says `Your license does not include saving your own
presets from a URL or a file. The presets below are always available.` The built-in and
already saved presets stay listed.

</div>
<div data-path="api">

Send the document in `document`, or send the address to read it from in `url`. Send one of
the two, never both:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/presets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"document": {"id": "events", "name": "Events", "description": "Events at a venue.", "schemas": [{"name": "venue", "fields": [{"name": "name", "field_type": "text", "required": true}]}, {"name": "event", "fields": [{"name": "title", "field_type": "text", "required": true}, {"name": "venue", "field_type": "relation", "relation_to": "venue", "relation_type": "belongs_to"}]}]}}'
```

The answer is `201` with the saved preset:

```json
{"id":"events","name":"Events","description":"Events at a venue.","schemas":[{"name":"venue","fields":[{"name":"name","field_type":"text","required":true}]},{"name":"event","fields":[{"name":"title","field_type":"text","required":true},{"name":"venue","field_type":"relation","relation_to":"venue","relation_type":"belongs_to"}]}],"source":"saved"}
```

Then apply it by its `id`, like a built-in preset. The answer is `201`:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/presets/events \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"created":["venue","event"]}
```

</div>
</div>

A saved preset follows these rules:

- A YAML document goes in `document` as a JSON string. A YAML document that uses an alias
  answers `422`.
- The `id` cannot be the id of a built-in preset, and cannot be `import`.
- Every content type needs at least one field.
- A relation may only point at its own content type or at one listed before it.
- A preset declares at most 20 content types.
- A tenant keeps at most 100 saved presets, together at most 4 MiB. A save past either
  limit answers `409`. Delete a saved preset to make room.
- A document is at most 1 MiB.
- A URL must be `http` or `https`. LyEve never fetches an address that resolves to a
  private, loopback or link-local network, at any redirect either. Such a URL answers
  `502`, like a URL that does not serve a preset. With the
  [web application firewall](../features/web-application-firewall.md) on, a URL that
  names a private IP address directly is refused first, with `403`.
- Saving the same id again replaces the preset. Save the same URL again to refresh a
  preset read from it.

### Delete a saved preset

In the drawer, choose the trash icon beside the preset's **Saved** badge, then **Delete**.
With the API, send `DELETE /api/admin/schemas/presets/<id>`, which answers `204`. Either
way, the content types the preset already created stay.

## Apply a preset document once

You can apply a preset document from another instance or a file without saving it. LyEve
runs every check a preset apply runs and saves no preset. This needs no `schema-pro`,
because it creates only content types you could create one by one.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Presets**.
2. In **Preset file** at the top of the drawer, choose a JSON or YAML file of up to 1 MB.
   You can paste the document into **Or paste the preset** below it instead. A chosen
   file wins over a paste.
3. Choose **Import**.

   The drawer says **Content types created.**, and the new content types are in the list.

</div>
<div data-path="api">

Send the document to `POST /api/admin/schemas/presets/import` in `document`, as a JSON
object or a YAML string:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/presets/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"document": {"id": "glossary", "name": "Glossary", "description": "Terms and what they mean.", "schemas": [{"name": "glossary_term", "fields": [{"name": "term", "field_type": "text", "required": true}, {"name": "definition", "field_type": "text", "required": true}]}]}}'
```

The answer is `201`:

```json
{"created":["glossary_term"]}
```

</div>
</div>

A content type that already exists answers `409`, as a preset apply does. A document that
breaks the rules above answers `422`.

<details>
<summary>Errors from the preset routes</summary>

Every error answers a JSON body whose `error` field holds the message below.

| Status | Message |
|---|---|
| `400` | `invalid JSON` |
| `402` | `payment_required`, when you save a preset without `schema-pro` |
| `404` | `preset not found` |
| `409` | `a content type the preset creates already exists` |
| `409` | `a built-in preset already uses that id` |
| `409` | `a built-in preset cannot be deleted` |
| `409` | `You can keep up to 100 saved presets. Delete a saved preset first.` |
| `409` | `Your saved presets can take up to 4 MiB in total. Delete a saved preset first.` |
| `422` | `a document is required`, from the import route |
| `422` | `a url or a document is required` or `send a url or a document, not both` |
| `422` | `Enter a URL that starts with http:// or https://.` |
| `422` | What is wrong with the document, such as `Use a preset id of up to 64 lowercase letters, digits, hyphens or underscores that starts with a letter.` |
| `422` | `This name is reserved for content types LyEve manages. Choose another name.` |
| `502` | `the URL did not answer with a preset document` |

</details>

## The `comments` preset

A comment names the entry it belongs to by content type and id. One `comments` content type
therefore serves every kind of entry.

| Field | Purpose |
|-------|---------|
| `target_schema` | The content type of the entry the comment is on. |
| `target_id` | The id of that entry. |
| `parent` | The comment this one replies to, a `belongs_to` on `comments`. Read back as `parent_id`. Empty for a top-level comment. |
| `author_name` | Display name of the author. |
| `author_email` | Address of the author. Every read returns it like any other field, so hide it from public readers with a `field_mask` in an [access rule](../features/access-rules.md). |
| `body` | The comment text. |
| `status` | One of `pending`, `approved`, `spam` or `rejected`, checked on every write. Defaults to `pending`. |

`comment_votes`:

| Field | Purpose |
|-------|---------|
| `comment` | The comment voted on, a `belongs_to` on `comments`. Read back as `comment_id`. |
| `voter_key` | Whatever identifies the voter to you: a user id, a session id, a hash. |
| `value` | The vote, such as `1` or `-1`. |

A site lists the approved comments on a post through the Content API with
`?filters[target_schema]=post&filters[target_id]=<id>&filters[status]=approved`. It posts a
comment as a content write, which lands as `pending`. Moderation is a change of `status`,
which the `comment-moderation` flow template can make for you.

<details>
<summary>The comments preset as the server ships it</summary>

```json
{
  "id": "comments",
  "name": "Comments",
  "description": "Threaded comments on any content type, with votes. A comment names the content type and row it belongs to, answers to a parent comment through the parent relation (its column is parent_id), and starts pending until a moderation flow approves it. Moderation, spam scoring, mention parsing and vote de-duplication are not part of the preset; a flow on comments.after_create carries what the tables cannot.",
  "schemas": [
    {
      "name": "comments",
      "display_name": "Comments",
      "with_created_at": true,
      "with_updated_at": true,
      "fields": [
        {"name": "target_schema", "field_type": "text", "required": true, "indexed": true},
        {"name": "target_id", "field_type": "text", "required": true, "indexed": true},
        {"name": "parent", "field_type": "relation", "relation_to": "comments", "relation_type": "belongs_to"},
        {"name": "author_name", "field_type": "text"},
        {"name": "author_email", "field_type": "email"},
        {"name": "body", "field_type": "text", "required": true},
        {
          "name": "status",
          "field_type": "text",
          "required": true,
          "indexed": true,
          "default": "pending",
          "validation": [{"rule": "enum", "params": {"values": ["pending", "approved", "spam", "rejected"]}}]
        }
      ]
    },
    {
      "name": "comment_votes",
      "display_name": "Comment votes",
      "with_created_at": true,
      "fields": [
        {"name": "comment", "field_type": "relation", "relation_to": "comments", "relation_type": "belongs_to", "required": true},
        {"name": "voter_key", "field_type": "text", "required": true, "indexed": true},
        {"name": "value", "field_type": "number", "required": true}
      ]
    }
  ]
}
```

</details>

## The `forms` preset

A form is data: its field list is JSON that your page renders. You add a form without a
deploy.

| Field | Purpose |
|-------|---------|
| `name` | The form's display name. |
| `slug` | The name a site posts to. Unique. |
| `fields` | The form's field list, as JSON: what the page renders and what a submission carries. |
| `notify_email` | Where a submission is announced. The `form-submitted` flow template reads it. |
| `active` | Whether the form takes submissions. Defaults to `true`. |

`form_submissions`:

| Field | Purpose |
|-------|---------|
| `form` | The form submitted, a `belongs_to` on `forms`. Read back as `form_id`. |
| `data` | The submitted values, as JSON. |
| `status` | One of `new`, `read` or `spam`, checked on every write. Defaults to `new`. |

A page reads the form through the Content API, renders `fields` and posts the answers as a
`form_submissions` entry. Reading and sorting submissions are content edits. A file a form
collects goes through [Media](../features/media.md), and the submission carries its link.

<details>
<summary>The forms preset as the server ships it</summary>

```json
{
  "id": "forms",
  "name": "Forms",
  "description": "The content types behind a contact form or any other form: the form definitions and the submissions they collect. A form carries its field layout as JSON and a notification address, and a submission holds the posted data as JSON and starts as new. Delivery of the notification, uploads, honeypot scoring and a submit endpoint of its own are not part of the preset. A flow on form_submissions.after_create sends the email and calls out.",
  "schemas": [
    {
      "name": "forms",
      "display_name": "Forms",
      "with_created_at": true,
      "with_updated_at": true,
      "fields": [
        {"name": "name", "field_type": "text", "required": true},
        {"name": "slug", "field_type": "text", "required": true, "unique": true},
        {"name": "fields", "field_type": "json", "required": true},
        {"name": "notify_email", "field_type": "email"},
        {"name": "active", "field_type": "boolean", "default": true}
      ]
    },
    {
      "name": "form_submissions",
      "display_name": "Form submissions",
      "with_created_at": true,
      "fields": [
        {"name": "form", "field_type": "relation", "relation_to": "forms", "relation_type": "belongs_to", "required": true},
        {"name": "data", "field_type": "json", "required": true},
        {
          "name": "status",
          "field_type": "text",
          "required": true,
          "indexed": true,
          "default": "new",
          "validation": [{"rule": "enum", "params": {"values": ["new", "read", "spam"]}}]
        }
      ]
    }
  ]
}
```

</details>

## The `seo` preset

One content type holds the metadata a page carries in its `<head>`.

| Field | Purpose |
|-------|---------|
| `entry_schema` | The content type of the entry the metadata is for. |
| `entry_id` | The id of that entry. |
| `title` | The page title. |
| `description` | The meta description. |
| `canonical_url` | The canonical URL. |
| `robots` | The robots directive. Defaults to `index,follow`. |
| `og_title`, `og_description`, `og_image` | The Open Graph title, description and image. |
| `twitter_card` | The Twitter Card type. Defaults to `summary_large_image`. |
| `structured_data` | The schema.org JSON-LD payload, as JSON. |

A front end reads a page's metadata through the Content API with a filter on `entry_schema`
and `entry_id`, and writes the tags.

<details>
<summary>The seo preset as the server ships it</summary>

```json
{
  "id": "seo",
  "name": "SEO metadata",
  "description": "Search and social metadata for any content entry. A row names the content type and entry it describes and carries the title, description and canonical URL a page head needs, the robots directive, the Open Graph and Twitter card fields, and structured data as JSON-LD. A front end reads it through the content API in the locale it renders, and the sitemap and robots.txt documents that follow the content are flow templates rather than part of the preset.",
  "schemas": [
    {
      "name": "seo_metadata",
      "display_name": "SEO metadata",
      "with_created_at": true,
      "with_updated_at": true,
      "fields": [
        {"name": "entry_schema", "field_type": "text", "required": true, "indexed": true},
        {"name": "entry_id", "field_type": "text", "required": true, "indexed": true},
        {"name": "title", "field_type": "text"},
        {"name": "description", "field_type": "text"},
        {"name": "canonical_url", "field_type": "text"},
        {"name": "robots", "field_type": "text", "default": "index,follow"},
        {"name": "og_title", "field_type": "text"},
        {"name": "og_description", "field_type": "text"},
        {"name": "og_image", "field_type": "text"},
        {"name": "twitter_card", "field_type": "text", "default": "summary_large_image"},
        {"name": "structured_data", "field_type": "json"}
      ]
    }
  ]
}
```

</details>

## Flow templates that act on presets

A content type stores data. It does not act on it. Four [flow templates](../how-to/flow-templates.md)
carry the behavior. Each one creates an ordinary flow you own and edit:

| Template | What it does | Needs |
|---|---|---|
| `comment-moderation` | On each new `pending` comment, posts it to an HTTP datasource named `moderation` and sets the status to `spam` or `approved` from the answer. An answer with no verdict leaves it `pending` for an editor. With the [AI](../features/ai.md) feature licensed, an `ai.classify` node can stand in for the request. | `flow-pro` |
| `form-submitted` | On each new submission, emails it to the form's `notify_email`. It also posts it to an HTTP datasource named `form_webhook` when the `form_webhook` variable is `on`. | `flow-pro` and a configured [email](../features/email.md) sender |
| `seo-sitemap` | A public `GET` that renders `sitemap.xml` from the `pages` entries whose `status` is `published`, using their `slug` and `updated_at`. Needs a `site_url` variable. | Free |
| `seo-robots` | A public `GET` that renders `robots.txt` from a `robots_rules` content type, one line per entry, with a `Sitemap` line from the `sitemap_url` variable. | Free |

The two SEO templates answer at the flow's public URL, `/api/v1/flows/p/<flow_id>`. Point
`/sitemap.xml` and `/robots.txt` at them with a rewrite at your edge. Any other flow that
reacts to a comment or a submission starts from an event trigger on the `comments` or
`form_submissions` content type. See [Flows](../features/flows.md).

## What a preset leaves to you

- **One vote per voter.** `comment_votes` stores what it is given, so a second vote under the
  same `voter_key` is a second entry. Refuse it in a flow, or check before you write.
- **Mentions.** A comment body is text. A flow can parse `@name` mentions out of it.
- **Spam checks on forms.** A honeypot or a captcha check is a condition in a flow, or
  [CAPTCHA](../features/captcha.md) in front of the page.
- **Export.** List submissions through the Content API, or use
  [Data export](../features/data-export.md).

## Related

- [Data model](../concepts/data-model.md): fields, relations and statuses.
- [Schema changes](../features/schema-changes.md): change a content type after a preset
  creates it.
- [Flow templates](../how-to/flow-templates.md): the templates above, in full.
