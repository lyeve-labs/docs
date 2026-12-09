---
title: PII masking
description: "Mask emails, phone numbers, IP addresses, card numbers, SSNs and tokens in API responses and logs. Add your own patterns and see who received them."
sidebar:
  order: 51
---

> **Requires** a license with the `pii-mask` feature. See [pricing](https://lyeve.com/pricing/).

PII masking replaces personal data with a placeholder before it leaves the
instance, so `ada@example.com` in a response becomes `[redacted-email]`. It
masks log lines too, and keeps a log of who received a response that carried
personal data. What is stored stays as it was written. Only what goes out is
masked.

:::tip[Best for]
- **A safety net on the public API.** An editor pastes a phone number into an
  article body, and readers of the Content API see `[redacted-phone]`.
- **Clean logs.** Email addresses, IP addresses and bearer tokens are masked
  before a log line is written, so a log shipper never receives them.
- **Your own identifiers.** Add a pattern for staff numbers, customer ids or
  account numbers, test it on a sample, and it applies to the next response.
- **Showing who saw personal data.** The access log names the account, its role
  and the kinds of data each response carried.
:::

:::note[Use something else when]
- You need to stop a role reading a content type or field at all. Roles and
  [access rules](access-rules.md) decide who may read a record. Masking only
  catches what they let through.
:::

## How it works

Every response body from the Content API (`/api/v1/*`) and the Admin API passes
through the rules, in priority order, lowest first. Each match is replaced.
When a signed-in caller receives a response that matched, the access log
records the caller and the kinds of data it held. Log messages and their string
fields go through the built-in rules before they are written. Your own rules
apply to responses only.

| Rule | Replaced with | Priority |
|---|---|---|
| `TOKEN` | `[redacted-token]` | 5 |
| `EMAIL` | `[redacted-email]` | 10 |
| `PHONE` | `[redacted-phone]` | 20 |
| `IP` | `[redacted-ip]`, for IPv4 and IPv6 addresses | 30 |
| `CREDIT_CARD` | `[redacted-cc]`, only for numbers that start with a card issuer's prefix and pass the Luhn check | 40 |
| `SSN` | `[redacted-ssn]` | 50 |

The `IP` rule masks an IPv4 address such as `203.0.113.7`, and an IPv6 address
in any of the forms it is written in:

- Full or compressed, such as `2001:db8::7`, in either case.
- The loopback address `::1`.
- An IPv4 address mapped into IPv6, such as `::ffff:203.0.113.7`, which is
  replaced whole.
- An address with a zone, such as `fe80::1%eth0`.

A port or a prefix length stays. `[2001:db8::7]:8080` reads
`[redacted-ip]:8080`, as `203.0.113.7:8080` does, and `10.0.0.0/24` reads
`[redacted-ip]/24`. Times, timestamps, UUIDs, MAC addresses and code such as
`std::vector` are left alone, and so is `::`, which names no address. Log lines
are masked the same way.

Bodies of type JSON, XML, form data, JavaScript and any `text/*` type are
scanned. Server-sent event streams and binary bodies pass through.

Some Admin API paths return real values, because LyEve Console needs them to do
its job: `/api/admin/auth`, `/api/admin/users`, `/api/admin/invitations`,
`/api/admin/gdpr`, `/api/admin/api-keys` and `/api/admin/admin-tokens`. Reads on
those paths are still recorded in the access log.

A super admin reads five more answers in full: the audit log, the
[content activity log](content-history.md#activity-log), legal holds, the
compliance export of a legal hold and a tenant's member list. Each of those reads is recorded in
the access log, and everyone else gets them masked.

Admin API answers that hold configuration or text the product ships are sent
as written and are not recorded, because none of it is personal data. These
are:

- Instance settings, configuration bundles and listen addresses.
- Address allow and deny lists, and the firewall's settings, rules and
  exemptions.
- The settings of webhooks, incoming webhooks, flows, email, logging, alerts,
  storage, AI providers, metrics export, probes and scheduled jobs.
- The Prometheus metrics scrapes.
- Where the audit log is streamed.
- This feature's own page, so the presets read with their descriptions as
  written.
- The API description and the sign-in provider templates.

What those features record about people stays masked: webhook deliveries, flow
runs, firewall violations, probe results and job runs.

On the Content API, SCIM provisioning under `/api/v1/scim` is the one
exception. Masking leaves those answers as written, because the identity
provider reads back the people it provisioned, and a masked address would read
as a changed user on its next sync. Those reads are not recorded in the access
log, because the provider signs in with a SCIM token rather than an account.
On every other masked path, no role sees unmasked output.

Matching is by pattern and cannot catch every form of personal data. Keep
personal data out of fields that do not need it.

## In the console

Open **Settings > PII masking**. **Your own rules** lists the tenant's
patterns with their order, replacement and state, and each row has buttons to
edit, duplicate and delete it. **Presets, in the order they run** lists the
built-in rules, which cannot be edited. **New rule** opens a form with
**Name**, **Description**, **Pattern**, **Replaced with**, **Priority** and a
**Masking** switch. Its **Try it** box runs the pattern on a **Sample** with
**Run it**, and stores nothing. **Unmasked reads**, lower on the page, is the
access log.

![The PII masking page with one rule of the tenant's own, EMPLOYEE_ID, replacing EMP- and six digits with a redacted-employee placeholder, above the built-in presets in the order they run.](images/pii-masking.png)

## Try it

This adds a rule for staff numbers and watches it mask a response. You need a
content type to write to, such as the `post` type from the
[quickstart](../getting-started/quickstart.md). Sign in as an `admin` or
`super_admin`.

Test the pattern on a sample. Nothing is saved:

<div class="paths">
<div data-path="console">

1. Open **Settings > PII masking** and choose **New rule**.
2. Enter `EMPLOYEE_ID` in **Name**, `EMP-[0-9]{6}` in **Pattern** and
   `[redacted-employee]` in **Replaced with**.
3. Under **Try it**, enter `Owner EMP-004211 approved` in **Sample** and
   choose **Run it**. The form says **1 match.** and shows **Owner
   [redacted-employee] approved** under **What a reader would get**.

</div>
<div data-path="api">

You need a token in `TOKEN`. The quickstart shows how to get one.

```bash
curl -X POST http://localhost:3001/api/admin/pii/rules/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "EMP-[0-9]{6}", "replacement": "[redacted-employee]", "sample": "Owner EMP-004211 approved"}'
```

```json
{"valid": true, "matches": ["EMP-004211"], "count": 1, "masked": "Owner [redacted-employee] approved"}
```

A pattern that is not valid answers `200` with `"valid": false` and an
`error`.

</div>
</div>

Save it as a rule. A rule is off until you turn it on.

<div class="paths">
<div data-path="console">

On **Settings > PII masking**, choose **New rule**. Enter `EMPLOYEE_ID` in
**Name**, `Staff numbers` in **Description**, `EMP-[0-9]{6}` in **Pattern** and
`[redacted-employee]` in **Replaced with**. Turn **Masking** on and choose
**Create**. The rule shows under **Your own rules**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/pii/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "EMPLOYEE_ID", "description": "Staff numbers", "pattern": "EMP-[0-9]{6}", "replacement": "[redacted-employee]", "enabled": true}'
```

The answer is `201` with the rule, its `id` and `"priority": 100`. Copy the
`id` into `RULE_ID`.

</div>
</div>

Write an entry that carries a staff number. This is the same on both paths. If
you work in the console, sign in over the API to get a token, as
[Turn on drafts and publishing](../getting-started/first-content-type.md#5-turn-on-drafts-and-publishing)
shows, and keep it in `TOKEN`:

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Approved by EMP-004211"}}'
```

The entry is stored as written, but the answer already reads
`"title": "Approved by [redacted-employee]"`. Every later read is masked the
same way.

See the access log:

<div class="paths">
<div data-path="console">

On **Settings > PII masking**, **Unmasked reads** lists the newest reads first,
with when, the **Kind**, such as **EMPLOYEE_ID**, and the reader's **Role**.
**Most read on this page** counts each kind.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/pii/access-log?limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The newest entry names you as `viewer_user_id`, your role, and
`"pii_type": "EMPLOYEE_ID"`. `total_count` holds the number of entries.

</div>
</div>

Remove the rule:

<div class="paths">
<div data-path="console">

On **Settings > PII masking**, choose the delete button on the
**EMPLOYEE_ID** row. The dialog asks **Delete rule EMPLOYEE_ID**. Choose
**Delete**, and the page says **Deleted.**

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/pii/rules/$RULE_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`.

</div>
</div>

## Add your own rules

A tenant can hold up to 50 enabled rules of its own. A custom rule runs after
the built-in rules unless you give it a lower priority. A custom rule with the
same name as a built-in rule replaces it, so a disabled rule named `EMAIL` turns
email masking off for that tenant. A saved rule applies to the next response,
with no restart.

| Field | Rule | Default |
|---|---|---|
| `name` | Required, up to 255 characters | none |
| `description` | Optional | empty |
| `pattern` | Required, an RE2 regular expression up to 512 characters. It must not match the empty string | none |
| `replacement` | Required, up to 255 characters | none |
| `priority` | Lower runs first. `0` or missing means the default, and a negative number is refused | `100` |
| `enabled` | Whether the rule runs | `false` |

RE2 runs in linear time, so no pattern can stall a response. `PUT` replaces a
rule, so send every field.

## Read the access log

`GET /api/admin/pii/access-log` takes `limit` (default 50, at most 500) and
`offset`. `q` keeps the entries whose rule name, record type or viewer role contains
it, without regard to case, and one over 200 characters answers `400`. Each entry carries `viewer_user_id`, `viewer_role`, `pii_type` (one
rule name, or several joined by commas), `accessed_at` and `tenant_id`. An admin
sees their own tenant. A super admin sees every tenant.

A super admin's read is filed under the tenant the request names: the tenant
in the member list's path, or the `tenant_id` filter on the audit log or on
`GET /api/admin/content/activity/all`. Every other
read by a super admin is filed under no tenant, so a tenant's admins never
learn whose personal data a super admin read.

Entries older than `PII_MASK_RETENTION_DAYS` are deleted every hour. Deleting a
tenant deletes its entries.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `PII_MASK_RETENTION_DAYS` | Days the access log keeps an entry. `0` or less keeps entries forever. | `90` |
| `PII_MASK_BUFFER_BYTES` | Bytes of a text answer the masking holds and masks whole. A value outside 1 MiB to 64 MiB is moved to the nearer bound, with one warning at start. | `8388608` (8 MiB) |

If you set `LYEVE_PLUGINS`, include `pii-mask`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

An answer larger than `PII_MASK_BUFFER_BYTES` is never sent unmasked. A JSON
answer is masked value by value as it streams. Any other text answer, such as
a CSV export, is masked one line at a time as it streams. A JSON answer that is
malformed past the buffer is cut, and so is an answer with one value or line
longer than both the buffer and the engine's JSON body limit.

:::caution
- Past the buffer, each rule sees one line at a time. A value that a line
  break splits is masked in neither line, and a rule that matches across
  lines, or one anchored to the start or end of the answer, does not match
  there. Keep personal data out of large payloads.
- Each enabled rule is another scan of every response, so many rules slow
  responses down.
:::

## Routes

All routes need the `admin` role and act on the caller's tenant.

<details>
<summary>Rules and access log</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/pii/rules` | The built-in rules (`presets`), the tenant's own (`custom`) and the `limits`. |
| `POST` | `/api/admin/pii/rules` | Add a rule. |
| `POST` | `/api/admin/pii/rules/test` | Try a pattern on a `sample` of up to 4096 characters. |
| `PUT` | `/api/admin/pii/rules/{id}` | Replace a rule. Send every field. |
| `DELETE` | `/api/admin/pii/rules/{id}` | Remove a rule. Answers `204`. |
| `GET` | `/api/admin/pii/access-log` | Who received responses that carried personal data. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `422` | `invalid rule: pattern does not compile as RE2: ...` | The pattern is not valid RE2. |
| `422` | `invalid rule: pattern matches the empty string, which would redact every response` | The pattern would match everywhere. |
| `422` | `this tenant already has the maximum number of enabled rules` | 50 rules are already enabled. |

<details>
<summary>Every error</summary>

| Status | Message | Cause |
|---|---|---|
| `422` | `sample is longer than 4096 characters` | The test sample is too long. |
| `400` | `body must be a JSON object describing one rule` | The body is not JSON or has unknown fields. |
| `404` | `failed to update the rule` or `failed to delete the rule` | No rule with that id in this tenant. |
| `402` | `payment_required` | The license no longer carries `pii-mask`. |

</details>

## Related

- [Logs](logs.md): where the masked log lines go.
- [Audit log](audit-log.md): who changed what, beside who read what.
- [Data protection](../trust/data-protection.md): masking in a vendor review.
