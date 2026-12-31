# Lab 05 — Exploring Kubernetes Architecture through kube-system

**Level:** Beginner to intermediate (CKA)  
**Environment:** Kubernetes v1.35 kubeadm cluster on Ubuntu 24.04, one master and two workers, containerd, Calico (manifest installation)  
**Objective:** Identify the actual Kubernetes components running in the cluster, understand their responsibilities, observe where they run, and follow how a Pod is created, scheduled, networked and maintained.

Unlike the previous lab, we will not install anything or reconfigure the cluster. We will inspect the running system components and create a small disposable application to observe their behavior.

Commands are intentionally simple. Run kubectl commands on the master using the configured ubuntu user's kubeconfig. Commands marked "on a worker" are host-shell commands over SSH. Pod names and output examples are illustrative.

**Safety:** Do not delete, modify, scale or restart anything in kube-system, change control-plane manifest files, or alter etcd data during this exercise. Only the objects in the separate architecture-demo namespace are modified.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working three-node cluster and kubeconfig.

**Related topics / optional prerequisites:**

- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod lifecycle.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Controller reconciliation.
- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Scheduler placement and DaemonSets.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Service forwarding.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS.
- [Lab 24 - Advanced architecture and high availability](Lab_24_Advanced_Architecture_and_High_Availability.md) — Control-plane HA.
- [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) — etcd backup.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Component diagnostics.

[Back to the lab library](../README.md)

## 1. Our existing cluster

```text
                         kubectl (administrator)
                                  |
                           Kubernetes API
                                  |
             +--------------------+---------------------+
             | MASTER: control-plane node               |
             | kube-apiserver <-------> etcd            |
             | kube-scheduler                            |
             | kube-controller-manager                   |
             | kubelet + containerd                      |
             | kube-proxy + calico-node                  |
             +--------------------+---------------------+
                    |                         |
            +-------v--------+       +--------v-------+
            | WORKER 1       |       | WORKER 2       |
            | kubelet        |       | kubelet        |
            | containerd     |       | containerd     |
            | kube-proxy     |       | kube-proxy     |
            | calico-node    |       | calico-node    |
            | workload Pods  |       | workload Pods  |
            +----------------+       +----------------+

    CoreDNS and Calico controllers run as scheduled system workloads.
```

The control plane makes cluster-wide decisions. The worker nodes provide compute for workloads. In our cluster, the master also runs kubelet and containerd, because it hosts system Pods. It is normally tainted so ordinary application Pods are scheduled on the workers.

A single-control-plane training cluster is not highly available. In production, multiple control-plane nodes, resilient etcd and a stable API endpoint are common.

## 2. Lab A — Verify the cluster and discover kube-system

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods
kubectl get pods -n kube-system
kubectl get pods -n kube-system -o wide
```

| Command / option | Explanation |
|---|---|
| kubectl get nodes | Lists registered nodes and their readiness. |
| -o wide | Shows additional columns, such as node IPs, runtime version or Pod placement. |
| kubectl get namespaces | Lists logical partitions of Kubernetes namespaced resources. |
| kubectl get pods | Lists Pods in the current namespace, normally default in our lab. |
| -n kube-system | Selects the system namespace, where kubeadm and Calico install many cluster components. |
| kubectl get pods -A | Lists Pods across all namespaces; -A means all namespaces. |

Common built-in namespaces:

| Namespace | Purpose |
|---|---|
| default | Default location for ordinary namespaced objects unless another namespace is selected. |
| kube-system | Cluster system components/add-ons in this setup. |
| kube-public | Publicly readable information in many configurations; do not store secrets there. |
| kube-node-lease | Node Lease objects used for heartbeat tracking. |

Not every Kubernetes object is namespaced. Nodes, PersistentVolumes and many cluster-wide resources are not attached to a namespace.

### Read the Pod output

Illustrative healthy output for three nodes:

```text
NAME                                 READY   STATUS    RESTARTS   NODE
etcd-master                          1/1     Running   0          master
kube-apiserver-master                1/1     Running   0          master
kube-controller-manager-master       1/1     Running   0          master
kube-scheduler-master                1/1     Running   0          master
kube-proxy-ab123                     1/1     Running   0          master
kube-proxy-cd456                     1/1     Running   0          worker1
kube-proxy-ef789                     1/1     Running   0          worker2
coredns-xxxx-yyyy                    1/1     Running   0          worker1
coredns-xxxx-zzzz                    1/1     Running   0          worker2
calico-node-aaa11                    1/1     Running   0          master
calico-node-bbb22                    1/1     Running   0          worker1
calico-node-ccc33                    1/1     Running   0          worker2
calico-kube-controllers-xxxxx-yyyy   1/1     Running   0          worker1
```

This simplified output omits AGE, IP and other columns. Names, exact placement, counts and restart numbers will differ. CoreDNS or Calico controllers may share the same worker, and extra add-ons may be present. Count your actual Pods rather than memorizing 13 as a universal number.

- READY: number of ready containers versus total regular containers in the Pod.
- STATUS: displayed lifecycle/readiness-related summary; Running does not guarantee the application is ready.
- RESTARTS: container restart count and recent restart information.
- AGE: time since the Pod object was created.
- IP: Pod IP; host-networked components may show the node IP.
- NODE: node where the Pod is placed.

## 3. Lab B — Group the system components by how they are managed

```bash
kubectl get deployments -n kube-system
kubectl get replicasets -n kube-system
kubectl get daemonsets -n kube-system
sudo ls -l /etc/kubernetes/manifests
```

| Workload type | Typical components in our cluster | What manages them? |
|---|---|---|
| Static Pods | kube-apiserver, etcd, kube-scheduler, kube-controller-manager | Kubelet reading local YAML files on master. |
| DaemonSets | kube-proxy, calico-node | Kubernetes controllers place a Pod on every eligible node. |
| Deployments | coredns, calico-kube-controllers | Deployment controller manages ReplicaSets, which manage Pods. |
| Linux system services | kubelet, containerd, Docker (master only) | systemd on each host; not regular Kubernetes Pods. |

Why different types?

- Static Pods can bootstrap a control plane before the API server and scheduler are running.
- Node-level networking must be available on every node, so DaemonSets are appropriate.
- DNS and Calico controllers are replicated or centrally scheduled services, so Deployments suit them.
- The kubelet and runtime must exist before the first container starts; they cannot depend on the cluster's own scheduling.

Explore the static manifest directory on the master:

```bash
sudo ls /etc/kubernetes/manifests
```

Expected in a standard kubeadm cluster with local etcd:

```text
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

