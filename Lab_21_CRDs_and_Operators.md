# Lab 21 — Custom Resource Definitions and Operators

## Overview
The Kubernetes API stores built-in resources such as Deployments. CRDs define additional resource types with schema validation; a custom resource is an instance. A controller observes desired state and reconciles actual state. An operator packages domain-specific reconciliation. A CRD alone does not automatically create workloads. Use the small cluster; the real controller example is optional if capacity is limited.

## Exercise 1 — Extend the API
Create crd.yaml:
~~~yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: trainingapps.training.example.com
spec:
  group: training.example.com
  scope: Namespaced
  names:
    plural: trainingapps
    singular: trainingapp
    kind: TrainingApp
    shortNames:
    - tapp
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: [replicas, image]
            properties:
              replicas:
                type: integer
                minimum: 1
                maximum: 3
              image:
                type: string
        required: [spec]
~~~
~~~bash
kubectl create ns lab21
kubectl apply -f crd.yaml
kubectl wait --for=condition=Established crd/trainingapps.training.example.com --timeout=60s
kubectl api-resources | grep trainingapp
kubectl explain trainingapp.spec
~~~
group + version is API version, kind names object type, scope limits object namespace. Schema validates types and bounds.

Create app.yaml:
~~~yaml
apiVersion: training.example.com/v1
kind: TrainingApp
metadata:
  name: portal
  namespace: lab21
spec:
  replicas: 1
  image: nginx:stable-alpine
~~~
~~~bash
kubectl apply -f app.yaml
kubectl get trainingapps -n lab21
kubectl get tapp portal -n lab21 -o yaml
kubectl get pods -n lab21
kubectl patch tapp portal -n lab21 --type=merge -p '{"spec":{"replicas":2}}'
kubectl patch tapp portal -n lab21 --type=merge -p '{"spec":{"replicas":99}}'
~~~
Expected: no Pods are created, valid patch stored, invalid patch rejected. Need a controller to enact desired state.

## Exercise 2 — Understand operator reconciliation
A human can read a custom resource and create a Deployment; an operator automates it repeatedly, handles updates and failures, and reports status. Reconciliation is level-driven, not merely a one-time install script. Inspect Gateway API CRDs if installed in Lab 16; controller-specific resources are an example of API extension.

## Exercise 3 — Optional real operator: cert-manager
Certificate management is a real use case: a Certificate CR expresses desired TLS material; cert-manager issues/renews it. Use only a self-signed private certificate; no external CA or public DNS. Check memory and clean earlier labs, particularly monitoring. If cert-manager already exists, do not install another instance. Use compatible supported release from https://cert-manager.io/docs/releases/ (select exact release supporting Kubernetes v1.35) and official Helm instructions. Chart has controller, cainjector and webhook; all reserve memory. Render/inspect before install.
~~~bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm search repo jetstack/cert-manager --versions
CM_VERSION=REPLACE_WITH_COMPATIBLE_CHART_VERSION
helm show chart jetstack/cert-manager --version "$CM_VERSION"
helm show values jetstack/cert-manager --version "$CM_VERSION" > cert-defaults.yaml
~~~
Create cert-values.yaml:
~~~yaml
crds:
  enabled: true
prometheus:
  enabled: false
nodeSelector:
  node-role.kubernetes.io/control-plane: ""
tolerations:
- key: node-role.kubernetes.io/control-plane
  operator: Exists
  effect: NoSchedule
resources:
  requests:
    cpu: 20m
    memory: 64Mi
  limits:
    memory: 256Mi
webhook:
  nodeSelector:
    node-role.kubernetes.io/control-plane: ""
  tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
  resources:
    requests:
      cpu: 10m
      memory: 64Mi
    limits:
      memory: 192Mi
cainjector:
  nodeSelector:
    node-role.kubernetes.io/control-plane: ""
  tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
  resources:
    requests:
      cpu: 10m
      memory: 64Mi
    limits:
      memory: 256Mi
~~~
Review selected chart's startup API-check Job settings and resource availability before installing. If insufficient memory use instructor demo only.
~~~bash
helm template lab21-cert jetstack/cert-manager --version "$CM_VERSION" -n cert-manager -f cert-values.yaml > cert-rendered.yaml
helm upgrade --install lab21-cert jetstack/cert-manager --version "$CM_VERSION" -n cert-manager --create-namespace -f cert-values.yaml --wait --timeout 5m
kubectl get pods -n cert-manager
kubectl api-resources | grep cert-manager
~~~
Create certificate.yaml:
~~~yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned
  namespace: lab21
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: demo-cert
  namespace: lab21
spec:
  secretName: demo-tls
  dnsNames:
  - portal.training.example
  issuerRef:
    name: selfsigned
    kind: Issuer
~~~
~~~bash
kubectl apply -f certificate.yaml
kubectl wait --for=condition=Ready certificate/demo-cert -n lab21 --timeout=120s
kubectl get issuer,certificate,certificaterequest -n lab21
kubectl get secret demo-tls -n lab21
kubectl describe certificate demo-cert -n lab21
~~~
Expected ready, TLS Secret created by operator. Do not print private key. Deleting or changing desired certificate can trigger reconciliation; don't induce repeated issuance on public CA. Here safe test: delete demo-tls and wait for controller to recreate it.
~~~bash
kubectl delete secret demo-tls -n lab21
kubectl get certificate,secret -n lab21
~~~
After reconciliation the Secret should return. If not, inspect events and controller logs.

## Practice and cleanup
Explain CRD vs CR vs operator, create another TrainingApp and demonstrate invalid schema. Delete custom resources before CRD (CRD deletion removes instances across cluster; only our dedicated CRD).
~~~bash
kubectl delete ns lab21
kubectl delete crd trainingapps.training.example.com
helm uninstall lab21-cert -n cert-manager
~~~
Only uninstall if this lab created that release and no other workloads depend on it; follow cert-manager uninstall docs before deleting its namespace or CRDs. Shared CRDs must not be deleted. References: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/ ; https://cert-manager.io/docs/installation/helm/

