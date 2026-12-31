# Lab 10 - Working with Kubernetes ConfigMaps and Secrets

**Level:** Beginner to intermediate (CKA)  
**Environment:** Kubernetes v1.35, Ubuntu 24.04, containerd and Calico, on AWS EC2  
**Nodes:** One control plane (t3.medium), two workers (t3.micro)  
**Objective:** Separate application configuration and sensitive credentials from container images, consume them inside containers and troubleshoot configuration-related problems.

This lab uses only small BusyBox containers. No AWS load balancer, database, Ingress, persistent storage, Helm or additional software is required. We will use temporary, read-only configuration mounts; PVs and PVCs are a separate topic. All credentials in the lab are fictional.

Run all commands on the control plane as the Ubuntu user with working kubectl access. Do not change any kube-system resources. Because the two t3.micro workers have just 1 GiB RAM each, use a single replica and clean up each temporary Pod before moving on. If nodes report MemoryPressure or NotReady, resolve that first.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md) — Environment variables, Pod YAML and mounts.
- [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) — Application Deployment.

**Related topics / optional prerequisites:**

- [Lab 09 - Resource management and autoscaling](Lab_09_Resource_Management_and_Autoscaling.md) — Resource constraints during rollout.
- [Lab 15 - Ingress with NGINX and Helm](../03-services-and-networking/Lab_15_Ingress_with_NGINX_and_Helm.md) — TLS Secrets.
- [Lab 19 - ServiceAccounts and RBAC](../06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) — Restrict ConfigMap/Secret access.
- [Lab 22 - Prometheus and Grafana](../07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) — Prometheus configuration and Grafana credentials.
- [Lab 25 - etcd backup and restoration](../07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) — etcd includes Secret and ConfigMap metadata.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Missing configuration troubleshooting.

[Back to the lab library](../README.md)

## 1. Why are ConfigMaps and Secrets needed?

Imagine an order processing application. The Docker image contains its program and dependencies, but the application needs different settings in development, testing and production.

| Setting | Development | Production |
|---|---|---|
| APP_ENV | development | production |
| LOG_LEVEL | debug | info |
| DB_HOST | dev-db | prod-db |
| DB_PORT | 5432 | 5432 |
| DB_USERNAME | development user | production user |
| DB_PASSWORD | development password | production password |

Without external configuration, developers may rebuild the Docker image whenever these settings change. This makes deployment more difficult and risks including credentials in images.

Kubernetes solves this problem using two different API objects:

```text
      ConfigMap                         Secret
   APP_ENV=development             DB_USERNAME=demo-user
   LOG_LEVEL=info                  DB_PASSWORD=(sensitive)
             |                           |
             +-------------+-------------+
                           |
                    Application Pod
                 (same container image)
```

The application must be designed to read environment variables or configuration files. Merely creating a ConfigMap or Secret does not automatically change an application.

### 1.1 ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive information |
| Examples | Application mode, URL, port, log level | Password, token, API key |
| Main fields | data, binaryData | data, stringData |
| Typical representation | Plain text in data | Base64 in data; plain text accepted in stringData |
| Consumption | Environment variables, arguments, mounted files | Environment variables, mounted files, certain Kubernetes integrations |
| Maximum data size | 1 MiB | 1 MiB |
| Namespace scope | Namespaced | Namespaced |
| Encryption by default | Not a security mechanism | Base64 is NOT encryption; etcd storage is unencrypted by default |

A Secret provides a separate mechanism for managing confidential data, but it is not a password vault. Authorized users can retrieve Secret values. Access control, encryption at rest and safe credential handling must be configured appropriately in real environments.

## 2. Prepare the lab environment

```bash
kubectl get nodes
kubectl create namespace lab-config
kubectl get namespace lab-config
mkdir -p ~/cka-labs/lab10
cd ~/cka-labs/lab10
```

**Explanation:**

- `kubectl get nodes` confirms that the cluster is available and nodes are Ready.
- `kubectl create namespace lab-config` separates lab objects from other applications.
- `mkdir -p` creates the working directory on the master.
- `cd` changes to the directory where we will save manifests.

Every namespaced command in this guide explicitly uses `-n lab-config`, or the YAML specifies that namespace. A Pod must reference ConfigMaps and Secrets in its own namespace.

## Part A - ConfigMaps

## 3. Create ConfigMaps using imperative commands

### 3.1 Create from literal values

```bash
kubectl create configmap app-config -n lab-config \
  --from-literal=APP_ENV=development \
  --from-literal=LOG_LEVEL=info \
  --from-literal=DB_HOST=demo-db
```

**Explanation:**

- `create configmap` creates a ConfigMap in the Kubernetes API.
- `app-config` is the object name.
- Each `--from-literal=KEY=VALUE` adds one key-value pair.
- `demo-db` is only an example host name. We are not connecting to a real database.

### 3.2 Inspect the ConfigMap

