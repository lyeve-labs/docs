---
title: "15. Connected editors"
description: "Turn the builder on for your tenant, open trips to it, approve a browser that edits your pages, and end a connection."
sidebar:
  order: 15
covers:
  console:
    - "/admin/settings/connected-editors"
    - "/admin/settings/connected-editors/builder"
  api:
    - "PUT /api/admin/builder/settings"
    - "GET /api/admin/builder/connections/requests/{code}"
    - "POST /api/admin/builder/connections/requests/{code}/approve"
    - "GET /api/admin/builder/connections"
    - "POST /api/admin/builder/connections/{id}/revoke"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install.

The builder designs your site's pages in the browser and stores them in your engine. A
browser reaches the engine through a connection that a person in your tenant approves. In
this lesson you turn the builder on, open `trip` to it, and approve your own browser.

You need the `trip` content type from [lesson 3](model-content.md). The API steps need the
session token from [lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15
minutes, so sign in again when a call answers `401`. These routes refuse an API key and an
admin token.

In the console, open **Settings**. Under **Your account**, choose **Builder connections**. An
`admin` or a `super_admin` sees two tabs there, **Connections** and **Builder settings**. An
`editor` sees only their own connections, with no tabs.

## Turn the builder on and open trips to it

The builder is off in every tenant until an `admin` or a `super_admin` turns it on. While it
is off, the builder refuses to connect and says the builder is turned off for this engine.

<div class="paths">
<div data-path="console">

1. On **Builder connections**, choose the **Builder settings** tab.
2. Turn on **Enabled**. It applies at once, and the page says "Setting saved."
3. Keep **90 days** in **Valid for**. It applies to connections approved from now on.
4. Under **Open to the builder**, tick `trip`, so pages can show trips.
5. Keep **Writes a minute for each connection** at 120 and choose **Save**. The page says
   "Settings saved." The box you ticked and the writes field show clear again until you
   reload the page. The engine keeps `trip` open and 120 writes a minute.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/builder/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"allowed": true, "lifetime_days": 90, "show_schemas": ["trip"], "writes_per_minute": 120}'
```

The engine answers with the saved settings. When the call turns the builder on, the answer
also carries `note` and `editor_rules`, which say what it did about the editor rules described
below.

```json
{"allowed":true,"lifetime_days":90,"show_schemas":["trip"],"writes_per_minute":120,"max_writes_per_minute":120,"form_schemas":[],"form_flows":[],"form_static_sites":[]}
```

A body names only what it changes. `lifetime_days` takes 30, 90 or 180, and any other value
answers `422` with "Choose 30, 90 or 180 days." `max_writes_per_minute` is the most this
engine allows for one connection.

</div>
</div>

![The Builder settings tab with Enabled on, 90 days chosen and trip open to the builder.](./images/connected-editors-settings.png)

A browser connected through the builder works as the `editor` role. The first time a
`super_admin` turns the builder on, the engine writes rules that let `editor` read, create,
update and delete the builder's own content types. Every tenant shares these rules. A note
under **Enabled** says so, and **Settings** > **Permissions** lists the rules. When an `admin`
turns it on first, nothing is written, and the note says a `super_admin` has to turn it on.

The tab also holds **Where forms can send**, which lets a form on a page save posts into a
content type or start a flow. [Forms](../builder/forms.md) walks through it and through
**Previous form signing key** below it, and says why a site's server key is made with the API.

## Approve your browser

1. In the builder, type your engine's address under **Engine address** and choose
   **Connect**. The builder shows **Approve in LyEve Console** with a **Code**, such as
   `6DME-BYHR`, and the **Key** it made in your browser. The code expires after 10 minutes.
2. Approve the code in your tenant.

<div class="paths">
<div data-path="console">

1. On **Builder connections**, choose **Approve connection**.
2. Type the code under **Code** and choose **Find request**. The dash and the case do not
   matter.
3. Under **Check this request**, check that **Key** matches the key the builder shows. A
   warning says when the request came from a different network than your browser.
4. Pick **Valid for**. It offers no more days than the tenant's setting.
5. Type **Your password**, or the **Authentication code** from your app if your account has
   one, and choose **Approve**. **Decline** refuses the request.

The page says "Connection approved. That browser can edit pages now." The new row shows
**Active**.

</div>
<div data-path="api">

Look the code up, then approve it with the key you checked and your password:

```bash
curl http://localhost:3001/api/admin/builder/connections/requests/6DME-BYHR \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/builder/connections/requests/6DME-BYHR/approve \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fingerprint": "DBBF:0155:8018:913E", "lifetime_days": 90, "password": "<your password>"}'
```

The lookup answers the request: `fingerprint`, `label` (the browser's name), `origin`,
`code_expires_at` and `same_network`. The approval answers
`{"status":"approved","expires_at":"2027-03-21T..."}` (shortened). An account with an
authenticator app sends `mfa_code` in place of `password`. With neither, the engine answers
`403` with "Confirm the approval with your password or your MFA code."

</div>
</div>

![Entering the code from the builder, checking the key, confirming and approving.](./media/connected-editors-approve.mp4)

Approve only a code you started yourself. If someone sends you a code, they are asking for
access to your pages. A connection can do no more than you can.

## See and end connections

<div class="paths">
<div data-path="console">

The **Connections** tab lists each connection with **Approved by**, **Key**, **Approved on**,
**Last used**, **Expires** and **Status**. An admin sees every connection of the tenant, and
an editor sees their own. A waiting request is never listed.

- **Revoke** on a row ends that connection after you confirm.
- **Revoke all**, for an admin, ends every connection and declines every waiting request.
  The page then says how many it revoked, such as "1 builder connection revoked."

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/builder/connections \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/builder/connections/$CONNECTION_ID/revoke \
  -H "Authorization: Bearer $TOKEN"
```

Each row in `data` carries the `id` to revoke, with `label`, `fingerprint`, `expires_at` and
`status`. A revoke answers `{"status":"revoked"}`, and a second revoke answers the same.

</div>
</div>

![The Connections tab with one active connection from Chrome on Linux.](./images/connected-editors-connections.png)

A connection that ended answers no signed call, so the builder in that browser has to connect
again. A connection also stops when the person who approved it can no longer edit in the
tenant.

## Next

[16. Users, roles and permissions](users-and-roles.md) adds the people who work in your
tenant. For depth, read [Connect the builder](../builder/connect.md),
[Show content entries](../builder/content.md) and [Builder](../features/builder.md).
