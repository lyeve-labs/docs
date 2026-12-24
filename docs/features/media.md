---
title: Media
description: Upload files to the media library and get image thumbnails and metadata. Search the library, import from a URL and publish files at a public link.
sidebar:
  order: 42
covers:
  console: ["/admin/media"]
  api:
    - "DELETE /api/admin/media/{id}"
    - "GET /api/admin/media"
    - "GET /api/admin/media/usage"
    - "GET /api/admin/media/{id}"
    - "GET /api/admin/media/{id}/download"
    - "GET /api/admin/media/{id}/thumbnails"
    - "GET /api/admin/media/{id}/transform"
    - "GET /api/v1/media/{id}/transform"
    - "GET /api/v1/media/{id}/{name}"
    - "HEAD /api/admin/media/{id}/download"
    - "HEAD /api/v1/media/{id}/transform"
    - "HEAD /api/v1/media/{id}/{name}"
    - "PATCH /api/admin/media/{id}"
    - "POST /api/admin/media"
    - "POST /api/admin/media/import"
    - "POST /api/admin/media/search"
    - "POST /api/admin/media/transform-key/rotate"
    - "POST /api/admin/media/{id}/reprocess"
    - "POST /api/admin/media/{id}/transform-url"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with up to 1,000 generated image variants per tenant. More variants need a license with the `media-pro` feature. See [pricing](https://lyeve.com/pricing/).

The media library holds your images, documents, video and audio. Each upload is checked
against the type it claims, its metadata is read, and images get thumbnails. You can search
the library by name, size, dimensions or tags. You can also publish a file at a stable link
anyone can load.

:::tip[Best for]
- **Images for your site.** Upload a hero image once, publish it, and point every page at its
  public link.
- **Bringing files across from another site.** Import a file straight from its URL, without
  downloading it first.
- **Finding the right asset.** Search for every landscape image at least 1200 px wide, or
  every PDF in a folder.
- **Responsive images.** Each image gets `small`, `medium` and `large` thumbnails to pick from.
- **Keeping uploads safe.** Refuse files whose content does not match their type, strip camera
  and location data, and scan for viruses.
:::

In LyEve Console, **Media library** in the left navigation shows every file in **Grid** or
**List** view. [Media library](../guides/user/media-library.md) walks through each task there.
Where files are kept (local disk, S3 or another provider) is set on
[object storage](object-storage.md).

## How it works

| Step | What happens |
|---|---|
| Upload | The file's real type is read from its content and compared with the type it claims. SVG, HTML, JavaScript and XML are refused. A file whose type cannot be read is refused when it holds a `<script`, `<iframe`, `<html` or `<!doctype` tag. |
| Metadata | Dimensions are read, and camera data for photos. Camera and location data are removed before the file is stored, unless your operator turns that off. |
| Thumbnails | An image gets `small` (150 px), `medium` (480 px) and `large` (1024 px) thumbnails in WebP. A size is made only when the image is larger than it. |
| Tags | Each file gets a tag for its kind, such as `image`. You can replace the tags with your own. |
| Scan | Off by default. With ClamAV configured, an infected file is refused. |
| Publish | Off by default. A published file has a `public_url` anyone can load. |

## Try it

The five steps build on each other. For the console steps, sign in to the console. For the API
steps, you need an admin token in the `TOKEN` shell variable. The
[quickstart](../getting-started/quickstart.md) shows how to get one. Any PNG or JPEG works as
`hero.png`.

**1. Upload an image.**

<div class="paths">
<div data-path="console">

1. Open **Media library** and choose **Upload files**.
2. Pick `hero.png`.

The upload list marks `hero.png` **Uploaded**, and the file appears first in the grid. The console
puts the file in the `/` folder with no alt text. Step 3 sets both.

</div>
<div data-path="api">

Upload the file into the `/blog` folder, with alt text:

```bash
curl -X POST http://localhost:3001/api/admin/media \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@hero.png" \
  -F "folder=/blog" \
  -F "alt_text=Mountain at sunrise"
```

The answer is `201` with a list of the stored items:

```json
[
  {
    "id": "c5259508-b207-4af7-87bc-dbc0144676f3",
    "key": "blog/5db51c15-480b-4d8a-abdc-dbde8f1da2fc_hero.png",
    "filename": "hero.png",
    "content_type": "image/png",
    "size": 2787,
    "alt_text": "Mountain at sunrise",
    "folder": "/blog",
    "tenant_id": "default",
    "width": 400,
    "height": 300,
    "uploaded_by": "59086821-48e8-48e8-bc9b-ed367570f029",
    "scan_status": "pending",
    "scan_result": "virus scanning disabled",
    "metadata": { "width": 400, "height": 300, "color_depth": 8, "has_alpha": true },
    "tags": ["image"],
    "created_at": "2026-12-18T04:38:31.945422969Z",
    "updated_at": "2026-12-18T04:38:31.945422969Z",
    "url": "/api/v1/storage/local/20d35ec0-bd5c-53a3-8111-b122a0d7ba4e?expires=1797655111&key=...&sig=...",
    "public": false
  }
]
```

Copy the `id` from the answer into a shell variable, such as
`MEDIA_ID=c5259508-b207-4af7-87bc-dbc0144676f3`. The later steps use it. `uploaded_by` is the
id of the user who sent the file. `updated_at` is when the item last changed.

</div>
</div>

**2. Read it back.**

<div class="paths">
<div data-path="console">

Choose the file in the grid to open its **Preview**. It shows the image with zoom controls,
then its **Name**, **Type**, **Size**, **Dimensions** and **Uploaded** time. Below them are
**Download** and **Delete**. A new file shows the **Private** badge: only someone signed in to
the console can open it.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/media/$MEDIA_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the item from step 1, now with its `thumbnails`:

```json
{
  "thumbnails": [
    {
      "id": "7920a19b-f9bd-4abc-8e07-3e983de7ea45",
      "media_id": "c5259508-b207-4af7-87bc-dbc0144676f3",
      "tenant_id": "default",
      "key": "blog/5db51c15-480b-4d8a-abdc-dbde8f1da2fc_hero_small.webp",
      "format": "webp",
      "width": 150,
      "height": 112,
      "size": "small",
      "byte_size": 598,
      "created_at": "2026-12-18T04:38:31.95543Z"
    }
  ],
  "public": false
}
```

A 400 px image gets `small` only, because `medium` is 480 px. The item also carries every field
from step 1 and a freshly signed `url`.

</div>
</div>

**3. Change its details and publish it.**

<div class="paths">
<div data-path="console">

1. In the **Preview**, find **Details**.
2. Enter `Mountain at dawn` in **Alt text**.
3. Enter `landscape` in **Tags**. Separate several tags with commas.
4. Enter `/blog` in **Folder**.
5. Choose **Save**. The fields keep the new values.
6. Choose **Publish**.

The preview shows the **Published** badge beside **Unpublish**. The **Public path** field
shows the file's address, and **Markdown** and **HTML** show it ready to paste into a page.

![hero.png is uploaded, given alt text, a tag and a folder, and Publish turns its badge from Private to Published.](./media/media-upload-describe.mp4)

![The preview of a published image, harbor.png, with its details, the Published badge beside Unpublish, and its public path as a URL, Markdown and HTML.](images/media.png)

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/media/$MEDIA_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"alt_text": "Mountain at dawn", "tags": ["landscape"], "public": true}'
```

The answer is `200` with the whole item. These fields changed:

```json
{
  "alt_text": "Mountain at dawn",
  "tags": ["landscape"],
  "public": true,
  "public_url": "/api/v1/media/c5259508-b207-4af7-87bc-dbc0144676f3/hero.png"
}
```

</div>
</div>

**4. Load it with no token, as a site would.** The public path is on the Content API, however
you published the file:

```bash
curl -I http://localhost:3002/api/v1/media/$MEDIA_ID/hero.png
```

The answer is `200`. Among its headers are these:

```text
HTTP/1.1 200 OK
Accept-Ranges: bytes
Cache-Control: public, max-age=300
Content-Disposition: inline; filename="hero.png"
Content-Type: image/png
```

`Cache-Control` lets a browser or CDN keep the file for 5 minutes. `inline` means a browser
shows the image rather than downloading it.

**5. Search the library.**

<div class="paths">
<div data-path="console">

Type `mountain` in the **File name** box above the grid. The grid narrows as you type. The box
matches file names, alt text and tags, so it finds the image you changed in step 3.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/media/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "mountain", "kind": "image"}'
```

