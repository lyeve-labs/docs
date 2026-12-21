---
title: Create sites and pages
description: "Make a site in LyEve Builder, add and translate its pages, share sections between pages, set the theme and stylesheet, and fill in site settings."
sidebar:
  order: 3
---

LyEve Builder keeps each site in your engine as a set of entries: the site, its pages, its
shared sections and its theme. This page walks each task and says the rules a save follows.
Every task here is done in the builder app. LyEve Console does not edit sites or pages.

The builder signs every call with its [connection](connect.md), so you may do here what your role
may do. A role that may not change a site's pages is refused with "Your role cannot edit this
site. Ask a super admin for the editor role."

## Create a site

Open **Sites** in the builder. The list shows every site of the tenant with these columns:

- **Site**: the name, and the production address under it once you set one.
- **Source**: **Starter** or **Connected**, from how the site was started.
- **Preview**: **OK** when the last connection check reached the site's preview, **No reply**
  when it did not, and **Not checked** before the first check. **No reply** links to
  **Site settings**.
- **Pages**: how many pages the site holds.
- **Published**: when the site was last published, or **Not yet**.

Type in **Search sites by name or address** to find a site. The switch beside it narrows the list
to **All**, **Starter**, **Connected** or **Needs work**. **Needs work** lists each site whose
connection check has not passed yet.

To create a site:

1. On **Sites**, choose **New site**. The **New site** drawer opens.
2. Enter a **Name**. An empty name is refused with "Enter a name."
3. Under **How do you want to start?**, choose one:
   - **Start from the starter**: a ready-made site whose words and images you change. A
     developer puts the starter online once.
   - **Connect your own site**: your developer registers your components in a site you
     already run, and connects its preview route. See
     [Draw builder pages in your own site](connect-your-own-site.md).
4. For the starter, choose what to **Start with**: **Blank site**, which has no pages yet, or a
   preset. To find a preset, type in **Search presets** or choose a **Category** chip. Each chip
   shows how many presets it holds.
5. A preset you choose shows its home page and what it creates, such as "4 pages and 2 sections,
   with sample menu items", with the title of each page.
6. Choose **Create**.

![The New site drawer with Start from the starter chosen and the preset gallery](images/builder-sites-and-pages-new-site.png)

How you see that it worked:

- A blank site or a connected site opens on **Site settings**, ready for its addresses.
- A site from a preset opens on **Pages**, with a note such as "Created Lantern Bay Press from
  the Translator preset: 4 pages and 2 sections, all drafts."
- **Sites** lists the new site with **Pages** at its count and **Published** at **Not yet**.

### Presets

