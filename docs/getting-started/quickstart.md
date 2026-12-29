---
title: Quickstart
description: "Start LyEve on Docker, create the first administrator and get a token. Write and read your first entry in about ten minutes."
sidebar:
  order: 4
covers:
  console: ["/admin/content/[schema]", "/admin/schema"]
  api: ["GET /api/admin/setup", "GET /api/v1/content/{schema}", "POST /api/admin/auth/login", "POST /api/admin/schemas", "POST /api/admin/setup", "POST /api/v1/content/{schema}"]
verified:
  engine: v0.69.2
  console: v0.36.0
---

This is the shortest path from nothing to your first entry. You start a database and the
engine on Docker, then take each step in LyEve Console or with `curl`. You need Docker,
`curl` and `openssl`. The console steps also need the Docker Compose plugin and port 8080 free.

The engine serves two APIs:

- The **Admin API**, on port 3001, manages the install: accounts, settings and content types.
- The **Content API**, on port 3002, reads and writes entries.

[Core concepts](../concepts/index.md#the-two-apis) explains the split. The API steps call both
ports directly. The console steps need the console running beside the engine.
[Run the engine and the console together](engine-and-console.md) starts both with one Compose
file. You then open the console at `http://localhost:8080`.

## 0. Start a database and the engine

If you already started an engine by following [Installation](installation.md), skip to
step 1. For the console steps, start both with
[Run the engine and the console together](engine-and-console.md) instead, then skip to step 1.

```bash
docker network create lyeve

docker run -d --name lyeve-postgres --network lyeve \
  -e POSTGRES_USER=lyeve -e POSTGRES_PASSWORD=lyeve -e POSTGRES_DB=lyeve \
  postgres:16-alpine

until docker exec lyeve-postgres pg_isready -h 127.0.0.1 -U lyeve -q; do sleep 1; done

docker run -d --name lyeve-engine --network lyeve \
  -e APP_ENV=development \
  -e DATABASE_URL="postgres://lyeve:lyeve@lyeve-postgres:5432/lyeve?sslmode=disable" \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -e ENCRYPTION_KEY="$(openssl rand -hex 32)" \
  -p 3001:3001 -p 3002:3002 \
  ghcr.io/lyeve-labs/lyeve-core:latest
```

Each command does one thing:

1. `docker network create` makes a private network, so the engine reaches the database by
   its container name, `lyeve-postgres`.
2. The first `docker run` starts PostgreSQL 16 with a user, password and database all named
   `lyeve`.
3. The `until` line waits for PostgreSQL to accept connections. The engine stops at once if
   the database is not there when it starts.
4. The second `docker run` starts the engine and publishes both API ports.

Each `docker run` prints the id of the container it started. The engine settings mean this:

| Setting | What it does |
|---|---|
| `APP_ENV=development` | Relaxes the checks a production install must pass, for a local try |
| `DATABASE_URL` | Where the database is. `sslmode=disable` is fine here, because both containers share a private network |
| `JWT_SECRET` | A random secret the engine requires at start |
| `ENCRYPTION_KEY` | A random key that encrypts stored secrets. It must differ from `JWT_SECRET` |

The `latest` tag is the newest release. If you pulled it before, run
`docker pull ghcr.io/lyeve-labs/lyeve-core:latest` first, because `docker run` reuses the
copy you already have.

## 1. Check that the engine is up

The first start creates the database tables, so give it a few seconds.

<div class="paths">
<div data-path="console">

1. Open `http://localhost:8080`, the address of the stack from
   [Run the engine and the console together](engine-and-console.md). The engine from step 0
   on this page runs no console.
2. A new install sends you to the **Set up LyEve** page. It asks for the setup token and the
   first administrator's email address and password.

If the page shows **Waiting for the engine**, the engine is still starting. The page
continues on its own once the engine answers.

</div>
<div data-path="api">

Ask the Admin API whether setup is still open:

```bash
curl http://localhost:3001/api/admin/setup
```

```json
{"setup_required":true,"token_source":"log"}
```

If `curl` cannot connect yet, try again in a few seconds. The two fields mean this:

- `setup_required` is `true` until the first administrator exists. Then it is `false`.
- `token_source` says where to find the setup token for step 2. It is `log` when the engine
  printed one, and `env` when you set `LYEVE_SETUP_TOKEN`.

</div>
</div>

## 2. Create the first administrator

The setup token is a one-time password for creating the first account. It stops anyone else
who can reach the port from claiming the install before you do.

While no account exists, the engine writes the token to its standard error, outside its log.
Read it from the container's output:

```bash
docker logs lyeve-engine 2>&1 | grep setup_token
```

```text
setup_token=7e07d3ebecbed3d783fe87630c6ea5b3869891767e77983b
```

Copy the value after `setup_token=`. You can choose the token yourself instead: start the
engine with `-e LYEVE_SETUP_TOKEN="$(openssl rand -hex 24)"`, a value of 16 characters or
more. Do that whenever more than one engine replica can answer. Each replica prints a token
of its own, and setup reaches whichever one the load balancer picks.

The password has to meet the default policy:

- at least 12 characters
- an upper-case letter, a lower-case letter and a digit
- not on the list of common passwords

<div class="paths">
<div data-path="console">

1. On the **Set up LyEve** page, paste the token into **Setup token**. With the Compose file
   from [Run the engine and the console together](engine-and-console.md), the token is the
   `SETUP_TOKEN` line of its `.env` file. The Compose file passes it to the engine as
   `LYEVE_SETUP_TOKEN`.
2. Enter your email address in **Email**.
3. Enter the password in **Password**, and again in **Confirm password**.
4. Choose **Create super admin account**.

The console signs you in and opens the **Dashboard**. On a new install it shows
**No content types yet**. The account holds the `super_admin` role, which may do everything.

</div>
<div data-path="api">

Send your email address, a password and the token from standard error:

```bash
curl -X POST http://localhost:3001/api/admin/setup \
  -H "Content-Type: application/json" \
  -d '{
        "email": "you@example.com",
        "password": "Quickstart-Demo-2026",
        "setup_token": "<the token from standard error>"
      }'
```

A success answers `201` with the new account under `user` and a sign-in `token` (shortened
here):

```json
{
  "token": "eyJhbGciOiJFZERTQSIsImtpZCI6IlItSEYxV2t6d0xVIiwidHlwIjoiSldUIn0.eyJzdWIiOiIzYjEwYTczNi03NWNh.xiovEEgaL2Mmt2TXT2s24xWgeu5D7D9K",
  "user": {
    "created_at": "2026-12-17T14:47:21.419433Z",
    "disabled": false,
    "email": "you@example.com",
    "id": "3b10a736-75ca-4602-8801-12ad7d93a912",
    "roles": ["super_admin"],
    "tenant_id": "",
    "tenant_local": false
  }
}
```

The answer also carries a `csrf_token`, which only a browser needs. The account holds the
`super_admin` role, which may do everything.

Setup can also refuse:

| Status | When |
|---|---|
| `401` | The token is wrong or missing. Once the account exists the token stops working, so a second setup call also answers `401` |
| `409` | The account already exists and the engine restarted with `LYEVE_SETUP_TOKEN` still set |
| `422` | The address is not one plain email address, for example because it carries a display name or a space. The `code` is `VALIDATION_EMAIL` |
| `422` | The password breaks the policy. The `error` field names the rule, such as `Password must be at least 12 characters.` |

</div>
</div>

## 3. Sign in

<div class="paths">
<div data-path="console">

Setup already signed you in. Next time, open the console's address, enter your email address
and password, and choose **Sign in**.

</div>
<div data-path="api">

Sign in with the email address and password from step 2:

```bash
curl -X POST http://localhost:3001/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{
        "email": "you@example.com",
        "password": "Quickstart-Demo-2026"
      }'
```

The answer holds a `token` and the same `user` object as setup (both shortened here):

```json
{
  "token": "eyJhbGciOiJFZERTQSIsImtpZCI6IlItSEYxV2t6d0xVIiwidHlwIjoiSldUIn0.eyJzdWIiOiIzYjEwYTczNi03NWNh.XDGVOPjJhPwkKbaurhqMB28okPQZP_vp",
  "user": {
    "email": "you@example.com",
    "id": "3b10a736-75ca-4602-8801-12ad7d93a912",
    "roles": ["super_admin"]
  }
}
```

It also carries a `refresh_token` and a `csrf_token`. The `token` is a bearer token: you send
it in an `Authorization: Bearer` header, and both APIs accept it. Keep it in a variable:

```bash
export TOKEN="<the token from the login answer>"
```

A token expires after 15 minutes by default (`JWT_EXPIRY_SECS`). Sign in again when a call
answers `401`. An account with two-factor sign-in gets `"mfa_required": true` and a
`challenge_token` instead of a `token`. It finishes signing in as
[Multi-factor authentication](../features/multi-factor-auth.md) describes.

</div>
</div>

A script or a CI job needs a credential of its own, not your login. Give it an
[API key](../features/api-keys.md) for the Content API, or an
[admin token](../how-to/admin-tokens.md) for the Admin API.

## 4. Define a content type

A content type describes one kind of content, such as a blog post. It has a machine name and
a list of fields, and each field has a name and a type. The machine name is the name the
APIs use, and it becomes part of the content's address: `/api/v1/content/post`.

<div class="paths">
<div data-path="console">

1. Open **Schema builder** in the menu and choose **New content type** in the toolbar.
2. Enter `Post` in **Display name**, the name people see. Enter `post` in **Machine name**.
3. Choose **Add field**. Type `title` in the new row, keep the type `text` and tick the box
   under **Req**, which makes the field required.
4. Choose **Add field** again. Type `body` and pick the type `rich_text`, which holds
   formatted text.
5. Choose **Save** in the toolbar.

A **Saved** badge appears beside the name, and the list on the left shows **Post**. The type
also has an `id` field the engine adds to every content type.

![The schema builder with Post open after saving: the Saved badge in the toolbar, the id field the engine adds, title of type text with Req ticked, and body of type rich_text.](images/quickstart-post-type.png)

</div>
<div data-path="api">

Send the machine name and the fields to the Admin API. The key for a field's type is
`field_type`:

```bash
curl -X POST http://localhost:3001/api/admin/schemas \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "post",
        "fields": [
          { "name": "title", "field_type": "text", "required": true },
          { "name": "body", "field_type": "rich_text" }
        ]
      }'
```

The answer is `200` with the stored definition:

```json
{
  "name": "post",
  "display_name": "",
  "fields": [
    {"name": "id", "field_type": "uid", "required": true, "unique": true, "indexed": true, "system": true},
    {"name": "title", "field_type": "text", "required": true, "unique": false, "indexed": false},
    {"name": "body", "field_type": "rich_text", "required": false, "unique": false, "indexed": false}
  ],
  "version": "2ff1988d1852b0aa02fa8132575e00d3",
  "format_version": 1
}
```

The engine added the `id` field, which holds each entry's generated id. `display_name` is
empty because the request sent none. `version` changes each time the definition changes.
`format_version` names the layout the definition is written in, and every answer gives `1`.

A field without `field_type` answers `422`, and the error lists the allowed types. A
misspelled key, such as `type`, answers `400` with `invalid JSON`.

</div>
</div>

![A Post content type is built with a required title and a rich text body, and Save shows the Saved badge.](./media/quickstart-define-post.mp4)

The content type is ready to use as soon as it is saved.
[The data model](../concepts/data-model.md) lists every field type.

## 5. Create an entry

An entry is one item of a content type, such as one blog post.

<div class="paths">
<div data-path="console">

1. Open **Content** in the menu. With only one content type, it opens **Post** straight away.
2. Choose **New entry**.
3. Enter a **Title**, such as `Hello, LyEve`, and some text in **Body**.
4. Choose **Create**.

The console returns to the **Post** list, and the new entry is in it.

</div>
<div data-path="api">

Entries are written through the Content API, on port 3002. The field values go under `data`:

```bash
curl -X POST http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "data": {
          "title": "Hello, LyEve",
          "body": "First post through the Content API."
        }
      }'
```

The answer is `201` with the new entry:

```json
{
  "id": "504b0a4a-27e0-4547-a72d-31607134fda2",
  "data": {
    "body": "<p>First post through the Content API.</p>",
    "id": "504b0a4a-27e0-4547-a72d-31607134fda2",
    "title": "Hello, LyEve"
  },
  "created_at": "2026-12-17T14:47:21.577827Z",
  "updated_at": "2026-12-17T14:47:21.577827Z"
}
```

The `id` is the entry's generated id, which you use to read or change it later. A
`rich_text` field stores HTML, so the plain text you sent comes back as a paragraph.

</div>
</div>

![Content opens Post, a new entry titled Hello, LyEve is written, and after Create it shows in the list.](./media/quickstart-create-entry.mp4)

## 6. Read it back

<div class="paths">
<div data-path="console">

**Content > Post** lists each entry by its title, with **Body** and **Created** columns.
Choose an entry to open it in the editor. A site or an app reads the same entries over the
Content API, as the other tab shows.

![The Post entry list with one entry, Hello, LyEve, and its Body and Created columns.](images/quickstart-post-entries.png)

</div>
<div data-path="api">

```bash
curl http://localhost:3002/api/v1/content/post \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a JSON array with one item per entry of `post`:

```json
[{"id":"504b0a4a-27e0-4547-a72d-31607134fda2","data":{"body":"<p>First post through the Content API.</p>","title":"Hello, LyEve"},"created_at":"2026-12-17T14:47:21.577827Z","updated_at":"2026-12-17T14:47:21.577827Z"}]
```

Without the `Authorization` header the same call answers `401`.

</div>
</div>

## Next

- [Your first content type](first-content-type.md): grow `post` into a blog with authors,
  drafts and publishing.
- [Installation](installation.md#run-the-console): run the console beside the
  engine.
- [Run the engine and the console together](engine-and-console.md): the same steps in the
  console, with a Compose file that starts everything.
- [Developer guide](../guides/developer/index.md): API keys, the client libraries and
  webhooks.
- [API endpoints](../reference/api-endpoints.md): every route on both APIs.
