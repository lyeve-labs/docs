---
title: Media library and imports
description: What the Media library and Imports screens show, who can open them, and what every button, field and drawer on them does.
sidebar:
  order: 9
covers:
  console: ["/admin/media", "/admin/imports", "/admin/imports/templates"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

These screens bring files and rows into LyEve. The **Media library** holds
the images, documents, video and audio your content uses. **Imports** turns a
file of rows into entries of one content type, and keeps a record of each
import.

Both are included free on every install, and both open for an admin or a
super admin only. Other roles see neither in the sidebar. A few parts need
more:

- Saving or changing a mapping template, and the date, split and lookup
  transforms, need a license with the `content-pro` feature.
- Each tenant keeps up to 1,000 generated image variants for free. A license
  with the `media-pro` feature lifts that ceiling.
- **Suggest alt text** shows on an image only while AI runs on the engine.
  It works once a provider is enabled.

**Media library** sits in the top part of the sidebar, under **Reviews**.
**Imports** sits under **Insight**, beside **Data export**.

## Media library

**Media library** in the sidebar. An admin or a super admin can open it.

![The Media library in the List view, searched for png. The table lists team.png, desk.png and harbor.png, each an Image with its size and upload time. Grid and List sit beside the search box.](images/console-media-and-imports-media.png)

The title shows how many files the library holds, such as **4 files**. A
line under it gives the upload limit: **By default a file can be up to 10.0
MB. SVG files are not accepted.** Below it sit the search box and the view
switch.

The **Grid** view shows a thumbnail of each file with its name and size. The
**List** view shows a table with these columns:

- A thumbnail.
- **Name**: the file name. It opens the file's preview.
- **Type**: **Image**, **Video**, **Audio**, **PDF** or **File**.
- **Size**: the file size.
- **Uploaded**: when the file arrived, in UTC.

The library lists the newest files first, 60 to a page. The console
remembers the view you chose in this browser.

| Control | What it does | Who can use it |
|---|---|---|
| **Upload files** | Opens the file picker. Each file you pick uploads in turn, and a list shows each one as **Waiting**, **Uploading**, **Uploaded** or **Failed**. | Admin, super admin |
| The library itself | Takes files you drag onto it, the same way as **Upload files**. While you drag, an outline reads **Drop files to upload**. | Admin, super admin |
| **Retry** | Shows beside a file the engine refused. It sends the file again. | Admin, super admin |
| **Import from URL** | Opens the **Import from URL** drawer. | Admin, super admin |
| Search box (**File name**) | Finds files as you type. It matches file names, alt text and tags. | Admin, super admin |
| **Grid**, **List** | Switches between thumbnails and the table. | Admin, super admin |
| A tile or a file name | Opens the file's **Preview** drawer. | Admin, super admin |
| **Clear filters** | Shows when no file matches the search, under **No files match these filters**. It clears the search. | Admin, super admin |
| Pager | Turns the pages of the library. | Admin, super admin |

To upload or find a file step by step, see
[Upload files](../guides/user/media-library.md#upload-files) and
[Find a file](../guides/user/media-library.md#find-a-file).

### Import from URL

**Media library** > **Import from URL**. The drawer copies a file from an
`http` or `https` address into the library. The engine refuses private and
internal addresses.

| Control | What it does | Who can use it |
|---|---|---|
| **Address** | The address to copy from. You fill it in, and it is required. | Admin, super admin |
| **Alt text** | What the image shows, for readers who cannot see it. Optional. | Admin, super admin |
| **Publish it, so a site or a content field can use its address** | Publishes the file as it arrives. Off by default. | Admin, super admin |
| **Import** | Copies the file in. The page confirms **File imported.** The button stays off until **Address** holds text. | Admin, super admin |
| **Cancel** | Closes the drawer without importing. | Admin, super admin |

To import a file step by step, see
[Import a file from another site](../guides/user/media-library.md#import-a-file-from-another-site).

### Preview

**Media library** > a file. The drawer's title is **Preview**, with the file
name under it. It holds these parts, from top to bottom:

- **The preview.** An image shows at fit size. Scroll to zoom, drag to pan,
  and double-click to switch between fit and 100%. Video and audio play in
  place. A PDF reads **Download to view this PDF**.
- **The facts.** **Name**, **Type**, **Size**, **Dimensions** when the
  engine knows them, and **Uploaded**.
- **Download** and **Delete**.
- **Publishing.** A badge reads **Published** or **Private**, with a button
  that switches it.
- **The addresses.** A published file shows its **Public path**. A private
  file shows its **Console URL**, which opens only for someone signed in to
  the console. An image also shows the address as **Markdown** and as
  **HTML**.
- **Focal point**, on an image only.
- **Transform URL**, on an image only.
- **Details**: **Alt text**, **Tags** and **Folder**.

| Control | What it does | Who can use it |
|---|---|---|
| Zoom out, the zoom slider, Zoom in, **Fit**, **100%** | Zoom the image preview. **Fit** shows the whole image, and **100%** shows it at its real size. | Admin, super admin |
| **Download** | Downloads the original file. | Admin, super admin |
| **Delete** | Asks **Delete** the file name**?** and warns that a page linking to it can no longer load it. **Delete** in the dialog removes the file for good. | Admin, super admin |
| **Publish** | Gives the file a public path that a site or a content field can use. | Admin, super admin |
| **Unpublish** | Takes the public path away. The file opens only for someone signed in to the console. | Admin, super admin |
| **Copy URL** | Copies the public path or the console URL. | Admin, super admin |
| **Copy as Markdown**, **Copy as HTML** | Copies an image snippet that uses that address and the alt text. | Admin, super admin |
| The image under **Focal point** | Places the point crops center on, where you click. The arrow keys move it in steps of 5%. | Admin, super admin |
| **Save focal point** | Saves the point. The drawer confirms **Focal point saved.** Existing crops are made again around it. | Admin, super admin |
| **Reset to center** | Clears the saved point. It shows once a point is saved. | Admin, super admin |
| **Alt text** | What the image shows. Screen readers read it, and search engines index it. | Admin, super admin |
| **Suggest alt text** | Asks an AI model to describe the image and puts the text in **Alt text**. Review it before you save. | Admin, super admin, while AI runs with an enabled provider |
| **Tags** | Words to find the file by, separated by commas. | Admin, super admin |
| **Folder** | Where the file is filed. It takes lower-case letters, digits, `_`, `-` and `/`. The default is `/`. | Admin, super admin |
| **Save** | Saves **Alt text**, **Tags** and **Folder**. | Admin, super admin |
| **Cancel** | Closes the drawer. | Admin, super admin |

**Transform URL** builds a signed link to a resized or converted copy of the
image. The engine makes the copy on the first request and caches it.

| Control | What it does | Who can use it |
|---|---|---|
| **Fit** | How the image fills a box of the width and height you set. **Engine default** is the same as **Cover**, which fills the box and crops the rest. **Contain** fits the whole image inside, and **Fill** stretches it. | Admin, super admin |
| **Width**, **Height** | The size in pixels. 0, the default, keeps the original. | Admin, super admin |
| **Format** | **WebP**, **AVIF**, **JPEG** or **PNG**. **Engine default** keeps the original's format when the engine can write it, and WebP otherwise. | Admin, super admin |
| **Quality** | 1 to 100. 0, the default, means 80. A PNG ignores it. | Admin, super admin |
| **Expires** | When the link stops working: **In an hour**, **In a day** or **In a week**. A private file starts on **In an hour**. A published file also offers **Never**, which is its default. | Admin, super admin |
| **Center a crop on the focal point** | Crops around the saved focal point. It shows once a point is saved, and it is on by default. | Admin, super admin |
| **Build URL** | Signs the link and shows it under **Signed URL**, with when it expires. | Admin, super admin |
| **Copy URL** under **Signed URL** | Copies the signed link. | Admin, super admin |

To describe, publish or crop a file step by step, see
[Describe a file](../guides/user/media-library.md#describe-a-file),
[Publish a file](../guides/user/media-library.md#publish-a-file) and
[Set a focal point](../features/image-transforms.md#set-a-focal-point). The
link parameters are in [Image transforms](../features/image-transforms.md).
For AI alt text, see
[Suggest alt text for an image](../features/ai.md#suggest-alt-text-for-an-image).

## Imports

**Insight** > **Imports**. An admin or a super admin can open it. When the
engine does not run bulk import, the page shows **Imports are not included in
this build.** instead.

![The rows drawer of lighthouses-update.csv, which finished with rows rejected. It lists 1 created, 0 updated, 2 skipped and 1 rejected. Rejected rows shows row 4 with no title or slug. Skipped rows shows rows 1 and 2, whose code already exists. Close is at the bottom.](images/console-media-and-imports-rows.png)

Two tabs sit under the title: **History** and **Mapping templates**. The
**History** tab opens with two cards. **How an import works** explains the
dry run, the key field and the rollback. **Sources** lists what an import
reads: an uploaded file, a web address, or another LyEve engine's data
export.

Three counts follow: **Imports**, **Running** and **Finished with rows
rejected**. While an import runs, a line says how many are running, and the
history updates every two seconds until each one finishes.

The **History** table lists the newest imports first, 25 to a page:

- **Source**: the file name, the content type and the format. It adds
  **web address** for a file the engine fetched, and **create and update**
  for an import that updates entries. A dry run carries the badge **Dry run,
  nothing written**.
- **Outcome**: **Running** with a progress bar, **Every row imported**,
  **Finished with rows rejected**, **Finished with nothing imported**,
  **Stopped**, **Rolled back** or **Failed**.
- **Created**, **Updated**, **Skipped** and **Rejected**: the row counts.
  **Rejected** also gives the share of the rows read, such as **25% of the 4
  rows read**.
- **Actions**: the buttons in the table below.

The engine deletes an import's rows after its retention period. The line
then says so, and the rows, download and rollback buttons go away.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the history again. | Admin, super admin |
| **New import** | Opens the **New import** drawer. | Admin, super admin |
| **History**, **Mapping templates** | Switches between the history and the templates. | Admin, super admin |
| List button (**Rows of the import of** the file) | Opens the import's rows drawer. | Admin, super admin |
| Download button (**Download the rows rejected from** the file) | Downloads the rejected rows as a CSV file, such as `lighthouses-update-rejected.csv`. It shows when the import rejected a row. | Admin, super admin |
| Stop button (**Cancel the import of** the file) | Asks to confirm, then stops a running import. Rows it already wrote stay. | Admin, super admin, on a running import |
| Undo button (**Roll back the import of** the file) | Asks to confirm, then deletes the entries the import created. Entries it updated keep the imported values. | Admin, super admin, on a finished import that created an entry |
| Pager | Turns the pages of the history. | Admin, super admin |

The rollback dialog counts what it deletes, such as **The 1 entry it created
is deleted, with any edits made to it since.** **Roll back** confirms, and
the outcome then reads **Rolled back**. The import stays in the history.

To check, cancel and undo an import step by step, see
[Try it](../features/bulk-import.md#try-it) and
[Check, cancel and undo](../features/bulk-import.md#check-cancel-and-undo).

### Rows drawer

**Insight** > **Imports** > the rows button on an import. The drawer's title
is **Import of** the file name, with the outcome under it.

The drawer lists **Content type**, **Source**, **When an entry exists** and
**Key field**. **Source** reads **Upload** or **Web address**, with the
format. **When an entry exists** reads **Leave it alone** for create only, or
**Update it** for create and update. Four counts follow: **Created**,
**Updated**, **Skipped** and **Rejected**.

- **Rejected rows** lists each rejected row with its number and the reason,
  then the error code, such as **the row has neither a title nor a slug
  (validation_error)**. Without one it reads **No row was rejected.**
- **Skipped rows** shows only when the import skipped a row. Each row gives
  its number and the reason, such as **an entry with this code already
  exists, and a create-only import leaves it alone**.

Row 1 is the first row under the header. The drawer lists up to 100 rejected
rows and 100 skipped rows. The address carries the import's id, so a link to
it opens the same drawer.

| Control | What it does | Who can use it |
|---|---|---|
| **Download all** N **as CSV** | Downloads every rejected row, with its row number, error code, reason and the values the file held. | Admin, super admin |
| **Close** | Closes the drawer. | Admin, super admin |

To read the rows step by step, see
[Read the rejected and skipped rows](../features/bulk-import.md#read-the-rejected-and-skipped-rows).

### New import

**Insight** > **Imports** > **New import**. The drawer walks three steps:
**Source**, **Map** and **Check**. Nothing is written until the last step.

**Source** names the file, its content type and its format:

| Control | What it does | Who can use it |
|---|---|---|
| **Source**: **Upload a file**, **From a web address** | Picks where the file comes from. **Upload a file** is the default. | Admin, super admin |
| **File** | The file to import: CSV with a header row, XLSX, JSON, NDJSON or YAML, up to 50 MB. A LyEve data export imports as it is. The field shows the file you chose, with **Remove**. | Admin, super admin |
| **Address** | An `http` or `https` link the engine fetches the file from. The engine refuses private and internal addresses. | Admin, super admin |
| **Content type** | The content type each row becomes an entry of. | Admin, super admin |
| **Format** | **Read it from the file**, the default, or a fixed format. | Admin, super admin |
| **Sheet** | The worksheet to read from an XLSX file. Empty reads the first sheet. It shows for a workbook only. | Admin, super admin |
| **Mapping template** | Fills the content type, the columns, the transforms, the key and the mode from a saved template. It shows when the tenant has a template. | Admin, super admin |
| **Read the file** | Reads the file and moves to **Map**. | Admin, super admin |
| **Cancel** | Closes the drawer. | Admin, super admin |

A CSV file or a sheet can have up to 1,024 columns and 5,000,000 cells. The
engine refuses a larger file before it imports any row.

**Map** opens with a line such as **1 row of CSV from lighthouses-extra.csv.**
and the first five rows. The mapping table lists each field of the content
type, plus **Entry slug**, **Entry title** and **Entry status**. The console
guesses each column from its name.

| Control | What it does | Who can use it |
|---|---|---|
| **Sheet** | Picks another sheet of the workbook, and maps its columns again. It shows when the workbook has more than one sheet. | Admin, super admin |
| **Column for** a field | The file column that fills the field, or **Not imported**. | Admin, super admin |
| **Transform for** a field | **As it is**, **Trim spaces**, **Lower case** or **Upper case**. **Parse a date**, **Split into a list** and **Look up a value** each show their own options. | Admin, super admin. The last three need `content-pro`. |
| **When an entry already exists**: **Create only**, **Create and update** | **Create only** skips a row that matches an entry. **Create and update** updates the entry a row matches. | Admin, super admin |
| **Key field** | The field that matches a row to an existing entry. **No key: every row is a new entry** is the default for create only. | Admin, super admin |
| **Dry run** | Checks every row and writes nothing, then moves to **Check**. | Admin, super admin |
| **Back** | Returns to **Source**. | Admin, super admin |

Without `content-pro`, each of the three paid transforms reads **needs a
license** in the list.

**Check** shows three counts: **Rows in the file**, **Would import** and
**Would be rejected**. Each rejected row is listed with its reason. A badge
names the mode, beside the key, such as **Create only** and **Key: code**.

| Control | What it does | Who can use it |
|---|---|---|
| **Import** N **rows** | Starts the import. The page confirms **Import of** the file **started**, and the import appears at the top of **History**. The button stays off when no row would import. | Admin, super admin |
| **Back** | Returns to **Map**. | Admin, super admin |

These sections of [Bulk import](../features/bulk-import.md) walk the wizard
step by step:

- [Try it](../features/bulk-import.md#try-it)
- [Import from a web address](../features/bulk-import.md#import-from-a-web-address)
- [Import an Excel workbook and pick a sheet](../features/bulk-import.md#import-an-excel-workbook-and-pick-a-sheet)
- [Parse dates, split lists and look values up](../features/bulk-import.md#parse-dates-split-lists-and-look-values-up)

## Mapping templates

**Insight** > **Imports** > **Mapping templates**. An admin or a super admin
can open it. A template saves a column mapping with its transforms, key and
mode, so the next import of the same kind of file needs no mapping.

![The New template drawer. Name holds Lighthouse list, Content type is lighthouse, Create and update is chosen and Key field is code. Two mapping rows map the title and code columns onto the title and code fields. Add column, Cancel and Create sit below.](images/console-media-and-imports-template.png)

The table lists each template with these columns:

- **Template**: its name.
- **Content type**: the type it maps onto.
- **Columns**: the file columns it reads, separated by semicolons. A column
  with a transform names it too.
- **When an entry exists**: **Leave it alone**, or **Update it, key** and the
  key field, such as **Update it, key code**.

Without `content-pro`, a notice says that your license does not include
saving templates or the paid transforms. Saved templates still apply with
their transforms, and you can still delete one.

| Control | What it does | Who can use it |
|---|---|---|
| **New template** | Opens the **New template** drawer. | Admin, super admin, with `content-pro` to save |
| **History**, **Mapping templates** | Switches back to the import history. | Admin, super admin |
| Pencil button (**Edit** the name) | Opens the template in the drawer, titled **Edit** and the name. | Admin, super admin, with `content-pro` to save |
| Trash button (**Delete** the name) | Asks **Delete template** and the name, and says imports that used it keep their history. **Delete** removes it. | Admin, super admin |

The drawer holds these controls:

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The template's name. Required, and unique in the tenant. | Admin, super admin |
| **Content type** | The content type the template maps onto. | Admin, super admin |
| **When an entry already exists**: **Create only**, **Create and update** | What an import does with a row whose key finds an entry. | Admin, super admin |
| **Key field** | The field that matches a row to the entry it updates. It shows for **Create and update**. | Admin, super admin |
| **Column in the file** | The column name, as the file's header row writes it. | Admin, super admin |
| **Field** | The field that column fills. | Admin, super admin |
| **Transform** | What to do to each value before it is stored, as on the **Map** step. | Admin, super admin. Date, split and lookup need `content-pro`. |
| Trash button (**Remove column** and the column) | Removes that mapping row. | Admin, super admin |
| **Add column** | Adds a mapping row. | Admin, super admin |
| **Create** or **Save** | Saves the template. The page confirms with its name, such as **Lighthouse list created.** | Admin, super admin, with `content-pro` |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |

To save and use a template step by step, see
[Save a mapping as a template](../features/bulk-import.md#save-a-mapping-as-a-template).
How a key field matches rows is in
[Create or update](../features/bulk-import.md#create-or-update).
