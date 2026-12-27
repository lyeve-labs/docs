---
title: "17. Sign-in, SSO and provisioning"
description: "Check the security controls, let people sign in with OpenID Connect or SAML, provision accounts with SCIM, and set the sign-in window and captcha."
sidebar:
  order: 17
covers:
  console:
    - "/admin/settings/security"
    - "/admin/settings/oauth"
    - "/admin/settings/saml"
    - "/admin/settings/scim"
    - "/admin/settings/sign-in"
    - "/admin/settings/captcha"
  api:
    - "GET /api/admin/security/controls"
    - "POST /api/admin/oauth-templates/apply"
    - "POST /api/admin/saml-providers"
    - "POST /api/admin/scim/providers"
    - "PUT /api/admin/auth/provider-window"
    - "PUT /api/admin/captcha/settings"
verified:
  engine: v0.69.2
  console: v0.36.0
---

The accounts you made in [lesson 16](users-and-roles.md) sign in with a password. In this
lesson you check how the engine is protected. Then you let people sign in with the account
they already have at Google or Okta, and let a directory create and remove accounts on its
own.

Sign in as a super admin. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`.

## Check which controls are on

> **Included free** on every install.

<div class="paths">
<div data-path="console">

Open **Settings** > **Security**. Four counts sit at the top: **Enforcing**, **Not
enforcing**, **Not configured** and **Not active**. Under **Controls**, each control has a
row with its state and what it protects against. A row that is not enforcing says **To turn it
on:** and what to do.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/security/controls \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `failures`, a count, and one entry per control with its `status`
(`PASS`, `WARN`, `FAIL` or `SKIP`), its `detail` and, when it is off, its `remedy`.

</div>
</div>

With a license that includes every feature, six controls are enforcing and **Data
residency** is **Not configured**. Its row says to set `INSTANCE_REGION` to the region the
engine serves. On a free install, the controls of features your license does not include
show **Not active**.

When a control is switched on and not in the request path, the page opens with **Configured
but not enforcing**. Fix that first, because the engine looks protected and is not.

![The Security page with its four counts, and the Data residency row that says how to turn it on.](./images/sign-in-and-sso-security.png)

## Sign in with Google

> **Included free** on every install, with one sign-in provider. More providers, the Okta and
> Azure AD templates, a roles claim other than `roles` and default roles other than `editor`
> need a license with the `oauth-pro` feature.

Set `LYEVE_BASE_URL` on the engine to its public address first, because every callback
address is built from it. Then create an OAuth client at Google and register
`<LYEVE_BASE_URL>/api/admin/auth/oauth/google/callback` as its redirect address.

<div class="paths">
<div data-path="console">

1. Open **Access** > **OAuth providers** and choose **New provider**.
2. Enter `google` in **Provider name**. It becomes part of the sign-in address,
   `/api/admin/auth/oauth/google`.
3. Enter `https://accounts.google.com` in **Issuer URL**.
4. Enter your client's **Client ID** and **Client secret**.
5. Leave **Scopes** (`openid, email, profile`) and **Roles claim** (`roles`) as they are
   filled in. Leave **Default roles** empty, which gives a new account the `editor` role.
6. Turn **Enabled** on and choose **Create**.

A message says **google created.**, and the row shows **Enabled**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/oauth-templates/apply \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "google", "overrides": {"client_id": "1234.apps.googleusercontent.com", "client_secret": "<client secret>", "enabled": true}}'
```

The answer is `201` with the new `provider` and the `redirect_uri` to register at Google.
Without `LYEVE_BASE_URL`, the call answers `422` and says `base_url is required`.

</div>
</div>

![Opening New provider, filling in Google's issuer and client, and enabling it.](./media/sign-in-and-sso-oauth.mp4)

Sign out and open the sign-in page. Under **or continue with**, it now offers **Sign in with
Google**. [OAuth sign-in](../features/oauth-sign-in.md) covers role mapping and what happens
when an email already has an account.

## Sign in through a SAML provider

> **Requires** a license with the `saml` feature.

You need three values from your provider: its entity ID, its single sign-on URL and its
signing certificate. Save the certificate as `okta.pem` in the current folder.

<div class="paths">
<div data-path="console">

1. Open **Access** > **SAML SSO** and choose **New provider**.
2. Pick **Okta** in **Start from**. It fills in **NameID format** and **Attribute mapping**.
3. Enter `okta` in **Name**. It is the label on the sign-in button.
4. Paste the provider's identifier into **Entity ID** and its single sign-on URL into
   **Sign-on URL**.
5. Paste the contents of `okta.pem` into **Their signing certificate**.
6. Leave **Show on the sign-in page** on and choose **Create**.

A message says **okta created.** The row links the **Metadata** you give the provider, and
**Test sign-in** tries it.

</div>
<div data-path="api">

```bash
jq -n --rawfile cert okta.pem '{
    name: "okta",
    entity_id: "http://www.okta.com/exk1a2b3c4d5e6f7g8h9",
    sso_url: "https://example.okta.com/app/example_lyeve/exk1a2b3c4d5e6f7g8h9/sso/saml",
    idp_cert: $cert,
    attributes_mapping: {email: "email", roles: "groups"},
    enabled: true
  }' |
