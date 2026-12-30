# Lab 16 — Gateway API with Traefik

## Overview
Gateway API separates infrastructure (GatewayClass), listener (Gateway), application routes (HTTPRoute) and cross-namespace permission (ReferenceGrant). A compatible controller is required. Use one Traefik controller/proxy on the t3.medium master; no AWS LB. Finish and clean the Ingress exercise first.

## Exercise 1 — Select compatible release
~~~bash
kubectl get crd | grep gateway.networking.k8s.io
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions
~~~
If CRDs already exist, inspect versions and do not overwrite a shared install. Otherwise check the Traefik provider documentation for a stable release explicitly supporting K8s 1.35 and its Gateway API standard CRD version. Record both version numbers (not latest blindly).
~~~bash
TRAEFIK_CHART=REPLACE_WITH_CHART_VERSION
GATEWAY_VERSION=REPLACE_WITH_COMPATIBLE_GATEWAY_VERSION_INCLUDING_v
helm show chart traefik/traefik --version "$TRAEFIK_CHART"
helm show values traefik/traefik --version "$TRAEFIK_CHART" > traefik-defaults.yaml
kubectl apply -f "https://github.com/kubernetes-sigs/gateway-api/releases/download/$GATEWAY_VERSION/standard-install.yaml"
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
Verify web entrypoint in rendered deployment (typically 8000 internal and Service port 80). Gateway listener matches internal entrypoint, not necessarily exposed port. If chart requires additional CRDs, consult matching docs; do not remove shared ones.

## Exercise 2 — GatewayClass and Gateway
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

## Exercise 3 — Backends and weighted HTTPRoute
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

## Exercise 4 — Cross-namespace backend reference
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
apiVersion: gateway.networking.k8s.io/v1beta1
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
~~~
~~~bash
kubectl apply -f grant.yaml
kubectl describe httproute demo-route -n lab16-gateway
~~~
Expected ResolvedRefs=True after reconciliation. ReferenceGrant authorizes backend references; allowedRoutes permits attachment. Restrict grant to named services in production.

## Practice and cleanup
Explain class vs gateway vs route; diagnose Accepted=False, test 50:50, and describe difference from Ingress. Stop forward.
~~~bash
kubectl delete ns lab16-app
kubectl delete gateway demo -n lab16-gateway
kubectl delete gatewayclass lab16-traefik
helm uninstall lab-gateway -n lab16-gateway
kubectl delete ns lab16-gateway
~~~
Keep standard CRDs; deleting them deletes related resources cluster-wide. References: https://gateway-api.sigs.k8s.io/ ; https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/