```bash
kubectl get configmaps -n lab-config
kubectl describe configmap app-config -n lab-config
kubectl get configmap app-config -n lab-config -o yaml
```

| Command | What to observe |
|---|---|
| get configmaps | Name, number of keys (DATA) and age |
| describe configmap | Individual key-value pairs |
| get ... -o yaml | Complete object representation, including data and metadata |

Expected data section:

```yaml
data:
  APP_ENV: development
  DB_HOST: demo-db
  LOG_LEVEL: info
```

No Pods have been created just by creating the ConfigMap.

### 3.3 Create from an environment file

Create a local file on the master:

```bash
cat > settings.env <<'EOF'
APP_ENV=testing
LOG_LEVEL=debug
DB_PORT=5432
EOF

kubectl create configmap env-config -n lab-config --from-env-file=settings.env
kubectl describe configmap env-config -n lab-config
```

`--from-env-file` interprets each KEY=VALUE entry as a separate ConfigMap key. This is helpful when moving existing application settings into Kubernetes.

### 3.4 Create from a configuration file

```bash
cat > application.properties <<'EOF'
server.port=8080
application.name=order-service
logging.level=INFO
EOF

kubectl create configmap file-config -n lab-config --from-file=application.properties
kubectl get configmap file-config -n lab-config -o yaml
```

Unlike `--from-env-file`, `--from-file` places the entire file contents under a single key, normally the filename.

Expected data:

```yaml
data:
  application.properties: |
    server.port=8080
    application.name=order-service
    logging.level=INFO
```

Kubernetes stores a copy of the file content when you create the ConfigMap. Editing the file on the master later will not change the ConfigMap unless you submit an update to Kubernetes.

You can optionally choose a different key name with `--from-file=app.properties=application.properties`.

## 4. Create a ConfigMap declaratively using YAML

Create `web-config.yaml`:

```bash
vi web-config.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: lab-config
data:
  APP_NAME: "order-service"
  APP_ENV: "production"
  LOG_LEVEL: "info"
  DB_PORT: "5432"
  welcome.txt: |
    Welcome to the order processing application.
    Configuration comes from Kubernetes.
```

```bash
kubectl apply -f web-config.yaml
kubectl describe configmap web-config -n lab-config
```

| YAML field | Explanation |
|---|---|
| apiVersion: v1 | ConfigMap belongs to the core API group. |
| kind: ConfigMap | Tells Kubernetes which resource to create. |
| metadata | Object name and namespace. |
| data | Text settings represented as key-value pairs. |
| APP_ENV, LOG_LEVEL | Individual configuration keys used by the application. |
| welcome.txt | Multi-line text stored as one key; the pipe preserves line breaks. |

ConfigMap data values are strings. Quote values like "5432", "true" or "false" to prevent YAML interpreting them as numbers or booleans. For binary data, the separate binaryData field accepts base64-encoded bytes.

## 5. Use a specific ConfigMap key as an environment variable

Create `config-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    env:
    - name: ENVIRONMENT
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_ENV
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL
```

```bash
kubectl apply -f config-pod.yaml
kubectl wait --for=condition=Ready pod/config-pod -n lab-config --timeout=120s
kubectl exec -n lab-config config-pod -- printenv ENVIRONMENT
kubectl exec -n lab-config config-pod -- printenv LOG_LEVEL
```

Expected output from the two exec commands:

```text
development
info
```

**Explanation:**

- The BusyBox container sleeps so we can enter it and inspect its configuration.
- `env` defines environment variables.
- `valueFrom` tells Kubernetes to read a value from an external Kubernetes object.
- `configMapKeyRef.name` identifies the ConfigMap.
- `configMapKeyRef.key` chooses the exact key to read.
- The name of the environment variable does not have to match the ConfigMap key. Here APP_ENV becomes ENVIRONMENT.
- `kubectl exec ... -- printenv` runs printenv inside the container, not on the EC2 host.
- `kubectl wait` waits for the Pod to become Ready before we inspect it.

Delete this Pod before the next exercise:

```bash
kubectl delete pod config-pod -n lab-config
```

The ConfigMap still exists independently of the Pod.

## 6. Import every ConfigMap key using envFrom

Create `envfrom-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: envfrom-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    envFrom:
    - configMapRef:
        name: app-config
```

```bash
kubectl apply -f envfrom-pod.yaml
kubectl wait --for=condition=Ready pod/envfrom-pod -n lab-config --timeout=120s
kubectl exec -n lab-config envfrom-pod -- printenv APP_ENV LOG_LEVEL DB_HOST
```

Expected:

```text
development
info
demo-db
```

| Method | Use when |
|---|---|
| env + configMapKeyRef | Only selected settings are needed, or you want custom variable names. |
| envFrom + configMapRef | You want all configuration keys imported using their existing names. |

Prefer conventional names such as APP_ENV and LOG_LEVEL for portable shell/application environment variables.

