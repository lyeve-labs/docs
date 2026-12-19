---
title: Developer guide
description: "Find the shortest path to calling LyEve from your site, app or service, and the page that holds each integration job."
sidebar:
  order: 1
---

This guide is for developers who call LyEve from their own code: a website, a mobile app, a
backend job or another service. The APIs take and return JSON over HTTP, so any language works.
This page tells you which page to read next. The pages it links hold the detail.

LyEve serves two APIs. The **Admin API** listens on port 3001 under `/api/admin/` and manages
content types, users and settings. The **Content API** listens on port 3002 under `/api/v1/`
and serves entries to your sites and apps. An **entry** is one piece of content, such as one
blog post.

## Your first hour

1. [Quickstart](../../getting-started/quickstart.md): start an engine, get a token, and write
   and read your first entry with `curl`.
2. [Core concepts](../../concepts/index.md): content types, publishing, roles, credentials,
   tenants and licenses, in the words the routes use.
3. [Your first content type](../../getting-started/first-content-type.md): model a post and its
   author, publish a post, then read it back with its author inline.
4. [API keys](../../features/api-keys.md): give your site or service its own key, limited to
   the content types and endpoints it needs.
5. [Read and write content](../../reference/api-endpoints.md#read-and-write-content): every
   Content API route, its query parameters and how paging works.
6. [SDK overview](../../sdk/index.md): the TypeScript client packages, with bindings for React,
   Vue and Svelte, if you work in TypeScript or JavaScript.

## Common jobs

GraphQL, gRPC and search need a license that names the feature in the row. Every other row
works on every install.

| I need to... | Read |
|---|---|
| Sign in from code and keep the session alive | [Authenticate](../../reference/api-endpoints.md#authenticate) |
| Give a site or service a credential of its own | [API keys](../../features/api-keys.md) |
| Script the Admin API from CI | [Admin tokens](../../how-to/admin-tokens.md) |
| Check a LyEve token inside my own service | [Validate tokens with JWKS](../../integrations/validate-tokens-jwks.md) |
| Page through entries, filter them, include related ones | [Query parameters](../../reference/api-endpoints.md#query-parameters) and [the data model](../../concepts/data-model.md) |
| Publish, unpublish or roll back to an earlier revision | [Content lifecycle](../../features/content-lifecycle.md) for the API, [Drafts and publishing](../user/drafts-and-publishing.md) for the console |
| Turn content history on, set its retention or read who changed what | [Content history](../../features/content-history.md) |
| Retry a write without creating it twice | [Idempotent requests](../../features/idempotent-requests.md) |
| Shape an endpoint the way my frontend wants it | [Build a custom API with flows](../../how-to/build-a-custom-api-with-flows.md) |
| Query over GraphQL or gRPC | [GraphQL API](../../features/graphql-api.md) (`graphql`), [gRPC API](../../features/grpc-api.md) (`grpc`) |
| Serve each reader in their language | [Localization](../../features/localization.md) |
| Add full-text search to my site | [Search](../../features/search.md) (`search`) |
| Keep the content model in my repository | [Schema and flows as code](../../how-to/schema-and-flows-as-code.md) |
| Stay under the rate limits | [Rate limiting](../../features/rate-limiting.md) |
| Find out why a call failed | [Troubleshooting](troubleshooting.md) |

## Hear about changes

The **Needs** column names the license feature each choice requires. **Free** means it runs on
every install with no license. A **flow** is a set of connected steps the engine runs when
something starts it, such as an entry being created. A **tenant** is one customer, brand or
environment with its own content and users. A single-tenant install has one default tenant.

| If you want to | Use | Needs |
|---|---|---|
| Run steps of your own when an entry changes, with no server to deploy | A [flow](../../features/flows.md) with an event trigger | Free up to twenty flows per tenant |
| Have another system called with a signed request when content changes | [Webhooks](../../features/webhooks.md) | Free up to 25 per tenant. More, and retry policies of your own, need `webhook-pro` |
| Push changes to browsers and apps that stay connected | [Realtime](../../features/realtime.md) | `realtime` |
| Feed every change into NATS, Kafka or RabbitMQ | [Message broker events](../../features/message-broker-events.md) | `messagebroker` |
| Send a window of past changes again | [Event replay](../../features/event-replay.md) | `events` |

## Related

- [API endpoints](../../reference/api-endpoints.md): every route on both APIs.
- [Configuration](../../reference/configuration.md): every setting, if you also run the instance.
- [Operator guide](../operator/index.md): deploying what you build against.
