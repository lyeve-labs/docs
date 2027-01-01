---
title: Validate LyEve tokens (JWKS)
description: Verify LyEve session tokens in your own services with the public key the instance publishes. It needs no shared secret and no call back to LyEve.
sidebar:
  order: 11
covers:
  console: ["/admin/api-access"]
  api: ["GET /.well-known/jwks.json"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install.

When one of your services sits behind LyEve and needs to trust the caller, it
should not call LyEve on every request, and it must never hold the signing
secret. LyEve signs session tokens with **EdDSA (Ed25519)**, a public-key
signature algorithm. It publishes the matching **public** key at a standard
JWKS endpoint. A JWKS (JSON Web Key Set) is a JSON document that lists the
keys a token issuer signs with. Your service fetches the key once, caches it,
and verifies tokens itself. OIDC providers work the same way, so a library
that validates Google or Auth0 tokens works here too.

![Your app signs in and sends the token to your service. The service fetches the key set from the engine once, caches it, and verifies each token itself.](images/token-validation.svg)

:::tip[Best for]
- **An API of your own behind LyEve.** Accept the same token LyEve Console
  holds, and read the caller's roles and tenant from it.
- **An edge function or gateway.** Reject unsigned or expired tokens before
  they reach anything else.
- **Per-tenant data in another service.** Scope every query by the verified
  `tenant_id`, never by a value the client sends.
:::

## Try it

These steps fetch the key set, get a token and match the two. The console has
no screen for the key set or for checking a token, so steps 1 and 3 use the
engine API. Step 2 works in either.

### 1. Fetch the key set

Ask the Content API, which listens on port 3002 by default:

```bash
curl -i http://localhost:3002/.well-known/jwks.json
```

The answer is `200` with the header `Cache-Control: public, max-age=3600` and
one key:

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
```

Note the `kid` (key ID). Your instance shows its own `x` and `kid`.

An answer of `{"keys":[]}` means the instance signs with HMAC, a shared
secret, instead. See [when the key set is empty](#when-the-key-set-is-empty).

### 2. Get a token

<div class="paths">
<div data-path="console">

1. In the console's sidebar, open **Delivery > API access**.
2. Under **Get an API token**, type an account's **Email** and **Password**.
3. Select **Generate token**.
4. The token appears under **Bearer token**. Copy it with the copy button at
   the end of the field.

   ![The API access page's Get an API token section: Email and Password fields, the Generate token button, and the masked Bearer token field with its copy button.](images/api-access-token.png)

5. Keep it in a variable in your shell:

   ```bash
   export TOKEN="<the token you copied>"
   ```

</div>
<div data-path="api">

1. Send an account's email address and password to the Content API:

   ```bash
   curl -X POST http://localhost:3002/api/v1/auth/token \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com", "password": "your-password"}'
   ```

2. Read the answer. The `token` field holds the token, shortened here, and
   `expires_in` is its lifetime in seconds:

   ```json
   {"expires_in":900,"token":"eyJhbGci..."}
   ```

3. Keep the token in a variable in your shell:

   ```bash
   export TOKEN="<the token from the answer>"
   ```

An account with two-factor sign-in gets a challenge instead of a `token`, as
[Multi-factor authentication](../features/multi-factor-auth.md) describes.

</div>
</div>

### 3. Read the token's header

A token has three parts separated by dots: a header, the claims and the
signature. Decode the header:

```bash
echo "$TOKEN" | cut -d. -f1 | tr '_-' '/+' | base64 -d 2>/dev/null; echo
```

```json
{"alg":"EdDSA","kid":"xW0_1C2TRqU","typ":"JWT"}
```

The `kid` is the same as the key's `kid` in step 1. An instance that signs
with HMAC shows `{"alg":"HS256","typ":"JWT"}` here instead.

### 4. Verify the token in your service

Use one of the [examples below](#verify-a-token).

## The endpoint

```http
GET /.well-known/jwks.json
```

- **Public.** It needs no authentication.
- **Served by the Content API only.** That is port 3002 by default, set by
  `API_LISTEN_ADDR`. The Admin API answers `404` for this path.
- **Format:** an RFC 7517 JWK Set.
- **Caching:** cache it for up to an hour, as `Cache-Control` says. Do not
  fetch it on every request.

| Field | Value | Meaning |
|---|---|---|
| `kty` | `OKP` | Octet key pair, the RFC 8037 family for Ed25519 |
| `crv` | `Ed25519` | The curve |
| `x` | base64url | The raw 32-byte public key |
| `use` | `sig` | A signature key |
| `alg` | `EdDSA` | The signing algorithm |
| `kid` | base64url | Key ID. The same key always has the same `kid`. |

### When the key set is empty

```json
{"keys":[]}
```

An empty set means the instance signs with HMAC instead. That happens in two
cases:

- `JWT_ALG=HS256` is set.
- The key file at `JWT_KEY_PATH` could not be used, and `APP_ENV` is not
  `production`. The file may be unreadable, impossible to create, not valid
  JSON, or hold a key that is the wrong length or does not match its seed.

`APP_ENV` is `production` by default, and in production a key file that
cannot be used stops the engine from starting. HMAC tokens can only be checked
with `JWT_SECRET`, so do not use JWKS validation against such an instance. See
[sign tokens with Ed25519](../how-to/secure-your-instance.md#2-sign-tokens-with-ed25519).

## What a token holds

The claims are the token's second part. These are the claims of a token from
the steps above:

```json
{
  "sub": "59086821-48e8-48e8-bc9b-ed367570f029",
  "email": "you@example.com",
  "roles": ["super_admin"],
  "typ": "session",
  "tv": 1,
  "auth_time": 1797665715,
  "iss": "lyeve-cms",
  "aud": ["lyeve-api"],
  "exp": 1797666615,
  "iat": 1797665715,
  "jti": "a43acef9-3f8c-4e53-87c8-cf005e352a63"
}
```

| Claim | Type | Notes |
|---|---|---|
| `sub` | string | User ID (UUID) |
| `email` | string | The user's email. On an install with several tenants, one address can belong to a different account in each tenant, so identify an account by `sub` |
| `roles` | string[] | The user's roles in the tenant the session acts in |
| `tenant_id` | string | The tenant. Absent for an account with no tenant, such as the first super admin above |
| `typ` | string | `session` for a normal token, `challenge` for one waiting on a second factor |
| `tv` | int | Token version. The instance raises it to end every session of an account, such as after a password or role change |
| `auth_time` | numeric date | When the person signed in. A refreshed token keeps the original time |
| `jti` | string | A unique ID for the token |
| `iss` | string | Always `lyeve-cms` |
| `aud` | string[] | Always `["lyeve-api"]` |
| `iat`, `exp` | numeric date | Issued at and expiry. The lifetime is `JWT_EXPIRY_SECS`, 900 seconds by default |

A numeric date counts seconds since 1970-01-01 UTC.

Three checks matter most to a downstream service:

- **`iss` must equal `lyeve-cms` and `aud` must contain `lyeve-api`.** Reject
  anything else, so a token minted for another audience is not replayed
  against you.
- **`typ` must be `session`.** A `challenge` token means the person entered a
  password and has not cleared MFA yet.
- **`tenant_id` is your isolation boundary.** Never trust a tenant value from
  anywhere but the verified token. See [tenants](../features/tenants.md).

A signature check alone cannot see that an account was disabled or signed out
after the token was issued. Keep `JWT_EXPIRY_SECS` short, so such a token
expires within minutes.

## Verify a token

The steps are the same in any language:

1. Fetch the key set once, then cache it for the `max-age`.
2. Read the token's `kid` header and pick the key with that `kid`.
3. Verify the signature with that key, and accept only the `EdDSA` algorithm.
4. Check `exp`, `iss` and `aud`, and that `typ` is `session`.
5. Read `sub`, `roles` and `tenant_id` from the verified claims.

If you meet a `kid` you do not have, fetch the key set again. Never fall back
to another key.

### Go

```go
package lyeveauth

import (
	"crypto/ed25519"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"net/http"

	"github.com/golang-jwt/jwt/v5"
)

type jwk struct {
	Kty, Crv, X, Kid string
}

// LoadKeys fetches the JWKS and returns kid -> ed25519 public key.
func LoadKeys(jwksURL string) (map[string]ed25519.PublicKey, error) {
	resp, err := http.Get(jwksURL)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	var set struct{ Keys []jwk }
	if err := json.NewDecoder(resp.Body).Decode(&set); err != nil {
		return nil, err
	}

	keys := map[string]ed25519.PublicKey{}
	for _, k := range set.Keys {
		if k.Kty != "OKP" || k.Crv != "Ed25519" {
			continue
		}
		raw, err := base64.RawURLEncoding.DecodeString(k.X)
		if err != nil || len(raw) != ed25519.PublicKeySize {
			continue
		}
		keys[k.Kid] = ed25519.PublicKey(raw)
	}
	return keys, nil
}

// Verify parses and validates a LyEve token. Cache keys between calls.
func Verify(tokenStr string, keys map[string]ed25519.PublicKey) (jwt.MapClaims, error) {
	parser := jwt.NewParser(
		jwt.WithValidMethods([]string{"EdDSA"}),
		jwt.WithIssuer("lyeve-cms"),
		jwt.WithAudience("lyeve-api"),
	)
	claims := jwt.MapClaims{}
	_, err := parser.ParseWithClaims(tokenStr, claims, func(t *jwt.Token) (any, error) {
		kid, _ := t.Header["kid"].(string)
		key, ok := keys[kid]
		if !ok {
			return nil, fmt.Errorf("unknown kid %q", kid)
		}
		return key, nil
	})
	if err != nil {
		return nil, err
	}
	if claims["typ"] != "session" {
		return nil, fmt.Errorf("not a session token")
	}
	return claims, nil
}
```

`WithValidMethods([]string{"EdDSA"})` is the line that matters. It stops a
token from naming `none` or an HMAC algorithm instead.

`Verify` returns the claims of a valid token. A token with a changed signature
fails with `token signature is invalid: ed25519: verification error`.

### Node.js

The `jose` library fetches, caches and picks the key for you:

```js
import { jwtVerify, createRemoteJWKSet } from 'jose';

const JWKS = createRemoteJWKSet(
  new URL('https://lyeve.example.com/.well-known/jwks.json'),
);

export async function verify(token) {
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: 'lyeve-cms',
    audience: 'lyeve-api',
    algorithms: ['EdDSA'],
  });
  if (payload.typ !== 'session') throw new Error('not a session token');
  return payload; // { sub, roles, tenant_id, ... }
}
```

`createRemoteJWKSet` fetches the key set on first use. It fetches it again
when it meets an unknown `kid`.

## Key rotation

The signing key lives in the file at `JWT_KEY_PATH`
(`/var/lib/lyeve/jwt_key.json` by default). LyEve creates the file on first
start when it is missing. To rotate the key, replace the file and restart.

The instance verifies with one key at a time. After the restart it refuses
every token signed with the old key, and new tokens carry the new `kid`. A
service that fetches the key set again on an unknown `kid` picks up the new
key with no change. A service keeps accepting a token signed with the old key
until the token expires or the service fetches the key set again.

## Related

- [Harden your instance](../how-to/secure-your-instance.md): signing, secrets
  and token lifetimes.
- [Roles and permissions](../guides/user/roles-and-permissions.md): what the
  roles in a token mean.
- [Sign-in options](oauth-sso.md): every way a person gets a token.
