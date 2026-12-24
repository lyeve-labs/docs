---
title: "8. Languages and activity"
description: "Add a second language to the travel guide, translate a trip, read it in the reader's language, and see who changed which entry in the content activity log."
sidebar:
  order: 8
covers:
  console:
    - "/admin/settings/localization"
    - "/admin/content-activity"
  api:
    - "GET /api/admin/localization/locales"
    - "PUT /api/admin/localization/locales"
    - "POST /api/admin/content/{id}/translations"
    - "GET /api/v1/content/{schema}/{id}"
    - "GET /api/admin/content/activity"
verified:
  engine: v0.69.2
  console: v0.35.1
---

In this lesson the travel guide learns Portuguese, and you read back who changed each entry.
You need the trip from [lesson 4](write-and-publish.md), with its id in `TRIP_ID`. Lesson 3
marked `title` and `summary` as translated, so those are the fields you translate. The API steps
also need the session token from lesson 1's sign-in in `TOKEN`.

## Add a second language

> **Included free** on every install, with two locales per tenant, the default one included.
> More locales need a license with the `localization-pro` feature.

A super admin sets the locales under **Settings** > **Locales**.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Locales**. Keep `en` in **Default locale**, the language your source
   fields are written in.
2. Under **Enabled locales**, type `pt` in **Add locale** and choose **Add locale**. A `pt` tag
   appears beside **en (default)**.
3. Choose **Save**. The page says **Locales saved.**

Each enabled locale adds a tab to every entry's **Translations** card. Use language tags such
as `fr` or `pt-BR`. To drop a locale, choose the cross on its tag and save.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/localization/locales \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"default_locale": "en", "enabled_locales": ["en", "pt"], "fallback_chain": []}'
```

The answer is `200` with the settings you sent. `GET` on the same route reads them back.

</div>
</div>

![The Locales settings with en as the default locale and pt enabled beside it.](./images/languages-and-activity-locales.png)

![pt is typed in Add locale, added, and saved.](./media/languages-and-activity-locales.mp4)

The **Fallback chain** card sets what a reader gets when their language has no translation.
The engine tries each locale in the chain in order, then the source fields. With one
translated language you can leave it empty. A locale in the chain has to be enabled first, or
the save is refused with `fallback_chain entry "pt" is not an enabled locale`.

You do not need the chain for a regional variant. A reader who asks for `pt-BR` already gets
the `pt` translation.

With the `localization-pro` feature, a third locale saves the way the second did.

## Translate a trip

> **Included free** on every install.

<div class="paths">
<div data-path="console">

1. Open **Content** > **Trip** and choose **Portugal by train**.
2. Scroll to the **Translations** card at the bottom of the entry. The `pt` tab reads
   **Not started**, and says readers of `pt` see the source until this is saved.
3. Type `Portugal de comboio` in **title**. Type a Portuguese line in **summary**, such as
   `De Lisboa ao Porto numa semana, de comboio.` The bar above the fields reads
   **2 of 2 fields written**.
4. Choose **Save** in the card. The status reads **Draft**.
5. Once the text is checked, choose **Mark translated**. The status reads **Translated**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/$TRIP_ID/translations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "locale": "pt",
        "title": "Portugal de comboio",
        "body": {"title": "Portugal de comboio", "summary": "<p>De Lisboa ao Porto numa semana, de comboio.</p>"},
        "translation_status": "translated"
      }'
```

The answer is `201` with the translation, its `locale` and its `translation_status`. A
second `POST` for the same locale answers `409` with `translation already exists for this
locale`. `PUT /api/admin/content/{id}/translations/{locale}` changes only the fields you send,
so `{"translation_status": "translated"}` marks a draft translated.

</div>
</div>

![The pt tab of the Translations card, marked Translated, with the Portuguese title and summary filled in.](./images/languages-and-activity-translate.png)

![The pt tab of the Translations card: the title and summary are typed, saved as a draft, then marked translated.](./media/languages-and-activity-translate.mp4)

