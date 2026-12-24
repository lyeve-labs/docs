---
title: Data residency
description: "Define data regions, assign each tenant to one and refuse writes that reach the wrong region. Report where every tenant's data lives."
sidebar:
  order: 22
covers:
  console: ["/admin/settings/residency"]
  api:
    - "DELETE /api/admin/regions/{id}"
    - "DELETE /api/admin/tenants/{id}/replication/{rid}"
    - "GET /api/admin/regions"
    - "GET /api/admin/regions/{id}"
    - "GET /api/admin/residency/report"
    - "GET /api/admin/tenants/{id}/migrations"
    - "GET /api/admin/tenants/{id}/migrations/{mid}"
    - "GET /api/admin/tenants/{id}/region"
    - "GET /api/admin/tenants/{id}/replication"
    - "GET /api/v1/regions"
    - "POST /api/admin/regions"
    - "POST /api/admin/tenants/{id}/migrate"
    - "POST /api/admin/tenants/{id}/region"
    - "POST /api/admin/tenants/{id}/replication"
    - "POST /api/v1/regions/nearest"
    - "PUT /api/admin/regions/{id}"
    - "PUT /api/admin/tenants/{id}/replication/{rid}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `data-residency` feature. See [pricing](https://lyeve.com/pricing/).

Data residency records where each tenant's data must live and holds every
engine to it. A region is a place you run an engine, such as `eu-west-1`. You
define your regions, assign each [tenant](tenants.md) to one, and start each
engine with the region it serves. A write from a tenant that belongs in
another region is refused, and the answer names the right region.

:::tip[Best for]
- **Contracts that keep data in one country.** Assign an EU customer to your EU
  region, and an engine in the US refuses that customer's writes.
- **A sign-up page that picks the closest region.** Two public routes list your
  regions and return the nearest one to a point, with no credentials.
- **Answering an auditor.** One report lists every region, every tenant's
  assignment and how many tenants have none.
- **Keeping a record of your recovery plan.** Note each tenant's replica region
  with its recovery targets, and planned moves between regions.
:::

## How enforcement works

An engine enforces residency when it starts with `INSTANCE_REGION` set to a
region's slug. It then checks every Content API write, which is any method
except `GET`, `HEAD` and `OPTIONS`:

| Tenant | Result |
|---|---|
| No region assigned | Writes anywhere. |
| Assigned to this engine's region | Writes as usual. |
| Assigned to another region | `421 Misdirected Request`. |
| Region cannot be read | `503` with `cannot determine the tenant's data region`. The write is never let through. |

A refused write from a tenant in `eu-west-1`, sent to an engine in
`us-east-1`, gets this answer:

```http
HTTP/1.1 421 Misdirected Request
Content-Type: text/plain; charset=utf-8
X-CMS-Region: us-east-1
X-CMS-Region-Target: eu-west-1
X-CMS-Region-Reason: data-residency-enforced

{"error":"write routed to wrong region","target_region":"eu-west-1"}
```

The body is JSON, although its `Content-Type` says plain text. Send the write
again to an engine in the region that `X-CMS-Region-Target` names.

- Reads are not checked, and neither is the Admin API.
- Writes over the [gRPC API](grpc-api.md) follow the same rule.
- Every response from either API carries `X-CMS-Region` with this engine's
  region, so a load balancer can route on it.
- Without `INSTANCE_REGION`, nothing is enforced and the header is not sent.

Residency decides where a tenant's writes land. It does not look at where a
client connects from.

