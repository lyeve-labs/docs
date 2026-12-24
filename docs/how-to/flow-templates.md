---
title: Start from a flow template
description: "Pick a starter flow, see what it needs, create it as a draft, test it and publish it."
sidebar:
  order: 13
covers:
  console: ["/admin/flows"]
  api:
    - "DELETE /api/admin/flows/templates/{id}"
    - "GET /api/admin/flows/templates"
    - "GET /api/admin/flows/{id}/export"
    - "GET /api/v1/flows/p/{flow_id}"
    - "POST /api/admin/auth/login"
    - "POST /api/admin/flows"
    - "POST /api/admin/flows/datasources"
    - "POST /api/admin/flows/datasources/{id}/test"
    - "POST /api/admin/flows/templates"
    - "POST /api/admin/flows/{id}/publish"
    - "POST /api/admin/flows/{id}/test"
    - "PUT /api/admin/flows/variables"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. Templates that call outside the instance require a license with the `flow-pro` feature. See [pricing](https://lyeve.com/pricing/).

Every install ships twenty-five starter flows, called templates. Each is a
complete [flow](../features/flows.md): a trigger and the steps it runs. You
create it as a draft, point it at your own content types and settings, test it
and publish it. Find yours in the table, set up what it needs, then follow the
steps below.

## Choose a template

Free templates run on every install. A `pro` template needs `flow-pro`, because
it sends mail, calls an outside API or reads a sheet or a database.

| Template | What it does | Best for | Tier | What it needs |
|---|---|---|---|---|
| `join-three-tables-api` | A `GET` endpoint that returns orders with their customer and shipments, cached 30 seconds and limited to 120 calls a minute | A frontend that needs related entries in one call | free | `orders`, `customers` and `shipments` content types |
| `bulk-import` | A `POST` endpoint that takes a JSON array of rows and creates one entry per row | Loading a spreadsheet export into a content type | free | A `customers` content type with `email`, `name`, `company` and `plan` fields, or yours in its place |
| `seo-sitemap` | Answers `sitemap.xml` built from the `pages` entries marked published | Search engines on a site built from LyEve content | free | A `pages` content type, variable `site_url` |
| `seo-robots` | Answers `robots.txt` built from rules kept as entries | Letting editors change crawl rules without a deploy | free | A `robots_rules` content type, variable `sitemap_url` |
| `edge-geo-redirect` | Redirects a visitor to a regional page by the country header your CDN sends | Sending visitors to their country's site | free | Nothing |
| `scheduled-import` | Fetches a JSON array of rows from an address every hour and creates or updates one entry per row | Keeping a content type in step with a feed another system publishes | pro | A `products` content type with `sku`, `name` and `price` fields, or yours in its place, variable `import_feed_url`, secret variable `import_feed_token` |
| `nightly-sheet-export` | Appends paid orders to a Google Sheet at 02:00 UTC | A finance team that works in Sheets | pro | A `google_sheets` datasource `reports`, variable `orders_sheet_id` |
| `enrich-on-create` | Looks up a new customer's email domain and writes company details back | Filling in company, industry and size without typing | pro | Secret variable `enrichment_api_key`, your provider's URL |
| `notify-on-failure` | Emails the operator when any flow run fails | Hearing about broken automations | pro | Variable `ops_email`, an email sender |
| `cdn-purge` | Purges an updated entry's two pages from Cloudflare | A cached site that must show edits at once | pro | An `http` datasource `cloudflare`, variables `cloudflare_zone_id` and `site_url` |
| `cdn-purge-delivery` | Purges every cached answer under the public delivery path from Cloudflare with one purge | A CDN in front of [content delivery](../features/content-delivery.md) | pro | An `http` datasource `cloudflare`, variables `cloudflare_zone_id` and `api_url` |
| `chat-notify` | Posts each new article to Slack, Discord or Telegram | Telling a team channel what was published | pro | An `http` datasource `chat`, variable `chat_provider` |
| `review-workflow` | Moves a `reviews` entry through draft, in review, approved and rejected, and mails the next person | A small approval loop | pro | A `reviews` content type, an email sender |
| `comment-moderation` | Asks a moderation service whether a new comment is spam and sets its status | Keeping spam off public comments | pro | The `comments` preset, an `http` datasource `moderation` |
| `form-submitted` | Mails each form submission to the form's address and can post it to a webhook | Contact and sign-up forms | pro | The `forms` preset, an email sender, and for the webhook an `http` datasource `form_webhook` and the variable `form_webhook` set to `on` |
| `form-hubspot-contact` | Creates or updates a HubSpot contact for each form submission, matched by email | Contact forms that feed a sales team | pro | The `forms` preset, secret variable `hubspot_token` |
| `form-salesforce-lead` | Creates or updates one Salesforce lead for each form submission, matched by the submission's id | Contact forms that feed Salesforce | pro | The `forms` preset, variable `salesforce_instance_url`, secret variable `salesforce_token`, a `Form_Submission_Id__c` field on Lead |
| `form-klaviyo-subscribe` | Subscribes a person who ticked the newsletter box to a Klaviyo list | Newsletter sign-ups with consent | pro | The `forms` preset, secret variable `klaviyo_private_key`, variable `klaviyo_list_id` |
| `form-mailchimp-subscribe` | Adds a person who ticked the newsletter box to a Mailchimp audience as pending | Newsletter sign-ups with consent | pro | The `forms` preset, secret variable `mailchimp_api_key`, variables `mailchimp_list_id` and `mailchimp_server_prefix` |
| `form-brevo-subscribe` | Asks Brevo to send its confirmation email to a person who ticked the newsletter box | Newsletter sign-ups with consent | pro | The `forms` preset, secret variable `brevo_api_key`, variables `brevo_list_id`, `brevo_doi_template_id` and `brevo_redirect_url` |
| `form-kit-subscribe` | Adds a person who ticked the newsletter box to a Kit form that asks them to confirm | Newsletter sign-ups with consent | pro | The `forms` preset, secret variable `kit_api_key`, variable `kit_form_id` |
| `crm-hubspot-contacts` | Creates or updates a HubSpot contact for each new customer, matched by email | Keeping HubSpot in step with sign-ups | pro | Secret variable `hubspot_token` |
| `crm-pipedrive-deals` | Creates a Pipedrive deal for each new order and stores the deal id on it | Sales follow-up on orders | pro | Secret variable `pipedrive_token`, a `pipedrive_deal_id` field on orders |
| `crm-salesforce-contacts` | Creates a Salesforce contact for each new customer | Teams that sell from Salesforce | pro | Variable `salesforce_instance_url`, secret variable `salesforce_token` |
| `cost-ledger` | Writes a nightly ledger of API requests per key and AI spend per model | Charging usage back to the teams behind each key | pro | A `postgres`, `mysql` or `mssql` datasource `replica`, variables `tenant_id` and `price_per_1k_requests`, a `cost_entry` content type |

On an instance without `flow-pro`, a pro template is still listed. Saving it
answers `402` and names each node that needs the license. A tenant without
`flow-pro` also keeps at most 20 flows, and a flow made from a template counts.
See [free and flow-pro](../features/flows.md#free-and-flow-pro).

## Before you start

- For the console steps: LyEve Console, signed in as an admin.
- For the API steps, the session token an admin gets at sign-in, kept in the
  shell variable `TOKEN`. The [quickstart](../getting-started/quickstart.md#3-sign-in)
  shows how to get it.
- What the template needs, from the last column above. Variables, datasources
  and content types are covered under [Set up what a template needs](#set-up-what-a-template-needs).

## Create, test and publish a template

These steps use `edge-geo-redirect`. It needs nothing, so it runs on any
install. It answers a visitor with a redirect to the page for their country.
Swap in the template you chose.

**1. Create a draft from the template.**

<div class="paths">
<div data-path="console">

1. Open **Flows** and choose **New flow**. A drawer named **New flow** opens.
2. Enter `Geo redirect` in **Name**. **Slug** fills in as `geo-redirect`.
   Keep it, and choose **Create**. The flow editor opens on an empty draft.
3. Choose **More actions**, the `...` button in the toolbar above the
   canvas, left of the flow's name. Then choose **Use a template**. A drawer lists one card for each
   template.
4. Read the cards. Each shows a template's title, its trigger and its number
   of nodes. A line starting **Needs** names the datasources and variables it
   expects, and each name links to the page that sets it up. On an instance
   whose license lacks `flow-pro`, a pro template shows the badge **Not
   included in your license**.

   ![The Use a template drawer over the flow editor: Save a template collapsed at the top, then template cards such as Orders with customers and shipments and Nightly sheet export, each with its trigger and node count, a Needs line of links, and a Use button.](images/flow-templates-gallery.png)

5. Choose **Use** on the card **Send visitors to their region**. Its trigger
   and nodes appear on the canvas, and the **Inspector** on the right shows
   the trigger's settings.
6. In **Redirect hosts** in the **Inspector**, type `example.com` and press
   Enter. The host appears as a tag under the field.
7. Choose **Save**. The badge beside the slug reads **Draft**, and the next one
   reads **Saved**.

The flow keeps the name and slug you gave it. Nothing is saved until you
choose **Save**.

</div>
<div data-path="api">

List the templates. Each line shows the template's id, its tier, and whether
this instance can save it:

```bash
curl -s http://localhost:3001/api/admin/flows/templates \
  -H "Authorization: Bearer $TOKEN" \
  | jq -r '.data[] | "\(.id)\t\(.tier)\t\(.enabled)"'
```

```text
join-three-tables-api	free	true
nightly-sheet-export	pro	true
enrich-on-create	pro	true
notify-on-failure	pro	true
cdn-purge	pro	true
cdn-purge-delivery	pro	true
bulk-import	free	true
chat-notify	pro	true
seo-sitemap	free	true
seo-robots	free	true
cost-ledger	pro	true
review-workflow	pro	true
comment-moderation	pro	true
form-submitted	pro	true
form-hubspot-contact	pro	true
form-salesforce-lead	pro	true
form-klaviyo-subscribe	pro	true
form-mailchimp-subscribe	pro	true
form-brevo-subscribe	pro	true
form-kit-subscribe	pro	true
crm-hubspot-contacts	pro	true
crm-pipedrive-deals	pro	true
crm-salesforce-contacts	pro	true
edge-geo-redirect	free	true
scheduled-import	pro	true
```

This instance has `flow-pro`. Without it, every `pro` line ends in `false`.

Each template also carries `needs`, a list of what the tenant must set up
first. Each entry reads `kind:name`. The kind is `datasource`, `variable`,
`secret` for a secret variable, or `capability`. For example,
`scheduled-import` lists `secret:import_feed_token` and `capability:flow-pro`.

Create the flow. The create body takes `name`, `slug`, `description` and
`definition`. This command takes the template's definition from the list,
adds `example.com` to the trigger's `redirect_hosts`, and posts it as a flow
named `Geo redirect`:

```bash
curl -s http://localhost:3001/api/admin/flows/templates \
  -H "Authorization: Bearer $TOKEN" \
  | jq '.data[] | select(.id == "edge-geo-redirect")
        | {name: "Geo redirect", slug: "geo-redirect", description: .description,
           definition: (.definition | .trigger.config.redirect_hosts = ["example.com"])}' \
  | curl -s -X POST http://localhost:3001/api/admin/flows \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d @- > flow.json
jq '{id, slug, status, version}' flow.json
FLOW_ID=$(jq -r '.id' flow.json)
```

```json
{
  "id": "627c2365-61e0-47f3-ba43-59a374b7dbc1",
  "slug": "geo-redirect",
  "status": "draft",
  "version": 0
}
```

The answer is `201` with the new flow, saved in `flow.json`. Its `status` is
`draft`, and `version` is `0` because nothing is published yet. The last line
keeps its `id` in `FLOW_ID` for the next steps. A slug the tenant already uses
answers `409` with `another flow in this tenant already uses this slug`, so
change `slug` to make a second copy.

</div>
</div>

**2. Test it with a sample request.**

<div class="paths">
<div data-path="console">

1. Below the canvas, open the **Test** tab. The **Trigger** box holds the
   sample request the test sends.
2. In **Trigger**, change `"headers": {}` to
   `"headers": {"cf-ipcountry": "DE"}`. This is the country header Cloudflare
   sends.
3. Choose **Run test**. The run reads **Succeeded**, and each step is listed
   beside it.
4. Choose the step **Pick a destination**. Under **Output** it shows
   `to: "https://example.com/de"`.

![The Test tab below the canvas after a run: Succeeded beside each of trigger, Pick a destination and Redirect, and the Output pane for Pick a destination showing to: "https://example.com/de".](images/flow-templates-test.png)

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"trigger": {"headers": {"cf-ipcountry": "DE"}}}' \
  | jq '{status, pick: (.steps[] | select(.node_id == "pick") | .output)}'
```

```json
{
  "status": "succeeded",
  "pick": {
    "to": "https://example.com/de"
  }
}
```

The full answer is the test run. It also carries the input, the timings and
every step with its own `status`, `input` and `output`. The step `pick` is
the node **Pick a destination**.

</div>
</div>

![A Geo redirect flow starts from a template, gets example.com as a redirect host, and a test from Germany picks the de page.](./media/flow-templates-geo-redirect.mp4)

A test is a dry run. A step that sends mail, writes or posts reports what it
would do instead of doing it. An outside `GET` request runs for real. To let
writes and calls take effect, turn on **Allow side effects** in the **Test**
tab, or send `"live": true` over the API.

**3. Publish it.**

<div class="paths">
<div data-path="console">

Choose **Publish**. The console says **Published version 1**, and the badge
beside the slug reads **Published v1**.

</div>
<div data-path="api">

```bash
curl -s -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/publish \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{status, version}'
```

```json
{
  "status": "active",
  "version": 1
}
```

The answer is `200` with the flow. `active` means published.

</div>
</div>

**4. Call it.** This template is public, so its public URL answers with no
credentials. The URL ends in the flow's id. In the console, select the trigger
on the canvas and copy **Public URL** under **Endpoints** in the **Inspector**.
The id is also the last part of the editor's address, after `/admin/flows/`.
Over the API it is `FLOW_ID`. The call is the same on both paths:

```bash
curl -i "http://localhost:3002/api/v1/flows/p/$FLOW_ID" -H "CF-IPCountry: DE"
```

```http
HTTP/1.1 302 Found
Cache-Control: private, max-age=300
Location: https://example.com/de
```

The answer also carries the instance's usual security, rate limit and quota
headers. The redirect
works because `example.com` is in the trigger's redirect hosts. A flow
redirects only to the host it was called at or to a host its trigger lists.
Without that entry the run fails, and the call answers `500` with
`{"error":"flow run failed"}`.

## Set up what a template needs

Each template opens with a note on the canvas that lists its variables and
datasources. A variable is a named value a flow reads, such as an address or
a token. A datasource is a stored connection to an outside system. Create them
before you test:

- **Variables:** in the console, open **Flows**, choose **Variables**, then
  **New variable**. Fill in **Key** and **Value**, and turn on **Secret** for
  a key or a token, so it is stored encrypted and never shown again. Choose
  **Create**. Over the API, send `PUT /api/admin/flows/variables` with `key`,
  `value` and `is_secret`.
- **Datasources** (pro templates): in the console, open **Flows**, choose
  **Datasources**, then **New datasource**. To check the connection, choose
  the plug button on its row, labeled **Test connection**. Over the API, send `POST /api/admin/flows/datasources`, then
  `POST /api/admin/flows/datasources/{id}/test`.
- **Content types:** the schema builder, the schema API, or a
  [schema preset](../reference/schema-presets.md) for `comments` and `forms`.

Only the `admin` and `super_admin` roles manage variables and datasources, and
only from a signed-in session. See
[connect outside systems](../features/flows.md#connect-outside-systems).

The same rule holds for testing and publishing a flow that reaches a
credential:

- it names a datasource
- it reads a secret variable, or a variable that does not exist yet
- it calls with `auth: variable`

For those flows, an editor, an admin token or an API key gets `403` with
`this flow uses a secret variable or a datasource, so testing or publishing it
needs an admin signed in, not a token`. Run their API steps with the session
token an admin gets from `POST /api/admin/auth/login`.

## What to know about each template

Several templates read or write a content field named `status`, such as
`join-three-tables-api`, `nightly-sheet-export`, `seo-sitemap`,
`comment-moderation` and the `cdn-purge` filter below. Such a field is yours,
and its value reaches the flow as `trigger.data.status`. The publication status
of an entry whose content type has drafts is a different value, which reaches
the flow as `trigger.data._status`.

### `join-three-tables-api`

Loads orders filtered by `?status=` (default `open`) and, when you pass one, by
`?customer_id=`, then their customers and shipments side by side, and joins
them. Its slug is `orders-with-customers`. An answer is cached for 30 seconds
per customer and status, and each signed-in user, or each client address, may
call it 120 times a minute.
[Build a custom API with flows](build-a-custom-api-with-flows.md) builds a
smaller version step by step, on an `orders` type whose field is `state`. To
run this template on those types, open the `orders` node and change both
`status:` keys in **Filters** to `state:`. Without the change, a test fails
with `unknown filter field "status"`. The query parameter stays `?status=`.

### `bulk-import`

Takes a body of at most 1 MiB and at most 500 rows. Anything but a non-empty
JSON array answers `400` with `body must be a non-empty JSON array of rows`.
The answer lists how many rows were imported and their ids.

- The rename step is the field mapping, target on the left, source column on
  the right:

  ```text
  { email: lower(trim(item['E-mail'])), name: trim(item['Name']), company: item['Company'] ?? '', plan: item['Plan'] ?? 'free' }
  ```

- Every row is a new entry. Nothing matches existing entries by email.
- Each row is validated against the content type. A row that fails stops the
  run, the step record names its index, and the rows before it stay written.
- The trigger is `auth: admin`, so call it at
  `/api/admin/flows/{id}/invoke` from a signed-in admin session.
- The new entries reach webhooks and search like any other write, but they do
  not start other flows.

### `scheduled-import`

Runs every hour on the hour, in UTC. It needs `flow-pro`, because the fetch
calls outside the instance.

- Set the variable `import_feed_url` to an address that answers `200` with a
  JSON array of at most 500 objects, and the secret variable
  `import_feed_token` to its bearer token. Any other answer fails the run with
  `the feed did not answer 200 with a JSON array of rows`.
- The rename step is the field mapping, target on the left, source column on
  the right:

  ```text
  { id: item['id'] ?? '', fields: { sku: trim(item['SKU']), name: trim(item['Name']), price: item['Price'] ?? 0 } }
  ```

- A row that carries the id of an entry updates that entry, and any other row
  creates one. Give the feed's rows their entry ids so an hourly run updates
  rather than duplicates.
- Set the upsert step's content type, `products` as shipped, to yours.
- Each row is validated against the content type. A row that fails stops the
  run, and the rows before it stay written.
- For a one-off file rather than a feed, use [bulk import](../features/bulk-import.md),
  which also reads CSV and Excel workbooks.

### `nightly-sheet-export`

Appends up to 1000 orders whose status is `paid` below the last row of the
`Orders` tab. The columns go in alphabetical order (`created_at`, `currency`,
`customer_id`, `id`, `total`), so lay out the header row to match. Each night
appends every paid order again, so filter on a date if you want only new ones.

### `enrich-on-create`

Runs after a `customers` entry is created, looks up its email domain, and
writes `company`, `industry`, `employees` and `enriched_at` back, so those
fields must exist. A customer without an email is logged and left alone.
Change the URL on the request node to your provider's. The lookup is a `GET`,
so a test run calls your provider for real.

### `notify-on-failure`

Mails the flow, the node that stopped it, the error and the run id. Set the
trigger's `schema` to one flow's slug to watch only that flow, or add a filter
such as `trigger.data.trigger_type == 'trigger.cron'`. A failure of this flow
is logged, never reported, so it cannot start itself.

### `cdn-purge`

Runs after an entry of any content type is updated, not on create or delete.
It purges two URLs: the entry's page (`/<type>/<slug or id>`) and its listing
(`/<type>`). Give the `cloudflare` datasource the `base_url`
`https://api.cloudflare.com/client/v4`. For its auth, choose bearer with an API
token that has the Zone.Cache Purge permission. A global API key pair works
too, in its headers as `X-Auth-Email` and `X-Auth-Key`. `site_url` is the scheme and host with no
trailing slash. The event carries the entry's fields and, when its content type
has drafts, its publication status as `_status`. To purge only published
entries, add the filter `trigger.data._status == 'published'`. To purge on a
`status` field of your own, filter on `trigger.data.status` instead.

### `cdn-purge-delivery`

Purges everything the CDN holds under `/api/v1/delivery/` with one prefix
purge, so each entry, each list and each populated parent is fetched again.
Give the `cloudflare` datasource the same `base_url` and auth as for
`cdn-purge`: `https://api.cloudflare.com/client/v4`, and bearer with an API
token that has the Zone.Cache Purge permission. `api_url` is the scheme and
host the CDN serves the API on, with no trailing slash. Cloudflare takes a
prefix as a host and a path, so the flow drops the scheme.

A trigger takes one content type and one event, so create this flow five
times:

- Three copies on `*` purge after an entry changes. Keep the shipped event,
  `after_update`, on the first. Set `after_create` on the second and
  `after_delete` on the third.
- Two copies on `sys_schemas` purge after a content type changes. Set
  `after_create` on one, for a saved definition, such as a changed delivery
  mark or private field. Set `after_delete` on the other, for a deleted type.

A copy on `*` never hears a content type's definition change. A copy on
`sys_schemas` hears a type only when the account that published it may read
that type or holds the `admin` or `super_admin` role. An import of many
entries sends one purge per write, and each counts against Cloudflare's purge
rate limit. The template needs engine v0.60.0 or later.

### `seo-sitemap` and `seo-robots`

Both are public `GET`s, limited to 60 calls a minute and cached for ten minutes.

- The sitemap lists up to 1000 `pages` entries whose `status` field is
  `published`, with `lastmod` from `updated_at`, and `changefreq` when a page
  has one. Slugs go into the XML as written, so keep them to letters, digits
  and hyphens.
- Leave `priority` out of the `pages` content type. The template compares it
  as a number, content nodes return it as a string, and a page with any
  `priority` value fails the run today.
- The robots file reads `robots_rules` (`user_agent`, `rule_type` of `allow`,
  `disallow` or `crawl-delay`, `path`, `sort_order`) and ends with a `Sitemap:`
  line. Line breaks are removed from values, so an entry cannot add a rule.

Both answer at `/api/v1/flows/p/{flow_id}`. Serve them at `/sitemap.xml` and
`/robots.txt` with a rewrite at your CDN or reverse proxy.

### `edge-geo-redirect`

Answers `302` to the page for the country in `cf-ipcountry`, which Cloudflare
sends, and to `https://example.com/` for every other country. Edit the country
map in the **Pick a destination** node, and change the header name for another
CDN. List each host the map names under **Redirect hosts** on the trigger, or
in `redirect_hosts` over the API.

### `review-workflow`

Runs when an editor saves a `reviews` entry with its `action` field set, moves
`stage`, clears `action`, and mails the reviewer or the author.

| Action | From | To | Mail to |
|---|---|---|---|
| `submit` | `draft` or `rejected` | `in_review` | reviewer |
| `approve` | `in_review` | `approved` | author |
| `reject` | `in_review` | `rejected` | author |
| `request_changes` | `in_review` | `draft` | author |

Any other move fails the run with `cannot <action> a review that is <stage>`.
The content type needs `title`, `body`, `author_email`, `reviewer_email`,
`stage` (`draft`, `in_review`, `approved`, `rejected`, default `draft`),
`action` and `comment`. For roles, publishing on approval and deadlines, use
[editorial review](../features/editorial-review.md).

### `comment-moderation`

Runs after a comment is created with no status or `pending`, posts it to the
`moderation` datasource's `/check`, and sets `status` to `spam` or `approved`
from `{"spam": true}` or `{"spam": false}`. An answer with no verdict leaves the
comment `pending` for a person. With an [AI](../features/ai.md) provider set up, swap the
request node for `ai.classify` with the labels `approved` and `spam`.

### `form-submitted`

Loads the submission's form, mails the submission when the form has a
`notify_email`, then posts it to the `form_webhook` datasource when the
variable `form_webhook` is `on`. The mail comes first, so a failed mail stops
the webhook too.

### Form templates for CRMs and newsletters

The six `form-` templates run after a form submission is stored, so each needs
the `forms` preset. Each reads `email` and `name`, or `first_name` and
`last_name`, from the submission. A submission marked spam, or one without a
valid email, is skipped and logged. Running one twice for the same submission
changes nothing. To read other fields, edit the node **Read the submission**.

- `form-hubspot-contact` also sends `message`. It needs a HubSpot private app
  token with the `crm.objects.contacts.write` scope in `hubspot_token`. It
  subscribes nobody to marketing email.
- `form-salesforce-lead` also sends `company` and `message`. On Lead, add a
  custom Text field `Form_Submission_Id__c`, marked External ID and Unique.
  Salesforce requires a last name and a company. A one-word name becomes the
  last name, the email stands in when there is no name, and `[not provided]`
  stands in for an empty company. An access token expires with its session.
  For a flow that runs unattended, use an `http` datasource with OAuth2 client
  credentials in its place.

The four newsletter templates send a person only when they ticked the opt-in
field. The variable `newsletter_opt_in_field` names that field, and it is
`newsletter` when unset. The values `true`, `on`, `yes` and `1` count as
consent. Each one asks the person to confirm by email before they are
subscribed:

- `form-klaviyo-subscribe` needs a private API key with the `lists:read`,
  `profiles:write`, `lists:write` and `subscriptions:write` scopes. The list
  must use double opt-in, or the run fails.
- `form-mailchimp-subscribe` adds the person as pending. Set
  `mailchimp_server_prefix` to the part of the key after the dash, such as
  `us21`. A prefix of another shape fails the run before any call.
- `form-brevo-subscribe` needs `brevo_doi_template_id`, the id of a Brevo
  template of the double opt-in type, and `brevo_redirect_url`, the page a
  person lands on after confirming. A person already on the list, blocked or
  unsubscribed is not mailed.
- `form-kit-subscribe` needs `kit_form_id`, a Kit form with its double opt-in
  email turned on. Kit activates the person when they confirm.

### CRM templates

Each runs after an entry is created. HubSpot matches contacts by email, so you
can copy that flow and set its event to `after_update` to keep edits in step.
Pipedrive and Salesforce create a new record on every run, so leave them on
create. HubSpot and Salesforce skip a customer without an email, and Salesforce
sends the email as the last name when a customer has no `last_name`.

### `chat-notify`

Posts the content type and event as the title, the entry's id and its
`status` field as fields, and the entry as JSON text, in each service's own
format. To post the publication status of a content type with drafts instead,
change the `status` field of the notify step to `{{ trigger.data._status }}`. Set
`chat_provider` and the `chat` datasource's `base_url`:

| Provider | `base_url` |
|---|---|
| `slack` | The incoming webhook URL |
| `discord` | The webhook URL |
| `telegram` | `https://api.telegram.org/bot<token>`, plus a `chat_id` on the datasource or the node |

Record values are written literally, so they cannot add formatting or mention a
group. To post to two services, copy the flow and set `channel` and
`datasource` on the copy's node. Set the trigger's `schema` to `*` to post every
content type.

### `cost-ledger`

Runs at 00:30 UTC. It reads the month's API request counts per key and
yesterday's AI calls from the `replica` datasource, and writes one `cost_entry`
per line. Point `replica` at a read replica or a nightly copy, because a
datasource on the instance's own database host is refused. The statements are
written for Postgres. Their `$1`, `$2` placeholders work on every database, but
the rest of the SQL may need small changes on MySQL or SQL Server. Each night
adds a new month-to-date API line, so sum only the latest one.

<details>
<summary>The cost_entry content type</summary>

| Field | `field_type` | Holds |
|---|---|---|
| `resource_type` | `text` | `api` or `ai` |
| `period_start` | `date` | First day of the period |
| `period_end` | `date` | The day the line was written |
| `amount` | `number` | The charge in `currency` |
| `currency` | `text` | `USD` |
| `unit_count` | `number` | Requests or tokens |
| `unit_label` | `text` | `requests` or `tokens` |
| `metadata` | `json` | The key and byte counts, or the model and call count |

</details>

## Save your own template

A flow you want to reuse becomes a template of the tenant. It appears in the
template list beside the built-in ones.

<div class="paths">
<div data-path="console">

1. Open the flow, choose **More actions**, then **Use a template**.
2. Expand **Save a template** at the top of the drawer.
3. Choose **Save this flow as a template**. The console says **Template
   saved**, and a card with the badge **Saved** joins the list.

**Save a template** can also read a definition from a **URL**, a file or
pasted text. A URL must be an http or https address. Private and loopback
addresses are refused.

</div>
<div data-path="api">

Post the definition as `document`. This command takes it from the flow's own
export:

```bash
curl -s "http://localhost:3001/api/admin/flows/$FLOW_ID/export?format=json" \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{document: .}' \
  | curl -s -X POST http://localhost:3001/api/admin/flows/templates \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d @- \
  | jq '{id, source, tier, enabled}'
```

```json
{
  "id": "geo-redirect",
  "source": "saved",
  "tier": "free",
  "enabled": true
}
```

The answer is `201` with the template. Its `id` is the flow's slug. The full
answer also carries `name`, `description`, `definition` and `needs`. Send
`url` in place of `document` to fetch the definition from an address. An
address that does not answer with a flow definition answers `502`.

</div>
</div>

`document` is the definition as an object, or as YAML or JSON text, up to
1 MiB. The definition's slug names the template, and saving the same slug
again replaces it. A slug a built-in template uses answers `409` with
`a built-in template already uses that slug`. A tenant keeps at most 100
saved templates and 4 MiB of them in total. Saved templates appear in the list
with `"source": "saved"`, and `DELETE /api/admin/flows/templates/{id}`
removes one.

## Next

- [Build a custom API with flows](build-a-custom-api-with-flows.md): the join
  endpoint by hand, with caching and an API key.
- [Keep the content model and flows in git](schema-and-flows-as-code.md):
  export a flow made from a template and promote it.
- [Flow definition format](../reference/flow-definition.md): every node, its
  settings and its ports.
