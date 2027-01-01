---
title: The builder's screens
description: "Look up every screen of LyEve Builder and what each button, field and prompt on it does, from connecting an engine to History."
sidebar:
  order: 11
covers:
  console: ["/admin"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, up to 2 sites and 20 pages per tenant. More sites and pages need a license with the `builder-pro` feature. See [pricing](https://lyeve.com/pricing/).

This page lists every screen of LyEve Builder 0.10.0 and every control on it. Use it to look up
a button you see. The task pages walk each job step by step, and each section below links to
the one that does.

The builder runs at `https://builder.lyeve.com`. It signs every call with its
[connection](connect.md), and that connection acts with the role of the person who approved it.
So you may do in the builder what that role may do. A role that may not change a page, section,
theme or site sees the screen without its edit controls, and a notice names the role it needs.

## The frame around each screen

Once a site is open, a sidebar lists the site's screens: **Sites**, **Pages**, **Sections**,
**Theme**, **Stylesheet**, **Changes**, **History** and **Site settings**. The header holds the
controls below on every screen.

| Control | What it does | Who can use it |
|---|---|---|
| **Assistant** | Opens the assistant panel beside the screen. See [Build with the assistant](assistant.md). | Shown once a site is open |
| Save status | Reads **Saving**, then **Saved** with the time, or **Not saved** when a save failed. | Everyone |
| Screen icon | Switches the builder itself between light, dark and the system's choice. | Everyone |
| Engine menu | Shows the engine's name and address. It offers **Switch engine** with each other engine this browser connected, **Connect another engine** and **Disconnect**. | Everyone |

## Connect your engine

The start page at `/`. Anyone can open it. It shows the engines this browser connected, and a
form to connect another one. [Connect the builder](connect.md) walks the whole connection, both
in the builder and in LyEve Console.

![The code card after Connect: the code, the key fingerprint, three steps, Open LyEve Console and the countdown "The code expires in 9:59"](images/builder-the-builder-screens-connect.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Engine address** | The address your site reads its content from, such as `https://api.acme.com`. It can differ from the address of LyEve Console. | Everyone |
| **Connect** | Makes a key in this browser, sends it to the engine and shows the code card. | Everyone |
| **Code**, **Key** | The code to type in LyEve Console, and the key's fingerprint to compare there. The code expires after 10 minutes. | Everyone |
| **Open LyEve Console** | Opens **Builder connections** in the console with the approval drawer open. | Everyone |
| **Cancel** | Stops waiting for the approval and goes back to the address field. | Everyone |
| **Get a new code**, **Start again** | Start a new request after **Code expired** or **Connection declined**. | Everyone |
| **Use another engine** | Goes back to the address field. | Everyone |
| **Connected in this browser** | Lists each engine this browser holds a key for, as **Connected**, **Waiting for approval**, **Expired**, **Revoked in LyEve Console** or **Key missing in this browser**. | Everyone |
| **Open** | Opens the sites of that engine. | A connected engine |
| **Actions for** an engine | Offers **Connect again** for an engine that stopped working, and **Disconnect**. | Everyone |
| **Disconnect** | Asks "Disconnect default?" and says "This browser deletes its key. Your pages stay in your engine." The engine ends the connection. | Everyone |

While the card waits, it reads "Waiting for approval. The code expires in 9:59." Once someone
approves the code, the builder says "Connected to default." and opens **Sites**.

### When a connection fails

The builder names what went wrong above the address field. Each message and its fix:

| Message | What to do |
|---|---|
| "Enter your engine's address." | Type the address before you choose **Connect**. |
| "Enter an address such as https://cms.example.com." | Type a whole address with its scheme. |
| "Enter the address without a ? or #, such as https://cms.example.com." | Leave out the `?` or `#` and what follows it. |
| "Enter the address without a user name or password." | Leave out the user name and the password. |
| "Could not reach your engine from this browser." | Check that the address uses HTTPS with a valid certificate, that the engine runs, and that this network reaches it. |
| "Your engine was reached, but it does not allow the builder's address yet." | Add `https://builder.lyeve.com` to the engine's allowed origins, restart the engine, then try again. |
| "Your browser has not let this page reach an engine on your computer or your local network." | Allow the local network permission for the builder's site in your browser, then try again. |
| "Use HTTPS, or run the engine on this computer while you develop." | Serve the engine over HTTPS. Only `localhost` may use plain HTTP. |
| "This address is a web page, not an engine." | Enter the engine's address, not the address of your site or the console. |
| "This address does not serve the builder." | Ask a super admin whether the engine includes the builder. |
| "The builder is turned off for this engine." | Ask an admin to turn it on. See [Turn the builder on](connect.md#turn-the-builder-on). |
| "The builder is not available to this tenant." | Ask a super admin to make the builder available to the tenant. |
| "A sign-in page stands in front of this address, so your engine cannot be reached." | Let requests to `/api/v1/builder` through your sign-in proxy. |
| "A proxy in front of this engine changes request paths, so the builder's requests are refused." | Pass `/api/v1/builder` through unchanged. |
| "This engine is newer than this builder." | Choose **Reload** to get the newest builder. |
| "Too many connection requests from this network." | Wait the seconds the message names, then connect again. |
| "This browser cannot store the builder's key." | Update the browser, then connect again. |

When the engine is older than the builder, the builder says the engine needs a newer version
and names the contract it needs. Update the engine, then connect again.

## Sites

**Sites** lists the engine's sites. Any connection can open it.

![Sites with two sites behind the New site drawer, which shows Name, How do you want to start?, the preset search, the Category chips and the first presets](images/builder-the-builder-screens-sites.png)

| Control | What it does | Who can use it |
|---|---|---|
| **New site** | Opens the **New site** drawer. | Editor role |
| **Search sites by name or address** | Narrows the list as you type. | Everyone |
| **Source** | Narrows the list to **All**, **Starter**, **Connected** or **Needs work**. **Needs work** lists each site whose connection check has not passed yet. | Everyone |
| **Site**, **Source**, **Preview**, **Pages**, **Published** | The columns. **Preview** reads **OK**, **No reply** or **Not checked**. **Published** reads the date of the last publish, or **Not yet**. A site's name opens its pages. | Everyone |
| **Clear filters** | Shown when no site matches. It clears the search and the source. | Everyone |
| **Name** | The new site's name, in the drawer. | Editor role |
| **How do you want to start?** | **Start from the starter** or **Connect your own site**. | Editor role |
| **Start with** | **Blank site** or a preset, for a starter site. Each preset says what it creates, such as "4 pages and 2 sections". | Editor role |
| **Search presets**, **Category** | Narrow the presets. Each category chip shows how many presets it holds. | Editor role |
| **Create**, **Cancel** | Create the site, or close the drawer. | Editor role |

To create a site, see [Create a site](sites-and-pages.md#create-a-site). For your own site, see
[Draw builder pages in your own site](connect-your-own-site.md).

## Pages

**Pages** lists the site's pages. It opens with the **Get this site ready** card until the site's
connection check passes, a page is published and no sample entry is left.

![Pages of Tidewell Radio Workshop: the Get this site ready card at 5 of 7 done with Check the connection open, the Folders tree, and six pages that read Archived, Changed since publish, Published and Draft](images/builder-the-builder-screens-pages.png)

| Control | What it does | Who can use it |
|---|---|---|
| **New page** | Opens the **New page** drawer: **Title**, **Path**, **Start from** with **Blank**, **Privacy policy** and **Cookie policy**, then **Create** or **Cancel**. | Editor role |
| **Get this site ready** | Counts the steps done, such as "5 of 7 done", and opens the first step to do. Each open step links to the screen that fixes it, such as **Open Site settings**. | Everyone |
| **Mark as done** | Marks the step **Replace the sample text and images** done. | Editor role |
| **Delete sample entries** | Asks first, then deletes every sample entry nobody edited. | A connection an admin or super admin approved |
| **Search title or path** | Narrows the list as you type. | Everyone |
| **Status** | Narrows the list to **All**, **Draft**, **Changed since publish**, **Published** or **Archived**. | Everyone |
| **Folders** | Lists the first part of each path, such as `/es-es`. Choose one to list only its pages. | Everyone |
| **Title**, **Path**, **Status**, **Locale**, **Edited** | The columns. A title opens the page editor. | Everyone |
| **Actions for** a page | Offers what fits the page: **Duplicate**, **Add a translation**, **Archive**, **Restore** and **Delete**. | Editor role |
| **Open Site settings** | Shown when the site's preview does not answer. Pages still list, but they cannot be edited until the preview is back. | Everyone |

[Get this site ready](sites-and-pages.md#get-this-site-ready) lists when each step is done.
[Add a page](sites-and-pages.md#add-a-page), [Row actions](sites-and-pages.md#row-actions) and
[Translate a page](sites-and-pages.md#translate-a-page) walk the drawer and the row menu.

## Page editor

Choose a page's title on **Pages** to open it. The editor draws the page through the site's
preview route, so it needs the site's **Preview address** in **Site settings**. Without one it
says "This site has no preview address yet, so the page cannot be drawn." The editor also needs
a window at least 1,024 pixels wide.

![The page editor on the home page of Tidewell Radio Workshop: the toolbar, the Layers tab with Card grid selected, the canvas with the card grid outlined, and the Style tab of Properties](images/builder-the-builder-screens-editor.png)

### The toolbar

| Control | What it does | Who can use it |
|---|---|---|
| Back arrow | Goes back to **Pages**. Beside it are the page's title, its path and its state. | Everyone |
| **Width** | Draws the canvas at **Full width**, **Desktop**, **Tablet** or **Mobile**. A dot marks each width where the selected block has its own style. | Everyone |
| **Light**, **Dark** | Draws the canvas in the theme's light or dark palette. Shown when the theme has a dark palette. | Everyone |
| **Undo**, **Redo** | Undo or redo the last change. The keys are Ctrl+Z and Ctrl+Shift+Z, or Cmd on a Mac. | Editor role |
| Keyboard icon | Opens **Keyboard shortcuts**, which lists the keys for the page, the selected block and text. | Everyone |
| **Compare** | Opens **Compare with the live version**. It lists what the draft changed. **Discard draft** takes the page back to its published version, and **Close** closes it. Shown on a page that reads **Changed since publish**. | Everyone |
| **Page settings** | Opens the page's **Path**, **Content type**, **Path segment**, **Search title**, **Search description**, **Canonical address**, **Social image** and **Hide this page from search engines**, with **Cancel** and **Save**. | Editor role |
| **History** | Opens **Page history**: **Version name**, **Save version**, each saved version with **Restore**, and **Show older versions**. | Everyone |
| **Save version** | Keeps the draft as a version. The key is Ctrl+S or Cmd+S. | Editor role |
| **Preview** | Opens the page's preview in a new tab. | Everyone |
| **Publish** | Publishes this page. When the page still holds a template's placeholder, it asks "Publish with placeholders left?" first, with **Publish anyway** and **Keep editing**. | Editor role |

After a publish, the editor says "Published." When the theme or the stylesheet also had a
draft, it says "The page, the theme and the stylesheet are published." A page's versions need
content history on the builder's drafts. Until then **Page history** says "Versions are off for
site pages on this engine". [Versions](sites-and-pages.md#versions) shows how to turn them on.

### The panels

| Control | What it does | Who can use it |
|---|---|---|
| **Blocks** | Lists the blocks the site's build reports. **Search blocks** finds one. Drag a block onto the canvas or choose it to place it. | Editor role |
| **Layers** | Shows the page as a tree of blocks. Choose a row to select its block. | Everyone |
| **Sections** | Lists the site's shared sections with **Insert** and **Edit**. **Save selection as a shared section** turns the selected block into a section. | Editor role |
| Canvas | Choose a block to select it. A bar under it moves it up or down, duplicates it or deletes it. | Editor role |
| **Properties** | Shows the selected block's settings in tabs: **Content** for its words, links and images, **Style** for its look, and **Variants** where the block has some. | Editor role |
| **Style** tab | **Space below**, **Padding**, **Background**, **Width**, **Alignment**, **Hide on** the current width, **Site class**, **Entrance**, **Hover** and **Class names**. A value set at one width reaches every narrower width that has none of its own. | Editor role |

[Style a block with class names](../features/builder.md#style-a-block-with-class-names) covers **Site class** and **Class
names**. [Show content entries](content.md) covers lists of entries on a page.

### Prompts the editor shows

| Prompt | What it means | Choices |
|---|---|---|
| "Changes from 22:44 on this page were not saved. Restore them?" | This browser kept changes that never reached the engine. | **Restore** or **Discard** |
| "Someone else saved this page. Your last change is not saved." | Another person saved the page after you opened it. | **Load their version** or **Save mine on top** |
| "This page is open in another tab." | Only one tab edits a page at a time. | Edit it there, or close that tab |
| "Editing a page needs a wider window" | The window is narrower than 1,024 pixels. | **Back to pages** |

### The assistant

**Assistant** in the header opens a panel on any screen of an open site. It reads the site and
proposes drafts of sites, pages, sections, blocks and the theme. Type in **Message** and choose
**Send**. **Stop** ends a reply. Each proposal offers **Apply** or **Reject**, and several offer
**Apply all**. **New conversation** starts again. Nothing changes until you apply it, and nothing
is published. [Build with the assistant](assistant.md) walks it.

## Preview

**Preview** in the editor opens `Preview of` the page's title in a new tab. It draws the draft
through the site's preview route, without the editing panels.

| Control | What it does | Who can use it |
|---|---|---|
| **Width** | Draws the page at **Desktop**, **Tablet** or **Mobile** width. | Everyone |
| **Fit**, **100%** | Shrinks the page to fit the window, or shows it at its real size. | Everyone |

## Sections

**Sections** lists the site's shared sections, such as a header and a footer. Any connection can
open it.

| Control | What it does | Who can use it |
|---|---|---|
| **Search sections** | Narrows the list by name. | Everyone |
| **Status** | Narrows the list to **All**, **Draft**, **Changed since publish**, **Published** or **Archived**. | Everyone |
| **Name**, **Status**, **Pages** | The columns. **Pages** reads how many pages place the section, such as "Used on 4 pages". | Everyone |
| **Open** | Opens the section editor. | Everyone |
| **Open Pages** | Shown when the site has no section yet. A section starts as a block you save as a shared section. | Everyone |
| **Clear filters** | Shown when no section matches. | Everyone |

## Section editor

The section editor draws the section on the site's home page, so it needs a preview address
and a page.

| Control | What it does | Who can use it |
|---|---|---|
| **Back to sections** | Goes back to where you opened the editor, or to the page you came from. | Everyone |
| **Width**, **Undo**, **Redo** | Work as in the page editor. | Editor role |
| **Used on** | Opens **Pages that use this section**. Each page reads **Live** or **Only in a draft**. | Everyone |
| **Rename** | Opens **Rename section** with **Name**, **Save** and **Cancel**. The notice reads "Section renamed." | Editor role |
| **Publish** | Asks first, naming how many live pages change. After it, the notice reads "Section published. The site rebuilds now." | Editor role |

[Edit and publish a section](sites-and-pages.md#edit-and-publish-a-section) walks these.

## Theme

**Theme** sets the colors, fonts and spacing the whole site draws with. The preview beside the
controls draws the site's home page. Each change saves as a draft a moment after you make it.

![Theme with the light palette: Muted text reads 3.4 to 1 on Background and 3.0 on Surface, each marked Large text only, beside the preview of the home page](images/builder-the-builder-screens-theme.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Publish theme** | Publishes the theme, and the stylesheet when it has a draft. The line beside it says whether the live site draws the theme. | Editor role |
| **Light**, **Dark** | Switch the colors between the light and the dark palette. | Everyone |
| **Colors** | **Brand**, **Accent**, **Text**, **Muted text**, **Background**, **Surface** and **Border**. **Text**, **Muted text** and **Brand** show their contrast ratio on **Background** and **Surface**, and **Brand** also as a **Button label**. A ratio below 4.5 to 1 reads **Large text only**, and one below 3 to 1 reads **Fails**. | Editor role |
| **Fonts** | The **Headings** font and the **Body** font, from the fonts the site serves. | Editor role |
| **Spacing** | **Compact**, **Default** or **Roomy**. | Editor role |
| **Radius** | **None**, **Small**, **Medium** or **Large** corners. | Editor role |
| **Motion** | **None**, **Subtle** or **Lively**: the entrance a block placed on a page plays. | Editor role |
| **Heading size** | **Compact**, **Default**, **Large** or **Extra large**. | Editor role |
| **Site classes** | Named styles several blocks can take. Enter a **New class name** and choose **Add class**. Each class sets **Space below**, **Padding**, **Background**, **Width**, **Alignment**, **Entrance** and **Hover**, and **Set per width** sets a value for one width. **Delete class** removes it. | Editor role |
| Preview widths | **Desktop**, **Tablet** or **Mobile**, and **Fit** or **100%**. | Everyone |
| **Load the newer theme**, **Restore**, **Discard** | Answer a theme someone else saved, or changes this browser kept. | Editor role |

[Set the theme](sites-and-pages.md#set-the-theme) says when a theme change goes live.

## Stylesheet

**Stylesheet** holds one CSS file of your own for the published pages.

![Stylesheet with a draft of 68 bytes uploaded at 16:38, Live reading Not published, and Open Changes](images/builder-the-builder-screens-stylesheet.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Current stylesheet** | Shows the **Draft** and the **Live** version with each size and upload time, or **None uploaded** and **Not published**. | Everyone |
| **Stylesheet to upload** | Takes one `.css` file of up to 64 KB, chosen or dropped. It replaces the draft. | A role that may change themes |
| **Open Changes** | Opens **Changes**, where **Publish all** makes the draft live. | Everyone |

The engine checks each file. A refused file is not kept, and the builder names each line it
refused, such as "Line 1 uses @import, which a stylesheet cannot use." A role that may not
change themes reads "Ask a super admin to let your role change themes on the Permissions screen
of LyEve Console." [Upload a stylesheet](sites-and-pages.md#upload-a-stylesheet) lists every
rule.

## Site settings

**Site settings** sets the site's addresses and how the published site presents itself. One
**Save** at the foot of the cards saves them, and the notice reads "Settings saved." The deploy
hook saves on its own, with **Save hook**.

![Site settings of a starter site: the Site card with its production address, the Search, Icon and sharing, Privacy, Content and Preview cards, the Release card, and the Deploy card with a deploy hook saved for example.com](images/builder-the-builder-screens-settings.png)

| Card | Controls | Who can use it |
|---|---|---|
| **Site** | **Name**, **Production address**, and the site's theme with **Open Theme**. The builder reads the production address after a publish to show when the site serves it. | Editor role |
| **Search** | **Block all AI crawlers**, **Blocked AI crawlers**, **Publish llms.txt**, **llms.txt summary**, **Google Search Console verification** and **Bing Webmaster Tools verification**. | Editor role |
| **Icon and sharing** | **Site icon** with **Choose icon** and **Clear icon**, **Default social image**, **Short name**, **Organization name** and **Profile links**. | Editor role |
| **Privacy** | **Count visitors**, the analytics providers with their IDs, and the consent popup's words and cookie policy page. | Admin or super admin |
| **Content** | **Content types**: which types opened to the builder this site's pages may show. | Editor role |
| **Preview** | **Preview address**, **Allowed origin** and **Rotate preview key**. Rotating asks first, because every open preview stops. | Editor role for **Rotate preview key**. **Preview address** and **Allowed origin** change only when an admin or a super admin approved your connection to the engine |
| **Release** | For a starter site: download the published site from **Open History**. | Editor role |
| **Renderer** | For a connected site: **React** or **Astro**, and the **Install line** to copy. | Editor role |
| **Deploy** | **Deploy hook** with **Save hook**, **Test hook** and **Delete hook**. **Content type**, **Event** and **Field filter** are the values for a webhook instead, with **Open Webhooks in LyEve Console**. | Editor role |
| **Forms** | Says whether the site's forms can take messages, with **Set up forms** and **Open LyEve Console**. | Editor role |

When someone else saved the settings after you opened them, the builder says so and offers
**Load their version** or **Save mine on top**. Each card has its task page:

- [Site settings](sites-and-pages.md#site-settings) covers **Search**, **Icon and sharing** and
  **Privacy**.
- [Put a builder site online](put-a-site-online.md) covers **Site**, **Preview** and **Release**.
- [Draw builder pages in your own site](connect-your-own-site.md) covers **Renderer**.
- [Rebuild a static site](publishing.md#rebuild-a-static-site) covers **Deploy**.
- [Choose it for the site](content.md#choose-it-for-the-site) covers **Content**.
- [What your site needs](forms.md#what-your-site-needs) covers **Forms**.

## Changes

**Changes** lists each page, section, theme and stylesheet change that waits to publish.

![Changes with four rows, Stylesheet, Kit list, Projects and About, and the drawer for Kit list showing the sentence it removed and the one it added](images/builder-the-builder-screens-changes.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Publish all** | Publishes every row. It asks first when a page still holds a template's placeholder. The notice reads, for example, "4 changes published. The site rebuilds now." | A role that may change each kind it publishes |
| **Name**, **Type**, **Status** | The columns. **Type** reads **Page**, **Section**, **Theme** or **Stylesheet**. **Status** reads **Draft** or **Changed since publish**. | Everyone |
| **Show changes** | Opens a drawer that compares the draft with what the site serves, with **Close** and **Open editor**. | Everyone |
| **Publish again** | Shown after a publish that did not finish, or after someone changed the site while it published. | Editor role |
| **Try again** | Reads the list again after a failed read. | Everyone |

[Publish your changes](publishing.md#publish-your-changes) walks a publish and what it checks
first.

## History

**History** lists each publish and unpublish of the site, newest first, 50 to a page.

![History with three publishes marked Complete, the Download site button, and Who reading [redacted-email] where PII masking hides addresses](images/builder-the-builder-screens-history.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Download site** | Draws every published page in this browser and saves the site as a zip of files for a static host. | Everyone, once the site is published |
| **When**, **Who**, **Action**, **What changed**, **Status** | The columns. **Action** reads **Publish** or **Unpublish**. **What changed** names up to three pages, then counts the rest, the sections and the theme. | Everyone |
| **Status** | **Complete**, or **Partly applied** when one item of the publish could not be written. Publish again from **Changes** to finish it. | Everyone |
| Pages | Move to older actions. | Everyone |

[See past publishes](publishing.md#see-past-publishes) and
[Download the site](publishing.md#download-the-site) walk these.

## The free ceilings

Without a license that grants `builder-pro`, a tenant keeps 2 sites, 10 pages in one site and 20
pages in all. A create past a ceiling is refused, and the drawer or the screen shows a notice
in place of the new site or page. The notice names the ceiling with its numbers, such as "The
free tier allows 2 sites, and this tenant has 2. Delete a site to start another, or upgrade to
add more."

| Control | What it does | Who can use it |
|---|---|---|
| **Upgrade to Builder Pro** | Opens the pricing page the engine names in its refusal. | Everyone |
| **Open LyEve Console** | Opens the console, where an owner adds a license. | Everyone |

The **New site** drawer also warns before **Create** when a preset needs more pages than the
tenant has room for. It reads, for example, "Translator needs 4 pages, and this tenant has room
for 2 more on the free tier." The engine answers such a create with `402` and `cap_exceeded`.
[What is free](index.md#what-is-free) lists each ceiling and the answer it gives.

## Related

- [Connect the builder](connect.md): turn the builder on, approve a connection and end one.
- [Create sites and pages](sites-and-pages.md): every task on Sites, Pages, Sections, Theme,
  Stylesheet and Site settings.
- [Publish a builder site](publishing.md): Changes, History and the deploy hook.
- [Put a builder site online](put-a-site-online.md): deploy the starter and set its addresses.
