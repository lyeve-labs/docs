---
title: LyEve Console
description: "Sign in to LyEve Console, find your way around its sidebar, and look up every screen: where it sits, who opens it and what license it needs."
sidebar:
  order: 0
covers:
  console: ["/admin/ai/providers", "/admin/ai/providers/[id]", "/admin/ai/prompts", "/admin/ai/prompts/[use_case]", "/admin/ai/prices", "/admin/ai/settings", "/admin/ai/transcripts", "/admin/ai/transcripts/[id]", "/admin/settings/mcp", "/admin/admin-tokens", "/admin/api-access", "/admin/api-keys", "/admin/api-labs", "/admin/api-labs/graphql", "/admin/api-labs/grpc", "/admin/api-labs/streams", "/admin/api-reference", "/admin/settings/graphql", "/admin/settings/graphql/persisted", "/admin/settings/grpc", "/admin/settings/rate-limits", "/admin/settings/rate-limits/live", "/admin/settings/rate-limits/tenant", "/admin/settings/rate-limits/tenant/refusals", "/admin/settings/connected-editors", "/admin/settings/connected-editors/builder", "/admin/pages/[slug]", "/admin/content", "/admin/content-activity", "/admin/content/[schema]", "/admin/content/[schema]/[id]", "/admin/content/[schema]/new", "/admin/imports", "/admin/imports/templates", "/admin/media", "/admin/schema", "/admin/settings/content-history", "/admin/settings/storage", "/admin/flows", "/admin/flows/[id]", "/admin/flows/datasources", "/admin/flows/variables", "/admin/jobs", "/admin/events", "/admin/realtime", "/admin/settings/message-broker", "/admin/webhooks", "/admin/webhooks/incoming", "/admin/logs", "/admin/logs/alerts", "/admin/audit-log", "/admin/audit-log/retention", "/admin/audit-log/sinks", "/admin/analytics", "/admin/analytics-destinations", "/admin/experiments", "/admin/experiments/[id]", "/admin/observability", "/admin/observability/goroutines", "/admin/observability/log-tail", "/admin/observability/profiler", "/admin/observability/profiler/memory", "/admin/observability/profiler/capture", "/admin/observability/queries", "/admin/observability/telemetry", "/admin/observability/telemetry/export", "/admin/observability/synthetic", "/admin/observability/errors", "/admin/observability/errors/alerts", "/admin/observability/cache", "/admin/observability/cache/rules", "/admin/observability/cache/stored", "/admin/observability/captures", "/admin/observability/captures/rules", "/admin/observability/captures/sets", "/admin/observability/idempotency", "/admin/plugins", "/admin/plugins/[name]", "/admin/settings/config-sync", "/admin/settings/configuration", "/admin/settings/customization", "/admin/settings/customization/menu", "/admin/settings/customization/dashboard", "/admin/settings/customization/pages", "/admin/settings/customization/pages/[slug]", "/admin/settings/email", "/admin/settings/email/templates", "/admin/settings/email/triggers", "/admin/settings/license", "/admin/data-export", "/admin/releases", "/admin/releases/[id]", "/admin/reviews", "/admin/reviews/definitions", "/admin/search", "/admin/search/settings", "/admin/search/synonyms", "/admin/settings/localization", "/admin/settings/recommendations", "/", "/admin", "/admin/settings", "/admin/settings/account", "/admin/settings/captcha", "/admin/settings/devices", "/admin/settings/mfa", "/admin/settings/security", "/admin/settings/sign-in", "/auth/magic-link/verify", "/forgot-password", "/login", "/login/magic-link", "/logout", "/reset-password", "/setup", "/admin/device", "/admin/gdpr", "/admin/settings/oauth", "/admin/settings/permissions", "/admin/settings/pii", "/admin/settings/pii/reads", "/admin/settings/privacy", "/admin/settings/residency", "/admin/settings/saml", "/admin/settings/scim", "/admin/tenants", "/admin/tenants/[id]", "/admin/tenants/costs", "/admin/tenants/costs/budgets", "/admin/tenants/costs/prices", "/admin/tenants/usage", "/admin/users"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

LyEve Console is the browser app your team works in. In it you write and
publish content, manage users and roles, and configure the engine.

The console runs as its own container image,
`ghcr.io/lyeve-labs/lyeve-console`, beside the engine. It signs you in and
calls the engine's Admin API for you, so a script can do anything the console
does. Where a task works both ways, the pages under
[Features](../features/index.md) and [How-to guides](../how-to/index.md) show
it twice. Pick the **Console** tab or the **Engine API** tab.

This page is the map. It shows how to sign in and how the sidebar is built.
Then [Every screen](#every-screen) lists each console screen with its menu
path, its address, who can open it and the license it needs. Each row links
the reference page that lists the screen's controls, and the guide that walks
its tasks.

## Sign in

1. Open the console at the address your operator gave you. The **Sign in to
   your account** form opens.
2. Enter your **Email** and **Password**, then choose **Sign in**. The
   **Dashboard** opens.

If you have no account, ask an administrator to create one.

![The sign-in form, with email, password, a forgotten password link and a sign-in link by email.](../getting-started/images/sign-in.png)

The form can also offer **Forgot password?**, **Email me a sign-in link** and
a **Sign in with** button for each identity provider. After several failed
attempts it asks for a security check, and after too many it pauses sign-in.
[Setup, sign-in and your account](start-and-account.md#sign-in-to-your-account)
lists each control and each message.

A new install has no accounts yet. Its console opens the **Set up LyEve**
page instead. That page asks for the setup token and creates the first super
admin. [Installation](../getting-started/installation.md) says where the
setup token comes from.

## Finding your way

The **Dashboard** opens after you sign in. It shows what needs attention,
current counts and recent changes. An admin and a super admin see the **6h**,
**24h** and **7d** buttons, which set the time window it covers. An editor or
a viewer sees no window buttons and only the **Content types** count. A
tenant with its own dashboard layout shows **Edit dashboard** in place of the
buttons. [The dashboard](dashboard.md) shows what each role sees.

![The sidebar for a super admin: Dashboard, Content, Schema builder, Flows, Reviews, Media library and Search, then Delivery closed, Access open with seven entries, and Operations, Insight and Settings closed.](images/console-index-sidebar.png)

The daily work sits at the top of the sidebar, never inside a collapsed
group:

| Sidebar | What you do there | Reference |
|---|---|---|
| **Dashboard** | See what needs attention and what changed | [The dashboard](dashboard.md) |
| **Content** | Browse content types, then write, publish and restore entries | [Content screens](content.md) |
| **Schema builder** | Define content types and their fields, preview a change and apply it | [Schema builder](schema-builder.md) |
| **Flows** | Build custom API endpoints and automations on a canvas | [Flows](flows.md) |
| **Reviews** | Send entries through an editorial review before they publish | [Reviews and releases](reviews-and-releases.md) |
| **Media library** | Upload, describe, publish and find files | [Media library and imports](media-and-imports.md) |
| **Search** | Find entries across content types and tune search | [Search](search.md) |

Below them, the other screens sit in groups. Each group answers one
question:

| Group | What it holds |
|---|---|
| **Delivery** | How content leaves the instance: API access, the API reference and labs, gRPC, GraphQL, releases, experiments, webhooks and incoming webhooks |
| **Access** | Who may act and as what: users, API keys, admin tokens, permissions, OAuth providers, SAML SSO and SCIM provisioning |
| **Operations** | What keeps the instance running: scheduled jobs, the features that run (**Plugins**), AI, tenants, quotas and costs |
| **Insight** | What already happened: the audit log, content activity, realtime, events, data export and imports, observability, logs, API analytics and analytics destinations |
| **Settings** | Configuration you set once: email, the license, security, rate limits, storage, locales, privacy, customization and the MCP server |

**Access** opens on its own, so **Users** is in sight on a phone. The other
groups open when you choose them. **Go to** in the header, or Ctrl K (Cmd K
on a Mac), lists every page the sidebar shows you. Type part of a page's
name, or a word it is known by, such as `throttling` for **Rate limits**.
Then press Enter to open the page. **Go to** finds pages only. The
**Search** page finds entries.

The sidebar lists a screen only while the feature behind it runs for your
tenant. It also lists a screen only for the roles that may open it. A tenant
with the `multitenant-customization` feature can hide or pin entries and add
its own links and pages, as [Customization](customization.md#menu)
describes. A screen you open anyway says why it is unavailable:

- **Turned off for this tenant** means a super admin can turn the feature
  back on for you.
- **Not included in your license** means the license does not cover the
  feature. An admin or a super admin gets a **View the license** link.
  Anyone else is told to ask a super admin.
- A limit that is full states the limit.

Open the account menu with your email address at the right of the header. It
holds **Account and appearance**, **Two-factor authentication** and **Trusted
devices** where those features run, **Documentation**, **Support** where a
support link is set, and **Sign out**. The header also holds **What's new**,
the release notes that ship inside the console. A super admin also sees the
database status there.
[The console frame](start-and-account.md#the-console-frame) lists each
control.

If the engine cannot end your session, **Sign out** says so and keeps you
signed in. Choose **Try again** to retry. See
[Sign out](start-and-account.md#sign-out).

## What each role can do

The console shows each person the screens their role may open. Three roles
have built-in meaning:

| Role | In the console |
|---|---|
| `super_admin` | Every screen, in every tenant: users and their roles, permissions, sign-in providers, tenants, the license and every setting |
| `admin` | Runs one tenant: content, the schema builder, media, search, flows and reviews, most **Delivery** screens, its own admin tokens, the tenant's quotas, costs and AI, the **Insight** screens but **Profiler** and **Slow queries**, and its own settings such as customization, captcha and rate limits |
| `editor` | **Dashboard**, **Schema builder** to read, **Flows** and **Reviews** as access rules allow, **Delivery** > **API access**, and the **Settings** page with their own account pages |

The sidebar of an `editor` holds **Dashboard**, **Schema builder**,
**Flows**, **Reviews**, **API access** and **Settings**. The console lists
**Content** for admins only, so an editor writes entries through the Content API. A role
you define yourself sees the same screens as an `editor`. It reaches content
only through the [access rules](../features/access-rules.md) written for it.
[Users, roles and permissions](../guides/user/roles-and-permissions.md) says
how to create accounts and change a role.

## Screens an admin opens by address

Some screens answer an admin but have no sidebar entry and no tile for one.
An admin reaches them by typing the address after the console's own address,
such as `https://cms.example.com/admin/settings/localization`.

| Screen | Address | What an admin can do there |
|---|---|---|
| [**Locales**](locales-and-recommendations.md#locales) | `/admin/settings/localization` | Every control. An entry's **Translations** card also links it. |
| [**Recommendations**](locales-and-recommendations.md#recommendations) | `/admin/settings/recommendations` | Read it. **Recompute** and the reader preview are super admin only. |
| [**Email**](settings.md#email) | `/admin/settings/email` | Every control but **Fallback transport**, and the **Templates** and **Triggers** tabs |
| [**License**](settings.md#license) | `/admin/settings/license` | Read the license. Only a super admin applies a key. |
| [**Storage**](content-settings.md#storage) | `/admin/settings/storage` | Read and test the stores. Only a super admin changes them. |
| [**PII masking**](privacy.md#pii-masking) | `/admin/settings/pii` | Every control |
| [**SAML SSO**](access.md#saml-sso) | `/admin/settings/saml` | Read it. Only a super admin changes it. |
| [**SCIM provisioning**](access.md#scim-provisioning) | `/admin/settings/scim` | Read it. Only a super admin changes it. |

An admin's **Settings** > **Rate limits** entry opens the tenant's own
controls. The **Limits** and **Right now** tabs on that screen open the
limits and the current callers. See [Rate limits](rate-limits.md).

Two screens open from a link outside the sidebar, for every role that may
use them. **Approve a device sign-in** opens from the address a command-line
tool shows. A tenant's custom pages open from the **Pages** group its menu
adds.

## Every screen

The tables follow the sidebar from top to bottom. A tab or a record page
sits under the screen it belongs to.

- **Screen** links the reference page that lists every control on it.
- **In the menu** is the path in the sidebar, or what opens the screen when
  it has no entry of its own.
- **Address** is the path after the console's own address. A part in square
  brackets, such as `[id]`, stands for the record the page shows.
- **Who opens it** names the roles. A screen a role cannot open says **No
  access** and the reason.
- **License** reads **Free** for a screen included on every install. A
  feature name, such as `search`, means the screen needs a license with that
  feature. [Licensing and tiers](../concepts/licensing-and-tiers.md)
  explains features and limits.
- **Task guide** is the page that walks the screen's tasks, often with the
  API as well.

### Before you sign in, and your account

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [The console address](start-and-account.md) | None | `/` | Everyone | Free | [Install LyEve](../getting-started/installation.md) |
| [**Set up LyEve**](start-and-account.md#set-up-lyeve) | Opens on a new install | `/setup` | Anyone with the setup token | Free | [Install LyEve](../getting-started/installation.md) |
| [**Sign in to your account**](start-and-account.md#sign-in-to-your-account) | Opens when you are signed out | `/login` | Anyone | Free | None |
| [**Sign in with an email link**](start-and-account.md#sign-in-with-an-email-link) | **Email me a sign-in link** on the sign-in form | `/login/magic-link` | Anyone, where sign-in by email runs | Free | [Magic link sign-in](../features/magic-link-sign-in.md) |
| [**Sign in with your link**](start-and-account.md#sign-in-with-your-link) | The link in the email | `/auth/magic-link/verify` | Anyone with the link | Free | [Magic link sign-in](../features/magic-link-sign-in.md) |
| [**Reset your password**](start-and-account.md#reset-your-password) | **Forgot password?** on the sign-in form | `/forgot-password` | Anyone, where password reset runs | Free | [Password reset](../features/password-reset.md) |
| [**Choose a new password**](start-and-account.md#choose-a-new-password) | The link in the email | `/reset-password` | Anyone with the link | Free | [Password reset](../features/password-reset.md) |
| [**Sign out**](start-and-account.md#sign-out) | Account menu > **Sign out** | `/logout` | Everyone signed in | Free | None |
| [**Account and appearance**](start-and-account.md#account-and-appearance) | Account menu, or **Settings** > **Your account** | `/admin/settings/account` | Everyone | Free | [Users, roles and permissions](../guides/user/roles-and-permissions.md) |
| [**Two-factor authentication**](start-and-account.md#two-factor-authentication) | Account menu, or **Settings** > **Your account** | `/admin/settings/mfa` | Everyone | Free. Enrolling a passkey needs `mfa-pro` | [Multi-factor authentication](../features/multi-factor-auth.md) |
| [**Trusted devices**](start-and-account.md#trusted-devices) | Account menu, or **Settings** > **Your account** | `/admin/settings/devices` | Everyone | `device-fingerprint` | [Trusted devices](../features/trusted-devices.md) |
| [**Builder connections**](builder-connections.md#connections) | **Settings** > **Your account** | `/admin/settings/connected-editors` | Editor, admin, super admin | Free | [Builder](../features/builder.md) |
| [**Approve a device sign-in**](start-and-account.md#approve-a-device-sign-in) | The address a command-line tool shows | `/admin/device` | Admin, super admin | Free | [Sign in from a command-line tool](../features/sign-in-from-a-command-line-tool.md) |

### Daily work

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [**Dashboard**](dashboard.md) | **Dashboard**, or the logo | `/admin` | Everyone, with more for an admin | Free. A tenant's own dashboard needs `multitenant-customization` | None |
| [**Content**](content.md#content) | **Content** | `/admin/content` | Admin, super admin | Free | [Creating and editing content](../guides/user/content-editing.md) |
| [A content type's entries](content.md#a-content-types-entries) | A name on **Content** | `/admin/content/[schema]` | Admin, super admin | Free | [Creating and editing content](../guides/user/content-editing.md) |
| [**New entry**](content.md#new-entry) | **New entry** on a content type | `/admin/content/[schema]/new` | Admin, super admin, where access rules allow | Free | [Creating and editing content](../guides/user/content-editing.md) |
| [An entry](content.md#an-entry) | A title in a content type's list | `/admin/content/[schema]/[id]` | Admin, super admin | Free. Releases and comments need `content-pro` | [Drafts, publishing and revisions](../guides/user/drafts-and-publishing.md) |
| [**Schema builder**](schema-builder.md) | **Schema builder** | `/admin/schema` | Everyone reads. Admin and super admin change | Free. **Canvas** needs `schema-pro` | [Schema changes](../features/schema-changes.md) |
| [**Flows**](flows.md#flows) | **Flows** | `/admin/flows` | Everyone, for the flows their rules allow | Free for 20 flows. More need `flow-pro` | [Flows](../features/flows.md) |
| [**Flow editor**](flows.md#flow-editor) | A flow on **Flows** | `/admin/flows/[id]` | Roles that may read the flow | Free for 20 flows. More need `flow-pro` | [Flows](../features/flows.md) |
| [**Datasources**](flows.md#datasources) | **Flows** > **Datasources** | `/admin/flows/datasources` | Admin, super admin | Creating one needs `flow-pro` | [Flows](../features/flows.md) |
| [**Variables**](flows.md#variables) | **Flows** > **Variables** | `/admin/flows/variables` | Admin, super admin | Free | [Flows](../features/flows.md) |
| [**Reviews**](reviews-and-releases.md#reviews-assignments), **Assignments** tab | **Reviews** | `/admin/reviews` | Everyone, as access rules allow | Free | [Editorial review](../features/editorial-review.md) |
| [**Reviews**](reviews-and-releases.md#reviews-definitions), **Definitions** tab | **Reviews** > **Definitions** | `/admin/reviews/definitions` | Admin, super admin | Free for one definition. More need `review-pro` | [Editorial review](../features/editorial-review.md) |
| [**Media library**](media-and-imports.md#media-library) | **Media library** | `/admin/media` | Admin, super admin | Free for 1,000 image variants. More need `media-pro` | [Media library](../guides/user/media-library.md) |
| [**Search**](search.md#search), **Search** tab | **Search** | `/admin/search` | Admin, super admin | `search` | [Search](../features/search.md) |
| [**Search**](search.md#synonyms), **Synonyms** tab | **Search** > **Synonyms** | `/admin/search/synonyms` | Admin, super admin | `search` | [Search](../features/search.md) |
| [**Search**](search.md#settings), **Settings** tab | **Search** > **Settings** | `/admin/search/settings` | Admin, super admin. The index card is super admin only | `search` | [Search](../features/search.md) |

### Delivery

The **Delivery** group: how content leaves the instance. See
[API access and credentials](api-access-and-credentials.md),
[API reference and labs](api-reference-and-labs.md),
[GraphQL and gRPC](graphql-and-grpc.md),
[Reviews and releases](reviews-and-releases.md),
[Experiments](experiments.md) and [Webhooks](webhooks.md).

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [**API access**](api-access-and-credentials.md#api-access) | **Delivery** > **API access** | `/admin/api-access` | Everyone | Free | [Quickstart](../getting-started/quickstart.md) |
| [**API reference**](api-reference-and-labs.md#api-reference) | **Delivery** > **API reference** | `/admin/api-reference` | Admin, super admin | Free | [API endpoints reference](../reference/api-endpoints.md) |
| [**API labs**](api-reference-and-labs.md#api-labs), **REST** tab | **Delivery** > **API labs** | `/admin/api-labs` | Admin, super admin | Free | [Quickstart](../getting-started/quickstart.md) |
| [**API labs**](api-reference-and-labs.md#api-labs), **GraphQL** tab | **API labs** > **GraphQL** | `/admin/api-labs/graphql` | Admin, super admin | `graphql` | [GraphQL API](../features/graphql-api.md) |
| [**API labs**](api-reference-and-labs.md#api-labs), **gRPC** tab | **API labs** > **gRPC** | `/admin/api-labs/grpc` | Super admin | `grpc` | [gRPC API](../features/grpc-api.md) |
| [**API labs**](api-reference-and-labs.md#api-labs), **Streams** tab | **API labs** > **Streams** | `/admin/api-labs/streams` | Admin, super admin | `realtime` | [Realtime](../features/realtime.md) |
| [gRPC](graphql-and-grpc.md#grpc) | **Delivery** > **gRPC** | `/admin/settings/grpc` | Super admin | `grpc` | [gRPC API](../features/grpc-api.md) |
| [**GraphQL**](graphql-and-grpc.md#graphql-schema), **Schema** tab | **Delivery** > **GraphQL** | `/admin/settings/graphql` | Admin, super admin | `graphql` | [GraphQL API](../features/graphql-api.md) |
| [**GraphQL**](graphql-and-grpc.md#graphql-persisted-queries), **Persisted queries** tab | **GraphQL** > **Persisted queries** | `/admin/settings/graphql/persisted` | Admin, super admin | `graphql` | [GraphQL API](../features/graphql-api.md) |
| [**Releases**](reviews-and-releases.md#releases) | **Delivery** > **Releases** | `/admin/releases` | Admin, super admin | Free to read. Building and publishing need `content-pro` | [Content releases](../features/content-releases.md) |
| [A release](reviews-and-releases.md#a-releases-page) | A release on **Releases** | `/admin/releases/[id]` | Admin, super admin | Free to read. Building and publishing need `content-pro` | [Content releases](../features/content-releases.md) |
| [**Experiments**](experiments.md#experiments) | **Delivery** > **Experiments** | `/admin/experiments` | Admin, super admin | `ab-testing` | [A/B testing](../features/ab-testing.md) |
| [An experiment](experiments.md#an-experiments-page) | An experiment on **Experiments** | `/admin/experiments/[id]` | Admin, super admin | `ab-testing` | [A/B testing](../features/ab-testing.md) |
| [**Webhooks**](webhooks.md#webhooks) | **Delivery** > **Webhooks** | `/admin/webhooks` | Admin reads. Super admin creates and changes | Free for 25 webhooks. More need `webhook-pro` | [Webhooks](../features/webhooks.md) |
| [**Incoming webhooks**](webhooks.md#incoming-webhooks) | **Delivery** > **Incoming webhooks** | `/admin/webhooks/incoming` | Admin reads. Super admin creates and changes | Creating one needs `webhook-pro` | [Webhooks](../features/webhooks.md) |

### Access

The **Access** group: who may act and as what. See [Access](access.md) and
[API access and credentials](api-access-and-credentials.md).

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [**Users**](access.md#users) | **Access** > **Users** | `/admin/users` | Super admin | Free for three admin seats | [Users, roles and permissions](../guides/user/roles-and-permissions.md) |
| [**API keys**](api-access-and-credentials.md#api-keys) | **Access** > **API keys** | `/admin/api-keys` | Super admin | Free for five keys. More need `apikey-pro` | [API keys](../features/api-keys.md) |
| [**Admin tokens**](api-access-and-credentials.md#admin-tokens) | **Access** > **Admin tokens** | `/admin/admin-tokens` | Admin, super admin | Free | [Automate the Admin API with admin tokens](../how-to/admin-tokens.md) |
| [**Permissions**](access.md#permissions) | **Access** > **Permissions** | `/admin/settings/permissions` | Super admin | Free for three roles. More need `rbac-pro` | [Access rules](../features/access-rules.md) |
| [**OAuth providers**](access.md#oauth-providers) | **Access** > **OAuth providers** | `/admin/settings/oauth` | Super admin | Free for one provider. More need `oauth-pro` | [OAuth sign-in](../features/oauth-sign-in.md) |
| [**SAML SSO**](access.md#saml-sso) | **Access** > **SAML SSO** | `/admin/settings/saml` | Super admin. An admin reads it by address | `saml` | [SAML single sign-on](../features/saml-sso.md) |
| [**SCIM provisioning**](access.md#scim-provisioning) | **Access** > **SCIM provisioning** | `/admin/settings/scim` | Super admin. An admin reads it by address | `scim` | [SCIM provisioning](../features/scim-provisioning.md) |

### Operations

The **Operations** group: what keeps the instance running. See
[Automation](automation.md), [Plugins](plugins.md), [AI screens](ai.md) and
[Tenants, quotas and costs](tenants.md).

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [**Scheduled jobs**](automation.md#scheduled-jobs) | **Operations** > **Scheduled jobs** | `/admin/jobs` | Super admin | Free. Alerts beyond email need `alerts-pro` | [Scheduled jobs](../features/scheduled-jobs.md) |
| [**Plugins**](plugins.md#the-list) | **Operations** > **Plugins** | `/admin/plugins` | Admin, super admin | Free | [Licensing and tiers](../concepts/licensing-and-tiers.md) |
| [A feature's page](plugins.md#a-features-page) | A feature on **Plugins** | `/admin/plugins/[name]` | Admin, super admin | Free | [Change a setting](../how-to/change-a-setting.md) |
| [**AI providers**](ai.md#ai-providers) | **Operations** > **AI** > **Providers** | `/admin/ai/providers` | Admin reads. Super admin adds | Free for one provider. More need `ai-pro` | [AI](../features/ai.md) |
| [A provider](ai.md#a-providers-page) | A provider on **Providers** | `/admin/ai/providers/[id]` | Admin, super admin. Super admin changes | Free | [AI](../features/ai.md) |
| [**AI prompts**](ai.md#ai-prompts) | **AI** > **Prompts** | `/admin/ai/prompts` | Admin, super admin | Free | [AI](../features/ai.md) |
| [A prompt](ai.md#a-prompts-page) | A use case on **Prompts** | `/admin/ai/prompts/[use_case]` | Admin, super admin | Free | [AI](../features/ai.md) |
| [**AI prices**](ai.md#ai-prices) | **AI** > **Prices** | `/admin/ai/prices` | Admin reads. Super admin changes | Free | [AI](../features/ai.md) |
| [**AI transcripts**](ai.md#ai-transcripts) | **AI** > **Transcripts** | `/admin/ai/transcripts` | Admin, super admin | Free for 30 days. Longer needs `ai-pro` | [AI](../features/ai.md) |
| [A transcript](ai.md#a-transcripts-page) | A row on **Transcripts** | `/admin/ai/transcripts/[id]` | Admin, super admin | Free | [AI](../features/ai.md) |
| [**AI settings**](ai.md#ai-settings) | **AI** > **AI settings** | `/admin/ai/settings` | Admin. Retention is super admin only | Free. Retention needs `ai-pro` | [AI](../features/ai.md) |
| [**Tenants**](tenants.md#tenants) | **Operations** > **Tenants** | `/admin/tenants` | Super admin | Free. Creating one needs `multitenant-provisioning` | [Multi-tenancy](../features/tenants.md) |
| [A tenant](tenants.md#a-tenants-page) | A name on **Tenants** | `/admin/tenants/[id]` | Super admin | Free | [Multi-tenancy](../features/tenants.md) |
| [**Quotas and usage**](tenants.md#quotas-and-usage) | **Operations** > **Quotas and usage** | `/admin/tenants/usage` | Admin reads their tenant. Super admin changes | Free. Limits need `usage-pro` | [Tenant quotas](../features/tenant-quotas.md) |
| [**Tenant costs**](tenants.md#tenant-costs) | **Operations** > **Tenant costs** | `/admin/tenants/costs` | Admin, super admin | Free | [Multi-tenancy](../features/tenants.md) |
| [**Tenant costs**](tenants.md#budgets), **Budgets** tab | **Tenant costs** > **Budgets** | `/admin/tenants/costs/budgets` | Admin, super admin | Free | [Multi-tenancy](../features/tenants.md) |
| [**Tenant costs**](tenants.md#prices), **Prices** tab | **Tenant costs** > **Prices** | `/admin/tenants/costs/prices` | Admin, super admin | Free | [Multi-tenancy](../features/tenants.md) |

### Insight

The **Insight** group: what already happened. See
[Audit log](audit-log.md), [Content screens](content.md),
[Automation](automation.md), [Data export](data-export.md),
[Media library and imports](media-and-imports.md),
[Observability](observability.md),
[Monitoring and errors](monitoring-and-errors.md),
[Cache and requests](cache-and-requests.md),
[Logs and alerts](logs-and-alerts.md) and [Analytics](analytics.md).

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [**Audit log**](audit-log.md#entries) | **Insight** > **Audit log** | `/admin/audit-log` | Admin, super admin | `audit` | [Audit log](../features/audit-log.md) |
| [**Audit log**](audit-log.md#retention-and-holds), **Retention and holds** tab | **Audit log** > **Retention and holds** | `/admin/audit-log/retention` | Admin reads. Super admin changes | `audit` | [Audit log](../features/audit-log.md) |
| [**Audit log**](audit-log.md#streaming), **Streaming** tab | **Audit log** > **Streaming** | `/admin/audit-log/sinks` | Admin, super admin | `audit`. Creating one needs `audit-pro` | [Audit log streaming](../features/audit-log-streaming.md) |
| [**Content activity**](content.md#content-activity) | **Insight** > **Content activity** | `/admin/content-activity` | Admin, super admin | Free | [Content history](../features/content-history.md) |
| [**Realtime**](automation.md#realtime) | **Insight** > **Realtime** | `/admin/realtime` | Admin, super admin | `realtime` | [Realtime](../features/realtime.md) |
| [**Events**](automation.md#events) | **Insight** > **Events** | `/admin/events` | Admin, super admin | `events` | [Event replay](../features/event-replay.md) |
| [**Data export**](data-export.md#data-export) | **Insight** > **Data export** | `/admin/data-export` | Admin, super admin | `data-export` | [Data export](../features/data-export.md) |
| [**Imports**](media-and-imports.md#imports) | **Insight** > **Imports** | `/admin/imports` | Admin, super admin | Free. Three transforms need `content-pro` | [Bulk import](../features/bulk-import.md) |
| [**Imports**](media-and-imports.md#mapping-templates), **Mapping templates** tab | **Imports** > **Mapping templates** | `/admin/imports/templates` | Admin, super admin | Saving one needs `content-pro` | [Bulk import](../features/bulk-import.md) |
| [**Observability**](observability.md#overview), **Overview** tab | **Insight** > **Observability** | `/admin/observability` | Admin, super admin | Free | [Concurrency tuning](../features/concurrency-tuning.md) |
| [**Observability**](observability.md#goroutine-engine), **Goroutine engine** tab | **Observability** > **Goroutine engine** | `/admin/observability/goroutines` | Admin reads. Super admin changes | Changes need `goroutine-engine-pro` | [Concurrency tuning](../features/concurrency-tuning.md) |
| [**Observability**](observability.md#live-log-tail), **Live log tail** tab | **Observability** > **Live log tail** | `/admin/observability/log-tail` | Admin, super admin | Free | [Logs](../features/logs.md) |
| [**Telemetry**](observability.md#telemetry), **Metrics** tab | **Observability** > **Telemetry** | `/admin/observability/telemetry` | Admin, super admin | Free | [Metrics export](../features/metrics-export.md) |
| [**Telemetry**](observability.md#telemetry), **Export** tab | **Telemetry** > **Export** | `/admin/observability/telemetry/export` | Admin, super admin | A tenant's own destination needs `multitenant-customization` | [Metrics export](../features/metrics-export.md) |
| [**Profiler**](observability.md#profiler), **Timings** tab | **Observability** > **Profiler** | `/admin/observability/profiler` | Super admin | Free | [Request profiling](../features/request-profiling.md) |
| [**Profiler**](observability.md#profiler), **Memory** tab | **Profiler** > **Memory** | `/admin/observability/profiler/memory` | Super admin | Free | [Request profiling](../features/request-profiling.md) |
| [**Profiler**](observability.md#profiler), **Profiles** tab | **Profiler** > **Profiles** | `/admin/observability/profiler/capture` | Super admin | Free | [Request profiling](../features/request-profiling.md) |
| [**Slow queries**](observability.md#slow-queries) | **Observability** > **Slow queries** | `/admin/observability/queries` | Super admin | `query-monitor` | [Slow query analysis](../features/slow-query-analysis.md) |
| [**Synthetic monitoring**](monitoring-and-errors.md#synthetic-monitoring) | **Observability** > **Synthetic monitoring** | `/admin/observability/synthetic` | Admin, super admin | Free for three probes. More need `synthetic-monitoring-pro` | [Synthetic monitoring](../features/synthetic-monitoring.md) |
| [**Errors**](monitoring-and-errors.md#errors) | **Observability** > **Errors** | `/admin/observability/errors` | Admin, super admin | Free | [Error tracking](../features/error-tracking.md) |
| [**Spike alerts**](monitoring-and-errors.md#spike-alerts) | **Errors** > **Spike alerts** | `/admin/observability/errors/alerts` | Admin, super admin | Free by email. Other channels need `alerts-pro` | [Alerts](../features/alerts.md) |
| [**Cache**](cache-and-requests.md#overview), **Overview** tab | **Observability** > **Cache** | `/admin/observability/cache` | Admin. The counters are super admin only | Free | [Caching](../features/caching.md) |
| [**Cache**](cache-and-requests.md#response-cache-rules), **Response cache rules** tab | **Cache** > **Response cache rules** | `/admin/observability/cache/rules` | Admin, super admin | Free for 10 rules. More need `cache-pro` | [Caching](../features/caching.md) |
| [**Cache**](cache-and-requests.md#stored), **Stored** tab | **Cache** > **Stored** | `/admin/observability/cache/stored` | Admin flushes. Super admin reads the keys | Free | [Caching](../features/caching.md) |
| [**Request capture**](cache-and-requests.md#captures), **Captures** tab | **Observability** > **Request capture** | `/admin/observability/captures` | Admin, super admin | Free | [Request capture](../features/request-capture.md) |
| [**Request capture**](cache-and-requests.md#capture-rules), **Capture rules** tab | **Request capture** > **Capture rules** | `/admin/observability/captures/rules` | Admin, super admin | Creating a rule needs `request-capture-pro` | [Request capture](../features/request-capture.md) |
| [**Request capture**](cache-and-requests.md#replay-sets), **Replay sets** tab | **Request capture** > **Replay sets** | `/admin/observability/captures/sets` | Admin, super admin | Saving a set needs `request-capture-pro` | [Request capture](../features/request-capture.md) |
| [**Idempotency**](cache-and-requests.md#idempotency) | **Observability** > **Idempotency** | `/admin/observability/idempotency` | Admin, super admin | Free | [Idempotent requests](../features/idempotent-requests.md) |
| [**Logs**](logs-and-alerts.md#logs) | **Insight** > **Logs** | `/admin/logs` | Admin, super admin | Free | [Logs](../features/logs.md) |
| [**Volume alerts**](logs-and-alerts.md#volume-alerts) | **Logs** > **Volume alerts** | `/admin/logs/alerts` | Admin reads. Super admin changes | Free by email. Other channels need `alerts-pro` | [Alerts](../features/alerts.md) |
| [**API analytics**](analytics.md#api-analytics) | **Insight** > **API analytics** | `/admin/analytics` | Admin, super admin | `apianalytics` | [API analytics](../features/api-analytics.md) |
| [**Analytics destinations**](analytics.md#analytics-destinations) | **Insight** > **Analytics destinations** | `/admin/analytics-destinations` | Admin, super admin | Free. Three types need `analytics-pro` | [Analytics](../features/analytics.md) |

### Settings

The **Settings** group and the **Settings** page. See [Settings](settings.md),
[Access](access.md), [Rate limits](rate-limits.md),
[Content settings](content-settings.md),
[Locales and recommendations](locales-and-recommendations.md),
[Privacy](privacy.md), [Customization](customization.md),
[MCP server](mcp-server.md) and [Builder connections](builder-connections.md).

| Screen | In the menu | Address | Who opens it | License | Task guide |
|---|---|---|---|---|---|
| [The Settings page](settings.md#the-settings-page) | **Settings** | `/admin/settings` | Everyone, with a tile for each screen they may open | Free | [Change a setting](../how-to/change-a-setting.md) |
| [**Email**](settings.md#email) | **Settings** > **Email** | `/admin/settings/email` | Super admin. An admin opens it by address | Free for one provider. More need `email-pro` | [Email](../features/email.md) |
| [**Email templates**](settings.md#email-templates) | **Email** > **Templates** | `/admin/settings/email/templates` | Admin, super admin | Free for five templates. More need `email-pro` | [Email](../features/email.md) |
| [**Email triggers**](settings.md#email-triggers) | **Email** > **Triggers** | `/admin/settings/email/triggers` | Admin, super admin | Creating one needs `email-pro` | [Email](../features/email.md) |
| [**Recommendations**](locales-and-recommendations.md#recommendations) | **Settings** > **Recommendations** | `/admin/settings/recommendations` | Super admin. An admin opens it by address | `recommendations` | [Recommendations](../features/recommendations.md) |
| [**Message broker**](automation.md#message-broker) | **Settings** > **Message broker** | `/admin/settings/message-broker` | Super admin | `messagebroker` | [Message broker events](../features/message-broker-events.md) |
| [**License**](settings.md#license) | **Settings** > **License** | `/admin/settings/license` | Super admin. An admin reads it by address | Free | [Licensing and tiers](../concepts/licensing-and-tiers.md) |
| [**Configuration**](settings.md#configuration) | **Settings** > **Configuration** | `/admin/settings/configuration` | Super admin | Free | [Change a setting](../how-to/change-a-setting.md) |
| [**Config sync**](settings.md#config-sync) | **Settings** > **Config sync** | `/admin/settings/config-sync` | Super admin | `config-sync` | [Promote configuration](../features/promote-configuration.md) |
| [**Security**](access.md#security) | **Settings** > **Security** | `/admin/settings/security` | Super admin | Free | [Harden your instance](../how-to/secure-your-instance.md) |
| [**Rate limits**](rate-limits.md#limits), **Limits** tab | **Settings** > **Rate limits** for a super admin | `/admin/settings/rate-limits` | Admin, super admin | Free. Custom rules need `rate-limit-pro` | [Rate limiting](../features/rate-limiting.md) |
| [**Rate limits**](rate-limits.md#right-now), **Right now** tab | **Rate limits** > **Right now** | `/admin/settings/rate-limits/live` | Admin, super admin | Free | [Rate limiting](../features/rate-limiting.md) |
| [**Rate limits**](rate-limits.md#tenant-controls), **Tenant controls** tab | **Settings** > **Rate limits** for an admin | `/admin/settings/rate-limits/tenant` | Admin, super admin | Setting a limit needs `rate-limit-pro` | [Rate limiting](../features/rate-limiting.md) |
| [**Rate limits**](rate-limits.md#refusal-history), **Refusal history** tab | **Rate limits** > **Refusal history** | `/admin/settings/rate-limits/tenant/refusals` | Admin, super admin | `rate-limit-pro` | [Rate limiting](../features/rate-limiting.md) |
| [**Storage**](content-settings.md#storage) | **Settings** > **Storage** | `/admin/settings/storage` | Super admin. An admin reads and tests it by address | Free | [Object storage](../features/object-storage.md) |
| [**Locales**](locales-and-recommendations.md#locales) | **Settings** > **Locales** | `/admin/settings/localization` | Super admin. An admin opens it by address | Free for two locales. More need `localization-pro` | [Localization](../features/localization.md) |
| [**Data residency**](privacy.md#data-residency) | **Settings** > **Data residency** | `/admin/settings/residency` | Super admin | `data-residency` | [Data residency](../features/data-residency.md) |
| [**Privacy requests**](privacy.md#privacy-requests) | **Settings** > **Privacy requests** | `/admin/gdpr` | Super admin | Free | [Answer privacy requests](../features/answer-privacy-requests.md) |
| [**PII masking**](privacy.md#pii-masking) | **Settings** > **PII masking** | `/admin/settings/pii` | Super admin. An admin opens it by address | `pii-mask` | [PII masking](../features/pii-masking.md) |
| [**PII masking**](privacy.md#pii-masking), **Unmasked reads** tab | **PII masking** > **Unmasked reads** | `/admin/settings/pii/reads` | Admin, super admin | `pii-mask` | [PII masking](../features/pii-masking.md) |
| [**Customization**](customization.md#brand), **Brand** tab | **Settings** > **Customization** | `/admin/settings/customization` | Admin, super admin | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [**Customization**](customization.md#menu), **Menu** tab | **Customization** > **Menu** | `/admin/settings/customization/menu` | Admin, super admin | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [**Customization**](customization.md#dashboard), **Dashboard** tab | **Customization** > **Dashboard** | `/admin/settings/customization/dashboard` | Admin, super admin | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [**Customization**](customization.md#pages), **Pages** tab | **Customization** > **Pages** | `/admin/settings/customization/pages` | Admin, super admin | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [The page editor](customization.md#the-page-editor) | A page on the **Pages** tab | `/admin/settings/customization/pages/[slug]` | Admin, super admin | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [A custom page](customization.md#a-custom-page) | Its entry in the **Pages** group of the menu | `/admin/pages/[slug]` | The roles in its **Seen by**, or everyone | `multitenant-customization` | [Multi-tenancy](../features/tenants.md) |
| [**Captcha**](access.md#captcha) | **Settings** > **Captcha** | `/admin/settings/captcha` | Admin, super admin | Free. A tenant's own provider needs `multitenant-customization` | [Captcha](../features/captcha.md) |
| [**Sign-in**](access.md#sign-in) | **Settings** > **Sign-in** | `/admin/settings/sign-in` | Admin, super admin | Free | [Sign-in options](../integrations/oauth-sso.md) |
| [**Content history**](content-settings.md#content-history) | **Settings** > **Content history** | `/admin/settings/content-history` | Admin, super admin | Free | [Content history](../features/content-history.md) |
| [**Privacy**](privacy.md#privacy) | **Settings** > **Privacy** | `/admin/settings/privacy` | Admin, super admin | Free | [Answer privacy requests](../features/answer-privacy-requests.md) |
| [**MCP server**](mcp-server.md#mcp-server) | **Settings** > **MCP server** | `/admin/settings/mcp` | Admin, super admin | Free for one agent. More need `ai-pro` | [Connect AI agents through MCP](../features/connect-ai-agents.md) |
| [**Builder connections**](builder-connections.md#builder-settings), **Builder settings** tab | **Builder connections** > **Builder settings** | `/admin/settings/connected-editors/builder` | Admin, super admin | Free | [Builder](../features/builder.md) |

## Where to go next

- [User guide](../guides/user/index.md): the shortest path to the jobs an
  editor or administrator does in the console.
- [Creating and editing content](../guides/user/content-editing.md) and
  [Drafts, publishing and revisions](../guides/user/drafts-and-publishing.md).
- [Run the engine and the console together](../getting-started/engine-and-console.md):
  start both on your computer and tour every screen.
- [Features](../features/index.md): every feature, whether it is free, and
  where it lives in the console.
