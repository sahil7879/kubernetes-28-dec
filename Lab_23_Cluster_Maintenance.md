# Lab 23 — Kubernetes Cluster Maintenance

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

## Exercise 3 — PDB and drain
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

## Exercise 4 — Join token and optional replacement worker
~~~bash
sudo kubeadm token list
sudo kubeadm token create --ttl 30m --print-join-command
~~~
Keep token private. Join with generated command on a separately prepared VM using Lab 4 prereqs; only instructor if budget allows. Do not add VMs during shared training without approval. Verify Ready with kubectl get nodes; revoke temporary token using sudo kubeadm token delete TOKEN_ID.

To retire an approved, disposable worker only: drain and confirm no persistent/local data, then on that worker SSH session verify hostname; execute sudo kubeadm reset (requires confirmation). On master kubectl delete node EXACT_RETIRED_WORKER_NAME. Reset is destructive and does not clean all CNI state; use a fresh VM for replacement rather than experimenting on the existing cluster.

## Exercise 5 — Certificate inspection
On master:
~~~bash
sudo kubeadm certs check-expiration
sudo ls /etc/kubernetes/pki
kubectl get csr
~~~
Client/server certificates expire; kubeadm can renew managed certificates. Do not renew merely to demonstrate; instructor should follow kubeadm certificate guide and restart affected static Pods when genuinely needed, then update clients using old admin kubeconfig. Don't print private keys.

## Practice and cleanup
Explain cordon vs drain, why drain blocked, why PDB needs spare capacity, how join token expires. Ensure worker schedulable:
~~~bash
kubectl uncordon "$W1"
kubectl delete ns lab23
kubectl get nodes
~~~
References: https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/ ; https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/

