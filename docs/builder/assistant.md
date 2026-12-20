---
title: Build with the assistant
description: "Ask the builder's assistant to start a site, add pages and sections, change blocks and set the theme as drafts, or let an outside agent do the same."
sidebar:
  order: 7
---

The builder has an assistant that builds with you. Ask it for a site, a page, a section, a
change to one block or new theme colors. It proposes each change as a draft. You see the
change before anything is saved, and you apply it or reject it. The assistant never publishes:
publishing stays with you.

An agent outside the builder can do the same work. The assistant in LyEve Console and an agent
connected over MCP (the Model Context Protocol) read your sites and save drafts through the
builder's agent operations. [Let an agent build a site](#let-an-agent-build-a-site) describes
them.

:::caution[Beta]
The builder and AI are in beta, and the assistant with them.
:::

## What it needs

- An AI provider, a monthly budget and the assistant turned on in LyEve Console, the same setup
  the console's own assistant needs. [What it needs](../features/ai-assistant.md#what-it-needs)
  walks through it.
- The builder turned on and connected, as [Connect the builder](connect.md) describes.

When something is missing, the panel says what, such as **No AI provider is set up for this
tenant**. When an administrator can fix it in LyEve Console, the panel says so.

## Ask the assistant

1. Open a site in the builder and choose **Assistant** in the header. The button is on every
   screen with a site open. On a phone the header shows its icon alone.

   The panel docks on the right of the screen. In a window narrower than 1024 pixels it opens
   as a drawer over the screen instead. The page and section editors need more room, so there
   it also opens as a drawer in a window from 1280 to 1679 pixels wide.

2. Type what you want under **Message**, such as `Add an About page with a short team section`.
3. Choose **Send**, or press Enter. Shift+Enter starts a new line instead.

The panel names what the question is about:

- In the page editor, **About:** and the page's title. With a block selected, also
  **Selected block:** and the block's label.
- On any other screen, **About: this site**.

While the assistant works, the panel names each step it takes. **Stop** ends the answer, and
anything not finished is not done.

The conversation belongs to the open site. Opening another site starts a fresh one. To start
over on the same site, choose **New conversation**, the pencil button at the top of the panel.

## What it can do

| Ask for | What the assistant proposes |
|---|---|
| A new site | A draft site, blank or from one of the builder's presets, with the preset's pages, sections and theme |
| A new page | A draft page at its own path, with its blocks |
| A shared section | A draft section, such as a header or a footer, that you place on many pages |
| A change to a page or a section | A new draft of its blocks |
| A change to one block | A draft of that block alone, on the page's draft |
| New colors or fonts | A draft of the theme's tokens, the named colors and fonts the site draws with |
| A fresh start on a page | Discarding the page's draft. The page goes back to its published version, or to the blocks it was created with when it was never published |

The assistant reads the site's pages, sections, theme and media, and the presets. It reads
which blocks the site can draw and what each one is for, and says which block it placed and
why. It also reads the content types and forms a page can use.

### Keep a field from the assistant

