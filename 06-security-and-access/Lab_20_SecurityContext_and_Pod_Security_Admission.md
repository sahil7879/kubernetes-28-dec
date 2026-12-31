# Lab 20 — SecurityContext and Pod Security Admission

**Level:** Beginner to intermediate CKA  
**Environment:** Kubernetes v1.35 kubeadm, Ubuntu 24.04, containerd, Calico; 1 t3.medium control plane, 2 t3.micro workers.  
**Goal:** Understand Linux process identity, harden a Pod's securityContext, apply namespace Pod Security Standards and diagnose admission rejection.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod YAML and container commands.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — Secret mounts/credential basics.
- [Lab 19 - ServiceAccounts and RBAC](Lab_19_ServiceAccounts_and_RBAC.md) — ServiceAccounts and RBAC concepts.

**Related topics / optional prerequisites:**

- [Lab 08 - Advanced scheduling and DaemonSets](../02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) — Node scheduling security boundaries.
- [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md) — Network isolation.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Admission rejection troubleshooting.

[Back to the lab library](../README.md)

## 1. Why do we need process-level security?

Imagine a customer-facing application compromised through a vulnerable dependency. RBAC limits Kubernetes API calls, but the application still runs as a Linux process. If it runs with unnecessary root privileges, unrestricted filesystem writes, or access to host devices, the impact of a compromise can increase. Workload hardening reduces unnecessary privileges while retaining application functionality.

~~~text
API request from a user / service identity
        |
 authentication + RBAC authorization
        |
 Pod Security Admission validates requested Pod configuration
        |
 scheduler + kubelet + runtime start container
        |
 Linux user/group, capabilities, seccomp,
 filesystem permissions and mounts restrict operation
        |
 NetworkPolicy separately restricts connections
~~~

| Control | What it controls | Example |
|---|---|---|
| RBAC | Kubernetes API actions | Can read Pods but not delete them |
| NetworkPolicy | Pod network connectivity | Allow TCP/80 between selected workloads |
| SecurityContext | Runtime process security settings | Run UID 1000, drop capabilities |
| Pod Security Admission (PSA) | Pod configuration allowed by policy | Reject a new noncompliant Pod |
| Application authorization | User access within application | Allow only account owner to view records |

A Linux container is not a full virtual machine; it shares the host kernel. Running as root inside a container does not automatically grant all host privileges, but avoid unnecessary authority. Privileged mode, host namespaces and uncontrolled host mounts can substantially weaken isolation and do not belong in ordinary app manifests. We will not run privileged workloads or alter host security configuration.

### Linux security vocabulary

| Field/concept | Meaning |
|---|---|
| runAsUser | Numeric UID for process identity |
| runAsGroup | Primary GID |
| runAsNonRoot | Require non-root identity at startup |
| fsGroup | Supplementary group used for supported volume permissions |
| supplementalGroups | Additional process group IDs |
| capabilities | Fine-grained kernel privileges beyond ordinary operations |
| allowPrivilegeEscalation | false sets no-new-privileges where applicable |
| seccompProfile | Limits available Linux system calls; RuntimeDefault uses runtime policy |
| readOnlyRootFilesystem | Container image root filesystem is mounted read-only; separate volumes can be writable |
| privileged | Broad privileges, not appropriate for normal apps |

Pod-level settings establish defaults for applicable container fields. Container-level settings override corresponding Pod settings. Not all fields are available at both levels: fsGroup is Pod-level, readOnlyRootFilesystem and capabilities are container-level. Security requirements also depend on Linux filesystem permissions and image compatibility.

## 2. Preflight and safe lab environment

~~~bash
kubectl version
kubectl get nodes
kubectl get ns --show-labels
mkdir -p ~/cka-labs/lab20
cd ~/cka-labs/lab20
kubectl explain pod.spec.securityContext
kubectl explain pod.spec.containers.securityContext
~~~

Use dedicated namespaces only. The default admission policies of your cluster may already enforce Baseline or Restricted; if an intentionally noncompliant test is rejected earlier than expected, treat it as evidence of existing protection. Never weaken a shared namespace, disable admission globally, or attempt a host access demonstration. Use idle tiny containers, clean earlier resources, and wait for Ready before exec.

## Overview
After ServiceAccounts and RBAC, learn how to restrict what code can do inside a Pod. RBAC controls Kubernetes API requests; SecurityContext controls process privileges; Pod Security Admission checks Pod specs against standards. Run only harmless commands in a disposable namespace. Never modify kube-system admission settings.

## Exercise 1 — Process identity

