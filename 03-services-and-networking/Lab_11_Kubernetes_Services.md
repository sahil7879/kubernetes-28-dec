# Lab 11 — Working with Kubernetes Services

**Level:** Beginner to intermediate (CKA)  
**Environment:** Existing self-managed Kubernetes v1.35 kubeadm cluster on AWS EC2, Ubuntu 24.04, containerd, Calico  
**Nodes:** One control plane (t3.medium, 2 vCPU / 4 GiB RAM), two workers (t3.micro, 2 vCPU / 1 GiB RAM each)  
**Objective:** Understand stable application access, Service selectors, ports, EndpointSlices, service discovery, internal/external access, and all principal Service types.

This lab covers Services only. Ingress will have its own later lab ([Lab 15](Lab_15_Ingress_with_NGINX_and_Helm.md)). No additional cluster add-ons or cloud load-balancer controllers are installed. We use a single small Nginx Deployment (normally two replicas) and one lightweight BusyBox test Pod throughout, so the two t3.micro workers are not unnecessarily loaded.

The micro workers have less than kubeadm's recommended 2 GB RAM per node. If your existing cluster runs successfully, proceed; if nodes are NotReady, report MemoryPressure or fail to schedule, use one replica or ask the instructor to increase worker capacity. Do not remove the control-plane taint or ignore node resource failures just to complete a lab.

Run kubectl commands on the master as your configured ubuntu user, except where expressly indicated. Do not modify kube-system workloads.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Working Calico cluster.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod labels and selectors.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployments.

**Related topics / optional prerequisites:**

