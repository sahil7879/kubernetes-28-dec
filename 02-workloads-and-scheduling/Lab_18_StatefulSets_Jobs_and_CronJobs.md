# Lab 18 - Kubernetes StatefulSets, Jobs and CronJobs

**Level:** Beginner to intermediate (CKA)  
**Environment:** Kubernetes v1.35 kubeadm, Ubuntu 24.04, containerd, Calico on AWS EC2  
**Objective:** Understand when to use each workload controller, stable Pod identity and storage, one-time tasks, scheduled tasks, retries, concurrency, rollout strategies and troubleshooting.

| Node | EC2 instance | RAM | Root disk |
|---|---|---|---|
| master | t3.medium | 4 GiB | 30 GiB |
| worker1 | t3.micro | 1 GiB | 15 GiB |
| worker2 | t3.micro | 1 GiB | 15 GiB |

The exercises use BusyBox 1.37, small text files and lightweight Pods. We will prepare two new local PersistentVolumes for this lab; they use existing worker disks. You do not need to keep [Lab 17](../04-storage/Lab_17_StorageClass_PV_and_PVC.md)'s AWS resources, add a CSI driver, or create any EBS/EFS resources. Ingress, Helm and other unrelated topics are not required.

Perform exercises sequentially and delete unused workloads. If the 1 GiB workers cannot accommodate two small Pods, perform one-replica demonstrations and skip optional parallel/scaling exercises. Do not remove the control-plane taint or ignore node pressure.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md) — Pod spec and restart policies.
- [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) — Workload controller basics.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Headless Service exercise.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS and headless records.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Local StorageClass, PV, PVC and binding exercises.

**Related topics / optional prerequisites:**

