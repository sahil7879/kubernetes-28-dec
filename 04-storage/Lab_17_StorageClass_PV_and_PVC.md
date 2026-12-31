# Lab 17 - Kubernetes Storage: StorageClasses, PersistentVolumes and PersistentVolumeClaims

**Level:** Beginner to intermediate (CKA)  
**Environment:** Self-managed Kubernetes v1.35 kubeadm cluster, Ubuntu 24.04, containerd, Calico, AWS EC2, us-east-1  
**Objective:** Understand storage persistence, static and dynamic provisioning, binding, access modes, reclaim policies, local storage and AWS remote storage.

| Node | EC2 type | RAM | Existing root disk |
|---|---|---|---|
| master | t3.medium | 4 GiB | 30 GiB |
| worker1 | t3.micro | 1 GiB | 15 GiB |
| worker2 | t3.micro | 1 GiB | 15 GiB |

The local exercises use an existing directory on worker1, not a newly formatted disk. The AWS EFS exercise requires a new, dedicated EFS file system; the optional AWS EBS exercise dynamically creates a small gp3 volume. Both AWS resources can incur charges until removed.

**Lab order:** Local storage first, shared remote storage with Amazon EFS second, optional EBS CSI dynamic provisioning last. No Ingress, StatefulSets, Helm or other unrelated application topics are necessary. The exercises use lightweight BusyBox containers and are performed sequentially. The 1 GiB workers are already below kubeadm's recommended 2 GB RAM; do not add workloads if nodes are under pressure.

All kubectl commands run on the master as the configured Ubuntu user. Commands for worker hosts and AWS Console are explicitly indicated. Use a dedicated training AWS environment and instructor-approved permissions.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working cluster and SSH access.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod volume mounts and YAML.

**Related topics / optional prerequisites:**

- [Lab 03 - Docker networking and volumes](../00-docker-foundations/Lab_03_Docker_Networking_and_Volumes.md) — Docker volume analogy.
- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Node affinity for local PVs.
- [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) — Required only for optional EBS CSI Kustomize step.
- [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md) — StatefulSet persistent storage.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Drain with local storage.
- [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) — API state vs application data backup.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — PVC binding faults.

[Back to the lab library](../README.md)

## 1. Why does Kubernetes need persistent storage?

Imagine a web application that accepts user-uploaded documents, or a database that stores customer records. A container's writable layer is associated with the life of that container. If Kubernetes creates a replacement container, files stored only in the old writable layer are not available to the replacement.

```text
Without persistent storage:

   Pod A   -> writes orders.txt into container filesystem
      X    -> Pod deleted / replaced
   Pod B   -> starts with a new container filesystem

With persistent storage:

   Pod A   -> writes orders.txt to mounted storage
      X    -> Pod deleted / replaced
   Pod B   -> mounts the same storage and reads orders.txt
```

Persistent storage separates the data lifecycle from the Pod lifecycle. Persistence does not automatically mean backup, replication, or protection against deleting the underlying disk.

### 1.1 Important storage options

| Option | Purpose | Survives Pod deletion? |
|---|---|---|
| Container writable layer | Container-specific temporary files | No |
| emptyDir | Scratch directory shared by containers in the same Pod | No; survives container restarts within the same Pod |
| hostPath | Direct access to a directory on a particular worker | Host files remain, but another node has a different filesystem |
| Local PersistentVolume | Scheduler-aware access to storage on a particular node | Yes, while the underlying data exists |
| Amazon EFS | Shared network file storage | Yes, until data/file system is deleted |
| Amazon EBS | Network-attached block storage formatted for the application | Yes, until volume is deleted |

In our AWS cluster the existing worker root disk is itself backed by EBS. The term local in this lab means **node-local access via the mounted Linux filesystem**, not EC2 instance-store hardware. A local PV cannot automatically move that directory to another worker.

## 2. Understand StorageClass, PV and PVC

```text
                  StorageClass
           storage type / provisioning policy
                         |
                         v
 POD ---> PVC  <======>  PV  ---> Actual storage
       request          resource    local directory
                                     EFS / EBS
```

| Object | Scope | Meaning |
|---|---|---|
| StorageClass (SC) | Cluster-wide | Describes a storage offering and provisions through a named provisioner, if one is configured. |
| PersistentVolume (PV) | Cluster-wide | Represents an existing storage resource in Kubernetes. It contains capacity, supported access modes and the storage backend. |
| PersistentVolumeClaim (PVC) | Namespaced | Application's request for capacity, access mode, and storage class. |
| Pod | Namespaced | Uses the PVC by name and mounts it at a container path. |

Think of a PV as an available storage resource and a PVC as an application requesting one. Kubernetes binds a compatible PV and PVC. A binding is one-to-one; multiple Pods may share a single claim where the access mode and backend permit it.

### 2.1 Static vs dynamic provisioning

| Static provisioning | Dynamic provisioning |
|---|---|
| Administrator prepares storage first and creates a PV. | Administrator configures a StorageClass and a provisioner. |
| PVC binds to an available compatible PV. | Provisioner creates storage and PV to satisfy a PVC. |
| Useful for pre-existing directories, disks and NFS shares. | Useful for applications requesting new cloud disks on demand. |

A StorageClass alone does not create disks. Its provisioner must actually exist and support the chosen storage backend.

### 2.2 Access modes

| Mode | Short form | Meaning |
|---|---|---|
| ReadWriteOnce | RWO | Read/write from one node at a time. Multiple Pods on that node may use it. |
| ReadOnlyMany | ROX | Read-only mounting from many nodes when the backend supports it. |
| ReadWriteMany | RWX | Read/write mounting from many nodes. |
| ReadWriteOncePod | RWOP | Read/write access by one Pod in the cluster; supported for compatible CSI volumes. |

Access modes are used for matching and mounting capabilities. They are not a substitute for file permissions. To mount without write access, use readOnly where applicable.

### 2.3 Binding modes and reclaim policies

| Field | Value | Behavior |
|---|---|---|
| volumeBindingMode | Immediate | Bind/provision once a PVC is created when possible. |
| volumeBindingMode | WaitForFirstConsumer | Delay binding/provisioning until a Pod needs the claim, so the scheduler can consider topology. |
| persistentVolumeReclaimPolicy / reclaimPolicy | Retain | Keep storage when the claim is deleted; manual reclamation is required. |
| persistentVolumeReclaimPolicy / reclaimPolicy | Delete | For supported dynamic storage, delete the PV and its underlying storage when the claim is removed. |

A statically created PV has its own reclaim policy. The StorageClass reclaim policy determines the initial policy on dynamically created PVs. Retain does not protect against manual deletion of the actual AWS resource.

### 2.4 Volume modes

- Filesystem: mounts a filesystem directory inside the container (all exercises use this).
- Block: exposes a raw block device to the container for compatible storage; not needed in this beginner lab.

### 2.5 StorageClass selection: omitted versus explicitly empty

These are not equivalent:

| Claim field | Meaning |
|---|---|
| storageClassName: local-training (example) | Request the exact named class |
| storageClassName: "" | Explicitly request storage with no class (do not default it) |
| storageClassName omitted | May receive the cluster's default StorageClass, including retroactive default assignment where applicable |

Inspect the existing cluster before creating claims:

~~~bash
kubectl get storageclass
kubectl get pvc -A
kubectl get pv -o wide
~~~

