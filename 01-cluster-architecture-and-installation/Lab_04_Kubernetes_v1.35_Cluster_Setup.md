# Lab 04 — Building a Kubernetes v1.35 Cluster with kubeadm

**Level:** Beginner to intermediate (CKA)  
**Environment:** AWS EC2, Ubuntu 24.04 LTS, one control plane and two workers  
**Objective:** Bootstrap a three-node Kubernetes v1.35 cluster using containerd and Calico, and understand why every installation step is necessary.

This guide adapts the supplied KUBE CLUSTER SETUP v1.35.txt. The existing master already has Docker Engine installed using Docker's official Ubuntu documentation. The workers are fresh VMs. We retain Docker's containerd.io package on the master and install containerd only on workers.

**Important:** Kubernetes uses containerd directly through its Container Runtime Interface (CRI). Docker Engine remains available on the master for Docker labs, but Kubernetes does not communicate with Docker Engine.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 01 - Docker containers](../00-docker-foundations/Lab_01_Docker_Containers.md) — Container processes and Docker already installed on the control plane.
- [Lab 02 - Docker images and Dockerfile](../00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md) — Images and registries.
- [Lab 03 - Docker networking and volumes](../00-docker-foundations/Lab_03_Docker_Networking_and_Volumes.md) — Basic Docker networking and storage.

**Related topics / optional prerequisites:**

- [Lab 05 - Kubernetes architecture](Lab_05_Exploring_Kubernetes_Architecture.md) — System components and kube-system.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Pod smoke tests and YAML.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — DNS diagnostics.
- [Lab 23 - Cluster maintenance](../07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) — Node joins, tokens and maintenance.
- [Lab 24 - Advanced architecture and high availability](Lab_24_Advanced_Architecture_and_High_Availability.md) — HA architecture; optional separate cluster.
- [Lab 26 - Kubeadm cluster upgrade](../07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md) — Safe future version upgrades.
- [Lab 27 - Kubernetes troubleshooting](../07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md) — Troubleshooting node/runtime/CNI failures.

[Back to the lab library](../README.md)

## 1. Architecture and prerequisites

```text
                       kubectl (on master)
                              |
                           API server
                              |
       +----------------------+----------------------+
       |                      |                      |
    master                 worker1                worker2
    control plane          kubelet                kubelet
    kubelet                containerd             containerd
    containerd.io          Calico                 Calico
    Docker Engine
    Calico
       |                      |                      |
       +------- same VPC / private networking -------+
```

| Node | Ubuntu | Suggested EC2 size | Runtime installation |
|---|---|---|---|
| master | 24.04 LTS | Existing t3.medium or c7i-flex.large (2 vCPU, 4 GiB RAM) | Already installed through Docker (containerd.io). |
| worker1 | 24.04 LTS | t3.medium (2 vCPU, 4 GiB RAM) | Fresh Ubuntu containerd package. |
| worker2 | 24.04 LTS | t3.medium (2 vCPU, 4 GiB RAM) | Fresh Ubuntu containerd package. |

Kubeadm recommends at least 2 GB RAM per machine and 2 CPUs for control-plane machines. The t2.micro/t3.micro workers in the original notes have only 1 GiB RAM; they may run out of memory during Calico startup or workload scheduling. t3.medium is recommended for reliable training. A 2 GiB worker can be suitable for light labs subject to instructor approval and IAM limits.

Use approximately 20–30 GiB gp3 root storage per node for lab images/logs (adjust to your training quota), same VPC, preferably same subnet, and the same security group dedicated to these three nodes. Charges apply while resources exist according to AWS pricing. Avoid running additional Docker workloads on the master once the cluster is initialized.

### AWS networking

1. Reuse the master VM; launch two Ubuntu 24.04 LTS x86_64 EC2 instances.
2. Use the same VPC and dedicated cluster security group.
3. Allow TCP 22 only from your approved SSH source (your IP or authorized EC2 Instance Connect setup).
4. For this small isolated lab, allow **All traffic from the same security group ID** (self-reference), not from 0.0.0.0/0. Attach it only to the three cluster nodes. This allows API, kubelet, Calico and encapsulated Pod traffic.
5. Allow suitable outbound internet access for package installation and image registries.
6. In EC2 console, for each dedicated Calico node select Actions > Networking > Change source/destination check and disable it as appropriate for Calico's AWS forwarding requirements. If IAM denies this, ask the instructor/admin. Do not disable checks on unrelated instances.
7. Use the nodes' private IPv4 addresses for cluster communication.

Important ports/protocols within the cluster:

| Resource | Port/protocol | Why |
|---|---|---|
| Kubernetes API server | TCP 6443 | Workers and kubectl communicate with API. |
| etcd | TCP 2379–2380 | Control-plane datastore/client and peer traffic; do not expose externally. |
| kubelet | TCP 10250 | API server and authorized components communicate with each node. |
| Scheduler/controller manager | TCP 10259 / 10257 | Control-plane component endpoints. |
| Calico BGP / IP-in-IP | TCP 179 / IP protocol 4 | Default manifest's commonly used routing/encapsulation. |
| NodePort | TCP/UDP 30000–32767 by default | Only required for applicable exposed NodePort services. Do not expose broadly. |

