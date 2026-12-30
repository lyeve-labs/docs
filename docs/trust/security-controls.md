---
title: Security controls
description: "Check the audit chain, API keys, rate limits, the web application firewall and sign-in controls on a running install. See what the server never sends out."
sidebar:
  order: 4
covers:
  console: ["/admin/settings/security"]
  api:
    - "DELETE /api/admin/api-keys/{id}"
    - "DELETE /api/admin/waf/false-positives/{id}"
    - "DELETE /api/admin/waf/violations"
    - "GET /api/admin/api-keys"
    - "GET /api/admin/api-keys/{id}/audit"
    - "GET /api/admin/audit-log"
    - "GET /api/admin/audit-log/verify"
    - "GET /api/admin/waf/config"
    - "GET /api/admin/waf/false-positives"
    - "GET /api/admin/waf/rules"
    - "GET /api/admin/waf/rules/{id}"
    - "GET /api/admin/waf/stats"
    - "GET /api/admin/waf/violations"
    - "PATCH /api/admin/api-keys/{id}/limits"
    - "PATCH /api/admin/api-keys/{id}/monthly-limit"
    - "POST /api/admin/api-keys"
    - "POST /api/admin/api-keys/{id}/revoke"
    - "POST /api/admin/audit-log/export"
    - "POST /api/admin/audit-log/export-all"
    - "POST /api/admin/audit-log/prune"
    - "POST /api/admin/audit-log/rehash"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/license/renew"
    - "POST /api/admin/mfa/admin-reset"
    - "POST /api/admin/saml-providers/{id}/prepare-cert"
    - "POST /api/admin/saml-providers/{id}/rollover-cert"
    - "POST /api/admin/scim/providers/{id}/rotate"
    - "POST /api/admin/setup"
    - "POST /api/admin/waf/false-positives"
    - "POST /api/admin/waf/rules"
    - "POST /api/v1/auth/token"
    - "PUT /api/admin/users/{id}/password"
    - "PUT /api/admin/waf/config"
    - "PUT /api/admin/waf/rules/{id}"
verified:
  engine: v0.69.2
  console: v0.36.0
---

This page answers the security section of a vendor questionnaire. Each control
is stated as a route, header or setting you can check on a running install.
Each section ends with **Check it**, the steps that prove the control.

The steps need a token for a `super_admin`, the role that may manage the whole
install. Sign in with your own email and password, and keep the `token` field
of the answer in `$TOKEN`:

```bash
TOKEN=$(curl -s http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "password": "your-password"}' | jq -r .token)
```

The token lasts 15 minutes by default. Sign in again when a step answers `401`.
The console steps assume you are signed in to LyEve Console as a super admin.
Where a control does not exist, the page says so, and the last section lists
what is not built. Configuration lives on each feature's page.

| Control | Requires |
|---|---|
| Security report, API keys, rate limit protections, sign-in, TOTP and backup codes, passkey and cross-device sign-in, the super admin MFA reset, one OpenID Connect provider, setup token, password recovery | Included free |
| More than five active API keys per tenant, [request limits per API key](../features/api-key-request-limits.md), and a key's history older than 30 days | A license with `apikey-pro` |
| Custom rate limit rules, and changes to a sign-in protection | A license with `rate-limit-pro` |
| Passkey enrollment, and marking a passkey as the backup key | A license with `mfa-pro` |
| More OpenID Connect providers, the Okta and Azure AD templates, role mapping and a backup provider | A license with `oauth-pro` |
| More than three admin seats | Any license that is active or in grace |
| Audit trail | A license with `audit` |
| [Streaming the audit trail](../features/audit-log-streaming.md) to a SIEM | A license with `audit` and `audit-pro` |
| Web application firewall | A license with `waf` |
| SAML, SCIM | A license with `saml` or `scim` |