View the beginning of one manifest:

```bash
sudo head -n 45 /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep staticPodPath /var/lib/kubelet/config.yaml
```

The YAML manifests describe the containers, arguments, mounts and other configuration. staticPodPath identifies the directory watched by kubelet. The kubelet creates corresponding mirror Pods on the API server, making these static Pods visible through kubectl.

Observe a mirror Pod:

```bash
kubectl describe pod kube-apiserver-master -n kube-system
```

Look for annotations such as kubernetes.io/config.mirror and the node/name information. If your master uses a different node name, copy the actual Pod name from kubectl get pods -n kube-system.

Do not edit or even create backup files inside the manifests directory during this lab: kubelet may interpret additional files as configuration.

## 4. Lab C — kube-apiserver: entry point of the cluster

### What does it do?

The API server exposes the Kubernetes HTTP API. kubectl, controllers, scheduler, kubelet and other authorized components interact through this interface.

For example, when an administrator creates a Deployment:

1. kubectl submits an API request.
2. The API server authenticates and authorizes the request.
3. Admission processing and validation take place.
4. The accepted object is stored through the backing datastore, and relevant watchers observe the change.

The API server does not itself choose the worker or start the application process.

```text
kubectl ---> kube-apiserver ---> etcd
                 ^
                 |
       Scheduler, controllers, kubelets
```

### Observe the running API server

```bash
kubectl cluster-info
kubectl get pod kube-apiserver-master -n kube-system -o wide
kubectl describe pod kube-apiserver-master -n kube-system
kubectl logs kube-apiserver-master -n kube-system --tail=15
```

- cluster-info displays cluster control-plane endpoint information.
- describe expands container image, arguments, status, mount details and events.
- logs --tail=15 returns the last 15 lines, if available. System components may be quiet in a healthy cluster.

Check API discovery and health:

```bash
kubectl api-resources
kubectl get --raw='/readyz?verbose'
```

api-resources shows kinds/resources supported by the server, their short names, API versions and namespace scope. get --raw makes a direct API request; readyz reports whether the API server is ready to serve traffic, commonly listing checks including etcd readiness.

Look at listening ports on MASTER:

```bash
sudo ss -lntp | grep 6443
```

This checks which process is listening on TCP port 6443, the usual kubeadm API server port. Closed public access does not prevent private node communication.

**Real-world issue:** If API server access fails, kubectl and control-plane reconciliation are affected. Existing containers may continue running when their node/runtime survives; the cluster cannot reliably accept or coordinate new changes until recovered.

## 5. Lab D — etcd: the cluster's persistent state

> **Related lab:** Snapshot and recovery exercises are in [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md); no recovery action is needed now.

etcd is a strongly consistent key-value datastore. Kubernetes uses it to store cluster API state: Deployments, Pods, Services, ConfigMaps, Secrets, and other objects. This is not the storage location for your application's database records, logs or container image data.

Example: when a Deployment says replicas: 3, that desired state is stored through the Kubernetes API. Controllers use the API to reconcile toward three replicas.

```bash
kubectl get pod etcd-master -n kube-system -o wide
kubectl describe pod etcd-master -n kube-system
kubectl logs etcd-master -n kube-system --tail=15
sudo grep -nE 'data-dir|listen-client-urls|advertise-client-urls' /etc/kubernetes/manifests/etcd.yaml
```

The grep command locates etcd storage and endpoint arguments in the kubeadm manifest. A default stacked etcd uses a host-backed data directory such as /var/lib/etcd, commonly serving local API-server communication on TCP 2379. Peer communication commonly uses TCP 2380.

Optional instructor-only diagnostic (no data dumps):

