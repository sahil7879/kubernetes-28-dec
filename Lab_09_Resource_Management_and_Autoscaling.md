# Lab 09 — Resource Management, Metrics Server and Autoscaling

## Overview
Follows scheduling and Deployments. On our kubeadm v1.35 cluster, use one small workload and do not stress the t3.micro workers. Metrics Server serves short-term CPU/memory measurements through the resource metrics API. Prometheus provides richer historical monitoring, but does not automatically serve metrics.k8s.io. HPA adjusts replicas based on metrics; VPA adjusts resource requests and Cluster Autoscaler changes node capacity (separate installations, not required here).

## Exercise 1 — Namespace quota and default limits
~~~bash
kubectl create ns lab09
~~~

Create quota.yaml:

~~~yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: training-quota
  namespace: lab09
spec:
  hard:
    pods: "6"
    requests.cpu: "400m"
    requests.memory: "256Mi"
    limits.cpu: "800m"
    limits.memory: "384Mi"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: lab09
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 50m
      memory: 32Mi
    default:
      cpu: 100m
      memory: 64Mi
~~~

~~~bash
kubectl apply -f quota.yaml
kubectl run sample --image=nginx:stable-alpine -n lab09
kubectl get pod sample -n lab09 -o yaml
kubectl describe quota training-quota -n lab09
kubectl describe limitrange defaults -n lab09
~~~

LimitRange injects defaults during admission; quota limits aggregate namespace allocations. Inspect resources in Pod YAML. Try creating a Pod that exceeds the quota:

~~~bash
kubectl run too-large -n lab09 --image=nginx:stable-alpine --overrides='{"spec":{"containers":[{"name":"too-large","image":"nginx:stable-alpine","resources":{"requests":{"cpu":"500m","memory":"32Mi"},"limits":{"cpu":"500m","memory":"64Mi"}}}]}}'
~~~

Expected: admission rejects it (Forbidden / exceeded quota). No actual resource load is generated. Compare a quota rejection, which prevents Pod creation, with an impossible scheduling request, which creates a Pending Pod. Delete the sample.

~~~bash
kubectl delete pod sample -n lab09
~~~

## Exercise 2 — Install Metrics Server
Check first; if installed, use it and do not create a second APIService.

~~~bash
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
~~~

Select a stable compatible Metrics Server release from https://github.com/kubernetes-sigs/metrics-server/releases. The official compatibility matrix lists 0.8.x for Kubernetes 1.31+ and 0.9.x for 1.34+. Record the exact version from the releases page, including the v prefix. We use the official manifest here because Helm is taught later in Lab 14.

~~~bash
MS_VERSION=vREPLACE_WITH_RELEASE
curl -fL "https://github.com/kubernetes-sigs/metrics-server/releases/download/$MS_VERSION/components.yaml" -o metrics-components.yaml
kubectl apply -f metrics-components.yaml
kubectl get deployment metrics-server -n kube-system
~~~

A Service, Deployment, RBAC and aggregated APIService are installed. Pin only this component to the larger control plane:

~~~bash
kubectl patch deployment metrics-server -n kube-system --type=strategic -p '{"spec":{"template":{"spec":{"nodeSelector":{"node-role.kubernetes.io/control-plane":""},"tolerations":[{"key":"node-role.kubernetes.io/control-plane","operator":"Exists","effect":"NoSchedule"}]}}}}'
kubectl set resources deployment metrics-server -n kube-system --requests=cpu=50m,memory=100Mi --limits=memory=256Mi
kubectl rollout status deployment metrics-server -n kube-system --timeout=180s
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
kubectl top pods -A
~~~

Allow collection time. If kubeadm kubelet serving certificates are self-signed, logs may report x509 errors. Prefer trusted serving certificates. For a disposable PRIVATE training cluster only, instructor may temporarily edit kubectl edit deployment metrics-server -n kube-system and append --kubelet-insecure-tls to its existing args (do not remove arguments). This skips kubelet certificate verification and is not suitable for production. Do not disable authentication or expose port 10250 publicly. Wait for rollout and inspect logs.

~~~bash
kubectl logs -n kube-system deployment/metrics-server --tail=30
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes
~~~

CPU shows millicores and memory typically MiB. Metrics Server is not a persistent database.

## Exercise 3 — HPA on a small HTTP workload
Create hpa-demo.yaml:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
  namespace: lab09
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hpa-demo
  template:
    metadata:
      labels:
        app: hpa-demo
    spec:
      containers:
      - name: web
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 50m
            memory: 32Mi
          limits:
            cpu: 100m
            memory: 96Mi
---
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo
  namespace: lab09
spec:
  selector:
    app: hpa-demo
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
  namespace: lab09
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo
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

~~~bash
kubectl apply -f hpa-demo.yaml
kubectl rollout status deploy/hpa-demo -n lab09
kubectl get hpa -n lab09
kubectl top pod -n lab09
~~~

CPU utilization is usage divided by CPU request, not CPU limit. HPA cannot calculate this target for Pods missing CPU requests. Max 2 deliberately avoids exhausting worker capacity. Check free resources before proceeding. If hpa-example image is unavailable or the PHP container exceeds memory, stop, investigate and use a supported small HTTP workload with CPU-generating requests.

In a second terminal, start a bounded generator. It loops for at most 90 iterations, with a one-second pause and a two-second request timeout.

~~~bash
kubectl run load -n lab09 --image=busybox:1.37 --restart=Never --command -- sh -c 'i=0; while [ "$i" -lt 90 ]; do wget -q -T 2 -O /dev/null http://hpa-demo; i=$((i+1)); sleep 1; done'
kubectl get hpa -n lab09 -w
~~~

Expected: CPU changes and possibly scales to 2; scaling is not guaranteed at this intentionally modest rate. If target remains low, use a lower HPA target (e.g. 20%) with kubectl edit hpa; do not increase load without instructor approval. If capacity is insufficient, skip load and observe HPA status only. Stop with Ctrl+C (watch only) and delete load Pod.

~~~bash
kubectl delete pod load -n lab09 --ignore-not-found
kubectl get hpa,deploy,pods -n lab09
kubectl describe hpa hpa-demo -n lab09
~~~

After load disappears, the default downscale stabilization window can retain replicas for around five minutes. No need to force scale manually while HPA is managing replicas. View live CPU with kubectl top.

## Exercise 4 — Interpret autoscaling behavior
- If TARGETS shows unknown, inspect Metrics Server logs, CPU requests and APIService status.
- If HPA wants more replicas but Pods Pending, check scheduling and quota.
- HPA maxReplicas is not infrastructure capacity. Cluster Autoscaler requires a supported cloud node-group integration; our individually created EC2 VMs do not provide this.
- VPA is not built-in and may recreate Pods when assigning requests depending on mode. Do not install it here.
- Practice: create a 1–2 replica HPA for another demo, inspect its conditions; explain CPU request vs utilization.

## Cleanup
~~~bash
kubectl delete ns lab09
kubectl delete -f metrics-components.yaml
~~~

Only delete if this lab installed Metrics Server; keep a pre-existing installation. You may retain this component for later exam practice if capacity allows.

References: https://github.com/kubernetes-sigs/metrics-server ; https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/ ; https://kubernetes.io/docs/concepts/policy/resource-quotas/




