# Lab 22 — Kubernetes Monitoring using Prometheus and Grafana

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployment status and replica counts.
- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — DaemonSets and tolerations.
- [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md) — Resource metrics concepts.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — ConfigMaps/Secrets.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Service discovery and port forwarding.
- [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) — Helm install and release management.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — ServiceAccounts and RBAC.

**Related topics / optional prerequisites:**

- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS failure diagnosis.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Persistent monitoring storage (not used here).
- [Lab 27 - Kubernetes troubleshooting](Lab_27_Kubernetes_Troubleshooting.md) — Incident troubleshooting.

[Back to the lab library](../README.md)

## 1. Lab overview

In this lab, we will install Prometheus and Grafana using Helm in our existing kubeadm cluster, collect infrastructure and Kubernetes metrics, write PromQL queries, create a dashboard and observe a change in application health.

### Learning objectives

- Understand monitoring, metrics, scraping, time-series data, exporters and dashboards.
- Understand the difference between Prometheus, Grafana, kube-state-metrics and Node Exporter.
- Install a lightweight monitoring setup using Helm.
- Inspect targets and execute PromQL queries.
- Monitor nodes, Pods and Deployments.
- Create Grafana dashboards and simulate a small incident.
- Scrape an application's own metrics using Service annotations.
- Understand the purpose of alerting and troubleshoot common monitoring problems.

### Our existing environment

| Component | Configuration |
|---|---|
| Kubernetes | v1.35, self-managed using kubeadm |
| OS | Ubuntu 24.04 LTS |
| Runtime / networking | containerd / Calico |
| Control plane | AWS EC2 t3.medium, 4 GiB RAM, 30 GB disk |
| Worker nodes | 2 × t3.micro, 1 GiB RAM and 15 GB disk each |
| Region | us-east-1 |
| Installation | Helm, introduced in [Lab 14](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) |

Execute the Linux commands on the control-plane VM unless stated otherwise. Run the SSH tunnel command on your local computer.

**Important:** this is a temporary classroom monitoring environment, not a production design. We use the standalone Prometheus chart and separate Grafana chart rather than kube-prometheus-stack. Prometheus, Grafana and kube-state-metrics will be placed on the larger control plane using a specific toleration. We do not remove the control-plane taint. Node Exporter is a small DaemonSet that monitors individual nodes. We will disable Alertmanager and Pushgateway and use temporary storage to avoid provisioning additional AWS disks. Do not expose either monitoring interface publicly.

## 2. Why do we need monitoring?

Imagine a banking application running on Kubernetes. Customers report slow responses. Knowing that a Pod is Running does not tell us whether CPU is saturated, memory is low, requests are slow, or replicas are missing. Monitoring allows us to collect numerical measurements over time, identify a problem and investigate before or during an incident.

| Term | Explanation | Example |
|---|---|---|
| Metric | Numerical measurement of a system | Memory available in bytes |
| Time series | A metric and its labels, sampled over time | CPU usage on worker1 every minute |
| Label | A key-value pair identifying a series | node="worker1" |
| Scrape | Periodic HTTP request to collect exposed metrics | GET /metrics |
| Target | Endpoint from which metrics are collected | A Node Exporter endpoint |
| Exporter | Component exposing measurements in Prometheus format | Node Exporter |
| Dashboard | Visual collection of related measurements | CPU graph and available replicas |
| Alert | Condition indicating that attention may be needed | Deployment unavailable for several minutes |

Logs describe individual events; metrics describe measured values over time; traces follow requests through services. This lab focuses on metrics only.

### Components

| Component | Purpose |
|---|---|
| Prometheus | Discovers targets, pulls metrics, stores time series and answers PromQL queries |
| Node Exporter | Exposes Linux host metrics (CPU, memory, filesystem, etc.) |
| kube-state-metrics | Reads Kubernetes API objects and exposes their state, such as desired and available replicas |
| kubelet / cAdvisor | Provides runtime and container measurements, such as CPU and memory consumption |
| Grafana | Queries data sources and visualizes metrics as panels and dashboards |
| Alertmanager | Routes, groups and deduplicates Prometheus alerts; not installed in this lab |
| Metrics Server | Provides the resource metrics API used by kubectl top and autoscaling; separate from Prometheus |

```text
        Kubernetes API objects ------> kube-state-metrics ----+
        Linux host metrics ----------> Node Exporter ---------+
        Container usage -------------> kubelet / cAdvisor ----+--> Prometheus
        Application /metrics endpoint ------------------------+    (scrape + store)
                                                                      |
                                                                      | PromQL
                                                                      v
                                                                   Grafana
                                                                      |
                                                                   Dashboard
```

Prometheus pulls metrics from targets. Grafana does not collect them from the Pods directly in this setup. It queries Prometheus instead.

## 3. Exercise 1 — Check cluster health and resources

```bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A
helm version
free -h
df -h /
```

- kubectl version: displays client and server versions.
- kubectl get nodes: verify all three nodes are Ready.
- kubectl get pods -A: inspect existing workloads in every namespace.
- helm version: confirm Helm installed in [Lab 14](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) is available.
- free -h: check memory on the control-plane VM.
- df -h /: check free root disk space on that VM.

Run the following to inspect Kubernetes allocatable resources and existing requests:

```bash
kubectl describe nodes
kubectl get nodes -L node-role.kubernetes.io/control-plane
```

Look at Allocatable, Allocated resources and Conditions (especially MemoryPressure and DiskPressure). The control plane should have the standard kubeadm control-plane role label and taint. An empty label value displayed by kubectl is normal. Inspect the control plane directly using its actual name:

