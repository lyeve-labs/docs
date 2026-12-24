---
title: Data export screens
description: Every control on the console's Data export screen, from the exports list and its filters to the New export and New schedule drawers.
sidebar:
  order: 13
covers:
  console: ["/admin/data-export"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `data-export` feature. See [pricing](https://lyeve.com/pricing/).

The **Data export** screen turns your content into a file. You start an
export, follow it while it runs and download the file when it finishes. A
schedule starts the same export on a timetable.

**Data export** sits in the sidebar under **Insight**. Only an admin and a
super admin see it there, and only they can open the screen. Without the
`data-export` feature in the license, the screen reads
**Data export is not included in this build.** in place of the lists.

An export holds only the entries and fields your account may read. See
[how data export works](../features/data-export.md#how-it-works).

## Data export

**Insight** > **Data export**. An admin or a super admin can open it.

![The Data export screen searched for almanac. The Running tile reads 1. The almanac-yaml export shows the status running, the step Writing 301 of 10,000 entries, a progress bar and a cancel button. Three finished exports, an earlier almanac-yaml, almanac-json and almanac-csv, show Finished and a download button. The two finished archive_record exports show the 10,000 entry warning. Below, the Schedules table lists trips-nightly as Enabled.](images/console-data-export-running.png)

The screen has two parts: **Exports** at the top and **Schedules** below
it. Each export is one run that made, or tried to make, a file. A schedule
is a timetable that starts a new export each time it is due.

### The tiles

Three tiles sit above the **Exports** table.

- **Exports** counts every export that matches the search and the status
  chip.
- **Running** counts the exports on this page that are pending or running.
- **Failed** counts the failed exports on this page. It turns red when it
  is above zero.

When the list runs over more than one page, the last two tiles read
**Running on this page** and **Failed on this page**.

### The Exports table

The newest export comes first. Each row has these columns:

| Column | What it shows |
|---|---|
| **Name** | The name the export was given, and when it started, in UTC. |
| **What** | The format, such as **CSV**, and the content types it covers. **Every content type** means no type was picked. **with definitions** means the file holds the content type definitions too. |
| **Status** | The status badge and a step, described below. |
| **Entries** | While it runs, the entries read so far. Once it finishes, the entries in the file. **of** and a number give the total that matched. |
| **Size** | The size of the file. A dash means there is no file yet, or none was made. |
| **Actions** | The download and cancel buttons, described below. |

The status badge reads `pending`, `running`, `completed`, `failed` or
`canceled`. Next to it, a step says what the export is doing:

- A pending or running export shows a progress bar named after its step.
  The steps are **Waiting to start**, **Starting** and **Reading entries**.
  Then come **Writing 2,000 of 10,000 entries**, **Packing the files into a
  zip** and **Storing the file**.
- A finished export shows **Finished**.
- A canceled or failed export names the step it stopped at, such as
  **Canceled while writing entries**. A failed export also shows its error
  in red.

While any export runs, a line above the table reads
**One export is running.** or the number running, then
**This list updates until every export finishes.** The screen reads the
list again every two seconds until nothing runs.

An export that stopped at the limit shows a warning under **Entries**:
**This export reached the 10,000 entry limit, so entries past it are not in
the file.** To get every entry, run one export per content type or status.
See [Limits](../features/data-export.md#limits).

### Controls on the screen

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the exports, the schedules and the content types again. | Admin, super admin |
| **New export** | Opens the **New export** drawer. It shows in the header, and on the empty screen that reads **No exports yet**. | Admin, super admin |
| **Search exports** | Keeps the exports whose name or format holds the text you type, in any case. It reads **Name or format** when empty. | Admin, super admin |
| **Status** chips | Keep the exports of one status: **All**, **Pending**, **Running**, **Completed**, **Failed** or **Canceled**. A chip keeps the search. | Admin, super admin |
| **Clear filters** | Shows on the screen that reads **No exports match these filters**. It clears the search and the chip. | Admin, super admin |
| **Download** and the export's name (download icon) | Downloads the file, named after the export. It shows only on a finished export with a file. | Admin, super admin |
| **Cancel** and the export's name (cross icon) | Stops a pending or running export at once, with no dialog. The screen reads **Export canceled. No file was created.** | Admin, super admin |
| Pager | Moves through the exports, 50 per page. It reads the range shown, such as **Exports 1 to 3 of 3**. | Admin, super admin |

The search and the chip go into the page address, so a reload or a shared
link keeps them. An export cannot be deleted. It stays in the list.

An export can finish before **Cancel** reaches it. The screen then reads
**job already in terminal state: completed** above the tiles, and the row
shows **Finished** once the list reads again.

To walk these tasks, see
[Follow, download and cancel an export](../features/data-export.md#follow-download-and-cancel-an-export).

### The New export drawer

**New export** opens it. The drawer reads **The export runs in the
background. You can download the file here when it finishes.**

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Names the export and the file it downloads as. Required. It starts as **Export** and today's date, such as `Export 2026-12-21`. | Admin, super admin |
| **Content types** | Picks the content types to export. You can search the list. Left empty, the export holds every content type. The hint counts the types, such as **1 of 14 content types.** | Admin, super admin |
| **Format** | Picks the file format, each with a one-line hint: **JSON**, **NDJSON**, **YAML**, **CSV**, **Markdown**, **Hugo** or **Custom template**. **JSON** is chosen at first. The hint below says an export holds at most 10,000 entries. | Admin, super admin |
| **Template** | Shows only for **Custom template**. Your Go text/template, rendered once per entry. Required. The hint lists the fields it can use, from `.Schema` to `.UpdatedAt`. | Admin, super admin |
| **Statuses** | Limits the export to **Published**, **Draft** or **Archived** entries. Leave all three unchecked to export every status. | Admin, super admin |
| **Include the content type definitions** | Adds each content type's definition. In JSON and YAML it goes inside the file. In any other format it is a `schemas.json` file beside the data, so the download becomes a zip. Off at first. | Admin, super admin |
| **Bundle referenced media** | Makes the download a zip with a folder per entry, holding the entry and the files it references. Off at first. | Admin, super admin |
| **Cancel** | Closes the drawer and starts nothing. | Admin, super admin |
| **Start** | Starts the export and closes the drawer. The screen reads **Export started.** and the new row appears at the top. | Admin, super admin |

**Start** keeps the drawer open and shows why when it cannot start the
export. When every export slot is taken, it reads **Too many exports are
running. Wait for one to finish, then start this one.** A template the
engine refuses shows its reason in the drawer too.

The formats are described in [Formats](../features/data-export.md#formats),
and templates in
[Write a custom template](../features/data-export.md#write-a-custom-template).
Sending a file to S3 and the other filters take the Admin API. See
[Options](../features/data-export.md#options).

## Schedules

The **Schedules** table sits below **Exports** on the same screen. An admin
or a super admin can use it. With no schedule, it reads
**No schedules yet**, with a **New schedule** button.

Each row has these columns:

| Column | What it shows |
|---|---|
| **Name** | The schedule's name. |
| **When** | The timetable in words, such as **Every day at 02:00 UTC**, with the cron expression below it. A custom expression shows as it is. |
| **What** | The format and the content types each run exports. |
| **State** | **Enabled**, **Paused** or **Enabled, no next run planned**, described below. |
| **Last run** | When the schedule last started an export. A dash means it has not run yet. |
| **Next run** | When it runs next, in UTC. A paused schedule shows a dash. |
| **Actions** | The pause or resume button and the delete button. |

The **State** badge reads:

- **Enabled** when the schedule is on and has a next run.
- **Paused** when it is off. A schedule also turns off by itself when the
  account that saved it is no longer active in the tenant. Choose
  **Resume**, and your account becomes the one its runs act as.
- **Enabled, no next run planned** when it is on but holds no next run.
  Pause it and resume it, and the engine plans the next run.

Each run adds an export to the **Exports** table, named after the schedule
and the time it started. A schedule that fell behind runs once and moves on
to its next time.

| Control | What it does | Who can use it |
|---|---|---|
| **New schedule** | Opens the **New schedule** drawer. It shows next to the heading, or on the empty screen. | Admin, super admin |
| **Pause** and the schedule's name (pause icon) | Turns the schedule off. The state becomes **Paused**, **Next run** empties, and the button becomes **Resume**. | Admin, super admin |
| **Resume** and the schedule's name (play icon) | Turns the schedule on. The state becomes **Enabled** and **Next run** shows the next time. | Admin, super admin |
| **Delete** and the schedule's name (trash icon) | Asks **Delete schedule** and its name, with **No new exports start from it. Exports it already started stay in the list.** | Admin, super admin |
| **Delete** (in the dialog) | Deletes the schedule. **Cancel** keeps it. | Admin, super admin |

To walk these tasks, see step 4 and step 5 of
[Try it](../features/data-export.md#try-it).

### The New schedule drawer

**New schedule** opens it. The drawer reads **Run this export on a
timetable, in UTC. Missed runs are caught up with a single run.**

![The New schedule drawer. Name holds almanac-weekdays, When is set to Custom cron expression, and Cron expression holds 30 6 * * 1-5. Content types, Format, Statuses and the two switches follow, and Run on the timetable is on at the bottom.](images/console-data-export-schedule.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Names the schedule and the exports it starts. Required. | Admin, super admin |
| **When** | Picks the timetable: **Every hour**, **Every day at 02:00 UTC**, **Every Monday at 02:00 UTC**, **On the first of each month at 02:00 UTC** or **Custom cron expression**. **Every day at 02:00 UTC** is chosen at first. | Admin, super admin |
| **Cron expression** | Shows only for **Custom cron expression**. Five fields (minute, hour, day of month, month, weekday), or `@hourly`, `@daily`, `@weekly`, `@monthly` or `@every 6h`. Required. Times are in UTC. | Admin, super admin |
| **Content types**, **Format**, **Template**, **Statuses**, **Include the content type definitions**, **Bundle referenced media** | The same fields as in the **New export** drawer. They set what each run exports. | Admin, super admin |
| **Run on the timetable** | On, the schedule starts enabled. Off, it starts paused. On at first. | Admin, super admin |
| **Cancel** | Closes the drawer and saves nothing. | Admin, super admin |
| **Create** | Saves the schedule and closes the drawer. The screen reads **Schedule created.** | Admin, super admin |

An expression the engine cannot read keeps the drawer open with
**cron_expression must be five fields or a descriptor such as @daily**. So
does an expression that never comes due, such as February 30.

The rules for cron expressions and how runs start are in
[Schedules](../features/data-export.md#schedules).
