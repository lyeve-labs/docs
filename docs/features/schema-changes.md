---
title: Schema changes
description: "Change a live content type safely: preview the database statements and rename without losing data. Apply field removals when you are ready."
sidebar:
  order: 65
covers:
  api:
    - "DELETE /api/admin/schemas/{name}"
    - "DELETE /api/admin/schemas/{name}/rename"
    - "GET /api/admin/content/rich-text-repairs"
    - "GET /api/admin/localization/rich-text-repairs"
    - "GET /api/admin/migrate"
    - "GET /api/admin/schemas"
    - "GET /api/admin/schemas/batch-stats"
    - "GET /api/admin/schemas/canvas-layout"
    - "GET /api/admin/schemas/json-schema"
    - "GET /api/admin/schemas/{name}"
    - "GET /api/admin/schemas/{name}/history"
    - "GET /api/admin/schemas/{name}/stats"
    - "GET /api/v1/schemas"
    - "POST /api/admin/config-sync/export"
    - "POST /api/admin/migrate/apply"
    - "POST /api/admin/schemas"
    - "POST /api/admin/schemas/migrate"
    - "POST /api/admin/schemas/{name}/apply-pending"
    - "POST /api/admin/schemas/{name}/preview"
    - "POST /api/admin/schemas/{name}/preview-ddl"
    - "PUT /api/admin/schemas/canvas-layout"
    - "PUT /api/admin/schemas/{name}"
    - "PUT /api/admin/schemas/{name}/fields/{field}/rename"
    - "PUT /api/admin/schemas/{name}/rename"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install. The schema canvas and saving presets of your own need a license with the `schema-pro` feature, and moving configuration between instances needs `config-sync`. See [pricing](https://lyeve.com/pricing/).

A content type is the definition of one kind of entry, such as a post or a note: its name
and its fields. Each content type is stored in a database table, and each field is a column.

You can change a content type while your site keeps serving it. You send the new definition,
and LyEve changes only what differs, so existing entries keep their values. Before anything
runs, you can read the exact database statements a change would make. A removal never runs
by accident: the data stays until a super admin applies it.

:::tip[Best for]
- **Adding a field to a live content type.** Add `subtitle` to `post`, and every existing
  post keeps its content.
- **Checking a change before it runs.** Read the statements a save would make, including the
  ones that drop data.
- **Renaming without a migration.** Rename a field or a whole content type, and the data
  moves with it.
- **Removing a field with a safety net.** The column and its data stay until you apply the
  removal. Until then, adding the field back undoes a mistaken edit.
- **Starting over.** Delete a content type, or set its entries aside to take them back later.
:::

:::note[Use something else when]
- You want ready-made content types such as comments or forms.
  [Schema presets](../reference/schema-presets.md) create them in one call.
- You are moving content types to another instance or importing them from another CMS. See
  [content type portability](../reference/content-type-portability.md).
:::

What a content type holds, its fields, field types and relations, is explained on
[the data model](../concepts/data-model.md) page.

## How it works

Each save compares the new definition with the stored one and acts on the difference.
A queued change waits until a super admin applies it, and the data stays until then.

| You change | What happens |
|---|---|
| Add a field | Applied at once. Existing entries have no value for it. |
| Turn `required`, `unique` or `indexed` on or off | Applied at once. |
| Change `options`, `source`, `read_only`, `fields` or `repeatable` | Applied at once. No database statement runs, and the next write is checked against the new definition. |
| Add or remove an index in `indexes` | Applied at once. A removed index is dropped once no tenant's content type of that name declares it. |
| Change a field's type | Applied at once when every stored value converts exactly. Otherwise refused, as described below. |
| Make a field `rich_text` | Applied at once. Values the field already holds are cleaned in the background. |
| Remove a field, or turn off `with_soft_delete` or `with_draft_publish` | Queued. |
| Rename a field or the content type | Use the rename routes below. A definition that just uses the new name reads as one field added and one removed. |

### Changing a field's type

A change that would alter stored values is refused, and nothing changes:

- When no conversion keeps the values, such as a number to a boolean, the save answers `422`.
  The message advises you to add a new field of the new type and copy the values into it.
- When some entries hold a value the new type cannot store exactly, the save answers `409`.
  An example is `abc` in a text field made a number. The message says how many of your
  entries hold such a value. Change those values, or add a new field and copy.
- When the table holds more than 100,000 entries, the save answers `409` too, because the
  change cannot run inside a save. Content types of the same name in other tenants share the
  table, so their entries count.

A tenant is one separate workspace on the instance, with its own users and content.

### Making a field rich text

About 30 seconds after the save, LyEve cleans unsafe markup out of the values the field already
holds. It cleans the entries and their translations. This cleaning is called a repair. A repair that
fails is tried again later.

Two routes list the repairs that have not finished, in `data`:

- `GET /api/admin/content/rich-text-repairs` for entries.
- `GET /api/admin/localization/rich-text-repairs` for translations.

An empty list, `{"data":[]}`, means every repair finished. Each repair names its
`content_type` and `field`. It carries `attempts`, `next_attempt_at`, and the reason the last
attempt failed in `last_error`. The entries list also names the `phase`: `entries`, then `table`. The phase is
`refused` when the cleaning met a value it cannot clean, such as an object stored in an
`html` field.

A refused value keeps what it held, and the repair stops there. It carries
`needs_attention: true` and no `next_attempt_at`. In the entries list, `last_error` names up
to ten of the entries and rows that hold such a value. Write each named value again, and the
save cleans it or answers `422`. The repair leaves the list once a later save makes the field
`rich_text` again and that pass refuses nothing.

## Try it

This adds a field to a content type, removes another, and applies the removal. Applying a
removal takes a user with the `super_admin` role. For the console steps, sign in to LyEve
Console as one. For the API steps, put a token for one in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to sign in and get one.

**1. Create a `note` content type with a `title` and a `color` field.**

<div class="paths">
<div data-path="console">

1. Open **Schema builder** in the sidebar.
2. Choose **New content type** in the toolbar.
3. Enter `Note` in **Display name** and `note` in **Machine name**. The machine name is the
   table name and the API path.
4. Choose **Add field**, enter `title` as its name, keep the type `text`, and tick **Req**.
   **Req** makes the field required.
5. Choose **Add field** again and enter `color` as its name.
6. Choose **Save**.

The toolbar now shows **Note**, `_note` and **Saved**. `_note` is the table that holds the
entries. [Your first content type](../getting-started/first-content-type.md) goes through
the editor in more detail.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "note", "display_name": "Note", "fields": [{"name": "title", "field_type": "text", "required": true}, {"name": "color", "field_type": "text"}]}'
```

The answer is `200` with the stored definition:

```json
{
  "name": "note",
  "display_name": "Note",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false},
    {"name": "color", "field_type": "text", "required": false, "unique": false, "indexed": false}
  ],
  "version": "a06ee270bc0602bda20af0eae11375f4",
  "format_version": 1
}
```

Every content type starts with the `id` field, which LyEve adds. `version` names this state
of the definition, and it changes with every save.

</div>
</div>

**2. Preview a change that adds `pinned` and drops `color`.** Nothing changes yet.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Note** in the content type list.
2. Choose **Add field**, enter `pinned` as its name, and pick `boolean` as its type.
3. Remove `color` with the remove button at the end of its row. The toolbar reads
   **Unsaved changes**.
4. Choose **Preview DDL** in the toolbar.

The **Preview DDL** dialog lists two statements, each with its SQL. The first is
**add column _note.pinned**, and **Down SQL** shows the statement that undoes it. The second
is **drop column _note.color**, marked **Queued**. It says the statement drops data, so
saving queues it and it runs only when a super admin applies it from **History**. The SQL is
written for your database. Choose **Close**.

</div>
<div data-path="api">

Send the definition you want, without the `name`:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/note/preview-ddl \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"display_name": "Note", "fields": [{"name": "title", "field_type": "text", "required": true}, {"name": "pinned", "field_type": "boolean"}]}'
```

