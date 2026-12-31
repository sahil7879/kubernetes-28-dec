# Lab 21 — Custom Resource Definitions and Operators

**Level:** Intermediate CKA  
**Environment:** Kubernetes v1.35 kubeadm, Ubuntu 24.04, Calico, containerd; one t3.medium control plane and two t3.micro workers.  
**Goal:** Extend the Kubernetes API with schema validation, inspect custom resource instances, understand controller reconciliation and optionally observe a real operator.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — API and controllers.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — YAML and API discovery.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Reconciliation.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — API groups and RBAC concepts.

**Related topics / optional prerequisites:**

- [Lab 14 - Helm and Kustomize](Lab_14_Helm_and_Kustomize.md) — Only for optional cert-manager Helm exercise.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — Configuration and Secrets for optional operator.
- [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md) — Gateway API uses real CRDs and a reconciler.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Monitoring API extensions in other stacks.

[Back to the lab library](../README.md)

## 1. Why extend the API?

A Deployment already describes desired replicas, but an organization may want a higher-level object called TrainingApp, with image and replica settings, or Certificate, with requested names and issuer. Custom APIs allow domain-specific desired state to be expressed using familiar kubectl operations.

~~~text
Built-in API                     Custom API
apps/v1 Deployment               training.example.com/v1 TrainingApp
        |                                      |
built-in Deployment controller                CRD registers schema and API
        |                                      |
     ReplicaSets                               custom controller (if installed)
        |                                      |
       Pods                                    desired workload/actions + status
~~~

| Term | Meaning |
|---|---|
| CRD | Cluster-scoped definition registering an API type and schema |
| Custom resource (CR) | One instance of that type, namespaced or cluster-scoped as defined |
| Controller | Repeatedly reconciles actual state with desired state |
| Operator | Controller plus domain-specific operational knowledge and APIs |
| spec | Desired state requested by user |
| status | Observed state, usually written by a controller |
| API group/version | Namespaces API types and provides versioned contracts |

A CRD is not a Deployment generator or executable program. It gives the API server a place to store and validate objects; a controller provides behavior. Some CRs are configuration only and may not have a dedicated controller. Operators automate recurring work (certificate issuance, backup orchestration, application upgrades); they do not inherently guarantee the quality of those processes.

## 2. Preflight

~~~bash
kubectl get nodes
kubectl get crd
kubectl api-resources
kubectl get crd trainingapps.training.example.com
mkdir -p ~/cka-labs/lab21
cd ~/cka-labs/lab21
~~~

NotFound for trainingapps.training.example.com is expected before installation. If the name exists, verify it belongs to an earlier attempt and no other user depends on it. The definition is cluster-scoped, and deleting it deletes instances in all namespaces. Use only this dedicated training API. Do not delete existing Gateway or other third-party CRDs.

## Overview
The Kubernetes API stores built-in resources such as Deployments. CRDs define additional resource types with schema validation; a custom resource is an instance. A controller observes desired state and reconciles actual state. An operator packages domain-specific reconciliation. A CRD alone does not automatically create workloads. Use the small cluster; the real controller example is optional if capacity is limited.

## Exercise 1 — Extend the API

> **Related lab:** Review API groups and kubectl explain from [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) and [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md). Complete this exercise before attempting Gateway API ([Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md)).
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
    subresources:
      status: {}
    additionalPrinterColumns:
      - name: Replicas
        type: integer
        jsonPath: .spec.replicas
      - name: Phase
        type: string
        jsonPath: .status.phase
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
          status:
            type: object
            properties:
              phase:
                type: string
              observedGeneration:
                type: integer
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

### Inspect the schema and try invalid values

The CRD name is plural.group. Namespaced scope applies to instances, not the definition. A version marked served can be requested by clients; storage identifies which version is stored, and exactly one must be selected. OpenAPI schema defines structural types, required properties and numeric constraints. additionalPrinterColumns provides convenient kubectl get columns. The status subresource separates desired changes from controller observations.

