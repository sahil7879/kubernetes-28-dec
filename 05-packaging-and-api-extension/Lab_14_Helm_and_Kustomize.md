# Lab 14 — Helm and Kustomize

**Level:** Beginner to intermediate, CKA  
**Cluster:** Kubernetes v1.35 on kubeadm, Ubuntu 24.04, Calico and containerd. One t3.medium control plane, two t3.micro workers.  
**Outcome:** Package a repeatable application, install/upgrade/roll back its release, render and customize shared YAML for two environments.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Read/write Kubernetes YAML.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Deployments and rollout.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — ConfigMap generation.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Service manifests.

**Related topics / optional prerequisites:**

- [Lab 15 - Ingress with NGINX and Helm](../03-services-and-networking/Lab_15_Ingress_with_NGINX_and_Helm.md) — Install Ingress controller with Helm.
- [Lab 16 - Gateway API](../03-services-and-networking/Lab_16_Gateway_API.md) — Install Gateway controller.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Optional CSI Kustomize installation.
- [Lab 21 - CRDs and Operators](Lab_21_CRDs_and_Operators.md) — Optional operator Helm installation.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Monitoring charts.

[Back to the lab library](../README.md)

## 1. Why use deployment tools?

Consider a team whose application has a Deployment and Service. Development uses one replica and production uses two; environment-specific settings differ. Copying every YAML file into dev and prod makes updates error-prone. Helm solves packaging and release lifecycle; Kustomize solves declarative overlays over reusable plain YAML.

~~~text
Helm                                         Kustomize
Chart.yaml + values + templates               base YAML
           |                                    |
           v                          +---------+---------+
      render using values             dev overlay      prod overlay
           |                          prefix/env       prefix/env/replicas
           v                              |                 |
       Kubernetes YAML                    v                 v
           |                          rendered YAML     rendered YAML
           v                              |                 |
      Helm release history              kubectl apply -k
~~~

| Feature | Helm | Kustomize |
|---|---|---|
| Input | Reusable chart with Go templates | Plain YAML plus overlays and transformations |
| Config | Values and template functions | Patches, name/namespace and image transformations |
| State/history | Named release with revisions in cluster by default | No independent release history; keep source in Git |
| Typical use | Install versioned third-party packages and your apps | Maintain environment differences without copying entire YAML files |
| Preview | helm template | kubectl kustomize |
| Deploy | helm install/upgrade | kubectl apply -k |
| Rollback | helm rollback release revision | Reapply earlier known-good configuration |
| Dependencies | Chart dependencies | Bases/resources, not package dependency management |

Neither tool replaces Kubernetes controllers. They construct or submit API resources, and the controllers reconcile them. A Helm release is not the same as a Deployment revision: chart updates might change Service values without replacing Pods. Kustomize neither runs a server in your cluster nor needs a separate install when kubectl provides it.

Real-world examples: a platform team installs a monitoring chart with small custom values; application developers maintain a common backend base and different dev/prod overlays. GitOps platforms can render both tools, but GitOps is outside the hands-on scope of this lab.

## 2. Preflight and Helm installation

Run commands from the Ubuntu control plane. Use one small nginx replica at a time; avoid installing large third-party charts. Verify that your cluster is reachable:

~~~bash
kubectl version
kubectl get nodes
helm version
~~~

If helm is not installed, the next section installs it. The Helm 4 support matrix lists 4.3.x for Kubernetes 1.34–1.37, including our v1.35 cluster. The example pins v4.3.3, a published stable release; check the official matrix and release page for a newer compatible supported patch before using this in a production environment. An existing compatible Helm 3/4 version may be retained for these common commands; never upgrade blindly just to finish a lab.

## Objectives
Package and customize Kubernetes manifests on our Kubernetes v1.35 kubeadm cluster. Helm packages applications and tracks releases; Kustomize modifies plain YAML without templating. Use one lightweight replica at a time. If Helm is already installed, reuse it. Otherwise install a compatible release using the official steps below.

## Prerequisite — Install Helm on master if absent

Check the Helm version support policy for Kubernetes 1.35, then download a compatible stable version from https://github.com/helm/helm/releases. Use official release verification instructions at https://helm.sh/docs/intro/install/. For an Ubuntu amd64 VM, choose the linux-amd64 artifact (use arm64 only if uname -m indicates ARM). Set HELM_VERSION to the selected release including v. 

~~~bash
uname -m
HELM_VERSION=v4.3.3
curl -fLO "https://get.helm.sh/helm-$HELM_VERSION-linux-amd64.tar.gz"
curl -fLO "https://get.helm.sh/helm-$HELM_VERSION-linux-amd64.tar.gz.sha256sum"
sha256sum -c "helm-$HELM_VERSION-linux-amd64.tar.gz.sha256sum" || exit 1
tar -xzf "helm-$HELM_VERSION-linux-amd64.tar.gz"
sudo install -m 0755 linux-amd64/helm /usr/local/bin/helm
helm version
~~~

