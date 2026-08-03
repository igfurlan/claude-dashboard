# claude-dashboard

An Ansible playbook that gives you a Grafana dashboard of **Claude Code token consumption,
cost and activity**, on a Kubernetes cluster that already runs Prometheus and Grafana.

Claude Code can emit OpenTelemetry metrics, but it speaks OTLP and Prometheus only scrapes.
This playbook fills that gap end to end: it deploys a collector, wires it into your existing
Prometheus, provisions the community Grafana dashboard, and points your Claude Code install
at the collector.

```
┌──────────────┐   OTLP    ┌───────────────┐  /metrics  ┌────────────┐         ┌─────────┐
│ Claude Code  │ ────────► │ OTel Collector│ ◄───────── │ Prometheus │ ──────► │ Grafana │
│ (your shell) │  gRPC or  │  (in-cluster) │   scrape   │            │  query  │         │
└──────────────┘   HTTP    └───────────────┘            └────────────┘         └─────────┘
```

Dashboard: [Claude Code Metrics (Prometheus)][gnet] — token usage by type and model, cost
over time, cache hit ratio, sessions, active time, lines of code, commits/PRs, and tool
accept/reject rates.

[gnet]: https://grafana.com/grafana/dashboards/25255-claude-code-metrics-prometheus/

---

## What it does not touch

Your existing Prometheus, Grafana and Alloy installs are left completely alone. No Helm
values are edited and Prometheus' remote-write receiver is not enabled — both would be
reverted by your next `helm upgrade`. Instead a standalone collector Deployment is added
and registered with a `ServiceMonitor`, and the dashboard is handed to Grafana as a
labelled `ConfigMap` that the standard sidecar picks up.

## Requirements

On the **target host** (the machine named in your inventory):

- `kubectl`, with a kubeconfig that can create resources in the target namespace
- Claude Code, if you want the playbook to configure the client for you

In the **cluster**:

- Prometheus Operator / kube-prometheus-stack (for the `ServiceMonitor` CRD)
- Grafana with the dashboard sidecar enabled (`grafana.sidecar.dashboards.enabled=true`)

On the **control machine**:

- `ansible-core` (>= 2.15). No Galaxy collections and no Python `kubernetes` library are
  needed — everything goes through `kubectl apply --server-side`.

```bash
pip install --user ansible-core
```

## Quick start

```bash
git clone https://github.com/igfurlan/claude-dashboard.git
cd claude-dashboard

cp inventory/hosts.yml.example inventory/hosts.yml
$EDITOR inventory/hosts.yml     # ← choose the host, set its reachable address

ansible-playbook site.yml
```

Then run a prompt in Claude Code and wait one export interval (60s by default). The
dashboard appears in Grafana as *Claude Code Metrics*.

Sessions that were already open when the playbook ran have been observed picking the
settings up without a restart, but that is not contractual. If a session is not exporting
after a couple of intervals, quit it and start a new one.

### Choosing the host

`inventory/hosts.yml` is the one place that decides where this is installed. The common
case is the machine you're sitting at:

```yaml
claude_dashboard:
  hosts:
    localhost:
      ansible_connection: local
      ansible_host: 10.0.0.5      # address Claude Code will send OTLP to
```

`ansible_host` must be an address the cluster node actually listens on. `127.0.0.1` only
works if the cluster is genuinely loopback-only.

For a remote workstation that holds the kubeconfig, drop `ansible_connection: local` and
give it an `ansible_user`. This file is gitignored, so your real addresses stay local.

## Configuration

Everything tunable lives in [`group_vars/all.yml`](group_vars/all.yml). The settings you're
most likely to touch:

