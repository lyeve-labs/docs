---
title: "5. Media"
description: "Upload a photo to the media library, describe and publish it, use it as a trip's cover, import a file from a URL, crop around a focal point and choose where files are stored."
sidebar:
  order: 5
covers:
  console:
    - "/admin/media"
    - "/admin/settings/storage"
  api:
    - "POST /api/admin/media"
    - "PATCH /api/admin/media/{id}"
    - "POST /api/admin/media/search"
    - "POST /api/admin/media/import"
    - "POST /api/admin/media/{id}/transform-url"
    - "DELETE /api/admin/media/{id}"
    - "PUT /api/v1/content/{schema}/{id}"
    - "GET /api/admin/storage/providers"
    - "POST /api/admin/storage/providers"
    - "POST /api/admin/storage/providers/{id}/test"
verified:
  engine: v0.68.0
  console: v0.34.0
---

In this lesson you give the trip from [lesson 4](write-and-publish.md) a cover photo. You
upload it, describe it for readers who cannot see it, publish it and link it from the trip. You
need the trip's id in `TRIP_ID`, the session token from lesson 1's sign-in in `TOKEN` for the
API steps, and a photo on your computer, here `lisbon.jpg`.

## Upload a photo

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open **Media library** in the sidebar. The line under the title counts the files. A library
   with no files says **No files yet**.
2. Choose **Upload files** beside the title and pick `lisbon.jpg`. You can also drop files on
   **Choose files or drop them here**. Either way you can send several files at once.
3. Each file gets a row with its size and its state: **Waiting**, **Uploading**, **Uploaded** or
   **Failed**. A file the engine refused says why and offers **Retry**.
4. The photo appears in the library. **Grid** shows thumbnails, and **List** shows a table with
   the name, type, size and upload time.

The note above the drop area gives the limits: by default a file can be up to 10.0 MB, and SVG
files are not accepted.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/media \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@lisbon.jpg" \
  -F "folder=/trips" \
  -F "alt_text=Yellow tram on a steep street in Lisbon"
```

The answer is `201` with a list that holds the uploaded file. It starts private
(`"public": false`), and an image gets the tag `image`. Keep its `id`:

```bash
export MEDIA_ID="<the id from the answer>"
```

</div>
</div>

![The media library in the grid view, with lisbon.jpg first among the files.](./images/media-library.png)

![Upload files is chosen, a photo is picked, and it appears in the media library grid.](./media/media-upload.mp4)

## Describe and publish it

> **Included free** on every install.

A file is private until you publish it. Only someone signed in to the console can open a
private file, and its public path answers `404`. A site or a content field needs the file
published.

<div class="paths">
<div data-path="console">

1. Choose the photo. The **Preview** panel opens with the picture, its name, type, size,
   dimensions and upload time.
2. Under **Details**, write what the photo shows in **Alt text**. Replace `image` in **Tags**
   with `lisbon, tram` and set **Folder** to `/trips`. Choose **Save**. The panel stays open with
   the saved values.
3. Choose **Publish**. The badge changes from **Private** to **Published**, and the button
   becomes **Unpublish**.
4. The address field above now reads **Public path**, a path such as
   `/api/v1/media/<id>/lisbon.jpg`. Copy it with **Copy URL**, or as Markdown or HTML with
   **Copy as Markdown** and **Copy as HTML**. Both snippets carry the alt text.

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/media/$MEDIA_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"alt_text": "Yellow tram on a steep street in Lisbon", "tags": ["lisbon", "tram"], "public": true}'
```

The answer is `200` with the file. It now carries `"public": true` and its `public_url`, a
path such as `/api/v1/media/<id>/lisbon.jpg`. Anyone can load it from the Content API at
`http://localhost:3002` in front of that path.

</div>
</div>

