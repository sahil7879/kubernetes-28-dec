# Lab 15 — Ingress with F5 NGINX Ingress Controller and Helm

## Overview
Ingress exposes HTTP(S) routes through an installed controller. Community ingress-nginx was retired in March 2026; F5 NGINX Ingress Controller is a different maintained project. Use a single controller on the larger t3.medium control plane and ClusterIP access; no public port or AWS load balancer required. Clean previous labs before proceeding.

## Exercise 1 — Install controller
~~~bash
helm repo add nginx-stable https://helm.nginx.com/stable
helm repo update
helm search repo nginx-stable/nginx-ingress --versions
helm list -A
kubectl get ingressclass
~~~
Select stable chart compatible with K8s 1.35 per F5 release documentation. Chart 2.9.2 / controller 5.8.2 was identified for this version in the earlier course plan; verify availability and support before use. If another controller is installed, use a dedicated class or reuse only if appropriate. 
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
Expected Application-A and Application-B. Host header matches host rule. No DNS changes or SG inbound openings. For local browser access use SSH local forwarding as in monitoring lab (Lab 22).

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

## Exercise 4 — Optional TLS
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

## Practice and cleanup
Inspect class mismatch, incorrect host, missing Service and endpoint when response is 404/503. Explain how Ingress differs from NodePort. Stop forwards; uninstall only own release:
~~~bash
kubectl delete ns lab15-web
helm uninstall lab-nginx -n lab15-ingress
kubectl delete ns lab15-ingress
rm -f lab15.key lab15.crt
~~~
References: https://docs.nginx.com/nginx-ingress-controller/installation/installing-nic/installation-with-helm/ ; https://kubernetes.io/docs/concepts/services-networking/ingress/

