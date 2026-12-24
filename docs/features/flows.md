---
title: Flows
description: Build automations and custom API endpoints on a canvas. Start them over HTTP, on a schedule or from events, and test every step before you publish.
sidebar:
  order: 29
covers:
  console: ["/admin/flows"]
  api:
    - "DELETE /api/admin/flows/datasources/{id}"
    - "DELETE /api/admin/flows/templates/{id}"
    - "DELETE /api/admin/flows/variables/{key}"
    - "DELETE /api/admin/flows/{id}"
    - "GET /api/admin/flows"
    - "GET /api/admin/flows/catalog"
    - "GET /api/admin/flows/catalog/llm"
    - "GET /api/admin/flows/datasources"
    - "GET /api/admin/flows/datasources/{id}"
    - "GET /api/admin/flows/datasources/{id}/introspect"
    - "GET /api/admin/flows/event-types"
    - "GET /api/admin/flows/runs/{run_id}"
    - "GET /api/admin/flows/templates"
    - "GET /api/admin/flows/variables"
    - "GET /api/admin/flows/{id}"
    - "GET /api/admin/flows/{id}/export"
    - "GET /api/admin/flows/{id}/runs"
    - "GET /api/admin/flows/{id}/versions"
    - "GET /api/admin/flows/{id}/versions/{n}"
    - "GET /api/v1/flows/{slug}"
    - "POST /api/admin/flows"
    - "POST /api/admin/flows/datasources"
    - "POST /api/admin/flows/datasources/{id}/test"
    - "POST /api/admin/flows/import"
    - "POST /api/admin/flows/runs/{run_id}/cancel"
    - "POST /api/admin/flows/templates"
    - "POST /api/admin/flows/{id}/disable"
    - "POST /api/admin/flows/{id}/publish"
    - "POST /api/admin/flows/{id}/rollback"
    - "POST /api/admin/flows/{id}/run"
    - "POST /api/admin/flows/{id}/test"
    - "POST /api/admin/flows/{id}/validate"
    - "POST /api/v1/flows/hooks/{flow_id}"
    - "PUT /api/admin/config"
    - "PUT /api/admin/flows/datasources/{id}"
    - "PUT /api/admin/flows/variables"
    - "PUT /api/admin/flows/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, up to twenty flows per tenant on the free triggers and nodes. More flows, custom endpoint paths, webhooks, other protocols, outbound nodes and datasources need a license with the `flow-pro` feature. See [pricing](https://lyeve.com/pricing/).

A flow does a job for you when something happens. You draw it in LyEve Console as a few connected boxes: one thing starts it, the next boxes do the
work, and the last one answers the caller or finishes. There is no code
to write and no server to deploy, and you can run every step against a real
payload before anything goes live.

:::tip[Best for]
- **A custom API endpoint.** Return an order together with its customer and
  shipments in one call, shaped the way your frontend wants it.
- **Reacting to content changes.** Post to a chat channel when a product is
  published, or purge your CDN when a page changes.
- **Work on a schedule.** Append last night's paid orders to a Google Sheet,
  or rebuild a sitemap every hour.
- **Glue between systems.** Send new customers to your CRM, or enrich a record
  from an outside API when it is created.
- **Alerts.** Email the operator when another flow fails.
:::

:::note[Use something else when]
- You only need to tell another system that content changed. A
  [webhook](webhooks.md) sends a signed callback with no flow to build.
- You only need to call one URL on a timetable.
  [Scheduled jobs](scheduled-jobs.md) do that and keep a run history.
:::

## In the console

Open **Flows** in the sidebar. The list shows each flow's **Name**, **Slug**,
**Status**, **Trigger**, **Version** and **Last run**. Above it are
**Datasources**, **Variables**, **Import** and **New flow**.

Choose a flow's name to open its editor:

- The **Palette** on the left lists the node types you can add.
- The canvas in the middle shows the flow as connected boxes.
- The **Inspector** on the right shows the settings of the selected box.
- **Save** keeps your changes as the draft. **Publish** makes the draft a new
  live version.
- **Test** runs the draft once. **Run** starts the published version.

Three tabs sit below the canvas. **Test** runs the draft on a trigger input you
edit. **Runs** lists every run with its status, trigger, kind, duration and
start time. **Guide** explains the editor. With the [AI](ai.md) feature, the
console's [assistant](ai-assistant.md#on-a-flow) can also work on the open
flow, for anyone who may edit it.

![The editor for the Hello flow, published as version 1. An API request trigger is joined to a response node named greet. The Inspector shows the trigger, and Runs lists one succeeded test run.](images/flows.png)

[Build a custom API with flows](../how-to/build-a-custom-api-with-flows.md) builds
one on the canvas step by step.

## How a flow works

Every flow has the same three parts.

![One trigger starts a flow. Its nodes run one step each, a branch picks a path, and a response answers an HTTP caller. Every run is recorded step by step.](images/flow-run.svg)

| Part | What it does | Examples |
|---|---|---|
| **Trigger** | Starts the flow. A flow has exactly one. | An HTTP request, a signed webhook, a cron schedule, an event such as an entry being created, or a manual run. |
| **Nodes** | Do the work, one step each. A node receives what the steps before it produced. | Query content, join two lists, branch, loop, call an outside API, run SQL against your own database, append to a Google Sheet, send an email, call another flow. |
| **Response** | Answers the caller of an HTTP flow. | A status, headers and a JSON body. |

The steps never loop back on themselves, so every run finishes. Each run is
recorded step by step, so you can always see what a node received and what it
returned.

## Try it

This builds a small endpoint that greets whoever calls it. It uses only free
nodes, so it runs on any install.