```json
{
  "statements": [
    {
      "description": "add column _note.pinned",
      "sql": "ALTER TABLE \"_note\" ADD COLUMN IF NOT EXISTS \"pinned\" BOOLEAN",
      "down_sql": "ALTER TABLE \"_note\" DROP COLUMN IF EXISTS \"pinned\""
    },
    {
      "description": "drop column _note.color",
      "sql": "ALTER TABLE \"_note\" DROP COLUMN IF EXISTS \"color\"",
      "down_sql": "-- no safe undo for drop of _note.color",
      "destructive": true
    }
  ]
}
```

Each statement has its `sql` and a `down_sql` that undoes it. `"destructive": true` marks a
statement the save queues instead of running. The SQL is written for your database,
PostgreSQL here.

</div>
</div>

**3. Save the change.**

<div class="paths">
<div data-path="console">

1. Choose **Save** in the toolbar. A dialog asks you to confirm, under the title
   **This save changes columns that hold data**. It says how many rows `note` holds and
   lists the same two statements. It also says the `color` column and its data stay in the
   table until the queued change is applied from **History**.
2. Choose **Save** in the dialog.

The toolbar reads **Saved**, and the top bar shows **1 pending migration**.

![A boolean field is added to Note and color is removed, the preview marks the drop as queued, and the confirmed save leaves one pending migration.](./media/schema-changes-remove-field.mp4)

