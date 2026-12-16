---
title: Builder
description: "Design and publish your site's pages in the builder, with every site kept in your own engine. See what the free tier holds."
sidebar:
  order: 3
---

> **Included free** on every install.

The builder is an app at [builder.lyeve.com](https://builder.lyeve.com) where you design your
site's pages, shared sections and theme, then publish them. It runs in your browser and keeps
nothing of its own. Every site and page is stored in your engine, in your tenant, and your site
reads the published pages through the Content API. The builder reaches your engine through a
builder connection that a person in your tenant approves, and it can do only what that person
may do.

:::caution[Beta]
The builder is in beta, and so is `builder-pro`, the capability that lifts the free tier's
ceiling.
:::

:::tip[Best for]
- **A site made of blocks.** Lay out pages from headings, text, images, card grids, galleries
  and forms, and keep a draft apart from what is live.
- **Starting from a sample.** Begin a site from a preset for a blog, a shop, a portfolio, a
  business, an event, a restaurant or homes, each with its pages, shared sections and a theme,
  and sample entries where its pages list them.
- **Pages that show your content.** List a content type's entries on a page, give each entry a
  page of its own, and take form posts into a content type or a flow.
- **One place for content and pages.** The pages live beside the rest of your content, under
  the same tenant, roles and backups.
:::

:::note[Use something else when]
- Your site is an app with its own templates and you only need its data. Read entries through
  the Content API, or serve them to anyone with
  [public content delivery](content-delivery.md).
:::

## Try it

You need an engine your browser can reach, and an account in it that is an editor, an admin or
a super admin.

**1. Turn the builder on.** The builder is off in every tenant until an administrator turns it
on. In LyEve Console, open **Settings > Builder connections**, choose the **Builder settings**
tab and turn on **Enabled**. The first time the builder is turned on in an engine, a super admin
has to do it, because that turn-on also writes the permission rules that let a builder
connection work on the builder's own content types. A turn-on by an admin before then saves the
switch and says that a super admin has to turn the builder on once.

**2. Connect the builder.** Open [builder.lyeve.com](https://builder.lyeve.com), enter your
engine's address under **Engine address** and choose **Connect**. The builder shows a code, such
as `ABCD-EF23`, and the fingerprint of the key it made in your browser. The code expires after
10 minutes.

**3. Approve the connection.** In LyEve Console, open **Settings > Builder connections**, choose
**Approve connection**, enter the code and choose **Find request**. Check that **Key** matches the
fingerprint the builder shows, then confirm with your authenticator code, or with your password
when your account has no authenticator app, and choose **Approve**.

**4. Make a site.** Back in the builder, create a site, empty or from a preset, and add a page.
Saving keeps a draft, which visitors never see. Publishing makes a page live once your site's
production build has reported the blocks it renders, as [Publish](../builder/publishing.md)
describes.

[Connect the builder](../builder/connect.md) covers every setting on the **Builder settings**
tab, the same steps with the API, and how to end a connection.

## Free and builder-pro

Every tenant keeps, at no charge:

| Ceiling | Free | Name in a refusal |
|---|---|---|
| Sites in the tenant | 2 | `builder.sites` |
| Pages in one site | 10 | `builder.site-pages` |
| Pages in the tenant, across its sites | 20 | `builder.pages` |

A site or a page counts from the moment it is created until it is deleted, drafts and archived
pages included. Shared sections and the theme do not count, and a preset's pages count like
pages you add by hand. A create past a ceiling is refused with `402` and names the ceiling it met
first:

```json
{
  "error": "cap_exceeded",
  "cap": "builder.sites",
  "limit": 2,
  "current": 2,
  "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-builder-pro&utm_campaign=builder.sites&utm_medium=product&utm_source=admin"
}
```

The `X-Upgrade-URL` header carries the same link as `upgrade_url`.

A license with the `builder-pro` feature lifts all three ceilings. It adds nothing else: the
editor, publishing, presets and every site you already have stay free. The engine reads the
license on every create, so a new key lifts the ceilings on the next one, with no restart. When
`builder-pro` lapses, every site and page you hold keeps its edit, publish, archive and delete,
and only the next create past a ceiling is refused. `builder-pro` is sold with the Pro, Growth
and Enterprise plans. See [pricing](https://lyeve.com/pricing/).

## Who may do what

| Role | What they can do |
|---|---|
| Viewer | Nothing on **Builder connections**, so a viewer cannot approve a connection |
| Editor | Approves connections, and lists and ends the ones they approved |
| Admin, super admin | Also turns the builder on, sets the **Builder settings** tab, lists and ends every connection of the tenant, and ends them all with **Revoke all** |

A connection lasts 30, 90 or 180 days, never longer than the tenant allows and never past the
expiry of the approver's own account. Turning **Enabled** off refuses the next call from every
connected browser.

## Style a block with class names

A block and a site class can hold Tailwind class names, such as `p-md`, `bg-brand`, `grid` or
`rounded-site`, beside the settings the **Style** tab already offers. Class names are free on
every install. Your site compiles them into one stylesheet that visitors load from your site's
own address, and the canvas draws each name as you pick it.

**Class names** shows on a block's **Style** tab once your live site and its preview both run a
starter that draws class names, and the preview's build has reported the names it can draw. The list holds Tailwind's own scales and your site's
theme: its colors and no others, its spacing steps `xs` to `xl` (`p-md`, `gap-lg`),
`rounded-site`, `font-heading` and `font-body`. Type a name, or what it sets, such as
"padding", to find it. Your site's own steps and colors come first, and each chosen name shows
what it does in words.

To make a name apply only on wider screens or in one state, choose them before the name:

| Control | Choices | Stored as |
|---|---|---|
| **Screen width** | **All screens**, **Tablet and wider**, **Desktop** | nothing, `md:`, `lg:` |
| **State** | **Always**, **Hover**, **Keyboard focus**, **Focus inside**, **Pressed**, **Dark palette** | nothing, `hover:`, `focus-visible:`, `focus-within:`, `active:`, `dark:` |

**Tablet and wider** and **Desktop** start at the tablet and desktop widths your theme sets. So
picking **Tablet and wider**, then **Hover**, then `bg-brand` stores `md:hover:bg-brand`.

**Dark palette** shows once your theme has dark colors. A name under it draws where your site's
dark palette does: for visitors whose device is set to dark mode. To see those names on the
canvas, choose **Dark** beside the width in the page editor's toolbar. The **Palette** switch on
the Theme screen moves the preview the same way, and both start from your own device's setting.

A site class takes class names too: on the **Theme** screen, under **Site classes**, choose the
class and pick its names the same way. A block that uses a site class gets the class's names
first and its own after, so where both set one thing, such as padding, the block's own name
wins.

A block or a site class holds at most 64 class names, and a page at most 5,000 different ones.
A color you add to the theme is offered as a class name right away, and the canvas draws it
before your site builds again. Visitors see it once the theme and the page are published.

**What the marks mean.** A name shown with a warning is one your site cannot draw, such as a name
saved before your site's list changed: remove it, or choose one from the list. A block whose
text and background colors read under 4.5 to 1 against each other, in light or dark, is marked
with the ratio, so you can choose colors that every visitor can read. A name that makes a color
or the block partly transparent, such as `bg-brand/50`, is marked because its contrast cannot
be checked. The contrast marks are advice, and the block still saves with them.

**When a save is refused.** The engine checks every name when you save, and the builder shows
which name it refused and why.

| Refusal | Why | What to do |
|---|---|---|
| `style_not_utility` | A name is not one your site can use: it has brackets or parentheses, a variant your site does not take, more than three variants, two screen widths, an animation, or it is missing from your site's list | Remove the marked name, or choose one from the list |
| `utilities_exceeded` | A block or a site class holds more than 64 names | Remove some names |
| `page_utilities_exceeded`, `theme_utilities_exceeded` | A page, or the theme's site classes together, use more than 5,000 different names | Use fewer different names |
| `site_utilities_exceeded` | A publish would give your site more than 5,000 different names | Remove some, then publish again |
| `class_list_unreadable` | The engine cannot read the list your site reported | Run your site's build again, then save |

## Class names in your site's code

A site made from the Astro starter compiles one class file from the class names its published
pages, sections and site classes hold, plus every name written whole in its own `src/` folder.
A name built from parts, such as `` `gap-${size}` ``, draws only when the whole name is also
written somewhere. Stylesheets are not read for names.

**Give a block a person's names on its own root.** `takesClasses` in `src/blocks/index.ts`
lists the block types that receive a person's names as `lyeve.class`. A listed component writes
them on its root, after its own classes. When the root carries Tailwind names of its own, merge
both with `cn()`, your own first:

```astro
---
import type { LyeveBlock } from "@lyeve-labs/builder-astro";
import { cn } from "@lyeve-labs/builder-core";

interface Props {
  text: string;
  lyeve: LyeveBlock;
}

const { text, lyeve } = Astro.props;
---

<p class={cn("text-lg font-heading text-brand", lyeve.class)}>{text}</p>
```

A later name wins where both set one thing, so a person's `text-xl` replaces `text-lg` here, and
`text-accent` replaces `text-brand`. A root styled only from your stylesheet can
take the names as they are: `class:list={["band", lyeve.class]}`. A block type the list leaves
out gets no `lyeve.class`, and the page draws the names on the element it wraps the block in.

**Where your own styles go.** `src/styles/site.css` states the cascade layers, first to last:
`lyeve.reduce`, `lyeve.defaults`, `lyeve.layout`, `lyeve.tokens`, `lyeve.motion`, `lyeve.site`
and `lyeve.classes`, the class file. Put your block styles in `lyeve.site`, so a class name a
person picks beats them on the same element. A stylesheet uploaded in the builder sits in no
layer and wins over all of them. `lyeve.reduce` stops animation, transitions and smooth
scrolling for visitors who ask for reduced motion.

**What a name may be.** Lowercase letters, digits and dashes, with an optional `.5` step
(`p-2.5`), an optional `/` modifier (`w-1/2`, `bg-brand/50`), an optional leading `-` and up
to three variants, at most one of them a screen width. The widths are `sm`, `md`, `lg`, `xl`
and `2xl`, and the states and conditions `hover`, `focus-visible`, `focus-within`, `active`,
`dark`, `motion-safe`, `first`, `last`, `odd`, `even`, `group-hover`, `rtl`, `ltr` and `print`.
`dark` draws only when your theme has dark colors, under the same setting as the dark palette. A
bracket, a parenthesis, a quote, `!`, `@`, `animate-*`, `scroll-smooth`, `field-sizing-*`, and
a variant that reads a form field, an attribute or another element are refused. Your site
leaves a refused name out when it compiles, compiles nothing past 5,000 different names, and
serves no class file when the compiled CSS holds an address or anything else it does not
expect, so the pages draw without their class names. A visitor's page runs no script and
takes no inline style, so draw with class names and stylesheets.

**Check your names.** The starter ships `AGENTS.md`, which tells a coding agent the same rules,
and these commands:

| Command | What it does |
|---|---|
| `pnpm check:classes` | Prints every class name in `src/blocks/` that draws nothing under your theme, and with the engine settings, every one in a stored page or section, each with the nearest names that draw. Exits 1 when it prints anything |
| `pnpm classes:json` | Writes `classes.json`, every name your theme draws without variants, so you and an agent pick from the list rather than from memory. `pnpm build` writes it too |

Tailwind's stock colors, such as `bg-red-500`, draw nothing: a site's colors are its theme's.

## Related

- [The builder](../builder/index.md): what the builder makes and where it keeps it.
- [Connect the builder](../builder/connect.md): every setting, the API steps and ending a
  connection.
- [Sites and pages](../builder/sites-and-pages.md) and [Publish](../builder/publishing.md):
  working in the builder and making a change live.
- [Build with the assistant](../builder/assistant.md): the builder's assistant, which needs an AI
  provider, and how an outside agent builds a site as drafts.
