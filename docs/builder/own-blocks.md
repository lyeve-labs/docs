---
title: Add a block of your own
description: "Draw a block of your own in the Astro starter, register it in one file, and place it on pages in LyEve Builder."
sidebar:
  order: 10
---

The Astro starter draws pages from the blocks the site kit declares. You can add blocks of
your own beside them, each an Astro component or a React one drawn on the server. Register a
block in `src/blocks/index.ts` and deploy the site. LyEve Builder then lists it in **Blocks**
under **Your components**, and a page that holds it saves and publishes like any other page.

This page adds a block named `callout` that draws one line of text. Every path below is
relative to your copy of the starter.

## Draw it

Create `src/blocks/Callout.astro`. A component receives its props by name and `lyeve`, which
holds the block's id, type and version:

```astro
---
import type { LyeveBlock } from "@lyeve-labs/builder-astro";

interface Props {
  text: string;
  lyeve: LyeveBlock;
}

const { text, lyeve } = Astro.props;
// In the builder's preview the text is edited in place.
const field = lyeve.preview ? "/props/text" : undefined;
---

<aside class="callout">
  <p data-lyeve-field={field}>{text}</p>
</aside>
```

`data-lyeve-field` marks a plain text prop the builder edits on the canvas, and a published
page carries no such mark. A React block is a `.tsx` file, such as the starter's `Quote.tsx`.
It names no client directive, so Astro draws it to HTML and no page loads React in the
browser.

## Register it

In `src/blocks/index.ts`, declare what the block stores with `registerBlock`, add it to the
kit's definitions and pair it with its component:

```ts
import { definitions } from "@lyeve-labs/builder-blocks";
import { createRegistry, registerBlock, text } from "@lyeve-labs/builder-core";
import Callout from "./Callout.astro";
// The kit's component imports stay as they are.

const callout = registerBlock({
  name: "callout",
  label: "Callout",
  v: 1,
  props: { text: text({ label: "Text", required: true, max: 200 }) },
  defaultProps: { text: "A note for your visitors" },
});

export const registry = createRegistry([...definitions, callout], {
  callout: Callout,
  // The kit's components stay as they are.
}, {
  // The kit's takesClasses list stays as it is.
});
```

- `name` is what a page stores. It is lower-case letters, digits and dashes, and it may carry
  one namespace before a slash, such as `studio/callout`. Pick a name the kit does not use,
  because a build that registers one name twice fails.
- `label` is what **Blocks** shows.
- `group` is optional. A block that names none is listed under **Your components**. A block
  that names a group of its own is listed under that group, after the kit's groups.
- `props` declares each value the builder edits, with the helpers `text`, `textarea`,
  `richText`, `number`, `boolean`, `select`, `link`, `image`, `media` and `list` from
  `@lyeve-labs/builder-core`. A new block starts from `defaultProps`, and the build fails when
  a default does not fit its prop.
- `v` is the block's version. When you change what the block stores, raise `v` and give an
  `upcast` step from each earlier version, so pages saved before the change still draw.

The **Class names** a person gives a block in the builder go on the element the page wraps it
in. To draw them on the component's own root, add the block's name to `takesClasses` and write
`lyeve.class` on that root after the component's own classes, as `Quote.tsx` does.

A build also fails when a declaration has no component or a component has no declaration.
Nothing else in the starter changes: the preview route and the block report both read
`src/blocks/index.ts`.

## Deploy it

Build and deploy each environment. `pnpm build` reports the site's blocks to your engine after
`astro build`, for the environment `LYEVE_SITE_ENV` names, with the build-only key in
`LYEVE_REGISTRY_KEY`, which holds the scope `content.lyeve_builder_blocks:update`. A local
build with no `LYEVE_SITE_ENV` reports nothing.
[Put a builder site online](put-a-site-online.md) creates that key and deploys each environment.

## Place it on a page

Open a page in LyEve Builder and choose **Blocks**. Your block is listed under
**Your components** with a shared icon, and a click or a drag places it from its defaults.
The canvas draws it through the site's **Preview address**, set under **Site settings**, and
each edit saves to the draft.

Once your production build has reported its blocks, **Blocks** marks a block it does not draw
yet as **Not on the live site yet**, and a publish of a page that holds that block is refused
with `block_version_unknown` (`422`). Deploy production with the block, and the page publishes.
[Publish](publishing.md) lists every reason a publish is refused.

## Related

- [LyEve Builder](index.md): what the builder keeps and how many sites and pages are free.
- [Create sites and pages](sites-and-pages.md): make the site and the pages that hold your
  block.
- [Put a builder site online](put-a-site-online.md): deploy the starter and fill in its
  preview and production addresses.
- [Draw builder pages in your own site](connect-your-own-site.md): register blocks in a site that
  does not start from the starter.
