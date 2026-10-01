# Unified adapter: low-level design


Repos: `OpenAgriNet/network-adapter` (branch `development`), `helmcharts` (`charts/adapter-service`)

Contents: 1 Objective, 2 Existing design, 3 Proposed design (incl. config diff), 4 Changes needed,
5 Sequence, 6 Hop inventory, 7 Cost, 8 Open questions, 9 Risks, 10 Tests, 11 Work breakdown.

---

## 1. Objective

Run consumer, network and provider adapters as **one process, one YAML, one pod**.
The tiers stay separate modules on separate URL paths, and calls between them stay
inside the process instead of crossing the cluster network.

| | Goal | Non-goal |
|---|---|---|
| 1 | One config file (`unified-config.yaml`) defining all three tiers as modules | Merging the tiers' logic or plugins |
| 2 | Tier-to-tier calls use `inproc://` (no DNS, TCP, Service or second pod) | Removing external hops (discovery service, upstream APIs, registry) |
| 3 | Same image (`openagrinet/network-adapter`) | A new binary or Dockerfile |
| 4 | Split deployment keeps working unchanged (`http://` routes) | Deprecating the three-config setup |
| 5 | Keep sign / validateSign between tiers (decided 2026-10-01: "keep it for now") | Removing crypto from internal hops |

Success: a `discover` from the app reaches the discovery service, and a `select` reaches
an upstream API, with **zero pod-to-pod HTTP calls** between the three tiers. Existing
split deployments are unaffected.

---

## 2. Existing design (3 releases of the same chart and image)

### 2.1 Diagram

```
 app
  |
  v HTTP
+--------------------------+                      +---------------------------+
| pod: consumer  :9202     |  discover  HTTP      | pod: network  :9201       |   HTTP
| module "/" role bap      |--------------------->| module "/" role bpp       |-----------> discovery:8080
| validateSchema,addRoute, |                      | validateSign, addRoute    |
| sign                     |                      +---------------------------+
+--------------------------+                                  ^
  |                                                           | publish  HTTP
  | select/init/confirm/status  HTTP                          |
  v                                                           |
+---------------------------------------------+               |
| pod: provider  :9200                        |---------------+
| module "/"        role bpp  (answers)       |
|   validateSign,validateSchema,4 capabilities|---HTTP---> IMD, Agmarknet, Vistaar, POCRA
| module "/publish" role bap  (sends)         |
|   validateSchema,addRoute,sign              |
+---------------------------------------------+
```

### 2.2 Components

| | consumer | network | provider |
|---|---|---|---|
| Config file | `consumer-config.yaml` | `network-config.yaml` | `provider-config.yaml` |
| Routing file | `routing-consumer.yaml` | `routing-network.yaml` | `routing-provider.yaml` |
| Port | 9202 | 9201 | 9200 |
| Modules | 1 (`consumer-adapter`, path `/`) | 1 (`network-adapter`, path `/`) | 2 (`oanProvider` `/`, `oanProviderPublish` `/publish`) |
| role | bap | bpp | bpp (answer), bap (publish) |
| Steps | validateSchema, addRoute, sign | validateSign, addRoute | validateSign, validateSchema, 4 capability steps / validateSchema, addRoute, sign |
| Extended schema | on | off | on (both modules) |
| Identity | own keypair + `subscriberId` | own keypair + `subscriberId` | own keypair + `subscriberId` (shared by both modules) |
| Key placeholders | `__ADAPTER_*__` x6 | `__ADAPTER_*__` x6 | `__ADAPTER_*__` x6 |
| otelsetup `serviceName` | consumer-adapter | network-adapter | provider-adapter |
| Helm release | `role: consumer` | `role: network` | `role: provider` |

### 2.3 Routing table (existing)

| From | Endpoint | Target | Type |
|---|---|---|---|
| consumer | discover | `http://network-adapter.network-adapter.svc.cluster.local:9201` | cluster hop |
| consumer | select, init, confirm, status | `http://provider-adapter.provider-adapter.svc.cluster.local:9200` | cluster hop |
| network | discover, publish | `http://discovery.discovery.svc.cluster.local:8080` | external service |
| provider `/publish` | all (`excludeAction: true`) | `http://network-adapter.network-adapter.svc.cluster.local:9201/publish` | cluster hop |

### 2.4 Chart behavior (existing)

