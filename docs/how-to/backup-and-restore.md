---
title: Back up and restore tenants
description: "Export, validate, import, restore and clone one tenant, and run backup jobs that write encrypted archives to S3."
sidebar:
  order: 7
covers:
  api:
    - "DELETE /api/admin/tenant-backup/archives/{id}"
    - "DELETE /api/admin/tenant-backup/jobs/{id}"
    - "DELETE /api/admin/tenant-backup/restore-tests/schedules/{id}"
    - "GET /api/admin/tenant-backup/archives"
    - "GET /api/admin/tenant-backup/archives/{id}/download"
    - "GET /api/admin/tenant-backup/jobs"
    - "GET /api/admin/tenant-backup/jobs/{id}"
    - "GET /api/admin/tenant-backup/progress"
    - "GET /api/admin/tenant-backup/replication/status"
    - "GET /api/admin/tenant-backup/restore-tests/results"
    - "GET /api/admin/tenant-backup/restore-tests/schedules"
    - "GET /api/admin/tenant-backup/restore-tests/schedules/{id}"
    - "GET /api/admin/tenant-backup/runs"
    - "GET /api/admin/tenant-backup/tables"
    - "GET /api/admin/tenants"
    - "POST /api/admin/tenant-backup/export"
    - "POST /api/admin/tenant-backup/import"
    - "POST /api/admin/tenant-backup/jobs"
    - "POST /api/admin/tenant-backup/jobs/{id}/trigger"
    - "POST /api/admin/tenant-backup/restore"
    - "POST /api/admin/tenant-backup/restore-tests/schedules"
    - "POST /api/admin/tenant-backup/restore-tests/schedules/{id}/trigger"
    - "POST /api/admin/tenant-backup/retention/cleanup"
    - "POST /api/admin/tenant-backup/validate"
    - "POST /api/admin/tenant-backup/verify"
    - "POST /api/admin/tenant-clone/clone"
    - "POST /api/admin/tenant-clone/validate"
    - "PUT /api/admin/tenant-backup/jobs/{id}"
    - "PUT /api/admin/tenant-backup/restore-tests/schedules/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `tenant-backup` feature. See [pricing](https://lyeve.com/pricing/).

This page takes one [tenant](../features/tenants.md) out of the instance and
puts it back. A tenant is one customer's or project's share of the instance:
its content types and its entries. You can take it out three ways:

- as a **dump**, one SQL file you download
- as an **archive**, an encrypted copy of a dump that a backup job writes to an
  S3 bucket
- as a **clone**, a copy into a new tenant on the same instance, with no file

A dump taken on PostgreSQL loads on MySQL or SQL Server, and the other way
round. These routes cover one tenant's content types and entries only. Back up
the whole database with your database provider's own tools.

LyEve Console v0.35.0 has no screen for backups, restores or clones, so every
step on this page uses the engine API.

## Before you start

- You need a token for an `admin` or `super_admin` account in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to sign in and get
  one. An admin works on their own tenant. Naming another tenant takes
  `super_admin`, and anyone else gets `403`, for example
  `cross-tenant export requires super_admin`.
- `import` and `restore` replace a tenant's data, so they take the token from
  signing in. An [admin token](admin-tokens.md) or an API key gets refused.
- Without the `tenant-backup` feature, every route here answers `402`. If you
  set `LYEVE_PLUGINS`, include `multitenant`. See
  [Licensing and tiers](../concepts/licensing-and-tiers.md).
- `import` and `validate` carry the dump inside a JSON body. `import` takes up
  to 500 MiB and `validate` up to 50 MiB. `MAX_JSON_BODY_BYTES` and
  `MAX_BODY_BYTES` do not apply to them.
- The [web application firewall](../features/web-application-firewall.md)
  does not inspect the `sql` field of `validate` and `import`, so a dump loads
  with the firewall running.
- The feature is in beta.

## Export a tenant to a file

