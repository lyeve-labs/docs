---
title: Data model
description: "Learn how content types, fields, relations, entries, statuses and revisions fit together. One small blog runs through every section."
sidebar:
  order: 2
covers:
  console: ["/admin/schema"]
  api: ["GET /api/admin/schemas/json-schema", "GET /api/v1/content/{schema}", "GET /api/v1/content/{schema}/{id}/relations/{field}", "GET /api/v1/content/{schema}/{id}/revisions", "POST /api/admin/schemas", "PUT /api/v1/content/{schema}/{id}/revisions/{rev_id}/restore"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

Everything you store in LyEve is an **entry** of a **content type**. The content type is the
shape: a name, a list of fields and a few switches. An entry is one item written in that
shape, such as one blog post. This page builds a small blog, a `post` that belongs to an
`author`, and uses it to explain each piece.

| Term | What it is | In the blog |
|---|---|---|
| Content type | The shape of one kind of content | `author` and `post` |
| Field | One value in that shape, with a type | `title`, `body`, `published_on` |
| Relation | A field that links to an entry of another content type | a post's `author` |
| Entry | One item written against a content type | the post "Hello, world" |
| Status | Whether an entry is a draft, published or archived | `draft` |
| Revision | A kept earlier version of an entry, when history is on for its type | the post before its last edit |

## Content types

The blog needs two content types. Create the author first, because the post points at it.

A definition sent to the Engine API under a name your tenant already holds replaces that
definition. The console refuses a new content type whose name is taken. If your tenant
already has an `author` or a `post`, try the blog on a tenant without them.

<div class="paths">
<div data-path="console">

1. In the sidebar, open **Schema builder** and choose **New content type**.
2. Type `Author` in **Display name** and `author` in **Machine name**.
3. Choose **Add field**. Name it `name`, keep the type `text` and tick **Req**.
4. Choose **Add field** again. Name it `email` and set its type to `email`.
5. Choose **Save**. A **Saved Author** notice appears, and Author joins the
   **Content types** list.
6. Choose **New content type** again. Type `Post` in **Display name** and `post` in
   **Machine name**.
7. Under **Table settings**, tick **Draft and publish** and **soft_delete**.
8. Add the fields `title` (`text`, with **Req** and **Idx** ticked), `body` (`rich_text`)
   and `published_on` (`date`).
9. Choose **Add relation** and name it `author`. Keep **Belongs to one** under
   **Relation**, and set **Target content type** to Author.
10. Choose **Save**. A **Saved Post** notice appears, and Post joins the list.

    ![The schema builder with the Post content type saved. The author field is a relation, Belongs to one is selected under Relation, and Target content type is set to Author.](images/data-model-post-relation.png)

The schema builder has no switch for **unique** on the current release. Send the author's
definition with the Engine API to make `email` unique.

</div>
<div data-path="api">

You need an admin token in `TOKEN`. Step 3 of the
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

1. Send the author's definition to `POST /api/admin/schemas`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/schemas \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "author",
       "display_name": "Author",
       "fields": [
         { "name": "name", "field_type": "text", "required": true },
         { "name": "email", "field_type": "email", "unique": true }
       ]
     }'
   ```

   The engine answers `200` with the saved definition. It adds the `id` field, and
   `version` changes on every save:

   ```json
   {"name":"author","display_name":"Author","fields":[{"name":"id","field_type":"uid","required":true,"unique":true,"indexed":true,"system":true},{"name":"name","field_type":"text","required":true,"unique":false,"indexed":false},{"name":"email","field_type":"email","required":false,"unique":true,"indexed":false}],"version":"03bbc56a358b94f4e91e1a9b0f1659a0","format_version":1}
   ```

2. Send the post's definition:

   ```bash
   curl -X POST http://localhost:3001/api/admin/schemas \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "post",
       "display_name": "Post",
       "with_draft_publish": true,
       "with_soft_delete": true,
       "fields": [
         { "name": "title", "field_type": "text", "required": true, "indexed": true },
         { "name": "body", "field_type": "rich_text" },
         { "name": "published_on", "field_type": "date" },
         { "name": "author", "field_type": "relation", "relation_to": "author", "relation_type": "belongs_to" }
       ]
     }'
   ```

   The answer lists the fields you sent plus two the engine adds. `id` holds each entry's id,
   and `author_id` holds the id of the author a post links to:

   ```json
   {
     "name": "post",
     "fields": [
       {"name":"author","field_type":"relation","required":false,"unique":false,"indexed":false,"relation_to":"author","relation_type":"belongs_to"},
       {"name":"author_id","field_type":"uid","required":false,"unique":false,"indexed":true,"system":true}
     ],
     "with_soft_delete": true,
     "with_draft_publish": true
   }
   ```

   The full answer also lists `id`, `title`, `body` and `published_on`, with the
   `display_name` and a new `version`.

</div>
</div>

These keys make up a definition:

| Key | Meaning |
|---|---|
| `name` | The machine name. Letters, digits and `_`, starting with a letter or `_`, at most 63 characters. Any other name answers `422` and changes nothing. A name that differs only in case from one your tenant holds, such as `Post` beside `post`, answers `409`. |
| `display_name` | The label the console shows. |
| `fields` | The fields, described in the next section. |
| `with_draft_publish` | Each entry carries a status. See [Statuses](#statuses). |
| `with_soft_delete` | A delete hides the entry instead of removing it. See [Soft delete](#soft-delete). |
| `with_created_at`, `with_updated_at` | Lists that timestamp among the fields. The console shows an entry's **Updated** time only when `with_updated_at` is set. |
| `indexes` | Indexes over several fields. See [Indexes over several fields](#indexes-over-several-fields). |
| `format_version` | The version of the definition format the body is written in. Leave it out or send `1`. Any other value answers `400` naming `1`, and nothing changes. Every read answers `1`. |

To check a definition before you send it, read its JSON Schema from
`GET /api/admin/schemas/json-schema`. See
[Check a definition before you save it](../features/schema-changes.md#check-a-definition-before-you-save-it).

Every entry gets an `id`, a `created_at` and an `updated_at` whether or not you list them.
Leave out `with_localization`. A content type that sets it reads back with a `deprecations`
list. [Localization](../features/localization.md) translates entries field by field instead.

Content types belong to a tenant. Two tenants can each define a `post`, and neither sees the
other's definition or entries. Both definitions share one table, though. A field one tenant
stores as text cannot be a number in the other, and that save answers `409`.

Any signed-in role can read content types. Creating, changing and deleting them takes the
`admin` or `super_admin` role.

## Fields

Each field in `fields` is an object with these keys:

| Key | Meaning |
|---|---|
| `name` | The field's name, with the same rules as the content type's name. |
| `field_type` | The kind of value, from the table below. Required: a field without one answers `422`. |
| `required` | A write without a value answers `422`. |
| `unique` | A value another entry of the same content type already holds in your tenant answers `409`. Any number of entries can leave an optional field empty, because an empty string in an optional unique `text`, `slug`, `rich_text` or `media` field is stored as `null`. So is one in any optional `email`, `url`, `uid`, `date` or `datetime` field. |
| `indexed` | Filtering and sorting on the field is fast. It changes nothing about what you write. |
| `default` | Filled in when a create leaves the field out. A default no create could store answers `422` at save, such as a `uid` not written in its 36 character form, a `date` or `datetime` in no form a write takes, or a `url` default the field's `url` rule refuses. |
| `validation` | Rules checked on every write, described below. |
| `help_text` | A hint shown with the field in the console's editor, at most 500 characters. |
| `no_ai` | Keeps the field from the [assistant](../features/ai-assistant.md#keep-a-field-from-the-assistant). |
| `options` | On a `text` field, the values it may hold. See [Choices](#choices). |
| `source` | On a `slug` field, the field a new entry's slug is built from. See [Slugs](#slugs). |
| `read_only` | The value is set when the entry is created and never changes after. See [Read-only fields](#read-only-fields). |
| `fields`, `repeatable` | On a `json` field, the fields its value holds, and whether it holds a list of them. See [Structured json fields](#structured-json-fields). |

The engine owns some fields: `id`, `created_at`, `updated_at` and a relation's `<field>_id`
column. Those take neither `help_text` nor `no_ai`, and a save that sets one answers `422`.
To keep a relation's column from the assistant, mark the relation itself.

| `field_type` | What it holds | What you send |
|---|---|---|
| `text` | Plain text | A string |
| `rich_text` | Formatted text | A string of HTML, cleaned on every write. A field with `"format": "document"` also takes a rich text document. See [Rich text](#rich-text). |
| `email` | An email address | A string. One that is not an address answers `422`. |
| `url` | A link | A string. Add the `url` rule below to refuse one that is not a URL. |
| `slug` | A URL segment, such as `hello-world` | A string of lowercase words joined by single hyphens, at most 255 characters. See [Slugs](#slugs). |
| `number` | A number | A JSON number |
| `integer` | A whole number up to 64 bits, from -9223372036854775808 to 9223372036854775807 | A JSON number. Answers return a JSON number. |
| `decimal` | An exact number with a declared precision and scale | A string, such as `"19.9"`, or a JSON number. Answers return a string with exactly `scale` digits after the point, such as `"19.90"`. |
| `boolean` | Yes or no | `true` or `false`. Anything else answers `422`. |
| `date` | A calendar date | `"2026-10-01"` |
| `datetime` | A moment in time | An RFC 3339 timestamp, such as `"2026-10-01T09:00:00Z"` |
| `json` | Structured data | Any JSON value, or the object or list its `fields` declare. A string is read as JSON text, and one that is not JSON answers `422` naming the field. |
| `media` | A file | A string that locates the file. The console stores the file's public link from the [media library](../features/media.md). |
| `relation` | A link to another entry | See [Relations](#relations). |
| `uid` | A unique identifier | A UUID string |

A `decimal` field takes two sizes:

- `precision` is how many digits it holds, from 1 to 38.
- `scale` is how many of those digits follow the point, from 0 to 30 and no more than
  `precision`.

A field that sets neither holds 18 digits, 2 of them after the point. A value with more
digits than the field holds answers `422`. It is never rounded.

JavaScript's `JSON.parse` rounds an integer past 9007199254740991, so a browser reads a larger
`integer` value wrong. When a browser client needs larger values exactly, use a `decimal` field
with `scale` 0, which arrives as a string.

`validation` is a list of rules. Each names a `rule` and its `params`:

| Rule | Params | Refuses |
|---|---|---|
| `email`, `url` | none | A value that is not an address or a URL |
| `regex` | `pattern` | A value the pattern does not match |
| `enum` | `values` | A value not in the list |
| `min`, `max` | `min` or `max` | A number below or above it, or a string shorter or longer than it |
| `range` | `min` and `max` | Anything outside both bounds |

A post summary limited to 160 characters would be
`{ "name": "summary", "field_type": "text", "validation": [{ "rule": "max", "params": { "max": 160 } }] }`.

A content type can also carry `cross_field_validation` rules, each naming two fields in
`targets`:

- `required_with` refuses a write that fills the second field and leaves the first empty.
- `required_if` refuses a write that leaves the first field empty while the second holds one
  of the values in `params.values`.
- `lt_field`, `gt_field`, `lte_field` and `gte_field` compare two number fields. For example,
  a `max_age` must be at least the `min_age`.

A write that breaks any rule answers `422` with an `errors` list naming each field, and
nothing is stored.

A post that needs a `cover_note` once its `category` is `release` carries this rule:

```json
{ "rule": "required_if", "targets": ["cover_note", "category"], "params": { "values": ["release"] } }
```

A write that leaves `cover_note` empty while `category` is `release` answers `422` with the code
`SCHEMA_VALIDATION_REQUIRED_IF`, naming `cover_note`. The values match the way the second
field stores them:

- A number matches by its value, so `2` matches `"2"` and `2.0`.
- A date matches by its calendar date, and a datetime by its instant.
- A uid matches without regard to case.
- Any other value matches by its text.

An update is read laid over the stored entry, and is checked only when it names either field.
A save answers `422` for a rule that names a field twice, a relation, or a `json` field as the
one it reads. It does the same for an empty list of values, and for a value of a type the second
field cannot hold, such as a word for a `number` field. A value outside the second field's
`options` saves, and the rule then never applies, so list only the options you mean.

### Rich text

A `rich_text` field takes a `format`, `html` or `document`. A field that names none is `html`.
Set it in the definition you send to `POST /api/admin/schemas`. The console's schema builder
does not set it on the current release. A field whose entries hold values cannot change format.
That save answers `409` until those values are cleared.

**`html`** stores HTML. Every write cleans it and stores the cleaned HTML. That holds for the
Content API, the Admin API, GraphQL, an import and a flow. Cleaning works like this:

- It keeps paragraphs, headings, quotes one level deep, and bold, italic, underline, strike
  and inline code.
- It keeps bulleted and numbered lists up to four levels deep, code blocks, tables, horizontal
  rules and formulas written in TeX.
- It keeps an image whose address is `https` or a file of the
  [media library](../features/media.md). An image with any other address, such as `http` or a
  relative path, keeps only its alt text.
- An `h1` becomes an `h2`, and `h4` to `h6` become `h3`.
- It keeps a link to an `http`, `https`, `mailto` or `tel` address, a path on the same site or
  an anchor. A link to any other address, such as `javascript:`, keeps its text and loses the
  link.
- A styled span becomes the bold, italic, underline or strike it draws, and a `div` becomes a
  paragraph.
- Inline styles, scripts, style sheets, frames, forms and their inputs go. Any other element
  keeps its text.
- A value with no tags is plain text. Each run of lines between blank lines becomes its own
  paragraph. A character reference such as `&lt;` is read as the character it names.

Cleaning cleaned HTML gives the same HTML, so a value you read and write back does not change.
`null` and the empty string clear the field. An object or a list sent to an `html` field
answers `422`. So does a value whose cleaned content passes 256 KiB.

**`document`** stores the rich text document the [builder](../builder/index.md) writes, beside
the HTML drawn from it. A write sends one of two things:

- The document, as `{"document": {"type": "doc", "content": [...]}}`.
- A string of HTML, which is read into a document.

HTML sent beside a document is ignored, because the engine draws its own. A document that
breaks the format answers `422`, naming the field. An image in a document has to be a file of
the media library. A read answers the field as an object holding both, here for a field named
`body`:

```json
{
  "body": {
    "document": { "type": "doc", "content": [{ "type": "paragraph", "content": [{ "type": "text", "text": "First post." }] }] },
    "html": "<p>First post.</p>"
  }
}
```

The delivery routes, the change stream, GraphQL (as its `JSON` type) and gRPC serve a
`document` field the same way. Search indexes it by its HTML.

### Choices

`options` lists the values a `text` field may hold. A write of any other value answers `422`
with the code `SCHEMA_VALIDATION_ENUM`, naming the field. The console's entry form offers the
field as a choice of its options.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the **Content types** list.
2. Choose **Add field**, name it `category` and keep the type `text`.
3. Open **Help text and options** with the arrow on the field's row, and enter `news`,
   `guide` and `release` in **Options**, one a line.
4. Choose **Save**.

</div>
<div data-path="api">

Add the field to the `post` definition and send the whole definition again to
`POST /api/admin/schemas`:

```json
{ "name": "category", "field_type": "text", "options": ["news", "guide", "release"], "default": "news" }
```

</div>
</div>

A save answers `422` for options on any type but `text`, an empty list, an empty or repeated
value, and a `default` that is not one of them.

### Slugs

A `slug` field holds a URL segment: words of letters and digits joined by single hyphens,
lowercase where the script has case, at most 255 characters. Letters of every script count, so
`straße-42` and `καλημέρα-κόσμε` are slugs. Any other value answers `422` with the code
`SCHEMA_VALIDATION_SLUG`.

`source` names the field a slug is built from: a `text`, `email` or `url` field of the same
content type. A create that leaves the slug empty gets one built from that field, after the
defaults are filled in. The value is lowercased, every run of other characters becomes one
hyphen, and the result is trimmed and cut to 255 characters, so the title `Hello, World!`
builds `hello-world`. A source with no letter or digit builds nothing, and a required slug is
then refused as missing. An update never rebuilds a slug, so an address you published stays
where it is. Add `unique` to refuse a second entry with the same slug.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the **Content types** list.
2. Choose **Add field**, name it `permalink` and set its type to `slug`.
3. Pick `title` in **Built from**.
4. Choose **Save**.

</div>
<div data-path="api">

Add the field to the `post` definition and send the whole definition again to
`POST /api/admin/schemas`:

```json
{ "name": "permalink", "field_type": "slug", "source": "title", "unique": true }
```

</div>
</div>

A save answers `422` for a `source` on a field that is not a slug. It does the same for a
`source` that names no field, the slug itself, or a field that is not `text`, `email` or
`url`. Renaming the source field moves the `source` with it. A `slug` field belongs to your
content type. It is separate from the slug the
[Admin API's content routes](../features/content-lifecycle.md) give every entry.

### Read-only fields

`read_only` fixes a field's value once the entry exists. A create sets it or takes its
default. An update that changes a stored value answers `422` with the code
`SCHEMA_VALIDATION_READ_ONLY`, naming the field. An update may still fill a value that was
empty.

Both sides are read the way the database stores them. So `"3"` for `3`, a uid in capitals, a
datetime in another zone and an object with its keys in another order are no change. A stored
value sent back unchanged is not checked again, so a rule tightened since it was stored does
not refuse the update. Restoring a revision keeps the current value of each read-only field
and restores the rest.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the **Content types** list.
2. Choose **Add field**, name it `legacy_id`, keep the type `text` and tick **Read-only** on
   its row.
3. Choose **Save**.

Once an entry holds a value in the field, the entry form shows it disabled.

</div>
<div data-path="api">

Add the field to the `post` definition and send the whole definition again to
`POST /api/admin/schemas`:

```json
{ "name": "legacy_id", "field_type": "text", "read_only": true }
```

</div>
</div>

A save answers `422` for `read_only` on a field the engine owns and on a relation. Writes
through the Content API, GraphQL, the Admin API's content routes, flows and bulk import hold
read-only fields and build slugs. gRPC and incoming webhooks write without them on the
current release.

### Structured json fields

`fields` on a `json` field lists the fields its value holds, and `repeatable` makes the value a
list of such objects. A post's reading list holds a title, a link and a kind for each item:

```json
{
  "name": "reading_list",
  "field_type": "json",
  "repeatable": true,
  "fields": [
    { "name": "title", "field_type": "text", "required": true },
    { "name": "link", "field_type": "url" },
    { "name": "kind", "field_type": "text", "options": ["article", "video"] }
  ]
}
```

A write then sends a list:

```json
{ "reading_list": [{ "title": "Getting started", "link": "https://example.com/start", "kind": "article" }] }
```

Without `repeatable`, the value is one object whose keys are those fields. A key none of them
declares answers `422` with the code `VALIDATION_UNKNOWN_FIELD`. A refusal names the path of the
value, such as `reading_list[2].title`. An object where a list belongs, or a list where an
object belongs, answers `422` with the code `VALIDATION_FIELD_TYPE`. `null` clears the field,
and a repeatable field also takes an empty list. An update replaces the whole value.

A field inside takes every type but `relation`, `media` and `rich_text`. It takes `required`,
`help_text` and `validation`, `options` on a `text` field, `precision` and `scale` on a
`decimal` field, and `fields` and `repeatable` on a `json` field. Fields nest three levels deep
at most, counted from the field of the content type.

A value inside keeps its JSON kind, because nothing inside a json value converts it:

- A string for `text`, `slug`, `email`, `url`, `uid`, `date` and `datetime`.
- A JSON number for `number`, `integer` and `decimal`.
- `true` or `false` for `boolean`.

So `"42"` for an `integer` inside answers `422`, where a field of the content type takes it.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the **Content types** list.
2. Choose **Add field**, name it `reading_list` and set its type to `json`.
3. Choose **Add field to reading_list** for each field inside, and name and type it.
4. Tick **Repeatable**.
5. Choose **Save**.

The entry form shows a form of those fields. With **Repeatable** ticked, it shows a list of
them that you add to, remove from and put in order.

</div>
<div data-path="api">

Add the field above to the `post` definition and send the whole definition again to
`POST /api/admin/schemas`.

</div>
</div>

Adding or changing `fields` changes no column, so it runs no database statement. A save
answers `422` for `fields` or `repeatable` on a field that is not `json`, `repeatable` without
`fields`, a fourth level and a name repeated inside. A field inside refuses `unique`, `indexed`,
`private`, `no_ai`, `localized`, `read_only`, `default`, `system`, `source` and `format`, and a
save that sets one answers `422`.

### Indexes over several fields

`indexes` on the content type declares indexes over 2 to 15 of its fields, listed in the order
the index keys them. An index serves lookups within your tenant. A unique one refuses a second
entry of your tenant that holds the same values in all of its fields. An entry that leaves one
of them empty is never a duplicate.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Post** in the **Content types** list.
2. Under **Indexes**, choose **Add index**.
3. Pick `author`, then `published_on`, in **Add a field**. Drag a field to change the order.
4. Tick **Unique** for a unique index.
5. Choose **Save**.

</div>
<div data-path="api">

Add the key to the `post` definition and send the whole definition again to
`POST /api/admin/schemas`:

```json
{ "indexes": [{ "fields": ["author", "published_on"], "unique": false }] }
```

</div>
</div>

![A unique index over author and published_on is added to Post, its fields are dragged to show the order, and the content type is saved.](./media/data-model-index.mp4)

Name each field once, spelled as the content type spells it. Name a `belongs_to` relation by
its field, such as `author`, and the index keys its key column. Its column name, such as
`author_id`, is not a field of the type and answers `422`. A save answers `422` for a field the
engine owns, a `has_one`, `has_many` or `many_to_many` relation, a `json` or `rich_text` field,
and a second index over the same fields in the same order. It also answers `422`, naming the size, for an index whose entry could pass
the database's key limit: 3,072 bytes on MySQL, 1,700 on SQL Server and 2,704 on PostgreSQL,
with a text field counted at 255 characters.

A `text`, `slug`, `email`, `url` or `media` field in an index holds at most 255 characters on
every database, and a longer value answers `422`. A save that would bound a field already
holding a longer value answers `409` with the code `SCHEMA_RETYPE_BLOCKED`, saying how many of
your entries hold one. A field rename and a content type rename carry the indexes with them.
Removing an index drops it once no tenant's content type of that name declares it.

## Relations

A `relation` field takes `relation_to`, the content type it points at, and a
`relation_type`. In the blog, `post.author` is a `belongs_to`.

| `relation_type` | Where the link is stored | When the other entry is deleted |
|---|---|---|
| `belongs_to` | On this entry. It points at one entry of the other type. | This entry is deleted too when the field is `required`. Otherwise the link is cleared. |
| `many_to_many` | Beside both entries. Any number on each side. | Only the pairing goes. The entry it was paired with stays. |
| `has_one`, `has_many` | On the other side, in a `belongs_to` field there that points back here. | Follows that `belongs_to`. |

- A `belongs_to` is the only kind where `required` means anything.
- A `has_one` or `has_many` is set on the other entry. To list an author's posts, give
  `author` a `has_many` field with `relation_to: "post"`.
- A write may send a value for a `has_one` or `has_many` only when it equals what a read
  returns. So an entry read with `populate` saves back unchanged. Any other value answers
  `422` naming the field.
- Nothing enforces the "one" of a `has_one`. When several entries point here, the newest one
  you may read is served. Entries created at the same instant follow their id, highest first.
- `unique` and `indexed` are ignored on a relation.
- Setting a relation needs read access to the content type it points at, for every caller
  below admin. Without it, the write answers `422` with the message for an entry that does not
  exist. An API key needs the [read scope on that type](../features/api-keys.md#let-a-key-write-content)
  too.

A `has_one` or `has_many` reads the key of a `belongs_to` on the other content type that
points back here. Which key it reads depends on how many there are:

- **One such `belongs_to`.** Its key is read, whatever the field is called. The blog's
  works whether the post's field is `author` or `writer`.
- **Two.** Name the key column in `relation_fk_name`, such as
  `"relation_fk_name": "writer_id"`.
- **None.** A field on the other type named after this type plus `_id`, such as `author_id`,
  is read.

A save that adds or changes a `has_one` or `has_many` with no key to read answers `422`
naming the field.

### Read related entries

On the Content API, a `belongs_to` reads back as the linked entry's id under `<field>_id`,
such as `author_id`. Two query parameters return related entries in its place:

- `populate` takes a comma-separated list of relation fields, such as `?populate=author`. A
  dot path such as `author.team` follows a relation of the related entry. `*` follows every
  relation of the entry, and `author.*` every relation of the author.
- `depth` follows every relation that many levels down, such as `?depth=2`. It takes a whole
  number from 0 to 10, and any other value answers `400`.

`populate` and `depth` work on the list, the cursor list and the read by id. One read serves
at most:

- 5,000 related entries. An entry served under several entries counts once for each.
- 32 MiB of related data.
- 1,000 relation reads.

A read past any of these answers `400`. Its message says to name fewer relations, a smaller
depth or a smaller page. The
[public delivery routes](../features/content-delivery.md#the-url-grammar) keep their own,
smaller limits.

Some relations are left out of a populated read:

- A relation into a content type that was deleted is left out of the entry.
- A `has_one` or `has_many` with no key to read answers `400` naming the field when
  `populate` names it. It is left out when `*`, `author.*` or `depth` reaches it.
- A relation whose key an access rule hides from you on the other type is left out either way.

### Write many-to-many links

A `many_to_many` is written with the entry. On a create, an update or a bulk create, send the
field as a list of ids. A list of entries as `populate` returns them works too. The links are
written in the same transaction as the entry, and an update that names the field replaces its
links.

`GET /api/v1/content/{type}/{id}/relations/{field}` reads the links. A `PUT` on the same path
with `{"ids": ["<id>", "<id>"]}` replaces them and answers `204`. One write sets at most
1,000 ids on a `many_to_many` field, counting an id sent twice as two. A list over that
answers `422` naming the field, and nothing is written. A `many_to_many` from a content type
to itself keeps no links, and a value sent for one answers `422` naming the field.

Relations behave the same on PostgreSQL, MySQL and SQL Server.

## Entries

Your site or app writes entries through the Content API, with the field values under
`data`. You need a token in `TOKEN`, as in the API steps above.

1. Create an author:

   ```bash
   curl -X POST http://localhost:3002/api/v1/content/author \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"data": {"name": "Ada Lovelace", "email": "ada@example.com"}}'
   ```

   The engine answers `201` with the new entry. The top-level `id` is the entry's id:

   ```json
   {"created_at":"2026-12-17T16:24:19.936911Z","data":{"email":"[redacted-email]","id":"93c6a475-a96d-403b-8486-57e76d51a2f7","name":"Ada Lovelace"},"id":"93c6a475-a96d-403b-8486-57e76d51a2f7","updated_at":"2026-12-17T16:24:19.936911Z"}
   ```

   The address reads `[redacted-email]` because [PII masking](../features/pii-masking.md) is on
   for this install. Without it, you see the address you sent.

2. Keep the author's `id` from that answer:

   ```bash
   export AUTHOR_ID="<the id from the answer>"
   ```

3. Create a post that names the author in its `author` field:

   ```bash
   curl -X POST http://localhost:3002/api/v1/content/post \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"data": {"title": "Hello, world", "body": "<p>First post.</p>", "published_on": "2026-10-01", "author": "'"$AUTHOR_ID"'"}}'
   ```

   The answer holds the link as `author_id`. `_status` is `published` because the write named
   no status, and `deleted_at` is `null` because the post is not deleted:

   ```json
   {"id":"c1665d5e-993a-47b4-9243-e2d033e714e6","data":{"_status":"published","author_id":"93c6a475-a96d-403b-8486-57e76d51a2f7","body":"<p>First post.</p>","deleted_at":null,"id":"c1665d5e-993a-47b4-9243-e2d033e714e6","published_on":"2026-10-01","title":"Hello, world"},"created_at":"2026-12-17T16:24:19.980042Z","updated_at":"2026-12-17T16:24:19.980042Z"}
   ```

4. Keep the post's `id` from that answer:

   ```bash
   export POST_ID="<the id from the answer>"
   ```

5. Read the post with `?populate=author`:

   ```bash
   curl "http://localhost:3002/api/v1/content/post/$POST_ID?populate=author" \
     -H "Authorization: Bearer $TOKEN"
   ```

   The author's fields arrive inside the post, under `author`:

   ```json
   {"created_at":"2026-12-17T16:24:19.980042Z","data":{"_status":"published","author":{"created_at":"2026-12-17T16:24:19.936911Z","email":"[redacted-email]","id":"93c6a475-a96d-403b-8486-57e76d51a2f7","name":"Ada Lovelace","updated_at":"2026-12-17T16:24:19.936911Z"},"author_id":"93c6a475-a96d-403b-8486-57e76d51a2f7","body":"\u003cp\u003eFirst post.\u003c/p\u003e","deleted_at":null,"published_on":"2026-10-01","title":"Hello, world"},"id":"c1665d5e-993a-47b4-9243-e2d033e714e6","updated_at":"2026-12-17T16:24:19.980042Z"}
   ```

   This answer writes `<` and `>` as the JSON escapes `\u003c` and `\u003e`. A JSON parser reads
   them back as the same characters.

A list is `GET /api/v1/content/{type}`, newest first. It returns 25 entries at a time by
default and at most 200, paged with `limit` and `offset`. `?filters[<field>]=<value>` keeps
the entries whose field equals the value, and `?sort=-published_on` orders them newest date
first. Other operators, filters on a related entry's fields and every field a sort takes are
in [Filter and sort a list](../reference/api-endpoints.md#filter-and-sort-a-list).

### The Admin API

The console writes entries through the Admin API instead, at `/api/admin/content`. There an
entry also carries a **title**, a **slug** and a **status**, and its field values travel under
`body`. Both APIs write the same entries. An entry written through the Admin API is served by
the Content API under the same `id`.

| | Content API, `/api/v1/content/{type}` | Admin API, `/api/admin/content` |
|---|---|---|
| Used by | Your site, your app, your scripts | The console, admin scripts |
| Field values | Under `data` | Under `body`, beside `title`, `slug` and `status` |
| Who may write | `editor`, `admin`, `super_admin` | `admin`, `super_admin` |
| Rich text | Cleaned on every write | Cleaned on every write |
| Revisions, when history is on | A copy before every update | Numbered, from `1` |

On the Admin API the title and the slug are required. A write without one answers `400` with
`title is required` or `slug is required`. A slug is unique across the whole tenant, not only
within one content type. A second entry with the same slug answers `409` and names the
content type that holds it.
[Content lifecycle](../features/content-lifecycle.md) covers that API in full.

## Statuses

A content type with `with_draft_publish` gives each entry a status. The blog's `post` has
one. The `author` does not, so every author is live.

![An entry moves between draft, published and archived. Publish and Unpublish move it between draft and published, and a scheduled unpublish archives it. Every reader sees published entries, and only callers who may read drafts see the others.](images/entry-statuses.svg)

| Status | Meaning |
|---|---|
| `draft` | Work in progress. A new entry in the console starts here. |
| `published` | Live. `published_at` holds the time of a publish. A publish in the console or with the Admin API sets it each time. A publish with the Content API or in a release sets it only when the entry has none, and a rollback leaves it as it was. |
| `archived` | Retired, but kept. |

To take the blog's post offline and back on the Content API:

1. Unpublish it. The engine answers `204` with no body:

   ```bash
   curl -X PUT http://localhost:3002/api/v1/content/post/$POST_ID/unpublish \
     -H "Authorization: Bearer $TOKEN"
   ```

2. List the drafts. The `-g` flag stops curl from reading the brackets as a pattern:

   ```bash
   curl -g "http://localhost:3002/api/v1/content/post?filters[_status]=draft" \
     -H "Authorization: Bearer $TOKEN"
   ```

   The post is there with `_status` set to `draft`:

   ```json
   [{"id":"c1665d5e-993a-47b4-9243-e2d033e714e6","data":{"_status":"draft","author_id":"93c6a475-a96d-403b-8486-57e76d51a2f7","body":"<p>First post.</p>","deleted_at":null,"published_on":"2026-10-01","title":"Hello, world"},"created_at":"2026-12-17T16:24:19.980042Z","updated_at":"2026-12-17T16:26:10.632634Z"}]
   ```

3. Publish it again. The engine answers `204`:

   ```bash
   curl -X PUT http://localhost:3002/api/v1/content/post/$POST_ID/publish \
     -H "Authorization: Bearer $TOKEN"
   ```

These rules hold on the Content API:

- An entry created there takes the `_status` its `data` names. It is published when it names
  none.
- A list returns published entries only, unless a filter on `_status` names another status.
- Drafts and archived entries reach only a caller who may read drafts. That caller holds both
  the read and the update permission on the content type.
- An API key with no `admin` or `super_admin` role also needs the read and the update scope
  on the content type, such as `content:read` with `content:write`. See
  [access rules](../features/access-rules.md).
- Any other caller gets published entries only. A read by id of an entry that is not published
  answers `404`, and a status filter other than `published` answers `403`. Revisions and
  related entries leave unpublished ones out.
- A response that can carry drafts is served with `Cache-Control: private, no-store`, so no
  shared cache keeps it.

A status set in the console or through `/api/admin/content` holds on the Content API too.
The console and the Admin API set the status directly and can schedule a publish. See
[Drafts and publishing](../guides/user/drafts-and-publishing.md) for the console and
[Content lifecycle](../features/content-lifecycle.md) for the API.

## Soft delete

A content type with `with_soft_delete` keeps a deleted entry and hides it from every read. A
list leaves it out, and a read by id answers `404`. Without the switch, a delete removes the
entry. The blog's posts are soft deleted, so a post deleted by mistake is still in your
database.

## Revisions

LyEve keeps earlier versions of an entry when [content history](../features/content-history.md)
is on for its content type. History is off on a new install. An administrator turns it on for
every content type or for the ones they choose. Each API keeps versions its own way:

- **Admin API and console.** Every write that changes something keeps a numbered
  revision: the title, the body, the metadata, the status and a change note. A save that
  changes nothing keeps none. Revisions start at `1` and never change once written. You can
  compare two at a time. Restoring one writes a new revision with the old content.
- **Content API.** Every update first keeps a copy of the entry as it was.
  `GET /api/v1/content/{type}/{id}/revisions` lists the copies, newest first.
  `PUT /api/v1/content/{type}/{id}/revisions/{revision_id}/restore` writes one back and keeps
  a copy of what it replaced.

Revisions are kept for as long as the tenant's [retention](../features/content-history.md#retention)
says, and forever when it sets none. A free install reads each entry's newest revision and
the revisions of the last 30 days. A license with `content-pro` reads them all. See
[Content lifecycle](../features/content-lifecycle.md#how-far-back-you-can-read).

## Changing a content type

Send the definition again and the content type changes to match. Only what differs changes,
and existing entries keep their values. Removing a field keeps its data until a super admin
applies the removal, so a mistaken edit loses nothing.
[Schema changes](../features/schema-changes.md) covers previewing, renaming and applying
those changes.

## Where to go next

- [Your first content type](../getting-started/first-content-type.md): build and write one,
  step by step.
- [Schema changes](../features/schema-changes.md): change a content type safely.
- [Schema presets](../reference/schema-presets.md): start from ready-made content types.
- [Content lifecycle](../features/content-lifecycle.md): statuses, revisions and scheduling
  on the Admin API.
- [API endpoints](../reference/api-endpoints.md): every route that reads and writes entries.
