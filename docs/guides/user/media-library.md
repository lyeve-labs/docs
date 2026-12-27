---
title: Media library
description: "Upload, organize, find and publish images and files in LyEve Console's media library, and use them in your content."
sidebar:
  order: 4
covers:
  console: ["/admin/media"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, local disk and S3 storage alike, with up to 1,000 generated image variants per tenant. More variants need a license with the `media-pro` feature.

The media library keeps your images, documents, video and audio in one place for your tenant.
This page covers it in LyEve Console: uploading, finding, describing and publishing files,
and putting them in content. Open **Media library** in the sidebar. You need the `admin` or
`super_admin` role.

The same tasks over the Admin API, with every setting, are on [Media](../../features/media.md).

![The media library in grid view, with three images, a file name search and the Upload files and Import from URL buttons.](images/media-library.png)

## Upload files

1. In the sidebar, open **Media library**. The line under the title counts your files, such as
   **9 files**. Below it the page states the default limit: **By default a file can be up to
   10.0 MB. SVG files are not accepted.**
2. Choose **Upload files**. Your system's file picker opens. You can also drag files from your
   computer onto the library, which skips the next step.
3. Choose one or more files. The picker offers images, PDFs, video, audio and text files. It
   leaves out SVG files.
4. A message confirms how many arrived, such as **Uploaded 2 files**. The new files are first
   in the list.

A new file lands in the top folder, `/`, with no alt text. It carries a tag for its kind, such
as `image`. Add the rest in the file's details, below. An image wider or taller than 150
pixels also gets smaller copies, its thumbnails, on its own.

The library checks each file as it arrives:

- A file whose content does not match its type is refused.
- An SVG file is always refused, with the message **SVG uploads are not allowed**.
- A file over a size limit is refused. The message names the file and the limit, such as
  **banner.pdf is larger than the 10.0 MB limit and was not uploaded.**

Two limits apply. The server refuses any request over 10 MiB, and the library refuses a file
over 100 MiB. A file over 10 MiB needs your operator to raise the server limit, and a file
over 100 MiB needs both raised. Both settings are on
[Media](../../features/media.md).

When one file is refused, the files after it in the same pick are not sent. Choose them again.

## Import a file from another site

1. Choose **Import from URL**. A panel of the same name opens.
2. In **Address**, enter the file's http or https address, such as
   `https://example.com/logo.png`.
3. For an image, enter **Alt text**: what the image shows, for readers who cannot see it.
4. Check **Publish it, so a site or a content field can use its address** if you will use it
   in content right away.
5. Choose **Import**. The panel closes and the message **File imported.** appears.

An imported file meets the same checks as an upload. A private or internal address, such as
`http://127.0.0.1:8080/logo.png`, is refused with **That address is private or not
allowed.**

## Find a file

- Type in the search box, which reads **File name**. The list narrows as you type, after a
  short pause. It matches file names, alt text and tags.
- To see every file again, choose **Clear search**, the cross at the end of the box. A search
  that matches nothing shows **No files match these filters** with a **Clear filters** button.
- Switch between **Grid** and **List**. The list shows each file's **Name**, **Type**,
  **Size** and when it was **Uploaded**. The console keeps your choice in this browser.

The library shows 60 files a page, newest first, and the pager under the list moves between
pages.

## Describe a file

1. Choose a file. The **Preview** panel opens with the file and its **Name**, **Type**,
   **Size** and **Uploaded** time. An image also shows its **Dimensions**, such as
   **1200 x 800**.
2. Under **Details**, fill in what you need:
   - **Alt text**: what the image shows, for readers who cannot see it. Screen readers read
     it, and search engines index it. Set it on every image you publish.
   - **Tags**: separated by commas. The box starts with the file's current tags, such as
     `image`. Search finds a file by its tags.
   - **Folder**: lower-case letters, digits, `_`, `-` and `/`, such as `/products/2026`.
3. Choose **Save**. The file keeps exactly what the three boxes hold, so a tag you delete
   from the box is removed.

With the [AI](../../features/ai.md) feature running, an image shows **Suggest alt text**,
marked **Beta**. It writes a description into **Alt text** for you to review. Nothing is kept
until you choose **Save**.

## Publish a file

A file is **Private** until you publish it: only someone signed in to the console can open
it. Its address field reads **Console URL**.

1. Open the file's **Preview**. The badge reads **Private**.
2. Choose **Publish**. The badge changes to **Published**, and the address field becomes
   **Public path**, such as
   `/api/v1/media/79cc38d9-e1b9-4c11-897f-8a8586d42757/harbor.png`. Anyone can load the file
   at that path on your site's address.
3. Choose **Copy URL** to copy the path. For an image you can also choose **Copy as Markdown**
   or **Copy as HTML**. Both snippets use the alt text, or the file name when there is none.

   ![The Preview panel for harbor.png, with the Published badge, the Unpublish button, and the Public path, Markdown and HTML fields, each with a copy button.](images/media-library-preview.png)

To take the address back, choose **Unpublish**. Anyone who loads it afterward gets
`404 not found`.

![harbor.png is moved to a folder and saved, then Publish makes it public and Copy URL copies its address.](./media/media-library-describe-publish.mp4)

## Crop and resize an image

An image's **Preview** has two more parts, **Focal point** and **Transform URL**.

A focal point is the spot a crop centers on, such as a face in a wide photo.

1. Under **Focal point**, click where crops should center. The arrow keys move the point too.
2. Choose **Save focal point**. The message **Focal point saved.** appears, and existing
   crops are made again around the new point. **Reset to center** puts it back.

A transform URL is a signed link to a resized or converted copy of the image. The copy is made
on the first request and cached after that.

1. Under **Transform URL**, set what you need. **Width** and **Height** of `0` keep the
   original size. **Fit** says how the image fills that box: **Cover** crops, **Contain**
   fits the whole image, **Fill** stretches it. **Format** and **Quality** keep the engine's
   defaults unless you pick one.
2. Under **Expires**, choose how long the link works. A private file's link always expires,
   at most **In a week**. A published file's link can also last forever, with **Never**.
3. Choose **Build URL**. The **Signed URL** box shows the link with **Copy URL**, and a line
   under it gives the expiry, such as **Expires 2026-12-19 09:00 UTC.**

Each tenant keeps up to 1,000 generated copies for free. The parameters and the limits are on
[Image transforms](../../features/image-transforms.md).

## Use a file in content

A media field on an entry stores the file's public path.

1. Publish the file first.
2. Open the entry. Beside the media field, choose **Choose from library**.
3. The **Choose a file** panel lists your published files. Type a file name or alt text in
   its box to narrow the list.
4. Choose the file. The panel closes, and the field holds its public path, such as
   `/api/v1/media/79cc38d9-e1b9-4c11-897f-8a8586d42757/harbor.png`.
5. Save the entry.

![The library panel opens from a post's Cover field, harbor.png is found and picked, and the post is saved with its path.](./media/media-library-use-in-content.mp4)

The panel lists published files only. If it says **No published files**, publish one first.
You can also type the full address of a file hosted elsewhere into the field.

## Download or delete a file

In the file's **Preview**, **Download** saves the original.

To delete it, choose **Delete**. The console asks **Delete harbor.png?**, and **Delete**
confirms. The file, its thumbnails and its details are removed. This cannot be undone, and an
entry that pointed at the file keeps a link that no longer works.

## Where files are kept

Your operator decides once for the instance whether files go to local disk or to an S3
compatible store. The library works the same either way. See
[Object storage](../../features/object-storage.md).

## Where to go next

- [Creating and editing content](content-editing.md): the media field and every other kind.
- [Media](../../features/media.md): the API, the limits and the settings.
