# Lab 08 — Advanced Pod Scheduling and DaemonSets

## Objectives and environment
Use the existing Kubernetes v1.35 kubeadm cluster (one t3.medium control plane and two t3.micro workers). This lab logically follows Lab 7. We will control where workloads run without changing the master taint. Keep all examples small. Run kubectl on master.

## Exercise 1 — Understand the scheduling decision

~~~bash
kubectl get nodes -o wide
kubectl describe nodes
kubectl get pods -A -o wide
kubectl create ns lab08
~~~

The scheduler filters eligible nodes (resources, taints, selectors) then scores them; kubelet starts containers after binding. Allocatable and Allocated resources in describe show capacity and requested resources. A Pod with no eligible node remains Pending. Set actual Kubernetes node names, not EC2 names:

~~~bash
W1=REPLACE_WITH_WORKER1_NODE_NAME
W2=REPLACE_WITH_WORKER2_NODE_NAME
kubectl label node "$W1" training-pool=fast
kubectl label node "$W2" training-pool=general
kubectl get nodes -L training-pool
~~~

These are temporary custom labels. Ensure neither key already exists before assigning it. Do not use --overwrite on pre-existing labels.

## Exercise 2 — Node selector and manual scheduling

Create selector.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: select-worker
  namespace: lab08
spec:
  nodeSelector:
    training-pool: fast
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f selector.yaml
kubectl get pod -n lab08 -o wide
~~~

Expected: the Pod runs on W1. Change its name to manual-worker, remove nodeSelector and insert nodeName: followed by W2's actual name under spec. Save as manual.yaml, apply and inspect. nodeName bypasses normal scheduler filtering and is not recommended for ordinary production placement. Delete both Pods before continuing.

~~~bash
kubectl delete pod select-worker manual-worker -n lab08
~~~

## Exercise 3 — Taints and tolerations

Check W1 is free of other classes' workloads; adding NoSchedule does not evict existing Pods. Temporarily reserve it:

~~~bash
kubectl taint node "$W1" training=reserved:NoSchedule
kubectl apply -f selector.yaml
kubectl describe pod select-worker -n lab08
~~~

Expected: Pending; node selector requires W1, but W1 is tainted. Delete the Pending Pod, add the following under spec of selector.yaml (same indentation as nodeSelector), and reapply.

~~~yaml
  tolerations:
  - key: training
    operator: Equal
    value: reserved
    effect: NoSchedule
~~~

Expected: Running. A toleration allows placement but does not require it; the selector requires W1. NoExecute can evict non-tolerating Pods; PreferNoSchedule is a soft preference. Do not apply NoExecute to these shared nodes.

~~~bash
kubectl delete pod select-worker -n lab08
kubectl taint node "$W1" training=reserved:NoSchedule-
~~~

## Exercise 4 — Required and preferred node affinity

Create affinity.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-demo
  namespace: lab08
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: training-pool
            operator: In
            values: [fast, general]
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: training-pool
            operator: In
            values: [fast]
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.10.1
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
~~~

~~~bash
kubectl apply -f affinity.yaml
kubectl get pod -n lab08 -o wide
kubectl delete -f affinity.yaml
~~~

Required filters nodes; preferred scores them, so W1 is preferred but not guaranteed. IgnoredDuringExecution means changes to labels do not automatically evict existing Pods. Replace the image tag if the selected pause image is unavailable; this lab Pod is not the runtime sandbox.

## Exercise 5 — Pod affinity, anti-affinity and topology spread

Create spread.yaml:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread
  namespace: lab08
spec:
  replicas: 2
  selector:
    matchLabels:
      app: spread
  template:
    metadata:
      labels:
        app: spread
    spec:
      nodeSelector:
        training-pool: general
      containers:
      - name: web
        image: nginx:stable-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
~~~

First apply and observe both replicas on W2. Then replace nodeSelector with nodeAffinity required expression from Exercise 4 (without preferred). Also add the following under affinity, alongside nodeAffinity:

~~~yaml
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: spread
          topologyKey: kubernetes.io/hostname
~~~

Delete and recreate the Deployment to avoid rolling-update deadlock caused by required anti-affinity on two workers. Verify one replica per worker. If either node cannot host one Pod, the second remains Pending. For pod affinity, replace podAntiAffinity with podAffinity and match a separate existing Pod's label (e.g. a small Pod named cache labeled app=cache). The matching topology is then required. Delete the old Deployment first.

Alternative: remove podAntiAffinity and add this under spec.template.spec, keeping the nodeAffinity:

~~~yaml
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: spread
~~~

Apply the revised Deployment and inspect placement. maxSkew caps the permitted count imbalance across eligible topology domains. ScheduleAnyway is a preference. Real scenario: spread replicas across machines or availability zones to reduce correlated failures.

~~~bash
kubectl delete deployment spread -n lab08
~~~

## Exercise 6 — Priority and preemption

Create priority.yaml:

~~~yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab08-important
value: 1000
globalDefault: false
preemptionPolicy: Never
description: "Classroom demo, no preemption"
---
apiVersion: v1
kind: Pod
metadata:
  name: important
  namespace: lab08
spec:
  priorityClassName: lab08-important
  containers:
  - name: web
    image: nginx:stable-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        memory: 64Mi
~~~

~~~bash
kubectl apply -f priority.yaml
kubectl get pod important -n lab08 -o yaml
kubectl delete -f priority.yaml
~~~

Priority influences queue order; PreemptLowerPriority can evict lower-priority workloads to fit a higher-priority Pod. We deliberately use Never rather than force eviction on 1 GiB workers. Preemption does not override every constraint.

## Exercise 7 — DaemonSets

Create agent.yaml:

~~~yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
  namespace: lab08
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
      - name: agent
        image: busybox:1.37
        command: [sh, -c, "echo node-agent-started; sleep 3600"]
        resources:
          requests:
            cpu: 5m
            memory: 8Mi
          limits:
            memory: 32Mi
~~~

~~~bash
kubectl apply -f agent.yaml
kubectl get ds,pods -n lab08 -o wide
kubectl describe ds node-agent -n lab08
kubectl delete pod -n lab08 -l app=node-agent
kubectl get pods -n lab08 -o wide
~~~

Expected: one Pod per eligible worker, recreated after deletion. The control plane has a NoSchedule taint. DaemonSets are suitable for log agents, CNI and Node Exporter; Deployments instead maintain a replica count.

## Practice and cleanup
1. Schedule a Pod on worker2 using node affinity.
2. Distinguish a taint from a selector. Why can a toleration still leave a Pod Pending?
3. Spread two replicas over separate workers and verify node names.
4. Compare DaemonSet desired count with nodes available.
If Pending, inspect events and resources; do not remove system taints.

~~~bash
kubectl delete ns lab08
kubectl delete priorityclass lab08-important --ignore-not-found
kubectl taint node "$W1" training=reserved:NoSchedule-
kubectl label node "$W1" training-pool-
kubectl label node "$W2" training-pool-
kubectl get nodes
~~~

The taint removal may report not found if already removed; only remove the lab's label/taint. References: https://kubernetes.io/docs/concepts/scheduling-eviction/ and https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/



