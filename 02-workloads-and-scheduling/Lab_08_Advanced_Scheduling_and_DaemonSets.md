# Lab 08 — Advanced Pod Scheduling and DaemonSets

**CKA learning library | Kubernetes v1.35 | Beginner to intermediate**

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md) — Pod labels and resource requests.
- [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) — Deployment reconciliation.

**Related topics / optional prerequisites:**

- [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md) — Resource quotas and autoscaling.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — PV node affinity.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Drain and eviction.
- [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) — Failure domains.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Pending Pods.

[Back to the lab library](../README.md)

## 1. What you will learn

In [Lab 06](Lab_06_Working_with_Kubernetes_Pods.md) we learned how to create Pods and set their resource requests and limits. In [Lab 07](Lab_07_ReplicaSets_and_Deployments.md) we learned how ReplicaSets and Deployments maintain the desired number of Pods. Now we will learn how Kubernetes decides **where** those Pods should run and how we can influence that decision.

Imagine a retail company running checkout, product search, and background reporting applications on a shared cluster. Putting every replica of checkout on one node creates a single point of failure. Reporting may need a dedicated group of machines. Node-level logging agents must run on every eligible node. Kubernetes offers different placement mechanisms for each requirement.

By the end, you should be able to:

- Trace a Pod from creation through scheduling and startup.
- Inspect node capacity, allocatable resources, requests, conditions, labels and taints.
- Demonstrate manual placement, node selectors and required/preferred node affinity.
- Use taints and tolerations to isolate a workload group.
- Co-locate related Pods with Pod affinity and separate replicas with anti-affinity.
- Balance replicas across failure domains using topology spread constraints.
- Understand priority, preemption and eviction without disrupting the training cluster.
- Deploy and manage DaemonSets, including inspection of actual cluster agents.
- Diagnose a Pending Pod and choose the correct scheduling mechanism for a real scenario.

**CKA connection:** workload scheduling and Pod admission are part of the official exam competencies; understanding controllers and diagnosing scheduling failures also prepares you for troubleshooting. Priority and topology spread enrich the underlying concepts. All practice problems in this guide are original, not actual exam questions.

## 2. Environment, prerequisites and safety

| Component | Our training environment |
|---|---|
| Kubernetes | kubeadm v1.35 |
| Operating system | Ubuntu 24.04 LTS |
| Container runtime | containerd |
| CNI | Calico |
| Control plane | 1 EC2 t3.medium (2 vCPU, 4 GiB RAM, 30 GB root disk) |
| Workers | 2 EC2 t3.micro (2 vCPU, 1 GiB RAM, 15 GB root disk each) |
| Region | us-east-1 |
| Workload namespace | lab08 |
| Command location | Control-plane SSH terminal with working kubectl |

We will perform the exercises sequentially and remove temporary objects between them. All workloads have small requests and memory limits. Do not remove the control-plane taint or change existing system labels. Node labels and taints are cluster-scoped: on a shared cluster, perform mutation exercises only on instructor-approved workers and ensure other participants are not using those nodes. Never evict another workload for a classroom demonstration. No new EC2 machines or public ports are needed.

## 3. Architecture — how a Pod reaches a node

~~~text
User creates Deployment/POD (kubectl apply)
                      |
                      v
                kube-apiserver <----> etcd (stores desired state)
                      |
        Deployment controller / ReplicaSet controller
        create Pods only if a controller was requested
                      |
                      v
           Unscheduled Pod (spec.nodeName is empty)
                      |
                      v
              kube-scheduler watches API
                      |
            +---------+----------+
            | FILTER eligible    |
            | nodes (hard rules) |
            +---------+----------+
                      |
            +---------v----------+
            | SCORE eligible      |
            | nodes (preferences) |
            +---------+----------+
                      |
                 choose node
                      |
                      v
               Bind via API server
                      |
                 spec.nodeName set
                      |
         +------------+-------------+
         |                          |
       worker1                    worker2
     kubelet watches           kubelet watches
         |                          |
      containerd                 containerd
         |                          |
       starts Pod if assigned to this node
~~~

The API server is the entry point and validates requests. The scheduler watches unscheduled Pods and selects an eligible node. It does not directly start a container. Once a Pod is bound, the kubelet on the selected node interacts with containerd to start its containers; the CNI configures Pod networking. The controllers reconcile desired state: a standalone Pod is not recreated by a Deployment if deleted, but Pods managed by a ReplicaSet are replaced.

### 3.1 Filtering vs scoring

The scheduler considers multiple criteria. This diagram is a simplified model; actual scoring uses configured Kubernetes scheduler plugins.

~~~text
Incoming Pod wants:
  100m CPU, 128Mi memory, pool=fast, no special tolerations

                Control plane       Worker1          Worker2
                ------------        -------          -------
Taint            NoSchedule          none             none
Label pool       not set             fast             general
Available req.   ample               enough           enough
Filter result    X                   PASS             X
                                      |
                               score candidates
                                      |
                                 worker1 wins
~~~

If both workers pass filtering, the scheduler scores them using preferences, resource allocation and other plugins. A preferred rule is not a guarantee. If no node is feasible, the Pod remains Pending and the scheduler retries after changes or backoff. Kubernetes does not automatically move already-running Pods just because another node becomes preferable.

### 3.2 Capacity vs allocatable vs current resource use

| Term | Meaning |
|---|---|
| Capacity | Total resource available to the node according to Kubernetes |
| Allocatable | Resource Kubernetes makes available for Pods after system reservations/eviction thresholds |
| Requested resources | Resource commitments made to scheduled Pods |
| Actual usage | What workloads currently consume; different from requests |
| Limit | Runtime constraint on a container, not the normal CPU/memory placement budget |
| Condition | Node state, e.g. Ready, MemoryPressure, DiskPressure |

Example numbers (illustrative; inspect your nodes):

~~~text
Worker with 1 GiB physical memory
  Allocatable memory:         750 Mi
  Already requested by Pods: 500 Mi
  Request headroom:           250 Mi

Pod requests 128 Mi -> may fit (if other rules pass)
Pod requests 400 Mi -> cannot fit on this node
~~~

Do not assume CPU/memory actually free from the EC2 instance size. Requests are used for scheduling; limits may be overcommitted and usage may be lower or higher than requests. A container can be throttled at its CPU limit or terminated when memory exceeds its limit; these are execution-time behaviors, not the same as FailedScheduling. Some other constraints, such as Pod count, persistent storage topology or node health, can also affect placement. We will cover storage in [Lab 17](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) and resource quotas/Autoscaling in [Lab 09](Lab_09_Resource_Management_and_Autoscaling.md).

## 4. Exercise 1 — Inspect the cluster and prepare labels

