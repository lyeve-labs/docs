---
title: Audit log
description: Record who did what in LyEve Console and the Admin API, and search and export the log. Set how long entries stay with retention policies and legal holds.
sidebar:
  order: 6
covers:
  console: ["/admin/audit-log", "/admin/audit-log/retention"]
  api:
    - "DELETE /api/admin/legal-holds/{id}"
    - "DELETE /api/admin/retention-policies/{id}"
    - "GET /api/admin/audit-log"
    - "GET /api/admin/audit-log/verify"
    - "GET /api/admin/legal-holds"
    - "GET /api/admin/legal-holds/settings"
    - "GET /api/admin/retention-policies"
    - "POST /api/admin/audit-log/export"
    - "POST /api/admin/audit-log/export-all"
    - "POST /api/admin/audit-log/prune"
    - "POST /api/admin/audit-log/rehash"
    - "POST /api/admin/legal-holds"
    - "POST /api/admin/retention-policies"
    - "POST /api/admin/retention/compliance-export"
    - "POST /api/admin/retention/enforce"
    - "PUT /api/admin/legal-holds/settings"
    - "PUT /api/admin/retention-policies/{id}"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Requires** a license with the `audit` feature. Streaming the log to an outside sink also needs `audit-pro`, which a license with `audit` does not include. See [pricing](https://lyeve.com/pricing/).

The audit log records the actions admins and the instance take: who acted,
what they changed, when, and from which address. You can search it, export it
as JSON or CSV, send an export to an S3 bucket, and decide how long entries are
kept.

:::tip[Best for]
- **Answering "who changed this, and when".** Filter by actor, action,
  resource or time range.
- **Handing evidence to an auditor.** Export a range as CSV, or upload it to
  an encrypted S3 object.
- **Keeping a copy in your SIEM.** With `audit-pro`, each new entry is
  [streamed](audit-log-streaming.md) to Splunk, Datadog or your own HTTPS
  endpoint. It arrives 10 to 30 seconds after it is written.
- **Keeping records exactly as long as a policy says.** Retention policies
  delete or archive by action and resource type. Legal holds keep what a case
  needs.
:::

:::note[Use something else when]
- You want what the instance logged while handling requests, such as errors
  and timings. [Logs](logs.md) hold those.
- You want the exact request and response of a recent call.
  [Request capture](request-capture.md) keeps them for 24 hours.
:::

## How it works

- Each entry is one action. Its **action** names the area and the verb, such
  as `schema.create` or `auth.login`. Its **resource type** is a plain name,
  such as `user` or `schema`, and its **resource id** names the one thing
  acted on.
- Nothing in the API edits an entry, except a privacy erasure. An erasure
  anonymizes the subject's personal data in their entries.
- Entries leave the log in three ways: a super admin prune, a retention
  policy, or the deletion of their tenant.
- Each entry carries a `sequence` and a `chain_hash`. The sequence is the
  entry's position in the log. The chain hash is a keyed hash of the entry and
  of the entry before it. A changed or missing entry therefore shows.
- A tenant admin sees only their own tenant. IP addresses and user agents are
  masked, and so is every text value in an entry's before and after state. A
  super admin sees full values and every tenant.
- Creating, changing, cloning, archiving, restoring, moving or deleting a
  tenant other than the one your request acts in is filed under no tenant. Only
  a super admin sees those entries.
- A super admin's change to an account is filed under the account's tenant, and
  a grant or removal of access under the tenant it names. That tenant's admins
  see it. A change to an account with no tenant is filed under none.

A prune, a retention pass and an erasure leave a signed seal for each entry
they remove or anonymize. A seal keeps the chain verifiable across the gap.
A super admin checks the chain with
[`GET /api/admin/audit-log/verify`](#verify-the-chain). On this release,
deleting a tenant removes its entries without a seal, so verify reports the
positions after them as broken.

## In the console

Open **Insight > Audit log**. The page has three tabs.

- **Entries** lists the log, newest first. Each row shows the time, action,
  resource, user and IP address.
- **Retention and holds** lists the retention **Policies** and the **Legal
  holds**.
- **Streaming** holds [audit log streaming](audit-log-streaming.md).

On **Entries**, the list filters as you type in the search box. The box takes
a user id, an action such as `auth.login`, or a resource type such as
`schema`. It matches whole values only. A UUID matches the user who acted, or
the resource id when no user matches. Pick an action under **All actions**, or
a **From** and **To** date, to narrow it further.

**Export JSON** downloads the entries that match the dates, action and
resource type, up to 100,000. A super admin also sees **Export all**, which
exports every tenant, and **Prune**.

![The Entries tab of the audit log listing recent actions, newest first, each with its time, action, resource and the user who acted.](images/audit-log.png)

On **Retention and holds**, **New policy** and **New hold** add one.
**Enforce now** runs the policies at once. The open padlock button at the end
of a hold's row releases the hold after you confirm with **Release**.

![The Retention and holds tab: a policy keeps every event on user for 1 year, and the hold Case 2026-114 protects entries on user.](images/audit-log-retention.png)

These tasks have no console control on this release, so they use the API:

- checking the chain and rehashing it
- sending an export to S3
- exporting what a legal hold preserves

## Turn it on

1. Install a license that includes `audit`. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).
2. Set `LYEVE_AUDIT_HMAC_KEY` to 64 hex characters. Generate one with
   `openssl rand -hex 32`. A production instance refuses to start without it.
   Outside production, a missing key logs a warning and the chain is not
   protected by a secret.

Keep `LYEVE_AUDIT_HMAC_KEY` stable. Changing it breaks the chain for entries
written before the change. A [rehash](#verify-the-chain) given the old key
re-signs it. Without the license, the audit log routes answer `402` with
`payment_required`.

## Try it

This needs a license with `audit` and an admin account. The steps read the
entries the [quickstart](../getting-started/quickstart.md) wrote when it
created the `post` content type.

The API steps need a token in `TOKEN`. Get one by signing in, as
[Sign in](../getting-started/quickstart.md#3-sign-in) in the quickstart shows.

Read the newest entry:

<div class="paths">
<div data-path="console">

1. Open **Insight > Audit log**.

The **Entries** tab shows the newest entry on top. The count of entries is
under the title and on the **Entries** tab.

</div>
<div data-path="api">

1. Ask for one entry:

   ```bash
   curl "http://localhost:3001/api/admin/audit-log?limit=1" \
     -H "Authorization: Bearer $TOKEN"
   ```

The answer holds the newest entry. Here it is a sign-in:

```json
{
  "data": [
    {
      "id": "debd2f8c-3b17-4a0a-8453-50cdc7a3fe05",
      "sequence": 531,
      "tenant_id": "default",
      "user_id": "59086821-48e8-48e8-bc9b-ed367570f029",
      "action": "auth.login",
      "resource_type": "user",
      "resource_id": "59086821-48e8-48e8-bc9b-ed367570f029",
      "ip": "10.39.0.4",
      "user_agent": "curl/8.18.0",
      "created_at": "2026-12-17T16:39:24.397707Z",
      "chain_hash": "c713bcefb6c8295e09e37c75165eead97a5a677111d48f07c04e6cf69d1f2bf8",
      "after_state": {"step": "password", "method": "password", "status": 200}
    }
  ],
  "total": 524,
  "limit": 1,
  "offset": 0
}
```

- `user_id` is the account that acted.
- `ip` and `user_agent` say where the request came from.
- `after_state` is what the action recorded about the change. Some actions
  also record a `before_state`.
- `total` is the number of entries you can read.

A tenant admin reads the address masked, such as `***.***.***.4`, and each
text value in the state as `[redacted]`.

</div>
</div>

Narrow the list to changes to content types:

<div class="paths">
<div data-path="console">

1. Type `schema` in the search box.

The list shows only entries whose resource type is `schema`. The quickstart's
entry reads **schema.create** with **schema/post** as its resource.

</div>
<div data-path="api">

1. Filter by resource type and resource id:

   ```bash
   curl "http://localhost:3001/api/admin/audit-log?resource_type=schema&resource_id=post&limit=10" \
     -H "Authorization: Bearer $TOKEN"
   ```

The answer holds the `schema.create` entry for `post`:

```json
{
  "data": [
    {
      "sequence": 6,
      "action": "schema.create",
      "resource_type": "schema",
      "resource_id": "post",
      "created_at": "2026-12-17T14:35:05.099706Z"
    }
  ],
  "total": 1,
  "limit": 10,
  "offset": 0
}
```

The entry also carries the user, address and chain hash. Its `after_state`
holds the content type's definition as it was created.

</div>
</div>

Download the two newest entries as CSV. The console exports JSON only, so
this step uses the API:

1. Ask for a CSV export with a limit of 2:

   ```bash
   curl -X POST http://localhost:3001/api/admin/audit-log/export \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"format": "csv", "limit": 2}'
   ```

The answer is a CSV file with a header row and one line per entry:

```text
id,user_id,action,resource_type,resource_id,ip,user_agent,ts,before_state,after_state
debd2f8c-3b17-4a0a-8453-50cdc7a3fe05,59086821-48e8-48e8-bc9b-ed367570f029,auth.login,user,59086821-48e8-48e8-bc9b-ed367570f029,***.***.***.4,curl/8.18.0,2026-12-17T16:39:24.397707Z,,"{""method"":""[redacted]"",""status"":200,""step"":""[redacted]""}"
140f156e-5ecc-40db-99c9-9ed0cbbb5aa0,59086821-48e8-48e8-bc9b-ed367570f029,config_sync.apply,config_bundle,"flows,permissions,settings,webhooks",***.***.***.4:49216,curl/8.18.0,2026-12-17T16:38:53.835466Z,,
```

The export masks the address and the text values in the state, even for a
super admin.

List the retention policies. A new install has none:

<div class="paths">
<div data-path="console">

1. Open the **Retention and holds** tab.

**Policies** reads **No retention policies yet**, and **Legal holds** reads
**No legal holds yet**.

</div>
<div data-path="api">

1. List the policies:

   ```bash
   curl http://localhost:3001/api/admin/retention-policies \
     -H "Authorization: Bearer $TOKEN"
   ```

The answer holds an empty list:

```json
{ "data": [], "limit": 50, "offset": 0, "total_count": 0 }
```

</div>
</div>

## Search the log

`GET /api/admin/audit-log` needs an admin. An
[admin token](../how-to/admin-tokens.md) can call it, and the tenant export,
when it holds the `audit:read` grant.

| Parameter | Meaning | Default |
|---|---|---|
| `actor` | User id of the actor. | all |
| `action` | Exact action name. | all |
| `resource_type` | Exact resource type. | all |
| `resource_id` | Exact resource id. | all |
| `from` | RFC 3339, inclusive. | none |
| `to` | RFC 3339, exclusive. Must be after `from`. | none |
| `tenant_id` | One tenant. Super admin only, ignored for anyone else. | your tenant, or every tenant for a super admin |
| `limit` | Page size. A larger value reads 500. | `50` |
| `offset` | Rows to skip. | `0` |

The list writes out pending entries before it reads, so an action you just
took is in the result. If some were still queued, the answer carries
`"pending_writes": true` and `total` is short.

### Find an account change or a sign-in

The entries in this table have the resource type `user`, and their resource id
is the account the entry is about.

| Action | Recorded when | What the state holds |
|---|---|---|
| `user.create` | A super admin creates an account. | `roles` |
| `user.roles.update` | A super admin changes an account's roles. | `roles`, before and after |
| `user.state.update` | A super admin disables or enables an account, or changes its end date. | `disabled` and `expires_at` |
| `user.password.set` | A super admin sets an account's password. | `remove_passkeys`, only when the account's passkeys were kept |
| `user.passkeys.remove` | Setting a password removed the account's passkeys. | `count` |
| `user.passkeys.remove_failed` | A password was set, but the removal of passkeys added during the change failed. | Nothing |
| `user.delete` | A super admin deletes an account. | `roles` it held before |
| `multitenant.membership.grant` | An account gets access to a tenant, or other roles in it. | `tenant_id`, and `roles` before and after |
| `multitenant.membership.revoke` | An account loses access to a tenant. | `tenant_id`, and the `roles` it held before |
| `auth.login` | A sign-in succeeds. | `method` and `status` |
| `auth.login.mfa_required` | The password is right and a second factor is due. | `method`, `step` and `status` |
| `auth.login.refused` | A sign-in with a password, a second factor or a provider does not succeed. | `method` and `status` |

Only an account a super admin creates gets a `user.create` entry. One made by
the first-run setup, single sign-on, a trusted token issuer, a magic link or a
SCIM directory does not. A SCIM directory's changes to an account, such as
disabling it, write no `user.*` entry either.

How to read a sign-in entry:

- `method` is `password`, `oauth` or `saml`. OAuth and SAML entries also carry
  the `provider`.
- For a password sign-in, `step` is `password` or `second_factor`. When the
  second factor was a passkey, `factor` is `webauthn`.
- `status` is the HTTP status the sign-in answered. A refused entry with a
  status of 500 or more is a failure, such as a provider that did not answer,
  and not a wrong password.
- On a refused sign-in, read the account from the resource id, never from
  `user_id`. `user_id` is empty, or it is the account the browser was already
  signed in with.
- When the attempt was not matched to an account, the resource id is empty.
  `subject_digest` then holds a digest of the address, if one was given.
- An attempt the sign-in rate limit stops with `429` is not recorded. A `429`
  for too many wrong codes is.
- A sign-in canceled or denied at an OAuth provider is not recorded. Neither is
  a second factor sent after the sign-in expired or was already completed, a
  return from an OAuth provider after its sign-in expired, or a provider sign-in
  refused because the browser is signed in to another tenant.

Magic links use the resource type `magic_link`, with the actions
`magic_link.request`, `magic_link.verify` and `magic_link.verify.mfa_required`.
Their resource id is a digest of the address, and a refused link is not
recorded. When a magic link needs a second factor, that step is recorded as
`auth.login` or `auth.login.refused`, with the `method` `password` and the
`step` `second_factor`. For command line sign-ins, see
[Sign in from a command line tool](sign-in-from-a-command-line-tool.md). The
list of [what is recorded](../trust/security-controls.md#audit-trail) also names password
resets and changes to a second factor.

Find the refused sign-ins of one account:

<div class="paths">
<div data-path="console">

1. Type `auth.login.refused` in the search box.
2. Pick **auth.login.refused** under **All actions**, which lists the actions
   on the page.
3. Replace the text in the search box with the account's id.

The list shows that account's refused sign-ins. If the account was itself
signed in during any refused attempt, the list shows only those entries,
because the search matches `user_id` first. The API request finds them all.

</div>
<div data-path="api">

1. Filter by the action and the account's id:

   ```bash
   curl "http://localhost:3001/api/admin/audit-log?action=auth.login.refused&resource_id=<user-id>" \
     -H "Authorization: Bearer $TOKEN"
   ```

The answer holds that account's refused sign-ins, newest first.

</div>
</div>

Neither finds an attempt that was not matched to the account.

## Export the log

| Request | Who |
|---|---|
| `POST /api/admin/audit-log/export` | An admin. Exports their own tenant. |
| `POST /api/admin/audit-log/export-all` | A super admin. Exports every tenant. |

Both take the same body. Every field is optional except `format`.

| Field | Meaning | Default |
|---|---|---|
| `format` | `json` or `csv`. CSV has a header row. | |
| `from` | RFC 3339, inclusive. | none |
| `to` | RFC 3339, exclusive. Cannot be before `from`. | none |
| `action`, `resource_type` | Exact filters. | all |
| `limit` | Rows. `0` means the default. Values above 1,000,000 are capped. | `100000` |
| `s3` | `{"bucket", "key", "region"}`. Uploads the export instead of returning it. | none |

Both exports mask IP addresses and the text values in the state. User agents
are cut to the browser or client name and version. A compliance export of a
legal hold (below) keeps full values.

A download starts streaming before every row is read. If a row fails midway,
the file ends early and the status is still `200`. Compare the row count with
what you expect.

Every `export-all` records an `audit.export.all_tenants` entry, filed under
no tenant. It names the format, the filters and whether the rows went to a
download or to S3.

### Send an export to S3

Add `"s3": {"bucket": "my-audit", "region": "us-east-1"}` to the body. The
answer is:

```json
{ "rows_written": 5210, "object_key": "audit-exports/acme/2026/10/01/audit-export.csv", "bucket": "my-audit", "elapsed": "1.84s" }
```

- `region` is required. Without it the export answers `503` with
  `s3: failed to create client`.
- When the instance finds no AWS credentials, or S3 refuses the upload, the
  export answers `503` with `s3: upload failed`.
- Objects are encrypted at rest with S3 server-side encryption (`AES256`).
- On the tenant export the object key is always under
  `audit-exports/<tenant>/<YYYY/MM/DD>/`, and a `key` you send is ignored.
- On `export-all` the `key` you send is used. It is required and cannot
  contain `..`. The format extension is added when the key lacks it.
- Credentials come from the standard AWS sources: environment variables, the
  shared config file, or the instance role.

## Prune old entries

A prune deletes the entries in your tenant that are older than a cutoff. It
needs a super admin.

<div class="paths">
<div data-path="console">

1. On **Insight > Audit log**, choose **Prune**.
2. The dialog asks **Delete older audit entries?** Pick a date under
   **Delete entries older than**.
3. Choose **Delete**.

When entries were deleted, the page says **Pruned** with the count, such as
**Pruned 12 audit log entries.** Pruned entries cannot be recovered or
exported afterward.

</div>
<div data-path="api">

1. Send the cutoff as an RFC 3339 time:

   ```bash
   curl -X POST http://localhost:3001/api/admin/audit-log/prune \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"older_than": "2025-01-01T00:00:00Z"}'
   ```

The answer counts the deleted entries. A new install has none that old:

```json
{ "deleted": 0 }
```

A cutoff later than now answers `400`.

</div>
</div>

A prune skips every entry a legal hold covers. Two prunes never run at once,
and audit writes go on while a prune runs.

Each prune records itself in two entries:

- Before it deletes anything, an `audit.prune.started` entry with the cutoff,
  the tenant and the legal holds it leaves out.
- When it ends, an `audit.prune` entry with the cutoff, the count and the first
  and last sequence it removed. `started_sequence` points back to the
  `audit.prune.started` entry. A prune that stopped on a failure is marked
  `"interrupted": true`.

An `audit.prune.started` entry that no `audit.prune` entry points back to
marks a prune that did not finish. The next prune finishes the range.

## Verify the chain

`GET /api/admin/audit-log/verify` walks the whole chain. It reads every
tenant's entries and the seals left by deletions and erasures. It needs a
super admin.

```bash
curl http://localhost:3001/api/admin/audit-log/verify \
  -H "Authorization: Bearer $TOKEN"
```

This answer comes from an instance where a tenant was deleted:

```json
{ "valid": false, "entries": 816, "sealed": 0, "broken": 447 }
```

- `valid` is `true` when every position verifies.
- `entries` counts the entries read.
- `sealed` counts the positions that verified through a seal.
- `broken` counts the positions that did not verify.

The answer also carries `broken_sequences`, the first 100 broken positions.
A broken chain still answers `200`. A changed or missing entry breaks every
position after it up to the next seal, so the first broken sequence is where
to look.

Positions also read as broken on an install that pruned, enforced retention,
erased a subject or deleted a user before 0.55.0.
`POST /api/admin/audit-log/rehash` accepts every entry as it stands and
re-signs the seals that still verify. A seal that does not verify stays broken
and is listed in `left_broken`. The answer also carries `rehashed`, `before`
and `resealed_from_previous_key`.

After you change `LYEVE_AUDIT_HMAC_KEY`, send the old key. The seals signed
under it are then re-signed under the new one:

```bash
curl -X POST http://localhost:3001/api/admin/audit-log/rehash \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"previous_key": "<the old 64 hex character key>"}'
```

The key serves that one request and is never stored, logged or returned. A
rehash records itself as `audit.chain.rehash`, naming the positions that were
broken before it ran. A body over 1 KiB answers `413`.

## Retention policies and legal holds

A **retention policy** says how many days entries of an action and resource
type are kept. It can archive them to your storage backend before it deletes
them. A **legal hold** keeps matching entries past their retention window
until the hold is released.

A license with `audit` includes these routes. If the license lapses while the
instance runs, policies, enforcement, placing a hold and the compliance export
answer `402`, and nothing is enforced. Listing and releasing holds still
work. A license change applies without a restart.

An active hold can name a person by address in `filter_resource_id` or by
user id in `filter_actor`. A privacy erasure that names the person the same way
then erases nothing and reports the hold, whatever the license says. A hold
set in any tenant counts. A request can use either name, so place one hold on
the person's user id and one on each address they use.

Enforcement runs once at start and then every 24 hours. Set
`RETENTION_ENFORCE_INTERVAL` to a duration such as `6h` to change that.

Create a policy that keeps successful sign-in entries for 180 days and archives
them before it deletes them. A super admin creates policies and holds:

<div class="paths">
<div data-path="console">

1. On **Insight > Audit log**, open **Retention and holds** and choose
   **New policy**.
2. Enter `auth.login` in **Event type**, `user` in **Resource type** and
   `180` in **Keep for, in days**.
3. Turn on **Archive before deleting**.
4. Enter `default` in **Archive to** and `audit-archive/` in **Path prefix**.
5. Choose **Create**.

The page says **Policy created**. The new row reads **auth.login on user**,
kept for **6 months**, then **Archived to default**.

</div>
<div data-path="api">

1. Send the policy:

   ```bash
   curl -X POST http://localhost:3001/api/admin/retention-policies \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"event_type": "auth.login", "resource_type": "user", "retention_days": 180, "archival_enabled": true, "archival_path_prefix": "audit-archive/"}'
   ```

The answer is `201` with the policy:

```json
{
  "id": "a11c0180-c550-477f-ad81-a24de06604a6",
  "event_type": "auth.login",
  "resource_type": "user",
  "retention_days": 180,
  "archival_enabled": true,
  "archival_storage": "default",
  "archival_path_prefix": "audit-archive/",
  "tenant_id": "default",
  "created_at": "2026-12-18T03:42:38.215068158Z",
  "updated_at": "2026-12-18T03:42:38.215068208Z"
}
```

</div>
</div>

- `event_type` is one whole action. A policy on `auth.login` does not cover
  `auth.login.refused` or `auth.login.mfa_required`, so give each its own. An
  empty `event_type` or `resource_type` matches everything.
- Both are stored in lower case.
- A tenant has one policy per event type and resource type. A second one
  answers `409`.
- `retention_days` defaults to `365` when you leave it out. An explicit `0`
  deletes matching entries on the next run.
- `archival_storage` defaults to `default`, and `archival_path_prefix` to
  `audit-archives/`.
- Archiving needs a storage backend. Without one, a policy that archives
  answers `422`.

Each archive is a CSV object under
`<archival_path_prefix>/<event_type>/<time>/policy-<id>-<run id>.csv`.
`<time>` reads like `20261020-030000` in UTC. The run id keeps two runs in the
same second from writing one object.

Create a hold that keeps every entry on users:

<div class="paths">
<div data-path="console">

1. On **Retention and holds**, choose **New hold**.
2. Enter `Case 2026-114` in **Name** and `user` in **Resource type**.
3. Choose **Create**.

The page says **Hold Case 2026-114 created**. The form also filters on
**Action**, **Resource id** and **Tenant**. A date range or an actor is set
with the API.

</div>
<div data-path="api">

1. Send the hold. This one also sets `filter_from`, so it keeps only the
   entries from 2026 onward:

   ```bash
   curl -X POST http://localhost:3001/api/admin/legal-holds \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "Case 2026-114", "filter_resource_type": "user", "filter_from": "2026-01-01T00:00:00Z"}'
   ```

The answer is `201` with the hold:

```json
{
  "id": "6aadc430-3b68-44b4-bab1-97508122c414",
  "name": "Case 2026-114",
  "description": "",
  "filter_action": "",
  "filter_resource_type": "user",
  "filter_resource_id": "",
  "filter_from": "2026-01-01T00:00:00Z",
  "filter_tenant_id": "",
  "tenant_id": "default",
  "created_at": "2026-12-18T03:42:38.232654944Z",
  "created_by": "59086821-48e8-48e8-bc9b-ed367570f029"
}
```

</div>
</div>

- Holds filter on `filter_action`, `filter_resource_type`,
  `filter_resource_id`, `filter_actor`, `filter_from`, `filter_to` and
  `filter_tenant_id`. `name` is required.
- `filter_tenant_id` takes the tenant's slug, such as `acme`. A tenant UUID
  answers `422`.
- A `filter_resource_id` that is a UUID is stored in lower case. It matches
  the id written in lower or upper case.
- A released hold leaves the list, but it keeps protecting its entries for 30
  days.

Run enforcement now:

<div class="paths">
<div data-path="console">

1. On **Retention and holds**, choose **Enforce now**.
2. The dialog asks **Enforce retention now?** and says it cannot be undone.
   Choose **Delete them**.

The page reports how many policies ran and how many entries were deleted,
such as **Retention enforced across 2 policies. 0 entries were deleted.**

</div>
<div data-path="api">

1. Ask for a run:

   ```bash
   curl -X POST http://localhost:3001/api/admin/retention/enforce \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{}'
   ```

The answer has one entry in `results` for each policy. This instance also had
a policy on every `user` event:

```json
{
  "policies_processed": 2,
  "results": [
    {"policy_id": "c9190594-4162-4494-9737-c75471ba9ae3", "event_type": "", "resource_type": "user", "entries_archived": 0, "entries_deleted": 0, "elapsed": "0s"},
    {"policy_id": "a11c0180-c550-477f-ad81-a24de06604a6", "event_type": "auth.login", "resource_type": "user", "entries_archived": 0, "entries_deleted": 0, "elapsed": ""}
  ],
  "elapsed": "1.768357ms"
}
```

Send `{"cleanup_only": true}` to delete without archiving.

</div>
</div>

Export what a hold preserves. Only the API does this on this release, and it
needs a super admin token in `TOKEN`. A hold made in the console works the
same way.

1. Copy the hold's `id` from the answer that created it. To find it later,
   list the holds with `GET /api/admin/legal-holds`. Keep it in `HOLD_ID`:

   ```bash
   export HOLD_ID="<the id of the hold>"
   ```

2. Export the entries it matches:

   ```bash
   curl -X POST http://localhost:3001/api/admin/retention/compliance-export \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d "{\"legal_hold_id\": \"$HOLD_ID\", \"format\": \"csv\"}" -o hold.csv
   ```

The answer is `200`. `hold.csv` holds the matching entries with full values,
oldest first. Its first lines read:

```text
id,user_id,action,resource_type,resource_id,ip,user_agent,ts
decc8d16-4f6c-4e07-b0bc-13e630c028dc,59086821-48e8-48e8-bc9b-ed367570f029,auth.login,user,59086821-48e8-48e8-bc9b-ed367570f029,10.39.0.4,curl/8.18.0,2026-12-17T14:34:41Z
```

A hold that matches no entry yet gives a file with the header line only.

<details>
<summary>Retention and hold routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/retention-policies` | Admin | List policies. |
| `POST` | `/api/admin/retention-policies` | Super admin | Create a policy. |
| `PUT` | `/api/admin/retention-policies/{id}` | Super admin | Update a policy. |
| `DELETE` | `/api/admin/retention-policies/{id}` | Super admin | Delete a policy. |
| `GET` | `/api/admin/legal-holds` | Admin | List holds. |
| `POST` | `/api/admin/legal-holds` | Super admin | Create a hold. |
| `DELETE` | `/api/admin/legal-holds/{id}` | Super admin | Release a hold. |
| `GET` | `/api/admin/legal-holds/settings` | Super admin | Read the tenant's choice about data its holds cover. |
| `PUT` | `/api/admin/legal-holds/settings` | Super admin | Change that choice. |
| `POST` | `/api/admin/retention/enforce` | Super admin | Run enforcement now. |
| `POST` | `/api/admin/retention/compliance-export` | Super admin | Export what a hold preserves. |

</details>

## Stream the log to an outside sink

With `audit-pro` on the same license as `audit`, a tenant streams each new
entry to Splunk, Datadog or an HTTPS endpoint of its own. Entries go out in
order, about 10 to 30 seconds after they are written. Streams already set up
keep shipping after `audit-pro` lapses. See
[Audit log streaming](audit-log-streaming.md).

## Record and read from a flow

With `flow-pro`, flows can use two audit nodes:

- `audit.record` writes one entry to the tenant's log. The actor is the flow
  unless you give a user id. A test run writes nothing.
- `audit.query` reads a page of the tenant's log, newest first, with the same
  filters as `GET /api/admin/audit-log` and the same masking.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `LYEVE_AUDIT_HMAC_KEY` | Key for the hash chain, exactly 64 hex characters. | Required in production |
| `RETENTION_ENFORCE_INTERVAL` | How often retention policies are enforced. | `24h` |

If you set `LYEVE_PLUGINS` to choose which features start, include `audit` in
it.

## Routes

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/audit-log` | Admin | Search the log. |
| `POST` | `/api/admin/audit-log/export` | Admin | Export your tenant. |
| `POST` | `/api/admin/audit-log/export-all` | Super admin | Export every tenant. |
| `POST` | `/api/admin/audit-log/prune` | Super admin | Delete entries before a cutoff. |
| `GET` | `/api/admin/audit-log/verify` | Super admin | Check the hash chain. |
| `POST` | `/api/admin/audit-log/rehash` | Super admin | Re-sign the chain after a deliberate reset. |

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid filter parameters` | A list parameter is malformed, or `to` is not after `from`. |
| `400` | `format must be 'json' or 'csv'` | Export or compliance export with another format. |
| `400` | `'to' must be after 'from'` | Export range is reversed. |
| `400` | `validation failed on field "limit": failed on 'min=0'` | Export with a negative limit. |
| `400` | `s3 key must not be empty` | `export-all` to S3 without a `key`. |
| `400` | `older_than must be RFC 3339 (e.g. 2024-01-01T00:00:00Z)` | Prune cutoff is not a timestamp. |
| `400` | `older_than must not be later than now` | Prune cutoff is in the future. |
| `400` | `previous_key must be 64 hexadecimal characters` | Rehash with a malformed old key. |
| `400` | `name is required` | Legal hold without a name. |
| `400` | `legal_hold_id is required` | Compliance export without a hold. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `403` | `tenant context required for export` | Tenant export from a token with no tenant. |
| `403` | `insufficient permissions` | A tenant admin called a super admin route, such as prune or `export-all`. |
| `409` | `failed to create retention policy` | The tenant already has a policy for that event type and resource type. |
| `413` | `request body too large` | Rehash body over 1 KiB. |
| `422` | `s3 bucket is not a valid bucket name` | The bucket name holds a character other than letters, digits, dots, underscores and hyphens. |
| `422` | `archival needs a storage backend: configure one, or send archival_enabled false` | A policy archives, and the instance has no storage backend. |
| `422` | `filter_tenant_id names the tenant by its slug, such as acme, not by its UUID` | A hold names its tenant by UUID. |
| `503` | `failed to load audit log` | The database did not answer. Retry. |
| `503` | `s3: upload failed` | No AWS credentials were found, or S3 refused or did not answer the upload. |
| `503` | `s3: failed to create client` | The S3 export has no `region`, or the region is malformed. |

## Related

- [Logs](logs.md): what the instance logged while serving requests.
- [Admin tokens](../how-to/admin-tokens.md): an `audit:read` token for a
  script or a SIEM.
- [Analytics](analytics.md): daily active users, counted from this log.
- [Secure your instance](../how-to/secure-your-instance.md): the hardening
  steps, including the audit key.
