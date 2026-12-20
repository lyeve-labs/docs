---
title: Replication
description: Keep the caches of several replicas in step through the shared database, and see which replicas are running.
sidebar:
  order: 8
---

> **Requires** a license with the `cluster` feature. See [pricing](https://lyeve.com/pricing/).
>
> Beta. Keeping caches in step and the list of running replicas work. Known gaps:
>
> - The list of running replicas is read through the API only. LyEve Console has no screen
>   for it.
> - Replication carries cache flushes and control notices only. Sessions, sign-in lockouts, rate
>   limits and realtime events are shared between replicas only through Redis. See
>   [Scaling](../scaling/index.md).

A replica is one running copy of the engine. Several replicas can serve one
install behind a load balancer, all on the same database.

Each replica keeps permissions, content lists and license state in its own
memory. Without replication, two replicas on one database drift apart until
each cache expires: a permission rule saved on one is served stale by the
other. With replication on, a change made on one replica reaches the others in
about a second.

:::tip[Best for]
- **Changing a permission and having every replica enforce it at once.**
  Permission cache flushes reach every replica.
- **Publishing content behind a load balancer.** Content cache flushes reach
  every replica, so no replica serves the old version until its cache expires.
- **Seeing which replicas are alive.** The list shows each running replica
  with its last heartbeat.
:::

:::note[Use something else when]
- You run one replica. It does not need replication.
- You are planning a deployment of several replicas. Replication is one part
  of it, and [scale and tune](../scaling/index.md) lists everything replicas
  share, Redis included.
:::

## How it works

Replicas exchange short control messages through the database they already
share. They send a handful a minute, and never user traffic:

- permission cache flushes
- content cache flushes
- query cache flushes
- license renewals and removals
- tenant feature changes
- notices that other features send to their own copies on other replicas

Nothing else is needed: no Redis and no message broker, on PostgreSQL, MySQL
and SQL Server alike. Each replica looks for new messages every second.

A replica that loses the database for a while catches up on what it missed
once the database answers again. This works when the gap is under ten
minutes, because messages older than ten minutes are deleted.

A replica ignores every message stamped with its own name. Each replica
therefore needs a name of its own, set in `INSTANCE_ID` (see
[Settings](#settings)).

## Try it

LyEve Console v0.33.0 has no screen for the list of replicas, so the list
comes from the engine API. Before you start, you need:

- a license with the `cluster` feature.
- `curl` and a way to read the engine's log.

1. Start every replica against the same database. Give each replica its own
   `INSTANCE_ID`, such as its pod or container name. If you set
   `LYEVE_PLUGINS`, include `cluster` in it on each replica. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).

   Each replica that runs replication writes this line to its log at
   startup. `instance` is that replica's name:

   ```json
   {"time":"2026-12-17T14:34:32.740201749Z","level":"INFO","msg":"cluster transport wired - a cache, license or tenant feature change on one replica now reaches the others","instance":"547025e9fb57-1"}
   ```

2. To check the same thing in LyEve Console, open **Operations**, then
   **Plugins**, and select **Cluster mode**. **State** reads **Running** on
   the replica that answered the console.

3. Sign in as a super admin and keep the `token` from the answer in `TOKEN`,
   as [the quickstart](../getting-started/quickstart.md#3-sign-in) shows. The
   account you create at setup is a super admin.

4. List the running replicas:

   ```bash
   curl http://localhost:3001/api/admin/cluster/instances \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer has one entry per running replica, oldest first. This one
   came from an install with one replica:

   ```json
   {
     "count": 1,
     "instances": [
       {
         "instance_id": "547025e9fb57-1",
         "hostname": "547025e9fb57",
         "started_at": "2026-12-17T14:34:24.307278Z",
         "last_heartbeat": "2026-12-19T12:18:24.1127Z",
         "version": "v0.67.0",
         "listen_addr": "0.0.0.0:3002",
         "status": "running"
       }
     ]
   }
   ```

   - `count` is the number of entries in `instances`.
   - `instance_id` is the replica's name: `INSTANCE_ID`, or the hostname and
     process id when that is unset.
   - `hostname` is the machine or container the replica runs on.
   - `started_at` is when a replica with this `instance_id` first joined the
     list. A restart under the same name keeps the first time.
   - `last_heartbeat` is the last time the replica reported in.
   - `version` is the engine release the replica runs.
   - `listen_addr` is the address its API listens on, set by `API_LISTEN_ADDR`.
   - `status` is `running` for every listed replica.

5. Stop one replica cleanly, then list the replicas again. The stopped
   replica is gone from the list at once.

Each replica sends a heartbeat every five seconds. A replica stays on the list
while its last heartbeat is under fifteen seconds old. A replica that stops
without a clean shutdown leaves the list within fifteen seconds.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `INSTANCE_ID` | The name this replica shows in the list and stamps on the messages it sends. Give each replica its own value, such as the pod name. | hostname and process id |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| A replica is missing from the list | It has not sent a heartbeat for fifteen seconds, or it runs without `cluster`. Check its logs and its `LYEVE_PLUGINS`. |
| Fewer replicas are listed than are running, and changes do not reach every replica | Two replicas share one `INSTANCE_ID`. They share one entry and ignore each other's messages. Give each replica its own value. |
| The log shows `plugin start failed` with `"plugin":"cluster"` | Replication could not reach its tables in the database. The replica keeps serving, but without replication. Check the error in that log line and the replica's `DATABASE_URL`. |
| `404` with `The requested endpoint does not exist.` on the instances route | Replication is not running on the replica that answered. Check its license, its `LYEVE_PLUGINS` and its startup log. |
| `503` with `could not read the cluster roster` | The database did not answer. Retry. |
| `403` with `insufficient permissions` on the instances route | The caller is not a super admin. |

## Related

- [Scale and tune](../scaling/index.md): everything more than one replica
  needs.
- [Caching](caching.md): the caches replication keeps in step.
- [Access rules](access-rules.md): the permission rules every replica
  enforces.
