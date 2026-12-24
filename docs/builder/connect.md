---
title: Connect the builder
description: "Turn LyEve Builder on for a tenant and approve a builder connection with your password or authenticator code. End one or all of them."
sidebar:
  order: 2
covers:
  console: ["/admin/settings/connected-editors"]
  api: ["GET /api/admin/builder/settings", "POST /api/admin/builder/connections/requests/{code}/decline", "POST /api/admin/builder/connections/revoke-all", "PUT /api/admin/builder/settings"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

A browser reaches your engine through a builder connection. A builder connection is a key the
builder makes in that browser, approved by a person in your tenant. This page turns the builder
on, approves a connection and ends one.

Who can do what:

- An editor, an admin or a super admin approves connections and ends their own.
- An admin or a super admin also changes the builder settings and ends any connection of the
  tenant.

In LyEve Console, open **Settings** and choose **Builder connections** under **Your account**.
An admin or a super admin sees two tabs there: **Connections** and **Builder settings**.

With the Admin API, every route on this page takes a session token, the one a sign-in returns.
An API key, an admin token and a sign-in still waiting for its two-factor code are refused.
[Sign in](../getting-started/quickstart.md#3-sign-in) shows how to get a session token.
The examples keep it in `TOKEN`.

## Turn the builder on

The builder is off in every tenant until an admin turns it on.

<div class="paths">
<div data-path="console">

1. Open **Builder connections** and choose the **Builder settings** tab.
2. Turn on **Enabled**. The change applies at once. Turning it off asks you to confirm first.
3. Choose **Valid for**, choose the content types under **Open to the builder** and set
   **Writes a minute for each connection**.
4. Choose **Save**. The page shows **Settings saved.**

</div>
<div data-path="api">

1. Read the settings with `GET /api/admin/builder/settings`.
2. Change them with `PUT /api/admin/builder/settings`. A field you leave out keeps its value.

   ```bash
   curl -X PUT http://localhost:3001/api/admin/builder/settings \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"allowed": true, "lifetime_days": 90, "show_schemas": ["post"], "writes_per_minute": 120}'
   ```

   The answer is the settings as saved:

   ```json
   {
     "allowed": true,
     "lifetime_days": 90,
     "show_schemas": ["post"],
     "writes_per_minute": 120,
     "max_writes_per_minute": 120
   }
   ```

   It also carries the form settings (`form_schemas`, `form_flows`, `form_static_sites`). The save
   that turns the builder on adds `note` and `editor_rules`. They say whether the editor role has
   the permission rules it needs on the builder's own content types. The **Permissions** screen
   lists those rules.

</div>
</div>

| Field | Console | What it sets |
|---|---|---|
| `allowed` | **Enabled** | Whether a builder may connect and make calls. Off by default |
| `lifetime_days` | **Valid for** | How long a connection approved from now on lasts: `30`, `90` or `180` days. The default is `90`. Connections already approved keep their expiry |
| `show_schemas` | **Open to the builder** | The content types whose entries a page may show, at most 50. Each must exist in the tenant. An empty list clears it. Each site then chooses from them, as [Show content entries](content.md#what-a-content-type-needs) describes |
| `writes_per_minute` | **Writes a minute for each connection** | How many writes each connection may make in a minute. The default is `120`. `max_writes_per_minute` in the answer is the highest value you may set |

When `allowed` is off, every connected browser is refused its next call to read or change pages.
Each browser can still check and end its own connection.

## Connect and approve

1. In the builder, enter your engine's address and connect. The builder makes a key in your
   browser and sends it to the engine.
2. The builder shows a code, such as `8J3D-3M2D`, and the key's fingerprint, such as
   `DD02:C085:73BD:4905`. The code expires after 10 minutes.
3. An editor, an admin or a super admin of the same tenant looks the request up by its code and
   approves it.

<div class="paths">
<div data-path="console">

1. Open **Builder connections** and choose **Approve connection**. The **Approve a connection**
   drawer opens.
2. Type the code from the builder under **Code**, with or without the dash, and choose **Find
   request**. The lookup also starts on its own once you type the eighth character.
3. Under **Check this request**, check that **Key** matches the fingerprint the builder shows.
   **From** is the address the browser reported, and it is not verified. A warning appears when
   the request came from a different network than your browser. Approve only a code you started
   yourself.

   ![The Approve a connection drawer after Find request: Check this request lists Browser name, Key, From, Requested from, Your address, Code expires, Access, Approved as and Expires, above Valid for, Your password, and the Cancel, Decline and Approve buttons.](images/builder-connect-approve.png)

4. Choose **Valid for**. It offers each lifetime up to the tenant's setting.
5. Enter **Authentication code** from your authenticator app. An account without an
   authenticator app sees **Your password** instead.
6. Choose **Approve**. The page shows **Connection approved. That browser can edit pages now.**
   To refuse the request, choose **Decline** instead.

</div>
<div data-path="api">

1. Keep the code the builder shows:

   ```bash
   CODE=8J3D-3M2D
   ```

2. Look the request up by its code:

   ```bash
   curl http://localhost:3001/api/admin/builder/connections/requests/$CODE \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer describes the request:

   ```json
   {
     "fingerprint": "DD02:C085:73BD:4905",
     "label": "Chrome on Linux",
     "origin": "https://builder.lyeve.com",
     "requested_at": "2026-12-19T07:46:54.711606Z",
     "code_expires_at": "2026-12-19T07:56:54.711606Z",
     "would_expire_at": "2027-03-19T07:46:54.777481Z",
     "lifetime_days": 90,
     "requester_network": "10.39.0.4",
     "approver_address": "10.39.0.4",
     "same_network": true
   }
   ```

   - `fingerprint` must match the one the builder shows.
   - `label` and `origin` are what the browser reported about itself, and they are not verified.
   - `lifetime_days` is the tenant's setting, and `would_expire_at` is when a connection approved
     now would end.
   - `same_network` is `false` when the request came from another network than yours.

   Approve only a code you started yourself.

3. Approve it. Send the `fingerprint` you checked and a `lifetime_days` up to the tenant's
   setting. Confirm with your `password`. An account with an authenticator app sends its current
   code in `mfa_code` instead.

   ```bash
   curl -X POST http://localhost:3001/api/admin/builder/connections/requests/$CODE/approve \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"fingerprint": "DD02:C085:73BD:4905", "lifetime_days": 90, "password": "your-password"}'
   ```

   The builder is connected once the answer reads:

   ```json
   {"status": "approved", "expires_at": "2027-03-19T07:46:54.840474Z"}
   ```

   To refuse the request, send `POST /api/admin/builder/connections/requests/$CODE/decline`
   instead. It answers `{"status": "declined"}`.

</div>
</div>

![Entering the code from the builder, checking the key, confirming and approving.](../tutorial/media/connected-editors-approve.mp4)

An account with an authenticator app has to confirm with its current code. A password alone is
refused for it. An account without one confirms with its password. A wrong code or password
counts toward the account's lockout, the same way a failed sign-in does.

A connection lasts the days you chose. It never lasts longer than the tenant allows or past the
expiry of your own account. It can do no more than you can: if your role may not change a page,
the builder cannot change it either.

When an approval is refused, the answer names the reason:

| Status | `code` | Why |
|---|---|---|
| `403` | `step_up_refused` | The password or authenticator code is wrong, or the account confirms with the other one |
| `403` | `step_up_required` | The request carries neither a password nor an authenticator code |
| `403` | `builder_off` | The builder is turned off for the tenant |
| `404` | `request_unknown` | No waiting request has this code |
| `409` | `key_changed` | The fingerprint you sent is not the request's. Look the code up again |
| `422` | `lifetime_invalid` | The lifetime is not 30, 90 or 180 days, or it is longer than the tenant's setting |
| `429` | `code_lookups_exhausted` | You made more than 10 lookups, approvals and declines in one minute |
| `429` | `step_up_refused` | Too many wrong answers locked the confirmation. Wait 15 minutes |

An unknown code, a code from another tenant, an expired code and a request someone already
decided all answer the same `404`. Each person may make 10 lookups, approvals and declines a
minute in total. Up to 10 requests may wait from one address or IPv6 `/64`, and up to 50 in one
tenant.

## See and end connections

<div class="paths">
<div data-path="console">

1. Open **Builder connections**. The table lists the connections ever approved, with **Approved
   by**, **Key**, **Approved on**, **Last used**, **Expires** and **Status**. An admin sees every
   connection of the tenant. An editor sees their own.
2. To end one connection, choose **Revoke** on its row, then **Revoke** again to confirm. Its
   status changes to **Revoked**.
3. To end every connection, an admin chooses **Revoke all**, then **Revoke all** again to confirm.
   This also declines every waiting request.

</div>
<div data-path="api">

1. List the connections:

   ```bash
   curl http://localhost:3001/api/admin/builder/connections \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer lists the connections ever approved in `data`, with their count in `total`:

   ```json
   {
     "data": [
       {
         "id": "9826ec41-31fb-4131-aa86-234f662a9537",
         "approver_email": "you@example.com",
         "fingerprint": "DD02:C085:73BD:4905",
         "label": "Chrome on Linux",
         "origin": "https://builder.lyeve.com",
         "approved_at": "2026-12-19T07:46:54.840474Z",
         "last_used_at": null,
         "expires_at": "2027-03-19T07:46:54.840474Z",
         "status": "approved"
       }
     ],
     "total": 1
   }
   ```

   An admin gets every connection of the tenant. An editor gets their own.

2. End one connection with the `id` from the list:

   ```bash
   curl -X POST http://localhost:3001/api/admin/builder/connections/9826ec41-31fb-4131-aa86-234f662a9537/revoke \
     -H "Authorization: Bearer $TOKEN"
   ```

   It answers `{"status": "revoked"}`. An admin may end any connection of the tenant, and an
   editor one they approved.

3. To end every connection, an admin sends `POST /api/admin/builder/connections/revoke-all`. It
   also declines every waiting request, and answers with the counts of both, such as
   `{"revoked": 2, "declined": 1}`.

</div>
</div>

A connection that ended can no longer read or change pages, so the builder in that browser has
to connect again. Waiting and declined requests are deleted an hour after their code expires.
Ended connections stay in the list for 90 days after they end.

## Related

- [Sites and pages](sites-and-pages.md): what the builder makes once it is connected.
- [Multi-factor authentication](../features/multi-factor-auth.md): turn on the authenticator
  app an approval asks for.