If checksum verification fails, stop. Install only once; no Helm component on workers is necessary.
## Exercise 1 — Create a chart

> **Related lab:** Review Deployment and Service templates in [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) and [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md).
~~~bash
mkdir -p ~/cka-labs/lab14/tiny-web/templates
cd ~/cka-labs/lab14
helm version
helm create example-chart
ls example-chart
~~~
Chart.yaml is chart metadata, values.yaml contains defaults, templates contain objects to render. helm create produces a scaffold for inspection; we build a smaller custom chart for these nodes. Create a minimal chart instead of relying on version-dependent scaffolding.

### Chart structure and terminology

~~~text
lab14/
  example-chart/             generated scaffold, not installed
  tiny-web/
    Chart.yaml              chart metadata
    values.yaml             default configuration
    templates/
      app.yaml              Deployment and Service templates
~~~

Chart = distributable package. Release = one installed instance of a chart in a namespace (e.g., lab-web). Revision = number of a release operation. Repository = chart distribution location. values.yaml is configuration passed to the rendering engine; it is not a Kubernetes ConfigMap by default.

| Key | Meaning |
|---|---|
| apiVersion: v2 | Chart format supported by Helm 3 and 4 |
| version | Chart package semantic version, here 0.1.0 |
| appVersion | Informational application version; does not automatically set the image |
| .Release.Name | Name selected by helm install |
| .Values.replicaCount | Merges defaults, user-supplied files and command-line overrides |
| quote | Converts a value to a quoted YAML string |

Helm stores release information in Kubernetes Secrets by default; this does not mean chart values or rendered manifests are encrypted by default. Do not include real credentials in values, command history or source repositories.

Create tiny-web/Chart.yaml:
~~~yaml
apiVersion: v2
name: tiny-web
description: CKA lightweight web chart
type: application
version: 0.1.0
appVersion: "1"
~~~
Create tiny-web/values.yaml:
~~~yaml
replicaCount: 1
image: nginx:stable-alpine
servicePort: 80
~~~
Create tiny-web/templates/app.yaml:
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
      - name: web
        image: {{ .Values.image | quote }}
        ports:
        - containerPort: 80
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
  name: {{ .Release.Name }}
spec:
  selector:
    app: {{ .Release.Name }}
  ports:
  - port: {{ .Values.servicePort }}
    targetPort: 80
~~~
.Release.Name identifies each release; .Values reads defaults and overrides; quote makes a YAML string. kubectl cannot apply unrendered templates.

~~~bash
helm lint tiny-web
helm template lab-web tiny-web
kubectl create ns lab14-helm
helm install lab-web tiny-web -n lab14-helm --wait
helm list -n lab14-helm
kubectl get deploy,svc,pods -n lab14-helm
helm get manifest lab-web -n lab14-helm
~~~
Expected one Ready Pod and Service port 80. helm template renders without installation.

### Inspect rendered values and test application access

The template cannot be applied directly with kubectl. Render it locally and compare differences.

~~~bash
helm lint tiny-web
helm template lab-web tiny-web -n lab14-helm > rendered-default.yaml
helm template lab-web tiny-web -n lab14-helm --set servicePort=8080 > rendered-custom.yaml
diff -u rendered-default.yaml rendered-custom.yaml
helm status lab-web -n lab14-helm
helm get values lab-web -n lab14-helm --all
kubectl get endpointslice -n lab14-helm -l kubernetes.io/service-name=lab-web
kubectl port-forward -n lab14-helm service/lab-web 18080:80
~~~

A diff exit code of 1 means differences exist. Only Service port changes; nginx still listens on 80. In a second control-plane SSH session run curl http://127.0.0.1:18080. Expect HTML, then stop port-forward with Ctrl+C. Do not independently apply rendered files over resources managed by Helm.

### Chart discovery and version pinning

~~~bash
helm repo list
helm search hub nginx
~~~

Hub search requires public Internet access; inspect publisher, support status, values and capacity before using any result. A repository workflow is helm repo add NAME URL, helm repo update, helm search repo NAME/CHART --versions, helm show values NAME/CHART --version VERSION and then render/install a pinned chart. No external chart needs to be installed for this exercise.

## Exercise 2 — Upgrade and rollback
~~~bash
helm upgrade lab-web tiny-web -n lab14-helm --set servicePort=8080 --wait
helm get values lab-web -n lab14-helm
helm history lab-web -n lab14-helm
kubectl get svc -n lab14-helm
helm rollback lab-web 1 -n lab14-helm --wait
kubectl get svc -n lab14-helm
helm package tiny-web
helm uninstall lab-web -n lab14-helm
~~~
Upgrade changes Service port, not targetPort. Rollback creates a new revision using prior settings. Use a values file for tracked changes. Do not put real passwords into chart values.