- [Lab 08 - Advanced scheduling and DaemonSets](Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Node affinity.
- [Lab 10 - ConfigMaps and Secrets](Lab_10_ConfigMaps_and_Secrets.md) — Application configuration.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Disruption and maintenance.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Persistent and scheduled workload diagnostics.

[Back to the lab library](../README.md)

## 1. Choose the correct workload

| Controller | Primary purpose | Example | Expected behavior |
|---|---|---|---|
| Deployment | Run interchangeable, usually stateless application replicas | Web frontend/API | Maintains replicas indefinitely |
| StatefulSet | Run applications requiring stable identities and per-replica storage | Database nodes, message brokers | Maintains individually named replicas |
| Job | Execute a finite task | Report generation, one-time migration | Runs until successful completions or failure criteria reached |
| CronJob | Schedule Jobs repeatedly | Nightly report, backup, periodic validation | Creates Jobs according to a schedule |

```text
Deployment -> ReplicaSet -> Pods (interchangeable)

StatefulSet ---------------> Pods (stable ordinal identities)
                                |
                                +-- individual PVCs

Job -----------------------> Pod(s) -> completes

CronJob -------------------> Job at each scheduled time -> Pod(s)
```

A StatefulSet does not make a database clustered or replicated automatically. The database software still needs its own replication, quorum, failover and backup configuration. Likewise, a CronJob only runs commands according to a schedule; it does not guarantee that an application-specific backup is correct.

## 2. Prepare the lab

On master (all kubectl commands run here):

```bash
kubectl get nodes -o wide
kubectl get nodes -L kubernetes.io/hostname
kubectl get storageclass
kubectl get pv
kubectl create namespace lab-workloads
mkdir -p ~/cka-labs/lab18
cd ~/cka-labs/lab18
```

Check the actual hostname labels. This guide assumes worker1 and worker2. Replace them in manifests if your cluster uses different values. Check the current node readiness and free worker disk/memory. Use a clean lab namespace; do not delete unrelated training resources.

## Part A - StatefulSets

## 3. Why StatefulSets?

Imagine a database with two instances, each of which stores its own replica-specific data. If a Deployment replaces a Pod, its new name and IP may differ. A database cluster may need a predictable member name and the correct disk.

A StatefulSet supplies:

- Stable Pod names (ordinal numbers).
- Stable DNS identity through a governing headless Service.
- Stable per-Pod storage through volumeClaimTemplates.
- Ordered creation, scaling and rolling updates by default.

```text
                         Headless Service: ledger
                       /                          \
                 ledger-0                        ledger-1
                    |                               |
              data-ledger-0                   data-ledger-1
                    |                               |
                   PV A                            PV B
```

The Pods have separate claims. If ledger-0 is replaced, the replacement has the same name and normally reuses its existing claim, but the new Pod has a different UID and may receive a different IP. A local PV still ties that particular claim to its assigned node.

Our exercise simulates an application by serving one tiny text file per replica using BusyBox's HTTP server. It does not install a real database.

### 3.1 Deployment vs StatefulSet

| Property | Deployment | StatefulSet |
|---|---|---|
| Pod name | Generated, interchangeable | Predictable name-ordinal |
| Replica identity | No persistent identity by default | Stable identity |
| Per-replica PVC automation | Not built in | volumeClaimTemplates |
| Service discovery | Often a normal ClusterIP Service | Headless Service for stable Pod DNS |
| Scaling | Replicas interchangeable | Ordered by default |
| Typical application | Stateless API | Stateful member of a database/queue |

## 4. Prepare two local PersistentVolumes

> **Related lab:** Complete the local storage sections (4–12) of [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) first. This lab creates its own PVs; previous AWS remote storage is not needed.

### 4.1 On worker1 (SSH session)

```bash
hostname
df -h /
free -h
sudo mkdir -p /mnt/lab18-ledger
sudo ls -ld /mnt/lab18-ledger
```

### 4.2 On worker2 (separate SSH session)

```bash
hostname
df -h /
free -h
sudo mkdir -p /mnt/lab18-ledger
sudo ls -ld /mnt/lab18-ledger
```

These are independent directories on two different EC2 root disks. The identical path does not mean shared storage. No disk formatting or partitioning is required. Each PV will advertise 256Mi; this metadata does not impose a real directory quota. Store only tiny text files.

### 4.3 On master, create ledger-storage.yaml

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: lab18-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab18-pv-worker1
spec:
  capacity:
    storage: 256Mi
  accessModes:
  - ReadWriteOnce
  volumeMode: Filesystem
  storageClassName: lab18-local
  persistentVolumeReclaimPolicy: Retain
  local:
    path: /mnt/lab18-ledger
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker1
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab18-pv-worker2
spec:
  capacity:
    storage: 256Mi
  accessModes:
  - ReadWriteOnce
  volumeMode: Filesystem
  storageClassName: lab18-local
  persistentVolumeReclaimPolicy: Retain
  local:
    path: /mnt/lab18-ledger
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker2
```

```bash
kubectl apply -f ledger-storage.yaml
kubectl get sc lab18-local
kubectl get pv lab18-pv-worker1 lab18-pv-worker2
```

Expected: both PVs are Available. Because these are static local PVs, we create the actual PVs before the StatefulSet. The StatefulSet will generate PVCs; Kubernetes will bind them to the available PVs using storage class, capacity, mode and topology.

## 5. Create a headless Service

> **Related lab:** Complete Lab 11's headless Service exercise ([Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md)) and the DNS headless record section in [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) before running this step.

Create ledger-service.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ledger
  namespace: lab-workloads
spec:
  clusterIP: None
  selector:
    app: ledger
  ports:
  - name: http
    port: 8080
    targetPort: http
```

```bash
kubectl apply -f ledger-service.yaml
kubectl get svc ledger -n lab-workloads
kubectl describe svc ledger -n lab-workloads
```

- clusterIP: None makes this a headless Service.
- It has no virtual cluster IP; DNS can resolve the ready backend Pod IPs.
- The StatefulSet will reference this Service by its serviceName.
- The named targetPort matches the container port in the following StatefulSet.
- At this point there are no selected Pods, so no ready backend addresses.

## 6. Create a StatefulSet

Create ledger-statefulset.yaml:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ledger
  namespace: lab-workloads
spec:
  serviceName: ledger
  replicas: 2
  selector:
    matchLabels:
      app: ledger
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  template:
    metadata:
      labels:
        app: ledger
    spec:
      containers:
      - name: app
        image: busybox:1.37
        command:
        - sh
        - -c
        - |
          if [ ! -f /data/index.html ]; then
            echo "Initial data for $(hostname)" > /data/index.html
          fi
          exec httpd -f -p 8080 -h /data
        ports:
        - name: http
          containerPort: 8080
        readinessProbe:
          httpGet:
            path: /
            port: http
          initialDelaySeconds: 1
          periodSeconds: 3
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
        env:
        - name: APP_REVISION
          value: "v1"
        volumeMounts:
        - name: data
          mountPath: /data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes:
      - ReadWriteOnce
      storageClassName: lab18-local
      resources:
        requests:
          storage: 128Mi
```

```bash
kubectl apply -f ledger-statefulset.yaml
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl get statefulsets -n lab-workloads
kubectl get pods -n lab-workloads -o wide
kubectl get pvc -n lab-workloads
kubectl get pv lab18-pv-worker1 lab18-pv-worker2
```

Expected (illustrative; actual IPs and worker assignment can differ):

```text
NAME       READY
ledger     2/2

NAME       READY   STATUS
ledger-0   1/1     Running
ledger-1   1/1     Running

NAME             STATUS
data-ledger-0    Bound
data-ledger-1    Bound
```

Because each local PV is on a different worker, the two bound replicas will use different workers, assuming both workers have capacity. The ordinal zero is not guaranteed to bind to worker1; check the PVC's volume and Pod placement.

### 6.1 YAML explanation

| Field | Purpose |
|---|---|
| serviceName | Governing headless Service name |
| replicas | Desired number of Pods |
| selector | Must match labels on the Pod template |
| podManagementPolicy: OrderedReady | Creates Pods from lowest ordinal upward, and scales down in reverse order |
| updateStrategy: RollingUpdate | Updates Pods from highest ordinal to lowest by default |
| persistentVolumeClaimRetentionPolicy | Retains claims during scale-down and StatefulSet deletion |
| volumeClaimTemplates | Template for one separate PVC per ordinal, per template |
| volumeMounts.name: data | Mount corresponds to the template named data |
| readinessProbe | Marks the container Ready when its HTTP server responds successfully |

The container initializes index.html only when the file does not already exist, so replacing the Pod does not overwrite data. httpd runs in the foreground and serves /data as its document root. Readiness probes were covered in the Pods lab.

### 6.2 If one replica does not start

```bash
kubectl get pods -n lab-workloads -o wide
kubectl get pvc -n lab-workloads
kubectl describe statefulset ledger -n lab-workloads
```

Use kubectl describe pod LEDGER_POD and kubectl describe pvc CLAIM_NAME with the actual names and namespace to check events. If a worker has insufficient resources, and ledger-0 is Ready, reduce the StatefulSet to 1 replica:

```bash
kubectl scale statefulset ledger -n lab-workloads --replicas=1
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
```

Skip examples that need ledger-1 until enough capacity is available. Do not modify the existing PV node affinity just to move data to another node.

## 7. Observe stable network identity

```bash
kubectl get pods -n lab-workloads -o wide
kubectl get svc ledger -n lab-workloads
kubectl get endpointslice -n lab-workloads -l kubernetes.io/service-name=ledger
kubectl exec -n lab-workloads ledger-0 -- hostname
kubectl exec -n lab-workloads ledger-0 -- nslookup ledger-0.ledger.lab-workloads.svc.cluster.local
```

Expected hostname: ledger-0. The nslookup should return its current Pod IP after DNS propagation. For a cluster configured with a custom cluster domain, replace cluster.local. DNS may need time to refresh after a Pod is created or replaced.

If running both replicas, from ledger-0:

```bash
kubectl exec -n lab-workloads ledger-0 -- nslookup ledger.lab-workloads.svc.cluster.local
kubectl exec -n lab-workloads ledger-0 -- wget -qO- http://ledger-1.ledger.lab-workloads.svc.cluster.local:8080/
```

Expected response from ordinal 1: Initial data for ledger-1. The governing headless Service has no virtual IP; individual stable DNS names map to the current ready Pod IP. A headless Service with a selector provides discovery, not a guaranteed client-side load balancing algorithm.

## 8. Prove individual persistent data

```bash
kubectl exec -n lab-workloads ledger-0 -- sh -c 'echo "Order records for replica zero" > /data/index.html'
kubectl exec -n lab-workloads ledger-0 -- cat /data/index.html
```

If ledger-1 is running:

```bash
kubectl exec -n lab-workloads ledger-1 -- sh -c 'echo "Order records for replica one" > /data/index.html'
kubectl exec -n lab-workloads ledger-1 -- cat /data/index.html
kubectl exec -n lab-workloads ledger-0 -- cat /data/index.html
```

The file in ledger-0 is unchanged by writes to ledger-1. Each ordinal owns its own PVC.

Record the identity of ledger-0 before replacing it:

```bash
kubectl get pod ledger-0 -n lab-workloads -o custom-columns=NAME:.metadata.name,UID:.metadata.uid,NODE:.spec.nodeName,IP:.status.podIP
kubectl get pvc data-ledger-0 -n lab-workloads -o wide
kubectl delete pod ledger-0 -n lab-workloads
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl wait --for=condition=Ready pod/ledger-0 -n lab-workloads --timeout=120s
kubectl get pod ledger-0 -n lab-workloads -o custom-columns=NAME:.metadata.name,UID:.metadata.uid,NODE:.spec.nodeName,IP:.status.podIP
kubectl get pvc data-ledger-0 -n lab-workloads -o wide
kubectl exec -n lab-workloads ledger-0 -- cat /data/index.html
```

Expected:

- Same Pod name ledger-0, new UID, possibly new IP.
- Same claim data-ledger-0 and same PV.
- Same contents: Order records for replica zero.
- Same node because this lab uses a node-local PV.

StatefulSet identity is stable, but IP is not guaranteed to remain unchanged. Stable DNS names should be used.

## 9. Scale a StatefulSet up and down

For this exercise both replicas need to be Ready initially.

```bash
kubectl scale statefulset ledger -n lab-workloads --replicas=1
kubectl get pods -n lab-workloads -w
```

Observe ledger-1 being removed (it may happen before watch begins). Press Ctrl+C. Verify:

```bash
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl get pods -n lab-workloads
kubectl get pvc -n lab-workloads
```

ledger-0 remains. data-ledger-1 stays Bound because whenScaled is Retain.

```bash
kubectl scale statefulset ledger -n lab-workloads --replicas=2
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl get pods -n lab-workloads -o wide
kubectl exec -n lab-workloads ledger-1 -- cat /data/index.html
```

Expected: Order records for replica one, if you wrote that value in section 8. ledger-1 is recreated with its previous PVC.

Do not scale to 3 in this static storage lab: there are only two matching PVs. A new ordinal would create a PVC that could stay Pending due to insufficient matching PVs.

| Pod management policy | Meaning |
|---|---|
| OrderedReady (default) | Scale up from the lowest ordinal, waiting for each predecessor to be Ready; scale down in reverse order |
| Parallel | Launch or terminate Pods in parallel during scaling; use when application tolerates parallel startup/shutdown |

The policy is selected when creating the StatefulSet; do not try to patch this immutable setting on the existing lab StatefulSet. Parallel does not make StatefulSet rolling updates run in parallel.

## 10. Update strategies for StatefulSets

### 10.1 RollingUpdate

Instead of pulling a second image version, change an environment variable to demonstrate a changed Pod template without requiring another image.

```bash
kubectl set env statefulset/ledger -n lab-workloads APP_REVISION=v2
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl exec -n lab-workloads ledger-0 -- printenv APP_REVISION
```

Expected v2. If two replicas exist, verify the other:

```bash
kubectl exec -n lab-workloads ledger-1 -- printenv APP_REVISION
kubectl exec -n lab-workloads ledger-1 -- cat /data/index.html
```

RollingUpdate normally replaces the highest ordinal first and waits until it is Ready before moving to the next lower ordinal. Stable data is preserved. Use kubectl get pods -n lab-workloads -w in a second terminal while the rollout runs to observe the order, which may be fast.

```bash
kubectl rollout history statefulset/ledger -n lab-workloads
```

### 10.2 Optional - Partitioned rolling update (two replicas)

A partition controls which ordinals get the new template; Pods with ordinal >= partition are updated.

```bash
kubectl patch statefulset ledger -n lab-workloads --type=merge -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"partition":1}}}}'
kubectl set env statefulset/ledger -n lab-workloads APP_REVISION=v3
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl exec -n lab-workloads ledger-0 -- printenv APP_REVISION
kubectl exec -n lab-workloads ledger-1 -- printenv APP_REVISION
```

Expected: ledger-0 remains v2; ledger-1 becomes v3. Useful when testing an update on one replica of an application that supports mixed versions. This is not an automatic database compatibility guarantee.

Promote the update to all replicas:

```bash
kubectl patch statefulset ledger -n lab-workloads --type=merge -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
kubectl exec -n lab-workloads ledger-0 -- printenv APP_REVISION
```

Expected: v3.

### 10.3 Optional - OnDelete strategy

Change the strategy, explicitly clear the previous rollingUpdate settings, and change the template:

```bash
kubectl patch statefulset ledger -n lab-workloads --type=merge -p '{"spec":{"updateStrategy":{"type":"OnDelete","rollingUpdate":null}}}'
kubectl set env statefulset/ledger -n lab-workloads APP_REVISION=v4
kubectl exec -n lab-workloads ledger-0 -- printenv APP_REVISION
```

The existing Pod does not automatically receive v4. OnDelete waits for each Pod to be deleted and recreated manually.

```bash
kubectl delete pod ledger-0 -n lab-workloads
kubectl wait --for=condition=Ready pod/ledger-0 -n lab-workloads --timeout=120s
kubectl exec -n lab-workloads ledger-0 -- printenv APP_REVISION
```

If wait reports NotFound because the replacement is not yet created, use kubectl get pods -n lab-workloads and repeat wait once it appears. Expected v4. If using two replicas, ledger-1 retains its earlier revision until replaced. Restore the automatic strategy:

```bash
kubectl patch statefulset ledger -n lab-workloads --type=merge -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"partition":0}}}}'
kubectl rollout status statefulset/ledger -n lab-workloads --timeout=180s
```

These imperative updates affect the live object, not the original local YAML. Reapplying the original manifest can change these settings back; keep manifests synchronized when developing real workloads.

### 10.4 Diagnostic scenario: a new StatefulSet revision never becomes Ready

A StatefulSet with OrderedReady behavior may stop a rollout when a replacement Pod fails readiness. Later ordinals are handled according to the update strategy; unlike a stateless Deployment, blindly deleting all members may harm data safety.

~~~text
ledger-1 gets new template -> fails Ready -> rollout waits
ledger-0 remains old template
       |
restore previous template
       |
inspect failed ordinal; if needed recreate ONLY failed Pod
       |
stable PVC remains attached to identity
~~~

Read revision and per-Pod status:

~~~bash
kubectl get sts ledger -n lab-workloads -o yaml
kubectl get pods -n lab-workloads -o wide
kubectl rollout history sts/ledger -n lab-workloads
kubectl get controllerrevision -n lab-workloads
kubectl get pvc -n lab-workloads
~~~

If a rollout is stalled, inspect the failed Pod's events and logs and compare the desired template with known-good revision. Restore a verified previous template (for example rollout undo with a checked revision where applicable). A known StatefulSet rolling-update issue can require deleting the already-created bad Pod after restoring the good template, so the controller recreates it correctly. Never delete the PVC to fix an application image or readiness error. This is a diagnostic scenario, not an instruction to break the training ledger deliberately; run only while it exists.

StatefulSet stable identity is not database replication. A two-replica ledger with two distinct files does not replicate transactions. Production stateful systems must implement their own replication, quorum, backup and recovery.

## 11. StatefulSet deletion and PVC retention

Scale down to zero first for orderly termination:

```bash
kubectl scale statefulset ledger -n lab-workloads --replicas=0
kubectl get pods -n lab-workloads
```

Wait until both Pods are gone (repeat get pods). Then:

```bash
kubectl delete statefulset ledger -n lab-workloads
kubectl get pvc -n lab-workloads
kubectl get pv lab18-pv-worker1 lab18-pv-worker2
kubectl delete service ledger -n lab-workloads
```

The retained claims still exist. A recreated StatefulSet with matching names and compatible claim templates can reuse the claims. The default Retain behavior is also specified explicitly in our manifest.

- whenScaled: Delete can delete claims for ordinals removed by scaling.
- whenDeleted: Delete can delete automatically generated claims when the StatefulSet is deleted.
- These policies govern claim lifecycle, not the PV's underlying storage reclaim policy. A PVC deletion may delete a dynamically provisioned cloud disk if the PV's reclaim policy is Delete. Be careful with production data.

Cleanup for this lab:

```bash
kubectl delete pvc data-ledger-0 -n lab-workloads --ignore-not-found
kubectl delete pvc data-ledger-1 -n lab-workloads --ignore-not-found
kubectl get pv lab18-pv-worker1 lab18-pv-worker2
kubectl delete pv lab18-pv-worker1 lab18-pv-worker2
kubectl delete sc lab18-local
```

The Retain PVs keep local files until manually removed. On worker1 and worker2 after confirming the dedicated lab path is not mounted/used, run:

```bash
sudo ls -la /mnt/lab18-ledger
sudo rm -f /mnt/lab18-ledger/index.html
sudo rmdir /mnt/lab18-ledger
```

If rmdir fails because it contains additional files, inspect and remove only files created for this lab. Leave other paths untouched. Now proceed to Jobs.


## Part B - Jobs

## 12. What is a Job?

> **Related lab:** Jobs build on Pod commands and restart policies in [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md); the StatefulSet storage exercises are not a prerequisite for Jobs/CronJobs.

A Job runs one or more Pods until a specified number of successful completions is reached. Unlike a Deployment, the work is supposed to finish.

Examples: nightly report generation, a one-off data export, running a test suite, a database migration or converting a batch of files.

```text
Job created -> Pod starts -> command runs -> exit code 0
                     |
                 exit code != 0
                     |
                 retry according to configured policy
