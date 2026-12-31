# Lab 12 - CoreDNS and Kubernetes DNS

**Level:** Beginner to intermediate (CKA)  
**Environment:** Kubernetes v1.35, kubeadm, Ubuntu 24.04, containerd and Calico on AWS EC2  
**Cluster:** One control plane (t3.medium, 4 GiB RAM, 30 GB disk), two workers (t3.micro, 1 GiB RAM, 15 GB disk each)  
**Goal:** Understand service discovery, the CoreDNS components, DNS names, Pod resolver settings, DNS record types and how to isolate DNS versus application connectivity problems.

This lab requires no cloud DNS service, load balancer, Ingress controller or external DNS installation. All required exercises run within the existing cluster. The optional custom DNS demonstration uses a separate small DNS server, not the shared cluster CoreDNS.

Run commands on the control plane with a working kubectl configuration. Do not execute the lab from a Windows PowerShell prompt: these are Bash commands for Ubuntu. Keep only one nginx replica for the main exercises. The micro workers have limited memory; check scheduling and avoid adding extra replicas or add-ons when the nodes are already under pressure.

All names, addresses and output examples are for illustration. Use the values observed in your own cluster. The examples assume the standard kubeadm cluster domain, cluster.local; a later step shows how to verify it.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — CoreDNS architecture.
- [Lab 11 - Services](Lab_11_Kubernetes_Services.md) — Service types, namespaces and EndpointSlices.

**Related topics / optional prerequisites:**

- [Lab 13 - Network Policies](Lab_13_Kubernetes_Network_Policies.md) — DNS egress policy.
- [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md) — Stable StatefulSet DNS.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Separate DNS from Service faults.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — Required for optional Corefile ConfigMap exercise.

[Back to the lab library](../README.md)

## Learning outcomes

By the end of the lab you should be able to:

- Explain why Pods require DNS even when Service IPs are stable.
- Trace a DNS query through kubelet configuration, the kube-dns Service and CoreDNS.
- Inspect CoreDNS, its Corefile, Service, EndpointSlices, Pods and logs.
- Resolve a Service from the same and a different namespace.
- Interpret search domains, ndots, nameservers, A/AAAA, SRV, CNAME and TTL.
- Compare a normal ClusterIP Service and a headless Service.
- Set Pod-level dnsPolicy, dnsConfig and hostAliases.
- Distinguish NXDOMAIN, empty responses, SERVFAIL, timeouts and application-layer failures.
- Isolate DNS problems without disrupting production or training workloads.
- Understand and practice CKA-style DNS diagnostic tasks.

## 1. Why do we need DNS in Kubernetes?

Imagine a payment application running on two Pods. We have learned that a Deployment replaces failed Pods and a Service provides a stable virtual IP. But the application still needs to know how to find that Service IP.

If every frontend were manually configured with the backend IP, recreating the Service or deploying the same application to a different cluster could break the configuration. DNS allows clients to use a logical name instead of an address.

~~~text
Without DNS                        With Kubernetes DNS

Frontend                           Frontend
   |                                  |
   | hard-coded 10.96.20.18           | http://payments
   v                                  v
Payment Service                   DNS lookup -> Service IP
                                      |
                                      v
                                  Payment Service
                                      |
                              +-------+-------+
                              v               v
                            Pod A           Pod B
~~~

DNS is like a directory: it answers the question "What address belongs to this name?" It does not forward the HTTP request, start the application, check credentials or guarantee that the application is working.

| Component | Responsibility |
|---|---|
| Deployment | Manages desired number of application Pods |
| Service | Provides stable access to selected backends |
| DNS | Maps names to addresses or other DNS records |
| CNI (Calico) | Provides Pod networking and connectivity |
| kube-proxy (in this cluster) | Implements normal Service traffic forwarding on nodes |
| Application | Connects to the address and handles the request |

Real-world examples:

- An order frontend uses orders-api instead of storing an IP in its source code.
- A backend connects to a database Service in another namespace, for example database.data.
- A distributed application discovers individual members through a headless Service.
- An operator separates a DNS failure from an HTTP failure before restarting anything.

Kubernetes DNS works for names inside the cluster. A normal laptop or EC2 host does not automatically use Kubernetes DNS for its own shell commands. AWS Route 53 and public DNS have different responsibilities and are not required for this lab.

## 2. Architecture: how a DNS lookup reaches CoreDNS

~~~text
                         Control plane
                       +-----------------+
                       | Kubernetes API  |
                       | Services,       |
                       | EndpointSlices  |
                       +--------+--------+
                                ^
                                | CoreDNS watches API objects
                                |
Client Pod                      |
+--------------------+          |
| Application /      |          |
| nslookup           |          |
| /etc/resolv.conf   |          |
+---------+----------+          |
          | DNS UDP/TCP 53      |
          v                     |
     kube-dns Service           |
     (stable ClusterIP)         |
           |                    |
           +-----+--------+     |
                 v        v     |
              CoreDNS  CoreDNS--+
                 |
                 +-- external name? forward to upstream resolver

       DNS response returns to the client
       Client makes separate TCP/HTTP connection to application Service
~~~

The kubeadm DNS add-on usually has a Deployment named coredns in the kube-system namespace. Its Service retains the historical name kube-dns even though the DNS implementation is CoreDNS. It usually has two replicas; inspect the actual cluster before assuming the count or IP.

The cluster DNS configuration is passed to Pods by kubelet. In particular, kubelet populates the container's resolver configuration, usually visible in /etc/resolv.conf. Kubernetes Service records are generated dynamically by CoreDNS from API information; administrators do not create a manual DNS entry for every Kubernetes Service.

When a client asks for a name outside of the authoritative cluster DNS zones, the usual Corefile configuration forwards the request to an upstream resolver (as configured by the forward plugin). Your VPC DNS, node configuration, upstream resolver and network access can affect this path.

### DNS and the application are two different flows

~~~text
DNS lookup:
client -- UDP/TCP 53 --> kube-dns --> CoreDNS --> answer: SERVICE_IP

Application connection:
client -- TCP 80 ------> SERVICE_IP --> ready nginx Pod --> HTTP response
~~~

A correct answer from nslookup proves that a DNS server returned a record. It does not prove that port 80 is open, that a matching backend exists or that the HTTP application is healthy.

## 3. Prepare and inspect the environment

### Exercise 1 - Inspect the existing CoreDNS components

Run:

~~~bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get deployment coredns -n kube-system
kubectl get service kube-dns -n kube-system -o wide
kubectl get endpointslice -n kube-system -l kubernetes.io/service-name=kube-dns
kubectl describe service kube-dns -n kube-system
~~~

