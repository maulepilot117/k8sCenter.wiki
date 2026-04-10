# API Reference

All endpoints are prefixed with `/api/v1`. Responses use a standard envelope:

```json
{
  "data": { ... },
  "metadata": { "total": 42, "continue": "token" },
  "error": null
}
```

Error responses:

```json
{ "error": { "code": 403, "message": "...", "detail": "..." } }
```

CSRF: All state-changing endpoints require the `X-Requested-With: XMLHttpRequest` header.

---

## Authentication

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/setup/init` | No | Create first admin account (one-time, requires setup token) |
| POST | `/auth/login` | No | Login, returns JWT access token |
| POST | `/auth/refresh` | No | Refresh access token (httpOnly cookie) |
| POST | `/auth/logout` | No | Invalidate refresh token |
| GET | `/auth/providers` | No | List configured auth providers |
| GET | `/auth/me` | Yes | Current user info + RBAC summary |
| GET | `/auth/oidc/:id/login` | No | Initiate OIDC login (redirects to provider) |
| GET | `/auth/oidc/:id/callback` | No | OIDC callback (exchanges code, issues JWT) |

**Token lifecycle:** 15-minute access token (in-memory) + 7-day refresh token (httpOnly cookie, rotated on use).

---

## Health & Info

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/healthz` | No | Liveness probe |
| GET | `/readyz` | No | Readiness probe |
| GET | `/cluster/info` | Yes | Cluster version, node count, k8sCenter version |
| GET | `/cluster/dashboard-summary` | Yes | Aggregated counts + utilization (RBAC-filtered) |

---

## Resources (37 types)

CRUD for all Kubernetes resource types including CiliumNetworkPolicies via dynamic client.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/resources/:kind` | Yes | List across all namespaces |
| GET | `/resources/:kind/:namespace` | Yes | List in namespace |
| GET | `/resources/:kind/:namespace/:name` | Yes | Get specific resource |
| POST | `/resources/:kind/:namespace` | Yes | Create resource |
| PUT | `/resources/:kind/:namespace/:name` | Yes | Update resource |
| DELETE | `/resources/:kind/:namespace/:name` | Yes | Delete resource |
| GET | `/resources/counts` | Yes | Batch resource counts (RBAC-filtered) |

### Resource Actions

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/resources/:kind/:ns/:name/scale` | Yes | Scale deployment/statefulset |
| POST | `/resources/:kind/:ns/:name/restart` | Yes | Rolling restart |
| POST | `/resources/:kind/:ns/:name/rollback` | Yes | Rollback to previous revision |
| POST | `/resources/:kind/:ns/:name/suspend` | Yes | Suspend CronJob/Flux resource |
| POST | `/resources/:kind/:ns/:name/trigger` | Yes | Trigger CronJob |
| POST | `/resources/nodes/:name/cordon` | Yes | Cordon node |
| POST | `/resources/nodes/:name/drain` | Yes | Drain node (async, returns task ID) |
| GET | `/tasks/:taskID` | Yes | Poll long-running task status |

---

