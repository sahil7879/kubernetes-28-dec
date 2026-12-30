# Lab 25 — etcd Backup and Restoration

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
~~~bash
kubectl create ns lab25
kubectl create configmap evidence -n lab25 --from-literal=state=before-backup
kubectl get cm evidence -n lab25
sudo install -d -m 0700 /root/lab25-etcd
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key endpoint health
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key snapshot save /root/lab25-etcd/snapshot.db
sudo chmod 600 /root/lab25-etcd/snapshot.db
sudo etcdutl snapshot status /root/lab25-etcd/snapshot.db -w table
sudo sha256sum /root/lab25-etcd/snapshot.db
~~~
If the endpoint differs use its actual address and matching TLS credentials from manifest. Expected health success, snapshot revision/hash/keys/size. A checksum verifies file integrity on transfer, not access security. Store encrypted off-node backup in real practice. Preserve pre-existing snapshots using unique names; do not overwrite. If not doing restore, the safe lab ends here; delete lab25 namespace.

## Exercise 4 — Instructor-only offline recovery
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
sudo install -d -m 0700 /root/lab25-etcd/manifests-off
sudo cp -a /etc/kubernetes/manifests /root/lab25-etcd/manifests-original
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/lab25-etcd/manifests-off/
sudo mv /etc/kubernetes/manifests/kube-controller-manager.yaml /root/lab25-etcd/manifests-off/
sudo mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/lab25-etcd/manifests-off/
sudo mv /etc/kubernetes/manifests/etcd.yaml /root/lab25-etcd/manifests-off/
sudo crictl ps
~~~
Wait until all four containers are stopped; kubectl unavailable is expected. Never continue while etcd/API instances are active. Verify /var/lib/etcd is actual host data directory; if not adapt paths with instructor. Restore into a fresh unused directory, not existing data:
~~~bash
sudo etcdutl snapshot restore /root/lab25-etcd/snapshot.db --name "$NAME" --initial-cluster "$NAME=$PEER" --initial-advertise-peer-urls "$PEER" --initial-cluster-token lab25-recovery --data-dir /var/lib/etcd-lab25-restored --bump-revision 1000000000 --mark-compacted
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
sudo mv /root/lab25-etcd/manifests-off/etcd.yaml /etc/kubernetes/manifests/
sudo crictl ps --name etcd
~~~
Wait for etcd and verify endpoint health using Exercise 3 flags. If failure, do not start API; inspect logs and instructor restore old data/manifest. When healthy:
~~~bash
sudo mv /root/lab25-etcd/manifests-off/kube-apiserver.yaml /etc/kubernetes/manifests/
sudo mv /root/lab25-etcd/manifests-off/kube-controller-manager.yaml /etc/kubernetes/manifests/
sudo mv /root/lab25-etcd/manifests-off/kube-scheduler.yaml /etc/kubernetes/manifests/
kubectl get --raw='/readyz?verbose'
kubectl get nodes
kubectl get pods -A
kubectl get cm evidence -n lab25 -o yaml
~~~
Expected evidence returns (state before-backup). Verify all nodes, controllers, CNI, Service DNS and workloads before allowing new activity. Restart kubelet on nodes one at a time if necessary per recovery guidance; wait Ready. All changes since snapshot are rolled back in API, but external storage/application side effects are not undone. Original data remains available for instructor rollback; do not delete until recovery verified. For HA restore use official multi-member procedure, not this one.

## Practice
Explain snapshot status, backup vs restore, TLS flags, why API outage occurs, why volume data is not backed up. Delete lab25 namespace once recovery verified; retain protected snapshots only per agreed retention. References: https://etcd.io/docs/v3.6/op-guide/recovery/ ; https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/

