---
title: "3. Model your content"
description: "Create the trip and trip_stop content types of the travel guide in the schema builder or over the Admin API, preview the database change, link them with a relation and turn on drafts."
sidebar:
  order: 3
covers:
  console:
    - "/admin/schema"
  api:
    - "POST /api/admin/schemas"
    - "POST /api/admin/schemas/{name}/preview-ddl"
    - "GET /api/admin/schemas/{name}/history"
    - "POST /api/admin/schemas/{name}/apply-pending"
    - "GET /api/admin/schemas/export"
    - "GET /api/admin/schemas/canvas-layout"
    - "PUT /api/admin/schemas/canvas-layout"
verified:
  engine: v0.68.0
  console: v0.34.0
---

A content type defines one kind of entry, its fields and the table that stores it. In this
lesson you create the two content types of the travel guide: `trip`, one journey, and
`trip_stop`, one place on it, linked to its trip. You need the super admin from
[lesson 1](run-lyeve.md). The API steps need the session token from lesson 1's sign-in in
`TOKEN`.

Saving a content type runs the database change at once, so these steps work on a fresh install.
On an instance that already holds a `trip` or a `trip_stop`, pick other names. Saving a
definition under a name that exists replaces it.

## The schema builder

> **Included free** on every install.

Open **Schema builder** in the sidebar. The list of content types sits on the left, with
**Filter content types** above it. The editor sits on the right. The toolbar runs along the top.

