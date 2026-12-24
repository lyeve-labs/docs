---
title: Password reset
description: Let LyEve Console users reset a forgotten password through a single-use link sent by email. Sign the account out everywhere when they do.
sidebar:
  order: 50
covers:
  console: ["/forgot-password", "/reset-password"]
  api: ["PUT /api/admin/users/{id}/password"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

Password reset is the "forgot password" flow for LyEve Console accounts. A
person asks for a reset with their email address, receives a link that works
once for one hour, and sets a new password with it. Setting the new password
signs the account out of every device.

:::tip[Best for]
- **A forgotten password.** People recover their own account without asking an
  admin.
- **Ending a stolen session.** A reset ends every session and refresh token
  the account held. It also removes the account's passkeys unless the person
  keeps them.
- **Instances that keep password sign-in.** Every install has it, with no
  license and no setup beyond a mail relay.
:::

:::note[Use something else when]
- The person cannot receive email. A super admin sets a password directly with
  `PUT /api/admin/users/{id}/password`. See
  [roles and permissions](../guides/user/roles-and-permissions.md#manage-users).
- You would rather people never hold a password. Use
  [magic link sign-in](magic-link-sign-in.md) or an
  [identity provider](../integrations/oauth-sso.md).
:::

:::caution[Beta]
Password reset is in beta. An account created by OAuth, SAML or SCIM can use
it too, and then has a password it can sign in with, both within the tenant's
[sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider).
:::

## In the console

1. On the sign-in page, choose **Forgot password?**. The **Reset your
   password** page opens.
2. Enter the account's address in **Email** and choose **Email me a reset
   link**. The page says a link is on its way if an account exists for that
   address. It adds that the link works once, expires in an hour, and that a
   super admin can set a new password when no email arrives.
3. Open the link from the email. The **Choose a new password** page opens.
4. Enter the password in **New password** and **Confirm new password**.
5. Leave **Remove my passkeys** checked, unless you want to keep the
   account's passkeys. A passkey is a key saved on a device that signs in
   without a password.
6. Choose **Save**. The page title changes to **Password changed**, and a
   **Sign in** button takes you back to the sign-in page.

![A password reset is requested, the link from the email opens Choose a new password, the new password is saved, and the page offers Sign in.](../tutorial/media/find-your-way-reset-password.mp4)

If your organization's identity provider created the account, the request
may need your organization. When the console's address does not already
name it, enter its short name in **Organization (optional)** in step 2. The
console shows that field only when it runs with `SIGN_IN_ORGANIZATION=true`.

The console checks the password before it sends the token. It needs at least
12 characters, at most 72 bytes, and both fields must match. A password it
refuses does not spend the link. The engine then applies the install's
password policy, so a `PASSWORD_MIN_LENGTH` above 12 asks for more.

![The Reset your password page with an email address entered and the Email me a reset link button.](images/password-reset.png)

![The Choose a new password page with the New password and Confirm new password fields, the checked Remove my passkeys box and the Save button.](images/password-reset-new-password.png)

## How it works

| Step | What happens |
|---|---|
| Request | The console posts the address, and the organization when one was entered, to `/api/admin/auth/password-reset/request`. The answer is the same, in about the same time, whether or not the account exists, and whether or not another tenant holds the address. A new request cancels the account's earlier unused links. |
| Email | The link `<LYEVE_CONSOLE_URL>/reset-password?token=<token>` is mailed. When the account has a tenant, the link adds `&tenant=<tenant>`. A console that runs with `SIGN_IN_ORGANIZATION=true` carries it on to the sign-in page, which fills in the organization, and any other console ignores it. |
| Confirm | The person chooses a new password, and the console sends it with the token. The engine holds it to the install's password policy before it reads the token, so a refused password leaves the link usable. The account is checked again, so a link mailed before the account was disabled, or before its sign-in window closed, sets no password. |
| Passkeys | Unless the person keeps them, the account's passkeys are removed before the password changes. A passkey someone added from a stolen session then stops working. |
| Sign-out | Every session and refresh token the account held ends. A sign-in lockout on the account is lifted, so the new password works at once. |

## Turn it on

Password reset runs on every install. To deliver the email, give the instance
a mail relay. With the [email](email.md) feature configured, the mail goes
through it and is the tenant's `password-reset` template, so its wording and
design are yours to change. See [required templates](email.md#required-templates).
Otherwise the instance's own SMTP settings are used. A relay on loopback or a
private network also needs `SMTP_ALLOWED_PRIVATE_NETWORKS`, as
[send through one relay](email.md#send-through-one-relay) explains. Set
`LYEVE_CONSOLE_URL` to the address people open the console at, such as
`https://admin.example.com`. In production, password reset refuses to start
without it.

With no relay configured, a request still answers `200` and no mail is sent.
The server log records that a token was issued, with only its first eight
characters.

## Try it

<div class="paths">
<div data-path="console">

1. On the console's sign-in page, choose **Forgot password?**.
2. Enter your address in **Email** and choose **Email me a reset link**. The
   page says a reset link is on its way if an account exists for that
   address.
3. Open the link from the email. The **Choose a new password** page opens.
4. Enter `short` in both fields and choose **Save**. The page says **Use at
   least 12 characters.** The link still works.
5. Enter `A-new-Password-2026` in **New password** and **Confirm new
   password**. Leave **Remove my passkeys** checked, and choose **Save**. The
   page says **Password changed. Sign in with the new one.** When passkeys
   were removed, it also says how many.
6. Open the same link again and save a password. The page says **This reset
   link no longer works. Request a new one.** and offers **Request a new
   link**.

</div>
<div data-path="api">

Both routes are public and take no `Authorization` header.

1. Ask for a reset:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/password-reset/request \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com"}'
   ```

   ```json
   {"message":"If an account with that email exists, a password reset link has been sent."}
   ```

   The answer is `200` with this message for every address, so it does not
   tell you whether the account exists.

   An account that a tenant's identity provider created is reached only
   through its tenant. When the hostname you call does not name that tenant,
   add `"tenant": "<tenant slug>"` to the body. A tenant the hostname names
   wins over the field.

2. Open the email and copy the `token` from the link.

3. Try a password that is too short. The token is not spent:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/password-reset/confirm \
     -H "Content-Type: application/json" \
     -d '{"token": "<token from the link>", "password": "short"}'
   ```

   ```json
   {"error":"Password must be at least 12 characters.","code":"AUTH_PASSWORD_TOO_SHORT","request_id":"aad3713f0215718f3957e256fee8e73b"}
   ```

   The answer is `422`. `code` names the rule the password broke, and
   `request_id` identifies the request in the server log.

4. Set the new password:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/password-reset/confirm \
     -H "Content-Type: application/json" \
     -d '{"token": "<token from the link>", "password": "A-new-Password-2026"}'
   ```

   ```json
   {"message":"Password has been reset successfully.","passkeys_removed":0}
   ```

   `passkeys_removed` counts the account's passkeys the reset removed. To
   keep them, add `"remove_passkeys": false` to the body. Leaving the field
   out removes them.

5. Send the same token again. The token is spent, even when two confirms
   arrive at once:

   ```json
   {"code":"bad_request","error":"invalid or expired reset token"}
   ```

   The answer is `400`.

</div>
</div>

After a successful reset, the account is signed out everywhere, and the new
password signs it in.

The new password has to pass the same policy as a new account's:
`PASSWORD_MIN_LENGTH`, `PASSWORD_REQUIRE_COMPLEXITY` and
`PASSWORD_CHECK_COMMON`. With `PASSWORD_HASH_ALGO` at its default, `bcrypt`,
a password is also limited to 72 bytes. With the defaults, a password of
lower-case letters, digits and hyphens alone, such as `a-new-password-2026`,
is refused with `AUTH_PASSWORD_NEEDS_COMPLEXITY`. A refusal names the rule in
`code`, and the link stays usable for a better password.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `SMTP_HOST` | Mail relay host. Without it and without the email feature, no mail is sent. | unset |
| `SMTP_PORT` | Relay port. | `587` |
| `SMTP_FROM` | Sender address. | unset |
| `SMTP_USER`, `SMTP_PASS` | Relay credentials. Both must be set to authenticate. | unset |
| `LYEVE_CONSOLE_URL` | The console address the link points to. Required in production, where it must use `https`. | `http://localhost:5173` outside production |

If you set `LYEVE_PLUGINS`, include `password-reset` in it.

## Limits

| Limit | Default |
|---|---|
| Link lifetime | 1 hour |
| New password | The install's password policy, as for a new account. See [Configuration](../reference/configuration.md#sign-in-tokens-and-passwords). |
| Reset requests per client address (`password-reset.ip`) | 10 per minute |
| Reset mails per email address (`password-reset.email`) | 1 per 5 minutes |
| Request route, per client address | 3 per second, burst 5 |
| Confirm route, per client address | 5 per second, burst 10 |

A super admin can change the two named limits on the
[rate limiting](rate-limiting.md) page. A request over the per-address mail
limit still answers `200` and sends nothing, so the limit reveals nothing
about the account. `PUBLIC_RATE_LIMITS` changes the two per-route limits.

Spent and expired tokens are deleted by a daily sweep. Deleting a tenant, or a
privacy erasure, deletes them at once.

## Errors

Errors answer a JSON body with an `error` message.

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid or expired reset token` | The token is wrong, expired or already used, or the account was disabled or left its sign-in window after the link was sent. Request a new link. |
| `422` | `AUTH_PASSWORD_TOO_SHORT`, `AUTH_PASSWORD_NEEDS_COMPLEXITY`, `AUTH_PASSWORD_TOO_COMMON` or `AUTH_PASSWORD_TOO_LONG` in `code` | The new password fails the install's password policy. The link is not spent. |
| `503` | `password reset is not configured` | `LYEVE_CONSOLE_URL` is not set. |
| `503` | `Could not remove the passkeys, so the password was not changed. Open the link again to retry.` | The passkeys could not be removed. Nothing changed, and the same link works again. |

<details>
<summary>Every other error</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid JSON` | The body is not JSON. |
| `400` | A validation error with a `fields` object | A field is missing, or `email` is not an address. |
| `429` | `too many requests` | Over 10 requests a minute from one client address. |
| `429` | `rate limit exceeded` | Over a per-route limit. |

</details>

## Troubleshooting

- **No email arrives.** Check that `SMTP_HOST` is set, or that the email
  feature is configured, and look in the server log for
  `failed to send email`. When that line says the host resolves to a
  restricted, private or reserved address, the relay is on a private network
  that `SMTP_ALLOWED_PRIVATE_NETWORKS` does not list.
- **The link points to the wrong address.** Set `LYEVE_CONSOLE_URL` to the
  console's public URL.
- **No email arrives for an account an identity provider created.** The
  request has to name the account's tenant, by hostname or by `tenant`. The
  account also gets no mail when the provider has not signed it in within the
  tenant's [sign-in window](../integrations/oauth-sso.md#sign-in-without-the-provider),
  or when the directory deactivated it.
- **Password reset is missing.** In production it does not start without
  `LYEVE_CONSOLE_URL`. The server log names the setting at startup.

## Related

- [Sign-in options](../integrations/oauth-sso.md): every way to sign in, side
  by side.
- [Magic link sign-in](magic-link-sign-in.md): sign in from an emailed link
  instead.
- [Email](email.md): send the mail through your provider.
