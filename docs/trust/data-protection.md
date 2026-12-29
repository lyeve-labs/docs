---
title: Data protection
description: "Check what LyEve does for data subject requests, legal holds, retention, residency, masked data and tenant deletion. Each runs through routes you can call."
sidebar:
  order: 3
covers:
  api:
    - "DELETE /api/admin/legal-holds/{id}"
    - "DELETE /api/admin/retention-policies/{id}"
    - "DELETE /api/admin/tenants/{id}"
    - "GET /api/admin/legal-holds"
    - "GET /api/admin/residency/report"
    - "GET /api/admin/retention-policies"
    - "GET /api/admin/security/controls"
    - "GET /api/admin/tenants"
    - "POST /api/admin/audit-log/prune"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/gdpr/erase"
    - "POST /api/admin/gdpr/export"
    - "POST /api/admin/legal-holds"
    - "POST /api/admin/regions"
    - "POST /api/admin/retention-policies"
    - "POST /api/admin/retention/compliance-export"
    - "POST /api/admin/retention/enforce"
    - "POST /api/admin/tenants/{id}/archive"
    - "POST /api/admin/tenants/{id}/region"
    - "POST /api/admin/tenants/{id}/restore"
    - "PUT /api/admin/retention-policies/{id}"
    - "PUT /api/admin/schemas/form-erasure"
verified:
  engine: v0.69.2
  console: v0.36.0
---

This page answers the data-protection section of a vendor questionnaire.
Every claim on it is a route or a setting. A reviewer with a `super_admin`
token can check each one against a running install. Where a control does not
exist, the page says so.

Where LyEve Console can do the same as a route, the page gives both paths.
The console steps assume you are signed in as a super admin. The API steps
assume `$TOKEN` holds the `token` field that
`POST /api/admin/auth/login` answers for that account. Each feature page
carries the configuration and the full request and response shapes.

| Control | Requires |
|---|---|
| Subject access and erasure | Included free |
| Tenant deletion | Included free |
| Legal holds and audit retention | A license with the `audit-retention` feature (any license with `audit` includes it) |
| Data residency | A license with the `data-residency` feature |
| Masking personal data | A license with the `pii-mask` feature |

See [pricing](https://lyeve.com/pricing/).

## Where personal data lives

LyEve is self-hosted. Content, users, sessions, audit entries and every
feature's data live in the database you run. None of it is sent to LyEve.

Given a signed license token, verification is an offline signature check, and
the server makes no call to LyEve at all. [Verify Offline](verify-offline.md)
shows how to prove that on your own machine. Given an opaque license key
instead, the server sends that key and a random install id to the LyEve
license server to receive a token, and nothing else.

The server sends other traffic only when a feature is configured to send it:

- mail
- webhooks
- flow outbound nodes
- identity providers
- object storage
- the AI feature's model provider

Each is off until an administrator turns it on.
[Security Controls](security-controls.md) lists what each one sends.

On a multi-tenant install, every query is limited to the caller's tenant. The
routes that read across tenants require `super_admin`, and their pages say
so. [Tenants](../features/tenants.md) explains how a request picks its
tenant.

## Subject access: export

`POST /api/admin/gdpr/export` takes a `super_admin`. It is rate limited per
client address.

**Export one person's data.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Privacy requests**.
2. Under **Export subject data**, enter the person's email address or user id
   in **Subject (email or ID)**.
3. Choose **Export**.

The page counts what it found, such as **0 records from 0 of 7 plugins**. It
shows the bundle and offers **Download JSON**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "person@example.com"}'
```

For an address no feature holds, the answer reads:

```json
{"identifier":"person@example.com","plugins":{},"incomplete":false,"scope":{"mode":"tenant","tenants":["default"],"tenants_requested":1,"tenants_covered":1},"summary":{"total_records":0,"plugins_queried":7,"plugins_with_data":0},"errors":[]}
```

</div>
</div>

`identifier` is an email address, a user id or an IP address, 1 to 320
characters. An identifier with a control character answers `400` with
`identifier contains invalid characters`.

Anything else, such as a first name, answers `422` with
`identifier must be an email address, an account id or an IP address`. A bare
word is refused because erasure would redact that word in the records of
everyone whose text holds it.

A user id names the same account in upper or lower case, in braces, with a
`urn:uuid:` prefix or without hyphens.

Every feature that stores personal data contributes a section, and the
response merges them:

| Field | Meaning |
|---|---|
| `identifier` | The identifier queried. |
| `plugins` | One section per feature that answered, keyed by section name. |
| `incomplete` | `true` when at least one section failed, so the bundle is missing data the subject is entitled to. |
| `scope` | `mode` (`tenant` or `all_tenants`), `tenants` reached, `tenants_requested` and `tenants_covered`. Always present, so a bundle says what it looked at. |
| `summary` | `total_records`, `plugins_queried` and `plugins_with_data`. |
| `errors` | Non-fatal section errors, always an array. |

On a multi-tenant install, the body
`{"identifier": "...", "all_tenants": true}` sweeps every tenant. The result
comes back keyed per tenant under `tenants`. `matched_tenants` lists each
tenant that returned a record, and is left out when none did. The tenants are
never merged flat, because the same address can name two different people in
two tenants. An install that runs without tenants answers the sweep with
`400` and `cross-tenant export is not available on this engine`. The sweep is
API only on console v0.35.0: the console asks of your own tenant.

The export looks for the person under the addresses an erasure reaches (see
[Right to erasure](#right-to-erasure)). It follows the same rule for tenants:
an address read from an account is listed only in that account's tenant.
Beside each feature's own section, `plugins.schema_presets` lists two things:

- `comments`: each comment whose author an erasure anonymizes, with its id,
  `author_email`, `author_name` and body.
- `form_submissions`: each submission an erasure reaches, with its id, its
  `form_id` and its `created_at`.

A submission whose only email addresses are the person's is listed whole,
under `data`. A submission that also holds someone else's address lists only
the person's fields, under `fields`. Each entry there names the `field` and
its `value`. Someone else may have filled in the form and named the person in
one field, which is why the rest stays out.

A field inside a nested value is named by its path, such as `contact.email`.
An item of a list is named by its position, such as `guests.0.email`. The
export splits submissions this way whatever the tenant chose for its
erasures.

When the person's addresses cannot be read, the server answers `503` with
`the subject's addresses could not be read; export was not attempted`, and
nothing is read. Repeat the request.

