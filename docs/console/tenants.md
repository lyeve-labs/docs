---
title: Tenants, quotas and costs
description: What each tenant screen in the console shows, who can open it, and what every button and field on it does.
sidebar:
  order: 5
covers:
  console: ["/admin/tenants", "/admin/tenants/[id]", "/admin/tenants/usage", "/admin/tenants/costs", "/admin/tenants/costs/budgets", "/admin/tenants/costs/prices"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

These screens manage the tenants on one install. Use them to create a
tenant and to choose what it may use and who works in it. They also set
its quota and show what its usage costs. Each one sits under
**Operations** in the sidebar.

Every install can open these screens. Some actions need a license feature:

- Creating a tenant needs `multitenant-provisioning`.
- Setting a quota limit above 0, turning on **Hard limit** or the block,
  and approving a request for more need `usage-pro`.
- Tenant costs are included free.

[Multi-tenancy](../features/tenants.md) explains what a tenant is and walks
each task with the API as well.

## Who sees each screen

| Screen | Menu | Super admin | Admin | Editor or viewer |
|---|---|---|---|---|
| **Tenants** | **Operations** > **Tenants** | Yes | No | No |
| A tenant's page | A name on **Tenants** | Yes | No | No |
| **Quotas and usage** | **Operations** > **Quotas and usage** | Every tenant, and every change | Their own tenant, read only | No |
| **Tenant costs** | **Operations** > **Tenant costs** | Their own tenant | Their own tenant | No |

An admin who types the address of **Tenants** or a tenant's page gets
**No access** with **Only a super admin can open this page.**

**Tenant costs** always shows the tenant you are signed in to. That is your
home tenant, unless you named another organization when you signed in. The
console has no tenant switcher, so to see another tenant's costs, sign in
to that tenant with an admin role there.

## Tenants

**Operations** > **Tenants**. Only a super admin sees it.

![The Tenants list with Kestrel Studio enabled and Tidewater Press disabled, the All, Enabled and Disabled filter, and the Tenant costs and New tenant buttons.](images/console-tenants-list.png)

The list shows every tenant on the install with its **Slug**, **Name**,
**Plan**, **Status** and **Created** date. An install with only the
`default` tenant shows **No tenants yet**, because `default` has no record
here. A page holds 50 tenants.

| Control | What it does | Who can use it |
|---|---|---|
| **Tenant costs** | Opens **Tenant costs** for your own tenant. | Super admin |
| **New tenant** | Opens the **New tenant** drawer. Without `multitenant-provisioning` the button is gone, and a notice says your license does not include creating tenants. | Super admin, `multitenant-provisioning` |
| Search box | Filters by slug, name or plan, across every page. The search goes in the address. | Super admin |
| **All**, **Enabled**, **Disabled** | Shows every tenant, or only one status. | Super admin |
| **Clear filters** | Appears when nothing matches. It clears the search and the status. | Super admin |
| A tenant's name | Opens the tenant's page. | Super admin |
| Pencil (**Edit** a tenant) | Opens the **Edit** drawer for that tenant. | Super admin |
| Power button (**Disable** or **Enable**) | Turns the tenant off or on at once, with no question. The page confirms with a line such as **Tidewater Press disabled.** | Super admin |
| Trash can (**Delete** a tenant) | Opens the dialog **Delete Tidewater Press?**, which says the tenant's data and users go for good. Confirm it is you in **Your password**, or **Authentication code** with two-factor authentication, and choose **Delete**. The dialog says its stored files stay in your storage backend, but the engine removes them once the delete commits. | Super admin |
| Pager | Turns the pages of the list. | Super admin |

**Delete** in the dialog stays off while the confirmation field is empty. A
wrong answer keeps the dialog open with its reason under the field, such as
**That password is not right.**

A disabled tenant keeps its data. The engine no longer serves it to a
public request and refuses it as a target for a super admin's request.

The **New tenant** and **Edit** drawers hold these fields:

| Field | What it holds |
|---|---|
| **Slug** | The tenant's short name, such as `acme_corp`. Use lowercase letters, digits and underscores, start with a letter, and keep it to 63 characters. It cannot change later, so **Edit** shows it grayed out. |
| **Display name** | The name the console shows. Required. |
| **Plan** | A label saved with the tenant. Empty means `free`. The engine keeps no list of plans, so type any label. |
| **Cancel** | Closes the drawer without saving. |
| **Create** or **Save** | Creates the tenant, or saves the edit. The page confirms with **Tidewater Press created.** or **Tidewater Press saved.** |

To do a task here, see [Create and manage tenants](../features/tenants.md#create-and-manage-tenants)
and [Archive, restore and delete](../features/tenants.md#archive-restore-and-delete).

## A tenant's page

Choose a tenant's name on **Tenants**. Only a super admin can open it. The
page title is the tenant's name, and **Tenants** above it goes back to the
list.

![The Kestrel Studio page with the Archive button, Available to this tenant listing every feature but ab-testing, and two members.](images/console-tenants-tenant.png)

The top lists the tenant's **Slug**, **Plan**, **Status** and **Created**
date. **Status** reads **Enabled**, **Disabled** or **Archived**.

| Control | What it does | Who can use it |
|---|---|---|
| **Archive** | Asks **Archive Kestrel Studio?** The tenant stays readable, but every change to it is refused. **Status** then reads **Archived**. | Super admin |
| **Restore** | Replaces **Archive** on an archived tenant. It makes the tenant writable again without asking. | Super admin |

### Features

**Available to this tenant** lists every feature this tenant may use. Each
one shows as a chip with a remove button, and the arrow opens a searchable
list of the rest.

| Control | What it does | Who can use it |
|---|---|---|
| **Available to this tenant** | Choose a feature to give it back, or remove its chip to withhold it from this tenant only. The tenant's requests to that feature are refused, and its screens leave the console. | Super admin |
| **Save** | Saves the list. The page confirms **Features saved. They apply from the tenant's next request.** | Super admin |

The license stays the ceiling, so the list offers only what this install
runs. See [Choose what each tenant may use](../features/tenants.md#choose-what-each-tenant-may-use).

### Members

The **Members** table lists every account that can work in this tenant:

- **Account** is the email address, with a **Disabled** badge on a disabled
  account.
- **Roles here** lists the account's roles in this tenant.
- **Access** reads **Home tenant** for an account created in this tenant,
  or **Membership** for an account from another tenant.

| Control | What it does | Who can use it |
|---|---|---|
| **New member** | Opens the **New member** drawer. | Super admin |
| Pencil (**Edit roles**) | Opens **Roles for** the account. On a home row, the roles you save replace the account's own roles in its home tenant. | Super admin |
| Trash can (**Remove**) | Asks **Remove ellis.marrow@example.com from Kestrel Studio?** and removes the membership. The account keeps its home tenant. Its open sessions here end at their next refresh. A home row has no trash can. | Super admin |
| Pager | Turns the pages of members, 50 to a page. | Super admin |

A super admin's home row is not changed here. Its pencil is grayed out,
and the row says **A super admin's home roles are managed on the Users
page.** A super admin's home row can also lack the super admin role. The
account then signs in here without it, and a yellow notice names the
account.

The **New member** drawer holds these fields:

| Field | What it holds |
|---|---|
| **Account email** | An account that already exists, in any tenant. It keeps its home tenant and gains this one. |
| **Roles in this tenant** | **viewer**, **editor** and **admin**. **viewer** starts ticked. |
| **Cancel** | Closes the drawer. |
| **Create** or **Save** | Adds the member, or saves the roles. |

To do a task here, see [Give an account more than one tenant](../features/tenants.md#give-an-account-more-than-one-tenant).

## Quotas and usage

**Operations** > **Quotas and usage**. A super admin sees every tenant and
can change quotas. An admin sees only their own tenant, and the page says
**Your role can view this tenant's quota and requests. Only a super admin
can set a quota or review a request.**

![Quotas and usage with one quota on kestrel_studio that blocks when exceeded, usage for three tenants, and one request for more with its approve and deny buttons.](images/console-tenants-usage.png)

Three counts sit at the top: **Quotas set**, **Tenants blocked** and
**Requests waiting**. A yellow notice counts the quotas that have a limit
but never block, because one of the two switches is off. Three tables
follow.

**Usage this month** shows each tenant's **API calls**, **Storage** and
**Bandwidth** so far this month. API calls and bandwidth count only
requests made with an API key, not a signed-in session.

**Quotas** shows each quota's limits and how much of each is used:

- A limit shows the share used, such as **0%**, with the amount below it.
- **Unchecked** means that limit is 0, so nothing is counted against it.
- A **Blocked** badge beside the tenant means the engine has stopped it.
- **Enforcement** reads **Blocks when exceeded**, **Hard limit, but does
  not block**, **Reported only, never blocks** or **No limit set**.

**Requests for more** lists what tenants have asked for. Each row shows the
tenant and who asked, the new limits, the reason and when it was raised.

| Control | What it does | Who can use it |
|---|---|---|
| **New quota** | Opens the **New quota** drawer. | Super admin |
| Search box | Filters the quotas by tenant. **Clear search** appears when nothing matches. | Super admin |
| Pencil (**Edit the quota**) | Opens **Quota for** the tenant. | Super admin |
| Pager | Turns the pages of quotas. | Super admin |
| Check mark (**Approve the request**) | Asks **Approve more quota for kestrel_studio?**, then raises the tenant's limits to what it asked for. The page confirms **Request approved.** | Super admin, `usage-pro` |
| Cross (**Deny the request**) | Denies the request without asking. The page confirms **Request denied.** | Super admin |

The quota drawer holds these fields:

| Field | What it holds | License |
|---|---|---|
| **Tenant** | The tenant's slug. Only a new quota asks for it. | |
| **API calls a month** | The request limit. 0 means no limit. | `usage-pro` above 0 |
| **Storage (GB)** | The storage limit. 0 means no limit. | `usage-pro` above 0 |
| **Bandwidth a month (GB)** | The bandwidth limit. 0 means no limit. | `usage-pro` above 0 |
| **Hard limit** | Off by default. When off, the limits are only reported. | `usage-pro` to turn on |
| **Block the tenant past a limit** | Off by default. With **Hard limit** also on, the tenant is blocked once it stays over a limit. | `usage-pro` to turn on |
| **Grace period (hours)** | How long a tenant may stay over before the block. Starts at 24. | |
| **Warn at 80%**, **Warn at 90%** | On by default. They add a warning header to the tenant's responses at that share. | |
| **Delete** | On an existing quota only. It asks **Delete the quota for kestrel_studio?** The tenant can then use as much as it likes, and any block is lifted. | |
| **Cancel** | Closes the drawer. | |
| **Create** or **Save** | Saves the quota. The page confirms **Quota saved for kestrel_studio.** | |

Without `usage-pro`, the first refused save tells you which license
feature it needs. The paid fields and **Approve** then stay grayed out. You
can still lower a limit to 0, turn enforcement off or deny a request.

To do a task here, see [Set a quota](../features/tenant-quotas.md#set-a-quota)
and [Review requests for more](../features/tenant-quotas.md#review-requests-for-more).

## Tenant costs

**Operations** > **Tenant costs**, or **Tenant costs** on **Tenants**. An
admin and a super admin can open it. The page carries a **Beta** badge, and
it shows the tenant you are signed in to.

Three tabs sit under the title: **This month**, **Budgets** and **Prices**.

**This month** shows **Spend so far** with three counts beside it:
**Budgets at risk**, **Open anomalies** and **Could save**. **By resource**
splits the spend into **Database**, **Storage**, **Bandwidth**, **Compute**
and **AI**. The line below it says how many cost lines the figures come
from. Costs are updated every hour from the usage and AI meters. A budget
near or past a threshold is listed under the panel.

| Control | What it does | Who can use it |
|---|---|---|
| **Update costs** | Reads the meters now rather than on the hour. The page reports **Costs updated**, with a line such as **3 cost lines written, 0 budget events published, 0 anomalies opened.** | Admin, super admin |
| **This month**, **Budgets**, **Prices** | Switch between the three tabs. | Admin, super admin |

## Budgets

**Operations** > **Tenant costs** > **Budgets**. An admin and a super admin
can open it.

![The Budgets tab of Tenant costs with one budget, Studio cap, for every resource at 500.00 USD a month, alerts at 50%, 80% and 100%, and its delete button.](images/console-tenants-budgets.png)

The table lists each budget with its **Name**, **Resource**, **Period**,
**Amount**, **Spend** in its window so far, **Window** and the thresholds
under **Alerts at**.

| Control | What it does | Who can use it |
|---|---|---|
| **New budget** | Opens the **New budget** drawer. | Admin, super admin |
| Trash can (**Delete** a budget) | Asks **Delete budget Studio cap?** and deletes it with its threshold history. The page confirms **Budget Studio cap deleted.** | Admin, super admin |

The **New budget** drawer holds these fields:

| Field | What it holds |
|---|---|
| **Name** | A name for the budget. Required. |
| **Amount** | A decimal amount in the currency beside it. Required. |
| **Currency** | A currency code. Starts at `USD`. |
| **Period** | **Monthly**, **Quarterly** or **Annual**. Starts at **Monthly**. |
| **Resource** | **Every resource**, or one of **Database**, **Storage**, **Bandwidth**, **Compute** and **AI**. |
| **First day**, **Last day** | The budget's window. They start at the first and last day of this month, and choosing **Quarterly** or **Annual** does not change them, so set both days yourself. |
| **Alert thresholds** | Percentages of the amount, comma separated. Starts at `50, 80, 100`. Each one publishes the `cost.budget.exceeded` event once per window. |
| **Cancel** | Closes the drawer. |
| **Create** | Saves the budget. The page confirms **Budgets saved.** |

To do a task here, see [Tenant costs](../features/tenants.md#tenant-costs).

## Prices

**Operations** > **Tenant costs** > **Prices**. An admin and a super admin
can open it.

![The Prices tab with five cards. Storage carries the Set by this tenant badge at 0.020 USD per 1073741824 bytes, with Use default beside Save. The other four read Default.](images/console-tenants-prices.png)

One card per resource sets what a block of units costs this tenant. Its
badge reads **Default** until the tenant sets its own price, and then
**Set by this tenant**. The built-in figures are placeholders, so replace
them with your own. A price of 0 for AI uses the AI feature's own estimate
per call.

| Control | What it does | Who can use it |
|---|---|---|
| **Price** | What one block of units costs, as a decimal. | Admin, super admin |
| **Per units** | How many units the price covers. The hint names the unit: units for **Database**, bytes held per month for **Storage**, bytes transferred for **Bandwidth**, requests for **Compute** and tokens for **AI**. | Admin, super admin |
| **Currency** | The currency code of the price. | Admin, super admin |
| **Save** | Saves this card's price for the tenant. The page confirms **Price saved.**, and the card shows when it was set. | Admin, super admin |
| **Use default** | Appears only on a price the tenant set. It removes that price, and the card goes back to **Default**. | Admin, super admin |

The default prices are in [Tenant costs](../features/tenants.md#tenant-costs).
