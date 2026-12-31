# Lab 19 - Kubernetes ServiceAccounts and RBAC

**Level:** Beginner to intermediate (CKA)  
**Environment:** Self-managed Kubernetes v1.35 kubeadm cluster on AWS EC2, Ubuntu 24.04, containerd and Calico  
**Objective:** Understand Kubernetes identities, authentication, authorization, RBAC permissions, namespaced and cluster-wide access, and verify permissions using impersonation and actual authenticated API requests.

| Node | Instance | RAM | Root disk |
|---|---|---|---|
| master | t3.medium | 4 GiB | 30 GiB |
| worker1 | t3.micro | 1 GiB | 15 GiB |
| worker2 | t3.micro | 1 GiB | 15 GiB |

This lab uses one small curl container and two dedicated namespaces. No additional AWS services, databases, ingress controllers, storage, Helm or other add-ons are required. Cluster-wide permissions are temporary, read-only, limited to this lab identity, and must be removed afterward. Do not use this exercise on a shared production cluster without approval.

Run the kubectl commands on the master using the configured administrative training kubeconfig. We will not change API server configuration, kube-system permissions, default cluster roles, or AWS IAM policies. The training administrator needs permission to create RBAC resources and impersonate the identities used in this lab.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 05 - Kubernetes architecture](../01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) — API server and namespaces.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod spec, exec and kubectl.
- [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) — ConfigMap/Secret concept for resource-specific RBAC.

**Related topics / optional prerequisites:**

- [Lab 20 - SecurityContext and Pod Security Admission](Lab_20_SecurityContext_and_Pod_Security_Admission.md) — Pod security versus API access.
- [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) — Custom API groups and operator privileges.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Monitoring ServiceAccount permissions.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Forbidden errors.

[Back to the lab library](../README.md)

## 1. Why do we need security in Kubernetes?

Think of a monitoring application that needs to list Pods to discover services. It should not be able to delete Deployments, read database passwords or change cluster permissions.

Kubernetes checks requests to its API:

```text
Client / Pod
    |
    v
Authentication: Who are you?
    |
    v
Authorization: Are you allowed to do this?
    |
    v
Admission (for applicable operations) -> API resource operation
```

Authorization is not the same as authentication. For example, a valid ServiceAccount token proves an application's identity, but does not grant it permission to read or modify Pods.

| Term | Question it answers | Example |
|---|---|---|
| Authentication | Who are you? | User certificate or ServiceAccount token |
| Authorization | What can you do? | Permission to list Pods in dev namespace |
| Admission | Does an applicable request meet configured rules? | Reject a Pod that violates a policy |

Authorization can allow an operation while admission still rejects a write request. Kubernetes RBAC controls access to Kubernetes API operations; it does not control arbitrary Linux filesystem access, Pod network connectivity or AWS permissions.

## 2. Understand Kubernetes identities

| Identity type | Main purpose | Created how? |
|---|---|---|
| User | Human or external system accessing Kubernetes | External authentication mechanism, e.g. client certificate or identity provider |
| Group | Collection of identities from the authentication mechanism | Membership supplied by the authenticator |
| ServiceAccount | Identity represented by a Kubernetes API object for Pods/workloads | kubectl create serviceaccount or YAML |

Kubernetes does not have normal User or Group API objects to create with kubectl create user/group. An RBAC subject can name an authenticated user or group, but a RoleBinding does not create that identity or issue credentials.

A ServiceAccount is namespaced. Its authenticated username follows this convention:

```text
system:serviceaccount:<namespace>:<service-account-name>
```

For example:

```text
system:serviceaccount:lab-rbac-dev:app-reader
```

Authenticated ServiceAccounts are also associated with system:serviceaccounts, system:serviceaccounts:<namespace>, and system:authenticated groups. Do not grant permissions to these broad groups just to demonstrate RBAC. We will bind a single named ServiceAccount.

## 3. Understand the four RBAC resources

RBAC stands for Role-Based Access Control. Permissions define what API resources and actions a subject is allowed to use.

```text
Subject (User / Group / ServiceAccount)
              |
        RoleBinding
              |
            Role
              |
    Allowed API actions in one namespace
```

| Resource | Object scope | Purpose |
|---|---|---|
| Role | Namespaced | Define permissions within a namespace |
| RoleBinding | Namespaced | Grant a Role or ClusterRole within this binding's namespace |
| ClusterRole | Cluster-wide object | Define reusable permissions for namespaced resources, cluster-scoped resources or non-resource URLs |
| ClusterRoleBinding | Cluster-wide object | Grant a ClusterRole across the cluster |

A role defines permissions; a binding grants them to a subject. Creating only a Role or ClusterRole gives nobody additional access.

| Binding | Can reference | Effective permission scope |
|---|---|---|
| RoleBinding | Role in the binding's namespace | That namespace |
| RoleBinding | ClusterRole | That namespace, for applicable namespaced resources |
| ClusterRoleBinding | ClusterRole | Across namespaces and applicable cluster-scoped resources |

Important: a ClusterRole is not automatically a cluster-wide grant. The binding determines its effective scope. A RoleBinding cannot grant access to cluster-scoped resources like nodes merely because its ClusterRole includes a rule for nodes.

RBAC rules are additive. If any applicable binding grants a permission, another RBAC rule cannot explicitly deny it. Removing one binding removes only its grant; check for other applicable permissions.

## 4. API groups, resources and verbs

> **Related lab:** For additional API groups and CRD discovery, see [Lab 21 - CRDs and Operators](../05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) after completing RBAC.