The self-referenced security group covers required node-to-node communication for the lab; production security groups should use more specific rules. Ensure network ACLs and routing permit required traffic. No API or etcd port needs public access for this lab.

## 2. Connect and name the three nodes

**Master only:**

```bash
sudo hostnamectl set-hostname master
```

**Worker 1 only:**

```bash
sudo hostnamectl set-hostname worker1
```

**Worker 2 only:**

```bash
sudo hostnamectl set-hostname worker2
```

**All three nodes:**

```bash
hostname
hostname -I
ip -4 addr
free -h
nproc
df -h /
```

- hostnamectl assigns a unique persistent hostname. kubelet uses a node name that normally follows the system hostname.
- hostname -I / ip -4 addr show addresses; note the EC2 private IPv4 addresses from the console, not the Docker bridge address.
- free -h, nproc and df -h / verify memory, available CPUs and root filesystem space.
- If your shell prompt still contains the old name, reconnect or open a new shell. There is no need to run all subsequent steps as root; sudo is used only when needed.

Node name, private IP and instance identity must be unique. If sudo reports that the old hostname cannot be resolved, check /etc/hosts and make the 127.0.1.1 hostname entry match the new hostname if needed, without deleting localhost entries.

## 3. All nodes — Disable swap

```bash
sudo swapoff -a
swapon --show
free -h
```

- swapoff -a disables active swap areas.
- swapon --show should be empty.
- Kubernetes v1.35 can support certain swap configurations, but kubeadm's standard setup assumes the kubelet will not use swap by default. Disabling it keeps this beginner lab predictable.

For persistence, check /etc/fstab:

```bash
cat /etc/fstab
sudo nano /etc/fstab
```

If a swap entry exists, comment out only that swap line by adding # at the beginning. Do not change root or boot volume entries. If no swap entry exists, make no changes. If the VM uses a separate swap systemd unit or zram, disable precisely that mechanism according to your environment. Check swapon --show again after reboot when applicable.

## 4. All nodes — Load required kernel modules

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

lsmod | grep overlay
lsmod | grep br_netfilter
```

| Command / module | Explanation |
|---|---|
| tee /etc/modules-load.d/k8s.conf | Writes a persistent module-load configuration using sudo, so modules are loaded at boot. |
| overlay | Linux OverlayFS support used by common containerd/Docker overlay filesystem configurations. Provides layered container filesystems. |
| br_netfilter | Makes bridged network traffic available to netfilter processing; relevant for conventional Kubernetes/CNI networking. |
| modprobe | Loads a kernel module now rather than waiting for reboot. |
| lsmod and grep | Verify modules are loaded. A built-in kernel feature may not appear in lsmod; investigate errors rather than assuming a missing module. |

Docker may already have loaded these on the master. Repeating modprobe is safe if they are already loaded.

## 5. All nodes — Enable required networking parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

- sysctl changes Linux kernel parameters at runtime. A file in /etc/sysctl.d persists the configuration.
- bridge-nf-call-iptables and bridge-nf-call-ip6tables enable appropriate netfilter processing of bridged IPv4/IPv6 packets.
- ip_forward enables the Linux host to route IPv4 packets between interfaces, required for common Pod and service networking.
- sysctl --system applies persistent sysctl configuration now.

Expected: all three queried values are 1. If another sysctl file overrides settings, resolve the conflicting configuration before continuing. Do not disable the host firewall indiscriminately.

## 6. Master only — Verify and reuse Docker's existing containerd

> **Related lab:** Recall the Docker runtime from [Lab 01 - Docker containers](../00-docker-foundations/Lab_01_Docker_Containers.md); containerd serves Kubernetes through CRI, not Docker CLI.

Docker's official Ubuntu installation installs docker-ce, docker-ce-cli and containerd.io among other packages. containerd.io bundles containerd and runc. Do NOT install Ubuntu's separate containerd or runc packages on the master: they can conflict with Docker's bundled packages.

```bash
docker --version
docker ps -a
containerd --version
dpkg -l containerd.io
sudo systemctl status containerd --no-pager
sudo systemctl status docker --no-pager
```

| Command | Why |
|---|---|
| docker --version | Confirms Docker CLI is present. |
| docker ps -a | Checks Docker workloads before changing shared runtime configuration. |
| containerd --version | Identifies whether it is containerd 1.x or 2.x. |
| dpkg -l containerd.io | Verifies Docker's packaged runtime is installed. |
| systemctl status | Checks the services and current state. |

The master does not need another runtime installation. Stop only any disposable Docker lab containers still running before changing/restarting containerd, since the runtime is shared with Docker. Do not remove images, data or unrelated containers.

If containerd.io is missing, investigate how Docker was installed rather than blindly installing conflicting packages. If containerd is already configured for production workloads, stop and review the configuration with the administrator before replacing it.

## 7. Worker nodes only — Install containerd

Run on worker1 and worker2. Do NOT run these apt install commands on the Docker master.

```bash
sudo apt update
sudo apt install -y containerd
containerd --version
sudo systemctl enable --now containerd
sudo systemctl status containerd --no-pager
```

- apt update refreshes Ubuntu package metadata.
- apt install -y containerd installs the standalone container runtime (with required dependencies, such as runc where packaged separately).
- containerd --version shows the actual installed version; Ubuntu's repository may provide a different major version from Docker's containerd.io.
- systemctl enable --now starts containerd and enables it at boot.

Kubernetes v1.35 is designed to work with supported containerd 1.7 and 2.x versions. Prefer a supported 2.x release for future Kubernetes upgrades: v1.35 was the final Kubernetes release with support for the old containerd 1.x runtime behavior. Do not install a runtime from an arbitrary third-party repository in the middle of this exercise.

Worker nodes do not need docker-ce or Docker CLI. kubelet will interact directly with containerd via CRI.

## 8. All nodes — Install kubeadm, kubelet, kubectl and crictl

Install the Kubernetes packages BEFORE selecting the pause image so we can query kubeadm itself. This deliberately changes the order of the original notes.

### Step 1: Prerequisite tools and repository key

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

- ca-certificates lets apt/curl validate HTTPS certificates.
- curl downloads the official repository signing key. -f fails on HTTP errors, -sS keeps output quiet but reports errors, -L follows redirects.
- gpg --dearmor converts the downloaded OpenPGP key into a binary keyring format.
- /etc/apt/keyrings stores repository-specific signing keys. The key verifies package repository signatures.
- apt-transport-https was needed by older apt releases; Ubuntu 24.04's apt already supports HTTPS.

If the same keyring already exists and you are repeating the setup, do not overwrite it blindly. Verify it belongs to this repository; use the existing correct key.

### Step 2: Configure Kubernetes v1.35 apt repository

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
apt-cache policy kubeadm kubelet kubectl
```