```bash
kubectl describe node CONTROL_PLANE_NODE_NAME
```

Replace CONTROL_PLANE_NODE_NAME with the actual node name.

Ensure unused lab applications have been cleaned up and the nodes have enough room. If the workers are already under memory pressure, disable the Node Exporter subchart before installation (shown later). If the control plane is under pressure, stop here and free unused lab workloads rather than forcing scheduling. Do not delete kube-system or Calico resources.

Create a dedicated working directory and namespace:

```bash
mkdir -p ~/cka-labs/lab22-monitoring
cd ~/cka-labs/lab22-monitoring
kubectl create namespace lab-monitoring
```

This keeps all lab files and namespaced monitoring objects together. Helm also creates cluster-scoped RBAC permissions needed by Prometheus and exporters; Helm will remove its managed RBAC during uninstall.

## 4. Exercise 2 — Add Helm repositories and identify chart versions

> **Related lab:** Complete Helm basics in [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) before adding charts.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update
helm repo list
```

- helm repo add registers the chart repository.
- helm repo update refreshes available chart metadata.
- helm repo list displays repositories added locally.

```bash
helm search repo prometheus-community/prometheus --versions
helm search repo grafana-community/grafana --versions
```

Select a stable chart version (not a pre-release) from the output. The first exact chart match generally represents the latest stable release. Do not select kube-prometheus-stack or a similarly named chart. The CHART VERSION identifies the packaging, and APP VERSION identifies the application inside.

Set the exact versions from your output; replace the placeholder text, keeping the quotes:

```bash
PROM_CHART="REPLACE_WITH_PROMETHEUS_CHART_VERSION"
GRAFANA_CHART="REPLACE_WITH_GRAFANA_CHART_VERSION"
helm show chart prometheus-community/prometheus --version "$PROM_CHART"
helm show chart grafana-community/grafana --version "$GRAFANA_CHART"
```

Check kubeVersion in the chart metadata if provided. It must include Kubernetes v1.35. As checked on 30 December 2026, the standalone Prometheus upstream chart declares Kubernetes >=1.19.0-0, which includes our version; dependency requirements and the exact released chart must also be checked. We use chart discovery rather than hardcoding a potentially outdated version.

```bash
helm show values prometheus-community/prometheus --version "$PROM_CHART" > prometheus-defaults.yaml
helm show values grafana-community/grafana --version "$GRAFANA_CHART" > grafana-defaults.yaml
```

These commands download the chart's default settings into readable local files. Custom values override only the options that we specify. Keep the selected chart versions recorded:

```bash
echo "Prometheus chart: $PROM_CHART"
echo "Grafana chart: $GRAFANA_CHART"
```

If re-opening the SSH session later, set these variables again to the versions you recorded.

## 5. Exercise 3 — Configure Prometheus for our small cluster

> **Related lab:** Review tolerations and requests from [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) and [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md).

Create the values file:

```bash
nano prometheus-values.yaml
```

Paste:

```yaml
server:
  replicaCount: 1
  nodeSelector:
    node-role.kubernetes.io/control-plane: ""
  tolerations:
    - key: node-role.kubernetes.io/control-plane
      operator: Exists
      effect: NoSchedule
  persistentVolume:
    enabled: false
  retention: "6h"
  retentionSize: "256MB"
  service:
    type: ClusterIP
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      memory: 768Mi

alertmanager:
  enabled: false

prometheus-pushgateway:
  enabled: false

kube-state-metrics:
  enabled: true
  nodeSelector:
    node-role.kubernetes.io/control-plane: ""
  tolerations:
    - key: node-role.kubernetes.io/control-plane
      operator: Exists
      effect: NoSchedule
  resources:
    requests:
      cpu: 20m
      memory: 64Mi
    limits:
      memory: 192Mi

prometheus-node-exporter:
  enabled: true
  resources:
    requests:
      cpu: 10m
      memory: 24Mi
    limits:
      memory: 96Mi