- [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS resolution.
- [Lab 13 - Network Policies](Lab_13_Kubernetes_Network_Policies.md) — NetworkPolicy.
- [Lab 15 - Ingress with NGINX and Helm](Lab_15_Ingress_with_NGINX_and_Helm.md) — Ingress.
- [Lab 16 - Gateway API](Lab_16_Gateway_API.md) — Gateway API.
- [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md) — Headless Services and StatefulSets.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Selector and port failures.

[Back to the lab library](../README.md)

## 1. Why do we need a Service?

From the last two labs, you know that Pods can be replaced by Deployments. A replacement normally has a new identity and may get a different IP address.

Suppose a frontend calls a backend API:

```text
Without Service:
Frontend ---> Pod IP 192.168.1.10
              Pod replaced -> a different IP
              Frontend still calls the old address

With Service:
Frontend ---> stable Service name / IP
                    |
          +---------+---------+
          |                   |
       Ready Pod A         Ready Pod B
```

A Kubernetes Service provides a stable access abstraction for a set of backends. The application can use the Service name instead of maintaining the changing Pod IP addresses itself. For a normal selector-based Service, Kubernetes tracks matching Pod endpoints and the service data plane forwards traffic to eligible backends.

A Service does not create or run Pods. The Deployment manages Pods; Service selects and provides access to them.

## 2. Service types and when to use them

| Type | What it provides | Typical use |
|---|---|---|
| ClusterIP | Stable internal virtual IP and DNS name. Default type. | Application-to-application communication inside a cluster. |
| NodePort | ClusterIP plus a port exposed on node IP addresses according to the Service data plane. | Direct node-based access, development, or an external load balancer's node targets. |
| LoadBalancer | Requests an external load balancer from a supported controller, usually in addition to ClusterIP and NodePort. | Expose an application via managed or otherwise supported external load balancing. |
| ExternalName | DNS alias (CNAME) to another DNS name; no proxy or ClusterIP. | Give clients a Kubernetes-style name for an existing named service. |
| Headless Service | A ClusterIP Service configured with clusterIP: None; no virtual IP load balancing. | Discover individual backend IPs directly. |

Headless is a variant of ClusterIP, not a fifth value of spec.type.

Our self-managed EC2 kubeadm cluster is not Amazon EKS. Launching EC2 VMs alone does not provide an external LoadBalancer controller. ClusterIP, NodePort and DNS-based exercises work without installing additional add-ons; LoadBalancer may show an external address of pending.

## 3. Understand port, targetPort and nodePort

```text
Node IP : 30080       Service ClusterIP : 8080        Pod IP : 80
     nodePort   --->          port          ------->  targetPort
```

| Field | Meaning |
|---|---|
| containerPort: 80 | Documents the port used by the application in the Pod. It does not expose a host port. |
| port: 8080 | Port clients use on the Service IP/name. |
| targetPort: 80 | Port on each selected backend. Can be a named container port instead of a number. |
| nodePort: 30080 | Port made available through node IP addresses for a NodePort Service. |

The application must actually listen on targetPort. A Service is not an application server.

Default NodePort range: 30000–32767 (unless the API server's range was customized).

## 4. Prepare the training environment

On master:

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl get svc -A
kubectl create namespace services-lab
mkdir -p ~/cka-lab11
cd ~/cka-lab11
```

Verify three nodes are Ready. Check CoreDNS, kube-proxy and Calico system Pods. If a previous lab's demo namespace still exists, clean up only your own previous training workloads before continuing.

For the worker memory check, SSH into each worker and run free -h. On master, kubectl describe node worker1 and worker2 (use actual names) shows node Conditions, Allocatable and allocated requests. This lab does not depend on a metrics add-on.

If sharing a cluster, use an instructor-assigned unique namespace instead of services-lab and replace it in every command and manifest. Fixed NodePort numbers must also be unique cluster-wide.

Do not change EC2 security groups yet; all internal exercises can run on existing private networking.

## 5. Lab A — Deploy a lightweight test application

Reuse the Deployment and Pod template knowledge from [Lab 07](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md). The application will return the hostname of the backend Pod rather than the default welcome page, letting us identify which replica served the request.

Create web-deployment.yaml:

```bash
nano web-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: services-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: svc-demo
  template:
    metadata:
      labels:
        app: svc-demo
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          command: ["sh", "-c"]
          args: ['hostname > /usr/share/nginx/html/index.html; exec nginx -g "daemon off;"']
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
          resources:
            requests:
              cpu: "25m"
              memory: "16Mi"
            limits:
              cpu: "150m"
              memory: "64Mi"
```

The Nginx Alpine image is used for small demos; the mutable tag is not a production version pin. The command writes each container's hostname to index.html and runs Nginx in the foreground. With the standard Pod hostname, the HTTP response is the Pod name.

- app: svc-demo is the label our Services will select.
- name: http gives the application port a symbolic name that a Service can reference.
- The readiness probe checks HTTP availability.
- The resources keep two Nginx replicas modest for this environment.

```bash
kubectl apply -f web-deployment.yaml
kubectl rollout status deployment/web -n services-lab --timeout=180s
kubectl get deploy,pods -n services-lab -o wide
kubectl get pods -n services-lab --show-labels
```

Expected: two ready Nginx Pods. The scheduler may put both on the same worker. If only one can fit, scale to one:

```bash
kubectl scale deployment web --replicas=1 -n services-lab
kubectl rollout status deployment/web -n services-lab --timeout=180s
```

Use the actual ready replica count in subsequent observations. Two are preferred only for the backend-distribution demonstration.

Create a small test client:

```bash
kubectl run svc-client --image=busybox:1.37 --restart=Never -n services-lab --command -- sleep 3600
kubectl wait --for=condition=Ready pod/svc-client -n services-lab --timeout=180s
```

BusyBox provides wget and nslookup. It will exit after an hour; if it does, delete that test Pod and rerun the command. All exercises reuse it rather than creating many new Pods.

### Access a Pod directly

Copy an actual web Pod IP from kubectl get pods -n services-lab -o wide. Replace WEB_POD_IP in the following command:

```bash
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://WEB_POD_IP
```

Expected: the backend Pod hostname. Direct Pod networking is possible, but the address can change after replacement.

## 6. Lab B — ClusterIP Service using imperative commands

```bash
kubectl expose deployment web --name=web-imperative --port=8081 --target-port=80 --type=ClusterIP -n services-lab
kubectl get services -n services-lab
kubectl get svc web-imperative -n services-lab -o wide
kubectl describe svc web-imperative -n services-lab
```

| Argument | Purpose |
|---|---|
| kubectl expose deployment web | Creates a Service for the Deployment's matching Pods. |
| --name=web-imperative | Sets Service name. |
| --port=8081 | Service port used by clients. |
| --target-port=80 | Application port inside the selected Pods. |
| --type=ClusterIP | Internal Service type. |
| -n services-lab | Selects our dedicated namespace. |

The selector is inferred from this Deployment's selector, app=svc-demo. Verify it in describe output; Deployment and Service are separate objects.

Test using Service name:

```bash
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-imperative:8081
```

Expected: hostname of one eligible backend.

Delete this demonstration Service only. The Deployment and Pods remain:

```bash
kubectl delete svc web-imperative -n services-lab
kubectl get pods -n services-lab
```

## 7. Lab C — ClusterIP Service using declarative YAML

Create clusterip.yaml:

```bash
nano clusterip.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-cluster
  namespace: services-lab
spec:
  type: ClusterIP
  selector:
    app: svc-demo
  ports:
    - name: web
      protocol: TCP
      port: 8080
      targetPort: http
```

| Field | Explanation |
|---|---|
| apiVersion: v1 | Services belong to the core API group. |
| kind: Service | Object kind. |
| type: ClusterIP | Internal virtual IP. This is the default type. |
| selector.app: svc-demo | Selects matching Pods in this namespace. |
| ports.name: web | Name of this Service port. |
| protocol: TCP | Nginx uses HTTP over TCP. |
| port: 8080 | Service port. |
| targetPort: http | Resolves the named container port http (80) in our web Pods. |

The Service port named web is not required to have the same name as the target port named http. If using a numeric targetPort instead, use 80. When omitted, targetPort normally defaults to the Service port; that would not suit our 8080-to-80 mapping.

```bash
kubectl apply --dry-run=server -f clusterip.yaml
kubectl apply -f clusterip.yaml
kubectl get svc web-cluster -n services-lab
kubectl describe svc web-cluster -n services-lab
```

Expected (illustrative):

```text
NAME          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
web-cluster   ClusterIP   10.96.x.x       <none>        8080/TCP
```

The API server allocates a ClusterIP from the configured Service CIDR ([Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) used the default 10.96.0.0/12). Do not hardcode an example address.

Use both Service name and actual ClusterIP:

```bash
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-cluster:8080
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://CLUSTER_IP:8080
```

Replace CLUSTER_IP with the value printed by kubectl get svc. Both tests should return a backend hostname. A ClusterIP is normally routable inside the cluster environment, not directly from your public Windows laptop.

### Generate a Service manifest from a command

```bash
kubectl expose deployment web --name=generated-web --port=8080 --target-port=80 -n services-lab --dry-run=client -o yaml > generated-service.yaml
cat generated-service.yaml
kubectl explain service.spec
kubectl explain service.spec.ports
```

This generates a manifest without creating the Service. The API schema can be consulted with kubectl explain during CKA preparation.

## 8. Lab D — Service DNS and namespaces

> **Related lab:** The complete DNS walkthrough is [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md); this short exercise is sufficient to proceed.

```bash
kubectl exec -n services-lab svc-client -- cat /etc/resolv.conf
kubectl exec -n services-lab svc-client -- nslookup web-cluster
kubectl exec -n services-lab svc-client -- nslookup web-cluster.services-lab.svc.cluster.local
kubectl exec -n services-lab svc-client -- wget -qO- http://web-cluster.services-lab.svc.cluster.local:8080
```

The standard kubeadm cluster domain is cluster.local; if yours differs, use the actual domain from resolver configuration.

| DNS form | Example | Meaning |
|---|---|---|
| Short name | web-cluster | Normally resolves in the same namespace. |
| Name and namespace | web-cluster.services-lab | Refers to a Service in that namespace from within cluster DNS search settings. |
| Full Service DNS name | web-cluster.services-lab.svc.cluster.local | Fully qualified cluster Service name. |

CoreDNS returns the Service ClusterIP. It does not distribute HTTP requests itself.

To access a Service from another namespace, use its fully qualified name (or name plus namespace) from that application. Our existing svc-client is sufficient to verify the full DNS name without starting another workload. DNS resolution is not itself an authorization mechanism.

## 9. Lab E — EndpointSlices, traffic distribution and self-healing

EndpointSlices represent a Service's backend network addresses and ports. For a selector-based Service, Kubernetes automatically reconciles them from matching Pods.

```bash
kubectl get pods -n services-lab -o wide
kubectl get endpointslices -n services-lab
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-cluster
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-cluster -o yaml
```

In the EndpointSlice output, look for:

- addresses: specific Pod IPs.
- ports: resolved backend port (80), TCP.
- targetRef: corresponding Pod.
- conditions.ready: whether a backend is eligible under normal readiness routing.
- The kubernetes.io/service-name label identifies the Service.

Use EndpointSlices instead of relying on the legacy Endpoints API (deprecated in Kubernetes v1.33).

### Observe distribution across replicas

Send several independent HTTP requests from the same BusyBox Pod:

```bash
kubectl exec -n services-lab svc-client -- sh -c 'for i in $(seq 1 15); do wget -T 2 -qO- http://web-cluster:8080 || echo UNAVAILABLE; done' | sort | uniq -c
```

Illustrative output:

```text
7 web-67xxxxx-abcd
8 web-67xxxxx-efgh
```

Names and counts vary. Each wget creates a new connection; existing connections can remain associated with one backend. Expect distribution across healthy endpoints over multiple connections, not a guaranteed strict round-robin or exactly equal result. With one replica, all responses should name that one Pod.

### Delete one backend Pod and observe endpoint changes

First record the Service IP and existing Pod IPs:

```bash
kubectl get svc web-cluster -n services-lab
kubectl get pods -n services-lab -l app=svc-demo -o wide
```

Select only one web Pod (not svc-client). Replace WEB_POD_NAME with the actual name:

```bash
kubectl delete pod WEB_POD_NAME -n services-lab
kubectl get pods -n services-lab -w
```

Wait for replacement to become Ready and stop the watch with Ctrl+C.

```bash
kubectl get svc web-cluster -n services-lab
kubectl get pods -n services-lab -l app=svc-demo -o wide
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-cluster
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-cluster:8080
```

A new Pod identity may have a new IP, but the original Service name and ClusterIP are unchanged. The Deployment/ReplicaSet creates the replacement; the endpoint controller updates the Service backends. A one-replica Deployment may briefly have no ready endpoint during replacement.

## 10. Lab F — Troubleshoot a selector mismatch

Intentionally change only the Service selector to a value that matches no Pod:

```bash
kubectl patch svc web-cluster -n services-lab --type=merge -p '{"spec":{"selector":{"app":"wrong-label"}}}'
kubectl get pods -n services-lab --show-labels
kubectl describe svc web-cluster -n services-lab
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-cluster
kubectl exec -n services-lab svc-client -- wget -T 3 -O- http://web-cluster:8080
```

The Service DNS and ClusterIP can still exist while no backend is ready/matching. The HTTP request should fail after endpoint changes propagate. No system component needs restarting.

Fix the Service using the original manifest:

```bash
kubectl apply -f clusterip.yaml
kubectl describe svc web-cluster -n services-lab
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-cluster:8080
```

Expected: backend names returned again. If the selector did not revert because of field ownership differences, use:

```bash
kubectl patch svc web-cluster -n services-lab --type=merge -p '{"spec":{"selector":{"app":"svc-demo"}}}'
```

Important lesson: running Pods do not mean the Service can reach them. Verify selector, backend readiness and resolved target port.

### Optional: targetPort mismatch

Edit clusterip.yaml and change only targetPort: http to targetPort: 81. Apply it, inspect EndpointSlices, and try HTTP. The Service endpoints may exist but the application listens on port 80, so traffic fails. Restore targetPort: http, apply and verify. Do not alter the Deployment to fix an incorrect Service port.


## 11. Lab G — NodePort Service on AWS EC2

> **Related lab:** Review the network/security group configuration from [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md); use approved private access only.

A NodePort Service makes the application reachable through a node's network address and a fixed port. It also has a ClusterIP for normal internal access.

With our usual kube-proxy configuration and externalTrafficPolicy: Cluster, traffic reaching any eligible node's NodePort can be sent to a ready backend on another worker, even if the receiving node itself has no web Pod.

```text
                AWS VPC
Master private IP:30080 ----+
Worker1 private IP:30080 ---+--> Service --> Ready web Pod(s)
Worker2 private IP:30080 ---+
```

This is not the same as Docker -p: each node participates in the Kubernetes Service forwarding mechanism. kube-proxy may program kernel forwarding rules rather than create an ordinary listening userspace process.

### Step 1: Check that the port is available

```bash
kubectl get svc -A
```

Ensure 30080 is not already assigned to another Service. Otherwise choose another unused port in the permitted NodePort range and consistently replace 30080 in the manifest and tests.

### Step 2: Create nodeport.yaml

```bash
nano nodeport.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
  namespace: services-lab
spec:
  type: NodePort
  selector:
    app: svc-demo
  ports:
    - name: web
      protocol: TCP
      port: 8080
      targetPort: http
      nodePort: 30080
  externalTrafficPolicy: Cluster
```

```bash
kubectl apply -f nodeport.yaml
kubectl get svc web-nodeport -n services-lab
kubectl describe svc web-nodeport -n services-lab
kubectl get nodes -o wide
```

Expected (illustrative):

```text
NAME           TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)
web-nodeport   NodePort   10.96.x.x      <none>        8080:30080/TCP
```

8080 is the Service's internal port, 30080 its allocated node port, and the backend listens on 80.

If nodePort is omitted, Kubernetes allocates an available port automatically. To see the imperative equivalent without creating a second Service:

```bash
kubectl expose deployment web --name=auto-nodeport --type=NodePort --port=8080 --target-port=80 -n services-lab --dry-run=client -o yaml
```

### Step 3: Test using the nodes' private IP addresses

Obtain the actual INTERNAL-IP values from kubectl get nodes -o wide or EC2 console. From the MASTER host shell (not inside a Pod), replace each placeholder:

```bash
curl --max-time 5 http://MASTER_PRIVATE_IP:30080
curl --max-time 5 http://WORKER1_PRIVATE_IP:30080
curl --max-time 5 http://WORKER2_PRIVATE_IP:30080
```

With the default [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) networking, the requests should reach an eligible backend and return a web Pod name. The receiving node may differ from the node where the chosen backend runs. If the Nginx workload is not running on master, this demonstration can still succeed through master's NodePort in Cluster policy mode. A master control-plane taint does not itself disable Service forwarding.

If curl is missing, use the authorized Ubuntu curl package. If a private address fails, check the node health, kube-proxy/CNI, node private reachability, security group and firewall rules. Check that the self-referenced cluster security group from [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) permits node-to-node traffic. NodePort reachability can also be restricted by kube-proxy's configured nodePortAddresses.

### Step 4: Optional browser access — preferred private approach

From the Windows laptop, open a separate PowerShell terminal and use existing SSH authorization to the MASTER. Replace the example key path, private IP and public IP:

```powershell
ssh -i "C:\path\key.pem" -L 8090:WORKER1_PRIVATE_IP:30080 ubuntu@MASTER_PUBLIC_IP
```

The SSH tunnel connects laptop localhost:8090 to worker1's private NodePort through master. Open http://localhost:8090 in your browser. Keep the SSH session open; no public NodePort rule is needed.

### Optional direct public access (instructor-approved only)

If the target EC2 node has a public IPv4 address, internet routing and an appropriate network ACL, you can demonstrate a direct browser connection.

1. In AWS EC2 console, select the security group attached to the specific training node(s).
2. Add a Custom TCP inbound rule for port 30080 with **My IP (/32)** as source, not Anywhere.
3. From your authorized laptop, browse http://NODE_PUBLIC_IP:30080.
4. Remove the temporary rule immediately after testing.

The [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) shared group is attached to all three VMs; adding a rule affects all instances using that group. Do not open the entire NodePort range, the API port or etcd to the internet. Use the private SSH method if your IAM permissions do not allow security-group changes. Public access is not required for completing the lab.

### Step 5: externalTrafficPolicy

| Policy | Behavior for applicable external traffic |
|---|---|
| Cluster (default) | An eligible receiving node can forward to ready endpoints across the cluster; source address may be translated. |
| Local | External traffic arriving on a node is routed only to suitable local endpoints; preserves the original client source IP in typical implementations but a node without a suitable local endpoint cannot serve that external request. |

Optional test: scale web to one replica, note where it runs, and change policy to Local:

```bash
kubectl scale deployment web --replicas=1 -n services-lab
kubectl rollout status deployment/web -n services-lab --timeout=180s
kubectl get pods -n services-lab -l app=svc-demo -o wide
kubectl patch svc web-nodeport -n services-lab --type=merge -p '{"spec":{"externalTrafficPolicy":"Local"}}'
kubectl describe svc web-nodeport -n services-lab
```

For a meaningful Local-policy external traffic test, send direct authorized requests to the nodes from outside the cluster (for example the optional restricted public NodePort test). The node hosting the local backend should serve external requests; a node with no local backend should not. Requests originating inside the cluster or on a node can have different semantics and may not demonstrate this distinction reliably. Do not conclude the policy is broken merely from an internal Pod test.

Restore the original strategy (regardless of whether you ran the external test):

```bash
kubectl patch svc web-nodeport -n services-lab --type=merge -p '{"spec":{"externalTrafficPolicy":"Cluster"}}'
```

If your worker memory allows two replicas, restore them now:

```bash
kubectl scale deployment web --replicas=2 -n services-lab
kubectl rollout status deployment/web -n services-lab --timeout=180s
```

## 12. Lab H — LoadBalancer Service on a self-managed kubeadm cluster

A LoadBalancer Service requests an external load balancer from a compatible implementation. In a typical integrated cloud environment the controller provisions the load balancer and fills Service.status.loadBalancer.ingress with an address (IP or hostname).

```text
Cloud-integrated example:

Client ---> external load balancer ---> node/service data path ---> Pod(s)
```

In this lab, Kubernetes was installed manually with kubeadm on EC2. We installed Calico and kube-proxy, not an AWS cloud/load-balancer controller. A plain Service of type LoadBalancer will normally not cause AWS to provision an ELB automatically.

**Before applying:** Confirm with the instructor that no cloud load-balancer implementation has subsequently been installed. If you have added one, a LoadBalancer Service could provision a billable resource; do not run this exercise without approval. The following demonstration is designed for the unchanged [Lab 04](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) cluster.

### Step 1: Create loadbalancer.yaml

```bash
nano loadbalancer.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
  namespace: services-lab
spec:
  type: LoadBalancer
  selector:
    app: svc-demo
  ports:
    - name: web
      port: 80
      targetPort: http
      protocol: TCP
```

```bash
kubectl apply -f loadbalancer.yaml
kubectl get svc web-lb -n services-lab
kubectl describe svc web-lb -n services-lab
```

Expected for our plain cluster:

```text
NAME     TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)
web-lb   LoadBalancer   10.96.x.x     <pending>     80:30xxx/TCP
```

The ClusterIP exists and, by default, Kubernetes also allocates a NodePort. The new external address remains pending unless an appropriate load-balancer component fulfills the request.

The internal Service is still testable:

```bash
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-lb
```

Expected: backend hostname, because the ClusterIP routes to the same ready Pods.

You can also inspect the allocated node port in the Service output and test it from a private node address if needed. No public security-group rule was added for that dynamic port.

### Step 2: Why pending is normal here

| Environment | LoadBalancer behavior |
|---|---|
| Managed or appropriately cloud-integrated Kubernetes | A supported controller can provision/manage a cloud load balancer. |
| Plain kubeadm on EC2 (our cluster) | Kubernetes creates the Service object, but no external load balancer is automatically created without an appropriate integration. |
| Bare metal/on-prem | Requires a load-balancer implementation appropriate for the network environment. |

On EC2, one possible external design is an AWS Network Load Balancer with TCP target group pointing to node private addresses/instance targets and the existing NodePort. With a manually created AWS NLB, Kubernetes will not automatically populate the LoadBalancer Service status or manage that NLB. It is a separate AWS resource and requires suitable IAM permissions, subnet/routing, health checks and security-group configuration.

An AWS-integrated load-balancer controller is another option when installed/configured for the cluster. This lab deliberately does not install cloud controllers, create an AWS NLB, or configure bare-metal load-balancing tools. This avoids introducing unplanned infrastructure, permissions and charges on participant accounts.

### Step 3: Remove the demonstration Service

```bash
kubectl delete svc web-lb -n services-lab
kubectl get svc -n services-lab
```

If an instructor-approved controller was present and did provision a load balancer, verify its cleanup in AWS before considering the exercise complete.

## 13. Lab I — Headless Service (direct backend discovery)

> **Related lab:** This is a required concept for StatefulSets in [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md).

A headless Service has no virtual ClusterIP. DNS typically returns the ready backend IP addresses for a selector-based headless Service. Clients connect to backends directly, rather than relying on normal Service VIP forwarding.

Create headless.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
  namespace: services-lab
spec:
  type: ClusterIP
  clusterIP: None
  selector:
    app: svc-demo
  ports:
    - name: http
      port: 80
      targetPort: http
```

