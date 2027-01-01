---
title: Audit log screens
description: Every control on the console's Audit log tabs, Entries, Retention and holds, and Streaming, what each one does and who can use it.
sidebar:
  order: 28
covers:
  console: ["/admin/audit-log", "/admin/audit-log/retention", "/admin/audit-log/sinks"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Requires** a license with the `audit` feature. Creating or changing a streaming destination also needs `audit-pro`, which a license with `audit` does not include. See [pricing](https://lyeve.com/pricing/).

The audit log records who did what on your instance, and when. These screens
let you search it, export it, prune it, set how long entries are kept, and
send each new entry to a security tool.

**Audit log** sits under **Insight** in the menu. It has three tabs:
**Entries**, **Retention and holds** and **Streaming**. The open tab shows a
count beside its name. An admin and a super admin see the menu item. Any other role
that opens the address is told that only admins and super admins can open it.

| | Super admin | Admin |
|---|---|---|
| Read the entries, filter them, **Export JSON** | Yes | Yes, their own tenant only |
| **Export all** and **Prune** | Yes | Not shown |
| Read the policies and holds | Yes | Yes |
| Create or delete a policy, raise or release a hold, **Enforce now** | Yes | No |
| Create or change a destination | Yes, with `audit-pro` | Yes, with `audit-pro` |
| Send a test, delete a destination | Yes | Yes |

An admin also sees IP addresses and text values masked. To learn what
an entry holds, see [Audit log](../features/audit-log.md#how-it-works).

## Entries

**Insight** > **Audit log**. An admin and a super admin can open it.

![The Entries tab with the Delete older audit entries? dialog open. Delete entries older than reads Dec 1, 2026, and the dialog offers Cancel and Delete.](images/console-audit-log-prune.png)

The page title shows the count of entries that match the filters, such as
**12,578 entries**. **Entries** lists them newest first, 50 to a page. Each
row shows the **Time** in UTC, the **Action**, the **Resource** as its type
and id, the **User** id and the **IP** address.

A line under the filters says what an export holds: **Exports include the
entries that match the dates, action and resource type, up to 100,000.** A
search for an id adds **Searching by id does not filter the export.**

| Control | What it does | Who can use it |
|---|---|---|
| **Entries**, **Retention and holds**, **Streaming** | Switch between the three tabs. | Admin, super admin |
| Search box | Placeholder **Action, resource type or user id**. The list updates as you type. See the search rules below. | Admin, super admin |
| **All actions** | Picks one action, such as `schema.delete`. It lists the actions on the current page. You can type to find one. | Admin, super admin |
| **From** | Keeps entries from that day, in UTC. | Admin, super admin |
| **To** | Keeps entries through the end of that day, in UTC. A **To** before **From** is swapped. | Admin, super admin |
| **Export JSON** | Downloads the matching entries of your tenant as one JSON file, such as `audit-export-20261221-202010.json`. | Admin, super admin |
| **Export all** | Downloads the matching entries of every tenant, such as `audit-export-all-20261221-202010.json`. | Super admin |
| **Prune** | Opens the **Delete older audit entries?** dialog. | Super admin |
| **Clear filters** | Shown when no entry matches. It removes the search, the action and the dates. | Admin, super admin |
| **Go to the first page** | Shown when a page reads empty while the log is not. It opens page one. | Admin, super admin |
| Pager | Moves between pages, such as **Entries 1 to 50 of 12,578**. | Admin, super admin |

The search box matches whole values only. It picks what to match by the
shape of what you type:

- A user id, such as `447c1aec-...` (shortened), matches the user who acted.
  When no entry has that user, it matches the resource id instead.
- A name with a dot, such as `auth.login`, matches the action.
- Anything else, such as `schema`, matches the resource type.

A resource id that is not a UUID, such as a content type's name, matches
nothing. With an action chosen under **All actions**, a different dotted name
in the box finds nothing, because no entry has two actions. The page then
reads **No audit entries match**.

The filters stay in the address bar, so you can share a filtered view as a
link. An export file masks IP addresses, such as `***.***.***.1`. To filter
by tenant or by resource id in a file, see [Search the
log](../features/audit-log.md#search-the-log) and [Export the
log](../features/audit-log.md#export-the-log).

### Delete older audit entries? dialog

| Control | What it does | Who can use it |
|---|---|---|
| **Delete entries older than** | The cutoff. Pick a day up to today. **Delete** stays off until you pick one. | Super admin |
| **Delete** | Deletes your tenant's entries from before that day. Pruned entries cannot be recovered or exported. | Super admin |
| **Cancel** | Closes the dialog without deleting. | Super admin |

When entries were deleted, the page says so with the count, such as
**Pruned 12 audit log entries.** A prune that deletes nothing shows no
message. Every prune adds an `audit.prune.started` entry before it deletes,
and an `audit.prune` entry with the cutoff and the count when it ends. A prune
skips entries a legal hold covers. See [Prune old
entries](../features/audit-log.md#prune-old-entries).

## Retention and holds

**Insight** > **Audit log** > **Retention and holds**. An admin and a super
admin can open it. Only a super admin can change it. An admin sees the note
**Only a super admin can change a retention policy, raise or release a hold,
or enforce retention.**

![The New retention policy drawer filled in: Event type auth.login, Resource type user, Keep for, in days 180, Archive before deleting on, Archive to default and Path prefix audit-archive/.](images/console-audit-log-policy.png)

The tab has two tables.

**Policies** says how long entries are kept. Each row shows:

- **Covers**, such as **auth.login on user**. A policy with no event type
  reads **Every event**. A policy with neither an event type nor a resource
  type also shows a **Catch-all** badge.
- **Kept for**, such as **6 months**, **1 year** or **Delete at the next
  run**.
- **Then**, which reads **Archived to default** or **Deleted outright**.

With no policy, the table reads **No retention policies yet** and entries are
kept forever.

**Legal holds** lists the holds in force. A hold keeps the entries it matches
past every policy. Each row shows the hold's name and why it was raised,
what it **Protects**, such as **on user**, and when it was **Raised** and by
whom. A hold with no filter shows an **Everything** badge. While such a hold
stands, a note says no policy deletes anything.

| Control | What it does | Who can use it |
|---|---|---|
| **Enforce now** | Asks **Enforce retention now?** and says it cannot be undone. **Delete them** runs every policy at once. The page then reports the run, such as **Retention enforced across 1 policy. 0 entries were deleted.** | Super admin |
| **New policy** | Opens the **New retention policy** drawer. An empty table shows a second **New policy** button. | Super admin |
| **Duplicate the policy covering** a scope | The copy icon on a row. Opens **New retention policy** with that policy's days and archive settings. **Event type** and **Resource type** start empty. | Super admin |
| **Delete the policy covering** a scope | The trash can on a row. Asks **Delete the policy covering auth.login on user?** **Delete** removes it and says **Policy deleted**. | Super admin |
| **New hold** | Opens the **New legal hold** drawer. It sits below the holds, or in the empty table. | Super admin |
| **Release** a hold | The open padlock on a row. Asks **Release Audit screens hold?** **Release** ends the hold and says **Released Audit screens hold**. | Super admin |

If archiving fails during a run, a warning names the policies whose entries
were kept. Check the storage, then enforce again. A policy has no edit. To
change one, duplicate it, set the scope, then delete the old one.

### New retention policy drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Event type** | The action the policy covers, such as `auth.login`. Leave it empty to cover every event. Each policy runs on its own, so the shortest one that matches an entry decides when it goes. | Super admin |
| **Resource type** | The resource type it covers, such as `user`. Leave it empty for every resource. | Super admin |
| **Keep for, in days** | How long entries are kept. It starts at 365. `0` deletes matching entries at the next run. Anything but a whole number of 0 or more is refused with **Enter a whole number of days, 0 or more.** | Super admin |
| **Archive before deleting** | When on, entries are written to storage before they are deleted. When off, they are deleted with no archive. | Super admin |
| **Archive to** | The storage backend, such as `default`. With archiving on and this empty, the drawer says **Enter a storage backend to archive to, or turn archiving off.** | Super admin |
| **Path prefix** | Where archived files go in that storage, such as `audit-archive/`. | Super admin |
| **Create** | Saves the policy, closes the drawer and says **Policy created**. | Super admin |
| **Cancel** | Closes the drawer without saving. | Super admin |

### New legal hold drawer

A warning at the top says a hold overrides every policy, and that leaving
every filter empty holds the whole log.

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Names the hold, such as `Audit screens hold`. Required. | Super admin |
| **Why it was raised** | The reason, for whoever later decides to release it. It shows under the name in the table. | Super admin |
| **Action** | Protects entries with this action. | Super admin |
| **Resource type** | Protects entries of this resource type, such as `user`. | Super admin |
| **Resource id** | Protects entries about one record or one person. | Super admin |
| **Tenant** | Protects one tenant's entries. Enter the tenant's slug. | Super admin |
| **Create** | Raises the hold and says **Hold Audit screens hold created**. | Super admin |
| **Cancel** | Closes the drawer without saving. | Super admin |

To walk these tasks, see [Retention policies and legal
holds](../features/audit-log.md#retention-policies-and-legal-holds).

## Streaming

**Insight** > **Audit log** > **Streaming**. An admin and a super admin can
open it.

![The Streaming tab with two destinations. Audit screens Splunk has a Splunk HEC badge beside a red badge reading 1 entry waiting, 24s behind. Below its URL it reads Last delivered: never, 1 failed attempt in a row, and the error receiver answered HTTP 405. Its test result reads The test entry was not delivered: receiver answered HTTP 405. The second card, security-team, is an HTTPS endpoint marked Paused.](images/console-audit-log-streaming.png)

Each destination is a card. A card shows:

- the name and the kind: **HTTPS endpoint**, **Splunk HEC** or **Datadog
  logs**
- how far behind it is: **Up to date**, a count such as **11 entries
  waiting, 2 min behind**, or **Paused** when it is turned off
- the URL
- **Last delivered**, the time of the last batch the receiver accepted, or
  **never**
- after a failure, a count such as **3 failed attempts in a row** and the
  time of the **Next try**
- below that, what the receiver last answered, such as **receiver answered
  HTTP 405**

The badge is green when the destination is up to date, amber when entries
are waiting and red after a failure. With no destination, the tab reads
**No destinations yet**.

| Control | What it does | Who can use it |
|---|---|---|
| **New destination** | Opens the **New destination** drawer. An empty tab shows a second button. | Admin, super admin. Saving needs `audit-pro`. |
| **Send a test** | Sends one test entry now. The card then says **The test entry was delivered.** or **The test entry was not delivered:** and the reason. | Admin, super admin |
| **Edit** a destination | The pencil on a card. Opens the destination in the same drawer, titled **Edit** and its name. | Admin, super admin. Saving needs `audit-pro`. |
| **Delete** a destination | The trash can on a card. Asks **Delete destination Audit screens HTTPS?** and says entries already sent stay where they are. **Delete** removes it and says **Destination deleted.** | Admin, super admin |

### New destination drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Names the destination, such as `Security team SIEM`. Required. | Admin, super admin |
| **Destination** | **HTTPS endpoint**, **Splunk HEC** or **Datadog logs**. It cannot change later. The **Edit** drawer shows it turned off. | Admin, super admin |
| **URL** | Where entries go. Required for every kind. For Splunk, the collector URL ending in `/services/collector/event`. For Datadog, the logs intake of your Datadog site. | Admin, super admin |
| **Signing secret** | HTTPS only. Leave it empty and one is generated. | Admin, super admin |
| **HEC token** | Splunk only. Required. Without it, the drawer says **Check the highlighted fields.** | Admin, super admin |
| **API key** | Datadog only. Required. | Admin, super admin |
| **Index** | Splunk only. Leave it empty for the collector's default index. | Admin, super admin |
| **Service** | Datadog only. The service tag on each entry. | Admin, super admin |
| **Tags** | Datadog only. A comma-separated list, such as `env:prod,team:security`. | Admin, super admin |
| **Enabled** | On by default. Turn it off to pause the destination and keep it. | Admin, super admin |
| **Send the existing log too** | New destination only. When on, every existing entry is sent as well as new ones. When off, only new entries are sent. | Admin, super admin |
| **Create** or **Save** | Saves the destination. **Create** says, for example, **Audit screens Splunk created. It now receives the audit log.** **Save** says the name and **saved.** Both stay off until **Name** and **URL** hold a value. | Admin, super admin, with `audit-pro` |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |

In the **Edit** drawer, the secret field starts empty. Leave it empty to
keep the stored secret, or enter a new one to replace it.

### Signing secret dialog

Creating an HTTPS destination with no **Signing secret** opens **Signing
secret**. It shows the generated secret once.

| Control | What it does | Who can use it |
|---|---|---|
| **Signing secret** | The new secret, hidden as dots. You can reveal it or copy it. Copy it to your receiver now. | Admin, super admin |
| **Close** | Closes the dialog. The secret is not shown again. | Admin, super admin |

To walk these tasks, see [Create a
stream](../features/audit-log-streaming.md#create-a-stream) and [Verify an
HTTPS delivery](../features/audit-log-streaming.md#verify-an-https-delivery).
An [admin token](../how-to/admin-tokens.md) cannot read or change a
destination. Only a signed-in session can.

## What only the API can do

No screen does these on console 0.35.0. Each is walked on the Audit log
page:

- Check that no entry was changed or removed, as a super admin: [Verify the
  chain](../features/audit-log.md#verify-the-chain).
- Re-sign the chain after you change its key, as a super admin: [Verify the
  chain](../features/audit-log.md#verify-the-chain).
- Send an export to an S3 bucket instead of a download: [Send an export to
  S3](../features/audit-log.md#send-an-export-to-s3).
- Export what a legal hold preserves, with full values, as a super admin:
  [Retention policies and legal
  holds](../features/audit-log.md#retention-policies-and-legal-holds).
- Change a policy in place, or set a hold's dates or actor: the routes are
  listed in [Retention policies and legal
  holds](../features/audit-log.md#retention-policies-and-legal-holds).
