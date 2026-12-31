# Lab 15 — Ingress with F5 NGINX Ingress Controller and Helm

**Level:** Beginner to intermediate, CKA  
**Environment:** Kubernetes v1.35 kubeadm on EC2, Ubuntu 24.04, containerd, Calico; t3.medium control plane and two t3.micro workers.  
**Goal:** Install one compatible controller privately and route HTTP requests by hostname and path; optionally terminate TLS.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Application Deployments.
- [Lab 11 - Services](Lab_11_Kubernetes_Services.md) — ClusterIP Services and ports.
- [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md) — Hostnames and DNS.
- [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) — Helm install/upgrade.

**Related topics / optional prerequisites:**

- [Lab 13 - Network Policies](Lab_13_Kubernetes_Network_Policies.md) — NetworkPolicy versus Ingress.
- [Lab 16 - Gateway API](Lab_16_Gateway_API.md) — Gateway API alternative.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — SSH tunneling example.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Network failure analysis.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — Required for optional TLS Secret exercise.

[Back to the lab library](../README.md)

## 1. Why Ingress?

Suppose a company offers a store, order service and customer support website. Creating a separate NodePort for every application means users must manage many port numbers and networking rules. Ingress exposes HTTP/HTTPS routing using a shared entry point. It separates the business application from external routing configuration.

~~~text
Without Ingress                With Ingress
client -> node:30080 -> A      client -> controller HTTP/HTTPS
client -> node:30081 -> B                 |
                                     host/path rules
                                      /         \
                                  Service A    Service B
                                      |           |
                                    Pods A      Pods B
~~~

| Kubernetes object | Job |
|---|---|
| Deployment | Creates application Pods |
| Service | Selects backend endpoints and provides stable access |
| Ingress | Defines HTTP(S) host/path routing to a Service |
| IngressClass | Identifies the controller responsible for an Ingress |
| Ingress controller | Watches configuration and implements the actual proxy/data plane |

Ingress rules will do nothing without a controller that recognizes the class. A Service such as NodePort does not understand HTTP hosts, paths or TLS termination. Ingress is an API with defined HTTP behavior; annotations beyond the standard vary by controller and must not be copied across implementations blindly.

### Controller selection and compatibility

Community ingress-nginx retired in March 2026 and no longer receives security fixes. This guide uses the separately maintained open-source F5 NGINX Ingress Controller (nginx/kubernetes-ingress), not the retired kubernetes/ingress-nginx project and not paid NGINX Plus. F5 technical specifications list controller 5.8.2 and chart 2.9.2 supporting Kubernetes 1.30–1.37, including v1.35. Check the current documentation and supported patch before deploying in production.

Alternatives include other maintained Ingress controllers and Gateway API implementations. Gateway API is the newer extensible routing API and is the subject of [Lab 16](Lab_16_Gateway_API.md), not a prerequisite here.

### Our EC2 access architecture

~~~text
SSH from participant laptop (existing access only)
             |
      Ubuntu control plane
      curl -> 127.0.0.1:8080
             |
      kubectl port-forward
             |
      ClusterIP controller Service
             |
      F5 NGINX controller on t3.medium
             |
      app-a / app-b Service endpoints
             |
      small nginx application Pods on workers
~~~

Port-forward deliberately avoids a public listener, AWS load balancer billing or additional security-group rules. A production architecture would use an appropriate managed or self-managed external entry point, certificates, multiple replicas and security controls. This lab is not an HA or internet-facing configuration.

## 2. Preflight

~~~bash
mkdir -p ~/cka-labs/lab15
cd ~/cka-labs/lab15
kubectl version
kubectl get nodes -o wide
kubectl get pods -A
helm version
helm list -A
kubectl get ingressclass
~~~

Run on the Ubuntu control plane with working kubectl and Helm. Clean up earlier lab workloads. The workers have only 1 GiB RAM; the controller has bounded resource settings and is placed on the larger control-plane node. This is a conscious lab-only choice. Don't change the control-plane taint. If another release or IngressClass named lab-nginx already exists, stop and determine whether it is yours before proceeding. A cluster-wide class may affect more than one namespace.