### Step 1: Inspect existing state

~~~bash
kubectl get nodes -o wide
kubectl describe nodes
kubectl get pods -A -o wide
kubectl get nodes -L kubernetes.io/hostname,topology.kubernetes.io/zone
kubectl get pods -n kube-system -o wide
~~~

| Command | What to observe |
|---|---|
| kubectl get nodes -o wide | Status, Kubernetes version, internal IP and actual node name |
| kubectl describe nodes | Labels, taints, conditions, allocatable resources, allocated requests and events |
| kubectl get pods -A -o wide | Node placement of current application and system Pods |
| kubectl get nodes -L ... | Selected label values as extra columns |
| kubectl get pods -n kube-system | Scheduler, kubelet-managed control-plane Pods, networking and DNS Pods |

The node named master (or your actual control-plane hostname) normally carries node-role.kubernetes.io/control-plane:NoSchedule. The kubeadm control plane is intentionally reserved from ordinary workloads. Do not delete that taint. The zone label may be absent on self-managed AWS nodes without cloud integration; our exercises use the hostname topology label, which should exist on every node.

### Step 2: Set variables in the master terminal

~~~bash
W1=REPLACE_WITH_ACTUAL_WORKER1_NODE_NAME
W2=REPLACE_WITH_ACTUAL_WORKER2_NODE_NAME
kubectl get node "$W1" "$W2" --show-labels
kubectl describe node "$W1"
kubectl describe node "$W2"
~~~

Replace placeholders with actual node names from kubectl get nodes. If a new terminal is opened, set the variables again. Both should be distinct Ready worker nodes with adequate memory. Do not assume AWS EC2 Name tag equals Kubernetes node name.

Before creating the namespace, confirm it is not already in use. Check both nodes' labels and taints for keys beginning with lab08.training.example/. If existing, stop and choose a different unique namespace/key prefix with the instructor rather than overwriting them.

~~~bash
mkdir -p ~/lab08-scheduling
cd ~/lab08-scheduling
kubectl create ns lab08
kubectl label node "$W1" lab08.training.example/pool=fast lab08.training.example/eligible=true
kubectl label node "$W2" lab08.training.example/pool=general lab08.training.example/eligible=true
kubectl get nodes -L lab08.training.example/pool,lab08.training.example/eligible
~~~

The prefix is a temporary custom label key chosen for this lab; it does not itself make the machine faster. The pool labels represent hypothetical hardware or workload groups. A label is just metadata; it does not repel Pods by itself. The eligible label lets us reliably select the two workers without altering master.

Expected example (hostnames vary):

~~~text
NAME       STATUS   ... POOL      ELIGIBLE
master     Ready    ... 
worker1    Ready    ... fast      true
worker2    Ready    ... general   true
~~~

### Step 3: Observe one unspecialized Pod

Create baseline.yaml with nano:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: baseline
  namespace: lab08
spec:
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f baseline.yaml
kubectl wait --for=condition=Ready pod/baseline -n lab08 --timeout=120s
kubectl get pod baseline -n lab08 -o wide
kubectl get pod baseline -n lab08 -o jsonpath='{.spec.nodeName}'
echo
kubectl describe pod baseline -n lab08
kubectl delete pod baseline -n lab08
~~~

Image is a lightweight NGINX stable-channel tag; digest-pin a tested image for production reproducibility. If image pull fails, inspect events rather than confuse the failure with scheduling. On a Ready cluster with resources, either worker is valid. In describe, see Scheduled event from default-scheduler. The .spec.nodeName is the selected node. A Pod assigned to a node can still be Pending while pulling images; check whether nodeName has been assigned.

## 5. Exercise 2 — Manual placement and nodeSelector

### What is nodeSelector?

A simple hard requirement: all specified node label key-value pairs must match. The scheduler still checks resource requests, taints and other eligibility rules.

~~~text
Pod spec.nodeSelector: pool=fast
          |
          +--> worker1 (pool=fast)     YES
          +--> worker2 (pool=general)  NO
          +--> master  (no pool)      NO
~~~

**Real-world use:** run image-processing workloads on nodes labeled with SSD storage. This label must reflect real hardware and resource requirements; merely adding a label does not install SSDs.

Create selector.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: select-worker
  namespace: lab08
spec:
  nodeSelector:
    lab08.training.example/pool: fast
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply --dry-run=server -f selector.yaml
kubectl apply -f selector.yaml
kubectl wait --for=condition=Ready pod/select-worker -n lab08 --timeout=120s
kubectl get pod select-worker -n lab08 -o wide
~~~

Expected: worker1. --dry-run=server asks the API server to validate the object without creating it; this does not prove that a suitable node exists.

### Compare direct nodeName

Create manual.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: manual-worker
  namespace: lab08
spec:
  nodeName: REPLACE_WITH_ACTUAL_WORKER2_NODE_NAME
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

Replace nodeName with the actual value of W2. This bypasses normal scheduler placement checks and binds the Pod to that node directly. Kubelet can still reject or fail to start it, and a NoExecute taint may evict it. Use only a Ready worker for this demonstration; do not bypass master restrictions.

~~~bash
kubectl apply -f manual.yaml
kubectl get pods -n lab08 -o wide
kubectl describe pod manual-worker -n lab08
kubectl delete pod select-worker manual-worker -n lab08
~~~

Expected: manual-worker assigned to worker2. Unlike the selector Pod, it does not require a scheduling event from default-scheduler. If worker2 disappears, the Pod is not automatically rebound. For general workloads prefer a Deployment with label-based scheduling instead.

### Observe a hard placement failure

Create invalid-selector.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-match
  namespace: lab08
spec:
  nodeSelector:
    lab08.training.example/pool: nonexistent
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f invalid-selector.yaml
kubectl get pod no-match -n lab08 -o wide
kubectl describe pod no-match -n lab08
kubectl get events -n lab08 --sort-by=.lastTimestamp
~~~

Expected: Pending, NODE column empty, events mentioning node affinity/selector not matched, possibly another reason for master. No actual resource workload runs. Fix by editing nonexistent to general, then deleting and recreating standalone Pod because the main Pod placement fields are normally immutable.

~~~bash
nano invalid-selector.yaml
kubectl delete pod no-match -n lab08
kubectl apply -f invalid-selector.yaml
kubectl wait --for=condition=Ready pod/no-match -n lab08 --timeout=120s
kubectl get pod no-match -n lab08 -o wide
kubectl delete pod no-match -n lab08
~~~

Result: Pod runs on worker2. Do not edit another node's label simply to satisfy an incorrect application manifest.

## 6. Exercise 3 — Taints and tolerations: reserve a node

### Concept

