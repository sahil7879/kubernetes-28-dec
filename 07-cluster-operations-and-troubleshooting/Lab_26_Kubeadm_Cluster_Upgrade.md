# Lab 26 — Upgrade Kubernetes using kubeadm

**Level:** Intermediate/advanced CKA  
**Environment:** Existing Kubernetes v1.35 kubeadm, Ubuntu 24.04, containerd and Calico, one t3.medium control plane and two t3.micro workers.  
**Goal:** Upgrade v1.35 through v1.36 and v1.37, then plan or perform v1.38 only after runtime/CNI compatibility is established. Repeat a complete verified upgrade cycle for each minor.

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

## 0. Multi-stage upgrade roadmap

Release information checked on 31 December 2026 against https://kubernetes.io/releases/. Kubernetes v1.38.0 was released on 16 December 2026. A newly released Kubernetes version is not necessarily compatible with all installed add-ons.

| Round | Starting minor | Target minor | Latest patch as of 31 Dec 2026 | Repository segment | Classroom decision |
|---|---|---|---|---|---|
| 0 (recommended if on older patch) | 1.35 | 1.35 | v1.35.12 | v1.35 | Patch practice; skip if already at target |
| 1 | 1.35 | 1.36 | v1.36.8 | v1.36 | Hands-on after compatibility/health gates pass |
| 2 | 1.36 | 1.37 | v1.37.4 | v1.37 | Hands-on after Round 1 fully passes |
| 3 | 1.37 | 1.38 | v1.38.0 | v1.38 | Conditional: plan only unless compatibility is confirmed |

Discover actual APT package strings on all three VMs. The patch values are historical reference values, not a promise that a specific package is available on the installed mirror. For future use choose the latest common stable patch of the specified minor after compatibility review.

~~~text
Round 1: 1.35 -> 1.36
    control plane -> worker1 -> worker2 -> health + workload tests
                         |
                  all three on 1.36
                         v
Round 2: 1.36 -> 1.37
    control plane -> worker1 -> worker2 -> health + workload tests
                         |
                  all three on 1.37
                         v
              Confirm 1.38 compatibility
                 |                 |
                yes                no
                 |                 |
Round 3: 1.37 -> 1.38         STOP safely at 1.37
    same node sequence        plan 1.38 only
~~~

Skipping minor versions is unsupported. Do NOT run kubeadm upgrade apply v1.38.0 on a v1.35 cluster. Do not upgrade the control plane three times while leaving the workers behind. Complete and verify the entire cluster at each minor before changing to the next repository.

**Training configuration:** existing Ubuntu 24.04 VMs, t3.medium control plane with 30 GiB root disk, two t3.micro workers with 15 GiB each. No new VMs, volumes or load balancers needed. If there is insufficient spare capacity for drain, clean completed disposable lab workloads or stop; do not remove the control-plane taint.

### Mandatory compatibility gate (before EVERY round)

The cluster setup guide installed Calico v3.33.1, but yours may differ. Tigera's Calico v3.33 requirements currently list Kubernetes v1.35, v1.36 and v1.37 as tested, not v1.38. Other versions may work, but this lab must not assume compatibility. Review https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements and https://docs.tigera.io/calico/latest/operations/upgrading/kubernetes-upgrade for your actual version/install method.

On the control plane:

~~~bash
kubectl get nodes -o wide
kubectl get ds -A
kubectl get pods -A -o wide
kubectl get ds calico-node -n kube-system -o jsonpath='{.spec.template.spec.containers[*].image}'
echo
kubectl get csidrivers
~~~

If Calico is installed in another namespace, find its actual DaemonSet and substitute its namespace. Check the installed version. Review compatibility of required CSI, Metrics Server, Ingress/Gateway and cert-manager components if present. Clean disposable add-ons only if instructor-approved and unused.

On EACH node (master and both workers, before changing APT):

~~~bash
hostname
containerd --version
sudo crictl version
sudo crictl info
stat -fc %T /sys/fs/cgroup
sudo containerd config dump | grep -E 'SystemdCgroup|sandbox_image|sandbox[[:space:]]*='
sudo systemctl is-active containerd kubelet
df -h /
free -h
dpkg-query -W kubeadm kubelet kubectl
apt-cache policy containerd containerd.io
~~~

