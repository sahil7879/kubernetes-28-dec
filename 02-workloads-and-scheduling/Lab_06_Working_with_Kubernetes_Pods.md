# Lab 06 — Working with Kubernetes Pods

**Level:** Beginner to intermediate (CKA)  
**Environment:** Existing Kubernetes v1.35 kubeadm cluster, Ubuntu 24.04, one master and two workers, containerd and Calico  
**Objective:** Create and manage Pods using imperative commands and declarative YAML; inspect, access and troubleshoot containers; understand Pod networking, lifecycle, resources, init containers and multi-container patterns.

Run kubectl commands on the master as the normal user who has the kubeconfig from [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md). No installation or cluster reconfiguration is needed. Use only the pods-lab namespace created below. Do not change kube-system resources or remove the master taint.

This lab focuses on Pods. ReplicaSets, Deployments, Services, scheduling policies, persistent storage and other Kubernetes resources can be explored in later dedicated labs. Some related concepts are introduced here only to explain how Pods work.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working cluster.
- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — Control plane, kubelet and runtime.

**Related topics / optional prerequisites:**

- [Lab 02 - Docker images and Dockerfile](../00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md) — Image commands and tags.
- [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) — ReplicaSets and Deployments.
- [Lab 08 - Advanced scheduling and DaemonSets](Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Placement.
- [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md) — Resources and metrics.
- [Lab 10 - ConfigMaps and Secrets](Lab_10_ConfigMaps_and_Secrets.md) — External configuration.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Services.
- [Lab 20 - SecurityContext and Pod Security Admission](../06-security-and-access/Lab_20_SecurityContext_and_Pod_Security_Admission.md) — Container security.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Pod failure investigation.

[Back to the lab library](../README.md)

## 1. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more tightly cooperating containers that are scheduled together on the same node.

```text
                 Worker node
          +------------------------+
          | Pod A                  |
          |   one Nginx container  |
          |   own Pod IP           |
          +------------------------+
          | Pod B                  |
          |   application          |
          |   helper container     |
          |   shared Pod IP        |
          +------------------------+
```

- A Pod has its own identity (UID), namespace, name and IP while running.
- Containers inside one ordinary Pod share the Pod network namespace, including its IP address, ports and localhost.
- Containers normally have separate root filesystems and process namespaces; they can share data through explicitly mounted volumes. Sharing the process namespace is optional.
- Containers inside a Pod always run on the same node, not different nodes.
- A Pod is generally disposable. Recreating it may assign a different UID and IP. For production replicas and rolling updates, use a workload controller such as a Deployment.

| Docker concept | Kubernetes Pod concept |
|---|---|
| docker run creates a container | kubectl run creates a Pod containing a container |
| docker ps | kubectl get pods |
| docker inspect | kubectl describe pod / kubectl get pod -o yaml |
| docker logs | kubectl logs |
| docker exec | kubectl exec |
| docker rm | kubectl delete pod |
| docker port / -p | kubectl port-forward for temporary access; Services for stable application exposure |
| docker stop / start | No ordinary equivalent for a stopped Pod; Kubernetes reconciles desired state and replaces Pods |

The commands are conceptual parallels, not exact equivalents. kubelet manages containers via containerd, so docker ps does not reliably show Kubernetes workload containers.

## 2. Prepare the lab namespace

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl create namespace pods-lab
kubectl get namespaces
```

- get nodes verifies all three nodes are Ready.
- get pods -n kube-system checks system component health.
- create namespace creates an isolated logical scope for our test objects.
- -n pods-lab in subsequent commands explicitly selects this namespace.

On a shared cluster, use an instructor-assigned unique namespace and consistently replace pods-lab in commands and YAML. Do not reuse another participant's namespace. You can repeat the lab after cleaning up your own resources.

## 3. Lab A — Create a Pod using imperative commands

### Step 1: Create your first Nginx Pod

```bash
kubectl run web-cli --image=nginx:alpine --port=80 -n pods-lab
kubectl get pods -n pods-lab
kubectl get pods -n pods-lab -o wide
```

| Argument | Meaning |
|---|---|
| kubectl run | Creates a Pod directly through the API server. |
| web-cli | Pod name. |
| --image=nginx:alpine | Container image. |
| --port=80 | Declares container port 80; does not expose it outside the Pod. |
| -n pods-lab | Creates it in this lab namespace. |
| -o wide | Shows additional details including Pod IP and assigned node. |

The image is pulled if required by the runtime's image pull policy. Kubernetes may initially show Pending or ContainerCreating.

```bash
kubectl wait --for=condition=Ready pod/web-cli -n pods-lab --timeout=180s
kubectl get pods -n pods-lab -w
```

wait returns when the Ready condition becomes true, or times out. -w watches updates; press Ctrl+C to exit only the watch process.

An illustrative output after startup:

```text
NAME      READY   STATUS    RESTARTS   AGE   IP             NODE
web-cli   1/1     Running   0          30s   192.168.1.5    worker1
```

The actual worker, IP and age will vary. READY is ready containers / regular containers. STATUS is a displayed summary, not always identical to the Pod phase. RESTARTS records container restarts inside that Pod.

### Step 2: Examine Pod configuration and events

```bash
kubectl describe pod web-cli -n pods-lab
kubectl get pod web-cli -n pods-lab -o yaml
kubectl get pod web-cli -n pods-lab -o json
```

- describe summarizes the image, node, IP, conditions, limits, mounts and recent events.
- -o yaml and -o json display the stored object returned by Kubernetes, including defaulted fields and status.
- The Events section can reveal scheduling decisions, image pull, creation and startup.

Use the YAML output for inspection, not as a clean manifest to copy wholesale. It contains generated metadata and status that do not belong in a hand-written desired-state file.

## 4. Lab B — Logs, exec and inspecting a running Pod

### Read logs

```bash
kubectl logs web-cli -n pods-lab
kubectl logs web-cli -n pods-lab --tail=10
kubectl logs web-cli -n pods-lab --timestamps
```

kubectl logs reads the container's captured standard output/error from the node's runtime log path. A healthy application may have few logs until it receives requests.

### Execute a command

```bash
kubectl exec -n pods-lab web-cli -- hostname
kubectl exec -n pods-lab web-cli -- cat /etc/os-release
kubectl exec -n pods-lab web-cli -- ls /usr/share/nginx/html
```

The -- separator ends kubectl's arguments; everything following it is the command run inside the selected container.

Open an interactive shell:

```bash
kubectl exec -it -n pods-lab web-cli -- sh
```

**Inside the container:**

```bash
hostname
whoami
pwd
ls
cat /usr/share/nginx/html/index.html
echo "<h1>Modified inside the Pod</h1>" > /usr/share/nginx/html/index.html
exit
```

- -i keeps stdin available and -t allocates a terminal.
- sh is used because small container images may not include bash.
- exit ends only the additional exec shell. It does not stop the Nginx main process.
- The edited file belongs to the container writable layer, not its original image; do not rely on such changes surviving container/Pod recreation.

Check the Pod still runs:

```bash
kubectl get pods -n pods-lab
```

## 5. Lab C — Access an application using port-forward

A Pod does not automatically have a public EC2 port just because containerPort is defined. Use temporary local access for this exercise.

**Terminal 1 on master:**

```bash
kubectl port-forward -n pods-lab pod/web-cli 8080:80
```

This forwards the master's local port 8080 to port 80 in the selected Pod. By default port-forward listens on localhost, not a public interface.

**Terminal 2, a separate SSH session to the same master:**

```bash
curl http://127.0.0.1:8080
kubectl logs web-cli -n pods-lab --tail=5
```

Expected: the edited web page and recent access logs. If curl is missing, install the Ubuntu curl package as authorized or use an existing HTTP client. If 8080 is occupied by an earlier Docker lab, choose another free local port.

Optional browser access from Windows through your existing authorized SSH connection:

```powershell
ssh -i "C:\path\key.pem" -L 8080:127.0.0.1:8080 ubuntu@EC2_PUBLIC_IP
```

Open http://localhost:8080 while both the SSH forwarding connection and kubectl port-forward remain active. No separate inbound port 8080 security-group rule is needed.

Press Ctrl+C in Terminal 1 to stop forwarding. This does not stop the Pod.

Port-forward is useful for development and troubleshooting. It is not a production load balancer or a stable Service endpoint.

## 6. Lab D — Declarative Pod creation using YAML

Imperative commands describe the action to take now. Declarative YAML describes the desired configuration that can be reviewed, stored in Git and reapplied.

### Step 1: Create a folder

```bash
mkdir -p ~/cka-lab06
cd ~/cka-lab06
nano web-pod.yaml
```

Paste the following file:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-yaml
  namespace: pods-lab
  labels:
    app: web
    environment: training
  annotations:
    description: "First declarative Pod"
spec:
  containers:
    - name: web
      image: nginx:alpine
      imagePullPolicy: IfNotPresent
      ports:
        - name: http
          containerPort: 80
          protocol: TCP
  restartPolicy: Always
```

Save in nano: Ctrl+O, Enter, Ctrl+X.

| YAML field | Meaning |
|---|---|
| apiVersion: v1 | Core API version for Pods. |
| kind: Pod | Resource type. |
| metadata.name | Pod name, unique within its namespace while it exists. |
| metadata.namespace | Namespace in which to create the Pod. |
| metadata.labels | Key-value metadata used for selection/grouping. |
| metadata.annotations | Additional descriptive metadata, not intended for label selection. |
| spec | Desired Pod configuration. |
| containers | List of regular containers; hyphen denotes a list item. |
| name | Container name inside the Pod, distinct from the Pod name. |
| image | Container image used by the runtime. |
| imagePullPolicy | Defines when the runtime checks/pulls image content. |
| ports | Documents the application's port and name; does not publish it. |
| restartPolicy | Default behavior for the Pod's regular containers if they terminate. |

Use spaces, not tabs, for YAML indentation. A small indentation error can change the meaning or prevent parsing. Use the proper case for keys such as imagePullPolicy.

### Step 2: Validate and create

```bash
kubectl apply --dry-run=client -f web-pod.yaml
kubectl apply --dry-run=server -f web-pod.yaml
kubectl apply -f web-pod.yaml
kubectl wait --for=condition=Ready pod/web-yaml -n pods-lab --timeout=180s
kubectl get pods -n pods-lab -o wide
```

- -f supplies the manifest filename.
- --dry-run=client builds a request without persisting it.
- --dry-run=server sends the request for API validation/defaulting/admission without persisting the object.
- apply creates the resource if absent or applies supported changes to an existing resource.

Client dry-run does not prove the Pod will schedule or the image will pull; server dry-run also does not actually start a Pod.

### Step 3: Learn kubectl explain (important for CKA)

```bash
kubectl explain pod
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.resources
```

kubectl explain displays API schema documentation from the Kubernetes server. It helps you remember required fields and data types rather than memorize every manifest.

### Step 4: Generate a manifest from a command

```bash
kubectl run generated-web --image=nginx:alpine --port=80 -n pods-lab --dry-run=client -o yaml > generated-pod.yaml
cat generated-pod.yaml
kubectl apply -n pods-lab -f generated-pod.yaml
kubectl get pods -n pods-lab
kubectl delete -n pods-lab -f generated-pod.yaml
```

The --dry-run=client -o yaml combination generates a YAML representation without creating the Pod. > writes it to a file. Edit that clean initial file before applying if needed. This is useful for quickly preparing manifests in an exam or work environment.

## 7. Lab E — Labels, selectors and annotations

Labels identify and group resources. Later, Services use selectors to find backend Pods; ReplicaSets use selectors to manage replicas.

```bash
kubectl get pods -n pods-lab --show-labels
kubectl get pods -n pods-lab -l app=web
kubectl label pod web-cli app=web -n pods-lab
kubectl get pods -n pods-lab -l app=web
kubectl get pods -n pods-lab -l environment=training
```

Initially web-yaml has app=web; web-cli receives that label through the label command, so selecting app=web should show both.

```bash
kubectl label pod web-cli environment=training -n pods-lab
kubectl label pod web-cli environment=testing --overwrite -n pods-lab
kubectl annotate pod web-cli owner="CKA training" -n pods-lab
kubectl describe pod web-cli -n pods-lab
```

- label modifies label metadata; --overwrite is required when changing an existing label value.
- annotate adds descriptive metadata.
- get -l selects by labels; labels are not the same as annotations.

Remove only the temporary environment label from web-cli:

```bash
kubectl label pod web-cli environment- -n pods-lab
kubectl get pods -n pods-lab --show-labels
```

A trailing hyphen after the key removes the label. Metadata changes do not inherently restart a container.

## 8. Lab F — Image updates and Pod immutability

> **Related lab:** Review images in [Lab 02 - Docker images and Dockerfile](../00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md); Deployment rollouts build on this in [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md).

Most fields in an existing Pod spec cannot be changed directly. Kubernetes allows some fields, including regular container images, to be updated. More complex changes normally require replacement or a controller-managed rollout.

### Update an image declaratively

Edit web-pod.yaml:

```bash
nano web-pod.yaml
```

Change only image: nginx:alpine to image: nginx:stable-alpine. Then:

```bash
kubectl apply -f web-pod.yaml
kubectl get pod web-yaml -n pods-lab -o wide
kubectl describe pod web-yaml -n pods-lab
kubectl wait --for=condition=Ready pod/web-yaml -n pods-lab --timeout=180s
```

The image update normally causes the kubelet to start the regular container with the changed image in the existing Pod. Observe the new image and image ID. These tags are convenient mutable training tags, not production digest pins.

To inspect the actual image from the manifest:

```bash
kubectl get pod web-yaml -n pods-lab -o jsonpath='{.spec.containers[0].image}'
echo
```

jsonpath selects a specific field; containers[0] means the first regular container. Use ordinary describe if you are unfamiliar with JSONPath.

### Know the image pull policies

| Policy | Behavior |
|---|---|
| IfNotPresent | Pull when the image is not already available locally. |
| Always | Resolve the image reference on each container start; existing local content can be reused if it matches the resolved digest. |
| Never | Use only locally available image content; fail if unavailable. |

When the field is omitted, defaulting depends on the image reference at creation (e.g. :latest normally defaults to Always; explicit non-latest tag normally defaults to IfNotPresent). Updating a tag later does not necessarily change the already-defaulted policy. Specify the behavior you need.

### Delete and recreate to observe Pod identity

```bash
kubectl get pod web-yaml -n pods-lab -o jsonpath='{.metadata.uid}'
echo
kubectl delete -f web-pod.yaml
kubectl get pods -n pods-lab
kubectl apply -f web-pod.yaml
kubectl wait --for=condition=Ready pod/web-yaml -n pods-lab --timeout=180s
kubectl get pod web-yaml -n pods-lab -o jsonpath='{.metadata.uid}'
echo
```

The same name can be reused, but the new Pod has a different UID and may have a different IP or node. This is a bare Pod, so no controller recreated it automatically after deletion. Do not treat a Pod name as its permanent identity.

## 9. Lab G — Container commands, arguments and environment variables

### Command and args

In a Dockerfile, ENTRYPOINT defines the executable and CMD commonly defines defaults. Kubernetes container command roughly overrides ENTRYPOINT and args overrides CMD.

Create an imperative one-shot Pod:

```bash
kubectl run hello-pod --image=busybox:1.37 --restart=Never -n pods-lab --command -- echo "Hello from Kubernetes"
kubectl get pods -n pods-lab
kubectl logs hello-pod -n pods-lab
kubectl describe pod hello-pod -n pods-lab
```

If logs are not ready yet, wait briefly and retry after get pods. --command makes the following command the container executable rather than treating the extra words as default arguments. --restart=Never prevents restart after exit.

Expected: Hello from Kubernetes and eventually Completed status (Succeeded Pod phase). An exited one-shot Pod is not necessarily unhealthy.

### Environment variables

```bash
nano env-pod.yaml
```

Paste:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-demo
  namespace: pods-lab
spec:
  containers:
    - name: shell
      image: busybox:1.37
      command: ["sh", "-c"]
      args: ['echo "Application: $APP_NAME, Environment: $APP_ENV"; sleep 3600']
      env:
        - name: APP_NAME
          value: "order-service"
        - name: APP_ENV
          value: "training"
```

```bash
kubectl apply -f env-pod.yaml
kubectl wait --for=condition=Ready pod/env-demo -n pods-lab --timeout=180s
kubectl logs env-demo -n pods-lab
kubectl exec -n pods-lab env-demo -- printenv APP_NAME
kubectl exec -n pods-lab env-demo -- printenv APP_ENV
```

The sh -c shell interprets the command string, expands environment variables and runs sleep to keep the container active. Do not store passwords or tokens in manifests; Kubernetes ConfigMaps and Secrets will be covered separately. A Secret still needs appropriate rights and storage protection.

### Optional: copy a file into and out of a Pod

```bash
echo "CKA training file" > note.txt
kubectl cp note.txt pods-lab/env-demo:/tmp/note.txt
kubectl exec -n pods-lab env-demo -- cat /tmp/note.txt
kubectl cp pods-lab/env-demo:/tmp/note.txt ./copied-note.txt
cat copied-note.txt
```

kubectl cp transfers files using tar in the container. BusyBox includes a tar applet in the standard image; if tar is absent, the command fails. Files copied into the writable layer are not persistent across Pod recreation.

## 10. Lab H — Pod lifecycle and container restart policies

A Pod phase is a high-level summary. Common displayed STATUS values such as ContainerCreating, CrashLoopBackOff, ImagePullBackOff and Terminating are reasons or display summaries, not additional official Pod phases.

| Pod phase | Meaning |
|---|---|
| Pending | Accepted by API; one or more containers not yet set up/started, including waiting for scheduling or image pulls. |
| Running | Pod assigned and containers created; at least one is running, starting or restarting. |
| Succeeded | All containers terminated successfully and will not restart. |
| Failed | All containers terminated and one or more failed, with no intended restart. |
| Unknown | Status could not be obtained, commonly due to communication issues. |

| Container state | Meaning |
|---|---|
| Waiting | Not currently running; may be preparing or encountering errors. |
| Running | Executing. |
| Terminated | Finished; see exit code and reason. |

Inspect a Pod with kubectl describe pod. Conditions such as PodScheduled, Initialized, ContainersReady and Ready help distinguish startup stages.

### Compare restart policies

| restartPolicy | Default behavior for regular containers |
|---|---|
| Always | Restart after exit, whether successful or failed (default Pod policy). |
| OnFailure | Restart on non-zero exit. |
| Never | Do not restart the terminated container. |

Kubernetes v1.35 also has more advanced feature-gated container-level restart behavior; this lab uses standard Pod policies. Native restartable-init sidecars have their own restartPolicy: Always.

Create successful and failed one-shot Pods:

```bash
kubectl run success-once --image=busybox:1.37 --restart=Never -n pods-lab --command -- sh -c 'echo success; exit 0'
kubectl run fail-once --image=busybox:1.37 --restart=Never -n pods-lab --command -- sh -c 'echo intentional-failure; exit 1'
kubectl get pods -n pods-lab
kubectl logs success-once -n pods-lab
kubectl logs fail-once -n pods-lab
kubectl describe pod fail-once -n pods-lab
```

Expected once finished: success-once displays Completed; fail-once displays Error or similar, with non-zero exit code. The latter has a Failed phase. Neither is restarted.

### Demonstrate an intentionally crashing container

```bash
kubectl run crash-demo --image=busybox:1.37 --restart=Always -n pods-lab --command -- sh -c 'echo "Intentional crash for training"; exit 1'
kubectl get pods -n pods-lab -w
```

Observe restart count increasing and eventually CrashLoopBackOff if the backoff applies. Press Ctrl+C. Then:

```bash
kubectl describe pod crash-demo -n pods-lab
kubectl logs crash-demo -n pods-lab
kubectl logs crash-demo -n pods-lab --previous
```

--previous shows logs of the preceding terminated container instance if available. It may fail if the first container has not yet terminated. CrashLoopBackOff is a backoff state following repeated container failures, not the underlying root cause.

Delete the intentionally failing Pod promptly:

```bash
kubectl delete pod crash-demo -n pods-lab
```

A container restart happens in an existing Pod. A Pod deletion removes its identity entirely. The Pod's restartPolicy does not guarantee a replacement Pod object after deletion or node loss.


## 11. Lab I — Pod networking and connectivity

### Different Pods have different network identities

```bash
kubectl get pods -n pods-lab -o wide
```

Find the actual IP of web-yaml. Replace WEB_POD_IP with that value:

```bash
kubectl exec -n pods-lab env-demo -- wget -T 3 -qO- http://WEB_POD_IP
```

Expected: Nginx HTML. This directly accesses a backend Pod through the Calico Pod network. Compare the NODE columns to see whether traffic went across workers or within the same worker. Successful same-node communication alone is not proof of cross-node communication.

Try localhost from env-demo:

```bash
kubectl exec -n pods-lab env-demo -- wget -T 3 -O- http://127.0.0.1:80
```

Expected: connection refused, because the sleeping BusyBox container has no local HTTP server. Localhost refers to its own Pod network namespace, not web-yaml or the EC2 host.

Pod IPs can change when Pods are replaced. Kubernetes Services provide stable addresses and service discovery for applications; a dedicated Services lab will cover that.

## 12. Lab J — Resource requests and limits

> **Related lab:** The full resource management and HPA exercises are in [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md).

### Why do we need them?

On a shared worker node, one misbehaving application could consume excessive CPU or memory. Resource requests help the scheduler place Pods; limits constrain usage according to runtime and kernel enforcement.

```bash
nano resource-pod.yaml
```

Paste:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
  namespace: pods-lab
spec:
  containers:
    - name: tools
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "250m"
          memory: "128Mi"
```

```bash
kubectl apply -f resource-pod.yaml
kubectl wait --for=condition=Ready pod/resource-demo -n pods-lab --timeout=180s
kubectl describe pod resource-demo -n pods-lab
kubectl describe node worker1
kubectl describe node worker2
```

Observe container Requests, Limits, QoS Class and assigned node. On node descriptions, compare Capacity, Allocatable and Allocated resources.

| Setting | Explanation |
|---|---|
| cpu: 100m request | 100 millicores = one tenth of one CPU. Scheduler considers this declared request. |
| cpu: 250m limit | A quarter of one CPU. CPU consumption is typically throttled when the quota is reached. |
| memory: 64Mi request | 64 mebibytes used for scheduling/accounting. |
| memory: 128Mi limit | Memory ceiling; exceeding it can cause OOM termination. |

Requests are scheduler accounting, not a guarantee of current utilization. Limits are enforced at runtime; a request is not a maximum.

### Quality of Service (QoS)

| Class | Typical criterion |
|---|---|
| Guaranteed | Every regular/init container has both CPU and memory requests and limits with equal request/limit values for each resource (standard container-level configuration). |
| Burstable | At least one request or limit exists, but Guaranteed conditions are not met. |
| BestEffort | No CPU/memory requests or limits for any container (assuming no defaulting by admission). |

resource-demo should normally be Burstable. QoS and resource usage influence eviction/OOM-related decisions; they do not replace scheduling constraints or priority.

### Optional: demonstrate an impossible resource request without consuming resources

```bash
nano pending-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pending
  namespace: pods-lab
spec:
  containers:
    - name: tools
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: "100"
          memory: "1Gi"
```

```bash
kubectl apply -f pending-pod.yaml
kubectl get pod resource-pending -n pods-lab
kubectl describe pod resource-pending -n pods-lab
```

Expected: Pending/FailedScheduling, because our small EC2 VMs do not have 100 available CPUs. It does not actually start or allocate 100 CPUs. If an admission policy rejects it at creation, observe the error instead.

Delete the test:

```bash
kubectl delete -f pending-pod.yaml
```

Do not attempt to overload or deliberately exhaust the worker nodes. kubectl top requires Metrics Server or another metrics API provider, which was not installed in [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md). Requests/limits are visible without Metrics Server.

## 13. Lab K — Multiple containers in a Pod

Create one Pod with two cooperating containers: a web server and a helper. They share a network namespace and a named emptyDir volume mounted in both containers.

```bash
nano multi-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-demo
  namespace: pods-lab
spec:
  containers:
    - name: web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: shared-content
          mountPath: /usr/share/nginx/html
          readOnly: true
    - name: helper
      image: busybox:1.37
      command: ["sleep", "3600"]
      volumeMounts:
        - name: shared-content
          mountPath: /shared
  volumes:
    - name: shared-content
      emptyDir: {}
```

```bash
kubectl apply -f multi-pod.yaml
kubectl wait --for=condition=Ready pod/multi-demo -n pods-lab --timeout=180s
kubectl get pod multi-demo -n pods-lab -o wide
kubectl describe pod multi-demo -n pods-lab
```

Expected: 2/2 ready, one Pod IP and one assigned node.

- containers has two entries. Both are co-located in the same Pod, but they have separate writable root filesystems.
- volumes defines a Pod-scoped emptyDir named shared-content. It starts empty and persists across container restarts while that Pod exists on the node.
- volumeMounts maps that volume into each container at the specified filesystem path.
- readOnly prevents the web container from writing through its mount. The helper can write.
- When the Pod is removed, its emptyDir data is lost. This is not durable storage or a PersistentVolume.

### Demonstrate shared storage and localhost

```bash
kubectl exec -n pods-lab multi-demo -c helper -- sh -c 'echo "<h1>Hello from two containers in one Pod</h1>" > /shared/index.html'
kubectl exec -n pods-lab multi-demo -c web -- cat /usr/share/nginx/html/index.html
kubectl exec -n pods-lab multi-demo -c helper -- wget -T 3 -qO- http://127.0.0.1:80
```

The helper writes the page, and Nginx reads the same data through its mount. The helper can access Nginx via localhost because they share the Pod network namespace.

```text
Pod multi-demo: one IP address
+----------------------------------------+
| Nginx web :80 <---- localhost ---- helper |
|   /usr/share/nginx/html        /shared |
|             \                    /     |
|               shared-content           |
|                   emptyDir             |
+----------------------------------------+
```

Try reading from each container and writing through the read-only web mount:

```bash
kubectl exec -n pods-lab multi-demo -c web -- sh -c 'echo forbidden > /usr/share/nginx/html/test.txt'
```

Expected: read-only filesystem error. The helper retains write access.

Read logs individually:

```bash
kubectl logs multi-demo -c web -n pods-lab --tail=5
kubectl logs multi-demo -c helper -n pods-lab
kubectl logs multi-demo -n pods-lab --all-containers=true --prefix=true --tail=5
```

The helper may have no logs because its main command sleeps. -c selects the container, not the Pod. --all-containers=true reads each regular container's available logs and --prefix identifies the source.

Real-world use cases: a web server with a content generator, application with a tightly coupled logging helper, or a proxy required for each application instance. Independent frontend/API/database components usually belong in separate Pods because they need separate lifecycle, scaling and failure handling.

## 14. Lab L — Init containers

An init container performs setup before regular application containers start. Regular init containers run in sequence and must complete successfully for the initialization to proceed.

Create a Pod whose init container prepares an HTML file:

```bash
nano init-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
  namespace: pods-lab
spec:
  initContainers:
    - name: prepare-content
      image: busybox:1.37
      command: ["sh", "-c"]
      args: ['echo "Preparing application"; sleep 10; echo "<h1>Page prepared by init container</h1>" > /work/index.html']
      volumeMounts:
        - name: website
          mountPath: /work
  containers:
    - name: web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: website
          mountPath: /usr/share/nginx/html
          readOnly: true
  volumes:
    - name: website
      emptyDir: {}
```

```bash
kubectl apply -f init-pod.yaml
kubectl get pod init-demo -n pods-lab -w
```

During initialization, you may see Init:0/1 or another initialization status. When it finishes, the web container starts. Press Ctrl+C and inspect:

```bash
kubectl describe pod init-demo -n pods-lab
kubectl logs init-demo -n pods-lab -c prepare-content
kubectl exec -n pods-lab init-demo -c web -- cat /usr/share/nginx/html/index.html
```

Expected: init container terminated with exit code 0, web container running, prepared page present. The 10-second sleep simply makes startup easier to observe. Real init containers can validate dependencies, prepare configuration or fetch artifacts, but should have bounded retry/time behavior.

### Optional: Kubernetes v1.35 native sidecars

A conventional sidecar can be a long-running regular container alongside the main app. Kubernetes also supports native restartable-init sidecars (stable since v1.33). An entry under initContainers with its own restartPolicy: Always starts in init order and stays active while regular containers run.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: native-sidecar-demo
  namespace: pods-lab
spec:
  initContainers:
    - name: helper
      image: busybox:1.37
      restartPolicy: Always
      command: ["sh", "-c", "echo helper-started; sleep 3600"]
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "echo app-started; sleep 3600"]
```

If practicing, save as native-sidecar.yaml in the lab folder, then:

```bash
kubectl apply -f native-sidecar.yaml
kubectl wait --for=condition=Ready pod/native-sidecar-demo -n pods-lab --timeout=180s
kubectl describe pod native-sidecar-demo -n pods-lab
kubectl logs native-sidecar-demo -n pods-lab -c helper
kubectl logs native-sidecar-demo -n pods-lab -c app
kubectl delete -f native-sidecar.yaml
```

Compare the running helper with the completed prepare-content init container. Native sidecars have distinct startup/shutdown semantics and can be useful for tightly coupled services. Not necessary for the simple multi-container lab.

## 15. Lab M — Health checks with readiness, liveness and startup probes

> **Related lab:** Readiness affects Service endpoints ([Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md)); failure investigation is in [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md).

A running process is not automatically ready or healthy. Kubernetes lets the kubelet test the application.

| Probe | Purpose | Failure effect |
|---|---|---|
| readinessProbe | Can the application accept traffic? | Container/Pod readiness becomes false; matching normal Service endpoints stop being eligible for regular traffic. Does not restart container by itself. |
| livenessProbe | Is the application alive and able to make progress? | Kubelet restarts the container when configured failures occur and the restart behavior permits. |
| startupProbe | Has a slow-starting application initialized? | While not successful, other probes are withheld; repeated startup failure causes container termination/restart behavior. |

Probes can use HTTP, TCP, exec commands and other supported types. Use meaningful application-specific checks instead of treating every probe as a simple process check.

### Demonstrate readiness and liveness independently

Create a BusyBox Pod with two marker files. The container creates markers on every start.

```bash
nano probe-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
  namespace: pods-lab
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "touch /tmp/ready /tmp/healthy; sleep 3600"]
      readinessProbe:
        exec:
          command: ["sh", "-c", "test -f /tmp/ready"]
        initialDelaySeconds: 2
        periodSeconds: 5
        failureThreshold: 1
      livenessProbe:
        exec:
          command: ["sh", "-c", "test -f /tmp/healthy"]
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 2
  restartPolicy: Always
