---
title: Object storage
description: Keep media and files on local disk, Amazon S3, an S3-compatible store, Google Cloud Storage or Azure Blob. Let clients upload straight to a bucket.
sidebar:
  order: 69
covers:
  console: ["/admin/settings/storage"]
  api:
    - "DELETE /api/admin/storage/providers/{id}"
    - "GET /api/admin/storage/health"
    - "GET /api/admin/storage/providers"
    - "GET /api/admin/storage/providers/{id}"
    - "GET /api/v1/storage/local/{provider}"
    - "HEAD /api/v1/storage/local/{provider}"
    - "POST /api/admin/storage/multipart/abort"
    - "POST /api/admin/storage/multipart/complete"
    - "POST /api/admin/storage/multipart/init"
    - "POST /api/admin/storage/multipart/part"
    - "POST /api/admin/storage/presign-upload"
    - "POST /api/admin/storage/providers"
    - "POST /api/admin/storage/providers/{id}/test"
    - "PUT /api/admin/storage/providers/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

Object storage decides where your files live. Media uploads, data exports and
every other file the instance keeps go through it. Out of the box, files go to
a directory on the engine host. Add a provider to send them to Amazon S3, an
S3-compatible store, Google Cloud Storage or Azure Blob Storage. Clients can
then upload large files straight to the bucket.

A **provider** is one place files are written: a bucket, a container or a local
directory, together with the keys that reach it.

:::tip[Best for]
- **More than one replica.** Every replica reads and writes the same bucket,
  where local disk would give each one its own files.
- **Durable files without managing disks.** The bucket's own durability and
  backups apply.
- **Large uploads from a browser.** A presigned URL lets the client `PUT` the
  file to the bucket without passing it through the instance.
- **Moving between stores.** Add a new provider beside the old one. Reads look
  in every provider, so older files stay reachable.
:::

:::note[Use something else when]
- You want to upload, browse or crop images as an editor. The
  [media library](media.md) does that, and stores its files here.
:::

## In the console

Open **Settings > Storage**. The **How storage works** card explains where
uploads go. With no provider, the page reads **No providers yet** and says
uploads are written to the engine's own directory.

Each provider is a row with its name and type, **Writes to**, **State** and
**Priority**. The icon buttons at the end of the row are **Test**, **Edit**,
**Duplicate** and **Delete**. A line under the page title reads **New uploads
go to** with the provider's name, and that row carries a **Receiving uploads**
badge. The console works this out from the saved providers.

A super admin sees every button. An administrator can only test a provider.
Presigned and multipart uploads have no console screen, so they are API only.

## How it works

| Piece | What it does |
|---|---|
| **Local directory** | The default: a directory on the engine host, set by `STORAGE_LOCAL_PATH`. Used while no provider is configured. |
| **Providers** | Buckets, containers or directories you add. A tenant with providers of its own uses only those. Other tenants use the instance's providers, the ones configured in the default tenant. |
| **Choice per write** | A write goes to the healthy provider with the lowest `cost_weight` above 0. When no provider sets one, the lowest `priority` wins. Health is checked every 30 seconds. |
| **Reads** | A read looks in every provider the file may be on. |
| **Tenant prefix** | Each tenant's files sit under `tenant_<slug>/`, so tenants never overwrite each other in a shared bucket. |

## Try it

For the console steps, you are signed in to LyEve Console as a super admin. For
the API steps, you need a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one. You also
need an S3 bucket and an access key allowed to put, get and delete in it.

**1. See where files go now.**

<div class="paths">
<div data-path="console">