- pkgs.k8s.io provides separate repositories for each Kubernetes minor release.
- signed-by confines signature trust for this repository to the selected keyring.
- apt-cache policy lets you see the candidate package versions before installation.

### Step 3: Install components

```bash
sudo apt-get install -y kubelet kubeadm kubectl cri-tools
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet

kubeadm version -o short
kubelet --version
kubectl version --client
crictl --version
```

| Component | Why it is installed |
|---|---|
| kubeadm | Bootstraps the control plane and joins nodes to the cluster. |
| kubelet | Node agent that watches Pod assignments and manages containers through CRI. |
| kubectl | CLI communicating with the API server; primarily used from master. |
| cri-tools | Provides crictl, a CRI debugging and inspection utility. |
| apt-mark hold | Prevents ordinary package upgrades from unexpectedly changing Kubernetes component versions. Upgrade intentionally later. |
| systemctl enable kubelet | Enables the node agent at boot. |

Verify all three machines have the same v1.35 patch version where possible. In a classroom, use the same apt repository and install together. If candidate versions differ, use apt-cache madison kubeadm and install the approved matching package version on all nodes before holding packages.

kubelet may be restarting or inactive until kubeadm init/join writes its configuration. This is expected during installation, but not after the cluster has been configured.

## 9. All nodes — Find the correct pause image version

Do not assume that a pause image tag is the same as the Kubernetes version. Discover it directly from the kubeadm version you just installed.

```bash
kubeadm version -o short
K8S_VERSION=$(kubeadm version -o short)
kubeadm config images list --kubernetes-version "$K8S_VERSION"
```

The list includes Kubernetes control-plane images, CoreDNS, etcd, kube-proxy and the pause image.

To show only the pause image:

```bash
kubeadm config images list --kubernetes-version "$K8S_VERSION" | grep '/pause:'
```

Example for Kubernetes v1.35 (verify your actual output):

```text
registry.k8s.io/pause:3.10.1
```

The command's output is the source of truth. In the supplied setup notes the tag is 3.10.1. If your kubeadm prints something else, use its exact full image reference instead. The explicit --kubernetes-version avoids accidentally querying a newer Kubernetes release.

### What is the pause container?

The CRI creates a Pod sandbox before starting normal application containers. The pause/infrastructure container helps retain shared Pod namespaces, notably networking, even as application containers start and stop. Multiple containers in a Pod normally share a network namespace, including its IP address and ports.

The pause image is tiny and does not run your application. It is a runtime infrastructure image and is normally not listed as a normal container in kubectl get pods output. The pause container does not itself assign Pod IP addresses; CNI handles network setup.