## Overview
Ingress exposes HTTP(S) routes through an installed controller. Community ingress-nginx was retired in March 2026; F5 NGINX Ingress Controller is a different maintained project. Use a single controller on the larger t3.medium control plane and ClusterIP access; no public port or AWS load balancer required. Clean previous labs before proceeding.

## Exercise 1 — Install controller

> **Related lab:** Complete Helm installation and basic release operations in [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md). Review placement/tolerations in [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md); verify existing controllers before installing.
~~~bash
helm repo add nginx-stable https://helm.nginx.com/stable
helm repo update
helm search repo nginx-stable/nginx-ingress --versions
helm list -A
kubectl get ingressclass
~~~
Select stable chart compatible with K8s 1.35 per F5 release documentation. The F5 technical specification lists chart 2.9.2 / controller 5.8.2 for Kubernetes 1.30–1.37. Check availability, support and chart values before installing. If another controller is installed, use a dedicated class or reuse only if appropriate. 
~~~bash
NGINX_CHART=2.9.2
helm show chart nginx-stable/nginx-ingress --version "$NGINX_CHART"
helm show values nginx-stable/nginx-ingress --version "$NGINX_CHART" > ingress-defaults.yaml
~~~
Create ingress-values.yaml:
~~~yaml
controller:
  replicaCount: 1
  ingressClass:
    name: lab-nginx
    create: true
    setAsDefaultIngress: false
  nodeSelector:
    node-role.kubernetes.io/control-plane: ""
  tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
  service:
    type: ClusterIP
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      memory: 384Mi
~~~
Check those keys against selected defaults. Render first; confirm class and ClusterIP.
~~~bash
helm template lab-nginx nginx-stable/nginx-ingress -n lab15-ingress --version "$NGINX_CHART" -f ingress-values.yaml > ingress-rendered.yaml
helm upgrade --install lab-nginx nginx-stable/nginx-ingress -n lab15-ingress --create-namespace --version "$NGINX_CHART" -f ingress-values.yaml --wait --timeout 5m
kubectl get pods,svc -n lab15-ingress -o wide
kubectl get ingressclass
~~~
The toleration allows only this controller to schedule on the control plane; keep the system taint. F5 chart can install additional CRDs; do not delete shared CRDs.

### Explain the values and inspect the release

| Value | Why set it? |
|---|---|
| replicaCount: 1 | One controller for the constrained lab |
| ingressClass.name | Dedicated, explicit lab-nginx class |
| create: true | Chart creates the class; not needed when safely reusing an owned class |
| setAsDefaultIngress: false | Other Ingresses are not automatically assigned this lab class |
| nodeSelector | Chooses the control-plane-labelled node |
| tolerations | Allows this controller past the control-plane NoSchedule taint |
| service.type: ClusterIP | Private internal address; no cloud load balancer |
| requests and limits | Reserve modest capacity and bound memory |

Inspect the generated YAML for IngressClass, Service, Deployment, tolerations and resource values. The controller may need cluster-scoped permissions and related definitions; these are created by the approved chart. We cover API access permissions and custom resources in later labs. Do not grant unrelated permissions or delete shared resources.

~~~bash
helm status lab-nginx -n lab15-ingress
helm get values lab-nginx -n lab15-ingress --all
kubectl get deploy -n lab15-ingress
kubectl get ingressclass lab-nginx -o yaml
kubectl get svc -n lab15-ingress
kubectl get events -n lab15-ingress --sort-by=.metadata.creationTimestamp
~~~

The IngressClass spec.controller belongs to the F5 controller implementation (not k8s.io/ingress-nginx). Check that controller Pods are Running and Ready; inspect logs if not. An empty EXTERNAL-IP is normal with ClusterIP access.