Kubernetes operates on API resources. RBAC rules refer to resource names (usually lower-case plural) and API groups.

| API resource | apiGroups value | Scope |
|---|---|---|
| pods | "" (core group) | Namespaced |
| services | "" | Namespaced |
| configmaps | "" | Namespaced |
| secrets | "" | Namespaced |
| deployments | apps | Namespaced |
| replicasets | apps | Namespaced |
| statefulsets | apps | Namespaced |
| jobs | batch | Namespaced |
| cronjobs | batch | Namespaced |
| nodes | "" | Cluster-scoped |
| namespaces | "" | Cluster-scoped |
| persistentvolumes | "" | Cluster-scoped |
| storageclasses | storage.k8s.io | Cluster-scoped |
| roles, rolebindings | rbac.authorization.k8s.io | Namespaced |

Find resource names and groups:

```bash
kubectl api-resources
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
kubectl api-resources --api-group=apps
```

An API version like apps/v1 has API group apps and version v1. In an RBAC rule, specify the group, not apps/v1.

| Verb | Meaning |
|---|---|
| get | Read a specific resource |
| list | Read a collection of resources |
| watch | Subscribe to changes |
| create | Create a resource |
| update | Replace/update a resource |
| patch | Partially modify a resource |
| delete | Delete a resource |
| deletecollection | Delete a collection of resources |

The wildcard "*" is possible, but should be avoided when a narrow permission is sufficient. Reading Pods, Pod logs and executing commands in Pods can reveal sensitive information; grant them only as needed. This lab does not grant Secrets access, exec access to the monitoring identity, workload creation, or cluster-admin access.

## 5. Prepare the lab namespaces

On master:

```bash
kubectl get nodes
kubectl config current-context
kubectl auth whoami
kubectl auth can-i create roles.rbac.authorization.k8s.io -n default
kubectl auth can-i create clusterroles.rbac.authorization.k8s.io
kubectl create namespace lab-rbac-dev
kubectl create namespace lab-rbac-test
mkdir -p ~/cka-labs/lab19
cd ~/cka-labs/lab19
```

Use the names above for the rest of the lab.

- whoami displays the current authenticated identity and groups. A kubeadm administrator is often identified as kubernetes-admin, depending on kubeconfig.
- can-i previews whether the administrator has permission to perform the specified action. It does not create anything.
- If these commands return authorization errors, ask the instructor rather than trying to bypass permissions.
- The namespaces act like dev and test environments. We do not use real production namespaces.

## Part A - ServiceAccounts and authentication

## 6. Inspect the default ServiceAccount

```bash
kubectl get serviceaccounts -n lab-rbac-dev
kubectl get serviceaccounts -n lab-rbac-test
kubectl describe serviceaccount default -n lab-rbac-dev
```

Every namespace receives a default ServiceAccount from Kubernetes. If a Pod does not specify serviceAccountName, it uses the default account in that Pod's namespace. Different namespaces have different default ServiceAccount identities.

On a standard v1.35 cluster you may see the SECRETS column showing 0. This is normal: Kubernetes no longer automatically generates a long-lived token Secret for every ServiceAccount. It supplies short-lived projected tokens to Pods where needed.

The default ServiceAccount is not automatically a cluster administrator. It may have basic discovery permissions through default group bindings, but additional resource access depends on actual configured RBAC.

## 7. Create a dedicated ServiceAccount

Create app-reader-sa.yaml:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-reader
  namespace: lab-rbac-dev
```

```bash
kubectl apply -f app-reader-sa.yaml
kubectl get sa -n lab-rbac-dev
kubectl describe sa app-reader -n lab-rbac-dev
```

Equivalent imperative command (alternative only; do not run it after creating the object from YAML):

```bash
kubectl create serviceaccount app-reader -n lab-rbac-dev
```

The account represents a hypothetical monitoring application. No special Pod permissions are granted just by creating it.

## 8. Check its initial access using impersonation

```bash
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i get secrets -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected on a standard kubeadm cluster before adding permissions: no, no, no, no. If your environment already has broad group bindings, results may differ; ask the instructor to investigate instead of continuing with an unexpected baseline.

- --as asks the API server to perform this request as the named subject (impersonation).
- It requires the real caller to have impersonation permissions.
- This does not generate a token or change your kubeconfig.
- For this lab the new bindings directly reference the ServiceAccount, so the simple --as commands are sufficient. To test pre-existing group-based permissions accurately, include the appropriate --as-group flags or use a real ServiceAccount token.

For example, to include the usual ServiceAccount groups explicitly:

```bash
kubectl auth can-i list pods -n lab-rbac-dev \
  --as=system:serviceaccount:lab-rbac-dev:app-reader \
  --as-group=system:serviceaccounts \
  --as-group=system:serviceaccounts:lab-rbac-dev \
  --as-group=system:authenticated
```

If impersonation itself is forbidden, the immediate error concerns your administrator's ability to impersonate. It is not evidence that the subject is denied the target action.

## 9. Run a Pod using the ServiceAccount

Create api-client.yaml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-client
  namespace: lab-rbac-dev
spec:
  serviceAccountName: app-reader
  automountServiceAccountToken: true
  containers:
  - name: client
    image: curlimages/curl:8.23.0
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
```

```bash
kubectl apply -f api-client.yaml
kubectl wait --for=condition=Ready pod/api-client -n lab-rbac-dev --timeout=180s
kubectl get pod api-client -n lab-rbac-dev -o wide
kubectl get pod api-client -n lab-rbac-dev -o jsonpath='{.spec.serviceAccountName}'
echo
kubectl exec -n lab-rbac-dev api-client -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

