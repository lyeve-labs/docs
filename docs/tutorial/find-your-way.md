---
title: "2. Find your way and secure your account"
description: "Read the dashboard and the sidebar, choose how the console looks, add an authenticator app, trust a device, recover a password and sign out."
sidebar:
  order: 2
covers:
  console:
    - "/admin"
    - "/admin/settings/account"
    - "/admin/settings/mfa"
    - "/admin/settings/devices"
    - "/admin/device"
    - "/login/magic-link"
    - "/auth/magic-link/verify"
    - "/forgot-password"
    - "/reset-password"
    - "/logout"
  api:
    - "GET /api/admin/auth/me"
    - "GET /api/admin/mfa/status"
    - "POST /api/admin/mfa/totp/setup"
    - "POST /api/admin/mfa/totp/verify"
    - "POST /api/admin/mfa/totp/disable"
    - "GET /api/admin/devices"
    - "POST /api/admin/devices/trust"
    - "POST /api/admin/devices/{id}/untrust"
    - "POST /api/admin/auth/device"
    - "GET /api/admin/auth/device/{user_code}"
    - "POST /api/admin/auth/device/{user_code}/approve"
    - "POST /api/admin/auth/device/{user_code}/deny"
    - "POST /api/admin/auth/magic-link/request"
    - "POST /api/admin/auth/magic-link/verify"
    - "POST /api/admin/auth/password-reset/request"
    - "POST /api/admin/auth/password-reset/confirm"
    - "POST /api/admin/auth/logout"
verified:
  engine: v0.69.2
  console: v0.35.1
---

In this lesson you learn where things are in LyEve Console, then protect the account you
created. You need the stack and the super admin from [lesson 1](run-lyeve.md). The API steps
need the session token from lesson 1's sign-in in `TOKEN`.

## Read the dashboard

> **Included free** on every install.

The **Dashboard** opens after you sign in. On a new install it holds one card, **No content
types yet**, with **New content type**, which lesson 3 uses. Once a type exists it shows
**Next steps** until the first entry, then its panels. After lesson 4 it reads like this:

![The dashboard with the 24h window chosen and Go to in the header: nothing under Needs attention, eight tiles under Right now and the start of the traffic charts.](./images/find-your-way-dashboard.png)

| Part | What it does |
|---|---|
| **Window** | Sets the period every panel covers: **6h**, **24h** or **7d**. It starts at **24h** |
| **Needs attention** | Lists what is failing or about to, each with a link to the screen that fixes it. With nothing to report, it says **Nothing needs attention in the last 24 hours.** |
| **Right now** | Tiles for **Content types**, **Entries**, **Requests**, **P95 latency**, **Failed jobs**, **Errors logged**, **Webhooks failing** and **License**. Requests, latency and errors name the window, as in **Requests, 24h**. Each tile opens its screen |
| **Traffic** | **Requests per hour** and the **Busiest endpoints**, each with its error rate |
| **What changed** | **Recent entries**, **Recent audit entries**, **Dead-lettered deliveries** and **Recent errors** |

Each panel reads the feature it reports on. A panel appears only while that feature runs on
your install, and only for a role that may read it. Once an administrator gives the dashboard a
layout of its own, as lesson 26 shows, **Edit dashboard** takes the place of the window choice.