```

```bash
kubectl apply -f probe-pod.yaml
kubectl wait --for=condition=Ready pod/probe-demo -n pods-lab --timeout=180s
kubectl get pod probe-demo -n pods-lab
```

- exec probes run a command inside the container; exit status 0 means success.
- initialDelaySeconds specifies the initial wait before probing.
- periodSeconds controls the probe interval.
- failureThreshold is the consecutive failed checks required to consider it failed.

First cause a readiness failure:

```bash
kubectl exec -n pods-lab probe-demo -- rm /tmp/ready
kubectl get pod probe-demo -n pods-lab -w
```

Wait for 0/1 READY while STATUS may remain Running. RESTARTS should not increase merely due to readiness failure. Press Ctrl+C, then restore readiness:

```bash
kubectl exec -n pods-lab probe-demo -- touch /tmp/ready
kubectl wait --for=condition=Ready pod/probe-demo -n pods-lab --timeout=60s
```

Now cause liveness failure:

```bash
kubectl exec -n pods-lab probe-demo -- rm /tmp/healthy
kubectl get pod probe-demo -n pods-lab -w
```

Observe restart count increase after failed probes and the Pod become ready again. The command recreates both markers when the new container starts. Press Ctrl+C and inspect events:

```bash
kubectl describe pod probe-demo -n pods-lab
```

Expected events may include Unhealthy and Killing. Event timing and text vary. The same Pod UID persists; only the container is restarted.

### Startup probe syntax (reference)

An app that takes time to initialize can use a startup probe, for example:

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 5
  failureThreshold: 30
```

