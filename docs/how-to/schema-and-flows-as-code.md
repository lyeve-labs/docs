---
title: Keep the content model and flows in Git
description: "Pull the content model and the flows into your repository and review changes in pull requests. Gate them in CI and promote both on release."
sidebar:
  order: 12
covers:
  console: ["/admin/schema"]
  api: ["GET /api/admin/flows", "GET /api/admin/flows/{id}/export", "GET /api/admin/schemas/export", "POST /api/admin/auth/login", "POST /api/admin/flows/import", "POST /api/admin/flows/{id}/publish", "POST /api/admin/flows/{id}/rollback", "POST /api/admin/schemas/import"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, up to twenty flows per tenant on the free triggers and nodes. More flows, custom endpoint paths, webhooks, other protocols, outbound nodes and datasources need a license with the `flow-pro` feature. See [pricing](https://lyeve.com/pricing/).

Clicking the same change into staging and then into production is how the two
drift apart. This guide keeps the content model and the flows in your
repository instead. The content model is the set of content types and their
fields, kept as one bundle file. Each flow is a file of its own. A change
becomes a pull request, and CI shows what it would do to the database. On
release, you bring the instance up to date from the files.

Every step works with the Admin API from a terminal or a CI job. Every step
but the CI gate also works in LyEve Console.

## Before you start

- A running instance whose Admin API you can reach.
- A super admin account. Only a super admin signed in with a session can plan
  or apply a model change. An admin token or an API key is refused.
- `curl` and `jq` for the API steps.
- A flow with a custom path, a protocol other than REST, a webhook trigger, a
  node that calls out or a datasource needs `flow-pro`. Importing one without
  it answers `402`.

## 1. Sign in

<div class="paths">
<div data-path="console">

Sign in to the console as a super admin.

</div>
<div data-path="api">

Set the instance's address once, then sign in for a session token:

```bash
export ADMIN_URL=https://staging.example.com

export TOKEN=$(curl -s "$ADMIN_URL/api/admin/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "password": "<password>"}' | jq -r .token)
```

`TOKEN` now holds a session token. It lasts 15 minutes by default, so sign in
again when a call answers `401`.

If `TOKEN` reads `null`, the account signs in with a second factor, and the
answer carried a challenge instead of a token. Finish the sign-in as
[multi-factor authentication](../features/multi-factor-auth.md) shows.

On an instance with several tenants, add `-H "X-Tenant-ID: acme"` to each call
to act in that tenant.

For the export and the flow steps alone, an [admin token](admin-tokens.md)
with `schemas:read`, `flows:read` and `flows:write` works too, in the tenant it
was issued for. Publishing a flow is the exception when the flow names a
datasource, reads a secret variable or calls with `auth: variable`. That
publish needs an admin's session, and a token gets `403`.

</div>
</div>

## 2. Pull the model into the repository

<div class="paths">
<div data-path="console">

1. Open **Schema builder**.
2. Open the **Import and export** menu, the button with three dots in the
   toolbar.
3. Choose **Export as YAML**. The browser saves `lyeve-schemas.yaml`.
4. Save the file in your repository as `schemas.yaml`.

</div>
<div data-path="api">

```bash
curl -sf "$ADMIN_URL/api/admin/schemas/export" \
  -H "Authorization: Bearer $TOKEN" > schemas.yaml
```

</div>
</div>

`schemas.yaml` holds every content type of the tenant. They come in dependency
order, so a content type follows the ones it points at. Each one lists every
field the instance stores, including the `id` field and the relation key
fields the instance adds itself. Those carry `system: true`. An excerpt:

```yaml
schemas:
    - display_name: Author
      fields:
        - field_type: uid
          indexed: true
          name: id
          required: true
          system: true
          unique: true
        - field_type: text
          indexed: false
          name: name
          required: true
          unique: false
      name: author
    - display_name: Article
      fields:
        - field_type: uid
          indexed: true
          name: id
          required: true
          system: true
          unique: true
        - field_type: text
          indexed: false
          name: title
          required: true
          unique: false
        - field_type: relation
          indexed: false
          name: author
          relation_to: author
          relation_type: belongs_to
          required: false
          unique: false
        - field_type: uid
          indexed: true
          name: author_id
          required: false
          system: true
          unique: false
      name: article
      with_draft_publish: true
source: lyeve
version: 1
```

Commit the file. From now on, a model change starts as an edit to this file.
For JSON, choose **Export as JSON** or add `?format=json` to the call.
[Moving content types between projects](../reference/content-type-portability.md)
describes the format.

## 3. Change the model and read the plan

Edit `schemas.yaml`. For example, add a field, mark one required or add a
content type. Then ask the instance what importing the file would do. This is
a dry run, so nothing is written yet.

<div class="paths">
<div data-path="console">

1. In **Schema builder**, open the **Import and export** menu and choose
   **Import**. The **Import content types** panel opens.
2. Leave **Where the definitions come from** at **LyEve export (YAML or
   JSON)**.
3. Choose `schemas.yaml` under **Definition file**, or paste its text under
   **Or paste the definitions**.
4. Choose **Check**.

**What importing does** lists each content type as **Creates**, **Changes** or
**Unchanged**. A new or changed content type shows a count such as
**1 statement**. Open it to read the statements it would run, such as
`ALTER TABLE "_article" ADD COLUMN IF NOT EXISTS "summary" TEXT`.

![The Import content types panel after Check: one content type marked Unchanged, one marked Changes with its ALTER TABLE statement shown, and the Import button.](images/schema-import-plan.png)

</div>
<div data-path="api">

A call without `apply=true` is a dry run:

```bash
curl -sf -X POST "$ADMIN_URL/api/admin/schemas/import" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/yaml" \
  --data-binary @schemas.yaml > plan.json

jq -r '.plan.schemas[] | "\(.action)\t\(.name)", (.ddl[]? | "    " + .)' plan.json
```

```text
unchanged	author
update	article
    ALTER TABLE "_article" ADD COLUMN IF NOT EXISTS "summary" TEXT
```

`plan.json` holds the whole answer:

```json
{"applied":false,"plan":{"schemas":[{"name":"author","action":"unchanged"},{"name":"article","action":"update","ddl":["ALTER TABLE \"_article\" ADD COLUMN IF NOT EXISTS \"summary\" TEXT"],"dependencies":["author"]}]}}
```

</div>
</div>

Each content type in the plan has an `action`: `create`, `update` or
`unchanged`. Its `ddl` lists the statements it would run, written for your
database. A field you removed shows up as `DROP COLUMN`.

A content type that the file leaves out is never touched. A file that happens
not to list one is not an instruction to delete it.

A content type may point at one that is neither in the file nor on the
instance. The plan then lists that name under `missing`:

```json
{"applied":false,"plan":{"schemas":[{"name":"review","action":"create","dependencies":["editor"],"missing":["editor"]}]}}
```

Applying such a file answers `409` and changes nothing. The error names the
content types that hold the broken references:

```json
{"code":"conflict","error":"the import references content types that are neither in the upload nor on this engine: review","request_id":"4072436c8c64fdd153b08716849a3dc2"}
```

## 4. Gate the change in CI

Run the dry run against staging on every pull request that touches the file.
Fail the job when the plan has a missing reference or removes a column. A CI
job calls the engine API, so this step has no console path. This example is
a GitHub Actions step:

```yaml
- name: Plan the content model
  env:
    ADMIN_URL: ${{ vars.STAGING_ADMIN_URL }}
    CI_EMAIL: ${{ secrets.STAGING_ADMIN_EMAIL }}
    CI_PASSWORD: ${{ secrets.STAGING_ADMIN_PASSWORD }}
  run: |
    TOKEN=$(jq -n --arg e "$CI_EMAIL" --arg p "$CI_PASSWORD" '{email: $e, password: $p}' |
      curl -sf "$ADMIN_URL/api/admin/auth/login" -H "Content-Type: application/json" -d @- |
      jq -r .token)
    curl -sf -X POST "$ADMIN_URL/api/admin/schemas/import" \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/yaml" \
      --data-binary @schemas.yaml > plan.json
    if jq -e '[.plan.schemas[] | select((.missing // []) | length > 0)] | length > 0' plan.json >/dev/null; then
      echo "::error::the model references a content type the instance does not have"; exit 1
    fi
    if jq -e '[.plan.schemas[].ddl[]? | select(test("DROP (COLUMN|TABLE)"; "i"))] | length > 0' plan.json >/dev/null; then
      echo "::error::the model change removes a column; review it before release"; exit 1
    fi
```

The plan answers only a super admin's session, so the job signs in first. It
reads the email and password from your CI secret store. An API key or an
admin token is refused. Use an account without a second factor, because one
with it gets a challenge instead of a token.

Keep `plan.json` as a build artifact, so the reviewer reads the plan the gate
read. A field whose type changes shows up as `ALTER COLUMN ... TYPE`. Read
those in review, because a narrower type can change or lose existing values.

## 5. Apply on release

<div class="paths">
<div data-path="console">

1. Check the file in the **Import content types** panel, as in step 3.
2. Choose **Import**. The button appears once the check finds a change and no
   missing reference.

The schema builder confirms with *Imported one content type*, or the number
of content types it changed.

</div>
<div data-path="api">

```bash
curl -sf -X POST "$ADMIN_URL/api/admin/schemas/import?apply=true" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/yaml" \
  --data-binary @schemas.yaml
```

The answer is the same plan with `"applied": true`:

```json
{"applied":true,"plan":{"schemas":[{"name":"author","action":"unchanged"},{"name":"article","action":"update","ddl":["ALTER TABLE \"_article\" ADD COLUMN IF NOT EXISTS \"summary\" TEXT"],"dependencies":["author"]}]}}
```

</div>
</div>

Every statement runs except column removals. A removal waits as pending, so
its data stays until a super admin applies it. The console's top bar then
shows **1 pending migration**. See
[Apply removals](../features/schema-changes.md#apply-removals).

Two content types that point at each other import in one apply. The plan
lists them under `second_pass`. The instance creates both tables first, then
adds the relations between them.

## 6. Pull the flows

Export every flow to `flows/<slug>.yaml`. The slug is the flow's short name,
the one in its URL.

<div class="paths">
<div data-path="console">

1. Open the flow in **Flows**.
2. Open **More actions**, the button with three dots in the editor's toolbar,
   and choose **Export**.
3. Pick **YAML** in the dialog that opens, titled **Export** and the flow's
   name.
4. Choose **Download YAML**. The browser saves `<slug>.yaml`.
5. Move the file into `flows/` in your repository.

The console exports one flow at a time.

</div>
<div data-path="api">

```bash
mkdir -p flows
curl -sf "$ADMIN_URL/api/admin/flows?limit=200" \
  -H "Authorization: Bearer $TOKEN" |
  jq -r '.data[] | "\(.id) \(.slug)"' |
  while read -r id slug; do
    curl -sf "$ADMIN_URL/api/admin/flows/$id/export?format=yaml" \
      -H "Authorization: Bearer $TOKEN" > "flows/$slug.yaml"
  done
```

The list returns at most 200 flows a call, and its `total_count` says how
many there are. Past 200, add `offset=200` and so on to page through them.

</div>
</div>

Each file is the flow's current draft in the
[flow definition format](../reference/flow-definition.md), canvas positions
included. A short flow exports like this:

```yaml
version: 1
name: Orders with customer
slug: orders-with-customer
status: active
trigger:
  type: trigger.http
  config:
    auth: auth
    method: GET
settings: {}
nodes:
  - id: orders
    type: content.query
    position:
      x: 120
      "y": 200
    config:
      limit: 20
      schema: orders
  - id: respond
    type: response
    position:
      x: 420
      "y": 200
    config:
      body: '{{ input }}'
      status: 200
edges:
  - from: orders
    to: respond
```

A datasource appears by its name only, without its settings. A setting whose
name marks a credential is left out of the file when it holds a literal value.
A webhook `secret` and an `Authorization` header are two examples. A
`{{ vars.<key> }}` reference to a variable stays. Keep secrets in variables,
and the files are safe to commit.

A change to a flow is now a diff of nodes, edges and settings that a reviewer
can read.

## 7. Push a flow

Import a file as the new draft of the flow with that slug.

<div class="paths">
<div data-path="console">

1. In **Flows**, choose **Import**. The **Import a flow** panel opens.
2. Choose the file under **Definition file**.
3. Under **Mode**, pick **Replace the draft of an existing flow**.
4. Enter the flow's slug, such as `orders-with-customer`, under **Slug of the
   flow to replace**.
5. Choose **Import**.

To bring in a flow the instance does not have yet, pick **Create a new flow**
instead.

</div>
<div data-path="api">

```bash
curl -s -X POST "$ADMIN_URL/api/admin/flows/import?mode=replace&slug=orders-with-customer" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@flows/orders-with-customer.yaml"
```

The answer is `200` with the flow. These are the fields this step uses:

```json
{"id":"b57cdea5-91f3-4ed4-ac2d-5a67f3ae6b6f","slug":"orders-with-customer","status":"draft","version":0,"unresolved_datasources":[]}
```

The answer also carries the flow's name, its draft, its trigger type and who
created it when. `unresolved_datasources` lists the datasource names the file
uses that this tenant does not have. `version` is the published version, and
`0` means the flow has never been published.

A slug the instance does not have answers `404` with
`{"code":"not_found","error":"flow not found"}`. Create that flow with
`mode=create` instead, which answers `201`.

</div>
</div>

The imported file replaces only the draft. The published version keeps running
until you publish.

## 8. Publish

<div class="paths">
<div data-path="console">

Open the flow in **Flows** and choose **Publish**. The console confirms with
*Published version* and the new number.

</div>
<div data-path="api">

```bash
curl -s -X POST "$ADMIN_URL/api/admin/flows/$FLOW_ID/publish" \
  -H "Authorization: Bearer $TOKEN"
```

`FLOW_ID` is the `id` from the import answer. The answer is the flow with
`"status": "active"` and the new number in `version`.

</div>
</div>

Publishing stores the draft as the next version and makes it the one that runs.
The earlier versions stay listed under **Versions** on the flow's page, which
shows while no node is selected. To go back, choose **Roll back** beside a
version, or call `POST /api/admin/flows/{id}/rollback` with
`{"version": n}`. A rollback publishes that version's definition again as the
next version, so the history keeps every step.

## Promote on release day

From the repository that holds both, against production:

1. Run the dry run and read the plan.
2. Apply it once the plan holds only what you meant.
3. Push each flow with `mode=replace`, then publish it.

The model goes first, because a flow that reads a field the content type does
not have yet fails on its first run.

## Next

- [Promote configuration](../features/promote-configuration.md): move the
  model, every flow, the access rules and the webhooks in one bundle, with a
  license that carries `config-sync`.
- [Moving content types between projects](../reference/content-type-portability.md):
  the bundle format, and importing from other systems.
- [Schema changes](../features/schema-changes.md): preview, rename and apply
  removals.
- [Flow templates](flow-templates.md): starter flows to export and keep.
- [Admin tokens](admin-tokens.md): a credential for the export and flow steps.