Node selector / affinity is an attraction rule on a Pod. A taint is a repulsion rule on a node; a toleration is permission defined on a Pod to pass that taint. The scheduler considers every applicable taint, not just one.

~~~text
                     worker1
           +----------------------------+
           | label: pool=fast           |
           | taint: reserved=true       |
           |        effect=NoSchedule   |
           +----------------------------+
                ^                 ^
                | allowed         X rejected
        Pod tolerates       Pod no toleration
        reserved=true       (ordinary app)
~~~

| Taint effect | New Pod with no matching toleration | Already running Pod with no matching toleration |
|---|---|---|
| NoSchedule | Not scheduled there | Not automatically evicted by this effect |
| PreferNoSchedule | Scheduler tries to avoid the node | Not automatically evicted |
| NoExecute | Not scheduled there | May be evicted; tolerationSeconds can allow temporary stay |

We use NoSchedule only. NoExecute could evict unrelated Pods and is not used on shared infrastructure.

**Real-world scenario:** special nodes host latency-sensitive payment processing. Normal workloads should avoid those nodes. Payment workloads tolerate the reservation and use a node selector (or node affinity) to require the appropriate pool. A toleration alone cannot enforce dedicated placement, nor is it a security boundary: RBAC/admission policies are needed to control who may set tolerations.

### Step 1: Start a Pod before applying taint

~~~bash
kubectl apply -f selector.yaml
kubectl wait --for=condition=Ready pod/select-worker -n lab08 --timeout=120s
kubectl get pod select-worker -n lab08 -o wide
kubectl describe node "$W1"
~~~

Ensure no other participants need to schedule new work on W1. Check no existing lab08.training.example/reserved taint. Add temporary taint:
~~~bash
kubectl taint node "$W1" lab08.training.example/reserved=true:NoSchedule
kubectl describe node "$W1" | grep -A 4 Taints
kubectl get pod select-worker -n lab08 -o wide
~~~

Expected: existing Pod remains Running. NoSchedule is not an eviction instruction. The ordinary system taints remain intact.

### Step 2: Attempt a new Pod without toleration

Create no-tolerance.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-tolerance
  namespace: lab08
spec:
  nodeSelector:
    lab08.training.example/pool: fast
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f no-tolerance.yaml
kubectl get pod no-tolerance -n lab08 -o wide
kubectl describe pod no-tolerance -n lab08
~~~

Expected: Pending with event mentioning untolerated taint. Worker2 does not match the selector; worker1 has the reservation. This is a good example of multiple filters working together.

### Step 3: Create an authorized workload

Create toleration.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: reserved-workload
  namespace: lab08
spec:
  nodeSelector:
    lab08.training.example/pool: fast
  tolerations:
  - key: lab08.training.example/reserved
    operator: Equal
    value: "true"
    effect: NoSchedule
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f toleration.yaml
kubectl wait --for=condition=Ready pod/reserved-workload -n lab08 --timeout=120s
kubectl get pods -n lab08 -o wide
kubectl describe pod reserved-workload -n lab08
~~~

Expected: reserved-workload and original select-worker on W1; no-tolerance unscheduled. If resources are tight, delete original select-worker before starting reserved-workload. Operator Equal requires matching key and value; Exists requires matching key but accepts any value (omit the value field). Effect can be specific; a toleration with no effect matches all effects for its match. Be precise instead of accepting broad privileged restrictions.

### Step 4: Restore the worker and observe retry

~~~bash
kubectl taint node "$W1" lab08.training.example/reserved=true:NoSchedule-
kubectl wait --for=condition=Ready pod/no-tolerance -n lab08 --timeout=120s
kubectl get pods -n lab08 -o wide
kubectl delete pod select-worker no-tolerance reserved-workload -n lab08
kubectl describe node "$W1" | grep -A 4 Taints
~~~

Removing only the custom taint allows the waiting Pod to become eligible without recreation. Trailing minus means remove the taint. If capacity is still insufficient, inspect events rather than force scheduling. Never remove kubeadm master taint or system taints.

## 7. Exercise 4 — Node affinity: flexible placement

### Concept

nodeSelector is exact AND matching. Node affinity supports expressions and priorities. Both select **node labels**. Soft preferences do not exclude otherwise eligible nodes.

| Rule | Meaning |
|---|---|
| requiredDuringSchedulingIgnoredDuringExecution | All matching conditions must be satisfied when scheduling |
| preferredDuringSchedulingIgnoredDuringExecution | Score higher when preference matches; not guaranteed |
| IgnoredDuringExecution | A change to node labels does not by itself evict a running Pod |

Within one nodeSelectorTerm, matchExpressions are AND. Multiple nodeSelectorTerms are OR. If a Pod specifies nodeSelector and node affinity, both hard requirements must hold. In node affinity, legal expression operators include In, NotIn, Exists, DoesNotExist, Gt and Lt (Gt/Lt use a single integer-string value). Label values are case-sensitive. Do not mistake node affinity for Pod affinity.

~~~text
Required: pool in [fast, general]
Preferred: pool=fast, weight=100

master      fails required
worker1     passes + receives preference
worker2     passes + no preference

Scheduler may choose worker1; worker2 remains valid.
~~~

**Real-world use:** a CPU-intensive batch workload requires Linux nodes but prefers high-performance instances when available; it can fall back to ordinary workers. Use a required rule only when a constraint really must hold.

### Step 1: Required affinity

Create required-affinity.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: require-general
  namespace: lab08
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: lab08.training.example/pool
            operator: In
            values:
            - general
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f required-affinity.yaml
kubectl wait --for=condition=Ready pod/require-general -n lab08 --timeout=120s
kubectl get pod require-general -n lab08 -o wide
~~~

Expected W2. This expresses the same hard requirement as nodeSelector general but can support more complex conditions.

### Step 2: Required plus preferred

Create preferred-affinity.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: prefer-fast
  namespace: lab08
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: lab08.training.example/pool
            operator: In
            values:
            - fast
            - general
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: lab08.training.example/pool
            operator: In
            values:
            - fast
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f preferred-affinity.yaml
kubectl wait --for=condition=Ready pod/prefer-fast -n lab08 --timeout=120s
kubectl get pods -n lab08 -o wide
kubectl describe pod prefer-fast -n lab08
~~~

Expected: either worker; preference makes W1 attractive, but weight is one part of overall scheduling score. Do not declare failure if it chooses W2. Weight 1–100 controls relative influence of that term, not a percentage or reserved CPU.

### Step 3: Prove the fallback

Only with instructor consent, use our temporary NoSchedule taint on W1 and recreate preferred Pod (its hard requirement covers both workers).

