---
title: Image transforms
description: "Resize, crop around a focal point and convert images to WebP, AVIF, JPEG or PNG from a signed URL. Each is generated on first request and cached."
sidebar:
  order: 43
capability_of: media
covers:
  console: ["/admin/media"]
  api: ["GET /api/admin/media/{id}/transform", "GET /api/v1/media/{id}/transform", "HEAD /api/v1/media/{id}/transform", "PATCH /api/admin/media/{id}", "POST /api/admin/media", "POST /api/admin/media/transform-key/rotate", "POST /api/admin/media/{id}/transform-url"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, up to 1,000 stored variants per tenant. A license with the `media-pro` feature lifts that ceiling. See [pricing](https://lyeve.com/pricing/).

Every image in the [media library](media.md) gets three fixed thumbnails at
upload. Image transforms add any size, crop and format, asked for in a URL. The
copy the URL asks for is a variant. The engine generates it the first time
someone loads the URL, and serves it from storage after that. The URL carries a signature, so nobody can make new sizes by
editing it.

```text
/api/v1/media/{id}/transform?fit=cover&fmt=webp&h=450&q=75&w=800&sig=...
```

:::caution[Beta]
This capability is in beta. It works as this page describes, and its parameters
can still change before it is marked stable.
:::

:::tip[Best for]
- **Responsive images.** Serve one upload at the widths a `srcset` needs, each
  generated once.
- **Modern formats.** Turn a PNG or JPEG upload into WebP or AVIF without
  storing each copy yourself.
- **Crops that keep the subject.** Set a focal point on the file, and every
  `cover` crop centers on it.
- **Showing a private image to someone without an account.** A signed URL to a
  private file works until it expires.
:::

:::note[Use something else when]
- You need the original file at a stable public link. Publish it from the
  [media library](media.md), which serves it at `public_url`.
- You serve images through a CDN that resizes them itself. Point the CDN at the
  original, and it does the work instead.
:::

In LyEve Console, an image's **Preview** in **Media library** holds a
**Focal point** section and a **Transform URL** section. The sections below show
each task there and over the Admin API, and list every parameter.

## How it works

| Step | What happens |
|---|---|
| Sign | An admin asks for a signed URL for one image and one set of parameters. Each tenant signs with its own key. |
| First load | The variant is generated, stored in your [object storage](object-storage.md) and served with `X-Transform-Cache: miss`. |
| Later loads | The stored variant is served with `X-Transform-Cache: hit` and the same `ETag`. A request that sends that `ETag` in `If-None-Match` gets `304 Not Modified`. |
| Delete | Deleting the file deletes its variants. |

A published file's URL does not expire unless you ask it to. A private file's
URL always expires, after an hour by default and a week at most. Responses carry
`Cache-Control`:

- `public, max-age=300` for a published file
- `private, max-age=` the seconds left, for any other file, at most 3600 and
  never past the URL's expiry

## Try it

This works on a free install. For the console steps, you are signed in to the
console. For the API steps, you need an admin token in `TOKEN`, and `jq` to read
the answers. The [quickstart](../getting-started/quickstart.md) shows how to get
a token. Any PNG or JPEG works as the image. This example calls it `desk.png`.

**1. Upload an image.**

<div class="paths">
<div data-path="console">

1. Open **Media library** and choose **Upload files**.
2. Pick `desk.png`. The upload list marks it **Uploaded**.
3. Choose the file. Its **Preview** opens, with the file name under the title.

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/media \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@desk.png" | tee upload.json
MEDIA_ID=$(jq -r '.[0].id' upload.json)
```

The answer is `201` with a list, one entry for each file you sent. These are
the fields that matter here:

```json
[
  {
    "id": "bd8a71cb-fdc8-4196-8040-8ca209394822",
    "filename": "desk.png",
    "content_type": "image/png",
    "width": 1200,
    "height": 800,
    "public": false
  }
]
```

The entry also carries the storage key, size, folder, tags, scan status and a
download `url`. `public` is `false`, so the file is private. `MEDIA_ID` now holds
its `id`.

</div>
</div>

**2. Sign an 800 by 450 WebP crop.**

<div class="paths">
<div data-path="console">

1. In the **Preview**, scroll to **Transform URL**.
2. Under **Fit**, pick **Cover**.
3. Enter `800` in **Width** and `450` in **Height**.
4. In **Format**, pick **WebP**.
5. Under **Expires**, keep **In an hour**.
6. Choose **Build URL**.

**Signed URL** appears below the button, with the time it stops working, such as
**Expires 2026-12-18 04:24 UTC.** The URL starts with the address you opened the
console at. Copy it with the button at its end. Step 3 loads it from a shell,
so set `URL` to it there, in single quotes: `URL='<the signed URL>'`.

![An 800 by 450 WebP crop of desk.png is set up, and Build URL shows its signed address and when it expires.](./media/image-transforms-build-url.mp4)

![The Transform URL section for desk.png, set to Cover, 800 by 450 and WebP, with the signed URL it built and its expiry time.](images/image-transforms.png)

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/media/$MEDIA_ID/transform-url \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"w": 800, "h": 450, "fit": "cover", "fmt": "webp"}' | tee signed.json
URL="http://localhost:3002$(jq -r .url signed.json)"
```

```json
{"expires_at":"2026-12-19T07:59:11Z","url":"/api/v1/media/bd8a71cb-fdc8-4196-8040-8ca209394822/transform?fit=cover\u0026fmt=webp\u0026h=450\u0026w=800\u0026exp=1797667151\u0026sig=27e4f21479f6edd5c19b695c256c8005c3999fce9e7bdc095abdf8a11a51baeb"}
```

`url` is a path, and each `\u0026` in it is an `&` escaped by JSON. `jq -r`
turns them back. The second line puts your Content API address,
`http://localhost:3002`, in front of the path and keeps the whole address in
`URL`. `expires_at` is when the URL stops working.

</div>
</div>

The file is private, so the URL expires in an hour. A published file's URL can
also never expire, and the console then offers **Never** under **Expires**.

**3. Load the URL on the Content API, with no credential.**

```bash
curl -sI "$URL"
```

The answer is `200`. Among its headers are these:

```text
HTTP/1.1 200 OK
Cache-Control: private, max-age=3600
Content-Type: image/webp
Etag: "05e9937598504fe08e484fd16d6a852b"
X-Transform-Cache: miss
```

`miss` means the engine generated the variant for this request and stored it.

**4. Load it again.**

```bash
curl -sI "$URL"
```

The same `Etag` comes back, with `X-Transform-Cache: hit`. The engine served the
stored variant and generated nothing.

## Parameters

| Parameter | Values | Default |
|---|---|---|
| `w`, `h` | 1 to 4096 pixels | The original's size. With one side set, the other keeps the image's shape. |
| `fit` | `cover` crops to fill the box, `contain` fits inside it, `fill` stretches to it. It applies when both `w` and `h` are set. | `cover` |
| `fmt` | `webp`, `avif`, `jpeg`, `png` | The original's format for JPEG, PNG and AVIF, and WebP for anything else |
| `q` | 1 to 100 | `80`. Ignored for PNG. |
| `focal` | `x,y`, each from 0 to 1 | The file's focal point, or the center |

In the console, **Width**, **Height** and **Quality** at `0`, and **Engine
default** under **Fit** and **Format**, leave the parameter out, so the default
applies.

An image is never enlarged. A box larger than the original shrinks to fit it and
keeps its shape. AVIF needs the `avifenc` tool on the server. Without it, an AVIF
request answers WebP, the `Content-Type` says so, and that answer is not stored.

## Sign a URL

`POST /api/admin/media/{id}/transform-url` takes the parameters above as `w`,
`h`, `fit`, `fmt`, `q` and `focal` (`{"x": 0.3, "y": 0.4}`). It also takes
`expires_in`, the seconds the URL lasts, from 0 to 604800. The answer holds `url`
and `expires_at`:

- `url` is a path. Put your Content API address in front of it.
- `expires_at` is when the URL stops working, or `null` for a URL that never
  expires.

A few rules hold for every signed URL:

- Signing uses the instance's encryption key (`ENCRYPTION_KEY`), which protects
  each tenant's signing key.
- A URL signed for one tenant works on no other.
- An admin can preview an image with `GET /api/admin/media/{id}/transform`, the
  same parameters and no signature. The preview answers with
  `Cache-Control: private, max-age=300`.
- A super admin who suspects a URL leaked calls
  `POST /api/admin/media/transform-key/rotate` from a signed-in session. Every
  URL signed with the old key answers `403` from then on, and you sign new ones.

## Set a focal point

The focal point is the spot a `cover` crop centers on. It is free on every
install.

<div class="paths">
<div data-path="console">

1. In the image's **Preview**, find **Focal point**.
2. Click the image where a crop should center, or move the point with the arrow
   keys. The coordinates below the image change, for example to `0.30, 0.40`.
3. Choose **Save focal point**.

The page confirms **Focal point saved. Existing crops are made again around the
new point.** **Reset to center** now appears beside the button. **Transform URL**
shows **Center a crop on the focal point**, switched on, which adds the point to
the URLs you build.

![The Focal point section of a preview of desk.png, with the marker at 0.30, 0.40, the confirmation that the focal point was saved, and the Save focal point and Reset to center buttons.](images/image-transforms-focal.png)

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/media/$MEDIA_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"focal_point": {"x": 0.3, "y": 0.4}}'
```

The answer is `200` with the file, which now carries the point:

```json
{"focal_point": {"x": 0.3, "y": 0.4}}
```

The rest of the answer is the whole file record, its thumbnails included. `x` is the share of
the width from the left and `y` the share of the height from the top.
`{"focal_point": null}` clears it back to the center.

</div>
</div>

A new focal point deletes every variant stored for the file. Each one is
generated again on its next load, and a `cover` crop centers on the new point. A `focal` parameter in a
URL overrides the stored point for that URL.

## The free ceiling

Each tenant keeps up to 1,000 generated variants for free. Only a request that
would generate a new variant counts. Serving one already in storage is always
free, so a URL that has been loaded once keeps working past the ceiling.
Signing URLs, previews of stored variants and setting a focal point never count.
Deleting a file frees the places its variants held.

At the ceiling, a request for a new variant on either transform route answers
`402`. The admin preview names the ceiling and the count, so the console can
show them:

```json
{"cap":"media.variants","current":1000,"error":"cap_exceeded","limit":1000,"upgrade_url":"https://app.lyeve.com/pricing?skus=plugin-media-pro\u0026utm_campaign=media.variants\u0026utm_medium=product\u0026utm_source=admin"}
```

`upgrade_url` is the pricing page for the license that lifts the ceiling, and
the `X-Upgrade-URL` header carries it too.

The signed public URL may be loaded by a visitor with no credentials, so its
refusal says only `{"error": "payment_required"}`. A license with `media-pro`
lifts the ceiling.

## If the license lapses

Every variant already in storage keeps being served, including the ones
generated past 1,000 while licensed. Only the next new variant is refused, with
the `402` above. The original file, its public URL and its thumbnails are never
counted.

## Routes

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET`, `HEAD` | `/api/v1/media/{id}/transform` | Anyone with a signed URL | Serve a transform. |
| `POST` | `/api/admin/media/{id}/transform-url` | `admin`, `super_admin` | Sign a transform URL. |
| `GET` | `/api/admin/media/{id}/transform` | `admin`, `super_admin` | Preview a transform, unsigned. |
| `POST` | `/api/admin/media/transform-key/rotate` | `super_admin`, signed-in session | Retire every URL the tenant signed. |

An [admin token](../how-to/admin-tokens.md) with the `media:read` grant can sign
and preview.

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid transform:` and the reason, such as `w must be a whole number from 1 to 4096` | A value out of range, a name the transform does not know, or a name given twice. |
| `400` | `expires_in must be from 0 to 604800 seconds` | The signature would last longer than a week. |
| `400` | `exp must be a Unix time` | The URL's `exp` was edited. |
| `402` | `cap_exceeded`, `media.variants` | The admin preview asked for a new variant, the tenant stores 1,000 and the license does not carry `media-pro`. Stored variants are still served. |
| `402` | `payment_required` | The same ceiling, reached through a signed public URL. The body names neither the ceiling nor the count. |
| `403` | `transform URL is not signed` | No `sig` in the URL. |
| `403` | `transform URL signature does not match` | The URL was edited, signed for another tenant, or signed with a key that was rotated. |
| `403` | `transform URL has expired` | The `exp` time has passed. Sign a new URL. |
| `404` | `not found` | No such file in the tenant, or a URL with no expiry for a file that is no longer published. |
| `422` | `only images can be transformed` | The file is not an image. |
| `422` | `image cannot be transformed:` and the reason | The original is over 16384 pixels on a side, over 50 megapixels or over 64 MiB, or does not decode. |
| `503` | `failed to read transform key` | Signing on an instance with no encryption key. Set `ENCRYPTION_KEY`. |
| `503` | `this engine has no encryption key, so it cannot sign transforms` | Rotating the key on an instance with no encryption key. Set `ENCRYPTION_KEY`. |

## Related

- [Media](media.md): uploads, the library, thumbnails and public links.
- [Object storage](object-storage.md): where variants are stored.
- [Caching](caching.md): caching content reads.
