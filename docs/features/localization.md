---
title: Localization
description: "Translate entries into other locales and serve each read in the reader's language with a fallback chain. Track translations that fall out of date."
sidebar:
  order: 39
covers:
  console: ["/admin/content/[schema]", "/admin/settings/localization"]
  api:
    - "DELETE /api/admin/content/{id}/translations/{locale}"
    - "GET /api/admin/content"
    - "GET /api/admin/content/{id}/translations"
    - "GET /api/admin/content/{id}/translations/{locale}"
    - "GET /api/admin/content/{id}/translations/{locale}/resolved"
    - "GET /api/admin/localization/locales"
    - "GET /api/admin/localization/rich-text-repairs"
    - "GET /api/v1/content/{schema}"
    - "GET /api/v1/content/{schema}/{id}"
    - "GET /api/v1/localization/resolve"
    - "POST /api/admin/content"
    - "POST /api/admin/content/{id}/translations"
    - "POST /api/admin/permissions"
    - "POST /api/admin/schemas"
    - "POST /api/admin/translations/bulk-export"
    - "POST /api/admin/translations/bulk-import"
    - "POST /api/v1/localization/resolve"
    - "PUT /api/admin/content/{id}/translations/{locale}"
    - "PUT /api/admin/localization/locales"
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install, with two locales per tenant, your default locale included. More locales need a license with the `localization-pro` feature. See [pricing](https://lyeve.com/pricing/).

Localization keeps a translation of each entry per locale, beside the entry written in your
default language. When your site reads content with a locale, LyEve serves the best
translation it has, falls back along a chain you choose, and says which locale it used. When
the source changes, the translations that carried the changed field are marked out of date.

:::tip[Best for]
- **A site in several languages.** Read every entry with `?locale=fr` and get French where it
  exists and English where it does not.
- **Regional variants.** Serve `fr-CA` readers the Canadian text, and the French text for
  fields nobody adapted.
- **Keeping translators in step.** See which translations a source edit made out of date, and
  how many fields each locale has done.
- **Sending text to a translation agency.** Export translations in bulk and import what comes
  back.
:::

:::caution[Beta]
Localization is in beta. Plan around these limits:

- There is no machine translation.
- Search and sort read the source fields, not the translations.
- On MySQL and SQL Server, locale codes are not case sensitive, so `fr-CA` and `fr-ca` are one
  translation there.
:::

## How it works

| Part | What it is |
|---|---|
| Source entry | The entry as written, in your default locale. Its slug, content type and status belong to it alone. |
| Translation | One per entry and locale: a title, the translated field values, and meta. It replaces only the fields it carries. |
| Localized field | A field of the content type marked `"localized": true`. These are the fields an editor is offered and that completeness counts. |
| Locale settings | The tenant's default locale, the locales editors translate into, and the fallback chain. |

A read with a locale tries, in order:

1. The requested locale, such as `fr-CA`.
2. Its language alone, `fr`.
3. Each locale of the tenant's `fallback_chain`, in order.
4. The tenant's default locale, `en` until you set another.

If none has a translation, the source fields come back unchanged and `resolved_locale` is the
default locale. A French translation with a title and no body serves the French title and the
source body. The id, content type, slug, status, timestamps and authors are never replaced.

A translation in `draft` status is served only to a reader who may read drafts of that content
type. Every other reader skips it as if it were missing.

## Try it

For the console steps, sign in to LyEve Console as an `admin` or `super_admin`. For the API
steps, keep a sign-in token for one of them in `TOKEN`.
[Sign in](../getting-started/quickstart.md#3-sign-in) in the quickstart shows how to get it.

The locale settings live at `/admin/settings/localization`. A super admin finds them in the
navigation under **Settings** > **Locales**, and on the **Settings** page. An admin may change
them too, but the menu and the **Settings** page do not list them for an admin. An admin follows
the **Locales** link at the top of any entry's **Translations** card, or types the address
after the console's host. For the stack from the quickstart, that is
`http://localhost:8080/admin/settings/localization`.

**1. Turn on French beside English.**

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Locales** as a super admin, or the address above as an admin.
   **Default locale** shows `en` until you change it.
2. Under **Enabled locales**, enter `fr` in **Add locale**, then choose **Add locale**. A `fr`
   tag joins `en (default)`.
3. Choose **Save**. The page confirms **Locales saved.**

![The Locales settings page after step 1. The default locale is en, the enabled locales are en (default) and fr, and the fallback chain is empty.](images/localization-french.png)

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/localization/locales \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"default_locale": "en", "enabled_locales": ["en", "fr"], "fallback_chain": []}'
```

The answer is `200` with the settings now stored:

```json
{"default_locale":"en","enabled_locales":["en","fr"],"fallback_chain":[]}
```

</div>
</div>

**2. Create a content type with two translated fields.**

<div class="paths">
<div data-path="console">

1. Open **Schema builder** and choose **New content type**.
2. Enter `News` in **Display name** and `news` in **Machine name**.
3. Choose **Add field**. Enter `title` in the new row's field name box and leave its type as
   **text**.
4. Tick the row's **i18n** box. Its tooltip reads **Translated per locale**.
5. Choose **Add field** again, enter `text`, and tick its **i18n** box.
6. Choose **Save** in the toolbar.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "news", "fields": [{"name": "title", "field_type": "text", "localized": true}, {"name": "text", "field_type": "text", "localized": true}]}'
```

The answer is `200` with the stored definition. Each of your two fields carries
`"localized": true`, and the engine adds a system `id` field before them.

</div>
</div>

**3. Write an entry in English.**

<div class="paths">
<div data-path="console">

1. Open **Content**, pick **news** and choose **New entry**.
2. Enter `Hello` in **Title** and `First article.` in **Text**.
3. Choose **Create**.
4. Choose **Hello** in the list to open the entry. Its id is the line under the title.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"schema": "news", "slug": "hello-article", "title": "Hello", "body": {"text": "First article."}, "status": "published"}'
```

The answer is `201` with the new entry. These are the fields this page uses:

```json
{"id":"56ec0b2b-0cad-4a94-81b4-b4eb7d453cc6","schema":"news","slug":"hello-article","title":"Hello","body":{"text":"First article."},"status":"published"}
```

It also carries the authors, the revision number and the timestamps.

</div>
</div>

Keep the entry's id in `ENTRY` for the next steps. It is `id` in the API answer, and the
line under the title on the console's entry page. Replace the placeholder with it:

```bash
export ENTRY="<the entry id>"
```

**4. Add the French translation.**

<div class="paths">
<div data-path="console">

Scroll down the entry's page to the **Translations** card. It has a tab for each enabled
locale other than the default.

1. Open the **fr** tab. It reads **Not started** and **0 of 2 fields written**.
2. Enter `Bonjour` in **title** and `Premier article.` in **text**.
3. Choose **Save**. The status turns to **Draft**.
4. Choose **Mark translated**. The status turns to **Translated**.

![The fr tab of a news entry is filled in with Bonjour and Premier article, saved as a draft, then marked translated.](./media/localization-translate.mp4)

Under an empty field, a note says what a reader of that locale gets instead. Before the first
save it names the locale the fallback chain reaches. Once the locale has a translation, a field
it leaves empty is served from the source.

![The Translations card of an entry, on the fr tab. The French translation is a draft with 2 of 3 fields written. The title and summary are in French, and the note under the empty body says French readers see the source.](images/localization-entry.png)

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/content/$ENTRY/translations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"locale": "fr", "title": "Bonjour", "body": {"title": "Bonjour", "text": "Premier article."}, "translation_status": "translated"}'
```