curl -X POST http://localhost:3001/api/admin/saml-providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @-
```

The answer is `201` with the provider, the certificate the engine made for it and both
certificates' expiry dates.

</div>
</div>

A new provider starts with **Require signed assertions**, **Require a signed response** and
**Sign requests to the provider** on. The drawer keeps them on while you create it. Edit the
provider afterward to turn one off.

**Our certificate** and **Their certificate** on the row show when each one ends.
**Certificates to renew** counts a provider whose certificate ends within 30 days or has
ended. To renew ours, choose **Prepare a new certificate**, the arrows on the row. The page then lists the
provider under **Waiting to be promoted**, and the new certificate is published in the
metadata beside the current one. Once your provider trusts it, choose **Promote**. A message
says **okta is using the new certificate**.

On an install without the feature, **SAML SSO** shows a card that says it is not included in
your license.

![The SAML SSO page on a free install, with the card that says it is not included in the license.](./images/sign-in-and-sso-saml-free.png)

![The SAML SSO page on a licensed install, with the okta provider and both of its certificates.](./images/sign-in-and-sso-saml-licensed.png)

## Let a directory manage accounts

> **Requires** a license with the `scim` feature.

SCIM lets a directory such as Microsoft Entra or Okta create, update and remove accounts here
without anyone signing in. Make a long random token first. It needs at least 32 characters.

```bash
SCIM_TOKEN=$(openssl rand -hex 32)
echo "$SCIM_TOKEN"
```

<div class="paths">
<div data-path="console">

1. Open **Access** > **SCIM provisioning** and choose **New connection**.
2. Enter `entra` in **Name** and paste the token into **Bearer token**. It is stored as a
   hash, so this is the only time it can be read.
3. Leave **SAML provider** on **None**. Pick a provider there when people sign in through it
   and it should use this connection's attribute mapping. The link cannot change later.
4. Under **When the directory removes somebody**, choose **Disable the account** or **Delete
   the account**.
5. Enter your own sign-in password in **Your password**, which confirms it is you. With
   two-factor authentication on your account, the field reads **Authentication code** and
   takes the current code from your authenticator app. **Create** stays off until it is
   filled. Choose **Create**.

A message says **Created entra**. The row shows what happens to a removed account under
**Deprovisioned accounts are**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/scim/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "entra", "bearer_token": "'"$SCIM_TOKEN"'", "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. With two-factor
authentication, send the current code from your authenticator app as `mfa_code` instead.
The answer is `201`, and the only time the token comes back. A removed account is disabled
unless you send `"deprovision_action": "delete"`. A token under 32 characters answers `400`.

</div>
</div>

Okta and Microsoft Entra mark a person inactive rather than deleting them. That always
disables the account, whatever you chose.

![Opening New connection, pasting the token, choosing what a removal does and creating it.](./media/sign-in-and-sso-scim.mp4)

**Where the directory sends its requests** gives the base path the directory calls,
`/api/v1/scim/v2`, with the token as its only credential. Check that it answers:

```bash
curl http://localhost:3002/api/v1/scim/v2/Users \
  -H "Authorization: Bearer $SCIM_TOKEN"
```

The answer is a `ListResponse` with `totalResults` at `0`, because the directory has sent
nobody yet. A wrong token answers `401`.

**Rotate token**, the arrows on a connection's row, replaces the token. Enter the new one in
**New bearer token**, confirm it is you in **Your password** and choose **Save**. The old one
stops working at once, and provisioning fails until the directory holds the new one.

## Close the other ways in

> **Included free** on every install.

An account your identity provider created can also sign in with a password, reset it or ask
for an email link. It can do that only within a number of days of its last sign-in through
the provider.

<div class="paths">
<div data-path="console">

Open **Settings** > **Sign-in**. Under **Without the identity provider**, enter `7` in
**Days since the last provider sign-in** and choose **Save**. A message says **Sign-in window
saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/auth/provider-window \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"days": 7}'
```

The answer is `{"days":7}`.

</div>
</div>

The default is 30 days and the most is 365. `0` allows sign-in through the provider only.

Removing someone at your provider tells the engine nothing, so the other ways close when the
window passes. With SCIM they close at once.

## Set the tenant's captcha

> **Included free** on every install, with one captcha for the instance. A provider and keys
> of a tenant's own need a license with the `multitenant-customization` feature.

The instance captcha is set in the engine's environment, as
[Captcha](../features/captcha.md#turn-it-on) shows. This screen sets the one your tenant's own
pages and flows check. Signing in to the console always uses the instance captcha, so a wrong
key here cannot lock you out.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Captcha**. **What is checked now** names the captcha in use.
2. Under **Tenant settings**, pick **Turnstile**, **hCaptcha** or **reCAPTCHA** in
   **Provider**.
3. Enter the **Site key** and the **Secret key** from your provider's dashboard. reCAPTCHA
   also offers **Score floor**.
4. Choose **Save**. A message says **Captcha settings saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/captcha/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"provider": "hcaptcha", "site_key": "<site key>", "secret_key": "<secret key>"}'
```

The answer has `source` at `tenant` and your provider and site key under `tenant`. The secret
never comes back.

</div>
</div>

**What is checked now** then says the tenant's flows use your provider with its own keys.
**Clear tenant settings** puts the tenant back on the instance captcha and deletes the stored
secret.

Without the license, **Tenant settings** says your license does not include them, and
**Save** is off. Settings already saved still apply, and you can always clear them.

![The Captcha page on a free install, with the license note and Save turned off.](./images/sign-in-and-sso-captcha-free.png)

![The Captcha page on a licensed install, with the tenant on hCaptcha and its site key.](./images/sign-in-and-sso-captcha-licensed.png)

## Next

[18. Privacy, compliance and the audit log](privacy-and-audit.md) answers a person who asks
for their data. For depth, read [Sign-in options](../integrations/oauth-sso.md),
[OAuth sign-in](../features/oauth-sign-in.md), [SAML single sign-on](../features/saml-sso.md),
[SCIM provisioning](../features/scim-provisioning.md), [Captcha](../features/captcha.md) and
[Security controls](../trust/security-controls.md).
