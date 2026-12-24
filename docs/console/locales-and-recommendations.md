---
title: Locales and recommendations
description: Every control on the console's Locales and Recommendations screens, what each one does and which role can use it.
sidebar:
  order: 14
covers:
  console: ["/admin/settings/localization", "/admin/settings/recommendations"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Locales** is **included free** on every install, with two locales per tenant, your default
> locale included. More locales need a license with the `localization-pro` feature.
> **Recommendations** **requires** a license with the `recommendations` feature. See
> [pricing](https://lyeve.com/pricing/).

**Locales** sets the languages of a tenant's content. **Recommendations** shows what your
readers are offered next and how to ask for it from your application. Both screens sit in the
sidebar under **Settings**, and on the **Settings** page under **Tenant**.

The sidebar and the **Settings** page list both screens to a super admin only. An admin can
still open each one by its address:

| Screen | Super admin | Admin |
|---|---|---|
| **Locales** | Every control | Every control. Open `/admin/settings/localization`, or choose **Locales** on an entry's **Translations** card. |
| **Recommendations** | Every control | Opens `/admin/settings/recommendations`. **Recompute** is not shown, and **What one reader would see** holds a notice in place of the form. |

An editor or a viewer cannot use either screen.

## Locales

**Settings** > **Locales**. A super admin finds it in the menu. An admin opens it by address.

![The Locales screen. Default locale holds en. Enabled locales shows en (default), de, fr, it, pt and es. The fallback chain lists de, es and pt, each with up and down arrows and a remove button. Append a locale and Append sit below it, and Save is at the bottom.](images/console-locales-and-recommendations-locales.png)

The screen carries a **Beta** badge. It holds three cards and a **Save** button:

- **Default locale** is the language your source fields are written in. A reader who asks for
  no language gets this one.
- **Enabled locales** lists the languages editors translate into. Each one adds a tab to every
  entry's **Translations** card. The default locale's tag reads `(default)` and has no remove
  button, because the default is always enabled.
- **Fallback chain** is the order a read tries when the translation it asked for is missing.
  After the chain comes the default locale, which is the source fields.

A read for `pt-BR` tries `pt-BR`, then `pt`, then the chain, then the default. So the chain
never needs a language for its own regions. With the chain in the picture, a reader who asks
for `pt` and finds no Portuguese gets Spanish, then English.

Nothing here is stored until you choose **Save**. Leave the page before that, and the stored
settings stay as they were.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the **Settings** page. | Admin, super admin |
| **Default locale** | The source language's tag, such as `en`. On **Save**, the console adds it to the enabled locales if it is missing. An empty field is refused before anything is sent. | Admin, super admin |
| **Add locale** (field) | A language tag to enable, such as `fr` or `pt-BR`. Press Enter to add it. | Admin, super admin |
| **Add locale** (button) | Adds the tag to **Enabled locales**. A tag already there is ignored. | Admin, super admin |
| Remove on a tag (**x**) | Takes the locale off **Enabled locales** and out of the chain. | Admin, super admin |
| **Move** up and down (arrows) | Moves a locale one place in the chain. The first has no up, and the last has no down. | Admin, super admin |
| **Remove from the chain** (**x**) | Takes a locale out of the chain. It stays enabled. | Admin, super admin |
| **Append a locale** | Picks an enabled locale that is not in the chain yet. Type to filter. The default locale is never offered, because it always comes last. With nothing left to offer, it is turned off. | Admin, super admin |
| **Append** | Adds the pick to the end of the chain. | Admin, super admin |
| **Save** | Stores all three settings, and **Locales saved.** appears. A tag that is not a language tag is refused, such as `"French" is not a locale code.` | Admin, super admin. Past two locales, a license with `localization-pro`. |

Without `localization-pro`, a save that would add a third locale shows **No more locales** and
**You're using 2 of 2 locales.** Nothing is saved. A tenant that already holds more keeps them
all and can still save changes that add none.

To walk the task and read content in a locale, see
[Set your locales](../features/localization.md#set-your-locales) and
[Read content in a locale](../features/localization.md#read-content-in-a-locale).

## Recommendations

**Settings** > **Recommendations**. A super admin finds it in the menu. An admin opens it by
address and sees less, as the table at the top of this page shows.

![The Recommendations screen after Generate. Trending now lists two trips with their score and views. Below it, Find a reader and User id are empty again, a line reads 1 entry for the reader's email, and the table shows one entry id with the Why badge Similar to something they read and a score of 1.000.](images/console-locales-and-recommendations-reader.png)

The screen reads from the top down:

- **Trending now** lists the entries with the most activity this week, as the last recompute
  ranked them. Each row shows the title and slug, the **Score** and the **Views**. An entry
  that is not published shows only its id. Before any recompute, it reads **No trending entries
  yet**.
- **What one reader would see** builds one reader's feed now, with the same computation that
  reader gets. After **Generate**, a line counts the entries for the reader, such as **1 entry
  for** and their email, and both fields clear. The table shows each entry's id, a **Why**
  badge and a **Score** to three decimals. The badge reads **Similar to something they read** or **People like them read
  it**. An empty feed reads **No recommendations for this reader**: they have read nothing yet,
  or nothing is close enough to rank.
- **The split** shows how readers divide between recommendations and a random control arm:
  **Readers assigned**, **Getting recommendations** and **Control arm, random**. Until a reader
  is in a group, it reads **No readers assigned yet**. **Generate** assigns no one.
- **Wire it into your application** lists the four calls your front end makes.
- **What recommendations do** explains the weights and the three lists. It says the lists are
  not live: new activity counts only after a recompute.

When one arm holds less than 10 percent of the readers, a warning reads **The two arms are far
apart.** Either the control arm is too small to measure against, or many readers get random
content.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the **Settings** page. | Admin, super admin |
| **Recompute** | Recomputes which entries are similar and what is trending, at once and with no confirmation. A green notice reports the counts and the time taken. If one is already running, the screen says so and starts none. | Super admin |
| **Find a reader** | Search by email among the first 200 accounts. Picking one fills **User id**. | Super admin |
| **User id** | The id of the reader whose feed to build. Paste the id of an account past the first 200 from the **Users** page. | Super admin |
| **Generate** | Builds and shows that reader's feed. An empty field reads **Enter a user id.** A value that is not an id is refused before anything is sent. | Super admin |
| **Copy the calls** | Copies the four calls, each with a comment line above it. | Admin, super admin |

The lists change only when someone recomputes. There is no schedule, so recompute after a
batch of activity. To do it from your own tooling, see
[Recompute scores](../features/recommendations.md#recompute-scores).

To wire the calls into your front end, see
[Wire it into your application](../features/recommendations.md#wire-it-into-your-application).
To read the split, see
[Show recommendations to half your readers](../features/recommendations.md#show-recommendations-to-half-your-readers).
