---
title: MCP server screen
description: Every control on the console's MCP server screen, where an admin turns agent access on, copies the endpoints and disconnects agents.
sidebar:
  order: 19
covers:
  console: ["/admin/settings/mcp"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with one connected agent per tenant. A license with the
> `ai-pro` feature lifts that limit. See [pricing](https://lyeve.com/pricing/).

The **MCP server** screen controls how outside AI agents reach this tenant over the Model Context
Protocol. Here you turn the server on, choose who may connect an agent and copy the addresses an
agent calls. You also see each agent that connected, and you can disconnect it.

Open it from **Settings** > **MCP server** in the sidebar. The **Settings** page also lists it
under **APIs and delivery**. An admin and a super admin see it. Other roles do not.

Each setting applies to the tenant you are working in. To learn what an agent can do and to walk
each task, see [Connect AI agents through MCP](../features/connect-ai-agents.md).

## MCP server

**Settings** > **MCP server**. An admin or a super admin.

![The MCP server screen with the MCP server switch off, Keep disconnected agents out on, admin ticked under Roles that can connect an agent, the Content API and Admin API addresses under Endpoints, and No connected agents yet under Connected agents.](images/console-mcp-server-off.png)

The screen has three sections, from top to bottom:

- **This tenant** holds the two switches and the role list.
- **Endpoints** shows the two addresses an agent can call.
- **Connected agents** lists every agent that has called the server in this tenant.

### This tenant

The server is off until you turn it on. While it is off, every agent call is refused.

The **MCP server** switch and **Keep disconnected agents out** each save as soon as you flip them.
The role list saves only when you choose **Save**, and the page then says **Roles saved.**

The roles apply to a person who connects a new agent with their own sign-in. A super admin and an
API key can always connect one. Agents already connected keep working when you change the list.
With `ai-pro`, the list does not apply.

### Endpoints

**Content API** shows the address that ends in `/api/v1/mcp`. An agent connected there works with
content only. **Admin API** shows the address that ends in `/api/admin/mcp`. An agent connected
there can use admin operations too, so give it only to an agent that needs them.

The console builds both addresses from the address you opened it on. They work when a proxy sends
`/api/v1/` and `/api/admin/` on that address to the engine, as the console's own requests do. An
agent that reaches the engine another way needs the engine's own addresses. See
[Behind a proxy](../features/connect-ai-agents.md#behind-a-proxy).

### Connected agents

An agent appears in the list after its first call to either endpoint. Until then, the section says
**No connected agents yet**. The table has three columns:

| Column | What it shows |
|---|---|
| **Agent** | **API key** and the first eight characters of the key's id, with the full id below. An agent that signed in as a person shows that person's email address. |
| **First used** | When the agent first called the server, in UTC |
| **Last used** | When the agent last called the server, in UTC |

**Disconnect** on a row opens a dialog that names the agent, such as **Disconnect API key cc667042?**
Choose **Disconnect** in the dialog to confirm, and the page says **Agent disconnected.** The key or
account still works outside the MCP server. To stop it everywhere, revoke the key, as
[Manage keys](../features/api-keys.md#manage-keys) shows.

What happens next depends on **Keep disconnected agents out**:

- While it is on, the row stays with a **Disconnected** badge and the time. The agent's calls are
  refused until you choose **Allow**.
- While it is off, the row goes away. The agent's next call connects it again if there is room.

![Connected agents listing one agent named API key followed by eight characters, with its full id, a Disconnected badge and its time, the first and last use, and an Allow button.](images/console-mcp-server-kept-out.png)

**Allow** clears the badge and takes the row off the list. The page says
**Agent allowed. It connects again on its next call if there is room.** The agent appears again
after its next call.

### One connected agent without `ai-pro`

Without `ai-pro`, a tenant holds one connected agent, counted across both endpoints. A disconnected
agent holds no place. While the place is free, the section reads
**You can connect 1 agent. A license that allows more lifts the limit.**

Once an agent holds the place, the section shows **No more connected agents** with
**You're using 1 of 1 connected agents.** The agent keeps working, and a new agent is refused
until you disconnect it. An agent whose key or account stops working gives up the place when the
next new agent arrives. An allowed agent that calls while the place is taken is refused too.

![The MCP server screen on an install with no license: Connected agents shows the notice No more connected agents with a View the add-on button and a View the license link, above one connected agent with a Disconnect button.](images/console-mcp-server-free-limit.png)

With `ai-pro`, the section shows neither line and has no limit. For the answer a refused agent
gets, see [One connected agent without ai-pro](../features/connect-ai-agents.md#one-connected-agent-without-ai-pro).

## Controls

| Control | What it does | Who can use it |
|---|---|---|
| **MCP server** | Lets agents connect to this tenant, or refuses every agent call. Saves at once. Off by default. | Admin, super admin |
| **Keep disconnected agents out** | Keeps a disconnected agent out until you allow it. Saves at once. On by default. | Admin, super admin |
| **Roles that can connect an agent** | **viewer**, **editor**, **admin** and any other role already saved in the list. A person needs a ticked role to connect a new agent with their own sign-in. **admin** is ticked by default. | Admin, super admin, without `ai-pro` |
| **Save** | Saves the ticked roles. With none ticked, only a super admin and an API key can connect a new agent. | Admin, super admin |
| **Content API** copy button | Copies the Content API address | Admin, super admin |
| **Admin API** copy button | Copies the Admin API address | Admin, super admin |
| **Disconnect** | Asks to confirm, then takes the agent off the MCP server | Admin, super admin |
| **Allow** | Lets a kept-out agent connect again on its next call | Admin, super admin |
| **View the add-on** | Opens the pricing page for `ai-pro` in a new tab. Shown only at the limit. | Without `ai-pro` |
| **View the license** | Opens **Settings** > **License**. Shown only at the limit. | Without `ai-pro` |

To do a task here, see [Connect AI agents through MCP](../features/connect-ai-agents.md):

- [Turn the server on](../features/connect-ai-agents.md#1-turn-the-server-on)
- [Choose who may connect an agent](../features/connect-ai-agents.md#3-choose-who-may-connect-an-agent)
- [Disconnect an agent and allow it again](../features/connect-ai-agents.md#disconnect-an-agent-and-allow-it-again)

## Messages

| Message | What it means |
|---|---|
| **Only an admin or a super admin can change this.** | The engine refused the change for your role |
| **This agent is no longer connected.** | Someone else disconnected the agent first. Reload the page. |
| **This agent is no longer disconnected.** | Someone else allowed the agent first. Reload the page. |
| **The MCP server is not included in this build.** | This engine does not carry the MCP server, so the screen shows only this notice |
