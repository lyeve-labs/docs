---
title: Harden your instance
description: Set the secrets, signing, cookies, CORS, hosts, rate limits, API key and password settings a production instance needs. Check each one took effect.
sidebar:
  order: 8
covers:
  console: ["/admin/settings/security"]
  api: ["GET /api/admin/metrics"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install. The web application firewall and trusted devices require a license with the `waf` and `device-fingerprint` features, and passkey enrollment needs `mfa-pro`. See [pricing](https://lyeve.com/pricing/).

Walk these steps before you expose an instance to the internet. Each one says
what to set, why, and how to check that it worked.

Every setting here is an environment variable of the engine, the server that
answers both APIs. Set it where you start the engine, such as the
`environment:` block of a Compose file. The engine reads it only at start, so
restart the engine after each change.

## Before you start

- `APP_ENV` is `production`, which is the default. In production the engine
  refuses to start on a weak configuration, and its log names each setting
  that is wrong. `APP_ENV=development` relaxes those checks for local work.
  Never run it on a public address.
- You can read the engine's log, where a refused start explains itself.
- You have a super admin token in `TOKEN` for the checks. A super admin is
  the account that runs the whole instance, such as the first account you
  created. The [quickstart](../getting-started/quickstart.md) shows how to
  sign in and copy the token from the answer.

Production also refuses two more values. One is a database URL that signs in
as the database's default superuser: `postgres` on PostgreSQL, `root` on MySQL
or `sa` on SQL Server. The other is a `LYEVE_CONSOLE_URL` that does not start
with `https://`.

## 1. Set strong, separate secrets

**Why:** separate keys mean a leaked signing secret does not also expose the
data stored encrypted, such as MFA secrets and OAuth client secrets.

1. Generate two random values, one for each secret:

   ```bash
   openssl rand -base64 48   # JWT_SECRET
   openssl rand -base64 48   # ENCRYPTION_KEY
   ```

2. Set them on the engine, each to its own value:

   ```ini
   JWT_SECRET=<first generated value>
   ENCRYPTION_KEY=<second generated value>
   ```

3. Keep both in your secret manager, and inject them when the engine starts.
4. Restart the engine.

The engine starts. It refuses these values in every environment:

- `JWT_SECRET` unset, shorter than 16 characters, or a placeholder. A
  placeholder is a value that contains a word such as `change-me` or
  `example`, or is a weak word alone, such as `secret` or `password`.
- `ENCRYPTION_KEY` shorter than 32 characters, a placeholder, or equal to
  `JWT_SECRET`. An empty `ENCRYPTION_KEY` falls back to `JWT_SECRET`, so it
  stops the start too.

A refused value stops the start with a log line such as
`JWT_SECRET too short (12 chars) - must be at least 16 characters`.

## 2. Sign tokens with Ed25519

**Why:** with an Ed25519 key, other services verify your tokens against the
public key without holding any secret.

Ed25519 is the default (`JWT_ALG=EdDSA`). The engine creates the key pair at
`JWT_KEY_PATH` on first start, and reuses it after.

1. Point `JWT_KEY_PATH` at persistent storage, such as a mounted volume:

   ```ini
   JWT_KEY_PATH=/var/lib/lyeve/jwt_key.json
   ```

   That path is the default. A new key on each restart signs everyone out.
2. Restart the engine.
3. Read the public key set (JWKS) the engine publishes:

   ```bash
   curl http://localhost:3002/.well-known/jwks.json
   ```

   The answer holds one key with `"alg": "EdDSA"`:

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
   ```

   An empty `keys` list means the engine signs with a shared secret (HMAC)
   instead. See [validate tokens with JWKS](../integrations/validate-tokens-jwks.md).

In production the key file must be readable by its owner only (`0600`). A
key file the engine cannot create stops the start, and the log line names
a command that fixes it.

The key alone does not keep sessions through a restart. Refresh tokens live
in the engine's memory unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a
Redis. See [caching](../features/caching.md).

If you run with `JWT_ALG=HS256` instead, `JWT_SECRET` signs, and every secret
in `JWT_SECRETS` verifies. To rotate without signing everyone out:

1. Set `JWT_SECRET` to the new secret.
2. Set `JWT_SECRETS=<new secret>,<old secret>`.
3. Restart the engine.

Each entry is at least 16 characters and no placeholder, or the engine does
not start.

## 3. Keep token lifetimes short

**Why:** a short-lived token limits how long a stolen one is useful.

1. Set the lifetimes in seconds:

   ```ini
   JWT_EXPIRY_SECS=900
   REFRESH_TOKEN_TTL_SECS=2592000
   ```

   Both values are the defaults. A session token lasts 900 seconds (15
   minutes), and production refuses more than `3600`. A refresh token lasts
   2592000 seconds (30 days).
2. Restart the engine.
3. Sign in again, and print the lifetime of the new token in `TOKEN`:

   ```bash
   python3 -c 'import base64,json,sys; p=sys.argv[1].split(".")[1]; d=json.loads(base64.urlsafe_b64decode(p+"="*(-len(p)%4))); print(d["exp"]-d["iat"])' "$TOKEN"
   ```

   The answer is `JWT_EXPIRY_SECS`:

   ```
   900
   ```

Signing out ends every session token issued to that account. A password
reset also ends every refresh token of the account.

## 4. Serve over TLS and lock cookies

**Why:** it keeps session cookies and tokens off plain HTTP.

1. Serve the instance over HTTPS, either from the engine or from a proxy in
   front of it.
2. Set:

   ```ini
   SECURE_COOKIE=true
   ```

   Production refuses to start without it.
3. Restart the engine.
4. Read the headers of an answer from your public address:

   ```bash
   curl -s -D - -o /dev/null https://admin.example.com/api/admin/auth/me | grep -i strict-transport
   ```

   The header is present:

   ```
   Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   ```

`SECURE_COOKIE=true` does three things:

- It marks the session cookies `Secure`.
- It sends the `Strict-Transport-Security` header above.
- It redirects a plain HTTP request to HTTPS, unless the proxy in front sends
  `X-Forwarded-Proto: https`.

Every install sends the other security headers:
`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
`Referrer-Policy: strict-origin-when-cross-origin` and a Content Security
Policy.

## 5. Constrain CORS

**Why:** only the origins you list may call the APIs from a browser with the
visitor's session.

1. Set the origins:

   ```ini
   CORS_ORIGINS=https://admin.example.com
   CORS_ALLOWED_DOMAINS=example.com
   ```

   - `CORS_ORIGINS` is a comma-separated list of the origins that may call the
     APIs. The default is `http://localhost:5173`, so replace it with your
     LyEve Console origin. A wildcard `*` is refused on every install.
   - `CORS_ALLOWED_DOMAINS` limits the origins a feature may add while the
     engine runs. Empty refuses them all.
2. Restart the engine.
3. Send a preflight request from an origin you did not list:

   ```bash
   curl -s -D - -o /dev/null -X OPTIONS https://api.example.com/api/v1/schemas \
     -H "Origin: https://other.example.net" -H "Access-Control-Request-Method: GET"
   ```

   The answer is `204 No Content` with no `Access-Control-Allow-Origin`
   header. A listed origin gets the header with its own value.

## 6. Pin the Host header and trust proxies on purpose

**Why:** a forged `Host` header cannot steer a redirect or a link. A forged
`X-Forwarded-For` cannot change the client address that rate limits, audit
entries and admin token address lists see.

1. Set the hosts the instance answers on and the ranges of your proxies:

   ```ini
   ALLOWED_HOSTS=api.example.com,admin.example.com
   TRUSTED_PROXIES=10.0.0.0/8
   ```

   - `ALLOWED_HOSTS` is a comma-separated list of host names. A request whose
     `Host` is not listed is refused with `421 Misdirected Request`. Empty
     lets every host through.
   - `TRUSTED_PROXIES` is a comma-separated list of address ranges. The
     engine reads `X-Forwarded-For` only from a peer in one of these ranges.
     Empty trusts no proxy, so behind a load balancer every request appears
     to come from the load balancer.
   - `IP_ALLOWLIST` is optional: a comma-separated list of addresses or
     ranges allowed to reach the APIs at all. Others get `403`. Empty allows
     everyone. An entry that is not an address or a range stops the start,
     and the log names the entry.
2. Restart the engine.
3. Send a request with a forged `Host`:

   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" https://api.example.com/api/v1/schemas -H "Host: evil.example"
   ```

   The answer is:

   ```
   421
   ```

## 7. Turn on rate limiting

**Why:** one client cannot crowd out the others or hammer an expensive route.

1. Set a ceiling in requests per second for each client address:

   ```ini
   RATE_LIMIT_RPS=20
   RATE_LIMIT_BURST=40
   ```

   - `RATE_LIMIT_RPS` covers every request but the health probes. `0` or
     unset turns it off, which production refuses.
   - `RATE_LIMIT_BURST` is how many requests a client may send at once
     before the rate applies. It defaults to twice the rate.
2. Restart the engine.
3. Read the headers of any API answer:

   ```bash
   curl -s -D - -o /dev/null https://api.example.com/api/v1/schemas | grep -i '^ratelimit'
   ```

   The answer carries `RateLimit-Limit`, `RateLimit-Remaining` and
   `RateLimit-Reset`.

A tenant's own limit takes the place of this ceiling for that tenant's
requests, and is never higher. Every install also allows only 5 failed
sign-ins per address every 15 minutes. See
[rate limiting](../features/rate-limiting.md).

## 8. Harden API keys

**Why:** with a pepper, a copy of the database alone cannot check or forge
keys. A pepper is a secret mixed into every stored key hash.

1. Generate a pepper:

   ```bash
   openssl rand -hex 32
   ```

2. Set it, and make it mandatory:

   ```ini
   API_KEY_PEPPER=<generated value>
   ENFORCE_API_KEY_PEPPER=true
   ```

3. Restart the engine.

The engine starts. With `ENFORCE_API_KEY_PEPPER=true` and no pepper, it stops
with a log line naming `API_KEY_PEPPER`. Keys created before the pepper keep
working, and each is upgraded on its first use.

Every install also holds these rules:

- A key with the `admin` or `super_admin` role must expire within 90 days,
  and the Admin API refuses it. Give automation on the Admin API an
  [admin token](admin-tokens.md) instead, with an address list.
- Only a signed-in person manages keys. Every request a key makes is recorded
  against it.
- A key's roles go through the same access rules as a person's. A key with a
  `schemas` list reaches only those content types. Give each key only the
  roles, scopes and content types its job needs. See
  [API keys](../features/api-keys.md).

## 9. Tighten the password policy

**Why:** long, uncommon passwords resist guessing, and the hash decides how
costly a stolen password table is to crack.

1. Set the policy:

   ```ini
   PASSWORD_MIN_LENGTH=12
   PASSWORD_REQUIRE_COMPLEXITY=true
   PASSWORD_CHECK_COMMON=true
   PASSWORD_HASH_ALGO=argon2id
   ```

   - The first three values are the defaults.
   - Complexity asks for an upper-case letter, a lower-case letter and a
     digit.
   - `PASSWORD_CHECK_COMMON` refuses a password on a built-in list of common
     passwords.
   - `PASSWORD_HASH_ALGO` defaults to `bcrypt` and also takes `argon2id`. Any
     other value stops the start.
2. Restart the engine.
3. Try to create a user with a weak password:

   ```bash
   curl -s -w "\n%{http_code}\n" http://localhost:3001/api/admin/users \
     -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"email":"weak@example.com","password":"password1234","roles":["editor"]}'
   ```

   The engine refuses it with `422`, because the password has no upper-case
   letter:

   ```
   {"error":"Password must contain at least one uppercase letter, one lowercase letter, and one digit.","code":"AUTH_PASSWORD_NEEDS_COMPLEXITY","request_id":"a93458d0106c5b0ab269e6701b7e4252"}

   422
   ```

   A password on the common list answers `422` with the code
   `AUTH_PASSWORD_TOO_COMMON`.

## 10. Protect audit, metrics and debug routes

**Why:** tampering with the audit log becomes detectable, and a metrics
scraper gets its own credential instead of an admin account.

1. Generate two values, one for each setting:

   ```bash
   openssl rand -hex 32   # LYEVE_AUDIT_HMAC_KEY
   openssl rand -hex 32   # METRICS_TOKEN
   ```

2. Set them:

   ```ini
   LYEVE_AUDIT_HMAC_KEY=<first generated value>
   METRICS_TOKEN=<second generated value>
   ```

   - `LYEVE_AUDIT_HMAC_KEY` keys the audit log's hash chain. It must be
     exactly 64 hex characters, and production does not start without it.
   - `METRICS_TOKEN` lets a scraper read `GET /api/admin/metrics` with a
     static bearer token of at least 32 characters. Once it is set, any other
     bearer token is refused there, a super admin's included. Unset, the
     route answers any super admin session.
3. Restart the engine.
4. Read the metrics with the token, with `METRICS_TOKEN` set in your shell:

   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3001/api/admin/metrics \
     -H "Authorization: Bearer $METRICS_TOKEN"
   ```

   The answer is `200`. A wrong token answers `401`.

The profiling routes under `/api/admin/debug/pprof/` take a super admin. The
latency ranking at `/api/admin/debug/latency` takes one too. Treat every
super admin account as full access to them.

## 11. Add the security features

**Settings > Security** in the console shows which controls are enforcing on
the running engine, and what turns on the rest. Only a super admin sees it.

![Settings > Security: counts of controls enforcing, not enforcing, not configured and not active, then each control with its state.](images/security.png)

| Feature | License | What it does |
|---|---|---|
| [Rate limiting](../features/rate-limiting.md) | Free. Custom rules need `rate-limit-pro`. | The global limit and the sign-in protections. Custom rules per endpoint, tenant or role. |
| [Captcha](../features/captcha.md) | Free | A challenge after repeated failed sign-ins. |
| [Multi-factor authentication](../features/multi-factor-auth.md) | Free. Enrolling a passkey needs `mfa-pro`. | A second step at sign-in, and passkeys. |
| [Web application firewall](../features/web-application-firewall.md) | `waf` | Blocks SQL injection, XSS, path traversal, command injection and SSRF on both APIs. A blocked request answers `403` with `X-WAF-Block: true`. |
| [Trusted devices](../features/trusted-devices.md) | `device-fingerprint` | Scores each sign-in for risk and records it in a login history. The score never asks for a second factor. Blocks brute force on password, OAuth and SAML sign-in and on SCIM provisioning. |

Register firewall exceptions for false positives instead of turning rules off.
See [licensing and tiers](../concepts/licensing-and-tiers.md) for how a
license reaches the instance.

## Next

- [Production checklist](../deploy/production-checklist.md): everything to
  confirm before you go live.
- [Admin tokens](admin-tokens.md): credentials for automation on the Admin
  API.
- [Tenants](../features/tenants.md): if you run more than one tenant.
