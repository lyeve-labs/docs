---
title: Customization and custom pages
description: Every control on the Brand, Menu, Dashboard and Pages tabs, the page editor and a custom page, with what each one does and who can use it.
sidebar:
  order: 32
covers:
  console: ["/admin/settings/customization", "/admin/settings/customization/menu", "/admin/settings/customization/dashboard", "/admin/settings/customization/pages", "/admin/settings/customization/pages/[slug]", "/admin/pages/[slug]"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `multitenant-customization` feature. See [pricing](https://lyeve.com/pricing/).

Customization makes the console a tenant's own. It sets the name and colors,
shapes the menu, builds the dashboard and adds pages of the tenant's own.
Every change applies to the tenant you are signed in to, and to no other.

Open it from **Settings** > **Customization**. An admin and a super admin see
that entry. An editor or a viewer does not, and the screens refuse them.
Without the license feature, the entry is hidden, and each tab shows **Not
included in your license** in place of its controls. The page header carries
a **Beta** badge.

Four tabs sit under the title:

| Tab | What it changes |
|---|---|
| **Brand** | The name, accent color, welcome line, logo and tab icon |
| **Menu** | Entries hidden from the menu, entries pinned at its top, and links of your own |
| **Dashboard** | The widgets on the dashboard, and a page shown above them |
| **Pages** | Pages of your own, each with its own menu entry |

To walk each task from start to end, see [Brand the console per
tenant](../features/tenants.md#brand-the-console-per-tenant). The
[Customize the console](../tutorial/customize-the-console.md) lesson walks
them on a sample install.

## Brand

**Settings** > **Customization**, the **Brand** tab. Admin and super admin.

![The Brand tab with the name Lantern Studio, an amber accent color with its contrast preview, a welcome line, and a logo in the Logo card.](images/console-customization-brand.png)

The tab holds three cards, each with its own **Save**:

- **Brand** holds **Name**, **Accent color** and **Welcome line**. The name
  replaces the product name in the sidebar, on the sign-in pages and in every
  tab title. It takes up to 60 characters. The welcome line shows at the top
  of the dashboard and takes up to 280 characters.
- **Logo** shows in the sidebar and on the sign-in pages. Without one, they
  show the product mark.
- **Tab icon** shows in browser tabs, on the sign-in pages too. Without one,
  tabs show the product icon.

Under **Accent color**, a preview shows the color on the dark and the light
theme, each with its contrast ratio, such as **Dark theme, 4.6:1**. A color
too faint to read is adjusted per theme, and the hint says how. For
`#B45309` it reads **This color is hard to read as chosen, so it is darkened
to #a94e08 on the light theme and lightened to #c3753a on the dark theme.**

A logo or a tab icon is a PNG, JPEG or WebP file of up to 500 KB. An uploaded
file goes into the media library under the folder `/branding` and is
published there. An image at an address on another site is copied into the
media library when you save it.

| Control | What it does | Who can use it |
|---|---|---|
| **Brand**, **Menu**, **Dashboard**, **Pages** | Switch between the four tabs. | Admin, super admin |
| **Name** | The tenant's name in the sidebar, the sign-in pages and tab titles. Empty shows the product name. | Admin, super admin |
| **Accent color** | The color of buttons, links and highlights, written `#RRGGBB`. | Admin, super admin |
| **Welcome line** | A line at the top of the dashboard. | Admin, super admin |
| **Save** (Brand card) | Saves the name, color and welcome line. The page says **Brand saved. Every page of this tenant's console now uses it.** | Admin, super admin |
| **Upload a file** | Takes a file from your computer, by the dialog or a drop. It uploads, publishes and uses it at once. | Admin, super admin |
| **Choose from the library** | Opens **Choose a file**, the media library's images. The one you pick is used at once. | Admin, super admin |
| **Or use an address** | An `https` address, or the address of a published media library file. | Admin, super admin |
| **Save** (Logo or Tab icon card) | Saves the address in **Or use an address**. | Admin, super admin |
| **Remove the logo**, **Remove the icon** | Clears the image, so the product mark or icon comes back. Shown while an image is set. | Admin, super admin |

## Menu

**Settings** > **Customization**, the **Menu** tab. Admin and super admin.

![The Menu tab with Delivery: Experiments hidden, Media library pinned, and a Studio wiki link seen by editors. The sidebar shows the Pinned and Links groups.](images/console-customization-menu.png)

The **Menu** card picks entries from the menu as you see it, each named with
its section, such as **Delivery: Experiments**. Both lists take a search.

- A hidden entry leaves the menu for everyone in the tenant. The page behind
  it keeps its own access rules, so a reader whose role allows it can still
  open its address.
- A pinned entry also shows in a **Pinned** group at the top of the menu. A
  hidden entry cannot be pinned.

The **Links** card lists your own menu entries. They show in a **Links**
group, below the first entries of the menu. Each row shows the label, the
address and the roles that see it. An address that leaves the console shows
an outside-link icon. A link limited to roles shows only to those roles, and
a super admin sees every link.

| Control | What it does | Who can use it |
|---|---|---|
| **Hidden** | Entries to take out of the menu. | Admin, super admin |
| **Pinned** | Entries to repeat at the top of the menu. | Admin, super admin |
| **Save** | Saves both lists. The page says **Menu saved.** | Admin, super admin |
| **New link** | Opens the **New link** drawer. | Admin, super admin |
| **Label** (drawer) | The name in the menu. Required. | Admin, super admin |
| **Address** (drawer) | An `https` address, or a console path that starts with `/admin/`, such as `/admin/media`. Anything else reads **An https URL or a path starting /admin/**. | Admin, super admin |
| **Seen by** (drawer) | **viewer**, **editor** or **admin**. Leave all clear for everyone. | Admin, super admin |
| **Create**, **Cancel** (drawer) | Add the link to the menu, or close the drawer. | Admin, super admin |
| **Delete** a link | The trash can, named for the link. Asks **Delete Studio wiki?** for a link named **Studio wiki**, then removes it for everyone. | Admin, super admin |

To walk it, see [Shape the menu](../features/tenants.md#shape-the-menu).

## Dashboard

**Settings** > **Customization**, the **Dashboard** tab. Admin and super
admin.

![The Dashboard tab with three widgets, Text, Latest entries and Links, the Add a widget list, and a preview as an editor.](images/console-customization-dashboard.png)

A line at the top says which dashboard the tenant uses. It reads **This
tenant uses the stock dashboard.** until a layout is saved. After a save it
reads like **This tenant uses its own dashboard of 3 widgets, saved
2026-12-21 21:01 UTC.**

**Page above the dashboard** picks one of the tenant's pages to show at the
top of the dashboard. It shows once the tenant has a page. Until then the tab
says to create one under **Pages** first.

Under **Widgets**, each widget is a card numbered in order, such as **1.
Text**. Every card has **Heading**, **Width** and **Seen by**, then the
fields of its kind:

| Widget | What it shows | Its own fields |
|---|---|---|
| **Entry counts** | Entries per content type, and how many changed each day over two weeks | **Content types**, up to 12 |
| **Latest entries** | The entries changed most recently | **Content type**, **Status**, **Entries** (1 to 20) |
| **Status breakdown** | How many entries are published, draft and archived | **Content type** |
| **Recent activity** | The latest audit log entries | **Entries** (1 to 20) |
| **Media usage** | Files in the media library, the space they take, and their kinds | None |
| **API usage** | Requests, failures and latency, with requests per hour | **Window**: **6h**, **24h** or **7d** |
| **Links** | A list of links | **Label** and **Address** per link, **Add link**, **Remove link 1** |
| **Text** | A note in Markdown | **Text**, **Style** (**Plain**, **Brand**, **Neutral**, **Success**, **Warning** or **Danger**) |

**Latest entries**, **Status breakdown**, **Recent activity**, **Media usage**
and **API usage** show data only to an admin or a super admin. A new one
starts with **Seen by** set to **admin**. An editor or a viewer sees **Could
not load** in its place. A widget's kind shows in **Add a widget** only when
the instance runs the feature behind it.

**Preview** draws the layout as one role sees it, before you save it. The
numbers use your own access. A widget limited to other roles drops out of
the preview.

| Control | What it does | Who can use it |
|---|---|---|
| **View dashboard** | Opens the dashboard. | Admin, super admin |
| **Page above the dashboard** | **None**, or one of the tenant's pages. | Admin, super admin |
| **Save** (page above) | Saves the choice. The page says **Dashboard page saved.** | Admin, super admin |
| **Start from the stock layout** | Fills the list with widgets close to the stock dashboard. Shown while the list is empty. | Admin, super admin |
| **Add entry counts** to **Add text** | Add a widget of that kind at the end. A dashboard holds up to 24. | Admin, super admin |
| **Move widget 1 up**, **Move widget 1 down** | The arrows on each card, numbered for it. Move the widget one place. | Admin, super admin |
| **Remove widget 1** | The trash can on each card, numbered for it. Takes the widget out of the list. | Admin, super admin |
| **Heading** | The widget's title. Empty uses the kind's own title. | Admin, super admin |
| **Width** | **A third**, **Half** or **Full width** of a row. | Admin, super admin |
| **Seen by** | **viewer**, **editor** or **admin**. Leave all clear for everyone. | Admin, super admin |
| **Save** | Saves the layout. The page says **Dashboard saved. Everyone in this tenant now sees the widgets their role allows.** | Admin, super admin |
| **Reset to the stock dashboard** | Asks **Reset the dashboard?**, then deletes the layout. Shown once a layout is saved. | Admin, super admin |
| **viewer**, **editor**, **admin** | Pick the role to preview as. | Admin, super admin |
| **Preview** | Draws the unsaved layout for that role. | Admin, super admin |

Moves, removals and field changes stay in the browser until you choose
**Save**. Leaving the tab with unsaved edits asks first.

To walk it, see [Build the dashboard per
role](../features/tenants.md#build-the-dashboard-per-role). The
[dashboard](dashboard.md#a-tenants-own-dashboard) page says what each reader
sees once it is saved.

## Pages

**Settings** > **Customization**, the **Pages** tab. Admin and super admin.

![The Pages tab with two pages: Studio handbook with a Dashboard badge, seen by everyone, and Weekend rota, seen by editors. Each row has Edit and Delete.](images/console-customization-pages.png)

The table lists the tenant's pages under **Page**, **Seen by** and
**Actions**. The title opens the page. **Seen by** reads **Everyone** when
the page has no roles. A **Dashboard** badge marks the page shown above the
dashboard. A tenant holds up to 50 pages.

| Control | What it does | Who can use it |
|---|---|---|
| **New page** | Opens the **New page** drawer. The empty list shows it too. | Admin, super admin |
| **Title** (drawer) | The page's title and its menu entry. Required. | Admin, super admin |
| **Address** (drawer) | The end of the page's address, after `/admin/pages/`. It fills in from the title, such as `studio-handbook` for **Studio handbook**. Lowercase letters, digits and hyphens. | Admin, super admin |
| **Seen by** (drawer) | **viewer**, **editor** or **admin**. Leave all clear for everyone in the tenant. | Admin, super admin |
| **Create**, **Cancel** (drawer) | Create the page and open its editor, or close the drawer. An address in use reads **A page already uses** and the address. | Admin, super admin |
| **Edit** a page | The pencil, named for the page. Opens the page editor. | Admin, super admin |
| **Delete** a page | The trash can, named for the page. Asks **Delete Weekend rota?** for that page. It removes the menu entry, and the dashboard stops showing it. | Admin, super admin |

## The page editor

**Settings** > **Customization** > **Pages**, then **Edit** on a page. The
title is the page's own. Admin and super admin.

![The editor of the Weekend rota page, seen by editors, with a text block and a content list block of drafts, the Add a block buttons, Save and Delete page.](images/console-customization-page-editor.png)

The **Page** card holds **Title**, **Seen by** and **Description**. The
description shows under the title. Each block below is a card numbered in
order, such as **1. Text**. A page holds up to 40 blocks.

| Block | What it shows | Its fields |
|---|---|---|
| **Text** | Markdown: headings, lists, links, bold, italic and code | **Heading**, **Text** (required) |
| **Callout** | A colored box with a short text | **Heading**, **Text** (required), **Tone** (**Brand**, **Neutral**, **Success**, **Warning** or **Danger**) |
| **Content list** | The latest entries of one content type, each a link to the entry | **Heading**, **Content type**, **Status**, **Entries** (1 to 50) |
| **Counts** | How many entries each content type holds | **Heading**, **Content types to count** (1 to 12) |
| **Links** | A list of links | **Heading**, **Label** and **Address** per link, **Add link** |

A link's address is an `https` address or a console path that starts with
`/admin/`.

| Control | What it does | Who can use it |
|---|---|---|
| **Customization** | The back link. Returns to the **Pages** tab. | Admin, super admin |
| **View page** | Opens the page as readers see it. | Admin, super admin |
| **Title**, **Seen by**, **Description** | The page's header and who sees it. | Admin, super admin |
| **Move block 1 up**, **Move block 1 down** | The arrows on each card, numbered for it. Move the block one place. | Admin, super admin |
| **Remove block 1** | The trash can on each card, numbered for it. Takes the block out. | Admin, super admin |
| **Add text**, **Add callout**, **Add content list**, **Add counts**, **Add links** | Add a block of that kind at the end. | Admin, super admin |
| **Add link**, **Remove link 1** | Add a row to a **Links** block, or take the numbered row out. | Admin, super admin |
| **Save** | Saves the whole page. The page says **Page saved.** | Admin, super admin |
| **Delete page** | Asks **Delete** with the page's title, then deletes it and returns to **Pages**. | Admin, super admin |

The engine checks every block when you save. A refused save names the first
problem, such as **block 2: a stats block counts from 1 to 12 content
types**. On console 0.35.0 a refused save also clears the blocks added since
the last save, so fill each block before you choose **Save**.

### Edit a page

Edit a page as an admin of its tenant. For the API, put that admin's token in
`TOKEN`.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Customization** > **Pages**.
2. Choose the pencil on **Weekend rota**.
3. Choose **Add callout**. Type `Swap a shift by Thursday.` in **Text**.
4. Choose **Save**. The page says **Page saved.**
5. Choose **View page**. The callout shows below the other blocks.

</div>
<div data-path="api">

A `PUT` replaces the whole page, so start from the page as stored:

```bash
curl http://localhost:3001/api/admin/customization/pages/weekend-rota \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `title`, `description`, `roles`, `position` and `blocks`.
Add the new block to the end of `blocks` and send the page back. Keep
`position` as you read it, because it sets the page's place in the menu. Here
the page held one text block before:

```bash
curl -X PUT http://localhost:3001/api/admin/customization/pages/weekend-rota \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Weekend rota", "description": "", "roles": ["editor"], "position": 1, "blocks": [{"type": "markdown", "body": "Saturday: Ana. Sunday: Bo."}, {"type": "callout", "body": "Swap a shift by Thursday.", "tone": "brand"}]}'
```

The answer is `200` with the stored page. A block the engine refuses answers
`422` and names it:

```json
{"code": "http_422", "error": "block 1: a links block needs at least one link"}
```

</div>
</div>

![A callout is added to the Weekend rota page and saved, and the page opens with the callout under its other blocks.](./media/customization-edit-page.mp4)

To create a page and show it above the dashboard, see [Add a page and open
it above the dashboard](../features/tenants.md#add-a-page-and-open-it-above-the-dashboard).

## A custom page

A tenant's page opens at `/admin/pages/` and its address, such as
`/admin/pages/studio-handbook`. Its menu entry sits in a **Pages** group,
below the first entries of the menu.

![The Studio handbook page as an admin sees it: the title, its description, Edit page, a Friday deadline callout, a Published lately list of posts and a Tools list of links.](images/console-customization-page-view.png)

The page shows its title, its description and its blocks in order:

- A **Content list** block lists entries with their status and date. Each
  title opens the entry. Without a heading it reads **Latest in** and the
  content type, such as **Latest in post**.
- A **Counts** block shows one number per content type.
- A **Links** block opens an outside address in a new tab.

Each block reads with the viewer's own access, so it never shows an entry the
viewer could not open. A page with no blocks says **This page has no blocks
yet**.

Who sees a page:

- A page with no roles shows to everyone in the tenant.
- A page limited to roles shows in the menu only to those roles. Anyone else
  who opens its address gets **This page does not exist.**
- An admin and a super admin see every page.

| Control | What it does | Who can use it |
|---|---|---|
| **Edit page** | Opens the page editor. The empty page shows it too. | Admin, super admin |
| An entry's title | Opens the entry. | Anyone who sees the page |
| A link | Opens its address. An outside address opens in a new tab. | Anyone who sees the page |

## Limits

| What | Limit |
|---|---|
| Name | 60 characters |
| Welcome line | 280 characters |
| Logo, tab icon | PNG, JPEG or WebP, 500 KB |
| Widgets on the dashboard | 24 |
| Pages per tenant | 50 |
| Blocks per page | 40 |
| Links in the menu, in one block or in one widget | 30 |
| Entries in a content list block | 50 |
| Entries in a widget | 20 |
| Content types in a counts block or widget | 12 |

Past a limit the engine refuses the save. It answers like **a dashboard
holds at most 24 widgets** or **a tenant has at most 50 pages**.
