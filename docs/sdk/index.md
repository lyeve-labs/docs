---
title: TypeScript SDK
description: "Pick the TypeScript client package for calling LyEve and point it at your instance. From any other language, call the REST routes."
sidebar:
  order: 1
---

> **Included free** on every install. The GraphQL, gRPC and realtime clients call features that need a license.

Client packages exist for **TypeScript and JavaScript** only. They are published on npm under
`@lyeve-labs`, and their source is public at
[github.com/lyeve-labs](https://github.com/lyeve-labs). There is no Go, Python or other client.
From any other language, call the HTTP routes directly: each `client-rest` function maps to
one of the routes in [API endpoints](../reference/api-endpoints.md).

:::tip[Best for]
- **A frontend or Node service in TypeScript.** Typed functions for the content and admin
  routes instead of hand-written `fetch` calls.
- **React, Vue or Svelte apps.** Hooks, composables or stores that track loading and errors for
  you.
- **Live updates in the browser.** GraphQL subscriptions or the realtime client, where those
  features are licensed.
:::

## Packages

| Package | What it gives you | Needs |
|---|---|---|
| `@lyeve-labs/client` | The core: `createClient`, `ApiError`, a retrying `fetch` (`createRetryFetch`), a `PaginationIterator` and the shared types. Start here | |
| `@lyeve-labs/client-rest` | One typed function per route for content, content types, users, API keys, permissions, tenants, webhooks and more | |
| `@lyeve-labs/client-react` | React: `CmsProvider`, `useQuery`, `useMutation` | |
| `@lyeve-labs/client-vue` | Vue 3: `CmsPlugin`, `useQuery`, `useMutation` | |
| `@lyeve-labs/client-svelte` | Svelte 5 runes: `createCmsClient`, `createAsyncStore`, `createMutation`, `createAuthStore` | |
| `@lyeve-labs/client-graphql` | `createGraphQLClient`: queries, mutations, and subscriptions over WebSocket | `graphql` |
| `@lyeve-labs/client-grpc` | Schema and content calls over the plain HTTP mirror the gRPC feature serves beside its listener | `grpc` |
| `@lyeve-labs/client-realtime` | `createWSClient` for WebSocket and `SSEClient` for Server-Sent Events | `realtime` |

The last three work only against an instance that runs the feature. See the
[GraphQL API](../features/graphql-api.md), [gRPC API](../features/grpc-api.md) and
[Realtime](../features/realtime.md).

## Point the client at your instance

LyEve answers on two ports. The Admin API serves paths that start with `/api/admin` on port
3001. The Content API serves the other `/api` paths on port 3002. The `client-rest`
functions call paths only, such as `/api/admin/schemas` and `/api/v1/content/post`, so you give
the client a `fetch` that adds the right origin to each path.

You need a running instance and an access token. The [quickstart](../getting-started/quickstart.md)
shows how to sign in and get one.

1. Install the core package and the REST functions in your project:

   ```bash
   pnpm add @lyeve-labs/client @lyeve-labs/client-rest
   ```

2. Save this as `lyeve.mts`. Change `post` to the name of one of your content types.

   ```ts
   import { createClient } from "@lyeve-labs/client";
   import { getSchemas, listContent } from "@lyeve-labs/client-rest";

   const origin = (path: string) =>
     path.startsWith("/api/admin") ? "http://localhost:3001" : "http://localhost:3002";

   const lyeveFetch: typeof fetch = (input, init) =>
     fetch(typeof input === "string" && input.startsWith("/") ? origin(input) + input : input, init);

   const client = createClient(lyeveFetch, { Authorization: `Bearer ${process.env.TOKEN}` });

   const schemas = await getSchemas(client);
   const posts = await listContent("post", client, 20);

   console.log(`${schemas.length} content types`);
   console.log(JSON.stringify(posts[0], null, 2));
   ```

   `createClient` takes the `fetch` to use and the headers to send on every request.
   `getSchemas` returns every content type definition. `listContent` returns up to 20
   entries of `post`. Its third argument is the page size, 25 when you leave it out, and a
   fourth argument skips that many entries.

3. Run it with your token in `TOKEN`. A current Node release runs a `.mts` file as it is.

   ```bash
   TOKEN=<your-token> node lyeve.mts
   ```

   The first line counts your content types. The second prints the first entry:

   ```json
   {
     "created_at": "2026-12-19T07:35:51.134448Z",
     "data": {
       "_status": "published",
       "title": "Launch post"
     },
     "id": "382abe8c-ad56-4007-ac4d-b077c97a116d",
     "updated_at": "2026-12-19T07:35:51.134448Z"
   }
   ```

   `data` also holds every other field your content type defines.

In a browser page served behind a proxy that routes both paths to LyEve, pass plain `fetch`
instead of `lyeveFetch`.

## Read content with an API key

A site that only reads content sends an API key instead of a token. Make the key as
[API keys](../features/api-keys.md) shows, then create the client with its header:

```ts
const client = createClient(lyeveFetch, { "X-API-Key": String(process.env.LYEVE_API_KEY) });
```

A key reaches only the routes its scopes and roles cover. The key that page makes has the
`content:read` scope, so it reads entries with `listContent`, and `getSchemas` throws a `403`.

## Handle errors

The client sends `Content-Type: application/json` on every request. Each request stops after
15 seconds unless you pass your own `signal`, for example
`client.get(path, { signal })`.

An error answer throws an `ApiError` with three fields:

- `status`: the HTTP status, such as `403`.
- `message`: the `error` text from the answer, such as `insufficient scope`.
- `body`: the whole answer as JSON, or `undefined` when the answer was not JSON.

```ts
import { ApiError } from "@lyeve-labs/client";

try {
  await getSchemas(client);
} catch (e) {
  if (e instanceof ApiError) console.log(e.status, e.message, e.body);
}
```

With the API key above, this prints:

```text
403 insufficient scope {
  code: 'forbidden',
  error: 'insufficient scope',
  request_id: '6812acdf786736137ebf353ed289f75b'
}
```

[Troubleshooting](../guides/developer/troubleshooting.md) says what each status and message
means.

## Related

- [API endpoints](../reference/api-endpoints.md): the routes behind every function.
- [Validate tokens with JWKS](../integrations/validate-tokens-jwks.md): check a LyEve token in
  your own service without a shared secret.
- [Developer guide](../guides/developer/index.md): the order to learn the APIs in.