| Area | Behavior |
|---|---|
| Config select | `configmap.yaml` loads one `<role>-config.yaml` (or `.Values.config`) and one routing file |
| Secrets | one Secret, six keys; init container `sed`s six `__ADAPTER_*__` placeholders; `extraSubstitutions` adds more (e.g. `__VISTAAR_TOKEN_URL__`) |
| Guard | render fails if a private key is written literally; init fails on `<<PENDING` or leftover `__X__` |
| Route check | render fails if a routing `target.url` ends in `/` |
| Service | one port per release (default 9201) |

---

## 3. Proposed design (one pod, one YAML)

### 3.1 Diagram

```
 app
  |
  v HTTP
+------------------------------------------------------------------------------------+
| pod: unified :9200  one process, one ServeMux, one otelsetup                       |
|                                                                                    |
|  /consumer/*  [oanConsumer  bap]                                                   |
|      | inproc://network    (RoundTripper -> mux.ServeHTTP, memory only)              |
|      |------------------------> /network/*  [oanNetwork bpp] ---HTTP---> discovery  |
|      | inproc://provider                          ^                                |
|      v                                            | inproc://network/publish       |
|  /provider/*  [oanProvider bpp] ---HTTP---> IMD, Agmarknet, Vistaar, POCRA         |
|  /provider/publish [oanProviderPublish bap] ------+                                |
+------------------------------------------------------------------------------------+
```

### 3.2 Modules

| Module | `path` | role | steps | `routingConfig` | Placeholders | Derived from |
|---|---|---|---|---|---|---|
| `oanConsumer` | `/consumer/` | bap | validateSchema, addRoute, sign | `routing-unified-consumer.yaml` | `__CONSUMER_*__` | consumer-config.yaml |
| `oanNetwork` | `/network/` | bpp | validateSign, addRoute | `routing-unified-network.yaml` | `__NETWORK_*__` | network-config.yaml |
| `oanProvider` | `/provider/` | bpp | validateSign, validateSchema, 4 capability steps | none | `__PROVIDER_*__` | provider-config.yaml module 1 |
| `oanProviderPublish` | `/provider/publish` | bap | validateSchema, addRoute, sign | `routing-unified-provider.yaml` | `__PROVIDER_*__` | provider-config.yaml module 2 |

Module bodies (plugins, steps, roles, schema flags) are copied unchanged. Only `name`, `path`,
placeholders and `routingConfig` differ.

### 3.3 How `inproc://` works

```
module (consumer) ReverseProxy
   Director: req.URL = Route.URL = inproc://network/discover
        |
        v
 Transport = [otel wrapper] -> inprocTransport{ mux, next = http.Transport }
        |  scheme == "inproc" ?
        |-- no  --> next.RoundTrip(req)              (every existing http:// route)
        |-- yes --> r.URL.Path = "/" + host + path   // "/network/discover"
                    mux.ServeHTTP(recorder, r)       // target module's full pipeline
                    return recorder.Response()
```

The router already appends the action to a `url` target (`joinPath`) unless `excludeAction: true`,
so `url: inproc://network` + endpoint `discover` gives `inproc://network/discover` with no router change.

### 3.4 Flows

| Flow | Existing | Proposed |
|---|---|---|
| discover | app -> consumer pod -> network pod -> discovery | app -> `/consumer/discover` -> inproc `/network/discover` -> discovery |
| select, init, confirm, status | app -> consumer pod -> provider pod -> upstream | app -> `/consumer/select` -> inproc `/provider/select` -> upstream |
| publish | catalogue -> provider pod `/publish` -> network pod -> discovery | catalogue -> `/provider/publish` -> inproc `/network/publish` -> discovery |

### 3.5 Config diff

#### Top level (three files -> one)

| Key | consumer / network / provider | `unified-config.yaml` |
|---|---|---|
| `appName` | `consumer-adapter` / `network-adapter` / `provider-adapter` | `oan-adapter` |
| `http.port` | 9202 / 9201 / 9200 | 9200 (Q6) |
| `log`, `http.timeout`, `pluginManager` | identical x3 | one copy |
| `plugins.otelsetup` | three copies, `serviceName` differs | one copy, `serviceName: oan-adapter` |
| `modules` | 1 / 1 / 2 | 4 |

#### Module diffs (against the file each is derived from)

