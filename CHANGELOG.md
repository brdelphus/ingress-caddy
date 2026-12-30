## [0.9.57] - 2026-12-30

### Added

- Second Grafana dashboard shipped by the chart: `Caddy Ingress + WAF`
  (`helm/dashboards/caddy-ingress-waf.json`, uid `caddy-ingress-waf`), toggled by
  `grafanaDashboards.waf` (default `true` when `grafanaDashboards.enabled`).
  40 panels in five rows: overview (pods up, req/s, p95, Apdex with the real
  buckets `le=0.25`/`le=1.0`, 5xx, 4xx, WAF blocks, unhealthy upstreams), traffic
  per `server`/`host`/code, latency percentiles and slowest/most-requested hosts,
  upstreams + L4 (`caddy_layer4_proxy_connections_total`) + runtime, and the
  Coraza WAF.
- WAF panels read Loki, not Prometheus: Coraza exposes no metrics. Blocking
  events come from the caddy structured log
  (`logger="http.handlers.waf"`, `msg="WAF rule violation detected"` → `hostname`,
  `uri`, `client_ip`, `rule_id`), and the CRS rule id/message from the
  `Coraza: Warning. <msg> [file "..."] [line "N"] [id "NNNN"]` text lines, which
  need `| json | line_format "{{.msg}}" | regexp …` because the quotes are
  escaped inside the JSON `msg` field.
- Dashboard variables: `datasource` (Prometheus), `loki`, `loki_namespace`
  (textbox, default `caddy`) and `host`.
- README: note that when Grafana runs behind this ingress the WAF blocks its own
  `/api/ds/query` posts (CRS 932235/942100 → 403 → "No data") and the fix is a
  per-ingress `waf-rules-configmap` with `ctl:ruleEngine=Off` for `^/(api|apis)/`.

## [0.9.56] - 2026-12-28

### Fixed

- Chart `0.9.55` pointed at image `1.0.43`, which never shipped: bumping
  `coraza-caddy` to `v2.7.1` (Coraza `v3.8.2`) breaks the xcaddy build in this
  plugin set. Coraza `v3.8.2` calls `(*jsonschema.Schema).GetUnresolvedReferenceURIs`,
  which exists in `github.com/kaptinlin/jsonschema` up to `v0.4.x`, but another
  plugin in the build raises that module to `v0.7.7` through MVS
  (`go: upgraded github.com/kaptinlin/jsonschema v0.4.6 => v0.7.7`), so the
  standard operator fails to compile:
  `internal/operators/validate_schema.go:175:27: schema.GetUnresolvedReferenceURIs
  undefined (type *jsonschema.Schema has no field or method ...)`. Pin stays on
  `coraza-caddy v2.7.0` (Coraza `v3.8.1`, which does not use that API) and the
  image stays `1.0.42`. Revisit once upstreams publishes a Coraza release that
  works with a newer `kaptinlin/jsonschema`, or when the module that pulls
  `v0.7.7` is identified and a `--replace` can be proven safe.

## [0.9.54] - 2026-12-16

### Security

- Image `1.0.42`: go-jose v3 is replaced by our v3 backport fork
  (`github.com/brdelphus/go-jose/v3@v3.0.6`), which closes CVE-2026-116585,
  CVE-2026-116586 and CVE-2026-116587 (GO-2026-6810/6811/6812). Caddy 2.11.9
  links go-jose v3 in through `caddypki -> smallstep/certificates v0.30.2 ->
  go.step.sm/crypto`; upstream only fixed these on the v4 line, and its `v3`
  branch carries just the RSA JWK DoS backport. The fork is upstream `v3` head
  plus the missing three backports (JSON nesting depth, CBC-HMAC empty
  ciphertext, nil verification keys), tagged `v3.0.6`.
- `Build and Push Caddy Image` runs Trivy on the merged image and uploads the
  SARIF to the Security tab (new `scan` job). Until now the ingress image was
  never scanned in CI — the gateway repo had it, this one did not.

## [0.9.53] - 2026-12-16

### Documentation

- README "Observability": the metrics path (admin `:2019`, headless Service,
  ServiceMonitor) and why it never crosses the Ingress, `metrics.perHost` with
  `observeCatchallHosts = false` for bounded cardinality, and the dashboard
  switch. `grafanaDashboards.folderAnnotation` now states that the
  kube-prometheus-stack sidecar (2.14.3) has no `FOLDER_ANNOTATION` configured
  and files the dashboard under General regardless.

## [0.9.52] - 2026-12-16

### Fixed

- Painel "Erros 5xx" do dashboard agora devolve 0 em vez de "no data" quando
  não há 5xx (a série simplesmente não existe nesse caso).

## [0.9.51] - 2026-12-16

### Added