Expected cgroup filesystem type is cgroup2fs (cgroup v2) and systemd cgroups remain configured as in Lab 04. Kubernetes v1.38 defaults to refusing cgroup v1. Older containerd 1.x lacks the RuntimeConfig CRI RPC for automatic cgroup-driver discovery. Earlier versioned Kubernetes documentation warned about the eventual removal of the legacy fallback. Do not rely on older unsupported runtimes. Modern containerd packages can have changed config formats (2.3+ can use version 4). Do not change a joined node's cgroup driver casually.

The upstream containerd matrix at https://containerd.io/releases/ currently recommends containerd 2.3.0+ for Kubernetes 1.35/1.36 and 2.3.0+ or 2.4.0+ for 1.37; recheck for explicit v1.38 support or documented tests before Round 3. A version beginning with 2 alone is not a compatibility guarantee. Ubuntu workers may have distro containerd while the master has Docker's containerd.io. Do not blindly swap packages or overwrite /etc/containerd/config.toml. If runtime is unsupported, STOP that round until the instructor plans and validates a supported node-by-node runtime migration, including backups, package origin/version, config migration, drain, CRI health and workload tests. Treat this as a separate maintenance change.

**Decision for the class:** Rounds 1 and 2 are live exercises only when the actual installed runtime, CNI and other required components pass compatibility/health checks. Round 3 is planning-only if a tested v1.38 CNI/runtime combination cannot be established. In that case do not change APT or install v1.38 kubeadm on the training cluster. A disposable separate cluster could be used for explicit instructor-approved experimental validation, not the shared lab. Recheck official matrices in future.

### Per-round worksheet

| Item | Record actual findings |
|---|---|
| API server and all kubelet versions before round | |
| Master / worker1 / worker2 node names | |
| Calico image / containerd versions / cgroup type | |
| Approved target and common APT package version | |
| Fresh protected etcd snapshot and verification | |
| Target pause image and actual runtime sandbox images | |
| Master after upgrade | |
| Worker1 after upgrade | |
| Worker2 after upgrade | |
| API ready / CNI / Service / DNS test | |
| Go / no-go for next round | |

Repeat Exercises 1–7 below for every round. For a same-minor patch upgrade retain the current repository URL (Exercise 2 is discovery only); the node-by-node procedure is otherwise similar. The examples illustrate Round 1. Substitute the approved target minor and patch for later rounds.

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

Version skew supports temporary mixed versions during planned upgrades. The kubelet must not be newer than kube-apiserver, and kubectl is supported within one minor of the API server (consider all API servers in HA). Modern kubelets can generally be up to three minor versions older than the API server, but kubeadm upgrades follow their own constraints and do not skip minor versions. Verify version-specific documentation. The diagram illustrates Round 1; repeat for v1.36 to v1.37 and, only after compatibility approval, v1.37 to v1.38.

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
Upgrade one approved minor at a time using official pkgs.k8s.io packages. Complete Rounds 1 and 2 and perform Round 3 only if the compatibility gate passes. If starting version differs, select the next supported minor or patch using version-specific instructions. This is a disruptive instructor-approved exercise; single control plane may become temporarily unavailable. Never run during other participants' work. Complete [Lab 25](Lab_25_etcd_Backup_and_Restoration.md) backup first. Do not upgrade Docker/containerd/CNI blindly alongside Kubernetes; validate their compatibility.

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
Confirm all nodes Ready and on the recorded source minor, adequate memory/disk, stable network and kubelet. Before EVERY round check the actual CNI, containerd and other installed components against the target minor using Section 0. Take a fresh protected etcd snapshot for each round using Lab 25 and verify it before proceeding. Mark the snapshot with source Kubernetes version and time; never overwrite earlier recovery points. Remove unused lab apps, export important configs and dashboard data, ensure snapshot recovery tested. Back up /etc/kubernetes securely on master (contains keys). Check version-skew policy. If unsupported or preflight fails, stop.

## Exercise 2 — Configure repository for target minor

