---
title: Multi-factor authentication
description: Protect admin sign-in with an authenticator app, backup codes and passkeys, and let people sign in with a passkey alone.
sidebar:
  order: 44
covers:
  console: ["/admin", "/login"]
  api:
    - "DELETE /api/admin/mfa/webauthn/credentials/{id}"
    - "GET /api/admin/auth/webauthn/conditional"
    - "GET /api/admin/auth/webauthn/cross-device/{sessionID}/qr"
    - "GET /api/admin/auth/webauthn/cross-device/{sessionID}/status"
    - "GET /api/admin/mfa/status"
    - "GET /api/admin/mfa/webauthn/credentials"
    - "GET /api/admin/users"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/auth/mfa-verify"
    - "POST /api/admin/auth/webauthn/cross-device/complete"
    - "POST /api/admin/auth/webauthn/cross-device/start"
    - "POST /api/admin/auth/webauthn/login/begin"
    - "POST /api/admin/auth/webauthn/login/complete"
    - "POST /api/admin/auth/webauthn/recovery/begin"
    - "POST /api/admin/auth/webauthn/recovery/complete"
    - "POST /api/admin/mfa/admin-reset"
    - "POST /api/admin/mfa/backup-codes/regenerate"
    - "POST /api/admin/mfa/proof/begin"
    - "POST /api/admin/mfa/totp/disable"
    - "POST /api/admin/mfa/totp/setup"
    - "POST /api/admin/mfa/totp/verify"
    - "POST /api/admin/mfa/webauthn/auth/begin"
    - "POST /api/admin/mfa/webauthn/auth/complete"
    - "POST /api/admin/mfa/webauthn/register/begin"
    - "POST /api/admin/mfa/webauthn/register/complete"
    - "POST /api/v1/auth/token"
    - "PUT /api/admin/mfa/webauthn/credentials/{id}/backup"
    - "PUT /api/admin/mfa/webauthn/credentials/{id}/name"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, with authenticator apps, backup codes and signing in with a passkey already enrolled. Enrolling a passkey and marking one as the backup key need a license with the `mfa-pro` feature. See [pricing](https://lyeve.com/pricing/).

Multi-factor authentication (MFA) adds a second step to admin sign-in. After
the password, the person enters a code from an authenticator app or uses a
passkey. A stolen password alone then does not open the account. Each person
turns it on for their own account.

A second factor is anything the account proves at sign-in besides the
password. LyEve has three: an authenticator app, a backup code and a passkey.

:::tip[Best for]
- **Accounts that can change users or settings.** An admin or super admin who
  enrolls cannot be signed in with a leaked password.
- **Authenticator apps.** A six-digit code from 1Password, Authy or Google
  Authenticator, with eight single-use backup codes for a lost phone.
- **Passwordless sign-in on a page you build.** With `mfa-pro`, a passkey or
  security key returns a session token with no password. LyEve Console
  has no passkey screens, so you build this against the API.
- **Signing in on a shared screen.** Your page shows a QR code, and the person
  approves the sign-in with a passkey on their phone.
:::

:::note[Use something else when]
- Your company already enforces a second factor at its identity provider.
  [SAML](saml-sso.md) or [OAuth sign-in](oauth-sign-in.md) hand that check to
  the provider.
:::

## In the console

Each person turns it on for their own account. You need an authenticator app
on your phone, such as 1Password, Authy or Google Authenticator.

1. Select your email address at the top right of the console, then choose
   **Two-factor authentication**. **Settings** > **Two-factor
   authentication** opens the same page. The page reads **Not enabled on
   this account.**
2. Choose **Turn on two-factor authentication**. The page shows a QR code and
   a **Manual entry secret**.

   If you signed in more than 15 minutes ago, the page first asks for your
   **Password**. Enter it and choose **Turn on two-factor authentication**
   again. **Cancel** goes back without a change.
3. Scan the QR code with the authenticator app. If the app cannot scan, type
   the **Manual entry secret** into it instead. The app now shows a new
   six-digit code every 30 seconds.

   ![The Two-factor authentication page during enrollment, with the QR code, the manual entry secret and the field for the six-digit code.](images/multi-factor-auth.png)

4. Type the app's current code into **The 6-digit code from the app**. Choose
   **Verify and turn on**. The page reads **Two-factor authentication is on**
   and lists eight backup codes.

   ![The Two-factor authentication page after Verify and turn on, with the success alert, eight backup codes, Copy all codes and Done.](images/features-multi-factor-auth-backup-codes.png)

5. Save the backup codes in a password manager, or choose **Copy all codes**.
   The page shows them only once. Each code signs you in once if you lose the
   phone.
6. Choose **Done**.

![Two-factor authentication is turned on: the QR code, the code typed from the app, and the backup codes with Copy all codes.](../tutorial/media/find-your-way-mfa-on.mp4)

To see that it worked, look at the page after **Done**. It reads **Enabled
on this account.** and **Two-factor authentication is on**, with **Signing
in to this account takes a code from the authenticator app.** below it. Your
next sign-in asks for a code, as [Try it](#try-it) shows.

![The Two-factor authentication page with the app turned on: the success alert, the Code field above Replace the authenticator app, and the Code field above Turn off.](images/features-multi-factor-auth-enabled.png)

To turn it off, open the same page. Enter a current code or a backup code in
the **Code** field above **Turn off**, then choose **Turn off**. The page
reads **Not enabled on this account.** **Turn off** and **Replace the
authenticator app** stay unavailable until the **Code** field above each
holds a code.

To move to another authenticator app:

1. On the same page, enter a current code or a backup code in the **Code**
   field above **Replace the authenticator app**.
2. Choose **Replace the authenticator app**. The page shows a new QR code.
3. Scan it with the new app. Enter a code from the new app and choose
   **Verify and turn on**. The page shows eight new backup codes.

The old app keeps working until step 3 succeeds.

The **Settings** link above the page title goes back to **Settings**.

### An account with a passkey

An account that holds a passkey sees a different page. It reads **Enabled on
this account.** and **Two-factor authentication is on**, with **This account
has a passkey, so signing in takes a second factor.** The page cannot tell
whether an authenticator app is also set up, so it offers both actions
below.

To set up an authenticator app, confirm one factor the account holds first:

1. Choose **Confirm with a passkey**. The page reads **Confirm it is you with
   one of this account's passkeys.**
2. Choose **Use a passkey** and answer the browser's prompt. The page shows
   the QR code, as in step 2 above. **Cancel** goes back without a change.

Or enter a current code from the app, or a backup code, in **Or enter a
code** and choose **Set up with this code**. Either way, carry on from step 3
above. If an app was set up already, the new key replaces it once you verify
a code.

To turn off the app on this page, enter a current code or a backup code in
**Code** and choose **Turn off the authenticator app**. The app is turned
off, and the passkeys stay. If no app was set up, the page reads **No
authenticator app is set up on this account.**

The passkey step works only on an origin listed in `WEBAUTHN_RP_ORIGINS`. On
any other origin the page reads **Could not confirm the passkey. Try again,
or enter a code instead.** Use **Or enter a code** there.

### An account without a password

An account that signs in through an identity provider, such as SAML or OAuth
sign-in, has no password to give. If it signed in more than 15 minutes ago,
**Turn on two-factor authentication** shows **Sign in again to add a second
factor.** in place of the password step. Choose **Sign in again**. The console signs you out. Sign in
through your provider, then open the page and start again within 15
minutes.

## How it works

| Method | Used for |
|---|---|
| **TOTP** | A time-based one-time password: a six-digit code from an authenticator app that changes every 30 seconds. Each code is accepted once, at sign-in and when TOTP is turned on or off or the backup codes are replaced. A code already used is refused, so wait for the app to show the next one. |
| **Backup codes** | Eight single-use codes of 16 characters each, shown when TOTP is turned on. Each one works once in place of a six-digit code. |
| **Passkeys and security keys** | A second step, a sign-in without a password, or a recovery sign-in with a key marked as the backup. Enrolling one needs `mfa-pro`. |

When an account holds a second factor, a password sign-in returns a challenge
instead of a session. This holds at `POST /api/admin/auth/login` and at the
Content API's `POST /api/v1/auth/token`:

```json
{
  "challenge_token": "eyJhbGci...",
  "mfa_methods": ["totp"],
  "mfa_required": true
}
```

`mfa_methods` always lists `totp`. It adds `webauthn` when the account holds a
passkey. When the instance scores sign-in risk, the answer also carries a
`risk` object, as [Trusted devices](trusted-devices.md) describes.

An account that holds a factor gets this challenge at every password sign-in,
whatever its risk score. An account with no factor never gets one, even when
the score is high, because it has nothing to answer with.

A code finishes the challenge at `POST /api/admin/auth/mfa-verify`. A passkey
finishes it as [Use passkeys](#use-passkeys) shows. Each challenge gives one
session, whichever factor finishes it. It expires five minutes after it is
issued.

The session acts in the tenant the password step signed in to. It carries the
roles the account holds there when the challenge is finished. TOTP secrets are
encrypted at rest with the instance's `ENCRYPTION_KEY`.

## Turn it on

1. TOTP and backup codes need nothing more. For passkeys, run with a license
   that carries `mfa-pro`. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).
2. For passkeys, set `WEBAUTHN_RPID` to the domain the console is served
   from, and `WEBAUTHN_RP_ORIGINS` to its origin. Set both before anyone
   registers a passkey.
3. Restart the instance.

Each person then turns on an authenticator app in the console, as
[In the console](#in-the-console) shows. Passkeys are registered over the API,
as [Use passkeys](#use-passkeys) shows.

## Try it

This enrolls an authenticator app, signs in with it and turns it off. Use an
account of your own, signed in within the last 15 minutes.

<div class="paths">
<div data-path="console">

1. Select your email address at the top right, then choose **Two-factor
   authentication**.
2. Choose **Turn on two-factor authentication**. The page shows a QR code.
3. Scan the QR code with an authenticator app.
4. Enter the app's current code in **The 6-digit code from the app** and
   choose **Verify and turn on**. The page lists eight backup codes.
5. Save the codes, or choose **Copy all codes**. Then choose **Done**.

</div>
<div data-path="api">

Keep your account's session token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

1. Check the account's state:

   ```bash
   curl http://localhost:3001/api/admin/mfa/status \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"enabled":false,"has_passkeys":false,"passkeys":[]}
   ```

   `enabled` is `false`, so the account holds no second factor yet.

2. Start enrollment:

   ```bash
   curl -X POST http://localhost:3001/api/admin/mfa/totp/setup \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"provisioning_uri":"otpauth://totp/LyEve:you@example.com?algorithm=SHA1\u0026digits=6\u0026issuer=LyEve\u0026period=30\u0026secret=D2BRXVS2...","secret":"D2BRXVS2..."}
   ```

   The response holds the whole key, shortened here. Type `secret` into an
   authenticator app, or show `provisioning_uri` as a QR code for the app to
   scan. Each `\u0026` in the URI stands for `&`.

   A session that signed in more than 15 minutes ago gets `400` with the code
   `mfa.first_factor.password_required`. Send the account's password in the
   body as `{"password": "your-password"}`, with a
   `Content-Type: application/json` header.

3. Confirm with the code the app shows now:

   ```bash
   curl -X POST http://localhost:3001/api/admin/mfa/totp/verify \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"code": "123456"}'
   ```

   ```json
   {"backup_codes":["29a5a7f4...","5ea0ce05...","e3fcd23a...","dd0af84c...","83a14fa6...","5d43ca0f...","2656d3f1...","c9496281..."],"enabled":true}
   ```

   The response lists eight backup codes of 16 characters each, shortened
   here. Save them now, because no call shows them again. A wrong code answers
   `422` with `{"code":"http_422","error":"invalid TOTP code"}`.

</div>
</div>

Then sign in again. Wait for the app to show a new code first, because the
code that turned TOTP on is spent.

<div class="paths">
<div data-path="console">

1. Select your email address at the top right, then choose **Sign out**.
2. Sign in with your email and password. The page now reads **Two-factor
   verification**.
3. Enter a code from the app, or a backup code, in **Authenticator code**.
   Choose **Verify**. The dashboard opens.

   ![The Two-factor verification page, with the Authenticator code field, the Verify button and Back to sign in.](images/multi-factor-auth-sign-in.png)

</div>
<div data-path="api">

1. Sign in with `POST /api/admin/auth/login`. The answer is now the challenge
   shown in [How it works](#how-it-works). Copy its `challenge_token` into
   `CHALLENGE`.

2. Finish the sign-in with a code from the app, or with a backup code:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/mfa-verify \
     -H "Content-Type: application/json" \
     -d '{"challenge_token": "'"$CHALLENGE"'", "code": "123456"}'
   ```

   ```json
   {"csrf_token":"KyB-Ugp3...","refresh_token":"38d52799...","token":"eyJhbGci..."}
   ```

   This is a normal sign-in. Copy `token` into `TOKEN`. A wrong code answers
   `422` with `The provided verification code is invalid.` Sending the same
   challenge again answers `401` with
   `The MFA challenge has expired. Please log in again.`

</div>
</div>

Turn it off with a current code or a backup code:

<div class="paths">
<div data-path="console">

On **Two-factor authentication**, enter the code in the **Code** field above
**Turn off** and choose **Turn off**. The page reads **Not enabled on this
account.**

</div>
<div data-path="api">

Send one of the backup codes from step 3, or a current code from the app, in
place of `<backup-code>`:

```bash
curl -X POST http://localhost:3001/api/admin/mfa/totp/disable \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "<backup-code>"}'
```

The answer is `204` with no body. `GET /api/admin/mfa/status` then reads
`"enabled":false` again.

</div>
</div>

## Replace the backup codes

The console has no screen for this on the current release, so it is an API
call. Send a current six-digit code from the app:

```bash
curl -X POST http://localhost:3001/api/admin/mfa/backup-codes/regenerate \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "123456"}'
```

```json
{"backup_codes":["efc57126...","6717a219...","fbb3bae4...","9f379d72...","c653f1fb...","c18a54c5...","01e91f15...","16452059..."]}
```

The eight new codes replace all the old ones. A backup code is not accepted
here. A code from the same 30 seconds as the last code the account spent is
refused, so wait for the app to show the next one.

## Add or remove a factor

An account's first factor takes a recent sign-in. Within 15 minutes of signing
in, the session alone may add it. After that, the request body carries the
account's password as `{"password": "..."}`. `MFA_RECENT_SIGN_IN_SECS` sets the
window, as [Settings](#settings) shows. A stolen session therefore cannot add
a factor that would lock the owner out.

Once the account holds a factor, three actions need proof of one it already
holds: setting up an authenticator app, registering a passkey and removing a
passkey. The proof goes in the request body, in one of two forms:

- `{"code": "123456"}`: a current code from the authenticator app, or an
  unused backup code in the same field. A backup code used this way is spent.
- `{"proof_session_id": "<session_id>", "assertion": {...}}`: a passkey
  assertion. Get its challenge from `POST /api/admin/mfa/proof/begin`, which
  answers a `session_id` and the `options` for `navigator.credentials.get()`.
  The challenge proves a factor once and signs nobody in.

`POST /api/admin/mfa/proof/begin` on an account with no passkey answers `404`
with `{"code":"not_found","error":"no passkey is registered on this account"}`.

To replace an authenticator app:

<div class="paths">
<div data-path="console">

1. On **Two-factor authentication**, enter a current code or a backup code in
   the **Code** field above **Replace the authenticator app**.
2. Choose **Replace the authenticator app**, and scan the new QR code.
3. Enter a code from the new app and choose **Verify and turn on**. The page
   shows eight new backup codes.

</div>
<div data-path="api">

Send the proof to `POST /api/admin/mfa/totp/setup`:

```bash
curl -X POST http://localhost:3001/api/admin/mfa/totp/setup \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "123456"}'
```

The answer has the shape of step 2 in [Try it](#try-it). The new key replaces
the old one once `POST /api/admin/mfa/totp/verify` accepts a code from it, and
that answer carries eight new backup codes. Without a proof, the setup call
answers `400` with the code `mfa.totp.current_code_required`.

</div>
</div>

A wrong proof counts toward the same lockout as a wrong code.

Removing a passkey with `DELETE /api/admin/mfa/webauthn/credentials/{id}` takes
the same body. If that passkey is the account's last factor, with no
authenticator app and no backup codes, removing it turns MFA off for the
account.

A setup or a passkey registration started while the account held no factor
cannot finish once the account holds one. Start it again with a proof. TOTP
verify then answers `409` with `mfa.totp.setup_unproven`. Passkey registration
answers `409` with `mfa.webauthn.factor_added` at the complete call.

## Use passkeys

The console has no screen to register a passkey or to sign in with one. You
do this over the API, from a page of your own that calls the browser's
`navigator.credentials` functions.

Registering a passkey and marking one as the backup key need `mfa-pro`. Every
sign-in with a passkey stays free. A passkey enrolled while the license
covered it keeps working after the license lapses, for every kind of sign-in
on this page. Listing, renaming and removing a passkey, and clearing its
backup mark, are free too. Without `mfa-pro`, the register routes answer `402`
with this body:

```json
{"error": "payment_required", "plugin": "mfa", "feature": "feature:mfa-pro", "upgrade_url": ""}
```

:::caution[Turn on an authenticator app before the first passkey]
A password sign-in challenges an account that holds a passkey. The console
finishes that challenge only with a code from an authenticator app or a backup
code. An account whose only factor is a passkey has neither, so it can sign in
only over the API. Turn on the authenticator app first, which also gives the
account its backup codes. Register the passkey after it.

An account that is already passkey-only can add the app in the console with
**Confirm with a passkey**. Over the API:

1. Sign in with the passkey through passwordless sign-in.
2. Send a passkey proof to `POST /api/admin/mfa/totp/setup`, as
   [Add or remove a factor](#add-or-remove-a-factor) shows.
3. Verify a code from the new key with `POST /api/admin/mfa/totp/verify`. The
   answer carries eight backup codes.

A password sign-in then finishes with a code from the app.
:::

Every WebAuthn route comes in a begin and complete pair:

1. Call the `begin` route. It returns a `session_id` and the `options` to pass
   to the browser's `navigator.credentials.create()` or
   `navigator.credentials.get()`.
2. Send the browser's credential as the JSON body of the `complete` route,
   with `?session_id=<session_id>` in the query.

Registration takes an optional `&name=` in the query of the complete call. It
answers `201` with `{"registered": true}`. A passkey sent with no name is
called `Passkey`.

To finish a password sign-in's challenge with a passkey:

1. Send `{"challenge_token": "<challenge_token>"}` to
   `POST /api/admin/mfa/webauthn/auth/begin`.
2. Call `POST /api/admin/mfa/webauthn/auth/complete` with
   `?challenge_token=<challenge_token>&session_id=<session_id>` in the query.
   It answers `{"token": "eyJhbGci..."}`.

Neither call needs a session. A challenge already finished, by a code or a
passkey, answers `401` with `invalid challenge token`.

Passwordless sign-in starts at `POST /api/admin/auth/webauthn/login/begin`.
Its complete call answers with a session:

```json
{
  "token": "eyJhbGci...",
  "user_id": "5f0c7b1e-1d2a-4c3b-9e8f-0a1b2c3d4e5f",
  "email": "you@example.com",
  "expires_in": 900
}
```

`expires_in` is the token's lifetime in seconds, set by `JWT_EXPIRY_SECS`.

`GET /api/admin/mfa/webauthn/credentials` lists the person's passkeys, 50 to a
page by default:

```json
{"data":[],"limit":50,"offset":0,"total_count":0}
```

Each item in `data` has its `id`, `name`, `is_backup`, `created_at` and
`last_used_at`. Once a passkey is registered, `GET /api/admin/mfa/status` reads
`"has_passkeys": true`.

To mark a passkey as the backup key, send `{"is_backup": true}` to
`PUT /api/admin/mfa/webauthn/credentials/{id}/backup`. Recovery sign-in accepts
only a backup key. Its begin call answers `400` with
`no backup security key registered` when the person has none.

A cross-device sign-in starts at
`POST /api/admin/auth/webauthn/cross-device/start`. It returns a `session_id`,
a `qrcode_url` and `expires_at`, and expires two minutes after it starts.

A password reset removes the account's passkeys unless the person clears
**Remove my passkeys** on the reset page. A passkey someone else added then
stops working.

## Reset someone's MFA

The console has no screen for this on the current release, so it is an API
call. A super admin who works across every tenant can turn off another
person's MFA. Do this when someone lost both their phone and their backup
codes. Copy the person's `id` from `GET /api/admin/users`:

```bash
curl -X POST http://localhost:3001/api/admin/mfa/admin-reset \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "5f0c7b1e-1d2a-4c3b-9e8f-0a1b2c3d4e5f", "reason": "Lost device, identity checked by phone"}'
```

```json
{"disabled":true,"target_user":"5f0c7b1e-1d2a-4c3b-9e8f-0a1b2c3d4e5f"}
```

The reset removes the person's authenticator app, backup codes and passkeys.
`reason` is required and recorded with the reset. The person then signs in
with their password alone and enrolls again.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `WEBAUTHN_RPID` | The domain passkeys are bound to, such as `admin.example.com`. | `DOMAIN`, then `localhost` |
| `WEBAUTHN_RP_DISPLAY_NAME` | The name an authenticator shows for your instance. | `LyEve` |
| `WEBAUTHN_RP_ORIGINS` | Comma-separated origins allowed to use passkeys. List a console development server's origin here. | `https://<rpid>` |
| `MFA_TOTP_ISSUER` | The name shown against the entry in an authenticator app. | the value of `WEBAUTHN_RP_DISPLAY_NAME` |
| `MFA_RECENT_SIGN_IN_SECS` | How long after signing in a session may add its first factor without the password. Whole seconds from 60 to 3600. Any other value is logged and the default applies. Set it in the environment or in `lyeve.yaml`. The console cannot change it. | `900` |
| `PUBLIC_URL` | Base URL for the cross-device QR code when the request has no `Origin` header. | `https://localhost` |

Changing `WEBAUTHN_RPID` makes every passkey already registered unusable. The
relying party settings take effect at restart. The issuer name and the token
lifetime take effect without one. If you set `LYEVE_PLUGINS`, include `mfa` in
it.

## Routes

The routes under `/api/admin/mfa` act on the signed-in person and need a
session, except the two under `/api/admin/mfa/webauthn/auth`. An admin token
is refused on all of them. Those two and the routes under
`/api/admin/auth/webauthn` run before a session exists. They are public, each
with its own rate limit.

<details>
<summary>Enrollment, passkeys and sign-in routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/mfa/status` | signed in | Whether MFA is on, and the person's passkeys |
| `POST` | `/api/admin/mfa/totp/setup` | signed in | Start TOTP enrollment |
| `POST` | `/api/admin/mfa/totp/verify` | signed in | Confirm enrollment with a code and get backup codes |
| `POST` | `/api/admin/mfa/totp/disable` | signed in | Turn TOTP off with a current code or a backup code. `204` |
| `POST` | `/api/admin/mfa/backup-codes/regenerate` | signed in | Replace the backup codes |
| `POST` | `/api/admin/mfa/webauthn/register/begin` | signed in | Start registering a passkey |
| `POST` | `/api/admin/mfa/webauthn/register/complete` | signed in | Finish registering a passkey. `201` |
| `POST` | `/api/admin/mfa/proof/begin` | signed in | Start a passkey check that proves a factor before one is added or removed |
| `POST` | `/api/admin/mfa/webauthn/auth/begin` | public | Start finishing a password sign-in's challenge with a passkey |
| `POST` | `/api/admin/mfa/webauthn/auth/complete` | public | Finish a password sign-in's challenge with a passkey and get a token |
| `GET` | `/api/admin/mfa/webauthn/credentials` | signed in | List the person's passkeys |
| `PUT` | `/api/admin/mfa/webauthn/credentials/{id}/name` | signed in | Rename a passkey |
| `PUT` | `/api/admin/mfa/webauthn/credentials/{id}/backup` | signed in | Mark or unmark a passkey as the backup key |
| `DELETE` | `/api/admin/mfa/webauthn/credentials/{id}` | signed in | Remove a passkey |
| `POST` | `/api/admin/mfa/admin-reset` | `super_admin` | Turn off another person's MFA |
| `POST` | `/api/admin/auth/mfa-verify` | public | Exchange a challenge and a code for a session |
| `POST` | `/api/admin/auth/webauthn/login/begin` | public | Start passwordless sign-in |
| `POST` | `/api/admin/auth/webauthn/login/complete` | public | Finish passwordless sign-in and get a token |
| `GET` | `/api/admin/auth/webauthn/conditional` | public | Start a sign-in offered through browser autofill |
| `POST` | `/api/admin/auth/webauthn/recovery/begin` | public | Start a sign-in with the backup security key |
| `POST` | `/api/admin/auth/webauthn/recovery/complete` | public | Finish a recovery sign-in |
| `POST` | `/api/admin/auth/webauthn/cross-device/start` | public | Start a cross-device sign-in and get a QR code URL |
| `GET` | `/api/admin/auth/webauthn/cross-device/{sessionID}/status` | public | Poll a cross-device sign-in |
| `GET` | `/api/admin/auth/webauthn/cross-device/{sessionID}/qr` | public | Fetch the QR code payload |
| `POST` | `/api/admin/auth/webauthn/cross-device/complete` | public | Approve a cross-device sign-in from the phone |

</details>

## Limits and errors

At the password step (`POST /api/admin/auth/login` and `POST /api/v1/auth/token`):

| Status | Message | Cause |
|---|---|---|
| `503` | `Multi-factor authentication is temporarily unavailable. Please try again later.`, code `AUTH_MFA_STORE_ERROR` | The account's second factors could not be read. The password is not refused and no session is issued, so try again. |

At sign-in (`POST /api/admin/auth/mfa-verify`):

| Status | Message | Cause |
|---|---|---|
| `422` | `The provided verification code is invalid.`, code `AUTH_MFA_INVALID_CODE` | The code is wrong and is not an unused backup code. A wrong six-digit code counts toward the lockout even while backup codes cannot be read. |
| `401` | `The MFA challenge has expired. Please log in again.`, code `AUTH_CHALLENGE_EXPIRED` | The challenge was used already or is more than five minutes old. |
| `429` | `Too many MFA verification attempts. Please log in again to receive a new challenge.` | 5 wrong codes for the account within 15 minutes, or 5 tries on one challenge. |
| `401` | code `UNAUTHORIZED` | The account was deleted, disabled or expired after the password step. |
| `503` | code `DATABASE_ERROR` | The engine could not read the account, so it gave no session. Sign in again. |

On the routes under `/api/admin/mfa`:

| Status | Message | Cause |
|---|---|---|
| `422` | `invalid TOTP code` or `invalid code` | The code is wrong or was already used. |
| `429` | `too many verification attempts, try again later` | More than 5 code checks in 5 minutes. |
| `429` | `account temporarily locked due to too many failed attempts` | 10 failures in a row lock code checks for 30 minutes. |
| `429` | `too many setup attempts, try again later` | A fourth authenticator setup within an hour. |

Adding the first factor to an account answers these codes in the `code` field
when the sign-in is older than the window:

| Status | Code | Cause |
|---|---|---|
| `400` | `mfa.first_factor.password_required` | The body carries no password. Send it, or sign in again. |
| `422` | `mfa.first_factor.password_invalid` | The password is wrong. |
| `403` | `mfa.first_factor.sign_in_required` | The account has no password to give, such as one that signs in through an identity provider. Sign in again. |

Adding or removing a factor on an account that already holds one answers these
codes in the `code` field:

| Status | Code | Cause |
|---|---|---|
| `400` | `mfa.totp.current_code_required` | Authenticator setup sent no proof. |
| `422` | `mfa.totp.current_code_invalid` | Authenticator setup sent a proof that matches no factor the account holds. |
| `400` | `mfa.webauthn.proof_required` | Passkey registration or removal sent no proof. |
| `422` | `mfa.webauthn.proof_invalid` | Passkey registration or removal sent a proof that matches no factor the account holds. |
| `409` | `mfa.totp.setup_unproven` | The authenticator setup started without proof, before the account held a factor. Start it again. |
| `409` | `mfa.webauthn.factor_added` | The passkey registration started without proof, and the account gained a factor before it finished. Start it again. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `429` | `Too many failed password attempts. Try again later.` | A first factor was refused because the account's password lockout is reached. |
| `400` | `no pending TOTP enrollment` | Verify was called with no setup waiting, such as before any setup or after a turn-off. |
| `400` | `MFA not enabled` | Disable or regenerate was called on an account without MFA. |
| `409` | `The authenticator setup changed while this code was checked. Start setup again.` | Another setup, verify or turn-off changed the pending key while TOTP verify checked the code. |
| `401` | `invalid challenge token` | A passkey tried to finish a challenge that was used already, ran out or belongs to another tenant's domain. |
| `403` | `admin-reset requires platform-level super_admin (no tenant scope)` | A super admin acting in one tenant called the reset. |
| `503` | `WebAuthn not configured` | A passkey route was called while passkeys cannot run. |
| `402` | `payment_required` | Registering a passkey, or marking one as the backup key, without `mfa-pro`. |
| `404` | `no passkey is registered on this account` | A passkey proof was started on an account with no passkey. |
| `503` | `failed to delete credential` | Removing a passkey failed on the server. Nothing was removed, so try again. |

</details>

## Troubleshooting

- **The browser refuses to create a passkey.** `WEBAUTHN_RPID` must be the
  console's domain or a parent of it. The page's origin must be in
  `WEBAUTHN_RP_ORIGINS`.
- **The console asks for your password before it shows the QR code.** You
  signed in more than 15 minutes ago. Enter the password, or sign out and in
  again.
- **The console reads "Could not confirm the passkey."** The instance refused
  the passkey. Check that the console's origin is in `WEBAUTHN_RP_ORIGINS`,
  and restart after you add it. Or confirm with a code in **Or enter a code**
  instead.
- **The QR code points at `https://localhost`.** Set `PUBLIC_URL` to the
  instance's public address.
- **Someone is locked out of every factor.** A super admin resets their MFA,
  as [Reset someone's MFA](#reset-someones-mfa) shows, and they enroll again.

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [Trusted devices](trusted-devices.md): score the risk of each sign-in and
  review the login history. The risk score never asks for a second factor on
  its own.
- [Admin tokens](../how-to/admin-tokens.md): creating one asks for an MFA code
  when the account has MFA.
- [Harden your instance](../how-to/secure-your-instance.md).