> **Related lab:** Review process isolation in [Lab 01 - Docker containers](../00-docker-foundations/Lab_01_Docker_Containers.md) and Pod commands in [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md).
~~~bash
kubectl create ns lab20
kubectl run identity -n lab20 --image=busybox:1.37 --command -- sleep 600
kubectl wait --for=condition=Ready pod/identity -n lab20 --timeout=120s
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
kubectl wait --for=condition=Ready pod/nonroot -n lab20 --timeout=120s
kubectl logs nonroot -n lab20
kubectl exec -n lab20 nonroot -- id
kubectl exec -n lab20 nonroot -- touch /rootfile
kubectl exec -n lab20 nonroot -- touch /data/allowed
kubectl exec -n lab20 nonroot -- ls -l /data
~~~
Expected uid/gid 1000, supplementary group 2000, failed root filesystem write, successful emptyDir write. Pod-level settings apply by default; container-level security settings can override corresponding fields. fsGroup helps manage shared volume permissions for supported volume types. Seccomp restricts system calls; capabilities divide traditional root powers. Never add ALL or privileged=true as a workaround.

### Interpret the result, not only the manifest

~~~text
Pod securityContext (UID 1000, GID 1000, fsGroup 2000)
   |
 container securityContext (drop ALL, no escalation, read-only root)
   |
   +--- /rootfile attempt -> denied (read-only layer)
   |
   +--- /data/allowed     -> allowed (writable emptyDir)
~~~

~~~bash
kubectl exec -n lab20 nonroot -- ls -ld /data
kubectl exec -n lab20 nonroot -- sh -c 'grep -E "Uid:|Gid:|Groups:|CapEff:|NoNewPrivs:|Seccomp:" /proc/self/status'
kubectl exec -n lab20 nonroot -- touch /data/proof
kubectl exec -n lab20 nonroot -- ls -l /data/proof
~~~

Expected: UID/GID 1000, fsGroup 2000 in the group list, CapEff zero when all capabilities are dropped, NoNewPrivs 1, and Seccomp 2 on Linux when a filter is active. Values can vary by runtime/kernel; inspect rather than require exact formatting. RuntimeDefault uses the container runtime's default seccomp profile; do not treat it as a guarantee against every vulnerability. Writes to /data succeed because this is a separate supported writable volume.

### Exercise 1B - Show a safe startup failure and fix it

A Pod with runAsNonRoot true can pass admission but fail at runtime if the image or configured UID is root. Test with an explicit contradictory non-root identity in the disposable non-restricted namespace using a server dry run first, rather than weakening any policy.

Save identity-check.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: identity-check
  namespace: lab20
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 0
  containers:
    - name: demo
      image: busybox:1.37
      command: ["sleep", "600"]
~~~

~~~bash
kubectl apply --dry-run=server -f identity-check.yaml
~~~

On an unrestricted namespace the dry run may pass, because runtime validation of the actual UID happens at kubelet. If permitted, apply:

~~~bash
kubectl apply -f identity-check.yaml
kubectl get pod identity-check -n lab20
kubectl describe pod identity-check -n lab20
~~~

Expected: container cannot start due to runAsNonRoot conflicting with UID 0. If admission denies the request, skip the runtime observation and correct the manifest. Fix runAsUser to 1000, delete the disposable Pod if it exists and reapply:

~~~bash
kubectl delete pod identity-check -n lab20 --ignore-not-found
kubectl apply -f identity-check.yaml
kubectl wait --for=condition=Ready pod/identity-check -n lab20 --timeout=120s
kubectl exec -n lab20 identity-check -- id
kubectl delete pod identity-check -n lab20
~~~

If a stricter namespace already requires additional settings, use the full nonroot.yaml securityContext as the corrected pattern. The right solution is a compatible non-root image/configuration, not privileged mode.

### Capabilities and writable directories

Many applications expect to write logs, cache or temporary files. A read-only image filesystem may expose those assumptions. Mount specific writable emptyDir directories where needed; keep the rest immutable. If a service needs a network port, prefer an unprivileged application port (for example 8080) and use Service port 80 rather than granting broad capabilities. The Restricted standard allows adding only NET_BIND_SERVICE after dropping ALL when needed; do not add it unless the application actually requires it.

## Exercise 2 — Pod Security Standards and admission