1. Download your tenant as one SQL dump, with its table definitions and rows:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/export \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"include_data": true, "target_dialect": "postgres"}' \
     -o tenant-backup.sql
   ```

   The file `tenant-backup.sql` opens with comments that name the tenant and
   both database dialects:

   ```sql
   -- LyEve Tenant Backup
   -- Tenant: default
   -- Source dialect: postgres
   -- Target dialect: postgres
   -- Generated: 2026-12-18T09:27:29Z
   ```

   It ends with a summary line such as
   `-- Export summary: 15 tables, 34 rows, elapsed 23.733262ms`. The answer
   suggests a file name such as `tenant-default-backup-20261218-092729.sql`.

2. Check the dump before you rely on it:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/validate \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -Rs '{sql: .}' tenant-backup.sql)"
   ```

   Nothing is written. The answer counts the statements the dump holds:

   ```json
   {"statements_executed":49,"statements_skipped":0,"rows_inserted":0,"rows_foreign_tenant":0,"dry_run":true,"elapsed":"10.183131ms"}
   ```

   `rows_inserted` is `0` because nothing is written. A statement that fails
   appears in `errors`, with its `statement_no`, a `message` and a `preview`
   of the statement.

| Export field | Meaning |
|---|---|
| `tenant_id` | The tenant to export. Empty means your own. Another tenant needs `super_admin`. |
| `schemas` | The content types to include. Empty means all. |
| `include_data` | `true` adds the rows. Otherwise the file holds only the table definitions. |
| `target_dialect` | `postgres`, `mysql`, `mssql`, or empty for the source database's own. Anything else answers `400` with `invalid target_dialect`. |

`GET /api/admin/tenant-backup/tables` lists your tenant's tables. Each one has
its `name`, its `row_count`, and its column count in `size_est`, such as
`"7 cols"`.

## Load a dump into a tenant

An import writes each row under the id the dump gives it. So a dump loads in
two places:

- into a tenant on another instance, such as a staging instance
- back into the tenant it came from, with `truncate`

Within one instance, a super admin's load into a second tenant fails for every
row the source tenant still holds. Each such row is listed in `errors` with
`the row could not be restored`, and the answer is still `200`. To copy a
tenant within one instance, [clone it](#clone-a-tenant) instead, which gives
every entry a new id.

Load into a staging instance first and check the result there. Never truncate
a production tenant on a dump you have not loaded somewhere else. The two
steps below run on the staging instance, with a token from that instance.

1. Dry-run the load into the tenant `acme_restore`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/import \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -Rs '{tenant_id: "acme_restore", dry_run: true, sql: .}' tenant-backup.sql)"
   ```

   A dry run parses every statement and writes nothing, so `rows_inserted`
   reads `0`. A dry run also lists
   `<field>: the related entry does not exist` for an entry that points at
   another entry in the same dump, because neither entry is written. The real
   load writes both. It does not detect a row that will fail on its id.

2. Run the load by dropping `dry_run`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/import \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -Rs '{tenant_id: "acme_restore", sql: .}' tenant-backup.sql)"
   ```

   The answer counts what was written:

   ```json
   {"statements_executed":49,"statements_skipped":0,"rows_inserted":34,"rows_foreign_tenant":0,"dry_run":false,"elapsed":"20.704601ms"}
   ```

   `rows_foreign_tenant` counts rows in the file that belong to another
   tenant, which are not loaded. A row whose id is already in its table is not
   loaded either, and appears in `errors`.

| Import field | Effect |
|---|---|
| `tenant_id` | The target tenant. Empty means your own. Another tenant needs `super_admin`. |
| `sql` | The dump. Required, or the call answers `400` with `sql is required`. |
| `dry_run` | Parse and count only. |
| `truncate` | Empty the target tenant's rows in each table **before** loading. This deletes its existing data. |
| `skip_existing` | Leave any table that already has rows untouched. |

### Follow a long operation

Export, import and restore each answer with an `X-Operation-Id` header, which
names the operation.
`GET /api/admin/tenant-backup/progress?op_id=<id>` follows it as Server-Sent
Events, until an event with `"done": true`.