```bash
kubectl delete pod envfrom-pod -n lab-config
```

## 7. Mount ConfigMaps as files inside a container

> **Related lab:** Pod volumes and mount syntax were introduced in [Lab 06 - Pods](Lab_06_Working_with_Kubernetes_Pods.md); long-lived data storage is separate ([Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md)).

Some applications, for example Nginx, read configuration from files rather than environment variables. Kubernetes can project ConfigMap data as read-only files in a container.

Create `file-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: file-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: app-files
      mountPath: /etc/app
      readOnly: true
    - name: web-files
      mountPath: /etc/web
      readOnly: true
  volumes:
  - name: app-files
    configMap:
      name: file-config
  - name: web-files
    configMap:
      name: web-config
      items:
      - key: welcome.txt
        path: message.txt
```

```bash
kubectl apply -f file-pod.yaml
kubectl wait --for=condition=Ready pod/file-pod -n lab-config --timeout=120s
kubectl exec -n lab-config file-pod -- ls /etc/app
kubectl exec -n lab-config file-pod -- cat /etc/app/application.properties
kubectl exec -n lab-config file-pod -- ls /etc/web
kubectl exec -n lab-config file-pod -- cat /etc/web/message.txt
```

Expected: the first directory contains application.properties with the contents from section 3.4; the second contains message.txt with the welcome text from section 4.

**How it works:**

- `volumes` defines the source of the configuration at Pod level.
- `configMap.name` selects the ConfigMap.
- `volumeMounts` connects the named source to a directory inside the container.
- By default, each ConfigMap key becomes a filename and its value becomes the content.
- `items` selects particular keys and optionally changes the filenames.
- `readOnly: true` documents that the container is not intended to write these files. ConfigMap volumes are read-only.
- Kubernetes prepares the files; there is no external disk or persistent storage involved.

Mounting at a directory can hide the files already in that directory in the container image. Choose a dedicated directory such as /etc/app.

```bash
kubectl delete pod file-pod -n lab-config
```

## Part B - Secrets

## 8. Understand Secret types and base64

| Type | Purpose |
|---|---|
| Opaque | Generic custom credentials, API tokens or passwords. |
| kubernetes.io/dockerconfigjson | Credentials for pulling images from a private container registry. |
| kubernetes.io/tls | Certificate and private key for TLS. |
| kubernetes.io/basic-auth | Basic authentication username/password. |
| kubernetes.io/ssh-auth | SSH authentication data. |

We will use Opaque Secrets only in the hands-on exercises. Private registries, TLS and other integrations are later topics.

Try base64 with a fictional value on the master:

```bash
printf '%s' 'demo-password' | base64
printf '%s' 'ZGVtby1wYXNzd29yZA==' | base64 -d
```

Expected: the first command produces ZGVtby1wYXNzd29yZA== and the second produces demo-password.

`printf '%s'` avoids adding a trailing newline. Base64 transforms bytes into text and anyone can reverse it. It provides no confidentiality.

**Important:** Never use an actual password, token or AWS access key in this lab. The examples intentionally use disposable demonstration values. Literal commands can appear in shell history; plaintext files and encoded manifests can leak if committed to Git. Do not print actual Secret values in terminal output, logs, screenshots or training recordings.

## 9. Create Secrets using imperative commands

### 9.1 Create a generic Secret

```bash
kubectl create secret generic db-secret -n lab-config \
  --from-literal=DB_USERNAME=demo-user \
  --from-literal=DB_PASSWORD=demo-password
```

`generic` creates a Secret of type Opaque by default. Kubernetes encodes the supplied values as base64 for the API representation.

```bash
kubectl get secrets -n lab-config
kubectl describe secret db-secret -n lab-config
```

Notice that the DATA column reports two keys and describe shows the key names and sizes rather than revealing the values. This output behavior does not prevent an authorized user from retrieving the Secret.

For the **fictional lab values only**, observe the YAML:

```bash
kubectl get secret db-secret -n lab-config -o yaml
kubectl get secret db-secret -n lab-config -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
echo
```

The jsonpath expression selects the encoded password field. The pipe sends it to base64 for decoding. The decoded value is demo-password. This demonstrates why access to Secret objects is sensitive.

### 9.2 Create a Secret from a file

```bash
printf '%s' 'example-token-only' > demo-token.txt
chmod 600 demo-token.txt
kubectl create secret generic token-secret -n lab-config --from-file=API_TOKEN=demo-token.txt
kubectl describe secret token-secret -n lab-config
rm demo-token.txt
```

- `chmod 600` allows only the file owner to read and write the file. It is not encryption.
- `--from-file=API_TOKEN=demo-token.txt` stores file contents in a Secret key named API_TOKEN.
- Removing the local file does not delete the Kubernetes Secret.

## 10. Create a Secret declaratively using YAML

There are two ways to supply Secret values in a manifest.

