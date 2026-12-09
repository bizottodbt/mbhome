# Monitoring

This directory installs `kube-prometheus-stack` through Flux.

It provides:

- Prometheus Operator
- Prometheus
- Alertmanager
- Grafana
- kube-state-metrics
- node-exporter
- default Kubernetes dashboards and alert rules

Talos runs etcd, kube-scheduler, kube-controller-manager, and kube-proxy
differently from a kubeadm cluster. This stack disables kube-prometheus-stack
scrapes/rules for etcd, kube-proxy, kube-scheduler, and kube-controller-manager
until those endpoints are intentionally exposed and verified. Talos health and
Kubernetes node readiness remain the source of truth for basic control-plane
health.

The default kube-apiserver error-budget burn alerts are also disabled. They are
SLO-style alerts based on API request latency and 5xx ratios, and can fire
during short operator/webhook churn, node drains, or maintenance even when the
cluster is healthy from an operator perspective. Concrete apiserver health rules
and dashboards remain enabled; use Prometheus for API latency/error
investigation and Headlamp for workload/resource state.

Grafana, Prometheus, and Alertmanager are exposed internally through the Cilium
Gateway:

```text
https://grafana.apps.mbhome.biz
https://prometheus.apps.mbhome.biz
https://alertmanager.apps.mbhome.biz
```

Create the Grafana admin password secret before reconciling Flux:

```bash
export GRAFANA_ADMIN_PASSWORD='...'
make monitoring-grafana-secret
```

Grafana is also configured for Dex OAuth. Create a random client secret and
store it in both places expected by Dex and Grafana:

```bash
export GRAFANA_OAUTH_CLIENT_SECRET='...'
make grafana-oauth-secret
```

Dex group mappings for Grafana:

```text
grafana-admins  -> GrafanaAdmin
grafana-editors -> Editor
grafana-viewers -> Viewer
k8s-admins      -> GrafanaAdmin
k8s-viewers     -> Viewer
```

Users outside those groups can authenticate at Dex but Grafana will reject them.
Grafana local password sign-in and Basic auth are disabled; Dex/AD is the
normal sign-in path. The `grafana-admin` secret is still kept for bootstrap and
break-glass recovery, but using it requires temporarily reverting the auth
settings or using direct admin access.
Grafana requests `offline_access` and has refresh-token support enabled, so
active Grafana sessions follow the Dex refresh-token lifetime.

Then reconcile and check status:

```bash
make flux-reconcile
make monitoring-status
```

## Phone Alerts With Pushover

Alertmanager sends warning and critical alerts to Pushover. The Pushover
credentials are not stored in Git and are not created by Make as Kubernetes
Secrets. They live in Vault and are synced into the `monitoring` namespace by
Vault Secrets Operator.

Create a Pushover application for Alertmanager, then write the credentials to
Vault. This prompts inside the Vault pod so the token values are not committed
and do not need to be written into a Make target:

```bash
kubectl --kubeconfig infrastructure/talos/clusters/mbhome/kubeconfig \
  --context admin@mbhome \
  -n vault exec -it vault-0 -- vault login

kubectl --kubeconfig infrastructure/talos/clusters/mbhome/kubeconfig \
  --context admin@mbhome \
  -n vault exec -it vault-0 -- sh -ec '
    read -rsp "Pushover user key: " pushover_user_key
    echo
    read -rsp "Pushover app API token: " pushover_api_token
    echo
    vault kv put mbhome/apps/monitoring/pushover \
      user-key="$pushover_user_key" \
      api-token="$pushover_api_token"
  '
```

Bootstrap the monitoring namespace Vault role once:

```bash
make vault-app-namespace-bootstrap VAULT_APP_NAMESPACE=monitoring
```

Then reconcile:

```bash
make flux-reconcile
make monitoring-status
```

The synced Kubernetes Secret is:

```text
namespace: monitoring
secret: alertmanager-pushover
keys: user-key, api-token
```

Alert routing is intentionally simple:

- `severity="critical"` -> Pushover priority `1`, grouped after 30 seconds and
  repeated every hour while firing
