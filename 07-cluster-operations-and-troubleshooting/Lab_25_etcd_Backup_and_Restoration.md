# Lab 25 — etcd Backup and Restoration

**Level:** Intermediate/advanced CKA  
**Environment:** Single-control-plane Kubernetes v1.35 kubeadm on Ubuntu 24.04 with stacked etcd, containerd, Calico; 30 GiB control-plane disk.  
**Goal:** Identify live etcd and certificates, take and verify a snapshot, practice offline restore into a new directory, and understand the approved full-cluster recovery procedure.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — etcd and API server.
- [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) — HA/quorum concepts (design only).
- [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md) — Maintenance safety and health checks.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — ConfigMap evidence exercise.

**Related topics / optional prerequisites:**

- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Application filesystem backup is separate.
- [Lab 26 - Kubeadm cluster upgrade](Lab_26_Kubeadm_Cluster_Upgrade.md) — Verified snapshot required before upgrade.
- [Lab 27 - Kubernetes troubleshooting](Lab_27_Kubernetes_Troubleshooting.md) — Read-only control-plane diagnostics.

[Back to the lab library](../README.md)

## 1. What does etcd store?

~~~text
kubectl -> API server -> etcd (persistent cluster API state)
                           |
                 Pods, Deployments, Services,
                 Secrets, ConfigMaps, PV/PVC objects, ...
                           |
                      snapshot.db

application data -> mounted filesystem / database / EBS/EFS
                   (not copied into snapshot.db)
~~~

An etcd snapshot stores Kubernetes state, not container image layers or contents of mounted storage. Losing etcd can lose desired state and metadata even if external disks or containers remain. Restoring old state rewinds API objects, not real-world external actions, application writes, AWS resources or filesystem contents. Protect sensitive snapshots with restrictive ownership and encrypted off-node storage.

| Term | Meaning |
|---|---|
| Revision | Monotonically increasing etcd write revision |
| Snapshot | Point-in-time consistent database image |
| etcdctl | Online client (health, membership, snapshot save) |
| etcdutl | Offline database utility (snapshot status/restore) |
| RPO | Maximum acceptable data loss; snapshot age contributes |
| RTO | Maximum acceptable service recovery time |
| Quorum | Majority of voting members; one-member training cluster has no redundancy |

Real example: Accidentally deleted a namespace. An etcd snapshot might allow recovery of old API metadata, but restoring it rewinds all other cluster changes too. Typically evaluate targeted application backup/restore first, rather than rolling back the entire cluster.

### Safety gate

The online snapshot and offline directory-only restoration are appropriate for practice on an authorized training cluster. Switching live data, stopping control-plane static Pods and deleting evidence are permitted **only for a disposable, instructor-approved, single-member lab**. Take fresh backups and stop participant work first. Do not use this procedure on a multi-member HA cluster. Verify disk space, snapshot integrity, actual hostPath and TLS flags before any state changes. Never copy or print private keys or snapshot contents. Save the exact backup path and original manifest/data directory names securely.

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get pods -n kube-system -o wide
sudo df -h /
sudo du -sh /var/lib/etcd
~~~

The du path assumes kubeadm's usual host data path; inspect actual etcd manifest before relying on it. Ensure enough capacity for snapshot, original data and a separate restored database. No large synthetic data should be generated on this 30 GiB disk.

## Overview and safety
etcd is Kubernetes' consistent key-value database. It stores API object state, including Secrets; it does NOT back up application volume data. A snapshot is sensitive and restoring rolls back the entire cluster state. **Run restore only on a disposable single-control-plane training cluster with instructor approval.** All participants must stop work before restoration. Production requires tested recovery procedures, separate encrypted backups and coordinated HA restore. Do not perform this demonstration on shared or business clusters.

## Exercise 1 — Identify actual etcd runtime and TLS settings
Run on master:
~~~bash
kubectl get pods -n kube-system -l component=etcd -o wide
sudo grep -E 'image:|--name=|--data-dir=|--initial-cluster=|--initial-advertise-peer-urls=|--listen-client-urls=|--cert-file=|--key-file=|--trusted-ca-file=' /etc/kubernetes/manifests/etcd.yaml
sudo ls /etc/kubernetes/pki/etcd
sudo crictl ps --name etcd
~~~
kubeadm stacked etcd usually uses HTTPS localhost:2379 and client credentials healthcheck-client.crt/key plus CA. Inspect actual arguments, data-dir and name. Do not print keys. etcdctl interacts with online service; etcdutl operates offline snapshots. etcd 3.6 removed snapshot restore/status from etcdctl; use etcdutl.