Expected ServiceAccount: app-reader. The standard projected directory contains:

```text
ca.crt
namespace
token
```

- ca.crt is the CA bundle for verifying the API server certificate.
- namespace contains the Pod's namespace.
- token is a bearer credential for the associated ServiceAccount.
- The kubelet obtains and rotates short-lived tokens via the TokenRequest API.

A service account token is a credential. Do not cat/print the token, copy it to chat, include it in screenshots, or store it in Git. Listing filenames or inspecting the Pod spec does not reveal token values.

## 10. Make an actual authenticated API request from the Pod

The next exercise verifies **real authentication and authorization**, not just an impersonation check.

Open a shell inside the Pod:

```bash
kubectl exec -it -n lab-rbac-dev api-client -- sh
```

Inside the Pod, use these commands:

```bash
SA_DIR=/var/run/secrets/kubernetes.io/serviceaccount
API="https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT_HTTPS"

curl --silent --show-error --output /dev/null --write-out 'HTTP %{http_code}\n' \
  --cacert "$SA_DIR/ca.crt" \
  --header "Authorization: Bearer $(cat "$SA_DIR/token")" \
  "$API/api/v1/namespaces/lab-rbac-dev/pods"
```

Expected:

```text
HTTP 403
```

- API is the in-cluster Kubernetes Service address from the injected environment variables. Our kubeadm cluster uses IPv4.
- --cacert verifies TLS using the projected CA bundle. Do not disable TLS verification.
- Authorization header sends the mounted token to the Kubernetes API server. Reading it inside command substitution avoids displaying it. Do not use shell tracing or curl verbose/debug output while sending credentials.
- The request targets the Pod collection in the dev namespace.
- --output /dev/null discards the response body; --write-out displays only the HTTP status.
- curl can exit successfully for an HTTP 403 unless --fail is used; the printed HTTP code is the result we are observing.

| HTTP code | Explanation |
|---|---|
| 200 | Request authenticated and authorized successfully |
| 401 | Authentication failed (e.g. missing/invalid token) |
| 403 | Forbidden; identity is not authorized for the request (or other policy denied it) |

An unauthenticated request's exact response can depend on anonymous authentication configuration. DNS, connection, or TLS failures are not an RBAC denial.

Return to master:

```bash
exit
```

We will repeat this exact request after granting the correct permission.

## Part B - Roles and RoleBindings

## 11. Create a Role for reading Pods

Create dev-pod-role.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: lab-rbac-dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f dev-pod-role.yaml
kubectl get roles -n lab-rbac-dev
kubectl describe role pod-reader -n lab-rbac-dev
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected can-i result: no. The Role exists, but no binding grants it to app-reader.

| Field | Explanation |
|---|---|
| apiVersion | Stable RBAC API group/version |
| kind: Role | Namespaced permissions definition |
| metadata.namespace | Namespace for the Role |
| rules | List of permitted actions |
| apiGroups: [""] | Core API group, where Pods reside |
| resources: ["pods"] | Target resource in plural |
| verbs | Read operations only |

Equivalent imperative command (alternative, not a separate step):

```bash
kubectl create role pod-reader -n lab-rbac-dev --verb=get,list,watch --resource=pods
```

## 12. Grant the Role with a RoleBinding

Create dev-pod-binding.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-pod-reader
  namespace: lab-rbac-dev
subjects:
- kind: ServiceAccount
  name: app-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

```bash
kubectl apply -f dev-pod-binding.yaml
kubectl get rolebindings -n lab-rbac-dev
kubectl describe rolebinding bind-pod-reader -n lab-rbac-dev
```

- subjects specifies who receives the permissions (ServiceAccount in dev).
- roleRef identifies the existing Role by name, kind and API group.
- The RoleBinding has its own namespace; a referenced namespaced Role must be in that same namespace.
- ServiceAccount subjects include both a name and namespace.
- roleRef is immutable after creating the binding. To point to another Role or ClusterRole, delete the particular binding and create a replacement.

Equivalent imperative command (alternative only):

```bash
kubectl create rolebinding bind-pod-reader -n lab-rbac-dev --role=pod-reader --serviceaccount=lab-rbac-dev:app-reader
```

## 13. Verify allowed and forbidden actions

```bash
kubectl auth can-i get pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i watch pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i create pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i delete pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i get secrets -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected:

| Action | Result |
|---|---|
| get/list/watch Pods in dev | yes |
| create/delete Pods in dev | no |
| get Secrets in dev | no |
| list Pods in test | no |
| list Nodes | no |

Test an actual read operation by impersonating the account:

```bash
kubectl get pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl get pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
```

The first shows api-client; the second should return Forbidden. We never need to attempt an actual create or delete of a Pod just to test whether authorization allows it; use can-i for destructive verbs.

## 14. Verify with the real projected ServiceAccount token

Open the Pod shell again:

```bash
kubectl exec -it -n lab-rbac-dev api-client -- sh
```

Inside the Pod:

```bash
SA_DIR=/var/run/secrets/kubernetes.io/serviceaccount
API="https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT_HTTPS"

curl --silent --show-error --output /dev/null --write-out 'HTTP %{http_code}\n' \
  --cacert "$SA_DIR/ca.crt" \
  --header "Authorization: Bearer $(cat "$SA_DIR/token")" \
  "$API/api/v1/namespaces/lab-rbac-dev/pods"