Open **Settings > Storage**. With no provider configured, the page reads
**No providers yet** and says uploads are written to the engine's own directory.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/storage/health \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"providers": [{"provider_id": "20d35ec0-bd5c-53a3-8111-b122a0d7ba4e", "provider_type": "local", "provider_name": "local-default", "status": "healthy", "latency_ms": 0.073, "last_check": "2026-12-18T04:50:20.926251138Z", "failures": 0}]}
```

`local-default` is the engine's own directory. `status` and `last_check` come
from the health check, which runs every 30 seconds.

</div>
</div>

**2. Ask for a presigned upload.** A presigned URL is a link a client can `PUT`
one file to. The instance signs it, and it expires after a few minutes. This
step is API only. The local directory cannot presign, so the request answers
`501` until a bucket is added:

```bash
curl -X POST http://localhost:3001/api/admin/storage/presign-upload \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "videos/intro.mp4", "content_type": "video/mp4", "content_length": 73400320}'
```

```json
{"code": "http_501", "error": "failed to generate presigned upload URL"}
```

**3. Add your S3 bucket.**

<div class="paths">
<div data-path="console">

1. Choose **New provider**. The **New provider** drawer opens with **Amazon S3**
   as the **Type**. The other types are **Google Cloud Storage**,
   **Azure Blob Storage**, **MinIO** and **Local directory**.
2. Enter `primary` in **Name**, your bucket's name in **Bucket** and its region,
   such as `eu-west-1`, in **Region**. Leave **Endpoint** empty for Amazon S3.
   Set it only for an S3-compatible service.
3. Enter the key's **Access key ID** and **Secret access key**. The secret is
   stored encrypted and never shown again.
4. Keep **Use TLS** and **Enabled** on, and choose **Create**. **Priority**
   orders providers: a lower number receives uploads first.

![The New provider form for Amazon S3, filled in with the name primary, the bucket acme-media, the region eu-west-1 and an access key, with the secret hidden.](images/object-storage.png)

The new row appears in the table with the state **Ready**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/storage/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "primary",
        "provider_type": "s3",
        "bucket": "acme-media",
        "region": "eu-west-1",
        "access_key": "<access key id>",
        "secret_key": "<secret access key>",
        "use_ssl": true,
        "enabled": true
      }'
```

```json
{"id": "c766c5f3-860e-48e1-912a-f72067810587", "tenant_id": "default", "provider_type": "s3", "name": "primary", "region": "eu-west-1", "bucket": "acme-media", "use_ssl": true, "path_style": false, "cost_weight": 0, "priority": 0, "enabled": true, "created_at": "2026-12-18T04:50:49.512051432Z", "updated_at": "2026-12-18T04:50:49.512051432Z", "local_public_unsigned": false}
```

The answer is `201` with the provider, without its keys. A provider saved over
the API is off unless you send `"enabled": true`. Copy `id` into `PROVIDER_ID`
for the next step.

</div>
</div>

**4. Check that the instance can reach it.**

<div class="paths">
<div data-path="console">

Choose **Test**, the plug icon on the `primary` row. When the bucket answers, a
notice reads **primary passed the test.** When it refuses, the page shows
**The provider test failed:** followed by the reason.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/storage/providers/$PROVIDER_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

When the bucket refuses, `healthy` is `false` and `error` says what to check:

```json
{"error": "The S3 provider failed its check. Check the region, bucket, endpoint and keys.", "healthy": false, "latency_ms": 961.156, "provider_id": "c766c5f3-860e-48e1-912a-f72067810587", "provider_name": "primary", "provider_type": "s3"}
```

When the bucket answers, `healthy` is `true`, `latency_ms` is the time the
check took in milliseconds, and the answer has no `error` field.

</div>
</div>

**5. Send new uploads to the bucket.** If the engine started with no provider,
its own directory is in the running pool at priority 0. It leaves the pool
within five minutes of the first provider you add, with no restart. Until then
it can take new uploads, whatever the console shows.

Every replica picks up a provider you add, change or remove. The others reload
their providers as soon as the write lands, and each replica also reloads every
five minutes.

