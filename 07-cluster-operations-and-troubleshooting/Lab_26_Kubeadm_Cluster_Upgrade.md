# Lab 26 — Upgrade Kubernetes using kubeadm

**Level:** Intermediate/advanced CKA  
**Environment:** Existing Kubernetes v1.35 kubeadm, Ubuntu 24.04, containerd and Calico, one t3.medium control plane and two t3.micro workers.  
**Goal:** Upgrade Kubernetes one minor version at a time using the official APT repository and kubeadm, verify control plane then workers, and prove post-upgrade functionality.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Kubeadm installation/repository layout.
- [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md) — Cordon, drain and uncordon.
- [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) — Control-plane architecture and version planning.
- [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md) — Required: online snapshot and successful status verification; live restore not required.

**Related topics / optional prerequisites:**

- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Service smoke test.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS smoke test.
- [Lab 27 - Kubernetes troubleshooting](Lab_27_Kubernetes_Troubleshooting.md) — Post-upgrade issue triage.

[Back to the lab library](../README.md)

## 1. Why upgrade in this order?

Kubernetes contains multiple versioned components. Upgrading one binary with apt does not upgrade the whole cluster. kubeadm manages control-plane configuration and upgrades, kubelet manages node workloads and kubectl is a client.

~~~text
Before         Step 1: control plane           Step 2: workers
API 1.35       kubeadm -> upgrade plan          worker1 kubeadm upgrade node
CP kubelet    -> upgrade apply 1.36            -> drain and update kubelet/kubectl
workers 1.35  -> CP drain/update kubelet        -> verify Ready and uncordon
                API 1.36                       -> repeat worker2
                workers still 1.35              all components target 1.36
~~~

| Component | What upgrade changes |
|---|---|
| kubeadm executable | Management/bootstrap/upgrade operations |
| kubeadm upgrade apply | First control-plane static manifests and managed add-ons/config |
| kubeadm upgrade node | Additional node configuration as appropriate |
| kubelet package | Node agent binary; restart service to use it |
| kubectl package | Local client |
| CNI/runtime/CSI | Separate compatibility and lifecycle; not blindly upgraded |

Version skew supports temporary mixed versions during planned upgrades. The kubelet must not be newer than kube-apiserver, and kubectl is supported within one minor of the API server (consider all API servers in HA). Modern kubelets can generally be up to three minor versions older than the API server, but kubeadm upgrades follow their own constraints and do not skip minor versions. Verify version-specific documentation. Our target is v1.36 because the cluster starts v1.35, not because v1.36 is necessarily current latest.

### Pre-upgrade change plan

- Confirm instructor permission, maintenance window and correct private cluster.
- Verify latest available supported patch for source/target and recommended path with kubeadm plan. Do not skip minor releases; if planning a later version, repeat the process only once the first upgrade is healthy.
- Verify source and target compatibility for Calico, containerd, optional CSI and other add-ons.
- Confirm API readiness and all nodes Ready; enough memory/disk for new images/packages.
- Create and verify protected etcd snapshot from [Lab 25](Lab_25_etcd_Backup_and_Restoration.md); backup configuration and application data independently. Snapshot rollback is not a generic downgrade method.
- Clean disposable labs; check application PDBs, local PVs and capacity.
- Record exact node names, installed versions and target package version. Keep an instructor-approved recovery procedure.

### Inspect precise versions

~~~bash
mkdir -p ~/cka-labs/lab26
cd ~/cka-labs/lab26
kubectl config current-context
kubectl version
kubectl get nodes -o wide
dpkg-query -W kubeadm kubelet kubectl
sudo apt-mark showhold
~~~

Run dpkg-query on each node individually; kubectl get nodes shows kubelet versions, not necessarily kubeadm or kubectl packages. API version comes from kubectl version. APT holds prevent unattended package jumps. The current single control plane means temporary API outage is possible, even if existing app Pods keep running.

