# Lab 03 — Docker Networking and Volumes

**Level:** Beginner to intermediate  
**Environment:** Ubuntu 24.04 LTS on AWS EC2, Docker Engine installed  
**Objective:** Enable communication between containers, understand network isolation and published ports, and persist application data independently of container lifecycles.

Run commands on the Ubuntu host unless explicitly stated otherwise. Use a dedicated training VM and unused lab names/ports. The examples assume standard rootful Docker on Linux with default bridge-network configuration. Custom firewalls and rootless configurations may change behavior. Internet access is required to obtain images.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 01 - Docker containers](Lab_01_Docker_Containers.md) — Container lifecycle and exec.
- [Lab 02 - Docker images and Dockerfile](Lab_02_Docker_Images_and_Dockerfile.md) — Image tags and Dockerfile basics.

**Related topics / optional prerequisites:**

- [Lab 04 - Kubeadm cluster setup](../01-cluster-architecture-and-installation/Lab_04_Kubernetes_v1.35_Cluster_Setup.md) — Cluster runtime and CNI setup.
- [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md) — Service routing and stable endpoints.
- [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) — Cluster DNS.
- [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md) — Pod network isolation.
- [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md) — Kubernetes persistent volumes.

[Back to the lab library](../README.md)

## Part A — Docker Networking

> **Related lab:** The Kubernetes equivalents are explained in [Lab 11 - Services](../03-services-and-networking/Lab_11_Kubernetes_Services.md), [Lab 12 - CoreDNS and Kubernetes DNS](../03-services-and-networking/Lab_12_CoreDNS_and_Kubernetes_DNS.md) and [Lab 13 - Network Policies](../03-services-and-networking/Lab_13_Kubernetes_Network_Policies.md).

## 1. Why do we need networking?

A typical application has a frontend, API and database. They may be separate containers.

```text
Browser --> published host port --> [Frontend] --> [API] --> [Database]
                                      Docker container networks
```

Containers need to exchange traffic, but a database usually should not be directly exposed to the internet. Networks allow us to group workloads and control connectivity.

A container typically has its own network namespace, IP addresses, interfaces, routing table and loopback interface.

```bash
docker network ls
```

| Driver | Purpose |
|---|---|
| bridge | Network for containers on the same Docker host. |
| host | Shares the Linux host's network namespace. |
| none | Only loopback; no normal external network access. |
| overlay | Multi-host container networking, typically with Docker Swarm. |
| macvlan | Gives containers their own MAC addresses on a supported physical network. |
| ipvlan | Alternative direct connection to an underlying network. |

We focus on bridge, host and none. Multi-host overlays and direct Layer 2 integration are not required on our EC2 lab.

## 2. Lab A — Default bridge network and container IP addresses

### Step 1: Examine the host

```bash
ip addr
ip route
docker network inspect bridge
```

ip addr lists host interfaces (typically docker0 for the default bridge), ip route lists routes, and docker network inspect displays network metadata, subnet, gateway and connected containers. Do not assume a fixed Docker subnet.

### Step 2: Run two containers on the default bridge

```bash
docker run -d --name lab3-default-web nginx:alpine
docker run -d --name lab3-default-client busybox:1.37 sleep 3600
docker network inspect bridge
docker ps
```

Without --network, Docker uses its default bridge. BusyBox provides a small collection of Linux tools such as sh, wget, ping and ip. sleep 3600 keeps the client running for an hour. If it expires during training, use docker start to restart it.

### Step 3: Test communication by IP

```bash
docker inspect lab3-default-web
docker inspect --format '{{.NetworkSettings.Networks.bridge.IPAddress}}' lab3-default-web
docker exec lab3-default-client ip addr
docker exec lab3-default-client ip route
```

Copy the IP printed by inspect. Replace WEB_IP below with that actual IP:

```bash
docker exec lab3-default-client ping -c 2 WEB_IP
docker exec lab3-default-client wget -T 3 -qO- http://WEB_IP
```