A plain kubeadm cluster may have no default StorageClass. Do not make a training class the cluster default, because that changes behavior for other workloads. Explicit class names are used throughout these exercises. An unclassed static PV can match a claim with an explicit empty string when capacity, access mode, volume mode and other requirements agree.

### How binding and mounting happen

~~~text
Static local:
administrator creates directory and PV
      |
PVC requests class + capacity + access mode
      |
WaitForFirstConsumer -> scheduler selects compatible node/PV
      |
PV and PVC bind -> kubelet mounts existing node directory

Dynamic EBS:
PVC requests class using CSI provisioner
      |
scheduler identifies eligible zone when WaitForFirstConsumer
      |
CSI provisioner requests cloud volume and creates PV
      |
CSI attach to eligible EC2 node -> node driver mounts volume in Pod
~~~

Observe resource transitions independently. Bound means the claim has a PV; it does not mean that a Pod has successfully mounted it. A Pod may be Pending because of scheduling or ContainerCreating because of attach/mount issues even after binding.

A local directory PV's capacity field is a Kubernetes matching declaration, not a filesystem partition or hard consumption limit. Writing 1 GiB to a PV declared 100Mi may still consume node disk if the filesystem has space; do not test that on these 15 GiB workers. Use only tiny files. A provisioned cloud disk has an actual storage device capacity. The underlying filesystem and backend ultimately determine usable space.

Access modes also do not enforce application-level authorization or replace filesystem permissions. ReadWriteOnce means mounting read-write on one node and can allow multiple Pods on that node; ReadWriteOncePod is a CSI-specific mode limiting the volume to a single Pod where supported. ReadWriteMany generally enables mounting by multiple nodes using a capable backend. Never assume that multiple writers can safely update the same database files without a database-supported architecture.

## 3. Prepare the Kubernetes environment

On the master:

```bash
kubectl get nodes -o wide
kubectl get nodes -L kubernetes.io/hostname
kubectl get storageclass
kubectl get pv
kubectl get pvc -A
kubectl create namespace lab-storage
mkdir -p ~/cka-labs/lab17
cd ~/cka-labs/lab17
```

- Verify all nodes are Ready.
- Identify the exact hostname **label values** for worker1 and worker2. This guide uses worker1 and worker2; substitute your actual values in node selectors and PV node affinity.
- Inspect the existing cluster-wide PVs and classes. A plain kubeadm installation may have no StorageClass by default; this is normal.
- Use the dedicated lab-storage namespace for Pods and claims. The YAML includes its namespace.
- Do not modify or delete any existing PV or StorageClass belonging to other applications.

On both worker hosts:

```bash
df -h /
free -h
```

Check that root filesystems have enough space (preferably at least 2 GiB free before continuing), and that memory pressure is not present. Use tiny text files only. Never create a large test file to fill the 15 GiB disk.

## Part A - Local Kubernetes storage

## 4. Demonstrate ephemeral storage with emptyDir

Create emptydir-pod.yaml on the master:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-demo
  namespace: lab-storage
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: scratch
      mountPath: /data
  volumes:
  - name: scratch
    emptyDir: {}
```

```bash
kubectl apply -f emptydir-pod.yaml
kubectl wait --for=condition=Ready pod/emptydir-demo -n lab-storage --timeout=120s
kubectl exec -n lab-storage emptydir-demo -- sh -c 'echo "temporary data" > /data/note.txt'
kubectl exec -n lab-storage emptydir-demo -- cat /data/note.txt
```

Expected: temporary data.

`volumes` defines a Pod-level storage source and `volumeMounts` mounts the named source at /data in the container. Kubernetes creates the emptyDir when the Pod is assigned to a node.

Delete and recreate the Pod:

```bash
kubectl delete pod emptydir-demo -n lab-storage
kubectl apply -f emptydir-pod.yaml
kubectl wait --for=condition=Ready pod/emptydir-demo -n lab-storage --timeout=120s
kubectl exec -n lab-storage emptydir-demo -- ls -la /data
kubectl delete pod emptydir-demo -n lab-storage
```

The recreated Pod has a fresh emptyDir. note.txt is no longer there. Use emptyDir for temporary caches or scratch files, not durable application records.

## 5. Demonstrate a hostPath volume (node-local directory)

### 5.1 Prepare the directory on worker1 ONLY

Open an SSH session to worker1:

```bash
hostname
sudo mkdir -p /mnt/lab17-hostpath
sudo ls -ld /mnt/lab17-hostpath
```

This creates a dedicated directory on the worker's existing root disk. Do not mount the host root, /etc, or a system directory into a lab Pod.

### 5.2 Create the Pod on the master

Create hostpath-pod.yaml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-demo
  namespace: lab-storage
spec:
  nodeSelector:
    kubernetes.io/hostname: worker1
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: host-data
      mountPath: /data
  volumes:
  - name: host-data
    hostPath:
      path: /mnt/lab17-hostpath
      type: Directory
```

```bash
kubectl apply -f hostpath-pod.yaml
kubectl wait --for=condition=Ready pod/hostpath-demo -n lab-storage --timeout=120s
kubectl get pod hostpath-demo -n lab-storage -o wide
kubectl exec -n lab-storage hostpath-demo -- sh -c 'echo "hostPath data" > /data/host.txt'
```

On worker1, not the master:

```bash
sudo cat /mnt/lab17-hostpath/host.txt
```

Expected: hostPath data. The container wrote a file on the worker's host filesystem.

On master, replace the Pod:

```bash
kubectl delete pod hostpath-demo -n lab-storage
kubectl apply -f hostpath-pod.yaml
kubectl wait --for=condition=Ready pod/hostpath-demo -n lab-storage --timeout=120s
kubectl exec -n lab-storage hostpath-demo -- cat /data/host.txt
kubectl delete pod hostpath-demo -n lab-storage
```

The content survives because the Pod uses the same worker and directory. hostPath gives direct host access and does not tell the scheduler which node contains the data; this is why the example manually selects worker1. Use only the dedicated test path. In production, use appropriate storage and permissions rather than arbitrary hostPath mounts.

## 6. Static local PersistentVolume: prepare the backend

On worker1 ONLY:

```bash
sudo mkdir -p /mnt/lab17-local
sudo ls -ld /mnt/lab17-local
df -h /mnt/lab17-local
```

The directory exists on the 15 GiB root filesystem. We will advertise 1 GiB as the PV capacity, and request 512 MiB in the PVC. For a plain directory, these Kubernetes values are matching metadata; **they do not partition the disk or impose a 1 GiB filesystem quota**. Keep files small.

No formatting, additional disk or host filesystem modification is required.

## 7. Create a local StorageClass

Create local-sc.yaml on the master:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: lab-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
```

```bash
kubectl apply -f local-sc.yaml
kubectl get sc
kubectl describe sc lab-local
```

- kubernetes.io/no-provisioner means no automatic storage creation. We supply the PV ourselves.
- WaitForFirstConsumer waits for a Pod using the PVC before binding, allowing the scheduler to account for node location.
- Retain indicates the retention preference; the static PV below explicitly specifies its own policy.
- This is intentionally not marked as the default class, so other workloads are unaffected.

## 8. Create the static PersistentVolume

> **Related lab:** Review node affinity in [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) to understand why a local PV binds scheduling to a node.

Create local-pv.yaml:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab-local-pv
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: lab-local
  local:
    path: /mnt/lab17-local
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker1
```

