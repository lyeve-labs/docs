---
title: Offline license verification
description: "Confirm on your own machine that, given a signed license token, the server makes no outbound call to verify a license. Feature checks stay local too."
sidebar:
  order: 1
covers:
  api: ["GET /api/admin/entitlements", "POST /api/admin/license/renew"]
verified:
  engine: v0.69.2
  console: v0.35.1
---

License verification in LyEve is a local Ed25519 signature check. Ed25519 is
a public-key signature scheme: LyEve signs each license token, and the server
checks that signature against a public key built into its binary. Set
`LYEVE_LICENSE_KEY` to the signed token from your account. The server then
never contacts a license server, at startup or afterwards, and there is no
sidecar or agent. You can check every claim below on your own Linux machine.

## Token or key

`LYEVE_LICENSE_KEY` accepts two kinds of value:

- A **signed token** is a long string that starts with `eyJ`. The server
  verifies it offline.
- An **opaque license key** starts with `lyeve_live_` or `lyeve_test_`. It
  is not offline.

The server trades an opaque key for a token. It sends the key and a random
install id to the license server, which is `LYEVE_LICENSE_SERVER_URL`
(`https://api.lyeve.com` by default). It verifies the token that comes back
locally and caches it. It contacts the license server again only when it
holds no active token, or when the cached token is within seven days of
expiry. A running server checks for that every six hours. A key pasted
under **Settings > License** in LyEve Console is traded the same way.

To see which kind your server holds, open **Settings > License** in the
console. The **Source** row reads `token` for a signed token. It reads
`key` for a key in `LYEVE_LICENSE_KEY`, and `stored_key` for a key pasted
in the console. `GET /api/admin/entitlements` returns the same value as
`license_source`.

The checks on this page assume a token. With a key, they show that one https
connection to the license server. For an air-gapped install, get a token from
the customer portal and set that.

## Get the binary

The server you run is built by LyEve and includes license verification, whose
source is not public (see [Source code](source-code.md)). So the checks start
from the published image.

1. Look up the digest of the release you run. Replace `<version>` with the
   release number without a leading `v`, such as `0.67.0`.

   ```bash
   docker buildx imagetools inspect ghcr.io/lyeve-labs/lyeve-core:<version> | grep -m1 Digest
   ```

   The output is one line. For `0.67.0` it reads:

   ```text
   Digest:    sha256:f364f668bd09c34c75eef591102ac44f5dd4f4e56e415b2a7e7d2ce225067d70
   ```

2. Copy the binary and its database migrations out of the image. Name the
   image by that digest, because a digest names exactly one image and a tag
   can be moved.

   ```bash
   IMAGE=ghcr.io/lyeve-labs/lyeve-core@sha256:<that digest>
   id=$(docker create "$IMAGE")
   docker cp "$id":/app/lyeve ./lyeve
   docker cp "$id":/app/migrations ./migrations
   docker rm "$id" >/dev/null
   ```

   The server reads its migrations from `./migrations`, so run every check
   from this directory.

3. Give the server the environment you give the container, including
   `DATABASE_URL` and `LYEVE_LICENSE_KEY`. Then point the license cache and
   the key that signs session tokens at a directory you can write. Their default,
   `/var/lib/lyeve`, exists only inside the image.

   ```bash
   mkdir -p ./state
   export LYEVE_LICENSE_CACHE_DIR="$PWD/state" JWT_KEY_PATH="$PWD/state/jwt_key.json"
   ```

The checks below block the network. Each one says how the database stays
reachable, because without it the server cannot start, for reasons that have
nothing to do with the license.

## Quick check: run without a network

1. Start the server in a new network namespace that has only a loopback
   interface:

   ```bash
   unshare -n --map-root-user sh -c 'ip link set lo up && ./lyeve'
   ```

2. Read the log. With a token, the server prints `license: active`, and the
   licensed features start. A run of `0.67.0` printed this line, where `plan`
   and `features` describe the license you set:

   ```json
   {"time":"2026-12-19T07:45:33.925995177Z","level":"INFO","msg":"license: active","plan":"dev","features":95}
   ```

3. Stop the server with Ctrl+C.

The namespace has its own loopback, so a database listening on the host's
`127.0.0.1` is out of reach from inside it. Use a database reached through a
Unix socket, or use the firewall check below, which keeps the host's loopback.

With an opaque key and no cached token, the key cannot be traded for a
token. The log then says
`license: the license server could not be reached to exchange the key, or gave no usable answer; running on the free tier`,
and the install runs the free tier. **Settings > License** shows the same
reason under **License problem**, and `GET /api/admin/entitlements` returns it
as `license_error`.

## Deep check: system call trace

1. Start the server under strace, which prints every network system call it
   makes:

   ```bash
   strace -f -e trace=connect,sendto,sendmsg,recvfrom,recvmsg \
     ./lyeve 2>&1 | grep -v "ENOTCONN\|EAGAIN"
   ```