## Exercise 2 — Backend applications
~~~bash
kubectl create ns lab15-web
kubectl create deployment app-a -n lab15-web --image=nginx:stable-alpine
kubectl create deployment app-b -n lab15-web --image=nginx:stable-alpine
kubectl set resources deploy app-a app-b -n lab15-web --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deploy app-a -n lab15-web --port=80
kubectl expose deploy app-b -n lab15-web --port=80
kubectl rollout status deploy/app-a -n lab15-web
kubectl rollout status deploy/app-b -n lab15-web
kubectl exec -n lab15-web deploy/app-a -- sh -c 'echo Application-A > /usr/share/nginx/html/index.html'
kubectl exec -n lab15-web deploy/app-b -- sh -c 'echo Application-B > /usr/share/nginx/html/index.html'
~~~
Create ingress.yaml:
~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-routing
  namespace: lab15-web
spec:
  ingressClassName: lab-nginx
  rules:
  - host: a.training.example
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-a
            port:
              number: 80
  - host: b.training.example
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-b
            port:
              number: 80
~~~
~~~bash
kubectl apply -f ingress.yaml
kubectl describe ingress host-routing -n lab15-web
kubectl get svc -n lab15-ingress
~~~
Select actual controller Service name. On master in another terminal:
~~~bash
kubectl port-forward -n lab15-ingress svc/SERVICE_NAME 8080:80
~~~
Replace SERVICE_NAME, then on master:
~~~bash
curl -H 'Host: a.training.example' http://127.0.0.1:8080/
curl -H 'Host: b.training.example' http://127.0.0.1:8080/
~~~
Expected Application-A and Application-B. Host header matches host rule. No DNS changes or SG inbound openings. For local browser access use SSH local forwarding as in monitoring lab ([Lab 22](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md)).

### Request anatomy

~~~text
GET / HTTP/1.1
Host: a.training.example
       |
       v
Ingress host-routing
  host a.training.example => Service app-a port 80
  host b.training.example => Service app-b port 80
       |
       v
chosen backend receives request
~~~

The Ingress backend Service name must be in the same namespace as the Ingress. service.port.number refers to the Service port (not necessarily targetPort). ingressClassName connects the route to the intended controller. The hostname is a routing match, not automatic public DNS registration.

Because we wrote response files inside running containers, Pod replacement would restore the original image contents. Reapply the echo commands if a Pod restarts during this lab; production application content belongs in an image or managed configuration.

Use the actual controller Service name from get svc, e.g. set SERVICE_NAME to the observed name. In the control-plane terminal keep the port-forward running, use a second terminal for curl, and stop the forward between tests if needed. To identify HTTP status:

~~~bash
curl -i -H 'Host: a.training.example' http://127.0.0.1:8080/
curl -i -H 'Host: b.training.example' http://127.0.0.1:8080/
curl -i -H 'Host: unknown.training.example' http://127.0.0.1:8080/
~~~

A/B should return HTTP 200 and distinguishable bodies. Unknown hostname normally returns a default response such as 404, not a DNS error. Use curl --resolve for a request with both the correct URL hostname and an explicit loopback IP:

~~~bash
curl --resolve a.training.example:8080:127.0.0.1 http://a.training.example:8080/
~~~

Browser access from your laptop is optional: without opening a public port, use your existing authorized SSH connection to forward laptop port 8080 to control-plane port 8080. Keep kubectl port-forward active on the control plane. Host matching still needs the correct hostname; curl with --resolve is simpler than editing workstation hosts files.

## Exercise 3 — Path routing
Create path-routing.yaml:
~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-routing
  namespace: lab15-web
spec:
  ingressClassName: lab-nginx
  rules:
  - host: paths.training.example
    http:
      paths:
      - path: /a
        pathType: Prefix
        backend:
          service:
            name: app-a
            port:
              number: 80
      - path: /b
        pathType: Prefix
        backend:
          service:
            name: app-b
            port:
              number: 80