The export is never masked (see [Masking](#masking)). The bundle carries the
subject's data as a subject access request requires.

**Check it:** export an address you know. Read `scope.tenants_covered` and
`incomplete` before you trust the bundle.

### A person's own export

A signed-in person can export their own data without an admin, as
[Analytics](../features/analytics.md#let-users-export-or-erase-their-data)
describes. It runs the same features, in the tenant the request is made in,
and answers one NDJSON file. The tenant chooses which features' sections it
offers and which roles may export. A super admin chooses what a person proves
before exporting. The same roles and the same proofs hold when a person
erases their own account.

Two things in it differ from the export above. They keep it from showing
anything about someone else who held or used the person's address:

- Rows found through an email address appear only when they were created in
  or after the second the account was created. That covers mail, sign-in
  links and attempts, comments, form submissions and flow runs.
- The IP address of whoever asked for a sign-in link to the person's address
  reads `[withheld]`.

A flow run the person may not read on the flow routes keeps only its shape.
The admin export above keeps every row, IP address and run.

## Right to erasure

`POST /api/admin/gdpr/erase` takes a `super_admin` and the same body as the
export. It is rate limited per client address.

**Erase one person's data.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Privacy requests**.
2. Under **Erase subject data**, enter the person's email address or user id
   in **Subject (email or ID)**.
3. Enter it again in **Type the subject again to confirm**.
   **Erase permanently** stays unavailable until the two match.
4. Choose **Erase permanently**.

The result reads **Erasure complete** with the number of rows erased, such as
**Erased 2 rows for person@example.com.** It clears itself after a few
seconds.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/erase \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "person@example.com"}'
```

```json
{"identifier":"person@example.com","total_rows":0,"complete":true,"errors":null}
```

</div>
</div>

Every feature that contributes to an export also erases. Erasure removes or
anonymizes the subject's rows in each of them.

The erasure runs in this order:

1. The person is signed out and their account locked, before anything is
   erased. Nobody can sign in and write new rows behind the erasure.
2. Every other part erases. The account keeps the address the other parts
   find the person by.
3. The account itself is anonymized, only after every other part has erased.

The status says whether the erasure finished:

| Status | Meaning |
|---|---|
| `200` | Every part erased, and `complete` is `true`. When a legal hold stopped the erasure, `complete` is `false`, `holds` names the holds and nothing was erased. |
| `207` | The erasure did not finish, and `complete` is `false`. Either a part failed, or rows were kept because they cannot be told apart from another account's data. Both are described below. |
| `503` | Nothing was erased. The legal hold check could not answer, the person could not be signed out, or the person's addresses could not be read. Repeat the request. |

When a part failed or never ran, the account is not erased. It stays signed
out and locked, and repeating the request finishes the erasure. When rows
were kept, the account is erased, and repeating the request does not reach
those rows.

The answer carries:

| Field | Meaning |
|---|---|
| `identifier` | The identifier erased. |
| `total_rows` | Rows removed or anonymized across every feature. |
| `complete` | `true` only when every part erased. |
| `failed` | On a `207` from a part that failed, the parts that failed or never ran, named by the feature they belong to. The account is among them. |
| `errors` | On a `207`, a line for each reason the erasure is unfinished. `null` otherwise. |
| `holds` | The active legal holds that stopped the erasure, each with `id` and `reason`. Present only when a hold stopped it, and then nothing was erased. |

A `207` from a part that failed reads like this:

```json
"errors": [
  "not finished: <the parts named in failed>",
  "the account was not erased: it is signed out and locked until every other part has erased",
  "repeat the request to finish the erasure"
]
```

### Files the person uploaded

Erasure deletes the files the person uploaded in their account's tenant and
in every tenant they are a member of. That covers the stored file, its
thumbnails and its transformed versions, on every storage provider the file
may be on. Some things stay:

- A file they uploaded in another tenant, which they could reach only as a
  super admin, stays in that tenant's library. They are removed as its
  uploader, and the personal fields are stripped from its metadata.
- A copy a CDN or a browser already cached is out of reach.
- Content they wrote is kept, with them removed as its author.

A file whose storage provider is unavailable or refuses the delete is kept,
and the erasure answers `207`. Repeating the request deletes the files that
are left.

### Accounts and sign-in records

An erasure by address reaches every account that address names, in every
tenant. That includes accounts that a tenant's identity provider, SCIM
directory or magic link sign-up created. It also reaches what sign-in keeps
about them: the SCIM directory record, with its external id and stored
attributes, and the OAuth provider links.

The account row itself stays. Its address becomes `erased-<user id>@localhost`
and its roles are cleared. An OAuth provider link whose address you name is
erased even when no account holds that address. The links are erased just
before the account, and only when every other part has erased. A repeated
request still finds the addresses they hold.

### Data kept under an email address

Some data is kept under an email address rather than an account. At the start
of each run, the erasure works out every address of the person:

- The address you name, when you erase by address. It is reached in every
  tenant.
- For each account the identifier names: the account's own address, the
  address its identity provider asserted, and the address of each sign-in
  identity linked to it. Each is reached only in that account's tenant,
  because that tenant's identity provider or admins control it.

When the addresses cannot be read, nothing is erased. The erasure reaches:

- **Mail sent to one of those addresses.** That covers the recipient of each
  sent message, delivery events, bounces and suppressions. It also covers
  opens and clicks, with their IP address and user agent. A suppression is
  deleted. Everywhere
  else the recipient becomes `[redacted]`, and the subject and body of a sent
  message stay. Mail recorded with no tenant is reached only by the address
  you name.
- **Magic link sign-in links and sign-in attempts** under one of those
  addresses. Both are deleted. A link or attempt recorded with no tenant is
  reached by the address you name and by the addresses of accounts in the
  `default` tenant.
- **Comments** in a `comments` content type whose `author_email` is the
  address, such as the type the
  [`comments` preset](../reference/schema-presets.md) creates. The
  `author_email` becomes `erased-<id>@erased.invalid`, where `<id>` is the
  comment's id. The `author_name` is left empty, and the comment stays.
- **Rows of a `form_submissions` content type** whose `data` holds the
  address as a whole value, such as the type the `forms` preset creates. What
  happens to each is the tenant's choice, below. A submission that names the
  address inside a longer value stays, such as a message asking for a reply
  to it.
- **Flow runs and their steps** whose input or output names one of those
  addresses, or the identifier you name. The whole input or output of each
  becomes `{"redacted":true}`, and the run stays. Anything else that input or
  output held goes with it, another person's data included. An address inside
  a longer address does not match.

Comments and form submissions are erased only in the person's own tenant,
because the same address may belong to someone else in another. The tenant
is chosen this way:

- An address read from an account uses that account's tenant.
- The address you name uses the tenant of each account whose address, or
  address from its identity provider, is that address.
- When no account holds the address, it uses the tenant the request is made
  in. That is your own, or the tenant you name with `X-Tenant-ID` (see
  [Tenants](../features/tenants.md)).

An export follows the same rule, so it lists the comments and form
submissions an erasure of the same request would reach. That holds for an
export with `all_tenants` too: an address no account holds is read only in
the tenant the request is made in.

### Two accounts with one address

Two accounts in one tenant can hold the same address. For example, the
tenant's identity provider can assert an address another account already
uses. An address read from the person's account that another account in the
same tenant also holds is left out of the erasure. Rows under it stay,
because they cannot be told apart from that account's data.

The rest of the erasure runs. The person's account is still anonymized, its
sessions end and its refresh tokens are revoked. The answer is a `207` with
`complete` set to `false`, and `errors` carries this line:

```json
"errors": [
  "not finished: some rows were kept because they cannot be told apart from another account's data"
]
```

The answer names neither the address nor the other account, because either
would tell you about that account. A repeated request does not reach the kept
rows. Do not erase by that address to reach them. An erasure by address
reaches every account that holds it, so it anonymizes the other account too.
When no part failed, the console shows this answer as **Erasure kept some
records**.

### Form submissions

A form has no field that says whose submission it is. A submission someone
else made may name the person in one field, such as an invitation. Each
tenant chooses what an erasure does with a matching submission:

| Mode | What an erasure does |
|---|---|
| `auto` | The default. A submission whose only email addresses are the person's is deleted. One that also holds another address keeps its row, and each value that is one of the person's addresses becomes `null`. |
| `soft` | Every matching submission keeps its row, and only the person's values become `null`. |
| `hard` | Every matching submission is deleted, with whatever anyone else entered in it. |

Another address is a value that is a whole email address and none of the
person's. Every other value stays as it was.

**Choose the mode for your tenant.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Privacy**.
2. Under **Form submissions on erasure**, choose **Decide for each
   submission** (`auto`), **Always clear the person's values** (`soft`) or
   **Always delete the submission** (`hard`).
3. Choose **Save**.

The page confirms **Saved. The next erasure in this tenant follows this
choice.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/schemas/form-erasure \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "soft"}'
```

It answers the mode it stored:

```json
{"mode":"soft"}
```

`GET` on the same path reads the tenant's mode, `auto` when it never chose.
Any other mode answers `400` with `mode must be auto, soft or hard`. A request
that names no tenant is a `400` too, such as a super admin's with no tenant
chosen. With the `audit` feature licensed, a change writes the audit entry
`schema.form_erasure.update` with the mode before and after.

</div>
</div>

An admin of the tenant sets the mode. It applies to every erasure that runs
after it is saved.

### Copies outside the row

A comment or form submission can leave copies outside its row. Once the rows
have changed, the erasure reaches each copy:

- **Cached reads of the content.** Reads through the content API show the
  erasure at once, not when the cache entry expires.
- **The entry the content editor keeps for the row**, with its version
  history. The entry is deleted when its row is gone, and copied again from
  the row when the row changed. An entry under a legal hold is kept.
- **The external search index**, when the instance uses Elasticsearch or
  Meilisearch. The document of a deleted row is removed, and a changed row is
  indexed again as it now reads.
- **Answers a response cache rule kept.** The erasure clears the answers of
  rules tagged `comments` or `form_submissions`, and of rules with no tags.
  It does so in every tenant that has a rule.

An address the person used in the past and no longer holds is out of reach.
No record keeps an account's earlier addresses. Data kept under one is erased
only by a request that names that address.

### When the erasure is refused

Erasure checks legal holds before it touches a row. A hold that cannot be
checked is not treated as no hold. The server answers `503` with
`legal hold status is unavailable; erasure was not attempted`, and the
request can be retried. Setting `LYEVE_GDPR_HOLD_CHECK=proceed` on the engine
changes that to erase anyway. The default is `refuse`.

When the person cannot be signed out, the server answers `503` with
`the subject could not be signed out; erasure was not attempted`. Nothing is
erased.

When the person's addresses cannot be read, the server answers `503` with
`the subject's addresses could not be read; erasure was not attempted`. The
person is already signed out and locked by then, and nothing is erased.
Repeat the request.

### Long erasures and the log

An erasure keeps running when the caller disconnects or a proxy gives up.
The erase request has no write timeout, so a long one still gets its answer.
A run stops after 15 minutes, and the parts it did not reach make the answer
a `207`.

Every run logs its outcome as `subject_erasure_outcome`, even when nobody
reads the answer. The line carries the status, whether the run completed,
the rows and the parts that failed.

A log line about a person names them by `subject_ref`, a 12-character
reference keyed from `ENCRYPTION_KEY`. Every line about one identifier
carries the same reference, so the lines of a run correlate. Without the key,
a list of addresses cannot be matched against them. A stateless engine has no
`ENCRYPTION_KEY`, so it picks a new key each time it starts.

### The audit log

In the audit log, erasure redacts the subject's entries in place rather than
deleting them. The user id is cleared, the address and user agent become
`[redacted]`, and the before and after state is emptied. Erasure finds
entries by user id or IP address. To reach a person's audit entries, erase by
their user id, because an email address matches none.

An export that the [data export](../features/data-export.md) feature
delivered to an S3 bucket you named is a file the instance cannot delete. For
each finished export of that kind the erasure matches, it writes the audit
entry `data_export.job.file_not_erased`. The entry carries the bucket, region
and object key, and is filed under the export's tenant, so you can remove the
file yourself. Without an audit log, the erasure logs a warning with the same
location.

With the `audit` feature licensed, the export and erase routes write an audit
entry (`gdpr.export`, `gdpr.export.all_tenants` or `gdpr.erase`). It records
the actor, address and user agent. Each entry is filed under no tenant, so
only a super admin reading every tenant's log sees it, never a tenant's
admins.

The entry names the subject by a digest rather than by the identifier. The
log proves the request happened without keeping who it was about. The digest
is `hmac-sha256:` followed by an HMAC of the identifier, keyed from
`ENCRYPTION_KEY`, so you cannot compute it yourself. Ask the engine for it
instead.

**Find the audit entries for one person.**

1. Ask for the digests of the identifier:

   ```bash
   curl -X POST http://localhost:3001/api/admin/gdpr/subject-digests \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"identifier": "person@example.com"}'
   ```

   ```json
   {"digests":["hmac-sha256:13a1069f0925637054aedea914e7eb22a1dd03548a08c62b409d4aab1a738a1a","sha256:542d240129883c019e106e3b1b2d3f3cb3537c43c425364de8e951d5a3083345"]}
   ```

   The first value is the digest new entries carry. The others are the
   unkeyed `sha256:` forms that entries written by earlier versions carry.
   The lookup itself writes the audit entry `gdpr.subject_lookup`.

2. Copy a digest into `DIGEST` and filter the audit log by it:

   ```bash
   curl "http://localhost:3001/api/admin/audit-log?resource_type=gdpr_dsar&resource_id=$DIGEST" \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer lists the entries under `data`, newest first. Each has an
   `action` such as `gdpr.erase`, a `resource_id` equal to the digest and an
   empty `tenant_id`.

This lookup is API only on console v0.35.0. The console's audit log search
reads a resource id only when it is a UUID.

Without the `audit` feature, the server logs a warning that the operation
completed with no audit trail. An unaudited export still leaves a trace.

## Legal holds

> **Requires** a license with the `audit-retention` feature. See [pricing](https://lyeve.com/pricing/).

A legal hold keeps audit entries from being deleted while a dispute or an
inquiry is open. Holds are part of the [Audit log](../features/audit-log.md).

| Method | Path | Role |
|---|---|---|
| `GET` | `/api/admin/legal-holds` | admin |
| `POST` | `/api/admin/legal-holds` | super_admin |
| `DELETE` | `/api/admin/legal-holds/{id}` | super_admin |

A hold has a required `name` and an optional `description`. It narrows what
it covers with these filters:

- `filter_action`
- `filter_resource_type`
- `filter_resource_id`
- `filter_actor`, a user id, which must be a UUID
- `filter_tenant_id`, a tenant's slug such as `acme`, never its UUID
- `filter_from` and `filter_to`

A hold has no expiry. It stays in force until it is released. A released
hold is kept for 30 days, so the record that it existed outlives it.
Retention enforcement keeps honoring it for those 30 days.

Two things check holds:

- Retention enforcement skips any audit entry a hold matches.
- Subject erasure looks for active holds in every tenant whose
  `filter_resource_id` or `filter_actor` equals the subject identifier, in
  any letter case. It refuses to erase while one exists.

**Place a hold and release it.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Audit log** and choose the **Retention and holds** tab.
2. Choose **New hold**.
3. Enter a **Name** and **Why it was raised**.
4. Narrow the hold with **Action**, **Resource type**, **Resource id** or
   **Tenant**. Enter the tenant's slug in **Tenant**. Leaving every filter
   empty holds the entire audit log. The form has no actor or date filters,
   which the API takes.
5. Choose **Create**. The page confirms **Hold Supplier dispute created**, with
   the name you entered, and lists the hold under **Legal holds**.
6. To release it, choose **Release** on its row, then **Release** in the
   dialog. The page confirms **Released** with the hold's name.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/legal-holds \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Supplier dispute", "description": "Keep what touches this customer", "filter_resource_id": "person@example.com"}'
```

The answer is `201` with the hold:

```json
{"id":"b983156e-9221-4870-827d-bfe27aaa2f2e","name":"Supplier dispute","description":"Keep what touches this customer","filter_action":"","filter_resource_type":"","filter_resource_id":"person@example.com","filter_tenant_id":"","tenant_id":"default","created_at":"2026-12-17T15:52:02.140792226Z","created_by":"59086821-48e8-48e8-bc9b-ed367570f029"}
```

Copy its `id` into `HOLD_ID`. With [masking](#masking) on, a super admin
reads the address in full, in this answer and in the list. A tenant admin
reads the list with `[redacted-email]` in its place.

Release the hold:

```bash
curl -X DELETE http://localhost:3001/api/admin/legal-holds/$HOLD_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body.

</div>
</div>

While the hold stands, an erasure of `person@example.com` erases nothing. The
API answers `200`:

```json
{"identifier":"person@example.com","total_rows":0,"complete":false,"errors":null,"holds":[{"id":"b983156e-9221-4870-827d-bfe27aaa2f2e","reason":"Supplier dispute"}]}
```

The console reads **Erasure held**, names the hold and says to release it
first. A user's own erasure on the Content API answers `409` while a hold
names their user id in `filter_actor` or `filter_resource_id`.

A super admin prunes the audit log by date with
`POST /api/admin/audit-log/prune`. A prune skips every entry a hold covers.

`POST /api/admin/retention/compliance-export` returns the entries a hold
preserves, for disclosure to a court or a regulator. It takes a
`super_admin` and the body `{"legal_hold_id": "...", "format": "json"}`, or
`"csv"` for a spreadsheet. The answer is a file download named
`compliance-export-<hold id>-<time>.json`. It is API only on console v0.35.0.

## Retention

> **Requires** a license with the `audit-retention` feature. See [pricing](https://lyeve.com/pricing/).

A retention policy deletes audit entries once they are older than its
window. It covers one `event_type` and one `resource_type`, and an empty
value covers every one.

| Method | Path | Role |
|---|---|---|
| `GET` | `/api/admin/retention-policies` | admin |
| `POST` | `/api/admin/retention-policies` | super_admin |
| `PUT` | `/api/admin/retention-policies/{id}` | super_admin |
| `DELETE` | `/api/admin/retention-policies/{id}` | super_admin |
| `POST` | `/api/admin/retention/enforce` | super_admin |

`retention_days` is the window, 365 when omitted. With `archival_enabled`,
the expired entries are written to the configured storage before they are
deleted. An archive failure keeps the rows.

**Set a policy and enforce it now.**

<div class="paths">
<div data-path="console">

1. Open **Insight > Audit log** and choose the **Retention and holds** tab.
2. Choose **New policy**.
3. Enter the **Event type** and **Resource type** it covers, or leave either
   empty to cover every one.
4. Enter the window in **Keep for, in days**.
5. **Archive before deleting** starts off, so expired entries are deleted
   outright. To archive them first, turn it on and name the storage backend
   in **Archive to**. The form refuses to save with archiving on and no
   backend named.
6. Choose **Create**. The page confirms **Policy created**.
7. Choose **Enforce now**, then **Delete them** in the dialog. The page
   reports how many policies ran and how many entries were deleted.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/retention-policies \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_type": "content.update", "resource_type": "content", "retention_days": 30}'
```

The answer is `201` with the policy. `archival_enabled` stays `false` unless
you send it:

```json
{"id":"94754b46-41ca-476d-b939-e9d4171b47e4","event_type":"content.update","resource_type":"content","retention_days":30,"archival_enabled":false,"archival_storage":"default","archival_path_prefix":"audit-archives/","tenant_id":"default","created_at":"2026-12-17T15:55:58.571289752Z","updated_at":"2026-12-17T15:55:58.571289822Z"}
```

Then enforce the policies at once:

```bash
curl -X POST http://localhost:3001/api/admin/retention/enforce \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{}'
```

The answer has one entry under `results` for each policy of your tenant, so a
tenant with an older policy sees two:

```json
{"policies_processed":2,"results":[{"policy_id":"c9190594-4162-4494-9737-c75471ba9ae3","event_type":"","resource_type":"user","entries_archived":0,"entries_deleted":0,"elapsed":"0s"},{"policy_id":"94754b46-41ca-476d-b939-e9d4171b47e4","event_type":"content.update","resource_type":"content","entries_archived":0,"entries_deleted":0,"elapsed":"0s"}],"elapsed":"2.728433ms"}
```

</div>
</div>

The `enforce` route applies the policies of the caller's tenant. It reports
`entries_archived`, `entries_deleted` and any `archive_error` per policy, under
`results`. The body `{"cleanup_only": true}` deletes without archiving.

A scheduled pass enforces the policies of every tenant that holds one. It
runs once at start and then every 24 hours, or every
`RETENTION_ENFORCE_INTERVAL` when that is set. A failure in one tenant is
logged, and the pass moves on to the next.

Two other windows are fixed by configuration rather than policy:

- The masking access log is kept for `PII_MASK_RETENTION_DAYS` days, 90 by
  default.
- A released legal hold is kept for 30 days.

## Residency

> **Requires** a license with the `data-residency` feature. See [pricing](https://lyeve.com/pricing/).

[Data residency](../features/data-residency.md) assigns each tenant one
primary region. It also records replicas and planned moves between regions.
Regions and the report need a super admin. An admin can read and set their
own tenant's region.

Enforcement is on only when the engine starts with `INSTANCE_REGION` set to
the region it serves. It applies to writes on the Content API, and reads
pass. A write for a tenant assigned to another region is refused with
`421 Misdirected Request`. The body is
`{"error":"write routed to wrong region","target_region":"..."}`. The headers
are `X-CMS-Region-Target` and `X-CMS-Region-Reason: data-residency-enforced`.

A tenant with no assignment passes. When the tenant's region cannot be read,
the write is refused with `503` rather than allowed. Residency decides where
a tenant's writes may land. It does not look at where a client connects
from.

**Define a region and read the report.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Data residency** and choose **New region**.
2. Fill in **Slug**, such as `eu-central`, **Name**, and **Runs on**, such as
   `aws`.
3. Choose **Create**.

The report under **Where tenants are** counts **Regions**, **Tenants**,
**Replicated** and **Not placed**. It lists each tenant with its region.
Placing a tenant in a region is API only on console v0.35.0.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/regions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"slug": "eu-central", "display_name": "EU Central (Frankfurt)", "provider": "aws"}'
```

The answer is `201` with the region:

```json
{"id":"f2f7b2d5-0b32-4470-b233-09274d863806","slug":"eu-central","display_name":"EU Central (Frankfurt)","provider":"aws","enabled":true,"is_default":false,"created_at":"2026-12-17T15:55:58.756127827Z","updated_at":"2026-12-17T15:55:58.756127827Z"}
```

Copy its `id` into `REGION`. Copy the tenant's `id` from
`GET /api/admin/tenants` into `TENANT`. Then place the tenant:

```bash
curl -X POST http://localhost:3001/api/admin/tenants/$TENANT/region \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"region_id\": \"$REGION\"}"
```

The answer is `200` with the assignment:

```json
{"id":"19d0bfd8-aabc-47c5-a3de-da1281a0d7c0","tenant_id":"41786f53-18b5-4a5b-af11-6e458965b32b","region_id":"f2f7b2d5-0b32-4470-b233-09274d863806","region_slug":"eu-central","assigned_at":"2026-12-17T15:55:58.793733328Z"}
```

Read the report with `GET /api/admin/residency/report`.

</div>
</div>

The report lists every region and every tenant's assignment. Its `summary`
carries `unassigned_count`, which the console shows as **Not placed**. A
reviewer wants it at zero.

**Check it:** on an engine started with `INSTANCE_REGION`, write as a tenant
assigned to a different region and expect the `421`. Each refused write also
carries `X-CMS-Region` with the engine's own region. The security report's
`data-residency` row reads `PASS` and names the region once the engine checks
writes. Without `INSTANCE_REGION`, the row reads `WARN` with
`data-residency plugin active but INSTANCE_REGION not set`.

## Masking

> **Requires** a license with the `pii-mask` feature. See [pricing](https://lyeve.com/pricing/).

[PII masking](../features/pii-masking.md) redacts personal data in text
response bodies, whatever their size. Text means JSON, XML, form data,
JavaScript and any `text/*` type. The built-in patterns also run over every
log line. Binary bodies and event streams pass through.

Six patterns are built in:

- tokens
- email addresses
- phone numbers
- IPv4 addresses
- credit card numbers, with the issuer prefix and Luhn checked
- US social security numbers

A tenant can add up to 50 enabled rules of its own. A custom pattern is at
most 512 characters and is compiled when it is saved. Patterns are RE2,
which runs in linear time, so no pattern can stall a response.

On the Admin API these paths are never masked, because the personal data is
the record being administered there:

- `/api/admin/gdpr`
- `/api/admin/auth`
- `/api/admin/users`
- `/api/admin/invitations`
- `/api/admin/admin-tokens`
- `/api/admin/api-keys`

Reads there are still recorded. A super admin also reads these in full, and
each of those reads is recorded:

- the audit log
- the content activity log
- legal holds
- the compliance export of a legal hold
- a tenant's member list

Everyone else gets them masked. Answers that hold only configuration or text
the product ships are sent as written and not recorded, as
[PII masking](../features/pii-masking.md#how-it-works) lists.

The access log records `viewer_user_id`, `viewer_role`, `pii_type` and
`accessed_at` for every response that carried personal data to a signed-in
caller. It is kept for `PII_MASK_RETENTION_DAYS` days.

Masking is a safety net. Roles, access rules and tenant scoping decide who
may read a record. Masking catches what those let through into a log or a
response. In the console, **Settings > PII masking** has two tabs. **Rules**
lists the tenant's own rules and the presets in the order they run.
**Unmasked reads** lists the reads made in full.
[PII masking](../features/pii-masking.md) adds a rule both ways.

**Check that masking is on.**

<div class="paths">
<div data-path="console">

Open **Settings > Security**. The **PII masking** control reads **Enforcing**
when masking is active.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/security/controls \
  -H "Authorization: Bearer $TOKEN"
```

The `pii-mask` entry under `controls` reads `PASS` when masking is active:

```json
{"control":"pii-mask","status":"PASS","detail":"response masking + log PII handler active"}
```

</div>
</div>

Then read any entry whose text holds an email address through the Content
API. You see `[redacted-email]` in its place.

## Tenant deletion

> **Included free** on every install.

`DELETE /api/admin/tenants/{id}` takes a `super_admin` signed in with a
session, not an API key. The request carries the super admin's password, or
the current code from their authenticator app when their account has
two-factor authentication. See [Tenants](../features/tenants.md).

**Delete a tenant.**

<div class="paths">
<div data-path="console">

1. Open **Operations > Tenants**.
2. On the tenant's row, choose the trash icon, labeled **Delete** and the
   tenant's name.
3. Type your sign-in password in **Your password**. An account with two-factor
   authentication types the current code in **Authentication code** instead.
4. Choose **Delete** in the dialog. It stays off until the field holds a
   value.

The page confirms with the tenant's name, such as **Northwind Traders
deleted.**

</div>
<div data-path="api">

Copy the tenant's `id` from `GET /api/admin/tenants` into `TENANT_ID`, then:

```bash
curl -X DELETE http://localhost:3001/api/admin/tenants/$TENANT_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"current_password": "<your password>"}'
```

The answer is `204 No Content`. `current_password` is your own sign-in
password. With two-factor authentication, send the current code as
`mfa_code` instead. Without `current_password`, an account with no
two-factor authentication gets `403` and
`password is required to confirm this change.`

</div>
</div>

It is a hard delete, not a flag. Every row carrying the tenant is deleted in
one transaction, so the request removes all of it or none of it. The server
refuses to start while any table that holds tenant data has no deletion
covering it, so a tenant delete never leaves rows behind.

The delete also removes the tenant's stored media files: each original, its
thumbnails and its transformed versions. They go once the delete has
committed. A file the storage provider refuses is tried again, after a
restart too, until it is gone. The console's confirmation dialog on v0.35.0
still says the files stay in the storage backend, which the engine no longer
does.

While the tenant has an active legal hold, the delete answers `409` with
`the tenant has an active legal hold: release it before deleting the tenant`.

`POST /api/admin/tenants/{id}/archive` is the reversible alternative, and it
deletes nothing. `POST /api/admin/tenants/{id}/restore` brings an archived
tenant back. Each answers `200` with the tenant, whose `archived` field
reads `true` or `false`. In the console, the tenant's own page has
**Archive** and then **Restore**.

## Is it enforcing?

`GET /api/admin/security/controls` takes a `super_admin` and reports each
control's status live. Each entry names a `status` and a `detail`. An entry
that is not `PASS` also carries a `remedy` sentence on what turns it on:

| Status | Console label | Meaning |
|---|---|---|
| `PASS` | **Enforcing** | The control is on and checking requests. |
| `WARN` | **Not configured** | The control is included but not configured. |
| `FAIL` | **Not enforcing** | The control is configured but not checking requests. |
| `SKIP` | **Not active** | The control does not run on this install, or does not apply to it. |

Its controls include `pii-mask` and `data-residency`. In the console,
**Settings > Security** shows the same report. See
[Security Controls](security-controls.md#is-it-enforcing).

## Not yet

- **SOC 2.** LyEve has no SOC 2 report.
- **Unmasked access by role.** No setting lets a role read past the masking.
  Only a super admin does, on the audit log, the content activity log, legal
  holds, a legal hold's compliance export and a tenant's member list.
- **Client geolocation.** Residency governs where a tenant's writes land, not
  where a request comes from.