- `severity="warning"` -> Pushover priority `0`, grouped for two minutes and
  repeated every eight hours while firing
- failed Kubernetes Jobs are grouped by namespace for six hours and repeated
  only once per day; messages include the exact Job name
- resolved alerts are sent so the phone shows recovery too
- notifications are grouped by alert name plus the most useful target label
  (`node`, `pod`, or `persistentvolumeclaim`) so the phone message points to the
  thing to investigate instead of dumping the full Prometheus label set

Prometheus keeps its normal scrape cadence. Increasing the global scrape
interval to 10 or 15 minutes would delay outage detection and reduce dashboard
resolution without addressing notification noise. Alertmanager timing and the
lifecycle of failed Jobs are the appropriate controls.

CronJobs managed by application repositories should also keep only a small
amount of history and automatically remove finished Jobs. Add these fields to
each CronJob, choosing a TTL long enough to inspect logs after a failure:

```yaml
spec:
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      ttlSecondsAfterFinished: 86400
```

This does not hide a currently failing CronJob: its latest failed Job remains
visible and alerting for up to 24 hours. Repeated historical failures no longer
accumulate indefinitely. Fix the underlying failure before deleting old Jobs;
deleting a failed Job clears its corresponding `KubeJobFailed` alert.

Pushover emergency priority `2` is not used by default because it repeats until
acknowledged. Add it later only for wake-me-up alerts such as a fully unavailable
cluster or storage exhaustion.

## Cilium Network Policies

The monitoring namespace has Cilium ingress policies for:

- Grafana
- Prometheus
- Alertmanager
- kube-state-metrics

These policies keep the monitoring UIs reachable through the internal Cilium
Gateway while blocking unrelated direct pod-to-pod ingress into those workloads.
They also allow the expected internal monitoring paths:

- Grafana can query Prometheus.
- Prometheus can scrape itself and kube-state-metrics.
- Prometheus can send alerts to Alertmanager.
- Alertmanager can use its peer and metrics ports.
- Node-origin traffic is allowed for health checks and operational probes.

Prometheus egress is intentionally not restricted yet. Prometheus is designed
to scrape targets across namespaces and node endpoints, so locking down egress
should be done after observing real traffic with Hubble and adding explicit
allow rules for each scrape path.

Useful checks after policy changes:

```bash
kubectl --kubeconfig infrastructure/talos/clusters/mbhome/kubeconfig \
  --context admin@mbhome \
  -n monitoring get ciliumnetworkpolicies.cilium.io

curl -ksS https://grafana.apps.mbhome.biz/api/health
curl -ksS https://prometheus.apps.mbhome.biz/-/ready
curl -ksS https://alertmanager.apps.mbhome.biz/-/ready
```

Prometheus stores 15 days of data with a 20GB retention size on `nfs-cache`.
Grafana uses a 5Gi PVC and Alertmanager uses a 2Gi PVC.

The default Kubernetes PVC dashboards can be misleading with NFS CSI because
`kubelet_volume_stats_*` reports the backend filesystem/export statistics
instead of hard per-PVC quota statistics. This stack adds a custom dashboard in
the `MBHome` folder, `Storage / PVC Accounting`, and recording rules that show
PVC requested sizes separately from NFS backend-reported capacity, used, and
available bytes.

The custom PVC accounting rules intentionally exclude the `velero` namespace.
Velero backup activity can create short-lived backup pods and repository/cache
volumes that are noisy in storage dashboards and may keep backup storage more
active than desired.

For the current NFS-backed storage classes, the requested size is an operational
budget, not an enforced quota. Real per-PVC directory usage would require a
separate exporter that runs `du` against the NFS subdirectories.

`prometheus-node-exporter` runs in `kube-system` instead of `monitoring`
because it needs host namespaces, hostPath mounts, and a host port to collect
node-level metrics. Keeping only the node-level DaemonSet in `kube-system`
lets the rest of the monitoring stack stay under the `monitoring` namespace Pod
Security `baseline` profile.
