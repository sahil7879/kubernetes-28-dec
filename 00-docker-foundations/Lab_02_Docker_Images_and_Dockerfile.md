# Lab 02 — Docker Images and Dockerfile

**Level:** Beginner to intermediate  
**Environment:** Ubuntu 24.04 LTS on AWS EC2, Docker Engine with BuildKit/Buildx  
**Objective:** Manage images, understand layers, write Dockerfiles, build and version your own application image, and distribute it.

Run all commands on the Ubuntu host unless stated otherwise. Use a dedicated training VM and unused resource names. Internet access is needed for pulling base images and installing packages. Commands use Docker's current CLI; base-image tags selected for training are not immutable production pins.

## Lab connections and prerequisites

**Before starting:** Complete or understand the following exercises. Earlier lab resources may be cleaned up unless this guide explicitly says to retain a component.

- [Lab 01 - Docker containers](Lab_01_Docker_Containers.md) — Run, inspect and remove containers.

**Related topics / optional prerequisites:**

- [Lab 03 - Docker networking and volumes](Lab_03_Docker_Networking_and_Volumes.md) — Mounts, isolation and networking.
- [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md) — Image pulls, imagePullPolicy and container commands.
- [Lab 07 - ReplicaSets and Deployments](../02-workloads-and-scheduling/Lab_07_ReplicaSets_and_Deployments.md) — Image updates and rollbacks.

[Back to the lab library](../README.md)

## 1. Understand Docker images

An image packages a filesystem and runtime configuration needed to start a container. It may contain application code, libraries, dependencies, default commands and environment variables. It shares the host kernel at runtime; it does not include a separate running kernel.

```text
Dockerfile + application files
               |
               | docker build
               v
         Application image
          /      |      \
         v       v       v
      Container A  B  Container C
```

| Image | Container |
|---|---|
| Template used to create instances. | Instance of an image. |
| Image filesystem layers are read-only. | Normally has a writable container layer. |
| Has tags and an image ID. | Has a name, container ID and runtime state. |
| Can be stored in a registry. | Runs on a Docker host. |
| docker image ls | docker ps -a |

Editing files inside one container does not modify the image or other containers. To distribute a permanent application update, normally rebuild the image from updated source.

### Image layers

Think of a custom image as a stack:

```text
+--------------------------------+
| Application files              |  COPY
+--------------------------------+
| Installed packages             |  RUN
+--------------------------------+
| Base image filesystem          |  FROM
+--------------------------------+
```

Docker reuses identical layers where possible. Each filesystem-changing build step contributes a filesystem layer; configuration instructions such as CMD or ENV primarily set metadata, so not every instruction increases filesystem size.

### Registry, repository, tag and digest

For docker.io/library/nginx:alpine:

- docker.io: registry (Docker Hub).
- library/nginx: repository of the official Nginx image.
- alpine: tag, a human-readable reference to an image version or variant.
- A digest is a content-addressed identifier, usually written as sha256: followed by a hash. Pulling by a manifest digest pins specific content (a multi-platform index can still select a platform-specific image).

Tags can move to new image content. The default latest tag is just a tag, not a guarantee of the newest release or an automatic update mechanism.

## 2. Lab A — Pull and list images

```bash
docker --version
docker buildx version
docker image ls
docker pull ubuntu:24.04
docker pull nginx:alpine
docker pull python:3.13-slim
docker images
```

| Command | Meaning |
|---|---|
| docker pull IMAGE:TAG | Downloads the requested image from the registry. |
| docker image ls / docker images | Lists local images. |
| docker image ls -a | Includes normally hidden intermediate images where applicable. |
| docker image ls -q | Lists local image IDs. |
| docker system df | Summarizes Docker disk use, including images, containers, volumes and build cache. |

Image list columns: REPOSITORY (name), TAG (reference), IMAGE ID (local image identifier), CREATED (image creation time), SIZE (reported image size). Shared layers mean adding displayed sizes may overestimate actual disk use.

Compare ubuntu:24.04, nginx:alpine and python:3.13-slim. These are different distributions or runtime packages; do not compare size alone to judge suitability. Alpine uses musl libc, while Debian/Ubuntu-based images normally use glibc.

Try pulling Ubuntu again:

```bash
docker pull ubuntu:24.04
```

If the remote tag still resolves to locally available content, Docker reuses existing layers.

### Automatic pulling

```bash
docker run --rm ubuntu:24.04 cat /etc/os-release
```

