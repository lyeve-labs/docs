---
title: Logs
description: Search and tail your instance's logs, and change a tenant's log level while it runs. Ship records to Loki or Elasticsearch and set retention.
sidebar:
  order: 40
covers:
  console: ["/admin/logs", "/admin/logs/alerts", "/admin/observability/log-tail"]
  api:
    - "DELETE /api/admin/logging/alerts/{id}"
    - "GET /api/admin/logging/alerts"
    - "GET /api/admin/logging/alerts/{id}"
    - "GET /api/admin/logging/config"
    - "GET /api/admin/logging/dashboard/queries"
    - "GET /api/admin/logging/levels"
    - "GET /api/admin/logging/retention"
    - "GET /api/admin/logging/sinks"
    - "GET /api/admin/logging/volume"
    - "GET /api/admin/logs/export"
    - "GET /api/admin/logs/search"
    - "GET /api/admin/logs/stats"
    - "GET /api/admin/logs/stream"
    - "GET /api/admin/logs/tail"
    - "GET /api/admin/logs/tail/export"
    - "GET /api/admin/logs/tail/status"
    - "POST /api/admin/logging/alerts"
    - "POST /api/admin/logs/tail/pause"
    - "POST /api/admin/logs/tail/resume"
    - "PUT /api/admin/logging/alerts"
    - "PUT /api/admin/logging/alerts/{id}"
    - "PUT /api/admin/logging/config"
    - "PUT /api/admin/logging/levels"
    - "PUT /api/admin/logging/levels/plugin/{plugin}"
    - "PUT /api/admin/logging/levels/tenant/{tenant}"
    - "PUT /api/admin/logging/retention"
    - "PUT /api/admin/logging/sinks"
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, including retention policies and volume alerts by email. Slack, Discord, PagerDuty and webhook channels on a volume alert need a license with the `alerts-pro` feature. See [pricing](https://lyeve.com/pricing/).

Every line the instance logs is stored, so you can search it later, watch it
live and keep it for as long as you choose. You can turn on debug output for
one tenant without a restart. You can also send every record to Loki or
Elasticsearch.

:::tip[Best for]
- **Finding out why one request failed.** Every response carries an
  `X-Request-ID` header. Search by that id to get every line the request
  wrote.
- **Watching a deploy as it happens.** Tail the live log in LyEve Console or over
  Server-Sent Events, filtered to warnings and errors.
- **Debugging one tenant without flooding the rest.** Raise that tenant's level
  to `DEBUG`, then put it back, with no restart.
- **Keeping logs in the stack you already run.** Ship every record to Loki or
  Elasticsearch with your own labels.
- **Controlling how much disk logs take.** Keep errors for 90 days and debug
  lines for 7, with a different policy per tenant.
:::

:::note[Use something else when]
- You want rates and latency over time on a dashboard.
  [Metrics export](metrics-export.md) sends counters and traces to Prometheus
  and OpenTelemetry.
- You want failures grouped so you see each distinct error once, with a count.
  [Error tracking](error-tracking.md) does that.
- You need the full request and response of a call so you can send it again.
  [Request capture](request-capture.md) records and replays them.
:::

## How it works

A record is one line the instance logged. It has a time, a level, a message
and fields such as the request id. There are three ways to read records:

| View | What it reads | Use it to |
|---|---|---|
| **Search** | Every stored record, kept by the retention policy. | Find lines from yesterday or last month by text, level, request or trace. |
| **Stream** | The recent records the instance holds in memory, up to 10,000. | Follow the live log, optionally starting with what is already held. |
| **Tail** | Records as they are written, starting with the last 100. | Follow the live log with pause and resume. |

Records reach the database within about a second.

Who reads which records:

- An admin reads only their own tenant's records, in every view.
- A super admin who sends no `X-Tenant-ID` header reads two sets of records
  in search, tail and the volume view. One is the default tenant's records.
  The other is the records that belong to no tenant.
- A super admin who adds `tenant_id=<tenant>` to a search, tail or volume
  request reads that one tenant alone.
- The stream gives a super admin who sends no `X-Tenant-ID` header every
  record.

A super admin's own requests log under no tenant, because they can act on any
tenant. No tenant admin sees them.

In the console, logs are under **Insight** > **Logs**:

- **Volume and levels** shows three figures: **Volume (24h)**, the
  **Default level** and the **Sinks**. A sink is a place records are sent.
  Below them, a chip per level, such as **INFO 985**, shows only that level's
  entries.
- **Entries** lists the records. Its search box reads **Message words, a
  request ID or a trace ID**. Beside it are a level picker and a page size.
- **Volume alerts**, at the top right, opens the rules described under
  [Watch log volume](#watch-log-volume).

![The Logs page with Volume and levels at the top, and Entries searched for slow, listing five WARN entries that read slow request detected.](images/logs.png)

The live log is under **Insight** > **Observability**, on the **Live log tail**
tab. The console shows the levels and the sinks but cannot change them on
console 0.35.0. Changing levels, shipping records and setting retention go
through the API.

## Try it

For the console steps, sign in to the console. For the API steps, and for
step 1, you need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Make a request and give it an id you choose.** Send any request with an
`X-Request-ID` header. The instance keeps your id and logs the request under
it:

```bash
curl -s http://localhost:3001/api/admin/logging/levels \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Request-ID: try-logs-1"
```

The answer is the current levels:

```json
{"default_level":"INFO","tenants":{},"plugins":{}}
```

The response carries `X-Request-ID: try-logs-1` as a header. An id must be
printable ASCII of at most 128 characters. When you send none, or one that
breaks that rule, the instance makes one and returns it in the same header.

**2. Search for that id.** Wait a second first, because a record takes up to
a second to be stored.

<div class="paths">
<div data-path="console">

Open **Insight** > **Logs**. Under **Entries**, type `try-logs-1` in the search
box. The list updates as you type, with no button to press. An **INFO**
entry reads `request`. Each time you repeat step 1 adds one more entry.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/logs/search?request_id=try-logs-1" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists one entry for each request that used the id, newest first.
`total` counts them. This is the newest entry:

```json
{
  "results": [
    {
      "timestamp": "2026-12-18T03:47:51.854616Z",
      "level": "INFO",
      "message": "request",
      "request_id": "try-logs-1",
      "fields": {
        "actor": "59086821-48e8-48e8-bc9b-ed367570f029",
        "bytes": 76,
        "duration_ms": 1,
        "method": "GET",
        "path": "/api/admin/logging/levels",
        "route": "/api/admin/logging/levels",
        "status": 200
      }
    }
  ],
  "total": 8,
  "limit": 100,
  "offset": 0
}
```

The fields mean:

- `actor` is the id of the account that made the request. For an API key, it
  is the key id.
- `route` is the route that served the request.
- `path` is the path the request named. A route with an identifier in its
  path, such as `/api/admin/email/suppressions/{email}`, logs no `path`. That
  keeps the address out of the record.
- `tenant_id` names the tenant the request ran in. It is missing here
  because a super admin's requests log under no tenant.
- `trace_id` and `span_id` appear only while tracing is on.

</div>
</div>

**3. Turn on debug output for your tenant.** The console cannot change a level
on console 0.35.0, so this step is an API call. `default` in the path is the tenant:

```bash
curl -X PUT http://localhost:3001/api/admin/logging/levels/tenant/default \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"level": "DEBUG"}'
```

```json
{"level":"DEBUG","tenant":"default"}
```

**4. Follow the live log.**

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Observability** and choose the **Live log tail** tab.
   The badge beside the heading reads **Connected**.
2. Choose **DEBUG** in the level picker. It sets the lowest level shown, so
   **WARN** shows warnings and errors.
3. To narrow the list, type a word in **Keyword** and press Enter. The word
   also applies on its own once you stop typing.

The tab shows only lines written while it is open, so it starts empty with
**Waiting for log entries**. New lines appear at the bottom as they are
written, and the list scrolls to keep the newest in view. Scroll up to read an
earlier line, and the list stays there until you scroll back down. The count
beside the badge reads **4 entries** after four lines. The list keeps the
newest 200. A new level or keyword reconnects and empties the list.

![The Live log tail tab, Connected, with WARN chosen in the level picker and four WARN entries that read waf: request blocked.](images/features-logs-live-tail.png)

**Pause** holds the list still. Choose it again to resume, and the lines that
arrived meanwhile join the list. **Clear** empties the list.

The badge says where the connection stands:

- **Connected**: the stream is open and lines arrive.
- **Connecting**: the stream is opening, or it dropped and the browser is
  opening it again on its own.
- **Refused**: the engine answered the stream with an error instead of
  opening it. A warning reads **Could not connect to the live log tail**. The
  console does not retry on its own, so choose **Try again** to reconnect.

</div>
<div data-path="api">

Start with the records the instance already holds, and press Ctrl+C to stop:

```bash
curl -N "http://localhost:3001/api/admin/logs/stream?min_level=DEBUG&from_head=true" \
  -H "Authorization: Bearer $TOKEN"
```

You see one `log` event for each record the instance holds, then
`replay_complete` and `connected`. New `log` events follow as lines are
written:

```text
id: 2643
event: log
data: {"timestamp":"2026-12-17T16:26:10.44103954Z","level":0,"message":"connection pool warmup complete","attrs":{"elapsed_ms":"3","ok":"2","target":"2"},"sequence":3}

id: 10768
event: replay_complete
data: {"replayed":8127}

id: 10769
event: connected
data: {"replayed":8127,"sequence":8127}
```

`replayed` counts the records sent before the live ones. `sequence` is the
number of a record, and in `connected` it is the newest record's number. The
`id:` line only numbers the events, so resume with `sequence`, never `id`. A
stream event gives `level` as a number: `-4` is `DEBUG`, `0` is `INFO`, `4`
is `WARN` and `8` is `ERROR`.

</div>
</div>

**5. Put the level back.** Send the request from step 3 with
`{"level": "INFO"}`. Setting a tenant to `INFO` removes its own level, so the
tenant follows the default again, and `tenants` in step 1's answer is empty.

## Find a line

`GET /api/admin/logs/search` takes these filters, all optional:

| Filter | Matches |
|---|---|
| `query` | Words in the message. |
| `level` | Exactly one level: `DEBUG`, `INFO`, `WARN` or `ERROR`. |
| `tenant_id` | One tenant. Only a super admin can name a tenant other than their own. |
| `plugin` | The feature that wrote the line, by its name in `LYEVE_PLUGINS`. Today this finds almost nothing, see [the caution below](#change-log-levels). |
| `request_id`, `trace_id` | One request, or one distributed trace. |
| `from`, `to` | A time range in RFC 3339, such as `2026-10-01T00:00:00Z`. |
| `limit`, `offset` | Paging. `limit` defaults to 100, at most 1000. Newest first. |

The console's search box reads a single word as a request id first, then as a
trace id, and then as words in the message. Text with a space is searched as
words in the message.

## Watch the live log

Both live views are Server-Sent Events, so `curl -N` or a browser
`EventSource` can read them.

**`GET /api/admin/logs/stream`** takes these parameters:

- `min_level`: the lowest level sent.
- `tenant_id`, `plugin` and `keyword`: narrow the records. `keyword` matches
  the message or any field value.
- `since`: the `sequence` of the last record you received. The stream sends
  the held records after it, so you can resume after a disconnect.
- `from_head=true`: send the held records first.

Its events are `log`, `replay_complete` after a replay, and `connected`. A
heartbeat comment every 10 seconds keeps proxies from closing it.

**`GET /api/admin/logs/tail`** takes `level` (one level, or several separated
by commas), `plugin` and `query`. Its events arrive in this order:

1. `stream-id`, whose data is the stream's id as a JSON string, such as `"b"`.
2. `replay`, once for each of the last 100 matching records.
3. `log`, for each new record.

A tail event gives `level` as a name, such as `"ERROR"`. To pause a tail, send
`POST /api/admin/logs/tail/pause` with `{"stream_id": "<id>"}`, using the id
from the `stream-id` event. `POST /api/admin/logs/tail/resume` takes the same
body.

## Change log levels

Levels are `DEBUG`, `INFO`, `WARN` and `ERROR`, and the default is `INFO`. A
level change applies at once and is saved, so it survives a restart.

| Request | Changes | Who |
|---|---|---|
| `PUT /api/admin/logging/levels/tenant/{tenant}` | One tenant's level. | An admin for their own tenant, a super admin for any. |
| `PUT /api/admin/logging/levels/plugin/{name}?tenant={tenant}` | One feature's level in one tenant. `{name}` is its name in `LYEVE_PLUGINS`. | As above. |
| `PUT /api/admin/logging/levels/plugin/{name}` | One feature's level in every tenant. | Super admin. |
| `PUT /api/admin/logging/levels` | All levels at once: `default_level`, `tenants`, `plugins`. | Super admin. |

Each body is `{"level": "DEBUG"}`, except the last. The last takes the same
shape `GET /api/admin/logging/levels` returns. Setting a tenant or a feature
to `INFO` removes its own level, so it follows the default.

:::caution[Per-feature levels have no effect today]
Records are not tagged with the feature that wrote them. A per-feature level
is saved and listed, but it changes no output. The `plugin` filters of
search, stream and tail find only the lines each feature logs when it starts
and stops. In the volume answer, `by_plugin` counts nearly every record under
`""`. Tenant levels and the default level work.
:::

## Send logs to Loki or Elasticsearch

Every record is stored in the database. A super admin can add sinks that send
each record somewhere else as well:

```bash
curl -X PUT http://localhost:3001/api/admin/logging/sinks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"driver": "loki", "endpoint": "https://loki.example.com", "labels": {"env": "prod"}}]'
```

The answer is the saved list:

```json
[{"driver":"loki","endpoint":"https://loki.example.com","labels":{"env":"prod"}}]
```

The body replaces the whole list. To stop shipping, send
`[{"driver": "stdout"}]`, which is the default.

Reading the sinks back shows `api_key`, `username` and `password` as
`[REDACTED]`, and hides a credential written into the endpoint URL.

The sinks refuse an endpoint on a private, loopback or link-local address.
This covers `localhost` and names ending in `.local` or `.internal`. The
sinks route answers `400` with
`sink[0] endpoint rejected: endpoint resolves to restricted hostname "localhost"`.
The sinks check the address they connect to, and every redirect, the same
way.

To use a Loki or Elasticsearch on your own network:

1. Set `LOGGING_ALLOWED_PRIVATE_NETWORKS` before the engine starts. It is a
   comma-separated list of CIDR ranges or single addresses. It opens those
   networks to the log sinks and to nothing else.
2. If the [web application firewall](web-application-firewall.md) runs, also
   list the network in `WAF_ALLOWED_PRIVATE_NETWORKS`. Otherwise the firewall
   answers `403` with `request blocked by WAF` before the sinks route reads
   the address.

<details>
<summary>Sink settings</summary>

| Key | Meaning |
|---|---|
| `driver` | `stdout`, `loki` or `elasticsearch`. |
| `endpoint` | The Loki or Elasticsearch address, `http` or `https`. |
| `labels` | Static labels added to every record. |
| `api_key`, `username`, `password` | Credentials for Elasticsearch. A Loki credential goes in the URL. |
| `index_prefix` | Elasticsearch index prefix. |
| `batch_size`, `max_buffer` | How many records are sent at once, and how many wait at most. |
| `http_timeout_secs` | Defaults to 10 for Loki and 30 for Elasticsearch. |
| `tls_insecure` | Skips certificate checks. Use it only for testing. |

</details>

`GET` and `PUT /api/admin/logging/config` read and replace the whole
configuration in one document. It holds three keys:

- `sinks`, as above.
- `levels`, as `GET /api/admin/logging/levels` returns them.
- `redacted_fields`, a list of field names left out of search, tail and tail
  export output. The stream still sends them.

A super admin's read also carries `volume_alerts`. A write keeps the stored
volume rules, whatever it sends. Writing the configuration needs a super
admin.

`GET /api/admin/logging/dashboard/queries` returns ready-made LogQL queries
for Grafana panels, such as `error_rate_5m`. When a Loki sink is set, the
answer also names it in `loki_url`.

## Keep logs for as long as you need

The default policy keeps `ERROR` and `WARN` for 90 days, `DEBUG` for 7, and
everything else for 30. Expired records are removed every hour. Saving a
policy also removes what it has expired at once.

```bash
curl -X PUT http://localhost:3001/api/admin/logging/retention \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"policies": {"default_days": 30, "per_level": {"ERROR": 180, "DEBUG": 3}}, "per_tenant": {"acme": {"default_days": 60}}}'
```

```json
{"purged":0,"retention":{"policies":{"default_days":30,"per_level":{"DEBUG":3,"ERROR":180}},"schedule":"","per_tenant":{"acme":{"default_days":60}}}}
```

What the request and the answer mean:

- `policies` is the global policy. `per_level` lists days by level.
- A level with no entry in `per_level` uses `default_days`. In this example,
  `WARN` now keeps 30 days, because the body names no `WARN`.
- `per_tenant` gives a tenant its own policy. Here tenant `acme` keeps 60 days
  of every level.
- `purged` is how many records the save removed.
- `schedule` is a cron expression that changes nothing. The purge runs every
  hour whatever it says.

A super admin's save replaces the global policy and every tenant's entry. An
admin's save sets only their own tenant's entry. An admin's `GET` shows the
global policy and their own entry alone.

## Watch log volume

`GET /api/admin/logging/volume?window=1h` counts records over the window, such
as `15m`, `24h` or `7d`. A value it cannot read counts the last hour:

```json
{"total":3781,"by_level":{"ERROR":1,"INFO":3759,"WARN":21},"by_tenant":{"":3086,"default":695},"by_plugin":{"":3781},"window":"1h","since":"2026-12-18T02:47:52Z","alerts":null}
```

`total` counts every record in the window, and `since` is where the window
starts. In `by_tenant`, the key `""` counts the records that belong to no
tenant.

A volume rule sends an alert when more records than its ceiling arrive within
its window. A super admin sets every rule at once with
`PUT /api/admin/logging/alerts`:

```json
{
  "thresholds": [
    { "id": "errors", "level": "ERROR", "max_count": 500, "window": "5m", "enabled": true,
      "channels": { "email": ["ops@example.com"] } }
  ],
  "cooldown": "10m"
}
```

| Field | Meaning |
|---|---|
| `id` | Names the rule. A rule keeps it across writes, and one sent without it gets one. |
| `source` | What the rule counts: `log` for log entries, the default, or `event` for an event's counts, as described below the table. |
| `event`, `schema` | For an event rule, the event counted and, optionally, one content type. |
| `level` | The level counted. Empty counts every level. |
| `tenant_id`, `plugin` | Count only that tenant's or that feature's entries. A rule with no tenant counts every tenant. |
| `max_count` | How many entries within `window` fire the rule. |
| `window` | How far back the rule counts, such as `5m` or `1h`. |
| `enabled` | Whether the rule is checked. |
| `channels` | Where the alert goes: email on every install, and Slack, Discord, PagerDuty or a signed webhook with `alerts-pro`. See [Alerts](alerts.md#alert-on-log-volume). |
| `cooldown` | The shortest time between two alerts from one rule. |

An event rule counts an event instead of log entries. The one event it can
count is `content.validation_refused`, the number of content writes a
validation rule refused, which arrives once a minute for each tenant and
content type. Set `source` to `event`, `event` to
`content.validation_refused`, and `schema` to watch one content type only:

```json
{ "id": "refused-writes", "source": "event", "event": "content.validation_refused", "schema": "post",
  "max_count": 50, "window": "1h", "enabled": true, "channels": { "email": ["ops@example.com"] } }
```

An event rule names no `level` or `plugin`, and its `window` is at most `24h`.
It fires for each tenant whose sum over the window passes `max_count`, with a
cooldown for each tenant. One check alerts for at most 20 tenants of one rule,
the highest sums first. One more alert says how many other tenants passed the
limit. A write that sends no `source`, `event` or `schema` keeps what the
stored rule with the same `id` counts. Send `"source": "log"` to turn an event
rule back into a log rule.

To add one rule that emails your team when more than 500 errors arrive in five
minutes, as a super admin:

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Logs** and choose **Volume alerts**. A fresh install lists
   two rules: **ERROR entries** past `100 in 5m`, **On**, and **All entries**
   past `10,000 in 1h`, **Off**.
2. Choose **New rule**. A drawer opens.
3. Keep **Level** at **ERROR**. Enter `500` in **Ceiling** and keep
   **Window** at `5m`.
4. Under **Channels**, enter `ops@example.com` in **Email**.
5. Choose **Create**.

The new rule is listed as **ERROR entries**, `500 in 5m`, **On**, with
**1 email** under **Channels**. Without `alerts-pro`, the drawer shows a
notice for chat, webhook and PagerDuty alerts. The empty Slack, Discord,
webhook and PagerDuty fields are then disabled. A channel already set stays
editable, so you can remove it.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"level": "ERROR", "max_count": 500, "window": "5m", "enabled": true, "channels": {"email": ["ops@example.com"]}}'
```

The answer is `201` with the rule:

```json
{"id":"f70767ca-9b08-44b1-9d1f-e70d2e94dc7d","level":"ERROR","max_count":500,"window":"5m","enabled":true,"channels":{"email":["ops@example.com"]},"licensed":true}
```

`id` is the new rule's id, which the routes below take. `licensed` says
whether this install may add Slack, Discord, PagerDuty and webhook channels.

</div>
</div>

![Volume alerts listing three rules: ERROR entries 100 in 5m On, All entries 10,000 in 1h Off, and ERROR entries 500 in 5m On with 1 email, above the Cooldown card set to 10m.](images/features-logs-volume-alerts.png)

Each row shows what the rule watches, the ceiling and window under **Fires
past**, its **Status** and its **Channels**. A super admin also sees a pencil
and a trash button in each row. A tenant admin sees no buttons, and the page
says only a super admin can change the rules.

A rule with a new **HTTPS webhook URL** gets a signing secret when you save
it. A **Webhook signing secret** dialog shows it once, with a copy button,
so copy it to the receiver before you choose **Close**.

### Change, pause or delete a rule

A super admin changes one rule at a time, and the other rules stay as they
are. To raise the ceiling of the rule above and pause it:

<div class="paths">
<div data-path="console">

1. On **Volume alerts**, choose the pencil in the rule's row. The **Edit
   rule** drawer opens with the rule's values.
2. Enter `1000` in **Ceiling**.
3. Turn off **On**. The rule stays, and it is no longer checked.
4. Choose **Save**.

The row now reads `1,000 in 5m` with **Off** under **Status**. To resume the
rule, edit it again, turn on **On** and choose **Save**.

To delete the rule, choose the trash button in its row. A dialog asks
**Delete the rule on error entries?** and says the rule's channels are
deleted with it. Choose **Delete**, and the row leaves the list. A delete
cannot be undone.

</div>
<div data-path="api">

Send the whole rule to its own route. `enabled` set to `false` pauses it:

```bash
curl -X PUT http://localhost:3001/api/admin/logging/alerts/$RULE_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"level": "ERROR", "max_count": 1000, "window": "5m", "enabled": false, "channels": {"email": ["ops@example.com"]}}'
```

`RULE_ID` holds the `id` the create step returned. The answer is the saved
rule:

```json
{"id":"ff71087a-35d8-...","level":"ERROR","max_count":1000,"window":"5m","enabled":false,"channels":{"email":["ops@example.com"]},"licensed":true}
```

The `id` is shortened here. To delete the rule, send
`DELETE /api/admin/logging/alerts/$RULE_ID`. The answer is `204` with no
body.

</div>
</div>

### Set the cooldown

The cooldown is the shortest time between two alerts from one rule. It
holds for every rule, and it is `10m` on a fresh install. With no cooldown, a
rule alerts on every check while it is over its ceiling.

<div class="paths">
<div data-path="console">

1. On **Volume alerts**, find the **Cooldown** card below the rules. Only a
   super admin sees it.
2. Enter `15m` in **Quiet time after a rule fires**. Write a whole number
   followed by `m`, `h` or `d`.
3. Choose **Save**.

Reload the page, and the field reads `15m`. A value such as `15x` is refused
with **Enter the cooldown as a whole number followed by m, h or d, such as
10m.**

</div>
<div data-path="api">

`PUT /api/admin/logging/alerts` replaces every rule and the cooldown at once.
So read the rules first, and send them back unchanged with the new
cooldown:

```bash
curl -s http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{thresholds, cooldown: "15m"}' > alerts.json

curl -X PUT http://localhost:3001/api/admin/logging/alerts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @alerts.json
```

The answer is the whole document, and it ends with
`"cooldown":"15m","licensed":true`.

</div>
</div>

The rules are checked every minute in the background, on one replica at a
time. A rule that fires sends its alert to three places:

- the live tail, as an `ALERT` record,
- the log, as a warning,
- its channels.

The volume answer lists in `alerts` the rules your volume breaks right now.
Reading it sends nothing.

A super admin reads every rule. An admin reads only the rules scoped to their
own tenant, and each email address is shortened, such as `o...@example.com`.
`GET` on the configuration leaves the rules out for anyone but a super admin.
`PUT` on the configuration keeps the stored rules, so change them only through
the alerts routes.

Each rule can also be handled on its own:

- `POST /api/admin/logging/alerts` adds one rule and gives it an `id`.
- `GET /api/admin/logging/alerts/{id}` reads one rule, with `licensed` beside
  its fields.
- `PUT /api/admin/logging/alerts/{id}` replaces one rule and answers it the
  same way.
- `DELETE /api/admin/logging/alerts/{id}` removes one rule and answers `204`.

These routes follow the same roles, masking and license check as the list. A
rule a tenant admin may not read answers `404`, as a missing one does. Writes
to the rules from several replicas at once never lose one.

A refusal on the alerts routes carries a `code` beside its message, so a client
can branch on it:

| Status | Codes |
|---|---|
| `400` | `logging.invalid_body`, `logging.empty_window`, `logging.invalid_max_count`, `logging.invalid_window`, `logging.duplicate_rule_id` |
| `404` | `logging.rule_not_found` |
| `422` | `logging.masked_channel`, `logging.invalid_channel`, `logging.channel_target_refused` |
| `503` | `logging.channels_unavailable`, `logging.secret_unavailable`, `logging.alert_store_failed` |

For example, a rule with `max_count` of `0` answers:

```json
{"code":"logging.invalid_max_count","error":"threshold for \"ERROR\" has non-positive max_count"}
```

## Who can do what

Every route needs an admin or super admin. Writing the global levels, the
sinks, the whole configuration and the volume rules needs a super admin.
An admin sees only their own tenant's records. An
[admin token](../how-to/admin-tokens.md) with the `logs:read` grant can call
search, `logs/export` and `logs/stats`.

## Settings

Logs run on every install. Everything above is set over the API or in the
console, and saved in the database. One environment variable applies:

| Variable | Default | Meaning |
|---|---|---|
| `LOGGING_ALLOWED_PRIVATE_NETWORKS` | Empty | CIDR ranges or addresses, comma-separated, that the Loki and Elasticsearch sinks may reach. Read when the engine starts. |

If you set `LYEVE_PLUGINS` to choose which features start, include `logging`
in it. Without it, records go only to standard output, and none of the routes
on this page answer. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Errors

The ones you are most likely to meet:

| Status | When |
|---|---|
| `400` | `invalid level: <level>`, or a sink endpoint was refused. |
| `403` | A `tenant_id` outside your tenant, or `insufficient permissions` on a super admin route. |
| `503` | `log tailer not available` or `log ring not available`, or the database failed. |

<details>
<summary>Every error message</summary>

| Status | Message |
|---|---|
| `400` | `invalid request body` |
| `400` | `query contains invalid characters` |
| `400` | `invalid level: <level>` |
| `400` | `missing tenant path parameter`, `missing plugin path parameter` |
| `400` | `per_tenant keys must not be empty` |
| `400` | `missing or invalid stream_id` |
| `400` | `sink[<n>] endpoint rejected: <reason>` |
| `400` | `threshold for "<level>" has empty window`, `... has non-positive max_count`, `... has an invalid window` |
| `400` | `two thresholds share one id` |
| `402` | `payment_required`, naming `feature:alerts-pro`, on a paid alert channel |
| `403` | `insufficient permissions`, from a route that needs a super admin |
| `403` | `tenant_id must match the authenticated tenant` |
| `403` | `duplicate tenant_id query params are not allowed` |
| `403` | `tenant_id is required`, `tenant scope is required` |
| `403` | `access denied: cannot modify another tenant's log level` |
| `403` | `engine-wide logging configuration requires super_admin`, from a feature level with no `?tenant=` |
| `404` | `stream not found` |
| `404` | `alert rule not found` |
| `422` | An alert channel that breaks a rule on [Alerts](alerts.md#errors) |
| `503` | `log tailer not available`, `log ring not available` |
| `503` | `alert channels other than email cannot be stored right now` |
| `503` | `failed to generate a signing secret` |
| `503` | A database failure: `log search failed`, `volume query failed`, or a message that starts with `failed to` and names what could not be read or saved |
| `503` | `log level applied in memory but persistence failed`, `retention saved but purge failed`, `config saved but sink rebuild failed`: the first half took effect |

</details>

## Routes

<details>
<summary>Search, stream and tail</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/admin/logs/search` | Search stored records. |
| `GET` | `/api/admin/logs/stream` | Live stream of recent records. |
| `GET` | `/api/admin/logs/export` | Recent in-memory records as JSON: `entries`, `total`, `next_seq`, `truncated`. `limit` defaults to 1000, at most 10000. Takes the stream filters. |
| `GET` | `/api/admin/logs/stats` | The in-memory buffer: `entries`, `capacity`, `sequence`, `subscribers`. |
| `GET` | `/api/admin/logs/tail` | Live tail. |
| `POST` | `/api/admin/logs/tail/pause` | Pause a tail: `{"stream_id": "<id>"}`. |
| `POST` | `/api/admin/logs/tail/resume` | Resume it. |
| `GET` | `/api/admin/logs/tail/export` | Recent tail records as JSON: `results` and `count`. Takes the tail filters and `limit` (default 500). The tail holds the last 1,024 records, so it returns at most that many. |
| `GET` | `/api/admin/logs/tail/status` | `available` and `subscriber_count`. |

</details>

<details>
<summary>Levels, sinks, retention and alerts</summary>

| Method | Path | Purpose | Who |
|---|---|---|---|
| `GET` | `/api/admin/logging/levels` | `default_level`, `tenants`, `plugins`. | Admin |
| `PUT` | `/api/admin/logging/levels` | Replace all levels. | Super admin |
| `PUT` | `/api/admin/logging/levels/tenant/{tenant}` | One tenant's level. | Admin |
| `PUT` | `/api/admin/logging/levels/plugin/{name}` | One feature's level. | Admin with `?tenant=`, else super admin |
| `GET`, `PUT` | `/api/admin/logging/sinks` | Read or replace the sinks. | Admin reads, super admin writes |
| `GET`, `PUT` | `/api/admin/logging/config` | Read or replace the whole configuration. | Admin reads, super admin writes |
| `GET`, `PUT` | `/api/admin/logging/retention` | Read or set retention. | Admin |
| `GET` | `/api/admin/logging/dashboard/queries` | LogQL queries for Grafana. | Admin |
| `GET` | `/api/admin/logging/volume` | Record counts over `window`. | Admin |
| `GET`, `PUT` | `/api/admin/logging/alerts` | Read or replace the volume rules and their channels. The read carries `licensed`. | Admin reads their tenant's rules, super admin reads all and writes |
| `POST` | `/api/admin/logging/alerts` | Add one volume rule. | Super admin |
| `GET` | `/api/admin/logging/alerts/{id}` | One volume rule, with `licensed`. | Admin, for a rule they may read |
| `PUT`, `DELETE` | `/api/admin/logging/alerts/{id}` | Replace or remove one volume rule. | Super admin |

</details>

## Related

- [Metrics export](metrics-export.md): rates, latency and traces for
  dashboards.
- [Error tracking](error-tracking.md): failures grouped into issues.
- [Alerts](alerts.md): every alert channel, and how to verify a signed one.
- [PII masking](pii-masking.md): keep personal data out of what is logged.
- [Admin tokens](../how-to/admin-tokens.md): a `logs:read` token for a log
  shipper or script.
