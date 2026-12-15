# Day 50 - Docker Best Practices (Multi-Stage Builds, Non-Root User, Layer Caching, .dockerignore) & Docker Architecture

[← Docker notes](../README.md) · [All notes](../../README.md)

> **In short:** Getting a container to run is easy. Making it **small, fast to build and safe** is what real projects need. Today covers the **14 Docker best practices**, with the most important ones done by hand: **multi-stage builds** (ship only the output, not the build tools), **non-root user**, **layer caching** (put things that change often at the bottom), **`.dockerignore`**, read-only mounts, resource limits and image scanning. Then **Docker architecture**: what the client, daemon and registry each do, and what happens step by step when you type `docker run nginx`.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Volume recap · 14 best practices · layer caching · multi-stage builds · non-root user · Docker architecture | How to build images that are small, fast and safe, and how Docker works inside |
| **Part 2: Lab** | Multi-stage Go app → non-root user → layer caching with Node.js → `.dockerignore` → read-only mount → resource limits → image scan | Apply each best practice on a real server and see the difference |
| **Part 3: Architecture lab** | `docker version`, `docker info`, watching `docker run` pull an image | See the client, daemon and registry working together |

**Before this:** [Day 47 - Docker Intro](../day-47-docker-intro-images-containers-dockerfile/README.md) · [Day 48 - Dockerfile Instructions](../day-48-dockerfile-instructions-roboshop-containers/README.md) · [Day 49 - Networks, Volumes & Compose](../day-49-docker-networks-compose-volumes/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Volume recap: host folder vs named volume](#1-volume-recap-host-folder-vs-named-volume)
2. [Docker best practices: the full list](#2-docker-best-practices-the-full-list)
3. [Layer caching](#3-layer-caching)
4. [Multi-stage builds](#4-multi-stage-builds)
5. [Don't run as root](#5-dont-run-as-root)
6. [The smaller practices, one by one](#6-the-smaller-practices-one-by-one)
7. [Docker architecture](#7-docker-architecture)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Build a Go app the single-stage way](#step-1-build-a-go-app-the-single-stage-way)
- [Step 2: Rebuild it as a multi-stage build](#step-2-rebuild-it-as-a-multi-stage-build)
- [Step 3: Run it as a non-root user](#step-3-run-it-as-a-non-root-user)
- [Step 4: Layer caching: the slow order](#step-4-layer-caching-the-slow-order)
- [Step 5: Layer caching: the fast order](#step-5-layer-caching-the-fast-order)
- [Step 6: Keep junk out with .dockerignore](#step-6-keep-junk-out-with-dockerignore)
- [Step 7: Mount config read-only](#step-7-mount-config-read-only)
- [Step 8: Limit CPU and memory](#step-8-limit-cpu-and-memory)
- [Step 9: Scan the image for vulnerabilities](#step-9-scan-the-image-for-vulnerabilities)

**Part 3: Architecture lab**
- [Step 10: See the client and the daemon](#step-10-see-the-client-and-the-daemon)
- [Step 11: Watch docker run pull from the registry](#step-11-watch-docker-run-pull-from-the-registry)
- [Step 12: Clean up](#step-12-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Volume recap: host folder vs named volume

**Definition:** `-v <source>:<path-in-container>` mounts storage from the server into the container, so data survives when the container is removed. Full explanation and lab: [Day 49 - Volumes](../day-49-docker-networks-compose-volumes/README.md#5-volumes-unnamed-vs-named).

| Type | Example | Who manages it |
|---|---|---|
| Host folder (bind mount) | `docker run -d -v /home/ec2-user/nginx-html:/usr/share/nginx/html nginx:1.27` | We do (`mkdir`, permissions, backups) |
| Named volume ✅ | `docker volume create nginx-data` then `docker run -d -v nginx-data:/usr/share/nginx/html nginx:1.27` | Docker (`/var/lib/docker/volumes/nginx-data/_data`) |

> **One-liner:** A host folder is a path we choose and manage; a named volume is created and managed by Docker, and is preferred for app data.

## 2. Docker best practices: the full list

**Definition:** **Best practices** are the habits that turn "it runs" into an image that is **small** (faster to pull, cheaper to store), **fast to build** (good for CI/CD) and **secure** (fewer tools, no root, no secrets).

| # | Best practice | Why | Where |
|---|---|---|---|
| 1 | Use a **user-defined bridge network** | Container names work as DNS | [Day 49](../day-49-docker-networks-compose-volumes/README.md#3-docker-networks) |
| 2 | Use **Docker volumes** (named) | Data survives container removal | [Day 49](../day-49-docker-networks-compose-volumes/README.md#5-volumes-unnamed-vs-named) |
| 3 | Pass **environment values at run time** | One image works in dev, QA and prod | [Section 6](#6-the-smaller-practices-one-by-one) |
| 4 | Use **official, minimal** base images | Fewer packages = smaller image, fewer vulnerabilities | [Section 6](#6-the-smaller-practices-one-by-one) |
| 5 | Use **multi-stage builds** | Ship only the output, not the build tools | [Section 4](#4-multi-stage-builds), [Lab 1–2](#step-1-build-a-go-app-the-single-stage-way) |
| 6 | **Don't run as root** | A hacked container doesn't get root | [Section 5](#5-dont-run-as-root), [Lab 3](#step-3-run-it-as-a-non-root-user) |
| 7 | **Pin a specific version**, never `latest` | Same build every time | [Section 6](#6-the-smaller-practices-one-by-one) |
| 8 | Use **layer caching** well | Faster rebuilds | [Section 3](#3-layer-caching), [Lab 4–5](#step-4-layer-caching-the-slow-order) |
| 9 | Add **health checks** | Restart unhealthy containers | Later, in Kubernetes (liveness/readiness probes) |
| 10 | **No secrets** in the image | Anyone who pulls the image can read them | Later, in Kubernetes (Secrets) |
| 11 | **Scan images** for vulnerabilities | Find known CVEs before you ship | [Lab 9](#step-9-scan-the-image-for-vulnerabilities) |
| 12 | Mount configs **read-only** when needed | The app can't change its own config | [Lab 7](#step-7-mount-config-read-only) |
| 13 | **Limit resources** (CPU, memory) | One container can't eat the whole server | [Lab 8](#step-8-limit-cpu-and-memory) |
| 14 | Use **`.dockerignore`** | Don't send or copy files Docker doesn't need | [Lab 6](#step-6-keep-junk-out-with-dockerignore) |

> **One-liner:** Docker best practices keep images small, builds fast and containers secure: minimal pinned base images, multi-stage builds, non-root user, good layer order, `.dockerignore`, no secrets, scanning and resource limits.

## 3. Layer caching

![Layer caching](images/03-layer-caching.svg)

**Definition:** Every Dockerfile instruction creates one **layer**. When you build again, Docker **reuses a cached layer if that instruction and its input files didn't change**. As soon as one layer changes, **that layer and every layer below it** are rebuilt.

- `FROM node:24.11.1-alpine` → one layer. For the next instruction, Docker starts a temporary **intermediate container** from it, runs the instruction, saves the result as a new layer, and removes the temporary container.
- If `COPY . .` comes **before** `RUN npm install`, any code change breaks the cache at `COPY`, so `npm install` runs again every time (slow).
- If we copy only `package.json` first, run `npm install`, and copy the code **last**, a code change rebuilds only the last layer (fast).

**Real-life analogy:** packing a suitcase. Put the things you never change (shoes, jacket) at the bottom and the things you swap every trip on top. Changing the top item doesn't make you unpack the whole bag.

| | Slow order ❌ | Fast order ✅ |
|---|---|---|
| Dockerfile | `COPY . .` → `RUN npm install` | `COPY package.json .` → `RUN npm install` → `COPY . .` |
| Change one line in `server.js` → | `npm install` runs again | `npm install` is `CACHED` |

**Rules:**
- Put instructions that **change often** (copying your code) at the **bottom**.
- **Combine** related `RUN`, `LABEL` and `ENV` lines into one, so there are fewer layers:

```dockerfile
RUN dnf install -y nodejs && \
    dnf clean all
```

> **One-liner:** Each instruction is a layer; Docker reuses unchanged layers, so put rarely changing steps on top and the code that changes often at the bottom.

## 4. Multi-stage builds

![Multi-stage build](images/01-multi-stage-build.svg)

**Definition:** A **multi-stage build** has **several `FROM` instructions in one Dockerfile**. Each `FROM` starts a new **stage**. The first stage has the heavy tools (compilers, dev dependencies, cache) to **build** the app; the last stage copies **only the output** (`COPY --from=build ...`) into a small image. Everything else is left behind.

- **Stage 1 (build):** `FROM golang:1.24 AS build`. Has the Go compiler; builds the binary.
- **Stage 2 (run):** `FROM alpine:3.21`. Copies only the binary from stage 1.
- The final image is only stage 2: **much smaller**, and **more secure** because no compiler or build tools are inside for an attacker to use.

**Real-life analogy:** a bakery kitchen has ovens, mixers and flour everywhere. The customer only gets the cake in a box. You don't ship the kitchen.

```
Stage 1: build (golang:1.24, big)        Stage 2: run (alpine:3.21, small)
┌──────────────────────────────┐         ┌──────────────────────────┐
│ Go compiler, source, cache   │         │ alpine base              │
│ go build  ──► /app/app  ─────┼─COPY───►│ /app/app   (only this)   │
└──────────────────────────────┘ --from  └──────────────────────────┘
        thrown away                         this is the final image
```

| | Single-stage ❌ | Multi-stage ✅ |
|---|---|---|
| What's in the final image | Compiler + source + cache + app | Only the app |
| Size | Big (hundreds of MB) | Small (tens of MB or less) |
| Attack surface | Large: many tools inside | Small |

> **One-liner:** A multi-stage build uses several FROM stages in one Dockerfile: build with the heavy image, then copy only the output into a small final image, so the image is smaller and safer.

## 5. Don't run as root

**Definition:** By default a container runs as **root**. Best practice is to create a **normal or system user** in the Dockerfile and switch to it with `USER`, so the app runs **without root rights**.

- Root inside a container is the same user ID (0) as root on the server.
- If someone breaks into an app running as root, they have full power inside the container, and a bug in Docker could let them reach the server.
- As a normal user, they can't install packages or change system files.

**Real-life analogy:** a hotel guest gets a room key, not the master key. If the key is stolen, only one room is at risk.

```dockerfile
RUN addgroup -S app && adduser -S app -G app   # -S = system user/group (alpine)
USER app
```

| | Runs as root ❌ | Runs as non-root ✅ |
|---|---|---|
| `whoami` inside | `root` | `app` |
| Can install packages / change system files | ✅ Yes | ❌ No |
| Damage if hacked | High | Limited |

> **One-liner:** Create a normal user in the Dockerfile and switch with USER, so a hacked container doesn't get root.

## 6. The smaller practices, one by one

**Environment at run time (#3).**
**Definition:** Don't bake environment-specific values (DB host, URLs) into the image. Pass them when you **run** it with `-e`, so the **same image** goes to dev, QA and prod.

```bash
docker run -d -e MONGO_URL="mongodb://mongodb:27017/catalogue" catalogue:v1
```

**Official minimal images (#4).**
**Definition:** Use images from **official** publishers (Docker Official Images, verified publishers) and pick the **small** variant: `alpine`, `slim`, or distroless. Fewer packages means a smaller image and fewer vulnerabilities.

| Image | Approx. size |
|---|---|
| `node:24.11.1` (Debian full) | ~1 GB |
| `node:24.11.1-alpine` ✅ | ~150 MB |

**Pin a version (#7).**
**Definition:** `latest` is just a tag that moves; today's build and next month's build can get different base images. Always pin a specific version (`nginx:1.27`, `node:24.11.1-alpine`), so builds are repeatable.

**Health checks (#9) and no secrets (#10).** Not in plain Docker for now: we'll do both in **Kubernetes** with probes and Secrets. Never put a password in `ENV` or `COPY` a `.env` file into the image; anyone who pulls it can read it with `docker history` or `docker inspect`.

**Scan images (#11).**
**Definition:** An image scanner (Trivy, Docker Scout, Amazon ECR scanning) checks every package in the image against a list of **known vulnerabilities (CVEs)** and shows their severity.

**Read-only mounts (#12).**
**Definition:** Add `:ro` to a volume (`-v ./nginx.conf:/etc/nginx/nginx.conf:ro`) so the container can **read** the config but **not change** it.

**Limit resources (#13).**
**Definition:** `--memory 256m --cpus 0.5` caps what one container can use, so a memory leak in one app can't take down every container on the server.

**.dockerignore (#14).**
**Definition:** A `.dockerignore` file lists files and folders that Docker should **not send** to the build (like `.gitignore`). Smaller build context = faster builds, and secrets like `.env` or `.git` never end up in the image by mistake.

```
.git
node_modules
.env
*.log
```

> **One-liner:** Pass config at run time, start from official minimal pinned images, scan them, mount configs read-only, cap CPU/memory, and keep junk out with `.dockerignore`.

## 7. Docker architecture

![Docker architecture](images/02-docker-architecture.svg)

**Definition:** Docker is a **client-server** system. The **Docker client** (the `docker` CLI) sends your commands to the **Docker daemon** (`dockerd`, a service running on the server), which does the real work: building images, running containers and pulling images from a **registry**.

| Component | What it is | Responsibility |
|---|---|---|
| **Docker client** | The `docker` CLI you type in | Sends commands (as API calls) to the daemon through `/var/run/docker.sock` |
| **Docker daemon** | `dockerd`, the Docker service (`systemctl status docker`) | Builds images, creates/starts/stops containers, manages networks and volumes, pulls/pushes images |
| **Local image store** ("local registry") | Images already on this server (`docker images`) | Cache: if the image is here, no download needed |
| **Docker registry** (remote) | Docker Hub, Amazon ECR, etc. | Stores and shares images (`docker pull` / `docker push`) |
| **Images and containers** | The objects the daemon manages | Image = template; container = running copy of it |

**What happens on `docker run nginx`:**

1. The **client** sends "run nginx" to the **daemon**.
2. The daemon checks the **local image store**: is `nginx` already here?
3. If **not**, it **pulls** it from the **remote registry** (Docker Hub by default) and stores it locally.
4. The daemon **creates and starts** the container from the image.
5. It replies to the client (with `-d` you get the container ID).

The next `docker run nginx` skips step 3: the image is already local.

**Traffic in and out of a container:**

| Direction | Path |
|---|---|
| **In** (user → app) | User → server IP:**host port** → `-p 8080:80` mapping → container port 80 |
| **Out** (app → internet) | Container → `docker0` bridge → server's network (NAT) → internet |
| **Container → container** | Over the Docker network, by container name on a user-defined bridge |

**Real-life analogy:** a restaurant. You (client) give your order to the waiter; the kitchen (daemon) cooks it. If an ingredient isn't in the fridge (local image store), the kitchen orders it from the supplier (registry) and keeps it in the fridge for next time.

> **One-liner:** The Docker client sends commands to the Docker daemon, which builds and runs containers and pulls images from a registry into the local image store when they aren't there already.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Server** | An EC2 server with Docker installed, as in [Day 47 Steps 1–2](../day-47-docker-intro-images-containers-dockerfile/README.md#step-1-install-docker) |
| **Security group** | Inbound **22**, **8080** and **8081** from your IP |
| **Disk** | At least **20 GB** root volume (the Go and Node images are big) |
| **Cost** | One small server; terminate it at the end |

```bash
ssh ec2-user@<public-ip>
```

---

## Step 1: Build a Go app the single-stage way

Create a folder for the app:

```bash
mkdir -p ~/docker/go-app && cd ~/docker/go-app
```

Create a tiny Go web server:

```bash
vim main.go
```

```go
package main

import (
	"fmt"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "Hello from a multi-stage build")
	})
	http.ListenAndServe(":8080", nil)
}
```

Write a single-stage Dockerfile (everything in one image):

```bash
vim Dockerfile.single
```

```dockerfile
FROM golang:1.24
WORKDIR /app
COPY main.go .
RUN CGO_ENABLED=0 go build -o app main.go
EXPOSE 8080
CMD ["./app"]
```

Build it:

```bash
docker build -f Dockerfile.single -t go-app:single .
```

> `-f` picks a Dockerfile with a different name.

Check its size:

```bash
docker images go-app
```

**Expected:** `go-app:single` is **hundreds of MB** (the whole Go toolchain is inside). Write the size down.

---

## Step 2: Rebuild it as a multi-stage build

Write the multi-stage Dockerfile:

```bash
vim Dockerfile
```

```dockerfile
# Stage 1: build
FROM golang:1.24 AS build
WORKDIR /app
COPY main.go .
RUN CGO_ENABLED=0 go build -o app main.go

# Stage 2: run
FROM alpine:3.21
WORKDIR /app
COPY --from=build /app/app .
EXPOSE 8080
CMD ["./app"]
```

| Line | Meaning |
|---|---|
| `AS build` | Gives stage 1 a name |
| `CGO_ENABLED=0` | Builds a static binary, so it runs on alpine without extra libraries |
| `FROM alpine:3.21` | Starts a new, small stage; stage 1 is left behind |
| `COPY --from=build /app/app .` | Copies only the binary from the `build` stage |

Build it:

```bash
docker build -t go-app:multi .
```

Compare the two sizes:

```bash
docker images go-app
```

**Expected:** `go-app:multi` is **tens of MB or less**, far smaller than `go-app:single` ✅. Note both real numbers from your output.

Run it and test it:

```bash
docker run -d --name go-app -p 8080:8080 go-app:multi
```

```bash
curl localhost:8080
```

**Expected:** `Hello from a multi-stage build` ✅.

---

## Step 3: Run it as a non-root user

Check which user the container runs as now:

```bash
docker exec go-app whoami
```

**Expected:** `root` ❌.

Remove it:

```bash
docker rm -f go-app
```

Add a system user to the run stage of the Dockerfile:

```bash
vim Dockerfile
```

```dockerfile
# Stage 1: build
FROM golang:1.24 AS build
WORKDIR /app
COPY main.go .
RUN CGO_ENABLED=0 go build -o app main.go

# Stage 2: run
FROM alpine:3.21
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=build --chown=app:app /app/app .
USER app
EXPOSE 8080
CMD ["./app"]
```

| Line | Meaning |
|---|---|
| `addgroup -S app && adduser -S app -G app` | Creates a system group and user named `app` (alpine syntax) |
| `--chown=app:app` | The copied binary belongs to `app` |
| `USER app` | Everything after this, and the container itself, runs as `app` |

Build version 2:

```bash
docker build -t go-app:v2 .
```

Run it:

```bash
docker run -d --name go-app -p 8080:8080 go-app:v2
```

Check the user again:

```bash
docker exec go-app whoami
```

**Expected:** `app` ✅.

Try something only root can do:

```bash
docker exec go-app apk add curl
```

**Expected:** `Permission denied` ✅. The app works, but the user can't change the system.

```bash
curl localhost:8080
```

**Expected:** still `Hello from a multi-stage build` ✅.

> We use port 8080 inside the container on purpose: a non-root user can't listen on ports below 1024 (like 80) on many systems.

---

## Step 4: Layer caching: the slow order

Create a small Node.js app:

```bash
mkdir -p ~/docker/node-cache && cd ~/docker/node-cache
```

```bash
vim package.json
```

```json
{
  "name": "node-cache",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

```bash
vim server.js
```

```js
const express = require("express");
const app = express();
app.get("/", (req, res) => res.send("version 1\n"));
app.listen(8081, () => console.log("listening on 8081"));
```

Write the Dockerfile in the **slow** order (code copied before `npm install`):

```bash
vim Dockerfile
```

```dockerfile
FROM node:24.11.1-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

Build it once to fill the cache:

```bash
docker build -t node-cache:slow .
```

Change one line of code:

```bash
sed -i 's/version 1/version 2/' server.js
```

Build again and time it:

```bash
time docker build -t node-cache:slow .
```

**Expected:** `COPY . .` is rebuilt, so **`RUN npm install` runs again** (not `CACHED`) ❌. Note the `real` time.

---

## Step 5: Layer caching: the fast order

Rewrite the Dockerfile so dependencies come first and code comes last:

```bash
vim Dockerfile
```

```dockerfile
FROM node:24.11.1-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
CMD ["node", "server.js"]
```

Build it once to fill the cache:

```bash
docker build -t node-cache:fast .
```

Change the code again:

```bash
sed -i 's/version 2/version 3/' server.js
```

Build again and time it:

```bash
time docker build -t node-cache:fast .
```

**Expected:** `RUN npm install` shows **`CACHED`**, and only `COPY . .` runs ✅. Compare the `real` time with Step 4; on a real app with many dependencies the gap is much bigger.

Run it to check it works:

```bash
docker run -d --name node-cache -p 8081:8081 node-cache:fast
```

```bash
curl localhost:8081
```

**Expected:** `version 3` ✅.

```bash
docker rm -f node-cache
```

---

## Step 6: Keep junk out with .dockerignore

Make a fake big file and a fake secret, like a real project folder often has:

```bash
dd if=/dev/zero of=big.log bs=1M count=200
```

```bash
echo "DB_PASSWORD=secret123" > .env
```

Build and look at the build context size:

```bash
docker build --no-cache -t node-cache:noignore . 2>&1 | grep "transferring context"
```

**Expected:** about **200 MB** sent to the daemon ❌.

Check that the secret got into the image:

```bash
docker run --rm node-cache:noignore cat .env
```

**Expected:** `DB_PASSWORD=secret123` ❌. Anyone who pulls this image can read it.

Create a `.dockerignore`:

```bash
vim .dockerignore
```

```
.git
node_modules
.env
*.log
```

Build again:

```bash
docker build --no-cache -t node-cache:ignore . 2>&1 | grep "transferring context"
```

**Expected:** only a **few KB** sent ✅.

```bash
docker run --rm node-cache:ignore cat .env
```

**Expected:** `No such file or directory` ✅. The secret never reached the image.

Delete the test files:

```bash
rm -f big.log .env
```

---

## Step 7: Mount config read-only

Create a page on the server:

```bash
mkdir -p ~/nginx-html && echo "<h1>Read-only page</h1>" > ~/nginx-html/index.html
```

Mount it into nginx with `:ro` at the end:

```bash
docker run -d --name web -p 8081:80 -v /home/ec2-user/nginx-html:/usr/share/nginx/html:ro nginx:1.27
```

```bash
curl localhost:8081
```

**Expected:** `<h1>Read-only page</h1>` ✅.

Try to change the file from inside the container:

```bash
docker exec web sh -c 'echo hacked > /usr/share/nginx/html/index.html'
```

**Expected:** `Read-only file system` ✅. The container can read the files but not change them.

```bash
docker rm -f web
```

---

## Step 8: Limit CPU and memory

Run nginx with a memory and CPU limit:

```bash
docker run -d --name web --memory 256m --cpus 0.5 nginx:1.27
```

| Option | Meaning |
|---|---|
| `--memory 256m` | At most 256 MB of RAM; above that the container is killed (OOM) |
| `--cpus 0.5` | At most half of one CPU |

Check the limit:

```bash
docker stats --no-stream web
```

**Expected:** the `MEM USAGE / LIMIT` column shows `... / 256MiB` ✅ (without `--memory` it would show the whole server's RAM).

```bash
docker rm -f web
```

---

## Step 9: Scan the image for vulnerabilities

Scan our multi-stage image with Trivy, run as a container (nothing to install):

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.58.1 image --severity HIGH,CRITICAL go-app:v2
```

| Part | Meaning |
|---|---|
| `-v /var/run/docker.sock:...` | Lets Trivy talk to our Docker daemon to read local images |
| `image go-app:v2` | The image to scan |
| `--severity HIGH,CRITICAL` | Show only the serious ones |

Scan the big single-stage image too:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.58.1 image --severity HIGH,CRITICAL go-app:single
```

**Expected:** the single-stage image has **more findings**, because it has many more packages inside ✅. A smaller image has less to attack. In real projects this scan runs in the CI pipeline and fails the build on CRITICAL findings.

---

# Part 3: Architecture lab

## Step 10: See the client and the daemon

Show the client and server (daemon) versions:

```bash
docker version
```

**Expected:** two blocks, **`Client:`** (the CLI) and **`Server: Docker Engine`** (the daemon, with `containerd` and `runc` under it) ✅. They are two separate programs.

Check that the daemon is a service on the server:

```bash
systemctl status docker
```

**Expected:** `active (running)`, process `dockerd` ✅.

See the socket the client uses to talk to the daemon:

```bash
ls -l /var/run/docker.sock
```

**Expected:** a socket file (`srw-rw----`) owned by `root:docker` ✅.

Show what the daemon manages and which registry it uses:

```bash
docker info | grep -E "Containers|Images|Registry|Docker Root Dir"
```

**Expected:** container and image counts, `Docker Root Dir: /var/lib/docker` (the local image store) and `Registry: https://index.docker.io/v1/` (Docker Hub) ✅.

---

## Step 11: Watch docker run pull from the registry

Make sure the image is **not** local:

```bash
docker rmi nginx:1.27
```

Run it:

```bash
docker run -d --name web nginx:1.27
```

**Expected:** `Unable to find image 'nginx:1.27' locally` → `Pulling from library/nginx` → `Downloaded newer image` → container ID ✅. The daemon didn't find it locally, so it pulled it from the registry.

```bash
docker rm -f web
```

Run it again:

```bash
docker run -d --name web nginx:1.27
```

**Expected:** only the container ID, **no pull** ✅. The image is now in the local image store.

```bash
docker rm -f web
```

---

## Step 12: Clean up

Remove the containers and images from today:

```bash
docker rm -f go-app
```

```bash
docker rmi go-app:single go-app:multi go-app:v2 node-cache:slow node-cache:fast node-cache:noignore node-cache:ignore
```

Remove unused images and build cache:

```bash
docker system prune -a
```

Then **terminate the EC2 server** if you're done.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `exec ./app: no such file or directory` on alpine | Binary was built with CGO and needs glibc | Build with `CGO_ENABLED=0` |
| `no space left on device` during build | Go and Node images are big | Use a 20 GB disk, or `docker system prune -a` |
| `permission denied` running `./app` as `app` user | The binary is owned by root without execute rights for others | Use `COPY --from=build --chown=app:app` |
| `bind: permission denied` on port 80 as non-root | Non-root users can't use ports below 1024 | Listen on 8080 inside, map with `-p 80:8080` |
| `npm install` runs on every build | Code is copied before `npm install` | Copy `package.json` first, code last |
| `.env` file found inside the image | No `.dockerignore` | Add `.env` to `.dockerignore` and rebuild |
| `manifest unknown` on pull | That version tag doesn't exist | Check the tag on Docker Hub |
| Container exits with code `137` | It went over its `--memory` limit (OOM kill) | Raise the limit or fix the memory use |

## What I learned

| Topic | One line |
|---|---|
| Volumes | Host folder = we manage it; named volume = Docker manages it ✅ |
| Best practices | Small, fast to build, secure: 14 habits |
| Layer caching | Each instruction = layer; change one → it and all below rebuild; code at the bottom |
| Multi-stage builds | Several `FROM`s; build in a big image, copy only the output to a small one |
| Non-root user | `adduser` + `USER`; a hacked container doesn't get root |
| Pin versions | `nginx:1.27`, never `latest` |
| `.dockerignore` | Smaller build context, no secrets in the image |
| Read-only / limits / scan | `:ro`, `--memory --cpus`, Trivy |
| Architecture | Client → daemon → local image store → registry if missing |

```
docker run nginx:1.27
   │ client (CLI) ──/var/run/docker.sock──► daemon (dockerd)
   │                                          │ image local?
   │                              no ─────────┼──► pull from registry (Docker Hub / ECR)
   │                                          ▼
   └────────── container ID ◄──────── create + start container
```

---

## Interview questions

### ⭐ Very Important

1. **Explain Docker architecture. What are the components and their responsibilities?**
   Docker is client-server. The **client** (`docker` CLI) sends commands as API calls over `/var/run/docker.sock` to the **daemon** (`dockerd`), which builds images, runs containers and manages networks and volumes. Images are kept in the **local image store**, and the daemon pulls missing ones from a **registry** like Docker Hub or ECR, and pushes images there.

2. **What happens when you run `docker run nginx`?**
   The client sends the request to the daemon. The daemon checks whether the image exists locally; if not, it pulls it from the registry and stores it locally. Then it creates and starts the container and returns the container ID to the client.

3. **How does traffic go in and out of a container?**
   In: user → server IP and host port → `-p` port mapping → container port. Out: container → `docker0` bridge → NAT through the server's network → internet. Containers on the same user-defined network talk by name.

4. **What Docker best practices have you implemented?**
   In my projects (RoboShop containers and a Go app), I used these:
   - **Pinned, minimal base images:** `node:24.11.1-alpine`, not `node:latest`, so builds repeat and the image stays small.
   - **Multi-stage builds:** build the Go app in a `golang` stage and copy only the binary into a small runtime stage with `COPY --from=build`. The final image has no compiler inside, so it is much smaller.
   - **Non-root user:** `adduser` plus `USER app` in the Dockerfile, so a hacked app doesn't get root.
   - **Layer order for caching:** copy `package.json` and run `npm install` first, copy the code last.
   - **`.dockerignore`:** keeps `.git`, `node_modules` and `.env` out of the build context, so builds are faster and secrets stay out of the image.
   - **No secrets in images:** passwords go in at run time (`-e` / env file, or AWS Secrets Manager), never in `ENV`.
   - **Runtime limits:** config mounted read-only (`:ro`) and `--memory` / `--cpus` limits on containers.
   - **Image scanning:** Trivy to find CVEs before pushing.

   > **One-liner:** Small pinned base, multi-stage, non-root, cache-friendly layer order, `.dockerignore`, no secrets, limits and scanning.

5. **What is a multi-stage build and why use it?**
   A Dockerfile with several `FROM` stages. The first stage has compilers and dev dependencies to build the app; the final stage copies only the output with `COPY --from`. The image is much smaller and more secure.

6. **Why shouldn't a container run as root, and how do you avoid it?**
   If the app is hacked, the attacker gets root inside the container and has a better chance of escaping to the server. Create a user in the Dockerfile (`adduser`) and switch with `USER`.

7. **How does Docker layer caching work, and how do you use it?**
   - Every Dockerfile instruction (`FROM`, `RUN`, `COPY`…) creates a **layer**, and layers stack on top of each other.
   - On a rebuild, Docker checks each instruction from top to bottom. If the instruction **and its input files** haven't changed, Docker reuses the saved layer (you see `CACHED`). For `COPY`/`ADD` it compares the files' checksums.
   - As soon as one layer changes, **that layer and every layer after it** are rebuilt, even if they didn't change.

   So the **order** matters:

   ```dockerfile
   # ❌ Slow: any code change breaks the cache at COPY, so npm install runs every time
   COPY . .
   RUN npm install

   # ✅ Fast: npm install is CACHED until package.json changes
   COPY package.json .
   RUN npm install
   COPY . .
   ```

   How I use it: put steps that rarely change (base image, installing packages and dependencies) at the **top**, and the app code that changes often at the **bottom**. I also join related `RUN` lines with `&&` to keep fewer layers, and use `.dockerignore` so junk files don't break the cache.

   > **One-liner:** Each instruction is a layer; Docker reuses unchanged layers, but one change rebuilds everything after it, so put rarely changing steps first and code last.

### Other Questions

1. **Why not use the `latest` tag?**
   `latest` moves to a new version without notice, so two builds of the same Dockerfile can be different. Pin a version for repeatable builds.

2. **What is `.dockerignore`?**
   A file listing what not to send to the build context, like `.git`, `node_modules`, `.env` and logs. Builds are faster and secrets don't end up in the image.

3. **How do you keep secrets out of a Docker image?**
   Never `ENV` or `COPY` them in; add `.env` to `.dockerignore`. Pass them at run time, or from a secret store (Kubernetes Secrets, AWS Secrets Manager).

4. **What does `--memory 256m --cpus 0.5` do?**
   Caps the container at 256 MB of RAM and half a CPU. If it uses more memory, it's killed (exit code 137).

5. **What does `:ro` on a volume mean?**
   The container can read the mounted files but can't change them; useful for config files.

6. **How do you scan an image for vulnerabilities?**
   With a scanner like Trivy, Docker Scout or ECR image scanning; it lists known CVEs by severity. In CI, fail the build on CRITICAL findings.

7. **What is an intermediate container?**
   During a build, Docker starts a temporary container from the previous layer, runs the next instruction in it, saves the result as a new layer and removes the container.
