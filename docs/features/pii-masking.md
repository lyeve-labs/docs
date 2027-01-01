---
title: PII masking
description: "Mask emails, phone numbers, IP addresses, card numbers, SSNs and tokens in API responses and logs. Add your own patterns and see who received them."
sidebar:
  order: 51
covers:
  console: ["/admin/settings/pii", "/admin/settings/pii/reads"]
  api: ["DELETE /api/admin/pii/rules/{id}", "GET /api/admin/content/activity/all", "GET /api/admin/pii/access-log", "GET /api/admin/pii/rules", "POST /api/admin/pii/rules", "POST /api/admin/pii/rules/test", "POST /api/v1/content/{schema}", "PUT /api/admin/pii/rules/{id}"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Requires** a license with the `pii-mask` feature. See [pricing](https://lyeve.com/pricing/).

PII is personally identifiable information: data that names or reaches a
person, such as an email address or a phone number. PII masking replaces it
with a placeholder before it leaves the instance, so `ada@example.com` in a
response becomes `[redacted-email]`. It masks log lines too. It also keeps an
access log of who received a response that carried personal data. What is
stored stays as it was written. Only what goes out is masked.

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

A rule is a pattern and the placeholder that replaces each match. Every
response body from the Content API (`/api/v1/*`) and the Admin API passes
through the rules in priority order, lowest number first. When a signed-in
account receives a response that matched, the access log records the account
and the kinds of data the response held.

Log messages and their string fields go through the built-in rules before they
are written. Your own rules apply to responses only.

These are the built-in rules, called presets:

| Rule | Replaced with | Priority |
|---|---|---|
| `TOKEN` | `[redacted-token]`, for bearer tokens, JWTs and API keys in text | 5 |
| `EMAIL` | `[redacted-email]` | 10 |
| `PHONE` | `[redacted-phone]` | 20 |
| `IP` | `[redacted-ip]`, for IPv4 and IPv6 addresses | 30 |
| `CREDIT_CARD` | `[redacted-cc]`, only for numbers that start with a card issuer's prefix and pass the Luhn check | 40 |
| `SSN` | `[redacted-ssn]`, for US Social Security numbers | 50 |

The `IP` rule masks an IPv4 address such as `203.0.113.7`. It masks an IPv6
address in any of the forms it is written in:

- Full or compressed, such as `2001:db8::7`, in either case.
- The loopback address `::1`.
- An IPv4 address mapped into IPv6, such as `::ffff:203.0.113.7`, which is
  replaced whole.
- An address with a zone, such as `fe80::1%eth0`.

A port or a prefix length stays. `[2001:db8::7]:8080` reads
`[redacted-ip]:8080`, as `203.0.113.7:8080` does, and `10.0.0.0/24` reads
`[redacted-ip]/24`. The rule leaves alone times, timestamps, UUIDs, MAC
addresses, browser versions such as `Chrome/131.0.0.0` and code such as
`std::vector`. It also leaves `::`, which names no address. Log lines are
masked the same way.

Bodies of type JSON, XML, form data, JavaScript and any `text/*` type are
scanned. Binary bodies pass through, and so do server-sent event streams,
with one exception. The answers of the assistants in the console and the
builder are masked while they stream. A masked reply appears one finished
line at a time, or whole at the end when one of your rules can match across a
line break.

### Saving a masked value

A write that holds a placeholder of a rule that runs, such as
`[redacted-employee]`, is refused with `422` and the code `masked_value`. That
covers an entry, a flow, a setting and any other record. The refusal stops a
masked value from being stored over the real one. The rules on this page and a
prompt to an assistant may hold a placeholder. When an admin saves an entry in
the console without changing a masked field, the stored value is kept.

### Answers that are not masked

Some Admin API paths return real values, because LyEve Console needs them to do
its job: `/api/admin/auth`, `/api/admin/users`, `/api/admin/invitations`,
`/api/admin/gdpr`, `/api/admin/api-keys` and `/api/admin/admin-tokens`. Reads on
those paths are still recorded in the access log.

A super admin reads five more answers in full: the audit log, the
[content activity log](content-history.md#activity-log), legal holds, the
compliance export of a legal hold and a tenant's member list. Each of those
reads is recorded in the access log. Everyone else gets them masked.

Admin API answers that hold configuration or text the product ships are sent
as written and are not recorded, because none of it is personal data:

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

A few more answers are sent as written:

- **Stored files.** A file you download from the media library, a data export
  or a tenant backup comes back as stored, and the download is not recorded.
- **SCIM provisioning** under `/api/v1/scim`. The identity provider reads back
  the people it provisioned, and a masked address would read as a changed user
  on its next sync. These reads are not recorded, because the provider signs
  in with a SCIM token rather than an account.
- **The site builder's pages, sections and themes**, which a site's owner
  publishes to every visitor. The form posts a site's visitors send stay
  masked.
- **A refused form post** that a site's server reads back once to draw the
  form again with what the visitor typed. This read is recorded.
- **The site builder connections an account approves**, and the list of
  those it approved. These reads are recorded.
- **An assistant's answer** shows in full the values your request carried, as
  long as it carried at most 32 of them. Every other match in it stays
  masked.

On every other path, no role sees unmasked output.

Matching is by pattern and cannot catch every form of personal data. Keep
personal data out of fields that do not need it.

## In the console

Open **Settings > PII masking**. The page has two tabs, **Rules** and
**Unmasked reads**.

On **Rules**, **Your own rules** lists the tenant's patterns with their
**Order**, **Rule**, **Matches**, **Replaced with** and **State**. Each row has buttons
to edit, duplicate and delete the rule. A duplicate starts with **Masking**
off. **Presets, in the order they run** lists the built-in rules, which cannot
be edited.

**New rule** opens a panel with **Name**, **Description**, **Pattern**,
**Replaced with**, **Priority** and a **Masking** switch. Its **Try it** box
runs the pattern on a **Sample** when you choose **Run it**, and stores
nothing.

**Unmasked reads** is the access log, newest first.

![The PII masking page with one rule of the tenant's own, EMPLOYEE_ID, replacing EMP- and six digits with a redacted-employee placeholder, above the built-in presets in the order they run.](images/pii-masking.png)

## Try it

This adds a rule that masks staff numbers such as `EMP-004211`, then watches
it mask a response. You need:

- An account with the `admin` or `super_admin` role.
- A content type with a `title` field to write to, such as the `post` type
  from the [quickstart](../getting-started/quickstart.md).
- A sign-in token in `TOKEN`, for the API steps and for step 3 on either path.
  [Sign in](../getting-started/quickstart.md#3-sign-in) shows how to get one.

### 1. Test the pattern

Nothing is saved in this step.

<div class="paths">
<div data-path="console">

1. Open **Settings > PII masking** and choose **New rule**. The **New rule**
   panel opens.
2. Enter `EMPLOYEE_ID` in **Name**. The access log labels each masked value
   with this name.
3. Enter `EMP-[0-9]{6}` in **Pattern**. It matches `EMP-` followed by six
   digits.
4. In **Replaced with**, replace `[redacted]` with `[redacted-employee]`.
5. Under **Try it**, enter `Owner EMP-004211 approved` in **Sample** and
   choose **Run it**.

The panel says **1 match.** Under **What a reader would get**, it shows
`Owner [redacted-employee] approved`. Keep the panel open for step 2.

![The New rule panel with the pattern EMP-[0-9]{6} and the replacement [redacted-employee], and under Try it the result 1 match and Owner [redacted-employee] approved.](images/pii-masking-try-it.png)

</div>
<div data-path="api">

Send the pattern, the replacement and a sample:

```bash
curl -X POST http://localhost:3001/api/admin/pii/rules/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "EMP-[0-9]{6}", "replacement": "[redacted-employee]", "sample": "Owner EMP-004211 approved"}'
```

```json
{"count":1,"masked":"Owner [redacted-employee] approved","matches":["EMP-004211"],"valid":true}
```

`valid` says the pattern compiles. `matches` lists each match, `count` counts
them, and `masked` is the sample as a reader would get it. A pattern that does
not compile also answers `200`, with `"valid": false` and the reason in
`error`:

```json
{"error":"invalid rule: pattern does not compile as RE2: error parsing regexp: missing closing ): `EMP-(`","valid":false}
```

</div>
</div>

### 2. Save the rule

A rule is saved switched off unless you turn it on.

<div class="paths">
<div data-path="console">

1. In the same panel, enter `Staff numbers` in **Description**. If you closed
   the panel, choose **New rule** and enter the name, pattern and replacement
   from step 1 again.
2. Leave **Priority** at `100`, so the rule runs after every preset.
3. Turn **Masking** on.
4. Choose **Create**.

The page says **Rule saved. It applies from the next request.** The rule shows
under **Your own rules** with the state **Masking**.

</div>
<div data-path="api">

Send the rule with `"enabled": true`, and keep the answer in `rule.json`:

```bash
curl -s -X POST http://localhost:3001/api/admin/pii/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "EMPLOYEE_ID", "description": "Staff numbers", "pattern": "EMP-[0-9]{6}", "replacement": "[redacted-employee]", "enabled": true}' \
  | tee rule.json
```

The answer is `201` with the stored rule:

```json
{"id":"1fb22cb6-c0c2-4b4b-b1a0-bce96a6c2d0b","tenant_id":"default","name":"EMPLOYEE_ID","description":"Staff numbers","pattern":"EMP-[0-9]{6}","replacement":"[redacted-employee]","priority":100,"enabled":true,"created_at":"2026-12-18T09:43:49.179118547Z","updated_at":"2026-12-18T09:43:49.179118547Z"}
```

`priority` is `100` because the request left it out. `tenant_id` is the tenant
the rule applies to. Keep the rule's `id` for step 5:

```bash
RULE_ID=$(jq -r .id rule.json)
```

</div>
</div>

![A rule for staff numbers is tested on a sample, which masks one match, then saved with masking on.](./media/pii-masking-test-rule.mp4)

### 3. Write an entry that carries a staff number

This is the same on both paths. It uses the token in `TOKEN`:

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Approved by EMP-004211"}}'
```

The answer is `201`. The entry is stored as written, but the answer already
reads masked:

```json
{"id":"bb8956cd-32be-46c0-ba48-9eda5e05a513","data":{"id":"bb8956cd-32be-46c0-ba48-9eda5e05a513","title":"Approved by [redacted-employee]"}}
```

The answer also carries `created_at`, `updated_at` and the type's other
fields. Every later read is masked the same way.

### 4. See the access log

An entry appears in the access log within about a second.

<div class="paths">
<div data-path="console">

1. On **Settings > PII masking**, choose the **Unmasked reads** tab.
2. Enter `EMPLOYEE_ID` in the search box.

The table shows the read from step 3. **Read** is when it happened, **Kind**
is the rule that matched (**EMPLOYEE_ID**) and **Role** is the reader's role.
**Most read on this page** counts the reads of each kind on the page.

![The Unmasked reads tab filtered to EMPLOYEE_ID, with one read by the super_admin role and the Most read on this page count.](images/pii-masking-reads.png)

</div>
<div data-path="api">

Ask for the entries whose rule name holds `EMPLOYEE_ID`:

```bash
curl "http://localhost:3001/api/admin/pii/access-log?q=EMPLOYEE_ID&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[{"id":"30f8aeaf-c7dc-43c8-a047-503a673564a6","viewer_user_id":"59086821-48e8-48e8-bc9b-ed367570f029","viewer_role":"super_admin","pii_type":"EMPLOYEE_ID","accessed_at":"2026-12-18T09:43:49.237813Z","tenant_id":"","metadata":"{}"}],"limit":5,"offset":0,"total_count":1}
```

`viewer_user_id` is your account's id and `viewer_role` its role. `pii_type`
names the rule that matched. This read was made by a super admin, so
`tenant_id` is empty. An admin's read carries the admin's tenant.

</div>
</div>

### 5. Remove the rule

<div class="paths">
<div data-path="console">

1. On the **Rules** tab, choose the delete button on the **EMPLOYEE_ID** row.
   The dialog asks **Delete rule EMPLOYEE_ID?**
2. Choose **Delete**.

The page says **Rule deleted.** Staff numbers appear unmasked from the next
request.

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/pii/rules/$RULE_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

## Add your own rules

A tenant can hold up to 50 enabled rules of its own. A custom rule runs after
the built-in rules unless you give it a lower priority. A custom rule with the
same name as a built-in rule replaces it, without regard to case, so a
disabled rule named `EMAIL` turns email masking off for that tenant. A saved
rule applies to the next response, with no restart.

| Field | Rule | Default |
|---|---|---|
| `name` | Required, up to 255 characters, unique in the tenant | none |
| `description` | Optional | empty |
| `pattern` | Required, an RE2 regular expression up to 512 characters. It must not match the empty string | none |
| `replacement` | Required, up to 255 characters | none |
| `priority` | Lower runs first. `0` runs before every preset. A negative number is refused | `100` on create |
| `enabled` | Whether the rule runs | `false` |

RE2 is the regular expression syntax Go uses. It runs in linear time, so no
pattern can stall a response. It has no backreferences and no lookahead.

`PUT` replaces a rule, so send every field. A `PUT` without `priority` sets it
to `0`. In the console, a new rule needs a priority of 1 or more. Edit the
rule afterward to set `0`.

## Read the access log

`GET /api/admin/pii/access-log` takes `limit` (default 50, at most 500) and
`offset`. `q` keeps the entries whose rule name, record type or viewer role
contains it, without regard to case. A `q` over 200 characters answers `400`.

Each entry carries `viewer_user_id`, `viewer_role`, `pii_type`, `accessed_at`
and `tenant_id`. `pii_type` holds one rule name, or several joined by commas.
The answer's `total_count` holds the number of matching entries. An admin sees
their own tenant. A super admin sees every tenant.

A super admin's read is filed under the tenant the request names: the tenant
in the member list's path, or the `tenant_id` filter on the audit log or on
`GET /api/admin/content/activity/all`. Every other read by a super admin is
filed under no tenant, so a tenant's admins never learn whose personal data a
super admin read.

Entries older than `PII_MASK_RETENTION_DAYS` are deleted every hour. Deleting a
tenant deletes its entries.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `PII_MASK_RETENTION_DAYS` | Days the access log keeps an entry. `0` or less keeps entries forever. | `90` |
| `PII_MASK_BUFFER_BYTES` | Bytes of a text answer the masking holds and masks whole. Read at start. A value outside 1 MiB to 64 MiB is moved to the nearer bound, and a value that is not a whole number uses the default. Each logs one warning at start. | `8388608` (8 MiB) |

If you set `LYEVE_PLUGINS`, include `pii-mask`. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

An answer larger than `PII_MASK_BUFFER_BYTES` is never sent unmasked. A JSON
answer is masked value by value as it streams. Any other text answer, such as
a CSV export, is masked one line at a time as it streams. Two kinds of answer
are cut short instead:

- A JSON answer that is malformed past the buffer.
- An answer with one value or line longer than both the buffer and the
  engine's JSON body limit.

:::caution
- Past the buffer, each rule sees one line at a time. A value that a line
  break splits is masked in neither line. A rule that matches across lines,
  or one anchored to the start or end of the answer, does not match there.
  Keep personal data out of large payloads.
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
| `POST` | `/api/admin/pii/rules` | Add a rule. Answers `201`. |
| `POST` | `/api/admin/pii/rules/test` | Try a pattern on a `sample` of up to 4,096 bytes. Stores nothing. |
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
| `409` | `failed to create the rule` | The tenant already has a rule with that name. |
| `422` | `A field holds a masked value. Enter the value in full and save again.` | A write holds a placeholder. `field` names the field. |

<details>
<summary>Every error</summary>

| Status | Message | Cause |
|---|---|---|
| `422` | `invalid rule: name is required`, `pattern is required` or `replacement is required` | A required field is empty. |
| `422` | `invalid rule: priority cannot be negative` | The priority is below `0`. |
| `422` | `sample is longer than 4096 characters` | The test sample is over 4,096 bytes. |
| `400` | `body must be a JSON object describing one rule` | The rule body is not JSON or has unknown fields. |
| `400` | `body must be a JSON object with pattern, replacement and sample` | The test body is not JSON or has unknown fields. |
| `400` | `id must be a UUID` | The `{id}` in the path is not a UUID. |
| `400` | `q is longer than 200 characters` | The access log search is too long. |
| `404` | `failed to update the rule` or `failed to delete the rule` | No rule with that id in this tenant. |
| `413` | `The entry is too large to save.` | A content write is larger than the engine's JSON body limit. |
| `402` | `payment_required` | The license no longer carries `pii-mask`. |

</details>

## Related

- [Logs](logs.md): where the masked log lines go.
- [Audit log](audit-log.md): who changed what, beside who read what.
- [Data protection](../trust/data-protection.md): masking in a vendor review.