```bash
kubectl exec -n kube-system etcd-master -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint status --write-out=table
```

This queries endpoint status using standard kubeadm local etcd TLS paths (verify paths in your manifest first). It needs authorized admin access, etcdctl in the image, and appropriate certificates. It should display endpoint ID, version, database size, leadership and Raft status. If unavailable, skip it; the API readiness check is sufficient for this lab.

Do not list raw keys/values, write directly to etcd, expose its port, or copy private keys. Direct writes bypass Kubernetes API protections. etcd snapshots and disaster recovery will be covered in a separate CKA lab.

**Real-world issue:** If etcd is unavailable, writes and many reads fail; losing etcd data without backup can mean losing the cluster's API state. Our single-member etcd lab has no redundancy.

## 6. Lab E — kube-scheduler: select a node

> **Related lab:** For placement rules and FailedScheduling, see [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md).

The scheduler observes Pods that do not yet have an assigned node. It filters eligible nodes, considers scheduling constraints and resource requests, scores suitable nodes, and records a binding through the API server.

Examples of scheduling considerations:

- Pod resource requests vs available node allocatable resources.
- Node labels and selectors, affinity/anti-affinity.
- Taints and tolerations.
- Volume-related constraints and other scheduling plugins.

The scheduler normally does not choose based on current live CPU percentage alone. It does not pull images or directly start application containers.

```bash
kubectl get pod kube-scheduler-master -n kube-system
kubectl describe pod kube-scheduler-master -n kube-system
kubectl logs kube-scheduler-master -n kube-system --tail=15
kubectl get nodes --show-labels
kubectl describe node master
```

In the master description, look for Taints. A kubeadm control plane normally has a NoSchedule taint (node-role.kubernetes.io/control-plane) that prevents ordinary Pods lacking a matching toleration from being scheduled there. Keep it in place.

### See an actual scheduling decision

Create an isolated namespace:

```bash
kubectl create namespace architecture-demo
kubectl run scheduler-demo --image=nginx:alpine -n architecture-demo
kubectl get pods -n architecture-demo -o wide
kubectl describe pod scheduler-demo -n architecture-demo
```

The Pod may pass through Pending/ContainerCreating before Running.

Find an Events entry similar to:

```text
Normal  Scheduled  default-scheduler  Successfully assigned architecture-demo/scheduler-demo to worker1
```

The actual worker may be worker2. The scheduler made the decision; the kubelet on the chosen worker subsequently runs the Pod.

### Optional: demonstrate why a Pod can remain Pending

```bash
kubectl run pending-demo --image=nginx:alpine -n architecture-demo --overrides='{"spec":{"nodeSelector":{"lab-demo":"no-such-node"}}}'
kubectl get pods -n architecture-demo
kubectl describe pod pending-demo -n architecture-demo
```

Here nodeSelector requires a label that our nodes should not have. Expected: Pending with FailedScheduling events. Confirm that lab-demo=no-such-node is not assigned to any node before running this example. No cluster/node settings are changed.

Delete only the deliberately unschedulable demo Pod:

```bash
kubectl delete pod pending-demo -n architecture-demo
```

**Real-world issue:** If the scheduler is down, newly created unscheduled Pods normally remain Pending; already assigned running Pods are not automatically stopped.

## 7. Lab F — kube-controller-manager: desired state and reconciliation

The controller manager runs many controllers that continuously watch the API and make changes toward desired state.

Examples:

| Controller | Role |
|---|---|
| Deployment controller | Manages ReplicaSets and rollout progression. |
| ReplicaSet controller | Ensures the desired number of matching Pods exists. |
| Node controller | Tracks node health and responds to unavailable nodes. |
| Job controller | Tracks and manages finite batch work. |
| EndpointSlice controller | Maintains backend endpoint information for Services. |

Controllers make API changes; kubelet and runtime perform the actual local container operations.

```bash
kubectl get pod kube-controller-manager-master -n kube-system
kubectl describe pod kube-controller-manager-master -n kube-system
kubectl logs kube-controller-manager-master -n kube-system --tail=15
```

### Demonstrate automatic reconciliation

```bash
kubectl create deployment architecture-web --image=nginx:alpine --replicas=2 -n architecture-demo
kubectl rollout status deployment/architecture-web -n architecture-demo --timeout=180s
kubectl get deployments -n architecture-demo
kubectl get replicasets -n architecture-demo
kubectl get pods -n architecture-demo -o wide
```

The relationship:

```text
Deployment architecture-web (replicas = 2)
                |
           ReplicaSet
            /      \
          Pod      Pod
```

Select one architecture-web Pod name from the output and REPLACE DEMO_POD_NAME with it. Do not select any kube-system Pod.

```bash
kubectl delete pod DEMO_POD_NAME -n architecture-demo
kubectl get pods -n architecture-demo -w
```

Observe a replacement Pod with a different generated name. Press Ctrl+C to stop watching.

Who did what?

1. API server accepts the deletion request and updates cluster state.
2. ReplicaSet controller observes that fewer than two matching Pods exist.
3. Controller creates a replacement Pod through the API server.
4. Scheduler assigns a node.
5. Kubelet starts it with containerd.

