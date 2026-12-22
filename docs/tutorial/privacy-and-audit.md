---
title: "18. Privacy, compliance and the audit log"
description: "Export or erase one person's data, choose what an erasure removes and what people export themselves, mask personal data, place a tenant in a region, and read, keep and stream the audit log."
sidebar:
  order: 18
covers:
  console:
    - "/admin/gdpr"
    - "/admin/settings/privacy"
    - "/admin/settings/pii"
    - "/admin/settings/pii/reads"
    - "/admin/settings/residency"
    - "/admin/audit-log"
    - "/admin/audit-log/retention"
    - "/admin/audit-log/sinks"
  api:
    - "POST /api/admin/gdpr/export"
    - "POST /api/admin/gdpr/erase"
    - "PUT /api/admin/schemas/form-erasure"
    - "PUT /api/admin/analytics/gdpr/export-sections"
    - "POST /api/admin/pii/rules/test"
    - "POST /api/admin/pii/rules"
    - "GET /api/admin/pii/access-log"
    - "POST /api/admin/regions"
    - "GET /api/admin/audit-log"
    - "POST /api/admin/audit-log/prune"
    - "POST /api/admin/retention-policies"
    - "POST /api/admin/legal-holds"
    - "POST /api/admin/audit-log/sinks"
verified:
  engine: v0.68.0
  console: v0.34.0
---

A person who wrote you about a trip can ask what you hold about them, or ask you to erase it.
In this lesson you answer both requests and decide what an erasure removes. Then you hide
personal data in responses and read the record of who changed what.

Sign in as a super admin. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`.

## Export one person's data

> **Included free** on every install.

The examples use `rosa.lind@example.com`, a traveler who wrote in about a trip. To try them on
an address that belongs to no real person, first create an account for it with the **Viewer** role, as
[lesson 16](users-and-roles.md) shows.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy requests**.
2. Under **Export subject data**, enter `rosa.lind@example.com` in **Subject (email or ID)**.
   An account id works too.
3. Choose **Export**.

A line counts the records it found, and the data shows below it. **Download JSON** saves it
as a file. For the new account, the file holds one record: the account with its address and
roles.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "rosa.lind@example.com"}'
```

The answer lists what each part of the engine holds about the person. `summary.total_records`
counts the records, and `errors` names any part that could not export.

</div>
</div>

When a part of the engine could not export, the page says **This export is incomplete**.
Export again before you send the file.

## Erase one person's data

> **Included free** on every install.

Erasure removes or anonymizes the person's data in every part of the engine. It cannot be
undone.

<div class="paths">
<div data-path="console">

1. On **Settings** > **Privacy requests**, under **Erase subject data**, enter
   `rosa.lind@example.com` in **Subject (email or ID)**.
2. Enter it again in **Type the subject again to confirm**. **Erase permanently** stays
   unavailable until the two match. Until then the field says "Type the subject exactly as
   above."
3. Choose **Erase permanently**.

The page says **Erasure complete** and how many rows it erased.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/erase \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "rosa.lind@example.com"}'
```

The answer is `200` with `"complete": true` and the rows erased in `total_rows`. A `200` with
`"complete": false` and `holds` means a legal hold stopped it, and nothing was erased. `207`
means part of it did not finish. When `failed` names a part, running it again finishes it.
Without `failed`, some rows were kept because another account in the tenant shares them, and a
second run erases nothing more.

</div>
</div>

![Typing the subject twice, the erase button turning available, and the result.](./media/privacy-and-audit-erase.mp4)

The account stays in **Access** > **Users**, disabled, with no roles and an address of the form
`erased-<id>@localhost`. Nobody can sign in with it.

The page can end in three other ways:

- **Erasure held**: a legal hold names the person in its **Resource id**, so nothing was
  erased. You set holds later in this lesson.
- **Erasure kept some records**: some data cannot be told apart from another account's data in
  this tenant, so it was kept.
- **Erasure incomplete**: a part of the engine failed. Fix the cause and run the erasure again.

People who are signed in can also download a copy of their own data. **Before a person
exports their own data**, lower on the page, sets what they confirm first. Tick any of
**Their password**, **A code from their authenticator app** and **A code sent to their email
address** under **Required checks**, then choose **Save**. The page says "Export requirements
saved. They apply to the next export on every tenant." With nothing ticked, being signed in is
enough.

## Choose what erasure and export cover

> **Included free** on every install.

These settings belong to the tenant you are signed in to.

<div class="paths">
<div data-path="console">

Open **Settings** > **Privacy**.

1. Under **Form submissions on erasure**, choose how much of a form submission an erasure
   removes. One submission can hold details of more than one person.
   - **Decide for each submission**, the default, deletes a submission that holds only the
     person's address. It clears only their values from one that also holds someone else's.
   - **Always clear the person's values** keeps every submission.
   - **Always delete the submission** deletes it, with what other people entered in it.
2. Choose **Save**. The page says "Saved. The next erasure in this tenant follows this
   choice."
3. Under **Exporting their own data**, tick the sections in **What a person may include** and
   choose **Save**.
4. In **Who may export their own data**, pick **Every role** or **Chosen roles**. For chosen
   roles, tick them in **Roles that may export**. Choose **Save**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/schemas/form-erasure \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "soft"}'

curl -X PUT http://localhost:3001/api/admin/analytics/gdpr/export-sections \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"excluded": ["ai"]}'
```