- For the console steps, sign in to the console as an administrator.
- For the API steps, keep an admin token in the shell variable `TOKEN`.
  [Sign in](../getting-started/quickstart.md#3-sign-in) in the quickstart
  shows how to get one.

**1. Create the flow as a draft.** A draft is a flow you can edit and test.
Nothing can call it yet.

<div class="paths">
<div data-path="console">

1. Open **Flows** and choose **New flow**.
2. Enter `Hello` in **Name**. **Slug** fills in as `hello`. The slug is the
   flow's name in its URL.
3. Choose **Create**.

The editor opens on the new draft, and the badge beside the slug reads
**Draft**. The canvas already holds an **API request** trigger. It answers
`GET` calls from a signed-in user or an API key.

</div>
<div data-path="api">

Send the flow's name, slug and definition. The definition holds an HTTP
trigger and one `response` node named `greet`:

```bash
curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Hello",
        "slug": "hello",
        "definition": {
          "version": 1,
          "name": "Hello",
          "slug": "hello",
          "trigger": { "type": "trigger.http", "config": { "method": "GET", "auth": "auth" } },
          "nodes": [
            { "id": "greet", "type": "response",
              "config": { "status": 200, "body": { "message": "Hello {{ trigger.query.name ?? '\''world'\'' }}" } } }
          ],
          "edges": []
        }
      }'
```

The answer is `201` with the new flow:

```json
{
  "id": "89072419-d17c-4694-9339-f770fb46fcd9",
  "slug": "hello",
  "name": "Hello",
  "status": "draft",
  "version": 0,
  "actions": ["read", "update", "delete", "activate"]
}
```

It also carries the `draft` definition, the creator and the times. `version`
is `0` because nothing is published yet. Keep the `id` in a shell variable,
with the id from your own answer in place of this one:

```bash
FLOW_ID=89072419-d17c-4694-9339-f770fb46fcd9
```

</div>
</div>

**2. Test the draft with an input of your own.** A test runs the draft once and
shows what every step did. Nothing is published yet.

<div class="paths">
<div data-path="console">

1. In the **Palette**, under **Output**, choose **Response**. The node appears
   on the canvas, already joined to the trigger, and the **Inspector** shows
   its settings.
2. In the **Inspector**, replace the text in **Body** with
   `{"message": "Hello {{ trigger.query.name ?? 'world' }}"}`. The part in
   double braces reads the `name` query parameter, or `world` when there is
   none.
3. Choose **Save**. The badge beside **Draft** reads **Saved**.
4. On the **Test** tab below the canvas, find `"query": {}` in **Trigger** and
   change it to `"query": {"name": "Ada"}`. **Trigger** is the input the test
   sends, as if a caller had requested `?name=Ada`.
5. Choose **Run test**.

The run reads **Succeeded**, and it lists one row per step. Choose the
**Response** row. Its **OUTPUT** shows `message: "Hello Ada"`.

![A flow named Hello gets a Response node, a test run with the name Ada succeeds, and the Response step answers Hello Ada.](./media/flows-hello.mp4)

</div>
<div data-path="api">

Send the input under `trigger`. Here it is a query parameter `name`:

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"trigger": {"query": {"name": "Ada"}}}'
```

The answer is the test run:

```json
{
  "id": "c8161caa-0276-448c-a0f9-644ed8ae18c8",
  "flow_id": "89072419-d17c-4694-9339-f770fb46fcd9",
  "status": "succeeded",
  "is_test": true,
  "output": {"message": "Hello Ada"},
  "duration_ms": 2
}
```

`output` is what the flow answers. The run also carries `steps`, one entry for
the trigger and one for each node, each with its input, output, status and
timing.

</div>
</div>

**3. Publish it.** Publishing stores the draft as version 1 and starts the
trigger, so callers can reach the flow.

<div class="paths">
<div data-path="console">

Choose **Publish**. The badge beside the slug changes from **Draft** to
**Published v1**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the flow, now with `"status": "active"` and `"version": 1`.

</div>
</div>

**4. Call your new endpoint on the Content API.** This step is an HTTP call on
both paths. If you followed the console path, get a token for your console
account as [Sign in](../getting-started/quickstart.md#3-sign-in) shows, and
keep it in `TOKEN`. The URL ends in the flow's slug:

```bash
curl "http://localhost:3002/api/v1/flows/hello?name=Ada" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Hello Ada"}
```

## Four ways to build one

| Start from | Best when | Guide |
|---|---|---|
| A template | One of the 24 starter flows is close to what you need. | [Flow templates](../how-to/flow-templates.md) |
| The canvas | You want to see the steps as you build them. | [Build a custom API with flows](../how-to/build-a-custom-api-with-flows.md) |
| The assistant | You would rather describe the flow in plain words, then put the draft on the canvas and edit it. Needs the [AI](ai.md) feature. | [Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md) |
| A file in your repository | Flows should be reviewed and promoted like code. | [Schema and flows as code](../how-to/schema-and-flows-as-code.md) |

Every option produces the same definition. The
[flow definition format](../reference/flow-definition.md) lists every trigger,
node and setting.

## Test, publish and roll back

A flow has one draft and any number of published versions. Saving changes the
draft only, so you can edit freely while the published version keeps serving.
Publishing checks the draft, stores it as a new version and starts the
trigger. A draft with no nodes cannot be published: the API answers `422` with
`add at least one node before publishing`. Every version is kept. Rolling back
publishes an earlier version again as a new version, and puts its definition
in the draft.

A test run executes the draft against a payload you give it and returns every
step with its input, output, timing and error.

- Steps that change something only report what they would do. That covers
  content, cache and database writes, sheet appends, events, chat messages and
  email.
- An `http.request` step still sends `GET` and `HEAD` calls. Every other method,
  and every `api.call` and `flow.call`, only reports what it would send.
- Add `"live": true` to the test to run every step for real.
- Add `"until_node": "<id>"` to stop after one node while you work on the
  steps before it.

On the editor's **Test** tab, the **Allow side effects** switch and the **Stop
after node** list do the same.

A flow's status tells you whether it runs:

| Status | Meaning |
|---|---|
| `draft` | Never published. Nothing starts it. |
| `active` | Published. The trigger starts it. |
| `disabled` | You stopped it. Its versions are kept. |
| `blocked` | A node type it uses is not available, because the feature that adds it is not running. It runs again on its own when the type returns. |

### Disable, roll back and read a run

Disabling and rolling back need `activate` on the flow. Reading a run needs
`read`.

<div class="paths">
<div data-path="console">

1. Open the flow. With no box selected, the **Inspector** lists **Versions**.
   The live one reads **live**, and each other one has **Roll back**.
2. To serve an earlier version, choose **Roll back** on its row. It runs at
   once and asks nothing. The badge then reads **Published** with a new
   version number, such as **Published v3** after rolling back to v1 from v2.
3. To stop the flow, choose **Disable flow**, the circle with a line through
   it in the toolbar. It asks nothing either. The badge reads **Disabled**,
   and **Run** leaves the toolbar. To start the flow again, choose
   **Publish** or **Roll back**.
4. To read a run, open the **Runs** tab below the canvas. Each row shows the
   run's **Status**, **Trigger**, **Kind** (**Live** or **Test**),
   **Duration** and **Started** time.
5. Choose **Open run** on a row, the play button. The run opens on the
   **Test** tab with one row per step. Choose a step to see its **INPUT**
   and **OUTPUT**, or its error.

</div>
<div data-path="api">

Roll back to version 1:

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/rollback \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version": 1}'
```