```bash
kubectl apply -f local-pv.yaml
kubectl get pv
kubectl describe pv lab-local-pv
```

Expected state: Available.

| Field | Meaning |
|---|---|
| capacity.storage | Advertised PV size Kubernetes uses for matching |
| volumeMode | Mount as a filesystem |
| accessModes | Supported access mode (RWO) |
| persistentVolumeReclaimPolicy | Keep data after the claim is deleted |
| storageClassName | Class that matching claims must request |
| local.path | Existing filesystem directory on the worker |
| nodeAffinity | Tells scheduler exactly which node can use this local storage |

Unlike hostPath, a local PV must specify node affinity. The scheduler can then place a consuming Pod on the correct worker without a manually specified Pod node selector.

## 9. Create the PersistentVolumeClaim

Create local-pvc.yaml:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-claim
  namespace: lab-storage
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: lab-local
  resources:
    requests:
      storage: 512Mi
```

```bash
kubectl apply -f local-pvc.yaml
kubectl get pvc -n lab-storage
kubectl describe pvc local-claim -n lab-storage
kubectl get pv lab-local-pv
```

Expected PVC status: Pending (waiting for a first consumer), not a failure. The local PV remains Available until the scheduler binds the claim. The request of 512 MiB is compatible with the 1 GiB PV, provided the class, modes and topology match.

## 10. Use the PVC inside a Pod

Create local-pod.yaml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: local-app
  namespace: lab-storage
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: app-data
      mountPath: /data
  volumes:
  - name: app-data
    persistentVolumeClaim:
      claimName: local-claim
```

```bash
kubectl apply -f local-pod.yaml
kubectl wait --for=condition=Ready pod/local-app -n lab-storage --timeout=120s
kubectl get pv lab-local-pv
kubectl get pvc local-claim -n lab-storage
kubectl get pod local-app -n lab-storage -o wide
```

Expected observations:

- PV: Bound to lab-storage/local-claim.
- PVC: Bound to lab-local-pv.
- Pod: Running on worker1 even though we did not specify a Pod nodeSelector.

The PVC must be in the same namespace as the consuming Pod. The Pod refers to the PVC by name, not the PV name or the underlying directory.

Write data inside the Pod:

```bash
kubectl exec -n lab-storage local-app -- sh -c 'echo "Order 1001: completed" > /data/orders.txt'
kubectl exec -n lab-storage local-app -- cat /data/orders.txt
```

On worker1:

```bash
sudo cat /mnt/lab17-local/orders.txt
```

The output matches. The PVC connects the application's /data directory to the local storage.

## 11. Test persistence after Pod deletion

On master:

```bash
kubectl delete pod local-app -n lab-storage
kubectl get pvc local-claim -n lab-storage
kubectl apply -f local-pod.yaml
kubectl wait --for=condition=Ready pod/local-app -n lab-storage --timeout=120s
kubectl exec -n lab-storage local-app -- cat /data/orders.txt
```

The data still exists and the new Pod is scheduled to worker1. Deleting a standalone Pod does not delete its PVC. A new container image is not needed to recover the stored data.

### 11.1 Observe the node dependency (optional)

Create local-conflict-pod.yaml with the same manifest as local-pod.yaml, but set metadata.name to local-conflict and add the following under spec (at the same indentation as containers):

```yaml
  nodeSelector:
    kubernetes.io/hostname: worker2
```

```bash
kubectl apply -f local-conflict-pod.yaml
kubectl get pods -n lab-storage -o wide
kubectl describe pod local-conflict -n lab-storage
```

The second Pod should remain Pending because the bound PV has node affinity to worker1, not worker2. Look for a scheduling event about a node affinity conflict. Do not stop or drain any node to demonstrate this.

```bash
kubectl delete pod local-conflict -n lab-storage
```

## 12. Reclaim behavior of Retain

Delete the consuming Pod first, then the claim:

```bash
kubectl delete pod local-app -n lab-storage
kubectl delete pvc local-claim -n lab-storage
kubectl get pv lab-local-pv
```

The static PV should transition to Released (allow time for controller reconciliation). Its previous claim reference remains, so it is not automatically Available to a new claim. On worker1:

```bash
sudo cat /mnt/lab17-local/orders.txt
```

The underlying text file survives. In a real environment, an administrator must check ownership, preserve needed data, sanitize storage as appropriate and explicitly reclaim it before offering it to a new application.

For this lab, delete the now-unused PV and class on master:

```bash
kubectl delete pv lab-local-pv
kubectl delete storageclass lab-local
```

The directory and data are still on worker1 because the backend is manually managed. Do not delete anything outside the dedicated lab paths. We will clean them at the end.

### 12.1 PV states

| Phase | Explanation |
|---|---|
| Available | PV is not bound to a claim. |
| Bound | PV belongs to a specific PVC. |
| Released | Former claim deleted; storage not yet reclaimed. |
| Failed | Automatic reclamation failed (where applicable). |

A deleted PVC can remain Terminating if it is still referenced by a Pod. Kubernetes storage object protection exists to prevent unsafe removal. Delete the consuming Pod first instead of manually removing finalizers.


## Part B - Remote storage on AWS: Amazon EFS (recommended)

## 13. Why Amazon EFS?

Amazon EFS is managed network file storage. Multiple EC2 workers can mount the same file system at the same time. Kubernetes v1.35 supports NFS PersistentVolumes natively; we can use an existing EFS file system without adding an EFS CSI controller to the small cluster.

```text
 Worker 1: writer Pod ----+
                         +-- PVC -- PV -- EFS (NFSv4.1)
 Worker 2: reader Pod ----+
```

This exercise is static provisioning: AWS creates the file system, the administrator defines a PV, and workloads request it using a PVC. Dynamic EFS provisioning using the separate EFS CSI driver can create access points in an existing EFS file system, but is not required for this lab.

**Security limitation:** The simple native NFS mount does not encrypt transport or perform EFS IAM authentication. Use only a newly created, isolated training file system, fictional text data, a dedicated security group restricted to the cluster, and a file system policy permitting this exercise. Enable encryption at rest. Do not weaken an existing production file system policy. If the account requires TLS/IAM-authenticated mounts, skip this lab path or ask the instructor for an approved EFS CSI/mount-helper configuration.

## 14. Create the EFS file system in AWS Console

Before creating anything, obtain instructor approval for the extra AWS resource. Restricted training IAM users may not have EFS permissions. An administrator may create the resource on their behalf. Record the exact newly created file system ID so you can remove it later.

1. Open **AWS Console > EC2 > Instances**, in us-east-1.
2. Select worker1 and worker2. Note each VPC ID, subnet and Availability Zone and their cluster security group.
3. Go to **EC2 > Security Groups > Create security group**.
4. Name it lab17-efs-sg, select the same VPC, and add an inbound rule:
   - Type: NFS
   - Protocol/port: TCP 2049
   - Source: the dedicated cluster security group ID (not 0.0.0.0/0).
