# Architecture

## Overview

k8sCenter is deployed inside the managed Kubernetes cluster via Helm. The backend (Go) handles all API requests and Kubernetes interactions. The frontend (Deno/Fresh) provides the UI with islands architecture for interactive components.

```
Kubernetes Cluster
+-----------------------------------------------------------+
|  +----------+     +-----------+     +------------+        |
|  | Frontend  |---->|  Backend  |---->| PostgreSQL |        |
|  | Deno/Fresh|     |  Go 1.26  |     | (pgx/v5)   |        |
|  | :8000     |     |  :8080    |     +------------+        |
|  +----------+     +-----+-----+                           |
|                         |                                  |
|       +---------+-------+-------+---------+                |
|       |         |       |       |         |                |
|   +---+---+ +---+---+ +-+-+ +--+--+ +----+---+           |
|   | K8s   | | Prom+ | |Loki| |CNI | |Policy  |           |
|   | API   | |Grafana| |    | |    | |Engines |           |
|   +-------+ +-------+ +---+ +----+ +--------+           |
+-----------------------------------------------------------+
```

## Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| Backend API | Go 1.26, chi router, client-go v0.35.2 | User impersonation for all k8s calls |
| Frontend | Deno 2.x, Fresh 2.x (Preact), Tailwind v4 | Islands architecture, SSR |
| Database | PostgreSQL (pgx/v5, golang-migrate) | Users, sessions, audit, clusters, settings |
| Monitoring | Prometheus + Grafana | kube-prometheus-stack subchart, 7 dashboards |
| Logs | Loki | LogQL proxy with namespace enforcement |
| Auth | JWT (HMAC-SHA256) | OIDC, LDAP, local (Argon2id) |
| Policy | Kyverno, OPA/Gatekeeper | Auto-detected via CRD presence |
| GitOps | Argo CD, Flux CD | Auto-detected via CRD presence |
| Scanning | Trivy Operator, Kubescape | Vulnerability + config audit reports |
| Deployment | Helm 3.x | Distroless containers, restricted PSS |

## Project Structure

```
k8scenter/
├── backend/                     # Go 1.26 backend
│   ├── cmd/kubecenter/          # Entrypoint (main.go)
│   └── internal/
│       ├── server/              # HTTP server, routes, middleware
│       │   └── middleware/      # Auth, CSRF, rate limit, CORS, cluster context
│       ├── auth/                # JWT, local/OIDC/LDAP providers, RBAC, sessions
│       ├── k8s/                 # ClientFactory, ClusterRouter, InformerManager
│       │   └── resources/       # 37 resource handler files
│       ├── store/               # PostgreSQL persistence (users, settings, clusters, audit, encrypt)
│       ├── diagnostics/         # Diagnostic rules engine, blast radius BFS, resolver
│       ├── loki/                # Loki discovery, LogQL proxy, namespace enforcement
│       ├── policy/              # Kyverno + Gatekeeper discovery, adapters, compliance
│       ├── monitoring/          # Prometheus/Grafana discovery, proxy, dashboards
│       ├── topology/            # Resource dependency graph, health propagation, RBAC
│       ├── networking/          # CNI detection, Cilium config, Hubble gRPC client
│       ├── gitops/              # Argo CD + Flux CD discovery, adapters, actions
│       ├── scanning/            # Trivy Operator + Kubescape integration
│       ├── alerting/            # Alertmanager webhook, SMTP notifier, rules
│       ├── storage/             # CSI/StorageClass handler, snapshots
│       ├── wizard/              # 17 wizard input types (generic WizardInput -> YAML)
│       ├── yaml/                # YAML validate, apply (SSA), diff, export
│       ├── audit/               # PostgreSQL audit logger
│       └── websocket/           # Hub + Client (fan-out, RBAC revalidation)
├── frontend/                    # Deno 2.x + Fresh 2.x
│   ├── routes/                  # File-system routing (50+ pages)
│   ├── islands/                 # 57+ interactive islands
│   ├── components/              # UI components, wizard steps, detail views
│   └── lib/                     # API client, auth, WebSocket, hooks, constants
├── helm/kubecenter/             # Helm chart
│   ├── templates/               # Deployments, services, NetworkPolicy, monitoring
│   └── dashboards/              # 7 Grafana dashboard JSONs
├── e2e/                         # Playwright E2E tests (95 tests)
├── plans/                       # Implementation plans
└── .github/workflows/           # CI (lint/test/build/Trivy), E2E (Playwright + kind)
```

## Design Principles

### Backend

- **User impersonation** — all k8s API calls impersonate the authenticated user. The service account never acts on its own behalf for user operations.
- **Informers for read, direct API for write** — informer caches power list/watch for the local cluster. Remote clusters always use direct API calls.
- **Server-side apply** — all YAML operations use `PATCH` with `application/apply-patch+yaml`.
- **WebSocket hub** — central goroutine fans out informer events to subscribed clients with per-message RBAC filtering.
- **Auto-discovery** — monitoring (Prometheus/Grafana), logs (Loki), policy (Kyverno/Gatekeeper), GitOps (Argo/Flux), scanning (Trivy/Kubescape), and CNI (Cilium/Calico/Flannel) are all detected automatically via CRD presence or service discovery.

### Frontend

- **Islands architecture** — only interactive components are islands. Everything else is server-rendered HTML.
- **Centralized API client** — `lib/api.ts` handles auth token injection, error parsing, and X-Cluster-ID header.
- **Wizard pattern** — WizardStepper shell -> step components -> YAML preview -> server-side apply.
- **CSS custom properties** — all colors use theme tokens (`var(--accent)`, `var(--surface)`). 7 dark themes available.

### Multi-Cluster

- **ClusterRouter** routes requests based on X-Cluster-ID context (header or middleware).
- **Encrypted credentials** — AES-256-GCM in PostgreSQL. SSRF validation on registration + DNS re-resolution at connect time.
- **Background probing** — ClusterProber checks remote clusters every 60s (10s timeout).
- **Known limitation:** AccessChecker queries local cluster RBAC only. Kubernetes API enforces real permissions on the remote cluster.

## Configuration

Configuration uses [koanf](https://github.com/knadh/koanf) with `KUBECENTER_` prefix:

```bash
KUBECENTER_SERVER_PORT        # Config.Server.Port (default: 8080)
KUBECENTER_AUTH_JWTSECRET     # Config.Auth.JWTSecret (32+ bytes)
KUBECENTER_AUTH_SETUPTOKEN    # Config.Auth.SetupToken (for initial admin setup)
KUBECENTER_DEV                # Config.Dev (uses kubeconfig instead of in-cluster)
KUBECENTER_DATABASE_URL       # Config.Database.URL (PostgreSQL connection string)
```

**Gotcha:** Env var names map to nested struct paths. It's `KUBECENTER_AUTH_JWTSECRET`, not `KUBECENTER_JWT_SECRET`.