```bash
kubectl apply -f headless.yaml
kubectl get svc web-headless -n services-lab
kubectl exec -n services-lab svc-client -- nslookup web-headless.services-lab.svc.cluster.local
kubectl get pods -n services-lab -l app=svc-demo -o wide
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-headless
```

Expected: CLUSTER-IP is None, and DNS answers contain ready backend Pod IPs (one or two depending on replica count). Compare this to:

```bash
kubectl exec -n services-lab svc-client -- nslookup web-cluster.services-lab.svc.cluster.local
```

A normal Service returns its virtual ClusterIP; a headless Service returns backend addresses. Exact answers/order vary. With a headless Service, clients must use the actual reachable backend port; using a different Service port does not imply normal VIP port translation. Our headless port and application port are both 80.

```bash
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-headless
```

Expected: a backend hostname. DNS client behavior determines which returned address is used. Headless is useful when an application needs direct peer discovery rather than a load-balanced virtual IP. It does not provide fixed, permanent Pod IPs.

## 14. Lab J — ExternalName Service (DNS alias)

ExternalName is different from the preceding Services. It creates a DNS CNAME record pointing to a DNS name. It does not create a ClusterIP or a proxy to Pods and does not use a selector.

Example use case: the application connects to a service name inside Kubernetes while the actual system has a different DNS hostname.