5. Ensure the workers' SG permits outbound TCP 2049 to the mount-target SG; their usual allow-all outbound rule already permits it. Security groups are stateful. Check NACLs/routing if connection fails.
6. Open **Amazon EFS > File systems > Create file system > Customize** (console labels may vary).
7. Name it lab17-efs-<your-participant-name>, replace the placeholder. Choose the existing cluster VPC. Use Regional storage with mount targets in each Availability Zone used by the two workers. If both are in one AZ, one mount target in a subnet in that AZ is enough.
8. Keep encryption at rest enabled, choose General Purpose performance, select Bursting throughput if available, and avoid provisioned throughput or unnecessary backup/lifecycle options for this short temporary exercise as permitted by your organization's policy. AWS pricing depends on storage and throughput; consult the AWS pricing page before creating.
9. In Network access, attach lab17-efs-sg to the mount targets. Remove any unintended/default SG if the console selected one.
10. Check the file-system policy screen. Do not choose a policy that requires TLS or IAM authentication for this isolated plain NFS demonstration. If an organizational policy mandates either, stop instead of bypassing it.
11. Create the file system. Wait until it and the required mount targets show Available; wait about 90 seconds for DNS propagation.
12. Open the new file system and choose Attach. Copy its file-system DNS name. Example only: fs-0123456789abcdef0.efs.us-east-1.amazonaws.com. Do not use this fictional ID.

**Why mount targets?** They provide private VPC endpoints to the EFS file system. EFS's file-system DNS name resolves to a mount target in the client's AZ. Enable DNS resolution and hostnames in the VPC. No public NFS port, EIP or load balancer is needed.

## 15. Install and verify NFS access on both workers

Run on worker1 and worker2 separately:

```bash
sudo apt update
sudo apt install -y nfs-common
command -v mount.nfs
```

The NFS client must be installed on every worker that may mount this PV. Kubernetes kubelet uses the host's mount helper, not BusyBox.

To verify the backend separately from Kubernetes, on each worker replace the fictional DNS name in the next command with your file system's actual DNS name:

```bash
getent hosts fs-0123456789abcdef0.efs.us-east-1.amazonaws.com
sudo mkdir -p /mnt/lab17-efs-check
sudo mount -t nfs -o nfsvers=4.1,hard,timeo=600,retrans=2,noresvport fs-0123456789abcdef0.efs.us-east-1.amazonaws.com:/ /mnt/lab17-efs-check
findmnt /mnt/lab17-efs-check
```

- getent verifies the host can resolve the EFS endpoint.
- mount uses the NFSv4.1 protocol.
- findmnt confirms the directory is really an NFS mount, rather than an ordinary local directory.
- If the mount hangs or fails, troubleshoot the endpoint, DNS and SG first. Do not write to the temporary mount path unless findmnt confirms the mount.

On worker1 only, after successful mount:

```bash
sudo sh -c 'echo "Created from worker1" > /mnt/lab17-efs-check/host-check.txt'
```

On worker2, after successful mount:

```bash
sudo cat /mnt/lab17-efs-check/host-check.txt
```

Expected: Created from worker1. Both EC2 VMs see the same storage. Unmount the manual test mount on both workers before continuing; Kubernetes will manage its own mounts:

```bash
sudo umount /mnt/lab17-efs-check
sudo rmdir /mnt/lab17-efs-check
```

## 16. Create an EFS-backed static StorageClass, PV and PVC

On master, create efs-storage.yaml. Replace the example server DNS name with the real value copied from EFS Console.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: lab-efs
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: Immediate
reclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab-efs-pv
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: lab-efs
  mountOptions:
  - nfsvers=4.1
  - hard
  - timeo=600
  - retrans=2
  - noresvport
  nfs:
    server: fs-0123456789abcdef0.efs.us-east-1.amazonaws.com
    path: /
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-claim
  namespace: lab-storage
spec:
  storageClassName: lab-efs
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 512Mi
```

```bash
kubectl apply -f efs-storage.yaml
kubectl get sc lab-efs
kubectl get pv lab-efs-pv
kubectl get pvc efs-claim -n lab-storage
```

The YAML separator --- lets us define three API objects in one file. The PVC should become Bound with Immediate binding, even before a Pod exists. A bound PV does not prove that its network endpoint is reachable; the actual mount happens when a Pod uses it.

- The class uses no-provisioner because the EFS backend already exists.
- RWX permits shared read/write access from multiple workers.
- nfs.server is the private EFS endpoint and path is the exported root of this **dedicated** file system.
- The PV does not need local node affinity because both workers can reach EFS.
- EFS is elastic file storage; advertised PV/PVC capacity does not impose a quota or create a fixed 1 GiB filesystem.

## 17. Access the EFS file system from two different Pods

Create efs-pods.yaml. Adjust hostname labels if your workers have different names.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: efs-writer
  namespace: lab-storage
spec:
  nodeSelector:
    kubernetes.io/hostname: worker1
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: shared-data
      mountPath: /data
  volumes:
  - name: shared-data
    persistentVolumeClaim:
      claimName: efs-claim
---
apiVersion: v1
kind: Pod
metadata:
  name: efs-reader
  namespace: lab-storage
spec:
  nodeSelector:
    kubernetes.io/hostname: worker2
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: shared-data
      mountPath: /data
  volumes:
  - name: shared-data
    persistentVolumeClaim:
      claimName: efs-claim
```

```bash
kubectl apply -f efs-pods.yaml
kubectl wait --for=condition=Ready pod/efs-writer pod/efs-reader -n lab-storage --timeout=180s
kubectl get pods -n lab-storage -o wide
kubectl exec -n lab-storage efs-writer -- sh -c 'echo "Shared order data from worker1" > /data/shared.txt'
kubectl exec -n lab-storage efs-reader -- cat /data/shared.txt
```

Expected: Shared order data from worker1. The reader runs on worker2 while the writer runs on worker1, but both are reading/writing the same file system.

Now write from the second worker and read from the first:

```bash
kubectl exec -n lab-storage efs-reader -- sh -c 'echo "Updated from worker2" >> /data/shared.txt'
kubectl exec -n lab-storage efs-writer -- cat /data/shared.txt
```

Expected two lines:

```text
Shared order data from worker1
Updated from worker2
```

The application must still coordinate concurrent writes appropriately. RWX does not provide transactional database semantics.

If both workers cannot run test Pods simultaneously, create and test efs-writer first (split the YAML documents into individual files), delete it, then create efs-reader and verify the same file. This still demonstrates cross-node persistence without concurrent Pods.

## 18. Delete the EFS Kubernetes objects and AWS backend

On master:

```bash
kubectl delete -f efs-pods.yaml
kubectl delete pvc efs-claim -n lab-storage
kubectl get pv lab-efs-pv
kubectl delete pv lab-efs-pv
kubectl delete sc lab-efs
```

Retain means deleting the PVC/PV does not remove the EFS file system or its data. If the instructor wants to demonstrate that explicitly, manually mount again on one worker, read shared.txt, then unmount before deleting EFS.

In AWS Console:

1. Verify no Kubernetes Pods or manual mounts are still using the dedicated lab file system.
2. Open EFS > File systems. Check the exact file system ID and its lab17 tag/name.
3. Delete only that file system and confirm its ID as required. Wait for removal of its mount targets and file system. This permanently destroys its files.
4. Delete the dedicated lab17-efs-sg after its mount-target interfaces are removed (not the cluster security group).
5. Check for any backup that may have been created under your account's backup policy; coordinate cleanup with the instructor.

