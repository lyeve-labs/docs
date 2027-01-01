---
title: "Access: users, permissions, sign-in and security"
description: Every control on the console screens for accounts, roles and rules, OAuth, SAML and SCIM, the sign-in window, captcha and the security report.
sidebar:
  order: 4
covers:
  console: ["/admin/users", "/admin/settings/permissions", "/admin/settings/oauth", "/admin/settings/saml", "/admin/settings/scim", "/admin/settings/sign-in", "/admin/settings/captcha", "/admin/settings/security"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

These screens decide who can sign in, how they sign in and what each role
may do. Most of them sit in the **Access** group of the sidebar. **Sign-in**,
**Captcha** and **Security** sit under **Settings**, in the **Sign-in and
access** group of the Settings page.

**API keys** and **Admin tokens** are in the **Access** group too. They are
described in [API access and credentials](api-access-and-credentials.md).

## Who sees what

Each screen checks your role when it opens. A sidebar entry shows only while
the feature behind it runs on this engine.

| Screen | Super admin | Admin | Editor, viewer or a custom role |
|---|---|---|---|
| **Users** | Yes | No. The page answers **Only a super admin can open this page.** | No |
| **Permissions** | Yes | No. The page answers **Only a super admin can manage permissions.** | No |
| **OAuth providers** | Yes | No. The page answers **Only a super admin can open this page.** | No |
| **SAML SSO** | Yes | Opens by address, and reads only | No |
| **SCIM provisioning** | Yes | Opens by address, and reads only | No |
| **Sign-in** | Yes | Yes | No |
| **Captcha** | Yes | Yes | No |
| **Security** | Yes | No. The page answers **Only a super admin can do this.** | No |

An admin has no sidebar entry for **SAML SSO** or **SCIM provisioning**.
Type the address instead: `/admin/settings/saml` or `/admin/settings/scim`.
The screen then says that only a super admin can change it, and the write
buttons are gone.

What each screen needs from the license:

| Screen | Included free | Needs a license |
|---|---|---|
| **Users** | Three admin seats. An admin seat is an account with `admin` or `super_admin`. | A fourth admin seat needs any license that is active or in grace. |
| **Permissions** | Rules for up to three roles | More roles need the `rbac-pro` feature. |
| **OAuth providers** | One provider | More providers, and a changed **Roles claim** or **Default roles**, need `oauth-pro`. |
| **SAML SSO** | | The `saml` feature |
| **SCIM provisioning** | | The `scim` feature |
| **Captcha** | The engine's own captcha | A tenant's own provider and keys need `multitenant-customization`. |
| **Sign-in**, **Security** | Yes | |

## Users

**Access** > **Users**. Only a super admin can open it.

![Users searched for example.org: three accounts with their role badges, the Role filter on All, and the edit, key and delete icons on each row.](images/console-access-users.png)

The list shows each account's email, its roles as badges and the day it was
created. An account that your identity provider created carries the badge
**Signs in through your identity provider**. Such an account belongs to one
tenant, so the same address can appear on two rows. An account that is
switched off, such as one your identity provider deactivated, carries the
badge **Disabled** and cannot sign in.

| Control | What it does | Who can use it |
|---|---|---|
| **New user** | Opens the **New user** drawer. | Super admin |
| **Search users** | Finds accounts by email address, across every page of the list. | Super admin |
| **Role** | Chips that show **All** or one built-in role: `viewer`, `editor`, `admin`, `super_admin`. | Super admin |
| **Clear filters** | Shows when nothing matches. It clears the search and the role. | Super admin |
| Pencil icon (**Edit roles for** the address) | Opens the drawer with the account's roles. Saving a change signs the person out of every session. | Super admin |
| Person icon (**Approve** the address) | Shows on a disabled account that holds a role. It asks you to confirm, and **Approve** lets the person sign in again. | Super admin |
| Key icon (**Set password for** the address) | Opens the **Set password** drawer. | Super admin |
| Bin icon (**Delete** the address) | Asks **Delete user** with the address, then deletes the account. | Super admin |
| Pager | Pages through the accounts. | Super admin |

The search and the role filter live in the page address, so a reload or the
pager keeps them.

### New user and Edit

The **New user** drawer and the **Edit** drawer share their fields. On
**Edit**, the email is shown but cannot change, and there is no password.

| Control | What it does |
|---|---|
| **Email** | The address the person signs in with. |
| **Password** | Their first password. No email is sent, so you give it to them. The password policy applies. By default it needs at least 12 characters, with upper case, lower case and a digit, and no common password. |
| **Tenant** | Shows only on an engine with more than one tenant. The account signs in to this tenant only. |
| **Roles** | **Viewer**, **Editor**, **Admin** and **Super admin**, then each custom role. **Viewer** starts ticked. A line under each role says what it may do. |
| **Your password** | Shows once **Super admin** is ticked for an account that does not hold it yet. Your sign-in password, to confirm it is you. An account with two-factor authentication sees **Authentication code** instead. |
| **Cancel** | Closes the drawer without saving. |
| **Create** or **Save** | Creates the account, or saves its roles. |

Only an admin or a super admin can open **Content** and **Media**. So give
`admin` to anyone who edits entries in the console. A role is explained in
[Roles and permissions](../guides/user/roles-and-permissions.md#roles).

After **Create**, the console says where they sign in, such as **Created
kim.lee@example.org. They sign in at http://localhost:5690/login.** A new
admin past your seat limit is refused, and the drawer shows the numbers and a
link to upgrade.

### Set password

![The Set password drawer for ana.reyes@example.org, with a New password typed in, Remove this account's passkeys ticked and an empty Your password field.](images/console-access-users-set-password.png)

| Control | What it does |
|---|---|
| **New password** | The password to set. The engine checks it against the password policy. |
| **Remove this account's passkeys** | Also removes the account's passkeys. It starts ticked. They can add passkeys again after they sign in. |
| **Your password** | Your own sign-in password, to confirm it is you. An account with two-factor authentication sees **Authentication code** instead. A wrong answer shows its reason under the field, such as **That password is not right.** |
| **Cancel** | Closes the drawer. |
| **Set password** | Sets the password and ends every session the account holds. |

The console answers **Password set for** the address, then **Their sessions
have ended.** Deleting an account also ends its sessions at once. Its audit
trail is kept.

For each task in full, see [Manage users](../guides/user/roles-and-permissions.md#manage-users).

## Permissions

**Access** > **Permissions**. Only a super admin can open it.

![Permissions with the archivist role open: a wildcard rule that grants nothing, and a rule on trip that grants Read and masks summary.](images/console-access-permissions.png)

**Rules by role** always lists `super_admin`, `admin` and `editor`, then
each other role that a rule names. Under each role are its rules: the wildcard rule on **Every content type**, then one row
for each content type or flow. The columns are **Create**, **Read**,
**Update**, **Delete** and **Activate**, then **Field mask**.

The badge beside a role says how the rules treat it:

| Badge | Meaning |
|---|---|
| **Exempt** | `super_admin`. The rules never limit it. |
| **Allowed by default** | `admin` with no rule. It may take every action until a rule for `admin` applies. |
| **No rules** | A role with no rule. It is denied everything. |
| A count, such as **2 rules** | How many rules the role holds. |

A role with rules opens on its own. Under a content type, a gray line says
**no rule, allowed by default**, **no rule, denied** or **rule grants
nothing**.

| Control | What it does | Who can use it |
|---|---|---|
| **New role** | Opens the **New role** drawer. It is gone at the role ceiling. | Super admin |
| **Filter resources** | Shows only the rows whose content type or flow name matches. | Super admin |
| **Show resources with no rule** | Also lists the content types that use the wildcard rule, and the flows that use the **All flows** rule. | Super admin |
| A role's name | Opens or closes its rules. | Super admin |
| Plus icon on a role (**Add a content type rule for** the role) | Opens the rule drawer for a new resource. It is off for `super_admin`. | Super admin |
| Pencil or plus icon on a row (**Edit rule** or **Add rule**) | Opens the rule drawer for that content type or flow. | Super admin |
| Bin icon on a row (**Remove rule**) | Asks **Delete the rule for** the role and resource, then deletes it. | Super admin |

Any other role is listed only while a rule names it. Removing its last rule
removes the role from the list.

### New role

| Control | What it does |
|---|---|
| **Role name** | The name of the role, such as `reviewer`. Do not use `site_member`. The engine reserves it, and an account with that role alone cannot sign in. |
| **Cancel** | Closes the drawer. |
| **Create** | Creates the role with one wildcard rule that grants nothing. |

A new role can do nothing until you grant it an action.

### The rule drawer

The drawer is titled **Rule for** the role **on** the resource.

| Control | What it does |
|---|---|
| **Resource** | Shows on a new rule. Pick a content type or flow from the list. |
| **Actions allowed for** the role **on** the resource | **Create**, **Read**, **Update** and **Delete**, plus **Activate** on a flow. |
| **Field mask** | Field names, comma separated, that read responses leave out for this role. |
| **Cancel** | Closes the drawer. |
| **Create** or **Save** | Saves the rule. |
| **Delete** | Replaces **Save** when a stored rule would grant nothing. It deletes the rule. |

The drawer warns you before a save changes more than you might expect:

| Warning | When |
|---|---|
| **This rule replaces the wildcard rule on** the content type, or **the All flows rule on** the flow | That rule grants actions here. Any action you leave clear is denied on this resource. |
| **This rule replaces the default for** the role | The role is `admin`, which may use this resource by default. |
| **This rule would do nothing** | No action and no field mask, where nothing grants the role an action anyway. **Create** is off. The rule would still count against the role ceiling. |
| **This rule blocks** the role | No action and no field mask, where another rule or the default grants actions. The role is denied every action here. |

### How these rules work

A card under the table explains the marks. A filled dot is a stored grant. A
ring is a grant from the wildcard rule. A dash is a denied action. A shield marks `super_admin`, which the rules never limit. A dashed
ring marks the default for `admin` on a flow. On a closed role, a bar per
action is empty, half full or full, for no content type, some or all.

### The role ceiling

At the ceiling, **New role** is gone and the page reads **3 of 3 roles**.
Your existing roles keep working. A rule for a new role is refused with
**Role ceiling reached**, and nothing is saved. See
[The role ceiling](../features/access-rules.md#the-role-ceiling).

To write rules step by step, see [Access rules](../features/access-rules.md#in-the-console).

## OAuth providers

**Access** > **OAuth providers**. Only a super admin can open it.

![OAuth providers with Providers 3 and Enabled 1. The table lists fernwood-id as Enabled and google and keycloak as Disabled, each with its sign-in address, issuer, scopes, roles and the edit and delete icons.](images/console-access-oauth.png)

Two counts sit at the top: **Providers** and **Enabled**. Each row shows the
provider's name and an **Enabled** or **Disabled** badge. Under the name is
its sign-in address, `/api/admin/auth/oauth/` followed by the name. The row
also shows the issuer, the scopes and the roles claim. It does not show the
default roles. Read those from [the API](../features/oauth-sign-in.md#routes).

| Control | What it does | Who can use it |
|---|---|---|
| **New provider** | Opens the **New provider** drawer. | Super admin |
| **Search providers** | Narrows the list by name, issuer or client ID. | Super admin |
| Pencil icon (**Edit** the name) | Opens the provider in the drawer. | Super admin |
| Bin icon (**Delete** the name) | Asks **Delete provider** with the name, then deletes it. People who signed in through it can no longer sign in this way. | Super admin |

### The provider drawer

| Control | What it does | Default |
|---|---|---|
| **Provider name** | A lowercase name for the sign-in address. `google` gives `/api/admin/auth/oauth/google`. | Empty |
| **Issuer URL** | The provider's OpenID issuer, such as `https://accounts.google.com`. | Empty |
| **Client ID** | The client ID from the provider. | Empty |
| **Client secret** | The secret from the provider. On **Edit** it reads **New client secret**, and a blank field keeps the stored one. | Empty |
| **Scopes** | Scopes, comma separated. | `openid, email, profile` |
| **Roles claim** | The claim that carries the person's roles. Another claim needs `oauth-pro`. | `roles` |
| **Default roles** | Roles a new account gets when the claim has none. A new provider saved with this field empty gives `editor`. Other roles need `oauth-pro`. On **Edit** it opens empty, and a save keeps the stored roles unless you enter others. | Empty |
| **Enabled** | Puts the provider's button on the sign-in page. | Off |
| **Cancel** | Closes the drawer. | |
| **Create** or **Save** | Saves the provider. | |

To set one up, see [OAuth sign-in](../features/oauth-sign-in.md#in-the-console).

## SAML SSO

**Access** > **SAML SSO**. A super admin changes it. An admin can read it by
address.

![SAML SSO with fernwood-okta: the counts, Waiting to be promoted with Copy certificate and Promote, and the provider row with both certificates.](images/console-access-saml.png)

Three counts sit at the top: **Providers**, **Enabled** and **Certificates
to renew**. The last one counts providers with a certificate that has
expired or expires within 30 days.

**Waiting to be promoted** appears while a new signing certificate is staged.
The new certificate is already published in the metadata document beside the
current one. Nothing changes until you promote it.

Each row shows the provider's name and an **Enabled** or **Disabled** badge,
its entity ID, and two certificates. **Our certificate** signs our requests.
**Their certificate** checks the provider's assertions. Each shows its date
and how many days it has left.

| Control | What it does | Who can use it |
|---|---|---|
| **New provider** | Opens the **New provider** drawer. | Super admin |
| Copy icon (**Copy certificate**) | Copies the staged certificate, so you can give it to the identity provider. | Super admin, admin |
| **Promote** | Asks **Promote the new certificate for** the name. From then on every request is signed with it. | Super admin |
| **Search providers** | Finds providers by name or entity ID. | Super admin, admin |
| **Clear search** | Shows when nothing matches. It clears the search. | Super admin, admin |
| **Metadata** | Opens the provider's metadata document. | Super admin, admin |
| **Test sign-in** | Starts a sign-in through the provider. | Super admin, admin |
| Arrows icon (**Prepare a new certificate for** the name) | Stages a new certificate. It is gone while one is staged. | Super admin |
| Pencil icon (**Edit** the name) | Opens the provider in the drawer. | Super admin |
| Bin icon (**Delete** the name) | Asks **Delete SAML provider** with the name. People who sign in through it lose access, and its private key is deleted. | Super admin |
| Pager | Pages through the providers. | Super admin, admin |

Promote only after the identity provider trusts the new certificate. The
steps are in [Rotate the signing certificate](../features/saml-sso.md#rotate-the-signing-certificate).

### The provider drawer

| Control | What it does | Default |
|---|---|---|
| **Start from** | Shows on a new provider. **Okta**, **Azure AD / Entra ID** or **OneLogin** fills in the usual settings. You still copy the entity ID, sign-on URL and certificate from the provider. | **None** |
| **Name** | The label on the sign-in button, and part of the provider's addresses. | Empty |
| **Entity ID** | The identity provider's own identifier, from its metadata. | Empty |
| **Sign-on URL** | Where people are sent to sign in. | Empty |
| **Sign-out URL** | Optional. Leave it empty when the provider has no single logout. | Empty |
| **Their signing certificate** | The provider's certificate, as PEM. Every assertion is checked against it. On **Edit**, an empty field keeps the stored one. | Empty |
| **NameID format** | The identifier the assertion carries. | The email address format, `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` |
| **Attribute mapping** | One `claim=field` pair per line. A line with no equals sign is ignored. | `email=email` and `roles=groups` |
| **Require signed assertions** | Refuses an assertion that is not signed. | On. You can turn it off only on **Edit**. |
| **Require a signed response** | Refuses a response that is not signed. | On. You can turn it off only on **Edit**. |
| **Sign requests to the provider** | Signs each sign-in request we send. | On. You can turn it off only on **Edit**. |
| **Expect encrypted assertions** | Expects the provider to encrypt its assertions. | Off |
| **Show on the sign-in page** | Puts the provider's button on the sign-in page. | On |
| **Cancel** | Closes the drawer. | |
| **Create** or **Save** | Saves the provider. | |

To connect a provider, see [SAML SSO](../features/saml-sso.md#in-the-console).

## SCIM provisioning

**Access** > **SCIM provisioning**. A super admin changes it. An admin can
read it by address.

![SCIM provisioning with the Rotate the token for fernwood-directory drawer open: the warning that the old token stops at once, with New bearer token and Your password filled in.](images/console-access-scim-rotate.png)

A directory such as Okta or Microsoft Entra creates and removes accounts here
through SCIM. **Connections** counts the connections. **Where the directory
sends its requests** shows the base path, `/api/v1/scim/v2`. Give the
directory this path after your engine's address, plus a connection's bearer
token. The token is the only check these requests pass.

Each row shows the connection's name, an **Enabled** or **Disabled** badge, what happens to
a removed account (**Disabled** or **Deleted**) and when it was created.

| Control | What it does | Who can use it |
|---|---|---|
| **New connection** | Opens the **New connection** drawer. | Super admin |
| **Copy base path** | Copies `/api/v1/scim/v2`. | Super admin, admin |
| **Search connections** | Finds connections by name. | Super admin, admin |
| **Clear search** | Shows when nothing matches. It clears the search. | Super admin, admin |
| Arrows icon (**Rotate the token for** the name) | Opens the **Rotate token** drawer. | Super admin |
| Bin icon (**Delete** the name) | Asks **Delete SCIM connection** with the name. The directory can no longer create or remove accounts. Accounts it created stay as they are. | Super admin |
| Pager | Pages through the connections. | Super admin, admin |

Creating a connection and rotating its token ask you to confirm it is you.
Enter your sign-in password in **Your password**. An account with two-factor
authentication sees **Authentication code** instead and enters the current
code from its authenticator app. A wrong answer shows its reason under the
field, such as **That password is not right.**

### New connection

| Control | What it does |
|---|---|
| **Name** | Which directory this is. Only this screen shows it. |
| **Bearer token** | A token of at least 32 characters. It is stored as a hash, so copy it into the directory now. A shorter one is refused. |
| **SAML provider** | Shows while SAML SSO runs. Sign-in through the chosen provider uses this connection's attribute mapping. The link cannot change later. |
| **When the directory removes somebody** | **Disable the account** keeps it and its history, and it can no longer sign in. **Delete the account** removes it and its history for good. |
| **Act on removals** | Always on, and cannot be turned off. Okta and Microsoft Entra mark a person inactive instead of deleting them, which always disables the account. |
| **Your password** or **Authentication code** | Confirms it is you. |
| **Cancel** | Closes the drawer. |
| **Create** | Creates the connection. It stays off while the confirmation field is empty. The console answers **Created** and the name. |

### Rotate token

The drawer warns that the old token stops working as soon as you save.
Provisioning then fails until the directory has the new token.

| Control | What it does |
|---|---|
| **New bearer token** | The new token, at least 32 characters. |
| **Your password** or **Authentication code** | Confirms it is you. |
| **Cancel** | Closes the drawer and keeps the old token. |
| **Save** | Replaces the token. It stays off while the confirmation field is empty. The console answers **Rotated the token for** the name. |

The steps are in [SCIM provisioning](../features/scim-provisioning.md#rotate-the-token).

## Sign-in

**Settings** > **Sign-in**. An admin or a super admin can open it.

An account that your identity provider created can also sign in with a
password, reset its password or ask for an email link. It may do so only
for a number of days after its last sign-in through the provider. When you
remove someone in the provider, these ways in close once the window passes.
With SCIM provisioning, they close at once.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the Settings page. | Admin, super admin |
| **Days since the last provider sign-in** | The window, from 0 to 365 days. `0` allows sign-in through the provider only. The default is 30. | Admin, super admin |
| **Save** | Saves the window. The console answers **Sign-in window saved.** | Admin, super admin |

See [Sign-in without the provider](../integrations/oauth-sso.md#sign-in-without-the-provider).

## Captcha

**Settings** > **Captcha**. An admin or a super admin can open it.

This screen sets the captcha for this tenant's own pages and flows. Signing
in to the console always uses the engine's own captcha, so a wrong key here
cannot lock you out.

**What is checked now** says which captcha this tenant's flows use. It reads
**Tenant settings** or **Engine settings**. Without a license that has
`multitenant-customization`, the screen says so, and **Save** is off.
Settings saved before still apply, and you can still clear them.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the Settings page. | Admin, super admin |
| **Provider** | **Turnstile**, **hCaptcha** or **reCAPTCHA**. | Admin, super admin |
| **Site key** | The public key the widget loads with. | Admin, super admin |
| **Secret key** | The provider's secret. It is stored encrypted and never shown. Once one is stored, an empty field keeps it. | Admin, super admin |
| **Score floor** | Shows for **reCAPTCHA**. A check that scores below this number, from 0 to 1, fails. Empty uses the provider's default. | Admin, super admin |
| **Save** | Saves the tenant's settings. The console answers **Captcha settings saved.** | Admin, super admin, with `multitenant-customization` |
| **Clear tenant settings** | Shows once tenant settings are saved. It asks **Clear the tenant captcha settings?**, then the tenant goes back to the engine's captcha and the stored secret is deleted. | Admin, super admin |

See [Give a tenant its own captcha](../features/captcha.md#give-a-tenant-its-own-captcha).

## Security

**Settings** > **Security**. Only a super admin can open it.

This screen reports which security controls protect this engine right now.
It checks each time the page opens, so a feature that a new license turned on
shows without a restart.

Four counts sit at the top:

| Count | Meaning |
|---|---|
| **Enforcing** | The control is on and in the path of every request. |
| **Not enforcing** | The control is switched on, but requests do not pass through it. |
| **Not configured** | The control is built in but needs a setting before it works. |
| **Not active** | The control is not part of this engine. |

A red banner, **Configured but not enforcing**, appears when any control is
**Not enforcing**. The engine looks protected and is not, so fix that first.

**Controls** lists **Not enforcing** first, then **Not configured**, then
**Enforcing**, then **Not active**. Each row names the control, shows its
badge and says what it protects against. A control that needs a setting says
what to do below that, after **To turn it on:**. For example, **Data
residency** reads **Set INSTANCE_REGION to the region this engine serves.**

The controls are **PII masking**, **Data residency**, **Rate limiting**,
**Quotas**, **Web application firewall**, **Multi-factor authentication**
and **Session anomaly and brute force**. The time of the check is at the
bottom.

The only control on the screen is **Settings**, which goes back to the
Settings page. To read each control, see
[Is it enforcing?](../trust/security-controls.md#is-it-enforcing)