~~~bash
kubectl get crd trainingapps.training.example.com -o yaml
kubectl api-resources --api-group=training.example.com
kubectl explain trainingapp.spec.replicas
kubectl get trainingapps -n lab21
kubectl get tapp -A
~~~

The invalid replicas=99 patch from the previous step is rejected; inspect current replicas to confirm it remains 2. Try an invalid type:

~~~bash
kubectl patch tapp portal -n lab21 --type=merge -p '{"spec":{"replicas":"two"}}' --dry-run=server
kubectl get tapp portal -n lab21 -o yaml
~~~

A CR can be valid yet not have any corresponding workload. The API server validates shape, not business availability. Unknown fields may be rejected or pruned depending on request validation and schema. Use kubectl explain or CRD schema rather than inventing fields.

## Exercise 2 — Understand operator reconciliation

> **Related lab:** Connect reconciliation in [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) to custom resources. Gateway API ([Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md)) is a later practical application; existing Gateway objects are optional, not required.
A human can read a custom resource and create a Deployment; an operator automates it repeatedly, handles updates and failures, and reports status. Reconciliation is level-driven, not merely a one-time install script. Inspect Gateway API CRDs if installed in [Lab 16](../03-services-and-networking/Lab_16_Gateway_API.md); controller-specific resources are an example of API extension.

### Hands-on simulated reconciliation (no controller code required)

We will manually act as a controller for the portal CR. This is deliberately not an actual operator; a human performs each step. The desired CR specifies two replicas after Exercise 1, but conserve capacity by changing it to one first.

~~~bash
kubectl patch tapp portal -n lab21 --type=merge -p '{"spec":{"replicas":1}}'
kubectl get tapp portal -n lab21 -o yaml
kubectl get deployments,pods -n lab21
kubectl create deployment portal -n lab21 --image=nginx:stable-alpine --replicas=1
kubectl set resources deployment portal -n lab21 --requests=cpu=10m,memory=16Mi --limits=memory=64Mi
kubectl rollout status deployment/portal -n lab21 --timeout=120s
GEN=$(kubectl get tapp portal -n lab21 -o jsonpath='{.metadata.generation}')
kubectl patch tapp portal -n lab21 --subresource=status --type=merge -p "{\"status\":{\"phase\":\"Ready\",\"observedGeneration\":$GEN}}"
kubectl get tapp portal -n lab21
kubectl get tapp portal -n lab21 -o yaml
~~~

Only use status updates on our own training CR. Status records what we actually checked; it is not proof that Kubernetes will keep it accurate without a controller. observedGeneration identifies which spec generation has been reconciled.

~~~text
Read spec (replicas=1)
      |
observe actual Deployment (1 ready)
      |
compare desired and actual -> already matches
      |
record status phase=Ready, observedGeneration=current

If actual Deployment removed:
      read spec again -> actual absent -> recreate -> report
~~~

Delete the training Deployment and inspect:

~~~bash
kubectl delete deployment portal -n lab21
kubectl get tapp portal -n lab21 -o yaml
kubectl get deployments,pods -n lab21
~~~

The status can remain Ready even though the Deployment is gone. Only a real controller would watch and reconcile drift automatically. It must use idempotent operations, permissions scoped to its tasks, retry/backoff, status reporting and lifecycle ownership. Do not write a fake status in a real operator-managed resource. A real operator typically uses ownerReferences and controller permissions; manually created portal Deployment is not owned by the CR.

Finalizers can allow a controller to perform cleanup before a custom resource disappears. Do not add arbitrary finalizers or remove a functioning operator's finalizer merely to force deletion.

## Exercise 3 — Optional real operator: cert-manager

> **Related lab:** For this optional section only, complete Helm in [Lab 14 - Helm and Kustomize](Lab_14_Helm_and_Kustomize.md) and review Secrets in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md). It is not a prerequisite for [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md).
Certificate management is a real use case: a Certificate CR expresses desired TLS material; cert-manager issues/renews it. Use only a self-signed private certificate; no external CA or public DNS. Check memory and clean earlier labs. Monitoring is introduced in the next lab. If cert-manager already exists, do not install another instance. The cert-manager 1.22 support matrix lists Kubernetes 1.34–1.38, with v1.35 among tested versions. Pin the published v1.22.0 chart for this lab and verify available newer supported patches and Helm instructions at https://cert-manager.io/docs/releases/. Chart has controller, cainjector and webhook; all reserve memory. Render/inspect before install.
~~~bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm search repo jetstack/cert-manager --versions
CM_VERSION=v1.22.0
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