Scale the Deployment:

```bash
kubectl scale deployment architecture-web --replicas=3 -n architecture-demo
kubectl rollout status deployment/architecture-web -n architecture-demo --timeout=180s
kubectl get pods -n architecture-demo -o wide
```

There should now be three architecture-web Pods plus the separate scheduler-demo Pod. The scale command changes desired state; the controllers reconcile actual state. If resource quotas or available capacity prevent scheduling, inspect events instead of ignoring them.

**Real-world issue:** Without controllers, missing replicas may not be recreated, rollouts may not advance, and endpoint updates can lag. This is different from kubelet restarting a failed container within its own existing Pod.

## 8. Lab G — kubelet and containerd: execute workload on nodes

Neither is normally listed in kube-system as a separate Pod.

- kubelet watches the node's assigned Pod specifications, reports node/Pod status, manages Pod lifecycle and requests operations via CRI.
- containerd implements CRI runtime operations, pulls images, manages Pod sandboxes and uses an OCI runtime (such as runc) to start containers.
- CNI configures Pod network connectivity during sandbox setup.
- Docker Engine remains on the master from Docker labs, but kubelet uses the containerd socket.

On MASTER:

```bash
kubectl get pods -n architecture-demo -o wide
kubectl get nodes -o wide
```

Select the worker on which scheduler-demo is running. SSH into that worker.

**On the chosen worker:**

```bash
hostname
sudo systemctl status kubelet --no-pager
sudo systemctl status containerd --no-pager
ps -ef | grep kubelet
ps -ef | grep containerd
sudo crictl pods
sudo crictl ps
sudo crictl images
```

| Command | What you observe |
|---|---|
| systemctl status | Kubelet/containerd are host services; status shows whether they are active. |
| ps -ef | Host Linux processes (grep may also match itself). |
| crictl pods | Local runtime Pod sandboxes. |
| crictl ps | Local running application/system containers managed through CRI. |
| crictl images | Local CRI image store. |

Find scheduler-demo in crictl pods. Find the corresponding nginx container in crictl ps. The default crictl output contains the Pod sandbox ID, allowing you to associate container and Pod.

If available, inspect a specific Pod sandbox: replace POD_SANDBOX_ID with the value from crictl pods.

```bash
sudo crictl inspectp POD_SANDBOX_ID
```

Check the metadata, state and network IP. Compare this IP with kubectl get pods -o wide on master. You can also list images to see the pause infrastructure image used by the runtime.

Do not use crictl to remove Kubernetes containers or sandboxes during this lab; it bypasses normal API-driven administration.

### Examine kubelet configuration on the worker

```bash
sudo grep -nE 'cgroupDriver|staticPodPath|clusterDNS' /var/lib/kubelet/config.yaml
sudo journalctl -u kubelet -n 20 --no-pager
```

This shows configuration keys and recent service logs. Some fields (such as list values for clusterDNS) appear on subsequent lines.

**Back on MASTER:** compare node names and status:

```bash
kubectl get nodes
kubectl get leases -n kube-node-lease
```

A node Lease is a heartbeat-related Kubernetes resource. kubelet reports node status and renews the lease. Do not modify leases by hand.

**Real-world issue:** A node with an unhealthy kubelet or container runtime may fail readiness and be unable to start assigned Pods. Workload controllers and node handling determine what replacement/recovery happens.

## 9. Lab H — kube-proxy: Kubernetes Service traffic

> **Related lab:** This is a simple demonstration; [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) explains Service types and EndpointSlices.

kube-proxy runs on each eligible node in the default kubeadm configuration. It observes Services and EndpointSlices and configures the host networking data plane so traffic sent to Service addresses can reach eligible backends.

It is not the Pod CNI. Calico implements Pod connectivity; kube-proxy provides Service forwarding behavior in our standard cluster. Some alternate networking implementations replace kube-proxy entirely.

```bash
kubectl get daemonset kube-proxy -n kube-system
kubectl get pods -n kube-system -l k8s-app=kube-proxy -o wide
kubectl describe daemonset kube-proxy -n kube-system
kubectl get configmap kube-proxy -n kube-system -o yaml
kubectl logs daemonset/kube-proxy -n kube-system --tail=15
```

- DaemonSet output generally shows DESIRED and READY equal to three in this cluster.
- -l selects Pods by label, in this case kube-proxy's conventional kubeadm label.
- ConfigMap contains configuration, including the proxy mode. An empty mode may indicate a default; check logs to confirm the active mode rather than assuming.
- logs on a DaemonSet selects one Pod in this basic example.

### Create a Service for the test Deployment

```bash
kubectl expose deployment architecture-web --port=80 --target-port=80 --name=architecture-service -n architecture-demo
kubectl get svc -n architecture-demo
kubectl get endpointslices -n architecture-demo
kubectl get pods -n architecture-demo -o wide
```

A ClusterIP Service is a stable internal address. Its selector matches the Deployment's Pods and EndpointSlices store backend addresses. Service port 80 forwards to application port 80. There is no public EC2 exposure.