> **Related lab:** Compare access authorization from [Lab 19 - ServiceAccounts and RBAC](Lab_19_ServiceAccounts_and_RBAC.md): RBAC grants API actions; admission validates the resulting Pod specification.
Privileged: least restrictive; Baseline: blocks known risky settings; Restricted: stronger hardening. PSA labels are per namespace. enforce rejects, warn returns warnings and audit annotates audit events if auditing configured.
~~~bash
kubectl create ns lab20-restricted
kubectl label ns lab20-restricted pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.35 pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=v1.35
kubectl run rejected -n lab20-restricted --image=busybox:1.37 --command -- sleep 600
~~~
Expected Forbidden: default Pod lacks required restricted controls. Copy nonroot.yaml to restricted.yaml, change metadata.namespace to lab20-restricted, apply and inspect.
~~~bash
cp nonroot.yaml restricted.yaml
nano restricted.yaml
# Save metadata.namespace as lab20-restricted before applying
kubectl apply --dry-run=server -f restricted.yaml
kubectl apply -f restricted.yaml
kubectl wait --for=condition=Ready pod/nonroot -n lab20-restricted --timeout=120s
kubectl get pods -n lab20-restricted
~~~
Ensure edited namespace is correct. Restricted expects non-root, explicit seccomp, no privilege escalation, drop ALL capabilities, allowed volume types; NET_BIND_SERVICE can optionally be added if necessary. Read-only filesystem is useful hardening but not a restricted requirement.

### Pod Security Standards versus admission mode

PSS describes three progressively restrictive profiles. PSA is the admission controller enforcing them through namespace labels. The version pin makes rules predictable for the selected Kubernetes minor version.

| Profile | Typical use | Key distinction |
|---|---|---|
| Privileged | Trusted system-level workload only where necessary | No PSS restrictions |
| Baseline | Ordinary workloads with basic isolation | Blocks known risky privileges, host namespaces and hostPath |
| Restricted | Stronger application hardening | Baseline plus required seccomp, non-root, privilege escalation restrictions and capability drop |

| Label mode | Behavior |
|---|---|
| enforce | Rejects violating Pod creation/update (subject to exemptions) |
| warn | Returns warnings without blocking |
| audit | Adds audit annotations if audit logging is configured |
| mode-version | Selects version of the profile checks |

PSA is not a runtime monitoring tool. Existing Pods may be warned about when labels are changed but not automatically terminated. Workload controllers' templates can generate warnings; actual Pod admission is where enforcement occurs. A Deployment may be accepted but fail to create its Pods due to enforcement.

Check the namespace labels explicitly:

~~~bash
kubectl get namespace lab20-restricted --show-labels
kubectl describe namespace lab20-restricted
~~~

Prefer server-side dry run for noncompliant examples. If the API server allows the intentionally rejected Pod, the restricted namespace might not actually enforce PSA as expected (e.g. an exemption); delete the test immediately and consult instructor. Do not change global admission settings.

The restricted.yaml copy keeps the original test intact. Check its namespace and verify that nonroot is Ready before proceeding.

## Exercise 3 — Warn first, then enforce
~~~bash
kubectl create ns lab20-warn
kubectl label ns lab20-warn pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=v1.35
kubectl run warn-demo -n lab20-warn --image=busybox:1.37 --command -- sleep 600
kubectl get pods -n lab20-warn
kubectl delete pod warn-demo -n lab20-warn
~~~
Warnings don't prevent admission, unlike enforce. In production assess workload compatibility before changing namespace enforcement. Existing Pods may remain when labeling changes; new Pod creation is checked.

## Exercise 4 - Compare baseline and restricted using dry run

Create a separate namespace with baseline enforced and restricted warnings. Pin both to v1.35.

~~~bash
kubectl create namespace lab20-baseline
kubectl label ns lab20-baseline pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/enforce-version=v1.35 pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=v1.35
kubectl run baseline-demo -n lab20-baseline --image=busybox:1.37 --dry-run=server --command -- sleep 600
~~~

An ordinary Pod may be allowed by Baseline but receive Restricted warnings. If additional cluster policy enforces stricter settings, record actual denial. Dry run does not start a container.

Now create a deliberately prohibited manifest called unsafe-check.yaml. **Never apply it without server dry run; it is solely an admission test.**

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: unsafe-check
  namespace: lab20-baseline
spec:
  containers:
    - name: demo
      image: busybox:1.37
      command: ["sleep", "600"]
      securityContext:
        privileged: true
~~~

~~~bash
kubectl apply --dry-run=server -f unsafe-check.yaml
kubectl get pods -n lab20-baseline
~~~

Baseline should reject privileged mode; no workload should be created. If it is accepted (for example because of user or namespace exemption), do not run it or try to bypass admission. Report to instructor.

Use recommended compliant application settings instead:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  namespace: lab20-restricted
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: worker
          image: busybox:1.37
          command: ["sh", "-c", "id; sleep 3600"]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 5m
              memory: 8Mi
            limits:
              memory: 32Mi