```

Save with Ctrl+O, Enter, then Ctrl+X.

### Explanation of values

- replicaCount: only one Prometheus server for this lab.
- nodeSelector and tolerations: select the larger kubeadm control plane and permit scheduling despite its standard NoSchedule taint. Only these specific monitoring Pods receive the toleration; other workloads are not affected.
- persistentVolume.enabled: false: use temporary storage instead of creating a PVC and requiring a StorageClass.
- retention: keep about 6 hours of metric history.
- retentionSize: restrict retained TSDB blocks to approximately 256 MB; this is not a hard filesystem quota (WAL/head data also need space).
- resources: requests help the scheduler reserve capacity; memory limits restrict container memory. These are initial classroom settings, not production sizing. Sidecars and the rest of the cluster also require resources.
- ClusterIP: exposes the service internally only.
- kube-state-metrics: enables API object-state metrics.
- prometheus-node-exporter: enables a DaemonSet of small Linux metrics exporters. It may run on the control plane as well if the chart tolerates its taint.
- alertmanager and pushgateway: disabled to save resources. Prometheus uses pull scraping for this lab.

**Low-memory option:** set prometheus-node-exporter.enabled to false before installing if workers have little available RAM. Skip node_ queries and node CPU/memory dashboard panels later; use Kubernetes object and Prometheus self-metrics instead. Do not force deployment onto a node under pressure.

Check whether the chart version uses these keys in prometheus-defaults.yaml and inspect its subchart defaults when necessary. Render the chart before installing:

```bash
helm template prometheus prometheus-community/prometheus --version "$PROM_CHART" -n lab-monitoring -f prometheus-values.yaml > prometheus-rendered.yaml
```

helm template generates Kubernetes YAML without deploying anything. You can open prometheus-rendered.yaml to check Deployments, Services, DaemonSets, RBAC, resource requests and scheduling settings. Check that no PVC is required.

```bash
helm upgrade --install prometheus prometheus-community/prometheus --version "$PROM_CHART" -n lab-monitoring -f prometheus-values.yaml --wait --timeout 5m
```

upgrade --install creates the release if absent or updates it if present. -f supplies the custom values file. --wait waits for chart workloads to become ready, up to the timeout.

```bash
helm list -n lab-monitoring
kubectl get pods -n lab-monitoring -o wide
kubectl get deployments,daemonsets,svc -n lab-monitoring
kubectl get pvc -n lab-monitoring
```

Expected observation: Prometheus server and kube-state-metrics on the control plane, Node Exporter on eligible nodes, services of type ClusterIP, and no new PVCs. Pod names include generated suffixes. The Prometheus server usually contains a configuration-reloader sidecar, so READY may be 2/2. If Pending or CrashLoopBackOff, use troubleshooting section before continuing.

Find the Prometheus server Service and its port:

```bash
kubectl get svc prometheus-server -n lab-monitoring
```

The standard chart generates prometheus-server on Service port 80. If the selected chart renders a different name or port, use the actual values for every subsequent port-forward and datasource URL. The application itself normally listens on port 9090.

## 6. Exercise 4 — Install Grafana using Helm

Create a Grafana values file:

```bash
nano grafana-values.yaml
```

```yaml
replicas: 1
nodeSelector:
  node-role.kubernetes.io/control-plane: ""
tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
persistence:
  enabled: false