```text
Client Pod ---> Service ClusterIP:80
                          |
                 service forwarding rules
                     /    |    \
                   Pod   Pod   Pod
```

Create a client:

```bash
kubectl run architecture-client --image=busybox:1.37 --restart=Never -n architecture-demo --command -- sleep 3600
kubectl wait --for=condition=Ready pod/architecture-client -n architecture-demo --timeout=180s
```

Copy the architecture-service CLUSTER-IP from the earlier output, then replace SERVICE_IP:

```bash
kubectl exec -n architecture-demo architecture-client -- wget -T 3 -qO- http://SERVICE_IP
```

Expected: Nginx welcome-page HTML. This verifies internal Service access through its IP without needing DNS.

Scale the Deployment back to two replicas, then inspect endpoints:

```bash
kubectl scale deployment architecture-web --replicas=2 -n architecture-demo
kubectl rollout status deployment/architecture-web -n architecture-demo --timeout=180s
kubectl get endpointslices -n architecture-demo -o wide
```

EndpointSlices reflect the current backends. Updates may take a short time; terminating endpoints may briefly be visible. The Service IP remains stable while the backends change.

**Real-world issue:** Pod IP communication can sometimes work even when Service forwarding is broken. Testing Pod IP and Service IP separately is useful when diagnosing kube-proxy or alternate Service data-plane issues.


## 10. Lab I — CoreDNS: Kubernetes service discovery

> **Related lab:** For full lookup and Corefile exercises see [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md).

Pod IPs can change whenever workload Pods are replaced. DNS lets clients use stable Service names instead of hardcoded backend IPs.

CoreDNS watches Kubernetes resources and provides DNS answers for cluster services. In a typical kubeadm installation, the CoreDNS Deployment is accessible through a Service named kube-dns.

```bash
kubectl get deployment coredns -n kube-system
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get service kube-dns -n kube-system
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
kubectl get configmap coredns -n kube-system -o yaml
kubectl logs deployment/coredns -n kube-system --tail=15
```

What to look for:

- CoreDNS Deployment normally has two replicas; actual placement depends on scheduler and available nodes.
- kube-dns Service normally exposes DNS on UDP and TCP port 53; it has a stable ClusterIP.
- EndpointSlices point to CoreDNS Pod IPs.
- The ConfigMap includes the Corefile, which describes DNS zones and forwarding behavior. The usual Kubernetes domain in kubeadm is cluster.local.
- CoreDNS does not necessarily log each query with its default configuration. An empty/recently quiet log is not proof DNS is broken.

### Test DNS from our existing demo client

```bash
kubectl exec -n architecture-demo architecture-client -- cat /etc/resolv.conf
kubectl exec -n architecture-demo architecture-client -- nslookup architecture-service
kubectl exec -n architecture-demo architecture-client -- nslookup architecture-service.architecture-demo.svc.cluster.local
kubectl exec -n architecture-demo architecture-client -- wget -T 3 -qO- http://architecture-service
```

In /etc/resolv.conf, the nameserver should normally point to kube-dns's Service IP; the search domains allow short Service names to resolve within the client Pod's namespace. The usual cluster.local domain is assumed above; use your actual configured domain if different.

Expected: nslookup returns the architecture-service ClusterIP and wget returns Nginx HTML. Compare that address to kubectl get svc -n architecture-demo.

```text
Client Pod asks for architecture-service
              |
              v
        kube-dns Service:53
              |
              v
        CoreDNS Pod answers with Service IP
              |
              v
 Client sends HTTP to Service IP; service forwarding sends it to Nginx
```

CoreDNS resolves names; it does not carry normal application HTTP traffic. kube-proxy (or an alternate Service data plane) handles Service forwarding, and Calico provides Pod networking.

Optional cross-namespace lookup:

```bash
kubectl exec -n architecture-demo architecture-client -- nslookup kubernetes.default.svc.cluster.local
```

This resolves the built-in kubernetes Service in default, not a direct DNS record for each API-server container. The Service address and endpoints depend on cluster configuration.

**Real-world issue:** When HTTP works using a Service IP but fails using its DNS name, investigate DNS, CoreDNS health, kube-dns Service reachability and Pod DNS configuration. Do not immediately restart CoreDNS.

## 11. Lab J — Calico: Container Network Interface and Pod networking

> **Related lab:** Calico installation is in [Lab 04 - Kubeadm cluster setup](Lab_04_Kubernetes_v1.35_Cluster_Setup.md); enforce traffic policy in [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md).

[Lab 04](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) installed Calico using its Kubernetes manifest. Our manifest-based installation normally creates calico-node and calico-kube-controllers in kube-system. An operator-based installation may place these components in a different namespace or include additional components.

### calico-node (per-node DaemonSet)

```bash
kubectl get daemonset calico-node -n kube-system
kubectl get pods -n kube-system -l k8s-app=calico-node -o wide
kubectl describe daemonset calico-node -n kube-system
kubectl logs daemonset/calico-node -n kube-system -c calico-node --tail=15
```

Observe that every eligible Linux node, including master, has a calico-node Pod. Inspect the DaemonSet's containers and init containers.