An import and a restore answer only when they finish. To follow one while it
runs, send a UUID of your own in `X-Operation-Id`, then open the progress
stream with that UUID once the call has started.

- A value that is not a UUID answers `400` with
  `invalid X-Operation-Id: must be a UUID`.
- The id of an operation still running answers `409`.
- The progress stream answers `404` for an id it does not know, such as an
  operation that has finished.

## Back up to S3

A backup job exports a tenant each time it runs. It checksums the dump,
encrypts it and uploads it to an S3 bucket as an archive. When
`REPLICATION_TARGETS` is set, the archive is also copied to each enabled
target.

Set `STORAGE_S3_BUCKET` on the instance, and name that bucket in each job.
Verify, restore tests and retention cleanup read archives from that bucket
only, whatever bucket the job named. [Settings](#settings) lists the rest.

1. Create a job for your tenant:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/jobs \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "nightly", "cron_expr": "0 3 * * *", "include_data": true, "enabled": true,
          "retention_days": 30, "s3_bucket": "lyeve-backups", "s3_prefix": "backups"}'
   ```

   The answer is `201` with the job. Copy its `id` into `JOB_ID`:

   ```json
   {"id":"4f315042-b4ad-47e4-973a-6099cfcce7e1","tenant_id":"default","name":"nightly","cron_expr":"0 3 * * *","schemas":null,"include_data":true,"target_dialect":"","retention_days":30,"s3_bucket":"lyeve-backups","s3_prefix":"backups","encryption_key_alias":"","enabled":true,"created_at":"2026-12-18T09:29:06Z","updated_at":"2026-12-18T09:29:06Z"}
   ```

   `name` and `s3_bucket` are required, and a missing one answers `400`, for
   example `s3_bucket is required`. A `cron_expr` the scheduler cannot read
   answers `400` with `cron_expr is not a valid cron expression`.

2. Run the job now:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/jobs/$JOB_ID/trigger \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer is `202`. Copy `run_id` into `RUN_ID`:

   ```json
   {"run_id":"ab605542-bd69-42f0-b195-2e387e7260db"}
   ```

   The backup runs after the answer, for up to 30 minutes.

3. Read the run:

   ```bash
   curl http://localhost:3001/api/admin/tenant-backup/runs/$RUN_ID \
     -H "Authorization: Bearer $TOKEN"
   ```

   Its `status` moves from `running` to `completed` or `failed`. A failed
   run's `error_msg` points at the server log, which has the cause. Here the
   instance had no S3 credentials:

   ```json
   {"id":"ab605542-bd69-42f0-b195-2e387e7260db","job_id":"4f315042-b4ad-47e4-973a-6099cfcce7e1","tenant_id":"default","status":"failed","started_at":"2026-12-18T09:29:06Z","ended_at":"2026-12-18T09:29:08Z","tables_count":0,"rows_count":0,"sql_bytes":0,"error_msg":"backup failed: the server log has the detail for run ab605542-bd69-42f0-b195-2e387e7260db","verification_status":"pending","created_at":"2026-12-18T09:29:06Z"}
   ```

4. List your tenant's archives with `GET /api/admin/tenant-backup/archives`.
   Each archive carries its `id`, the `run_id` that wrote it, its `s3_bucket`
   and `s3_key`, and `sha256_hex`. Copy the `id` of the archive your run wrote
   into `ARCHIVE_ID`.

5. Check the archive:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/verify \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"archive_id": "'"$ARCHIVE_ID"'"}'
   ```

   The answer carries `checksum_ok` and `sql_valid`, both `true` for a sound
   archive. An id that names no archive answers `404` with
   `archive not found`.

### Schedules

An enabled job runs on its `cron_expr` within a minute of each slot. The
expression is five fields in UTC, or a descriptor such as `@daily`.

- A job is disabled unless you send `"enabled": true`.
- A job with no `cron_expr` runs only when you call `trigger`.
- With several engine replicas, one of them runs each slot.
- A job that missed slots while the instance was down runs once, for the
  newest.

