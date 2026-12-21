---
title: "22. Tenants and costs"
description: "Give a partner agency a tenant of its own, choose what it may use and who works in it, read what each tenant used, cap it with a quota, and track what the usage costs."
sidebar:
  order: 22
covers:
  console:
    - "/admin/tenants"
    - "/admin/tenants/[id]"
    - "/admin/tenants/usage"
    - "/admin/tenants/costs"
    - "/admin/tenants/costs/budgets"
    - "/admin/tenants/costs/prices"
  api:
    - "GET /api/admin/tenants/provisioning"
    - "POST /api/admin/tenants"
    - "PUT /api/admin/tenant-features/{tenant}"
    - "PUT /api/admin/users/{id}/memberships"
    - "POST /api/admin/tenants/{id}/archive"
    - "POST /api/admin/tenants/{id}/restore"
    - "GET /api/admin/usage/tenant/{id}"
    - "PUT /api/admin/quotas/{tenantID}"
    - "POST /api/admin/cost-monitor/aggregate"
    - "GET /api/admin/cost-monitor/dashboard"
    - "POST /api/admin/cost-monitor/budgets"
    - "PUT /api/admin/cost-monitor/prices/{resource_type}"
verified:
  engine: v0.68.0
  console: v0.34.0
---

A tenant is a separate set of content, users and settings on one install. In this lesson a
partner agency gets a tenant of its own for its trips. Then you see what every tenant uses and
what that costs.

Sign in as a super admin. The API steps need the session token from [lesson 1](run-lyeve.md)'s
sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again when a call answers `401`.
[Lesson 21](ai.md) is the one before this.

Each section starts with what it needs. A free install runs one tenant, `default`. It opens
every screen in this lesson, but it cannot create a tenant or raise a quota.

The screens sit under **Operations** in the sidebar: **Tenants**, **Quotas and usage** and
**Tenant costs**.

## See the tenants on this install

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open **Operations** > **Tenants**. Only a super admin sees this entry. Each row shows a tenant's
**Slug**, **Name**, **Plan**, **Status** and **Created** date. The buttons at the end of a row
edit, disable or delete the tenant. The search box finds a tenant by slug, name or plan, and
**All**, **Enabled** and **Disabled** filter by status.

</div>
<div data-path="api">

Ask whether this install may create tenants:

```bash
curl http://localhost:3001/api/admin/tenants/provisioning \
  -H "Authorization: Bearer $TOKEN"
```

A licensed install answers `{"enabled":true}`, and a free one `{"enabled":false}`.

</div>
</div>

On a free install the page says **No tenants yet** and has no **New tenant** button. Above the
list, a **Tenant provisioning** card says your license does not include creating tenants. Your
content lives in the install's built-in tenant, which the list does not show.

![The Tenants page on a free install, with no tenants listed and the tenant provisioning card that says the license does not include creating tenants.](./images/tenants-and-costs-tenants-free.png)

## Create a tenant for a partner agency

> **Requires** a license with the `multitenant-provisioning` feature. See [pricing](https://lyeve.com/pricing/).

<div class="paths">
<div data-path="console">

1. On **Tenants**, choose **New tenant**.
2. Enter `partner_agency` in **Slug** and `Partner agency` in **Display name**.
3. Leave **Plan** empty. The tenant is then saved with the plan `free`.
4. Choose **Create**. The console says "Partner agency created." and the tenant joins the
   list.

A slug takes lowercase letters, digits and underscores, and starts with a letter. It holds at
most 63 characters and cannot change later.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/tenants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "partner_agency", "name": "Partner agency"}'
```

The answer is `201` with the tenant, `"plan":"free"` and `"archived":false`. Copy its `id`
into `TENANT_ID`. A slug that exists already is refused with `409` and
`tenant slug already exists`.

</div>
</div>

![Opening New tenant, entering the slug partner_agency and the display name, and creating it.](./media/tenants-and-costs-new-tenant.mp4)

![The Tenants page on a licensed install, with the New tenant button and the partner_agency tenant on the free plan, enabled.](./images/tenants-and-costs-tenants-licensed.png)

The new tenant starts empty and does not see the `default` tenant's `trip` content type.
[Run more than one tenant](../features/tenants.md#run-more-than-one-tenant)
says how a request picks its tenant.

## Choose what the tenant may use

> **Included free** on every install.

Withholding a feature from one tenant leaves the rest of the install as it was. Here the partner
agency gets no AI.

<div class="paths">
<div data-path="console">

1. On **Tenants**, choose the tenant's name, `Partner agency`. Its page opens.
2. Under **Features**, remove `ai` from **Available to this tenant**.
3. Choose **Save**. The page says "Features saved. They apply from the tenant's next
   request."

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/tenant-features/partner_agency \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"withheld": ["ai"]}'
```