```

A Job Pod uses restartPolicy Never or OnFailure, not Always.

- Never: a failed container is not restarted in that Pod; the Job controller can create a new Pod.
- OnFailure: kubelet can restart a failed container within its Pod, and failures count toward the Job retry policy.
- For troubleshooting beginners, Never makes individual failed Pods easier to inspect.

A Job can retry, so a real task should be idempotent (safe to repeat) or use a reliable mechanism to avoid duplicate effects.

## 13. Create a one-time Job imperatively

```bash
kubectl create job hello-job -n lab-workloads --image=busybox:1.37 -- sh -c 'echo "Starting report"; sleep 5; echo "Report ready"'
kubectl get jobs -n lab-workloads
kubectl get pods -n lab-workloads -l batch.kubernetes.io/job-name=hello-job
kubectl wait --for=condition=Complete job/hello-job -n lab-workloads --timeout=120s
kubectl logs job/hello-job -n lab-workloads
kubectl describe job hello-job -n lab-workloads
```

Expected output:

```text
Starting report
Report ready
```

- create job creates the Job resource.
- --image identifies the container image.
- -- separates kubectl options from the command run inside the Pod.
- sleep simulates processing time.
- kubectl wait waits for the Job to be Complete.
- kubectl logs job/hello-job selects a Pod belonging to the Job; a completed Pod retains logs while it exists.
- describe shows conditions, Pods, and events.

The Pod becomes Completed and the Job shows 1/1 completions. Kubernetes does not keep it running after success.

```bash
kubectl delete job hello-job -n lab-workloads
```

Deleting the Job normally deletes its owned Pods too.

## 14. Create a declarative Job

Create report-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report-job
  namespace: lab-workloads
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: report
        image: busybox:1.37
        command:
        - sh
        - -c
        - |
          echo "Processing orders"
          sleep 5
          echo "Processed 3 sample orders"
          echo "Report completed"
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f report-job.yaml
kubectl wait --for=condition=Complete job/report-job -n lab-workloads --timeout=120s
kubectl get job report-job -n lab-workloads
kubectl logs job/report-job -n lab-workloads
```

