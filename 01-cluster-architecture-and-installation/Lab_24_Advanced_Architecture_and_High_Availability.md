# Lab 24 — Advanced Kubernetes Architecture and High Availability

**Level:** Intermediate CKA  
**Environment:** Kubernetes v1.35 kubeadm, one t3.medium control plane and two t3.micro workers.  
**Goal:** Understand API request lifecycle, static Pods, leader election, etcd quorum, stacked/external HA and operational trade-offs without disrupting the existing cluster.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Cluster setup.
- [Lab 05 - Kubernetes architecture](Lab_05_Exploring_Kubernetes_Architecture.md) — Control-plane components and etcd.

**Related topics / optional prerequisites:**

- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Replica placement vs HA.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Maintenance workflow.
- [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) — Snapshot and quorum caveats.
- [Lab 26 - Kubeadm cluster upgrade](../07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md) — Upgrade across control planes.

[Back to the lab library](../README.md)

## 1. The control plane versus data plane

~~~text
kubectl --> API server (authenticate, authorize, admit)
                    |           ^
                    v           |
                  etcd          | watch/update state
                                |
                    scheduler + controller manager
                                |
                       node assignment/desired changes
                                |
                            kubelet on worker
                                |
                            CRI -> containerd
                                |
                      Pods / CNI / Services / CSI
~~~

When a Deployment is submitted, the API server validates/persists the desired object. Controllers create ReplicaSets and Pods, scheduler assigns eligible nodes, kubelet asks containerd to start containers. kubelet reports node/Pod status via the API. Clients access workload Services through the data plane independently from normal API requests after network state is configured.

| Component | Responsibility | Failure symptom |
|---|---|---|
| API server | Entry point for Kubernetes API | kubectl and controller communication fail |
| etcd | Consistent persisted API state | API readiness/state operations fail |
| Scheduler | Assign unbound Pods to eligible nodes | New unscheduled Pods may remain Pending |
| Controller manager | Reconcile desired state | Replica replacement/other reconciliation delayed |
| kubelet | Reconcile and report node-local workloads | Node NotReady or unknown; workloads may continue/fail |
| containerd | Runtime execution through CRI | Container creation failures |
| Calico | Pod networking and policy | Connectivity or CNI setup errors |
| CoreDNS | DNS discovery | Name resolution failures |
| kube-proxy | Service forwarding (where used) | Service IP/NodePort issues |

A failure may have more than one symptom. This is a diagnostic model, not a guarantee of exact timing because components retry and caches may hold state.

### Read-only preflight

~~~bash
mkdir -p ~/cka-labs/lab24
cd ~/cka-labs/lab24
kubectl config current-context
kubectl version
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
~~~

All commands run on the existing control plane unless explicitly labelled separate HA design. Do not stop services, modify static manifests or reboot nodes for this lab. Our training cluster lacks control-plane redundancy.

## Overview
Existing cluster: one control plane and two workers; it cannot provide highly available API/etcd. Use read-only investigation plus architecture design. Actual HA build is instructor-only on separate, budget-approved infrastructure. Never promote 1 GiB t3.micro workers into control planes or change the existing API endpoint in place.

## Exercise 1 — Inspect control-plane responsibilities
~~~bash
kubectl get pods -n kube-system -o wide
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
sudo ls -l /etc/kubernetes/manifests
sudo grep -E -- '--advertise-address|--etcd-servers|--secure-port' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep -E -- '--listen-client-urls|--initial-cluster|--data-dir' /etc/kubernetes/manifests/etcd.yaml
~~~
Static Pod manifests are read by kubelet; mirror Pods appear in API. API server authenticates/authorizes/admission, stores state in etcd. Scheduler chooses hosts; controller manager reconciles; kubelet starts Pods through containerd. Do not edit these manifests now.

~~~bash
kubectl get leases -n kube-system
kubectl get cm kubeadm-config -n kube-system -o yaml
sudo crictl ps
~~~
Leases coordinate leader election (scheduler/controller-manager); in HA multiple instances can exist but one leader acts for leader-elected controllers. API servers can serve concurrently. kubeadm-config records cluster configuration.

### Observe reconciliation and leadership without a fault injection

