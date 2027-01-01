---
title: Deploy on Kubernetes
description: "Deploy the engine and LyEve Console on Kubernetes with replicas, a shared signing key, probes and a Gateway API route."
sidebar:
  order: 15
---

LyEve runs on Kubernetes as two Deployments, one per image:

- `ghcr.io/lyeve-labs/lyeve-core`, the engine: the Admin API on **3001**, and the Content API and
  `/.well-known/jwks.json` on **3002**.
- `ghcr.io/lyeve-labs/lyeve-console`, LyEve Console: a Node server on **3002** that calls the
  engine for the browser. It holds no database connection.

:::tip[Best for]
- **Several engine replicas** behind one Gateway, with rolling deploys and no downtime.
- **A cluster you already run**, with its secret store and certificate manager.
:::

The database is external. Point `DATABASE_URL` at PostgreSQL 15 to 18, MySQL 8.0 (8.0.14 or
later) or 8.4, or SQL Server, managed or running in the cluster. The manifests below also expect
a Redis and an S3-compatible bucket, because more than one engine replica needs both. To run one
replica with neither, see [One replica](#one-replica).

You install in six steps, each a section below:

1. Create the namespace, settings and secrets ([Configuration and secrets](#configuration-and-secrets)).
2. Create the token signing key ([The signing key](#the-signing-key)).
3. Start the engine ([Engine Deployment and Service](#engine-deployment-and-service)).
4. Start the console and its engine proxy ([Console Deployment and Service](#console-deployment-and-service)).
5. Route traffic to both ([Gateway](#gateway)).
6. Check the install and create the first administrator ([Verify](#verify)).

Replace every value marked `# cluster-specific` before you apply a manifest.

## Topology

| Workload | Image | Ports | Reached through |
|---|---|---|---|
| `lyeve-core` | `ghcr.io/lyeve-labs/lyeve-core` | 3001, 3002 | The Gateway: `/api` on the admin host, everything on the API host |
| `lyeve-console` | `ghcr.io/lyeve-labs/lyeve-console` | 3002 | The Gateway: the admin host |
| `lyeve-engine-proxy` | `caddy:2` | 8080 | The console's server, inside the cluster only |

Every Service is `ClusterIP`. Only the Gateway faces the internet. Give port 3001 no public
host or `LoadBalancer` of its own: the admin host routes `/api/admin` to it for the browser, and
the engine proxy does for the console's server.

## What more than one replica needs

| Shared state | Setting |
|---|---|
| The token signing key | The same key file on every pod, from a Secret. [Below](#the-signing-key) |
| Sessions, sign-in lockouts and MFA limits | `CACHE_DRIVER=redis` and `REDIS_URL`. Without them a refresh that reaches another pod answers `401` and logs the user out |
| The per-IP rate limit | `RATE_LIMIT_BACKEND=redis`. Without it each pod admits the full limit |
| Uploaded media | An S3-compatible bucket, set with `STORAGE_S3_*` before the first start. See [Object storage](../features/object-storage.md) |
| First-run setup | `LYEVE_SETUP_TOKEN`. Without it each pod prints its own token and setup works only on that pod |

The engine logs at boot whether sessions are shared: look for the `refresh token store` line.
The Redis cache and the Redis rate limit are included free on every install.
[Scaling](../scaling/index.md) lists the rest of what is shared and what is per replica.

## Configuration and secrets

Non-secret settings go in a ConfigMap and secrets in a Secret. The engine takes both with
`envFrom`, so every key becomes an environment variable. All settings are on
[Configuration](../reference/configuration.md).

The Secret holds five values you generate yourself. The placeholder of each names the command
that makes it. Use a different value for each:

- `JWT_SECRET` is the engine's signing secret.
- `ENCRYPTION_KEY` encrypts the credentials the engine stores. It must differ from `JWT_SECRET`.
- `LYEVE_AUDIT_HMAC_KEY` seals the audit log's hash chain. It must be exactly 64 hex characters.
- `LYEVE_CONSOLE_KEY` is shared with the console, which signs its calls to the engine with it.
- `LYEVE_SETUP_TOKEN` is the token you type on the console's setup page. It must be at least
  16 characters.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: lyeve
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: lyeve-config
  namespace: lyeve
data:
  RATE_LIMIT_RPS: "100"
  RATE_LIMIT_BACKEND: "redis"
  CACHE_DRIVER: "redis"
  SECURE_COOKIE: "true"
  JWT_EXPIRY_SECS: "900"
  DATABASE_MAX_CONNECTIONS: "20"
  CORS_ORIGINS: "https://admin.example.com"     # cluster-specific
  LYEVE_CONSOLE_URL: "https://admin.example.com" # cluster-specific: the links the engine emails open here
  TRUSTED_PROXIES: "10.0.0.0/8"                 # cluster-specific: your pod network CIDR
  STORAGE_S3_BUCKET: "lyeve-media"              # cluster-specific
  STORAGE_S3_REGION: "us-east-1"                # cluster-specific
  LYEVE_PLUGINS: ""                             # empty starts every licensed feature
---
apiVersion: v1
kind: Secret
metadata:
  name: lyeve-secrets
  namespace: lyeve
type: Opaque
stringData:
  DATABASE_URL: "postgres://lyeve:<password>@db-host:5432/lyeve?sslmode=require"  # cluster-specific
  REDIS_URL: "redis://redis.lyeve.svc:6379/0"   # cluster-specific
  JWT_SECRET: "<openssl rand -hex 32>"
  ENCRYPTION_KEY: "<a different openssl rand -hex 32>"
  LYEVE_AUDIT_HMAC_KEY: "<openssl rand -hex 32>"
  LYEVE_CONSOLE_KEY: "<openssl rand -hex 32>"
  LYEVE_SETUP_TOKEN: "<openssl rand -hex 24>"
  STORAGE_S3_KEY: "<access key id>"             # cluster-specific
  STORAGE_S3_SECRET: "<secret access key>"      # cluster-specific
  LYEVE_LICENSE_KEY: ""                         # empty runs the free features only
```

1. Save the manifest above as `config.yaml`.
2. Replace each placeholder in angle brackets and each value marked `# cluster-specific`.
3. Apply it:

   ```bash
   kubectl apply -f config.yaml
   ```

   kubectl prints one line per object:

   ```text
   namespace/lyeve created
   configmap/lyeve-config created
   secret/lyeve-secrets created
   ```

`APP_ENV` is absent because it defaults to `production`, which refuses a weak configuration.
[Configuration](../reference/configuration.md#what-production-refuses) lists every check.

`TRUSTED_PROXIES` names the CIDRs that the Gateway's proxy pods and the
[engine proxy](#console-deployment-and-service) connect from. Your pod network CIDR covers both.
The engine reads `X-Forwarded-For` only from those addresses. Without it every request counts as
the proxy's, and the per-IP limits apply to all users together. Once it is set, the engine
ignores `X-Forwarded-Proto` from anything else. A range that misses the proxy pods therefore gets
a redirect to HTTPS on every request.

`LYEVE_CONSOLE_KEY` is shared with the console Deployment below. The console signs each call with
the browser's address, so sign-in limits count each user rather than the console pods.

Do not commit a real Secret. Render it from a secret manager the cluster trusts, such as
external-secrets, Sealed Secrets or SOPS. For MySQL or SQL Server, use the matching URL. The
engine reads the database type from it.

## The signing key

The engine signs tokens with an Ed25519 key that it creates on first boot at `JWT_KEY_PATH`
(default `/var/lib/lyeve/jwt_key.json`). On a pod's own filesystem that key is lost on every
restart, and each replica creates a different one, so a token from one pod fails on another.
Give every pod the same key from a Secret.

Generate the key file once with OpenSSL, and store it as a Secret. The commands write
`ed25519.pem` and `jwt_key.json` in the current directory. kubectl then prints
`secret/lyeve-jwt-key created`.

```bash
openssl genpkey -algorithm ed25519 -out ed25519.pem
seed=$(openssl pkey -in ed25519.pem -outform DER | tail -c 32 | base64)
pub=$(openssl pkey -in ed25519.pem -pubout -outform DER | tail -c 32 | base64)
kid=$(openssl pkey -in ed25519.pem -pubout -outform DER | tail -c 32 \
  | openssl dgst -sha256 -binary | head -c 8 | base64 | tr '+/' '-_' | tr -d '=')
printf '{"seed":"%s","public_key":"%s","kid":"%s","created_at":"%s"}\n' \
  "$seed" "$pub" "$kid" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" > jwt_key.json

kubectl -n lyeve create secret generic lyeve-jwt-key --from-file=jwt_key.json
```

The file holds four fields. `seed` and `public_key` are the key pair, `kid` is the key id the
JWKS document shows, and `created_at` is when you made it. Keep `ed25519.pem` and
`jwt_key.json` in your secret store, then delete the local copies. A new key ends every session.

In production the engine refuses to start when group or others can read the key file. A Secret
volume is group-readable once the pod sets `fsGroup`. The Deployment below therefore copies the
key into an `emptyDir` with mode `0600` before the engine starts.

## Engine Deployment and Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lyeve-core
  namespace: lyeve
spec:
  replicas: 2
  strategy: { type: RollingUpdate }
  selector:
    matchLabels: { app: lyeve-core }
  template:
    metadata:
      labels: { app: lyeve-core }
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        runAsGroup: 65532
        fsGroup: 65532
        seccompProfile: { type: RuntimeDefault }
      # The engine waits PRESTOP_DRAIN_SECS (5) and then lets requests finish
      # for up to GRACEFUL_SHUTDOWN_SECS (60). Give it that long.
      terminationGracePeriodSeconds: 70
      initContainers:
        - name: signing-key
          image: busybox:1.36
          command: ["sh", "-c", "cp /key/jwt_key.json /state/jwt_key.json && chmod 0600 /state/jwt_key.json"]
          volumeMounts:
            - { name: jwt-key, mountPath: /key, readOnly: true }
            - { name: state, mountPath: /state }
      containers:
        - name: lyeve-core
          image: ghcr.io/lyeve-labs/lyeve-core:0.70.1   # cluster-specific: pin a release
          ports:
            - { name: admin, containerPort: 3001 }
            - { name: api, containerPort: 3002 }
          envFrom:
            - configMapRef: { name: lyeve-config }
            - secretRef: { name: lyeve-secrets }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: state, mountPath: /var/lib/lyeve }
            - { name: tmp, mountPath: /tmp }
          startupProbe:
            httpGet: { path: /startup, port: admin }
            periodSeconds: 2
            failureThreshold: 60
          livenessProbe:
            httpGet: { path: /healthz, port: admin }
            periodSeconds: 15
          readinessProbe:
            httpGet: { path: /readyz, port: admin }
            periodSeconds: 10
          resources:
            requests: { cpu: 250m, memory: 512Mi }
            limits: { memory: 1Gi }
      volumes:
        - name: jwt-key
          secret: { secretName: lyeve-jwt-key, defaultMode: 0440 }
        - name: state
          emptyDir: {}
        - name: tmp
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: lyeve-core
  namespace: lyeve
spec:
  selector: { app: lyeve-core }
  ports:
    - { name: admin, port: 3001, targetPort: admin }
    - { name: api, port: 3002, targetPort: api }
```

1. Save the manifest above as `engine.yaml`, with the image tag of the release you run.
2. Apply it and wait for the pods:

   ```bash
   kubectl apply -f engine.yaml
   kubectl -n lyeve rollout status deploy/lyeve-core
   ```

   kubectl ends with:

   ```text
   deployment.apps/lyeve-core created
   service/lyeve-core created
   deployment "lyeve-core" successfully rolled out
   ```

Every pod applies pending migrations when it starts, under a database lock, so pods that start
together apply each migration once. A pod waits up to three minutes for another pod's
migrations before it gives up. [Scaling](../scaling/index.md) covers schema changes and caches
across replicas.

### Probes

Both listeners serve three probes at the root. They need no authentication, and they answer
over plain HTTP even with `SECURE_COOKIE=true`.

| Path | Probe |
|---|---|
| `/startup` | Startup. `200` once every check has passed once |
| `/healthz` | Liveness. `503` when the database does not answer a ping |
| `/readyz` | Readiness. `503` while starting, while shutting down, when the database is unreachable, or when less than 100 MiB is free on the uploads path |

On shutdown `/readyz` turns `503` for `PRESTOP_DRAIN_SECS` first, so the Service stops sending
traffic before the pod stops accepting it. Do not probe `/api/admin/health` or `/api/v1/health`.
Both need authentication and answer `401`. With `TLS_CERT_FILE` set the listeners speak TLS, so
add `scheme: HTTPS` to each probe.

### gRPC ports

The image also exposes **3003** and **3004** for the [gRPC API](../features/grpc-api.md), which
needs a license with the `grpc` feature. The listener binds loopback until told otherwise. To
open it, add two keys to the ConfigMap and two ports to the container and the Service:

```yaml
# lyeve-config ConfigMap, under data:
GRPC_ADDR: "0.0.0.0:3003"
GRPC_HEALTH_ADDR: "0.0.0.0:3004"
```

```yaml
# lyeve-core container, under ports:
- { name: grpc, containerPort: 3003 }
- { name: grpc-health, containerPort: 3004 }
```

```yaml
# lyeve-core Service, under spec.ports:
- { name: grpc, port: 3003, targetPort: grpc }
- { name: grpc-health, port: 3004, targetPort: grpc-health }
```

The gRPC listener speaks plaintext HTTP/2. Terminate TLS at the Gateway and route to port 3003
with a GRPCRoute, or keep it inside the cluster. Port 3004 is for probes, not a public route.

Give the GRPCRoute a host of its own. When an HTTPRoute and a GRPCRoute share a hostname on one
Gateway listener, the listener accepts only one of them. The API host therefore cannot serve
both. The route attaches to the `https-grpc` listener of the [Gateway](#gateway).

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute                                       # delete this route without the gRPC API
metadata:
  name: lyeve-grpc
  namespace: lyeve
spec:
  parentRefs: [{ name: lyeve, sectionName: https-grpc }]
  hostnames: ["grpc.example.com"]                     # cluster-specific
  rules:
    - backendRefs: [{ name: lyeve-core, port: 3003 }]
```

## Console Deployment and Service

An install made from this page before the console's image moved to `lyeve-console` named the
Deployment, its container, the Service and the route `lyeve-admin`. Those objects keep working
under that name. In each upgrade command below, use the name of the object you created.

The console reads these settings:

- `ORIGIN` is the public address people open the console at.
- `CORE_INTERNAL_URL` and `CORE_API_INTERNAL_URL` are where the console's server reaches the
  engine. Both name the engine proxy below.
- `ADDRESS_HEADER` and `XFF_DEPTH` tell the console which header carries the browser's address
  and how many proxies stand in front of it, here the Gateway alone. With an `https` `ORIGIN`
  the console refuses to start without `ADDRESS_HEADER`.
- `LYEVE_CONSOLE_KEY` is the value from the `lyeve-secrets` Secret.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lyeve-console
  namespace: lyeve
spec:
  replicas: 1
  selector:
    matchLabels: { app: lyeve-console }
  template:
    metadata:
      labels: { app: lyeve-console }
    spec:
      containers:
        - name: lyeve-console
          image: ghcr.io/lyeve-labs/lyeve-console:0.36.0   # cluster-specific: pin a release
          ports:
            - { name: http, containerPort: 3002 }
          env:
            - { name: ORIGIN, value: "https://admin.example.com" }                 # cluster-specific
            # The engine proxy below, inside the cluster. Never the public address.
            - { name: CORE_INTERNAL_URL, value: "http://lyeve-engine-proxy.lyeve.svc:8080" }
            - { name: CORE_API_INTERNAL_URL, value: "http://lyeve-engine-proxy.lyeve.svc:8080" }
            - { name: ADDRESS_HEADER, value: "X-Forwarded-For" }
            - { name: XFF_DEPTH, value: "1" }
            - name: LYEVE_CONSOLE_KEY
              valueFrom:
                secretKeyRef: { name: lyeve-secrets, key: LYEVE_CONSOLE_KEY }
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 10
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 256Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: lyeve-console
  namespace: lyeve
spec:
  selector: { app: lyeve-console }
  ports:
    - { name: http, port: 80, targetPort: http }
```

The console's `/readyz` answers `503` while the console cannot reach the engine.

Point the console at the engine inside the cluster rather than through its own public address.
Its server sends every `/api/*` call to `CORE_INTERNAL_URL`. The API reference page sends the
calls it runs under `/api/v1` to `CORE_API_INTERNAL_URL`, and the console refuses to start
without that one. Both name a small proxy, the engine proxy. It routes `/api/admin` to port 3001
and the rest of `/api` to 3002, and tells the engine the browser's side was HTTPS. The
`lyeve-core` Service cannot take its place, for two reasons. Each of its ports serves only half
of `/api`, and with `SECURE_COOKIE=true` the engine answers a plain HTTP call with a redirect.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: lyeve-engine-proxy
  namespace: lyeve
data:
  Caddyfile: |
    :8080 {
      handle /api/admin/* {
        reverse_proxy lyeve-core.lyeve.svc:3001 {
          header_up X-Forwarded-Proto https
        }
      }
      handle {
        reverse_proxy lyeve-core.lyeve.svc:3002 {
          header_up X-Forwarded-Proto https
        }
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lyeve-engine-proxy
  namespace: lyeve
spec:
  replicas: 1
  selector:
    matchLabels: { app: lyeve-engine-proxy }
  template:
    metadata:
      labels: { app: lyeve-engine-proxy }
    spec:
      containers:
        - name: caddy
          image: caddy:2
          ports:
            - { name: http, containerPort: 8080 }
          volumeMounts:
            - { name: config, mountPath: /etc/caddy }
          resources:
            requests: { cpu: 25m, memory: 32Mi }
            limits: { memory: 128Mi }
      volumes:
        - name: config
          configMap: { name: lyeve-engine-proxy }
---
apiVersion: v1
kind: Service
metadata:
  name: lyeve-engine-proxy
  namespace: lyeve
spec:
  selector: { app: lyeve-engine-proxy }
  ports:
    - { name: http, port: 8080, targetPort: http }
```

Give the proxy no route on the Gateway. Only the console's server calls it.

1. Save the console manifest as `console.yaml` and the proxy manifest as `engine-proxy.yaml`.
2. Apply both and wait for the console:

   ```bash
   kubectl apply -f engine-proxy.yaml -f console.yaml
   kubectl -n lyeve rollout status deploy/lyeve-console
   ```

   kubectl ends with:

   ```text
   configmap/lyeve-engine-proxy created
   deployment.apps/lyeve-engine-proxy created
   service/lyeve-engine-proxy created
   deployment.apps/lyeve-console created
   service/lyeve-console created
   deployment "lyeve-console" successfully rolled out
   ```

The console runs as one replica. It renews a session by trading the session's refresh token
with the engine. A token traded again within ten seconds gets the same new token, so two
replicas renewing one session at the same moment keep it. A token that comes back after those
ten seconds ends the session. A replica that renews with a stale token therefore signs the user
out. To run more than one, the Gateway must pin each browser to one replica with a cookie.
[What the Gateway must do](#what-the-gateway-must-do) says where that is set.

## Gateway

Route traffic with the [Gateway API](https://gateway-api.sigs.k8s.io/): one Gateway with an
HTTPS listener per host, and one HTTPRoute per host. Each listener names its hostname, because
cert-manager issues a certificate only for a listener that does. A listener on port 80 redirects
plain HTTP to HTTPS. Install the Gateway API CRDs from the standard
channel and an implementation of your choice first. Its GatewayClass name goes in
`gatewayClassName`.

The browser loads the console and also calls the engine on the console's own origin, so the
admin host routes by path. The Gateway matches the longest prefix first.

| Host | Path | Service |
|---|---|---|
| admin | `/api/admin` | `lyeve-core` 3001 |
| admin | `/api` | `lyeve-core` 3002 |
| admin | `/.well-known` | `lyeve-core` 3002 |
| admin | `/` | `lyeve-console` 80 |
| api | `/` | `lyeve-core` 3002 |

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: lyeve
  namespace: lyeve
  annotations: {}                                     # cluster-specific: cert-manager issuer, etc.
spec:
  gatewayClassName: nginx                             # cluster-specific
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https-admin
      protocol: HTTPS
      port: 443
      hostname: admin.example.com                     # cluster-specific
      tls: { mode: Terminate, certificateRefs: [{ name: lyeve-tls }] }  # cluster-specific
    - name: https-api
      protocol: HTTPS
      port: 443
      hostname: api.example.com                       # cluster-specific
      tls: { mode: Terminate, certificateRefs: [{ name: lyeve-tls }] }  # cluster-specific
    - name: https-grpc                                # delete this listener without the gRPC API
      protocol: HTTPS
      port: 443
      hostname: grpc.example.com                      # cluster-specific
      tls: { mode: Terminate, certificateRefs: [{ name: lyeve-grpc-tls }] }  # cluster-specific
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: lyeve-https-redirect
  namespace: lyeve
spec:
  parentRefs: [{ name: lyeve, sectionName: http }]
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect: { scheme: https, statusCode: 301 }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: lyeve-console
  namespace: lyeve
spec:
  parentRefs: [{ name: lyeve, sectionName: https-admin }]
  hostnames: ["admin.example.com"]                    # cluster-specific
  rules:
    - matches: [{ path: { type: PathPrefix, value: /api/admin } }]
      backendRefs: [{ name: lyeve-core, port: 3001 }]
    - matches: [{ path: { type: PathPrefix, value: /api } }]
      backendRefs: [{ name: lyeve-core, port: 3002 }]
    - matches: [{ path: { type: PathPrefix, value: /.well-known } }]
      backendRefs: [{ name: lyeve-core, port: 3002 }]
    - matches: [{ path: { type: PathPrefix, value: / } }]
      backendRefs: [{ name: lyeve-console, port: 80 }]
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: lyeve-api
  namespace: lyeve
spec:
  parentRefs: [{ name: lyeve, sectionName: https-api }]
  hostnames: ["api.example.com"]                      # cluster-specific
  rules:
    - matches: [{ path: { type: PathPrefix, value: / } }]
      backendRefs: [{ name: lyeve-core, port: 3002 }]
```

1. Save the manifest above as `gateway.yaml`. Without the gRPC API, delete the `https-grpc`
   listener.
2. Apply it with `kubectl apply -f gateway.yaml`. kubectl prints:

   ```text
   gateway.gateway.networking.k8s.io/lyeve created
   httproute.gateway.networking.k8s.io/lyeve-https-redirect created
   httproute.gateway.networking.k8s.io/lyeve-console created
   httproute.gateway.networking.k8s.io/lyeve-api created
   ```

3. Apply the GRPCRoute from [gRPC ports](#grpc-ports) too if you use the gRPC API.

TLS is terminated at the Gateway, which must send `X-Forwarded-Proto: https` to the engine.
With `SECURE_COOKIE=true` the engine redirects any request that does not carry it, so TLS is not
optional here. NGINX Gateway Fabric sends the header on every request. On another
implementation, check that it does.

### What the Gateway must do

Three things LyEve needs are missing from the Gateway API standard channel or left to each
implementation, so you set them with your implementation's own settings.

**A request body limit large enough for imports and uploads.** The largest
[bulk import](../features/bulk-import.md#a-file-over-50-mib) request is 70,953,644 bytes, so the
limit must be at least 68 MiB. Two routes take more. A Gateway that stops at 68 MiB refuses them
with `413`:

- [Importing a tenant backup](../how-to/backup-and-restore.md) takes a dump of up to 500 MiB.
- A [multipart upload](../features/object-storage.md#upload-from-the-client) part may be up to
  5 GiB.

Raise the limit to the largest body you send through this Gateway, or keep each part under
68 MiB.

**One console replica, unless the Gateway pins a session to one replica.** The console
section above explains how two replicas can sign users out. The Gateway API's own field for
cookie session persistence is in its experimental channel only. It needs the experimental CRDs,
and it may change. Keep `replicas: 1` on the console unless your implementation pins each
browser to one replica with a cookie.

**A read timeout longer than the slowest answer.** Importing a 500 MiB tenant backup runs for
minutes before the engine answers. A Gateway that stops waiting first answers `504` while the
import keeps running. Allow it several minutes.

### Example: NGINX Gateway Fabric

NGINX Gateway Fabric refuses a request body over 1 MiB by default. A ClientSettingsPolicy on the
Gateway raises the limit for every route attached to it. Apply each policy below with
`kubectl apply -f <file>`, as you did the Gateway:

```yaml
apiVersion: gateway.nginx.org/v1alpha1
kind: ClientSettingsPolicy
metadata:
  name: lyeve-body-size
  namespace: lyeve
spec:
  targetRef:
    group: gateway.networking.k8s.io
    kind: Gateway
    name: lyeve
  body:
    maxSize: "68m"
```

NGINX Gateway Fabric also waits only 60 seconds for the engine to answer by default. A
ProxySettingsPolicy on the Gateway raises that for every route.

```yaml
apiVersion: gateway.nginx.org/v1alpha1
kind: ProxySettingsPolicy
metadata:
  name: lyeve-timeouts
  namespace: lyeve
spec:
  targetRefs:
    - { group: gateway.networking.k8s.io, kind: Gateway, name: lyeve }
  timeout:
    read: "10m"
```

For more than one console replica, NGINX Gateway Fabric reads the experimental
`sessionPersistence` field with `type: Cookie` on the admin route's `/` rule. It needs the
experimental CRDs and the controller's experimental features turned on. Other implementations
have their own body limit and session persistence settings. Look them up in that
implementation's documentation.

## Verify

1. Check that the engine shares sessions between its pods:

   ```bash
   kubectl -n lyeve logs deploy/lyeve-core | grep 'refresh token store'
   ```

   With Redis connected, the line says sessions are shared:

   ```json
   {"time":"2026-12-17T14:34:32.753780925Z","level":"INFO","msg":"refresh token store: shared cache backend, sessions are shared between replicas","ttl_secs":2592000}
   ```

   A line that says `sessions are not shared between replicas` means the engine is not using Redis for sessions.
   Check `CACHE_DRIVER` and `REDIS_URL`.

2. Fetch the public signing key through the Gateway:

   ```bash
   curl https://api.example.com/.well-known/jwks.json
   ```

   ```json
   {"keys":[{"kty":"OKP","crv":"Ed25519","x":"UkRaoVHRE4FilFZ59bqKImSFbQOWUlvoYtMy0eK3Rnc","use":"sig","alg":"EdDSA","kid":"xW0_1C2TRqU"}]}
   ```

   `kid` is the `kid` in your `jwt_key.json`. Run the command a few times: every pod answers
   with the same key.

3. Ask the engine whether it waits for its first administrator:

   ```bash
   curl https://admin.example.com/api/admin/setup
   ```

   ```json
   {"setup_required":true,"token_source":"env"}
   ```

   `token_source` is `env` because the token comes from `LYEVE_SETUP_TOKEN` in the Secret.

4. Read the setup token back from the Secret if you no longer have it:

   ```bash
   kubectl -n lyeve get secret lyeve-secrets -o jsonpath='{.data.LYEVE_SETUP_TOKEN}' | base64 -d
   ```

5. Open `https://admin.example.com`. Until the first account exists, every page opens
   **Set up LyEve**, with the form **Create the first super admin**.
6. Enter the setup token in **Setup token**, then your **Email**, **Password** and **Confirm
   password**.
7. Select **Create super admin account**. The console signs you in and opens the **Dashboard**.

Once the account exists, `/api/admin/setup` answers `{"setup_required":false}`.

## One replica

A single engine pod needs no Redis and no bucket. It keeps its signing key and its media on two
persistent volumes instead.

1. In `config.yaml`, remove `CACHE_DRIVER`, `RATE_LIMIT_BACKEND`, `REDIS_URL` and every
   `STORAGE_S3_*` key, then apply it again.
2. Create two `ReadWriteOnce` claims, `lyeve-state` for the key and `lyeve-uploads` for media:

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: lyeve-state
     namespace: lyeve
   spec:
     accessModes: ["ReadWriteOnce"]
     resources: { requests: { storage: 1Gi } }
   ---
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: lyeve-uploads
     namespace: lyeve
   spec:
     accessModes: ["ReadWriteOnce"]
     resources: { requests: { storage: 10Gi } }
   ```

3. In `engine.yaml`, set `replicas: 1` and `strategy: { type: Recreate }`. A `ReadWriteOnce`
   claim cannot attach to the new pod while the old one holds it.
4. Remove the `signing-key` init container and the `jwt-key` volume. You need no
   `lyeve-jwt-key` Secret either.
5. Mount the claims in place of the `state` emptyDir:

   ```yaml
   # lyeve-core pod template, under spec:
   containers:
     - name: lyeve-core
       volumeMounts:
         - { name: state, mountPath: /var/lib/lyeve }
         - { name: uploads, mountPath: /app/uploads }
         - { name: tmp, mountPath: /tmp }
   volumes:
     - name: state
       persistentVolumeClaim: { claimName: lyeve-state }
     - name: uploads
       persistentVolumeClaim: { claimName: lyeve-uploads }
     - name: tmp
       emptyDir: {}
   ```

6. Apply `engine.yaml`. On its first start the engine creates its key on the state volume.

Without Redis, refresh tokens live in the pod's memory. Every restart or rollout therefore signs
everyone out once their access token expires, after `JWT_EXPIRY_SECS`.

## Upgrading to engine 0.70

Go straight to 0.70.1. It is 0.70.0 with one fix, for text made of links inside links, which could
hold a processor for seconds. It adds no step of its own.

Before you upgrade, make sure the Secret holds `LYEVE_CONSOLE_KEY`. The engine no longer reads
`ADMIN_CONSOLE_KEY` or `ADMIN_CONSOLE_KEY_PREVIOUS`. With only an old name set, it starts with no
console key and logs a warning. Sign-in limits then count everyone who uses the console as one
client. This prints the names the Secret holds, without their values:

```bash
kubectl -n lyeve get secret lyeve-secrets -o go-template='{{range $name, $value := .data}}{{$name}}{{"\n"}}{{end}}'
```

When it lists `ADMIN_CONSOLE_KEY` and no `LYEVE_CONSOLE_KEY`, add the new name with the same value.
Do the same for `ADMIN_CONSOLE_KEY_PREVIOUS` if you set it:

```bash
key=$(kubectl -n lyeve get secret lyeve-secrets -o jsonpath='{.data.ADMIN_CONSOLE_KEY}')
kubectl -n lyeve patch secret lyeve-secrets --type merge -p "{\"data\":{\"LYEVE_CONSOLE_KEY\":\"$key\"}}"
```

The console Deployment has to name the new key in its `env` entry and its `secretKeyRef`, as the
manifest above does. Change that before you remove the old name from the Secret.

Rename a custom role called `site_member` before the upgrade too. The engine now reserves that
name, and an account that holds it and no other role cannot sign in.

What else changes:

- Every caller below admin needs read access to a content type to set a relation to it, or the
  write answers `422`. An API key needs a scope such as `content.category:read`, the type in its
  `schemas` list when it has one, and a role that may read the type.
- On MySQL and SQL Server, a filter on a text field with options matches the exact value, as on
  PostgreSQL.
- An OpenAI-compatible AI provider has to accept the `stream_options` field.
- `POST /api/admin/ai/assist/flow` and `POST /api/admin/ai/assist/flow/explain` are removed and
  answer `404`.
- With `BACKPRESSURE_ENABLED`, a refusal for want of a database connection carries
  `X-Shedding-Reason: database_wait` and the code `DATABASE_BUSY`, where it carried
  `pool_pressure`. `BACKPRESSURE_POOL_PRESSURE_THRESHOLD` has no effect.
- A public delivery request with a language tag in `locale` answers `404`, where it answered
  `400`.
- Changing an account's roles ends its sessions.

After the upgrade, have an admin check the **Preview address** and **Allowed origin** of each
builder site once, because an address stored earlier stays as it was. The site setting
`preview_ttl_seconds` has no effect, and a preview token lives ten minutes.
[Docker Compose](docker-compose.md#upgrading-to-engine-070) explains each step.

An install made before the rename names its console Deployment and container `lyeve-admin`. Use
that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.70.1
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.36.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to engine 0.69.2

Engine 0.69.2 fixes the relay settings saved from the **Email** feature's settings. An earlier
release stored them under names the relay never read, so that relay sent no mail. At start,
0.69.2 moves them to `SMTP_HOST` and the other relay settings, and encrypts the user name and
password. The relay uses the moved settings after the next restart, or after you next save a
setting.

When a relay is already set, in the environment or under **Fallback transport**, the engine
removes the old settings and keeps that relay. Without `ENCRYPTION_KEY` the engine cannot
encrypt a saved password, so it removes the password and logs a warning. Enter the password
again after you set the key.

## Upgrading to engine 0.69.1 and console 0.35.0

Upgrade the engine to 0.69.0 or later before the console, or with it. From 0.69.0 the engine
asks the signed-in person to confirm these writes, and console 0.35.0 sends that confirmation:

- creating an API key
- creating a SCIM connection or rotating its token
- deleting a tenant
- creating a super admin or granting the role
- setting another account's password

An older engine refuses the confirmation on the API key and SCIM writes. A script that makes
one of these writes adds `current_password` to its request body, or `mfa_code` when its account
has two-factor authentication. A request made with an API key or an admin token cannot make
them.

Engine 0.69.0 and later log one warning at start when the database user holds rights beyond its
own database. [Create a database user](database-user.md#the-warning-at-start) shows how to give
the engine a user of its own. An install made before the rename names its console Deployment
and container `lyeve-admin`. Use that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.69.1
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.35.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to engine 0.68.0 and console 0.34.0

Upgrade the engine first and the console once the engine is ready. Console 0.34.0 sets field
keys that only engine 0.68.0 knows, such as the slug type, Read-only and indexes over several
fields.

Before you upgrade:

- Check `LYEVE_AUDIT_HMAC_KEY` in the Secret. In production the engine refuses to start when it
  is 64 characters that are not hexadecimal, such as a base64 key. Engine 0.67.0 accepted such a
  key and signed the audit chain with a key of zeros. Set a key from `openssl rand -hex 32`,
  then rehash the chain with 64 zeros as `previous_key`.
- On SQL Server Standard or Express, plan a window. The first start rebuilds each unique field
  index beside the old one, offline, and holds writes to the table until it commits.

What else changes:

- The engine answers `431` when a request line and its headers pass 64 KiB. No setting changes
  it.
- Five optional settings for the ConfigMap delete old rows: `BULK_IMPORT_ROW_RETENTION_DAYS`,
  `RECOMMENDATIONS_BEHAVIOR_RETENTION_DAYS`, `SEARCH_ANALYTICS_RETENTION_DAYS`,
  `WAF_VIOLATION_RETENTION_DAYS` and `WEBHOOK_DELIVERY_RETENTION_DAYS`. Unset, every row stays.
- While old and new pods run side by side, a realtime event reaches only the pods of its own
  version.
- The gRPC listener closes a connection with no stream after 5 minutes, and the GraphQL
  subscription socket takes at most 100 sockets per client address.
- Console 0.34.0 no longer reads `RATE_LIMIT_AUTH_WINDOW_MS` or `RATE_LIMIT_AUTH_MAX_ATTEMPTS`.
- Engine 0.68.0 and console 0.34.0 still read `ADMIN_CONSOLE_KEY`.

[Docker Compose](docker-compose.md#upgrading-to-engine-0680-and-console-0340) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`. Use
that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.68.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.34.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to engine 0.67.0 and console 0.33.1

Upgrade the engine first and the console once the engine is ready. Console 0.33.1 drafts flows
in the assistant panel only with engine 0.67.0. An older engine refuses every assistant prompt
sent while a flow is open.

Console 0.33.1 is console 0.33.0 built on Node 26.15.1, which fixes a critical flaw in JSON
parsing that a crafted request could use to run code. A console already on 0.33.0 moves to
0.33.1 by its image tag alone.

Before you upgrade:

- Find each published flow whose public HTTP trigger reaches an `api.call` or `content.fill`
  node with `auth: caller`. Switch the node to `auth: none` or `auth: variable`, and publish
  the flow again. Such a flow fails when it runs on 0.67.0.
- Purge what a CDN cached from flows. A flow answer now keeps the engine's security headers
  and is served under a sandboxed content security policy.

What else changes:

- The engine adds one optional setting for the ConfigMap, `FLOW_EXPRESSION_MEMORY_BYTES`. It is
  the memory that the flow expressions of every run in a pod share, 256 MiB by default.
- Testing or publishing a flow that reaches a datasource or a secret needs an admin signed in
  with a session. An editor, an admin token or an API key gets `403`.
- The upgrade removes the `before_` events from stored webhooks.
- With `SECURE_COOKIE=true` behind a Gateway that ends TLS, the engine's calls to its own API
  now pass whether or not `TRUSTED_PROXIES` lists loopback.
- Since console 0.32.0 the console also reaches the engine through its own public address. The
  [engine proxy](#console-deployment-and-service) inside the cluster stays the shorter hop.

[Docker Compose](docker-compose.md#upgrading-to-engine-0670-and-console-0331) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`. Use
that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.67.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.33.1
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to console 0.31.0

Console 0.31.0 runs in front of engine 0.66.0, so only the console image changes. From an
older engine, the 0.66.0 section below comes first. It adds no setting and refuses none that
0.30.0 accepts, so the Secret and the ConfigMap stay as they are. The console still cannot
reach the engine through its own public address. Keep `CORE_INTERNAL_URL` and
`CORE_API_INTERNAL_URL` on the [engine proxy](#console-deployment-and-service) inside the
cluster. A console whose engine address is `https://admin.example.com` answers setup with `503`
and sign-in with `500`. Add the proxy before you upgrade if your Deployment still names the
admin host there. The email template preview now loads in a frame from the console's address,
under a policy of its own. A Gateway filter that sets `X-Frame-Options: DENY` on console
responses leaves it empty, and so does a `Content-Security-Policy` with
`frame-ancestors 'none'`. The webhook form offers only the `after_` events, because a webhook
saved with a `before_` event never sent a delivery.
[Docker Compose](docker-compose.md#upgrading-to-console-0310) lists the rest. An install made
before the rename names its console Deployment and container `lyeve-admin`. Use that name in
the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.31.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.66.0

Console 0.30.0 also runs in front of engine 0.66.0, so this step changes only the engine image.
[Console 0.31.0](#upgrading-to-console-0310) follows it. The release adds no setting, refuses
none that 0.65.0 accepts and adds no migration, so the Secret and the ConfigMap stay as they
are. It is built with Go 1.27.5, which fixes six standard library advisories the engine
reaches. With `DATABASE_REPLICA_URL` set, the replica now serves the reads that tolerate lag.
Earlier releases sent every read to the primary, so check that the replica is reachable from
the pods and keeps up. With `OTEL_EXPORTER_OTLP_ENDPOINT` set, every database
query adds a span to its trace. With `RATE_LIMIT_BACKEND=redis`, the engine logs its start line
at Info in place of a warning. A builder site made from a preset can now add content types and
published [sample entries](../builder/sites-and-pages.md#sample-entries).
[Docker Compose](docker-compose.md#upgrading-to-0660) lists the rest. From 0.64.0 or earlier,
the next section still applies:

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.66.0
kubectl -n lyeve rollout status deploy/lyeve-core
```

## Upgrading to 0.65.0 and console 0.30.0

Upgrade the engine first and the console once the engine is ready. Console 0.30.0 also runs in
front of engine 0.64.0, and its tenant limit page then reads the global limit as before.
Neither release adds a setting. Remove `RATE_LIMIT_PER_TENANT` from the ConfigMap if you set
it, because 0.65.0 no longer reads it and warns about it at start. A tenant's own
[rate limit](../features/rate-limiting.md#give-a-tenant-its-own-limit) now replaces
`RATE_LIMIT_RPS` and the global limit for that tenant's requests, where it applied beside them,
so review the tenants that set one. With `RATE_LIMIT_BACKEND=redis`, the shared limit refills
at `RATE_LIMIT_RPS`, where it admitted `RATE_LIMIT_BURST` requests every second. Probes to
`/healthz`, `/readyz` and `/startup` are never rate limited. The first start indexes every
content entry, so on an install with many entries the first pod takes longer to become ready.
From 0.63.2 or earlier, the next section still applies, with 0.65.0 in place of 0.64.0, so on
MySQL scale the engine to zero first.
[Docker Compose](docker-compose.md#upgrading-to-0650-and-console-0300) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`. Use
that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.65.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.30.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.64.0 and console 0.29.1

Upgrade the engine first and the console once the engine is ready. Console 0.29.1 also runs in
front of engine 0.63.2. Only engine 0.64.0 states how long a licensed install blocks an address
and account pair, which lets the sign-in page name those minutes. Neither release adds a
setting or refuses one that 0.63.2 and 0.29.0 accept, so the Secret and the ConfigMap stay as
they are. On MySQL, scale the engine to zero before the first 0.64.0 pod starts. Each release
names the engine's own locks and the leader lock of
[scheduled jobs](../features/scheduled-jobs.md) differently. Pods of both releases can
therefore run the same scheduled job until the earlier pod stops. Then scale it back to the
replicas you run, two in the manifest above. From 0.62.0 or earlier, roll straight to 0.64.0.
Its first start puts back rich text that 0.55 to 0.62 rewrote, such as a link's `&region`
stored as `®ion`. It does so only where the stored value is exactly what that rewrite made of
it. Every note in the next section still applies, with 0.64.0 in place of
0.63.2. Clients that read the
[rate-limit headers](../features/rate-limiting.md#what-a-limited-client-sees) see new values,
and a content type's `GET` answer can be sent back unchanged with
[`PUT`](../features/schema-changes.md#save-a-change).
[Docker Compose](docker-compose.md#upgrading-to-0640-and-console-0291) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`. Use
that name in the commands.

```bash
kubectl -n lyeve scale deploy/lyeve-core --replicas=0
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.64.0
kubectl -n lyeve scale deploy/lyeve-core --replicas=2
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.29.1
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.63.2 and console 0.29.0

Upgrade the engine first and the console once the engine is ready, because console 0.29.0 calls
routes that only engine 0.63.0 and later serve. Neither release adds a setting or refuses one
that 0.63.0 and 0.28.0 accept, so the Secret and the ConfigMap stay as they are. From 0.62.0 or
earlier, roll straight to 0.63.2 and skip 0.63.0 and 0.63.1. Their first start cleans the
stored values and mishandles rich text stored as plain text: 0.63.0 joins its paragraphs, and
0.63.1 shows `&lt;` where a `<` was written. Engine 0.63.2 keeps both as written. It leaves the
values an earlier 0.63 release already cleaned, so restore those from a backup taken before the
upgrade, or edit them. Every note in the next section still applies. Console 0.29.0 creates
a builder site's server key and turns the MCP server on from its own screens.
[Docker Compose](docker-compose.md#upgrading-to-0632-and-console-0290) lists the rest. Both
releases still read `ADMIN_CONSOLE_KEY`, and console 0.29.0 is also published under
`ghcr.io/lyeve-labs/lyeve-admin`, so finish the key rename and the move to
`ghcr.io/lyeve-labs/lyeve-console` below if you have not. An install made before the rename
names its console Deployment and container `lyeve-admin`. Use that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.63.2
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.29.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.63.0

Console 0.28.0 stays the console for engine 0.63.0, so only the engine image changes. The
release adds no setting and refuses none that 0.62.0 accepts, so the Secret and the ConfigMap
stay as they are. The engine applies its new migrations on its first start. The MCP server
now starts on every install, off in each tenant until an administrator turns it on, with one
connected agent per tenant without `ai-pro`. AI starts on every install too, with one provider
per tenant and transcripts kept 30 days without a license, and a license that includes `ai`
counts as `ai-pro`. If `LYEVE_PLUGINS` in the ConfigMap names features, add `mcp` and `ai` to
it. The first start cleans the stored `html` rich text values in the background. An admin
reaches every content type until an access rule names `admin` there. A builder site's forms
need the site's server key, bound with the API.
[Docker Compose](docker-compose.md#upgrading-to-0630) lists the rest. A cluster on a release
before 0.62.0 follows the next section first. It finishes the console key rename and the move
to `ghcr.io/lyeve-labs/lyeve-console` there if it has not.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.63.0
kubectl -n lyeve rollout status deploy/lyeve-core
```

## Upgrading to 0.62.0 and console 0.28.0

Upgrade the engine first and the console once the engine is ready. Neither release adds a
setting or refuses one that 0.61.0 and 0.27.0 accept, so the Secret and the ConfigMap stay as
they are. The engine applies its new migrations on its first start. The builder now starts on
every install, free with 2 sites per tenant, 10 pages in each and 20 in all. If
`LYEVE_PLUGINS` in the ConfigMap names features, add `builder` to it. Take a pod with a CPU
limit of one core or less, on a node with two or more CPUs. It runs the engine's scheduler on
one thread unless `GOMAXPROCS` or `CPU_QUOTA` says otherwise.
[Docker Compose](docker-compose.md#upgrading-to-0620-and-console-0280) lists the rest: the
assistant in the console's header, the OpenAPI document every role may read and the Go fix.
A cluster on 0.60.2 also reads the 0.61.0 changes there, which still apply. A cluster on a
release before 0.60.2 follows the next section first. As with 0.61.0, both releases still read
`ADMIN_CONSOLE_KEY`, and a later minor release stops. Finish the key rename below if you have
not. Console 0.28.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`, but point
the Deployment at `ghcr.io/lyeve-labs/lyeve-console`. An install made before the rename names
its console Deployment and container `lyeve-admin`. Use that name in the commands.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.62.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.28.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.60.2 and console 0.26.0

Engine 0.60.0 and 0.60.1 have no published image, so roll straight to 0.60.2. Upgrade the
engine first and the console once the engine is ready.
[Docker Compose](docker-compose.md#upgrading-to-0602-and-console-0260) lists the settings
engine 0.60.0 now refuses at boot: an `APP_ENV` other than `production` or `development`, a
short or placeholder `METRICS_TOKEN`, and a short or placeholder `JWT_SECRETS` entry. A Loki or
Elasticsearch log sink inside the cluster needs its network in
`LOGGING_ALLOWED_PRIVATE_NETWORKS` on the engine. Compose also lists a SAML change in 0.60.2
and two changes your clients see: cached reads made with a credential and a realtime key's
content scope.

The console key takes a new name, `LYEVE_CONSOLE_KEY`, and the old name `ADMIN_CONSOLE_KEY`
works for one more minor release. The engine accepts both names while they hold the same value,
so rename the key in this order and the console keeps signing in at every step:

1. Add `LYEVE_CONSOLE_KEY` to the Secret beside `ADMIN_CONSOLE_KEY`, with the same value. A
   rotation's `ADMIN_CONSOLE_KEY_PREVIOUS` gets a `LYEVE_CONSOLE_KEY_PREVIOUS` the same way.
2. Roll the engine to 0.60.2.
3. Apply the console Deployment above, saved as `console.yaml`. It names the new key in its
   `env` entry and its `secretKeyRef`. For this step, set its image to
   `ghcr.io/lyeve-labs/lyeve-console:0.26.0`. An install made before the rename names its
   console Deployment and container `lyeve-admin`. Keep that name in the manifest you apply and
   in the commands.
4. Remove `ADMIN_CONSOLE_KEY`, and `ADMIN_CONSOLE_KEY_PREVIOUS` if you set it, from the Secret.

Console 0.26.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`, but point the
Deployment at `ghcr.io/lyeve-labs/lyeve-console`, as the manifest does.

```bash
key=$(kubectl -n lyeve get secret lyeve-secrets -o jsonpath='{.data.ADMIN_CONSOLE_KEY}')
kubectl -n lyeve patch secret lyeve-secrets --type merge -p "{\"data\":{\"LYEVE_CONSOLE_KEY\":\"$key\"}}"
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.60.2
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve apply -f console.yaml
kubectl -n lyeve rollout status deploy/lyeve-console
kubectl -n lyeve patch secret lyeve-secrets --type json -p '[{"op":"remove","path":"/data/ADMIN_CONSOLE_KEY"}]'
```

## Upgrading to console 0.25.0

Console 0.25.0 is published as `ghcr.io/lyeve-labs/lyeve-console`. Every 0.25 release is also
published under `ghcr.io/lyeve-labs/lyeve-admin` with the same tags and digests. The old name
has received every release through 0.35.1 so far, and the tags already published there stay.
Point the console's Deployment at the new name. An install made before the rename names its
Deployment and container `lyeve-admin`. Use that name in the command.

```bash
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.25.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.58.0 and console 0.24.0

Upgrade the engine first and the console once the engine is ready. Back up the database first.
[Docker Compose](docker-compose.md#upgrading-to-0580-and-console-0240) lists the changes to
read before the first start. Among them are the setup token on standard error, the mail relay
check, the quota grace period and the API changes your clients see. From console 0.24.0, a
console that serves several organizations on an address that names none needs
`SIGN_IN_ORGANIZATION=true` in its environment.

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.58.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-admin lyeve-admin=ghcr.io/lyeve-labs/lyeve-admin:0.24.0
kubectl -n lyeve rollout status deploy/lyeve-admin
```

## Upgrading to 0.57.0 and console 0.23.0

Upgrade the engine first and the console once the engine is ready. Back up the database first.
[Docker Compose](docker-compose.md#upgrading-to-0570-and-console-0230) lists the changes to
read before the first start, among them the new shape of content events and the API changes
your clients see.

On MySQL or SQL Server, the first start rebuilds the accounts table, and an older engine must
not run beside it. On a test host the rebuild took about 18 seconds per million accounts on
MySQL and about 3 seconds per million on SQL Server. A pod applies its migrations before it
listens. The startup probe above allows 120 seconds, so it restarts a pod whose rebuild takes
longer. For the first start, raise the probe's `failureThreshold` until
`periodSeconds` times `failureThreshold` covers the rebuild, and set it back afterwards.

Scale the engine to zero and wait until no engine pod is left. Then start 0.57.0, and move the
console once the engine is ready.

```bash
kubectl -n lyeve scale deploy/lyeve-core --replicas=0
kubectl -n lyeve get pods -l app=lyeve-core   # repeat until it lists no pod
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.57.0
kubectl -n lyeve scale deploy/lyeve-core --replicas=2
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-admin lyeve-admin=ghcr.io/lyeve-labs/lyeve-admin:0.23.0
```

The engine answers nothing between the first command and the end of the rollout, so plan a short
outage.

## Upgrading to 0.56.0 and console 0.22.0

Console 0.22.0 reads content history from engine 0.56.0, so upgrade the engine first and the
console once the engine is ready. Back up the database first, because an engine before 0.56.0
refuses to start on a database 0.56.0 has upgraded. A tenant that already holds content keeps
content history on for every content type.
[Docker Compose](docker-compose.md#upgrading-to-0560-and-console-0220) lists the other changes
to read before the first start.

Read these notes and the ones above for each newer release. Then upgrade with the steps under
[Upgrading to 0.58.0 and console 0.24.0](#upgrading-to-0580-and-console-0240), which start the
newest release.

## Upgrading to 0.55.0 and console 0.21.0

Console 0.21.0 needs engine 0.55.0 or later, so upgrade the engine first and the console once
the engine is ready. A rolling update runs old and new engine pods side by side, which 0.55.0
does not allow. Read these before the first start of 0.55.0:

- **Stop every engine pod first.** An older engine deletes and redacts audit entries without
  sealing the hash chain, so the chain breaks wherever it runs beside 0.55.0.
- **Review your retention policies.** Scheduled retention enforces every tenant's policies from
  0.55.0, and the first pass runs at boot. Every entry a policy has kept past its period is
  deleted or archived then. See [Audit log](../features/audit-log.md#retention-policies-and-legal-holds).
- **Release legal holds before you delete a tenant.** A tenant with an active legal hold can no
  longer be deleted. The delete answers `409` and removes nothing.
- **List your mail relay's addresses.** The relay is checked at every send. If `SMTP_HOST`
  resolves to loopback or a private network, list every address the name resolves to in
  `SMTP_ALLOWED_PRIVATE_NETWORKS`, both `127.0.0.1` and `::1` for `localhost`, or every send
  is refused. See [Email](../features/email.md#send-through-one-relay).
- **Check your backup schedules.** Stored backup and restore test schedules run from 0.55.0.
  Remove any CronJob that calls a backup `trigger` route first. See
  [Backup and restore](../how-to/backup-and-restore.md#back-up-to-s3).
- **Keep the console at one replica.** Two requests that renew one session on different console
  pods at the same moment can end that session. If you scale it, give the route cookie
  affinity.
- **Update your API clients.** [Docker Compose](docker-compose.md#upgrading-to-0550-and-console-0210)
  lists the changes they see.

Read these notes and the ones above for each newer release. Then upgrade with the steps under
[Upgrading to 0.58.0 and console 0.24.0](#upgrading-to-0580-and-console-0240), which start the
newest release.

## Before you go live

- Pin both image tags to a release. `latest` makes rollouts and rollbacks unpredictable.
- Check the boot log for the features that started. A feature starts when it is free or your
  license includes it, and when `LYEVE_PLUGINS` is empty or names it. See
  [Licensing and tiers](../concepts/licensing-and-tiers.md).
- Work through the [production checklist](production-checklist.md).
