---
title: Rate limiting
description: Cap how fast clients can call your instance, block or allow addresses and give each tenant its own limit. See which requests were refused.
sidebar:
  order: 57
covers:
  console: ["/admin/settings/rate-limits", "/admin/settings/rate-limits/live", "/admin/settings/rate-limits/tenant"]
  api:
    - "DELETE /api/admin/rate-limits/ip-rules/{id}"
    - "DELETE /api/admin/rate-limits/tenant-global"
    - "DELETE /api/admin/rate-limits/{id}"
    - "GET /api/admin/rate-limits"
    - "GET /api/admin/rate-limits/history"
    - "GET /api/admin/rate-limits/ip-rules"
    - "GET /api/admin/rate-limits/overview"
    - "GET /api/admin/rate-limits/public-routes"
    - "GET /api/admin/rate-limits/status"
    - "GET /api/admin/rate-limits/tenant-global"
    - "GET /api/admin/rate-limits/{id}"
    - "GET /api/v1/content/{schema}"
    - "GET /api/v1/content/{schema}/{id}"
    - "GET /api/v1/localization/resolve"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/rate-limits"
    - "POST /api/admin/rate-limits/ip-rules"
    - "POST /api/admin/rate-limits/protections/reset"
    - "POST /api/admin/rate-limits/public-routes/reset"
    - "POST /api/v1/auth/token"
    - "PUT /api/admin/rate-limits/global"
    - "PUT /api/admin/rate-limits/protections"
    - "PUT /api/admin/rate-limits/public-routes"
    - "PUT /api/admin/rate-limits/tenant-global"
    - "PUT /api/admin/rate-limits/{id}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install. The extra controls on this page need a license with the `rate-limit-pro` feature: custom rules, protection changes, tenant and route limits, address lists and the refusal history. See [pricing](https://lyeve.com/pricing/).

Rate limiting answers `429 Too Many Requests` when a client sends more
requests than a limit allows. It keeps one client from crowding out the
others, and it slows down password guessing. Every install enforces the
sign-in protections. A super admin can also turn on one global limit.

A limit here is a token bucket with two numbers:

- The **rate** is how many requests per second the allowance refills.
- The **burst** is the most requests the allowance holds at once.

A client can send up to the burst at once, and then as many requests per
second as the rate.

:::tip[Best for]
- **Slowing password guessing.** Five failed sign-ins per address every 15
  minutes, on every install, with no setup.
- **A fair share for every client.** One global per-address limit across every
  request.
- **Protecting an expensive endpoint.** A custom rule holds
  `GET /api/v1/content/{schema}` to a rate your database can serve.
- **Different limits for anonymous callers.** A rule for the `anonymous` role
  leaves signed-in users alone.
- **Shutting out one abusive network.** Deny a range for one tenant, and let
  your office through every limit that tenant sets.
- **Seeing what was refused.** The refusal history counts refused requests
  per minute and per rule for the last seven days.
- **A busy public route.** A localized site that resolves a locale on every
  page load raises the resolve route above the general public limit.
:::

:::note[Use something else when]
- You want to block attack payloads, not traffic volume. Use the
  [web application firewall](web-application-firewall.md).
- You want to stop automated sign-in after a few failures. Add
  [captcha](captcha.md) next to the protections.
- You want to cap one API key's requests per hour, day or month. Set the
  key's [request limits](api-key-request-limits.md).
:::

## How it works

| Kind | What it is | Without `rate-limit-pro` |
|---|---|---|
| Global | One rate and burst per client address, over every request to every tenant. Ships turned off at 50 per second with a burst of 100. | A super admin turns it on and changes it. |
| Protection | The built-in limits on sign-in, password reset, magic links, MFA and the builder. | Enforced at the shipped values. |
| Custom | Your own rule for an endpoint pattern, tenant or role. | Cannot be created or edited. |
| Tenant global | One tenant's own rate and burst per client address, over every request to that tenant. It takes the place of `RATE_LIMIT_RPS` and the global limit. | Cannot be set. |
| Address lists | Per-tenant allow and deny entries, each an address or a range. | Cannot be added. |
| Public route | A limit of its own on a public route that runs on the general public limit, such as locale resolve, search or media reads. | Cannot be set. The route keeps the general public limit. |

A request must pass every limit that matches it. The one exception is a
tenant's own limit, which takes the place of `RATE_LIMIT_RPS` and the global
limit for that tenant's requests. No switch turns limiting off. To relax a
limit, change the rule.

If the license lapses, everything you already stored keeps being enforced:
custom rules, the tenant limit and the address entries. You can still list
and delete them, but you cannot create or edit one. Refusals keep being
counted, and reading them needs the license again.

## In the console

A super admin opens **Settings > Rate limits**. An admin who is not a super
admin finds **Rate limits** under **Settings** too, and it opens on
**Tenant controls**. The page has four tabs:

- **Limits** counts the **Custom rules** and how many are **Enforced**. Below
  the counts are the **Global limit**, the **Sign-in and reset
  protections**, the **Custom rules** and the **Engine limits**. Engine limits
  come from the engine's environment and change only there. The pencil button
  on a row edits that limit, and **New rule** adds a custom rule.
