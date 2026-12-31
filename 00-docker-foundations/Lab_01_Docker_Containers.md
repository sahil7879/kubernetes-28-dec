# Lab 01 — Working with Docker Containers

**Level:** Beginner  
**Environment:** Ubuntu 24.04 LTS (AWS EC2), Docker Engine installed  
**Objective:** Understand how to create, access, observe, stop, restart and remove containers.

This lab focuses on containers. Building, tagging, pushing, pulling explicitly, and managing images will be covered in [Lab 02](Lab_02_Docker_Images_and_Dockerfile.md). Docker will automatically download the required images if they are not already available locally.

## Lab connections and prerequisites

**Start here:** No earlier numbered lab is required. Follow the environment prerequisites in this guide.

**Related topics / optional prerequisites:**

- [Lab 02 - Docker images and Dockerfile](Lab_02_Docker_Images_and_Dockerfile.md) — Image creation and versioning.
- [Lab 03 - Docker networking and volumes](Lab_03_Docker_Networking_and_Volumes.md) — Container networking and persistent data.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Translate run, exec, logs and process concepts to Kubernetes Pods.

[Back to the lab library](../README.md)

## 1. What is a container?

A container is an isolated environment in which an application and its dependencies run. On a Linux Docker host, container processes share the host kernel, but typically have isolated views of processes, networking, filesystem mounts and hostname.

An **image** is the packaged template used to create a container. A **container** is an instance of that image, with its own configuration and writable filesystem layer. Multiple containers can be created from one image.

For example, an Nginx image can be used to create several independent web-server containers.

### Container lifecycle

```text
                     docker run
Image --------------------------------> Running container
                                        |             ^
                            docker stop |             | docker start
                                        v             |
                                        Stopped container
                                        |
                                        | docker rm
                                        v
                                        Removed container

Running container ---- docker rm -f ---> Removed container
```

- **Running:** The container's main process is running.
- **Exited:** The main process has terminated or the container has been stopped.
- **Removed:** The container no longer exists. Its writable layer is removed.
- Stopping and starting a container retains its configuration and writable layer. Removing it does not remove its underlying image.

## 2. Prerequisites

Run the commands on the Ubuntu Docker host, unless the lab explicitly says **inside the container**. Use a dedicated training VM.

```bash
docker --version
docker info
docker ps
```

| Command | Purpose |
|---|---|
| docker --version | Displays the Docker CLI version. |
| docker info | Displays Docker Engine information, including containers, storage and system details. |
| docker ps | Lists running containers. Also verifies you can communicate with Docker Engine. |

If you get a permission denied error connecting to the Docker socket, use sudo before Docker commands or ask your instructor to configure your Docker access. Membership in the docker group effectively provides root-level access to the host.

If Docker is not running, check its service:

```bash
sudo systemctl status docker
```

For this lab, choose a VM where the container names lab-hello, lab-ubuntu, lab-web and lab-attach are unused, and where host port 8080 is available. If you repeat the lab, clean up your earlier lab containers first rather than removing other workloads.

## 3. Lab A — Create your first container (docker run)

### Step 1: Run a short-lived container

```bash
docker run --name lab-hello hello-world
```

**Syntax:**

```text
docker run [OPTIONS] IMAGE [COMMAND] [ARGUMENTS]
```

- docker run creates and starts a new container.
- --name lab-hello assigns a human-readable name.
- hello-world is the image used to create the container.

Docker displays a welcome message. The application finishes, so the container exits automatically.

### Step 2: List containers

```bash
docker ps
docker ps -a
```

| Command | What it shows |
|---|---|
| docker ps | Running containers only. |
| docker ps -a | All containers, including exited ones. |
| docker ps -q | IDs of running containers only. |

Observe that lab-hello usually appears in docker ps -a with an Exited (0) status but not in docker ps.

Important output columns:

- CONTAINER ID: Unique identifier for the container.
- IMAGE: Image used to create it.
- COMMAND: Main command configured for the container.
- STATUS: Current state and uptime or exit status.
- PORTS: Port information and published mappings.
- NAMES: Name assigned to the container.

