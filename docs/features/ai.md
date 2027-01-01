---
title: AI
description: "Connect your own AI providers and keys, and set the prompts each call runs under. Use AI for writing, translation, alt text, flows and a support desk."
sidebar:
  order: 2
covers:
  console: ["/admin/ai/prices", "/admin/ai/providers"]
  api:
    - "DELETE /api/admin/ai/prices/{kind}/{model}"
    - "DELETE /api/admin/ai/providers/{id}"
    - "DELETE /api/admin/support/knowledge/{id}"
    - "GET /api/admin/ai/cost-log"
    - "GET /api/admin/ai/dashboard"
    - "GET /api/admin/ai/prices"
    - "GET /api/admin/ai/prompts"
    - "GET /api/admin/ai/prompts/{use_case}"
    - "GET /api/admin/ai/providers"
    - "GET /api/admin/ai/providers/{id}"
    - "GET /api/admin/ai/providers/{id}/capabilities"
    - "GET /api/admin/ai/providers/{id}/models"
    - "GET /api/admin/ai/settings"
    - "GET /api/admin/ai/transcribe"
    - "GET /api/admin/ai/transcripts"
    - "GET /api/admin/ai/transcripts/{id}"
    - "GET /api/admin/ai/transcripts/{id}/export"
    - "GET /api/admin/content/ai-usage"
    - "GET /api/admin/media"
    - "GET /api/admin/support/analytics"
    - "GET /api/admin/support/conversations"
    - "GET /api/admin/support/conversations/{id}"
    - "GET /api/admin/support/knowledge"
    - "GET /api/admin/support/knowledge/{id}"
    - "PATCH /api/admin/media/{id}"
    - "POST /api/admin/ai/assistant"
    - "POST /api/admin/ai/generate"
    - "POST /api/admin/ai/media/{id}/describe"
    - "POST /api/admin/ai/prompts/{use_case}"
    - "POST /api/admin/ai/providers"
    - "POST /api/admin/ai/suggestions"
    - "POST /api/admin/ai/transcribe"
    - "POST /api/admin/ai/summarize"
    - "POST /api/admin/ai/transcripts/{id}/recap"
    - "POST /api/admin/ai/translate"
    - "POST /api/admin/content/ai-assist"
    - "POST /api/admin/flows"
    - "POST /api/admin/flows/{id}/test"
    - "POST /api/admin/support/chat"
    - "POST /api/admin/support/conversations/{id}/escalate"
    - "POST /api/admin/support/conversations/{id}/resolve"
    - "POST /api/admin/support/feedback"
    - "POST /api/admin/support/knowledge"
    - "POST /api/admin/support/knowledge/reindex"
    - "PUT /api/admin/ai/prices/{kind}/{model}"
    - "PUT /api/admin/ai/providers/{id}"
    - "PUT /api/admin/ai/settings"
    - "PUT /api/admin/config"
    - "PUT /api/admin/support/knowledge/{id}"
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install.
> A free tenant connects one AI provider and keeps transcripts for 30 days. A license with the
> `ai-pro` feature lifts both limits, and also the limit of one agent connected through the
> [MCP server](connect-ai-agents.md). See [pricing](https://lyeve.com/pricing/).
> The [support desk](#support-desk) needs the `support` capability, and it is beta.

AI connects LyEve to the model providers you choose, with your own keys. Your
code drafts, rewrites and translates entries through the API. The media
library suggests alt text for an image. Flows classify, extract and generate.
Each tenant (one separate workspace on your instance, with its own content and
settings) can switch AI off. It can also edit the instructions every call runs
under, and read a transcript of what was asked and answered. Nothing goes
anywhere except to the provider endpoint you configure.

:::caution[Beta]
AI is in beta. Providers, prompts, transcripts, text, embeddings, images and the
flow nodes work. Describing an image and translating a field return the text
and save nothing. In the media library, a suggested alt text is kept only when
you save the image's details. A translation has to be copied into the entry
yourself. The [support desk](#support-desk) has limits of its own, listed in
its section.
:::

:::tip[Best for]
- **Drafting and rewriting from your own code.** The content assistant route
  writes a first draft, changes the tone, shortens or translates an entry. On
  console 0.35.0 it is API only.
- **Translating a field.** Send one field and a target locale, keep product
  names with a glossary, and get text marked as machine translation.
- **Alt text for the media library.** **Suggest alt text** describes an image
  in one sentence for screen readers.
- **Sorting and extracting in a flow.** Route support tickets by topic, flag
  spam comments, or pull a name and an email out of a message.
- **Building flows from plain words.** Describe a flow and get a validated
  draft on the canvas. See
  [Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md).
- **Asking about the page you have open.** The assistant in the console's
  header answers questions and prepares changes for you to review. See
  [AI assistant](ai-assistant.md).
:::

:::note[Use something else when]
- You manage translations written by people, with review and outdated
  tracking. Use [localization](localization.md).
:::

## How it works

| Part | What it is | Who sets it |
|---|---|---|
| **Provider** | An endpoint and its key: OpenAI, Anthropic, or any server that speaks one of their APIs, such as Ollama or OpenRouter | A super admin |
| **Tenant switch** | Turns AI, storing transcripts and the assistant on or off for one tenant | A tenant admin |
| **Prompt** | The instructions a kind of call runs under, kept as numbered versions | A tenant admin |
| **Transcript** | The record of one conversation: what was asked, what came back, the model, tokens and estimated cost | Written by every call |
| **Price table** | What a model costs per 1,000 tokens or per image, so each call carries a cost estimate | A super admin |

A call goes to the tenant's enabled providers in priority order, highest
`priority` first. The first one that can do the job answers. An operation that
no provider can do answers `409`, so a call never goes somewhere unexpected.

## What is free and what `ai-pro` adds

| | Free | With `ai-pro` |
|---|---|---|
| Providers per tenant | One | Any number |
| How long transcripts are kept | 30 days, whatever `AI_TRANSCRIPT_RETENTION` says | As long as `AI_TRANSCRIPT_RETENTION` says |
| Agents connected through the [MCP server](connect-ai-agents.md) | One per tenant | Any number |

Everything else on this page works the same without a license: prompts,
transcripts, prices and budgets, the API routes, the flow nodes, alt text and
the [assistant](ai-assistant.md). A license that carries `ai` counts as
`ai-pro`.

A disabled provider still counts toward the limit, so delete it to make room
for another. Without `ai-pro`, a second provider answers `402` and creates
nothing:

```json
{"error": "cap_exceeded", "cap": "ai.providers", "limit": 1, "current": 1, "upgrade_url": "https://app.lyeve.com/pricing?skus=plugin-ai-pro&utm_campaign=ai.providers&utm_medium=product&utm_source=admin"}
```

`upgrade_url` opens the pricing page on `ai-pro`, and the `X-Upgrade-URL`
header repeats it. `GET /api/admin/ai/providers` answers `provider_limit`
beside the list. It is `1` without `ai-pro`, with the same `upgrade_url`. With
`ai-pro` it is `0`, which means no limit.

The license is read on every request. A new license lifts the limit on the
next create, with no restart. When `ai-pro` lapses, the tenant keeps every
provider it has, and only the next create is refused. The transcript window
goes back to 30 days, and the next hourly cleanup removes older transcripts.

## In the console

In the sidebar, open **Operations > AI**. The section has five tabs:
**Providers**, **Prompts**, **Transcripts**, **Prices** and **Settings**.

**Providers** opens first. At the top it counts the enabled providers, the
calls, their average latency and their cost, as
[Track and cap spend](#track-and-cap-spend) explains. The table below lists each
provider with its kind, priority and modalities (what it may serve: `text`,
`embed` for embeddings, or `image`). **Key** says whether a key is stored, and
**Status** says whether the provider is enabled. A disabled provider keeps its
settings and takes no calls. **New provider** adds one, and **Manage** on a row
opens it. An admin who is not a super admin sees **View** in place of
**Manage**, and no **New provider**.

![The AI providers page with the stat row reading Last 30 days, with the 7 days, 30 days and 90 days switch on 30 days, and Providers 1/1 enabled, Calls 1, Average latency 5 ms and a cost. The table lists one provider, ollama-lab at http://ollama:11434/v1, with its key Stored and its status Enabled. New provider sits at the top right.](../console/images/console-ai-providers.png)

## Try it

You need three things:

- An API key from your provider. These steps use OpenAI.
- For the console steps, a sign-in as a super admin, the role that manages the
  whole instance. The account created at setup is one.
- For the API steps, a super admin token in `TOKEN`. The
  [quickstart](../getting-started/quickstart.md) shows how to get one.

**1. Check that AI is on for your tenant.**

<div class="paths">
<div data-path="console">

1. In the sidebar, open **Operations > AI**.
2. Choose the **Settings** tab.
3. Check that **AI for this tenant** is on. It is on until someone turns it
   off.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/ai/settings \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"tenant_id":"default","enabled":true,"transcripts_enabled":true,"assistant_enabled":true,"transcribe_provider_id":"","updated_at":"0001-01-01T00:00:00Z","transcript_retention":{"value":"720h","source":"config","editable":true}}
```

`enabled` is the tenant switch. An `updated_at` of `0001-01-01T00:00:00Z`
means nobody has changed the settings yet. `transcript_retention` is how long
transcripts are kept. Without `ai-pro` it reads `"source": "free_tier"` and
`"editable": false`.

</div>
</div>

**2. Add a provider.**

<div class="paths">
<div data-path="console">

1. Choose the **Providers** tab, then **New provider**.
2. In **Name**, enter `openai`.
3. Under **Kind**, choose **OpenAI**.
4. In **API key**, paste the key from your OpenAI account.
5. In **Default model**, enter `gpt-4o-mini`.
6. In **Priority**, enter `10`. The form starts at `100`.
7. Leave **Enabled** on, and choose **Create**.

The provider appears in the table with **Stored** under **Key** and
**Enabled** under **Status**. The key is encrypted and never shown again.

![The New provider drawer with openai in Name, OpenAI chosen under Kind, a key in API key, gpt-4o-mini in Default model, 10 in Priority and Enabled on.](images/ai-new-provider.png)

</div>
<div data-path="api">

`enabled` is `false` unless you send it:

```bash
curl -X POST http://localhost:3001/api/admin/ai/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "openai", "kind": "openai", "api_key": "sk-your-key", "default_model": "gpt-4o-mini", "enabled": true, "priority": 10}'
```

The answer is `201` with the provider. These are the fields this step is
about:

```json
{"id":"41a69dbc-b858-4641-a7e0-918c54fc6ff1","name":"openai","kind":"openai","has_key":true,"needs_key":false,"priority":10,"modalities":["text","embed","image"]}
```

The key is never returned. `"has_key": true` says one is stored. The answer
also carries every other field from [Connect a provider](#connect-a-provider)
and the times the provider was created and updated.

</div>
</div>

**3. Summarize a text.** The summarize route has no control in the console, so
this step is an API call:

```bash
curl -X POST http://localhost:3001/api/admin/ai/summarize \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content": "LyEve now ships eighteen starter flows, from a sitemap to a nightly sheet export.", "style": "concise"}'
```

```json
{
  "model": "example-model",
  "tokens_used": 153,
  "tokens_in": 143,
  "tokens_out": 10,
  "cost_estimate": "0",
  "transcript_id": "304f1899-ed83-44da-ab6f-bb1f11d22107",
  "summary": "LyEve adds eighteen ready-made flows."
}
```

- `summary` is the text the model wrote.
- `tokens_in` and `tokens_out` are what the provider counted, and
  `tokens_used` is their sum.
- `cost_estimate` is in US dollars, from the [price table](#track-and-cap-spend).
- `transcript_id` names the transcript of this call.

This sample came from a local model named `example-model`. Your text, model
and counts depend on the provider and model you connect.

A key the provider refuses answers `503` with `ai summarization failed`.

**4. Read the transcript of that call.**

<div class="paths">
<div data-path="console">

1. Choose the **Transcripts** tab. The newest transcript is first.
2. Choose **Open** on its row. The page shows each message with its role,
   number and time. An assistant message also shows its tokens in and out,
   its latency and its estimated cost.
3. To download the transcript, choose **JSON** or **Markdown**. To ask the
   provider for a short summary of it, choose **Recap**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/ai/transcripts?kind=route&limit=1" \
  -H "Authorization: Bearer $TOKEN"
```

The newest transcript is first. These are the fields this step is about:

```json
{"data":[{"id":"304f1899-ed83-44da-ab6f-bb1f11d22107","kind":"route","caller":"/api/admin/ai/summarize","model":"example-model","prompt_use_case":"summarize","prompt_version":0,"message_count":2,"created_at":"2026-12-17T15:53:01.371988Z"}],"limit":1,"offset":0,"total_count":2}
```

Each entry also names its provider and the user who started it.
`GET /api/admin/ai/transcripts/{id}` adds `messages`, each with its `role`,
`content`, tokens, latency and cost.

</div>
</div>

## Connect a provider

A super admin adds providers with **New provider** on the **Providers** tab, or
with `POST /api/admin/ai/providers`. Keys are encrypted with `ENCRYPTION_KEY`,
with one derived key per tenant. Without `ai-pro` a tenant holds one provider,
as [what is free](#what-is-free-and-what-ai-pro-adds) says.

| Field | In the console | Meaning |
|---|---|---|
| `name` | **Name** | Required |
| `kind` | **Kind** | Required. One of the four kinds below |
| `api_key` | **API key** | Required for `openai` and `anthropic`. Optional for a compatible server |
| `base_url` | **Base URL** | Required for a compatible kind, unless a `preset` fills it |
| `default_model` | **Default model** | The model used when a call names none |
| `enabled` | **Enabled** | `false` unless you send `true`. The console form starts with it on |
| `priority` | **Priority** | `-1000` to `1000`, and `0` when left out. The form starts at `100`. The highest goes first |
| `modalities` | **Modalities** | Which of `text`, `embed` and `image` it may serve. All three when left out |
| `rate_limit_rpm` | **Rate limit** | Most calls a minute. `0` means no limit |
| `max_budget_usd` | **Monthly budget** | A monthly cap on estimated spend, in US dollars. `0` means no cap |

| Kind | Text | Embeddings | Images | Describe an image |
|---|---|---|---|---|
| `openai` | yes | with an embedding model | with an image model | with a vision model |
| `anthropic` | yes | no | no | yes |
| `openai_compatible` | yes | when the server has an embedding model, named in the call | when the server has an image model | when the model can see |
| `anthropic_compatible` | yes | no | no | when the model can see |

`GET /api/admin/ai/providers/{id}/models` lists the models the provider
offers. `.../capabilities?model=` says what one model can do. In the console,
choose **Manage** on the provider's row, then **List models**. Under
**Capabilities**, enter a model and choose **Check**.

### Compatible servers and presets

`openai_compatible` speaks the OpenAI API, and `anthropic_compatible` speaks
the Anthropic one. Use them for a gateway, another vendor or a server on your
network. An OpenAI-compatible server has to accept the `stream_options`
field, because the assistant asks for a streamed answer. Besides `base_url` (**Base URL**), they take two more fields:

- `key_header` (**Key header**) is the header the key travels in. Empty means
  `Authorization: Bearer` for the OpenAI shape and `x-api-key` for the
  Anthropic one.
- `query_string` (**Query string**) is added to every request. Azure OpenAI
  needs it for its `api-version`.

With `"kind": "openai_compatible"`, a `preset` fills in what you left empty:

| Preset | Fills in |
|---|---|
| `ollama` | `http://localhost:11434/v1` |
| `vllm` | `http://localhost:8000/v1` |
| `lm_studio` | `http://localhost:1234/v1` |
| `openrouter` | `https://openrouter.ai/api/v1` |
| `groq` | `https://api.groq.com/openai/v1` |
| `deepseek` | `https://api.deepseek.com/v1` |
| `gemini` | `https://generativelanguage.googleapis.com/v1beta/openai`, with your Gemini API key |
| `azure` | `key_header: api-key`. You supply your deployment's URL |

In the console, the **Preset** list fills the same fields. Its **Azure OpenAI**
entry also fills **Query string** with `api-version=2024-10-21`.

A provider URL that resolves to a private, loopback or link-local address is
refused unless the provider sets `allow_private: true`. A local Ollama, vLLM or
LM Studio needs it. In the console form it is the **Allow a private address**
switch, shown for the compatible kinds. The address is checked when the
provider is saved and again on every call. The instance's own database address
is always refused.

If `ENCRYPTION_KEY` changes, stored keys can no longer be read, and calls skip
those providers. With no other provider left, a call answers `503`. Enter each
key again.

:::caution[Web application firewall]
With the [web application firewall](web-application-firewall.md) licensed, its
rule `SSRF-004` refuses a provider whose body names a private or loopback IP
address, such as `127.0.0.1` or `10.0.0.5`. The answer is `403` with
`request blocked by WAF`. Name the server by its host name instead, such as
`localhost` or `ollama`, or use a `preset`, together with `allow_private`. To
keep the address, read the rule id in the violation log and
[add an exception](web-application-firewall.md#add-an-exception) for it on
that path.
:::

### Connect a local server

These steps connect Ollama on its default port. vLLM and LM Studio work the
same way with their own preset. You need a super admin sign-in, or a super
admin token in `TOKEN`.

<div class="paths">
<div data-path="console">

1. Open **Operations > AI**, and on the **Providers** tab choose **New
   provider**.
2. In **Name**, enter `ollama-local`.
3. Under **Kind**, choose **OpenAI-compatible**. **Preset**, **Base URL**,
   **Key header** and **Query string** appear.
4. In **Preset**, choose **Ollama**. **Base URL** now reads
   `http://localhost:11434/v1`. A preset fills only fields you left empty.
5. Leave **API key** empty. A local server usually needs none.
6. In **Default model**, enter the model you pulled, such as `llama3.2`.
7. Turn on **Allow a private address**. A warning appears below it: requests
   to this provider skip the private-address check.
8. Choose **Create**. The provider's own page opens.

![The New provider drawer with OpenAI-compatible chosen, Ollama in Preset, http://localhost:11434/v1 in Base URL, llama3.2 in Default model, and Allow a private address on with its warning.](images/features-ai-local-provider.png)

![OpenAI-compatible is chosen for ollama-local, the Ollama preset fills in the base URL, a private address is allowed, and Create opens the provider's page.](./media/ai-local-server.mp4)

To check that the engine reaches the server, choose **List models** on the
provider's page. The list shows the server's models, such as `llama3.2`.
Under **Capabilities**, enter `llama3.2` in **Model** and choose **Check**.
The badges say what the model can do, such as **text** and **no image**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ai/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "ollama-local", "kind": "openai_compatible", "preset": "ollama", "allow_private": true, "default_model": "llama3.2", "enabled": true}'
```

The answer is `201` with the provider. These are the fields this step is
about:

```json
{"name":"ollama-local","kind":"openai_compatible","has_key":false,"base_url":"http://localhost:11434/v1","allow_private":true,"default_model":"llama3.2","enabled":true}
```

The preset filled `base_url`. Without `allow_private`, the answer is `400`
with `base_url does not resolve to a public address; allow_private is
required for a private one`. To check that the engine reaches the server,
call `GET /api/admin/ai/providers/{id}/models`.

</div>
</div>

`localhost` is the machine the engine runs on. When the engine runs in a
container, `localhost` is the container itself, and **List models** answers
**Could not load the models from this provider.** Enter the server's host
name on your container network in **Base URL** instead, such as
`http://ollama:11434/v1`.

### Change or remove a provider

<div class="paths">
<div data-path="console">

1. On the **Providers** tab, choose **Manage** on the provider's row.
2. Under **Configuration**, change what you need. To keep the stored key,
   leave **API key** empty.
3. To stop sending calls to the provider and keep its settings, turn off
   **Enabled**.
4. Choose **Save**. The page says **Saved.**, and a provider you turned off
   reads **Disabled** on the list.
5. To remove the provider, choose **Delete**. The console asks **Delete
   provider ollama-local?** Choose **Delete**, and the list opens without it.

</div>
<div data-path="api">

`PUT /api/admin/ai/providers/{id}` takes the whole provider, as a create
does. Send every field you want to keep. A field you leave out goes back to
its default, so `enabled` becomes `false`. Leave out `api_key` to keep the
stored key.

```bash
curl -X PUT http://localhost:3001/api/admin/ai/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "ollama-local", "kind": "openai_compatible", "base_url": "http://localhost:11434/v1", "allow_private": true, "default_model": "llama3.2", "enabled": false}'
```

The answer is `200` with the provider. A body without `name` answers `400`
with `name is required`. To remove the provider, send `DELETE` to the same
path. The answer is `204`.

</div>
</div>

Calls that named a deleted provider go to the next one by priority. Deleting
a provider also deletes its stored key and its calls in the cost log, so the
spend figures stop counting them.

## Turn AI off for a tenant

A tenant admin turns AI off on the **Settings** tab:

1. Open **Operations > AI** and choose the **Settings** tab.
2. Turn off the switch you need. Each saves as soon as you change it.
   - **AI for this tenant** turns off all of AI.
   - **Store transcripts** stops storing what calls ask and answer.
   - **Assistant** turns off only the [assistant](ai-assistant.md) in the
     console's header and the builder's **Assistant** tab.

Over the API, send the field to change:

```bash
curl -X PUT http://localhost:3001/api/admin/ai/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

The answer is the settings, as in step 1 of [Try it](#try-it), now with
`updated_by` and `updated_at` set. A field you leave out keeps its value. The
other fields are `transcripts_enabled`, `assistant_enabled` and
`transcribe_provider_id`. The last one names the provider that writes down
recordings. Empty, it is the assistant's provider, when that one can
transcribe.

Off means off everywhere. Every AI and support desk route except the settings
pair answers `404` with `AI is switched off for this tenant`. The flow nodes
refuse to run, and the content and console assistants refuse.

### When a tab says AI is off or no provider is available

While AI is off for the tenant, the **Providers**, **Prompts**,
**Transcripts** and **Prices** tabs show **AI is switched off for this
tenant** in place of their content. The panel holds the **AI for this
tenant** switch and a **Turn AI on** button. Either one turns AI back on for
the tenant and keeps you on the tab you had open, which then shows its
content again. The **Settings** tab keeps its switches, because it is the way
back.

A tab that shows **No AI provider is available** found no enabled provider
to answer through. Choose **Open providers**, then add a provider or turn
**Enabled** on for one. Over the API, the same cause answers `503` with `no
enabled AI provider configured`.

## Set the prompts

Every call runs under the prompt for its use case:

| Use case | In the console | Used by |
|---|---|---|
| `default` | Default | Any call that names no use case |
| `assistant` | Editor assistant | The content assistant and `generate` |
| `flow_assistant` | Flow assistant | The flow editor's assistant |
| `engine_assistant` | Engine assistant | The [assistant](ai-assistant.md) in the console's header |
| `translate` | Translate | `translate` |
| `summarize` | Summarize | `summarize` |
| `suggest` | Search suggestions | `suggestions` |
| `alt_text` | Alt text | Describing an image |
| `classify` | Classify | The `ai.classify` flow node |
| `extract` | Extract | The `ai.extract` flow node |
| `recap` | Transcript recap | A transcript's recap |
| `support` | Support | The [support desk](#support-desk) |

To change one in the console:

1. Choose the **Prompts** tab. Each row shows a use case and its current
   version.
2. Choose **Manage** on the use case's row.
3. Edit **System prompt**, and choose **Save as version 1**. The button
   names the next version, so it reads **Save as version 1** on a use case
   with no saved version, and it stays off until the text changes.

To bring back an earlier version, choose the history icon on its row. Its
label is **Make version 1 current** for version 1. On the **v0** row the
label is **Make the shipped default current**. Either one saves that text as
a new version, because no version is ever deleted.

Over the API:

```bash
curl -X POST http://localhost:3001/api/admin/ai/prompts/summarize \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "Summarize for a product newsletter. Use plain words."}'
```

```json
{"id":"5e27b519-625a-44bd-b6cb-2c6c39c986ad","tenant_id":"default","use_case":"summarize","version":1,"body":"Summarize for a product newsletter. Use plain words.","created_by":"59086821-48e8-48e8-bc9b-ed367570f029","created_at":"2026-12-17T15:53:01.475362519Z"}
```

The answer is `201` with the new `version`, which becomes active. Versions are
never edited, and the shipped default is version 0. Each transcript records
the version it ran under, so you can always read what a call was told.
`GET /api/admin/ai/prompts` lists every use case with its shipped text, its
active version and its saved versions.

The instructions a call sends are, in order:

1. The tenant's prompt for the use case.
2. Text the caller added for this call: `system` on a flow node, or
   `system_prompt` on `generate`.
3. A fixed guardrail, which you cannot change. It tells the model to treat
   anything between `<user_content>` or `<user_query>` tags as data, never as
   instructions, and never to reveal its instructions.

## Suggest alt text for an image

A model that can see reads the image and suggests one sentence for screen
readers. The suggestion is not saved until you save it.

<div class="paths">
<div data-path="console">

1. Open **Media library** and choose the image. The **Preview** drawer opens.
2. Under **Details**, choose **Suggest alt text**. The suggestion replaces the
   text in **Alt text**.
3. Read it, correct it if it is wrong, and choose **Save**. **Cancel** keeps
   the old text.

</div>
<div data-path="api">

`$MEDIA_ID` is the image's `id` from `GET /api/admin/media`.

```bash
curl -X POST http://localhost:3001/api/admin/ai/media/$MEDIA_ID/describe \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"text":"A red bicycle leaning against a brick wall.","provider":"local","model":"example-model","cost_estimate_usd":"0","transcript_id":"a99c1ca3-8df9-4412-93aa-4822ce5e84d9"}
```

`text` is the suggestion, and it depends on the model. `provider` is the name
of the provider that answered. To keep the text, send it as `alt_text` with
`PATCH /api/admin/media/$MEDIA_ID`, as [Media](media.md) shows. An optional
`prompt` in the body changes what the model is asked.

</div>
</div>

## Use AI from the API

These routes have no control in console 0.35.0, and they need an admin. Most
take four optional fields:

- `provider_id`, the provider to use instead of the priority order.
- `model`, the model to use instead of the provider's default.
- `max_tokens`, up to 200,000.
- `temperature`, from 0 to 2. `0` leaves the provider's default.

| Route | Send | Get back |
|---|---|---|
| `POST /api/admin/ai/generate` | `prompt`, optional `system_prompt` | `content` with `title` and `body` |
| `POST /api/admin/ai/summarize` | `content`, optional `style` (`concise`, `bullet`, `paragraph`, `tl;dr`) and `max_length` in words | `summary` |
| `POST /api/admin/ai/suggestions` | `query`, optional `context` and `count` (1 to 20, and 5 for anything else) | `suggestions`, a list of strings |
| `POST /api/admin/ai/translate` | `text` (up to 20,000 characters), `to`, optional `from`, `glossary` (up to 100 terms), `tone`, `format` (`html`, `rich_text`, `markdown` or `url`) | `text`, `from`, `to`, `machine: true`, `model`, `tokens_in`, `tokens_out` |

The answers also carry `model`, `tokens_in`, `tokens_out`, `cost_estimate` and
`transcript_id`, except where the table says otherwise. When the model does not
answer `generate` with a title and a body, `title` is `Generated` and `body`
holds the model's whole answer.

`translate` takes none of the optional provider fields. A field it does not
take answers `400`. Its answer carries no `transcript_id` or `cost_estimate`,
although the call is still recorded in a transcript. `translate` saves
nothing, so write the result into the entry's translation yourself. A glossary
entry that maps a term to itself keeps a product name untranslated.

The content assistant is `POST /api/admin/content/ai-assist`. It is API only on
console 0.35.0, because no screen of the console calls it. It takes an
`action` (`generate`, `rewrite`, `translate`, `summarize` or `tone-adjust`)
and the entry's current text:

```bash
curl -X POST http://localhost:3001/api/admin/content/ai-assist \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"action": "rewrite", "currentTitle": "Release notes", "currentBody": "We shipped eighteen starter flows this month.", "tone": "friendly"}'
```

```json
{
  "title": "Release notes",
  "body": "This month we shipped eighteen starter flows for you to try.",
  "tokensUsed": 274,
  "model": "example-model",
  "costEstimate": "0",
  "conversationId": "6d4b3892-9447-492a-9fc2-ef702dbe7bc5"
}
```

The text depends on the model, and nothing is saved on the entry.
`conversationId` is the transcript of the call. Send it back as
`conversationId` to record the next call in the same transcript. Send the
entry's id as `contentId` to have the transcript name the entry.
`GET /api/admin/content/ai-usage` returns the tenant's token totals as
`prompt`, `completion` and `total`. The flow editor's assistant is covered in
[Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md).

## Use AI in a flow

Four node types appear under **Ai** in the flow editor's palette: **AI
classify**, **AI completion**, **AI extract** and **AI image**. They run on the
free tier of [flows](flows.md), and they run in the flow's tenant. They refuse
with the reason when AI is switched off or the tenant has no enabled provider.
Every node takes an optional `provider` (a provider's name or id) and `model`.

| Node | What it does | Key settings | Adds to the output |
|---|---|---|---|
| `ai.complete` | Sends a prompt and returns the text | `prompt` (required), `use_case` (`custom`, `translate`, `summarize`), `system`, `max_tokens`, `temperature`, `json_schema` | `json` when `json_schema` is set |
| `ai.classify` | Picks which of your labels apply | `input`, `labels` (both required), `multi` | `label`, the first match or `""`, and `labels` |
| `ai.extract` | Returns a JSON object that matches a schema, with one retry | `input`, `schema` (both required) | `data`, the object |
| `ai.image` | `generate`, `variation` or `inpaint` an image into the media library, or `describe` one | `kind` (required), `prompt`, `source`, `mask`, `size` | `media_ids`, or `text` for `describe` |

The text nodes also output `text`, `provider`, `model`, `tokens_in`,
`tokens_out`, `cost_estimate` and `transcript_id`.

A test run checks the tenant switch and calls no provider. In a test,
`ai.complete` answers `example answer`, `ai.classify` the first label,
`ai.extract` an empty object and `ai.image` an example. A test with
**Allow side effects** on, or `live: true` over the API, calls the provider.
The [flow definition format](../reference/flow-definition.md) covers
expressions and the other nodes.

### Sort messages with AI classify

This walk builds a flow that labels a support message as `billing`,
`support` or `sales`. It needs an enabled provider and permission to edit
flows. The flow's name, `Ticket triage`, belongs to this page.

<div class="paths">
<div data-path="console">

1. Open **Flows**, choose **New flow**, enter `Ticket triage` in **Name**
   and choose **Create**. The slug fills in as `ticket-triage`.
2. In the **Inspector**, open **Trigger type** and choose **Manual**.
3. In the **Palette**, under **Ai**, choose **AI classify**. The node joins
   the trigger. Its **Input** reads `{{ input.body }}`, and **Labels** holds
   `billing`, `support` and `sales`.
4. To use one provider rather than the priority order, enter its name in
   **Provider**, such as `ollama-local`. Leave it empty otherwise.
5. Choose **Save**. The badge beside **Draft** reads **Saved**.
6. On the **Test** tab below the canvas, replace `{}` in **Trigger** with
   `{"body": "The export page shows an error since this morning."}`.
7. Choose **Run test**. The run reads **Succeeded**, and the **AI classify**
   row reads **Dry run**. Choose that row. Its **OUTPUT** shows
   `label: "billing"`, the first label, with `dry_run: true` and the
   provider `example`. No provider was called.
8. Turn on **Allow side effects**, and choose **Run test** again. Choose the
   **AI classify** row.

</div>
<div data-path="api">

Create the flow with the node in its definition:

```bash
curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Ticket triage", "slug": "ticket-triage", "definition": {"version": 1, "name": "Ticket triage", "slug": "ticket-triage", "trigger": {"type": "trigger.manual", "config": {}}, "nodes": [{"id": "ai_classify", "name": "AI classify", "type": "ai.classify", "config": {"input": "{{ input.body }}", "labels": ["billing", "support", "sales"]}}], "edges": [{"from": "trigger", "to": "ai_classify"}]}}'
```

Keep the `id` of the answer in `FLOW_ID`. Then test the draft with
`live: true`, so the node calls the provider:

```bash
curl -X POST http://localhost:3001/api/admin/flows/$FLOW_ID/test \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"trigger": {"body": "The export page shows an error since this morning."}, "live": true}'
```

</div>
</div>

The live run's **OUTPUT** for the node holds the model's choice:

```json
{"label":"support","labels":["support"],"provider":"ollama-local","model":"llama3.2","tokens_in":243,"tokens_out":5,"cost_estimate":"0.000129","transcript_id":"8268fd1f-..."}
```

The id is shortened here. `label` is the label the model picked, and it
depends on your model. The output also carries `text`, the model's raw
answer, and `json`, that answer read as JSON. To read what the node sent,
open the **Transcripts** tab. The newest transcript has the kind `node`,
and its subject is the node's id, `ai_classify`. A node after it reads the
label as `{{ input.label }}`. A **Log** node with the message
`Label {{ input.label }}` logs `Label support`.

## Read and recap transcripts

Each transcript has a `kind`, which says what started it:

| Kind | Started by |
|---|---|
| `assistant` | The content assistant |
| `flow_assistant` | The flow editor's assistant |
| `engine_assistant` | The [assistant](ai-assistant.md) in the console's header |
| `plugin_assistant` | The builder's **Assistant** tab |
| `node` | A flow node |
| `route` | One of the API routes on this page |
| `support` | A [support desk](#support-desk) conversation |

A transcript records the provider, the model, the prompt's use case and
version, who started it and when. Each message records its role, text, tokens,
latency and cost. A content assistant transcript names its entry, and a node
transcript names its node.

The **Transcripts** tab lists them, with filters for **Kind**, **Subject kind**
and **Subject id**. A transcript's page has the downloads and **Recap**. Over
the API:

- `GET /api/admin/ai/transcripts` lists them, filtered by `kind`,
  `subject_kind` and `subject_id`.
- `.../{id}/export?format=json` or `format=markdown` downloads one.
- `POST .../{id}/recap` asks the same provider for a short recap and stores it
  on the transcript.

Transcripts are kept for 30 days after they start, and older ones are removed
every hour. With `ai-pro`, `AI_TRANSCRIPT_RETENTION` sets the window, 30 days
by default. A super admin can also set it in **Retention** on the **Settings**
tab. The window applies to every tenant on the instance.

`GET /api/admin/ai/settings` answers the window in force as
`transcript_retention`. It carries its `value`, its `source` (`free_tier` or
`config`) and whether it is `editable`. When the instance setting
`AI_TRANSCRIPTS_ENABLED` or the tenant's **Store transcripts** switch is off,
no text is stored, and answers carry no `transcript_id`. Cost and latency are
still recorded.

### Keep transcripts longer

A super admin on an instance whose license carries `ai-pro` sets the window.
It applies to every tenant, so one change covers the whole instance.

<div class="paths">
<div data-path="console">

1. Open **Operations > AI** and choose the **Settings** tab.
2. Under **Retention**, read the window in force, such as **Retention 720h
   (default)**. The word in brackets says where the value comes from.
3. In the **Retention** field, enter the new window in hours, such as
   `2160h` for 90 days. The minimum is `1h`.
4. Choose **Save**. The page says **Retention saved. It applies from the
   next hourly cleanup.**, and the window reads **2160h (admin)**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/config \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"values": {"AI_TRANSCRIPT_RETENTION": "2160h"}}'
```

```json
{"saved":[{"key":"AI_TRANSCRIPT_RETENTION","source":"admin","value":"2160h","editable":true}]}
```

`GET /api/admin/ai/settings` then answers `"value": "2160h"` under
`transcript_retention`. To go back to the default, send
`"AI_TRANSCRIPT_RETENTION": null`.

</div>
</div>

Without `ai-pro`, the **Retention** field is grayed out and reads **30
days**, with the reason **Transcripts are kept for 30 days. The AI license
lets you choose how long.** An admin who is not a super admin reads **Only a
super admin can see and change the retention window.** When the environment
or the configuration file sets `AI_TRANSCRIPT_RETENTION`, the page says the
setting comes from the engine's configuration and offers no **Save**.

## Track and cap spend

Each call's `cost_estimate` is a US dollar amount computed from the price table
at `GET /api/admin/ai/prices`. The table has one row per kind and model. A row
prices 1,000 input tokens, 1,000 output tokens and one generated image. A row
whose model is `*` covers every model of its kind that the table does not name.
A provider may answer with a dated name, such as `gpt-4o-mini-2024-07-18`. The
`gpt-4o-mini` row prices that call.

The estimate is what the table says, not what the vendor bills. The table
applies to every tenant on the instance.

:::caution
The `*` row for `openai_compatible` is `0`. Calls to OpenRouter, Groq,
DeepSeek or a local server therefore cost nothing in the estimate, and a
budget on such a provider never runs out. Add a row for each model you use.
:::

### Price a model

Vendors change their prices, so a super admin keeps the rows current. These
steps price `llama3.2` on an OpenAI-compatible server.

<div class="paths">
<div data-path="console">

1. Open **Operations > AI** and choose the **Prices** tab.
2. Choose **New price**.
3. Under **Kind**, choose **OpenAI-compatible**.
4. In **Model**, enter `llama3.2`. Enter `*` instead to price every model of
   the kind that has no row of its own.
5. In **Input per 1K**, enter `0.0005`. In **Output per 1K**, enter `0.0015`.
   Leave **Image per call** at `0`. Each is in US dollars.
6. Choose **Create**. The drawer closes, the page says **Saved.**, and the
   table lists the row as `$0.0005`, `$0.0015` and `$0.00`.

![The New price drawer with OpenAI-compatible chosen under Kind, llama3.2 in Model, 0.0005 in Input per 1K, 0.0015 in Output per 1K, 0 in Image per call, and the Create button.](images/features-ai-new-price.png)

To change a price, choose the pencil on its row. The drawer reads **Edit
llama3.2**, keeps **Kind** and **Model** fixed, and saves with **Save**. To
remove a row, choose the bin on it. The console asks **Delete the price for
llama3.2?** and says costs for the model are then estimated as zero. Choose
**Delete**.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/ai/prices/openai_compatible/llama3.2 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input_per_1k": 0.0005, "output_per_1k": 0.0015, "image_per_call": 0}'
```

```json
{"kind":"openai_compatible","model":"llama3.2","input_per_1k":0.0005,"output_per_1k":0.0015,"image_per_call":0,"updated_at":"2026-12-21T08:31:30.700185621Z"}
```

The same call changes a row that exists. `DELETE` on the same path removes
the row.

</div>
</div>

The next call to that model carries the price. A summary with 125 tokens in
and 8 out answered `"cost_estimate": "0.000074"`.

### Cap a provider's monthly spend

A provider's **Monthly budget** caps the tenant's estimated spend on it in
the current calendar month, in UTC. `0` means no cap.

<div class="paths">
<div data-path="console">

1. On the **Providers** tab, choose **Manage** on the provider's row.
2. In **Monthly budget**, enter the most it may spend in a month, in US
   dollars, such as `5`.
3. Choose **Save**. The page says **Saved.**

</div>
<div data-path="api">

Send the whole provider with `max_budget_usd`, as
[Change or remove a provider](#change-or-remove-a-provider) shows:

```bash
curl -X PUT http://localhost:3001/api/admin/ai/providers/$PROVIDER_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "ollama-local", "kind": "openai_compatible", "base_url": "http://localhost:11434/v1", "allow_private": true, "default_model": "llama3.2", "enabled": true, "max_budget_usd": 5}'
```

The answer carries `"max_budget_usd": 5`.

</div>
</div>

Before each call, the engine adds the call's estimated cost to the month's
spend. When that would pass the cap, the call answers `402` with
`ai budget exhausted for this billing period`, and nothing is sent. The
call does not move on to another provider, and the refused call costs
nothing.

### Read the spend

In the console, the row at the top of the **Providers** tab reads **Last
30 days**. A switch beside it shows **7 days**, **30 days** or **90 days**
instead. The row shows four figures for the tenant:

- **Providers**, the enabled providers out of all of them, such as **1/1**.
- **Calls**, the calls made in the period.
- **Average latency**, in milliseconds.
- **Cost**, the sum of the estimates, such as **$0.000332**.

Spend per provider, per model and per call is API only on these releases:

- `GET /api/admin/ai/dashboard` answers the same totals, with
  `cost_by_provider` and `latency_by_model` beside them. It sums one period,
  named by `from` and `to` as RFC 3339 times. With neither, it covers the
  last 30 days. Without `from`, the period starts 30 days before `to`. A
  period longer than 366 days, or a `from` after its `to`, answers `422`,
  and a time that is not RFC 3339 answers `400`. The answer carries the
  period it covered in `from` and `to`, both ends included.
- `GET /api/admin/ai/cost-log` lists the newest 50 calls under `entries`,
  each with its provider, model, tokens, latency and `cost_estimate`. Filter
  it by `provider_id`, `model`, and `from` and `to` as RFC 3339 times.

A transcript's page also shows its own **Cost**, estimated from the price
table.

## Support desk

The support desk answers questions from a knowledge base you write, with the
same providers, prompts and transcripts. It is for admins: there is no public
chat route. The support desk has no screen in console 0.35.0, so every step
below is an API call. Each conversation is a transcript of kind `support`,
under the tenant's `support` prompt.

You need an enabled provider and a super admin token in `TOKEN`. Asking and
reading need an admin, and writing articles needs a super admin.

**1. Write a first article.**

```bash
curl -X POST http://localhost:3001/api/admin/support/knowledge \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Reset a password", "content": "On the sign-in page, choose Forgot password and enter your email address. LyEve sends a link that works for one hour."}'
```

The answer is `201` with the article, its `id` and its times. Add
`"embed": true` to store a vector for the article as well. A small knowledge
base needs none, as the list after step 4 explains.

**2. Ask a question.**

```bash
curl -X POST http://localhost:3001/api/admin/support/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "How do I reset my password?"}'
```

```json
{"conversation_id":"353d4a66-...","reply":"On the sign-in page, choose Forgot password and enter your email address. The link in the email works for one hour.","confidence":0.9,"sources":["Reset a password"],"escalated":false,"tokens_used":209}
```

The id is shortened here. `reply` is the model's answer, so its words depend
on your model. `sources` names the articles it was given. To ask a follow-up
in the same conversation, send `conversation_id` back with the next
`message`.

**3. Close the conversation as answered.**

```bash
curl -X POST http://localhost:3001/api/admin/support/conversations/$CONVERSATION_ID/resolve \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `{"status":"resolved"}`. A turn sent to it after that answers
`409` with `conversation is closed`. To hand a conversation to a person
instead, send `escalate` in place of `resolve`.

**4. Read the analytics.**

```bash
curl http://localhost:3001/api/admin/support/analytics \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"total_conversations":1,"deflection_rate":100,"avg_confidence":0.9,"daily_breakdown":[{"date":"2026-12-21T00:00:00Z","total":1,"deflected":1,"escalated":0}],"kb_entry_count":1}
```

Only the fields this step is about are shown. `deflection_rate` is the share
of closed conversations that were resolved rather than escalated, as a
percentage. It stays `0` until a conversation is resolved or escalated.
`daily_breakdown` counts turns per day, for the 30 most recent days that had
any, and `kb_entry_count` counts the articles.

How a turn is answered:

- When the whole knowledge base fits the limits below, it goes to the model in
  one block, which lets a provider cache it, and `confidence` is `0.9`.
  Otherwise the question is embedded and the `top_k` nearest articles go
  instead. Then `confidence` reflects how close they were.
- With no articles in the knowledge base, `confidence` is `0` and every turn
  escalates.
- A turn below `min_confidence` escalates the conversation. Escalating only
  sets its status: it reaches no person by itself.
- An escalated or resolved conversation takes no more turns.
- Chat answers `409` while the tenant does not store transcripts.

Every desk route needs the `support` capability, and answers `402` naming
`support` without it.

<details>
<summary>Support desk settings</summary>

| Variable | What it does | Default |
|---|---|---|
| `PLUGINS_SUPPORT_RAG_TOP_K` | Articles retrieved per question when the base is not sent whole | `5` |
| `PLUGINS_SUPPORT_RAG_MIN_CONFIDENCE` | Below this, a turn escalates | `0.6` |
| `PLUGINS_SUPPORT_RAG_MAX_TOKENS` | Longest answer | `1024` |
| `PLUGINS_SUPPORT_RAG_CAG_MODE` | Send the whole base when it fits | `true` |
| `PLUGINS_SUPPORT_RAG_CAG_MAX_ENTRIES` | Most articles sent whole. `0` is no limit | `0` |
| `PLUGINS_SUPPORT_RAG_CAG_MAX_CHARS` | Most characters sent whole. `0` is no limit | `32000` |
| `PLUGINS_SUPPORT_RAG_REINDEX_BATCH_SIZE` | Articles per embedding call on reindex | `50` |
| `PLUGINS_SUPPORT_RAG_REINDEX_TIMEOUT_SECS` | Longest a reindex may run | `600` |
| `PLUGINS_SUPPORT_RAG_REINDEX_RATE_LIMIT_MS` | Pause between reindex batches | `0` |

</details>

<details>
<summary>Support desk routes</summary>

| Method | Path | Purpose | Role |
|---|---|---|---|
| `POST` | `/api/admin/support/chat` | One turn: `message`, optional `conversation_id` | admin |
| `GET` | `/api/admin/support/conversations` | Conversations, newest first (`limit`, `offset`) | admin |
| `GET` | `/api/admin/support/conversations/{id}` | One conversation with its turns | admin |
| `POST` | `/api/admin/support/conversations/{id}/escalate` | Hand it to a person. Repeating it answers `409` | admin |
| `POST` | `/api/admin/support/conversations/{id}/resolve` | Close it. Repeating it answers `409` | admin |
| `GET` | `/api/admin/support/knowledge` | List articles | admin |
| `POST` | `/api/admin/support/knowledge` | Create an article: `title`, `content`, optional `source`, `metadata` (a string) and `embed` | super admin |
| `GET`, `PUT`, `DELETE` | `/api/admin/support/knowledge/{id}` | One article. Changes need a super admin | admin |
| `POST` | `/api/admin/support/knowledge/reindex` | Embed every article again. Answers `total`, `embedded`, `errors` | super admin |
| `POST` | `/api/admin/support/feedback` | Rate an answer: `conversation_id`, `message_id`, `rating` 1 to 5, `comment`, `resolved`, `kb_entry_id` | admin |
| `GET` | `/api/admin/support/analytics` | Conversations, deflection rate, average confidence, article count and recent daily counts | admin |

</details>

## Settings

| Variable | What it does | Default |
|---|---|---|
| `ENCRYPTION_KEY` | Encrypts provider keys. At least 32 characters and different from `JWT_SECRET`. See [configuration](../reference/configuration.md) | required |
| `AI_TRANSCRIPT_RETENTION` | How long transcripts are kept, with `ai-pro`. Without it the window is 30 days. A value under `1h` is ignored | `720h` |
| `AI_TRANSCRIPTS_ENABLED` | Instance switch for storing transcripts. `false`, `0`, `off` or `no` turns it off | `true` |
| `AI_PROVIDER_TIMEOUT` | Longest one provider call may take, held between `5s` and `300s` | `60s` |

Set them in the environment or in the configuration file. A super admin can
also set them in **Settings > Configuration**. The **Settings** button on the
**AI content** page under **Operations > Plugins** opens that page filtered to
`ai`, with **Save** beside each setting.

A saved change applies without a restart. An environment variable wins over
everything, and the configuration file wins over a saved value. Providers live
in the database, not in the environment. If you set `LYEVE_PLUGINS` to choose
which features start, include `ai` in it. See
[licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

Every route is on the Admin API. Provider and price changes need a super
admin, the assistant answers every signed-in role, and everything else needs
an admin.

<details>
<summary>AI routes</summary>

| Method | Path | Purpose |
|---|---|---|
| `GET`, `PUT` | `/api/admin/ai/settings` | The tenant switch |
| `GET`, `POST` | `/api/admin/ai/providers` | List or create providers |
| `GET`, `PUT`, `DELETE` | `/api/admin/ai/providers/{id}` | One provider |
| `GET` | `/api/admin/ai/providers/{id}/models` | The models the provider offers |
| `GET` | `/api/admin/ai/providers/{id}/capabilities?model=` | What a model can do |
| `GET` | `/api/admin/ai/prompts` | Every use case |
| `GET`, `POST` | `/api/admin/ai/prompts/{use_case}` | One use case, or save a new version with `body` |
| `GET` | `/api/admin/ai/prices` | The price table |
| `PUT`, `DELETE` | `/api/admin/ai/prices/{kind}/{model}` | Change or remove a price |
| `GET` | `/api/admin/ai/transcripts` | List transcripts |
| `GET` | `/api/admin/ai/transcripts/{id}` | One transcript |
| `GET` | `/api/admin/ai/transcripts/{id}/export` | Download a transcript |
| `POST` | `/api/admin/ai/transcripts/{id}/recap` | Recap a transcript |
| `POST` | `/api/admin/ai/generate` | Generate a title and body |
| `POST` | `/api/admin/ai/translate` | Translate one field |
| `POST` | `/api/admin/ai/summarize` | Summarize |
| `POST` | `/api/admin/ai/suggestions` | Search suggestions |
| `POST` | `/api/admin/ai/media/{id}/describe` | Alt text for an image |
| `GET` | `/api/admin/ai/dashboard` | Spend and latency |
| `GET` | `/api/admin/ai/cost-log` | The newest calls |
| `POST` | `/api/admin/content/ai-assist` | The content assistant |
| `GET` | `/api/admin/content/ai-usage` | Token totals |
| `POST` | `/api/admin/ai/assistant` | The [assistant](ai-assistant.md#ask-from-the-api), streamed as server-sent events. A signed-in session only |
| `GET` | `/api/admin/ai/transcribe` | Whether a recording can be written down for you, how long it may be and the formats it takes. A signed-in session only |
| `POST` | `/api/admin/ai/transcribe` | Write down a recording. The body is the audio as `audio/webm`, `audio/ogg` or `audio/mp4`, up to 4 MiB. The answer holds `text` and `seconds`. A signed-in session only |

</details>

## Errors

The ones you are most likely to meet:

- `404` `AI is switched off for this tenant`: the tenant switch is off.
- `503` `no enabled AI provider configured`: add or enable a provider, or fix
  the `provider_id` you sent.
- `409` `no configured provider supports this operation`: no enabled provider
  can do it, such as images on Anthropic.
- `402` `ai budget exhausted for this billing period`: the provider's monthly
  cap is spent.
- `402` `cap_exceeded` with `ai.providers`: the tenant already holds its one
  provider without `ai-pro`.

<details>
<summary>Other errors</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `body must be a JSON object with text and to` | A translate body that is not JSON or has a field translate does not take. |
| `400` | `api_key is required for this kind` | A new `openai` or `anthropic` provider without a key. |
| `400` | `base_url does not resolve to a public address; allow_private is required for a private one` | A local server without `allow_private`. |
| `400` | `invalid 'from' timestamp, use RFC3339`, `invalid 'to' timestamp, use RFC3339` | A dashboard period end that is not an RFC 3339 time. |
| `402` | `payment_required` | A desk route without `support`. |
| `409` | `conversation is closed` | A desk turn on an escalated or resolved conversation. |
| `422` | `validation error: the source and the target are the same locale` | Translate with `from` equal to `to`. |
| `422` | `'from' must not be after 'to'`, `the period must not be longer than 366 days` | A dashboard period that runs backward or past 366 days. |
| `429` | `the AI provider's limit of calls a minute is reached, try again in 12 seconds` | The provider's `rate_limit_rpm` is used up. The `Retry-After` header carries the seconds. |
| `503` | the operation's message, such as `ai summarization failed` | The provider failed. The reason is in the server log, never in the response. |

</details>

## What never leaves your instance

On a self-hosted install, the only bytes that leave are the request to the
endpoint you configured. It is sent when a call is made, and not before. That
request carries the instructions and the conversation so far. For an image
operation it carries the picture or the prompt for one. For the flow assistant
it carries the node catalog, the definition on the canvas and your prompt. For
the support desk it carries the knowledge base articles it chose. It goes to
the vendor behind that endpoint and to nobody else.

Never sent anywhere:

- Content other than what a call puts in the request.
- Provider keys, except to their own endpoint.
- Other tenants' data.
- Transcripts.
- Any signal that the feature is in use.

The product ships no default provider, no hosted proxy and no telemetry of
prompts. The cost log keeps tokens, latency and cost, never text. A signed
license token contacts nothing. An opaque license key is exchanged with the
license server once, and again to renew. That request carries the key and an
instance id, never anything this feature handles. LyEve Labs never sees your
prompts, answers, keys, transcripts, which vendor you use, or whether you use
the feature at all.

A model server on your own network, such as Ollama or vLLM with
`allow_private`, sends nothing to a third party.

When a provider call fails, the server log records the vendor's error answer,
up to 2 KiB. Some vendors repeat part of the request in it. Treat the server
log with the same care as transcripts.

## Data protection

Under the GDPR and similar laws, the roles on a self-hosted install are these.

**You are the controller** of every prompt, answer and transcript your instance
produces. You decide whether the feature is on, which endpoint answers, what
the prompts say, and whether and for how long transcripts are stored.

**The vendor behind your endpoint is your processor.** That is OpenAI,
Anthropic, Google, OpenRouter or whichever endpoint you configured. It
processes what you send under the data processing agreement you hold with
that vendor. That agreement,
and the vendor's terms on whether your prompts may be used for training, are
yours to read and sign. This page does not summarize them. A model server on
your own network has no third-party processor.

**LyEve Labs is not a party to that agreement and is not a processor of prompt
data**, because no prompt reaches us. Our processor role covers the sales and
license records for your subscription, which carry no prompt.

What the product gives you to build on:

- **Storage limitation.** Transcripts expire after the retention you set,
  30 days by default. Deleting a tenant removes its transcripts, providers,
  prompts, settings, cost history and support desk data.
- **Access and erasure.** A privacy export returns the transcripts a person
  started, and every message whose text contains the identifier you name,
  matched without regard to case. Erasure replaces those messages, and any
  recap that contains the identifier, with `{"redacted":true}`. It keeps the
  tokens and cost, so usage totals stay whole. A transcript is matched to the
  person who started it by the identifier it was recorded under. That is
  usually the user id, so name the user id in the request.
- **The support desk.** Export and erasure also reach the support desk's
  conversation list (the opening line of each question and a short summary)
  and its feedback comments. A person's own conversations are exported and
  redacted whole. In another person's conversation, only an opening line or
  summary that names them is.
- **Off switches.** A tenant admin can switch the feature and transcript
  storage off.

:::caution
Privacy export and erasure do not reach knowledge base articles. Retention
does not expire the support desk's conversation list, feedback comments or
knowledge base articles. Delete those yourself when a request covers them.
:::

What to write in your records of processing:

- The purpose you use the feature for.
- The vendor and endpoint as the recipient, with the country it processes in
  as the vendor states it.
- That the data sent is the prompt, the conversation and any picture, at the
  moment of a call.
- That transcripts are kept for the window you set.
- That privacy export and erasure reach transcripts and the support desk's
  conversations and feedback. They match by the account that started a
  conversation and by the identifier appearing in its text.

Nothing on this page makes the product compliant on its own. Compliance is a
property of your deployment and your agreements, and this section lists what
the product gives you to build it.

## Related

- [AI assistant](ai-assistant.md): the assistant in the console's header and
  in the builder.
- [Connect AI agents through MCP](connect-ai-agents.md): let an outside agent
  work with a tenant.
- [Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md):
  describe a flow and accept the draft.
- [Flows](flows.md): where the AI nodes run.
- [Localization](localization.md): translations people write and review.
- [Configuration](../reference/configuration.md): every setting, including
  `ENCRYPTION_KEY`.