Create externalname.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-demo
  namespace: services-lab
spec:
  type: ExternalName
  externalName: example.com
```

```bash
kubectl apply -f externalname.yaml
kubectl get svc external-demo -n services-lab
kubectl describe svc external-demo -n services-lab
kubectl exec -n services-lab svc-client -- nslookup external-demo.services-lab.svc.cluster.local
```

Expected: DNS alias to example.com (and possibly its resolved addresses, depending on resolver behavior). This example needs DNS resolution but does not require sending application traffic to the external website. If your environment blocks upstream DNS, inspect the result rather than assuming the Service failed.

ExternalName is not an external load balancer or HTTP redirect. It does not translate ports or fix HTTP Host headers and TLS certificate names. Actual connectivity still depends on the client's ability to reach the destination and the application's protocol behavior.

### Optional: local alias without an external application dependency

Create alias.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-alias
  namespace: services-lab
spec:
  type: ExternalName
  externalName: web-cluster.services-lab.svc.cluster.local
```

```bash
kubectl apply -f alias.yaml
kubectl exec -n services-lab svc-client -- nslookup web-alias.services-lab.svc.cluster.local
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://web-alias:8080
```

This alias points to the internal Service DNS name instead of an internet domain and lets us observe CNAME behavior with our own test application. The client uses port 8080 because the destination Service uses port 8080. If your cluster domain differs, adjust externalName accordingly.