Exit code 0 normally indicates successful completion. A container does not have to run continuously; it can be designed to perform a task and exit.

## 4. Lab B — Interactive containers and the main process

### Step 1: Launch an interactive Ubuntu container

```bash
docker run -it --name lab-ubuntu ubuntu:24.04 bash
```

| Argument | Explanation |
|---|---|
| -i | Keeps standard input open, allowing you to type commands. |
| -t | Allocates a pseudo-terminal for an interactive shell. |
| --name lab-ubuntu | Assigns the container name. |
| ubuntu:24.04 | Selects the Ubuntu 24.04 image. |
| bash | Runs Bash as the container's main process. |

Your prompt changes because you are now inside the container.

### Step 2: Explore the container

**Inside the container:**

```bash
hostname
whoami
cat /etc/os-release
echo $$
pwd
ls
```

- hostname shows the container's hostname.
- whoami shows the current user (normally root in this image).
- cat /etc/os-release identifies the container's distribution.
- echo $$ displays the PID of the current shell; expect 1 in this example.
- pwd and ls show the current directory and its contents.

Create a test file:

```bash
echo "Docker container lab" > /tmp/lab-note.txt
cat /tmp/lab-note.txt
```

### Step 3: Exit the main shell

```bash
exit
```

**Back on the host:**

```bash
docker ps -a
```

The container lab-ubuntu is now exited because Bash, its main process, ended.

### Step 4: Start the same container again

```bash
docker start -ai lab-ubuntu
```

- docker start starts an existing stopped container.
- -a attaches output to your terminal.
- -i attaches standard input.

**Inside the container:**

```bash
cat /tmp/lab-note.txt
exit
```

The file is still available, demonstrating that stopping and starting retains the container's writable layer.

**Remember:** docker run creates a new container; docker start reuses a stopped container. Running docker run with an already-used name causes a name-conflict error even if the old container is stopped.

## 5. Lab C — Run a web server in the background

### Step 1: Create a detached Nginx container

**On the host:**

```bash
docker run -d --name lab-web -p 127.0.0.1:8080:80 nginx
```

| Argument | Explanation |
|---|---|
| -d | Detached mode: runs the container in the background and returns control of your terminal. |
| --name lab-web | Assigns a name. |
| -p 127.0.0.1:8080:80 | Publishes container port 80 on host loopback port 8080. |
| nginx | Nginx image, using the default latest tag when none is specified. |

Nginx starts its configured application automatically. Unlike the short-lived hello-world program, its server process continues running.

The unpinned nginx tag is used for this simple training demonstration; use an approved version or digest for reproducible production deployments.

```bash
docker ps
curl http://127.0.0.1:8080
```

Expected: Nginx welcome-page HTML. If curl is unavailable on the host, install it using sudo apt update followed by sudo apt install -y curl.

### How does port publishing work?

```text
Host: 127.0.0.1:8080 -------> Container: port 80
                                    |
                                    v
                                  Nginx
```

Host port 8080 is the port the client connects to. Container port 80 is the port on which Nginx listens.

The loopback address is deliberately used to avoid exposing this training server publicly.

### Step 2: View published ports (docker port)

```bash
docker port lab-web
docker port lab-web 80/tcp
```

Illustrative output:

```text
80/tcp -> 127.0.0.1:8080
```

docker port shows published port mappings; it does not list every listening socket inside a container.

**Optional browser demonstration from your Windows laptop:** In a new PowerShell window, use your actual EC2 connection details:

```powershell
ssh -i "C:\path\to\key.pem" -L 8080:127.0.0.1:8080 ubuntu@EC2_PUBLIC_IP
```

Keep the SSH session open and visit http://localhost:8080 in your browser. This requires existing SSH access, but no new inbound EC2 security group rule for port 8080.

## 6. Lab D — Observe application logs (docker logs)

Generate another request from the host:

```bash
curl http://127.0.0.1:8080
docker logs lab-web
```

