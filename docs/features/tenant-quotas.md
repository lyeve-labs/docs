---
title: Tenant quotas
description: "Hold each tenant to a monthly request, storage and bandwidth limit, and block a tenant that goes past one. Approve requests for more."
sidebar:
  order: 75
capability_of: usage
covers:
  console: ["/admin/tenants/usage"]
  api:
    - "DELETE /api/admin/quotas/{tenantID}"
    - "DELETE /api/admin/tenants/{id}"
    - "GET /api/admin/quota-requests"
    - "GET /api/admin/quotas"
    - "GET /api/admin/quotas/{tenantID}"
    - "GET /api/v1/quotas/status"
    - "POST /api/admin/quota-requests/{id}/review"
    - "POST /api/admin/tenants"
    - "POST /api/v1/quota-requests"
    - "PUT /api/admin/quotas/{tenantID}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with usage metered, every quota enforced and increase requests filed. Setting a limit above 0, turning the hard limit or the block on, and approving an increase that does either need a license with the `usage-pro` feature. See [pricing](https://lyeve.com/pricing/).

A tenant quota caps what one tenant may use. It has three limits: requests
per month, media storage, and bandwidth per month. A soft quota only reports
use past a limit. A hard quota that blocks answers `429` to the tenant once it
stays past a limit. A tenant can read where it stands and ask for more. A super
admin approves or denies that request.

Setting a limit is what `usage-pro` adds. Every install can read quotas,
enforce the ones already stored, lift a block and handle increase requests.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **Protecting your instance from one heavy tenant.** A hard quota stops a
  tenant that runs through its monthly requests, so it cannot slow the others.
- **Selling plans to your own customers.** Give each tenant the request,
  storage and bandwidth allowance its plan includes.
- **Warning a tenant before it hits a wall.** Response headers flag 80% and 90%
  of a limit, and a client reads its own status.
- **Letting tenants ask for more.** A tenant files an increase request with a
  reason, and approving it applies the new limits at once.
:::

:::note[Use something else when]
- You want to cap one API key rather than a tenant.
  [API key request limits](api-key-request-limits.md) do that.
- You want to slow bursts per second or per minute.
  [Rate limiting](rate-limiting.md) does that.
:::

## How it works

Every request a tenant makes counts against its monthly request limit,
whether it carries an API key or a signed-in session. Two switches decide what
happens past a limit. **Hard limit** (`is_hard_limit`) makes the quota able to
block. **Block the tenant past a limit** (`block_on_exceeded`) turns the block
on. A quota blocks only with both on.

| Quota | What happens past a limit |
|---|---|
| None, or every limit `0` | Nothing. The tenant is unlimited. |
| Soft, or hard without the block | Responses carry `X-Quota-Exceeded: true`. Nothing is refused. |
| Hard, with the block | Responses carry `X-Quota-Exceeded: true` during the grace period. The grace period starts at the first request over a limit. Once it ends, the tenant is blocked, and every request answers `429` until the block lifts. |

A block lasts only as long as its cause. Raising or removing the limit lifts
it. So does usage falling back under the limit, such as the request count
resetting at the start of a month. Sending `unblock` lifts it by hand and also
sets the month's request count back to `0`.

The `/api/admin/quotas` routes stay open to a blocked tenant, so its admin can
still read the quota. Every other route answers `429`, the tenant's own status
route included. If a quota cannot be checked within two seconds, the request
goes through.

A quota is set over a tenant. A tenant admin reads its own quota and asks for
more, but never changes it. Only a super admin sets, removes or reviews. A
tenant admin who tries gets `403`, even for their own tenant.

## Try it

Run this on an install whose license carries `usage-pro` and
`multitenant-provisioning`. The second feature lets you create a test tenant,
which keeps the block away from your real traffic.