- ping -c 2: send two ICMP echo requests.
- wget -T 3: use a short network timeout.
- -qO-: suppress progress and print the downloaded content to the terminal.

Expected: Nginx welcome-page HTML. If ping is blocked, HTTP remains the important service-level test.

Try using the container name:

```bash
docker exec lab3-default-client wget -T 3 -O- http://lab3-default-web
```

Expected under normal default-bridge settings: name resolution fails. Default bridge does not normally provide automatic DNS for container names. Hardcoding IP addresses is inconvenient because they can change.

Clean up only these containers:

```bash
docker stop lab3-default-web lab3-default-client
docker rm lab3-default-web lab3-default-client
```

## 3. Lab B — User-defined bridge network and automatic DNS

### Step 1: Create the network

```bash
docker network create lab3-app-net
docker network ls
docker network inspect lab3-app-net
```

docker network create uses the bridge driver by default; Docker chooses subnet/gateway settings unless specified. You can explicitly select --driver bridge.

### Step 2: Attach containers when creating them

```bash
docker run -d --name lab3-web --network lab3-app-net nginx:alpine
docker run -d --name lab3-client --network lab3-app-net busybox:1.37 sleep 3600
docker network inspect lab3-app-net
```

--network selects the network to join.

### Step 3: Communicate by name instead of IP

```bash
docker exec lab3-client ping -c 2 lab3-web
docker exec lab3-client wget -T 3 -qO- http://lab3-web
```

Docker's embedded DNS resolves lab3-web within the user-defined network. HTTP uses internal port 80. No published host port is required for same-network communication.

Open a shell to examine the network namespace:

```bash
docker exec -it lab3-client sh
```

Inside:

```bash
ip addr
ip route
cat /etc/resolv.conf
wget -qO- http://lab3-web
exit
```

On standard Docker user-defined networks, /etc/resolv.conf commonly shows embedded DNS at 127.0.0.11.

| Feature | Default bridge | User-defined bridge |
|---|---|---|
| Created automatically | Yes | No; create explicitly. |
| DNS by container name | Normally no (legacy links are an exception). | Yes. |
| Application separation | All default containers share it. | Create separate networks per application. |
| Recommended for related same-host containers | Less flexible. | Yes. |

## 4. Lab C — Network isolation, connect and disconnect

Create another network and client:

```bash
docker network create lab3-other-net
docker run -d --name lab3-outsider --network lab3-other-net busybox:1.37 sleep 3600
docker exec lab3-outsider wget -T 3 -O- http://lab3-web
```

Expected: name lookup fails.

For a separate IP-level test, find lab3-web's IP address in docker inspect lab3-web under NetworkSettings > Networks > lab3-app-net > IPAddress. Replace WEB_IP:

```bash
docker exec lab3-outsider wget -T 3 -O- http://WEB_IP
```

Standard Docker bridge isolation blocks direct traffic from this other bridge. Custom routing/firewall settings can change the outcome.

### Connect the running container to the app network

```bash
docker network connect lab3-app-net lab3-outsider
docker network inspect lab3-app-net
docker exec lab3-outsider wget -T 3 -qO- http://lab3-web
```

The outsider now belongs to both networks and can access the web server.

### Disconnect again

```bash
docker network disconnect lab3-app-net lab3-outsider
docker network inspect lab3-app-net
docker exec lab3-outsider wget -T 3 -O- http://lab3-web
```

Expected: name resolution fails again.

Real-world architecture: frontend and API share one network; API and database share another. Frontend need not directly join the database network. An API on both networks communicates on each through its application logic.

Optional network alias (a friendly network-scoped name):

```bash
docker network connect --alias extra-client lab3-app-net lab3-outsider
docker exec lab3-client ping -c 2 extra-client
docker network disconnect lab3-app-net lab3-outsider
```

## 5. Lab D — Port publishing and localhost

```bash
docker run -d --name lab3-published --network lab3-app-net -p 127.0.0.1:8087:80 nginx:alpine
docker port lab3-published
curl http://127.0.0.1:8087
```