The sidebar holds the daily work at the top: **Content**, **Schema builder**, **Flows**,
**Reviews**, **Media library** and, with a license that includes search, **Search**. The groups
**Delivery**, **Access**, **Operations**, **Insight** and **Settings** follow. [LyEve Console](../console/index.md#finding-your-way)
says what each group holds and which role sees it.

To open a page without the sidebar, choose **Go to** in the header, or press Ctrl K (Cmd K on a
Mac). Type part of the page's name and press Enter. With no match, it says **No pages match.**

## See your account and choose a color scheme

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open the account menu, which shows your address at the right of the header. Choose
   **Account and appearance**.
2. **Account** shows your **Email** and **Roles**, with buttons for **Two-factor
   authentication** and **Trusted devices**.
3. Under **Appearance**, pick **Light**, **Dark** or **System**. **System** follows your desktop
   setting. The choice holds for this browser only.

</div>
<div data-path="api">

The API holds no appearance setting, because the choice lives in the browser. Read who you are
signed in as:

```bash
curl http://localhost:3001/api/admin/auth/me \
  -H "Authorization: Bearer $TOKEN"
```

The answer carries your `id`, `email` and `roles`, such as `{"email":"you@example.com","id":"447c1aec-...","roles":["super_admin"]}`
(the `id` is shortened here).

</div>
</div>

![The account menu open: the address and role, then Account and appearance, Two-factor authentication, Trusted devices, Documentation, Support and Sign out.](./images/find-your-way-account-menu.png)

## Turn on two-factor authentication

> **Included free** on every install. Enrolling a passkey needs a license with the `mfa-pro`
> feature.

<div class="paths">
<div data-path="console">

1. Open the account menu and choose **Two-factor authentication**. The page says
   **Two-factor authentication is off for this account.**
2. Choose **Turn on two-factor authentication**. If you signed in a while ago, the page first
   asks for your **Password**. Enter it and choose **Turn on two-factor authentication** again.
3. Scan the QR code with an authenticator app, or type the **Manual entry secret** into it.
4. Enter **The 6-digit code from the app** and choose **Verify and turn on**.
5. The page says **Two-factor authentication is on** and shows eight backup codes. Save them,
   or choose **Copy all codes**, then choose **Done**. They are not shown again.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/mfa/status \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/mfa/totp/setup \
  -H "Authorization: Bearer $TOKEN"
```

The status answers `{"enabled":false,"has_passkeys":false,"passkeys":[]}`. The setup answer
carries a `secret` and a `provisioning_uri`. Add the secret to your app, then confirm with the
code it shows:

```bash
curl -X POST http://localhost:3001/api/admin/mfa/totp/verify \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code": "123456"}'
```

The answer is `{"enabled": true, "backup_codes": [...]}` with eight codes. Save them. A wrong
code answers 422 with `invalid TOTP code`.

</div>
</div>

![Two-factor authentication is turned on: the QR code, the code typed from the app, and the backup codes with Copy all codes.](./media/find-your-way-mfa-on.mp4)

From the next sign-in, the console asks for an **Authenticator code** after your password. The
API sign-in answers `"mfa_required": true` with a `challenge_token` and no session. Send the
token and a code to `POST /api/admin/auth/mfa-verify` as `{"challenge_token": "...", "code": "..."}`
to get the session.

With two-factor on, the page shows two forms, each with a **Code** field. A current code from
the app or a backup code works in either:

- **Replace the authenticator app** moves you to another phone. The new key replaces the current
  one once you verify a code from it.
- **Turn off** stops asking for the code. The API does the same with
  `POST /api/admin/mfa/totp/disable` and `{"code": "..."}`, which answers 204.

[Multi-factor authentication](../features/multi-factor-auth.md) covers passkeys, backup codes
and resetting someone else's factor.

## Trust this device

> **Requires** a license with the `device-fingerprint` feature.

A trusted device signs in without the extra check a risky sign-in gets.

<div class="paths">
<div data-path="console">

1. Open the account menu and choose **Trusted devices**.
2. Under **This device**, enter a name in **Name this device**, such as `Work laptop`. The field
   suggests a name from your browser, such as `Chrome on Linux`. Choose **Trust this device**.
3. The page says **This device is already trusted, as Work laptop.** The device appears under
   **Your trusted devices**, marked **Looks like this one**, with when it was **Last seen** and
   **Added**.
4. To forget a device, choose its trash button, then **Forget** in the dialog.

Each browser counts as its own device, so open the page in each browser you want to trust.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/devices/trust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label": "Work laptop"}'

curl http://localhost:3001/api/admin/devices \
  -H "Authorization: Bearer $TOKEN"
```

The trust call answers the new `device_id` and its `label`. The list answers each device under
`data`, with its `id`, `label`, `user_agent`, `last_seen_at` and `created_at`, and the count in
`total_count`. Add `?q=laptop` to find a device by its name or browser.

Forget a device with `POST /api/admin/devices/{id}/untrust`, using the `id` from the list. It
answers 204.

</div>
</div>

On an install without the feature, the account menu has no **Trusted devices** entry. The page
itself shows a card that says **Not included in your license.**, with **How to enable it**. With
the license, it shows the form and the list.

![Trusted devices on a free install: a card that says Not included in your license, with How to enable it.](./images/find-your-way-devices-free.png)

![Trusted devices with a license: this browser is named Work laptop and trusted, and it appears in the list.](./media/find-your-way-devices-licensed.mp4)

[Trusted devices](../features/trusted-devices.md) explains the risk scoring, brute-force blocks
and login history.

## Approve a sign-in from a command-line tool

> **Included free** on every install.

A tool on a machine without a browser signs in by showing you a short code. You approve the
code in the console, and the tool receives a session with your roles.

<div class="paths">
<div data-path="console">

1. The tool shows a code, such as `WDJB-MJHT`, and a link to the console's
   **Approve a device sign-in** page. Open the link while signed in. If you have only the code,
   open `/admin/device`, enter it in **Code from the device** and choose **Continue**.
2. Under **Sign-in request**, check that **Code** matches the code the tool shows. The card also
   names the **Client (unverified)**, where it was **Requested from**, the **Session roles**,
   how long the **Session lasts** and when the **Code expires**.
3. Enter **Your password**. Once two-factor is on, the field is **Authentication code** and takes
   a code from your app instead.
4. Choose **Approve**. The page says **Device signed in**. Choose **Deny** if you did not start
   this sign-in yourself, and the page says **Sign-in denied**.

</div>
<div data-path="api">

The tool starts the sign-in with no credential, and names itself in `client_name`:

```bash
curl -X POST http://localhost:3001/api/admin/auth/device \
  -H "Content-Type: application/json" \
  -d '{"client_name": "lyeve on my laptop"}'
```

The answer carries a `device_code` for the tool and a `user_code` for you, such as `DQBE-JNNB`.
It also carries `verification_uri_complete`, the console link with the code in it. Both codes
last 600 seconds. Look the request up, then approve it:

```bash
curl http://localhost:3001/api/admin/auth/device/<user_code> \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/auth/device/<user_code>/approve \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"password": "<your password>"}'
```

The approval answers `{"status":"approved"}`. Once two-factor is on, send `mfa_code` in place of
`password`. A password alone is then refused with 403 and
`mfa_code is required: this account has MFA enrolled.`
`POST /api/admin/auth/device/<user_code>/deny` refuses the sign-in and answers
`{"status":"denied"}`.

The tool collects its session by posting `{"device_code": "..."}` to
`POST /api/admin/auth/device/token`. After the approval, that answers a `token` that lasts 900
seconds.

</div>
</div>

![A device sign-in is approved: the Sign-in request card shows the code, the password is entered, Approve is chosen and the page reads Device signed in.](./media/find-your-way-device-approve.mp4)

The engine builds the link from `LYEVE_CONSOLE_URL`, which the Compose file sets.

## Sign in with an email link

> **Included free** on every install.

Magic link sign-in sends a single-use link instead of asking for a password. It needs a way to
send email. Until lesson 12 sets one up, the request answers the same and no mail leaves.

A link signs in an account someone added after setup, such as the editor you add in
[lesson 16](users-and-roles.md). On the current release, the super admin from lesson 1 has no
tenant, so a link for that account is refused when you open it.

<div class="paths">
<div data-path="console">

1. On **Sign in**, choose **Email me a sign-in link**.
2. Enter your **Email** and choose **Email me a link**. The page says a sign-in link is on its
   way if an account exists for that address. It works once and expires in a few minutes.
3. Open the link from the email. On **Sign in with your link**, choose **Continue**. An account
   with a second factor is asked for its **Authenticator code** on the same page.

An account that cannot sign in with a link, such as your super admin, gets **You cannot sign in
to this account with an emailed link. Sign in with your password instead.** at step 3.

A link that was used or has expired says **This sign-in link no longer works. Request a new
one.** Choose **Request a new link** to start again.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/auth/magic-link/request \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com"}'
```

The answer is `{"message":"if the email exists, a magic link has been sent"}`, for any address.
Redeem the `token` from the emailed link:

```bash
curl -X POST http://localhost:3001/api/admin/auth/magic-link/verify \
  -H "Content-Type: application/json" \
  -d '{"token": "<token from the link>"}'
```

A used or expired token answers 400 with `invalid or expired magic link`. An account that cannot
sign in with a link, such as your super admin, answers 403 with `authentication failed`.

</div>
</div>

![A sign-in link is requested for sam@example.com, then opened from the email, and Continue signs in.](./media/find-your-way-magic-link.mp4)

[Magic link sign-in](../features/magic-link-sign-in.md) covers sign-up by link and the rate
limits.

## Reset a forgotten password

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. On **Sign in**, choose **Forgot password?**.
2. Enter your **Email** and choose **Email me a reset link**. The page says a reset link is on
   its way if an account exists for that address. The link works once and expires in an hour.
3. Open the link. On **Choose a new password**, enter it in **New password** and **Confirm new
   password**. It needs at least 12 characters. **Remove my passkeys** is ticked, which is the
   safe choice.
4. Choose **Save**. The page says **Password changed**. Choose **Sign in** and use the new
   password.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/auth/password-reset/request \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com"}'

curl -X POST http://localhost:3001/api/admin/auth/password-reset/confirm \
  -H "Content-Type: application/json" \
  -d '{"token": "<token from the link>", "password": "<a new password>"}'
```

The confirmation answers `{"message":"Password has been reset successfully.","passkeys_removed":0}`.
A password under 12 characters answers 422 with `AUTH_PASSWORD_TOO_SHORT`. Add
`"remove_passkeys": false` to keep your passkeys.

</div>
</div>

![A password reset is requested, the link from the email opens Choose a new password, the new password is saved, and the page offers Sign in.](./media/find-your-way-reset-password.mp4)

Every session the account held ends when the password changes. A request with an old token then
answers 401 with `session invalidated`. [Password reset](../features/password-reset.md) has the
limits and what to check when no mail arrives.

## Sign out

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open the account menu and choose **Sign out**.
2. The console ends the session on the engine and opens **Sign in**.

If the engine cannot end the session, the console keeps you signed in and opens a **Sign out**
page with the reason. Choose **Try again** there. The same page opens if you type `/logout` into
the address bar, and its **Sign out** button signs you out.

</div>
<div data-path="api">

Send the session token and the `refresh_token` from your sign-in:

```bash
curl -X POST http://localhost:3001/api/admin/auth/logout \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "<your refresh token>"}'
```

The answer is `{"message":"logged out"}`. The token then answers 401 with
`session invalidated`, and the refresh token answers 401 with `AUTH_SESSION_REVOKED`.

</div>
</div>

## Next

- [3. Model your content](model-content.md): create the content types of the travel guide.
- [LyEve Console](../console/index.md): the sidebar and what each role sees.
- [Secure your instance](../how-to/secure-your-instance.md): the settings a public instance needs.