## Overview
Upgrade a v1.35 kubeadm cluster on Ubuntu 24.04 to the next minor v1.36 using official pkgs.k8s.io packages. Do not skip minor versions. If starting version differs, select the next supported minor or patch and matching instructions. This is a disruptive instructor-approved exercise; single control plane may become temporarily unavailable. Never run during other participants' work. Complete [Lab 25](Lab_25_etcd_Backup_and_Restoration.md) backup first. Do not upgrade Docker/containerd/CNI blindly alongside Kubernetes; validate their compatibility.

## Exercise 1 — Pre-upgrade health and inventory
On master:
~~~bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A
kubectl get --raw='/readyz?verbose'
sudo kubeadm version
sudo kubeadm certs check-expiration
sudo apt-mark showhold
sudo df -h /
sudo crictl info
~~~
Confirm all Ready, v1.35 versions, adequate memory/disk, stable network and kubelet. Check Calico release compatibility with target v1.36 and upgrade per Calico instructions if required. Remove unused lab apps, export important configs and dashboard data, ensure snapshot recovery tested. Back up /etc/kubernetes securely on master (contains keys). Check version-skew policy. If unsupported or preflight fails, stop.

## Exercise 2 — Configure repository for target minor

> **Related lab:** Review exact apt repo path in [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md); confirm the verified backup from [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md) before changing packages.
Run the following on EACH node, when that node is ready for its upgrade. Inspect current file location from [Lab 4](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md):
~~~bash
cat /etc/apt/sources.list.d/kubernetes.list
sudo cp /etc/apt/sources.list.d/kubernetes.list /etc/apt/sources.list.d/kubernetes.list.lab26-backup
sudo nano /etc/apt/sources.list.d/kubernetes.list
~~~
Replace the v1.35 repository minor with v1.36. Retain signed-by key path already configured; fetch new key via official repository instructions if necessary, never bypass apt signature validation. Example:
~~~text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /
~~~
~~~bash
sudo apt update
apt-cache madison kubeadm
apt-cache madison kubelet
apt-cache madison kubectl
~~~
Select exact stable common package version available e.g. 1.36.x-1.1, not literal x. Set:
~~~bash
PKG_VERSION=REPLACE_WITH_ACTUAL_APT_VERSION
K8S_VERSION=vREPLACE_WITH_ACTUAL_VERSION_WITHOUT_APT_SUFFIX
~~~
Example relationship: package 1.36.2-1.1 corresponds to Kubernetes v1.36.2 (illustrative only, discover available patch). Record selections and use same version on each node.

### Repository and version explanation

The pkgs.k8s.io repositories are per-minor. Updating the current v1.35 repository cannot automatically provide a v1.36 package. Edit only the Kubernetes repo file, keep the apt signing-key trust chain, then inspect available versions. Do not change all repositories or run apt full-upgrade for this activity.

Difference between package version and Kubernetes version: package might be 1.36.2-1.1, while kubeadm target is v1.36.2. Use actual matching stable version strings from apt-cache, not examples. Validate that the chosen patch is available for kubeadm, kubelet and kubectl on all nodes before changing packages.

~~~bash
echo "$PKG_VERSION"
echo "$K8S_VERSION"
apt-cache policy kubeadm kubelet kubectl
~~~

If the variable still contains a placeholder or is empty, stop. Each SSH terminal is a separate shell; variables are not shared between machines. Record target versions in lab notes.

## Exercise 3 — Upgrade first control plane
On master, after repository step:
~~~bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm="$PKG_VERSION"
sudo apt-mark hold kubeadm
kubeadm version
sudo kubeadm upgrade plan
~~~
Plan validates cluster and lists path. Review target/version; do not ignore preflight errors or force. If approved:
~~~bash
sudo kubeadm upgrade apply "$K8S_VERSION"
kubectl get --raw='/readyz?verbose'
kubectl get pods -n kube-system
~~~
Apply upgrades static control-plane manifests and managed addons; kubeadm renews kubeadm-managed certificates normally. Node's kubelet package not yet upgraded. For extra HA control planes run kubeadm upgrade node instead; only one control plane here.