![The photo's panel after Publish: the Published badge, the Unpublish button, the public path with its Markdown and HTML copies, and the focal point on the tram.](./images/media-published.png)

![A photo is opened, its alt text, tags and folder are saved, and Publish turns the badge from Private to Published.](./media/media-describe-publish.mp4)

**Suggest alt text**, marked **Beta**, asks a model to describe an image. It works once the
`ai` feature is licensed and a model provider is connected, which lesson 21 does. Without a
provider it says **No AI provider is enabled. A super admin can enable one under AI
providers.** Review a suggestion before you save it.

## Use it as the trip's cover

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open **Content** > **Trip**, then **Portugal by train**.
2. Under **Cover**, choose **Choose from library**. The **Choose a file** panel lists the
   published files, and its search box, **File name or alt text**, narrows them.
3. Choose the photo. The panel closes, and **Cover** holds the photo's public path.
4. Choose **Save**. The console goes back to the list of trips, where the **Cover** column shows
   the path.

</div>
<div data-path="api">

A `media` field holds the file's public path:

```bash
curl -X PUT http://localhost:3002/api/v1/content/trip/$TRIP_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"cover": "<the public_url of the photo>"}}'
```

The answer is `200` with the trip. Fields you leave out keep their values.

</div>
</div>

The field also takes the address of a file hosted elsewhere. The engine stores what you enter
and does not check it, so link a published file. A private one answers `404` to your readers.

![The trip's Cover field holding the photo's public path, with Choose from library below it.](./images/media-cover.png)

![The trip's Cover field opens Choose a file, the Lisbon photo is picked, and the trip is saved.](./media/media-cover.mp4)

## Import a file from a URL

> **Included free** on every install.

The engine copies a file from an address on the public web into the library. Here
`https://example.com/porto.jpg` stands in for the address of a real photo.

<div class="paths">
<div data-path="console">

1. In **Media library**, choose **Import from URL**.
2. Enter the file's address in **Address**, and what it shows in **Alt text**.
3. Tick **Publish it, so a site or a content field can use its address** to publish it at once.
4. Choose **Import**. The panel closes, the console says **File imported.** and the file joins
   the library. When the address gives no file, the panel says **Could not import the file. Try
   again.**

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/media/import \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/porto.jpg", "folder": "/trips", "alt_text": "Porto from the river", "public": true}'
```

The answer is `201` with the file, and its `metadata.source_url` records the address. An
address with no file behind it answers `502` with `the file could not be fetched from that
address`.

</div>
</div>

The engine refuses private and internal addresses, such as `localhost`, with `422` and `that
address is private or not allowed`.

## Find a file

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Type in the search box above the library, the one that reads **File name**. It matches the file
name, the alt text and the tags, so `tram` finds the photo. A word that matches nothing shows **No files match these
filters**, and **Clear filters** brings back the whole library.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/media/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "lisbon", "kind": "image"}'
```

The answer holds the matches in `items` and their count in `total`.

</div>
</div>

## Crop around a focal point and resize

> **Included free** on every install, up to 1,000 stored image variants per tenant. More need a
> license with the `media-pro` feature.

A focal point tells every crop where the subject is. A transform URL asks for a resized or
converted copy, made on the first request and cached.

<div class="paths">
<div data-path="console">

1. Open the photo. Under **Focal point**, click the tram. You can also move the point with the
   arrow keys. Choose **Save focal point**. The panel says **Focal point saved. Existing crops
   are made again around the new point.**
2. Under **Transform URL**, enter a **Width** of `800` and pick **WebP** in **Format**. Keep
   **Center a crop on the focal point** on. **Expires** offers **Never** for a published file,
   and an hour, a day or a week.
3. Choose **Build URL**. The **Signed URL** appears with **Copy URL**, and the line below it says
   when it expires.

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/media/$MEDIA_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"focal_point": {"x": 0.68, "y": 0.54}}'

curl -X POST http://localhost:3001/api/admin/media/$MEDIA_ID/transform-url \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"w": 800, "fmt": "webp", "focal": {"x": 0.68, "y": 0.54}}'
```

A focal point is a share of the width and the height, from `0` to `1`. The second answer is a
`url` path and `expires_at`, which is `null` for a published file that never expires. Put
`http://localhost:3002` in front of the path.

</div>
</div>

Open the signed URL in a browser. It answers a WebP copy 800 pixels wide.

![The Transform URL form with a width of 800, WebP, Never and the focal crop on, and the signed URL it built, which never expires.](./images/media-transform.png)

![A focal point is clicked on the tram and saved, then a WebP transform 800 pixels wide is built and its signed URL appears.](./media/media-focal-transform.mp4)

[Image transforms](../features/image-transforms.md) lists every parameter, how long a URL lasts
and what happens at the free ceiling.

To remove a file, choose **Delete** in its panel. The console asks **Delete lisbon.jpg?** and
warns that any page that links to the file can no longer load it. Over the API, `DELETE
/api/admin/media/{id}` answers `204`. Keep the photo, because the trip uses it.

## Choose where files are stored

> **Included free** on every install, S3, MinIO, Google Cloud Storage and Azure Blob included.

With no provider, uploads go to a directory on the engine host, which suits one engine. A
provider sends them to an object store instead. An administrator can test a provider, and only
a super admin adds, changes or deletes one.

| Part | What it does |
|---|---|
| **New provider** | Opens the form for a new provider |
| **New uploads go to** | Names the provider that receives the next upload |
| **Provider**, **Writes to**, **State**, **Priority** | Each provider, where it writes, whether it is ready, and its priority |
| **Receiving uploads** | Marks the provider that takes the next upload |
| **Test**, **Edit**, **Duplicate**, **Delete** | The icon buttons on each row, each named with the provider |
| **Type**, **Name** | The kind of store, and the name you know it by |
| **Priority** | Lower numbers receive uploads first |
| **Use TLS**, **Path-style addresses** | How the engine reaches an S3 or MinIO store |
| **Unsigned public URLs** | Serves a local directory's files with no signature, for a CDN in front of it |
| **Enabled** | Whether the provider receives uploads. It starts on in a new form |
| **How storage works** | The fallback directory and how tenants share providers |

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Storage** and choose **New provider**.
2. Pick the **Type**, such as **Amazon S3**, and enter a **Name**. Fill in the fields the type
   asks for. For S3 those are **Bucket**, **Region**, **Access key ID** and **Secret access
   key**, plus **Endpoint** for an S3-compatible service.
3. Turn **Enabled** off, because it starts on, and choose **Create**. The row's **State** reads
   **Disabled**.
4. Choose the plug icon on the row, **Test trip-photos**. A store that accepts the keys answers **trip-photos passed the
   test.** Wrong keys answer **The provider test failed: The S3 provider failed its check. Check
   the region, bucket, endpoint and keys.**
5. Once the test passes, choose the pencil icon, **Edit trip-photos**, turn **Enabled** on and choose **Save**. The row shows
   **Receiving uploads**, and the line above the table says **New uploads go to trip-photos**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/storage/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "trip-photos",
        "provider_type": "s3",
        "bucket": "<your bucket>",
        "region": "eu-west-1",
        "access_key": "<access key id>",
        "secret_key": "<secret access key>",
        "use_ssl": true,
        "enabled": false
      }'

curl -X POST http://localhost:3001/api/admin/storage/providers/<provider id>/test \
  -H "Authorization: Bearer $TOKEN"
```

The test answers `200` either way. `"healthy": true` means the store accepted the keys. A
failed test carries `"healthy": false` and an `error` sentence. `GET
/api/admin/storage/providers` lists the providers. Credentials are stored encrypted and never
shown again.

</div>
</div>

The engine refuses an **Endpoint** on a private or internal address, so the store has to be
reachable on a public one.

![The New provider form for Amazon S3 scrolled to its end: the region and keys filled in, and Enabled turned off above Create.](./images/media-storage-provider.png)

![A new S3 provider is filled in and saved disabled, the test from its row passes, and it is enabled to receive uploads.](./media/media-storage-provider.mp4)

[Storage](../features/object-storage.md) covers every store, uploads straight from the client
and the settings behind it.

## Next

- [6. Reviews and releases](reviews-and-releases.md): send the trip through review and publish
  several entries at once.
- [Media](../features/media.md): the library in full, with virus scanning and public links.
- [Media library for editors](../guides/user/media-library.md): the same screens for people who
  write.