service:
  type: ClusterIP
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 512Mi
```

Grafana will run as one replica on the larger control plane. Persistence is disabled, so dashboard changes and the local Grafana database can be lost if its Pod is replaced. The installed chart normally creates an admin Secret; we will retrieve the password, rather than hardcode it in this file.

```bash
helm template grafana grafana-community/grafana --version "$GRAFANA_CHART" -n lab-monitoring -f grafana-values.yaml > grafana-rendered.yaml
helm upgrade --install grafana grafana-community/grafana --version "$GRAFANA_CHART" -n lab-monitoring -f grafana-values.yaml --wait --timeout 5m
kubectl get pods,svc -n lab-monitoring -o wide
helm list -n lab-monitoring
```

Note: the rendered Grafana YAML may contain generated credentials in a Secret. Keep that file private, do not commit it to Git, and remove it during cleanup.

Expected: a Grafana Pod in Running and Ready state and a ClusterIP Service named grafana with port 80. Verify the actual service name and port if your chart differs.

## 7. Exercise 5 — Access Prometheus and Grafana safely

Our cluster is on EC2, so the browser on our laptop cannot directly reach ClusterIP addresses. We will use kubectl port-forward together with SSH local forwarding. There is no need for public NodePort, Ingress, AWS load balancer or new security group rules.

### Terminal 1 — on the control-plane VM

```bash
kubectl port-forward -n lab-monitoring svc/prometheus-server 9090:80
```

This forwards TCP port 9090 on the VM's loopback interface to port 80 of the Prometheus Service. Keep the terminal running.

### Terminal 2 — another SSH session on the control-plane VM

```bash
kubectl port-forward -n lab-monitoring svc/grafana 3000:80
```

This forwards port 3000 on the VM to Grafana. Keep this terminal running also.

### Terminal 3 — on your local Windows PowerShell (or Linux terminal)

```bash
ssh -i "PATH_TO_YOUR_PEM_FILE" -N -L 9090:127.0.0.1:9090 -L 3000:127.0.0.1:3000 ubuntu@MASTER_PUBLIC_IP
```

Replace both placeholders with your existing PEM path and VM public IP. If using an SSH key already configured, omit -i. Use the same SSH access route as in previous labs.

- -i: identity file.
- -N: create a tunnel without starting a remote shell.
- -L: map a local port to a destination reachable from the SSH server.
- 127.0.0.1: restrict access to loopback; no additional inbound ports needed.

Open on your laptop:

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

If your laptop is already using those ports, choose different local ports (for example, 19090 and 13000) on the left side of the -L arguments, and use those ports in the browser. The commands on the VM do not need to change.

### Retrieve Grafana login details

Run on the VM in a separate terminal, privately:

```bash
kubectl get secret grafana -n lab-monitoring -o jsonpath='{.data.admin-user}' | base64 --decode
echo
kubectl get secret grafana -n lab-monitoring -o jsonpath='{.data.admin-password}' | base64 --decode
echo
```

Kubernetes Secret data is base64-encoded, not encrypted by base64. Never display the generated password during a shared presentation, store it in Git, or share the Grafana session. Use the decoded username (normally admin) and generated password to sign in to Grafana. Set a private new password if Grafana prompts for one. If you reset the password in Grafana, the original Secret may no longer represent the live password.

## 8. Exercise 6 — Explore Prometheus

> **Related lab:** Review Service discovery in [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and least-privilege RBAC in [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md).

### Inspect scrape targets

Open Prometheus at http://localhost:9090. Go to Status → Targets (or directly http://localhost:9090/targets).

Look at:

- Target endpoint: address that Prometheus requests.
- Labels: metadata identifying the target, such as job and instance.
- Last scrape: last time metrics were collected.
- Scrape duration: how long collection took.
- Health: UP (reachable and successfully scraped) or DOWN (scrape failed).

Expected healthy targets include Prometheus itself, kube-state-metrics, Node Exporter (if enabled), and kubelet targets where TLS, authentication and connectivity work. Some Kubernetes control-plane components listen only locally or are not configured to expose metrics; do not assume every component has a target. Check the targets and their errors rather than disabling authentication or exposing secured ports.

Open Status → Configuration (or /config) to see the loaded scrape configuration. The chart configures discovery of Kubernetes targets. We can inspect the Kubernetes ConfigMap installed by Helm:

```bash
kubectl get configmap -n lab-monitoring
kubectl get configmap prometheus-server -n lab-monitoring -o yaml
```

This shows the actual scrape configuration, including global scrape settings and jobs. If your chart uses a different ConfigMap name, substitute the actual name. A ServiceAccount and RBAC permissions give Prometheus access to discover Kubernetes endpoints. This is a practical use of the concepts from [Lab 19](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md).

### How a metric looks

```text
# HELP demo_orders_pending Number of pending orders
# TYPE demo_orders_pending gauge
demo_orders_pending{environment="training"} 12
```

- Metric name: demo_orders_pending.
- Label: environment="training".
- Sample value: 12.
- Gauge: can increase or decrease.

| Type | Meaning | Example |
|---|---|---|
| Counter | Usually increases; may reset when a process restarts | Total HTTP requests |
| Gauge | Can increase or decrease | Number of available replicas |
| Histogram | Counts observations in buckets, with count and sum | Request latency |
| Summary | Can expose client-calculated quantiles and count/sum | Request duration summary |

## 9. Exercise 7 — Learn PromQL progressively

Open the Prometheus query page (usually the home page or /query). Type a query and click Execute. Use the Table view for current values and Graph for changes over time.

### Query 1 — Check which targets are healthy

```promql
up
```

Returns one series for each scraped target. 1 means the scrape succeeded; 0 indicates failure. This is not proof that an application is delivering successful customer transactions.

```promql
up == 0
```

Shows only targets with unsuccessful scrapes. An empty result means no currently discovered target is reporting failure, not that every required component is monitored.

```promql
count by (job) (up)
```

Groups target counts by scrape job. Use the returned names when filtering queries. To find a target's exact labels, inspect its series in Table view.

### Query 2 — Kubernetes nodes and Pods

```promql
kube_node_info
```

One series per Kubernetes node from kube-state-metrics, with informational labels.

```promql
count(kube_node_info)
```

Expected: 3 in our cluster when all nodes are present.

```promql
sum by (namespace) (kube_pod_status_phase{phase="Running"})
```

Counts Pods in Running phase per namespace. This is not equivalent to Ready.

```promql
sum(kube_pod_status_ready{condition="true"})
```

Counts Pods whose readiness condition is true at the time of the scrape.

### Query 3 — Inspect desired and available Deployment replicas

```promql
kube_deployment_spec_replicas
```

```promql
kube_deployment_status_replicas_available
```

The first query shows desired replicas from Deployment configuration. The second shows how many are available.

```promql
kube_deployment_spec_replicas - kube_deployment_status_replicas_available
```

A positive difference means not all desired replicas are currently available. During a rollout it may be temporary. Both metrics are normally exported by the same kube-state-metrics target, so their matching labels allow subtraction.

### Query 4 — Node CPU usage (Node Exporter required)

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

- node_cpu_seconds_total: cumulative CPU time per logical CPU and mode.
- mode="idle": selects idle CPU time.
- [5m]: uses observations across the last five minutes.
- rate(): estimates the per-second increase and accounts for counter resets.
- avg by (instance): averages across CPU cores for each scraped host.
- 1 minus the idle fraction, multiplied by 100, estimates non-idle CPU percentage.

Allow several minutes for samples to accumulate. A percentage is relative to the host CPU cores, not EC2 CPU credit balance. EC2 burst credits require separate AWS CloudWatch metrics if needed.

### Query 5 — Node memory usage (Node Exporter required)

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Estimates percentage of host memory not readily available. Linux MemAvailable accounts for reclaimable memory better than subtracting MemFree alone.

### Query 6 — Container CPU and memory (kubelet/cAdvisor required)

```promql
sum by (namespace, pod) (
  rate(container_cpu_usage_seconds_total{container!="",container!="POD"}[5m])
)
```

Displays Pod CPU consumption in CPU cores. A value of 0.1 is approximately 100 millicores. Multiply by 1000 if you prefer millicores.

```promql
sum by (namespace, pod) (
  container_memory_working_set_bytes{container!="",container!="POD"}
) / 1024 / 1024
```

Displays approximate memory working set in MiB. If the metrics are absent, inspect the kubelet / cAdvisor target and the actual metric labels. Do not assume kubectl top works just because Prometheus has these metrics.

### Query 7 — Monitor Prometheus itself

```promql
prometheus_tsdb_head_series
```

Number of active time series in Prometheus head storage. More distinct label combinations generally increase memory and storage requirements.

```promql
sum(rate(prometheus_http_requests_total[5m]))
```

Prometheus's own HTTP request throughput in requests per second, not your application's throughput. Generate some requests by opening its UI and waiting for subsequent scrapes.

**Tip:** if a query returns no data, wait for two or more scrape intervals, inspect /targets, and first try the bare metric name without filters. A range query requires sufficient samples. No data is not the same as zero.

### PromQL interpretation: counters, gauges, histograms and missing data

Prometheus time series are labelled numeric observations. Before graphing a series, determine its metric type and unit. A counter generally increases (and may reset on restart), while a gauge measures a value that can move both directions. A classic histogram contains cumulative observation buckets, a count and a sum.

| Observation | Metric type | Common query |
|---|---|---|
| Total requests served | Counter | rate(metric_total[5m]) for per-second average |
| Requests in last 5 minutes | Counter | increase(metric_total[5m]) |
| Pending orders | Gauge | demo_orders_pending |
| Memory used | Gauge | value itself or aggregation |
| Request durations | Histogram | histogram_quantile with rate of buckets |

rate is intended for counters and adjusts for resets; it is not appropriate for the demo pending-orders gauge. A 5-minute window is generally helpful but needs sufficient samples. Increase may return a non-integer due to extrapolation.

Illustration only (these HTTP latency metrics do not exist unless the application exposes them):

~~~promql
sum(rate(http_requests_total[5m]))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
~~~

The first expression represents requests per second summed over series. The second estimates the 95th percentile from classic histogram buckets; le is the bucket upper-bound label and must be retained while aggregating. It is not valid to average individual p95 values, and a gauge alone cannot provide actual request latency. In production instrument the application first, verify metric names and unit (seconds in this example) and select labels such as route or service carefully to avoid high cardinality.

### Missing series is not zero

~~~promql
up == 0
count(up)
absent(up)
~~~

up equals 1 when the last target scrape succeeded, and 0 when it failed. up == 0 returns the failing target series (possibly an empty vector if all healthy or none exist). count(up) gives the number of observed target series when present. absent(up) returns a value of 1 when no matching up series exist, not when a present target has up=0.

To diagnose a missing application series, inspect Prometheus Status > Targets, then query up with the target's actual job label and query the raw metric name before aggregating. A Grafana panel showing No data, a value of 0, or a target down are distinct observations. Do not apply or 0 patterns blindly because they can conceal missing observations. Compare time range, scrape interval, label names and actual metric presence. Kubernetes Metrics Server from [Lab 09](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md) supplies the resource metrics API, not the same telemetry history as Prometheus.

## 10. Exercise 8 — Connect Grafana with Prometheus

1. Open Grafana at http://localhost:3000 and sign in.
2. Open Connections → Data sources (or use the sidebar search for Data sources).
3. Click Add new data source and select Prometheus.
4. Name it Prometheus-lab.
5. Set the Prometheus server URL:

```text
http://prometheus-server.lab-monitoring.svc.cluster.local:80
```

6. Leave authentication unchanged for this private classroom setup and click Save & test.

The address is the DNS name that Grafana can resolve from inside Kubernetes. Do not use http://localhost:9090 as the datasource: inside the Grafana container, localhost means Grafana's own Pod, not Prometheus. If your cluster DNS suffix or Service name differs, change the address accordingly. A short name such as http://prometheus-server:80 also works when both Services are in the same namespace.

Expected: Grafana confirms successful communication with Prometheus.

Open Explore, choose Prometheus-lab, switch to Code mode if necessary, enter up, and run the query. Grafana should return the same data available in the Prometheus UI. Menu names can vary slightly by Grafana release.

## 11. Exercise 9 — Create a Grafana dashboard

Create a dashboard using Dashboards → New → New dashboard → Add visualization. Select Prometheus-lab for each panel. Switch to Code mode to enter PromQL and choose a visualization type and unit.

### Panel 1 — Cluster nodes

```promql
count(kube_node_info)
```

- Title: Kubernetes nodes
- Visualization: Stat
- Unit: none
- Calculation: Last (not null)

### Panel 2 — Running Pods by namespace

```promql
sum by (namespace) (kube_pod_status_phase{phase="Running"})
```

- Title: Running Pods
- Visualization: Time series
- Unit: none
- Legend: {{namespace}}

### Panel 3 — Node CPU (skip if Node Exporter disabled)

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

- Title: Node CPU usage
- Visualization: Time series
- Unit: Percent (0-100)
- Legend: {{instance}}

### Panel 4 — Node memory (skip if Node Exporter disabled)

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

- Title: Node memory usage
- Visualization: Time series
- Unit: Percent (0-100)
- Legend: {{instance}}

### Panel 5 — Deployment replica gap

```promql
kube_deployment_spec_replicas - kube_deployment_status_replicas_available
```

- Title: Unavailable desired replicas
- Visualization: Time series
- Legend: {{namespace}} / {{deployment}}
- Unit: none

Save the dashboard as CKA Kubernetes Monitoring. Set time range to Last 15 minutes and refresh to 30 seconds (or nearest available interval).

The panels now show infrastructure and Kubernetes state continuously. Save or export the dashboard JSON before cleanup if you want to retain it, because Grafana uses temporary storage in this lab.

## 12. Exercise 10 — Monitor an application and simulate an incident

> **Related lab:** Complete configuration exercises in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) and readiness probes in [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md).

### Step 1: Deploy a small application exposing custom metrics

We will use one NGINX Pod on a worker node. It will expose a static demonstration metric at /metrics. This is intentionally a simulated application gauge, not a genuine order-processing application or a built-in NGINX business metric.

Create a separate app namespace:

```bash
kubectl create namespace lab-monitoring-app
nano monitoring-demo.yaml
```

Paste:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo-nginx-config
  namespace: lab-monitoring-app
data:
  default.conf: |
    server {
      listen 8080;
      location / {
        default_type text/plain;
        return 200 "Monitoring demo is running\n";
      }
      location = /metrics {
        root /tmp;
        default_type "text/plain; version=0.0.4";
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monitoring-demo
  namespace: lab-monitoring-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: monitoring-demo
  template:
    metadata:
      labels:
        app: monitoring-demo
    spec:
      containers:
        - name: nginx
          image: nginx:stable-alpine
          command: ["/bin/sh", "-c"]
          args:
            - |
              printf '# HELP demo_orders_pending Number of pending demo orders\n# TYPE demo_orders_pending gauge\ndemo_orders_pending 12\n' > /tmp/metrics
              touch /tmp/ready
              exec nginx -g 'daemon off;'
          ports:
            - containerPort: 8080
          readinessProbe:
            exec:
              command:
                - /bin/sh
                - -c
                - test -f /tmp/ready
            periodSeconds: 5
            failureThreshold: 1
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 64Mi
          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
      volumes:
        - name: nginx-config
          configMap:
            name: demo-nginx-config
---
apiVersion: v1
kind: Service
metadata:
  name: monitoring-demo
  namespace: lab-monitoring-app
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/path: "/metrics"
    prometheus.io/port: "8080"
spec:
  selector:
    app: monitoring-demo
  ports:
    - name: http
      port: 8080
      targetPort: 8080
  type: ClusterIP
```