Using the expected sandbox image matches kubeadm's configuration and avoids sandbox version mismatch warnings or unexpectedly different images. A mismatch warning is not necessarily a fatal error, but aligning the image is recommended.

## 10. All nodes — Configure containerd for CRI and systemd cgroups

### Step 1: Back up and examine the existing settings

```bash
containerd --version
sudo mkdir -p /etc/containerd
sudo ls -l /etc/containerd
```

If /etc/containerd/config.toml already exists:

```bash
sudo cp -a /etc/containerd/config.toml /etc/containerd/config.toml.pre-k8s
sudo cat /etc/containerd/config.toml
```

- mkdir -p creates the directory if missing.
- cp -a preserves the existing file and metadata when making a backup.
- The configuration file controls containerd's plugins, runtime, snapshotters and sandbox image.

On Docker's master, its default vendor config may contain disabled_plugins with cri listed. CRI must be enabled for Kubernetes. Keep the backup; changes affect the same containerd service Docker uses.

For this fresh training cluster, if your file is the minimal default vendor configuration or there is no existing file, generate the defaults for YOUR installed version:

```bash
sudo containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo head -n 15 /etc/containerd/config.toml
```

This creates a complete configuration using the installed containerd binary. Do not regenerate over an intentionally customized runtime configuration: edit the existing relevant settings with instructor review instead. Do not repeatedly overwrite your original backup.

### Step 2: Edit config.toml (all three nodes)

```bash
sudo nano /etc/containerd/config.toml
```

In nano: Ctrl+W searches, Ctrl+O then Enter saves, Ctrl+X exits. Modify existing keys and sections rather than pasting duplicate TOML tables.

First check the top-level disabled_plugins setting. Make sure cri is not disabled. For a minimal default training config it can be:

```toml
disabled_plugins = []
```

If other plugins were intentionally disabled, preserve their settings and remove only the CRI-related disabled entries.

### Step 3: Choose the correct configuration format

Check the version at the top of config.toml and containerd --version. Default containerd 1.x configuration normally uses format version 2; containerd 2.x normally uses version 3. Use the matching section in the actual generated file.

**Option A — containerd 1.x, config version 2:**

Find the existing runc options table:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

Then find the existing main CRI plugin table and change sandbox_image to your kubeadm-discovered value (example):

```toml
[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10.1"
```

These snippets illustrate only the relevant lines. Do not replace the full file with them.

**Option B — containerd 2.x, config version 3:**

Find the matching runtime options table (the file may use single or double quotes):

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
  SystemdCgroup = true
```

Find the image plugin pinned_images table and set the sandbox key to the exact image returned by kubeadm:

```toml
[plugins.'io.containerd.cri.v1.images'.pinned_images]
  sandbox = 'registry.k8s.io/pause:3.10.1'
```

Again, edit the matching existing key; do not create duplicate sections. If an earlier config format is intentionally retained on containerd 2.x, regenerate the installed version's defaults on a fresh training machine or consult the matching containerd configuration documentation rather than mixing formats.

### Why SystemdCgroup must be true

Linux cgroups provide process resource accounting and limits for CPU, memory and other resources. Ubuntu 24.04 normally runs systemd and uses the unified cgroup v2 hierarchy. kubeadm defaults kubelet to the systemd cgroup driver. Matching the runtime and kubelet avoids inconsistent management of Pod resource groups.

```bash
stat -fc %T /sys/fs/cgroup
```

Expected on Ubuntu 24.04: cgroup2fs. This checks the host's cgroup filesystem type; it does not itself show the containerd cgroup driver's setting.

A blind sed that only replaces sandbox_image = ... may fail on Docker's containerd 2.x because its config syntax changed. Checking the actual format, using nano and searching the exact keys is more reliable for beginners.

### Step 4: Verify and restart

```bash
sudo grep -nE 'disabled_plugins|SystemdCgroup|sandbox_image|pinned_images|sandbox =' /etc/containerd/config.toml
sudo containerd config dump | grep -E 'SystemdCgroup|sandbox_image|sandbox ='
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd --no-pager
```

- grep highlights the effective config lines to help confirm the intended changes.
- config dump reads and renders configuration; inspect its output, and do not proceed if parsing fails.
- restart applies changes to the running containerd service.
- enable makes it start at boot; status verifies current health.

On the master, verify Docker remains usable:

```bash
sudo systemctl status docker --no-pager
docker ps
```

If a service fails, inspect sudo journalctl -u containerd -n 50 --no-pager. Check malformed TOML, duplicate keys and incorrect plugin names. Restore the saved file only if appropriate and then restart containerd; do not proceed until healthy.

## 11. All nodes — Verify CRI connectivity and the pause image

Create a configuration for crictl:

```bash
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