```text
Host: 127.0.0.1:8087 ---> lab3-published:80
                                  ^
                                  |
                       Client on lab3-app-net
```

Host clients use port 8087; containers on the same network use the container's internal port 80.

```bash
docker exec lab3-client wget -T 3 -qO- http://lab3-published:80
docker exec lab3-client wget -T 3 -O- http://127.0.0.1:8087
```

First succeeds; second normally fails. Inside the bridge client, localhost refers to that client itself.

- -p HOST_IP:HOST_PORT:CONTAINER_PORT publishes a port.
- -p 8087:80 without an address normally publishes on all host interfaces, subject to Docker settings.
- EXPOSE in a Dockerfile is metadata; it does not publish a port.
- Multiple containers can listen on internal port 80, but cannot ordinarily publish the same host IP/port combination.

We deliberately use the host loopback address. If curl is absent, install it on Ubuntu using sudo apt update and sudo apt install -y curl.

Optional Windows browser access using your existing EC2 SSH credentials:

```powershell
ssh -i "C:\path\key.pem" -L 8087:127.0.0.1:8087 ubuntu@EC2_PUBLIC_IP
```

Keep SSH open and browse http://localhost:8087. No separate public inbound security group rule is needed for the lab port.

## 6. Lab E — Host and none networking

Host mode on Linux:

```bash
docker run --rm --network host busybox:1.37 ip addr
ip addr
docker run --rm --network host busybox:1.37 wget -T 3 -qO- http://127.0.0.1:8087
```

Compare interfaces; the host-networked container also reaches the published page through host loopback. Host networking does not provide a separate container network namespace. Published ports (-p) are ignored with host mode. An application can occupy host ports and isolation is reduced.

None mode:

```bash
docker run --rm --network none busybox:1.37 ip addr
docker run --rm --network none busybox:1.37 ip route
```

Expected: loopback interface but no ordinary external interface or default route. Useful for intentionally isolated offline tasks.

## 7. Lab F — Remove networks safely

Attempt to remove the network while containers are connected:

```bash
docker network rm lab3-app-net
```

Expected: Docker refuses due to active endpoints.

```bash
docker stop lab3-web lab3-client lab3-outsider lab3-published
docker rm lab3-web lab3-client lab3-outsider lab3-published
docker network rm lab3-app-net lab3-other-net
docker network ls
```

Do not remove built-in networks or run broad network prune commands on shared VMs without authorization.

## Part B — Docker Volumes and Persistent Storage

> **Related lab:** After this exercise, compare Docker mounts with the lifecycle and binding of Kubernetes PVs/PVCs in [Lab 17 - StorageClass, PV and PVC](../04-storage/Lab_17_StorageClass_PV_and_PVC.md).

## 8. Why do we need volumes?

Container writable-layer data survives stop/start but is removed when the container is removed. Databases, uploaded files and other persistent application data should have an independent lifecycle.

```text
Container A ----> [ Named volume: persistent data ]
                         ^
                         |
Container B -------------+  (replacement for A)
```

| Storage | Location | Survives removal of container? |
|---|---|---|
| Writable container layer | Container-specific Docker storage. | No. |
| Named volume | Docker-managed data, referenced by name. | Yes, unless volume/backing storage is deleted. |
| Bind mount | User-selected host file/directory. | Yes, unless host data is lost/deleted. |
| tmpfs | Memory-backed filesystem. | No; lost when stopped/unmounted. |

Local named volumes are not automatic backups or shared storage across EC2 machines. Durability depends on the backing storage.

## 9. Lab G — Observe data loss without a volume

```bash
docker run -it --name lab3-no-volume busybox:1.37 sh
```

Inside:

```bash
mkdir -p /data
echo "Important order data" > /data/orders.txt
cat /data/orders.txt
exit
```

On host:

```bash
docker start -ai lab3-no-volume
```

Inside:

```bash
cat /data/orders.txt
exit
```

File survives stop/start. Now remove the container:

