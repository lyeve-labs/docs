---
title: Captcha
description: Ask for a Turnstile, hCaptcha or reCAPTCHA v3 challenge after repeated failed admin sign-ins. Check captcha tokens on your own forms in a flow.
sidebar:
  order: 12
covers:
  console: ["/admin/settings/captcha", "/login"]
  api: ["DELETE /api/admin/captcha/settings", "GET /api/admin/captcha/settings", "GET /api/admin/captcha/site-key", "POST /api/admin/auth/login", "POST /api/v1/auth/token", "PUT /api/admin/captcha/settings"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, with one captcha provider for the instance. A provider and keys of a tenant's own need a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

Captcha slows down password guessing on the admin sign-in. A captcha is a
small check in the page, called a widget, that a person passes and a script
does not. Passing it gives the browser a token. After a few failed sign-ins,
the next attempt must carry a token from Cloudflare Turnstile, hCaptcha or
Google reCAPTCHA v3. LyEve checks the token with the provider before it checks
the password. A successful sign-in resets the count.

:::tip[Best for]
- **Credential stuffing.** One address trying many emails meets a challenge
  after three failures.
- **A slow, spread-out attack.** One email tried from many addresses is
  counted too.
- **Your own public forms.** The `captcha.verify` flow node checks a widget's
  token before the flow does anything else.
- **Each customer's own captcha account.** With `multitenant-customization`,
  a tenant's forms verify with the tenant's provider and keys.
:::

:::note[Use something else when]
- You want a hard limit on attempts. The [rate limiting](rate-limiting.md)
  protections allow 5 failed sign-ins per address every 15 minutes. Every
  install also refuses an account's password sign-in after 5 failures from one
  network within 15 minutes. Captcha raises the cost of an attack and does
  not replace those limits.
- You want to block an address and account on every sign-in route, not only
  the password. See [trusted devices](trusted-devices.md).
:::

## How it works

LyEve counts failed sign-ins on two routes: the console's
`POST /api/admin/auth/login` and the API's `POST /api/v1/auth/token`, which
the SDKs and the CLI call. Both add to the same counts, so a client cannot
switch routes to avoid the challenge. Each failure counts three ways, and any
one of them can trigger the challenge:

- one address trying one email
- one address trying many emails
- one email tried from many addresses

Emails are compared without case or surrounding spaces. Once a count reaches
`CAPTCHA_THRESHOLD` (3 by default), a failed sign-in answers `401` with three
extra fields:

```json
{"captcha_provider":"turnstile","captcha_required":true,"captcha_site_key":"3x00000000000000000000FF","code":"AUTH_INVALID_CREDENTIALS","error":"Invalid email or password.","request_id":"9c0ef09a8b0e6a1768344d2ac18f7662"}
```

- `captcha_required` is `true` while the next attempt needs a token.
- `captcha_site_key` is your `CAPTCHA_SITE_KEY`, the key a page shows the
  widget with.
- `captcha_provider` names the provider the site key belongs to.

The console's sign-in page reads these fields. It shows the widget, keeps the
email you typed and holds **Sign in** until the widget has issued a token.
After each refused attempt it shows a fresh widget.

Once the challenge is on, an attempt without a token answers `400` with the
code `captcha_verification_failed` on both routes. The password is not
checked. The console then says **Complete the security check to sign in.**

The counts are kept for the whole instance and for each tenant. A failed
admin sign-in on a tenant's own domain counts in both. The admin sign-in is
challenged on the instance count alone, because it looks accounts up across
every tenant.

A tenant's own forms count attempts with the `captcha.attempt` flow node,
labeled **Count captcha attempts** in the flow editor. Its `action` is
`check`, `failure` or `success`. It answers `required` (whether the next
attempt needs a token) and `threshold`. The node counts on the tenant's own
count, and a failure there also counts for the instance. A tenant reads its
count against `CAPTCHA_THRESHOLD`, or against its own `failure_threshold`
from 1 to 1000. A tenant sets `failure_threshold` with the Engine API, which
needs `multitenant-customization`.

## In the console

Open **Settings > Captcha**. The page holds the tenant's own captcha, which
its flows and pages check.

- A note at the top reads **Signing in to the console always uses this
  engine's captcha**. Nothing saved on this page can lock an admin out.
- **What is checked now** names the captcha the tenant's flows use. It also
  says whether the instance has one set, for example **This engine's
  captcha: not set.**
- **Tenant settings** holds the **Provider**, **Site key** and **Secret key**
  fields and the **Save** button. With **reCAPTCHA** picked, a **Score
  floor** field appears too.
- **Clear tenant settings** appears once the tenant has saved settings. It
  puts the tenant back on the instance captcha.

![The Captcha settings page on an install licensed for multitenant-customization. A note says signing in to the console always uses this engine's captcha. What is checked now says this tenant's flows use Turnstile with its own keys and that the engine's captcha is not set. The tenant settings form shows Turnstile selected with a site key filled in.](images/captcha.png)

Saving tenant settings needs `multitenant-customization`. The instance captcha
comes from the settings in [Turn it on](#turn-it-on).

Without that feature, **Tenant settings** opens with the note **Your license
does not include tenant captcha settings. Settings already saved still apply,
and you can always clear them.** The fields still show, and **Save** is off.
**What is checked now** reads **This tenant's flows use this engine's
Turnstile.** when the instance has a Turnstile captcha set.

![The Captcha settings page on an install without multitenant-customization. What is checked now says this tenant's flows use this engine's Turnstile. Under Tenant settings, a note says the license does not include tenant captcha settings, and the Save button is off.](images/features-captcha-unlicensed.png)

## Turn it on

Captcha runs on every install and does nothing until both keys are set.

1. Create a widget in your provider's dashboard: Cloudflare Turnstile,
   hCaptcha or Google reCAPTCHA v3. The provider shows a site key and a
   secret key.
2. Add the three variables to the engine's environment, such as the
   `environment` list of the engine service in your Compose file:

   ```bash
   CAPTCHA_PROVIDER=turnstile
   CAPTCHA_SITE_KEY=<site key from the provider>
   CAPTCHA_SECRET_KEY=<secret key from the provider>
   ```

3. Restart the engine. It reads these variables when it starts.

With either key missing, no attempt is counted and no sign-in is challenged.

To check that captcha is on, read the public settings. They need no
credential:

```bash
curl http://localhost:3001/api/admin/captcha/site-key
```

`enabled` is `true` and `site_key` is the key you set:

```json
{"provider":"turnstile","site_key":"3x00000000000000000000FF","enabled":true,"tenant":null}
```

:::tip[Try it before you create a widget]
Cloudflare publishes Turnstile test keys that work on `localhost`. The site
key `3x00000000000000000000FF` always shows a checkbox to click. The secret
key `1x0000000000000000000000000000000AA` accepts every token. The widget
then carries a line that says it is for testing only. Never use these keys on
a public install, because every token passes.
:::

## Try it

This needs the three variables from [Turn it on](#turn-it-on). Use an email
and password that can sign in to the console.

<div class="paths">
<div data-path="console">

1. Open the console's sign-in page.
2. Sign in with a wrong password three times. After the third, the page says
   **Incorrect email or password. After several failed attempts, sign-in
   pauses for a while. Complete the security check to try again.** It shows
   the widget above **Sign in** and keeps your email filled in. **Sign in**
   stays off until the widget passes.

   ![The sign-in page after three failed attempts. A red alert says the email or password is incorrect and asks to complete the security check. The email stays filled in, a Turnstile widget with a Verify you are human checkbox sits above Sign in, and Sign in is off.](images/features-captcha-challenged.png)

3. Complete the widget.
4. Enter the right password and choose **Sign in**. You are signed in, and
   the counts reset.

</div>
<div data-path="api">

1. Sign in with a wrong password. Send it three times:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com", "password": "wrong-password"}'
   ```

   The first two answers are a plain `401`. The third is the `401` shown in
   [How it works](#how-it-works), with `"captcha_required":true`.

2. Send the right password without a token:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com", "password": "<password>"}'
   ```

   The answer is `400`, and the password is not checked:

   ```json
   {"captcha_provider":"turnstile","captcha_required":true,"captcha_site_key":"3x00000000000000000000FF","code":"captcha_verification_failed"}
   ```

   A token the provider refuses gets the same answer.

3. Show the widget on a page with the site key from `captcha_site_key`. When
   a person passes it, the widget gives the page a token. Send that token
   with the right password:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com", "password": "<password>", "captcha_token": "<token from the widget>"}'
   ```

   The answer is `200`, the same as any sign-in, and the counts reset:

   ```json
   {"token": "eyJhbGci...", "refresh_token": "26596672...", "csrf_token": "P7oLPj7L...", "user": {"email": "you@example.com", "roles": ["super_admin"]}}
   ```

   `token` is the session token for the `Authorization` header. The `user`
   object also carries the account's `id`, `tenant_id` and `created_at`.

</div>
</div>

## Check a token in a flow

The `captcha.verify` node checks a token with the configured provider, the
same way the sign-in does. The flow editor labels it **Verify captcha**. Use
it on a public form handled by a [flow](flows.md).

| Setting | Required | Meaning |
|---|---|---|
| `token` | yes | The widget's token, such as `{{ trigger.body.captcha_token }}`. |
| `ip` | no | The client address, passed to the provider, such as `{{ trigger.ip }}`. |
| `action` | no | The action the token must carry, for providers that label tokens. |

The node's `out` has these fields:

- `ok`: `true` when the provider accepted the token.
- `provider`: the provider that checked it.
- `score`: the reCAPTCHA score, or `null` when the provider sends none.
- `action`: the action the provider labeled the token with.
- `error_codes`: why a token was refused, such as `action-mismatch` or
  `score-too-low`.

A refused token does not fail the step. `ok` is `false` and `error_codes`
says why, so the flow can branch on it. The step fails when no secret key is
set, neither the tenant's nor the instance's.

## Give a tenant its own captcha

With `multitenant-customization`, a tenant admin saves a provider and keys for
the tenant's own surfaces. These are the `captcha.verify` node in its flows,
such as a sign-up form, and the widget on its own pages. Get the site key and
secret key from your provider's dashboard first.

<div class="paths">
<div data-path="console">

1. Open **Settings > Captcha**.
2. Under **Tenant settings**, pick **hCaptcha** in **Provider**.
3. Enter the keys from your hCaptcha account in **Site key** and
   **Secret key**.
4. Choose **Save**. The page says **Captcha settings saved.**, and
   **What is checked now** reads
   **This tenant's flows use hCaptcha with its own keys.**

To undo it, choose **Clear tenant settings**. The console asks **Clear the
tenant captcha settings?**, and **Clear** puts the tenant back on the
instance captcha. Without the license, the form says **Your license does not
include tenant captcha settings. Settings already saved still apply, and you
can always clear them.** and **Save** is off.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/captcha/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"provider": "hcaptcha", "site_key": "<site key>", "secret_key": "<secret key>"}'
```

`$TOKEN` is the `token` from a sign-in. The answer is `200`:

```json
{"source":"tenant","tenant":{"provider":"hcaptcha","site_key":"10000000-ffff-ffff-ffff-000000000001","has_secret":true,"score_floor":null,"failure_threshold":null},"instance":{"provider":"turnstile","site_key":"","enabled":false},"licensed":true}
```

`DELETE` on the same path clears the tenant's settings and answers `204`.

</div>
</div>

The request takes these fields:

| Field | Meaning |
|---|---|
| `provider` | `turnstile`, `hcaptcha` or `recaptcha`. |
| `site_key` | The public key the widget shows. Required, at most 255 characters. |
| `secret_key` | The private key tokens are checked with. Never returned. Leave it empty on a later save to keep the stored one. |
| `score_floor` | For reCAPTCHA only, the lowest score accepted, from 0 to 1. Without it, the floor is 0.5. |
| `failure_threshold` | Failed attempts before the tenant's own forms ask for a token, from 1 to 1000. Without it, the tenant uses `CAPTCHA_THRESHOLD`. |

The answer, like `GET` on the same path, carries these fields:

- `tenant`: the tenant's settings, with `has_secret` in place of the secret.
  It is `null` when the tenant saved none.
- `instance`: the instance's provider, site key and `enabled`.
- `source`: `tenant` or `instance`, which settings the tenant's flows verify
  with.
- `licensed`: whether this install may save or change tenant settings.

Storing a secret needs `ENCRYPTION_KEY` or the JWT secret on the engine.

A page that shows the widget before anyone signs in reads
`GET /api/admin/captcha/site-key`, which needs no credential:

```json
{"provider":"turnstile","site_key":"","enabled":false,"tenant":{"provider":"hcaptcha","site_key":"10000000-ffff-ffff-ffff-000000000001","enabled":true}}
```

Its top-level `provider`, `site_key` and `enabled` are the instance settings.
Its `tenant` carries the same three for the tenant the request reached, when
that tenant saved its own, and is `null` otherwise. No secret is ever in it.

If the license lapses, the saved settings keep verifying. A new or changed
save answers `402`. Resending what is stored and clearing stay free.

:::note[The admin sign-in always uses the instance captcha]
Every tenant shares one admin sign-in, and an account there can belong to any
tenant or be a super admin. So the sign-in is challenged with the instance
provider and keys alone. A tenant's settings never replace or weaken that
challenge. When the instance has no captcha set, the sign-in is not
challenged, and a tenant's settings do not add one.
:::

## Settings

| Variable | What it does | Default |
|---|---|---|
| `CAPTCHA_PROVIDER` | `turnstile`, `hcaptcha` or `recaptcha`. | `turnstile` |
| `CAPTCHA_SITE_KEY` | The public key the sign-in page shows the widget with. It is returned to clients. | empty |
| `CAPTCHA_SECRET_KEY` | The private key used to check tokens. It is never returned. | empty |
| `CAPTCHA_THRESHOLD` | Failed attempts before a challenge. Raise it when many people share one address, such as behind an office NAT. | `3` |
| `TRUSTED_PROXIES` | Comma-separated CIDRs of your reverse proxies. Only these may set `X-Forwarded-For`. Without it, the connecting address is used. | empty |

If you set `LYEVE_PLUGINS`, include `captcha` in it.

## Routes

| Method | Path | Who | Result |
|---|---|---|---|
| `GET` | `/api/admin/captcha/settings` | Admin | The tenant's settings, the instance's public settings, `source` and `licensed`. |
| `PUT` | `/api/admin/captcha/settings` | Admin | Save the tenant's provider and keys. Needs `multitenant-customization`. |
| `DELETE` | `/api/admin/captcha/settings` | Admin | Clear the tenant's settings. `204`. |
| `GET` | `/api/admin/captcha/site-key` | Anyone | The public keys a page needs to show the widget. |

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid request body` | The body is not JSON. |
| `402` | `payment_required`, naming `feature:multitenant_customization` | A new or changed save without the license. |
| `422` | `secret_key is required` | The first save carries no secret key. |
| `422` | A message naming the field, such as `provider must be turnstile, hcaptcha or recaptcha` | A field is not valid. |
| `422` | `the engine has no encryption key to seal the secret with` | The engine has no key to encrypt the secret. |

:::caution
- Counts are kept in the database, so every replica sees the same ones and
  they survive a restart. The admin sign-in reads the instance count, so a
  client cannot get a fresh threshold on each tenant's domain.
- The address and email are stored only as digests. If the database refuses
  them, a replica counts in its own memory until it can write again.
- An entry is forgotten after one hour with no attempts. At most 100,000
  entries are tracked. Past that, new address and email pairs are not
  tracked, while the per-address and per-email counts keep working.
- An unknown `CAPTCHA_PROVIDER` at start leaves captcha off and logs a
  warning. Fixing it takes a restart.
- A reCAPTCHA token scoring under `0.5` is refused on the admin sign-in.
:::

## Related

- [Rate limiting](rate-limiting.md): the sign-in protections.
- [Trusted devices](trusted-devices.md): block brute force and score each
  sign-in.
- [Flows](flows.md): handle a public form with a captcha check.