### 10.1 Using data (base64 encoded)

Create `encoded-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: encoded-secret
  namespace: lab-config
type: Opaque
data:
  DB_PASSWORD: ZGVtby1wYXNzd29yZA==
```

```bash
kubectl apply -f encoded-secret.yaml
kubectl describe secret encoded-secret -n lab-config
```

All values under data must contain valid base64.

### 10.2 Using stringData (plain text input)

Create `app-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: lab-config
type: Opaque
stringData:
  API_USERNAME: "demo-user"
  API_TOKEN: "demo-token-v1"
```

```bash
kubectl apply -f app-secret.yaml
kubectl describe secret app-secret -n lab-config
```

`stringData` avoids manual base64 encoding. The API server converts the supplied strings into the data field. The stringData field is not returned as a stored field when you retrieve the Secret. Avoid placing real credentials into such YAML files or version control; standard client-side kubectl apply can also store the submitted manifest in an annotation. For production, use an approved secret provisioning and rotation process.

If data and stringData define the same key, stringData takes precedence on input.

## 11. Consume Secrets as environment variables

Create `secret-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: DB_USERNAME
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: DB_PASSWORD
    envFrom:
    - secretRef:
        name: app-secret
```

```bash
kubectl apply -f secret-pod.yaml
kubectl wait --for=condition=Ready pod/secret-pod -n lab-config --timeout=120s
kubectl exec -n lab-config secret-pod -- sh -c 'test -n "$DB_USER" && echo "DB_USER is set"'
kubectl exec -n lab-config secret-pod -- sh -c 'test -n "$DB_PASSWORD" && echo "DB_PASSWORD is set"'
kubectl exec -n lab-config secret-pod -- sh -c 'test -n "$API_TOKEN" && echo "API_TOKEN is set"'
```

The three commands confirm the variables contain non-empty values without revealing the credentials.

- `secretKeyRef` imports a specific key with a variable name of our choosing.
- `secretRef` with envFrom imports all keys from the Secret.
- Single quotes around the shell command prevent the master shell from expanding the variables; expansion happens inside the container.

Prefer selected keys if the container only requires a subset of credentials. Avoid dumping all environment variables of a real application's container.

```bash
kubectl delete pod secret-pod -n lab-config
```

## 12. Mount a Secret as files inside a container

Create `secret-file-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-file-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    volumeMounts:
    - name: credentials
      mountPath: /etc/credentials
      readOnly: true
  volumes:
  - name: credentials
    secret:
      secretName: db-secret
      defaultMode: 0400
      items:
      - key: DB_PASSWORD
        path: password
```

```bash
kubectl apply -f secret-file-pod.yaml
kubectl wait --for=condition=Ready pod/secret-file-pod -n lab-config --timeout=120s
kubectl exec -n lab-config secret-file-pod -- ls -lL /etc/credentials
kubectl exec -n lab-config secret-file-pod -- sh -c 'test -s /etc/credentials/password && echo "Password file exists and is not empty"'
```

The password file is created from DB_PASSWORD without exposing its value in the command output.

- `secretName` identifies the Secret referenced by the volume.
- `items` selects only the password key and gives it the file name password.
- `defaultMode: 0400` sets owner-read-only permissions on the projected file (YAML octal notation). This sample BusyBox runs as root; real non-root containers need permissions compatible with their user/group.
- On Linux the Kubernetes Secret volume uses memory-backed storage. That does not mean the Secret is encrypted in etcd or that all copies are protected from privileged access.

```bash
kubectl delete pod secret-file-pod -n lab-config
```


## Part C - Use ConfigMaps and Secrets together

## 13. Real-world simulation: configure an application Deployment

In a typical order-processing application:

- A ConfigMap stores the application name, environment and log level.
- A Secret stores authentication credentials.
- A Deployment runs the application using both sources.
- A Service, if needed, would expose the application separately. It is not needed for this exercise.

We will simulate that application using a single BusyBox container, rather than installing a database or pulling a heavy application image.

Create `order-app.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-app
  namespace: lab-config
spec:
  replicas: 1
  selector:
    matchLabels:
      app: order-app
  template:
    metadata:
      labels:
        app: order-app
    spec:
      containers:
      - name: app
        image: busybox:1.37
        command: ["sh", "-c", "echo Application starting; sleep 3600"]
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
          limits:
            memory: "64Mi"
        env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: web-config
              key: APP_ENV
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: web-config
              key: LOG_LEVEL
        - name: API_TOKEN
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: API_TOKEN
        volumeMounts:
        - name: config-files
          mountPath: /etc/app
          readOnly: true
        - name: secret-files
          mountPath: /etc/credentials
          readOnly: true
      volumes:
      - name: config-files
        configMap:
          name: web-config
      - name: secret-files
        secret:
          secretName: app-secret
          defaultMode: 0400
          items:
          - key: API_TOKEN
            path: token
```

