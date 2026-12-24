---
title: "26. Customize the console"
description: "Find a setting and change one, apply a license, then give a tenant's console its own name, menu, dashboard and pages."
sidebar:
  order: 26
covers:
  console:
    - "/admin/settings"
    - "/admin/settings/configuration"
    - "/admin/settings/license"
    - "/admin/settings/customization"
    - "/admin/settings/customization/menu"
    - "/admin/settings/customization/dashboard"
    - "/admin/settings/customization/pages"
    - "/admin/settings/customization/pages/[slug]"
    - "/admin/pages/[slug]"
  api:
    - "GET /api/admin/config"
    - "PUT /api/admin/config"
    - "POST /api/admin/license/renew"
    - "GET /api/admin/customization"
    - "PUT /api/admin/customization"
    - "PUT /api/admin/customization/dashboard"
    - "PUT /api/admin/customization/pages/{slug}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

This is the last lesson in the console. You find the settings and change one of the engine's
own. You apply a license. Then you make the travel team's console their own: its name and
color, a shorter menu, a dashboard of trips and a page of their own.

You need a super admin account. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes by default, so sign in again
when a call answers `401`. [Lesson 25](captures-and-telemetry.md) is the one before this.

## Find a setting

> **Included free** on every install.

Open **Settings** in the sidebar. The page groups every settings screen by what you came to
change: **Your account**, **Tenant**, **Sign-in and access**, **APIs and delivery**,
**Data and compliance** and **Engine**. Each entry says what it sets. A screen appears only
while its feature runs and your role may open it. This page is in the console only.

![The Settings page, with the Your account, Tenant and Sign-in and access groups of settings screens.](./images/customize-the-console-settings.png)

## Read and change an engine setting

> **Included free** on every install.

The engine reads each setting from an environment variable first, then its YAML file, then
the value saved in the console. A setting nobody sets uses its default. Here you keep
finished flow runs for a week.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Configuration**. **Where the values come from** counts the settings
   each place sets, and **How to set a setting** explains the order.
2. Type `flow_run_retention` in **Filter settings**. The `FLOW_RUN_RETENTION` row shows where
   its value comes from, here `default`. It also shows the variable and the YAML key that would
   set it.
3. Enter `168h` in the row. **Save** turns on once the value differs from the stored one.
4. Choose **Save**. The row says **Saved. It applies now.** and its source reads
   `saved here`.

A setting the engine reads only at start says **Saved. It applies when the engine next
restarts.** instead. A value an environment variable sets is read-only here and says
**Set by an environment variable, which always wins.** A value the file sets is read-only too,
unless the file tags it `!overridable`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/config \
  -H "Authorization: Bearer $TOKEN"

curl -X PUT http://localhost:3001/api/admin/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"values": {"flow_run_retention": "168h"}}'
```

The engine answers with each saved setting under `saved`:

```json
{"saved":[{"key":"FLOW_RUN_RETENTION","source":"admin","value":"168h","editable":true}]}
```

A setting a higher place holds is listed under `refused` with the reason, and a save of only
refused settings answers `409`. For `admin_listen_addr`, which the environment sets, the
reason reads `set by an environment variable. Name it in LYEVE_OVERRIDABLE to edit it here`.
Save an empty value, `{"values": {"flow_run_retention": ""}}`, to return a setting to its
default. The audit log records each save as `config.update`, with the saved settings before
and after it.

</div>
</div>

![Filtering Configuration for flow_run_retention, entering a new value and saving it.](./media/customize-the-console-configuration.mp4)

[Change a setting](../how-to/change-a-setting.md) covers the environment and the file, and
[Configuration](../reference/configuration.md) lists every setting.

## Apply a license

> **Included free** on every install.

A license turns on the paid features and capabilities it names. A free install needs none.
Only a super admin can apply one.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **License**. **Status** shows the plan and its state, such as
   **dev, active**. Below it are the plan, the expiry and the source of the license.
2. Paste the token or key you were issued into **License token or key**.
3. Choose **Activate license** on an install with no license, or **Renew license** when one is
   already in force. The page says **License applied. Plugins are reloading.**

A token or key the engine refuses leaves the license as it was. The page then says, for
example, **Could not apply the license. The current license is unchanged.**

</div>
<div data-path="api">

The route takes the session token from signing in. An admin token is refused.

```bash
curl -X POST http://localhost:3001/api/admin/license/renew \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"license_key": "<token or key>"}'
```

A token or key that does not verify answers `400` with
`{"error":"license verification failed"}`, and the license stays as it was.

</div>
</div>

[Licensing and tiers](../concepts/licensing-and-tiers.md#apply-a-license) says what applies at
once and what waits for a restart.

## Give the console its own name and color

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

Everything on **Customization** is kept per tenant and applies to everyone in it. The page has
four tabs: **Brand**, **Menu**, **Dashboard** and **Pages**.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Customization**. The **Brand** tab opens.
2. Enter `Trips desk` in **Name**, `#0F766E` in **Accent color** and
   `Publish new trips before noon on Fridays.` in **Welcome line**.
