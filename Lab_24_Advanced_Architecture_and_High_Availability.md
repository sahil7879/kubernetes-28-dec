# Lab 24 — Advanced Kubernetes Architecture and High Availability

## Overview
Existing cluster: one control plane and two workers; it cannot provide highly available API/etcd. Use read-only investigation plus architecture design. Actual HA build is instructor-only on separate, budget-approved infrastructure. Never promote 1 GiB t3.micro workers into control planes or change the existing API endpoint in place.

## Exercise 1 — Inspect control-plane responsibilities
~~~bash
kubectl get pods -n kube-system -o wide
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
sudo ls -l /etc/kubernetes/manifests
sudo grep -E -- '--advertise-address|--etcd-servers|--secure-port' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep -E -- '--listen-client-urls|--initial-cluster|--data-dir' /etc/kubernetes/manifests/etcd.yaml
~~~
Static Pod manifests are read by kubelet; mirror Pods appear in API. API server authenticates/authorizes/admission, stores state in etcd. Scheduler chooses hosts; controller manager reconciles; kubelet starts Pods through containerd. Do not edit these manifests now.

~~~bash
kubectl get leases -n kube-system
kubectl get cm kubeadm-config -n kube-system -o yaml
sudo crictl ps
~~~
Leases coordinate leader election (scheduler/controller-manager); in HA multiple instances can exist but one leader acts for leader-elected controllers. API servers can serve concurrently. kubeadm-config records cluster configuration.

## Exercise 2 — Interfaces
~~~bash
sudo crictl info
kubectl get ds -A
kubectl get csidrivers
kubectl get storageclass
~~~
CRI is kubelet/runtime interface; CNI provides Pod connectivity (Calico), CSI provides storage driver interface. CSI driver resources may be absent after storage cleanup. kube-proxy rules or a CNI replacement provide service routing. Inspect actual objects; do not assume cloud integration.

## Exercise 3 — Architecture comparison
Single master:
~~~text
kubectl/worker --> API server --> single etcd
                    | 
              scheduler + controllers
~~~
Stacked HA:
~~~text
clients/workers --> private TCP load balancer :6443
                       |       |       |
                       CP1     CP2     CP3
                       etcd1   etcd2   etcd3
                    (replicated quorum)
~~~
External etcd: three API control planes plus separately managed odd-numbered etcd members, with TLS and connectivity. A three-member etcd cluster tolerates one member loss; five tolerate two. Two members cannot tolerate one loss and maintain majority. Worker redundancy does not make API highly available. Existing running workloads may continue briefly when API unavailable, but scheduling and changes fail.

## Exercise 4 — Instructor design / optional separate HA build
Use three fresh control-plane VMs of at least kubeadm minimum (2 vCPU / 2 GiB RAM; prefer t3.medium for class) and adequate workers. Obtain budget and permission before EC2 provisioning. Configure private TCP load balancer with stable private DNS endpoint port 6443, targets all control plane private IPs, appropriate health checks. Allow required private cluster traffic only, not world-open 2379/2380 or 6443. Verify each VM prerequisites from Lab 4, same compatible kubeadm/kubelet/containerd and CNI. Do not run on existing master. Set ENDPOINT to real private LB DNS name and port.
~~~bash
# On first NEW control plane only:
sudo kubeadm init --control-plane-endpoint "PRIVATE_LB_DNS:6443" --upload-certs --pod-network-cidr=192.168.0.0/16
~~~
Use CIDR compatible with your chosen Calico install and not overlapping VPC. Save the generated control-plane join commands securely; upload-certs key is sensitive and temporary. Configure kubectl as Lab 4, apply matching Calico version. On next fresh control planes run generated kubeadm join command with --control-plane and --certificate-key; on workers run worker join command. Add one control plane at a time, confirm ready and etcd healthy. Validate:
~~~bash
kubectl get nodes
kubectl get pods -n kube-system -o wide
kubectl get --raw='/readyz?verbose'
kubectl get leases -n kube-system
~~~
An LB is for API endpoint, not workload Service LoadBalancer integration; self-managed AWS cluster still needs explicit cloud integration for cloud resources. Test failover ONLY in a disposable separate cluster with instructor and verified quorum, backup and load balancer. Do not stop control planes on classroom cluster.

## Practice
Draw both HA layouts, identify quorum, explain controlPlaneEndpoint vs advertiseAddress, identify three static manifests and etcd endpoints, compare CRI/CNI/CSI. If actual HA lab built, instructor terminates only approved dedicated resources after class, checks disks and LB costs separately.

References: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/ ; https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/

