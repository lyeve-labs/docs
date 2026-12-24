---
title: "13. Flows"
description: "Build an endpoint that lists trips on the flow canvas, test the draft, publish it and call it, then store values and connections your flows use."
sidebar:
  order: 13
covers:
  console:
    - "/admin/flows"
    - "/admin/flows/[id]"
    - "/admin/flows/datasources"
    - "/admin/flows/variables"
  api:
    - "POST /api/admin/flows"
    - "POST /api/admin/flows/{id}/test"
    - "POST /api/admin/flows/{id}/publish"
    - "GET /api/v1/flows/{slug}"
    - "PUT /api/admin/flows/variables"
    - "POST /api/admin/flows/datasources"
verified:
  engine: v0.69.2
  console: v0.35.1
---

A flow is an endpoint or an automation you draw on a canvas. In this lesson you build
`latest_trips`, an endpoint that answers with the newest published trips. You test it, publish it and
call it. You need the `trip` content type from [lesson 3](model-content.md) and the trips from
[lesson 4](write-and-publish.md). The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`.

The console marks flows **Beta**.

## Create the flow

> **Included free** on every install, up to twenty flows per tenant.

<div class="paths">
<div data-path="console">

1. Open **Flows** and choose **New flow**.
2. Enter `Latest trips` in **Name**. The console fills **Slug** with `latest-trips`.
3. Change **Slug** to `latest_trips`. A slug takes lower case letters, digits, hyphens and
   underscores, starts with a letter, and becomes part of the URL.
4. Choose **Create**.

The editor opens on a draft that holds an **API request** trigger. Its **Auth** is `auth`, so a
caller needs a signed-in user or an API key. The badges beside the slug read **Draft** and
**Saved**.

</div>
<div data-path="api">

This creates the whole draft at once, with a node that lists trips and a node that answers:

```bash
curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Latest trips",
        "slug": "latest_trips",
        "definition": {
          "version": 1,
          "name": "Latest trips",
          "slug": "latest_trips",
          "trigger": { "type": "trigger.http", "config": { "method": "GET", "auth": "auth" } },
          "nodes": [
            { "id": "trips", "type": "content.query",
              "config": { "schema": "trip", "filters": { "_status": "published" },
                          "limit": 5, "sort": "-created_at" } },
            { "id": "respond", "type": "response",
              "config": { "status": 200, "body": "{{ input }}" } }
          ],
          "edges": [ { "from": "trips", "to": "respond" } ]
        }
      }'
```

The answer is `201` with the flow:

```json
{"id": "6f6104b8-...", "slug": "latest_trips", "name": "Latest trips", "status": "draft", "version": 0, "draft": {...}, ...}
```

The `id` and the draft are shortened here. Copy the `id` into `FLOW_ID`.

</div>
</div>

## Draw the nodes

This is a console task. Over the API, the definition you sent above holds the same nodes.

1. In the **Palette**, choose **Query content** under **Data**. It lands on the canvas, and a
   dashed line from the trigger shows that it starts there.
2. In the **Inspector**, pick **Trip (trip)** in **Content type**.
3. The node comes with sample settings. In the `status` row under **Filters**, change
   **Key** to `_status` and **Value** to `published`. Remove `customer` under **Populate**,
   then set **Limit** to `5`. **Sort** already reads **created_at descending**.
4. Choose **Response** under **Output**. Its **Body** is `{{ input }}`, which answers with what
   the node before it returned.
5. Drag from the dot on the right of **Query content** to the dot on the left of **Response**.
   A solid arrow now joins them.
6. Choose **Save**. The badge beside the slug reads **Saved**.

The filter in step 3 keeps drafts out. **Query content** reads as the account that publishes
the flow, and an account that can read drafts gets them too unless a filter on `_status` says
otherwise.

Join the nodes in step 5. A node with nothing joined to its input starts from the trigger,
so without the arrow **Response** answers with the request instead of the trips. **Response** also
comes with a `Cache-Control` header of `private, max-age=30`, which lets a caller keep the
answer for 30 seconds. **More actions** > **Auto layout** sets the three nodes in a row.

![Choosing Query content in the palette, picking trip, keeping only published trips with a limit of 5, adding Response, joining the two nodes and saving.](./media/flows-draw.mp4)

The editor has these parts:

| Part | What it does |
|---|---|
| **Palette** | Every node type, by category, then one section for each feature that adds nodes. A type your license does not include shows a lock |
| Canvas | The trigger on the left starts every run. Drag from a node's right dot to another node's left dot to join them |
| **Inspector** | The settings of the selected node, or of the flow and its trigger when no node is selected |
| **Test** | Opens or closes the drawer below the canvas, with its **Test**, **Runs** and **Guide** tabs |
| **Save** and **Publish** | Keep the draft, or make it the version callers get |
| **Run** | Runs the published version for real, after asking. It shows once the flow is published |
| **Delete flow** and **Disable flow** | Icon buttons left of **Test**. **Disable flow** shows once the flow is published, and stops serving that version |
| **More actions** | **Auto layout**, **Use a template**, **Import**, **Export**, **Shortcuts** and **Guide** |

When the canvas is empty, it offers **Start from the palette**, **Use a template** and
**Import YAML or JSON**. A problem in the definition shows in **Fix these before
publishing**, and choosing one jumps to its node.

## Test the draft

<div class="paths">
<div data-path="console">

1. The drawer below the canvas opens on its **Test** tab. **Trigger** holds the payload the
   run starts with, a `GET` request to `/`.
2. Keep **Allow side effects** off, so writes and outgoing calls run as dry runs.
3. Keep **Stop after node** at **Run to the end**, and choose **Run test**.

The run reads **Succeeded** and lists `trigger`, **Query content** and **Response**, each
with its time. Choose **Response** to see its input and output, the list of trips. **Tree**
and **Raw** switch how the values show.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"trigger": {}}'
```