### Explanation

- ConfigMap: supplies the NGINX configuration from Kubernetes ([Lab 10](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md)).
- Deployment and Service: run and expose the application internally (Labs 07 and 08).
- command / args: create a sample metric file, mark the app ready and run NGINX in the foreground.
- readinessProbe: tests whether the temporary marker file exists. We will remove and restore it to demonstrate readiness; this is a simple artificial probe for teaching.
- /metrics: serves Prometheus exposition format, with an explicit compatible text content type.
- prometheus.io/scrape: asks Prometheus's default annotated Service discovery job to scrape the Service endpoints.
- prometheus.io/path and port: identify where the metrics are exposed.
- image: nginx:stable-alpine is a small stable-channel image; the tag can change over time. For a reproducible production release, pin a tested digest.
- No public ports, AWS storage, or CPU stress are required.

Validate and deploy:

```bash
kubectl apply --dry-run=server -f monitoring-demo.yaml
kubectl apply -f monitoring-demo.yaml
kubectl rollout status deployment/monitoring-demo -n lab-monitoring-app
kubectl get pods,svc -n lab-monitoring-app -o wide
```

The dry run asks the Kubernetes API to validate the manifest without creating the application objects. Expect one Ready replica and an internal Service.

Check the metrics file:

```bash
kubectl exec -n lab-monitoring-app deploy/monitoring-demo -- cat /tmp/metrics
```