sudo crictl info
sudo crictl images
```

- crictl communicates with the CRI endpoint, unlike docker, which communicates with Docker Engine.
- The socket is a local Unix-domain socket, not a network port.
- crictl info verifies the runtime responds to CRI requests. Before CNI installation, NetworkReady may be false; RuntimeReady should be true.
- crictl images shows images in the CRI runtime's image store. Docker CLI's image list is not a reliable list of Kubernetes images.

If crictl info reports a CRI v1 unimplemented/unknown service error, recheck CRI plugin enablement and your containerd version. Do NOT install cri-dockerd; we are using containerd's native CRI integration.

Optional explicit pause-image pull (the image is also pulled when needed):

```bash
K8S_VERSION=$(kubeadm version -o short)
PAUSE_IMAGE=$(kubeadm config images list --kubernetes-version "$K8S_VERSION" | grep '/pause:')
echo "$PAUSE_IMAGE"
sudo crictl pull "$PAUSE_IMAGE"
sudo crictl images
```

If the echo is empty, stop and rerun the discovery command; do not pull an empty image name.

## 12. Master only — Initialize the control plane

Before init, confirm the master and both workers are properly prepared. Choose a Pod CIDR that does not overlap VPC networks, the Docker bridges on master, other connected networks, or the Kubernetes Service CIDR (default 10.96.0.0/12). For typical AWS training VPCs the original 192.168.0.0/16 is suitable after checking. If it overlaps, select a different non-overlapping CIDR and align Calico with it.

```bash
hostname
ip -4 addr
ip route
kubeadm version -o short
```

Use the EC2 console private IPv4 address of the master. The next value is a placeholder, NOT an actual IP.

```bash
MASTER_IP=REPLACE_WITH_MASTER_PRIVATE_IP
K8S_VERSION=$(kubeadm version -o short)

sudo kubeadm config images pull --kubernetes-version "$K8S_VERSION" --cri-socket unix:///run/containerd/containerd.sock

sudo kubeadm init --kubernetes-version "$K8S_VERSION" \
  --apiserver-advertise-address="$MASTER_IP" \
  --pod-network-cidr=192.168.0.0/16 \
  --cri-socket unix:///run/containerd/containerd.sock
```

| Argument | Explanation |
|---|---|
| kubeadm config images pull | Downloads required control-plane images into containerd before cluster bootstrap; can make errors easier to diagnose. |
| kubeadm init | Initializes the first control-plane node and creates configuration, certificates, static Pod manifests and cluster bootstrap resources. |
| --kubernetes-version | Uses your installed kubeadm's explicit v1.35 patch version. |
| --apiserver-advertise-address | Advertises the master's private reachable address to other nodes. |
| --pod-network-cidr | Defines the IP address range reserved for Pod networking. |
| --cri-socket | Explicitly selects containerd even though Docker also exists on master. |

Successful init prints instructions for kubectl and an actual kubeadm join command for workers. Keep the bootstrap token secure; never copy the example token or hash from the original setup notes. The default token expires after approximately 24 hours.

Do not repeat kubeadm init if it succeeds. If it fails, examine the preflight error (memory, swap, CRI, ports, etc.) and resolve it; if a partial init must be reset, follow the targeted troubleshooting guidance at the end.


## 13. Master only — Configure kubectl access for ubuntu user

Run as the normal SSH user (ubuntu), not from a sudo -i root shell:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"
kubectl get nodes
kubectl get pods -n kube-system
```

| Command | Explanation |
|---|---|
| mkdir -p "$HOME/.kube" | Creates kubectl's conventional configuration directory. |
| sudo cp -i | Copies the kubeadm-generated admin kubeconfig, prompting before overwriting another config. |
| chown | Makes the current user the owner instead of root. id -u and id -g return current UID and GID. |
| chmod 600 | Restricts the admin configuration to the file owner. |
| kubectl get nodes | Queries the Kubernetes API to list nodes. |
| kubectl get pods -n kube-system | Lists system Pods in the kube-system namespace. |

The kubeconfig contains highly privileged cluster credentials. Do not share it. If a different existing cluster config exists, preserve it and use a separate kubeconfig file rather than overwriting it.

Expected immediately after init: master may be NotReady, and CoreDNS may be Pending because Pod networking is not installed. The API server and other control-plane static Pods should function.

## 14. Worker nodes only — Join the cluster

On MASTER, if you need the current join command, generate a fresh token and print the full command:

```bash
sudo kubeadm token create --print-join-command
```

- kubeadm token create creates a bootstrap token (normally valid 24 hours).
- --print-join-command includes the API endpoint, token and CA certificate hash required by the joining node.

Copy the actual command into each worker's SSH terminal. Prefix sudo and append the explicit containerd socket:

```bash
sudo kubeadm join MASTER_PRIVATE_IP:6443 --token ACTUAL_TOKEN \
  --discovery-token-ca-cert-hash sha256:ACTUAL_CA_HASH \
  --cri-socket unix:///run/containerd/containerd.sock
```

