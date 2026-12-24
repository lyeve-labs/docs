---
title: Change a setting
description: "Change an engine or LyEve Console setting where your deployment keeps it, and apply it with the right restart. Confirm the value the engine is using."
sidebar:
  order: 3
covers:
  console: ["/admin/settings/configuration", "/admin/settings/license"]
  api: ["GET /api/admin/config", "POST /api/admin/license/renew", "PUT /api/admin/config"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

> **Included free** on every install.

A setting changes in three steps. Edit it where your deployment keeps it. Restart the part that
reads it. Then check the value the engine reports. This page walks through each step for Docker
Compose, plain Docker and Kubernetes, and lists the settings that need care.
[Configuration](../reference/configuration.md) lists every setting and what it does.

## Before you start

- A running instance. [Run the engine and LyEve Console together](../getting-started/engine-and-console.md)
  starts one on your computer at `http://localhost:8080`. The commands on this page use that
  address. Replace it with your own.
- An account with the `super_admin` role. Only that role can open **Settings > Configuration**
  or call `GET /api/admin/config`.
- For the API commands, a session token for that account in `$TOKEN`.
  [Create the first administrator](../getting-started/engine-and-console.md#4-create-the-first-administrator)
  shows how to get one.

## 1. Find where the setting lives

The engine reads each setting from up to three places, in this order. The first place that has
the setting wins:

| Place | Who sets it | When a change applies |
|---|---|---|
| An environment variable | Whoever deploys the engine | At the next restart |
| The YAML file, `lyeve.yaml` | Whoever deploys the engine | At the next restart |
| The console layer: values saved in the console or with `PUT /api/admin/config` | A `super_admin` | At once for most settings, otherwise at the next restart |

A setting that none of them sets takes the engine's built-in default. To see where each value
came from:

<div class="paths">
<div data-path="console">

1. In the console's sidebar, open **Settings > Configuration**.

   ![The Configuration page: counts of settings from the environment, from files and saved here, a search box, and each setting with its value and source.](images/configuration.png)

2. Read the badges under **Where the values come from**. They count the settings set
   **from the environment**, **from files** and **saved here** (in the console layer).
3. Type a setting's name, such as `JWT_EXPIRY_SECS`, in the search box under **Settings**. The
   search also matches words from a setting's description, such as `token lifetime`.

Each row shows the setting's name, where its value comes from and the value itself. The source
reads **environment**, the file and line, **saved here**, or **default**. A row set by an
environment variable or the file is read-only. It says why, such as **Set by an environment
variable, which always wins**. A secret never shows its value. A read-only secret shows
**Stored, not shown**, and an editable one is a write-only field.

</div>
<div data-path="api">

1. Ask for the configuration:

   ```bash
   curl http://localhost:8080/api/admin/config \
     -H "Authorization: Bearer $TOKEN"
   ```

2. Find your setting in the `settings` list. Two entries from the answer:

   ```json
   {
     "settings": [
       {"key":"APP_ENV","source":"env","value":"development","editable":false,"read_at_start":true,"description":"development or production. Production applies a stricter validation pass that refuses to boot on a weak configuration, and warns on every boot about a plaintext database connection.","default":"production"},
       {"key":"FLOW_RUN_RETENTION","source":"admin","value":"168h","editable":true}
     ],
     "counts": {"admin": 1, "default": 234, "env": 13}
   }
   ```

Each entry carries these fields:

- `key`: the setting's environment variable name.
- `source`: where the value comes from. It is `env`, `file`, `admin` (the console layer) or
  `default`.
- `value`: the value in force. A secret carries `"secret": true` and no value. A setting that
  only has its default carries no value either.
- `editable`: `true` when the console layer may set it.
- `read_at_start`: `true` when the engine reads the setting only while it starts.
- `description` and `default`: what the setting does and its default, for the engine's own
  settings.
- `origin`: for a value from the file, the file and line, such as `lyeve.yaml:42`.

`counts` says how many settings come from each place. A `suppressed` list appears when an empty
environment variable blanks a value the file or the console layer holds. It is usually a
leftover line in a `.env` file.

</div>
</div>

Both views list every setting the engine reads, including the ones no place sets.

The console has a few settings of its own, which only the console container reads: `ORIGIN`,
`CORE_INTERNAL_URL`, `CORE_API_INTERNAL_URL`, `PORT`, `LYEVE_CONSOLE_KEY`, `ADDRESS_HEADER`,
`XFF_DEPTH` and `SIGN_IN_ORGANIZATION`. They live in the console container's environment and do
not appear on **Settings > Configuration**. A change to one restarts the console, not the engine.
[Docker images](../deploy/docker.md#the-console-image) explains each one.

## 2. Make the change

Use the part below that matches how you run the engine.

### Docker Compose

1. Edit the variable under the service's `environment` in `docker-compose.yml`, or its value in
   `.env`.
2. Apply the change:

   ```bash
   docker compose up -d
   ```

Compose recreates only the containers whose settings changed and leaves the rest running. Do not
use `docker compose restart` for this. It restarts a container with the settings it was created
with, so the edit does nothing.

### Plain Docker

A container keeps the environment it was created with, so a change needs a new container. The
data lives in the database and the volumes, so nothing is lost.

1. Remove the engine container:

   ```bash
   docker rm -f lyeve-engine
   ```

2. Run it again with the same `docker run` command you started it with, plus the changed value:

   ```bash
   docker run -d --name lyeve-engine \
     -e JWT_EXPIRY_SECS=1800 \
     <every other -e, -v and -p option from your first run> \
     ghcr.io/lyeve-labs/lyeve-core:0.69.2
   ```

Pass the same secret values as before. A new `ENCRYPTION_KEY` makes stored credentials
unreadable. Keep the full command in a script, so the next change starts from the complete list.

### Kubernetes

1. Change the value in the ConfigMap, or in the Secret for a secret value.
2. Restart the engine. With the names from [Kubernetes](../deploy/kubernetes.md):

   ```bash
   kubectl -n lyeve rollout restart deployment/lyeve-core
   ```

A changed ConfigMap or Secret does not restart running pods. They keep the old value until the
rollout replaces them.

### The YAML file

1. Edit `lyeve.yaml`. A key in the file is the variable's name in lower case, so
   `JWT_EXPIRY_SECS` is `jwt_expiry_secs`.
2. Restart the engine the way your deployment does.

[The YAML file](../reference/configuration.md#the-yaml-file) covers nesting, includes and the
`!overridable` tag.

### In the console layer

The console layer takes a setting only when no environment variable or file sets it. The list
from step 1 marks those settings `editable`. When the saved value applies depends on the setting:

- A setting the engine reads each time it uses it applies at once.
- A setting the engine reads only while it starts applies at the next restart. Its row on
  **Settings > Configuration** says **Read when the engine starts.**
- Three settings always wait for a restart.
  [Where settings come from](../reference/configuration.md#where-settings-come-from) names them.

Some settings belong in the environment or the file only:

- The settings the engine needs before it can read the console layer, such as the database
  address, the encryption key and the listen addresses.
- Settings reserved to whoever runs the engine, such as the key management settings, the
  storage bucket and the private networks a webhook may reach. The console cannot save these,
  and the list marks them as not `editable`.

<div class="paths">
<div data-path="console">

1. Open **Settings > Configuration** and search for the setting.
2. Type the new value in its row and select **Save**.
3. Read the message under the row. **Saved. It applies now.** means the engine uses the value
   already. **Saved. It applies when the engine next restarts.** means it waits for a restart.

![The Configuration page filtered to FLOW_RUN_RETENTION after a save. The row is marked saved here, the line under it reads Saved. It applies now., and the counts above show 1 saved here.](images/configuration-saved.png)

A feature's own settings page saves that feature's settings and credentials. For example,
**Settings > Email** sets up mail, and **Settings > Storage** adds the providers that store
uploads. A saved credential is encrypted and never shown again.

**Settings > License** activates a license. Paid parts of a feature that is already running
apply at once. A paid feature that was not running starts at the next restart.

![The License page: the current plan and status, links to plans and to the customer portal, and a box to paste a license token or key.](../concepts/images/license.png)

</div>
<div data-path="api">

1. Send the settings to save under `values`. This example keeps flow run records for 168 hours
   (seven days):

   ```bash
   curl -X PUT http://localhost:8080/api/admin/config \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"values": {"flow_run_retention": "168h"}}'
   ```

2. Read the answer. It is `200` and lists each saved setting under `saved`, with the place it
   now comes from:

   ```json
   {"saved":[{"key":"FLOW_RUN_RETENTION","source":"admin","value":"168h","editable":true}]}
   ```

A key may be written in lower or upper case, and the answer names it in upper case. A setting an
environment variable or the file holds is listed under `refused` with the reason. When every
setting in the request is refused, the answer is `409`:

```json
{"refused":[{"key":"APP_ENV","reason":"set by an environment variable. Name it in LYEVE_OVERRIDABLE to edit it here"}]}
```

A license goes to `POST /api/admin/license/renew`, as
[Licensing and tiers](../concepts/licensing-and-tiers.md#apply-a-license) shows.

</div>
</div>

To let the console take over a setting the environment sets, name it in `LYEVE_OVERRIDABLE` on
the engine, as a comma-separated list, and restart the engine. The environment value then stays
in force until someone saves another one. `LYEVE_OVERRIDABLE` cannot open a setting reserved to
whoever runs the engine.

## 3. Check the value the engine uses

1. Confirm the engine came back. `docker compose ps` shows the engine `(healthy)`, or
   `kubectl -n lyeve rollout status deployment/lyeve-core` finishes.
2. If the engine does not start, read its log, such as `docker compose logs engine`. An engine
   that refuses to start prints every problem at once, so one restart shows all of them.
3. Read the value:

<div class="paths">
<div data-path="console">

Open **Settings > Configuration** and search for the setting by its name. The row shows the new
value and where it came from. A value you set in the environment reads **environment**.

</div>
<div data-path="api">

Ask for the configuration and pick out the setting:

```bash
curl -s http://localhost:8080/api/admin/config \
  -H "Authorization: Bearer $TOKEN" | grep -o '{"key":"JWT_EXPIRY_SECS"[^}]*}'
```

On an instance where nothing sets it, the entry has no value and the source `default`:

```json
{"key":"JWT_EXPIRY_SECS","source":"default","editable":true,"read_at_start":true,"description":"Access token lifetime, in seconds. Production rejects any value above 3600.","default":"900 (15 minutes)"}
```

After you set `JWT_EXPIRY_SECS=1800` in the environment and restart, the entry reads
`"source":"env","value":"1800"` and `"editable":false`. A secret shows no value.

</div>
</div>

## Settings that need care

| Setting | What changing it does |
|---|---|
| `ENCRYPTION_KEY` | Stored credentials, two-factor seeds and provider secrets become unreadable. Keep the value for the life of the install |
| The engine's state volume | It holds the key that signs sessions. Losing it signs every user out |
| `DATABASE_URL` | Points the engine at another database. It creates its tables there and starts empty |
| `APP_ENV` | `production`, the default, refuses to start without `SECURE_COOKIE`, `RATE_LIMIT_RPS` and `LYEVE_AUDIT_HMAC_KEY`. See [what production refuses](../reference/configuration.md#what-production-refuses) |
| `LYEVE_PLUGINS` | Starts only the features it lists. A feature left out stops serving its screens and routes |

### Moving the console to a new address

The console's address is written in three settings, on two containers. Change them together:

| Setting | Where | New value |
|---|---|---|
| `ORIGIN` | The console | The address in the browser, such as `https://admin.example.com` |
| `LYEVE_CONSOLE_URL` | The engine | The same address. Password reset and sign-in emails link to it |
| `CORS_ORIGINS` | The engine | The same address, when the console and the APIs are on different origins |

Then restart both containers. A console whose `ORIGIN` does not match the address in the browser
refuses every form post with **Cross-site POST form submissions are forbidden**. Sign-in is
usually the first one you notice.

## Common changes

| To | Change | Where |
|---|---|---|
| Run the paid features | `LYEVE_LICENSE_KEY`, or **Settings > License** | The engine |
| Keep people signed in longer or shorter | `JWT_EXPIRY_SECS`, in seconds, at most 3600 in production | The engine |
| Send email | **Settings > Email**, or the mail variables in [Configuration](../reference/configuration.md#email) | The engine |
| Keep uploads in a bucket | **Settings > Storage**, or the storage variables in [Configuration](../reference/configuration.md#storage) | The engine |
| Choose the first administrator's setup token | `LYEVE_SETUP_TOKEN` | The engine |
| Serve the console on another port | `PORT`, and the proxy that points at it | The console |

## Next

- [Configuration](../reference/configuration.md): every setting, its default and what production
  refuses.
- [Production checklist](../deploy/production-checklist.md): what to confirm before you take
  traffic.
- [Harden your instance](secure-your-instance.md): the settings a public instance needs.