**6. Repeat step 2.** The answer now carries an `upload_url` on your bucket.
Send the file from the client as [Upload from the client](#upload-from-the-client)
shows.

## Providers

These are the fields of a provider in the API. The console form shows the same
fields under the labels in step 3.

| Field | Meaning | Default |
|---|---|---|
| `name` | Label shown in the console. | required |
| `provider_type` | `s3`, `minio`, `gcs`, `azure_blob` or `local`. | required |
| `bucket` | The bucket, or the container for `azure_blob`. Required for every type but `local`. | |
| `region` | The bucket's region. Required for `s3` and `minio`, as 1 to 32 lower-case letters, digits and hyphens. | |
| `endpoint` | For `s3` and `minio`, the store's URL. Leave it out for Amazon S3. For `azure_blob`, an optional custom address with no query, so no SAS token. For `local`, the directory files are written to. | |
| `access_key` | The access key ID for `s3` and `minio`, or the storage account name for `azure_blob`. Required for those three. Not used by `gcs`. | |
| `secret_key` | The secret key for `s3` and `minio`, the account key for `azure_blob`, or the service account JSON for `gcs`. Required for every type but `local`. | |
| `use_ssl` | Use TLS. | `false` |
| `path_style` | Path-style bucket addressing, which MinIO needs. | `false` |
| `cdn_base_url` | Prefix for public file URLs. | |
| `cost_weight` | Relative cost from 0 to 1. The lowest value above 0 is chosen first, and `0` means not set. The console form has no field for it. | `0` |
| `priority` | Lower is preferred when no provider sets a `cost_weight`. | `0` |
| `enabled` | Whether the provider takes files. | `false` |
| `local_public_unsigned` | Local providers only. See [Local files and signed links](#local-files-and-signed-links). | `false` |

The keys in `access_key` and `secret_key` are stored encrypted and never
returned. On an update, leave them out to keep the stored ones. With
`ENCRYPTION_KEY` set, each tenant's keys are encrypted with a key derived from
it.

Only a super admin can add, change or remove a provider. An administrator can
list, read and test them.

An endpoint that resolves to a private, loopback, link-local or cloud metadata
address is refused, so a store on your private network cannot be used. A store
in the shared address space `100.64.0.0/10`, such as a Tailscale address, is
allowed once the instance starts with `LYEVE_OUTBOUND_ALLOW_CGNAT=true`. That
setting [opens the range](../reference/configuration.md) to every tenant.

### Keep a tenant's files in its region

A tenant with a region writes only to providers in that region, on every
install. The region comes from the tenant's
[data residency](data-residency.md) assignment when that feature is installed,
so the assignment you make there is the pin. `STORAGE_TENANT_REGIONS` is the
fallback, for an install without data residency or a tenant whose assignment
names no region:

```bash
STORAGE_TENANT_REGIONS="acme=eu-west-1, globex=us-east-1"
```

- Every write the tenant makes goes only to a provider whose `region` equals
  the pinned one. That covers an upload, a presigned or multipart upload and a
  listing. Among those providers, the usual choice by cost and priority
  applies.
- When none of the tenant's providers is in the region, the write answers
  `409` with `no storage provider is configured in this tenant's data residency region`.
  The local directory has no region, so it never takes a pinned tenant's files.
- When the tenant's assignment cannot be read, the write answers `503` with
  `cannot determine this tenant's data residency region`. The file lands
  nowhere. `STORAGE_TENANT_REGIONS` is not used in its place, because it may
  disagree with the assignment.
- Reads still try every provider the tenant may use, so a file written before
  the pin stays readable.
- The assignment and the setting are read on every write, so a change applies
  to the next one. A tenant neither one names chooses providers as before.

The pin holds whatever the license says, so a lapse never lets a pinned
tenant's next file leave its region.

### S3-compatible stores

Any store that speaks the S3 API works through `provider_type: "s3"` or
`"minio"`:

| Store | `endpoint` | Notes |
|---|---|---|
| Amazon S3 | Leave it out. | Regional virtual-host addressing. |
| MinIO | Your MinIO host, at a public address. | Set `path_style: true`. |
| Cloudflare R2 | The R2 account endpoint. | Set `region` to `auto`. |
| Another S3-compatible store | The store's endpoint. | Any store with an S3 API and keys. |

Upload and download a test file before you rely on a new store.

### Start from environment variables

An instance that already wrote to a bucket through the `STORAGE_S3_*` settings
keeps writing there. On a start that finds no providers at all, with
`STORAGE_S3_BUCKET` set, the instance creates a provider named `engine-config`
from those settings. Without `STORAGE_S3_KEY` and `STORAGE_S3_SECRET`, the
machine's own credentials are used, such as an instance role. The variables are
read on that one start only. After that, edit the provider.

### Local files and signed links

A file on a local provider is served at
`/api/v1/storage/local/{provider}?key=<key>&expires=<time>&sig=<signature>`.
The link is signed, so it works without a sign-in and cannot be edited to reach
another file. It expires after 15 minutes unless the caller asks for longer. An
edited or expired link answers `403`, and a missing file `404`. `Range`
requests work.

A local provider with `local_public_unsigned: true` hands out its
`cdn_base_url` plus the key instead, with no signature and no expiry. Anyone
with the link can read the file for as long as it exists. Use it only when a
CDN serves the directory anyway. Only a super admin can set it, and only on a
local provider. In the console it is the **Unsigned public URLs** switch of a
**Local directory** provider.

## Upload from the client

A client uploads straight to S3, MinIO, Google Cloud Storage or Azure Blob
with a presigned URL, without sending the file through the instance. On an S3
bucket, the answer to `presign-upload` looks like this:

```json
{
  "upload_url": "https://acme-media.s3.eu-west-1.amazonaws.com/tenant_acme/videos/intro.mp4?X-Amz-Signature=<signature>",
  "key": "tenant_acme/videos/intro.mp4",
  "expires_in": 900
}
```

`key` is the stored key with the tenant prefix. `expires_in` is the number of
seconds the URL stays valid. On S3 and MinIO, `PUT` the file to `upload_url`
before it expires, with the same `Content-Type` you asked for and the header
`x-amz-server-side-encryption: AES256`. Both are signed into the URL, so the
store refuses a `PUT` that leaves either out:

```bash
curl -X PUT "$UPLOAD_URL" \
  -H "Content-Type: video/mp4" \
  -H "x-amz-server-side-encryption: AES256" \
  --data-binary @intro.mp4
```

Every write the instance makes to an S3 or MinIO store asks for server-side
encryption the same way, so the store has to support it. MinIO does once it has
a key management key configured, and refuses those writes until then.

- `content_length` is required unless the operator sets
  `MAX_PRESIGN_UPLOAD_BYTES`, which then also caps it. On S3 and MinIO it locks
  the URL to that size. Google Cloud Storage and Azure cannot lock the size, so
  the cap is the only limit there.
- `ttl_seconds` defaults to 3600 and is capped by
  `MAX_PRESIGN_UPLOAD_TTL_SECONDS`, 15 minutes by default.
- Content types a browser would run, such as `text/html`, JavaScript, XML and
  `image/svg+xml`, are refused.
- With no provider available the route answers `503`. A local provider
  answers `501`.

For a very large file, use a multipart upload through the instance:

1. `multipart/init` takes `key` and `content_type`. It returns an `upload_id`,
   the prefixed `key`, `parts_max`, the smallest `part_size` in bytes and
   `expires`, the time the upload must finish by.
2. Each `multipart/part` call sends one part's bytes as the request body, with
   the header `Content-Type: application/octet-stream`. `key`, `upload_id` and
   `part_number` (1 to 10000) go in the query string. The answer carries the
   `part_number`, the `etag` and the `size` read.
3. `multipart/complete` takes `key`, `upload_id` and the list of `parts`, each
   with its `part_number` and `etag`. `multipart/abort` takes `key` and
   `upload_id` and cancels the upload.

```bash
curl -X POST "http://localhost:3001/api/admin/storage/multipart/part?key=tenant_acme/videos/intro.mp4&upload_id=$UPLOAD_ID&part_number=1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @intro.mp4.part1
```

```json
{"part_number": 1, "etag": "<etag>", "size": 5242880}
```

A part is at most 5 GiB, or `MAX_PRESIGN_UPLOAD_BYTES` when the operator sets
it. A larger part answers `413`, and so does a chunked request that runs past
the cap. An empty body answers `400`. A part sent with no `Content-Type`, or
with a form type, answers `415`. curl sends a form type unless you set one.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `STORAGE_LOCAL_PATH` | Directory for local storage. Mount a volume here. | `./uploads` |
| `STORAGE_S3_BUCKET`, `STORAGE_S3_REGION`, `STORAGE_S3_ENDPOINT`, `STORAGE_S3_KEY`, `STORAGE_S3_SECRET`, `STORAGE_S3_USE_SSL`, `STORAGE_S3_FORCE_PATH_STYLE`, `STORAGE_S3_CDN_BASE_URL` | Create the first provider on a start that finds none. The region defaults to `us-east-1` and TLS to on. | unset |
| `ENCRYPTION_KEY` | Key material for the stored provider keys, one derived key per tenant. Unset falls back to the JWT secret. | unset |
| `STORAGE_TENANT_REGIONS` | Comma-separated `tenant=region` pairs that pin each tenant's writes to providers in that region, for a tenant no data residency assignment names a region for. Read on every write. | unset |
| `MAX_PRESIGN_UPLOAD_BYTES` | Largest presigned upload, and largest multipart part when below 5 GiB. `0` makes `content_length` required and leaves parts at 5 GiB. | `0` |
| `MAX_PRESIGN_UPLOAD_TTL_SECONDS` | Longest presigned upload URL. Longer requests are shortened. | `900` |
| `MAX_PRESIGN_DOWNLOAD_TTL_SECONDS` | Longest signed download link. | `86400` |
| `STORAGE_LOCAL_SIGNING_SECRET` | Key that signs local download links. When unset it is derived from the instance's JWT secret. Set it to rotate local links without ending sessions. | derived |
| `LYEVE_BASE_URL` | Prefix of signed local links. Unset gives a link relative to the site root. | unset |
| `STORAGE_BASE_URL` | Prefix for unsigned local links when a provider has no `cdn_base_url`. | unset |

While this feature runs, which is the default, `STORAGE_DRIVER` changes
nothing: the providers decide where files go. If you set `LYEVE_PLUGINS` to
choose which features start, include `storage`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

<details>
<summary>Every storage route</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/storage/providers` | `admin` | List providers, paginated. |
| `POST` | `/api/admin/storage/providers` | `super_admin` | Add a provider. |
| `GET` | `/api/admin/storage/providers/{id}` | `admin` | Fetch one provider. |
| `PUT` | `/api/admin/storage/providers/{id}` | `super_admin` | Change a provider. |
| `DELETE` | `/api/admin/storage/providers/{id}` | `super_admin` | Remove a provider. |
| `POST` | `/api/admin/storage/providers/{id}/test` | `admin` | Check a provider and report its latency. |
| `GET` | `/api/admin/storage/health` | `admin` | Health of every provider. |
| `POST` | `/api/admin/storage/presign-upload` | `admin` | Get a presigned upload URL. |
| `POST` | `/api/admin/storage/multipart/init` | `admin` | Start a multipart upload. |
| `POST` | `/api/admin/storage/multipart/part` | `admin` | Upload one part. |
| `POST` | `/api/admin/storage/multipart/complete` | `admin` | Finish a multipart upload. |
| `POST` | `/api/admin/storage/multipart/abort` | `admin` | Cancel a multipart upload. |
| `GET`, `HEAD` | `/api/v1/storage/local/{provider}` | none, the signature is the credential | Download a file from a local provider. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `content_length is required (no server-side max configured)` | Send `content_length`, or set `MAX_PRESIGN_UPLOAD_BYTES`. |
| `400` | `key contains a '.' segment` | A presigned or multipart upload named a key with a `.` segment, such as `reports/./q3.pdf`. An object already stored under such a key stays readable and removable. |
| `400` | `storage: endpoint SSRF blocked: ...` | The endpoint resolves to a private or internal address. With the [web application firewall](web-application-firewall.md) on, it refuses the request first with `403` and `request blocked by WAF`. |
| `400` | `storage: an Azure endpoint must not carry a SAS token or any other query, so put the account key in the provider's key fields` | An `azure_blob` endpoint holds a `?`. Nothing is saved. |
| `422` | `region is required for s3 providers` | A field the provider type needs is missing. The message names it. |
| `501` | `failed to generate presigned upload URL` | The chosen provider is local, which cannot presign. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `name is required` or `unknown provider type: <type>` | A provider field is missing or wrong. |
| `400` | `content type "<type>" is not allowed: executable in browser context` | The upload type could run in a browser. |
| `400` | `content_length <n> exceeds server-side max <max>` | The requested size is above `MAX_PRESIGN_UPLOAD_BYTES`. |
| `400` | `key and upload_id are required` | A part upload left out `key` or `upload_id` in the query string. |
| `400` | `part_number must be an integer from 1 to 10000` | The part number is missing or out of range. |
| `400` | `part body is empty` | A part upload sent no bytes. |
| `403` | `local_public_unsigned requires super_admin` | Only a super admin can make local links public. |
| `403` | `tenant context required for storage operations` | The request named no tenant. |
| `409` | `no storage provider is configured in this tenant's data residency region` | The tenant is pinned to a region none of its providers is in. |
| `413` | `part exceeds server-side max <n> bytes` | The part is larger than 5 GiB or `MAX_PRESIGN_UPLOAD_BYTES`. |
| `415` | `unsupported media type, expected application/json or multipart/form-data` | A part was sent with no `Content-Type`, or with a form type such as the one curl sends by default. Send `application/octet-stream`. |
| `501` | `failed to upload multipart part` | The chosen provider is local, which has no multipart upload. |
| `503` | `cannot determine this tenant's data residency region` | The tenant's residency assignment could not be read, so the upload is refused. |

</details>

## Related

- [Media library](media.md): upload and manage the files editors work with.
- [Data export](data-export.md): exports are written through this storage.
- [Scaling](../scaling/index.md): what several replicas share.
- [Configuration](../reference/configuration.md): every setting.