![The schema builder with Trip open: the list filtered to trip, the toolbar with the Saved badge, and the Definition tab with each field's type and flags.](./images/model-content-schema-builder.png)

| Part | What it does |
|---|---|
| **List**, **Canvas** | Switch between the list editor and the diagram |
| **New content type** | Starts a new content type |
| **Presets** | Creates a ready-made set of content types, such as comments or forms, in one step |
| The **...** button | **Import and export**: **Export as YAML**, **Export as JSON**, and **Import** for a super admin |
| **Undo**, **Redo** | Step through your unsaved edits |
| **Preview DDL** | Shows the database statements a save would run, without running them |
| The trash button | Deletes the open content type, its table and its entries, after you confirm |
| **Save** | Saves the content type and runs the change |
| The badge beside the name | **Not saved yet** for a new type, **Unsaved changes** after an edit, **Saved** once saved |
| **Display name**, **Machine name** | The label the console shows, and the name the APIs and the table use. **Rename** changes the machine name of a saved type |
| **Table settings** | The system columns (`created_at`, `updated_at`, `soft_delete`) and **Draft and publish** |
| **Transports**, **Public delivery** | Where the content type is served (REST, GraphQL and gRPC), which lesson 11 uses |
| **Req**, **Idx**, **i18n**, **Private**, **No AI**, **Read-only** | Per field: required, indexed, translated per locale, never served on public delivery, never read by the assistant, and [never written by a client](../concepts/data-model.md#read-only-fields) |
| **Add field**, **Add relation** | Add a row to the definition |
| **Add index** | Adds an [index over several fields](../concepts/data-model.md#indexes-over-several-fields) |
| **Definition**, **API**, **History** | Tabs of a saved content type: its fields, a ready `curl` for each route, and for a super admin the database changes each save ran |

A definition that cannot be saved yet shows a count such as **1 problem** in the toolbar. Choose
it to see what to fix. A role that may read content types but not change them sees each
definition with its fields turned off, and the toolbar shows no editing buttons.
[Schema builder](../console/schema-builder.md)
describes every control.

## Create the trip content type

> **Included free** on every install.

| Field | Type | Flags |
|---|---|---|
| `title` | `text` | **Req**, **i18n** |
| `slug` | `text` | **Idx** |
| `summary` | `rich_text` | **i18n** |
| `starts_on` | `date` | |
| `cover` | `media` | |

`title` and `summary` are marked as translated, which lesson 8 uses.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type** in the toolbar.
2. Enter `Trip` in **Display name** and `trip` in **Machine name**.
3. Choose **Add field** and type `title` in the new row. Keep the type `text`, and tick **Req**
   and **i18n**.
4. Add `slug` the same way and tick **Idx**. Add `summary`, open its type list, pick `rich_text`
   and tick **i18n**. Add `starts_on` as a `date` and `cover` as a `media`.
5. Choose **Save**. The badge beside the name reads **Saved**, and **Trip** joins the list.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "trip",
        "display_name": "Trip",
        "fields": [
          { "name": "title", "field_type": "text", "required": true, "localized": true },
          { "name": "slug", "field_type": "text", "indexed": true },
          { "name": "summary", "field_type": "rich_text", "localized": true },
          { "name": "starts_on", "field_type": "date" },
          { "name": "cover", "field_type": "media" }
        ]
      }'
```

The answer is `200` with the stored definition. Its fields start with the `id` field every
content type gets, and it carries a `version`, such as `"version":"1bc75cfb..."` (shortened
here). A field without `field_type` answers `422` with the code `SCHEMA_DEFINITION_INVALID`.

To create only, add the header `If-None-Match: *`. A `trip` that exists then answers `412` with
the code `SCHEMA_EXISTS`, and nothing is replaced.

</div>
</div>

![A new Trip content type is built: the display and machine names are typed, five fields are added with their types and flags, and Save turns the badge to Saved.](./media/model-content-create-trip.mp4)

[The data model](../concepts/data-model.md) lists every field type and flag.

## Preview a change before you save it

> **Included free** on every install.

Ask what a definition would do to the database before it does it. Here the change adds a
`country` field to `trip`.

<div class="paths">
<div data-path="console">

1. With **Trip** open, choose **Add field** and name it `country`. The badge reads **Unsaved
   changes**.
2. Choose **Preview DDL**. The dialog lists each statement a save would run, here
   `add column _trip.country`. Choose **Down SQL** under it to see the SQL that undoes it.
3. Choose **Close**, then **Save**.

</div>
<div data-path="api">

Send the definition you would save, with the new field, to the preview route:

```bash
curl -X POST http://localhost:3001/api/admin/schemas/trip/preview-ddl \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "trip",
        "display_name": "Trip",
        "fields": [
          { "name": "title", "field_type": "text", "required": true, "localized": true },
          { "name": "slug", "field_type": "text", "indexed": true },
          { "name": "summary", "field_type": "rich_text", "localized": true },
          { "name": "starts_on", "field_type": "date" },
          { "name": "cover", "field_type": "media" },
          { "name": "country", "field_type": "text" }
        ]
      }'
```

The answer is `{"statements": [...]}`. Each statement has a `description`, its `sql` and the
`down_sql` that undoes it. Here the one statement is
`ALTER TABLE "_trip" ADD COLUMN IF NOT EXISTS "country" TEXT`. Nothing changes until you send
the same body to `POST /api/admin/schemas`.

</div>
</div>

![Preview DDL opens a dialog with the add column statement for country and its down SQL, then Close returns to the editor.](./media/model-content-preview-ddl.mp4)

A save that removes a field or changes a type that holds data asks first, in a dialog titled
**This save changes columns that hold data**. A removal is queued rather than run. The column
and its data stay until a super admin applies the change. In the console, open the **History**
tab and choose **Apply** beside the count of queued changes. Over the API, send
`POST /api/admin/schemas/{name}/apply-pending`, which answers with counts such as
`{"applied":1,"canceled":0}`. `GET /api/admin/schemas/{name}/history` lists what each save ran
and what is still queued. [Schema changes](../features/schema-changes.md) walks a removal, a
rename and a delete.

## Link each stop to its trip

> **Included free** on every install.

`trip_stop` holds the places on a trip. Its `trip` field is a relation: each stop belongs to
one trip.

| Field | Type | Flags |
|---|---|---|
| `name` | `text` | **Req** |
| `day` | `integer` | |
| `notes` | `rich_text` | |
| `trip` | `relation`, **Belongs to one**, pointing at **Trip** | |

<div class="paths">
<div data-path="console">

1. Choose **New content type** again. Enter `Trip stop` in **Display name** and `trip_stop` in
   **Machine name**.
2. Add `name` as `text` with **Req**, `day` as `integer` and `notes` as `rich_text`.
3. Choose **Add relation** and name the field `trip`. In the panel under the row, keep
   **Belongs to one** under **Relation**. Pick **Trip** in **Target content type**.
4. Read the panel. It says **Many Trip stop rows point at one Trip row**, and under **Saving
   creates** it names the `trip_id` column and its index.
5. Choose **Save**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "trip_stop",
        "display_name": "Trip stop",
        "fields": [
          { "name": "name", "field_type": "text", "required": true },
          { "name": "day", "field_type": "integer" },
          { "name": "notes", "field_type": "rich_text" },
          { "name": "trip", "field_type": "relation", "relation_type": "belongs_to", "relation_to": "trip" }
        ]
      }'
```

The answer is `200`. Its fields end with a system field, `trip_id`, which stores the trip's id.
Entries carry it as `trip_id` under `data`, as lesson 4 shows.

</div>
</div>

![Trip stop open in the schema builder: the trip relation row and its panel, with Belongs to one chosen, Trip as the target, and what saving creates.](./images/model-content-relation-panel.png)

![A relation is added to Trip stop: Add relation makes a row named trip, Belongs to one stays selected, Trip is picked as the target, and the panel shows the key and what saving creates.](./media/model-content-relation.mp4)

**How relations work**, folded under the fields, compares the four kinds: **Belongs to one**,
**Has one**, **Has many** and **Has and belongs to many**.
[The data model](../concepts/data-model.md) says what deleting an entry does to each.

## Turn on drafts and publishing

> **Included free** on every install.

With drafts on, each trip carries a status: `draft`, `published` or `archived`. The Content API
serves only published trips to readers. Lessons 4 and 6 depend on it.

<div class="paths">
<div data-path="console">

1. Open **Trip** and unfold **Table settings**.
2. Tick **Draft and publish**. The line under it says **Entries can be saved as drafts. Only
   published entries are served. Entries already saved stay published.**
3. Choose **Save**. Once saved, the line under the box reads **Turning this off would serve
   every draft.**

</div>
<div data-path="api">

Save `trip` again with `with_draft_publish`, keeping every field:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "trip",
        "display_name": "Trip",
        "with_draft_publish": true,
        "fields": [
          { "name": "title", "field_type": "text", "required": true, "localized": true },
          { "name": "slug", "field_type": "text", "indexed": true },
          { "name": "summary", "field_type": "rich_text", "localized": true },
          { "name": "starts_on", "field_type": "date" },
          { "name": "cover", "field_type": "media" },
          { "name": "country", "field_type": "text" }
        ]
      }'