A preset is a sample site: its pages, shared sections and a theme, created together. The builder
offers 40 presets in ten categories, such as Blog, Shop, Portfolio and Restaurants. Every page a
preset creates is a draft. On the free tier, a preset needs room for one more site and for all of
its pages, or nothing is created. When the tenant lacks room, the drawer says so before you choose
**Create**. See
[what is free](index.md#what-is-free).

### Sample entries

Some presets have pages that list entries, such as a restaurant's menu items, a portfolio's
projects or a conference's team members. Such a preset also makes the content types those lists
read, and fills them with sample entries. Each entry carries a picture and the picture's alt
text. Where the preset has an entry page, each entry gets a page of its own, such as a
portfolio's `/work/[slug]`.

After the create, **Pages** shows a note that names what was added, such as "Added 3 sample
projects." The sample content types are open for public delivery and their entries are
published. Anyone can read them through the delivery routes while the site's pages are still
drafts. Each type also joins the [Open to the builder](content.md#open-it-to-the-builder) list.

A preset adds sample entries only when all of these hold:

- **The site is not a draft the assistant proposed.** A site the assistant starts shows fixed
  examples in place of each list.
- **An admin or a super admin approved the connection.** Any other connection gets the same
  pages with fixed examples in place of each list.
- **Open to the builder has room.** The list holds at most 50 content types. A type that does
  not fit is left out, and its lists show fixed examples.
- **The tenant has no content type of that name.** A type of your own that fits the pages is
  used as it is, and no sample entries are written into it. It fits when it is open for public
  delivery, holds every field the pages show and has a unique text field for each entry page's
  address. A type of that name that does not fit refuses the whole create with "This preset
  needs a content type that your tenant already has in another form. Choose another preset."

To remove the samples:

1. Open the site's **Pages**. The **Get this site ready** card shows the step **Replace the
   sample entries**, with how many sample entries are still unchanged.
2. Choose **Delete sample entries**. Only a connection that an admin or a super admin approved
   sees this button.
3. Confirm in the dialog. It deletes every sample entry nobody has edited, and edited entries
   stay. You cannot undo it.

You can also edit or replace the entries in LyEve Console, like any other entries.

### Delete a site

A site can be deleted only once it holds no pages and no sections. Otherwise the builder answers
"This site still has pages or sections. Archive it instead." Builder 0.10.0 has no button that
archives or deletes a site.

## Get this site ready

**Pages** opens with the **Get this site ready** card. It shows until the connection check passes,
something is published and no sample entry is left unchanged. It counts the steps done, such as
"2 of 7 done", and opens the first step still to do. The steps a site shows depend on how it
started:

| Step | Done when |
|---|---|
| **Deploy the starter** | A developer has put the starter online and the site has a production address. See [Put a builder site online](put-a-site-online.md). |
| **Fill in Preview address** | **Site settings** holds the site's preview address. |
| **Check the connection** | The builder reached the site's preview. |
| **Create a page** | The site holds a page. |
| **Set up forms** | Every form on the site's pages can take messages. A site with forms shows this step. |
| **Replace the sample text and images** | You choose **Mark as done**, or every page the preset made has been saved since. A site from a preset shows this step. |
| **Replace the sample entries** | No sample entry is left unchanged. A preset with sample entries shows this step. |
| **Publish** | Something on the site is published. |

An open step says what is missing and links to the screen that fixes it, such as
**Open Site settings**.

## Add a page

Each page has a title and a path. To add one:

1. Open the site's **Pages** and choose **New page**.
2. Enter a **Title**. The builder suggests a **Path** from it, such as `/opening-hours` for
   "Opening hours". Change the path if you want another one.
3. Under **Start from**, choose **Blank** or a template. **Privacy policy** and
   **Cookie policy** start the page from a draft policy text, with a note that it is not legal
   advice. A template fills an empty title and path, such as "Privacy policy" at `/privacy`.
4. Choose **Create**. The page opens in the editor.

The engine checks the path when you choose **Create**. A refused path is named on the field,
such as "A path cannot hold two slashes in a row." The editor draws a page only once the site has
a preview address. Until then it shows "This site has no preview address yet, so the page cannot
be drawn. Add it in Site settings."

How you see that it worked: back on **Pages**, the list shows the page with the status **Draft**.

### Find a page

The **Pages** list shows **Title**, **Path**, **Status**, **Locale** and **Edited** for each page.
Choose a title to open the page in the editor.

- **Search title or path** narrows the list as you type.
- **Status** narrows it to **All**, **Draft**, **Changed since publish**, **Published** or
  **Archived**.
- **Folders** groups the pages by the first part of their path. A page at `/es-es/about` is in
  the folder `/es-es`. Choose a folder to list only its pages.

### Row actions

Each row has a menu, **Actions for** followed by the page title. It offers the actions that fit
the page:

| Action | What it does |
|---|---|
| **Duplicate** | Opens the drawer with "Copy of" and the title, and the path with `-copy` added. **Create** makes the copy. |
| **Add a translation** | Opens the drawer for a translation of the page. See [Translate a page](#translate-a-page). Only a page in the site's default locale offers it. |
| **Archive** | A draft is archived at once, and the notice offers **Undo**. A live page asks first, because visitors stop seeing it after the site's next deploy. |
| **Restore** | Brings an archived page back as a draft. The notice reads "Contact restored as a draft. Publish it to show it to visitors again." with **Undo**. |
| **Delete** | Asks "Delete About?", then deletes the page and its draft. It cannot be undone. Only a draft or an archived page offers it. |

A published page cannot be deleted: archive it first.

### Paths

The builder adds a leading slash to a path and drops a trailing one. The path is unique in its
site. A path follows these rules:

- It is at most 255 bytes long.
- It holds no percent sign, question mark, hash, backslash or invisible character.
- It holds no `..`, no part that is only `.`, and no two slashes in a row.
- It is not a path the site serves itself: `/_image`, or a path under `/__lyeve/`, `/_astro/`
  or `/_next/`.

A path that breaks a rule is refused with a message that names the rule. A path another page of
the site uses is refused with "Another page of this site already uses this path."

### Drafts and limits

A page keeps a draft apart from its live version. Saving changes the draft only, so what
visitors see changes when you [publish](publishing.md). **Discard draft** takes the page back to
what is live.

A page holds at most 1,000 KB (1,024,000 bytes), and each rich text value in it at most 256 KB
(262,144 bytes). A save past the page limit is refused with the page's size, such as "This page
is 1.1 MB. A page can be at most 1,000 KB." A rich text value past its limit is refused on its
field with "This text is over 256 KB." A refused save names each field the page format refused,
at most 50 of them.

### Search title and description

Every page has a **Search title** and a **Search description** in **Page settings**. A search
title holds up to 255 characters, and a description up to 500. Each is kept on one line, so a
line break you type becomes a space. A longer value is refused with "Enter a search title of 255
characters or fewer." or "Enter a search description of 500 characters or fewer."

Under the search title, a hint reads "Leave it empty to show the page title in search results
and the browser tab." Under the description, it reads "Shown under the title in search results."
On an [entry page](content.md#give-each-entry-a-page), the title and the description can each
come from a field of the entry instead.

### Versions

A version is a saved copy of a page's draft. The builder keeps versions only while
[content history](../features/content-history.md) covers the builder's drafts. Their content
type is named `lyeve_builder_drafts`. An admin or a super admin turns it on once for the tenant:

<div class="paths">
<div data-path="console">

1. Open **Settings** and choose **Content history**.
2. Under **History**, set **Keep versions for** to **All types**.
3. Choose **Save**. A notice reads "Content history settings saved."

</div>
<div data-path="api">

Send `history_mode` as `selected`, with `lyeve_builder_drafts` in `schemas`. The list replaces
the one stored, so name every content type that already keeps history as well. Here
`landing_page` stands for those types.

```bash
curl -X PUT http://localhost:3001/api/admin/content/history/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"history_mode": "selected", "schemas": ["landing_page", "lyeve_builder_drafts"]}'
```

The answer is `200` with the stored settings, the types in alphabetical order. It is shortened
here:

```json
{"settings":{"history_mode":"selected","schemas":["landing_page","lyeve_builder_drafts"],"keep_days":0,"keep_versions":0,"activity_enabled":true},"locked":[],"env":{"history":"console","activity":"console"}}
```

`locked` names each setting the server's environment fixes, which the console cannot change.

</div>
</div>

From then on, every save of a page's draft is kept as a version. In the page editor, choose
**History** to open **Page history**. There you can save the draft as a named version with
**Save version**, see each version with **What changed**, and bring one back with **Restore**.
Without the `content-pro` feature, versions older than 30 days are hidden. The panel names how
many are hidden and says "This engine's license does not include versions older than 30 days."

## Translate a page

A site has a default locale, the language its pages are written in first. A translation is a
copy of a page or section in the default locale, made once for each other locale. It keeps a
link to the page or section it came from.

To translate a page:

1. On **Pages**, open the row menu of a page in the default locale and choose
   **Add a translation**.
2. Enter the **Locale**, such as `es-ES` or `de`. The builder suggests a path with the locale in
   front, such as `/es-es/about` for `/about`. An empty locale is refused with "Enter a locale,
   such as es-ES."
3. Change the **Title** to the translated title.
4. Choose **Create**. The translation opens in the editor with the page's blocks.

How you see that it worked: **Pages** lists the translation with its locale, such as `es-ES`, and
**Folders** shows a folder for its path, such as `/es-es`. A translation's row menu offers no
**Add a translation**.

## Make a shared section

A section is a part you place on many pages, such as a header or a footer. Changing it changes
every page that places it, once you publish. Editing a section needs the canvas, so the site
needs a preview address.

To save a block as a section:

1. Open a page in the editor and select a block at the top level of the page.
2. Open the **Sections** tab in the editor's side panel.
3. Choose **Save selection as a shared section**.
4. Enter a **Section name** and choose **Save as a shared section**. An empty name is refused
   with "Name the section."

The block on the page becomes the section. The **Sections** tab lists it, and **Insert** places
it on another page. A section cannot hold another section.

### Edit and publish a section

The site's **Sections** screen lists every section with its **Status** and how many pages use
it, such as "Used on 4 pages". Search by name with **Search sections**, or narrow the list with
**Status**. Choose **Open** on a row to edit the section. From the editor's **Sections** tab,
**Edit** opens it too.

The section editor offers these controls:

- **Rename** opens **Rename section**. Change the **Name** and choose **Save**. A notice reads
  "Section renamed."
- **Pages** shows how many pages use the section. It opens **Pages that use this section**,
  which marks each page **Live** or **Only in a draft**.
- **Publish** asks first. The dialog names what changes, such as "Publishing changes 3 live
  pages." A page that places the section only in a draft changes when that page is published.
  After the publish, the notice reads "Section published. The site rebuilds now."

A section that is still a draft goes live when you publish it, or when a page that uses it is
published.

### Delete a section

A section that pages still place cannot be deleted. The builder answers "One page places this
section. Remove it from that page, then delete the section." or, for more pages, "4 pages place
this section. Remove it from them, then delete the section." Builder 0.10.0 has no button that
archives or deletes a section.

## Set the theme

Each site has one theme: the colors, fonts and spacing it draws with. A site from a preset starts
with the preset's theme. A blank site has a theme once the site's developer adds one to the site
and deploys it. Until then **Theme** reads "This site has no theme to edit yet".

Open **Theme** in the site's navigation. The preview beside the controls draws the site's home
page, so it needs a preview address and a page. Each change saves as a draft a moment after you
make it.

| Control | What it sets |
|---|---|
| **Colors**, with **Light** and **Dark** | Each color of the light or the dark palette. Each line shows its contrast ratio, such as "10.9 to 1 on Background", and **Button label** shows its ratio on **Brand**. |
| **Fonts** | The **Headings** and **Body** font, from the fonts the site serves. |
| **Spacing** | **Compact**, **Default** or **Roomy**. |
| **Radius** | **None**, **Small**, **Medium** or **Large** corners. |
| **Motion** | **None**, **Subtle** or **Lively**: the entrance a block placed directly on a page plays when it first appears. A block that sets its own **Entrance** keeps it. Visitors who ask for reduced motion see none. |
| **Heading size** | **Compact**, **Default**, **Large** or **Extra large**. |
| **Site classes** | Named styles several blocks can take at once. Enter a **New class name** and choose **Add class**. Each class sets **Space below**, **Padding**, **Background**, **Width**, **Alignment**, **Entrance** and **Hover**. A block takes a class in its **Style** tab. |

A theme that was never published goes live with the first page you publish. After that, a theme
change goes live only from **Publish theme** on this screen, because it changes every page. Above
the controls, the screen says whether the live site draws the theme, such as "The live site does
not draw this theme yet."

How you see that it worked: after **Publish theme**, the notice reads "The theme is published.",
or "The theme and the stylesheet are published." when the stylesheet had a draft too.

## Upload a stylesheet

A site can carry one stylesheet of your own, for the published pages. Uploading one needs a role
that may change the site's theme.

1. Open **Stylesheet** in the site's navigation. **Current stylesheet** shows the **Draft** and
   the **Live** version, each with its size and upload time, or **None uploaded** and
   **Not published**.
2. Under **Stylesheet to upload**, choose a file or drop it on the field.
3. The builder uploads it as the draft, and the notice reads, for example, "good.css uploaded as
   the draft."

How you see that it worked: **Draft** shows the file's size and time, such as "90 bytes, Dec 21,
21:46". Below it, a line reads "Your draft goes live when you publish the site from Changes." with
**Open Changes**. The draft goes live with **Publish all** on **Changes**, and publishing the theme
publishes it too.

The engine checks each file before it keeps it:

- One `.css` file of at most 64 KB. It replaces the draft.
- UTF-8 text that reads as CSS.
- Only the at-rules `@media`, `@supports`, `@container`, `@keyframes` and `@font-face`.
- At most 2,000 rules, at most 16 `@font-face` rules, and nesting at most 16 levels deep.
- An address in `url()` is the public path of a published file of your media library, with no
  host, query or fragment. A stylesheet points at no more than 100 files.
- A selector reads only the attributes `lang`, `dir`, `href`, `rel`, `target`, `type`, `role`,
  `name`, `for` and `aria-*`.

A refused file is not kept. The builder names each line it refused, such as "Line 1 uses
@import, which a stylesheet cannot use. Use only @media, @supports, @container, @keyframes and
@font-face."

## Site settings

Open **Site settings** in the site's navigation. The cards below set how the published site
presents itself. Each change shows after the site's next build. Choose **Save** at the foot of the
screen, and a notice reads "Settings saved." The **Site**, **Preview**, **Release** and
**Renderer** cards are in [Put a builder site online](put-a-site-online.md). **Deploy** is in
[Rebuild a static site](publishing.md#rebuild-a-static-site), and **Content** is in
[Choose it for the site](content.md#choose-it-for-the-site).

### Search

| Field | What it does |
|---|---|
| **Block all AI crawlers** | Ticks every crawler below. Search engines still show the site in their results. |
| **Blocked AI crawlers** | The crawlers the site's `robots.txt` turns away: GPTBot, ClaudeBot, Google-Extended, CCBot and PerplexityBot. Every crawler may read the site until you block it. Blocking Google-Extended does not remove the site from Google Search. |
| **Publish llms.txt** | On by default. AI tools read it at `/llms.txt`. It lists only the pages search engines may index. |
| **llms.txt summary** | Up to 500 characters. Leave it empty to use the home page's search description. |
| **Google Search Console verification** | Paste the HTML tag from Google Search Console, or only its code. Up to 100 letters, digits, hyphens and underscores. |
| **Bing Webmaster Tools verification** | Paste the HTML tag from Bing Webmaster Tools, or only its code: 32 digits and letters from A to F. |

When you paste a whole tag, the field says "You pasted the whole tag, so only its code is kept." A
code in the wrong form is refused on its field, such as "Enter the code from the tag: 32 digits
and letters from A to F."

### Icon and sharing

| Field | What it does |
|---|---|
| **Site icon** | Browsers and phones show it beside the site name. **Choose icon** picks an image from the site's images, and **Clear icon** removes it. Use a square image of at least 512 by 512 pixels. |
| **Default social image** | Shown when someone shares a link to a page that has no social image of its own. **Choose image** picks one, or enter an **Image address** and its **Alternative text**. |
| **Short name** | Phones show it under the site's icon. Leave it empty to use the site's name. |
| **Organization name** | Search engines may show it as the publisher of the site. Leave it empty for a personal site. |
| **Profile links** | The organization's pages on other sites, such as its LinkedIn page. **Add profile link** needs an organization name first. Each link starts with `https://`. |

The site icon needs the media library on the engine.

### Privacy

Only an admin or a super admin can change a site's privacy settings.

| Field | What it does |
|---|---|
| **Count visitors** | The published site loads the providers you choose, once a visitor accepts in the consent popup. |
| **Analytics providers** | Choose up to 2 of Google Analytics, Plausible Analytics, Fathom Analytics and Umami. Each says whether it sets cookies on the visitor's device. |
| Provider ID and server | Each provider asks for its ID, such as a Google Analytics measurement ID that starts with `G-` or the domain the site is added under in Plausible. A server field takes the https address of your own server, or stays empty. |
| **Consent popup** | **Message**, **Accept button**, **Reject button** and **Choose button**. Leave a field empty to use the default words. |
| **Cookie policy page** | The page the consent popup links to. Until a cookie policy page is published and chosen, the card says so. |

To start a cookie policy page, add a page from the **Cookie policy** template. See
[Add a page](#add-a-page).

## Free ceiling

Without the `builder-pro` feature, a tenant keeps 2 sites, 10 pages in each site and 20 pages
in all. Moving a page to another site leaves the tenant's total as it was. A move into a site
that already holds 10 pages is refused like a create there. Archived pages and drafts count
until they are deleted. A create that meets a ceiling shows **Upgrade to Builder Pro**.
[What is free](index.md#what-is-free) lists the refusal each ceiling answers.

## Related

- [Publish](publishing.md): make a draft live and rebuild the site.
- [Put a builder site online](put-a-site-online.md): deploy the starter and set its addresses.
- [Connect the builder](connect.md): who may approve a connection, and for how long.
- [The builder's screens](the-builder-screens.md): every control on every screen.