The answer is `{"items": [...], "total": 1}`. `items` holds each matching item in the shape
step 2 shows, and `total` counts every match.

</div>
</div>

## Upload files

Send one or more files as `multipart/form-data` to `POST /api/admin/media`. `folder` and
`alt_text` are optional form fields. A file sent with no `folder` goes in `/`. If one file in
the request is refused, none of them is kept.

- A file is limited to `MEDIA_MAX_UPLOAD_BYTES`, 100 MiB by default. The whole request is
  also limited by `MAX_BODY_BYTES`, 10 MiB by default, so raise both for large files. A request
  over `MAX_BODY_BYTES` answers `413`.
- A folder may use `a` to `z`, `0` to `9`, `_`, `-` and `/`. A folder filter matches exactly,
  so `/blog` and `blog` are two folders. Start every folder with `/` to keep them apart. A
  folder changed with `PATCH` gets its leading `/` added for you.
- The type check compares the kind of file only, so an image that claims to be another image
  type passes. A file whose content is another kind, such as a PDF sent as `image/png`, is
  refused with `422`.

## Use a file in content

A `media` field holds a string that locates the file. When you pick a file for the field in the
console, it stores the file's `public_url`, so publish a file before you use it in content. Your
site adds its own address in front of the path. You can also store the full URL of a file hosted
elsewhere.

