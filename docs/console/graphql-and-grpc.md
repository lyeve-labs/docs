---
title: GraphQL and gRPC settings
description: Every control on the console's GraphQL and gRPC screens, where you read the schema, manage persisted queries and check the gRPC listener.
sidebar:
  order: 22
covers:
  console: ["/admin/settings/graphql", "/admin/settings/graphql/persisted", "/admin/settings/grpc"]
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Requires** a license with the `graphql` feature for the GraphQL screens, and the `grpc`
> feature for the gRPC screen. See [pricing](https://lyeve.com/pricing/).

These screens show how content leaves LyEve over GraphQL and gRPC. The GraphQL screen lists
the endpoints and the schema built from your content types. Its second tab holds the
persisted queries, which are the queries a client may send by hash. The gRPC screen shows
whether the gRPC listener runs, where it listens and how each service answers a health check.

Both sit in the sidebar under **Delivery**. The **Settings** page also lists them under
**APIs and delivery**.

| Screen | Menu | Who sees it |
|---|---|---|
| GraphQL, **Schema** tab | **Delivery** > **GraphQL** | An admin or a super admin |
| GraphQL, **Persisted queries** tab | **Delivery** > **GraphQL**, then the **Persisted queries** tab | An admin or a super admin |
| gRPC | **Delivery** > **gRPC** | A super admin only |

To call either API, see the [GraphQL API](../features/graphql-api.md) and the
[gRPC API](../features/grpc-api.md). To send a query from the console, use
[API labs](api-reference-and-labs.md#api-labs).

## GraphQL: Schema

**Delivery** > **GraphQL**. An admin or a super admin.

The page opens on the **Schema** tab. It has two sections. When the GraphQL feature does not run on
the instance, both tabs show **GraphQL is not included in this build.** instead.

**Endpoints** gives the two addresses the GraphQL API answers on:

- **Queries and mutations** is `POST /api/v1/graphql`. A `GET` on the same path only reports
  that the endpoint is ready.
- **Subscriptions** is `GET /api/v1/graphql/ws`. It is a WebSocket with the graphql-ws
  protocol, and the client sends its token in `connection_init`.

Both accept the same credentials as the REST API: a bearer token or an API key. Below the
table, **A first request** shows a `curl` command that asks for `{ __typename }`. The
command names the path only, so put your instance's address in front of it, and put your
token in place of `<token>`. On a running instance it answers:

```json
{"data":{"__typename":"Query"}}
```

**Schema** lists every root field generated from your content types, in three columns:
**Queries**, **Mutations** and **Subscriptions**. A badge beside each heading counts the
fields. Each row gives the field's name, its arguments and what it does. A content type you
add in the schema builder appears here as its own fields. A column with no fields says
**None.**

The console reads the schema by introspection. The `GRAPHQL_INTROSPECTION` setting allows
introspection for an administrator by default, and it can turn introspection off. When
introspection is refused, the **Schema** section shows a warning that starts
**Introspection was refused** and gives the reason. The API still serves the schema. To show
the lists again, set `GRAPHQL_INTROSPECTION` back to `admin-only` or `on`, as
[Settings](../features/graphql-api.md#settings) shows.

| Control | What it does | Who can use it |
|---|---|---|
| **Try it in API labs** | Opens **Delivery** > **API labs** on its **GraphQL** tab, where you run a query as yourself | An admin or a super admin |
| **Schema**, **Persisted queries** | Switch between the two tabs | An admin or a super admin |
| **Copy the request** | Copies the **A first request** command | An admin or a super admin |

## GraphQL: Persisted queries

**Delivery** > **GraphQL**, then the **Persisted queries** tab. An admin or a super admin.

![The Persisted queries tab with six queries. PostTitles and SitemapSlugs carry an off badge, and each row has the copy, power and delete buttons under Actions.](images/console-graphql-and-grpc-persisted.png)

A client can send the hash of a query instead of its text. Only a query on this list runs by
hash. Each tenant has its own list. A tenant with no persisted query shows
**No persisted queries yet**, with a **New persisted query** button.

The table has four columns:

| Column | What it shows |
|---|---|
| **Operation** | The operation name, or **unnamed**, with the description below it. A badge marks the query's state. |
| **Hash** | The first 16 characters of the query's SHA-256 hash |
| **Query** | The query text, cut to the column's width |
| **Actions** | The three row buttons in the table below |

Two badges can appear beside the operation name:

- **off** marks a query you disabled. A client that sends its hash is refused with
  `PERSISTED_QUERY_NOT_FOUND` until you enable it again.
- **automatic** marks a query a client registered itself, by sending the hash and the text
  together. That happens only while `GRAPHQL_ALLOW_AUTO_REGISTER` is on, which is off by
  default. See [Lock clients to persisted queries](../features/graphql-api.md#lock-clients-to-persisted-queries).

Below the table, the pager shows the range and the total, such as
**Persisted queries 1 to 6 of 6**. A page holds 50 queries.

| Control | What it does | Who can use it |
|---|---|---|
| **Schema**, **Persisted queries** | Switch between the two tabs | An admin or a super admin |
| **New persisted query** | Opens the **New persisted query** drawer | An admin or a super admin |
| Copy button, labeled **Copy the hash of** and the operation name | Copies the full 64-character hash a client sends | An admin or a super admin |
| Power button, labeled **Disable** or **Enable** and the operation name | Turns the query off or on at once. An off query gets the **off** badge. | An admin or a super admin |
| Delete button, labeled **Delete** and the operation name | Opens a dialog, such as **Delete persisted query SitemapSlugs?** It warns that clients that send only its hash will be refused. **Delete** removes the query, and **Cancel** keeps it. | An admin or a super admin |
| Pager | Moves between pages of 50 queries | An admin or a super admin |

### New persisted query

The drawer registers a query. It has three fields:

| Control | What it does | Who can use it |
|---|---|---|
| **Query** | The query to allow. It is required. Its SHA-256 hash is the hash a client sends. | An admin or a super admin |
| **Operation name** | An optional name, shown in the **Operation** column. The field suggests `Posts`. | An admin or a super admin |
| **Description** | An optional note, shown under the name. The field suggests `The home page's post list`. | An admin or a super admin |
| **Cancel** | Closes the drawer without saving | An admin or a super admin |
| **Create** | Registers the query. The drawer closes and the query appears in the table, enabled. | An admin or a super admin |

The console drops spaces and line breaks at the start and end of the query before it saves.
The engine hashes the text as saved, and a client must send that hash. Copy it from the row
rather than computing it yourself. To register a query with the API, see
[Lock clients to persisted queries](../features/graphql-api.md#lock-clients-to-persisted-queries).

## gRPC

**Delivery** > **gRPC**. A super admin only. Another role that opens the address sees a
notice that only a super admin can see the gRPC status, because it shows the addresses the
engine listens on.

![The gRPC screen with the Serving badge, the gRPC and Health and REST addresses on 127.0.0.1 marked Loopback only, Reflection On, three services reported as Serving and the nine routes under REST, without a gRPC client.](images/console-graphql-and-grpc-grpc.png)

### The health badge

A badge at the top sums up the listener:

| Badge | What it means |
|---|---|
| **Serving** | The listener runs and every service answers its health check. |
| **Listening, but a service is not serving** | The listener runs, but at least one service is not serving. Read its row under **Services**. |
| **Not listening** | No listener runs. A warning below says why. |
| **Not started on this engine** | The license does not include gRPC, so no listener was started. |

### Listeners

The **Listeners** table has three rows:

- **gRPC** is the address gRPC clients connect to, `127.0.0.1:3003` by default. A copy button
  sits beside it.
- **Health and REST** is the address of the second listener, `127.0.0.1:3004` by default. It
  answers health checks and serves the JSON routes listed at the bottom of the page.
- **Reflection** reads **On** or **Off**. With reflection on, anyone who can reach the port
  can list every service and message. It turns off when the engine runs in production. With
  it off, a client needs the generated stubs or a descriptor.

The addresses are the ones the engine bound, which can differ from the configured ones.
Under an address on loopback, the page says
**Loopback only, so nothing outside this host can reach it.** That is the default. A client
on another machine cannot connect until you change `GRPC_ADDR` or `GRPC_HEALTH_ADDR`, as
[How it works](../features/grpc-api.md#how-it-works) shows. Put TLS in front of a listener
you open.

### Services

**Services** lists each gRPC service with its **Health status**:

| Status | What it means |
|---|---|
| **Serving** | The service answers calls. |
| **Refusing calls** | The service refuses calls. |
| **Registered, but not reported to health checks** | The service answers calls, but a client that runs a health check first is told it does not exist. |
| **Not started** | The service has not started. |

A listener with no services shows **No services registered**.

### REST, without a gRPC client

This section lists the JSON routes, such as `GET /api/content/{schema}`. They run on the
**Health and REST** address and call the same services. Use them from a client without
generated stubs. Each route is described in
[Use the JSON routes](../features/grpc-api.md#use-the-json-routes). To run one from the
console, use the **gRPC** tab of [API labs](api-reference-and-labs.md#grpc-tab).

### Alerts

| Alert | Cause | What to do |
|---|---|---|
| **Your license does not include gRPC, so no listener was started.** | The license lacks the `grpc` feature. | Install a license with `grpc`. The listener starts when the license arrives, with no restart. |
| **The gRPC plugin is enabled, but no listener is running.** | The listener stopped or did not bind. | Read the engine's startup log for a bind failure on the configured address. |
| A count of services **registered on the server but missing from the health service** | One or more services show **Registered, but not reported to health checks**. | Calls to them still work. Turn off the health check in a client that calls those services. |
| **gRPC is not included in this build.** | The gRPC feature does not run on this instance. | Check that `LYEVE_PLUGINS`, if you set it, includes `grpc`, and that no other process holds the gRPC ports. See [Settings](../features/grpc-api.md#settings). |

| Control | What it does | Who can use it |
|---|---|---|
| **Refresh** | Reads the status again | A super admin |
| **Copy the gRPC address** | Copies the **gRPC** listener address | A super admin |