:::caution[Upgrading from a release before 0.55.0]
Releases before 0.55.0 stored `cron_expr` and `schedule_cron` but never ran
them. If you trigger jobs from a scheduler of your own, such as a Kubernetes
CronJob, remove it before you upgrade. Or disable the stored schedules with
`PUT` and `{"enabled": false}`. Otherwise each backup runs twice. A job or
schedule saved before the upgrade counts its next slot from the upgrade.
:::

### Retention

Each archive records an `expires_at` time, `retention_days` after it was
taken. `retention_days` defaults to 30. The cleanup does not read that time.
Nothing deletes an archive until you call
`POST /api/admin/tenant-backup/retention/cleanup`, which applies one fixed
policy to your tenant's archives:

- Up to 7 archives younger than 7 days are kept.
- Up to 4 archives from 7 to 30 days old are kept.
- Up to 12 archives from 30 to 365 days old are kept.
- Every other archive is deleted, along with its archive record.

The answer counts `evaluated`, `expired`, `failed` and `kept`, and lists
`expired_ids`. Without `STORAGE_S3_BUCKET` it answers `503` with
`retention cleanup failed`. `DELETE /api/admin/tenant-backup/archives/{id}`
removes one archive record and leaves the object in the bucket.

### Encryption

Archives are encrypted with a key derived for each tenant from the instance's
`ENCRYPTION_KEY`, or by AWS KMS when `KMS_PROVIDER=aws`. Keep that key safe:
an archive cannot be restored without it.

With `KMS_PROVIDER=aws`, AWS KMS generates a fresh data key for each archive
and wraps it with `KMS_KEY_ID`. Restoring the archive asks KMS to unwrap that
key. Credentials come from the standard AWS chain: the environment, web
identity, the shared credentials and config files, and container or instance
credentials. Grant the engine's role `kms:GenerateDataKey` and `kms:Decrypt`
on the key.

## Restore from an archive

A restore loads an archive the way an import loads a dump. It keeps the ids
the archive holds, so restore into the tenant the archive came from.

1. Dry-run the restore into your own tenant:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/restore \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"archive_id": "'"$ARCHIVE_ID"'", "dry_run": true}'
   ```

   The answer has the same fields as an import.

2. Drop `dry_run` and add `"truncate": true` to empty your tenant's tables
   first. Without `truncate`, every row still in the tenant fails on its id.

`target_tenant` names the tenant to restore into. Empty means your own, and
another tenant needs `super_admin`. An `archive_id` that names no archive
answers `404` with `archive not found`.

## Test restores

A restore test proves that your newest archives can be restored. It picks the
newest archive that is at least an hour old, or the newest one when none is
that old. It checks the archive's checksum and SQL, and restores it as a dry
run against a test tenant. Then it records `passed` or `failed`. It writes
nothing, so `rows_imported` reads `0` and `test_tenant` keeps its rows.

1. Create a schedule:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/restore-tests/schedules \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"schedule_cron": "0 4 * * 1", "test_tenant": "acme_restore_test", "timeout_sec": 600, "enabled": true}'
   ```

   The answer is `201` with the schedule. Copy its `id` into `SCHEDULE_ID`.
   `test_tenant` is required. `timeout_sec` defaults to 600. An admin names
   their own tenant, or one that starts with its name and an underscore, such
   as `default_test`. Any other test tenant needs `super_admin`, and otherwise
   answers `403` with `cross-tenant test_tenant requires super_admin`.

