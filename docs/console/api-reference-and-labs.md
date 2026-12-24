---
title: API reference and API labs
description: Browse every route your engine serves, download its OpenAPI document and send real requests from the console as yourself.
sidebar:
  order: 21
covers:
  console: ["/admin/api-reference", "/admin/api-labs", "/admin/api-labs/graphql", "/admin/api-labs/grpc", "/admin/api-labs/streams"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Included free** on every install. The **GraphQL** tab needs a license with the `graphql`
> feature, the **gRPC** tab the `grpc` feature and the **Streams** tab the `realtime` feature.
> See [pricing](https://lyeve.com/pricing/).

**API reference** lists every route your engine serves, read from the engine's own OpenAPI
document. **API labs** sends a real request to one of those routes and shows the answer. Both
use your console session, so you need no key and no token.

Both screens sit under **Delivery** in the sidebar, after **API access**. An admin and a super
admin see them. Other roles do not.

Neither screen is a sandbox. A request goes to the engine you are signed in to, as you. A write
changes your data, and a delete removes it.

## API reference

**Delivery** > **API reference**. An admin or a super admin.

![The API reference screen on the Public API document. The search box holds /api/v1/content/{schema}, and the row GET /api/v1/content/{schema} is expanded. Its Gate line, the open Try it form with the path /api/v1/content/lab_city and Send, and the Parameters table show below it. The OpenAPI spec button is at the top right.](images/console-api-reference-and-labs-reference.png)

The screen shows one of the engine's two OpenAPI documents:

- **Public API** covers the Content API, sign-in and every route outside `/api/admin`. This is
  the document a site or an app calls.
- **Admin API** covers the `/api/admin` routes. Only a super admin sees this choice. An admin
  sees the public document only.

The rail on the left lists the groups of the shown document. A group that a feature adds sits
under **Plugins**, which stays shut until you open it. On a narrow window the rail is hidden.

Each group has a heading, a badge for its server (**Content API**, **Admin API** or **both
servers**) and a line on what it covers. Each row shows:

- the method, such as `GET`
- the path, such as `/api/v1/content/{schema}`
- a short summary
- the credential it takes: **Public**, **Bearer JWT**, **Session cookie** or **Bearer or
  cookie**

Select a row to expand it. The expanded row shows what the engine documents for the route:

- **Gate** says which credential and which roles the route takes.
- **Try it** sends the route from this page. See [Try a route](#try-a-route) below.
- **Required roles** lists the roles that may call it, when the route names any.
- **Parameters** is a table with **Name**, **In**, **Type**, **Required** and **Description**.
  A parameter that takes a fixed set of values lists the first few, with a button for the rest.
- **Request body** and **Response** show an example, when the document has one.
- **Request** is a curl line for the route. Paste it and fill in the placeholders.

If the console cannot read the engine's document, the screen says **Showing the built-in
catalog**. The list is then the copy built into the console, and it can miss a route. Reload the
page to read the engine's document again.

| Control | What it does | Who can use it |
|---|---|---|
| **OpenAPI spec** | Opens the shown document as OpenAPI 3.1 JSON in a new tab, where you can save it | An admin for **Public API**, a super admin for **Admin API** |
| **Public API**, **Admin API** | Switches between the two documents. The choice is in the address, so you can share a link to either | **Admin API**: a super admin |
| A group in the rail | Scrolls to that group | An admin or a super admin |
| **Plugins** | Opens or shuts the list of groups that features add. The label carries the number of groups | An admin or a super admin |
| **Search endpoints** | Shows only the routes whose path, summary or method holds the text | An admin or a super admin |
| A route row | Expands or collapses the route's details | An admin or a super admin |
| Copy button on a row | Copies the route's path | An admin or a super admin |
| **and *n* more**, **Show fewer** | Shows all of a parameter's allowed values, or the first few again | An admin or a super admin |
| Copy button on an example | Copies the example request body, the example response or the curl line | An admin or a super admin |
| **Try it** | Opens the form that sends the route. A write shows the badge **changes data** | An admin or a super admin |
| **Path** | The path to send. It starts as the route's template | An admin or a super admin |
| **I understand this POST changes data on this engine.** | Confirms one write. The method in the label matches the route | A super admin |
| **Body** | The JSON body of a write | A super admin |
| **Send** | Sends the request to this engine as you and shows the answer | Reads: an admin or a super admin. Writes: a super admin |

### Download the OpenAPI document

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **API reference**.
2. A super admin who wants the admin routes chooses **Admin API**.
3. Choose **OpenAPI spec**.

The document opens in a new tab as JSON. Save it from the browser. The public document's title
is `LyEve API`, and the admin document's title is `LyEve Admin API`.

</div>
<div data-path="api">

Send a `GET` with an admin's token in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

```bash
curl http://localhost:3001/api/admin/openapi/public.json \
  -H "Authorization: Bearer $TOKEN" -o lyeve-public.json
```

For the admin routes, a super admin asks for `/api/admin/openapi/admin.json`. The answer is
`200` with an OpenAPI 3.1 document. Without a token, the engine answers `401`.

</div>
</div>

Each document lists what this engine runs right now, so it changes when you turn a feature on or
off. [API endpoints](../reference/api-endpoints.md) describes the routes in prose.

### Try a route

**Try it** sends one route from the page that documents it.

1. Expand the route's row and choose **Try it**.
2. In **Path**, replace each placeholder in braces with a real value. For
   `/api/v1/content/{schema}`, write the name of one of your content types in place of
   `{schema}`. You can add a query string, such as `?limit=1`.
3. For a write, a super admin ticks the box that starts with **I understand**, and fills in
   **Body**.
4. Choose **Send**.

The answer appears under the form. It shows the status, the time in milliseconds, the content
type and the body. A JSON body is indented so you can read it, and a body over 64 KB is cut.
After the answer arrives, **Path** shows the route's template again.

The page refuses a request it cannot send as written, and says why:

- A path that still holds a placeholder: **Fill in {schema} before sending this.**
- A write sent without the box ticked: **POST changes data on this engine. Tick the box to send
  it.**

The box stays ticked after a write, so a second **Send** writes again. An admin sees no box and
no **Send** on a write. The form says **Only a super admin can send a POST from this page.**, and
the curl line under it is the whole request.

## API labs

**Delivery** > **API labs**. An admin or a super admin.

The labs send a real request and show the whole answer. Each lab is a tab:

- **REST** sends any route from the engine's API document.
- **GraphQL** sends a query or a mutation to the GraphQL API.
- **gRPC** runs one of the gRPC listener's JSON routes. Only a super admin sees this tab.
- **Streams** opens a realtime stream and shows each event that arrives.

Every tab opens with the same warning: **Every request goes to the engine you are signed in to,
as you. There is no sandbox, so a write changes data and a delete removes it.**

The labs add no permission of their own. The engine checks each request as it checks any request
you send. A request your role may not make answers `403`.

### REST tab

**Delivery** > **API labs** > **REST**. An admin or a super admin.

![The REST tab of API labs after a GET request. The heading reads GET /api/v1/content/{schema} with the badge Reads, changes nothing. Below it are the documented responses with an example body, the schema field holding lab_city, the limit field holding 2, the other query fields and Send. Response shows 200 OK, Documented: 200 OK, the response headers and a JSON body with two entries, Kyoto and Lisbon.](images/console-api-reference-and-labs-rest.png)

The tab lists the routes in the engine's document. A super admin gets every route. An admin
gets the routes outside `/api/admin` and the admin routes their role may call. The list shows
the first 200 matches, so narrow the search to reach the rest.

To send a request:

1. In **Search endpoints**, type part of a path, a method or a summary, such as
   `/api/v1/content/{schema}`.
2. Choose **Select** on the route's row. The button then reads **Selected**.
3. Read the section that opens under the list. Its heading is the method and path. A badge
   shows what the route does: **Reads, changes nothing**, **Writes to this engine** or **Deletes
   from this engine**. **Responses** lists the statuses the route documents, with an example
   body when there is one.
4. Fill each field whose label ends in **(in the path)**, such as **schema (in the path)**.
   These fields are required.
5. Fill any field whose label ends in **(query)**, such as **limit (query)**. Leave a field
   empty to leave it out.
6. For a route that is not a `GET`, check **Request body**. It starts with the example body
   from the document, when there is one. Leave it empty to send no body.
7. Choose **Send**.

A `GET` goes out at once. Any other method asks first. For a `POST`, `PUT` or `PATCH` the dialog
reads, for example, **Send POST /api/v1/content/{schema}?** and **This will write to the engine
you are signed in to, as you. This is not a test run.** For a `DELETE` it says **delete from**.
Choose **Send it** to send, or **Cancel** to send nothing.

**Response** then shows the answer:

- the status, such as **200 OK**, with the method, the path that was sent and the time
- **Documented: 200 OK** when the route lists that status, or a warning when it does not
- a hint for a status with one common cause, listed below
- a few response headers, such as `content-type`, `cache-control` and `x-request-id`
- **JSON** or **Not JSON**, then the body

![The content list route is found and selected in API labs, lab_city and a limit of 2 are filled in, and Send shows the two entries.](./media/api-reference-and-labs-rest.mp4)

For example, `GET /api/v1/content/lab_city?limit=2` on a content type named `lab_city` answered
**200 OK** with a list of two entries. Each entry carries its `id` (shortened here), its fields
under `data`, and its `created_at` and `updated_at`:

```json
[
  {
    "id": "4424b20d-...",
    "data": { "country": "Japan", "name": "Kyoto" },
    "created_at": "2026-12-21T18:20:16.557378Z",
    "updated_at": "2026-12-21T18:20:16.557378Z"
  },
  {
    "id": "d0338943-...",
    "data": { "country": "Portugal", "name": "Lisbon" },
    "created_at": "2026-12-21T18:20:16.546903Z",
    "updated_at": "2026-12-21T18:20:16.546903Z"
  }
]
```

The hints name the usual cause of a status:

| Status | What the hint says |
|---|---|
| `401` | Your session ended. Sign in again |
| `402` | Your license does not include this route. Changing the request does not help |
| `403` | You are signed in, but your role cannot call this route |
| `404` | The route or the record does not exist. A path value that matches nothing returns this |
| `409` | The change is not allowed from the current state |
| `422` | The body failed validation. The response says which field |
| `429` | A rate limit was reached. The `Retry-After` header says when to try again |
| `503` | The database or a replica is unavailable. Send the request again later |

The lab refuses a request it cannot send, and says why above the tabs:

- A body over 256 KB. Upload files from the media screens instead.
- A body that is not valid JSON: **Fix the JSON in the body**, followed by what is wrong.
- A request with no answer after 20 seconds: **The request timed out after 20 seconds.**

| Control | What it does | Who can use it |
|---|---|---|
| **REST**, **GraphQL**, **gRPC**, **Streams** | Switch between the labs | **gRPC**: a super admin |
| **Search endpoints** | Narrows the route list. Its placeholder says how many routes the list holds | An admin or a super admin |
| **Select** | Chooses the route to send. The chosen row reads **Selected** | An admin or a super admin |
| ***name* (in the path)** | Fills one placeholder of the path. Required | An admin or a super admin |
| ***name* (query)** | Fills one query parameter. Its hint is the parameter's description | An admin or a super admin |
| **Request body** | The JSON body of a route that is not a `GET`, at most 256 KB | An admin or a super admin |
| **Send** | Sends the request. A write first asks for **Send it** | Whatever the engine lets your role do |
| **Copy the response** | Copies the response body | An admin or a super admin |

A call from outside the console needs a token or an API key, as
[API access and credentials](api-access-and-credentials.md) shows. To send the same request with
curl, copy the **Request** line from the route's row in **API reference**.

### GraphQL tab

**Delivery** > **API labs** > **GraphQL**. An admin or a super admin, with the `graphql` feature.

![The GraphQL tab of API labs after a query. Query or mutation holds the query CityByCountry with a $country variable, Variables holds {"country": "Japan"}, and Response shows 200 OK with one lab_city entry, Kyoto.](images/console-api-reference-and-labs-graphql.png)

The tab sends a `POST` to `/api/v1/graphql`. The schema is built from your content types, so its
fields match the ones you made in the schema builder.

1. Write a query or a mutation in **Query or mutation**. The box starts with an empty `query`.
2. To pass values, declare them in the query and enter a JSON object in **Variables**, such as
   `{"country": "Japan"}`. Anything other than an object is refused with **Variables are a JSON
   object**.
3. Choose **Send**.

A query runs at once. A mutation shows the badge **This document mutates** beside **Send**, and
asks **Send this mutation?** before it runs. Choose **Send it**. Afterward the tab says **That
was a mutation, so its changes are already applied.**

GraphQL reports a failure inside a `200` answer. When the body holds an `errors` array, the tab
warns you to check the body, not the status.

| Control | What it does | Who can use it |
|---|---|---|
| **Query or mutation** | The GraphQL document to send. Required, at most 256 KB | An admin or a super admin |
| **Variables** | A JSON object of variables, or empty | An admin or a super admin |
| **Send** | Sends the document. A mutation first asks for **Send it** | An admin or a super admin |

[GraphQL API](../features/graphql-api.md#try-it) walks a mutation, a filter and a variable from
this tab.

### gRPC tab

**Delivery** > **API labs** > **gRPC**. A super admin, with the `grpc` feature. Any other role
gets **Only a super admin can open this page.**

The tab runs one of the JSON routes that the gRPC listener serves, with your token. The listener
checks the token as it does for any caller.

1. Choose a route in **Transcoded route**, such as `GET /api/content/{schema}`.
2. Fill the field for each placeholder of the route. Each one shows **Required**.
3. For a `POST` or `PUT` route, enter the JSON body in **Body**.
4. Choose **Run**.

A read runs at once. A `POST`, `PUT` or `DELETE` asks **Run this call?** first. Choose **Run
it**. The answer shows the status, the path and the body. For `GET /api/content/lab_city`, the
body listed the entries under `items`.

When the listener is turned off, the tab says its listener is not running and offers no route.

| Control | What it does | Who can use it |
|---|---|---|
| **Transcoded route** | Chooses a route the listener serves. You can type to search | A super admin |
| A field per placeholder | Fills one placeholder of the chosen route | A super admin |
| **Body** | The JSON body of a `POST` or `PUT` route, at most 256 KB | A super admin |
| **Run** | Runs the call. A write first asks for **Run it** | A super admin |
| Copy button beside **Run** | Copies the chosen route | A super admin |

[gRPC API](../features/grpc-api.md#try-it) covers the listener and its routes.

### Streams tab

**Delivery** > **API labs** > **Streams**. An admin or a super admin, with the `realtime`
feature.

The tab subscribes to realtime events as a client would. Events from other engine nodes arrive
here too.

1. Choose a **Transport**: **Server-sent events** or **WebSocket**.
2. In **Topics**, enter up to 20 topics separated by commas, such as `content:post`. Leave it
   empty for every topic.
3. Choose **Connect**. The badge beside it changes from **idle** to **open**.

Each event appears under **What arrives** with its time, topic, id and payload. Until one
arrives, the tab says **No events yet.** If the engine refuses the stream, the tab says **The
stream was refused.**

| Control | What it does | Who can use it |
|---|---|---|
| **Transport** | Chooses Server-sent events or WebSocket | An admin or a super admin |
| **Topics** | Up to 20 topics separated by commas. Empty means every topic | An admin or a super admin |
| **Copy the stream URL** | Copies the address shown in **Stream URL** | An admin or a super admin |
| **Connect**, **Disconnect** | Opens or closes the stream | An admin or a super admin |
| **Clear** | Empties the **What arrives** table. It shows once an event has arrived | An admin or a super admin |

[Realtime](../features/realtime.md#try-it) lists the topics and walks a stream from this tab.
