---
title: Web application firewall
description: Block SQL injection, cross-site scripting, path traversal and other attacks before they reach the API. Tune the rules and review what was caught.
sidebar:
  order: 77
covers:
  console: ["/admin/settings/security"]
  api:
    - "DELETE /api/admin/waf/false-positives/{id}"
    - "DELETE /api/admin/waf/violations"
    - "GET /api/admin/waf/config"
    - "GET /api/admin/waf/false-positives"
    - "GET /api/admin/waf/rules"
    - "GET /api/admin/waf/rules/{id}"
    - "GET /api/admin/waf/stats"
    - "GET /api/admin/waf/violations"
    - "POST /api/admin/waf/false-positives"
    - "POST /api/admin/waf/rules"
    - "PUT /api/admin/waf/config"
    - "PUT /api/admin/waf/rules/{id}"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Requires** a license with the `waf` feature. See [pricing](https://lyeve.com/pricing/).

The web application firewall inspects every request to both APIs. It blocks
the ones that look like attacks before any handler runs. It ships with 36 or
37 built-in rules, depending on your database. Every match is logged, so you
can see what it caught and tune what it gets wrong.

:::tip[Best for]
- **An instance on the public internet.** SQL injection, cross-site
  scripting, path traversal, command injection, server-side request forgery
  and tenant injection are refused before a handler runs.
- **Blocking a path you retired.** Your own regular expression, for your
  tenant, blocks or logs anything that matches.
- **Catching a probe that trips several small rules.** Rules set to log only
  still add to a request's score, and a high enough score blocks it.
- **Seeing who is probing you.** Every match is logged with the rule, the
  path, the client address and the user agent.
:::

:::note[Use something else when]
- You want to limit request volume. Use [rate limiting](rate-limiting.md).
- You want to stop password guessing. See [captcha](captcha.md) and
  [trusted devices](trusted-devices.md).
:::

## How it works

The firewall reads the path, query string, headers, cookies and body of each
request. It decodes encoded input first. It reads JSON, form and multipart
bodies field by field.

Each match adds the rule's severity to the request's score:

| Severity | Score |
|---|---|
| `critical` | 5 |
| `high` | 3 |
| `medium` | 2 |
| `low` | 1 |

A request is blocked in two cases:

- A rule whose action is `block` matches.
- The total score is above the anomaly threshold, which is `5` by default.

A match that does not block is still logged.

These are not inspected:

- Sign-in routes under `/api/admin/auth/`, the firewall's own routes under
  `/api/admin/waf/`, and first-run setup at `/api/admin/setup`.
- The body of a write (`POST`, `PUT`, `PATCH`) to `/api/admin/content`,
  `/api/admin/content/*` or `/api/v1/content/*`. A content entry is stored as
  data and never run as a query. The path, query string, headers and cookies
  of those requests are still inspected.
- The contents of an uploaded file. Its file name is still inspected.
- The part of a body beyond `max_inspect_body_bytes`, 128 KiB by default. The
  whole body still reaches the API.

A request with an oversized address or headers is refused before any rule
runs:

| Part of the request | Limit | Answer |
|---|---|---|
| The path and query string together | 16 KiB | `414` with `request URI too long` |
| All headers together, names and values | 32 KiB | `431` with `request header fields too large` |

The firewall refuses the whole request instead of reading part of it, so
padding cannot carry an attack past the rules. The sign-in, firewall and setup
routes above are exempt from these two limits as well.

There is no switch that turns inspection off. To stop a rule from blocking,
set it to log only.

## Turn it on

1. Run the engine with a license that carries `waf`, and restart it. The
   built-in rules apply from that start. If you set `LYEVE_PLUGINS`, include
   `waf` in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).
2. Check that the firewall is enforcing, as the next section shows.
3. Watch the violation log for a few days. Add exceptions for false positives
   before you tighten anything.

## Check that it is enforcing

You need an account with the `super_admin` role.

<div class="paths">
<div data-path="console">

1. In the console's sidebar, open **Settings > Security**.
2. Find **Web application firewall** under **Controls**.

The row's badge reads **Enforcing**.

![The Security page under Settings, with the Web application firewall row under Controls showing the Enforcing badge.](images/waf-security-controls.png)

