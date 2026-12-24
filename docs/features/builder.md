---
title: Builder
description: "Design and publish your site's pages in the builder, with every site kept in your own engine. See what the free tier holds."
sidebar:
  order: 3
covers:
  console: ["/admin/settings/connected-editors"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

The builder is an app at [builder.lyeve.com](https://builder.lyeve.com). In it you design your
site's pages, shared sections and theme, then publish them. It runs in your browser and keeps
nothing of its own. Every site and page is stored in your engine, in your tenant. Your site
reads the published pages through the Content API.

The builder reaches your engine through a builder connection. A connection is one browser's
key, approved by a person in your tenant. It acts for that person with an editor's rights, and
only on your site's pages, sections and theme. Of your other content types, pages can show
entries only from the ones you open to the builder.

:::caution[Beta]
The builder is in beta, and so is `builder-pro`, the capability that lifts the free tier's
ceiling.
:::

:::tip[Best for]
- **A site made of blocks.** Lay out pages from headings, text, images, card grids, galleries
  and forms, and keep a draft apart from what is live.
- **Starting from a sample.** Begin a site from a preset. There are presets for a blog, a shop,
  a portfolio, a business, an event, a restaurant, homes and a launch waitlist. Each brings its
  pages, shared sections and theme, plus sample entries where its pages list them.
- **Pages that show your content.** List a content type's entries on a page, and give each
  entry a page of its own. Forms send their posts into a content type or a flow.
- **One place for content and pages.** The pages live beside the rest of your content, under
  the same tenant, roles and backups.
:::

:::note[Use something else when]
- Your site is an app with its own templates and you only need its data. Read entries through
  the Content API, or serve them to anyone with
  [public content delivery](content-delivery.md).
:::

## Try it

You need an engine your browser can reach, and an account in it with the editor, admin or super
admin role. The first step needs an admin or a super admin.

1. **Turn the builder on.** The builder is off in every tenant until an admin turns it on. In
   LyEve Console, open **Settings**, choose **Builder connections**, then choose the
   **Builder settings** tab. Turn on **Enabled**. The switch saves at once, so you do not choose **Save**.
   The page shows **Setting saved.** and a note on the permission rules editors need.

   A builder connection works with an editor's rights, so the engine needs rules that let the
   editor role use the builder's own content types. The first turn-on by a super admin writes
   those rules for the whole engine. An admin who turns the builder on before that saves the
   switch, and the note says a super admin has to turn the builder off and on again once.

2. **Connect the builder.** Open [builder.lyeve.com](https://builder.lyeve.com). Under
   **Engine address**, enter the address your site reads its content from, such as
   `https://api.example.com`. It can differ from the address of LyEve Console. Choose
   **Connect**. The builder shows **Approve in LyEve Console** with a **Code**, such as
   `HNCE-7NRV`, and a **Key**, such as `9453:FDB1:8040:3DCE`. The key belongs to your browser,
   which made it when you chose **Connect**. The code expires after 10 minutes.

3. **Approve the connection.** In LyEve Console, open **Settings > Builder connections** and
   choose **Approve connection**. Enter the code from the builder and choose **Find request**.
   The drawer lists the request.

   ![The Approve a connection drawer with a code found. Check this request lists Browser name Chrome on Linux, the Key, From https://builder.lyeve.com, Access, Approved as and Expires, then Valid for with 30 days and 90 days, a Your password field, and Cancel, Decline and Approve buttons.](images/builder-approve.png)

   - Check that **Key** matches the key the builder shows. A different key means someone else
     sent the request, so choose **Decline**.
   - A warning shows when the request came from a different network than your browser. Approve
     it only if you started it yourself.
   - Under **Valid for**, choose how long the connection lasts.
   - Confirm it is you. Enter **Authentication code** from your authenticator app, or
     **Your password** when your account has no authenticator app.
   - Choose **Approve**.

   The page shows **Connection approved. That browser can edit pages now.** The table lists the
   connection as **Active**, with its key and expiry date.

4. **Make a site.** Back in the builder, create a site, empty or from a preset, and add a page.
   Saving keeps a draft, which visitors never see. A developer deploys your site's starter
   before anything goes live. Publishing then makes a page live once the starter's production
   build has reported the blocks it renders, as [Publish](../builder/publishing.md) describes.

[Connect the builder](../builder/connect.md) covers every setting on the **Builder settings**
tab, the same steps with the API, and how to end a connection.

## Free and builder-pro

Every tenant keeps, at no charge:

| Ceiling | Free | Name in a refusal |
|---|---|---|
| Sites in the tenant | 2 | `builder.sites` |
| Pages in one site | 10 | `builder.site-pages` |
| Pages in the tenant, across its sites | 20 | `builder.pages` |

A site or a page counts from the moment it is created until it is deleted. Drafts and archived
pages count too. Shared sections and the theme do not count. A preset's pages count like pages
you add by hand, so a preset that would take the tenant past 20 pages is refused as a whole.

A site or page that an outside agent drafts never takes the last free site, or the last free
page of a site or the tenant. Those stay for a person.

A create past a ceiling is refused with status `402`. The response names the first ceiling the
create met, its limit and what the tenant or site holds now:

```json
{
  "cap": "builder.sites",
  "current": 2,
  "error": "cap_exceeded",
  "limit": 2,
  "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-builder-pro&utm_campaign=builder.sites&utm_medium=product&utm_source=admin"
}
```

`upgrade_url` opens the pricing page with `builder-pro` already chosen. The `X-Upgrade-URL` header
carries the same link.

A license with the `builder-pro` feature lifts all three ceilings. It adds nothing else. The
editor, publishing, presets and every site you already have stay free. The engine reads the
license on every create, so a new key lifts the ceilings on the next create, with no restart.

When `builder-pro` lapses, you can still edit, publish, archive and delete every site and page
you hold. Only the next create past a ceiling is refused. `builder-pro` is sold with the Pro,
Growth and Enterprise plans. See [pricing](https://lyeve.com/pricing/).

## Who may do what

| Role | What they can do |
|---|---|
| Viewer | Nothing on **Builder connections**, so a viewer cannot approve a connection |
| Editor | Approves connections, and lists and ends the ones they approved |
| Admin, super admin | Also opens the **Builder settings** tab and turns the builder on there, lists and ends every connection of the tenant, and ends them all with **Revoke all** |

A connection lasts 30, 90 or 180 days, chosen under **Valid for** when it is approved. It never
lasts longer than the **Valid for** setting on the **Builder settings** tab allows. It also ends
when the approver's own account expires, or when the approver loses the editor role and every
role above it.

Turning **Enabled** off asks you to confirm with **Turn off**. Every connected browser then
stops saving at once.

## Style a block with class names

A block and a site class can hold Tailwind class names, beside the settings the **Style** tab
already offers. A Tailwind class name is a short name that sets one style, such as `p-md` for
padding, `bg-brand` for the background color, `grid` or `rounded-site`. Class names are free on
every install. Your site compiles them into one stylesheet that visitors load from your site's
own address. The canvas draws each name as you pick it.

**Class names** shows on a block's **Style** tab once two things are true:

- your live site and its preview both run a starter that draws class names
- the preview's build has reported the names it can draw

The list holds Tailwind's own scales and your site's theme. From the theme, it offers its
colors and no others, its spacing steps `xs` to `xl` (`p-md`, `gap-lg`), `rounded-site`,
`font-heading` and `font-body`. Type a name, or what it sets, such as "padding", to find it.
Your site's own steps and colors come first. Each chosen name says in words what it does.

To make a name apply only on wider screens or in one state, choose the width and state first,
then the name:

| Control | Choices | Stored as |
|---|---|---|
| **Width** | **All widths**, **Tablet and wider**, **Desktop** | nothing, `md:`, `lg:` |
| **State** | **Always**, **Hover**, **Keyboard focus**, **Focus inside**, **Pressed**, **Dark palette** | nothing, `hover:`, `focus-visible:`, `focus-within:`, `active:`, `dark:` |

**Tablet and wider** and **Desktop** start at the tablet and desktop widths your theme sets. For
example, choose **Tablet and wider**, then **Hover**, then `bg-brand`. The block stores
`md:hover:bg-brand`.

**Dark palette** shows once your theme has dark colors. A name under it draws where your site's
dark palette does, which is for visitors whose device is set to dark mode. To see those names on
the canvas, choose the moon button, **Dark**, beside the width buttons in the page editor's
toolbar. The **Palette** switch on the **Theme** screen moves the preview the same way. Both
start from your own device's setting.

A site class takes class names too. On the **Theme** screen, under **Site classes**, choose the
class and pick its names the same way. A block that uses a site class gets the class's names
first and its own after. So where both set one thing, such as padding, the block's own name
wins.

A block or a site class holds at most 64 class names. A page holds at most 5,000 different
ones. A color you add to the theme is offered as a class name right away, and the canvas draws
it before your site builds again. Visitors see it once the theme and the page are published.

**What the marks mean.**

- A name shown with a warning is one your site cannot draw, such as a name saved before your
  site's list changed. Remove it, or choose one from the list.
- A block whose text and background colors read under 4.5 to 1 against each other, in light or
  dark, is marked with the ratio. Choose colors that reach 4.5 to 1, so every visitor can read
  the text.
- A name that makes a color or the block partly transparent, such as `bg-brand/50`, is marked
  because its contrast cannot be checked.

The contrast marks are advice, and the block still saves with them.

**When a save is refused.** The engine checks every name when you save. The builder shows which
name it refused and why.

| Refusal | Why | What to do |
|---|---|---|
| `style_not_utility` | A name is not one your site can use: it has brackets or parentheses, a variant your site does not take, more than three variants, two screen widths, an animation, or it is missing from your site's list | Remove the marked name, or choose one from the list |
| `utilities_exceeded` | A block or a site class holds more than 64 names | Remove some names |
| `page_utilities_exceeded`, `theme_utilities_exceeded` | A page, or the theme's site classes together, use more than 5,000 different names | Use fewer different names |
| `site_utilities_exceeded` | A publish would give your site more than 5,000 different names | Remove some, then publish again |
| `class_list_unreadable` | The engine cannot read the list your site reported | Run your site's build again, then save |

## Class names in your site's code

A site made from the Astro starter compiles one class file. It holds the class names its
published pages, sections and site classes use, plus every name written whole in its own `src/`
folder. A name built from parts, such as `` `gap-${size}` ``, draws only when the whole name is
also written somewhere. Stylesheets are not read for names.

**Give a block a person's names on its own root.** `takesClasses` in `src/blocks/index.ts`
lists the block types that receive a person's names as `lyeve.class`. A listed component writes
them on its root element, after its own classes. When the root carries Tailwind names of its
own, merge both with `cn()`, your own first:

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

A later name wins where both set one thing. Here a person's `text-xl` replaces `text-lg`, and
`text-accent` replaces `text-brand`. A root styled only from your stylesheet can take the names
as they are: `class:list={["band", lyeve.class]}`. A block type the list leaves out gets no
`lyeve.class`. The page draws its names on the element it wraps the block in.

**Where your own styles go.** `src/styles/site.css` states the site's cascade layers, first to
last:

1. `lyeve.reduce` stops animation, transitions and smooth scrolling for visitors who ask for
   reduced motion.
2. `lyeve.defaults`, `lyeve.layout`, `lyeve.tokens` and `lyeve.motion` hold the starter's
   defaults, its layout, the styles a block's **Style** settings pick, and their motion.
3. `lyeve.site` is for your block styles.
4. `lyeve.classes` is the class file.

Put your block styles in `lyeve.site`, so a class name a person picks beats them on the same
element. A stylesheet uploaded in the builder sits in no layer and wins over all of them.

**What a name may be.** A name uses lowercase letters, digits and dashes. It may also have:

- a `.5` step, as in `p-2.5`
- a `/` modifier, as in `w-1/2` or `bg-brand/50`
- a leading `-`
- up to three variants, at most one of them a screen width

The screen widths are `sm`, `md`, `lg`, `xl` and `2xl`. The states and conditions are `hover`,
`focus-visible`, `focus-within`, `active`, `dark`, `motion-safe`, `first`, `last`, `odd`, `even`,
`group-hover`, `rtl`, `ltr` and `print`. `dark` draws only when your theme has dark colors, like
the dark palette.

These are refused: a bracket, a parenthesis, a quote, `!`, `@`, `animate-*`, `scroll-smooth`,
`field-sizing-*`, and a variant that reads a form field, an attribute or another element.

Your site's build guards the class file too. It leaves a refused name out and compiles nothing
past 5,000 different names. It serves no class file when the compiled CSS holds an address or
anything else it does not expect, and the pages then draw without their class names. The page's
security policy allows no inline style beyond the theme's own, so draw with class names and
stylesheets.

**Check your names.** The starter ships `AGENTS.md`, which tells a coding agent the same rules,
and these commands:

| Command | What it does |
|---|---|
| `pnpm check:classes` | Prints every class name in `src/blocks/` that draws nothing under your theme, each with the nearest names that draw. When `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID` and `LYEVE_API_KEY` are set, it also checks every stored page and section. Exits 1 when it prints anything |
| `pnpm classes:json` | Writes `classes.json`, every name your theme draws without variants, so you and an agent pick from the list rather than from memory. `pnpm build` writes it too |

Tailwind's stock colors, such as `bg-red-500`, draw nothing, because a site's colors are its
theme's.

## Related

- [The builder](../builder/index.md): what the builder makes and where it keeps it.
- [Connect the builder](../builder/connect.md): every setting, the API steps and ending a
  connection.
- [Sites and pages](../builder/sites-and-pages.md) and [Publish](../builder/publishing.md):
  working in the builder and making a change live.
- [Build with the assistant](../builder/assistant.md): the builder's assistant, which needs an AI
  provider, and how an outside agent builds a site as drafts.