curl --silent --show-error --output /dev/null --write-out 'HTTP %{http_code}\n' \
  --cacert "$SA_DIR/ca.crt" \
  --header "Authorization: Bearer $(cat "$SA_DIR/token")" \
  "$API/api/v1/namespaces/lab-rbac-test/pods"
exit
```

Expected first HTTP 200, second HTTP 403.

Before the binding we received 403 for dev. After the binding we receive 200 for dev without restarting the Pod or generating another token. RBAC is evaluated on API requests, so permission changes take effect after normal API/cache propagation.


## Part C - ClusterRoles and ClusterRoleBindings

## 15. Create a reusable ClusterRole

Imagine the monitoring application may need to list Pods in different namespaces and discover which worker nodes exist.

Create lab-cluster-reader.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lab19-cluster-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list"]
```

```bash
kubectl apply -f lab-cluster-reader.yaml
kubectl get clusterrole lab19-cluster-reader
kubectl describe clusterrole lab19-cluster-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected: no for both. Creating a ClusterRole only defines rules. It does not grant them. The existing dev RoleBinding still allows Pods in dev.

ClusterRole has no metadata.namespace. It can define rules for namespaced Pods and cluster-scoped Nodes. Nodes are a cluster-scoped resource even though each node runs Pods from different namespaces.

Do not use cluster-admin, edit, or wildcard rules for this exercise.

Equivalent imperative example for a separate single-rule ClusterRole (not required in this exercise):

```bash
kubectl create clusterrole lab19-node-reader-example --verb=get,list --resource=nodes --dry-run=client -o yaml
```

This outputs a YAML template without creating the resource.

## 16. Bind a ClusterRole inside only one namespace

This is an important CKA concept: we can use a ClusterRole with a regular RoleBinding, without creating a ClusterRoleBinding.

Create test-clusterrole-binding.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-test-reader
  namespace: lab-rbac-test
subjects:
- kind: ServiceAccount
  name: app-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: lab19-cluster-reader
```

```bash
kubectl apply -f test-clusterrole-binding.yaml
kubectl describe rolebinding bind-test-reader -n lab-rbac-test
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n default --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected:

| Action | Result | Reason |
|---|---|---|
| list Pods in dev | yes | Earlier RoleBinding |
| list Pods in test | yes | New RoleBinding using ClusterRole |
| list Pods in default | no | No grant in that namespace |
| list Nodes | no | A namespaced RoleBinding cannot grant cluster-scoped access |
| list Pods across all namespaces | no | No cluster-wide binding |

The subject exists in dev, but the RoleBinding is created in test. This is how an application in one namespace can be authorized to access resources in another namespace. The subject namespace identifies the account's home, while metadata.namespace determines the permission scope.

Equivalent imperative command (alternative only):

```bash
kubectl create rolebinding bind-test-reader -n lab-rbac-test --clusterrole=lab19-cluster-reader --serviceaccount=lab-rbac-dev:app-reader
```

Test actual authorization:

```bash
kubectl get pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
```

You may see No resources found in lab-rbac-test namespace. That is a successful authorized list of an empty namespace, not a denial.

## 17. Grant cluster-wide, limited read permissions

This creates a temporary cluster-wide grant to the single account in our isolated training cluster. The account will be able to read Pod and node metadata throughout that cluster, which can be sensitive in shared environments. Do this only with instructor approval. Do not retrieve other participants' workloads or sensitive information.

Create lab-cluster-binding.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: lab19-bind-global-reader
subjects:
- kind: ServiceAccount
  name: app-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: lab19-cluster-reader
```

```bash
kubectl apply -f lab-cluster-binding.yaml
kubectl describe clusterrolebinding lab19-bind-global-reader
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i delete nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i get secrets -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected: yes, yes, no, no.

A ClusterRoleBinding is cluster-scoped, so there is no metadata.namespace. The subject still has namespace lab-rbac-dev because the ServiceAccount is namespaced.

Equivalent imperative command (alternative only):

```bash
kubectl create clusterrolebinding lab19-bind-global-reader --clusterrole=lab19-cluster-reader --serviceaccount=lab-rbac-dev:app-reader
```

On the dedicated three-node lab cluster, verify the node list:

```bash
kubectl get nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
```

This should show your master and workers. Do not perform an actual delete command to test authorization.

### 17.1 Actual API request to a cluster-scoped resource

Open a shell in the same Pod:

```bash
kubectl exec -it -n lab-rbac-dev api-client -- sh
```

Inside:

```bash
SA_DIR=/var/run/secrets/kubernetes.io/serviceaccount
API="https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT_HTTPS"

curl --silent --show-error --output /dev/null --write-out 'HTTP %{http_code}\n' \
  --cacert "$SA_DIR/ca.crt" \
  --header "Authorization: Bearer $(cat "$SA_DIR/token")" \
  "$API/api/v1/nodes"
exit
```

Expected HTTP 200. Notice the difference in API paths:

- /api/v1/namespaces/lab-rbac-dev/pods (namespaced collection)
- /api/v1/nodes (cluster-scoped collection)

The same projected token is now allowed to list nodes because the ClusterRoleBinding granted that action. It still does not have admin privileges.

## 18. Revoke permissions and observe additive behavior

Delete the temporary global binding promptly:

```bash
kubectl delete clusterrolebinding lab19-bind-global-reader
kubectl auth can-i list nodes --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected: no, no, yes. The test grant still exists because it uses its own RoleBinding. Delete it:

```bash
kubectl delete rolebinding bind-test-reader -n lab-rbac-test
kubectl auth can-i list pods -n lab-rbac-test --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl delete clusterrole lab19-cluster-reader
```

