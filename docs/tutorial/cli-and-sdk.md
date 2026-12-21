---
title: "29. The CLI and the SDK"
description: "Use the commands the server binary answers from a shell, then read trips from TypeScript with the client packages, or from any other language over HTTP."
sidebar:
  order: 29
covers:
  console: []
  api:
    - "GET /api/v1/content/{schema}"
verified:
  engine: v0.68.0
  console: v0.34.0
---

> **Included free** on every install. The GraphQL, gRPC and realtime clients call features that need a license.

There is no separate command-line client to install. The engine's own binary answers a few
commands from a shell. Everything else goes over the two HTTP APIs, which the TypeScript
packages wrap. You need the engine from [lesson 28](backup-and-upgrade.md) and a shell where
it runs. The console has no screen for this lesson.

## 1. Ask the binary for its version and health

The engine image runs one binary, `lyeve`. Reach it in the `engine` service of the stack from
[lesson 1](run-lyeve.md), from the folder that holds its `docker-compose.yml`:

```bash
docker compose exec engine /app/lyeve --version
```

It prints the version, the commit and the build date. On the release candidate of 0.68.0 it
printed this, with the commit shortened:

```text
lyeve v0.68.0-rc.4 (commit 9af70055, built 2026-12-20T16:44:29Z)
```

Then ask the engine's own health probe:

```bash
docker compose exec engine /app/lyeve healthcheck
echo $?
```

The command prints nothing. `echo $?` prints its exit code, `0` when the probe answers `200`
and `1` otherwise. The image uses this command as its container health check, which is how
`docker compose ps` shows the engine `(healthy)`. [Server binary](../reference/cli.md)
explains both commands.

## 2. Repair a lost migration record, only when asked

Migrations run on every start, so there is no command to run them. The one migration command
repairs a lost record. If a start stops with an error that says the schema already holds what a
migration creates, the error ends with a `lyeve migrate mark-applied` command. Check the
database first, then run that command exactly as the error gives it, with `/app/lyeve` in place
of `lyeve`:

```bash
docker compose exec engine /app/lyeve migrate mark-applied --plugin <plugin> --version <version>
```

The command records the migration as applied without running it.
[Record a migration the database already holds](../reference/cli.md#record-a-migration-the-database-already-holds)
says when it refuses. Without `--plugin` and `--version`, it prints its usage line and exits
`2`.

## 3. Choose a credential for your code

Each kind of caller has its own credential:

- Code that only reads content uses an API key, such as `travel-site` from
  [lesson 10](api-access.md).
- A deploy script that calls the Admin API uses an admin token, such as
  `deploy-content-types` from the same lesson, which reads the content types.
- A tool a person runs from a terminal can sign in as that person. See
  [Sign in from a command-line tool](../features/sign-in-from-a-command-line-tool.md).

Keep the key out of your source, for example in `LYEVE_API_KEY`. Check that it reads trips:

```bash
curl http://localhost:3002/api/v1/content/trip \
  -H "X-API-Key: $LYEVE_API_KEY"
```

The answer is `200` with the two published trips, Danube by bike and Portugal by train. Newest
first is the order when you name none. The list also takes a sort and filters. With
`?sort=starts_on`, Portugal by train comes first, because it starts on 2027-05-01.
[Filter and sort a list](../reference/api-endpoints.md#filter-and-sort-a-list) lists every
operator.

## 4. Read trips from TypeScript

1. Pick the packages from the table in [TypeScript SDK](../sdk/index.md#packages). Start with
   `@lyeve-labs/client` and `@lyeve-labs/client-rest`. Add the one for React, Vue or Svelte if
   your app uses it.
2. Install them in your project:

   ```bash
   pnpm add @lyeve-labs/client @lyeve-labs/client-rest
   ```

3. Save this as `trips.mts`. The script calls only the Content API, so every path goes to port
   3002.

   ```ts
   import { ApiError, createClient } from "@lyeve-labs/client";
   import { listContent } from "@lyeve-labs/client-rest";

   const lyeveFetch: typeof fetch = (input, init) =>
     fetch(typeof input === "string" && input.startsWith("/") ? "http://localhost:3002" + input : input, init);

   const client = createClient(lyeveFetch, { "X-API-Key": String(process.env.LYEVE_API_KEY) });

   const trips = await listContent("trip", client, 20);
   console.log(trips.map((trip) => trip.data.title).join(", "));

   try {
     await listContent("post", client);
   } catch (e) {
     if (e instanceof ApiError) console.log(e.status, e.message);
   }
   ```

4. Run it with the key in `LYEVE_API_KEY`. A current Node release runs a `.mts` file as it is.

   ```bash
   node trips.mts
   ```

   It prints the trips, then the error for `post`, a content type the key cannot read:

   ```text
   Danube by bike, Portugal by train
   403 insufficient scope
   ```

`listContent` calls the same route as the `curl` in step 3, so both return the same trips. Its
third argument is the page size, 25 when you leave it out. An error answer throws an
`ApiError` with the status, the message and the parsed body.
[Handle errors](../sdk/index.md#handle-errors) shows all three.

## 5. Call the engine from any other language

There is no client package outside TypeScript. Call the routes in
[API endpoints](../reference/api-endpoints.md) directly, with the same header. To check a
LyEve token in a service of your own without sharing a secret, follow
[Validate tokens with JWKS](../integrations/validate-tokens-jwks.md).
[Troubleshooting](../guides/developer/troubleshooting.md) says what each status means.

## Next

[30. Run it in production](production.md) is the last lesson. For depth, read
[Call LyEve from code](../guides/developer/index.md) and the [TypeScript SDK](../sdk/index.md).