```bash
docker rm lab3-no-volume
docker run --rm busybox:1.37 ls /data/orders.txt
```

Expected: No such file or directory. The new container comes from the unchanged image.

## 10. Lab H — Create and mount a named volume

```bash
docker volume create lab3-orders
docker volume ls
docker volume inspect lab3-orders
```

Inspect shows Name, Driver (usually local), Scope and Mountpoint. Docker manages that host path; do not modify its internal directories directly.

### Write data

```bash
docker run -it --name lab3-writer -v lab3-orders:/data busybox:1.37 sh
```

-v VOLUME_NAME:CONTAINER_PATH mounts the volume read-write by default.

Inside:

```bash
echo "ORDER-101,500" > /data/orders.csv
echo "ORDER-102,750" >> /data/orders.csv
cat /data/orders.csv
exit
```

On host:

```bash
docker inspect lab3-writer
docker rm lab3-writer
docker volume ls
```

Look for Mounts in inspect. Container was removed, but volume remains.

### Attach a replacement

```bash
docker run --rm -v lab3-orders:/data busybox:1.37 cat /data/orders.csv
```

Expected:

```text
ORDER-101,500
ORDER-102,750
```

Append using a different temporary container:

```bash
docker run --rm -v lab3-orders:/data busybox:1.37 sh -c 'echo "ORDER-103,900" >> /data/orders.csv'
docker run --rm -v lab3-orders:/data busybox:1.37 cat /data/orders.csv
```

sh -c executes the quoted command inside the container; the redirection is performed there, on mounted storage. --rm removes the temporary container after exit, not the explicitly named volume.

## 11. Lab I — Share data and use a read-only mount

```bash
docker run -d --name lab3-volume-writer -v lab3-orders:/data busybox:1.37 sleep 3600
docker run -d --name lab3-volume-reader -v lab3-orders:/data:ro busybox:1.37 sleep 3600
docker exec lab3-volume-reader cat /data/orders.csv
docker exec lab3-volume-writer sh -c 'echo "ORDER-104,1100" >> /data/orders.csv'
docker exec lab3-volume-reader cat /data/orders.csv
```

The new record immediately appears in the reader. :ro makes its mount read-only.

```bash
docker exec lab3-volume-reader sh -c 'echo test > /data/should-fail.txt'
docker inspect lab3-volume-reader
```

Expected: read-only file system error; Mounts shows RW false. Sharing a volume does not automatically make concurrent application writes safe; databases need appropriate coordination.

## 12. Lab J — Volume mount syntax and anonymous volumes

Equivalent syntax:

```bash
docker run --rm -v lab3-orders:/data busybox:1.37 cat /data/orders.csv
docker run --rm --mount type=volume,source=lab3-orders,target=/data busybox:1.37 cat /data/orders.csv
docker run --rm --mount type=volume,source=lab3-orders,target=/data,readonly busybox:1.37 cat /data/orders.csv
```

-v is compact; --mount explicitly states type, source and target. Named volumes can be created automatically at container creation; a typo in the volume name may attach unexpected empty data.

Optional anonymous volume:

```bash
docker run -d --name lab3-anonymous -v /data busybox:1.37 sleep 3600
docker inspect lab3-anonymous
docker volume ls
docker stop lab3-anonymous
docker rm -v lab3-anonymous
```

Providing only the destination creates an anonymous volume with a generated name. rm -v removes eligible associated anonymous volumes; it does not remove explicitly named volumes.


## 13. Lab K — Bind mounts for host-managed files

### Step 1: Prepare a directory on the host

```bash
mkdir -p ~/docker-lab03/site
cd ~/docker-lab03/site
echo "<h1>Hello from a host bind mount</h1>" > index.html
pwd
ls
```

### Step 2: Mount the directory into Nginx

```bash
docker run -d --name lab3-bind-web -p 127.0.0.1:8088:80 -v "$PWD:/usr/share/nginx/html:ro" nginx:alpine
curl http://127.0.0.1:8088
docker inspect lab3-bind-web
```