docker logs retrieves the captured standard output and standard error from the container, using a compatible logging driver. It is useful for diagnosing application startup errors, failures and requests.

The Nginx official image directs access and error logging to the container's standard streams.

Try these options:

```bash
docker logs --tail 5 lab-web
docker logs -t lab-web
docker logs --since 5m lab-web
```

| Option | Meaning |
|---|---|
| --tail 5 | Shows the last five log lines. |
| -t / --timestamps | Adds timestamps. |
| --since 5m | Shows entries from the last five minutes. |
| -f / --follow | Streams new log entries as they arrive. |

### Live logs

**Terminal 1 (host):**

```bash
docker logs -f lab-web
```

**Terminal 2 (another SSH session to the same host):**

```bash
curl http://127.0.0.1:8080
```

Watch the request appear in Terminal 1. Press Ctrl+C in Terminal 1 to stop following the logs. This does not stop Nginx.

**Real-world use:** If users report HTTP errors, an engineer checks application logs to understand failing requests and startup messages. Avoid putting passwords or sensitive customer information in application logs.

## 7. Lab E — Inspect container configuration (docker inspect)

```bash
docker inspect lab-web
```

This command returns detailed container metadata in JSON format.

Look for the following sections; you do not need to memorize the complete output.

| JSON section/field | Information |
|---|---|
| Id | Container identifier. |
| Name | Container name. |
| Config.Image | Image name used when creating the container. |
| State.Status | State such as running or exited. |
| State.Pid | Host-side PID of the running container's main process. |
| State.ExitCode | Last recorded exit code. |
| NetworkSettings | Network and port details. |
| HostConfig | Host-side runtime settings. |
| Mounts | Mounted storage information. |

Docker inspect is useful even when a container is stopped. The output may include environment variables or sensitive configuration, so avoid sharing unredacted production output.

### Optional: Extract specific information

```bash
docker inspect --format '{{.State.Status}}' lab-web
docker inspect --format '{{.State.Pid}}' lab-web
```

Expected: running and a host PID (the exact PID varies).

The --format option selects a specific field instead of showing the entire JSON. These templates are optional; beginners can start with plain docker inspect.

## 8. Lab F — Execute commands inside a running container (docker exec)

### Step 1: Execute a single command

```bash
docker exec lab-web hostname
docker exec lab-web cat /etc/os-release
docker exec lab-web ls /usr/share/nginx/html
```

**Syntax:**

```text
docker exec [OPTIONS] CONTAINER COMMAND [ARGUMENTS]
```

docker exec starts an additional process in an already-running container. It does not create a new container.

### Step 2: Open an interactive shell

```bash
docker exec -it lab-web sh
```

Use sh because not all container images include Bash.

**Inside the container:**

```bash
pwd
whoami
ls /usr/share/nginx/html
cat /usr/share/nginx/html/index.html
```

### Step 3: Modify the training web page

**Inside the container:**

```bash
echo "Hello from my Docker container" > /usr/share/nginx/html/index.html
exit
```

**Back on the host:**

```bash
curl http://127.0.0.1:8080
docker ps
```

Expected:

```text
Hello from my Docker container
```

Notice that exiting the exec shell did not stop Nginx. The main process is still running.

This demonstrates the container's writable layer. In production, application changes should normally be deployed through a rebuilt versioned image or appropriate mounted storage rather than manually editing a running container.

## 9. Lab G — Observe container processes (docker top)

**On the host:**

```bash
docker top lab-web
ps -ef
```

- docker top lists processes belonging to a specific running container.
- ps -ef lists processes visible on the host.
- docker top is not the interactive Linux top utility and does not require ps to be installed inside the container.

Look for Nginx master and worker processes in docker top. The exact process IDs and number of workers depend on your environment.

To observe another process in a container, open an exec session:

**Terminal 1 (host):**

```bash
docker exec -it lab-web sh
```

**Inside the container:**

```bash
sleep 60
```

**Terminal 2 (host), while sleep is running:**

