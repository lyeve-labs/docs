---
title: LyEve Console
description: "Learn what LyEve Console does, sign in, find your way around its sidebar, and see what each role can do there."
sidebar:
  order: 1
---

LyEve Console is the browser app your team works in. In it you write and publish content, manage
users and roles, and configure the engine.

The console runs as its own container image, `ghcr.io/lyeve-labs/lyeve-console`, beside the
engine. It signs you in and calls the engine's Admin API for you, so a script can do anything
the console does. Where a task works both ways, the pages under [Features](../features/index.md)
and [How-to guides](../how-to/index.md) show it twice. Pick the **Console** tab or the
**Engine API** tab.

## Signing in

1. Open the console at the address your operator gave you. The **Sign in to your account** form
   opens.
2. Enter your **Email** and **Password**, then choose **Sign in**. The **Dashboard** opens.

If you have no account, ask an administrator to create one.

![The sign-in form, with email, password, a forgotten password link and a sign-in link by email.](../getting-started/images/sign-in.png)

The form can show more than these two fields:

- **Organization (optional)** appears only when the console runs with
  `SIGN_IN_ORGANIZATION=true`. Leave it empty unless your organization's identity provider
  created your account. In that case, enter the short name your administrator gave you.
- **Forgot password?** appears where the instance offers password reset. It emails you a
  single-use link. See [Password reset](../features/password-reset.md).
- **Email me a sign-in link** appears where the instance offers sign-in by email. It signs you in
  without a password. See [Magic link sign-in](../features/magic-link-sign-in.md).
- A **Sign in with** button appears for each identity provider your instance is set up for.
  See [Sign-in options](../integrations/oauth-sso.md).
- After several failed attempts, the form can ask you to complete a captcha. **Sign in** stays
  disabled until you do.

A wrong email or password reads "Incorrect email or password. After several failed attempts,
sign-in pauses for a while." Stop and check before you retry. After too many attempts, the form
can say that sign-in is paused, with the minutes to wait when it knows them. Your password is not
checked until then, so retrying does not help. Where the form offers a password reset, you can
reset your password while you wait.

A new install has no accounts yet. Its console opens the **Set up LyEve** page instead. That page
asks for the setup token and creates the first super admin.
[Installation](../getting-started/installation.md) says where the setup token comes from.

## Finding your way

![The dashboard: what needs attention, counts of content types, entries, failed jobs, logged errors and failing webhooks, the license, and recent changes.](../getting-started/images/dashboard.png)

The **Dashboard** opens after you sign in. It shows what needs attention, current counts and
recent changes. The **6h**, **24h** and **7d** buttons set the time window it covers.

The daily work sits at the top of the sidebar, never inside a collapsed group:

| Sidebar | What you do there |
|---|---|
| **Content** | Browse collections, then write, publish and restore entries |
| **Schema builder** | Define content types and their fields, preview a change and apply it |
| **Flows** | Build custom API endpoints and automations on a canvas |
| **Reviews** | Send entries through an editorial review before they publish |
| **Media library** | Upload, describe, publish and find files |
| **Search** | Find entries across collections |

Below them, the other screens sit in groups. Each group answers one question:

| Group | What it holds |
|---|---|
| **Delivery** | How content leaves the instance: API access, the API reference, GraphQL, releases, experiments and webhooks |
| **Access** | Who may act and as what: users, API keys, admin tokens, permissions and sign-in providers |
| **Operations** | What keeps the instance running: scheduled jobs, the features that run (**Plugins**), AI, tenants, quotas and costs |
| **Insight** | What already happened: the audit log, content activity, data export and imports, observability, logs and API analytics |
| **Settings** | Configuration you set once: email, the license, security, rate limits, storage, locales and privacy |

The sidebar lists a screen only while the feature behind it runs for your tenant. It also lists
a screen only for the roles that may open it. A screen you open anyway says why it is
unavailable:

- **Turned off for this tenant** means a super admin can turn the feature back on for you.
- **Not included in your license** means the license does not cover the feature. An admin or a
  super admin gets a **View the license** link. Anyone else is told to ask a super admin.
- A limit that is full states the limit.

Open the account menu with your email address at the right of the header. It holds:

- **Account and appearance**, for your email, your roles and the color scheme.
- **Two-factor authentication** and **Trusted devices**, where those features run.
- **Documentation**, which opens these pages.
- **Support**, where your license provides a support link.
- **Sign out**.

A super admin also sees the database status in the header. It reads **Database synced** when no
schema migration is waiting. Otherwise it shows how many are pending, and choosing it lists them.

**What's new**, the megaphone button in the header, lists what shipped in each engine and
console release, newest first. Each change links to its documentation, and **All releases**
opens the full changelog. A dot marks the button until you open a release you have not seen.
The notes ship inside the console, so reading them contacts no server. A console with a custom
brand shows no **What's new**.

On a phone, **What's new** moves into the account menu, and its dot shows on your avatar. The
theme is then set under **Account and appearance**.

If the engine cannot end your session, **Sign out** says so and keeps you signed in. Choose
**Try again** to retry. The console signs you out once the engine ends the session or answers
that it had already ended.

## What each role can do

The console shows each person the screens their role may open. Three roles have built-in
meaning:

| Role | In the console |
|---|---|
| `super_admin` | Every screen, in every tenant: users and their roles, permissions, sign-in providers, tenants, the license and every setting |
| `admin` | Runs one tenant: content, the schema builder, media, search, flows and reviews, most **Delivery** screens, its own admin tokens, the tenant's quotas, costs and AI, most **Insight** screens, and its own settings such as customization, captcha and rate limits |
| `editor` | The dashboard, the content types without changing them, the flows and reviews they may see, and **API access**. The console lists **Content** for admins only, so an editor writes entries through the Content API |

A role you define yourself sees the same screens as an `editor`. It reaches content only
through the [access rules](../features/access-rules.md) written for it.
[Users, roles and permissions](../guides/user/roles-and-permissions.md) says how to create
accounts and change a role.

## Where to go next

- [User guide](../guides/user/index.md): the shortest path to the jobs an editor or
  administrator does in the console.
- [Creating and editing content](../guides/user/content-editing.md) and
  [Drafts, publishing and revisions](../guides/user/drafts-and-publishing.md).
- [Run the engine and the console together](../getting-started/engine-and-console.md): start
  both on your computer and tour every screen.
- [Features](../features/index.md): every feature, whether it is free, and where it lives in
  the console.
