# Lab 12 — CoreDNS and Kubernetes DNS

## Overview
Teach immediately after Services and before NetworkPolicy. CoreDNS watches the Kubernetes API and resolves Service names. We use kubeadm's cluster.local domain; inspect actual values if changed. Do not edit the shared CoreDNS configuration for the main lab.

## Exercise 1 — Inspect CoreDNS components
~~~bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get svc kube-dns -n kube-system
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
kubectl get configmap coredns -n kube-system -o yaml
kubectl logs -n kube-system deployment/coredns --tail=20
~~~

CoreDNS instances normally form a Deployment; kube-dns is a stable ClusterIP Service; endpoints identify the DNS Pods. Corefile is the plugin configuration. Typical plugins: kubernetes for cluster records, forward for external upstream DNS, cache for speed, errors/log for diagnostics, health/ready for status. Read the actual configuration; do not assume every plugin exists.

## Exercise 2 — Resolve services across namespaces
~~~bash
kubectl create ns lab12
kubectl create ns lab12-other
kubectl create deployment web -n lab12 --image=nginx:stable-alpine
kubectl set resources deploy web -n lab12 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment web -n lab12 --port=80
kubectl run dns-client -n lab12 --image=busybox:1.37 --command -- sleep 3600
kubectl run dns-other -n lab12-other --image=busybox:1.37 --command -- sleep 3600
kubectl get pods -n lab12
kubectl get pods -n lab12-other
~~~

Wait for Ready. Inspect resolver:

~~~bash
kubectl exec -n lab12 dns-client -- cat /etc/resolv.conf
kubectl exec -n lab12 dns-client -- nslookup web
kubectl exec -n lab12 dns-client -- nslookup web.lab12
kubectl exec -n lab12 dns-client -- nslookup web.lab12.svc.cluster.local
kubectl exec -n lab12-other dns-other -- nslookup web.lab12.svc.cluster.local
kubectl exec -n lab12-other dns-other -- nslookup web
kubectl get svc web -n lab12
~~~

Short names resolve in own namespace; other namespaces use service.namespace or FQDN. A trailing dot specifies an absolute DNS name. Search domains and ndots control resolver search behavior. Expected short name in lab12-other does not find the lab12 Service (unless another same-name Service exists there).

~~~bash
kubectl exec -n lab12-other dns-other -- wget -q -T 5 -O - http://web.lab12
~~~

DNS success does not prove HTTP success. This confirms application traffic too.

## Exercise 3 — Headless Service and endpoint DNS
~~~bash
kubectl expose deployment web -n lab12 --name=web-headless --port=80 --cluster-ip=None
kubectl get svc,endpointslices -n lab12
kubectl exec -n lab12 dns-client -- nslookup web-headless.lab12.svc.cluster.local
kubectl get pods -n lab12 -o wide
~~~

A normal Service returns ClusterIP; headless Service returns backend Pod IPs, allowing direct discovery. StatefulSet plus a governing headless Service provides stable per-Pod DNS names; see Lab 18. The simple Deployment Pod names are not stable.

## Exercise 4 — DNS policy and custom aliases
Create custom-dns.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-dns
  namespace: lab12
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    searches:
    - training.example
  hostAliases:
  - ip: "127.0.0.1"
    hostnames:
    - local-training.example
  containers:
  - name: client
    image: busybox:1.37
    command: [sh, -c, "sleep 3600"]
~~~

~~~bash
kubectl apply -f custom-dns.yaml
kubectl exec -n lab12 custom-dns -- cat /etc/resolv.conf
kubectl exec -n lab12 custom-dns -- cat /etc/hosts
kubectl exec -n lab12 custom-dns -- nslookup web
~~~

hostAliases affects /etc/hosts in this Pod, not CoreDNS records; nslookup directly queries DNS so won't necessarily use /etc/hosts. Default uses node resolver; ClusterFirst uses cluster DNS; ClusterFirstWithHostNet suits hostNetwork Pods; None requires explicit DNS config. Use ClusterFirst for ordinary Pods.

## Exercise 5 — Optional dig and DNS troubleshooting
If instructor-approved, use a short-lived test image containing dig (example Kubernetes DNS utils image; check image availability first):

~~~bash
kubectl run dnsutils -n lab12 --image=registry.k8s.io/e2e-test-images/dnsutils:1.3 --restart=Never --command -- sleep 600
kubectl exec -n lab12 dnsutils -- dig web.lab12.svc.cluster.local A
kubectl exec -n lab12 dnsutils -- dig web.lab12.svc.cluster.local A +short
~~~

dig reports resolver response, status and TTL. nslookup is sufficient if image cannot be pulled.

Troubleshooting sequence: check Pod resolv.conf, test FQDN, check Service and EndpointSlice, check CoreDNS Pods/logs, check NetworkPolicy egress to DNS on UDP/TCP 53. Never deliberately corrupt shared CoreDNS. Optional instructor demonstration: on an isolated cluster back up CoreDNS ConfigMap, add a hosts plugin entry with fallthrough for a test name, verify then restore original configuration. No global config changes are necessary for this lab.

## Practice and cleanup
Create a second Service in lab12-other; resolve it from lab12. Compare ClusterIP and headless records. Explain why DNS and endpoint readiness are separate.

~~~bash
kubectl delete ns lab12 lab12-other
~~~

References: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/ ; https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/