~~~bash
kubectl taint node "$W1" lab08.training.example/reserved=true:NoSchedule
kubectl delete pod prefer-fast -n lab08
kubectl apply -f preferred-affinity.yaml
kubectl wait --for=condition=Ready pod/prefer-fast -n lab08 --timeout=120s
kubectl get pod prefer-fast -n lab08 -o wide
kubectl taint node "$W1" lab08.training.example/reserved=true:NoSchedule-
kubectl delete pod prefer-fast require-general -n lab08
~~~

Expected W2. The hard rule allows general; taint prevents W1. If W2 cannot fit, Pod remains Pending. Removing taint does not move an existing running Pod back to W1. This shows hard filter overrides soft preference. Alternative safe test if tainting not permitted: temporarily change only our lab label fast to general with instructor approval; restore it immediately.

## 8. Exercise 5 — Pod affinity: keep related Pods close

### Concept

Pod affinity looks at **labels of other Pods**, not node labels. topologyKey indicates the node-label key used to define a domain. kubernetes.io/hostname means the same host; topology.kubernetes.io/zone means the same availability zone (only when labels actually exist). It does not directly route traffic, provide shared storage or ensure network access. Without explicit namespace fields, it matches Pods in the incoming Pod's namespace.

~~~text
Worker1                           Worker2
+-------------------+             +-------------------+
| cache (app=cache) |             |                   |
|       ^           |             |                   |
| client            |             |                   |
+-------------------+             +-------------------+
Client wants a Pod labeled app=cache in same hostname domain
~~~

**Real-world use:** a latency-sensitive compute component prefers to be near a local cache. Co-location trades latency against correlated failure risk; a hard affinity rule can block scheduling if the dependency is absent. In production, use soft affinity when availability is more important than co-location.

### Step 1: Create anchor Pod

Create cache.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache
  namespace: lab08
  labels:
    app: cache
spec:
  nodeSelector:
    lab08.training.example/pool: fast
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
~~~

~~~bash
kubectl apply -f cache.yaml
kubectl wait --for=condition=Ready pod/cache -n lab08 --timeout=120s
kubectl get pod cache -n lab08 -o wide --show-labels
~~~

Expected cache on W1. This is only a placement demonstration, not a genuine cache service.

### Step 2: Create a client with required Pod affinity

Create pod-affinity.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache-client
  namespace: lab08
  labels:
    app: cache-client
spec:
  nodeSelector:
    lab08.training.example/eligible: "true"
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: cache
        topologyKey: kubernetes.io/hostname
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
~~~

~~~bash
kubectl apply -f pod-affinity.yaml
kubectl wait --for=condition=Ready pod/cache-client -n lab08 --timeout=120s
kubectl get pods -n lab08 -o wide --show-labels
~~~

Expected both on same W1. The incoming client label differs from cache, so the rule genuinely depends on existing anchor. For a soft version, use preferredDuringSchedulingIgnoredDuringExecution with weight and podAffinityTerm containing labelSelector and topologyKey (see official docs).

### Step 3: What happens if cache disappears?

~~~bash
kubectl delete pod cache -n lab08
kubectl get pod cache-client -n lab08 -o wide
kubectl delete pod cache-client -n lab08
kubectl apply -f pod-affinity.yaml
kubectl get pods -n lab08 -o wide
kubectl describe pod cache-client -n lab08
~~~

First client remains Running after cache deletion due to IgnoredDuringExecution; new client usually stays Pending since no matching cache exists. Restore anchor:

~~~bash
kubectl apply -f cache.yaml
kubectl wait --for=condition=Ready pod/cache-client -n lab08 --timeout=120s
kubectl get pods -n lab08 -o wide
kubectl delete pod cache cache-client -n lab08
~~~

Expected scheduling succeeds when matching cache appears. Some scheduler affinity rules have special first-Pod behavior for a Pod that matches its own affinity selector; we avoid that by using different labels. In general, inter-Pod affinity can be expensive to evaluate in very large clusters; reserve for meaningful constraints.

## 9. Exercise 6 — Pod anti-affinity: keep replicas apart

### Why?

In [Lab 07](Lab_07_ReplicaSets_and_Deployments.md), a Deployment maintained two replicas. That alone guarantees neither distinct hosts nor availability across failures. Two replicas on the same node can both disappear if that node fails.

~~~text
Without hard anti-affinity      With hostname anti-affinity
worker1  [web] [web]            worker1  [web]
worker2  [empty]                worker2  [web]

Both replicas fail together      One host failure affects one replica
if worker1 is lost               (assuming healthy remaining worker)
~~~

**Real-world use:** spread checkout API replicas to reduce impact of a worker failure. Two workers in the same availability zone do not provide zone-level HA. Do not confuse Pod availability with control-plane HA, storage redundancy or application correctness.

### Step 1: Demonstrate forced packing

Create packed.yaml:
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: packed-web
  namespace: lab08
spec:
  replicas: 2
  selector:
    matchLabels:
      app: packed-web
  template:
    metadata:
      labels:
        app: packed-web
    spec:
      nodeSelector:
        lab08.training.example/pool: general
      containers:
      - name: web
        image: nginx:stable-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
~~~

~~~bash
kubectl apply -f packed.yaml
kubectl rollout status deployment/packed-web -n lab08 --timeout=120s
kubectl get pods -n lab08 -l app=packed-web -o wide
kubectl delete -f packed.yaml
~~~

Expected both on W2 if capacity allows. This deliberate constraint illustrates why replicas alone are not failure-domain separation. If W2 lacks memory, skip packed comparison rather than raise resources.

### Step 2: Enforce separation

Create anti-affinity.yaml:
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: separate-web
  namespace: lab08
spec:
  replicas: 2
  selector:
    matchLabels:
      app: separate-web
  template:
    metadata:
      labels:
        app: separate-web
    spec:
      nodeSelector:
        lab08.training.example/eligible: "true"
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: separate-web
            topologyKey: kubernetes.io/hostname
      containers:
      - name: web
        image: nginx:stable-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
~~~

~~~bash
kubectl apply -f anti-affinity.yaml
kubectl rollout status deploy/separate-web -n lab08 --timeout=120s
kubectl get pods -n lab08 -l app=separate-web -o wide
~~~

Expected one replica per worker. Deployment selector must match Pod template labels; anti-affinity selector targets Pods with same app label. If a third replica is requested, no eligible hostname is left; observe this safely because it should remain Pending where both existing replicas are healthy.

~~~bash
kubectl scale deploy separate-web -n lab08 --replicas=3
kubectl get pods -n lab08 -l app=separate-web -o wide
kubectl get events -n lab08 --sort-by=.lastTimestamp
kubectl scale deploy separate-web -n lab08 --replicas=2
kubectl rollout status deploy/separate-web -n lab08 --timeout=120s
~~~

