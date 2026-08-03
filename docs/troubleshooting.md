# Troubleshooting

Work down the pipeline — client, collector, Prometheus, Grafana — and stop at the first
stage that has no data. Most problems are in the first two.

```
Claude Code  ──►  Collector  ──►  Prometheus  ──►  Grafana
    (1)             (2)              (3)            (4)
```

Set these once so the commands below are copy-pasteable:

```bash
NS=monitoring
NAME=claude-code-otel
```

---

## 1. Is Claude Code exporting at all?

**By far the most common cause of "no data": the session predates the config.** A session
that was already open when the playbook ran may or may not pick the new `env` block up —
both behaviours have been observed. If a session is not exporting after two export
intervals, quit it and start a new one rather than debugging further.

Note also that a counter only exists once the event that feeds it happens *while telemetry
is live*. `commit_count`, `pull_request_count`, `lines_of_code_count` and
`code_edit_tool_decision` count Claude Code's own actions — a `Write`/`Edit` tool call, a
commit Claude makes. Git commands you type in your own shell are invisible to it, and those
panels stay at zero until Claude itself edits or commits.

Then confirm the settings actually landed:

```bash
jq '.env' ~/.claude/settings.json
```

You want `CLAUDE_CODE_ENABLE_TELEMETRY: "1"` and an `OTEL_EXPORTER_OTLP_ENDPOINT` pointing
at your node. If `env` is missing entirely, re-run `ansible-playbook site.yml --tags client`.

Check the endpoint is reachable *from where Claude Code runs*:

```bash
curl -v telnet://<node-ip>:30317        # gRPC
```

For a quick end-to-end proof without waiting for a real session, push a synthetic metric:

```bash
curl -X POST http://<node-ip>:30318/v1/metrics -H 'Content-Type: application/json' -d '{
  "resourceMetrics":[{"resource":{"attributes":[
    {"key":"user.email","value":{"stringValue":"test@example.com"}},
    {"key":"organization.id","value":{"stringValue":"test-org"}}]},
  "scopeMetrics":[{"metrics":[{"name":"claude_code.token.usage","unit":"tokens",
    "sum":{"aggregationTemporality":2,"isMonotonic":true,"dataPoints":[
      {"asDouble":1234,"timeUnixNano":"'$(date +%s)'000000000",
       "attributes":[{"key":"type","value":{"stringValue":"input"}}]}]}}]}]}]}'
```

A `200` with an empty body means the collector accepted it.

To watch the client side directly, run Claude Code with a shorter interval and a console
exporter:

```bash
OTEL_METRIC_EXPORT_INTERVAL=10000 OTEL_METRICS_EXPORTER=console claude
```

## 2. Is the collector receiving and exporting?

```bash
kubectl -n $NS get pods -l app.kubernetes.io/name=$NAME
kubectl -n $NS logs deploy/$NAME --tail=50
```

A healthy collector logs `Everything is ready. Begin running and processing data.` and
nothing after it. Errors mentioning `permission denied` on `/conf` or a failure to bind a
port point at the config, not the client.

See what it is currently exposing:

```bash
kubectl -n $NS run c-$RANDOM --rm -i --restart=Never --quiet \
  --image=curlimages/curl:8.11.1 -- \
  curl -s http://$NAME.$NS.svc:8889/metrics | grep claude_code
```

You should see series named:

```
claude_code_token_usage_tokens_total
claude_code_cost_usage_USD_total
claude_code_session_count_total
claude_code_active_time_seconds_total
```

### Metrics are there, but have no `user_email` / `organization_id` labels

`resource_to_telemetry_conversion` is not taking effect. Those attributes arrive as OTel
*resource* attributes; without the conversion they end up on a lone `target_info` series and
the dashboard's user/organization variables have nothing to populate from.

```bash
kubectl -n $NS get cm $NAME -o jsonpath='{.data.config\.yaml}' | grep -A2 resource_to
```

### Empty output, but the client reports success

Almost always delta-vs-cumulative temporality. The Prometheus exporter silently drops delta
counters. Confirm the client is pinned:

```bash
jq -r '.env.OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE' ~/.claude/settings.json
# must print: cumulative
```

### Series vanish after a while, and panels that had data go blank