AWS resources persist independently of Kubernetes; removing only the namespace does not remove an EFS file system.


## Part C - Optional instructor-led exercise: AWS EBS dynamic provisioning

## 19. Understand CSI and why EBS is different from EFS

CSI means Container Storage Interface. It is the interface used by Kubernetes and external storage drivers to provision, attach and mount storage.

```text
 PVC requests 1Gi, class=lab-gp3
             |
             v
 EBS CSI controller ---- AWS EC2 API ----> New gp3 volume
             |
             v
 PV created automatically and bound to claim
             |
             v
 EBS CSI node plugin on selected worker
             |
             v
 Application Pod mounts /data
```

An EBS volume is block storage, similar to an attachable hard drive. gp3 is a general-purpose SSD-backed type: suitable for a database or other single-node application. A standard gp3 volume attaches to one EC2 instance at a time and the volume and instance must be in the same Availability Zone. Do not use it for the RWX exercise.

Unlike EFS using native NFS, EBS dynamic provisioning needs an external CSI driver and permissions to manage EBS volumes. Do not use legacy kubernetes.io/aws-ebs or awsElasticBlockStore in a new kubeadm lab. Use ebs.csi.aws.com.

As checked on 30 Dec 2026, the upstream driver documents release-1.70 and v1.70.0; it supports Kubernetes versions maintained by Kubernetes/EKS, including v1.35 at this date. Use the pinned upstream release branch for this exercise, not master/latest. Before future reuse, recheck compatibility, release and IAM instructions.

**Optional:** Only proceed with administrator approval, sufficient memory/disk on workers, and dedicated IAM permissions. The driver runs several sidecar containers and may not fit on 1 GiB workers that are already under pressure. Do not disable Calico or decrease essential resource requests just to make the driver fit. If necessary, run this section as an instructor demonstration on larger approved nodes. The local and EFS exercises remain fully independent.

## 20. Prepare IAM and EC2 prerequisites (instructor/admin)

Our cluster is EC2 kubeadm, not EKS. EKS managed add-ons, IRSA and EKS Pod Identity are not automatically available.

For this isolated training environment we will use an EC2 instance profile on the master where the CSI controller will run. Production should use a properly isolated workload credential mechanism rather than sharing node credentials.

### 20.1 AWS Console steps

1. Verify the actual node names, AWS account and region (us-east-1) and that each worker can reach AWS metadata.
2. In IAM > Roles, create a role with trusted entity AWS service > EC2.
3. Attach the AWS managed policy named **AmazonEBSCSIDriverPolicyV2**. The V2 policy restricts volume/snapshot management to resources bearing the CSI-managed tags. It is not a full account/participant boundary by itself; the administrator should apply training-specific regional, resource/account restrictions and permissions boundaries as needed. Do not grant AdministratorAccess.
4. Name the role uniquely, for example lab17-ebs-controller-sahil-demo (use your own participant identifier). The console creates a matching instance profile for an EC2 role.
5. EC2 > Instances > select the master only > Actions > Security > Modify IAM role. Associate the approved instance profile.
6. If a role is already attached, do not overwrite it; ask the administrator to approve a compatible role/policy and preserve its previous configuration. The controller needs AWS API permissions; the node plugin only needs instance metadata for its placement/attachment information for this basic example.
7. Verify IMDSv2 is enabled (HTTP tokens required) and keep the metadata response hop limit at 1 wherever configured. Our dedicated CSI Pods will use host networking for metadata access, instead of exposing the EC2 role to arbitrary ordinary Pods. Host-networked workloads can still access host metadata; restrict who can create them. Do not copy access keys into Secret manifests.
8. Confirm AWS EC2 API and image registries are reachable from the controller/worker hosts. If an account uses a customer-managed encryption key by default, the admin must ensure the controller can use that key as required.

Restricted student IAM credentials in the AWS Console are separate from the AWS credentials used by a Kubernetes controller. IAM role creation or instance profile association may be denied; in that case, do not bypass training restrictions. Ask the administrator or skip the optional section.

### 20.2 Kubernetes prechecks

On master:

```bash
kubectl get nodes -o wide
kubectl get nodes -L kubernetes.io/hostname
kubectl get csidrivers
kubectl get deployment,daemonset -n kube-system
df -h /
free -h
```

Do not install an additional EBS CSI driver if ebs.csi.aws.com is already installed. Ask the instructor to verify the existing configuration, and do not uninstall an existing shared driver.

Inspect whether privileged containers are permitted (standard kubeadm normally supports this):

```bash
sudo grep -- '--allow-privileged' /etc/kubernetes/manifests/kube-apiserver.yaml
```

If security settings prohibit the required driver Pods, stop and ask the instructor. Do not change the API server for this exercise.

Run df -h / and free -h on both workers. Verify worker nodes are Ready, have suitable capacity and metadata service enabled. No external AWS cloud controller manager is required for this path: the driver's node Pods obtain EC2 identity and zone from IMDS and register CSI topology on the nodes.

## 21. Install upstream AWS EBS CSI driver (lightened training layout)

> **Related lab:** Optional, instructor-led: complete the Kustomize exercise in [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) before executing this section; local and EFS labs do not require it.

The usual upstream manifests run a controller Deployment and node DaemonSet. For this tiny cluster we will use one controller replica on master and node Pods only on the two workers. This avoids fitting the large controller on a micro worker. This deliberately is not a highly available production layout.

Kustomize is built into kubectl; no additional Helm or Kustomize installation is needed. It renders the official release manifests while applying a few configuration changes. The base manifest's permissions, containers and other settings are retained. Install Git on the master if not already available, because kubectl uses it for the remote base:

```bash
sudo apt update
sudo apt install -y git
```

Label the two workers (use their actual Kubernetes Node names, not necessarily their host label values):

```bash
kubectl label node worker1 lab17-ebs-worker=true
kubectl label node worker2 lab17-ebs-worker=true
```

Create a separate directory and kustomization file:

```bash
cd ~/cka-labs/lab17
mkdir -p ebs-driver
vi ebs-driver/kustomization.yaml
```

Use the following YAML. Adjust the master hostname selector and AWS region if necessary. The controller uses hostNetwork so the SDK can retrieve instance-profile credentials at the configured IMDSv2 hop limit. Node plugins use hostNetwork for node metadata. Only workers receive node plugins, avoiding conflict with the controller on master.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- https://github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.70
patches:
- target:
    kind: Deployment
    name: ebs-csi-controller
  patch: |-
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: ebs-csi-controller
    spec:
      replicas: 1
      template:
        spec:
          hostNetwork: true
          dnsPolicy: ClusterFirstWithHostNet
          nodeSelector:
            kubernetes.io/hostname: master
          tolerations:
          - key: CriticalAddonsOnly
            operator: Exists
          - effect: NoExecute
            operator: Exists
            tolerationSeconds: 300
          - key: node-role.kubernetes.io/control-plane
            operator: Exists
            effect: NoSchedule
          containers:
          - name: ebs-plugin
            env:
            - name: AWS_REGION
              value: us-east-1
- target:
    kind: DaemonSet
    name: ebs-csi-node
  patch: |-
    apiVersion: apps/v1
    kind: DaemonSet
    metadata:
      name: ebs-csi-node
    spec:
      template:
        spec:
          hostNetwork: true
          dnsPolicy: ClusterFirstWithHostNet
          nodeSelector:
            lab17-ebs-worker: "true"