When someone later changes a translated field of the English source, such as `summary`, the
tab reads **pt, outdated**. Its status says the source changed after this was translated.
Review the text, then choose **Mark translated** again. A change to a field you do not
translate, such as `country`, leaves the status as it is.

## Read the trip in a language

> **Included free** on every install.

This is an API task. A site asks for the reader's language, and the engine answers with the
translation. A field the translation leaves empty comes from the next locale in the fallback
chain, or from the source.

```bash
curl "http://localhost:3002/api/v1/content/trip/$TRIP_ID?locale=pt" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `"title": "Portugal de comboio"` and the Portuguese summary under `data`. Its
`resolved_locale` says which locale the fields came from, here `pt`. A request for `pt-BR`
answers the same. A request for `fr`, which has no translation, answers the English fields
with `resolved_locale` set to `en`.

Without `locale`, the `Accept-Language` header decides, so `Accept-Language: pt-PT` also reads
the trip in Portuguese. A `locale` that is not a language tag answers `400`.
[Localization](../features/localization.md) covers completeness and bulk export for a
translation agency.

## See who changed what

> **Included free** on every install.

Content activity lists each create, change, publish, restore and delete of an entry, with who
did it and through what. It records while **Record who changed which entry** is on, which
lesson 4 kept. A translation is not an entry change, so saving one adds no line here.

Open it from **Insight** > **Content activity**, or from **Activity** at the top of the
**Content** screen. The count under the title names how many changes are listed, newest first.

| Part | What it does |
|---|---|
| **Content type**, **Action**, **Source**, **From**, **To** | Narrow the list. Choose **Apply** to use them, and **Clear filters** to show everything again |
| **When**, **Who**, **Entry**, **Type** | When the change was made, by whom, to which entry and of which content type |
| **Action** | What happened, such as **Created**, **Updated**, **Published** or **Restored** |
| **Source** | Where the change came from, such as `console`, `api`, `import`, `schedule` for a scheduled publish or unpublish, or `release` for a change a release made |
| **Changed fields**, **Version** | The fields the change touched, and the version it made when history is kept |
| **API key**, **through an admin token** | In **Who**, marks a change made by a script rather than a person |

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Content activity**.
2. Pick **Trip** in the content type filter, which starts at **All types**, and choose
   **Apply**. The lessons' changes to trips are listed.
3. Choose a person in **Who** to show only their changes. The list says **Changes by**, with
   the start of their id.
4. Choose **Portugal by train** in **Entry** to show only that trip's changes. The list says
   **Changes to entry** with the start of its id, here `974728b6` (shortened). It shows the
   trip's creation, publishes, edits and the restore from lesson 4.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/content/activity?schema=trip&limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

The answer holds `data`, newest first, and `total_count`. Each row has its `schema_name`,
`entry_id`, `entry_title`, `action`, `source`, `fields`, `actor_id`, `actor_kind` and
`revision_num`. Add `entry_id`, `actor`, `action`, `source`, `from` or `to` to narrow it, as the
console's filters do. `from` and `to` take an RFC 3339 time, such as `2026-12-21T00:00:00Z`, and
a plain date answers `400`.

</div>
</div>

![Content activity narrowed to Trip and to the trip Portugal by train, listing its publishes, edits and restore, and the version where one was made.](./images/languages-and-activity-activity.png)

![Content activity is narrowed to Trip, then to changes by one person, then to one entry.](./media/languages-and-activity-activity.mp4)

A super admin also sees a **Tenant** column and filter, because they read every tenant's
activity. For the same reason, their **Version** cells do not link to the entry. Through the
API, a super admin reads every tenant at `GET /api/admin/content/activity/all`, and
`tenant_id` narrows it to one. The audit log in [lesson 18](privacy-and-audit.md) records every other action on the
instance.

## Next

- [9. Import, export and config sync](import-and-export.md): load stops from a file and move
  the setup to another engine.
- [Localization](../features/localization.md): locales, fallback and translations in full.
- [Content history](../features/content-history.md#activity-log): what the activity log keeps
  and for how long.