`claude_otel_metric_expiration` (default `24h`) evicts idle series from the collector's
memory. Prometheus keeps the history, but once the series stops being scraped it is marked
stale, so `increase()` over the dashboard's range returns nothing and the panel empties.

This bites the low-frequency counters hardest — `commit_count`, `pull_request_count`,
`lines_of_code_count`, `code_edit_tool_decision` only advance when Claude Code edits a file
or commits. With the old `60m` default they disappeared an hour after the last edit while
token usage, which updates every turn, stayed put. Raise the value if your dashboard time
range is longer than a day:

```bash
# confirm what the collector is still holding
kubectl -n $NS run m-$RANDOM --rm -i --restart=Never --image=curlimages/curl:8.11.1 --quiet -- \
  curl -s http://claude-code-otel.$NS.svc:8889/metrics | grep -oE '^claude_code_[a-z_]+' | sort -u
```

## 3. Is Prometheus scraping the collector?

Check the target is up:

```bash
kubectl -n $NS port-forward svc/kube-prometheus-stack-prometheus 9090:9090
# then open http://localhost:9090/targets and search for claude-code-otel
```

**If the target is missing entirely**, Prometheus is not selecting the ServiceMonitor:

```bash
kubectl -n $NS get prometheus -o jsonpath='{.items[*].spec.serviceMonitorSelector}'
kubectl -n $NS get prometheus -o jsonpath='{.items[*].spec.serviceMonitorNamespaceSelector}'
```

- Selector is `{}` → matches everything, nothing to do.
- Selector has `matchLabels` (a Helm release often sets `release: kube-prometheus-stack`) →
  mirror them into `claude_servicemonitor_labels` in `group_vars/all.yml` and re-run.
- Namespace selector is **absent** (not `{}`) → the ServiceMonitor must live in the same
  namespace as the Prometheus resource. Set `claude_otel_namespace` accordingly.

The Prometheus Operator logs rejections:

```bash
kubectl -n $NS logs deploy/kube-prometheus-stack-operator | grep -i servicemonitor
```

Then confirm the data arrived:

```bash
kubectl -n $NS run q-$RANDOM --rm -i --restart=Never --quiet \
  --image=curlimages/curl:8.11.1 -- \
  curl -s --data-urlencode 'query=claude_code_token_usage_tokens_total' \
  http://prometheus-operated.$NS.svc:9090/api/v1/query
```

## 4. Is the dashboard in Grafana?

```bash
kubectl -n $NS get cm $NAME-dashboard -o jsonpath='{.metadata.labels}'
```

It must carry the label the sidecar watches (`grafana_dashboard: "1"` by default). Confirm
what your sidecar actually looks for:

```bash
kubectl -n $NS get deploy -l app.kubernetes.io/name=grafana -o json \
  | jq '.items[].spec.template.spec.containers[]
        | select(.name|test("sc-dashboard")) | .env[] | select(.name|test("LABEL|NAMESPACE"))'
```

If `NAMESPACE` is not `ALL`, the ConfigMap has to be in the namespace it watches — set
`claude_dashboard_namespace`.

Watch it get imported:

```bash
kubectl -n $NS logs deploy/kube-prometheus-stack-grafana -c grafana-sc-dashboard | grep -i claude
```

`Writing /tmp/dashboards/claude-code.json` means it worked. Import takes up to a minute.

### Dashboard loads but every panel says "No data"

Check the datasource dropdown at the top. The dashboard uses a `DS_PROMETHEUS` template
variable and binds to whichever Prometheus datasource is default. If you have several, pick
the right one explicitly. If the panels reference a datasource UID that doesn't exist,
re-run `--tags dashboard` — the role strips the import-wizard `__inputs` block that causes
this.

Also check the `organization`, `user` and `model` variables at the top actually have
options. Empty dropdowns mean the labels aren't present — go back to step 2.

## Starting over

```bash
kubectl -n $NS delete deploy,svc,cm,servicemonitor,networkpolicy,secret \
  -l app.kubernetes.io/part-of=claude-code-telemetry
ansible-playbook site.yml
```

To undo the client changes, restore the backup the playbook wrote:

```bash
ls ~/.claude/settings.json.bak-*
cp ~/.claude/settings.json.bak-<timestamp> ~/.claude/settings.json
```
