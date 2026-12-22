---
title: "9. Import, export and config sync"
description: "Load trips from a CSV file with a dry run first, save the column mapping as a template, export the guide on a schedule, and move its content types and settings to another engine."
sidebar:
  order: 9
covers:
  console:
    - "/admin/imports"
    - "/admin/imports/templates"
    - "/admin/data-export"
    - "/admin/settings/config-sync"
  api:
    - "POST /api/admin/imports/preview"
    - "POST /api/admin/imports/validate"
    - "POST /api/admin/imports"
    - "GET /api/admin/imports/{id}"
    - "POST /api/admin/imports/{id}/rollback"
    - "GET /api/admin/imports/templates"
    - "POST /api/admin/imports/templates"
    - "POST /api/admin/data-export/start"
    - "GET /api/admin/data-export/jobs"
    - "POST /api/admin/data-export/schedules"
    - "POST /api/admin/config-sync/export"
    - "POST /api/admin/config-sync/diff"
    - "POST /api/admin/config-sync/apply"
verified:
  engine: v0.68.0
  console: v0.34.0
---

In this lesson trips arrive in bulk from a spreadsheet, the guide leaves as a file, and its
setup moves to a second engine. You need the `trip` content type from
[lesson 3](model-content.md) and an `admin` or `super_admin` account. The API steps need the
session token from lesson 1's sign-in in `TOKEN`.

Save this file as `trips.csv`:

```text
title,slug,starts_on,country
Alps by rail,alps-by-rail,2027-06-10,Switzerland
Scottish islands,scottish-islands,2027-07-02,United Kingdom
```

## Import trips from a file

> **Included free** on every install, every format included.

An import reads a file, matches its columns to the fields of one content type and saves each row
as an entry. A dry run comes first and writes nothing. **Imports** sits under **Insight** in the
sidebar, beside **Data export**.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Imports** and choose **New import**. The drawer walks three steps:
   **Source**, **Map** and **Check**.
2. Under **Source**, keep **Upload a file** and add `trips.csv` under **File**. Pick `trip` in
   **Content type**, and keep **Format** at **Read it from the file**. Choose **Read the file**.
3. **Map** says **2 rows of CSV from trips.csv** and shows the first rows. Below them, each field
   has a **Column for** list. The console guesses each one from the column names, so `title` also
   fills **Entry title** and `slug` fills **Entry slug**.
4. Keep **When an entry already exists** at **Create only**. Pick `slug` in **Key field** and
   choose **Dry run**.
5. **Check** shows **Rows in the file** 2, **Would import** 2 and **Would be rejected** 0, with
   **Every row passes.** Choose **Import 2 rows**.

The drawer closes and the page says **Import of trips.csv started**.

</div>
<div data-path="api">

The API takes the file base64-encoded. Describe it, check it, then start it:

```bash
FD=$(base64 -w0 trips.csv)
MAP='[{"source_field": "title", "target_field": "title", "required": true},
      {"source_field": "slug", "target_field": "slug"},
      {"source_field": "starts_on", "target_field": "starts_on"},
      {"source_field": "country", "target_field": "country"}]'

curl -X POST http://localhost:3001/api/admin/imports/preview \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"source_name\": \"trips.csv\", \"file_data\": \"$FD\"}"

curl -X POST http://localhost:3001/api/admin/imports/validate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"content_type\": \"trip\", \"source_name\": \"trips.csv\", \"file_data\": \"$FD\", \"mode\": \"create\", \"upsert_key\": \"slug\", \"field_mappings\": $MAP}"

curl -X POST http://localhost:3001/api/admin/imports \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"content_type\": \"trip\", \"source_name\": \"trips.csv\", \"source_format\": \"csv\", \"mode\": \"create\", \"upsert_key\": \"slug\", \"file_data\": \"$FD\", \"field_mappings\": $MAP}"
```

The preview answers the `columns` it found and `total_rows`. The dry run answers:

```json
{"total_rows": 2, "valid_rows": 2, "error_rows": 0, "errors": []}
```

The start answers `201` with the job, its `status` at `pending`. Read its progress with
`GET /api/admin/imports/{id}`, which ends at `"status": "completed"` and `"inserted_rows": 2`.

</div>
</div>

![The Map step of New import: trips.csv is read, its first two rows are shown, and each field has the column the console guessed for it.](./images/import-and-export-map.png)

![A new import of trips.csv: the file and content type are chosen, the columns are mapped onto the fields, the dry run says 2 rows would import, and Import 2 rows starts it.](./media/import-and-export-import.mp4)

The two trips are now in **Content** > **Trip** as drafts, because the file has no status
column. A row's **Entry status** stays **Not imported** unless you map a column to it.