This allows roughly 150 seconds of probe attempts before the failure threshold is reached, subject to scheduling, delays/timeouts and actual probe execution. The application must actually serve /healthz on port 8080. Do not paste this into the BusyBox demo, which does not run an HTTP server.

## 16. Lab N — Troubleshooting a Pod with an incorrect image

Create a harmless, deliberately wrong image tag:

```bash
kubectl run bad-image --image=busybox:cka-lab06-nonexistent-tag --restart=Never -n pods-lab
kubectl get pods -n pods-lab -w
```

Expected: ErrImagePull and then ImagePullBackOff, assuming the tag does not exist and registry access behaves normally. Stop watching with Ctrl+C.

```bash
kubectl describe pod bad-image -n pods-lab
kubectl get events -n pods-lab --sort-by=.metadata.creationTimestamp
```

Events should identify the pull failure. No application log may be available because the container never started. This distinguishes runtime image failure from an application crash.

Correct it by replacing this disposable Pod:

```bash
kubectl delete pod bad-image -n pods-lab
kubectl run fixed-image --image=busybox:1.37 --restart=Never -n pods-lab --command -- echo "Correct image"
kubectl get pods -n pods-lab
kubectl logs fixed-image -n pods-lab
```

If logs are not yet available, wait briefly for completion. The fixed one-shot Pod should complete successfully.

