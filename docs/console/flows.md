---
title: Flow screens
description: Every control on the console's Flows screens, the flow editor, Datasources and Variables, what each one does and who can use it.
sidebar:
  order: 15
covers:
  console: ["/admin/flows", "/admin/flows/[id]", "/admin/flows/datasources", "/admin/flows/variables"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

> **Included free** on every install, up to twenty flows per tenant. Datasources, more flows and the outbound nodes need a license with the `flow-pro` feature. See [pricing](https://lyeve.com/pricing/).

The **Flows** screens build automations and custom API endpoints on a
canvas. **Flows** sits in the sidebar below **Schema builder**, and every
signed-in account sees it. The list shows each reader only the flows their
access rules let them read. An editor with no rule on flows sees an empty
list with no **New flow** or **Import**. Four screens make up the group:

- **Flows**, the list of the tenant's flows.
- The flow editor, one flow on a canvas.
- **Datasources**, the saved connections that nodes use by name.
- **Variables**, the values that every flow reads as `vars.<key>`.

**Flows** and **Datasources** carry a **Beta** badge. To learn what a flow is
and walk one from start to finish, see [Flows](../features/flows.md).

| Screen | Super admin | Admin | Any other role |
|---|---|---|---|
| **Flows** list | Every control | Every control, unless an access rule names `admin` | The flows and buttons its rules grant |
| Flow editor | Every control | Every control, unless an access rule names `admin` | The buttons its rules grant |
| **Datasources** | Every control | Every control except **Allow writes** and **Allow private addresses** | No. The screen reads that your role cannot open it. |
| **Variables** | Every control | Every control | No. It reads **Your role cannot open flow variables.** |

[Roles and licenses](#roles-and-licenses) at the end of this page names the
action behind each button.

## Flows

**Flows** in the sidebar. Every signed-in account can open it.

![The Flows list filtered to orchard: Orchard frost alert is Disabled on a Schedule trigger at v1, Orchard harvest log is Published on a Manual trigger at v2 with a Succeeded last run, and Orchard price sheet is a Draft API request flow, unpublished.](images/console-flows-list.png)

Each row is one flow. The columns are:

- **Name**, a link that opens the flow editor.
- **Slug**, which names the flow in its URLs.
- **Status**: **Draft**, **Published**, **Disabled** or **Blocked**. Point at
  **Blocked** to read why: a node type the flow uses is not available on
  this engine.
- **Trigger**: **API request**, **Webhook**, **Schedule**, **Event** or
  **Manual**.
- **Version**, the live version, such as **v2**, or **unpublished**.
- **Last run**, the status of the newest run and how long ago it started, or
  **never**.

| Control | What it does | Who can use it |
|---|---|---|
| **Datasources** | Opens the **Datasources** screen. | Admin, super admin |
| **Variables** | Opens the **Variables** screen. | Admin, super admin |
| **Import** | Opens the **Import a flow** drawer. | `create` on flows |
| **New flow** | Opens the **New flow** drawer. The empty list shows it too. | `create` on flows |
| **Search flows** | Filters the list by name or slug as you type. The address keeps the search. | Anyone who can open the list |
| **All**, **Draft**, **Published**, **Disabled**, **Blocked** | Filters the list by status. | Anyone who can open the list |
| Flow name | Opens the flow editor. | `read` on the flow |
| Trash button | Asks **Delete flow** with the name, then deletes the flow with its versions and runs. | `delete` on the flow |
| **Clear filters** | Shown when no flow matches. Clears the search and the status. | Anyone who can open the list |
| Pager | Moves through the flows, 50 to a page. It reads the range, such as **Flows 1 to 3 of 3**. | Anyone who can open the list |

The **New flow** drawer asks for two values:

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The flow's name. It fills **Slug** until you edit the slug. | `create` on flows |
| **Slug** | Lower case letters, digits, hyphens and underscores, starting with a letter. | `create` on flows |
| **Create** | Creates a draft and opens it in the editor. The 21st flow is refused without `flow-pro`. | `create` on flows |
| **Cancel** | Closes the drawer and creates nothing. | `create` on flows |

The **Import a flow** drawer takes a definition exported from a flow:

| Control | What it does | Who can use it |
|---|---|---|
| **Definition file** | Picks a JSON or YAML file. | `create` on flows |
| **Or paste the definition** | Takes pasted JSON or YAML in place of a file. | `create` on flows |
| **Mode** | **Create a new flow**, or **Replace the draft of an existing flow**. A replaced flow keeps running its published version until you publish again. | Replace needs `update` on that flow |
| **Slug** | For a new flow, the slug to use. Leave it empty to keep the slug in the definition. | `create` on flows |
| **Slug of the flow to replace** | Shown in replace mode. Names the flow whose draft is replaced. | `update` on that flow |
| **Replace that flow's draft** | Shown when the slug is taken. Switches the import to replace mode. | `update` on that flow |
| **Import** | Imports the definition and opens the flow. A definition that names a datasource the tenant lacks imports with a warning and **Open the flow**. | As **Mode** |
| **Cancel** | Closes the drawer. | Anyone |

To create, import or export a flow step by step, see
[Move flows between tenants and instances](../features/flows.md#move-flows-between-tenants-and-instances).

## Flow editor

**Flows** > a flow's name. You can open a flow you may read.

![The flow editor for Orchard harvest log, Published v2 and Saved, with More actions open on Auto layout, Use a template, Import, Export, Shortcuts and Guide. The toolbar ends with Run, Test, Save and Publish.](images/console-flows-menu.png)

On a window 768 pixels wide or more, the editor opens full screen, with the
console's sidebar and header hidden. **Exit focus mode** in the toolbar brings
them back, and the console remembers that choice in this browser. While they
are hidden, press Ctrl+K, or Cmd+K on a Mac, to open **Go to** and move to
another page. **Flows**, at the start of the toolbar, goes back to the list.

The editor has a toolbar across the top. Below it, the **Palette** is on the
left, the canvas is in the middle and the **Inspector** is on the right. A
drawer under the canvas holds the **Test**, **Runs** and **Guide** tabs.
The toolbar shows a button only to an account that may use it.

| Control | What it does | Who can use it |
|---|---|---|
| **Flows** | Goes back to the list with its filter. With unsaved changes, it asks **Discard the changes** first. | Anyone who can open the flow |
| **Datasources** | Opens **Datasources**. The database icon, with its label on a wide screen. | Admin, super admin |
| **Variables** | Opens **Variables**. The label shows on a wide screen. | Admin, super admin |
| **More actions** | The `...` button. Opens the menu in the next table. | Anyone who can open the flow |
| **Flow name** | Renames the flow in the draft. | `update` |
| Slug and status | The slug, then a badge such as **Draft**, **Published v2**, **Disabled v3** or **Blocked**. | Read only |
| **Unsaved changes** / **Saved** | Says whether the draft on the canvas is saved. | Read only |
| Problems, such as **1 problem** | Shown while the draft has problems. Opens **Fix these before publishing**, where **Go to** selects the node. | Anyone who can open the flow |
| **Ask the assistant about this problem** | Sends the problem to the console assistant. | `update`, with the [AI assistant](../features/ai-assistant.md) on |
| **Node palette** / **Inspector** | On a narrow screen, show or hide the two side panels. | Anyone who can open the flow |
| **Undo** / **Redo** | Undo or redo the last change on the canvas. Ctrl+Z and Ctrl+Shift+Z do the same. | Anyone who can open the flow |
| **Focus mode** / **Exit focus mode** | Hides the console's sidebar and header so the editor fills the window, or brings them back. Ctrl+Shift+F does the same. | Anyone who can open the flow |
| **Disable flow** | The circle with a line. Stops the published flow at once, with no question. Shown on a published flow. | `activate` |
| **Delete flow** | The trash button. Asks, then deletes the flow, its versions and its runs. | `delete` |
| **Run** | Asks **Run the published flow?**, then runs the published version for real, with the input from the **Test** tab. Shown on a published flow. | `activate` |
| **Test** | Runs what is on the canvas as a test, unsaved changes included, and shows it on the **Test** tab. | `activate` |
| **Save** | Saves the draft. Ctrl+S does the same. Grayed out with no unsaved changes. | `update` |
| **Publish** | Saves the draft if needed, stores it as a new version and starts the trigger. Grayed out while the draft has problems or is already live. | `activate` |

**Run** acts for real: email is sent, services are called and content is
written. Unpublished changes are not part of the run.

The **More actions** menu:

| Item | What it does | Who can use it |
|---|---|---|
| **Auto layout** | Rearranges the nodes on the canvas. | `update` to save it |
| **Use a template** | Opens the **Use a template** drawer. | `update` |
| **Import** | Opens **Import a definition**, which replaces this flow's draft. | `update` |
| **Export** | Opens the export of the saved draft. | `read` |
| **Shortcuts** | Shows the keyboard shortcuts under the toolbar. Choose it again to hide them. | Anyone who can open the flow |
| **Guide** | Opens the **Guide** tab. | Anyone who can open the flow |

### Palette and canvas

The **Palette** lists every node type by group: **Data**, **Integration**,
**Transform**, **Control** and **Output**, then the nodes that other features
add. Each row shows the node's name and its type, such as **Log** and `log`.

| Control | What it does | Who can use it |
|---|---|---|
| **Find a node** | Filters the node types. | Anyone who can open the flow |
| A node type | Adds the node to the canvas and selects it. A type outside your license carries a lock. | `update` to save it |
| **Lock Palette width** / **Collapse Palette** | Keep the panel at its width, or fold it away. | Anyone who can open the flow |
| Canvas | Drag a node by its header. Drag from an output port to an input port to connect two nodes. Delete or Backspace removes the selection. | `update` to change |
| **Zoom out** / **Zoom in** / **Fit to screen** / **Minimap** | Change the view of the canvas. The zoom level shows between them. | Anyone who can open the flow |

An empty canvas offers three starts: **Start from the palette**, **Use a
template** and **Import YAML or JSON**. The last one needs `update`.

### Inspector

The **Inspector** edits whatever is selected. With a node selected, it shows
the node's settings, generated from the node type, and **Delete node**. With
nothing selected, it shows the flow's settings and its versions.

![The Inspector of Orchard harvest log with nothing selected: Trigger type Manual, the Slug and Description fields, Advanced folded, the available datasources and variables, and Versions, where v2 is live and v1 offers Roll back.](images/console-flows-versions.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Trigger type** | **API request**, **Webhook**, **Schedule**, **Event**, **Manual**, or a trigger another feature adds. The trigger's own fields follow. | `update` |
| **Endpoints** | For a flow called over HTTP, the addresses it answers at once published. | Read only |
| **Slug** | Names the flow in its REST URL and on GraphQL, gRPC and realtime. It must be unique in the tenant. | `update` |
| **Description** | A note about the flow. | `update` |
| **Advanced** > **Run timeout** / **Step timeout** | Limit the whole run and each node, as a duration such as `10s`. | `update` |
| **Advanced** > **Max steps** | Caps the number of steps in a run. | `update` |
| **Advanced** > **On error** | **Stop** ends the run at the first failed node. **Continue** marks the node failed and goes on. | `update` |
| **Available names** | Lists the datasources and the variables that nodes can name. | Read only |
| **Versions** > **Roll back** | Publishes that version again as a new version, at once, and puts it in the draft. The live version reads **live**. | `activate` |
| **Open the guide** | With a node selected, opens the **Guide** tab. | Anyone who can open the flow |
| **Ask the assistant about this node** | With a node selected, asks the console assistant about it. | `update`, with the assistant on |
| **Tables** | For a node on a database datasource, lists its tables and inserts a column. | Admin, super admin |

The fields of each trigger and node are in the
[flow definition reference](../reference/flow-definition.md).

### Test, Runs and Guide tabs

The drawer under the canvas has three tabs. **Collapse drawer** folds it
away, and the bar above it resizes it.

![The Runs tab's live run of Orchard harvest log opened on the Test tab: Succeeded, Live run, 9.0 ms, the trigger and Log steps, and the Log step's INPUT and OUTPUT with copy buttons.](images/console-flows-run.png)

| Control | What it does | Who can use it |
|---|---|---|
| **Test** > **Trigger** | The JSON input the test sends, filled with a sample for the trigger type. | Anyone who can open the flow |
| **Test** > **Allow side effects** | Off by default. On, writes and outgoing calls take effect instead of running as dry runs. | `activate` |
| **Test** > **Stop after node** | Stops the test after the chosen node. The default is **Run to the end**. | Anyone who can open the flow |
| **Test** > **Run test** | Runs the canvas as a test and shows the run beside the form. | `activate` |
| **Runs** | Lists the flow's runs, newest first: **Status**, **Trigger**, **Kind** (**Live** or **Test**), **Duration** and **Started**. The tab shows the count. | `read` |
| **Open run** | The play button on a row. Opens that run on the **Test** tab. | `read` |
| Runs pager | Moves through the runs. | `read` |
| **Guide** | Explains flows, how data moves, expressions, templates, tests and export. | Anyone who can open the flow |

The run viewer heads a run with its status, **Test run** or **Live run**,
its duration and its id. Below that, each step is a row with its node, time
and status. Choose a step to see its **INPUT** and **OUTPUT**, or its error.

| Control | What it does | Who can use it |
|---|---|---|
| **Tree** / **Raw** | Show the values as a tree or as raw JSON. | `read` |
| **Run again** | Runs the test again with the same input. Shown on a test run. | `activate` |
| Copy buttons | Copy the step, its input or its output. | `read` |
| **Show the step** | In the failure notice, selects the step that failed. | `read` |

A role that cannot read the data a run used sees **Values withheld**, and
the inputs, outputs and errors stay hidden. To test, publish, roll back and
read a run step by step, see
[Test, publish and roll back](../features/flows.md#test-publish-and-roll-back).

### Use a template drawer

**More actions** > **Use a template**, or **Use a template** on an empty
canvas. A template puts its trigger and nodes on the canvas. The flow keeps
its name and slug, and nothing is saved until you choose **Save**.

| Control | What it does | Who can use it |
|---|---|---|
| **Use** | Puts that template on the canvas. | `update` to save it |
| **Needs** links | Open the variable, datasource or content type the template needs. | Anyone who can open the flow |
| **Save a template** | Unfolds the form that saves a template of your own. | `update` on the flow |
| **Save this flow as a template** | Saves this flow's canvas as a template under its slug. The answer reads **Template saved**. | `create` on flows |
| **URL** / **Or a file** / **Or paste the definition** | Take a template from an http or https address, a file or pasted text. Private and loopback addresses are refused. | `create` on flows |
| **Save** | Saves the template from those fields. The same slug replaces a saved template. | `create` on flows |
| **Delete the template** | The trash button on a card marked **Saved**. Asks, then deletes it. Flows started from it do not change. | `delete` on flows |
| **Cancel** | Closes the drawer. | Anyone |

Each card shows the trigger type and the node count, such as **Event trigger,
3 nodes**. To pick and set up a built-in template, see
[Flow templates](../how-to/flow-templates.md).

### Export and Import a definition

**More actions** > **Export** opens **Export** and the flow's name. It shows
the saved draft without its secrets. Datasources appear by name only.

| Control | What it does | Who can use it |
|---|---|---|
| **JSON** / **YAML** | Picks the format. | `read` |
| **Copy** | Copies the text. | `read` |
| **Download JSON** / **Download YAML** | Saves the text as a file named for the slug. | `read` |
| **Close** | Closes the window. | `read` |

**More actions** > **Import** opens **Import a definition**. The definition
replaces this flow's draft. The published version keeps running until you
publish again.

| Control | What it does | Who can use it |
|---|---|---|
| **Definition file** / **Or paste the definition** | Take a JSON or YAML definition. | `update` |
| **Import** | Replaces the draft. The answer names the new draft and any missing datasource. | `update` |
| **Cancel** | Closes the drawer. | Anyone |

## Datasources

**Flows** > **Datasources**. An admin or a super admin can open it.

![Datasources listing orchard_api, an HTTP base, and orchard_db, a Postgres database, among its rows. The Edit orchard_api drawer shows Kind HTTP base, the Base URL, the Authentication types with Bearer token chosen, an Accept header, Allow writes and Allow private addresses.](images/console-flows-datasource.png)

A datasource is an encrypted connection that a node uses by its name. A card
above the table says how to post to Slack, Discord or Telegram through an
HTTP datasource. Each row shows:

- **Name** and **Kind**: **Postgres**, **MySQL**, **SQL Server**, **HTTP
  base** or **Google Sheets**.
- **Secret**: **Stored** when the datasource holds a secret, or **none**.
- **Writes**: **allowed** or **read only**.
- **Private ranges**: **allowed** or **refused**.
- **Connection**: **not tested** until you test it. Then **connected** with
  the time it took, or **failed** with the reason, such as **connection
  failed**.
- **Updated**, how long ago it changed.

| Control | What it does | Who can use it |
|---|---|---|
| **New datasource** | Opens the **New datasource** drawer. | Admin, super admin, with `flow-pro` |
| **Test connection** | The plug button. Tries the connection and shows the answer in **Connection**. | Admin, super admin, with `flow-pro` |
| **Edit** | The pencil. Opens the drawer for that datasource. | Admin, super admin, with `flow-pro` |
| **Delete** | The trash button. Asks, then deletes it. Flows that use it fail at that node until you create it again. | Admin, super admin |

Without `flow-pro`, **New datasource** is grayed out with **Not included in
your license**. **Test connection** and **Edit** are grayed out with **Your
license does not include datasources**. A delete still works. With no
datasource yet, the page says the feature is not enabled.

The drawer shows the fields of the chosen kind. **Kind** cannot change on an
existing datasource.

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The name nodes use. Lower case letters, digits, dashes and underscores, starting with a letter. | Admin, super admin |
| **Kind** | Picks the connection type and the fields below. | Admin, super admin |
| **Host** / **Port** / **Database** / **User** / **Password** | The database connection. **Port** starts at 5432 and keeps it when you change the kind, so type 3306 for MySQL or 1433 for SQL Server. | Admin, super admin |
| **TLS** | **Require TLS**, **Prefer TLS** or **No TLS** for Postgres. MySQL offers **Require TLS**, **TLS without verifying the certificate** or **No TLS**. SQL Server offers **Require TLS** and **No TLS**. | Admin, super admin |
| **Base URL** | For **HTTP base**, the root of every request the nodes send. | Admin, super admin |
| **Chat id (optional)** | For a Telegram bot API base, the chat a `chat.notify` node posts to. | Admin, super admin |
| **Authentication** > **Type** | **None**, **Bearer token**, **Basic** or **OAuth2 client credentials**. A node's own Authorization header wins. | Admin, super admin |
| **Token** / **User** / **Password** | The credential for **Bearer token** or **Basic**. | Admin, super admin |
| **Token URL** / **Client id** / **Client secret** / **Scopes** / **Audience** | The fields for **OAuth2 client credentials**. **Scopes** are space separated. | Admin, super admin |
| **Headers** > **Header** / **Value** / **Secret** | A header sent with every request. **Secret** stores the value encrypted. | Admin, super admin |
| **Add header** / remove button | Add a header row, or remove one. | Admin, super admin |
| **Service account JSON** / **API base (optional)** | For **Google Sheets**, the key file Google issued and an optional other API address. | Admin, super admin |
| **Allow writes** | Off by default. On, a `db.query` node may commit. | Super admin |
| **Allow private addresses** | Off by default. On, hosts that resolve to a private address range are allowed. | Super admin |
| **Create** / **Save** / **Cancel** | Create the datasource, save the changes, or close. | Admin, super admin, with `flow-pro` |

A stored secret is never shown. Leave every secret field empty to keep it.
Typing one secret replaces all the stored secrets, so enter every secret the
datasource needs. An admin sees the two **Allow** switches grayed out with
**Only a super admin can change this.** On a datasource a super admin granted
writes or private addresses, an admin cannot change its host, port or
address either. To use a datasource in a flow, see
[Connect outside systems](../features/flows.md#connect-outside-systems).

## Variables

**Flows** > **Variables**. An admin or a super admin can open it.

![Variables listing vars.orchard_api_token, whose value shows ******** and a secret badge, and vars.orchard_region set to eu-west, among its rows. The Edit vars.orchard_api_token drawer shows the fixed Key, an empty New value and the Secret switch on.](images/console-flows-variables.png)

A variable is a value for the tenant that every flow can read as
`{{ vars.<key> }}`. Each row shows the **Key** as `vars.<key>`, the **Value**
and when it was **Updated**. A secret shows `********` and a **secret**
badge. It is stored encrypted, never shown again and never written to a run
record.

| Control | What it does | Who can use it |
|---|---|---|
| **New variable** | Opens the **New variable** drawer. | Admin, super admin |
| **Search variables** | Filters by key or value as you type. Secret values are not searched. | Admin, super admin |
| **Clear filters** | Shown when nothing matches. Clears the search. | Admin, super admin |
| **Edit** | The pencil. Opens **Edit vars.** and the key. | Admin, super admin |
| **Delete** | The trash button. Asks **Delete variable**, then deletes it. Expressions that use it fail. | Admin, super admin |
| **Key** | The name after `vars.`. Fixed once the variable exists. | Admin, super admin |
| **Value** / **New value** | The value. On a secret, **New value** replaces the stored one, and an empty field keeps it. | Admin, super admin |
| **Secret** | Off by default. On, the value is stored encrypted and never shown again. | Admin, super admin |
| **Create** / **Save** / **Cancel** | Create the variable, save it, or close. | Admin, super admin |
| Pager | Moves through the variables. | Admin, super admin |

Variables are free. To set one step by step, see
[Connect outside systems](../features/flows.md#connect-outside-systems).

## Roles and licenses

Flows use the access rules on **Access** > **Permissions**. A rule on `flows`
covers every flow in the tenant, and a rule on `flow:<slug>` covers one flow.
Each control above needs one action:

| Action | What it lets a role use |
|---|---|
| `read` | The flow in the list, the editor, **Runs**, **Open run**, **Export** |
| `create` | **New flow**, **Import** in the list, **Save this flow as a template**, the template **Save**. These need the rule on `flows`. |
| `update` | **Save**, so a change to the name, the canvas or the Inspector is kept. Also **Use a template** and **Import** in the editor. |
| `delete` | **Delete flow**, the list's trash button, **Delete the template** |
| `activate` | **Publish**, **Disable flow**, **Roll back**, **Run**, **Test**, **Run test**, **Run again** |

A super admin can always do everything. An admin can until a rule names
`admin` for the resource. Every other role needs a rule. **Datasources** and
**Variables** answer only an admin and a super admin, because they hold
credentials.

Without `flow-pro`, a tenant holds at most twenty flows. Datasources,
webhook triggers, custom paths, the GraphQL, gRPC and realtime protocols and
the outbound nodes are refused. The editor
marks each of those as not included in your license. The full split is in
[Free and flow-pro](../features/flows.md#free-and-flow-pro), and how rules
combine is in [Who may do what](../features/flows.md#who-may-do-what).