The `url` in an answer is signed and expires after 24 hours at most. Use it to preview a file
right after an upload, never in content. Reading the item again gives a freshly signed `url`.

## Publish a file

`"public": true` on `PATCH /api/admin/media/{id}` publishes the file at `public_url`. That is
`/api/v1/media/{id}/{filename}` on the Content API. Anyone can load it without signing in, and
byte ranges are supported for video.

- PNG, JPEG, GIF, WebP and AVIF images, MP4, WebM and Ogg video, and the common audio types
  are shown in the browser. Every other type downloads.
- A file whose virus scan failed is never served.
- While camera and location data removal is on, an image that still records where it was taken
  cannot be published. HEIC, AVIF and TIFF files are stored as they arrive, so convert such a
  photo to JPEG, PNG or WebP before you upload it.
- `"public": false` takes the link back. An unpublished file, a missing one and another
  tenant's all answer `404` there.

`PATCH` also changes `alt_text`, `tags` and `folder`. A field you leave out keeps its value,
and `tags` replaces the tags the file had.

## Import from a URL

<div class="paths">
<div data-path="console">

1. In **Media library**, choose **Import from URL**.
2. Enter the file's web address in **Address**, and a description in **Alt text**.
3. To publish the file in the same step, tick **Publish it, so a site or a content field can
   use its address**.
4. Choose **Import**.

The page confirms **File imported.** The file lands in the `/` folder. Change its folder under
**Details** afterward. When the address cannot be fetched, the drawer shows **Could not import
the file. Try again.**