### Exercise 2B - Repeatable values file and package life cycle

After the earlier uninstall, save training-values.yaml:

~~~yaml
replicaCount: 1
image: nginx:stable-alpine
servicePort: 8081
~~~

~~~bash
helm upgrade --install lab-web tiny-web -n lab14-helm -f training-values.yaml --wait --timeout 120s
helm get values lab-web -n lab14-helm
helm get values lab-web -n lab14-helm --all
kubectl get svc lab-web -n lab14-helm
helm upgrade --install lab-web tiny-web -n lab14-helm -f training-values.yaml --set servicePort=8082 --wait --timeout 120s
helm history lab-web -n lab14-helm
kubectl get svc -n lab14-helm
helm rollback lab-web 1 -n lab14-helm --wait --timeout 120s
kubectl get svc -n lab14-helm
helm uninstall lab-web -n lab14-helm
~~~

Expected service ports 8081, 8082, 8081. CLI --set overrides the values file. A normal uninstall removes history by default; the fresh install starts at revision 1. In real environments always check helm history. Helm rollback cannot automatically restore external data.

Package inspection (the previous package command created the archive):

~~~bash
helm show chart tiny-web-0.1.0.tgz
helm show values tiny-web-0.1.0.tgz
helm template package-test tiny-web-0.1.0.tgz
~~~

Helm 4 has upgrade --rollback-on-failure; inspect helm upgrade --help for the version-specific option. Treat failed upgrades carefully and understand which resources/data can be restored.

### Kustomize directory design

~~~text
kustomize/
  base/
    app.yaml
    kustomization.yaml
  overlays/
    dev/kustomization.yaml
    prod/kustomization.yaml
~~~

A Kustomization is a build instruction, not a Kubernetes workload submitted directly to the API. kubectl kustomize emits YAML and apply -k renders and applies it. namePrefix changes names and supported resource references, namespace sets the namespace, configMapGenerator derives configuration objects, and patches target a specific object. The base stays environment-independent.

## Exercise 3 — Kustomize base and overlays

> **Related lab:** Review ConfigMaps in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) before using configMapGenerator. The same packaging approach appears in [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) and [Lab 28 - CKA mock examination](../08-exam-practice/Lab_28_CKA_Mock_Examination.md).
~~~bash
mkdir -p kustomize/base kustomize/overlays/dev kustomize/overlays/prod
~~~
Create kustomize/base/app.yaml:
~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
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
      - name: web
        image: nginx:stable-alpine
        ports:
        - containerPort: 80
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
spec:
  selector:
    app: web
  ports:
  - port: 80
~~~
Create kustomize/base/kustomization.yaml:
~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- app.yaml
~~~
Create kustomize/overlays/dev/kustomization.yaml:
~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base
namespace: lab14-dev
namePrefix: dev-
configMapGenerator:
- name: settings
  literals:
  - ENV=development
patches:
- target:
    kind: Deployment
    name: web
  patch: |-
    - op: add
      path: /spec/template/spec/containers/0/env
      value:
      - name: ENV
        valueFrom:
          configMapKeyRef:
            name: settings
            key: ENV
~~~
Create kustomize/overlays/prod/kustomization.yaml (complete file):

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
namespace: lab14-prod
namePrefix: prod-
replicas:
  - name: web
    count: 2
configMapGenerator:
  - name: settings
    literals:
      - ENV=production
patches:
  - target:
      kind: Deployment
      name: web
    patch: |-
      - op: add
        path: /spec/template/spec/containers/0/env
        value:
          - name: ENV
            valueFrom:
              configMapKeyRef:
                name: settings
                key: ENV
~~~

The dev and prod overlays both reference the base. The production replicas transformer is applied to the Deployment named web before/with name transformation; the final name is prod-web. The patch adds an environment variable whose ConfigMap name reference is also transformed to match the generated hashed name. This is why references should be structured fields rather than arbitrary strings.
~~~bash
kubectl create ns lab14-dev
kubectl create ns lab14-prod
kubectl kustomize kustomize/overlays/dev
kubectl kustomize kustomize/overlays/prod
kubectl apply -k kustomize/overlays/dev
kubectl rollout status deploy/dev-web -n lab14-dev
kubectl exec -n lab14-dev deploy/dev-web -- printenv ENV
kubectl get cm -n lab14-dev
~~~
Observe prefixed names, generated hashes, and references. Kustomize uses the hash to trigger rollouts when data changes. Before applying prod, remove dev to conserve resources:
~~~bash
kubectl delete -k kustomize/overlays/dev
kubectl apply -k kustomize/overlays/prod
kubectl get deploy,pods -n lab14-prod
kubectl rollout status deploy/prod-web -n lab14-prod --timeout=120s
kubectl exec -n lab14-prod deploy/prod-web -- printenv ENV
~~~
If the second replica cannot schedule, investigate requests; render-only prod is fine.

