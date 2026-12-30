---
title: Deploy a builder site
description: "Deploy a LyEve Builder site to Vercel, Netlify, Cloudflare Workers or GitHub Pages, from Git with a deploy hook or from GitHub Actions."
sidebar:
  order: 10
covers:
  console: ["/admin"]
verified:
  engine: v0.70.0
  console: v0.36.0
---

> **Included free** on every install, within the builder's free ceiling. See
> [What is free](index.md#what-is-free).

LyEve Builder itself needs no deployment. It runs at `https://builder.lyeve.com` and connects to
your engine. What you deploy is the site your visitors open. This page puts a static site on a
host and keeps it up to date after each publish.

## Pick a way

| Way | A publish reaches visitors | Pick it when |
|---|---|---|
| [From Git, with a deploy hook](#from-git-with-a-deploy-hook) | When the host's build ends | You use Vercel, Netlify or Cloudflare. This is the simplest way |
| [From GitHub Actions](#from-github-actions) | Within about 15 minutes, plus the build | The host cannot connect to your repository, you use GitHub Pages, or you want your own checks before a deploy |
| [Upload the downloaded site](#upload-the-downloaded-site) | When you upload again | You have no repository and no developer |

The first two need the starter in a Git repository of your own.
[Put a builder site online](put-a-site-online.md) shows how to get the starter and create its two
API keys.

A one-click button cannot copy the starter for you, because LyEve sends it to you as a folder.

## The settings every host needs

| Name | Value | Keep it as |
|---|---|---|
| `LYEVE_ENGINE_URL` | Your engine's public address, with no path | A variable |
| `LYEVE_SITE_ID` | The site's id, which the builder's address shows after `/sites/` | A variable |
| `LYEVE_API_KEY` | The read key | A secret |
| `LYEVE_REGISTRY_KEY` | The registry key | A secret |
| `LYEVE_SITE_ENV` | `production` | A variable |

## From Git, with a deploy hook

### Vercel

1. Copy [`vercel.json`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/site/vercel.json)
   beside your starter's `package.json`, and push. It names the build command and the folder to
   serve, and sends the headers the builder needs.
2. In Vercel, import the repository. Add the five settings above as environment variables.
3. Deploy. The build log ends with "Reported 30 blocks to the engine for production", with your
   site's number.
4. In the project's Git settings, create a deploy hook for your main branch and copy its address.
5. In the builder, open **Site settings**, paste the address into **Deploy hook** and choose
   **Save hook**.
6. Fill in **Production address** with the site's address and choose **Save**.

Vercel's Hobby plan cannot connect a repository that a GitHub organization owns. Deploy
[from GitHub Actions](#from-github-actions) then.

### Netlify

1. Import the repository. Set the build command to `pnpm build` and the publish directory to
   `dist/client`.
2. Add the five settings as environment variables, and deploy.
3. In the build and deploy settings, create a build hook and copy its address.
4. Save it in the builder and fill in **Production address**, as steps 5 and 6 for Vercel show.

### Cloudflare Workers

1. Copy [`wrangler.jsonc`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/site/wrangler.jsonc)
   beside `package.json`, change `my-site` to your Worker's name, and push.
2. In **Workers & Pages**, import the repository. Set the build command to `pnpm build` and keep
   the deploy command.
3. Add the five settings as build variables. A runtime variable never reaches a static site.
4. In the Worker's build settings, create a deploy hook and copy its address.
5. Save it in the builder and fill in **Production address**, as steps 5 and 6 for Vercel show.

## From GitHub Actions

A workflow in your site's repository builds the site and sends the files to the host. GitHub takes
no call from the builder, so the workflow asks the engine four times an hour whether there is a
new publish. It builds only when there is one. A push to `main` and a run you start by hand always
build.

1. Copy the workflow for your host into `.github/workflows/`:

   | Host | Workflow | Also copy |
   |---|---|---|
   | Vercel | [`vercel.yml`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/site/github-actions/vercel.yml) | `vercel.json` |
   | Netlify | [`netlify.yml`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/site/github-actions/netlify.yml) | Nothing |
   | Cloudflare Workers | [`cloudflare.yml`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/site/github-actions/cloudflare.yml) | `wrangler.jsonc` |
   | GitHub Pages | The starter carries `pages.yml` | Nothing |

2. In the repository's settings, open **Secrets and variables**, then **Actions**. Add these:

   | Kind | For every host | Vercel | Netlify | Cloudflare |
   |---|---|---|---|---|
   | Variables | `LYEVE_ENGINE_URL`, `LYEVE_SITE_ID`, `LYEVE_SITE_URL` | `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` | `NETLIFY_SITE_ID` | `CLOUDFLARE_ACCOUNT_ID` |
   | Secrets | `LYEVE_API_KEY`, `LYEVE_REGISTRY_KEY` | `VERCEL_TOKEN` | `NETLIFY_AUTH_TOKEN` | `CLOUDFLARE_API_TOKEN` |

   `LYEVE_SITE_URL` is the address visitors open, the same as **Production address** in the
   builder. For Vercel, running `vercel link` in the folder once writes both ids to
   `.vercel/project.json`.
3. For GitHub Pages, open **Pages** in the repository's settings and choose **GitHub Actions** as
   the source. Serve the site from a domain of its own or from the repository named
   `<owner>.github.io`. Under an address with the repository's name in its path, every link misses.
4. In the **Actions** tab, run the workflow by hand for the first deploy. The timed check compares
   with the live site, so it fails until there is one.
5. Leave **Deploy hook** in the builder empty.

Three things to know about timed runs:

- GitHub starts them late when it is busy.
- GitHub turns them off in a public repository after 60 days without a commit. The **Actions** tab
  turns them on again.
- In a private repository every check uses at least one of your plan's Actions minutes, about
  2,880 a month. Change the `cron` line to check less often.

Each workflow builds in one job and deploys in a second one, so the host's token never sits beside
the site's packages. To add a check of your own, put a step after **Build**. When it fails, the live
site stays as it is.

## Upload the downloaded site

[Download the site](put-a-site-online.md#download-the-site) from **History**, unzip it, and send
the folder to a host:

| Host | Command, in the folder that holds the unzipped site |
|---|---|
| Netlify | Drag the folder onto **Deploys**, or `pnpm --package=netlify-cli dlx netlify deploy --dir=site --prod --no-build` |
| Vercel | `pnpm dlx vercel deploy site --prod` |
| Cloudflare Workers | `pnpm dlx wrangler deploy --assets site --name my-site --compatibility-date 2026-12-01` |

Upload it again after each publish.

## Check it

Publish a change in the builder and read the line under the notice. "Your site shows this publish"
means the site is up to date. [See when your site shows it](publishing.md#see-when-your-site-shows-it)
explains every other line.

## Related

- [Put a builder site online](put-a-site-online.md): the starter, its keys and the preview.
- [Publish a builder site](publishing.md): the deploy hook in full.
- [Deploy from a template](../deploy/templates.md): the engine and LyEve Console.