```

Explanation:

- resources references the officially documented stable release branch. The branch can receive maintenance patches; rendering it to a local file preserves what you actually install.
- patches changes existing upstream component settings by name.
- replicas: 1 reduces controller CPU and memory usage.
- The master nodeSelector and specific control-plane toleration allow only this system add-on to run there (we do not remove the control-plane taint).
- The worker label limits the Linux node DaemonSet to those workers.
- ClusterFirstWithHostNet keeps cluster DNS available while these trusted add-on Pods use the host network.
- AWS_REGION ensures the controller uses the correct API endpoint.
- Kustomize's strategic merge keeps the existing container image and arguments; only the named environment variable is set.

Render and inspect before applying (do not proceed if rendering fails):

```bash
kubectl kustomize ebs-driver > ebs-driver-rendered.yaml
less ebs-driver-rendered.yaml
kubectl apply --dry-run=server -f ebs-driver-rendered.yaml
kubectl apply -f ebs-driver-rendered.yaml
```

This installs cluster-wide storage driver resources and system Pods in kube-system. It is the only section that intentionally installs such an add-on. No EKS cluster or EKS add-on command is used.

Wait for readiness:

```bash
kubectl rollout status deployment/ebs-csi-controller -n kube-system --timeout=300s
kubectl rollout status daemonset/ebs-csi-node -n kube-system --timeout=300s
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver -o wide
kubectl get csidriver ebs.csi.aws.com
kubectl get csinode
kubectl describe csinode worker1
kubectl describe csinode worker2
```

Expect a controller Pod on master and a node Pod on each worker. The CSINode output should list ebs.csi.aws.com for both workers. If a node driver fails, inspect its Pod events and ebs-plugin logs. Do not create an EBS claim until the controller and eligible workers are ready.

## 22. Create a dynamic gp3 StorageClass

Back in ~/cka-labs/lab17, create ebs-sc.yaml:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: lab-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  csi.storage.k8s.io/fstype: ext4
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

```bash
kubectl apply -f ebs-sc.yaml
kubectl get sc lab-gp3
kubectl describe sc lab-gp3
```

| Field | Explanation |
|---|---|
| provisioner | AWS EBS CSI driver handles provisioning |
| type | gp3 general-purpose SSD-backed block volume |
| encrypted | Request encryption at rest (using the applicable AWS default key) |
| fstype | Format the new volume as ext4 when needed |
| reclaimPolicy | Delete the dynamically created volume when its claim is deleted |
| allowVolumeExpansion | Allow supported PVC growth |
| WaitForFirstConsumer | Create the disk in the AZ of the selected consumer node |

We do not mark the class default; only requests explicitly naming lab-gp3 will use it. No EBS data volume is created just by creating this class.

## 23. Create an EBS PVC and consumer Pod

Create ebs-pvc.yaml:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-claim
  namespace: lab-storage
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: lab-gp3
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f ebs-pvc.yaml
kubectl get pvc ebs-claim -n lab-storage
kubectl describe pvc ebs-claim -n lab-storage
```

Expected: Pending due to WaitForFirstConsumer. No manually written PV is needed.

Create ebs-pod.yaml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ebs-app
  namespace: lab-storage
spec:
  nodeSelector:
    lab17-ebs-worker: "true"
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: ebs-data
      mountPath: /data
  volumes:
  - name: ebs-data
    persistentVolumeClaim:
      claimName: ebs-claim