```diff
--- consumer-config.yaml  (module consumer-adapter)
+++ unified-config.yaml   (module oanConsumer)
-appName: "consumer-adapter"
+appName: "oan-adapter"
-  port: 9202
+  port: 9200
 modules:
-  - name: consumer-adapter
-    path: /
+  - name: oanConsumer
+    path: /consumer/
     handler:
       role: bap
-      subscriberId: "__ADAPTER_SUBSCRIBER_ID__"
+      subscriberId: "__CONSUMER_SUBSCRIBER_ID__"
       plugins:
         keyManager:
           config:
-            subscriberId / keyId / signingPrivateKey / signingPublicKey / encrPrivateKey / encrPublicKey: "__ADAPTER_*__"
+            subscriberId / keyId / signingPrivateKey / signingPublicKey / encrPrivateKey / encrPublicKey: "__CONSUMER_*__"
         router:
           config:
-            routingConfig: /app/config/routing-consumer.yaml
+            routingConfig: /app/config/routing-unified-consumer.yaml
```

```diff
--- network-config.yaml   (module network-adapter)
+++ unified-config.yaml   (module oanNetwork)
-  - name: network-adapter
-    path: /
+  - name: oanNetwork
+    path: /network/
     handler:
       role: bpp
-      subscriberId: "__ADAPTER_SUBSCRIBER_ID__"
+      subscriberId: "__NETWORK_SUBSCRIBER_ID__"
       plugins:
         keyManager:
-          "__ADAPTER_*__"
+          "__NETWORK_*__"
         router:
-            routingConfig: /app/config/routing-network.yaml
+            routingConfig: /app/config/routing-unified-network.yaml
```

```diff
--- provider-config.yaml  (modules oanProvider, oanProviderPublish)
+++ unified-config.yaml
   - name: oanProvider
-    path: /
+    path: /provider/
     handler:
-      subscriberId: "__ADAPTER_SUBSCRIBER_ID__"
+      subscriberId: "__PROVIDER_SUBSCRIBER_ID__"
-        keyManager: "__ADAPTER_*__"
+        keyManager: "__PROVIDER_*__"
   - name: oanProviderPublish
-    path: /publish
+    path: /provider/publish
     handler:
-      subscriberId: "__ADAPTER_SUBSCRIBER_ID__"
+      subscriberId: "__PROVIDER_SUBSCRIBER_ID__"
-        keyManager: "__ADAPTER_*__"
+        keyManager: "__PROVIDER_*__"
-            routingConfig: /app/config/routing-provider.yaml
+            routingConfig: /app/config/routing-unified-provider.yaml
```

Unchanged inside every module: `registry`, `signer`, `signValidator`, `reqpreprocessor`, `schemaValidator`
(including per-tier `extendedSchema_enabled`), `mapper`, `providerSteps` (all four capabilities and their auth
blocks), `steps` lists, and the comments that explain them.

#### Routing diffs

```diff
--- routing-consumer.yaml
+++ routing-unified-consumer.yaml
-      url: http://network-adapter.network-adapter.svc.cluster.local:9201
+      url: inproc://network
     endpoints: [discover]
-      url: http://provider-adapter.provider-adapter.svc.cluster.local:9200
+      url: inproc://provider
     endpoints: [select, init, confirm, status]
```

```diff
--- routing-provider.yaml
+++ routing-unified-provider.yaml
-      url: http://network-adapter.network-adapter.svc.cluster.local:9201/publish
+      url: inproc://network/publish
       excludeAction: true
```

`routing-unified-network.yaml` is identical to `routing-network.yaml` (discovery stays `http://discovery...:8080`).

#### Placeholder / secret diff

| Existing (per release, one Secret each) | Proposed (one Secret) |
|---|---|
| `__ADAPTER_SUBSCRIBER_ID__` <- `subscriberId` | `__CONSUMER_SUBSCRIBER_ID__` <- `consumerSubscriberId`, same for NETWORK, PROVIDER |
| `__ADAPTER_KEY_ID__` <- `keyId` | `__{CONSUMER,NETWORK,PROVIDER}_KEY_ID__` |
| `__ADAPTER_SIGNING_PRIVATE__` / `_PUBLIC__` | `__{...}_SIGNING_PRIVATE__` / `_PUBLIC__` |
| `__ADAPTER_ENCR_PRIVATE__` / `_PUBLIC__` | `__{...}_ENCR_PRIVATE__` / `_PUBLIC__` |
| `__VISTAAR_TOKEN_URL__` (extra) | unchanged |
| 6 keys per Secret | 18 keys + 1 extra, wired through `extraSubstitutions` |

