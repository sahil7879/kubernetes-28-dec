# Lab 23 — Kubernetes Cluster Maintenance

**Level:** Intermediate CKA  
**Environment:** Kubernetes v1.35 kubeadm, Ubuntu 24.04, containerd, Calico; one t3.medium control plane and two 1 GiB t3.micro workers.  
**Goal:** Inspect cluster health, temporarily stop scheduling, plan safe eviction with a PodDisruptionBudget, inspect bootstrap tokens and certificates. This is planned maintenance, not a kubeadm upgrade or etcd restore.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working kubeadm cluster.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployments and replica behavior.
- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Scheduling and DaemonSets.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Local storage constraints.

**Related topics / optional prerequisites:**

- [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md) — Stateful workload considerations.
- [Lab 22 - Prometheus and Grafana](Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Monitoring is useful but not required to drain.
- [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) — HA and failure domains.
- [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md) — Snapshot before disruptive recovery.
- [Lab 26 - Kubeadm cluster upgrade](Lab_26_Kubeadm_Cluster_Upgrade.md) — Upgrade workflow.
- [Lab 27 - Kubernetes troubleshooting](Lab_27_Kubernetes_Troubleshooting.md) — Troubleshooting nodes.

[Back to the lab library](../README.md)

## 1. Why maintenance needs a workflow

Cloud nodes need kernel patches, runtime updates, disk checks, hardware work and replacement. Kubernetes can move controller-managed stateless workloads to other eligible nodes when a node is drained. However, a failed node or insufficient remaining capacity can cause downtime; a drain does not automatically transfer data from local disk or make a standalone Pod reappear.

~~~text
Before maintenance                       During maintenance
worker1      worker2                     worker1 (cordoned)   worker2
web-a        web-b                       eligible Pods        web-b + web-a*
   |            |                         evicted                |
   +------------+                            |                   |
           Service                           +-----------> eligible scheduler
~~~

*Only if the remaining worker has sufficient capacity and no placement/volume restrictions.*

| Operation | Effect | Does it terminate existing Pods? |
|---|---|---|
| cordon | Marks node unschedulable for new ordinary Pods | No |
| drain | Cordons and attempts eviction of eligible workloads | Yes, after safeguards |
| uncordon | Allows new ordinary scheduling | No |
| delete node | Removes API Node representation | Not a machine shutdown |
| kubeadm reset | Destructively reverses local kubeadm setup | Disrupts that node |

DaemonSets tolerate scheduling restrictions and remain on nodes during normal drain with ignore-daemonsets. Static Pods are managed locally by kubelet and mirror Pods cannot be evicted normally. Do not drain the only control plane in this exercise.

### Maintenance checklist

1. Confirm correct context and node.
2. Check node inventory, conditions, remaining allocatable capacity and workload ownership.
3. Check PDBs, local PVs, pinned Pods, and any temporary data.
4. Coordinate downtime and obtain instructor approval before any real drain.
5. Cordon, dry-run drain and examine blockers.
6. Drain only a safe worker; perform only the approved maintenance step.
7. Uncordon, verify node health, system components and workload availability.

Do not actually patch/reboot an EC2 node during this practice; the dedicated upgrade lab covers version management. Never drain both micro workers simultaneously. On a shared cluster skip real drain unless the owner approves every affected workload.

## 2. Preflight and context safety

~~~bash
mkdir -p ~/cka-labs/lab23
cd ~/cka-labs/lab23
kubectl config current-context
kubectl version
kubectl get nodes -o wide
kubectl get nodes -L kubernetes.io/hostname
kubectl get pods -A -o wide
~~~

A context combines cluster, user and optional default namespace. Confirm you are connected to the training cluster. Do not print kubeconfig raw credentials or copy admin configuration. If multiple contexts exist, use kubectl config use-context only after verifying the intended name; explicitly select namespaces in lab commands.

Inspect resource capacity:

~~~bash
kubectl describe nodes
kubectl get resourcequota -A
kubectl get pv
kubectl get pvc -A
kubectl get pdb -A
~~~

Read Allocatable, Allocated resources, Conditions and Taints. Check that remaining worker can accommodate the test Pod and that important apps do not rely on local volumes. If insufficient memory, perform only dry-run demonstrations. The lab creates at most two tiny replicas and uses no cloud resources.

## Overview
Perform safe daily administration after workloads and monitoring. One t3.medium control plane, two t3.micro workers; never drain both workers at once. Clear unused labs and note that standalone Pods, node-local volumes and emptyDir are not migrated automatically. Instructor approves any reset or node removal.

## Exercise 1 — Context and inventory
~~~bash
kubectl config current-context
kubectl config get-contexts
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl describe nodes
kubectl get pdb -A
~~~
A kubeconfig context connects a cluster, user and namespace. Avoid exposing kubeconfig credentials. Set W1 and W2 to exact worker node names:
~~~bash
W1=REPLACE_WITH_WORKER1_NAME
W2=REPLACE_WITH_WORKER2_NAME
kubectl create ns lab23
kubectl create deployment web -n lab23 --image=nginx:stable-alpine
kubectl set resources deploy web -n lab23 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl rollout status deploy/web -n lab23
kubectl get pods -n lab23 -o wide
~~~

## Exercise 2 — Cordon and uncordon
~~~bash
kubectl cordon "$W1"
kubectl get nodes
kubectl scale deploy web -n lab23 --replicas=2
kubectl get pods -n lab23 -o wide
kubectl uncordon "$W1"
~~~
Cordon marks unschedulable; existing Pods remain. New Pods should choose an eligible node if capacity permits. Uncordon allows new scheduling, not immediate rebalance.

### Observe unschedulable state explicitly

~~~bash
kubectl get node "$W1" -o jsonpath='{.spec.unschedulable}'
echo
kubectl get pods -n lab23 -o wide
kubectl describe node "$W1"
~~~

Run these after cordon and prior to uncordon if you want to see unschedulable=true while existing Pods still remain. STATUS may show Ready,SchedulingDisabled; Ready means kubelet/node health and SchedulingDisabled is a separate scheduling state. Cordon does not necessarily prevent DaemonSets or workloads with special tolerations. Existing Pods are not rebalanced merely by uncordoning.

The actual initial web Pod can be on either worker. Scaling while W1 is cordoned should place a new ordinary Pod on W2 if capacity and scheduling constraints permit. If Pending, inspect events instead of removing taints.

## Exercise 3 — PDB and drain

> **Related lab:** Review placement in [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) and local PV constraints in [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md). Instructor approval and spare capacity are mandatory before a real drain.
Create pdb.yaml:
~~~yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: lab23
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: web
~~~
~~~bash
kubectl apply -f pdb.yaml
kubectl get pdb -n lab23
kubectl get pods -A -o wide --field-selector spec.nodeName="$W1"
~~~
Review all Pods on W1 with instructor, especially local data/unmanaged Pods. No participant work may be disrupted. Dry-run:
~~~bash
kubectl drain "$W1" --ignore-daemonsets --dry-run=server --timeout=60s
~~~
If blocked by a PDB, scale/review the application; if emptyDir use or unmanaged Pods block drain, do not bypass by default. Remove only approved disposable workloads. If safe:
~~~bash
kubectl drain "$W1" --ignore-daemonsets --timeout=120s
kubectl get nodes
kubectl get pods -n lab23 -o wide
kubectl uncordon "$W1"
~~~
Draining evicts eligible Pods through API, respecting PDB where supported; DaemonSet Pods ignored, static Pods remain. Deployment recreates on eligible nodes. PDB protects voluntary disruptions, not all failures; no guarantee with insufficient capacity. On failure or timeout, uncordon W1 and investigate. Never use --force or --disable-eviction indiscriminately. --delete-emptydir-data permits discarding scratch data; only if specifically understood.

### PodDisruptionBudget interpretation

A PDB constrains voluntary disruptions through the eviction mechanism, not unexpected crashes or all direct deletes. It is defined by a selector and either minAvailable or maxUnavailable. It does not create replicas, replace health checks or guarantee availability in every failure.

~~~text
2 expected Pods, 2 healthy, minAvailable=1
    currentHealthy=2  desiredHealthy=1  disruptionsAllowed=1
               |
    evict 1 if eligible
               |
    currentHealthy=1  desiredHealthy=1  disruptionsAllowed=0
               |
    wait until replacement Ready before next eviction
~~~

Exercise checkpoint: before real drain check resource state and compare PDB at two replicas versus one replica. Only scale the dedicated lab Deployment, and restore two when possible.

~~~bash
kubectl get pdb web -n lab23 -o wide
kubectl describe pdb web -n lab23
kubectl scale deploy web -n lab23 --replicas=1
kubectl rollout status deploy/web -n lab23 --timeout=120s
kubectl get pdb web -n lab23 -o wide
kubectl scale deploy web -n lab23 --replicas=2
kubectl rollout status deploy/web -n lab23 --timeout=120s
kubectl get pdb web -n lab23 -o wide
~~~

At one healthy replica and minAvailable=1, ALLOWED DISRUPTIONS should settle at 0. At two healthy replicas it should settle at 1. If the second does not schedule, retain a working replica and skip real drain. These counts are useful even without attempting eviction. Server dry-run is a preview, not a guarantee that future drain will succeed. Real drain must be instructor-approved after reviewing exact worker Pods.

### Maintenance status and post-check

If real drain was authorized, inspect the worker after it completes (or after restoring scheduling following a timeout).

~~~bash
kubectl get node "$W1" -o wide
kubectl get pods -A -o wide --field-selector spec.nodeName="$W1"
kubectl get pods -n lab23 -o wide
kubectl get pdb -n lab23
kubectl rollout status deploy/web -n lab23 --timeout=120s
kubectl get endpointslice -n lab23
~~~

The demo Deployment might not have a Service; EndpointSlices can be absent and that is normal. A successful drain may leave DaemonSet Pods and static/mirror workloads. Check controller-managed application availability, not merely that a node is cordoned. If blocked, inspect each exact Pod and PDB; don't use force, disable-eviction or delete-emptydir-data as default fixes. Return worker to schedulable using kubectl uncordon "$W1". If node recovery fails, escalate; do not reset your only working worker.

## Exercise 4 — Join token and optional replacement worker

> **Related lab:** Reuse the node preparation and join steps in [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md); do not provision an additional VM without approval.
~~~bash
sudo kubeadm token list
sudo kubeadm token create --ttl 30m --print-join-command
~~~
Keep token private. Join with generated command on a separately prepared VM using [Lab 4](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) prereqs; only instructor if budget allows. Do not add VMs during shared training without approval. Verify Ready with kubectl get nodes; revoke temporary token using sudo kubeadm token delete TOKEN_ID.

To retire an approved, disposable worker only: drain and confirm no persistent/local data, then on that worker SSH session verify hostname; execute sudo kubeadm reset (requires confirmation). On master kubectl delete node EXACT_RETIRED_WORKER_NAME. Reset is destructive and does not clean all CNI state; use a fresh VM for replacement rather than experimenting on the existing cluster.

## Exercise 5 — Certificate inspection
On master:
~~~bash
sudo kubeadm certs check-expiration
sudo ls /etc/kubernetes/pki
kubectl get csr
~~~
Client/server certificates expire; kubeadm can renew managed certificates. Do not renew merely to demonstrate; instructor should follow kubeadm certificate guide and restart affected static Pods when genuinely needed, then update clients using old admin kubeconfig. Don't print private keys.

### Join token and certificate concepts

A bootstrap token authorizes a limited join workflow and has a TTL. A generated join command typically includes the control-plane endpoint, token and CA certificate hash. The hash pins the cluster CA for discovery, and the token is sensitive. Do not paste it into a shared document or commit it. Generate only for an approved replacement task; if you create one just for inspection, revoke it promptly using its token ID.

~~~text
prepared worker -> discovery/authentication -> kubelet bootstrap
         |              API server
         +-------------------> Node registration -> Ready with networking
~~~

Inspect existing nodes and certificate signing requests without approving unknown requests:

~~~bash
kubectl get nodes
kubectl get csr
kubectl describe csr CSR_NAME
~~~

Replace CSR_NAME with an actual CSR, if one exists. No CSRs is normal. Do not blindly approve pending CSRs. Certificates and kubeconfig authentication are distinct from a temporary bootstrap token. The API server, etcd and kubelet use certificates for identity and trusted transport. Expiration can break component communication; kubeadm certs check-expiration provides inventory for kubeadm-managed control-plane certificates, not a universal inventory of every node/user certificate.

## Troubleshooting and CKA practice

| Symptom | Check |
|---|---|
| Ready,SchedulingDisabled | node spec.unschedulable; uncordon only when safe |
| Drain blocks with PDB | currentHealthy/desiredHealthy/disruptionsAllowed; capacity and readiness |
| Drain blocks DaemonSets | --ignore-daemonsets for approved drain; agents stay |
| Drain blocks unmanaged Pod | no controller to recreate; owner approval required |
| Drain blocks emptyDir | data loss risk; do not bypass unknowingly |
| Replacement Pending | scheduling constraints, capacity, local PV/AZ |
| Node NotReady after maintenance | kubelet/containerd, CNI and node conditions |
| Join fails | token TTL, API reachability, CA hash, correct prereqs |
| Certificate nearing expiry | plan documented renewal and verify API clients/components |

~~~bash
kubectl get nodes
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get pods -n kube-system -o wide
kubectl get pdb -A
kubectl describe node "$W1"
~~~

**Independent CKA assessment (40 marks):**

1. Verify current context, exact node identity and capacity (8).
2. Cordon worker and prove existing Pods remain, then uncordon (8).
3. Create a PDB, inspect disruption counts as replicas change (8).
4. Explain dry-run drain blockers and safe recovery; execute real drain only if approved (8).
5. Inspect certificates and describe secure replacement-node join procedure (8).

The safe alternative to real drain on a shared cluster is dry-run plus PDB status inspection. No actual upgrade, reset, reboot or VM provisioning is required to pass.

Knowledge check:

1. Cordon vs drain? Scheduling block vs scheduling block plus eviction.
2. Does uncordon rebalance Pods? No.
3. Does PDB protect against involuntary outages? No.
4. Why need spare capacity? Recreated Pods must be schedulable elsewhere.
5. Do DaemonSet Pods disappear during normal ignored drain? No.
6. Does drain migrate local data? No.
7. Is direct Pod deletion protected by PDB? Not necessarily; PDB applies to eviction requests.
8. Does deleting a Node stop EC2 billing? No.
9. Can a token be shared? No; temporary secret.
10. Does kubeadm reset clean all networking and data? No; intentionally destructive and incomplete for some CNI state.
11. Why not renew certificates merely for practice? Real service impact and client updates may be required.
12. Why verify context? Avoid affecting an unintended cluster.

## Practice and cleanup
Explain cordon vs drain, why drain blocked, why PDB needs spare capacity, how join token expires. Ensure worker schedulable:
~~~bash
kubectl uncordon "$W1"
kubectl delete ns lab23
kubectl get nodes
~~~
References: https://v1-35.docs.kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/ ; https://v1-35.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/