The manifest's init containers install or configure networking dependencies on nodes. The long-running calico-node container runs Calico node-level logic. Calico components provide:

- CNI integration to configure Pod networking at sandbox creation.
- IP address management (IPAM) using configured IP pools.
- Traffic routing between Pods and nodes.
- NetworkPolicy enforcement through the configured data plane.
- Felix programs networking/policy behavior; BIRD is used for BGP routing where configured, and confd manages BIRD configuration.

The exact data-plane components and encapsulation depend on installation choices (IP-in-IP, VXLAN, BGP, eBPF, etc.). Do not assume all modes are active simultaneously.

### calico-kube-controllers (Deployment)

```bash
kubectl get deployment calico-kube-controllers -n kube-system
kubectl get pods -n kube-system -l k8s-app=calico-kube-controllers -o wide
kubectl describe deployment calico-kube-controllers -n kube-system
kubectl logs deployment/calico-kube-controllers -n kube-system --tail=15
```

These controllers observe Kubernetes objects and reconcile Calico-specific state, including node lifecycle and IPAM-related cleanup as configured. The node controller can clean up corresponding Calico resources when a Kubernetes node is removed.

calico-kube-controllers is not the same as kube-controller-manager. One manages Calico networking state; the other manages general Kubernetes controllers.

### Examine Pod networking

On MASTER:

```bash
kubectl get ippools.crd.projectcalico.org
kubectl get pods -n architecture-demo -o wide
kubectl get nodes -o wide
```

Compare node private IP addresses and Pod IP addresses. [Lab 04](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) used the Pod CIDR 192.168.0.0/16 (assuming no overlap). The IP pool should match the chosen configuration. Pod addresses should not be mistaken for EC2 node-private addresses.

On either WORKER:

```bash
ip addr
ip route
sudo ls -l /etc/cni/net.d/
sudo ls -l /opt/cni/bin/
```

- ip addr displays host interfaces, including any CNI-created interfaces (often cali-prefixed).
- ip route displays the node's routing table; calico-specific routes and tunnel devices vary with configuration.
- /etc/cni/net.d contains CNI configuration.
- /opt/cni/bin contains CNI plugin executables.
- Listing filenames is enough: some CNI configuration files can contain or reference sensitive credentials. Do not print or share token-bearing kubeconfigs.

### Test direct Pod-to-Pod connectivity

Back on MASTER:

```bash
kubectl get pods -n architecture-demo -o wide
```

Find the actual IP of an architecture-web Pod whose NODE differs from the architecture-client node, if available. Replace WEB_POD_IP with that address:

```bash
kubectl exec -n architecture-demo architecture-client -- wget -T 3 -qO- http://WEB_POD_IP
```

Expected: Nginx HTML. Unlike the ClusterIP test, this targets an individual Pod directly. If all existing demo Pods happen to be on the same worker, this demonstrates same-node connectivity only. [Lab 04](Lab_04_Kubernetes_v1.35_Cluster_Setup.md) already provided an explicit cross-worker smoke test; optionally repeat that test in its own namespace if you need guaranteed cross-node placement.

Compare three tests:

| Destination | Example from architecture-client | What it primarily tests |
|---|---|---|
| Pod IP | wget http://WEB_POD_IP | Application listening and Pod network connectivity. |
| Service IP | wget http://SERVICE_IP | Service routing plus Pod network connectivity. |
| Service DNS name | wget http://architecture-service | DNS resolution, Service routing and Pod networking together. |

**Real-world issue:** If direct HTTP to the backend Pod works on the same worker but fails across workers, inspect CNI/routes, Calico node health and cloud network/firewall configuration. If direct Pod traffic works but Service traffic fails, investigate the Service selector, EndpointSlices and Service data plane.

## 12. Lab K — Trace the complete lifecycle of an application Pod

We now connect all the components together. Use a fresh small Deployment in architecture-demo:

```bash
kubectl create deployment trace-demo --image=nginx:alpine -n architecture-demo
kubectl get deployment,replicaset,pod -n architecture-demo -o wide
kubectl rollout status deployment/trace-demo -n architecture-demo --timeout=180s
kubectl get events -n architecture-demo --sort-by=.metadata.creationTimestamp
```

Use the output to identify the generated trace-demo Pod. Copy its actual name into the following command:

```bash
kubectl describe pod TRACE_POD_NAME -n architecture-demo
```

Observe the events, for example:

```text
Scheduled   default-scheduler  Successfully assigned ... to worker2
Pulling     kubelet            Pulling image nginx:alpine
Pulled      kubelet            Successfully pulled image ...
Created     kubelet            Created container ...
Started     kubelet            Started container ...
```

The image may already be cached, so pulling events and messages can differ. Some runtime/CNI actions are not represented individually in normal Pod events. Events are temporary observations, not a full durable audit log.

### Step-by-step internal flow

