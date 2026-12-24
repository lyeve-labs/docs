---
title: Sign in from a command-line tool
description: Let a script or terminal tool sign in as you. The tool shows a short code, you approve it in LyEve Console, and the tool gets a session.
sidebar:
  order: 24
covers:
  console: ["/admin/device"]
  api: ["GET /api/admin/auth/device/{user_code}", "GET /api/admin/auth/me", "POST /api/admin/auth/device", "POST /api/admin/auth/device/token", "POST /api/admin/auth/device/{user_code}/approve", "POST /api/admin/auth/device/{user_code}/deny"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

A command-line tool often runs where no browser is open. It might be a script
on a build server, or a terminal on a remote machine. Device sign-in lets that
tool sign in as you without ever seeing your password.

The tool asks the engine for a sign-in and shows you a short code. You open
LyEve Console in any browser, check the code and approve it. The tool then
receives a session that acts as you, with your roles.

:::tip[Best for]
- **A tool a person runs.** A command-line tool, a terminal session or a
  local script that should act as the person at the keyboard.
- **Machines without a browser.** The code is approved on another device,
  such as your laptop or phone.
- **Short work.** The session lasts 15 minutes by default and cannot be
  renewed, so a forgotten tool stops working soon.
:::

:::note[Use something else when]
- A job runs unattended, such as a CI pipeline. Give it an
  [admin token](../how-to/admin-tokens.md), which nobody has to approve.
- A site or app reads content. Use an [API key](api-keys.md) on the Content
  API.
:::

## Who can approve

Only an admin or a super admin can approve a sign-in. They approve from a
signed-in session: the console in a browser, or their session token on the
API. An API key or an admin token cannot approve one.

The tool's session gets the approver's roles in the tenant the approver is
working in. The approval page names both before you decide. A person with
any other role sees **You cannot approve this sign-in** instead.

## Turn it on

Device sign-in is on in every install. It needs one setting:
`LYEVE_CONSOLE_URL`, the address people open the console at. The engine
builds the approval link from it.

| Where the engine runs | `LYEVE_CONSOLE_URL` unset | `LYEVE_CONSOLE_URL` set |
|---|---|---|
| Outside production | The link points at `http://localhost:5173` | The link points at your console |
| Production | Every start answers `503` with `Device sign-in is not configured on this engine.` | The link points at your console. It must use `https` |

See [Network and proxies](../reference/configuration.md#network-and-proxies)
for the setting. The examples below use the stack from
[Run the engine and the console together](../getting-started/engine-and-console.md),
where both answer on `http://localhost:8080`.

## How it works

| Step | Who | What happens |
|---|---|---|
| Start | The tool | It sends its own name to the engine. The engine answers with two codes and a link. The long `device_code` stays secret in the tool. The short `user_code` is for you |
| Show | The tool | It prints the link and the short code, such as `JXWD-6T62` |
| Approve | You | You open the link in the console, check the request, confirm it is you, and choose **Approve** or **Deny** |
| Poll | The tool | It asks the engine every few seconds whether the request was decided. It sends the `device_code` each time |
| Use | The tool | Once you approve, its next poll gets a session token. The token works on the Admin API until it expires |

A short code lasts ten minutes. The tool polls every five seconds unless the
engine asks it to slow down.

## Try it

This walks one sign-in end to end. The tool's side uses `curl`. The
approval can be done in the console or with the API.

### 1. Start the sign-in

Starting a sign-in and polling for it are the tool's work, so they are API
only. Neither call needs a session.

```bash
curl -X POST http://localhost:8080/api/admin/auth/device \
  -H "Content-Type: application/json" \
  -d '{"client_name": "deploy script on build-box"}'
```

```json
{
  "device_code": "2p64oMzUHF9q...",
  "user_code": "JXWD-6T62",
  "verification_uri": "http://localhost:8080/admin/device",
  "verification_uri_complete": "http://localhost:8080/admin/device?code=JXWD-6T62",
  "expires_in": 600,
  "interval": 5
}
```

The `device_code` is shortened here. Each field means this:

- `client_name` is the name you send. The approver sees it, so make it say
  which tool and which machine. It takes 1 to 64 printable characters.
- `device_code` is the tool's secret. Keep it out of logs and never show it.
- `user_code` is what the person types. Show it with the link.
- `verification_uri_complete` is the link with the code already in it.
  Opening it skips typing the code.
- `expires_in` is how many seconds the code lasts.
- `interval` is how many seconds to wait between polls.

### 2. Approve it

<div class="paths">
<div data-path="console">

1. Open the link the tool printed. Or open `/admin/device` in the console
   yourself. If you are signed out, the console asks you to sign in first,
   then brings you back with the code.
2. If the code is not filled in, type it in **Code from the device** and
   choose **Continue**. Upper or lower case both work, with or without the
   dash.

   ![The Approve a device sign-in page with the Enter the code card, the Code from the device field and the Continue button.](images/features-sign-in-from-a-command-line-tool-enter.png)

3. Read the **Sign-in request** card. Check that **Code** matches the code
   your terminal shows. The card lists each value in the table below.
4. Enter **Your password**. If your account has two-factor authentication,
   the field is **Authentication code** instead. Enter the current code from
   your authenticator app.
5. Choose **Approve**. The page shows **Device signed in**. To refuse the
   request, choose **Deny**, and the page shows **Sign-in denied**. Deny
   needs no password.

   ![The Sign-in request card with the code, the client name, both addresses, the tenant, the session roles and length, the warning, the Your password field, and the Deny and Approve buttons.](images/features-sign-in-from-a-command-line-tool-pending.png)

| Row | What it shows |
|---|---|
| **Code** | The short code, as the engine stored it |
| **Client (unverified)** | The `client_name` the tool sent. Any tool can send any name, so never trust it alone |
| **Requested from** | The address the tool started from, as the engine saw it |
| **Your address** | Your own address. When it matches the tool's, it adds **(the same address)** |
| **Requested** | How long ago the tool started |
| **Signs in to** | The tenant the session will act in. It reads **No tenant (engine-wide account)** when there is none |
| **Session roles** | The roles the session will carry, which are yours in that tenant |
| **Session lasts** | How long the session token works, 15 minutes by default |
| **Code expires** | How long is left to decide |

A wrong password or code keeps the request open, and you can try again.
The field says **That password is not right.** or **That code is not
right. Enter the current code from your authenticator app.**

![A device sign-in is approved: the Sign-in request card shows the code, the password is entered, Approve is chosen and the page reads Device signed in.](../tutorial/media/find-your-way-device-approve.mp4)

</div>
<div data-path="api">

Use a session token from your own sign-in in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.
An API key or an admin token is refused with `403` and
`A device sign-in is approved from a signed-in session.`

1. Look up the request by its short code:

   ```bash
   curl http://localhost:8080/api/admin/auth/device/43G4-8U5B \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {
     "user_code": "43G4-8U5B",
     "client_name": "report exporter",
     "requester_ip": "10.39.0.4",
     "approver_ip": "10.39.0.4",
     "same_address": true,
     "created_at": "2026-12-21T02:53:25.096425Z",
     "expires_at": "2026-12-21T03:03:25.096425Z",
     "tenant_id": "default",
     "roles": ["super_admin"],
     "session_expires_in": 900
   }
   ```

   The code may be typed in any case, with or without the dash.
   `session_expires_in` is in seconds.

2. Approve it with your password:

   ```bash
   curl -X POST http://localhost:8080/api/admin/auth/device/43G4-8U5B/approve \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"password": "your-password"}'
   ```

   ```json
   {"status":"approved"}
   ```

   If your account has two-factor authentication, send
   `{"mfa_code": "123456"}` with the current code instead. A password is
   then refused with `403` and
   `mfa_code is required: this account has MFA enrolled.` Without either
   field, an account with no second factor gets `403` and
   `password is required to confirm this change.`

3. Or refuse it. Deny takes an empty JSON body:

   ```bash
   curl -X POST http://localhost:8080/api/admin/auth/device/43G4-8U5B/deny \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{}'
   ```

   ```json
   {"status":"denied"}
   ```

</div>
</div>

### 3. Poll for the session

The tool polls with its `device_code` every `interval` seconds:

```bash
curl -X POST http://localhost:8080/api/admin/auth/device/token \
  -H "Content-Type: application/json" \
  -d '{"device_code": "2p64oMzUHF9q..."}'
```

While nobody has decided, the answer is `400` with this body:

```json
{"error":"authorization_pending","error_description":"Waiting for the sign-in to be approved in the admin."}
```

Wait `interval` seconds and poll again. A poll that comes too soon gets
`slow_down` and a new, longer `interval`:

```json
{"error":"slow_down","error_description":"Polling too fast. Wait the interval between polls.","interval":10}
```

Use the new `interval` from then on. Each early poll adds five seconds, up
to 60.

Once you approve, the next poll answers `200` with the session:

```json
{
  "token": "eyJhbGciOiJF...",
  "token_type": "Bearer",
  "expires_in": 900,
  "expires_at": "2026-12-21T03:08:05Z",
  "user": {"email": "you@example.com", "roles": ["super_admin"], "...": "..."}
}
```

The token and the user are shortened here. The engine hands out the token
once. A poll after that gets `expired_token`.

### 4. Use the token

The tool sends the token as a bearer token on the Admin API:

```bash
curl http://localhost:8080/api/admin/auth/me \
  -H "Authorization: Bearer $DEVICE_TOKEN"
```

```json
{"email":"you@example.com","id":"447c1aec-...","roles":["super_admin"]}
```

The `id` is shortened here. This shows the tool is signed in as you.

The token acts as a signed-in session, so it reaches the routes a person
reaches, with the roles the approval page showed. It lasts `expires_in`
seconds, set by `JWT_EXPIRY_SECS` (900 by default). The answer carries no
refresh token. When the token expires, the tool starts a new sign-in.

## Outcomes

Each outcome shows on the approval page, and the tool hears it on its next
poll.

| What happened | The console shows | The tool's poll answers |
|---|---|---|
| You approved | **Device signed in**. The device is now signed in as you | `200` with the session |
| You denied | **Sign-in denied** | `access_denied`, `The sign-in was denied.` |
| Ten minutes passed | **This code has expired**, with a field to try another code | `expired_token` |
| Someone decided it already | **Already decided**, with a field to try another code | The answer for that decision |
| The code was never issued or is mistyped | **No sign-in is waiting for this code**, with the typed code kept in the field | Nothing, because the tool's code is not involved |
| You are not an admin or super admin | **You cannot approve this sign-in** | `authorization_pending` until the code expires |
| Too many requests from your address | A busy notice and a **Try again** button | `authorization_pending` |
| The engine did not answer | **Temporarily unavailable** and a **Try again** button | Nothing |

A code in the wrong shape never reaches the engine. A code has eight letters
and digits, and never uses 0, O, 1, I or L, which read alike.

Over the API, a lookup answers `404` for an unknown, expired or decided code.
Its `reason` field says which one: `unknown`, `expired` or `decided`. A
second approve or deny answers `409` with
`This sign-in was already approved or denied.`

## Routes

| Method | Path | Who | Does |
|---|---|---|---|
| `POST` | `/api/admin/auth/device` | Anyone, rate limited | Start a sign-in from `{"client_name": "..."}`. Answers the two codes, the links, `expires_in` and `interval` |
| `POST` | `/api/admin/auth/device/token` | Anyone, rate limited | Poll with `{"device_code": "..."}` until the sign-in is decided |
| `GET` | `/api/admin/auth/device/{user_code}` | `admin` or `super_admin`, signed-in session, rate limited | Look up a pending sign-in |
| `POST` | `/api/admin/auth/device/{user_code}/approve` | `admin` or `super_admin`, signed-in session, rate limited | Approve it with `password`, or `mfa_code` when the account has two-factor authentication |
| `POST` | `/api/admin/auth/device/{user_code}/deny` | `admin` or `super_admin`, signed-in session, rate limited | Refuse it |

Approvals, denials and each handed-out session are written to the
[audit log](audit-log.md) with the resource type `device_login`. The actions
are `auth.device_login.approve`, `auth.device_login.deny`,
`auth.device_login.exchange` for a session handed out, and
`auth.device_login.refused` for an approval the engine would not honor. Each
entry names the client and the address the tool started from.

## Limits and errors

| Limit | Value |
|---|---|
| A short code lasts | 10 minutes |
| Polling interval | 5 seconds to start, up to 60 after `slow_down` |
| Open sign-ins from one address | 10. An IPv6 address counts by its `/64` |
| Open sign-ins from one IPv6 `/48` | 50 |
| Open sign-ins on the whole install | 1,000 |
| Starts per address | 0.2 a second, in bursts of up to 5 |
| Polls, lookups, approvals and denials per address | 1 a second, in bursts of up to 10 |
| A session lasts | `JWT_EXPIRY_SECS`, 900 seconds by default |

The per-address request rates are defaults. `PUBLIC_RATE_LIMITS` changes
them, as [Rate limiting](rate-limiting.md#give-a-public-route-its-own-limit)
shows.

| Status | Message | What to do |
|---|---|---|
| `422` | `client_name is required.` | Send a name |
| `422` | `client_name must be at most 64 characters.` | Shorten the name |
| `422` | `client_name must be printable text.` | Remove control characters from the name |
| `400` | `The body must be a JSON object with client_name.` | Send a JSON object |
| `429` | `Too many sign-ins from this address are waiting for approval. Approve, deny or let them expire first.` | Decide or wait out the open ones |
| `429` | `Too many sign-ins from this network are waiting for approval. Approve, deny or let them expire first.` | The same, for an IPv6 `/48` |
| `503` | `Too many sign-ins are waiting for approval. Try again in a few minutes.` | The install is full. Wait the `Retry-After` seconds |
| `503` | `Device sign-in is not configured on this engine.` | Set `LYEVE_CONSOLE_URL` |
| `400` | `invalid_request`, `The body must be a JSON object with device_code.` | Send the `device_code` from the start |
| `400` | `invalid_grant`, `The device code is not recognized.` | The tool sent a wrong code. Start again |
| `400` | `expired_token`, `The sign-in expired or was already used. Start it again.` | Start a new sign-in |
| `400` | `access_denied`, `The sign-in was not approved by an account that can use it.` | See below |
| `403` | `The password is not valid.` | Enter your current password |
| `403` | `The MFA code is not valid.` | Enter the code your authenticator app shows now |
| `403` | `This MFA code was already used. Wait for the next one.` | Wait for the app to show a new code |
| `403` | `This account's only second factor is a passkey, which cannot confirm this change.` | Add an authenticator app to the account. A passkey cannot confirm an approval |
| `429` | `Too many failed password attempts. Try again later.` | Wrong passwords count toward the account's sign-in lockout. Wait for it to lift |
| `429` | `Too many MFA attempts. Try again later.` | Wrong codes count toward the account's code lockout. Wait for it to lift |

The engine checks the approver's account again when the tool collects the
session. It hands out nothing, and answers `access_denied`, in these cases:

- The account was deleted, disabled or reached its expiry date.
- The account signed out everywhere, or its password changed, after the
  approval.
- The account left the tenant, or lost the admin role there.

## Related

- [Admin tokens](../how-to/admin-tokens.md), for jobs that run without a
  person.
- [Multi-factor authentication](multi-factor-auth.md), which decides whether
  an approval asks for a password or a code.
- [Audit log](audit-log.md), to see who approved which device.
- [Rate limiting](rate-limiting.md), for the per-address limits.