Expected: no for test, yes for dev. The ordinary dev binding is still effective.

### 18.1 Access progression summary

| Stage | Dev Pods | Test Pods | All namespaces' Pods | Nodes | Secrets |
|---|---|---|---|---|---|
| ServiceAccount only | No | No | No | No | No |
| Role created (not bound) | No | No | No | No | No |
| Dev RoleBinding added | Yes | No | No | No | No |
| ClusterRole created (not bound) | Yes | No | No | No | No |
| Test RoleBinding references ClusterRole | Yes | Yes | No | No | No |
| ClusterRoleBinding added | Yes | Yes | Yes | Yes | No |
| ClusterRoleBinding removed | Yes | Yes | No | No | No |
| Test RoleBinding removed | Yes | No | No | No | No |

All results assume a standard kubeadm RBAC baseline without unrelated grants.

## Part D - More granular permissions and credential handling

## 19. API group and subresource exercise

Reading Pods is different from reading their logs. Logs are a subresource with a separate authorization rule. Similarly, deployments are in the apps API group rather than the core group.

Before granting additional access:

```bash
kubectl auth can-i get pods --subresource=log -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list deployments.apps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i create pods --subresource=exec -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected no for all three. The existing pod-reader Role grants access to Pods, not pods/log or pods/exec. Do not grant exec for a monitoring app that only needs logs.

Create diagnostic-role.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: diagnostic-reader
  namespace: lab-rbac-dev
rules:
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-diagnostics
  namespace: lab-rbac-dev
subjects:
- kind: ServiceAccount
  name: app-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: diagnostic-reader
```

```bash
kubectl apply -f diagnostic-role.yaml
kubectl auth can-i get pods --subresource=log -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list deployments.apps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i update deployments.apps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i create pods --subresource=exec -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl get deployments -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected: yes, yes, no, no. The final command succeeds even if there are no Deployments.

Logs can expose sensitive information. Grant this narrowly to the monitoring identity only for a legitimate requirement. This exercise checks permissions without retrieving other applications' logs.

```bash
kubectl delete -f diagnostic-role.yaml
```

## 20. Restrict access to a single ConfigMap (resourceNames)

> **Related lab:** Complete ConfigMap creation in [Lab 10 - ConfigMaps and Secrets](../02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) before using resourceNames.

Real-world scenario: an application needs to read one named non-confidential configuration object, not every ConfigMap in a namespace.

Create two fake ConfigMaps:

```bash
kubectl create configmap public-settings -n lab-rbac-dev --from-literal=LOG_LEVEL=info
kubectl create configmap other-settings -n lab-rbac-dev --from-literal=APP_ENV=demo
```

Create single-config-role.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: single-config-reader
  namespace: lab-rbac-dev
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["public-settings"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-single-config
  namespace: lab-rbac-dev
subjects:
- kind: ServiceAccount
  name: app-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: single-config-reader
```

```bash
kubectl apply -f single-config-role.yaml
kubectl auth can-i get configmap/public-settings -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i get configmap/other-settings -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list configmaps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl get configmap public-settings -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

Expected yes, no, no. Adding resourceNames restricts the get permission to the particular name. It cannot restrict top-level create or deletecollection by name. For list/watch with resourceNames, requests must include a matching metadata.name field selector and the rule must explicitly grant those verbs. This example intentionally grants get only.

```bash
kubectl delete -f single-config-role.yaml
kubectl delete configmap public-settings other-settings -n lab-rbac-dev
```

### 20.1 Name-restricted permissions and list/watch semantics

The resourceNames field is useful for granting access to a known named ConfigMap. It does not provide general row-level filtering of list results. If a role uses resourceNames for list or watch, the client must use a metadata.name field selector matching an authorized name. create and deletecollection cannot be restricted by resourceNames because the name may not be known when authorization is evaluated. Prefer granting only get for a named configuration object if list/watch are not required.

~~~text
get configmap/my-config  --> request identifies a single named resource
list configmaps          --> collection request, not automatically filtered
list with matching name  --> potentially allowed if rule also grants list
~~~

Check the actual role and use name-aware authorization checks with an authorized administrator. Replace CONFIG_NAME with the exact permitted name and OTHER_NAME with an unrelated test name from this exercise.

~~~bash
kubectl auth can-i get configmap/CONFIG_NAME -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i get configmap/OTHER_NAME -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list configmaps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
~~~

For a rule granting only get on one name, expect yes, no, no assuming no other grant applies. Run this while the preceding named ConfigMap binding exists. Do not print Secret values to demonstrate access. The API is authorized by request, not by what happens to be displayed in kubectl's output columns.

## 21. Avoid mounting credentials when they are not needed

Not every Pod needs to call the Kubernetes API. A simple web server usually does not need a ServiceAccount token. Explicitly turn off automatic credential mounting for such workloads.

Delete the API-client Pod first to avoid unnecessary resource usage on the workers. The admin remains logged in; the dev RoleBinding still exists.

```bash
kubectl delete pod api-client -n lab-rbac-dev
```

Create no-token-pod.yaml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-token-client
  namespace: lab-rbac-dev
spec:
  serviceAccountName: app-reader
  automountServiceAccountToken: false
  containers:
  - name: client
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
```

```bash
kubectl apply -f no-token-pod.yaml
kubectl wait --for=condition=Ready pod/no-token-client -n lab-rbac-dev --timeout=120s
kubectl get pod no-token-client -n lab-rbac-dev -o jsonpath='{.spec.serviceAccountName}'
echo
kubectl exec -n lab-rbac-dev no-token-client -- sh -c 'if [ -f /var/run/secrets/kubernetes.io/serviceaccount/token ]; then echo "Token present"; else echo "Token not mounted"; fi'
```