## Exercise 2 — Install matching tools if absent
~~~bash
command -v etcdctl
command -v etcdutl
etcdctl version
etcdutl version
~~~
If absent or incompatible, download the official etcd release for the running etcd major/minor/version. kubeadm image suffix e.g. 3.6.x-0 is packaging; upstream version is v3.6.x. Confirm exact artifact for architecture; this example uses amd64.
~~~bash
uname -m
ETCD_VERSION=vREPLACE_WITH_EXACT_UPSTREAM_VERSION
mkdir -p ~/etcd-lab-tools
cd ~/etcd-lab-tools
curl -fL "https://github.com/etcd-io/etcd/releases/download/$ETCD_VERSION/etcd-$ETCD_VERSION-linux-amd64.tar.gz" -o etcd.tar.gz
~~~
Verify release checksum/signature according to official release before extracting. For ARM select matching arm64 assets.
~~~bash
tar -xzf etcd.tar.gz
sudo install -m 0755 "etcd-$ETCD_VERSION-linux-amd64/etcdctl" /usr/local/bin/etcdctl
sudo install -m 0755 "etcd-$ETCD_VERSION-linux-amd64/etcdutl" /usr/local/bin/etcdutl
etcdctl version
etcdutl version
~~~
Don't replace existing tools on shared hosts without approval. Confirm version matches running etcd. Use full path if PATH differs under sudo.

## Exercise 3 — Take an online snapshot

> **Related lab:** Complete the ConfigMap creation exercise in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) and maintenance preflight in [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md). Record snapshot status before proceeding.
~~~bash
kubectl create ns lab25
kubectl create configmap evidence -n lab25 --from-literal=state=before-backup
kubectl get cm evidence -n lab25
RUN_DIR="/root/lab25-etcd-$(date +%Y%m%d-%H%M%S)"
echo "$RUN_DIR"
sudo install -d -m 0700 "$RUN_DIR"
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key endpoint health
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key snapshot save "$RUN_DIR/snapshot.db"
sudo chmod 600 "$RUN_DIR/snapshot.db"
sudo etcdutl snapshot status "$RUN_DIR/snapshot.db" -w table
sudo sha256sum "$RUN_DIR/snapshot.db"
~~~
If the endpoint differs use its actual address and matching TLS credentials from manifest. Expected health success, snapshot revision/hash/keys/size. A checksum verifies file integrity on transfer, not access security. Store encrypted off-node backup in real practice. Preserve pre-existing snapshots using unique names; do not overwrite. If not doing any restore, the safe lab ends here; delete lab25 namespace. The offline option below does not interrupt the running cluster.

### Understand the TLS arguments

- --endpoints selects the actual HTTPS etcd member/client address, typically 127.0.0.1:2379 on a stacked control plane.
- --cacert establishes trust in the etcd CA.
- --cert and --key identify the authorized client certificate pair.
- endpoint health verifies online reachability, not complete disaster-recovery readiness.
- snapshot save streams a consistent database into the indicated path.
- etcdutl snapshot status reads revision, key count, size and hash offline.
- sha256sum can verify an exact file transfer, but does not protect confidentiality.

RUN_DIR is intentionally unique per run. Record its exact printed value, keep the same Bash session or set the variable to the actual recorded path in a new session. Do not use an old or guessed run directory. Check:

~~~bash
echo "$RUN_DIR"
sudo ls -ld "$RUN_DIR"
sudo ls -l "$RUN_DIR/snapshot.db"
sudo etcdutl snapshot status "$RUN_DIR/snapshot.db" -w table
~~~

If a backup is created successfully, record the snapshot revision and SHA256 separately from private credentials. A snapshot should also be restored/tested to verify that a recovery procedure works.

## Exercise 3B - Offline restore practice without touching live etcd

This exercise restores the snapshot to a unique private directory. It does not replace the live data directory, start a second etcd server or change API state. Choose only if the control-plane disk has sufficient room.

