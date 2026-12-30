---
title: Answer privacy requests
description: Export or erase everything LyEve holds about one person, read each erasure result, and choose what people may export themselves.
sidebar:
  order: 52
covers:
  console: ["/admin/gdpr", "/admin/settings/privacy"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install. Legal holds need a license with the `audit-retention` feature. See [pricing](https://lyeve.com/pricing/).

A person can ask for a copy of the data you hold about them. They can also
ask you to erase it. GDPR calls each of these a data subject request. This
page takes one request from the moment it arrives to the moment you can
answer the person.

The console steps assume you are signed in as a super admin. The API steps
assume `$TOKEN` holds the `token` field that `POST /api/admin/auth/login`
answers for that account.

## What a request covers and who may run it

An export collects what every part of the install keeps about the person
into one JSON bundle. An erasure removes the person's rows, or anonymizes
them where a row has to stay. Both reach content, uploads, mail, sign-in
records, form submissions, comments, flow runs and the audit log.
[Data protection](../trust/data-protection.md#right-to-erasure) lists what
each part keeps and what an erasure leaves.

| Task | Where | Who |
|---|---|---|
| Export or erase a person's data | **Settings** > **Privacy requests** | Super admin |
| Require proof before a person's own export or erasure | **Settings** > **Privacy requests** | Super admin, for every tenant |
| Choose what an erasure does to form submissions | **Settings** > **Privacy** | Admin or super admin of the tenant |
| Choose what people may export and who may | **Settings** > **Privacy** | Admin or super admin of the tenant |

Anyone else who opens **Privacy requests** gets a page that says only a
super admin can open it.

You name the person by an identifier. It is an email address, a user id or
an IP address, 1 to 320 characters. A first name or any other bare word is
refused, because an erasure would redact that word in everyone's records.

## Export a person's data

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy requests**.
2. Under **Export subject data**, enter the person's email address or user
   id in **Subject (email or ID)**.
3. Choose **Export**.

The page counts what it found, such as **1 record from 1 of 7 plugins**. It
shows the bundle below the count. **Download JSON** saves it as
`dsar-export-<identifier>.json`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "dana.privacy@example.com"}'
```

For a person who has an account and nothing else, the answer reads like
this. The account record under `plugins` is cut to `...` here:

```json
{"identifier":"dana.privacy@example.com","plugins":{...},"incomplete":false,"matched_tenants":["default"],"scope":{"mode":"tenant","tenants":["default"],"tenants_requested":1,"tenants_covered":1},"summary":{"total_records":1,"plugins_queried":7,"plugins_with_data":1},"errors":[]}
```

</div>
</div>

Check three things before you send the bundle to the person:

- `incomplete` is `false` and `errors` is empty. When a part failed, the
  console shows **This export is incomplete** above the bundle. Export again
  before you send the file.
- `scope.tenants_covered` equals `scope.tenants_requested`, so every tenant
  you asked about answered.
- `summary.total_records` is not `0` for a person you know has an account.
  A `0` usually means a typing error in the identifier.

The console asks about your own tenant. On a multi-tenant install, the API
takes `"all_tenants": true` to sweep every tenant, as
[Data protection](../trust/data-protection.md#subject-access-export)
describes with every field of the bundle.

## Erase a person's data

An erasure cannot be undone. Export the person's data first if you have to
answer them with a copy.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy requests**.
2. Under **Erase subject data**, enter the person's email address or user
   id in **Subject (email or ID)**.
3. Enter it again in **Type the subject again to confirm**. **Erase
   permanently** stays unavailable until the two match.
4. Choose **Erase permanently**.

The page shows the result below the form. For the person above it reads
**Erasure complete** and **Erased 2 rows for dana.privacy@example.com.** The
next section names every result.

![Typing the subject twice, the erase button turning available, and the result.](../tutorial/media/privacy-and-audit-erase.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/gdpr/erase \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "dana.privacy@example.com"}'
```

For the person above, the answer reads:

```json
{"identifier":"dana.privacy@example.com","total_rows":2,"complete":true,"errors":null}
```

</div>
</div>

The person is signed out and locked before anything is erased. Every other
part erases next. The account is anonymized last: its address becomes
`erased-<user id>@localhost` and its roles are cleared.

To reach the person's audit log entries, erase by their user id. An email
address matches none of them.

### Read the result

The console names each result in an alert, and the API says the same with
its status and fields.

| Console | API | What it means | What to do |
|---|---|---|---|
| **Erasure complete** | `200`, `complete` is `true` | Every part erased. `total_rows` counts the rows removed or anonymized. | Tell the person. The alert clears itself after a few seconds. |
| **Erasure held** | `200`, `complete` is `false`, with `holds` | A legal hold covers the person. Nothing was erased. | Release the hold when the matter is closed, then erase again. See [Legal holds](#legal-holds-that-stop-an-erasure). |
| **Erasure kept some records** | `207`, `complete` is `false`, no `failed` | Rows were kept because another account in the tenant holds the same address. The rest was erased. | Nothing. A repeated erasure does not reach those rows. |
| **Erasure incomplete** | `207`, `complete` is `false`, with `failed` | A part failed, such as a storage provider that was down. The account stays signed out and locked. | Fix the cause, then erase again. The repeat finishes the job. |

The held, kept and incomplete alerts stay until you close them.

![Erasure held: nothing was erased for dana.privacy@example.com, with the hold Open complaint listed](images/features-answer-privacy-requests-held.png)

An incomplete erasure lists the reasons the API sends in `errors`:

```json
"errors": [
  "not finished: <the parts named in failed>",
  "the account was not erased: it is signed out and locked until every other part has erased",
  "repeat the request to finish the erasure"
]
```

Do not erase by the shared address to reach the kept rows. An erasure by
address reaches every account that holds it, so it anonymizes the other
account too.

A person who erases their own account starts an erasure that runs in the
background and retries itself. When it still has not finished after three
runs, a super admin runs it again. That is API only:
[Analytics](analytics.md#finish-an-erasure-that-stopped) shows how.

## Choose what an erasure does to form submissions

A form submission can name more than one person. Someone else may have
filled it in and named the person in one field. Each tenant chooses what an
erasure does with a submission that holds the person's address:

| Console choice | Mode | What an erasure does |
|---|---|---|
| **Decide for each submission** | `auto` | The default. Deletes a submission whose only addresses are the person's. Clears only the person's values in one that also holds another address. |
| **Always clear the person's values** | `soft` | Keeps every submission and sets the person's values to `null`. |
| **Always delete the submission** | `hard` | Deletes every matching submission, with whatever anyone else entered in it. |

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy**.
2. Under **Form submissions on erasure**, choose one of the three options.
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

The answer is the stored mode:

```json
{"mode":"soft"}
```

`GET` on the same path reads it, and reads `auto` when the tenant never
chose.

</div>
</div>

The choice applies to every erasure in the tenant that runs after the save.

## Let people export their own data

A signed-in person can download their own data, and erase their own account,
with no admin involved. [Analytics](analytics.md#export-your-own-data) shows
the calls a person or your own frontend makes. Three settings decide what
they get and what they prove first.

### Choose the sections

An export is made of sections, one for each kind of data the install keeps.
**Account** is the account itself. A section shows only while the part of
the install that keeps it runs. Every section is offered until someone
leaves it out.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy**.
2. Under **Exporting their own data**, find **What a person may include**.
   A checked section is offered.
3. Uncheck each section you want to leave out, and choose **Save**.

The page confirms **Saved. The next export offers these.** A section left out
while its part of the install is not running is named after **Also left
out**, and it stays left out when that part runs again.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/analytics/gdpr/export-sections \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"excluded": ["email"]}'
```

The answer lists each section with whether it is offered:

```json
{"sections":[{"section":"ai","offered":true},{"section":"analytics","offered":true},{"section":"builder","offered":true},{"section":"email","offered":false},{"section":"engine","offered":true},{"section":"flow","offered":true},{"section":"magic-link","offered":true},{"section":"schema","offered":true}],"excluded":["email"]}
```

Send the full list each time. `{"excluded": []}` offers every section again.
`GET` on the same path reads the state.

</div>
</div>

With every section unchecked, nobody in the tenant can export their own data.

### Choose who may export

Every role may export its own data, and erase its own account, until the
tenant names the roles that may. Admins and super admins always may.

<div class="paths">
<div data-path="console">

1. On **Settings** > **Privacy**, find **Who may export their own data**.
2. Choose **Every role**, or choose **Chosen roles** and check each role
   under **Roles that may export**.
3. Choose **Save**.

The page confirms **Saved. The next export follows this choice.** With
**Chosen roles** and no role checked, only admins and super admins can
export.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/analytics/gdpr/export-roles \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"roles": ["viewer", "editor"]}'
```

The answer is the stored list, sorted:

```json
{"roles":["editor","viewer"]}
```

An empty list lets every role export. A role is 1 to 64 characters, and at
most 64 are listed. `GET` on the same path reads the list.

</div>
</div>

A person whose role is not listed gets `403` with
`your role may not export its data`, or `your role may not erase its account`.

### Require proof first

An export hands one caller a person's whole history, and an erasure cannot
be undone. A super admin can require proof before either one runs. The
setting holds for every tenant on the install. Nothing is required until a
super admin checks something.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Privacy requests**.
2. Under **Before a person exports their own data**, find **Required
   checks**.
3. Check any of **Their password**, **A code from their authenticator app**
   and **A code sent to their email address**.
4. Choose **Save**.

The page confirms **Export requirements saved. They apply to the next
export on every tenant.** The same checks apply to a person's own erasure.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/analytics/gdpr/export-step-up \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"factors": ["password", "email"]}'
```

```json
{"factors":["password","email"]}
```

`factors` takes `password`, `code` and `email`. An empty list requires
nothing. `GET` on the same path reads the list.

</div>
</div>

![Required checks with Their password and A code sent to their email address checked, above Save](images/features-answer-privacy-requests-required-checks.png)

Each check has a cost. A person who signs in only through an identity
provider has no password, so they cannot export while **Their password** is
checked. The same holds for **A code from their authenticator app** and a
person without two-factor sign-in. **A code sent to their email address**
needs email set up on the install.

The person answers in the body of their export or erasure:

| Checked | Field | Answer |
|---|---|---|
| **Their password** | `password` | The account's password. |
| **A code from their authenticator app** | `mfa_code` | A current code from their app. |
| **A code sent to their email address** | `email_code` | The six-digit code mailed by `POST /api/v1/gdpr/export/step-up/email`, or `/api/v1/gdpr/erase/step-up/email` for an erasure. |

**Check it:** with **Their password** checked, a person's export with no
answer is refused:

```json
{"error":"confirm it is you before exporting your data","code":"step_up_required","factors":["password"],"request_id":"..."}
```

The same export with `"password"` in the body downloads the file.
[Analytics](analytics.md#ask-the-person-to-prove-it-is-them) lists every
refusal the person can meet.

## Legal holds that stop an erasure

> **Requires** a license with the `audit-retention` feature. See [pricing](https://lyeve.com/pricing/).

A legal hold keeps records while a dispute or an inquiry is open. An erasure
looks for an active hold, in any tenant, whose **Resource id** or actor
equals the identifier you erase. Letter case does not matter. While one
exists, the erasure erases nothing. A request can name the person by user id or
by address, so place one hold on their user id and one on each address they
use.

1. Place a hold on the person. In the console, open **Insight** > **Audit
   log**, choose the **Retention and holds** tab, then **New hold**. Enter a
   **Name**, such as `Open complaint`, and the person's address in
   **Resource id**. Choose **Create**. With the API, send the same values:

   ```bash
   curl -X POST http://localhost:3001/api/admin/legal-holds \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "Open complaint", "filter_resource_id": "dana.privacy@example.com"}'
   ```

   The answer is `201` with the hold. Its `id` was `dda91a2b-...` here,
   shortened.

2. Erase the person. The console shows **Erasure held** and lists
   **Open complaint**. The API answers `200`:

   ```json
   {"identifier":"dana.privacy@example.com","total_rows":0,"complete":false,"errors":null,"holds":[{"id":"dda91a2b-...","reason":"Open complaint"}]}
   ```

3. When the matter is closed, release the hold. In the console, choose
   the open lock icon on its row on the **Retention and holds** tab, named
   **Release Open complaint**, then **Release** in the dialog. With the API, send
   `DELETE /api/admin/legal-holds/<id>`, which answers `204`.
4. Erase the person again. The console shows **Erasure complete**.

A person's own erasure answers `409` while a hold names their user id. A
hold placed after their erasure started defers it until the hold is
released.
[Data protection](../trust/data-protection.md#legal-holds) describes every
hold filter and the compliance export.

## Errors

| Status | Message | When |
|---|---|---|
| `400` | `identifier contains invalid characters` | The identifier holds a control character. |
| `400` | `mode must be auto, soft or hard` | A form erasure mode is misspelled. |
| `400` | `an excluded section is not known` | A section is neither one the install exports now nor one already left out. |
| `400` | `a role must be 1 to 64 characters`, `two roles differ only by case`, `at most 64 roles may be listed` | The export roles list is malformed. |
| `400` | `a factor is not one of password, code and email` | A required check is misspelled. |
| `400` | `missing tenant context` | An export setting was sent with no tenant chosen. |
| `400` | `the form erasure mode belongs to a tenant, and the request names none` | The form erasure mode was sent with no tenant chosen. |
| `403` | `This route needs a signed-in session.` | A privacy setting was sent with an admin token. Sign in instead. |
| `403` | `this route needs a signed-in session` | A person's own export was sent with an API key. The person signs in instead. |
| `403` | `insufficient permissions` | The caller lacks the role the route needs, such as an editor or a tenant admin calling an export or an erasure. |
| `422` | `identifier must be an email address, an account id or an IP address` | The identifier is a bare word, such as a first name. |
| `422` | `this engine has no way to send mail, so email cannot be required` | **A code sent to their email address** was checked on an install with no email. |
| `503` | `legal hold status is unavailable; erasure was not attempted` | The hold check failed. Nothing was erased. Repeat the request. |
| `503` | `the subject could not be signed out; erasure was not attempted` | Nothing was erased. Repeat the request. |
| `503` | `the subject's addresses could not be read; erasure was not attempted` | Nothing was erased. The person is signed out and locked. Repeat the request. |
| `503` | `the subject's addresses could not be read; export was not attempted` | Nothing was read. Repeat the request. |

## Related

- [Data protection](../trust/data-protection.md): what each part keeps, what
  an erasure leaves, legal holds, retention and masking.
- [Analytics](analytics.md#let-users-export-or-erase-their-data): the calls a
  person makes to export or erase their own data.
- [Audit log](audit-log.md): find the entries a privacy request wrote.