```bash
kubectl apply -f order-app.yaml
kubectl rollout status deployment/order-app -n lab-config --timeout=120s
kubectl get deployment,rs,pods -n lab-config
kubectl logs deployment/order-app -n lab-config
kubectl exec -n lab-config deployment/order-app -- printenv APP_ENV LOG_LEVEL
kubectl exec -n lab-config deployment/order-app -- cat /etc/app/LOG_LEVEL
kubectl exec -n lab-config deployment/order-app -- sh -c 'test -n "$API_TOKEN" && test -s /etc/credentials/token && echo "Credentials available"'
```

Expected values from printenv: production and info. Expected file content: info (a key without a trailing newline may appear next to the shell prompt). Credentials available confirms that both consumption methods work.

The Deployment manages the Pod, whereas the referenced ConfigMap and Secret manage its external settings. No container image rebuild is necessary. BusyBox is only showing how the configuration is injected; it is not a functional order-processing application.

## 14. Update a ConfigMap and observe the difference

> **Related lab:** Review rollout and Recreate strategy from [Lab 07 - ReplicaSets and Deployments](Lab_07_ReplicaSets_and_Deployments.md) before restarting the Deployment.

Record the name and age of the running Pod:

```bash
kubectl get pods -n lab-config -l app=order-app
```

Edit the local ConfigMap manifest from section 4:

```bash
vi web-config.yaml
```

Change only the LOG_LEVEL value from "info" to "debug". Save the file and apply it:

```bash
kubectl apply -f web-config.yaml
kubectl describe configmap web-config -n lab-config
kubectl exec -n lab-config deployment/order-app -- printenv LOG_LEVEL
kubectl exec -n lab-config deployment/order-app -- cat /etc/app/LOG_LEVEL
echo
```

### 14.1 What should happen?

| Source | Before change | After change |
|---|---|---|
| ConfigMap object | info | debug |
| Environment variable inside the existing container | info | info |
| File mounted from ConfigMap | info | debug, eventually |
| Existing Pod identity | Existing Pod | Same Pod |

The kubelet periodically updates projected files. It may take a short while, commonly around a kubelet sync period plus propagation delay. If you still see info in the file, wait and rerun the cat command after 30-60 seconds; the actual delay can vary.

Kubernetes does not replace Pods just because a ConfigMap changes. An environment variable is populated when a container starts, and an already-running process keeps its original environment. Also, an application that caches file contents might require a reload or restart even when the file itself changes.

### 14.2 Make the application receive the new environment variable

```bash
kubectl rollout restart deployment/order-app -n lab-config
kubectl rollout status deployment/order-app -n lab-config --timeout=120s
kubectl get pods -n lab-config -l app=order-app
kubectl exec -n lab-config deployment/order-app -- printenv LOG_LEVEL
```

Expected: debug.

The restart changes the Deployment's Pod template annotation and triggers a rollout. The new Pods read current ConfigMap data. The default rolling update may briefly run two Pods; if the micro workers cannot fit the extra Pod, use the Recreate strategy from [Lab 07](Lab_07_ReplicaSets_and_Deployments.md) for this non-production demonstration.

Alternative commands for changing a ConfigMap (use one method consistently):

```bash
kubectl edit configmap web-config -n lab-config
```

Or, to replace only one key:

```bash
kubectl patch configmap web-config -n lab-config --type=merge -p '{"data":{"LOG_LEVEL":"debug"}}'
```

If using edit or patch, keep the local YAML synchronized so a later apply does not undo the live change.

## 15. Rotate a Secret and observe the same behavior

We will rotate a fictional token. Do not use an actual production credential.

Edit `app-secret.yaml` and change only API_TOKEN from "demo-token-v1" to "demo-token-v2".

```bash
vi app-secret.yaml
kubectl apply -f app-secret.yaml
```

Run these checks against the dummy values:

```bash
kubectl exec -n lab-config deployment/order-app -- sh -c 'test "$API_TOKEN" = "demo-token-v1" && echo "Environment still uses v1"'
kubectl exec -n lab-config deployment/order-app -- sh -c 'test "$(cat /etc/credentials/token)" = "demo-token-v2" && echo "Mounted file now uses v2"'
```

The second check may initially return no output and exit with code 1, because the updated file has not propagated yet. Repeat it after a short wait until it prints the confirmation. Neither command prints the stored credential.

```bash
kubectl rollout restart deployment/order-app -n lab-config
kubectl rollout status deployment/order-app -n lab-config --timeout=120s
kubectl exec -n lab-config deployment/order-app -- sh -c 'test "$API_TOKEN" = "demo-token-v2" && echo "New container uses v2"'
```

In a real rotation, coordinate credential changes with the external service (for example, a database or API), application reload/restart and retirement of the old credential. Updating a Kubernetes Secret alone does not change the password in a database or external service.

### 15.1 Configuration update summary

