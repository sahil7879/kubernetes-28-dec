# Lab 27 — Kubernetes Troubleshooting

**Level:** Intermediate/advanced CKA  
**Environment:** kubeadm Kubernetes v1.35 (or the next minor if [Lab 26](Lab_26_Kubeadm_Cluster_Upgrade.md) completed), Ubuntu 24.04, Calico, containerd; one control plane and two small workers.
**Goal:** Diagnose and fix controlled incidents, distinguish scheduling, runtime, networking, storage, permissions and control-plane problems, and obtain evidence of recovery.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — Cluster architecture.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod lifecycle, logs and probes.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployment recovery.
- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Placement.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — ConfigMaps.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Services.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Storage.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — RBAC.

**Related topics / optional prerequisites:**

- [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md) — Metrics and resource issues.
- [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md) — Policy troubleshooting.
- [Lab 22 - Prometheus and Grafana](Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Monitoring evidence.
- [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md) — Maintenance.
- [Lab 24 - Advanced architecture and high availability](../01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) — HA concepts.
- [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md) — etcd recovery plan only.
- [Lab 26 - Kubeadm cluster upgrade](Lab_26_Kubeadm_Cluster_Upgrade.md) — Upgrade context only.
- [Lab 28 - CKA mock examination](../08-exam-practice/Lab_28_CKA_Mock_Examination.md) — Capstone.

[Back to the lab library](../README.md)

## 1. A systematic troubleshooting method

A real operations engineer first determines impact and recent changes instead of restarting every Pod. Start with what was expected, what is observed, which namespace/node/workload is affected and when it changed.

~~~text
User reports failure
    |
    +--> API reachable? -- no --> inspect local master kubelet/runtime/etcd
    |
    yes
    +--> Pod scheduled? -- no --> events, capacity, taints, affinity, PVC
    |
    yes
    +--> Container running? -- no --> image, config, mount, logs
    |
    yes
    +--> Pod Ready? -- no --> probe, app listener, dependencies
    |
    yes
    +--> Service endpoints? -- no --> selector/readiness
    |
    yes
    +--> DNS / network path? -- no --> resolver, ports, policy, CNI
    |
    v
Check application protocol/authentication and recent rollout
    |
    v
Apply smallest fix -> verify actual behavior -> record outcome
~~~

| Evidence | What it answers |
|---|---|
| get -o wide | Current state, worker location, Pod IP, readiness, restarts |
| describe | Conditions, spec, events and diagnostic reason |
| logs | Application stdout/stderr |
| logs --previous | Last terminated container instance, useful for crash loops |
| get -o yaml | Actual stored specification/configuration |
| rollout status/history | Deployment progress and revisions |
| EndpointSlices | Backends selected and their readiness |
| systemctl/journalctl/crictl | Local node services and runtime, even if API unavailable |

Events are transient and may be absent or aggregated; they are not a complete audit history. Read the relevant namespace and object. When the Pod has multiple containers select its exact container with -c. Do not expose logs, tokens or Secret data publicly.

### Preflight

~~~bash
mkdir -p ~/cka-labs/lab27
cd ~/cka-labs/lab27
kubectl config current-context
kubectl version
kubectl get nodes -o wide
kubectl get pods -n kube-system
~~~

The exercise uses only lab27 resources. Keep lightweight tests sequential and remove unused clients/apps. If earlier maintenance or upgrade is incomplete, stop before starting new incidents. Intentional failing commands are described; do not apply them to production. In a real exam read required context, names, namespaces and expected outcome first.

## 2. Pod status versus container reason

| Symptom / reason | Common interpretation |
|---|---|
| Pending + FailedScheduling | No feasible node or unresolved scheduling/storage |
| Pending + ContainerCreating | Assigned node preparing image, network or volume |
| ErrImagePull/ImagePullBackOff | image name/tag, auth or registry problem |
| CreateContainerConfigError | missing ConfigMap/Secret/key or incompatible startup config |
| Running + 0/1 Ready | process alive but readiness probe not passing |
| CrashLoopBackOff | failed container restarts with increasing backoff |
| OOMKilled | process killed for memory limit or memory pressure; inspect evidence |
| Completed | batch process exited successfully; may be expected |
| Error | process terminated unsuccessfully, inspect exit status |

STATUS in kubectl get pods is a human-readable reason; it is not always the Pod phase. A Running Pod may be unready. A restart count alone is not root cause. Use actual messages.

## Approach
CKA troubleshooting combines API, scheduler, runtime, network, storage and node diagnostics. Work in isolated namespaces, fix the cause (do not delete blindly), then verify. The exercises below create controlled failures without breaking shared cluster services. Use master kubectl, SSH to nodes for systemd/crictl only. No CPU stress or dangerous control-plane sabotage.

## Exercise 1 — Read the evidence

> **Related lab:** Review Pod events and image troubleshooting in [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) and Deployment rollback in [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md).
~~~bash
kubectl create ns lab27
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl get --raw='/readyz?verbose'
~~~
Events show scheduler/kubelet warnings, describe explains object conditions, logs show application output, --previous shows last crashed container. kubectl get ... -o yaml reveals actual spec.
~~~bash
kubectl create deploy image-bad -n lab27 --image=nginx:does-not-exist-cka
kubectl set resources deploy/image-bad -n lab27 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl get pods -n lab27
kubectl describe pod -n lab27 -l app=image-bad
kubectl set image deploy/image-bad nginx=nginx:stable-alpine -n lab27
kubectl rollout status deploy/image-bad -n lab27
~~~
Expected ImagePullBackOff/ErrImagePull then healthy. If container name differs, inspect deployment spec. Set small resources; delete before next exercise.
~~~bash
kubectl delete deploy image-bad -n lab27
~~~

## Exercise 2 — CrashLoopBackOff and logs
~~~bash
kubectl run crash -n lab27 --image=busybox:1.37 --command -- sh -c 'echo configuration-missing; exit 1'
kubectl get pod crash -n lab27
kubectl describe pod crash -n lab27
kubectl logs crash -n lab27
kubectl logs crash -n lab27 --previous
~~~
CrashLoopBackOff means repeated restarts with backoff, not image pull failure. Correct command (Pod spec mostly immutable):
~~~bash
kubectl delete pod crash -n lab27
kubectl run crash -n lab27 --image=busybox:1.37 --command -- sleep 600
kubectl get pod crash -n lab27
kubectl delete pod crash -n lab27
~~~

### Incident 2B - Missing configuration key

> **Related lab:** Review ConfigMap creation and missed keys in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md).