An admin seat is an account that holds the `admin` or `super_admin` role. See
[pricing](https://lyeve.com/pricing/). Data subject requests, holds,
retention, residency and masking are on [Data Protection](data-protection.md).

## Is it enforcing?

The security report lists each control and whether it protects requests right
now. The server logs the same report at startup. The route evaluates it live,
so a control that a license change turns on after startup shows without a
restart. Only a super admin can read it.

<div class="paths">
<div data-path="console">

1. Open **Settings > Security**.
2. Read the top row. It counts the controls that are **Enforcing**,
   **Not enforcing**, **Not configured** and **Not active**.
3. Read the **Controls** list below it. Each row shows the control's name, its
   state and what it protects against.
4. A row that is not enforcing ends with **To turn it on:** and the one thing
   to do.

![The Security screen in LyEve Console: counters for Enforcing, Not enforcing, Not configured and Not active, then the Controls list with Data residency marked Not configured and its To turn it on line.](images/security-controls-report.png)

</div>
<div data-path="api">

1. Ask for the report:

   ```bash
   curl http://localhost:3001/api/admin/security/controls \
     -H "Authorization: Bearer $TOKEN"
   ```

2. Read `controls`, one row per control, and `failures`, the number of rows
   with the status `FAIL`.

</div>
</div>

The answer, which the console reads, starts like this:

```json
{
  "checked_at": "2026-12-18T03:37:03.697116927Z",
  "controls": [
    {"control": "pii-mask", "status": "PASS", "detail": "response masking + log PII handler active"},
    {"control": "data-residency", "status": "WARN", "detail": "data-residency plugin active but INSTANCE_REGION not set", "remedy": "Set INSTANCE_REGION to the region this engine serves."}
  ],
  "failures": 0
}
```

The full answer has one row for each control this install includes.

| Status | Console | Meaning |
|---|---|---|
| `PASS` | **Enforcing** | Included, configured and enforcing |
| `WARN` | **Not configured** | Included but not configured |
| `FAIL` | **Not enforcing** | Configured but not enforcing |
| `SKIP` | **Not active** | Included but not running, for example without a license |

A row other than `PASS` carries `remedy`, the sentence that turns the control
on. A control the server does not include has no row. The report can list
these controls:

- `pii-mask`: masking of personal data in responses and logs
- `data-residency`: writes held to one region
- `quota/rate-limit`: rate limiting
- `quota`: usage quota enforcement
- `waf`: the web application firewall
- `mfa`: multi-factor authentication
- `session-anomaly`: login history and brute-force detection from
  [Trusted devices](../features/trusted-devices.md)

`FAIL` is the row that matters: a control that is configured and not
enforcing. The console shows a red **Configured but not enforcing** banner
while one exists. Start the questionnaire from this report.

The `data-residency` row follows the `INSTANCE_REGION` setting:

- Without it, the row reads `WARN` and says to set it.
- With it, the row reads `PASS` and names the region once the engine checks
  Content API writes against it.
- A `WARN` with `INSTANCE_REGION` set means the engine has not started checking
  writes yet. A restart fixes it.

[Data Protection](data-protection.md#residency) shows how to prove it with a
write.

## Audit trail

> **Requires** a license with the `audit` feature. See [pricing](https://lyeve.com/pricing/).

The [Audit log](../features/audit-log.md) records each entry with `sequence`,
`tenant_id`, `user_id`, `action`, `resource_type`, `resource_id`, `ip`,
`user_agent`, the timestamp, the before and after state of the record, and
`chain_hash`.

`chain_hash` is an HMAC-SHA256 over the previous entry's hash and every field
above. Altering an entry outside the API breaks its hash and every position
after it, up to the next seal. A seal is a signed record the server leaves at
a position it removed or redacted, so the chain still verifies there. The
first entry links to a fixed starting value.

The key is `LYEVE_AUDIT_HMAC_KEY`, exactly 64 hex characters. An install
without one hashes with a zero key and logs a warning at startup. Production
refuses to start without it. The chain is one sequence for the whole install,
not one per tenant.

What is recorded includes:

- content create, update, delete, rollback and schedule
- schema and schema preset changes
- API key create, revoke, delete and monthly limit changes
- admin token changes
- tenant creation, changes, cloning and deletion, and domain mapping changes
- sign-in factor changes: TOTP and passkey enrollment and removal, backup codes,
  an administrator's MFA reset (`mfa.admin.reset`)
- password reset requests and completions
- rate-limit and WAF rule changes
- data export jobs
- subject export and erasure
- account changes a super admin makes: `user.create`, `user.roles.update`,
  `user.state.update`, `user.password.set` and `user.delete`, with the roles
  before and after
- password, passkey, OAuth and SAML sign-ins, as `auth.login`,
  `auth.login.mfa_required` or `auth.login.refused`
- archiving and restoring a tenant, granting or revoking an account's access to
  it, changes to its console settings, pages and dashboards, and withholding
  features from it (`license.tenant_features.update`)

Engine v0.56.1 and earlier recorded none of the last three items.
[Find an account change or a sign-in](../features/audit-log.md#find-an-account-change-or-a-sign-in)
says what each account and sign-in entry holds, and names events that write
none.

How entries change or leave, so a reviewer knows what the chain can and cannot
show:

- No route edits an entry's content.
- Subject erasure redacts the person in place. It clears `user_id`, sets `ip`
  and `user_agent` to `[redacted]` and empties the before and after state. It
  leaves a seal for each entry it redacts, and only for an entry that verified
  first.
- A prune (`POST /api/admin/audit-log/prune`, super admin) and a retention
  policy delete entries, and each leaves a seal for every entry it removes.
- Tenant deletion deletes the tenant's entries. The note below says what the chain check then
  reports.
- A legal hold stops a prune and a retention policy from deleting what it
  covers. A tenant with an active hold cannot be deleted.

:::caution[Tenant deletion and the chain check]
On engine v0.68.0, deleting a tenant removes its audit entries without leaving
seals. The verify route then reports every later position as broken, and
`valid` stays `false`. A `POST /api/admin/audit-log/rehash` accepts the chain
as it stands, as described in [Audit log](../features/audit-log.md#verify-the-chain).
:::

<details>
<summary>Audit routes</summary>

| Method | Path | Role |
|---|---|---|
| `GET` | `/api/admin/audit-log` | admin. Anyone but a super admin sees only their tenant, with `ip`, `user_agent` and the before and after state masked |
| `POST` | `/api/admin/audit-log/prune` | super_admin. Body `{"older_than": "<RFC3339>"}`, answers `{"deleted": n}` |
| `GET` | `/api/admin/audit-log/verify` | super_admin. Answers `valid`, `entries`, `sealed`, `broken` and `broken_sequences` |
| `POST` | `/api/admin/audit-log/rehash` | super_admin. Optional body `{"previous_key": "<64 hex>"}` after a key change |
| `POST` | `/api/admin/audit-log/export` | admin |
| `POST` | `/api/admin/audit-log/export-all` | super_admin |

</details>

In the console, **Insight > Audit log** lists the entries, filters them,
prunes them and exports them as JSON. Checking the chain is API only on
console v0.35.0.

**Check it:**

1. Ask the server to walk the chain:

   ```bash
   curl http://localhost:3001/api/admin/audit-log/verify \
     -H "Authorization: Bearer $TOKEN"
   ```

2. On an install that never deleted a tenant, expect `"valid": true`,
   `"broken": 0` and an empty `broken_sequences`.

On the install this page was checked on, a tenant had been deleted, so the
answer was:

```json
{"valid": false, "entries": 784, "sealed": 0, "broken": 415, "broken_sequences": [371, 372, 374, 378, 379]}
```

The real list held the first 100 of the 415 broken positions, which is the
most it lists. `entries` counts the entries read, and `sealed` counts the
positions that verified through a seal.

## API keys

> **Included free** on every install. More than five active keys per tenant, request limits per key and history older than 30 days need `apikey-pro`.

An API key is a credential a program sends instead of signing in. It is `ly_`
followed by 64 hex characters from 32 random bytes. The plaintext is returned
once, in the `raw_key` field of the create answer, and never stored. The server
keeps an HMAC-SHA256 of the key under its pepper, a server-side secret, or plain
SHA-256 when no pepper is configured. It never returns that hash. See
[API keys](../features/api-keys.md).

A key carries:

- `roles`, the same roles a person holds
- `schemas`, an optional list of the content types it may reach
- `scopes`, each `resource:action`, such as `content:read`
- `expires_at`
- optional request limits per hour, day and month

A key that holds the `admin` or `super_admin` role must expire, at most 90 days
ahead. Without an expiry the create answers `422` with
`a key with the admin or super_admin role needs an expiry, at most 90 days away`.
A key's roles cannot exceed its creator's, unless the creator is a super admin.

Clients send the key in the `X-API-Key` header, and every use is recorded in
the key's history. A key's roles go through the same access rules as a
person's, field masks included. A key without the `admin` or `super_admin`
role also needs a scope for the action: `content:read` covers every content
type, and
`content.<type>:read` covers one. A key with a `schemas` list is refused every
other content type with `403`, whatever its roles allow.

Creating a key asks the signed-in person to confirm it is them, with their
password or the current code from their authenticator app. A wrong answer is
`403` and creates nothing. A request made with an API key or an admin token
cannot create a key.

Revoke disables the key in place, and the key then answers `401`. Delete removes
it with its usage history. A disabled or expired key authenticates nothing.

There is no rotate route. Rotation is three steps: create the replacement,
deploy it, revoke the old key. SCIM provisioning tokens do rotate in place
(`POST /api/admin/scim/providers/{id}/rotate`).

<details>
<summary>API key routes</summary>

| Method | Path | Role |
|---|---|---|
| `GET`, `POST` | `/api/admin/api-keys` | admin |
| `POST` | `/api/admin/api-keys/{id}/revoke` | admin |
| `DELETE` | `/api/admin/api-keys/{id}` | admin |
| `GET` | `/api/admin/api-keys/{id}/audit` | admin |
| `PATCH` | `/api/admin/api-keys/{id}/monthly-limit` | admin |
| `PATCH` | `/api/admin/api-keys/{id}/limits` | admin |

</details>

**Check it:**

1. Create a key. In the console, open **Access > API keys**, select
   **New key** and type your password in **Your password** before
   **Create**. With the API, send:

   ```bash
   curl -X POST http://localhost:3001/api/admin/api-keys \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "security-check", "roles": ["viewer"], "current_password": "<your password>"}'
   ```

   `current_password` is your own sign-in password. An account with
   two-factor authentication sends the current code from its authenticator
   app as `mfa_code` instead. The answer carries the key's `id` and, this one
   time, its `raw_key`:

   ```json
   {"id": "2cb9ac7d-8871-4360-95d5-3e5498d9cc9b", "name": "security-check", "roles": ["viewer"], "schemas": [], "scopes": [], "raw_key": "ly_..."}
   ```

   It also carries `tenant_id`, `enabled`, the three request limits,
   `created_at` and `created_by`, the account that made the key.

2. Send one request to the Content API with the key in the `X-API-Key` header.
   Put the `raw_key` from step 1 in place of `<raw-key>`:

   ```bash
   curl -s http://localhost:3002/api/v1/content/post -H "X-API-Key: <raw-key>"
   ```

   The key holds no scope, so the answer is `403`:

   ```json
   {"code": "forbidden", "error": "insufficient scope", "request_id": "21a31660b031406917fc0524e478e0ba"}
   ```

3. Read the key's history. Put the `id` from step 1 in place of `<key-id>`:

   ```bash
   curl http://localhost:3001/api/admin/api-keys/<key-id>/audit \
     -H "Authorization: Bearer $TOKEN"
   ```

   Each use is a row with its method, path, status and address:

   ```json
   [{"id": "831561c3-4129-444e-b51c-726ea98b19e5", "api_key_id": "2cb9ac7d-8871-4360-95d5-3e5498d9cc9b", "method": "GET", "path": "/api/v1/content/post", "status": 403, "ip": "10.41.0.4", "ts": "2026-12-23T01:00:05.430893Z"}]
   ```

   The refused request from step 2 is recorded too.

A key's history is API only on console v0.35.0.

## Rate limits

> **Included free** on every install. Custom rules and changes to a sign-in protection need the `rate-limit-pro` feature.

Every limit answers `429` with `Retry-After`, `RateLimit-Limit`,
`RateLimit-Remaining`, `RateLimit-Reset`, `RateLimit-Policy` and the
`X-RateLimit-*` equivalents. Three layers apply.

**The built-in public limiter** is always on. It covers the sign-in routes
(`POST /api/v1/auth/token`, `POST /api/admin/auth/login`, `/refresh` and
`/mfa-verify`), the public routes of features and the subject request routes.
First-run setup (`/api/admin/setup`) is outside it. Every client address shares
one cap of 50 requests per second, with a burst of 100, across all these
routes. Each route also has its own budget per address:

| Route | Rate per second | Burst |
|---|---|---|
| Login, token refresh, MFA step and Content API token | 5 | 10 |
| Password reset request | 3 | 5 |
| Password reset confirm | 5 | 10 |
| Magic link request | 5 | 10 |
| Magic link verify | 10 | 20 |
| Subject export | 10 | 20 |
| Subject erasure | 5 | 10 |

`PUBLIC_RATE_LIMITS` (`METHOD:/pattern=rate:burst,...`) and
`PUBLIC_RATE_LIMIT_GLOBAL` (`rate:burst`) override them. A malformed entry stops
the server at startup. The Admin API and the Content API each keep their own
limiter. Each tracks at most 10,000 address and route pairs and drops the least
recently used.

**The global limiter** is `RATE_LIMIT_RPS`, a per-address limit on every request
except the health probes. A tenant's own limit takes its place for that
tenant's requests, and it is never higher. Production refuses to start without
`RATE_LIMIT_RPS`. Counts are kept in memory per instance. With
`RATE_LIMIT_BACKEND=redis` they are shared across replicas, which is free.

**The sign-in protections** are managed under
[Rate limiting](../features/rate-limiting.md). `POST /api/v1/auth/token` and
`POST /api/admin/auth/login` each allow 5 requests per address every 15
minutes. The password reset, magic link and MFA limits are listed beside them.
A protection can never be set to zero requests. Custom rules per endpoint
pattern, tenant or role, and changes to a protection, need `rate-limit-pro`. A
rule keeps enforcing after a license lapses. Only editing it is refused.

The client address comes from the connection, unless `TRUSTED_PROXIES` names
the proxy in front.

**Check it:**

The check holds your address out of sign-in for up to 15 minutes. Run it from
an address nobody else needs to sign in from.

1. From one address, send six sign-in requests to `POST /api/admin/auth/login`
   within 15 minutes, with the request from the start of this page. The
   protection counts every request from the address, whatever the account or
   password.
2. Read the sixth answer. It is `429` with a `Retry-After` header and this body:

   ```json
   {"error": "rate limit exceeded", "limit": 5, "remaining": 0, "reset_at": "2026-12-18T03:47:21Z"}
   ```

   `Retry-After` is the number of seconds until the address may try once
   more. The budget refills one request every three minutes. `reset_at` is
   when all five requests are back. Every answer, the first five included,
   carries `RateLimit-Remaining`, the requests the address has left.

## Web application firewall

> **Requires** a license with the `waf` feature. See [pricing](https://lyeve.com/pricing/).

The [web application firewall](../features/web-application-firewall.md)
inspects each request against rules in the categories `sqli`, `xss`,
`path_traversal`, `tenant_injection`, `command_injection`, `ssrf` and
`custom`. It reads the path and query (URL-decoded repeatedly), the body, the
headers and the cookies.

A rule's action is `block` or `log`, with a severity. A request is refused when
a block rule matches, or when the summed anomaly score exceeds
`anomaly_threshold` (default 5). The answer is `403` with the header
`X-WAF-Block: true`, and the violation is stored.

A path and query string over 16 KiB answers `414`, and headers over 32 KiB
together answer `431`, before any rule runs. The whole request is refused, so
padding cannot push an attack past the part the rules read. A tenant's custom
rules run only on that tenant's requests and share
[a budget](../features/web-application-firewall.md#how-many-rules-fit), which
limits the work they add to each request.

Deliberate exemptions a reviewer should know:

- Body inspection stops at `max_inspect_body_bytes` (default 131072, which is
  128 KiB), so a large upload cannot stall the server.
- The bodies of content writes are not inspected, because a CMS has to store an
  article about SQL injection. That covers POST, PUT and PATCH to
  `/api/admin/content` and everything under it, and to `/api/v1/content/*`.
  Their path, query and headers still are.
- Everything under `/api/admin/auth/`, the setup route and the firewall's own
  `/api/admin/waf/` routes is skipped, so a false positive cannot lock every
  administrator out.

False positives are recorded per rule, path pattern and parameter, for one
tenant or the whole install.

<details>
<summary>Firewall routes</summary>

| Method | Path | Role |
|---|---|---|
| `GET`, `POST` | `/api/admin/waf/rules` | admin |
| `GET`, `PUT` | `/api/admin/waf/rules/{id}` | admin |
| `GET`, `DELETE` | `/api/admin/waf/violations` | admin |
| `GET`, `POST` | `/api/admin/waf/false-positives` | admin |
| `DELETE` | `/api/admin/waf/false-positives/{id}` | admin |
| `GET` | `/api/admin/waf/config` | admin |
| `PUT` | `/api/admin/waf/config` | super_admin |
| `GET` | `/api/admin/waf/stats` | admin |

</details>

**Check it:**

1. Send a request whose query carries a SQL injection pattern:

   ```bash
   curl -i "http://localhost:3002/api/v1/content/post?q=1%27%20OR%201=1--"
   ```

2. Read the answer. It is `403` with `X-WAF-Block: true` and this body:

   ```json
   {"code": "waf_blocked", "error": "request blocked by WAF", "matches": 1, "score": 3}
   ```

   `matches` counts the rules that fired. The score was below the threshold
   here, so a block rule refused the request.

## Sign-in

> **Included free** on every install. Enrolling a passkey needs `mfa-pro`, more than one OpenID Connect provider needs `oauth-pro`, and SAML and SCIM need the `saml` and `scim` features.

**Passwords and sessions.** Passwords are hashed with bcrypt by default, or
argon2id with `PASSWORD_HASH_ALGO=argon2id`. A session is a token signed with
Ed25519. Its key is stored at `JWT_KEY_PATH` (default
`/var/lib/lyeve/jwt_key.json`). The token lasts `JWT_EXPIRY_SECS` (default 900,
at most 3600 in production). Refresh tokens last `REFRESH_TOKEN_TTL_SECS`
(default 30 days). When the key file cannot be written, production refuses to
start. Development then signs with HMAC-SHA256 over `JWT_SECRET` instead.

**Lockout.** Five failed passwords for one account from one network in 15
minutes lock that network out of the account for the rest of the window. A
network is one IPv4 address, or one IPv6 /64. Fifty failures from every network
together lock the account. A locked account answers the way a wrong password
does.

MFA codes have their own limits:

- five failed codes per user in 15 minutes
- five attempts per challenge
- a challenge that verified once cannot be used again

Every attempt, password or code, is counted before it is checked. Wrong guesses
sent at the same time therefore cannot get more checks than the limit allows. A
correct answer gives back only its own attempt. The wrong ones before it stay
counted, so four wrong, one right and one more wrong reaches the limit. A wrong
six-digit code is counted even while backup codes cannot be read.

With [Caching](../features/caching.md) on `CACHE_DRIVER=redis` and `REDIS_URL`
set, this state is shared. Replicas enforce one limit between them, a restart
does not lift a lock, and a used challenge is refused on every replica. Without
it the state is per instance, and the server logs which at startup. If Redis
cannot be read, a login is refused and an MFA challenge is not accepted.

**First-run setup.** `POST /api/admin/setup` creates the first `super_admin`.
It is public because no account exists yet, so it demands a setup token:

- The token is `LYEVE_SETUP_TOKEN` when set. It must be 16 characters or more,
  or the server does not start.
- Otherwise the server prints a random token to its standard error once at
  startup, while no account exists. Reading it proves access to the host.

Only a digest of the token is kept, and a presented token is compared in
constant time. When two claims arrive together, exactly one wins. Creating the
account retires the token. A missing, wrong or retired token answers `401`:

```json
{"error": "A valid setup token is required. Use LYEVE_SETUP_TOKEN, or the token the engine printed to its standard error at startup.", "code": "AUTH_SETUP_TOKEN_INVALID"}
```

The answer also carries a `request_id`. A `LYEVE_SETUP_TOKEN` that stays set
is valid again after a restart. Presented once an account exists, it answers
`409` and creates nothing.

**MFA.** [Multi-factor authentication](../features/multi-factor-auth.md)
offers TOTP codes and single-use backup codes on every install. It also offers
WebAuthn passkeys, with passwordless and cross-device login. Passkeys prefer
resident keys and user verification. Enrolling a passkey needs `mfa-pro`. A
passkey enrolled under it keeps signing in after a license lapses.

- Routes are under `/api/admin/mfa/` for enrolled users and
  `/api/admin/auth/webauthn/` for login.
- TOTP secrets are encrypted with a per-tenant key derived from
  `ENCRYPTION_KEY` (HKDF-SHA256, AES-256-GCM). The server does not start
  without that key, and it must differ from `JWT_SECRET`.
- Backup codes are stored as SHA-256 hashes.
- `POST /api/admin/mfa/admin-reset` disables a user's MFA. It requires a
  reason and a super admin not scoped to a tenant. It is audited as
  `mfa.admin.reset` under the reset account's tenant.

A login answers `mfa_required: true` when the user has a factor enrolled. A
sign-in that [Trusted devices](../features/trusted-devices.md) judges risky
asks for a factor only when the account holds one. There is no setting that makes MFA mandatory for a role or a tenant.
Enrollment is per user.

**Single sign-on.** [OAuth sign-in](../features/oauth-sign-in.md) does OpenID
Connect by discovery, with nonce and JWKS validation of the id token. One
provider is free, from the Google, GitHub and Apple templates or by hand. More
providers, the Okta and Azure AD templates, a custom roles claim or default
roles, and a backup provider need `oauth-pro`.

[SAML SSO](../features/saml-sso.md) is an SP-initiated SAML 2.0 service
provider. It has templates for Okta, Azure AD and OneLogin, creates users just
in time and maps roles from the assertion (default `editor`). It rotates its
certificate with `POST /api/admin/saml-providers/{id}/prepare-cert` and then
`POST /api/admin/saml-providers/{id}/rollover-cert`.

[SCIM provisioning](../features/scim-provisioning.md) serves SCIM 2.0 Users and
Groups at `/api/v1/scim/v2/` behind a bearer token per provider. It supports
PATCH and filtering, and accepts bodies sent as `application/scim+json`.

**Recovering an account.** Two paths, both free:

- [Password reset](../features/password-reset.md) answers `200` whether or not
  the address exists. It sets the new password from a single-use token that
  lasts one hour, requires twelve characters or more, and ends the user's
  refresh tokens.
- A super admin sets the password. In the console, open **Access > Users** and
  select the key icon, labeled **Set password for** and the address, on the
  account's row, then type your own password in **Your password**. With the
  API, send `PUT /api/admin/users/{id}/password` with
  `{"password": "...", "current_password": "..."}`, where `password` is the
  new one and `current_password` is yours. The new password is checked
  against the install's password policy. On success every
  session the account held ends.

[Magic link sign-in](../features/magic-link-sign-in.md) is the passwordless
email login beside these.

## What the server never sends anywhere

There is no telemetry channel to LyEve. Given a signed license token,
verification is an offline signature check, and the server makes no call to
LyEve. [Verify Offline](verify-offline.md) shows how to confirm that with a
network namespace, strace and a firewall.

The one call to LyEve happens only for an opaque license key, one that starts
with `lyeve_live_` or `lyeve_test_`. You set it in `LYEVE_LICENSE_KEY` or post
it to `POST /api/admin/license/renew`. Then:

1. The server posts the key and its random install id over https to
   `https://api.lyeve.com`, or to `LYEVE_LICENSE_SERVER_URL` when set.
2. It verifies the token it gets back against the public key built into the
   server, and caches it.
3. It exchanges again only when the cached token is within seven days of
   expiry, or when no token is active.

A key the server refuses grants nothing. When the server cannot be reached, a
cached token keeps working. See
[Licensing and tiers](../concepts/licensing-and-tiers.md).

Content leaves the install only through features an administrator configures,
each to a destination that administrator chose:

- [Webhooks](../features/webhooks.md) send the record's data, and its previous
  data on an update, to the URLs you register.
- [Email](../features/email.md) and the outbound nodes of
  [flows](../features/flows.md) send what you put in them.
- The [AI](../features/ai.md) feature sends each request to the model provider
  you configured. A request holds the system prompt and the conversation, which
  includes the record being edited and its title. An image operation also sends
  the picture. The request carries no tenant identifier.
- The AI assistant leaves out fields marked private or No AI, and any value
  under a key that names a credential. Everything else is sent as written. A
  local endpoint on your own network sends nothing to a third party.
- AI transcripts are stored in your database under the retention window you
  set. Tenant deletion and subject export and erasure cover them.

## Where outbound requests may go

Webhooks, flows, identity providers, JWKS fetches and alert channels resolve
the host they call. They refuse an address in any of these ranges:

| Range | What it is |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private networks |
| `100.64.0.0/10` | Shared address space, used by carrier NAT, Tailscale and some cloud metadata services |
| `127.0.0.0/8`, `::1/128` | Loopback |
| `169.254.0.0/16`, `fe80::/10` | Link-local, where cloud metadata services answer |
| `0.0.0.0/8`, `::/128` | This network, and the unspecified address |
| `224.0.0.0/4`, `ff00::/8` | Multicast |
| `240.0.0.0/4` | Reserved |
| `fc00::/7` | IPv6 unique local |
| `::/96`, `::ffff:0:0:0/96` | IPv6 forms that carry an IPv4 address |
| `64:ff9b:1::/48` | Local-use NAT64 |

A NAT64 address under `64:ff9b::/96`, or a 6to4 address under `2002::/16`, is
judged by the IPv4 address it carries. So `64:ff9b::a9fe:a9fe` is refused as
`169.254.169.254`, while the NAT64 form of a public address passes. A
network-specific NAT64 prefix is not recognized, so its addresses are judged as
plain IPv6.

An install that reaches its own services over Tailscale sets
`LYEVE_OUTBOUND_ALLOW_CGNAT=true`. That allows `100.64.0.0/10` for every
tenant. [Email](../features/email.md) honors it too: an SMTP relay or an API
provider host in that range is accepted without an entry in
`SMTP_ALLOWED_PRIVATE_NETWORKS`.

## Not yet

- **SOC 2.** LyEve has no SOC 2 report.
- **Checking the audit chain in the console.** Only the verify route checks it.
- **API key rotation in place.** Create, deploy, revoke.
- **Mandatory MFA per role or tenant.** Enrollment is per user.