~~~bash
kubectl get leases -n kube-system
kubectl describe lease kube-scheduler -n kube-system
kubectl describe lease kube-controller-manager -n kube-system
kubectl get pods -n kube-system -l component=kube-apiserver -o wide
kubectl get pods -n kube-system -l component=etcd -o wide
~~~

Lease names may differ; inspect get leases and substitute actual names. Compare holderIdentity and renewTime. In HA, scheduler/controller manager leader election coordinates work, while multiple API servers can accept requests simultaneously. etcd itself elects a Raft leader and commits changes with a voting majority; this is a different mechanism from Kubernetes Lease objects.

Inspect static mirror metadata using actual name from get pods:

~~~bash
kubectl get pod -n kube-system -l component=kube-apiserver -o yaml
~~~

Look for annotations such as kubernetes.io/config.mirror. A mirror Pod is how a static Pod is represented through API. Editing or deleting mirror objects isn't how the kubelet's local static configuration is safely changed. Never put backup YAML files in the watched manifests directory.

## Exercise 2 — Interfaces
~~~bash
sudo crictl info
kubectl get ds -A
kubectl get csidrivers
kubectl get storageclass
~~~
CRI is kubelet/runtime interface; CNI provides Pod connectivity (Calico), CSI provides storage driver interface. CSI driver resources may be absent after storage cleanup. kube-proxy rules or a CNI replacement provide service routing. Inspect actual objects; do not assume cloud integration.

## Exercise 3 — Architecture comparison

> **Related lab:** Review etcd and scheduler responsibilities in [Lab 05 - Kubernetes architecture](Lab_05_Exploring_Kubernetes_Architecture.md); backup and restoration follow in [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md).
Single master:
~~~text
kubectl/worker --> API server --> single etcd
                    | 
              scheduler + controllers
~~~
Stacked HA:
~~~text
clients/workers --> private TCP load balancer :6443
                       |       |       |
                       CP1     CP2     CP3
                       etcd1   etcd2   etcd3
                    (replicated quorum)
~~~
External etcd: three API control planes plus separately managed odd-numbered etcd members, with TLS and connectivity. A three-member etcd cluster tolerates one member loss; five tolerate two. Two members cannot tolerate one loss and maintain majority. Worker redundancy does not make API highly available. Existing running workloads may continue briefly when API unavailable, but scheduling and changes fail.

### Quorum calculation and failure domains

Quorum is floor(N/2)+1 voting members.

| Voting etcd members | Majority needed | Simultaneous member loss tolerated |
|---:|---:|---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

~~~text
3 members, one failed                   3 members, two failed
[etcd1] [etcd2] [X]                     [etcd1] [X] [X]
    2 / 3 = quorum                         1 / 3 = no quorum
    can commit                             cannot commit normal writes
~~~

An even member count does not improve failure tolerance relative to the preceding odd count. In a three-member stacked design, losing one control-plane machine removes both one API instance and one etcd member. With external etcd these failure domains can be separate, but more machines, secure connections, certificate management and maintenance are required.

~~~text
External topology (conceptual)
clients/workers --> API endpoint (LB)
                       |      |      |
                      CP1    CP2    CP3
                        \     |     /
                     private etcd clients
                       |      |      |
                     etcd1  etcd2  etcd3
                         quorum
~~~

| Design | Benefit | Limitation |
|---|---|---|
| One control plane | Low cost, simple training | No API/etcd redundancy |
| Stacked HA | Fewer machines than external etcd | CP failure also loses member |
| External etcd | Separate data and API failure domains | More operational complexity and cost |

Multiple workers improve workload placement only when apps have suitable replicas and dependencies. A single-AZ layout can still fail together. Production HA designs account for failure domains, capacity, certificates, network connectivity, backups and disaster recovery. A load balancer is not a backup; etcd replication is not a backup either.

### Design exercise using current observations

From readiness output and static manifest flags determine:
- Which individual address is API advertiseAddress, and which endpoint could clients share in HA?
- Does etcd use local or remote endpoints?
- How many actual etcd members are visible in our single-control-plane cluster?
- Which components use Lease leader election?

