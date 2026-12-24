---
title: Magic link sign-in
description: Let people sign in to LyEve Console with a single-use link sent to their email. Allow sign-up on first use and add a two-factor step.
sidebar:
  order: 41
covers:
  console: ["/auth/magic-link/verify", "/login/magic-link"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

A person asks for a sign-in link and receives it by email. They open it in
LyEve Console, which trades it for a session. Each link works once and
expires after 10 minutes by default. An account with two-factor
authentication still has to enter its code. A link issued for one tenant
never signs anyone into another.

:::tip[Best for]
- **Occasional editors.** People who sign in once a month click a link instead
  of resetting a forgotten password.
- **Invite-style sign-up.** With auto-create on, the first link an unknown
  address redeems creates its account with the roles you choose.
- **Fewer passwords to protect.** A link is single use and short-lived, so
  there is no reusable secret to steal.
:::

:::note[Use something else when]
- Your team signs in through a company identity provider. Use
  [OAuth sign-in](oauth-sign-in.md) or [SAML](saml-sso.md).
- Someone only forgot a password. [Password reset](password-reset.md) keeps
  their password sign-in.
:::

:::caution[Beta]
Magic link sign-in is in beta. Without a way to send email, no link reaches
anyone, and the log cannot help: the engine logs the link with its token
replaced by `[REDACTED]`.
:::

## In the console

1. On the console's sign-in page, choose **Email me a sign-in link**.
   The **Sign in with an email link** page opens.
2. Enter the account's address in **Email** and choose **Email me a link**.
   The page says a sign-in link is on its way if an account exists for that
   address.
3. Open the link from the email. The **Sign in with your link** page opens.
4. Choose **Continue**. The console opens signed in, on the dashboard.

![The Sign in with an email link page with an email address entered and the Email me a link button.](images/magic-link-sign-in.png)

![The Sign in with your link page with the Continue button and the Request a new link link.](images/magic-link-verify.png)

![A sign-in link is requested for an address, then opened from the email, and Continue signs in.](../tutorial/media/find-your-way-magic-link.mp4)

The page in step 2 also shows **Organization (optional)** when the console
runs with `SIGN_IN_ORGANIZATION=true`. Fill it in only when your organization's identity provider created your
account and the console's address does not already name your organization.
Enter the organization's short name.

## How it works

| Step | What happens |
|---|---|
| Request | The console sends the address, and the organization if one was entered, to `/api/admin/auth/magic-link/request`. The answer is the same whether or not the account exists, and whether or not another tenant holds the address. |
| Email | The link `<LYEVE_CONSOLE_URL>/auth/magic-link/verify?token=<token>` is mailed with a line that says how long it works. |
| Redeem | The person chooses **Continue** on the page the link opens, and the console trades the token for a session. A mail scanner that only opens the link does not use it up. |
| Second factor | An account with MFA gets a challenge and enters its code on the same page. |

## Turn it on

Magic link sign-in runs on every install. It needs two things to work end to
end:

- **A way to send email.** Set up the [email](email.md) feature, either with
  the `SMTP_*` settings for one relay or with a mail provider. Links go out as
  the tenant's `magic-link` template, whose wording and design are yours to
  change (see [required templates](email.md#required-templates)). For one
  relay, set `SMTP_HOST` and `SMTP_FROM`. `SMTP_PORT` defaults to `587`. Add
  `SMTP_USER` and `SMTP_PASS` if your relay needs them. A relay on loopback or
  a private network also needs `SMTP_ALLOWED_PRIVATE_NETWORKS`. Without it no
  link is sent, and the log says `SMTP host resolves to a restricted address`.
  See [send through one relay](email.md#send-through-one-relay).
- **The console's public address.** Set `LYEVE_CONSOLE_URL` to the address
  people open the console at, such as `https://admin.example.com`. Every link
  points there. In production it is required and must use `https`, and magic
  link sign-in refuses to start without it. Outside production it defaults to
  `http://localhost:5173`.

## Try it

Use an account that someone created after first-run setup. On the current
release, an install without `MULTI_TENANT=true` gives the super admin that
first-run setup creates no tenant. That account cannot sign in with a link,
and the redeem step answers `403`.

<div class="paths">
<div data-path="console">

1. On the console's sign-in page, choose **Email me a sign-in link**.
2. Enter your address in **Email** and choose **Email me a link**. The page
   says a sign-in link is on its way if an account exists for that address.
3. Open the link from the email. On **Sign in with your link**, choose
   **Continue**. The console opens signed in, on the dashboard.

Step 3 can refuse the link. That happens when the address has no account in
the link's tenant, or when the account cannot sign in with a link. The page
then shows **You cannot sign in to this account with an emailed link. Sign in
with your password instead.**

</div>
<div data-path="api">

Both routes are public and need `Content-Type: application/json`.

1. Ask for a link:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/magic-link/request \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com"}'
   ```

   ```json
   {"message":"if the email exists, a magic link has been sent"}
   ```

   An address with no account gets the same answer.

   An account that a tenant's identity provider created is reached only
   through its tenant. When the hostname you call does not name that tenant,
   add `"tenant": "<tenant slug>"` to the body. A tenant the hostname names
   wins over the field. With `MAGIC_LINK_REQUIRE_RESOLVED_TENANT=true`, the
   field is not read.

2. Open the email. Copy the value after `token=` in the link. That value is
   the token.

3. Redeem it:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/magic-link/verify \
     -H "Content-Type: application/json" \
     -d '{"token": "<token from the link>"}'
   ```

   ```json
   {"access_token":"eyJhbGciOi...","is_new_user":false,"user_id":"7361bd8d-a99d-4659-85ec-38eb315de7a1","email":"you@example.com"}
   ```

   `access_token` is the session. Send it as a bearer token on both APIs.
   `is_new_user` is `true` only when this redemption created the account.

4. Redeem the same token again. The answer is `400`:

   ```json
   {"code":"bad_request","error":"invalid or expired magic link"}
   ```

</div>
</div>

## Finish a two-factor sign-in

<div class="paths">
<div data-path="console">

1. After **Continue**, an account with MFA sees **Two-factor verification**.
2. Enter the code from your authenticator app, or a backup code, in
   **Authenticator code**.
3. Choose **Verify**. The console opens signed in, on the dashboard.

</div>
<div data-path="api">

1. Redeem the link as in [Try it](#try-it). When the account has MFA, the
   answer is a challenge instead of a session:

   ```json
   {"mfa_required":true,"challenge_token":"eyJhbGci...","mfa_methods":["totp"]}
   ```

2. Send `challenge_token` and the code from the authenticator app, or a
   backup code:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/mfa-verify \
     -H "Content-Type: application/json" \
     -d '{"challenge_token": "<challenge_token>", "code": "123456"}'
   ```

   ```json
   {"csrf_token":"ma6owYcb...","refresh_token":"bd3452d8...","token":"eyJhbGci..."}
   ```

   `token` is the session. Send it as a bearer token on both APIs.

</div>
</div>

The link is used up when the challenge is issued. A sign-in that does not
finish starts again from a new link.

If the instance cannot check whether the account has a second factor, it
answers `503` and issues no session. The link is not used up, so the same link
works once the check runs again.

## Let new people sign up with a link

Set `MAGIC_LINK_AUTO_CREATE=true`, and list the roles new accounts get in
`MAGIC_LINK_AUTO_CREATE_ROLES`, such as `editor`. The first link an unknown
address redeems creates the account, and the answer carries
`"is_new_user": true`. If the list names `admin` or `super_admin`, the whole
list is dropped and new accounts get no roles.

The account belongs to the link's tenant alone, so the same address can sign up
in each tenant. A link requested with `tenant` in the body never creates an
account. Under a tenant named that way, only an address that already has an
account there gets a link.

## Settings

Set these in the engine's environment.

| Variable | What it does | Default |
|---|---|---|
| `LYEVE_CONSOLE_URL` | The console address the link points to. Required in production, where it must use `https`. | `http://localhost:5173` outside production |
| `MAGIC_LINK_TTL_SECONDS` | How long a link works, from 30 to 3600 seconds. A value outside the range is clamped to it. | `600` |
| `MAGIC_LINK_AUTO_CREATE` | `true` creates an account the first time an unknown address redeems a link. Otherwise unknown addresses are refused. | `false` |
| `MAGIC_LINK_AUTO_CREATE_ROLES` | Comma-separated roles for accounts created that way. | none |
| `MAGIC_LINK_ALLOWED_HOSTS` | Comma-separated hostnames links may be built on. A request from a listed host that resolves to the same tenant gets a link on that host, which works only there. Any other request gets a link on `LYEVE_CONSOLE_URL`. | none |
| `MAGIC_LINK_REQUIRE_RESOLVED_TENANT` | `true` refuses to issue or redeem a link unless the request's hostname resolves a tenant. Turn it on only with domain routing set up. | `false` |
| `MAGIC_LINK_RETENTION_DAYS` | Days the sign-in history is kept. `0` or less keeps everything, link records included. | `365` |
| `MAGIC_LINK_TOKEN_RETENTION_MINUTES` | Minutes after its creation that a used or expired link record is removed. The sweep runs every 15 minutes. | `60` |
| `TRUSTED_PROXIES` | CIDRs whose `X-Forwarded-For` is trusted for the client address in the history and the per-address limits. | none |

If you set `LYEVE_PLUGINS`, include `magic-link` in it.

## Rate limits

| Limit | Default |
|---|---|
| `magic-link.email` | 3 link requests per 15 minutes per address. |
| `magic-link.request-ip` | 60 link requests per 15 minutes per client address. |
| `magic-link.verify-ip` | 120 redemptions per 15 minutes per client address. |
| The request route | 5 per second, burst 10, per client address. |
| The redeem route | 10 per second, burst 20, per client address. |

With `rate-limit-pro`, a super admin can change the first three under
[the sign-in protections](rate-limiting.md#the-sign-in-protections).
`PUBLIC_RATE_LIMITS` changes the two per-route limits.

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid or expired magic link` | The link was used, expired, or opened on another host or tenant. |
| `403` | `authentication failed` | The account is disabled or expired, or its provider has not signed it in within the tenant's [sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider). Also when no account in the link's tenant holds the address while `MAGIC_LINK_AUTO_CREATE` is off. The link is used up. |
| `429` | `too many magic link requests - try again in 15 minutes` | Over a request limit. |

<details>
<summary>Every other error</summary>

| Status | Message |
|---|---|
| `400` | `invalid JSON body`, `email is required`, `invalid email format`, `token is required` |
| `400` | `failed to create magic link`. `MAGIC_LINK_REQUIRE_RESOLVED_TENANT` is on and the hostname resolves no tenant. |
| `415` | `unsupported media type, expected application/json or multipart/form-data` for most body types, or `content-type must be application/json` for `multipart/form-data` |
| `429` | `too many magic link attempts - try again later` |
| `429` | `rate limit exceeded` (a per-route limit) |
| `503` | `authentication is temporarily unavailable`. The two-factor check could not run. Try the same link again. |
| `503` | `authentication failed` or `invalid or expired magic link`. The database could not be read. Try the same link again. |
| `503` | `magic link sign-in is not configured`. `LYEVE_CONSOLE_URL` is not set. |

</details>

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [Password reset](password-reset.md): the other emailed link.
- [Email](email.md): send the links through your provider.
- [Multi-factor authentication](multi-factor-auth.md): the second step after
  a link.
