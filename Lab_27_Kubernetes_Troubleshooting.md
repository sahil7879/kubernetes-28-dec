# Lab 27 — Kubernetes Troubleshooting

## Approach
CKA troubleshooting combines API, scheduler, runtime, network, storage and node diagnostics. Work in isolated namespaces, fix the cause (do not delete blindly), then verify. The exercises below create controlled failures without breaking shared cluster services. Use master kubectl, SSH to nodes for systemd/crictl only. No CPU stress or dangerous control-plane sabotage.

## Exercise 1 — Read the evidence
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

## Exercise 3 — Pending Pod / scheduling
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
~~~bash
kubectl create deployment backend -n lab27 --image=nginx:stable-alpine
kubectl set resources deployment/backend -n lab27 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment backend --port=80 -n lab27
kubectl run client -n lab27 --image=busybox:1.37 --command -- sleep 600
kubectl rollout status deploy/backend -n lab27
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
Expected Pending due missing storage class / no matching PV. Fix by selecting appropriate available StorageClass or static PV per Lab 17; don't force bind unrelated storage. Check capacity, access modes, class and topology. WaitForFirstConsumer may be normal before scheduling.

## Exercise 7 — RBAC denied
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

## Independent incident scenarios
Diagnose (without answers first): wrong image, incorrect readiness path, label mismatch, nonexistent class, unauthorized SA, unschedulable label. For each report symptom, commands/evidence, root cause, fix and verification.
~~~bash
kubectl delete ns lab27
~~~
References: https://kubernetes.io/docs/tasks/debug/ ; https://kubernetes.io/docs/tasks/debug/debug-cluster/

