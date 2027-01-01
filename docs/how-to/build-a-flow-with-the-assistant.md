---
title: Build a flow with the assistant
description: "Describe a flow in plain words in the console's assistant, then read the validated draft and put it on the canvas. Refine it and ask about any node."
sidebar:
  order: 11
covers:
  api: ["GET /api/admin/ai/transcripts", "POST /api/admin/ai/assistant", "POST /api/admin/flows"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install.

A flow is an automation you draw on a canvas in LyEve Console: one trigger
starts it, and connected nodes do the work. Instead of dragging nodes onto
the canvas, you can describe the flow to the assistant and get a draft back.

This guide builds one flow that way. When a support ticket is created, the
flow classifies it and emails the right team. The assistant drafts from your
instance's own node catalog, the list of every node and trigger type the
instance offers. It checks every draft before you see it.

The assistant never saves or publishes anything. You put the draft on the
canvas, then save, test and publish it, as with a flow you drew by hand.

## Before you start

- **AI is set up.** A tenant is one separate workspace on your instance, and
  a provider is the AI service you connect, with your own key. The tenant
  has an enabled provider, and **AI for this tenant** is on in the
  **Settings** tab of **Operations > AI**. See
  [AI](../features/ai.md#connect-a-provider).
- **The assistant is on too.** The **Assistant** switch on the same tab is
  on, and anyone below admin needs a monthly budget on the provider. See
  [what the assistant needs](../features/ai-assistant.md#what-it-needs).
- **The nodes you ask for are licensed.** The example uses `email.send`,
  which needs `flow-pro`. The assistant may draft a node your license does
  not cover, and saving that flow then answers `402`. See
  [free and flow-pro](../features/flows.md#free-and-flow-pro).
- **An email sender** is configured, for the example's mail. See
  [email](../features/email.md).
- **A `tickets` content type** with `subject` and `body` fields. The example
  flow starts when a `tickets` record is created.
- **For the console steps**, you are signed in to LyEve Console with a role
  that may edit the flow. The assistant offers drafts only to a person who
  may save them.
- **For the API steps**, you have a session token in `TOKEN`, from an account
  that may create flows, and `jq` is installed. The assistant refuses an API
  key and an admin token. The [quickstart](../getting-started/quickstart.md)
  shows how to get a session token.

## 1. Open the assistant

<div class="paths">
<div data-path="console">

1. Choose **Flows** in the sidebar.
2. Open a flow by its name, or choose **New flow** to create one. The flow
   editor opens, with the canvas in the middle. On a window 768 pixels wide
   or more it fills the screen, with the console's header hidden.
3. Choose **Exit focus mode** in the editor's toolbar if the header is hidden.
   The console remembers that choice in this browser.
4. Choose **Assistant** in the header at the top of the console. The
   **Assistant** panel opens on the right, beside the canvas.

Each message you send from this page carries the flow on the canvas, saved
or not. It also carries the node you have selected and the problems the
editor shows.

A flow larger than 256 KiB is sent without its definition. The panel then
says "This flow is too large for the assistant to read, so your message was
sent without it."

When the panel refuses a message, it says what is missing. See
[what the assistant needs](../features/ai-assistant.md#what-it-needs).

</div>
<div data-path="api">

There is nothing to open. `POST /api/admin/ai/assistant` takes your prompt
and the flow you are working on. It reads the node catalog itself, so you
send no catalog.

The assistant refuses a request in these cases:

- With **AI for this tenant** off, it answers `404` with
  `AI is switched off for this tenant`.
- With the **Assistant** switch off, it answers `403` with
  `the assistant is switched off for this tenant`.
- With no enabled provider, it answers `503` with
  `no enabled AI provider configured`.

[Ask from the API](../features/ai-assistant.md#ask-from-the-api) lists every
field, event and refusal.

</div>
</div>

The [web application firewall](../features/web-application-firewall.md)
reads your prompt and the flow you send. For example, a URL that names a
private IP address trips `SSRF-004`.

When the firewall refuses a request, the answer is `403` with
`request blocked by WAF`. Find the rule ids on `/api/admin/ai/assistant` in
the violation log. Then
[add an exception](../features/web-application-firewall.md#add-an-exception)
for each one on that path.

## 2. Describe the flow

Say what starts the flow, what it reads and what it does. Name your content
types, fields and addresses, because the assistant knows the catalog but not
your content model:

```text
When a tickets record is created, classify its body as billing, support or
sales, then email billing@example.com for billing and support@example.com for
everything else, with the ticket's subject in the email subject.
```

<div class="paths">
<div data-path="console">

1. Type the description in **Message** at the bottom of the panel.
2. Press Enter, or choose **Send**.

While the assistant works, the panel shows "Working" with each step it
runs, such as "Draft the flow". When it is done, the draft arrives as a
card. Under the answer, one line names the model, the tokens used and the
estimated cost, such as `example-model, 28657 tokens, $0`.

</div>
<div data-path="api">

1. Write the request to a file and send it. A new flow starts from an empty
   `definition`:

   ```bash
   jq -n \
     --arg prompt "When a tickets record is created, classify its body as billing, support or sales, then email billing@example.com for billing and support@example.com for everything else, with the ticket's subject in the email subject." \
     '{prompt: $prompt, flow: {definition: {}}}' > draft.json

   curl -N -X POST http://localhost:3001/api/admin/ai/assistant \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     --data-binary @draft.json -o answer.txt
   ```

   The answer is a stream of server-sent events, which `answer.txt` keeps.

2. The draft is the `proposal` event. Save its data, then look for problems:

   ```bash
   grep -A1 '^event: proposal' answer.txt | sed -n 's/^data: //p' | tail -n 1 > answer.json
   jq .problems answer.json
   ```

   ```json
   []
   ```

   `problems` lists what the validator still refuses, and it is empty here.
   `answer.json` also carries `definition`, the draft as JSON, and `yaml`,
   the same draft as YAML.

3. Keep the id of this conversation, which step 5 continues:

   ```bash
   CONVERSATION=$(grep -A1 '^event: done' answer.txt | sed -n 's/^data: //p' | jq -r .conversation_id)
   ```

The `usage` event names the model your provider ran, the tokens in and out,
and the estimated cost in US dollars. When `answer.txt` holds no `proposal`,
its `message` event says why.

</div>
</div>

![A description of a ticket routing flow is sent to the assistant, which answers with a five node draft that has no problems.](./media/build-a-flow-with-the-assistant-draft.mp4)

## 3. Read the draft

The draft is a flow definition. Yours will differ in names and layout, but
it reads like this:

```yaml
version: 1
name: Route new tickets
slug: route-new-tickets
trigger:
  type: trigger.event
  config:
    event: after_create
    kind: content
    schema: tickets
settings: {}
nodes:
  - id: classify
    type: ai.classify
    position:
      x: 120
      y: 200
    config:
      input: '{{ trigger.data.body }}'
      labels:
        - billing
        - support
        - sales
  - id: route
    type: control.switch
    position:
      x: 400
      y: 200
    config:
      cases:
        - port: billing
          when: input.label == 'billing'
  - id: email_billing
    type: email.send
    position:
      x: 680
      y: 120
    config:
      subject: 'Billing ticket: {{ trigger.data.subject }}'
      text: '{{ trigger.data.body }}'
      to:
        - billing@example.com
  - id: email_support
    type: email.send
    position:
      x: 680
      y: 280
    config:
      subject: 'Ticket: {{ trigger.data.subject }}'
      text: '{{ trigger.data.body }}'
      to:
        - support@example.com
edges:
  - from: classify
    to: route
  - from: route
    from_port: billing
    to: email_billing
  - from: route
    from_port: default
    to: email_support
```

The `classify` node picks one of the three labels for the ticket's body. The
`route` node sends a `billing` label to `email_billing`, and every other
label leaves by its `default` port to `email_support`.

<div class="paths">
<div data-path="console">

The card is titled with the draft's size, the trigger counted, such as
"Flow draft, 5 nodes". Its badge reads **No problems**, or the number of
problems, such as **1 problem**.

Each problem is one line. It names the node, or `flow`, with the path to the
setting, then the problem:

```text
email_billing/config/to   required
```

1. To find a problem on the canvas, choose its line. The editor selects that
   node.
2. To read the draft, choose **Show YAML**. **Hide YAML** folds it away.
3. When a problem remains, ask the assistant to fix it. It drafts again, and
   a new card arrives.

While a problem remains, **Put on canvas** is disabled, and the card asks
you to have the assistant fix it first. On a clean draft, the card says that
putting it on the canvas replaces the flow there, and that Ctrl+Z undoes it.

</div>
<div data-path="api">

Print the draft as YAML:

```bash
jq -r .yaml answer.json
```

`problems` is an empty list when the validator accepts the draft. Otherwise
each entry names the node, the JSON pointer to the setting and the problem:

```json
{"node_id": "email_billing", "path": "/config/to", "message": "required"}
```

</div>
</div>

The assistant gets one repair pass. The problems go back to the model once,
and whatever remains is shown rather than hidden.

:::caution[Email addresses with PII masking]
With [PII masking](../features/pii-masking.md) licensed, the answer masks an
email address unless your request carried it. An address you typed in the
prompt, or one in the flow you sent, comes back as written. A request that
carries more than 32 values the rules match gets every one of them masked.
An address the model took from an earlier turn of the conversation comes back
as `[redacted-email]`. The engine refuses to save a flow that holds one, with
`422` and `A field holds a masked value. Enter the value in full and save
again.` Send the draft along when you refine it, as step 5 does, and type the
address again where one is masked.
:::

## 4. Put it on the canvas

<div class="paths">
<div data-path="console">

1. Choose **Put on canvas**. The draft replaces what is on the canvas as one
   change, and the card says "On the canvas. Save the flow to keep it."
   Ctrl+Z takes the change back. The flow keeps its own slug, the name in
   its URL.
2. Choose **Save** in the toolbar. Nothing is stored until you do.

**Discard** drops the draft instead. The card then says "Discarded. The
canvas did not change."

A draft goes only onto the flow it was asked about. On another flow's page
the card says "Open the flow this draft is for to put it on the canvas."

</div>
<div data-path="api">

Create the flow from the answer:

```bash
jq '{name: .definition.name, slug: .definition.slug, definition: .definition}' \
  answer.json > flow.json

curl -X POST http://localhost:3001/api/admin/flows \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @flow.json
```

The answer is `201` with the new flow:

```json
{
  "id": "cc57532c-f02d-411a-8d39-67e2abf27e45",
  "slug": "route-new-tickets",
  "name": "Route new tickets",
  "status": "draft",
  "version": 0
}
```

The flow is a draft until you publish it. The answer also carries the
definition as `draft`, the trigger and the actions you may take on the flow.

</div>
</div>

Then follow the usual path: run a test with a sample trigger payload, and
publish. See [Flows](../features/flows.md). A test run sends no email and
calls no provider, and `ai.classify` answers its first label. To run those
nodes for real, turn on **Allow side effects** in the test panel, or send
`"live": true` with the test over the API.

## 5. Refine it

Say what to change rather than describing the flow again:

```text
Also send sales tickets to sales@example.com, and put the label in every
email subject.
```

<div class="paths">
<div data-path="console">

1. Put the first draft on the canvas, as in step 4. The panel sends the flow
   as it is on the canvas, so the assistant changes what you see there.
2. Type the change in **Message** in the same conversation, and press Enter.
   The answer arrives as a new card, checked the same way.
3. Choose **Put on canvas** on the new card, then **Save**.

The canvas changes only when you put a draft on it. To start over, choose
**New conversation**, the pencil button at the top of the panel.

</div>
<div data-path="api">

Send the change with the draft as the flow's `definition` and the same
`conversation_id`:

```bash
jq --arg conversation "$CONVERSATION" \
  --arg prompt "Also send sales tickets to sales@example.com, and put the label in every email subject." \
  '{prompt: $prompt, flow: {definition: .definition}, conversation_id: $conversation}' \
  answer.json > refine.json

curl -N -X POST http://localhost:3001/api/admin/ai/assistant \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @refine.json -o answer.txt

grep -A1 '^event: proposal' answer.txt | sed -n 's/^data: //p' | tail -n 1 > answer.json
```

The `definition` in the new `answer.json` now holds an `email_sales` node.

Continuing a conversation needs **Store transcripts** on, in the **Settings**
tab of **Operations > AI**, because the conversation is kept as a
transcript. With it off, `conversation_id` comes back empty. Each prompt then
starts fresh from the definition you send.

</div>
</div>

## 6. Ask about a node or a problem

<div class="paths">
<div data-path="console">

To ask about a node:

1. Select the node on the canvas.
2. In the inspector, the settings pane on the right of the canvas, choose
   the wand button **Ask the assistant about this node**. The panel opens
   with a question such as "Explain the AI classify node." in **Message**.
3. Press Enter.

To ask about a problem:

1. Choose the problem count in the toolbar, such as **1 problem**. A list
   titled "Fix these before publishing" opens.
2. Choose the wand button **Ask the assistant about this problem** beside a
   problem. The panel opens with "How do I fix this problem?" and the
   problem in **Message**.
3. Press Enter.

The question goes after anything you had already typed, and nothing is sent
until you press Enter. You can also ask in your own words about the node you
have selected.

</div>
<div data-path="api">

Send the definition with the `node_id` you ask about, and the question as the
prompt:

```bash
jq '{prompt: "What does this node do?", flow: {definition: .definition, node_id: "classify"}}' \
  answer.json > ask.json

curl -N -X POST http://localhost:3001/api/admin/ai/assistant \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @ask.json -o ask.txt

grep -A1 '^event: message' ask.txt | sed -n 's/^data: //p' | jq -r .text
```

```text
The classify node sends the ticket body to your AI provider and picks one of billing, support or sales. Its label goes to the route node, which sends billing tickets one way and everything else the other.
```

Your provider writes the answer, so its wording will differ.

To ask about a problem, send it in the flow's `problems` list, with its
`node_id`, `path` and `message`, and ask how to fix it.

</div>
</div>

The answer explains what the node does in this flow, or what the problem
means and how to fix it. The assistant never changes the canvas for you.

## What is recorded, and what is sent

Every draft, follow-up and question is kept as a transcript of kind
`flow_assistant`. The conversation itself is also kept as one of kind
`engine_assistant`. Each turn records the prompt, the answer, the model, the
tokens, the latency and the estimated cost.

Read them in the **Transcripts** tab of **Operations > AI**, or with
`GET /api/admin/ai/transcripts?kind=flow_assistant`. They follow the
retention, switches and privacy handling on the
[AI](../features/ai.md#read-and-recap-transcripts) page.

The request to your provider carries:

- The tenant's `flow_assistant` prompt, your own text for it included.
- The node catalog.
- The definition on the canvas, or the one you sent.
- Your prompt and the earlier turns of the conversation.
- Any problems found in the draft.

Content entries, provider keys and other tenants' flows never go. See
[what never leaves your instance](../features/ai.md#what-never-leaves-your-instance).

## Next

- [The flow catalog for language models](../reference/flow-catalog-for-language-models.md):
  draft flows with a model of your own instead.
- [Flow definition format](../reference/flow-definition.md): every node and
  setting the assistant can use.
- [Flow templates](flow-templates.md): starter flows, among them
  `comment-moderation`, which can use `ai.classify`.