This is a template, not a runnable command: use the actual endpoint, token and hash printed on your master. Do not use the source file's sample credentials.

 | Argument | Explanation |
 |---|---|
 | kubeadm join | Discovers the control plane, registers the worker, creates kubelet configuration and bootstraps node credentials. |
 | MASTER_PRIVATE_IP:6443 | Reachable private API-server endpoint. |
 | --token | Short-lived credential used during node bootstrap. |
 | --discovery-token-ca-cert-hash | Verifies the cluster CA public-key fingerprint, helping ensure you join the intended cluster. |
 | --cri-socket | Selects the local containerd CRI socket. |

Do not run kubeadm init on workers. Do not copy admin.conf to them just to join.

On MASTER:

```bash
kubectl get nodes -o wide
```

You should see master, worker1 and worker2. They may remain NotReady until Calico is ready. The ROLES column for normal worker nodes may show <none>; this is normal, not a joining failure.

## 15. Master only — Install Calico Container Network Interface (CNI)

> **Related lab:** Continue with the architecture observation in [Lab 05 - Kubernetes architecture](Lab_05_Exploring_Kubernetes_Architecture.md); Calico policy enforcement is covered in [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md).

### Why is CNI needed?

Kubernetes provides a Pod network model, but kubeadm does not automatically install the network plugin. The CNI configures Pod interfaces, IP addresses and connectivity. Calico also provides network policy enforcement.

The source notes use Calico v3.31.3 and its raw manifest. This revised lab uses the same manifest-based installation method but pins Calico v3.33.1, whose documented tested Kubernetes versions include v1.35. The Calico operator is preferred for new production deployments, but the manifest is kept for this simple three-node teaching exercise.

Do not install a second CNI on a cluster that already has one.

```bash
cd "$HOME"
curl -fL https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/calico.yaml -o calico.yaml
ls -lh calico.yaml
grep -n -A 4 -B 4 CALICO_IPV4POOL_CIDR calico.yaml
```

- curl -fL fails on HTTP errors and follows redirects; -o saves the versioned file locally.
- Inspect the manifest before applying it. It includes cluster resources, system workloads, CNI installation and permissions.
- The original Pod CIDR 192.168.0.0/16 is retained. For a different CIDR, configure the Calico IP pool to match your chosen kubeadm Pod network; the kubeadm-aware manifest can detect it from cluster configuration. Verify the resulting IP pool rather than assuming it.

```bash
kubectl apply -f calico.yaml
kubectl get pods -n kube-system -o wide
kubectl get nodes -o wide
```

kubectl apply submits or updates the resources declared in the YAML through the API server. Kubernetes then schedules Calico components, which install CNI configuration and make Pod networking available across nodes.

Allow a few minutes for image downloads and startup. The master control-plane taint does not need to be removed. System networking agents use suitable tolerations.

Monitor until the nodes are Ready:

```bash
kubectl get nodes -w
```

Press Ctrl+C to stop watching (it does not stop Kubernetes). Then:

```bash
kubectl wait --for=condition=Ready nodes --all --timeout=300s
kubectl get pods -n kube-system -o wide
kubectl get ippools.crd.projectcalico.org
```

The wait command waits up to five minutes for all registered nodes to become Ready; if it times out, diagnose rather than repeatedly applying the CNI. The IP pool output should show the intended Pod CIDR. If networking resources are still starting, wait for them as needed.

## 16. Explore the system Pods and components

```bash
kubectl get pods -n kube-system -o wide
kubectl get daemonsets -n kube-system
kubectl get deployments -n kube-system
sudo ls /etc/kubernetes/manifests
```

Illustrative names and placement (suffixes, ReplicaSet hashes and counts vary):

| Component | Typical placement | Purpose |
|---|---|---|
| kube-apiserver-master | Master | HTTP API front door; authentication, authorization, admission and cluster object access. |
| etcd-master | Master | Distributed key-value datastore storing Kubernetes cluster state. In this lab it is a single local member. |
| kube-controller-manager-master | Master | Runs reconciliation controllers that help match actual state to declared desired state (e.g. replicas and node lifecycle). |
| kube-scheduler-master | Master | Selects a suitable node for an unscheduled Pod based on constraints and available resources. |
| kube-proxy-... | Usually one per node | Implements Kubernetes Service traffic routing using host networking rules in this default kubeadm cluster. |
| coredns-... | Scheduled on available nodes, normally two replicas in default kubeadm | Resolves Kubernetes Service DNS names so workloads can find each other. |
| calico-node-... | Usually one per Linux node | Configures network connectivity, routing and network policy through Calico. |
| calico-kube-controllers-... | Scheduled deployment | Runs Calico control logic that reconciles networking and policy state. |

The first four are static Pods on the master. Their manifests live in /etc/kubernetes/manifests and kubelet supervises them. Their mirrored API-server objects make them visible in kubectl output.

kube-proxy and calico-node normally run as DaemonSets, so Kubernetes places an instance on each eligible node. CoreDNS and Calico controllers are typically Deployments with ReplicaSets.