```bash
docker top lab-web
docker inspect --format '{{.State.Pid}}' lab-web
```

Look for your new sleep process and shell. When the sleep command completes, return to Terminal 1 and type exit.

### Optional process-isolation demo

Start the earlier Ubuntu container in an interactive session:

```bash
docker start -ai lab-ubuntu
```

**Inside the container:**

```bash
apt update
apt install -y procps
ps -ef
echo $$
ls -l /proc/self/ns/
uname -r
```

Package installation requires outbound internet access. You can skip it and still use docker top on the host if necessary.

**Another terminal on the host:**

```bash
docker top lab-ubuntu
docker inspect --format '{{.State.Pid}}' lab-ubuntu
ps -ef
ls -l /proc/self/ns/
uname -r
```

Compare the PID of Bash inside the container (normally 1) with its host PID. Compare the PID, mount and network namespace IDs. Compare kernel versions: on this Linux host, both environments share the same kernel.

Some namespaces may be shared depending on configuration. Namespaces isolate a process's view; cgroups manage and account for resource use.

Return to the container terminal and type exit.

## 10. Lab H — Attach to the main process (docker attach)

Use a separate container for this demonstration, not the web server.

### Step 1: Start an interactive Bash container in the background

```bash
docker run -dit --name lab-attach ubuntu:24.04 bash
docker ps
```

- -d: Runs in the background.
- -i: Keeps standard input open.
- -t: Allocates a terminal.

### Step 2: Attach to the running container

```bash
docker attach lab-attach
```

You are now connected to the existing Bash process, rather than starting another shell. Press Enter if a prompt is not immediately visible.

**Inside the container:**

```bash
echo $$
echo "Connected to the main process"
```

### Step 3: Detach without stopping the container

Press **Ctrl+P**, release the keys, then press **Ctrl+Q**.

**On the host:**

```bash
docker ps
```

The container is still running.

### Step 4: Compare with exec

```bash
docker exec -it lab-attach bash
```

**Inside the new shell:**

```bash
echo $$
exit
```

**On the host:**

```bash
docker ps
```

The extra shell has exited, but the main Bash process is still running.

### Step 5: Exit the attached main process

```bash
docker attach lab-attach
```

**Inside the attached main Bash shell:**

```bash
exit
```

**On the host:**

```bash
docker ps -a
```

The lab-attach container is now exited.

### Difference between attach, exec and logs

| Command | What it connects to | Common use |
|---|---|---|
| docker attach | Existing main process's input/output streams. | Interact with the original foreground process. |
| docker exec | Creates an additional process inside a running container. | Run diagnostic commands or open a new shell. |
| docker logs | Captured output/error log streams. | Read or follow application logs. |

Do not assume attach opens a shell. If you attach to a server such as Nginx, you connect to the server process and might see only output or no prompt at all. Ctrl+C may send a signal to the main process and can stop the container. For routine troubleshooting, use exec or logs.

## 11. Lab I — Stop and start containers

### Step 1: Stop the web server

```bash
docker stop lab-web
docker ps
docker ps -a
```

docker stop requests a graceful shutdown by sending the configured stop signal (normally SIGTERM unless the image or container configures another signal). If the container does not exit within the timeout, Docker forcibly terminates it.

Test the web server:

```bash
curl http://127.0.0.1:8080
```

Expected: the connection fails because the web server is stopped (assuming no other process uses port 8080).

### Step 2: Start the same container

```bash
docker start lab-web
docker ps
curl http://127.0.0.1:8080
```

Expected: the custom web page created earlier remains available.

No new container is created, and the saved port mapping is reused.

### Step 3: Restart a running container

```bash
docker restart lab-web
docker ps
```

docker restart stops and starts the same container. It is convenient when a service needs restarting, but it does not rebuild the image or change the container's configuration.

### Optional: View resource consumption

```bash
docker stats lab-web --no-stream
```

docker stats displays CPU, memory, network and block I/O statistics, among other metrics. --no-stream returns a single snapshot.

