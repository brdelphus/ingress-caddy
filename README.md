# ingress-caddy

**Caddy as a Kubernetes ingress controller.** A custom [Caddy](https://caddyserver.com) image built to replace Traefik or ingress-nginx, shipped with a Helm chart where every feature is a toggle.

| | |
|---|---|
| Chart | `0.9.46` |
| Image | `1.0.38` on top of Caddy `2.11.9` — `ghcr.io/brdelphus/ingress-caddy` |
| Platforms | `linux/amd64` + `linux/arm64`, built natively (no QEMU) |
| Verified | 82 test cases across 7 suites, run against a live k3s cluster with real DNS |

Status is **verified, not beta**: routing, headers, security, TLS, streaming and the alternative deployment modes are all exercised by a repeatable test suite that runs against a real cluster and a real hostname, not mocks. The honest gaps are named at the bottom of this file — nothing else is claimed here that wasn't run.

Created after migrating from ingress-nginx (deprecated) to Traefik, finding Traefik lacking, discovering Caddy, and realising there was no proper Kubernetes ingress support for it — so I built one.

---

## What's inside

| Plugin | Author | Purpose |
|---|---|---|
| [coraza-caddy](https://github.com/corazawaf/coraza-caddy) | [Coraza](https://github.com/corazawaf) / [jcchavezs](https://github.com/jcchavezs) | OWASP Core Rule Set WAF |
| [caddy-l4](https://github.com/mholt/caddy-l4) | [Matt Holt](https://github.com/mholt) | Layer 4 TCP/UDP routing |
| [caddy-ratelimit](https://github.com/mholt/caddy-ratelimit) | [Matt Holt](https://github.com/mholt) | Sliding-window rate limiting |
| [cache-handler](https://github.com/caddyserver/cache-handler) | [Caddy](https://github.com/caddyserver) / [Sylvain Combraque](https://github.com/darkweak) | RFC 7234 HTTP response cache (Souin) |
| [caddy-maxmind-geolocation](https://github.com/porech/caddy-maxmind-geolocation) | [Massimiliano Porrini](https://github.com/porech) | GeoIP country-level blocking |
| [caddy-crowdsec-bouncer](https://github.com/hslatman/caddy-crowdsec-bouncer) | [Herman Slatman](https://github.com/hslatman) | CrowdSec IP reputation + AppSec |
| [caddy-defender](https://github.com/jasonlovesdoggo/caddy-defender) | [Jason Cameron](https://github.com/jasonlovesdoggo) | AI scraper / cloud datacenter IP blocker |
| [caddy-security](https://github.com/greenpau/caddy-security) | [Paul Greenberg](https://github.com/greenpau) | Authentication (OAuth2/OIDC/SAML/LDAP) + Authorization |
| [caddy-k8s](https://github.com/brdelphus/caddy-k8s) | [brdelphus](https://github.com/brdelphus) | Kubernetes Ingress controller |
| [caddy-storage-redis](https://github.com/pberkel/caddy-storage-redis) | [Peter Berkel](https://github.com/pberkel) | TLS storage backend using Redis |

All plugins are compiled into one binary via [xcaddy](https://github.com/caddyserver/xcaddy).

Ingress routes get **one upstream per ready pod with `round_robin`**, because caddy-k8s watches `EndpointSlices`: traffic spreads evenly across replicas and the upstream list follows pod restarts and scaling. A certificate that comes from an Ingress Secret is pushed to Caddy with retries, and its hostname is excluded from Caddy's own ACME (`automatic_https.skip_certificates`) so the two never race for the same name.

Two deployment modes:

- **DaemonSet + hostPorts** — runs on every node and binds ports directly. Ideal for bare-metal k3s.
- **Deployment + LoadBalancer** — fixed replica count behind MetalLB or a cloud LB (AWS NLB, GCE, etc.).

---

## Architecture

**Bare-metal / k3s (DaemonSet + hostPorts)**

```
                  ┌─────────────────────────────────┐
                  │         k3s cluster             │
                  │                                 │
Internet ──80/443─▶  Caddy DaemonSet (hostPort)     │
          ──L4────▶  (all nodes, incl. control-     │
                  │   plane via tolerations)        │
                  │         │                       │
                  │    ┌────▼─────────────────┐     │
                  │    │  Coraza WAF (OWASP)  │     │
                  │    │  Security headers    │     │
                  │    │  Rate limiting       │     │
                  │    │  GeoIP / CrowdSec    │     │
                  │    └────────────┬─────────┘     │
                  │                 │               │
                  │    ┌────────────▼─────────┐     │
                  │    │  Routes from         │     │
                  │    │  Ingress resources   │     │
                  │    │  (caddy-k8s module)  │     │
                  │    └────────────┬─────────┘     │
                  │                 │               │
                  │         backend services        │
                  └─────────────────────────────────┘
```

**Cloud / MetalLB (Deployment + LoadBalancer)**

```
                  ┌─────────────────────────────────┐
                  │         cluster                 │
                  │                                 │
Internet ──80/443─▶  LoadBalancer (MetalLB / cloud) │
          ──L4────▶        │                        │
                  │  Caddy Deployment (N replicas)  │
                  │        │                        │
                  │  [same WAF / Ingress pipeline]  │
                  │        │                        │
                  │   backend services              │
                  └─────────────────────────────────┘
```

---

## Quick start

### 1. Prerequisites

No hard dependencies. Certificates are handled either by [cert-manager](https://cert-manager.io) or by Caddy's built-in ACME — install cert-manager only if you want the former:

```bash
helm install cert-manager jetstack/cert-manager -n cert-manager --set crds.enabled=true
```

**Config hot-reload is built in.** The `k8s_config_reloader` module watches the Caddyfile ConfigMap and calls Caddy's admin API when it changes, so a Caddyfile edit — including one made by a Helm upgrade — is applied in place, without a pod restart. Stakater Reloader is **not needed** and is disabled by default. If you would rather restart pods than reload in place, set `configReloader.enabled: false` and `reloader.enabled: true`:

```bash
helm install reloader stakater/reloader -n kube-system
```

### 2. Install

```bash
helm repo add ingress-caddy https://brdelphus.github.io/ingress-caddy
helm repo update

helm install caddy ingress-caddy/caddy \
  --namespace caddy \
  --create-namespace \
  --values values.local.yaml
```

Or from source (after `helm dependency update helm/`):

```bash
helm install caddy ./helm \
  --namespace caddy \
  --create-namespace \
  --values helm/values.local.yaml
```

### 3. Minimal `values.local.yaml`

```yaml
k8sIngress:
  ingressClass: caddy

realIP:
  trustedProxies:
    - 10.42.0.0/16   # k3s pod CIDR
    - 127.0.0.1/32
```

### 4. Point your apps at Caddy

Create an `Ingress` with `spec.tls` — that block is what turns HTTPS on for the route, and `caddy.ingress/tls` declares who provisions the certificate:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
  namespace: myapp
  annotations:
    caddy.ingress/tls: cert-manager          # cert-manager provisions the Secret
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: caddy
  tls:
    - hosts:
        - app.example.com
      secretName: myapp-tls                  # cert-manager creates this
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp
                port:
                  number: 8080
```

Routes appear in Caddy within seconds — no restart, no manual Caddyfile editing. Without `spec.tls` the route is plain HTTP.

The three TLS modes, in one line each: no `spec.tls` → HTTP only; `caddy.ingress/tls: certmagic` → CertMagic issues via ACME as soon as the Ingress exists (hosts in `spec.tls`, no `secretName`); `caddy.ingress/tls: cert-manager` → cert-manager fills the Secret that caddy-k8s loads. Details in [TLS](#tls).

Per-route behaviour — redirects, auth, CORS, rate limiting — is annotation-driven; see the [annotation reference](#kubernetes-ingress-controller) and [`examples/`](examples/) for ready-to-use values for Nextcloud, Mailu, Gitea, Grafana, Jellyfin, Vaultwarden, Authelia and AzuraCast.

---

## Helm values reference

### Workload type

`service.exposure` picks how the controller is reachable with one value, the
same selector the `caddy-gateway` chart uses — instead of colouring
`service.enabled`, `service.type` and `hostPorts.enabled` independently, where a
contradicting pair (an LB Service *and* host ports) silently steals the node's
80/443.

| `service.exposure` | Service | Service type | host ports |
| ------------------ | ------- | ------------ | ---------- |
| `""` (default) | from `service.enabled` | from `service.type` | from `hostPorts.enabled` |
| `loadBalancer` | yes | `LoadBalancer` | off |
| `nodePort` | yes | `NodePort` | off |
| `clusterIP` | yes | `ClusterIP` | off |
| `hostPort` | no | — | on |

Anything else fails the render.

```yaml
# Bare-metal k3s — runs on every node, binds ports directly on the host network
workloadType: DaemonSet
service:
  exposure: hostPort
hostPorts:
  http: 80
  https: 443
  http3: true     # also bind 443/UDP, required for real HTTP/3
  http3Port: 443

# Cloud / MetalLB — fixed replica Deployment behind a LoadBalancer Service
workloadType: Deployment
replicaCount: 2
service:
  exposure: loadBalancer        # host ports are turned off for you
  loadBalancerIP: ""            # request a specific IP from your LB provider
  externalTrafficPolicy: Local  # preserves real client IP, recommended
  annotations: {}
  # MetalLB:    metallb.universe.tf/address-pool: production
  # AWS NLB:    service.beta.kubernetes.io/aws-load-balancer-type: nlb
  # GCE LB:     cloud.google.com/load-balancer-type: Internal

# In-cluster only — no LB, no host ports
service:
  exposure: clusterIP
```

The legacy keys still work exactly as before when `exposure` is empty, so
existing values files do not change behaviour.

L4 ports declared in `l4.hostPorts` are automatically added to the LoadBalancer Service — no duplication needed.

### Kubernetes Ingress controller

```yaml
k8sIngress:
  ingressClass: caddy   # matches spec.ingressClassName
  isDefaultClass: false        # set true to make this the cluster default
  security:
    waf: false                 # inject Coraza WAF handler into every Ingress route (requires plugins.coraza.enabled: true)
    wafMode: Detection         # Detection (log only) | On (block)
    securityHeaders: true      # HSTS, X-Content-Type-Options, X-Frame-Options, etc.
    injectRealIP: true         # X-Real-IP + X-Forwarded-* to upstream
```

`k8sIngress.security.waf` decides whether the WAF handler is injected into each auto-generated route; `plugins.coraza.enabled` is separately required to load the module and ruleset — see [WAF](#waf-coraza--owasp-crs).

Per-Ingress behaviour is controlled via `caddy.ingress/` annotations:

| Annotation | Description |
|---|---|
| `caddy.ingress/tls: "certmagic"` | CertMagic issues the cert via ACME (`spec.tls` required, no `secretName`) |
| `caddy.ingress/tls: "cert-manager"` | cert-manager provisions the cert into `spec.tls.secretName`; caddy-k8s loads it |
| `caddy.ingress/tls-ondemand: "true"` | Issue cert on first TLS connection instead of proactively (certmagic only) |
| `caddy.ingress/tls-ca: "https://..."` | ACME CA URL for this Ingress, e.g. ZeroSSL (certmagic only) |
| `caddy.ingress/tls-ca-secret: "<name>"` | K8s Secret (same namespace) with EAB keys `key_id` and `mac_key` for the CA above |
| `caddy.ingress/request-headers: "Key=Val,-Del"` | Set/delete headers on upstream requests. Caddy placeholders allowed. |
| `caddy.ingress/response-headers: "Key=Val,-Del"` | Set/delete headers on client responses. Runs after security headers. |
| `caddy.ingress/ssl-redirect: "true"` | Redirect HTTP → HTTPS with 301 |
| `caddy.ingress/permanent-redirect: "https://..."` | 301-redirect all paths to a fixed URL |
| `caddy.ingress/temporal-redirect: "https://..."` | 302-redirect all paths to a fixed URL |
| `caddy.ingress/redirect-code: "308"` | Override status code for either redirect type |
| `caddy.ingress/rewrite-target: "/"` | Rewrite request URI before proxying |
| `caddy.ingress/server-alias` | Additional hostnames (comma-separated) |
| `caddy.ingress/backend-protocol: HTTPS` | Enable TLS on the upstream transport |
| `caddy.ingress/backend-tls-insecure-skip-verify: "true"` | Skip upstream TLS verification (self-signed certs) |
| `caddy.ingress/upstream-vhost` | Override `Host` header sent to upstream |
| `caddy.ingress/x-forwarded-prefix` | Set `X-Forwarded-Prefix` upstream header |
| `caddy.ingress/proxy-http-version: "1.1"` | Force HTTP/1.1 to upstream (streaming backends) |
| `caddy.ingress/proxy-next-upstream-tries` | Retry failed upstream requests N times |
| `caddy.ingress/proxy-read-timeout` / `proxy-send-timeout` / `proxy-connect-timeout` | Per-route proxy timeouts (seconds) |
| `caddy.ingress/proxy-body-size` | Max request body size (`0` = unlimited) |
| `caddy.ingress/enable-cors: "true"` | Enable CORS (preflight OPTIONS handled automatically) |
| `caddy.ingress/cors-allow-origin` | `*` or comma-separated specific origins |
| `caddy.ingress/cors-allow-methods` / `cors-allow-headers` / `cors-expose-headers` | CORS header overrides |
| `caddy.ingress/cors-allow-credentials: "true"` | Allow credentials (incompatible with `*` origin) |
| `caddy.ingress/cors-max-age` | Preflight cache duration in seconds |
| `caddy.ingress/limit-rps` | Max requests/second per client IP |
| `caddy.ingress/waf: "off"\|"on"\|"detection"` | Per-route WAF override |
| `caddy.ingress/waf-rules-configmap` | ConfigMap name (same namespace) containing custom Coraza directives for this Ingress. Auto-created with a commented template when `waf: on/detection` is first set. |
| `caddy.ingress/whitelist-source-range` | CIDRs to allow; all others 403 |
| `caddy.ingress/blocklist-source-range` | CIDRs to deny; all others pass |
| `caddy.ingress/basic-auth-secret` | Secret with `auth` htpasswd key (bcrypt only) |
| `caddy.ingress/basic-auth-realm` | WWW-Authenticate realm (default: `Restricted`) |
| `caddy.ingress/auth-policy` | ConfigMap name (same namespace) whose `handler` key contains raw Caddy handler JSON injected after WAF and before `reverse_proxy` — use for caddy-security `authorize` policies |

Full annotation reference and examples: [caddy-k8s](https://github.com/brdelphus/caddy-k8s#annotations)

### Redis (bundled, optional)

The chart can deploy a Redis pod alongside Caddy using the [Bitnami Redis](https://github.com/bitnami/charts/tree/main/bitnami/redis) sub-chart. Enabled, caddy-k8s uses it to persist the Ingress → route ID mapping across Caddy restarts, so stale routes don't accumulate when Ingresses are deleted while Caddy is down.

```yaml
redis:
  enabled: true
  architecture: standalone   # standalone | replication
  auth:
    enabled: false           # set true and provide password for production
  master:
    persistence:
      enabled: true          # survive pod restarts
      size: 1Gi
```

All `redis.*` values pass straight through to the sub-chart, and the address is wired into caddy-k8s automatically. For an **external** Redis, leave `redis.enabled: false` and set the address in the `k8s_ingress` global block of the Caddyfile.

### Built-in config reloader

The `k8s_config_reloader` Caddy module watches the Caddyfile ConfigMap and reloads Caddy in-place via `POST /load` when it changes.

```yaml
configReloader:
  enabled: true         # default — hot-reloads Caddyfile on ConfigMap change
  # configmap: ""       # defaults to <release>-caddyfile
  # key: Caddyfile      # key inside ConfigMap.data
  # adminAPI: ""        # defaults to localhost:2019
```

### WAF (Coraza / OWASP CRS)

`plugins.coraza` loads the Coraza module and the OWASP ruleset — always required if WAF is used anywhere. `k8sIngress.security.waf` sets the default for every route; the `caddy.ingress/waf` annotation overrides it per Ingress.

**WAF on all routes, opt-out per Ingress:**

```yaml
plugins:
  coraza:
    enabled: true
    ruleEngine: DetectionOnly   # DetectionOnly | On | Off
    customRules: []
    # - "SecRule REQUEST_URI \"@contains /wp-admin\" \"id:9001,phase:1,deny,status:403\""

k8sIngress:
  security:
    waf: true
    wafMode: Detection
```

```yaml
# Disable WAF for this specific Ingress
metadata:
  annotations:
    caddy.ingress/waf: "off"
```

**WAF on one specific Ingress only:**

```yaml
plugins:
  coraza:
    enabled: true
    ruleEngine: DetectionOnly

k8sIngress:
  security:
    waf: false   # off by default

# Enable WAF only on this Ingress
metadata:
  annotations:
    caddy.ingress/waf: "on"
```

**Per-Ingress WAF rules (auto-created ConfigMap):**

When an Ingress is created with `caddy.ingress/waf: "on"` or `"detection"`, caddy-k8s automatically creates a ConfigMap named `<ingress-name>-waf-rules` in the same namespace and sets the `caddy.ingress/waf-rules-configmap` annotation on the Ingress. The ConfigMap is owned by the Ingress and garbage-collected with it.

Edit the ConfigMap to add per-Ingress Coraza directives:

```yaml
# kubectl edit configmap myapp-waf-rules -n mynamespace
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-waf-rules
  namespace: mynamespace
data:
  directives: |
    # Disable a false-positive rule for this app
    SecRuleRemoveById 920350
    # Restrict a rule to specific args only
    SecRuleUpdateTargetById 942100 "!ARGS:search"
    # Add a custom block rule
    SecRule ARGS "@contains badword" "id:1001,phase:2,deny,status:400"
```

Directives are injected after the OWASP CRS Includes so `SecRuleRemoveById` and `SecRuleUpdateTargetById` work against already-loaded rules. `SecRuleEngine` mode is always governed by the `caddy.ingress/waf` annotation and cannot be overridden in the ConfigMap.

### CrowdSec

```yaml
plugins:
  crowdsec:
    enabled: true
    lapiUrl: http://crowdsec-lapi.crowdsec.svc.cluster.local:8080
    existingSecret: crowdsec-bouncer-secret   # key: api-key
    tickerInterval: 15s
    appSec:
      enabled: false
      host: crowdsec-lapi.crowdsec.svc.cluster.local
      port: 7422
```

### Rate limiting

```yaml
plugins:
  rateLimit:
    enabled: true
    window: 1m
    maxEvents: 100
    key: "{client_ip}"
```

### HTTP cache

```yaml
plugins:
  cache:
    enabled: true
    ttl: 1h
    backend: memory   # memory | redis
    redis:
      address: redis.redis.svc.cluster.local:6379
```

### GeoIP blocking

```yaml
plugins:
  geoip:
    enabled: true
    dbPath: /data/geoip/GeoLite2-Country.mmdb
    deniedCountries: ["CN", "RU", "KP", "IR"]
    updater:
      enabled: true
      existingSecret: maxmind-secret   # keys: account-id, license-key
```

### AI scraper / cloud IP blocking

```yaml
plugins:
  defender:
    enabled: true
    action: block   # block | tarpit | garbage
```

### Authentication & SSO (caddy-security)

Built-in authentication portal supporting OAuth2, OIDC, SAML and LDAP with MFA — no Authelia/OAuth2-proxy needed for simple SSO.

```yaml
plugins:
  security:
    enabled: true

    # Identity providers — configure one or more
    identityProviders:
      - name: google
        driver: google
        realm: google
        clientId: "{env.GOOGLE_CLIENT_ID}"
        clientSecret: "{env.GOOGLE_CLIENT_SECRET}"
        scopes: [openid, email, profile]

      - name: keycloak                    # Generic OIDC (Keycloak, Authentik, etc.)
        driver: generic
        realm: keycloak
        clientId: "{env.KEYCLOAK_CLIENT_ID}"
        clientSecret: "{env.KEYCLOAK_CLIENT_SECRET}"
        scopes: [openid, email, profile]
        metadataUrl: "https://keycloak.example.com/realms/master/.well-known/openid-configuration"

    # Authentication portal settings
    portal:
      name: myportal
      tokenLifetime: 86400               # 24 hours
      cryptoKey: "{env.JWT_SHARED_KEY}"  # MUST set in production
      enableProviders: [google, keycloak]
      cookie:
        domain: example.com              # for cross-subdomain SSO
        insecure: false
        sameSite: lax

    # Map users to roles based on identity provider claims
    transforms:
      - match:
          realm: google
          email: admin@example.com
        action: add role authp/admin
      - match:
          realm: google
        action: add role authp/user

    # Authorization policies — apply to routes
    policies:
      - name: users
        authUrl: /auth/oauth2/google
        allowRoles: [authp/admin, authp/user]
        injectHeaders: true

    # Secret containing OAuth credentials as env vars
    credentialsSecret: caddy-security-creds
```

Create the credentials secret:

```bash
kubectl create secret generic caddy-security-creds \
  --from-literal=GOOGLE_CLIENT_ID=xxx \
  --from-literal=GOOGLE_CLIENT_SECRET=xxx \
  --from-literal=JWT_SHARED_KEY=$(openssl rand -hex 32) \
  -n caddy
```

To protect a route, point `caddy.ingress/auth-policy` at a ConfigMap holding the caddy-security `authorize` handler JSON:

```yaml
# 1. Create the policy ConfigMap (same namespace as the Ingress)
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-auth-policy
  namespace: myapp
data:
  handler: |
    {
      "handler": "authorize",
      "context": "default",
      "primary": "users"
    }
---
# 2. Reference it on the Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
  namespace: myapp
  annotations:
    caddy.ingress/auth-policy: myapp-auth-policy
spec:
  ingressClassName: caddy
  ...
```

The handler is injected after the WAF and before `reverse_proxy`; `"primary"` must match a policy name from `plugins.security.policies`. The portal itself is served at `/auth/*` and handles OAuth callbacks automatically.

Documentation: [docs.authcrunch.com](https://docs.authcrunch.com)

### Layer 4 TCP/UDP routing

For protocols that can't go through HTTP (SMTP, IMAP, DNS, game servers, etc.):

```yaml
l4:
  enabled: true
  hostPorts:
    - port: 25
      protocol: TCP
    - port: 465
      protocol: TCP
    - port: 993
      protocol: TCP
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
  routes:
    - address: ":25"
      upstream: "tcp/mailu-front.mail.svc.cluster.local:25"
      proxyProtocol: v2   # sends PROXY protocol v2 — backend recovers real client IP
    - address: ":465"
      upstream: "tcp/mailu-front.mail.svc.cluster.local:465"
      proxyProtocol: v2
    - address: ":993"
      upstream: "tcp/mailu-front.mail.svc.cluster.local:993"
      proxyProtocol: v2
    - address: ":53"
      upstream: "udp/kube-dns.kube-system.svc.cluster.local:53"
    - address: ":53"
      upstream: "tcp/kube-dns.kube-system.svc.cluster.local:53"
```

### TLS

`spec.tls` on the Ingress is the switch: without it the route is HTTP only. With it, caddy-k8s loads the certificate from the referenced `kubernetes.io/tls` Secret and keeps watching it, so renewals land without a restart. The Secret must live in the **same namespace as the Ingress**.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
  namespace: myapp
  annotations:
    caddy.ingress/tls: cert-manager               # cert-manager provisions the Secret
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: caddy
  tls:
    - hosts:
        - app.example.com
      secretName: myapp-tls                       # cert-manager creates this in namespace myapp
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp
                port:
                  number: 8080
```

Prefer CertMagic? Use `caddy.ingress/tls: certmagic` and omit `secretName` — the cert is issued via ACME and stored by Caddy itself. Working manifests for both: [`examples/caddy/cert-manager.yaml`](examples/caddy/cert-manager.yaml) and [`examples/caddy/certmagic.yaml`](examples/caddy/certmagic.yaml).

### Forward auth (Authelia / authentik)

```yaml
forwardAuth:
  enabled: true
  url: http://authelia.authelia.svc.cluster.local:9091
  uri: /api/authz/forward-auth
  copyHeaders:
    - Remote-User
    - Remote-Groups
    - Remote-Email
    - Remote-Name
```

### Observability

Metrics come from the Caddy admin listener (`:2019`, Service `*-metrics`), never
from port 80/443, so they never traverse the Ingress itself. The chart ships the
ServiceMonitor, a headless metrics Service and two Grafana dashboards:
`Caddy Ingress` (metrics) and `Caddy Ingress + WAF` (`caddy-ingress-waf`, metrics
plus the Coraza WAF).

The WAF itself exports **no Prometheus metrics** — the WAF panels in
`caddy-ingress-waf` read the caddy logs from Loki instead
(`logger="http.handlers.waf"`, the structured `WAF rule violation detected`
event plus the `Coraza: Warning. … [id "NNNN"]` CRS lines). Select the Loki
datasource and the namespace the caddy pods log into (`loki_namespace`, default
`caddy`) in the dashboard variables.

> If Grafana itself sits behind this ingress, the WAF inspects the JSON bodies of
> Grafana's own `/api/ds/query` posts (PromQL/LogQL trips CRS 932235/942100 → 403
> → panels show "No data"). Keep the WAF on and switch the rule engine off only
> for Grafana's API paths, the same way per-ingress rules are applied: a
> ConfigMap with `directives` and the `caddy.ingress/waf-rules-configmap`
> annotation pointing at it, e.g.
> `SecRule REQUEST_URI "@rx ^/(api|apis)/" "id:1401,phase:1,pass,nolog,ctl:ruleEngine=Off"`.

```yaml
metrics:
  enabled: true
  port: 2019
  perHost: true              # label HTTP metrics with the request host
  observeCatchallHosts: false # hosts that are not configured as sites
  serviceMonitor:
    enabled: true        # Prometheus Operator
    namespace: monitoring
    interval: 30s
    labels:
      release: kube-prometeus   # label your Prometheus selects on

grafanaDashboards:
  enabled: true
  waf: true                  # also ship the WAF dashboard (Loki-backed)
  namespace: monitoring      # empty = release namespace

tracing:
  enabled: true
  endpoint: otel-collector.monitoring.svc.cluster.local:4317
```

### Namespace filtering

Watch Ingress resources only in specific namespace(s) — useful for multi-tenant clusters:

```yaml
k8sIngress:
  watchNamespace: "production"   # empty = watch all namespaces (default)
```

### Pod Disruption Budget

Ensures minimum availability during voluntary disruptions (node drains, upgrades):

```yaml
podDisruptionBudget:
  enabled: true
  minAvailable: 1        # or use maxUnavailable: 1
```

### Image pull secrets

For private container registries:

```yaml
imagePullSecrets:
  - name: my-registry-secret
```

### Pod scheduling

```yaml
# Spread pods across nodes — recommended for Deployment mode
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: caddy

nodeSelector: {}
tolerations: []
```

### Security context

```yaml
# Pod-level security context
podSecurityContext:
  fsGroup: 1000   # example — not needed for the default root user

# Container-level security context
# NET_BIND_SERVICE is required to bind ports 80/443.
# Default: drop all capabilities, keep NET_BIND_SERVICE, run as root.
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
  runAsUser: 0
  runAsGroup: 0
```

### Service labels

Extra labels on the LoadBalancer Service (useful for external-dns or LB selectors):

```yaml
service:
  enabled: true
  labels:
    external-dns.alpha.kubernetes.io/hostname: caddy.example.com
```

### IP Dual Stack (IPv4 + IPv6)

Enable dual-stack support for the LoadBalancer service (requires K8s 1.23+):

```yaml
service:
  enabled: true
  type: LoadBalancer
  ipDualStack:
    enabled: true
    ipFamilies:
      - IPv4
      - IPv6
    ipFamilyPolicy: PreferDualStack   # or RequireDualStack
```

---

## Examples

Ready-to-use values files are in [`examples/`](examples/):

| File | Description |
|---|---|
| [`caddy/baremetal.yaml`](examples/caddy/baremetal.yaml) | DaemonSet + hostPorts for bare-metal k3s |
| [`caddy/loadbalancer.yaml`](examples/caddy/loadbalancer.yaml) | Deployment + LoadBalancer for MetalLB / cloud |
| [`caddy/mail.yaml`](examples/caddy/mail.yaml) | L4 TCP passthrough for SMTP / IMAP (stack on top of either above) |
| [`caddy/full.yaml`](examples/caddy/full.yaml) | All optional plugins enabled |
| [`caddy/cert-manager.yaml`](examples/caddy/cert-manager.yaml) | TLS via cert-manager — ClusterIssuer + Certificate + spec.tls pattern |
| [`caddy/certmagic.yaml`](examples/caddy/certmagic.yaml) | TLS via CertMagic built-in ACME (no cert-manager needed) |
| [`caddy/ondemand-tls.yaml`](examples/caddy/ondemand-tls.yaml) | CertMagic On-Demand TLS — issue certs on first request |
| [`caddy/zerossl.yaml`](examples/caddy/zerossl.yaml) | CertMagic with ZeroSSL / External Account Binding |
| [`apps/nextcloud.yaml`](examples/apps/nextcloud.yaml) | Nextcloud values override |
| [`apps/mailu.yaml`](examples/apps/mailu.yaml) | Mailu values override |
| [`apps/gitea.yaml`](examples/apps/gitea.yaml) | Gitea values override |
| [`apps/grafana.yaml`](examples/apps/grafana.yaml) | Grafana values override |
| [`apps/jellyfin.yaml`](examples/apps/jellyfin.yaml) | Jellyfin values override |
| [`apps/vaultwarden.yaml`](examples/apps/vaultwarden.yaml) | Vaultwarden values override |
| [`apps/authelia.yaml`](examples/apps/authelia.yaml) | Authelia values override |
| [`apps/azuracast.yaml`](examples/apps/azuracast.yaml) | AzuraCast Ingress manifest |

---

## CI / Image build

Images are built on GitHub Actions using native runners (no QEMU):

| Platform | Runner |
|---|---|
| `linux/amd64` | `ubuntu-latest` |
| `linux/arm64` | `ubuntu-24.04-arm` |

Both jobs build simultaneously, then a merge job creates the multi-arch manifest. Tags pushed per release: `latest`, the release version from `VERSION` (e.g. `1.0.38`), and `sha-<short>`.

---

## What is verified, and what is not

The suite that backs the status line above covers, on a live cluster with real DNS:

- **Routing (16)** — path precedence, wildcard hosts, `rewrite-target`, server aliases, HTTPS upstreams, Ingress deletion removing the route without a restart.
- **Headers (17)** — request/response header injection and removal, security headers, `X-Forwarded-*`, real client IP.
- **Security (14)** — WAF on/off/detection per route, custom rules via ConfigMap, rate limiting, whitelist/blocklist CIDRs, basic auth, redirects.
- **Backend auth (4)** — `auth-policy` handler injection order, forward auth blocking anonymous requests and passing identity upstream.
- **Extended (21)** — transport timeouts, proxy versions, `tls-ondemand`, `tls-ca` overriding the Ingress CA, ConfigMap-driven WAF rules.
- **Streaming (5)** — SSE without buffering, WebSocket upgrade and frames, `Alt-Svc`, a real QUIC request.
- **Chart modes (5)** — Deployment with 2 replicas and 2 ready endpoints, own ingress class isolation, Redis-backed store, Caddyfile reloader, forward auth.

TLS was exercised end to end with cert-manager: a `ClusterIssuer` against the Let's Encrypt **staging** endpoint, a `Certificate` per hostname, two full rotations with zero ACME traffic reaching the Caddy pods.

Not exercised, and therefore not claimed: the `tracing` plugin against a real OTLP collector, `plugins.geoip` (needs a MaxMind database), and a complete caddy-security SSO login against a live identity provider.

---

## Acknowledgements

Built on top of:

- [Caddy](https://github.com/caddyserver/caddy) by [Matt Holt](https://github.com/mholt) and contributors
- [xcaddy](https://github.com/caddyserver/xcaddy) by the Caddy team
- [Bitnami Redis](https://github.com/bitnami/charts/tree/main/bitnami/redis) chart for the optional bundled Redis
- All plugin authors listed in the [What's inside](#whats-inside) table above

---

## License

MIT