~~~
~~~bash
kubectl exec -n lab15-web deploy/app-a -- sh -c 'mkdir -p /usr/share/nginx/html/a; echo Path-A > /usr/share/nginx/html/a/index.html'
kubectl exec -n lab15-web deploy/app-b -- sh -c 'mkdir -p /usr/share/nginx/html/b; echo Path-B > /usr/share/nginx/html/b/index.html'
kubectl apply -f path-routing.yaml
curl -H 'Host: paths.training.example' http://127.0.0.1:8080/a/
curl -H 'Host: paths.training.example' http://127.0.0.1:8080/b/
~~~
Prefix matches path elements. Exact matches exact paths. Backend receives original path unless explicitly rewritten; annotation support varies by controller.

### Compare pathType choices

| pathType | Matching |
|---|---|
| Prefix | Element-by-element path prefix; /a matches /a and /a/details, not /abc |
| Exact | Exact case-sensitive path including trailing slash differences |
| ImplementationSpecific | Controller defines match behavior; consult its docs |

Try these requests and compare status and body:

~~~bash
curl -i -H 'Host: paths.training.example' http://127.0.0.1:8080/a/
curl -i -H 'Host: paths.training.example' http://127.0.0.1:8080/b/
curl -i -H 'Host: paths.training.example' http://127.0.0.1:8080/abc
~~~

The last should not match /a or /b. This test does not rely on controller-specific rewriting annotations. Change /a to pathType Exact in path-routing.yaml and apply. /a/ no longer matches /a; the backend may itself redirect /a to /a/. Observe the HTTP status separately from route matching. Restore Prefix afterward.

## Exercise 4 — Optional TLS

> **Related lab:** Complete the Secret exercises in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) before creating the TLS Secret.
~~~bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout lab15.key -out lab15.crt -days 1 -subj '/CN=a.training.example' -addext 'subjectAltName=DNS:a.training.example'
kubectl create secret tls lab15-tls -n lab15-web --cert=lab15.crt --key=lab15.key
~~~
Add under spec in ingress.yaml:
~~~yaml
  tls:
  - hosts:
    - a.training.example
    secretName: lab15-tls
~~~
Apply. Port-forward controller service 8443:443 in a new terminal. Test:
~~~bash
curl --cacert lab15.crt --resolve a.training.example:8443:127.0.0.1 https://a.training.example:8443/
~~~
Self-signed certificate for this private demo only; use trusted issuers in production. Do not distribute private key.

### TLS request flow

~~~text
client -- HTTPS (TLS) --> NGINX controller -- HTTP --> backend
      verifies certificate matching a.training.example
                         Secret: lab15-tls
~~~

The TLS Secret contains certificate and private key; Kubernetes uses tls.crt and tls.key. The Ingress references the Secret in its own namespace. openssl generates a one-day self-signed certificate for the exact hostname with Subject Alternative Name. curl --cacert trusts the demonstration certificate; --resolve maps the hostname to loopback while preserving certificate verification and SNI. Do not use -k to hide certificate errors. The controller can terminate TLS and forward plaintext HTTP to the backend; production requirements may call for encryption on both segments. Never commit or distribute lab15.key.

After editing ingress.yaml actually apply and verify:

~~~bash
kubectl apply -f ingress.yaml
kubectl describe ingress host-routing -n lab15-web
kubectl get secret lab15-tls -n lab15-web
~~~

The optional HTTPS port-forward maps local 8443 to the controller Service's HTTPS port 443; inspect the Service ports first.

## 5. Troubleshooting practical exercises

### A - Wrong hostname

curl with unknown host while the valid host works. Check spec.rules.host, literal Host header and port. This is HTTP routing, not inherently a DNS issue.

### B - Wrong class (safe temporary change)

Edit ONLY host-routing in your manifest, make ingressClassName a nonexistent name such as lab-no-controller, apply, and inspect:

~~~bash
kubectl get ingress -n lab15-web
kubectl describe ingress host-routing -n lab15-web
kubectl get ingressclass
curl -i -H 'Host: a.training.example' http://127.0.0.1:8080/
~~~

