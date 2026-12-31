# Kubernetes and CKA Lab Library

Hands-on participant reference for Docker and Kubernetes. The original Lab 01–28 identifiers remain unchanged. Folders group related concepts; numbers identify guides, not a mandatory chronological order. Each guide lists required preparation and links to related exercises.

## Browse by topic

### Docker foundations

- [Lab 01 - Docker containers](00-docker-foundations/Lab_01_Docker_Containers.md)
- [Lab 02 - Docker images and Dockerfile](00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md)
- [Lab 03 - Docker networking and volumes](00-docker-foundations/Lab_03_Docker_Networking_and_Volumes.md)

### Cluster architecture and installation

- [Lab 04 - Kubeadm cluster setup](01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md)
- [Lab 05 - Kubernetes architecture](01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md)
- [Lab 24 - Advanced architecture and high availability](01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md)

### Workloads, configuration and scheduling

- [Lab 06 - Pods](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md)
- [Lab 07 - ReplicaSets and Deployments](02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md)
- [Lab 08 - Advanced scheduling and DaemonSets](02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md)
- [Lab 09 - Resource management and autoscaling](02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md)
- [Lab 10 - ConfigMaps and Secrets](02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md)
- [Lab 18 - StatefulSets, Jobs and CronJobs](02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md)

### Services and networking

- [Lab 11 - Services](03-services-and-networking/Lab_11_Kubernetes_Services.md)
- [Lab 12 - CoreDNS and Kubernetes DNS](03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md)
- [Lab 13 - Network Policies](03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md)
- [Lab 15 - Ingress with NGINX and Helm](03-services-and-networking/Lab_15_Ingress_with_NGINX_and_Helm.md)
- [Lab 16 - Gateway API](03-services-and-networking/Lab_16_Gateway_API.md)

### Storage

- [Lab 17 - StorageClass, PV and PVC](04-storage/Lab_17_StorageClass_PV_and_PVC.md)

### Packaging and API extensions

- [Lab 14 - Helm and Kustomize](05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md)
- [Lab 21 - CRDs and Operators](05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md)

### Security and access

- [Lab 19 - ServiceAccounts and RBAC](06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md)
- [Lab 20 - SecurityContext and Pod Security Admission](06-security-and-access/Lab_20_SecurityContext_and_Pod_Security_Admission.md)

### Cluster operations and troubleshooting

- [Lab 22 - Prometheus and Grafana](07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md)
- [Lab 23 - Cluster maintenance](07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md)
- [Lab 25 - etcd backup and restoration](07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md)
- [Lab 26 - Kubeadm cluster upgrade](07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md)
- [Lab 27 - Kubernetes troubleshooting](07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md)

### Exam practice

- [Lab 28 - CKA mock examination](08-exam-practice/Lab_28_CKA_Mock_Examination.md)

## How the topics connect

Use these paths when revisiting a specific skill. Follow the prerequisite section of each guide; skip optional exercises unless needed.

- **Runtime to Kubernetes workload:** [Lab 01](00-docker-foundations/Lab_01_Docker_Containers.md) -> [Lab 02](00-docker-foundations/Lab_02_Docker_Images_and_Dockerfile.md) -> [Lab 03](00-docker-foundations/Lab_03_Docker_Networking_and_Volumes.md) -> [Lab 04](01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) -> [Lab 05](01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) -> [Lab 06](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) -> [Lab 07](02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md)
- **Placement and scaling:** [Lab 06](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) -> [Lab 07](02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) -> [Lab 08](02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) -> [Lab 09](02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md)
- **Persistent state and stable identity:** [Lab 06](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) -> [Lab 11](03-services-and-networking/Lab_11_Kubernetes_Services.md) -> [Lab 12](03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) -> [Lab 17](04-storage/Lab_17_StorageClass_PV_and_PVC.md) -> [Lab 18](02-workloads-and-scheduling/Lab_18_StatefulSets_Jobs_and_CronJobs.md)
- **HTTP routing and Gateway API:** [Lab 06](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) -> [Lab 07](02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) -> [Lab 11](03-services-and-networking/Lab_11_Kubernetes_Services.md) -> [Lab 12](03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) -> [Lab 14](05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) -> [Lab 15](03-services-and-networking/Lab_15_Ingress_with_NGINX_and_Helm.md) -> [Lab 19](06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) -> [Lab 21](05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md) -> [Lab 16](03-services-and-networking/Lab_16_Gateway_API.md)
- **Access control and extensions:** [Lab 05](01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) -> [Lab 06](02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) -> [Lab 10](02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) -> [Lab 19](06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) -> [Lab 20](06-security-and-access/Lab_20_SecurityContext_and_Pod_Security_Admission.md) -> [Lab 21](05-packaging-and-api-extension/Lab_21_CRDs_and_Operators.md)
- **Operations and recovery:** [Lab 05](01-cluster-architecture-and-installation/Lab_05_Exploring_Kubernetes_Architecture.md) -> [Lab 08](02-workloads-and-scheduling/Lab_08_Advanced_Scheduling_and_DaemonSets.md) -> [Lab 17](04-storage/Lab_17_StorageClass_PV_and_PVC.md) -> [Lab 23](07-cluster-operations-and-troubleshooting/Lab_23_Cluster_Maintenance.md) -> [Lab 24](01-cluster-architecture-and-installation/Lab_24_Advanced_Architecture_and_High_Availability.md) -> [Lab 25](07-cluster-operations-and-troubleshooting/Lab_25_etcd_Backup_and_Restoration.md) -> [Lab 26](07-cluster-operations-and-troubleshooting/Lab_26_Kubeadm_Cluster_Upgrade.md) -> [Lab 27](07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md)
- **Monitoring and incidents:** [Lab 09](02-workloads-and-scheduling/Lab_09_Resource_Management_and_Autoscaling.md) -> [Lab 10](02-workloads-and-scheduling/Lab_10_ConfigMaps_and_Secrets.md) -> [Lab 11](03-services-and-networking/Lab_11_Kubernetes_Services.md) -> [Lab 14](05-packaging-and-api-extension/Lab_14_Helm_and_Kustomize.md) -> [Lab 19](06-security-and-access/Lab_19_ServiceAccounts_and_RBAC.md) -> [Lab 22](07-cluster-operations-and-troubleshooting/Lab_22_Monitoring_with_Prometheus_and_Grafana.md) -> [Lab 27](07-cluster-operations-and-troubleshooting/Lab_27_Kubernetes_Troubleshooting.md)

In particular, study the CRD and reconciliation exercises of Lab 21 before installing Gateway API in Lab 16. Lab 21 does not require Gateway API already installed. The optional operator exercise can be skipped.

For the small EC2 cluster, clean completed demo workloads; do not retain cloud storage, extra controllers, or monitoring stacks unless an exercise specifically requires them. Live recovery, upgrades and billable AWS resources require instructor approval.

## Existing course resources

[notes and diagrams](https://excalidraw.com/#json=gxJWIZr6cmjutZ-HNMVXJ,xPxoN9c0Xlx6uuwCeVFCUg)  
[etherpad](https://etherpad.opendev.org/p/r.ef69ea8877e4905f9324a44a20dc2522)   
[playground](https://killercoda.com/playgrounds/)  
[docker documentation](https://docs.docker.com/c/dev/)  
[kubernetes documentation](https://kubernetes.io/docs/concepts)