The answer is the flow, with `"status": "active"` and a new `version`. Stop
the flow:

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/disable \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the flow, with `"status": "disabled"`. Publishing again starts
it as a new version. List the runs, newest first, and read one with its steps:

```bash
curl "http://localhost:3001/api/admin/flows/$FLOW_ID/runs?limit=5" \
  -H "Authorization: Bearer $TOKEN"

curl http://localhost:3001/api/admin/flows/runs/$RUN_ID \
  -H "Authorization: Bearer $TOKEN"
```

Each run carries `status`, `trigger_type`, `is_test`, `version`, `input`,
`output`, `error` and its times. The single run also carries `steps`.

</div>
</div>

## Run a flow on a schedule

A **Schedule** trigger starts the flow at set times. You write the times as a
cron expression of five fields: minute, hour, day of month, month and day of
week. A sixth field for seconds may lead them. `@hourly`, `@daily`, `@weekly`
and `@every 15m` work too. The times are read in the time zone you name, or in
UTC when you name none.

This flow writes a line to its run record at 07:00 on weekdays, Amsterdam
time. It uses free nodes only.

<div class="paths">
<div data-path="console">

1. Open **Flows**, choose **New flow**, enter `Morning digest` in **Name** and
   choose **Create**. **Slug** fills in as `morning-digest`.
2. In the **Inspector**, open **Trigger type** and choose **Schedule**.
   **Schedule** starts as `0 2 * * *` and **Timezone** as `UTC`.
3. Enter `0 7 * * 1-5` in **Schedule** and `Europe/Amsterdam` in
   **Timezone**. Below the fields, the Inspector now reads **Runs at 07:00,
   Monday to Friday.** It also names the next run, such as **Next run: Tue,
   Dec 22, 2026, 07:00 GMT+1**.
4. In the **Palette**, under **Output**, choose **Log**. The node appears on
   the canvas, joined to the trigger.
5. In **Message**, enter `Morning digest ran for {{ trigger.scheduled_at }}`.
   Under **Fields**, choose **Remove customer** to drop the example field.
6. Choose **Save**, then **Publish**. The badge reads **Published v1**.

![A flow named Morning digest is set to run at 07:00 on weekdays in Amsterdam, a Log node is added, and it is saved and published.](./media/flows-schedule.mp4)

</div>
<div data-path="api">

Create the flow with a `trigger.cron` trigger and one `log` node:

```bash
curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Morning digest",
        "slug": "morning-digest",
        "definition": {
          "version": 1,
          "name": "Morning digest",
          "slug": "morning-digest",
          "trigger": { "type": "trigger.cron",
                       "config": { "schedule": "0 7 * * 1-5", "timezone": "Europe/Amsterdam" } },
          "nodes": [
            { "id": "log", "type": "log",
              "config": { "message": "Morning digest ran for {{ trigger.scheduled_at }}" } }
          ],
          "edges": []
        }
      }'
```

The answer is `201` with the flow and its `id`. Keep the id in `FLOW_ID` and
publish it:

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/publish \
  -H "Authorization: Bearer $TOKEN"