## 15. Lab K — Session affinity (optional Service feature)

By default, sessionAffinity is None. Kubernetes Service forwarding selects eligible endpoints for connections. A Service can instead request ClientIP affinity, where repeated connections from the same observed client IP tend to select the same backend during the affinity timeout.

Use our existing ClusterIP Service, with two ready web Pods if worker capacity allows:

```bash
kubectl patch svc web-cluster -n services-lab --type=merge -p '{"spec":{"sessionAffinity":"ClientIP"}}'
kubectl describe svc web-cluster -n services-lab
kubectl exec -n services-lab svc-client -- sh -c 'for i in $(seq 1 10); do wget -T 2 -qO- http://web-cluster:8080; done' | sort | uniq -c
```

Expected: the same backend is normally selected repeatedly from the same client IP while it remains eligible. This does not guarantee session persistence if the backend fails/restarts or the client IP changes. It is also different from application-level session storage or cookie affinity.

Restore default:

```bash
kubectl patch svc web-cluster -n services-lab --type=merge -p '{"spec":{"sessionAffinity":"None"}}'
```

You can repeat the sample, but distribution will vary. A single backend cannot demonstrate the difference.

## 16. Lab L — Optional: Service without a selector and a manual EndpointSlice

Most of our Services selected Pods automatically. A Service without a selector can instead use explicitly supplied EndpointSlices to represent an existing backend. This is within the Service abstraction but is an optional intermediate exercise; do not use it for ordinary Deployment-managed Pods.

