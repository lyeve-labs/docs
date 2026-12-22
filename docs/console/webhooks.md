---
title: Webhooks screens
description: Every control on the console's Webhooks and Incoming webhooks screens and their drawers, what each one does and who can use it.
sidebar:
  order: 17
covers:
  console: ["/admin/webhooks", "/admin/webhooks/incoming"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install, up to 25 outbound webhooks per tenant. Delivery options, retrying a delivery, replaying or dismissing a dead letter, and creating or changing incoming webhooks need a license with the `webhook-pro` feature. See [pricing](https://lyeve.com/pricing/).

The webhooks screens connect LyEve to other services. **Webhooks** sends a
signed request to a URL when an entry changes. **Incoming webhooks** turns a
payload that another service posts into a new entry. Both sit under
**Delivery** in the sidebar, and only an admin and a super admin see them.

| Screen | Super admin | Admin |
|---|---|---|
| **Webhooks** | Every control | Read, test, read the history, retry, and work the dead letters. A notice reads **You can view and test webhooks. Only a super admin can create, change or delete them.** |
| **Incoming webhooks** | Every control | Read only. A notice reads **You can view incoming webhooks. Only a super admin can create, change or delete them.** |

To learn what a webhook sends and walk one from start to finish, see
[Webhooks](../features/webhooks.md).

## Webhooks

**Delivery** > **Webhooks**. An admin or a super admin can open it.

The table lists each webhook with its **Name**, **URL**, **Events**,
**Content types** and **Status**. **Content types** reads **All** when the
webhook fires for every content type. **Status** is **Enabled** or
**Disabled**. Each row ends with icon buttons, and each one names itself when
you point at it.

| Control | What it does | Who can use it |
|---|---|---|
| **Dead letters** | Opens the [Dead letter queue](#dead-letter-queue). | Admin, super admin |
| **New webhook** | Opens the [New webhook](#new-webhook-and-edit-drawer) drawer. The empty list shows it too. | Super admin |
| **Search webhooks** | Filters by name, URL, event or content type as you type. | Admin, super admin |
| **All**, **Enabled**, **Disabled** | Filters the list by status. | Admin, super admin |
| **Clear filters** | Shown when no webhook matches. Clears the search and the status. | Admin, super admin |
| **Test webhook** | The flask. Sends a test delivery now and shows the answer under the row, such as **HTTP 405: webhook test failed**. | Admin, super admin |
| **Delivery history** | The clock. Opens the [Delivery history](#delivery-history) drawer. | Admin, super admin |
| **Rotate signing secret** | The key. Asks first, then gives the webhook a new secret. See [Rotate the signing secret](#rotate-the-signing-secret). | Super admin |
| **Edit** | The pencil. Opens the webhook in the drawer. | Super admin |
| **Duplicate** | Opens a copy in the **New webhook** drawer, named with **(copy)** at the end. The copy is switched off and has no secret. | Super admin |
| **Delete** | The trash can. Asks **Delete webhook** with the name, then deletes it. This cannot be undone. | Super admin |
| Pager | Moves through the webhooks, 50 to a page, such as **Webhooks 1 to 1 of 1**. | Admin, super admin |

A failed test is recorded in the history like any delivery. The engine also
retries it, so it can reach the dead letter queue.

### New webhook and Edit drawer

**New webhook**, or **Edit** on a row. The title reads **New webhook** or
**Edit** with the webhook's name.

![The New webhook drawer filled in for Beacon site rebuild, with URL, Signing secret, the after_create and after_update events, the post content type and Enabled on. Delivery options below hold a payload template, a JSONPath filter, the field filter _status=published, 3 retries and a 60 second delay.](images/console-webhooks-new.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The webhook's name. Required. | Super admin |
| **URL** | The address that receives each request. It starts with `http://` or `https://`. Required. | Super admin |
| **Signing secret** | Optional. Each request is signed with it using HMAC-SHA256. On **Edit**, leave it empty to keep the current secret. | Super admin |
| **Events** | `after_create`, `after_update` and `after_delete`. The webhook fires on the ones you tick. | Super admin |
| **Content types** | The content types that fire it. Leave it empty to fire on every content type. | Super admin |
| **Enabled** | On by default. A webhook that is off sends nothing. | Super admin |
| **Payload template** | A Go template for the request body. Leave it empty to send the standard event JSON. | `webhook-pro` |
| **JSONPath filter** | Sends only the events that match the expression, such as `$.data.status`. | `webhook-pro` |
| **Field filters** | One `field=value` per line. Only events whose entry matches are sent. | `webhook-pro` |
| **Retries** | How many times a failed delivery is tried again. Empty takes the default. | `webhook-pro` |
| **Retry delay (seconds)** | The wait before the first retry. Empty takes the default. | `webhook-pro` |
| **Create** / **Save** | Saves the webhook and closes the drawer. | Super admin |
| **Cancel** | Closes the drawer and saves nothing. | Super admin |

The five fields under **Delivery options** take the default when you leave
them empty. Without `webhook-pro`, a webhook that sets one of them is not
saved, and the drawer shows the refusal. The 26th webhook is refused the same
way. What the filters match is in
[Send only what matters](../features/webhooks.md#send-only-what-matters), and
the default retries are in [Retry policy](../features/webhooks.md#retry-policy).

### Delivery history

**Delivery history** on a row. The drawer is titled **Delivery history for**
the webhook's name.

![Delivery history for Beacon status relay with one row: a test event at 2026-12-21 17:21 UTC, content type *, status 405, 140ms, the result Failed and its retry button.](images/console-webhooks-history.png)

Each row is one attempt, newest first. The columns are **Time**, **Event**,
**Content type**, **Status**, **Duration** and **Result**. **Status** is the
receiver's HTTP code, or **No response**. **Result** reads **OK**, the error,
or **Failed**. The drawer shows the newest 50 attempts and says so when there
are more.

| Control | What it does | Who can use it |
|---|---|---|
| **Retry this delivery** | Shown on a failed row. Sends the delivery again now and shows the answer under the button, such as **HTTP 405: non-2xx response: 405**. The new attempt gets a row of its own. | `webhook-pro` |
| **Close** | Closes the drawer. | Admin, super admin |

A retry on a disabled webhook is refused. Without `webhook-pro`, the first
refused retry shows the reason at the top, and the retry buttons turn off.
More on the history is in
[Read the history](../features/webhooks.md#read-the-history).

### Dead letter queue

**Dead letters** at the top of the page.

![The Dead letter queue with Beacon status relay first: a test event, content type *, 1 attempt, no last error and pending. Older pending entries of Trip changes follow, and the table runs on past the drawer's right edge.](images/console-webhooks-dead-letters.png)

A delivery that fails on its last attempt lands here. The queue lists every
webhook's entries, newest first. The columns are **Webhook**,
**Event**, **Content type**, **Attempts**, **Last error**, **Status** and
**Dead at**. **Status** is **pending**, **replayed** or **dismissed**. The
table is wider than the drawer, so scroll it sideways to reach **Actions**.
A pending entry has three buttons there, in the order below. Point at one to
read its name. An entry that is replayed or dismissed has none.

| Control | What it does | Who can use it |
|---|---|---|
| **Replay** | Sends the delivery again. A `2xx` answer reads **Delivered**, with the code, and the entry is marked **replayed**. Any other answer, such as **The receiver returned HTTP 405. The entry is still pending.**, keeps it. | `webhook-pro` |
| **Dismiss** | Marks the entry handled without sending it. The row reads **Dismissed**. | `webhook-pro` |
| **Delete permanently** | Asks **Delete the dead letter from** the webhook's name, with the event and the time it died. **Delete** removes the entry, and it cannot be replayed. | Admin, super admin |
| Pager | Moves through the queue, 50 entries to a page. It reads the range, such as **Entries 1 to 50 of 85**. | Admin, super admin |
| **Close** | Closes the drawer. | Admin, super admin |

Without `webhook-pro`, the first refused replay or dismissal shows the reason
and **You can still delete entries.** **Replay** and **Dismiss** then turn off.
See [Replay or dismiss a dead letter](../features/webhooks.md#replay-or-dismiss-a-dead-letter).

### Rotate the signing secret

**Rotate signing secret** on a row. The console asks **Rotate the signing
secret for** the webhook's name, and warns that the current secret stops
working at once. **Rotate** goes ahead.

The **New signing secret for** dialog then shows the new secret once. Copy it
with the copy button beside **Signing secret**, and give it to the receiver.
**Close** ends the dialog, and the secret is not shown again. Every
delivery from then on is signed with the new secret. Rotating needs the
super admin role. The steps are in
[Rotate the secret](../features/webhooks.md#rotate-the-secret).

## Incoming webhooks

**Delivery** > **Incoming webhooks**. An admin or a super admin can open it.

Each endpoint is a card with its name and **Enabled** or **Disabled**. The
card shows **Content type:** with the content type it fills. It also shows
the address the other service posts to: `POST /api/v1/webhooks/in/` followed
by the endpoint's id. An endpoint with an IP allowlist lists its addresses
under that.

| Control | What it does | Who can use it |
|---|---|---|
| **New incoming webhook** | Opens the **New incoming webhook** drawer. The empty list shows it too. | Super admin with `webhook-pro` |
| **Search incoming webhooks** | Filters by name, content type or id as you type. | Admin, super admin |
| **All**, **Enabled**, **Disabled** | Filters the list by status. | Admin, super admin |
| **Clear filters** | Shown when no endpoint matches. Clears the search and the status. | Admin, super admin |
| **Edit** | The pencil. Opens the endpoint in the drawer. | Super admin with `webhook-pro` |
| **Delete** | The trash can. Asks **Delete incoming webhook** with the name, then deletes it. The other service can no longer post to it. | Super admin |
| Pager | Moves through the endpoints, 50 to a page. | Admin, super admin |

Without `webhook-pro`, a super admin sees **Your license does not include
creating or changing incoming webhooks. You can still delete them.** Then
**New incoming webhook** and **Edit** are turned off. An endpoint made
before the license lapsed keeps receiving.

### New incoming webhook and Edit drawer

**New incoming webhook**, or **Edit** on a card.

![The New incoming webhook drawer filled in for Beacon sensor feed, with the post content type, a signing secret, a field map from reading to title and details to body, the IP allowlist 203.0.113.0/24 and Enabled on.](images/console-webhooks-incoming-new.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The endpoint's name. Required. | Super admin with `webhook-pro` |
| **Target content type** | The content type each payload becomes an entry of. It starts on the first content type. Required. | Super admin with `webhook-pro` |
| **Signing secret** | The secret the sender signs with. Leave it empty to skip signature checks. On **Edit**, it reads **New signing secret**, and empty keeps the current one. | Super admin with `webhook-pro` |
| **Field map** | A JSON map from the payload's keys to the content type's fields, such as `{"reading": "title"}`. It needs at least one mapping. | Super admin with `webhook-pro` |
| **IP allowlist** | One IP address or CIDR range per line. Leave it empty to take requests from any address. | Super admin with `webhook-pro` |
| **Enabled** | On by default. An endpoint that is off refuses payloads. | Super admin with `webhook-pro` |
| **Create** / **Save** | Saves the endpoint and closes the drawer. | Super admin with `webhook-pro` |
| **Cancel** | Closes the drawer and saves nothing. | Super admin with `webhook-pro` |

A field map that is not valid JSON reads **Enter the field map as valid
JSON.** An empty map and an entry in **IP allowlist** that is not an address
are refused too. To send a payload and see the entry it makes, see
[Take in webhooks from other services](../features/webhooks.md#take-in-webhooks-from-other-services).