## 17. Troubleshooting checklist

| Symptom | First checks / likely cause |
|---|---|
| Pod not visible | Check namespace: kubectl get pods -A; confirm correct kubeconfig. |
| Pending without a node assignment | kubectl describe pod; scheduler events, resource requests and node constraints. |
| ContainerCreating | Check events, image pull, volume setup, CNI and runtime. |
| ErrImagePull / ImagePullBackOff | Wrong image/tag, registry credentials, DNS/network or registry limits. |
| CrashLoopBackOff | kubectl logs POD --previous, describe and exit reason; check application command or config. |
| Completed | One-shot Pod finished successfully; may be expected. |
| Error/Failed | Check terminated container reason and exit code. |
| OOMKilled | Inspect memory limits and application demand; avoid blindly increasing limits on a small worker. |
| Running but 0/1 READY | Inspect readiness probes and application readiness. |
| Repeated restart after probe failures | Describe events; check liveness/startup probe endpoint and timing. |
| exec reports container not found | Check Pod/container names and current running state; use -c for multi-container Pods. |
| Shell not found | Image may lack sh/bash or use a distroless design; don't assume all images have diagnostic tools. |
| Port-forward fails | Check Pod ready/running, target port, local port availability and API connection. |
| File not shared between containers | Check same volume name and mount paths. |
| Pod IP changed after recreation | Expected; use stable Service-based access for applications. |
| top fails | Metrics API provider is missing or unhealthy; kubectl describe still shows declared resources. |