For a safe demonstration, use one of our existing web Pod IPs (not an external third-party endpoint).

Create manual-service.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: manual-web
  namespace: services-lab
spec:
  ports:
    - name: http
      port: 8080
      targetPort: 80
      protocol: TCP
```

```bash
kubectl apply -f manual-service.yaml
kubectl describe svc manual-web -n services-lab
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=manual-web
kubectl get pods -n services-lab -l app=svc-demo -o wide
```

Without a selector, Kubernetes does not automatically create endpoint slices for this Service.

Create manual-endpoints.yaml. Replace WEB_POD_IP with the actual current IPv4 address of a Ready web Pod before applying.

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: manual-web-backend
  namespace: services-lab
  labels:
    kubernetes.io/service-name: manual-web
    endpointslice.kubernetes.io/managed-by: cka-lab
addressType: IPv4
ports:
  - name: http
    protocol: TCP
    port: 80
endpoints:
  - addresses: ["WEB_POD_IP"]
    conditions:
      ready: true
```

The Service-name label links the slice to the Service in the same namespace. Service port name http matches the endpoint port name http. The backend address must be the real Pod IP, not a Service ClusterIP or loopback address. No controller will keep this manually specified endpoint's readiness or address updated for us.

```bash
kubectl apply -f manual-endpoints.yaml
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=manual-web
kubectl exec -n services-lab svc-client -- wget -T 3 -qO- http://manual-web:8080
```

Expected: the specific backend hostname. If that backend is replaced, the manually configured address can become stale. This is why selector-based Services are better for our Deployment.

Delete these optional resources independently:

```bash
kubectl delete -f manual-endpoints.yaml
kubectl delete -f manual-service.yaml
```

Do not try kubectl port-forward service/manual-web: the API server restricts proxying to selectorless endpoints.

## 17. Optional: temporary local access through kubectl port-forward

This is useful for testing a Service without enabling NodePort or public exposure. It was introduced for Pods in [Lab 06](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md).

Terminal 1 on MASTER:

```bash
kubectl port-forward -n services-lab service/web-cluster 8080:8080
```

Terminal 2 on MASTER:

```bash
curl http://127.0.0.1:8080
```

If local port 8080 is occupied by Docker or another process, choose another local port, e.g. 8091:8080.

kubectl port-forward selects a backing Pod and forwards via the API transport; it is not a test of normal ClusterIP load balancing across all replicas. Press Ctrl+C to stop the forwarding session. It is not intended as production exposure.