$PWD expands to the current host directory. Nginx now reads the host's page through a read-only mount. The mount obscures the image's original files at the target path.

### Step 3: Update the host file

```bash
echo "<h1>Updated on the host without rebuilding</h1>" > index.html
curl http://127.0.0.1:8088
```

The page changes immediately without rebuilding the image. Useful for source code, static assets and configuration during development.

Try writing from inside the container:

```bash
docker exec lab3-bind-web sh -c 'echo test > /usr/share/nginx/html/blocked.txt'
```

Expected: read-only filesystem error.

### Step 4: Remove the container and check the file

```bash
docker stop lab3-bind-web
docker rm lab3-bind-web
cat index.html
```

Host data remains. Equivalent explicit syntax (from the same host directory):

```bash
docker run --rm --mount "type=bind,source=$PWD,target=/site,readonly" busybox:1.37 cat /site/index.html
```

Normally --mount errors if the bind source does not exist, whereas -v creates a missing host source as a directory. This difference matters if you mistype a file path.

| Named volume | Bind mount |
|---|---|
| Docker-managed data referenced by name. | User-selected host path. |
| Preferred for application-owned persistent data. | Useful for source/configuration files edited by host users. |
| Can reattach by name on the same Docker host. | Requires the appropriate path and permissions. |
| Data must be migrated to another host; name alone does not migrate data. | Host directory must be provided or copied on target host. |
| Supports read-only mount. | Supports read-only mount. |

Mount only required host paths, read-only when possible. Avoid casually mounting the host root, Docker socket or sensitive credentials.

## 14. Lab L — Optional backup and restore of named volume

This example archives simple training files; a production database requires application-consistent backups.

Stop both helper containers before archiving:

```bash
docker stop lab3-volume-writer lab3-volume-reader
mkdir -p ~/docker-lab03/backups
cd ~/docker-lab03/backups
docker run --rm -v lab3-orders:/data:ro -v "$PWD:/backup" busybox:1.37 tar -czf /backup/orders.tar.gz -C /data .
ls -lh orders.tar.gz
```

tar -czf creates a compressed archive; -C switches tar's working directory. The volume is mounted read-only and the backup folder is writable.

Restore into a new volume rather than overwriting your original:

```bash
docker volume create lab3-orders-restored
docker run --rm -v lab3-orders-restored:/restore -v "$PWD:/backup:ro" busybox:1.37 tar -xzf /backup/orders.tar.gz -C /restore
docker run --rm -v lab3-orders-restored:/data:ro busybox:1.37 cat /data/orders.csv
```

Verify records. A local archive is not disaster recovery: keep suitable authorized copies on durable external storage, and test restoration.

## 15. Lab M — End-to-end mini project: persistent website

Combine networking, volumes and container replacement.

```text
Host 127.0.0.1:8089
          |
          v
    [ Nginx web ] <---- [ Test client ]
          |                 Same network
          v
    lab3-site-data
          ^
          |
    [ Content writer ]
```

### Step 1: Create the network and volume

```bash
docker network create lab3-project-net
docker volume create lab3-site-data
```

### Step 2: Use a temporary container to populate data

```bash
docker run --rm -v lab3-site-data:/site busybox:1.37 sh -c 'echo "<h1>Persistent Docker website - V1</h1>" > /site/index.html'
```

Temporary writer exits and is removed. Data remains in the named volume.

### Step 3: Deploy the web container

```bash
docker run -d --name lab3-project-web --network lab3-project-net -p 127.0.0.1:8089:80 -v lab3-site-data:/usr/share/nginx/html:ro nginx:alpine
curl http://127.0.0.1:8089
```

The web container can read the page but not modify it through this mount.

### Step 4: Test by DNS name on the network

```bash
docker run --rm --network lab3-project-net busybox:1.37 wget -T 3 -qO- http://lab3-project-web
docker network inspect lab3-project-net
docker volume inspect lab3-site-data
```

### Step 5: Update data through a read-write helper