If only one replica originally Ready, do not scale up: diagnose resource and scheduling constraints first. A third Pending Pod is expected if both initial Pods healthy and selectors/labels correct.

### Step 3: Consider rolling update behavior

With exactly two eligible nodes and hard anti-affinity covering all revisions, RollingUpdate with maxSurge 1 and maxUnavailable 0 can stall: new Pod cannot share either host while the old replicas remain. This is a placement reason, not image error.

~~~text
old A on W1 | old B on W2 | new C Pending
No spare hostname -> scheduler cannot place C
Deployment cannot remove old replica with maxUnavailable=0
~~~

If production policy permits one replica unavailable at a time, an alternative Deployment strategy uses maxSurge: 0 and maxUnavailable: 1. This reduces temporary availability; evaluate application constraints. Other options are preferred anti-affinity, topology spread, more capacity or revision-aware rules. Do not blindly delete replicas on production systems. For this lab, delete the Deployment before the next exercise.

~~~bash
kubectl delete deploy separate-web -n lab08
~~~

## 10. Exercise 7 — Topology spread constraints: balance rather than prohibit

Anti-affinity can restrict a matching app to one replica per topology domain. Topology spread allows multiple replicas per domain while limiting imbalance.

| Field | Explanation |
|---|---|
| topologyKey | Node label defining a failure domain, e.g. kubernetes.io/hostname |
| labelSelector | Identifies Pods to count (in same namespace) |
| maxSkew | Allowed difference relative to minimum eligible-domain count when placing incoming matching Pod |
| whenUnsatisfiable | DoNotSchedule enforces constraint; ScheduleAnyway prefers balanced placement |
| nodeAffinityPolicy | Honor considers Pod node affinity/selector when determining eligible domains |
| nodeTaintsPolicy | Honor excludes nodes with taints incoming Pod does not tolerate |
| minDomains | Optional minimum eligible domain count for hard constraint, affects global minimum |

Example with two eligible hosts and maxSkew 1:
~~~text
Placement        Worker1    Worker2
Start               0          0
First Pod           1          0   skew 1
Second Pod          1          1   skew 0
Third Pod           2          1   skew 1
Fourth Pod          2          2   skew 0

Strict anti-affinity rejects third (one per host).
Topology spread can permit third if resources fit.
~~~

If a domain is unavailable or node topology labels are missing, placement can differ. minDomains can deliberately block more Pods if too few eligible domains exist; omit here. Rules are evaluated at scheduling time; Kubernetes does not continuously rebalance running Pods automatically.

**Real-world use:** five stateless API replicas distributed across three availability zones, not limited to one per zone. Topology spread is a scalable alternative to strict anti-affinity.

### Step 1 — Create spread.yaml

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: balanced-web
  namespace: lab08
spec:
  replicas: 2
  selector:
    matchLabels:
      app: balanced-web
  template:
    metadata:
      labels:
        app: balanced-web
    spec:
      nodeSelector:
        lab08.training.example/eligible: "true"
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        nodeAffinityPolicy: Honor
        nodeTaintsPolicy: Honor
        labelSelector:
          matchLabels:
            app: balanced-web
      containers:
      - name: web
        image: nginx:stable-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
~~~

~~~bash
kubectl apply --dry-run=server -f spread.yaml
kubectl apply -f spread.yaml
kubectl rollout status deploy/balanced-web -n lab08 --timeout=120s
kubectl get pods -n lab08 -l app=balanced-web -o wide
~~~

Expected one replica per worker if both eligible and capacity available. The selector and explicit Honor policies keep counts relevant to the training workers. Both worker hostname labels must be distinct.

### Step 2 — Compare against anti-affinity

Optional: scale to 3 only if both initial Pods healthy and node requests/capacity permit. Unlike anti-affinity, all three may run, so skip if near memory limits.

~~~bash
kubectl scale deploy balanced-web -n lab08 --replicas=3
kubectl rollout status deploy/balanced-web -n lab08 --timeout=120s
kubectl get pods -n lab08 -l app=balanced-web -o wide
kubectl scale deploy balanced-web -n lab08 --replicas=2
~~~

Expected 2+1, not 3+0, if both eligible and capacity permits. If third remains Pending, check events and scale back. Never increase worker consumption for a demo.

### Step 3 — Soft spreading

ScheduleAnyway prefers balanced domains but can accept imbalance when other scores or constraints demand it. Use it when keeping a replica running is more important than absolute skew. Hard constraints may reduce availability when a host fails. For comparison, edit whenUnsatisfiable to ScheduleAnyway in local YAML (no need to run).

~~~bash
kubectl delete deploy balanced-web -n lab08
~~~

## 11. Exercise 8 — Resource-aware scheduling and safe Pending example

> **Related lab:** Complete Pod requests and limits in [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md); [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md) extends them with quotas and HPA.

Resource requests from [Lab 06](Lab_06_Working_with_Kubernetes_Pods.md) matter to scheduling. 1000m = one CPU core of Kubernetes CPU capacity; memory requests can be specified in Mi/Gi. For ordinary containers, total Pod request is the sum of container requests (init containers, Pod overhead and Pod-level resource settings affect effective requests in more advanced cases).

Create resource-pending.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: oversized
  namespace: lab08
spec:
  nodeSelector:
    lab08.training.example/eligible: "true"
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: 10m
        memory: 2Gi
      limits:
        memory: 2Gi
~~~

Intentional request exceeds either t3.micro's capacity, so it does not run or consume 2 GiB. Confirm actual workers are 1 GiB before applying; master excluded by selector.

~~~bash
kubectl apply -f resource-pending.yaml
kubectl get pod oversized -n lab08 -o wide
kubectl describe pod oversized -n lab08
kubectl describe node "$W1"
kubectl describe node "$W2"
~~~

Expected Insufficient memory (other messages possible). Different from OOMKilled, which can occur after the process runs. Edit request to 8Mi and limit to 32Mi, recreate:

~~~bash
nano resource-pending.yaml
kubectl delete pod oversized -n lab08
kubectl apply -f resource-pending.yaml
kubectl wait --for=condition=Ready pod/oversized -n lab08 --timeout=120s
kubectl get pod oversized -n lab08 -o wide
kubectl delete pod oversized -n lab08
~~~

Do not lower real apps' requests without understanding usage. Right-size, remove noncritical allocations or expand capacity. Resource management and autoscaling follow in [Lab 09](Lab_09_Resource_Management_and_Autoscaling.md).

## 12. Exercise 9 — Pod priority and preemption