2. Run a test now:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-backup/restore-tests/schedules/$SCHEDULE_ID/trigger \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer is `200` with the result once the test finishes. A tenant with
   no archive yet gets a failed result:

   ```json
   {"id":"ba8db311-a962-477d-9dd1-57b77c3dc0eb","schedule_id":"c5c0ad66-0b29-4333-9286-8efc195a04eb","tenant_id":"default","archive_id":"","test_tenant":"acme_restore_test","status":"failed","started_at":"2026-12-18T09:29:10Z","ended_at":"2026-12-18T09:29:10Z","tables_imported":0,"rows_imported":0,"checksum_match":false,"sql_valid":false,"error_msg":"no archives found for tenant","duration_sec":0.002068404,"created_at":"2026-12-18T09:29:10Z"}
   ```

   A passing test reads `"status": "passed"` with the `archive_id` it tested,
   and `checksum_match` and `sql_valid` both `true`.

`GET /api/admin/tenant-backup/restore-tests/results` lists past results. An
enabled schedule runs on its `schedule_cron` the way a job runs on its
`cron_expr`.

## Clone a tenant

A clone copies a source tenant's content types and entries into a new tenant
on the same instance, without a file. Use it to seed a staging tenant from
production, or to stand up a demo. It copies content only, not what other
features keep for the tenant.

A clone creates its target, so it needs `super_admin`. Anyone else gets `403`
with `only super_admin may provision new tenants`. A real run also needs the
`multitenant-provisioning` feature and room under the tenant limit, and
otherwise answers `402`.

The examples copy the tenant `default`, which first-run setup creates, into
a new tenant `acme_staging`. `GET /api/admin/tenants` lists the `slug` of each
tenant you created, which is the name the routes take.

1. Check the clone:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-clone/validate \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"source_tenant_id": "default", "target_tenant_id": "acme_staging"}'
   ```

   ```json
   {"valid":true,"issues":null}
   ```

   Validation checks that the source exists and has content types, and that
   the target slug is valid and not taken. Each issue carries a `severity` of
   `error` or `warning`, a `category` and a `message`. An `error` blocks the
   clone. A target slug that is taken, here `northwind`, gives
   `{"severity":"error","category":"target_slug","message":"target tenant \"northwind\" already exists"}`.

2. Dry-run the clone. Every check runs and nothing is written:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenant-clone/clone \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"source_tenant_id": "default", "target_tenant_id": "acme_staging",
          "target_name": "Acme Staging", "dry_run": true}'
   ```

   ```json
   {"source_tenant":"default","target_tenant":"acme_staging","dry_run":true,"schemas_cloned":16,"rows_cloned":34,"rows_skipped":0,"elapsed":"8.938704ms"}
   ```

3. Run it with `"dry_run": false` and `curl -N`. The answer streams
   Server-Sent Events while it works: `phase`, then one `schema` event per
   content type and `row` events as entries are copied. It ends with
   `event: done`, which carries the same counts, or with `event: error`:

   ```text
   event: done
   data: {"source_tenant":"default","target_tenant":"acme_staging","dry_run":false,"schemas_cloned":16,"rows_cloned":34,"rows_skipped":0,"elapsed":"57.876285ms"}
   ```

Every copied entry gets a new id, and relations point at the copies. If a real
clone fails after creating the target, the target is removed, so you can retry
with the same slug.

| Clone field | Meaning |
|---|---|
| `source_tenant_id`, `target_tenant_id`, `target_name` | Required. |
| `target_plan` | The new tenant's plan. Defaults to `free`. |
| `dry_run` | `true` runs every check and answers JSON. |
| `schemas` | The content types to copy. Empty means all. |
| `skip_content` | Copy the content types without their entries. |
| `field_mapping` | A list of `{"source_schema", "target_schema", "fields": [{"source_field", "target_field"}]}` that renames fields on the way. |

## Settings

Set these in the engine's environment.

