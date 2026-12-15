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

The database is external. Point `DATABASE_URL` at PostgreSQL 15 to 18, MySQL 8.0 or 8.4, or SQL
Server, managed or running in the cluster. The manifests below also expect a Redis and an
S3-compatible bucket, because more than one engine replica needs both. To run one replica with neither, see
[One replica](#one-replica).

Every value marked `# cluster-specific` must be replaced before you apply the manifests.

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

`APP_ENV` is absent because it defaults to `production`, which refuses a weak configuration.
[Configuration](../reference/configuration.md#what-production-refuses) lists every check.

`TRUSTED_PROXIES` names the CIDRs the Gateway's proxy pods connect from. The engine reads
`X-Forwarded-For` only from those addresses. Without it every request counts as the proxy's, and
the per-IP limits apply to all users together. Once it is set, the engine ignores
`X-Forwarded-Proto` from anything else, so a range that misses the proxy pods redirects every
request.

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

Generate the key file once with OpenSSL:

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

Keep `ed25519.pem` and `jwt_key.json` in your secret store, then delete the local copies. A new
key ends every session.

In production the engine refuses a key file that group or others can read. A Secret volume is
group-readable once the pod sets `fsGroup`, so the Deployment below copies the key into an
`emptyDir` with mode `0600` before the engine starts.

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
          image: ghcr.io/lyeve-labs/lyeve-core:0.67.0   # cluster-specific: pin a release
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

Every pod applies pending migrations when it starts, under a database lock, so pods that start
together apply each migration once. A pod waits up to three minutes for another pod's
migrations before it gives up. [Scaling](../scaling/index.md) covers schema changes and caches
across replicas.

### Probes

Both listeners serve three probes at the root, with no authentication and over plain HTTP even
with `SECURE_COOKIE=true`:

| Path | Probe |
|---|---|
| `/startup` | Startup. `200` once every check has passed once |
| `/healthz` | Liveness. `503` when the database does not answer a ping |
| `/readyz` | Readiness. `503` while starting, while shutting down, when the database is unreachable, or when less than 100 MiB is free on the uploads path |

On shutdown `/readyz` turns `503` for `PRESTOP_DRAIN_SECS` first, so the Service stops sending
traffic before the pod stops accepting it. Do not probe `/api/admin/health` or `/api/v1/health`: they need
authentication and answer `401`. With `TLS_CERT_FILE` set the listeners speak TLS, so add
`scheme: HTTPS` to each probe.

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

Give the GRPCRoute a host of its own. A Gateway listener accepts only one of an HTTPRoute and a
GRPCRoute that share a hostname, and the other is rejected, so the API host cannot serve both.
The route attaches to the `https-grpc` listener of the [Gateway](#gateway):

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
under that name, and each upgrade command below names the object you created.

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
          image: ghcr.io/lyeve-labs/lyeve-console:0.33.0   # cluster-specific: pin a release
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

The console reaches the engine inside the cluster, never through its own public address. Its
server sends every `/api/*` call to `CORE_INTERNAL_URL`, and the API reference page sends the
calls it runs under `/api/v1` to `CORE_API_INTERNAL_URL`. The console refuses to start without
the second one. Both name a small proxy that routes `/api/admin` to port 3001 and the rest of
`/api` to 3002, and tells the engine the browser's side was HTTPS. The `lyeve-core` Service
cannot take its place: each of its ports serves only half of `/api`, and with
`SECURE_COOKIE=true` the engine answers a plain HTTP call with a redirect.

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

The console runs as one replica. It renews a session by trading the session's refresh token
with the engine. A token traded again within ten seconds gets the same new token, so two
replicas renewing one session at the same moment keep it. A token that comes back after those
ten seconds ends the session, so a replica that renews with a stale token signs the user out.
To run more than one, the Gateway must pin each browser to one replica with a
cookie. [What the Gateway must do](#what-the-gateway-must-do) says where that is set.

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

TLS is terminated at the Gateway, which must send `X-Forwarded-Proto: https` to the engine.
With `SECURE_COOKIE=true` the engine redirects any request that does not carry it, so TLS is not
optional here. NGINX Gateway Fabric sends the header on every request. On another
implementation, check that it does.

### What the Gateway must do

Three things LyEve needs are missing from the Gateway API standard channel or left to each
implementation, so you set them with your implementation's own settings.

**A request body limit large enough for imports and uploads.** The largest
[bulk import](../features/bulk-import.md#a-file-over-50-mib) request is 70,953,644 bytes, so the
limit must be at least 68 MiB. Two routes take more, and a Gateway that stops at 68 MiB refuses
them with `413`:

- [Importing a tenant backup](../how-to/backup-and-restore.md) takes a dump of up to 500 MiB.
- A [multipart upload](../features/object-storage.md#upload-from-the-client) part may be up to
  5 GiB.

Raise the limit to the largest body you send through this Gateway, or keep each part under
68 MiB.

**One console replica, unless the Gateway pins a session to one replica.** The console
section above explains how two replicas can sign users out. The Gateway API's own field for cookie
session persistence is in its experimental channel only, so it needs the experimental CRDs, and
it may change. Keep `replicas: 1` on the console unless your implementation pins each browser to
one replica with a cookie.

**A read timeout longer than the slowest answer.** Importing a 500 MiB tenant backup runs for
minutes before the engine answers. A Gateway that stops waiting first answers `504` while the
import keeps running, so allow it several minutes.

### Example: NGINX Gateway Fabric

NGINX Gateway Fabric refuses a request body over 1 MiB by default. A ClientSettingsPolicy on the
Gateway raises the limit for every route attached to it:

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
ProxySettingsPolicy on the Gateway raises that for every route:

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

```bash
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve logs deploy/lyeve-core | grep 'refresh token store'
curl https://api.example.com/.well-known/jwks.json
curl https://admin.example.com/api/admin/setup     # {"setup_required":true,"token_source":"env"}
```

Every pod serves the same JWKS key. `token_source` is `env` because `LYEVE_SETUP_TOKEN` is set.
Open `https://admin.example.com`, enter that token on the setup page, and create the first
administrator.

## One replica

A single engine pod needs no Redis and no bucket. Set `replicas: 1`, remove `CACHE_DRIVER`,
`RATE_LIMIT_BACKEND`, `REDIS_URL` and the `STORAGE_S3_*` keys, and replace the `state` emptyDir,
the init container and the key Secret with persistent volumes:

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

With two `ReadWriteOnce` claims named `lyeve-state` (1Gi) and `lyeve-uploads` (10Gi), the engine
creates its key on the state volume and keeps media on the uploads volume. Use
`strategy: { type: Recreate }`, because a `ReadWriteOnce` claim cannot attach to the new pod
while the old one holds it. Without Redis, refresh tokens live in the pod's memory, so every
restart or rollout signs everyone out once their access token expires (`JWT_EXPIRY_SECS`).

## Upgrading to engine 0.67.0 and console 0.33.0

Upgrade the engine first and the console once the engine is ready. Console 0.33.0 drafts flows
in the assistant panel only with engine 0.67.0, and an older engine refuses every assistant
prompt sent while a flow is open. The engine adds one optional setting for the ConfigMap,
`FLOW_EXPRESSION_MEMORY_BYTES`, the memory the flow expressions of every run in a pod share,
256 MiB by default. Before you upgrade, find each published flow whose public API request
trigger reaches an `api.call` or `content.fill` node with `auth: caller`, and switch the node to
`auth: none` or `auth: variable`: such a flow fails when it runs on 0.67.0. A flow answer now
keeps the engine's security headers and is served under a sandboxed content security policy,
so purge what a CDN cached from flows before the upgrade. Testing or publishing a flow that
reaches a datasource or a secret needs an admin signed in, not a token. The upgrade removes the
`before_` events from stored webhooks. With `SECURE_COOKIE=true` behind a Gateway that ends TLS,
the engine's calls to its own API now pass whether or not `TRUSTED_PROXIES` lists loopback.
Since console 0.32.0 the console also reaches the engine through its own public address, and
the [engine proxy](#console-deployment-and-service) inside the cluster stays the shorter hop.
[Docker Compose](docker-compose.md#upgrading-to-engine-0670-and-console-0330) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`, so use
that name in the commands:

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.67.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.33.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to console 0.31.0

Console 0.31.0 runs in front of engine 0.66.0, so only the console image changes, and from an
older engine the 0.66.0 section below comes first. It adds no setting and refuses none that
0.30.0 accepts, so the Secret and the ConfigMap stay as they are. The console still cannot
reach the engine through its own public address: keep `CORE_INTERNAL_URL` and
`CORE_API_INTERNAL_URL` on the [engine proxy](#console-deployment-and-service) inside the
cluster. A console whose engine address is `https://admin.example.com` answers setup with `503`
and sign-in with `500`, so add the proxy before you upgrade if your Deployment still names
the admin host there. The email template preview now loads in a frame from the console's
address under a policy of its own, so a Gateway filter that sets `X-Frame-Options: DENY`, or a
`Content-Security-Policy` with `frame-ancestors 'none'`, on console responses leaves it empty. The webhook form offers only
the `after_` events, because a webhook saved with a `before_` event never sent a delivery.
[Docker Compose](docker-compose.md#upgrading-to-console-0310) lists the rest. An install made
before the rename names its console Deployment and container `lyeve-admin`, so use that name
in the commands:

```bash
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.31.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.66.0

Console 0.30.0 also runs in front of engine 0.66.0, so this step changes only the engine image,
and [console 0.31.0](#upgrading-to-console-0310) follows it. The release adds no setting, refuses none that 0.65.0 accepts and adds no migration, so the Secret
and the ConfigMap stay as they are. It is built with Go 1.27.5, which fixes six standard library
advisories the engine reaches. With `DATABASE_REPLICA_URL` set, the replica now serves the reads
that tolerate lag, where earlier releases sent every read to the primary, so check that it is
reachable from the pods and keeps up. With `OTEL_EXPORTER_OTLP_ENDPOINT` set, every database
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
install made before the rename names its console Deployment and container `lyeve-admin`, so use
that name in the commands:

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.65.0
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.30.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.64.0 and console 0.29.1

Upgrade the engine first and the console once the engine is ready. Console 0.29.1 also runs in
front of engine 0.63.2, but only engine 0.64.0 states how long a licensed install blocks an
address and account pair, so the sign-in page can name those minutes. Neither release adds a
setting or refuses one that 0.63.2 and 0.29.0 accept, so the Secret and the ConfigMap stay as
they are. On MySQL, scale the engine to zero before the first 0.64.0 pod starts. A pod of each
release takes different names for the engine's own locks and for the leader lock of
[scheduled jobs](../features/scheduled-jobs.md), so both can run the same scheduled job until
the earlier pod stops. Then scale it back to the replicas you run, two in the manifest above. From 0.62.0
or earlier, roll straight to 0.64.0. Its first start puts back rich text that 0.55 to 0.62
rewrote, such as a link's `&region` stored as `®ion`, where the stored value is exactly what
that rewrite made of it. Every note in the next section still applies, with 0.64.0 in place of
0.63.2. Clients that read the
[rate-limit headers](../features/rate-limiting.md#what-a-limited-client-sees) see new values,
and a content type's `GET` answer can be sent back unchanged with
[`PUT`](../features/schema-changes.md#save-a-change).
[Docker Compose](docker-compose.md#upgrading-to-0640-and-console-0291) lists the rest. An
install made before the rename names its console Deployment and container `lyeve-admin`, so use
that name in the commands:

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
earlier, roll straight to 0.63.2 and skip 0.63.0 and 0.63.1, which mishandle rich text stored as
plain text when their first start cleans the stored values: 0.63.0 joins its paragraphs, and
0.63.1 shows `&lt;` where a `<` was written. Engine 0.63.2 keeps both as written, but it leaves
the values an earlier 0.63 release already cleaned, so restore those from a backup taken before
the upgrade, or edit them. Every note in the next section still applies. Console 0.29.0 creates
a builder site's server key and turns the MCP server on from its own screens.
[Docker Compose](docker-compose.md#upgrading-to-0632-and-console-0290) lists the rest. Both
releases still read `ADMIN_CONSOLE_KEY`, and console 0.29.0 is also published under
`ghcr.io/lyeve-labs/lyeve-admin`, so finish the key rename and the move to
`ghcr.io/lyeve-labs/lyeve-console` below if you have not. An install made before the rename
names its console Deployment and container `lyeve-admin`, so use that name in the commands:

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.63.2
kubectl -n lyeve rollout status deploy/lyeve-core
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.29.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.63.0

Console 0.28.0 stays the console for engine 0.63.0, so only the engine image changes. The
release adds no setting and refuses none that 0.62.0 accepts, so the Secret and the ConfigMap
stay as they are, and the engine applies its new migrations on its first start. The MCP server
now starts on every install, off in each tenant until an administrator turns it on, with one
connected agent per tenant without `ai-pro`. AI starts on every install too, with one provider
per tenant and transcripts kept 30 days without a license, and a license that includes `ai`
counts as `ai-pro`. If `LYEVE_PLUGINS` in the ConfigMap names features, add `mcp` and `ai` to
it. The first start cleans the stored `html` rich text values in the background, an admin
reaches every content type until an access rule names `admin` there, and a builder site's forms
need the site's server key, bound with the API.
[Docker Compose](docker-compose.md#upgrading-to-0630) lists the rest. A cluster on a release
before 0.62.0 follows the next section first, and finishes the console key rename and the move
to `ghcr.io/lyeve-labs/lyeve-console` there if it has not:

```bash
kubectl -n lyeve set image deploy/lyeve-core lyeve-core=ghcr.io/lyeve-labs/lyeve-core:0.63.0
kubectl -n lyeve rollout status deploy/lyeve-core
```

## Upgrading to 0.62.0 and console 0.28.0

Upgrade the engine first and the console once the engine is ready. Neither release adds a
setting or refuses one that 0.61.0 and 0.27.0 accept, so the Secret and the ConfigMap stay as
they are, and the engine applies its new migrations on its first start. The builder now starts
on every install, free with 2 sites per tenant, 10 pages in each and 20 in all. If
`LYEVE_PLUGINS` in the ConfigMap names features, add `builder` to it. A pod with a CPU limit of one
core or less, on a node with two or more CPUs, runs the engine's scheduler on one thread
unless `GOMAXPROCS` or `CPU_QUOTA` says otherwise.
[Docker Compose](docker-compose.md#upgrading-to-0620-and-console-0280) lists the rest: the
assistant in the console's header, the OpenAPI document every role may read and the Go fix.
A cluster on 0.60.2 also reads the 0.61.0 changes there, which still apply, and a cluster on a
release before 0.60.2 follows the next section first. As with 0.61.0, both releases still read
`ADMIN_CONSOLE_KEY`, and a later minor release stops, so finish the key rename below if you
have not. Console 0.28.0 is also published under `ghcr.io/lyeve-labs/lyeve-admin`, but point
the Deployment at `ghcr.io/lyeve-labs/lyeve-console`. An install made before the rename names
its console Deployment and container `lyeve-admin`, so use that name in the commands:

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
   `ghcr.io/lyeve-labs/lyeve-console:0.26.0`. An
   install made before the rename names its console Deployment and container `lyeve-admin`, so
   keep that name in the manifest you apply and in the commands.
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
has received every release through 0.33.0 so far, and the tags already published there stay. Point the console's Deployment at the new name. An
install made before the rename names its Deployment and container `lyeve-admin`, so use that
name in the command:

```bash
kubectl -n lyeve set image deploy/lyeve-console lyeve-console=ghcr.io/lyeve-labs/lyeve-console:0.25.0
kubectl -n lyeve rollout status deploy/lyeve-console
```

## Upgrading to 0.58.0 and console 0.24.0

Upgrade the engine first and the console once the engine is ready. Back up the database first.
[Docker Compose](docker-compose.md#upgrading-to-0580-and-console-0240) lists the changes to
read before the first start, among them the setup token on standard error, the mail relay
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
listens, so the startup probe above, which allows 120 seconds, restarts a pod whose rebuild
takes longer. For the first start, raise the probe's `failureThreshold` until
`periodSeconds` times `failureThreshold` covers the rebuild, and set it back afterwards.

Scale the engine to zero, wait until no engine pod is left, start 0.57.0, and move the console
once the engine is ready:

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

Read these notes and the ones above for each newer release, then upgrade with the steps under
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

Read these notes and the ones above for each newer release, then upgrade with the steps under
[Upgrading to 0.58.0 and console 0.24.0](#upgrading-to-0580-and-console-0240), which start the
newest release.

## Before you go live

- Pin both image tags to a release. `latest` makes rollouts and rollbacks unpredictable.
- Check the boot log for the features that started. A feature starts when it is free or your
  license includes it, and when `LYEVE_PLUGINS` is empty or names it. See
  [Licensing and tiers](../concepts/licensing-and-tiers.md).
- Work through the [production checklist](production-checklist.md).