PriorityClass defines a numerical priority; Pod spec.priorityClassName selects it. Higher priority affects scheduling queue order; with preemption permitted, scheduler may consider removing lower-priority Pods to fit an incoming higher-priority Pod. It does not create resources or override every constraint.

~~~text
Pending high-priority Pod
          |
          v
Can it fit eligible node now? -- yes --> schedule normally
          |
          no
          |
Could removal of lower-priority Pods make a node feasible?
          |
   yes, preemption allowed --> nominate node / evict eligible victims
          |                    wait for resources and schedule
   no / Never policy ---------> remain Pending / retry
~~~

Illustrative example: node has 100Mi request headroom, low-priority Pod L requests 200Mi, incoming high-priority Pod H requests 250Mi. Without preemption it cannot fit; if L is a feasible victim, freeing 200Mi could create 300Mi headroom. Other hard rules still apply. The scheduler tries to minimize disruption but cannot guarantee PDB protection during preemption. Preemption differs from node-pressure eviction and voluntary drain. PriorityClass differs from QoS, which follows requests/limits; eviction also considers actual usage relative to requests and priority. Do not use system-critical priorities for ordinary applications.

**Real-world use:** critical payment and incident-response services take precedence over batch processing. Priority inflation can hurt other workloads; test carefully. No real evictions in our tiny classroom cluster.

### Step 1 — Create two non-preempting PriorityClasses and Pods

~~~bash
kubectl get priorityclass
~~~

Verify names lab08-normal and lab08-important not already used. Create priority.yaml:

~~~yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab08-normal
value: 100
globalDefault: false
preemptionPolicy: Never
description: "Normal practice workload"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab08-important
value: 1000
globalDefault: false
preemptionPolicy: Never
description: "Higher priority practice workload without preemption"
---
apiVersion: v1
kind: Pod
metadata:
  name: priority-normal
  namespace: lab08
spec:
  priorityClassName: lab08-normal
  nodeSelector:
    lab08.training.example/eligible: "true"
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: priority-important
  namespace: lab08
spec:
  priorityClassName: lab08-important
  nodeSelector:
    lab08.training.example/eligible: "true"
  containers:
  - name: demo
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
~~~

~~~bash
kubectl apply -f priority.yaml
kubectl get priorityclass lab08-normal lab08-important
kubectl get pods -n lab08 -o custom-columns='NAME:.metadata.name,CLASS:.spec.priorityClassName,PRIORITY:.spec.priority,NODE:.spec.nodeName'
kubectl describe pod priority-important -n lab08
~~~

Expected numeric priorities 100, 1000. Both can run if resources fit. Never retains queue priority but prevents these Pods from preempting others; it doesn't protect them from being preempted by another higher-priority Pod. globalDefault false avoids changing unrelated Pods. We explain preemption without forcing eviction.

~~~bash
kubectl delete pod priority-normal priority-important -n lab08
kubectl delete priorityclass lab08-normal lab08-important
~~~

## 13. Exercise 10 — DaemonSets: one agent per eligible node

> **Related lab:** Compare Calico agents in [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md); monitor node exporters in [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md); drain behavior is explained in [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md).

### Why another controller?

Deployment maintains a desired number of interchangeable Pods. DaemonSet ensures a copy of the Pod runs on each eligible node. Controller creates Pods for target nodes, the scheduler normally binds each to its intended node, and kubelet runs them. Deleting a Pod triggers replacement. There is no manually controlled spec.replicas field.

~~~text
Deployment: replicas=2              DaemonSet: node-local agent

         Deployment                       DaemonSet
              |                          /         \
          ReplicaSet                  worker1     worker2
          /        \                  [agent]     [agent]
worker1 [app]     [app]
worker2 [maybe none]
~~~

A Deployment could be constrained to distribute, but will not automatically create one extra replica for every new node. DaemonSet reconciles eligible nodes; taints, resources and node state can still prevent desired Pods becoming Ready.

| Use case | Why DaemonSet fits |
|---|---|
| Calico node agent | Node-local network functions |
| kube-proxy (if used) | Service routing on each applicable node |
| Node Exporter | Metrics for each Linux host |
| Log collector | Collects container or host logs per node |
| CSI node plugin | Performs node-local storage tasks |

Some add-ons also use a separate controller Deployment. Do not modify the system agents. The example agent logs a message, not genuine monitoring or log collection.

### Step 1 — Inspect actual agents (read-only)
~~~bash
kubectl get ds -A
kubectl get ds -A -o wide
kubectl get pods -n kube-system -o wide
~~~
Look for kube-proxy if used. Depending on install, calico-node may be in kube-system or calico-system. Choose actual name and namespace:
~~~bash
kubectl describe ds DAEMONSET_NAME -n ACTUAL_NAMESPACE
kubectl get ds DAEMONSET_NAME -n ACTUAL_NAMESPACE -o yaml
~~~
Inspect desiredNumberScheduled, currentNumberScheduled, numberReady, numberAvailable, updatedNumberScheduled, nodeSelector and tolerations. Why might networking agents run on control planes? They commonly have required tolerations. DaemonSet controller automatically adds certain tolerations for node conditions, such as unschedulable, memory-pressure or unreachable; it does not automatically tolerate every custom or control-plane taint. Never add blanket tolerations to real agents merely to make a demo work.

### Step 2 — Deploy a lightweight worker-local agent

Create daemonset.yaml:
~~~yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
  namespace: lab08
spec:
  selector:
    matchLabels:
      app: node-agent
  updateStrategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      nodeSelector:
        lab08.training.example/eligible: "true"
      containers:
      - name: agent
        image: busybox:1.37
        command:
        - sh
        - -c
        - 'echo "Agent running on $NODE_NAME"; sleep 3600'
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        resources:
          requests:
            cpu: 5m
            memory: 8Mi
          limits:
            memory: 32Mi
~~~

fieldRef (Downward API) supplies actual Kubernetes node name into the container. There is no privileged host access; nodeSelector limits to our two labeled workers. Selector must match template labels.

~~~bash
kubectl apply --dry-run=server -f daemonset.yaml
kubectl apply -f daemonset.yaml
kubectl rollout status ds/node-agent -n lab08 --timeout=120s
kubectl get ds -n lab08
kubectl get pods -n lab08 -l app=node-agent -o wide
kubectl logs -n lab08 -l app=node-agent --prefix=true --tail=5
~~~

Expected illustrative status:
~~~text
NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
node-agent   2         2         2       2            2
~~~
One Pod per worker; logs show actual W1 and W2. Pod names have generated suffixes. If desired not 2, inspect labels and taints; if desired 2 but ready 1 check Pending or startup errors.

### Step 3 — Self-healing

