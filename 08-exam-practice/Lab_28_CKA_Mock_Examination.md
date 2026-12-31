# Lab 28 — CKA Mock Examination (Original Practice)

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working healthy cluster.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pods and diagnostics.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployments.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Troubleshooting workflow.

Complete the core topics across the [repository index](../README.md) before starting. The per-question study links are in the answer key, so they do not interrupt the timed attempt. No live etcd restore, upgrade, remote AWS storage or addon installation is required during the mock.

[Back to the lab library](../README.md)

## Instructions
Original exam-style tasks, not official exam questions or leaked material. Use the existing kubeadm cluster. Suggested timed practice: 120 minutes, 100 marks, independently. No internet solution searches except approved Kubernetes documentation. All objects in mock namespaces except explicitly named cluster-scoped resources. The official CKA domain weights are reflected below (25 architecture / 15 workloads / 20 networking / 10 storage / 30 troubleshooting). Some architecture recovery tasks are simulated/read-only because actual shared cluster downtime is unsafe. Do not operate on other participants' workloads.

## How to use this mock

This is a capstone, not a new-topic tutorial. It assesses skills from the earlier labs. Complete the questions without the answer key first, then use the detailed solutions to find gaps in your understanding.

| Phase | Minutes | Points |
|---|---:|---:|
| Architecture | 28 | 25 |
| Workloads | 18 | 15 |
| Networking | 24 | 20 |
| Storage | 12 | 10 |
| Troubleshooting | 30 | 30 |
| Final review | 8 | — |

~~~text
                  kubectl / API server
                          |
      +-------------------+------------------+
      |                   |                  |
  Authorization       Scheduling         Controllers
  SA / Role          nodeSelector        Deploy / HPA
      |                   |                  |
      +-------------------+------------------+
                          |
              Pods <--- Service <--- Client
                |           |         (DNS / policy)
             PVC / PV    Ingress / HTTPRoute
                |
           Local worker disk
~~~

Real-world scenario: you are the on-call engineer of a small application platform. You need to establish access, deploy and expose applications, protect network traffic, retain data and repair deliberate failures without interrupting unrelated workloads.

Before timing, verify the context and node health:

~~~bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
kubectl version
~~~

Use the existing one-control-plane, two-worker Ubuntu 24.04 kubeadm cluster. With 1 GiB RAM on each t3.micro worker, avoid installing new addons and stop nonessential lab workloads first (only with instructor approval). Keep replicas low and inspect scheduling events rather than forcing placement. If the cluster cannot fit the workloads, record valid manifests and demonstrate sections sequentially with instructor approval. No AWS resources are created.

## Instructor setup
Run once on the training cluster after clearing previous labs. Each participant should have their own cluster. If namespace names collide, choose a unique prefix and substitute everywhere.
~~~bash
kubectl create ns cka-mock
kubectl create ns cka-mock-client
kubectl create deployment broken -n cka-mock --image=nginx:does-not-exist-cka
kubectl create deployment service-demo -n cka-mock --image=nginx:stable-alpine
kubectl set resources deploy service-demo -n cka-mock --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deploy service-demo -n cka-mock --port=80
kubectl patch svc service-demo -n cka-mock --type=merge -p '{"spec":{"selector":{"app":"wrong"}}}'
kubectl run test-client -n cka-mock-client --image=busybox:1.37 --command -- sleep 7200
~~~
The broken Deployment and incorrect Service selector are deliberate faults. Wait for the healthy service-demo and test-client before starting the clock. Instructor provides actual worker names and protected snapshot destination. No external cloud resources. Keep no more than a few replicas active at once.

## Questions (100 marks)
### A — Architecture, installation and configuration (25)
1. (6) Create ServiceAccount auditor in cka-mock. Grant list/get Pods only in that namespace using Role and RoleBinding. Verify with impersonation; deletion must be denied.
2. (5) Locate kubeadm-config and API server static manifest. Record API port, etcd endpoint, and one runtime/CNI interface finding into ~/mock-architecture.txt.
3. (6) Create a Kustomize base for one nginx Deployment and overlay with prefix exam-, namespace cka-mock, one replica, and ConfigMap with a training value. Render and apply. Alternatively create a small Helm chart and install as mock-chart; document chosen tool.
4. (4) Create a namespaced CRD for kind ExamResource, plural examresources, group exam.training.example, v1, with string spec.message. Create a valid instance. Verify discovery.
5. (4) Write upgrade order (master then workers), identify exact repository minor and describe how to securely take and verify etcd snapshot using correct tools. Do NOT upgrade or restore during mock. 

