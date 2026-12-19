---
title: Publish a builder site
description: "Publish pages, sections, the theme and the stylesheet from LyEve Builder at once, and see why a publish is refused. Rebuild a static site with its host's deploy hook."
sidebar:
  order: 4
---

A publish in LyEve Builder copies drafts into their live entries, so the Content API serves
them. One action can publish pages, shared sections, the theme and the site's stylesheet
together, at most 50 of them. An unpublish takes them back to draft, and the Content API stops
serving them.

## Publish your changes

1. Open your site in the builder and choose **Changes**. The list shows every page, section,
   theme and stylesheet change that is not live yet. **Show changes** on a row compares it with
   the live version.
2. Choose **Publish all**. The builder shows how many changes went live, such as
   "3 changes published. The site rebuilds now."

To publish one page or one section, open it in its editor and choose **Publish**. Publishing
the theme also publishes the stylesheet.

**Publish all** sends more than 50 changes as several actions of 50. It sends the theme, the
stylesheet and the sections first, so a page never goes live before a section it places.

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

### Save the deploy hook in the builder

1. In your host's settings, create a deploy hook for the site and copy its address.
2. In the builder, open the site and choose **Site settings**.
3. Under **Deploy**, paste the address into **Deploy hook** and choose **Save hook**. The builder
   shows **Deploy hook saved.** and then "A deploy hook is set for" your host's name. The full
   address is never shown again.
4. Choose **Test hook**. The builder shows how your host answered, such as **Your host accepted
   the deploy hook.** When the host is slow to answer, reload the page later to see the result.
   You can test once every 10 seconds.

Your role must be allowed to change the site to save, test or delete the hook.

From then on, each publish or unpublish that changed something calls the hook once. So does a
save in **Site settings** that changes **Search**, **Privacy** or **Icon and sharing**, so those
changes reach a static site without a publish. A draft save calls nothing.

The address starts with `https://`. Plain `http://` works only for `localhost` or a private IP
address. An address on `localhost` or a private network is refused unless the engine's
administrator lists it in `BUILDER_ALLOWED_PRIVATE_NETWORKS`, a comma-separated list of
networks or addresses read when the engine starts.

When no connection to your host can be made, the engine tries twice more, a second apart. Once
a connection is made, the call is never repeated, even when the host answers with an error or
takes over 10 seconds. That way one publish never starts two builds. **Deploy hook** in
**Site settings** shows the last call, and **Delete hook** removes the hook.

### Call the deploy hook from a webhook

A webhook gives you the engine's delivery history, retries and signing. Each publish or
unpublish that changed something creates one entry of the `lyeve_builder_publishes` content
type, and a [webhook](../features/webhooks.md) on that content type calls the deploy hook. A
draft save and a settings save create no entry, so they start no build this way.

LyEve Console's **New webhook** form does not list the builder's content types, so a super admin
creates this webhook with the API:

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
site, **Site settings** also shows it under **Deploy** as **Field filter**.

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

A failed call is retried, and the console's **Webhooks** screen shows each delivery.

### When no build starts

With no deploy hook and no webhook, a publish still succeeds. A site that renders each request
shows the change at once, and a static site keeps its last build.

A page published another way, such as from the console, by a schedule or by a review approval,
starts no build. After one of those, publish once from the builder, or rebuild the site from
its host.

## See past publishes

1. Open your site in the builder and choose **History**.
2. Read the list, newest first, 50 to a page. Each row shows **When**, **Who**, the **Action**
   (**Publish** or **Unpublish**), **What changed**, and a **Status** of **Complete** or
   **Partly applied**.

## Related

- [Sites and pages](sites-and-pages.md): drafts, versions and the page format.
- [Webhooks](../features/webhooks.md): retries, delivery history and signing.
