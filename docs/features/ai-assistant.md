---
title: AI assistant
description: "Ask the assistant in LyEve Console about the page you have open. Accept or run the changes it prepares, within your own role."
sidebar:
  order: 2
capability_of: ai
covers:
  console: ["/admin/content", "/admin/content/[schema]/new", "/admin/flows"]
  api: ["POST /api/admin/ai/assistant", "PUT /api/admin/ai/settings", "PUT /api/v1/content/{schema}/{id}/publish"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install.

The assistant is a panel in LyEve Console. It answers questions about the
page you have open and about the engine, and it prepares changes for you.
It reads the engine through the engine's own API, acting as you, so it sees
only what your role may see.

It never makes a change that others would see on its own. A change that
publishes, deletes or sends data out comes back to you as a request to
review. A value for a form goes into the form, where you accept or reject
it. Every signed-in role can use the assistant, a viewer included, each
within their own permissions.

:::caution[Beta]
AI is in beta, and the assistant with it.
:::

:::tip[Best for]
- **Finding how to do something.** Ask how to schedule an entry to publish later. The answer is
  drawn from the operations your role may call.
- **Reading the state of your tenant.** Ask which flows failed today or which entries are still
  drafts. The assistant runs the reads itself.
- **Filling a form.** Ask for values for the entry you are writing. Each value goes into the form
  for you to accept or reject, following the field's help text.
- **Preparing a change for review.** Ask to publish three drafts, read each request, and choose
  **Run** on the ones you want.
:::

:::note[Use something else when]
- Your own code drafts, rewrites or translates entries. Call the content assistant route, as
  [AI](ai.md#use-ai-from-the-api) describes.
:::

## What it needs

A tenant is one separate workspace on your instance, with its own content
and settings. A provider is the AI service you connect, with your own key.

| Needs | Who sets it | Where |
|---|---|---|
| An enabled AI provider | A super admin | **Operations > AI**, **Providers** tab. See [connect a provider](ai.md#connect-a-provider) |
| A monthly budget on that provider, for an editor, a viewer or a custom role | A super admin | The provider's **Monthly budget** (`max_budget_usd`), above `0` |
| **AI for this tenant** and **Assistant** turned on | An administrator | **Operations > AI**, **Settings** tab. Both are on by default |

An admin or a super admin can ask without a budget on the provider. Anyone
else uses the provider that the tenant's priority order picks. They can ask
only when that provider has a monthly budget, because every question spends
the tenant's money. Without one, the panel says "The assistant needs a
monthly budget on the AI provider. Ask an administrator to set one."

## Try it

You need an enabled provider and an account in LyEve Console.

Every signed-in role sees **Assistant** in the header. It shows even while AI
or the assistant is off for the tenant. The panel then says why it cannot
answer, as [turn the assistant off](#turn-the-assistant-off) describes.

1. Choose **Assistant** in the console's header. On a phone the header shows
   its sparkle icon alone.

   The panel opens beside the page on a screen 1024 pixels wide or more. On
   a narrower screen it covers the page. Its header reads **Assistant**, with
   a **Beta** badge when the panel sits beside the page. Below are **Ask the
   assistant** and a **Message** box.
2. Type a question in **Message**, such as `Which posts are published?`.
3. Press Enter or choose **Send**. Shift+Enter starts a new line instead.

   While it works, the panel names the current step and counts the steps
   done, such as "Working, 1 of 2 steps done: List records". A task of
   several steps shows its plan under **To do**.
4. Read the answer. Under it, the panel shows the model, the tokens used and
   the estimated cost, such as `example-model, 4645 tokens, $0.00`.

![The Content page with the assistant panel docked on the right. The question "Which posts are published?" is answered with three post titles, and the line example-model, 4645 tokens, $0.00 sits under the answer, above Message and Send.](images/features-ai-assistant-answer.png)

![The assistant panel opens beside Content, a question about published posts is sent, and the answer names three posts with the model and token line under it.](./media/ai-assistant-ask.mp4)

The words of an answer come from your model, so yours will differ.

**Stop** ends an answer while it runs. Anything the assistant had not
finished is not done. The conversation stays while you move between pages,
and the **New conversation** button in the panel's header starts another.

## What it runs and what it asks first

| The operation | What the assistant does |
|---|---|
| A read, or a save to a draft that nobody sees until it is published, that your role may call | Runs it as you |
| An operation that changes data, deletes data or sends data out of the engine | Shows it as a **Request to review**. Nothing is sent until you choose **Run** |
| An operation only a super admin may call | Shows it as a request to review, for a super admin too |
| An operation your role may not call | Neither runs nor proposes it, and names the roles that may |

A request to review shows the method, the path, the query and the body it
would send. A badge names its effect: **Changes nothing**, **Saves a
draft**, **Changes data**, **Deletes data** or **Sends data out of the
engine**. **Run** sends it with your own session. **Reject** sends nothing,
and the card then says "Rejected. Nothing was sent."

![A draft post open in the editor, with the assistant panel showing a Request to review for "Publish this post.": the Changes data badge, PUT and the publish path for the entry, then Run and Reject.](images/features-ai-assistant-review.png)

Asked to publish the draft open on the page, the assistant prepares
`PUT /api/v1/content/post/<id>/publish`, marked **Changes data**. The post
stays a draft until you choose **Run**.

One question may make at most 12 calls to the model and 24 steps. Past
either, the assistant stops and says so. Ask again to continue.

## Fill a form

1. Open a form, such as a new entry.
2. Ask the assistant to fill it.

   The panel lists the values under **Suggested values for** followed by the
   form's name, such as **Suggested values for New Post entry**. Each value
   shows its field's name and the assistant's reason. The **In the form**
   badge says the values went into the form.

   The form shows a bar such as "3 suggested values. Accept, reject or
   change each one." Each suggested field carries a check mark to accept and
   a cross to reject.
3. In the form, accept, reject or change each value. **Accept all** and
   **Reject all** in the bar settle every value at once.
4. Save the form. The assistant never saves it for you.

![A new Post entry with the assistant panel open. The panel lists suggested values for title, summary and slug under the In the form badge. The form shows 3 suggested values with Reject all and Accept all, and each filled field has a check mark and a cross.](images/features-ai-assistant-form.png)

A field's help text guides the value the assistant suggests. In the schema
builder, choose the arrow at the end of a field's row, titled **Add help
text**. Type up to 500 characters in **Help text**. Editors see it under the
field, and the assistant follows it.

## On a flow

With a flow open in the editor, the assistant drafts and explains that flow
for a person who may edit it. Each message carries the flow on the canvas,
saved or not, the node you have selected and the problems the editor shows.
A flow larger than 256 KiB goes without its definition. The panel then says
"This flow is too large for the assistant to read, so your message was sent
without it."

- **Draft a flow.** Describe the flow, or the change you want. The draft
  arrives as a card such as "Flow draft, 5 nodes", with its problems listed.
  Choose a problem that names a node to select that node.
  **Put on canvas** replaces the flow on the canvas as one change. The card
  then says "On the canvas. Save the flow to keep it.", and the editor shows
  **Unsaved changes**. To take the change back, choose the canvas and press
  Ctrl+Z, because focus has moved to **Message**. Nothing is saved until you
  choose **Save**. **Put on canvas** stays disabled while a problem remains.
  **Show YAML** shows the draft as YAML, and **Discard** drops it.
- **Explain a node.** Select a node, then choose the wand button **Ask the
  assistant about this node** in the inspector.
- **Explain a problem.** Open the problem list in the toolbar, then choose
  the wand button **Ask the assistant about this problem** beside a problem.

The panel then opens with the question in **Message**, after anything you had
typed, for you to send or change.

![The Newest posts feed flow open in the editor, with the assistant panel showing a card titled Flow draft, 3 nodes, a No problems badge, Show YAML, Put on canvas and Discard.](images/features-ai-assistant-flow.png)

The drafts follow the tenant's prompt for the flow assistant, edited or not, as
[set the prompts](ai.md#set-the-prompts) describes. [Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md)
walks through one flow from a description to a published version.

## Keep a field from the assistant

In the schema builder, the **No AI** column marks a field the assistant
never reads or fills. Over the API, a field carries `"no_ai": true` in the
content type's definition.

The value of a field marked **No AI** or **Private** never reaches the AI
provider, and the assistant cannot fill it. The same holds for a password or
a file in a form, and for any value whose key names a credential, such as a
token or an API key. The model sees such a value as `[redacted]`.

A flow is the exception. Drafting or explaining a flow sends its definition
as it stands on the canvas, so a key typed into a node's settings goes with
it. Keep a credential in a flow variable marked secret instead.

The flow node **Fill fields with AI** (`content.fill`) keeps to the same
marks: it never asks for a field marked **No AI** or **Private**.

## Turn the assistant off

An administrator turns the assistant off for one tenant while the rest of AI keeps working.

<div class="paths">
<div data-path="console">

1. In the sidebar, open **Operations > AI**.
2. Choose the **Settings** tab.
3. Turn off **Assistant**. It saves as soon as you change it.

Turning off **AI for this tenant** stops the assistant too.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/ai/settings \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"assistant_enabled": false}'
```

The answer is the tenant's settings, with `assistant_enabled` now `false`:

```json
{
  "tenant_id": "default",
  "enabled": true,
  "transcripts_enabled": true,
  "assistant_enabled": false,
  "transcribe_provider_id": "",
  "updated_by": "59086821-48e8-48e8-bc9b-ed367570f029",
  "updated_at": "2026-12-19T06:15:35.808807574Z",
  "transcript_retention": {"value": "720h", "source": "config", "editable": true}
}
```

A field you leave out keeps its value. Send `true` to turn it back on.

</div>
</div>

While it is off, the panel says "The assistant is off for this tenant." It
tells an administrator to turn it on in AI settings and offers **Open AI
settings**. It tells anyone else to ask an administrator.

While **AI for this tenant** is off, an administrator reads "AI is off for
this tenant. Turn it on in AI settings." with **Open AI settings**. Anyone
else reads "AI is off for this tenant."

## In the builder

The [builder](builder.md) has an assistant of its own: an **Assistant** button in its header
on every screen with a site open. It starts draft sites, adds pages and sections, changes
blocks and sets the theme, and shows each change before you apply it. It needs the same
provider, budget and switches as the panel in LyEve Console. Nothing it makes is published.
[Build with the assistant](../builder/assistant.md) covers it.

The panel in LyEve Console can work on your builder sites too. Ask it to
read a site or to add a page, and it runs the builder's agent operations as
you, held to what an editor may do. Each one saves a draft, and publishing
stays with a person in the builder.

## Ask from the API

`POST /api/admin/ai/assistant` takes a signed-in session and nothing else.
An API key and an admin token are refused. The
[quickstart](../getting-started/quickstart.md) shows how to get a session
token, which the example keeps in `TOKEN`.

```bash
curl -N -X POST http://localhost:3001/api/admin/ai/assistant \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Which content types does this tenant have?", "mode": "drafts"}'
```

The answer is a stream of server-sent events. Each step arrives twice: once
when it starts (`running`) and once when it ends (`done` or `failed`):

```text
event: step
data: {"id":"call_2","title":"Look up what the engine can do","status":"running"}

event: step
data: {"id":"call_2","title":"Look up what the engine can do","status":"done"}

event: step
data: {"id":"call_4","title":"List content types","operation_id":"listContentTypes","effect":"read","status":"running"}

event: step
data: {"id":"call_4","title":"List content types","operation_id":"listContentTypes","effect":"read","status":"done"}

event: message
data: {"text":"This tenant has three content types: author, blog_post and faq."}

event: usage
data: {"model":"example-model","tokens_in":8581,"tokens_out":366,"cost":"0"}

event: done
data: {"conversation_id":"6be784a4-0d75-40ef-b434-8db5156f1bf7"}
```

While the model writes, `delta` events carry the answer in pieces. The
example leaves them out, because the `message` event holds the whole text.

The step ids come from the model, and the `message` text is the model's own
words, so both differ with your provider. Send `conversation_id` from `done`
with your next question to continue the conversation.

Without `"mode": "drafts"`, a change comes as a `proposal` event, and
nothing runs until you send the request yourself:

```text
event: proposal
data: {"id":"call_4","kind":"api","operation_id":"saveBuilderSettings","method":"PUT","path":"/api/admin/builder/settings","body":{"enabled":false},"effect":"write"}
```

<details>
<summary>Request fields and events</summary>

| Field | Meaning |
|---|---|
| `prompt` | Required. The question, up to 32 KB |
| `conversation_id` | Continues a conversation you started from the same place. Empty in `done` while transcripts are off |
| `mode` | `ask`, the default: every change comes back as a proposal. `drafts`: an operation that is not a read or a draft is neither run nor proposed, and its step ends `failed` |
| `page` | `path` and `title` of the page the question is about, each up to 2048 bytes |
| `form` | The open form: its `label` and `fields`, each with `name`, `label`, `help`, `kind`, `required`, `options` and `value`. A field with `withheld` set carries no value and is never filled |
| `flow` | The open flow: its `definition`, up to 256 KiB, the selected `node_id` and the editor's `problems` |
| `provider_id` | The provider to ask, for an admin or a super admin. Ignored for anyone else |

The body is at most 1 MB, and a form at most 200 fields.

| Event | Carries |
|---|---|
| `delta` | `text`, the next piece of an answer while the model writes it. The `message` that follows carries the whole text |
| `message` | `text`, the assistant's words |
| `step` | `id`, `title`, `status` (`running`, `done` or `failed`) and, for an engine call, `operation_id` and `effect` |
| `plan` | `entries`, each with `status` (`now`, `next` or `done`), `title` and `detail` |
| `proposal` | A request to review: `kind` `api` with `operation_id`, `method`, `path`, `query`, `body` and `effect`. Form values come as `kind` `form` with `values`, and a flow draft as `kind` `flow` with `definition`, `yaml` and `problems` |
| `usage` | `model`, `tokens_in`, `tokens_out` and `cost` |
| `done` | `conversation_id` |
| `error` | `code` and `message`, and `retry_after` in seconds for `ai_rate_limited` |

An `error` event's `code` is one of `ai_budget_spent`, `ai_rate_limited`, `ai_off`,
`ai_no_provider`, `ai_unsupported`, `ai_not_licensed`, `conversation_gone` or `assistant_failed`.

</details>

<details>
<summary>Refusals before the stream opens</summary>

| Status | Message | When |
|---|---|---|
| `400` | `invalid JSON`, `prompt is required`, `prompt is too long`, `mode must be ask or drafts`, `conversation_id is not a valid id`, `an id is too long`, `page is too long`, `form has too many fields` | The request is malformed |
| `401` | `API keys with an admin role are not accepted on the admin API. Use an admin token.` | The request carries an API key with the admin role |
| `403` | `insufficient scope` | The request carries an API key without a scope for the route |
| `403` | `the assistant needs a signed-in session, not an API key` | The request carries an API key whose scopes cover the route |
| `403` | `This route needs a signed-in session.` | The request carries an admin token |
| `403` | `the assistant is switched off for this tenant` | **Assistant** is off |
| `403` | `an administrator has to set a monthly budget on the AI provider before you can use the assistant` | The asker is below admin and the provider has no monthly budget |
| `404` | `AI is switched off for this tenant` | **AI for this tenant** is off |
| `404` | `conversation not found` | `conversation_id` names a conversation you did not start here |
| `503` | `no enabled AI provider configured` | The asker is below admin and no provider is enabled |

</details>

Each conversation is kept as a transcript of kind `engine_assistant` while transcripts are on, as
[read and recap transcripts](ai.md#read-and-recap-transcripts) describes.

## Related

- [AI](ai.md): providers, budgets, prompts, transcripts and the tenant's switches.
- [Schema changes](schema-changes.md): where a content type's fields, help text and marks are
  set.
- [Build with the assistant](../builder/assistant.md): the builder's assistant and the agent
  operations.
- [Build a flow with the assistant](../how-to/build-a-flow-with-the-assistant.md): a flow drafted
  from a description, put on the canvas and refined.
