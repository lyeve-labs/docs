---
title: Builder connections
description: Every control on the console's Builder connections and Builder settings screens, what each one does and who can use it.
sidebar:
  order: 33
covers:
  console: ["/admin/settings/connected-editors", "/admin/settings/connected-editors/builder"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

The builder at [builder.lyeve.com](https://builder.lyeve.com) edits your
site's pages from a browser. Each browser reaches your engine through a
builder connection that a person in your tenant approves. These screens
approve and end those connections and set what the builder may do.

Open **Settings** and choose **Builder connections** under **Your account**.
The entry is listed while the builder runs on your instance.

| Screen | Viewer | Editor | Admin, super admin |
|---|---|---|---|
| **Connections** | A notice in place of the list | Approves connections, and sees and ends their own | Approves connections, and sees and ends every connection of the tenant |
| **Builder settings** | Cannot open it | Cannot open it | Every control |

An editor sees no tabs and no **Revoke all**. Opening the settings address as
an editor answers that only an admin or a super admin can open this page. A
tenant that the operator withheld the builder from sees **Builder
connections are not available to this tenant. Ask a super admin to make them
available.**

To walk a connection from start to finish, see
[Connect the builder](../builder/connect.md).

## Connections

**Settings** > **Builder connections**. An editor, an admin or a super admin
can open it.

![The Connections tab: Approve connection and Revoke all above a table of twelve connections. Two are Active with a Revoke button, one is Expired and the rest are Revoked.](images/console-builder-connections-list.png)

The table lists every connection ever approved, 50 to a page, newest first.
Each row shows who approved it and the name the browser gave itself, such as
**Firefox on macOS**. Only approved connections are listed, so waiting and
declined requests never show. A waiting request comes up only from its code,
in the drawer.

| Status | Meaning |
|---|---|
| **Active** | The browser can read and change pages |
| **Expired** | Its days ran out, or the approver's account expired |
| **Revoked** | Someone ended it |

| Control | What it does | Who can use it |
|---|---|---|
| **Settings** | Goes back to the Settings hub. | Everyone who can open the screen |
| **Connections**, **Builder settings** | Tabs that switch between the two screens. | Admin, super admin |
| **Approve connection** | Opens the [Approve a connection](#approve-a-connection) drawer. The builder links here with the drawer open. | Editor, admin, super admin |
| **Revoke all** | Asks **Revoke all builder connections?**, then ends every active connection and declines every waiting request. It is off while no connection is active. | Admin, super admin |
| **Try again** | Shown when **Revoke all** failed. Runs it again. | Admin, super admin |
| **Approved by**, **Key**, **Approved on**, **Last used**, **Expires**, **Status** | The table's columns. **Key** is the fingerprint of the browser's key. **Last used** reads **Never** until the browser makes a call. | Everyone who can open the screen |
| **Revoke** | Shown on an **Active** row. Asks, for example, **Revoke you@example.com's builder connection?**, then ends it. The row turns **Revoked**. | Editor for their own, admin and super admin for any |
| Pager | Moves through the list 50 at a time, such as **Connections 1 to 8 of 8**. | Everyone who can open the screen |

After a revoke, the page says, for example, **you@example.com's connection
revoked.** A browser whose connection ended has to connect again. Ended
connections stay in the list for 90 days.

While your browser is offline, a banner says so and **Approve**, **Decline**,
**Revoke** and **Revoke all** wait until you reconnect.

### Approve a connection

**Approve connection** on the Connections tab. The drawer warns you to
approve only a code you started in the builder in the last 10 minutes.

| Control | What it does | Who can use it |
|---|---|---|
| **Code** | Takes the eight characters the builder shows, with or without the dash and in either case. The lookup starts on its own at the eighth character. | Editor, admin, super admin |
| **Find request** | Looks the code up and shows **Check this request**. | Editor, admin, super admin |
| **Check this request** | Lists **Browser name**, **Key**, **From**, **Requested from**, **Your address**, **Code expires**, **Access**, **Approved as** and **Expires**. On an instance with tenants, it also lists **Tenant**, the tenant the connection will belong to. | Editor, admin, super admin |
| **Valid for** | Picks 30, 90 or 180 days, up to the tenant's **Valid for** setting. **Expires** follows your pick. | Editor, admin, super admin |
| **Your password** or **Authentication code** | Confirms it is you. An account with an authenticator app types its current code. Any other account types its password. | Editor, admin, super admin |
| **Cancel** | Closes the drawer and clears the code and the password. | Editor, admin, super admin |
| **Decline** | Refuses the request. The page says **Request declined.** | Editor, admin, super admin |
| **Approve** | Approves the request for the days you picked. The page says **Connection approved. That browser can edit pages now.** | Editor, admin, super admin |

Check that **Key** matches the key the builder shows. **From** is what the
browser reported, and nothing verifies it. When the request came from
another network than your browser, a warning says so.

A connection lasts the days you picked, never past your own account's
expiry. It can do no more than you can. **Approved as** names your email and
your role, such as **you@example.com, with the editor role**.

The drawer answers each refusal in words:

| The drawer says | Why |
|---|---|
| **Enter the eight-character code the builder shows, such as K7F3-A2M9.** | The code is not eight characters of the builder's alphabet |
| **No request matches this code. Check the code the builder shows.** | No waiting request has this code. A code someone already decided answers the same |
| **This code expired. Connect again from the builder to get a new one.** | The code's 10 minutes ran out while the drawer was open |
| **This request was already approved or declined.** | Someone decided it while the drawer was open |
| **That password is not right.** | The password is wrong. A wrong password or code counts toward the account's lockout |
| **That code is not right. Enter the current code from your authenticator app.** | The authentication code is wrong or was already used |
| **Too many wrong answers. Wait 15 minutes, then try again.** | Too many wrong passwords or codes locked the account for 15 minutes |
| **Enter your password or your authentication code.** | The field held nothing to check. Most browsers ask you to fill in an empty field before this |
| **The key changed after you opened this request. Find the request again.** | The browser's key is no longer the one you checked |
| **An administrator shortened how long a connection can last after you opened this request. Choose again.** | The tenant's **Valid for** changed under you |
| **Builder connections are not available to this tenant. Ask a super admin to make them available.** | The operator withheld the builder from the tenant |
| **The builder is turned off. Turn it on under Settings, Builder connections first.** | **Enabled** is off on the Builder settings tab, so nobody can approve |

The engine's answers behind these messages are listed in
[Connect the builder](../builder/connect.md#connect-and-approve).

## Builder settings

**Settings** > **Builder connections** > **Builder settings**. Only an admin
or a super admin can open it.

![The Builder settings tab with Enabled on, Valid for at 90 days, author and post open to the builder, and 120 writes a minute. Where forms can send has Newsletter signup ticked, a note that no flow starts from a builder form yet, and one static site. Below are the Previous form signing key card and the Server keys card. Harbor Kite Club has a key created 2026-12-23, and Harbor Kite Shop has none. Harbor Kite Shop is chosen, and Your password is filled in above Create server key.](images/console-builder-connections-settings.png)

The builder is off in every tenant until an admin turns it on. While it is
off, the page says **The builder is off. Connected browsers cannot save.**

| Control | What it does | Who can use it |
|---|---|---|
| **Enabled** | Lets connected browsers save pages. It saves at once and says **Setting saved.** Turning it off asks **Turn off the builder?** and waits for **Turn off**. | Admin, super admin |
| **Valid for** | 30, 90 or 180 days, the longest a connection approved from now on may last. The default is 90. Connections already approved keep their expiry. | Admin, super admin |
| **Open to the builder** | The content types whose entries a page may show. A long list becomes a searchable menu. See [Open it to the builder](../builder/content.md#open-it-to-the-builder). | Admin, super admin |
| **Writes a minute for each connection** | How many saves each connection may make in a minute. The default is 120. The highest is the instance's [builder.connection_writes limit](../features/rate-limiting.md#the-sign-in-protections), also 120 unless changed. At the limit the builder waits and saves again. | Admin, super admin |
| **Save** | Saves the three fields above and says **Settings saved.** The boxes ticked under **Open to the builder** show clear again until the page reloads, and the types stay open. When **Enabled** was turned on since the page loaded, the writes field shows empty too, and the engine keeps its number. | Admin, super admin |

### Where forms can send

This card chooses where a form on a builder page may send its posts. The
walkthrough is [Allow destinations](../builder/forms.md#allow-destinations).

| Control | What it does | Who can use it |
|---|---|---|
| **Set up form submissions** | Adds the Forms and Form submissions content types and lets forms send to Form submissions. A tenant that already has Form submissions only gets the permission. | Admin, super admin |
| **schema builder** | A link shown when setup cannot add its types, for example because a content type named forms already exists. | Admin, super admin |
| **Content types** | The content types forms may save posts into. A type anyone can read through public delivery, or one with a unique field, is not listed. | Admin, super admin |
| **Flows** | The flows a form may start. Only flows whose trigger is the builder form event are listed. A note beside a ticked flow says when it can no longer start. | Admin, super admin, with flows on the instance |
| **Create a flow** | A link to **Flows**, shown when no flow starts from a builder form yet. | Admin, super admin |
| **Static sites** | Up to 50 sites whose forms post without a signature, for a site published as static files with no server. See [A site published as static files](../builder/forms.md#a-site-published-as-static-files). | Admin, super admin |
| **Save** | Saves this card and says **Settings saved.** | Admin, super admin |

### Previous form signing key

After a production build replaces a site's form signing key, forms on pages
opened before it keep working for an hour. This card ends that hour early.

| Control | What it does | Who can use it |
|---|---|---|
| **Site** | The site whose previous key to revoke. | Admin, super admin |
| **Revoke previous key** | Asks, for example, **Revoke the previous form signing key of Harbor Kite Club?**, then revokes it. This cannot be undone. | Admin, super admin |

With no replaced key in its hour, the card says, for example, **Harbor Kite
Club has no previous form signing key to revoke.** See
[Replace the signing key](../builder/forms.md#replace-the-signing-key).

### Server keys

A site's server uses its server key to read back a form post the engine
refused, so the visitor gets their answers back. Each site needs its own.
The card lists each site with **No server key** or the day its key was
created, such as **Created 2026-12-23**.

| Control | What it does | Who can use it |
|---|---|---|
| **Site** | The site to create a key for. | Admin, super admin |
| **Your password** or **Authentication code** | Confirms it is you. An account with an authenticator app types its current code. Any other account types its password. | Admin, super admin |
| **Create server key** | Stays off until the field above holds a value. Asks, for example, **Create a new server key for Harbor Kite Club?**, then creates an API key named after the site with the read scopes a site's server needs and no role, and binds it to the site. | Admin, super admin |
| **Server key** | Shows the new key once, with **Copy key**. | Admin, super admin |

After a create, the card says, for example, **Server key of Harbor Kite Club
created.** A wrong password keeps the key from being made, and the field
says **That password is not right.** With no site chosen, the card says
**Choose a site first.** When the site already has a key, the question says
that key keeps working until you delete it on the **API keys** page.

The engine refuses a key with no role when a site's server reads its pages.
So on console 0.35.1, create and bind the server key with the API, as
[Give the site its server key](../builder/forms.md#give-the-site-its-server-key)
shows. A site's earlier key keeps working until you delete it on the
**API keys** screen, so you can deploy the new key first.

## Related

- [Connect the builder](../builder/connect.md): turn the builder on, approve
  a connection and end one, in the console or with the API.
- [Builder](../features/builder.md#who-may-do-what): who may do what.
- [Multi-factor authentication](../features/multi-factor-auth.md): add the
  authenticator app an approval then asks for.
