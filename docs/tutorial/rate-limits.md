---
title: "20. Rate limits"
description: "Read the limits that protect your engine, change the global limit, write a rule for the trip routes and give a tenant its own limit."
sidebar:
  order: 20
covers:
  console:
    - "/admin/settings/rate-limits"
    - "/admin/settings/rate-limits/live"
    - "/admin/settings/rate-limits/tenant"
    - "/admin/settings/rate-limits/tenant/refusals"
  api:
    - "GET /api/admin/rate-limits/overview"
    - "PUT /api/admin/rate-limits/global"
    - "POST /api/admin/rate-limits"
    - "GET /api/admin/rate-limits/status"
    - "PUT /api/admin/rate-limits/tenant-global"
    - "POST /api/admin/rate-limits/ip-rules"
    - "GET /api/admin/rate-limits/history"
verified:
  engine: v0.70.1
  console: v0.36.0
---

Once your API is reachable, a single client can call it faster than you want. In this lesson
you read the limits that already apply. Then you tighten them for the trip routes and for your
tenant.

Sign in as a super admin. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`.

A tenant admin finds the same screens under **Settings** > **Rate limits**, which opens on
**Tenant controls**. Only a super admin sees the sign-in protections and changes the global
limit.

## Read the limits that apply

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open **Settings** > **Rate limits**. The **Limits** tab counts the **Custom rules** and how
many are **Enforced**, then lists every limit:

| Part | What it holds |
|---|---|
| **Global limit** | One limit per address on every request, for tenants without their own limit. It shows its **Rate**, **Burst** and **State**, **On** or **Off** |
| **Sign-in and reset protections** | Built-in limits on sign-in, reset mail and second factors, enforced on every engine. Each shows its **Limit** and its **Shipped value** |
| **Custom rules** | Your own limits for an endpoint, a tenant or a role |
| **Engine limits** | Limits set in the engine's environment. **Set by** names the setting, or **Shipped default**. Change them there, then restart the engine |

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/rate-limits/overview \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `global`, `protections`, `engine` and `custom_licensed`, which says whether
your license allows custom rules.

</div>
</div>

On a new install the global limit reads `50/second` with a burst of `100`, and its state is
**Off**.

## Change the global limit

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. On the **Global limit** row, choose the pencil, **Edit the global limit**.
2. In the **Global limit** drawer, enter `50` in **Requests per second** and `100` in
   **Burst**.
3. Turn on **Enforce the global limit** and choose **Save**.

The row's **State** turns to **On**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/global \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rate": 50, "burst": 100, "enabled": true}'
```

The answer is `200` with the limit, and `"enforced": true`.

</div>
</div>

**Rate** is how fast the allowance refills, and **Burst** is how many requests may arrive at
once.

## Limit the trip routes for visitors

> **Requires** a license with the `rate-limit-pro` feature.

<div class="paths">
<div data-path="console">

1. Under **Custom rules**, choose **New rule**.
2. In **Choose a route**, type `content/{schema}` and pick `GET /api/v1/content/{schema}`. It
   fills in **Endpoint**. Change `{schema}` to `trip`, so the rule covers the trip list only.
3. Leave **Tenant** empty, so the rule applies to every tenant.
4. Enter `anonymous` in **Role**, so the rule counts callers who are not signed in.
5. Keep **Per address** under **Count**. **Per signed-in account** gives one budget to an
   account across every address it calls from.
6. Enter `2` in **Requests per second** and `10` in **Burst**.
7. Keep **Enforce this rule** on and choose **Create**.

The rule shows under **Custom rules**, for **Every tenant** and **Signed-out callers, per
address**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/rate-limits \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"endpoint": "GET /api/v1/content/trip", "rate": 2, "burst": 10, "role": "anonymous"}'
```

The answer is `201` with the rule, `"key_by": "ip"` and `"enforced": true`.

</div>
</div>

![Opening New rule, choosing the trip route, setting the role, rate and burst, and creating it.](./media/rate-limits-new-rule.mp4)

To see the rule work, call the trip list a dozen times without a token:

```bash
for i in $(seq 1 12); do
  curl -s -o /dev/null -w '%{http_code} ' http://localhost:3002/api/v1/content/trip
done
```

The first ten answer `401`, because the trip list needs a token. The burst is then spent, and
the rest answer `429` with `rate limit exceeded`.

On a free install, **Custom rules** shows a **Custom rate limits** card in place of the list,
and the protections say your license does not include changing them. The global limit and the
protections still apply.

![The Limits tab on a free install, with Custom rules locked.](./images/rate-limits-rules-free.png)

![Custom rules on a licensed install, with the trip rule for signed-out callers listed.](./images/rate-limits-rules-licensed.png)

## See who is near a limit

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open the **Right now** tab. It counts the **Callers at their limit** and lists each caller
close to one. Each row shows the **Caller**, the **Endpoint**, what is **Left** of the burst
and when it **Resets in**. Under the caller's address it says which tenant the count is for.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/rate-limits/status \
  -H "Authorization: Bearer $TOKEN"
```