### B — Workloads and scheduling (15)
6. (5) Create deployment web with one nginx replica and CPU/memory requests (10m/16Mi) and memory limit 64Mi. Update image to an approved different nginx tag, inspect rollout history, revert.
7. (5) Schedule a BusyBox Pod on instructor-specified worker using nodeSelector and temporary label mock-placement=target (confirm label doesn't exist first). Verify placement; remove Pod and label afterwards.
8. (5) Create HPA for web, min 1 max 2, CPU utilization target 50. If Metrics Server absent, validate object spec and describe reason status is unknown; do not install new add-ons during mock.

### C — Services and networking (20)
9. (5) Create ClusterIP Service web on port 80. Verify DNS from test-client using FQDN and HTTP.
10. (5) Create NetworkPolicy restricting web ingress to Pods in cka-mock-client namespace and TCP 80. Verify accepted client and demonstrate a blocked client when policy enforcement is available.
11. (5) Write and validate Ingress routing exam.training.example to web. Use existing class if installed. If none, generate manifest with placeholder class and validate using dry run; do not install new controller.
12. (5) Write Gateway API HTTPRoute routing exam.training.example to web with parentRef to an existing Gateway (or prepare YAML only if Gateway CRDs absent). Identify GatewayClass, listener, HTTPRoute and ReferenceGrant purpose.

### D — Storage (10)
13. (10) Create isolated local storage exercise: on chosen worker, create /mnt/cka-mock-data, ensure the directory is writable by the training BusyBox container running as root, create PV 1Gi, ReadWriteOnce, Retain, local path and mandatory node affinity; StorageClass no-provisioner, WaitForFirstConsumer; PVC 512Mi and consumer BusyBox Pod mounting /data. Write a marker, delete/recreate consumer and demonstrate persistence. If instructor prohibits SSH/disk changes, render manifest and explain verification. Remove consumer/PVC/PV/class and only the dedicated directory at end; retain other data.

### E — Troubleshooting (30)
14. (6) Repair broken Deployment; collect event evidence and make Ready.
15. (6) Repair service-demo so EndpointSlice contains correct backend; verify HTTP.
16. (6) Create a Pod crash-demo running exit 1. Diagnose with logs/previous/describe, fix using sleep 600 and verify Running.
17. (6) Create a Pending Pod with impossible nodeSelector. Diagnose FailedScheduling and correct it.
18. (6) Create a PVC with nonexistent class; explain Pending; identify valid storage options. Inspect node condition and runtime with kubectl describe and journalctl/crictl (read-only). Delete failed PVC.

## Answer key — open only after attempting the questions

These are example solutions, not the only valid approaches. Use the score sheet and the per-question criteria. Commands assume the exact fixture names, a healthy cluster and administrative access unless stated otherwise. Save each YAML example under the indicated filename before applying it.

### Q1 — Namespace-scoped access (6)

> **Related lab:** Review [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) for the account, Role, RoleBinding and authorization checks.

~~~bash
kubectl create sa auditor -n cka-mock
kubectl create role auditor --verb=get,list --resource=pods -n cka-mock
kubectl create rolebinding auditor --role=auditor --serviceaccount=cka-mock:auditor -n cka-mock
kubectl auth can-i list pods --as=system:serviceaccount:cka-mock:auditor -n cka-mock
kubectl auth can-i delete pods --as=system:serviceaccount:cka-mock:auditor -n cka-mock
~~~

Expected: yes, then no. A Role defines permissions, and a RoleBinding grants them to the service account in its namespace. Score: account/Role 2, binding 2, both checks 2.

### Q2 — Locate control-plane configuration (5)

> **Related lab:** Review [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) and [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) for configuration, runtime and control-plane components.

On the control plane:

~~~bash
kubectl -n kube-system get cm kubeadm-config -o yaml
sudo grep -E -- 'secure-port|etcd-servers' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo crictl info
kubectl -n kube-system get pods -o wide
ip link
~~~

Record observed API server and etcd endpoints (do not assume remote etcd), runtime and a CNI-related interface in ~/mock-architecture.txt. API server port is commonly 6443; verify from actual configuration. No static manifest editing. Score: kubeadm config 1, manifest/port 1, etcd 1, runtime/CNI findings 2.

### Q3 — Kustomize overlay (6)

> **Related lab:** Review [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) for packaging and [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) for configuration.

Create directories:

~~~bash
mkdir -p ~/mock-kustomize/base ~/mock-kustomize/overlays/exam
cd ~/mock-kustomize
~~~

base/app.yaml:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mock-frontend
  template:
    metadata:
      labels:
        app: mock-frontend
    spec:
      containers:
      - name: nginx
        image: nginx:stable-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
~~~

base/kustomization.yaml:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- app.yaml
~~~

overlays/exam/kustomization.yaml:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base
namePrefix: exam-
namespace: cka-mock
replicas:
- name: frontend
  count: 1
configMapGenerator:
- name: training
  literals:
  - mode=exam
~~~

~~~bash
kubectl kustomize overlays/exam
kubectl apply -k overlays/exam
kubectl get deploy,cm -n cka-mock
~~~

Expected: exam-frontend and exam-training with a generated suffix. Kustomize changes manifest output without copying the base. If choosing Helm instead, use a minimal chart with a Deployment template, namespace and values for replica count and ConfigMap; verify with helm template, helm install and helm list. Score: valid base/chart 2, customization/values 2, render and apply verification 2.

### Q4 — Extension through a CRD (4)

> **Related lab:** Review [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) for API schema and discovery.

Check the CRD does not already exist. Save as mock-crd.yaml:

~~~yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: examresources.exam.training.example
spec:
  group: exam.training.example
  scope: Namespaced
  names:
    plural: examresources
    singular: examresource
    kind: ExamResource
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              message:
                type: string
~~~

mock-instance.yaml:

~~~yaml
apiVersion: exam.training.example/v1
kind: ExamResource
metadata:
  name: example
  namespace: cka-mock
spec:
  message: hello
~~~

~~~bash
kubectl apply -f mock-crd.yaml
kubectl wait --for=condition=Established crd/examresources.exam.training.example --timeout=60s
kubectl apply -f mock-instance.yaml
kubectl api-resources --api-group=exam.training.example
kubectl get examresources -n cka-mock
~~~

A CRD extends the API; it does not automatically add a controller or business behavior. Score: CRD/schema 2, instance 1, discovery 1.

### Q5 — Upgrade and backup planning (4)

> **Related lab:** Review [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md), [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md), [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) and [Lab 26 - Kubeadm cluster upgrade](../07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md). Do not run the disruptive exercises during the mock.

~~~bash
kubectl get nodes
kubeadm version
apt-cache policy kubeadm
grep -R 'pkgs.k8s.io' /etc/apt/sources.list.d/
sudo grep -E -- 'image:|listen-client-urls|advertise-client-urls' /etc/kubernetes/manifests/etcd.yaml
~~~

Expected written plan: identify the installed version and target minor's repository; upgrade one minor at a time; preflight, verified snapshot and recoverability first; upgrade kubeadm on control plane, plan/apply, drain and upgrade kubelet/kubectl as appropriate, verify and uncordon; upgrade workers one at a time using kubeadm upgrade node and verify workloads. Follow [Lab 25](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) for matching etcd tools, TLS credentials, snapshot save to a protected destination and etcdutl snapshot status validation. [Lab 26](../07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md) contains the actual upgrade procedure. No mutation or snapshot restoration in this mock. Score: sequence 2, repository/version 1, backup and validation 1.

### Q6 — Rollout and rollback (5)

> **Related lab:** Review [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md).

~~~bash
kubectl create deployment web --image=nginx:stable-alpine -n cka-mock
kubectl set resources deployment web -n cka-mock --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl rollout status deployment web -n cka-mock --timeout=120s
kubectl set image deployment/web nginx=nginx:alpine -n cka-mock
kubectl rollout status deployment web -n cka-mock --timeout=120s
kubectl rollout history deployment web -n cka-mock
kubectl rollout undo deployment web -n cka-mock
kubectl rollout status deployment web -n cka-mock --timeout=120s
kubectl get deployment web -n cka-mock -o wide
~~~

Use instructor-approved, pullable tags. The Deployment controller creates a new ReplicaSet when the Pod template changes. Score: workload and resources 2, successful update/history 2, rollback 1.

### Q7 — Guaranteed label-based placement (5)

> **Related lab:** Review [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md).

Replace WORKER_HOSTNAME below with the actual Kubernetes worker node name; check the label is absent first.

~~~bash
kubectl get nodes --show-labels
kubectl label node WORKER_HOSTNAME mock-placement=target
~~~

mock-placement.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: mock-placement
  namespace: cka-mock
spec:
  nodeSelector:
    mock-placement: target
  containers:
  - name: busybox
    image: busybox:1.37
    command: ["sleep", "600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
~~~

~~~bash
kubectl apply -f mock-placement.yaml
kubectl get pod mock-placement -n cka-mock -o wide
kubectl delete pod mock-placement -n cka-mock
kubectl label node WORKER_HOSTNAME mock-placement-
~~~

The scheduler filters nodes using the selector; a matching label does not override insufficient capacity or taints. Score: label and selector 2, placement evidence 2, cleanup 1.

### Q8 — Horizontal Pod Autoscaler (5)

> **Related lab:** Review [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md).

~~~yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: cka-mock
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 1
  maxReplicas: 2
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
~~~

Save as mock-hpa.yaml.

~~~bash
kubectl apply -f mock-hpa.yaml
kubectl get hpa -n cka-mock
kubectl describe hpa web -n cka-mock
kubectl top pods -n cka-mock
~~~

Alternatively use kubectl autoscale deployment web --cpu=50% --min=1 --max=2 -n cka-mock with a compatible v1.35 kubectl client. CPU utilization is measured relative to the CPU request, not the node's entire CPU. Missing metrics may produce unknown utilization. Score: target and range 2, CPU metric 2, interpretation 1.

### Q9 — Reach the Service (5)

> **Related lab:** Review [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md).

~~~bash
kubectl expose deployment web -n cka-mock --port=80 --target-port=80
kubectl get svc web -n cka-mock
kubectl get endpointslices -n cka-mock -l kubernetes.io/service-name=web
kubectl exec -n cka-mock-client test-client -- nslookup web.cka-mock.svc.cluster.local
kubectl exec -n cka-mock-client test-client -- wget -q -T 5 -O - http://web.cka-mock.svc.cluster.local
~~~

Use your actual cluster DNS domain if different from cluster.local. Expected: DNS resolves to Service ClusterIP; HTTP returns nginx HTML when a Ready backend is available. Score: Service 2, DNS 1, endpoints and HTTP 2.

### Q10 — Restrict incoming traffic (5)

> **Related lab:** Review [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md).

mock-networkpolicy.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-ingress
  namespace: cka-mock
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: cka-mock-client
    ports:
    - protocol: TCP
      port: 80
~~~

~~~bash
kubectl apply -f mock-networkpolicy.yaml
kubectl exec -n cka-mock-client test-client -- wget -q -T 5 -O - http://web.cka-mock
kubectl run denied-client -n cka-mock --image=busybox:1.37 --command -- sleep 600
kubectl wait -n cka-mock --for=condition=Ready pod/denied-client --timeout=90s
kubectl exec -n cka-mock denied-client -- wget -q -T 5 -O - http://web
kubectl delete pod denied-client -n cka-mock
~~~

Expected: first request works, second times out if Calico enforces the policy and no other policy allows the traffic. If both succeed, check CNI policy enforcement, existing additive policies and actual labels. Score: correct selector 1, namespace and port 2, allowed/denied evidence 2.

### Q11 — Ingress (5)

> **Related lab:** Review [Lab 15 - Ingress with NGINX and Helm](../03-services-and-networking/Lab_15_Ingress_with_NGINX_and_Helm.md).

~~~bash
kubectl get ingressclass
~~~

Replace mock-unused with an installed class if available. mock-ingress.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mock-ingress
  namespace: cka-mock
spec:
  ingressClassName: mock-unused
  rules:
  - host: exam.training.example
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
~~~

~~~bash
kubectl apply --dry-run=server -f mock-ingress.yaml
~~~

With instructor approval and an existing controller, apply and inspect kubectl describe ingress mock-ingress -n cka-mock. Use its existing listener address/port and the Host header for testing, if reachable. An Ingress object does not itself implement traffic handling; an Ingress controller must do so. Score: class and host 2, routing backend 2, validation 1.

### Q12 — Gateway API routing (5)

> **Related lab:** Review [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) for custom APIs and [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md) for routing.

~~~bash
kubectl api-resources --api-group=gateway.networking.k8s.io
~~~

If supported, inspect GatewayClass and Gateways. Example mock-route.yaml assumes a Gateway in the same namespace; replace parent name/namespace according to the existing listener and allowedRoutes.

~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: mock-route
  namespace: cka-mock
spec:
  parentRefs:
  - name: existing-gateway
  hostnames:
  - exam.training.example
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: web
      port: 80
~~~

If CRDs exist, use kubectl apply --dry-run=server -f mock-route.yaml. Apply only with instructor approval and a compatible Gateway; inspect HTTPRoute status for Accepted and ResolvedRefs. Otherwise keep the YAML unapplied.

GatewayClass identifies an implementation; Gateway configures listeners; HTTPRoute attaches HTTP rules; ReferenceGrant permits designated cross-namespace references (for example, a backend in another namespace). Route attachment to a Gateway also depends on listener allowedRoutes. Score: parent/host 2, backend 1, purposes and validation 2.

### Q13 — Local persistent storage (10)

> **Related lab:** Review [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) and StatefulSet storage in [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md).

On the selected worker only, check the directory does not already exist before creating it:

~~~bash
sudo ls -ld /mnt/cka-mock-data
sudo mkdir /mnt/cka-mock-data
df -h /mnt/cka-mock-data
~~~

If it exists, stop and choose a new dedicated path with instructor approval. On the control plane save mock-storage.yaml, replace WORKER_HOSTNAME with the actual value of kubernetes.io/hostname, and apply:

~~~yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: mock-local
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mock-local-pv
spec:
  capacity:
    storage: 1Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: mock-local
  local:
    path: /mnt/cka-mock-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values: [WORKER_HOSTNAME]
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mock-claim
  namespace: cka-mock
spec:
  storageClassName: mock-local
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 512Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: mock-storage
  namespace: cka-mock
spec:
  containers:
  - name: busybox
    image: busybox:1.37
    command: ["sleep", "600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: mock-claim
~~~

~~~bash
kubectl apply -f mock-storage.yaml
kubectl get pv
kubectl get pvc,pod -n cka-mock -o wide
kubectl wait -n cka-mock --for=condition=Ready pod/mock-storage --timeout=120s
kubectl exec -n cka-mock mock-storage -- sh -c 'echo persistent > /data/mock-marker'
kubectl delete pod mock-storage -n cka-mock
kubectl apply -f mock-storage.yaml
kubectl wait -n cka-mock --for=condition=Ready pod/mock-storage --timeout=120s
kubectl exec -n cka-mock mock-storage -- cat /data/mock-marker
~~~

Expected: persistent. WaitForFirstConsumer considers Pod scheduling and PV node affinity; this is not replicated cloud storage or a quota on the host directory. Delete Pod then PVC then PV and StorageClass; on the selected worker remove only /mnt/cka-mock-data/mock-marker and use sudo rmdir /mnt/cka-mock-data. Retain leaves the data on disk until manually removed. Score: dedicated path/class 2, PV and node affinity 3, PVC and Pod 2, persistence and cleanup 3.

### Q14 — Image pull failure (6)

> **Related lab:** Review [Lab 02 - Docker images and Dockerfile](../00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md), [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) and [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md).

~~~bash
kubectl get pods -n cka-mock -l app=broken
kubectl describe pods -n cka-mock -l app=broken
kubectl get deploy broken -n cka-mock -o yaml
kubectl set image deployment/broken nginx=nginx:stable-alpine -n cka-mock
kubectl rollout status deployment broken -n cka-mock --timeout=120s
~~~

Use actual container name if different. Evidence: ErrImagePull/ImagePullBackOff or a failed pull event; invalid tag is the seeded root cause. Score: status/events 2, cause and repair 2, Ready verification 2.

### Q15 — Service selector failure (6)

> **Related lab:** Review [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md).

~~~bash
kubectl describe svc service-demo -n cka-mock
kubectl get pods -n cka-mock --show-labels
kubectl get endpointslices -n cka-mock -l kubernetes.io/service-name=service-demo
kubectl patch svc service-demo -n cka-mock --type=merge -p '{"spec":{"selector":{"app":"service-demo"}}}'
kubectl get endpointslices -n cka-mock -l kubernetes.io/service-name=service-demo -w
~~~

Stop watch once a ready endpoint appears (Ctrl+C). Then:

~~~bash
kubectl exec -n cka-mock-client test-client -- wget -q -T 5 -O - http://service-demo.cka-mock
~~~

DNS resolution is not proof of healthy endpoints. Score: selector/evidence 2, repair 2, ready endpoint and HTTP 2.

### Q16 — CrashLoopBackOff (6)

> **Related lab:** Review [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) and [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md).

~~~bash
kubectl run crash-demo -n cka-mock --image=busybox:1.37 --restart=Always --command -- sh -c 'echo failing; exit 1'
kubectl get pods -n cka-mock
kubectl describe pod crash-demo -n cka-mock
kubectl logs crash-demo -n cka-mock
kubectl logs crash-demo -n cka-mock --previous
kubectl delete pod crash-demo -n cka-mock
kubectl run crash-demo -n cka-mock --image=busybox:1.37 --command -- sleep 600
kubectl wait -n cka-mock --for=condition=Ready pod/crash-demo --timeout=90s
~~~

Give the failing container time to restart before reading previous logs; early requests may show that a previous instance is not yet available. Score: failure observation/logs 2, explanation and repair 2, Ready 2.

### Q17 — FailedScheduling (6)

> **Related lab:** Review [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md), [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md) and [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md).

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: pending-demo
  namespace: cka-mock
spec:
  nodeSelector:
    mock-impossible: nonexistent
  containers:
  - name: busybox
    image: busybox:1.37
    command: ["sleep", "600"]
~~~

Save as mock-pending.yaml.

~~~bash
kubectl apply -f mock-pending.yaml
kubectl describe pod pending-demo -n cka-mock
kubectl get nodes --show-labels
kubectl delete pod pending-demo -n cka-mock
kubectl run pending-demo -n cka-mock --image=busybox:1.37 --command -- sleep 600
kubectl wait -n cka-mock --for=condition=Ready pod/pending-demo --timeout=90s
~~~

Expected: FailedScheduling due to no matching nodes; corrected Pod runs if capacity permits. Score: event 2, selector diagnosis and repair 2, verification 2.

### Q18 — Unbound PVC and node diagnostics (6)

> **Related lab:** Review [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md), [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) and [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md). For resource telemetry see [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md).

mock-missing-storage.yaml:

~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: missing-storage
  namespace: cka-mock
spec:
  storageClassName: mock-nonexistent
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 128Mi
~~~

~~~bash
kubectl apply -f mock-missing-storage.yaml
kubectl describe pvc missing-storage -n cka-mock
kubectl get storageclass,pv
kubectl get nodes
kubectl describe node WORKER_HOSTNAME
~~~

On the selected node (SSH, read-only):

~~~bash
sudo journalctl -u kubelet -n 30 --no-pager
sudo crictl info
sudo crictl ps
~~~

Back on control plane:

~~~bash
kubectl delete pvc missing-storage -n cka-mock
~~~

A nonexistent StorageClass cannot provision a volume; a valid WaitForFirstConsumer class can also show Pending until a Pod needs the claim. Node conditions identify Ready, memory/disk pressure and similar issues; kubelet logs and CRI inspection distinguish node-side failures. Score: PVC diagnosis 2, valid options explanation 2, node/runtime checks and cleanup 2.
## Score sheet
| Domain | Points | Score |
|---|---:|---:|
| Architecture | 25 | |
| Workloads | 15 | |
| Networking | 20 | |
| Storage | 10 | |
| Troubleshooting | 30 | |
| Total | 100 | |

After scoring, classify every lost mark: concept gap, incorrect syntax, missing verification, time management, or an environment limitation. Reattempt the corresponding earlier lab without using its solution, then repeat the mock with different resource names and failure values.

Aim for at least 80 in practice and review incorrect tasks by domain. This is a training benchmark, not official passing threshold or guarantee.

## Cleanup
Uninstall mock-chart if installed; remove only mock namespace resources and dedicated cluster-scoped artifacts. Delete the custom instance first, then the CRD only if created for this mock. Remove mock-storage Pod/PVC/PV/class and dedicated marker/directory as described in Q13; remove precisely named training label if still present. Instructor confirms no other resource uses them. Delete cka-mock and cka-mock-client; verify nodes Ready. Do not delete Gateway API CRDs, metrics-server or shared controllers. Official CKA syllabus: https://github.com/cncf/curriculum ; https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/