- `metrics.perHost` (default `true`) and `metrics.observeCatchallHosts`
  (default `false`) render the global `metrics { per_host }` block, so the HTTP
  metrics carry a `host` label. Without it `caddy_http_requests_total` only has
  `handler` and `server` and no dashboard can break down by site. Caddy bounds
  the cardinality by itself: only configured hosts get a series.
- Grafana dashboard `dashboards/caddy-ingress.json` (traffic, latency, status
  codes, bytes, upstream health, runtime, admin API) shipped as a ConfigMap
  when `grafanaDashboards.enabled` is true — labelled `grafana_dashboard=1`,
  which the kube-prometheus-stack sidecar picks up cluster-wide
  (`NAMESPACE=ALL`). `grafanaDashboards.namespace` and `.folderAnnotation` move
  it to the monitoring namespace and a folder if wanted.

## [1.0.41] - 2026-12-16

### Changed

- `coraza-caddy` v2.6.2 -> v2.7.0 (exposes the interrupting rule in the
  error message and the violation log, plus dependency refreshes). Keeps
  the WAF engine in step with the caddy-gateway data plane image.
- Data plane rebuild keeps the Go 1.27.5 toolchain and the module pin
  `caddy-k8s@46c94f5`; the four `go-jose/v3` entries and the ten
  `caddy-security` entries in govulncheck remain unfixed upstream.
## [1.0.40] - 2026-12-15

### Changed

- Module pin `caddy-k8s@46c94f5`: go 1.26.12 and refreshed dependencies
  (golang.org/x/net 0.65.0, go.opentelemetry.io 1.48.0, klauspost/compress
  1.21.0, grpc 1.86.0). The previous pin built a binary with a Go 1.26.2
  standard library and an x/net that govulncheck flags; four go-jose/v3
  entries remain because no fixed release exists upstream.
## [1.0.39] - 2026-12-15

### Fixed

- `caddy.ingress/response-headers` deletions now land. The header handler was
  programmed without `deferred`, so Caddy applied the `delete` ops to
  `w.Header()` before running the next handler — i.e. before `reverse_proxy`
  copied the upstream headers — and `-X-Foo` never removed anything the backend
  sent. The security headers handler had the same shape and is deferred too
  (module `ebd1e59`).

## [1.0.38] - 2026-12-09

### Changed

- Re-pin the module to caddy-k8s `f004390` after rewriting that repository's
  history. No code change: the commit is byte-identical, only commit messages
  were rewritten.
## [0.9.45] - 2026-12-09

### Fixed

