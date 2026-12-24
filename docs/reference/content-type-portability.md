---
title: Moving content types between projects
description: "Export content types as a portable bundle or declare them in configuration. Import them from JSON Schema, OpenAPI, Strapi, Contentful and WordPress."
sidebar:
  order: 2
covers:
  console: ["/admin/schema"]
  api: ["GET /api/admin/schemas/export", "POST /api/admin/schemas", "POST /api/admin/schemas/import"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

This page moves content type **definitions**: names, fields, relations and switches. It moves
no entries. One file format, the bundle, serves every job here. An export from one instance
is a file you can read, review and import on another.

| You want to | Use |
|---|---|
| Copy content types from one instance to another, such as staging to production | [Export](#export) on one, [import](#import) on the other |
| Keep the content model in your repository and apply it at startup | [Declaring content types in configuration](#declaring-content-types-in-configuration) |
| Start from the content model of a system you are leaving | [Importing from another system](#importing-from-another-system) |
| Move the entries as well | [Migrate existing content](../how-to/migrate-existing-content.md) |

To promote the model from a pipeline with these routes, see
[schema and flows as code](../how-to/schema-and-flows-as-code.md). What each key in a
definition means is on [the data model](../concepts/data-model.md) page.

## The bundle format

A bundle is a YAML or JSON file with a `schemas` list. This one defines two content types,
`author` and `post`, where each post belongs to one author:

```yaml
version: 1
schemas:
  - name: author
    display_name: Author
    fields:
      - {name: name, field_type: text, required: true}
      - {name: email, field_type: email, unique: true}

  - name: post
    display_name: Post
    with_draft_publish: true
    fields:
      - {name: title, field_type: text, required: true, indexed: true}
      - {name: body, field_type: rich_text}
      - {name: author, field_type: relation, relation_to: author, relation_type: belongs_to}
```

Each entry takes the same keys as `POST /api/admin/schemas`. Anything you can build in the
**Schema builder** can be written here.

A misspelled key is refused, not ignored. A bundle that spells `fields` as `field` answers
`422` with `parse bundle: json: unknown field "field"`. Without that check, it would import a
content type with no fields.

## Export

An export holds every content type in your tenant. It lists them in dependency order, so a
content type comes after the ones it points at.

<div class="paths">
<div data-path="console">

1. Open **Schema builder**.
2. Choose the three-dot button labeled **Import and export** in the toolbar.
3. Choose **Export as YAML** or **Export as JSON**.

The browser saves `lyeve-schemas.yaml` or `lyeve-schemas.json`.

</div>
<div data-path="api">

The export takes the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) needs the `schemas:read` grant.

```bash
curl http://localhost:3001/api/admin/schemas/export \
  -H "Authorization: Bearer $TOKEN" -o schemas.yaml

curl "http://localhost:3001/api/admin/schemas/export?format=json" \
  -H "Authorization: Bearer $TOKEN" -o schemas.json
```

YAML is the default. `?format=json` returns the same bundle as JSON.

</div>
</div>

Besides `schemas`, the file carries `version: 1` and `source: lyeve`. Each content type in it
also lists the fields the instance adds on its own, such as `id`, and every field switch
with its value.

## Import

Importing takes the `super_admin` role and a signed-in session. An admin token cannot import.
The import runs in two steps:

1. A dry run reports what would change and writes nothing.
2. Applying the same file makes the change.

<div class="paths">
<div data-path="console">

1. Open **Schema builder**, choose **Import and export**, then **Import**. The **Import
   content types** drawer opens. The menu offers **Import** only to a super admin.
2. Keep **LyEve export (YAML or JSON)** in **Where the definitions come from**.
3. Add the file under **Definition file**, or paste its text into **Or paste the
   definitions**. The file can be up to 4 MB.
4. Choose **Check**. Under **What importing does**, each content type shows a badge:
   **Creates**, **Changes** or **Unchanged**. Expand the line under it, such as
   **3 statements**, to read the SQL the import runs.
5. Read the statements, then choose **Import**. The drawer closes and a message says
   **Imported 2 content types**, with your own count.

**Import** replaces **Check** only when the file changes something. When every content type
already matches, the drawer says so and keeps **Check**.

![The Import content types drawer after Check, listing author and post with their badges and statement counts above the Import button.](images/content-type-import-check.png)

</div>
<div data-path="api">

Send the file to `POST /api/admin/schemas/import`, up to 4 MiB. Set `Content-Type` to
`application/yaml` for YAML, or `application/json` for JSON. `application/x-yaml` and
`text/yaml` work too.

```bash
curl -X POST http://localhost:3001/api/admin/schemas/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/yaml" \
  --data-binary @schemas.yaml
```

This is the dry run for the bundle above, on an instance that has neither content type yet:

```json
{
  "applied": false,
  "plan": {
    "schemas": [
      { "name": "author", "action": "create" },
      { "name": "post", "action": "create", "dependencies": ["author"] }
    ]
  }
}
```

Each content type in the dry run also carries `ddl`, the SQL statements the import would run.
Here `author` has 3 statements, starting with `CREATE TABLE IF NOT EXISTS "_author"`, and
`post` has 7.

`action` is one of three values:

| `action` | Meaning |
|---|---|
| `create` | The instance has no content type of this name. |
| `update` | The instance has one, and the file differs from it. |
| `unchanged` | The instance stores exactly this definition. It has no `ddl`. |

Read `ddl` before you apply, because a change can drop columns as well as add them.
`dependencies` names the content types this one points at.

Then send the same file with `?apply=true`:

```bash
curl -X POST "http://localhost:3001/api/admin/schemas/import?apply=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/yaml" \
  --data-binary @schemas.yaml
```

The answer has the same shape, with `"applied": true`.

</div>
</div>

A short file like the bundle above shows `update` after it was applied, with no `ddl`. The
instance stores more than the file says: the `id` field, the key field of each relation, and
every field switch the file leaves out. Applying it again runs no statement. To see
`unchanged`, import a file you exported from the instance.

### Order and references

A `belongs_to` field points at another content type, so that one has to exist first. An
import sorts the content types by what each one references, whatever order the file lists
them in.

Two content types can reference each other. The dry run then names both in `second_pass`,
and applying imports the pair in one call. The import creates both tables first, then adds
the relation fields once both exist.

A reference can point at a content type that is neither in the file nor already in your
tenant. The dry run lists that name under `missing` for each content type it affects:

```json
{ "name": "post", "action": "create", "dependencies": ["author"], "missing": ["author"] }
```

In the console, the drawer shows **Some content types point at ones that are not here** and
offers no **Import**. Applying the file with the API answers `409`, and nothing is applied:

```json
{
  "code": "conflict",
  "error": "the import references content types that are neither in the upload nor on this engine: post",
  "request_id": "3fd59cc145dfdb24657e45c28c4dc5ae"
}
```

Import the missing content type first, or add it to the file. A reference to a content type
that already exists is fine, so a project can move across a piece at a time.

## Declaring content types in configuration

Content types can live in `lyeve.yaml`, the configuration file beside your settings. A whole
project then stands up from a repository, with no clicks in LyEve Console.

This `lyeve.yaml` reads every file in the `schemas` folder next to it:

```yaml
$include: schemas/*.yaml

database:
  url: ${DATABASE_URL}
```

Each included file holds a `schemas` list in the bundle format:

```yaml
# schemas/article.yaml
schemas:
  - name: article
    fields:
      - {name: title, field_type: text, required: true}
```

The engine applies these content types at startup, in the default tenant:

- A content type named in the files is created, or brought up to date.
- A content type that exists only in the database is left alone. A file that does not
  mention a content type is no instruction to drop it and its entries.

To remove a content type, delete it through the
[schema routes](../features/schema-changes.md#delete-a-content-type).

If the declarations cannot be applied, the engine does not start. It never serves a
declared content type that differs from its configuration.
[Configuration](configuration.md) explains where the engine looks for `lyeve.yaml`.

## Importing from another system

A converter turns another system's definitions into a bundle. The dry run still comes first,
so you see the result before anything is written.

<div class="paths">
<div data-path="console">

1. Open **Schema builder**, choose **Import and export**, then **Import**.
2. In **Where the definitions come from**, pick the system: **JSON Schema**, **OpenAPI or
   Swagger components**, **Strapi content types**, **Contentful content model** or
   **WordPress (an ACF field-group export)**.
3. Add or paste the file that system exports, as the table below describes.
4. Choose **Check**. Under the plan, **Renamed to fit the naming rules** and **Read before
   importing** list what the conversion changed.
5. Read both lists, then choose **Import**.

</div>
<div data-path="api">

Add `from` to the import, with a value from the table below. Strapi keeps each content type
in a `schema.json` file:

```bash
curl -X POST "http://localhost:3001/api/admin/schemas/import?from=strapi" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @schema.json
```

Add `&apply=true` to apply it, as with a LyEve export.

</div>
</div>

| System | `from` | What to send |
|---|---|---|
| LyEve bundle | `lyeve` (the default) | An export from this or another instance |
| JSON Schema | `json-schema` | An object schema, or a map of named schemas |
| OpenAPI | `openapi` | A document with `components.schemas`. Swagger 2 `definitions` work too |
| Strapi | `strapi` | One `schema.json`, or a list of them |
| Contentful | `contentful` | A space export, a list of content types, or one content type |
| WordPress | `wordpress` | An ACF field-group export, optionally with `/wp-json/wp/v2/types` |

### What conversion changes

A converted import carries two more fields than a LyEve import: `renamed` and `notes`. Read
both before you apply.

Take a Strapi `product` type. It has a `productName` string, a repeatable `tags` component,
a password field `secret` and an enumeration `size`. Its dry run carries:

```json
{
  "renamed": { "product.product_name": "productName -> product_name" },
  "notes": [
    { "schema": "product", "field": "secret", "message": "field dropped: passwords are not carried between systems" },
    { "schema": "product", "field": "size", "message": "stored as text: the allowed values are not enforced by the column" },
    { "schema": "product", "field": "tags", "message": "component \"shared.tag\" kept as json: nested components are stored whole, not as related tables" }
  ]
}
```

`renamed` lists every name that had to change, because other systems allow names a content
type cannot have. `productName` becomes `product_name`, and `my-field` becomes `my_field`.
Check the renames before you move any entries, because the old names no longer exist.

`notes` lists everything that could not be carried across exactly. Conversion never drops a
field without a note:

- A Strapi component or dynamic zone becomes a `json` field.
- A Contentful link that accepts several content types has no single target, so it becomes
  `json`.
- A Strapi enumeration, or an ACF select, radio or button group, becomes a text field. Its
  allowed values are not enforced.
- A password field is dropped, not moved between systems.
- A relation stays a relation only when the content type it points at is in the same import.
  Otherwise it becomes `json`, and the note names what it pointed at. Import related types
  together for the best result.

WordPress is the loosest fit, because WordPress has no schema to export. Each post type gets
the core fields `title`, `slug`, `content`, `excerpt` and `published_at`, plus the fields its
ACF groups define. The post status becomes draft and publish: only a published post imports
as published. A field group attached to anything other than a post type, such as an options
page, has no content type to land in. The import skips it and reports it in `notes`.

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `no content type definitions in the request body` | The body is empty. |
| `403` | `insufficient permissions` | The account does not have the `super_admin` role. |
| `403` | `This route needs a signed-in session.` | The request used an admin token. |
| `409` | `the import references content types that are neither in the upload nor on this engine: <names>` | A reference has nothing to point at. Nothing was applied. |
| `413` | `content type definitions are too large` | The body is over 4 MiB. |
| `415` | `unsupported media type, expected application/json or multipart/form-data` | The `Content-Type` is not JSON or one of the YAML types. |
| `422` | The converter's reason, such as `parse bundle: json: unknown field "field"` | The file cannot be read, or a definition in it is invalid. |
| `422` | `unknown source "x": use lyeve, json-schema, openapi, strapi, contentful or wordpress` | `from` names no converter. |