```bash
docker run --rm -v lab3-site-data:/site busybox:1.37 sh -c 'echo "<h1>Persistent Docker website - V2</h1>" > /site/index.html'
curl http://127.0.0.1:8089
```

### Step 6: Simulate replacement

```bash
docker stop lab3-project-web
docker rm lab3-project-web
docker run -d --name lab3-project-web --network lab3-project-net -p 127.0.0.1:8089:80 -v lab3-site-data:/usr/share/nginx/html:ro nginx:alpine
curl http://127.0.0.1:8089
docker run --rm --network lab3-project-net busybox:1.37 wget -T 3 -qO- http://lab3-project-web
```

Expected: V2 survives and the new server is reachable using the same DNS name. This is simplified replacement, not high availability across hosts.

## 16. Lab N — Cleanup

A volume cannot normally be removed when an existing container references it, even if that container is stopped.

```bash
docker volume rm lab3-orders
```

Expected: refused while the writer/reader containers exist. If those containers were already removed, skip this test until ready to delete data.

```bash
docker stop lab3-project-web
docker rm lab3-project-web
docker network rm lab3-project-net
docker stop lab3-volume-writer lab3-volume-reader
docker rm lab3-volume-writer lab3-volume-reader
docker volume ls
```

The volumes remain. Only if ready to delete training data:

```bash
docker volume rm lab3-orders lab3-site-data
```

If you completed the optional restore, also remove lab3-orders-restored when no longer required.

The host bind-mount directory and backup archive under ~/docker-lab03 remain available for revision. Avoid broad volume prune or system prune --volumes on shared hosts: unused volumes may still contain important data.

## 17. Common troubleshooting

| Problem | Likely cause or action |
|---|---|
| Container names not resolving | Check both are attached to a user-defined network using docker network inspect. |
| Connection refused | Service not listening, wrong port or stopped container; check docker ps and docker logs. |
| Connection timeout | Check network memberships, service reachability, firewall and routing. |
| Host port allocated | Another process uses that host port; docker ps, docker port, sudo ss -lntp. Choose another port. |
| localhost from client cannot reach host | Each normal bridge container has its own loopback. Use a suitable reachable host address or container name. |
| Browser cannot reach EC2 service | Verify port binding and access; use SSH forwarding for our loopback-bound service. |
| Data missing after replacement | Wrong volume name or mount target; inspect Mounts. |
| Image file disappears when mounted | A mount hides existing files at the target; empty named volumes may be seeded from image contents by default. |
| Mount permission denied | Check container user and ownership/permissions; avoid chmod 777 as a blanket solution. |
| Read-only filesystem | Review :ro or readonly. Only enable writes when needed. |
| Cannot delete network/volume | Remove intended attached containers first. |

## 18. Independent practice

1. Create a network practice-net and volume practice-data.
2. Use a temporary BusyBox container to create index.html in the volume.
3. Run Nginx on practice-net with a read-only mount and publish host loopback port 8094.
4. Verify access via host curl and a client in practice-net using the container name.
5. Create a client on another network and demonstrate failed DNS lookup.
6. Connect the client to practice-net, verify communication, then disconnect.
7. Replace Nginx and verify the page is retained.
8. Remove your containers, network and volume.

### Instructor solution

```bash
docker network create practice-net
docker volume create practice-data
docker run --rm -v practice-data:/site busybox:1.37 sh -c 'echo "<h1>Practice persistent site</h1>" > /site/index.html'
docker run -d --name practice-site --network practice-net -p 127.0.0.1:8094:80 -v practice-data:/usr/share/nginx/html:ro nginx:alpine
curl http://127.0.0.1:8094
docker run --rm --network practice-net busybox:1.37 wget -qO- http://practice-site
docker network create practice-other
docker run -d --name practice-client --network practice-other busybox:1.37 sleep 3600
docker exec practice-client wget -T 3 -O- http://practice-site
docker network connect practice-net practice-client
docker exec practice-client wget -T 3 -qO- http://practice-site
docker network disconnect practice-net practice-client
docker stop practice-client
docker rm practice-client
docker stop practice-site
docker rm practice-site
docker run -d --name practice-site --network practice-net -p 127.0.0.1:8094:80 -v practice-data:/usr/share/nginx/html:ro nginx:alpine
curl http://127.0.0.1:8094
docker stop practice-site
docker rm practice-site
docker network rm practice-net practice-other
docker volume rm practice-data
```