Recommended first commands:

```bash
kubectl get pods -n pods-lab -o wide
kubectl describe pod POD_NAME -n pods-lab
kubectl logs POD_NAME -n pods-lab
kubectl get events -n pods-lab --sort-by=.metadata.creationTimestamp
```

POD_NAME is a placeholder. Use --previous if the target container has restarted and -c CONTAINER_NAME when the Pod contains multiple containers.

## 18. Cleanup

Before cleanup, inspect the resources created:

```bash
kubectl get pods -n pods-lab
kubectl get all -n pods-lab
```

The namespace is dedicated to this lab. If you have other resources in it or are sharing it, remove only the exact Pods you created rather than deleting the namespace. get all does not literally list all Kubernetes resource types.

Delete the dedicated test namespace only:

```bash
kubectl delete namespace pods-lab
kubectl get namespaces
kubectl get nodes
kubectl get pods -n kube-system
```

This removes the namespaced Pod objects and their ephemeral storage. It does not remove Kubernetes itself or the local images that the runtime has cached. Keep the YAML files in ~/cka-lab06 for reference. Keep your cluster running for the next CKA lab.

## 19. Independent participant assignment

1. Create your own namespace named pod-practice (use a unique assigned name if sharing a cluster).
2. Create an Nginx Pod using kubectl run, then inspect its assigned worker and IP.
3. Generate a YAML file with --dry-run=client -o yaml for a second Pod.
4. Add two labels, CPU and memory requests/limits, then apply.
5. Open a shell, list the web root and read the web page.
6. Forward local port 8090 to the Pod's port 80 and test with curl.
7. Create a BusyBox Pod that prints a message and completes without restarting.
8. Create a two-container Pod that writes a shared file and reads it from another container.
9. Use -c to read logs from the specified container.
10. Demonstrate an incorrect image tag; identify its root cause using describe.
11. Delete a bare Pod and observe that Kubernetes does not recreate it automatically.
12. Clean up only your practice namespace.

