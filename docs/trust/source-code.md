---
title: Source code
description: "Check which parts of LyEve are MIT-licensed, which are commercial, and which repositories you can read today."
sidebar:
  order: 2
---

LyEve ships as two container images. The engine image holds the server, and
the LyEve Console image holds the web interface you sign in to. Parts of each
image are MIT-licensed, and the rest is commercial.

Two parts are MIT-licensed, and each image carries the MIT `LICENSE` for the
code in it:

- **The engine.** It covers first-run setup, sign-in, users and roles, and
  support for PostgreSQL, MySQL and SQL Server. It answers the Admin API and
  the Content API. On its own it serves no content, because content types come
  from a feature.
- **LyEve Console's public source.** This is the console without its visual
  editors.

These parts are commercial, and their source is not public:

- **License verification.** The server in the engine image includes it, under
  the [EULA](https://lyeve.com/legal/eula/). It holds no secret. Verification
  is an offline Ed25519 signature check against a public key.
- **Every feature beyond the engine, including the ones included free.** They
  are commercial software under the [EULA](https://lyeve.com/legal/eula/).
  Free means free of charge, not open source. Content types, entries, draft
  and publish, and scheduled publishing come from two free features,
  [schema changes](../features/schema-changes.md) and
  [content lifecycle](../features/content-lifecycle.md).
  [Content history](../features/content-history.md) and
  [access rules](../features/access-rules.md) are free features too.
- **The visual flow and schema editors in the LyEve Console image.** They are
  under the [EULA](https://lyeve.com/legal/eula/). The console image carries a
  summary of it as `LICENSE-COMMERCIAL.md`, beside the MIT `LICENSE`.
- **Any other LyEve code in the images whose source is not public.** It is
  under the [EULA](https://lyeve.com/legal/eula/) too.

## Check the licenses in the images

Each image names its licenses in the `org.opencontainers.image.licenses`
label. You need Docker on your machine.

1. Read the engine image's label:

   ```bash
   docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.licenses" }}' \
     ghcr.io/lyeve-labs/lyeve-core:latest
   ```

   It prints:

   ```text
   LicenseRef-LyEve-Commercial
   ```

   `LicenseRef-LyEve-Commercial` names the [EULA](https://lyeve.com/legal/eula/).
   The server in this image contains license verification and the features,
   so the image as a whole is commercial.

2. Read the console image's label:

   ```bash
   docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.licenses" }}' \
     ghcr.io/lyeve-labs/lyeve-console:latest
   ```

   It prints:

   ```text
   MIT AND LicenseRef-LyEve-Commercial
   ```

   The console is MIT, and its visual editors are commercial.

`docker inspect` reads only images you have pulled. If it reports that there
is no such object, run `docker pull` with the same image name first.

## Copy the license files out of the images

You can copy the license files without starting a container. `docker create`
makes a stopped container, and `docker rm` removes it again.

1. Copy the engine's `LICENSE` and `THIRD_PARTY_NOTICES.md`. The engine image
   keeps both in `/usr/share/doc/lyeve/`:

   ```bash
   id=$(docker create ghcr.io/lyeve-labs/lyeve-core:latest)
   docker cp "$id":/usr/share/doc/lyeve/LICENSE ./LICENSE
   docker cp "$id":/usr/share/doc/lyeve/THIRD_PARTY_NOTICES.md ./THIRD_PARTY_NOTICES.md
   docker rm "$id" >/dev/null
   ```

   `LICENSE` is the MIT license. Most modules the server links are under the
   MIT, BSD, Apache 2.0 or ISC licenses. `THIRD_PARTY_NOTICES.md` lists the
   ones under any other license, with a link to each one's source.

2. Copy the console's `LICENSE` and `LICENSE-COMMERCIAL.md`. The console image
   keeps both in `/app/`:

   ```bash
   id=$(docker create ghcr.io/lyeve-labs/lyeve-console:latest)
   docker cp "$id":/app/LICENSE ./console-LICENSE
   docker cp "$id":/app/LICENSE-COMMERCIAL.md ./LICENSE-COMMERCIAL.md
   docker rm "$id" >/dev/null
   ```

   `console-LICENSE` is the MIT license. `LICENSE-COMMERCIAL.md` is the summary
   of the EULA that covers the visual editors.

## Repositories you can read

These repositories are public on
[github.com/lyeve-labs](https://github.com/lyeve-labs), and each one is
MIT-licensed:

| Repository | What it is |
|---|---|
| [`lyeve-core`](https://github.com/lyeve-labs/lyeve-core) | The engine |
| [`lyeve-console`](https://github.com/lyeve-labs/lyeve-console) | The console, without the visual editors |
| [`lyeve-examples`](https://github.com/lyeve-labs/lyeve-examples) | Runnable example applications |
| [`lyeve-render`](https://github.com/lyeve-labs/lyeve-render) | A Render Blueprint that deploys the engine, the console and a PostgreSQL database |
| [`benchmarks`](https://github.com/lyeve-labs/benchmarks) | The performance benchmarks, to rerun on your own hardware |
| [`docs`](https://github.com/lyeve-labs/docs) | This documentation. Open an issue or a pull request to fix a page |

The client libraries and the UI kit are public too. Each is published on npm:

| Repository | Published on npm as |
|---|---|
| `client` | `@lyeve-labs/client` |
| `client-rest` | `@lyeve-labs/client-rest` |
| `client-graphql` | `@lyeve-labs/client-graphql` |
| `client-grpc` | `@lyeve-labs/client-grpc` |
| `client-realtime` | `@lyeve-labs/client-realtime` |
| `client-react` | `@lyeve-labs/client-react` |
| `client-svelte` | `@lyeve-labs/client-svelte` |
| `client-vue` | `@lyeve-labs/client-vue` |
| `ui-kit` | `@lyeve-labs/ui-kit` |

`ui-kit-react` and `ui-kit-vue` are public as well. They are React and Vue
versions of the UI kit, still in development and not published on npm.

## What this means in practice

- **The product you run is the image** `ghcr.io/lyeve-labs/lyeve-core`. It
  carries the engine, license verification and every feature. A paid feature
  stays off until a license includes it.
  [Offline license verification](verify-offline.md) shows how to check the
  binary. It also shows that, given a signed license token, the server never
  calls home.
- **The MIT license covers the engine and the console code**, including the
  right to modify and redistribute it. Read it, fork it and file bugs in
  [lyeve-core](https://github.com/lyeve-labs/lyeve-core/issues) and
  [lyeve-console](https://github.com/lyeve-labs/lyeve-console/issues). Ask
  questions and suggest changes in
  [GitHub Discussions](https://github.com/lyeve-labs/lyeve-core/discussions).
  Support requests go through [lyeve.com/contact](https://lyeve.com/contact/).
- **The client libraries are fully open.** You can read, fork and build every
  library your application links against.

## Why this shape

MIT on the part that handles your data lets you keep running it, and change
it, whatever happens to us. The features beyond the engine carry the
product's commercial value. License verification enforces the plan you
bought. Keeping both commercial is what makes a self-hosted license mean
anything.