**History** lists every import with its outcome and its **Created**, **Updated**, **Skipped** and
**Rejected** counts, and updates until each finishes. A row can carry these actions:

- **Rows of the import of trips.csv** opens the import with the rows it rejected or skipped, each
  with its reason.
- **Download the rows rejected from trips.csv** appears when a row was rejected. It downloads
  those rows as CSV, so you can fix them and import them again.
- **Roll back the import of trips.csv** appears when the import created entries. It asks first,
  then deletes those entries. Entries it updated keep the imported values, and the import stays in
  the history.

Import `trips.csv` a second time to see the key at work. Both rows are skipped, and the rows of
that import give the reason: **an entry with this slug already exists, and a create-only import
leaves it alone**. History can read **Every row imported** while **Skipped** is above zero,
because only rejected rows change that outcome, so check **Skipped** on every import. Keep the
two trips, because the steps below use them. Over the API,
`POST /api/admin/imports/{id}/rollback` answers `{"removed": 2, "status": "rolled_back"}` for an
import that created two entries.

![The Imports history: trips-update.csv updated one trip through the template, trips.csv created two, a second trips.csv skipped both, and an earlier import of trips.csv was rolled back.](./images/import-and-export-history.png)

[Bulk import](../features/bulk-import.md) lists the formats, the size limits and every
transform.

## Save the mapping as a template

> **Requires** a license with the `content-pro` feature, as do the date, split and lookup
> transforms. Applying and deleting a saved template stays free.

A template saves a column mapping with its transforms, key and mode, so the next file of the same
shape maps itself. This one updates a trip that is already there, so a corrected spreadsheet can
be imported again.

<div class="paths">
<div data-path="console">

1. On **Imports**, open the **Mapping templates** tab and choose **New template**.
2. Enter `Trips from a spreadsheet` in **Name** and pick `trip` in **Content type**.
3. Under **When an entry already exists**, choose **Create and update**. Pick `slug` in the
   **Key field** that appears.
4. For each column, type its name in **Column in the file** and pick the matching **Field**:
   `title`, `slug`, `starts_on` and `country`. **Add column** adds a row.
5. Choose **Create**. The list shows the template with **Update it, key slug**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/imports/templates \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"name\": \"Trips from a spreadsheet\", \"content_type\": \"trip\", \"mode\": \"upsert\", \"upsert_key\": \"slug\", \"field_mappings\": $MAP}"
```

It answers `201` with the template and its `id`. A second template with the same name answers
`409` with `a mapping template with that name already exists`.
`GET /api/admin/imports/templates` lists them, with `licensed` saying whether saving is allowed.

</div>
</div>

![The Mapping templates tab with one template: Trips from a spreadsheet maps four columns onto trip and updates an entry the slug finds.](./images/import-and-export-templates.png)

![Templates with a license: a template for trips is created with its columns, key field and mode.](./media/import-and-export-templates-licensed.mp4)

To use it, save this file as `trips-update.csv`. It moves the Alps trip by two days:

```text
title,slug,starts_on,country
Alps by rail,alps-by-rail,2027-06-12,Switzerland
```

Choose **New import**, add the file and pick **Trips from a spreadsheet (trip)** in **Mapping
template**. **Map** says **Mapped from the template Trips from a spreadsheet.**, with
**Create and update** and `slug` already chosen. Choose **Dry run**, then **Import 1 row**. The
history shows the import with 1 under **Updated**. Over the API, send the file with
`"template_id"` set to the template's id and no mapping.

Without the feature, saving a template is refused. Templates you saved before still apply, and
you can delete them.

## Export the guide

> **Requires** a license with the `data-export` feature.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Data export** and choose **New export**.
2. Replace the date in **Name** with `trips-csv`. Pick `trip` in **Content types** and choose
   **CSV** under **Format**.
3. Leave every box under **Statuses** unchecked to export every status, the draft trips
   included.
4. Choose **Start**. The page says the export runs in the background, and the list updates
   until it finishes.
5. The row shows **completed** and **4 of 4** entries. Choose **Download trips-csv** in its
   row to save `trips-csv.csv`.

**Include the content type definitions** adds a `schemas.json` file beside a CSV file, so the
download becomes a zip.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/data-export/start \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trips-csv", "format": "csv", "filter": {"schemas": ["trip"]}}'

curl http://localhost:3001/api/admin/data-export/jobs \
  -H "Authorization: Bearer $TOKEN"

curl -OJ http://localhost:3001/api/admin/data-export/jobs/$JOB_ID/download \
  -H "Authorization: Bearer $TOKEN"
```

The start answers `202` with the job at `"status": "pending"`. Put its `id` in `JOB_ID`. The
jobs list shows it `completed` with `"rows_written": 4`, and the download saves `trips-csv.csv`.

