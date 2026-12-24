---
title: Add a form to a builder page
description: "Put a form on a builder page that saves each post in a content type or starts a flow. See what publish refuses and what visitors see."
sidebar:
  order: 5
covers:
  api: ["GET /api/admin/builder/server-keys", "POST /api/admin/api-keys", "POST /api/admin/builder/sites/{site}/form-key/revoke", "PUT /api/admin/builder/settings", "PUT /api/admin/builder/sites/{site}/server-key"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

A form block on a LyEve Builder page sends each visitor's post from their browser straight to
your engine. Each post goes to the one destination the form names: a content type, which stores
it as an entry, or a flow, which the post starts. An administrator chooses the content types and
flows forms may use. Publish refuses a form that sends anywhere else.

## Where a form can send

| Destination | What each post does |
|---|---|
| **Form submissions** | Adds an entry to Form submissions, the content type of the forms preset. The post's fields are kept together in its `data` field, so the form keeps whatever fields it has |
| Another content type | Adds an entry to that content type. Each form field fills the column of its name |
| A flow | Starts the flow with each field's value in its trigger. No content type stores the post |

The builder lists Form submissions first once it is allowed. [The forms preset](../reference/schema-presets.md#the-forms-preset)
describes its two content types, Forms and Form submissions.

Two kinds of content type take no form posts, so neither is ever offered as a destination:

- A content type that anyone can read through public delivery, because anyone could then read
  the posts.
- A content type with a unique field a form could fill, because a refused repeat would tell the
  visitor that the value is already stored.

## Allow destinations

An admin or a super admin chooses where forms may send.

<div class="paths">
<div data-path="console">

1. Open **Settings**, then choose **Builder connections**.
2. Choose the **Builder settings** tab, and find the **Where forms can send** card.
3. To use Form submissions, choose **Set up form submissions**. The console adds the Forms and
   Form submissions content types and lets forms send to Form submissions. A tenant that already
   has Form submissions only gets permission to send to it.
4. Under **Content types**, tick each other content type forms may save posts into.
5. Under **Flows**, tick each flow forms may start.
6. Choose **Save** at the foot of the card. The card shows "Settings saved."

**Flows** lists only the flows whose trigger is the builder form event. A warning beside a ticked
flow says when the flow no longer exists, starts from another trigger or is not active. A post to
such a flow starts nothing.

</div>
<div data-path="api">

Apply the [forms preset](../reference/schema-presets.md) first if forms should send to Form
submissions. Then name the destinations in the builder's settings:

- `form_schemas` lists the content types forms may save posts into, by name.
- `form_flows` lists the flows forms may start, by slug.

The route takes a session token, as [Connect the builder](connect.md) describes. A field you
leave out keeps its value.

```bash
curl -X PUT http://localhost:3001/api/admin/builder/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"form_schemas": ["form_submissions", "quote_requests"], "form_flows": ["new-lead"]}'
```

The answer is `200` with every builder setting:

```json
{"allowed": false, "lifetime_days": 90, "show_schemas": [], "writes_per_minute": 120, "max_writes_per_minute": 120, "form_schemas": ["form_submissions", "quote_requests"], "form_flows": ["new-lead"], "form_static_sites": []}
```

Each list holds at most 50 names, and an empty list lets forms send nowhere. A refused value
answers `422` with the code `settings_invalid`, the `field` it concerns and a sentence in
`error`. For example, a content type served on public delivery is refused with "Forms cannot
write into press_release, because the public delivery routes serve its entries."

A flow is checked only for the shape of its slug. Make sure each slug names an active flow whose
trigger is the builder form event.

</div>
</div>

Taking a content type or a flow off the list stops its forms at once. A visitor's post to one
of them then gets a plain not-found page.

## Build a form

In the builder, add a **Form** block to a page. Then set it up in **Properties**:

1. Under **Send posts to**, choose **Content type** or **Flow**.
2. Choose the content type or the flow this form sends to.
3. Under **Fields**, keep 1 to 12 fields. Give each a **Name**, a **Label** and a **Type**. Tick
   **Required** when the visitor must fill the field.
4. Set the **Button label**, the text on the button that sends the form.
5. Set the **Message after sending**, which the visitor reads once the post is stored.

A field's **Name** is the key its value is stored under. It starts with a lower-case letter and
holds up to 40 lower-case letters, digits and underscores.

- With a content type, the name is the column the value fills. The builder builds each field from
  a column you pick, so its name and type fit from the start.
- With Form submissions or a flow, the name is the key the value is kept under.

A form with no destination publishes, but takes no posts. The builder warns "This form has no
destination yet. Choose a content type or a flow for its posts."

## Field types

| Type | What the visitor enters | Longest value | Columns it fills |
|---|---|---|---|
| **Text** | One line of text | 200 characters | `text` |
| **Email** | One email address | 254 characters | `email`, `text` |
| **Phone** | A phone number | 40 characters | `text` |
| **Long text** | Several lines of text | 5,000 characters | `text` |
| **Checkbox** | A box to tick | | `boolean`, `text` |
| **Number** | A plain number, such as `-12` or `0.5`, with no exponent. With **Whole numbers only** on, a number with no decimal point | 40 characters | `number`, `decimal`, `text`, and `integer` with **Whole numbers only** on |
| **Date** | A calendar day | | `date`, `text` |
| **Link** | A full `http` or `https` address | 2,048 characters | `url`, `text` |
| **Choice** | One of its options, from a list that opens on "Choose one" | | `text`, or a column whose allowed values hold every option |

A **Choice** has 1 to 50 options. Each option has two parts:

- A **Value** of up to 200 characters. A post stores it, so each option's value differs from
  every other's.
- A **Label** of up to 80 characters, which the visitor reads.

When you pick a column, the builder chooses the field's type from the column's type:

- An `integer` column gives a **Number** with **Whole numbers only** on.
- A `number` or `decimal` column gives a **Number**.
- A `date` column gives a **Date**, and a `url` column a **Link**.

The builder offers no field for a `datetime`, `uid`, `media`, `json`, `relation` or `rich_text`
column.

### A choice and a column's allowed values

A column with an `enum` rule (see [Fields](../concepts/data-model.md#fields)) takes only a
**Choice**. Every option's value has to be one of the rule's values. The column may be `text`,
`email`, `url`, `date`, `integer`, `number` or `decimal`. Values are compared as text, so an
`integer` column that allows 1 to 5 takes the options `1` to `5`. A `boolean` or `json` column
with an `enum` rule takes no form field.

When you pick such a column, the builder gives it a **Choice** with one option for each allowed
value, labeled with the value. You can change the labels and remove options. Each option's value
stays one of the column's values.

## What publish refuses

[Publish](publishing.md) checks every form on the pages and sections it publishes. A form that
cannot post refuses the whole action with `422`, and nothing is published. The answer lists each
refused form under `blocks`, with its block `id`, the `field` it concerns and a `code`. The
builder shows each refusal beside the form's destination or the field it names.

| Code | Why |
|---|---|
| `form_destination_invalid` | The destination is not exactly one content type or one flow |
| `form_destination_not_listed` | The content type or flow is not on the administrator's lists. Or the content type was deleted, opened to public delivery or given a unique field since |
| `form_preset_missing` | The form sends to Form submissions, but the tenant does not hold the whole forms preset. Apply it in the schema builder, then publish |
| `form_field_not_column` | A field's name is not a column of the content type |
| `form_field_type` | The column cannot store the field's type, or the column has allowed values and the field is not a **Choice** |
| `required_column_missing` | A required column with no default has no required field. A **Checkbox** always sends a value, so it fills a required column whether or not it is required |
| `form_field_options` | A **Choice** does not have 1 to 50 options with a value of up to 200 characters and a label of up to 80 |
| `form_option_not_allowed` | An option's value is not one of its column's allowed values |

Publish runs these checks again every time. A form that published once is refused when its
content type changes under it.

## What a visitor sees

This section describes a page your site's server draws. A site published as static files differs
in a few places, which [A site published as static files](#a-site-published-as-static-files)
lists.

A post that is stored brings the visitor back to the form, which shows the **Message after
sending**. The page moves focus to that message, so a screen reader reads it out. The page needs
no script for any of it.

The visitor's browser checks each field's length, its format and whether it is required, before
it sends. Your engine checks them again, along with the content type's own rules, such as a
`min`, a `max` or a pattern. When the engine refuses a post, the form comes back with every value
the visitor typed. Each refused field is marked with what to fix, and the form shows one of these
lines:

| Why | What the visitor reads |
|---|---|
| A field's value | Your message was not sent. Correct the marked fields and send it again. |
| The page was open for more than an hour | Your message was not sent because the page was open too long. Send it again. |
| The form was already sent from this page | Your message was already sent from this page. Send it again if you meant to. |
| Too many posts | Your message was not sent because too many messages arrived at once. Wait a few minutes, then send it again. |

The typed values come back once, within 10 minutes. A reload or a later return draws the form
empty and asks for the message again.

One address may post 5 times a minute and 30 times an hour. A post past that comes back with the
form empty, because nothing of it is kept. A site takes 1,000 posts a day and a tenant 5,000. A
post past either limit comes back with its values.

:::note[Testing a form]
A post sent less than three seconds after the page was drawn is treated as automated. The
visitor sees the message after sending, and nothing is stored.
:::

## Manage posts

Posts are managed on LyEve Console's **Content** screens. Open **Content** and pick the
content type the form sends to.

A post to Form submissions is an entry with three fields:

- `form` is the Forms entry of the form it came from.
- `data` holds the post's fields.
- `status` starts as `new`.

Publish keeps one entry in **Forms** for each form. It is named after its page's title or its
section's name. Where two forms on one page need telling apart, the form's purpose or block id is
added. On that entry you set two fields:

- `notify_email`, the address the `form-submitted` flow template mails each new post to.
- `active`. A post to a form whose entry is not active gets a plain not-found page.

The [forms preset](../reference/schema-presets.md#the-forms-preset) lists every field.

An erasure or an export for a person reaches their posts. In Form submissions it finds them
through the email addresses in `data`. In another content type it finds them through the form's
first **Email** field.

## Start a flow

A flow that forms can start has an event trigger on the system event `builder.form.submitted`.
It starts only for a form whose destination names its slug, and only in the tenant the form was
posted to. The trigger's `data` carries `site`, `path`, `block`, `flow`, `submitted_at` and
`data`. The inner `data` holds each field's value as text under its name, so a node reads an
email field as `{{ trigger.data.data.email }}`. Starting a flow from a form is free. Mail and
chat nodes need the `flow-pro` feature. See [Flows](../features/flows.md).

## What your site needs

A form takes posts in one of two ways:

- On a page your site's server draws when it is asked for, signed with the site's form signing
  key.
- On a page published as static files, once an administrator lists the site under **Static
  sites**.

Any other page built ahead of time draws its forms disabled, and so does the builder's preview.
The preview says "Messages are sent from the published site, not from this preview." A published
page whose form cannot post says "This form is not accepting messages yet."

Either way, the engine takes a post only from the site's **Production address** or **Allowed
origin**, as set in the builder's **Site settings**. The steps below are for a site made from the
builder's Astro starter. Its own settings, such as `LYEVE_SITE_ID`, stay as they are.

### A site with its own server

1. Run `pnpm form-key`. It prints a `LYEVE_FORM_SIGNING_KEY=` line and the public key that goes
   with it.
2. Set that line where the site's server runs and where it builds. Never give it to a static
   build or commit it.
3. Set `LYEVE_PAGES` to `request`, so each page is drawn when it is asked for.
4. Set `LYEVE_ENGINE_URL` to your engine's address as visitors' browsers reach it, on the
   tenant's own hostname. Forms post to that address, and the engine finds the tenant from it.
5. Set the site's server key in `LYEVE_API_KEY`, as [Give the site its server
   key](#give-the-site-its-server-key) shows. The server reads a refused post back with it and
   fills the form again.
6. Build and deploy. The build tells the engine that the site takes form posts and sends the
   public half of the key. From then on, the builder offers the **Form** block.

A page with a form that can post is sent with `Cache-Control: private, no-store`. Each drawing
carries a form token of its own, and the engine takes each token once.

### A site published as static files

A static page holds no secret, so its forms post with no signature.

1. Give the site's `LYEVE_API_KEY` the scope `builder.form_static:read`. The build reads with it
   whether the site's forms may post, and the scope reads nothing else.
2. Deploy a static build with `LYEVE_SITE_ENV` set to `production`, and leave
   `LYEVE_FORM_SIGNING_KEY` unset. The engine refuses to list a site whose last production build
   reported a signing key.
3. An admin opens **Settings**, chooses **Builder connections**, then the **Builder settings**
   tab. On the **Where forms can send** card, they choose the site under **Static sites** and
   choose **Save**. With the API, the site's id goes in `form_static_sites` on the same settings
   route.
4. Build and deploy again. The build prints "The engine lists this site under Static sites, so
   its forms post from static files." The forms are now drawn enabled.

The build reads the list each time it runs. Build again after the site is added to the list or
taken off it. When a production build replaced the site's signing key, its static forms start
posting an hour after that build. A build within that hour draws them disabled.

A static form differs from a server-drawn one in three ways:

- Each address keeps the same 5 posts a minute and 30 an hour. A static site takes 200 posts a
  day, and the tenant's static sites take 1,000 a day between them.
- A refused post shows a page of the engine's own, headed "Your message was not sent". It shows
  what the visitor typed, the reason beside each refused field, and a link back to the form.
- The site's referrer policy has to send the origin, as `strict-origin-when-cross-origin` does.
  With `no-referrer`, the browser posts with no origin and the engine refuses the post.

### Replace the signing key

To replace the key of a site with its own server, run `pnpm form-key` again and redeploy. Forms
drawn before that deploy keep taking posts for an hour, the time a form token lasts. A second
production deploy within that hour stops them.

If the old key leaked, an admin stops those forms at once.

<div class="paths">
<div data-path="console">

1. Open **Settings**, choose **Builder connections**, then the **Builder settings** tab.
2. On the **Previous form signing key** card, choose the site under **Site**.
3. Choose **Revoke previous key**, then confirm with **Revoke previous key**.

The card then says the previous form signing key of your site is revoked. When no replaced key is
still taking posts, it says the site has no previous form signing key to revoke.

</div>
<div data-path="api">

Send the revoke for the site whose id is in `$SITE`. The id is the value the site builds with as
`LYEVE_SITE_ID`. The route takes a session token, as [Connect the builder](connect.md)
describes:

```bash
curl -X POST http://localhost:3001/api/admin/builder/sites/$SITE/form-key/revoke \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"status": "revoked"}`, or `{"status": "none"}` when no replaced key was still
taking posts. A site the tenant does not hold answers `404` with the code `entry_not_found`.

</div>
</div>

## Give the site its server key

A site with its own server reads a refused post back with its server key: the API key bound to
the site that collected the post. Any other key gets the `404` an unknown ticket gets, and the
form comes back empty. That includes a key bound to another site or to no site. A site has one
server key, and a key serves one site. An admin or a super admin binds it.

**Create server key** on the **Server keys** card under **Settings** >
**Builder connections** asks you to confirm it is you. You type your password, or the current
code from your authenticator app when your account has two-factor authentication. It then makes a key with no
role and binds it to the site. The engine refuses a key with no role when the server reads the
site's pages, so create and bind the key with the API.

Create an API key with the `editor` role and the scopes a server that draws pages on request
reads:

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Server key: my site", "roles": ["editor"], "scopes": ["content.lyeve_builder_sites:read", "content.lyeve_builder_pages:read", "content.lyeve_builder_sections:read", "content.lyeve_builder_themes:read", "builder.form_refusals:read", "builder.sheet:read"], "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If your account has
two-factor authentication, send the current code from your authenticator app as `mfa_code`
instead. An account with no two-factor authentication that sends no password gets `403` with
"password is required to confirm this change."

The answer is `201`. These are the fields this step uses:

```json
{"id": "d6fc7c90-c20e-4565-aeb4-ecc15433913c", "name": "Server key: my site", "enabled": true, "raw_key": "ly_f8697..."}
```

The answer also carries the key's roles, scopes, content types, tenant, usage limits, creation
time and the account that created it.
`raw_key` is the key itself, shown in full only in this answer. Store it now.

Bind the key to the site whose id is in `$SITE`, the value the site builds with as
`LYEVE_SITE_ID`. Send the `id` from the answer above as `key_id`. The route takes a session
token, as [Connect the builder](connect.md) describes:

```bash
curl -X PUT http://localhost:3001/api/admin/builder/sites/$SITE/server-key \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "d6fc7c90-c20e-4565-aeb4-ecc15433913c"}'
```

The answer is `200` with `site`, `key_id` and `bound_at`. A key that is already another site's
server key answers `409` with the code `server_key_taken`. A site the tenant does not hold
answers `404` with `entry_not_found`. `GET /api/admin/builder/server-keys` lists every site's
server key.

Set `raw_key` as `LYEVE_API_KEY` where the site's server runs and where it builds, then deploy. A
bind replaces the site's earlier server key for refused posts. That key keeps its other scopes,
so the site keeps reading its content with it until the deploy. After the deploy, [revoke the old
key](../features/api-keys.md#manage-keys).

A key the site already sets as `LYEVE_API_KEY` can be bound instead of a new one, when it holds
`builder.form_refusals:read`. The site then needs no new deploy.

Unless the site's server sets `LYEVE_FORM_SIGNING_KEY`, the builder's Astro starter signs its
forms with a key drawn from `LYEVE_API_KEY`. Deploying a new server key then also replaces the
form signing key. Forms drawn before that deploy keep taking posts for an hour.

## Related

- [Show content entries](content.md): list entries and give each entry a page, where a form can
  sit too.
- [Publish](publishing.md): the other checks a publish runs.
- [Schema presets](../reference/schema-presets.md): the forms preset and the `form-submitted`
  flow template.
- [Flows](../features/flows.md): build the flow a form starts.
