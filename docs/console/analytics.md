---
title: API analytics and Analytics destinations screens
description: Every tile, table and control on the console's API analytics and Analytics destinations screens, what each one does and who can use it.
sidebar:
  order: 29
covers:
  console: ["/admin/analytics", "/admin/analytics-destinations"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **API analytics requires** a license with the `apianalytics` feature. **Analytics destinations are included free** on every install, with the Google Analytics 4, Mixpanel, Plausible and Segment types. The PostHog, Amplitude and Signed webhook types, retries and sending a delivery again need a license with the `analytics-pro` feature. See [pricing](https://lyeve.com/pricing/).

Two screens under **Insight** in the menu cover analytics:

- **API analytics** counts the requests your instance answered over the last
  24 hours. It is read only.
- **Analytics destinations** sends this tenant's tracked events to other
  services. It also lists the deliveries those services have not accepted yet.

An admin and a super admin see both entries. Other roles do not see the
**Insight** menu. API analytics refuses any other role with **Only an admin
or a super admin can open this page.**

| | Without the license feature | With it |
|---|---|---|
| **API analytics** | One notice in place of the page | Every tile and table |
| **Analytics destinations** | Every type is listed, but only the four free ones save. One attempt per event, and a notice in place of the replay and retry controls. | Every type, **Retries** and **Send this delivery again** |

To learn how the numbers are counted, see [API
analytics](../features/api-analytics.md). For destinations and deliveries,
see [Analytics](../features/analytics.md).

## API analytics

**Insight** > **API analytics**. An admin and a super admin can open it.

![API analytics for the last 24 hours. The tiles read 7,707 requests, 0.0% server errors within threshold, 0.2% client errors and latencies near 150 ms. Responses splits them into 7,690 2xx, 17 4xx and 0 5xx. Where the errors are names two paths, and Top endpoints starts with /api/admin/users.](images/console-analytics-api.png)

The page covers the Content API and the Admin API. Every figure but
**Anomalies** covers the 24 hours before you opened the page, counted back from that moment. Reload the page to move the window. The engine writes its
counts about once a minute, so the last minute may be missing.

A tenant admin sees their own tenant's requests. A super admin sees every
tenant's requests together. The page has no filter, no range picker and no
tenant breakdown. Read those with the API, as [Filter what you
read](../features/api-analytics.md#filter-what-you-read) shows.

### Tiles and Responses

The top row holds six tiles:

| Tile | What it shows |
|---|---|
| **Total requests** | Every request in the window, such as **69,418**. |
| **Server errors** | The share of requests that answered a 5xx status. Below it, **within threshold** under 0.1%, **elevated** from 0.1%, **critical** from 1%. |
| **Client errors** | The share that answered a 4xx status, with **caused by callers** below it. |
| **P50 latency**, **P95 latency**, **P99 latency** | How long requests took, as percentiles averaged over the window. A **P95 latency** of **61 ms** means about 95 of every 100 requests finished within 61 ms. |

**Responses** is one bar split into 2xx in green, 4xx in amber and 5xx in
red, with each count below it. Its heading line adds how many endpoints were
served and the slowest hour's P99, such as **704 endpoints served, max P99
2m 07s**.

### Where the errors are

This card shows when any of the twenty busiest paths answered errors. It
names up to three of them, ranked by how many error responses each one sent.
So `/api/admin/schemas` at 1.3% of 1,746 requests can rank above
`/api/admin/users` at 3.3% of 615. Each line gives the path, its request
count and its error rate.

### Top endpoints

The twenty busiest paths. The count beside the heading is the number of
rows listed, such as **20 tracked**, so it never passes 20. Paths are grouped before they are counted,
so `/api/v1/content/post/42` counts as `/api/v1/content/post/{id}`.

| Column | What it shows |
|---|---|
| **#** | The rank by request count. |
| **Endpoint** | The grouped path. |
| **Requests** | Requests to it in the window. |
| **Error rate** | The share that answered a 4xx or 5xx status. The badge is green under 1%, amber from 1% and red from 5%. |
| **P95** | The average of its hourly P95 latencies. |
| **Max P99** | Its slowest hourly P99 latency. |
| **Avg size** | The average size of the request body the client sent. |

### HTTP methods and Top user agents

**HTTP methods** draws one bar per method, such as **GET (53,971)**. Each bar
shows that method's share of all requests, such as **79%**.

**Top user agents** lists the ten busiest client families, such as
**Chrome**, **curl** and **other**. Each row gives **User agent**,
**Requests** and **Error rate**, with the same badge colors as **Top
endpoints**.

### Anomalies

**Anomalies** lists hours that stand out from the others. The line beside the
heading gives the settings, such as **window 24h, z threshold 2.5**. The list
reads the most recent hours with traffic, up to the window, and needs at
least four of them.

| Column | What it shows |
|---|---|
| **Hour** | The hour that stands out, in UTC. |
| **Metric** | `request_count`, `error_rate` or `latency_p95_ms`. |
| **Severity** | **low** from the threshold, **medium** from 1.5 times it, **high** from twice it. |
| **Actual** | The hour's value. |
| **Expected** | The average over the window. |
| **Z-score** | How far the hour is from the average, in standard deviations. |

With nothing flagged, the section reads **No anomalies detected**. To change
the window or the threshold, see [How an hour is
flagged](../features/api-analytics.md#how-an-hour-is-flagged).

When one section cannot be read, it says so in place, and the other sections
still show.

## Analytics destinations

**Insight** > **Analytics destinations**. An admin and a super admin can
open it and use every control.

![Analytics destinations with the Failed segment chosen. Destinations lists main-ga4, a Google Analytics 4 destination that is Off, and tally-hook, a Signed webhook that is On. Both make One attempt. Deliveries owed lists one Failed delivery to tally-hook with 1 attempt, the last error webhook: unexpected status 405 and the Send this delivery again button.](images/console-analytics-deliveries.png)

The screen has two sections.

**Destinations** lists the services this tenant's events go to. Each event
goes once to every destination that is on. Each row shows:

- **Name**, the name you gave it.
- **Type**, such as **Signed webhook**.
- **Status**, **On** or **Off**. A destination that is off is kept and
  receives nothing.
- **Retries**, such as **One attempt** or **5 attempts, first retry after
  30s**.

**Deliveries owed** lists the events a destination refused, the 50 newest
first. A **Retrying** delivery is tried again on its destination's retry
policy. A **Failed** delivery has used every attempt. It stays until you send
it again, or until 30 days after its last attempt. Each row shows:

- **Event**, the first characters of the event's ID.
- **Destination**, the destination's name.
- **Status**, **Retrying** or **Failed**.
- **Attempts**, how many sends were tried, a replay included.
- **Next attempt**, when a retrying delivery is tried again.
- **Last error**, the service's answer, such as **webhook: unexpected status
  405**.

With more than 50 owed, a line below the table says older ones are not
listed. Filter by status to see a different set.

| Control | What it does | Who can use it |
|---|---|---|
| **New destination** | Opens the [New destination](#new-destination-and-edit-drawer) drawer. An empty list shows a second **New destination** button. | Admin, super admin |
| **Edit** and the name | The pencil on a row. Opens the destination in the [Edit drawer](#new-destination-and-edit-drawer). | Admin, super admin |
| **Delete** and the name | The trash can on a row. Asks **Delete tally-hook?** and says events stop going to it and its queued deliveries are deleted. **Delete** removes it and says **Destination deleted.** It cannot be undone. | Admin, super admin |
| **All**, **Retrying**, **Failed** | Shows every owed delivery, or only one status. The choice stays in the address bar. | Admin, super admin |
| **Send this delivery again** | The arrow on a delivery row. Sends that delivery once, now. **Delivery sent.** means the service took it, and the row leaves the list. **The delivery failed again:** and the error means it stays, its **Attempts** one higher. | Admin, super admin, with `analytics-pro` |
| **Clear filters** | Shown when no delivery has the chosen status. Shows every owed delivery. | Admin, super admin |

Without `analytics-pro`, a notice for **Sending a delivery again** sits above
the list, and the arrow on each row is turned off.

A destination that is off sends nothing, not even a replay. Sending one of its
deliveries again answers **The delivery failed again: provider is disabled**,
and **Attempts** stays the same.

To walk these tasks, see [Forward events to an analytics
service](../features/analytics.md#forward-events-to-an-analytics-service),
[Check that events arrived](../features/analytics.md#check-that-events-arrived),
[Retry and replay failed
deliveries](../features/analytics.md#retry-and-replay-failed-deliveries) and
[Pause a destination](../features/analytics.md#pause-a-destination).

### New destination and Edit drawer

**New destination** opens this drawer empty. The pencil on a row opens it as
**Edit** and the destination's name.

![The New destination drawer with Google Analytics 4 chosen. Name reads Product analytics and On is on. Settings holds Measurement id, API secret and Endpoint. Retries holds Attempts at 3 and First retry after, seconds at 30.](images/console-analytics-new-ga4.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | Required. The name the lists show. | Admin, super admin |
| **Type** | The service. It is fixed once the destination is saved. Google Analytics 4 is chosen at first. | Admin, super admin. PostHog, Amplitude and Signed webhook need `analytics-pro`. |
| **On** | When on, the destination receives tracked events. Turn it off to pause it without deleting it. On at first. | Admin, super admin |
| **Settings** | The fields the type takes, in the table below. | Admin, super admin |
| **Make a new signing secret** | Shown on the Edit drawer of a signed webhook. On save, events are signed with a new secret, which the [signing secret dialog](#webhook-signing-secret-dialog) shows once. | Admin, super admin |
| **Attempts** | Under **Retries**. Every attempt an event gets, the first one included, from 1 to 10. **1** means no retries. | Admin, super admin, with `analytics-pro` |
| **First retry after, seconds** | Under **Retries**. The wait before the first retry, from 1 to 3600. Each later retry waits twice as long, up to an hour. Turned off while **Attempts** is 1. 30 at first. | Admin, super admin, with `analytics-pro` |
| **Cancel** | Closes the drawer without saving. | Admin, super admin |
| **Create** or **Save** | Saves the destination and closes the drawer. A refused save keeps the drawer open and says why. | Admin, super admin |

The **Settings** fields for each type:

| Type | Fields |
|---|---|
| Google Analytics 4 | **Measurement id**, **API secret**, **Endpoint** |
| Mixpanel | **Project token**, **Endpoint** |
| Plausible | **Site id**, **API token**, **Endpoint** |
| Segment | **Write key**, **Endpoint** |
| PostHog | **Project API key**, **Endpoint** |
| Amplitude | **API key**, **Endpoint** |
| Signed webhook | **HTTPS URL** |

Every field but **Endpoint** and the Plausible **API token** is required on a
new destination. **Endpoint** is optional. Left empty, events go to the
service's default address. For Google Analytics 4, the regional EU endpoint
keeps collection in the EU. A key, token or secret is hidden as you type.

The Edit drawer never shows saved settings. Leave every **Settings** field
empty to keep them. Fill any field to replace all of them, which also resets
any setting the drawer does not show, such as a timeout set through the API.
A replacement needs every required field of the type filled in again.

Saving needs `ENCRYPTION_KEY` set on the server, because the settings are
stored encrypted. Without it, the drawer stays open with the refusal.

Without `analytics-pro`, **Retries** shows a notice, and each event is sent
once. A retry policy saved while the license held stays editable, so you can
set it back to one attempt.

### Webhook signing secret dialog

**Webhook signing secret** opens after you create a signed webhook, give it a
new **HTTPS URL**, or save with **Make a new signing secret** checked.

| Control | What it does | Who can use it |
|---|---|---|
| **Signing secret** | The secret every event to this webhook is signed with. It shows as dots, with a button that reveals it and **Copy signing secret**, which copies it. It is not shown again. | Admin, super admin |
| **Close** | Closes the dialog. | Admin, super admin |

Copy the secret to the receiver before you close the dialog. To check a
signature on the receiver, see [Verify a webhook
delivery](../features/analytics.md#verify-a-webhook-delivery).