A common runtime problem occurs when the image is valid but a required configuration object or key is missing. Create config-error.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-error
  namespace: lab27
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "echo MODE=$MODE; sleep 600"]
      env:
        - name: MODE
          valueFrom:
            configMapKeyRef:
              name: incident-settings
              key: MODE
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          memory: 24Mi
~~~

~~~bash
kubectl apply -f config-error.yaml
kubectl get pod config-error -n lab27
kubectl describe pod config-error -n lab27
kubectl get configmaps -n lab27
~~~

Expected CreateContainerConfigError because the ConfigMap is absent. Logs may not exist because the container never started. Fix the missing resource rather than changing runtime settings:

~~~bash
kubectl create configmap incident-settings -n lab27 --from-literal=MODE=training
kubectl wait --for=condition=Ready pod/config-error -n lab27 --timeout=120s
kubectl logs config-error -n lab27
kubectl delete -f config-error.yaml
kubectl delete cm incident-settings -n lab27
~~~

Expected MODE=training. Required ConfigMap references are rechecked by kubelet; a separate Pod recreation is usually not necessary when a missing object becomes available. For environments with Secret references, inspect names and keys without printing values.

## Exercise 3 — Pending Pod / scheduling

> **Related lab:** Complete advanced scheduling in [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md); resource diagnosis is in [Lab 09 - Resource management and autoscaling](../02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md).
Create pending.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: pending
  namespace: lab27
spec:
  nodeSelector:
    lab27-impossible: "true"
  containers:
  - name: app
    image: busybox:1.37
    command: [sh, -c, "sleep 600"]
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
~~~
~~~bash
kubectl apply -f pending.yaml
kubectl describe pod pending -n lab27
kubectl get nodes --show-labels
~~~
Expected FailedScheduling; no labels match. Remove nodeSelector from local manifest; delete and re-create. Confirm Running; delete. Other causes: insufficient resources, affinity, taints, PVC binding. Never remove control-plane taint as default fix.

## Exercise 4 — Service selector mismatch and DNS

