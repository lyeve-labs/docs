---
title: Sign-in options
description: "Compare every way people sign in to LyEve Console: passwords, magic links, OAuth, SAML, SCIM, MFA and trusted devices. Pick the one that fits."
sidebar:
  order: 7
covers:
  console: ["/admin/settings/sign-in"]
  api: ["GET /api/admin/auth/provider-window", "POST /api/admin/auth/login", "PUT /api/admin/auth/provider-window"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `saml`, `scim` or `device-fingerprint` feature for those options. Passwords, magic links, OAuth sign-in, MFA and captcha are free, and OAuth sign-in and MFA have paid parts named in the tables. See [pricing](https://lyeve.com/pricing/).

Every way of signing in ends with the same result. The person holds a LyEve
session token, the same one a password sign-in gets. Your services verify it
the same way, as [validate tokens](validate-tokens-jwks.md) shows. The options
differ in who checks the person's identity and in the extra checks before it.
Most instances combine several options: a way in, a second factor, and
something that slows down attackers.

## Ways in

| Option | Best for | Free or license | Page |
|---|---|---|---|
| Password | Every instance. The first super admin always signs in this way. | Free | [Quickstart](../getting-started/quickstart.md), and [password reset](../features/password-reset.md) for a forgotten one |
| Magic link | Occasional editors who would rather click an emailed link than keep a password. | Free | [Magic link sign-in](../features/magic-link-sign-in.md) |
| OAuth and OpenID Connect | Teams on Google Workspace, Okta, Azure AD, Keycloak or any OIDC provider. | Free with one provider. More providers, the Okta and Azure AD templates, role mapping, default roles and a backup provider need `oauth-pro` | [OAuth sign-in](../features/oauth-sign-in.md) |
| SAML | Companies whose identity provider speaks SAML 2.0, with a provider per tenant. | Requires `saml` | [SAML single sign-on](../features/saml-sso.md) |

## Accounts from your directory

| Option | Best for | Free or license | Page |
|---|---|---|---|
| SCIM provisioning | Creating, updating and removing accounts from Azure AD, Okta or another directory before anyone signs in. Pair it with SAML. | Requires `scim` | [SCIM provisioning](../features/scim-provisioning.md) |

## Accounts a tenant's provider creates

A tenant is one organization on your install, with its own users and
content. An identity provider is the service that checks who a person is,
such as Okta or Google Workspace.

SAML, OAuth, SCIM and a magic link sign-up each create accounts. Such an
account belongs to the tenant it was created in. LyEve finds it by that
tenant and its email address.

On an install with several tenants, one address can be a different account
in each tenant. A sign-up, password reset or magic link gives the same answer
whether another tenant holds the address or nobody does. An account that
signs in with a password under its own address works as before.

In the console, **Access > Users** marks these accounts with the badge
**Signs in through your identity provider**.

An address can repeat across tenants, so a session's `email` claim does not
identify an account on its own. Identify an account by its id, the `sub`
claim. See [validate tokens](validate-tokens-jwks.md#what-a-token-holds).

### Name the organization

Password sign-in, password reset and magic link take an optional `tenant`
field in the request body. Its value is the tenant's short name: lower-case
letters, digits and underscores, starting with a letter.

The tenant that the request's hostname maps to always wins over the field.
So the field counts only where the hostname names no tenant.

The console shows the field as **Organization (optional)** when it runs with
`SIGN_IN_ORGANIZATION=true`. It appears on three pages:

- **Sign in to your account**
- **Reset your password**
- **Sign in with an email link**

A reset link carries the account's tenant. With the setting on, the sign-in
page that the link leads to fills the field in. With the setting off, the
console sends no tenant, so only the hostname can name one.

### Sign-in without the provider

An account a provider signs in can also use three other ways in: a password,
a password reset or a magic link. Each tenant sets a window for these. The
window is the number of days after the account's last sign-in through its
provider. After the window passes, those ways answer as they do for an
unknown address or a wrong password.

| Setting | Values | Default |
|---|---|---|
| Days since the last provider sign-in | `0` to `365`. `0` allows sign-in through the provider only. | `30` |

Removing someone at your provider tells LyEve nothing, so the other ways
close only when the window passes. To close them at once, provision accounts
with [SCIM](../features/scim-provisioning.md). When the directory deactivates
a person, LyEve disables their account at that moment, whatever the window
says. An account that a magic link sign-up created has no provider, so the
window does not apply to it.

A tenant admin or a super admin sets the window:

<div class="paths">
<div data-path="console">

1. Sign in to the console as an admin of the tenant, or as a super admin.
2. Open **Settings > Sign-in**. The page shows the section **Without the
   identity provider**.
3. In **Days since the last provider sign-in**, enter a whole number from 0
   to 365.
4. Choose **Save**. The console confirms with **Sign-in window saved.**

![The Sign-in settings page with the section Without the identity provider, the field Days since the last provider sign-in set to 30, and the Save button.](images/sign-in-window.png)

</div>
<div data-path="api">

`$TOKEN` holds the `token` field from the answer to
`POST /api/admin/auth/login`.

```bash
curl -X PUT http://localhost:3001/api/admin/auth/provider-window \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"days": 7}'
```

The answer is the window the tenant now has:

```json
{"days":7}
```

</div>
</div>

`GET /api/admin/auth/provider-window` reads the window and answers the same
shape. A tenant that never set one answers `{"days":30}`.

Both routes need a signed-in session with the `admin` or `super_admin` role.
An API key or an admin token gets `403`. An admin acts on their own tenant. A
super admin acts on the tenant named in the `X-Tenant-ID` header.

A value that is not a whole number from 0 to 365 gets `422` with the error
`days must be a whole number from 0 to 365`. A change applies to the next
sign-in. Each change is written to the [audit log](../features/audit-log.md)
as `auth.provider_window.update`, with the old and new values.

#### Upgrading from a release before 0.55.0

The upgrade to 0.55.0 starts the window for two kinds of existing account:
accounts that OAuth created, and accounts that an active SCIM user links.
Each counts as signed in through its provider at the moment of the upgrade,
so it keeps its other ways in for one window.

An account that SAML created without SCIM starts its window at its next SAML
sign-in. Until then no window applies to it, so its password, password reset
and magic link stay open.

## Extra checks at sign-in

| Option | Best for | Free or license | Page |
|---|---|---|---|
| Multi-factor auth and passkeys | A second step after the password, or a passkey with no password at all. | Free. Enrolling a passkey needs `mfa-pro` | [Multi-factor authentication](../features/multi-factor-auth.md) |
| Trusted devices | A risk score and history for every sign-in, and blocking brute force on password, OAuth, SAML and SCIM sign-in. The score never asks for a second factor. | Requires `device-fingerprint` | [Trusted devices](../features/trusted-devices.md) |
| Captcha | A challenge after a few failed password sign-ins. | Free | [Captcha](../features/captcha.md) |

Every install also limits password sign-in, with no setup:

- Each client network address gets 5 sign-in attempts every 15 minutes.
- An account's password sign-in locks after 5 failures from one network
  address within 15 minutes, or after 50 failures from every address
  together.

See [rate limiting](../features/rate-limiting.md).

## Choose

- **A small team with no identity provider:** passwords, with
  [MFA](../features/multi-factor-auth.md) for admins and
  [captcha](../features/captcha.md) on.
- **A team that already lives in Google Workspace, Okta or Azure AD:**
  [OAuth sign-in](../features/oauth-sign-in.md). Keep one super admin with a
  password for when the provider is down. The Okta and Azure AD templates
  need `oauth-pro`.
- **An enterprise customer with a SAML directory:** [SAML](../features/saml-sso.md)
  for sign-in and [SCIM](../features/scim-provisioning.md) for accounts.
- **Editors who sign in once a month:** [magic links](../features/magic-link-sign-in.md).

Programs do not sign in. A site or app uses an
[API key](../features/api-keys.md), and a script on the Admin API uses an
[admin token](../how-to/admin-tokens.md). See
[which credential do I need](../guides/user/roles-and-permissions.md#which-credential-do-i-need).