---

## 4. Changes needed

### 4.1 Code (`network-adapter`)

| # | File | Change | Size |
|---|---|---|---|
| C1 | `core/module/handler/inproc_transport.go` (new) | `inprocTransport` (RoundTripper), buffered response recorder, depth-guard header | ~80 lines |
| C2 | `core/module/handler/stdHandler.go` `newHTTPClient` | Wrap `transport` with `inprocTransport` **inside** the otel wrapper so inproc hops keep client spans | ~5 lines |
| C3 | `core/module/handler` or `module` | Late-bound mux holder `SetInprocMux(http.Handler)` | ~10 lines |
| C4 | `cmd/adapter/main.go` `newServer` | After `module.Register`, call `SetInprocMux(mux)` | ~2 lines |
| C5 | `inproc_transport_test.go` (new) | delegate on `http`, path rewrite, status/headers/body, ctx cancel, depth > 5, unknown module 404 | |
| C6 | `cmd/adapter` / `core/module` test | two modules on one mux, consumer routes inproc to network | |

Untouched: `route()`, `model.Route`, router plugin, `addRoute`, response steps.

To verify while implementing: `inproc://` passes `url.Parse` and router validation (router only calls
`url.Parse`), and `ReverseProxy` accepts a non-http scheme when a custom `Transport` is set.

### 4.2 Config files (`helmcharts/charts/adapter-service/config/`)

| # | File | Change |
|---|---|---|
| F1 | `unified-config.yaml` (new) | per section 3.5 |
| F2 | `routing-unified-consumer.yaml` (new) | per diff above |
| F3 | `routing-unified-network.yaml` (new) | copy of `routing-network.yaml` |
| F4 | `routing-unified-provider.yaml` (new) | per diff above |
| F5 | existing `*-config.yaml`, `routing-*.yaml` | unchanged (split deployment) |

### 4.3 Helm chart (`charts/adapter-service`)

| # | Area | Today | Needed |
|---|---|---|---|
| H1 | `configmap.yaml` | one `<role>-config.yaml`, one routing file | `role: unified` loads `unified-config.yaml` + three routing files; private-key guard covers all 18 placeholders |
| H2 | `_helpers.tpl` `routingFile` | single file name | list of routing files for unified |
| H3 | `deployment.yaml` init container | fixed six `__ADAPTER_*__` substitutions, hard-fails if a key is missing | unified skips the six defaults, uses `extraSubstitutions` (18); still fails on missing / `<<PENDING` |
| H4 | `configmap.yaml` route check | fails if `target.url` ends in `/` | accept `inproc://`; keep slash check |
| H5 | `values.yaml`, `ci/` | `service.port` 9201 | unified port; `role: unified` example values |
| H6 | `ingress`, NetworkPolicy | one path set | expose only `/consumer` and `/provider`; `/network` internal |
| H7 | Secret (infra-automation / OpenBao) | one Secret, 6 keys | one Secret, 18 keys via ExternalSecret |

---

## 5. Sequence: discover (proposed)

```mermaid
sequenceDiagram
    participant App
    participant C as /consumer (bap)
    participant N as /network (bpp)
    participant D as discovery:8080
    App->>C: POST /consumer/discover
    C->>C: validateSchema, addRoute (inproc://network/discover), sign
    C->>N: inproc (memory)
    N->>N: validateSign (registry lookup), addRoute
    N->>D: HTTP (external)
    D-->>N: catalog
    N-->>C: response
    C-->>App: response
```

## 6. Hop inventory

| Hop | Existing | Proposed | Why |
|---|---|---|---|
| app -> consumer | HTTP | HTTP | external caller |
| consumer -> network (discover) | HTTP, k8s Service | **inproc** | same pod |
| consumer -> provider (select, init, confirm, status) | HTTP, k8s Service | **inproc** | same pod |
| provider publish -> network | HTTP, k8s Service | **inproc** | same pod |
| network -> discovery | HTTP | HTTP | separate service |
| provider -> upstream APIs | HTTP | HTTP | external |
| each tier -> registry (key lookup for validateSign/sign) | HTTP, `cacheTTL: 0` | HTTP (Q3) | external; not removed here |