### Exercise 4 - Change ConfigMap data and observe a rollout

Delete the production overlay's workloads before deploying dev again to conserve resources. The prod namespace is preserved.

~~~bash
kubectl delete -k kustomize/overlays/prod
kubectl apply -k kustomize/overlays/dev
kubectl rollout status deploy/dev-web -n lab14-dev --timeout=120s
kubectl get cm -n lab14-dev
kubectl exec -n lab14-dev deploy/dev-web -- printenv ENV
~~~

Edit only the dev overlay. Change ENV=development to ENV=testing inside configMapGenerator, leaving the base and prod files untouched.

~~~bash
kubectl kustomize kustomize/overlays/dev > dev-updated.yaml
kubectl diff -k kustomize/overlays/dev
kubectl apply -k kustomize/overlays/dev
kubectl rollout status deploy/dev-web -n lab14-dev --timeout=120s
kubectl get cm -n lab14-dev
kubectl exec -n lab14-dev deploy/dev-web -- printenv ENV
kubectl get rs -n lab14-dev
~~~

Diff exit 1 means changes were found. Expected: a new ConfigMap hash, new Pod template reference, Deployment rollout, ENV=testing. Old generated ConfigMaps are not automatically removed by a plain apply; clean only the lab namespace later. Revert literal to development in the source and reapply; check value again. This is source-based rollback, not Helm release rollback.

## Troubleshooting

| Issue | Check |
|---|---|
| Chart template fails | helm lint, helm template --debug; quote strings and inspect values |
| Release pending or failed | helm status/history, Pod events and available node resources |
| Release already exists | use helm upgrade or intended upgrade --install, verify namespace |
| Chart resource conflicts with existing object | inspect ownership labels/annotations; don't force adoption |
| Kustomize resource missing | resources relative path is interpreted from kustomization directory |
| Patch target not found | original resource name/kind, exact path and patch indentation |
| Generated reference wrong | inspect render, use supported structured ConfigMap references |
| Namespace missing | create the intended namespace first |
| Old generated ConfigMap remains | normal apply does not automatically prune stale generated objects |
| Pod Pending | describe and requests; return to one replica on small workers |

~~~bash
helm list -A
helm status lab-web -n lab14-helm
kubectl get events -n lab14-dev --sort-by=.metadata.creationTimestamp
kubectl kustomize kustomize/overlays/dev
kubectl explain deployment.spec.template.spec.containers
~~~

The status command is useful if a release exists; after uninstall NotFound is expected. Do not use helm uninstall on shared releases.

## CKA assessment (40 marks)

- Create a minimal application chart and render it; identify .Values and .Release.Name (8).
- Install a one-replica chart, override the Service port and verify it (8).
- Roll back to a recorded revision and verify the original port (8).
- Render two Kustomize overlays with independent namespace and configuration (8).
- Change only a generated ConfigMap value and prove the Pod receives it (8).

Answer patterns are the commands and manifests in exercises 1–4. Complete lifecycle cleanup after practice.

## Knowledge check

1. Chart versus release? Package versus one installed instance.
2. Chart version versus appVersion? Package version versus informational application version.
3. Does helm template install resources? No.
4. How do values files and --set relate? Later command-line values override file values.
5. Why use helm history? Identify revision and changes before rollback.
6. Does Helm rollback restore external data? No.
7. What is a Kustomize base? Shared plain resource configuration.
8. What is an overlay? Environment-specific modifications of base resources.
9. Why might a generated ConfigMap name change? Content-dependent hash.
10. Does kubectl apply -k create a Helm release? No.
11. Why render before applying? Verify names, namespace, images, patches and configuration.
12. Why not commit real credentials in values or secretGenerator files? They may be visible in source, release or rendered configuration.

## Practice
1. Add images transformer (name nginx, newTag stable-alpine or a verified tag).
2. Change development ConfigMap value, render, and compare hash.
3. Use secretGenerator with a local non-sensitive training literal; note it encodes, not encrypts.
4. Explain Helm revision rollback vs Kustomize reapplying an earlier configuration.

## Cleanup
~~~bash
kubectl delete ns lab14-helm lab14-dev lab14-prod
~~~
References: https://docs.helm.sh/docs/topics/version_skew/ ; https://github.com/helm/helm/releases/tag/v4.3.3 ; https://helm.sh/docs/intro/install/ ; https://v1-35.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/


