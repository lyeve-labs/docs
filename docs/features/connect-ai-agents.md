---
title: Connect AI agents through MCP
description: "Let an outside AI agent search and call the engine's API over the Model Context Protocol as a key you choose, and disconnect it when you are done."
sidebar:
  order: 3
---

> **Included free** on every install, with one connected agent per tenant. A license with the
> `ai-pro` feature lifts that limit and the role list below. See
> [pricing](https://lyeve.com/pricing/).

The MCP server lets an AI agent outside LyEve, such as a coding assistant or a chat app on your
desktop, work with one tenant through the Model Context Protocol. The agent connects with an API
key or a signed-in account's token, and it can do only what that key or account can do. It finds
operations of the engine's API, reads how to call them, and runs the reads and drafts among them.
Anything that publishes, deletes or sends data out is refused, and a person does it in the
console. The server is off until an administrator turns it on.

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

Each endpoint speaks the Streamable HTTP transport of protocol version `2026-07-28`, and answers
clients of `2025-11-25`, `2025-06-18` and `2025-03-26`, which open with `initialize`. Each
request is one JSON-RPC message and gets one JSON answer. The server keeps no session.

It offers three tools:

| Tool | What it does |
|---|---|
| `search_api` | Finds up to 8 operations for a few words, such as `list content types`, for a tag, such as `Builder`, or for both. Each result names its tags |
| `describe_api` | Shows one operation's parameters, body, effect and roles, and whether `call_api` runs it for this credential |
| `call_api` | Calls one operation as the credential and returns the engine's answer |

`call_api` runs an operation only when all of these hold:

- Its effect is a read or a draft. One that publishes, deletes or sends data out is refused, and
  so is one only a super admin may call.
- The credential's roles may call it, and an API key holds the scope it needs.
- It does not name a field marked **Private** or **No AI**.
- It does not start a call to an AI model, which would send data to the model's provider.
- An admin operation arrives through the Admin API's endpoint.

It also offers resources that describe the site builder, and a prompt that gives an agent the
order of steps to build a site, as [Build a site with an agent](#build-a-site-with-an-agent)
describes.

A refused call comes back to the agent as a tool result that says why. A request sent from a web
page on another origin is refused with `403`.

An agent is one credential: one API key, or one account for any other token. It is recorded on
its first call, and the list of connected agents shows its first and last use.

## Before you start

- You hold `admin` or `super_admin` in the tenant.
- For the console steps, you are signed in to LyEve Console. For the API steps, you have an
  admin session token in `TOKEN`. The [quickstart](../getting-started/quickstart.md) shows how
  to get one.

From console v0.29.0, turning the server on, creating the key, choosing the roles and
disconnecting an agent are done on **Settings > MCP server** and **Access > API keys**. The
check in step 4 calls the MCP endpoint as the agent does, so it has no console path.

## 1. Turn the server on

<div class="paths">
<div data-path="console">

Open **Settings > MCP server** and switch on **MCP server**. The switch saves at once.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/mcp/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

```json
{"enabled": true, "agent_roles": ["admin"], "keep_disconnected_out": true}
```

A field you leave out keeps its value.

</div>
</div>

While the server is off, both endpoints answer `403` with
`The MCP server is off for this tenant. An administrator turns it on in the console.`

## 2. Create a key for the agent

The agent's key needs:

- The `viewer` or `editor` role. The Admin API refuses a key with the `admin` or `super_admin`
  role, so its agent cannot read the API description and finds no operations.
- `mcp:create`, to call the endpoint. Without it the endpoint answers `403` with
  `insufficient scope`.
- `openapi.json:read`, so the tools can read the API description.
- The scopes of what the agent should do, such as `schemas:read` and `content:read`.

<div class="paths">
<div data-path="console">

1. Open **Access > API keys** and choose **New key**. Enter `coding-agent` in **Name**. Under
   **Roles**, untick **viewer** and tick **editor**.
2. Leave **Content** on **Every content type** with **Read** ticked. Open **Content type
   catalog** and tick **Discover content types**.
3. Open **API reference** and tick **Read**. Open **MCP** and tick **Create**. The summary reads
   **4 scopes: content:read, schemas:read, mcp:create, openapi.json:read**.
4. Choose **Create**, and copy the key from **API key created** into `KEY`. It is shown once.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "coding-agent", "roles": ["editor"], "scopes": ["mcp:create", "openapi.json:read", "schemas:read", "content:read"]}'
```

The answer is `201`. Copy `raw_key` into `KEY`. It is shown once.

</div>
</div>

A key without `openapi.json:read` connects, and every tool answers
`The API description could not be read with this credential. An API key needs the openapi.json:read scope to read it.`
The access rules for the key's roles apply to every call, as [API keys](api-keys.md) describes.

An agent can also connect with a signed-in account's token in `Authorization: Bearer`, and then
acts as that person. A session token expires, so a key suits an agent that runs for long.

## 3. Choose who may connect an agent

Without `ai-pro`, a person who connects a new agent with their own sign-in needs one of the
tenant's agent roles, `admin` by default. A super admin always may. An API key always may, because
only an administrator creates one, so the key above connects as it is. Agents already connected
keep working when you change the list. With `ai-pro`, the list does not apply.

To let editors connect an agent with their own sign-in, add their role:

<div class="paths">
<div data-path="console">

On **Settings > MCP server**, under **Roles that can connect an agent**, tick **editor** and
choose **Save**. The page says **Roles saved.**

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/mcp/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_roles": ["admin", "editor"]}'
```

The list replaces the stored one and holds at most 16 names.

</div>
</div>

A new agent that signs in as a person who holds none of the roles is refused with `403` and
`This credential's role cannot connect a new agent in this tenant. An administrator decides in the console which roles may connect an agent.`

## 4. Connect the agent

Give the agent the endpoint's address and the key in the `X-API-Key` header. Give the Admin
API's address only to an agent that needs admin operations, and what it runs there still depends
on the credential's roles. In the console, **Settings > MCP server** shows both addresses under
**Endpoints**, each with a copy button.

To check the connection before you hand the key over, list the tools:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

The answer is `200` with `search_api`, `describe_api` and `call_api`. Then search the API as the
agent will:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "search_api", "arguments": {"query": "list content types"}}}'
```

The result's text lists operations such as `listContentTypes` on `GET /api/v1/schemas`, each with
its effect. The agent now shows under **Connected agents** on **Settings > MCP server**, named
**API key** and the first eight characters of the key's id. It shows in
`GET /api/admin/mcp/settings/agents` too, a key with `kind` `api_key` and the key's id.

## One connected agent without `ai-pro`

Without `ai-pro` a tenant holds one connected agent, counted across both endpoints. The agent that
holds the place keeps working, and a new credential is refused with `402`:

```json
{"error": "cap_exceeded", "cap": "mcp.agents", "limit": 1, "current": 1, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-ai-pro&utm_campaign=mcp.agents&utm_medium=product&utm_source=admin"}
```

`upgrade_url`, repeated in the `X-Upgrade-URL` header, opens the pricing page on `ai-pro`.
`GET /api/admin/mcp/settings/agents` answers `limit`: `1` with the same `upgrade_url`, and `0`,
meaning no limit, with `ai-pro`. In the console, **Connected agents** reads
**You can connect 1 agent.** while the place is free, and **No more connected agents** with
links to the capability and the license once it is held.

To make room, [disconnect](#disconnect-an-agent-and-allow-it-again) the agent that holds the
place. An agent whose key was revoked, disabled or has expired, or whose account was disabled,
gives up its place when the next new agent arrives.

The license is read on every request, so a new license lifts the limit with no restart. When
`ai-pro` lapses, every connected agent keeps working, whatever its roles, and only the next new
agent is refused.

## Build a site with an agent

An agent can build a site in the [builder](builder.md) as drafts a person reviews and publishes.
It reads and saves through the builder's agent operations, which `search_api` lists with the tag
`Builder`, under the rules in
[Let an agent build a site](../builder/assistant.md#let-an-agent-build-a-site): an editor's
rights, a write limit and a byte limit for each key, and nothing that publishes, deletes or
archives. The builder must be turned on for the tenant, and the agent's key needs the scopes
that page names besides `mcp:create`.

The server describes the builder to the agent as resources, which the agent lists with
`resources/list` and `resources/templates/list` and reads with `resources/read`:

| Resource | What it holds |
|---|---|
| `lyeve://builder/page-format` | How a page's document is written, with the JSON Schema every saved document meets |
| `lyeve://builder/presets` | The sample sites a new site can start from and the blocks they use |
| `lyeve://builder/sites/{site}/blocks` | Every block the site draws, with what each one is for, its versions, variants and props |
| `lyeve://builder/sites/{site}/theme-tokens` | The theme's token values, the tokens the site draws, the default colors and the fonts |
| `lyeve://builder/sites/{site}/pages/{page}` | One page with its draft document |

A resource is read with the agent's own credential, and a field marked **Private** or **No AI**
is left out of it, as it is from a tool result. A resource longer than 32 KiB arrives in parts of
at most 32 KiB. Each part names its number, the count of parts and the address of the next one,
and the parts joined in order are the resource. A part read after the resource changed is
refused, and the agent starts again from the first part.

The prompt `build-a-site` gives the agent the order of steps: read the limits, the page format,
the presets and the site's blocks, start a draft site or work in one, plan, add pages and
sections, change blocks on the page's current revision, set the theme, and report each block it
placed and why. It takes two arguments:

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

On the free tier an agent can start a site only while the tenant has none, so the second free
site stays a person's. The last free page of a site and of the tenant stays a person's too, so an
agent's new page is refused once the site holds 9 pages or the tenant 19.

## Disconnect an agent and allow it again

Disconnecting takes an agent off the MCP server. Its key or account still works everywhere else,
so revoke the key to stop it everywhere.

<div class="paths">
<div data-path="console">

1. On **Settings > MCP server**, **Connected agents** lists each agent with its first and last
   use. A key is named **API key** and the first eight characters of its id, and an account by
   its email address.
2. Choose **Disconnect** on the agent's row. The dialog asks, for example,
   **Disconnect API key eca96a55?**. Choose **Disconnect**. The page says
   **Agent disconnected.**
3. While **Keep disconnected agents out** is on, the row stays with a **Disconnected** badge and
   the time. To allow the agent again, choose **Allow** on its row. The page says
   **Agent allowed. It connects again on its next call if there is room.**

</div>
<div data-path="api">

List the agents to find the one to disconnect:

```bash
curl http://localhost:3001/api/admin/mcp/settings/agents \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "limit": 1,
  "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-ai-pro&utm_campaign=mcp.agents&utm_medium=product&utm_source=admin",
  "agents": [
    {
      "kind": "api_key",
      "credential_id": "10cef773-7503-404f-bb62-10756293e627",
      "person_id": "01b321c8-77ec-41d0-a749-5b3a430ea53b",
      "first_used_at": "2026-11-11T15:23:10Z",
      "last_used_at": "2026-11-11T15:23:10Z",
      "disconnected_at": null
    }
  ]
}
```

`kind` is `api_key` for a key, named by the key's id, or `session` for an account, named by the
account's id. `person_id` is the account that owns the credential.

Disconnect it with its `kind` and `credential_id`:

```bash
curl -X DELETE http://localhost:3001/api/admin/mcp/settings/agents/api_key/$KEY_ID \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204`. While `keep_disconnected_out` is on, the agent stays in the list with
`disconnected_at` set. Allow it again:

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
Once allowed, it connects as a new agent on its next call, so the limit applies again, and the
role check too for an agent that signs in as a person.

`keep_disconnected_out` is on by default. To turn it off:

<div class="paths">
<div data-path="console">

On **Settings > MCP server**, switch off **Keep disconnected agents out**.

</div>
<div data-path="api">

Send `{"keep_disconnected_out": false}` to `PUT /api/admin/mcp/settings`.

</div>
</div>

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
| `POST` | `/api/admin/mcp` | The MCP endpoint on the Admin API | Any API key with `mcp:create`, or a signed-in account |
| `GET`, `PUT` | `/api/admin/mcp/settings` | The tenant's settings | admin |
| `GET` | `/api/admin/mcp/settings/agents` | The connected agents and the limit | admin |
| `DELETE` | `/api/admin/mcp/settings/agents/{kind}/{credential}` | Disconnect an agent | admin |
| `POST` | `/api/admin/mcp/settings/agents/{kind}/{credential}/allow` | Allow a disconnected agent again | admin |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `400` | A JSON-RPC error | The message is not one JSON-RPC request, or its protocol version is not supported. |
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
- [AI assistant](ai-assistant.md): the assistant inside LyEve Console.
- [Build with the assistant](../builder/assistant.md): the builder's assistant and its agent
  operations.
