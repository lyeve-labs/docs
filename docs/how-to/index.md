---
title: How-to guides
description: "Pick a step-by-step recipe for webhooks, admin tokens, flows, content migration, backups and hardening. Each says what you end up with."
sidebar:
  order: 1
covers:
  api: ["GET /.well-known/jwks.json", "GET /api/admin/schemas"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

Each recipe starts from one goal and walks you to a working result. It follows one reasonable
path rather than every option. Every recipe assumes LyEve is running. If it is not, start with
[Installation](../getting-started/installation.md) and the
[Quickstart](../getting-started/quickstart.md). To learn what a feature does, read its page in
[Features](../features/index.md). To look up a route, read the
[API endpoints](../reference/api-endpoints.md). To look up a setting, read
[Configuration](../reference/configuration.md).

## The recipes

Each recipe stands on its own, so do them in any order. The **Needs** column says whether a
recipe is free or which license feature it needs.

| Recipe | What you end up with | Needs |
|---|---|---|
| [Send webhooks on events](add-a-webhook.md) | An endpoint of yours called when content changes, with the signature checked and failed deliveries recovered | Free, up to 25 webhooks per tenant. Retry policies and resending need `webhook-pro`, and replaying a window needs `events` |
| [Change a setting](change-a-setting.md) | A setting changed where your deployment keeps it, applied with the right restart, and confirmed in LyEve Console | Free |
| [Automate the Admin API with admin tokens](admin-tokens.md) | A credential for a CI job or script: chosen grants, one tenant, an expiry of at most 90 days, rotation and a request log | Free |
| [Back up and restore tenants](backup-and-restore.md) | One tenant exported, validated and restored, backup jobs writing encrypted archives to S3, and a tenant cloned | `tenant-backup` |
| [Build a custom API with flows](build-a-custom-api-with-flows.md) | One `GET` endpoint joining three content types, tested, cached, rate limited, published, and exported and imported as a copy | Free. Custom paths and outbound nodes need `flow-pro` |
| [Build a flow with the assistant](build-a-flow-with-the-assistant.md) | A flow you described in plain words, drafted, checked, put on the canvas and refined | Free, with your own AI provider key |
| [Start from a flow template](flow-templates.md) | One of the twenty-five starter flows created as a draft, supplied with what it needs, and published | Free. Templates that call outside need `flow-pro` |
| [Migrate existing content](migrate-existing-content.md) | Content from WordPress, Strapi, Contentful, a file or another LyEve instance in your content types, or the whole database on another server | Free. Moving the whole database needs `migration-toolkit` |
| [Keep the content model and flows in Git](schema-and-flows-as-code.md) | The model and the flows as files in your repository, a CI check that stops a change that drops data, and promotion to production | Free |
| [Harden your instance](secure-your-instance.md) | The secrets, signing, cookies, CORS, proxy, rate limit, API key and password settings a public instance needs | Free. The firewall and trusted devices need `waf` and `device-fingerprint`, and passkey enrollment needs `mfa-pro` |

## Conventions

- **Ports.** Commands use the default ports. The Admin API answers on `3001` under
  `/api/admin/`, and the Content API answers on `3002` under `/api/v1/`.
  [Core concepts](../concepts/index.md) explains the two.
- **Tokens.** Commands read a token from the shell variable `$TOKEN`. It is the `token` field
  of the sign-in answer, as [Quickstart: sign in](../getting-started/quickstart.md#3-sign-in)
  shows. A script is better served by an [admin token](admin-tokens.md).
- **Placeholders.** Values in angle brackets, such as `<tenant-slug>`, stand for your own.
  Replace them before you run a command.
- **Databases.** The recipes run on every database LyEve supports, as listed in
  [Installation](../getting-started/installation.md#choose-a-database). Where a step differs by
  database, the recipe says so.

To check that an instance answers on both ports before you start:

```bash
# Content API: the public key set, no credential needed
curl -s http://localhost:3002/.well-known/jwks.json

# Admin API: the content types, with a token
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:3001/api/admin/schemas
```

The first command prints the keys that sign tokens, one object per key:

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
```

The second prints a JSON array with one object per content type. Each object carries the
type's `name`, `display_name` and `fields`. If `$TOKEN` is empty or expired, the engine
answers `401` with this body instead, so sign in again:

```json
{"code":"unauthorized","error":"authentication required","request_id":"1275fe54768a065cf51691924f75c908"}
```

## Related

- [Features](../features/index.md): what each feature does and whether it is free.
- [Developer guide](../guides/developer/index.md): the path for code that calls LyEve.
- [Deployment](../deploy/index.md): Docker, Docker Compose, Kubernetes and the hosted platforms.