> **Related lab:** Review exact apt repo path in [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md); confirm the verified backup from [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md) before changing packages.
After the round compatibility/backup gates pass, run repository discovery on EACH node to confirm a common target package version before installing anything. Leave kubeadm, kubelet and kubectl held during discovery. Perform actual package changes only when that node is ready for its upgrade. Inspect current file location from [Lab 4](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md):
~~~bash
cat /etc/apt/sources.list.d/kubernetes.list
sudo cp /etc/apt/sources.list.d/kubernetes.list "/etc/apt/sources.list.d/kubernetes.list.lab26-$(date +%Y%m%d-%H%M%S).bak"
sudo nano /etc/apt/sources.list.d/kubernetes.list
~~~
Change only the minor in the repository URL for the current round: v1.35 -> v1.36; v1.36 -> v1.37; v1.37 -> v1.38 only after approval. For a same-minor patch keep the repository unchanged. Retain signed-by key path already configured; fetch new key via official repository instructions if necessary, never bypass apt signature validation. Round 1 example:
~~~text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /
~~~
~~~bash
sudo apt update
apt-cache madison kubeadm
apt-cache madison kubelet
apt-cache madison kubectl
~~~
Select the exact stable package version available for kubeadm, kubelet and kubectl on every node. For example, if actual Round 1 output is 1.36.8-1.1, use that full version, not literal x. Set:
~~~bash
PKG_VERSION=REPLACE_WITH_ACTUAL_APT_VERSION
K8S_VERSION=vREPLACE_WITH_ACTUAL_VERSION_WITHOUT_APT_SUFFIX
~~~
Example: package 1.36.8-1.1 corresponds to Kubernetes v1.36.8; for later rounds select the approved 1.37 or 1.38 package. Verify the actual suffix and patch from APT, not the example. Record selections and use the same target patch on all nodes.

### Repository and version explanation

The pkgs.k8s.io repositories are per-minor. Updating the current v1.35 repository cannot automatically provide a v1.36 package. Edit only the Kubernetes repo file, keep the apt signing-key trust chain, then inspect available versions. Do not change all repositories or run apt full-upgrade for this activity.

Difference between package version and Kubernetes version: package might be 1.36.2-1.1, while kubeadm target is v1.36.2. Use actual matching stable version strings from apt-cache, not examples. Validate that the chosen patch is available for kubeadm, kubelet and kubectl on all nodes before changing packages.

~~~bash
echo "$PKG_VERSION"
echo "$K8S_VERSION"
apt-cache policy kubeadm kubelet kubectl
~~~

Examples for later rounds: if APT lists 1.37.4-1.1 then PKG_VERSION=1.37.4-1.1 and K8S_VERSION=v1.37.4; if Round 3 is explicitly approved and APT lists 1.38.0-1.1 then PKG_VERSION=1.38.0-1.1 and K8S_VERSION=v1.38.0. If either variable still contains a placeholder or is empty, stop. Each SSH terminal is a separate shell; variables are not shared between machines. Record target versions in lab notes.

## Exercise 3 — Upgrade first control plane
On master, after repository step:
~~~bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm="$PKG_VERSION"
sudo apt-mark hold kubeadm
kubeadm version
sudo kubeadm upgrade plan
~~~
Plan validates cluster and lists path. Review target/version; do not ignore preflight errors or force.

Check the pause image for the selected target using the new kubeadm on the master:

~~~bash
kubeadm config images list --kubernetes-version "$K8S_VERSION" | grep '/pause:'
~~~

Use the actual output, not a hard-coded tag. Compare with the effective runtime sandbox image on all nodes (Section 0). If the target needs a different sandbox image, follow the version-aware pause configuration and validation in [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md). If the installed containerd generates configuration version 4, check its matching upstream documentation and effective config rather than copying a version 2 or 3 plugin path. Make approved runtime changes node by node with drain and health checks. Never regenerate the entire runtime config or restart all runtimes together. Re-run health and plan checks; stop on unresolved runtime/CRI errors. If approved:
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
Wait Ready and confirm the master reports the exact target kubelet version; Ready can briefly reflect previous status. Node version now target (workers may still be old, allowable transitional skew). If node fails, inspect sudo journalctl -u kubelet -n 100, runtime, disk and network. No blind downgrade.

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
Repeat same process on worker2, substituting the actual node name for W1 in the reusable command examples and changing SSH session. Confirm worker1 is Ready, uncordoned and reports the target version first. Never drain both at once. kubeadm upgrade node updates node kubelet configuration, not entire cluster.
If failed, pause upgrade, inspect logs and consult official recovery; don't run kubeadm reset or restore etcd from another version as a generic fix.