Each entry in `buckets` names the endpoint, what is `remaining` and `reset_at`. The client
address comes back as `[redacted-ip]`.

</div>
</div>

Right after the dozen calls, the trip route shows `0 of 10` left, and it resets within
seconds.

![Right now, with a signed-out caller at the trip rule's limit, two rows for the console sign-in route and one row for the token route.](./images/rate-limits-right-now.png)

The counters are a snapshot from one engine process. With more than one node, each node counts
on its own unless the distributed store is configured.

## Give your tenant its own limit

> **Requires** a license with the `rate-limit-pro` feature to set a limit. Clearing one is
> free.

A tenant limit replaces the global limit for your tenant's requests. It can never be higher
than the engine limit set in the engine's environment. When the engine sets none, as on this
install, the tenant limit applies as you set it.

<div class="paths">
<div data-path="console">

1. Open the **Tenant controls** tab. Under **Tenant limit**, choose **Set a limit**.
2. Enter `20` in **Rate, requests per second** and `40` in **Burst**.
3. Keep **Enforce this limit** on and choose **Save**.

The card reads `20/second, bursts of 40` and **Enforced**. **Clear** removes the limit later,
and your tenant goes back to the global limit and the engine limit.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/tenant-global \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rate": 20, "burst": 40, "enabled": true}'
```

The answer is `200` with the limit and `"enforced": true`. `DELETE` on the same address clears
it and answers `204`.

</div>
</div>

## Block an address

> **Requires** a license with the `rate-limit-pro` feature to add an address. Removing one is
> free.

An allowed address skips your tenant's rules. A denied one is refused with `403` before any
rule is counted, and an address on both lists is allowed. A tenant holds up to 500 entries.

<div class="paths">
<div data-path="console">

1. On **Tenant controls**, find the **Deny list** card and choose its **New address**. The
   drawer opens with **Deny** picked under **List**.
2. Enter `203.0.113.0/24` in **Address or range**.
3. Say why in **Note**, such as `Scraper that ignores the trip limit`, and choose **Create**.

The range shows on the **Deny list**, and the count beside **Address lists** reads
`1 of 500 entries`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/rate-limits/ip-rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cidr": "203.0.113.0/24", "list": "deny", "note": "Scraper that ignores the trip limit"}'
```

The answer is `201` with the entry. A value that is not an address or a range answers `400`
with `cidr must be an address or a CIDR range`.

</div>
</div>

The deny list spares a super admin only until their session token expires, 15 minutes by
default. It then refuses the renewal and the next sign-in from a denied address. Before you
deny a range that holds your own address, add that address to the allow list. A tenant admin
cannot save such an entry until they do, and a super admin's entry is saved without that check.

![Adding a range to the deny list with a note.](./media/rate-limits-deny-address.mp4)

On a free install the page says your license does not include setting a tenant limit or adding
an address. Saved entries still apply, and you can always clear the limit or remove an entry.

![Tenant controls on a free install, with both notices.](./images/rate-limits-tenant-free.png)

![Tenant controls on a licensed install, with a tenant limit and a deny entry.](./images/rate-limits-tenant-licensed.png)

## See what was refused

> **Requires** a license with the `rate-limit-pro` feature.

<div class="paths">
<div data-path="console">

Open the **Refusal history** tab and pick a window: **Last hour**, **Last day** or **Last
week**. The tab opens on **Last day**. It counts the requests refused, then lists them by what
refused them. Each row shows **Refused by**, the **Route or address**, the **Requests** it
refused and the **Last** time.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/rate-limits/history?hours=1" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `total_refused` and one row per minute in `minutes`. `hours` takes 1 to 168,
and it is 24 when you leave it out.

</div>
</div>

After the dozen calls, a **Custom rule** row names `GET /api/v1/content/trip` with the
requests it refused.

![Refusal history for the last hour, with the trip rule's refusals.](./images/rate-limits-refusals.png)

[Rate limiting](../features/rate-limiting.md#what-a-limited-client-sees) shows the answer and
headers a limited client gets.

## Next

[21. AI](ai.md) connects a model provider to your engine. For depth, read
[Rate limiting](../features/rate-limiting.md) and
[API key request limits](../features/api-key-request-limits.md).
