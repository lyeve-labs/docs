---
title: "21. AI"
description: "Connect a model provider with your own key, set a prompt, check a model's price, summarize a trip and let an agent read your trips."
sidebar:
  order: 21
covers:
  console:
    - "/admin/ai/settings"
    - "/admin/ai/providers"
    - "/admin/ai/providers/[id]"
    - "/admin/ai/prompts"
    - "/admin/ai/prompts/[use_case]"
    - "/admin/ai/prices"
    - "/admin/ai/transcripts"
    - "/admin/ai/transcripts/[id]"
    - "/admin/settings/mcp"
  api:
    - "GET /api/admin/ai/settings"
    - "PUT /api/admin/ai/settings"
    - "POST /api/admin/ai/providers"
    - "GET /api/admin/ai/providers/{id}/models"
    - "GET /api/admin/ai/providers/{id}/capabilities"
    - "POST /api/admin/ai/prompts/{use_case}"
    - "PUT /api/admin/ai/prices/{kind}/{model}"
    - "POST /api/admin/ai/summarize"
    - "GET /api/admin/ai/transcripts"
    - "GET /api/admin/ai/transcripts/{id}"
    - "POST /api/admin/ai/transcripts/{id}/recap"
    - "PUT /api/admin/mcp/settings"
    - "POST /api/admin/api-keys"
    - "POST /api/v1/mcp"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install, with one AI provider per tenant and transcripts kept for