~~~bash
sudo test ! -e "$RUN_DIR/offline-restore"
sudo etcdutl snapshot restore "$RUN_DIR/snapshot.db" --data-dir "$RUN_DIR/offline-restore"
sudo ls -la "$RUN_DIR/offline-restore"
sudo du -sh "$RUN_DIR/offline-restore"
kubectl get cm evidence -n lab25
kubectl get --raw='/readyz?verbose'
~~~

Only execute restore if the test succeeds and snapshot status verified. The restored offline files are cluster state and must be protected like the snapshot. No API or etcd restart is necessary. The live cluster remains healthy because the location watched by the running etcd did not change. This is safer than conducting a full state rollback on a shared cluster. It validates the restore command and snapshot as an offline exercise, but does not prove a recovered control plane would boot and serve correctly. Retain or securely remove the private practice files under the agreed retention plan only.

~~~text
live etcd (/var/lib/etcd)   ---- snapshot save --->  RUN_DIR/snapshot.db
          |                                             |
          |                              etcdutl restore (offline)
          |                                             |
          |                                  RUN_DIR/offline-restore
          |
       unchanged; API remains available
~~~

## Exercise 4 — Instructor-only offline recovery

> **Related lab:** Read quorum and topology in [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md). Only this optional section changes live state; a verified snapshot/offline practice is sufficient preparation for [Lab 26 - Kubeadm cluster upgrade](Lab_26_Kubeadm_Cluster_Upgrade.md).
Ensure snapshot status successful, root disk sufficient for original + restored etcd data, kubeadm config and static manifests backed up securely. Confirm this is single etcd member only:
~~~bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key member list -w table
kubectl delete cm evidence -n lab25
kubectl get cm evidence -n lab25
~~~
Expected NotFound. Set NAME and PEER based on actual etcd manifest, e.g. name of master and https://PRIVATE_MASTER_IP:2380. Set these before offline recovery:
~~~bash
NAME=REPLACE_WITH_ETCD_MEMBER_NAME
PEER=https://REPLACE_WITH_PRIVATE_MASTER_IP:2380
~~~
The API must be stopped before restoring. Move static manifests to a dedicated directory OUTSIDE /etc/kubernetes/manifests, leaving kubelet running so it removes containers. Do not use backup files inside manifest directory.
~~~bash
sudo install -d -m 0700 "$RUN_DIR/manifests-off"
sudo cp -a /etc/kubernetes/manifests "$RUN_DIR/manifests-original"
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml "$RUN_DIR/manifests-off/"
sudo mv /etc/kubernetes/manifests/kube-controller-manager.yaml "$RUN_DIR/manifests-off/"
sudo mv /etc/kubernetes/manifests/kube-scheduler.yaml "$RUN_DIR/manifests-off/"
sudo mv /etc/kubernetes/manifests/etcd.yaml "$RUN_DIR/manifests-off/"
sudo crictl ps
~~~
Wait until all four containers are stopped; kubectl unavailable is expected. Never continue while etcd/API instances are active. Verify /var/lib/etcd is actual host data directory; if not adapt paths with instructor. Restore into a fresh unused directory, not existing data:
~~~bash
sudo etcdutl snapshot restore "$RUN_DIR/snapshot.db" --name "$NAME" --initial-cluster "$NAME=$PEER" --initial-advertise-peer-urls "$PEER" --initial-cluster-token lab25-recovery --data-dir /var/lib/etcd-lab25-restored --bump-revision 1000000000 --mark-compacted
~~~
The revision bump and mark-compacted invalidate stale Kubernetes informer watches after restoring an earlier snapshot. Choose sufficient bump for real clusters; these flags require supported etcdutl version. Stop if restore fails. Preserve original directory and use original hostPath so no manifest change needed:
~~~bash
sudo ls -ld /var/lib/etcd /var/lib/etcd-lab25-restored
sudo test ! -e /var/lib/etcd-lab25-original
~~~
If test succeeds and instructor confirms paths, switch:
~~~bash
sudo mv /var/lib/etcd /var/lib/etcd-lab25-original
sudo mv /var/lib/etcd-lab25-restored /var/lib/etcd
sudo mv "$RUN_DIR/manifests-off/etcd.yaml" /etc/kubernetes/manifests/
sudo crictl ps --name etcd
~~~
Wait for etcd and verify endpoint health using Exercise 3 flags. If failure, do not start API; inspect logs and instructor restore old data/manifest. When healthy:
~~~bash
sudo mv "$RUN_DIR/manifests-off/kube-apiserver.yaml" /etc/kubernetes/manifests/
sudo mv "$RUN_DIR/manifests-off/kube-controller-manager.yaml" /etc/kubernetes/manifests/
sudo mv "$RUN_DIR/manifests-off/kube-scheduler.yaml" /etc/kubernetes/manifests/
kubectl get --raw='/readyz?verbose'
kubectl get nodes
kubectl get pods -A
kubectl get cm evidence -n lab25 -o yaml
~~~
Expected evidence returns (state before-backup). Verify all nodes, controllers, CNI, Service DNS and workloads before allowing new activity. Restart kubelet on nodes one at a time if necessary per recovery guidance; wait Ready. All changes since snapshot are rolled back in API, but external storage/application side effects are not undone. Original data remains available for instructor rollback; do not delete until recovery verified. For HA restore use official multi-member procedure, not this one.

