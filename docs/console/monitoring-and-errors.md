---
title: Synthetic monitoring and Errors screens
description: Every control on the console's Synthetic monitoring, Errors and Spike alerts screens, what each one does and who can use it.
sidebar:
  order: 25
covers:
  console: ["/admin/observability/synthetic", "/admin/observability/errors", "/admin/observability/errors/alerts"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with three probes per tenant, a shortest probe interval of 300 seconds, and alerts by email. More probes and shorter intervals need a license with the `synthetic-monitoring-pro` feature. Slack, Discord, PagerDuty and webhook alerts, a tenant's own spike threshold and error events older than 30 days need `alerts-pro`. See [pricing](https://lyeve.com/pricing/).

These screens watch your instance from two sides. **Synthetic monitoring**
runs checks against it on a schedule. **Errors** groups the failures your
services report, so you can triage them. **Spike alerts** says who hears
about a sudden rise in errors.

All three sit under **Insight** > **Observability** in the menu. An admin
and a super admin see them. Each screen covers the tenant you are signed in
to.

| | Free | With `synthetic-monitoring-pro` | With `alerts-pro` |
|---|---|---|---|
| Probes per tenant | 3 | Unlimited | |
| Shortest interval | 300 seconds | 15 seconds | |
| Alert channels | Email | | Email, Slack, Discord, HTTPS webhook, PagerDuty |
| Spike threshold | The default | | The default or your own |
| Error events you can read | The last 30 days | | Every event kept |

To learn how each feature works, see [Synthetic
monitoring](../features/synthetic-monitoring.md), [Error
tracking](../features/error-tracking.md) and [Alerts](../features/alerts.md).

## Synthetic monitoring

**Insight** > **Observability** > **Synthetic monitoring**. An admin and a
super admin can open it and use every control.

The screen opens with three counts: **Probes**, **Failing** and **Paused**.
While a search or a filter is on, **Probes** counts the probes that match.

**Unacknowledged alerts** shows only while a probe has an open alert. Each
card names the probe, a badge such as **3 in a row**, the message, the last
error and the time of the last failure. For example, a probe that checks an
address nobody answers reads **Lighthouse status has failed 3 consecutive
times**.

**Probes** lists each probe with four columns:

- **Probe** shows the name, the type and the address it checks.
- **State** reads **Passing**, **Failing**, **Paused** or **Never run**.
  Below it, **Alerts after 3** gives the failures in a row that raise an
  alert.
- **Runs** gives the interval, such as **Every 1 hour**.
- **Last run** gives the time of the last run in UTC, or **Never**.

An empty list shows **No probes yet** with a **New probe** button.

| Control | What it does | Who can use it |
|---|---|---|
| **New probe** | Opens the [New probe](#new-probe-and-edit-drawer) drawer. | Admin, super admin |
| **Acknowledge** | Marks the alert on its card as seen, and the card goes away. If the probe keeps failing, its next failed run raises a new alert. | Admin, super admin |
| **Search probes** | Keeps the probes whose name or address holds the text. The placeholder reads **Name or target**. | Admin, super admin |
| **All**, **Failing**, **Paused** | Keeps the probes in one state. | Admin, super admin |
| **Clear filters** | Shown when nothing matches. Removes the search and the filter. | Admin, super admin |
| **Run** a probe **now** | The play button. Runs the probe at once and reports the result, such as **Lighthouse status failed**. A run still going reads **Lighthouse status is already running**. | Admin, super admin |
| **Notice channels for** a probe | The bell button. Opens the [Notice channels](#notice-channels-drawer) drawer. | Admin, super admin |
| **Edit** a probe | The pencil. Opens the probe in the **Edit** drawer. | Admin, super admin |
| **Delete** a probe | The trash can. Asks **Delete Lighthouse status?** and warns that its results and alert history go with it. | Admin, super admin |
| Pager | Moves through the probes, 25 to a page, such as **Probes 1 to 1 of 1**. | Admin, super admin |

A probe's results and trends have no screen. Read them with the API, as
[Read results, trends and
alerts](../features/synthetic-monitoring.md#read-results-trends-and-alerts)
shows.

### New probe and Edit drawer

**New probe** opens an empty drawer. A probe's pencil opens the same drawer,
titled **Edit** and the probe's name.

![The New probe drawer with API canary chosen under What it checks, showing Endpoint base, Resource path, Field holding the new id and Auth token above the interval and timeout fields.](images/console-monitoring-and-errors-new-probe.png)

**What it checks** picks one of four types. Each type shows its own fields:

| Type | What it does | Its fields |
|---|---|---|
| **Health check** | Fetches a URL and checks the status code. | **URL**, **Expected status** (200 by default) |
| **API canary** | Creates, reads, updates and deletes a record, then checks it is gone. | **Endpoint base**, **Resource path**, **Field holding the new id** (`id` by default), **Auth token** |
| **Sign-in flow** | Signs in with stored credentials and checks the answer. | **Sign-in URL**, **Username**, **Password**, **Expected redirect** |
| **Webhook delivery** | Sends a webhook and checks that the receiver accepts it. | **Webhook URL** |

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The probe's name, shown in the list and in every alert. Required. | Admin, super admin |
| **What it checks** | Picks the type and the fields above. | Admin, super admin |
| **URL**, **Endpoint base**, **Sign-in URL**, **Webhook URL** | The address the type checks. Required for its type. | Admin, super admin |
| **Expected status** | The status a health check must get. Any other status is a failure. | Admin, super admin |
| **Resource path** | The path the API canary creates its record under. | Admin, super admin |
| **Field holding the new id** | The field of the create answer that holds the new record's id. | Admin, super admin |
| **Auth token** | Sent as a bearer token on each request of the canary. Leave it empty to send none. | Admin, super admin |
| **Username**, **Password** | The account the sign-in flow signs in with. | Admin, super admin |
| **Expected redirect** | Where a successful sign-in should land. | Admin, super admin |
| **Interval, in seconds** | How often the probe runs. The hint gives your floor, such as **At least 15** with `synthetic-monitoring-pro`. Free installs start at 300. | Admin, super admin |
| **Timeout, in seconds** | How long one run may take before it fails. 10 by default. A timeout as long as the interval is refused with **Enter a timeout shorter than the interval.** | Admin, super admin |
| **Failures before an alert** | Failed runs in a row that raise an alert. 3 by default. | Admin, super admin |
| **Run on the schedule** | Off pauses the probe, so its state reads **Paused**. | Admin, super admin |
| **Create** or **Save** | Saves the probe and closes the drawer. The page says **Probe Lighthouse status created.** or **saved.** | Admin, super admin |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |

A stored token or password is never shown. Saving an API canary or a sign-in
flow asks for it again, because a save replaces it. An interval below 15
seconds is refused with **interval_seconds must be at least 15**. Without
`synthetic-monitoring-pro`, an interval below 300 seconds is refused as a
paid feature. Every setting is in [Set up a
probe](../features/synthetic-monitoring.md#set-up-a-probe).

### Notice channels drawer

The bell on a probe's row opens **Notice channels for** and the probe's
name. Each channel hears when the probe raises an alert, and again when its
next run passes.

![The Notice channels drawer for Lighthouse status, with ops@example.com in Email above the empty Slack, Discord, HTTPS webhook and PagerDuty fields, and Cancel and Save at the bottom.](images/console-monitoring-and-errors-channels.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Email** | Addresses that get the notices, one per line or comma. | Admin, super admin |
| **Slack webhook URL** | A Slack incoming webhook. | Admin, super admin, with `alerts-pro` |
| **Discord webhook URL** | A Discord webhook. | Admin, super admin, with `alerts-pro` |
| **HTTPS webhook URL** | Receives each notice as signed JSON. A new URL gets a new signing secret. | Admin, super admin, with `alerts-pro` |
| **PagerDuty routing key** | The 32-character integration key of an Events API v2 integration. | Admin, super admin, with `alerts-pro` |
| **Save** | Saves the channels and closes the drawer. | Admin, super admin |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |

A stored URL or key shows masked, such as `https://example.com/...ouse`.
Leave it as it is to keep it, replace it to change it, or clear it to remove
the channel. A stored webhook shows a **Signed** badge. Without
`alerts-pro`, the paid fields you have not set are switched off. A channel
you set before keeps sending, and you can still clear it.

Saving a new **HTTPS webhook URL** opens [Webhook signing
secret](#webhook-signing-secret-dialog). To walk the task, see [Get told when
a probe goes
down](../features/synthetic-monitoring.md#get-told-when-a-probe-goes-down).

## Errors

**Insight** > **Observability** > **Errors**. An admin and a super admin can
open it and use every control.

The screen opens with three counts:

- **Unacknowledged failures** counts the failures nobody acknowledged.
- **New in the last day** counts the failures first seen in the last 24
  hours.
- **Distinct failures tracked** counts every failure.

Each row of **Failures** is a group of errors from one place in your code,
not a single occurrence. A row shows:

- the error code's title, such as **Tide table went stale**, or
  **Unclassified failure**
- a **Still happening** badge while it happened in the last 15 minutes and
  is open, and an **Acknowledged** badge once someone acknowledged it
- the message, the source file and line, and **Assigned to** with the
  assignee
- **Status**: **Open**, **Resolved** or **Ignored**
- **Severity**, from the error code, and **Seen**, the number of times it
  happened
- **Last**, the time it last happened, in UTC

The list puts unacknowledged failures first, then the ones still happening,
then the most recent. A resolved failure opens again when it happens again.
An ignored failure stays ignored.

**Recent events** lists the 20 newest events with **When**, **Endpoint**,
**Status** and **Message**. Without `alerts-pro`, it covers the last 30
days, and a notice counts the older events kept.

| Control | What it does | Who can use it |
|---|---|---|
| **Spike alerts** | Opens the [Spike alerts](#spike-alerts) screen. | Admin, super admin |
| **All**, **Open**, **Resolved**, **Ignored** | Keeps the failures in one status. | Admin, super admin |
| **Clear filters** | Shown when no failure has that status. Shows every status. | Admin, super admin |
| **Acknowledge this failure** | Marks it seen. Shown until someone does. The page says **Acknowledged**. | Admin, super admin |
| **Resolve this failure** | Marks it resolved. Shown on an open row. | Admin, super admin |
| **Ignore this failure** | Marks it ignored. Shown on an open row. | Admin, super admin |
| **Reopen this failure** | Marks it open again. Shown on a resolved or ignored row. | Admin, super admin |
| **Assign this failure** | Opens the [Assign this failure](#assign-this-failure-dialog) dialog. | Admin, super admin |
| Pager | Moves through the failures, 50 to a page, such as **Alerts 1 to 2 of 2**. | Admin, super admin |

Acknowledging does not close a failure. Later events still raise its count,
and it stays acknowledged. Resolve it when you want to hear if it comes back.

Registering error codes and sending events are done with the API. So are the
counts by code, endpoint or severity, the most frequent codes and the trend
over time. See [Send an event](../features/error-tracking.md#send-an-event)
and [Read errors back](../features/error-tracking.md#read-errors-back).

### Assign this failure dialog

**Assign this failure** on a row opens a dialog with one field.

![The Assign this failure dialog over the Failures list, with Dana Reyes typed in Assignee above Cancel and Save.](images/console-monitoring-and-errors-assign.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Assignee** | Who owns the failure: a name, an email or a user id, up to 255 characters. Leave it empty to clear the assignee. | Admin, super admin |
| **Save** | Saves the assignee. The page says **Assigned to Dana Reyes**, or **Assignee cleared**. | Admin, super admin |
| **Cancel** | Closes the dialog without saving. | Admin, super admin |

To walk triage, see [Triage alerts](../features/error-tracking.md#triage-alerts).

## Spike alerts

**Insight** > **Observability** > **Errors**, then **Spike alerts**. An admin
and a super admin can open it and save it.

A spike is a sudden rise in your tenant's errors. A spike is always logged.
Each channel set here also hears about it, at most once every 15 minutes.

**Where alerts go** holds the same five channel fields as the [Notice
channels](#notice-channels-drawer) drawer.

**What counts as a spike** states the default rule. A window is a spike when
it has at least 10 errors and its z-score against earlier windows is above
2.5. With `alerts-pro`, **Threshold** offers **Default** and **Custom**, and
**Custom** shows two fields. Without it, the screen says the tenant uses the
default threshold. It also ends with a note that event lists show the last 30
days.

| Control | What it does | Who can use it |
|---|---|---|
| **Email** | Addresses that get spike alerts, one per line or comma. | Admin, super admin |
| **Slack webhook URL** | A Slack incoming webhook. | Admin, super admin, with `alerts-pro` |
| **Discord webhook URL** | A Discord webhook. | Admin, super admin, with `alerts-pro` |
| **HTTPS webhook URL** | Receives each alert as signed JSON. A new URL gets a new signing secret. | Admin, super admin, with `alerts-pro` |
| **PagerDuty routing key** | The 32-character integration key of an Events API v2 integration. | Admin, super admin, with `alerts-pro` |
| **Threshold**: **Default**, **Custom** | Uses the default rule, or your own. | Admin, super admin, with `alerts-pro` |
| **Minimum errors in a window** | Shown for **Custom**. A window with fewer errors is never a spike. | Admin, super admin, with `alerts-pro` |
| **Z-score** | Shown for **Custom**. How far above earlier windows a window must be, from 0.5 to 20. | Admin, super admin, with `alerts-pro` |
| **Save** | Saves the channels and the threshold. The page says **Spike alerts saved.** | Admin, super admin |

Choosing **Default** and saving removes your own threshold. A custom
threshold saved before a license lapse stays editable, so you can put it
back to the default. To walk the task, see [Alert on an error
spike](../features/alerts.md#alert-on-an-error-spike).

## Webhook signing secret dialog

Saving a new **HTTPS webhook URL** on a probe's notice channels or on
**Spike alerts** opens **Webhook signing secret**. It shows the new secret
once.

| Control | What it does | Who can use it |
|---|---|---|
| **Signing secret** | The new secret. Copy it to your receiver now. | Admin, super admin |
| **Close** | Closes the dialog. The secret is not shown again. | Admin, super admin |

An unchanged URL keeps its secret. To check a signature on your receiver,
see [Verify a webhook alert](../features/alerts.md#verify-a-webhook-alert).
