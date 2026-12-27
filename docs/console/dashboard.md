---
title: The dashboard
description: What the console dashboard shows to each role, what every tile and row counts, where each one opens, and how to apply pending migrations.
sidebar:
  order: 2
covers:
  console: ["/admin"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

The **Dashboard** is the first page after you sign in. It shows what needs
attention, a few counts and what changed lately. It sits at the top of the
sidebar, and the logo above the sidebar opens it too.

Every role can open it, but each role sees a different amount. The dashboard
is included free on every install. A tenant's own dashboard and home page
need a license with the `multitenant-customization` feature.

## What each role sees

![The dashboard for a super admin: the 24h window selected, one row under Needs attention that links to Webhooks, and eight tiles under Right now.](images/console-dashboard-super-admin.png)

| Part | Viewer or editor | Admin | Super admin |
|---|---|---|---|
| **6h**, **24h** and **7d** window | No | Yes | Yes |
| **Next steps** on a new instance | No | Yes | Yes |
| **Needs attention** | No | Yes | Yes, plus security controls and failed jobs |
| **Right now** tiles | **Content types** only | Every tile but **Failed jobs** | Every tile |
| **Traffic** and **What changed** | No | Yes | Yes |
| Migration status in the header | No | No | Yes |

A tile or a card shows only while the feature behind it runs. An instance
without API analytics has no **Requests** tile and no **Traffic** section.

![The dashboard for an editor: Right now holds one tile, Content types, with 14 content types, 4 with draft and publish.](images/console-dashboard-editor.png)

An editor or a viewer sees only **Content types**. The console reads the
other counts and the license state only for an admin or a super admin.

## Page controls

| Control | What it does | Who can use it |
|---|---|---|
| **6h**, **24h**, **7d** | Sets the time window of the tiles, the attention rows, **Traffic** and **Recent errors**. The default is **24h**. The window is part of the address, such as `/admin?window=7d`, so you can bookmark it. | Admin, super admin |
| **Edit dashboard** | Opens the editor for the tenant's own dashboard. It replaces the window control while that dashboard is on. | Admin, super admin |
| **Try again** | Loads the page again after some tiles, or the tenant's own dashboard, could not be read. | Everyone |

## Needs attention

This list says which problem to fix. Each row is a link to the page that fixes
it, and names that page at its end. The tiles below it say how many. A row
with a red octagon is failing. A row with a yellow triangle is a warning.

| Row | Ends with | Opens | Who sees it |
|---|---|---|---|
| The license has expired. Licensed plugins are off. | **Renew** | The license page | Admin, super admin |
| The license is in its grace period. | **Renew** | The license page | Admin, super admin |
| N security controls are configured but not in effect. | **Security** | **Settings** > **Security** | Super admin |
| N% of requests failed in the last 24h. | **Analytics** | API analytics | Admin, super admin |
| Job *name* failed on its last run. | **Open job** | That job in **Scheduled jobs** | Super admin |
| N webhooks are unhealthy. | **Webhooks** | **Webhooks** | Admin, super admin |
| N deliveries are waiting in the dead letter queue. | **Webhooks** | **Webhooks** | Admin, super admin |
| N errors logged in the last 24h. | **Logs** | **Logs**, filtered to level ERROR | Admin, super admin |

The rows appear in this order. The failure row appears from 1% of requests,
and it turns red from 5%. Each failed job gets a row of its own.

With nothing to report, the list reads **Nothing needs attention in the last
24 hours.** It names the window you chose. When a tile could not be read, it
reads **No problems in the tiles
that loaded. Some tiles did not load.** A count nobody could read is not a
problem to act on, so it adds no row.

## Right now

Each tile is a link to the page that explains its number.

| Tile | What it counts | Opens | Who sees it |
|---|---|---|---|
| **Content types** | Content types, and how many use draft and publish | **Content** | Everyone |
| **Entries** | Entries across every content type, published and draft | **Content** | Admin, super admin |
| **Requests, 24h** | Requests in the window, and the share that failed | API analytics | Admin, super admin |
| **P95 latency, 24h** | The 95th percentile response time, averaged across endpoints | API analytics | Admin, super admin |
| **Failed jobs** | Enabled scheduled jobs whose last run failed, of all enabled jobs | **Scheduled jobs** | Super admin |
| **Errors logged, 24h** | Log lines at level ERROR in the window | **Logs**, filtered to ERROR | Admin, super admin |
| **Webhooks failing** | Unhealthy webhooks, of all webhooks, and deliveries in the dead letter queue | **Webhooks** | Admin, super admin |
| **License** | The plan, and whether the license is active, in its grace period or expired | The license page | Admin, super admin |

The tile labels name the window you chose, such as **Requests, 7d**. A tile
whose count could not be read shows `-` and says what is unavailable. A line
above the tiles then reads **Could not load some of these figures.** with a
**Try again** link.

## Traffic and What changed

Admins and super admins see these cards below the tiles.

| Card | What it shows | Link | Opens |
|---|---|---|---|
| **Requests per hour** | A bar per hour of the window, colored by the share that failed | **Analytics** | API analytics |
| **Busiest endpoints** | The five endpoints with the most requests, each with its failure rate | None | None |
| **Recent entries** | The five entries changed last, with status and time. Each title opens that entry. | **All content types** | **Content** |
| **Recent audit entries** | The five newest audit log rows | **Audit log** | **Audit log** |
| **Dead-lettered deliveries** | Up to five deliveries waiting in the dead letter queue, with their attempts | **Webhooks** | **Webhooks** |
| **Recent errors, last 24 hours** | The five newest ERROR log lines in the window | **Logs** | **Logs**, filtered to ERROR |

The **What changed** cards load after the tiles, so the tiles show first.

## Next steps on a new instance

![The dashboard for an admin on a new instance: Next steps with Add an entry to Harbor log and Read your content through the API, above Needs attention and the tiles.](images/console-dashboard-next-steps.png)

An instance with no content types shows **No content types yet** instead of
the sections above. An admin gets a **New content type** button there. Anyone
else reads **Ask an administrator to create one.**

Once a content type exists and no entry does, an admin sees **Next steps**.

| Control | What it does | Who can use it |
|---|---|---|
| **New content type** | In **No content types yet**, opens the **Schema builder** with a new content type started. | Admin, super admin |
| **Add an entry to** *type* | Opens a new entry in the first content type. | Admin, super admin |
| **Read your content through the API** | Opens **API access**. | Admin, super admin |

**Next steps** goes away after the first entry is saved.

## A tenant's own dashboard

An admin can replace the stock dashboard with widgets of their own, in
**Settings** > **Customization**. The dashboard then shows a **Beta** badge,
the tenant's widgets and none of the sections above. An admin gets **Edit
dashboard** in place of the window control. Each reader sees only the widgets
limited to their role, or to no role. A super admin sees every widget. A role
with none reads **This dashboard
has no widgets for your role yet.**

Two more parts come from the same settings, above the widgets or the stock
sections:

- **Welcome line.** The tenant's welcome text, in the first line.
- **Home page.** A custom page chosen as the home page, drawn under the
  welcome line.

When the tenant's dashboard cannot be read, the stock one shows instead. A
line reads **Could not load this tenant's own dashboard. Showing the
standard one.** with a **Try again** link. To build the widgets, see
[Customization](customization.md) and [Brand the console per
tenant](../features/tenants.md#brand-the-console-per-tenant).

## Pending migrations in the header

The header shows a super admin whether the database matches the content
types. Removing a field or a content type queues a drop, and the drop waits
until a super admin applies it. The queue holds every tenant's drops, because
tenants that define a content type of the same name share its table.

| Control | What it does | Who can use it |
|---|---|---|
| **Database synced** | Nothing is queued. | Super admin |
| **N pending migrations** | Opens the list of queued statements. | Super admin |
| **Database unknown** | The console could not read the queue. | Super admin |
| **Cancel** | Closes the list and applies nothing. | Super admin |
| **Apply N migrations** | Runs every statement in the list. | Super admin |

To apply the queue:

<div class="paths">
<div data-path="console">

1. Choose **1 pending migration** in the header.
2. Read the list in **Apply 1 pending migration**. Each row shows the
   statement, such as `drop column _harbor_log.berth`, and its content type
   under it. A drop or a clear also shows **Destroys data**.
3. Choose **Apply 1 migration**.

The header then reads **Database synced**, and you stay on the same page. A
dropped column cannot be brought back.

</div>
<div data-path="api">

Sign in as a super admin with `POST /api/admin/auth/login` and keep the
`token` it returns. Both routes need that signed-in session. An admin token
gets `403` with **This route needs a signed-in session.**

List the queue:

```bash
curl http://localhost:3001/api/admin/migrate \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"pending": 1, "items": [{"schema_name": "harbor_log", "description": "drop column _harbor_log.berth"}]}
```

Apply it:

```bash
curl -X POST http://localhost:3001/api/admin/migrate/apply \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"applied": 1}`. A second `GET /api/admin/migrate` answers
`{"pending": 0, "items": []}`.

</div>
</div>

If someone changes the queue while the list is open, the console applies
nothing. The list closes, and the header reads **Someone changed the
migration queue after you opened it. Review it again.** The count updates.
Open the list again, read the new statements and apply. See [Apply
removals](../features/schema-changes.md#apply-removals) for the queue of one
content type.

## The rest of the frame

The logo, the sidebar, **Search**, **Assistant**, **What's new**, the theme
button and the account menu are on every console page. They are described
in [The console frame](start-and-account.md#the-console-frame).
