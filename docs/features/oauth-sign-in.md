---
title: OAuth sign-in
description: Let your team sign in to LyEve Console with Google, Okta, Azure AD, Keycloak or any OpenID Connect provider.
sidebar:
  order: 49
covers:
  console: ["/admin", "/admin/settings/oauth"]
  api:
    - "DELETE /api/admin/account-links/{id}"
    - "DELETE /api/admin/oauth-providers/{id}"
    - "GET /api/admin/account-links"
    - "GET /api/admin/account-links/{id}"
    - "GET /api/admin/auth/oauth-providers"
    - "GET /api/admin/auth/oauth/{provider}"
    - "GET /api/admin/auth/oauth/{provider}/callback"
    - "GET /api/admin/oauth-providers"
    - "GET /api/admin/oauth-providers/health"
    - "GET /api/admin/oauth-templates"
    - "GET /api/admin/oauth-templates/{key}"
    - "PATCH /api/admin/account-links/{id}/primary"
    - "POST /api/admin/account-links/resolve"
    - "POST /api/admin/oauth-providers"
    - "POST /api/admin/oauth-providers/{id}/circuit/reset"
    - "POST /api/admin/oauth-templates/apply"
    - "PUT /api/admin/oauth-providers/{id}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, with one sign-in provider per install, added by hand or from the Google, GitHub and Apple templates. More providers, the Okta and Azure AD templates, role mapping and a backup provider need a license with the `oauth-pro` feature. See [pricing](https://lyeve.com/pricing/).

OAuth sign-in puts a **Sign in with** button on LyEve Console's login page
for each identity provider you configure. An identity provider is the
service that already holds your team's accounts, such as Google Workspace or
Okta. Your team signs in with the account they use at work. LyEve creates
their console account the first time they arrive.

:::tip[Best for]
- **A team on Google Workspace, Okta or Azure AD.** People sign in with the
  account their company manages. Once the company turns that account off,
  they cannot sign in again. Okta and Azure AD need `oauth-pro`.
- **A self-hosted identity server.** Keycloak, Authentik, Zitadel or any other
  OpenID Connect provider, added by its issuer URL.
- **Fewer passwords to manage.** An account created through a provider starts
  with no password. The login page refuses every password for it until the
  person sets one through [password reset](password-reset.md).
- **Staying up when a provider is down.** With `oauth-pro`, a backup provider
  takes over while the first one keeps failing.
:::

:::note[Use something else when]
- Your identity provider speaks SAML 2.0 only. Use
  [SAML single sign-on](saml-sso.md).
- You want accounts created and removed from your directory before anyone
  signs in. Add [SCIM provisioning](scim-provisioning.md).
- You want sign-in without any provider. [Magic link sign-in](magic-link-sign-in.md)
  is free.
:::

## In the console

Open **Access > OAuth providers**. Only a super admin sees this entry. The
page counts your **Providers** and how many are **Enabled**. Its table lists
each provider with its sign-in path, **Issuer**, **Scopes** and **Roles**,
and an **Enabled** or **Disabled** badge.

1. Choose **New provider**. The **New provider** panel opens.
2. Fill in **Provider name**, **Issuer URL**, **Client ID** and **Client
   secret**. Your identity provider gives you the client ID and secret when
   you register LyEve with it.
3. Leave **Scopes** and **Roles claim** as they open: `openid, email, profile`
   and `roles`. **Default roles** opens empty, and left empty it gives a new
   account the `editor` role. Changing the roles claim or the default roles
   needs `oauth-pro`.
4. Turn on **Enabled**. It is off when the panel opens, and a disabled
   provider gets no button on the login page.
5. Choose **Create**. The panel closes, and the table shows the new provider
   with an **Enabled** badge.

To change a provider, choose the pencil on its row. The **Edit** panel
names the provider, and its secret field is **New client secret**. Leave it
blank to keep the stored secret, then choose **Save**. **Default roles** opens
empty here too, and a save keeps the stored roles unless you enter others.
The trash icon deletes a provider after you confirm. Templates and the backup
provider are set over the API below.

