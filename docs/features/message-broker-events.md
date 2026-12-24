---
title: Message broker events
description: "Publish every content create, update and delete to NATS, Kafka or RabbitMQ once. Any number of your services can then consume the changes."
sidebar:
  order: 43
covers:
  console: ["/admin/settings/message-broker"]
  api: ["GET /api/admin/messagebroker/status", "POST /api/v1/content/{schema}", "PUT /api/admin/config"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `messagebroker` feature. See [pricing](https://lyeve.com/pricing/).

Every time an entry is created, updated or deleted, LyEve publishes one message
to your broker: NATS JetStream, Apache Kafka or RabbitMQ. A broker is a server
that holds messages for the services that subscribe to them. Your services
subscribe to the topics they care about and react. They never poll the API, and
LyEve never calls each of them. A broker outage never slows or fails a content
write.

:::tip[Best for]
- **Many consumers of the same changes.** A search indexer, a cache
  invalidator and an analytics pipeline each read the stream at their own pace.
- **High write volume.** Each change is published once, however many services
  consume it.
- **Teams that already run a broker.** Changes land beside your other events,
  with your broker's retention and access rules.
- **Messages in both directions from flows.** A flow publishes a message, or
  starts when one arrives on a subject.
:::

:::note[Use something else when]
- One or two HTTP endpoints should hear about changes. [Webhooks](webhooks.md)
  call them directly, with signing and a delivery history.
- A browser should update live. [Realtime](realtime.md) pushes to it.
- A consumer missed a window that the broker no longer holds.
  [Event replay](event-replay.md) publishes past changes again.
:::

## In the console

As a super admin, open **Settings > Message broker**. A badge at the top says
how publishing is going, such as **Publishing** or
**No broker, events are discarded**. Five counters follow, all counted since
the engine last started:

- **Published**: events the broker accepted.
- **Attempts refused by the broker**: publish attempts the broker turned down.
- **Nowhere to send**: events dropped because no broker connection was open.
- **Waiting in the outbox**: events recorded and not yet sent.
- **Lost after every attempt**: events that ran out of retries.

The **Connection** table gives the **Backend**, whether it is **Connected**,
the **Target** address, whether **TLS** is on, the **Topics** pattern and the
**Last publish**. When no broker is set, **Connecting services** says that
events are discarded. The page only reads the connection. You set the broker
as [Settings](#settings) describes. **Refresh** reads the page again.

![The Message broker page with no broker configured. The badge reads No broker, events are discarded, Published shows 26, the other counters show 0, and the Connection table shows No broker configured as the backend.](images/message-broker-events.png)

## How it works

| Step | What happens |
|---|---|
| Record | The event is recorded right after the content write is saved, with an `event_id`. |
| Publish | Within about a second it is published to the broker. Only one replica publishes at a time. |
| Retry | A refused publish is retried after 1 second, then 2, 4 and so on, up to 5 minutes between attempts. |
| Give up | After 300 attempts, about a day of broker outage, the event is marked dead. |

Delivery is at least once from the moment the write is saved:

- **Duplicates are possible.** A publish whose acknowledgment never arrived is
  sent again with the same `event_id`. Deduplicate on it.
- **Order is not guaranteed.** The oldest events go first, but a retried event
  can arrive after a newer one.
- **A crash can lose one event**, between saving the write and recording it.
- Sent events are kept 24 hours and dead events 7 days. After that, retention
  is your broker's.

Every publish waits for the broker to acknowledge it:

- NATS waits for JetStream, and reconnects without a limit.
- RabbitMQ waits up to 10 seconds for the broker's confirmation. A reject or a
  timeout counts as a failed attempt.
- Kafka uses an idempotent producer that waits for every in-sync replica.

## Try it

These steps use NATS. You need:

- For the console steps, a super admin account in LyEve Console.
- For the API steps, a super admin token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to get one.
- The `post` content type the quickstart creates. Any content type works if you
  change the name in step 4.
- A NATS server with JetStream turned on, and the `nats` command line tool.

**1. Check what the instance publishes to now.**

<div class="paths">
<div data-path="console">

Open **Settings > Message broker**. With no broker configured, the badge reads
**No broker, events are discarded**, and the **Backend** row reads
**No broker configured**. Under **Connecting services**, a warning says that
`EVENT_BUS` is unset or noop.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/messagebroker/status \
  -H "Authorization: Bearer $TOKEN"
```

With no broker configured, the answer looks like this:

```json
{"backend":"","connected":true,"degraded":false,"tls":false,"published":258,"failed":0,"dropped":0,"last_publish_at":"2026-12-18T05:08:40.931Z","outbox":{"enabled":true,"available":true,"pending":0,"dead":0,"oldest_pending_age_seconds":0}}
```

`backend` is empty, and `connected` still reads `true`. Events are discarded,
although `published` still counts them.

</div>
</div>

**2. Point the instance at NATS.** Three settings do it:

- `EVENT_BUS` chooses the broker. Set it to `nats`.
- `NATS_URL` is the address of your NATS server, here
  `nats://nats.internal:4222`.
- `NATS_TLS` turns TLS off when set to `false`. TLS is on by default, so a NATS
  server without TLS needs this, or the feature does not start.

To set them in the environment, add these lines to the instance's environment
and restart it:

```bash
EVENT_BUS=nats
NATS_URL=nats://nats.internal:4222
NATS_TLS=false
```

When neither the environment nor the configuration file sets these keys, a
super admin can save them instead. The instance then connects without a
restart.

<div class="paths">
<div data-path="console">

1. Open **Settings > Configuration**.
2. Type `EVENT_BUS` in the filter box.
3. Enter `nats` in the **EVENT_BUS** field and choose **Save** beside it. The
   row then reads **saved here** and **Saved. It applies now.**
4. Do the same for `NATS_URL`, with the address of your NATS server.
5. Do the same for `NATS_TLS`, with `false`, if your server has no TLS.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"values": {"EVENT_BUS": "nats", "NATS_URL": "nats://nats.internal:4222", "NATS_TLS": "false"}}'
```

The answer lists each key it stored under `saved`, with `source` set to
`admin`:

```json
{"saved":[{"key":"EVENT_BUS","source":"admin","value":"nats","editable":true},{"key":"NATS_TLS","source":"admin","value":"false","editable":true},{"key":"NATS_URL","source":"admin","value":"nats://nats.internal:4222","editable":true}]}
```

</div>
</div>

Name the broker by its host name. The web application firewall refuses a save
whose URL names a private IP address, unless `WAF_ALLOWED_PRIVATE_NETWORKS`
lists that address's network.

**3. Subscribe to everything in your tenant.** The tenant segment of a topic is
the tenant's slug, its short name. A new install has one tenant, `default`.
Start a subscriber with the `nats` tool and leave it running:

```bash
nats sub "lyeve.tenant.default.>"
```

The tool prints `Subscribing on lyeve.tenant.default.>` and waits.

**4. Create an entry** in the `post` content type.

<div class="paths">
<div data-path="console">

1. Open **Content** and choose **Post**.
2. Choose **New entry**.
3. Enter `Broker check` in **Title**.
4. Choose **Create**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"title": "Broker check"}}'
```

</div>
</div>

The subscriber prints the message, its two headers and its body:

```text
[#1] Received on "lyeve.tenant.default.post.after_create" with reply "_INBOX.gJ0gQTPtX1CdIT9fz8gCvf.TlkOrP25"
Nats-Msg-Id: daf2ba6b-6f90-4c4a-b850-7a3b64e6d53b
event_id: daf2ba6b-6f90-4c4a-b850-7a3b64e6d53b

{"type":"after_create","schema":"post","data":{"body":null,"id":"b1dea856-2aa4-4a80-8877-e2e5566ea8bf","title":"Broker check"},"record_id":"b1dea856-2aa4-4a80-8877-e2e5566ea8bf","tenant_id":"default","instance_id":"547025e9fb57-1","timestamp":"2026-12-18T08:27:21.808431553Z","source":"engine","event_id":"daf2ba6b-6f90-4c4a-b850-7a3b64e6d53b"}
```

`data` holds the entry: its `id`, every field of the content type, and
`_status` when the type has drafts. An entry created in the console arrives in
the same shape. [What a message carries](#what-a-message-carries) describes
each field.

**5. Read the status again.**

<div class="paths">
<div data-path="console">

Choose **Refresh**. The badge reads **Publishing**, with **NATS JetStream**
beside it. **Published** has grown. In **Connection**, **Connected** reads
**Yes**, **Target** reads `nats://nats.internal:4222`, and **Last publish**
gives the time of the message.

![The Message broker page publishing to NATS JetStream. The badge reads Publishing, the refused, nowhere-to-send, waiting and lost counters show 0, and the Connection table shows Connected Yes, Target nats://nats.internal:4222 and TLS Off.](images/message-broker-events-publishing.png)

</div>
<div data-path="api">

Send the request of step 1 again:

```json
{"backend":"nats","connected":true,"degraded":false,"target":"nats://nats.internal:4222","tls":false,"published":264,"failed":0,"dropped":0,"last_publish_at":"2026-12-18T08:27:21.81Z","outbox":{"enabled":true,"available":true,"pending":0,"dead":0,"oldest_pending_age_seconds":0}}
```

`backend` is `nats`, `target` is your server, `published` has grown, and
`last_publish_at` is the time of the message.

</div>
</div>

## What a message carries

Each message is the content event as JSON:

| Field | Value |
|---|---|
| `event_id` | A UUID for this event. A retry sends the same value. |
| `type` | `after_create`, `after_update` or `after_delete` |
| `schema` | The content type |
| `data` | The entry's fields. On `after_delete`, the fields it had when deleted. |
| `old_data` | On `after_update`, the field values before the change |
| `record_id` | The entry's id |
| `tenant_id` | The owning tenant's slug |
| `instance_id` | The instance that raised the event |
| `timestamp` | RFC 3339 time of the event |
| `source` | Where the event came from, such as `engine` |

The `event_id` also travels as a transport header. A consumer can then
deduplicate without decoding the body:

- **NATS:** the `Nats-Msg-Id` and `event_id` headers. JetStream also
  deduplicates on `Nats-Msg-Id` within the stream's duplicate window.
- **Kafka:** an `event_id` record header.
- **RabbitMQ:** the AMQP `message_id` property and an `event_id` header.

A payload over 1 MiB is refused before it reaches the broker.

## Subscribe to the right topics

Topics are named by tenant, content type and event:

```text
lyeve.tenant.{tenant_id}.{schema}.{event_type}
```

An event that carries no tenant goes to `lyeve.{schema}.{event_type}`.

| Backend | Where an event goes | Subscribe to one tenant |
|---|---|---|
| NATS | Subject `lyeve.tenant.{tenant_id}.{schema}.{event_type}` on the JetStream stream | `lyeve.tenant.acme.>` |
| Kafka | Topic `{KAFKA_TOPIC_PREFIX}lyeve.tenant.{tenant_id}.{schema}.{event_type}`. With the default prefix that is `lyeve.lyeve.tenant.acme.product.after_create`. | the prefixed topics |
| RabbitMQ | Durable topic exchange `lyeve.events`, routing key `lyeve.tenant.{tenant_id}.{schema}.{event_type}` | bind a queue with `lyeve.tenant.acme.#` |

On RabbitMQ, a message no queue accepts goes to the `lyeve.events.dead`
exchange and the `lyeve.events.dlq` queue. That queue keeps messages for 7 days
and holds at most 10,000.

:::caution
The broker does not enforce tenant isolation. Each consumer filters and
authorizes by the tenant segment of the topic. See [Tenants](tenants.md).
:::

## Check the connection

`GET /api/admin/messagebroker/status` reports the backend and how publishing
has gone since the process started. It needs the `super_admin` role. The
counters cover the whole instance, not one tenant.

<details>
<summary>A status answer and its fields</summary>

```json
{
  "backend": "nats",
  "connected": true,
  "degraded": false,
  "target": "nats://nats.internal:4222",
  "tls": false,
  "published": 264,
  "failed": 0,
  "dropped": 0,
  "last_publish_at": "2026-12-18T08:27:21.81Z",
  "outbox": {
    "enabled": true,
    "available": true,
    "pending": 0,
    "dead": 0,
    "oldest_pending_age_seconds": 0
  }
}
```

| Field | Meaning |
|---|---|
| `backend` | `nats`, `kafka`, `rabbitmq`, or empty or `noop` when nothing is configured |
| `connected` | For Kafka, whether a broker answered within two seconds of this read. For NATS and RabbitMQ, whether a publisher is set up, which reads `true` with no broker too. |
| `degraded` | The license no longer carries `messagebroker`, so events are dropped on purpose |
| `target` | Where events go, with credentials removed. Absent when the URL or broker list is not set. |
| `stream`, `topic_prefix` | The NATS stream or the Kafka topic prefix, present only when `NATS_STREAM` or `KAFKA_TOPIC_PREFIX` is set |
| `tls` | Whether TLS is on |
| `published`, `failed`, `dropped` | Events the backend accepted, attempts it refused, and events with nowhere to go |
| `last_publish_at`, `last_error` | The last publish, and the last refusal with its topic, error and time |
| `outbox.enabled`, `outbox.available` | Whether events are recorded before they are published, and whether the counts below could be read |
| `outbox.pending`, `outbox.dead` | Events waiting to be sent, and events that ran out of attempts |
| `outbox.oldest_pending_at`, `outbox.oldest_pending_age_seconds` | How long the oldest waiting event has waited |

A caller without `super_admin` gets `403`.

</details>

## Troubleshooting

- **`pending` grows while `published` stands still.** The broker is down or
  refusing events. Read `last_error`.
- **`published` grows but no consumer sees anything.** `backend` is empty or
  `noop`, so events are discarded. Set `EVENT_BUS`.
- **`dropped` grows.** The license lapsed (`degraded` is `true`), or an event
  could not be recorded for sending.
- **The feature does not start after setting `EVENT_BUS`.** The startup log
  names the reason, and the rest of the instance runs. The usual causes:
  - The value is not `noop`, `nats`, `kafka` or `rabbitmq`.
  - The backend could not be reached.
  - A setting is missing, such as half of `NATS_USER` and `NATS_PASSWORD`, or
    the SASL credentials for the chosen mechanism.
- **A broker on a private certificate fails to connect.** Set the backend's
  `*_TLS_CA_FILE` to the CA that signed it.

## Use it in flows

Two flow pieces use the same connection. Each works under the flow's tenant,
so its subjects start with `lyeve.tenant.{tenant}.`:

- The **Publish a message** node (`messagebroker.publish`) sends one message
  with a subject, a payload, optional headers and an optional partition key.
  The payload is capped at 1 MiB. With no broker configured the run fails.
- The **Message received** trigger (`messagebroker.message`) starts a flow when
  a message arrives on a subject pattern such as `orders.>`. Without a `group`,
  every replica runs every message. With a `group`, the replicas share the
  messages and each one runs once.

See [Flows](flows.md).

## Settings

Each setting is read from the environment first, then the configuration file,
then a value a super admin saved with `PUT /api/admin/config` or in
**Settings > Configuration**. A save is accepted only for a key that neither
the environment nor the file sets, unless `LYEVE_OVERRIDABLE` lists it. A save
in which every key is set that way answers `409`.

After a save, every feature reloads its settings. The broker reconnects only
when its own settings changed, and a failed reconnect keeps the old
connection. Only the settings for the selected backend apply.

<details>
<summary>Every setting</summary>

| Variable | What it does | Default |
|---|---|---|
| `EVENT_BUS` | `noop`, `nats`, `kafka` or `rabbitmq`. Empty or `noop` discards events. | `noop` |
| `NATS_URL` | NATS server URL | `nats://127.0.0.1:4222` |
| `NATS_STREAM` | JetStream stream, created with subjects `lyeve.>` if it does not exist | `LYEVE_EVENTS` |
| `NATS_TOKEN` | Static auth token | none |
| `NATS_USER`, `NATS_PASSWORD` | User and password. Set both or neither. | none |
| `NATS_NKEY_SEED_FILE` | Path to an NKey seed file | none |
| `NATS_CREDS_FILE` | Path to a JWT credentials file | none |
| `KAFKA_BROKERS` | Comma-separated broker list | `localhost:9092` |
| `KAFKA_TOPIC_PREFIX` | Prefix added in front of every topic name | `lyeve.` |
| `KAFKA_REQUIRED_ACKS` | Leave it at `all`. `none` and `leader` stop the feature from starting, because the idempotent producer needs `all`. | `all` |
| `KAFKA_SASL_MECHANISM` | `plain`, `scram-sha-256` or `scram-sha-512`. Empty means no SASL. | none |
| `KAFKA_SASL_USER`, `KAFKA_SASL_PASSWORD` | SASL credentials, required when a mechanism is set | none |
| `RABBITMQ_URL` | AMQP URL. A URL with the default `guest` user is refused. | required for `rabbitmq` |
| `NATS_TLS`, `KAFKA_TLS`, `RABBITMQ_TLS` | TLS for that backend, at least TLS 1.2. `false` turns it off, and a value that is not a boolean keeps it on. | `true` |
| `NATS_TLS_CA_FILE`, `KAFKA_TLS_CA_FILE`, `RABBITMQ_TLS_CA_FILE` | PEM file with the CA that signed the broker's certificate. When set, only that CA is trusted. | system roots |

When more than one NATS credential is set, one wins. The order is the
credentials file, the NKey seed file, the token, the user and password, then
credentials in the URL.

</details>

Certificate verification is never skipped. A CA file that cannot be read is
logged and ignored, and the system roots verify the broker instead. A broker on
a private certificate then fails to connect.

If you set `LYEVE_PLUGINS` to choose which features start, include
`messagebroker`. See [Licensing and tiers](../concepts/licensing-and-tiers.md).

The broker is for your systems. LyEve replicas stay in step with each other
whether or not one is configured. See [Scaling](../scaling/index.md).

:::note
Deleting a tenant deletes its waiting events. An erasure request deletes the
waiting events that mention the person.
:::

## Related

- [Webhooks](webhooks.md): signed HTTP calls for the same changes.
- [Event replay](event-replay.md): publish a past window again.
- [Flows](flows.md): publish or receive broker messages in a flow.
- [Tenants](tenants.md): what the tenant segment of a topic means.