### Instructor solution outline

```bash
kubectl create namespace pod-practice
kubectl run practice-web --image=nginx:alpine --port=80 -n pod-practice
kubectl get pod practice-web -n pod-practice -o wide
kubectl run practice-yaml --image=nginx:alpine -n pod-practice --dry-run=client -o yaml > practice-pod.yaml
```

Edit practice-pod.yaml with labels and resources based on Lab D and Lab J, apply it with kubectl apply -n pod-practice -f practice-pod.yaml, and use exec/logs. For port-forward:

```bash
kubectl port-forward -n pod-practice pod/practice-web 8090:80
```

In another terminal, curl http://127.0.0.1:8090; Ctrl+C in the first terminal ends forwarding.

Reuse the multi-container YAML from Lab K with a unique Pod name and namespace. Use Lab N to diagnose the wrong tag. Verify the bare Pod does not come back after deletion, then delete only pod-practice.

## 20. Command cheat sheet

| Command | What it does |
|---|---|
| kubectl run NAME --image=IMAGE -n NS | Create a Pod imperatively. |
| kubectl get pods -n NS -o wide | List Pods, IPs and nodes. |
| kubectl get pods -n NS -w | Watch Pod state. |
| kubectl describe pod NAME -n NS | Detailed status, spec summary and events. |
| kubectl get pod NAME -n NS -o yaml | View API object in YAML. |
| kubectl apply -f pod.yaml | Create/update supported fields from desired YAML. |
| kubectl run NAME --image=IMAGE --dry-run=client -o yaml | Generate imperative manifest without creating it. |
| kubectl explain pod.spec.containers | Explore the API schema. |
| kubectl logs NAME -n NS | Read logs. |
| kubectl logs NAME -n NS --previous | Read previous terminated container's logs. |
| kubectl logs NAME -c CONTAINER -n NS | Read logs for a chosen container. |
| kubectl exec -it -n NS NAME -- sh | Open an additional shell in the selected default container. |
| kubectl exec -n NS NAME -c CONTAINER -- COMMAND | Execute a command in a specified container. |
| kubectl port-forward -n NS pod/NAME 8080:80 | Temporary local forwarding. |
| kubectl label pod NAME app=web -n NS | Assign label metadata. |
| kubectl get pods -n NS -l app=web | Filter by label. |
| kubectl annotate pod NAME note=training -n NS | Add descriptive metadata. |
| kubectl wait --for=condition=Ready pod/NAME -n NS --timeout=180s | Wait for readiness. |
| kubectl delete pod NAME -n NS | Delete a Pod object. |

