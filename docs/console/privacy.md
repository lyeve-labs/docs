---
title: "Privacy: requests, settings, masking and residency"
description: What each privacy screen in the console shows, who can open it, and what every button and field on it does.
sidebar:
  order: 6
covers:
  console: ["/admin/gdpr", "/admin/settings/privacy", "/admin/settings/pii", "/admin/settings/pii/reads", "/admin/settings/residency"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

These screens handle personal data. Use them to answer a person who asks
for a copy of their data or asks you to erase it. They also set what
people may export themselves, what is masked in answers and logs, and
where each tenant's data is kept. Each one sits under **Settings** in the
sidebar.

Privacy requests and the **Privacy** settings are included free. Two
screens need a license feature:

- **PII masking** needs `pii-mask`.
- **Data residency** needs `data-residency`.

Without the feature, the screen shows a notice in place of its controls.

[Answer privacy requests](../features/answer-privacy-requests.md) walks
each request with the API as well.

## Who sees each screen

| Screen | Menu | Super admin | Admin | Editor or viewer |
|---|---|---|---|---|
| **Privacy requests** | **Settings** > **Privacy requests** | Yes | No | No |
| **Privacy** | **Settings** > **Privacy** | Yes | Yes | No |
| **PII masking** | **Settings** > **PII masking** | Yes | By address only | No |
| **Data residency** | **Settings** > **Data residency** | Yes | No | No |

An admin who types the address of **Privacy requests** gets **No access**
with **Only a super admin can open this page.**

**PII masking** is in the menu for a super admin only. An admin can still
type `/admin/settings/pii` and use every control on it.

An admin who opens **Data residency** sees the page title and one notice.
It begins **Only a super admin can see regions and the residency
report**.

## Privacy requests

**Settings** > **Privacy requests**. Only a super admin can open it.

![Privacy requests after an export of you@example.com. The count line reads 2 records from 2 of 7 plugins beside Download JSON, the end of the bundle shows errors as an empty list, and former.customer@example.com is typed twice under Erase subject data.](images/console-privacy-requests.png)

The page has three parts:

- **Export subject data** collects what the install holds about one
  person into one JSON bundle.
- **Erase subject data** erases that data, or anonymizes it where a row
  has to stay. A red notice says **This cannot be undone**.
- **Before a person exports their own data** sets what people must prove
  before they download their own data or erase their own account. It applies
  to every tenant.

The subject is an email address or a user ID. An export and an erasure
both cover the tenant you are signed in to.

| Control | What it does | Who can use it |
|---|---|---|
| **Subject (email or ID)**, under export | The person to export. | Super admin |
| **Export** | Collects the bundle. A count line such as **2 records from 2 of 7 plugins** appears, with the bundle below it. | Super admin |
| **Download JSON** | Saves the bundle as `dsar-export-<subject>.json`. | Super admin |
| **Subject (email or ID)**, under erase | The person to erase. | Super admin |
| **Type the subject again to confirm** | Must match the subject exactly. Until it does, **Erase permanently** stays off and the field says **Type the subject exactly as above.** | Super admin |
| **Erase permanently** | Erases the person's data at once. Both fields clear when it finishes. | Super admin |
| **Required checks** | **Their password**, **A code from their authenticator app** and **A code sent to their email address**. Each ticked check is required. With none ticked, being signed in is enough. | Super admin |
| **Save**, under **Required checks** | Saves the checks for every tenant. The page says **Export requirements saved. They apply to the next export on every tenant.** | Super admin |

When an export missed a part, **This export is incomplete** appears above
the bundle. Export again before you send the file.

An erasure ends with one of four notices:

| Notice | What it means |
|---|---|
| **Erasure complete** | Every part erased the person. It names the rows erased, such as **Erased 0 rows for** the subject. |
| **Erasure held** | A legal hold covers the person, so nothing was erased. It lists each hold. |
| **Erasure kept some records** | Some records stay, because they share the address with another account in this tenant. Running it again erases nothing more. |
| **Erasure incomplete** | A part failed, so some data is still stored. It lists each failure. Fix the cause, then erase again. |

**Erasure complete** clears itself. The other three stay until you close
them.

To run a request, see
[Export a person's data](../features/answer-privacy-requests.md#export-a-persons-data),
[Erase a person's data](../features/answer-privacy-requests.md#erase-a-persons-data)
and [Require proof first](../features/answer-privacy-requests.md#require-proof-first).
[Read the result](../features/answer-privacy-requests.md#read-the-result)
explains each notice in detail.

## Privacy

**Settings** > **Privacy**. An admin or a super admin can open it.

![The Privacy page with Decide for each submission chosen, every section under What a person may include checked, and Chosen roles picked with editor checked under Roles that may export.](images/console-privacy-settings.png)

Every setting here belongs to the tenant you are signed in to. A session
that names no tenant sees one notice and no settings.

The page has two parts:

- **Form submissions on erasure** chooses what an erasure does to a form
  submission that holds the person's address.
- **Exporting their own data** chooses what people may put in their own
  export, and which roles may export. The same roles may erase their own
  account.

Each card saves on its own **Save**.

| Control | What it does | Who can use it |
|---|---|---|
| **When a person's data is erased, their form submissions are** | **Decide for each submission** (the default), **Always clear the person's values** or **Always delete the submission**. | Admin, super admin |
| **Save**, under form submissions | Saves the choice. The page says **Saved. The next erasure in this tenant follows this choice.** | Admin, super admin |
| **What a person may include** | One checkbox for each section an export can hold, such as **Account**, **Flow runs** or **Form submissions and comments**. With none checked, no one in the tenant can export. | Admin, super admin |
| **Save**, under sections | Saves the sections. The page says **Saved. The next export offers these.** | Admin, super admin |
| **Who may export their own data** | **Every role** or **Chosen roles**. An admin can always export. | Admin, super admin |
| **Roles that may export** | Appears with **Chosen roles**. Check each role that may export. | Admin, super admin |
| **Save**, under roles | Saves the choice. The page says **Saved. The next export follows this choice.** With no role checked, only an admin can export. | Admin, super admin |

The sections follow what runs on the install. A section you left out that
stops running stays left out when it runs again, and the card names it.

To change these settings, see
[Choose what an erasure does to form submissions](../features/answer-privacy-requests.md#choose-what-an-erasure-does-to-form-submissions),
[Choose the sections](../features/answer-privacy-requests.md#choose-the-sections)
and [Choose who may export](../features/answer-privacy-requests.md#choose-who-may-export).

## PII masking

**Settings** > **PII masking**. It needs the `pii-mask` feature. The page
has two tabs, **Rules** and **Unmasked reads**.

### Rules

The **Rules** tab shows three counts:

- **Rules applied** counts the presets you have not replaced, plus your
  own rules that are on.
- **Your own rules** counts your rules that are on, out of the most you
  may turn on, such as **0 of 50**.
- **Mask styles** counts the styles a field can ask for, listed under the
  presets.

**Your own rules** lists the tenant's rules with their order, pattern,
replacement and state, **Masking** or **Off**. **Presets, in the order
they run** lists the built-in rules, which you cannot edit. A preset you
replaced is dimmed and marked **replaced by yours**.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reloads the page. | Admin, super admin |
| **New rule** | Opens the **New rule** drawer. | Admin, super admin |
| **Rules**, **Unmasked reads** | Switches between the two tabs. | Admin, super admin |
| Edit button on a rule | Opens the rule in the drawer. | Admin, super admin |
| Duplicate button on a rule | Opens a copy named with **(copy)**, with **Masking** off. | Admin, super admin |
| Delete button on a rule | Asks **Delete rule** with its name, then deletes it. Values it masked appear unmasked from the next request. | Admin, super admin |

### The rule drawer

The drawer is **New rule** for a new rule, or **Edit** and the rule's
name.

| Control | What it does |
|---|---|
| **Name** | How a value the rule masks is labeled in the access log. A preset's name replaces that preset. |
| **Description** | What the rule matches, for the next reader. |
| **Pattern** | The pattern to find, in RE2 syntax. It has no backreferences and no lookahead. |
| **Replaced with** | The text that takes the match's place. It starts as `[redacted]`. |
| **Priority** | Lower runs first. The presets run from 5 to 50. Left blank, it is 100. A new rule needs 1 or more, so set 0 by editing it later. |
| **Masking** | Turns the rule on. A new rule starts off. |
| **Sample**, under **Try it** | Text to test the pattern on. Nothing here is stored. |
| **Run it** | Tests the pattern on the sample. It shows the match count and **What a reader would get**. |
| **Cancel** | Closes the drawer without saving. |
| **Create** or **Save** | Saves the rule. The page says **Rule saved. It applies from the next request.** |

A pattern that matches nothing in the sample shows **The pattern matched
nothing in this sample, so it would mask nothing.** The rule still saves,
so check this before you turn it on.

To write and test a rule, see [Try it](../features/pii-masking.md#try-it)
and [Add your own rules](../features/pii-masking.md#add-your-own-rules).

### Unmasked reads

The **Unmasked reads** tab lists each time someone allowed to see a
masked field read it unmasked. Each row shows when (**Read**), the
**Kind** of data, the **Record** and the reader's **Role**. A count sits
above the list, and the kinds read most on the page appear as badges.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reloads the list. | Admin, super admin |
| **Search unmasked reads** | Filters by kind, record or role across the whole log. The search goes in the address. | Admin, super admin |
| **Clear search** | Appears when a search matches nothing, and shows every read again. | Admin, super admin |
| Pages | Steps through the reads, 50 to a page. | Admin, super admin |

See [Read the access log](../features/pii-masking.md#read-the-access-log)
for what each column holds.

## Data residency

**Settings** > **Data residency**. It needs the `data-residency` feature,
and only a super admin sees its contents.

![The Data residency page with the New region drawer open. Runs on holds aws, Accepting new tenants is on and Default for new tenants is off.](images/console-privacy-region.png)

**Where tenants are** is the residency report. It shows four counts:

- **Regions** counts your regions.
- **Tenants** counts the tenants that have a region.
- **Replicated** counts the tenants with a replica.
- **Not placed** counts the tenants with no region. Above 0, a red notice
  says how many.

Below the counts, one table lists the tenants in each region. A second
lists each tenant with its region, its replica and when it was assigned.
The line **Generated** gives the time of the report.

**Regions** lists each region with its slug, where it runs (**Runs on**)
and its state: **Accepting tenants**, **Default for new tenants** or
**Closed to new tenants**. The list shows the first 100 regions.

| Control | What it does | Who can use it |
|---|---|---|
| **New region** | Opens the **New region** drawer. | Super admin |
| Edit button on a region | Opens the region in the drawer. | Super admin |
| Delete button on a region | Asks **Delete region** with its name, then deletes it. A region that still holds a tenant is not deleted, and the page shows **failed to delete region**. | Super admin |

### The region drawer

| Control | What it does |
|---|---|
| **Slug** | Lowercase letters, digits and hyphens, starting with a letter, such as `eu-west-1`. You cannot change it after you create the region. |
| **Name** | The name the report shows. |
| **Runs on** | Where the region runs, such as `aws`, `gcp`, `azure` or `on-prem`. It starts as `aws`. |
| **Latitude**, **Longitude** | Optional. A client asking for its nearest region is sent here by these. Once saved, they can be changed but not removed. |
| **Accepting new tenants** | On by default. Off closes the region to new tenants, and the tenants already in it stay. |
| **Default for new tenants** | Makes this the default region. Saving it takes the mark off any other region. A region that is not accepting new tenants cannot be the default. |
| **Cancel** | Closes the drawer without saving. |
| **Create** or **Save** | Saves the region. |

The console cannot place a tenant in a region, record a replica or plan a
move on this release. Do those with the API, as
[Try it](../features/data-residency.md#try-it) and
[Record replicas and planned moves](../features/data-residency.md#record-replicas-and-planned-moves)
show. [Edit or delete a region](../features/data-residency.md#edit-or-delete-a-region)
walks the drawer, and
[What the default region does](../features/data-residency.md#what-the-default-region-does)
explains the default.
