---
title: SAML single sign-on
description: Let your team sign in to LyEve Console through Okta, Azure AD, OneLogin or any SAML 2.0 provider. Rotate the signing certificate without downtime.
sidebar:
  order: 61
covers:
  console: ["/admin", "/admin/settings/saml"]
  api:
    - "DELETE /api/admin/saml-providers/{id}"
    - "GET /api/admin/auth/saml-providers"
    - "GET /api/admin/auth/saml/{provider}"
    - "GET /api/admin/auth/saml/{provider}/metadata"
    - "GET /api/admin/saml-providers"
    - "GET /api/admin/saml-templates"
    - "GET /api/admin/saml-templates/{key}"
    - "POST /api/admin/auth/saml/{provider}/acs"
    - "POST /api/admin/saml-providers"
    - "POST /api/admin/saml-providers/{id}/prepare-cert"
    - "POST /api/admin/saml-providers/{id}/rollover-cert"
    - "POST /api/admin/saml-templates/apply"
    - "PUT /api/admin/saml-providers/{id}"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Requires** a license with the `saml` feature. See [pricing](https://lyeve.com/pricing/).

SAML single sign-on lets your team sign in to LyEve Console through your
company's identity provider, such as Okta. The identity provider (IdP) is the
service that knows your people and checks their passwords. LyEve is the
service provider (SP): it sends people to the IdP, checks the signed answer
that comes back, and starts a console session. Each tenant has its own
providers.

:::tip[Best for]
- **Companies that manage access in Okta, Azure AD or OneLogin.** Templates
  hold the settings each of those expects.
- **Access that follows employment.** Turn a person off at the provider and
  they can no longer sign in through it. Their other ways in, such as a magic
  link, close when the tenant's
  [sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider)
  passes. Add [SCIM provisioning](scim-provisioning.md) or disable the account
  in LyEve to close them at once.
- **Several customers on one instance.** Each tenant brings its own identity
  provider.
- **Certificate rotation without an outage.** Stage the next certificate,
  let the provider read it, then promote it.
:::

:::note[Use something else when]
- Your provider speaks OpenID Connect. [OAuth sign-in](oauth-sign-in.md) is
  simpler to set up.
- You want the directory to create and remove accounts before anyone signs in.
  Add [SCIM provisioning](scim-provisioning.md) next to SAML.
:::

## In the console

Open **Access > SAML SSO**. Three counts sit at the top: **Providers**,
**Enabled** and **Certificates to renew**. The last one counts certificates
that are expired or close to expiry.

The **Providers** table lists each provider with its entity ID and two expiry
dates:

- **Our certificate** is the one LyEve signs its requests with.
- **Their certificate** is the one the provider signs its answers with.

Under each name, **Metadata** opens LyEve's metadata document for that
provider, and **Test sign-in** starts a sign-in through it.

- **New provider** opens a form for the values your identity provider gives
  you. **Start from** offers templates for Okta, Azure AD / Entra ID and
  OneLogin. A template fills **NameID format**, **Attribute mapping** and
  **Expect encrypted assertions**. It also puts a hint under **Their signing
  certificate** that says where that provider shows its certificate.
- **Prepare a new certificate**, the round-arrow button on a row, starts a
  certificate rotation. The new certificate waits under **Waiting to be
  promoted** until you choose **Promote**.

Only a super admin sees the buttons that add, change or remove a provider.
An admin sees the list at `/admin/settings/saml`, though their menu does not
show the page.

![Access > SAML SSO with two providers and their certificate expiry dates, and a new certificate for azure-ad waiting to be promoted.](images/saml-sso.png)

## How it works

| Step | What happens |
|---|---|
| Start | The browser opens `/api/admin/auth/saml/{provider}`. LyEve redirects it to the provider with a signed request. |
| Sign in | The person signs in at the provider. |
| Assertion | The provider posts its answer, the assertion, to `/api/admin/auth/saml/{provider}/acs`. LyEve checks it and finds or creates the tenant's account by email. |
| Session | LyEve sets the session cookie and redirects to `/admin`, or to the path given in `?redirect=`. |

What you can rely on:

- Sign-in starts from LyEve. An answer the provider sends without a request
  from LyEve is refused.
- Each assertion is accepted once. A replayed assertion is refused with `409`.
- An answer larger than 1 MiB, or one carrying a `DOCTYPE` or entity
  declaration, is refused.
- The provider can never grant `admin` or `super_admin`. Those roles are
  dropped. A new user with no other role gets `editor`.
- LyEve signs its requests with a certificate it generates for each provider,
  valid for one year. The private key is encrypted at rest and never returned.
- A sign-in for an email that already has an account in the tenant signs in to
  that account, with the roles stored in LyEve. The provider decides who may
  claim which email, so connect only a provider you trust with every account
  in the tenant.
- An account SAML creates belongs to the tenant whose provider signed it in.
  An address another tenant holds is a separate account there, and the answer
  is the same as for an address nobody holds. See
  [accounts a tenant's provider creates](../integrations/oauth-sso.md#accounts-a-tenants-provider-creates).
- A SAML sign-in never signs in an account that holds `super_admin`. It is
  refused as a failed sign-in is.

## Turn it on

1. Run with a license that carries `saml`. See
   [licensing and tiers](../concepts/licensing-and-tiers.md).
2. Set `LYEVE_BASE_URL` to the public address of the instance, such as
   `https://cms.example.com`. LyEve builds the addresses it gives the provider
   from it. In production, sign-in refuses to start without it.
3. Serve the instance over HTTPS and set `SECURE_COOKIE=true`. The cookie that
   ties the provider's answer to the sign-in LyEve started is always marked
   `Secure`. A browser keeps it only over HTTPS or on `localhost`.
4. Restart the instance.
5. Add a provider in the console or with the API, as
   [Try it](#try-it) shows.
6. Give your provider the addresses in
   [Register LyEve with the provider](#register-lyeve-with-the-provider).

On an instance with several tenants, the sign-in routes take the tenant from
the domain the request arrives on. Map a domain to each tenant that uses SAML.
See [tenants](tenants.md).

## Try it

This example adds Okta as a provider named `okta`. You need three values from
the SAML app in your Okta account:

- the identity provider issuer, which LyEve calls the **Entity ID**
- the single sign-on URL, which LyEve calls the **Sign-on URL**
- the X.509 signing certificate, as a PEM file that starts with
  `-----BEGIN CERTIFICATE-----`

Okta asks for LyEve's addresses while you create that app. They depend only
on the provider's name, so you can enter them first. The table in
[Register LyEve with the provider](#register-lyeve-with-the-provider) lists
them.

Sign in as a super admin. Only a super admin can add a provider.

<div class="paths">
<div data-path="console">

1. Open **Access > SAML SSO** and choose **New provider**. A form titled
   **New provider** opens.
2. In **Start from**, choose **Okta**. **NameID format** becomes
   `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`, and **Attribute
   mapping** becomes the four lines Okta usually sends.

   ![The New provider form with Okta chosen in Start from, the Okta hint under Their signing certificate, and NameID format set to the email address format.](images/saml-sso-new-provider.png)

3. Enter `okta` in **Name**. It is the label on the sign-in button and the
   name in the provider's URLs.
4. Paste Okta's issuer into **Entity ID** and its single sign-on URL into
   **Sign-on URL**.
5. Paste the whole certificate file into **Their signing certificate**.
6. Leave **Show on the sign-in page** on and choose **Create**. The form
   closes, a message says **okta created.**, and the new row shows the
   expiry dates of both certificates.

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. The login answer in the
[quickstart](../getting-started/quickstart.md#3-sign-in) holds one.

1. List the templates:

   ```bash
   curl http://localhost:3001/api/admin/saml-templates \
     -H "Authorization: Bearer $TOKEN"
   ```

   ```json
   [
     {"key": "okta", "name": "Okta", "description": "Okta Workforce Identity Cloud SAML 2.0 integration."},
     {"key": "azure-ad", "name": "Azure AD / Entra ID", "description": "Microsoft Azure Active Directory / Entra ID SAML 2.0 integration."},
     {"key": "onelogin", "name": "OneLogin", "description": "OneLogin SAML 2.0 SSO integration."}
   ]
   ```

2. Read the settings Okta expects. Nothing is saved:

   ```bash
   curl -X POST http://localhost:3001/api/admin/saml-templates/apply \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"key": "okta"}'
   ```

   The answer's `config` holds the settings, and `idp_cert_hint` says where
   Okta shows its certificate. `entity_id` and `sso_url` stay empty for you
   to fill from Okta:

   ```json
   {
     "key": "okta",
     "name": "Okta",
     "description": "Okta Workforce Identity Cloud SAML 2.0 integration.",
     "config": {
       "entity_id": "",
       "sso_url": "",
       "idp_cert_hint": "Download the X.509 certificate from Okta Admin → Applications → Your App → Sign On → SAML 2.0 → View Setup Instructions.",
       "name_id_format": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
       "want_authn_signed": false,
       "want_assertions_signed": true,
       "want_response_signed": true,
       "sign_authn_requests": true,
       "encrypt_assertions": false,
       "attributes_mapping": {"email": "email", "lastName": "lastName", "name": "firstName", "roles": "groups"}
     }
   }
   ```

3. Save Okta's certificate as `okta.pem` in the current folder.
4. Create the provider. `jq` reads the certificate file into the body, so the
   line breaks in the PEM arrive intact. Put Okta's issuer in `entity_id` and
   its single sign-on URL in `sso_url`:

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

   The answer is `201` with the provider. `sp_cert_active` is LyEve's own
   certificate for this provider, and the two `_expires_at` fields are the
   dates the console shows:

   ```json
   {
     "id": "398ba4ff-3c77-4bff-bb9e-aa5ef98054f3",
     "name": "okta",
     "sp_cert_active": "-----BEGIN CERTIFICATE-----\nMIICzzCC...",
     "enabled": true,
     "sp_cert_expires_at": "2027-12-18T09:42:02Z",
     "idp_cert_expires_at": "2027-12-18T09:42:02Z"
   }
   ```

   It also carries the other settings in [Provider fields](#register-lyeve-with-the-provider),
   the `tenant_id` and the `created_at` and `updated_at` times. `idp_cert`
   is never returned. Copy `id` into `PROVIDER_ID`
   for the rotation steps below.

</div>
</div>

Then give Okta the metadata and open the console's login page:

1. Check the metadata, which needs no sign-in. Its `entityID` is the address
   the provider must accept:

   ```bash
   curl -s http://localhost:3001/api/admin/auth/saml/okta/metadata \
     | grep -o 'entityID="[^"]*"'
   ```

   ```text
   entityID="http://localhost:3001/api/admin/auth/saml/okta/acs"
   ```

2. Give Okta that metadata address, or the values in
   [Register LyEve with the provider](#register-lyeve-with-the-provider).
3. Sign out and open the console's login page. Under **or continue with** it
   offers **Sign in with okta**.
4. Choose it. Okta asks you to sign in, then sends you back into the console
   as the account with your email.

## Register LyEve with the provider

For a provider named `okta`, give your identity provider:

| Setting at the provider | Value |
|---|---|
| Assertion consumer service (ACS) URL | `{LYEVE_BASE_URL}/api/admin/auth/saml/okta/acs` |
| SP entity ID (audience) | The same ACS URL |
| SP metadata | `{LYEVE_BASE_URL}/api/admin/auth/saml/okta/metadata` |

Many providers read everything from the metadata URL. The provider must send
the person's email. LyEve looks for it in this order:

1. the attribute named by the `email` line of the attribute mapping
2. the assertion's NameID
3. an attribute named `email`, `mail`, `Email` or
   `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`

The attribute mapping has one line per field, as `field=attribute`. The field
is LyEve's name on the left, and the attribute is the name your provider
sends on the right. LyEve reads two fields: `email` and `roles`. A template
adds others, such as `name=firstName`, which are kept and not used.

To sign in, send the browser to `/api/admin/auth/saml/okta`. Add
`?redirect=/admin/content` to land on another page of the console afterwards.
Only a path on the same site is accepted.

<details>
<summary>Provider fields</summary>

| Field | Meaning | Default |
|---|---|---|
| `name` | Used in the sign-in URL. Unique in the tenant | required |
| `entity_id` | The provider's entity ID | required |
| `sso_url` | The provider's single sign-on URL | required |
| `slo_url` | The provider's single logout URL | none |
| `idp_cert` | The provider's signing certificate, PEM. Never returned | required |
| `name_id_format` | The NameID format to request | `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` |
| `attributes_mapping` | Which assertion attributes hold the email and the roles | `{"email": "email", "roles": "groups"}` |
| `want_assertions_signed`, `want_response_signed`, `sign_authn_requests` | Signature requirements. A new provider always starts with all three on | `true` |
| `want_authn_signed`, `encrypt_assertions` | Further signature and encryption options | `false` |
| `enabled` | Whether the login page offers it | `false` |

</details>

## Rotate the signing certificate

Rotate in two steps so sign-in never breaks. LyEve keeps signing with the
current certificate until you promote the new one.

<div class="paths">
<div data-path="console">

1. On **Access > SAML SSO**, choose **Prepare a new certificate** on the
   provider's row. The provider appears under **Waiting to be promoted**,
   with the new certificate's expiry. The metadata now lists both
   certificates.
2. Wait until the provider has read the new metadata. Or hand it the new
   certificate: **Copy certificate** puts it on your clipboard.
3. Choose **Promote**. A dialog asks **Promote the new certificate for
   okta?**.
4. Choose **Promote** in the dialog. A message says **okta is using the new
   certificate**, and the row leaves **Waiting to be promoted**.

</div>
<div data-path="api">

1. Stage a new certificate. The answer is the provider, with the new
   certificate in `sp_cert_next` and its expiry in `sp_cert_next_expires_at`.
   The metadata now lists both certificates:

   ```bash
   curl -X POST http://localhost:3001/api/admin/saml-providers/$PROVIDER_ID/prepare-cert \
     -H "Authorization: Bearer $TOKEN"
   ```

2. Wait until the provider has read the new metadata, or upload the new
   certificate there by hand. A token expires while you wait, so sign in
   again and put the new token in `TOKEN`.
3. Promote it. The answer is the provider, with the new certificate in
   `sp_cert_active` and no `sp_cert_next`:

   ```bash
   curl -X POST http://localhost:3001/api/admin/saml-providers/$PROVIDER_ID/rollover-cert \
     -H "Authorization: Bearer $TOKEN"
   ```

Promoting before staging answers `400` with
`{"code":"bad_request","error":"no next certificate configured"}`.

</div>
</div>

## Settings

| Variable | What it does | Default |
|---|---|---|
| `LYEVE_BASE_URL` | Public address the ACS and metadata URLs are built from. Required when `APP_ENV` is `production`. | unset |
| `APP_ENV` | Outside `production`, a missing `LYEVE_BASE_URL` falls back to the request's host. | `production` |
| `SECURE_COOKIE` | Marks the session cookie and the cookie that remembers the provider `Secure`. Without `LYEVE_BASE_URL`, LyEve then builds `https` addresses. | `false` |
| `JWT_EXPIRY_SECS` | Lifetime of the session a sign-in creates, in seconds. | `900` |

If you set `LYEVE_PLUGINS`, include `saml` in it.

## Routes

Every route that needs a role takes a signed-in session. An
[admin token](../how-to/admin-tokens.md) is refused on them with `403`.

<details>
<summary>Sign-in, providers and templates</summary>

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/auth/saml-providers` | public | Names of enabled providers, for login buttons |
| `GET` | `/api/admin/auth/saml/{provider}` | public | Start sign-in. Redirects to the provider |
| `POST` | `/api/admin/auth/saml/{provider}/acs` | public | Where the provider posts its answer |
| `GET` | `/api/admin/auth/saml/{provider}/metadata` | public | LyEve's metadata XML for that provider |
| `GET` | `/api/admin/saml-providers` | `admin` | List providers, including disabled ones. `q` keeps the providers whose name or entity ID contains it, without regard to case, and one over 200 characters answers `400` |
| `POST` | `/api/admin/saml-providers` | `super_admin` | Add a provider. `201` |
| `PUT` | `/api/admin/saml-providers/{id}` | `super_admin` | Change a provider |
| `DELETE` | `/api/admin/saml-providers/{id}` | `super_admin` | Remove a provider. `204` |
| `POST` | `/api/admin/saml-providers/{id}/prepare-cert` | `super_admin` | Stage a new signing certificate |
| `POST` | `/api/admin/saml-providers/{id}/rollover-cert` | `super_admin` | Promote the staged certificate |
| `GET` | `/api/admin/saml-templates` | `admin` | List the templates |
| `GET` | `/api/admin/saml-templates/{key}` | `admin` | Read one template |
| `POST` | `/api/admin/saml-templates/apply` | `super_admin` | Return a template's settings without saving anything |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `404` | `provider not found` | No enabled provider of that name in the tenant. |
| `401` | `SAML authentication failed` | The answer did not verify, or LyEve did not ask for it. |
| `409` | `assertion already consumed` | The same assertion was sent twice. |
| `401` | `identity provider did not provide an email address` | The assertion carries no email in any place LyEve looks. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `401` | `authentication failed` | The account is disabled or expired, holds `super_admin`, or the SCIM directory deactivated the person. |
| `503` | `failed to generate metadata` or `failed to initialize SAML service` | The stored `idp_cert` is not a PEM certificate. Save the full certificate on the provider. |
| `409` | `database error` | Another provider in the tenant already has that name. |
| `400` | `no next certificate configured` | `rollover-cert` was called before `prepare-cert`. |
| `400` | `key is required` | `apply` was called without a template key. |
| `404` | `template not found` | No template has that key. |
| `403` | `This route needs a signed-in session.` | The call used an admin token. |
| `415` | `unsupported media type, expected application/json or multipart/form-data` | A body in any other format on a provider or template route. |
| `404` | `The requested endpoint does not exist.` | The instance started without a license that carries `saml`. |
| `402` | `payment_required` | The license stopped carrying `saml` while the instance was running. |

</details>

## Troubleshooting

- **Sign-in fails right after the provider's login page.** Check that the ACS
  URL and entity ID at the provider match the table above. Check that
  `LYEVE_BASE_URL` is the address users reach, and that they reach it over
  HTTPS.
- **Users land without the roles they expect.** Check the `roles` line of the
  attribute mapping against the attribute your provider sends. An existing
  account keeps its LyEve roles. `admin` and `super_admin` are never taken
  from the provider, so grant them in LyEve.
- **A super admin cannot sign in through SAML.** That is by design. A super
  admin signs in another way, such as a password.

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [SCIM provisioning](scim-provisioning.md): create and remove accounts from
  the same directory.
- [OAuth sign-in](oauth-sign-in.md): for OpenID Connect providers.
- [Tenants](tenants.md): map a domain to each tenant.
