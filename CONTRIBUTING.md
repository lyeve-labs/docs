# Contributing to LyEve Documentation

Thank you for improving the docs. A page is held to the same standard as code: every fact on
it is true of the product today.

## Ground rules

1. **One source.** Public documentation lives here, in `docs/`. lyeve.com/docs is built from
   each tagged release of this repository, so a merged change goes live with the next release.
2. **One home per fact.** Say a thing once, on the page that owns it, and link to it from
   everywhere else. A second copy is the copy that goes stale.
3. **Accuracy over completeness.** Never invent a command, flag, route, setting or default.
   Check each one against the product's source or a running instance. If a fact cannot be
   confirmed, leave it out and open an issue. Do not park a `TODO` in an HTML comment: comments
   ship to the browser and are readable in view-source.
4. **Usage, not internals.** Write how to use LyEve. Leave out how it is built: source paths,
   package and type names, database tables, boot order, and the history of renames.
5. **Voice.** Plain, direct and specific. US English, short sentences, one idea each. No hype,
   no emoji, no filler. Name something a reader can check instead of saying how good it is.

## Page shape

Every page starts with front matter:

```yaml
---
title: Concise Title
description: 50 to 155 characters, starting with a verb. The first sentence, 120 at most, says what the reader gets.
sidebar:
  order: 3
---
```

- `title` is the page heading and the name in the navigation.
- `description` is what a search result and a shared link show. A search result cuts it after
  about 155 characters.
- `sidebar.order` places the page among the others in its directory. A lower number comes first.

A feature page lives in `docs/features/`, is named by what the reader does, and follows this
order. `docs/features/flows.md` is the model.

1. The requirement line, first after the heading: `> **Included free** on every install.` or
   ``> **Requires** a license with the `<feature>` feature.``
2. Two to four sentences on what the feature does for the reader.
3. A `:::tip[Best for]` box with three to five concrete jobs, and a
   `:::note[Use something else when]` box when another feature fits a neighboring job better.
4. **Try it**: a few numbered steps a reader can paste and run, with the expected result.
5. Sections named by the task ("Retry a failed delivery"), then **Settings**.
6. Reference a reader looks up rather than reads, such as route tables and long payloads,
   inside a `<details>` block with a `<summary>`. Leave a blank line after the summary and
   before `</details>`, or the Markdown inside does not render.
7. **Related**: a few links, each saying why.

How-to pages: the goal, **Before you start**, numbered steps with runnable commands and
expected output, then **Next**.

The site renders the Starlight callouts `:::tip`, `:::note`, `:::caution` and `:::danger`, with
an optional title in brackets. Use them for guidance and real limits, not decoration. The only
HTML a page holds is the `<details>` block above and the path blocks below. No MDX.

## Console and API paths

A task a reader can do both in the console and with the API shows both, in one block:

```md
<div class="paths">
<div data-path="console">

Steps in the console.

</div>
<div data-path="api">

Steps with the API.

</div>
</div>
```

The rules for a block:

- It holds exactly these two panels, console first, and neither is empty.
- A panel holds no `<div>` of its own.
- Leave a blank line after the closing `</div>`.

The build fails on a block that breaks one of these rules. Keep the blank lines around the
Markdown inside a panel too, or that Markdown does not render. A panel holds no heading,
because the page's table of contents lists it while the panel is hidden.

The site builds each block into two tabs, and choosing one tab switches every block on the
page. A step only one of the two can do has no block: say which one does it.

The tab labels name the releases the pages describe. `versions.json` at the root of this
repository holds them:

```json
{
  "engine": "v0.67.0",
  "console": "v0.33.0"
}
```

With these values, the tabs read "Console v0.33.0" and "Engine API v0.67.0". After each engine
or console release, a maintainer checks every block against the new release and then moves
the versions in this file.

## Structure

- One subject per page. A page that answers two questions becomes two pages.
- Tables for reference material: settings, routes, status codes, comparisons.
- Relative Markdown links between pages (`../features/webhooks.md`), so they work on GitHub
  and on the site.
- Every command runs as written, including the auth header and the content type.
- A page that moves or goes away gets a line in `redirects`, at the root of this repository.
  The line names the old path, the page that holds its subject now and `301`, as in
  `/install /getting-started/installation/ 301`. An old link then answers 301 rather than 404.
- A page in an existing directory appears in the navigation on its own. A new directory needs
  a group in the site's navigation, which a maintainer adds when the page is released.

## Screenshots

- A screenshot lives in the `images/` directory beside the page that shows it. The page links
  it with a relative path (`![What the screen shows](images/entry-list.png)`). The site resizes
  and converts it at build, and GitHub renders the same link.
- Never link an image hosted somewhere else, such as a raw GitHub URL. That host can require a
  sign-in, rate-limit readers or drop the file, and the build cannot see any of it.
- The alt text says what the screen shows, so the page still reads without the picture.
- Screenshots are captured from a fresh instance with demo data, never edited by hand, and
  the maintainers retake them after a console change. If one no longer matches the console,
  open an issue naming the page.
- A screenshot shows demo data only: no real accounts, keys, tenants or license tokens.

## Workflow

The repository has two long-lived branches. `dev` collects merged changes, and `main` carries
the release tags. Both take merges only, so every change reaches `dev` as a pull request. A
question, or a mistake you cannot fix yourself, is an issue.

1. Fork `lyeve-labs/docs` on GitHub. You get a copy under your own account.
2. Clone your fork, and add this repository as a remote named `upstream`:

   ```bash
   git clone https://github.com/<your-account>/docs.git
   cd docs
   git remote add upstream https://github.com/lyeve-labs/docs.git
   ```

   Replace `<your-account>` with your GitHub user name.
3. Install the commit check. It runs on every commit you make in this clone:

   ```bash
   cp .githooks/commit-msg .git/hooks/commit-msg
   ```

4. Start a branch from the newest `dev`. Name it `docs/` followed by a short slug of the
   change:

   ```bash
   git fetch upstream dev
   git checkout -b docs/<slug> upstream/dev
   ```

5. Edit the Markdown under `docs/`, then commit. The subject follows
   [Conventional Commits](https://www.conventionalcommits.org/): a type, an optional scope in
   parentheses, a colon and what changed.

   ```bash
   git add docs/
   git commit -m "docs(<area>): <what changed>"
   ```

   The check accepts the types `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`,
   `ci`, `chore` and `style`. It refuses any other subject with this message, and the commit
   does not happen:

   ```text
   commit message must follow Conventional Commits: type(scope): summary
   ```

   Do not add authorship or tooling trailers.
6. Push the branch to your fork:

   ```bash
   git push -u origin docs/<slug>
   ```

7. Open a pull request from your branch into `dev` of `lyeve-labs/docs`. GitHub proposes `main`
   as the base, because it is the default branch, so change the base to `dev`.

## Versioning

Every release is tagged and logged. See [VERSIONING.md](VERSIONING.md).
