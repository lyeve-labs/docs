---
title: Settings
description: What the Settings page lists for each role, and every control on Configuration, Config sync, License, Email, Email templates and Email triggers.
sidebar:
  order: 3
covers:
  console: ["/admin/settings", "/admin/settings/configuration", "/admin/settings/config-sync", "/admin/settings/license", "/admin/settings/email", "/admin/settings/email/templates", "/admin/settings/email/triggers"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

**Settings** is the last group in the sidebar. Choose the word **Settings**
itself to open the Settings page, which lists every settings screen you may
open as a tile. The entries under it in the sidebar open the same screens.

This page describes the Settings page and six screens behind it:
**Configuration**, **Config sync**, **License**, **Email**, **Email
templates** and **Email triggers**. The other tiles open screens described on
their own pages, linked in the tables below.

## Who sees what

Each role sees a different set of tiles and sidebar entries. A tile shows only
while the feature behind it runs on this engine, and only to the roles the
engine lets read that screen. Hiding a tile is a convenience. Each screen
still checks your role when it opens.

| Screen | Super admin | Admin | Editor, viewer or a custom role |
|---|---|---|---|
| Settings page | Every group | Five groups, with fewer tiles | **Your account** and **API access** |
| **Configuration** | Yes | No. It reads **Your role cannot open configuration.** | No |
| **Config sync** | Yes | No. It answers **No access**. | No |
| **License** | Yes, and can apply a key | Opens by address, and reads only | No |
| **Email**, **Email templates**, **Email triggers** | Yes | Opens by address. **Fallback transport** is left out. | No |

An admin has no sidebar entry and no tile for **License** or **Email**. Type
the address instead: `/admin/settings/license` or `/admin/settings/email`.

## The Settings page

**Settings** in the sidebar. Every signed-in role can open it.

![The Settings page for a super admin: Your account, Tenant, Sign-in and access, APIs and delivery, Data and compliance and Engine, each with its tiles.](images/console-settings-hub.png)

The page reads **Find a setting by what you want to change.** It holds up to
six groups. Each tile names a screen and says in one line what it holds. The
whole tile is a link. A group with no tile for you is left out.

**Your account** comes first for every role. **Account and appearance** is
always there. **Two-factor authentication**, **Trusted devices** and
**Builder connections** appear while the feature behind each one runs. See
[Account and appearance](start-and-account.md#account-and-appearance) and
[Builder connections](builder-connections.md).

| Group | Tile | Who sees it | Described in |
|---|---|---|---|
| **Tenant** | **Customization** | Admin, super admin, with the `multitenant-customization` license feature | [Customization](customization.md) |
| | **Locales** | Super admin | [Locales and recommendations](locales-and-recommendations.md) |
| | **Email** | Super admin | [Email](#email) on this page |
| | **Recommendations** | Super admin | [Locales and recommendations](locales-and-recommendations.md) |
| **Sign-in and access** | **Permissions**, **Security**, **OAuth providers**, **SAML SSO**, **SCIM provisioning** | Super admin | [Access](access.md) |
| | **Sign-in**, **Captcha** | Admin, super admin | [Access](access.md) |
| | **Rate limits** | Super admin, for every limit. An admin's tile opens the tenant's own limits. | [Rate limits](rate-limits.md) |
| **APIs and delivery** | **API access** | Everyone | [API access and credentials](api-access-and-credentials.md) |
| | **API keys** | Super admin | [API access and credentials](api-access-and-credentials.md) |
| | **Admin tokens** | Admin, super admin | [API access and credentials](api-access-and-credentials.md) |
| | **gRPC** | Super admin | [GraphQL and gRPC](graphql-and-grpc.md) |
| | **GraphQL** | Admin, super admin | [GraphQL and gRPC](graphql-and-grpc.md) |
| | **Message broker** | Super admin | [Automation](automation.md) |
| | **MCP server** | Admin, super admin | [MCP server](mcp-server.md) |
| **Data and compliance** | **Storage** | Super admin | [Content settings](content-settings.md) |
| | **Content history** | Admin, super admin | [Content settings](content-settings.md) |
| | **Data residency**, **Privacy requests**, **PII masking** | Super admin | [Privacy](privacy.md) |
| | **Privacy** | Admin, super admin | [Privacy](privacy.md) |
| **Engine** | **License** | Super admin. It is gone when the engine has no license support. | [License](#license) on this page |
| | **Configuration**, **Config sync** | Super admin | [Configuration](#configuration) and [Config sync](#config-sync) on this page |

## Configuration

**Settings** > **Configuration**. Super admin only.

![Configuration searched for JWT_: the source badges, JWT_SECRET read-only from the environment, and default settings with a Save button each.](images/console-settings-configuration.png)

The screen lists every setting the engine reads, with the layer its value
comes from. A variable in the environment wins over a YAML file, and a file
wins over a value saved here. A setting nobody sets uses its default. The
**How to set a setting** card spells out the order.

Each row shows the setting's name, the layer on the right, its description and
its default. It also shows the setting's name as an environment variable and
as a file key. An editable row has a field and **Save**. A read-only row has a
lock and the reason, such as **Set by an environment variable, which always
wins.** A secret never shows its value. It reads **Stored, not shown.**

| Control | What it does | Who can use it |
|---|---|---|
| **N from the environment**, **N from files**, **N saved here** | Count the settings each layer sets. The line beside them counts the editable ones. | Super admin |
| **Filter settings** | Shows only the settings whose name or description holds the words you type. | Super admin |
| Value field | Holds a new value for an editable setting. A secret's field is write-only and starts empty. | Super admin |
| **Save** | Saves that one setting. It stays off until the value changes. The row then reads **Saved. It applies now.** or **Saved. It applies when the engine next restarts.** | Super admin |
| **Show every setting** | Clears the filter to one feature. It shows when you open the screen from a feature's **Settings** button on the Plugins screens. | Super admin |

A row marked **Read when the engine starts** applies at the next restart. A
warning, **Set to empty by an environment variable**, names any setting an
empty variable switches off. When the engine refuses a save, the row shows its
reason, such as a setting an environment variable now sets.

To change a setting step by step, see [Change a
setting](../how-to/change-a-setting.md#1-find-where-the-setting-lives).

## Config sync

**Settings** > **Config sync**. Super admin only.
It needs a license with the `config-sync` feature. The page carries a
**Beta** badge.

![Config sync with a bundle loaded and Compare run: the plan lists one webhook to create and leaves the other sections unchanged.](images/console-settings-config-sync.png)

The screen moves content types, flows, permission rules, webhooks and settings
from one engine to another as one file, called a bundle. It never carries
content. **Export this engine** writes a bundle. **Apply a bundle** compares a
bundle with this engine and applies it.

| Control | What it does | Who can use it |
|---|---|---|
| **Passphrase** (Export this engine) | Encrypts every webhook secret and header in the bundle. It needs at least 12 characters. Keep it apart from the file. | Super admin |
| **Export** | Builds the bundle. It reads **The bundle is ready.** | Super admin |
| **Download lyeve-config-*date*.json** | Saves the bundle file. Anyone with the file and the passphrase can read every secret in it. | Super admin |
| **Bundle file** | Loads a bundle. The field shows the file, with **Remove**. The screen shows its **Exported from**, **Exported** date and **Sections**. | Super admin |
| **Passphrase** (Apply a bundle) | The passphrase the bundle was exported with. | Super admin |
| **Delete items not in the bundle** | Also deletes flows, permission rules and webhooks that exist only on this engine. Content types are never deleted. | Super admin |
| **Compare** | Shows the plan under **What applying does**. Nothing is written. | Super admin |
| **Dry run** | Runs every check of an apply and writes nothing. The plan heading reads **Dry run: what applying would do**. | Super admin |
| **Apply** | Asks **Apply this bundle?**, then applies it. It stays off while the plan has problems. | Super admin |

**Compare**, **Dry run** and **Apply** stay off until a bundle is loaded and
the passphrase is typed. The plan has one part per section. Badges count what
it would create, update, delete or leave unchanged. A table lists each change
by **Name**, **Change**, **Fields** and **Note**. A section with nothing to
change reads **Nothing to change.** When every section matches, the plan reads
**This engine already matches the bundle.**

After an apply, the screen reads **Applied. This engine now matches the
bundle.** It lists the content types and sections it wrote. When an apply
stops partway, it names the item it stopped at. Content types already written
stay, and every other section is rolled back.

To promote a configuration step by step, see [Promote
configuration](../features/promote-configuration.md#try-it) and [Apply a
bundle](../features/promote-configuration.md#apply-a-bundle).

## License

**Settings** > **License**. A super admin and an admin can read it. Only a
super admin can apply a key.

![License on a licensed engine: the Status card with Plan, Expires and Source, three links, and the License token or key box under Renew license.](images/console-settings-license.png)

The **Status** card names the plan and its state: **Active**, **Grace
period**, **Expired** or **No license**. In a grace period it says the date to
renew before. An expired license reads **Features from the license are off
until you renew it.** A **License problem** notice gives the reason when the
license in force is not the one configured.

Under the state, the card lists **Plan**, **Expires** and **Source**. The
source says where the license came from, such as `token`. Links to plans, the
customer portal and how the license is verified appear when the license
carries them.

The section under the card shows when the engine takes a new license from the
console. It changes with the license in force:

| License in force | Section heading | Button |
|---|---|---|
| None | **Add a license key** | **Activate license** |
| One the console read | **Renew license** | **Renew license** |
| Unknown, because the console could not read it | **License key** | **Apply license** |

| Control | What it does | Who can use it |
|---|---|---|
| **License token or key** | Holds the token or key you were issued. | Super admin |
| **Activate license**, **Renew license** or **Apply license** | Sends the token or key to the engine. It reads **License applied. Plugins are reloading.** On a refusal, the current license stays in force. | Super admin |

An admin reads **Only a super admin can change the license of this engine.**
in place of the box. To activate a license step by step, see [Apply a
license](../concepts/licensing-and-tiers.md#apply-a-license).

## Email

**Settings** > **Email**. A super admin has the sidebar entry. An admin opens
it by address. The page carries a **Beta** badge.

![Email for a super admin: one paused SMTP provider named Office relay in the provider pool, with Edit, Duplicate and Delete, and the six Fallback transport settings below.](images/console-settings-email.png)

**Provider pool** lists the mail providers of your tenant. The healthy
provider with the lowest priority number sends first. Each row shows **Name**,
**Transport**, **Endpoint**, **From**, **Delivery webhook**, **Priority** and
**Status**. A free install holds one SMTP provider. A second provider and the
**Provider API** transport need the `email-pro` license feature.

| Control | What it does | Who can use it |
|---|---|---|
| **Templates** | Opens **Email templates**. | Admin, super admin |
| **Triggers** | Opens **Email triggers**. | Admin, super admin |
| **New provider** | Opens the provider drawer. | Admin, super admin |
| **Edit** *name* | Opens the drawer on that provider. | Admin, super admin |
| **Duplicate** *name* | Opens the drawer filled from that provider. The copy starts **Paused** and asks for the password or key again. | Admin, super admin. Creating the copy needs `email-pro`. |
| **Delete** *name* | Asks **Delete provider** *name*?, then deletes it. Its mail goes to the next provider. | Admin, super admin |

The provider drawer holds these fields:

| Field | What it holds |
|---|---|
| **Name** | A label for the pool, such as Primary. |
| **Transport** | **SMTP** for a mail server, or **Provider API** for an HTTPS mail API with a key. |
| **From address** | The sender address. |
| **Host**, **Port**, **Username**, **Password** | The SMTP server and its sign-in. The port starts at 587. A stored password is never shown. Leave it blank to keep it. |
| **Implicit TLS** | Encrypts from the first byte, for port 465. When off, the connection switches to STARTTLS, and a send through a server that does not offer it fails. |
| **API key**, **API base URL**, **Method**, **Path**, **Headers**, **Body template**, **Message id path** | Where and how the send request goes. Shown for **Provider API**. |
| **Webhook secret**, **Event path**, **Recipient path**, **Message id path**, **Reason path**, **Event map** | How the engine reads the provider's delivery reports. Shown for **Provider API**. |
| **Priority** | The send order. 0 sends first. |
| **Max per hour** | A cap on mail per hour. 0 means no cap. |
| **Status** | **Active** sends. **Paused** keeps the provider and sends nothing. |

**Create** or **Save** stores the provider, and **Cancel** closes the drawer.
To set up a pool, see [Send through a pool of
providers](../features/email.md#send-through-a-pool-of-providers) and [Use
any HTTP mail API](../features/email.md#use-any-http-mail-api).

**Fallback transport** shows to a super admin only. Its six engine settings
send mail when the pool is empty or every provider fails. Password resets and
sign-in links use them too. Each row has its own **Save**:
`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` and
`SMTP_TLS`. `SMTP_USER` and `SMTP_PASS` are write-only. A saved value applies
at the next engine restart. A row the environment sets is read-only. See
[Send through one relay](../features/email.md#send-through-one-relay).

## Email templates

**Settings** > **Email** > **Templates**. Admin and super admin.

![Email templates with email-pro: 3 templates, no limit, the Required magic-link and password-reset templates and a welcome template, each with Preview and Edit.](images/console-settings-templates.png)

The list shows each template's **Name**, **Subject** and **Status**. Only an
active template sends. The two **Required** templates, `password-reset` and
`magic-link`, send the sign-in mail. A line under each says when.

| Control | What it does | Who can use it |
|---|---|---|
| Count badge | Reads `3 of 5 templates` on a free install, and `3 templates, no limit` with `email-pro`. | Admin, super admin |
| **New template** | Opens the template drawer. It is off when every template slot is in use. | Admin, super admin |
| **Preview** *name* | Opens **Preview of** *name*, the mail drawn with sample values. Images from other sites are not loaded there. | Admin, super admin |
| **Edit** *name* | Opens the drawer on that template. | Admin, super admin |
| **Delete** *name* | Asks **Delete template** *name*?, then deletes it. A trigger or flow that sends it stops sending. A **Required** template has no delete. | Admin, super admin |

The template drawer holds these fields:

| Field | What it holds |
|---|---|
| **Start from** | A ready-made template to copy, or **A blank template**. New templates only. |
| **Name** | The name triggers and flows send by, in lowercase letters, digits and dashes. New templates only. |
| **Status** | **Active**, **Draft** or **Archived**. A **Required** template stays active and has no status control. |
| **Subject** | The subject line. It can print values, such as `{{.Vars.name}}`. |
| **Body** | The MJML source, up to 16 KB. |

A **Required** template opens with a notice to keep its link variable in the
body. See [Write templates](../features/email.md#write-templates) and
[Required templates](../features/email.md#required-templates).

## Email triggers

**Settings** > **Email** > **Triggers**. Admin and super admin. Listing and
deleting triggers is free. Creating and changing one needs `email-pro`.

![The New trigger drawer: Name, When, In, Template, Send to, Recipient field, Locale and Enabled, with Cancel and Create.](images/console-settings-triggers.png)

A trigger sends a template when an entry is written or a review moves. The
list shows each trigger's **Name**, **When**, **Template** and **To**. A
disabled trigger shows **off** beside its name.

| Control | What it does | Who can use it |
|---|---|---|
| **New trigger** | Opens the trigger drawer. It shows once your tenant has an active template. | Admin, super admin, with `email-pro` |
| **Edit** *name* | Opens the drawer on that trigger. | Admin, super admin, with `email-pro` |
| **Delete** *name* | Asks **Delete trigger** *name*?, then deletes it. Mail stops going out for that event. | Admin, super admin |

Without `email-pro`, **New trigger** and **Edit** are off. A notice reads
**Triggers cannot be created or changed** and says you can still delete them.
With no active template, a notice reads **No active template** and links to
**Email templates**.

The trigger drawer holds these fields:

| Field | What it holds |
|---|---|
| **Name** | A label for the trigger. |
| **When** | The event: **A record is created**, **A record is updated**, **A record is deleted**, **A review moves to another stage** or **A review misses its deadline**. |
| **In** | The content type to watch, or **Every content type**. For a review event, the content type of the entry under review. |
| **Template** | The active template to send. The template can print the record's fields. |
| **Send to** | Fixed addresses, separated by commas. |
| **Recipient field** | A field of the record that holds an address, such as `email`. Leave it blank to send only to the fixed addresses. |
| **Locale** | The translation of the template to send. Blank sends `en`. |
| **Enabled** | A disabled trigger keeps its settings and sends nothing. |

The two address lists hold at most 50 addresses together. **Create** or
**Save** stores the trigger. To set one up, see [Mail when content
changes](../features/email.md#mail-when-content-changes).