| Consumption method | Existing running container sees source changes? | Action |
|---|---|---|
| configMapKeyRef / secretKeyRef | No automatic environment refresh | Restart or replace Pods |
| envFrom | No automatic environment refresh | Restart or replace Pods |
| ConfigMap directory mount | Eventually updated | Application must reread/reload the file |
| Secret directory mount | Eventually updated | Application must reread/reload the file |
| Individual file mounted using subPath | No automatic file refresh | Replace Pods |

A subPath mount attaches a particular file rather than the whole projected directory. It is useful when you want to avoid hiding an existing directory, but projected ConfigMap and Secret updates do not automatically reach subPath-mounted files.

### 15.2 Hands-on comparison: directory mount versus subPath

Imagine nginx expects one configuration file at an existing path and the remaining files must stay untouched. A directory mount replaces the visible contents of that directory; a subPath mount exposes just one file. This makes subPath convenient for legacy applications but changes the refresh behavior.

~~~text
ConfigMap: refresh-config (message.txt = version-one)
     |                                   |
     v                                   v
/config/message.txt                 /tmp/message.txt
whole directory                     single file (subPath)
     |                                   |
eventually updated                   remains old until Pod replacement
~~~

Create a fresh ConfigMap and two tiny Pods (use the same ConfigMap in both).

~~~bash
kubectl create configmap refresh-config -n lab-config --from-literal=message.txt=version-one
~~~

Save as refresh-mounts.yaml:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: refresh-directory
  namespace: lab-config
spec:
  containers:
    - name: reader
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 16Mi
      volumeMounts:
        - name: settings
          mountPath: /config
          readOnly: true
  volumes:
    - name: settings
      configMap:
        name: refresh-config
---
apiVersion: v1
kind: Pod
metadata:
  name: refresh-single
  namespace: lab-config
spec:
  containers:
    - name: reader
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 5m
          memory: 8Mi
        limits:
          cpu: 50m
          memory: 16Mi
      volumeMounts:
        - name: settings
          mountPath: /tmp/message.txt
          subPath: message.txt
          readOnly: true
  volumes:
    - name: settings
      configMap:
        name: refresh-config
~~~

~~~bash
kubectl apply -f refresh-mounts.yaml
kubectl wait --for=condition=Ready pod/refresh-directory pod/refresh-single -n lab-config --timeout=120s
kubectl exec -n lab-config refresh-directory -- cat /config/message.txt
kubectl exec -n lab-config refresh-single -- cat /tmp/message.txt
kubectl edit configmap refresh-config -n lab-config
~~~

In the editor change message.txt to version-two and save. Repeat both cat commands after waiting up to a few minutes for kubelet projection. The directory mount eventually returns version-two; subPath remains version-one. The file update does not itself tell an application to reload.

~~~bash
kubectl delete pod refresh-single -n lab-config
kubectl apply -f refresh-mounts.yaml
kubectl wait --for=condition=Ready pod/refresh-single -n lab-config --timeout=120s
kubectl exec -n lab-config refresh-single -- cat /tmp/message.txt
kubectl delete -f refresh-mounts.yaml
kubectl delete configmap refresh-config -n lab-config
~~~

The recreated Pod sees version-two. This is why immutable named configurations with a controlled rollout are useful even when live reload is available.

### 15.3 Optional versus required configuration

A missing ConfigMap normally blocks container creation. For genuinely optional settings, a reference can specify optional: true; the application must then implement a safe default. Never make a required password optional simply to make a Pod start.

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: optional-config
  namespace: lab-config
spec:
  containers:
    - name: reader
      image: busybox:1.37
      command: ["sh", "-c", "echo LOG_LEVEL=${LOG_LEVEL:-info}; sleep 3600"]
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: optional-settings
              key: LOG_LEVEL
              optional: true
~~~

Save as optional-config.yaml. Do not create optional-settings yet.

~~~bash
kubectl apply -f optional-config.yaml
kubectl wait --for=condition=Ready pod/optional-config -n lab-config --timeout=120s
kubectl logs optional-config -n lab-config
kubectl delete -f optional-config.yaml
~~~

Expected: LOG_LEVEL=info, supplied by the shell default, not by Kubernetes. Removing optional: true makes the reference required, and the missing object produces a configuration error.

## 16. Optional exercise: Immutable ConfigMaps and Secrets

An immutable ConfigMap or Secret cannot have its data changed after immutability is enabled. This helps prevent accidental edits of stable, versioned configuration.

Create `immutable-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fixed-config
  namespace: lab-config
immutable: true
data:
  RELEASE: "v1"
```

```bash
kubectl apply -f immutable-config.yaml
kubectl patch configmap fixed-config -n lab-config --type=merge -p '{"data":{"RELEASE":"v2"}}'
```

The patch is expected to fail because data is immutable. This is an intentional demonstration; do not try to force it.

If a new release is needed, create a new ConfigMap with a different name and update the Deployment reference. Secrets also support immutable: true.

