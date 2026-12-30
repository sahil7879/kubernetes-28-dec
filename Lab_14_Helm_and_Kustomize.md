# Lab 14 — Helm and Kustomize

## Objectives
Package and customize Kubernetes manifests on our Kubernetes v1.35 kubeadm cluster. Helm packages applications and tracks releases; Kustomize modifies plain YAML without templating. Use one lightweight replica at a time. If Helm is already installed, reuse it. Otherwise install a compatible release using the official steps below.

## Prerequisite — Install Helm on master if absent

Check the Helm version support policy for Kubernetes 1.35, then download a compatible stable version from https://github.com/helm/helm/releases. Use official release verification instructions at https://helm.sh/docs/intro/install/. For an Ubuntu amd64 VM, choose the linux-amd64 artifact (use arm64 only if uname -m indicates ARM). Set HELM_VERSION to the selected release including v. 

~~~bash
uname -m
HELM_VERSION=vREPLACE_WITH_COMPATIBLE_HELM_VERSION
curl -fLO "https://get.helm.sh/helm-$HELM_VERSION-linux-amd64.tar.gz"
curl -fLO "https://get.helm.sh/helm-$HELM_VERSION-linux-amd64.tar.gz.sha256sum"
sha256sum -c "helm-$HELM_VERSION-linux-amd64.tar.gz.sha256sum"
tar -xzf "helm-$HELM_VERSION-linux-amd64.tar.gz"
sudo install -m 0755 linux-amd64/helm /usr/local/bin/helm
helm version
~~~

If checksum verification fails, stop. Install only once; no Helm component on workers is necessary.
## Exercise 1 — Create a chart
~~~bash
mkdir -p ~/lab14/tiny-web/templates
cd ~/lab14
helm version
helm create example-chart
ls example-chart
~~~
Chart.yaml is chart metadata, values.yaml contains defaults, templates contain objects to render. Create a minimal chart instead of relying on version-dependent scaffolding. Create tiny-web/Chart.yaml:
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

## Exercise 3 — Kustomize base and overlays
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
Copy dev overlay to prod. Edit namespace to lab14-prod, namePrefix to prod-, ENV=production, and add at top level:
~~~yaml
replicas:
- name: web
  count: 2
~~~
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
kubectl exec -n lab14-prod deploy/prod-web -- printenv ENV
~~~
If the second replica cannot schedule, investigate requests; render-only prod is fine.

## Practice
1. Add images transformer (name nginx, newTag stable-alpine or a verified tag).
2. Change development ConfigMap value, render, and compare hash.
3. Use secretGenerator with a local non-sensitive training literal; note it encodes, not encrypts.
4. Explain Helm revision rollback vs Kustomize reapplying an earlier configuration.

## Cleanup
~~~bash
kubectl delete ns lab14-helm lab14-dev lab14-prod
~~~
References: https://helm.sh/docs/ ; https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/


