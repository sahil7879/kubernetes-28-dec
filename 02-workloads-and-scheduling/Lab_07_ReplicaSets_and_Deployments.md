# Lab 07 — ReplicaSets, Deployments and Release Strategies

**Level:** Beginner to intermediate (CKA)  
**Environment:** Existing Kubernetes v1.35 kubeadm cluster, Ubuntu 24.04, master + two workers, containerd and Calico  
**Objective:** Understand automated Pod replication, scaling, deployment lifecycle, rollout, rollback and different application release strategies.

This lab builds only on existing Pod concepts: labels, selectors, commands, environment variables, readiness probes, Pod inspection, and the basic ClusterIP Service and DNS access demonstrated in [Lab 05](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md). We reuse that simple internal Service only to observe application availability and version switching. Dedicated Service/networking topics and other Kubernetes resources are deferred.

Run all kubectl commands on master as the normal configured user. Use the dedicated namespace deployments-lab and a new folder. Do not modify kube-system or other lab resources. Complete and clean up each demonstration before starting the next to conserve EC2 worker resources.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — Basic controller and Service example.
- [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md) — Pod YAML, labels, selectors and probes.

**Related topics / optional prerequisites:**

- [Lab 08 - Advanced scheduling and DaemonSets](Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Placement of replicas.
- [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md) — HPA and requests.
- [Lab 10 - ConfigMaps and Secrets](Lab_10_ConfigMaps_and_Secrets.md) — Deployment configuration.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Full Service lifecycle.
- [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md) — Weighted HTTPRoute alternative to selector-based canary.
- [Lab 18 - StatefulSets, Jobs and CronJobs](Lab_18_StatefulSets_Jobs_and_CronJobs.md) — Other workload controllers.

[Back to the lab library](../README.md)

## 1. Why do we need ReplicaSets and Deployments?

In [Lab 06](Lab_06_Working_with_Kubernetes_Pods.md), we created bare Pods. If we delete a bare Pod, it does not automatically return. A failed container may restart according to restartPolicy, but that is not the same as replacing a deleted Pod.

```text
Bare Pod:        delete Pod --> Gone

ReplicaSet:      desired replicas = 3
                         |
                         v
                   Pod A  Pod B  Pod C
                            |
                         deletion
                            |
                       replacement Pod D

Deployment:      manages ReplicaSets and rollout of Pod templates
```

| Resource | Responsibility |
|---|---|
| Pod | Runs one or more containers together. |
| ReplicaSet | Maintains a specified number of matching Pods. |
| Deployment | Manages ReplicaSets and controls application rollout/revision history. |
| ReplicationController | Older replication resource; ReplicaSet/Deployment are generally preferred. |

A Deployment normally creates its own ReplicaSets. We create a stand-alone ReplicaSet first for learning; do not manually scale/edit a Deployment-owned ReplicaSet to manage a production Deployment.

## 2. Prepare environment

```bash
kubectl get nodes
kubectl get pods -n kube-system
kubectl create namespace deployments-lab
mkdir -p ~/cka-lab07
cd ~/cka-lab07
```

Confirm nodes Ready and core system Pods healthy. The namespace isolates our namespaced test resources. If shared, use an instructor-assigned unique namespace and replace it in all examples.

## 3. Lab A — Create and inspect a ReplicaSet

Create rs.yaml using nano:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: rs-demo
  namespace: deployments-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: rs-demo
  template:
    metadata:
      labels:
        app: rs-demo
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          env:
            - name: APP_VERSION
              value: "v1"
```

| Field | Explanation |
|---|---|
| apiVersion: apps/v1 | API group and version for ReplicaSets and Deployments. |
| kind: ReplicaSet | Resource kind. |
| replicas: 2 | Desired number of Pods. |
| selector.matchLabels | Determines which Pods the controller can manage. |
| template.metadata.labels | Labels placed on each generated Pod; must match selector. |
| template.spec | Pod specification, similar to [Lab 06](Lab_06_Working_with_Kubernetes_Pods.md). |

The selector must match the Pod template labels. Do not intentionally overlap selectors of unrelated controllers.

```bash
kubectl apply -f rs.yaml
kubectl get replicasets -n deployments-lab
kubectl get rs -n deployments-lab
kubectl get pods -n deployments-lab -o wide
kubectl describe rs rs-demo -n deployments-lab
```

rs is shorthand for replicasets. Typical columns:

- DESIRED: replicas requested.
- CURRENT: actual replicas reported by controller.
- READY: Pods with Ready condition true.

Wait for the two Pods:

```bash
kubectl wait --for=condition=Ready pod -l app=rs-demo -n deployments-lab --timeout=180s
```

Check that two Pods exist and are ready. They may be on the same worker; the ReplicaSet does not guarantee spreading across workers.

### See ownership

Copy a generated Pod name from get pods. Substitute the actual name for POD_NAME:

```bash
kubectl describe pod POD_NAME -n deployments-lab
```

Look for Controlled By: ReplicaSet/rs-demo. The Pod has an owner reference. This relationship enables controller reconciliation and garbage collection.

## 4. Lab B — Self-healing and scaling a ReplicaSet

In terminal 1:

```bash
kubectl get pods -n deployments-lab -w
```

In terminal 2, delete ONE rs-demo Pod (replace POD_NAME):

```bash
kubectl delete pod POD_NAME -n deployments-lab
```

Observe: one Pod terminates and the ReplicaSet creates a replacement with a different generated name. Press Ctrl+C to stop watching.

```bash
kubectl get rs -n deployments-lab
kubectl get pods -n deployments-lab -o wide
kubectl scale rs rs-demo --replicas=3 -n deployments-lab
kubectl get rs -n deployments-lab
kubectl get pods -n deployments-lab
```

The scale command modifies spec.replicas. The controller reconciles to three Pods. Scale down:

```bash
kubectl scale rs rs-demo --replicas=1 -n deployments-lab
kubectl get rs -n deployments-lab
kubectl get pods -n deployments-lab
```

The ReplicaSet removes excess Pods. Do not assume it always deletes the newest or oldest Pod.

### Why a ReplicaSet alone is not enough for app updates

Scale back to two and wait until both are Ready:

```bash
kubectl scale rs rs-demo --replicas=2 -n deployments-lab
kubectl wait --for=condition=Ready pod -l app=rs-demo -n deployments-lab --timeout=180s
```

Edit rs.yaml and change APP_VERSION from v1 to v2 (replicas remains 2), then apply:

```bash
nano rs.yaml
kubectl apply -f rs.yaml
kubectl get pods -n deployments-lab
```

Select an existing rs-demo Pod and inspect:

```bash
kubectl exec -n deployments-lab POD_NAME -- printenv APP_VERSION
```

Expected: v1. Updating the ReplicaSet template does NOT automatically perform a controlled rollout of existing Pods. Delete one of the two Pods; wait for a replacement, then check APP_VERSION in the newly created Pod. It should print v2, while the surviving old Pod can still print v1.

This inconsistent state demonstrates why a Deployment is preferable for application updates.

Clean up the stand-alone ReplicaSet:

```bash
kubectl delete -f rs.yaml
kubectl get rs,pods -n deployments-lab
```

Normal cascading deletion removes the ReplicaSet's dependent Pods. Deletion can take a short time.

## 5. Lab C — Work with Deployments imperatively

```bash
kubectl create deployment basic-web --image=nginx:alpine --replicas=2 -n deployments-lab
kubectl rollout status deployment/basic-web -n deployments-lab --timeout=180s
kubectl get deployments -n deployments-lab
kubectl get deploy,rs,pods -n deployments-lab -o wide
kubectl describe deployment basic-web -n deployments-lab
```

Deployment columns:

| Column | Meaning |
|---|---|
| READY | Ready replicas / desired replicas. |
| UP-TO-DATE | Replicas whose template matches the desired current template. |
| AVAILABLE | Replicas considered available (including minReadySeconds if configured). |

A Deployment creates a ReplicaSet named basic-web-<hash>; that ReplicaSet creates Pods named basic-web-<hash>-<suffix>. kubectl get deploy,rs,pods lists the chain.

```text
Deployment basic-web
        |
  ReplicaSet basic-web-<hash>
        |
   two matching Pods
```

Inspect the generated ReplicaSet and one Pod using describe. The ReplicaSet is controlled by the Deployment; the Pod by the ReplicaSet.

### Scale Deployment

```bash
kubectl scale deployment basic-web --replicas=3 -n deployments-lab
kubectl rollout status deployment/basic-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab
kubectl scale deployment basic-web --replicas=1 -n deployments-lab
kubectl get deploy,rs,pods -n deployments-lab
```

Scaling changes the desired number of replicas, not the Pod template, and does not create a new rollout revision by itself. Updating a Deployment's Pod template (e.g. container image, env or template labels) triggers a new rollout.

Generate YAML without creating a resource:

```bash
kubectl create deployment sample-web --image=nginx:alpine --replicas=2 -n deployments-lab --dry-run=client -o yaml > generated-deployment.yaml
cat generated-deployment.yaml
kubectl explain deployment.spec
kubectl explain deployment.spec.strategy
```

Clean up the basic Deployment:

```bash
kubectl delete deployment basic-web -n deployments-lab
```

## 6. Lab D — Declarative Deployment with a visible application version

> **Related lab:** The basic Service in [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) is sufficient here. [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) explains selectors, ports and EndpointSlices in depth.

We will use a small Nginx application that returns a one-line version marker. This makes actual rollout behavior observable without building or publishing new images.

Create release.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: release-web
  namespace: deployments-lab
spec:
  replicas: 3
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  selector:
    matchLabels:
      app: release-web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: release-web
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['echo "$APP_VERSION" > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          env:
            - name: APP_VERSION
              value: "v1"
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 2
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

| Configuration | Purpose |
|---|---|
| replicas | Desired replica count (3). |
| revisionHistoryLimit: 5 | Retain up to five old ReplicaSets for rollback after a successful rollout. |
| minReadySeconds: 5 | New Pod must remain Ready for at least five seconds to count as available. |
| progressDeadlineSeconds: 120 | Controller reports insufficient progress if a rollout stalls beyond the deadline; does NOT automatically roll back. |
| selector + template labels | Unique controller selector; Deployment-created Pods also receive pod-template-hash. The Deployment selector is immutable after creation. |
| strategy | Determines how this Deployment replaces replicas. |
| command and args | Write environment version to index.html at startup, then execute Nginx in foreground. |
| readinessProbe | Checks HTTP / and indicates when the Pod is eligible for ordinary Service routing. |
| resources | Small requests and limits sized for the training workers. |

The command uses exec so Nginx replaces the shell as the container's main process. We use the same image with a different version marker to simulate different releases. An actual production rollout would normally update a versioned image.

```bash
kubectl apply --dry-run=server -f release.yaml
kubectl apply -f release.yaml
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab
kubectl get pods -n deployments-lab --show-labels
```

### Observe application via the same simple internal Service as Lab 05

Create a ClusterIP Service using the familiar expose command and a temporary BusyBox test client:

```bash
kubectl expose deployment release-web --name=release-service --port=80 --target-port=80 -n deployments-lab
kubectl run release-client --image=busybox:1.37 --restart=Never -n deployments-lab --command -- sleep 3600
kubectl wait --for=condition=Ready pod/release-client -n deployments-lab --timeout=180s
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

Expected: v1. The Service selects app=release-web and provides a stable internal endpoint. No public networking or additional infrastructure is required.

### Watch traffic during updates

Optional continuous observation in a separate terminal on master:

```bash
kubectl exec -n deployments-lab release-client -- sh -c 'while true; do wget -T 2 -qO- http://release-service || echo UNAVAILABLE; sleep 1; done'
```

Each wget makes a new HTTP request; the loop reports the returned version or an error. Ctrl+C ends the observation. This is only a simple availability sampling exercise, not a production load test. If the client expires after an hour, delete and recreate it with the earlier command.

## 7. Lab E — RollingUpdate strategy (default Deployment strategy)

Rolling updates gradually replace old replicas with new ones.

```text
Desired replicas: 3   maxSurge: 1   maxUnavailable: 0

Before:     v1 v1 v1
Surge:      v1 v1 v1 v2  (new Pod starting)
Progress:   v1 v1 v2     (after v2 available)
Repeat:     v1 v2 v2
After:      v2 v2 v2
```

This is illustrative; actual ordering/terminating Pods and readiness timings vary.

- maxSurge: extra non-terminating replicas allowed above desired during rollout; 1 allows up to four here.
- maxUnavailable: number of desired replicas allowed to be unavailable during a rollout; 0 aims to preserve three available replicas while replacing them.
- Percentage values are also supported; maxSurge percentages round up, maxUnavailable round down. Defaults are both 25%. Both cannot be zero simultaneously.
- Terminating Pods can temporarily consume additional resources beyond the expected surge.
- Continuous availability depends on sufficient capacity, correct readiness checks and application compatibility; a rolling update does not guarantee zero downtime.

### Perform v1 to v2 rollout

Terminal 1 (watch):

```bash
kubectl get pods -n deployments-lab -w
```

Terminal 2:

```bash
kubectl set env deployment/release-web APP_VERSION=v2 -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab -o wide
kubectl rollout history deployment/release-web -n deployments-lab
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

Inspect ReplicaSets separately using kubectl get rs -n deployments-lab.

set env changes a container environment variable in the Deployment's Pod template. Kubernetes creates a new ReplicaSet (or reuses a matching historical one), adds new Pods, waits for availability, and reduces the old ReplicaSet. Expected: v2 after rollout; during rollout both versions may respond. The old ReplicaSet normally remains at zero replicas.

### Perform a real container image update (optional)

```bash
kubectl set image deployment/release-web web=nginx:stable-alpine -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl describe deployment release-web -n deployments-lab
```

web is the container name, not the Deployment name. set image updates the Pod template and starts a rollout. The page still returns v2 because the version marker was not changed. Mutable image tags are convenient for training; pin approved image versions/digests for reproducibility.

## 8. Lab F — Failed rollout, history and rollback

Simulate a wrong image tag, while the Deployment is still configured with maxUnavailable=0.

```bash
kubectl set image deployment/release-web web=nginx:cka-lab07-nonexistent-tag -n deployments-lab
kubectl get rs,pods -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=60s
```

Expected: rollout does not complete within the timeout. The new Pod may show ErrImagePull/ImagePullBackOff. Old healthy replicas should remain available in this controlled example because maxUnavailable=0.

Copy the name of the failed new Pod, then:

```bash
kubectl describe pod FAILED_POD_NAME -n deployments-lab
kubectl describe deployment release-web -n deployments-lab
kubectl get events -n deployments-lab --sort-by=.metadata.creationTimestamp
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
kubectl rollout history deployment/release-web -n deployments-lab
```

Observe image pull failure and old v2 responses. If the controller detects insufficient progress, ProgressDeadlineExceeded may appear after the configured deadline. This condition reports a problem; it does not automatically roll back.

Undo the failed revision:

```bash
kubectl rollout undo deployment/release-web -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

Expected: v2 and healthy replicas. Rollback restores a previous Pod template, not database contents, arbitrary application state or every Deployment field. It generally creates/marks a new current revision even if it reuses a previously retained ReplicaSet.

Specific revision example (inspect history first and identify a valid retained revision number):

```bash
kubectl rollout history deployment/release-web -n deployments-lab
kubectl rollout history deployment/release-web --revision=1 -n deployments-lab
```

To actually roll back to that revision if retained, use kubectl rollout undo deployment/release-web --to-revision=1 -n deployments-lab and wait for rollout completion. Skip this optional rollback here to retain v2 for the next exercise. A deleted historical ReplicaSet may no longer be available for rollback.

### Pause and resume a rollout

```bash
kubectl rollout pause deployment/release-web -n deployments-lab
kubectl set env deployment/release-web APP_VERSION=v3 -n deployments-lab
kubectl get rs,pods -n deployments-lab
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

While paused, the template change is stored but a new rollout is not initiated; old v2 Pods continue serving. Pause does not stop running containers.

```bash
kubectl rollout resume deployment/release-web -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

Expected: v3. Multiple template changes can be batched while paused. Resume before trying rollback.

Optional restart without changing app configuration:

```bash
kubectl rollout restart deployment/release-web -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
```

This triggers a fresh rollout via a Pod-template annotation; it is not the same as stopping and starting a single Pod.

**Important:** release.yaml still describes v1 and three replicas. Reapplying it can overwrite imperative template/replica changes. For real work, update source manifests to the intended state and apply through your normal release process.

## 9. Lab G — Recreate strategy

Recreate stops old revision Pods before creating new revision Pods during a Deployment update. It intentionally trades availability for avoiding overlap between old and new versions.

```text
Before:    v3 v3 v3
Stop:      no old active Pods
Start:     v4 v4 v4 starting
After:     v4 v4 v4 ready
```

Change the same Deployment's strategy. Remove the rollingUpdate settings because they are not used/allowed with Recreate.

```bash
kubectl patch deployment release-web -n deployments-lab --type=merge -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
kubectl get deployment release-web -n deployments-lab -o yaml
```

patch changes specific fields without rewriting the whole manifest. type: Recreate selects the strategy; rollingUpdate: null removes the incompatible field. Changing strategy alone does not change the Pod template.

Start the continuous request loop from Lab D in one terminal, and watch Pods in another:

```bash
kubectl get pods -n deployments-lab -w
```

In a separate terminal:

```bash
kubectl set env deployment/release-web APP_VERSION=v4 -n deployments-lab
kubectl rollout status deployment/release-web -n deployments-lab --timeout=180s
kubectl exec -n deployments-lab release-client -- wget -qO- http://release-service
```

Expected: old v3 Pods terminate, new v4 Pods start; the request loop may report UNAVAILABLE while there are no ready backends. The readiness delay makes this easy to observe. Final response v4.

Recreate can be useful if versions must not coexist during a planned change and downtime is acceptable. It does not inherently guarantee exclusive execution of a workload in every possible failure/deletion situation.

Stop watch loops with Ctrl+C. Clean up these resources before next strategies:

```bash
kubectl delete deployment release-web -n deployments-lab
kubectl delete service release-service -n deployments-lab
kubectl delete pod release-client -n deployments-lab
```


## 10. Lab H — Blue-green release strategy

> **Related lab:** Service selector changes are the basis of this strategy; more on Services in [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md).

Blue-green is an application release pattern, NOT a third value for Deployment.spec.strategy.type. Kubernetes Deployment supports RollingUpdate and Recreate as its built-in strategy types.

Blue-green uses two independent Deployments:

- Blue: current production release v1.
- Green: candidate release v2, deployed and tested independently.
- A stable internal Service initially selects Blue.
- After validation, change the Service selector to Green.
- Keep Blue ready until you decide the release is stable. If needed, switch the Service back.

```text
Before switch:
Client ---> stable Service ---> Blue v1 (2 Pods)
                                Green v2 (2 Pods, preview only)

After switch:
Client ---> stable Service ---> Green v2 (2 Pods)
                                Blue v1 (2 Pods, standby)
```

### Step 1: Create two independent Deployments

Create blue-green.yaml. The YAML separator --- separates Kubernetes objects in one file.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue-web
  namespace: deployments-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bg-web
      track: blue
  template:
    metadata:
      labels:
        app: bg-web
        track: blue
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['echo "v1-blue" > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: green-web
  namespace: deployments-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: bg-web
      track: green
  template:
    metadata:
      labels:
        app: bg-web
        track: green
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['echo "v2-green" > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

Both have app=bg-web, but different track labels separate the Deployment selectors. These separate selectors are critical: each Deployment must manage only its own Pods.

```bash
kubectl apply -f blue-green.yaml
kubectl rollout status deployment/blue-web -n deployments-lab --timeout=180s
kubectl rollout status deployment/green-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab
kubectl get pods -n deployments-lab --show-labels
```

Both versions run concurrently. Neither is exposed publicly.

### Step 2: Create current and preview endpoints

Use the basic Service expose command from [Lab 05](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md). Expose uses the Deployment's selector for each Service.

```bash
kubectl expose deployment blue-web --name=bg-service --port=80 --target-port=80 -n deployments-lab
kubectl expose deployment green-web --name=green-preview --port=80 --target-port=80 -n deployments-lab
kubectl get svc -n deployments-lab
kubectl describe service bg-service -n deployments-lab
kubectl describe service green-preview -n deployments-lab
```

bg-service should select app=bg-web,track=blue and green-preview should select app=bg-web,track=green.

Create a temporary client:

```bash
kubectl run bg-client --image=busybox:1.37 --restart=Never -n deployments-lab --command -- sleep 3600
kubectl wait --for=condition=Ready pod/bg-client -n deployments-lab --timeout=180s
kubectl exec -n deployments-lab bg-client -- wget -qO- http://bg-service
kubectl exec -n deployments-lab bg-client -- wget -qO- http://green-preview
```

Expected: v1-blue from bg-service and v2-green from green-preview. The green release is independently testable before switching the stable endpoint.

### Step 3: Switch traffic from Blue to Green

First confirm Green ready, then switch only the stable Service selector:

```bash
kubectl rollout status deployment/green-web -n deployments-lab --timeout=180s
kubectl patch service bg-service -n deployments-lab --type=merge -p '{"spec":{"selector":{"app":"bg-web","track":"green"}}}'
kubectl describe service bg-service -n deployments-lab
kubectl get endpointslices -n deployments-lab -l kubernetes.io/service-name=bg-service
kubectl exec -n deployments-lab bg-client -- wget -qO- http://bg-service
```

Expected: v2-green after the endpoint update propagates. The service name and ClusterIP do not change. Only eligible backends change.

If you briefly see v1-blue, retry after a few seconds. Selector updates are not a perfectly instantaneous cutover for every client connection. Existing established connections may continue to the previously selected backends.

### Step 4: Roll back to Blue

If the new release fails validation, switch back:

```bash
kubectl patch service bg-service -n deployments-lab --type=merge -p '{"spec":{"selector":{"app":"bg-web","track":"blue"}}}'
kubectl exec -n deployments-lab bg-client -- wget -qO- http://bg-service
```

Expected: v1-blue after propagation. We did not need to rebuild the old release because Blue remains running.

### Step 5: Promote Green and release standby capacity

Switch to green again and verify:

```bash
kubectl patch service bg-service -n deployments-lab --type=merge -p '{"spec":{"selector":{"app":"bg-web","track":"green"}}}'
kubectl exec -n deployments-lab bg-client -- wget -qO- http://bg-service
```

Only after confirming v2-green, scale Blue down:

```bash
kubectl scale deployment blue-web --replicas=0 -n deployments-lab
kubectl get deploy,rs,pods -n deployments-lab
```

With zero Blue replicas, simple selector reversal no longer provides immediate rollback. You must scale Blue up, wait until ready, then switch back. Keeping both environments live enables quick rollback but uses extra resources.

Clean up Blue/Green:

```bash
kubectl delete -f blue-green.yaml
kubectl delete service bg-service green-preview -n deployments-lab
kubectl delete pod bg-client -n deployments-lab
```

## 11. Lab I — Canary release strategy

> **Related lab:** This uses a shared selector, not guaranteed exact traffic percentages. For explicit HTTPRoute weights, see [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md) after networking prerequisites.

Canary is also a release pattern implemented here using two Deployments. It is NOT a valid Deployment.spec.strategy.type.

Instead of switching everyone at once, allow a small portion of ordinary traffic to reach a new version. Validate it before expanding or rolling back.

```text
Stable v1:   [v1] [v1] [v1]
Canary v2:   [v2]
                 ^
                 |
            Shared Service

Expected endpoint ratio: 3 v1 : 1 v2 (~75% / ~25%).
```

This is a simple endpoint-count approximation, not exact weighted traffic control. New independent connections may be distributed unevenly due to kube-proxy implementation, connection reuse, readiness and traffic patterns. Precise weighted routing is not part of this beginner exercise.

### Step 1: Create Stable and Canary Deployments

Create canary.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stable-web
  namespace: deployments-lab
spec:
  replicas: 3
  selector:
    matchLabels:
      app: canary-web
      track: stable
  template:
    metadata:
      labels:
        app: canary-web
        track: stable
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['echo "v1-stable" > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: canary-web
  namespace: deployments-lab
spec:
  replicas: 0
  selector:
    matchLabels:
      app: canary-web
      track: canary
  template:
    metadata:
      labels:
        app: canary-web
        track: canary
    spec:
      containers:
        - name: web
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['echo "v2-canary" > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

Stable initially has three replicas; Canary has zero. Both Deployment selectors are distinct; both sets of Pods share the common app label, which the Service will select.

```bash
kubectl apply -f canary.yaml
kubectl rollout status deployment/stable-web -n deployments-lab --timeout=180s
kubectl get deploy,rs,pods -n deployments-lab
```

### Step 2: Create a shared Service

For this example the selector is deliberately only app=canary-web, not track=stable. Create canary-service.yaml (same basic ClusterIP Service used in [Lab 05](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md)):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: canary-service
  namespace: deployments-lab
spec:
  selector:
    app: canary-web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

```bash
kubectl apply -f canary-service.yaml
kubectl run canary-client --image=busybox:1.37 --restart=Never -n deployments-lab --command -- sleep 3600
kubectl wait --for=condition=Ready pod/canary-client -n deployments-lab --timeout=180s
kubectl exec -n deployments-lab canary-client -- wget -qO- http://canary-service
```

Expected: v1-stable only. The two Deployment selectors use tracks; the Service selects the common app label across both Deployments.

### Step 3: Introduce one Canary replica

```bash
kubectl scale deployment canary-web --replicas=1 -n deployments-lab
kubectl rollout status deployment/canary-web -n deployments-lab --timeout=180s
kubectl get deploy -n deployments-lab
kubectl get pods -n deployments-lab -l app=canary-web
kubectl get endpointslices -n deployments-lab -l kubernetes.io/service-name=canary-service
```

The Pod label filter shows the four matching Pods; inspect ready endpoints as well.

Sample one request repeatedly:

```bash
kubectl exec -n deployments-lab canary-client -- wget -qO- http://canary-service
```

Or sample forty independent requests and count their responses:

```bash
kubectl exec -n deployments-lab canary-client -- sh -c 'for i in $(seq 1 40); do wget -T 2 -qO- http://canary-service || echo UNAVAILABLE; done' | sort | uniq -c
```

Illustrative output:

```text
29 v1-stable
11 v2-canary
```

Your numbers will differ, and uneven distribution is normal. sort groups identical version strings; uniq -c counts them; UNAVAILABLE is also counted if requests fail. Endpoint ratio of 3:1 suggests approximately 25 percent canary exposure under suitable connection distribution, not a guaranteed traffic percentage.

### Step 4: Expand to a larger canary

```bash
kubectl scale deployment canary-web --replicas=2 -n deployments-lab
kubectl rollout status deployment/canary-web -n deployments-lab --timeout=180s
kubectl get pods -n deployments-lab -l app=canary-web
kubectl exec -n deployments-lab canary-client -- sh -c 'for i in $(seq 1 40); do wget -T 2 -qO- http://canary-service || echo UNAVAILABLE; done' | sort | uniq -c
```

Expected endpoint ratio is 3 stable : 2 canary (~60/40), provided all five endpoints are ready. Observe the approximate distribution rather than expecting exact numbers.

### Step 5: Simulate a canary rollback

If v2 has a problem, remove the canary's traffic exposure by scaling only Canary to zero while Stable stays at three:

```bash
kubectl scale deployment canary-web --replicas=0 -n deployments-lab
kubectl get pods -n deployments-lab -l app=canary-web
kubectl exec -n deployments-lab canary-client -- wget -qO- http://canary-service
```

After endpoint removal propagates, expect v1-stable only. Repeat a few requests. No release template rollback is necessary because Stable never went away.

### Step 6: Promote a validated canary to full release

This time assume v2 has been tested and is approved. Bring it to the desired full capacity BEFORE scaling Stable down.

```bash
kubectl scale deployment canary-web --replicas=3 -n deployments-lab
kubectl rollout status deployment/canary-web -n deployments-lab --timeout=180s
kubectl get deploy -n deployments-lab
kubectl scale deployment stable-web --replicas=0 -n deployments-lab
kubectl get deploy,rs,pods -n deployments-lab
kubectl exec -n deployments-lab canary-client -- sh -c 'for i in $(seq 1 10); do wget -T 2 -qO- http://canary-service || echo UNAVAILABLE; done' | sort | uniq -c
```

Expected after backend convergence: all v2-canary. Stable (v1) can be scaled to zero after v2 reaches desired ready capacity. Do not scale v1 to zero at the beginning of a canary test: that would cease limited exposure and remove the production fallback.

Promotion may temporarily require six Pods. Check worker capacity; if insufficient, leave Stable at three and do not reduce its availability until an appropriate plan is agreed.

If rollback is needed after promotion:

```bash
kubectl scale deployment stable-web --replicas=3 -n deployments-lab
kubectl rollout status deployment/stable-web -n deployments-lab --timeout=180s
kubectl scale deployment canary-web --replicas=0 -n deployments-lab
kubectl exec -n deployments-lab canary-client -- wget -qO- http://canary-service
```

Expected: v1-stable after endpoint updates. This restores stable capacity before removing v2.

Clean up:

```bash
kubectl delete -f canary.yaml
kubectl delete -f canary-service.yaml
kubectl delete pod canary-client -n deployments-lab
```

## 12. Strategy comparison

| Strategy | How it works | Availability during update | Extra capacity | Rollback |
|---|---|---|---|---|
| RollingUpdate | Replaces replicas progressively in one Deployment. | Designed to preserve availability with suitable readiness and capacity. | Depends on maxSurge. | rollout undo to a retained revision. |
| Recreate | Stops old revision before starting new revision. | Planned interruption is likely. | Usually less overlap. | Roll back to previous template; another interruption likely. |
| Blue-green | Two independent Deployments; switch active Service selector after validation. | Can minimize interruption if both environments healthy; propagation matters. | Typically two complete environments. | Switch selector back while old environment ready. |
| Canary | Two deployments; add a limited new-version endpoint set and gradually promote. | Stable remains available during testing if capacity/health sufficient. | Variable; small initial canary. | Scale canary to zero while old version ready. |

RollingUpdate and Recreate are native Deployment strategy values. Blue-green and canary are release patterns built on separate Deployments plus routing behavior. The endpoint-count canary demonstrated here is only approximate; production traffic weighting/automated release analysis would require additional tooling and is outside this lab.

Real-world examples:

- RollingUpdate: routine stateless application patch across multiple replicas.
- Recreate: a planned maintenance window when old and new application versions should not coexist during deployment.
- Blue-green: validate a whole candidate environment, then switch the active endpoint.
- Canary: pilot a release with limited exposure before increasing the rollout.

## 13. Troubleshooting scenarios

| Symptom | What to investigate |
|---|---|
| Deployment exists but no Pods | Check Deployment events, ReplicaSet creation and selector/template consistency. |
| Replicas show DESIRED > READY | kubectl get pods -o wide, describe Pod and events; image pulls, readiness or scheduling may be failing. |
| ReplicaSet creates replacement Pod after deletion | Expected reconciliation, not an error. |
| ReplicaSet template changed but old Pods still run | Expected; use Deployment for coordinated rollout. |
| Rolling rollout stuck | Check rollout status, Deployment conditions, new ReplicaSet Pods, image and readiness. |
| ProgressDeadlineExceeded | Insufficient rollout progress; diagnose and explicitly undo or correct. |
| Rollout status times out | Client stopped waiting; rollout is not automatically cancelled. |
| New ReplicaSet Pending while old Pods are healthy | Insufficient surge capacity, scheduling constraints, or other startup issues. |
| Cannot undo revision | Revision may be missing or pruned; inspect history, and resume paused Deployment before undo. |
| Deployment selector is immutable | Use correct unique selector when creating the Deployment; replace carefully if necessary. |
| Service returns wrong track after blue-green switch | Inspect Service selector, live Pod labels, readiness and EndpointSlices. |
| Canary results aren't exact 75/25 | Replica counts are not exact traffic weights; query sample and distribution vary. |
| Service sees no ready endpoints after promotion | Check both release capacities, selectors and readiness; restore a healthy release first. |
| Applying YAML restores older settings | Manifest still declares old replica count or template values; update source manifest deliberately. |

Useful commands:

```bash
kubectl get deploy,rs,pods -n deployments-lab -o wide
kubectl describe deployment DEPLOYMENT_NAME -n deployments-lab
kubectl describe pod POD_NAME -n deployments-lab
kubectl logs POD_NAME -n deployments-lab
kubectl get events -n deployments-lab --sort-by=.metadata.creationTimestamp
kubectl rollout history deployment/DEPLOYMENT_NAME -n deployments-lab
```

Replace placeholders with actual names. All commands target the lab namespace.

## 14. Independent participant assignment

1. Create a ReplicaSet with two Nginx Pods and unique labels.
2. Delete one owned Pod; observe replacement, then scale to three and back to two.
3. Change the ReplicaSet's Pod template; verify existing Pods are not automatically rolled out.
4. Clean up the ReplicaSet.
5. Create a Deployment with three replicas and RollingUpdate (maxSurge 1, maxUnavailable 0).
6. Use an application version marker to observe v1 to v2 rollout through an internal Service.
7. Introduce an invalid image tag, diagnose, and roll back.
8. Pause, update the template and resume the Deployment.
9. Change to Recreate; observe availability during the revision change.
10. Design two separate Blue/Green Deployments; validate preview, switch and roll back.
11. Design three stable replicas and one canary replica behind a shared selector; measure approximate version distribution.
12. Promote the canary after verifying full ready capacity, and practice reverting.
13. Remove only your training resources.

Instructor solution: reuse Labs A–I with distinct resource names/namespace. The expected observations are given for each task in the relevant section.

## 15. Command cheat sheet

| Command | Purpose |
|---|---|
| kubectl get rs -n NS | List ReplicaSets. |
| kubectl get deploy,rs,pods -n NS | Inspect ownership hierarchy. |
| kubectl apply -f rs.yaml | Create/update ReplicaSet. |
| kubectl scale rs NAME --replicas=3 -n NS | Scale stand-alone ReplicaSet. |
| kubectl create deployment NAME --image=IMAGE --replicas=3 -n NS | Create Deployment imperatively. |
| kubectl scale deployment NAME --replicas=3 -n NS | Scale Deployment. |
| kubectl describe deployment NAME -n NS | View status, conditions and events. |
| kubectl set image deployment/NAME CONTAINER=IMAGE -n NS | Change image and initiate rollout. |
| kubectl set env deployment/NAME APP_VERSION=v2 -n NS | Change Pod template environment setting. |
| kubectl rollout status deployment/NAME -n NS | Observe rollout progress. |
| kubectl rollout history deployment/NAME -n NS | List rollout revisions. |
| kubectl rollout undo deployment/NAME -n NS | Restore previous Pod template. |
| kubectl rollout undo deployment/NAME --to-revision=1 -n NS | Restore a retained specific revision. |
| kubectl rollout pause deployment/NAME -n NS | Pause rollout. |
| kubectl rollout resume deployment/NAME -n NS | Resume rollout. |
| kubectl rollout restart deployment/NAME -n NS | Trigger fresh rollout. |
| kubectl delete deployment NAME -n NS | Delete Deployment and normally its owned ReplicaSets/Pods. |

NAME, IMAGE, CONTAINER and NS are placeholders.

## 16. Cleanup and knowledge check

Confirm only lab resources remain:

```bash
kubectl get all -n deployments-lab
kubectl delete namespace deployments-lab
kubectl get nodes
kubectl get pods -n kube-system
```

Delete the namespace only if it is your dedicated lab namespace and contains no unrelated work. Keep the YAML files in ~/cka-lab07 for review. Retain the cluster for the next lab.

### Questions and answers

1. **Why is a ReplicaSet needed?** It maintains a desired replica count, including replacing deleted owned Pods.
2. **Why prefer a Deployment?** It manages ReplicaSets and supports controlled updates and revision history.
3. **What is the relationship?** Deployment -> ReplicaSet -> Pod.
4. **What does selector.matchLabels do?** Identifies the matching Pods for controller ownership.
5. **Why must selector match template labels?** Generated Pods must be selected by their controller.
6. **Does scaling create a new template revision?** No; changing the Pod template does.
7. **What does maxSurge=1 mean?** One extra non-terminating replica above desired is allowed during rollout.
8. **What does maxUnavailable=0 mean?** No desired replica is intended to become unavailable because of rolling replacement.
9. **Why does readiness matter?** New Pods must become available; ordinary Service traffic uses ready backends.
10. **Does progress deadline automatically roll back?** No; it reports insufficient progress.
11. **What does rollout undo restore?** A retained earlier Pod template.
12. **Can Recreate cause downtime?** Yes, because old revision is stopped before new revision is ready.
13. **Are Blue-green and Canary native Deployment types?** No, both are patterns built using independent Deployments and traffic selection.
14. **Why does Blue-green retain the previous version?** Quick rollback through Service selector reversal.
15. **Should v1 be scaled to zero when beginning a canary?** No; keep stable capacity and use a limited test portion. Scale to zero only after promotion and verification.
16. **Does 3:1 replica count guarantee 75/25 traffic?** No; it gives an approximate endpoint ratio.
17. **Why shouldn't you directly scale a Deployment-owned ReplicaSet?** Deployment controller may override it; scale the Deployment.
18. **What is the difference between a container restart and a Pod replacement?** Restart occurs inside existing Pod; replacement creates a different Pod object.

## References

Kubernetes v1.35 official documentation:
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/management/
- https://v1-35.docs.kubernetes.io/docs/reference/kubectl/quick-reference/

The lab deliberately uses the application version marker rather than external custom registries, and only revisits simple internal Service access introduced in [Lab 05](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md).

