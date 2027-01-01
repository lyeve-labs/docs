---
title: Troubleshoot failed requests
description: "Find out why a request failed by matching the error you got to its cause and fix. Follow its request id into the engine's log."
sidebar:
  order: 5
covers:
  console: ["/admin/logs"]
  api: ["GET /api/admin/debug/goroutines", "GET /api/admin/debug/latency", "GET /api/admin/entitlements", "GET /api/admin/logs/search", "GET /api/admin/plugins/status", "GET /api/admin/pool/health", "POST /api/admin/auth/refresh", "POST /api/admin/setup"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

Start with the table: find the status and message you got. If the message is too vague,
follow the request id into the engine's log, which names the cause.

The examples use the default ports. The Admin API (`/api/admin`) answers on `3001`, and the
Content API (`/api/v1`) answers on `3002`.

## Errors people hit

| What you see | Cause | Fix |
|---|---|---|
| `401` `authentication required` | The request carries no token, or its token expired or is not valid. A token lasts 15 minutes by default | Sign in again, or send your `refresh_token` to `POST /api/admin/auth/refresh` for a new token |
| `401` `session invalidated` | The account's password was set again, its roles changed, its sessions were ended, or it was deleted | Sign in again |
| `401` `Invalid email or password.` with the right password | Five failed sign-ins from one network within 15 minutes pause sign-in for that account from that network. Fifty from all networks together pause it everywhere. The answer is the same as for a wrong password, and the engine's log says `login refused: account is locked out` | Wait for the 15 minutes to pass, or reset the password. A new password starts a fresh count. The console's sign-in page shows "Incorrect email or password. After several failed attempts, sign-in pauses for a while." |
| `401` `API keys with an admin role are not accepted on the admin API. Use an admin token.` | An API key holding `admin` or `super_admin` called the Admin API | Use an [admin token](../../how-to/admin-tokens.md) |
| `401` `Admin tokens are accepted on the admin API only.` | An admin token called the Content API or a public route | Use an [API key](../../features/api-keys.md) or a session token there |
| `401` `invalid metrics token` | `METRICS_TOKEN` is set, and the bearer token sent to `/api/admin/metrics` is not it. A super admin's own session token is refused too | Send the value of `METRICS_TOKEN` |
| `401` `A valid setup token is required.` on `POST /api/admin/setup` | The setup token is wrong, or setup already finished and the engine retired the token | Use `LYEVE_SETUP_TOKEN`, or the token the engine printed to its standard error at start. If an account exists, sign in instead |
| `409` `The initial setup has already been completed.` | The first administrator already exists | Sign in |
| `403` `insufficient scope` | The API key's scopes do not cover this method and path | Give the key the scope, such as `content:write`. See [API keys](../../features/api-keys.md) |
| `403` `permission denied` | No access rule lets the caller's roles do this on this content type. A fresh install has no rules, so only admins and super admins reach content, and an API key with no role is refused every content type | A super admin writes a rule for the role under **Access > Permissions**, then gives the key that role. See [access rules](../../features/access-rules.md) |
| `403` `insufficient permissions` | Your role cannot call this route | Ask a `super_admin` for the role. See [roles](../user/roles-and-permissions.md) |
| `403` `request carries no tenant scope` | The account or key belongs to no tenant | Give the account a tenant membership |
| `403` `This route needs a signed-in session.` | An admin token called a route only a signed-in person may call | Call it from a session |
| `403` `This token is not granted <grant>.` | The admin token's grants do not open this route | Create a token with that grant |
| `404` `The requested endpoint does not exist.` | A wrong path or port, or a feature that is not running | Check the port, then `GET /api/admin/plugins/status` |
| `404` `tenant not found` | A super admin sent `X-Tenant-ID` with a tenant slug that does not exist | Check the slug under **Operations > Tenants** |
| `402` `payment_required` | The request needs a paid feature. On the Admin API, `feature` in the body names it | See [Licensing and tiers](../../concepts/licensing-and-tiers.md) |
| `402` `cap_exceeded` | A free tier limit. `cap`, `limit` and `current` in the body say which limit and how much you hold | A license lifts it |
| `405` `content type is read-only over this transport` | The content type's `transports` block does not allow writes over REST. A read answers `content type is write-only over this transport` | See [transports](../../reference/api-endpoints.md#serve-a-content-type-over-some-transports-only) |
| `409` | A slug or unique value is already taken | Pick another value |
| `422` | A required field is missing, a value has the wrong type, or a rule failed | The body names the field |
| `429` `rate limit exceeded` | Too many requests from your address. The body carries `limit`, `remaining` and `reset_at` | Wait for the seconds in the `Retry-After` header |
| `503` with the code `SETUP_REQUIRED` | The engine started without settings it needs, so it serves only its setup screen | Open the console, which lists the missing settings. Set them and restart the engine. See [Installation](../../getting-started/installation.md) |
| `503` `another instance is applying DDL; retry in 1s` | Another replica is changing the same content type | Retry after the second in `Retry-After` |
| `503` `{"status":"starting", ...}` | The engine has not finished starting | Retry after the seconds in `Retry-After` |
| `503` with the code `DATABASE_BUSY` | Every database connection was in use, and the request stopped waiting for one | Retry after the second in `Retry-After`. If it keeps happening, see [Scaling](../../scaling/index.md#shed-load-before-the-database-does) |
| `503` with the code `service_unavailable` or `DATABASE_ERROR` | The database did not answer | Check the database, then `GET /api/admin/pool/health` |
| An entry is missing from a list | It belongs to another tenant, it is a draft, or it was soft deleted | A list holds published entries unless you name `filters[_status]`, and naming another status needs a caller who may read drafts. Check `tenant_id` in the log line |
| The engine refuses to start | A required setting is missing or a production check failed | The start error names every problem. See [Installation](../../getting-started/installation.md) |
| The engine stops at start with `open the DML guard pool` or `open the lock session pool` | The engine could not open one of its database connections within five seconds | Check that the database is reachable and accepts more connections. Then start again |

## Read the error body

Errors answer JSON. `error` is written for a person. Most answers also carry a `code` to
branch on in code, and the `request_id` of the request:

```json
{"code":"not_found","error":"The requested endpoint does not exist.","request_id":"c98f0eefa735aeb2c13ea257eef26beb"}
```

The message never carries database or driver text. When it is too vague, the log line with the
same request id has the cause.

## Follow a request id

Every response carries an `X-Request-ID` header. The engine takes it from the `X-Request-ID`
you send, when that is printable ASCII of 128 characters or less. Otherwise it uses the trace
id of a W3C `traceparent` header, or makes a new one.

1. Sign in, and keep the token from the `token` field of the answer:

   ```bash
   export TOKEN=$(curl -s http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"you@example.com","password":"your-password"}' | jq -r .token)
   ```

   Use your own administrator's email address and password. `echo "$TOKEN"` prints a
   long string that starts with `eyJ`. If it prints `null`, read the table above for the
   error the sign-in answered.

2. Send a request with an id of your own, here `debug-run-42`:

   ```bash
   curl -si -H "X-Request-ID: debug-run-42" \
     -H "Authorization: Bearer $TOKEN" \
     http://localhost:3001/api/admin/plugins/status | grep -i x-request-id
   ```

   The response echoes the id:

   ```text
   X-Request-Id: debug-run-42
   ```

   Every log line the request wrote carries `"request_id": "debug-run-42"`.

3. Find those lines. An administrator searches the log by the request id. A line reaches
   the search about a second after the request.

<div class="paths">
<div data-path="console">

Open **Insight > Logs**. Under **Entries**, type `debug-run-42` in the search box. The list
narrows as you type, and keeps the lines that request wrote. Each row shows the **Time**,
**Level**, **Plugin** and **Message** of one line.

![The Logs screen with debug-run-42 in the search box under Entries, listing the request's log line with its time, level, plugin and message.](images/troubleshooting-logs-search.png)

</div>
<div data-path="api">

```bash
curl -s "http://localhost:3001/api/admin/logs/search?request_id=debug-run-42" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the lines under `results`, and `total` counts them:

```json
{"results":[{"timestamp":"2026-12-19T07:28:37.297821Z","level":"INFO","message":"request","request_id":"debug-run-42","fields":{"actor":"59086821-48e8-48e8-bc9b-ed367570f029","bytes":13511,"duration_ms":5,"method":"GET","path":"/api/admin/plugins/status","route":"/api/admin/plugins/status","status":200}}],"total":1,"limit":100,"offset":0}
```

Each line carries its `timestamp`, `level`, `message` and `request_id`. `fields` holds the
rest of the line. For a request, that is its `method`, `path`, `route`, `status`, `bytes`,
`duration_ms` and `actor` (the id of the account or API key that called). Every request you
send with the same id adds a line, so `total` grows when you repeat a step.

</div>
</div>

## Read the engine's log

The engine writes JSON lines to standard output. Every line carries `time`, `level`
(`DEBUG`, `INFO`, `WARN` or `ERROR`) and `msg`. The default level is `INFO`.

A line about a request also carries:

- `request_id`, the id from the section above.
- `tenant_id`, the tenant the request ran in. A super admin's request line leaves it out.
- `actor`, the id of the account or API key that called.
- `method`, `path`, `route`, `status`, `bytes` and `duration_ms` on the line the engine
  writes when the request ends. A route with an id in its path, such as
  `/api/v1/content/{schema}`, is logged by `route` alone, with no `path`.

A line a feature writes carries `plugin`, the name of that feature. With tracing on, a line
also carries `trace_id` and `span_id`.

A few warnings at start-up, and the setup token, are plain text. `fromjson?` in the
filters below skips any line that is not JSON. The examples read a container named
`lyeve-engine`, as in [Installation](../../getting-started/installation.md):

```bash
# warnings and errors as they happen (Ctrl+C stops it)
docker logs -f lyeve-engine 2>&1 | jq -cR 'fromjson? | select(.level == "WARN" or .level == "ERROR")'

# everything one request wrote
docker logs lyeve-engine 2>&1 | jq -cR 'fromjson? | select(.request_id == "debug-run-42")'

# everything one tenant did
docker logs lyeve-engine 2>&1 | jq -cR 'fromjson? | select(.tenant_id == "acme")'
```

The second command prints the request's line:

```json
{"time":"2026-12-19T07:28:37.297820963Z","level":"INFO","msg":"request","method":"GET","route":"/api/admin/plugins/status","path":"/api/admin/plugins/status","status":200,"bytes":13511,"duration_ms":5,"request_id":"debug-run-42","actor":"59086821-48e8-48e8-bc9b-ed367570f029"}
```

[Logs](../../features/logs.md), free on every install, adds search, live tail, export and log
levels you change without a restart.

## Where to look next

| Symptom | Look at |
|---|---|
| A feature is not there | `GET /api/admin/plugins/status`. A feature that is off carries a `reason`, such as `not granted by the capability set` |
| A paid feature stopped | `GET /api/admin/entitlements`: `state` and `license_error` |
| A route is slow | `GET /api/admin/debug/latency`, then [Request profiling](../../features/request-profiling.md) |
| Memory or goroutines keep growing | `GET /api/admin/debug/goroutines`, then the heap and goroutine profiles in [Request profiling](../../features/request-profiling.md) |
| Database calls time out | `GET /api/admin/pool/health` |
| The instance is up but sends no traffic | `/readyz`, as [API endpoints](../../reference/api-endpoints.md#admin-api-routes) lists under health |

## Related

- [API endpoints](../../reference/api-endpoints.md): every route and the role it needs.
- [Operator guide](../operator/index.md): watching a running instance.