</div>
<div data-path="api">

Send the same definition with its name:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "note", "display_name": "Note", "fields": [{"name": "title", "field_type": "text", "required": true}, {"name": "pinned", "field_type": "boolean"}]}'
```

The answer is `200` with the stored definition. It lists `pinned` and no `color`, and it
carries a new `version`. The `pinned` column exists now. The `color` column and its values are still
stored.

</div>
</div>

**4. See what is queued.**

<div class="paths">
<div data-path="console">

1. Keep **Note** open. The top bar shows **1 pending migration**.
2. Choose the **History** tab above the definition. Only a super admin sees it.

The tab lists the statements run on the table, newest first. Above them, **1 queued change**
says the columns and their data stay until you apply them, beside an **Apply** button. The
drop of `color` reads **Queued**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/schemas/note/history \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists each statement, newest first. This is the queued one:

```json
{
  "entries": [
    {
      "version": 4,
      "description": "drop column _note.color",
      "up_sql": "ALTER TABLE \"_note\" DROP COLUMN IF EXISTS \"color\"",
      "down_sql": "-- no safe undo for drop of _note.color",
      "state": "pending",
      "applied_by": "admin-server",
      "tenant": "default",
      "created_at": "2026-12-17T16:06:20.155948Z"
    }
  ],
  "limit": 200,
  "pending": 1
}
```

`entries` also holds the three applied statements that created the table, its index and the
`pinned` column. `state` is `applied`, `pending`, `failed` or `canceled`. `pending` counts the
queued statements, and `limit` is the most entries the answer lists.

</div>
</div>

**5. Apply the removal.**

<div class="paths">
<div data-path="console">

1. In the **History** tab, choose **Apply**. A dialog asks **Apply 1 queued change to note?**
   It says how many rows the table holds. It also warns that the dropped column's data is
   gone for every tenant that defines `note`.
2. Choose **Apply** in the dialog.

The drop of `color` now reads **Applied**, and the top bar reads **Database synced**.

![The History tab of Note shows one queued change, and Apply runs the drop of color so the database reads synced.](./media/schema-changes-apply.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas/note/apply-pending \
  -H "Authorization: Bearer $TOKEN"
```

```json
{ "applied": 1, "canceled": 0 }
```

`applied` counts the statements that ran. `canceled` counts queued drops of a column that a
later save used again, which are canceled instead of run.

</div>
</div>

## Preview a change

Two routes answer the statements a definition would run, and change nothing:

- `POST /api/admin/schemas/{name}/preview-ddl` marks each queued statement with
  `"destructive": true`. The console's Schema builder reads this one.
- `POST /api/admin/schemas/{name}/preview` answers the same statements without the mark.

Each statement has a `description`, its `sql`, and a `down_sql` that undoes it where that is
possible. The name in the path wins over a name in the body. A name that has no content type
yet answers the statements that would create its table. The body may be what a read
answered, with its `version` and `deprecations`, which the preview ignores.

## Check a definition before you save it

`GET /api/admin/schemas/json-schema` answers the JSON Schema (draft 2020-12) of the body a save
takes, and needs the `admin` role. It lists every key of a content type and of a field, with
the field types, relation types, rich text formats and rule names a save accepts. Each object
in it refuses a key it does not declare, as a save does. Point an editor or a script at it to
check a definition before you send it.

A body with a key a definition does not take answers `400` with the code
`VALIDATION_UNKNOWN_FIELD`. The message names where the key sits, such as
`The request has a key that is not recognized at "fields[2].requird". Remove the key, or correct its spelling.` A save, an update,
a preview and both renames answer it the same way.

A save, an update or a preview that refuses a field, an index or a cross-field rule answers
`422` with the code `SCHEMA_DEFINITION_INVALID`. Its `params` say where, so a client can point
at the control without reading the message:

| Param | Holds |
|---|---|
| `field` | The field's path, such as `size`, or `lines.sku` for a field inside a `json` field. Absent for an index or a cross-field rule. |
| `key` | The definition key refused, such as `options`, `source`, `read_only`, `fields`, `repeatable`, `default`, `field_type`, `validation`, `indexes` or `cross_field_validation`. |
| `index` | The position in `indexes`, when `key` is `indexes`. |

```json
{
  "error": "invalid content type: field \"size\": validation error: option \"s\" is listed twice",
  "code": "SCHEMA_DEFINITION_INVALID",
  "params": { "field": "size", "key": "options" }
}
```

The answer also carries a `request_id`.

## Save a change

`POST /api/admin/schemas` creates a content type or updates the one with the same name. It
takes `admin` or `super_admin`. Without a condition it replaces a content type of that name.
Send one of two headers to make it refuse instead:

- `If-None-Match: *` creates only. A name that already has a content type answers `412` with
  the code `SCHEMA_EXISTS`.
- `If-Match: "<version>"` updates only the definition at that version. Every read answers its
  `version`, and `GET /api/admin/schemas/{name}` also sends it as the `ETag` header. A content
  type saved since that read, or one that does not exist, answers `412` with the code
  `SCHEMA_VERSION_MISMATCH`. `If-Match: *` matches any version of a content type that exists.

A refused save changes nothing. The console's Schema builder sends one of the two on every save.

`PUT /api/admin/schemas/{name}` replaces the definition of a content type that exists. It
takes `admin` or `super_admin`. It honors `If-Match` as `POST` does, and a request without it
replaces whatever version is stored. A content type that does not exist answers `404`, or `412` when the
request carries `If-Match`. It refuses an invalid definition with `422`, as `POST` does, and
a body that names another content type than the path answers `422` too. You can send back
the answer of a `GET` on the same content type as the body: `version` and `deprecations` are
read-only and ignored.

Both answer `200` with the stored definition, and every save is recorded in the
[audit log](audit-log.md).

## Rename a content type or a field

To rename a field:

<div class="paths">
<div data-path="console">

1. Open the content type in **Schema builder**.
2. Type the new name over the old one in the field's row, such as `starred` over `pinned`.
3. Choose **Preview DDL** to check the change. The dialog says
   `Renames pinned to starred. The data moves with it.`
4. Choose **Save**, then **Save** again in the dialog
   **This save changes columns that hold data**.

The toolbar reads **Saved**, and the field row shows the new name.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/schemas/note/fields/pinned/rename \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"new_name": "starred"}'
```

```json
{ "new_field": "starred", "old_field": "pinned", "schema": "note", "version": "f6de889b863526a850fc245d0c6e41a1" }
```

The column keeps its data under the new name. `version` is the definition's new version, for
your next `If-Match`.

</div>
</div>

To rename the content type itself:

<div class="paths">
<div data-path="console">

1. Open the content type in **Schema builder**. Save or undo any unsaved changes first,
   because **Rename** is off while there are some.
2. Choose **Rename** beside **Machine name**.
3. Enter the new name in **New machine name**.
4. Choose **Rename**.

The editor opens the content type under its new name.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/schemas/note/rename \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"new_name": "memo"}'
```

The answer is `200` with the stored definition under the new name.

</div>
</div>

A renamed content type's Content API path moves to the new name, and its entries move with
it. A name another content type already uses answers `409`.

A rename that stops before it finishes holds both names. Until it ends, a save, a rename or a
delete of either name answers `409`. Running the same rename again, or restarting the
service, finishes it. To go back instead, send `DELETE /api/admin/schemas/{name}/rename` with
either name. The content type and its entries return to the old name, and the answer is its
definition. A name that no unfinished rename of your tenant holds answers `404`.

## Apply removals

A removal waits in a queue until a super admin applies it. Every tenant that defines a
content type of that name shares its table, so a drop changes their data too. A queued removal whose field a later definition uses again is canceled instead of
run.

| To | Call |
|---|---|
| See one content type's statements and what is queued | `GET /api/admin/schemas/{name}/history` |
| Apply one content type's queue | `POST /api/admin/schemas/{name}/apply-pending` |
| See every queued statement, by content type | `GET /api/admin/migrate` |
| Apply every queue | `POST /api/admin/migrate/apply`, or `POST /api/admin/schemas/migrate`, which also answers a `message` |

