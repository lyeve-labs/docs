---
title: Put a builder site online
description: "Deploy the builder's starter or upload a downloaded site, fill in the preview and production addresses, and serve the site on your own domain."
sidebar:
  order: 9
covers:
  console: ["/admin"]
  api: ["POST /api/admin/api-keys"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, within the builder's free ceiling. See
> [What is free](index.md#what-is-free).

A builder site goes live in one of two ways. A developer deploys the starter once, and each
publish then reaches visitors. Or you download the published site from **History** and upload
its files to a static host, with no developer.

| Way | Who does it | What visitors get | After each publish |
|---|---|---|---|
| Deploy the starter | A developer, once | A site built from your published pages, on a static host or a server | The host builds again, or the server shows the change within a minute |
| Download the site | Anyone who can publish | The files the builder drew in your browser | Download the site again and upload it |

Only the starter gives the builder a preview to draw your drafts in. A downloaded site has
no preview. A site you already run can draw builder pages too. See
[Draw builder pages in your own site](connect-your-own-site.md).

## Before you start

Check these once for your engine:

- **The engine answers over HTTPS.** The builder runs at `https://builder.lyeve.com`. It
  connects only to an `https://` address, or to `http://localhost` while you develop. Any other
  `http://` address shows "Use HTTPS, or run the engine on this computer while you develop."
- **The engine allows the builder's origin.** Add `https://builder.lyeve.com` to the engine's
  `CORS_ORIGINS` setting and restart the engine. The default, `http://localhost:5173`, refuses
  the builder. The builder then shows "Your engine was reached, but it does not allow the
  builder's address yet." with the line `CORS_ORIGINS=https://builder.lyeve.com` to copy.
  [Change a setting](../how-to/change-a-setting.md) shows where settings go.
- **The builder is on and connected.** [Connect the builder](connect.md) walks it.
- **The site exists.** Create it with **Start from the starter**, as
  [Create a site](sites-and-pages.md#create-a-site) shows.

## The checklist on Pages

A new site opens **Pages** with the **Get this site ready** card. Its first steps are the ones
on this page: **Deploy the starter**, **Fill in Preview address** and **Check the connection**.
The step to do shows its help text and **Open Site settings**.

![The Get this site ready card at 2 of 5 done, with Deploy the starter open and its help text, and Open Site settings beside it.](images/builder-put-a-site-online-checklist.png)

**Deploy the starter** is done once the site has a **Production address**. **Fill in Preview
address** is done once it has a **Preview address**. On builder 0.10.0 **Check the connection**
stays open, and the **Preview** column on **Sites** reads **Not checked**, even when the canvas
draws your site. Open a page in the editor to check the preview instead.

## Get the starter

The starter is an Astro project that draws your published pages. LyEve sends it to you as a
folder of source code. It holds its blocks, its preview route, its Dockerfiles and a README
that covers every host it was written for.

Install its packages with `pnpm install`. The starter names the Node and pnpm releases it
needs in `.node-version` and `package.json`.

## Create the two keys

The starter reads your engine with two API keys. Create them with the engine API, as an
admin. The **New key** drawer in LyEve Console cannot choose the builder's own content types,
so these scopes are set through the API only.

| Key | Variable | Role | Scopes |
|---|---|---|---|
| Read key | `LYEVE_API_KEY` | `editor` | `content.lyeve_builder_sites:read`, `content.lyeve_builder_pages:read`, `content.lyeve_builder_sections:read`, `content.lyeve_builder_themes:read`, `builder.form_static:read`, `builder.sheet:read` |
| Registry key | `LYEVE_REGISTRY_KEY` | `editor` | `content.lyeve_builder_blocks:update` |

The read key is a server secret. The registry key belongs where the site builds, never where
it serves visitors. On engine v0.70.1 both keys need the `editor` role. A read key with the
`viewer` role or no role is refused with `403` and "permission denied". A site that runs in
request mode with forms needs its server key instead. See
[Add a form to a builder page](forms.md).

```bash
curl -X POST https://cms.example.com/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "marram-dune-read", "roles": ["editor"],
       "scopes": ["content.lyeve_builder_sites:read", "content.lyeve_builder_pages:read",
                  "content.lyeve_builder_sections:read", "content.lyeve_builder_themes:read",
                  "builder.form_static:read", "builder.sheet:read"],
       "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. With two-factor
authentication, send the current code from your authenticator app as `mfa_code` instead.

The answer is `201`. `raw_key` holds the key, 67 characters that start with `ly_`. It is shown
once. Create the registry key the same way, with the name `marram-dune-registry` and
`"scopes": ["content.lyeve_builder_blocks:update"]`. Make one registry key for each site, because
its first report ties the key to the site it names. [API keys](../features/api-keys.md)
covers keys in general.

## Set the starter's environment

The starter reads these variables from the shell or from a `.env` file:

| Variable | Value |
|---|---|
| `LYEVE_ENGINE_URL` | Your engine's public address, such as `https://cms.example.com`, with no path |
| `LYEVE_SITE_ID` | The site's id, which the builder's address shows after `/sites/` |
| `LYEVE_API_KEY` | The read key |
| `LYEVE_REGISTRY_KEY` | The registry key. Set it only where the site builds |
| `LYEVE_SITE_ENV` | `preview` or `production` where the site is deployed. Leave it unset for a local build |
| `LYEVE_PAGES` | `build` writes every published page at build time, the default. `request` draws each page when a visitor asks for it |
| `LYEVE_BUILDER_ORIGIN` | `https://builder.lyeve.com` on the preview server. It names the builder origins that may frame the preview |
| `LYEVE_BUILD_ID` | Optional. A name for the build, such as its commit |

`LYEVE_ENGINE_URL` has to be an address visitors' browsers reach. Images load from it and forms
post to it, and the engine finds your tenant from its host name.

## Deploy a preview

The preview is the starter running as a server, so the canvas can draw drafts in it. A static
build cannot serve the preview.

1. Set `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID` and `LYEVE_REGISTRY_KEY`, and build the starter in
   request mode for the preview:

   ```bash
   LYEVE_PAGES=request LYEVE_SITE_ENV=preview pnpm build
   ```

   The build ends by reporting the site's blocks, such as "Reported 30 blocks to the engine for
   preview". Without those three variables it reports nothing and says which ones are not set.
2. Start the server with `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID`, `LYEVE_API_KEY`, `LYEVE_SITE_ENV`
   and `LYEVE_BUILDER_ORIGIN` set:

   ```bash
   pnpm start
   ```

   It listens on `PORT`, 4321 unless set. It answers the builder at `/__lyeve/preview`. A
   preview server tells search engines not to index any page.
3. Deploy it to a host that runs Node, and note its address, such as
   `https://preview.marramdune.example`.
4. In the builder, open **Site settings**. In the **Preview** card, fill in **Preview address**
   with the preview route, such as `https://preview.marramdune.example/__lyeve/preview`.
   An editor cannot change this address or the next one. An admin or a super admin has to have
   approved your connection to the engine.
5. Fill in **Allowed origin** with the preview's origin, such as
   `https://preview.marramdune.example`. Left empty, the canvas takes the origin of
   **Preview address**.
6. Choose **Save**. The builder shows "Settings saved."

![The Preview card of Site settings with the Preview address and Allowed origin filled in, and Rotate preview key below them.](images/builder-put-a-site-online-preview.png)

To check it, open **Pages** and choose a page. The editor opens and the canvas draws the page.
While the preview runs on your own computer, the canvas says "The preview runs on your own
network. Your browser asks before the builder can reach it. Choose Allow when it asks."

### Rotate the preview key

**Rotate preview key** ends every preview open in any browser. Use it when a preview link may
have reached someone it should not.

1. In **Site settings**, choose **Rotate preview key** in the **Preview** card.
2. The dialog asks "Rotate the preview key?" and says "Every preview open in any browser stops
   immediately." Choose **Rotate**.
3. The builder shows "Preview key rotated. Previews opened before now have stopped."

## Deploy production

Production is where visitors read the site. It runs in one of two modes:

| Mode | `LYEVE_PAGES` | What runs | After each publish |
|---|---|---|---|
| Static | `build` | The files in `dist/client`, on any static host | The host builds again, through its deploy hook |
| Request | `request` | The Node server, `pnpm start` | The server reads the site again within a minute. Nothing is rebuilt |

To build the static site:

1. Set `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID`, `LYEVE_API_KEY` and `LYEVE_REGISTRY_KEY`, and set
   `LYEVE_SITE_ENV` to `production`.
2. Run the build:

   ```bash
   LYEVE_PAGES=build pnpm build
   ```

   The output names the pages it wrote, such as "Wrote 2 pages.", and ends with "Reported 30
   blocks to the engine for production".
3. Serve the `dist/client` folder. On a host that builds from Git, the build command is
   `pnpm build` and the folder to serve is `dist/client`. Set the keys as build secrets and the
   other variables as build variables.

[Deploy a builder site](deploy-a-site.md) has the steps for Vercel, Netlify, Cloudflare Workers
and GitHub Pages, from Git or from GitHub Actions.

The report in step 2 is what lets you publish. The engine checks every page against the blocks
the production build reported. Before the first production build, a publish is refused with
"The production site has not reported its blocks yet. Build and deploy it once, then publish."
A build with no `LYEVE_SITE_ENV` reports nothing.

Every build serves `/__lyeve/build.json`, the build marker. The builder reads it to see which
publish the site shows. The file needs `Cache-Control: no-store` and
`Access-Control-Allow-Origin: *`. The build writes both into `_headers`, which Cloudflare Pages
and Netlify read. On a host that reads no `_headers` file, set both headers for that path.

The starter also carries Docker files:

| File | What it runs |
|---|---|
| `Dockerfile` | The server in request mode, on port 4321. The container reads the engine variables when it starts |
| `Dockerfile.static` | The static build served by nginx on port 8080. The read key is a build secret |
| `compose.request.yml` | The request mode server beside your engine |
| `compose.static.yml` | A static site that rebuilds itself after each publish, with no deploy hook |

The starter's README gives the commands for each file and the steps for each host.

## Fill in the Production address

1. In **Site settings**, fill in **Production address** in the **Site** card with the address
   visitors open, such as `https://www.marramdune.example`.
2. Choose **Save**. The builder shows "Settings saved." **Deploy the starter** on the checklist
   is now done.

3. Publish a change, as [Publish your changes](publishing.md#publish-your-changes) shows.
   The line under the notice reads "Published at 22:26. Waiting for your site to rebuild."
4. Let the host build the site again. The line changes to "Your site shows this publish. It was
   built at 22:26."

![The Site card of Site settings with the site's name and its Production address filled in.](images/builder-put-a-site-online-site.png)

[See when your site shows it](publishing.md#see-when-your-site-shows-it) lists every line the
check shows.

A static build writes the **Production address** into each page's canonical link, the sitemap
and `robots.txt`. Build the site again after you change the address.

## Serve the site on your own domain

1. Add the domain at your site's host, and point its DNS records where the host says. The
   builder and the engine take no part in this step.
2. When the host serves the site over HTTPS, set **Production address** to that address, such
   as `https://www.marramdune.example`, and choose **Save**.
3. Build the site again, or download it again, so the canonical links and the sitemap name the
   new address.
4. Publish a change and read the line under the notice. "Your site shows this publish" means
   the builder reached the marker at your domain.

A site that counts visitors needs an `https://` **Production address**. Without one its pages
show no consent popup and load no analytics.

The engine keeps its own address, apart from the site's domain. `LYEVE_ENGINE_URL`, and the
address you connect the builder to, stay your engine's public address, such as
`https://cms.example.com`.

## Download the site

A site you download needs no developer and no build. The **Release** card in **Site settings**
lists these steps, and **Open History** opens the screen they start on.

1. Set **Production address** first. The downloaded files name it in their canonical links and
   the sitemap.
2. Publish your changes.
3. Open **History** and choose **Download site**. Your browser draws every published page and
   saves a zip named for the site and the publish it holds.
4. The builder shows "Site downloaded. Upload its files to the root of your static host."
5. Unzip the file and upload what it holds to the root of your host, such as Cloudflare Pages or
   Netlify. Each page has its own folder with an `index.html`. The zip also holds `404.html`,
   the stylesheets, `robots.txt`, `sitemap.xml`, `llms.txt`, `_headers` and the build marker.
6. Download the site again after each publish, and upload it again.

![History right after Download site, with the Site downloaded notice and a warning about where images load from, above one publish. Who reads [redacted-email] because PII masking hides addresses.](images/builder-put-a-site-online-history.png)

The notice adds a warning when visitors could not load the site's images. Images load from the
address the builder is connected to. A connection to `http://localhost:5690` gives "Images in
the site load from http://localhost:5690, which visitors on the internet cannot reach. Connect
the builder to the engine's public address, then download the site again."
[Download the site](publishing.md#download-the-site) lists the other answers.

## Rebuild on each publish

A static host shows a publish only after it builds again. Save the host's deploy hook in the
builder, or call it from a webhook. [Rebuild a static site](publishing.md#rebuild-a-static-site)
walks both. A request mode server and a downloaded site need no deploy hook.

## Troubleshooting

| What you see | What to do |
|---|---|
| "The production site has not reported its blocks yet. Build and deploy it once, then publish." | Build production with `LYEVE_SITE_ENV=production` and `LYEVE_REGISTRY_KEY` set. The build's last line says whether the report went through |
| The build says "The engine refused the block registry (403)" and "This API key cannot update the block registry." | The registry key lacks the `content.lyeve_builder_blocks:update` scope or the `editor` role. A key with the scope and no role gets the same answer |
| The build says "The engine refused the block registry (404)" | `LYEVE_SITE_ID` names no site of your tenant, or the registry key already reported for another site. Give this site a registry key of its own |
| The canvas stays on "Loading the preview of" your site, then says "The site's preview is not answering, so the page cannot be drawn." | The preview server is not running, or **Preview address** names the wrong address. Check it, then choose **Try again** |
| The preview route answers "LYEVE_BUILDER_ORIGIN is not set, so no builder may show this preview." | Set `LYEVE_BUILDER_ORIGIN=https://builder.lyeve.com` on the preview server and restart it |
| The canvas cannot draw for another reason | [Check it](connect-your-own-site.md#check-it) lists each message the canvas shows and its fix |
| **Preview** on **Sites** reads **Not checked**, and **Check the connection** stays open | Builder 0.10.0 does not run that check. Open a page in the editor to see whether the canvas draws |
| The server stops with "The site server cannot start. LYEVE_ENGINE_URL is not set." | Set the engine variables where the server runs |
| The line after a publish says "Could not check whether your site shows it." | The site serves no build marker, or the marker lacks its two headers |
| The builder says "Your engine was reached, but it does not allow the builder's address yet." | Add `https://builder.lyeve.com` to `CORS_ORIGINS` and restart the engine |

## Related

- [Publish a builder site](publishing.md): publish, the live status line and the deploy hook.
- [Draw builder pages in your own site](connect-your-own-site.md): the renderer in a site you
  already run.
- [Create sites and pages](sites-and-pages.md): sites, pages and the rest of **Site settings**.
- [Connect the builder](connect.md): turn the builder on and approve a connection.