### Interpret kubeadm upgrade plan

kubeadm upgrade plan performs compatibility/preflight evaluation and shows viable targets and component versions. It is not the same as apply; stop if errors, incompatible versions or unresolved add-on dependencies exist. kubeadm upgrade apply changes the first control plane and can briefly interrupt API readiness. Do not repeatedly run it while the API/static Pods are unstable.

After apply use local host diagnostics if kubectl is temporarily unavailable:

~~~bash
sudo crictl ps -a
sudo journalctl -u kubelet -n 80 --no-pager
sudo ls -l /etc/kubernetes/manifests
~~~

Wait for API ready, etcd and critical components healthy. The control-plane's node version may still report old kubelet until next step; that is expected. Do not proceed to the next node until the current phase is verified. On HA clusters the first control plane uses upgrade apply; subsequent control planes use upgrade node, one at a time, preserving quorum. Our cluster has only one control-plane VM.

## Exercise 4 — Drain master and update kubelet/kubectl

> **Related lab:** Complete maintenance procedures in [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md); this is an instructor-approved upgrade of the only control plane.
Set actual node name. Review existing workloads; monitoring should be cleaned, avoid losing emptyDir. 
~~~bash
MASTER=REPLACE_WITH_MASTER_NODE_NAME
kubectl drain "$MASTER" --ignore-daemonsets --timeout=120s
~~~
If blocked by local data, PDB or unmanaged workloads, stop and review; do not force. Static Pods are not evicted by drain. On master:
~~~bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet="$PKG_VERSION" kubectl="$PKG_VERSION"
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
kubectl get nodes
kubectl wait --for=condition=Ready node/"$MASTER" --timeout=180s
kubectl uncordon "$MASTER"
kubectl get nodes -o wide
~~~
Wait Ready. Node version now target (workers may still be old, allowable transitional skew). If node fails, inspect sudo journalctl -u kubelet -n 100, runtime, disk and network. No blind downgrade.

## Exercise 5 — Upgrade worker 1, then worker 2

> **Related lab:** Repeat the node-by-node drain/readiness check from [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md). Never upgrade both workers simultaneously.
Update worker1 repository and set variables exactly as Exercise 2, on worker1 SSH:
~~~bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm="$PKG_VERSION"
sudo apt-mark hold kubeadm
sudo kubeadm upgrade node
~~~
On master:
~~~bash
W1=REPLACE_WITH_WORKER1_NAME
kubectl get pods -A -o wide --field-selector spec.nodeName="$W1"
kubectl drain "$W1" --ignore-daemonsets --timeout=120s
~~~
Review PDB and storage beforehand; no force. Back on worker1:
~~~bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet="$PKG_VERSION" kubectl="$PKG_VERSION"
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
~~~
Master:
~~~bash
kubectl get nodes -o wide
kubectl wait --for=condition=Ready node/"$W1" --timeout=180s
kubectl uncordon "$W1"
~~~
Repeat same process on worker2, substituting correct name and its SSH session. Never drain both at once. kubeadm upgrade node updates node kubelet configuration, not entire cluster. 
If failed, pause upgrade, inspect logs and consult official recovery; don't run kubeadm reset or restore etcd from another version as a generic fix.

### Worker maintenance checkpoint (each worker separately)

Before drain inspect all Pods on the exact worker and PDBs. Use server dry-run as preview, not a guarantee. Do not lose node-local storage or emptyDir data by bypassing safeguards. If node cannot drain because another application has no spare replicas, stop and coordinate with the owner.

~~~bash
kubectl get pods -A -o wide --field-selector spec.nodeName="$W1"
kubectl get pdb -A
kubectl get pv
kubectl drain "$W1" --ignore-daemonsets --dry-run=server --timeout=60s
~~~

On upgraded worker, verify package versions and service:

~~~bash
dpkg-query -W kubeadm kubelet kubectl
sudo apt-mark showhold
sudo systemctl is-active kubelet
~~~