Expected output:

```text
# HELP demo_orders_pending Number of pending demo orders
# TYPE demo_orders_pending gauge
demo_orders_pending 12
```

Open Prometheus Targets and look for the annotated Service endpoint. In the current Prometheus community chart, the default kubernetes-service-endpoints job uses EndpointSlice discovery and annotations. Exact target labels and names can differ between releases. Wait at least one or two scrape intervals.

Execute:

```promql
demo_orders_pending
```

Expected value: 12 from the sample application. If no data appears, use the troubleshooting section.

### Step 2: Observe custom application metrics changing

Create a new Grafana time series panel titled Demo pending orders:

```promql
demo_orders_pending{namespace="lab-monitoring-app"}
```

If the namespace label is not present in your selected chart, query demo_orders_pending alone.

Change the simulated gauge inside the container:

```bash
kubectl exec -n lab-monitoring-app deploy/monitoring-demo -- sh -c 'printf "# HELP demo_orders_pending Number of pending demo orders\n# TYPE demo_orders_pending gauge\ndemo_orders_pending 25\n" > /tmp/metrics'
```

Wait for another scrape and refresh the dashboard. The gauge should change from 12 to 25. In a real app, instrumentation would update the value automatically based on the pending order queue.

### Step 3: Build a small application health panel

Add another Stat or Time series panel, titled Demo available replicas.

```promql
kube_deployment_status_replicas_available{namespace="lab-monitoring-app",deployment="monitoring-demo"}
```

Add a panel titled Demo desired replicas:

```promql
kube_deployment_spec_replicas{namespace="lab-monitoring-app",deployment="monitoring-demo"}
```

Both should initially be 1.

### Step 4: Simulate a readiness failure safely

This is limited to the demo Pod and does not use load generators or disrupt the entire cluster.

```bash
kubectl exec -n lab-monitoring-app deploy/monitoring-demo -- rm /tmp/ready
kubectl get pods -n lab-monitoring-app
kubectl get deployment monitoring-demo -n lab-monitoring-app
kubectl get endpointslices -n lab-monitoring-app
```

After the next readiness check, the Pod remains Running but changes to 0/1 Ready. The Deployment still desires one replica, yet has zero available replicas. Kubernetes removes the unready endpoint from ordinary Service traffic (the EndpointSlice object may still contain the endpoint with ready=false).

Wait one or two scrape intervals and query:

```promql
kube_deployment_spec_replicas{namespace="lab-monitoring-app",deployment="monitoring-demo"}
-
kube_deployment_status_replicas_available{namespace="lab-monitoring-app",deployment="monitoring-demo"}
```

Expected: 1. The dashboard indicates a problem even though kubectl get pods shows Running.

Depending on scrape discovery settings, the application target may remain scrapeable, go DOWN or disappear when readiness changes; readiness is not the same as scrape success. The kube-state-metrics query is the reliable signal for this exercise.