- **Right now** counts the **Callers at their limit** and lists each caller
  with the requests it has left. [See who is near a
  limit](#see-who-is-near-a-limit) walks it.
- **Tenant controls** opens **Tenant rate limits**. **Set a limit** gives the
  tenant a limit of its own. The **Allow list** and **Deny list** cards each
  add entries through **New address**.
- **Refusal history** counts what was refused in the **Last hour**, **Last
  day** or **Last week**.

Only a super admin sees the protections and the engine limits.

## Try it

For the console steps, sign in to LyEve Console as a super admin. For the API
steps, put a super admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. See every limit in force.**

<div class="paths">
<div data-path="console">

Open **Settings > Rate limits**. On a fresh install, the **Global limit** row
reads **Off** at **50/second** with a burst of **100**. **Sign-in and reset
protections** lists each protection with its **Limit** and its **Shipped
value**. **Engine limits** lists the limits set in the engine's environment,
such as each public route's own limit.

![The Limits tab with two custom rules, the global limit off at 50 per second, and both sign-in protections at 5 per 15 minutes.](images/rate-limiting.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/rate-limits/overview \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds four fields. Here each list is cut to one entry:

```json
{
  "custom_licensed": true,
  "global": {
    "id": "e4c9760e-2a7c-4ea9-ad2c-2376ed89c56d",
    "endpoint": "*",
    "rate": 50,
    "burst": 100,
    "enabled": false,
    "kind": "global",
    "key_by": "ip",
    "created_at": "2026-12-17T14:34:29.585606Z",
    "updated_at": "2026-12-17T14:34:29.585606Z",
    "enforced": false
  },
  "protections": [
    {
      "name": "POST /api/v1/auth/token",
      "plugin": "rate-limit",
      "description": "Sign-in attempts per address.",
      "route": true,
      "requests": 5,
      "window_seconds": 900,
      "default_requests": 5,
      "default_window_seconds": 900,
      "customized": false
    }
  ],
  "engine": [
    {
      "scope": "public",
      "endpoint": "POST /api/admin/auth/login",
      "rate": 5,
      "burst": 10,
      "source": "default",
      "setting": "PUBLIC_RATE_LIMITS"
    }
  ]
}
```

- `custom_licensed` is `true` when the license holds `rate-limit-pro`.
- `global` is the global limit. `"enabled": false` means it is off.
- `protections` lists every protection with its current value
  (`requests`, `window_seconds`) and its shipped value (`default_requests`,
  `default_window_seconds`).
- `engine` lists the limits set in the engine's environment. Each public
  route with a limit of its own has an entry. The entry with `endpoint` `*`
  is the general public limit. When `RATE_LIMIT_RPS` is set, an entry with
  `scope` `global` shows that limit. `source` is `default` for a shipped value
  and `environment` for one you set.

An admin who is not a super admin gets empty `protections` and `engine`
lists.

</div>
</div>

**2. Watch the headers on any call.** This is a plain request, the same on
either path. It sends no password, so the answer is `401`. It still spends
one of your five sign-in attempts, which comes back after 3 minutes.

```bash
curl -i -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" -d '{}'
```

A fresh address sees these lines among the headers:

```text
HTTP/1.1 401 Unauthorized
Ratelimit-Limit: 5
Ratelimit-Policy: 5;w=900
Ratelimit-Remaining: 4
Ratelimit-Reset: 1797524272
X-Ratelimit-Limit: 5
X-Ratelimit-Remaining: 4
X-Ratelimit-Reset: 1797524272
```

`RateLimit-Limit` is the burst, and `RateLimit-Remaining` is what is left of
it. `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`
repeat the first three. When several limits count one request, the headers
describe the limit nearest to refusing it.
[What a limited client sees](#what-a-limited-client-sees) explains each
header. Once your address has spent its five attempts, the answer is `429`
with `RateLimit-Remaining: 0` and a `Retry-After` header.

**3. Turn on the global limit.** Only a super admin may do this.

<div class="paths">
<div data-path="console">

1. On the **Global limit** row, choose **Edit the global limit**, the pencil
   button. The **Global limit** drawer opens.
2. Keep `50` in **Requests per second** and `100` in **Burst**.
3. Turn on **Enforce the global limit**, and choose **Save**.

The page confirms **Global limit saved.**, and the row reads **On**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/global \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rate": 50, "burst": 100, "enabled": true}'
```

The answer is `200` with the global limit:

```json
{"id":"e4c9760e-2a7c-4ea9-ad2c-2376ed89c56d","endpoint":"*","rate":50,"burst":100,"enabled":true,"kind":"global","key_by":"ip","created_at":"2026-12-17T14:34:29.585606Z","updated_at":"2026-12-17T16:00:23.735863Z","enforced":true}
```

`"enforced": true` means the limit now applies.

</div>
</div>

**4. With `rate-limit-pro`, hold anonymous readers to 2 requests per second.**
Without the license, the console has no **New rule** button, and the API
answers `402` with `payment_required`.

<div class="paths">
<div data-path="console">

1. Choose **New rule**. The **New rule** drawer opens.
2. Enter `GET /api/v1/*` in **Endpoint**. You can also search for a route
   under **Choose a route**, which fills in **Endpoint**.
3. Leave **Tenant** empty, so the rule applies to every tenant.
4. Enter `anonymous` in **Role**. The rule then counts only callers who are
   not signed in.
5. Keep **Per address** under **Count**.
6. Enter `2` in **Requests per second** and `10` in **Burst**. Keep **Enforce
   this rule** on.
7. Choose **Create**.

The page confirms **GET /api/v1/\* created.** The **Custom rules** table lists
the rule for **Every tenant** and **Signed-out callers, per address**.

![A rule holds signed-out callers to 2 requests a second with a burst of 10 on every read route, and it joins Custom rules.](./media/rate-limiting-new-rule.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/rate-limits \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"endpoint": "GET /api/v1/*", "rate": 2, "burst": 10, "role": "anonymous"}'
```

The answer is `201` with the new rule:

```json
{
  "id": "b14e84a6-2526-4fac-9314-190e4dd42113",
  "endpoint": "GET /api/v1/*",
  "rate": 2,
  "burst": 10,
  "enabled": true,
  "kind": "custom",
  "role": "anonymous",
  "key_by": "ip",
  "created_at": "2026-12-17T16:00:23.752330394Z",
  "updated_at": "2026-12-17T16:00:23.752330394Z",
  "enforced": true
}
```

Keep the `id` to change or delete the rule later. A super admin's rule with
no `tenant_id` applies to every tenant, so the answer carries none.

</div>
</div>

An anonymous client that sends more than ten requests at once to a `GET`
route under `/api/v1/` now gets `429` until its allowance refills. In the run
behind this page, the eleventh request was refused.

## See who is near a limit

The **Right now** tab lists every caller a limit is counting at this moment.
It shows how many requests each one has left, and when its allowance is
full again. Any admin can open it.

To see a caller appear, give a rule a small burst and spend it. This rule
counts signed-out reads of a `price_sheet` content type. The type does not
have to exist, because the rule counts the request before the route answers.

1. Create a rule as in step 4 of [Try it](#try-it), with `GET
   /api/v1/content/price_sheet` in **Endpoint**, `anonymous` in **Role**, `1`
   in **Requests per second** and `5` in **Burst**.
2. Send seven requests with no token. The first five answer `401`, because
   the route needs a token. The last two answer `429`, because the burst is
   spent.

   ```bash
   for i in 1 2 3 4 5 6 7; do
     curl -s -o /dev/null -w "%{http_code} " \
       http://localhost:3001/api/v1/content/price_sheet
   done
   ```

   ```text
   401 401 401 401 401 429 429
   ```

<div class="paths">
<div data-path="console">

3. On **Settings > Rate limits**, choose the **Right now** tab.

The **Right now** table lists the caller with `0 of 5` under **Left**, in
red. **Callers at their limit** counts it.

![The Right now tab with one caller at its limit on GET /api/v1/content/price_sheet, beside two rows for the console sign-in route with 5 of 5 and 1 of 5 left.](images/features-rate-limiting-right-now.png)

Each row reads:

- **Caller** is the client address with its last part hidden. With
  [PII masking](pii-masking.md) on, it reads `[redacted-ip]`. Below it is
  whose count this is: **Tenant** and its id, **Every tenant** for the
  global limit, or **No tenant** for a request that named none.
- **Endpoint** is the route or pattern the limit counts.
- **Left** is the requests left out of the burst. It turns red at 0.
- **Resets in** is the time until the whole allowance is back, such as
  `5s` or `14m 8s`. It reads `now` once the allowance is full.

A caller whose allowance has refilled stays listed for a while, so a row can
read `5 of 5`. With nobody counted, the tab reads **Nobody is near a
limit**. Only a super admin sees the callers of the global limit, because
that limit counts one address across every tenant.

</div>
<div data-path="api">

3. Read the live counters:

```bash
curl http://localhost:3001/api/admin/rate-limits/status \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists one entry per caller and limit. Here it is cut to the one
entry, with the `rule_id` shortened:

```json
{
  "buckets": [
    {
      "burst": 5,
      "client_ip": "[redacted-ip]",
      "endpoint": "GET /api/v1/content/price_sheet",
      "kind": "custom",
      "rate": 1,
      "remaining": 0,
      "reset_at": "2026-12-21T09:38:23Z",
      "rule_id": "117873ee-...",
      "tenant_id": "default"
    }
  ],
  "count": 3
}
```

- `remaining` is the requests left, and `burst` is the most the allowance
  holds.
- `reset_at` is when the allowance is full again.
- `kind` names the limit: `custom`, `protection` or `global`.
- `client_ip` hides the last part of the address. With PII masking on, it
  reads `[redacted-ip]`.

A super admin reads another tenant with `?tenant=<id>`. Entries of the global
limit reach a super admin only.

</div>
</div>

The counters are a snapshot from the engine process that answered. With more
than one replica, each counts on its own unless you [share the
limits](#share-the-limits-across-replicas). Delete the `price_sheet` rule
when you are done, as [Delete a rule](#delete-a-rule) shows.

## The sign-in protections

The two sign-in routes allow 5 failed attempts per client address. A
successful sign-in uses none of them, and it gives back none of the failures
before it. The allowance comes back one attempt every 3 minutes, so all 5 are
back after 15 minutes without a failure. Before engine 0.70.0, a successful
sign-in counted too. The two routes are:

- `POST /api/v1/auth/token`
- `POST /api/admin/auth/login`

These routes also carry a per-route limit of 5 per second with a burst of
10. Both apply, and the protection is the stricter. `PUBLIC_RATE_LIMITS`
moves the per-route limit, not the protection.

Every install also locks an account's password sign-in after 5 failures from
one address within 15 minutes. An IPv6 address counts by its /64. Fifty
failures from every address together lock it as well. The lock lasts until
the 15-minute window ends, or until the password is reset. A correct password
does not clear the failures before it. A locked sign-in gets the same answer
as a wrong password, and no setting changes this.

Other features add their own protections:

| Name | Default | Counts |
|---|---|---|
| `password-reset.email` | 1 per 5 minutes | Reset mails per address |
| `password-reset.ip` | 10 per minute | Reset requests per client address |
| `magic-link.email` | 3 per 15 minutes | Link requests per address |
| `magic-link.request-ip` | 60 per 15 minutes | Link requests per client address |
| `magic-link.verify-ip` | 120 per 15 minutes | Link redemptions per client address |
| `mfa.verify` | 5 per 5 minutes | Code checks per user |
| `mfa.setup` | 3 per hour | Authenticator setups per user |
| `builder.code_lookup` | 10 per minute | Connection codes one person may look up, approve or decline |
| `builder.connection_writes` | 120 per minute | The most writes a minute a tenant may allow one builder connection |

With `rate-limit-pro`, a super admin changes a protection and can put it back
to its shipped value. Putting it back needs no license.

<div class="paths">
<div data-path="console">

1. On the **Limits** tab, choose **Edit password-reset.email**, the pencil
   button on its row. A drawer named **password-reset.email** opens.
2. Enter `2` in **Requests**, keep `5` in **Window in minutes**, and choose
   **Save**.

   The page confirms **Protection saved.** The row reads **2 per 5 minutes**
   with a **Changed** badge, beside the shipped **1 per 5 minutes**.
3. To put it back, choose **Reset password-reset.email to its shipped value**,
   the arrow button on the row.
4. The dialog asks **Reset password-reset.email?** Choose **Reset**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/protections \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "password-reset.email", "requests": 2, "window_seconds": 300}'
```

`name` is the protection's `name` from the overview. `requests` is 1 to
100000, and `window_seconds` is 1 to 86400. The answer is `204` with no body.

To put it back, send its name to the reset route. The answer is `204` too.

```bash
curl -X POST http://localhost:3001/api/admin/rate-limits/protections/reset \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "password-reset.email"}'
```

</div>
</div>

## Write a custom rule

| Field | Meaning | Default |
|---|---|---|
| `endpoint` | `*` for every request, or `METHOD /path`. The method is `*` or one of `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`. A path segment may be a `{name}` placeholder matching one segment, and the last segment may be `*` for everything below it. Examples: `GET /api/v1/content/{schema}/{id}`, `* /api/v1/*`. | required |
| `rate` | Requests per second, more than zero. | required |
| `burst` | Bucket size, at least 1. | required |
| `enabled` | Whether the rule applies. | `true` |
| `tenant_id` | A super admin may name a tenant, or leave it empty for every tenant. Anyone else's rule is filed under their own tenant. | every tenant for a super admin, the caller's tenant for anyone else |
| `role` | Empty for every caller, a role name to match callers holding it, or `anonymous` for callers who are not signed in. | empty |
| `key_by` | `ip` counts each client address. `user` counts each signed-in account across every address it uses. A caller who is not signed in is counted by address. | `ip` |

A change to a rule reaches every replica within about ten seconds.

The **Custom rules** table pages its rules, and the line below it reads
**Rules 1 to 2 of 2**.

### Duplicate a rule

Duplicate copies a rule into a new one, so you change one field and keep the
rest. This is a console task. The API has no copy route, so send a new rule
to `POST /api/admin/rate-limits` instead.

1. On the **Limits** tab, find the rule under **Custom rules**. Choose
   **Duplicate the rule for GET /api/v1/content/price_sheet**, the copy button
   on its row. The **New rule** drawer opens with the rule's fields filled in.
2. **Endpoint** reads `GET /api/v1/content/price_sheet (copy)`. Change it to
   the endpoint the copy should count, such as `HEAD
   /api/v1/content/price_sheet`. The `(copy)` ending is not a valid endpoint,
   so **Create** refuses it with **Enter \* for every request, or a method and
   a path**.
3. **Enforce this rule** starts off, so the copy limits nothing until you
   want it to. Turn it on now, or leave it off and turn it on later with
   the pencil button on its row.
4. Choose **Create**.

The page confirms **HEAD /api/v1/content/price_sheet created.** A copy you
left off shows a **Disabled** badge, and **Enforced** then counts fewer rules
than **Custom rules**.

An admin who is not a super admin can also duplicate a rule for every
tenant. Their copy applies to their own tenant only.

### Delete a rule

Deleting a rule needs no license, so you can remove a rule after the license
lapses.

<div class="paths">
<div data-path="console">

1. On the **Limits** tab, choose **Delete the rule for HEAD
   /api/v1/content/price_sheet**, the trash button on its row.
2. The dialog asks **Delete rule HEAD /api/v1/content/price_sheet?** For an
   enforced rule it adds **That endpoint stops being limited by it
   immediately.** For a rule that is off, it says nothing changes for
   callers.
3. Choose **Delete**.

The page confirms **Rule deleted**, and the row leaves the table.

An admin who is not a super admin cannot delete a rule for every tenant. Its
row reads **Only a super admin can change a rule for every tenant.**

</div>
<div data-path="api">

Send the rule's `id`, from the answer that created it or from the rule list:

```bash
curl -X DELETE http://localhost:3001/api/admin/rate-limits/<id> \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. An `id` the engine does not hold answers
`404` with `rate-limit rule not found`.

</div>
</div>

### Warnings on the Limits tab

- **Enforced** turns to the warning color while a saved rule has **Enforce
  this rule** off.
- Without `rate-limit-pro`, **Custom rules** warns that your saved rules are
  not enforced. The engine enforces every stored rule that is switched on
  all the same, as [How it works](#how-it-works) says. To stop a rule
  without the license, delete it.
- A red warning reads **1 rule blocks every request, not only the excess.**
  A rule that is on, with a rate or a burst of zero, refuses even the first
  request. Its row shows a **Blocks everything** badge, and a rate of zero
  reads **Blocked** under **Rate**. The engine refuses a rate or burst of zero when you create or
  edit a rule. Delete the rule, or give it a rate and a burst above zero.

## Give a tenant its own limit

With `rate-limit-pro`, each tenant can set one global limit of its own. The
steps act on the tenant you are signed in to.

<div class="paths">
<div data-path="console">

1. On **Settings > Rate limits**, choose the **Tenant controls** tab. The
   **Tenant rate limits** page opens.
2. Under **Tenant limit**, choose **Set a limit**. The **Tenant limit** drawer
   opens.
3. Enter `20` in **Rate, requests per second** and `40` in **Burst**.
4. Keep **Enforce this limit** on, and choose **Save**.

The page confirms **Tenant limit saved.** The card reads **20/second, bursts
of 40** with an **Enforced** badge. **Clear** removes the limit again.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/tenant-global \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rate": 20, "burst": 40, "enabled": true}'
```

The answer is `200` with the tenant's limit. `tenant_id` names your tenant:

```json
{"id":"96cfcfe6-785e-4a05-9845-62b4f8225079","tenant_id":"default","endpoint":"*","rate":20,"burst":40,"enabled":true,"kind":"tenant_global","key_by":"ip","created_at":"2026-12-17T16:00:23.915879Z","updated_at":"2026-12-17T16:00:23.915879Z","enforced":true}
```

</div>
</div>

The tenant limit is the one the tenant's requests spend, counted per tenant
and client address. It takes the place of the per-address `RATE_LIMIT_RPS`
limit and the global limit for those requests, so each request is counted
once. With `RATE_LIMIT_BACKEND=redis`, every replica counts it in one
[shared allowance](#share-the-limits-across-replicas).

When `RATE_LIMIT_RPS` is set, a tenant limit is never higher than
`RATE_LIMIT_RPS` and `RATE_LIMIT_BURST`. A stored rate or burst above them
counts as the setting's value, so lowering either setting reaches every tenant
at once. A tenant admin who saves a higher value gets `403`, because it would
never take effect. While `RATE_LIMIT_RPS` is `0`, a tenant limit applies as
you set it.

Turning on or lowering the global limit does not lower a tenant's own limit,
because that limit takes the global limit's place. During an incident, only
`RATE_LIMIT_RPS` and `RATE_LIMIT_BURST` bound a tenant that set its own
limit.

A request counts against its address until a credential or the tenant's own
host proves its tenant. When the tenant's limit lets the request through,
the address gets that request back. A request the tenant's limit refuses
stays counted against the address. These requests run on `RATE_LIMIT_RPS`
and the global limit instead:

- requests that name no tenant
- requests to a tenant with no limit, or with its limit turned off
- requests from an address on the tenant's allow list

`GET` on the same path answers these fields:

- `tenant_global` is the tenant's own limit, or `null` when it has none.
- `engine_global` is the `RATE_LIMIT_RPS` limit, with its `rate`, `burst`
  and `setting`. It bounds the tenant's own limit, and it applies to the
  tenant's requests while the tenant has none. It is `null` while
  `RATE_LIMIT_RPS` is `0`.
- `licensed` is `true` when the license allows setting a tenant limit.
- `install_global` is the global limit. It stays in the answer for one more
  release only.

On an install with no `RATE_LIMIT_RPS` and no tenant limit, the answer is:

```json
{"engine_global":null,"install_global":{"id":"e4c9760e-2a7c-4ea9-ad2c-2376ed89c56d","endpoint":"*","rate":50,"burst":100,"enabled":false,"kind":"global","key_by":"ip","created_at":"2026-12-17T14:34:29.585606Z","updated_at":"2026-12-17T16:00:23.744373Z","enforced":false},"licensed":true,"tenant_global":null}
```

`DELETE` on the same path removes the tenant limit, answers `204` and stays
free.

## Give a public route its own limit

The public routes that need no sign-in each run on one of two limits:

- Sign-in, token and other credential routes have a limit of their own.
- Every other public route shares the general public limit, such as locale
  resolve, search and media reads. It allows 50 requests a second per address
  with a burst of 100, and `PUBLIC_RATE_LIMIT_GLOBAL` sets it.

With `rate-limit-pro`, a super admin gives one of those routes a limit of its
own, higher or lower than the general one. Console 0.35.0 has no screen for
these limits, so set, read and reset them with the API:

```bash
curl -X PUT http://localhost:3001/api/admin/rate-limits/public-routes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"endpoint": "GET /api/v1/localization/resolve", "requests": 600, "window_seconds": 1}'
```

The answer is `204`. The limit replaces the general one on that route, and
requests to it no longer count against the general limit. A `HEAD` request
follows its `GET` route. Every replica picks a change up within ten seconds.

Only a route on the general limit takes a limit of its own. A route under
`/auth`, or one with a limit of its own, answers `422`. Only
`PUBLIC_RATE_LIMITS` moves those.

`GET` on the same path lists the routes you can choose from:

- `licensed` is `true` when the license allows a route limit.
- `general` is the general public limit, with its `rate`, `burst` and
  `setting`.
- `routes` lists each route on the general limit, with its `custom` limit or
  `null`.
- `inactive` lists any stored limit that no longer applies.
- `also_applies` lists the limits a request to the route still has to pass,
  such as `RATE_LIMIT_RPS` and the global limit. A raise above one of those
  is capped by it.

`POST /api/admin/rate-limits/public-routes/reset` with `{"endpoint": ...}`
puts a route back on the general limit and needs no license. A stored limit
keeps applying if the license lapses.

## Block or allow addresses

With `rate-limit-pro`, each tenant keeps allow and deny entries. Each entry is
an address or a CIDR range, and a tenant holds up to 500.

<div class="paths">
<div data-path="console">

1. On **Tenant rate limits**, choose **New address** in the **Deny list**
   card. The **New address** drawer opens with **Deny** chosen under **List**.
2. Enter `203.0.113.0/24` in **Address or range** and `scraper` in **Note**.
3. Choose **Create**.

The page confirms **Added 203.0.113.0/24 to the deny list**, and the range
appears in the **Deny list** card.

![Adding a range to the deny list with a note.](../tutorial/media/rate-limits-deny-address.mp4)

![Tenant rate limits with no limit of the tenant's own, an office range on the allow list and a scraper range on the deny list, at 2 of 500 entries.](images/rate-limiting-tenant.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/rate-limits/ip-rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cidr": "203.0.113.0/24", "list": "deny", "note": "scraper"}'
```

The answer is `201` with the entry. Keep its `id` to delete it later:

```json
{"id":"373c27d9-72d2-411c-9c6b-bbd951a2e496","cidr":"203.0.113.0/24","list":"deny","note":"scraper","created_at":"2026-12-17T16:00:23.932187431Z"}
```

</div>
</div>

- A deny entry answers `403` with `requests from this address are not allowed`
  to the tenant's requests from that range. It spares a super admin until
  their session token expires, 15 minutes after it was issued by default. It
  then refuses the renewal and the next sign-in, a super admin's included.
- With several tenants, a sign-in or a renewal meets a tenant's lists only on a
  domain mapped to that tenant.
- An allow entry wins over a deny entry. It also exempts the address from the
  tenant's own rules and its tenant limit. It never exempts the address from
  `RATE_LIMIT_RPS`, the global limit or the sign-in protections.
- An entry that would deny the address you are calling from answers `409`, so
  an admin cannot lock themselves out. A super admin's entry is saved without
  this check. Add your own address to the allow list before you deny a range
  around it, or you lose access from there when your session token expires.

The three `409` refusals carry a `code` beside the message, so a client can
tell them apart without reading the text. The codes are
`rate_limit.self_lockout`, `rate_limit.list_full` and
`rate_limit.duplicate_entry`. Adding the same range twice answers:

```json
{"code":"rate_limit.duplicate_entry","error":"that range is already on the list"}
```

`GET /api/admin/rate-limits/ip-rules` answers the `rules`, `licensed` and
`limits`. `limits` counts the entries, as `{"entries": {"current": 3, "limit": 500}}`.
`DELETE /api/admin/rate-limits/ip-rules/{id}` removes one entry and stays
free.

## See what was refused

Every install counts refused requests per tenant, per rule or address entry,
and per minute. It keeps seven days of counts and stores no address. Reading
them needs `rate-limit-pro`.

Each refusal of a tenant's request is counted under that tenant, whichever
limit refused it:

- its own rules and address entries
- the sign-in protections
- the global limit, as kind `global`

A refusal by the allowance shared through Redis is counted under the
tenant's own limit when that limit refused it. Otherwise it counts as kind
`global` with the rule id `shared`.

<div class="paths">
<div data-path="console">

1. On **Settings > Rate limits**, choose the **Refusal history** tab.
2. Choose **Last hour**, **Last day** or **Last week**.

The page counts the requests refused in that window. Each row names what
refused them under **Refused by**, such as **Protection** or **Custom rule**,
with the route or address, the count and the last refusal.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/rate-limits/history?hours=24" \
  -H "Authorization: Bearer $TOKEN"
```

The answer starts like this, with one entry per rule and minute:

```json
{
  "hours": 24,
  "licensed": true,
  "total_refused": 37,
  "minutes": [
    {
      "minute": "2026-12-17T16:00:00Z",
      "rule_id": "b14e84a6-2526-4fac-9314-190e4dd42113",
      "kind": "custom",
      "endpoint": "GET /api/v1/*",
      "refused": 4
    }
  ]
}
```

</div>
</div>

`minutes` is newest first and holds at most 5,000 entries. `kind` is
`custom`, `protection`, `global`, `tenant_global` or `deny`. `hours` goes from
1 to 168 and defaults to 24. The route reads the caller's own tenant. A super
admin reads another tenant's history by naming that tenant in the
`X-Tenant-ID` header.

## What a limited client sees

A refused request answers `429` with `Retry-After`, the seconds until one
request is allowed again. The body names the limit:

```json
{"error":"rate limit exceeded","limit":5,"remaining":0,"reset_at":"2026-12-17T16:13:50Z"}
```

| Header | Value |
|---|---|
| `RateLimit-Limit` | The requests the limit allows when it is full. |
| `RateLimit-Remaining` | The requests left after this one. |
| `RateLimit-Reset` | The Unix time, in seconds, when the whole allowance is back. `reset_at` names the same moment. |
| `RateLimit-Policy` | `<limit>;w=<seconds>`, where the window is the time the limit takes to refill. A limit that never refills sends none. |

On a sign-in route, the five attempts read `5;w=900`, with a remaining count
of 4 down to 0. An attempt refused right after the fifth answers
`Retry-After: 180`, and the wait shrinks as the allowance refills.

The headers appear only on a request that some limit counted. A request its
tenant's own limit counts carries that limit in the headers, not
`RATE_LIMIT_RPS`. The exception is a rule closer to refusing it that also
matched.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `TRUSTED_PROXIES` | Comma-separated CIDR ranges allowed to set `X-Forwarded-For`. Empty ignores the header and counts the connecting address. | empty |
| `RATE_LIMIT_RPS` | A per-address limit on every request, set at start. A tenant's own limit takes its place for that tenant's requests. `GET` requests to `/healthz`, `/readyz` and `/startup` are never counted, so health probes are never limited. `/healthz` and `/readyz` answer from a check at most a second old. `0` turns it off, which production refuses. | `0` |
| `RATE_LIMIT_BURST` | Burst for that limit. | twice `RATE_LIMIT_RPS` |
| `RATE_LIMIT_BACKEND` | `redis` counts the `RATE_LIMIT_RPS` limit and every tenant's own limit in Redis, shared by every replica. Needs `RATE_LIMIT_RPS` above `0`. | `memory` |
| `RATE_LIMIT_REDIS_URL` | Redis for the shared count. Falls back to `REDIS_URL`, then `redis://localhost:6379/0`. | unset |
| `PUBLIC_RATE_LIMITS` | Overrides the per-route limits on public routes, as comma-separated `METHOD:/pattern=rate:burst` entries, such as `POST:/api/admin/auth/login=10:50`. The pattern is the route exactly as the overview's `engine` list shows it, braces included. A route you do not name keeps its own limit, and a malformed entry stops the engine from starting. | unset |
| `PUBLIC_RATE_LIMIT_GLOBAL` | The general public limit, per address over every public route with no limit of its own, as `rate:burst`. Raise it where many callers share one address, such as a proxy or a CDN. | `50:100` |

`RATE_LIMIT_PER_TENANT` is no longer read. An install that set it now counts
a tenant without its own limit against its address's global allowance. That
allowance is shared with the requests that name no tenant. If you set
`LYEVE_PLUGINS`, include `rate-limit` in it.

## Share the limits across replicas

Each replica keeps its own counters unless `RATE_LIMIT_BACKEND=redis` is set,
so N replicas admit N times every limit. With it, every replica draws from one
allowance in Redis, and a client sees the limits one engine would give it:

- The same rate, burst and key as one engine, so the headers and `Retry-After`
  read the same on every replica.
- A tenant with its own limit is counted per tenant and address at that limit,
  never above `RATE_LIMIT_RPS` and `RATE_LIMIT_BURST`.
- Everyone else is counted per address against `RATE_LIMIT_RPS`. An IPv6
  client is counted by its /64, so one host cannot spend a fresh allowance from
  each address in its block.

Two things differ from one engine:

- A request its tenant's own limit refuses spends nothing from the address's
  shared allowance.
- A request the instance sends to itself is counted under the instance's own
  address.

The shared allowance is free on every install.

## Routes

Every route needs the `admin` or `super_admin` role.

<details>
<summary>Rate limit routes</summary>

| Method | Path | Purpose | Also needs |
|---|---|---|---|
| `GET` | `/api/admin/rate-limits` | List rules, paginated with `limit` and `offset`. `?kind=global`, `protection`, `custom` or `tenant_global` narrows the list. | |
| `POST` | `/api/admin/rate-limits` | Create a custom rule. `201`. | `rate-limit-pro` |
| `GET` | `/api/admin/rate-limits/overview` | The license state, the global limit, and for a super admin the protections and the per-route limits. | |
| `PUT` | `/api/admin/rate-limits/global` | Set the global limit: `rate`, `burst`, `enabled`. | super admin |
| `PUT` | `/api/admin/rate-limits/protections` | Change a protection: `name`, `requests`, `window_seconds`. `204`. | super admin and `rate-limit-pro` |
| `POST` | `/api/admin/rate-limits/protections/reset` | Return a protection to its shipped value: `name`. `204`. | super admin |
| `GET` | `/api/admin/rate-limits/status` | Live counters for the caller's tenant, with client addresses redacted. A super admin may pass `?tenant=`. | |
| `GET` | `/api/admin/rate-limits/{id}` | Fetch one rule. | |
| `PUT` | `/api/admin/rate-limits/{id}` | Update a custom rule. | `rate-limit-pro` |
| `DELETE` | `/api/admin/rate-limits/{id}` | Delete a custom rule. `204`. | |
| `GET` | `/api/admin/rate-limits/tenant-global` | The tenant's own limit, the engine limit that applies while it has none, and `licensed`. | |
| `PUT` | `/api/admin/rate-limits/tenant-global` | Set the tenant's limit: `rate`, `burst`, `enabled`. | `rate-limit-pro` |
| `DELETE` | `/api/admin/rate-limits/tenant-global` | Remove the tenant's limit. `204`. | |
| `GET` | `/api/admin/rate-limits/ip-rules` | The tenant's address entries, `licensed` and `limits.entries`. | |
| `POST` | `/api/admin/rate-limits/ip-rules` | Add `cidr` to `list` (`allow` or `deny`), with an optional `note`. `201`. | `rate-limit-pro` |
| `DELETE` | `/api/admin/rate-limits/ip-rules/{id}` | Remove an address entry. `204`. | |
| `GET` | `/api/admin/rate-limits/history` | Refused requests for your tenant. Query: `hours`. | `rate-limit-pro` |
| `GET` | `/api/admin/rate-limits/public-routes` | The general public limit, the routes on it with their own limits, and the limits beside them. | super admin |
| `PUT` | `/api/admin/rate-limits/public-routes` | Give a route on the general limit its own: `endpoint`, `requests`, `window_seconds`. `204`. | super admin and `rate-limit-pro` |
| `POST` | `/api/admin/rate-limits/public-routes/reset` | Put a route back on the general limit: `endpoint`. `204`, or `404` when it had none. | super admin |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `429` | `rate limit exceeded` | A limit refused the request. |
| `402` | `payment_required` | The write needs `rate-limit-pro`. |
| `400` | `endpoint must be "*" or "METHOD /path", where a segment may be {name} and the last may be *` | The pattern is not one the matcher accepts. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `endpoint is required` | A new rule has no `endpoint`. |
| `400` | `rate must be positive` or `burst must be positive` | A value is zero or negative. |
| `400` | `key_by must be "ip" or "user"` | Unknown `key_by`. |
| `400` | `role must be 1 to 64 letters, digits or _ . : -` | The role name has other characters. |
| `400` | `kind must be "global", "protection", "custom" or "tenant_global"` | Unknown `?kind=` on the rule list. |
| `400` | `requests must be between 1 and 100000` | A protection or route value is out of range. |
| `400` | `window_seconds must be between 1 and 86400` | A protection or route window is out of range. |
| `403` | `super_admin required to change the global limit` | An admin tried to change the global limit. |
| `403` | `super_admin required to change an auth limit` | An admin tried to change or reset a protection. |
| `403` | `super_admin required to name another tenant` | An admin passed `?tenant=` to the status route. |
| `403` | `super_admin required to read the public route limits` or `super_admin required to change a public route limit` | An admin called a public route limit route. |
| `422` | `only a public route on the general limit takes a limit of its own: a route with its own limit is moved by PUBLIC_RATE_LIMITS` | The route has a limit of its own, sits under `/auth`, or is not served. |
| `404` | `rate-limit rule not found` or `no such protection` | Unknown id or name. |
| `404` | `this route has no limit of its own` | A public route reset for a route that had none. |
| `409` | `the global limit is changed through /api/admin/rate-limits/global` | `PUT` or `DELETE` on the global limit through `/{id}`. |
| `409` | `a built-in protection is changed through /api/admin/rate-limits/protections` | `PUT` or `DELETE` on a protection through `/{id}`. |
| `409` | `a tenant's global limit is changed through /api/admin/rate-limits/tenant-global` | `PUT` or `DELETE` on a tenant limit through `/{id}`. |
| `400` | `cidr must be an address or a CIDR range`, `list must be "allow" or "deny"`, `note contains invalid characters` | An address entry is malformed. |
| `400` | `hours must be between 1 and 168` | The history range is out of bounds. |
| `400` | `the history is read for the request's own tenant` | `?tenant=` on the history route. |
| `403` | `a tenant limit may not be looser than the engine-wide limit` | A tenant admin's rate or burst is above `RATE_LIMIT_RPS` or `RATE_LIMIT_BURST`, so it would never take effect. |
| `403` | `requests from this address are not allowed` | A deny entry refused the request. |
| `403` | `no tenant resolved for this request` | A tenant route was called with no tenant, so it has nothing to act on. |
| `404` | `address entry not found`, `tenant not found` | Unknown entry, or a tenant the install does not hold. |
| `409` | `that range is already on the list`, code `rate_limit.duplicate_entry` | The range is already listed. |
| `409` | `a tenant holds at most 500 address entries`, code `rate_limit.list_full` | The tenant is full. |
| `409` | `this entry would refuse the address you are calling from`, code `rate_limit.self_lockout` | A deny entry that would lock you out. |

</details>

## Related

- [Captcha](captcha.md): a challenge after repeated failed sign-ins.
- [Web application firewall](web-application-firewall.md): block attack
  payloads.
- [Harden your instance](../how-to/secure-your-instance.md#7-turn-on-rate-limiting):
  the production settings.
- [Scaling](../scaling/index.md): shared counters across replicas.