![Access > OAuth providers listing google and keycloak, both disabled, with their issuers, scopes and roles.](images/oauth-sign-in.png)

![The New provider panel with Provider name, Issuer URL, Client ID and Client secret, Scopes prefilled with openid, email, profile, Roles claim roles, Default roles empty, and the Enabled switch off.](images/oauth-sign-in-new-provider.png)

## How it works

| Step | What happens |
|---|---|
| Start | The browser opens `/api/admin/auth/oauth/{provider}`, and LyEve redirects it to the provider. |
| Sign in | The person signs in at the provider. |
| Callback | The provider sends the browser to `/api/admin/auth/oauth/{provider}/callback`. LyEve checks the answer and creates the account on a first visit. |
| Session | LyEve sets the session cookie and redirects to `/admin`. |

What you can rely on:

- The sign-in uses the authorization code flow with PKCE and a CSRF `state`.
  An OpenID Connect provider also gets an OIDC `nonce`. LyEve checks the ID
  token's signature, issuer, audience and expiry before anyone is signed in.
- A GitHub provider issues no ID token. LyEve reads the account from
  GitHub's API instead and accepts only its primary address.
- A provider must report the email as verified. An unverified email is refused.
- A provider can never grant `admin` or `super_admin`. Those roles are dropped
  from whatever the provider sends.
- An existing user keeps the roles stored in LyEve. A provider's roles apply
  only when the sign-in creates the user.