</div>
<div data-path="api">

You need a token for that account in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

1. Ask for the security report:

   ```bash
   curl http://localhost:3001/api/admin/security/controls \
     -H "Authorization: Bearer $TOKEN"
   ```

2. Find the entry whose `control` is `waf`:

   ```json
   {"control": "waf", "status": "PASS", "detail": "waf middleware active (normalization via engine.Match)"}
   ```

`PASS` means the firewall is inspecting requests.

</div>
</div>

## Try it

Console v0.35.0 has no screen for the rules, the violation log, exceptions
or the firewall's settings. The steps below use the engine API.

You need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

1. List the rules:

   ```bash
   curl http://localhost:3001/api/admin/waf/rules \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer is a list of every rule. The first one:

   ```json
   {
     "id": "SQLI-001",
     "name": "UNION SELECT injection",
     "description": "Detects UNION SELECT injection attempts across all query/body/header/cookie targets.",
     "category": "sqli",
     "severity": "critical",
     "action": "block",
     "pattern": "(?i)\\bUNION\\s+(?:ALL\\s+)?SELECT\\b",
     "targets": ["query_string", "body", "headers", "cookie"],
     "enabled": true,
     "order": 1
   }
   ```

   `id` names the rule in every other call. `action` is `block` or `log`.
   `targets` names the parts of a request the rule reads.

2. Send a request that looks like SQL injection to the content API:

   ```bash
   curl -i "http://localhost:3002/api/v1/content/post?q=1%20UNION%20SELECT%20password%20FROM%20users"
   ```

   The firewall answers `403` before the content API reads the request:

   ```http
   HTTP/1.1 403 Forbidden
   Content-Type: application/json
   X-Waf-Block: true

   {"code":"waf_blocked","error":"request blocked by WAF","matches":1,"score":5}
   ```

   The real answer carries more headers. `matches` counts the rules that
   matched, and `score` is their total. The answer never names a rule, so a
   caller cannot learn which pattern to work around.

3. Find the match in the violation log:

   ```bash
   curl "http://localhost:3001/api/admin/waf/violations?category=sqli&limit=1" \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {
     "data": [
       {
         "action": "block",
         "category": "sqli",
         "client_ip": "[redacted-ip]",
         "created_at": "0001-01-01T00:00:00Z",
         "id": 30,
         "method": "GET",
         "param": "query_string",
         "path": "/api/v1/content/post",
         "rule_id": "SQLI-001",
         "rule_name": "UNION SELECT injection",
         "severity": "critical",
         "target": "query_string",
         "tenant_id": "default",
         "timestamp": "2026-12-19T07:17:09.160805Z",
         "user_agent": "curl/8.18.0",
         "value": "UNION SELECT"
       }
     ],
     "limit": 1,
     "offset": 0,
     "total_count": 8
   }
   ```

   `timestamp` is when the request arrived. `created_at` is not filled in on
   this list, so read `timestamp`. `value` is the text the rule matched, cut
   to 200 bytes, and `total_count` counts every logged match in the category. `client_ip`
   reads `[redacted-ip]` when [PII masking](pii-masking.md) runs, and the
   caller's address otherwise.

4. Read the summary:

   ```bash
   curl http://localhost:3001/api/admin/waf/stats \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {
     "by_category": {"sqli": 8, "ssrf": 22},
     "by_severity": {"critical": 23, "high": 7},
     "enabled_rules": 37,
     "last_24h": 6,
     "top_rules": [
       {"count": 21, "rule_id": "SSRF-004", "rule_name": "Internal IP as a URL host in a body"},
       {"count": 7, "rule_id": "SQLI-003", "rule_name": "OR 1=1 / AND 1=1 always-true"},
       {"count": 1, "rule_id": "SQLI-001", "rule_name": "UNION SELECT injection"},
       {"count": 1, "rule_id": "SSRF-002", "rule_name": "Metadata service endpoints"}
     ],
     "total": 30,
     "total_rules": 37,
     "window_days": 30
   }
   ```

   `total`, `by_category`, `by_severity` and `top_rules` count your tenant's
   logged matches from the last 30 days, which `window_days` names. The
   window is fixed and takes no parameter. `last_24h` counts the matches
   from the last day. `total_rules` and `enabled_rules` count the built-in
   rules and your custom ones.

## Tune a rule

Set a rule to log only:

```bash
curl -X PUT http://localhost:3001/api/admin/waf/rules/SQLI-003 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "log"}'
```

The answer is the rule as it now applies:

```json
{"id":"SQLI-003","name":"OR 1=1 / AND 1=1 always-true","description":"Detects classic always-true SQL injection patterns.","category":"sqli","severity":"high","action":"log","pattern":"(?i)\\b(?:OR|AND)\\s+\\d+\\s*=\\s*\\d+\\b","targets":["query_string","body"],"enabled":true,"order":3,"tenant_id":"default"}
```

Send `{"enabled": false}` to turn a rule off, and `{"action": "block"}` to
make it block again. A change to a built-in rule is saved as an override for
your tenant, and `tenant_id` names that tenant.

## Add your own rule

```bash
curl -X POST http://localhost:3001/api/admin/waf/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "CUSTOM-001",
    "name": "Block the legacy export path",
    "description": "The old export endpoint was removed",
    "category": "custom",
    "severity": "high",
    "action": "block",
    "pattern": "(?i)/legacy-export",
    "targets": ["path"],
    "enabled": true
  }'
