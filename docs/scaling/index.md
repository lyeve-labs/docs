---
title: Scale and tune
description: Decide when one replica is enough and run several behind a load balancer. Tune the connection pool, caching, load shedding, shutdown and tracing.
covers:
  api: ["GET /api/admin/cluster/instances", "GET /api/admin/pool/health"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

One replica on a well-sized database serves a lot of traffic. This page helps
you decide when that stops being true, what more than one replica needs, and
which settings to tune first.

| If you want to | Read |
|---|---|
| Know whether one replica is enough | [When one replica is enough](#when-one-replica-is-enough) |
| Run several replicas behind a load balancer | [Run more than one replica](#run-more-than-one-replica) |
| Send some reads to a read replica | [Read replicas](#read-replicas) |
| Stop requests waiting for database connections | [Size the connection pool](#size-the-connection-pool) |
| Answer repeated reads without the database | [Caching](#caching) |
| Fail fast instead of slowing down under overload | [Shed load before the database does](#shed-load-before-the-database-does) |
| Deploy without dropping requests | [Shutdown and rolling deploys](#shutdown-and-rolling-deploys) |
| Keep tracing from becoming the bottleneck | [Tracing under load](#tracing-under-load) |

Every setting below is an environment variable. The full list is in
[configuration](../reference/configuration.md).

Four settings can also change while the engine runs, on every replica at
once: the CPU threads, the soft memory limit, the GC target and the database
pool. [Runtime settings](../features/runtime-settings.md) covers them in
full. To start from a preset in the console:

1. Open **Observability**, then the **Goroutine engine** tab, and scroll to
   **Runtime and scaling**.
2. Under **Start from**, pick a preset. The fields below it fill in.
   - **One server** suits one large server. With a soft memory limit, it
     sets the GC target to 200%, so the collector runs half as often.
   - **Replicas** suits several replicas. It gives each replica its share
     of the database's connection limit.
3. Select **Save settings**. Nothing changes until you save.

## When one replica is enough

One replica is enough while it keeps up and you can accept a short outage when
it restarts. Watch three numbers:

- **Request latency.** The p95 per endpoint, from
  [request profiling](../features/request-profiling.md) or
  [metrics export](../features/metrics-export.md).
- **Pool waits.** `wait_count` on the pool health answer, below. Waits that
  keep growing mean requests queue for a database connection.
- **CPU and memory** of the replica's container.

If latency rises with traffic while the pool has free connections, the
replica is the limit: add a replica. If requests wait for connections, raise
the pool first. If the database itself is saturated, move to a bigger database, because more
replicas only add more connections. A [read replica](#read-replicas) takes
only a few reads off it.

## Run more than one replica

Run several replicas behind a load balancer, each connected to the same
database. They share the database and nothing else by default, so a deployment
of more than one replica needs three things:

1. **The same signing key on every replica.** Each replica creates a key on
   first boot at `JWT_KEY_PATH` (default `/var/lib/lyeve/jwt_key.json`). A
   token signed by one replica fails on another, so mount one key file on
   all of them. See
   [Kubernetes](../deploy/kubernetes.md#the-signing-key).
2. **One Redis for all of them.** Set `CACHE_DRIVER=redis`,
   `RATE_LIMIT_BACKEND=redis`, and `REALTIME_BACKEND=redis` where realtime is
   used, with `REDIS_URL` pointing at one Redis. The Redis cache, rate limit
   and idempotency store are included free on every install.
3. **Media in a bucket.** Uploads on local disk stay on one replica. Use
   [object storage](../features/object-storage.md).

Set `LYEVE_SETUP_TOKEN` too if no account exists yet. It is the secret that
creates the first account, at least 16 characters long. Without it, each
replica prints a setup token of its own, and setup works only on the replica
whose token you present.

### What is per replica and what is shared

![A load balancer spreads requests over three engine replicas. They share the database, Redis for sessions, caches and limits, and object storage for media.](images/replicas.svg)

| State | Across replicas |
|---|---|
| Token signing key | Per replica unless every replica has the same key file. |
| Sessions, sign-in lockouts and two-factor limits | Per replica unless `CACHE_DRIVER=redis` and `REDIS_URL` are set. Per replica, a refresh that reaches another replica answers `401` and signs the user out, N replicas admit N times the failed sign-in and two-factor limits, and a restart lifts a lockout. With Redis, replicas share one limit, a restart keeps a lockout, and a sign-in is refused while Redis cannot be read. The boot log's `refresh token store` line says which applies. |
| Response cache | Per replica unless `CACHE_DRIVER=redis`. See [caching](../features/caching.md). |
| Idempotency keys | Per replica unless `REDIS_URL` reaches a Redis at start. See [idempotent requests](../features/idempotent-requests.md). |
| Per-IP rate limit | Per replica unless `RATE_LIMIT_BACKEND=redis`, which counts in Redis at `RATE_LIMIT_REDIS_URL`, or `REDIS_URL` when that is unset. Per replica, N replicas admit N times the limit. See [rate limiting](../features/rate-limiting.md). |
| Realtime fan-out | Per replica unless `REALTIME_BACKEND=redis`, which relays events through `REALTIME_REDIS_URL`, or `REDIS_URL` when that is unset. Per replica, a client hears only what its own replica published. The `Last-Event-ID` resume buffer stays per replica. See [realtime](../features/realtime.md). |
| Uploaded media | Per replica on local disk. Use a bucket in [object storage](../features/object-storage.md). |
| Schema changes | Shared. Every replica sees a schema change within about a second. |
| Permission, content and query caches | Shared within about a second with [replication](../features/replication.md), which needs a license with the `cluster` feature. Without it a change reaches other replicas when their cache entries expire. |
| License renewals | Shared. A renewal is stored in the database, and a replica that starts later applies it at boot. A newer key in `LYEVE_LICENSE_KEY` wins. |
| Scheduled jobs | One replica runs the schedule at a time. With [replication](../features/replication.md), a job saved on any replica reaches the schedule within about a second. Without it, a job saved on another replica waits until a job is saved on the replica running the schedule, or that replica restarts. |
| Webhook retries, scheduled publishing, synthetic probes and data export schedules | Each run happens on one replica. |
| Message broker relay | One replica publishes at a time. Delivery is at least once, so deduplicate on `event_id`. See [message broker events](../features/message-broker-events.md). |
| Profiler, logs held in memory, concurrency settings | Per replica. Each replica answers for itself. |

### Migrations and schema changes

Each replica applies pending migrations when it boots, under a database lock,
so replicas that start together apply each migration once. A schema change can
be saved on any replica. A save that meets another replica's change to the
same content type answers `503` with `Retry-After: 1`, and succeeds when retried.

### Name and see the replicas

Set `INSTANCE_ID` to name a replica in logs, traces and the replica list.
Unset, it is the hostname and the process id. With
[replication](../features/replication.md),
`GET /api/admin/cluster/instances` lists the running replicas for a super
admin.

To send content events to other systems, use
[message broker events](../features/message-broker-events.md). Replicas do not
need it to stay in step with each other.

## Read replicas

Set `DATABASE_REPLICA_URL` to a read replica of your database. The instance
sends only a few reads that tolerate lag to the replica, such as the entry
counts and last change times the dashboard shows. Everything else goes to the
primary, content types and content reads included.

`DATABASE_REPLICA_MAX_CONNS` caps the replica's pool (default `30`). A
replica connection is closed after an hour, or after five minutes idle,
whatever the primary's pool settings say. If the replica cannot be reached at
boot, the instance logs a warning and reads from the primary.

For database high availability, use your database's own tooling: Patroni for
PostgreSQL, InnoDB Cluster for MySQL, or Always On availability groups for SQL
Server. Point `DATABASE_URL` at the address that follows the primary.

## Size the connection pool

The connection pool is what most deployments tune first.

| Variable | What it does | Default |
|---|---|---|
| `DATABASE_MAX_CONNECTIONS` | Ceiling on open connections to the primary. | `25` |
| `DB_POOL_MIN_CONNS` | Connections opened at boot, so the first requests skip the handshake. They close when idle like any other. | `2` |
| `DB_CONN_MAX_LIFETIME` | Age at which a connection is retired. | `1h` |
| `DB_POOL_HEALTH_CHECK_PERIOD` | Idle time before a connection is closed. | `30s` |
| `DB_CONN_MAX_IDLE_TIME` | Idle time before a connection is closed, used only when `DB_POOL_HEALTH_CHECK_PERIOD` is `0s`. | `5m` |
| `DATABASE_REPLICA_MAX_CONNS` | Ceiling for the read replica. | `30` |

Durations are written like `90s`, `15m` or `2h`. A value that does not parse
stops the boot with a message naming the variable.

The defaults are conservative. A busy Content API usually wants
`DATABASE_MAX_CONNECTIONS` raised well past 25. If traffic comes in bursts with
quiet gaps, raise `DB_POOL_HEALTH_CHECK_PERIOD` so idle connections stay open
between bursts. Keep `DATABASE_MAX_CONNECTIONS` times the number of replicas
under the database's own connection limit.
[Runtime settings](../features/runtime-settings.md) recommends a pool per
replica from the database's connection limit, its cores and the number of
replicas, and can change it without a restart.

### Watching the pool

`GET /api/admin/pool/health` answers a snapshot of the pool, taken every 30
seconds. It needs an admin or super admin account. An admin without
`super_admin` gets the counts and `healthy` only: `errors`, `slow_queries`
and `per_tenant` are left out of its answer.

1. Sign in on the Admin API, port 3001, with your admin account. `TOKEN`
   then holds a session token, which lasts 15 minutes by default.

   ```bash
   TOKEN=$(curl -s http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com", "password": "your-password"}' | jq -r .token)
   ```

2. Ask for the pool's health:

   ```bash
   curl http://localhost:3001/api/admin/pool/health \
     -H "Authorization: Bearer $TOKEN"
   ```

The answer looks like this:

```json
{"engine":"postgres","healthy":true,"latency_ms":0.114,"open_connections":3,"in_use":1,"idle":2,"max_open_connections":25,"wait_count":31,"wait_duration_ms":70.582,"max_idle_closed":0,"max_lifetime_closed":0,"stmt_cache_max_size":100,"slow_queries":{"top_by_max_duration":null,"top_by_avg_duration":null,"tracked_shapes":0},"utilization":0.04,"utilization_warning":false}
```

The fields to watch:

- `healthy` is `false` when the database does not answer a ping or a
  threshold below is crossed. An `errors` list appears when the check
  finds a problem, and names it.
- `wait_count` counts requests that waited for a free connection since the
  replica started, and `wait_duration_ms` is their total wait.
- `utilization` is `in_use` divided by `max_open_connections`.
  `utilization_warning` turns on above `0.8`, whatever the thresholds say.
- `slow_queries` lists the slowest statement shapes the pool has seen,
  ranked by maximum and by average duration. It is empty until one is
  recorded.

Three thresholds decide when it reports the pool as unhealthy:

| Variable | What it does | Default |
|---|---|---|
| `POOL_HEALTH_MAX_LATENCY` | Slowest ping still counted as healthy. Read from the environment only. | `1s` |
| `POOL_HEALTH_MIN_IDLE` | Idle connections below which the pool is unhealthy. Read from the environment only. | `1` |
| `POOL_HEALTH_MAX_UTIL` | Utilization above which the pool is unhealthy, greater than `0` and at most `1`. Read from the environment only. | `0.9` |

An out-of-range value is discarded and the default applies, with no message.
`POOL_HEALTH_MAX_UTIL` takes a ratio such as `0.8`, not a percentage.

### An external pooler

To put PgBouncer or ProxySQL in front of the database, point `DATABASE_URL` at
the pooler and size the pooler in its own configuration.

:::caution
`CONNECTION_POOLER`, `POOL_MAX_CLIENT_CONN`, `POOL_DEFAULT_POOL_SIZE`,
`POOL_RESERVE_POOL_SIZE` and `POOL_TENANT_SIZES` change nothing about how
the instance connects, and it does not configure the pooler. Two of them
are only reported:

- The console shows `CONNECTION_POOLER` as **Connection pooler** under
  **Runtime and scaling**.
- With `CONNECTION_POOLER` set, the pool health answer carries `per_tenant`.
  It shows each `POOL_TENANT_SIZES` entry's `pool_size` as
  `configured_pool_size`, beside a `default` entry of `20`.

Invalid JSON in `POOL_TENANT_SIZES` prints a warning at boot when
`CONNECTION_POOLER` is set to anything other than `none`.
:::

## Caching

[Caching](../features/caching.md) is included free on every install, Redis
included. With no settings it caches in each replica's memory. Set
`CACHE_DRIVER=redis` and `REDIS_URL` to share one cache across replicas.
Entry lifetimes and failover between cache servers are on the caching page.

## Shed load before the database does

With no setting at all, a request that waits more than 5 seconds for a
database connection answers `503` with the code `DATABASE_BUSY` and
`Retry-After: 1`. The metric `lyeve_db_pool_acquire_refused_total` counts
these answers. Scheduled jobs and other background work wait as long as they
need.

Load shedding refuses sooner. It is off by default. Switched on, it answers a
fast `503` with `Retry-After: 1`, which the load balancer can route around,
instead of slowing down for everyone. The `X-Shedding-Reason` header names
the reason:

| `X-Shedding-Reason` | When |
|---|---|
| `global_concurrency` | `BACKPRESSURE_MAX_INFLIGHT` requests are already running. |
| `tenant_quota` | One tenant holds its whole share of those requests. |
| `database_wait` | Requests queue for a database connection, and this one waited 100 milliseconds for its own. The body carries the code `DATABASE_BUSY`. |

A pool that is full and keeps up is still served. For 30 seconds after a
replica's first request, only the first two reasons apply.

| Variable | What it does | Default |
|---|---|---|
| `BACKPRESSURE_ENABLED` | Switches load shedding on. | `false` |
| `BACKPRESSURE_MAX_INFLIGHT` | Concurrent requests allowed before shedding. | `200` |
| `BACKPRESSURE_TENANT_QUOTA_PCT` | Share of that budget any one tenant may hold, so one busy tenant cannot take it all. | `0.4` |

`BACKPRESSURE_POOL_PRESSURE_THRESHOLD` has no effect since engine 0.70.0, so
remove it. Probe paths are never shed. For the worker pools inside a replica, see
[concurrency tuning](../features/concurrency-tuning.md).

## Shutdown and rolling deploys

| Variable | What it does | Default |
|---|---|---|
| `PRESTOP_DRAIN_SECS` | Seconds `/readyz` answers `503` before shutdown starts, so the load balancer stops sending traffic first. | `5` |
| `GRACEFUL_SHUTDOWN_SECS` | Seconds in-flight requests get to finish. | `60` |
| `MEMORY_LIMIT_BYTES` | Memory ceiling the instance sizes itself against, used instead of the container's limit and the machine's memory. See [configuration](../reference/configuration.md#concurrency-and-resources). | the container's limit, or the machine's memory |

`PRESTOP_DRAIN_SECS` and `GRACEFUL_SHUTDOWN_SECS` decide whether a rolling
deploy drops requests. The drain has to outlast the load balancer's
health-check interval, and your platform's shutdown grace period has to cover
both. On Kubernetes that is `terminationGracePeriodSeconds`, which defaults to
30, so raise it past the 65 seconds the defaults need.

## Tracing under load

| Variable | What it does | Default |
|---|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OpenTelemetry collector to export traces to. | unset |
| `OTEL_EXPORTER_OTLP_INSECURE` | `true` sends to the collector without TLS. Any other value keeps TLS. | `false` |
| `TRACING_SAMPLING_RATE` | Share of traces kept, `0.0` to `1.0`. A value outside that range stops the boot. | `1.0` |
| `TRACING_TENANT_SAMPLING_RATES` | Per-tenant overrides as comma-separated `tenant=rate` pairs. A malformed pair stops the boot. | unset |

A trace holds a span for the request and one for each database query it runs.
A query's span carries the first 80 characters of its statement, never the
values sent with it.

The default keeps every trace. That suits one replica. Behind real traffic,
lower it, or the collector becomes the bottleneck. Metrics go out separately,
through [metrics export](../features/metrics-export.md).

## Tokens from other issuers

`TRUSTED_ISSUERS` lists external OIDC issuer base URLs, comma-separated, whose
tokens the Content API accepts. The instance fetches each issuer's keys from
`{issuer}/.well-known/jwks.json`.

`TRUSTED_ISSUER_POLICIES` gives each issuer an entry that names the tenant
its users act in and the roles they get. An issuer with no entry is never
tried, so its tokens are ignored.

Each user of an issuer gets an account of their own in that tenant, created
on their first request. The account keeps the address from the token only
when the token marks that address verified. When the tenant already holds an
account for that address, the token is refused and the request counts as
anonymous. A user of an issuer therefore never takes over an account the
tenant created. An account with the same address in another tenant does not
affect any of this.

## Related

- [Production checklist](../deploy/production-checklist.md): what to check
  before going live.
- [Kubernetes](../deploy/kubernetes.md): manifests, the signing key and
  probes.
- [Replication](../features/replication.md): keep replica caches in step.
- [Request profiling](../features/request-profiling.md): find what is slow
  before you scale.