run uses an image locally if available under the default pull policy. --rm removes the container after exit, not the image.

## 3. Lab B — Inspect and examine layer history

```bash
docker image inspect nginx:alpine
docker history nginx:alpine
docker history ubuntu:24.04
```

| Command | Purpose |
|---|---|
| docker image inspect | Detailed image configuration and metadata in JSON. |
| docker history | Build history, including instructions recorded in history and reported layer sizes. |

Find these fields in inspect: Id, RepoTags, RepoDigests (when available), Architecture, Os, Config.Cmd, Config.Entrypoint, Config.Env, Config.ExposedPorts and RootFS.Layers.

Optional targeted output:

```bash
docker image inspect --format '{{.Architecture}}' nginx:alpine
docker image inspect --format '{{json .Config.Cmd}}' nginx:alpine
```

Unlike docker inspect on a container, image inspection tells you about the template, not the container's current PID, runtime state or published host ports.

## 4. Lab C — Manually create an image (docker commit)

This is useful for seeing the difference between a container and image. We will then replace this manual approach with a Dockerfile.

```bash
docker run -it --name lab2-manual ubuntu:24.04 bash
```

Inside:

```bash
echo "This file was created inside a container" > /root/training.txt
exit
```

On host:

```bash
docker commit lab2-manual lab2-manual-image:v1
docker image ls
docker run --rm lab2-manual-image:v1 cat /root/training.txt
docker rm lab2-manual
```

The new image contains the saved filesystem change, even after the original container is removed. docker commit does not capture data stored on mounted volumes.

Why avoid commit for normal deployments? A colleague cannot easily reproduce your manual steps, review changes or automate rebuilding. Use a Dockerfile instead. Treat a committed image as an experiment, not a reliable release process.

## 5. Lab D — Your first Dockerfile (custom Nginx page)

### Step 1: Prepare a project

```bash
mkdir -p ~/docker-lab02/web
cd ~/docker-lab02/web
nano index.html
```

Paste into index.html:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Docker Training</title>
</head>
<body>
  <h1>Hello from my custom Docker image — Version 1</h1>
  <p>This page was packaged using a Dockerfile.</p>
</body>
</html>
```

In nano, save using Ctrl+O, Enter, then Ctrl+X.

### Step 2: Create a file named Dockerfile (no extension)

```bash
nano Dockerfile
```

Paste:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

| Instruction | Explanation |
|---|---|
| FROM nginx:alpine | Uses the official Nginx Alpine-based image as the base. |
| COPY index.html ... | Copies our page from the build context to Nginx's web root inside the image. |
| EXPOSE 80 | Documents the application port. It does not publish a host port. |

Nginx's default ENTRYPOINT and CMD are inherited from the base image; we do not need to redefine them for this example.

### Step 3: Build the image

```bash
ls
docker build -t lab2-web:v1 .
docker image ls
```

- docker build: reads a Dockerfile and creates an image.
- -t lab2-web:v1: sets repository and tag.
- . (dot): current directory is the build context, containing the files Docker may read for COPY and ADD.
- Dockerfile is the default filename. A different file can be selected with -f.

Observe the build output: base-image resolution, copying your HTML, and exporting the image. BuildKit may label reused steps CACHED.

### Step 4: Run and verify the new image

```bash
docker run -d --name lab2-web-v1 -p 127.0.0.1:8082:80 lab2-web:v1
docker ps
curl http://127.0.0.1:8082
docker logs lab2-web-v1
```

Expected: HTML containing Version 1. If curl is missing on the host: sudo apt update followed by sudo apt install -y curl.

Loopback binding deliberately keeps the demo local to the EC2 host. To view from Windows, use an existing SSH connection with local port forwarding (replace path and host):

```powershell
ssh -i "C:\path\key.pem" -L 8082:127.0.0.1:8082 ubuntu@EC2_PUBLIC_IP
```

Open http://localhost:8082 while the SSH connection remains open. No separate inbound rule for port 8082 is necessary.

## 6. Lab E — Versioning, rebuild and rollback

Edit index.html, changing Version 1 to Version 2:

```bash
nano index.html
docker build -t lab2-web:v2 .
docker history lab2-web:v2
docker run -d --name lab2-web-v2 -p 127.0.0.1:8083:80 lab2-web:v2
curl http://127.0.0.1:8082
curl http://127.0.0.1:8083
```

Observe two independent application versions running from different images. v1 remains unchanged.

To demonstrate rollback to v1 on port 8083:

```bash
docker stop lab2-web-v2
docker rm lab2-web-v2
docker run -d --name lab2-web-rollback -p 127.0.0.1:8083:80 lab2-web:v1
curl http://127.0.0.1:8083
```

This is a simplified replacement rollback, not a zero-downtime deployment. Kubernetes Deployments and CI/CD systems automate controlled releases and rollback.

### Add a second tag to the same image

```bash
docker tag lab2-web:v2 lab2-web:latest
docker image ls lab2-web
```

v2 and latest should show the same image ID. This does not create a second independent image filesystem. A future rebuild or retag can move latest.

## 7. Lab F — Dockerfile instructions in detail

> **Related lab:** Recall container runtime commands and execution from [Lab 01 - Docker containers](Lab_01_Docker_Containers.md). Kubernetes command and args are covered in [Lab 06 - Pods](../02-workloads-and-scheduling/Lab_06_Working_with_Kubernetes_Pods.md).

The simplest way to understand the instructions is to package an actual application. We will create a Python HTTP server using only the standard library, so no external Python package installation or framework knowledge is required. The separate RUN exercise demonstrates installing dependencies.

### Step 1: Create application code

```bash
mkdir -p ~/docker-lab02/python
cd ~/docker-lab02/python
nano app.py
```

Paste:

```python
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

