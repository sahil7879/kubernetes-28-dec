# Lab 26 — Upgrade Kubernetes using kubeadm

## Overview
Upgrade a v1.35 kubeadm cluster on Ubuntu 24.04 to the next minor v1.36 using official pkgs.k8s.io packages. Do not skip minor versions. If starting version differs, select the next supported minor or patch and matching instructions. This is a disruptive instructor-approved exercise; single control plane may become temporarily unavailable. Never run during other participants' work. Complete Lab 25 backup first. Do not upgrade Docker/containerd/CNI blindly alongside Kubernetes; validate their compatibility.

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
Run the following on EACH node, when that node is ready for its upgrade. Inspect current file location from Lab 4:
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

## Exercise 4 — Drain master and update kubelet/kubectl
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
kubectl uncordon "$MASTER"
kubectl get nodes -o wide
~~~
Wait Ready. Node version now target (workers may still be old, allowable transitional skew). If node fails, inspect sudo journalctl -u kubelet -n 100, runtime, disk and network. No blind downgrade.

## Exercise 5 — Upgrade worker 1, then worker 2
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
kubectl uncordon "$W1"
kubectl wait --for=condition=Ready node/"$W1" --timeout=180s
~~~
Repeat same process on worker2, substituting correct name and its SSH session. Never drain both at once. kubeadm upgrade node updates node kubelet configuration, not entire cluster. 
If failed, pause upgrade, inspect logs and consult official recovery; don't run kubeadm reset or restore etcd from another version as a generic fix.

## Exercise 6 — Verify completed cluster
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
kubectl logs client -n lab26
kubectl delete ns lab26
~~~
Expected all Kubernetes versions target, API ready, service resolves and responds. Verify apt hold, CNI, runtime and storage support, monitoring if installed. Record before/after versions. No downgrade cleanup: retain upgraded cluster. Versioned docs: https://v1-36.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ ; https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/ ; https://kubernetes.io/releases/version-skew-policy/