> **Related lab:** Review Service selectors, EndpointSlices and DNS in [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md); policy-specific faults are in [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md).
~~~bash
kubectl create deployment backend -n lab27 --image=nginx:stable-alpine
kubectl set resources deployment/backend -n lab27 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment backend --port=80 -n lab27
kubectl run client -n lab27 --image=busybox:1.37 --command -- sleep 600
kubectl rollout status deploy/backend -n lab27 --timeout=120s
kubectl wait --for=condition=Ready pod/client -n lab27 --timeout=120s
kubectl get svc,endpointslices -n lab27
kubectl exec -n lab27 client -- nslookup backend
kubectl exec -n lab27 client -- wget -q -T 3 -O - http://backend
kubectl patch svc backend -n lab27 --type=merge -p '{"spec":{"selector":{"app":"wrong"}}}'
kubectl get endpointslices -n lab27
kubectl exec -n lab27 client -- nslookup backend
kubectl exec -n lab27 client -- wget -q -T 3 -O - http://backend
~~~
DNS may still resolve ClusterIP, yet HTTP fails because no matching endpoints. Fix:
~~~bash
kubectl get pods -n lab27 --show-labels
kubectl patch svc backend -n lab27 --type=merge -p '{"spec":{"selector":{"app":"backend"}}}'
kubectl exec -n lab27 client -- wget -q -T 3 -O - http://backend
~~~
Check targetPort, readiness and actual listen port if endpoints present. To investigate DNS, check /etc/resolv.conf, use full service.namespace.svc.cluster.local, inspect kube-dns Service/EndpointSlices, CoreDNS logs, network policy. Do not alter CoreDNS manifest on shared cluster.

### Incident 4B - Incorrect Service target port

After restoring the selector and before readiness exercise, deliberately make the Service forward to port 81 instead of 80.

~~~bash
kubectl patch svc backend -n lab27 --type=merge -p '{"spec":{"ports":[{"port":80,"targetPort":81}]}}'
kubectl get svc backend -n lab27 -o yaml
kubectl get endpointslice -n lab27 -l kubernetes.io/service-name=backend -o yaml
kubectl exec -n lab27 client -- timeout 12 nslookup backend
kubectl exec -n lab27 client -- wget -q -T 3 -O - http://backend
~~~

DNS and endpoint selection may still work, but backend listener is on port 80. Compare direct Pod IP with the Service path.

~~~bash
BACKEND_IP=$(kubectl get pod -n lab27 -l app=backend -o jsonpath='{.items[0].status.podIP}')
kubectl exec -n lab27 client -- wget -q -T 3 -O - "http://$BACKEND_IP"
kubectl patch svc backend -n lab27 --type=merge -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'
kubectl exec -n lab27 client -- wget -q -T 5 -O - http://backend
~~~

The original Service has exactly one HTTP port; this merge patch replaces its ports list. Never use these commands on an unrelated multi-port Service. The recovery confirms the selector was not the problem in this case.

## Exercise 5 — Readiness failure
~~~bash
kubectl patch deployment backend -n lab27 --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/not-found","port":80},"periodSeconds":5}}]}}}}'
kubectl get pods -n lab27
kubectl describe deploy backend -n lab27
kubectl get events -n lab27 --sort-by=.lastTimestamp
~~~
New Pod Running but not Ready (HTTP 404). Older replica may remain Ready due rolling strategy. Fix:
~~~bash
kubectl patch deployment backend -n lab27 --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/","port":80}}}]}}}}'
kubectl rollout status deploy/backend -n lab27 --timeout=120s
~~~
If deployment's actual container name is not nginx, get it from spec first. Liveness restarts; readiness controls traffic, startup protects slow startup. Rollout undo is alternative when bad configuration was introduced by prior revision.

## Exercise 6 — PVC not binding

> **Related lab:** Complete local storage and binding in [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) before fixing failed claims.
Create missing.yaml:
~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: missing
  namespace: lab27
spec:
  storageClassName: lab27-nonexistent
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
~~~
~~~bash
kubectl apply -f missing.yaml
kubectl describe pvc missing -n lab27
kubectl get pv,sc
kubectl delete pvc missing -n lab27
~~~
Expected Pending due missing storage class / no matching PV. Fix by selecting appropriate available StorageClass or static PV per [Lab 17](../04-storage/Lab_17_StorageClass_PV_and_PVC.md); don't force bind unrelated storage. Check capacity, access modes, class and topology. WaitForFirstConsumer may be normal before scheduling.

## Exercise 7 — RBAC denied

> **Related lab:** Review ServiceAccount and authorization checks in [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md).
~~~bash
kubectl create sa viewer -n lab27
kubectl auth can-i get pods --as=system:serviceaccount:lab27:viewer -n lab27
kubectl create role pod-reader --verb=get,list --resource=pods -n lab27
kubectl create rolebinding view-pods --role=pod-reader --serviceaccount=lab27:viewer -n lab27
kubectl auth can-i list pods --as=system:serviceaccount:lab27:viewer -n lab27
kubectl auth can-i delete pods --as=system:serviceaccount:lab27:viewer -n lab27
~~~
Expected no, yes, no in standard cluster. Use least privilege. For Forbidden user requests distinguish authentication (identity) and authorization. Don't grant cluster-admin to solve routine errors.

