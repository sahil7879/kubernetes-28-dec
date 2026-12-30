# Lab 13 — Kubernetes Network Policies with Calico

## Overview
After Lab 11 Services and Lab 12 DNS (or the DNS part of Lab 11), use the existing Calico CNI to enforce Pod network policy. Kubernetes NetworkPolicy is a layer 3/4 allow-list; it is not a firewall for Internet URLs. Ingress means traffic entering selected Pods; egress means leaving them. Policies are additive and a connection must be allowed by both source egress and destination ingress when isolated.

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

Wait for Running/Ready. Only one nginx backend and three idle BusyBox clients. If pressure, run clients one at a time. Test default open communication:

~~~bash
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-app denied -- wget -q -T 3 -O - http://backend
kubectl exec -n lab13-other external -- wget -q -T 3 -O - http://backend.lab13-app.svc.cluster.local
~~~

Expected: all return HTML. Note that DNS resolves the Service to its virtual IP while Calico enforces network policy on endpoint Pods.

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

## Exercise 3 — Permit frontend label only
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

## Exercise 5 — Egress and DNS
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
kubectl exec -n lab13-app allowed -- nslookup backend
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
kubectl exec -n lab13-app allowed -- nslookup backend
kubectl exec -n lab13-app allowed -- wget -q -T 3 -O - http://backend
~~~

Expected succeeds after convergence on our kubeadm + Calico configuration. If DNS fails, check resolv.conf, CoreDNS EndpointSlices, policy selectors and CNI service handling. Other DNS configurations (e.g. NodeLocal DNSCache) need different allowances.

## Practice
1. Deny all ingress to backend then allow only frontend Pods on TCP/80.
2. Allow only external Pods from lab13-other that have role=approved; initially access fails, then label external and verify.
3. Explain why DNS requires separate egress allowance and TCP as well as UDP.
4. Create default-deny both directions in a disposable namespace; add narrow rules.
Never apply these examples to kube-system or another participant namespace.

## Cleanup
~~~bash
kubectl delete ns lab13-app lab13-other
kubectl get netpol -A
~~~

Reference: https://kubernetes.io/docs/concepts/services-networking/network-policies/