3. Choose **Save**. The page says **Brand saved. Every page of this tenant's console now uses
   it.** The sidebar and the tab title read **Trips desk**.

Under **Accent color**, a preview shows the color in the dark and the light theme with its
contrast, `4.6:1` for this one. A color that is hard to read is adjusted per theme, and the
hint names the shade each theme uses. The **Logo** and **Tab icon** cards each take an
image, with a **Save** of their own.

</div>
<div data-path="api">

`PUT` replaces the brand, the menu and the page above the dashboard together. Read them
first and send them back whole:

```bash
curl http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN"

curl -X PUT http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"brand": {"name": "Trips desk", "accent": "#0F766E", "welcome": "Publish new trips before noon on Fridays."}, "menu": {"hidden": [], "pinned": [], "links": []}, "home_page": ""}'
```

The answer is the stored settings, with the brand you sent.

</div>
</div>

On a free install, neither **Settings** nor the sidebar lists **Customization**, and the console
keeps its stock name, menu and dashboard. Opened by its address, each tab shows a lock and
**Not included in your license**.

![The Customization page on a free install, with the lock and Not included in your license.](./images/customize-the-console-brand-free.png)

![The Brand tab on a licensed install, with the Trips desk name, the accent color and its theme preview, and the welcome line.](./images/customize-the-console-brand-licensed.png)

## Shorten the menu

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

<div class="paths">
<div data-path="console">

1. On **Customization**, choose the **Menu** tab.
2. In **Hidden**, pick the entries the team never uses. Each entry is named with its group,
   such as **Delivery: API labs**. Hiding removes the entry from the menu only, and the page
   keeps its own access rules.
3. In **Pinned**, pick **Content** and **Media library**. They also show in a **Pinned** group
   at the top of the menu.
4. Choose **Save**. The page says **Menu saved.**
5. Under **Links**, choose **New link**. Enter `Style guide` in **Label** and the address of
   your team's style guide in **Address**. An address is an https URL or a console path such as
   `/admin/media`. Leave **Seen by** empty for everyone, and choose **Create**.

The link appears in a **Links** group of the menu.

</div>
<div data-path="api">

The menu travels with the brand. Send both, with the menu filled in. Each menu entry has an
id, such as `api-labs`, `content` and `media`:

```bash
curl -X PUT http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"brand": {"name": "Trips desk", "accent": "#0F766E", "welcome": "Publish new trips before noon on Fridays."}, "menu": {"hidden": ["api-labs"], "pinned": ["content", "media"], "links": [{"label": "Style guide", "url": "https://example.com/style-guide"}]}, "home_page": ""}'
```

</div>
</div>

## Build the dashboard

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

<div class="paths">
<div data-path="console">