Replace NAME, NS, IMAGE and CONTAINER with actual values.

## 21. Knowledge check

1. Why does Kubernetes use Pods rather than scheduling individual containers?
2. Can two containers in the same Pod run on different workers?
3. What does containerPort do? Does it make the application public?
4. What is the difference between imperative and declarative commands?
5. What is the purpose of --dry-run=client -o yaml?
6. What does -- mean in kubectl exec?
7. If an exec shell exits, does the main application stop?
8. How are labels different from annotations?
9. What is the difference between Always, OnFailure and Never restart policies?
10. Why does deleting a bare Pod not recreate it automatically?
11. Why may a recreated Pod have a different IP and UID?
12. How is an ordinary init container different from a regular app container?
13. How do two containers in one Pod communicate through localhost?
14. What is the difference between a request and a limit?
15. Why can a Running Pod be NotReady?
16. Which probe causes restarts, and which affects traffic readiness?
17. What is the difference between CrashLoopBackOff and ImagePullBackOff?
18. What is the difference between an emptyDir and permanent storage?

### Answers

1. Pods group tightly coupled containers with a shared scheduling and network identity.
2. No, the Pod and its containers are co-located.
3. It documents a container port; no automatic host/public exposure.
4. Imperative specifies an action; declarative expresses desired state in a manifest.
5. Generate YAML without persisting the object.
6. Separate kubectl flags from the container command.
7. Normally no; exec starts a separate process.
8. Labels support selection; annotations store other metadata.
9. Restart after any exit, only failed exit, or never, respectively.
10. No workload controller owns that bare Pod.
11. It is a new object with a new sandbox/network assignment.
12. Ordinary init containers must finish before regular app containers start.
13. They share the Pod network namespace.
14. Requests inform placement/accounting; limits constrain usage.
15. The readiness condition can be false while the process is still running.
16. Liveness failures trigger restart behavior; readiness determines readiness for normal Service traffic.
17. Repeated process exits versus inability to retrieve an image.
18. emptyDir lives with a particular Pod; durable storage requires a suitable persistent backing mechanism.

## References

Official Kubernetes v1.35 documentation:
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_run/
- https://v1-35.docs.kubernetes.io/docs/reference/kubectl/quick-reference/
- https://v1-35.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/init-containers/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/
- https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/