Back on control plane verify kubelet version of worker and Ready before uncordoning. After uncordon confirm no SchedulingDisabled state and check relevant Pods. Repeat for W2 only after W1 is healthy. Never drain both concurrently. If wait fails, investigate health; do not uncordon an unhealthy worker merely to finish a lab.

## Exercise 6 — Verify completed cluster

> **Related lab:** Review Service connectivity and DNS checks in [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md).
~~~bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get --raw='/readyz?verbose'
kubectl create ns lab26
kubectl create deployment check -n lab26 --image=nginx:stable-alpine
kubectl set resources deploy check -n lab26 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment check -n lab26 --port=80
kubectl rollout status deployment/check -n lab26
kubectl run client -n lab26 --image=busybox:1.37 --restart=Never --command -- wget -q -T 5 -O - http://check
kubectl wait -n lab26 --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=60s
kubectl logs client -n lab26
kubectl delete ns lab26
~~~
Expected all Kubernetes versions target, API ready, service resolves and responds. Verify apt hold, CNI, runtime and storage support, monitoring if installed. Record before/after versions. No downgrade cleanup: retain upgraded cluster. Versioned docs: https://v1-36.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ ; https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/ ; https://kubernetes.io/releases/version-skew-policy/


## Troubleshooting and rollback planning

| Symptom | What to check |
|---|---|
| No package candidate | repo minor, apt update, exact package version |
| apt signature error | correct official key and signed-by; never bypass verification |
| version plan fails | actual API version, skew, preflight and supported target |
| apply interrupted | actual static Pod manifests and kubelet/crictl logs; don't blindly repeat |
| drain PDB blocks | availability and capacity; no force workaround |
| kubelet fails after restart | journalctl, config version, runtime socket, node disk |
| API healthy but a Pod Pending | node Ready/capacity, scheduling constraints, storage |
| DNS/Service failure | CoreDNS, Calico, kube-proxy, endpoints and client tests |
| old worker version after restart | dpkg, kubelet version and status; verify right node |
| snapshot exists but not tested | offline verification and instructor recovery plan |

~~~bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get --raw='/readyz?verbose'
kubectl get ds -A
~~~

On the affected node: sudo systemctl status kubelet --no-pager, sudo journalctl -u kubelet -n 80 --no-pager and sudo crictl ps -a. Preserve evidence. An APT downgrade of one component is not a supported whole-cluster rollback plan. A recovery involves compatible binaries/configuration and valid snapshot/application backup, under an instructor-approved procedure. Do not reset the control plane or restore an old snapshot from a different version as a reflex.

After the verification client is launched, wait for completion or inspect its status before logs:

~~~bash
kubectl wait -n lab26 --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=60s
kubectl logs client -n lab26
~~~

Run these prior to deleting the lab26 namespace; if the client fails inspect logs and events. A successful HTTP response covers scheduling, DNS, Service forwarding and application response, not every CSI or workload use case.

## Independent CKA-style assessment (40 marks)

1. Inventory current versions, context, node health and holds (8).
2. Identify matching per-minor repo/target version and explain plan vs apply (8).
3. Describe first control-plane upgrade sequence and verification (8).
4. Explain worker-by-worker drain, package update, kubelet restart and Ready checks (8).
5. Verify API, nodes, system Pods and test workload; diagnose a hypothetical failed phase (8).

On a shared or business cluster use read-only inspection and plan explanation only. Do not perform real package upgrades without approval. Upgrade practice does not require provisioning fresh EC2 machines.

Knowledge check: Why separate kubeadm, kubelet and kubectl? Why upgrade control plane before worker kubelet? Why not skip from 1.35 to 1.37? Why pin APT version and re-hold packages? Why check PDB before drain? Why wait Ready before uncordon? Does upgrading Kubernetes automatically upgrade Calico/containerd? Why back up application data as well as etcd? What should you do on preflight failure? Why no blind downgrade?