The answer is `201` with the stored translation:

```json
{"id":"e324a099-818c-4f11-8e6c-44984f3ea832","entry_id":"56ec0b2b-0cad-4a94-81b4-b4eb7d453cc6","locale":"fr","title":"Bonjour","body":{"text":"Premier article.","title":"Bonjour"},"meta":{},"translation_status":"translated"}
```

It also carries `tenant_id`, the authors and the timestamps.

</div>
</div>

**5. Read the entry as a Canadian French reader would.** This is a Content API read, the call
your site makes, whichever way you wrote the entry. The sign-in token in `TOKEN` works here
too. A site uses an [API key](api-keys.md) instead.

```bash
curl "http://localhost:3002/api/v1/content/news/$ENTRY?locale=fr-CA" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"id":"56ec0b2b-0cad-4a94-81b4-b4eb7d453cc6","data":{"text":"Premier article.","title":"Bonjour"},"created_at":"2026-12-18T04:45:13.285405Z","updated_at":"2026-12-18T04:45:13.286526Z","resolved_locale":"fr"}
```

There is no `fr-CA` translation, so the French one is served. `resolved_locale` names the
locale the fields came from. The same call without `?locale=` answers the English fields and
no `resolved_locale`.

**6. See how far each locale has got.**

<div class="paths">
<div data-path="console">