## 19. Command cheat sheet

| Command | Purpose |
|---|---|
| docker network ls | List networks. |
| docker network create NAME | Create user-defined bridge. |
| docker network inspect NAME | View settings and membership. |
| docker run --network NAME IMAGE | Start container with selected network. |
| docker network connect NETWORK CONTAINER | Connect existing container. |
| docker network disconnect NETWORK CONTAINER | Disconnect existing container. |
| docker network rm NAME | Delete unused network. |
| docker port CONTAINER | Show published ports. |
| docker volume create NAME | Create named volume. |
| docker volume ls | List volumes. |
| docker volume inspect NAME | Inspect volume. |
| docker run -v NAME:/data IMAGE | Mount named volume. |
| docker run -v NAME:/data:ro IMAGE | Mount read-only. |
| docker run -v /host/path:/data IMAGE | Bind mount host path. |
| docker run --mount type=volume,source=NAME,target=/data IMAGE | Explicit volume syntax. |
| docker volume rm NAME | Delete unused named volume and its data. |
| docker inspect CONTAINER | Inspect networks and mounts. |

NAME, IMAGE, CONTAINER and related arguments in the table are placeholders, not literal resource names.

## 20. Knowledge check

1. Why is localhost inside the container different from the host?
2. What is an advantage of user-defined bridges over the default bridge?
3. Is port publishing needed for two containers on the same bridge to communicate?
4. What does -p 127.0.0.1:8087:80 do?
5. What isolation is lost with host network mode?
6. What happens to unmounted writable-layer data after container removal?
7. Why do databases use persistent storage?
8. How are named volumes different from bind mounts?
9. What does a read-only mount do?
10. Does a local Docker volume automatically survive the loss of an EC2 instance?

Answers: (1) separate namespace; (2) DNS and application grouping; (3) no; (4) publishes container port 80 on host loopback port 8087; (5) separate network namespace; (6) data is lost; (7) retain records across container replacement; (8) Docker-managed named storage versus explicit host path; (9) prevents writes through that mount; (10) no, durability depends on backing storage and backups.

## 21. Connection to Kubernetes / CKA

| Docker topic | Kubernetes counterpart / distinction |
|---|---|
| Bridge networks | Pod networking is implemented through CNI, not Docker networks. |
| Container DNS name | Services and cluster DNS support stable service discovery. |
| Published ports | Services, NodePort, LoadBalancer, Ingress/Gateway and port-forwarding cover different exposure patterns. |
| Host network | hostNetwork in Pod spec; normal containers in one Pod share the Pod network namespace. |
| Named volume | Volumes and PersistentVolume/PersistentVolumeClaim resources. |
| Bind mount | hostPath resembles direct node-local access and introduces security/scheduling risks. |
| Ephemeral storage | emptyDir lifetime is tied to the Pod, not individual container restarts. |
| Replacement | Controllers recreate workloads and appropriate persistent storage is reattached. |

These are teaching parallels, not exact equivalents. A kubeadm cluster using containerd does not need Docker Engine. CNI and CSI plugins are common components for Kubernetes networking and storage.

## References

Official Docker documentation:
- https://docs.docker.com/engine/network/
- https://docs.docker.com/engine/network/drivers/bridge/
- https://docs.docker.com/engine/network/drivers/host/
- https://docs.docker.com/engine/network/drivers/none/
- https://docs.docker.com/engine/storage/
- https://docs.docker.com/engine/storage/volumes/
- https://docs.docker.com/engine/storage/bind-mounts/
- https://docs.docker.com/reference/cli/docker/volume/