```

The answer is `201` with the rule, now carrying your tenant in `tenant_id`.
From then on, a request to a path such as `/api/v1/legacy-export` gets
`403` with `waf_blocked` and a `score` of `3`.

A custom rule applies to requests of the tenant that created it. A custom
rule whose `id` matches a built-in one replaces it for the tenant.

| Field | Values |
|---|---|
| `id` | Required. Use an id of your own, because a second rule with the same id is not refused. |
| `category` | `sqli`, `xss`, `path_traversal`, `tenant_injection`, `command_injection`, `ssrf` or `custom` |
| `severity` | `critical`, `high`, `medium` or `low`. Any other value scores 0. |
| `action` | `block` or `log` |
| `pattern` | A Go regular expression |
| `targets` | Any of `path`, `query_string`, `body`, `headers` and `cookie` |

A pattern that does not compile is refused with `422`.

### How many rules fit

Your patterns run on every request to your tenant, so their size is limited.
The engine compiles each pattern into instructions and counts them. A plain
character takes about one, and a counted repeat such as `\d{4}` counts once
for each repetition.

- All custom rules of a tenant share a budget of 80 instructions. The rule
  above takes 16, so five of that size fill it. `/wp-admin` takes 11, and
  `sqlmap` takes 8.
- Turning a built-in rule off, or changing its action, spends nothing. Your
  change keeps the pattern the rule had then, so it counts once an upgrade
  changes that rule's pattern.

A rule that would pass the budget is refused with `422`, and the message
names the total. A custom rule cannot be deleted, and one you turn off still
counts. Test a pattern in a Go regular expression tester before you save it.

A rule saved before engine v0.68.0 can be over these limits. The engine skips
a rule whose own pattern is over a limit. It goes through the others in the
order they were saved and keeps each one that still fits the budget. It logs a
warning with the id of each skipped rule whenever it loads the rules.
A rule whose own pattern is over a limit cannot be changed or turned off
either, so create a replacement with a smaller pattern.

## Add an exception

When a rule matches traffic it should not, exempt that rule on a path:

```bash
curl -X POST http://localhost:3001/api/admin/waf/false-positives \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rule_id": "XSS-002", "path_glob": "/api/v1/forms/*", "param_name": "*", "reason": "Support form accepts HTML"}'
```

The answer is `201` with the exception:

```json
{"id":1,"rule_id":"XSS-002","path_glob":"/api/v1/forms/*","param_name":"*","reason":"Support form accepts HTML","tenant_id":"default","created_at":"2026-12-19T07:17:09.240216839Z"}
```

The exception applies to your tenant at once. The fields:

- `rule_id`: the rule to exempt, from the rule list or the violation log.
- `path_glob`: the paths it covers. A `*` matches any run of characters,
  slashes included.
- `param_name`: the part of the request it covers. It is compared with the
  `param` of a logged match. `*` matches any part. For a header or cookie,
  name that header or cookie. For the path, query string and body, write
  `path`, `query_string` or `body`.
- `reason`: a note for whoever reads the list later.

`GET /api/admin/waf/false-positives` lists the exceptions. Delete one with
`DELETE /api/admin/waf/false-positives/{id}`, using the `id` from the answer
above. It answers `204`.

## Let a private network through

Rule `SSRF-004` blocks a request body that names a private IP address as the
host of a URL. A database, broker or log sink on your own network has such an
address, so saving its URL gets `403`. List its network in
`WAF_ALLOWED_PRIVATE_NETWORKS` to let that request through.

The value is a comma-separated list of CIDR ranges or single addresses, such
as `10.20.0.0/16`. Each entry must sit inside a private, loopback or
unique-local range, and link-local addresses are never allowed. The list
applies only to admin requests from an `admin` or `super_admin`. The route
that takes the address still runs its own outbound check.

You can set it as an environment variable before the engine starts, or save
it while the engine runs. Saving needs the `super_admin` role and applies at
once.

<div class="paths">
<div data-path="console">

1. In the console's sidebar, open **Operations > Plugins**, then **WAF**.
2. Select **Settings**. The **Configuration** page opens with the firewall's
   setting, `WAF_ALLOWED_PRIVATE_NETWORKS`.
3. Type the networks, such as `10.20.0.0/16`, and select **Save**.

</div>
<div data-path="api">

1. Save the setting:

   ```bash
   curl -X PUT http://localhost:3001/api/admin/config \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"values": {"WAF_ALLOWED_PRIVATE_NETWORKS": "10.20.0.0/16"}}'
   ```

2. Read the answer:

   ```json
   {"saved":[{"key":"WAF_ALLOWED_PRIVATE_NETWORKS","source":"admin","value":"10.20.0.0/16","editable":true}]}
   ```

To remove the saved value, send `null` as the value.

</div>
</div>

A saved entry outside the private ranges is stored but not used. The
firewall keeps the networks it had, and the engine log names the bad entry.
[Change a setting](../how-to/change-a-setting.md) covers the other places a
setting can live.

## Clean up the log

`DELETE /api/admin/waf/violations?older_than_hours=720` deletes your tenant's
entries older than 720 hours and answers `{"pruned": <count>}`. Without a
valid value it deletes entries older than 30 days.

The violation list takes these query parameters:

- `rule_id`, `category` and `severity` filter by those fields.
- `since` keeps entries from that time on, in RFC 3339 form such as
  `2026-12-01T00:00:00Z`. A value in another form is ignored.
- `limit` sets the page size, 50 by default and at most 500. `offset` skips
  that many entries.

A logged entry keeps only the text a rule matched, never the rest of the
request. A match in a JSON or form body that holds a password, token, secret,
API key or one-time code field keeps that field's value as `[redacted]`. When
the match needs the field's own text, `value` reads `[redacted]` alone.

The firewall keeps every logged violation until something deletes it. To
delete old entries on a schedule, set `WAF_VIOLATION_RETENTION_DAYS` to the
number of days to keep:

```bash
WAF_VIOLATION_RETENTION_DAYS=90
```

With a value above zero, the instance deletes older violations at start and
then every hour. The sweep covers every tenant, and also the entries from
requests that matched no tenant, which the route above cannot reach. Unset,
`0`, a negative value or a value that is not a number keeps every entry. A
value that is not a number also logs a warning at start.

Each entry stores the client IP address of the request, which is personal
data. Choose a retention period that fits your privacy obligations.

## Settings

Settings apply to the whole instance, so only a `super_admin` changes them:

```bash
curl -X PUT http://localhost:3001/api/admin/waf/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"anomaly_threshold": 8, "max_inspect_body_bytes": 131072, "max_violation_body_length": 500}'
```

The answer holds the settings now in force:

```json
{"anomaly_threshold":8,"max_violation_body_length":500,"max_inspect_body_bytes":131072}
```

A `PUT` changes only the settings it sends. A setting left out keeps its
saved value, or its default when none is saved.

| Setting | What it does | Default |
|---|---|---|
| `anomaly_threshold` | A request whose score is above this is blocked. `0` becomes `5`, and a negative value is refused with `400`. | `5` |
| `max_inspect_body_bytes` | How much of a body is inspected. `0` takes the default, `-1` inspects whole bodies. | `131072` |
| `max_violation_body_length` | How many bytes of a matched value a logged violation keeps, cut between characters. `0` keeps none. A match is already cut to 200 bytes and marked with `...`, so a higher setting keeps no more. | `500` |

Inspecting whole bodies costs CPU on requests that need no credential. Raise
the limit with care.

Saved settings apply again after a restart. `GET /api/admin/waf/config`
shows the ones in force.

Two environment variables apply to the whole instance:

| Variable | What it does | Default |
|---|---|---|
| `WAF_ALLOWED_PRIVATE_NETWORKS` | Private networks a URL in an admin request body may name, as [Let a private network through](#let-a-private-network-through) shows. | none |
| `WAF_VIOLATION_RETENTION_DAYS` | Deletes logged violations older than this many days, at start and then every hour, for every tenant. Zero, a negative number or a value that is not a number keeps every entry. | unset, so every entry stays |

:::caution
If the license lapses, the firewall's routes answer `402`. Inspection and
blocking go on with the rules already loaded.
:::

## Routes

<details>
<summary>Firewall routes</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/waf/rules` | `admin` | List rules |
| `POST` | `/api/admin/waf/rules` | `admin` | Add a custom rule. `201` |
| `GET` | `/api/admin/waf/rules/{id}` | `admin` | Read a rule |
| `PUT` | `/api/admin/waf/rules/{id}` | `admin` | Change a rule's `action` or `enabled` |
| `GET` | `/api/admin/waf/violations` | `admin` | List violations, paginated |
| `DELETE` | `/api/admin/waf/violations` | `admin` | Delete old violations |
| `GET` | `/api/admin/waf/false-positives` | `admin` | List exceptions, paginated |
| `POST` | `/api/admin/waf/false-positives` | `admin` | Add an exception. `201` |
| `DELETE` | `/api/admin/waf/false-positives/{id}` | `admin` | Remove an exception. `204` |
| `GET` | `/api/admin/waf/config` | `admin` | Read the settings |
| `PUT` | `/api/admin/waf/config` | `super_admin` | Change the settings |
| `GET` | `/api/admin/waf/stats` | `admin` | Violation statistics |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `403` | `request blocked by WAF` | The firewall blocked the request. |
| `404` | `The requested endpoint does not exist.` | The instance started without a license that carries `waf`. |
| `402` | `payment_required` | The license stopped carrying `waf` while the instance was running. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `rule.id is required` | A custom rule had no id. |
| `422` | `the custom rules' patterns would compile to 96 instructions, over the tenant's budget of 80` | The new rule does not fit beside the tenant's other custom rules. |
| `422` | `pattern costs too much to run: it compiles to 102 instructions, over the limit of 80` | One pattern is larger than the whole budget. |
| `422` | `pattern costs too much to run: a repeat of 101 passes the limit of 100` | A counted repeat in the pattern is over 100. |
| `422` | `invalid pattern: ...` | The pattern is not a valid Go regular expression. |
| `422` | `this rule cannot be saved because its pattern costs too much to run: ...` | You changed a rule whose stored pattern is over a limit. Create a replacement with a smaller pattern. |
| `414` | `request URI too long` | The path and query string are over 16 KiB together. |
| `431` | `request header fields too large` | The headers are over 32 KiB together. |
| `409` | `maximum custom rules (500) reached` | The tenant stores 500 rules, most of them saved before engine v0.68.0 set the budget. |
| `404` | `rule not found` | No rule with that id. |
| `400` | `rule_id is required` | An exception named no rule. |
| `403` | `only a super admin may scope a false positive outside its own tenant` | An admin set another tenant on an exception. |
| `400` | `validation failed on field "anomaly_threshold": failed on 'min=0'` | A setting was below its minimum. |

</details>

## Related

- [Rate limiting](rate-limiting.md): limits on request volume.
- [Captcha](captcha.md): a challenge after failed sign-ins.
- [Harden your instance](../how-to/secure-your-instance.md): the production
  settings.
