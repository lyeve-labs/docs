---
title: Connect AI agents through MCP
description: "Let an outside AI agent search and call the engine's API over the Model Context Protocol as a key you choose, and disconnect it when you are done."
sidebar:
  order: 3
covers:
  console: ["/admin/settings/mcp"]
  api: ["DELETE /api/admin/mcp/settings/agents/{kind}/{credential}", "GET /api/admin/mcp/settings", "GET /api/admin/mcp/settings/agents", "POST /api/admin/api-keys", "POST /api/admin/mcp", "POST /api/admin/mcp/settings/agents/{kind}/{credential}/allow", "POST /api/v1/mcp", "PUT /api/admin/mcp/settings"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with one connected agent per tenant. A license with the
> `ai-pro` feature lifts that limit and the role list below. See
> [pricing](https://lyeve.com/pricing/).

The MCP server lets an AI agent outside LyEve work with one tenant. The agent can be a coding
assistant or a chat app on your desktop. It talks to LyEve over the Model Context Protocol (MCP),
an open protocol that lets an AI app call tools on a server.

The agent connects with an API key or a signed-in account's token. It can do only what that key or
account can do. It finds operations of the engine's API, reads how to call them, and runs the reads
and drafts among them. Anything that publishes, deletes or sends data out is refused, and a person
does it in the console. The server is off until an administrator turns it on.

:::note[Use something else when]
- You want help on the page you have open in LyEve Console. Use the
  [AI assistant](ai-assistant.md).
- A script calls the API on a schedule. Give it an [API key](api-keys.md) or an
  [admin token](../how-to/admin-tokens.md) and call the routes directly.
:::

## How it works

The server answers on two endpoints, one on each listener:

| Endpoint | Listener | What the agent reaches |
|---|---|---|
| `POST /api/v1/mcp` | The Content API, `:3002` in the examples | The Content API's operations only |
| `POST /api/admin/mcp` | The Admin API, `:3001` in the examples | The Admin API's operations as well as the Content API's |

Each endpoint speaks the Streamable HTTP transport of MCP version `2026-07-28`. It also answers
clients of versions `2025-11-25`, `2025-06-18` and `2025-03-26`, which open with `initialize`.
Each request is one JSON-RPC message and gets one JSON answer. The server keeps no session.
[Requests at protocol 2026-07-28](#requests-at-protocol-2026-07-28) lists what a request of the
newest version carries.

The server offers three tools:

| Tool | What it does |
|---|---|
| `search_api` | Finds up to 8 operations for a few words, such as `list content types`, for a tag, such as `Builder`, or for both. Each result names its tags |
| `describe_api` | Shows one operation's parameters, body, effect and roles, and whether `call_api` runs it for this credential |
| `call_api` | Calls one operation as the credential and returns the engine's answer |

`call_api` runs an operation only when all of these hold:

- Its effect is a read or a draft. An operation that publishes, deletes or sends data out is
  refused. So is one only a super admin may call.
- The credential's roles may call it, and an API key holds the scope it needs.
- It does not name a field marked **Private** or **No AI**.
- It does not start a call to an AI model, which would send data to the model's provider.
- An admin operation arrives through the Admin API's endpoint.

The server also describes the site builder to the agent, and it gives the agent the steps to build
a site. [Build a site with an agent](#build-a-site-with-an-agent) covers both.

A refused call comes back to the agent as a tool result that says why.
[What a refused call looks like](#what-a-refused-call-looks-like) shows one. A request sent from a
web page on another origin is refused with `403`.

A connected agent is one credential: one API key, or one account for any other token. The server
records it on its first call. The list of connected agents shows its first and last use.

## Before you start

- You hold `admin` or `super_admin` in the tenant.
- For the console steps, you are signed in to LyEve Console. **Settings > MCP server** shows to an
  admin and a super admin. **Access > API keys** shows to a super admin only, so an admin creates
  the key with the API.
- For the API steps, you have an admin session token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to get one.

Step 4 calls the MCP endpoint the way the agent does, so it has no console path.

## 1. Turn the server on

<div class="paths">
<div data-path="console">

1. Open **Settings > MCP server**.
2. Switch on **MCP server**. The switch saves at once.

![The MCP server settings page with the MCP server switch off, Keep disconnected agents out on, admin ticked under Roles that can connect an agent, and the Content API and Admin API addresses under Endpoints.](images/features-connect-ai-agents-off.png)

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/mcp/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

The answer is `200` with the saved settings:

```json
{"enabled":true,"agent_roles":["admin"],"keep_disconnected_out":true}
```

A field you leave out keeps its value.

</div>
</div>

While the server is off, both endpoints answer `403` with
`The MCP server is off for this tenant. An administrator turns it on in the console.`

## 2. Create a key for the agent

The agent's key needs:

- The `viewer` or `editor` role. The Admin API refuses a key with the `admin` or `super_admin`
  role. On the Content API, such a key's agent cannot read the API description, so it finds no
  operations. It still connects, so on the free tier it takes the tenant's one place.
- `mcp:create`, to call the endpoint. Without it the endpoint answers `403` with
  `insufficient scope`.
- `openapi.json:read`, so the tools can read the API description.
- The scopes of what the agent should do, such as `schemas:read` and `content:read`.

<div class="paths">
<div data-path="console">

1. Open **Access > API keys** and choose **New key**.
2. Enter `coding-agent` in **Name**.
3. Under **Roles**, untick **viewer** and tick **editor**.
4. Leave **Content** on **Every content type** with **Read** ticked.
5. Open **Content type catalog** and tick **Discover content types**.
6. Open **API reference** and tick **Read**.
7. Open **MCP** and tick **Create**. The summary at the bottom reads
   **4 scopes: content:read, schemas:read, mcp:create, openapi.json:read**.
8. Enter your own sign-in password in **Your password**. With two-factor
   authentication, the field reads **Authentication code** and takes the
   current code from your authenticator app.
9. Choose **Create**. The **API key created** dialog shows the key once. Copy it into `KEY`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "coding-agent", "roles": ["editor"], "scopes": ["mcp:create", "openapi.json:read", "schemas:read", "content:read"], "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If your
account has two-factor authentication, send the current code from your authenticator
app as `mfa_code` instead.

The answer is `201`. These are the fields this guide uses:

```json
{
  "id": "7d784d6c-ec4b-48e9-951e-0bbfe18d4505",
  "name": "coding-agent",
  "roles": ["editor"],
  "scopes": ["content:read", "mcp:create", "openapi.json:read", "schemas:read"],
  "raw_key": "ly_855be..."
}
```

Copy `raw_key` into `KEY`. It is the whole key, and this answer is the only place it shows.
Copy `id` into `KEY_ID` for the disconnect steps. The answer also carries the key's tenant,
limits and creation time.

</div>
</div>

A key without `openapi.json:read` still connects. Every tool then answers
`The API description could not be read with this credential. An API key needs the openapi.json:read scope to read it.`
The access rules for the key's roles apply to every call, as [API keys](api-keys.md) describes.

An agent can also connect with a signed-in account's token in `Authorization: Bearer`. It then
acts as that person. A session token expires, so a key suits an agent that runs for long.

## 3. Choose who may connect an agent

The agent roles are the roles a person needs to connect a new agent with their own sign-in. The
tenant's list holds `admin` by default. Without `ai-pro` the list applies:

- A person who holds one of the roles may connect a new agent.
- A super admin always may.
- An API key always may, because only an administrator creates one. The key above connects as it
  is.

Agents already connected keep working when you change the list. With `ai-pro`, the list does not
apply.

To let editors connect an agent with their own sign-in, add their role:

<div class="paths">
<div data-path="console">

1. On **Settings > MCP server**, under **Roles that can connect an agent**, tick **editor**.
2. Choose **Save**. The page says **Roles saved.**

![The MCP server settings page with the MCP server switch on, editor and admin ticked under Roles that can connect an agent, and the message Roles saved. above the Save button.](images/features-connect-ai-agents-roles.png)

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/mcp/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_roles": ["admin", "editor"]}'
```

The answer is `200`:

```json
{"enabled":true,"agent_roles":["admin","editor"],"keep_disconnected_out":true}
```

The list replaces the stored one and holds at most 16 names.

</div>
</div>

A new agent that signs in as a person who holds none of the roles is refused with `403` and
`This credential's role cannot connect a new agent in this tenant. An administrator decides in the console which roles may connect an agent.`

## 4. Connect the agent

An MCP client asks for a remote server in its own settings. Enter these values there:

| The client asks for | Enter |
|---|---|
| Server address or URL | The Content API's address, such as `http://localhost:3002/api/v1/mcp` |
| Transport | Streamable HTTP, which some clients list as HTTP |
| Header | `X-API-Key` with the key from step 2 as its value |
| Name | A label for the server in your client. The server does not read it |

A client that opens with `initialize` gets the server's answer under the version it asked for. The
server mints no session.

Give the Admin API's address, such as `http://localhost:3001/api/admin/mcp`, only to an agent that
needs admin operations. What it runs there still depends on the key's roles. A key with the `admin`
or `super_admin` role is refused there with `401`.

In the console, **Settings > MCP server** shows both addresses under **Endpoints**, as
**Content API** and **Admin API**, each with a copy button. The text under each says what an agent
connected there can reach.

### Behind a proxy

The console builds both addresses from the address you opened the console on. On
`https://cms.example.com` it shows `https://cms.example.com/api/v1/mcp` and
`https://cms.example.com/api/admin/mcp`. Those addresses work when a proxy in front of the console
sends `/api/v1/` to the Content API and `/api/admin/` to the Admin API on the same address.

When the agent reaches the engine's listeners directly, give it each listener's own address
instead: `http://localhost:3002/api/v1/mcp` and `http://localhost:3001/api/admin/mcp` in the
examples.

### Check the connection

To check the connection before you hand the key over, list the tools:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

The answer is `200`. Its `result.tools` list names `search_api`, `describe_api` and `call_api`,
each with its description and input schema.

Then search the API as the agent will:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "search_api", "arguments": {"query": "list content types"}}}'
```

The answer is `200` with `"isError": false`. The result's `content[0].text` is a JSON string. It
lists 8 operations, and the first one reads:

```json
{
  "effect": "read",
  "method": "GET",
  "operation_id": "listContentTypes",
  "path": "/api/v1/schemas",
  "roles": null,
  "summary": "List content types",
  "tags": ["Content API / Content Types"]
}
```

`effect` tells whether `call_api` may run the operation. `roles` is `null` when any role may call
it.

The agent now shows under **Connected agents** on **Settings > MCP server**. Its row reads
**API key** and the first eight characters of the key's id, such as **API key 7d784d6c**.

![The MCP server settings page with the server on, admin ticked under Roles that can connect an agent, the Content API and Admin API addresses with copy buttons, and Connected agents listing one agent named API key followed by eight characters, with its first and last use and a Disconnect button.](images/connect-ai-agents.png)

## What a refused call looks like

A refused call is still a tool result, so the agent reads it and the HTTP answer is `200`. The
result carries `"isError": true`, and its text is a JSON object whose `message` says why. Ask the
key from step 2 to delete a record:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "call_api", "arguments": {"operation_id": "deleteContent", "path_params": {"schema": "article", "id": "1"}}}}'
```

The engine makes no call. The agent receives:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{"type": "text", "text": "{\"message\":\"This call was not made. Its effect is delete, or only a super admin may call it, and this server runs only reads and drafts. A person makes this change in the console.\"}"}],
    "isError": true
  }
}
```

The other refusals have the same shape, and each `message` starts `This call was not made.` and
names its cause. An admin operation asked through the Content API's endpoint reads:
`This call was not made. It is an operation of the admin API, and this MCP endpoint is served on the content API, which reaches only the content API's operations. Connect to the MCP endpoint the admin API serves to reach it.`