The **fr** tab shows the translation's status, **Translated**, and its progress, **2 of 2
fields written**.

</div>
<div data-path="api">

```bash
curl "http://localhost:3001/api/admin/content/$ENTRY/translations?schema=news" \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists the translations under `data`, with `total_count`, `limit` and `offset`.
Because the call names the content type in `?schema=`, it adds the translated fields and one
`completeness` entry per locale:

```json
{"localized_fields":["text","title"],"completeness":[{"locale":"fr","done":2,"total":2,"missing":[]}]}
```

`done` counts the translated fields the locale has written, out of `total`. `missing` names the
fields still empty. A field counts once it is in the translation's `body`, which is why step 4
sends the title there as well as beside it.

</div>
</div>

## Mark which fields are translated

In the Schema builder, tick the field's **i18n** box, **Translated per locale**. Over the API,
add `"localized": true` to a field in the content type. Only `text`, `rich_text` and `url`
fields can be localized, and never a `unique` one. The console turns the box off for every
other field. Over the API, such a content type answers `422`, for example
`invalid content type: field "price": validation error: field_type "number" cannot be localized (allowed: rich_text, text, url)`.
Marking a field changes no stored data. It decides which fields the console's **Translations** card
offers and what completeness counts.

## Read content in a locale

These reads take a locale:

| Route | What is translated |
|-------|--------------------|
| `GET /api/v1/content/{schema}` and `.../cursor` | Each entry of the page. |
| `GET /api/v1/content/{schema}/{id}` | The entry. |
| `GET /api/admin/content`, `/api/admin/content/{id}` and `/api/admin/content/slug/{slug}` | The same, on the Admin API. |

The locale comes from `?locale=` when present, otherwise from the `Accept-Language` header,
taking the language with the highest `q` value. `?locale=` must be a language tag such as
`fr`, `pt-BR` or `zh-Hant-TW`, or the read answers `400` `invalid query parameter: locale`. The
header is never refused, and `*` alone means no preference. With no locale, the entry is served
as written and has no `resolved_locale`.

Entries on one page can have different `resolved_locale` values. Responses carry
`Vary: Accept-Language`, so a shared cache never serves one reader's language to the next. If
the translations cannot be read, the request fails with `503` rather than serving the source
under the locale you asked for.

## Set your locales

A tenant holds two locales for free, and `localization-pro` lifts the ceiling.
The count is every enabled locale plus every locale a translation already uses,
with the default locale included, so a free tenant publishes in its default
language and one more. Only a write that adds a locale is refused: a locale
settings change, a new translation or a bulk import. A tenant past the ceiling
after a license lapses keeps every locale and translation, and can still update,
delete, export and resolve them.

```json
{"cap":"localization.locales","current":2,"error":"cap_exceeded","limit":2,"upgrade_url":"https://app.lyeve.com/pricing?skus=plugin-localization-pro&utm_campaign=localization.locales&utm_medium=product&utm_source=admin"}
```

`limit` is the ceiling and `current` is how many locales the tenant holds. `upgrade_url` is the
pricing page that sells the lift, and the `X-Upgrade-URL` header carries it too.

Every other part of localization is free.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Locales**. An admin opens it from the **Locales** link on an
   entry's **Translations** card, or by its address, as [Try it](#try-it) shows.
2. Enter the source language's code in **Default locale**.
3. Under **Enabled locales**, enter each code in **Add locale** and choose **Add locale**, or
   press Enter. The **x** on a tag removes it, and takes the locale out of the fallback chain.
4. Under **Fallback chain**, pick a locale in **Append a locale** and choose **Append**. Repeat
   in the order readers should fall back. The arrows move a locale up or down, and the **x**
   takes it out of the chain.
5. Choose **Save**. The page confirms **Locales saved.**

Nothing on this page is stored until you choose **Save**. If you leave the page first, your
changes are lost and the stored settings stay as they were.

The default locale's tag reads `(default)` and has no **x**, because the default is always
enabled. To drop it, enter another code in **Default locale** first. On **Save**, the console
adds the default locale to the enabled locales if you did not.

![The Locales settings page. English is the default locale, German, French and Italian are enabled, and the fallback chain holds German.](images/localization.png)

A save past the ceiling shows **No more locales** and
**You're using 2 of 2 locales.**, and nothing is saved.

</div>
<div data-path="api">

Read the locale settings with `GET /api/admin/localization/locales`. Change them with `PUT` on
the same path and a body holding all three settings, as in step 1 of "Try it". A write past the
ceiling answers the `402` above. A body that breaks a rule in the table below answers `400`
with the reason, such as `default_locale must be one of enabled_locales`.

</div>
</div>

The settings:

| Setting | Meaning | Default |
|---------|---------|---------|
| `default_locale` | The last stop of every fallback, and the locale used when a read names none. Must be one of `enabled_locales`. | `en` |
| `enabled_locales` | The locales editors translate into. Cannot be empty, and no code may appear twice. | The locales the tenant already has translations in, plus `en` |
| `fallback_chain` | Locales tried after the requested locale and its language, before the default. Each must be enabled. | empty |

## Manage translations

In the console, each tab of an entry's **Translations** card writes the translation for its
locale, as in step 4. The rest of this section is API only, because the console has no
screen for it. That covers deleting a translation, the field-by-field view, the bulk export
and import, and the list of rich text repairs.

`POST /api/admin/content/{id}/translations` creates one. `locale` is required, and so is
`title` when the content type's title field is required. `translation_status` is `draft` (the
default), `translated` or `outdated`. A second translation
in the same locale answers `409`. `PUT .../translations/{locale}` changes only the fields you
send, and `DELETE` removes one.

To see, field by field, where a reader's value comes from:

```bash
curl "http://localhost:3001/api/admin/content/$ENTRY/translations/fr-CA/resolved?schema=news" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{"chain":["fr-CA","fr","en"],"fields":[{"field":"text","from":"fr","source":false},{"field":"title","from":"fr","source":false}],"locale":"fr-CA"}
```

`chain` is the order this read tries. For each translated field, `from` names the locale that
supplies it. `source` is `true` when no translation does and the reader gets the source value.

This route reads the fields in each translation's `body`. A title held only in the
translation's `title` is reported as coming from the source, although reads serve it.

For a translation agency, `POST /api/admin/translations/bulk-export` takes
`{"entry_ids": [...], "locales": [...]}`, at most 200 entries, and answers
`{"localizations": [...], "count": n}`. `POST /api/admin/translations/bulk-import` takes
`{"localizations": [...]}` and answers `{"imported": n}`.

## Keep translations current

When an entry is updated and a field a translation carries changes, every translation that
carried that field is marked `outdated`. A status change or a slug edit leaves translations
alone. An editor sees **Outdated** on the locale's tab in the **Translations** card. After reviewing
the text, they clear it with **Mark translated**. Over the API, update the translation with
`PUT .../translations/{locale}` and `{"translation_status": "translated"}`.

## Resolve an entry without signing in

`GET /api/v1/localization/resolve?entry_id=<id>&locale=fr-CA`, or `POST` with
`{"entry_id", "locale"}`, resolves one entry with no credential, on the tenant's own host. It
runs on the general public limit, 50 requests a second per address with bursts of 100 unless
`PUBLIC_RATE_LIMIT_GLOBAL` changes it. A site that resolves a locale on every page load can
give the route a [limit of its own](rate-limiting.md#give-a-public-route-its-own-limit).

For the entry from "Try it", `?entry_id=$ENTRY&locale=fr-CA` answers:

```json
{"entry":{"id":"56ec0b2b-0cad-4a94-81b4-b4eb7d453cc6","schema":"news","slug":"hello-article","status":"published","published_at":"2026-12-18T04:45:13.285391Z","current_rev":2,"created_at":"2026-12-18T04:45:13.285405Z","updated_at":"2026-12-18T04:45:22.689565Z"},"resolved_locale":"fr","requested_locale":"fr-CA","fallback_chain":["fr-CA","fr","en"],"translation_status":"translated","title":"Bonjour","body":{"text":"Premier article.","title":"Bonjour"},"meta":{}}
```

`entry` is the source entry without its fields. `title`, `body` and `meta` come from the
translation in `resolved_locale`. A draft translation is never served here. When no locale on
the chain has a translation, `title` is empty, `body` is `{}` and `translation_status` is
`draft`. An empty `locale` means `en`.

The route serves only a published entry. Its content type must have an
[access rule](access-rules.md) that lets the `@anonymous` role read, and the entry must meet
that rule's row condition. Any other entry answers `404` `content not found`. The answer leaves
out the fields the rule's mask names and every field the content type marks private. A rule
on `*` opens every content type.

Writing a rule for `@anonymous` takes a super admin in a signed-in session and needs no
license. An admin token cannot write it.

<div class="paths">
<div data-path="console">

1. Open **Access > Permissions** and choose **New role**.
2. Enter `@anonymous` in **Role name** and choose **Create**. The role starts with a rule on
   every content type that grants nothing.
3. On the `@anonymous` row, choose **+**, pick the content type in **Resource**, tick **Read**
   and choose **Create**. To hide fields from visitors, list them in **Field mask**.

When the page shows the role ceiling in place of **New role**, write the rule with the API,
which does not count `@anonymous` against the ceiling.

</div>
<div data-path="api">

You need a super admin's token from signing in, in `TOKEN`.

```bash
curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "@anonymous", "schema_name": "news", "actions": ["read"]}'
```

Add `"field_mask"` to hide fields, or use `"schema_name": "*"` to open every content type.

</div>
</div>

## Flows

The `localization.resolve` node reads an entry in a locale. It is free.

| Setting | Meaning |
|---------|---------|
| `entry_id` | Required. Usually `{{ trigger.record_id }}`. |
| `locale` | Such as `fr-CA`. Empty means the default locale. |
| `schema` | Optional. An entry of another content type fails the step. |

It outputs `entry_id`, `schema`, `requested_locale`, `resolved_locale` and `fields`. A missing
translation falls back. A missing entry fails the step.

The event `localization.translation.updated` fires when a translation is created, updated,
deleted, imported or marked outdated. Subscribe with an event trigger of `kind: system` and
`name: localization.translation.updated`. `trigger.data` has `tenant_id`, `schema`, `entry_id`,
`locale` and `status` (`draft`, `translated`, `outdated` or `deleted`).

## Settings

Localization has no settings of its own. If you set `LYEVE_PLUGINS` to choose which features
start, include `localization` in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The admin routes take an `admin` or `super_admin` and a signed-in session. An admin token
cannot call them.

<details>
<summary>Translation and locale routes</summary>

| Method | Path | Purpose |
|--------|------|---------|
| `GET`, `POST` | `/api/admin/content/{id}/translations` | List or create translations. `?schema=` adds completeness. |
| `GET`, `PUT`, `DELETE` | `/api/admin/content/{id}/translations/{locale}` | One translation. |
| `GET` | `/api/admin/content/{id}/translations/{locale}/resolved` | Where each field comes from. Needs `schema`. |
| `POST` | `/api/admin/translations/bulk-import` | Import translations. |
| `POST` | `/api/admin/translations/bulk-export` | Export translations. |
| `GET`, `PUT` | `/api/admin/localization/locales` | Locale settings. |
| `GET` | `/api/admin/localization/rich-text-repairs` | Translation repairs that have not finished, after a field became `rich_text`: `content_type`, `field`, `attempts`, `last_error`, `next_attempt_at`. |
| `GET`, `POST` | `/api/v1/localization/resolve` | Resolve one published entry an `@anonymous` read rule opens, with no credential. |

</details>

## Errors

A write that would add a third locale without `localization-pro` answers `402`
`cap_exceeded`, with the ceiling in `limit` and the locales the tenant holds in `current`.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `invalid query parameter: locale` | `?locale=` is not a language tag. |
| `400` | `locale is required`, `title is required` | A translation is missing its locale, or a title its content type requires. |
| `400` | `entry_id is required`, `entry_id query parameter is required`, `invalid entry_id` | Resolve without a valid entry id. |
| `400` | `localizations array is required and must not be empty` | Empty bulk import. |
| `400` | `name the content type the entry belongs to` | The resolved-fields route without `schema`. |
| `400` | `the entry belongs to another content type` | `schema` names a content type other than the entry's. |
| `400` | A message naming the problem | Locale settings that break a rule above. |
| `402` | `cap_exceeded` | The write would add a locale past the free ceiling. |
| `404` | `content entry not found` | No entry has that id in this tenant. |
| `404` | `translation not found` | The entry has no translation in that locale. |
| `404` | `content not found` | Resolve of an entry that is not published or that no `@anonymous` read rule opens. |
| `409` | `translation already exists for this locale` | Use `PUT` to change it. |
| `503` | `localization unavailable` | The translations could not be read during a content read. |
| `503` | `content could not be read right now, try again later` | Resolve could not read the entry or the access rules. |

</details>

## Related

- [Data model](../concepts/data-model.md): content types and fields.
- [Content editing](../guides/user/content-editing.md): the **Translations** card in the
  console.
- [Flow definition format](../reference/flow-definition.md): every node, including
  `localization.resolve`.