MESSAGE = os.getenv("APP_MESSAGE", "Hello from Docker!")

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (MESSAGE + "\n").encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

This is a training server only, not a production-grade HTTP service. It listens on all container interfaces on port 8000 so Docker can forward traffic to it.

### Step 2: Write the Dockerfile

```bash
nano Dockerfile
```

Paste:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
ARG APP_VERSION=1.0
LABEL app.version="${APP_VERSION}"
ENV APP_MESSAGE="Hello from my Python image"
ENV PYTHONUNBUFFERED=1
RUN useradd --create-home --uid 10001 appuser
COPY app.py .
USER appuser
EXPOSE 8000
CMD ["python", "app.py"]
```

| Instruction | Stage | Meaning in our example |
|---|---|---|
| FROM | Build | Starts from an image containing Python. |
| WORKDIR | Build/runtime config | Creates /app if needed and sets it as the working directory for subsequent instructions and default runtime command. |
| ARG | Build | Declares build-time APP_VERSION; can be supplied with --build-arg. |
| LABEL | Metadata | Records version metadata. |
| ENV | Build/runtime config | Defines environment defaults available in containers, overridable at runtime. |
| RUN | Build | Executes useradd during image construction. |
| COPY | Build | Copies app.py into /app inside the image. |
| USER | Build/runtime config | Sets the default user for subsequent RUN and runtime commands. |
| EXPOSE | Metadata | Documents container port 8000. |
| CMD | Runtime config | Defines the default executable/arguments used on container start. |

The app only reads its source and serves responses; it does not require root or write access to /app. Port 8000 is non-privileged.

### Step 3: Exclude unnecessary files

```bash
nano .dockerignore
```

Paste:

```text
.git
__pycache__/
*.pyc
.env
*.pem
*.log
.venv/
```

.dockerignore keeps matching files out of the build context. It reduces build transfer overhead and helps prevent unintentional inclusion of local files. Never put secrets directly in Dockerfiles, ENV or ARG. Secret patterns alone do not guarantee sensitive files are excluded.

### Step 4: Build and run

```bash
docker build -t lab2-python:v1 --build-arg APP_VERSION=1.0 .
docker run -d --name lab2-python -p 127.0.0.1:8084:8000 lab2-python:v1
curl http://127.0.0.1:8084
docker exec lab2-python whoami
docker image inspect lab2-python:v1
```

Expected: Hello from my Python image; whoami prints appuser. Inspect shows app.version and the ENV configuration.

### Step 5: Override configuration at runtime

```bash
docker run -d --name lab2-python-custom -p 127.0.0.1:8085:8000 -e APP_MESSAGE="Custom environment message" lab2-python:v1
curl http://127.0.0.1:8085
```

The same image runs with a different setting, without rebuilding. This is useful for development, testing and production environments.

ARG is scoped to the build and is not automatically a container environment variable. ENV persists as a default; neither is appropriate for embedding passwords.

## 8. Lab G — RUN vs CMD vs ENTRYPOINT

| Instruction | When? | Common use |
|---|---|---|
| RUN | During image build. | Install packages, create directories, compile code. |
| CMD | When a container starts, as its default command/arguments. | Launch application or define default parameters. |
| ENTRYPOINT | When a container starts, as its configured executable. | Make an image behave like a specific tool. |

Only the final CMD and final ENTRYPOINT in a stage take effect. Exec form (JSON array) is preferred for directly executing a program and giving it normal signal handling.

### Create a simple command-line image

```bash
mkdir -p ~/docker-lab02/commands
cd ~/docker-lab02/commands
nano Dockerfile
```

Paste:

```dockerfile
FROM ubuntu:24.04
RUN echo "Created during build" > /build-note.txt
ENTRYPOINT ["echo"]
CMD ["Default message"]
```

Build and test:

```bash
docker build -t lab2-echo:v1 .
docker run --rm lab2-echo:v1
docker run --rm lab2-echo:v1 "Custom message"
docker run --rm --entrypoint cat lab2-echo:v1 /build-note.txt
```

Expected output in order:

```text
Default message
Custom message
Created during build
```

The custom runtime argument replaces CMD and is passed to ENTRYPOINT. --entrypoint explicitly replaces the configured executable.

Compare with an image that has only CMD: runtime commands ordinarily replace CMD completely (assuming no inherited entrypoint changes the behavior).

### COPY vs ADD

- COPY copies files from the build context into the image; preferred for ordinary local files.
- ADD can additionally unpack supported local tar archives and fetch supported remote sources. Use it only when the additional behavior is intentional.
- Neither is the same as a runtime volume or bind mount.

## 9. Lab H — Install software using RUN; build caching

```bash
mkdir -p ~/docker-lab02/tools
cd ~/docker-lab02/tools
nano message.txt
```

Write: My container tools image

Create Dockerfile:

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY message.txt .
CMD ["cat", "message.txt"]
```

