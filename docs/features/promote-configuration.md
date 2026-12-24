---
title: Promote configuration
description: "Move content types, flows, permission rules, webhooks and settings from one instance to another as one bundle. Export, compare, dry run and apply it."
sidebar:
  order: 66
capability_of: schema
covers:
  console: ["/admin/settings/config-sync"]
  api: ["DELETE /api/admin/webhooks/{id}", "GET /api/admin/webhooks", "POST /api/admin/auth/login", "POST /api/admin/config-sync/apply", "POST /api/admin/config-sync/diff", "POST /api/admin/config-sync/export", "POST /api/admin/webhooks"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `config-sync` feature. See [pricing](https://lyeve.com/pricing/).

Build on staging, then make production match it in one step. An export writes
an instance's configuration to one bundle file. A bundle is a JSON file that
holds content types, flows, permission rules, webhooks and a short list of
settings. Apply that file on another instance and it creates, updates and, if
you ask, deletes until the two match. Before anything is written you can
compare the bundle with the target and dry run the apply. Content entries,
media and users stay where they are.

:::caution[Beta]
This capability is in beta. It works as this page describes, and its fields can
still change before it is marked stable.
:::

:::tip[Best for]
- **Promoting staging to production.** Every content type, flow, rule and
  webhook you built goes across in one call, webhook secrets included.
- **A release gate in CI.** The compare route answers how many items would
  change, so a pipeline can stop when production has drifted, or apply.
- **Standing up a new instance.** Apply the bundle of an existing one to start
  from the same configuration.
- **Reviewing a change before it lands.** The plan lists each item that would
  be created, updated or deleted, with the fields an update touches.
:::

:::note[Use something else when]
- You move one content type or one flow at a time. That stays free. See
  [Keep the content model and flows in Git](../how-to/schema-and-flows-as-code.md)
  and [Moving content types between projects](../reference/content-type-portability.md).
- You move content entries. [Bulk import](bulk-import.md) loads them, and
  [data export](data-export.md) writes them out.
:::

## Before you start

- Both instances need a license that carries `config-sync`. Export, compare
  and apply each check it.
- Sign in as a `super_admin`. These routes take a signed-in session only. An
  admin token is refused with `403`, and an API key cannot call the Admin API.
  An apply writes permission rules, which is why a token may not.
- If you set `LYEVE_PLUGINS`, keep `schema` in it. Keep `flow`, `permissions`
  and `webhook` too for the sections they hold. An instance exports only the
  sections it runs, and refuses a section it has nothing to apply to.

## Try it

This exports an instance and compares the file with the same instance. It
then dry runs the apply, so no bundle is applied. Step 3 creates a webhook and
step 5 deletes it, so the instance ends as it started.

- Run it on an install whose license carries `config-sync`.
- For the console steps, sign in to LyEve Console as a super admin.
- For the API steps, put the super admin's token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.
- The API steps use `jq` to build the request bodies and to read the answers.

**1. Export the configuration with a passphrase.** The passphrase seals the
webhook secrets in the file. Choose one of at least 12 characters and keep it
in your secret store.

<div class="paths">
<div data-path="console">

1. Open **Settings > Config sync**.
2. Under **Export this engine**, enter a **Passphrase**.
3. Choose **Export**.

The page says **The bundle is ready.** and lists the sections it holds. Choose
the **Download** button under it to save the bundle as `lyeve-config-<date>.json`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/config-sync/export \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"passphrase": "a long passphrase from your secret store"}' \
  -o bundle.json
jq '{format, version, sections: (.sections | keys)}' bundle.json
```

`-o` saves the answer, which is the bundle, as `bundle.json`. The `jq` line
prints its format, version and sections:

```json
{ "format": "lyeve-config", "version": 2, "sections": ["flows", "permissions", "schemas", "settings", "webhooks"] }
```

The file also carries `source`, the instance it came from, `exported_at`,
`sealing` and `mac`, which [How secrets travel](#how-secrets-travel) explains.

</div>
</div>

**2. Compare the file with the instance.**

<div class="paths">
<div data-path="console">

1. Under **Apply a bundle**, choose the file in **Bundle file**. The page shows
   the file, where it was exported from, when, and which sections it holds.
2. Enter the same **Passphrase**.
3. Choose **Compare**.

The plan appears under **What applying does** and says **This engine already
matches the bundle.**

</div>
<div data-path="api">

Wrap the file in a compare request, send it, and print the totals:

```bash
jq -n --slurpfile b bundle.json \
  '{passphrase: "a long passphrase from your secret store", bundle: $b[0]}' > plan.json
curl -s -X POST http://localhost:3001/api/admin/config-sync/diff \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @plan.json | jq '{changes, problems}'
```

```json
{ "changes": 0, "problems": 0 }
```

The full answer also lists each section under `sections`, with every item and
its `action`, here `unchanged`.

</div>
</div>

The instance already matches its own export, so nothing changes. The plan
lists each section with how many items it creates, updates, deletes and leaves
unchanged. Each item that changes gets a row, with the fields an update
touches. A problem stops the apply, and the plan names the item.

![The Apply a bundle form with a bundle file loaded. Below it, What applying does says this engine already matches the bundle and lists each section as unchanged.](images/promote-configuration.png)

**3. Add something the bundle does not name, then compare with prune.** Prune
means the target also deletes what the bundle does not name. Create a webhook
called `extra`, then compare again with prune on. Its URL must resolve to a
public address, as on [Webhooks](webhooks.md).

<div class="paths">
<div data-path="console">

1. Open **Delivery > Webhooks** and choose **New webhook**.
2. Enter `extra` in **Name** and `https://example.com/hooks/lyeve` in **URL**.
3. Under **Events**, tick `after_create`, then choose **Create**.
4. Open **Settings > Config sync** again. Choose the **Bundle file** and enter
   the **Passphrase**, as in step 2.
5. Tick **Delete items not in the bundle** and choose **Compare**.

Under **Webhooks**, the plan shows **1 delete** and lists `outbound:extra` with
the change **Delete**.

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "extra", "url": "https://example.com/hooks/lyeve", "events": ["after_create"]}' \
  | jq '{name, enabled}'
