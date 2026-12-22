---
title: LyEve Builder
description: "Learn what LyEve Builder does, where your sites and pages are kept, and how many sites and pages are free."
sidebar:
  order: 1
---

> **Included free** on every install, up to 2 sites and 20 pages per tenant. More sites and pages need a license with the `builder-pro` feature. See [pricing](https://lyeve.com/pricing/).

LyEve Builder is where you design and publish your site's pages. The content stays in your own
LyEve engine.

The builder runs in your browser and keeps nothing of its own. Everything you make in it is
saved in your engine, in your tenant. A tenant is one organization's own space in the engine,
apart from every other tenant's. Each site, page, shared section and theme is saved as an entry
of a content type the builder owns. Your site reads its published pages through the engine's
Content API, the same way it reads the rest of your content.

## Get started

1. Turn the builder on for your tenant. It is off until an admin turns it on.
   [Turn the builder on](connect.md#turn-the-builder-on) shows where.
2. In the builder, enter your engine's address and connect. The builder shows a code and a key
   fingerprint.
3. In LyEve Console, approve that code. [Connect and approve](connect.md#connect-and-approve)
   walks through both sides.
4. Create a site and add its pages, as [Create sites and pages](sites-and-pages.md) describes.
5. Publish the pages, so visitors see them. [Publish a builder site](publishing.md) covers it.

## How the builder reaches your engine

The builder holds no password and no API key. When you connect it, it makes a key in your
browser and asks your engine to accept it. An editor, an admin or a super admin of your tenant
approves that key in LyEve Console, under **Settings** > **Builder connections**. From then on,
the builder signs every call with that key.

The engine checks each signature. Each call acts as an editor of your tenant, on the builder's
own content only. A connection stops working when the person who approved it no longer holds
the editor role or a role above it, or when their account is disabled or expires.

[Connect the builder](connect.md) covers turning the builder on, approving a builder connection
and ending one.

## What you make

- **Sites**: one per website. A site starts empty or from a preset. A preset is a sample site
  with its pages, shared sections and a theme. Where its pages list entries, it also adds
  [sample entries](sites-and-pages.md#sample-entries).
- **Pages**: each at its own path in its site. A page keeps a draft apart from what is live, so
  saving never changes what visitors see.
- **Sections**: parts you place on many pages, such as a header or a footer.
- **The theme**: the colors, fonts and spacing the site draws with. Each site has one.

[Create sites and pages](sites-and-pages.md) covers each of them.
[Publish a builder site](publishing.md) covers making a change live and rebuilding a static
site.

A page can also show content from your engine and send posts to it:

- [Show content entries](content.md) lists a content type's entries on a page and gives each
  entry a page of its own.
- [Add a form to a builder page](forms.md) puts a form on a page. Each post is saved in a
  content type or starts a flow.

[Build with the assistant](assistant.md) covers the assistant, which proposes sites, pages,
sections, blocks and theme changes as drafts. It also shows how an outside agent builds a site
the same way.

[Add a block of your own](own-blocks.md) covers a block your site's developer draws and
registers, which the builder then offers beside the kit's blocks.

## What is free

Every tenant may keep, at no charge:

| Ceiling | Free |
|---|---|
| Sites in the tenant | 2 |
| Pages in one site | 10 |
| Pages in the tenant, across its sites | 20 |

A site or page counts from the moment it is created until it is deleted through the API. Drafts, archived pages
and translations count too. Sections and the theme do not count. An outside agent that builds
with its own sign-in or API key stops one short of each ceiling, so the last free site and page
stay a person's.

A create past a ceiling is refused with `402`. The response names the ceiling in `cap`, the
ceiling's size in `limit` and how many the tenant or site already holds in `current`. For a
tenant that already holds 2 sites:

```json
{"cap": "builder.sites", "current": 2, "error": "cap_exceeded", "limit": 2, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-builder-pro&utm_campaign=builder.sites&utm_medium=product&utm_source=admin"}
```

| `cap` | Means |
|---|---|
| `builder.sites` | The tenant holds 2 sites |
| `builder.site-pages` | The site holds 10 pages |
| `builder.pages` | The tenant holds 20 pages |

`upgrade_url` opens the pricing page on `builder-pro`, and the `X-Upgrade-URL` response header
repeats it. A license with the `builder-pro` feature lifts all three ceilings. Without it, every
site and page you already hold can still be edited and published, and deleted through the API.

## Related

- [LyEve Console](../console/index.md): where the people who approve the builder sign in.
- [Publish](publishing.md#rebuild-a-static-site): the builder calls the deploy hook saved in
  **Site settings** after a publish, or a [webhook](../features/webhooks.md) can call it.