| Command | Why we use it | What to look for |
|---|---|---|
| kubectl get nodes -o wide | Confirm cluster and node health | All three nodes Ready; internal addresses |
| get pods -l k8s-app=kube-dns | Find DNS workload using its label | Running and Ready CoreDNS Pods; restart counts and node placement |
| get deployment coredns | Compare desired and available replicas | Available replicas match expected healthy count |
| get service kube-dns | Identify the DNS Service virtual IP and ports | ClusterIP, 53/UDP and 53/TCP (metrics port may also appear) |
| get endpointslice | Locate the real DNS backend addresses | Ready DNS endpoints associated with kube-dns |
| describe service | Inspect selectors, ports and events | Selector matches CoreDNS Pod labels |

Why do we need both UDP and TCP port 53? Many ordinary DNS queries use UDP, but TCP can be used, particularly when UDP answers are truncated or large; firewall and policy design must account for both.

Record the DNS address and existing CoreDNS image:

~~~bash
DNS_IP=$(kubectl get svc kube-dns -n kube-system -o jsonpath='{.spec.clusterIP}')
echo "$DNS_IP"
kubectl get deployment coredns -n kube-system -o jsonpath='{.spec.template.spec.containers[0].image}'
echo
~~~

The first command extracts only the Service IP. The format is JSONPath, not a DNS query. A typical result might be 10.96.0.10, but do not hard-code that value.

View application-level log messages:

~~~bash
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=20
kubectl describe deployment coredns -n kube-system
~~~

CoreDNS startup and configuration reload messages can be normal. Repeated upstream timeouts or readiness failures deserve investigation. Individual DNS queries may not be logged unless query logging is enabled. Do not enable verbose query logging on a shared cluster for the main exercise.

### Inspect the Corefile

~~~bash
kubectl get configmap coredns -n kube-system -o yaml
kubectl get configmap coredns -n kube-system -o jsonpath='{.data.Corefile}'
echo
~~~

The ConfigMap contains the text configuration consumed by CoreDNS. In [Lab 10](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md), we learned how application configuration can be mounted in containers. CoreDNS uses the same idea.

The following is an illustrative kubeadm-style Corefile, not a replacement file:

