---
title: Build with the assistant
description: "Ask the builder's assistant to start a site, add pages and sections, change blocks and set the theme as drafts, or let an outside agent do the same."
sidebar:
  order: 7
---

The builder has an assistant that builds with you. Ask it for a site, a page, a section, a
change to one block or new theme colors, and it proposes each change as a draft. You see the
change before anything is saved, and you apply it or reject it. Nothing the assistant makes is
published: publishing stays with you.

An agent outside the builder can do the same work. The assistant in LyEve Console and an agent
connected over MCP read your sites and save drafts through the builder's agent operations, as
[Let an agent build a site](#let-an-agent-build-a-site) describes.

:::caution[Beta]
The builder and AI are in beta, and the assistant with them.
:::

## What it needs

The assistant needs the same AI provider, monthly budget and switches as the assistant in
LyEve Console, set up as [What it needs](../features/ai-assistant.md#what-it-needs) describes.
The builder must be connected, as [Connect the builder](connect.md) describes.

## Ask the assistant

1. Open a site in the builder and choose **Assistant** in the header. The button is on every
   screen with a site open. On a phone the header shows its icon alone.
2. The assistant docks on the right of the screen. In a window narrower than 1024 pixels it
   opens as a drawer over the screen instead.
3. Type what you want under **Message**, such as `Add an About page with a short team
   section`. Enter sends, and Shift+Enter starts a new line.

The panel names what the question is about. In the page editor that is the open page, as
**About:** and the page's title, and the block you selected, as **Selected block:** and its
label. On any other screen it is **About: this site**.

While it works, the panel names each step it takes, and **Stop** ends the answer. One
conversation runs per site, and **New conversation** starts another.

## What it can do

| Ask for | What the assistant proposes |
|---|---|
| A new site | A draft site, blank or from a free preset, with the preset's pages, sections and theme |
| A new page | A draft page at its own path, with its blocks |
| A shared section | A draft section, such as a header or a footer, that you place on many pages |
| A change to a page or a section | A new draft of its blocks |
| A change to one block | A draft of that block alone, on the page's draft |
| New colors or fonts | A draft of the theme's tokens |
| A fresh start on a page | Discarding the page's draft, which brings back its published version, or the blocks it was created with when it was never published |

The assistant reads the site's blocks and what each one is for, and says which block it placed
and why. It reads the presets, the site's pages, sections, theme and media, and the content types
and forms a page can use.

A field that a content type marks **Private** or **No AI** never reaches the assistant. While a
page's or a section's blocks are marked, the assistant does not see them and proposes no change
that saves them, and while the theme's tokens are marked it proposes no theme change.

## Review and apply a change

Each change comes as a **Change to review** with a badge for its effect, such as **Saves a
draft**. The card leads with what applying it does, worked out from the change itself and the
site as it stands now:

- the blocks the change adds, changes and removes
- the theme tokens it adds, changes and removes
- for a new site, page or section, a line saying it is created as a draft

Below that, under **The assistant's note**, the card shows what the assistant wrote about the
change and why it chose each block. That note is the assistant's own words: the drawn change
above it is what Apply saves. **Request** shows the call the change sends.

- **Apply** saves the change to your drafts.
- **Reject** sends nothing.
- **Apply all** appears when one answer holds more than one change. It applies them in order and
  stops at the first that fails. The changes applied before it stay in your drafts.

In the page or section editor, a change to what the editor holds lands there as one undo step,
and so does a whole **Apply all**, so one **Undo** takes it back. The editor saves your own
unsaved work first.

In a window narrower than 1024 pixels the editor is not open, so each applied card offers
**Undo** instead, and the last card of an **Apply all** offers **Undo all**. It puts the page
back as it was before you applied the change. When the page changed since, the change is not
undone, and the card says so.

When the page, section or theme changed after the assistant read it, the change is not applied,
and the card says so. Ask the assistant again, and it proposes the change against what is there
now.

Applying saves drafts only. Visitors see nothing until you publish, as [Publish](publishing.md)
describes. The assistant never publishes, unpublishes, archives or deletes.

## Let an agent build a site

The builder's agent operations let an agent read your sites and save drafts with a person's
sign-in or an API key of the tenant:

- The assistant in LyEve Console reaches them with your session. See the
  [AI assistant](../features/ai-assistant.md).
- An agent outside LyEve reaches them over MCP, which also describes the builder to it and gives
  it the order of steps to build a site. See
  [Connect AI agents through MCP](../features/connect-ai-agents.md#build-a-site-with-an-agent).

Each operation acts as an editor, whatever role the sign-in or key holds, and the caller must be
an editor, an admin or a super admin of the tenant. The builder must be turned on for the tenant.
Publishing, deleting and archiving have no agent operation, so a person does them in the builder.

<details>
<summary>The agent operations</summary>

Every path starts with `/api/v1/builder/agent`.

| Operation | Method | Path | What it does |
|---|---|---|---|
| `readBuilderSites` | `GET` | `/sites` | Lists the tenant's sites |
| `readBuilderSite` | `GET` | `/sites/{site}` | Reads one site |
| `readBuilderPages` | `GET` | `/sites/{site}/pages` | Lists a site's pages |
| `readBuilderPage` | `GET` | `/sites/{site}/pages/{page}` | Reads one page with its draft |
| `readBuilderSections` | `GET` | `/sites/{site}/sections` | Lists a site's shared sections |
| `readBuilderSection` | `GET` | `/sites/{site}/sections/{section}` | Reads one section |
| `readBuilderTheme` | `GET` | `/sites/{site}/theme` | Reads the theme |
| `readBuilderSchemas` | `GET` | `/sites/{site}/schemas` | Lists the content types a page can show |
| `readBuilderRegistry` | `GET` | `/sites/{site}/registry` | Lists the blocks the site draws and what each is for |
| `readBuilderPresets` | `GET` | `/presets` | Lists the presets a site can start from, to a caller that may create a site |
| `readBuilderLimits` | `GET` | `/limits` | Answers the tenant's site and page limits |
| `readBuilderMedia` | `GET` | `/sites/{site}/media` | Lists the site's media |
| `readBuilderFormTargets` | `GET` | `/sites/{site}/form-targets` | Lists where a form can post |
| `addBuilderDraftSite` | `POST` | `/sites/draft` | Starts a draft site from `name`, `default_locale` and an optional `preset` |
| `addBuilderPage` | `POST` | `/sites/{site}/pages` | Adds a draft page |
| `addBuilderSection` | `POST` | `/sites/{site}/sections` | Adds a draft section |
| `draftBuilderPage` | `PUT` | `/sites/{site}/pages/{page}` | Saves a page's draft |
| `draftBuilderBlock` | `PUT` | `/sites/{site}/pages/{page}/blocks/{block}` | Saves one block on a page's draft |
| `draftBuilderSection` | `PUT` | `/sites/{site}/sections/{section}` | Saves a section's draft |
| `draftBuilderTheme` | `PUT` | `/sites/{site}/theme` | Saves the theme's draft |

</details>

An API key that calls them needs the `editor` role or above and these scopes, as
[API keys](../features/api-keys.md) describes:

- `builder:read` for the reads and `builder:write` for the drafts
- the content scopes of the builder's content types it reads and changes, such as
  `content:read` and `content:write`

```bash
curl http://localhost:3002/api/v1/builder/agent/sites \
  -H "X-API-Key: $KEY"
```

### What holds an agent back

| Limit | What happens |
|---|---|
| A field marked **Private** or **No AI** | Left out of every read. A draft that writes a marked field, a page's blocks or the theme's tokens, is refused with `403` and the code `field_withheld` |
| Sites on the free tier | An agent can start a site only while the tenant has none. The second free site stays a person's, so a draft site past that is refused with `402` and `cap_exceeded` naming `builder.sites`. A license with `builder-pro` lifts it |
| Pages on the free tier | The last free page of a site and the tenant's last free page stay a person's too. An agent's page is refused with `402` and `cap_exceeded` while the site holds 9 pages, naming `builder.site-pages`, or the tenant holds 19, naming `builder.pages`. A license with `builder-pro` lifts it |
| Writes a minute | Each API key, and each person across their sessions, may save as many drafts a minute as **Writes a minute for each connection** allows, `120` by default. Past it the answer is `429` with `Retry-After` |
| Bytes an hour | Each API key, and each person across their sessions, may send 64 MiB of drafts an hour. Past it the answer is `429` with `Retry-After` |
| A page changed since it was read | A save names the page's revision it read as `base_revision`, and a page that changed since answers `409`. Read the page again and retry |

Every draft an agent saves is recorded in the [audit log](../features/audit-log.md) as
`builder.agent.draft`, under the site, the page or the section it changed. The entry names the
operation, whether a sign-in or an API key made the call, the person's or the key's id, and the
status the builder answered.

## Related

- [AI assistant](../features/ai-assistant.md): the assistant in LyEve Console and its settings.
- [Connect AI agents through MCP](../features/connect-ai-agents.md): connecting an outside agent.
- [Sites and pages](sites-and-pages.md): presets, pages, sections and the theme.
- [Publish](publishing.md): making a draft live.
