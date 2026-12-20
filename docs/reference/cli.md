---
title: Server binary
description: "Run the server binary and use its built-in health check. Know what happens to migrations when it starts, and repair a lost migration record."
sidebar:
  order: 3
---

The engine image carries one binary, `lyeve`, at `/app/lyeve`. The image runs it as its entrypoint.
There is no separate command-line client to install. You do everything else in LyEve Console or over the HTTP APIs, which [API endpoints](api-endpoints.md) lists.

The image has no shell. To run a command in a running container, call the binary by its path. In the Compose file from [Deploy with Docker Compose](../deploy/docker-compose.md), the engine's service is named `engine`:

```bash
docker compose exec engine /app/lyeve --version
```

With plain Docker, use `docker exec <container> /app/lyeve` followed by the command.

## Run the server

```bash
lyeve
```

With no argument, the binary starts the server. It serves the Admin API on `ADMIN_LISTEN_ADDR` and the Content API on `API_LISTEN_ADDR`. The image sets these to `0.0.0.0:3001` and `0.0.0.0:3002`. Settings come from environment variables and an optional `lyeve.yaml`, as [Configuration](configuration.md) describes.

Every pending database migration runs at start, before the server answers a request. A migration is a script that brings the database schema up to the version this binary expects. Replicas that start together wait for each other, so only one of them applies the migrations. There is no command to run migrations by hand. The only migration command repairs a lost record, as the last task on this page describes.

## Check health from inside the container

```bash
docker compose exec engine /app/lyeve healthcheck
echo $?
```

```text
0
```

The command prints nothing. Its exit code is the answer: `0` when `/healthz` answers `200`, and `1` otherwise. It requests `/healthz` on `127.0.0.1` at port `PORT`, which defaults to `3002`. It uses HTTPS when `TLS_CERT_FILE` is set. It never starts a server.

The image runs this command as its container health check. The check reads `PORT` and `TLS_CERT_FILE` from the environment only. If you move the Content API off port 3002, set `PORT` to the new port. If you turn on TLS, set `TLS_CERT_FILE` as an environment variable, not only in `lyeve.yaml`.

## Print the version

```bash
docker compose exec engine /app/lyeve --version
```

```text
lyeve v0.67.0 (commit da0d0c9d5c97eadcc98079b16bee9cfd06aaef89, built 2026-12-17T14:28:18Z)
```

The line names the release, its commit and its build time. The command exits `0`. It never opens the database or binds a port. `-version` and `version` do the same.

## Record a migration the database already holds

The engine keeps a record of each migration it has applied, in a bookkeeping table per migration set. A start can stop on a feature's migration when the database holds the change but not the record of it. A hand repair, or a partial restore that kept the schema but not the record, leaves a database this way. The start fails with an error like this, which ends with the command to run:

```text
(the schema already holds what this migration creates. Either the migration is wrong, or this engine lost its record of it. After confirming the schema already has this change, record it with: lyeve migrate mark-applied --plugin <plugin> --version <version>)
```

On MySQL, a start can also stop on a migration recorded as "started and never completed". The script failed partway, and the schema holds part of it. That error names the same command, to use once you have finished the script by hand.

The command has this form:

```bash
lyeve migrate mark-applied --plugin <plugin> --version <version> [--table <bookkeeping table>]
```

- `<plugin>` is the feature the error names.
- `<version>` is the migration's full name from the error, such as `001_captcha_tenant_settings`.
- `<bookkeeping table>` is the table of the migration set to mark. A feature can keep more than one set of migrations, each recorded in its own table. For such a feature, the error's command already carries `--table`.

To record the migration:

1. Copy the command from the error. It starts with `lyeve migrate mark-applied`.
2. Check in the database that the change the migration makes is really there. The command records the version as applied without running its script.
3. Run the command in the engine's container, with `/app/lyeve` in place of `lyeve`. There it reads the same `DATABASE_URL` and `lyeve.yaml` as the engine:

   ```bash
   docker compose exec engine /app/lyeve migrate mark-applied --plugin <plugin> --version <version>
   ```

   On success it prints one line that names the bookkeeping table it wrote to:

   ```text
   marked <version> applied for plugin <plugin> in <bookkeeping table>, without running its script
   ```

4. Start the engine again. The start goes past that migration.

The command has no HTTP route, so you cannot run it from a console session.

It refuses and exits `1` in these cases. Each message starts with `mark-applied: plugin migrate:`.

| Case | Message after the prefix |
|---|---|
| The feature is not part of this binary | `"<plugin>" is not compiled into this binary` |
| The feature does not declare its migrations | `<plugin> does not declare its migrations, so none can be marked` |
| No migration with that version exists for this database | `<plugin> ships no migration <version> for this database` |
| `--table` names a table the feature does not declare | `<plugin> declares no tree with the table <table> (it declares <tables>)` |
| The version exists in more than one set and `--table` is missing | `<plugin> ships <version> in more than one tree (<tables>): name the one to mark with --table` |
| The version is already recorded as applied | `<table> already records <version> as applied` |
| An engine is applying migrations on this database | `an engine is migrating plugins on this database right now. Run this again once it has finished` |

When `--table` is given and the set it names lacks the version, the message ends with `in <table> for this database`. When an engine is applying migrations, wait for it to finish starting, then run the command again.

A missing `--plugin` or `--version` prints the command's usage line and exits `2`.

## Any other argument

Any other argument prints the usage line and exits `2`. A mistyped flag therefore never starts a second server beside a running one:

```bash
docker compose exec engine /app/lyeve --help
```

```text
lyeve: unknown argument "--help"
usage: lyeve [healthcheck | --version | migrate mark-applied --plugin <name> --version <version>]
```

## Related

- [Docker images](../deploy/docker.md): ports, volumes and tags.
- [Configuration](configuration.md): every setting the server reads.