A refusal for the credential's roles adds a `roles` list, and one for marked fields adds a
`fields` list. A call the engine makes and answers with an error also comes back with
`"isError": true`, and its text carries the engine's `status` and `body`.

## One connected agent without `ai-pro`

Without `ai-pro` a tenant holds one connected agent, counted across both endpoints. The agent that
holds the place keeps working. A new credential is refused with `402`:

```json
{"error": "cap_exceeded", "cap": "mcp.agents", "limit": 1, "current": 1, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-ai-pro&utm_campaign=mcp.agents&utm_medium=product&utm_source=admin"}
```

`upgrade_url` opens the pricing page on `ai-pro`, and the `X-Upgrade-URL` header repeats it.

`GET /api/admin/mcp/settings/agents` shows the limit too. Without `ai-pro` it answers `limit` `1`
with the same `upgrade_url`. With `ai-pro` it answers `limit` `0`, which means no limit, and no
`upgrade_url`.

In the console, **Connected agents** reads
**You can connect 1 agent. A license that allows more lifts the limit.** while the place is free.
Once an agent holds it, the section shows **No more connected agents** with an upgrade link and a
**View the license** button.

To make room, [disconnect](#disconnect-an-agent-and-allow-it-again) the agent that holds the place.
Some agents give up their place when the next new agent arrives:

- an agent whose key was revoked, disabled or has expired
- an agent whose account was disabled

The license is read on every request, so a new license lifts the limit with no restart. When
`ai-pro` lapses, every connected agent keeps working, whatever its roles. Only the next new agent
is refused.

## Build a site with an agent

An agent can build a site in the [builder](builder.md) as drafts a person reviews and publishes.
It reads and saves through the builder's agent operations. `search_api` lists them with the tag
`Builder`. They follow the rules in
[Let an agent build a site](../builder/assistant.md#let-an-agent-build-a-site):

- The agent works with an editor's rights.
- Each key has a write limit and a byte limit.
- Nothing the agent runs publishes, deletes or archives.

The builder must be turned on for the tenant. Besides `mcp:create`, the agent's key needs the
scopes that page names.

The server describes the builder to the agent as resources. The agent lists them with
`resources/list` and `resources/templates/list`, and reads one with `resources/read`:

| Resource | What it holds |
|---|---|
| `lyeve://builder/page-format` | How a page's document is written, with the JSON Schema every saved document meets |
| `lyeve://builder/presets` | The sample sites a new site can start from and the blocks they use |
| `lyeve://builder/sites/{site}/blocks` | Every block the site draws, with what each one is for, its versions, variants and props |
| `lyeve://builder/sites/{site}/theme-tokens` | The theme's token values, the tokens the site draws, the default colors and the fonts |
| `lyeve://builder/sites/{site}/pages/{page}` | One page with its draft document |

A resource is read with the agent's own credential. A field marked **Private** or **No AI** is left
out of it, as it is from a tool result.

A resource longer than 32 KiB arrives in parts of at most 32 KiB. Each part names its number, the
count of parts and the address of the next one. The parts joined in order are the resource. A part
read after the resource changed is refused, and the agent starts again from the first part.

The prompt `build-a-site` gives the agent the steps in order:

1. Read the limits, the page format, the presets and the site's blocks.
2. Start a draft site, or work in an existing one.
3. Plan the pages, sections and blocks.
4. Add pages and sections.
5. Change blocks on the page's current revision.
6. Set the theme.
7. Report each block it placed and why.

The prompt takes two arguments:

| Argument | Meaning |
|---|---|
| `brief` | Required. What the site is for and who it serves, up to 4000 characters |
| `site` | The id of a site to work in. Leave it out to start a new draft site |

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 3, "method": "prompts/get", "params": {"name": "build-a-site", "arguments": {"brief": "A site for a bakery with its menu and opening hours"}}}'
```

The answer is `200`. Its `result.messages` holds one user message whose text starts
`Build a site in the LyEve site builder for the brief below.` and quotes your brief.

Without a license with `builder-pro`, an agent can start a site only while the tenant has none. The
second free site stays a person's. The last free page of a site and of the tenant stays a person's
too. So an agent's new page is refused once the site holds 9 pages or the tenant 19.

## Disconnect an agent and allow it again

Disconnecting takes an agent off the MCP server. Its key or account still works everywhere else,
so revoke the key to stop it everywhere.

<div class="paths">
<div data-path="console">

1. Open **Settings > MCP server**. **Connected agents** lists each agent with its first and last
   use. A key shows as **API key** and the first eight characters of its id. An account shows by
   its email address.
2. Choose **Disconnect** on the agent's row. A dialog asks, for example,
   **Disconnect API key 7d784d6c?**
3. Choose **Disconnect** in the dialog. The page says **Agent disconnected.**
4. While **Keep disconnected agents out** is on, the row stays with a **Disconnected** badge and
   the time. To allow the agent again, choose **Allow** on its row. The page says
   **Agent allowed. It connects again on its next call if there is room.**

![The MCP server settings page with the server on, editor and admin ticked under Roles that can connect an agent, and Connected agents listing one agent named API key followed by eight characters, with a Disconnected badge and its time, the first and last use, and an Allow button.](images/features-connect-ai-agents-kept-out.png)

</div>
<div data-path="api">

List the agents to find the one to disconnect:

```bash
curl http://localhost:3001/api/admin/mcp/settings/agents \
  -H "Authorization: Bearer $TOKEN"
```

The answer on an install licensed with `ai-pro`:

```json
{
  "limit": 0,
  "agents": [
    {
      "kind": "api_key",
      "credential_id": "7d784d6c-ec4b-48e9-951e-0bbfe18d4505",
      "person_id": "7d784d6c-ec4b-48e9-951e-0bbfe18d4505",
      "first_used_at": "2026-12-18T04:00:06.090204Z",
      "last_used_at": "2026-12-18T04:09:43.6238Z",
      "disconnected_at": null
    }
  ]
}
```

Without `ai-pro`, `limit` is `1` and the answer also carries `upgrade_url`.

- `kind` is `api_key` for a key, or `session` for a signed-in account.
- `credential_id` is the key's id for a key, and the account's id for an account.
- `person_id` repeats the key's id for a key, and is the account's id for an account.

Disconnect the agent with its `kind` and `credential_id`. For the key from step 2,
`credential_id` is the `id` you copied into `KEY_ID`:

```bash
curl -X DELETE http://localhost:3001/api/admin/mcp/settings/agents/api_key/$KEY_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`. While `keep_disconnected_out` is on, the agent stays in the list with
`disconnected_at` set. To allow it again:

```bash
curl -X POST http://localhost:3001/api/admin/mcp/settings/agents/api_key/$KEY_ID/allow \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`, and the agent leaves the list.

</div>
</div>

While `keep_disconnected_out` is off, a disconnect removes the agent at once.

A disconnected agent does not count toward the limit. While it is kept out, its calls answer
`403` with
`An administrator disconnected this agent. It can connect again once an administrator allows it in the console.`
Once allowed, it connects as a new agent on its next call. The limit applies to it again. For an
agent that signs in as a person, the role check applies again too.

`keep_disconnected_out` is on by default. To turn it off:

<div class="paths">
<div data-path="console">

On **Settings > MCP server**, switch off **Keep disconnected agents out**. The switch saves at
once.

</div>
<div data-path="api">

Send `{"keep_disconnected_out": false}` to `PUT /api/admin/mcp/settings`.

</div>
</div>

## Requests at protocol 2026-07-28

This section is for a person who writes an MCP client. A client of version `2026-07-28` sends no
`initialize`. Each request names its version and the client's capabilities in `params._meta`, and
repeats them in headers:

| Where | Name | Value |
|---|---|---|
| `params._meta` | `io.modelcontextprotocol/protocolVersion` | `2026-07-28` |
| `params._meta` | `io.modelcontextprotocol/clientCapabilities` | An object, `{}` when the client offers none |
| Header | `MCP-Protocol-Version` | `2026-07-28`, the same as in `_meta` |
| Header | `Mcp-Method` | The request's `method`, such as `tools/call` |
| Header | `Mcp-Name` | For `tools/call` and `prompts/get` the `name`, for `resources/read` the `uri` |

`Mcp-Name` may also carry its value in base64 as `=?base64?<value>?=`. A search with every part in
place:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2026-07-28" \
  -H "Mcp-Method: tools/call" \
  -H "Mcp-Name: search_api" \
  -d '{"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "search_api", "arguments": {"query": "list content types"}, "_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28", "io.modelcontextprotocol/clientCapabilities": {}}}}'