Build:

```bash
docker build -t lab2-tools:v1 .
docker run --rm lab2-tools:v1
docker run --rm lab2-tools:v1 curl --version
docker history lab2-tools:v1
```

Explanation: apt-get update refreshes package indexes; apt-get install installs curl; --no-install-recommends avoids extra recommended packages; removing package lists in the same RUN step reduces unused image content. The backslash continues the instruction across lines.

Build exactly the same image again:

```bash
docker build -t lab2-tools:v1 .
```

Observe cached steps. Now edit message.txt and repeat:

```bash
nano message.txt
docker build -t lab2-tools:v2 .
docker run --rm lab2-tools:v2
```

The COPY step must reflect the new file, while earlier unchanged steps can be reused. Place stable dependency installation before frequently changing application files.

### Rebuild without cache or refresh base

```bash
docker build --no-cache -t lab2-tools:v2 .
docker build --pull -t lab2-tools:v2 .
```

--no-cache forces build steps to run again; it does not by itself request a newer base image. --pull checks for a newer base image for the referenced tag. Combine them if needed. Avoid unnecessary no-cache builds: they are slower and use more bandwidth.

## 10. Lab I — Optional multi-stage build and health checks

Multi-stage builds separate build tools from runtime contents. For a simple demo, generate a web page using a build stage, then copy only the output into a final Nginx image.

```bash
mkdir -p ~/docker-lab02/multistage
cd ~/docker-lab02/multistage
nano Dockerfile
```

Paste:

```dockerfile
FROM python:3.13-slim AS builder
WORKDIR /build
RUN python -c "from pathlib import Path; Path('index.html').write_text('<h1>Built in stage one</h1>')"

FROM nginx:alpine
COPY --from=builder /build/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

```bash
docker build -t lab2-multi:v1 .
docker run -d --name lab2-multi -p 127.0.0.1:8086:80 lab2-multi:v1
curl http://127.0.0.1:8086
docker image ls lab2-multi
```

The final image is based on Nginx and includes the generated page, not the entire Python builder filesystem. In real CI/CD, a builder might compile Go/Java code or produce a frontend bundle.

Other useful Dockerfile instructions (reference only):

| Instruction | Purpose |
|---|---|
| HEALTHCHECK | Defines a command that periodically tests container health. It reports health status; standalone Docker does not automatically restart a container merely because it becomes unhealthy. |
| VOLUME | Declares a mount point for runtime storage. We manage mounts explicitly in [Lab 03](Lab_03_Docker_Networking_and_Volumes.md). |
| STOPSIGNAL | Sets the initial signal sent when stopping a container. |

Example health check for the Python app (optional, insert into its Dockerfile before CMD and rebuild):

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000', timeout=2).close()"]
```

