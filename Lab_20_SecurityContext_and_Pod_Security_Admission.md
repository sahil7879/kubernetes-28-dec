# Lab 20 — SecurityContext and Pod Security Admission

## Overview
After ServiceAccounts and RBAC, learn how to restrict what code can do inside a Pod. RBAC controls Kubernetes API requests; SecurityContext controls process privileges; Pod Security Admission checks Pod specs against standards. Run only harmless commands in a disposable namespace. Never modify kube-system admission settings.

## Exercise 1 — Process identity
~~~bash
kubectl create ns lab20
kubectl run identity -n lab20 --image=busybox:1.37 --command -- sleep 600
kubectl exec -n lab20 identity -- id
kubectl delete pod identity -n lab20
~~~
Most BusyBox containers default to root unless specified. Root inside a container is not automatically identical to host root access, but unnecessary privilege increases risk.

Create nonroot.yaml:
~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: nonroot
  namespace: lab20
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: demo
    image: busybox:1.37
    command: [sh, -c, "id; sleep 600"]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: [ALL]
    volumeMounts:
    - mountPath: /data
      name: scratch
    resources:
      requests:
        cpu: 5m
        memory: 8Mi
      limits:
        memory: 32Mi
  volumes:
  - name: scratch
    emptyDir: {}
~~~
~~~bash
kubectl apply -f nonroot.yaml
kubectl logs nonroot -n lab20
kubectl exec -n lab20 nonroot -- id
kubectl exec -n lab20 nonroot -- touch /rootfile
kubectl exec -n lab20 nonroot -- touch /data/allowed
kubectl exec -n lab20 nonroot -- ls -l /data
~~~
Expected uid/gid 1000, supplementary group 2000, failed root filesystem write, successful emptyDir write. Pod-level settings apply by default; container-level security settings can override corresponding fields. fsGroup helps manage shared volume permissions for supported volume types. Seccomp restricts system calls; capabilities divide traditional root powers. Never add ALL or privileged=true as a workaround.

## Exercise 2 — Pod Security Standards and admission
Privileged: least restrictive; Baseline: blocks known risky settings; Restricted: stronger hardening. PSA labels are per namespace. enforce rejects, warn returns warnings and audit annotates audit events if auditing configured.
~~~bash
kubectl create ns lab20-restricted
kubectl label ns lab20-restricted pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.35 pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=v1.35
kubectl run rejected -n lab20-restricted --image=busybox:1.37 --command -- sleep 600
~~~
Expected Forbidden: default Pod lacks required restricted controls. Reuse nonroot.yaml, change namespace to lab20-restricted, apply and inspect.
~~~bash
kubectl apply -f nonroot.yaml
kubectl get pods -n lab20-restricted
~~~
Ensure edited namespace is correct. Restricted expects non-root, explicit seccomp, no privilege escalation, drop ALL capabilities, allowed volume types; NET_BIND_SERVICE can optionally be added if necessary. Read-only filesystem is useful hardening but not a restricted requirement.

## Exercise 3 — Warn first, then enforce
~~~bash
kubectl create ns lab20-warn
kubectl label ns lab20-warn pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=v1.35
kubectl run warn-demo -n lab20-warn --image=busybox:1.37 --command -- sleep 600
kubectl get pods -n lab20-warn
kubectl delete pod warn-demo -n lab20-warn
~~~
Warnings don't prevent admission, unlike enforce. In production assess workload compatibility before changing namespace enforcement. Existing Pods may remain when labeling changes; new Pod creation is checked.

## Practice
1. Create non-root Pod with user 2000; verify id.
2. Explain why mounting a writable emptyDir works with readOnlyRootFilesystem.
3. Use server-side dry run with insecure manifests to inspect PSA errors, without creating risky Pods.
4. Distinguish PSA, RBAC, NetworkPolicy and external admission policy engines. ValidatingAdmissionPolicy can add custom checks; don't modify global admission in the classroom.

## Cleanup
~~~bash
kubectl delete ns lab20 lab20-restricted lab20-warn
~~~
Official reference: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ ; https://kubernetes.io/docs/concepts/security/pod-security-standards/ ; https://kubernetes.io/docs/concepts/security/pod-security-admission/

