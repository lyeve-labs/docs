---
title: Scheduled jobs, events, realtime and message broker
description: Every control on the Scheduled jobs, Events, Realtime and Message broker screens, what each one does and who can use it.
sidebar:
  order: 16
covers:
  console: ["/admin/jobs", "/admin/events", "/admin/realtime", "/admin/settings/message-broker"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Scheduled jobs** are **included free** on every install, with email alerts. Slack, Discord, webhook and PagerDuty alerts need a license with the `alerts-pro` feature. **Events** needs the `events` feature, **Realtime** the `realtime` feature and **Message broker** the `messagebroker` feature. See [pricing](https://lyeve.com/pricing/).

These four screens show work that runs without anyone clicking: jobs on a
timetable, the log of published events, live connections, and the events
sent on to a message broker. They sit in three places in the sidebar.

| Screen | Where it is | Super admin | Admin | Any other role |
|---|---|---|---|---|
| **Scheduled jobs** | **Operations** > **Scheduled jobs** | Every control | No. The page reads **Only a super admin can open this page.** | No |
| **Events** | **Insight** > **Events** | Every control | Every control | No |
| **Realtime** | **Insight** > **Realtime** | Every control, with **Connections by tenant** | Every control except **Connections by tenant** | No |
| **Message broker** | **Settings** > **Message broker** | Every control | No. The page explains that only a super admin can see the broker status. | No |

The sidebar lists an entry only to the roles that can use it, and only while
its feature runs on the engine.

## Scheduled jobs

**Operations** > **Scheduled jobs**. Only a super admin can open it.

![The New job drawer filled in for automation-ref-heartbeat: the cron schedule */5 * * * *, an endpoint URL, a JSON payload, Enabled on, and under Failure alerts an email address, an HTTPS webhook URL and 3 failures in a row.](images/console-automation-jobs.png)

Each row is one job in your tenant. The columns are:

- **Name**, with the job's description under it.
- **Schedule**, the cron expression.
- **Endpoint**, the URL the job calls.
- **Status**: **Enabled** or **Disabled**.
- **Last run**, when the job last ran, or **Never**. A green check marks a
  run that worked, and a red cross one that failed.

| Control | What it does | Who can use it |
|---|---|---|
| **New job** | Opens the **New job** drawer. The empty list shows it too. | Super admin |
| **Search jobs** | Filters the list by name, schedule or endpoint as you type. | Super admin |
| **All**, **Enabled**, **Disabled** | Filters the list by status. | Super admin |
| **Clear filters** | Shown when no job matches. Clears the search and the status. | Super admin |
| Pencil button | Opens the **Edit** drawer for that job, such as **Edit automation-ref-heartbeat**. | Super admin |
| Trash button | Asks **Delete automation-ref-heartbeat?**, then deletes the job and its run history. | Super admin |
| Pager | Moves through the jobs, 50 to a page. | Super admin |

### The job drawer

**New job** and the pencil button open the same drawer. Its fields are:

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The job's name. It must be unique in the tenant. | Super admin |
| **Description** | An optional line shown under the name in the list. | Super admin |
| **Cron schedule** | When the job runs, such as `0 9 * * *` for 09:00 every day. | Super admin |
| **Endpoint URL** | The address each run sends a `POST` to. | Super admin |
| **JSON payload (optional)** | The body of each `POST`. It must be valid JSON. | Super admin |
| **Enabled** | While on, the job runs on its schedule. A new job starts with it on. | Super admin |
| **Email** | Addresses that get failure and recovery alerts, one per line or separated by commas. | Super admin |
| **Slack webhook URL**, **Discord webhook URL** | Posts the alerts to a Slack or Discord channel. | Super admin, with `alerts-pro` |
| **HTTPS webhook URL** | Sends each alert as signed JSON to your own receiver. | Super admin, with `alerts-pro` |
| **PagerDuty routing key** | Opens a PagerDuty incident. It takes the 32-character key of an Events API v2 integration. | Super admin, with `alerts-pro` |
| **Alert after this many failures in a row** | How many failed runs in a row send the alert, from 1 to 100. The default is 1. | Super admin |
| **Create** or **Save** | Saves the job and closes the drawer. | Super admin |
| **Cancel** | Closes the drawer and saves nothing. | Super admin |

Leave every alert channel empty to send no alerts. The address in **HTTPS
webhook URL** must resolve to a public address. Otherwise the drawer reads
**invalid alert channels: webhook_url must point to a public address this
engine sends to**.

In the **Edit** drawer, a stored Slack, Discord, webhook or PagerDuty value
shows masked. Leave it as it is to keep it, or clear it to remove the
channel. A stored webhook also carries a **Signed** badge. If you clear
**JSON payload (optional)** on a job that had one, each run sends an empty
JSON object.

On an install that runs PII masking, the **Edit** drawer shows each stored
email address as `[redacted-email]`. Type the addresses again before you
choose **Save**. Otherwise the save is refused with **invalid alert
channels: "[redacted-email]" is not an email address**.

### Alert signing secret

When a save sets a new **HTTPS webhook URL**, the **Alert signing secret**
dialog opens. The engine signs each alert to that webhook with this secret.

| Control | What it does | Who can use it |
|---|---|---|
| **Signing secret** | Shows the secret and copies it. Copy it to your receiver now, because it is not shown again. | Super admin |
| **Close** | Closes the dialog. | Super admin |

To write a schedule, see
[Write a schedule](../features/scheduled-jobs.md#write-a-schedule). To check
a signed alert, see
[Verify a webhook alert](../features/alerts.md#verify-a-webhook-alert).

## Events

**Insight** > **Events**. An admin or a super admin can open it.

![The Events page: 11316 events recorded, the Replay form with Rehearse without publishing ticked, a rehearsal and a real run of automation-ref-backfill that each covered 1000 events, and the Published log below.](images/console-automation-events.png)

The page holds the log of every event published in your tenant. Three
counters sit at the top:

- **Recorded** is the number of events in the log. It reads **Matching**
  while a search or a filter is on.
- **With errors** counts the events on this page of the log whose publish
  recorded an error.
- **Replays** is the number of replay runs so far.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the counters, the runs and the log again. | Admin, super admin |
| **Replay from** | The start of the window. Pick a day, then type the hour and minute. The time is in your browser's time zone. | Admin, super admin |
| **Run name** | Names the run. A later run under the same name skips the events this name already replayed. Left empty, the run takes one shared name. | Admin, super admin |
| **Rehearse without publishing** | Ticked by default. A rehearsal counts the events and publishes nothing. | Admin, super admin |
| **Rehearse** or **Replay** | Starts the run. **Replay** first asks **Replay every event since** the time, under the run name. | Admin, super admin |
| **Search events** | Filters the log by topic, type or source as you type. | Admin, super admin |
| **All**, **With errors** | Shows every event, or only those whose publish recorded an error. | Admin, super admin |
| **Clear filters** | Shown when no event matches. Clears the search and the filter. | Admin, super admin |
| Pager | Moves through the log, 50 events to a page. | Admin, super admin |

A real replay publishes each event again to every webhook, flow, realtime
client, email trigger and the message broker. Nothing undoes it. A run
started here covers at most 1,000 events.

The ten newest runs are listed under the form with their **Started** time,
**Run name**, **Status**, **Progress** and **Result**. A run with no name
reads **Shared name**, and a rehearsal carries a **rehearsal** badge.
**Result** counts the events replayed, skipped and failed. It adds **(nothing
was posted)** when the run published nothing.

**Published** lists the log, newest first. Its columns are **Published**,
**Topic**, **Type**, **Source** and **Content type**. An event whose publish
failed carries an **error** badge beside its topic.

To walk a replay from start to finish, see
[Start a replay](../features/event-replay.md#start-a-replay).

## Realtime

**Insight** > **Realtime**. An admin or a super admin can open it.

![The Realtime page with two server-sent event streams and two WebSocket connections open, the Sockets by state badge active 2, and Connections by tenant listing default with 2 open and a 100% share.](images/console-automation-realtime.png)

The page counts the live connections to your tenant over its two
transports. The numbers do not update by themselves, so choose **Refresh**
to read them again.

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads every counter again. | Admin, super admin |
| **Open now** under **Server-sent events** | The streams open in your tenant now. | Admin, super admin |
| **Accepted in** a time span | The streams your tenant opened since the counters started, such as **Accepted in 1d 0h**. | Admin, super admin |
| **Events pushed, whole engine** | Events sent down a stream, across every tenant. | Admin, super admin |
| **Rejected, whole engine** | Streams the engine refused, across every tenant. | Admin, super admin |
| **Open now** under **WebSocket** | The sockets open in your tenant now. | Admin, super admin |
| **Broadcasts, whole engine** | Broadcasts sent to sockets, across every tenant. | Admin, super admin |
| **Reconnections, whole engine** | Sockets that reconnected, across every tenant. | Admin, super admin |
| **Sockets by state** | Splits your tenant's open sockets by state, such as **active 2**. It reads **active 0** when none is open. | Admin, super admin |
| **Connections by tenant** | Each tenant with a server-sent event stream open, with its **Open now** count and its **Share**. | Super admin |

A transport no client has used since the engine started reads **No
connections over this transport yet.** With no stream open in any tenant,
**Connections by tenant** reads **No open connections**. The counters start
again when the engine restarts.

To open a stream or a socket, see
[Server-Sent Events](../features/realtime.md#server-sent-events) and
[WebSocket](../features/realtime.md#websocket).

## Message broker

**Settings** > **Message broker**. Only a super admin can read it.

![The Message broker page on an engine that publishes to NATS JetStream: the Publishing badge, a notice that the broker refused 1 publish attempt, 8 published, the Connection table, Connecting services and the Most recent failure, a context deadline exceeded on a post update.](images/console-automation-broker.png)

The page shows where content events go once they leave the engine, and
whether they arrive. The broker is chosen in the engine's configuration, so
nothing here changes it. Its counters cover every tenant and start again
when the engine restarts.

A badge at the top says how publishing is going:

- **Publishing**: the broker accepts the events.
- **No events published yet**: nothing has been sent since the engine
  started.
- **No broker, events are discarded**: no broker is configured.
- **Some events were dropped**: some events had nowhere to go.
- **The broker is refusing events**: the broker turned events away.
- **The broker refused events, and the outbox is retrying them**: refused
  events wait to be sent again.
- **Events failed after every retry**: some events never reached the broker.
- **Dropping events, not included in your license**: the license lacks the
  `messagebroker` feature.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the **Settings** page. | Super admin |
| **Refresh** | Reads the status again. | Super admin |
| **Published** | Events the broker accepted. With no broker, it counts the events discarded. | Super admin |
| **Refused by the broker** | Events the broker turned away. With an outbox it reads **Attempts refused by the broker**, because a refused event is tried again. | Super admin |
| **Nowhere to send** | Events dropped because no broker connection was open. | Super admin |
| **Waiting in the outbox** | Events not sent yet. Shown when the engine keeps an outbox. | Super admin |
| **Lost after every attempt** | Events that ran out of attempts. Shown when the engine keeps an outbox. | Super admin |
| **Open flows** | Opens **Flows**, where a flow can start on **Message received** or send with **Publish a message**. | Super admin |
| **Configuration** | Opens **Settings** > **Configuration**, which describes each broker setting. | Super admin |

Under the counters, a line gives the share of attempts that reached the
broker.

**Connection** is a read-only table:

- **Backend**: NATS JetStream, Apache Kafka, RabbitMQ, or **No broker
  configured**.
- **Connected**: **Yes** or **No**.
- **Target**: where events go, with any user name and password removed.
- **Stream** or **Topic prefix**: shown only when one is set.
- **TLS**: **On** or **Off**.
- **Topics**: the shape of each event's topic,
  `lyeve.tenant.{tenant}.{schema}.{event}`.
- **Last publish**: when the last event was accepted.

**Connecting services** gives a command for your backend to listen to the
events, one to send a message a flow can start on, and the link to flows.
With no broker set, it says that events are discarded instead.

**Most recent failure** appears after the broker has refused an event. It
shows the error, the topic and the time. It holds the latest failure only.

To set a broker up and read these numbers, see
[Check the connection](../features/message-broker-events.md#check-the-connection).