1. On **Customization**, choose the **Dashboard** tab.
2. Under **Add a widget**, choose **Add entry counts**. Its **Content types** starts with the
   first four content types. Remove those, pick `trip` and `trip_stop`, and enter `Trips` in
   **Heading**.
3. Choose **Add latest entries**, and pick `trip` in **Content type**. **Entries** is `5`
   already. **Seen by** starts with **admin** ticked, because only an admin or a super admin
   can see this widget's data.
4. Use the arrows on a widget to change its place. **Width** sets how much of the row it takes:
   **A third**, **Half** or **Full width**. **Seen by** limits it to some roles.
5. Under **Preview**, pick **editor** and choose **Preview**. An editor sees the **Trips**
   counts and no latest entries.
6. Choose **Save**. The page says **Dashboard saved. Everyone in this tenant now sees the
   widgets their role allows.** Choose **View dashboard** to see it.

**Reset to the stock dashboard** brings back the dashboard every install starts with, after
you confirm.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/customization/dashboard \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"widgets": [{"id": "trips", "type": "entry_counts", "width": "full", "title": "Trips", "schemas": ["trip", "trip_stop"]}, {"id": "latest", "type": "latest_entries", "width": "half", "roles": ["admin"], "schema": "trip", "limit": 5}]}'
```

The answer has `"custom": true` and the widgets as stored.

</div>
</div>

![Adding an entry counts widget for trip and trip_stop and a latest entries widget, previewing as an editor and saving.](./media/customize-the-console-dashboard.mp4)

A widget shows only what its viewer could open anyway.
[Page blocks and dashboard widgets](../features/tenants.md#brand-the-console-per-tenant) lists
every widget.

## Add a page of your own

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

A page gets its own entry in a **Pages** group of the menu. It opens at `/admin/pages/`
followed by its address.

<div class="paths">
<div data-path="console">

1. On **Customization**, choose the **Pages** tab, then **New page**.
2. Enter `This week's trips` in **Title**. **Address** suggests one from the title. Replace it
   with `this-week`, and choose **Create**. The page's editor opens.
3. Choose **Add text** and write the week's notes in **Text**, in Markdown.
4. Choose **Add content list**, pick `trip` in **Content type** and **Published** in
   **Status**.
5. Choose **Save**. The page says **Page saved.**
6. Choose **View page**. The page shows your text and the published trips, and the menu holds
   its entry.

On the **Dashboard** tab, **Page above the dashboard** shows one of these pages at the top of
the dashboard. Pick **This week's trips** and choose **Save** beside it. The page says
**Dashboard page saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/customization/pages/this-week \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "This week'"'"'s trips", "description": "", "roles": [], "blocks": [{"type": "markdown", "body": "New trips go out on Friday."}, {"type": "content", "schema": "trip", "status": "published", "limit": 5}]}'
```

The page above the dashboard is `home_page` in the customization, sent with the brand and the
menu. A page that does not exist answers `422` with
`the home page names a page that does not exist`.

```bash
curl -X PUT http://localhost:3001/api/admin/customization \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"brand": {"name": "Trips desk", "accent": "#0F766E", "welcome": "Publish new trips before noon on Fridays."}, "menu": {"hidden": ["api-labs"], "pinned": ["content", "media"], "links": [{"label": "Style guide", "url": "https://example.com/style-guide"}]}, "home_page": "this-week"}'
```

</div>
</div>

![Creating a page, adding a text block and a list of published trips, saving it and viewing it.](./media/customize-the-console-page.mp4)

## Next

The next four lessons leave the console and work on the engine itself:
[27. Configure and deploy the engine](configure-and-deploy.md). For depth, read
[Change a setting](../how-to/change-a-setting.md),
[Licensing and tiers](../concepts/licensing-and-tiers.md) and
[Brand the console per tenant](../features/tenants.md#brand-the-console-per-tenant).
