# Lab 09 — Resource Management, Metrics Server and Autoscaling
**CKA Learning Library | Kubernetes v1.35 | Beginner to intermediate**

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md) — Requests, limits and QoS.
- [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) — Deployment scale operation.
- [Lab 08 - Advanced scheduling and DaemonSets](Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Scheduling constraints.

**Related topics / optional prerequisites:**

- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Load distribution through Services.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Metrics Server versus Prometheus.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Capacity during drain.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Resource-related troubleshooting.

[Back to the lab library](../README.md)

## 1. Learning objectives and real-world scenario

A retail application has quiet periods and busy sale periods. If we permanently run many replicas, resources and costs are wasted. If we run too few, requests become slow. Different teams also share the same nodes, so one application's requests or replicas must not consume all available capacity.

In [Lab 08](Lab_08_Advanced_Scheduling_and_DaemonSets.md), we learned how the Scheduler chooses eligible nodes. This lab builds on that by controlling resource allocations, inspecting actual usage, and automatically adjusting the number of replicas. We will:

- Explain CPU, memory, requests, limits, throttling, OOMKilled and Quality of Service.
- Apply LimitRange defaults, minimum/maximum limits, and ResourceQuota budgets.
- Distinguish namespace admission from scheduler placement and runtime resource enforcement.
- Install the Kubernetes Metrics Server and investigate the Resource Metrics API and kubectl top.
- Create a HorizontalPodAutoscaler (HPA), calculate desired replicas and observe scale-up/down.
- Explain the difference between HPA, VPA and Cluster Autoscaler.
- Diagnose resource and autoscaling problems using evidence, and practice original CKA-style tasks.

## 2. Environment and safety

| Component | Training configuration |
|---|---|
| Kubernetes | v1.35, kubeadm |
| OS | Ubuntu 24.04, containerd, Calico |
| Control plane | t3.medium, 2 vCPU, 4 GiB RAM, 30 GB root |
| Workers | 2 t3.micro, 2 vCPU, 1 GiB RAM, 15 GB root each |
| Run commands | On master with kubectl configured |
| Namespaces | lab09-core, lab09-limits, lab09-quota, lab09-hpa |

Clean previous lab workloads and check capacity. No cloud resources or public ports are needed. We teach Services separately in [Lab 11](../03-services-and-networking/Lab_11_Kubernetes_Services.md), so we demonstrate HPA using a bounded CPU load inside a tiny Pod rather than an external HTTP load generator. It demonstrates resource metrics, not how traffic is distributed. Never run unrestricted stress tests or change production quotas. If workers are under pressure, skip the optional load, then inspect instead.

~~~bash
kubectl get nodes -o wide
kubectl describe nodes
kubectl get pods -A -o wide
mkdir -p ~/lab09-resources
cd ~/lab09-resources
~~~

## 3. Resource management architecture

~~~text
Apply Pod/Deployment -> API server / admission
                             |
                   LimitRange defaults + checks
                   ResourceQuota budget checks
                             |
                  accepted Pod stored in etcd
                             |
                       scheduler chooses node
                   (requests + placement rules)
                             |
                       kubelet + containerd
                   enforce container resources
                             |
                  actual CPU and memory usage
~~~

Three distinct control points:
- Admission decides if an object can be created. It can reject before a Pod exists.
- Scheduler finds a node that fits the Pod's requested resources and placement restrictions.
- Linux runtime cgroups enforce resource controls when the container runs; usage changes over time.

### 3.1 Units and meaning

| Setting | Explanation | Sample |
|---|---|---|
| CPU request | Resource scheduling commitment and CPU shares under contention | 50m = 0.05 CPU |
| CPU limit | Runtime maximum CPU time (usually throttled if exceeded) | 100m = 0.1 CPU |
| Memory request | Scheduling commitment | 32Mi |
| Memory limit | Runtime memory boundary; excess may trigger OOM kill | 64Mi |
| Allocatable | Node resources available to Pods | Inspect actual node |
| Usage | Measured resource consumption | kubectl top when Metrics Server installed |

1000m = 1 CPU; 1Gi = 1024Mi. CPU limit does not terminate a process merely because it wants more CPU. Memory is not throttled the same way: the kernel can terminate a process under memory pressure or when it breaches the memory cgroup limit. An OOMKilled Pod may restart depending on restart policy. Limits are not generally the scheduler's placement budget; requests are. With regular containers, the scheduler adds container requests (init containers and overhead have additional rules). Node capacity/allocatable differ from actual usage.

Example: node allocatable 700Mi, existing requests 500Mi, headroom 200Mi. New Pod requests 64Mi/limit 128Mi: may fit. New Pod requests 256Mi: no fit, even when current actual usage is only 300Mi. Resource limits do not guarantee all Pods can consume their limits simultaneously.

## 4. Exercise 1 — Compare requests and limits and QoS

~~~bash
kubectl create ns lab09-core
~~~

Create qos.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed
  namespace: lab09-core
spec:
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 600"]
    resources:
      requests:
        cpu: 20m
        memory: 16Mi
      limits:
        cpu: 20m
        memory: 16Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: burstable
  namespace: lab09-core
spec:
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 600"]
    resources:
      requests:
        cpu: 10m
        memory: 8Mi
      limits:
        cpu: 50m
        memory: 32Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: best-effort
  namespace: lab09-core
spec:
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 600"]
~~~

~~~bash
kubectl apply -f qos.yaml
kubectl get pods -n lab09-core -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass,NODE:.spec.nodeName,PHASE:.status.phase'
kubectl describe pod guaranteed -n lab09-core
kubectl describe node WORKER_NODE_NAME
~~~

Replace WORKER_NODE_NAME with actual name. Expected classes Guaranteed, Burstable, BestEffort. Guaranteed requires all containers to have CPU and memory requests equal to respective limits; Burstable means at least one request or limit exists but not Guaranteed; BestEffort has no CPU/memory requests or limits (assuming no injected defaults). Kubernetes uses QoS when assessing node-pressure eviction; actual usage over requests, priority and pressure type also matter. Guaranteed is not immune to eviction/OOM. Do not create stress to demonstrate evictions.

~~~bash
kubectl delete -f qos.yaml
~~~

**Real use:** A predictable critical system may use tightly measured equal requests/limits; bursty app can use measured requests and headroom; unbounded BestEffort is generally unsuitable for shared critical clusters.

## 5. Exercise 2 — LimitRange: default and validate an individual container

A LimitRange operates inside a namespace. It can default container requests/limits and enforce minimums, maximums and ratios. It does not allocate extra node capacity or cap total team consumption.

~~~text
Team namespace
   incoming Pod without resources -> default requests + limits
   incoming Pod too large         -> admission rejects
   existing Pods                   -> not automatically rewritten
~~~

Create namespace and limits.yaml:
~~~bash
kubectl create ns lab09-limits
~~~
~~~yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-policy
  namespace: lab09-limits
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 20m
      memory: 16Mi
    default:
      cpu: 100m
      memory: 64Mi
    min:
      cpu: 5m
      memory: 8Mi
    max:
      cpu: 200m
      memory: 128Mi
~~~

- defaultRequest/default are applied to omitted fields during admission.
- min/max constrain the applicable object's resources; type Container applies per container; Pod and PersistentVolumeClaim are other types (storage later).
- A ratio rule maxLimitRequestRatio can cap how much bigger a limit is than request; omitted here.

~~~bash
kubectl apply -f limits.yaml
kubectl describe limitrange container-policy -n lab09-limits
kubectl run defaults-demo -n lab09-limits --image=busybox:1.37 --command -- sleep 600
kubectl get pod defaults-demo -n lab09-limits -o jsonpath='{.spec.containers[0].resources}'
echo
kubectl describe pod defaults-demo -n lab09-limits
~~~

Expected: request CPU 20m/memory 16Mi, limits 100m/64Mi. Although Pod command did not specify resources, admission injected them. A LimitRange does not retroactively update existing Pods.

### Test forbidden allocation (no actual load)

Create limit-invalid.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-large-limit
  namespace: lab09-limits
spec:
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 600"]
    resources:
      requests:
        cpu: 50m
        memory: 16Mi
      limits:
        cpu: 300m
        memory: 64Mi
~~~

~~~bash
kubectl apply -f limit-invalid.yaml
kubectl get pods -n lab09-limits
~~~

Expected Forbidden (CPU max 200m); no too-large-limit Pod exists. Change limits.cpu from 300m to 100m, apply again and observe. Delete sample Pods.
~~~bash
nano limit-invalid.yaml
kubectl apply -f limit-invalid.yaml
kubectl get pods -n lab09-limits
kubectl delete pod defaults-demo too-large-limit -n lab09-limits
~~~

**Real-world example:** provide safe defaults to hundreds of application developers who omit resources, and reject unreasonably large per-container configurations. Use ResourceQuota to additionally control total demand.

## 6. Exercise 3 — ResourceQuota: total namespace budget

ResourceQuota limits aggregate allocations/object counts within one namespace, not actual usage samples. It does not reserve physical capacity; scheduler still needs a feasible node. Policies apply to new/updated resources, not eviction of existing Pods merely because a quota was reduced.

~~~text
Namespace budget: requests CPU=100m; memory=64Mi; active Pods=2
  Pod A requests 40m / 24Mi  -> used 40m / 24Mi
  Pod B requests 40m / 24Mi  -> used 80m / 48Mi
  Pod C requests 40m / 24Mi  -> 120m / 72Mi and third Pod
                               rejected at admission
~~~

Create quota.yaml:
~~~bash
kubectl create ns lab09-quota
~~~
~~~yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-budget
  namespace: lab09-quota
spec:
  hard:
    pods: "2"
    requests.cpu: "100m"
    requests.memory: "64Mi"
    limits.cpu: "200m"
    limits.memory: "128Mi"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: lab09-quota
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 40m
      memory: 24Mi
    default:
      cpu: 80m
      memory: 48Mi
~~~

The two policies cooperate: LimitRange injects missing settings, quota checks totals. If quota applies only to requests/limits, containers generally need explicit or default values. The pods hard limit counts non-terminal Pods; count/pods is a distinct object-count quota. Quotas can also control Deployments and other objects using syntax such as count/deployments.apps (not necessary here).

~~~bash
kubectl apply -f quota.yaml
kubectl describe quota team-budget -n lab09-quota
kubectl run team-a -n lab09-quota --image=busybox:1.37 --command -- sleep 600
kubectl run team-b -n lab09-quota --image=busybox:1.37 --command -- sleep 600
kubectl get pods -n lab09-quota
kubectl describe quota team-budget -n lab09-quota
kubectl run team-c -n lab09-quota --image=busybox:1.37 --command -- sleep 600
~~~

Expected third Pod rejected. Used totals CPU 80m/memory 48Mi, limits 160m/96Mi, Pods 2. Actual Pod status may vary; quota usage is asynchronous. Delete team-a, allow quota status to update, and retry team-c:
~~~bash
kubectl delete pod team-a -n lab09-quota
kubectl describe quota team-budget -n lab09-quota
kubectl run team-c -n lab09-quota --image=busybox:1.37 --command -- sleep 600
kubectl get pods -n lab09-quota
kubectl delete pod team-b team-c -n lab09-quota
~~~

### Test a Deployment which exceeds quota

~~~bash
kubectl create deployment quota-web -n lab09-quota --image=nginx:stable-alpine --replicas=3
kubectl get deployments,rs,pods -n lab09-quota
kubectl describe rs -n lab09-quota -l app=quota-web
kubectl get events -n lab09-quota --sort-by=.lastTimestamp
~~~

Deployment creation can succeed; ReplicaSet repeatedly tries to create Pods but quota blocks excess. Expected desired 3, only 2 created if capacity allows, FailedCreate in ReplicaSet events. Fix desired count to two (or correct budget with administrator approval):
~~~bash
kubectl scale deploy quota-web -n lab09-quota --replicas=2
kubectl rollout status deploy/quota-web -n lab09-quota --timeout=120s
kubectl delete deploy quota-web -n lab09-quota
~~~

If NGINX cannot fit a 48Mi limit, inspect logs and use harmless BusyBox Deployment instead; quota demonstration should never create high load. 

### Compare three failure points

| Symptom | Control point | Evidence |
|---|---|---|
| Forbidden, object not created | LimitRange/ResourceQuota/admission | kubectl apply output; describe policy |
| Pod exists, Pending, NODE empty | Scheduler | describe Pod FailedScheduling |
| Assigned Pod restarts or OOMKilled | Runtime/health | describe, logs --previous, status |

Do not remove quota to solve all problems. Adjust the intended policy only with permission. Delete isolated namespaces after exercise or during final cleanup.

## 7. Exercise 4 — Install and understand Metrics Server

> **Related lab:** For kube-system and kubelet components review [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md). This uses the official manifest; Helm knowledge is not required.

### Why do we need it?

The kubelet collects resource statistics from the container runtime and cgroups. Metrics Server periodically fetches resource metrics from kubelets and makes them available through Kubernetes' aggregated Resource Metrics API. The API server forwards requests to Metrics Server; kubectl top and resource-based HPA use that API.

~~~text
Worker1 kubelet ---- CPU + memory ---+
Worker2 kubelet ---- CPU + memory ---+--> Metrics Server
Master kubelet ----- CPU + memory ---+       |
                                    metrics.k8s.io/v1beta1
                                            |
                                    kube-apiserver
                                      /           \
                                 kubectl top      HPA controller
~~~

Metrics Server provides recent CPU usage and memory working set, not historical monitoring, logs or alerting. Prometheus/Grafana are introduced in [Lab 22](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md). Kube-state-metrics exposes object state (e.g., desired replicas), whereas Metrics Server measures resource usage. Installing Prometheus does not automatically provide metrics.k8s.io.

### Step 1 — Check before installing

~~~bash
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
~~~

If available, use existing installation and skip installation/cleanup operations. If APIService exists but unhealthy, investigate rather than install a second Metrics Server. If NotFound or Metrics API not available, continue. Check master has sufficient allocatable memory for official upstream request 200Mi and CPU 100m (plus system workload needs). Do not reduce requests indiscriminately or install if MemoryPressure.

### Step 2 — Download a pinned compatible manifest

Upstream compatibility matrix lists 0.9.x for Kubernetes 1.34+, 0.8.x for 1.31+. At the writing date, v0.9.2 is a listed stable release supporting v1.35. Verify official release and compatibility when repeating on another cluster. We use official YAML directly because Helm is covered in [Lab 14](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md).

~~~bash
MS_VERSION=v0.9.2
curl -fL "https://github.com/kubernetes-sigs/metrics-server/releases/download/$MS_VERSION/components.yaml" -o metrics-components.yaml
less metrics-components.yaml
~~~

curl -fL follows redirects and reports HTTP errors. Keep the original manifest for cleanup. It contains Deployment, internal Service, ServiceAccount, RBAC and APIService (these other object types are explored in later labs). There is no Internet-facing port. Aggregation and kubelet authentication/authorization must work.

### Step 3 — Adapt placement before installation

~~~bash
cp metrics-components.yaml metrics-lab.yaml
nano metrics-lab.yaml
~~~

Locate Deployment named metrics-server, then spec.template.spec. Keep the existing linux nodeSelector; add the control-plane label to it and a precise toleration. Do not add duplicate YAML keys or remove upstream args, existing security configuration, resource requests, probes or other objects. This is an illustrative excerpt to merge into the Deployment, not a complete manifest.

~~~yaml
      nodeSelector:
        kubernetes.io/os: linux
        node-role.kubernetes.io/control-plane: ""
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
~~~

Check actual control-plane label and taint using kubectl get nodes --show-labels and kubectl describe node MASTER_NAME. On kubeadm default label value is empty string; if actual value differs adapt. Merge the toleration into existing list if present. Retain official default requests (often 100m CPU/200Mi memory). A limit is not required for the upstream release; monitor actual usage, don't arbitrarily cap below needed memory. Official installation has system-cluster-critical priority; ensure headroom, never install during pressure. Do not change master taint.

~~~bash
kubectl apply --dry-run=server -f metrics-lab.yaml
kubectl apply -f metrics-lab.yaml
kubectl get deployment,pods -n kube-system -l k8s-app=metrics-server -o wide
kubectl rollout status deploy/metrics-server -n kube-system --timeout=180s
kubectl get apiservice v1beta1.metrics.k8s.io
~~~

If selector output is empty inspect names in actual YAML; labels may vary. Expect metrics-server Ready on master and APIService Available=True after collection time. If rollout times out inspect events and logs before continuing.

### Step 4 — Diagnose kubelet TLS only if required

~~~bash
kubectl logs deployment/metrics-server -n kube-system --tail=60
kubectl describe apiservice v1beta1.metrics.k8s.io
kubectl get pods -n kube-system -o wide
~~~

Kubelet HTTPS serving certificates must be trusted and have address SAN matching selected node address. On some kubeadm training clusters they are self-signed or lack an IP SAN; logs may show x509. Preferred production solution is properly signed serving certificates (with vetted CSR approver/process) and correct CA/addresses. Do not bypass validation if other errors such as timeout, RBAC, node status or DNS are responsible.

**Disposable private classroom only, instructor-approved:** if specific x509 error persists, edit metrics-lab.yaml Deployment args and append one item, preserving all existing arguments:
~~~yaml
        - --kubelet-insecure-tls
~~~
Apply again:
~~~bash
kubectl apply -f metrics-lab.yaml
kubectl rollout status deploy/metrics-server -n kube-system --timeout=180s
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl logs deployment/metrics-server -n kube-system --tail=30
~~~

This flag skips verification of kubelet's server certificate; it does not turn off kubelet authorization, but lowers protection against impersonation. Do not use in production or expose port 10250 publicly. Remove this flag once trusted certs are configured. Distinguish TLS from API server to metrics-server (aggregated APIService) versus metrics-server to kubelet. Don't make cluster-wide security changes merely for a lab.

## 8. Exercise 5 — Read CPU and memory metrics

~~~bash
kubectl top nodes
kubectl top pods -A
kubectl top pods -n kube-system --containers
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes
kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods
~~~

Allow several collection intervals. Example illustrative node output:
~~~text
NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
master     220m         11%      1700Mi          45%
worker1    70m          3%       640Mi           70%
worker2    50m          2%       580Mi           64%
~~~
Actual numbers vary. CPU 220m is usage equivalent to 0.22 CPU averaged over a measurement window; memory is recent working set. Node percentage normally uses allocatable; check kubectl top node --help for show-capacity option. kubectl top isn't exact instantaneous Linux top and does not provide historical series. Requests and limits are configuration, not these metrics.

Compare:
~~~bash
kubectl describe node ACTUAL_WORKER_NAME
kubectl top node ACTUAL_WORKER_NAME
~~~
The first shows allocatable and total requested resources; the second shows actual observed usage. If actual usage is low but reservations are high, large new Pods can still be Pending. If kubectl top fails, check APIService availability, metrics-server logs, kubelet reachability and trusted certificates. Do not continue load exercise until metrics work.

## 9. Horizontal Pod Autoscaler — architecture and math

HPA is a Kubernetes API object. A controller in kube-controller-manager periodically queries the chosen metric and reads scale target status, then adjusts desired replicas through the target's scale subresource. Deployment/ReplicaSet controllers create/delete Pods; Scheduler selects eligible nodes. HPA does not create EC2 nodes, repair image errors, or guarantee Pods fit.

~~~text
Actual CPU -> kubelet -> Metrics Server -> Resource Metrics API
                                                   |
                                    HPA controller compares target
                                                   |
                                        Deployment desired replicas
                                                   |
                                           ReplicaSet controller
                                                   |
                                       Scheduler -> worker Pods
~~~

| Scaling kind | Changes | Example |
|---|---|---|
| Horizontal | Number of Pod replicas | 1 -> 2 Pods |
| Vertical | CPU/memory requests or allocations per Pod | 50m -> 200m |
| Cluster/node | Number of worker nodes | 2 -> 3 machines |

Basic HPA formula (simplified, before missing metrics/readiness, tolerance, policy and min/max constraints):

~~~text
desired replicas = ceil(current replicas * current metric / target metric)

Example 1: one replica, CPU utilization 160%, target 50%
ceil(1 * 160/50) = 4 -> maxReplicas 2 clamps to 2.

Example 2: two replicas, average 25%, target 50%
ceil(2 * 25/50) = 1 -> minReplicas 1.

Example 3: two replicas, utilization 52%, target 50%
ratio 1.04, within default ~10% tolerance -> normally no action.
~~~

CPU utilization for Resource target type Utilization is relative to CPU **request**, not limit or EC2 capacity. With 50m request and measured 75m usage, utilization 150%; this does not mean node CPU >100%. When replicas have unequal requests, aggregate utilization accounts for requests, not simply treating each Pod percent equally. Target 50% of 50m means roughly 25m per Pod. If relevant containers omit CPU requests, utilization may be undefined. Raw AverageValue target (e.g. 25m) uses usage instead of percentage; external/custom metrics require adapters and are outside this lab.

The actual HPA controller considers no/missing metrics, not-yet-ready Pods, tolerance, scale policies and stabilization windows. Default controller sync is commonly 15 seconds; metrics are sampled separately, so not instant. Default downscale stabilization is generally five minutes; classroom example uses 60 seconds to aid observation. A maxReplicas bound is not resource capacity: quota, placement, and actual cluster may block creation/scheduling.

## 10. Exercise 6 — Build a bounded HPA without Services

> **Related lab:** Revisit Deployment replicas in [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md). For a real network endpoint see [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md); no Service is needed for this demonstration.

This synthetic sample is deliberately small; not a real web app. We create a lightweight BusyBox Pod that sleeps, with a limited CPU allowance. Then an instructor-approved, time-limited CPU loop inside one Pod demonstrates measurement and scaling. It never stresses the entire node and does not require a service. Skip load when workers are pressured.

~~~bash
kubectl create ns lab09-hpa
kubectl top nodes
kubectl describe nodes
~~~

Create hpa-workload.yaml:
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
  namespace: lab09-hpa
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hpa-demo
  template:
    metadata:
      labels:
        app: hpa-demo
    spec:
      containers:
      - name: demo
        image: busybox:1.37
        command: ["sh", "-c", "sleep 3600"]
        resources:
          requests:
            cpu: 50m
            memory: 16Mi
          limits:
            cpu: 100m
            memory: 32Mi
~~~

~~~bash
kubectl apply -f hpa-workload.yaml
kubectl rollout status deployment/hpa-demo -n lab09-hpa --timeout=120s
kubectl get pods -n lab09-hpa -o wide
kubectl top pods -n lab09-hpa
~~~

At idle, CPU typically low. CPU limit 100m bounds long-running CPU use around one tenth of a core. Do not remove limit or use many processes. Confirm both workers have spare resources for max two Pods.

Create hpa.yaml:
~~~yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
  namespace: lab09-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo
  minReplicas: 1
  maxReplicas: 2
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
~~~

Fields: scaleTargetRef tells controller which scalable object. autoscaling/v2 supports multiple metrics and configurable behavior. min/max bounds protect against unbounded change. The classroom 60s downscale window prevents immediate oscillation; production needs workload-specific tuning (default ~300s). The API object does not run another Pod.

~~~bash
kubectl apply --dry-run=server -f hpa.yaml
kubectl apply -f hpa.yaml
kubectl get hpa -n lab09-hpa
kubectl describe hpa hpa-demo -n lab09-hpa
kubectl top pods -n lab09-hpa
~~~
Wait for TARGETS to show numeric CPU. If unknown, diagnose Metrics Server and CPU request first. Expected 1/1 replica idle.

### Exercise 7 — Bounded load and observe scale up/down

Terminal A (master): watch:
~~~bash
kubectl get hpa -n lab09-hpa -w
~~~
Terminal B (same master): verify image timeout command exists:
~~~bash
kubectl exec -n lab09-hpa deployment/hpa-demo -- timeout --help
~~~
Wait until first Pod Ready for several metrics intervals. If timeout available and instructor approves, run ONE bounded CPU workload, 180 seconds maximum:
~~~bash
kubectl exec -n lab09-hpa deployment/hpa-demo -- timeout 180 sh -c 'while :; do :; done'
~~~
The Pod's 100m CPU limit constrains the loop to a small fraction of node CPU. BusyBox timeout terminates the loop after duration; exit nonzero/terminated is expected. Do not run in multiple Pods or increase duration/limit. If load must be stopped earlier and exec interruption is insufficient, delete only this lab Deployment (which removes the busy Pod) and HPA, then recreate them from the manifests once safe. If container lacks timeout, skip this exercise rather than run unbounded loop.

Terminal C:
~~~bash
kubectl top pods -n lab09-hpa
kubectl get deploy,pods,hpa -n lab09-hpa -o wide
kubectl describe hpa hpa-demo -n lab09-hpa
~~~

Expected CPU usage rises relative to 50m request; first Pod may approach 100m usage (200%). HPA may scale to 2. New Pod is idle, so average can drop; shortly after load ends both become idle. CPU samples, readiness and shared VM resources affect timing, so scale-up is not guaranteed. Keep watch for several minutes. If scaling occurs, allow load finish and stabilization window plus collection time; replicas should return to 1 when metrics permit.

Stop watch with Ctrl+C; it only stops kubectl watch, not load in another terminal. Confirm no active load:
~~~bash
kubectl top pods -n lab09-hpa
kubectl get hpa,deploy,pods -n lab09-hpa
kubectl describe hpa hpa-demo -n lab09-hpa
~~~

Observe conditions AbleToScale, ScalingActive, ScalingLimited and Events. ScalingLimited=True may simply mean maxReplicas bound reached, not an error. Do not manually scale target while HPA is managing it. Applying original manifest with spec.replicas while HPA manages can override scale transiently; in production ownership of replicas should be handed to HPA.

### Real use case and alternatives

A web frontend behind a Service ([Lab 11](../03-services-and-networking/Lab_11_Kubernetes_Services.md)) typically receives traffic distributed to replicas. HPA scales application replicas based on CPU; workload must handle parallelism and readiness. Synthetic loop here shows control logic, not realistic throughput. A queue worker may need queue length via custom/external metric (adapter needed). Memory HPA may not scale down if memory stays high; CPU can be better demand signal for CPU-bound apps. Use metrics tied to application goals, not just arbitrary percentages.

## 11. Exercise 8 — HPA failure and recovery (safe)

Without load, create a different Deployment without CPU requests and an HPA, in lab09-hpa. If namespace has default policies from another lab, verify actual spec.

~~~bash
kubectl create deployment no-request -n lab09-hpa --image=nginx:stable-alpine --replicas=1
kubectl get deployment no-request -n lab09-hpa -o yaml
~~~

Create missing-request-hpa.yaml:
~~~yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: no-request
  namespace: lab09-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: no-request
  minReplicas: 1
  maxReplicas: 2
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
~~~

~~~bash
kubectl apply -f missing-request-hpa.yaml
kubectl get hpa -n lab09-hpa
kubectl describe hpa no-request -n lab09-hpa
~~~

Wait for collection. Expected utilization unknown / FailedGetResourceMetric with missing request. If an admission policy injected CPU requests, this failure won't occur; inspect before drawing conclusion. This tiny idle Pod has no CPU limits only for demonstrating a missing request; never load it. Fix by setting requests and limits:
~~~bash
kubectl set resources deployment/no-request -n lab09-hpa --requests=cpu=50m,memory=16Mi --limits=cpu=100m,memory=64Mi
kubectl rollout status deploy/no-request -n lab09-hpa --timeout=120s
kubectl get hpa -n lab09-hpa
kubectl describe hpa no-request -n lab09-hpa
kubectl delete hpa no-request -n lab09-hpa
kubectl delete deployment no-request -n lab09-hpa
~~~

If current usage unexpectedly high or replica creation blocked, inspect and clean. No need to deliberately fail shared Metrics Server. If using version-supported imperative options, check kubectl autoscale --help; YAML with autoscaling/v2 is preferred for predictable exam tasks.

## 12. VPA and Cluster Autoscaler (conceptual)

- **Vertical Pod Autoscaler (VPA):** separate add-on that recommends/adjusts requests for workload. Depending on update mode, it can recreate Pods or update resources in place when supported. It needs its own components and policies. Observe recommendations first. Using HPA on CPU utilization together with VPA changing the same CPU request can interfere with each other's control loops; design carefully.
- **Cluster Autoscaler:** detects unschedulable Pods and scales supported node groups, and can remove underused nodes after constraints are considered. Standalone EC2 machines do not automatically constitute an autoscaled node group. Implementing AWS node scaling requires IAM, supported integration, group configuration and cost approval. We do not install it here.
- **Alternatives:** KEDA can use event-driven queues and custom external metrics. Managed Kubernetes services often offer autoscaling integrations. Decide based on traffic, resource usage, latency, capacity and budget.

~~~text
Demand increases -> HPA asks for more Pods -> scheduler fits on nodes
                                              |
                                              +-- no feasible capacity
                                                  -> Pending
                                                  -> supported Cluster Autoscaler
                                                     may add nodes
VPA separately tunes resource requests, not replica count.
~~~

## 13. Troubleshooting decision guide

~~~text
HPA shows unknown
  -> kubectl top works? no -> APIService, Metrics Server logs, kubelet TLS/connectivity
  -> yes -> CPU requests on all relevant containers? target exists? readiness?
HPA recommends replicas but no new Pods
  -> describe HPA, Deployment, ReplicaSet -> quota / admission failure?
Pods exist Pending
  -> describe Pod -> scheduler resource/placement issue
Pods running but CPU remains high
  -> maxReplicas / target / CPU limit / actual bottleneck
Scale down delayed
  -> stabilization, missing metrics, readiness, tolerance and minReplicas
~~~

~~~bash
kubectl get hpa -A
kubectl describe hpa hpa-demo -n lab09-hpa
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl logs deploy/metrics-server -n kube-system --tail=50
kubectl get events -n lab09-hpa --sort-by=.lastTimestamp
kubectl get deploy,rs,pods -n lab09-hpa -o wide
kubectl describe quota -n lab09-quota
kubectl describe limitrange -n lab09-limits
kubectl top pods -n lab09-hpa --containers
kubectl explain hpa.spec.metrics.resource.target
~~~

| Symptom | Evidence | Fix |
|---|---|---|
| Quota exceeded | Forbidden + quota used/hard | Remove unused allocations or adjust policy with approval |
| LimitRange rejects Pod | Forbidden maximum/minimum/default conflict | Correct resource manifest |
| Insufficient memory | Pod events, allocatable/requests | Right-size or obtain capacity |
| APIService unavailable | describe APIService and logs | Resolve internal network, kubelet certificates, auth, Pod readiness |
| HPA unknown | FailedGetResourceMetric, missing request | Add correct request, wait for metrics |
| Scale limited | HPA condition + bounds | Evaluate safe bounds; don't increase without capacity |
| CPU throttled | CPU consumption near limit | Right-size after measuring; don't remove limit blindly |
| OOMKilled | Container lastState terminated reason | Diagnose memory usage and limits; not a scheduler issue |
| Scale down slow | describe HPA and behavior | Wait through stabilization; no manual conflicting scale |
| Extra Pods Pending | FailedScheduling despite desired replicas | Inspect quota, requests, taints, affinity; HPA doesn't add nodes |

## 14. Integrated real-world scenario

An internal analytics team has two worker nodes shared with a critical customer API. Define policies that default requests, prevent one container asking excessive resources, and limit total namespace allocations. Decide how to measure actual usage and adjust requests. Create a modest HPA (1–2 replicas), explain what happens if maxReplicas exceeds quota, and why more replicas may stay Pending. In production test load with application-level latency/throughput metrics; avoid treating CPU as the only performance indicator.

## 15. Independent CKA-style practice (50 marks)

| Task | Requirement | Marks |
|---|---|---:|
| 1 | Create three small Pods with QoS classes Guaranteed/Burstable/BestEffort and prove classification | 6 |
| 2 | Configure namespace LimitRange defaults/min/max; create bare Pod and verify injected resources | 7 |
| 3 | Reject a Pod exceeding max CPU; explain difference from Pending | 5 |
| 4 | Create quota for two Pods and total request/limit budget; demonstrate third rejected | 8 |
| 5 | Inspect Metrics API, top nodes and per-container usage | 6 |
| 6 | Create HPA for one Deployment min 1/max 2,target CPU 50%; calculate desired replica examples | 8 |
| 7 | Explain unknown metric and diagnose missing request safely; fix | 6 |
| 8 | Compare HPA/VPA/node scaling and troubleshoot quota preventing scale | 4 |

Use dedicated lab namespaces and small resources; clean each task. Original training exercises, not exam questions. Verification: describe LimitRange/Quota, inspect .status.qosClass/.spec.containers[].resources, kubectl top, describe HPA conditions and Deployment/ReplicaSet events. No need for real uncontrolled load. Score partial for correct manifest and reasoning if capacity prevents safe execution.

## 16. Knowledge check and answers

1. CPU request 100m, current usage 150m: utilization? **150%** of request.
2. Does CPU limit kill a process for CPU overuse? Usually runtime throttles; memory over limit may cause OOM kill.
3. LimitRange vs quota? Per-object defaults/constraints vs whole namespace aggregate limits.
4. Why does ResourceQuota not reserve node resources? It enforces admission/accounting, scheduler still finds eligible capacity.
5. Can three requested replicas exceed two-Pod quota? Deployment may exist, controller fails to create third Pod.
6. What provides kubectl top? Resource Metrics API, served by a component such as Metrics Server.
7. Does HPA install Metrics Server? No; resource-based HPA needs resource metrics available.
8. Two Pods at current utilization 80%, target 50%, max 3: simplified ceil(2*80/50)=4, bound to 3; controller adjustments may affect actual outcome.
9. Why wait after load ends? Downscale stabilization avoids oscillation.
10. Why might HPA show unknown CPU? Missing request, unavailable/missing metrics, target/Pod readiness issues.
11. What if HPA wants replicas but scheduler cannot fit them? Pods Pending; adjust resources/placement or capacity appropriately, not blind max increase.
12. Why use separate trusted kubelet certificates? Metrics requests use HTTPS; verifying peer identity reduces impersonation risk.
13. Does Prometheus substitute for Metrics Server automatically? No.
14. Does HPA scale DaemonSets? No; DaemonSet membership follows eligible nodes rather than a scale subresource with replica count.

## 17. Cleanup

Stop watches and ensure bounded CPU loop ended. Delete isolated namespaces:
~~~bash
kubectl delete hpa hpa-demo -n lab09-hpa --ignore-not-found
kubectl delete namespace lab09-core lab09-limits lab09-quota lab09-hpa
kubectl get nodes
kubectl get pods -A
~~~

If installed here solely for this training cluster, decide whether to retain Metrics Server for future CKA exercises. It is useful for later diagnostics but uses resources. Only if instructor explicitly chooses removal and no other workloads need the Metrics API:
~~~bash
kubectl delete -f metrics-lab.yaml
~~~
Skip deletion if it was preexisting. Never delete kube-system or unrelated components. Remove insecure TLS flag if keeping instance and trusted certificates have been configured. Preserve YAML examples. [Lab 10](Lab_10_ConfigMaps_and_Secrets.md) introduces ConfigMaps and Secrets.

## 18. Official references

Version checks for v1.35 on 31 December 2026. Select compatible supported stable releases when cluster upgrades.
- https://v1-35.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-qos/
- https://v1-35.docs.kubernetes.io/docs/concepts/policy/limit-range/
- https://v1-35.docs.kubernetes.io/docs/concepts/policy/resource-quotas/
- https://github.com/kubernetes-sigs/metrics-server
- https://github.com/kubernetes-sigs/metrics-server/releases/tag/v0.9.2
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
- https://v1-35.docs.kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
- https://github.com/kubernetes/autoscaler