jq '. + {prune: true}' plan.json > prune.json
curl -s -X POST http://localhost:3001/api/admin/config-sync/diff \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @prune.json \
  | jq '{changes, webhooks: [.sections.webhooks.changes[] | select(.action != "unchanged")]}'
```

The first answer is the new webhook. The second is the plan, cut down to the
webhooks that change:

```json
{ "name": "extra", "enabled": true }
{ "changes": 1, "webhooks": [{ "key": "outbound:extra", "action": "delete" }] }
```

</div>
</div>

Without prune the plan lists nothing, because an apply only creates and updates by default.

**4. Dry run the apply.** A dry run runs every check an apply runs and writes
nothing.

<div class="paths">
<div data-path="console">

Untick **Delete items not in the bundle**, which is still ticked from step 3,
and choose **Dry run**. The page shows **Dry run: what applying would do** and
**Nothing was written.**, with the plan from step 2.

</div>
<div data-path="api">

```bash
jq '. + {dry_run: true}' plan.json > dry.json
curl -s -X POST http://localhost:3001/api/admin/config-sync/apply \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @dry.json | jq '{applied, dry_run, changes: .plan.changes}'
```

```json
{ "applied": false, "dry_run": true, "changes": 0 }
```

The full answer carries the plan under `plan`. Nothing was written.

</div>
</div>

**5. Delete the webhook `extra`.**

<div class="paths">
<div data-path="console">

1. Open **Delivery > Webhooks**.
2. On the `extra` row, choose the trash icon, **Delete extra**.
3. Choose **Delete** in **Delete webhook extra?** to confirm.

The row leaves the table.

</div>
<div data-path="api">

Find the webhook's `id` in the list, then delete it:

```bash
WEBHOOK_ID=$(curl -s http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" | jq -r '.data[] | select(.name == "extra") | .id')
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE \
  http://localhost:3001/api/admin/webhooks/$WEBHOOK_ID \
  -H "Authorization: Bearer $TOKEN"
```

```text
204
```

</div>
</div>

## Apply a bundle

On the target instance, compare the bundle first, then apply it.

<div class="paths">
<div data-path="console">

1. Open **Settings > Config sync**.
2. Under **Apply a bundle**, choose the **Bundle file** and enter its **Passphrase**.
3. Tick **Delete items not in the bundle** if the target should lose what only
   it holds. See [Deleting what the bundle does not name](#deleting-what-the-bundle-does-not-name).
4. Choose **Apply**, then **Apply** again in **Apply this bundle?** to confirm.

The page says **Applied. This engine now matches the bundle.** Below it,
**Content types written** and **Sections written** name what the apply wrote.

</div>
<div data-path="api">

Send the compare request to the apply route. Use `prune.json` if the target
should lose what only it holds, or `plan.json` if not:

```bash
curl -s -X POST http://localhost:3001/api/admin/config-sync/apply \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @prune.json \
  | jq '{applied, schemas_applied, sections_applied, changes: .plan.changes}'
```

On the instance from [Try it](#try-it), nothing changes, so the answer reads:

```json
{ "applied": true, "schemas_applied": null, "sections_applied": ["flows", "permissions", "settings", "webhooks"], "changes": 0 }
```

`schemas_applied` names the content types the apply wrote, and is absent when
it wrote none. `sections_applied` names the other sections it wrote. The full
answer also carries the plan.

</div>
</div>

## What a bundle carries

| Section | What moves | Named in a plan as |
|---|---|---|
| Content types | Every content type and its fields, in the order they depend on each other. | the content type's name |
| Flows | Each flow's definition. It arrives as a draft, and the version already published on the target keeps running until you publish the new one. | the flow's slug |
| Permission rules | Each rule a role holds on a resource. | `editor on post` |
| Webhooks | Outbound webhooks with their options, and incoming webhooks. Signing secrets and header values travel sealed. | `outbound:<name>`, `incoming:<name>` |
| Settings | The settings below, when they were saved in the console. | the setting's name |

The settings a bundle carries are the ones that should be the same on every
instance of a project:

| Setting | What it sets |
|---|---|
| `CORS_ALLOW_HEADERS`, `CORS_ALLOW_METHODS`, `CORS_EXPOSE_HEADERS`, `CORS_MAX_AGE` | What a browser may send and read across origins |
| `JWT_EXPIRY_SECS` | How long a session token lives |
| `MAX_BODY_BYTES`, `MAX_JSON_BODY_BYTES` | How large a request body may be |
| `PUBLIC_RATE_LIMITS`, `PUBLIC_RATE_LIMIT_GLOBAL`, `RATE_LIMIT_RPS` | How hard the public routes are limited |

A setting the target takes from its environment or its configuration file
belongs to that deployment. The bundle cannot change it, and the plan lists it
as a problem. Leave it out of the console on one side or the other.

## What it leaves out

- Content entries, revisions and media.
- Users and the roles each one holds, API keys and admin tokens.
- Tenants, the license and the audit log.
- Every setting not in the table above, including allowed origins, URLs,
  database and cache addresses, and every credential.

## How secrets travel

You choose a passphrase of at least 12 characters when you export. It seals
every webhook signing secret and every outbound header value in the file, so
a bearer token an endpoint expects never sits in the file in clear text. The
passphrase is not stored in the file.

Give the same passphrase on the target. A wrong one is refused before any
section is read. On apply, each secret is opened and stored under the target
instance's own encryption, so the two instances never share a key.

The passphrase also keys a check over every section, stored as `mac`. A file
edited after it was exported is refused before anything is planned. The file's
`sealing` object names the method and the salt. The method is PBKDF2-SHA256
with 600,000 iterations, and AES-256-GCM.

Anyone holding both the file and the passphrase can read every webhook secret
in it. Keep the passphrase in a secret store, apart from the file, and keep
the file out of public places. Every export is recorded in the
[audit log](audit-log.md) as `config_sync.export`, and every apply as
`config_sync.apply`, or `config_sync.apply_partial` when it stopped part way.

## Over the API

All three routes take a JSON body and answer JSON.

| Method | Path | Body |
|---|---|---|
| `POST` | `/api/admin/config-sync/export` | `passphrase`, and optional `sections`, a list of section names. Answers the bundle |
| `POST` | `/api/admin/config-sync/diff` | `passphrase`, `bundle` and optional `prune`. Answers the plan and writes nothing |
| `POST` | `/api/admin/config-sync/apply` | `passphrase`, `bundle`, optional `prune` and optional `dry_run` |

The section names are `schemas`, `flows`, `permissions`, `webhooks` and
`settings`. An export request is limited to 16 KiB. A compare or apply
request, bundle included, is limited to 8 MiB.

This exports staging and dry runs the file on production:

```bash
curl -X POST https://staging.example.com/api/admin/config-sync/export \
  -H "Authorization: Bearer $SESSION" \
  -H "Content-Type: application/json" \
  -d '{"passphrase": "'"$LYEVE_CONFIG_PASSPHRASE"'"}' \
  -o staging.json

jq -n --slurpfile b staging.json --arg p "$LYEVE_CONFIG_PASSPHRASE" \
  '{passphrase: $p, bundle: $b[0], dry_run: true}' |
curl -X POST https://production.example.com/api/admin/config-sync/apply \
  -H "Authorization: Bearer $SESSION_PROD" \
  -H "Content-Type: application/json" \
  -d @-
```

`$SESSION` and `$SESSION_PROD` are the tokens `POST /api/admin/auth/login`
returns for a `super_admin` on each instance. `$LYEVE_CONFIG_PASSPHRASE` holds
the passphrase.

<details>
<summary>What a plan and an apply answer</summary>

A plan names every section in the bundle:

```json
{
  "sections": {
    "schemas": {
      "changes": [
        {"key": "articles", "action": "update"},
        {"key": "legacy", "action": "unchanged", "note": "only on this engine, and kept: config sync never drops a content type"}
      ],
      "ddl": {"articles": ["ALTER TABLE ..."]}
    },
    "flows": {
      "changes": [{"key": "notify-editors", "action": "create", "note": "arrives as a draft: publish it on this engine to run it"}],
      "problems": [{"key": "sync-crm", "message": "uses a trigger or node that needs flow-pro on this engine", "feature": "feature:flow-pro"}]
    }
  },
  "changes": 2,
  "problems": 1
}
```

`action` is `create`, `update`, `delete` or `unchanged`, and `changes` counts
everything that is not `unchanged`. An update also lists `fields`, the fields
it touches. When a license limit is the cause, a problem's `feature` names the
feature that would lift it, as `feature:<name>`.

An apply answers the plan with what it wrote:

```json
{
  "applied": true,
  "plan": {"sections": {}, "changes": 2, "problems": 0},
  "schemas_applied": ["articles"],
  "sections_applied": ["flows", "permissions", "settings", "webhooks"]
}
```

With `dry_run`, the answer carries the plan, `applied` is `false` and
`dry_run` is `true`.

</details>

## How an apply runs

1. Every section is planned first. If any section lists a problem, the apply
   answers `422` with the plan and writes nothing.
2. Content types are written next, one at a time in the order they depend on
   each other. Each one is kept as soon as it is written.
3. Every other section is written together. If one of them fails, none of
   them changes.

If step 2 or 3 fails, the answer says where it stopped and what it kept:

```json
{
  "applied": false,
  "plan": {"sections": {}, "changes": 5, "problems": 0},
  "schemas_applied": ["articles"],
  "not_applied": ["flows", "permissions", "settings", "webhooks"],
  "failed": {
    "section": "flows",
    "key": "notify-editors",
    "message": "the section could not be written, so every section in this step was rolled back"
  }
}
```

`schemas_applied` lists the content types that were written and stay.
`not_applied` lists the sections left as they were. The console shows the same
under **The apply stopped at**, with **Stopped at**, **Applied and kept** and
**Not applied**. Fix the cause and apply the same bundle again: what already
matches is left alone.

## Deleting what the bundle does not name

By default an apply only creates and updates. Prune is `prune` in the API and
**Delete items not in the bundle** in the console. With it, the target also
deletes what the bundle does not name, in the sections the bundle carries:

- flows
- permission rules
- webhooks
- the settings in the table above that were saved in the console

A section the bundle leaves out is not touched. The console's description of
the checkbox names only flows, permission rules and webhooks, but saved
settings are deleted too.

Content types are never deleted, because deleting one deletes its content and
a bundle carries none to put back. A content type only the target holds is
listed as `unchanged` with a note saying it was kept.

## Limits on the target

The target's own license decides what it can take. A bundle from an instance
with more features is planned against the target's limits. Each limit it
exceeds is a problem that names the feature:

- More flows than the free limit, or a flow with a trigger or node that needs
  it, needs `flow-pro`.
- Permission rules held by more roles than the free tier allows need `rbac-pro`.
- A payload template, a filter or a retry policy on an outbound webhook, any
  incoming webhook, and more outbound webhooks than the free limit need
  `webhook-pro`.

The target also checks each webhook URL as it would on a create, and a URL it
may not call is a problem.

## If the license lapses

Export, compare and apply all answer `402` without `config-sync`. Nothing an
apply wrote is undone, and moving one content type or one flow at a time keeps
working.

## Errors

The ones you are most likely to meet:

- `422` with `the passphrase does not open this bundle`: use the passphrase the
  bundle was exported with.
- `422` with the plan when it lists a problem. Nothing was written.
- `402` when the license does not carry `config-sync`.

<details>
<summary>Every error the three routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `a passphrase of at least 12 characters seals the bundle's secrets` | The export passphrase is too short. |
| `400` | `body must be a JSON object with a passphrase` | The export body does not parse. |
| `400` | `body must be a JSON object with a passphrase and a bundle` | The compare or apply body does not parse. |
| `400` | `no bundle in the request body` | Send the file's contents as `bundle`. |
| `400` | `unknown section: <name>` | An export named a section this instance does not have. |
| `400` | `content type definitions belong to a tenant, and the request names none` | The bundle carries content types and the request has no tenant. Send `X-Tenant-ID` with the tenant's slug. |
| `402` | `payment_required`, naming `feature:config-sync` | The license does not carry `config-sync`. |
| `403` | `This route needs a signed-in session.` | An admin token called the route. Sign in as a person. |
| `409` | The apply answer, with `failed` | A section refused a write part way. See [How an apply runs](#how-an-apply-runs). |
| `413` | `the bundle is too large` | The request passed 8 MiB. Export fewer sections with `sections` and apply them one at a time. |
| `422` | `not a configuration bundle` | The file is something else, such as a content type export. |
| `422` | `bundle version 3 is not one this engine reads (it reads 2)` | The bundle came from a newer release. Upgrade the target first. |
| `422` | `bundle version 1 carries no integrity check, so this engine refuses it. Export it again from the source engine` | The bundle came from an older release. Export it again. |
| `422` | `the bundle names no version, so its integrity cannot be checked. Export it again from the source engine` | The file has no `version`. Export it again. |
| `422` | `the passphrase does not open this bundle` | Use the passphrase the bundle was exported with. |
| `422` | `the bundle's sealing is not readable` | The file was changed or cut short. Export it again. |
| `422` | `the bundle was changed after it was exported, or its MAC is missing, so it is refused` | A section was edited after export. Export it again. |
| `422` | The apply answer, with `problems` | The plan lists at least one problem. Nothing was written. |
| `503` | The apply answer, with `failed` | The database failed part way. Apply again once it answers. |
| `503` | `failed to plan the bundle` | The target could not read its own configuration. Try again. |

The 402 body in full:

```json
{"error": "payment_required", "plugin": "schema", "feature": "feature:config-sync", "upgrade_url": ""}
```

</details>

## Related

- [Schema changes](schema-changes.md): change one content type, with a preview.
- [Keep the content model and flows in Git](../how-to/schema-and-flows-as-code.md):
  move one content type or one flow at a time, free.
- [Flows](flows.md): what a flow bundle carries, and publishing it after an
  apply.
- [Webhooks](webhooks.md): the webhooks a bundle moves.
