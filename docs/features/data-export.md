---
title: Data export
description: "Export content to JSON, NDJSON, YAML, CSV, Markdown, Hugo or your own template. Download it or send it to S3, and run exports on a schedule."
sidebar:
  order: 21
covers:
  console: ["/admin/data-export"]
  api:
    - "DELETE /api/admin/data-export/schedules/{id}"
    - "GET /api/admin/data-export/jobs"
    - "GET /api/admin/data-export/jobs/{id}"
    - "GET /api/admin/data-export/jobs/{id}/download"
    - "GET /api/admin/data-export/schedules"
    - "GET /api/admin/data-export/schedules/{id}"
    - "POST /api/admin/data-export/jobs/{id}/cancel"
    - "POST /api/admin/data-export/schedules"
    - "POST /api/admin/data-export/start"
    - "PUT /api/admin/data-export/schedules/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `data-export` feature. See [pricing](https://lyeve.com/pricing/).

Data export turns your content into a file. You pick the content types, the statuses and the
format. The export then runs in the background as a job. When the job finishes, you download
the file or find it in your S3 bucket. A schedule runs the same export on a timetable.

:::tip[Best for]
- **Nightly backups of your content.** Send a JSON export with the content type definitions to
  S3 every night.
- **Handing content to a spreadsheet.** Export one content type as CSV for a colleague.
- **Publishing a static site.** Export Markdown with front matter for Hugo, or render your own
  template.
- **Moving entries to another instance.** [Bulk import](bulk-import.md) reads a `json`,
  `ndjson`, `yaml` or `csv` export back as it is.
:::

:::note[Use something else when]
- You need the content type definitions alone. The schema export in
  [content type portability](../reference/content-type-portability.md) is free.
- You want a full copy of a tenant to restore later. See [tenants](tenants.md).
:::

## How it works

| Step | What happens |
|---|---|
| Start | You send the format and a filter. The answer is the new job, right away. |
| Build | The job moves through the stages `queued`, `reading`, `writing`, `packaging` (building a ZIP), `storing` and `done`. |
| Collect | A finished job downloads from the console or the Admin API, or lands in the S3 bucket you named. |
| Repeat | A schedule starts the same export on a cron timetable, in UTC. |

An export holds only what the signed-in account may read under its
[access rules](access-rules.md). With no content types named, it holds every type the account
may read. A field the account may not see is left out of the file. An account that may not
read drafts gets published entries only. A download checks the same rules again.

## Try it

