---
title: Trusted devices
description: Score the risk of every admin sign-in, let people mark the devices they trust, block brute force and flagged addresses, and review login history.
sidebar:
  order: 23
covers:
  console: ["/admin"]
  api:
    - "DELETE /api/admin/devices/{id}"
    - "DELETE /api/admin/session-anomaly/bruteforce/blocks"
    - "DELETE /api/admin/session-anomaly/history"
    - "GET /api/admin/devices"
    - "GET /api/admin/session-anomaly/anomalies"
    - "GET /api/admin/session-anomaly/bruteforce/blocks"
    - "GET /api/admin/session-anomaly/history"
    - "GET /api/admin/session-anomaly/iprep/cache"
    - "POST /api/admin/devices/trust"
    - "POST /api/admin/devices/{id}/untrust"
    - "POST /api/admin/session-anomaly/iprep/cache/clear"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `device-fingerprint` feature. See [pricing](https://lyeve.com/pricing/).

This feature watches admin sign-in. It recognizes the device behind each
login and gives the login a risk score. It locks out repeated failed
attempts and can refuse addresses a reputation provider flags. It keeps a
login history that admins can review.

A device is one browser, or one program such as `curl`, signing in from
one address. The same browser on another network counts as a new device.
People mark the devices they trust. On this release, trusting a device
lowers the score of the account's sign-ins, but not by recognizing the
trusted device itself. [How it works](#how-it-works) explains.

:::tip[Best for]
- **Stopping password guessing on every sign-in route.** Five failures within
  15 minutes block that address and account for 30 minutes.
- **Refusing known-bad addresses.** With an AbuseIPDB key, each sign-in
  address is checked. Abusive addresses and Tor exit nodes are refused.
- **Investigating an account.** Each login is recorded with its address,
  browser, outcome, risk score and the reasons for the score.
:::

:::note[Use something else when]
- You want people to prove who they are with a second factor. Have them
  enroll in [multi-factor authentication](multi-factor-auth.md). A risky
  score never asks for a second factor, as [How it works](#how-it-works)
  explains.
- You want a limit on request volume. Use [rate limiting](rate-limiting.md).
:::

## In the console

Each person manages the devices their own account trusts, whatever their
role. Three places open **Trusted devices**:

- The account menu: choose your email address at the top right, then
  **Trusted devices**.
- **Settings**, under **Your account**.
- **Account and appearance**, from the button **Trusted devices**.

The page has two parts.

- **This device** holds the form. Enter a name in **Name this device** and
  choose **Trust this device**. The field suggests the browser's name, such
  as `Chrome on Linux`. You can trust only the browser you are reading the
  page in. Once it is trusted, the form gives way to **This device is
  already trusted, as** followed by its name.
- **Your trusted devices** lists every trusted device with its name, the
  browser it was trusted from (such as Chrome on macOS), **Last seen** and
  **Added**. **Looks like this one** marks a device trusted from a browser
  that names itself exactly as yours does, down to its version. Two copies
  of one browser look the same, so the mark is a likeness, not a proof.

Type in **Device name or browser** to filter the list as you type. A search
that matches nothing shows **No devices match this search** with a **Clear
search** button. The list shows 25 devices a page, with page controls under
it once there are more. **Settings** at the top goes back to the Settings
page.

![The Trusted devices page of an editor's account, with the Trust this device form and two trusted devices: Phone, which is Safari on iOS, and Work laptop, which is Chrome on macOS.](images/trusted-devices.png)

LyEve Console has no screen for login history or brute-force blocks on this
release. The Engine API serves them, as shown below.

### Forget a device

Forget a device you no longer use, or one you did not trust yourself.

1. On **Trusted devices**, choose the trash button on the device's row. Its
   label is **Forget** followed by the device's name.
2. The dialog asks **Forget Work laptop?**, with the device's own name. It
   says the device stops being trusted, and that signing in from it again
   counts as a new device.
3. Choose **Forget**. **Cancel** keeps the device.

![The Forget Work laptop? dialog over the Trusted devices page, with Cancel and Forget buttons. Phone and Work laptop are listed behind it.](images/features-trusted-devices-forget.png)

The message **Forgot Work laptop** appears, and the row leaves the list.
When it was the last device, the list reads **No trusted devices yet**.
Forgetting a device does not block it. It only stops being trusted.

### Without the license

The account menu, **Settings** and **Account and appearance** show no
**Trusted devices** entry while the feature does not run. Someone who opens
the page by its address sees why in place of the page:

- An admin or a super admin sees **Trusted devices** with **Not included in
  your license.** It carries a link to the license, or the line **Ask a super
  admin for a license that includes it.**
- An editor or a viewer sees **Not running** with **The plugin behind this
  page is not running. Ask an administrator why.**

When the license stops including the feature while the instance runs, the
entries stay. The page then shows the **Not included in your license.**
notice in place of the form and the list.

## How it works

Every password sign-in gets a score from 0 to 100 and a level:

| Level | Score |
|---|---|
| `low` | 0 to 30 |
| `medium` | 31 to 60 |
| `high` | 61 to 80 |
| `critical` | 81 to 100 |

These signals add to the score:

- A device the account has not signed in from before: 25.
- Three or more failed attempts on the account in the last 15 minutes: 20.
  Five or more in the last hour, when fewer than three came in the last 15
  minutes: 15.
- A switch between IPv4 and IPv6, compared with the account's sign-ins in
  the last 24 hours: 15.
- No trusted device on the account at all: 10.
- Five or more different addresses in the last 24 hours: 10.
- A sign-in outside the account's three busiest hours of the day, once it
  has signed in at three different hours: 10.
- A sign-in inside the unusual-hours window, 00:00 to 05:00 UTC by default: 10.
- The login history cannot be read: 20.
- An address the reputation provider reports: its abuse confidence, plus 20
  for a Tor exit node and 10 for a VPN.

A sign-in from a trusted device takes 20 off. On this release that never
happens in practice. Sign-in and **Trust this device** record a browser in
two different ways, so a sign-in does not match the device you trusted.
What trusting does change is the "no trusted device" signal: once the
account trusts any device, its sign-ins lose those 10 points. **Last seen**
also keeps the time the device was trusted, because sign-ins do not update
it.

On this release the score decides nothing at sign-in by itself:

- An account with [MFA](multi-factor-auth.md) enrolled is asked for its code
  at every sign-in, whatever the score.
- An account without MFA signs in at any score. When the score asks for a
  second factor (`medium` and above, a flagged address, a Tor exit node or
  an unreadable history), the instance logs the warning
  `risk escalation wanted MFA but the account has none enrolled, allowing login`.
- A `critical` score, a Tor exit node or a VPN address logs the warning
  `suspicious login detected`.

For example, an account without MFA signed in from a new device inside the
unusual-hours window. It scored 45, `medium`, and the answer held
`"require_mfa":true` next to a session `token`.

The score is recorded in the login history. A sign-in answer that holds a
token carries it too, in `risk`. A [flow](flows.md) can score a login of its
own, as [Review logins](#review-logins) shows.

:::caution
- Impossible-travel detection needs a geolocation source the instance does
  not ship, so it is skipped. The built-in proxy check always answers no. Use
  the reputation gate for VPN and proxy addresses.
- The route that lifts a brute-force block never finds one. It takes
  `user_id` as a UUID, while a block is keyed by the email address the
  sign-in sent, in lower case. A blocked person waits for the block to end.
- Failures are counted in each replica's memory. With several replicas, each
  one allows its own five failures before it blocks. A block, once made, is
  kept in the shared cache when one is configured. See
  [scaling](../scaling/index.md).
- A license added while the instance runs turns this feature on only at the
  next restart.
:::

## Turn it on

1. Install a license that includes `device-fingerprint`. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).
2. Behind a load balancer or reverse proxy, set `TRUSTED_PROXIES` to its CIDR
   ranges. Without it, every login appears to come from the proxy.
3. Restart the instance.

The account menu then shows **Trusted devices**.

## Try it

Any signed-in account can trust, list and forget its own devices.

Trust a device:

<div class="paths">
<div data-path="console">

1. Choose your email address at the top right, then choose **Trusted
   devices**.
2. Enter `Work laptop` in **Name this device**.
3. Choose **Trust this device**.

The page says **Trusted Work laptop**. The form gives way to **This device
is already trusted, as Work laptop.**

![Trusted devices with a license: this browser is named Work laptop and trusted, and it appears in the list.](../tutorial/media/find-your-way-devices-licensed.mp4)

</div>
<div data-path="api">

You need an admin token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get
one. The request trusts the program that sends it, here `curl` on your
machine at its current address. A browser on the same machine is a
different device.

```bash
curl -X POST http://localhost:3001/api/admin/devices/trust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label": "Work laptop"}'
```

The answer holds the new device's id and its name:

```json
{"device_id":"4b99f164-e000-4ad9-8f49-f4a4d0100fb8","label":"Work laptop"}
```

</div>
</div>

List your trusted devices:

<div class="paths">
<div data-path="console">

**Your trusted devices** shows **Work laptop**, marked **Looks like this
one**. Under the name is the browser it was trusted from, such as **Chrome
on Linux**. **Last seen** and **Added** show the date and time.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/devices \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"data":[{"id":"4b99f164-e000-4ad9-8f49-f4a4d0100fb8","user_id":"447c1aec-86de-4b4c-a2b3-1c4690851e02","label":"Work laptop","last_seen_at":"2026-12-21T00:28:09.348141Z","created_at":"2026-12-21T00:28:09.348141Z","user_agent":"curl/8.18.0"}],"limit":50,"offset":0,"total_count":1}
```

`id` is the device's id, the same value as `device_id` above. `user_agent`
is the program the device was trusted from. Add `q` to search, as in
`?q=curl`. It matches the name or the user agent without regard to case.

</div>
</div>

Read your own login history. Only the Engine API serves it on this release.
If you work in the console, sign in over the API as the
[quickstart](../getting-started/quickstart.md#3-sign-in) shows, and keep
the token in `TOKEN`.

1. Ask for your user id:

   ```bash
   curl http://localhost:3001/api/admin/auth/me \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   {"email":"you@example.com","id":"447c1aec-86de-4b4c-a2b3-1c4690851e02","roles":["super_admin"]}
   ```

2. Keep the `id` from that answer in `USER_ID`:

   ```bash
   export USER_ID="<the id from the answer>"
   ```

3. Read the history:

   ```bash
   curl "http://localhost:3001/api/admin/session-anomaly/history?user_id=$USER_ID&limit=20" \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer lists up to 20 sign-ins, newest first. The first entry looks
   like this:

   ```json
   {"entries":[{"id":"eec94d0e-8dde-4090-936a-1c27353cd684","ip":"[redacted-ip]","risk_level":"medium","risk_reason":"45 signals: [new device fingerprint no trusted devices configured login inside the configured off-hours window]","risk_score":45,"success":true,"timestamp":"2026-12-21T00:28:01.236405Z","user_agent":"curl/8.18.0","user_id":"447c1aec-86de-4b4c-a2b3-1c4690851e02"}],"limit":20,"offset":0}
   ```

`risk_reason` starts with the score and lists the signals behind it. This
sign-in scored 45: 25 for a new device, 10 because the account had no
trusted device and 10 for the hour. `ip` reads `[redacted-ip]` on an
install whose license carries `pii-mask`, because
[PII masking](pii-masking.md) hides addresses. Without it, `ip` holds the
address.

A sign-in on `/api/admin/auth/login` that holds a `token` carries the same
score in `risk`:

```json
{"risk":{"level":"medium","score":45,"reason":"45 signals: [new device fingerprint no trusted devices configured login inside the configured off-hours window]","require_mfa":true,"require_alert":false,"device_recognized":false,"device_id":"3b51f2de-17de-4c80-abec-cad22a64bdfe"}}
```

`require_mfa` says whether the score asked for a second factor. Here it is
`true`, and the account still got its token, because it has no MFA enrolled.
`require_alert` says whether the sign-in logged `suspicious login detected`.
`device_recognized` is `true` when the account has signed in from this
device before.

Forget the device again:

<div class="paths">
<div data-path="console">

1. On **Trusted devices**, choose the trash button on the **Work laptop**
   row.
2. The dialog asks **Forget Work laptop?** Choose **Forget**.

The page says **Forgot Work laptop**, and the list reads **No trusted
devices yet**.

</div>
<div data-path="api">

Use the `id` from the list:

```bash
curl -X DELETE http://localhost:3001/api/admin/devices/4b99f164-e000-4ad9-8f49-f4a4d0100fb8 \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204` with no body. The list then holds no devices, and a
second request for the same `id` answers `404`.

</div>
</div>

## Block brute force

The guard covers password sign-in on `/api/admin/auth/login` and
`/api/v1/auth/token`, and OAuth, SAML and SCIM sign-in. It counts refused
attempts (`401` and `403`) per tenant, address and account. After
`brute_force_max_attempts` failures within `brute_force_window_secs`, that
address and account are blocked for `brute_force_block_secs`. The settings
are under [Tune the scoring](#tune-the-scoring). A blocked sign-in answers
`429`:

```json
{ "error": "too many failed attempts: account temporarily locked", "code": "BRUTE_FORCE_BLOCKED" }
```

The answer carries `Retry-After`, the seconds left in the block. It also
carries the [rate limiting](rate-limiting.md) headers, with `RateLimit-Reset`
at the moment the block ends.

- A password sign-in counts on the account its `email` names. Every spelling
  of one email address counts as one account, so `Ann@example.com` and
  `ann@example.com` share a count. A success clears the count of the account
  that signed in and no other.
- On a host that names no tenant, a password sign-in can name one in its
  `tenant` field. It then counts on that tenant's account for the email and
  on the install-wide account for it. A success clears only the named
  tenant's count. A `tenant` value that is not a tenant's slug counts as
  naming no tenant.
- A sign-in body over 64 KiB counts on the account its first 64 KiB names
  and on the client address. A success with such a body clears nothing.
- OAuth, SAML and SCIM count on the client address, each apart from the
  others.
- MFA verification, magic links and passkey sign-in are not counted, because
  each limits guessing on its own. See
  [multi-factor authentication](multi-factor-auth.md),
  [magic link sign-in](magic-link-sign-in.md) and the
  [sign-in protections](rate-limiting.md#the-sign-in-protections).

## Refuse flagged addresses

Set `IPREP_PROVIDER=abuseipdb` and `IPREP_API_KEY` to check each sign-in
address with AbuseIPDB. Results are cached for an hour. A flagged address is
refused with `403`:

```json
{ "error": "access denied: IP address has been flagged as abusive", "code": "IP_REPUTATION_BLOCKED" }
```

`abuseipdb` without an API key leaves the gate off.

| Variable | What it does | Default |
|---|---|---|
| `IPREP_PROVIDER` | `abuseipdb` or `none`. Any other value turns the gate off. | `none` |
| `IPREP_API_KEY` | The provider's API key. | empty |
| `IPREP_BLOCK_ABUSE_CONFIDENCE` | Block at or above this abuse confidence, from 0 to 100. | `90` |
| `IPREP_BLOCK_TOR` | Block Tor exit nodes. `false` does not turn Tor blocking off. Use `ip_rep.block_tor` below for that. | on |
| `IPREP_BLOCK_VPN` | Block commercial VPN addresses. | `false` |
| `IPREP_FAIL_CLOSED` | Refuse the sign-in when the provider cannot be reached. | off, so the sign-in proceeds |

## Tune the scoring

Set `DEVICE_FINGERPRINT_CONFIG` to a JSON object with any of these keys.
Invalid JSON is logged and the defaults are kept.

```bash
DEVICE_FINGERPRINT_CONFIG='{"brute_force_max_attempts": 10, "ip_rep": {"block_tor": false}}'
```

| Key | Meaning | Default |
|---|---|---|
| `unusual_hour_start`, `unusual_hour_end` | The unusual-hours window in UTC, from the start hour up to the end hour. | `0`, `5` |
| `brute_force_max_attempts` | Failures before a block. | `5` |
| `brute_force_window_secs` | Window the failures are counted in, in seconds. | `900` |
| `brute_force_block_secs` | How long a block lasts, in seconds. | `1800` |
| `brute_force_max_states` | Address and account pairs tracked at once. | `10000` |
| `history_retention_days` | Age at which the purge route deletes login history. | `90` |
| `fail_open` | Add nothing to the score when the login history cannot be read. | `false` |
| `ip_rep.block_tor` | Block Tor exit nodes. | `true` |

If you set `LYEVE_PLUGINS`, include `device-fingerprint` in it.

## Review logins

An admin who is not a super admin can read only their own history and
anomalies.

<details>
<summary>Device and review routes</summary>

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/devices` | signed in | Your trusted devices (`limit` default 50, at most 500, `offset`). `q` keeps the devices whose name or user agent contains it, without regard to case. A `q` over 200 characters answers `400`. |
| `POST` | `/api/admin/devices/trust` | signed in | Trust the device making this request. Optional body `{"label": "Work laptop"}`. |
| `DELETE` | `/api/admin/devices/{id}` | signed in | Forget a device. `204`. |
| `POST` | `/api/admin/devices/{id}/untrust` | signed in | Same as the `DELETE` route. |
| `GET` | `/api/admin/session-anomaly/history?user_id=<id>` | admin | A person's login history, with `limit` and `offset`. |
| `GET` | `/api/admin/session-anomaly/anomalies?user_id=<id>` | admin | Risky logins and device changes found in that history. |
| `DELETE` | `/api/admin/session-anomaly/history` | super admin | Delete the tenant's history older than `history_retention_days`. |
| `GET` | `/api/admin/session-anomaly/bruteforce/blocks` | super admin | Active brute-force blocks in the tenant. |
| `DELETE` | `/api/admin/session-anomaly/bruteforce/blocks` | super admin | Lift a block. Body `{"ip": "203.0.113.7", "user_id": "<id>"}`. See the caution above. |
| `GET` | `/api/admin/session-anomaly/iprep/cache` | admin | Whether the reputation gate started, its provider and cache size. With `IPREP_PROVIDER=none` it reports `"enabled": true` and checks nothing. |
| `POST` | `/api/admin/session-anomaly/iprep/cache/clear` | super admin | Clear the reputation cache. |

Nobody can read or change another person's devices.

</details>

With [flows](flows.md), the `device_fingerprint.risk` node scores a login from
a trigger's payload, so a flow can alert or lock an account on the result. A
privacy erasure request removes the addresses, browsers and device
fingerprints stored for the person.

## Errors

| Status | Message | Cause |
|---|---|---|
| `429` | `too many failed attempts: account temporarily locked` | Too many failed sign-ins. The `code` is `BRUTE_FORCE_BLOCKED`. |
| `403` | `access denied: IP address has been flagged as abusive` | The sign-in address is flagged. The `code` is `IP_REPUTATION_BLOCKED`. |
| `404` | `The requested endpoint does not exist.` | The instance started without a license that includes `device-fingerprint`. |
| `402` | `payment_required` | A device route, after the license stopped including `device-fingerprint` while the instance ran. The history and review routes answer `404` then. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `user_id query parameter is required` | History or anomalies without `user_id`. |
| `400` | `invalid user_id format` | `user_id` is not a UUID. |
| `400` | `q is longer than 200 characters` | The device list's `q` is too long. |
| `400` | `ip and user_id are required` | Unblock without both. |
| `401` | `authentication required` | A device route without a signed-in user. |
| `403` | `access denied: admins can only view their own login history` | An admin named another person's history. |
| `403` | `access denied: admins can only view their own anomalies` | An admin named another person's anomalies. |
| `404` | `no block found for this ip+user pair` | Nothing to unblock. |
| `404` | `IP reputation not enabled` | Cache clear while the gate could not start. |

</details>

## Related

- [Multi-factor authentication](multi-factor-auth.md): the second factor
  each enrolled account is asked for.
- [Captcha](captcha.md): a challenge after failed sign-ins.
- [Rate limiting](rate-limiting.md): limits on request volume.
- [Harden your instance](../how-to/secure-your-instance.md).