- `service.externalTrafficPolicy` is only rendered for `LoadBalancer` and
  `NodePort` Services. It was emitted unconditionally, so a `ClusterIP` Service
  was rejected by the API server ("may only be set for externally-accessible
  services").

## [0.9.44] - 2026-12-09

### Added

- Render-time guard: `workloadType: Deployment` together with
  `hostPorts.enabled=false` and `service.enabled=false` now fails at template
  time, instead of installing a controller nothing can reach.
## [0.9.43] - 2026-12-09

### Fixed

- `tls.certManagerCSI.enabled` is now `false` by default and the template fails
  fast when it is enabled with an empty `dnsNames`. Previously the default
  install requested a certificate with no identifiers, cert-manager answered
  `400 acme malformed: NewOrder request did not specify any identifiers`, and the
  pod stayed in `ContainerCreating` forever waiting for the volume.
## [0.9.42] - 2026-12-09

### Added

- `hostPorts.http3` (default on): expose UDP 443 as a hostPort, and as a UDP port
  on the Service in Deployment mode. Caddy serves HTTP/3 over UDP 443 and
  advertises it with `Alt-Svc` on every HTTPS response; without the mapping the
  QUIC handshake was refused while clients still tried it.
## [1.0.37] - 2026-12-09

### Fixed

- `caddy-k8s`: routes are no longer wrapped in a terminal host route with a
  `subroute`. A request that missed every path of that Ingress was answered with
  an empty 200 and the route list stopped there, so a second Ingress for the same
  host was unreachable. Each path is now its own top-level route carrying the
  host match (IP guards and the CORS preflight included), which lets a miss fall
  through — combined with specificity ordering, that is longest-prefix-wins
  across Ingresses.
## [1.0.36] - 2026-12-09

### Fixed

- `caddy-k8s`: two Ingresses sharing a host no longer fight over it. Host routes
  are terminal and were pushed in event order, so an Ingress owning `/` matched
  every request and the longer prefixes of another Ingress for the same host were
  never reached. Ingress-owned routes are now kept in descending path length
  (ACME challenge first), giving longest-prefix-wins across Ingresses.
- `caddy-k8s`: the security headers of Ingress routes now come from the chart
  instead of a hard-coded list, so `securityHeaders.permissionsPolicy` (and every
  other header in that block) actually reaches Ingress-served hosts.
- `securityHeaders.hsts.maxAge` rendered as `3.1536e+07` — Helm passed the YAML
  integer straight into the Caddyfile.
## [1.0.35] - 2026-12-09

### Fixed

- `caddy-k8s@bdd95f9`: repointing an Ingress at a different
  `spec.tls.secretName` appends a second `load_pem` entry for the same host, and
  Caddy keeps serving whichever entry it loaded first — the host stayed on the
  stale certificate until a restart. Superseded entries are now unloaded, so the
  newest certificate for a host is authoritative.
## [0.9.38] - 2026-12-09

### Fixed

- Chart: `tls.acme.storage: filesystem` was documented as `/data/caddy` but never
  rendered, so CertMagic wrote its accounts and certificates to
  `/root/.local/share/caddy` — outside the persistive volume. Every pod restart
  registered a fresh ACME account (Let's Encrypt `429 /acme/new-acct`) and lost
  the issued certificate. Now emits `storage file_system <tls.acme.storagePath>`
  (default `/data/caddy`).

## [1.0.34] - 2026-12-09

### Fixed

- `caddy-k8s@d50a493`: TLS automation policies are looked up by array index instead
  of `/id/<id>`. The `/id/` lookup misses array entries, so every sync appended a
  duplicate policy and the config load failed with `duplicate ID ... found at
  policies/1 and policies/2`, cancelling ACME orders in flight.

## [1.0.33] - 2026-12-09

### Fixed

- `caddy-k8s@797bf4b`: the controller owns the HTTP→HTTPS redirects
  (`automatic_https.disable_redirects`) and emits them for every Ingress with a
  `spec.tls` block, excluding `/.well-known/acme-challenge/*`. Caddy's automatic
  redirect answered 308 for the challenge path too, so `tls: certmagic` issuance
  failed with `tls: internal error`.

## [1.0.32] - 2026-12-09

### Fixed

- `caddy-k8s@cafdf49`: `tls: certmagic` now works — the HTTP→HTTPS redirect no
  longer swallows `/.well-known/acme-challenge/`, which made Let's Encrypt's
  HTTP-01 validation fail with `tls: internal error`.
- `caddy-k8s@cafdf49`: deleting an Ingress (or its Secret) unloads the certificate
  instead of leaving it served by every pod until a restart.

## [1.0.31] - 2026-12-09

### Fixed

- `caddy-k8s@4bebc87`: config writes fall back to `PATCH` when the target path
  already exists. `PUT` only creates, so Caddy answered `409` and the access-log
  `skip_hosts` list was never updated — `caddy.ingress/access-log: "false"`
  Ingresses kept being logged.

## [1.0.30] - 2026-12-09

### Fixed

- `caddy-k8s@b2c20a8`: the module-wide skip lists (`automatic_https.skip_certificates`
  and the access-log `skip_hosts`) are written once by a debounced reconcile
  instead of once per Ingress. The per-Ingress writes reloaded Caddy mid-sync,
  so the lists ended up holding only the first Ingress and flipped between
  values continuously.

## [1.0.29] - 2026-12-09

### Fixed

- `caddy-k8s@0e76c5f`: every admin write is conditional on the live config, so a
  module restart no longer triggers another reload (reload loop with hundreds of
  cancelled writes per minute). Access logging, the default logger's exclude
  list, `skip_hosts` and the certificate push all compare first; the push also
  creates `load_pem` when it is still null instead of failing with 500.

## [1.0.28] - 2026-12-09

### Fixed

- `caddy-k8s@7cc3920`: CORS headers are only sent when the request Origin is in the
  allowed list. A single-origin Ingress used to answer every client with
  `Access-Control-Allow-Origin` set to the configured origin.

## [1.0.27] - 2026-12-09

### Fixed

- `caddy-k8s@822861a`: certificates are appended to `tls.certificates.load_pem`
  instead of replacing the whole object. Each push used to evict the previously
  loaded certificate, so only the last Secret-backed Ingress kept its TLS.

## [1.0.26] - 2026-12-09

### Fixed

- `caddy-k8s@60f32e8`: the controller no longer re-pushes an identical certificate on
  every start. The push rewrote the config, which reloaded Caddy, which
  re-provisioned the module — a reload storm that also left Ingresses without
  their certificate on some pods.

## [1.0.25] - 2026-12-09

### Fixed

- `caddy-k8s@9ac5265`: the controller no longer fights Caddy's config reload.
  Routes are built with pod IPs from the start (endpoint index seeded with a
  synchronous list) and `automatic_https.skip_certificates` is only written when
  the live config differs, so a module restart cannot trigger another reload.
- Secret-backed hosts are registered as managed before the certificate is
  pushed, so automatic HTTPS does not open an ACME order for a private name
  while cert-manager is still issuing.

# Changelog

## 1.0.24 / chart 0.9.27

#### Fixes

- **Load balancing across replicas.** Routes dialled the Service DNS name, so
  Caddy had a single upstream: the keepalive pool pinned one connection to one
  replica and every request landed on the same pod no matter how many replicas
  existed. The controller now indexes EndpointSlices and programs one upstream
  per ready pod with a `round_robin` selection policy, updating on pod churn.
- **Certificate pushes are retried.** A config reload cancelled the push
  mid-flight and nothing retried it, so that pod answered TLS handshakes with
  `tlsv1 alert internal error` until the next watch event minutes later — part
  of a DaemonSet served HTTPS and part did not. Pushes now use their own context
  with exponential backoff.
- **No more ACME orders for Secret-backed hosts.** Hosts whose certificate comes
  from an Ingress Secret are written into `automatic_https.skip_certificates`,
  so Caddy no longer races its own Let's Encrypt order against it (failed
  handshakes during the order, duplicate-certificate quota spent).

- **RBAC for EndpointSlices.** The ClusterRole now grants `discovery.k8s.io`
  `endpointslices` so the controller can resolve pod addresses.

#### Dependency updates

- Base caddy `2.11.2` → `2.11.9`; caddy-k8s pinned to `897e61c`
- caddy-l4 `0.1.0` → `0.1.3`, cache-handler `0.16.0` → `0.17.0`
- coraza-caddy `2.5.0` → `2.6.2`, caddy-crowdsec-bouncer `0.12.1` → `0.15.1`
- caddy-security `1.1.62` → `1.8.1`, caddy-defender `0.10.0` → `0.10.2`
- caddy-storage-redis `1.8.0` → `1.9.0`

## 1.0.23 / chart 0.9.26

#### Fixes

- Create the Caddy `tls` app before pushing a certificate. A Caddyfile without
  any `tls` directive leaves `apps/tls` unset, and the admin API cannot POST
  below an unset app (`invalid traversal path at: config/apps/tls/certificates`),
  so on a DaemonSet the Ingress served HTTPS only on the nodes whose pods
  happened to carry the app. Bumps caddy-k8s to ffb3c7b.
- Drop `caddy-kubernetes-storage` from the image: the module is no longer
  published, so the build failed at `go get`. CertMagic keeps `filesystem` and
  `redis` storage; TLS for Ingresses still comes from cert-manager Secrets.

## [1.0.22] - 2026-05-05

### Dependency updates

- **caddy-kubernetes-storage** pinned to `22ad645`
- **caddy-storage-redis** pinned to `v1.8.0`

### Helm chart: 0.9.25

---

## [1.0.21] - 2026-04-22 (Helm chart: 0.9.24)

### Bug Fixes

- **RBAC: `ingresses` missing `patch` verb** — caddy-k8s auto-patches the `caddy.ingress/waf-rules-configmap` annotation back onto the Ingress after creating the ConfigMap, but the ClusterRole only granted `get/list/watch`. Every sync cycle logged a 403 Forbidden. Added `patch` to the `ingresses` rule.

### Helm chart: 0.9.24 (was 0.9.23)

---

## [1.0.21] - 2026-04-22

### Dependency Updates

- **coraza-caddy** v2.4.0 → v2.5.0
- **caddy-ratelimit** commit pin → v0.1.0 (first stable release)
- **caddy-maxmind-geolocation** v1.0.1 → v1.0.3
- **caddy-crowdsec-bouncer** v0.10.1 → v0.12.1
- **caddy-security** v1.1.59 → v1.1.62

### Helm chart: 0.9.23

---

## [1.0.20] - 2026-04-19

### Bug Fixes

- **`admin.api` INFO suppression not working** — setting `level: WARN` on a named logger without a writer is silently ignored by Caddy. Fixed by giving the `admin.api` logger a full config (writer + encoder + level + include filter) AND adding `admin.api` to the default logger's exclude list. Also moved all default logger configuration into a single `configureDefaultLogger()` call so `http.log.access` and `admin.api` excludes are always written together.

### Helm chart: 0.9.22

---

## [1.0.19] - 2026-04-19

### Bug Fixes

- **Caddyfile crash on `verbose_logs`** — `verbose_logs` was missing from `UnmarshalCaddyfile`, causing Caddy to exit with `unknown k8s_ingress option: verbose_logs`.

### Helm chart: 0.9.21

---

## [1.0.18] - 2026-04-18

### New Features

- **`verbose_logs` option** — new `k8sIngress.verboseLogs` Helm value (default `false`). When off: per-ingress sync/annotation events are demoted to Debug level; the `admin.api` logger is set to WARN, hiding per-request INFO entries while keeping errors visible. Set to `true` to restore full Info-level logging for debugging.

### Bug Fixes

- **`config is unchanged` log noise** — the access log manager was PATCHing `skip_hosts` on every 30s ingress re-sync even when the list hadn't changed, causing Caddy to emit a `"config is unchanged"` INFO line per ingress per cycle. Fixed by tracking the last-sent skip list and skipping the PATCH when the value is identical.

### Helm chart: 0.9.20

---

## [1.0.17] - 2026-04-18

### Bug Fixes

- **Duplicate access log entries (real fix)** — root cause identified: Caddy's default global logger catches ALL log entries including `http.log.access.*`, and the named "access" logger also receives the same entries via `default_logger_name` routing — producing two writes per request. Fixed by restoring `include: ["http.log.access"]` on the "access" logger (limiting its scope) AND configuring the default global logger with `exclude: ["http.log.access"]` (removing it from the catch-all). Each request now produces exactly one access log line.

### Helm chart: 0.9.19

---

## [1.0.16] - 2026-04-18

### Bug Fixes

- **Duplicate access log entries** — every HTTP request was written twice: once via the global `include: ["http.log.access"]` filter on the named logger, and once via the server's `default_logger_name` routing. Fixed by removing the `include` filter; entries now reach the "access" logger only through `default_logger_name`, producing exactly one line per request.

### Helm chart: 0.9.18

---

## [1.0.15] - 2026-04-18

### Bug Fixes

- **Access logging missing for HTTP requests** — `accessLogManager` only configured access logging on the HTTPS server (`srv0`). Requests arriving on the HTTP server (`srv1`, port 80) produced no access log entries. Fixed by passing `httpServerName` to the manager; `Enable()` and `rebuild()` now configure and maintain `skip_hosts` on both servers.

### Helm chart: 0.9.17

---

## [1.0.14] - 2026-04-18

### Bug Fixes

- **`Enable()` 409 on module restart** — `PUT /config/logging/logs/access` returned `409 key already exists` on every Caddy config reload because the "access" logger persists across module restarts. Added `putOrPatch()` helper to `adminClient` that retries with `PATCH` on 409, and switched both `PUT` calls in `Enable()` (logger registration and server logs config) to use it. Access logging now enables cleanly on restart without error logs.

### Helm chart: 0.9.16

---

## [1.0.13] - 2026-04-18

### Bug Fixes

- **`skip_hosts` 409 on Unskip** — Caddy's admin `PUT` creates a key and returns 409 if it already exists; `PATCH` replaces an existing value. After the first `Skip()` call created the `skip_hosts` key, subsequent `rebuild()` calls from `Unskip()` used `PUT` and got `409 key already exists`. Fixed by including `skip_hosts: []` in the `logs` payload written by `Enable()` (guaranteeing the key exists) and switching `rebuild()` to `PATCH`.
- **Helm: ConfigMap RBAC** — added `configmaps` `get/list/watch/create/update/patch` to the ingress controller `ClusterRole` so the WAF rules ConfigMap auto-creation and `auth-policy` ConfigMap reads work across all ingress namespaces.

### Helm chart: 0.9.15

---

## [1.0.12] - 2026-04-18

### Bug Fixes

- **Infinite config-reload loop eliminated** — every admin API mutation triggers a Caddy config reload which restarts `k8s_ingress`, which would sync all ingresses again, mutate again, and loop forever. Fixed by fetching the current route JSON and normalising both sides before deciding to upsert. If the content is already identical the call returns immediately without touching the config, so no reload is triggered and the module reaches a stable state after the first successful add.

### Helm chart: 0.9.14

---

## [1.0.11] - 2026-04-18

### Bug Fixes

- **Duplicate `@id` on config reload eliminated** — when Caddy performs an in-place config reload, the old and new `k8s_ingress` module instances overlap. Both would see the same ingress and race to upsert its route, producing `duplicate ID found at routes/1 and routes/2`. Fixed by tying all admin API calls in `handleAdd`/`handleDelete` to a `context.Context` that is cancelled when `Stop()` is called on the old instance, so in-flight calls from the dying instance are aborted before the new instance starts.

### New Features

- **Structured annotation logging** — on every ingress sync (startup, reload, create, annotation update), caddy-k8s now logs:
  - `k8s_ingress: syncing ingress` with `ingress`, `hosts`, and `class` — emitted unconditionally so restarts and reloads are always visible.
  - `k8s_ingress: ingress annotations` listing every non-default annotation value (WAF mode, rate limit, CORS origins, whitelist/blocklist, basic auth realm, rewrite target, request/response header keys, TLS handler, body size limit, proxy timeouts, etc.). Only emitted when at least one annotation is set.

### Helm chart: 0.9.13

---

## [1.0.10] - 2026-04-18

### Bug Fixes

- **WAF annotation no longer fails with unmarshal error** — `coraza-caddy` expects `directives` as a single newline-joined string; we were passing a `[]string`, causing `cannot unmarshal array into Go struct field corazaModule.directives of type string` and rejecting the entire route. Fixed by joining the directive slice with `\n` before serialising.
- **`upsertRoute` retries after admin API restart** — an in-place Caddy config reload (triggered by every admin API write) briefly takes the admin API offline. The subsequent POST to re-add the route would fail, leaving the ingress without a route until the next annotation change. Fixed by retrying up to 3 times with 0 / 500 ms / 1 s backoff.

### Helm chart: 0.9.12

---

## [1.0.9] - 2026-04-18

### Bug Fixes

- **Concurrent `handleAdd` race eliminated** — during Caddy config reloads, the old and new module instances overlap. Both would see no existing route (404) and race to POST it, producing a `duplicate @id` error and leaving a stale route behind after the loser's DELETE. Fixed by adding a per-Ingress mutex via `sync.Map` in `App`; `handleAdd` and `handleDelete` now serialize per `namespace/name` key across concurrent instances.

### Helm chart: 0.9.11

---

## [1.0.8] - 2026-04-18

### Chore

- **Bump Go 1.26.1 → 1.26.2** — resolves govulncheck CVEs GO-2026-4863/4864/4865/4866/4867 in the Go standard library (`crypto/tls`, `crypto/x509`, `html/template`).

### Helm chart: 0.9.10

---

## [1.0.7] - 2026-04-18

### Bug Fixes

- **Route upsert no longer fails with duplicate `@id` error** — `PUT /id/<id>` momentarily indexes both the old and new route entries before removing the old one, causing Caddy to reject the update with `duplicate ID found at routes/1 and routes/2`. Fixed by switching to DELETE + POST, which removes the existing route atomically before re-adding the updated one.
- **`X-Real-IP` / `X-Forwarded-For` headers now carry the real client IP** — the `{client_ip}` Caddyfile shorthand is not a raw JSON placeholder; `{http.vars.client_ip}` is the correct form in the admin-API JSON config. Changed `injectRealIP` to use `{http.vars.client_ip}` so the headers expand to the trusted-proxy-aware client IP instead of the literal string `{client_ip}`.

### Helm chart: 0.9.9

- **Placeholder `:80` / `:443` blocks now carry a `respond /healthz 200` route** — empty server blocks leave the `routes` field as `null` in Caddy's JSON config. When `k8s_ingress` tries to POST a new route to a null array, Caddy returns `cannot unmarshal object into RouteList`. The placeholder routes initialise the array so dynamic route injection works on a fresh pod.

---

## [1.0.6] - 2026-04-17

### Bug Fixes

- **`http_server_name` Caddyfile directive now recognized** — `UnmarshalCaddyfile` was missing the `http_server_name` case, causing a parse error when `k8sIngress.httpServerName` was set via helm values.

### Helm chart: 0.9.8

---

## [1.0.5] - 2026-04-17

### Bug Fixes

- **k8s_ingress deadlock fixed at root** — server name discovery moved from `Start()` to `Provision()` using `ctx.App("http")` (in-process Go API). `Provision()` is called before Caddy acquires the config write-lock, so accessing the HTTP app's `Servers` map is safe. `Start()` no longer calls the admin API at all; the goroutine fallback polls with retry only if `Provision()` couldn't discover names.

### Helm chart: 0.9.7

---

## [1.0.4] - 2026-04-17

### Bug Fixes

- **k8s_ingress now starts and watches Ingress resources** — `Start()` was calling `GET /config/apps/http/servers` while Caddy held the config write-lock, causing a permanent deadlock: the admin API read blocked forever, `Start()` never returned, and no Ingress routes were ever injected. Fixed by spawning the server-name resolution + informer in a goroutine so `Start()` returns immediately. `resolveServerName` now retries with a 5-second timeout per attempt.
- **Placeholder `:443` block no longer fails to parse** — bare `tls` directive is invalid in a port-based site block; changed to `tls {}` (block form), then removed entirely since the placeholder only needs to anchor the server for k8s_ingress discovery (the deadlock fix above makes this moot anyway).
- **k8s_ingress server names now configured explicitly** — added `server_name` / `http_server_name` to the `k8s_ingress` Caddyfile block (values: `serverName`, `httpServerName`) to bypass auto-discovery and avoid the admin API call even in edge cases where the goroutine fix might race.

### Helm chart: 0.9.6

---

## [1.0.3] - 2026-04-16

### Bug Fixes

- **Caddy container no longer exits immediately on startup** — Dockerfile was missing `CMD`; the binary printed help text and exited. Added `CMD ["run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]` to the Dockerfile and matching `args` to the DaemonSet template so both the image default and the chart are self-consistent.
- **Liveness/readiness probes now reach the admin API** — `admin` was bound to `localhost` and probes used `host: localhost`, which the kubelet resolves to the *node's* loopback rather than the pod's. Changed `admin.host` default to `""` (binds `0.0.0.0`) and removed the `host:` override from both probes. Affected all deployments using `hostPorts` (non-`hostNetwork`); pods were killed after ~70 s by the failing liveness probe.

### Helm chart: 0.9.5

---

## [1.0.2] - 2026-04-02

### New Features

- **`caddy.ingress/auth-policy` annotation** — reference a ConfigMap (same namespace) whose `handler` key contains raw Caddy handler JSON. Injected into the route after the WAF and before the reverse_proxy, enabling caddy-security authorization policies without editing the Caddyfile directly.

### Helm chart: 0.9.4

- **`imagePullSecrets`** — support private container registries
- **`affinity`** — pod affinity/anti-affinity rules
- **`podSecurityContext`** — pod-level security context
- **`securityContext`** — container-level security context; defaults to `NET_BIND_SERVICE` + drop all other capabilities
- **`service.labels`** — extra labels on the LoadBalancer Service
- **Bug fix:** `podAnnotations` was applied to DaemonSet metadata instead of the pod template

---

## [1.0.2] - 2026-04-02

### Security

- **Base image switched from Alpine 3.23 to Chainguard static (Wolfi)** — eliminates all OS-level CVEs (16 found by Grype on Alpine: 3 High, 10 Medium, 3 Low in `curl`, `libcrypto3`, `nghttp2-libs`, `busybox`). Chainguard images are rebuilt daily with automated patching.
- **Binary now built with `CGO_ENABLED=0`** — fully static binary, no libc dependency, runs on any Linux kernel.

### Helm chart: 0.9.3

---

## [1.0.1] - 2026-04-01

### Security

- **CVE-2026-30836 (CRITICAL)** — upgraded `github.com/smallstep/certificates` from `v0.30.0-rc3` to `v0.30.0` — unauthenticated certificate issuance via SCEP Update Request
- **CVE-2026-33186 (CRITICAL)** — upgraded `google.golang.org/grpc` from `v1.79.1` to `v1.79.3` — authorization bypass via improper HTTP/2 path validation
- **CVE-2026-22184 (HIGH)** — added `apk upgrade --no-cache` in Docker final stage to patch `zlib 1.3.1-r2` → `1.3.2-r0` (buffer overflow in untgz utility)

### Helm chart: 0.9.2

---

## [1.0.1] - 2026-03-31

### Bug Fixes

- **WAF: OWASP CRS rules were never loaded** — `wafHandler()` in caddy-k8s was missing the three mandatory `Include` directives (`@coraza.conf-recommended`, `@crs-setup.conf.example`, `@owasp_crs/*.conf`). `load_owasp_crs: true` only makes the virtual paths available; without the Includes, zero CRS rules were evaluated on any Ingress with `caddy.ingress/waf: on`.
- **WAF: `SecRuleEngine` ordering fixed** — In both caddy-k8s and the Helm Caddyfile snippet, `SecRuleEngine` was placed before the CRS Includes. Since `@coraza.conf-recommended` resets it to `DetectionOnly`, our `On` override must come *after* all Includes.

### Helm chart: 0.9.1

---

Versions track the `ingress-caddy` image. The Helm chart version is independent
but its `appVersion` always matches the image version.

## [1.0.0] - 2026-04-01

### Breaking Changes

- Image versioning switched from Caddy version (`2.11.2`) to ingress-caddy version (`1.0.0`).
  Update `image.tag` in your `values.yaml` if overriding it.

### Changes

- First versioned release under the `ingress-caddy` name (formerly `caddy-custom`)
- Image: `ghcr.io/brdelphus/ingress-caddy:1.0.0`
- Built on Caddy `2.11.2`
- Module updates: coraza-caddy `v2.4.0`, caddy-maxmind-geolocation `v1.0.2`, caddy-security pinned to `v1.1.59`

### Helm chart: 0.9.0

---

## [0.8.2] - 2026-04-01

### Fixes

- `.cr-config.yaml`: chart-releaser now correctly targets `ingress-caddy` repo
- `docker/build.sh`: default image name updated to `ingress-caddy`
- README: corrected `ingressClassName` examples (`caddy`, not `ingress-caddy`)

---

## [0.8.1] - 2026-03-31

### Changes

- Repo renamed from `caddy-custom` to `ingress-caddy`
- Image renamed to `ghcr.io/brdelphus/ingress-caddy`
- Default `IngressClass` changed from `caddy-custom` to `caddy` — update `spec.ingressClassName` in existing Ingress resources

---

## [0.8.0] - 2026-03-31

### New Features

- **HTTP access logging** — enable server-wide access logging with `k8sIngress.accessLog: true` in Helm values (or `access_log on` in the Caddyfile). Logs are written to stderr in JSON format. Requires the Caddy logging subsystem to be initialised; caddy-k8s sets this up automatically on startup.
- **Per-Ingress access log opt-out** (`caddy.ingress/access-log: "false"`) — suppress access logs for specific Ingresses while keeping global logging enabled. Caddy's `skip_hosts` is rebuilt incrementally as Ingresses are added or removed.
- **Per-Ingress request header manipulation** (`caddy.ingress/request-headers`) — set or delete HTTP request headers before they are forwarded upstream. Format: `Header=Value,-DeleteMe`. Caddy placeholders (e.g. `{client_ip}`) are supported.
- **Per-Ingress response header manipulation** (`caddy.ingress/response-headers`) — set or delete HTTP response headers before they reach the client. Runs after global security headers, so per-Ingress annotations can override them.

### Helm

- New value `k8sIngress.accessLog` (default `false`) — controls `access_log on/off` in the `k8s_ingress` Caddyfile block.

---

## [0.7.0] - 2026-03-31

### Breaking Changes

- **`caddy.ingress/plain-http` annotation removed** — Ingresses without `spec.tls` are now plain HTTP automatically. No annotation needed; remove it from existing Ingresses.
- **`k8sIngress.enabled` removed** — the chart is the ingress controller; the flag no longer exists. Remove it from your `values.yaml`.
- **Global `:80 → https` redirect removed** from the Caddyfile template — it conflicted with HTTP-only Ingresses. Add an explicit `ssl-redirect` annotation per Ingress if needed.

### TLS Model Overhaul

The TLS model has been completely redesigned around `spec.tls` as the authoritative signal:

- **`spec.tls` is required for HTTPS.** Ingresses without it are served over plain HTTP. There is no automatic TLS.
- New **`caddy.ingress/tls`** annotation declares which handler manages the certificate:
  - `certmagic` — CertMagic issues the cert via ACME proactively (within seconds of Ingress creation, no `secretName` needed)
  - `cert-manager` — cert-manager creates the Secret in `spec.tls.secretName`; caddy-k8s loads and watches it
- TLS Secrets must exist in the **same namespace as the Ingress**.

### New Features

- **Per-Ingress on-demand TLS** (`caddy.ingress/tls-ondemand: "true"`) — issue the cert on the first TLS connection instead of proactively. Requires `caddy.ingress/tls: certmagic`. Global `ask` URL and rate limits (configured in Helm values) still apply.
- **Per-Ingress custom CA** (`caddy.ingress/tls-ca: "<url>"`) — use a different ACME CA for a specific Ingress (e.g. ZeroSSL, Google Trust Services) while others use the global default.
- **Per-Ingress EAB credentials** (`caddy.ingress/tls-ca-secret: "<name>"`) — reference a K8s Secret (same namespace) containing `key_id` and `mac_key` for CAs that require External Account Binding.

### Improvements

- WAF setup clarified: `plugins.coraza.enabled: true` loads the Coraza module and configures the OWASP ruleset; `k8sIngress.security.waf: true` injects the handler into every Ingress route. Both are required. Per-route override via `caddy.ingress/waf: "off"|"on"|"detection"`.
- New example files: `cert-manager.yaml`, `certmagic.yaml`, `ondemand-tls.yaml`, `zerossl.yaml` — each explains both global and per-Ingress usage.
- All app examples (`nextcloud`, `mailu`, `gitea`, `grafana`, `jellyfin`, `vaultwarden`, `authelia`, `azuracast`) updated with `cert-manager.io/cluster-issuer` annotation and `spec.tls.secretName`.

---

## [0.6.0] - 2026-02-xx

### New Features

- Built-in config reloader (`k8s_config_reloader`) — watches the Caddyfile ConfigMap and calls `POST /load` on change; no pod restart needed.
- Optional Redis store for persistent Ingress → route ID tracking across Caddy restarts.
- `spec.tls` support — caddy-k8s loads `kubernetes.io/tls` Secrets and watches them for renewals.
- `caddy.ingress/plain-http` annotation for HTTP-only Ingresses (superseded in 0.7.0).
- CertMagic ACME with on-demand TLS, EAB, and DNS-01 challenge support added to Helm values.
- `caddy-security` plugin for authentication and SSO.
- `caddyfile.extraGlobalOptions` escape hatch for custom global Caddyfile directives.
- `caddy-kubernetes-storage` and `caddy-storage-redis` for CertMagic cert persistence.