The three routes that apply take a signed-in session, so an admin token cannot call them.

In the console, the **History** tab applies one content type's queue, as in step 5 above.
The top bar also applies every queue:

1. Choose **1 pending migration** in the top bar. The count is the number of queued
   statements.
2. Read the dialog. It lists each queued statement with its content type, and marks each drop
   or clear with **Destroys data**.
3. Choose **Apply 1 migration**.

The top bar then reads **Database synced**. If the queue changes while the dialog is open,
the apply is refused and the dialog shows the new queue.

## Delete a content type

<div class="paths">
<div data-path="console">

1. Open the content type in **Schema builder**.
2. Choose the delete button, the trash icon between **Preview DDL** and **Save**.
3. Read the dialog **Delete content type memo?** It says the definition and its table go.
   When the table holds rows, it also says how many go with it.
4. Choose **Delete**.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/schemas/memo \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. Deleting a content type that does not exist also answers
`204`.

</div>
</div>

The delete removes the definition and your tenant's entries. The table goes when no other
tenant defines a content type of that name.

Keeping the entries is API only. Add `?content=soft` to the delete, and the entries the
console wrote (their title, slug and body) are marked deleted instead. A content type you
create again under the same name can take them back. The rows of the table go either way.

## Work on the schema canvas

The Schema builder has two views, **List** and **Canvas**. The list editor is free on every
install and builds every field type and every relation. The canvas needs a license with the
`schema-pro` feature. It draws each content type as a box and each relation as a line
between two boxes, so you see the whole model at once.

On the canvas you can:

- **Edit a content type.** Pick its box, and the same editor the list view shows opens beside
  the diagram.
- **Add a field.** Start it from the box it belongs to.
- **Add a relation.** Draw it from one box to the content type it points at.
- **Arrange the diagram.** Drag the boxes where you want them, as below.

Without `schema-pro`, choosing **Canvas** shows a **Schema canvas** notice. It says what the
canvas does and that your license does not include it, and the list editor works as before.
If a license lapses, the saved layout stays. The canvas opens in the same arrangement once
the license is back.

To arrange the diagram:

<div class="paths">
<div data-path="console">

1. Open **Schema builder**.
2. Choose **Canvas** beside **List** in the toolbar.
3. Drag a box by its title to where you want it.

The layout saves a moment after you stop. Every admin of the tenant opens the same diagram,
after a reload too.

</div>
<div data-path="api">

`PUT /api/admin/schemas/canvas-layout` replaces the saved layout. `positions` maps each
content type name to where its box sits. The layout is capped at 256 KiB, and the route
answers `402` without `schema-pro`:

```bash
curl -X PUT http://localhost:3001/api/admin/schemas/canvas-layout \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"positions": {"note": {"x": 120, "y": 40}}}'
```

```json
{
  "positions": {"note": {"x": 120, "y": 40}},
  "updated_at": "2026-12-17T16:06:20.195236Z",
  "updated_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "licensed": true
}
```

`updated_by` is the id of the user who saved it. `licensed` says whether this install has
`schema-pro`.

</div>
</div>

`GET` on the same path reads the saved layout on any install, including one a console drag
saved. `schema-pro` is in beta, so the layout's fields can still change before it is marked
stable.

## Move configuration between instances

With a license that carries `config-sync`, a super admin exports one bundle from this
instance. The bundle holds the content types, flows, access rules, webhooks and a few
settings, sealed with a passphrase. The super admin then compares it with another instance,
dry runs it and applies it there. See [Promote configuration](promote-configuration.md).
Moving one content type at a time stays free, as described in
[Keep the content model and flows in Git](../how-to/schema-and-flows-as-code.md).

## Limits

Every route that changes a content type spends one budget per tenant: 2,000 changes in any
five minutes.

- A save, a delete, a rename, the abandon of a rename and each run of queued changes count
  one change.
- A preset apply, a preset import and a configuration bundle apply count one change for each
  content type they create or change. They are refused whole when the budget cannot cover
  them.
- Reads and previews spend nothing.

Past the budget the answer is `429` with a `Retry-After` header:

```json
{ "error": "content type mutation rate limit exceeded", "retry_after": 120 }
```

A save that would take a content type's table past what the database allows is refused with
`422` before anything changes. The limits are the database's own:

- PostgreSQL: 1,600 columns.
- MySQL: 1,017 columns, 64 indexes and its row sizes.
- SQL Server: 1,024 columns, 999 indexes and an 8,060-byte row.