Copy one actual sample Pod name (do not delete system agent):
~~~bash
kubectl get pods -n lab08 -l app=node-agent -o wide
kubectl delete pod REPLACE_WITH_NODE_AGENT_POD_NAME -n lab08
kubectl rollout status ds/node-agent -n lab08 --timeout=120s
kubectl get pods -n lab08 -l app=node-agent -o wide
~~~
Expected replacement Pod on same worker with new name/UID. DaemonSet controller reconciles desired eligible nodes.

### Step 4 — Change eligible nodes safely

Only after prior app exercises cleaned up, remove our lab eligible label from W2. Only lab workloads use it.
~~~bash
kubectl label node "$W2" lab08.training.example/eligible-
kubectl get ds -n lab08
kubectl get pods -n lab08 -l app=node-agent -o wide
~~~
After reconciliation desired becomes 1 (W2's sample agent removed). Restore:
~~~bash
kubectl label node "$W2" lab08.training.example/eligible=true
kubectl rollout status ds/node-agent -n lab08 --timeout=120s
kubectl get ds,pods -n lab08 -o wide
~~~
Expected desired/ready 2. Models adding/removing eligible nodes without adding EC2 VMs. Unlike a standalone Pod with IgnoredDuringExecution affinity, DaemonSet controller actively reconciles which nodes should have an agent.

### Step 5 — Roll out agent configuration change
~~~bash
kubectl set env ds/node-agent -n lab08 AGENT_MODE=training
kubectl rollout status ds/node-agent -n lab08 --timeout=120s
kubectl rollout history ds/node-agent -n lab08
kubectl get pods -n lab08 -l app=node-agent -o wide
~~~
Pod template change causes rolling update. Environment variable is illustrative; actual agents use config, image versions and flags. Compare RollingUpdate with OnDelete, where you manually delete old Pods to adopt a changed template. Never do this on system DaemonSets for the lab.
~~~bash
kubectl delete ds node-agent -n lab08
kubectl get pods -n lab08
~~~

## 14. Decision reference

| Requirement | Mechanism | Hard or soft | Caveat |
|---|---|---|---|
| Pin Pod directly for debugging | nodeName | Direct binding | Bypasses scheduler; not general placement |
| Require pool=fast | nodeSelector | Hard | Exact matches only |
| Allow both workers, prefer fast | nodeAffinity | Both | Soft preference not guaranteed |
| Reserve node from ordinary new Pods | Taint + toleration | Hard for unmatched NoSchedule | Toleration permits but doesn't attract |
| Prefer sharing host with cache | Preferred Pod affinity | Soft | Matching Pod labels and topology |
| Require replicas on distinct hosts | Required Pod anti-affinity | Hard | Replica count and rolling updates limited |
| Balance five replicas across zones | Topology spread | Both | Eligible domains and label selector |
| Prioritize critical Pod over batch | PriorityClass | Conditional preemption | Possible disruption; not a guarantee |
| Run agent on each eligible node | DaemonSet | Controller | Capacity and taints affect Ready |

## 15. Troubleshooting workflow

~~~text
Pod Pending
   |
   +-- NODE assigned? -- yes --> inspect kubelet/container events:
   |                             image pull, mount, runtime, readiness
   no
   |
   +--> describe Pod -> FailedScheduling event
         |
         +--> label mismatch      -> inspect labels and Pod spec
         +--> untolerated taint   -> verify exact toleration
         +--> insufficient memory -> check requests and allocatable
         +--> anti-affinity/spread-> check matching Pods and domains
         +--> unschedulable node  -> inspect node state
         +--> unbound PVC         -> storage lab (later)
         |
         +--> smallest safe fix; verify Ready and placement
~~~

~~~bash
kubectl get pods -n lab08 -o wide
kubectl describe pod POD_NAME -n lab08
kubectl get events -n lab08 --sort-by=.lastTimestamp
kubectl get nodes --show-labels
kubectl describe node NODE_NAME
kubectl get pod POD_NAME -n lab08 -o yaml
kubectl get pods -n lab08 --show-labels -o wide
kubectl explain pod.spec.nodeSelector
kubectl explain pod.spec.affinity.nodeAffinity
kubectl explain pod.spec.tolerations
kubectl explain pod.spec.topologySpreadConstraints
kubectl explain daemonset.spec
~~~

Replace POD_NAME/NODE_NAME. kubectl explain uses API/schema information and --recursive displays nested fields, useful for exam without memorizing nesting. kubectl apply --dry-run=server checks API validation, not actual scheduler success.

| Symptom | Cause to investigate | Safe correction |
|---|---|---|
| Pending, label mismatch | Wrong key/value, required affinity | Inspect labels, fix intended workload policy |
| Pending, untolerated taint | Node reservation or maintenance | Add exact appropriate toleration if authorized |
| Pending, insufficient memory | Requests exceed placement headroom | Right-size or expand capacity |
| Third anti-affinity replica Pending | Two eligible domains | Lower replicas, use spread/preferred or add capacity |
| DaemonSet desired 1 but expected 2 | Label or taint excludes worker | Inspect eligibility |
| Desired 2, ready 1 | Resource, image, runtime or startup failure | Describe affected Pod and logs |
| Running Pod stays after label change | IgnoredDuringExecution | Expected; recreate via controller if needed |
| Preferred affinity not observed | Soft score not a guarantee | Hard rule only if truly mandatory |
| Assigned Pod not Ready | Startup/health failure | Check container status/events, not necessarily scheduler |

## 16. Integrated real-world exercise — e-commerce workload placement

Requirement: two checkout API replicas on separate workers, reporting prefers general pool, and node-local agent on each worker. No extra EC2 resources.

1. Reuse anti-affinity.yaml; verify one API replica per worker.
2. Copy preferred-affinity.yaml to reporting.yaml, rename Pod reporting, switch preference to general. Hard rule still both workers. Reporting is illustrative, not real batch processing.
3. Reuse daemonset.yaml; verify desired 2 and Ready 2. If memory pressure or capacity issues, clean API/reporting before starting agent.
4. Predict what happens if W1 becomes unavailable; no actual node failure. Hard anti-affinity can block a second replica from remaining worker. Soft preferences permit fallback where capacity allows. DaemonSet targets eligible nodes.
5. Propose production improvements: independent availability zones with genuine labels, greater capacity, topology spread where strict anti-affinity is too restrictive, monitoring and measured requests. Node isolation requires appropriate admission controls, not taints alone.

Placement improves workload resilience but single control plane remains a single point of failure. [Lab 24](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) covers HA. Delete only these lab objects before further practice.

## 17. Independent CKA-style practice

Try these without copying earlier manifests first. Use namespace lab08, actual node names, and only lab labels/taints. Allow about 35–45 minutes. Remove each task workload before next if memory is limited. Original practice, not actual exam questions.

| Task | Requirement | Marks |
|---|---|---:|
| 1 | Create Pod exam-selector using nginx and small requests, constrained to general pool; prove node | 5 |
| 2 | Create Pod exam-affinity requiring both pools, preferring fast; explain why preference may not win | 5 |
| 3 | With instructor-approved custom NoSchedule taint on W1, create a Pod requiring W1 without toleration; diagnose and correct precise toleration; restore taint | 8 |
| 4 | Create two-replica Deployment exam-ha with hard hostname anti-affinity; prove separation | 8 |
| 5 | Create two-replica Deployment exam-spread, DoNotSchedule, maxSkew 1; compare anti-affinity | 6 |
| 6 | Create DaemonSet exam-agent on both lab workers; delete one agent and verify replacement | 8 |
| 7 | Create non-preempting lab08-exam-priority class and matching Pod; explain actual preemption | 5 |
| 8 | Diagnose deliberately invalid selector using describe events; fix and verify | 5 |
| Total | | 50 |

### Answer and verification guide

- Task 1: nodeSelector lab08.training.example/pool: general. Check kubectl get pod exam-selector -n lab08 -o wide.
- Task 2: nodeAffinity required In fast/general, preferred weight 100 fast. Scheduler scoring includes other plugins.
- Task 3: tolerations key lab08.training.example/reserved, operator Equal, value "true", effect NoSchedule; selector fast. Check events before and after fix. Never remove unrelated taints.
- Task 4: spec.template.spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution with labelSelector matching app=exam-ha and topologyKey kubernetes.io/hostname. Use eligible=true nodeSelector. Verify one distinct worker per replica.
- Task 5: topologySpreadConstraints list with maxSkew 1, topologyKey kubernetes.io/hostname, DoNotSchedule, labelSelector app=exam-spread; same eligible selector. Third replica can fit with spread, unlike strict anti-affinity.
- Task 6: apps/v1 DaemonSet, selector and template labels app=exam-agent, nodeSelector lab08.training.example/eligible: "true", BusyBox sleep with requests. Desired/current/ready 2, verify replacement name.
- Task 7: scheduling.k8s.io/v1 PriorityClass, name lab08-exam-priority, globalDefault false, preemptionPolicy Never, value 500, Pod priorityClassName. Verify .spec.priority. Remove Pod then class.
- Task 8: FailedScheduling with wrong selector; fix manifest, recreate standalone Pod, verify node/Ready.

Award marks for correct spec and behavior/evidence. If insufficient capacity prevents a safe task, give partial credit for valid YAML and correct reasoning. Only clean resources you created.

## 18. Knowledge check

1. Which component chooses a node? Which starts containers?
2. Why could a 1 GiB worker reject a Pod requesting 512Mi even if free -h appears to show enough?
3. Why doesn't adding a label guarantee a Pod goes there?
4. Why can a Pod with correct toleration still remain Pending or schedule elsewhere?
5. Difference between NoSchedule and NoExecute?
6. nodeName vs nodeSelector?
7. Required vs preferred node affinity?
8. Why does Pod affinity use topologyKey?
9. Why can hard anti-affinity stall a RollingUpdate?
10. What is the skew for two eligible domains with matching replica counts 2 and 1?
11. Can high priority always make a Pod schedule?
12. Why choose DaemonSet for node-local logs?
13. Why might a DaemonSet not place an agent on master?
14. How can Pending indicate scheduling or startup failure?

### Answers
1. Scheduler chooses and binds; kubelet starts via CRI/runtime.
2. Scheduler compares requested commitments to allocatable, not current usage alone; other filters can also fail.
3. Label is metadata; placement rule must select it.
4. Toleration permits taint but other rules still apply; selector/affinity attracts a Pod.
5. NoSchedule repels new unmatched Pods; NoExecute also may evict running unmatched Pods.
6. nodeName directly assigns and bypasses scheduler; selector uses node labels and normal filtering.
7. Required filters; preferred scores feasible nodes.
8. Defines locality/failure domain to search for matching Pods.
9. New Pod needs spare domain; old replicas retained when maxUnavailable 0.
10. 1 under the simple two-domain assumptions.
11. No. Other hard rules and feasible victims matter. Never preemption policy does not evict others.
12. Desired placement per eligible node rather than fixed replica count.
13. Selector excludes it or control-plane taint not tolerated.
14. Empty nodeName and FailedScheduling point to scheduler; assigned node with image pull/mount events points to startup.

## 19. Cleanup and verification

Remove namespace to remove **only lab08** namespaced objects. Remove lab-created PriorityClasses, labels and taint only if they were created by you. If opening new shell, reassign W1, W2 using actual node names first. Do not remove someone else's label or system taint.

~~~bash
kubectl get all -n lab08
kubectl delete namespace lab08
kubectl delete priorityclass lab08-normal lab08-important lab08-exam-priority --ignore-not-found
kubectl get nodes -L lab08.training.example/pool,lab08.training.example/eligible
kubectl describe node "$W1" | grep -A 4 Taints
kubectl taint node "$W1" lab08.training.example/reserved=true:NoSchedule-
kubectl label node "$W1" lab08.training.example/pool- lab08.training.example/eligible-
kubectl label node "$W2" lab08.training.example/pool- lab08.training.example/eligible-
kubectl get nodes -o wide
kubectl get pods -A
~~~

Missing-label/taint messages are acceptable if already cleaned. If keys preexisted, consult instructor rather than delete them. All three nodes should remain Ready and system Pods healthy. Keep local YAML for revision practice. No EC2 deletions (cluster reused).

## 20. Learning checkpoint and next lab

You should now be able to place Pods with correct requirements, distinguish filtering from scoring, reserve nodes, distribute replicas, and manage per-node agents. Scheduling uses placement constraints and requested capacity rather than current CPU consumption alone.

[Lab 09](Lab_09_Resource_Management_and_Autoscaling.md) builds on this with ResourceQuota, LimitRange, Metrics Server and HPA. HPA changes desired replica count, but each new Pod must still satisfy placement rules.

## 21. Official references (version-specific where possible)

Checked for our Kubernetes v1.35 baseline on 31 December 2026. Versioned documentation is a static snapshot; use documentation matching your actual cluster (especially after upgrades).

- CKA curriculum: https://github.com/cncf/curriculum and https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- Scheduling overview: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/
- Scheduling framework: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/
- Assigning Pods to nodes: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- Taints and tolerations: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- Topology spread: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
- Resource management: https://v1-35.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Priority and preemption: https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/
- DaemonSet: https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/daemonset/