## Monitoring

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/monitoring/status` | Yes | Prometheus + Grafana discovery status |
| POST | `/monitoring/rediscover` | Yes | Trigger immediate re-discovery |
| GET | `/monitoring/query` | Yes | Proxy PromQL instant query |
| GET | `/monitoring/query_range` | Yes | Proxy PromQL range query |
| GET | `/monitoring/dashboards` | Yes | List provisioned Grafana dashboards |
| GET | `/monitoring/templates` | Yes | List available PromQL templates |
| GET | `/monitoring/templates/query` | Yes | Render and execute a named template |
| GET | `/monitoring/resource-dashboard` | Yes | Dashboard mapping for a resource kind |
| ALL | `/monitoring/grafana/proxy/*` | Yes | Reverse proxy to Grafana (path-allowlisted) |

---

## Logs (Loki)

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/logs/status` | Yes | Loki availability and version |
| GET | `/logs/query` | Yes | LogQL query (RBAC namespace-scoped) |
| GET | `/logs/labels` | Yes | List log labels |
| GET | `/logs/labels/:name/values` | Yes | Label values |
| GET | `/logs/volume` | Yes | Log volume histogram data |

---

## Topology & Diagnostics

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/topology/:namespace` | Yes | Resource dependency graph (RBAC-gated, 2000-node cap) |
| GET | `/diagnostics/:ns/:kind/:name` | Yes | Automated health checks for a resource |
| GET | `/diagnostics/:ns/summary` | Yes | Namespace-wide diagnostic summary |

---

## Policy & Governance

Auto-detects Kyverno and/or OPA/Gatekeeper via CRD presence.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/policy/status` | Yes | Detected policy engines |
| GET | `/policy/policies` | Yes | Unified policy list (RBAC-filtered) |
| GET | `/policy/violations` | Yes | Violation browser (RBAC-filtered) |
| GET | `/policy/compliance` | Yes | Weighted compliance score + per-namespace breakdown |

---

## GitOps

Auto-detects Argo CD and/or Flux CD via CRD presence.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/gitops/status` | Yes | Detected GitOps tools |
| GET | `/gitops/applications` | Yes | Unified application list (RBAC-filtered) |
| GET | `/gitops/applications/:id` | Yes | Application detail (composite ID: `tool:namespace:name`) |

---

## Security Scanning

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/scanning/status` | Yes | Trivy Operator + Kubescape availability |
| GET | `/scanning/vulnerabilities` | Yes | Vulnerability reports |
| GET | `/scanning/audits` | Yes | Config audit results |
| GET | `/scanning/compliance` | Yes | Compliance framework results |

---

## Storage (CSI)

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/storage/drivers` | Yes | List CSI drivers with capabilities |
| GET | `/storage/classes` | Yes | List StorageClasses |
| GET | `/storage/snapshots` | Yes | List VolumeSnapshots (requires CRDs) |
| GET | `/storage/snapshots/:namespace` | Yes | List VolumeSnapshots in namespace |
| GET | `/storage/presets` | Yes | Driver-specific parameter presets |

---

## Networking (CNI)

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/networking/cni` | Yes | Detected CNI plugin info and health |
| GET | `/networking/cni/config` | Yes | CNI configuration (Cilium editable) |
| PUT | `/networking/cni/config` | Yes | Update CNI config (Cilium, allowlisted keys) |
| GET | `/networking/hubble/flows` | Yes | Hubble network flows (namespace + verdict filters) |

---

## YAML Operations

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/yaml/validate` | Yes | Validate YAML via dry-run apply |
| POST | `/yaml/apply` | Yes | Server-side apply (multi-doc) |
| POST | `/yaml/diff` | Yes | Dry-run diff against current state |
| GET | `/yaml/export/:kind/:ns/:name` | Yes | Export resource as clean YAML |

---

## Wizards

17 wizard types with YAML preview before apply.

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/wizards/:type/preview` | Yes | Generate YAML from wizard input |

---

## Alerting

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/alerts/webhook` | Bearer | Alertmanager webhook receiver |
| GET | `/alerts` | Yes | List active (firing) alerts |
| GET | `/alerts/history` | Yes | Paginated alert history |
| GET | `/alerts/rules` | Yes | List PrometheusRule CRDs |
| GET | `/alerts/rules/:ns/:name` | Yes | Get single PrometheusRule |
| POST | `/alerts/rules` | Yes | Create PrometheusRule |
| PUT | `/alerts/rules/:ns/:name` | Yes | Update PrometheusRule (SSA) |
| DELETE | `/alerts/rules/:ns/:name` | Yes | Delete PrometheusRule |
| GET | `/alerts/settings` | Yes | Get alerting config (password masked) |
| PUT | `/alerts/settings` | Yes | Update alerting config |
| POST | `/alerts/test` | Yes | Send test email |

---

## Audit

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/audit/logs` | Admin | Paginated audit log query (filters: user, action, kind, namespace, since, until) |

---

## Multi-Cluster

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/clusters` | Admin | List registered clusters |
| POST | `/clusters` | Admin | Register a remote cluster |
| DELETE | `/clusters/:id` | Admin | Remove a registered cluster |
| POST | `/clusters/:id/test` | Admin | Test cluster connectivity |

---

## WebSocket

| Endpoint | Auth | Description |
|---|---|---|
| `WS /ws/resources` | JWT (first message) | Real-time resource events (incl. alerts, GitOps, policy CRDs) |
| `WS /ws/logs/:ns/:pod/:container` | JWT | Live log streaming |
| `WS /ws/logs-search` | JWT | Loki tail streaming |
| `WS /ws/exec/:ns/:pod/:container` | JWT | Pod exec terminal |
| `WS /ws/alerts` | JWT | Real-time alert updates |
| `WS /ws/flows` | JWT | Hubble network flow streaming |