```

The answer is the flow, with `"status": "active"`, `"version": 1` and
`"trigger_type": "trigger.cron"`.

</div>
</div>

![The editor for Morning digest. The Inspector shows Trigger type Schedule, the expression 0 7 * * 1-5, the time zone Europe/Amsterdam, and the line Runs at 07:00, Monday to Friday, with the next run.](images/features-flows-schedule-trigger.png)

**Read the run.** At each time the schedule names, the flow runs once. Open
the **Runs** tab below the canvas. A scheduled run reads **Schedule** under
**Trigger** and **Live** under **Kind**. Choose **Open run** on its row. The
trigger step's **INPUT** holds `scheduled_at`, the time the run was due, such
as `"2026-12-21T07:33:00Z"`. The run itself starts a few seconds later. Over
the API, the run from `GET /api/admin/flows/$FLOW_ID/runs` reads like this,
shortened:

```json
{
  "status": "succeeded",
  "trigger_type": "trigger.cron",
  "is_test": false,
  "input": { "type": "cron", "scheduled_at": "2026-12-21T07:33:00Z" },
  "duration_ms": 2
}
```

:::tip[See a run without waiting]
Set **Schedule** to `* * * * *` and publish. The flow runs at the start of the
next minute. Read the run, then roll back to the version before it, as
[disable, roll back and read a run](#disable-roll-back-and-read-a-run) shows.
:::

A flow has one run in flight at a time. A time that comes while the last run
is still going is skipped. **Test** on the editor runs the draft at once,
on a sample `scheduled_at` in **Trigger** on the **Test** tab.

## Run a flow when an entry changes

An **Event** trigger whose **Kind** is **Content** starts the flow after an
entry of a content type is created, updated or deleted. The flow runs after
the change is saved, so it never holds up the person who saved it.

This flow logs the title of each new store notice. It needs a content type
`store_notice` with a `title` and a `message` field, both text. Create it in
the [schema builder](../console/schema-builder.md) first, or use a content type of your
own.

<div class="paths">
<div data-path="console">

1. Open **Flows**, choose **New flow**, enter `Store notice log` in **Name**
   and choose **Create**.
2. In the **Inspector**, open **Trigger type** and choose **Event**.
3. **Kind** offers **Content** and **System**. Leave it on **Content**.
4. In **Content type**, choose **Store notice (store_notice)**. The list holds
   every content type of the tenant. **Custom value or expression** takes `*`,
   which means every content type.
5. In **Event**, keep **after_create**. The other two are **after_update** and
   **after_delete**.
6. In the **Palette**, under **Output**, choose **Log**. In **Message**, enter
   `New store notice: {{ trigger.data.title }}`. Under **Fields**, choose
   **Remove customer**.
7. Choose **Save**, then **Publish**. The badge reads **Published v1**.

</div>
<div data-path="api">

Create the flow with a `trigger.event` trigger. `kind`, `schema` and `event`
are the console's **Kind**, **Content type** and **Event**:

```bash
curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Store notice log",
        "slug": "store-notice-log",
        "definition": {
          "version": 1,
          "name": "Store notice log",
          "slug": "store-notice-log",
          "trigger": { "type": "trigger.event",
                       "config": { "kind": "content", "schema": "store_notice", "event": "after_create" } },
          "nodes": [
            { "id": "log", "type": "log",
              "config": { "message": "New store notice: {{ trigger.data.title }}" } }
          ],
          "edges": []
        }
      }'