Content types of the same name in other tenants share the table, so their fields count too.
A save that takes a table no further past a limit still goes through. A table already past
one still takes relabels and removals.

When two engine replicas change the same content type at once, one answers `503` with
`Retry-After: 1`. Send the request again.

## Settings

Schema changes have no settings of their own. They run on every install. If you set
`LYEVE_PLUGINS` to choose which features start, include `schema` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

`GET /api/admin/schemas`, `GET /api/admin/schemas/{name}`, its `stats` and
`GET /api/admin/schemas/batch-stats` also accept an
[admin token](../how-to/admin-tokens.md) with the `schemas:read` grant. Every other admin
route takes a signed-in session.

<details>
<summary>Content type routes</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/schemas` | signed in | List content types. |
| `GET` | `/api/admin/schemas/{name}` | signed in | One content type, with its `version` as the `ETag`. |
| `GET` | `/api/admin/schemas/{name}/stats` | signed in | Your tenant's entry count as `rows`, the `table`, and `last_updated`. |
| `GET` | `/api/admin/schemas/batch-stats` | signed in | The same figures for many content types in one call, as a list with each type's `name`, sorted by name. `names` takes up to 200 names, comma separated, and more answers `422`. Without `names`, it covers every content type of your tenant, and a tenant with more than 200 answers `422`. A name you cannot read or that does not exist is left out. |
| `POST` | `/api/admin/schemas` | `admin` | Create or update a content type. |
| `PUT` | `/api/admin/schemas/{name}` | `admin` | Replace a content type's definition. |
| `DELETE` | `/api/admin/schemas/{name}` | `admin` | Delete a content type and its entries. `?content=soft` keeps the entries. |
| `PUT` | `/api/admin/schemas/{name}/rename` | `admin` | Rename a content type. Body: `new_name`. |
| `DELETE` | `/api/admin/schemas/{name}/rename` | `admin` | Abandon a rename that stopped partway. `{name}` is either name. |
| `PUT` | `/api/admin/schemas/{name}/fields/{field}/rename` | `admin` | Rename a field and keep its data. Body: `new_name`. |
| `POST` | `/api/admin/schemas/{name}/preview-ddl` | `admin` | The statements a definition would run, with queued ones marked. |
| `POST` | `/api/admin/schemas/{name}/preview` | `admin` | The same statements, unmarked. |
| `GET` | `/api/admin/schemas/{name}/history` | `super_admin` | The statements recorded for a content type, newest first, and how many are pending. |
| `POST` | `/api/admin/schemas/{name}/apply-pending` | `super_admin`, signed-in session | Apply one content type's queue. |
| `GET` | `/api/admin/migrate` | `super_admin` | Every queued statement, by content type. |
| `POST` | `/api/admin/migrate/apply` | `super_admin`, signed-in session | Apply every queue. Writes an audit entry naming the caller. |
| `POST` | `/api/admin/schemas/migrate` | `super_admin`, signed-in session | Apply every queue and report the count. Writes an audit entry naming the caller. |
| `GET`, `PUT` | `/api/admin/schemas/canvas-layout` | `admin` | Read or save the canvas layout. Saving needs `schema-pro`. |
| `GET` | `/api/admin/schemas/json-schema` | `admin` | The JSON Schema of the body a save takes. See [Check a definition before you save it](#check-a-definition-before-you-save-it). |
| `POST` | `/api/admin/config-sync/export`, `.../diff`, `.../apply` | `super_admin`, signed-in session | Export, compare or apply a configuration bundle. Needs `config-sync`. See [Promote configuration](promote-configuration.md). |
| `GET` | `/api/v1/schemas`, `/api/v1/schemas/{name}` | signed in, or an API key | Read content types from the Content API. The list holds only the types the caller may read, and a read of any other answers `403`. |

</details>

## Errors

The two you meet most:

- `422` with the reason, such as an invalid name or an unknown `field_type`, when
  `POST /api/admin/schemas` refuses a definition. Nothing changes.
- `429` `content type mutation rate limit exceeded` past 2,000 changes in five minutes.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON` | The body is not JSON. |
| `400` | `The request has a key that is not recognized at "<path>". Remove the key, or correct its spelling.`, code `VALIDATION_UNKNOWN_FIELD` | A save, an update, a preview or a rename with a key it does not take, such as `fields[2].requird`. |
| `400` | `This content type uses format_version 2, which is not supported. Set format_version to 1, or leave it out.` | A save, an update or a preview whose `format_version` is not `1`. |
| `402` | `payment_required` | Saving the canvas layout needs `schema-pro`, or a configuration bundle route needs `config-sync`. |
| `404` | `content type not found` or `field not found in content type` | Unknown name. |
| `404` | `no unfinished rename of this content type` | An abandon names a content type no unfinished rename of your tenant holds. |
| `404` | `the rename of this content type ended before it could be abandoned: it finished, or another request abandoned it` | The rename ended while the abandon waited. |
| `409` | `a content type with that name already exists` | A rename onto a name in use. |
| `409` | A message that starts `A rename of this content type` and says it has not finished | A save or delete of a name an unfinished rename holds. Run the rename again, or abandon it. |
| `409` | A message that starts `The field "<name>" cannot change from` | A type change that stored values block. See [Changing a field's type](#changing-a-fields-type). |
| `409` | A message that starts `The key of this relation cannot be added` | Rows the table already holds have values the new relation key would refuse. Apply the queued changes, or give the relation a key column of its own. |
| `409` | `the rename cannot be abandoned: a content type of another tenant holds its old name` | Another tenant created a content type under the old name. |
| `409` | A message that starts `This content type conflicts with its table` | Another tenant's content type of the same name stores the field as another type, or with a name that differs only in case. |
| `409` | `Could not change the table of this content type. Make sure existing entries fit the change, such as each entry having its own value in a field you made unique, then save again.` | The entries the table already holds do not fit the change, such as two entries with one value in a field made unique. Nothing changes. |
| `412` | `a content type of this name already exists, and this write was sent to create one only`, code `SCHEMA_EXISTS` | `POST` with `If-None-Match: *` names a content type that exists. |
| `412` | `the content type changed since the version this write was sent with: read it again and make the change on what it holds now`, code `SCHEMA_VERSION_MISMATCH` | `POST`, `PUT` or a field rename with `If-Match` names a version the content type is no longer at, or `PUT` with `If-Match` names a content type that does not exist. |
| `413` | `layout too large` | The canvas layout is over 256 KiB. |
| `422` | `Give the content type a name.` | `POST` with no `name`. |
| `422` | `the body names another content type than the URL` | `PUT` with a body whose `name` differs from the name in the path. |
| `422` | `invalid content type: ...` | `POST` or `PUT` with an invalid name, field or option, two fields of one name in any case, or a relation field with no `relation_to`. A refusal of a field, an index or a cross-field rule carries the code `SCHEMA_DEFINITION_INVALID` and `params`. See [Check a definition before you save it](#check-a-definition-before-you-save-it). |
| `422` | A message that starts `The field "<name>" cannot change from` | A type change no conversion can make. |
| `422` | `This name is reserved for content types LyEve manages. Choose another name.`, code `schema_name_reserved` | A create or rename onto a reserved name, among them `presets`, `export`, `import` and `migrate`. A tenant that already holds one of these four keeps it. |
| `422` | A message that says `the table of this content type can have at most` and names the limit | A save that would take the table past the database's column, index or row size limit. Nothing changes. |
| `422` | `new_name is required`, `new_name must differ from current name` or `new_name must differ from current field name` | Bad rename body. |
| `422` | `content must be hard or soft` | Bad `content` on delete. |
| `429` | `content type mutation rate limit exceeded` | Over 2,000 changes in five minutes. |
| `503` | `another session holds a lock this content type change needs; retry in 1s` | Another replica or session is changing the same content type. Retry after the `Retry-After` second. |
| `503` | `another instance is applying DDL; retry in 1s` | Another replica is applying the same content type's queue. Retry after the `Retry-After` second. |
| `503` | `a lock on this content type's tables is held elsewhere: retry in a few seconds` | An abandon waited on a lock another session holds. Retry after the `Retry-After` seconds. |
| `503` | `Could not change the table of this content type. Try again in a moment.` | The database could not run the change. Nothing changes. |
| `503` | A static message | The database could not be reached. |

</details>

## Related

- [Data model](../concepts/data-model.md): fields, field types and relations.
- [Schema presets](../reference/schema-presets.md): ready-made content types in one call.
- [Content type portability](../reference/content-type-portability.md): export, import and
  keep definitions in your repository.
- [Your first content type](../getting-started/first-content-type.md): build one step by
  step.