### What the optional operator demonstrates

~~~text
Certificate (desired DNS name and issuer)
       |
 cert-manager controller sees request
       |
 Issuer (local self-signed) + CertificateRequest
       |
 Secret demo-tls (certificate / key)
       |
 Certificate Ready status
~~~

A self-signed certificate is useful for isolated training but is not trusted by browsers by default. No public issuer, DNS challenge, cloud API or paid service is needed. The webhook validates/defaults resources; cainjector manages CA data for appropriate resources. The chart's three components consume more memory than our manual example, so only run it if the larger control plane has capacity and no existing cert-manager installation. Never reveal private keys or delete another application's certificates.

After deleting the training Secret, poll without excessive traffic:

~~~bash
kubectl wait --for=condition=Ready certificate/demo-cert -n lab21 --timeout=180s
kubectl get secret demo-tls -n lab21
kubectl describe certificate demo-cert -n lab21
~~~

The wait condition could already be true briefly, so additionally verify the Secret exists and inspect events. If not recreated yet, allow controller reconciliation and inspect the actual controller Deployment name and logs. Never repeatedly delete real production Secrets to test renewal.

## Troubleshooting and CKA practice

| Symptom | Next check |
|---|---|
| No matches for kind | CRD established, group/version/kind |
| Schema validation error | declared field types, required values, range |
| CR exists but no workloads | no reconciler installed or permissions/configuration issue |
| Status stale | controller readiness, observedGeneration, errors |
| Object cannot be deleted | finalizer/owner dependency; do not bypass casually |
| Webhook admission error | webhook Pods, Service endpoints and API reachability |
| Certificate Not Ready | Issuer, CertificateRequest, messages/events |
| Secret missing | controller reconciliation and namespace |

~~~bash
kubectl get crd trainingapps.training.example.com
kubectl describe crd trainingapps.training.example.com
kubectl get tapp -A -o yaml
kubectl describe tapp portal -n lab21
kubectl get events -n lab21 --sort-by=.metadata.creationTimestamp
kubectl explain customresourcedefinition.spec.versions
~~~

**40-mark assessment:** register a namespaced CRD with integer validation (8); create a valid CR and reject invalid spec (8); inspect API discovery and schema (8); manually compare desired/actual state and explain controller drift (8); distinguish spec, status, finalizer, scope and safe deletion; optional observe real certificate reconciliation (8).

Knowledge check:

- CRD vs CR? API definition vs instance.
- Does a CRD run a workload? No.
- Where does a Namespaced CR live? In a namespace; its CRD is cluster-scoped.
- Why validate schema? Reject malformed desired state before reconciliation.
- What is the purpose of status? Report observed state; stale without a controller.
- What is observedGeneration? Indicates which desired spec generation was processed.
- What makes an operator useful? Repeated domain-specific reconciliation.
- Why not immediately delete a CRD? Every instance of that type may be removed.
- Should all operators have cluster-admin? No; scope necessary permissions.
- Why limit optional cert-manager? Multiple components and constrained RAM.

## Practice and cleanup
Explain CRD vs CR vs operator, create another TrainingApp and demonstrate invalid schema. Delete custom resources before CRD (CRD deletion removes instances across cluster; only our dedicated CRD).
~~~bash
kubectl delete ns lab21
kubectl delete crd trainingapps.training.example.com
 # Only if this lab installed the release and no other workloads depend on it
helm uninstall lab21-cert -n cert-manager
~~~
Only uninstall if this lab created that release and no other workloads depend on it; follow cert-manager uninstall docs before deleting its namespace or CRDs. Shared CRDs must not be deleted. References: https://v1-35.docs.kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/ ; https://cert-manager.io/docs/installation/helm/