```

```bash
kubectl apply -f ebs-pod.yaml
kubectl wait --for=condition=Ready pod/ebs-app -n lab-storage --timeout=300s
kubectl get pod ebs-app -n lab-storage -o wide
kubectl get pvc ebs-claim -n lab-storage
kubectl get pv
kubectl get volumeattachments
```

What will happen:

1. The scheduler considers eligible workers.
2. The CSI provisioner creates a new gp3 volume in the selected worker's Availability Zone.
3. Kubernetes creates a PV and binds it to the PVC.
4. The CSI driver attaches the volume to the worker and makes its filesystem available to the Pod.
5. The application starts with /data mounted.

Get the dynamically generated PV name and the actual AWS volume ID:

```bash
PV_NAME=$(kubectl get pvc ebs-claim -n lab-storage -o jsonpath='{.spec.volumeName}')
kubectl describe pv "$PV_NAME"
kubectl get pv "$PV_NAME" -o jsonpath='{.spec.csi.volumeHandle}'
echo
```

In AWS Console > EC2 > Volumes, locate exactly this vol-... ID (record it for cleanup). Inspect gp3 type, 1 GiB size, encryption, AZ, attached instance and CSI-managed tags. Do not confuse it with the 30 GiB or 15 GiB root volumes of your three EC2 instances.

## 24. Test EBS persistence

```bash
kubectl exec -n lab-storage ebs-app -- sh -c 'echo "Order data stored on EBS" > /data/orders.txt'
kubectl exec -n lab-storage ebs-app -- cat /data/orders.txt
kubectl delete pod ebs-app -n lab-storage
kubectl apply -f ebs-pod.yaml
kubectl wait --for=condition=Ready pod/ebs-app -n lab-storage --timeout=300s
kubectl exec -n lab-storage ebs-app -- cat /data/orders.txt
```

Expected: Order data stored on EBS.

The EBS disk survives the Pod deletion and the new Pod uses the same claim. If the new Pod is scheduled to another eligible worker in the same AZ, the driver detaches and reattaches the volume as needed. If only the original worker is in that AZ, the Pod must remain there. Reattachment can take time; do not force-delete the old Pod or manually detach an in-use disk.

### 24.1 Optional volume expansion

Only perform with approval for the additional allocated capacity and cost. A CSI volume supporting expansion can be increased (not shrunk) by changing the claim.

```bash
kubectl patch pvc ebs-claim -n lab-storage --type=merge -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
kubectl get pvc ebs-claim -n lab-storage -w
```

Press Ctrl+C after capacity changes to 2Gi; check with:

```bash
kubectl describe pvc ebs-claim -n lab-storage
kubectl exec -n lab-storage ebs-app -- df -h /data
```

The actual filesystem usable capacity can be slightly smaller than the provisioned size. Resizing can take time and AWS imposes modification limits; if filesystem resize remains pending, check events and restart the consumer gracefully if needed. Verify the changed size in the AWS EC2 volume console. Do not edit PV capacity directly to request expansion.

## 25. Observe Delete reclaim policy and clean up AWS resources

On master, record the PV name and volume ID before deleting the claim if you have not done so already:

```bash
PV_NAME=$(kubectl get pvc ebs-claim -n lab-storage -o jsonpath='{.spec.volumeName}')
kubectl get pv "$PV_NAME" -o jsonpath='{.spec.csi.volumeHandle}'
echo
kubectl delete pod ebs-app -n lab-storage
kubectl delete pvc ebs-claim -n lab-storage
kubectl get pv
```

Because lab-gp3 uses Delete, the CSI controller should delete the PV and the associated data disk. Verify the PV disappears and the recorded EBS volume is gone in EC2 > Volumes. If it does not, inspect events and controller logs while the driver is still installed. Do not remove finalizers or delete the driver before confirming cleanup.

```bash
kubectl delete sc lab-gp3
```

Only if this lab installed the driver and no other workload uses it, remove the exact rendered resources:

```bash
kubectl get pv
kubectl get pvc -A
kubectl delete -f ebs-driver-rendered.yaml
kubectl label node worker1 lab17-ebs-worker-
kubectl label node worker2 lab17-ebs-worker-
```

Do not uninstall if any other PV relies on the driver. The removal above must not be used on a previously installed driver. Also have the administrator restore any prior master IAM role configuration, disassociate/delete the dedicated temporary role and instance profile if no longer needed, and verify no unused lab-created EBS volumes or snapshots remain. If deleting a leftover volume manually, confirm its exact recorded ID and that it is detached; never delete the EC2 root disks.


## Part D - Troubleshooting and CKA practice

## 26. Common storage problems

| Symptom | Likely cause | What to check |
|---|---|---|
| PVC Pending with WaitForFirstConsumer | Normal until a schedulable consumer exists | describe pvc, then create/inspect the Pod |
| PVC Pending with Immediate | No compatible PV, class mismatch or provisioner error | get pv, get sc, describe pvc |
| Pod Pending | Local PV node affinity conflicts, node not Ready, insufficient resources or topology mismatch | describe pod; get nodes -o wide |
| FailedMount, ContainerCreating | Missing local directory, NFS client, EFS target, DNS or network access | describe pod; findmnt, getent hosts on scheduled worker |
| Permission denied in a mount | Filesystem permissions or NFS authorization policy | ls -ld on backend; inspect access policy; do not make arbitrary sensitive directories world-writable |
| ProvisioningFailed / UnauthorizedOperation | AWS CSI role missing required permissions, expired/unavailable credentials, SCP or permissions boundary | describe pvc, CSI controller ebs-plugin logs, admin-side IAM checks |
| FailedAttachVolume / Multi-Attach | gp3 already attached elsewhere, or AZ/instance mismatch | get volumeattachments, describe pod, EC2 volume state |
| PVC stuck Terminating | Consumer Pod still exists | get pods; delete intended consumer before claim |
| PV Released | Retain policy kept old data and claim reference | describe pv; administrator reclaims backend |
| DiskPressure | Existing 15 GiB worker root filesystem low on space | df -h on affected worker and describe node |
| Expansion not progressing | Backend modification in progress, incompatible request or CSI error | describe pvc, AWS EC2 volume status and driver logs |

### 26.1 Simple diagnostic commands

```bash
kubectl get sc
kubectl get pv -o wide
kubectl get pvc -n lab-storage
kubectl get pods -n lab-storage -o wide
kubectl get events -n lab-storage --sort-by=.metadata.creationTimestamp
kubectl get csidrivers
kubectl get csinode
kubectl get volumeattachments
```

To inspect a specific resource, replace NAME with its actual name:

```bash
kubectl describe pv NAME
kubectl describe pvc NAME -n lab-storage
kubectl describe pod NAME -n lab-storage
```

If the optional EBS driver is installed:

```bash
kubectl logs deployment/ebs-csi-controller -n kube-system -c ebs-plugin --tail=50
kubectl logs deployment/ebs-csi-controller -n kube-system -c csi-provisioner --tail=50
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver -o wide
```

For node-specific EBS errors, select the CSI node Pod running on the affected worker, then use kubectl logs -n kube-system POD_NAME -c ebs-plugin --tail=50.

Do not reveal AWS credentials or other sensitive content in diagnostic output shared publicly.

### 26.2 Diagnostic flow: distinguish provisioning, scheduling and mounting

~~~text
PVC Pending?
   | yes
   +--> WaitForFirstConsumer and no Pod? expected waiting
   +--> check class, capacity, mode, provisioner events
   +--> check node affinity / AZ if a consumer exists
   |
   no: PVC Bound
   +--> Pod Pending? examine scheduler events and node eligibility
   +--> Pod ContainerCreating? examine attach/mount events
   +--> Pod Running? verify mount path and file permissions
                         |
                         +--> read/write tiny sentinel only
~~~

A reclaim policy of Retain does not cause a new claim automatically to adopt old storage. The previous claim reference and underlying data need administrator review. Do not remove finalizers merely because a claim or PV is Terminating; protection and CSI finalizers prevent deleting objects or storage while still in use. Identify the referencing Pod and availability of storage-controller operations first. Confirm cloud volumes by their actual PV volume handle and region before deleting any cloud resources.

For a bound existing local claim, investigate without changing the workload:

~~~bash
kubectl get pvc -n lab-storage -o wide
kubectl get pv -o wide
kubectl get pods -n lab-storage -o wide
kubectl get events -n lab-storage --sort-by=.metadata.creationTimestamp
~~~

Replace NAME in kubectl describe pvc NAME -n lab-storage or kubectl describe pv NAME with the actual object. Check storageClassName, requested/advertised capacity, access modes, volumeMode, bound claim identity and affinity. For a Pod's node, use df -h and findmnt on that node to inspect the filesystem, not to format it.

### Choosing local, EFS or EBS

| Workload need | First option to evaluate | Trade-off |
|---|---|---|
| CKA exercise on existing node disk | local PV | No extra AWS resource; cannot move access to another node |
| Shared file uploads across workers | EFS | Network filesystem, NFS reachability/security and AWS cost |
| A single disk-backed application | EBS CSI volume | AWS permissions, AZ constraints, attachment and cost |
| Temporary scratch data | emptyDir | Lost when Pod removed |
| Durable production backup | separately managed backup policy | Persistence alone is not backup |

EFS via the static NFS volume path uses the node NFS client; no EFS CSI add-on is required for the simple exercise. It is intentionally a private NFS training demonstration; production environments should evaluate authenticated/encrypted mount mechanisms and appropriate access controls. Do not expose TCP 2049 publicly. The optional AWS EBS controller is deliberately instructor-administered; do not grant additional permissions, attach disks or provision anything without authorization.

## 27. Independent CKA-style exercises

These are original practice scenarios, not actual examination questions. Use lab-storage and tiny text data. Clean up one scenario before starting another.

### Exercise 1 - Static provisioning from scratch

Create a dedicated directory /mnt/lab17-practice on worker2, and:

1. Create a StorageClass named practice-local with kubernetes.io/no-provisioner and WaitForFirstConsumer.
2. Create a local PV named practice-pv with 1Gi capacity, RWO and Retain, with node affinity for worker2.
3. Create a PVC practice-claim asking for 256Mi.
4. Observe the initial PVC status.
5. Create a BusyBox Pod named practice-app consuming the claim at /data.
6. Confirm the Pod is running on worker2 and both PV and PVC are Bound.

**Success criteria:** application Pod runs on worker2 without requiring a Pod nodeSelector, and can write a text file to /data.

### Exercise 2 - Storage persistence

Using the objects from Exercise 1:

1. Write a message to /data/practice.txt.
2. Delete the Pod.
3. Recreate it from its manifest.
4. Verify the message remains.

### Exercise 3 - Troubleshoot PVC matching

After cleaning up Exercise 1 and 2 objects, create a separate 1Gi static local PV using the practice directory and a new class named mismatch-local. Create a claim requesting 2Gi with that class, RWO, and a small BusyBox consuming Pod. Inspect the PVC and Pod events.

**Expected:** the request exceeds the available PV capacity, so the claim is not bound and the Pod cannot run.

Delete the Pending Pod and unbound claim; recreate the claim requesting 512Mi and recreate the Pod. Do not advertise nonexistent storage merely to satisfy the claim. Verify successful binding and delete the test objects.

### Exercise 4 - Node affinity conflict

Create another local PV on worker2, wait for its claim to bind through a compatible Pod, and then create a second Pod consuming the bound PVC but selecting worker1. Diagnose the scheduling failure. Delete only the incorrectly scheduled Pod and clean up the other practice objects.

### Exercise 5 - EFS read/write shared storage (only if the instructor retains a dedicated EFS file system for practice)

With an approved EFS backend, create a new static PV/PVC with RWX and two small Pods selecting different workers. Write a text file from one and read it from the other. Delete the consumers before the claim/PV, then remove only the dedicated AWS test resource when finished.

### Exercise 6 - Dynamic provisioning (only if an approved CSI driver remains installed)

Create a non-default gp3 StorageClass and 1Gi PVC, observe Pending before a consumer, create a single Pod, then identify the automatically created PV and cloud volume ID. Delete the Pod and claim, verify the Delete reclaim policy removed the cloud disk, and remove the practice class.

## 28. CKA command reference

```bash
kubectl explain storageclass
kubectl explain pv
kubectl explain pv.spec.local
kubectl explain pv.spec.nodeAffinity
kubectl explain pvc.spec
kubectl explain pod.spec.volumes.persistentVolumeClaim
kubectl explain pod.spec.containers.volumeMounts
```

| Command | Purpose |
|---|---|
| kubectl get sc | List StorageClasses |
| kubectl get pv | List cluster-wide PVs |
| kubectl get pvc -A | List claims across namespaces |
| kubectl describe pv NAME | Inspect capacity, binding, affinity and reclaim policy |
| kubectl describe pvc NAME -n lab-storage | Inspect request, binding and provisioning events |
| kubectl apply -f manifest.yaml | Create/update storage objects declaratively |
| kubectl get csidriver | Check installed CSI driver objects |
| kubectl get csinode | Check CSI node registration |
| kubectl get volumeattachments | Inspect CSI volume attachment objects |
| kubectl exec -n lab-storage POD -- df -h /data | Inspect the mounted filesystem |
| kubectl delete pvc NAME -n lab-storage | Delete the named claim after deleting its consumers |

Remember: deleting a Pod, deleting a PVC and deleting an underlying storage resource are distinct operations.

## 29. Compare our storage alternatives

| Feature | Local PV on worker root disk | Amazon EFS via NFS | Amazon EBS via CSI |
|---|---|---|---|
| Physical backend | Existing EC2 host filesystem | Managed network file storage | Separate AWS block volume |
| Example storage policy | lab-local | lab-efs | lab-gp3 |
| Provisioning in lab | Static | Static | Dynamic |
| Access mode used | RWO | RWX | RWO |
| Node locality | Tied to worker1 | Accessible by both correctly configured workers | Reattach within same AZ for gp3 |
| Additional controller | None | None for native NFS | Yes |
| Storage cost | Existing root disk allocation | EFS charges | Allocated EBS capacity and applicable performance charges |
| Typical use | Local caches or node-bound applications tolerating node failure limitations | Shared uploads, files, content | Single-node database persistent data |
| If node fails | Storage inaccessible to other nodes | Another worker can mount it | Eligible same-AZ worker can attach after detach/recovery |
| Reclaim policy demonstrated | Retain | Retain | Delete |

### Which option should you choose in a real application?

- Use emptyDir for disposable scratch files.
- A local PV may be appropriate for applications that tolerate a node dependency, often with higher-level replication or recovery.
- Use EFS where many Pods on different nodes require shared file access; production must use an approved security and connectivity configuration.
- Use EBS for a typical application needing durable block storage attached to one node.
- Consider a managed database for workloads where you want the cloud service to manage replication, backups and operational maintenance. It is not part of this cluster lab.
- Back up persistent data according to required RPO/RTO; persistence alone is not a backup.

## 30. Final cleanup checklist

On master, check what remains:

```bash
kubectl get pods,pvc -n lab-storage
kubectl get pv
kubectl get sc
kubectl get csidrivers
```

If you did not finish cleanup in previous sections, delete the lab Pods and claims and confirm any Delete-policy EBS volume is deleted while its provisioner is still available. Remove only the lab-created PVs and classes. Practice PVs are cluster-scoped too.

When all AWS cleanup is verified, delete the dedicated namespace:

```bash
kubectl delete namespace lab-storage
kubectl get namespaces
```

On worker1, after no Pod/PV uses the paths, clean the exact demonstration files and empty directories:

```bash
sudo rm -f /mnt/lab17-hostpath/host.txt
sudo rmdir /mnt/lab17-hostpath
sudo rm -f /mnt/lab17-local/orders.txt
sudo rmdir /mnt/lab17-local
```

If rmdir reports a directory is not empty, inspect it and remove only the files created intentionally in this lab. Do not use recursive deletion on arbitrary host paths. Also remove the practice directory on worker2 only after verifying its contents and usage.

AWS Console final verification:

- Dedicated EFS file system and mount targets have been deleted if created; dedicated SG removed when no longer used.
- The exact test EBS volume ID no longer exists if the optional exercise ran.
- No lab-created retained snapshots/backups are unintentionally accruing charges.
- Temporary driver/IAM changes are reverted if safe and approved.
- The 30 GiB master and two 15 GiB worker root disks remain intact.

## 31. Learning outcomes

After completing this lab participants should be able to:

- Explain why application persistence is separate from container persistence.
- Distinguish emptyDir, hostPath, local storage and cloud storage.
- Create StorageClasses, PVs and PVCs and mount claims in Pods.
- Explain static vs dynamic provisioning, access modes, volume modes, binding modes and reclaim policies.
- Verify local node affinity and demonstrate persistence after Pod recreation.
- Use native NFS-backed EFS to share data between separate worker nodes.
- Explain how an EBS CSI driver dynamically provisions disks and, where permissions/capacity allow, perform this exercise.
- Diagnose common storage and scheduling problems and clean up intentionally allocated storage.

## Official references

- Kubernetes v1.35 volumes: https://v1-35.docs.kubernetes.io/docs/concepts/storage/volumes/
- PersistentVolumes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- StorageClasses: https://kubernetes.io/docs/concepts/storage/storage-classes/
- Local volume support: https://kubernetes.io/blog/2019/04/04/local-persistent-volumes-ga/
- Amazon EFS DNS mounting: https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-cmd-dns-name.html
- Amazon EFS security groups: https://docs.aws.amazon.com/efs/latest/ug/network-access.html
- EFS IAM authorization: https://docs.aws.amazon.com/efs/latest/ug/iam-access-control-nfs-efs.html
- EFS pricing: https://aws.amazon.com/efs/pricing/
- AWS EBS CSI driver: https://github.com/kubernetes-sigs/aws-ebs-csi-driver
- EBS CSI installation: https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/install.md
- EBS CSI StorageClass parameters: https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/parameters.md
- AWS managed IAM policy: https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonEBSCSIDriverPolicyV2.html
- EBS AZ and attach requirements: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html
- EBS pricing: https://aws.amazon.com/ebs/pricing/