## Full recovery checkpoints and fallback plan

~~~text
snapshot verified -> stop API/controller/scheduler/etcd static Pods
         -> wait until all stopped
         -> restore to NEW directory
         -> preserve original live data
         -> switch approved data path
         -> start etcd alone, health check
         -> start API + controllers, readiness
         -> verify evidence, nodes, DNS, apps and storage
~~~

Before switching, verify all exact names and paths, the hostPath mapping in the etcd static manifest and that the restore destination and original-backup destination do not exist. If any mismatch or command fails, stop before moving further files. Preserve the original data, and keep the original static manifests outside the watched directory. A failure before data switching should be handled by an instructor restoring the original manifests, provided original data is still intact. After switching, if etcd fails, do not start API against it; investigate local container logs and have the instructor carefully restore the original stopped data/manifest arrangement. Do not delete either data directory or try repeated live member creation. Recovery decisions depend on the exact failure and backup state.

Restoring an older snapshot can lower the observed revisions of caches and watchers. The etcd v3.6 recovery documentation recommends revision bump plus mark-compacted for Kubernetes to invalidate stale informer watches. A fixed large bump in this lab is illustrative; a production value should be chosen based on snapshot age and actual write rate. Do not use skip-hash-check for an ordinary snapshot taken via etcdctl.

## Troubleshooting and CKA assessment

| Symptom | Likely check |
|---|---|
| etcdctl connection refused | actual endpoint and running etcd container |
| x509 error | CA, client certificate/key pairing, expiration, endpoint SAN |
| snapshot save fails | online health, TLS authorization, writable destination and space |
| snapshot status fails | utility version, wrong path, file corruption |
| restore directory already exists | use an unused directory, do not overwrite |
| API unreachable while static manifests off | expected during approved offline restore |
| etcd after switch unhealthy | stop; inspect local logs, peer/name/hostPath, original-data rollback plan |
| evidence missing after healthy restore | check exact snapshot and namespace; confirm actual revision and restore path |
| Pods not ready after API returns | check CNI, kubelet, controllers and external volumes |

~~~bash
sudo crictl ps -a --name etcd
sudo journalctl -u kubelet -n 60 --no-pager
sudo ls -ld /etc/kubernetes/manifests
~~~

Use actual container ID from crictl ps -a with sudo crictl logs CONTAINER_ID. Don't print private keys, raw etcd data, tokens or sensitive logs. In a stopped API situation kubectl cannot diagnose the control-plane containers through API; local runtime and kubelet logs matter.

**40-mark practice:** identify member image and endpoint/TLS arguments (8); check health and save a unique secure snapshot (8); verify status and checksum (8); restore into a new offline directory without modifying live data (8); diagram safe full recovery order and explain why application storage is not restored (8). A destructive live recovery is not required to pass.

Knowledge check: what is the difference between etcdctl and etcdutl? Why protect the backup? Why use a fresh data directory? What does a restored revision mean? Why keep manifests outside the static-Pod directory? Why bring etcd back before the API? What is the difference between RPO and RTO? Why is etcd snapshot not a backup of EFS/EBS data?

## Practice
Explain snapshot status, backup vs restore, TLS flags, why API outage occurs, why volume data is not backed up. Delete lab25 namespace once recovery verified; retain protected snapshots only per agreed retention. References: https://etcd.io/docs/v3.6/op-guide/recovery/ ; https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/

