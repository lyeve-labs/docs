# LyEve Documentation

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

The public documentation for [LyEve](https://lyeve.com), a self-hosted headless CMS written in
Go. _All under your control._

Read it at [lyeve.com/docs](https://lyeve.com/docs/). This repository is its only source. Every
page is a plain Markdown file with front matter, and each one renders on GitHub as it is. The
site is built from each tagged release of this repository. The pages describe engine v0.67.0
and LyEve Console v0.33.0, the releases `versions.json` names.

The pages say how to use LyEve, not how it is built. Each feature page opens with a line that
says whether the feature is included free or needs a license. Most pages next say what the
feature is best for. Then each gives steps you can run against your own instance.

## What's inside

| Section | What it covers |
|---|---|
| [Getting Started](docs/getting-started/index.md) | What LyEve is, installation, the quickstart, your first content types |
| [Concepts](docs/concepts/index.md) | Content types and entries, tenants, roles, the two APIs, licensing |
| [Features](docs/features/index.md) | One usage guide per feature, free and licensed, with a catalog by job |
| [How-To](docs/how-to/index.md) | Step-by-step recipes against a running instance |
| [LyEve Console](docs/console/index.md) | The browser app your team signs in to, its sidebar and what each role can do there |
| [LyEve Builder](docs/builder/index.md) | Designing and publishing your site's pages, with the content kept in your engine |
| Guides | A path for each reader: [editors](docs/guides/user/index.md), [developers](docs/guides/developer/index.md), [operators](docs/guides/operator/index.md) and [evaluators](docs/guides/company/index.md) |
| [Integrations](docs/integrations/index.md) | Choosing how to connect other systems, sign-in options, verifying tokens |
| [SDK](docs/sdk/index.md) | The client libraries |
| [Deploy](docs/deploy/index.md) and [Scaling](docs/scaling/index.md) | Where to run it, every platform guide, the production checklist, tuning |
| [Reference](docs/reference/configuration.md) | Configuration, API endpoints, CLI, the flow definition format, glossary |
| [Trust](docs/trust/source-code.md) | Security controls, data protection, source code, offline license checks |

## Report or fix a mistake

Found a step that does not work, a setting that is wrong, or a page that is unclear? Open an
issue that names the page and what you saw.

Better still, fix it. Every page is a Markdown file under `docs/`, and a change goes into the
`dev` branch through a pull request.

1. Fork [lyeve-labs/docs](https://github.com/lyeve-labs/docs) on GitHub. A fork copies only
   `main` unless you clear **Copy the `main` branch only**, so the steps below take `dev` from
   this repository.
2. Clone your fork and start a branch from `dev`. Replace `<you>` with your GitHub user name and
   `<slug>` with a few words that name the change, such as `quickstart-sign-in`:

   ```bash
   git clone https://github.com/<you>/docs.git
   cd docs
   git remote add upstream https://github.com/lyeve-labs/docs.git
   git fetch upstream dev
   git checkout -b docs/<slug> upstream/dev
   ```

3. Edit the page, for example `docs/getting-started/quickstart.md`.
4. Commit the change and push the branch to your fork:

   ```bash
   git commit -am "docs(getting-started): clarify the sign-in step"
   git push -u origin docs/<slug>
   ```

5. On GitHub, open a pull request from your branch into `dev` of `lyeve-labs/docs`.

A commit subject follows [Conventional Commits](https://www.conventionalcommits.org/): a type,
an optional scope in parentheses, a colon and a summary. `.githooks/commit-msg` checks it. To
run that check on every commit, copy the hook into your clone:

```bash
cp .githooks/commit-msg .git/hooks/
```

A subject the hook refuses stops the commit with this message:

```text
commit message must follow Conventional Commits: type(scope): summary
```

[CONTRIBUTING.md](CONTRIBUTING.md) has the page shape, the voice and the rules for checking
facts.

## Preview

On GitHub a page shows its text, tables, images and folded `<details>` sections as they are.
The published site adds three things:

- The callout boxes. On GitHub a callout reads as plain text between `:::` lines.
- One tab for the console and one for the Engine API where a task works both ways. On GitHub
  the two paths show one after the other.
- The navigation.

A merged change reaches lyeve.com/docs with the next tagged release.

## Repository map

```text
docs/
├── docs/                  published to lyeve.com/docs
│   ├── index.md           landing page
│   ├── getting-started/   what LyEve is, installation, quickstart, first content types
│   ├── concepts/          the ideas the other pages assume, data model, licensing
│   ├── features/          one usage guide per feature, and the catalog
│   ├── how-to/            task recipes
│   ├── console/           LyEve Console: signing in, the sidebar, roles
│   ├── builder/           LyEve Builder: sites, pages, forms, publishing
│   ├── guides/            editors, developers, operators, evaluators
│   ├── integrations/      choosing a connection, sign-in options, JWKS
│   ├── sdk/               the client libraries
│   ├── deploy/            where to run it, every platform, the production checklist
│   ├── scaling/           replicas, Redis, the pool, caching, shutdown
│   ├── reference/         configuration, API endpoints, CLI, flows, glossary
│   └── trust/             security, data protection, source code, offline verification
├── .githooks/             the commit message check
├── redirects              every moved path and the page that holds its subject now
├── versions.json          the engine and console releases the pages describe
├── CHANGELOG.md           Keep a Changelog, newest first
├── CONTRIBUTING.md        page shape, voice, workflow
├── VERSIONING.md          how this repository is versioned
└── LICENSE                MIT
```

## Versioning

Every release of `main` is a SemVer tag with its CHANGELOG entry. See
[VERSIONING.md](VERSIONING.md).

## License

MIT. See [LICENSE](LICENSE).