| Variable | What it does | Default |
|---|---|---|
| `STORAGE_S3_BUCKET` | The instance's bucket. Verify, restore tests and retention cleanup read archives from it. A job may name only this bucket or one in the next setting. | unset |
| `STORAGE_S3_BACKUP_ALLOWED_BUCKETS` | Comma-separated extra buckets a job may write to. With neither setting, a job may name any bucket. Any other bucket answers `400` with `s3_bucket "<name>" is not in the allowed backup buckets list`. | none |
| `STORAGE_S3_REGION` | The bucket's region. | `us-east-1` |
| `STORAGE_S3_ENDPOINT` | A custom endpoint, for an S3-compatible service. | unset |
| `STORAGE_S3_KEY`, `STORAGE_S3_SECRET` | S3 credentials. Without both, the standard AWS chain applies. | unset |
| `STORAGE_S3_FORCE_PATH_STYLE` | Path-style S3 addressing. | `false` |
| `KMS_PROVIDER` | `aws` for AWS KMS, or empty for local AES-256-GCM encryption. | local |
| `KMS_REGION`, `KMS_KEY_ID`, `KMS_ENDPOINT` | AWS KMS settings. | unset |
| `REPLICATION_TARGETS` | A JSON array of copies to make of every archive, each `{"region", "bucket", "prefix", "endpoint", "access_key", "secret_key", "path_style", "use_ssl", "enabled"}`. Only enabled targets are used. | none |

[Object storage](../features/object-storage.md) covers the S3 settings in full.

## Routes

<details>
<summary>Backup, restore and clone</summary>

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/admin/tenant-backup/export` | Download a tenant as SQL. |
| `POST` | `/api/admin/tenant-backup/validate` | Parse a dump and count it. Nothing is written. |
| `POST` | `/api/admin/tenant-backup/import` | Load a dump into a tenant. Signed-in session only. |
| `GET` | `/api/admin/tenant-backup/tables` | The tenant's tables with row and column counts. |
| `GET` | `/api/admin/tenant-backup/progress` | Follow a running export, import or restore as Server-Sent Events, with `?op_id=`. |
| `GET`, `POST` | `/api/admin/tenant-backup/jobs` | List or create backup jobs. |
| `GET`, `PUT`, `DELETE` | `/api/admin/tenant-backup/jobs/{id}` | Read, change or delete a job. |
| `POST` | `/api/admin/tenant-backup/jobs/{id}/trigger` | Run a job now. |
| `GET` | `/api/admin/tenant-backup/runs`, `/runs/{id}` | List runs or read one. |
| `GET` | `/api/admin/tenant-backup/archives`, `/archives/{id}` | List archives or read one. |
| `GET` | `/api/admin/tenant-backup/archives/{id}/download` | Download an archive. |
| `DELETE` | `/api/admin/tenant-backup/archives/{id}` | Delete an archive record. The object stays in the bucket. |
| `POST` | `/api/admin/tenant-backup/restore` | Restore an archive into a tenant. Signed-in session only. |
| `POST` | `/api/admin/tenant-backup/verify` | Check an archive's checksum and SQL. |
| `POST` | `/api/admin/tenant-backup/retention/cleanup` | Apply the retention policy to your tenant's archives now. |
| `GET` | `/api/admin/tenant-backup/replication/status` | Replication targets. Super admin only. |
| `GET`, `POST` | `/api/admin/tenant-backup/restore-tests/schedules` | List or create restore-test schedules. |
| `GET`, `PUT`, `DELETE` | `/api/admin/tenant-backup/restore-tests/schedules/{id}` | Read, change or delete one. |
| `POST` | `/api/admin/tenant-backup/restore-tests/schedules/{id}/trigger` | Run a restore test now. |
| `GET` | `/api/admin/tenant-backup/restore-tests/results` | Restore-test results. |
| `POST` | `/api/admin/tenant-clone/validate` | Check a clone. |
| `POST` | `/api/admin/tenant-clone/clone` | Clone a tenant. |

</details>

Archives and dumps contain the tenant's full data, personal data included.
Store them where only operators can read them. Each download of an archive
writes the audit entry `tenant_backup.archive.download`, naming the account
and the archive.

## Next

- [Tenants](../features/tenants.md): create, archive and delete tenants, and
  how each request picks one.
- [Migrate existing content](migrate-existing-content.md): bring content in
  from other systems, or move the whole database.
- [Object storage](../features/object-storage.md): the S3 bucket settings.