### 17.1 Named targetPort: decouple the Service from a container port number

A real application may move from port 8080 to 9090 between releases. Instead of changing every Service, name the application port http in the Pod template and reference that name from the Service. The name must match a container port; merely declaring a port does not make an application listen on it.

~~~text
Client ---> named-web:8080 ---> targetPort: http
                                 |
                          container port named http
                          actual nginx listener: 80
~~~

Create named-port.yaml as a separate single-Pod demonstration:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: named-web
  namespace: services-lab
  labels:
    app: named-web
spec:
  containers:
    - name: nginx
      image: nginx:stable-alpine
      ports:
        - name: http
          containerPort: 80
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: named-web
  namespace: services-lab
spec:
  selector:
    app: named-web
  ports:
    - name: web
      port: 8080
      targetPort: http
~~~

~~~bash
kubectl apply -f named-port.yaml
kubectl wait --for=condition=Ready pod/named-web -n services-lab --timeout=120s
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=named-web -o yaml
kubectl port-forward -n services-lab svc/named-web 18080:8080
~~~

In a second SSH session on the control plane run curl http://127.0.0.1:18080. Expected: nginx HTML. Stop port-forward with Ctrl+C. Port 8080 belongs to the Service, not the nginx listener. EndpointSlice resolves the named target to port 80. Port-forward verifies backend reachability, not the normal Service data path.

~~~bash
kubectl delete -f named-port.yaml
~~~

### 17.2 Traffic locality: internal versus external

internalTrafficPolicy controls traffic originating inside the cluster; externalTrafficPolicy handles externally arriving Service traffic (NodePort/LoadBalancer). Local policies prefer no remote endpoint at all: if the source/receiving node has no eligible local endpoint, traffic can fail even when remote replicas are Running. Cluster is the default for both.

| Policy | Why choose it? | Trade-off |
|---|---|---|
| Cluster | General availability across nodes | May cross nodes |
| Internal Local | Node-local cache or agent | No local endpoint means no internal Service forwarding on that node |
| External Local | Preserve client source IP where supported; avoid extra node hop | Only nodes with eligible local endpoints can serve external traffic |

Observe the configured values without changing the shared cluster:

~~~bash
kubectl get svc web-cluster -n services-lab -o yaml
kubectl get svc web-nodeport -n services-lab -o yaml
kubectl get pods -n services-lab -o wide
~~~

If the NodePort exercise has already been cleaned up, NotFound is expected for web-nodeport. Compare the node locations with the locality policy. Do not change the cluster-wide kube-proxy mode to demonstrate this behavior.

## 18. Service comparison at a glance

| Feature | ClusterIP | NodePort | LoadBalancer | ExternalName | Headless |
|---|---|---|---|---|---|
| Virtual ClusterIP | Yes | Yes | Usually yes | No | No |
| Selects Pods automatically when configured | Yes | Yes | Yes | No | Yes |
| Node port allocated | No | Yes | Usually yes (configurable) | No | No |
| Service DNS | ClusterIP | ClusterIP | ClusterIP normally | CNAME | Backend IPs |
| External load balancer | No | No | Requires compatible integration | No | No |
| Works on our plain kubeadm VMs | Yes | Yes, subject to network rules | Internal Service works; external typically pending | Yes, DNS dependent | Yes |

Typical design: a frontend and backend communicate through internal Services; approved external access can use NodePort or an integrated external load balancer where appropriate. More advanced web request routing is reserved for [Lab 15](Lab_15_Ingress_with_NGINX_and_Helm.md).

## 19. Troubleshooting scenarios

| Symptom | What to check |
|---|---|
| Service missing | Namespace and exact name: kubectl get svc -A. |
| Pods Running but Service unreachable | Selector matches actual Pod labels, EndpointSlices, Pod Ready condition. |
| No EndpointSlices/ready backends | Check selector and Pod readiness; manually managed slices are different. |
| Endpoint addresses exist but HTTP fails | Incorrect targetPort, app not listening, protocol mismatch, CNI connectivity. |
| Direct Pod IP works but ClusterIP fails | Service ports/selectors, EndpointSlices, kube-proxy/service data plane. |
| Service IP works but Service name fails | CoreDNS, resolver configuration, correct namespace/FQDN. |
| Some requests fail after Pod deletion | Endpoint/readiness update propagation, available replica count and terminating connections. |
| NodePort reachable privately but not publicly | EC2 public IP/routes, security group inbound exact port/source, network ACL and local firewall. |
| NodePort fails on only some nodes | Node health, kube-proxy, nodePortAddresses, externalTrafficPolicy and local endpoints. |
| NodePort absent in ss output | A Service may be implemented by kernel forwarding rules, not a userspace listening socket. |
| LoadBalancer stays pending | Expected for base kubeadm without a supported load-balancer controller. |
| ExternalName returns a DNS record but app fails | Destination reachability, DNS, application port, HTTP Host header and TLS hostname. |
| Headless Service displays None | Expected; DNS resolves individual backend IPs. |
| Only one backend ever responds | Check ready replica count, sessionAffinity, sample size and connection reuse. |
| Worker cannot start workload | Check MemoryPressure, scheduling events and resource requests; use one replica if necessary. |

Useful read-only commands:

```bash
kubectl get deploy,pods,svc -n services-lab -o wide
kubectl get pods -n services-lab --show-labels
kubectl describe svc web-cluster -n services-lab
kubectl get endpointslices -n services-lab -l kubernetes.io/service-name=web-cluster -o yaml
kubectl get events -n services-lab --sort-by=.metadata.creationTimestamp
kubectl get pods -n kube-system -o wide
kubectl exec -n services-lab svc-client -- nslookup web-cluster
```

Do not change system Pods, flush iptables or disable firewalls as a generic troubleshooting step.

## 20. Independent participant exercise

Use your own dedicated namespace and reuse the lightweight Deployment pattern. Keep at most two small web replicas and one small client.

1. Create a two-replica Nginx Deployment with a unique app label (one replica if resources are tight).
2. Create a ClusterIP Service with port 8080 and targetPort 80; inspect its endpoints.
3. Verify access by ClusterIP, short name and full Service DNS name.
4. Delete one controlled backend and confirm the Service address remains the same.
5. Deliberately use an incorrect selector, diagnose empty endpoints and fix it.
6. Create a NodePort Service on an unused node port and test private IP access from master.
7. Create a headless Service and compare its DNS answers with ClusterIP.
8. Create an ExternalName alias and inspect the CNAME record.
9. Explain why a LoadBalancer Service would show pending on the unchanged training cluster.
10. Remove your training resources.

Instructor solution: use Labs A–J with different names and namespace. Expected behavior is documented in each exercise. Do not create additional copy of all workloads at once on micro workers.

## 21. Command cheat sheet

| Command | Purpose |
|---|---|
| kubectl get svc -A | List Services across namespaces. |
| kubectl get svc -n NS -o wide | Display Service IP, ports and selector. |
| kubectl expose deployment NAME --name=SVC --port=8080 --target-port=80 -n NS | Create a ClusterIP Service. |
| kubectl expose deployment NAME --type=NodePort --port=8080 --target-port=80 -n NS | Create NodePort with auto-allocated node port. |
| kubectl apply -f service.yaml | Apply declarative Service manifest. |
| kubectl describe svc SVC -n NS | Inspect selector, port mapping and endpoints. |
| kubectl get endpointslices -n NS -l kubernetes.io/service-name=SVC | Inspect backend endpoint slices. |
| kubectl exec -n NS CLIENT -- nslookup SVC | Test DNS from a Pod. |
| kubectl exec -n NS CLIENT -- wget -qO- http://SVC:8080 | Test HTTP from a Pod. |
| kubectl port-forward -n NS service/SVC 8080:8080 | Temporary localhost forwarding via a selected Pod. |
| kubectl explain service.spec | Explore API schema. |
| kubectl delete svc SVC -n NS | Remove a Service without deleting its selected Pods. |

NS, NAME, SVC and CLIENT are placeholders.

## 22. Cleanup

Stop any active port-forward/SSH tunnel with Ctrl+C. If you added any temporary inbound security-group rule for 30080 (or alternate NodePort), delete only that temporary rule. Do not remove original cluster security rules.

```bash
kubectl get all -n services-lab
kubectl delete namespace services-lab
kubectl get svc -A
kubectl get nodes
kubectl get pods -n kube-system
```

Only delete the dedicated services-lab namespace if it belongs to you and contains no unrelated resources. This removes the demo Deployment, Pods, Services and associated EndpointSlices, including any optional objects left in that namespace. If an actual cloud load balancer was created under instructor guidance, ensure its external resources are deleted as well.

Keep ~/cka-lab11 YAML files for review. Retain your three-node cluster for the next lab.

## 23. Knowledge check

1. Why is a Service useful if Pod IPs can change?
2. Does a Service create Pods?
3. Difference between Service port, targetPort and nodePort?
4. What is the default Service type?
5. Where are backend Pod endpoints recorded?
6. Why can a Service exist even if it returns no HTTP response?
7. How does CoreDNS help Service discovery?
8. Can a NodePort receive traffic on a node without a local backend?
9. Why might a browser outside AWS fail to access a NodePort even though private curl works?
10. What is the default NodePort range?
11. Why does our kubeadm LoadBalancer Service generally remain pending?
12. Does ExternalName proxy traffic?
13. Why does a headless Service return individual backend IPs?
14. Does port-forward test the entire Service's ordinary load-balancing behavior?
15. What happens to selected Pods when a Service is deleted?
16. Are replica ratios guaranteed to represent exact HTTP traffic weights?
17. What is ClientIP session affinity?
18. Why avoid exposing entire NodePort range publicly?

Answers: (1) stable address/name and backend tracking; (2) no, workload controller creates Pods; (3) Service client port, application backend port, node access port; (4) ClusterIP; (5) EndpointSlices; (6) wrong selector, no ready endpoints or incorrect port; (7) resolves Service DNS; (8) generally yes with Cluster policy, not suitable external traffic with Local if no local endpoint; (9) public route/IP and security rules; (10) 30000–32767 by default; (11) no compatible controller provisions external LB; (12) no, DNS alias; (13) no virtual IP, DNS discovers backends; (14) no, forwards to a selected Pod; (15) they remain; (16) no; (17) affinity based on observed client IP; (18) limits unnecessary exposure.

## References

Official Kubernetes v1.35 and AWS documentation:
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/service/
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/
- https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- https://v1-35.docs.kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/
- https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
- https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html

**Next lab:** CoreDNS and Kubernetes DNS ([Lab 12](Lab_12_CoreDNS_and_Kubernetes_DNS.md)).