```

Keep the `id` from the answer in `FLOW_ID`, and publish the flow as in the
schedule example above.

</div>
</div>

![The editor for Store notice log. The Inspector shows Trigger type Event, Kind set to Content, the content type Store notice and the event after_create.](images/features-flows-event-trigger.png)

**Save an entry and read the run.** Open **Content** > **Store notice**,
choose **New entry**, enter `Holiday opening hours` in **Title** and
`Open 10:00 to 16:00 on December 24.` in **Message**, and choose **Create**.
The entry is saved as a draft. Back in the flow, the **Runs** tab lists a new
run that reads **Event** under **Trigger**. Open it. The trigger step's
**INPUT** holds the change, and the **Log** step's **OUTPUT** holds the line it
wrote. Both are shortened here:

```json
{
  "kind": "content",
  "schema": "store_notice",
  "event": "after_create",
  "record_id": "4ce7ec5c-8e3a-4d7a-8de4-6120e23e0f22",
  "data": { "title": "Holiday opening hours", "message": "Open 10:00 to 16:00 on December 24.", "_status": "draft" },
  "old_data": {}
}
```

```json
{ "logs": [ { "level": "info", "message": "New store notice: Holiday opening hours" } ] }
```

An entry made over the API starts the flow the same way. `old_data` holds the
entry before the change on `after_update` and `after_delete`.

- The flow reads the entry as the account that published it. That account's
  field rules apply to `data`, and a draft reaches the flow only when that
  account may read drafts. When it may not read the content type at all, the
  run fails and says why.
- A change that a flow makes never starts another flow's event trigger, so
  flows cannot set each other off. Use `flow.call` to chain flows.
- A `filter` expression on the trigger, such as
  `trigger.data.title != 'Test'`, decides before each run. When it is false, no
  run starts and nothing is recorded. The console shows **Filter** for system
  events. For content events, set it in the definition.

## Call a flow over HTTP

An HTTP-triggered flow answers on one or more URLs, depending on the trigger's
`auth` setting:

| URL | Who can call it | Answers when `auth` is |
|---|---|---|
| `/api/v1/flows/{slug}` | A signed-in user or an API key. The tenant comes from the caller. | `auth` or `public` |
| `/api/v1/flows/p/{flow_id}` | Anyone. The tenant comes from the flow. | `public` |
| `/api/admin/flows/{id}/invoke` | A signed-in admin with `activate` on the flow. | `admin`, `auth` or `public` |

A flow with a `trigger.webhook` trigger answers only on
`POST /api/v1/flows/hooks/{flow_id}`, for a sender that signs the body. It
needs `flow-pro`.

An API key needs a scope on `flows` for the method it calls: `flows:read` for
`GET`, and `flows:create` or `flows:write` for `POST`. A scope such as
`flows.hello:read` reaches the one flow with that slug. A flow that is not
published, is disabled or has a different trigger answers `404`, so a caller
learns nothing about what exists. The public and webhook URLs also allow at
most 10 requests per second per client address, with a burst of 20.

<details>
<summary>Status codes a caller can get</summary>

| Status | When |
|---|---|
| `401` | A webhook signature is missing or wrong. The signature is the hex HMAC-SHA256 of the raw body, sent as `X-Flow-Signature`. A sender that also sends `X-Flow-Timestamp` signs the timestamp, a period and the body, and must be within five minutes of the server's clock. |
| `402` | The flow uses a paid element and the license no longer grants `flow-pro`. |
| `404` | The flow is not published, is disabled, or has another trigger type. |
| `405` | The trigger does not accept this method. The `Allow` header lists the one it does. |
| `413` | The body is larger than the trigger's `body_limit`, which is at most 1 MiB. |
| `429` | The trigger's own rate limit refused the call. `Retry-After` says when to try again. |
| `503` | The flow is blocked. |

</details>

### Limit and cache an endpoint

An HTTP trigger can set its own rate limit and response cache, which is how
you put a flow in front of real traffic.

- **Rate limit.** Counts per tenant, flow, URL or protocol the call arrived
  on, signed-in user and key, where the key defaults to the client address.
  Every answer carries the headers [Rate limiting](rate-limiting.md) describes,
  from whichever of the trigger's limit and the install's limits is nearest to
  refusing the call.
- **Cache.** Stores a successful answer for its TTL, per version, URL or
  protocol, user and key, where the key defaults to the full request URI.
  Answers carry `X-Flow-Cache: hit` or `miss`. Publishing clears it.

Both are kept per replica, or shared across replicas when the instance has
Redis at `REDIS_URL`. The
[custom API guide](../how-to/build-a-custom-api-with-flows.md) adds both to a
real endpoint.

### Your own endpoint path

With `flow-pro`, a public REST trigger or a webhook can answer on a path you
choose:

```json
{ "type": "trigger.http", "config": { "method": "POST", "auth": "public", "path": "/api/v1/orders/sync" } }
```

The path starts with `/api/`, is unique on the instance, has no parameters and
no trailing slash, and is not under `/api/admin`. A path that a built-in route
already serves, such as `/api/v1/content/...`, is refused. A built-in route
always wins, even one added after you published the flow.

### Other protocols

`protocols` on the trigger names how the flow may be started. The default is
`["rest"]`. Every protocol except REST needs `flow-pro` and that protocol's own
feature.

| Value | How to start the flow |
|---|---|
| `rest` | The URLs above, and your own path. |
| `graphql` | The `runFlow(slug, input)` mutation. See the [GraphQL API](graphql-api.md). |
| `grpc` | `lyeve.core.v1.FlowService/Run`. See the [gRPC API](grpc-api.md). |
| `realtime` | A `flow.run` message on a socket at `/api/v1/ws/connect`. See [realtime](realtime.md). |

Flows with `auth: public` or `auth: auth` answer on every protocol they list.
Flows with `auth: admin` answer on none of them. The trigger payload's
`protocol` field says which one started the run.

## Take a signed webhook into a flow

A **Webhook** trigger starts the flow when another system posts to the flow's
hook URL. The sender signs each body with a secret you share, so a request
that anyone else sends is refused before the flow runs. It needs `flow-pro`.

This flow takes a stock update and answers with the SKU it received.

1. Keep the shared secret in a secret variable. Make a long random value, for
   example with `openssl rand -hex 32`. Open **Flows** > **Variables**, choose
   **New variable**, enter `stock_hook_secret` in **Key** and the value in
   **Value**, turn on **Secret** and choose **Create**. Give the sender the
   same value.
2. Open **Flows**, choose **New flow**, enter `Stock sync` in **Name** and
   choose **Create**.
3. In the **Inspector**, open **Trigger type** and choose **Webhook**. In
   **Secret**, replace the example with `{{ vars.stock_hook_secret }}`. The
   flow reads the secret from the variable, so an export never carries it.
4. Turn on **Require timestamp**. A request must then carry the time it was
   signed, and one older than five minutes is refused, so a captured request
   cannot be sent again.
5. In the **Palette**, under **Output**, choose **Response**. In **Body**,
   enter `{"received": "{{ trigger.body.sku }}"}`. Under **Headers**, choose
   **Remove Cache-Control**.
6. Choose **Save**, then **Publish**.
7. Select the trigger on the canvas. Under **Endpoints**, **Webhook URL** shows
   the address, which ends in `/api/v1/flows/hooks/` and the flow's id. Copy
   it with the button beside it.

Over the API, the trigger is
`{"type": "trigger.webhook", "config": {"secret": "{{ vars.stock_hook_secret }}", "require_timestamp": true}}`,
and the hook URL is `/api/v1/flows/hooks/$FLOW_ID`.

**Send a signed request.** The signature is the hex HMAC-SHA256 of the
timestamp, a period and the raw body, under the shared secret. It goes in
`X-Flow-Signature`, and the timestamp, in Unix seconds, goes in
`X-Flow-Timestamp`:

```bash
SECRET='<the value of stock_hook_secret>'
HOOK_URL='http://localhost:3002/api/v1/flows/hooks/<flow id>'
BODY='{"sku":"TSHIRT-RED-M","stock":12}'
TS=$(date +%s)
SIG=$(printf '%s.%s' "$TS" "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | sed 's/^.* //')

curl -X POST "$HOOK_URL" \
  -H "Content-Type: application/json" \
  -H "X-Flow-Timestamp: $TS" \
  -H "X-Flow-Signature: sha256=$SIG" \
  -d "$BODY"
```

The flow answers:

```json
{"received":"TSHIRT-RED-M"}
```

The **Runs** tab lists the run with **Webhook** under **Trigger**. Its trigger
input holds the request's `headers` and `body`. The signature and any other
header that carries a credential are left out.

A request with a missing or wrong signature, with no timestamp, or with a
timestamp more than five minutes old answers `401`, and no run is recorded:

```json
{"code":"unauthorized","error":"invalid signature"}
```

While the flow is disabled, the hook URL answers `404`.

A sender that cannot sign a timestamp signs the raw body alone and sends no
`X-Flow-Timestamp`. That works only while **Require timestamp** is off.

## Free and flow-pro

| | Free | With `flow-pro` |
|---|---|---|
| Flows per tenant | 20, counting every status | Unlimited |
| Triggers | Event, cron, manual, and HTTP over REST at the standard URLs | Also webhooks and your own HTTP paths |
| Nodes | Control, data, content and cache nodes, `event.publish`, `flow.call`, `log`, `note`, `response`, and the nodes of free features except the ones listed opposite | Also `http.request`, `api.call`, `db.query`, `sheets.read`, `sheets.append`, `email.send`, `email.send_template`, `email.render`, `chat.notify`, `webhook.deliver`, and the nodes of licensed features |
| Datasources | None | HTTP APIs, Google Sheets, PostgreSQL, MySQL and SQL Server |
| Protocols | REST | Also GraphQL, gRPC and realtime, where those features are licensed |

The license is read on every request, so a new license applies without a
restart. If a license lapses, a stored flow that uses a paid element stops
running until the license returns.

The flow editor marks paid nodes for you. Over the API, a create, save,
validate, test, publish or import that uses a paid element answers `402` and
names each one, so you can find it on the canvas.

<details>
<summary>What the 402 answer looks like</summary>

```json
{
  "error": "payment_required",
  "plugin": "flow",
  "feature": "feature:flow-pro",
  "upgrade_url": "",
  "ok": false,
  "errors": [
    { "node_id": "fetch", "path": "/type", "message": "http.request needs the flow-pro capability" }
  ]
}
```

A refusal that no node causes, such as a datasource route, carries the first
four fields alone. The 21st flow is refused with the body every ceiling
answers with. `current` is the number of flows the tenant holds, and
`upgrade_url` is the pricing page that sells `flow-pro`:

```json
{
  "error": "cap_exceeded",
  "cap": "flow.flows",
  "limit": 20,
  "current": 20,
  "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-flow-pro&utm_campaign=flow.flows&utm_medium=product&utm_source=admin"
}
```

The same address is in the `X-Upgrade-URL` header.

`GET /api/admin/flows/catalog` marks every node and trigger with `tier`
(`free` or `pro`) and `enabled`, and says whether this instance has
`flow_pro`.

</details>

## Who may do what

Flows use the same permission rules as content, set on the **Permissions**
page. A rule names either `flows`, which covers every flow in the tenant, or
`flow:<slug>`, which covers one.

| Action | Lets a role |
|---|---|
| `read` | See flows, versions, runs and exports. Read on any one flow also opens the catalog, the event types and the templates. |
| `create` | Create, import with `mode=create`, and save a template. These need the rule on `flows`. |
| `update` | Save, validate, and import with `mode=replace`. |
| `delete` | Delete a flow, or a saved template with the rule on `flows`. |
| `activate` | Publish, disable, roll back, run, test, invoke and cancel a run. |

- A rule for one flow wins over the rule for `flows`. A rule for one flow that
  grants nothing hides that flow. The list shows only the flows the caller
  may read.
- A super admin can always do everything. An admin can until a rule names
  `admin` for the resource. Every other role needs a rule.
- The wildcard `*` covers content types, not flows.
- A refusal answers `403` and names the action and the resource.

Content nodes read and write as the account that published the flow. A test
runs as the account that starts it. That account's access rules apply to every
content type the flow touches.

The first administrator, the one setup creates, belongs to no tenant. A flow it
publishes or tests acts as that super admin in the tenant the flow runs in, for
as long as the account is an active super admin. Any other publisher that is
not an active account in the run's tenant stops the flow at its first content
node. The step's error includes
`the flow's publisher is not an active account in this tenant, so publish the flow again as one`.
No access rule limits a super admin, so to hold a flow to the rules, publish it as an admin of
the tenant who may read the content types involved. [Build a custom API with flows](../how-to/build-a-custom-api-with-flows.md#3-create-the-account-that-publishes-the-flow)
sets one up.

Datasources and variables can hold credentials, so only the `admin` and
`super_admin` roles can manage them. See
[access rules](access-rules.md) for how rules combine.

## Connect outside systems

With `flow-pro`, a **datasource** is a saved connection that nodes refer to by
name, so a credential lives in one place:

- An outside PostgreSQL, MySQL or SQL Server database.
- An HTTP API with a base URL, headers, and bearer, basic or OAuth2 client
  credentials auth.
- A Google service account for Sheets.

Secrets are stored encrypted and never returned. A datasource read lists
`secret_headers`, the names of its secret headers without their values. An
update keeps every secret part it leaves out: `"secret": {}` keeps them all
and `"secret": null` clears them. When the stored secret can no longer be
decrypted, an update answers `409` with
`the stored secret cannot be read and must be entered again` unless it clears
the secret or sends a complete new one. A datasource can never point
at the instance's own database, and private network addresses are refused
unless the datasource sets `allow_private`. Only a super admin can set
`allow_private`, or `allow_writes`, which lets a `db.query` node commit.
**Test** checks the connection, and for a database, the console lists its
tables and columns.

A **variable** is a key and value for the tenant, read in a node as
`{{ vars.<key> }}`. Mark it secret to make it write-only. Before a run is
stored, any text equal to a secret, and a secret of eight characters or more
inside longer text, is replaced by `***`.

Variables are free. To set one:

<div class="paths">
<div data-path="console">

1. Open **Flows** and choose **Variables**.
2. Choose **New variable**.
3. Enter the **Key**, such as `site_url`, and the **Value**.
4. To make the value write-only, turn on **Secret**.
5. Choose **Create**.

The list shows the variable as `vars.site_url`. A secret shows `********` in
place of its value.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/flows/variables \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "site_url", "value": "https://example.com", "is_secret": false}'
```

The answer is the variable:

```json
{"key":"site_url","value":"https://example.com","is_secret":false,"updated_at":"2026-12-17T15:59:35.734274Z"}
```

`GET /api/admin/flows/variables` lists them, and a secret shows no value.

</div>
</div>

## Move flows between tenants and instances

Every flow exports as JSON or YAML and imports into any tenant. An export keeps
the canvas layout and notes, and never carries a secret. Datasources travel by
name, and the import lists the names the target tenant does not have in
`unresolved_datasources`.

<div class="paths">
<div data-path="console">

1. Open the flow, choose **More actions** (the `...` button left of the flow's
   name) and then **Export**.
2. Choose **JSON** or **YAML**, then **Download JSON** or **Download YAML**.
   The file holds the saved draft, secrets stripped.
3. To bring a file in, open **Flows** and choose **Import**. Upload it under
   **Definition file**, or paste it under **Or paste the definition**.
4. Under **Mode**, choose **Create a new flow** or **Replace the draft of an
   existing flow**.
5. For a new flow, enter a **Slug**, or leave it empty to use the slug in the
   file. To replace a draft, enter the **Slug of the flow to replace**.
6. Choose **Import**.

When another flow already uses the slug, the dialog says so under **Slug**.
Enter another slug, or choose **Replace that flow's draft** to import over it.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/flows/$FLOW_ID/export?format=yaml" \
  -H "Authorization: Bearer $TOKEN" -o hello.yaml

curl -X POST "http://localhost:3001/api/admin/flows/import?mode=replace&slug=hello" \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@hello.yaml"
```

`?mode=create`, the default, makes a new draft flow and answers `201`, or
`409` when the slug is taken. `?mode=replace` replaces the draft of the flow
with that slug and answers `200`, or `404` when there is none. `&slug=` picks
the slug.

</div>
</div>

An imported flow runs only after you publish it. To keep flows in your repository and promote them from
staging to production, see [schema and flows as code](../how-to/schema-and-flows-as-code.md).
To move every flow together with the content types, access rules and webhooks in one bundle,
a license with `config-sync` adds [Promote configuration](promote-configuration.md).

**Renaming.** Saving a flow with a new `slug` moves `/api/v1/flows/{slug}` and
its name on GraphQL, gRPC and realtime at once, and the old slug stops
answering. The public, webhook and custom URLs do not change. A slug matches
`[a-z][a-z0-9_-]{0,39}`, and a taken one answers `409`. Permission rules that
name the flow move to the new slug with it, so a rename needs only `update` on
the flow.

## Get told when a flow fails

When a live run fails, the instance publishes a `flow.run_failed` event.
Another flow can start on it with an **Event** trigger whose **Kind** is
**System**. The `notify-on-failure` [template](../how-to/flow-templates.md)
is such a flow: it emails the operator the flow, the node that stopped it and
the error. It needs `flow-pro` and an email sender, which
[email](email.md) sets up.

The event's `schema` is the failed flow's slug, so a subscriber can watch one
flow or all of them. A run started by `flow.run_failed` never fires it again,
so a failing alert flow cannot loop, and test runs and canceled runs fire
nothing.

**Set up the alert.** These steps use the console. The template's definition
can also be saved over the API, as [flow templates](../how-to/flow-templates.md)
shows.

1. Open **Flows** > **Variables**, choose **New variable**, enter `ops_email`
   in **Key** and your address in **Value**, and choose **Create**.
2. Open **Flows**, choose **New flow**, enter `Flow failure email` in **Name**
   and choose **Create**.
3. On the empty canvas, choose **Use a template**. On the **Notify on
   failure** card, choose **Use**. The card says it needs a variable named
   `ops_email`. The canvas now holds a note and two nodes, **Compose the
   message** and **Email the operator**. Nothing is saved yet.
4. Select the trigger. **Trigger type** reads **Event**, **Kind** reads
   **System** and **Name** reads `flow.run_failed`. To watch one flow only,
   choose its slug in **Scope (content type or publisher key)**. **Filter**
   takes an expression that must be true for the run to start, such as
   `trigger.data.trigger_type == 'trigger.cron'`.
5. Choose **Save**, then **Publish**.

**Make a flow fail and read the alert.**

1. Create a flow named `Price check`. Set **Trigger type** to **Manual**.
2. In the **Palette**, under **Control**, choose **Fail**. In **Message**,
   enter `The price list is empty`.
3. Choose **Save**, then **Publish**, then **Run**. The console asks **Run the
   published flow?** Choose **Run**.

The run of **Price check** reads **Failed**, with **Run failed at Fail
(control_fail).** A moment later, **Flow failure email** lists a run on its
**Runs** tab with **Event** under **Trigger**. Open it:

- The trigger step's **INPUT** holds `"name": "flow.run_failed"`,
  `"schema": "price-check"`, and under `data` the failed flow's name, slug,
  version, run id, node and error.
- **Compose the message** holds the email, such as the subject
  `Flow Price check failed at control_fail` and a text that names the node,
  the error `The price list is empty`, the run id and the times.
- **Email the operator** sends it to `ops_email`. On an instance with no email
  sender, this step fails with `send email: email: no mail transport
  configured`, and the alert's own failure starts no other alert.

<details>
<summary>Fields of the flow.run_failed event</summary>

| Field | Value |
|---|---|
| `flow_id`, `flow_slug`, `flow_name`, `version` | The flow and version that ran. |
| `run_id` | The run. `GET /api/admin/flows/runs/{run_id}` returns it with its steps. |
| `parent_run_id` | The run whose `flow.call` started this one, or empty. |
| `trigger_type` | `trigger.manual`, `trigger.cron`, `trigger.http`, `trigger.webhook` or `trigger.event`. |
| `node_id`, `node_type` | The node the run stopped on. |
| `error` | The error message. |
| `started_at`, `finished_at` | RFC 3339 times. |

`GET /api/admin/flows/event-types` lists every event this instance can deliver
to a trigger.

</details>

## Nodes from other features

Other features add nodes of their own, named `<feature>.<verb>`, such as
`ai.classify` or `review.transition`. Each feature's page documents its nodes,
and the editor's palette lists every node this instance can run. A node from a
free feature is free, except the ones that send data out of the instance
(`webhook.deliver` and the email nodes), which need `flow-pro`. A node from a
licensed feature needs that feature and `flow-pro`.

A node exists only where its feature runs. Saving a flow that names a node this
instance does not have answers `422` and says which feature it needs. If a
feature's license lapses while the instance runs, a run that reaches its node
fails that step with `feature not licensed`. A published flow whose node type
is gone because its feature is not running becomes `blocked`.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `FLOW_RUN_RETENTION` | How long finished runs are kept, such as `720h`. Values under `1h` are ignored. Set it as `flow_run_retention` through [`PUT /api/admin/config`](../reference/configuration.md) and a change applies without a restart. | `720h` (30 days) |
| `REDIS_URL` | Shares trigger rate limits, response caches and the `cache.*` nodes' store across replicas. When no Redis answers there, each replica keeps its own. | `redis://localhost:6379/0` |
| `FLOW_CRON_ENABLED` | In [stateless mode](../deploy/stateless-mode.md#several-replicas), `false` stops this replica firing cron flows. Ignored otherwise. | `true` |

Timeouts, the step limit, the error policy, the body limit, the rate limit and
the cache TTL are set per flow in its definition. Flows run on every install.
If you set `LYEVE_PLUGINS` to choose which features start, include `flow` in it.

:::caution[Beta]
Flows are in beta. Plan around these limits:

- The free ceiling counts flows, not runs.
- Without Redis, each replica keeps its own flow cache, rate limits and
  response caches.
- Permissions are set per flow or for all flows. There is no role template
  that grants a chosen set of flows at once.
- Content writes and events that a flow makes never start another flow's
  event trigger, so flows cannot set each other off. `flow.run_failed` is the
  one exception. Use `flow.call` to chain flows.
:::

Deleting a tenant deletes its flows, versions, runs, saved templates,
datasources and variables. A privacy request exports and redacts the flows and
runs that name the person.

## Routes

Every flow route takes a signed-in caller and checks the permission in the last
column. An admin token with the `flows:read` or `flows:write` grant can call
them too, except invoke and the datasource and variable routes. Bodies are
limited to 2 MiB, and imports to 4 MiB.

Lists answer `{"data": [...], "total_count": n, "limit": l, "offset": o}`. The
flow list also carries `can_create`, which says whether the caller may create a
flow. Errors answer with an `error` message, and most also carry a `code`, such
as `{"code": "not_found", "error": "flow not found"}`.

<details>
<summary>Flows, versions and runs</summary>

| Method | Path | Purpose | Needs |
|---|---|---|---|
| `GET` | `/api/admin/flows` | List flows. `?status=`, `?q=`, `limit` (default 50, at most 200), `offset`. | `read` |
| `POST` | `/api/admin/flows` | Create a draft: `name`, `slug`, optional `description` and `definition`. | `create` |
| `GET` | `/api/admin/flows/{id}` | One flow with its draft, published version number and last run. | `read` |
| `PUT` | `/api/admin/flows/{id}` | Save the draft: `name`, `slug`, `description`, `definition`. | `update` |
| `DELETE` | `/api/admin/flows/{id}` | Delete a flow and its versions and runs. | `delete` |
| `POST` | `/api/admin/flows/{id}/publish` | Publish the draft. | `activate` |
| `POST` | `/api/admin/flows/{id}/disable` | Stop the trigger. | `activate` |
| `POST` | `/api/admin/flows/{id}/rollback` | Republish `{"version": n}`. | `activate` |
| `GET` | `/api/admin/flows/{id}/versions` | Published versions. | `read` |
| `GET` | `/api/admin/flows/{id}/versions/{n}` | One version. | `read` |
| `POST` | `/api/admin/flows/{id}/validate` | Check a definition without saving. | `update` |
| `POST` | `/api/admin/flows/{id}/test` | Test run: `trigger`, optional `definition`, `live`, `until_node`. | `activate` |
| `POST` | `/api/admin/flows/{id}/run` | Run the published version with `trigger`. | `activate` |
| any | `/api/admin/flows/{id}/invoke` | Call an HTTP-triggered flow as an admin. | `activate` |
| `GET` | `/api/admin/flows/{id}/runs` | Runs, with `?status=`, `?is_test=`, `limit`, `offset`. | `read` |
| `GET` | `/api/admin/flows/runs/{run_id}` | One run with its steps. | `read` |
| `POST` | `/api/admin/flows/runs/{run_id}/cancel` | Cancel a running run. | `activate` |
| `GET` | `/api/admin/flows/{id}/export` | Download the definition, `?format=json` or `yaml`. | `read` |
| `POST` | `/api/admin/flows/import` | Import a definition: JSON, `{"content": "<text>", "format": "yaml"}`, or a multipart `file`. Anything else answers `415`. | `create`, or `update` with `mode=replace` |

</details>

<details>
<summary>Catalog, templates, datasources and variables</summary>

| Method | Path | Purpose | Needs |
|---|---|---|---|
| `GET` | `/api/admin/flows/catalog` | Every node and trigger type with ports, settings and an example. | `read` |
| `GET` | `/api/admin/flows/catalog/llm` | The catalog as one Markdown document for a language model. See [the published copy](../reference/flow-catalog-for-language-models.md). | `read` |
| `GET` | `/api/admin/flows/event-types` | The content and system events a trigger can subscribe to. | `read` |
| `GET` | `/api/admin/flows/templates` | Starter flows and your saved templates. | `read` |
| `POST` | `/api/admin/flows/templates` | Save a template from a definition or a URL, up to 1 MiB. | `create` |
| `DELETE` | `/api/admin/flows/templates/{id}` | Delete a saved template. | `delete` |
| `GET`, `POST` | `/api/admin/flows/datasources` | List or create datasources. Creating, changing, testing and introspecting need `flow-pro`. | `admin` |
| `GET`, `PUT`, `DELETE` | `/api/admin/flows/datasources/{id}` | One datasource. | `admin` |
| `POST` | `/api/admin/flows/datasources/{id}/test` | Check the connection: `{"ok", "latency_ms", "error"}`. | `admin` |
| `GET` | `/api/admin/flows/datasources/{id}/introspect` | Tables and columns of a database datasource, up to 500 tables. | `admin` |
| `GET` | `/api/admin/flows/variables` | Every variable. Secrets show no value. | `admin` |
| `PUT` | `/api/admin/flows/variables` | Set one: `key` (same shape as a slug), `value`, `is_secret`. | `admin` |
| `DELETE` | `/api/admin/flows/variables/{key}` | Delete one. | `admin` |

</details>

## Related

- [Flow templates](../how-to/flow-templates.md): 24 starter flows.
- [Build a custom API with flows](../how-to/build-a-custom-api-with-flows.md):
  join three content types into one cached, rate-limited endpoint.
- [Flow definition format](../reference/flow-definition.md): every trigger,
  node, setting and expression.
- [Scheduled jobs](scheduled-jobs.md) and [webhooks](webhooks.md), for jobs
  that need no flow.
