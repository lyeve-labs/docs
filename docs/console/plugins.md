---
title: Plugins
description: What the Plugins list and a feature's page show, what each state means, who can open them, and how to change a feature's settings.
sidebar:
  order: 31
covers:
  console: ["/admin/plugins", "/admin/plugins/[name]", "/admin/settings/configuration"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

The Plugins screens show which features run on this engine and why one is
off. Each feature has a page of its own with the routes it serves. The
screens hold no settings. A feature's **Settings** button opens
**Configuration**, where its settings live.

**Plugins** sits under **Operations** in the sidebar. An admin and a super
admin see it. Any other role has no entry, and the engine refuses it the
list.

## Who sees what

| Part | Super admin | Admin | Any other role |
|---|---|---|---|
| The list | Yes | Yes | No |
| A feature's name, state and routes | Yes | Yes | No. The page says your role cannot open it. |
| The error a failed feature stopped with, and its version | Yes | No | No |
| **Settings** button | Yes | No | No |
| **Requests** statistics | Yes | No | No |

## The list

**Operations** > **Plugins**. Admin or super admin.

![The Plugins list on a licensed engine: 53 of 53 plugins running, the search, the category menu, the five state boxes, Manage license and the Content category with each feature Running.](images/console-plugins-list.png)

The line under the title counts the features that run, such as **53 of 53
plugins running**. The rows sit under their category: **Content**,
**Delivery**, **Access**, **Automation**, **Insight**, **Operations**,
**Compliance**, **AI** and **Platform**. A feature that names no category
goes under **Other**. Each row shows the feature's name, a line on what it
does and its state. A **Beta** badge marks a feature still in beta.

The state is one of five:

| State | What it means |
|---|---|
| **Running** | The feature started and serves its routes. |
| **Failed** | The feature is in this build and enabled, but did not start. A super admin sees the error in red under the row, and an admin sees the state alone. Its routes answer `404` until it starts. |
| **Not included in your license** | The license in force does not carry the feature. When the license names where to get it, a link under the row leads there. |
| **Not started** | The license carries the feature, but the engine did not start it. The row shows the engine's reason, such as a feature left off the `LYEVE_PLUGINS` list. |
| **Not in this build** | The engine was built without the feature. |

When a feature fails, a red notice above the list reads **One plugin failed
to start**, or counts them. Its **Show them** button narrows the list to the
failed features.

| Control | What it does | Who can use it |
|---|---|---|
| **Manage license** | Opens **Settings** > **License**. It is gone when the engine has no license support. | Admin, super admin |
| **Search plugins** | Shows only the features whose name or description holds the words you type. | Admin, super admin |
| Category menu (**All categories**) | Shows one category. It lists only the categories that hold a feature. | Admin, super admin |
| **Failed**, **Running**, **Not included in your license**, **Not started**, **Not in this build** | Show only the features in the states you tick. None ticked shows every state. | Admin, super admin |
| **Show them** | Clears the search and the category, and ticks **Failed** alone. It shows only while a feature has failed. | Admin, super admin |
| A row | Opens the feature's page. | Admin, super admin |
| **View the license**, **View the plan**, **View the add-on**, **View the add-ons** or **How to get a license that includes it** | Opens the license page, or the page that sells a license with the feature. It shows under a feature in **Not included in your license**. | Admin, super admin |

When no row matches, the list reads **No plugins match these filters**.

## A feature's page

**Operations** > **Plugins**, then a row. Admin or super admin.

![The API keys page for a super admin: Name, Category, State and Running since, the seven routes with Who can call it, the Settings button and the request statistics.](images/console-plugins-detail.png)

The title is the feature's name, with what it does below it. Then come these
facts, each from the engine:

- **Name**: the name the engine knows the feature by, such as `apikey`. This
  is the name you type in `LYEVE_PLUGINS` and in the settings routes.
- **Category**: where the list files it.
- **State**: one of the five states above. A feature that is off shows the
  engine's reason, and a link when the license lacks it and names where to get it.
- **Version**: the version the feature reports. A feature that reports none
  has no row. An admin never sees this row.
- **Running since**: when it started, with how long ago. It shows only while
  the feature runs.

**What it serves** lists each route the feature serves, with a count. **Who
can call it** names the callers: **Anyone**, **Signed-in users**, **Admins**
or **Super admins**. A feature that is off reads **Not running**. A feature
that works without routes of its own reads **No routes of its own**.

**Requests** shows a super admin what the profiler sampled through this
feature, across every tenant. **Requests sampled** counts them. **Average**
and **Slowest** time them, and **Allocated** sums the memory they took.
Resetting the profiler restarts the count. Before the first sampled request
it reads **No requests sampled yet**. When the profiler is not running it
reads **Request statistics unavailable**.

| Control | What it does | Who can use it |
|---|---|---|
| **Plugins** | Goes back to the list. | Admin, super admin |
| **Settings** | Opens **Settings** > **Configuration** with this feature's settings alone. | Super admin |
| **View the license**, **View the plan**, **View the add-on**, **View the add-ons** or **How to get a license that includes it** | Opens the license page, or the page that sells a license with the feature. It shows when the license lacks the feature. | Admin, super admin |
| Routes table (**Method**, **Path**, **Who can call it**) | Lists the routes the running feature serves. It has nothing to press. | Admin, super admin |
| **Open the profiler** | Opens the request profiler. See [Profiler](observability.md#profiler). | Super admin |
| **Requests sampled**, **Average**, **Slowest**, **Allocated** | Show the sampled requests. They have nothing to press. | Super admin |

The address `/admin/plugins/<name>/config` has no screen of its own. It
opens **Settings** > **Configuration** with that feature's settings alone,
as the **Settings** button does. An admin who opens it reads **Your role
cannot open configuration.**

## Change a feature's settings

A super admin changes a feature's settings. Only some features have
settings, such as **Flows**, **API keys**, **AI content** and **Email**. The example
below sets how long **Flows** keeps its run records.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **Plugins** and choose **Flows**.
2. Select **Settings**. **Configuration** opens with the notice **Showing the
   settings of the flow plugin.** Only the feature's settings are listed.
3. In the **FLOW_RUN_RETENTION** row, type `720h`.
4. Select **Save** in that row.

The row reads **Saved. It applies now.** and its badge changes from
**default** to **saved here**. A setting the engine reads at start reads
**Saved. It applies when the engine next restarts.** instead.

To go back to the default, empty the field and select **Save**. The badge
reads **default** again. **Show every setting** in the notice lists every
setting once more. A feature with no settings reads **The search plugin has
no settings, or is not running.**, with its own name.

</div>
<div data-path="api">

Put a super admin's token in `TOKEN`. See [Get a Bearer
token](api-access-and-credentials.md#get-a-bearer-token). Read which
settings the feature has, by its **Name**:

```bash
curl http://localhost:3001/api/admin/plugins/apikey/schema \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a JSON Schema. Each property is a setting, with its title,
type and default:

```json
{
  "title": "API Key Configuration",
  "description": "Settings for creating and managing API keys.",
  "type": "object",
  "properties": {
    "monthly_limit": {
      "title": "Monthly Request Limit",
      "description": "Max requests per month per key (0 = unlimited)",
      "type": "integer",
      "minimum": 0,
      "default": 0
    }
  },
  "required": ["monthly_limit"]
}
```

Save values with `PUT`:

```bash
curl -X PUT http://localhost:3001/api/admin/plugins/apikey/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"monthly_limit": 1000}'
```

The answer is what is now stored, `{"monthly_limit":1000}`, and it applies
at once. A `PUT` replaces every value stored this way for the feature, so
send every setting you want to keep. `GET` on the same path reads them back.
It answers `404` with `no stored configuration for plugin: apikey` while
nothing is stored.

To drop the stored values, send `POST` to
`/api/admin/plugins/apikey/config/reset`. The answer lists the defaults the
feature declares, here `{"monthly_limit":0}`.

The engine refuses three things:

- A key the feature does not declare answers `422`, such as `not a setting
  of plugin flow: retention`.
- A feature with no settings answers `404` with `no configuration schema for
  plugin: search`.
- A setting only the operator sets, through an environment variable or the
  configuration file, answers `422`.

An admin may read the schema and the stored values. Only a super admin may
save or reset them. The audit log records each save as
`plugin.config.update` and each reset as `plugin.config.reset`, with the
stored values before and after and each credential masked.

</div>
</div>

A value set in an environment variable or a configuration file wins over a
value saved here. See [Change a
setting](../how-to/change-a-setting.md#1-find-where-the-setting-lives) for
the order, and [Configuration](settings.md#configuration) for every control
on that screen.

## Related

- [Licensing and tiers](../concepts/licensing-and-tiers.md#check-what-is-running):
  what each license carries, and choosing which features start.
- [Change a setting](../how-to/change-a-setting.md): where a setting's value
  comes from, and how to set it in each layer.