```

The answer is `200` with `"with_draft_publish": true`. To save only over the definition you
read, send its `version` in an `If-Match` header. `GET /api/admin/schemas/trip` answers it in
the body and in the `ETag` header. A definition changed since then answers `412` with the code
`SCHEMA_VERSION_MISMATCH`.

</div>
</div>

A schema builder that had **Trip** open while someone else saved it still holds the old
definition. Its next save is refused with **Someone changed this content type after you opened
it.** Choose **Reload** in that message, then make your change again.

## Download the model

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open the **...** button in the toolbar and choose **Export as YAML** or **Export as JSON**. The
YAML file downloads as `lyeve-schemas.yaml`. The file holds every content type,
ready to load on another instance with **Import**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/schemas/export \
  -H "Authorization: Bearer $TOKEN" > travel-guide.yaml
```

The file starts with `schemas:` and lists every content type.

</div>
</div>

[Moving content types between projects](../reference/content-type-portability.md) explains the
file and how an import treats names that exist. Lesson 9 moves the whole configuration.

## See the model on the canvas

> **Requires** a license with the `schema-pro` feature.

The canvas draws each content type as a box and each relation as a line, so `trip_stop` points
at `trip`. Pick a box to edit it in the same editor the list shows. Drag boxes to arrange the
diagram. The layout saves a moment after you stop, and every admin of the tenant sees it.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, choose **Canvas** beside **List** at the start of the toolbar.
2. Drag the **Trip stop** box by its title below **Trip**. The arrangement is saved for the
   tenant.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/schemas/canvas-layout \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds the saved `positions`, one `x` and `y` per content type, and `licensed`. A
tenant that never arranged the canvas answers `{"positions":{},"licensed":true}`. `PUT` on the
same route saves the positions, and
[Schema changes](../features/schema-changes.md#work-on-the-schema-canvas) shows its body.

</div>
</div>

On a free install, **Canvas** shows a **Schema canvas** notice: what the canvas does, and that
your license does not include it. The list editor works as before. With the license, it draws
the diagram.

![Choosing Canvas on a free install shows a notice about the schema canvas in place of the diagram.](./media/model-content-canvas-free.mp4)

![Choosing Canvas with a license draws Trip and Trip stop joined by a line, and the Trip stop box is dragged below Trip.](./media/model-content-canvas-licensed.mp4)

## Next

- [4. Write and publish](write-and-publish.md): write the first trips and stops.
- [Schema changes](../features/schema-changes.md): rename, remove and apply changes safely.
- [Your first content type](../getting-started/first-content-type.md): the same steps on a
  blog, with more on relations.
