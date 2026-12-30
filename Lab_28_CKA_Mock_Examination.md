# Lab 28 — CKA Mock Examination (Original Practice)

## Instructions
Original exam-style tasks, not official exam questions or leaked material. Use the existing kubeadm cluster. Suggested timed practice: 120 minutes, 100 marks, independently. No internet solution searches except approved Kubernetes documentation. All objects in mock namespaces except explicitly named cluster-scoped resources. The official CKA domain weights are reflected below (25 architecture / 15 workloads / 20 networking / 10 storage / 30 troubleshooting). Some architecture recovery tasks are simulated/read-only because actual shared cluster downtime is unsafe. Do not operate on other participants' workloads.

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
Check cluster Ready. Instructor provides actual worker names and protected snapshot destination. No external cloud resources. Keep no more than a few replicas active at once.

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
10. (5) Create NetworkPolicy restricting web ingress to Pods in cka-mock-client namespace and TCP 80. Verify accepted client and explain denied clients.
11. (5) Write and validate Ingress routing exam.training.example to web. Use existing class if installed. If none, generate manifest with placeholder class and validate using dry run; do not install new controller.
12. (5) Write Gateway API HTTPRoute routing exam.training.example to web with parentRef to an existing Gateway (or prepare YAML only if Gateway CRDs absent). Identify GatewayClass, listener, HTTPRoute and ReferenceGrant purpose.

### D — Storage (10)
13. (10) Create isolated local storage exercise: on chosen worker, create /mnt/cka-mock-data, prepare ownership for nginx root context, create PV 1Gi, ReadWriteOnce, Retain, local path and mandatory node affinity; StorageClass no-provisioner, WaitForFirstConsumer; PVC 512Mi and consumer BusyBox Pod mounting /data. Write a marker, delete/recreate consumer and demonstrate persistence. If instructor prohibits SSH/disk changes, render manifest and explain verification. Remove consumer/PVC/PV/class and only the dedicated directory at end; retain other data.

### E — Troubleshooting (30)
14. (6) Repair broken Deployment; collect event evidence and make Ready.
15. (6) Repair service-demo so EndpointSlice contains correct backend; verify HTTP.
16. (6) Create a Pod crash-demo running exit 1. Diagnose with logs/previous/describe, fix using sleep 600 and verify Running.
17. (6) Create a Pending Pod with impossible nodeSelector. Diagnose FailedScheduling and correct it.
18. (6) Create a PVC with nonexistent class; explain Pending; identify valid storage options. Inspect node condition and runtime with kubectl describe and journalctl/crictl (read-only). Delete failed PVC.

## Verification / instructor answer guide
Award full marks when resource state and behavior match; partial for correct diagnosis or valid manifest even if optional addon absent. 
~~~bash
kubectl auth can-i list pods --as=system:serviceaccount:cka-mock:auditor -n cka-mock
kubectl auth can-i delete pods --as=system:serviceaccount:cka-mock:auditor -n cka-mock
kubectl get deploy,pod,svc,netpol,hpa,pvc -n cka-mock
kubectl get endpointslices -n cka-mock
kubectl get crd examresources.exam.training.example
kubectl exec -n cka-mock-client test-client -- wget -q -T 5 -O - http://web.cka-mock
~~~
Sample commands for Q1:
~~~bash
kubectl create sa auditor -n cka-mock
kubectl create role auditor --verb=get,list --resource=pods -n cka-mock
kubectl create rolebinding auditor --role=auditor --serviceaccount=cka-mock:auditor -n cka-mock
~~~
Q6 use kubectl create deployment and kubectl set resources/image, rollout history/undo. Q8 use kubectl autoscale deployment web --cpu-percent=50 --min=1 --max=2 -n cka-mock. Q10 use podSelector app=web, policyTypes Ingress, namespaceSelector kubernetes.io/metadata.name=cka-mock-client and ports TCP/80. Q13 node affinity in PV required local volume, storageClass name matches PVC, reclaim Retain; no dynamic cloud storage. Q14 inspect actual container name and kubectl set image deploy/broken nginx=nginx:stable-alpine -n cka-mock. Q15 kubectl patch svc service-demo -n cka-mock --type=merge -p '{"spec":{"selector":{"app":"service-demo"}}}'. Q16 and Q17 delete/recreate immutable Pod spec with corrected command/selector. Q18 class absent -> no dynamic provisioning; distinguish WaitForFirstConsumer behavior.

## Score sheet
| Domain | Points | Score |
|---|---:|---:|
| Architecture | 25 | |
| Workloads | 15 | |
| Networking | 20 | |
| Storage | 10 | |
| Troubleshooting | 30 | |
| Total | 100 | |

Aim for at least 80 in practice and review incorrect tasks by domain. This is a training benchmark, not official passing threshold or guarantee.

## Cleanup
Uninstall mock-chart if installed; remove only mock namespace resources and dedicated cluster-scoped artifacts. Delete any created CRD (all custom instances first), mock PV/class and precisely named training label. Instructor confirms no other resource uses them. Delete cka-mock and cka-mock-client; verify nodes Ready. Do not delete Gateway API CRDs, metrics-server or shared controllers. Official CKA syllabus: https://github.com/cncf/curriculum ; https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/

