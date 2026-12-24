---
title: Schema builder
description: Every control of the console's Schema builder, what it does and who can use it, from the content type list to the History tab and the canvas.
sidebar:
  order: 8
covers:
  console: ["/admin/schema"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

The **Schema builder** is where you define content types: their names, their fields, their
relations and where the engine serves them. It sits in the sidebar between **Content** and
**Flows**. This page lists what each control on it does. The tasks themselves are walked in
[Schema changes](../features/schema-changes.md) and
[Your first content type](../getting-started/first-content-type.md).

The Schema builder is included free on every install. Two parts need a license with the
`schema-pro` feature: the **Canvas** view and saving presets of your own.

## Who can read and who can change

Every signed-in role can open the Schema builder and read every definition. Changing one
takes an admin or a super admin.

| Role | What the screen offers |
|---|---|
| Viewer, editor or a custom role | The list and the **Definition** and **API** tabs, read only. A notice says "Only an admin or a super admin can change content types." |
| Admin | Everything on the page except the **History** tab and **Import**. |
| Super admin | Everything, including the **History** tab, **Apply** and **Import**. |

The engine checks the same roles, so a script with a lower role gets a refusal too.

## The list and the toolbar

**Schema builder** in the sidebar. Any role can open it.

![The Schema builder with Post open in the list view: the content type list on the left, the toolbar with List, Canvas, New content type, Presets, the more menu, Undo, Redo, Preview DDL, Delete and Save, Table settings open with Transports and Public delivery, and the field rows with their Req, Idx, i18n, Private, No AI and Read-only boxes.](images/console-schema-builder-list.png)

The list on the left holds every content type. Each row shows the display name, the number
of fields, the table name, the number of relations and the number of rows. The row count
arrives a moment after the page. A count that could not be read, or one for a content type
your role cannot read, is left out rather than shown as 0.

The toolbar names the open content type and its state. **Saved** means the screen matches
what the engine holds. **Unsaved changes** means you edited it, and **Not saved yet** marks a
new content type. A problem that blocks the save shows beside it as a count, such as **2 problems**.
Choosing the count opens the list **Fix these before saving**, and choosing a problem moves
you to its field.

| Control | What it does | Who can use it |
|---|---|---|
| **Filter content types** | Narrows the list as you type. It appears once there are two content types. | Everyone |
| A content type in the list | Opens it in the editor. With unsaved edits, the console first asks to **Discard** them. | Everyone |
| **Lock Content types width**, **Collapse Content types** | Keep the list at its width, or fold it away. Drag its edge to resize it. | Everyone |
| **List**, **Canvas** | Switch between the list editor and the diagram. See [Canvas view](#canvas-view). | Everyone. **Canvas** needs `schema-pro`. |
| **New content type** | Opens an empty definition to fill in. | Admin, super admin |
| **Presets** | Opens **Use a preset**. See [Use a preset](#use-a-preset). | Admin, super admin |
| **Import and export** (the more menu) | Holds **Export as YAML**, **Export as JSON** and **Import**. | Admin, super admin |
| **Export as YAML**, **Export as JSON** | Downloads every definition as `lyeve-schemas.yaml` or `lyeve-schemas.json`. | Admin, super admin |
| **Import** | Opens **Import content types**. See [Import content types](#import-content-types). | Super admin |
| **Undo**, **Redo** | Step through your unsaved edits. Outside a text box, Ctrl+Z undoes, and Ctrl+Shift+Z or Ctrl+Y redoes. An undo back to the saved definition reads **Saved** again. | Admin, super admin |
| **Preview DDL** | Shows the database statements a save would run, and runs nothing. See [Preview DDL](#preview-ddl). | Admin, super admin |
| **Delete content type** (trash icon) | Asks first, then deletes the definition, its table and every row in it. When the table holds rows, the question names how many. | Admin, super admin |
| **Save** | Saves the definition, also with Ctrl+S. It stays off while nothing changed or a problem is listed. | Admin, super admin |

Leaving the page with unsaved edits asks the same **Discard** question.

To save, delete or check a change before it runs, see
[Save a change](../features/schema-changes.md#save-a-change) and
[Delete a content type](../features/schema-changes.md#delete-a-content-type).

## Definition tab

The **Definition** tab holds the names, the table settings, the fields and the indexes. A
viewer or an editor sees every control here, but none of them takes input.

### Names

| Control | What it does | Who can use it |
|---|---|---|
| **Display name** | The name editors read in the console. | Admin, super admin |
| **Machine name** | The table name and the API path. Letters, digits and underscores. A new content type shows the path it will answer on, such as `/api/v1/content/shelf_note`. Once saved, the box is read only. | Admin, super admin |
| **Rename** | Opens the **Rename** dialog. It is off while you have unsaved edits, so save or undo first. | Admin, super admin |

### Table settings

**Table settings** folds open. It is open for a new content type and folded for a saved one.

| Control | What it does | Who can use it |
|---|---|---|
| **created_at**, **updated_at**, **soft_delete** | Add the system columns the engine sets by itself. **soft_delete** adds `deleted_at`, set when an entry is set aside. | Admin, super admin |
| **Draft and publish** | Lets entries be saved as drafts, and serves only published ones. Turned on for a saved type, the entries it holds stay published. Once saved on, it cannot be turned off here. | Admin, super admin |
| **localization** | Shows only on an older type that carries it, checked and locked. It is not used. Translations are stored per entry and locale. | Nobody |
| **REST**, **GraphQL**, **gRPC** | Each one is **Read and write**, **Read only**, **Write only** or **Not served**. A new content type is read and write on all three. | Admin, super admin |
| **Serve on public delivery** | Lets anyone read the published entries without a token, and lets a CDN cache them. Fields marked **Private** are left out. | Admin, super admin |

A type with **Serve on public delivery** on and no **Draft and publish** shows a warning,
because public delivery then serves every entry. See
[Content delivery](../features/content-delivery.md#mark-a-content-type).

### Fields

Each field is a row. The system fields, such as `id` and the timestamps, are listed locked.
The headings over the boxes read **Req**, **Idx**, **i18n**, **Private**, **No AI** and
**Read-only**. Under each row, a line says what its type holds, such as "Plain text of any
length."

| Control | What it does | Who can use it |
|---|---|---|
| Drag handle | Moves the field up or down in the list. | Admin, super admin |
| **Field name** | The column and the key in the API. Renaming a saved field moves its data with it. | Admin, super admin |
| **Type** | The field type, searchable. The types are explained in [the data model](../concepts/data-model.md#fields). | Admin, super admin |
| **Required** (Req) | Refuses an entry without a value. Off for a relation whose key is stored elsewhere. | Admin, super admin |
| **Indexed** (Idx) | Adds a database index on the column. Off for a json field and for a relation. | Admin, super admin |
| **Translated per locale** (i18n) | Stores a value per language. Off for a type that is the same in every language, and for a unique field. | Admin, super admin |
| **Private** | Leaves the field out of public delivery. | Admin, super admin |
| **No AI** | Keeps the assistant from reading or filling the field. See [Keep a field from the assistant](../features/ai-assistant.md#keep-a-field-from-the-assistant). | Admin, super admin |
| **Read-only** | Sets the value when the entry is created and refuses a change after. A relation cannot be read only. See [read-only fields](../concepts/data-model.md#read-only-fields). | Admin, super admin |
| **Help text** (the arrow at the row's end) | Opens a band with **Help text**, up to 500 characters, shown under the field to editors and followed by the assistant. | Admin, super admin |
| **Options** | In the same band, on a text field only. The values the field accepts, one a line. Empty accepts any text. See [choices](../concepts/data-model.md#choices). | Admin, super admin |
| **Remove field** (trash icon) | Takes the field out of the definition. On a saved type, the column and its data stay until a super admin applies the removal. | Admin, super admin |
| **Add field**, **Add relation** | Add an empty field, or a field typed `relation`. | Admin, super admin |

Some types open a band of their own under the row:

| Control | Shows on | What it does |
|---|---|---|
| **Precision** | decimal | The most digits a value can have, from 1 to 38. |
| **Scale** | decimal | How many of those digits come after the decimal point, from 0 up to the lower of the precision and 30. |
| **Built from** | slug | The text, email or url field a new entry's slug is made from when it is saved without one. See [slugs](../concepts/data-model.md#slugs). |
| **Repeatable**, **Add field to** | json | Describe the object the value holds, and whether it is a list. See [structured json fields](../concepts/data-model.md#structured-json-fields). |
| **Relation** | relation | The kind: **Belongs to one**, **Has one**, **Has many** or **Has and belongs to many**. |
| **Target content type** | relation | The content type the relation points at. |
| **Key field** | an inverse relation | The field on the target whose value links each entry back here. It shows when the target has two fields that point back. |

Once a relation has a target, its band lists the cardinality, where the key is stored and
what saving creates. **How relations work**, under the fields, compares the four kinds in a
table. A relation is explained in full in [the data model](../concepts/data-model.md#relations).

### Indexes

**Indexes** speeds up queries that filter on two or more fields together. See
[indexes over several fields](../concepts/data-model.md#indexes-over-several-fields).

| Control | What it does | Who can use it |
|---|---|---|
| **Add index** | Adds an empty index. It needs at least two fields. | Admin, super admin |
| **Add a field** | Adds a field to the end of the index. Drag the fields to change their order. | Admin, super admin |
| **Unique** | Refuses two entries with the same values in every field of the index. | Admin, super admin |
| **Remove index**, remove a field | Take the index, or one of its fields, away. | Admin, super admin |

## API tab

A saved content type has an **API** tab. It lists every route that reads or writes its
entries, with the method, the path and what the route does.

![The API tab of Post: eight routes from GET /api/v1/content/post to the revisions route, each with a curl button.](images/console-schema-builder-api.png)

| Control | What it does | Who can use it |
|---|---|---|
| **curl** | Copies a curl command for that route, addressed to this instance. It sends your key from `$LYEVE_API_KEY`, and a create or an update carries a sample body. | Everyone |
| **Permissions** | Opens **Permissions**, where an editor key gets its access rule. | Super admin |
| **API reference** | Opens the console's reference of every parameter. | Admin, super admin |

The tab says what each route needs. Reads take an API key in the `X-API-Key` header. Writes
take a key with the editor, admin or super admin role. See [API keys](../features/api-keys.md).

## History tab

A super admin sees a **History** tab on a saved content type. It lists every statement a save
ran against the table, newest first, and the removals a save queued instead of running. The
number beside the tab counts the queued ones. While a removal is queued, the console's header
shows a pending migration.

![The History tab of shelf_note: a 1 queued change notice with the Apply button, a Queued drop column row, and Applied rows under it.](images/console-schema-builder-history.png)

Each row carries a badge: **Applied**, **Queued**, **Failed** or **Canceled**. It also shows
the version, the time, the tenant and who applied it.

| Control | What it does | Who can use it |
|---|---|---|
| **Apply** | Asks first, then runs every queued change for this table. The question names the row count, and warns that a dropped column is gone for every tenant that defines the type. | Super admin |
| **SQL** | Folds open the statement, and under **Undo** the statement that reverses it, where there is one. | Super admin |
| **Try again** | Reads the history again after a failed read. | Super admin |

A queued change whose column a definition uses again is canceled instead of run. See
[Apply removals](../features/schema-changes.md#apply-removals).

## Dialogs and drawers

### Preview DDL

**Preview DDL** opens a dialog with each statement numbered, as the engine would run it. A
statement that drops data carries a **Queued** badge: saving queues it, and only a super admin
runs it from **History**. **Down SQL** folds open the statement that reverses one. **Close**
shuts the dialog. A definition that matches its table reads "No DDL changes. The table
already matches this definition."

A save that renames, retypes or removes a column asks first. The dialog **This save changes
columns that hold data** names each change, the row count, and the statements, with
**Cancel** and **Save**. See [Preview a change](../features/schema-changes.md#preview-a-change).

### Rename

![The Rename shelf_note dialog: the New machine name box and its hint, with Cancel and Rename.](images/console-schema-builder-rename.png)

| Control | What it does | Who can use it |
|---|---|---|
| **New machine name** | The new table name and API path. "Renames the table and the API path. Every row moves with them." | Admin, super admin |
| **Rename** | Renames the content type. It stays off until the name differs. | Admin, super admin |
| **Cancel** | Closes the dialog. | Admin, super admin |

See [Rename a content type or a field](../features/schema-changes.md#rename-a-content-type-or-a-field).

### Use a preset

**Presets** opens **Use a preset**. A preset creates a set of content types with their fields
and relations, and after that each one is an ordinary content type.

| Control | What it does | Who can use it |
|---|---|---|
| **Create** on a preset card | Creates the content types the card lists. | Admin, super admin |
| **Preset file**, **Or paste the preset**, **Import** | Apply a JSON or YAML preset document once, up to 1 MB, without saving it. Choose a file or paste the document. A chosen file wins over a paste. | Admin, super admin |
| **Save a preset from a URL or a file** | Folds open **URL**, **Or a file** and **Or paste the document**, and **Save** keeps the preset beside the built-in ones. A private or loopback address is refused. | Admin, super admin, with `schema-pro` |
| **Delete the preset** (on a saved preset) | Asks first, then deletes the saved preset. Content types it created stay. | Admin, super admin |

When **Import** finds neither a file nor a paste, the drawer says **Paste a preset or choose a
file.** A document the engine refuses shows its reason under the field it came from, such as
**neither JSON nor YAML** under **Or paste the preset**. When the engine takes the document,
the drawer says **Content types created.** and the new content types join the list.

Without `schema-pro`, the save section is replaced by a note, and the built-in presets stay.
See [Schema presets](../reference/schema-presets.md).

### Import content types

**Import and export** > **Import** opens **Import content types**. Import runs in two steps:
**Check** shows the plan, and **Import** runs it.

| Control | What it does | Who can use it |
|---|---|---|
| **Where the definitions come from** | The format: a LyEve export, JSON Schema, OpenAPI or Swagger components, Strapi, Contentful, or a WordPress ACF field group export. | Super admin |
| **Definition file** | The file to read, up to 4 MB. | Super admin |
| **Or paste the definitions** | Takes the document as text instead. | Super admin |
| **Check** | Shows **What importing does**: each content type it creates or changes, and the statements it runs. Nothing changes yet. | Super admin |
| **Import** | Runs the plan. It appears once **Check** found changes and nothing blocks them. | Super admin |

A content type that points at one the file and the instance both lack blocks the import. See
[Import](../reference/content-type-portability.md#import).

## Canvas view

**Canvas** draws each content type as a box and each relation as a line between two boxes.
Picking a box opens the same editor beside the diagram. The canvas needs a license with the
`schema-pro` feature. Without it, choosing **Canvas** shows a **Schema canvas** notice and
the list editor works as before. A viewer or an editor sees a notice too, because only an
admin reads the layout.

| Control | What it does | Who can use it |
|---|---|---|
| A box | Opens its content type. Drag it by its title to move it. | Admin, super admin |
| **Add field** on a box | Opens the content type with a new field. | Admin, super admin |
| The link icon on a box | Drag it to another box to start a relation between the two. | Admin, super admin |
| **Arrange** | Puts every box back in the automatic layout and saves it. | Admin, super admin |
| **Key** | Shows what the marks on the boxes and lines mean. | Admin, super admin |
| Zoom controls and map | Zoom, fit the diagram and move around it. | Admin, super admin |

The layout saves a moment after a move, and every admin of the tenant opens the same
diagram. See [Work on the schema canvas](../features/schema-changes.md#work-on-the-schema-canvas).