| Field | Explanation |
|---|---|
| apiVersion: batch/v1 | Stable API for Jobs and CronJobs |
| completions | Number of successful Pod completions desired |
| parallelism | Maximum desired number of concurrently active Pods under normal scheduling |
| backoffLimit | Retry limit for failed work, rather than an unlimited retry loop |
| template | Template for Job-owned Pods |
| restartPolicy | Never or OnFailure |
| command | The task executes once per Pod attempt and exits |

This simulation writes only logs. Actual generated report files would need to be written to an appropriate persistent destination instead of a container's temporary filesystem.

```bash
kubectl delete job report-job -n lab-workloads
```

## 15. Multiple completions and parallelism

Imagine a batch that requires three successful executions. Configure a simple fixed completion count. This example runs a repeated independent task; it does not automatically split a real dataset.

Create multi-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: multi-job
  namespace: lab-workloads
spec:
  completions: 3
  parallelism: 1
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: task
        image: busybox:1.37
        command: ["sh", "-c", "echo Processing; sleep 10; echo Finished"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f multi-job.yaml
kubectl get pods -n lab-workloads -l batch.kubernetes.io/job-name=multi-job -w
```

Press Ctrl+C once you have observed the active and completed Pods. Wait for the Job to finish:

```bash
kubectl wait --for=condition=Complete job/multi-job -n lab-workloads --timeout=180s
kubectl get job multi-job -n lab-workloads
kubectl get pods -n lab-workloads -l batch.kubernetes.io/job-name=multi-job
kubectl logs -n lab-workloads -l batch.kubernetes.io/job-name=multi-job --prefix=true
```

Expected: 3/3 successful completions, usually three Completed Pods, with only one active at a time in normal operation.

### 15.1 Repeat with parallelism 2

```bash
kubectl delete job multi-job -n lab-workloads
vi multi-job.yaml
```

Change parallelism: 1 to parallelism: 2. Save and recreate:

```bash
kubectl apply -f multi-job.yaml
kubectl get pods -n lab-workloads -l batch.kubernetes.io/job-name=multi-job -w
```

Press Ctrl+C and inspect:

```bash
kubectl wait --for=condition=Complete job/multi-job -n lab-workloads --timeout=180s
kubectl get job multi-job -n lab-workloads
kubectl delete job multi-job -n lab-workloads
```

| Configuration | Typical behavior without failures |
|---|---|
| completions: 3, parallelism: 1 | Three successful executions, one active at a time |
| completions: 3, parallelism: 2 | Three successful executions, up to two active at a time |

The scheduler may run fewer Pods if worker resources are inadequate. Controller reconciliation, replacement Pods and terminating Pods can temporarily differ from the desired concurrency. Do not set unnecessarily large parallelism on the micro workers.

### 15.2 Optional Indexed Job

An Indexed Job assigns a predictable completion index (0 to completions-1) so an application can identify its own partition of work.

Create indexed-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: indexed-job
  namespace: lab-workloads
spec:
  completionMode: Indexed
  completions: 3
  parallelism: 1
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: task
        image: busybox:1.37
        command: ["sh", "-c", "echo Processing partition $JOB_COMPLETION_INDEX; sleep 3"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f indexed-job.yaml
kubectl wait --for=condition=Complete job/indexed-job -n lab-workloads --timeout=180s
kubectl logs -n lab-workloads -l batch.kubernetes.io/job-name=indexed-job --prefix=true
kubectl get job indexed-job -n lab-workloads -o yaml
kubectl delete job indexed-job -n lab-workloads
```

For each successful index expect a message Processing partition 0, 1 or 2, not necessarily sorted. Kubernetes sets JOB_COMPLETION_INDEX. An application can use that index to choose a file or data partition; Kubernetes does not split the data itself.

## 16. Demonstrate Job failure and retries

Create failing-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: failing-job
  namespace: lab-workloads
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: task
        image: busybox:1.37
        command: ["sh", "-c", "echo Simulated task error; exit 1"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f failing-job.yaml
kubectl wait --for=condition=Failed job/failing-job -n lab-workloads --timeout=180s
kubectl get job failing-job -n lab-workloads
kubectl get pods -n lab-workloads -l batch.kubernetes.io/job-name=failing-job
kubectl describe job failing-job -n lab-workloads
kubectl logs -n lab-workloads -l batch.kubernetes.io/job-name=failing-job --prefix=true
```

Expected: the task prints Simulated task error, exits with status 1, and the Job eventually becomes Failed with reason BackoffLimitExceeded; with Never and this retry limit, normally one initial attempt and one retry occur. The Job controller backs off before another attempt. Exact timing and counts can differ if infrastructure failures intervene.

The Job is failed, rather than a continuously restarted Deployment. Failed Job Pods can be inspected using describe pod and logs. If no container starts, check scheduling or image pull events instead.

### 16.1 Fix and rerun

Job Pod templates are generally immutable once created; do not expect changing a command in an existing finished Job to rerun it.

```bash
kubectl delete job failing-job -n lab-workloads
vi failing-job.yaml
```

Replace the command with:

```yaml
        command: ["sh", "-c", "echo Problem fixed; exit 0"]
```

Save and rerun:

```bash
kubectl apply -f failing-job.yaml
kubectl wait --for=condition=Complete job/failing-job -n lab-workloads --timeout=120s
kubectl logs job/failing-job -n lab-workloads
kubectl delete job failing-job -n lab-workloads
```

Expected: Problem fixed.

In real systems, use a new unique Job name or an approved rerun process if you need to retain the previous execution history.

## 17. Control how long a Job may run

Create deadline-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: deadline-job
  namespace: lab-workloads
spec:
  activeDeadlineSeconds: 20
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: task
        image: busybox:1.37
        command: ["sh", "-c", "echo Starting slow task; sleep 90"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f deadline-job.yaml
kubectl wait --for=condition=Failed job/deadline-job -n lab-workloads --timeout=120s
kubectl describe job deadline-job -n lab-workloads
kubectl delete job deadline-job -n lab-workloads
```

Expected: DeadlineExceeded. The Job's active deadline applies to the duration of the Job across its attempts and includes time after it starts, not just CPU execution time. If a Pod is slow to schedule, it may hit the deadline even before its command starts.

Distinguish:

- backoffLimit limits retries.
- activeDeadlineSeconds limits how long the Job may be active and takes precedence over the retry limit.
- Neither is the same as CronJob startingDeadlineSeconds (explained later).

## 18. Automatic Job cleanup using TTL

Create ttl-job.yaml:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ttl-job
  namespace: lab-workloads
spec:
  ttlSecondsAfterFinished: 60
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: task
        image: busybox:1.37
        command: ["sh", "-c", "echo Temporary report complete"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
```

```bash
kubectl apply -f ttl-job.yaml
kubectl wait --for=condition=Complete job/ttl-job -n lab-workloads --timeout=120s
kubectl logs job/ttl-job -n lab-workloads
kubectl get jobs -n lab-workloads -w
```

After approximately 60 seconds from terminal Job status, Kubernetes can clean up the Job and owned Pods. Press Ctrl+C when it disappears, then:

```bash
kubectl get job ttl-job -n lab-workloads
```

Expected: NotFound after cleanup. TTL is eligibility for cleanup, not a guaranteed exact deletion timestamp. It applies to finished successful and failed Jobs. Save useful logs before objects are removed. In production, use central log collection where needed.

## Part C - CronJobs

## 19. What is a CronJob?

A CronJob creates Jobs according to a recurring schedule, and each Job runs its task through one or more Pods. It is similar to scheduling Linux cron tasks, but Kubernetes handles the workload resources and execution.

```text
Every scheduled time:
CronJob -> Job -> Pod -> task completes
```

Use it for scheduled batch processing, recurring reports, maintenance scripts, data exports and application-approved backup routines. Our report simulation does not perform a real backup.

### 19.1 Cron schedule syntax

There are five fields, in this order:

```text
minute hour day-of-month month day-of-week

  *     *         *        *         *
```

| Field | Examples |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-6 (0 Sunday) |

| Expression | Meaning |
|---|---|
| * * * * * | Every minute |
| */5 * * * * | Every five minutes |
| 0 * * * * | At the start of every hour |
| 0 2 * * * | Every day at 02:00 |
| 30 18 * * 1-5 | Weekdays at 18:30 |
| 0 0 1 * * | At midnight on the first day of each month |

Schedule interpretation follows the CronJob timeZone, not necessarily the clock shown on your workstation. Explicitly use Asia/Kolkata for Indian Standard Time or Etc/UTC for UTC. Kubernetes v1.35 supports spec.timeZone. Do not place CRON_TZ or TZ inside the schedule string.

## 20. Create a CronJob using YAML

Create report-cronjob.yaml:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: report-cron
  namespace: lab-workloads
spec:
  schedule: "* * * * *"
  timeZone: Asia/Kolkata
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 30
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  suspend: false
  jobTemplate:
    spec:
      backoffLimit: 1
      activeDeadlineSeconds: 45
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: report
            image: busybox:1.37
            command:
            - sh
            - -c
            - |
              echo "Starting scheduled report"
              date -u
              sleep 5
              echo "Report completed"
            resources:
              requests:
                cpu: "10m"
                memory: "16Mi"
              limits:
                memory: "64Mi"
```

```bash
kubectl apply -f report-cronjob.yaml
kubectl get cronjob report-cron -n lab-workloads
kubectl describe cronjob report-cron -n lab-workloads
kubectl get jobs -n lab-workloads -w
```

A CronJob does not necessarily create a Job immediately upon applying. Wait for the next minute boundary, then observe three scheduled runs. Press Ctrl+C. The history limit of 2 means Kubernetes eventually retains only the two most recent successful scheduled Jobs. Inspect:

```bash
kubectl get cronjobs -n lab-workloads
kubectl get jobs -n lab-workloads --sort-by=.metadata.creationTimestamp
kubectl get pods -n lab-workloads
```

Copy one generated Job name from the output (for example report-cron-12345678, which is fictional) and replace JOB_NAME:

```bash
kubectl logs job/JOB_NAME -n lab-workloads
kubectl describe job JOB_NAME -n lab-workloads
```

Expected: Starting scheduled report, UTC timestamp, Report completed. The schedule uses IST; date -u intentionally prints UTC to illustrate that container timezone and schedule timezone are separate.

### 20.1 YAML explanation

| Field | Purpose |
|---|---|
| schedule | Cron expression for recurring execution |
| timeZone | Time zone used to interpret that schedule |
| concurrencyPolicy | Handling overlap between Jobs created by this CronJob |
| startingDeadlineSeconds | How late a missed scheduled execution may be started |
| successfulJobsHistoryLimit | Max retained successful Jobs managed by the CronJob |
| failedJobsHistoryLimit | Max retained failed Jobs managed by the CronJob |
| suspend | Whether subsequent scheduled executions should start |
| jobTemplate | Blueprint for every new Job |
| jobTemplate.spec.activeDeadlineSeconds | Limits how long each individual Job may remain active |

The minute schedule is just for short training. Real production schedules should reflect workload duration, time zone and resources.

## 21. Suspend, resume and change the schedule

Suspend new scheduled runs:

```bash
kubectl patch cronjob report-cron -n lab-workloads --type=merge -p '{"spec":{"suspend":true}}'
kubectl get cronjob report-cron -n lab-workloads
```

SUSPEND should show True. Existing Jobs continue to run; suspend does not terminate them. Wait across a minute boundary and observe that no new scheduled Jobs are created.

Resume:

```bash
kubectl patch cronjob report-cron -n lab-workloads --type=merge -p '{"spec":{"suspend":false}}'
kubectl get cronjob report-cron -n lab-workloads
```

SUSPEND becomes False. A missed schedule still within the start deadline can be picked up; without a deadline, resuming may start accumulated missed runs. Our 30-second deadline helps limit catch-up.

Change the frequency to once every five minutes:

```bash
kubectl patch cronjob report-cron -n lab-workloads --type=merge -p '{"spec":{"schedule":"*/5 * * * *"}}'
kubectl get cronjob report-cron -n lab-workloads
```

The change affects future Jobs; existing Jobs are not updated. Suspend again before the next exercise:

```bash
kubectl patch cronjob report-cron -n lab-workloads --type=merge -p '{"spec":{"suspend":true}}'
```

## 22. Trigger a CronJob manually without waiting

Even while the CronJob is suspended, you can create a separate one-time Job from its template for testing.

```bash
kubectl create job manual-report -n lab-workloads --from=cronjob/report-cron
kubectl wait --for=condition=Complete job/manual-report -n lab-workloads --timeout=120s
kubectl logs job/manual-report -n lab-workloads
kubectl get jobs -n lab-workloads
kubectl delete job manual-report -n lab-workloads
```

This creates an independently named Job from the current jobTemplate. It is not a normal scheduled execution and is not blocked by the CronJob suspend setting. Do not rely on the CronJob's concurrency policy to prevent a manually created Job from overlapping scheduled work. Delete it explicitly when finished.

```bash
kubectl delete cronjob report-cron -n lab-workloads
```

Deletion normally cascades to the CronJob's owned Jobs and their owned Pods.

## 23. CronJob concurrency policies

| Policy | Behavior when the next scheduled time arrives and a previous owned Job remains active |
|---|---|
| Allow (default) | May start another Job alongside the previous one |
| Forbid | Skips the overlapping run while the previous Job is active; missed executions may be considered within the deadline |
| Replace | Replaces the previously active Job with a new run |

These policies only apply to Jobs managed by the same CronJob. There is no global lock across different CronJobs.

### 23.1 Optional practical demonstration with Forbid

Use a short-lived demo that lasts longer than its schedule interval. Do not run this exercise concurrently with other labs on the micro workers.

Create slow-cronjob.yaml:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: slow-cron
  namespace: lab-workloads
spec:
  schedule: "* * * * *"
  timeZone: Asia/Kolkata
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 15
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 0
      activeDeadlineSeconds: 110
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: task
            image: busybox:1.37
            command: ["sh", "-c", "echo Begin; sleep 75; echo Finished"]
            resources:
              requests:
                cpu: "10m"
                memory: "16Mi"
              limits:
                memory: "64Mi"
```

```bash
kubectl apply -f slow-cronjob.yaml
kubectl get jobs -n lab-workloads -w
```

Observe across two or three minute boundaries:

- First Job starts and runs approximately 75 seconds after the container starts.
- The next minute arrives while it is still running, so Forbid prevents a second overlapping scheduled Job.
- A later eligible schedule can start another Job after completion.

Press Ctrl+C. Suspend and examine events:

```bash
kubectl patch cronjob slow-cron -n lab-workloads --type=merge -p '{"spec":{"suspend":true}}'
kubectl describe cronjob slow-cron -n lab-workloads
kubectl get jobs -n lab-workloads
```

Allow the active Job to complete if present, then delete the CronJob:

```bash
kubectl delete cronjob slow-cron -n lab-workloads
```

Forbid prevents overlapping normal scheduled Jobs but does not guarantee exactly-once execution. Kubernetes CronJob scheduling is approximate; real tasks should tolerate occasional duplicate or missed runs.

### 23.2 Comparing policies with a timeline

```text
Schedule: every minute; task takes 75 seconds

Allow:    A [----------]
                 B [----------]    (overlap)

Forbid:   A [----------]
                 X                 (skip while A is running)

Replace:  A [------X]
                 B [------X]       (old task interrupted)
```

Replace is risky for tasks that must complete all writes or transactions. Allow can exhaust resources if long-running Jobs accumulate. Forbid is a reasonable default for simple maintenance tasks that must not overlap, but confirm the application's reliability requirements.

### Scheduling reliability and idempotency

CronJob schedules are interpreted by the controller. Set spec.timeZone explicitly when business time matters, such as Asia/Kolkata for a local report or Etc/UTC for a cross-region operational task. Change the timezone or schedule only after confirming its intended local time. startingDeadlineSeconds bounds how late a missed schedule can start; activeDeadlineSeconds on the created Job bounds its run duration. They are different.

~~~text
scheduled 02:00 ---- controller resumes 02:02 ---- 02:10
                       |                            |
starting deadline 300s -> eligible               too late
Job runtime deadline starts with Job execution
~~~

Controller processing is approximate. Job applications should tolerate retries, repeated execution and missed schedules. For example, an import Job should use a unique source transaction ID and upsert or validate already processed data rather than double-counting every retry. ConcurrencyPolicy Forbid applies to Jobs from that particular CronJob, not every Job in the namespace. Suspend prevents new scheduled Jobs; running Jobs are not automatically stopped. When unsuspending, missed schedules can become eligible subject to deadlines, so test this cautiously.

~~~bash
kubectl explain cronjob.spec.timeZone
kubectl explain cronjob.spec.startingDeadlineSeconds
kubectl explain cronjob.spec.concurrencyPolicy
kubectl explain job.spec.activeDeadlineSeconds
kubectl explain job.spec.backoffLimit
~~~

## Part D - CKA troubleshooting and independent exercises

## 24. Common errors

| Symptom | Possible cause | How to investigate |
|---|---|---|
| StatefulSet 0/2 Ready, PVC Pending | Static PV missing, wrong class, incorrect size, insufficient eligible nodes | describe pvc, describe pod, get pv |
| Stateful Pod Pending on another node | Local PV node affinity | describe pod, describe pv |
| StatefulSet stuck at first ordinal | Initial Pod is not Ready under OrderedReady | describe pod, logs, readiness probe |
| Headless DNS name not resolving | Wrong serviceName/selector, Pod not Ready, DNS propagation | get svc, get endpointslice, nslookup |
| Rolling update stuck | Updated readiness probe or application fails | describe pod, logs, rollout status |
| Job stays active | Task never exits, image/scheduling problem | describe job, get pods, logs |
| Job Failed | Exit status nonzero, retries exhausted or deadline exceeded | describe job, inspect Pods/logs |
| Job spec.template immutable | Attempted to alter a Job's existing Pod template | Create a new Job or delete and recreate the lab Job |
| Job logs unavailable | Job or Pod removed by TTL cleanup/history limits | Inspect promptly or use appropriate log collection |
| CronJob never creates Jobs | Suspended, invalid/incorrect schedule, timezone, start deadline, missed schedules | describe cronjob, get jobs, events |
| More Jobs than expected | Allow policy, manual runs, separate CronJobs or schedule catch-up | inspect owners, concurrency policy and deadline |

For a StatefulSet failed rollout, restoring a working template may not automatically repair a Pod already stuck in a bad revision. Once the correct template is restored, it may also be necessary to delete the affected bad Pod so the controller recreates it. Diagnose and verify the correct template first; never delete its PVC merely to fix an image error.

### 24.1 Useful diagnostics

```bash
kubectl get statefulsets,jobs,cronjobs -n lab-workloads
kubectl get pods,pvc -n lab-workloads -o wide
kubectl get pv
kubectl get events -n lab-workloads --sort-by=.metadata.creationTimestamp
kubectl get svc,endpointslice -n lab-workloads
```

For a particular resource replace NAME:

```bash
kubectl describe statefulset NAME -n lab-workloads
kubectl describe job NAME -n lab-workloads
kubectl describe cronjob NAME -n lab-workloads
kubectl describe pod NAME -n lab-workloads
kubectl logs job/NAME -n lab-workloads
```

## 25. Independent CKA-style exercises

These are original practice tasks designed around the covered concepts, not actual exam questions. Keep at most two tiny Pods active at a time, and clean up each exercise before proceeding.

### Exercise 1 - StatefulSet network identity

Create a headless Service named practice-web and a two-replica StatefulSet named practice-web using the BusyBox HTTP server example without persistent volumes. Verify Pod names and individual DNS records. Delete ordinal 0 and observe that its name is reused. Explain why stable identity alone does not preserve file data.

### Exercise 2 - StatefulSet with individual storage

Prepare two dedicated local directories and PVs as in Part A with a non-default class named practice-storage. Create a StatefulSet named practice-db with one 128Mi PVC per ordinal and two replicas. Write a distinct message into each mounted directory, scale from 2 to 1 and back to 2, and verify the data for ordinal 1. Use Retain and manually clean up the backend after deleting consumers and claims.

### Exercise 3 - One-time batch task

Create a Job named practice-report with BusyBox, which prints the date and exits successfully. Confirm Complete status and read its logs.

### Exercise 4 - Fixed completions

Create a Job named practice-batch with completions: 4, parallelism: 2 and restartPolicy: Never. Each Pod should print Finished and exit. Verify 4/4 completions (allow parallelism: 1 if worker capacity is insufficient).

### Exercise 5 - Failure and timeout

Create a Job that deliberately exits with an error. Set backoffLimit: 1. Diagnose the failure, delete/recreate it with a corrected command. Then create a separate Job sleeping 60 seconds, with activeDeadlineSeconds: 15, and inspect why it fails.

### Exercise 6 - Scheduled task

Create a CronJob named practice-schedule scheduled every two minutes in Asia/Kolkata. Configure Forbid, one successful history entry and one failed entry. Observe an execution, suspend it, manually trigger a Job from its template, inspect logs and delete both resources.

## 26. CKA command reference

| Command | Purpose |
|---|---|
| kubectl get sts -n lab-workloads | List StatefulSets |
| kubectl scale sts NAME --replicas=2 -n lab-workloads | Change replica count |
| kubectl rollout status sts/NAME -n lab-workloads | Check StatefulSet rollout |
| kubectl get pvc -n lab-workloads | Check per-ordinal storage |
| kubectl create job NAME --image=busybox:1.37 -n lab-workloads -- echo hello | Create a one-time Job |
| kubectl get jobs -n lab-workloads | List Jobs |
| kubectl logs job/NAME -n lab-workloads | Read Job Pod logs |
| kubectl get cj -n lab-workloads | List CronJobs |
| kubectl create job MANUAL --from=cronjob/NAME -n lab-workloads | Run a Job from a CronJob template |
| kubectl delete job NAME -n lab-workloads | Remove a Job and normally its Pods |
| kubectl delete cronjob NAME -n lab-workloads | Remove schedules and normally their owned Jobs |

Generate YAML for imperative commands without sending changes to the API:

```bash
kubectl create job quick-job -n lab-workloads --image=busybox:1.37 --dry-run=client -o yaml -- echo hello > quick-job.yaml
kubectl create cronjob quick-cron -n lab-workloads --image=busybox:1.37 --schedule="*/5 * * * *" --dry-run=client -o yaml -- echo hello > quick-cron.yaml
```

Then adjust the generated manifest with resource requests, policy settings, timeZone, or other necessary fields before applying.

Field lookup via kubectl explain:

```bash
kubectl explain statefulset.spec.volumeClaimTemplates
kubectl explain statefulset.spec.persistentVolumeClaimRetentionPolicy
kubectl explain statefulset.spec.updateStrategy
kubectl explain job.spec
kubectl explain job.spec.backoffLimit
kubectl explain job.spec.ttlSecondsAfterFinished
kubectl explain cronjob.spec
kubectl explain cronjob.spec.jobTemplate
kubectl explain cronjob.spec.timeZone
```

## 27. Cleanup

Inspect resources before deletion:

```bash
kubectl get sts,jobs,cronjobs,pods,pvc -n lab-workloads
kubectl get pv
kubectl get sc
```

If an exercise is still active, suspend its CronJob and delete the intended CronJob/Jobs. Scale StatefulSets to zero and delete them before deleting their claims. The namespace is dedicated to these exercises; when finished, delete it:

```bash
kubectl delete namespace lab-workloads
kubectl get namespaces
```

PVs and StorageClasses are cluster-scoped. Ensure the lab18 PVs/classes and any practice PVs/classes have been removed separately after their claims were safely cleaned up. Check both worker directories and remove only the files you created. No new EFS, EBS volumes or AWS add-ons are required by this lab.

## 28. Learning outcomes

Participants should now be able to:

- Select Deployment, StatefulSet, Job or CronJob based on workload requirements.
- Use headless Services, stable Pod names, individual PVCs and retained data.
- Observe StatefulSet scaling, rolling updates, a partition and OnDelete behavior.
- Create and monitor complete, failed, parallel, indexed and time-limited Jobs.
- Configure CronJob schedules, time zones, concurrency, history and suspension.
- Trigger scheduled-task templates manually and troubleshoot errors.
- Clean up resources safely without destroying unrelated persistent storage.

## Official Kubernetes v1.35 references

- StatefulSets: https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/
- StatefulSet basics: https://v1-35.docs.kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/
- Jobs: https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/job/
- Automatic cleanup for finished Jobs: https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/ttlafterfinished/
- CronJobs: https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/