2. Wait for `license: active` in the output, then stop the server with
   Ctrl+C.

3. Read the `connect()` lines. Expect connections to your database and to
   `127.0.0.1` port 6379. The server looks for a local Redis at every
   startup, whether or not you configured one.

What must never appear is a `connect()` to any other address, or to port 53,
the port DNS lookups use. On a test run of `0.67.0` with a signed token, the
trace held connections to the database on port 5432 and to `127.0.0.1` port
6379, and nothing else.

## DNS check

1. Start the server under strace in the background. It writes every
   `connect` call to `connect.log`:

   ```bash
   strace -f -e trace=connect -o ./connect.log ./lyeve &
   ```

2. Wait ten seconds for startup, then count the DNS lookups:

   ```bash
   sleep 10
   grep -c 'htons(53)' ./connect.log
   ```

   The expected output is `0`.

3. Stop the server:

   ```bash
   kill %1
   ```

strace writes a DNS lookup as a `connect` with `sin_port=htons(53)`. A count
of zero means the server resolved no name while it started and verified the
license. A database named by a host name that `/etc/hosts` does not list is
looked up too, so name it by IP address for this check.

## Firewall check

This check keeps the host's loopback open, so the database has to listen on
this machine's `127.0.0.1`. Run it as root from a local console rather than
over SSH.

1. Allow loopback and replies to existing connections, and drop every new
   outbound connection:

   ```bash
   iptables -I OUTPUT 1 -j DROP
   iptables -I OUTPUT 1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
   iptables -I OUTPUT 1 -o lo -j ACCEPT
   ```

   On a host with IPv6, repeat the same rules with `ip6tables`.

2. Start the server:

   ```bash
   ./lyeve
   ```

   If it starts and prints `license: active`, nothing had to leave the
   machine.

3. Stop the server with Ctrl+C, then remove the rules:

   ```bash
   iptables -D OUTPUT -o lo -j ACCEPT
   iptables -D OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
   iptables -D OUTPUT -j DROP
   ```

## What offline covers

| Operation | How | Network |
|---|---|---|
| License verification | Ed25519 signature check against a built-in public key | No |
| Grace period after expiry | The token cached in `LYEVE_LICENSE_CACHE_DIR` and the local clock | No |
| Feature gating | The verified license, held in memory | No |
| Applying a new token | **Settings > License** in the console, or `POST /api/admin/license/renew` with the token in `license_key`, verified locally | No |
| License key exchange (opaque key only, never a token) | https POST of the key and install id to the license server | Yes |

The grace period lasts seven days after the token expires. The server mints
no license of any kind. A license reaches it only as a signed token, pasted or
returned by the key exchange, which it verifies with a public key and nothing
else.

## What does use the network

These are features of the server, not license enforcement:

| Operation | When |
|---|---|
| Database connections | Always |
| Redis | At startup on `localhost:6379`, or the address `REDIS_URL` or a cache setting names |
| Sending email | When a mail provider is configured |
| Webhooks and flows calling URLs | When you create them |
| OAuth, SAML and SCIM | When an identity provider is configured |
| Message brokers (NATS, Kafka, RabbitMQ) | When configured |
| S3-compatible storage | When an S3 storage provider is configured |
| The AI feature's model provider | When you add a provider |
| Metrics and trace exporters | When an exporter endpoint is configured |

None of these is used for license enforcement. Leave them unconfigured, set a
signed token, and the server still starts, verifies the license and gates
features with no network.

## Which LyEve hosts the binary names

```bash
strings ./lyeve | grep -o "[a-z0-9.-]*lyeve\.com" | sort -u
```

For `0.67.0` this prints three hosts:

```text
api.lyeve.com
app.lyeve.com
lyeve.com
```

- `api.lyeve.com` is the license server an opaque key is traded with.
- `app.lyeve.com` hosts the pricing, customer portal and support links that
  **Settings > License** shows.
- `lyeve.com` hosts the documentation links.

The server contacts only `api.lyeve.com`, and only for an opaque key. The
traces above are what prove that.

The license itself proves that the built-in public key is the right one. A
token issued for your install verifies against it offline, and
`GET /api/admin/entitlements` shows what it opened. A token that does not
verify is refused. At startup the log says
`license: verification failed, checking grace cache`. The renew route answers
`400` with `{"error":"license verification failed"}`.

## Checklist

- With a signed token, the server starts and licensed features run with no
  outbound network.
- strace shows no `connect()` to an address other than your database and
  `127.0.0.1`.
- strace shows no connection to port 53.
- The only lyeve.com host ever contacted is `api.lyeve.com`, and only for an
  opaque key.
- After the token expires, the install keeps its paid features through the
  seven-day grace period.