Kubernetes uses its own liveness, readiness and startup probe configuration; do not assume Dockerfile HEALTHCHECK automatically configures those probes.

## 11. Lab J — Save and load images offline

```bash
cd ~/docker-lab02
docker save -o lab2-web-v1.tar lab2-web:v1
ls -lh lab2-web-v1.tar
docker load -i lab2-web-v1.tar
```

save packages image layers and tags into an archive; load restores them. This is useful when transferring an image to an isolated environment. Loading the archive on the same machine may simply reuse existing image data.

Do not confuse save/load (images) with export/import (container filesystem archive and creating an image from it, with different metadata behavior).

## 12. Lab K — Optional Docker Hub publishing

A registry stores and distributes images. To practice, create or use your own Docker Hub account and repository named lab2-web. Prefer a private repository if working with non-public content. Use only the harmless demo image.

Log in using an approved authentication method. If using a personal access token, enter it at the password prompt, never in the command line, Dockerfile or training notes.

```bash
read -r -p "Docker Hub username: " HUB_USER
docker login -u "$HUB_USER"
docker tag lab2-web:v2 "$HUB_USER/lab2-web:v2"
docker push "$HUB_USER/lab2-web:v2"
```

If using sudo for Docker, keep login and subsequent Docker commands under the same authorized user context. Never share access tokens.

Verify the tag in your repository. On a separate authenticated Docker host:

```bash
read -r -p "Docker Hub username: " HUB_USER
docker pull "$HUB_USER/lab2-web:v2"
docker run --rm "$HUB_USER/lab2-web:v2" cat /usr/share/nginx/html/index.html
```

A private repository requires access and authentication on the receiving host. When done on a shared training VM:

```bash
docker logout
```

Uploading externally is optional and must only be done with your own authorized repository. Image architecture must be compatible with the destination. Alternatives: AWS ECR, Azure Container Registry, Artifact Registry and GitHub Container Registry. Their authentication and naming differ.

## 13. Lab L — Remove images and clean up

Docker may refuse to remove an image that is still referenced by a container. First remove the exact lab containers (including stopped ones).

```bash
docker stop lab2-web-v1 lab2-web-rollback lab2-python lab2-python-custom lab2-multi
docker rm lab2-web-v1 lab2-web-rollback lab2-python lab2-python-custom lab2-multi
docker image ls
docker image rm lab2-web:latest
docker image ls lab2-web
```

If you skipped the optional multi-stage exercise, omit lab2-multi. If your assigned port was occupied and you did not create a container, omit that name too. Removing latest normally just removes that reference; v2 still refers to its image.

You can keep everything for revision, or remove the specific custom images you created:

```bash
docker image rm lab2-web:v1 lab2-web:v2
docker image rm lab2-python:v1 lab2-echo:v1 lab2-tools:v1 lab2-tools:v2
docker image rm lab2-manual-image:v1
```

If created, remove lab2-multi:v1 and your own local registry tag separately.

```bash
docker system df
```

| Command | Purpose |
|---|---|
| docker rmi IMAGE:TAG | Alias for docker image rm. |
| docker image prune | Removes dangling images not referenced by containers; affects the whole Docker host. |
| docker image prune -a | Removes all unused images, not just dangling ones. |
| docker builder prune | Removes eligible build-cache entries. |

Do not run broad prune commands on shared training hosts unless authorized and you understand the impact. Avoid force-removing images to bypass dependency problems. Removing local image tags does not delete registry copies or archive backups.

## 14. Common troubleshooting

| Symptom | Reason/action |
|---|---|
| Dockerfile not found | Run pwd and ls; use the correct build folder or -f path. |
| COPY file not found | Verify file exists inside the build context and is not excluded by .dockerignore. |
| Image pull failed | Check registry name, tag, internet access, authentication and rate limits. |
| Container exits immediately | Inspect default command and docker logs; a completed one-shot command is normal. |
| Web page not updated | Rebuild with new tag, then create a new container from it. Existing containers do not automatically switch images. |
| Port already allocated | Choose a different host port. |
| Permission denied in container | Review USER and ownership/permissions; do not immediately make everything root or world-writable. |
| Image too large | Use smaller suitable base, clean temporary dependencies, exclude unneeded files, use multi-stage builds. |
| Push denied | Login as correct account, tag with authorized registry namespace, verify repository permission. |
| Unexpected old package layer | Review cache behavior; use --pull and/or --no-cache deliberately. |
| Image removal conflict | Find containers referencing the image; stop/remove only those intended. |