```

The answer is `200`. Besides `content` and `isError`, the result carries `"resultType": "complete"`
and `_meta` with `io.modelcontextprotocol/serverInfo`. It names the server `lyeve`, titled `LyEve`,
and its `version` is the engine's release, such as `v0.68.0`.

`server/discover` with the same `_meta` answers `supportedVersions`, `capabilities` and
`instructions`, the text that tells the agent how to use the tools.

A request that breaks a rule is answered `400` with a JSON-RPC error:

| Code | Message | Cause |
|---|---|---|
| `-32020` | `Header mismatch:` and the header that differs, such as `Header mismatch: the Mcp-Method header does not match the method.` | `Mcp-Method`, `Mcp-Name` or `MCP-Protocol-Version` differs from the body, or is missing |
| `-32602` | `_meta names no client capabilities.` | `_meta` names the version but no capabilities |
| `-32602` | `A request of protocol version 2026-07-28 carries it in _meta.` | The header names `2026-07-28` and `_meta` does not |
| `-32022` | `Unsupported protocol version` | The version is not one the server answers. `error.data.supported` lists the ones it does |

## Settings

`GET` and `PUT /api/admin/mcp/settings` answer an admin and a super admin of the tenant, on every
tier.

| Field | What it does | Default |
|---|---|---|
| `enabled` | Whether agents may connect to this tenant | `false` |
| `agent_roles` | The roles a person needs to connect a new agent with their own sign-in, without `ai-pro`. A super admin and an API key always may | `["admin"]` |
| `keep_disconnected_out` | Whether a disconnected agent stays out until it is allowed again | `true` |

A body that names none of them, names another field, or lists more than 16 roles answers `400`.
In the console, **Settings > MCP server** holds each one: the **MCP server** switch,
**Roles that can connect an agent** and **Keep disconnected agents out**.

<details>
<summary>MCP routes</summary>

| Method | Path | Purpose | Who |
|---|---|---|---|
| `POST` | `/api/v1/mcp` | The MCP endpoint on the Content API | Any API key with `mcp:create`, or a signed-in account |
| `POST` | `/api/admin/mcp` | The MCP endpoint on the Admin API | An API key with `mcp:create` and no admin role, or a signed-in account |
| `GET`, `PUT` | `/api/admin/mcp/settings` | The tenant's settings | admin |
| `GET` | `/api/admin/mcp/settings/agents` | The connected agents and the limit | admin |
| `DELETE` | `/api/admin/mcp/settings/agents/{kind}/{credential}` | Disconnect an agent | admin |
| `POST` | `/api/admin/mcp/settings/agents/{kind}/{credential}/allow` | Allow a disconnected agent again | admin |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | A JSON-RPC error | The message is not one JSON-RPC request, or its protocol version is not supported. |
| `400` | A JSON-RPC error with code `-32020`, `-32022` or `-32602` | A request at version `2026-07-28` lacks a header or a `_meta` part, or names an unsupported version. See [Requests at protocol 2026-07-28](#requests-at-protocol-2026-07-28). |
| `400` | `Send at least one of enabled and keep_disconnected_out as true or false, or agent_roles as a list of at most 16 names.` | A settings body names no setting, names another field, or lists more than 16 roles. |
| `401` | `API keys with an admin role are not accepted on the admin API. Use an admin token.` | A key with the `admin` or `super_admin` role called the Admin API's endpoint. |
| `402` | `cap_exceeded` with `mcp.agents` | The tenant already holds its one agent without `ai-pro`. |
| `403` | `The MCP server is off for this tenant. An administrator turns it on in the console.` | `enabled` is `false` in the tenant's settings. |
| `403` | `insufficient scope` | The API key lacks `mcp:create`. |
| `403` | `This credential's role cannot connect a new agent in this tenant. ...` | Without `ai-pro`, the signed-in person holds none of the agent roles. |
| `403` | `An administrator disconnected this agent. ...` | The agent was disconnected and is kept out. |
| `403` | `The MCP server answers no request sent from a web page on another origin.` | The request carried an `Origin` other than the server's. |
| `404` | `No such agent is connected.` or `No such agent is disconnected.` | A disconnect or allow named an agent that is not in that state. |
| `413` | `Request body exceeds the 65536 byte limit.` | One message is over 64 KiB. |

## Related

- [AI](ai.md): what is free and what `ai-pro` adds.
- [API keys](api-keys.md): roles, scopes and revoking a key.
- [MCP server screen](../console/mcp-server.md): every control on **Settings > MCP server**.
- [AI assistant](ai-assistant.md): the assistant inside LyEve Console.
- [Build with the assistant](../builder/assistant.md): the builder's assistant and its agent
  operations.