```bash
kubectl delete configmap fixed-config -n lab-config
```

## Part D - Troubleshooting and CKA practice

## 17. Troubleshoot a missing ConfigMap

Clean up the example Deployment first to free the worker resources:

```bash
kubectl delete deployment order-app -n lab-config
```

Create `broken-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    envFrom:
    - configMapRef:
        name: missing-config
```

```bash
kubectl apply -f broken-pod.yaml
kubectl get pods -n lab-config
kubectl describe pod broken-pod -n lab-config
```

After the Pod is scheduled and the image is available, expect CreateContainerConfigError. In Events look for a message indicating that ConfigMap missing-config was not found.

Fix the problem by creating the expected ConfigMap. There is no need to rebuild the container image.

```bash
kubectl create configmap missing-config -n lab-config --from-literal=APP_ENV=development
kubectl wait --for=condition=Ready pod/broken-pod -n lab-config --timeout=120s
kubectl exec -n lab-config broken-pod -- printenv APP_ENV
```

The kubelet retries the container setup. Expected output: development.

```bash
kubectl delete pod broken-pod -n lab-config
```

## 18. Troubleshoot an incorrect Secret key

Create `broken-secret-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-secret-pod
  namespace: lab-config
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "10m"
        memory: "16Mi"
      limits:
        memory: "64Mi"
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: PASSWORD
```

```bash
kubectl apply -f broken-secret-pod.yaml
kubectl get pods -n lab-config
kubectl describe pod broken-secret-pod -n lab-config
kubectl describe secret db-secret -n lab-config
```

The Pod should eventually show CreateContainerConfigError. The Secret exists, but the referenced PASSWORD key does not exist. Its actual key is DB_PASSWORD.

Edit the manifest so that key: PASSWORD becomes key: DB_PASSWORD. Because existing standalone Pods have restricted editable spec fields, recreate this specific Pod using its corrected manifest:

```bash
vi broken-secret-pod.yaml
kubectl delete pod broken-secret-pod -n lab-config
kubectl apply -f broken-secret-pod.yaml
kubectl wait --for=condition=Ready pod/broken-secret-pod -n lab-config --timeout=120s
kubectl exec -n lab-config broken-secret-pod -- sh -c 'test -n "$DB_PASSWORD" && echo "Password is set"'
kubectl delete pod broken-secret-pod -n lab-config
```

### 18.1 Common troubleshooting cases

| Symptom | Possible cause | What to check |
|---|---|---|
| CreateContainerConfigError | Missing ConfigMap/Secret or required key | describe pod; get/describe the source object |
| Pod stays ContainerCreating with FailedMount events | Required configuration source or selected file key missing | Pod events, object name, items keys and namespace |
| NotFound | Wrong name or namespace | kubectl get cm,secret -n lab-config |
| File not found | Wrong mountPath or renamed file | Inspect volumeMounts, volumes and items |
| Old environment variable | Existing container has not restarted | Rollout restart for a Deployment |
| Old mounted file | Projection delay or subPath mount | Wait, inspect mount definition; replace Pod if subPath used |
| Base64 decode error on apply | Secret data has invalid encoding | Use valid base64 or stringData for dummy values |
| Pending Pod | Insufficient worker resources or scheduling constraints | describe pod; describe nodes |
| ImagePullBackOff | Image pull failure | Pod events and worker network connectivity |

A reference marked optional: true can allow a Pod to start despite missing configuration. Use it only when the application has a safe default. Required credentials should normally remain required.

## 19. Independent CKA-style exercises

Start each exercise only after deleting the Pod or Deployment from the previous one. Use the lab-config namespace and the BusyBox image from this guide. These are original practice tasks, not actual exam questions.

### Exercise 1 - Imperative ConfigMap

Create a ConfigMap named exam-config with these keys:

- APP_MODE=production
- APP_PORT=8080

Create a Pod named exam-pod which imports all the values using envFrom. Verify both environment variables inside the container.

**Success criteria:** The ConfigMap has two keys, the Pod is Ready and printenv shows production and 8080.

### Exercise 2 - Secret key reference

Create a generic Secret named exam-secret with a fictional key named TOKEN. Create a Pod named exam-secret-pod that exposes only this key as an environment variable called AUTH_TOKEN.

**Success criteria:** The Pod is Ready and a non-empty value check confirms AUTH_TOKEN exists without printing it.

### Exercise 3 - Configuration file mount

Create a file named server.conf containing the following:

```text
port=8080
mode=testing
```

Create a ConfigMap named exam-files from that file. Mount it inside a Pod at /opt/config and verify that /opt/config/server.conf contains the two settings.

### Exercise 4 - Update and rollout

Create a one-replica Deployment named exam-app referencing exam-config in an environment variable and as a directory mount.

1. Change APP_MODE from production to testing.
2. Confirm the mounted file is updated after propagation.
3. Confirm the environment variable remains production in the existing container.
4. Restart the Deployment and confirm the new container reads testing.

