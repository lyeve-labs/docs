---
title: AI screens
description: Every control on the console's AI tabs (providers, prompts, transcripts, prices and settings), what each one does and who can use it.
sidebar:
  order: 18
covers:
  console: ["/admin/ai/providers", "/admin/ai/providers/[id]", "/admin/ai/prompts", "/admin/ai/prompts/[use_case]", "/admin/ai/prices", "/admin/ai/settings", "/admin/ai/transcripts", "/admin/ai/transcripts/[id]"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install. A free tenant connects one AI provider and keeps transcripts for 30 days. A license with the `ai-pro` feature lifts both limits. See [pricing](https://lyeve.com/pricing/).

The AI screens connect model providers, set the prompts each call runs
under, price the models and show what was asked and answered. In the
sidebar they sit under **Operations** > **AI**, with one row for each
screen: **Providers**, **Prompts**, **Prices**, **Transcripts** and **AI
settings**. **AI** itself opens **Providers**.

An admin and a super admin see the section. Other roles do not. Every
screen carries a **Beta** badge and the same five tabs: **Providers**,
**Prompts**, **Transcripts**, **Prices** and **Settings**. To learn what
AI does and walk each task, see [AI](../features/ai.md).

| Screen | Super admin | Admin | Any other role |
|---|---|---|---|
| **Providers** and a provider's page | Every control | Reads the list and a provider. **List models** and **Check**. | No |
| **Prompts** and a prompt's page | Every control | Every control | No |
| **Transcripts** and a transcript's page | Every control | Every control | No |
| **Prices** | Every control | Reads the table | No |
| **AI settings** | Every control | The three switches | No |

## When a tab shows a panel instead

A tab can show a panel in place of its content. Each panel names its cause.

| Panel | What it means | What to do |
|---|---|---|
| **AI is switched off for this tenant** | AI is off for this tenant. Nothing is sent to any provider. | Turn on **AI for this tenant**, or choose **Turn AI on**. Either one turns AI back on and keeps you on the tab. |
| **No AI provider is available** | No provider is enabled, so nothing can answer. | Choose **Open providers**, then add a provider or turn one on. |
| **AI is not included in this build** | This engine does not carry AI. | Run an engine build that includes it. |
| **Not included in your license** | The license refused AI. | Ask a super admin for a license that includes it. |
| **Not allowed** | Your role cannot open this screen. It reads **Only an admin or a super admin can open AI providers**, with the tab's own word. | Ask an admin. |

The **Settings** tab never shows the off panel, because its switches are
the way back.

![The Providers tab while AI is off: a power icon, the heading AI is switched off for this tenant, the AI for this tenant switch turned off, and a Turn AI on button.](images/console-ai-off.png)

To turn AI off and on, see
[Turn AI off for a tenant](../features/ai.md#turn-ai-off-for-a-tenant).

## AI providers

**Operations** > **AI** > **Providers**. An admin and a super admin can
open it.

![The AI providers page with the stat row reading Last 30 days, with the 7 days, 30 days and 90 days switch on 30 days, and Providers 2/2 enabled, Calls 11, Average latency 1 ms and a cost. The table lists two providers, openai and ollama-lab, each with its key Stored and its status Enabled. New provider sits at the top right.](images/console-ai-providers.png)

A row of four numbers sits above the table. It reads **Last 30 days**, and
a switch beside it shows **7 days**, **30 days** or **90 days** instead. The
choice stays in the address, so a reload or a shared link shows the same
period:

- **Providers**, the enabled providers out of all of them, such as **2/2**.
- **Calls**, the calls made in the period.
- **Average latency**, in milliseconds.
- **Cost**, estimated from the [price table](#ai-prices).

Each row of the table is one provider. The columns are:

- **Name**, with the base URL under it when the provider has one.
- **Kind**: **OpenAI**, **Anthropic**, **OpenAI-compatible** or
  **Anthropic-compatible**.
- **Priority**. When a call names no provider, the highest priority goes
  first.
- **Modalities**, what the provider may serve: `text`, `embed` or `image`.
- **Key**: **Stored**, **none**, or **Needs key** when a stored key can no
  longer be read after an encryption key change.
- **Status**: **Enabled** or **Disabled**.

| Control | What it does | Who can use it |
|---|---|---|
| **Providers**, **Prompts**, **Transcripts**, **Prices**, **Settings** | Switch between the five AI screens. | Admin, super admin |
| **New provider** | Opens the **New provider** drawer. The empty list shows it too. | Super admin |
| **Manage** | Opens the provider's page. An admin sees **View** instead. | Admin, super admin |
| Pager | Moves through the providers, 50 to a page. It reads the range, such as **Providers 1 to 2 of 2**. | Admin, super admin |

Without `ai-pro`, a tenant holds one provider, and a disabled one counts.
At that limit **New provider** is off, and a notice reads **No more AI
providers**. Its **View the license** button opens the license page.

### New provider

The drawer asks for the provider's settings. The provider's page shows the
same fields under **Configuration**.

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The provider's name. Required. | Super admin |
| **Kind** | **OpenAI**, **Anthropic**, **OpenAI-compatible** for any server that speaks the OpenAI API, or **Anthropic-compatible** for a gateway. | Super admin |
| **Preset** | Shown for **OpenAI-compatible**. Fills in **Base URL**, **Key header** and **Query string** for a known server, such as **Ollama**. It never overwrites what you typed. | Super admin |
| **Base URL** | Shown for the two compatible kinds. The root URL of the server's API. Required. | Super admin |
| **Key header** | Shown for the two compatible kinds. The header that carries the key. Leave it blank to send the vendor's default. | Super admin |
| **Query string** | Shown for the two compatible kinds. Added to every request, such as `api-version=2024-10-21` for Azure. | Super admin |
| **API key** | The key, encrypted at rest and never shown again. Required for **OpenAI** and **Anthropic**. On a saved provider, leave it blank to keep the stored key. | Super admin |
| **Default model** | The model a call uses when it names none. | Super admin |
| **Priority** | From -1000 to 1000. It starts at 100. | Super admin |
| **Modalities** | **text**, **embed** and **image**. All three start checked. | Super admin |
| **Rate limit** | Requests per minute. 0 means no limit. | Super admin |
| **Monthly budget** | Dollars per billing period. 0 means no limit. A call over the budget is refused with `402`. | Super admin |
| **Enabled** | Whether calls may go to this provider. Off keeps its settings. | Super admin |
| **Allow a private address** | Shown for the two compatible kinds. Lets **Base URL** reach a private or loopback address, such as a local Ollama. A warning explains what that opens. | Super admin |
| **Cancel** | Closes the drawer and creates nothing. | Super admin |
| **Create** | Creates the provider and opens its page. | Super admin |

To connect a provider step by step, see
[Connect a provider](../features/ai.md#connect-a-provider) and
[Connect a local server](../features/ai.md#connect-a-local-server).

## A provider's page

**Providers** > **Manage** on a row. The title is the provider's name, and
the kind is under it. An admin and a super admin can open it.

![The page for ollama-lab, OpenAI-compatible: badges Enabled, text, embed, image and priority 50, then the facts list, the Configuration card ending in Delete and Save, and two cards below. Models lists llama3.2, qwen2.5 and nomic-embed-text. Capabilities shows llama3.2 with text, no embed, no image and vision.](images/console-ai-provider.png)

The top of the page shows the status, the modalities and the priority.
Below it a list gives the facts:

- **Kind**.
- **Base URL**, or **the vendor's** for an OpenAI or Anthropic provider
  with no URL of its own.
- **Key**: **stored**, **none**, or a note to enter it again.
- **Private address**: **allowed** or **refused**.
- **Created** and **Updated**.

| Control | What it does | Who can use it |
|---|---|---|
| **Providers** | Goes back to the list. | Admin, super admin |
| **Configuration** fields | The fields of [New provider](#new-provider), filled with the saved values. The card shows only to a super admin. | Super admin |
| **Save** | Saves the configuration and shows **Saved.** | Super admin |
| **Delete** | Asks **Delete provider ollama-lab?**, with the provider's own name. **Delete** removes it and its key, and goes back to the list. Calls that named it fall back to the next provider by priority. | Super admin |
| **List models** | Asks the provider which models it offers and shows them as tags. Nothing is saved. | Admin, super admin |
| **Model** | The model to check. Leave it blank to check the default model. | Admin, super admin |
| **Check** | Shows what the model can do: **text**, **embed**, **image** and **vision**, or **no text** and so on. It adds the token limit when the model has one. | Admin, super admin |

**Check** needs no key. It reads the model's name and the provider's
modalities. For example, `nomic-embed-text` reads **no text**, **embed**,
**no image**, **no vision** and **8192 tokens**.

To change, turn off or remove a provider, see
[Change or remove a provider](../features/ai.md#change-or-remove-a-provider).

## AI prompts

**Operations** > **AI** > **Prompts**. An admin and a super admin can open
it.

![The AI prompts page listing the use cases. Summarize and Search suggestions read Version 2 with 2 saved versions and the time of the last save. The others read Shipped default, 0 saved versions and never. Each row ends in Manage.](images/console-ai-prompts.png)

Each row is one use case, the kind of call a prompt applies to. The columns
are:

- **Use case**, its name with its key under it, such as **Summarize** over
  `summarize`.
- **Current**, the version in force: **Shipped default** or **Version 2**.
- **Saved versions**, how many versions were saved.
- **Last saved**, the time of the newest save, or **never**.

| Control | What it does | Who can use it |
|---|---|---|
| **Manage** | Opens the use case's prompt page. | Admin, super admin |

The use cases and the calls that use each are listed in
[Set the prompts](../features/ai.md#set-the-prompts).

## A prompt's page

**Prompts** > **Manage** on a row. The title is the use case. An admin and a
super admin can open it.

![The Summarize prompt page: Using version 2 and 2 saved versions, the System prompt box with the text in force, a Save as version 3 button that is off, the Guardrail, always appended section, and the Versions table with v2 marked current and a restore icon on v1 and v0.](images/console-ai-prompt.png)

A badge reads **Using the default prompt** or **Using version 2**. The
**Versions** table lists each saved version with **Version**, **Saved**,
**By** (the account's id) and **Text**. The last row, **v0**, is the
shipped default. It reads **shipped**.

| Control | What it does | Who can use it |
|---|---|---|
| **Prompts** | Goes back to the list. | Admin, super admin |
| **System prompt** | The text of the next version. It starts with the text in force. | Admin, super admin |
| **Save as version 3** | Saves the text as a new version, which is in force from then on. The button names the next number, so it reads **Save as version 1** on a use case with no saved version. It stays off until the text changes. | Admin, super admin |
| **Guardrail, always appended** | Opens the fixed text that ends every prompt. You cannot change it. | Admin, super admin |
| **Show** | Opens a version's text. | Admin, super admin |
| History icon on a row | Named **Make version 1 current** for version 1. It saves that version's text as a new version and reads **Version 1 restored as version 3.** | Admin, super admin |
| History icon on **v0** | Named **Make the shipped default current**. It saves the shipped text as a new version. | Admin, super admin |

No version is ever deleted. Bringing back the shipped text makes a new
version, so the list then shows that version's number, not **Shipped
default**.

## AI transcripts

**Operations** > **AI** > **Transcripts**. An admin and a super admin can
open it.

![The AI transcripts page with the Kind filter set to route. Eight Summarize rows show their prompt version, some marked recapped, the kind route, the caller /api/admin/ai/summarize, the model, the message count, the time and Open.](images/console-ai-transcripts.png)

Each row is one recorded conversation. The columns are:

- **Use case**, with the prompt version it ran under, and **recapped** once
  it has a recap.
- **Kind**, what started it: **assistant**, **flow assistant**, **engine
  assistant**, **plugin assistant**, **node**, **route** or **support**.
  **route** is a call to the API, and **node** is a flow node.
- **Caller**, the route, flow node or account that made the call, with the subject
  under it when there is one, such as **page /admin/content**.
- **Model**, **Messages** and **Time**.

While **Store transcripts** is off, a notice reads **Transcript storage is
off for this tenant. New requests are not recorded.** Its link **Turn it on
in settings.** opens **AI settings**.

| Control | What it does | Who can use it |
|---|---|---|
| **Flow or entry id** | Filters by the subject's id. The list follows as you type. | Admin, super admin |
| **Filter** | Applies the filters. The address keeps them, so you can share the link. | Admin, super admin |
| Kind | Filters by kind. It starts at **Any kind**. | Admin, super admin |
| **Subject kind** | Filters by the kind of subject, such as `page` or `flow_node`. | Admin, super admin |
| **Open** | Opens the transcript. | Admin, super admin |
| **Clear filters** | Shown when no transcript matches. Drops every filter. | Admin, super admin |
| Pager | Moves through the transcripts, 50 to a page. It keeps the filters. | Admin, super admin |

## A transcript's page

**Transcripts** > **Open** on a row. An admin and a super admin can open
it.

![A Summarize transcript after a recap: Messages 4, Tokens in 412, Tokens out 72 and Cost $0.00035, then the facts, four messages, and the Recap section with Recap again and the recap text.](images/console-ai-transcript.png)

Four numbers open the page: **Messages**, **Tokens in**, **Tokens out** and
**Cost**, which is estimated from the price table. A list gives the
**Kind**, **Model**, **Prompt** with its version, **Caller**, **Subject**,
**Provider** (its id) and **Created**.

Under **Messages**, each message shows its role, its number and its time.
An assistant message also shows its tokens in and out, its latency and its
cost, such as **165 in, 30 out, 1 ms, $0.000142**.

| Control | What it does | Who can use it |
|---|---|---|
| **Transcripts** | Goes back to the list. | Admin, super admin |
| **JSON** | Downloads the transcript as `transcript-<id>.json`. | Admin, super admin |
| **Markdown** | Downloads it as `transcript-<id>.md`, with the facts and each message under its own heading. | Admin, super admin |
| **Recap** | Asks the same provider for a short summary of the conversation and saves it. The button then reads **Recap again**. It is off when the transcript has no messages. | Admin, super admin |

A recap is a call of its own. Its request and its answer join the
transcript as two more messages, and its cost adds to the totals. To read
and recap transcripts with the API, see
[Read and recap transcripts](../features/ai.md#read-and-recap-transcripts).

## AI prices

**Operations** > **AI** > **Prices**. An admin and a super admin can open
it.

![The AI prices table with New price at the top right. Rows list Anthropic, Anthropic-compatible, OpenAI and OpenAI-compatible models, each kind with a * row, and edit and delete icons at the end of each row.](images/console-ai-prices.png)

The prices turn tokens and images into the cost estimates on every screen.
They apply to the whole engine, not one tenant. Each row is one price, with
**Kind**, **Model**, **Input per 1K**, **Output per 1K**, **Image per call**
and **Updated**. A model of `*` prices every model of that kind that has no
row of its own. A model with no price at all is estimated at zero.

| Control | What it does | Who can use it |
|---|---|---|
| **New price** | Opens the **New price** drawer. The empty table shows it too. | Super admin |
| Pencil icon | Named **Edit price for gpt-4o**, with the row's model. Opens the drawer titled **Edit gpt-4o**. | Super admin |
| Trash icon | Named **Delete price for gpt-4o**. Asks **Delete the price for gpt-4o?**, then **Delete** removes the row. | Super admin |

An admin sees no **New price** and no **Actions** column.

The drawer holds these fields:

| Control | What it does | Who can use it |
|---|---|---|
| **Kind** | The provider kind. It cannot change when you edit a price. | Super admin |
| **Model** | The model's name, or `*`. Required. It cannot change when you edit a price. | Super admin |
| **Input per 1K** | Dollars per 1,000 input tokens. | Super admin |
| **Output per 1K** | Dollars per 1,000 output tokens. | Super admin |
| **Image per call** | Dollars per generated image. | Super admin |
| **Cancel** | Closes the drawer. | Super admin |
| **Create** | Adds the price. When you edit, the button reads **Save**. The row then shows **Saved.** | Super admin |

To price a model and cap spend, see
[Price a model](../features/ai.md#price-a-model) and
[Cap a provider's monthly spend](../features/ai.md#cap-a-providers-monthly-spend).

## AI settings

**Operations** > **AI** > **AI settings**, or the **Settings** tab. An
admin and a super admin can open it.

![The AI settings page: under This tenant, the AI for this tenant, Store transcripts and Assistant switches, all on, with the What never leaves this engine panel. Under Retention, 720h (default), the engine transcript switch, a 720h field and Save.](images/console-ai-settings.png)

**This tenant** holds three switches. Each one saves as soon as you change
it. A line under them says who changed them last, or **Never changed. AI is
on by default.**

| Control | What it does | Who can use it |
|---|---|---|
| **AI for this tenant** | Turns all of AI on or off for this tenant. Off, every AI route answers `404` and nothing is sent to any provider. | Admin, super admin |
| **Store transcripts** | Turns transcript storage on or off. Off, no messages or recaps are stored. Transcripts already stored stay until retention removes them. You cannot change it while AI is off. | Admin, super admin |
| **Assistant** | Turns the [assistant](../features/ai-assistant.md) on or off for everyone who signs in. You cannot change it while AI is off. | Admin, super admin |

Under the first switch, **What never leaves this engine** says what is sent
and to whom. Only the request to the endpoint you configured leaves the
engine. The full statement is in
[What never leaves your instance](../features/ai.md#what-never-leaves-your-instance).

**Retention** sets how long transcripts are kept. It applies to the whole
engine, not one tenant, and a cleanup every hour deletes older transcripts.
What the card shows depends on the license and your role:

- **With `ai-pro`**, a super admin sees the window and where it comes from,
  such as **720h (default)**. A **Retention** field and **Save** change it.
  **Save** reads **Retention saved. It applies from the next hourly
  cleanup.** **Engine transcript switch** shows the engine-wide setting
  that lets tenants store transcripts at all.
- **With `ai-pro`**, an admin reads **Only a super admin can see and change
  the retention window.**
- **With `ai-pro`**, when the engine's configuration sets the window, a
  super admin sees it with a note that it cannot be changed here.
- **Without `ai-pro`**, the card shows a **Retention** field that you
  cannot edit. It reads **30 days**, with **Transcripts are kept for 30
  days. The AI license lets you choose how long.**

Write the window in hours, such as `2160h` for 90 days. The default is
`720h`, and the minimum is `1h`. The field accepts a shorter value, such as
`30m`, but the engine then keeps the 720h default.

To keep transcripts longer, see
[Keep transcripts longer](../features/ai.md#keep-transcripts-longer).
