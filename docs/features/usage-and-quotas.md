---
title: Usage and quotas
description: Meter API traffic per key and per tenant, and read each tenant's usage. Write monthly snapshots and export usage for billing.
sidebar:
  order: 76
covers:
  console: ["/admin/tenants/usage"]
  api: ["GET /api/admin/usage/api-key/{id}", "GET /api/admin/usage/api-keys", "GET /api/admin/usage/export", "GET /api/admin/usage/snapshots/{id}", "GET /api/admin/usage/tenant/{id}", "GET /api/admin/usage/tenants", "POST /api/admin/usage/snapshot"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. Setting a tenant's quota limits, or turning a hard limit or blocking on, needs a license with the `usage-pro` feature. See [pricing](https://lyeve.com/pricing/).

Usage and quotas counts what each tenant and each API key uses, and keeps
monthly records you can bill from. It also enforces the limits you put on a
tenant or a key. Metering, every read, snapshots and exports are free.

A tenant is one customer's separate space on the install. Every install has
a tenant named `default`.

:::tip[Best for]
- **Billing tenants for what they use.** One snapshot per tenant per month, and
  an export of every tenant as JSON or CSV.
- **Finding the heavy keys.** Each API key's requests and bytes for any month.
- **Seeing where a tenant stands.** API calls and bandwidth for the current
  month or any earlier one, and the storage, entries and media files it holds
  now.
- **Holding tenants and keys to limits.** The counts here are what
  [tenant quotas](tenant-quotas.md) and
  [API key request limits](api-key-request-limits.md) enforce.
:::

:::note[Use something else when]
- You want to slow down bursts per second or per minute rather than cap a
  month. [Rate limiting](rate-limiting.md) does that.
- You want request counts, errors and latency by endpoint.
  [API analytics](api-analytics.md) breaks them down by hour.
:::

## How it works

| Part | What it does |
|---|---|
| **Metering** | Counts requests and bytes for each API key per calendar month (UTC). For each tenant it also reports API calls, bandwidth, storage, content entries and media files. |
| **Snapshots** | Stores each tenant's usage for one month, for billing. |
| **Tenant quotas** | Hold a tenant to monthly request, storage and bandwidth limits. Setting a limit needs `usage-pro`. See [Tenant quotas](tenant-quotas.md). |
| **Per-key limits** | Hold one API key to an hourly, daily or monthly request count. Setting one needs `apikey-pro`. See [API key request limits](api-key-request-limits.md). |

API calls and bandwidth are counted per month. Storage, content entries and
media files are what the tenant holds when you read them, whichever month you
ask for.

Every quota and key limit already stored is enforced on every install, even
after a license lapses. Removing a limit, lifting a block, filing an increase
request and denying one stay free. Approving a request that raises a limit
needs `usage-pro`.

## In the console

Open **Operations > Quotas and usage**. A super admin sees every tenant, and
an admin sees their own tenant. The page has three tables:

- **Usage this month** lists each tenant's API calls, storage and bandwidth,
  whether or not it has a quota.
- **Quotas** lists each tenant that has a quota, with the share of each limit
  it has used and whether the quota blocks.
- **Requests for more** lists the increases tenants have asked for that
  still wait for an answer.

API calls and bandwidth on this page count requests made with an API key
only. Requests from a signed-in session are not counted. The page has no
snapshot or export, so take those through the API below. Setting a quota is
on [Tenant quotas](tenant-quotas.md#set-a-quota).

![The Quotas and usage page. Usage this month lists two tenants. The default tenant's quota reads Reported only, never blocks, and one request is waiting.](images/usage-and-quotas.png)

## Try it

In the console steps you are signed in as a super admin, an account with the
`super_admin` role. The first account you create on an install has it. For
the API steps, put a super admin's token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Read every tenant's usage this month.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Quotas and usage**.
2. Read the **Usage this month** table. Each row is one tenant, with its
   **API calls**, **Storage** and **Bandwidth** this month, such as **72**,
   **1.2 MB** and **70.0 KB**.

A tenant with no quota is listed there too. The **Quotas** table below shows
the same tenant again only once it has a quota.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/usage/tenants?period=2026-12" \
  -H "Authorization: Bearer $TOKEN"
```

`period` is the month as `YYYY-MM`, in UTC. Leave it out to read the current
month.

```json
[
  {"tenant_id": "default", "billing_period": "2026-12", "api_calls": 72, "storage_bytes": 1266752, "bandwidth_bytes": 71705, "content_count": 45, "media_count": 9, "requests_used": 27989},
  {"tenant_id": "northwind", "billing_period": "2026-12", "api_calls": 0, "storage_bytes": 0, "bandwidth_bytes": 0, "content_count": 0, "media_count": 0, "requests_used": 0},
  {"tenant_id": "staging", "billing_period": "2026-12", "api_calls": 0, "storage_bytes": 0, "bandwidth_bytes": 0, "content_count": 0, "media_count": 0, "requests_used": 0}
]
```

Every tenant is listed, with zeros for one that has used nothing. A new
install lists only `default`.

</div>
</div>

Each row carries these counts:

- `api_calls` and `bandwidth_bytes` are the requests made with API keys this
  month, and the bytes they sent and received.
- `storage_bytes` is the size of the tenant's media files. `content_count`
  and `media_count` are how many entries and media files it holds now.
- `requests_used` is every request the tenant's quota counted this month,
  signed-in ones included. The request limit is enforced against this number.

The share in the **API calls** column of the console's **Quotas** table
compares `api_calls` with the request limit. The quota itself counts
`requests_used`, so a tenant whose users sign in can be closer to its limit
than that share shows.

**2. Write this month's snapshot for every tenant.** A snapshot is a stored
copy of a tenant's usage for one month, kept for billing. Console 0.35.0 has
no button for it, so use the API.

```bash
curl -X POST "http://localhost:3001/api/admin/usage/snapshot?period=2026-12" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"snapshots_created":3}
```

`snapshots_created` is the number of tenants written. Running it again for
the same month replaces that month's snapshots rather than adding more.

**3. Read one tenant's snapshots.** Name the tenant in the path, here
`default`.

```bash
curl "http://localhost:3001/api/admin/usage/snapshots/default" \
  -H "Authorization: Bearer $TOKEN"
```

```json
[{"id":"d2645752-739c-44ac-915f-59ac8d5586a7","tenant_id":"default","billing_period":"2026-12","api_calls":72,"storage_bytes":1266752,"bandwidth_bytes":71705,"content_count":45,"media_count":9,"snapshot_ts":"2026-12-19T07:38:54Z"}]
```

`snapshot_ts` is when the snapshot was written. Add
`?from=YYYY-MM&to=YYYY-MM` to read a range of months.

**4. Export every tenant's usage as CSV.** Console 0.35.0 has no export, so
use the API.

```bash
curl "http://localhost:3001/api/admin/usage/export?from=2026-12&to=2026-12&format=csv" \
  -H "Authorization: Bearer $TOKEN"
```

```text
tenant_id,billing_period,api_calls,storage_bytes,bandwidth_bytes,content_count,media_count
default,2026-12,72,1266752,71705,45,9
northwind,2026-12,0,0,0,0,0
staging,2026-12,0,0,0,0,0
```

`from` and `to` are the first and last month, both included. Each defaults
to the current month. Every tenant gets one row per month. Leave out
`format=csv` to get the same rows as JSON, which also carry `requests_used`.

## Read one tenant or one key

`GET /api/admin/usage/tenant/{id}?period=YYYY-MM` reads one tenant by its
name, such as `default`. It answers the fields of step 1 for that tenant. An
admin may read only their own tenant.

`GET /api/admin/usage/api-key/{id}?period=YYYY-MM` reads one key by the `id`
the API keys list shows for it:

```json
{"api_key_id":"fda0b253-148f-4d33-a422-0f05835f1d9a","tenant_id":"default","billing_period":"2026-12","requests":1,"bytes_in":0,"bytes_out":641}
```

`requests` counts the key's requests in the month. `bytes_in` is what the
requests sent, and `bytes_out` is what the answers returned. To read up to
500 keys at once, call `GET /api/admin/usage/api-keys?ids=<id>,<id>`. In the
console, **Access > API keys** shows each key's requests in its
**Usage (this month)** column.

A key read looks only in your own tenant. A super admin adds `?tenant=<name>`
to read another tenant's key. A key outside the tenant answers `404` with
`api key not found`.

The tenant read and the snapshots read answer for a tenant that holds
nothing yet, with zero counts and an empty list. An unknown tenant answers
`404` with `tenant not found`.

## Quotas and key limits

A tenant quota caps a tenant's requests, storage and bandwidth, warns at 80%
and 90%, and can block the tenant with `429`. Setting one needs `usage-pro`.
Reading quotas, the `/api/v1/quotas/status` route, filing an increase request
and the `usage.quota_check` flow node are free. All of it is on
[Tenant quotas](tenant-quotas.md).

A key's hourly, daily or monthly request limit answers `429` once the key
reaches it. Setting a first limit or raising one needs `apikey-pro`. See
[API key request limits](api-key-request-limits.md).

## Settings

There are no environment variables. Quotas are stored in the database. Usage
and quotas runs on every install. If you set `LYEVE_PLUGINS` to choose which
features start, include `usage` in it. Without it, nothing is metered and no
quota or key limit is enforced. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

Deleting a tenant deletes its snapshots, quota and increase requests.

## Routes

An admin who names another tenant gets `403` with
`cross-tenant access not allowed`. A super admin may name any tenant.

<details>
<summary>Usage routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/usage/tenant/{id}` | Admin | One tenant's usage for `?period=YYYY-MM`, default the current month. An admin may read only their own tenant. |
| `GET` | `/api/admin/usage/api-key/{id}` | Admin | One API key's usage for `?period=YYYY-MM`. A super admin may add `?tenant=`. |
| `GET` | `/api/admin/usage/api-keys` | Admin | Usage of up to 500 keys named in `?ids=`, for `?period=YYYY-MM`. A super admin may add `?tenant=`. |
| `GET` | `/api/admin/usage/tenants` | Super admin | Every tenant's usage for `?period=YYYY-MM`. |
| `GET` | `/api/admin/usage/snapshots/{id}` | Admin | A tenant's monthly snapshots, optionally `?from=YYYY-MM&to=YYYY-MM`. |
| `POST` | `/api/admin/usage/snapshot` | Super admin | Write the snapshot of `?period=YYYY-MM` for every tenant. |
| `GET` | `/api/admin/usage/export` | Super admin | Every tenant's usage over `?from=` and `?to=`, as `?format=json` (default) or `csv`. |

The quota and increase request routes are listed on
[Tenant quotas](tenant-quotas.md#routes).

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `period must be YYYY-MM` | Bad `period`. |
| `400` | `from/to must be YYYY-MM` or `from must not be after to` | Bad snapshot or export range. |
| `400` | `api key id must be a uuid` | The key id in the path is not a key id. |
| `403` | `cross-tenant access not allowed` | An admin named another tenant. |
| `404` | `tenant not found` or `api key not found` | Unknown id. |
| `429` | `quota exceeded - tenant is blocked` | The tenant is past a hard quota. See [Tenant quotas](tenant-quotas.md). |
| `429` | `monthly request limit (<n>) exceeded` | An API key passed its limit. `daily` or `hourly` replaces `monthly` for those limits. See [API key request limits](api-key-request-limits.md). |

## Related

- [Tenant quotas](tenant-quotas.md): request, storage and bandwidth limits per
  tenant.
- [API key request limits](api-key-request-limits.md): hourly, daily and
  monthly limits on one key.
- [API keys](api-keys.md): the keys that usage is metered by.
- [Analytics](analytics.md): daily figures per tenant.
