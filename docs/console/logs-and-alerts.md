---
title: Logs and Volume alerts screens
description: Every control on the console's Logs and Volume alerts screens, what each one does and who can use it.
sidebar:
  order: 27
covers:
  console: ["/admin/logs", "/admin/logs/alerts"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install, with volume alerts by email. Slack, Discord, PagerDuty and webhook channels on a volume alert need a license with the `alerts-pro` feature. See [pricing](https://lyeve.com/pricing/).

**Logs** lets you search the lines your instance has logged. It also shows
how many lines came in over the last day. **Volume alerts** holds the rules
that tell you when too many lines arrive in a short time.

**Logs** sits under **Insight** in the menu. **Volume alerts** opens from a
button on **Logs**. An admin and a super admin see both screens. Other roles
do not see the **Insight** menu.

| | Super admin | Admin |
|---|---|---|
| Log entries | The default tenant's entries and the entries that belong to no tenant | Their own tenant's entries |
| Volume rules shown | Every rule | Only the rules scoped to their own tenant |
| Email addresses in a rule | In full | Shortened, such as `o...@example.com` |
| Add, change or delete a rule | Yes | No |
| **Cooldown** card | Shown | Hidden |

To learn how logs work, see [Logs](../features/logs.md). For every alert
channel, see [Alerts](../features/alerts.md).

## Logs

**Insight** > **Logs**. An admin and a super admin can open it and use every
control.

![The Logs page with the ERROR chip chosen. Volume (24h), Default level and Sinks sit at the top. The level picker reads ERROR, and Entries lists only ERROR entries.](images/console-logs-and-alerts-logs.png)

The screen has two parts.

**Volume and levels** shows three tiles:

- **Volume (24h)** counts the lines logged in the last 24 hours, such as
  **73,943**.
- **Default level** shows the level every tenant logs at unless it has its
  own, such as **INFO**. Below it, a count such as **0 tenant and plugin
  overrides** says how many tenants and features have a level of their own.
- **Sinks** names the places lines are sent, such as **stdout**.

Below the tiles is one chip per level that holds lines, such as **INFO
73350**, **WARN 570** and **ERROR 23**.

**Entries** lists the lines, newest first, 100 to a page. Each row shows the
**Time** in UTC, the **Level**, the **Plugin** and the **Message**. A line
that carries a trace ID shows it after the message, as `trace=` and the ID.

| Control | What it does | Who can use it |
|---|---|---|
| **Volume alerts** | Opens [Volume alerts](#volume-alerts). | Admin, super admin |
| A level chip, such as **ERROR 23** | Shows only that level's entries, from the first page. The chosen chip gets a ring, and the level picker shows its level. A second click shows every level again. | Admin, super admin |
| **1 volume alert** | Not a button. It shows while rules that are on have a ceiling below the 24-hour counts above. | Admin, super admin |
| Search box | Placeholder **Message words, a request ID or a trace ID**. The list updates as you type. One word is tried as a request ID, then as a trace ID, then as words in the message. | Admin, super admin |
| **All levels** | Picks one level: **DEBUG**, **INFO**, **WARN** or **ERROR**. | Admin, super admin |
| **50**, **100**, **200**, **500** | Sets how many entries one page shows. | Admin, super admin |
| **Clear filters** | Shown when no entry matches the search or level. It removes both. | Admin, super admin |
| Pager | Moves between pages, such as **Entries 1 to 50 of 75,854**. | Admin, super admin |

The **1 volume alert** note compares each rule with the 24-hour counts, not
with the rule's own window. A rule set to **100 in 5m** shows here once the
day holds more than 100 lines of its level. It may never fire, because it
fires only on 100 lines within five minutes.

The search and the level stay in the address bar, so you can share a
filtered view as a link. To search for one request, see [Find a
line](../features/logs.md#find-a-line).

## Volume alerts

**Insight** > **Logs** > **Volume alerts**. An admin and a super admin can
open it. Only a super admin can change it.

![Volume alerts listing three rules: ERROR entries 100 in 5m On, All entries 10,000 in 1h Off, and WARN entries 2,000 in 1h On with 1 email and Slack. The Cooldown card is set to 10m.](images/console-logs-and-alerts-rules.png)

Every rule is checked once a minute. A rule fires when more lines than its
ceiling arrive within its window. Then it notifies each of its channels. It
also adds an `ALERT` entry to the live log tail and a warning to the log.

**Rules** lists each rule with four columns:

- **Watches** says which lines the rule counts, such as **ERROR entries** or
  **All entries**. A rule scoped to one tenant or one feature adds it, such
  as **ERROR entries, tenant acme**.
- **Fires past** gives the ceiling and the window, such as **100 in 5m**.
- **Status** reads **On** or **Off**.
- **Channels** sums up where the alert goes, such as **1 email, Slack**, or
  **No channels**.

A fresh install has two rules. **ERROR entries** fires past **100 in 5m**
and is **On**. **All entries** fires past **10,000 in 1h** and is **Off**.
Neither has a channel, so neither sends an alert until you add one.

A tenant admin sees only the rules scoped to their tenant, and no buttons.
The page tells them that only a super admin can change the rules.

| Control | What it does | Who can use it |
|---|---|---|
| **New rule** | Opens the [New rule](#new-rule-and-edit-rule-drawer) drawer. An empty list shows a second **New rule** button. | Super admin |
| **Edit rule** | The pencil on a row. Opens the rule in the **Edit rule** drawer. | Super admin |
| **Delete rule** | The trash can on a row. Asks **Delete the rule on warn entries?** and says its channels go with it. **Delete** removes the rule and says **Rule deleted.** It cannot be undone. | Super admin |
| **Quiet time after a rule fires** | On the **Cooldown** card. The shortest time between two alerts from one rule, such as `10m` or `1h`. It holds for every rule. A fresh install has `10m`. | Super admin |
| **Save** | Saves the cooldown. A value that is not a whole number followed by `m`, `h` or `d` is refused. | Super admin |

To walk these tasks, see [Watch log
volume](../features/logs.md#watch-log-volume), [Change, pause or delete a
rule](../features/logs.md#change-pause-or-delete-a-rule) and [Set the
cooldown](../features/logs.md#set-the-cooldown).

### New rule and Edit rule drawer

**New rule** opens an empty drawer. A row's pencil opens the same drawer,
titled **Edit rule**, with the rule's values.

![The New rule drawer with Level ERROR, Ceiling 100, Window 5m, empty Tenant and Plugin, On turned on, and the Email, Slack, Discord, HTTPS webhook and PagerDuty routing key fields under Channels.](images/console-logs-and-alerts-new-rule.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Level** | The level the rule counts: **Every level**, **DEBUG**, **INFO**, **WARN** or **ERROR**. A new rule starts at **ERROR**. | Super admin |
| **Ceiling** | How many lines within the window fire the rule. A whole number of 1 or more. A new rule starts at 100. | Super admin |
| **Window** | How far back the rule counts, such as `5m`, `1h` or `1d`. Required. A new rule starts at `5m`. | Super admin |
| **Tenant** | Counts only one tenant's lines. Leave it empty to count every tenant. | Super admin |
| **Plugin** | Counts only one feature's lines. Leave it empty to count every feature. | Super admin |
| **On** | When on, the rule is checked every minute. Turn it off to pause the rule and keep it. | Super admin |
| **Email** | Addresses that get the alert, one per line or comma. | Super admin |
| **Slack webhook URL** | A Slack incoming webhook. | Super admin, with `alerts-pro` |
| **Discord webhook URL** | A Discord webhook. | Super admin, with `alerts-pro` |
| **HTTPS webhook URL** | Gets each alert as signed JSON. A new URL gets a new signing secret. | Super admin, with `alerts-pro` |
| **PagerDuty routing key** | The 32-character integration key of an Events API v2 integration. | Super admin, with `alerts-pro` |
| **Create** or **Save** | Saves the rule and closes the drawer. | Super admin |
| **Cancel** | Closes the drawer without saving. It does not ask first. | Super admin |

With unsaved edits in the drawer, the close button, Escape and a click
outside the drawer ask **Discard your unsaved changes?** first. Choose
**Discard** to close it, or **Cancel** to go on editing.

A window such as `5x` is refused with **Enter the window as a whole number
followed by m, h or d, such as 5m.** The drawer stays open, so you can fix
it.

The feature filter rarely matches. Lines are not tagged with the feature
that wrote them, so most lines count under no feature. See [Change log
levels](../features/logs.md#change-log-levels).

**Edit rule** shows a stored URL or key masked, such as
`https://hooks.slack.com/...0000`. Leave it as it is to keep it, replace it
to change it, or clear it to remove the channel. A stored webhook that signs
its alerts shows a **Signed** badge.

Without `alerts-pro`, the drawer shows a notice titled **Chat, webhook and
PagerDuty alerts**. The empty Slack, Discord, webhook and PagerDuty fields
are then turned off. A channel you set before keeps sending, and you can
still clear it. Email works on every install.

## Webhook signing secret dialog

Saving a rule with a new **HTTPS webhook URL** opens **Webhook signing
secret**. It shows the new secret once.

| Control | What it does | Who can use it |
|---|---|---|
| **Signing secret** | The new secret, hidden as dots. **Show value** reveals it, and the copy button copies it. Copy it to your receiver now. | Super admin |
| **Close** | Closes the dialog. The secret is not shown again. | Super admin |

An unchanged URL keeps its secret. To check a signature on your receiver,
see [Verify a webhook alert](../features/alerts.md#verify-a-webhook-alert).

## What only the API can change

The **Logs** tiles show the levels and the sinks, but no screen changes them
on console 0.35.0. These go through the API, and each is walked on the Logs
page:

- A tenant's level, a feature's level or the default level: [Change log
  levels](../features/logs.md#change-log-levels). The **Default level** tile
  shows the new default, and its count shows each override.
- The places lines are sent: [Send logs to Loki or
  Elasticsearch](../features/logs.md#send-logs-to-loki-or-elasticsearch).
  The **Sinks** tile names each one.
- How long lines are kept: [Keep logs for as long as you
  need](../features/logs.md#keep-logs-for-as-long-as-you-need). No tile
  shows it.

To follow lines as they are written, use **Live log tail**, described in
[Observability screens](observability.md#live-log-tail).
