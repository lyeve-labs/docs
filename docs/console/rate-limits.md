---
title: Rate limit screens
description: Every control on the console's four rate limit tabs and their drawers, what each one does and who can use it.
sidebar:
  order: 23
covers:
  console: ["/admin/settings/rate-limits", "/admin/settings/rate-limits/live", "/admin/settings/rate-limits/tenant", "/admin/settings/rate-limits/tenant/refusals"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install. Custom rules, protection changes, a tenant limit, new address entries and the refusal history need a license with the `rate-limit-pro` feature. See [pricing](https://lyeve.com/pricing/).

The rate limit screens show and change how fast clients may call your
instance. They sit under **Settings** > **Rate limits**, and an admin and a
super admin both see that entry. A super admin's entry opens the **Limits**
tab. An admin's entry opens **Tenant controls**. Every reader gets the same
four tabs: **Limits**, **Right now**, **Tenant controls** and **Refusal
history**.

| Tab | Super admin | Admin |
|---|---|---|
| **Limits** | Every control | The counts, the global limit and the custom rules. They change only their own tenant's rules. |
| **Right now** | The callers of the tenant they are in, and the global limit's callers | Their tenant's callers. Global limit rows are hidden. |
| **Tenant controls** | Every control, for the tenant they are in | Every control, for their own tenant |
| **Refusal history** | The tenant they are in | Their own tenant |

To learn how limits work and walk each task, see
[Rate limiting](../features/rate-limiting.md).

## Limits

**Settings** > **Rate limits**. A super admin opens it from the menu, and an
admin from the **Limits** tab.

The page opens with two counts: **Custom rules** and **Enforced**. **Enforced**
turns amber while a saved rule is switched off. Four sections follow:

- **Global limit** shows one row with **Applies to**, **Rate**, **Burst** and
  **State** (**On** or **Off**). It counts each address across every tenant
  that has no limit of its own. It ships at 50 a second with a burst of 100,
  switched off.
- **Sign-in and reset protections** lists each built-in protection with its
  **Limit** and **Shipped value**, such as **5 per 15 minutes**. A **Changed**
  badge marks one that differs from its shipped value. Only a super admin
  sees this section.
- **Custom rules** lists each rule with **Endpoint**, **Tenant**, **Who**,
  **Rate** and **Burst**. **Tenant** reads **Every tenant** when the rule has
  none. **Who** reads like **Signed-out callers, per address**.
- **Engine limits** lists the limits set by the engine's environment: the
  public routes with a shipped limit of their own and the general public
  limit. **Set by** names the setting, or reads **Shipped default**. Change them in the environment and restart the
  engine. Only a super admin sees this section.

A rate reads per second when it is at least one a second, such as
**50/second**. A slower rate reads per minute, such as **1.5/minute**, or per
hour below one a minute. A rate of zero reads **Blocked**. A rule can carry a
badge: **Disabled** (switched off) or **Blocks everything**.

Two warnings can show above the rules:

- **saved rules are not enforced, because your license does not include
  custom rules** shows when the license lacks `rate-limit-pro` and rules are
  saved. On engine v0.68.0 a switched-on rule is still enforced. Only
  creating and editing rules stop, and you can still delete them.
- **rules block every request, not only the excess** means a rule has a burst
  or rate of zero, so it refuses even the first request.

| Control | What it does | Who can use it |
|---|---|---|
| **Limits**, **Right now**, **Tenant controls**, **Refusal history** | Switch between the four tabs. | Admin, super admin |
| **New rule** | Opens the [New rule](#new-rule-and-edit-rule-drawer) drawer. The empty list shows it too. | Admin, super admin, with `rate-limit-pro` |
| **Edit the global limit** | The pencil. Opens the [Global limit](#global-limit-drawer) drawer. | Super admin |
| **Edit** a protection | The pencil, named for the protection. Opens the [protection drawer](#protection-drawer). | Super admin, with `rate-limit-pro` |
| **Reset** a protection **to its shipped value** | Shown on a changed protection. Asks **Reset** with its name and the value it returns to. | Super admin |
| **Edit the rule for** an endpoint | The pencil. Opens the rule in the **Edit rule** drawer. | Admin for their tenant's rules, super admin for any, with `rate-limit-pro` |
| **Duplicate the rule for** an endpoint | Opens **New rule** filled in from the rule, switched off. | Admin, super admin, with `rate-limit-pro` |
| **Delete the rule for** an endpoint | The trash can. Asks **Delete rule** with its endpoint, then deletes it. | Admin for their tenant's rules, super admin for any |
| Pager | Moves through the custom rules, 50 to a page, such as **Rules 1 to 1 of 1**. | Admin, super admin |

An admin sees **Only a super admin can change a rule for every tenant.** on a
rule with no tenant. To add, copy or remove a rule step by step, see [Write
a custom rule](../features/rate-limiting.md#write-a-custom-rule).

### New rule and Edit rule drawer

**New rule**, **Duplicate** or **Edit** on a rule. **Create** saves a new
rule and **Save** saves an edit.

| Control | What it does | Who can use it |
|---|---|---|
| **Choose a route** | Search by path, method or name, then pick a route to fill **Endpoint**. The list includes flow URLs. | Admin, super admin |
| **Endpoint** | `*` for every request, or a method and a path. A segment may be `{name}`, and the last may be `*`. | Admin, super admin |
| **Tenant** | Empty applies the rule to every tenant. On an edit, a new tenant moves the rule there. | Super admin |
| **Role** | Empty for every caller. `anonymous` matches callers who are not signed in. | Admin, super admin |
| **Count** | **Per address** gives each address its own budget. **Per signed-in account** gives an account one budget across addresses. | Admin, super admin |
| **Requests per second** | How fast the allowance refills. Starts at 10. | Admin, super admin |
| **Burst** | The most requests at once, at least one. Starts at 20. | Admin, super admin |
| **Enforce this rule** | Off keeps the rule saved and unused. | Admin, super admin |
| **Cancel**, **Create** or **Save** | Close the drawer, or save the rule. | Admin, super admin |

A duplicate ends its endpoint in **(copy)**, which is not a valid endpoint.
Change it before **Create**, or the drawer refuses it with **Enter * for
every request, or a method and a path**.

### Global limit drawer

**Edit the global limit**. **Requests per second** and **Burst** count per
address across every route. **Enforce the global limit** turns it on or off.
**Save** applies it at once.

### Protection drawer

**Edit** on a protection. The title is the protection's name, and the text
under it gives the shipped value. **Requests** is at least one, because zero
would lock everyone out. **Window in minutes** is at most a day.

## Right now

**Settings** > **Rate limits** > **Right now**. An admin and a super admin can
open it.

![Right now with one caller at its limit: a caller on the ferry_board rule at 0 of 5, beside three callers on the sign-in protections.](images/console-rate-limits-right-now.png)

**Callers at their limit** counts the rows with nothing left. The table lists
each caller a limit is counting now, one row per caller and limit:

- **Caller** is the address the requests come from, with its end masked. Under
  it, **Tenant** and the tenant's id, such as **Tenant default**, **Every
  tenant** for the global limit, or **No tenant**. Where the instance masks personal data in answers, the address
  reads **[redacted-ip]**. See [PII masking](../features/pii-masking.md).
- **Endpoint** is the endpoint of the limit that counts the caller.
- **Left** reads like **2 of 5**: the requests left, out of the burst. It
  turns red at zero.
- **Resets in** is the time until the allowance is full again. It reads
  **now** when it is full.

The table is a snapshot from the one engine process that answered. With more
than one, each counts on its own unless they share a store. See [Share the
limits across replicas](../features/rate-limiting.md#share-the-limits-across-replicas).
**Nobody is near a limit** shows when no caller is counted. The tab has no
controls of its own. To see a caller appear, follow [See who is near a
limit](../features/rate-limiting.md#see-who-is-near-a-limit).

## Tenant controls

**Settings** > **Rate limits** > **Tenant controls**, titled **Tenant rate
limits**. An admin and a super admin can open it. It acts on the tenant you
are in.

The **Tenant limit** card reads **This tenant has no limit of its own.**, or
gives the limit, such as **200/second, bursts of 400**, with **Enforced** or
**Off**. A tenant limit replaces the global limit for the tenant's requests.
The sentence under it names the engine limit that caps it, when one is set.

**Address lists** carries the entry count, such as **0 of 500 entries**. An
allowed address skips the tenant's own rules and limit. A denied one is
refused with 403 before any rule counts it. An address on both lists is
allowed.

| Control | What it does | Who can use it |
|---|---|---|
| **Set a limit** or **Edit** | Opens the **Tenant limit** drawer. | Admin, super admin, with `rate-limit-pro` |
| **Clear** | Shown while a limit is set. Asks **Clear the tenant limit?**, then the tenant goes back to the global limit and the engine limit. | Admin, super admin |
| **New address** | On the **Allow list** or **Deny list** card. Opens the **New address** drawer for that list. | Admin, super admin, with `rate-limit-pro` |
| **Delete** an address | The trash can. Asks **Remove** with the address and the list, then removes it. | Admin, super admin |

Each list shows **Address** and **Note**. An address you enter alone is saved
as a range of one, so `198.51.100.7` is listed as `198.51.100.7/32`.

The **Tenant limit** drawer holds **Rate, requests per second**, **Burst** and
**Enforce this limit**, with **Cancel** and **Save**. When an engine limit
caps the tenant, each field's hint gives the highest value allowed. An admin
cannot save a limit looser than the engine's.

The **New address** drawer holds these controls:

- **List** chooses **Allow** or **Deny**.
- **Address or range** takes one IPv4 or IPv6 address or a CIDR range, such
  as `203.0.113.0/24`.
- **Note** says why the entry is there, up to 255 characters.
- **Cancel** closes the drawer, and **Create** adds the entry.

An admin cannot deny the address they are signed in from unless the allow
list covers it. The drawer then shows **That entry would lock you out** and
asks you to allow your own address first. A super admin's entry is saved
without this check. A deny list spares a super admin only until their session
token expires, 15 minutes by default, and then refuses the renewal and the next
sign-in from that address. Allow your own address first. Check the range before
you save: `0.0.0.0/0` refuses every IPv4 request to the tenant that does not
come from an allowed address or a super admin whose token is still valid.

Without the license, **Set a limit** and **New address** are disabled.
Saved entries still apply, and you can still clear the limit and remove
entries. To walk these tasks, see [Give a tenant its own
limit](../features/rate-limiting.md#give-a-tenant-its-own-limit) and [Block
or allow addresses](../features/rate-limiting.md#block-or-allow-addresses).

## Refusal history

**Settings** > **Rate limits** > **Refusal history**. An admin and a super
admin can open it. It needs a license with the `rate-limit-pro` feature.

![Refusal history for the last day: 14 requests refused, with one row each for a sign-in protection, a deny list entry and a custom rule, giving the route or address, the count and the last time.](images/console-rate-limits-refusals.png)

The window switch offers **Last hour**, **Last day** and **Last week**, and
the tab opens on **Last day**. The line above the table gives the total,
such as **14 requests refused.** Each row is one rule or list entry, most
refused first:

- **Refused by** reads **Custom rule**, **Protection**, **Global limit**,
  **Tenant limit** or **Deny list**.
- **Route or address** is the rule's endpoint, or the range for a deny list
  entry.
- **Requests** is how many it refused in the window.
- **Last** is the minute of the latest refusal, in UTC.

| Control | What it does | Who can use it |
|---|---|---|
| **Last hour**, **Last day**, **Last week** | Choose the window the counts cover. | Admin, super admin, with `rate-limit-pro` |

A rule deleted and created again counts on a row of its own. **No refused
requests** shows when nothing was refused in the window. The history covers
the tenant you are in. See [See what was
refused](../features/rate-limiting.md#see-what-was-refused).

## What has no screen

The limit a super admin gives a public route on the general public limit has
no console screen. **Engine limits** lists neither those routes nor their
limits, so read and change them with the API. See [Give a public route its own
limit](../features/rate-limiting.md#give-a-public-route-its-own-limit).
Every control on these tabs calls the Admin API, listed in
[Routes](../features/rate-limiting.md#routes).