`mode` is `auto`, `soft` or `hard`, the three choices in the order the console lists them.
Any other value answers `400` with "mode must be auto, soft or hard". `excluded` names the
sections the tenant leaves out, and the answer lists every section with `offered`. The roles
are set at `/api/admin/analytics/gdpr/export-roles`, as
[Analytics](../features/analytics.md#choose-what-the-tenant-offers-and-who-may-export) shows.

</div>
</div>

If no section is ticked, nobody in this tenant can export their own data. Otherwise an
administrator can always export, whatever roles you choose.

## Mask personal data in responses

> **Requires** a license with the `pii-mask` feature.

Built-in rules, called presets, mask email addresses, phone numbers, IP addresses, card
numbers and tokens in responses and logs. You add rules for identifiers only you use.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **PII masking** and choose **New rule**.
2. Enter `BOOKING_REF` in **Name** and `BK-[0-9]{6}` in **Pattern**. A pattern is written in
   RE2, which has no backreferences and no lookahead.
3. Replace `[redacted]` in **Replaced with** by `[redacted-booking]`.
4. Under **Try it**, enter `Booking BK-004211 confirmed` in **Sample** and choose **Run it**.
   The drawer says **1 match.**, and **What a reader would get** shows
   `Booking [redacted-booking] confirmed`. Nothing here is stored.
5. Turn on **Masking** and choose **Create**. A new rule starts off.

The page says "Rule saved. It applies from the next request." The rule is listed under **Your
own rules** with the state **Masking**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/pii/rules/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pattern": "BK-[0-9]{6}", "replacement": "[redacted-booking]", "sample": "Booking BK-004211 confirmed"}'

curl -X POST http://localhost:3001/api/admin/pii/rules \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "BOOKING_REF", "pattern": "BK-[0-9]{6}", "replacement": "[redacted-booking]", "enabled": true}'
```

The test answers `"count": 1` and `"masked": "Booking [redacted-booking] confirmed"`. A pattern
RE2 cannot read answers `"valid": false` with the reason. The rule answers `201` with its
`id` and `"priority": 100`.

</div>
</div>

![Writing a rule, testing it on a sample, and creating it with masking on.](./media/privacy-and-audit-pii-rule.mp4)

**Priority** decides which rule wins when two patterns match the same text, and lower runs
first. It opens at 100, which runs your rule after every preset. A rule named like a preset
replaces that preset.

The **Unmasked reads** tab lists each time someone allowed to see a field read it unmasked:
when, what kind of data, the record and their role. Search it by kind, record or role.

<div class="paths">
<div data-path="console">

Open the **Unmasked reads** tab on **Settings** > **PII masking**, and type `IP` in the search
box, **Kind, record or role**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/pii/access-log?q=IP&limit=5" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds the reads in `data` and the number that match in `total_count`.

</div>
</div>

On an install without the feature, **PII masking** shows a card that says it is not included
in your license, and you cannot add rules.

![The PII masking page on a free install, with the card that says Not included in your license.](./images/privacy-and-audit-pii-free.png)

![The PII masking page on a licensed install, with BOOKING_REF on and the presets below it.](./images/privacy-and-audit-pii-licensed.png)

## Place tenants in a region

> **Requires** a license with the `data-residency` feature.

Only a super admin sees this screen, because it covers every tenant.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Data residency** and choose **New region**.
2. Enter `eu-central-1` in **Slug**. A slug is lowercase letters, digits and hyphens, and it
   cannot be changed later.
3. Enter `EU Central (Frankfurt)` in **Name**. The report shows this name.
4. Keep `aws` in **Runs on**, or enter the platform you run on.
5. Keep **Accepting new tenants** on. Turn on **Default for new tenants** only if new tenants
   should start here. Choose **Create**.

The region is listed under **Regions** with the state **Accepting tenants**. **Where tenants
are** counts the regions, the tenants, the replicated ones and the ones not placed. It lists
each tenant with its region and replica.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/regions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "eu-central-1", "display_name": "EU Central (Frankfurt)", "provider": "aws"}'
```

The answer is `201` with the region's `id`, `"enabled": true` and `"is_default": false`.

</div>
</div>

[Data residency](../features/data-residency.md) assigns a tenant to a region and moves it.

## Read the audit log

> **Requires** a license with the `audit` feature.

Every change to content, content types and settings is recorded as it happens. So is every
export and erasure you ran above.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Audit log**.
2. Type `gdpr_dsar` in the search box, **Action, resource type or user id**. The list keeps
   the `gdpr.export` and `gdpr.erase` entries from this lesson.
3. Pick an action in **All actions**, and set **From** and **To** to narrow the dates.
4. **Export JSON** downloads the matching entries, up to 100,000. **Export all**, for a super
   admin, downloads them from every tenant.

**Prune** asks **Delete older audit entries?**. Pick a day in **Delete entries older than**
and choose **Delete**. The entries cannot be recovered or exported afterward.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/audit-log?resource_type=gdpr_dsar&limit=10" \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/audit-log/prune \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"older_than": "2025-01-01T00:00:00Z"}'
```

The prune answers how many entries it removed, such as `{"deleted":0}`.

</div>
</div>

An export or erasure entry names the person by a keyed hash that starts `hmac-sha256:`, never
by the address. Search matches whole values only, so try the exact name of an action.
`trip` finds nothing, because it is not a resource type.

![The audit log on a free install, with the card that says Not included in your license.](./images/privacy-and-audit-audit-free.png)

![The audit log on a licensed install, searched for gdpr_dsar, with the lesson's exports and erasures.](./images/privacy-and-audit-audit-licensed.png)

## Keep entries for a set time, or hold them

> **Requires** a license with the `audit` feature.

A retention policy deletes entries after a number of days. A legal hold keeps matching entries
past every policy until you release it. Only a super admin changes either.

<div class="paths">
<div data-path="console">

1. On **Insight** > **Audit log**, open the **Retention and holds** tab and choose **New
   policy**.
2. Leave **Event type** empty, enter `user` in **Resource type**, and change **Keep for, in
   days** from 365 to `180`.
3. **Archive before deleting** starts off, which deletes entries outright. To keep a copy,
   turn it on and enter `default` in **Archive to**. Choose **Create**.
4. The policy is listed as "Every event on user", kept for **6 months**.
5. Choose **New hold**. Enter `Booking dispute` in **Name** and the reason in **Why it was
   raised**.
6. Enter `user` in **Resource type** and choose **Create**.

**Enforce now** runs the policies at once. It asks **Enforce retention now?**, and **Delete
them** answers, for example, "Retention enforced across 1 policy. 0 entries were deleted."
The open lock on a hold's row releases it, after the question **Release Booking dispute?**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/retention-policies \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_type": "", "resource_type": "user", "retention_days": 180, "archival_enabled": true, "archival_path_prefix": "audit-archive/"}'

curl -X POST http://localhost:3001/api/admin/legal-holds \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Booking dispute", "filter_resource_type": "user", "filter_from": "2026-01-01T00:00:00Z"}'
```

Both answer `201`. Without `archival_storage`, the policy archives to `default`. A hold can
also take `filter_from` and `filter_to`, which the console does not offer.

</div>
</div>

A hold with every filter empty holds the entire audit log. The page then warns that none of
the policies deletes anything while it stands.

## Stream the log to a security tool

> **Requires** a license with the `audit-pro` feature.

<div class="paths">
<div data-path="console">

1. On **Insight** > **Audit log**, open the **Streaming** tab and choose **New destination**.
2. Enter `security-siem` in **Name**. Keep **HTTPS endpoint** in **Destination**, or pick
   **Splunk HEC** or **Datadog logs**.
3. Enter your collector's address in **URL**.
4. Leave **Signing secret** empty to have one made for you. Keep **Enabled** on.
5. Tick **Send the existing log too** to send past entries as well as new ones. Choose
   **Create**.
6. The **Signing secret** dialog shows the secret once. Copy it to your collector and choose
   **Close**.
7. Choose **Send a test**. The card says "The test entry was delivered.", or why it was not,
   such as "receiver answered HTTP 405".

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/audit-log/sinks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "security-siem", "kind": "https", "url": "https://siem.example.com/audit"}'
```

Put your collector's address in `url`. The answer is `201` with the `secret`, shown once. An
address that does not resolve, or resolves to one the engine does not allow, answers `422`.

</div>
</div>

Every entry is delivered at least once and in order. The destination type cannot be changed
afterward, so create a new destination instead.

![Creating an HTTPS destination, copying its signing secret, and sending a test.](./media/privacy-and-audit-streaming.mp4)

## Next

[19. Jobs and features](jobs-and-features.md) shows what runs on a schedule and which features
serve your tenant. For depth, read [Data protection](../trust/data-protection.md),
[PII masking](../features/pii-masking.md), [Data residency](../features/data-residency.md),
[Audit log](../features/audit-log.md) and
[Audit log streaming](../features/audit-log-streaming.md).