What does NOT appear as its own normal Kubernetes Pod:

- kubelet: host systemd service, not a normal Pod.
- containerd: host systemd service.
- Docker Engine: an existing host service on master, not the Kubernetes runtime interface.
- pause infrastructure containers: CRI-managed Pod sandbox internals.

Explore processes and runtime on each node:

```bash
sudo systemctl status kubelet --no-pager
sudo crictl pods
sudo crictl ps
sudo crictl images
```

crictl pods lists Pod sandboxes known to that node's runtime; crictl ps lists runtime containers, and crictl images lists available CRI images. kubectl talks to the cluster API, but crictl talks directly to the local runtime: useful when troubleshooting a node.

## 17. Verify a working three-node cluster

> **Related lab:** The test uses Pods, Services and DNS briefly; the full exercises are [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md), [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) and [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md). Do not require these later labs before cluster setup.

### Step 1: Check nodes and components

On MASTER:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl cluster-info
kubectl version
```

Expected: three Ready nodes; core system Pods running and ready; client and server versions in the v1.35 family. Completed init containers or completed Jobs are normal.

### Step 2: Test scheduling, cross-node Pod networking, Service routing and DNS

Create a separate namespace for the smoke test:

```bash
kubectl create namespace cka-smoke
nano cluster-smoke.yaml
```

Paste the following YAML. It uses nodeName to deliberately place the two small test Pods on different workers for a networking test. Normally, allow the scheduler to select nodes via appropriate scheduling constraints rather than setting nodeName.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: cka-smoke
  labels:
    app: web
spec:
  nodeName: worker1
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: cka-smoke
spec:
  nodeName: worker2
  containers:
    - name: busybox
      image: busybox:1.37
      command: ["sleep", "3600"]
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: cka-smoke
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

Save and apply:

```bash
kubectl apply -f cluster-smoke.yaml
kubectl wait --for=condition=Ready pod --all -n cka-smoke --timeout=180s
kubectl get pods -n cka-smoke -o wide
kubectl get svc -n cka-smoke
kubectl get endpointslices -n cka-smoke
```

- Pod resources define containers; nodeName is deliberately used to force cross-worker placement in this diagnostic.
- Service is an internal ClusterIP resource that matches Pods through the app: web label; it does not publish an EC2 public port.
- EndpointSlices show backend IP/port information used to route Service traffic.
- wait confirms both Pods are ready.

Test DNS and HTTP from worker2's client to worker1's web Pod:

```bash
kubectl exec -n cka-smoke client -- nslookup web-service
kubectl exec -n cka-smoke client -- wget -qO- http://web-service
```

Expected: DNS resolves the Service name and wget prints Nginx welcome HTML.

To test direct Pod-to-Pod connectivity, copy web's Pod IP from kubectl get pods -n cka-smoke -o wide:

```bash
kubectl exec -n cka-smoke client -- wget -T 3 -qO- http://WEB_POD_IP
```

Replace WEB_POD_IP with the actual value. Both HTTP tests check connectivity; the Service test additionally checks ClusterIP and DNS behavior.

To test ordinary scheduler behavior separately:

```bash
kubectl create deployment scheduler-test --image=nginx:alpine -n cka-smoke
kubectl rollout status deployment/scheduler-test -n cka-smoke --timeout=180s
kubectl get pods -n cka-smoke -o wide
```

This deployment has no nodeName. Observe the node selected by the scheduler. The master is normally tainted against ordinary workloads.

Cleanup only the demo namespace:

```bash
kubectl delete namespace cka-smoke
```

This deletes smoke-test resources; it does not remove the cluster. Keep the three-node cluster for subsequent CKA labs.

## 18. Common troubleshooting scenarios

| Symptom | First check and explanation |
|---|---|
| kubeadm preflight reports insufficient memory/CPU | free -h; nproc; use adequate worker/control-plane VM sizes rather than ignore errors. |
| kubelet rejects swap | swapon --show; disable swap persistently as described. |
| containerd refuses to start | sudo journalctl -u containerd -n 50 --no-pager; check TOML syntax/duplicate keys. |
| CRI v1 runtime API not implemented | sudo crictl info; sudo ctr plugins ls; check disabled_plugins and runtime version. |
| Warning that sandbox image differs | Run kubeadm config images list with the exact installed version; edit the correct config table and restart runtime. |
| kubelet repeatedly restarts before init/join | Expected until kubeadm supplies configuration; check after initialization. |
| kubelet repeatedly restarts after init/join | sudo journalctl -u kubelet -n 80 --no-pager; check cgroups, runtime, kubelet config and connectivity. |
| Worker cannot join API | Verify master private IP, security group self-reference, routes, tcp/6443 and API availability. |
| Token expired or invalid | On master, sudo kubeadm token create --print-join-command; use new actual command. |
| kubectl refuses connection or points to localhost:8080 | Check kubeconfig, correct user, master API health; do not run kubectl under sudo unnecessarily. |
| Node remains NotReady | kubectl describe node NODE; inspect CNI readiness, containerd and kubelet. |
| CoreDNS Pending | Check node Ready, Pod scheduling/events, CNI installed and available memory. |
| Calico Pods CrashLoopBackOff | kubectl get pods -n kube-system -o wide; kubectl describe pod NAME -n kube-system; kubectl logs NAME -n kube-system; inspect networking and CNI config. |
| ImagePullBackOff | kubectl describe pod NAME -n NAMESPACE; verify registry access, image tag and DNS. |
| Same-node HTTP works but cross-node fails | Check Calico node health, IP pools, AWS source/destination check and security-group rules for IPIP/BGP; inspect host routing and firewall. |
| Docker still runs but Kubernetes workloads unavailable | Docker and CRI have different interfaces and image/container visibility; use crictl info and kubelet logs. |
| Docker sees different images than crictl | Expected: Docker and Kubernetes may use separate runtime namespaces/stores; do not rely on docker images for Kubernetes verification. |

Useful diagnostic commands:

```bash
# On any affected node:
sudo systemctl status containerd --no-pager
sudo crictl info
sudo ctr plugins ls
sudo journalctl -u containerd -n 50 --no-pager
sudo journalctl -u kubelet -n 80 --no-pager
ip route