## Exercise 8 — Node and control plane failures (read-only)

> **Related lab:** Review architecture [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md), maintenance [Lab 23 - Cluster maintenance](Lab_23_Cluster_Maintenance.md) and backup concepts [Lab 25 - etcd backup and restoration](Lab_25_etcd_Backup_and_Restoration.md). Do not perform recovery or upgrade during this troubleshooting exercise.
On each node if symptoms occur:
~~~bash
sudo systemctl status kubelet --no-pager
sudo journalctl -u kubelet -n 100 --no-pager
sudo systemctl status containerd --no-pager
sudo crictl ps -a
sudo crictl images
free -h
df -h /
~~~
On master:
~~~bash
sudo ls /etc/kubernetes/manifests
sudo crictl ps -a --name kube-apiserver
kubectl describe nodes
kubectl get --raw='/readyz?verbose'
~~~
If API unavailable, kubectl itself may fail; inspect static Pod manifests and runtime logs using sudo crictl logs CONTAINER_ID (use actual ID). Kubelet restarts static Pods; don't manually edit shared manifests for practice. NotReady: inspect kubelet, runtime, CNI, disk pressure, certificates and network. If given approved isolated VM, instructor may stop then restart kubelet on one worker, verify status/Ready; avoid this on classroom shared cluster because workloads can be affected. 
If metrics-server available, kubectl top nodes/pods; otherwise use Prometheus if installed, or inspect host stats; metrics absence is not workload failure.

### Read-only diagnostics of container termination and node health

If a previous incident experienced OOMKilled, inspect actual reason and resource settings; do not deliberately exceed limits or stress small nodes.

~~~bash
kubectl get pod -n lab27 -o wide
kubectl get pods -n lab27 -l app=backend -o yaml
kubectl get events -n lab27 --sort-by=.metadata.creationTimestamp
kubectl get nodes
kubectl describe nodes
~~~

The Pod name is generated by the Deployment; the label selects its actual Pods. Inspect status.containerStatuses[*].lastState, restartCount and resource requests/limits in YAML. Distinguish container OOM from node MemoryPressure or eviction. Use kubectl top only when the resource metrics API exists; otherwise use host free/df and describe. If disk pressure, identify disk usage on the affected node; never delete containerd data or static manifests indiscriminately.

## 3. Incident worksheet and verification

For every scenario record:

| Field | Example |
|---|---|
| User symptom | HTTP timeout from client |
| Scope | lab27 backend Service only |
| Evidence | DNS returns ClusterIP; EndpointSlice empty |
| Root cause | Selector app=wrong |
| Smallest fix | Restore app=backend |
| Verification | EndpointSlice ready and HTTP returns nginx HTML |
| Prevention | Review selectors and deployment labels; preflight smoke test |

**Independent assessment (40 marks):** image pull diagnosis and fix (6), crash and logs/previous (6), scheduling impossible node selector (6), Service selector/targetPort (8), readiness probe or missing config key (6), storage/RBAC evidence and safe repair plan (8). Work without guide initially; use the relevant earlier exercise to check answers. A fully correct fix includes actual verification; incorrect risky global changes do not earn marks.

### Knowledge check

1. What should you examine first for Pending Pods? Scheduling events and conditions.
2. Why can logs be absent? Container never started.
3. What does --previous show? Previous terminated container instance.
4. Why does DNS resolution not guarantee HTTP? Service endpoint/listener may fail.
5. What is difference between readiness and liveness? Traffic eligibility versus restart.
6. Why check PVC status and scheduling together? Delayed binding and topology.
7. Does RBAC can-i yes guarantee write succeeds? Admission can still reject.
8. Why use local crictl and journalctl if API unavailable? API-based tools cannot reach it.
9. Why not restart all nodes or delete all Pods? Scope and evidence first; unnecessary downtime/data loss.
10. What verifies recovery? Intended workload state plus actual end-to-end behavior.

## Independent incident scenarios
Diagnose (without answers first): wrong image, incorrect readiness path, label mismatch, nonexistent class, unauthorized SA, unschedulable label. For each report symptom, commands/evidence, root cause, fix and verification.
~~~bash
kubectl delete ns lab27
~~~
References: https://v1-35.docs.kubernetes.io/docs/tasks/debug/ ; https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/