![The Import from URL drawer with https://example.com/logo.png in Address, Logo in Alt text, the box to publish the file, and the Import button.](images/media-import.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/media/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/logo.png", "folder": "/brand", "alt_text": "Logo", "public": true}'
```

The answer is `201` with the item, in the shape step 2 shows. Replace the address with a file
that exists: this one answers `502` with `the file could not be fetched from that address`.

</div>
</div>

The file goes through the same checks as an upload.

- Private, loopback, link-local and cloud metadata addresses are refused, after a redirect
  too. At most three redirects are followed.
- The fetch gives up after 20 seconds. `max_bytes`, API only, sets a lower size limit for this
  one file.
- With `"public": true`, the file is published in the same call. If publishing fails, nothing
  is kept.
- The address is kept in the item's `metadata` as `source_url`, without its query string.

## Search the library

The console's **File name** box sends `query`. Every other field below is API only.

`POST /api/admin/media/search` takes any of these fields and answers `{"items": [...],
"total": n}`. Results come oldest first unless `sort_desc` is `true`.

| Field | Matches |
|---|---|
| `query` | Text in the file name, alt text or tags. |
| `folder` | One folder exactly. |
| `kind` | `image`, `video`, `audio` or `document`. |
| `content_types` | Any of these types, such as `["image/png"]`. |
| `min_size`, `max_size` | Size in bytes. |
| `min_width`, `max_width`, `min_height`, `max_height` | Image dimensions. |
| `min_duration`, `max_duration` | Length in seconds. |
| `min_iso`, `max_iso`, `camera_make`, `camera_model` | Camera data. Removed on upload by default, so these match only when your operator keeps it. |
| `min_latitude`, `max_latitude`, `min_longitude`, `max_longitude` | Where a photo was taken. Removed on upload by default, like camera data. |
| `author` | The creator in the file's metadata. |
| `date_from`, `date_to` | Upload date, ISO 8601. |
| `tags` | Any of these tags. |
| `scan_status` | `pending`, `clean`, `error` or `unscannable`. |
| `uploaded_by` | A user id. |
| `sort_by` | `created_at`, `size`, `filename`, `width`, `height` or `duration`. |
| `limit`, `offset` | Paging. `limit` is 50 by default and at most 200. |

`GET /api/admin/media` lists the library or one `folder`, newest first. It returns 50 items by
default and at most 500, as `{"data": [...], "total_count": n, "limit": l, "offset": o}`.

## Resize images on request

Besides the three thumbnails, an image can be served at any size, crop and format from a signed
URL. The variant is generated on the first request and stored after that. A focal point decides
where a crop centers: send `"focal_point": {"x": 0.3, "y": 0.4}` on `PATCH`, with each value
from 0 to 1. Each tenant keeps 1,000 generated variants for free, and `media-pro` lifts that
ceiling. See [Image transforms](image-transforms.md).

## Scan for viruses

Set `MEDIA_VIRUS_SCAN=true` and `MEDIA_CLAMAV_ADDR` to scan every upload with ClamAV. An
infected file is refused with `422`. When ClamAV cannot be reached, the file is stored with
`scan_status` `unscannable` and is still served if you publish it.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `MEDIA_MAX_UPLOAD_BYTES` | Largest file accepted. | `104857600` (100 MiB) |
| `MAX_BODY_BYTES` | Largest request body on a route that sets no limit of its own. The upload route sets none, so this caps every upload request. | `10485760` (10 MiB) |
| `MEDIA_THUMBNAILS` | Make thumbnails for images. | `true` |
| `MEDIA_THUMBNAIL_FORMAT` | `webp`, `avif` or `jpeg`. `avif` needs the `avifenc` tool on the server, and falls back to WebP without it. | `webp` |
| `MEDIA_THUMBNAIL_QUALITY` | Thumbnail quality, from 1 to 100. | `85` |
| `MEDIA_ENABLE_METADATA` | Read EXIF and other metadata. | `true` |
| `MEDIA_STRIP_EXIF` | Remove camera and location data before a file is stored. | `true` |
| `MEDIA_VIRUS_SCAN` | Scan uploads with ClamAV. | `false` |
| `MEDIA_CLAMAV_ADDR` | The ClamAV address, such as `clamav:3310`. | unset |
| `MEDIA_CLAMAV_NETWORK` | `tcp` or `unix`. | `tcp` |
| `MEDIA_CLAMAV_TIMEOUT` | How long to wait for a scan. | `30s` |

Storage settings, such as where local files go and the S3 bucket, are on
[object storage](object-storage.md). Media runs on every install. If you set `LYEVE_PLUGINS` to
choose which features start, include `media` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The admin routes take the `admin` or `super_admin` role. An
[admin token](../how-to/admin-tokens.md) can call them with the `media:read` grant for reads and
`media:write` for changes.

<details>
<summary>Media routes</summary>

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/admin/media` | The library, paginated. Query: `folder`, `limit`, `offset`. |
| `GET` | `/api/admin/media/usage` | The library's totals: `files`, `bytes`, and `kinds`, the count of each kind (`image`, `video`, `audio`, `pdf` or `other`), most files first. |
| `GET` | `/api/admin/media/{id}` | One item with its thumbnails and a freshly signed `url`. |
| `GET`, `HEAD` | `/api/admin/media/{id}/download` | The original file as a download. `HEAD` answers the size and type only. Byte ranges are supported. |
| `GET` | `/api/admin/media/{id}/thumbnails` | The item's thumbnails with links. |
| `POST` | `/api/admin/media` | Upload. `201`. |
| `PATCH` | `/api/admin/media/{id}` | Change alt text, tags, folder or focal point, or publish. |
| `POST` | `/api/admin/media/{id}/reprocess` | Read the metadata and make the thumbnails again. Images only. |
| `POST` | `/api/admin/media/import` | Import from a URL. `201`. |
| `POST` | `/api/admin/media/search` | Search. |
| `DELETE` | `/api/admin/media/{id}` | Delete the file, its thumbnails and its record. `204`. |
| `GET` | `/api/admin/media/{id}/transform` | A resized or converted variant. |
| `POST` | `/api/admin/media/{id}/transform-url` | Sign a link to a variant. |
| `POST` | `/api/admin/media/transform-key/rotate` | Give the tenant a new signing key, so every link signed with the old one answers `403`. A `super_admin` signed in to the console only, never an admin token. |
| `GET`, `HEAD` | `/api/v1/media/{id}/{name}` | A published file. No sign-in. |
| `GET`, `HEAD` | `/api/v1/media/{id}/transform` | A variant through a signed link. No sign-in. |

</details>

## Errors

An error answers JSON with its message in `error`, such as
`{"code":"http_422","error":"SVG uploads are not allowed"}`. The ones you meet most:

- `413` `Request body exceeds the 10485760 byte limit.` when an upload is larger than
  `MAX_BODY_BYTES`.
- `422` `declared content type "<type>" does not match detected type "<type>"` when a file is
  not what it claims.
- `422` `SVG uploads are not allowed`.

<details>
<summary>Every error these routes return</summary>

| Status | Message |
|---|---|
| `400` | `invalid multipart form`, `invalid JSON`, `invalid request body`, `invalid search body` |
| `400` | `request body could not be read` when an upload stops partway below the size limit. One that reaches the limit answers `413`. |
| `400` | `folder may use a to z, 0 to 9, _, - and /` on a change |
| `400` | `not an image` on reprocess |
| `404` | `not found`, or `media not found` on reprocess and thumbnails |
| `413` | `Request body exceeds the <n> byte limit.` |
| `409` | `no storage provider can accept this upload for this tenant` when no storage your operator configured can take a write for the tenant, such as a tenant pinned to a region no provider serves |
| `416` | `invalid range: failed to overlap`, as plain text, for a byte range outside the file |
| `422` | `file too large: <size> bytes (max <limit>)` |
| `422` | `declared content type "<type>" does not match detected type "<type>"`, `SVG uploads are not allowed`, `virus detected: <name>` |
| `422` | `content type "<type>" is not allowed: executable in browser context` for HTML, JavaScript or XML, and `content contains executable web markers: blocked` for a file that holds a script or page tag |
| `422` | `folder path contains disallowed character: '<c>'` on an upload |
| `422` | `This image still records where it was taken, so it cannot be made public while EXIF stripping is on.` and the rest of that sentence, on a publish or an import with `"public": true` |
| `422` | On import: `url is required`, `url must be an absolute http or https address`, `url must not carry a user name or password`, `that address is private or not allowed`, `the file is larger than <n> bytes` |
| `422` | `storage refused this file, so check its folder, name and size` when the object store refuses the file's key or size on an upload or import. A retry fails the same way. |
| `502` | `the file could not be fetched from that address` |
| `503` | `storage did not accept the file` when storage is down or refuses the write for a reason it does not name |
| `503` | `upload failed`, `import failed` |

</details>

## Related

- [Media library](../guides/user/media-library.md): the same tasks in the console.
- [Object storage](object-storage.md): local disk, S3 and other providers.
- [Data model](../concepts/data-model.md): the `media` field type.