# Master:
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

Replace NODE, NAME and NAMESPACE with actual values.

### If you must rebuild (instructor-guided only)

kubeadm reset is destructive to the targeted node's Kubernetes configuration and, for this single control-plane setup, can destroy its local cluster state. Do not use it for ordinary troubleshooting or on a cluster you intend to retain.

If you intentionally need to discard a failed fresh installation, use kubeadm reset on the specific intended node with the containerd socket. kubeadm reset does not automatically clean every CNI configuration, iptables rule or kubeconfig. Review those separately with the instructor. Since Docker is also present on master, never flush all firewall rules or remove containerd/Docker data directories as a generic fix.

## 19. Review checklist

- [ ] Three EC2 instances, adequate RAM/CPU, private connectivity.
- [ ] Unique names master, worker1 and worker2.
- [ ] Swap disabled; required kernel modules loaded; IPv4 forwarding enabled.
- [ ] Existing containerd.io retained on master; containerd installed on fresh workers only.
- [ ] Kubernetes v1.35 packages installed on all three, same patch where possible.
- [ ] Correct pause image discovered through kubeadm for the installed version.
- [ ] CRI enabled and SystemdCgroup = true with the correct containerd configuration format.
- [ ] containerd healthy and crictl info shows RuntimeReady.
- [ ] Master initialized, kubeconfig secured, workers joined.
- [ ] Calico installed; all nodes Ready; expected system Pods healthy.
- [ ] DNS, Service traffic and direct cross-worker Pod traffic tested.
- [ ] Demo namespace removed; cluster retained for future labs.

## 20. Knowledge check

1. Why do we not install Ubuntu containerd again on the Docker master?
2. Why do fresh workers not require Docker Engine?
3. What is the difference between kubeadm, kubelet and kubectl?
4. Why are swap, kernel modules and sysctl parameters configured?
5. Why should kubelet and containerd use the same cgroup driver?
6. How do you find the exact pause image version for Kubernetes?
7. Why can containerd 2.x use a different pause configuration key from 1.x?
8. Why can nodes remain NotReady before installing Calico?
9. What creates and manages Pods such as kube-apiserver versus calico-node?
10. Why does a worker join using the private API-server address and CA fingerprint?

Answers:
1. Docker's containerd.io already provides the runtime; separate Ubuntu packages can conflict.
2. Kubernetes uses containerd's CRI, not Docker Engine.
3. Bootstrap utility, node agent, API CLI.
4. Predictable resource management, container layered filesystem and required network processing/forwarding.
5. Consistent resource-group management on a systemd Linux host.
6. kubeadm config images list --kubernetes-version "$(kubeadm version -o short)" | grep '/pause:'
7. Configuration format version 3 changed plugin names and image configuration structure.
8. CNI hasn't configured Pod networking.
9. Control plane uses kubelet-supervised static Pods; per-node networking agents are generally DaemonSets.
10. Reachability and secure discovery of the intended cluster.

## References

Source: KUBE CLUSTER SETUP v1.35.txt (provided training setup). Adjustments: existing master runtime retained, worker RAM recommendation increased, kubeadm installed before querying its pause requirement, version-aware containerd configuration, current tested Calico manifest release, secure private-network bootstrap and additional validation.

Official documentation:
- https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- https://v1-35.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/
- https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
- https://v1-35.docs.kubernetes.io/docs/reference/setup-tools/kubeadm/generated/kubeadm_config/kubeadm_config_images_list/
- https://v1-35.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/configure-cgroup-driver/
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements
- https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises
- https://docs.tigera.io/calico/latest/reference/public-cloud/aws