For an actual HA design use stable shared controlPlaneEndpoint (private load balancer DNS:6443); each node's advertise address is its own private address reachable by other control planes. The endpoint is for API infrastructure, not an HTTP workload Ingress or cloud Service load balancer.

## Exercise 4 — Instructor design / optional separate HA build

> **Related lab:** Review kubeadm setup in [Lab 04 - Kubeadm cluster setup](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) and maintenance in [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md). Optional separate cluster only; this is not needed to complete [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md).
Use three fresh control-plane VMs of at least kubeadm minimum (2 vCPU / 2 GiB RAM; prefer t3.medium for class) and adequate workers. Obtain budget and permission before EC2 provisioning. Configure private TCP load balancer with stable private DNS endpoint port 6443, targets all control plane private IPs, appropriate health checks. Allow required private cluster traffic only, not world-open 2379/2380 or 6443. Verify each VM prerequisites from [Lab 4](Lab_04_Kubernetes_v1.35_Cluster_Setup.md), same compatible kubeadm/kubelet/containerd and CNI. Do not run on existing master. Set ENDPOINT to real private LB DNS name and port.
~~~bash
# On first NEW control plane only:
sudo kubeadm init --control-plane-endpoint "PRIVATE_LB_DNS:6443" --upload-certs --pod-network-cidr=192.168.0.0/16
~~~
Use CIDR compatible with your chosen Calico install and not overlapping VPC. Save the generated control-plane join commands securely; upload-certs key is sensitive and temporary. Configure kubectl as [Lab 4](Lab_04_Kubernetes_v1.35_Cluster_Setup.md), apply matching Calico version. On next fresh control planes run generated kubeadm join command with --control-plane and --certificate-key; on workers run worker join command. Add one control plane at a time, confirm ready and etcd healthy. Validate:
~~~bash
kubectl get nodes
kubectl get pods -n kube-system -o wide
kubectl get --raw='/readyz?verbose'
kubectl get leases -n kube-system
~~~
An LB is for API endpoint, not workload Service LoadBalancer integration; self-managed AWS cluster still needs explicit cloud integration for cloud resources. Test failover ONLY in a disposable separate cluster with instructor and verified quorum, backup and load balancer. Do not stop control planes on classroom cluster.

## Troubleshooting and assessment

| Observation | Next step |
|---|---|
| API /readyz fails | inspect named checks, API/etcd container logs locally |
| API unavailable and local static Pods failing | inspect kubelet and crictl on control-plane host |
| Lease renewTime stale | check leader process and API connectivity |
| One node NotReady | inspect that node's kubelet/runtime/CNI |
| Service DNS fails but API works | CoreDNS and endpoint/network diagnostics |
| HA endpoint unavailable | check LB health, API backends, TLS and reachability |
| etcd quorum lost | escalate to documented recovery; do not casually add/remove members |

~~~bash
kubectl get --raw='/readyz?verbose'
kubectl get nodes
kubectl get pods -n kube-system -o wide
sudo crictl ps -a
sudo journalctl -u kubelet -n 50 --no-pager
~~~

The read-only exercise can pass without launching any cloud resource or intentionally failing a component. Actual HA setup is an optional design/instructor demonstration on separate approved infrastructure, not a conversion of the existing cluster.

**40-mark CKA practice:** map API request lifecycle (8), inspect static mirror Pods and manifests (8), identify Lease holder (8), calculate quorum for three and five members (8), explain stacked/external topology and shared endpoint versus node advertise address (8).

Knowledge checks: Why can't two etcd members tolerate one failure? Majority requires both. Why can API servers serve concurrently? They use shared consistent state. Why do workload replicas not make the API HA? The control plane has different failure domains. Does HA replace backups? No. Why not promote micro workers? Resource limits and existing cluster topology. Which interfaces are CRI, CNI, CSI? Runtime, networking and storage.

## Practice
Draw both HA layouts, identify quorum, explain controlPlaneEndpoint vs advertiseAddress, identify three static manifests and etcd endpoints, compare CRI/CNI/CSI. If actual HA lab built, instructor terminates only approved dedicated resources after class, checks disks and LB costs separately.

References: https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/ ; https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/