- An account OAuth creates belongs to the tenant it signed up in. See
  [accounts a tenant's provider creates](../integrations/oauth-sso.md#accounts-a-tenants-provider-creates).
- Each sign-in through the provider keeps that account's password, reset and
  magic link sign-ins open for the tenant's
  [sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider).
- Client secrets are encrypted at rest and never returned by any route.
- A session from OAuth sign-in lasts `JWT_EXPIRY_SECS` and comes with no
  refresh token. The person signs in again when it ends.

## Turn it on

1. Check what your tier allows in [free and oauth-pro](#free-and-oauth-pro).
2. Set `LYEVE_BASE_URL` to the public address of the instance, such as
   `https://lyeve.example.com`. Every callback address is built from it, never
   from the request's `Host` header. Without it, every sign-in answers `503`.
3. Set `SECURE_COOKIE=true` when the instance is served over HTTPS.
4. Restart the instance, then add a provider in the console or with the
   API below.

## Try it

This adds Google as the install's provider. Before you start:

- In the Google Cloud console, create an OAuth client of type Web
  application. Google shows its client ID and client secret on the
  Credentials page.
- Register `<LYEVE_BASE_URL>/api/admin/auth/oauth/google/callback` as the
  client's authorized redirect URI.
- Sign in to LyEve as a super admin.

<div class="paths">
<div data-path="console">

1. Open **Access > OAuth providers** and choose **New provider**.
2. Enter `google` in **Provider name** and `https://accounts.google.com` in
   **Issuer URL**.
3. Paste your Google client's ID into **Client ID** and its secret into
   **Client secret**.
4. Leave **Scopes**, **Roles claim** and **Default roles** as they open.
5. Turn on **Enabled** and choose **Create**. The table shows `google` with
   an **Enabled** badge.

![Opening New provider, filling in Google's issuer and client, and enabling it.](../tutorial/media/sign-in-and-sso-oauth.mp4)

</div>
<div data-path="api">

You need a super admin session token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one. These
routes refuse an admin token.

1. List the templates. A template fills in a provider's issuer, scopes and
   roles for you:

   ```bash
   curl http://localhost:3001/api/admin/oauth-templates \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer's `data` list holds five templates: `google`, `github`,
   `okta`, `azuread` and `apple`. Each names the `fields` you fill in, and
   `okta` and `azuread` carry `"capability": "oauth-pro"`.

2. Read the Google template and the callback address to register:

   ```bash
   curl http://localhost:3001/api/admin/oauth-templates/google \
     -H "Authorization: Bearer $TOKEN"
   ```

   The answer holds the `template` and a `redirect_uri` built from
   `LYEVE_BASE_URL`, such as
   `https://lyeve.example.com/api/admin/auth/oauth/google/callback`. Without
   `LYEVE_BASE_URL` the answer is `409`:

   ```json
   {"code":"oauth.base_url_required","error":"OAuth is not configured: set base_url in configuration"}
   ```

3. Apply the template with your client's values. `hosted_domain` is
   optional and admits only accounts of that Google Workspace domain:

   ```bash
   curl -X POST http://localhost:3001/api/admin/oauth-templates/apply \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"key": "google", "overrides": {"client_id": "1234.apps.googleusercontent.com", "client_secret": "<your-client-secret>", "hosted_domain": "example.com", "enabled": true}}'
   ```

   The answer is `201`:

   ```json
   {
     "provider": {
       "id": "52725026-7531-4c57-a503-0f92078f2a09",
       "name": "google",
       "client_id": "1234.apps.googleusercontent.com",
       "issuer_url": "https://accounts.google.com",
       "scopes": ["openid", "email", "profile"],
       "roles_claim": "roles",
       "default_roles": ["editor"],
       "enabled": true,
       "hosted_domain": "example.com",
       "kind": "oidc",
       "org": "",
       "created_at": "2026-12-18T04:33:07.382146055Z",
       "updated_at": "2026-12-18T04:33:07.382146055Z"
     },
     "redirect_uri": "https://lyeve.example.com/api/admin/auth/oauth/google/callback",
     "template": "google"
   }
   ```

   A provider made from a template is disabled unless `overrides` holds
   `"enabled": true`. A second provider with the same name answers `409`.

</div>
</div>

Check what the login page will offer. This route is public and needs no
token:

```bash
curl http://localhost:3001/api/admin/auth/oauth-providers
```

```json
[{"name":"google"}]
```

Open the console's login page. Under **or continue with** it shows
**Sign in with Google**, which sends the browser to Google.

## Free and oauth-pro

| | Free | With `oauth-pro` |
|---|---|---|
| Providers | 1 per install, enabled or not | Unlimited |
| Templates | `google`, `github` and `apple`, or any OpenID Connect issuer by hand | Also `okta` and `azuread` |
| Roles | The `roles` claim and the `editor` default role | Any `roles_claim` and any `default_roles` |
| Failover | Health checks and the circuit reset | Also a `backup_provider_id` |

Providers belong to the instance, because the callback address is the
instance's. Every tenant shares the one free provider. Updating, disabling
and deleting a provider, the health view and every account link route are
free.

The license is read on every request. When a license lapses, a provider set
up with `oauth-pro` keeps signing people in with what it stored. Only a new
provider or a change to a paid option is refused. A second provider on a
free install answers `402`:

```json
{"error": "cap_exceeded", "cap": "oauth.providers", "limit": 1, "current": 1, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-oauth-pro&utm_campaign=oauth.providers&utm_medium=product&utm_source=admin"}
```

A paid template or option answers `402` with
`{"error": "payment_required", "plugin": "oauth", "feature": "feature:oauth-pro", "upgrade_url": ""}`.

## Choose a template

| Template | Fields in `overrides` |
|---|---|
| `google` | `client_id`, `client_secret`, optional `hosted_domain` |
| `github` | `client_id`, optional `client_secret` and `org` |
| `okta` | `domain`, `client_id`, `client_secret`, optional `authorization_server`. Needs `oauth-pro`. |
| `azuread` | `tenant_id` (a directory id, `common` or `consumers`), `client_id`, `client_secret`. Needs `oauth-pro`. |
| `apple` | `client_id` (the Service ID), `client_secret`, `team_id`, `key_id` |

Every template also takes `name`, to save the provider under another name,
and `enabled`. The callback path uses the name. With `name` set, register
the `redirect_uri` from the apply answer.

Two optional fields limit who can sign in:

- `hosted_domain` on `google` admits only accounts of that Google Workspace
  domain. A personal Google account is refused.
- `org` on `github` admits only active members of that GitHub organization.
  Sign-in then also asks GitHub for the `read:org` scope.

:::caution
Set one of these limits on every Google or GitHub provider. Without a limit,
anyone with a Google account or a GitHub account can sign in. Their first
sign-in creates an account for them with the provider's default roles, which
is `editor` on the free tier.
:::

A `github` provider leaves out `client_secret` when it is a GitHub App,
which signs in with PKCE alone.

:::caution
Apple expects a client secret that is a token signed with your private key.
The `apple` template asks for the private key and says it builds that token,
but it does not. It sends `client_secret` as it is, and it discards
`team_id` and `key_id`. Sign-in fails at the token exchange with
`502 token exchange failed`.
:::

## Add any OpenID Connect provider

First register `<LYEVE_BASE_URL>/api/admin/auth/oauth/<name>/callback` as
the redirect address with your provider. `<name>` is the provider name you
give it in LyEve below.

<div class="paths">
<div data-path="console">

1. On **Access > OAuth providers**, choose **New provider**.
2. Enter `keycloak` in **Provider name**.
3. Enter the realm's address in **Issuer URL**, such as
   `https://sso.example.com/realms/staff`.
4. Paste the client's ID and secret from Keycloak into **Client ID** and
   **Client secret**.
5. Turn on **Enabled** and choose **Create**. The table shows `keycloak`
   with an **Enabled** badge.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/oauth-providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "keycloak",
    "client_id": "lyeve-admin",
    "client_secret": "<your-client-secret>",
    "issuer_url": "https://sso.example.com/realms/staff",
    "roles_claim": "roles",
    "default_roles": ["editor"],
    "enabled": true
  }'
```

The answer is `201` with the saved provider, in the shape of the `provider`
object above. Leave out `enabled` and the provider is saved turned off.

</div>
</div>

LyEve refuses an issuer address that is private, internal or does not
resolve, with `400`.

<details>
<summary>Provider fields</summary>

| Field | Meaning | Default |
|---|---|---|
| `name` | The provider's name in the sign-in URL. Lowercased, spaces become `_` | required |
| `client_id`, `client_secret` | The client registered with the provider | `client_id` required |
| `issuer_url` | The provider's OIDC issuer. An address that is private, internal or does not resolve is refused | required for `oidc` |
| `kind` | `oidc`, or `github` for GitHub. Fixed once the provider exists | `oidc` |
| `scopes` | Scopes to request | `["openid", "email", "profile"]` |
| `roles_claim` | The ID token claim that carries roles. Another claim needs `oauth-pro` | `roles` |
| `default_roles` | Roles a new user gets when the provider sends none. Other roles need `oauth-pro` | `["editor"]` |
| `hosted_domain` | `oidc` only: admit only accounts whose ID token carries this domain | none |
| `org` | `github` only: admit only active members of this organization | none |
| `enabled` | Whether the login page offers it | `false` |
| `backup_provider_id` | Another provider to send sign-ins to while this one is failing. Needs `oauth-pro`. Send `""` in a `PUT` to remove the backup, which needs no license | none |

A `PUT` changes only the fields you send, so the stored secret stays unless
you send a new one.

</details>

## When an email already has an account

A provider identity may sign in for the first time with the email of an
existing user in the same tenant. LyEve refuses that sign-in with `409`. An
address that only another tenant holds is not a conflict, and the sign-in
creates an account of this tenant's own.

LyEve never links an existing account on its own. Otherwise someone holding
that email at another provider could take the account over. Sign in through
a provider before creating a password account for the same person, or remove
the password account first.

A link ties one LyEve user to one identity at one provider. Links belong to a
tenant, and a user can hold several. A super admin reads them under
`/api/admin/account-links` and can unlink one, make one primary, or move an
identity to another user.

<details>
<summary>Manage account links</summary>

List a user's links with `GET /api/admin/account-links?user_id=<user id>`.
The answer's `data` list holds each link's `id`, `provider_name`,
`provider_sub` and `provider_email`.

Unlinking takes a CSRF token. Read the link first, which sets a `csrf_token`
cookie. Then send the same value back as the cookie and the `X-CSRF-Token`
header:

```bash
curl -c jar -H "Authorization: Bearer $TOKEN" \
  http://localhost:3001/api/admin/account-links/$LINK_ID
curl -b jar -X DELETE -H "Authorization: Bearer $TOKEN" \
  -H "X-CSRF-Token: $(awk '/csrf_token/ {print $7}' jar)" \
  http://localhost:3001/api/admin/account-links/$LINK_ID
```

```json
{"message":"unlinked"}
```

A user's last link cannot be removed: that answers `409`.

`PATCH /api/admin/account-links/{id}/primary` with `{"user_id": "<user id>"}`
makes a link primary and answers `{"message": "primary set"}`. A link made at
sign-in is not primary until you do this.

`POST /api/admin/account-links/resolve` moves an identity to another user:

```json
{
  "provider_name": "google",
  "provider_sub": "109876543210",
  "target_user_id": "5f0c7b1e-1d2a-4c3b-9e8f-0a1b2c3d4e5f",
  "source_user_id": "8a9b0c1d-2e3f-4a5b-8c7d-6e5f4a3b2c1d"
}
```

The answer is `{"message": "conflict resolved"}`.

:::danger
Resolve moves every link the source user holds to the target user, then
deletes the source user.
:::

</details>

## Keep sign-in up when a provider fails

LyEve checks each enabled OpenID Connect provider's discovery address every
30 seconds. A GitHub provider has no discovery address, so only its
sign-ins count.

`GET /api/admin/oauth-providers/health` returns a `providers` list, one entry
per provider. Each entry carries `healthy`, `latency_ms`, `last_checked_at`,
`last_error` and a `circuit`. The circuit's `state` is `closed`, `open` or
`half_open`. It is empty until the provider is first checked, and a disabled
provider is never checked.

1. After five failures in a row, each within 60 seconds of the last, the
   state turns `open`.
2. While it is open, a sign-in goes to the provider's `backup_provider_id`
   (set with `oauth-pro`). The backup must be enabled and have the same
   `hosted_domain` and `org`. Without such a backup, the sign-in still goes
   to the provider itself.
3. After 30 seconds the next sign-in tries the provider again. A success
   closes the circuit.

`POST /api/admin/oauth-providers/{id}/circuit/reset` sets the state back to
`closed` at once and answers `{"message":"circuit reset","state":"closed"}`.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `LYEVE_BASE_URL` | Public address the callback is built from. Required. | unset |
| `SECURE_COOKIE` | Marks the sign-in and session cookies `Secure`. Set `true` behind HTTPS. | `false` |
| `JWT_EXPIRY_SECS` | Lifetime of the session a sign-in creates. | `900` |
| `OAUTH_HEALTH_CHECK_TIMEOUT` | Whole seconds the health check waits for a provider. Read from the environment only. | `5` |

If you set `LYEVE_PLUGINS`, include `oauth` in it.

## Routes

Every route that needs a role takes a signed-in session. An admin token is
refused on them with `403`.

<details>
<summary>Sign-in, providers, templates and links</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/auth/oauth-providers` | public | Names of enabled providers, for login buttons |
| `GET` | `/api/admin/auth/oauth/{provider}` | public | Start sign-in. Redirects the browser to the provider |
| `GET` | `/api/admin/auth/oauth/{provider}/callback` | public | Where the provider sends the browser back |
| `GET` | `/api/admin/oauth-providers` | `admin` | List providers, paginated |
| `POST` | `/api/admin/oauth-providers` | `super_admin` | Add a provider. `201` |
| `PUT` | `/api/admin/oauth-providers/{id}` | `super_admin` | Change a provider |
| `DELETE` | `/api/admin/oauth-providers/{id}` | `super_admin` | Remove a provider. `200` with `{"message": "deleted"}` |
| `GET` | `/api/admin/oauth-providers/health` | `admin` | Whether each provider is reachable |
| `POST` | `/api/admin/oauth-providers/{id}/circuit/reset` | `super_admin` | Mark a failing provider usable again |
| `GET` | `/api/admin/oauth-templates` | `admin` | List the templates |
| `GET` | `/api/admin/oauth-templates/{key}` | `admin` | Read one template and its callback address |
| `POST` | `/api/admin/oauth-templates/apply` | `super_admin` | Add a provider from a template. `201` |
| `GET` | `/api/admin/account-links?user_id={id}` | `admin` | The provider identities linked to a user |
| `GET` | `/api/admin/account-links/{id}` | `admin` | Read one link |
| `DELETE` | `/api/admin/account-links/{id}` | `super_admin` | Unlink an identity |
| `PATCH` | `/api/admin/account-links/{id}/primary` | `super_admin` | Make a link the user's primary one |
| `POST` | `/api/admin/account-links/resolve` | `super_admin` | Move an identity's links to another user |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `503` | `OAuth sign-in is not available on this engine` | A sign-in step ran while `LYEVE_BASE_URL` is not set. |
| `409` | `OAuth is not configured: set base_url in configuration`, code `oauth.base_url_required` | A template was read while `LYEVE_BASE_URL` is not set. |
| `403` | `email address is not verified by the identity provider` | The provider sent an unverified email. |
| `409` | `an account with this email already exists; please log in with your existing credentials and link this provider from your account settings` | See [when an email already has an account](#when-an-email-already-has-an-account). |
| `502` | `failed to reach identity provider` or `token exchange failed` | The provider is down or the client credentials are wrong. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `404` | `provider not found` | No enabled provider has that name. |
| `400` | `state mismatch: possible CSRF` | The browser came back with another sign-in's state. |
| `400` | `missing oauth state` | The sign-in cookies expired or were blocked. They last ten minutes. |
| `400` | `oauth error: <code>` | The provider refused the sign-in and said why. |
| `401` | `authentication failed` | The account is disabled. |
| `403` | `identity token validation failed` | The ID token did not verify. |
| `403` | `this account is not in the domain allowed to sign in` | The account is outside the provider's `hosted_domain`. |
| `403` | `this account is not a member of the organization allowed to sign in` | The GitHub account is not an active member of the provider's `org`. |
| `404` | `template not found` | No template has that key. |
| `409` | `failed to save provider` | Another provider already has that name. |
| `422` | `name, client_id, and issuer_url are required` | A provider was created without them. |
| `422` | `template application failed` | A template was applied without one of its required fields. |
| `422` | `base_url is required for redirect URI computation: set base_url in configuration or provide it in the request body` | A template was applied while `LYEVE_BASE_URL` is not set and the body holds no `base_url`. |
| `422` | `hosted_domain applies to the google template only` or `org applies to the github template only` | A limit was sent to a template that does not take it. |
| `400` | `issuer_url is not allowed (blocked destination)` | The issuer is private, internal or does not resolve. |
| `409` | `the source user's erasure is not complete` | An account link was resolved while the source user's personal data was still being erased. Finish the erasure, then resolve again. |
| `409` | `cannot unlink last account: user must have at least one linked provider` | Unlinking a user's only link. |
| `402` | `cap_exceeded` | A second provider without `oauth-pro`. |
| `402` | `payment_required` | The Okta or Azure AD template, role mapping or a backup provider without `oauth-pro`. |

</details>

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [SAML single sign-on](saml-sso.md): for SAML 2.0 identity providers.
- [Multi-factor authentication](multi-factor-auth.md): a second step for
  password sign-in.
- [Validate tokens with JWKS](../integrations/validate-tokens-jwks.md): check
  the session token in your own services.