> 30 days. A license with the `ai-pro` feature lifts both limits, and also the limit of one
> agent connected through the MCP server. See [pricing](https://lyeve.com/pricing/).

In this lesson you connect a model provider with your own key, and decide what a summary of a
trip should sound like. You check what the model costs, summarize a trip and read the record of
the call. Last, you let an outside AI agent read your trips.

Sign in as a super admin. You need a key from OpenAI, or from another provider of your choice.
The API steps need the session token from [lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That
token lasts 15 minutes, so sign in again when a call answers `401`. [Lesson 20](rate-limits.md)
is the one before this.

Nothing is sent to a provider until you add one. A call then goes to the tenant's enabled
providers, highest priority first.

The AI screens sit under **Operations** > **AI** in the sidebar: **Providers**, **Prompts**,
**Prices**, **Transcripts** and **AI settings**. Each screen also shows the five as tabs. An
admin opens them too, but only a super admin adds a provider or changes a price.

## Check that AI is on for this tenant

<div class="paths">
<div data-path="console">

1. Open **Operations** > **AI** > **AI settings**.
2. Under **This tenant**, check that **AI for this tenant** is on. **Store transcripts** keeps
   the text of each call. **Assistant** lets everyone who signs in ask the assistant.

Each switch saves as soon as you change it. Below them the page says who changed them last, or
**Never changed. AI is on by default.**

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/ai/settings \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `enabled`, `transcripts_enabled` and `assistant_enabled`, all `true` on a new
install, and the `transcript_retention` window. To turn a switch, send only the field you
change:

```bash
curl -X PUT http://localhost:3001/api/admin/ai/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"transcripts_enabled": true}'
```

The answer is `200` with every switch.

</div>
</div>

**Retention** says how long transcripts are kept. It applies to the whole engine, and a cleanup
deletes older transcripts every hour. With `ai-pro`, a super admin enters a window such as
`720h` in **Retention** and chooses **Save**. The minimum is `1h` and the default is `720h`, 30
days. Without `ai-pro` the field is locked at 30 days.

![AI settings with the three switches on for this tenant, the note on what never leaves the engine, and the start of Retention.](./images/ai-settings-licensed.png)

With **AI for this tenant** off, every AI route except the settings answers `404` with
`AI is switched off for this tenant`. Every other AI tab shows **AI is switched off for this
tenant**, with the same switch and a **Turn AI on** button.

## Add a provider

A super admin adds providers. The key is encrypted and never shown again.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **AI** > **Providers** and choose **New provider**.
2. Enter `openai` in **Name** and keep **OpenAI** under **Kind**.
3. Paste your key in **API key** and enter `gpt-4o-mini` in **Default model**.
4. Leave **Priority** at `100` and **Enabled** on, then choose **Create**.

The provider's own page opens. It shows the kind, **Base URL** as the vendor's, and **Key** as
stored.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ai/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "openai", "kind": "openai", "api_key": "sk-your-key", "default_model": "gpt-4o-mini", "enabled": true, "priority": 100}'
```

The answer is `201` with the provider, `"has_key": true` and no key. Copy its `id` into
`PROVIDER_ID`. Through the API, `enabled` is `false` and `priority` is `0` unless you send them.

</div>
</div>

![Opening New provider, keeping OpenAI, pasting a key, entering the default model and creating the provider.](./media/ai-new-provider.mp4)

The form shows the fields each kind needs:

| Field | What it does |
|---|---|
| **Kind** | OpenAI, Anthropic, or a server that speaks one of their APIs |
| **Preset** | For an OpenAI-compatible server, such as Ollama or OpenRouter, fills **Base URL**, **Key header** and **Query string** |
| **Base URL**, **Key header**, **Query string** | Where a compatible server listens, and how it takes the key |
| **Default model** | Used when a request does not name a model |
| **Priority** | From -1000 to 1000. When a request does not name a provider, higher priority is tried first |
| **Modalities** | What this provider may be used for: **text**, **embed** or **image** |
| **Rate limit** | Requests per minute. `0` means no limit |
| **Monthly budget** | Dollars per billing period. `0` means no limit. Requests over it are refused with a `402` |
| **Enabled** | Whether calls may go to this provider. Off keeps its settings |
| **Allow a private address** | Lets the base URL reach a private or loopback address, for a server on your network |

On an install with the web application firewall, a base URL written as a private IP address is
refused with `403` and `request blocked by WAF`. A host name, such as `http://ollama:11434/v1`,
passes. [Connect a provider](../features/ai.md#connect-a-provider) lists what each kind can do.

The **Providers** list shows each provider's kind, priority, modalities, key and status. Above
it, **Providers**, **Calls**, **Average latency** and **Cost** total the calls for the period
you pick. Without `ai-pro`, **New provider** is off once the tenant holds one provider, and a
notice offers **View the license**.

## See what the provider offers

<div class="paths">
<div data-path="console">

1. On **Providers**, choose **Manage** on the `openai` row. An admin sees **View** instead.
2. Under **Models**, choose **List models**. The list is read from the provider and not saved.
3. Under **Capabilities**, enter `gpt-4o-mini` in **Model** and choose **Check**. It reads
   **text**, **no embed**, **no image**, **vision** and `128000 tokens`.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/ai/providers/$PROVIDER_ID/models \
  -H "Authorization: Bearer $TOKEN"

curl "http://localhost:3001/api/admin/ai/providers/$PROVIDER_ID/capabilities?model=gpt-4o-mini" \
  -H "Authorization: Bearer $TOKEN"
```

The first answer is `{"models": [...]}`, as the provider lists them. The second answers
`"text": true`, `"embed": false`, `"image": false`, `"vision": true` and `"max_tokens": 128000`.

</div>
</div>

**Check** needs no key, because it reads the model's name and the provider's modalities. The
**Configuration** card on the same page edits the provider with **Save**. **Delete** asks to
confirm, then removes it.

![The provider's Models card listing the models it offers, and Capabilities for gpt-4o-mini: text, no embed, no image, vision, 128000 tokens.](./images/ai-provider.png)

## Set the prompt for summaries

Each kind of call runs under the prompt of its use case. The shipped text is version 0. Each
save is a new version, which every request uses from then on.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **AI** > **Prompts** and choose **Manage** on the **Summarize** row.
2. Replace the text in **System prompt** with
   `Summarize a trip for a travel newsletter in two sentences. Name the places.`
3. Choose **Save as version 1**. The page says **Saved as version 1.** and the badge reads
   **Using version 1**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ai/prompts/summarize \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "Summarize a trip for a travel newsletter in two sentences. Name the places."}'
```

The answer is `201` with the new `version`, which is now in use.

</div>
</div>

**Save as version** stays off until you change the text. **Versions** lists every saved text,
and **Show** opens one. **Make version 1 current**, the button on an older row, saves that text
again as a new version. On the shipped row it reads **Make the shipped default current**. No
version is ever deleted. **Guardrail, always appended** shows the text added to every prompt,
which you cannot remove.

![Opening the summarize prompt, editing the system prompt, saving it as version 1 and seeing it in the versions list.](./media/ai-prompt-version.mp4)

![The Summarize prompt with the trip text in System prompt, using version 1, and Versions listing v1 and the shipped v0.](./images/ai-prompt.png)

## Check the price of the model

The engine estimates the cost of each call from a price table. The table ships with prices for
common models, and with a `*` row for each kind, used for a model with no row of its own. A
model with neither is estimated at zero. Prices apply to the whole engine, and only a super
admin changes them.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **AI** > **Prices**. The **OpenAI** row for `gpt-4o-mini` reads
   `$0.00015` in **Input per 1K** and `$0.0006` in **Output per 1K**.
2. If your vendor charges a different price, choose **Edit price for gpt-4o-mini**, the pencil
   on the row. The drawer **Edit gpt-4o-mini** keeps the kind and model fixed.
3. Enter the prices in **Input per 1K** and **Output per 1K**, in dollars per thousand tokens.
   Choose **Save**. The row says **Saved.** and shows the time in **Updated**.

For a model with no row, choose **New price**, pick the **Kind** and enter the **Model**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/ai/prices/openai/gpt-4o-mini \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input_per_1k": 0.00015, "output_per_1k": 0.0006, "image_per_call": 0}'
```

The answer is `200` with the row and its new `updated_at`. The same call creates a row for a
model that has none.

</div>
</div>

![The Prices table with the OpenAI gpt-4o-mini row in view.](./images/ai-prices.png)

## Summarize a trip

The summarize route has no control in the console, so this step is an API call. Send the
description of the Portugal by train trip as `content`:

```bash
curl -X POST http://localhost:3001/api/admin/ai/summarize \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content": "Portugal by train. Lisbon to Porto in a week, by rail, with three days in Lisbon, a night in Coimbra and two days in Porto.", "style": "concise"}'
```

The answer is `200` with the `summary`, the `model` and the token counts. Its `cost_estimate`
comes from the price table. For example, 146 tokens in and 34 out on `gpt-4o-mini` are
estimated at `0.000042`. The answer also holds a `transcript_id`. The text of the summary and
the token counts depend on the provider and the model.

## Read and recap the transcript

<div class="paths">
<div data-path="console">

1. Open **Operations** > **AI** > **Transcripts**. The newest call is first, and its **Use
   case** reads **Summarize** with the prompt version. **Subject id**, **Kind** and **Subject
   kind** narrow the list, and **Filter** applies them.
2. Choose **Open** on the newest row. The page totals **Messages**, **Tokens in**, **Tokens
   out** and **Cost**, estimated from the price table. It names the model, the prompt version
   and the caller. Each answer from the model shows its tokens, time and cost.
3. Choose **Recap**. The same provider writes a short recap, which shows under the messages.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/ai/transcripts?kind=route&limit=1" \
  -H "Authorization: Bearer $TOKEN"
```

Each row names its `prompt_use_case`, `prompt_version` and `message_count`, and its `recap` once
one is written. Copy the `id` into `TRANSCRIPT_ID`, then read it and ask for the recap:

```bash
curl http://localhost:3001/api/admin/ai/transcripts/$TRANSCRIPT_ID \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/ai/transcripts/$TRANSCRIPT_ID/recap \
  -H "Authorization: Bearer $TOKEN"
```

The recap answers `200` with the `recap`, its token counts and its `cost_estimate`.

</div>
</div>

The recap's request and answer join the transcript as two more messages, so it reads 4
messages and its totals include the recap. The button then reads **Recap again**. **JSON** and
**Markdown** download the transcript.

![Opening the newest transcript, reading its messages and totals, and choosing Recap.](./media/ai-transcript-recap.mp4)

![The transcript of the trip summary, with 4 messages, the tokens in and out, the estimated cost, the summarize prompt version and the first message.](./images/ai-transcript.png)

With **Store transcripts** off, the list says
**Transcript storage is off for this tenant. New requests are not recorded.** It links to the
settings. Calls then return no `transcript_id`, but they still count in the **Calls** and
**Cost** totals on **Providers**.

## Let an agent read your trips

> **Included free** on every install, with one connected agent per tenant.

The MCP server lets an AI agent outside LyEve, such as a coding assistant, work with your
tenant. The agent connects with an API key and can do only what the key can do. The server is
off until an admin turns it on.

### Turn the server on

<div class="paths">
<div data-path="console">

1. Open **Settings** > **MCP server**.
2. Switch on **MCP server**. The switch saves at once.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/mcp/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

The answer is `200`:
`{"enabled":true,"agent_roles":["admin"],"keep_disconnected_out":true}`.

</div>
</div>

**Keep disconnected agents out** is on by default. **Roles that can connect an agent** names
who may connect a new agent with their own sign-in. An API key always may.

### Give the agent a key

The key keeps the `viewer` role, which reads `trip` and `trip_stop` by the rules from
[lesson 10](api-access.md).

<div class="paths">
<div data-path="console">

1. Open **Access** > **API keys** and choose **New key**. Enter `trip-agent` in **Name** and
   keep **viewer** ticked under **Roles**.
2. Leave **Content** on **Every content type** with **Read** ticked.
3. Open **Content type catalog** and tick **Discover content types**.
4. Open **API reference** and tick **Read**.
5. Open **MCP** and tick **Create**. The summary reads
   **4 scopes: content:read, schemas:read, mcp:create, openapi.json:read**.
6. Enter your own sign-in password in **Your password**, which confirms it is you. With
   two-factor authentication on your account, the field reads **Authentication code** and takes
   the current code from your authenticator app.
7. Choose **Create**. **API key created** shows the key once. Copy it into `KEY`.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trip-agent", "roles": ["viewer"], "scopes": ["content:read", "schemas:read", "mcp:create", "openapi.json:read"], "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. With two-factor
authentication, send the current code from your authenticator app as `mfa_code` instead.

The answer is `201`. Copy `raw_key` into `KEY`. This answer is the only place it shows.

</div>
</div>

### Connect the agent

On **Settings** > **MCP server**, **Endpoints** shows two addresses, each with a copy button.
**Content API** reaches content only. **Admin API** also reaches admin operations, so give it
only to an agent that needs them. Give the agent the Content API address and the key in the
`X-API-Key` header.

To check the connection the way the agent makes it, ask the server for its tools:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

The answer is `200` and names three tools: `search_api`, `describe_api` and `call_api`. Then
list the trips as the agent would:

```bash
curl -X POST http://localhost:3002/api/v1/mcp \
  -H "X-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "call_api", "arguments": {"operation_id": "listContent", "path_params": {"schema": "trip"}}}}'
```

The result's text holds the engine's answer, with Danube by bike and Portugal by train.
`search_api` finds an operation id like `listContent` from a few words, such as
`list content entries`.

**Connected agents** now lists the agent as **API key** and the first eight characters of the
key's id, with its first and last use.

![MCP server on, with Keep disconnected agents out, the roles, the two endpoint addresses and the agent that connected with the trip-agent key, listed as API key and its id, under Connected agents.](./images/ai-mcp-server.png)

### Disconnect the agent

1. On the agent's row, choose **Disconnect**, then **Disconnect** in the dialog that asks to
   confirm.
2. The row reads **Disconnected** and offers **Allow**.

The agent's next call answers `403` with
`An administrator disconnected this agent. It can connect again once an administrator allows it in the console.`
**Allow** lets it back in on its next call. Switch **MCP server** off when no agent needs it.
[Connect AI agents through MCP](../features/connect-ai-agents.md) covers the Admin API endpoint,
signing in as a person and the free limit.

## Next

[22. Tenants and costs](tenants-and-costs.md) gives a partner agency a tenant of its own. For
depth, read [AI](../features/ai.md), [AI assistant](../features/ai-assistant.md) and
[Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md).