Expected: app-reader, Token not mounted. The Pod still has a ServiceAccount association but no automatically mounted API credential. This setting does not revoke the ServiceAccount's RBAC permissions. It only controls automatic credential injection.

```bash
kubectl delete pod no-token-client -n lab-rbac-dev
```

You can also create a ServiceAccount with automount disabled by default:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-api-sa
  namespace: lab-rbac-dev
automountServiceAccountToken: false
```

Optional: save as no-api-sa.yaml and apply it, then inspect with kubectl describe sa no-api-sa -n lab-rbac-dev. Pod-level automountServiceAccountToken takes precedence over the ServiceAccount's setting if both are provided. Prefer disabling it for workloads that do not use the API.

## 22. Request a short-lived ServiceAccount credential (optional)

The TokenRequest API can issue a time-limited token without creating a permanent token Secret. For this demonstration, capture the token in a shell variable without displaying it and immediately discard it.

On master (not inside a Pod):

```bash
LAB_TOKEN=$(kubectl create token app-reader -n lab-rbac-dev --duration=10m)
if [ -n "$LAB_TOKEN" ]; then echo "Short-lived token issued"; fi
unset LAB_TOKEN
```

Explanation:

- kubectl create token requests a token representing the specified ServiceAccount and namespace.
- --duration is requested lifetime, subject to server policy; actual expiration can differ.
- Command substitution avoids writing the value itself to terminal output or a file.
- unset removes the local variable; it does not revoke the issued token. It will expire according to the API's issued lifetime, and deletion of the ServiceAccount invalidates its identity.
- Do not run this demonstration on a terminal with shell tracing enabled. Never save a real bearer token in a plaintext manifest, shell script or public terminal recording.

The mounted token used in sections 9-17 is the preferred in-cluster mechanism. Manually persisted kubernetes.io/service-account-token Secrets are a legacy alternative supporting long-lived tokens where explicitly necessary; do not create them for this beginner exercise.

## 23. RBAC subjects: User and Group (optional instructor demonstration)

Users/groups originate from an authentication system. These fictional subjects do not create identities or give a real person a credential. The administrative --as flags simulate the identity to evaluate authorization. In production use approved user/group identities rather than distributing ServiceAccount tokens to people.

Create a hypothetical RoleBinding for a group (optional, only run in the isolated lab):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-fictional-group
  namespace: lab-rbac-dev
subjects:
- kind: Group
  name: lab19-fictional-observers
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Save this as hypothetical-group.yaml if doing the exercise:

```bash
kubectl apply -f hypothetical-group.yaml
kubectl auth can-i list pods -n lab-rbac-dev --as=lab19-fictional-user
kubectl auth can-i list pods -n lab-rbac-dev --as=lab19-fictional-user --as-group=lab19-fictional-observers
kubectl delete -f hypothetical-group.yaml
```

Expected no without the group, yes with the group. The API server permits impersonation only for an authorized administrator; a regular user cannot claim group membership simply by passing --as-group. This is a simulation, not user provisioning.

A user subject would instead have kind: User, name: lab19-fictional-user and apiGroup: rbac.authorization.k8s.io. Users and groups do not have namespaces; the RoleBinding still limits actions to its namespace.

## 24. Revoke the original RoleBinding

At this point only the original dev pod-reader binding remains for app-reader.

```bash
kubectl delete rolebinding bind-pod-reader -n lab-rbac-dev
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl get roles -n lab-rbac-dev
```

Expected no even though pod-reader Role exists. This shows removal of a binding revokes its grant without deleting the definition or the ServiceAccount. Any other unrelated applicable grant could still give the subject access.


## Part E - Troubleshooting and CKA practice

## 25. Troubleshoot RBAC failures

Common cases:

| Symptom | Likely cause | What to check |
|---|---|---|
| Unauthorized (HTTP 401) | Authentication failure, invalid/expired token | Verify identity, token lifetime, audience, API endpoint |
| Forbidden (HTTP 403) | Missing permission or other authorization/policy denial | can-i, Role rules, subject, binding namespace |
| User can list Pods in dev but not test | RoleBinding grants only dev scope | Create separate justified namespace binding |
| ClusterRole exists but no permission | No binding | Check RoleBinding/ClusterRoleBinding references |
| Nodes forbidden even with a RoleBinding to ClusterRole | RoleBinding is namespaced | Cluster-scoped access needs an appropriate ClusterRoleBinding |
| get pods allowed, list pods denied | Different verbs | Add list only if necessary |
| kubectl logs forbidden while get pods works | pods/log subresource missing | Check get on pods/log |
| deployments forbidden even when pods allowed | Different resource/API group | Add appropriate apps group rule |
| can-i using --as fails with impersonation error | Current caller lacks impersonation permissions | Ask instructor to use authorized admin identity |
| roleRef cannot be changed | Immutable reference | Delete/recreate only that binding with intended reference |
| ServiceAccount secret count is 0 | Modern token creation no longer automatically creates static Secrets | Inspect projected token volume |
| API request timed out | Scheduling/network/API connectivity problem | Pod readiness, API Service, Calico and worker networking |

### 25.1 Diagnose a deliberate wrong-subject error

Create wrong-subject-binding.yaml:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: wrong-subject
  namespace: lab-rbac-dev
subjects:
- kind: ServiceAccount
  name: typo-reader
  namespace: lab-rbac-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

```bash
kubectl apply -f wrong-subject-binding.yaml
kubectl get sa -n lab-rbac-dev
kubectl describe rolebinding wrong-subject -n lab-rbac-dev
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
```

The binding may be accepted because RBAC can reference an identity not currently present. Expected: no for app-reader because the binding names typo-reader.

Fix the subject only (subjects can be updated; roleRef is immutable):

```bash
vi wrong-subject-binding.yaml
```

Change name: typo-reader to name: app-reader under subjects, save and apply:

```bash
kubectl apply -f wrong-subject-binding.yaml
kubectl auth can-i list pods -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl delete rolebinding wrong-subject -n lab-rbac-dev
```

Expected yes after the correction. Then access is removed again when the binding is deleted.

### 25.2 Effective permissions reference

```bash
kubectl auth can-i --list -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl get sa,roles,rolebindings -n lab-rbac-dev
kubectl get clusterroles
kubectl get clusterrolebindings
kubectl api-resources
```

--list shows permissions visible to the authorization review for the chosen namespace. Warnings may indicate the list is incomplete under some authorization configurations. Verify individual actions with can-i; do not assume the list includes every conditional decision.

### 25.3 Trace API authorization before changing a role

~~~text
client -> authenticate identity -> authorize request
                                  |
                                  +-- verb, API group, resource/subresource
                                  +-- namespace (or cluster scope)
                                  +-- optional resource name
                                  +-- applicable RoleBinding / ClusterRoleBinding
                                  |
                                  v
                          admitted request or denied
~~~

Use exact API resource names and group information:

~~~bash
kubectl api-resources --api-group=apps
kubectl api-resources --namespaced=false
kubectl auth can-i get pods --subresource=log -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i create pods --subresource=exec -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
kubectl auth can-i list deployments.apps -n lab-rbac-dev --as=system:serviceaccount:lab-rbac-dev:app-reader
~~~

Results depend on the current exercise stage. Reading Pods does not inherently permit reading logs or opening a remote exec session; pods/log and pods/exec are separately authorized subresources. Exec commonly uses the create verb on the subresource; avoid granting this power as a workaround for log access. In production, impersonation and binding/role escalation permissions require careful administrative control. A user cannot simply grant themselves more rights by creating a RoleBinding unless authorized to bind that role. The principle is to grant only required verbs on required resources in the smallest necessary scope.

For a service identity, validate the actual projected token request when permitted, not only impersonation, because group membership, audience and authentication behavior matter. Never print or paste the token. If auth can-i reports yes but a write is rejected, examine the actual response: admission may reject an authorized request (for example Pod Security Admission, next lab).

## 26. Independent CKA-style exercises

Original practice questions, not actual exam questions. Use the dedicated lab namespaces. Use unique names beginning with lab19-practice for new cluster-scoped objects. Delete all practice bindings and roles after completion.

### Exercise 1 - Create a ServiceAccount

Create a ServiceAccount named practice-monitor in lab-rbac-dev. Verify its full identity and confirm it cannot list Pods in the dev namespace before granting permissions.

### Exercise 2 - Read-only access with Role and RoleBinding

Create a Role named practice-reader in lab-rbac-dev allowing get, list and watch on Pods and Services. Bind it to practice-monitor.

Verify:

- Can list Pods in dev.
- Can get Services in dev.
- Cannot delete Pods in dev.
- Cannot get Secrets in dev.
- Cannot list Pods in test.

Use can-i and demonstrate an actual authorized list. Do not attempt destructive operations.

### Exercise 3 - Reuse a ClusterRole

Create a ClusterRole named lab19-practice-deployment-reader allowing list/get on deployments in the apps group. Bind it to practice-monitor using a RoleBinding in lab-rbac-test only.

Verify it can list deployments in test but not in dev unless another role already grants it. Verify the RoleBinding does not grant list across all namespaces.

### Exercise 4 - Cluster-scoped resource access

Only with instructor approval in the isolated cluster, create a ClusterRole named lab19-practice-node-reader with get/list on nodes. Bind it using a ClusterRoleBinding named lab19-practice-node-binding to practice-monitor. Verify can-i list nodes, and verify the account cannot delete nodes or read Secrets. Remove the ClusterRoleBinding immediately, then the ClusterRole.

### Exercise 5 - Debug a binding

Create a RoleBinding with a mistaken subject name or namespace. Explain why access is denied, inspect the binding, fix it and verify access. Delete the practice binding afterward.

### Exercise 6 - Disable automatic token mounting

Create a small BusyBox Pod referencing a new ServiceAccount but with automountServiceAccountToken: false. Verify the token file is absent without displaying any credential values. Delete the Pod on completion.

## 27. CKA command cheat sheet

| Command | Purpose |
|---|---|
| kubectl get sa -n lab-rbac-dev | List ServiceAccounts |
| kubectl create sa NAME -n lab-rbac-dev | Create ServiceAccount |
| kubectl create role NAME --verb=get,list --resource=pods -n lab-rbac-dev | Create namespaced Role |
| kubectl create rolebinding NAME --role=ROLE --serviceaccount=lab-rbac-dev:SA -n lab-rbac-dev | Grant named Role |
| kubectl create clusterrole NAME --verb=get,list --resource=nodes | Create ClusterRole |
| kubectl create rolebinding NAME --clusterrole=ROLE --serviceaccount=lab-rbac-dev:SA -n lab-rbac-test | Grant namespaced subset of ClusterRole in test |
| kubectl create clusterrolebinding NAME --clusterrole=ROLE --serviceaccount=lab-rbac-dev:SA | Grant ClusterRole across cluster |
| kubectl auth can-i VERB RESOURCE --as=system:serviceaccount:lab-rbac-dev:SA -n lab-rbac-dev | Test a namespaced action |
| kubectl auth whoami | Identify current caller |
| kubectl describe rolebinding NAME -n lab-rbac-dev | Inspect subject and roleRef |
| kubectl delete clusterrolebinding NAME | Revoke the grant made by a particular cluster-wide binding |

Generate starter manifests without creating the objects:

```bash
kubectl create role quick-reader -n lab-rbac-dev --verb=get,list --resource=pods --dry-run=client -o yaml > quick-role.yaml
kubectl create rolebinding quick-binding -n lab-rbac-dev --role=quick-reader --serviceaccount=lab-rbac-dev:app-reader --dry-run=client -o yaml > quick-binding.yaml
kubectl create clusterrole lab19-quick-node-reader --verb=get,list --resource=nodes --dry-run=client -o yaml > quick-clusterrole.yaml
kubectl create clusterrolebinding lab19-quick-node-binding --clusterrole=lab19-quick-node-reader --serviceaccount=lab-rbac-dev:app-reader --dry-run=client -o yaml > quick-clusterbinding.yaml
```

Inspect generated YAML. These are examples only; do not apply the cluster-wide binding unless the instructor approves. Use explain to identify available fields:

```bash
kubectl explain serviceaccount
kubectl explain pod.spec.serviceAccountName
kubectl explain pod.spec.automountServiceAccountToken
kubectl explain role.rules
kubectl explain rolebinding.subjects
kubectl explain rolebinding.roleRef
kubectl explain clusterrole
kubectl explain clusterrolebinding
```

## 28. Production practices: least privilege

1. Create a dedicated ServiceAccount per application or responsibility; do not use default for everything.
2. Prefer RoleBindings in specific namespaces over ClusterRoleBindings for namespace-only workloads.
3. Grant only required resources and verbs. Avoid wildcard rules and binding cluster-admin to applications.
4. Separate monitoring/reading access from deployment/administration access.
5. Avoid granting Secrets get/list/watch unless explicitly necessary; reading Secrets may expose credentials. Workload creation or exec permissions can also indirectly enable credential access, so those require careful review.
6. Disable automatic ServiceAccount token mounting for applications that do not call the API.
7. Prefer short-lived, rotating projected tokens and approved user authentication. Never commit tokens or administrative kubeconfigs into repositories.
8. Use can-i checks and periodic access reviews. Revoke temporary permissions when tasks finish.
9. Kubernetes RBAC and AWS IAM are separate authorization systems. A Pod with a Kubernetes ServiceAccount does not automatically have permission to use AWS S3, EBS, EFS, EC2 or other AWS APIs; AWS workload identity requires a separate approved integration.
10. Preserve existing default system roles and bindings. Do not edit kube-system or built-in cluster-admin privileges while practicing.

## 29. Cleanup

Ensure temporary cluster-wide bindings are removed **before** deleting the ServiceAccount or namespaces. Cluster-scoped objects do not disappear when a namespace is deleted. A stale binding could become relevant again if an account with the same name is recreated.

On master:

```bash
kubectl delete clusterrolebinding lab19-bind-global-reader --ignore-not-found
kubectl delete clusterrole lab19-cluster-reader --ignore-not-found
kubectl get clusterrolebindings | grep lab19
kubectl get clusterroles | grep lab19
```

If practice tasks were performed, identify exact lab19-practice binding/role names and delete those specific bindings first, then their roles. A grep with no matches and exit code 1 is normal when there are no remaining matching objects. Do not delete unrelated or system RBAC resources.

Check lab namespaces:

```bash
kubectl get pods,sa,roles,rolebindings -n lab-rbac-dev
kubectl get pods,sa,roles,rolebindings -n lab-rbac-test
```

When ready, remove the two dedicated namespaces and their namespaced resources:

```bash
kubectl delete namespace lab-rbac-dev lab-rbac-test
kubectl get namespaces
```

This deletes lab Pods, ServiceAccounts, ConfigMaps, Roles and RoleBindings. No AWS infrastructure has been created. Never delete kube-system or default namespace for this exercise.

## 30. Learning outcomes

Participants should now be able to:

- Explain the difference between authentication, authorization and admission.
- Describe Users, Groups and ServiceAccounts and their credentials.
- Create and assign ServiceAccounts and inspect projected tokens safely.
- Define Roles and ClusterRoles with correct API groups, resources and verbs.
- Grant permissions using RoleBindings and ClusterRoleBindings.
- Explain why a RoleBinding referencing a ClusterRole remains namespaced.
- Simulate authorization with kubectl auth can-i and verify actual API requests using a mounted ServiceAccount token.
- Implement least privilege, distinguish subresource permissions, restrict named resources, and disable unused token mounts.
- Troubleshoot and revoke RBAC grants safely.

## Official Kubernetes v1.35 references

- ServiceAccounts: https://v1-35.docs.kubernetes.io/docs/concepts/security/service-accounts/
- Configure ServiceAccounts for Pods: https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
- Accessing the Kubernetes API from a Pod: https://v1-35.docs.kubernetes.io/docs/tasks/run-application/access-api-from-pod/
- RBAC authorization: https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/
- User impersonation: https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/user-impersonation/
- kubectl auth can-i: https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/
- kubectl create token: https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/
- Security checklist: https://v1-35.docs.kubernetes.io/docs/concepts/security/security-checklist/
- curl container images and releases: https://github.com/curl/curl-container/releases


