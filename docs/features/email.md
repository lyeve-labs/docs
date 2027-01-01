---
title: Email
description: "Send LyEve's mail over an SMTP relay or a pool of providers, and write branded templates per language. Track delivery, bounces and complaints."
sidebar:
  order: 25
covers:
  console: ["/admin/settings/email", "/admin/settings/email/templates", "/admin/settings/email/triggers"]
  api:
    - "DELETE /api/admin/email-templates/branding/{tenantID}"
    - "DELETE /api/admin/email-templates/{id}"
    - "DELETE /api/admin/email-templates/{id}/translations/{locale}"
    - "DELETE /api/admin/email/providers/{id}"
    - "DELETE /api/admin/email/suppressions/{email}"
    - "DELETE /api/admin/email/triggers/{id}"
    - "GET /api/admin/email-templates"
    - "GET /api/admin/email-templates/branding/{tenantID}"
    - "GET /api/admin/email-templates/key/{key}"
    - "GET /api/admin/email-templates/limits"
    - "GET /api/admin/email-templates/starters"
    - "GET /api/admin/email-templates/{id}"
    - "GET /api/admin/email/bounces"
    - "GET /api/admin/email/bounces/stats"
    - "GET /api/admin/email/dashboard"
    - "GET /api/admin/email/message/{message_id}"
    - "GET /api/admin/email/providers"
    - "GET /api/admin/email/providers/{id}"
    - "GET /api/admin/email/suppressions"
    - "GET /api/admin/email/suppressions/check"
    - "GET /api/admin/email/triggers"
    - "GET /api/admin/email/webhooks"
    - "GET /api/v1/email/c/{message_id}/{recipient:[a-zA-Z0-9_-]+}"
    - "GET /api/v1/email/o/{message_id}/{recipient:[a-zA-Z0-9_-]+}"
    - "POST /api/admin/email-templates"
    - "POST /api/admin/email-templates/key/{key}/preview"
    - "POST /api/admin/email/bounces/classify"
    - "POST /api/admin/email/providers"
    - "POST /api/admin/email/suppressions"
    - "POST /api/admin/email/triggers"
    - "POST /api/admin/schemas"
    - "POST /api/v1/email/webhook/api/{provider_id}"
    - "POST /api/v1/email/webhook/{provider}"
    - "PUT /api/admin/config"
    - "PUT /api/admin/email-templates/branding"
    - "PUT /api/admin/email-templates/{id}"
    - "PUT /api/admin/email-templates/{id}/translations"
    - "PUT /api/admin/email/providers/{id}"
    - "PUT /api/admin/email/triggers/{id}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, with one SMTP provider and five templates per tenant. More providers, the `api` transport, more than five templates, creating and updating triggers, the delivery dashboard and bounce classification need a license with the `email-pro` feature. See [pricing](https://lyeve.com/pricing/).
>
> Sending over SMTP, templates, bounces and suppressions are stable. The `api` transport is
> beta.

Email sends the mail LyEve writes, such as password resets, magic links and MFA
enrollment. It also sends templated messages of your own. You send through one
SMTP relay or through a pool of providers with failover. You write each
template once, with translations and your tenant's branding. Your provider's
webhooks then tell LyEve which mail was delivered, which bounced and which drew
a complaint.

:::tip[Best for]
- **Sign-in and account mail.** Password resets, magic links and MFA
  enrollment go out through your own relay, with your branding.
- **A notice when content changes.** A trigger mails a template when an entry
  is created, updated or deleted, with no flow to build.
- **Failover between providers.** A second provider takes over when the first
  refuses, and a new provider warms up gradually.
- **Any mail service with an HTTP API.** Describe its send request once, and
  LyEve uses it like an SMTP relay.
- **Keeping a sender's reputation.** Hard bounces suppress the address, and
  every send checks the suppression list.
:::

:::note[Use something else when]
- The mail depends on conditions or several steps. A [flow](flows.md) with the
  `email.send_template` node decides who gets what.
- Another system, not a person, should hear about a change.
  [Webhooks](webhooks.md) call it directly.
:::

## How it works

| Piece | What it does |
|---|---|
| **Relay** | One SMTP server for the whole install, set by the `SMTP_*` settings. It exists only when `SMTP_HOST` is set. |
| **Provider pool** | A tenant's own mail providers. Each is an SMTP server or an HTTP mail API. They are tried in `priority` order, `0` first, each with an hourly cap. A tenant with no provider uses the relay. |
| **Templates** | A subject and a body written in MJML, a markup language that compiles to mail-safe HTML. Each has translations per language and uses the tenant's branding. |
| **Suppression list** | Addresses that never get mail. Every send checks it. |
| **Delivery webhooks** | Your provider calls LyEve when a message is delivered, bounces or draws a complaint, and LyEve records it. |

Every send checks the tenant's suppression list. A suppressed address is
dropped. A send with nobody left is refused. If the list cannot be read, the
send is refused too.

## Who can use each part

| Part | Who | License |
|---|---|---|
| Providers, templates and triggers | An admin or a super admin, for their own tenant | A second provider, the **Provider API** transport, a sixth template and creating or changing a trigger need `email-pro` |
| **Fallback transport**, the relay | A super admin only | None |
| The **Email** entry in the sidebar | Shown to a super admin only | None |

An admin may use every screen but the relay, yet the sidebar does not list
**Email** for an admin. An admin types the address after the console's host
instead. For the stack from the quickstart, that is
`http://localhost:8080/admin/settings/email`. The page then shows the
provider pool without the **Fallback transport** section.

## In the console

Open **Settings** > **Email** as a super admin, or the address above as an
admin. The page has these parts:

- **Provider pool** lists the tenant's providers with their **Transport**,
  **Endpoint**, **From**, **Delivery webhook**, **Priority** and **Status**.
  With none, it says **No providers yet**.
- **New provider**, at the top right, opens the provider form. You pick
  **SMTP** or **Provider API** as the **Transport**, fill in the **From
  address** and the server or API details, then set **Priority**, **Max per
  hour** and **Status**. A provider you create joins the pool at once.
