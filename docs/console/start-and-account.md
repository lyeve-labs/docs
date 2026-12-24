---
title: Setup, sign-in and your account
description: Every control on the setup, sign-in, email link, password reset and sign-out screens, the console frame and your own account pages.
sidebar:
  order: 1
covers:
  console: ["/", "/setup", "/login", "/login/magic-link", "/auth/magic-link/verify", "/forgot-password", "/reset-password", "/logout", "/admin/settings/account", "/admin/settings/mfa", "/admin/settings/devices", "/admin/device"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

These are the screens around your own session. Some come before you sign in:
setup, sign-in, the email link, password reset and sign-out. Then comes the
frame that holds every console page, and last the pages that belong to your
own account.

Every role sees them. **Set up LyEve** appears only on a new install. The
email link, password reset, captcha and two-factor screens are included free
on every install. **Trusted devices** needs a license with the
`device-fingerprint` feature.

The bare console address opens the **Dashboard**. On a new install it opens
**Set up LyEve** instead.

## Set up LyEve

The console address on a new install. Anyone who can reach the console sees
it until the first super admin exists. After that, the address opens
**Sign in to your account**.

The page shows three steps: **Configure**, **Restart** and **Create admin**.
It is in one of four states, and it moves on by itself as the engine changes.

![Set up LyEve waiting for the engine: Could not reach the engine, and Checking again every few seconds.](images/console-start-and-account-setup-waiting.png)

- **Waiting for the engine.** The console cannot reach the engine. The page
  says to check that the engine runs and that `CORE_INTERNAL_URL` points at
  it. It checks again every few seconds, so it continues once the engine is
  up.
- **The engine is missing settings.** The engine started in setup mode,
  without its database or secrets. Enter the setup token and choose **Show
  what to set**.
- **Set these, then restart the engine.** The page lists each missing
  setting. It gives the lines to paste and the command that restarts the
  engine. It waits for the restart, then moves on.
- **Create the first super admin.** The engine is configured and its
  database is reachable. Fill in the form to create the first account.

| Control | What it does | Who can use it |
|---|---|---|
| **Setup token** (missing settings) | The token that lets you read what is missing. | Anyone with the token |
| **Show what to set** | Lists the missing settings, with new random values for the secrets. | Anyone with the token |
| **Copy** beside **Environment variables** | Copies the settings as environment lines. | Anyone with the token |
| **Copy** beside **Or in lyeve.yaml** | Copies the same settings as a `lyeve.yaml` snippet. | Anyone with the token |
| **Docker Compose**, **Kubernetes**, **systemd**, **docker run** | Each copies the restart command for that way of running the engine. | Anyone with the token |
| **Setup token** (create admin) | The token again, to prove you run this engine. | Anyone with the token |
| **Email** | The first super admin's email address. | Anyone with the token |
| **Password** | Must meet the engine's password policy. A refused password names the rule it broke. | Anyone with the token |
| **Confirm password** | Must match **Password**. | Anyone with the token |
| **Create super admin account** | Creates the account, signs you in and opens the **Dashboard**. | Anyone with the token |

The hint under **Setup token** says where the token comes from. It is the
value of `LYEVE_SETUP_TOKEN` in the engine's environment. Without that
setting, the engine prints a one-time token to its log when it starts. The
secrets the page generates are shown once. A second read shows a warning
instead of the values, and a restart makes new ones.

A wrong token reads **That setup token is wrong. Copy it again from the place
shown under the field.** A short password reads, for example, **Password must
be at least 12 characters.**

To run the whole setup, see
[Create the first administrator](../getting-started/engine-and-console.md#4-create-the-first-administrator)
and [Setup mode](../getting-started/installation.md#setup-mode).

## Sign in to your account

Open the console address. A visitor who is signed in already goes on to the
**Dashboard**, or to the page a link named.

| Control | What it does | Who can use it |
|---|---|---|
| **Email** | The address your account signs in with. | Everyone |
| **Password** | Your password. The eye button shows what you typed. | Everyone |
| **Organization (optional)** | The short name of your organization. It appears only when the console runs with `SIGN_IN_ORGANIZATION=true`. Leave it empty unless an identity provider created your account. | Everyone |
| **Forgot password?** | Opens **Reset your password**. It appears where the instance offers password reset. | Everyone |
| Security check | A captcha that appears after several failed attempts. | Everyone |
| **Sign in** | Checks your email and password, then opens the **Dashboard** or the second step. It stays off while a security check waits. | Everyone |
| **Email me a sign-in link** | Opens **Sign in with an email link**. It appears where the instance offers sign-in by email. | Everyone |
| **Sign in with** a provider | One button for each identity provider the instance is set up for. See [Sign-in options](../integrations/oauth-sso.md). | Everyone |

A wrong email or password reads **Incorrect email or password. After several
failed attempts, sign-in pauses for a while.** The page says the same for a
locked account, so it never tells anyone which addresses have accounts.

After three failed attempts, the instance can ask for a security check. The alert adds **Complete the security check to try again.**
The captcha appears above **Sign in**, which stays off until you pass the
check. Your email stays in the form. A sign-in sent before the check passes
reads **Complete the security check to sign in.** See
[Captcha](../features/captcha.md).

![Sign in to your account after three wrong passwords: the alert asks for the security check, the captcha shows Verify you are human, and Sign in is off.](images/console-start-and-account-captcha.png)

After too many attempts, sign-in pauses. The alert names the wait, such as
**Too many sign-in attempts. Try again in 30 minutes. Your password is not
checked until then.** Retrying earlier does not help. When the engine gives
no end to the lock, the alert says that sign-in is locked for a while. It
then suggests a password reset while you wait, where the instance offers
one.

![Sign in to your account paused: Too many sign-in attempts. Try again in 30 minutes. Your password is not checked until then.](images/console-start-and-account-paused.png)

When the engine is down, the alert says so and asks you to try again in a
moment. A link that ended your session opens this page with **Your session
ended. Sign in again.**

### Two-factor verification

An account with two-factor authentication gets a second step after the
password. The heading changes to **Two-factor verification**.

| Control | What it does | Who can use it |
|---|---|---|
| **Authenticator code** | The six-digit code from your authenticator app, or one of your backup codes. | An account with two-factor authentication |
| **Verify** | Checks the code and opens the **Dashboard**. | An account with two-factor authentication |
| **Back to sign in** | Starts the sign-in again from the password. | An account with two-factor authentication |

A wrong code reads **That code did not match. Try again.** The console cannot
finish this step with a passkey. See
[Multi-factor authentication](../features/multi-factor-auth.md).

## Sign in with an email link

**Sign in to your account** > **Email me a sign-in link**. It asks for a
single-use link by email, so you can sign in without a password.

| Control | What it does | Who can use it |
|---|---|---|
| **Email** | The address your account signs in with. | Everyone |
| **Organization (optional)** | As on the sign-in page. | Everyone, when the console asks for one |
| **Email me a link** | Sends the link. | Everyone |
| **Back to sign in** | Opens **Sign in to your account**. | Everyone |

The page then reads **If an account exists for** your address, **a sign-in
link is on its way. It works once and expires in a few minutes.** It says the
same for an address with no account.

## Sign in with your link

The page the emailed link opens. Opening the link does not use it, so a mail
scanner that fetches the link leaves it working. The link is used when you
choose **Continue**.

| Control | What it does | Who can use it |
|---|---|---|
| **Continue** | Uses the link, signs you in and opens the **Dashboard**. | Whoever holds the link |
| **Request a new link** | Opens **Sign in with an email link**. | Everyone |
| **Authenticator code** and **Verify** | The second step, for an account with two-factor authentication. | An account with two-factor authentication |
| **Sign in with password** | Opens **Sign in to your account**. It appears when the account cannot sign in with a link. | Everyone |
| **Back to sign in** | Opens **Sign in to your account** from a link that is incomplete. | Everyone |

What the page can say:

- **This sign-in link no longer works. Request a new one.** The link was used
  or expired.
- **This sign-in link is incomplete. Open the link from the email again, or
  request a new one.** The address in the browser has no token.
- **You cannot sign in to this account with an emailed link. Sign in with
  your password instead.** The account is gone, disabled or expired. Every
  new link ends the same way.

![Sign in with your link, refused: You cannot sign in to this account with an emailed link, with the Sign in with password button.](images/console-start-and-account-link-refused.png)

To set it up and try it, see
[Magic link sign-in](../features/magic-link-sign-in.md).

## Reset your password

**Sign in to your account** > **Forgot password?**

| Control | What it does | Who can use it |
|---|---|---|
| **Email** | The address your account signs in with. | Everyone |
| **Organization (optional)** | As on the sign-in page. | Everyone, when the console asks for one |
| **Email me a reset link** | Sends a link to choose a new password. | Everyone |
| **Back to sign in** | Opens **Sign in to your account**. | Everyone |

The page then reads **If an account exists for** your address, **a reset
link is on its way. It works once and expires in an hour. If no email
arrives, ask a super admin to set a new password for you.**

## Choose a new password

The page the emailed reset link opens. As with the sign-in link, the reset
link is used only when you save.

| Control | What it does | Who can use it |
|---|---|---|
| **New password** | At least 12 characters. The engine's password policy applies on top. | Whoever holds the link |
| **Confirm new password** | Must match **New password**. | Whoever holds the link |
| **Remove my passkeys** | On by default. Removes every passkey on the account with the reset, so a passkey someone else added stops working. | Whoever holds the link |
| **Save** | Sets the new password. The heading changes to **Password changed**. | Whoever holds the link |
| **Sign in** | Opens **Sign in to your account** after the change. | Everyone |
| **Request a new link** | Opens **Reset your password** from a link that no longer works. | Everyone |
| **Back to sign in** | Opens **Sign in to your account**. | Everyone |

A short password reads **Use at least 12 characters.** Two passwords that
differ read **The passwords do not match.** Neither uses up the link. A link
that was used or expired reads **This reset link no longer works. Request a
new one.** A link with no token in it reads **This reset link is incomplete.
Open the link from the email again, or request a new one.**

![Choose a new password with a link that no longer works: the alert, Request a new link and Back to sign in.](images/console-start-and-account-reset-expired.png)

A reset signs the account out everywhere. To set it up, see
[Password reset](../features/password-reset.md).

## Sign out

Choose your email address at the top right, then **Sign out**. The console
ends your session with the engine, clears its cookies and opens **Sign in to
your account**.

The **Sign out** page itself appears only when signing out failed, or when
you type its address. When the engine refuses to end the session, the
console keeps you signed in. It cannot be sure the session ended, and the
retry needs your session to end it.

![The Sign out page after a failure: Could not sign you out. Try again, with the Try again button.](images/console-start-and-account-sign-out-failed.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Sign out** | Ends your session. It shows on the page you open by its address. | Everyone who is signed in |
| **Try again** | Sends the sign-out again after a failure, and opens **Sign in to your account** once it works. | Everyone who is signed in |

When the engine is down, the alert reads **The engine is unavailable, so you
are still signed in. Try again in a moment.**

## The console frame

Every page after sign-in sits in the same frame: the sidebar on the left and
a header on top.

| Control | What it does | Who can use it |
|---|---|---|
| **LyEve home** (the logo) | Opens the **Dashboard**. A tenant with its own brand shows its own logo and name. | Everyone |
| Sidebar sections | Every page your role and the running features allow. A page you cannot use has no row. | Everyone |
| **Collapse navigation** and **Expand navigation** | Narrow the sidebar to icons, or widen it again. The browser remembers your choice. | Everyone |
| **Open navigation** | Opens the sidebar on a phone. | Everyone |
| **Go to** (Ctrl K, or Cmd K on a Mac) | Lists every page in the sidebar, under its section. Type part of a page's name, or a word it is known by, and press Enter to open it. With no match it reads **No pages match.** | Everyone |
| **Assistant** | Opens the assistant beside the page. It appears while the AI assistant runs. See [AI assistant](../features/ai-assistant.md). | Everyone |
| **Database synced** or **N pending** | Shows schema migrations that wait to be applied, and applies them. **Database unknown** means the console got no answer when it checked. See [The dashboard](dashboard.md). | Super admin |
| **What's new** | The release notes that ship inside the console. Hidden under a tenant's own brand. | Everyone |
| Theme button | Switches the color scheme in this browser, in turn Light, Dark and System. Hidden on a phone. | Everyone |
| Your email address | Opens the account menu. Your roles show under it. | Everyone |

The account menu holds:

| Item | What it does | Who can use it |
|---|---|---|
| **Account and appearance** | Opens **Account and appearance**. | Everyone |
| **Two-factor authentication** | Opens your two-factor page. It appears while two-factor authentication runs on the instance. | Everyone |
| **Trusted devices** | Opens your trusted devices. It appears while that feature runs. | Everyone |
| **What's new** | The release notes, here on a phone instead of in the header. | Everyone |
| **Documentation** | Opens this documentation in a new tab. | Everyone |
| **Support** | Opens the support link your license or your brand provides. It appears when one is set. | Everyone |
| **Sign out** | Ends your session. See [Sign out](#sign-out). | Everyone |

## Account and appearance

Account menu > **Account and appearance**, or **Settings** > **Account and
appearance**. Every role can open it.

![Account and appearance for a super admin: the email, the super admin role badge, the Two-factor authentication and Trusted devices buttons, and the Light, Dark and System color scheme.](images/console-start-and-account-account.png)

The **Account** card shows your **Email** and your **Roles**, one badge per
role. The **Appearance** card holds the color scheme.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Back to the **Settings** page. | Everyone |
| **Two-factor authentication** | Opens your two-factor page. It appears while two-factor authentication runs. | Everyone |
| **Trusted devices** | Opens your trusted devices. It appears while that feature runs. | Everyone |
| **Light**, **Dark**, **System** | The color scheme of the console in this browser. **System** follows your desktop setting and changes when it does. | Everyone |

To see your roles and choose the color scheme:

1. Choose your email address at the top right, then **Account and
   appearance**.
2. Read your roles under **Roles**. An administrator changes them under
   **Access** > **Users**. See [Roles and permissions](../guides/user/roles-and-permissions.md).
3. Under **Appearance**, choose **Light**, **Dark** or **System**. The console
   changes at once.

The choice is stored in this browser only, so another browser keeps its own.
The theme button in the header changes the same setting, and this page
follows it.

![Account and appearance shows the account's roles, and choosing Dark and then Light changes the whole console at once.](./media/start-and-account-appearance.mp4)

## Two-factor authentication

Account menu > **Two-factor authentication**, or **Settings** > **Two-factor
authentication**. Every role can open it for their own account, while
two-factor authentication runs on the instance.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Back to the **Settings** page. | Everyone |
| **Turn on two-factor authentication** | Shows a QR code and the secret for your authenticator app. | Everyone, while it is off |
| **Password** | Confirms it is you, when you signed in more than 15 minutes ago, the default window. | Everyone |
| **Cancel** | Leaves the password or passkey step without a change. | Everyone |
| **Sign in again** | Signs you out so you can sign in fresh. It appears for an account with no password whose sign-in is too old. | Everyone |
| **Manual entry secret** | The secret to type into an app that cannot scan, with a copy button. | Everyone |
| **The 6-digit code from the app** | The app's current code. | Everyone |
| **Verify and turn on** | Turns it on and shows eight backup codes. | Everyone |
| **Copy all codes** | Copies the backup codes. | Everyone |
| **Done** | Shows the page in its new state. | Everyone |
| **Code** and **Replace the authenticator app** | A current or backup code, then a new QR code for another app. | Everyone, while it is on |
| **Code** and **Turn off** | A current or backup code, then turns it off. | Everyone, while it is on and the account has no passkey |
| **Confirm with a passkey** and **Use a passkey** | Proves it is you with a passkey before a change. | An account with a passkey |
| **Or enter a code** and **Set up with this code** | Proves it is you with a code, then starts the app setup. | An account with a passkey |
| **Turn off the authenticator app** | Turns off the app. The passkeys stay. | An account with a passkey |

To turn it on, replace the app or turn it off, see
[Multi-factor authentication](../features/multi-factor-auth.md#in-the-console).

## Trusted devices

Account menu > **Trusted devices**, or **Settings** > **Trusted devices**.
Every role can open it for their own account. It needs a license with the
`device-fingerprint` feature.

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Back to the **Settings** page. | Everyone |
| **Name this device** | A name for the browser you are using, such as `Chrome on Linux`. | Everyone |
| **Trust this device** | Marks this browser as trusted. The page confirms **Trusted** and the name, then reads **This device is already trusted, as** the name. | Everyone |
| **Device name or browser** | Filters the list as you type. | Everyone, once a device is trusted |
| **Clear search** | Clears a search that matched nothing. | Everyone |
| **Forget** a device | Asks you to confirm, naming the device, then removes it from the list. | Everyone |
| Page controls | Page through the list, 25 devices a page. | Everyone, past 25 devices |

To trust or forget a device, see
[Trusted devices](../features/trusted-devices.md#in-the-console).

## Approve a device sign-in

A command-line tool that signs in as you shows a code, such as `WDJB-MJHT`,
and the address of this page. Open the address, or go to `/admin/device` in
the console. An admin or a super admin can approve. Other roles see **You
cannot approve this sign-in**.

The page first asks for the code. Then it shows the request, so you can check
it before you decide.

![A pending device sign-in for an account with two-factor authentication: the request details, the warning, the Authentication code field, and Deny and Approve.](images/console-start-and-account-device-pending.png)

The **Sign-in request** card lists:

- the **Code**, and the name the tool gave itself under **Client
  (unverified)**
- **Requested from**, the tool's address, and **Your address**
- **Requested**, when the tool asked
- **Signs in to**, the tenant of the session
- **Session roles** and **Session lasts**, your roles and how long the
  session lasts, 15 minutes unless the engine sets another length
- **Code expires**, the time left on the code

A warning reads **Approve only if you started this sign-in yourself just
now.**

| Control | What it does | Who can use it |
|---|---|---|
| **Dashboard** | Back to the **Dashboard**. | Admin, super admin |
| **Code from the device** | The code the tool shows. Upper or lower case and a space for the dash all work. | Admin, super admin |
| **Continue** | Looks up the request for the code. | Admin, super admin |
| **Your password** | Confirms it is you. An account with two-factor authentication gets **Authentication code** instead, for the app's current code. | Admin, super admin |
| **Approve** | Signs the tool in as you, for a short session with your roles. | Admin, super admin |
| **Deny** | Refuses the sign-in. | Admin, super admin |
| **Try again** | Looks the code up again after a busy or failed answer. | Admin, super admin |

Each outcome replaces the card:

- **Device signed in.** The tool is signed in. Go back to it.
- **Sign-in denied.** The tool was not signed in.
- **This code has expired.** A code lasts ten minutes. Start again on the
  device.
- **Already decided.** Someone approved or denied it already.
- **No sign-in is waiting for this code.** Check the code on the device.

![Approve a device sign-in after Approve: Device signed in. The device is now signed in as you.](images/console-start-and-account-device-approved.png)

A wrong password reads **That password is not right.**, and the request stays
open. To walk the whole sign-in from the tool's side, see
[Sign in from a command-line tool](../features/sign-in-from-a-command-line-tool.md).