## 15. Independent practice

1. Create a Dockerfile based on nginx:alpine with your own HTML page.
2. Build image practice-web:v1 and run a container on host loopback port 8092.
3. Inspect image history and its default command configuration.
4. Edit HTML, build practice-web:v2 and run a second container on 8093.
5. Verify the pages are different.
6. Tag v2 as latest and verify the image IDs.
7. Save v2 to an archive and load it again.
8. Stop and remove your two containers, then remove the three tags.

Instructor solution (create Dockerfile and index.html using the pattern in Lab D in a separate directory):

```bash
docker build -t practice-web:v1 .
docker run -d --name practice-v1 -p 127.0.0.1:8092:80 practice-web:v1
docker history practice-web:v1
docker image inspect practice-web:v1
# Edit index.html before this next build.
docker build -t practice-web:v2 .
docker run -d --name practice-v2 -p 127.0.0.1:8093:80 practice-web:v2
curl http://127.0.0.1:8092
curl http://127.0.0.1:8093
docker tag practice-web:v2 practice-web:latest
docker image ls practice-web
docker save -o practice-web-v2.tar practice-web:v2
docker load -i practice-web-v2.tar
docker stop practice-v1 practice-v2
docker rm practice-v1 practice-v2
docker rmi practice-web:v1 practice-web:v2 practice-web:latest
```

## 16. Command cheat sheet

| Command | Purpose |
|---|---|
| docker pull IMAGE:TAG | Download image. |
| docker images / docker image ls | List local images. |
| docker image inspect IMAGE | Examine metadata. |
| docker history IMAGE | Examine build history. |
| docker build -t NAME:TAG . | Build image from current context. |
| docker build -f Dockerfile.dev -t NAME . | Build using alternate Dockerfile. |
| docker build --no-cache -t NAME . | Rebuild without cached steps. |
| docker build --pull -t NAME . | Check for updated base image. |
| docker tag SOURCE TARGET | Assign another tag. |
| docker commit CONTAINER IMAGE | Snapshot container filesystem changes, excluding mounted data. |
| docker login | Authenticate to registry. |
| docker push IMAGE | Upload image to registry. |
| docker save -o image.tar IMAGE | Save image archive. |
| docker load -i image.tar | Load image archive. |
| docker rmi IMAGE | Remove image or a tag. |
| docker system df | Summarize storage usage. |

## 17. Knowledge check

1. Why is an image different from a container?
2. Why does changing a running container not change its image?
3. What is the purpose of the dot in docker build?
4. Is EXPOSE enough to publish a port on the host?
5. What is the difference between RUN and CMD?
6. What is the difference between CMD and ENTRYPOINT?
7. What does adding a tag do?
8. Why should frequently changing files be copied after dependency installation?
9. Why is a Dockerfile better than manually committing containers?
10. Why use a multi-stage build?

Answers: (1) Template versus instance; (2) writable container layer; (3) build context; (4) no, publish with -p or -P as appropriate; (5) build versus runtime defaults; (6) default arguments/command versus configured executable; (7) another reference; (8) better cache reuse; (9) reviewable, reproducible build instructions; (10) omit unnecessary build dependencies from final runtime image.

## 18. Best practices and CKA connection

- Choose trusted, maintained base images; prefer approved version tags or digests and rebuild regularly with security updates.
- Run as a non-root user when feasible; avoid embedding secrets in an image.
- Use a .dockerignore file and keep the build context small.
- Use exec-form startup commands and keep the primary application in the foreground.
- Use versioned image tags; do not assume latest is immutable.
- Prefer rebuild/redeploy over manual edits in a running application.
- Use a registry and CI/CD to distribute approved images.

In Kubernetes, Pod specifications reference images in container image fields. The node's runtime (such as containerd) pulls and runs the image. Docker Engine does not have to be installed on Kubernetes nodes. Image distribution, imagePullPolicy, and private registry credentials are separate Kubernetes concepts.

**Next:** [Lab 03](Lab_03_Docker_Networking_and_Volumes.md) — Docker Networking and Volumes.

## References

Official Docker documentation:
- https://docs.docker.com/reference/cli/docker/image/
- https://docs.docker.com/reference/dockerfile/
- https://docs.docker.com/build/concepts/dockerfile/
- https://docs.docker.com/build/cache/
- https://docs.docker.com/build/cache/optimize/
- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/build/building/best-practices/

