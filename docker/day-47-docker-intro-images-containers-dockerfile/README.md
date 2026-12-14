# Day 47 - Docker Intro: Bare Metal → VMs → Containers, Images, Containers & Dockerfile (FROM, RUN, CMD)

[← Docker notes](../README.md) · [All notes](../../README.md)

> **In short:** Apps first ran on **physical servers** (slow to get, one big app). Then **virtual machines** split one server into many (faster, but each VM carries a full OS). **Containers** go one step further: many small apps share one OS kernel, start in seconds and are only MBs in size. With **Docker** we **build an image** (the packed app) and **run it as a container** (the running app). We write our own image as a **Dockerfile**: `FROM` picks the base OS, `RUN` installs things at build time, and `CMD` starts the app when the container starts.

## About this class

This is where Docker starts: why containers exist, and our first images and containers.

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Bare metal → virtualisation → containers · container advantages · image vs container · Docker basics · Dockerfile: FROM, RUN, CMD | Why we moved to containers and how Docker builds and runs them |
| **Part 2: Lab** | Install Docker on EC2 → pull and run nginx → ports, names, exec, logs → build our own images with FROM, RUN, CMD → push to Docker Hub | Do it on one EC2 server in your AWS account |

## Table of Contents

**Part 1: Concepts**
1. [Bare metal servers: the legacy way](#1-bare-metal-servers-the-legacy-way)
2. [Virtualisation: many VMs on one server](#2-virtualisation-many-vms-on-one-server)
3. [Containers: many apps on one OS](#3-containers-many-apps-on-one-os)
4. [Container advantages](#4-container-advantages)
5. [Image vs container](#5-image-vs-container)
6. [Docker basics: commands and where data lives](#6-docker-basics-commands-and-where-data-lives)
7. [Dockerfile: FROM, RUN, CMD](#7-dockerfile-from-run-cmd)
8. [RUN vs CMD](#8-run-vs-cmd)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Install Docker](#step-1-install-docker)
- [Step 2: Run Docker without sudo](#step-2-run-docker-without-sudo)
- [Step 3: Pull an image](#step-3-pull-an-image)
- [Step 4: Create and start a container (the long way)](#step-4-create-and-start-a-container-the-long-way)
- [Step 5: docker run (the short way)](#step-5-docker-run-the-short-way)
- [Step 6: Open the app with port mapping](#step-6-open-the-app-with-port-mapping)
- [Step 7: Name the container, look inside, read logs](#step-7-name-the-container-look-inside-read-logs)
- [Step 8: Clean up all containers](#step-8-clean-up-all-containers)
- [Step 9: Our first Dockerfile: FROM](#step-9-our-first-dockerfile-from)
- [Step 10: Push the image to Docker Hub](#step-10-push-the-image-to-docker-hub)
- [Step 11: Install packages with RUN](#step-11-install-packages-with-run)
- [Step 12: Start the app with CMD](#step-12-start-the-app-with-cmd)
- [Step 13: Clean up](#step-13-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

![Bare metal vs VMs vs containers](images/01-bare-metal-vm-containers.svg)

## 1. Bare metal servers: the legacy way

**Definition:** A **bare metal server** is a physical machine where the OS is installed directly on the hardware and the app runs on that OS. Years ago, a company had to order this hardware, so getting one new server could take around **30 days**.

- **What it is:** one physical server → one OS → one big app.
- **How apps were built:** frontend and backend in **one codebase and one language** (for Java: Servlets and JSP for pages, JDBC for the database). This is called a **monolith**.
- **What goes wrong:** slow to get servers, and a lot of the server's CPU and RAM sits unused.

**Booting time** = the time from **getting the server** until the **app is running inside it**. For bare metal, that's weeks.

> **One-liner:** Bare metal = one physical server running one big app; slow to get, and resources are wasted.

## 2. Virtualisation: many VMs on one server

**Definition:** **Virtualisation** splits one physical server into many **virtual machines (VMs)** using software called a **hypervisor**. Each VM gets its own **guest OS, RAM, CPU and disk**, and behaves like a separate server. An EC2 instance is a VM.

- **Layers:** bare metal → hypervisor (on a host OS) → VM (guest OS + RAM + CPU + disk) → app.
- **What changed:** a new VM takes about **1 day** on-premise (minutes on the cloud), not 30 days.
- **How apps changed (~2010):** frontend frameworks like **AngularJS** came, so **frontend and backend split** into two apps that talk through an **API**. For RoboShop that's `roboshop-frontend` on one VM and `roboshop-backend` on another.

**Still a problem:** every VM carries a full OS (GBs), boots in minutes, and its RAM/CPU is fixed even when the app needs less.

**Real-life analogy:** a big house (server) split into flats (VMs). Every flat has its own kitchen, water tank and electricity meter, even if nobody cooks.

> **One-liner:** A VM is a full computer made in software; a hypervisor runs many VMs on one physical server.

## 3. Containers: many apps on one OS

**Definition:** A **container** is a small, isolated package that holds an app plus only what it needs to run (minimal OS files, packages, libraries). Containers on the same server **share the host's OS kernel**, so they start in **seconds** and are only **MBs** in size. Docker is the most common tool to build and run them.

- **How apps changed (~2015/2016):** the backend split again into small services, one per job. RoboShop's backend becomes `catalogue`, `cart`, `user`, `shipping`, `payment`, `ratings`, `dispatch` (**microservices**).
  1. Each service can be written in a **different language** (Node.js, Java, Python, Go).
  2. Services are **loosely coupled**: they only talk through APIs, so one can change without touching the others.
- **Where containers run:** inside a VM. **Bare metal → VM → containers.** This uses the VM's resources much better than one service per VM.
- **What is private and what is shared:**

| Private to each container | Shared by all containers on the server |
|---|---|
| Its files (filesystem) | The OS **kernel** |
| Its processes | The server's CPU and RAM (each takes only what it needs) |
| Its network (own IP, own ports) | Docker itself |

```
   ┌─────────┐ ┌─────────┐ ┌─────────┐
   │catalogue│ │  cart   │ │  user   │   ← containers (MBs each)
   └────┬────┘ └────┬────┘ └────┬────┘
   ─────┴───────────┴───────────┴─────
          Docker (container engine)
   ───────────────────────────────────
     VM: one OS kernel, shared by all
```

**Real-life analogy:** flats (VMs) vs rooms in a hostel (containers). Each room has its own lock and bed, but everyone shares one kitchen and one water tank, so you fit many more people in the same building.

| | VM | Container |
|---|---|---|
| Has its own full OS | ✅ Yes | ❌ No, shares the kernel |
| Size | GBs | MBs |
| Start time | Minutes | Seconds |
| Isolation | ✅ Strong | Weaker (but can be hardened) |
| Apps per server | A few | Many |

> **One-liner:** A container packs an app with only what it needs and shares the host kernel, so it is small and starts in seconds.

## 4. Container advantages

**Definition:** These are the reasons teams moved from "one app per VM" to containers.

| # | Advantage | What it means |
|---|---|---|
| 1 | **Fast start** | Boots within seconds, because there's no full OS to boot |
| 2 | **Dynamic resource use** | A container takes CPU/RAM as it needs; no fixed slice wasted like a VM |
| 3 | **Small size** | MBs instead of GBs |
| 4 | **Portable** | The same image runs the same on a laptop, EC2 or Kubernetes ("works on my machine" goes away) |
| 5 | **Immutable** | An image never changes after it's built. To change it, build a new version (`v2`) |
| 6 | **Scalable and reliable** | Need more? Start more containers from the same image in seconds. One dies? Start another |
| 7 | **Less isolation (privacy)** | Containers share the kernel, so isolation is weaker than VMs. **We can address this:** run as a non-root user, use small trusted base images, scan images for vulnerabilities |

> **One-liner:** Containers are fast, small, portable and immutable; the trade-off is weaker isolation, which we fix with good security practices.

## 5. Image vs container

![Dockerfile → image → container](images/02-image-to-container.svg)

**Definition:** A **Docker image** is a read-only package with everything an app needs: a bare-minimum OS + required packages + app code + libraries + required files. A **container** is a **running instance of an image**. One image can start many containers.

Working with Docker is always 2 steps:
1. **Build** the image.
2. **Run** the image (that gives a container).

**Image vs AMI:** we already know AMIs from EC2. An image is the same idea, but much smaller.

| | AMI (for EC2) | Docker image |
|---|---|---|
| Contains | Full OS + system packages + app runtime + app code + libraries + service files | **Bare-minimum** OS + required packages + app code + libraries + required files |
| Typical size | Several GBs | ~500 MB for an app; **alpine** base is ~**10 MB** |
| Starts | A VM (minutes) | A container (seconds) |

**alpine** is a tiny Linux made for containers (an embedded-style OS: only the basics, no extras).

**Real-life analogy:** image = a recipe card printed and laminated (can't change it); container = the dish cooked from it. One card, many dishes.

> **One-liner:** An image is the read-only package; a container is that image running.

## 6. Docker basics: commands and where data lives

**Definition:** **Docker** is the tool that builds images and runs containers. On a Linux server it runs as a service (`docker`), and it keeps all its images and containers in **`/var/lib/docker`** (the Docker home folder).

**A container is just a process on the Linux server.** Two things follow from that:
- The app must run in the **foreground** inside the container. When the main process ends, the container stops. We use `-d` (detached) to send the **container** to the background, not the app.
- There's **no `systemctl`** inside a container, so we can't do `systemctl start nginx`. We start the app's command directly (see `CMD`).

| Command | What it does |
|---|---|
| `docker images` | List images on this server |
| `docker pull nginx:1.27` | Download an image (`name:tag`; no tag = `latest`) |
| `docker create nginx` | Make a container from an image (not started) |
| `docker start <id>` | Start a created or stopped container |
| `docker run nginx` | **pull + create + start** in one go (runs in the foreground) |
| `docker run -d nginx` | Same, but **detached** (in the background) |
| `docker run -d -p 8080:80 nginx` | Map **server port 8080 → container port 80** |
| `docker run -d --name frontend nginx` | Give the container a name instead of a random one |
| `docker ps` | List **running** containers |
| `docker ps -a` | List **all** containers (running, created, exited, stopped) |
| `docker exec -it <id> bash` | Open a shell inside a running container (`sh` if no bash) |
| `docker logs <id>` | Show what the app printed |
| `docker inspect <id>` | Full details in JSON (IP, ports, image, command) |
| `docker rm -f $(docker ps -a -q)` | Delete **all** containers (`-q` prints only the IDs) |

**Port mapping (`-p host:container`):** the container has its own network, so its port 80 isn't open on the server. `-p 8080:80` means "traffic to the server's port 8080 goes to the container's port 80".

```
  browser ──► EC2 public IP:8080 ──► container port 80 (nginx)
```

> **One-liner:** `docker run` = pull + create + start; `-d` runs it in the background and `-p` opens a port to it.

## 7. Dockerfile: FROM, RUN, CMD

**Definition:** A **Dockerfile** is a text file with step-by-step **instructions to build a custom image**. `docker build` reads it from top to bottom and produces an image. The file is named exactly `Dockerfile`.

| Instruction | Definition | Example |
|---|---|---|
| **FROM** | Must be the **first** instruction. It sets the **base image** (the starting OS) | `FROM almalinux:9` |
| **RUN** | Runs a command **while building** the image: install packages, configure things. You can have **many** RUN lines | `RUN dnf install nginx -y` |
| **CMD** | The command that **starts the app when a container starts**. It does **not** run during the build | `CMD ["nginx", "-g", "daemon off;"]` |

**Image names:** `docker build -t <registry>/<username>/<image>:<version> .`
- The `.` at the end = "the Dockerfile is in the current folder".
- If you skip the registry, Docker uses **Docker Hub (`docker.io`)** by default.
- `from:v1` is a **local-only** name. To push to Docker Hub, the name must start with your username: `<username>/from:v1` (add it with `docker tag`).

**Why CMD and not `systemctl start nginx`?** On a VM, `systemctl start nginx` reads the service file (`/etc/systemd/system/nginx.service`) and runs nginx in the background. A container has no systemd, so `CMD` runs nginx **directly in the foreground** (`daemon off;`), which keeps the container alive.

> **One-liner:** A Dockerfile is the recipe for an image: FROM picks the base, RUN prepares it, CMD starts the app.

## 8. RUN vs CMD

![RUN vs CMD](images/03-run-vs-cmd.svg)

**Definition:** Both run commands, but at **different times**: `RUN` while the **image is built**, `CMD` when a **container starts**.

| | RUN | CMD |
|---|---|---|
| When it runs | At **image build** time (`docker build`) | At **container start** time (`docker run`) |
| How many | **Many** allowed | Only **one** counts. If you write several, the **last one wins** |
| Used for | Installing packages, configuring the image | Starting the app (the container's main process) |
| Example | `RUN dnf install nginx -y` | `CMD ["nginx", "-g", "daemon off;"]` |

**Real-life analogy:** RUN = cooking the meal in the kitchen once; CMD = serving it each time a guest orders.

> **One-liner:** RUN builds the image; CMD starts the container. Many RUNs, only one (last) CMD.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Server** | 1 EC2 instance, **RHEL 9** family (RHEL / AlmaLinux / Rocky), `t3.micro`, **20 GB** disk |
| **Security group** | Inbound **22** (SSH) and **80, 8080, 8081** (our test containers) from your IP |
| **Docker Hub** | A free account at [hub.docker.com](https://hub.docker.com) (for Step 10) |
| **Cost** | One small server for an hour or two; terminated in Step 13 |

Log in to the server:

```bash
ssh ec2-user@<public-ip>
```

---

## Step 1: Install Docker

Install the tool that lets `dnf` add new repos:

```bash
sudo dnf -y install dnf-plugins-core
```

Add Docker's official package repo:

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

Install Docker Engine, its CLI, containerd and the buildx and compose plugins:

```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker now and on every reboot:

```bash
sudo systemctl enable --now docker
```

Check that Docker is running:

```bash
sudo systemctl status docker
```

**Expected:** `active (running)` ✅.

---

## Step 2: Run Docker without sudo

Add `ec2-user` to the `docker` group, so we don't need `sudo` for every docker command:

```bash
sudo usermod -aG docker ec2-user
```

Log out, so the new group is picked up:

```bash
exit
```

Log in again:

```bash
ssh ec2-user@<public-ip>
```

List running containers (none yet):

```bash
docker ps
```

**Expected:** only the header line `CONTAINER ID   IMAGE   COMMAND ...`, and no `permission denied` ✅.

---

## Step 3: Pull an image

List the images on this server (empty for now):

```bash
docker images
```

Download the official nginx image:

```bash
docker pull nginx
```

List the images again:

```bash
docker images
```

**Expected:** `nginx   latest   ...` ✅. No tag means `latest`. In real projects, always pin a version like `nginx:1.27`.

See where Docker stores it:

```bash
sudo ls /var/lib/docker
```

**Expected:** folders like `containers`, `image`, `overlay2`, `volumes` ✅.

---

## Step 4: Create and start a container (the long way)

Create a container from the nginx image (it is not started yet):

```bash
docker create nginx
```

List running containers:

```bash
docker ps
```

**Expected:** empty. A **created** container isn't running.

List all containers, including created and stopped ones:

```bash
docker ps -a
```

**Expected:** your container with status `Created` ✅.

Start it, using the container ID from `docker ps -a`:

```bash
docker start <container-id>
```

```bash
docker ps
```

**Expected:** status `Up ...` ✅.

---

## Step 5: docker run (the short way)

Pull, create and start in one command:

```bash
docker run nginx
```

**What happens:** nginx logs fill the screen and the prompt doesn't come back. The container runs in the **foreground**. Press **Ctrl+C**, and the container stops.

Run it again in **detached** mode (in the background):

```bash
docker run -d nginx
```

**Expected:** it prints a long container ID and gives the prompt back; `docker ps` shows it `Up` ✅.

---

## Step 6: Open the app with port mapping

Run nginx and map the server's port 80 to the container's port 80:

```bash
docker run -d -p 80:80 nginx
```

Run a second nginx on server port 8080 (same container port 80, different server port):

```bash
docker run -d -p 8080:80 nginx
```

Check both from the server:

```bash
curl -s localhost:8080 | grep title
```

**Expected:** `<title>Welcome to nginx!</title>` ✅. Also open `http://<public-ip>` and `http://<public-ip>:8080` in the browser.

> Two containers can both use port 80 **inside**, because each has its own network. But one **server** port can be mapped to only one container.

---

## Step 7: Name the container, look inside, read logs

Run nginx on port 8081 with the name `frontend`:

```bash
docker run -d -p 8081:80 --name frontend nginx
```

Open a shell inside the container (the name works instead of the ID):

```bash
docker exec -it frontend bash
```

Inside the container, look at the default web page, then leave:

```bash
cat /usr/share/nginx/html/index.html
```

```bash
exit
```

Open `http://<public-ip>:8081` once, then read the nginx logs:

```bash
docker logs frontend
```

**Expected:** startup lines plus a `GET / HTTP/1.1" 200` line for your visit ✅.

See the container's full details (IP address, ports, command):

```bash
docker inspect frontend
```

---

## Step 8: Clean up all containers

Delete every container, running or stopped (`-f` stops them first):

```bash
docker rm -f $(docker ps -a -q)
```

```bash
docker ps -a
```

**Expected:** empty ✅. The images stay; only containers are gone.

---

## Step 9: Our first Dockerfile: FROM

Make a folder for this image and go into it:

```bash
mkdir -p ~/docker/from && cd ~/docker/from
```

Create the Dockerfile:

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
```

Build the image and name it `from:v1` (the `.` = Dockerfile is in this folder):

```bash
docker build -t from:v1 .
```

```bash
docker images
```

**Expected:** `from   v1   ...` ✅. It's only the AlmaLinux base so far.

Start a container from it with an interactive shell, and check the OS:

```bash
docker run -it from:v1 cat /etc/os-release
```

**Expected:** `NAME="AlmaLinux"` ✅.

---

## Step 10: Push the image to Docker Hub

Log in to Docker Hub (it asks for your password or an access token):

```bash
docker login -u <your-dockerhub-username>
```

Give the image a second name that starts with your username (Docker Hub needs this):

```bash
docker tag from:v1 <your-dockerhub-username>/from:v1
```

Push it:

```bash
docker push <your-dockerhub-username>/from:v1
```

**Expected:** layers upload, then `v1: digest: sha256:...` ✅. You'll see the `from` repo on hub.docker.com.

> **Shortcut:** build with the full name from the start, `docker build -t <your-dockerhub-username>/from:v1 .`, and skip `docker tag`.

---

## Step 11: Install packages with RUN

Make a new folder:

```bash
mkdir -p ~/docker/run && cd ~/docker/run
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN dnf install nginx -y
```

Build it (watch the `dnf install` output: RUN happens **now**, during the build):

```bash
docker build -t run:v1 .
```

Check that nginx is inside the image:

```bash
docker run --rm run:v1 nginx -v
```

**Expected:** `nginx version: nginx/1.20...` ✅. (`--rm` deletes the container when it exits.)

> nginx is installed but nothing **starts** it yet. That's CMD's job.

---

## Step 12: Start the app with CMD

Make a new folder:

```bash
mkdir -p ~/docker/cmd && cd ~/docker/cmd
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN dnf install nginx -y
CMD ["nginx", "-g", "daemon off;"]
```

| Line | Meaning |
|---|---|
| `FROM almalinux:9` | Start from the AlmaLinux 9 base image |
| `RUN dnf install nginx -y` | Install nginx **at build time** |
| `CMD ["nginx", "-g", "daemon off;"]` | **At start time**, run nginx in the **foreground** (`daemon off;`), so the container stays alive. No systemctl needed |

Build the image (CMD is only saved here, not run):

```bash
docker build -t cmd:v1 .
```

Run it in the background on port 80:

```bash
docker run -d -p 80:80 --name web cmd:v1
```

```bash
curl -s localhost | grep -i title
```

**Expected:** the nginx test page title (on AlmaLinux: `Test Page for the HTTP Server...`) ✅. Open `http://<public-ip>` too.

**Why `daemon off;`:** without it, nginx starts in the background and the main process exits, so the container stops right away (`docker ps -a` shows `Exited (0)`).

---

## Step 13: Clean up

Delete all containers:

```bash
docker rm -f $(docker ps -a -q)
```

Delete all images:

```bash
docker rmi -f $(docker images -q)
```

Then **terminate the EC2 instance** in the AWS console so it stops costing money.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | `ec2-user` isn't in the `docker` group yet, or you didn't log in again | Step 2: `usermod -aG docker ec2-user`, then `exit` and log in again |
| `Cannot connect to the Docker daemon` | Docker service isn't running | `sudo systemctl enable --now docker` |
| `port is already allocated` | That **server** port is already used by another container | Use another port (`-p 8082:80`) or remove the old container |
| Browser can't open `http://<ip>:8080` | Port not open in the security group | Add an inbound rule for that port |
| Container exits right after `docker run -d` | The main process went to the background or finished | Run the app in the foreground in `CMD` (e.g. `daemon off;` for nginx) |
| `denied: requested access to the resource is denied` on push | Image name doesn't start with your Docker Hub username, or not logged in | `docker tag` it as `<username>/image:tag` and `docker login` |
| `bash: executable file not found` on `exec` | The image has no bash (alpine) | Use `sh` instead |

## What I learned

| Topic | One line |
|---|---|
| Bare metal | One physical server, one big app; ~30 days to get, resources wasted |
| Virtualisation | Hypervisor splits one server into VMs; each has a full guest OS |
| Containers | Small packages that share the host kernel; seconds to start, MBs in size |
| Microservices | Each service in any language, loosely coupled through APIs |
| Image vs container | Image = read-only package; container = running image |
| docker run | pull + create + start; `-d` background, `-p` ports, `--name` name |
| Container = process | Must run in the foreground; no systemctl inside |
| Dockerfile | FROM (base, first line) → RUN (build time, many) → CMD (start time, last one wins) |
| Push | `docker login` → `docker tag user/image:v1` → `docker push` |

```
Dockerfile ──docker build──► image ──docker run──► container
                               │
                          docker push
                               ▼
                       Docker Hub (docker.io)
```

---

## Interview questions

### Other Questions

1. **What is the difference between a VM and a container?**
   A VM has its own full guest OS on top of a hypervisor, so it's GBs in size and boots in minutes. A container shares the host's OS kernel and packs only what the app needs, so it's MBs and starts in seconds. VMs give stronger isolation.

2. **What is the difference between an image and a container?**
   An image is a read-only package (minimal OS + packages + code + libraries). A container is a running instance of an image. One image can run as many containers.

3. **What does `docker run` do?**
   It pulls the image (if missing), creates a container and starts it. By default it runs in the foreground; `-d` runs it detached.

4. **What is the difference between RUN and CMD?**
   RUN runs at image build time and is used to install and configure; you can have many. CMD runs when the container starts and launches the app; only one counts, and if there are several, the last one wins.

5. **Why can't we use `systemctl` inside a container?**
   A container runs a single main process, not a full OS with systemd. So we start the app directly in the foreground through CMD, like `nginx -g "daemon off;"`.

6. **Why does a container stop right after it starts?**
   A container lives only as long as its main process. If the app goes to the background or finishes, the container exits. Run the app in the foreground.

7. **What does `-p 8080:80` mean?**
   Traffic to the server's port 8080 is sent to the container's port 80.

8. **Where does Docker store images and containers?**
   In `/var/lib/docker` on the host.

9. **What are the advantages of containers?**
   Fast start, dynamic resource use, small size, portability, immutability, easy scaling. The trade-off is weaker isolation, which we handle with non-root users, small trusted base images and image scanning.

10. **Why use alpine as a base image?**
    It's about 10 MB, so images are smaller, faster to pull and have fewer packages that could have vulnerabilities.

11. **What is the difference between `docker ps` and `docker ps -a`?**
    `docker ps` lists only running containers; `-a` lists all of them, including created, exited and stopped ones.