For the console steps, sign in to LyEve Console as a super admin. The API steps
need the super admin's token in `TOKEN`.
[Sign in](../getting-started/quickstart.md#3-sign-in) shows how to get one.
Steps 3 to 5 call the API on either path, so a console reader needs the token
too.

**1. Create a tenant to test on.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants** and choose **New tenant**.
2. Enter `quotatest` in **Slug** and `Quota test` in **Display name**.
3. Choose **Create**.

The page confirms **Quota test created.** and lists the tenant.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/tenants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "quotatest", "name": "Quota test"}'
```

The answer is `201` with the new tenant:

```json
{"id": "06e2a3d7-1f63-4eb0-9ff0-a2940452e95e", "slug": "quotatest", "name": "Quota test", "plan": "free", "enabled": true}
```

It also carries `archived` and the timestamps. Copy `id` into `TENANT_ID`
for step 6:

```bash
export TENANT_ID="<the id from the answer>"
```

</div>
</div>

**2. Give it a hard quota of five requests a month that blocks at once.**

A grace period of `0` hours blocks the tenant on its first request over the
limit. A new quota starts with 24 hours, which would let the tenant run on for
a day.

<div class="paths">
<div data-path="console">

1. Open **Operations > Quotas and usage** and choose **New quota**.
2. Enter `quotatest` in **Tenant** and `5` in **API calls a month**.
3. Turn on **Hard limit** and **Block the tenant past a limit**. A quota blocks only with
   both on.
4. Enter `0` in **Grace period (hours)**.
5. Choose **Create**.

The page confirms **Quota saved for quotatest.** The **Quotas** list shows
the `quotatest` row with **Blocks when exceeded** under **Enforcement**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/quotas/quotatest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"requests_limit": 5, "is_hard_limit": true, "block_on_exceeded": true, "grace_period_hours": 0}'
```

The answer is `200` with the quota:

```json
{"tenant_id": "quotatest", "requests_limit": 5, "is_hard_limit": true, "block_on_exceeded": true, "grace_period_hours": 0, "blocked_at": null, "exceeded_at": null}
```

It also carries `id`, the other limits, the warning switches and the
timestamps.

</div>
</div>

**3. Call the Content API seven times as that tenant.**

The `X-Tenant-ID` header makes a super admin's request run as the tenant it
names. Each call reads the tenant's own status, and each call counts:

```bash
for i in 1 2 3 4 5 6 7; do
  curl -s -o /dev/null -w "%{http_code} " http://localhost:3002/api/v1/quotas/status \
    -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: quotatest"
done
```

You see five `200` answers, then `429` twice:

```text
200 200 200 200 200 429 429
```

A blocked answer carries the header `X-Quota-Blocked: true` and this body:

```json
{"blocked_at": "2026-12-18T08:27:35.700292Z", "error": "quota exceeded - tenant is blocked", "requests_limit": 5, "requests_used": 5, "tenant": "quotatest"}
```

**4. Lift the block and the limit together.**

The console has no unblock control, so this step uses the API. Both changes
are free:

```bash
curl -X PUT http://localhost:3001/api/admin/quotas/quotatest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"unblock": true, "requests_limit": 0}'
```

The answer is the quota with `"requests_limit": 0` and `"blocked_at": null`.
The tenant is served again. Setting **API calls a month** to `0` in the
console's quota form also lifts this block, because its cause is gone.

**5. Ask for more as the tenant, then approve it.**

A tenant asks over the Content API. The console has no form for it:

```bash
curl -X POST http://localhost:3002/api/v1/quota-requests \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: quotatest" \
  -H "Content-Type: application/json" \
  -d '{"requests_limit": 100000, "reason": "Launch traffic in October"}'
```

The answer is `201` with the request:

```json
{"id": "49edce47-4e3f-4a8c-a2ed-490b0f8a17ab", "tenant_id": "quotatest", "requests_limit": 100000, "reason": "Launch traffic in October", "status": "pending"}
```

It also carries who asked, the other limits as `null` and the timestamps.
Copy `id` into `REQUEST_ID`:

```bash
export REQUEST_ID="<the id from the answer>"
```

Then approve it as the super admin:

<div class="paths">
<div data-path="console">

1. Open **Operations > Quotas and usage**.
2. Under **Requests for more**, choose the approve button (the check mark) on
   the `quotatest` row.
3. Choose **Approve** in **Approve more quota for quotatest?**.

