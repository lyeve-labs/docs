---
title: Stateless mode
description: "Run the engine with no database as a webhook relay. Declare its flows, webhooks and API keys in the configuration file."
sidebar:
  order: 14
covers:
  api:
    - "GET /api/admin/entitlements"
    - "GET /api/admin/flows"
    - "GET /api/admin/flows/runs"
    - "GET /api/admin/flows/runs/{run_id}"
    - "GET /api/admin/mode"
    - "GET /api/admin/plugins/running"
    - "GET /api/admin/plugins/status"
    - "GET /api/admin/webhooks"
    - "GET /api/admin/webhooks/deliveries"
    - "GET /readyz"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with up to twenty flows and 25 outbound webhooks. A license
> with the `flow-pro` feature adds webhook triggers, custom paths, nodes that call out and more
> flows. The `webhook-pro` feature adds more webhooks, payload templates, filters and retry
> settings. See [pricing](https://lyeve.com/pricing/).

`LYEVE_MODE=stateless` starts the engine with no database at all. It receives webhooks,
reshapes them with a flow and passes them on, all in one container. There is no database to run
or pay for. Everything the engine would keep in a database comes from the configuration file.

A *flow* is a chain of steps that starts on a trigger, such as a signed request or a schedule. An
*outbound webhook* is a URL the engine posts events to, signed with a secret you share with its
owner.

:::tip[Best for]
- **A webhook relay.** Receive a signed webhook from one system, check its signature, and
  forward a reshaped payload to another, such as your CRM.
- **An API on the edge of your network** that answers from flows and calls other systems, with
  nothing to back up.
- **Disposable environments** built from one file in your repository.
:::

:::caution[What you give up]
- **Nothing survives a restart.** Run history, pending webhook retries and recent deliveries
  live in memory. A retry still pending when the container stops is lost, and the count is
  logged at shutdown.
- **Nothing is metered.** Usage is not counted, and an API key has no monthly limit.
- **One tenant.** Every request runs as the `default` tenant.
- **No LyEve Console.** There is no sign-in and no Admin API listener. You read status through
  the API with a key declared in the file.
- **Only features that need no database start:** flows, webhooks, idempotent requests, request
  profiling and concurrency tuning (`flow`, `webhook`, `idempotency`, `profiler` and
  `goroutine-engine` in `LYEVE_PLUGINS`). `GET /api/admin/plugins/status` lists the rest as
  needing a database.
- **Replicas do not coordinate on their own.** Without Redis each one fires every cron flow
  unless you turn it off. See [Several replicas](#several-replicas).
:::

## Start it

These steps start a relay. It receives a signed `invoice.paid` event from a billing system and
forwards it to a CRM. The example uses a webhook trigger and the `webhook.deliver` node, which
need the `flow-pro` feature. Its `max_retries` setting needs `webhook-pro`.

1. Create an API key and its hash. You send the key with every status request, and the file
   holds only its hash:

   ```bash
   KEY=$(openssl rand -hex 32)
   printf %s "$KEY" | sha256sum
   ```

   The key stays in `$KEY` for the later steps. Save a copy somewhere safe, because the engine
   never shows it. The second command prints the hash, 64 hex characters followed by ` -`:

   ```text
   9b7a6304...  -
   ```

2. Save this file as `lyeve.yaml`. Replace `<hex SHA-256 of the key>` with the 64 characters
   from step 1, and the `url` with your CRM's webhook address:

   ```yaml
   api_keys:
     - name: operator
       sha256: <hex SHA-256 of the key>
       roles: [super_admin]

   flow_variables:
     - key: billing_secret
       value: ${BILLING_WEBHOOK_SECRET}
       secret: true

   webhooks:
     - name: crm
       url: https://crm.example.com/hooks/lyeve
       secret: ${CRM_WEBHOOK_SECRET}
       max_retries: 0

   flows:
     - slug: billing-relay
       name: Billing to CRM
       trigger:
         type: trigger.webhook
         config: {secret: "{{ vars.billing_secret }}"}
       nodes:
         - {id: send, type: webhook.deliver, config: {webhook: crm, event: invoice.paid, payload: "{{ trigger.body }}", wait: true}}
         - {id: check, type: control.condition, config: {expression: "input.status == 'failed'"}}
         - {id: fail, type: control.fail, config: {message: crm unavailable, status: 502}}
         - {id: ok, type: response, config: {status: 202}}
       edges:
         - {from: send, to: check}
         - {from: check, from_port: "true", to: fail}
         - {from: check, from_port: "false", to: ok}
   ```

   The flow posts each event to the `crm` webhook and waits for the answer. It answers the
   sender `202` when the CRM accepts the event, and `502` when it does not. Each section is
   described under [The configuration file](#the-configuration-file).

3. Set the two secrets, then start the engine from the directory that holds `lyeve.yaml`:

   ```bash
   export BILLING_WEBHOOK_SECRET='<secret you share with the billing system>'
   export CRM_WEBHOOK_SECRET='<secret you share with the CRM>'
   docker run -p 3002:3002 \
     -e LYEVE_MODE=stateless \
     -e LYEVE_CONFIG=/etc/lyeve/lyeve.yaml \
     -e RATE_LIMIT_RPS=100 -e SECURE_COOKIE=true \
     -e LYEVE_LICENSE_KEY=<your-license-key> \
     -e BILLING_WEBHOOK_SECRET -e CRM_WEBHOOK_SECRET \
     -v ./lyeve.yaml:/etc/lyeve/lyeve.yaml:ro \
     ghcr.io/lyeve-labs/lyeve-core
   ```

   `-e NAME` with no value passes the variable from your shell. The billing system signs each
   event with `BILLING_WEBHOOK_SECRET`. The engine signs each delivery to the CRM with
   `CRM_WEBHOOK_SECRET`. Leave out `LYEVE_LICENSE_KEY` to run on the free tier.

   `RATE_LIMIT_RPS` and `SECURE_COOKIE=true` are required in production. `SECURE_COOKIE=true`
   redirects a plain HTTP request to HTTPS, so production runs behind a proxy that terminates
   TLS and sends `X-Forwarded-Proto: https`. Set `TRUSTED_PROXIES` to the proxy's address so
   only the proxy can claim HTTPS. To try the steps on your own machine over plain HTTP, replace
   those two settings with `-e APP_ENV=development`.

4. Check that the engine runs in stateless mode:

   ```bash
   curl -s http://localhost:3002/api/admin/mode -H "X-API-Key: $KEY"
   ```

   ```json
   {"mode":"stateless","database":false,"metered":false,"tenant":"default","api_keys":[{"name":"operator","roles":["super_admin"],"scopes":[]}]}
   ```

   In production, a plain HTTP request gets a `301` to the `https://` address instead.

5. Find the relay's inbound URL:

   ```bash
   curl -s http://localhost:3002/api/admin/flows -H "X-API-Key: $KEY"
   ```

   ```json
   {"data":[{"id":"24762e99-089b-5113-914d-a5e7e9239bd4","slug":"billing-relay","status":"active","trigger_type":"trigger.webhook","hook_url":"/api/v1/flows/hooks/24762e99-089b-5113-914d-a5e7e9239bd4"}],"total_count":1}
   ```

   The response also carries each flow's name, version, trigger settings and times. `status` is
   `active` when the flow runs. The billing system posts to your engine's public address
   followed by `hook_url`.

6. Send a test event, signed the way the billing system signs it. Replace `<hook_url>` with the
   `hook_url` from step 5:

   ```bash
   BODY='{"type":"invoice.paid","data":{"id":"in_123","amount_paid":4200}}'
   SIG=$(printf %s "$BODY" | openssl dgst -sha256 -hmac "$BILLING_WEBHOOK_SECRET" | sed 's/^.*= //')
   curl -s -i -X POST "http://localhost:3002<hook_url>" \
     -H 'Content-Type: application/json' -H "X-Flow-Signature: sha256=$SIG" -d "$BODY"
   ```

   With the example address, which does not exist, the delivery fails and the relay answers:

   ```text
   HTTP/1.1 502 Bad Gateway

   {"error":"crm unavailable"}
   ```

   With your CRM's address, the relay answers `202`. A request without a valid signature gets
   `401` with `{"code":"unauthorized","error":"invalid signature"}`, and the flow does not run.

7. Read the run:

   ```bash
   curl -s "http://localhost:3002/api/admin/flows/runs?flow=billing-relay" -H "X-API-Key: $KEY"
   ```

   ```json
   {"data":[{"id":"1ccd4d76-820b-481a-96ea-744da596c99d","flow_id":"24762e99-089b-5113-914d-a5e7e9239bd4","status":"failed","error":"crm unavailable","duration_ms":43}],"total_count":1}
   ```

   Each run also carries the request it received and its start and finish times.
   `GET /api/admin/flows/runs/{run_id}`, with the run's `id`, adds every step.

At start the engine refuses settings that need a database: `DATABASE_URL` or
`DATABASE_REPLICA_URL` set, or `MULTI_TENANT` or `LYEVE_SETUP_MODE` set to `true`. It logs the
reason and exits. It also refuses a `*` in `CORS_ORIGINS`. `JWT_SECRET` and `ENCRYPTION_KEY`
are not needed. Production is `APP_ENV` unset or `production`.

## The configuration file

A `${NAME}` in a value is replaced from the environment when the engine starts, so secrets stay
out of the file. The sections compose through `$include` and `conf.d` like every other setting.
See [Configuration](../reference/configuration.md#the-yaml-file).

### API keys

Each entry in `api_keys` declares one key by the hex SHA-256 of its value, never the value. The
hash is unsalted, so generate each key at random, as in step 1. Keep the file as private as the
keys.

A key carries `roles` or `scopes`, not both:

- `roles` takes `admin` or `super_admin`. Either one reaches the admin routes.
- `scopes` takes entries such as `flows:write`, which limits the key to one resource and action
  on every route.

`expires_at`, an RFC 3339 time such as `2027-01-01T00:00:00Z`, is optional. A request sends the
key in the `X-API-Key` header.

### Flows

Each entry in `flows` is a flow definition in the shape the flow import takes. The
[flow definition format](../reference/flow-definition.md) describes it. Each entry in
`flow_variables` is a variable the flows read as `{{ vars.<key> }}`. Mark a signing secret
with `secret: true`.

Every declared flow is active from boot. Its id is derived from its slug, so its `hook_url` is
the same on every replica and after a restart.

A declared flow does not run when it breaks one of these rules:

- The definition validates.
- It uses a `flow-pro` element only with that feature.
- There are at most twenty flows without `flow-pro`.
- No slug or custom path is declared twice.

The engine logs the reason. Depending on the rule, the flow is listed with status `disabled`, or
no declared flow starts until you fix the file. Without `flow-pro`, the example above logs:

```text
flow: a declared flow does not validate and is disabled
```

A webhook trigger checks `X-Flow-Signature`, the hex HMAC-SHA256 of the raw body with the
trigger's secret, with or without a `sha256=` prefix. A sender that also sends
`X-Flow-Timestamp`, the Unix time in seconds, signs the timestamp, a period and the body. Stripe
and GitHub sign with headers of their own, which this trigger does not read.

### Webhooks

Each entry in `webhooks` is an outbound webhook. A failed delivery is retried from memory with
increasing delays, up to `max_retries` times (5 when unset). A retry sends the same payload,
signed again with a fresh timestamp. When its retries are spent, the engine publishes
`webhook.delivery_failed`. Incoming webhooks are not served in this mode. A flow's webhook
trigger is the inbound side of a relay.

`max_retries`, `retry_delay_seconds`, `payload_template`, `field_filters` and `jsonpath_filter`
need the `webhook-pro` feature. Without it the engine ignores them, logs a warning, and retries
5 times. It also loads only the first 25 declared webhooks, and logs a warning naming each one
it leaves out.

## Durable delivery without a database

Set `max_retries: 0` on a webhook and deliver to it with `wait: true`, as the example does. This
needs the `webhook-pro` feature, because without it `max_retries` is ignored and the webhook
retries 5 times.

Nothing is queued. The flow gets the downstream failure and answers the sender with an error
status, so the sender retries. A sender that retries failed webhooks keeps the durable queue for
you. A sender that does not retry needs `max_retries` above zero, and accepts that a retry
pending at a restart is lost.

## Several replicas

Webhook and HTTP triggers are served on every replica. Cron flows need one replica to fire them,
and there are two ways to get that.

**With Redis.** Point every replica at the same Redis with `REDIS_URL`. The replicas hold a lease
there, and one at a time fires the cron flows. A replica that shuts down hands the schedule over
on the next tick, within 30 seconds. One that dies hands it over when its lease expires, within
about two minutes. A replica that cannot reach Redis fires nothing rather than risk firing
twice. Replicas compete only with those declaring the same cron flows on the same schedules, so
two relays can share one Redis. The same Redis also shares flow response caches and rate limits
between replicas.

**Without Redis.** Nothing picks a replica, and each fires every cron flow. Set
`FLOW_CRON_ENABLED=false` on all replicas but one:

```bash
docker run ... -e FLOW_CRON_ENABLED=false ghcr.io/lyeve-labs/lyeve-core
```

If that one replica stops, cron stops until you move the setting.

`FLOW_CRON_ENABLED=false` also keeps a replica out of the Redis lease. Unset means on, so a
single replica needs nothing. A value that is not `true` or `false` stops flows rather than
leaving cron on. `GET /api/admin/flows` shows `fires_on_this_replica` on each cron flow.

## Read status

The engine serves no sign-in or setup route in this mode, so the console cannot sign in. You
read status with the engine API, with a key holding `admin` or `super_admin`:

| Route | What it returns |
|---|---|
| `GET /api/admin/mode` | The mode, `database: false`, `metered: false`, the tenant and the declared keys without their hashes |
| `GET /api/admin/plugins/status` | Which features run and which need a database |
| `GET /api/admin/entitlements` | The license in force |
| `GET /api/admin/flows` | The declared flows with their webhook URLs and paths |
| `GET /api/admin/flows/runs` | The latest runs, newest first (`?flow=<slug>`, `?status=`) |
| `GET /api/admin/flows/runs/{run_id}` | One run with its steps |
| `GET /api/admin/webhooks` | The declared webhooks, without secrets, and the retry queue |
| `GET /api/admin/webhooks/deliveries` | The latest deliveries (`?webhook=<name>`) |

`GET /api/admin/plugins/running` also answers a narrower key: one with a scope that covers
`plugins:read`. It lists the running features by name, without reasons or errors. A key with
only that scope gets `403` from `GET /api/admin/mode`.

`GET /readyz` answers `200` once the features have started.

## License

A license works as on any install. A signed token is verified offline. A license key is
exchanged with the license server and cached in `LYEVE_LICENSE_CACHE_DIR`. Renewing through the
admin API is not available in this mode, so set the key in the environment.

## Related

- [Flows](../features/flows.md): what a flow can do, and the free and `flow-pro` limits.
- [Webhooks](../features/webhooks.md): outbound deliveries and their signatures.
- [Choose where to run LyEve](index.md): the other ways to run the engine.