Uploads follow the same assignment. A tenant's files go only to storage
providers in its region, and an upload whose region cannot be read answers
`503` rather than land elsewhere. See
[object storage](object-storage.md#keep-a-tenants-files-in-its-region).

## In the console

Open **Settings > Data residency**. Only a super admin sees regions and the
report there.

- **Where tenants are** shows four counts. **Regions** counts your regions,
  **Tenants** counts the tenants that have a region, **Replicated** counts the
  tenants with a replica, and **Not placed** counts the tenants with no region.
- Below the counts, one table lists how many tenants each region holds. A
  second lists each tenant with its region, its replica and when it was
  assigned.
- When a tenant has no region, an alert under the counts says how many.
- **Regions** lists every region with where it runs (**Runs on**) and its
  state: **Accepting tenants**, **Default for new tenants** or **Closed to new
  tenants**. Each row has an edit button and a delete button. See
  [Edit or delete a region](#edit-or-delete-a-region).
- **New region** opens a form with **Slug**, **Name**, **Runs on**,
  **Latitude**, **Longitude**, **Accepting new tenants** and **Default for new
  tenants**.

![The Data residency page with two regions. Northwind Traders is placed in eu-west-1, and the regions EU West (Ireland) and US East (Virginia) both accept tenants.](images/data-residency.png)

The console does not assign a tenant to a region on this release. Do that over
the API, as [Try it](#try-it) shows.

## Try it

This defines two regions, assigns a tenant to one of them and reads the
report.

Before you start:

- Sign in as a super admin.
- Have a tenant with the slug `northwind` and the name `Northwind Traders`.
  Create it the way [Tenants](tenants.md#try-it) creates `acme`. A new install
  has no tenant until you make one.
- For the API steps, put a super admin's session token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get
  one.

**1. Create two regions.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Data residency** and choose **New region**.
2. Enter `eu-west-1` in **Slug** and `EU West (Ireland)` in **Name**. Leave
   **Runs on** as `aws`.
3. Enter `53.35` in **Latitude** and `-6.26` in **Longitude**. Leave
   **Accepting new tenants** on.
4. Choose **Create**. A message says **EU West (Ireland) created.**, and the
   region is listed under **Regions** as **Accepting tenants**.
5. Repeat for a second region: `us-east-1`, `US East (Virginia)`, latitude
   `38.13` and longitude `-78.45`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/regions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "eu-west-1", "display_name": "EU West (Ireland)", "provider": "aws", "coordinates": {"lat": 53.35, "long": -6.26}}'
curl -X POST http://localhost:3001/api/admin/regions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "us-east-1", "display_name": "US East (Virginia)", "provider": "aws", "coordinates": {"lat": 38.13, "long": -78.45}}'
```

Each call answers `201` with the region it created:

```json
{
  "id": "682535bd-2b05-4b8e-abdb-41316b48ffbe",
  "slug": "eu-west-1",
  "display_name": "EU West (Ireland)",
  "provider": "aws",
  "coordinates": {"lat": 53.35, "long": -6.26},
  "enabled": true,
  "is_default": false,
  "created_at": "2026-12-17T14:39:29.245086Z",
  "updated_at": "2026-12-17T14:39:29.245086Z"
}
```

`id` is the region's id, which the assignment in step 2 uses. `enabled: true`
means the region accepts tenants.

</div>
</div>

**2. Assign the tenant to `eu-west-1`.**

Only the API does this on this release. If you worked in the console, sign in
over the API as the [quickstart](../getting-started/quickstart.md#3-sign-in)
shows, and keep the token in `TOKEN`.

1. Look up the region's id and the tenant's id. A tenant is assigned by its id,
   not its slug:

   ```bash
   REGION=$(curl -s http://localhost:3001/api/admin/regions \
     -H "Authorization: Bearer $TOKEN" \
     | jq -r '.data[] | select(.slug == "eu-west-1") | .id')
   TENANT=$(curl -s http://localhost:3001/api/admin/tenants \
     -H "Authorization: Bearer $TOKEN" \
     | jq -r '.data[] | select(.slug == "northwind") | .id')
   ```

2. Assign it:

   ```bash
   curl -X POST http://localhost:3001/api/admin/tenants/$TENANT/region \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "{\"region_id\": \"$REGION\"}"
   ```

   The answer is `200` with the assignment:

   ```json
   {
     "id": "7078a332-35c2-4297-af83-53eff2f6095a",
     "tenant_id": "f7180040-6e6f-49b9-8ef2-f7cbcf463f1f",
     "region_id": "682535bd-2b05-4b8e-abdb-41316b48ffbe",
     "region_slug": "eu-west-1",
     "assigned_at": "2026-12-19T07:11:02.769557281Z"
   }
   ```

   Assigning the tenant again moves it to the region you name.

**3. Read the report.**

<div class="paths">
<div data-path="console">

Open **Settings > Data residency**. Under **Where tenants are**, **Regions**
reads **2**, **Tenants** reads **1** and **Replicated** reads **0**. **Not
placed** reads **0** when `northwind` is your only tenant. The table below
lists **Northwind Traders** in **eu-west-1**, with **None** under **Replica**
and the time it was assigned.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/residency/report \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists every region under `regions`, each assigned tenant under
`tenant_regions`, and the counts under `summary`:

```json
{
  "total_regions": 2,
  "total_tenants": 1,
  "tenants_per_region": {"eu-west-1": 1},
  "replicating_count": 0,
  "unassigned_count": 1
}
```

`total_tenants` counts the tenants that have a region. `unassigned_count`
counts those with none. It is `1` here because the install this ran on holds
a second tenant with no region. With `northwind` as your only tenant it is
`0`.

</div>
</div>

**4. Ask for the nearest region.**

A sign-up page does this with no credentials. It is a public Content API
route, the same on both paths. This asks from Paris:

```bash
curl -X POST http://localhost:3002/api/v1/regions/nearest \
  -H "Content-Type: application/json" \
  -d '{"lat": 48.85, "long": 2.35}'
```

```json
{
  "region": {
    "id": "682535bd-2b05-4b8e-abdb-41316b48ffbe",
    "slug": "eu-west-1",
    "display_name": "EU West (Ireland)",
    "provider": "aws",
    "coordinates": {"lat": 53.35, "long": -6.26},
    "enabled": true,
    "is_default": false,
    "created_at": "2026-12-17T14:39:29.245086Z",
    "updated_at": "2026-12-17T14:39:29.245086Z"
  },
  "distance_km": 781.2619181153511
}
```

`distance_km` is the distance from the point you sent to the region, about 781
km from Paris to Dublin.

## Turn it on

1. Run with a license that includes `data-residency`. If you set
   `LYEVE_PLUGINS`, include `data-residency` in it. See
   [Licensing and tiers](../concepts/licensing-and-tiers.md).
2. On each engine, set `INSTANCE_REGION` to the slug of the region it serves.
3. Create regions in the console or over the API, and assign tenants over the
   API.

Without the license the feature does not start, and its routes answer `404`.
If the license loses the feature while the engine runs, the routes answer
`402`.

## Edit or delete a region

Regions need a super admin. On the API path, put the region's id in `REGION`.
Step 2 of [Try it](#try-it) shows how to look it up.

**Edit a region.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Data residency**.
2. Under **Regions**, choose the pencil button on the region's row. Its label
   is **Edit** and the region's name, such as **Edit US East (Virginia)**.
3. The drawer **Edit US East (Virginia)** opens. **Slug** is read-only.
4. Change **Name**, **Runs on**, **Latitude** or **Longitude**, or either
   toggle.
5. Choose **Save**. A message says **US East (Virginia) saved.**, and the row
   shows the new state.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/regions/$REGION \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"display_name": "US East (N. Virginia)", "is_default": true}'
```

The answer is `200` with the region. A field you leave out keeps its value:

```json
{
  "slug": "us-east-1",
  "display_name": "US East (N. Virginia)",
  "provider": "aws",
  "coordinates": {"lat": 38.13, "long": -78.45},
  "enabled": true,
  "is_default": true
}
```

The answer is shortened here. It also carries `id`, `created_at` and
`updated_at`.

</div>
</div>

Three limits apply:

- The slug never changes. Each assignment and the report name a region by its
  slug.
- The console cannot remove saved coordinates. Empty coordinate fields keep
  them. Send `"coordinates": null` over the API to clear them.
- You cannot close the default region. Turn off **Accepting new tenants** on
  it, and the drawer stays open with **a closed region cannot be the
  default**. The API answers `400` with the same message. Make another region
  the default first.

**Delete a region.**

A region that holds tenants cannot be deleted. Move its tenants first: assign
each one to another region over the API, as step 2 of [Try it](#try-it) does.
Deleting a tenant also removes its assignment.

<div class="paths">
<div data-path="console">

1. Open **Settings > Data residency**. The tenant table under **Where tenants
   are** shows which tenants the region still holds.
2. Under **Regions**, choose the trash button on the region's row. Its label
   is **Delete** and the region's name, such as **Delete EU West (Ireland)**.
3. The dialog asks **Delete region EU West (Ireland)?** and says its tenants
   are not moved. Choose **Delete**.
4. A message says **EU West (Ireland) deleted.**, and the region leaves the
   list.

While the region holds a tenant, the page shows **failed to delete region**
above **Where tenants are**. The region stays.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/regions/$REGION \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. While the region holds a tenant, the answer
is `409`:

```json
{"code": "conflict", "error": "failed to delete region"}
```

</div>
</div>

## What the default region does

Mark one region as the default. In the console, turn on **Default for new
tenants** in its drawer. Over the API, send `"is_default": true`. Marking one
region clears the mark from the others, and its state reads **Default for new
tenants**.

The default region is a fallback for the nearest-region lookup. When no open
region has coordinates, `POST /api/v1/regions/nearest` answers the default
region with a `distance_km` of `0`. With no default, it answers the first
open region by name.

The default region does not do these things:

- **It does not place a tenant.** A tenant created while a default exists has
  no region. `GET /api/admin/tenants/{id}/region` answers `404` with
  `no region assigned`, and the report counts the tenant under **Not placed**.
- **It does not hold a tenant's writes.** A tenant with no region writes on
  every engine, whatever its `INSTANCE_REGION`.
- **It does not win a lookup by distance.** When regions have coordinates,
  the nearest open region wins. A call from Paris answers `eu-west-1` even
  when `us-east-1` is the default.

So assign every tenant yourself, as step 2 of [Try it](#try-it) does. The
console's alert says the same: **1 tenant has no region assigned. They are not
in a default region, and this report cannot show where their data is.**

## Manage regions

Regions need a super admin.

- `slug` and `display_name` are required on a create, and `provider` defaults
  to `aws`.
- `coordinates` takes both `lat` and `long`. The nearest-region lookup uses a
  region only when it has coordinates.
- `enabled` defaults to `true`. A region with `enabled: false` is closed to
  new tenants, and only open regions are listed publicly.
- `is_default` marks the default region, and marking one clears the mark from
  the others. See [what the default region does](#what-the-default-region-does).
- `PUT /api/admin/regions/{id}` changes `display_name`, `provider`,
  `coordinates`, `enabled` or `is_default`. A field you leave out keeps its
  value, and `"coordinates": null` clears the coordinates. The slug cannot
  change.

Assigning a tenant to a closed region answers `409` with the code
`data_residency.region_closed`, even for a tenant already there. Tenants
already assigned to it keep their assignment. A closed region cannot be the
default: marking a closed region `is_default`, or closing the default region,
answers `400`. Make another region the default first.

A region that still has tenants cannot be deleted. The delete answers `409`
until you assign those tenants elsewhere. See
[Delete a region](#edit-or-delete-a-region).

An admin can read and set their own tenant's region. A super admin can do it for
any tenant. `GET /api/admin/tenants/{id}/region` returns the assignment, or `404`
with `no region assigned`.

## Record replicas and planned moves

These record your disaster-recovery setup and planned moves between regions.
The engine stores them and shows replicas in the report. Copying the data is
up to you. Both need a tenant that already has a region.

- `POST /api/admin/tenants/{id}/replication` takes `replica_region_id`,
  `target_rpo_secs` (default `3600`) and `target_rto_secs` (default `1800`).
  It answers `201` with a record in status `syncing`.
- `PUT /api/admin/tenants/{id}/replication/{rid}` updates `status` and
  `lag_seconds`. The status is one of `syncing`, `synced`, `failed` or
  `paused`. It answers `{"status":"updated"}`.
- `POST /api/admin/tenants/{id}/migrate` takes `to_region_id` and an optional
  `requested_by`, which defaults to `admin`. It answers `202` with a migration
  record in status `estimating`.

A replica or move to a closed region answers `409` with
`data_residency.region_closed`, and one to a region that does not exist
answers `404`.

## Public region lookup

Two Content API routes need no credentials:

- `GET /api/v1/regions` lists open regions, paginated (`limit` default 50, at
  most 500, and `offset`). 30 requests a second per address, bursts of 50.
- `POST /api/v1/regions/nearest` takes `{"lat": ..., "long": ...}` and answers
  `{"region": {...}, "distance_km": ...}`. 10 requests a second per address,
  bursts of 20. When no open region has coordinates, it answers the default
  region, or the first one, with a distance of `0`.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `INSTANCE_REGION` | The region slug this engine serves. Set, it turns on write enforcement and the `X-CMS-Region` header. | unset |

:::caution[Records only]
Replica and migration entries are records you keep, and they move no data.
:::

## Routes

<details>
<summary>Regions, assignments and records</summary>

| Method | Path | Who |
|---|---|---|
| `GET`, `POST` | `/api/admin/regions` | super admin |
| `GET`, `PUT`, `DELETE` | `/api/admin/regions/{id}` | super admin |
| `GET`, `POST` | `/api/admin/tenants/{id}/region` | admin of that tenant |
| `GET`, `POST` | `/api/admin/tenants/{id}/replication` | admin of that tenant |
| `PUT`, `DELETE` | `/api/admin/tenants/{id}/replication/{rid}` | admin of that tenant |
| `POST` | `/api/admin/tenants/{id}/migrate` | admin of that tenant |
| `GET` | `/api/admin/tenants/{id}/migrations` | admin of that tenant |
| `GET` | `/api/admin/tenants/{id}/migrations/{mid}` | admin of that tenant |
| `GET` | `/api/admin/residency/report` | super admin |
| `GET` | `/api/v1/regions` | anyone |
| `POST` | `/api/v1/regions/nearest` | anyone |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `421` | `write routed to wrong region` | The tenant belongs in another region. |
| `403` | `insufficient permissions` | A tenant admin called a region or report route, or an account without the admin role called an admin route here. |
| `403` | `forbidden: cannot access another tenant's data` | A tenant admin named another tenant. |

<details>
<summary>Every error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `slug is required`, `display_name is required` | Region created without them. |
| `400` | `coordinates need both lat and long` | `coordinates` named only one of them. |
| `400` | `a closed region cannot be the default` | A closed region marked `is_default`, or the default region closed. |
| `400` | `region_id is required`, `to_region_id is required` | Assignment or migration without a region. |
| `400` | `invalid status: must be one of syncing, synced, failed, paused` | Unknown replication status. |
| `404` | `region not found`, `no region assigned`, `replication not found`, `migration not found` | Wrong id. |
| `409` | `region with slug "<slug>" already exists` | Duplicate slug. |
| `409` | `failed to delete region` | The region still has tenants. |
| `409` | `This region is closed to new tenants.`, with the code `data_residency.region_closed` | The region is not enabled. |
| `503` | `cannot determine the tenant's data region` | The tenant's region could not be read during a write. |

</details>

## Related

- [Tenants](tenants.md): what a tenant is and how a request picks one.
- [PII masking](pii-masking.md): keep personal data out of responses and logs.
- [Data protection](../trust/data-protection.md): how residency fits a vendor
  review.