### Step 5: Resolve the incident

```bash
kubectl exec -n lab-monitoring-app deploy/monitoring-demo -- touch /tmp/ready
kubectl get pods -n lab-monitoring-app
kubectl rollout status deployment/monitoring-demo -n lab-monitoring-app
```

After the readiness probe and next scrape, available replicas should return to one and replica gap to zero.

### Step 6: Observe scaling (optional)

If both workers have enough memory:

```bash
kubectl scale deployment monitoring-demo -n lab-monitoring-app --replicas=2
kubectl rollout status deployment/monitoring-demo -n lab-monitoring-app
kubectl get pods -n lab-monitoring-app -o wide
```

Wait for metrics to update. Desired and available replicas should become 2. There may now be two independent demo_orders_pending series because each Pod exposes its own gauge. The values are simulated per Pod and do not represent a real shared order queue.

Return to one replica:

```bash
kubectl scale deployment monitoring-demo -n lab-monitoring-app --replicas=1
```

## 13. Bonus — Introduction to alerts

In production, someone may not watch a dashboard all day. Alerting evaluates a condition at regular intervals and informs the operations team if a sustained problem is detected.

An example PromQL expression:

```promql
kube_deployment_spec_replicas{namespace="lab-monitoring-app",deployment="monitoring-demo"}
-
kube_deployment_status_replicas_available{namespace="lab-monitoring-app",deployment="monitoring-demo"} > 0
```

This selects the demo Deployment when some desired replicas are not available. In a real alerting rule, a duration such as 2 minutes can avoid alerting during a normal short rollout. Choose thresholds according to service objectives and normal rollout behavior.

- Prometheus rules: evaluate expressions periodically.
- Alertmanager: receives firing alerts and routes messages to configured receivers.
- Grafana Alerting: can also evaluate queries and manage contact points.
- Production: define severity, owners, meaningful labels, notification routing, runbooks, and test alert delivery.

In this lab we evaluate the condition manually in Prometheus; no Alertmanager or external notification service is installed, and no notifications are sent. A separate alerting lab can extend this.

### Incident interpretation workflow

~~~text
Grafana shows an issue or no data
     |
     v
Prometheus target status / raw metric
     |
     +-- target down? -> endpoint, DNS, port, scrape settings
     +-- target healthy but metric absent? -> exporter/instrumentation
     +-- metric present? -> query labels, aggregation, time window
     |
     v
kubectl verify actual Pod status, readiness, events, logs
     |
     v
resolve root cause and observe recovery in the dashboard
~~~

During the readiness failure exercise compare Deployment desired versus available replicas and the application's scrape target. kube-state-metrics describes Kubernetes object state; Node Exporter describes node OS metrics; kubelet/cAdvisor describes container resource usage when scraped. A healthy scrape does not mean an application's business operation succeeded. Use monitoring plus Kubernetes evidence to make an incident decision.

**CKA mini-practice:** Find a Pod with readiness failure; compare kubectl get/describe/logs with the Prometheus available-replica metric; explain whether a failed scrape or a failed readiness probe is responsible. Restore the intended resources and confirm recovery. CKA emphasizes ability to inspect resource status and diagnose failures; Prometheus and Grafana are useful extensions, not assumed preinstalled exam services.

## 14. Troubleshooting

| Symptom | Likely reason | What to check |
|---|---|---|
| Helm chart unavailable | Repo metadata outdated or wrong chart version | helm repo update; helm search repo |
| Pod Pending | Insufficient allocatable memory; selector or missing toleration | kubectl describe pod; kubectl describe nodes |
| ImagePullBackOff | Registry connectivity, image problem or rate limit | kubectl describe pod; verify network and image |
| OOMKilled / restarts | Memory limit too low or too much data | kubectl describe pod; reduce unnecessary scrape targets, review RAM and limit |
| PVC Pending | Persistence accidentally enabled | helm get values; verify persistence is false |
| Browser cannot connect | Forward/tunnel stopped; incorrect port or SSH route | Check all three terminals, actual Service name and ports |
| Grafana data source fails | Incorrect internal Service DNS name or Service port | kubectl get svc; inspect endpoint readiness |
| Prometheus target DOWN | Endpoint inaccessible, credentials, TLS, wrong path or port | /targets error and Service/EndpointSlice |
| Node metrics missing | Node Exporter disabled or not scheduled | kubectl get daemonsets,pods -n lab-monitoring -o wide |
| kube metrics missing | kube-state-metrics not ready, RBAC or scrape problem | Check its Pod, /targets, RBAC and logs |
| App metric missing | Missing annotations, wrong endpoint path, content type, scrape delay | inspect Service YAML, metrics file and target error |
| Grafana dashboard disappeared | Grafana stored data in temporary storage and Pod replaced | import exported JSON; use persistent storage for production |

### Helpful commands

```bash
kubectl get pods -n lab-monitoring -o wide
kubectl get events -n lab-monitoring --sort-by=.lastTimestamp
kubectl describe pod POD_NAME -n lab-monitoring
kubectl logs POD_NAME -n lab-monitoring --all-containers=true --tail=50
helm get values prometheus -n lab-monitoring
helm get values grafana -n lab-monitoring
kubectl get svc,endpointslices -n lab-monitoring
kubectl get svc monitoring-demo -n lab-monitoring-app -o yaml
kubectl get endpointslices -n lab-monitoring-app
```

