# Lab 16 — Gateway API with Traefik

**Level:** Intermediate CKA  
**Environment:** Kubernetes v1.35 kubeadm, 1 t3.medium control plane and 2 t3.micro workers, Calico and containerd.  
**Goal:** Separate infrastructure from application routing, configure weighted HTTP traffic and prove cross-namespace attachment/reference authorization.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 11 - Services](Lab_11_Kubernetes_Services.md) — Service backend and port.
- [Lab 12 - CoreDNS and Kubernetes DNS](Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS/hostnames.
- [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) — Helm installation and releases.
- [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) — Required: CRD definition, custom resource, API discovery and controller reconciliation (Exercises 1–2 only).
- [Lab 15 - Ingress with NGINX and Helm](Lab_15_Ingress_with_NGINX_and_Helm.md) — Ingress and cleanup of any lab-installed controller.

**Related topics / optional prerequisites:**

- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Node selectors/tolerations.
- [Lab 13 - Network Policies](Lab_13_Kubernetes_Network_Policies.md) — NetworkPolicy versus Gateway attachment.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — RBAC/API access.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Routing diagnostics.

[Back to the lab library](../README.md)

## 1. Why Gateway API?

Ingress is a simple HTTP routing API. In a large organization, networking teams manage shared gateways while application teams own routes. Gateway API provides separate resources for these roles and standardized richer routing (for example weights), without needing controller-specific annotations for every feature.

~~~text
Infrastructure team                         Application team
    GatewayClass                                HTTPRoute
         |                                          |
    Gateway: listener http <---- attachment --------+
         |                                          |
         v                                          v
    Traefik proxy                         backend Service A / B
                                               |           |
                                             Pods A      Pods B
~~~

| Resource | Scope | Why it exists |
|---|---|---|
| GatewayClass | Cluster | Chooses the controller implementation |
| Gateway | Namespace | Describes listener and route attachment rules |
| HTTPRoute | Namespace | Defines HTTP matches and backend references |
| ReferenceGrant | Namespace of referenced object | Permits certain references from other namespaces |

Gateway API resources are not built into a stock kubeadm v1.35 installation; install the matching standard definitions before creating Gateway objects. Definitions extend the API and a compatible controller reconciles them. Complete the CRD definition, custom resource and reconciliation exercises in [Lab 21](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) BEFORE installing the Gateway API definitions. The optional cert-manager installation is not needed. Do not delete shared definitions.

| Capability | Ingress | Gateway API |
|---|---|---|
| HTTP rules | Host/path | Host, path and richer standardized matches |
| Infrastructure/application roles | One main routing object and class | Explicit Class, Gateway, Routes |
| Weighted routing | Often implementation-specific | HTTPRoute backendRefs weights |
| Cross-namespace routing | Ingress backend in its namespace | Explicit route attachment and backend reference authorization |
| Controller required | Yes | Yes |

A route is not a new proxy by itself. The controller watches API resources and configures a working Traefik data plane. No managed AWS LB or public endpoints are created; port-forward only.

## 2. Select compatible software

As of this revision, Traefik Helm chart 43.4.0 defaults to Proxy 3.8.3; the v3.8 Gateway provider requires Gateway API v1.7.0 Standard definitions. The chart's documented minimum Kubernetes version is v1.30. Check Traefik's current Kubernetes support policy and the pinned chart metadata; our v1.35 meets that chart minimum. If you already have compatible Gateway CRDs, do not overwrite them in a shared cluster. A different installed bundle may require an explicitly compatible controller.

~~~bash
mkdir -p ~/cka-labs/lab16
cd ~/cka-labs/lab16
kubectl version
kubectl get nodes
helm version
helm list -A
kubectl get ingressclass
~~~

Complete [Lab 15](Lab_15_Ingress_with_NGINX_and_Helm.md) Ingress concepts first and clean up its controller if you installed it for training; preserve any shared controller. A single Traefik proxy is intentionally placed on the larger master via selector and toleration, not by removing the system taint. Use only own namespaces and class. Workloads remain lightweight. For any existing Gateway API installation, inspect current bundle and served versions:

~~~bash
kubectl get crd gateways.gateway.networking.k8s.io -o yaml
kubectl get crd referencegrants.gateway.networking.k8s.io -o jsonpath='{.spec.versions[*].name}'
echo
~~~

NotFound is expected if CRDs are not installed. If present, check labels/annotations, versions and the existing controller. Do not replace or upgrade shared definitions solely for the lab.

## Overview
Gateway API separates infrastructure (GatewayClass), listener (Gateway), application routes (HTTPRoute) and cross-namespace permission (ReferenceGrant). A compatible controller is required. Use one Traefik controller/proxy on the t3.medium master; no AWS LB. Finish and clean the Ingress exercise first.

## Exercise 1 — Select compatible release

> **Related lab:** **Before installing Gateway API definitions:** complete Exercises 1 and 2 of [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) (CRD, custom resource and reconciliation). The optional cert-manager exercise is not required. Confirm the earlier test CRD is cleaned up. Complete Helm setup in [Lab 14 - Helm and Kustomize](../05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md).
~~~bash
kubectl get crd | grep gateway.networking.k8s.io
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions
~~~
If CRDs already exist, inspect versions and do not overwrite a shared install. Otherwise check the Traefik provider documentation for a stable release explicitly supporting K8s 1.35 and its Gateway API standard CRD version. Record both version numbers (not latest blindly).
~~~bash
TRAEFIK_CHART=43.4.0
GATEWAY_VERSION=v1.7.0
helm show chart traefik/traefik --version "$TRAEFIK_CHART"
helm show values traefik/traefik --version "$TRAEFIK_CHART" > traefik-defaults.yaml
curl -fL "https://github.com/kubernetes-sigs/gateway-api/releases/download/$GATEWAY_VERSION/standard-install.yaml" -o gateway-standard.yaml
# Apply only if not already installed or explicitly approved as compatible by administrator
kubectl apply -f gateway-standard.yaml
kubectl get crd | grep gateway.networking.k8s.io
~~~
Use https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/ and matching release documentation. Standard CRDs include HTTPRoute, Gateway and GatewayClass. Create gateway-values.yaml:
~~~yaml
deployment:
  replicas: 1
providers:
  kubernetesGateway:
    enabled: true
  kubernetesCRD:
    enabled: false
  kubernetesIngress:
    enabled: false
gateway:
  enabled: false
gatewayClass:
  enabled: false
service:
  type: ClusterIP
nodeSelector:
  node-role.kubernetes.io/control-plane: ""
tolerations:
- key: node-role.kubernetes.io/control-plane
  operator: Exists
  effect: NoSchedule
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 256Mi
~~~
~~~bash
helm template lab-gateway traefik/traefik --version "$TRAEFIK_CHART" -n lab16-gateway -f gateway-values.yaml > gateway-rendered.yaml
helm upgrade --install lab-gateway traefik/traefik --version "$TRAEFIK_CHART" -n lab16-gateway --create-namespace -f gateway-values.yaml --skip-crds --wait --timeout 5m
kubectl get pods,svc,deploy -n lab16-gateway
~~~
Verify web entrypoint in rendered deployment (typically 8000 internal and Service port 80). Do not run the install until the chart keys, compatible image tag, private Service, node placement, and Gateway provider settings are confirmed. Gateway listener matches internal entrypoint, not necessarily exposed port. If chart requires additional CRDs, consult matching docs; do not remove shared ones.

### Understand controller values

| Setting | Purpose |
|---|---|
| deployment.replicas | One proxy for limited capacity |
| kubernetesGateway.enabled | Watch Gateway API resources |
| kubernetesIngress / kubernetesCRD enabled false | Only teach Gateway routing in this lab |
| gateway/gatewayClass enabled false | We create our own explicit resources |
| service.type ClusterIP | Private Service, no AWS load balancer |
| nodeSelector and tolerations | Run only this proxy on the control-plane node |
| requests/limits | Modest resource budget |

Check helm show chart, helm show values and gateway-rendered.yaml. Helm --skip-crds skips charts' bundled definitions; the required Gateway Standard definitions were installed separately. Check chart requirements rather than guessing. The chart manages controller access permissions, covered separately later.

~~~bash
helm status lab-gateway -n lab16-gateway
kubectl get svc -n lab16-gateway -o wide
kubectl get deployments -n lab16-gateway -o yaml
kubectl get pods -n lab16-gateway -o wide
kubectl api-resources --api-group=gateway.networking.k8s.io
~~~

The proxy listener port and exposed Service port can differ. In this lab inspect that listener 8000 corresponds to Service 80. A Gateway may be Programmed even if no public address is assigned; check actual program status and private reachability.

## Exercise 2 — GatewayClass and Gateway

> **Related lab:** Use API discovery and CR status concepts from [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md). A CRD registers the type; Traefik supplies reconciliation.
Create gateway.yaml:
~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: lab16-traefik
spec:
  controllerName: traefik.io/gateway-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: demo
  namespace: lab16-gateway
spec:
  gatewayClassName: lab16-traefik
  listeners:
  - name: http
    protocol: HTTP
    port: 8000
    allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            lab16-routes: allowed
~~~
Change port if actual web entrypoint differs.
~~~bash
kubectl apply -f gateway.yaml
kubectl create ns lab16-app
kubectl label ns lab16-app lab16-routes=allowed
kubectl get gatewayclass
kubectl describe gateway demo -n lab16-gateway
~~~
Look for Accepted and Programmed. GatewayClass selects implementation. allowedRoutes is permission to attach an HTTPRoute to listener.

### Listener authorization and status

The Gateway belongs to lab16-gateway, while the application team owns lab16-app. The allowedRoutes selector admits namespaces labelled lab16-routes=allowed. The label authorizes route attachment, not backend references or Pod network traffic.

~~~bash
kubectl get gatewayclass lab16-traefik -o yaml
kubectl get gateway demo -n lab16-gateway -o yaml
kubectl get ns lab16-app --show-labels
~~~

Look at status.conditions and listener conditions. GatewayClass Accepted=True indicates the intended implementation recognizes the class. Gateway Programmed=True means configuration is implemented; status can take time to converge. Inspect messages and reason fields, not only age.

## Exercise 3 — Backends and weighted HTTPRoute

> **Related lab:** Review Service ports in [Lab 11 - Services](Lab_11_Kubernetes_Services.md) and compare the simplified canary in [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md).
~~~bash
kubectl create deployment web-a -n lab16-app --image=nginx:stable-alpine
kubectl create deployment web-b -n lab16-app --image=nginx:stable-alpine
kubectl set resources deploy web-a web-b -n lab16-app --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl expose deployment web-a -n lab16-app --port=80
kubectl expose deployment web-b -n lab16-app --port=80
kubectl rollout status deploy/web-a -n lab16-app
kubectl rollout status deploy/web-b -n lab16-app
kubectl exec -n lab16-app deploy/web-a -- sh -c 'echo Version-A > /usr/share/nginx/html/index.html'
kubectl exec -n lab16-app deploy/web-b -- sh -c 'echo Version-B > /usr/share/nginx/html/index.html'
~~~
Create route.yaml:
~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-route
  namespace: lab16-app
spec:
  parentRefs:
  - name: demo
    namespace: lab16-gateway
    sectionName: http
  hostnames:
  - gateway.training.example
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: web-a
      port: 80
      weight: 90
    - name: web-b
      port: 80
      weight: 10
~~~
~~~bash
kubectl apply -f route.yaml
kubectl describe httproute demo-route -n lab16-app
kubectl get svc -n lab16-gateway
~~~
Verify Accepted and ResolvedRefs. Forward actual service:
~~~bash
kubectl port-forward -n lab16-gateway svc/SERVICE_NAME 8080:80
~~~
In other master terminal:
~~~bash
curl -H 'Host: gateway.training.example' http://127.0.0.1:8080/
for i in $(seq 1 20); do curl -s -H 'Host: gateway.training.example' http://127.0.0.1:8080/; done
~~~
Expected mostly Version-A; exact 90:10 not guaranteed in small sample. Change weights to 50:50 and reapply. Add path rule /a to web-a and create /a/index.html on web-a. No implicit URL rewrite.

### Weighted routing and controlled failure

~~~text
client -> Traefik -> HTTPRoute gateway.training.example
                              |
                    +---------+---------+
                    | weight 90         | weight 10
                    v                   v
                  web-a               web-b
~~~

Weights are relative shares, not replica counts, and a small sample need not match the percentage exactly. After the port-forward is active, in the second control-plane terminal:

~~~bash
for i in $(seq 1 100); do curl -fsS --max-time 5 -H 'Host: gateway.training.example' http://127.0.0.1:8080/; done | sort | uniq -c
~~~

Change the route weights to 50,50 in route.yaml and apply again. Repeat the test; expected approximate balanced output. Both Services still have one replica. Use curl -i to observe a nonmatching Host's response. Content created with echo in a running container is ephemeral; repeat the content commands if a backend Pod is replaced.

To prove namespace attachment authorization without touching the controller:

~~~bash
kubectl label namespace lab16-app lab16-routes-
kubectl describe httproute demo-route -n lab16-app
kubectl describe gateway demo -n lab16-gateway
~~~

Expected after convergence: route no longer accepted by the listener, often reason NotAllowedByListeners. Restore:

~~~bash
kubectl label namespace lab16-app lab16-routes=allowed
kubectl describe httproute demo-route -n lab16-app
~~~

Accepted should recover following reconciliation. A successful apply alone does not prove the route is attached. Verify HTTP as well.

## Exercise 4 — Cross-namespace backend reference

> **Related lab:** ReferenceGrant authorizes a specific API reference, not network traffic or a user's RBAC permission. Compare [Lab 13 - Network Policies](Lab_13_Kubernetes_Network_Policies.md) and [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md).
Delete original route, move its metadata.namespace to lab16-gateway, add namespace: lab16-app to each backendRef and apply. Keep parentRefs as is; label lab16-gateway so listener allows attachment:
~~~bash
kubectl delete httproute demo-route -n lab16-app
kubectl label ns lab16-gateway lab16-routes=allowed
kubectl apply -f route.yaml
kubectl describe httproute demo-route -n lab16-gateway
~~~
Without grant, backend refs should fail. Verify served ReferenceGrant API version and adjust if needed:
~~~bash
kubectl api-resources | grep referencegrant
~~~
Create grant.yaml:
~~~yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: permit-gateway
  namespace: lab16-app
spec:
  from:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    namespace: lab16-gateway
  to:
  - group: ""
    kind: Service
    name: web-a
  - group: ""
    kind: Service
    name: web-b
~~~
~~~bash
kubectl apply -f grant.yaml
kubectl describe httproute demo-route -n lab16-gateway
~~~
Expected ResolvedRefs=True after reconciliation. ReferenceGrant authorizes backend references; allowedRoutes permits attachment. Restrict grant to named services in production.

### The two permissions are separate

~~~text
Route in lab16-gateway  ------ allowedRoutes ----->  Gateway listener
          |
          +------ ReferenceGrant in lab16-app -----> backend Service
~~~

Without ReferenceGrant the cross-namespace backend reference should not resolve (often RefNotPermitted). accepted may still be true because attachment is allowed. ReferenceGrant must be created in the destination namespace, so the owner grants access. Use the served API version identified from CRD discovery; v1 is preferred when available. The example uses two named Service entries for least privilege rather than permitting all Services. Grants apply to all HTTPRoutes in the authorized source namespace; they do not specify one exact source route name.

~~~bash
kubectl get httproute demo-route -n lab16-gateway -o yaml
kubectl get referencegrant -n lab16-app -o yaml
kubectl get endpointslice -n lab16-app
~~~

Re-test HTTP after grant convergence. Delete grant.yaml temporarily and inspect ResolvedRefs, then reapply and confirm traffic recovers. Do not change permissions in shared namespaces.

## Troubleshooting

| Symptom | Likely reason / check |
|---|---|
| No matches for kind Gateway | Standard CRDs absent or unsupported API version |
| GatewayClass not accepted | Wrong controllerName or provider disabled |
| Gateway not programmed | Invalid listener/port, unavailable controller |
| HTTPRoute Accepted=False | parentRefs, sectionName, listener allowedRoutes or host mismatch |
| ResolvedRefs=False | missing Service/port, forbidden namespace reference |
| HTTP 404 | hostname/path mismatch or route attachment |
| HTTP 5xx | unresolved backend or no healthy endpoints |
| Approximate weights vary | small sample, retries, backend health; test fresh calls |
| Pending controller | node selector, toleration, resource capacity |

~~~bash
kubectl get gatewayclass
kubectl get gateway -A
kubectl get httproute -A
kubectl describe gateway demo -n lab16-gateway
kubectl get pods -n lab16-gateway
kubectl get events -n lab16-gateway --sort-by=.metadata.creationTimestamp
kubectl explain httproute.spec.rules.backendRefs
kubectl explain gateway.spec.listeners.allowedRoutes
~~~

Inspect status conditions from the parent controller and logs of the actual Traefik Pod. Never delete CRDs to reset a routing exercise.

## Independent CKA practice (40 marks)

1. Verify API definitions and controller compatibility; show GatewayClass accepted (8).
2. Create a Gateway listener and explicitly authorize the application namespace (8).
3. Route HTTP across two backends with 90:10, then 50:50 weights; verify via requests (8).
4. Break attachment by removing namespace label, diagnose conditions and restore (8).
5. Authorize cross-namespace backend references from the destination namespace; verify ResolvedRefs (8).

Answer patterns appear in Exercises 1–4. Validate actual traffic and status, not only whether kubectl apply succeeds.

## Knowledge check

1. What separates infrastructure from routes? GatewayClass/Gateway versus HTTPRoute.
2. What implements the proxy? A compatible controller.
3. Why install definitions before resources? The API server must recognize those types.
4. What is sectionName? The parent listener name.
5. What does allowedRoutes authorize? A route to attach to the listener.
6. What does ReferenceGrant authorize? A cross-namespace resource reference.
7. Where does the grant live? In the referenced resource's namespace.
8. Does Accepted mean references resolved? Not necessarily; check both conditions.
9. Do weights specify replicas? No; relative traffic shares.
10. Does Gateway require public AWS access? No; this lab uses private forwarding.
11. Is Gateway API an implementation? No; an API specification with compatible implementations.
12. Why preserve shared CRDs? Deleting them can remove all associated objects cluster-wide.

## Practice and cleanup
Explain class vs gateway vs route; diagnose Accepted=False, test 50:50, and describe difference from Ingress. Stop forward.
~~~bash
kubectl delete ns lab16-app
kubectl delete gateway demo -n lab16-gateway
kubectl delete gatewayclass lab16-traefik
helm uninstall lab-gateway -n lab16-gateway
kubectl delete ns lab16-gateway
~~~
Keep standard CRDs; deleting them deletes related resources cluster-wide. References: https://gateway-api.sigs.k8s.io/ ; https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/ ; https://doc.traefik.io/traefik/migrate/v3/ ; https://github.com/traefik/traefik-helm-chart/releases