You need a content type named `post` with a few entries. For the console steps, sign in to
LyEve Console as an `admin` or `super_admin`. For the API steps, put a session token for such
an account in `TOKEN`. The [quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Start a CSV export of `post`.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Data export** and choose **New export**.
2. In **Name**, replace the suggested name with `posts-csv`. The name labels the job and the
   downloaded file.
3. Open **Content types** and pick `post`. Left empty, the export holds every content type.
4. Under **Format**, pick **CSV**.
5. Choose **Start**.

The drawer closes and the page says the export started and runs in the background.

![The New export drawer. Name holds posts-csv, Content types holds post, CSV is selected under Format, and Start is at the bottom.](images/data-export-new.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/data-export/start \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "posts-csv", "format": "csv", "filter": {"schemas": ["post"]}}'
```

The answer is `202 Accepted` with the new job:

```json
{
  "id": "eec19419-f911-48b9-be77-ea6ce5aff4ea",
  "name": "posts-csv",
  "format": "csv",
  "status": "pending",
  "filter": {"schemas": ["post"], "limit": 0},
  "include_media": false,
  "include_schemas": false,
  "stage": "queued",
  "rows_processed": 0,
  "rows_total": 0,
  "file_size": 0,
  "rows_written": 0,
  "tenant_id": "default",
  "created_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "created_at": "2026-12-18T04:55:18.091628803Z",
  "updated_at": "2026-12-18T04:55:18.091628803Z"
}
```

`created_by` is the id of your account. Copy the job's `id` into a shell variable, for
example `JOB=eec19419-f911-48b9-be77-ea6ce5aff4ea`.

</div>
</div>

**2. Check that it finished.**

<div class="paths">
<div data-path="console">

The **Exports** table lists the job. **What** shows the format and the content types.
**Status** shows `completed` and **Finished**. **Entries** shows how many entries the file
holds, and **Size** shows the file size. While an export runs, the table updates every two
seconds. **Refresh** reads it again at any time.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/data-export/jobs/$JOB \
  -H "Authorization: Bearer $TOKEN"
```

Within a moment the job is finished:

```json
{
  "id": "eec19419-f911-48b9-be77-ea6ce5aff4ea",
  "name": "posts-csv",
  "status": "completed",
  "stage": "done",
  "rows_total": 9,
  "rows_written": 9,
  "file_size": 2264,
  "download_url": "/api/admin/data-export/jobs/eec19419-f911-48b9-be77-ea6ce5aff4ea/download"
}
```

`rows_written` is the number of entries in the file, and `file_size` is its size in bytes. The
response also carries the filter, the storage key of the file, and the start and finish times.

</div>
</div>

**3. Download it.**

<div class="paths">
<div data-path="console">

In the job's **Actions** column, choose the download button. Its label is
**Download posts-csv**. The browser saves `posts-csv.csv`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/data-export/jobs/$JOB/download \
  -H "Authorization: Bearer $TOKEN" -OJ
```

`-OJ` saves the file under the name the answer gives, `posts-csv.csv`.

</div>
</div>

The file starts with a header row, then one row per entry:

```text
status,published_at,created_at,updated_at,id,author,body,slug,summary,title
published,2026-12-18T03:35:27Z,2026-12-18T03:35:27Z,2026-12-18T03:35:27Z,e9651aaa-a8b2-4047-a979-acb8adcf3af8,,,from-graphql,,From GraphQL
```

The columns after `id` are the fields of your `post` type, in alphabetical order. Yours
may differ. This `post` type has its own `slug` and `title` fields, so those two columns sit
among the fields.

**4. Schedule a nightly JSON export.**

<div class="paths">
<div data-path="console">

1. Under **Schedules**, choose **New schedule**.
2. Enter `Nightly` in **Name**.
3. Keep **Every day at 02:00 UTC** in **When**. It is the default.
4. Keep **JSON** under **Format**, and turn on **Include the content type definitions**.
5. Keep **Run on the timetable** on, and choose **Create**.

The **Schedules** table lists `Nightly` with the state **Enabled**. **Next run** shows the next
02:00 UTC.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/data-export/schedules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Nightly", "cron_expression": "0 2 * * *", "enabled": true, "export_config": {"format": "json", "include_schemas": true}}'
```

The answer is `201 Created` with the schedule:

```json
{
  "id": "dbd4b900-c6c1-4974-a13a-9681af84cbc3",
  "name": "Nightly",
  "enabled": true,
  "cron_expression": "0 2 * * *",
  "export_config": {
    "format": "json",
    "filter": {"limit": 0},
    "include_media": false,
    "include_schemas": true
  },
  "next_run_at": "2026-12-19T02:00:00Z",
  "tenant_id": "default",
  "created_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "created_at": "2026-12-18T04:55:21.135451654Z",
  "updated_at": "2026-12-18T04:55:21.135451654Z"
}
```

`next_run_at` is the next 02:00 UTC. Copy the schedule's `id` into `SCHEDULE`.

</div>
</div>

Each run adds a job to **Exports**, named after the schedule and the time it started, such
as `Nightly 2026-12-19T02:00Z`.

**5. Pause the schedule, then delete it.**

<div class="paths">
<div data-path="console">

1. In the schedule's **Actions** column, choose the pause button, labeled **Pause Nightly**.
   The state becomes **Paused**, **Next run** empties, and the button becomes
   **Resume Nightly**.
2. Choose the delete button, labeled **Delete Nightly**.
3. The dialog asks **Delete schedule Nightly?** Choose **Delete**.

The schedule leaves the table. Exports it already started stay in **Exports**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/data-export/schedules/$SCHEDULE \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'

curl -X DELETE http://localhost:3001/api/admin/data-export/schedules/$SCHEDULE \
  -H "Authorization: Bearer $TOKEN"
```

The pause answers `200` with the schedule, now with `"enabled": false` and no `next_run_at`.
The delete answers `204 No Content` with an empty body.

</div>
</div>

![The Data export page. Exports lists two finished exports, published-pages-json in JSON and landing-pages-csv in CSV, each with its entry count, size and a download button. Schedules lists Nightly backup, every day at 02:00 UTC, enabled and next running on 2026-12-24 at 02:00 UTC.](images/data-export.png)

**New export** and **New schedule** in the console also offer **Statuses**, **Include the
content type definitions** and **Bundle referenced media**. **When** offers **Every hour**,
**Every day at 02:00 UTC**, **Every Monday at 02:00 UTC**, **On the first of each month at
02:00 UTC** and **Custom cron expression**. Sending an export to S3, and the other options
below, take the Admin API.

## Formats

| Format | What you get | File |
|--------|--------------|------|
| `json` | One document: `{"lyeve_export": 1, "exported_at": "...", "schemas": [...], "entries": [...]}`. `schemas` appears only with `include_schemas`. | `.json` |
| `ndjson` | One entry per line. | `.ndjson` |
| `yaml` | The `json` document as YAML. | `.yaml` |
| `csv` | One CSV per content type, with the entry columns and then one column per field. Several content types download as a ZIP of `<content type>.csv` files. | `.csv` or `.zip` |
| `markdown` | Each entry as a heading and its body. | `.md` |
| `hugo` | Markdown with TOML front matter. | `.md` |
| `template` | Your own Go `text/template`, rendered once per entry. Send it in `template`. | `.txt` |

In `json`, `ndjson` and `yaml`, an entry has `id`, `schema`, `slug`, `title`, `status`,
`published_at`, `created_at`, `updated_at`, its fields under `body`, and `meta` when it has any.
`schema` is the name of the entry's content type. Tenant and author ids are left out.

In `csv`, the entry columns are `slug`, `title`, `status`, `published_at`, `created_at`,
`updated_at` and `id`. The fields follow in alphabetical order. A field named like an entry
column, such as `title`, replaces that column. Numbers and booleans are written as they are,
and nested values as JSON. Text a spreadsheet would run as a formula gets a leading `'`.

A `template` export is walked in [Write a custom template](#write-a-custom-template).

[Bulk import](bulk-import.md) reads `json`, `ndjson`, `yaml` and `csv` exports back as they
are, one content type at a time.

## Write a custom template

The **Custom template** format renders a Go `text/template` you write, once for each entry.
The file holds one rendering per entry, each followed by a line break. This one writes a line
per entry with its slug, title, status and last update.

<div class="paths">
<div data-path="console">

1. Open **Insight > Data export** and choose **New export**.
2. Enter `posts-list` in **Name**, and pick `post` in **Content types**.
3. Under **Format**, pick **Custom template**. A **Template** field opens below it, and its
   hint lists the values a template can read.
4. In **Template**, enter `{{.Slug}}: {{.Title}} ({{.Status}}, updated {{.UpdatedAt}})`.
5. Choose **Start**.

When the export finishes, download it from its row. The browser saves `posts-list.txt`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/data-export/start \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "posts-list", "format": "template",
       "template": "{{.Slug}}: {{.Title}} ({{.Status}}, updated {{.UpdatedAt}})",
       "filter": {"schemas": ["post"]}}'
```

The answer is `202 Accepted` with the job, as in [Try it](#try-it). Once the job completes, its
download answers `posts-list.txt` as `text/plain`.

</div>
</div>

The file holds a line per entry, newest update first:

```text
our-style-guide-version-two: Our style guide, version two (draft, updated 2026-12-21T00:30:14Z)
writing-for-skimmers: Writing for skimmers (published, updated 2026-12-21T00:30:14Z)
```

What a template can use:

- **Values.** `.Schema`, `.Slug`, `.Title`, `.Status`, `.PublishedAt`, `.CreatedAt`,
  `.UpdatedAt`, `.Body` and `.Meta`. Every value is text. Times are RFC 3339, and
  `.PublishedAt` is empty for an entry that was never published.
- **Fields.** `.Body` holds all of the entry's fields as one piece of JSON text, and `.Meta`
  holds its meta the same way. A template prints them whole. It cannot pick one field out.
- **Functions.** `upper`, `lower`, `title`, `trim`, `printf`, `print`, `println`, `html`,
  `js`, `urlquery` and `toJSON`, beside the built-in `if`, `with`, `eq` and the other
  comparisons. `{{upper .Title}} {{if .PublishedAt}}live{{end}}` writes
  `WRITING FOR SKIMMERS live` for a published entry, and the title in capitals alone for a
  draft.
- **Refused.** `range`, `template` and `block` are refused when the export starts, with
  `range is not supported in an export template` or
  `template and block are not supported in an export template`. The console shows the same
  sentence in the drawer.
- **A wrong name.** A template that names a value the list above lacks, such as `.Author`,
  starts and then fails. Its row shows `failed` and the error
  `template execute: ... can't evaluate field Author`.
- **Size.** One template export builds at most 128 MiB. A larger one fails with
  `export too large: a template export may build at most 128 MiB`.

## Options

These fields go in the body of `POST /api/admin/data-export/start`, and in a schedule's
`export_config`.

| Field | Meaning | Default |
|-------|---------|---------|
| `format` | Required. One of the formats above. | |
| `name` | A label for the job and the downloaded file. | `export-<format>` |
| `filter.schemas` | Content types to include. Every name must be a content type of the tenant. | every type the account may read |
| `filter.statuses` | `draft`, `published`, `archived`. | all |
| `filter.from`, `filter.to` | Entries updated at or after `from` and before `to`. RFC 3339 times. | none |
| `filter.slug` | The entry with this slug. | none |
| `filter.search` | Entries whose title contains this text, in any case. | none |
| `filter.fields` | Body fields to keep. | all |
| `filter.order_by` | `updated_at`, `created_at` or `title`. | `updated_at` |
| `filter.order_asc` | `true` puts the oldest, or A to Z, first. | `false` |
| `filter.limit` | Most entries in the file. `0` means 10,000. | `0` |
| `template` | Required for the `template` format. The Go `text/template` to render, up to 65,535 characters. | none |
| `include_schemas` | Add each content type's definition. For `json` and `yaml` it goes inside the document. Otherwise it is a `schemas.json` file beside the data, which makes the download a ZIP. | `false` |
| `include_media` | Bundle the media files the entries reference. The download becomes a ZIP. One media file may be up to 5 GiB. | `false` |
| `flatten_json` | Write a nested CSV value as `key=value; key=value` in its cell instead of JSON. | `false` |
| `s3` | `{"bucket", "key", "region"}`. Upload the result to S3 instead of keeping it for download. | none |

An S3 export lands at `data-exports/<tenant>/<key>.<ext>`. Your `key` names only the part
after the tenant's prefix, so tenants that share a bucket cannot write over each other's
exports. A `key` with a `..` segment is refused.

Erasing a person's data deletes the export files the instance stores. It does not reach a file
in your S3 bucket. The job keeps its S3 `key`, and the audit entry
`data_export.job.file_not_erased` names the bucket and key so you can remove the file. Keep
personal data such as a name or an email address out of a key. Use a ticket number or an
opaque id instead.

## Follow, download and cancel an export

An export runs in the background. Its row in **Exports** shows how far it got, and a search
finds an older one again.

![The Data export page while records-yaml runs. Its row shows the status running, the stage Reading entries, a progress bar and a cancel button in Actions. Below it, finished YAML exports show the 10,000 entry warning, and an earlier one reads Canceled while writing entries.](images/features-data-export-running.png)

**Follow an export.**

<div class="paths">
<div data-path="console">

While an export runs, its **Status** cell shows `running`, the step it is on and a progress
bar. The steps read **Waiting to start**, **Reading entries**,
**Writing 2,000 of 10,000 entries**, **Packing the files into a zip** and
**Storing the file**. Above the table, **One export is running.** says the list updates until
every export finishes. The page reads it again every two seconds.

A finished export shows **Finished**. A failed or canceled one names the step it stopped at,
such as **Canceled while writing entries**. A failed one also shows its error in red. The
tiles above the table count **Exports**, **Running** and **Failed**.

</div>
<div data-path="api">

`GET /api/admin/data-export/jobs/{id}` answers the job with its progress:

- `status` is `pending`, `running`, `completed`, `failed` or `canceled`.
- `stage` is the step the job is on. A job that fails or is canceled keeps the stage it
  stopped at.
- `rows_processed` and `rows_total` count the entries read so far and in all.
- `rows_written` and `file_size` describe the finished file.
- `error` says why a job failed.

</div>
</div>

**Find an old export.**

<div class="paths">
<div data-path="console">

1. Type part of a name or a format in **Search exports**, the field that reads
   **Name or format**. The list keeps the exports whose name or format holds the text, in any
   case.
2. Choose a status chip to narrow the list: **All**, **Pending**, **Running**,
   **Completed**, **Failed** or **Canceled**. A chip keeps the search.

The search and the status go into the page address, so a reload or a shared link keeps them.
When nothing matches, the page says **No exports match these filters**, and
**Clear filters** brings back the full list. The pager under the table moves through the
exports 50 at a time, newest first.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/data-export/jobs?q=posts&status=completed" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"jobs", "total", "count"}`, newest first. `q` keeps the jobs whose name or
format holds the text, in any case. `status` takes one of the five statuses. Another value
answers `400` with `status must be pending, running, completed, failed or canceled`.

</div>
</div>

**Download a finished export.** Once `status` is `completed`, `download_url` is the download
route, `GET /api/admin/data-export/jobs/{id}/download`. In the console it is the download
button in the row. It answers the file as an attachment named after the job. The content type
matches the format, such as `text/csv`. Each download writes the audit entry
`data_export.job.download`, which names the account and the job.

An export sent to S3 downloads the same way. The instance reads the object from the bucket
with its own credentials and answers the file, so the browser or `curl` needs no S3 access.
If the object is gone from the bucket, the download answers `404`.

Every export to one bucket, key and format writes the same object. An S3 export therefore
downloads only while its object is still the one it wrote. Once a later export to the same
key writes over it, the download answers `410`. An S3 export that finished before your
instance ran this release answers `410` too. Run the export again to download it.

**Cancel an export.** Most exports finish within seconds, so a small one is often done
before you can cancel it. Cancel works on an export that is `pending` or `running`.

<div class="paths">
<div data-path="console">

In the export's **Actions** column, choose the cancel button. Its label is
**Cancel** and the export's name, such as **Cancel posts-csv**. The button shows only while
the export is pending or running, and no dialog asks first.

The page says **Export canceled. No file was created.** The row shows `canceled` and the
step it stopped at, and it has no download button.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/data-export/jobs/$JOB/cancel \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with `{"status": "canceled"}`. A cancel that reaches a job that already
finished answers `409` with `job already in terminal state: <status>`. A download of a
canceled job answers `409` with `export not yet completed (status: canceled)`.

</div>
</div>

## Limits

**An export holds at most 10,000 entries.** With no `filter.limit`, an export stops at
10,000 entries. Entries are read newest update first, so the file keeps the 10,000 most
recently updated ones. **Format** in the console says so in its hint:
**An export includes at most 10,000 entries. To export more, split it by content type or status.**

An export can stop at that limit when it names none. Its row then shows a warning under
**Entries**: **This export reached the 10,000 entry limit, so entries past it are not in the file.** The
count cannot say whether more entries matched. To export them all, run one export per content
type or status in the console. With the Admin API, you can also set `filter.limit` above
10,000, such as `"limit": 20000`, and the export holds up to that many.

**At most three exports run at once.** `DATA_EXPORT_MAX_CONCURRENT` sets the number, and its default
is `3` (see [Settings](#settings)). With several replicas, each one runs up to that many. A
start while every slot is taken creates no job. The
console keeps **New export** open and says
**Too many exports are running. Wait for one to finish, then start this one.** The Admin API
answers `503` with `too many concurrent exports running, try again later`. Choose **Start**
again once a running export finishes.

## Schedules

A schedule holds an export's options under `export_config`, an optional `s3` target and a
`cron_expression`. It runs in UTC. This one sends a JSON backup to S3 every night, and needs
the bucket in `DATA_EXPORT_S3_ALLOWED_BUCKETS` (see [Settings](#settings)):

```bash
curl -X POST http://localhost:3001/api/admin/data-export/schedules \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{
        "name": "Nightly backup",
        "cron_expression": "0 2 * * *",
        "enabled": true,
        "export_config": {"format": "json", "include_schemas": true},
        "s3": {"bucket": "lyeve-exports", "key": "nightly/content", "region": "eu-west-1"}
      }'
```

- `cron_expression` has five fields (minute, hour, day of month, month, day of week). It may
  also be `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly` or `@every <duration>`, such
  as `@every 6h`. It holds at most 128 characters.
- The instance checks for due schedules every 30 seconds. With several replicas, each run
  starts exactly once.
- A schedule that fell behind runs once and moves to its next time. Missed runs are not
  replayed.
- `next_run_at` shows when the schedule runs next, and `last_run_at` when it last ran.
  Disabling a schedule clears `next_run_at`.
- `PUT` changes only the fields you send.
- A run acts as the account that last saved the schedule, and follows that account's access
  rules.

## Routes

Every route takes a signed-in session of an `admin` or `super_admin`. An API key or an admin
token cannot call them.

<details>
<summary>Export and schedule routes</summary>

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/api/admin/data-export/start` | Start an export. Answers `202` with the job. |
| `GET` | `/api/admin/data-export/jobs` | List jobs. Takes `q`, `status`, `limit` (default 50, max 500) and `offset`. `q` keeps the jobs whose name or format contains it, in any case. `status` is `pending`, `running`, `completed`, `failed` or `canceled`. A `q` over 200 characters, or another status, answers `400`. Answers `{"jobs", "total", "count"}`. |
| `GET` | `/api/admin/data-export/jobs/{id}` | One job with its progress. |
| `POST` | `/api/admin/data-export/jobs/{id}/cancel` | Cancel a running job. Answers `{"status": "canceled"}`. |
| `GET` | `/api/admin/data-export/jobs/{id}/download` | Download a completed export. |
| `GET` | `/api/admin/data-export/schedules` | List schedules. Answers `{"schedules", "total", "count"}`. |
| `POST` | `/api/admin/data-export/schedules` | Create a schedule. Answers `201`. |
| `GET` | `/api/admin/data-export/schedules/{id}` | One schedule. |
| `PUT` | `/api/admin/data-export/schedules/{id}` | Update a schedule. |
| `DELETE` | `/api/admin/data-export/schedules/{id}` | Delete a schedule. Answers `204`. |

</details>

## Settings

Set these as environment variables on the engine.

| Variable | What it does | Default |
|----------|---------|---------|
| `DATA_EXPORT_S3_ALLOWED_BUCKETS` | Comma-separated buckets an export may upload to. `my-org-*` matches by prefix, and `*` matches every bucket. | empty, so every S3 export is refused |
| `DATA_EXPORT_S3_ALLOWED_REGIONS` | Comma-separated regions an upload may use. | empty, so any region |
| `DATA_EXPORT_MAX_CONCURRENT` | Exports that may run at once. | `3` |
| `DATA_EXPORT_SHARE_LINKS` | When `true`, a finished job's `download_url` is a link the storage backend minted. It lets someone without an account fetch the export, and that fetch is not recorded. When `false`, it is the download route, which records every download. | `false` |

The engine uploads to S3 with AWS credentials from the standard places: the `AWS_` environment
variables, the shared credentials file, or the role of the container or machine. A schedule's
S3 target is checked against the allowlist again every time it runs.

If you set `LYEVE_PLUGINS` to choose which features start, include `data-export` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Flow nodes

[Flows](flows.md) can use two data export nodes:

- `data_export.start` starts an export and returns the job.
- `data_export.status` reads a job and, once it completes, its download route.

A test run of a flow starts no export.

## Errors

Without a license that carries `data-export`, the routes answer `404`. A license that lapses
while the instance runs makes them answer `402` `payment_required`.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `invalid JSON body` | The body is not JSON. |
| `400` | `format must be json, ndjson, yaml, csv, markdown, hugo, or template` | The format is missing or unknown. |
| `400` | `template is required for format=template` | The template format came without a template. |
| `400` | `range is not supported in an export template`, `template and block are not supported in an export template` | The template uses an action exports refuse. |
| `400` | `filter.schemas names a content type this tenant does not define: <name>` | A content type name is wrong. |
| `400` | `S3 exports are not configured: ...` | `DATA_EXPORT_S3_ALLOWED_BUCKETS` is empty. |
| `400` | `S3 bucket is not a valid bucket name` | The bucket name breaks S3's naming rules. |
| `400` | `S3 bucket "<name>" is not in the allowed list` | The bucket is not allowed. |
| `400` | `S3 key must not contain a .. segment` | The key tries to leave the tenant's prefix. |
| `400` | `S3 region "<name>" is not in the allowed list` | The region is not allowed. |
| `400` | `name is required`, `cron_expression is required` | A schedule was created without them. |
| `400` | `cron_expression must be five fields or a descriptor such as @daily` | The expression does not parse. |
| `400` | `q is longer than 200 characters` | The job list search is too long. |
| `400` | `status must be pending, running, completed, failed or canceled` | The job list status is unknown. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `403` | `data export: ...` | The account may not read a content type, field or status the export asks for. |
| `403` | `a schedule runs as the account that saves it, so save it signed in as an account, not with an API key` | A schedule was saved without a signed-in account. |
| `404` | `database error` | No job or schedule has that id. |
| `404` | `export object not found` | The file is gone from storage. |
| `409` | `job already in terminal state: <status>` | A cancel reached a finished job. |
| `409` | `export not yet completed (status: <status>)` | A download came before the job completed. |
| `410` | `this export can no longer be served: run the export again` | A later export to the same S3 key wrote over the object, or the S3 export finished on an older release. |
| `503` | `too many concurrent exports running, try again later` | `DATA_EXPORT_MAX_CONCURRENT` exports are already running. |
| `503` | `access could not be checked, try again later` | The access rules could not be read. |

</details>

## Related

- [Bulk import](bulk-import.md): read an export back.
- [Object storage](object-storage.md): where downloads are kept.
- [Access rules](access-rules.md): what an account may read, and so export.
- [Flows](flows.md): start an export from a flow with `data_export.start`.