Replace POD_NAME with the actual name. kubectl describe shows scheduling and container events; logs show component messages, and helm get values shows the custom release values. If a container previously crashed, use kubectl logs with -c CONTAINER_NAME --previous (replace CONTAINER_NAME).

To check the demo HTTP endpoint independently, run the following on a spare control-plane SSH session:

```bash
kubectl port-forward -n lab-monitoring-app svc/monitoring-demo 8081:8080
```

From another terminal on the VM, while the app is Ready:

```bash
curl -i http://127.0.0.1:8081/metrics
```

Expected: HTTP 200, Content-Type text/plain with version=0.0.4, and the sample metric. Ctrl+C stops that extra port-forward.

If the Node Exporter DaemonSet consumes too many resources, edit prometheus-values.yaml, set prometheus-node-exporter.enabled to false, then re-run the Prometheus upgrade command from Exercise 3 with the same version. Omit node-specific dashboard panels. Do not increase the memory limits blindly on the 1 GiB workers.

If kubectl top returns "Metrics API not available", that means a separate metrics-server implementation is not installed/reachable; installing Prometheus alone does not create this API. We do not need Metrics Server for the PromQL exercises here.

## 15. Practice tasks

Complete the following without copying the earlier commands where possible:

1. List the Helm releases in the lab-monitoring namespace.
2. Find the node on which Prometheus and Grafana are scheduled, and explain why.
3. Identify Node Exporter DaemonSet Pods and explain why a DaemonSet is appropriate.
4. Write a PromQL expression to display only failing scrape targets.
5. Create a Grafana panel showing total Ready Pods.
6. Display desired, available and unavailable replicas of monitoring-demo.
7. Change the demo gauge to 40 and verify this value in both Prometheus and Grafana.
8. Reproduce the readiness failure and restore readiness. Explain why Running and Ready are not the same.
9. Identify one Prometheus target's discovered labels and explain its job and instance labels.
10. Export the Grafana dashboard JSON and explain why we need to keep it for a later session.

### CKA-relevant concepts

While Prometheus and Grafana are useful operational tools, do not assume that installing them is itself a CKA exam task. This lab reinforces Helm deployments, kubectl inspection, scheduling, resource requests, DaemonSets, Services, DNS, readiness probes, ConfigMaps, Secrets, RBAC and troubleshooting.

## 16. Production alternatives

| Lab approach | Production alternative / motivation |
|---|---|
| Standalone Prometheus and Grafana | kube-prometheus-stack using the Prometheus Operator, ServiceMonitors and integrated rules if cluster resources permit |
| Temporary storage | Persistent volumes, tested retention, backup and remote write to durable monitoring storage |
| Monitoring on control plane | Dedicated monitoring worker pool with appropriate capacity and isolation |
| Single replica | Resilient monitoring or managed services according to availability requirements |
| SSH forwarding | Secure internal ingress with TLS and authenticated access; no unauthenticated public metrics endpoints |
| Self-managed monitoring | Amazon Managed Service for Prometheus and Amazon Managed Grafana where IAM, networking, budget and integration allow |
| Simulated metric file | Real application instrumentation, e.g. Prometheus client libraries or OpenTelemetry |

No managed AWS services are created in this lab.

## 17. Cleanup

Export any dashboard JSON you wish to keep. Stop port-forward and SSH tunnel sessions using Ctrl+C.

On the control plane:

```bash
kubectl delete -f monitoring-demo.yaml
kubectl delete namespace lab-monitoring-app
helm uninstall grafana -n lab-monitoring
helm uninstall prometheus -n lab-monitoring
kubectl get all -n lab-monitoring
kubectl delete namespace lab-monitoring
helm list -A
kubectl get nodes
kubectl get pods -A
```

This removes our demonstration workloads and monitoring releases. Helm removes resources managed by these releases, including their chart-managed RBAC. Because we disabled persistence, metric history and dashboard database are temporary and are lost. No unrelated namespaces or cluster system components are deleted.

Clean up local rendered manifests containing generated Secrets:

```bash
cd ~/cka-labs/lab22-monitoring
rm -f grafana-rendered.yaml prometheus-rendered.yaml
```

Keep the custom values files and demo manifest for repeat practice. Helm repositories may remain configured for future use. If you did not complete the app exercise, skip deletion of its absent manifest and namespace.

## 18. Summary

By completing this lab, we learned how to install monitoring components, understand the relationship between infrastructure and Kubernetes API metrics, collect an application's own measurements, query time series with PromQL, visualize the results, recognize readiness failures and restore health. We also learned why a small training cluster needs careful monitoring resource allocation.

## Official references

Version checks: 30 December 2026. Exact chart versions are deliberately selected and recorded at lab time. Validate the chart's values and compatibility before deployment.

- Prometheus community Helm chart: https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus
- Prometheus chart values and default scrape configuration: https://github.com/prometheus-community/helm-charts/blob/main/charts/prometheus/values.yaml
- Grafana Helm installation: https://grafana.com/docs/grafana/latest/setup-grafana/installation/helm/
- Grafana Helm charts: https://github.com/grafana-community/helm-charts
- PromQL basics: https://prometheus.io/docs/prometheus/latest/querying/basics/
- Prometheus metric types: https://prometheus.io/docs/concepts/metric_types/
- Prometheus exposition format: https://prometheus.io/docs/instrumenting/exposition_formats/
- Node Exporter: https://github.com/prometheus/node_exporter
- kube-state-metrics: https://github.com/kubernetes/kube-state-metrics
- kubectl port-forward: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/