## 12. Lab J — Remove containers (docker rm and docker rm -f)

### Step 1: Attempt to remove the running web container

```bash
docker rm lab-web
```

Expected: Docker refuses because the container is running.

### Step 2: Normal removal

```bash
docker stop lab-web
docker rm lab-web
docker ps -a
```

docker rm deletes the stopped container and its writable layer. It does not delete the underlying image. Mounted volumes and bind-mounted host data have separate lifecycles.

### Step 3: Forced removal

Create a disposable replacement:

```bash
docker run -d --name lab-web -p 127.0.0.1:8080:80 nginx
curl http://127.0.0.1:8080
```

Notice that the original welcome page returns: the earlier manual changes were removed with the old container.

Now forcibly remove the running container:

```bash
docker rm -f lab-web
docker ps -a
```

rm -f forcefully terminates the running container (SIGKILL) and removes it. This is appropriate for disposable training containers, but can cause data loss or interrupt requests for real applications.

Prefer docker stop followed by docker rm for normal application shutdown.

### Step 4: Clean up remaining lab containers

```bash
docker rm lab-hello lab-ubuntu lab-attach
docker ps -a
```

All three should be stopped by this point. If any are still running, stop that specific lab container first, then remove it. Do not remove unrelated containers on a shared machine.

Images remain available for the next lab. No image cleanup is needed.

## 13. Common troubleshooting scenarios

| Problem | Likely cause | Command / action |
|---|---|---|
| Container is missing from docker ps | It stopped or its process exited. | docker ps -a |
| Application starts then exits | Main process finished or encountered an error. | docker logs CONTAINER; docker inspect CONTAINER |
| Name is already in use | An existing container, possibly stopped, owns the name. | docker ps -a; start it or choose another name. |
| Port is already allocated | Another process/container uses the host port. | docker ps; choose another host port, e.g. 8081. |
| Cannot exec into container | Container is not running. | docker ps -a; docker start CONTAINER if appropriate. |
| bash not found | Image does not contain Bash. | docker exec -it CONTAINER sh (if sh exists). |
| No output from attach | Main process is not writing output. | Use the configured detach keys for an interactive -it container; prefer logs or exec. |
| No logs available | Application writes to files or the logging configuration cannot serve them. | Check app logging and container configuration. |
| Cannot remove running container | Docker refuses ordinary removal. | docker stop CONTAINER; docker rm CONTAINER |
| Web server inaccessible | Container is stopped, port is wrong, or client cannot reach the binding. | docker ps; docker port CONTAINER; curl on the host. |
| Permission denied on Docker socket | Current host user lacks Docker access. | Ask instructor or use sudo if authorized. |

CONTAINER in the table is a placeholder for the actual container name or ID, not a literal argument.

## 14. Independent practice

Without looking at the earlier commands, complete the following:

1. Create an Nginx container named practice-web in detached mode.
2. Publish container port 80 to host loopback port 8081.
3. List running containers and verify the published port.
4. Send an HTTP request to the server.
5. Follow its logs and generate another request.
6. Inspect its configuration and find its state.
7. Open a new shell inside it and change its default web page.
8. Exit the shell and verify that the web server is still running.
9. List the container's processes.
10. Stop the container and verify it is exited.
11. Start it again and verify the edited page is retained.
12. Stop and remove the practice container.

### Instructor verification

```bash
docker run -d --name practice-web -p 127.0.0.1:8081:80 nginx
docker ps
docker port practice-web
curl http://127.0.0.1:8081
docker logs --tail 5 practice-web
docker inspect --format '{{.State.Status}}' practice-web
docker exec -it practice-web sh
```

Inside the shell:

```bash
echo "My Docker practice page" > /usr/share/nginx/html/index.html
exit
```

Back on the host:

```bash
curl http://127.0.0.1:8081
docker top practice-web
docker stop practice-web
docker ps -a
docker start practice-web
curl http://127.0.0.1:8081
docker stop practice-web
docker rm practice-web
```