~~~text
.:53 {
    errors
    health {
        lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
~~~

Your actual configuration may include different values, extra options and version-specific defaults. Do not paste this over the running Corefile.

| Directive | Meaning/use case |
|---|---|
| .:53 | DNS server block for the root zone on port 53 |
| errors | Reports DNS processing errors |
| health | Exposes a health endpoint; can support graceful termination |
| ready | Exposes a readiness endpoint |
| kubernetes cluster.local | Resolves records for the Kubernetes DNS domain using API objects |
| in-addr.arpa, ip6.arpa | Reverse lookup zones for IPv4 and IPv6 |
| pods insecure | A Pod-IP record mode in the kubernetes plugin; inspect actual configuration, not a recommendation to change it |
| fallthrough | Allows listed zones to continue to another supporting plugin when no matching record is found |
| ttl | Advertises record cache lifetime in seconds for the plugin |
| prometheus | Exposes metrics if configured (monitoring is explored later) |
| forward | Sends applicable unresolved queries to configured upstream resolver(s) |
| cache | Caches responses according to plugin settings and DNS TTLs |
| loop | Detects certain simple forwarding loops; does not diagnose every possible loop |
| reload | Checks for changes to the Corefile and reloads it |
| loadbalance | Can vary answer ordering; not an HTTP load balancer |

The value following kubernetes in your Corefile is one place to determine the actual cluster DNS domain. Later the client Pod's search list provides another check. All examples below use cluster.local; substitute your real domain if different.

Do not restart CoreDNS merely to inspect it. In shared or production clusters a bad Corefile can affect every application.

## 4. Create the lab topology

We will use one nginx Deployment exposing HTTP and two small BusyBox clients in separate namespaces.

~~~text
Namespace lab12                         Namespace lab12-other
+-----------------------------+         +--------------------+
| dns-client (BusyBox)        |         | dns-other (BusyBox)|
|          |                  |         +---------+----------+
|          v                  |                   |
| Service web (ClusterIP) <---+-------------------+
|          |                  |
|          v                  |
| nginx Deployment (1 Pod)    |
+-----------------------------+

Both clients can query kube-dns in kube-system.
~~~

Create isolated namespaces and a working directory:

~~~bash
mkdir -p ~/cka-labs/lab12
cd ~/cka-labs/lab12
kubectl create namespace lab12
kubectl create namespace lab12-other
~~~

If the namespaces already exist from an earlier attempt, inspect them first. Reuse them only if they belong to this lab; do not delete other users' resources.

Create a file named dns-lab.yaml:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lab12
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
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
  name: web
  namespace: lab12
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: v1
kind: Pod
metadata:
  name: dns-client
  namespace: lab12
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 24Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: dns-other
  namespace: lab12-other
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 24Mi
~~~

Apply and verify:

~~~bash
kubectl apply -f dns-lab.yaml
kubectl rollout status deployment/web -n lab12 --timeout=120s
kubectl wait --for=condition=Ready pod/dns-client -n lab12 --timeout=120s
kubectl wait --for=condition=Ready pod/dns-other -n lab12-other --timeout=120s
kubectl get pod,svc -n lab12 -o wide
kubectl get pod -n lab12-other -o wide
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web -o wide
~~~

Key manifest details:

- The Deployment creates one small nginx Pod; its application listens on port 80.
- The app: web label is shared by the Pod template and Service selector.
- The Service uses the named targetPort http, mapped to container port 80. Naming the Service port also enables an SRV DNS record.
- The Service defaults to type ClusterIP.
- The two BusyBox containers provide nslookup, wget and other basic tools, without installing anything on nodes.
- sleep 3600 keeps a client alive for the exercises. If it expires, the Pod's default restart policy starts it again.
- Each client has a modest resource request and limit; the laboratory is designed for small EC2 workers.
- kubectl wait and rollout status prevent tests from running before workload readiness. If they time out, inspect events using kubectl describe pod before proceeding.

Checkpoint: the nginx Pod and both clients are Ready, web has a ClusterIP, and its EndpointSlice contains a ready backend. If capacity is insufficient, do the same-namespace tests first and run the other client later.

## 5. Resolve Service names

### Exercise 2 - Inspect the client resolver

~~~bash
kubectl exec -n lab12 dns-client -- cat /etc/resolv.conf
kubectl exec -n lab12-other dns-other -- cat /etc/resolv.conf
~~~

Illustrative output from the first client:

~~~text
nameserver 10.96.0.10
search lab12.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
~~~

| Field | Explanation |
|---|---|
| nameserver | IP of the DNS resolver; normally kube-dns Service for this lab |
| search | Suffixes the resolver can append to a relative DNS name |
| options ndots:5 | Names with fewer than five dots are generally tried with the search list first by resolvers that honor this option |

The second client normally starts its search list with lab12-other.svc.cluster.local. Therefore the same short name can refer to different Services in different namespaces.

A cluster can also use a node-local resolver or customized DNS settings; the observed nameserver may then differ from kube-dns ClusterIP. This lab assumes standard kubeadm DNS, so investigate an unexpected difference rather than editing resolv.conf.

### How names are expanded

~~~text
Client in lab12 looks up "web"
    |
    +--> web.lab12.svc.cluster.local  -> match
    |
    +--> web.svc.cluster.local        -> other possible search attempt
    |
    +--> web.cluster.local            -> other possible search attempt
    |
    +--> web.                         -> absolute name if needed

Client in lab12-other looks up "web"
    |
    +--> web.lab12-other.svc.cluster.local -> no Service named web there
~~~

The illustration shows candidate names, not a guarantee of query order for every resolver implementation. A successful answer usually ends the search. An absolute DNS name ending with a dot bypasses search-suffix expansion. A name such as web.lab12.svc.cluster.local has four dots and, without the final dot, may still cause search-list attempts under ndots:5.

### Exercise 3 - Test short names, qualified names and FQDNs

From the client in lab12:

~~~bash
kubectl exec -n lab12 dns-client -- nslookup web
kubectl exec -n lab12 dns-client -- nslookup web.lab12
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
kubectl get service web -n lab12
~~~

The address returned by DNS should match the web Service ClusterIP, not normally a Pod IP. Example only:

~~~text
Name:    web.lab12.svc.cluster.local
Address: 10.96.20.18
~~~

From the client in lab12-other:

~~~bash
kubectl exec -n lab12-other dns-other -- nslookup web
kubectl exec -n lab12-other dns-other -- nslookup web.lab12
kubectl exec -n lab12-other dns-other -- nslookup web.lab12.svc.cluster.local.
~~~

The first lookup is intentionally expected not to resolve our Service, assuming no unrelated DNS record named web exists. The next two should resolve the Service in lab12. Depending on BusyBox and DNS resolver implementation, messages and the behavior of short-name lookups may vary. Use the full name with a trailing dot to eliminate search ambiguity.

| Client namespace | Name | Expected result in this lab |
|---|---|---|
| lab12 | web | Finds web in lab12 |
| lab12 | web.lab12 | Finds web in lab12 |
| lab12-other | web | Does not find lab12/web by short name |
| lab12-other | web.lab12 | Finds web in lab12 |
| Either | web.lab12.svc.cluster.local. | Finds lab12/web by exact absolute name |

A qualified name is preferable for applications communicating across namespaces. A fully qualified name is useful for diagnostics when search behavior is unclear. In portable app configuration a qualified name avoids hard-coding the cluster domain.

Test actual HTTP application traffic:

~~~bash
kubectl exec -n lab12 dns-client -- wget -q -T 5 -O - http://web
kubectl exec -n lab12-other dns-other -- wget -q -T 5 -O - http://web.lab12
~~~

Expected: nginx welcome HTML. If a timeout occurs, test DNS and application separately. Here, -q reduces wget logging, -T 5 sets a timeout, and -O - writes the response to the terminal.

Inspect an existing internal record that does not depend on our nginx:

~~~bash
kubectl exec -n lab12 dns-client -- nslookup kubernetes.default.svc.cluster.local.
kubectl get svc kubernetes -n default
~~~

The API Server Service DNS entry is a useful baseline. Resolving its address is not the same as testing authenticated API access.

Optional external lookup (no HTTP request is made):

~~~bash
kubectl exec -n lab12 dns-client -- nslookup example.com.
~~~

An external answer may be available if the upstream DNS is working. If cluster names work but this query fails, examine CoreDNS's forward configuration, node/VPC resolver and upstream path. It is not sufficient evidence that cluster discovery is broken.

## 6. DNS record types and headless Services

> **Related lab:** Review headless Services in [Lab 11 - Services](Lab_11_Kubernetes_Services.md); practical stable per-Pod names follow in [Lab 18 - StatefulSets, Jobs and CronJobs](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md).

| Record | What it contains | Kubernetes example |
|---|---|---|
| A | IPv4 address | Normal IPv4 ClusterIP or headless IPv4 backend |
| AAAA | IPv6 address | IPv6/DualStack Service or headless backend; may not exist in an IPv4-only cluster |
| SRV | Service target name, port, priority and weight | Named TCP/UDP Service port |
| CNAME | Alias for another DNS name | A Service of type ExternalName |
| PTR | Reverse mapping from IP to name, where configured | Reverse DNS zones |
| TTL | Time for which a response may be cached, in seconds | Can affect when clients notice an endpoint change |

DNS can provide discovery information as well as addresses. However, applications must explicitly use SRV records if they want to learn ports that way. Ordinary HTTP clients use an explicit port or a scheme default.

### Exercise 4 - Compare ClusterIP and headless Service DNS

Create headless.yaml:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
  namespace: lab12
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

~~~bash
kubectl apply -f headless.yaml
kubectl get svc -n lab12
kubectl get pods -n lab12 -l app=web -o wide
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web-headless -o wide
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
kubectl exec -n lab12 dns-client -- nslookup web-headless.lab12.svc.cluster.local.
~~~

Compare the returned IPs with those in the preceding get commands.

~~~text
Normal Service:                      Headless Service:

DNS name: web                        DNS name: web-headless
    |                                    |
    v                                    v
Service ClusterIP                    Backend Pod IP(s)
    |                                    |
    v                                    v
kube-proxy forwards                  Client chooses/reaches endpoint
    |                                    |
    v                                    v
one ready endpoint                   selected Pod directly
~~~

The headless Service has CLUSTER-IP None. There is no virtual Service IP and no normal Service-level virtual-IP forwarding. With a selector, its DNS records represent eligible backend endpoints (normally Ready Pods). A single backend means a single address in our lab. Multiple eligible backends can produce multiple records.

**Use case:** A database cluster or distributed application may need to identify individual members or discover every backend, instead of using a single virtual IP. The client must handle endpoint selection, failures and DNS caching. StatefulSets provide a more appropriate mechanism for stable per-Pod identity; we will explore them in [Lab 18](../02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md). A simple Deployment Pod does not have a stable identity.

Optional, only if the workers have sufficient memory and no other workloads are competing:

~~~bash
kubectl scale deployment web -n lab12 --replicas=2
kubectl rollout status deployment/web -n lab12 --timeout=120s
kubectl get pods -n lab12 -l app=web -o wide
kubectl exec -n lab12 dns-client -- nslookup web-headless.lab12.svc.cluster.local.
kubectl scale deployment web -n lab12 --replicas=1
kubectl rollout status deployment/web -n lab12 --timeout=120s
~~~

Expected after convergence/cache expiry: the headless answer can contain both backend IPs. DNS record order may vary. A repeated answer is not a guarantee of equal traffic distribution. Return to one replica immediately.

### Exercise 5 - Named ports, SRV and ExternalName

Because web has a named port http using TCP, its SRV name is _http._tcp.web.lab12.svc.cluster.local.

~~~bash
kubectl exec -n lab12 dns-client -- nslookup -type=SRV _http._tcp.web.lab12.svc.cluster.local.
~~~

An SRV answer for the normal Service provides the Service DNS target and port 80. The query for the headless Service can return per-endpoint targets and port. Run:

~~~bash
kubectl exec -n lab12 dns-client -- nslookup -type=SRV _http._tcp.web-headless.lab12.svc.cluster.local.
~~~

BusyBox builds vary; if -type=SRV is not supported, use the optional diagnostic tools in section 8 or inspect the Service's named port to understand why the record exists. A successful A lookup does not prove an SRV record exists for an unnamed port.

Create alias.yaml (no external network needed):

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web-alias
  namespace: lab12-other
spec:
  type: ExternalName
  externalName: web.lab12.svc.cluster.local
~~~

If your cluster domain differs, update externalName before applying.

~~~bash
kubectl apply -f alias.yaml
kubectl get service web-alias -n lab12-other
kubectl exec -n lab12-other dns-other -- nslookup -type=CNAME web-alias.lab12-other.svc.cluster.local.
kubectl exec -n lab12-other dns-other -- nslookup web-alias.lab12-other.svc.cluster.local.
kubectl exec -n lab12-other dns-other -- wget -q -T 5 -O - http://web-alias
~~~

The alias is a CNAME to the existing web Service's name, not an allocated ClusterIP. DNS clients typically follow the alias to the target address. nginx normally serves the example page for the alias.

Real-world use: Move a client-visible name to an external managed database's DNS record without maintaining the database IP manually. Note that ExternalName does not proxy traffic and does not rewrite TLS server names or HTTP Host headers; applications using HTTPS or virtual hosting must account for the alias. We use a local plaintext HTTP target here for a predictable, cost-free example.

Delete the alias after observing it:

~~~bash
kubectl delete -f alias.yaml
~~~

## 7. Pod DNS policy, DNS configuration and hosts aliases

A Pod uses its DNS policy to determine which configuration kubelet should generate. It can also request permitted overrides using dnsConfig.

| dnsPolicy | Behavior | Typical situation |
|---|---|---|
| ClusterFirst | Default for normal Pods; uses cluster-aware DNS | Most Kubernetes applications |
| Default | Inherits the node's configured DNS settings | Workload intentionally using node resolver behavior |
| ClusterFirstWithHostNet | Enables cluster-aware DNS when hostNetwork is used | Special infrastructure workloads that need host networking and cluster names |
| None | Ignores normal Kubernetes DNS settings; provide explicit dnsConfig | Specialized resolver setup or controlled diagnostic experiment |

Default is the literal policy name, not the default value of the field. If dnsPolicy is omitted on an ordinary Pod, Kubernetes uses ClusterFirst. Host-network Pods with ClusterFirst normally fall back to node DNS behavior; use ClusterFirstWithHostNet if they need cluster discovery. We do not run any host-network workload in this lab.

dnsConfig can add or override values for nameservers, searches and options. Under ClusterFirst the settings are merged with the generated configuration. Under None the custom config must supply nameservers.

### Exercise 6A - Inspect a Pod with dnsPolicy Default

Create default-dns.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-dns
  namespace: lab12
spec:
  dnsPolicy: Default
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 24Mi
~~~

~~~bash
kubectl apply -f default-dns.yaml
kubectl wait --for=condition=Ready pod/node-dns -n lab12 --timeout=120s
kubectl exec -n lab12 node-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 node-dns -- nslookup web.lab12.svc.cluster.local.
~~~

Compare with dns-client. On a typical kubeadm node, Default inherits the node's upstream DNS configuration, which does not know Kubernetes Service records. The lookup may fail. It could succeed if the upstream is deliberately integrated with cluster DNS. Neither outcome is guaranteed across every cluster.

Do not change the node's /etc/resolv.conf. Delete this temporary client:

~~~bash
kubectl delete -f default-dns.yaml
~~~

### Exercise 6B - Custom search suffix, ndots and hostAliases

A legacy application may rely on a hostname that is not registered in the DNS server. Kubernetes allows Pod-local hosts entries. For a training example, point an invented name to the existing web Service IP; production applications should generally prefer DNS registration because the IP may change if the Service is recreated.

First find the real web IP:

~~~bash
WEB_IP=$(kubectl get svc web -n lab12 -o jsonpath='{.spec.clusterIP}')
echo "$WEB_IP"
~~~

Create custom-dns.yaml using this shell command. The unquoted EOF allows the shell to substitute the real Service IP into YAML. Use only this lab's generated values.

~~~bash
cat > custom-dns.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: custom-dns
  namespace: lab12
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    searches:
      - training.example.test
    options:
      - name: ndots
        value: "2"
  hostAliases:
    - ip: "$WEB_IP"
      hostnames:
        - legacy-web.example.test
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 24Mi
EOF
~~~

~~~bash
kubectl apply -f custom-dns.yaml
kubectl wait --for=condition=Ready pod/custom-dns -n lab12 --timeout=120s
kubectl exec -n lab12 custom-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 custom-dns -- cat /etc/hosts
kubectl exec -n lab12 custom-dns -- nslookup web
kubectl exec -n lab12 custom-dns -- wget -q -T 5 -O - http://legacy-web.example.test
kubectl exec -n lab12 custom-dns -- nslookup legacy-web.example.test.
~~~

Observe:

- Search list includes training.example.test in addition to normal cluster suffixes if not otherwise limited.
- ndots:2 requests different relative-name handling than the usual default.
- /etc/hosts contains an entry mapping legacy-web.example.test to the web Service IP.
- wget should use the operating system's host lookup mechanism and reach nginx.
- nslookup generally directly queries a DNS server rather than using /etc/hosts. The last query should not find the alias in CoreDNS because hostAliases does not register DNS records. This is an intentional contrast.

~~~text
hostAliases                              CoreDNS records

Visible only in custom-dns Pod           Shared DNS discovery
/etc/hosts maps name to IP               DNS server answers name queries
Affects libc-style hostname lookup        Affects DNS clients
No automatic IP tracking                 Tracks Kubernetes API records
~~~

Use hostAliases only when necessary. Do not manually append to /etc/hosts inside a Kubernetes container because kubelet maintains that file.

~~~bash
kubectl delete -f custom-dns.yaml
~~~

### Exercise 6C - Deliberately misconfigure only one Pod's DNS, then fix it

We will point an isolated test client's nameserver to its own loopback address where no DNS server is running. This is a safe failure simulation; do not alter kube-system, node DNS settings or firewall rules.

Create bad-dns.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-dns
  namespace: lab12
spec:
  dnsPolicy: None
  dnsConfig:
    nameservers:
      - "127.0.0.1"
    searches:
      - lab12.svc.cluster.local
      - svc.cluster.local
      - cluster.local
    options:
      - name: timeout
        value: "1"
      - name: attempts
        value: "1"
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 24Mi
~~~

~~~bash
kubectl apply -f bad-dns.yaml
kubectl wait --for=condition=Ready pod/bad-dns -n lab12 --timeout=120s
kubectl exec -n lab12 bad-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 bad-dns -- timeout 12 nslookup web.lab12.svc.cluster.local.
~~~

Expected: DNS timeout/refused/unreachable; the client may still be Running and Ready. timeout 12 bounds the command even if the DNS tool uses a different timeout mechanism.

Next bypass the failing resolver:

~~~bash
WEB_IP=$(kubectl get svc web -n lab12 -o jsonpath='{.spec.clusterIP}')
DNS_IP=$(kubectl get svc kube-dns -n kube-system -o jsonpath='{.spec.clusterIP}')
kubectl exec -n lab12 bad-dns -- wget -q -T 5 -O - "http://$WEB_IP"
kubectl exec -n lab12 bad-dns -- timeout 12 nslookup web.lab12.svc.cluster.local. "$DNS_IP"
~~~

If these succeed, the network path to the application and to CoreDNS works. The failure is the Pod resolver configuration, not necessarily CoreDNS.

Fix the manifest: change dnsPolicy to ClusterFirst and remove the entire dnsConfig block. Do not try to edit /etc/resolv.conf manually.

~~~bash
nano bad-dns.yaml
kubectl delete pod bad-dns -n lab12
kubectl apply -f bad-dns.yaml
kubectl wait --for=condition=Ready pod/bad-dns -n lab12 --timeout=120s
kubectl exec -n lab12 bad-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 bad-dns -- nslookup web.lab12.svc.cluster.local.
kubectl exec -n lab12 bad-dns -- wget -q -T 5 -O - http://web
kubectl delete -f bad-dns.yaml
~~~

Many Pod spec fields cannot be modified on an existing Pod; recreating this disposable client applies the new resolver configuration. For a real Deployment, correct its Pod template and allow a controlled rollout rather than manually altering containers.

## 8. Reading DNS responses and TTLs

BusyBox nslookup is enough for the required exercises. For an optional more complete diagnostic environment, the Kubernetes v1.35 DNS troubleshooting documentation uses the agnhost image. This may pull a larger image, so use it only when disk and memory capacity are sufficient. Check whether dig is available in the image rather than assume every image provides it.

~~~bash
kubectl run dnsutils -n lab12 --image=registry.k8s.io/e2e-test-images/agnhost:2.39 --restart=Never
kubectl wait --for=condition=Ready pod/dnsutils -n lab12 --timeout=120s
kubectl exec -n lab12 dnsutils -- nslookup kubernetes.default
kubectl exec -n lab12 dnsutils -- sh -c 'command -v dig'
~~~

If dig is present:

~~~bash
kubectl exec -n lab12 dnsutils -- dig web.lab12.svc.cluster.local. A
kubectl exec -n lab12 dnsutils -- dig web.lab12.svc.cluster.local. A +short
kubectl exec -n lab12 dnsutils -- dig _http._tcp.web.lab12.svc.cluster.local. SRV
kubectl exec -n lab12 dnsutils -- dig not-created.lab12.svc.cluster.local. A
kubectl exec -n lab12 dnsutils -- dig web.lab12.svc.cluster.local. A +tcp
~~~

The following is an illustrative abbreviated answer, not captured cluster output:

~~~text
;; ->>HEADER<<- status: NOERROR
;; ANSWER SECTION:
web.lab12.svc.cluster.local.  30  IN  A  10.96.20.18
~~~

Read left to right: DNS name, TTL remaining in seconds, class IN (Internet), record type A, address. +short displays only concise record data; +tcp forces TCP for that query.

| Result | Meaning | Investigation |
|---|---|---|
| NOERROR with answer | Server provided records | Compare address with Service or EndpointSlice |
| NOERROR with no answer | Name exists but requested record type may not exist (NODATA) | Check record type, IP family or available endpoints |
| NXDOMAIN | Queried name does not exist according to server | Check spelling, namespace, Service existence and search domains |
| SERVFAIL | Server could not complete resolution | Check DNS readiness, API synchronization, plugin or upstream issues |
| REFUSED | Server refused query | Check DNS server policy or allowed query zones |
| Timeout | No response arrived within expected time | Check resolver address, network path, port 53, endpoints and policies |

Caching: a DNS answer may remain usable until its TTL expires; applications or resolver libraries can cache independently. Negative results can also be cached. Therefore, changes to a headless Service's endpoints might not appear immediately in every client. Allow convergence and retest instead of immediately restarting CoreDNS.

If dig is absent or the image cannot be pulled, skip these commands; all required learning outcomes are available with BusyBox. Delete the diagnostic Pod afterward (including after a failed pull):

~~~bash
kubectl delete pod dnsutils -n lab12 --ignore-not-found
~~~
## 9. Troubleshooting: DNS can work even when the application is down

### Exercise 7 - Simulate missing backend endpoints

This exercise modifies only our own nginx Deployment. Kubernetes does not remove the normal Service's DNS record when all its backends disappear.

~~~bash
kubectl get svc web -n lab12
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
kubectl exec -n lab12 dns-client -- wget -q -T 5 -O - http://web
kubectl scale deployment web -n lab12 --replicas=0
kubectl get pod -n lab12 -l app=web
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web -o yaml
~~~

Wait until the web Pod has terminated and endpoints are absent or not ready. Then test both names:

~~~bash
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
kubectl exec -n lab12 dns-client -- wget -q -T 5 -O - http://web
kubectl exec -n lab12 dns-client -- timeout 12 nslookup web-headless.lab12.svc.cluster.local.
~~~

Expected results with the standard CoreDNS kubeadm configuration:

| Test | Before scale to zero | After scale to zero |
|---|---|---|
| normal web DNS | ClusterIP | Usually the same ClusterIP |
| HTTP through web | nginx HTML | Failure because no eligible backend |
| headless web DNS | Backend Pod IP | No eligible endpoint address after convergence and cache expiry |

A customized CoreDNS configuration using options such as ignore empty_service may give a different response for an empty Service. Inspect actual configuration. The absence of a headless A record may appear as NXDOMAIN or no usable address, depending on DNS configuration. Do not require a specific status to pass the lab.

The diagnosis is not "DNS is broken." The Deployment was deliberately scaled to zero, so Service endpoint availability is the root issue.

Restore immediately:

~~~bash
kubectl scale deployment web -n lab12 --replicas=1
kubectl rollout status deployment/web -n lab12 --timeout=120s
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web
kubectl exec -n lab12 dns-client -- wget -q -T 5 -O - http://web
~~~

Wait for headless DNS caches to expire if the address has changed. The Deployment may create a Pod with a different IP, while the normal Service keeps the same ClusterIP.

## 10. Optional hands-on Corefile configuration without changing cluster DNS

> **Related lab:** For ConfigMap creation and file mounting, complete [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md). Do not change the shared CoreDNS configuration.

Administrators sometimes configure internal corporate DNS zones, conditional forwarding or static names. Changing the cluster's actual CoreDNS ConfigMap can disrupt every Pod, so we will demonstrate a static record with a separate CoreDNS instance in lab12.

Skip this if the worker nodes have memory pressure or the instructor has reserved capacity for other work. Use the CoreDNS image already selected by your kubeadm cluster; this avoids guessing a release. The custom server is listening inside the cluster only, does not join the cluster DNS Service, does not query the Kubernetes API and is not configured as any other Pod's default resolver. It has no external exposure.

~~~text
Normal cluster DNS (unchanged)          Optional training DNS
kube-system/kube-dns:53                 lab12/training-dns:53
       |                                        |
existing CoreDNS replicas                dedicated CoreDNS Pod:1053
       |                                        |
Kubernetes API and upstream              mounted ConfigMap Corefile
                                          static training.example.test
~~~

Save the following as training-dns-template.yaml. The image name will be substituted in the next step. The reserved documentation IP 192.0.2.10 is intentionally not a real application endpoint; we only resolve the record, not connect to it.

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: training-dns
  namespace: lab12
data:
  Corefile: |
    .:1053 {
      errors
      hosts {
        192.0.2.10 training.example.test
        ttl 30
      }
      cache 30
      reload
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: training-dns
  namespace: lab12
spec:
  replicas: 1
  selector:
    matchLabels:
      app: training-dns
  template:
    metadata:
      labels:
        app: training-dns
    spec:
      automountServiceAccountToken: false
      containers:
        - name: coredns
          image: COREDNS_IMAGE_PLACEHOLDER
          args: ["-conf", "/etc/coredns/Corefile"]
          ports:
            - name: dns-udp
              containerPort: 1053
              protocol: UDP
            - name: dns-tcp
              containerPort: 1053
              protocol: TCP
          readinessProbe:
            tcpSocket:
              port: dns-tcp
            initialDelaySeconds: 2
            periodSeconds: 5
          resources:
            requests:
              cpu: 20m
              memory: 32Mi
            limits:
              memory: 96Mi
          volumeMounts:
            - name: config
              mountPath: /etc/coredns
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: training-dns
---
apiVersion: v1
kind: Service
metadata:
  name: training-dns
  namespace: lab12
spec:
  selector:
    app: training-dns
  ports:
    - name: dns-udp
      port: 53
      targetPort: dns-udp
      protocol: UDP
    - name: dns-tcp
      port: 53
      targetPort: dns-tcp
      protocol: TCP
~~~

The ConfigMap is read-only inside the server container. Port 1053 avoids needing to bind directly to a privileged low port in the server, while the Service exposes the conventional DNS port 53 to internal clients. The readiness probe checks the TCP listener before Service forwarding. Since this demo uses only static hosts records, it does not need an API access token or API permissions. We will cover fine-grained API permissions later.

~~~bash
COREDNS_IMAGE=$(kubectl get deployment coredns -n kube-system -o jsonpath='{.spec.template.spec.containers[0].image}')
echo "$COREDNS_IMAGE"
~~~

Confirm that the value is non-empty and is the CoreDNS image in the existing deployment.

~~~bash
sed "s|COREDNS_IMAGE_PLACEHOLDER|$COREDNS_IMAGE|g" training-dns-template.yaml > training-dns.yaml
kubectl apply -f training-dns.yaml
kubectl rollout status deployment/training-dns -n lab12 --timeout=120s
kubectl logs deployment/training-dns -n lab12 --tail=20
kubectl get svc training-dns -n lab12
~~~

The sed expression replaces only the placeholder in the local manifest; the pipe delimiter avoids escaping slashes in a registry image name. It does not modify the shared CoreDNS deployment.

Query the optional DNS server explicitly:

~~~bash
TRAINING_DNS_IP=$(kubectl get service training-dns -n lab12 -o jsonpath='{.spec.clusterIP}')
kubectl exec -n lab12 dns-client -- nslookup -type=A training.example.test. "$TRAINING_DNS_IP"
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
~~~

The first command should return 192.0.2.10 from the dedicated DNS server. The second uses the client's normal resolver and should still return the nginx Service IP. This proves that the test instance does not replace cluster DNS.

Change the static entry in its isolated ConfigMap:

~~~bash
kubectl edit configmap training-dns -n lab12
~~~

Replace 192.0.2.10 with 192.0.2.20, leave the domain unchanged, and save. Wait a few minutes for kubelet's ConfigMap projection, the server's reload polling and DNS cache expiry. Repeat:

~~~bash
kubectl logs deployment/training-dns -n lab12 --tail=20
kubectl exec -n lab12 dns-client -- nslookup -type=A training.example.test. "$TRAINING_DNS_IP"
~~~

Expected after a successful reload: 192.0.2.20. If it remains unchanged, inspect the ConfigMap and server logs. For this isolated demo only, if needed, perform a controlled restart of training-dns:

~~~bash
kubectl rollout restart deployment/training-dns -n lab12
kubectl rollout status deployment/training-dns -n lab12 --timeout=120s
kubectl exec -n lab12 dns-client -- nslookup -type=A training.example.test. "$TRAINING_DNS_IP"
~~~

This demonstrates static records and a configuration update safely. For real internal domains, conditional forwarding to an authorized corporate resolver or managed DNS is usually preferable to hard-coding IPs in a Corefile. Any shared DNS change needs change review, a known-good backup, a canary or isolated test, validation, and rollback. Do not apply training-dns.yaml to kube-system or point the global CoreDNS Service at the test server.

Clean up this optional instance immediately:

~~~bash
kubectl delete -f training-dns.yaml
~~~

## 11. CKA troubleshooting workflow

Do not begin by editing the Corefile or restarting every Pod. First determine the scope of the issue: a single application, a single namespace, one node, all Pods, or external domains only.

~~~text
Name resolution fails or HTTP cannot connect
                   |
                   v
          Is the client Pod Ready?
             | no          | yes
   Events / scheduling     v
                       Check resolv.conf
                             |
                             v
              Query exact Service FQDN
                      |               |
                DNS resolves        DNS fails
                      |               |
                      v               v
          Test HTTP by IP/name      Test known-good
          Check Service ports       kubernetes.default
          and ready endpoints             |
                                +---------+---------+
                                | works             | fails
                                v                   v
                     Check target Service       Check kube-dns
                     and namespace             Service, endpoints,
                     or record type            CoreDNS Pods/logs
                                |
                                v
                      Compare from another Pod
                      and test direct DNS IP
~~~

### Scenario A - Service works in the same namespace but not another

Symptoms: nslookup web returns an address in lab12 but not from lab12-other.

~~~bash
kubectl get svc -A | grep web
kubectl exec -n lab12-other dns-other -- cat /etc/resolv.conf
kubectl exec -n lab12-other dns-other -- nslookup web.lab12.svc.cluster.local.
~~~

Likely root cause: short-name search uses the client's namespace. Use a qualified Service name or FQDN. This is not by itself a CoreDNS outage.

### Scenario B - DNS returns an IP but HTTP returns no response

~~~bash
kubectl get svc web -n lab12 -o yaml
kubectl get pods -n lab12 -l app=web -o wide
kubectl get endpointslices -n lab12 -l kubernetes.io/service-name=web -o yaml
kubectl describe deployment web -n lab12
kubectl logs deployment/web -n lab12 --tail=20
~~~

Confirm Service selector, port, targetPort, Pod readiness, application listener and endpoint availability. If the Service name resolves correctly, search application connectivity and networking issues. [Lab 11](Lab_11_Kubernetes_Services.md) covers Service behavior in detail.

### Scenario C - One Pod cannot resolve anything

~~~bash
kubectl get pod dns-client -n lab12 -o wide
kubectl exec -n lab12 dns-client -- cat /etc/resolv.conf
kubectl get pod dns-client -n lab12 -o yaml
kubectl exec -n lab12 dns-client -- nslookup kubernetes.default.svc.cluster.local.
kubectl exec -n lab12-other dns-other -- nslookup kubernetes.default.svc.cluster.local.
~~~

Compare working and failing Pods. Search for dnsPolicy, dnsConfig, incorrect resolver IP or node-specific behavior. If other Pods resolve names, avoid disrupting the shared DNS component.

### Scenario D - All Pods fail internal DNS lookups

~~~bash
kubectl get deployment coredns -n kube-system
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get svc kube-dns -n kube-system -o yaml
kubectl get endpointslice -n kube-system -l kubernetes.io/service-name=kube-dns -o yaml
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
kubectl get configmap coredns -n kube-system -o yaml
kubectl get events -n kube-system --sort-by=.metadata.creationTimestamp
~~~

Check readiness of DNS backends, Service selector and both port 53 protocols. If CoreDNS reports problems synchronizing with the API, inspect API access and errors. An upstream timeout does not automatically prove an internal Kubernetes record is missing. Network policies can also block DNS; their creation and enforcement are covered in the next lab, so do not add or change them here.

### Scenario E - Internal lookups work, external lookups fail

~~~bash
kubectl exec -n lab12 dns-client -- nslookup kubernetes.default.svc.cluster.local.
kubectl exec -n lab12 dns-client -- timeout 15 nslookup example.com.
kubectl get configmap coredns -n kube-system -o jsonpath='{.data.Corefile}'
echo
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
~~~

On Ubuntu 24.04, the host may use systemd-resolved, and /etc/resolv.conf can be connected to a loopback stub resolver. If an administrator suspects forwarding loops, compare node DNS settings and the kubelet resolver file configuration on the relevant node, without editing it:

~~~bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
resolvectl status
sudo grep -E 'clusterDNS|clusterDomain|resolvConf' /var/lib/kubelet/config.yaml
~~~

These host commands are for the Ubuntu node shell, not for a container. The node whose CoreDNS Pod is running may matter. In a kubeadm environment, the kubelet's resolvConf setting may point at the non-stub resolver file, commonly /run/systemd/resolve/resolv.conf. Inspect the actual values. Do not overwrite host resolver files or change the upstream resolver blindly. In AWS, VPC DNS configuration, its resolver availability and network connectivity may also be relevant.

### Fast decision table

| Symptom | Likely area | Next useful action |
|---|---|---|
| Wrong namespace only | Search names/namespace | Resolve exact FQDN |
| Name does not exist | Service/name | get svc in correct namespace |
| Normal Service DNS works, HTTP fails | Backend/port/application | get EndpointSlices; verify targetPort |
| Headless answer disappears | No eligible backend or caches | get pods and EndpointSlices |
| Nameserver 127.0.0.1 inside ordinary Pod | Misconfigured Pod DNS | inspect dnsPolicy/dnsConfig |
| kube-dns has no ready endpoints | DNS workload readiness/selector | describe CoreDNS Pods and Service |
| DNS query times out across clients | Port 53 path or DNS availability | directly query DNS IP and inspect components |
| External failures only | Forwarding/upstream | inspect Corefile and node/VPC DNS |
| DNS answer differs from earlier observation | TTL/cache or endpoint changes | compare current records and wait for expiry |

## 12. Independent CKA-style practice (40 marks)

Use your existing lab topology. Attempt the exercises without looking at the guided procedure first. All changes must be restricted to lab12 and lab12-other. Do not create cloud resources or change shared CoreDNS.

### Task 1 - Inspect cluster DNS (8 marks)

1. Find the DNS Service in kube-system and record its IP and both DNS protocols (3).
2. Find the CoreDNS Pods and their image (3).
3. Identify the cluster DNS domain from actual Corefile or Pod resolver configuration (2).

Pass criterion: correct object names, namespace, IP, port and domain; no edits to kube-system.

### Task 2 - Diagnose cross-namespace service discovery (8 marks)

1. From dns-other, resolve the web Service in lab12 using a fully-qualified name (3).
2. Show the returned IP equals its ClusterIP (2).
3. Fetch the nginx page from dns-other and explain why web alone is insufficient (3).

### Task 3 - Headless discovery (8 marks)

1. Confirm or create web-headless with clusterIP None and matching selector (3).
2. Resolve its exact DNS name (2).
3. Compare the answer to the backend Pod IP and explain the distinction from normal Service DNS (3).

### Task 4 - DNS policy incident (8 marks)

1. Create a new disposable Pod named practice-dns whose dnsPolicy is None, with 127.0.0.1 configured as its resolver (2).
2. Prove the namespace's normal clients can resolve the name while practice-dns cannot (2).
3. Fix the manifest to use ClusterFirst, recreate the Pod and confirm successful DNS resolution (4).

### Task 5 - Service-down incident (8 marks)

1. Scale web down to zero and distinguish normal Service DNS from application availability (3).
2. Verify lack of ready endpoints (2).
3. Restore one replica and successful HTTP response (3).

### Compact answer guide

~~~bash
# 1
kubectl get svc kube-dns -n kube-system
kubectl get pod -n kube-system -l k8s-app=kube-dns -o wide
kubectl get deploy coredns -n kube-system -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl get cm coredns -n kube-system -o jsonpath='{.data.Corefile}'

# 2
kubectl exec -n lab12-other dns-other -- nslookup web.lab12.svc.cluster.local.
kubectl get svc web -n lab12
kubectl exec -n lab12-other dns-other -- wget -q -T 5 -O - http://web.lab12

# 3
kubectl get svc web-headless -n lab12
kubectl exec -n lab12 dns-client -- nslookup web-headless.lab12.svc.cluster.local.
kubectl get pods -n lab12 -l app=web -o wide

# 4 use the manifest pattern in Exercise 6C; name it practice-dns
# Recreate with corrected dnsPolicy
kubectl exec -n lab12 practice-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 practice-dns -- nslookup web.lab12.svc.cluster.local.
kubectl delete pod practice-dns -n lab12 --ignore-not-found

# 5
kubectl scale deploy web -n lab12 --replicas=0
kubectl get endpointslice -n lab12 -l kubernetes.io/service-name=web
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local.
kubectl scale deploy web -n lab12 --replicas=1
kubectl rollout status deploy/web -n lab12 --timeout=120s
kubectl exec -n lab12 dns-client -- wget -q -T 5 -O - http://web
~~~

During practice, also test HTTP while scaled to zero and wait for old endpoints to terminate before interpreting the result. The answers are examples; other equivalent correct commands are acceptable.

## 13. Quick reference and exam workflow

| Command | Purpose |
|---|---|
| kubectl get svc kube-dns -n kube-system | Find cluster DNS Service |
| kubectl get endpointslice -n kube-system -l kubernetes.io/service-name=kube-dns | Check DNS backend endpoints |
| kubectl get cm coredns -n kube-system -o yaml | Read CoreDNS configuration |
| kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50 | See recent DNS logs |
| kubectl exec -n NS POD -- cat /etc/resolv.conf | Inspect client resolver |
| kubectl exec -n NS POD -- nslookup NAME | Query from inside the cluster |
| kubectl exec -n NS POD -- nslookup NAME DNS_IP | Ask a particular DNS server |
| kubectl exec -n NS POD -- wget -q -T 5 -O - http://NAME | Test DNS plus HTTP connectivity |
| kubectl get svc -n NS | Check application Service and IP |
| kubectl get endpointslice -n NS -l kubernetes.io/service-name=NAME | Check backend discovery |
| kubectl explain pod.spec.dnsPolicy | Find policy field documentation |
| kubectl explain pod.spec.dnsConfig | Find nameserver, searches and options fields |
| kubectl explain pod.spec.hostAliases | Find Pod-local hosts entries |
| kubectl explain service.spec.clusterIP | Find ClusterIP/headless Service field |

NS, POD, NAME and DNS_IP are placeholders. In an exam, first read the required context and namespace. Avoid spending time installing additional DNS packages when a small existing client is sufficient. Read status and events before editing; apply the smallest change that solves the stated problem.

## 14. Knowledge check

1. Why does an application need DNS if Kubernetes Service IPs are stable?
2. Why is the Service named kube-dns even when the implementation is CoreDNS?
3. What role does kubelet play in Pod DNS?
4. Which port and protocols are used by DNS?
5. Why can web resolve in one namespace and fail in another?
6. What is the role of the trailing dot in an FQDN?
7. What is the difference between A and AAAA?
8. What does an SRV record contain?
9. Why does a headless Service return Pod addresses?
10. Why might a DNS record still exist when a normal Service has no ready endpoints?
11. What is TTL and how can it affect discovery after a change?
12. How is a CNAME different from a proxy?
13. What is the default dnsPolicy on a normal Pod?
14. What does dnsPolicy Default mean?
15. How do hostAliases differ from DNS records?
16. What is the difference between NXDOMAIN and a timeout?
17. Why should we test a known-good internal name before restarting DNS?
18. Why might external queries fail while internal names succeed?
19. Can a DNS lookup prove that an HTTP service is healthy?
20. What is the safe approach to modifying a shared Corefile?

Answers:

1. Names decouple applications from specific IP values and simplify service discovery.
2. kube-dns is the established Service name used for Kubernetes cluster DNS.
3. Kubelet generates DNS settings for Pod containers according to policy and cluster/node configuration.
4. Port 53, UDP and TCP.
5. Most clients search their own namespace first; use a qualified name for the other namespace.
6. Marks an absolute name and avoids search suffix expansion.
7. A contains IPv4; AAAA contains IPv6.
8. Target name, port, priority and weight.
9. It has no virtual ClusterIP, so DNS provides eligible endpoint addresses.
10. CoreDNS generally derives normal Service records from the Service object's IP, not backend health.
11. A cache lifetime; previous positive or negative answers may persist until expiration.
12. CNAME provides a DNS name alias and does not forward application traffic.
13. ClusterFirst.
14. Inherit node-configured DNS settings.
15. hostAliases creates Pod-local hosts file entries, not shared DNS records.
16. NXDOMAIN is a response indicating a nonexistent name; timeout is lack of a timely response.
17. To distinguish a target-specific failure from a wider cluster DNS problem.
18. External resolution often relies on upstream forwarding, unlike internal Kubernetes records.
19. No; check the Service, endpoints, port and application protocol separately.
20. Back up, review, test in isolation, validate and plan rollback. Do not modify shared DNS during practice.

## 15. Cleanup

Remove the two lab namespaces only if they belong to this exercise and contain no unrelated work.

~~~bash
kubectl get all -n lab12
kubectl get all -n lab12-other
kubectl get configmaps -n lab12
kubectl delete namespace lab12 lab12-other
kubectl get namespaces
kubectl get nodes
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get svc kube-dns -n kube-system
~~~

The namespace deletion removes the lab's namespaced workloads, Services and configuration. It must not delete default, kube-system or unrelated namespaces. The existing CoreDNS configuration and replicas remain unchanged. Local YAML files stay in ~/cka-labs/lab12 for future practice.

**Next lab:** Kubernetes Network Policies ([Lab 13](Lab_13_Kubernetes_Network_Policies.md)), building upon Services and DNS.

## Official documentation and further reading

References verified against the Kubernetes v1.35 documentation and CoreDNS plugin documentation. DNS behavior may vary with the resolver library, CNI, cluster domain, CoreDNS configuration, and exact Kubernetes add-on version. Use the installed image and observed configuration for your cluster.

- Kubernetes DNS records and Pod DNS policies: https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- Kubernetes DNS troubleshooting: https://v1-35.docs.kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- CoreDNS configuration and custom nameservers: https://v1-35.docs.kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/
- Services and Service discovery: https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/service/
- Pod hosts aliases: https://v1-35.docs.kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/
- CoreDNS kubernetes plugin: https://coredns.io/plugins/kubernetes/
- CoreDNS hosts plugin: https://coredns.io/plugins/hosts/
- CoreDNS reload plugin: https://coredns.io/plugins/reload/
- CoreDNS cache plugin: https://coredns.io/plugins/cache/
- CoreDNS forward plugin: https://coredns.io/plugins/forward/