The answer lists `withheld`, here `["ai"]`, and `known`, every feature name the install can
withhold.

</div>
</div>

A request in that tenant to a withheld feature is refused with `403` and "This feature is not
available to this tenant." The feature's screens leave that tenant's console. Only features
this install runs can be turned on.

## Add a member

> **Included free** on every install.

An account belongs to the tenant it was created in. A membership gives it roles in another one.
Here `sam@example.com` from [lesson 16](users-and-roles.md) gets to edit in the partner agency.

<div class="paths">
<div data-path="console">

1. On the tenant's page, under **Members**, choose **New member**.
2. Enter `sam@example.com` in **Account email**. The account must exist already.
3. Under **Roles in this tenant**, tick **editor** and untick **viewer**.
4. Choose **Create**. The account is listed with **editor** under **Roles here** and
   **Membership** under **Access**.

</div>
<div data-path="api">

Copy the account's `id` from `GET /api/admin/users` into `USER_ID`, then:

```bash
curl -X PUT http://localhost:3001/api/admin/users/$USER_ID/memberships \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "partner_agency", "roles": ["editor"]}'
```

The answer is `{"tenant_id":"partner_agency","roles":["editor"],"home":false}`.

</div>
</div>

![Opening New member on the tenant's page, entering an account, choosing editor and creating the membership.](./media/tenants-and-costs-new-member.mp4)

![The Partner agency page, with ai left out of the features available to the tenant and sam@example.com listed as an editor through a membership.](./images/tenants-and-costs-tenant.png)

A free install holds up to three admin seats, so a membership with the `admin` role can be
refused there. [Give an account more than one tenant](../features/tenants.md#give-an-account-more-than-one-tenant)
says how the account then signs in to the tenant.

## Archive and restore a tenant

> **Included free** on every install.

Archiving makes a tenant read-only and keeps its data.

<div class="paths">
<div data-path="console">

1. On the tenant's page, choose **Archive**.
2. The dialog asks **Archive Partner agency?** and says the tenant stays readable. Choose
   **Archive**. The tenant's **Status** reads **Archived**.
3. Choose **Restore** to make it writable again. It asks nothing, and **Status** reads
   **Enabled**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/tenants/$TENANT_ID/archive \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/tenants/$TENANT_ID/restore \
  -H "Authorization: Bearer $TOKEN"
```

Each answer is the tenant, with `"archived":true` after the first call and `"archived":false`
after the second.

</div>
</div>

While the tenant is archived, reads still work. A change in it is refused with `423` and
`tenant is archived - read-only`.

## Read usage and set a quota

> **Included free** on every install. Raising a limit and enforcing it need a license with the `usage-pro` feature. See [pricing](https://lyeve.com/pricing/).

Every tenant's API calls, storage and bandwidth are metered. A quota caps them.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **Quotas and usage**. The counts at the top say how many quotas are
   set, how many tenants are blocked and how many requests for more are waiting.
2. Read **Usage this month**. It lists each tenant's **API calls**, **Storage** and
   **Bandwidth**.
3. Choose **New quota** and enter `partner_agency` in **Tenant**.
4. Enter `100000` in **API calls a month**. `0` means no limit.
5. Turn on **Hard limit** to enforce the limits rather than only report them. Turn on
   **Block the tenant past a limit** to refuse its requests once it is over.
6. Keep **Grace period (hours)** at `24`, the time a tenant may stay over before the block.
   Keep **Warn at 80%** and **Warn at 90%** on.
7. Choose **Create**. The page says "Quota saved for partner_agency." The quota's row reads
   **Blocks when exceeded**.

**Requests for more** lists the higher limits tenants asked for, with buttons to approve or deny
each one.

</div>
<div data-path="api">

Read one tenant's usage for a month:

```bash
curl "http://localhost:3001/api/admin/usage/tenant/default?period=2026-12" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `api_calls`, `storage_bytes` and `bandwidth_bytes` for that month.

Set the quota:

```bash
curl -X PUT http://localhost:3001/api/admin/quotas/partner_agency \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"requests_limit": 100000, "is_hard_limit": true, "block_on_exceeded": true}'
```

The answer is the quota, with `"grace_period_hours":24` and both warnings on.

</div>
</div>

API calls and bandwidth count requests made with an API key only. Requests from a signed-in
session, like the console's, are not counted.

![Quotas and usage, with this month's usage for default and partner_agency, and the partner_agency quota that blocks when exceeded.](./images/tenants-and-costs-quota-licensed.png)

On a free install, **Create** is refused with "Your license does not include this. Nothing was
changed." The limit fields and the enforcement switches then turn off. A note says what still
works: lowering a limit to `0`, turning enforcement off and denying a request.

![The New quota form on a free install after Create, with the license note and the limit fields turned off.](./images/tenants-and-costs-quota-free.png)

## See what this month costs

> **Included free** on every install.

The cost ledger prices what the tenant you are signed in to uses: database, storage,
bandwidth, compute and AI. It reads the meters every hour. Admins open these screens too.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **Tenant costs**. The **This month** tab shows **Spend so far**,
   **Budgets at risk**, **Open anomalies** and **Could save**, then the split **By resource**.
2. Choose **Update costs** to read the meters now instead of waiting for the hour. The page
   says **Costs updated** and counts the cost lines it wrote.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cost-monitor/aggregate \
  -H "Authorization: Bearer $TOKEN"

curl http://localhost:3001/api/admin/cost-monitor/dashboard \
  -H "Authorization: Bearer $TOKEN"
```

The first answer counts `entries_saved`, `budget_events` and `anomalies`. The second holds
`total_cost_this_month` and `potential_savings`.

</div>
</div>

On a small install the spend stays near `0.00 USD`, because the built-in prices are small.

![The This month tab of Tenant costs after Update costs, with the spend so far and the split by resource.](./images/tenants-and-costs-this-month.png)

## Set a budget

> **Included free** on every install.

A budget publishes the `cost.budget.exceeded` event when spend crosses one of its thresholds,
so a [flow](../features/flows.md) can tell someone.

<div class="paths">
<div data-path="console">

1. On **Tenant costs**, choose the **Budgets** tab, then **New budget**.
2. Enter `Trips budget` in **Name** and `25.00` in **Amount**. Keep **USD** in **Currency** and
   **Monthly** in **Period**.
3. Leave **Resource** at **Every resource**. **First day** and **Last day** open at the current
   month's first and last day.
4. Keep the **Alert thresholds** at `50, 80, 100` and choose **Create**.

The page says "Budgets saved." The budget's row shows the amount, the spend so far, the window
and the thresholds.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cost-monitor/budgets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Trips budget", "period": "monthly", "amount": "25.00", "currency": "USD", "alert_thresholds": [50, 80, 100], "period_start": "2026-12-01T00:00:00Z", "period_end": "2027-01-01T00:00:00Z"}'
```

The answer is `201` with the budget and its `current_spend`.

</div>
</div>

![Opening New budget, entering a name, an amount and the month's window, and creating it.](./media/tenants-and-costs-new-budget.mp4)

## Set your own prices

> **Included free** on every install.

The built-in prices are placeholders, so replace them with what each resource costs you.

<div class="paths">
<div data-path="console">

1. On **Tenant costs**, choose the **Prices** tab. Each resource has a card marked **Default**
   or **Set by this tenant**.
2. On **Compute**, enter `2.00` in **Price**. Keep `1000000` in **Per units**, which counts
   requests, and `USD` in **Currency**.
3. Choose **Save**. The page says "Price saved." The card now reads **Set by this tenant**.

**Use default** on a card removes this tenant's price. A price of zero for AI uses the AI
estimate each call records.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/cost-monitor/prices/compute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"unit_price": "2.00", "per_units": 1000000, "currency": "USD"}'
```

The answer is the price with `"source":"tenant"`.

</div>
</div>

## Next

[23. Logs, errors and alerts](logs-and-errors.md) shows what the engine is doing and tells you
when it fails. For depth, read [Tenants](../features/tenants.md),
[Usage and quotas](../features/usage-and-quotas.md) and
[Tenant quotas](../features/tenant-quotas.md).