For practice task 5, use docker logs -f practice-web in a separate terminal, generate the request, then press Ctrl+C.

## 15. Command cheat sheet

Replace NAME with an existing container name where applicable.

| Command | Purpose |
|---|---|
| docker run -it ubuntu:24.04 bash | Create and run an interactive container. |
| docker run -d --name web -p 127.0.0.1:8080:80 nginx | Create a background web server with a published port. |
| docker ps | List running containers. |
| docker ps -a | List all containers. |
| docker start NAME | Start a stopped container. |
| docker stop NAME | Gracefully stop a running container, with forced termination after timeout if needed. |
| docker restart NAME | Restart the same container. |
| docker logs NAME | Read captured logs. |
| docker logs -f NAME | Follow new logs. |
| docker inspect NAME | Inspect detailed metadata. |
| docker exec -it NAME sh | Open an additional interactive shell. |
| docker attach NAME | Attach to the existing main process. |
| docker top NAME | List container processes. |
| docker port NAME | Display published port mappings. |
| docker stats NAME --no-stream | View a snapshot of resource usage. |
| docker rm NAME | Remove a stopped container. |
| docker rm -f NAME | Forcefully remove a running container. |
| docker CONTAINER_COMMAND --help | View help for a command, e.g. docker run --help. |

## 16. Knowledge check

1. Why does hello-world exit while Nginx keeps running?
2. What is the difference between docker run and docker start?
3. What happens when you type exit after docker exec -it?
4. What happens when you exit a Bash session that is the main process?
5. How do you detach from an interactive container without stopping it?
6. What is the difference between port 8080 on the host and port 80 in the container?
7. Why does a file survive docker stop and docker start?
8. What is the difference between docker rm and docker rm -f?
9. Why can a Linux host see container processes?
10. Which commands would you first use to troubleshoot an exited container?

### Answers

1. hello-world completes its main task; Nginx keeps its server process running.
2. run creates a new container; start starts an existing stopped one.
3. Only the additional shell exits, assuming it does not explicitly stop the main process.
4. The container stops.
5. Press Ctrl+P, then Ctrl+Q in the interactive attach session.
6. The former is the published host port; the latter is the application's internal listening port.
7. The container still exists, including its writable layer.
8. rm normally removes stopped containers; rm -f forcibly kills and removes running ones.
9. They are processes running on the same Linux kernel, and the host PID namespace can see processes in descendant namespaces.
10. docker ps -a, docker logs, and docker inspect.

## 17. Connection to Kubernetes / CKA

> **Related lab:** Continue with [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md); image lifecycle and networking are expanded in [Lab 02 - Docker images and Dockerfile](Lab_02_Docker_Images_and_Dockerfile.md) and [Lab 03 - Docker networking and volumes](Lab_03_Docker_Networking_and_Volumes.md).

| Docker learning concept | Related Kubernetes concept |
|---|---|
| Running a container | Running a container inside a Pod. |
| docker logs | kubectl logs |
| docker exec | kubectl exec |
| docker inspect | kubectl describe and kubectl get -o yaml for Kubernetes resource details; runtime inspection may use crictl inspect. |
| Published ports | Services, port-forwarding and other Kubernetes networking mechanisms. |
| Main process lifecycle | Container termination and restart policies. |

These are conceptual parallels, not exact command equivalents. Kubernetes with containerd does not require Docker Engine, and Pods are managed through Kubernetes rather than manually starting Docker containers on cluster nodes.

## References

Official Docker documentation (command behavior checked against the CLI reference):

- [Container command reference](https://docs.docker.com/reference/cli/docker/container/)
- [docker run](https://docs.docker.com/reference/cli/docker/container/run/)
- [docker attach](https://docs.docker.com/reference/cli/docker/container/attach/)
- [docker logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Container logging](https://docs.docker.com/engine/logging/)
- [docker start](https://docs.docker.com/reference/cli/docker/container/start/)

**Next lab:** Docker Images — image layers, image tags, pulling, building, Dockerfile, image history, registries, pushing and image removal.

