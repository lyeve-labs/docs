---
title: "30. Run it in production"
description: "Take a deployment to real traffic in order: work through the checklist, harden the instance, point the probes, confirm the security controls are enforcing, and watch it."
sidebar:
  order: 30
covers:
  console: []
  api:
    - "GET /healthz"
    - "GET /readyz"
    - "GET /api/admin/security/controls"
    - "GET /api/admin/metrics"
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install. The web application firewall and trusted devices need a license with the `waf` and `device-fingerprint` features. See [pricing](https://lyeve.com/pricing/).

This last lesson takes the deployment from [lesson 29](cli-and-sdk.md) to real users and real
data. Work through the steps in order, because each one assumes the one before it. You need a
super admin's token in `TOKEN` for the API steps. Most steps run in a shell. Step 4 also has a
console screen.

## 1. Work through the production checklist

Open the [production checklist](../deploy/production-checklist.md) and tick each line. The
engine checks the lines marked **refused** when it starts. In production, a deployment that
starts has passed them. Production is when `APP_ENV` is unset or set to `production`. The other
lines are yours to check, such as backups, email, your proxy's headers and the settings for
more than one replica.

## 2. Harden the instance

Follow [Harden your instance](../how-to/secure-your-instance.md) from its first step to its last.
It sets the secrets, token signing and lifetimes, TLS and cookies, CORS, the host header and
trusted proxies, rate limits, API keys and the password policy. Then it protects the audit,
metrics and debug routes and adds the security features. Most steps end with a check that the
setting took effect.

## 3. Point the probes at the health endpoints

Orchestrators and uptime monitors use two probes that the engine serves without a token:

```bash
curl -s http://localhost:3001/healthz
curl -s http://localhost:3001/readyz
```

Each answers `200` with JSON that lists the checks it ran. `/healthz` checks only the database.
`/readyz` also checks the disk, the goroutine count, the connection pool and the features that
started:

```json
{"status":"ok","checked_at":"2026-12-21T09:28:41Z","checks":[{"name":"database","passed":true,"took":"96.54µs"},{"name":"disk","passed":true,"took":"7.12µs"},{"name":"goroutines","passed":true,"took":"640ns"},{"name":"pool_utilization","passed":true,"took":"820ns"},{"name":"plugins","passed":true,"took":"18.54µs"}]}
```

Point liveness at `/healthz` and readiness at `/readyz`. An admin route answers `401` without a
token, so a prober pointed at one marks a healthy engine down.
[Health endpoints](../deploy/docker.md#health-endpoints) says when each probe answers `503`.
Add a [synthetic probe](captures-and-telemetry.md#check-the-site-on-a-schedule) to watch the
public site from outside.

## 4. Confirm the security controls are enforcing

<div class="paths">
<div data-path="console">

Open **Settings** > **Security**, as in [lesson 17](sign-in-and-sso.md). Of the four counts at the top,
**Not enforcing** should read `0`. A row that is not enforcing says **To turn it
on:** and what to do.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/security/controls \
  -H "Authorization: Bearer $TOKEN"
```

Each control's `status` is `PASS` when it is enforcing. A control that is not enforcing carries
`remedy`, the step that turns it on. `failures` counts the controls that are switched on and
not in the request path, and it should be `0`.

</div>
</div>

With a license that includes every feature and no region set, six controls are enforcing and
one is not configured:

```json
{
  "control": "data-residency",
  "status": "WARN",
  "detail": "data-residency plugin active but INSTANCE_REGION not set",
  "remedy": "Set INSTANCE_REGION to the region this engine serves."
}
```

Follow each remedy, restart the engine, and read the report again.
[Security controls](../trust/security-controls.md#is-it-enforcing) explains every state.

## 5. Watch it

Decide where each signal goes before the first incident:

- **Metrics.** Scrape `GET /api/admin/metrics` with the value of `METRICS_TOKEN` as the bearer
  token, or push the metrics to a collector, as [Metrics export](../features/metrics-export.md)
  shows. The answer is the Prometheus text format, with lines such as
  `lyeve_requests_total{code="2xx",method="GET",plugin="core",tenant="-"} 1`. A wrong token
  answers `401` with `invalid metrics token`.
- **Logs.** Ship them somewhere durable, as [Logs](../features/logs.md#send-logs-to-loki-or-elasticsearch)
  shows. [Lesson 23](logs-and-errors.md) set up the volume and spike alerts.
- **Errors and slowness.** [Lesson 23](logs-and-errors.md) and [lesson 24](performance.md)
  walked through the screens.

[Watch a running instance](../guides/operator/index.md#watch-a-running-instance) maps each
question to the tool that answers it.

## 6. Know where to look when something breaks

Keep [Troubleshooting](../guides/developer/troubleshooting.md) at hand. It reads an error body,
follows a request ID through the log, and lists the errors people meet most. Keep the backup
and the restore you tested in [lesson 28](backup-and-upgrade.md) at hand too.

## Next

You have finished the tutorial. Go back to [the tutorial](index.md) to revisit any lesson, or
open the [Operator guide](../guides/operator/index.md) for every operating job in one place.