</div>
</div>

The file has a column per field, after the entry's own `status`, `published_at`, `created_at`,
`updated_at` and `id`. It imports back as it is.

![A new export of the trips as CSV is started, its row moves to finished, and the file is downloaded.](./media/import-and-export-export.mp4)

To run it every night, choose **New schedule** under **Schedules**:

1. Enter `trips-nightly` in **Name**. Keep **When** at **Every day at 02:00 UTC**, or pick
   **Custom cron expression** and write your own in UTC.
2. Pick `trip` in **Content types** and **CSV** under **Format**.
3. Keep **Run on the timetable** on and choose **Create**. The page says **Schedule created.**

The schedule's row shows **Enabled** and its **Next run**. Each run appears in the exports list.
**Pause trips-nightly** stops it without deleting it.

Over the API, send the schedule with its export settings:

```bash
curl -X POST http://localhost:3001/api/admin/data-export/schedules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trips-nightly", "cron_expression": "0 2 * * *", "enabled": true,
       "export_config": {"format": "csv", "filter": {"schemas": ["trip"]}}}'
```

It answers `201` with the schedule and its `next_run_at`.

![Data export with two finished exports of trips as CSV and the trips-nightly schedule, enabled, next running at 02:00 UTC.](./images/import-and-export-data-export.png)

[Data export](../features/data-export.md) covers every format, templates and sending a file
to S3.

## Move the setup to another engine

> **Requires** a license with the `config-sync` feature.

Config sync moves content types, flows, permission rules, webhooks and settings from one engine
to another as one bundle. It never moves entries. A super admin runs it, on both engines, from
**Settings** > **Config sync**.

<div class="paths">
<div data-path="console">

1. On this engine, open **Settings** > **Config sync**. Under **Export this engine**, enter a
   **Passphrase** of at least 12 characters and choose **Export**.
2. The page says **The bundle is ready.** and lists its sections. Choose **Download
   lyeve-config-** with the date to save the file. Anyone holding the file and the passphrase
   can read every secret in it.
3. On the second engine, open the same page. Under **Apply a bundle**, add the file in
   **Bundle file**. The page shows where it was exported from, when, and its sections.
4. Enter the same **Passphrase** and choose **Compare**. **What applying does** lists each
   section with the items to create or change.
5. Choose **Dry run**. It writes nothing and lists any problem to fix first.
6. Choose **Apply**, then **Apply** again in **Apply this bundle?**. The page says **Applied.
   This engine now matches the bundle.**

Tick **Delete items not in the bundle** only to remove flows, permission rules and webhooks that
exist on the second engine alone. Content types are never deleted.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/config-sync/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"passphrase": "a long passphrase from your secret store"}' \
  -o bundle.json
```

On the second engine, with a session token of its own in `TOKEN`:

```bash
jq -n --slurpfile b bundle.json \
  '{passphrase: "a long passphrase from your secret store", bundle: $b[0]}' > plan.json

curl -X POST http://localhost:3001/api/admin/config-sync/diff \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @plan.json

jq '. + {dry_run: true}' plan.json > dry.json
curl -X POST http://localhost:3001/api/admin/config-sync/apply \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @dry.json

curl -X POST http://localhost:3001/api/admin/config-sync/apply \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @plan.json
```

The diff answers each section's `changes`, with an `action` per item, and the totals `changes`
and `problems`. The dry run answers `"applied": false, "dry_run": true` with the same plan. The
apply answers `"applied": true`. A wrong passphrase answers `422` with `the passphrase does not
open this bundle`. Replace `localhost:3001` with the second engine's address when it runs
elsewhere.

</div>
</div>

To see what a bundle holds before you move it, compare it on the engine it came from. The plan
says **This engine already matches the bundle.**, with `author`, `post`, `trip` and `trip_stop`
under **Content types** as **4 unchanged**.

![Config sync with a bundle exported and loaded on the same engine: Compare says this engine already matches the bundle, with four content types unchanged.](./images/import-and-export-config-sync.png)

![A bundle is applied on a second engine: the file and passphrase are given, Compare lists the content types to create, the dry run passes, and Apply finishes.](./media/import-and-export-config-sync.mp4)

[Promote configuration](../features/promote-configuration.md) lists what a bundle carries and
leaves out, how secrets travel, and how an apply runs.

## Next

- [10. API access and keys](api-access.md): give a site and a script their own credentials.
- [Bulk import](../features/bulk-import.md), [Data export](../features/data-export.md) and
  [Promote configuration](../features/promote-configuration.md): each in full.
- [Migrate existing content](../how-to/migrate-existing-content.md): bring content from another
  CMS.