| Step | Component | What happens |
|---|---|---|
| 1 | kubectl | Sends a request to the API server to create a Deployment. |
| 2 | kube-apiserver | Authenticates, authorizes, validates and persists the accepted object through etcd. |
| 3 | Deployment controller | Watches Deployment changes and creates/updates a ReplicaSet through the API server. |
| 4 | ReplicaSet controller | Creates the required Pod objects through the API server. |
| 5 | kube-scheduler | Notices an unassigned Pod, selects an eligible node and records its assignment through the API. |
| 6 | kubelet on selected node | Observes the assigned Pod and asks containerd through CRI to create the sandbox. |
| 7 | containerd + CNI/Calico | Set up the sandbox, networking and Pod IP, pull/prepare the application image and start the container. |
| 8 | kubelet | Monitors containers, checks health as configured and reports Pod status to the API. |
| 9 | EndpointSlice controller | If a matching Service exists, tracks eligible backend endpoint information. |
| 10 | kube-proxy / CoreDNS | Provide Service forwarding and DNS discovery when applicable. |

Not all the components call each other directly. Most control-plane coordination occurs through API objects and watch events.

```text
                 kubectl
                    |
             kube-apiserver <--> etcd
                 ^   ^    ^
                 |   |    |
     controllers |   |    | kubelet (node)
       desired   |   |    | assignment/status
         state   | scheduler
                 |   node selection
                          |
             kubelet ---> containerd ---> OCI runtime
                             |
                          CNI/Calico
                             |
                           Pod IP

  Service + EndpointSlices ---> kube-proxy (traffic forwarding)
  Service names --------------> CoreDNS (DNS resolution)
```

### Important distinction: restarting a container vs replacing a Pod

- If an application process exits and the restart policy allows it, kubelet can restart a container within the same Pod.
- If a Deployment-managed Pod object is deleted, the ReplicaSet controller creates another Pod; it gets a new identity and may be placed on a different node by the scheduler.
- A bare Pod such as scheduler-demo has no Deployment/ReplicaSet controller to recreate the deleted Pod object. Do not confuse container restartPolicy with replica reconciliation.

## 13. Expected architecture inventory

| Component | Scope in our lab | Manager | Primary responsibility |
|---|---|---|---|
| kube-apiserver | One master | Static Pod | Kubernetes API and cluster interactions |
| etcd | One master | Static Pod | Persistent API state |
| kube-scheduler | One master | Static Pod | Pod node assignment |
| kube-controller-manager | One master | Static Pod | Reconcile desired/actual state |
| kube-proxy | Typically all 3 nodes | DaemonSet | Service data plane |
| CoreDNS | Typically 2 replicas | Deployment | Service DNS |
| calico-node | Typically all 3 nodes | DaemonSet | Pod network connectivity and policy |
| calico-kube-controllers | Normally 1 replica | Deployment | Calico-specific reconciliation |
| kubelet | Each node | systemd service | Node and container lifecycle coordination |
| containerd | Each node | systemd service | CRI runtime and container execution |
| Docker Engine | Master only in our lab | systemd service | Separate Docker CLI workflow |

Do not expect additional optional components unless installed: metrics-server, Ingress controllers, monitoring agents, CSI drivers, cloud-controller-manager, etc. A self-managed kubeadm cluster is not automatically integrated with AWS cloud services simply because the VMs are on EC2.

## 14. Real-world troubleshooting practice (read-only diagnosis)

Use these checks to choose the correct component; do not induce outages by stopping system services or deleting system Pods.

| Symptom | What to examine first |
|---|---|
| All kubectl commands fail | API endpoint access, kubeconfig, kube-apiserver, local static runtime and etcd availability. |
| API readiness reports etcd failure | etcd Pod logs/state, storage, certificates, local endpoint connectivity. |
| New Pod Pending, no assigned node | kubectl describe pod; scheduler events, resource requests, taints, selectors. |
| Pod assigned but ContainerCreating | Kubelet, containerd, CNI setup, mounts and image downloads. |
| Pod in ImagePullBackOff | Pod events, image tag/registry credentials, runtime network connectivity. |
| Replicas missing after deleted Deployment Pod | Deployment/ReplicaSet status/events and controller manager; also check scheduling capacity. |
| Node NotReady | Node conditions, kubelet logs, runtime readiness, CNI, node Lease. |
| Pod IP requests fail across workers | Calico node status, IP pool, routes, AWS security-group rules and relevant encapsulation. |
| Pod IP reachable but Service IP fails | Service selector/port, EndpointSlices and kube-proxy/service data plane. |
| Service IP works but DNS name fails | CoreDNS, kube-dns Service, resolv.conf, DNS reachability and DNS configuration. |

