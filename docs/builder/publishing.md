---
title: Publish a builder site
description: "Publish pages, sections, the theme and the stylesheet from LyEve Builder, see when the live site shows them, and rebuild a static site."
sidebar:
  order: 4
covers:
  console: ["/admin"]
  api: ["POST /api/admin/webhooks"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

A publish in LyEve Builder copies drafts into their live entries, so the Content API serves
them. One action can publish pages, shared sections, the theme and the site's stylesheet
together, at most 50 of them. An unpublish takes them back to draft, and the Content API stops
serving them.

Publishing happens in the builder app only. LyEve Console has no screen that publishes a
builder page.

## Publish your changes

1. Open your site in the builder and choose **Changes**. The list shows every page, section,
   theme and stylesheet change that is not live yet. Each row has a **Name**, a **Type** and a
   **Status**. **Draft** means the item was never published. **Changed since publish** means
   the live version is older than the draft.
2. To see what a row changes, choose **Show changes**. A panel compares the draft with the
   version the site serves, field by field. **Open editor** opens the item, and **Close** goes
   back to the list.
3. Choose **Publish all**.

![Changes right after Publish all, with the notice that 3 changes were published](images/builder-publishing-changes.png)

The builder shows how many changes went live, such as "3 changes published. The site rebuilds
now." The notice clears itself after a few seconds. The list then reads **No changes to
publish**. A line under the notice stays, and says whether your live site shows the publish yet.
[See when your site shows it](#see-when-your-site-shows-it) explains that line.

To publish one page or one section, open it in its editor and choose **Publish**. Publishing
the theme also publishes the stylesheet.

**Publish all** sends more than 50 changes as several actions of 50. It sends the theme, the
stylesheet and the sections first, so a page never goes live before a section it places.

**Publish all** shows only when your role may change the site. When the engine gives no answer
after several tries, the builder says so and offers **Publish again**. It sends the same action
again, so nothing is published twice. When someone changed the site after you opened it, the
builder says "Someone changed this site after you opened it. Publish again." Choose **Publish
all** once more.

### Publish with placeholders left

A page made from the **Privacy policy** or **Cookie policy** template starts with placeholders
in square brackets. **Publish all** reads each draft page first. When a page still holds a
placeholder, it asks before it publishes:

- The dialog is titled **Publish with placeholders left?** and names the pages, such as
  "Privacy still has placeholders that visitors will see as written."
- **Cancel** publishes nothing, so you can fill the placeholders in first.
- **Publish anyway** publishes every change, placeholders included.

When no page holds a placeholder but a page cannot be read for the check, the dialog asks
**Publish without checking every page?** instead.

### See when your site shows it

After a publish that took something live, the builder checks your live site. It reads the build
marker at `/__lyeve/build.json` under the site's **Production address**. The marker names the
last publish the site's pages were built from. A site made from the builder's starter serves
it, and so does a site downloaded from **History**.

The builder checks every 10 seconds, for up to 15 minutes. The line under the notice reads:

| The line says | What it means |
|---|---|
| "Published. Add a Production address in Site settings to see when your site shows it." | The site has no **Production address**, so the builder cannot check |
| "Checking whether your site shows this publish." | The first check is running |
| "Published at 21:58. Your site still shows the version from Dec 21, 21:54." | The site still serves an older build |
| "Your site shows this publish. It was built at 21:59." | The live site shows your change |
| "Your site shows this publish. A cached page can take a minute to change." | The site draws each page on request, and shows your change |
| "Your site still shows an older version. Check Deploy in Site settings and your host's build log." | 15 minutes passed with no new build |
| "Published at 21:58. Could not check whether your site shows it. Open your Production address to see." | The site serves no build marker, or its address is plain `http://` on another computer |

When the site has a [deploy hook](#save-the-deploy-hook-in-the-builder), the builder also reads
its last call. A call your host refused ends the check with a warning, such as "Published at 21:58.
Your host refused the deploy hook with status 404. Check the deploy hook in Site settings, then
publish again."

The close button on the line stops the check. Leaving the site stops it too.

To set the address, open **Site settings**, fill in **Production address** under **Site**, and
choose **Save**.

## What a publish checks first

The engine checks the whole action before it writes anything. The first problem refuses the
action, and nothing is published. The builder shows a sentence for each code:

| Code | Why |
|---|---|
| `permission_denied` (`403`) | Your role may not change one of the kinds the action names |
| `entry_not_found` (`404`) | An item is not a page, section or theme of this site, or the site has no stylesheet uploaded |
| `page_invalid` (`422`) | A draft breaks the page format. The answer names each field |
| `theme_invalid` (`422`) | A class name in the theme's site classes cannot be stored |
| `registry_missing` (`422`) | Your site's production build has not reported its blocks yet |
| `format_not_rendered` (`422`) | Your production site does not read this page's format |
| `block_version_unknown` (`422`) | A block, or a block version, is newer than your production site renders |
| `props_invalid` (`422`) | A block holds a setting your production site cannot draw. The answer names each one |
| `image_alt_missing` (`422`) | An image has no description and is not marked decorative |
| `section_unpublished` (`422`) | A placed section is deleted, belongs to another site, or is not published and not in this action |
| `sheet_refused` (`422`) | The stylesheet draft no longer passes its checks, such as when a file it names was unpublished or deleted |
| `site_utilities_exceeded` (`422`) | The site would use more than 5,000 different class names |
| `store_unavailable` (`503`) | A read failed before anything was written. Try again after the `Retry-After` time |

A form that cannot post refuses the publish too.
[What publish refuses](forms.md#what-publish-refuses) lists those codes.

The block checks compare the page with what your site's production build reported it renders.
A site rolled back to an older build refuses pages that hold newer blocks until it is deployed
again. A lower block version publishes, because the site upgrades it when it reads the page.

Each item then answers one of three outcomes:

- `applied`: it went live.
- `unchanged`: its live entry already matched.
- `failed`: with a code and a reason. `entry_not_found` means it was deleted first.
  `revision_moved` means it changed, or another page holds its path. `store_unavailable` means
  the write failed, and every item after it fails the same way.

An action with a failed item answers `complete: false`. The builder gives each action an id. An
action sent again after a timeout returns the first answer and starts no second build.

## Rebuild a static site

A static site shows a change only after its host builds it again. The host does that when its
deploy hook is called. A deploy hook is an address your host gives you, often called a build
hook or a deploy hook in its settings.

The builder can call that address itself, or a webhook in your engine can call it. Set up one of
the two, not both, or each publish starts two builds.

A site you upload as a zip from **History** has no build to start. Download it again after
each publish, as [See past publishes](#see-past-publishes) says.

### Save the deploy hook in the builder

1. In your host's settings, create a deploy hook for the site and copy its address.
2. In the builder, open the site and choose **Site settings**.
3. Under **Deploy**, paste the address into **Deploy hook** and choose **Save hook**. The builder
   shows **Deploy hook saved.** The hint under the field then reads "A deploy hook is set for"
   your host's name. The full address is never shown again.
4. Choose **Test hook**. The builder shows how your host answered, such as **Your host accepted
   the deploy hook.** When the host is slow to answer, reload the page later to see the result.
   You can test once every 10 seconds. A second test sooner shows "You tested this deploy hook
   a moment ago. Try again in a few seconds."

![The Deploy card with a deploy hook saved for example.com, its last call, and the webhook values with a field filter](images/builder-publishing-deploy.png)

The card above holds a placeholder address on example.com. That host refuses the call, so the
last call reads "Your host refused the deploy hook with status 405." A real build hook answers
with a status in the 200s. A redirect counts as a refusal.

The line under the field always shows the last call: how your host answered and **Last call
at** its time. To use a new address, paste it and choose **Save hook** again. **Delete hook**
asks **Delete the deploy hook?** and then removes it, so publishing no longer calls your host.

Your role must be allowed to change the site to save, test or delete the hook.

From then on, each publish or unpublish that changed something calls the hook once. So does a
save in **Site settings** that changes **Search**, **Privacy** or **Icon and sharing**, so those
changes reach a static site without a publish. A draft save calls nothing.

**Save hook** refuses an address it cannot use:

| The builder says | Why |
|---|---|
| "Enter the deploy hook address from your host." | The field is empty |
| "Enter an address that starts with https://." | The address is not a full web address, or uses plain `http://` for a host other than `localhost` or a private IP address |
| "Could not reach this address. Check it, or ask an administrator to allow its network." | The name does not resolve, or it points at `localhost` or a private network |
| "You cannot save a deploy hook until an administrator sets an encryption key on the engine." | The engine stores the address encrypted and has no encryption key |

An address on `localhost` or a private network is refused unless the engine's administrator
lists it in `BUILDER_ALLOWED_PRIVATE_NETWORKS`. That setting is a comma-separated list of
networks or addresses, read when the engine starts.

When no connection to your host can be made, the engine tries twice more, a second apart. Once
a connection is made, the call is never repeated, even when the host answers with an error or
takes over 10 seconds. That way one publish never starts two builds.

### Call the deploy hook from a webhook

A webhook gives you the engine's delivery history, retries and signing. Each publish or
unpublish that changed something creates one entry of the `lyeve_builder_publishes` content
type, and a [webhook](../features/webhooks.md) on that content type calls the deploy hook. A
draft save and a settings save create no entry, so they start no build this way.

The **Deploy** card lists the values this webhook needs: **Content type**, **Event** and, in a
tenant with more than one site, **Field filter**. Its **Open Webhooks in LyEve Console** button
opens the console's **Webhooks** screen. That screen's **New webhook** form does not list the
builder's content types, though. Its **Content types** list holds only your own types. So a
super admin creates this webhook with the API:

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Rebuild the marketing site",
        "url": "<the deploy hook URL your host gives you>",
        "events": ["after_create"],
        "schemas": ["lyeve_builder_publishes"],
        "field_filters": {"site_id": "<the site id>"}
      }'
```

| Field | Value | Why |
|---|---|---|
| `url` | Your host's deploy hook | The host builds the site when it is called. An address that does not resolve is refused with `400` and `invalid input` |
| `events` | `["after_create"]` | One call for each publish or unpublish |
| `schemas` | `["lyeve_builder_publishes"]` | No other content type calls the hook |
| `field_filters` | `{"site_id": "<the site id>"}` | Only this site's actions call it, in a tenant with more than one site |

The site id is the part of the builder's address after `/sites/`. In a tenant with more than one
site, the **Deploy** card also shows it as **Field filter**, in the form `site_id = <the site id>`.

The engine answers `201` with the webhook it created:

```json
{
  "id": "714e4b89-3107-4a7a-938c-1df23fc51150",
  "name": "Rebuild the marketing site",
  "url": "https://example.com/build_hooks/abc123",
  "tenant_id": "default",
  "events": ["after_create"],
  "schemas": ["lyeve_builder_publishes"],
  "enabled": true,
  "field_filters": {"site_id": "0f8e2c41-6a7b-4c3d-9e2f-5b1a8d7c6e90"},
  "created_at": "2026-12-19T08:04:08.005525Z",
  "updated_at": "2026-12-19T08:04:08.005525Z"
}
```

A field filter needs a license with the `webhook-pro` feature. Without one, the create is refused
with `402`. Leave `field_filters` out, and every publish of any site in the tenant calls every
such webhook. A tenant with one site loses nothing.

To see that it worked, publish a change in the builder. Then open **Webhooks** in the console.
The webhook is listed with the content type `lyeve_builder_publishes`, and its delivery history
shows one `after_create` delivery for the publish. A failed call is retried.

### When no build starts

With no deploy hook and no webhook, a publish still succeeds. A site that renders each request
shows the change at once, and a static site keeps its last build.

## See past publishes

1. Open your site in the builder and choose **History**.
2. Read the list, newest first, 50 to a page. Each row shows **When**, **Who**, the **Action**
   (**Publish** or **Unpublish**), **What changed**, and a **Status** of **Complete** or
   **Partly applied**. **What changed** names up to three pages, then counts the rest. A page
   deleted since then counts as "1 page".

### Download the site

**Download site** on **History** saves the live site as a zip of static files. Your browser
draws every published page and saves the zip, named for the site and the publish it holds.
Nothing leaves your browser but the reads from your engine. Upload the files to the root of a
static host, such as Cloudflare Pages or Netlify.

The zip holds a folder with an `index.html` for each page, a `404.html`, the stylesheets,
`robots.txt`, `sitemap.xml`, `llms.txt` and the build marker. Download it again after each
publish, because the zip holds the site as it was at that publish.

When the download is done, the builder shows "Site downloaded. Upload its files to the root of
your static host." It adds a warning when the pages load images from an address visitors cannot
reach, such as `http://localhost:5690`. Connect the builder to the engine's public address, then
download again. The other answers:

- "Publish the site before you download it." The site has never been published.
- "The site was published again during the download. Download it again."
- "Could not download the site in five minutes. Try again."

[Put a builder site online](put-a-site-online.md) walks the hosting steps and the
**Production address**.

## Related

- [Sites and pages](sites-and-pages.md): drafts, versions and the page format.
- [Put a builder site online](put-a-site-online.md): deploy the starter or upload a downloaded site.
- [Webhooks](../features/webhooks.md): retries, delivery history and signing.
