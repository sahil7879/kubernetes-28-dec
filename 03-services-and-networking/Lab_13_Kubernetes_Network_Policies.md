# Lab 13 — Kubernetes Network Policies with Calico

**Environment:** Kubernetes v1.35, Ubuntu 24.04, kubeadm, containerd, Calico; one t3.medium control plane and two t3.micro workers.  
**Goal:** Prove what traffic is permitted, progressively isolate an application and troubleshoot connectivity.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Calico CNI installed.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Labels and namespace basics.
- [Lab 11 - Services](Lab_11_Kubernetes_Services.md) — Services.
- [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS queries.

**Related topics / optional prerequisites:**

- [Lab 15 - Ingress with NGINX and Helm](Lab_15_Ingress_with_NGINX_and_Helm.md) — Distinguish policy ingress from HTTP Ingress.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — Authorization is not network filtering.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Network connectivity troubleshooting.

[Back to the lab library](../README.md)

## 1. Why NetworkPolicy?

Consider a banking application consisting of a frontend, payment API and a transaction database. Namespace separation alone does not prevent another Pod from trying to access the database. A compromised unrelated Pod should not be able to connect to sensitive backends.

~~~text
Before policy                         After policy
frontend ----> payment API            frontend ----> payment API
other -------> payment API            other -------X payment API
payment API -> database               payment API -> database
other -------> database               other -------X database
~~~

We use nginx as our mock API and BusyBox as clients, with no database/external service. Standard Kubernetes NetworkPolicy defines L3/L4 connection rules; it is not URL filtering, encryption, user authorization or a host firewall.

| Mechanism | Responsibility |
|---|---|
| AWS Security Group | Network access to EC2 interfaces |
| Kubernetes Service | Stable backend discovery and forwarding |
| NetworkPolicy | Pod-level allowed connections |
| Application authentication | Which users may perform operations |

~~~text
kubectl apply -> Kubernetes API -> Calico watches API
                                     |
                                     v
                            node data-plane rules
                                     |
  source Pod -> Service forwarding -> destination Pod
  egress check                        ingress check
~~~

A CNI which supports policy enforcement is necessary; merely creating the object does not guarantee protection. Inspect the existing Calico installation (do not reinstall it).

~~~bash
kubectl get nodes
kubectl get daemonsets -A
kubectl get pods -A | grep -E 'calico|tigera'
kubectl get networkpolicy -A
kubectl api-resources | grep -i networkpolic
~~~

Calico agents should be healthy on the relevant nodes. Actual namespace depends on installation method. Calico-specific policy APIs can also have additional ordering and behavior; this lab uses only standard networking.k8s.io/v1. If a cluster has custom Calico policies, consult the administrator when baseline results differ.

### Understand isolation and rule logic

Ingress is traffic entering a Pod, egress is traffic leaving it. These directions are distinct from the Ingress API resource in [Lab 15](Lab_15_Ingress_with_NGINX_and_Helm.md). Pods are initially non-isolated for each direction unless selected by a policy covering it. Once isolated, the union of applicable allowed connections determines what is permitted. A standard deny-all policy does not override an explicit allow. Reply traffic for a permitted connection is implicitly allowed.

| Source egress | Destination ingress | Connection |
|---|---|---|
| Allowed/not isolated | Allowed/not isolated | Permitted by these policies |
| Denied | Allowed | Blocked |
| Allowed | Denied | Blocked |
| Denied | Denied | Blocked |

- metadata.namespace scopes the policy to selected Pods in that namespace.
- spec.podSelector selects protected Pods, not their peers.
- policyTypes specifies which directions are isolated.
- ingress.from and egress.to specify allowed peers.
- ports specifies destination ports and protocols.
- Rules within a direction are additive. In a single rule, peer and port restrictions both need to match.
- A namespaceSelector and podSelector within the same peer are AND; separate peers are OR.
- ipBlock selects a CIDR, usually external destinations. Pod IPs are dynamic; prefer selectors for workloads.
- NetworkPolicy governs TCP, UDP and SCTP connections; behavior for other protocols varies. Do not use ping to prove HTTP connectivity.

### Preparation

Run all commands in the control plane's Ubuntu Bash shell. Use separate namespaces and never modify kube-system, default, Calico settings or another participant's resources.

~~~bash
mkdir -p ~/cka-labs/lab13
cd ~/cka-labs/lab13
~~~

If namespaces already exist, verify they belong to you and inspect earlier policies. The 1 GiB micro workers are constrained; keep one nginx replica, and temporarily remove unused clients if scheduling fails. Wait for the policy to converge after each change and test with new short-lived HTTP connections. Existing connection behavior after policy updates can vary.

## Overview
After [Lab 11](Lab_11_Kubernetes_Services.md) Services and [Lab 12](Lab_12_CoreDNS_and_Kubernetes_DNS.md) DNS (or the DNS part of [Lab 11](Lab_11_Kubernetes_Services.md)), use the existing Calico CNI to enforce Pod network policy. Kubernetes NetworkPolicy is a layer 3/4 allow-list; it is not a firewall for Internet URLs. Ingress means traffic entering selected Pods; egress means leaving them. Policies are additive and a connection must be allowed by both source egress and destination ingress when isolated.

## Exercise 1 — Build a small topology

~~~bash
kubectl create ns lab13-app
kubectl create ns lab13-other
kubectl label ns lab13-other training-access=allowed
kubectl create deployment backend -n lab13-app --image=nginx:stable-alpine
kubectl set resources deployment backend -n lab13-app --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment backend -n lab13-app --port=80
kubectl run allowed -n lab13-app --image=busybox:1.37 --labels=role=frontend --command -- sleep 3600
kubectl run denied -n lab13-app --image=busybox:1.37 --labels=role=other --command -- sleep 3600
kubectl run external -n lab13-other --image=busybox:1.37 --command -- sleep 3600
kubectl get pods -A -o wide
~~~

Wait for Running/Ready using these commands:
~~~bash
kubectl rollout status deploy/backend -n lab13-app --timeout=120s
kubectl wait --for=condition=Ready pod/allowed pod/denied -n lab13-app --timeout=120s
kubectl wait --for=condition=Ready pod/external -n lab13-other --timeout=120s
~~~
 Only one nginx backend and three idle BusyBox clients. If pressure, run clients one at a time. Test default open communication:

~~~bash
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-app denied -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app.svc.cluster.local
~~~

Expected: all return HTML. Note that DNS resolves the Service to its virtual IP while Calico enforces network policy on endpoint Pods.

### Read the initial topology and verify labels

~~~text
lab13-app                    lab13-other (training-access=allowed)
allowed: role=frontend       external
denied:  role=other             |
        |    |                  |
        +----+------------------+
                  |
          backend Service:80
                  |
          nginx app=backend
~~~

~~~bash
kubectl get pods -n lab13-app --show-labels
kubectl get pods -n lab13-other --show-labels
kubectl get ns lab13-app lab13-other --show-labels
kubectl get endpointslice -n lab13-app -l kubernetes.io/service-name=backend
~~~

The client names do not determine access; labels do. External is a Pod in another namespace, not the Internet. All three initial HTTP tests must work. Use your actual cluster DNS suffix if different.

## Exercise 2 — Default deny ingress for backend
Create deny.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-backend
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress: []
~~~

~~~bash
kubectl apply -f deny.yaml
kubectl get netpol -n lab13-app
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
~~~

Expected: timeout or failure after policy converges. Only backend Pods are isolated. Note ingress: [] allows nothing, while ingress: [{}] allows everything. An empty podSelector selects all Pods in the policy's namespace.

### Verify the deny behavior separately from DNS

~~~bash
kubectl exec -n lab13-app allowed -- timeout 12 nslookup backend
kubectl exec -n lab13-app denied -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app
kubectl describe netpol deny-backend -n lab13-app
~~~

DNS still resolves but both HTTP tests fail after convergence. Only backend ingress is isolated. Actual TCP tests prove enforcement rather than merely successful apply.

## Exercise 3 — Permit frontend label only

> **Related lab:** Review labels/selectors from [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) before applying policy.
Create allow.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 80
~~~

~~~bash
kubectl apply -f allow.yaml
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-app denied -- wget -q -T 3 -O - http://backend
~~~

First succeeds; second fails. Policies are additive; deny-backend does not override the positive allow rule. port 80 is the destination Pod's port.

## Exercise 4 — Permit a selected namespace
Create allow-namespace.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-namespace
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          training-access: allowed
    ports:
    - protocol: TCP
      port: 80
~~~

~~~bash
kubectl apply -f allow-namespace.yaml
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app.svc.cluster.local
~~~

Expected: works. Within one from item, namespaceSelector and podSelector combine with AND; separate list items are OR. For a selected client in a selected namespace put both selectors in one item. ipBlock with cidr and optional except allows IP ranges, typically for external destinations; behavior around NAT can depend on the implementation. Do not rely on ipBlock to identify Pods.

### Exercise 4B - AND versus OR: scope access to approved Pods

The previous allow-namespace rule is broader than intended for this scenario. A narrow allow does not override it; remove it first.

~~~bash
kubectl delete -f allow-namespace.yaml
~~~

Create allow-approved.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-approved
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              training-access: allowed
          podSelector:
            matchLabels:
              role: approved
      ports:
        - protocol: TCP
          port: 80
~~~

~~~bash
kubectl apply -f allow-approved.yaml
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app
kubectl label pod external -n lab13-other role=approved
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app
kubectl label pod external -n lab13-other role-
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app
~~~

Expected after convergence: fail, succeed, fail. The local allowed client still succeeds via allow-frontend. The policy uses one peer with two conditions (AND). An additional dash before podSelector would make separate peers (OR) and grant access to all Pods in selected namespaces OR approved Pods in the policy's namespace. Security labels should be managed by authorized operators.

~~~text
one from peer                   two separate peers
namespace = allowed             namespace = allowed
       AND                              OR
role = approved                 role = approved (local namespace)
      narrow                           broader
~~~

## Exercise 5 — Egress and DNS

> **Related lab:** Complete the lookup and CoreDNS inspection exercises in [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md) before blocking DNS traffic.
Create deny-egress.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: isolate-frontend-egress
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      role: frontend
  policyTypes: [Egress]
  egress: []
~~~

~~~bash
kubectl apply -f deny-egress.yaml
kubectl exec -n lab13-app allowed -- timeout 12 nslookup backend
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
~~~

DNS and HTTP fail; ingress allow alone is insufficient. Inspect CoreDNS labels:

~~~bash
kubectl get pods -n kube-system -l k8s-app=kube-dns --show-labels
~~~

Create allow-egress.yaml (the standard kubeadm CoreDNS label is k8s-app=kube-dns; substitute actual label if different):

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-egress
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      role: frontend
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  - to:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 80
~~~

~~~bash
kubectl apply -f allow-egress.yaml
kubectl exec -n lab13-app allowed -- timeout 12 nslookup backend
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
~~~

Expected succeeds after convergence on our kubeadm + Calico configuration. If DNS fails, check resolv.conf, CoreDNS EndpointSlices, policy selectors and CNI service handling. Other DNS configurations (e.g. NodeLocal DNSCache) need different allowances.

### Exercise 5B - Separate egress to DNS and application

After allow-egress.yaml is applied, test direct endpoint connectivity without a lookup.

~~~bash
BACKEND_IP=$(kubectl get pod -n lab13-app -l app=backend -o jsonpath='{.items[0].status.podIP}')
echo "$BACKEND_IP"
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - "http://$BACKEND_IP"
kubectl exec -n lab13-app allowed -- timeout 12 nslookup backend
kubectl describe netpol allow-frontend-egress -n lab13-app
kubectl exec -n lab13-app allowed -- cat /etc/resolv.conf
~~~

If direct IP works but name lookup fails, inspect DNS egress. If direct IP works but the Service does not, examine Service forwarding. Inspect CoreDNS labels and the automatically assigned namespace label kubernetes.io/metadata.name. Normal Calico with kube-proxy should enforce endpoint-based allowances; service translation and alternatives such as NodeLocal DNSCache can differ. Do not solve an outage by granting all egress blindly.

## Exercise 6 - Default deny both directions

Apply a namespace-wide baseline to lab13-app only. Existing explicit allow rules remain valid.

Save baseline.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: baseline
  namespace: lab13-app
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress: []
  egress: []
~~~

~~~bash
kubectl apply -f baseline.yaml
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-app denied -- timeout 12 nslookup backend
kubectl get netpol -n lab13-app
~~~

Expected: allowed still works because it has explicit DNS and backend egress plus allowed destination ingress. denied cannot resolve DNS because it has no allowance. Backend replies to a permitted connection do not need a reverse egress rule.

Add a DNS-only allowance for all lab13-app Pods. Save dns-only.yaml:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: dns-only
  namespace: lab13-app
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
~~~

~~~bash
kubectl apply -f dns-only.yaml
kubectl exec -n lab13-app denied -- timeout 12 nslookup backend
kubectl exec -n lab13-app denied -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
~~~

Now denied resolves DNS but cannot access the backend; allowed remains successful. This is least privilege in action.

### Other policy mechanisms: IP ranges and named ports

Example only: permit approved external client workloads to access TCP/443 in part of a reserved demonstration CIDR. Do not apply to real workloads or connect to the documentation address.

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example-external-range
  namespace: lab13-app
spec:
  podSelector:
    matchLabels:
      role: approved-external-client
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 192.0.2.0/24
            except:
              - 192.0.2.128/25
      ports:
        - protocol: TCP
          port: 443
~~~

ipBlock supports CIDR and except. NAT handling can differ between implementations. If destination Pods declare named container ports, a policy can use a matching port name; this lab's imperative nginx Deployment has no declared named port, so use numeric 80. Standard NetworkPolicy cannot match an Internet hostname or HTTP path.

## Troubleshooting workflow

~~~text
HTTP fails
   |
   +--> DNS resolves? -- no --> resolver and DNS egress
   |
   yes
   +--> Ready Service endpoints? -- no --> selectors/readiness
   |
   yes
   +--> Source egress allows? -- no --> selecting egress rules
   |
   yes
   +--> Destination ingress allows? -- no --> selecting ingress rules
   |
   yes
   +--> Check actual destination port, CNI, node and app
~~~

| Symptom | Likely issue | Check |
|---|---|---|
| Rule applied but traffic unchanged | wrong selector, other allow, missing enforcement | all policies, labels, CNI |
| Same namespace works, cross namespace fails | peer namespace scope | namespaceSelector and namespace labels |
| Unapproved client works | broad allow or OR error | remove broad rules, compare YAML |
| DNS fails after deny egress | DNS port/peer not allowed | resolv.conf, DNS labels, TCP and UDP |
| DNS succeeds but HTTP fails | ports, endpoints, egress or ingress | direct IP, EndpointSlices and policies |
| Unexpected behavior after change | convergence or established connections | retest new HTTP request |
| Wrong workload isolated | broad podSelector or wrong namespace | describe and selector inspection |

~~~bash
kubectl get netpol -n lab13-app -o yaml
kubectl get pods -n lab13-app --show-labels
kubectl get ns lab13-app lab13-other --show-labels
kubectl get endpointslice -n lab13-app -l kubernetes.io/service-name=backend
kubectl explain networkpolicy.spec
kubectl explain networkpolicy.spec.ingress.from
kubectl explain networkpolicy.spec.egress.to
~~~

Do not use port-forward as proof of ordinary Pod-to-Pod policy enforcement. Test from a representative client Pod.

## Independent CKA-style assessment (40 marks)

1. Isolate backend ingress without affecting other Pods (8).
2. Permit only role=frontend on TCP/80; prove allowed/denied connections (8).
3. Permit only approved Pods in the allowed namespace using one AND peer; remove broad policies (8).
4. Isolate frontend egress, allow only DNS and backend HTTP, verify both (8).
5. Diagnose a label or port mismatch using get, describe, and a connectivity test (8).

Use exercises 2, 3, 4B and 5 as answer patterns. Each task passes only when actual tests and policy scope match its requirements, not merely when apply succeeds.

## Knowledge check

1. Does a namespace isolate network traffic? No.
2. Who enforces the rules? A compatible network plugin, such as Calico.
3. Does default-deny override another allow? No; standard rules are additive.
4. When are namespaceSelector and podSelector AND? Within the same peer.
5. Does destination ingress permission guarantee connectivity? No; source egress may also be isolated.
6. Why allow TCP and UDP 53? DNS can use both.
7. Can a successful lookup prove HTTP availability? No.
8. Does NetworkPolicy filter HTTP URLs? No.
9. Why prefer workload labels to IP ranges for Pods? Pod IPs change.
10. What does podSelector: {} select? All Pods in the policy namespace.
11. Difference between ingress: [] and ingress: [{}]? Nothing allowed versus all ingress allowed by that rule.
12. Why test fresh connections? Existing connection handling can differ after policy updates.

## Practice
1. Deny all ingress to backend then allow only frontend Pods on TCP/80.
2. Repeat AND-selector exercise after removing broader namespace allowance; initially access fails, then label external and verify.
3. Explain why DNS requires separate egress allowance and TCP as well as UDP.
4. Create default-deny both directions in a disposable namespace; add narrow rules.
Never apply these examples to kube-system or another participant namespace.

## Cleanup
~~~bash
kubectl delete ns lab13-app lab13-other
kubectl get netpol -A
~~~

References: https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/network-policies/ ; https://docs.tigera.io/calico/latest/about/kubernetes-training/about-network-policy
Next: [Lab 14](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) - Helm and Kustomize.



