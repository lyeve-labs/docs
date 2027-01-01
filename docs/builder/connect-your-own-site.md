---
title: Draw builder pages in your own site
description: "Draw LyEve Builder pages with your own React components: install the renderer, register blocks, add the preview route and report your blocks."
sidebar:
  order: 8
covers:
  console: ["/admin"]
  api: ["GET /api/v1/builder/preview/page", "GET /api/v1/builder/sheets/{site}", "GET /api/v1/builder/sites/{site}/registry", "POST /api/admin/api-keys", "POST /api/v1/builder/preview/verify", "POST /api/v1/builder/sites/{site}/pages/{page}/preview-token", "POST /api/v1/builder/sites/{site}/preview-key/rotate", "PUT /api/v1/builder/registry"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, up to 2 sites and 20 pages per tenant. More sites and pages need a license with the `builder-pro` feature. See [pricing](https://lyeve.com/pricing/).

A connected site is a site you already run that draws builder pages with its own components.
Editors lay out pages in LyEve Builder from the blocks your site registers. Your site reads the
published pages from your engine and draws each block with your component. While an editor
works, the builder's canvas shows your site's own preview of the draft.

This page is for the developer who connects the site. You need a builder connection to the
engine (see [Connect the builder](connect.md)) and an admin who can create API keys.

## Choose a starter or your own site

When you create a site, **New site** asks **How do you want to start?**

| Choice | Pick it when |
|---|---|
| **Start from the starter** | You want a ready-made site. Editors change its words and images, and a developer puts it online once. See [Put a builder site online](put-a-site-online.md). |
| **Connect your own site** | You already have a site with its own design and components, and you want editors to build pages from them. |

A connected site starts empty. It has no preset pages, and the builder offers only the blocks
your site reports.

## Create the connected site

The builder app does this. LyEve Console has no screen for it.

1. In the builder, open **Sites** and choose **New site**.
2. Enter a **Name**, such as `Copperleaf Ceramics`.
3. Under **How do you want to start?**, choose **Connect your own site**. The **Start with**
   group goes away, because a connected site has no presets.
4. Choose **Create**.

The builder opens **Site settings** for the new site. On **Sites**, the row shows **Source**
**Connected**.

![A site named Copperleaf Ceramics is created to connect to a site of its own, and its settings open on the Renderer and Preview cards.](./media/connect-your-own-site-create.mp4)

## Install the renderer

The renderer is the package that turns a stored page into your components. There is one for
React and one for Astro.

1. In **Site settings**, find the **Renderer** card.
2. Under **Renderer**, choose **React** or **Astro**, then choose **Save**. The builder shows
   "Settings saved."
3. Copy the **Install line**. For React it reads `pnpm add ./lyeve-labs-builder-react.tgz`, and
   for Astro `pnpm add ./lyeve-labs-builder-astro.tgz`.

![The Renderer card of Site settings with React chosen and its Install line](images/builder-connect-your-own-site-renderer.png)

The renderer is not on a public package registry. LyEve sends it to you as a file, and the hint
under the line says to save that file in your site folder before you run the line.

Your site needs more packages that come the same way:

- `@lyeve-labs/builder-core` reads pages, reports blocks and checks preview tokens. The
  renderer lists it as a dependency, and no public registry holds it.
- `@lyeve-labs/builder-bridge` runs in the preview and talks to the builder's canvas.
- `@lyeve-labs/builder-editor` is a dependency of the bridge.

Ask LyEve for all of these files when you ask for the renderer. The examples below use React.

## Create the two API keys

Your site uses two keys. Keep each one where it is used.

| Key | Role | Scopes | Where it lives |
|---|---|---|---|
| Read key, `LYEVE_API_KEY` | `editor` | `content.lyeve_builder_sites:read`, `content.lyeve_builder_pages:read`, `content.lyeve_builder_sections:read`, `content.lyeve_builder_themes:read`, `builder.sheet:read` | The server and the build. It is a secret, so never send it to a browser |
| Registry key, `LYEVE_REGISTRY_KEY` | `editor` | `content.lyeve_builder_blocks:update` | The build only, never the server that answers visitors |

The scopes hold each key to its job, so the read key reads and nothing else. On engine v0.70.1
both keys need the `editor` role. A read key with the `viewer` role or no role is refused with
`403` and "permission denied". The registry key's refusal is in the table under
[Report the blocks your build renders](#report-the-blocks-your-build-renders).

Create each key with the engine API, as an admin. The read key:

```bash
curl -X POST https://cms.example.com/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "copperleaf-ceramics-read", "roles": ["editor"],
       "scopes": ["content.lyeve_builder_sites:read", "content.lyeve_builder_pages:read",
                  "content.lyeve_builder_sections:read", "content.lyeve_builder_themes:read",
                  "builder.sheet:read"],
       "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If your account has
two-factor authentication, send the current code from your authenticator app as `mfa_code`
instead.

The answer is `201`, and `raw_key` holds the key, which starts with `ly_`. Make the registry key
the same way with `"scopes": ["content.lyeve_builder_blocks:update"]`. Make one registry key for
each site, because its first report ties the key to the site it names. For keys in general, see
[API keys](../features/api-keys.md).

Your site reads these settings from its environment:

| Variable | Value |
|---|---|
| `LYEVE_ENGINE_URL` | Your engine's address, such as `https://cms.example.com`, with no path |
| `LYEVE_SITE_ID` | The site's id. It is in the builder's address after `/sites/` |
| `LYEVE_API_KEY` | The read key |
| `LYEVE_REGISTRY_KEY` | The registry key, set where the site builds |
| `LYEVE_SITE_ENV` | `preview` or `production` where the site is deployed. Leave it unset for a local build |
| `LYEVE_BUILDER_ORIGIN` | The builder origins that may show your preview, such as `https://builder.lyeve.com` |

## Register your components as blocks

A block is a type of content an editor can place, such as a hero or a gallery. You describe
each block's fields with `registerBlock`, then pair each block with the component that draws it.

```js
import { createRegistry, registerBlock, text, textarea } from '@lyeve-labs/builder-core';
import { Hero } from './components/Hero.jsx';

export const hero = registerBlock({
  name: 'copperleaf/hero',
  label: 'Hero',
  v: 1,
  props: {
    heading: text({ label: 'Heading', required: true }),
    intro: textarea({ label: 'Intro' }),
  },
});

export const registry = createRegistry([hero], { 'copperleaf/hero': Hero });
```

- `name` is lowercase letters, digits and dashes, with at most one prefix before a slash. A
  prefix such as `copperleaf/` keeps your names apart from the ones LyEve uses.
- `label` is the name editors see under **Blocks** and in **Layers**.
- `v` is the block's version. When you change a block's fields, raise `v` and pass `upcast`,
  one function for each older version, so stored pages still draw.
- Each prop is a field the editor fills in **Properties**. Other field kinds include `richText`,
  `number`, `boolean`, `select`, `image`, `link`, `list` and `slot`, which holds other blocks.

`registerBlock` throws on a definition no page could use, and `createRegistry` throws when a
block has no component. Either one fails your build, not a visitor's page.

The component gets each prop by name, and `lyeve` beside them. `lyeve.preview` is true only in
the builder's canvas. Mark editable text with `data-lyeve-field` only then, so published pages
carry no builder marks. Its value points at the prop, as `/props/` and the prop's name, and the
builder ignores a mark that names the prop alone:

```jsx
export function Hero({ heading, intro, lyeve }) {
  const field = (name) => (lyeve.preview ? { 'data-lyeve-field': `/props/${name}` } : {});
  return (
    <section className="hero">
      <h1 {...field('heading')}>{heading}</h1>
      {intro && <p {...field('intro')}>{intro}</p>}
    </section>
  );
}
```

## Report the blocks your build renders

The builder offers editors only the blocks your site reported. Report them from each build,
after it finishes, with `runPushRegistry`:

```js
import { buildRegistry, runPushRegistry } from '@lyeve-labs/builder-core';
import { registry } from './blocks.js';

await runPushRegistry(buildRegistry(registry.definitions), process.env);
```

It reads `LYEVE_SITE_ENV`, `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID` and `LYEVE_REGISTRY_KEY`, and an
optional `LYEVE_BUILD_ID` that names the build, such as its commit. It never fails your build. It
prints one line that says what happened:

| The line | What it means |
|---|---|
| `Reported 1 blocks to the engine for preview (registry 456b0a61ace2, 21 ms).` | The engine stored the blocks for that environment |
| `The preview block registry is unchanged (...)` | The same blocks were reported before, so nothing was written |
| `LYEVE_SITE_ENV is not set, so this build reports no block registry.` | A local build. Nothing is sent |
| `The engine refused the block registry (403). Pages still build. insufficient scope` | The key lacks `content.lyeve_builder_blocks:update` |
| `The engine refused the block registry (403). Pages still build. This API key cannot update the block registry. ...` | The key has the scope but not the `editor` role |
| `The engine refused the block registry (404). Pages still build. ...` | `LYEVE_SITE_ID` names no site of your tenant, or the key already reported for another site. Use a registry key of this site's own |

Deploy a preview build with `LYEVE_SITE_ENV=preview` and the live site with
`LYEVE_SITE_ENV=production`. Each one reports for its own environment. The canvas reads the
preview report, and a publish is checked against the production report:

- With no production report, a publish is refused with "The production site has not reported its
  blocks yet. Build and deploy it once, then publish."
- A page that holds a block the production build did not report is refused with `422` and "This
  page uses blocks the production site does not render yet. Deploy the site, then publish." The
  answer names each such block.

A save is not checked this way, so an editor can draft a page before the build that draws it is
live. See [Publish a builder site](publishing.md).

## Read published pages

Your site reads its published pages with `createPageReader`. Call it at build time to write every
page, or on each request to draw the page asked for. It runs on a server only, because it holds
the read key.

```jsx
import { createPageReader } from '@lyeve-labs/builder-core';
import { LyevePage } from '@lyeve-labs/builder-react';
import { registry } from './blocks.js';

const reader = createPageReader({
  engineUrl: process.env.LYEVE_ENGINE_URL,
  apiKey: process.env.LYEVE_API_KEY,
  siteId: process.env.LYEVE_SITE_ID,
});

export async function Page({ path }) {
  const page = await reader.getPage(path);
  if (!page) return null; // answer 404
  return <LyevePage page={page.data.blocks} registry={registry} path={page.data.path} />;
}
```

- `getPage(path)` answers the published page at that path, or `null` when there is none.
- `listPages()` answers every published page, which a static build walks to write each one.
- `getTheme()` answers the published theme, or `null` before one is published.
- A read the engine refuses throws a `ReadError`. A wrong key reads "The engine refused the API
  key (401). Check LYEVE_API_KEY."

`LyevePage` is an async server component, so a React Server Components app renders it as it is.
For the page above, it draws `<section class="hero"><h1>Copperleaf Ceramics</h1>...</section>`.

## Add the preview route and the bridge

The canvas shows a draft by framing your site's preview route. Your site serves two paths:

| Path | Method | What it answers |
|---|---|---|
| The preview route, such as `/__lyeve/preview` | GET | A shell: your layout, an empty root element and the bridge script. No draft |
| The render path beside it, such as `/__lyeve/render` | POST | The draft drawn as HTML |

The builder never puts a draft or a token in an address. The bridge in the shell greets the
builder, receives the draft and a preview token, and posts them to your render path from your
own origin.

Both paths send `previewHeaders(origins)`. It sets a `Content-Security-Policy` whose
`frame-ancestors` names only the builder origins you list, and adds `Cache-Control: no-store`,
`X-Robots-Tag: noindex` and `Referrer-Policy: no-referrer`. These handlers use the web
`Request` and `Response` objects, so wire them to your framework's routes:

```jsx
import { previewHeaders, readBuilderOrigins, validate, verifyPreviewToken } from '@lyeve-labs/builder-core';
import { renderToString } from 'react-dom/server';
import { LyevePage } from '@lyeve-labs/builder-react';
import { registry } from './blocks.js';

const origins = readBuilderOrigins(process.env.LYEVE_BUILDER_ORIGIN);
const headers = previewHeaders(origins);
const settings = {
  builderOrigins: origins,
  renderPath: '/__lyeve/render',
  registry: registry.definitions.map((d) => ({
    name: d.name,
    label: d.label,
    v: d.v,
    slots: Object.keys(d.slots).map((name) => ({ name })),
  })),
};
const html = (root, shell) =>
  `<!doctype html><html><body><main data-lyeve-root>${root}</main>${shell}</body></html>`;

export function previewShell() {
  const attr = JSON.stringify(settings).replaceAll("'", '&#39;');
  const shell =
    `<template id="lyeve-bridge" data-settings='${attr}'></template>` +
    `<script type="module" src="/preview-bridge.js"></script>`;
  return new Response(html('', shell), { headers: { ...headers, 'Content-Type': 'text/html' } });
}

export async function render(request) {
  const body = await request.json();
  const token = await verifyPreviewToken(process.env.LYEVE_ENGINE_URL, body.token);
  if (!token || token.site_id !== process.env.LYEVE_SITE_ID) {
    return Response.json({ code: 'preview_token_invalid' }, { status: 401, headers });
  }
  if (!origins.includes(token.origin)) {
    return Response.json({ code: 'origin_not_listed' }, { status: 403, headers });
  }
  if (!validate(body.page).ok) return Response.json({ code: 'page_invalid' }, { status: 422, headers });
  const drawn = renderToString(await LyevePage({ page: body.page, registry, preview: true }));
  return new Response(html(drawn, ''), {
    headers: { ...headers, 'Lyeve-Preview-Origin': token.origin, 'Content-Type': 'text/html' },
  });
}
```

`/preview-bridge.js` is your own bundle of the bridge, served from your site, because the policy
runs scripts from your origin only:

```js
import { startBridge } from '@lyeve-labs/builder-bridge';

const settings = document.getElementById('lyeve-bridge')?.dataset.settings;
if (settings) startBridge(JSON.parse(settings));
```

A few rules hold for the two paths:

- `readBuilderOrigins` takes origins separated by commas or spaces. Each one is https, and plain
  http works only for `localhost`. Any other entry throws "Entry 1 of LYEVE_BUILDER_ORIGIN is not
  an https origin."
- `verifyPreviewToken` asks your engine about the token and answers its site, page, revision and
  builder origin. It answers `null` for a token the engine refuses. A token lives 10 minutes, and
  the builder asks for a new one before then.
- The render answer carries `Lyeve-Preview-Origin` set to the origin in the token. The bridge
  draws only an answer from the builder that sent the draft.
- A token signed for a builder origin your site does not list gets `403` with
  `origin_not_listed`, so no other builder sees your drafts.
- Remove any `X-Frame-Options` header and any sign-in wall from the preview route. Either one
  stops the canvas.

**Rotate preview key** in the **Preview** card ends every open preview of the site at once,
after you confirm with **Rotate**. Use it when a token may have leaked.

## Point the builder at your preview

Only an admin or a super admin can change these two addresses, because every draft is sent to
them. A builder connection an editor approved gets `403` with "Only an admin or a super admin
can change a site's preview address or allowed origin."

1. In **Site settings**, fill in the **Preview** card. **Preview address** is your preview route,
   such as `https://acme.com/__lyeve/preview`. **Allowed origin** is your site's origin, such as
   `https://acme.com`. While you develop, `http://localhost` addresses work too.
2. In the **Site** card, fill in **Production address** with the address visitors open.
3. Choose **Save**. The builder shows "Settings saved."

## Check it

1. Open **Pages** and choose a page. If the site has none, choose **New page** first.
2. The editor opens. The canvas draws the page with your components, and **Layers** lists each
   block by the label you registered.
3. Select a block and change a field in **Properties**. The canvas draws the change.

While the preview runs on your own computer, the canvas says "The preview runs on your own
network. Your browser asks before the builder can reach it." Choose **Allow** when the browser
asks.

On builder 0.10.0 the **Preview** column on **Sites** reads **Not checked** even after the canvas
draws your site. Check the canvas, not that column.

When the canvas cannot draw, it says why:

| The canvas says | What to fix |
|---|---|
| The site has no preview route at /__lyeve/preview. | **Preview address** names a path your site does not serve |
| The site's preview is not answering, so the page cannot be drawn. | The preview is not deployed or not running |
| The site did not let the builder show it. | The preview route must send `frame-ancestors` with the builder's origin. Check `LYEVE_BUILDER_ORIGIN` |
| The site did not let the builder show it, because its host adds X-Frame-Options. | Remove that header from the preview route |
| The preview answered, but its bridge did not. | The shell does not load the bridge script, or it lists other builder origins |
| Origin did not match: the preview sent ... | Set **Allowed origin** to the origin the preview is served from |
| The preview asked for a sign-in, so the builder cannot draw it. | Turn off deployment protection for the preview route |
| Your browser blocked the builder from your network. | Allow local network access for the builder in your browser's site settings, then choose **Try again** |
| The builder runs on https and cannot show a preview served over http. | Serve the preview over https, or use `http://localhost` while you develop |
| This preview has ended. | The token was refused, such as after **Rotate preview key**. The builder asks for a new one |

## The routes behind these steps

Each route is on your engine. The packages above call them for you.

| Route | Called by | Credential |
|---|---|---|
| `PUT /api/v1/builder/registry` | `runPushRegistry`, from your build | The registry key in `X-API-Key` |
| `GET /api/v1/builder/sites/{site}/registry` | The builder, to read what a build reported | The builder connection, or the registry key |
| `POST /api/v1/builder/sites/{site}/pages/{page}/preview-token` | The builder, to make a preview token | The builder connection |
| `POST /api/v1/builder/preview/verify` | `verifyPreviewToken`, from your render path | None. The token names its site |
| `GET /api/v1/builder/preview/page`, `/preview/theme`, `/preview/sheet` | A render path that reads the draft, theme or stylesheet from the engine | The token in `Lyeve-Preview-Token` |
| `GET /api/v1/builder/sheets/{site}` | `createPageReader`, for the live stylesheet | The read key |
| `POST /api/v1/builder/sites/{site}/preview-key/rotate` | **Rotate preview key** | The builder connection |

A refused token answers `401` with `"code": "preview_token_invalid"` and "The preview link has
expired or is not valid." For every group of routes, see the
[API endpoints](../reference/api-endpoints.md).