| Variable | Default | Purpose |
|---|---|---|
| `claude_otel_namespace` | `monitoring` | Namespace for the collector |
| `claude_otel_ingest_service_type` | `NodePort` | `NodePort`, `LoadBalancer` or `ClusterIP` |
| `claude_otel_nodeport_grpc` / `_http` | `30317` / `30318` | NodePorts for OTLP |
| `claude_otel_endpoint` | auto | Override the endpoint given to clients |
| `claude_servicemonitor_labels` | `{}` | Extra labels if your `serviceMonitorSelector` is not `{}` |
| `claude_dashboard_folder` | `null` | Grafana folder to file the dashboard under |
| `claude_client_protocol` | `grpc` | `grpc`, `http/protobuf` or `http/json` |
| `claude_client_export_interval` | `60000` | Metric export interval in ms |
| `claude_client_configure` | `true` | Set false to manage `settings.json` yourself |

### Running parts of it

```bash
ansible-playbook site.yml --tags preflight   # just the environment checks
ansible-playbook site.yml --tags collector   # redeploy the collector
ansible-playbook site.yml --tags dashboard   # re-provision the dashboard
ansible-playbook site.yml --tags client      # rewrite settings.json only
```

The playbook is idempotent — a second run reports `changed=0`.

## Security

**The OTLP ingest port is unauthenticated by default.** Anything that can reach the node on
port 30317/30318 can push metrics into your Prometheus. That is a reasonable trade-off on a
trusted home or lab LAN, and a bad one anywhere else.

If the endpoint is reachable from somewhere less trusted, turn on bearer-token auth:

```bash
ansible-playbook site.yml \
  -e claude_otel_auth_enabled=true \
  -e claude_otel_auth_token="$(openssl rand -hex 32)"
```

This creates a `Secret`, enables the collector's `bearertokenauth` extension, and writes the
matching `Authorization` header into `settings.json`. Store the token in `ansible-vault`
rather than shell history if you plan to re-run the playbook.

You can also restrict the port at the network layer, which requires a CNI that enforces
`NetworkPolicy` (Cilium, Calico, …):

```yaml
claude_otel_networkpolicy_enabled: true
claude_otel_allowed_cidrs: [10.0.0.0/8]
```

### A note on what gets collected

Claude Code attaches `user.email`, `user.account_uuid` and `organization.id` to every
metric, and the collector promotes them to Prometheus labels — that is what makes the
dashboard's per-user breakdown work. Anyone with read access to your Prometheus or Grafana
can therefore see which account ran what. To reduce this, set
`claude_client_include_account_uuid: "false"`, or drop labels with a `metricrelabelings`
block on the ServiceMonitor.

No prompt or response *content* is collected. This playbook only enables metrics; the
content-logging options (`OTEL_LOG_USER_PROMPTS` and friends) are left off.

## How it works

| Path | Role |
|---|---|
| `roles/preflight` | Verifies cluster access, CRDs and the Grafana sidecar; resolves the OTLP endpoint |
| `roles/otel_collector` | ConfigMap, Deployment, two Services, ServiceMonitor, optional NetworkPolicy |
| `roles/grafana_dashboard` | Fetches dashboard 25255, strips import metadata, provisions it |
| `roles/claude_client` | Merges the telemetry `env` block into `settings.json` |

Two details are load-bearing and easy to get wrong if you rebuild this yourself:

- **`resource_to_telemetry_conversion` is enabled** on the Prometheus exporter. Claude Code
  sends `user.email`, `organization.id` and `session.id` as OTel *resource* attributes.
  Without this they collapse into a single `target_info` series and the dashboard's user and
  organization dropdowns come up empty.
- **Metric temporality is pinned to `cumulative`** on the client. The Prometheus exporter
  cannot represent delta counters; leaving this unset is the usual reason a dashboard draws
  flat or nonsensical lines.

The OTel-to-Prometheus naming (unit suffix plus `_total`) is what produces
`claude_code.token.usage` → `claude_code_token_usage_tokens_total`, which is exactly what
the dashboard queries. Two Services are used so that exposing OTLP externally does not also
expose the collector's own `:8889` metrics port.

## Troubleshooting

See [docs/troubleshooting.md](docs/troubleshooting.md).

## License

MIT — see [LICENSE](LICENSE). The Grafana dashboard is fetched at runtime from grafana.com
and is the property of its respective author.