~~~

Save secure-app.yaml. This simple worker doesn't need API access or writeable filesystem. The token setting is an extra hardening choice, not a PSS requirement.

~~~bash
kubectl apply --dry-run=server -f secure-app.yaml
kubectl apply -f secure-app.yaml
kubectl rollout status deploy/secure-app -n lab20-restricted --timeout=120s
kubectl get pods -n lab20-restricted
kubectl logs deploy/secure-app -n lab20-restricted
kubectl exec -n lab20-restricted deploy/secure-app -- id
kubectl delete -f secure-app.yaml
~~~

This demonstrates hardening a Deployment template rather than manually editing a running Pod. For an existing workload, change its controller's template and allow a controlled rollout; do not patch forbidden immutable fields in a standalone Pod.

## Troubleshooting workflow

~~~text
Cannot create Pod -> inspect API error and namespace labels
      |
      +--> authorized? RBAC check
      +--> admitted? PSA / other admission checks
      |
Pod exists but cannot run -> describe Pod events -> UID/image/runtime
      |
Pod runs but write fails -> ls -ld mount, UID/GID, read-only status
~~~

| Symptom | What to inspect |
|---|---|
| Forbidden before Pod exists | actual error, RBAC, namespace PSA policy and version |
| Pod CreateContainerConfigError | incompatible runAsNonRoot or image user |
| Application cannot write /tmp | read-only filesystem, mount dedicated scratch if needed |
| Volume cannot write | permissions, fsGroup and volume type support |
| Missing log access | RBAC pods/log, not securityContext capability |
| Workload created but zero Pods | Deployment ReplicaSet events and Pod admission |
| Existing Pods remain after label | expected; PSA does not evict existing workloads |

~~~bash
kubectl get ns lab20-restricted lab20-baseline --show-labels
kubectl get pods -n lab20-restricted
kubectl get rs -n lab20-restricted
kubectl get events -n lab20-restricted --sort-by=.metadata.creationTimestamp
kubectl explain pod.spec.securityContext
kubectl explain pod.spec.containers.securityContext.capabilities
~~~

For a rejected Pod, inspect the API response or controller events rather than looking for logs of a Pod that never existed. Avoid granting elevated privileges simply to make a container run.

## CKA-style independent assessment (40 marks)

1. Create a Pod running UID/GID 2000, with allowed scratch volume (8).
2. Set no privilege escalation, RuntimeDefault seccomp, drop ALL and read-only root; verify identity and writes (8).
3. Create a dedicated namespace enforcing Restricted v1.35; demonstrate rejected default Pod with server dry run (8).
4. Use a compliant Deployment template and prove Pod readiness (8).
5. Explain the difference between warn and enforce, diagnose rejection by checking labels/events, and distinguish RBAC from PSA (8).

Use Exercise 1 and 4 manifests as answer patterns. Do not weaken existing namespaces or run privileged tests.

## Knowledge check

1. Is root in a container automatically unrestricted host root? No, but unnecessary UID 0 raises risk.
2. What controls UID and primary GID? runAsUser and runAsGroup.
3. What does fsGroup do? Supplementary group and supported volume ownership handling.
4. Does readOnlyRootFilesystem prohibit writable volume mounts? No.
5. What does drop ALL mean? Remove default Linux capabilities.
6. What does seccomp do? Filter system calls.
7. Why use RuntimeDefault? Runtime-provided baseline filter.
8. Difference between PSS and PSA? Security standards versus admission implementation.
9. Which mode rejects? enforce.
10. What does warn do? Return warnings without denial by that mode.
11. Does Restricted require read-only root filesystem? No; useful additional hardening.
12. Will label edits delete existing Pods? No, admission applies when relevant requests occur.
13. Is an allowed RBAC request always admitted? No, admission can still reject it.
14. Why not use privileged mode as a workaround? It broadly weakens isolation.

## Practice
1. Create non-root Pod with user 2000; verify id.
2. Explain why mounting a writable emptyDir works with readOnlyRootFilesystem.
3. Use server-side dry run with insecure manifests to inspect PSA errors, without creating risky Pods.
4. Distinguish PSA, RBAC, NetworkPolicy and external admission policy engines. ValidatingAdmissionPolicy can add custom checks; don't modify global admission in the classroom.

## Cleanup
~~~bash
kubectl delete ns lab20 lab20-restricted lab20-warn lab20-baseline
~~~
Official reference: https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/ ; https://v1-35.docs.kubernetes.io/docs/concepts/security/pod-security-standards/ ; https://v1-35.docs.kubernetes.io/docs/concepts/security/pod-security-admission/

