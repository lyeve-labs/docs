---
title: Migrate existing content
description: "Bring content into LyEve from files and other systems, and move it between instances and tenants. You can also move the whole database to another server."
sidebar:
  order: 9
covers:
  console: ["/admin/schema"]
  api:
    - "GET /api/admin/imports/{id}"
    - "GET /api/admin/imports/{id}/rows"
    - "GET /api/admin/migration/jobs"
    - "GET /api/admin/migration/jobs/{id}"
    - "POST /api/admin/imports"
    - "POST /api/admin/imports/validate"
    - "POST /api/admin/imports/{id}/rollback"
    - "POST /api/admin/migrate/sqldump/export"
    - "POST /api/admin/migrate/sqldump/import"
    - "POST /api/admin/migrate/sqldump/validate"
    - "POST /api/admin/migration/jobs/{id}/cancel"
    - "POST /api/admin/migration/jobs/{id}/rollback"
    - "POST /api/admin/schemas/import"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install. Moving the whole database requires a license with the `migration-toolkit` feature. See [pricing](https://lyeve.com/pricing/).

Content comes in two parts. A **content type** is the shape: its name and its fields. An
**entry** is one record of that type, such as one case study. LyEve moves each part with its
own tool, and there is no single "import everything" button.

The order is always the same:

1. Find the row below that matches where your content lives today.
2. Create the content types, or bring them across.
3. Move the entries, with a dry run first. A dry run checks every record and writes nothing.

## Which tool do I need?

| You have | Move the content types with | Move the entries with |
|---|---|---|
| A spreadsheet or any CSV, JSON, NDJSON or YAML file | The [Schema builder](../getting-started/first-content-type.md), by hand | [Bulk import](../features/bulk-import.md) |
| Strapi, Contentful, WordPress, a JSON Schema or an OpenAPI document | [Schema import with a converter](../reference/content-type-portability.md#importing-from-another-system) | Bulk import, from that system's export |
| Another LyEve instance, such as staging to production | [Schema export and import](../reference/content-type-portability.md) | A [data export](../features/data-export.md) file, read back by bulk import |
| Another tenant on the same instance or another one | [Schema export and import](../reference/content-type-portability.md), before the move | The [tenant migrate routes](#move-content-between-tenants) below |
| A tenant you want to copy whole, or keep a restorable copy of | Included | [Back up, restore and clone](backup-and-restore.md) |
| A whole database on another server | Included | The [database migrator](#move-the-whole-database) below |

A **tenant** is one customer's or one project's separate space on an instance, with its own
content. Bulk import, the schema routes and the tenant migrate routes are free. Data export,
tenant backup and the database migrator need a license, as their pages say.

## Before you start

- For the API steps, put a token in `TOKEN`. It belongs to a user with the `admin` or
  `super_admin` role. The [quickstart](../getting-started/quickstart.md) shows how to get
  one. For the console steps, sign in as a user with the same role.
- Two actions take `super_admin`: importing content types, and naming a tenant other than
  your own.
- Create the content types before the entries arrive. An import maps records onto a content
  type you already have. It never creates one.
- Take a [backup](backup-and-restore.md) of the target first.

## Move from another CMS

This example brings a Strapi case study type and its entries across. The same steps work for
any source in the first two rows of the table.

The example uses two files:

- `strapi-case-study.json` is the type's Strapi definition, its `schema.json`. Its singular
  name is `case-study`, and it has the fields `title`, `views` and `body`.
- `case-studies.csv` holds the entries, exported from Strapi. Its header is `Title,Views`,
  and it has one row: `Hello,42`.

For the console steps, you are signed in to LyEve Console as a super admin.

**1. Convert the content model and read the plan.** Nothing is written yet.

<div class="paths">
<div data-path="console">

1. Open **Schema builder**.
2. Choose **Import and export**, the three-dot button in the toolbar with
   **New content type**, then **Import**.
3. Under **Where the definitions come from**, choose **Strapi content types**.
4. Drop `strapi-case-study.json` on **Definition file**. You can also paste its text under
   **Or paste the definitions**.
5. Choose **Check**.

**What importing does** lists `case_study` with the badge **Creates**. Open its statements
to read the SQL the import runs. **Renamed to fit the naming rules** shows
`case-study to case_study`.

![The Import content types drawer with Strapi content types chosen. What importing does lists case_study with the Creates badge and 2 statements, and Renamed to fit the naming rules shows case-study to case_study.](images/migrate-schema-import-plan.png)

</div>
<div data-path="api">

```bash
curl -X POST "http://localhost:3001/api/admin/schemas/import?from=strapi" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @strapi-case-study.json
```

The answer is `200` with the plan:

```json
{
  "applied": false,
  "plan": {"schemas": [{"name": "case_study", "action": "create"}]},
  "renamed": {"case_study": "case-study -> case_study"}
}
```

Each content type in `plan.schemas` also carries `ddl`, the SQL statements the import runs.
A `notes` list appears when something could not be carried across exactly.

</div>
</div>

`case-study` becomes `case_study`, because a content type name takes no hyphen. Write down
every rename, because your entry mappings use the new names. Strapi's draft and publish
option carries across. With it on, as in this file, each entry of the new type has a status.

**2. Apply the plan.**

<div class="paths">
<div data-path="console">

Choose **Import** in the same drawer. The page confirms **Imported one content type**.

</div>
<div data-path="api">

Send the same file with `apply=true`:

```bash
curl -X POST "http://localhost:3001/api/admin/schemas/import?from=strapi&apply=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @strapi-case-study.json
```

The answer is the same plan with `"applied": true`.

</div>
</div>

![A Strapi definition is checked, the plan shows case_study to be created and the hyphen renamed, and Import creates the content type.](./media/migrate-existing-content-strapi.mp4)

**3. Check the entries against the new content type with a dry run.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Imports** and choose **New import**.
2. Under **Source**, keep **Upload a file**.
3. Drop `case-studies.csv` on **File**.
4. Choose `case_study` as the **Content type**, then choose **Read the file**.
5. Under **Map**, check the matches. The `Title` column goes to **Entry title** and to
   `title`, and `Views` goes to `views`.
6. Choose **Dry run**.

**Check** shows three counts: **Rows in the file**, **Would import** and
**Would be rejected**. When no row is rejected, it reads **Every row passes.**

</div>
<div data-path="api">

Write the import request to a file. `file_data` is `case-studies.csv`, base64-encoded, and
each entry of `field_mappings` maps one column onto one field:

```bash
cat > import.json <<'EOF'
{
  "content_type": "case_study",
  "source_name": "case-studies.csv",
  "file_data": "VGl0bGUsVmlld3MKSGVsbG8sNDIK",
  "field_mappings": [
    {"source_field": "Title", "target_field": "title", "required": true, "transform": "trim"},
    {"source_field": "Views", "target_field": "views", "data_type": "integer"}
  ]
}
EOF
```

Send it to the dry-run route:

```bash
curl -X POST http://localhost:3001/api/admin/imports/validate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @import.json
```

```json
{"total_rows":1,"valid_rows":1,"error_rows":0,"errors":[]}
```

`errors` lists each rejected row with its reason.

</div>
</div>

Fix the mapping until nothing is rejected, or accept that the rejected rows stay behind.

**4. Import the entries.**

<div class="paths">
<div data-path="console">

Choose **Import 1 row**. The page confirms **Import of case-studies.csv started**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/imports \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @import.json
```

The answer is `201` with the import job. These are the fields to keep:

```json
{"id":"3e3c2bd0-ebf0-4e77-a4bf-871d166402d2","content_type":"case_study","source_name":"case-studies.csv","total_rows":1,"status":"pending","mode":"create"}
```

Put the `id` in `IMPORT_ID` for the next step. The answer also carries the row counts, which
start at `0`, and the mappings as stored.

</div>
</div>

The rows are written in the background. In a type with draft and publish on, as here,
imported entries are drafts unless you map a column to **Entry status** (`entry.status` in the API). The Content API serves a draft only to a
caller who may read drafts, as the [data model](../concepts/data-model.md#statuses) page
explains.

**5. Check the result.**

<div class="paths">
<div data-path="console">

**History** on **Insight > Imports** lists the import. Its **Outcome** reads
**Every row imported**, and the **Created**, **Updated**, **Skipped** and **Rejected**
columns hold its counts. If the import went wrong, **Roll back the import** on its row
deletes the entries it created.

</div>
<div data-path="api">

Read the job until its `status` is `completed`. The answer below is trimmed to the counts:

```bash
curl http://localhost:3001/api/admin/imports/$IMPORT_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"id":"3e3c2bd0-ebf0-4e77-a4bf-871d166402d2","total_rows":1,"errored_rows":0,"inserted_rows":1,"updated_rows":0,"skipped_rows":0,"status":"completed"}
```

List the rejected rows, if any:

```bash
curl "http://localhost:3001/api/admin/imports/$IMPORT_ID/rows?status=errored" \
  -H "Authorization: Bearer $TOKEN"
```

If the import went wrong, `POST /api/admin/imports/{id}/rollback` deletes the entries it
created.

</div>
</div>

[Bulk import](../features/bulk-import.md) lists every mapping option, limit and error.

## Move entries between LyEve instances

1. Move the content types with the [schema export and import](../reference/content-type-portability.md).
2. On the source, start a [data export](../features/data-export.md) as `json`, `ndjson`, `yaml`
   or `csv`, and download it.
3. On the target, bulk import the file, one content type at a time. Each entry keeps its slug,
   title and status.

To import the same file again safely, set `"upsert_key": "entry.slug"` and
`"mode": "upsert"`. A second import then updates the entries instead of duplicating them.
Bulk import can also fetch the file itself from `source_url`. That works only with a full
`http` or `https` address the target can reach.

## Move content between tenants

When both sides are LyEve tenants, the migrate routes copy one tenant's content to another.
The export is a portable file in JSON Lines, one JSON object per line. The import writes it
into the same tenant or another one, and can rename fields on the way.

- An admin works on their own tenant.
- Naming another tenant in `tenant_id` takes `super_admin`.
- These routes are API only on console 0.35.0.

The content types must exist in the target tenant first, because the import never creates
one. In this example, the source tenant has a `product` type with a `title` field. The target
tenant, `staging`, has a `product` type with a `name` field. Use your own target tenant's
slug in place of `staging`.

1. Export one content type:

   ```bash
   curl -X POST http://localhost:3001/api/admin/migrate/export \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"schemas": ["product"], "format": "jsonl"}' \
     -D export-headers.txt \
     -o export.jsonl
   ```

   `export.jsonl` opens with the type's definition, holds one line per entry and ends on a
   result line:

   ```json
   {"_result":{"records_exported":1,"schemas_exported":1,"format":"jsonl","elapsed":"1.124595ms"},"_type":"result"}
   ```

   The export sends its status code before the file streams, so a failure partway through
   cannot change it. Check the last line of `export-headers.txt` instead. It reads
   `X-Export-Status: success`, or `error` when the export stopped early.

2. Dry-run the import into the `staging` tenant, renaming `title` to `name`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/migrate/validate \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -Rs '{
           tenant_id: "staging",
           field_mapping: [
             {source_schema: "product", target_schema: "product",
              fields: [{source_field: "title", target_field: "name"}]}
           ],
           data: .
         }' export.jsonl)"
   ```

   ```json
   {"records_imported":1,"records_present":0,"records_reidentified":0,"records_skipped":0,"dry_run":true,"elapsed":"173.239µs"}
   ```

   Every content type in the file needs an entry in `field_mapping`, even one that renames
   nothing. A record whose content type has no mapping is skipped and listed in
   `validation_errors` with the message `no mapping for source content type "product"`.

   When the target tenant lacks a type the mapping names, the answer is `400`. Its error
   names every missing type, such as `target tenant has no content type "product"`.

3. Write the records. Send the same body to `/api/admin/migrate/import` with
   `"dry_run": false`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/migrate/import \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -Rs '{
           tenant_id: "staging",
           dry_run: false,
           field_mapping: [
             {source_schema: "product", target_schema: "product",
              fields: [{source_field: "title", target_field: "name"}]}
           ],
           data: .
         }' export.jsonl)"
   ```

   ```json
   {"records_imported":1,"records_present":0,"records_reidentified":1,"records_skipped":0,"dry_run":false,"elapsed":"1.256265ms"}
   ```

   The counts mean:

   - `records_imported`: records written to the target tenant.
   - `records_present`: records the tenant already had under the same id, left as they were.
   - `records_reidentified`: records written under a new id, because another tenant on the
     instance holds the original id. These are counted in `records_imported` too.
   - `records_skipped`: records not written. `validation_errors` says why.

   Running an import again is safe. The second run here answered `"records_present": 1` and
   wrote nothing.

The import body is limited to 1 MiB by default, so split a large tenant by content type.

For a larger move, use the portable dump routes:

- `POST /api/admin/migrate/sqldump/export` writes a dump that reads the same whichever
  database wrote it. `"include_ddl": true` adds each table's definition to it.
- `POST /api/admin/migrate/sqldump/import` loads the dump on PostgreSQL, MySQL or SQL Server.
  `POST /api/admin/migrate/sqldump/validate` is its dry run.
- The import does not apply the definitions in the dump, so the content types must already
  exist in the target tenant.
- With no `field_mapping`, each record goes to the content type of the same name. Once
  `field_mapping` names a content type, the records of every type it leaves out are skipped.
- The import and the dry run take a dump of up to 64 MiB, and only from a signed-in session.
  An [admin token](admin-tokens.md) cannot call them. Move a larger tenant with the licensed
  [backup import](backup-and-restore.md).

## Move the whole database

> **Requires** a license with the `migration-toolkit` feature. See [pricing](https://lyeve.com/pricing/).

The database migrator copies the database under an install from one server to another. Each
server is named by its connection string (DSN). Source and target can be any pairing of
PostgreSQL, MySQL and SQL Server.

- It copies tables and rows, not constraints, keys or indexes.
- `db` is the only job `type`.
- The feature is in beta, and it is API only on console 0.35.0.

1. Read the compatibility report. Nothing is touched:

   ```bash
   curl -X POST http://localhost:3001/api/admin/migration/compatibility \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"type": "db", "source_dsn": "postgres://user:pass@source-db.example.com:5432/app", "target_dialect": "mysql"}'
   ```

   The report lists the type each column maps to in `type_mappings`. Columns that block the
   move are in `incompatibilities`, and `compatible` is `false` while there are any. Other
   cautions are in `warnings`.

   A stock install on PostgreSQL, read for MySQL, reports `"compatible": false`. Its
   full-text search column has no MySQL type, so it is carried as text. Every time zone
   column also warns `time zone is dropped: values are stored in UTC`.

2. Start the copy:

   ```bash
   curl -X POST http://localhost:3001/api/admin/migration/start \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"type": "db", "source_dsn": "postgres://user:pass@source-db.example.com:5432/app", "target_dsn": "postgres://user:pass@target-db.example.com:5432/app", "target_dialect": "postgres", "batch_size": 5000}'
   ```

   The answer is `202` with the job. Its `id` names the job in the next step. `batch_size`
   is the number of rows copied at a time: 1 to 100,000, and 1,000 by default.

3. Follow `GET /api/admin/migration/jobs/{id}`. It reports `status`, `progress`,
   `migrated_rows` and `failed_rows`.

   - `GET /api/admin/migration/jobs` lists the jobs, `limit` at a time (50 by default) from
     `offset`. It answers `{"jobs", "total", "limit", "offset"}`, with each job's connection
     strings redacted.
   - `POST /api/admin/migration/jobs/{id}/cancel` stops a pending or running job and answers
     `{"status": "canceled"}`. The job then reads `failed`, with `canceled by user`.
   - `POST /api/admin/migration/jobs/{id}/rollback` drops only the tables the job created.
     It answers with its own count, such as `{"dropped_tables": 262, "status": "rolled_back"}`.

Some connection strings are refused with `400` and
`source_dsn: host is not an allowed migration target` (or `target_dsn:`):

- one that points at a loopback, private, link-local or cloud metadata address
- one whose host name does not resolve

To reach a database on a private network, your operator lists that network in
`MIGRATION_ALLOWED_PRIVATE_NETWORKS` before the engine starts.

With the [web application firewall](../features/web-application-firewall.md) on, a
connection string that names an internal IP address is refused before the migrator reads it.
The answer is `403` with `"code": "waf_blocked"`. Name the database by its host name, or
[list its network in `WAF_ALLOWED_PRIVATE_NETWORKS`](../features/web-application-firewall.md#let-a-private-network-through) too.

Passwords in connection strings show as `***` in every answer and never come back over the
API.

## Next

- [Bulk import](../features/bulk-import.md): every mapping option, limit and error.
- [Content type portability](../reference/content-type-portability.md): export, import and
  convert content types.
- [Back up and restore](backup-and-restore.md): copy or clone a tenant whole.
- [Tenants](../features/tenants.md): how tenants are kept apart.
- [Migrate WordPress posts and pages](https://lyeve.com/blog/migrate-from-wordpress/): a
  guide on the blog that turns a WordPress export into JSON and loads it with bulk import.