A field that a content type marks **Private** or **No AI** never reaches the assistant. Both
are columns in the content type's field list in LyEve Console, as
[Keep a field from the assistant](../features/ai-assistant.md#keep-a-field-from-the-assistant)
describes.

A mark applies to every field of that name. So when a content type marks a field named
`blocks`, the assistant sees no page's or section's blocks and proposes no change to them. A
marked field named `tokens` stops theme changes the same way.

## Review and apply a change

Each change arrives as a card titled **Change to review**. Its badge names the effect, such as
**Saves a draft**. The card leads with what applying it does, worked out from the change and
the site as it stands now:

- the blocks the change adds, changes and removes
- the theme tokens it adds, changes and removes
- for a new site, page or section, a line saying it is created as a draft

Below that, under **The assistant's note**, the card shows what the assistant wrote about the
change and why it chose each block. The note is the assistant's own words. The change drawn
above it is what **Apply** saves. **Request** opens the call the change sends.

1. Read the card.
2. Choose **Apply** to save the change to your drafts, or **Reject** to send nothing.

When one answer holds more than one change, its last card also offers **Apply all** with the
number of changes, such as **Apply all 3**. It applies them in order and stops at the first
that fails. The changes applied before it stay in your drafts, and the panel says how many
were applied.

In the page or section editor, a change to the open page or section lands in the editor as
one undo step. A whole **Apply all** is one step too, so one **Undo** takes it back. The
editor saves your own unsaved work before it applies the change.

In a window narrower than 1024 pixels the editor is not drawn. The card offers **Undo**
instead, or **Undo all** with the number of changes after an **Apply all**. It puts the page
back as it was before you applied the change. When the page changed since, nothing is undone,
and the card says so.

When the page, section or theme changed after the assistant read it, the change is not
applied, and the card says so. Ask the assistant again, and it proposes the change against
what is there now.

Applying saves drafts only. Visitors see nothing until you publish, as [Publish](publishing.md)
describes. The assistant never publishes, unpublishes, archives or deletes.

## Let an agent build a site

The builder's agent operations let an agent read your sites and save drafts. The agent signs
in as a person or uses an API key of the tenant:

- The assistant in LyEve Console reaches them with your session. See the
  [AI assistant](../features/ai-assistant.md).
- An agent outside LyEve reaches them over MCP. MCP also describes the builder to the agent
  and gives it the order of steps to build a site. See
  [Connect AI agents through MCP](../features/connect-ai-agents.md#build-a-site-with-an-agent).

Who can call them:

- The sign-in or key belongs to an editor, an admin or a super admin of the tenant. Each
  operation then acts as an editor, whatever role the caller holds.
- The builder is turned on for the tenant. While it is off, every operation answers `403`
  with the code `builder_off`.

Publishing, deleting and archiving have no agent operation, so a person does them in the
builder.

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

### Call them with an API key

A key that calls the agent operations needs the `editor` role or above and these scopes.
[API keys](../features/api-keys.md) shows how to create one.

- `builder:read` for the reads, and `builder:write` for the drafts.
- The content scopes of the builder's content types it reads and changes, such as
  `content:read` and `content:write`.
- To list the presets, the scope to create content as well, such as `content:create` or
  `content:write`.

A key with the `viewer` role is refused with `403` and `Your role cannot use the builder.` A key
that lacks a content scope is refused with `403` and `Your role cannot edit this site.`

With the key in `KEY`, list the tenant's sites:

```bash
curl http://localhost:3002/api/v1/builder/agent/sites \
  -H "X-API-Key: $KEY"
```

A tenant with no site yet answers `200` with an empty list:

```json
{"data":[],"total":0,"limit":50,"offset":0}
```

Each site in `data` carries its `id`, which the other paths take as `{site}`.

### What holds an agent back

| Limit | What happens |
|---|---|
| A field marked **Private** or **No AI** | Left out of every read. A draft that writes a marked field is refused with `403` and the code `field_withheld`. A field named `blocks` covers every page, section and block draft, and `tokens` covers the theme's draft |
| Sites on the free tier | An agent can start a site only while the tenant has none. The second free site stays a person's, so a draft site past that is refused with `402` and `cap_exceeded`, naming `builder.sites`. A license with `builder-pro` lifts it |
| Pages on the free tier | The last free page of a site and the tenant's last free page stay a person's too. An agent's page is refused with `402` and `cap_exceeded` while the site holds 9 pages, naming `builder.site-pages`, or the tenant holds 19, naming `builder.pages`. A license with `builder-pro` lifts it |
| Writes a minute | Each API key, and each person across their sessions, may save as many drafts a minute as **Writes a minute for each connection** allows, `120` by default. Past it the answer is `429` with `Retry-After` |
| Bytes an hour | Each API key, and each person across their sessions, may send 64 MiB of drafts an hour. Past it the answer is `429` with `Retry-After` |
| A change since the read | A save names the revision it read as `base_revision`. When the page, section or theme changed since, the answer is `409`. Read it again and retry |

**Writes a minute for each connection** is on the **Builder settings** tab, as
[Turn the builder on](connect.md#turn-the-builder-on) shows.

Every draft an agent saves is recorded in the [audit log](../features/audit-log.md) as
`builder.agent.draft`, under the site, the page or the section it changed. The entry names the
operation, whether a sign-in or an API key made the call, the person's or the key's id, and the
status the builder answered.

## Related

- [AI assistant](../features/ai-assistant.md): the assistant in LyEve Console and its settings.
- [Connect AI agents through MCP](../features/connect-ai-agents.md): connecting an outside agent.
- [Sites and pages](sites-and-pages.md): presets, pages, sections and the theme.
- [Publish](publishing.md): making a draft live.
