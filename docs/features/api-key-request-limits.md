---
title: API key request limits
description: "Cap how many requests an API key may make in an hour, a day and a calendar month. A key you hand to a partner or a script cannot run up your traffic."
sidebar:
  order: 5
capability_of: apikey
covers:
  console: ["/admin/api-keys"]
  api: ["GET /api/admin/usage/api-key/{id}", "GET /api/v1/content/{schema}", "PATCH /api/admin/api-keys/{id}/limits", "PATCH /api/admin/api-keys/{id}/monthly-limit", "POST /api/admin/api-keys"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `apikey-pro` feature. See [pricing](https://lyeve.com/pricing/).

A request limit caps how many requests one [API key](api-keys.md) may make in
a clock hour, a day or a calendar month. A key can carry any of the three
limits. Once the key reaches one, every further request answers `429` until
that window ends or you raise the limit. Up to five active keys per tenant
need no license. [API keys](api-keys.md) says what the free tier holds.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **A partner integration with a budget.** Give the partner's key 100,000
  requests a month, so their traffic cannot grow past what you agreed.
- **A build job or script that could loop.** A bug that calls the API in a
  tight loop hits an hourly limit within the hour. Without one, it could
  spend the month's allowance first.
- **Spreading a budget evenly.** A daily limit of 5,000 under a monthly one of
  100,000 keeps one busy day from using a month's worth.
- **Trial access.** Hand a prospect a key good for a few thousand requests.
- **A key you suspect has leaked.** Lower its limit at once while you move the
  real client to a new key. Lowering a limit is free.
:::

:::note[Use something else when]
- You want to slow bursts per second or per minute.
  [Rate limiting](rate-limiting.md) does that.
- You want to cap a whole tenant rather than one key.
  [Tenant quotas](tenant-quotas.md) cap a tenant's requests, storage and
  bandwidth.
:::

## In the console

Open **Access > API keys**. The **Usage (this month)** column shows how many
requests each key made this month, such as **3 req**. A key with a monthly
limit also gets a bar that fills toward that limit. An hourly or daily limit
shows under the bar, such as **Also 3/h**.

Each row has a **Request limits** button, the gauge icon first in the
**Actions** column. It opens a drawer with three fields: **Per hour**,
**Per day** and **Per month**. `0` in a field means no limit. **Save**
applies the values. The **New key** form has the same three fields under
**Request limits**.

![The Request limits drawer for the partner-feed key, open over the API keys list, with no hourly or daily limit and 200 requests per month.](images/api-key-request-limits.png)

## How it works

| Question | Answer |
|---|---|
| What is counted | Every request the key makes on the Content API, whatever it answers. A request refused at a limit is not counted. |
| When the count resets | On the hour, at midnight and on the first of the month, each in UTC. A limit set partway through a window counts from then. |
| What a key over its limit gets | `429` with `X-RateLimit-Exceeded: true`, `Retry-After` in seconds until the window ends, and `{"error": "hourly request limit (3) exceeded", "window": "hourly"}`. When several limits are spent, the answer names the one that resets last. |
| How the limits relate | A shorter window's limit cannot be above a longer one's, because it could never be reached. |
| What `0` means | No limit. It is the default. |
| Who counts | [Usage and quotas](usage-and-quotas.md), which runs on every install. If the count cannot be read, the request goes through. |
| How exact it is | Each replica reads a key's limits and counts at most twice a second, and writes its counts twice a second. A key can pass a limit by up to half a second of its traffic on the replica that checks it, and one second of its traffic on each other replica, plus the requests in flight. A changed limit applies within half a second. |

## Try it

Before you start, you need three things:

- An install whose license carries `apikey-pro`.
- A sign-in as a user with the `admin` or `super_admin` role.
- The `post` content type from the [quickstart](../getting-started/quickstart.md),
  and an access rule that lets the `viewer` role read `post`. Step 1 of
  [API keys](api-keys.md#try-it) creates that rule.

Create a key that may make three requests an hour:

<div class="paths">
<div data-path="console">

1. Open **Access > API keys** and choose **New key**. The **New key** drawer
   opens.
2. Enter `partner-feed` in **Name**.
3. Under **Roles**, keep **viewer**, which the form ticks for you.
4. Under **Access**, leave **Content** on **Every content type** with **Read**
   ticked. The key can then read every content type its role may read.
5. Under **Request limits**, enter `3` in **Per hour** and `1000` in
   **Per month**.
6. Enter your own sign-in password in **Your password**, which confirms it
   is you. If your account has two-factor authentication, the field reads
   **Authentication code** and takes the current code from your
   authenticator app. **Create** stays off while the field is empty.
7. Choose **Create**. The **API key created** dialog shows the key, which
   starts with `ly_`.
8. Choose **Copy key** and keep the key in a shell variable named `KEY`. The
   console shows it only once.

</div>
<div data-path="api">

You need an admin or super admin token in `TOKEN`. The quickstart shows how to get one.

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "partner-feed", "roles": ["viewer"], "scopes": ["content:read"], "hourly_limit": 3, "monthly_limit": 1000, "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If your
account has two-factor authentication, send the current code from your authenticator
app as `mfa_code` instead.

The answer is `201` with the new key:

```json
{"id":"6069cca5-a022-4a7f-b4c0-513dc75db3ad","name":"partner-feed","roles":["viewer"],"schemas":[],"scopes":["content:read"],"tenant_id":"default","enabled":true,"monthly_limit":1000,"daily_limit":0,"hourly_limit":3,"created_at":"2026-12-19T07:32:30.999412Z","created_by":"678e21cb-4e3d-47ee-b88a-2214a76a5740","raw_key":"ly_9121d..."}
```

Keep `raw_key` in `KEY` and `id` in `KEY_ID`. `raw_key` is the key itself,
and no later answer shows it again.

</div>
</div>

Call the Content API four times with the key. This step is the same on both
paths:

```bash
for i in 1 2 3 4; do
  curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3002/api/v1/content/post \
    -H "X-API-Key: $KEY"
done
```

You see `200`, `200`, `200`, then `429`. The fourth answer carries
`Retry-After` with the seconds left in the hour, such as `Retry-After: 1649`,
and this body:

```json
{"error":"hourly request limit (3) exceeded","window":"hourly"}
```

Read the key's use this month:

<div class="paths">
<div data-path="console">

Open **Access > API keys**. The `partner-feed` row shows **3 req** under
**Usage (this month)**, with **Also 3/h** below the bar. The refused fourth
call is not counted.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/usage/api-key/$KEY_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"api_key_id":"6069cca5-a022-4a7f-b4c0-513dc75db3ad","tenant_id":"default","billing_period":"2026-12","requests":3,"bytes_in":0,"bytes_out":10086}
```

`requests` is `3`, because the refused fourth call is not counted.
`billing_period` is the current month in UTC, and `bytes_out` is what the
key's answers carried.

</div>
</div>

Clear the hourly limit, and the key is served again:

<div class="paths">
<div data-path="console">

1. On the `partner-feed` row, choose the **Request limits** button. The
   **Request limits for partner-feed** drawer opens with `3`, `0` and `1000`.
2. Set **Per hour** to `0` and choose **Save**. The drawer closes, and
   **Also 3/h** goes from the row. **Per month** keeps `1000`.

</div>
<div data-path="api">

```bash
curl -X PATCH http://localhost:3001/api/admin/api-keys/$KEY_ID/limits \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hourly_limit": 0}'
```

The answer is `200` with the key:

```json
{"id":"6069cca5-a022-4a7f-b4c0-513dc75db3ad","name":"partner-feed","roles":["viewer"],"schemas":[],"scopes":["content:read"],"tenant_id":"default","enabled":true,"monthly_limit":1000,"daily_limit":0,"hourly_limit":0,"created_at":"2026-12-19T07:32:30.999412Z"}
```

`monthly_limit` keeps `1000`, because a field the body leaves out keeps its
value.

</div>
</div>

## Set or change a limit

<div class="paths">
<div data-path="console">

For a new key, fill in **Request limits** in the **New key** form. For an
existing key:

1. Open **Access > API keys**.
2. On the key's row, choose the **Request limits** button.
3. Change **Per hour**, **Per day** or **Per month**, and choose **Save**.

</div>
<div data-path="api">

Give a new key limits with `hourly_limit`, `daily_limit` and `monthly_limit` on
`POST /api/admin/api-keys`, as in [Try it](#try-it), or change the limits of
an existing key:

```bash
curl -X PATCH http://localhost:3001/api/admin/api-keys/$KEY_ID/limits \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"daily_limit": 5000, "monthly_limit": 100000}'
```

The answer is `200` with the key and its new limits. The older route
`PATCH /api/admin/api-keys/{id}/monthly-limit` takes `{"monthly_limit": <n>}`
and sets the monthly limit alone.

</div>
</div>

Both routes, and the console's forms, need an `admin` or `super_admin` with
a signed-in session. An [admin token](../how-to/admin-tokens.md) or an API key
is refused.

Some writes need `apikey-pro` and some do not. Each limit is judged on its
own:

| Write | Needs `apikey-pro` |
|---|---|
| Create a key with any limit above `0` | Yes |
| Give a key with no limit its first one | Yes |
| Raise a key's limit | Yes |
| Lower a key's limit | No |
| Clear a limit with `0` | No |
| Send back the value the key already holds | No |

## If the license lapses

Every limit you set keeps being enforced, because it caps what a client can
spend and a lapse must not lift it. Lowering and clearing a limit stay free, so
you can still tighten a key you worry about. Setting a first limit or raising
one needs `apikey-pro` again.

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `validation failed on field "monthly_limit": failed on 'min=0'` | A limit is below `0`. The message names the first negative field. |
| `402` | `payment_required`, naming `feature:apikey-pro` | The write sets a first limit or raises one without `apikey-pro`. Nothing is stored. |
| `404` | `api key not found` | No key with that id in your tenant. |
| `422` | `daily_limit (<n>) is above monthly_limit (<n>), so it can never be reached` | A shorter window's limit is above a longer one's. |
| `429` | `hourly request limit (<n>) exceeded`, or `daily` or `monthly` | The key used that limit for the current window. |

The 402 body in full:

```json
{"error": "payment_required", "plugin": "apikey", "feature": "feature:apikey-pro", "upgrade_url": ""}
```

The other errors of the key routes are on [API keys](api-keys.md#errors).

## Related

- [API keys](api-keys.md): scopes, roles, expiry and each key's request history.
- [Usage and quotas](usage-and-quotas.md): the counts behind the limit, and
  billing snapshots.
- [Tenant quotas](tenant-quotas.md): limits on a whole tenant.
- [Rate limiting](rate-limiting.md): limits per second and per minute.