## 7. Request-path cost, per internal hop

| Cost | Existing | Proposed |
|---|---|---|
| DNS + TCP + kube-proxy + second pod | yes | **removed** |
| HTTP serialize / parse | yes | kept (in memory) |
| Body copy | yes | one buffer copy |
| sign + validateSign | yes | kept (Q2) |
| registry lookup for validateSign | yes | kept (Q3) |

---

## 8. Open questions and choices

| # | Question | Options | Recommendation | Status |
|---|---|---|---|---|
| Q1 | Mechanism for in-process hop | A) `inproc://` RoundTripper; B) new `targetType: module`; C) `localhost` HTTP | **A** | decided: A |
| Q2 | Keep sign/validateSign on inproc hops? | Keep / Drop for inproc | **Keep** now; revisit with benchmark | decided: keep for now |
| Q3 | Registry lookups on internal hops (`cacheTTL: 0`, each validateSign calls registry over network) | a) leave; b) enable cache plugin; c) skip lookup when signer is a sibling module | a now, b as follow-up (biggest remaining latency) | open |
| Q4 | Does consumer need the network tier for discover, or call discovery directly? | L1 keep network module; L2 consumer routes straight to discovery | L1 now; L2 only if network tier adds no policy | open |
| Q5 | Secrets layout for 18 keys | a) one Secret via `extraSubstitutions`; b) three Secrets, three mounts; c) one Secret, `/keys/<tier>/` | a (smallest chart change) | open |
| Q6 | Listener port | 9200 / 9201 / 9202 / new | 9200 | open |
| Q7 | Exposure of `/consumer` (no inbound validateSign, trusted by network isolation) | ingress allowlist / NetworkPolicy / add inbound auth | allowlist + NetworkPolicy; `/network` never in ingress | open |
| Q8 | Tiers scale together as one replica set | accept / keep split for heavy provider | accept; split stays available | open |
| Q9 | Chart: new release type vs extend `role` | `role: unified` / new chart | `role: unified` | open |
| Q10 | Depth guard value | 3 / 5 / 8 | 5 | open |
| Q11 | Image tag | same as split / separate | same | open |

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| `/consumer` reachable by anything that reaches the pod | unsigned inbound accepted | ingress allowlist + NetworkPolicy (H6) |
| Routing loop stays in process | unbounded recursion | `X-Inproc-Depth` guard, reject above limit |
| One crash restarts all three tiers | larger blast radius | per-module `/health`, PDB, 2+ replicas |
| Key mix-up between tiers (18 placeholders) | signature mismatch, fails at peer | init container leftover-placeholder check (existing) + per-tier subscriberId check |
| Transport wrapper order | lost trace spans on inproc hops | wrap inproc inside otel wrapper; add test |
| Response buffered in memory | memory for very large payloads | Beckn payloads are small; `proxy()` already buffers |

## 10. Test plan

| Level | What |
|---|---|
| Unit | `inprocTransport` cases (C5) |
| Integration | two or three modules on one mux; discover and select end to end with signing on |
| Config | load `unified-config.yaml` with test keys; startup fails on duplicate path / missing placeholder |
| Chart | `helm template` with `role: unified`; lint with `ci/lint-values.yaml`; guard tests |
| Cluster | deploy to dev; compare p50/p95 discover and select latency vs split (`benchmarks/` exists) |
| Regression | existing split config still passes current tests |

## 11. Work breakdown

| Step | Task | Repo | Depends on |
|---|---|---|---|
| 1 | Verify two assumptions with a throwaway test | network-adapter | |
| 2 | C1-C4 inproc transport + wiring | network-adapter | 1 |
| 3 | C5-C6 tests | network-adapter | 2 |
| 4 | F1-F4 unified config and routing files | helmcharts | 2 |
| 5 | H1-H5 chart support, `ci/` values | helmcharts | 4 |
| 6 | H6-H7 exposure and secrets | helmcharts, infra-automation | Q5, Q7 |
| 7 | Dev deploy and latency comparison | | 5, 6 |
| 8 | Follow-ups: Q3 registry cache, Q2 drop-sign benchmark | | 7 |