The controller should ignore the unmatched class after reconciliation; existing stale config may take a moment to disappear. Restore ingressClassName lab-nginx in ingress.yaml and reapply. Never edit existing cluster IngressClass objects for this exercise.

### C - No backend endpoints

~~~bash
kubectl scale deploy app-a -n lab15-web --replicas=0
kubectl get endpointslice -n lab15-web -l kubernetes.io/service-name=app-a
curl -i -H 'Host: a.training.example' http://127.0.0.1:8080/
curl -i -H 'Host: b.training.example' http://127.0.0.1:8080/
kubectl scale deploy app-a -n lab15-web --replicas=1
kubectl rollout status deploy/app-a -n lab15-web --timeout=120s
kubectl exec -n lab15-web deploy/app-a -- sh -c 'echo Application-A > /usr/share/nginx/html/index.html'
~~~

After endpoint convergence, A may return a 5xx or controller-specific error; B should still work. Recreate A's path file if continuing the path exercise. This shows an Ingress route may exist while endpoints are unavailable.

### Diagnostic table

| Symptom | Next check |
|---|---|
| Controller Pending | Node selector, taint/toleration, requests, events |
| Controller ImagePullBackOff | chart image and registry reachability |
| Service ClusterIP has no external IP | expected here; use port-forward |
| 404/default page | hostname/path/class, route reconciliation |
| 502/503/5xx | backend Service endpoints and listener |
| TLS verification failure | SAN, expiry, Secret reference, curl trust and hostname |
| Route ignored | IngressClass and controller events/logs |
| Port-forward terminates | selected Pod restarted or session ended; reconnect |

~~~bash
kubectl get ingress -n lab15-web -o wide
kubectl describe ingress -n lab15-web
kubectl get svc,pod -n lab15-web -o wide
kubectl get endpointslice -n lab15-web
kubectl get pods -n lab15-ingress
kubectl get events -n lab15-web --sort-by=.metadata.creationTimestamp
kubectl explain ingress.spec.rules.http.paths
kubectl explain ingress.spec.tls
~~~

Use kubectl logs with the actual controller Pod name from get pods. Avoid increasing resources or deleting unrelated configuration without diagnosis.

## 6. Independent CKA assessment (40 marks)

1. Install and verify a compatible private controller with one replica and explicit class (8).
2. Create one Ingress using two hostnames and show distinguishable output (8).
3. Route /a and /b using Prefix; explain Exact matching (8).
4. Diagnose a wrong class or missing backend using events, Service and EndpointSlices (8).
5. Explain TLS Secret, hostname verification and private access pattern; optionally perform TLS exercise (8).

Use the supplied manifests as answer patterns. Verify actual responses, not just object existence.

## Knowledge check

1. Does Ingress create a controller? No.
2. Does a class identify the controller? Yes.
3. Is Ingress the same as network policy ingress? No.
4. Why use ClusterIP for this demo? No cloud LB or public port needed.
5. Does a host rule register DNS automatically? No.
6. Which port must the Ingress backend reference? The Service port.
7. Does Prefix automatically rewrite paths? No.
8. Why is a controller installed separately? It watches API resources and implements HTTP routing.
9. What does TLS termination mean? The controller handles the client's TLS connection and can proxy to a backend.
10. Is the retired ingress-nginx the same as F5 NGINX Ingress Controller? No.
11. What is the alternative modern API? Gateway API.
12. Why avoid deleting CRDs blindly? They may be shared by other workloads or releases.

## Practice and cleanup
Inspect class mismatch, incorrect host, missing Service and endpoint when response is 404/503. Explain how Ingress differs from NodePort. Stop forwards; uninstall only own release:
~~~bash
kubectl delete ns lab15-web
helm uninstall lab-nginx -n lab15-ingress
kubectl delete ns lab15-ingress
rm -f lab15.key lab15.crt
~~~
References: https://docs.f5.com/nginx-ingress-controller/technical-specifications/ ; https://docs.nginx.com/nginx-ingress-controller/installation/installing-nic/installation-with-helm/ ; https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/ingress/ ; https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/