The answer is `200` with the run. Its `status` is `succeeded` and `is_test` is `true`. Its
`output` is the list of trips, and `steps` lists the trigger and every node.

</div>
</div>

![Running the test and reading the trips in the Response step.](./media/flows-test.mp4)

## Publish it and call it

<div class="paths">
<div data-path="console">

Choose **Publish**. The badge beside the slug reads **Published v1**, and **Run** shows in the
toolbar. The flow's row under **Flows** reads **Published**, **API request** and **v1**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the flow. Its `status` is `active`, which the console shows as
**Published**, and its `version` is `1`.

</div>
</div>

Any client calls the published flow on the Content API:

```bash
curl http://localhost:3002/api/v1/flows/latest_trips \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with the published trips, newest first:

```json
[{"title": "Portugal by train", "slug": "portugal-by-train", "country": "Portugal", "_status": "published", ...}, ...]
```

Each trip is shortened here, and each reads `"_status": "published"`. Without the filter from
step 3, the list holds draft trips too. A call with no token answers `401` with
`authentication required`.

Each call is listed in the editor under **Runs** as **Live**, and each test as **Test**.
[Flows](../features/flows.md#test-publish-and-roll-back) shows how to roll back to an earlier
version.

![The Latest trips editor, published as v1, with the trigger, Query content and Response in a row and the Runs tab listing one live call and two test runs.](./images/flows-runs.png)

## Store a value every flow can read

> **Included free** on every install.

A variable is a key and a value for your tenant. A node reads it as `{{ vars.<key> }}`. Only an
admin or a super admin sees **Variables** and **Datasources**.

<div class="paths">
<div data-path="console">

1. On **Flows**, choose **Variables**, then **New variable**.
2. Enter `site_url` in **Key** and your site's address in **Value**.
3. Turn on **Secret** for a value nobody should read back, then choose **Create**.

The list shows `vars.site_url` with its value. A secret is stored encrypted, never shown again
and never written to a run record. It needs at least 8 characters, so that a run can mask it.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/flows/variables \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "site_url", "value": "https://travel.example.com", "is_secret": false}'
```

The answer is `200` with the variable:

```json
{"key": "site_url", "value": "https://travel.example.com", "is_secret": false, "updated_at": "..."}
```

With `"is_secret": true`, the answer leaves the value out. A secret value shorter than 8 bytes
answers `422` with `secret_too_short`.

</div>
</div>

## Connect an outside system

> **Requires** a license with the `flow-pro` feature.

A datasource is a saved connection that nodes refer to by name. It reaches an outside
PostgreSQL, MySQL or SQL Server database, an HTTP API, or a Google service account.

<div class="paths">
<div data-path="console">

1. On **Flows**, choose **Datasources**, then **New datasource**.
2. Enter `partner_api` in **Name** and pick **HTTP base** in **Kind**.
3. Enter the API's address in **Base URL**.
4. Under **Authentication**, pick a **Type**: **None**, **Bearer token**, **Basic** or
   **OAuth2 client credentials**. **None** is the default.
5. Choose **Create**. The new row reads **not tested** under **Connection**.
6. Choose **Test partner_api**, the plug icon on the row.

The row now reads **connected** with the time the call took, such as `171 ms`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/flows/datasources \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "partner_api", "kind": "http", "config": {"base_url": "https://example.com"}}'
```

Put your API's address in `base_url`. The answer is `201` with the datasource:

```json
{"id": "646060d7-...", "name": "partner_api", "kind": "http", "config": {"base_url": "https://example.com"}, "has_secret": false, "allow_writes": false, "allow_private": false, ...}
```

The `id` is shortened here. Copy it into `DATASOURCE_ID` and check the connection:

```bash
curl -X POST http://localhost:3001/api/admin/flows/datasources/$DATASOURCE_ID/test \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"ok": true, "latency_ms": 187, "error": ""}`. A host that cannot be reached
answers `"ok": false` with `connection failed`.

</div>
</div>

**Allow writes** lets an SQL query node commit, and **Allow private addresses** lets a host
resolve to a private range. Only a super admin can change either one.

On a free install, **Datasources** reads **Not included in your license** and says that a
flow that uses a datasource cannot be saved. **New datasource** is turned off.

![The Datasources page on a free install, with the notice and New datasource turned off.](./images/flows-datasources-free.png)

![The Datasources page on a licensed install, with partner_api tested and connected.](./images/flows-datasources-licensed.png)

## Next

[14. Experiments, analytics and recommendations](experiments-and-analytics.md) tests two
versions of a trip page. For depth, read [Flows](../features/flows.md),
[Build a custom API with flows](../how-to/build-a-custom-api-with-flows.md) and
[Flow templates](../how-to/flow-templates.md).