### Exercise 5 - Debug an incorrect key

Create a Pod using a secretKeyRef pointing to exam-secret but with key: WRONG_TOKEN.

1. Observe the error state using kubectl get pods.
2. Find the cause with kubectl describe pod.
3. Correct the key reference in its manifest and recreate the Pod.
4. Verify the container starts.

### CKA time-saving tips

Generate a ConfigMap manifest without creating the object:

```bash
kubectl create configmap quick-config -n lab-config --from-literal=APP_MODE=test --dry-run=client -o yaml > quick-config.yaml
```

Generate a Secret manifest (dummy credential only):

```bash
kubectl create secret generic quick-secret -n lab-config --from-literal=TOKEN=example-only --dry-run=client -o yaml > quick-secret.yaml
```

Use the generated YAML as a starting point. Dry-run client generates the object locally; it does not persist it in the API server. Secret YAML generated this way still contains reversible sensitive content if real credentials are used.

Find fields from the Kubernetes API:

```bash
kubectl explain configmap
kubectl explain secret
kubectl explain pod.spec.containers.env
kubectl explain pod.spec.containers.env.valueFrom.secretKeyRef
kubectl explain pod.spec.containers.envFrom
kubectl explain pod.spec.volumes.configMap
kubectl explain pod.spec.volumes.secret
```

## 20. Production considerations

- Keep sensitive values out of ConfigMaps, Dockerfiles, images, Git repositories and application logs.
- Use Secrets for sensitive data, but understand that Kubernetes does not encrypt them at rest by default.
- Give workloads only the credentials they need and restrict who may read or create resources that can access Secrets. Kubernetes access control is a separate topic.
- Enable and verify encryption at rest and protect etcd and backups in production; no control-plane configuration changes are needed in this lab.
- Choose mounted files where the application supports reloading credentials safely; otherwise coordinate controlled rollouts. Neither consumption method automatically secures credentials from all privileged access.
- For production environments, an approved external secrets manager such as AWS Secrets Manager or HashiCorp Vault can complement Kubernetes Secrets and support rotation. No external integration is required here.
- Never retain copied credentials or diagnostic output containing real Secret values.

## 21. Quick reference

| Command | Purpose |
|---|---|
| kubectl get cm -n lab-config | List ConfigMaps |
| kubectl get secret -n lab-config | List Secrets |
| kubectl describe cm app-config -n lab-config | Inspect ConfigMap values |
| kubectl describe secret db-secret -n lab-config | View Secret metadata and key sizes |
| kubectl create configmap ... --from-literal=KEY=value | Create a ConfigMap from direct settings |
| kubectl create secret generic ... --from-file=KEY=file | Create an Opaque Secret from a file |
| kubectl apply -f filename.yaml | Create or update an object declaratively |
| kubectl edit configmap web-config -n lab-config | Edit a ConfigMap |
| kubectl rollout restart deployment/order-app -n lab-config | Replace Deployment Pods to refresh environment variables (if Deployment exists) |
| kubectl describe pod POD_NAME -n lab-config | Inspect events and diagnose errors |
| kubectl delete configmap NAME -n lab-config | Delete a specific ConfigMap |
| kubectl delete secret NAME -n lab-config | Delete a specific Secret |

## 22. Cleanup

Check all resources in the lab namespace:

```bash
kubectl get pods,deployments,replicasets,configmaps,secrets -n lab-config
```

When everyone has completed the exercises, delete only the dedicated lab namespace and its contents:

```bash
kubectl delete namespace lab-config
kubectl get namespaces
```

This deletes the lab's namespaced resources, including the dummy Secrets. Do not delete default, kube-system or any other training namespace.

The manifests on the master remain in ~/cka-labs/lab10. Keep them for practice if desired, but remember that deleting a Secret in Kubernetes does not remove local manifests, history, backups or other copies of credentials.

## 23. Learning outcomes

After completing this lab, participants should be able to:

- Explain why configuration and credentials are kept outside application images.
- Create ConfigMaps and Secrets using CLI commands and YAML.
- Differentiate literal values, environment files and complete file contents.
- Distinguish base64 encoding from encryption and data from stringData.
- Inject selected keys or all keys as environment variables.
- Mount selected or complete configuration as files.
- Update configuration, rotate a dummy credential and refresh a running Deployment.
- Diagnose missing resources, incorrect keys and stale configuration.
- Follow safe Secret-handling practices.

## Official Kubernetes references

- ConfigMaps: https://kubernetes.io/docs/concepts/configuration/configmap/
- Configure a Pod to use a ConfigMap: https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/
- Updating configuration via a ConfigMap: https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap/
- Secrets: https://kubernetes.io/docs/concepts/configuration/secret/
- Good practices for Kubernetes Secrets: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- kubectl create secret generic: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_secret_generic/