The page confirms **Request approved.**, and the request leaves the list.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/quota-requests/$REQUEST_ID/review \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "approved"}'
```

The answer is `200` with the request, now `"status": "approved"` with
`reviewed_by` and `reviewed_at` filled in.

</div>
</div>

The quota now reads `"requests_limit": 100000`.

**6. Delete the test tenant.** Its quota and requests go with it.

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants**.
2. Choose the delete button on the `quotatest` row.
3. Choose **Delete** in **Delete Quota test?**.

The page confirms **Quota test deleted.**

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/tenants/$TENANT_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If
your account has two-factor authentication, send the current code from your
authenticator app as `mfa_code` instead. The answer is `204` with no body.

</div>
</div>

:::caution[A lone extra tenant takes anonymous requests]
An install started without `MULTI_TENANT=true` keeps its `default` tenant
without a tenant record. While a tenant you create is the only one with a
record, requests that carry no credential are served as that tenant instead of
`default`. Public Content API reads are such requests. Delete the test tenant
as soon as you finish.
:::

## Set a quota

<div class="paths">
<div data-path="console">

On **Operations > Quotas and usage**, **New quota** sets a quota on a tenant by
its slug. The edit button on a row opens the same form for that tenant:

- **API calls a month**, **Storage (GB)** and **Bandwidth a month (GB)**. `0`
  leaves that limit unchecked. One GB here is 1,073,741,824 bytes.
- **Hard limit** and **Block the tenant past a limit**. A quota blocks only
  with both on. The **Enforcement** column says what each quota does:
  **Blocks when exceeded**, **Hard limit, but does not block**, **Reported
  only, never blocks** or **No limit set**.
- **Grace period (hours)**. A new quota opens at 24 hours, and a blank field
  saves 24. A `0` blocks the tenant the moment it passes a hard limit.
- **Warn at 80%** and **Warn at 90%** send the warning headers.

**Delete** in the edit form removes the quota, which also lifts any block.

**Usage this month**, above the quotas, lists the API calls, storage and
bandwidth of every tenant, with or without a quota. Its **API calls** and
**Bandwidth** columns count only requests made with an API key, as the page
says. A request limit counts every request the tenant makes.

</div>
<div data-path="api">

`PUT /api/admin/quotas/{tenantID}` creates or changes a quota. `{tenantID}` is
the tenant's slug. Fields you leave out keep their value. The answer is the
full quota: `id`, `tenant_id`, every field below except `unblock`,
`blocked_at`, `exceeded_at` and the timestamps. `exceeded_at` is when the
grace period started, and `null` while the tenant is under its limits.

`DELETE /api/admin/quotas/{tenantID}` removes the quota and answers `204`.

</div>
</div>

![The quota form for the default tenant with 50000 API calls a month, 1 GB of storage and 10 GB of bandwidth a month, Hard limit and blocking off, a grace period of 24 hours, and both warnings on.](images/tenant-quotas.png)

| Field | Meaning | Default |
|---|---|---|
| `requests_limit` | Requests per month. `0` is unlimited. | `0` |
| `storage_bytes_limit` | Media storage in bytes. `0` is unlimited. | `0` |
| `bandwidth_bytes_limit` | Bandwidth per month in bytes. `0` is unlimited. | `0` |
| `is_hard_limit` | Whether the quota can block. | `false` |
| `block_on_exceeded` | Block the tenant once a limit is passed. Takes effect only with `is_hard_limit`. | `false` |
| `warn_at_pct_80`, `warn_at_pct_90` | Send the warning headers at 80% and 90%. | `true` |
| `grace_period_hours` | How long a tenant past a hard limit is served, with `X-Quota-Exceeded`, before it is blocked. | `24` |
| `unblock` | Send `true` to clear a block and reset the month's request count. | |

| Write | Needs `usage-pro` |
|---|---|
| Set a requests, storage or bandwidth limit to a new value above `0` | Yes |
| Turn `is_hard_limit` or `block_on_exceeded` on | Yes |
| Approve an increase request that does either | Yes |
| Read quotas, increase requests and a tenant's own status | No |
| File an increase request, or deny one | No |
| Delete a quota, clear a limit to `0`, turn the hard limit or the block off | No |
| Lift a block with `unblock` | No |
| Change the warning thresholds or the grace period | No |
| Send back the values a quota already holds | No |

## Review requests for more

<div class="paths">
<div data-path="console">

**Requests for more** on **Operations > Quotas and usage** lists the pending
requests with the tenant, who asked, the limits asked for and the reason. A
super admin sees every tenant's requests, and a tenant admin sees only their
own tenant's.

The approve button on a row asks to confirm, such as **Approve more quota for
quotatest?**. **Approve** raises the limits to what the tenant asked for. The
deny button beside it denies the request without asking.

</div>
<div data-path="api">

`GET /api/admin/quota-requests?status=pending` lists the pending requests:
every tenant's for a super admin, and the caller's own tenant's for a tenant
admin. Review one by its `id` with `{"status": "approved"}` or
`{"status": "denied"}`:

```bash
curl -X POST http://localhost:3001/api/admin/quota-requests/$REQUEST_ID/review \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "denied"}'
```

The answer is `200` with the request and its new `status`.

</div>
</div>

## What a client sees

A tenant with a quota gets these headers on each response:

| Header | When |
|---|---|
| `X-Quota-Requests-Used`, `X-Quota-Requests-Limit`, `X-Quota-Requests-Pct` | Always. |
| `X-Quota-Storage-Used`, `-Limit`, `-Pct` | A storage limit is set. |
| `X-Quota-Bandwidth-Used`, `-Limit`, `-Pct` | A bandwidth limit is set. |
| `X-Quota-Warning-80`, `X-Quota-Warning-90` | Any limit has reached that share, and its warning is on. |
| `X-Quota-Exceeded` | A limit is passed but the tenant is not blocked. |
| `X-Quota-Blocked` | The tenant is blocked. The answer is `429`. |

`GET /api/v1/quotas/status` answers any signed-in user with their tenant's
usage and state. A new install gives the `default` tenant an unlimited quota. Its answer looks
like this, with the counts used so far:

```json
{
  "tenant_id": "default",
  "requests_used": 0,
  "requests_limit": 0,
  "requests_pct": 0,
  "storage_bytes_used": 0,
  "storage_bytes_limit": 0,
  "storage_bytes_pct": 0,
  "bandwidth_bytes_used": 0,
  "bandwidth_bytes_limit": 0,
  "bandwidth_bytes_pct": 0,
  "is_blocked": false,
  "is_warning_80": false,
  "is_warning_90": false,
  "is_exceeded": false,
  "is_hard_limit": false,
  "grace_period_hours": 24
}
```

A tenant with no quota at all gets
`{"message": "no quota defined: unlimited"}` instead.

## Check a quota in a flow

The `usage.quota_check` node reads where the run's tenant stands without using
up any quota. It is free. Its one optional setting, `dimension`, is `any` (the
default), `requests`, `storage` or `bandwidth`. The output carries:

- `ok`: true while the tenant is not blocked and the chosen dimension is under
  its limit.
- `remaining`: what is left in that dimension, or null when unlimited. For
  `any`, the limit closest to running out.
- `blocked`, `exceeded`, `warning_80` and `warning_90`.
- `used`, `limit`, `remaining`, `pct` and `unlimited` for each of `requests`,
  `storage` and `bandwidth`.

If the node's id is `check`, branch on `{{ nodes.check.output.ok }}` before
the work. See [flows](flows.md).

## If the license lapses

Every quota you stored keeps being enforced. A tenant past a hard limit still
gets `429`, so a lapse never lifts a limit you set. You can still clear a limit
to `0`, lift a block or delete the quota. Setting a new limit needs `usage-pro`
again.

## Routes

A tenant admin who names another tenant gets `403` with
`cross-tenant access not allowed`. A super admin may name any tenant. Deleting
a tenant deletes its quota and increase requests.

<details>
<summary>Quota and increase request routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/quotas` | Admin | Every tenant's quota for a super admin, and the caller's own tenant's for a tenant admin, with `limit` and `offset`. `q` keeps the quotas whose tenant contains it, without regard to case. A `q` over 200 characters answers `400`. |
| `GET` | `/api/admin/quotas/{tenantID}` | Admin | One tenant's quota. |
| `PUT` | `/api/admin/quotas/{tenantID}` | Super admin | Create or change a quota. |
| `DELETE` | `/api/admin/quotas/{tenantID}` | Super admin | Remove a quota, which makes the tenant unlimited. |
| `GET` | `/api/v1/quotas/status` | Signed in | The caller's tenant's usage and state. |
| `POST` | `/api/v1/quota-requests` | Signed in | Ask for higher limits for the caller's tenant: `requests_limit`, `storage_bytes_limit`, `bandwidth_bytes_limit` and a required `reason`. |
| `GET` | `/api/admin/quota-requests` | Admin | Every tenant's increase requests for a super admin, and the caller's own tenant's for a tenant admin, optionally `?status=pending`, `approved` or `denied`. |
| `POST` | `/api/admin/quota-requests/{id}/review` | Super admin | Approve or deny a request: `{"status": "approved"}` or `"denied"`. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `reason is required` | An increase request with no reason. |
| `400` | `status must be 'approved' or 'denied'` | Bad review status. |
| `400` | `q is longer than 200 characters` | A quota list search over 200 characters. |
| `402` | `payment_required`, naming `feature:usage-pro` | The write sets a new limit or turns a block on without `usage-pro`. Nothing is stored. |
| `403` | `cross-tenant access not allowed` | A tenant admin named another tenant. |
| `403` | `insufficient permissions` or `super_admin required` | A caller without `super_admin` set, removed or reviewed a quota. |
| `404` | `quota not found` or `quota request not found` | Unknown tenant or request id. |
| `429` | `quota exceeded - tenant is blocked` | The tenant is past a hard limit. |

## Related

- [Usage and quotas](usage-and-quotas.md): the metering behind every quota, and
  billing snapshots.
- [API key request limits](api-key-request-limits.md): a monthly limit on one
  key.
- [Tenants](tenants.md): create and manage the tenants quotas apply to.
- [Rate limiting](rate-limiting.md): limits per second and per minute.