Basic diagnostics:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get deployment,daemonset -n kube-system
kubectl get events -n kube-system --sort-by=.metadata.creationTimestamp
kubectl get --raw='/readyz?verbose'
```

On an affected node:

```bash
sudo systemctl status kubelet --no-pager
sudo systemctl status containerd --no-pager
sudo crictl info
sudo journalctl -u kubelet -n 30 --no-pager
```

Avoid deprecated kubectl get componentstatuses for modern cluster health assessments. kubectl top requires a metrics API provider such as Metrics Server, which was not installed in [Lab 04](Lab_04_Kubernetes_v1.35_Cluster_Setup.md). Docker top and docker ps do not reliably show Kubernetes CRI workloads.

## 15. Lab L — Cleanup only demonstration workloads

On MASTER:

```bash
kubectl get all -n architecture-demo
kubectl delete namespace architecture-demo
kubectl get namespaces
kubectl get nodes
kubectl get pods -n kube-system -o wide
```

Deleting a namespace removes the namespaced objects inside it. We created only disposable training resources in architecture-demo; ensure it contains no unrelated resources before removing it. Do not delete any system namespace. The Kubernetes cluster remains available for the next lab.

get all shows commonly used resource types, not literally every possible object in a namespace; use dedicated get commands when you need complete resource-specific information.

## 16. Independent participant assignment

Without referring to the preceding steps:

1. List every node and every Pod in kube-system with its node placement.
2. Distinguish static Pods, DaemonSets, Deployments and host services.
3. Locate the static Pod manifest directory and identify each of its four files.
4. Find the API server readiness result.
5. Identify the two worker nodes' container runtime version.
6. Create a temporary namespace and Deployment of two Nginx replicas. Inspect scheduling events.
7. Delete one of this Deployment's Pods and observe the replacement.
8. Create a ClusterIP Service and a BusyBox client.
9. Test the Service by IP address and by name.
10. Identify the Calico DaemonSet, IP pool and CoreDNS deployment.
11. Explain which cluster components were involved in steps 6–9.
12. Remove only your test namespace.

Instructor verification: reuse the commands in Labs E–J, with a participant-specific disposable namespace. Every application object and cleanup command should target that namespace.

## 17. Command cheat sheet

| Command | Purpose |
|---|---|
| kubectl get nodes -o wide | Node placement and runtime details. |
| kubectl get pods -n kube-system -o wide | List system Pods and where they run. |
| kubectl describe pod NAME -n kube-system | Detailed Pod state, configuration and events. |
| kubectl logs NAME -n kube-system --tail=20 | Recent logs for a system Pod. |
| kubectl get deployments -n kube-system | Discover replicated system deployments. |
| kubectl get daemonsets -n kube-system | Discover node-level agents. |
| sudo ls /etc/kubernetes/manifests | Discover control-plane static Pod manifests. |
| kubectl get --raw='/readyz?verbose' | API server readiness check. |
| sudo systemctl status kubelet | Host kubelet service state. |
| sudo systemctl status containerd | Host runtime service state. |
| sudo crictl pods | Local Pod sandboxes. |
| sudo crictl ps | Local CRI containers. |
| kubectl get svc -n NAMESPACE | See Service virtual addresses and ports. |
| kubectl get endpointslices -n NAMESPACE | See Service backend endpoint information. |
| kubectl get ippools.crd.projectcalico.org | Calico Pod IP pools. |
| kubectl get events -n NAMESPACE | Recent operational events in a namespace. |

NAME and NAMESPACE are placeholders.

## 18. Knowledge check

1. Why do we not see kubelet and containerd as kube-system Pods?
2. Why are the four initial control-plane components static Pods in kubeadm?
3. Which component receives requests from kubectl?
4. What information does etcd store?
5. Does kube-scheduler directly start containers?
6. Which component notices that a Deployment-managed Pod was deleted and causes replacement?
7. What differs between a container restart and a Pod replacement?
8. Why does kube-proxy run on each node in the default setup?
9. What role do EndpointSlices play?
10. What happens when the client can use a Service IP but not its name?
11. What is the difference between kube-proxy and Calico CNI?
12. What is the difference between calico-node and calico-kube-controllers?
13. Why should we not remove the control-plane taint for this exercise?
14. Why can Kubernetes workloads run on fresh workers without Docker Engine?
15. What would be affected if the API server became unavailable?

### Answers

1. They are prerequisite host services running under systemd.
2. Kubelet can start them directly from local manifests before the API/scheduler is available.
3. kube-apiserver.
4. Cluster API object state; not application database files or image contents.
5. No, it assigns a node; kubelet and runtime execute the containers.
6. ReplicaSet controller (the Deployment controller manages the ReplicaSet).
7. Kubelet can restart a container within an existing Pod; replacement creates a new Pod object and involves controllers/scheduling.
8. Service traffic needs forwarding behavior on eligible nodes.
9. They represent backend address, port and readiness information for Services.
10. Investigate DNS and Pod resolver configuration first.
11. kube-proxy implements Service forwarding; Calico CNI configures Pod connectivity and network policy.
12. Node agents handle node-level network behavior; controllers reconcile Calico networking state through the API.
13. It protects control-plane resources from ordinary application scheduling.
14. kubelet communicates directly with containerd over CRI.
15. API requests, new changes and coordinated reconciliation become unavailable or impaired; existing containers may continue running.

## References

Official Kubernetes v1.35 and Calico documentation:
- https://v1-35.docs.kubernetes.io/docs/concepts/architecture/
- https://v1-35.docs.kubernetes.io/docs/concepts/overview/components/
- https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/static-pod/
- https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/service/
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- https://docs.tigera.io/calico/latest/reference/architecture/overview
- https://docs.tigera.io/calico/latest/reference/configure-calico-node
- https://docs.tigera.io/calico/latest/reference/kube-controllers/configuration