### Worker maintenance checkpoint (each worker separately)

Before the actual drain command in Exercise 5, inspect all Pods on the exact worker and PDBs; run this safety checkpoint first. Use server dry-run as preview, not a guarantee. Do not lose node-local storage or emptyDir data by bypassing safeguards. If node cannot drain because another application has no spare replicas, stop and coordinate with the owner.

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
Expected all Kubernetes versions target, API ready, service resolves and responds. Verify apt hold, CNI, runtime and storage support, monitoring if installed. Record before/after versions. Repeat the cross-worker networking smoke test from Lab 04 whenever micro-worker capacity permits, because one Service test may use a same-node backend. No downgrade cleanup: retain upgraded cluster. Versioned docs: https://v1-36.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ ; https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/ ; https://kubernetes.io/releases/version-skew-policy/


## Exercise 7 - Complete the round and decide whether to repeat

On the master:

~~~bash
kubectl version
kubectl get nodes -o custom-columns=NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion
kubectl get nodes
kubectl get pods -n kube-system -o wide
kubectl get ds -A
kubectl get --raw='/readyz?verbose'
~~~

On each node:

~~~bash
kubeadm version
dpkg-query -W kubeadm kubelet kubectl
sudo apt-mark showhold
sudo systemctl is-active kubelet containerd
~~~

Confirm API server and all three kubelets are at the selected patch, kubeadm and kubectl packages match, nodes are Ready and uncordoned, kube-system is healthy, CNI DaemonSet shows expected Ready counts, and the Service and DNS tests passed. Investigate abnormal warnings and verify any retained application/storage add-on. Keep each verified snapshot protected and take a fresh one at the start of the next round. If any gate fails, stop. Never begin another minor upgrade on a partially upgraded cluster.

After Round 1 change the target to v1.37 in the worksheet and repeat Exercises 1–7 from the new cluster state. After Round 2 either stop at v1.37 (normal for the current Calico matrix) or repeat for v1.38 with verified support and instructor approval. If not approved, discuss the target repo, patch, pause image discovery, runtime requirements and sequence without altering the cluster.

### Compare upgrade strategies

| Strategy | When used | Classroom example |
|---|---|---|
| Patch upgrade | Apply fixes within a minor | 1.35.x -> 1.35.12, same repository |
| Sequential minor upgrade | Advance one minor at a time | 1.35 -> 1.36 -> 1.37; conditional 1.38 |
| Rolling node maintenance | Preserve remaining worker capacity | Drain, upgrade and uncordon one worker at a time |
| HA control-plane rolling upgrade | Multiple API servers with etcd quorum | Lab 24 design; not possible on our one-master cluster |
| Blue/green cluster replacement | Provision separate cluster and migrate workload traffic | Higher cost; not part of this lab |

Deployment rolling updates (Lab 07) change application Pod templates and ReplicaSets. Rolling cluster upgrades change Kubernetes control-plane and node components. Neither guarantees zero downtime when capacity, local-volume dependencies or single-control-plane topology prevent it.

### Official version-specific references

- 1.35 -> 1.36: https://v1-36.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- 1.36 -> 1.37: https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- 1.37 -> 1.38: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- Worker procedure: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/
- APT repository: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/
- Version skew: https://kubernetes.io/releases/version-skew-policy/
- Runtime requirements: https://kubernetes.io/docs/setup/production-environment/container-runtimes/
- Containerd support: https://containerd.io/releases/
- Calico compatibility: https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements
- Release history: https://kubernetes.io/releases/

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

If the verification client is still present and has not yet been cleaned up, wait for completion or inspect its status before logs:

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

Knowledge check: Why separate kubeadm, kubelet and kubectl? Why upgrade control plane before worker kubelet? Why not skip from 1.35 to 1.38? Why might a newly released Kubernetes version still be unsuitable for the current CNI/runtime? Why pin APT version and re-hold packages? Why check PDB before drain? Why wait Ready before uncordon? Does upgrading Kubernetes automatically upgrade Calico/containerd? Why back up application data as well as etcd? What should you do on preflight failure? Why no blind downgrade?