- **Fallback transport**, below the pool, holds the relay's `SMTP_*`
  settings, each with its own **Save**. Only a super admin sees it. The relay
  is used when the pool is empty or every provider fails.
  [Save the relay in the console](#save-the-relay-in-the-console) walks it.

The **Implicit TLS** switch on an SMTP provider starts off. Turn it on for a
server that expects TLS from the first byte, usually on port 465. Leave it off
for a server on port 587. When it is off, the connection upgrades with
STARTTLS, and a send through a server that does not offer it fails. A
provider's server must be on a public
address, so a mail catcher on your own machine goes in the
[relay](#send-through-one-relay) instead. If you turn it on
for a server that starts in plain text, the send fails with
`TLS handshake: tls: first record does not look like a TLS handshake`.

![The New provider form with the SMTP transport, the from address noreply@example.com, the host smtp.example.com on port 587, a username, a hidden password and the Implicit TLS switch turned off.](images/email.png)

**Templates**, at the top of the page, opens **Email templates**. It lists
every template with its subject and status. Above the list it counts the
tenant's templates. A free install shows the count and the ceiling, such as
`3 of 5 templates`. With `email-pro` it shows `3 templates, no limit`.
**New template** adds a template. Each row has buttons to preview, edit and
delete it. The two templates marked **Required** have no delete button.

In the template form, **Status** offers **Active**, **Draft** and
**Archived**. Only an active template is sent. A required template shows no
**Status**, because it stays active. The eye button opens a preview, such as
**Preview of welcome**, which renders the mail with sample values. It loads no image from
another site.

**Triggers**, beside **Templates**, opens **Email triggers**, where you manage
the [content triggers](#mail-when-content-changes).

![The Email templates page with email-pro, 3 templates and no limit, listing the required magic-link and password-reset templates and a welcome template, all three active.](images/email-templates.png)

## Try it

These steps create a template, translate it and preview it. They work on a
free install. For the console steps, sign in to LyEve Console. For the API
steps, you need an admin token in the shell variable `TOKEN`. The
[quickstart](../getting-started/quickstart.md#3-sign-in) shows how to get one.

**1. See the built-in bodies you can start from.**

<div class="paths">
<div data-path="console">

1. Open **Settings > Email** and choose **Templates**.
2. Choose **New template**.
3. Open the **Start from** list.

It lists **A blank template** and the five [starters](#starters): `welcome`,
`mfa-enrollment`, `invoice`, `weekly-digest` and `account-deactivation`.
Picking a starter fills in its subject and body, and its name when **Name**
is empty.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/email-templates/starters \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds seven entries in `data`, the two
[required templates](#required-templates) first. Each carries its `key`,
`subject`, `mjml_source` and `required`. The third entry, with its body cut
short here:

```json
{"key": "welcome", "subject": "Welcome to {{.Branding.CompanyName}}", "mjml_source": "<mjml>\n<mj-body>\n...", "required": false}
```

Copy a body you like into the next step, or write your own.

</div>
</div>

**2. Create a `welcome` template.**

<div class="paths">
<div data-path="console">

1. In the **New template** form, keep **A blank template** in **Start from**.
2. Enter `welcome` in **Name**.
3. Keep **Active** under **Status**.
4. Enter `Welcome to {{.Branding.CompanyName}}, {{.Vars.name}}!` in **Subject**.
5. Replace the text in **Body** with
   `<mjml><mj-body><mj-section><mj-column><mj-text>Hi {{.Vars.name}}, thanks for signing up.</mj-text></mj-column></mj-section></mj-body></mjml>`.
6. Choose **Create**.

The template joins the list. Choose the eye button on its row to preview it.
The preview fills in sample values, so its subject reads
`Welcome to LyEve, Ada!`. `LyEve` is the company name until you set your
tenant's [branding](#write-templates).

![A blank welcome template is given a subject and an MJML body, Create adds it, and its preview fills in the sample name.](./media/email-new-template.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email-templates \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "welcome", "subject": "Welcome to {{.Branding.CompanyName}}, {{.Vars.name}}!", "status": "active", "mjml_source": "<mjml><mj-body><mj-section><mj-column><mj-text>Hi {{.Vars.name}}, thanks for signing up.</mj-text></mj-column></mj-section></mj-body></mjml>"}'
```

The answer is `201` with the template. These are its main fields:

```json
{"id": "90ecad9a-1e28-4599-923d-b36db4d77a86", "key": "welcome", "subject": "Welcome to {{.Branding.CompanyName}}, {{.Vars.name}}!", "status": "active", "required": false, "created_at": "2026-12-17T16:11:01.383009651Z"}
```

It also carries `mjml_source`, the HTML it compiles to in `compiled_html`,
and `updated_at`. Keep the `id` for step 3.

If the tenant already holds a `welcome` template, the answer is `409`:

```json
{"code": "conflict", "error": "A template with that key already exists"}
```

Use that template, or delete it first.

</div>
</div>

**3. Add a French translation.** Only the API holds translations, because the
template form in console 0.35.0 has no language field. If you followed the
console path, get a token as
[Sign in](../getting-started/quickstart.md#3-sign-in) shows. Then read the
template's id into `TEMPLATE_ID`:

```bash
TEMPLATE_ID=$(curl -s http://localhost:3001/api/admin/email-templates/key/welcome \
  -H "Authorization: Bearer $TOKEN" | jq -r .id)
```

Add the translation:

```bash
curl -X PUT http://localhost:3001/api/admin/email-templates/$TEMPLATE_ID/translations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"locale": "fr", "subject": "Bienvenue chez {{.Branding.CompanyName}}, {{.Vars.name}} !", "mjml_source": "<mjml><mj-body><mj-section><mj-column><mj-text>Bonjour {{.Vars.name}}, merci pour votre inscription.</mj-text></mj-column></mj-section></mj-body></mjml>"}'
```

The answer is `200` with the translation. Its main fields:

```json
{"id": "0c6f67c4-f597-4d70-968e-2ddd068be19b", "template_id": "d25494b4-a45b-4625-9332-758de9332b88", "locale": "fr", "subject": "Bienvenue chez {{.Branding.CompanyName}}, {{.Vars.name}} !"}
```

It also carries `mjml_source`, `created_at` and `updated_at`. Sending the
same `locale` again replaces the translation.

**4. Preview it for a Canadian French reader, without sending.** The console's
preview uses sample values and no language, so this step is an API call on
both paths:

```bash
curl -X POST http://localhost:3001/api/admin/email-templates/key/welcome/preview \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"locale": "fr-CA", "vars": {"name": "Ana"}}'
```

```json
{"subject": "Bienvenue chez LyEve, Ana !", "html": "<!doctype html>\n<html ...", "template_id": "d25494b4-a45b-4625-9332-758de9332b88", "locale": "fr-CA"}
```

`html` holds the whole rendered mail, cut short here. `fr-CA` has no
translation, so the `fr` one is used. `LyEve` is the company name from the
tenant's branding, and the default until you set your own.

**5. See how much room the tenant has left.**

<div class="paths">
<div data-path="console">

**Email templates** shows the count above the list. On a free install it reads
`3 of 5 templates`. Once all five are in use, **New template** is turned off
and the page says **Every template slot is in use**. With `email-pro` it reads
`3 templates, no limit`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/email-templates/limits \
  -H "Authorization: Bearer $TOKEN"
```

On a free install with three templates:

```json
{"templates": {"limit": 5, "current": 3}}
```

`current` is how many templates the tenant holds and `limit` is the ceiling.
With `email-pro` the `limit` is `0`, which means no ceiling.

</div>
</div>

On a new tenant the count is `3`: the two required templates and `welcome`.

## Free and email-pro

| | Free | With `email-pro` |
|---|---|---|
| Providers per tenant | 1, on the `smtp` transport | Unlimited, so priority order and failover work, and the `api` transport |
| Templates | 5 per tenant under any name, the two required ones included. Each is yours in full: subject, body, translations and branding | Unlimited |
| Triggers | List and delete | Also create and update |
| Delivery records | Provider webhooks are recorded | Also the dashboard, one message's history and the list of received webhook events |
| Bounces | The suppression list | Also bounce classification, the bounce list and its stats |

The license is read on every request. Nothing stops sending when a license
lapses. Providers, templates and triggers you already hold keep delivering,
and every send still checks the suppression list. The relay from the `SMTP_*`
settings needs no license.

A second provider on a free install is refused with `402`:

```json
{"cap":"email.providers","current":1,"error":"cap_exceeded","limit":1,"upgrade_url":"https://app.lyeve.com/pricing?skus=plugin-email-pro\u0026utm_campaign=email.providers\u0026utm_medium=product\u0026utm_source=admin"}
```

A sixth template is refused the same way:

```json
{"cap":"email.templates","current":5,"error":"cap_exceeded","limit":5,"upgrade_url":"https://app.lyeve.com/pricing?skus=plugin-email-pro\u0026utm_campaign=email.templates\u0026utm_medium=product\u0026utm_source=admin"}
```

`limit` is the ceiling and `current` is what the tenant holds. `\u0026` is
how the JSON writes `&`.

A tenant that holds more than five templates when its license lapses keeps
every one of them, and they keep sending. Only creating another is refused,
until the tenant is back under five.

A route or option that needs `email-pro` answers `402` with:

```json
{"error":"payment_required","feature":"feature:email-pro","plugin":"email","upgrade_url":""}
```

## Send through one relay

Set the `SMTP_*` variables in the engine's environment. [Settings](#settings)
lists each one. A production relay:

```bash
SMTP_HOST=smtp.mailprovider.com
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=use-a-secret-manager
SMTP_FROM=noreply@example.com
SMTP_TLS=false
```

For local development, point it at a local mail catcher such as
[Mailpit](https://mailpit.axllent.org/). Nothing leaves your machine, and each
message shows in the catcher's web page:

```bash
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_FROM=noreply@example.com
SMTP_TLS=false
SMTP_ALLOWED_PRIVATE_NETWORKS=127.0.0.1,::1
```

The relay is checked at every send. Its host is resolved once, and the send
connects to the address it checked. A relay that resolves to loopback or a
private network is refused unless `SMTP_ALLOWED_PRIVATE_NETWORKS` lists every
address its name resolves to. `localhost` resolves to both `127.0.0.1` and
`::1`, so list both. A relay in `100.64.0.0/10`, the range Tailscale hands
out, needs no entry when the engine runs with
`LYEVE_OUTBOUND_ALLOW_CGNAT=true`.

`SMTP_TLS=true` uses implicit TLS, usually on port 465. Any other value
connects in plain text and upgrades with STARTTLS. A relay that does not offer
STARTTLS is refused, unless `SMTP_HOST` is `localhost`, `127.0.0.1` or `::1`.
TLS is 1.2 or later.

Line breaks are stripped from `From`, `To` and `Subject`, so a value cannot
add headers. LyEve does not DKIM-sign mail. Your relay or provider does, so
publish the SPF, DKIM and DMARC records it gives you.

### Save the relay in the console

A super admin can save the six relay settings, `SMTP_HOST` to `SMTP_TLS`,
without touching the engine's environment. An admin cannot read or save
them. `SMTP_ALLOWED_PRIVATE_NETWORKS` is never saved here, because only the
operator sets it, in the environment or the configuration file.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Email** and scroll to **Fallback transport**.
2. In the `SMTP_HOST` row, enter your relay's name, such as
   `smtp.mailprovider.com`, and choose **Save** in that row.
3. Enter `587` in the `SMTP_PORT` row and choose its **Save**. Do the same
   for `SMTP_FROM`, such as `noreply@example.com`.
4. Enter the relay's user name in `SMTP_USER` and its password in
   `SMTP_PASS`, each with its own **Save**. Both are write-only, so the
   console never shows a stored value, and a new one replaces it.

Each row confirms **Saved. It applies at the next engine restart.** A row
that shows **environment** and a lock is set by an environment variable,
which always wins, so it cannot be changed here.

</div>
<div data-path="api">

You need a super admin's token in `TOKEN`.

```bash
curl -X PUT http://localhost:3001/api/admin/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"values": {"SMTP_HOST": "smtp.mailprovider.com", "SMTP_PORT": "587", "SMTP_PASS": "use-a-secret-manager"}}'
```

The answer is `200` and names where each key now comes from:

```json
{"saved":[{"key":"SMTP_HOST","source":"admin","value":"smtp.mailprovider.com","editable":true},{"key":"SMTP_PASS","source":"admin","editable":true,"secret":true},{"key":"SMTP_PORT","source":"admin","value":"587","editable":true}]}
```

A password's value is never returned. A key only the operator may set is not
saved and is named under `refused`. When the request saved no key at all, the
answer is `409`:

```json
{"refused":[{"key":"SMTP_ALLOWED_PRIVATE_NETWORKS","reason":"set only by the operator, through an environment variable or the configuration file"}]}
```

To remove a saved value, send `null` for it, or an empty string for
`SMTP_USER` and `SMTP_PASS`. The key's `source` then reads `default` again.

</div>
</div>

The console says a change applies at the next engine restart. The mail itself
reads the relay at every send, so triggers, flows and the sign-in mails use
a saved relay from the next message on. To check it, create an entry that a
[trigger](#mail-when-content-changes) watches. If the relay cannot be
reached, the engine log names it, such as
`mailer: dial smtp.mailprovider.com:587: SMTP host does not resolve`.

## Send through a pool of providers

A provider is a mail server or mail API that belongs to one tenant. A pool of
more than one needs `email-pro`. The pool tries its providers in `priority`
order, `0` first. A provider that fails is skipped for the next one.
`max_per_hour` caps how many messages each one sends in an hour, and `0` means
no cap. A new provider warms up over its first 48 hours: it starts with 5% of
the mail and takes a growing share, and the rest goes to the next provider.

The first SMTP provider is free. To add one:

<div class="paths">
<div data-path="console">

1. Open **Settings > Email** and choose **New provider**.
2. Enter `primary` in **Name**.
3. Keep **SMTP** as the **Transport**, and enter `no-reply@example.com` in
   **From address**.
4. Under **SMTP server**, enter your server's name in **Host**, such as
   `smtp.mailprovider.com`, and `587` in **Port**.
5. Enter the **Username** and **Password** your mail service gave you. Leave
   **Implicit TLS** off, because port 587 starts in plain text.
6. Keep **Priority** at `0` and enter `1000` in **Max per hour**.
7. Choose **Create**.

The provider shows in **Provider pool** with **SMTP** under **Transport**.
The SMTP form in console 0.35.0 has no field for `webhook_secret`, which the
[delivery webhook](#record-deliveries-and-bounces) checks. Set that one over
the API.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "primary",
        "transport": "smtp",
        "host": "smtp.mailprovider.com",
        "port": 587,
        "username": "mailer",
        "password": "use-a-secret-manager",
        "from_addr": "no-reply@example.com",
        "priority": 0,
        "max_per_hour": 1000,
        "webhook_secret": "replace-with-a-long-random-secret"
      }'
```

The example host does not resolve, so put your own server's name in its
place. Saved with the host `smtp.gmail.com`, which resolves, the answer is
`201` with the provider:

```json
{"id": "da888216-85ca-4c2a-a867-e64d6d4316db", "tenant_id": "default", "name": "primary", "transport": "smtp", "host": "smtp.gmail.com", "port": 587, "username": "mailer", "from_addr": "no-reply@example.com", "use_tls": false, "priority": 0, "max_per_hour": 1000, "status": "active", "created_at": "2026-12-17T16:11:01.80155415Z", "updated_at": "2026-12-17T16:11:01.80155415Z"}
```

The password and the webhook secret are not in the answer. With the example
host as written, the answer is `400`:

```json
{"code": "bad_request", "error": "Invalid SMTP host: the name does not resolve"}
```

</div>
</div>

| `transport` | Sends through | Fields that matter |
|-------------|---------------|--------------------|
| `smtp` (default) | An SMTP server, STARTTLS or implicit TLS | `host`, `port`, `username`, `password`, `use_tls` |
| `api` | The provider's HTTP API, from a template you write | `api_key`, `api_base_url` and the `api_*` fields below |

`name`, `from_addr`, `priority`, `max_per_hour`, `status` and `webhook_secret`
apply to both. `status` is `active` or `paused`. Passwords, API keys and
webhook secrets are never returned. To rotate one, send a new value on
`PUT /api/admin/email/providers/{id}`. Leave it out to keep the stored one.

A provider's host must resolve to a public address. The check runs when you
save the provider and again at every send, and the send connects to the
address it checked. `SMTP_ALLOWED_PRIVATE_NETWORKS` covers only the relay,
never a tenant's provider. A host in `100.64.0.0/10` is accepted when the
engine runs with `LYEVE_OUTBOUND_ALLOW_CGNAT=true`.

### Use any HTTP mail API

An `api` provider describes the provider's send request and how its webhook
reads, so any HTTP mail API works without a new LyEve release. Creating one,
or switching a provider to `api`, needs `email-pro`.

<div class="paths">
<div data-path="console">

1. Open **Settings > Email** and choose **New provider**.
2. Enter `mail-api` in **Name**, pick **Provider API** under **Transport** and
   enter `no-reply@example.com` in **From address**.
3. Under **Provider API**, enter the key your mail service gave you in
   **API key**.
4. Enter the service's address in **API base URL**, such as
   `https://api.mail.example.com`, and its send path in **Path**, such as
   `/v1/send`. Keep **Method** at **POST**. The example address does not
   resolve, so **Create** refuses it. Use your service's real address.
5. Choose **Add header**. Enter `Authorization` in **Header** and
   `Bearer {{api_key}}` in **Value**. LyEve puts the key in place of
   `{{api_key}}` at send time.
6. Enter the send request in **Body template**:
   `{"from": "{{from}}", "to": {{to}}, "subject": "{{subject}}", "html": "{{html}}", "text": "{{text}}"}`.
7. In **Message id path (optional)**, enter where the service's answer holds
   its message id, such as `id`. Leave it empty to keep LyEve's own id.
8. Under **Delivery webhook**, enter a long random value in **Webhook
   secret**. Your service sends it back with each event.
9. Enter where each field sits in the events your service posts: `event` in
   **Event path**, `recipient` in **Recipient path**, `message_id` in
   **Message id path** and `reason` in **Reason path (optional)**.
10. Under **Event map**, choose **Add mapping** once for each event name your
    service sends. Enter its name in **Provider value** and pick what it means
    in **Means**: `delivered` means `delivered`, `bounce` means
    `bounced_hard` and `complaint` means `complained`. **Remove mapping**, the
    bin beside a row, drops it.
11. Choose **Create**.

![The New provider drawer on the Provider API transport, filled in with the base URL https://api.mail.example.com, the path /v1/send, an Authorization header, the body template, the delivery webhook paths and three event mappings.](images/features-email-provider-api.png)

The list shows the provider with **API** under **Transport** and its base URL
under **Endpoint**. **Delivery webhook** shows the path on this engine to give
your service, such as `/api/v1/email/webhook/api/4b3fb43c-...` (shortened).
Each message then goes out as a `POST` to the base URL and path, with the key
in the `Authorization` header.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "mail-api",
        "transport": "api",
        "api_base_url": "https://api.mail.example.com",
        "api_key": "replace-with-your-key",
        "api_path": "/v1/send",
        "api_headers": {"Authorization": "Bearer {{api_key}}"},
        "api_body": "{\"from\": \"{{from}}\", \"to\": {{to}}, \"subject\": \"{{subject}}\", \"html\": \"{{html}}\", \"text\": \"{{text}}\"}",
        "api_message_id_path": "id",
        "webhook_secret": "replace-with-a-long-random-secret",
        "api_webhook_event_path": "event",
        "api_webhook_recipient_path": "recipient",
        "api_webhook_message_id_path": "message_id",
        "api_webhook_reason_path": "reason",
        "api_webhook_event_map": {"delivered": "delivered", "bounce": "bounced_hard", "complaint": "complained"},
        "from_addr": "no-reply@example.com",
        "priority": 1
      }'
```

As in the SMTP example, put your service's real address in `api_base_url`.
The example one does not resolve and answers `400` with
`Invalid api_base_url: the name does not resolve`. With a real address the
answer is `201` with the provider: its `id`, `transport` `api`,
`api_base_url`, `api_path`, `api_headers`, `api_body`, `api_message_id_path`,
the five `api_webhook_*` fields and the common fields. The key and the webhook
secret are not in the answer. Your service posts its events to
`/api/v1/email/webhook/api/{id}`, with this `id`.

</div>
</div>

<details>
<summary>Every api field</summary>

| Field | Meaning |
|-------|---------|
| `api_base_url` | Required. `https` and a public address, with an optional path. |
| `api_key` | Required. Encrypted at rest and never returned. |
| `api_method` | `POST` (default), `PUT` or `PATCH`. |
| `api_path` | Appended to the base URL. Starts with `/`, with no query or fragment. |
| `api_headers` | A map of header names to values. `{{api_key}}` is replaced by the key at send time, and `{{basic:<user>}}` by `base64(<user>:<key>)` for basic auth. A `Content-Type` of `application/x-www-form-urlencoded` sends form fields. The default is JSON. |
| `api_body` | Required. A JSON template with `{{from}}`, `{{to}}` (an array), `{{to_first}}`, `{{to_objects}}`, `{{subject}}`, `{{html}}`, `{{text}}` and `{{message_id}}`. Each fills a JSON value, so a quote or line break stays inside its string. Inside quotes it fills the string, and bare it fills the whole value. |
| `api_message_id_path` | Dotted path to the message id in the response, such as `data.message.id`. A number indexes an array. A response without it is a failed send. Empty keeps the engine's own id. |
| `api_webhook_event_path` | Dotted path to the event name in the provider's webhook. The webhook needs it. |
| `api_webhook_recipient_path` | Dotted path to the recipient, such as `data.to.0`. |
| `api_webhook_message_id_path` | Dotted path to the provider's message id. |
| `api_webhook_reason_path` | Dotted path to the bounce reason text. |
| `api_webhook_event_map` | Maps the provider's event names to `delivered`, `bounced_hard`, `bounced_soft`, `complained` or `deferred`. Unmapped events are ignored. |

</details>

A `2xx` answer is a sent message. Any other status fails the send with
`the provider answered <status>`, and the engine log holds the first 512 bytes
of the answer. Create and update refuse an `api` provider whose fields cannot
produce a valid request.

### Manage a provider

Each row of **Provider pool** has three buttons. Only the console has
**Duplicate**. The API changes a provider with
`PUT /api/admin/email/providers/{id}` and removes it with `DELETE` on the
same path.

| Button | What it does |
|---|---|
| **Edit** (pencil) | Opens the provider's fields, titled with its name, such as **Edit mail-api**. The password or API key shows **Stored and never shown. Leave blank to keep it.** Leave it blank to keep it, or type a new one to replace it. Choose **Save**. |
| **Duplicate** (two sheets) | Opens **New provider** filled in from the row, named with ` (copy)` added, such as `mail-api (copy)`, and set to **Paused**. The password or key is not copied, so type it. Choose **Create**. A second provider needs `email-pro`. |
| **Delete** (bin) | Asks, for example, **Delete provider mail-api?** and says that mail which would go through it goes to the next provider instead. Choose **Delete**. |

To pause a provider, choose **Edit**, pick **Paused** under **Status** and
choose **Save**. The row then shows `paused`, and the pool skips it until you
set it back to **Active**. When every provider of a tenant is paused, its mail
goes through the relay, and with no relay it is not sent.

## Record deliveries and bounces

Give your provider one of these webhook addresses, so LyEve records each
`delivery`, `bounce`, `complaint`, `block` and `deferred` event. Both are on
the Content API and need no token. Each allows 50 requests a second per
address, with bursts of 100. Each reads a body of at most 256 KiB. A
larger one answers `400` with `failed to read request body`, or `413` when its
`Content-Length` is over `MAX_JSON_BODY_BYTES`. The event is stored for the
provider's tenant, whatever the request says.

- `POST /api/v1/email/webhook/{provider}` for SMTP providers, where
  `{provider}` is the provider's `name`. The body is JSON with `event_type`
  (one of the five events above), `message_id` and `recipient`, and an
  optional `occurred_at`, the time of the event in RFC 3339. Sign it with the
  provider's `webhook_secret`:
  1. Take the current Unix time and the raw body, and join them as
     `<unix time>.<raw body>`.
  2. Compute the HMAC-SHA256 of that string with the secret, as hex.
  3. Send it as `X-Webhook-Signature: t=<unix time>,sha256=<hex>`.

  A signature older than five minutes is refused. An event is recorded once:
  a second one with the same type, message id, recipient and `occurred_at`
  also answers `201`, and nothing new is stored. The plain forms `sha256=<hex>` and `<hex>` sign the raw body
  alone and are accepted too, without that replay protection. A wrong
  signature answers `401` with `webhook signature verification failed`.
- `POST /api/v1/email/webhook/api/{provider_id}` for `api` providers, where
  `{provider_id}` is the provider's `id`. Send the provider's
  `webhook_secret` as an `X-Webhook-Token` header or a `?token=` parameter. A
  wrong one answers `401` with `webhook authentication failed`.

On an install with several tenants, use a host that
[belongs to the tenant](tenants.md#serve-a-tenant-on-its-own-domain). The SMTP
address checks the signature only against the providers of the host's tenant,
so an event sent to another tenant's host answers `401`. With
`MULTI_TENANT=true`, a host that belongs to no tenant answers `404` on both
addresses. Without it, such a host is served as the `default` tenant.

To try the SMTP webhook, sign and send an event for the `primary` provider
from the previous section, with the secret you gave it:

```bash
BODY='{"event_type": "delivery", "message_id": "m-1", "recipient": "ada@example.com"}'
TS=$(date +%s)
SIG=$(printf '%s' "$TS.$BODY" | openssl dgst -sha256 -hmac 'replace-with-a-long-random-secret' -r | cut -d' ' -f1)
curl -X POST http://localhost:3002/api/v1/email/webhook/primary \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: t=$TS,sha256=$SIG" \
  -d "$BODY"
```

The answer is `201` with what was recorded:

```json
{"created_at": "2026-12-17T16:11:01.829932203Z", "event_type": "delivery", "id": "8a8dccb0-970f-4fe1-b984-8937f367a2c8", "message_id": "m-1", "provider": "primary", "raw_payload": "{}", "recipient": "[redacted-email]", "tenant_id": "default"}
```

On an install that masks personal data, the recipient shows as
`[redacted-email]` in answers.

The engine also serves an open pixel at
`/api/v1/email/o/{message_id}/{recipient}` and a signed click redirect at
`/api/v1/email/c/{message_id}/{recipient}`. In v0.68.0 the mail LyEve sends
carries neither, so the dashboard counts no opens or clicks.

### Read what happened to a message

Only the API reads delivery results, because console 0.35.0 has no screen
for them. Reading them needs `email-pro`, and the suppression check is free.
These steps follow the `mail-api` provider from
[Use any HTTP mail API](#use-any-http-mail-api), with its event map.

**1. A message goes out.** A trigger, a flow or a sign-in mail sends through
the pool. LyEve records each message the pool sends, one row per recipient,
under its own message id and the id your service answered with. Mail that
goes out through the relay is not recorded, so the dashboard does not count
it.

**2. Your service reports what happened.** It posts each event to the
provider's delivery webhook. A delivery, as your service would send it:

```bash
curl -X POST http://localhost:3002/api/v1/email/webhook/api/$PROVIDER_ID \
  -H "X-Webhook-Token: replace-with-a-long-random-secret" \
  -H "Content-Type: application/json" \
  -d '{"event": "delivered", "message_id": "msg-0001", "recipient": "ada@example.com"}'
```

`PROVIDER_ID` holds the provider's `id`. The answer is `200` with how many
events were recorded:

```json
{"recorded":1}
```

A bounce is recorded the same way, and its `reason` sorts it into a category:

```bash
curl -X POST "http://localhost:3002/api/v1/email/webhook/api/$PROVIDER_ID?token=replace-with-a-long-random-secret" \
  -H "Content-Type: application/json" \
  -d '{"event": "bounce", "message_id": "msg-0002", "recipient": "gone@example.com", "reason": "550 5.1.1 User unknown"}'
```

It answers `{"recorded":1}` too. `bounce` maps to `bounced_hard`, so
`gone@example.com` joins the suppression list with the reason
`invalid_mailbox`. An event name the map does not hold answers
`{"recorded":0}` and stores nothing.

When your service names a message id that LyEve's own send holds, the event
is filed under LyEve's message id. Otherwise it keeps your service's id.

**3. List what arrived.**

```bash
curl http://localhost:3001/api/admin/email/webhooks \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the newest event first, 50 to a page. The bounce from step 2:

```json
{"bounce_type": "permanent", "created_at": "2026-12-21T12:02:46.900384Z", "event_type": "bounce", "id": "186a4445-...", "message_id": "msg-0002", "provider": "mail-api", "raw_payload": "{...}", "recipient": "[redacted-email]", "tenant_id": "default"}
```

The `id` is shortened here. `event_type` is `delivery`, `bounce`,
`complaint`, `block` or `deferred`. Take a `message_id` from this list for
step 5.

**4. Read the totals.**

```bash
curl http://localhost:3001/api/admin/email/dashboard \
  -H "Authorization: Bearer $TOKEN"
```

Pass `start` and `end` as `YYYY-MM-DD`, at most 367 days apart. The default
is the last 30 days. The answer holds a `summary` of totals and a
`breakdown` list with one entry per day. After step 2, the summary reads:

```json
{"total_sent": 0, "total_delivered": 1, "total_opened": 0, "unique_opened": 0, "total_clicked": 0, "unique_clicked": 0, "total_bounced": 1, "hard_bounces": 1, "soft_bounces": 0, "total_complaints": 0}
```

`total_sent` counts the recipients the pool sent to, and stays `0` here
because these events name no message LyEve sent. Each `breakdown` entry
carries its `date` and the day's `sent`, `delivered`, `opened`, `clicked`,
`bounced` and `complaints`.

**5. Read one message.**

```bash
curl http://localhost:3001/api/admin/email/message/msg-0001 \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"message_id": "msg-0001", "recipient_count": 0, "status": "", "tenant_id": "default", "webhook_events": [{"event_type": "delivery", "message_id": "msg-0001", "provider": "mail-api", "recipient": "[redacted-email]", "created_at": "2026-12-21T12:02:46.89182Z"}]}
```

The event is cut to its main fields. For a message the pool sent, `status`
reads `sent`, `sent_at` gives the time and `recipient_count` counts its
recipients. A message id with no send and no event answers `404` with
`message not found`.

**6. Check the bounce and the address.**

```bash
curl http://localhost:3001/api/admin/email/bounces/stats \
  -H "Authorization: Bearer $TOKEN"

curl "http://localhost:3001/api/admin/email/suppressions/check?email=gone@example.com" \
  -H "Authorization: Bearer $TOKEN"
```

The first answers `{"hard":1,"soft":0}` and the second
`{"suppressed":true}`. Every later send to `gone@example.com` drops it.
[Bounces and suppressions](#bounces-and-suppressions) shows how to remove an
address from the list.

## Write templates

Templates are MJML compiled to HTML. Inside one, `{{.Vars.<name>}}` prints a
value you pass when you send. `{{.Branding.<field>}}` prints a field of the
tenant's branding: `CompanyName`, `LogoURL`, `PrimaryColor`, `SecondaryColor`
or `FooterText`. Until you set branding, `CompanyName` is `LyEve` and the
colors are `#005A77` and `#22CC88`.

`mj-text` holds HTML. Bold and italic text, links, line breaks, lists, tables
and images are kept. Every other element, scripts included, is reduced to its
text. Attributes such as event handlers are removed. A link or an image must
point to an `https:`, `http:`, `mailto:` or `tel:` address, a path or a
fragment, or come from a variable.

- A tenant holds five templates for free, under any key, the two required
  ones included. `email-pro` removes the ceiling.
- `status` is `draft`, `active` or `archived`. Only an active template is
  sent.
- `mjml_source` holds up to 16 KiB (16,384 bytes), and a larger one is refused
  with `400`. The HTML it compiles to holds up to 60,000 bytes, and a body
  that compiles larger is refused with `422`. A subject with a line break is
  refused with `400`.
- A subject or a body cannot use `range`, `template` or `block`, and a save
  that does is refused with `422`. Use `if` and `with` for conditions. To send
  a list, pass it as the text of one variable. A translation saved with a
  subject and no body is not checked, and a send skips it when its subject uses
  one of the three.
- One mail renders to at most 2 MiB. A larger one is not sent, and its preview
  answers `template render failed`. A password reset or magic link mail goes out
  in its [built-in version](#required-templates) instead.
- A send picks the requested locale, then its language (`fr` for `fr-CA`),
  then `en`, then the base template.

A template saved before engine v0.68.0 can still hold `range`, `template` or
`block`. A send skips that version and tries the next one in the order above,
and last the built-in body when the key has one. With none left, the mail is
not sent. The engine logs a warning with the template's key. Rewrite the
subject and body without them, so your own wording is sent again.

To set the tenant's branding, send `PUT /api/admin/email-templates/branding`
with `tenant_id`, `company_name`, `logo_url`, `primary_color`,
`secondary_color` and `footer_text`. An admin reads and changes only their
own tenant's branding.

### Required templates

Every tenant has a `password-reset` and a `magic-link` template.
[Password reset](password-reset.md) and [magic link sign-in](magic-link-sign-in.md)
send from them, so the mail your users receive carries your wording and your
branding. Edit either one in full: the subject, the whole body and a
translation per language.

Three rules keep those mails working:

- Neither can be deleted (`409`) or set to any status but `active` (`422`).
- The body, and the body of each translation, must print the template's link.
  A save without it answers `422`.
- The body must compile and render, and the subject cannot be empty.

| Template | Must print | Also available |
|---|---|---|
| `password-reset` | `{{.Vars.reset_link}}` | `{{.Vars.expires_in}}`, which is `1 hour`, and `{{.Vars.email}}` |
| `magic-link` | `{{.Vars.magic_link}}` | `{{.Vars.expires_in}}`, how long the link works, and `{{.Vars.email}}` |

If a send cannot use the tenant's copy, because it is missing or cannot be
rendered, the built-in version goes out instead. A reset or sign-in link always
reaches the person who asked for it.

A copy you never edited follows the built-in version. When an update improves
the built-in body, your users receive the new one. Once you change its
subject or body, updates leave the template as you wrote it.

### Starters

Five more built-in bodies are ready to copy: `welcome`, `mfa-enrollment`,
`invoice`, `weekly-digest` and `account-deactivation`.
`GET /api/admin/email-templates/starters` lists them after the two required
ones, each with its `key`, `subject` and `mjml_source`. Create a template from
one with `POST /api/admin/email-templates` and change whatever you like. A
starter takes no room until you create a template from it, and a template you
already hold under one of these keys stays as it is.

## Mail when content changes

A trigger sends a template when content changes, without a flow. Manage
triggers on **Settings** > **Email** > **Triggers** or through
`/api/admin/email/triggers`. Creating and changing one needs `email-pro`.
Listing and deleting are free. Without the license, the page says
**Triggers cannot be created or changed**, and **New trigger** and **Edit**
are turned off.

The steps below mail `welcome`, the template from [Try it](#try-it), to each
new subscriber and to your team. They watch a `newsletter_signup` content
type with a text field `name` and an email field `email`. Create it first,
over the API:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "newsletter_signup", "display_name": "Newsletter signup", "fields": [{"name": "name", "field_type": "text", "required": true}, {"name": "email", "field_type": "email", "required": true}]}'
```

The answer is `200` with the content type. You can build the same type in
**Schema builder** instead, as [the data model](../concepts/data-model.md)
describes.

**Create the trigger.**

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Email** and choose **Triggers**.
2. Choose **New trigger**.
3. Enter `Welcome new subscribers` in **Name**.
4. Keep **A record is created** in **When**.
5. Pick `newsletter_signup` in **In**.
6. Pick `welcome` in **Template**. Each entry shows a template's name and
   subject, and the list offers only active templates.
7. Enter `team@example.com` in **Send to**.
8. Keep `email` in **Recipient field**. It names the entry's field that holds
   the subscriber's address.
9. Leave **Locale** empty to send `en`, and keep **Enabled** on.
10. Choose **Create**.

The trigger joins the list. **When** reads
**A record is created in newsletter_signup**, **Template** reads `welcome`
and **To** reads **team@example.com, the record's email**.

![Email triggers with the Welcome new subscribers trigger saved: a record is created in newsletter_signup, the welcome template, sent to team@example.com and the record's email.](images/features-email-trigger.png)

![A trigger named Welcome new subscribers is set to mail the welcome template when a newsletter signup is created, and it joins the list.](./media/email-new-trigger.mp4)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/email/triggers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Welcome new subscribers", "event": "after_create", "schema": "newsletter_signup", "template_key": "welcome", "to_static": ["team@example.com"], "to_field": "email"}'
```

The answer is `201` with the trigger:

```json
{"id": "c4777cc9-...", "tenant_id": "default", "name": "Welcome new subscribers", "event": "after_create", "schema": "newsletter_signup", "template_key": "welcome", "to_static": ["team@example.com"], "to_field": "email", "locale": "", "enabled": true, "created_at": "2026-12-21T11:59:13.358422Z", "updated_at": "2026-12-21T11:59:13.358422Z"}
```

The `id` is shortened here. A trigger with no recipient answers `422` with
`give at least one recipient, fixed or from a record field`.

</div>
</div>

**See that it worked.** Create a `newsletter_signup` entry with your own
address in `email`. The mail goes out after the write has answered, through
the pool or the relay. A send that fails is logged and does not fail the
write. With no provider and no relay, the engine log reads
`email trigger send failed` with `email: no mail transport configured`.
With an `api` provider, [read the delivery](#read-what-happened-to-a-message)
once your service reports it.

On each row, the pencil opens **Edit** with the same fields, and **Save**
keeps a change. The bin asks **Delete trigger Welcome new subscribers?** and
says that mail stops going out for this event. Choose **Delete**. To stop a
trigger and keep it, turn **Enabled** off. Its row then shows `off`.

| Field | In the console | Meaning |
|-------|----------------|---------|
| `name` | **Name** | A label. |
| `event` | **When** | `after_create`, `after_update` or `after_delete` on an entry, or `review.transitioned` and `review.sla.breached` from [editorial review](editorial-review.md). The console names them **A record is created**, **A record is updated**, **A record is deleted**, **A review moves to another stage** and **A review misses its deadline**. |
| `schema` | **In** | The content type to watch, or `*` for all (**Every content type**). Empty means `*`. For a review event, the content type of the entry under review. |
| `template_key` | **Template** | The template to send. Only an active template is sent. |
| `to_static` | **Send to** | Fixed addresses, at most 50. The console separates them with commas. |
| `to_field` | **Recipient field** | A field of the entry that holds one more address. |
| `locale` | **Locale** | Which translation to send. Empty sends `en`. |
| `enabled` | **Enabled** | On or off. A trigger that is off keeps its settings and sends nothing. |

`to_static` or `to_field` is required, and one mail reaches at most 50
addresses. The entry's fields become the template's `{{.Vars}}`, with `event`,
`schema` and `record_id` added. So `welcome` greets the subscriber with
`{{.Vars.name}}`.

The console's **New trigger** form offers only active templates. When the
tenant has none, the page says **No active template** and offers no
**New trigger**. The API accepts any template key, even a draft, and a
trigger on a template that is not active sends nothing.

## Bounces and suppressions

A bounce is a message the receiving server refused. Bounce classification,
the bounce list and its stats need `email-pro`. The suppression list is free.
Only the API manages them, because console 0.35.0 has no page for the
suppression list or for bounces.

A bounce is classified as `hard` (permanent) or `soft` (temporary). It also
gets a category such as invalid mailbox, mailbox full, spam blocked, rate
limited, DNS failure or TLS failure. The class and category come from an
enhanced status code such as `5.1.1`, a plain SMTP code or the diagnostic
text. A hard bounce for a recipient problem adds the address to the
suppression list.

```bash
curl -X POST http://localhost:3001/api/admin/email/bounces/classify \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"recipient": "gone@example.com", "smtp_code": "550", "smtp_enhanced": "5.1.1", "raw_message": "550 5.1.1 User unknown"}'
```

The answer is `201` with the recorded bounce:

```json
{"auto_suppress": true, "category": "invalid_mailbox", "class": "hard", "created_at": "2026-12-18T03:18:08.948443853Z", "id": "39f04edf-365f-4e05-9b29-5ef0fed99088", "message_id": "", "occurred_at": "2026-12-18T03:18:08.948443853Z", "provider": "", "raw_message": "550 5.1.1 User unknown", "recipient": "[redacted-email]", "smtp_code": "550", "smtp_enhanced": "5.1.1", "tenant_id": "default"}
```

`auto_suppress` is `true`, so `gone@example.com` is now on the suppression
list with the reason `invalid_mailbox`.

Add an address to the suppression list, then check it:

```bash
curl -X POST http://localhost:3001/api/admin/email/suppressions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "Do-Not-Mail@example.com", "reason": "requested"}'

curl "http://localhost:3001/api/admin/email/suppressions/check?email=do-not-mail@example.com" \
  -H "Authorization: Bearer $TOKEN"
```

The first call answers `201` with the entry, its `id`, `email`, `reason` and
`created_at`. The check answers:

```json
{"suppressed": true}
```

Addresses are stored in lower case. Remove one with
`DELETE /api/admin/email/suppressions/{email}`, percent-encoded if needed.
`GET /api/admin/email/bounces/stats` counts hard and soft bounces, the last 30
days by default.

## Use it in flows

- `email.render` renders a template (by key or id) with `variables` and an
  optional `locale`, and outputs the subject, HTML and text. It sends nothing,
  and it renders drafts too.
- `email.send_template` takes the same inputs plus `to`, then renders and
  sends. A test run sends nothing.

```json
{"type": "email.send_template", "config": {"template": "welcome", "to": ["{{ input.email }}"], "variables": {"username": "{{ input.name }}"}, "locale": "fr"}}
```

Both run in the flow's tenant and refuse a `tenant_id` variable. Both need
`flow-pro`, because they hand mail to any address. See [Flows](flows.md).

## Settings

Each setting is read from its environment variable or the configuration file.
A super admin can also save the six relay settings, `SMTP_HOST` to
`SMTP_TLS`, in **Fallback transport** on the console's **Email** page. The
environment variable wins.

| Variable | What it does | Default |
|----------|---------|---------|
| `SMTP_HOST` | Host of the relay. The relay exists only when this is set. | none |
| `SMTP_PORT` | Relay port | `587` |
| `SMTP_USER`, `SMTP_PASS` | Relay credentials. Leave them out to send unauthenticated. | none |
| `SMTP_FROM` | Default `From` address, such as `noreply@example.com` or `Name <addr>` | none |
| `SMTP_TLS` | Exactly `true` for implicit TLS, usually on port 465. Any other value uses STARTTLS, and a relay that does not offer it is refused unless it is on `localhost`. | `false` |
| `SMTP_ALLOWED_PRIVATE_NETWORKS` | Comma-separated CIDRs or addresses the relay may resolve to although they are private. Every address the name resolves to must be listed. An entry that does not parse is dropped. It never applies to a tenant's providers. | none |
| `ENCRYPTION_KEY` | Encrypts provider passwords, API keys and webhook secrets at rest | `JWT_SECRET`, a deprecated fallback that production refuses |
| `EMAIL_RETENTION_DAYS` | Days kept for sent and failed mail, delivery attempts, webhook events and bounces. A daily job deletes older rows, and `0` turns it off. | `365` |

If you set `LYEVE_PLUGINS` to choose which features start, include `email`.
See [Licensing and tiers](../concepts/licensing-and-tiers.md).

:::caution[Beta]
The `api` transport is in beta: there are no presets, unmapped webhook events
record nothing, and multipart request bodies are not supported.
:::

A privacy request exports a person's mail and delivery events in the tenant,
and an erasure request anonymizes them.

## Routes

All admin routes are on the Admin API and need the `admin` role.

<details>
<summary>Every email route</summary>

| Method | Path | Purpose |
|--------|------|---------|
| `GET`, `POST` | `/api/admin/email/providers` | List or create providers |
| `GET`, `PUT`, `DELETE` | `/api/admin/email/providers/{id}` | One provider |
| `GET`, `POST` | `/api/admin/email/triggers` | List triggers and the events they can watch, or create one |
| `PUT`, `DELETE` | `/api/admin/email/triggers/{id}` | Replace or delete a trigger |
| `POST` | `/api/admin/email/bounces/classify` | Classify and record a bounce |
| `GET` | `/api/admin/email/bounces` | List bounces (`class`, `category`, paginated) |
| `GET` | `/api/admin/email/bounces/stats` | Bounce counts |
| `GET`, `POST` | `/api/admin/email/suppressions` | List or add suppressions |
| `GET` | `/api/admin/email/suppressions/check?email=` | Whether an address is suppressed |
| `DELETE` | `/api/admin/email/suppressions/{email}` | Remove a suppression |
| `GET` | `/api/admin/email/webhooks` | Received webhook events |
| `GET` | `/api/admin/email/dashboard` | Delivery summary |
| `GET` | `/api/admin/email/message/{message_id}` | One message |
| `GET`, `POST` | `/api/admin/email-templates` | List or create templates |
| `GET` | `/api/admin/email-templates/limits` | The tenant's template count and ceiling |
| `GET` | `/api/admin/email-templates/starters` | The built-in bodies to copy from |
| `GET`, `PUT`, `DELETE` | `/api/admin/email-templates/{id}` | One template |
| `GET` | `/api/admin/email-templates/key/{key}` | A template by key |
| `POST` | `/api/admin/email-templates/key/{key}/preview` | Render with `vars` and `locale` |
| `PUT` | `/api/admin/email-templates/{id}/translations` | Create or update a translation |
| `DELETE` | `/api/admin/email-templates/{id}/translations/{locale}` | Delete a translation |
| `PUT` | `/api/admin/email-templates/branding` | Set branding |
| `GET`, `DELETE` | `/api/admin/email-templates/branding/{tenantID}` | Read or delete your tenant's branding |
| `POST` | `/api/v1/email/webhook/{provider}` | Provider webhook (public) |
| `POST` | `/api/v1/email/webhook/api/{provider_id}` | `api` provider webhook (public) |
| `GET` | `/api/v1/email/o/{message_id}/{recipient}` | Open pixel (public) |
| `GET` | `/api/v1/email/c/{message_id}/{recipient}` | Click redirect (public) |

</details>

## Errors

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `Invalid SMTP host: the name does not resolve`, `Invalid api_base_url: it resolves to a private or reserved address` | A host that does not resolve, or resolves to a private address. |
| `402` | `cap_exceeded` | A second provider, or a sixth template, without `email-pro`. |
| `402` | `payment_required` | A route or option that needs `email-pro`. |
| `422` | a message naming the field | A trigger with no name, an unknown event, no template, no recipient, more than 50 fixed addresses or an address that does not parse. |
| `422` | `An email template cannot use range, template or block.` | A template, or a translation with its own body, uses one of the three in its subject or body. |
| `422` | a sentence naming what is wrong | A body that compiles to more than 60,000 bytes of HTML, or a [required template](#required-templates) saved without its link, with an empty subject, with a status other than `active`, or with a body that does not render. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `provider name is required`, `SMTP host is required`, `From address is required` | A provider is missing a field. |
| `400` | `transport must be smtp or api` | An unknown transport. |
| `400` | `Invalid API template: ...` | The `api_*` fields cannot produce a request. |
| `400` | `Template key is required`, `Template subject is required` | A template is missing a field. |
| `400` | `subject must not contain line breaks` | A line break in a subject. |
| `400` | `validation failed on field "mjml_source"` | A body over 16 KiB. |
| `400` | `email is required`, `recipient is required` | A suppression or bounce is missing its address. |
| `401` | `webhook signature verification failed`, `webhook authentication failed` | A provider webhook did not verify. |
| `403` | `Access denied: tenant mismatch` | Branding of another tenant. |
| `404` | `provider not found`, `Template not found`, `Translation not found`, `email trigger not found` | A wrong id. |
| `404` | `Branding not found for this tenant` | Reading branding the tenant never set. |
| `409` | `A template with that key already exists` | The tenant already holds a template under that key. |
| `409` | `This template is required: the sign-in mails are sent from it. Edit it instead.` | Deleting `password-reset` or `magic-link`. |

</details>

## Related

- [Password reset](password-reset.md) and [magic link sign-in](magic-link-sign-in.md):
  the mail they send goes through this feature.
- [Flows](flows.md): send templates with conditions and steps.
- [Configuration](../reference/configuration.md): every setting.
