# Day 48 - Dockerfile Instructions (EXPOSE, ENV, COPY, ADD, ENTRYPOINT, USER, WORKDIR, ARG, ONBUILD) & RoboShop MongoDB + Catalogue on a Docker Network

[← Docker notes](../README.md) · [All notes](../../README.md)

> **In short:** On [Day 47](../day-47-docker-intro-images-containers-dockerfile/README.md) we used `FROM`, `RUN` and `CMD`. Today we learn the rest of the Dockerfile instructions: `EXPOSE` (document ports), `ENV` (variables for the container), `COPY`/`ADD` (put files in the image), `ENTRYPOINT` (fixed start command), `USER` (who runs it), `WORKDIR` (change folder), `ARG` (build-time variables) and `ONBUILD` (rules for images built from ours). Then we run two RoboShop parts as containers: **MongoDB** from the official image and **catalogue** from our own Dockerfile, talking to each other **by name** on our own Docker network.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | EXPOSE · ENV · COPY · ADD · ENTRYPOINT · CMD vs ENTRYPOINT · USER · WORKDIR · ARG · ARG vs ENV · ONBUILD | What each Dockerfile instruction does and when to use it |
| **Part 2: Lab** | One small image per instruction | See each instruction work on a real server |
| **Part 3: RoboShop in containers** | Official image vs build your own · VM steps → Dockerfile · container names as DNS · custom network · MongoDB + catalogue lab | Run two connected RoboShop services in Docker |

## Table of Contents

**Part 1: Concepts**
1. [EXPOSE](#1-expose)
2. [ENV](#2-env)
3. [COPY](#3-copy)
4. [ADD](#4-add)
5. [ENTRYPOINT](#5-entrypoint)
6. [CMD vs ENTRYPOINT](#6-cmd-vs-entrypoint)
7. [USER](#7-user)
8. [WORKDIR](#8-workdir)
9. [ARG](#9-arg)
10. [ARG vs ENV](#10-arg-vs-env)
11. [ONBUILD](#11-onbuild)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: EXPOSE and ENV](#step-1-expose-and-env)
- [Step 2: COPY](#step-2-copy)
- [Step 3: ADD](#step-3-add)
- [Step 4: CMD vs ENTRYPOINT](#step-4-cmd-vs-entrypoint)
- [Step 5: USER and WORKDIR](#step-5-user-and-workdir)
- [Step 6: ARG](#step-6-arg)
- [Step 7: ONBUILD](#step-7-onbuild)

**Part 3: RoboShop in containers**
- [12. Official image vs build your own](#12-official-image-vs-build-your-own)
- [13. From VM steps to a Dockerfile](#13-from-vm-steps-to-a-dockerfile)
- [14. Container names as DNS: why we need our own network](#14-container-names-as-dns-why-we-need-our-own-network)
- [Step 8: See the default network fail](#step-8-see-the-default-network-fail)
- [Step 9: Create the roboshop network](#step-9-create-the-roboshop-network)
- [Step 10: Run MongoDB](#step-10-run-mongodb)
- [Step 11: Build the catalogue image](#step-11-build-the-catalogue-image)
- [Step 12: Run catalogue and test](#step-12-run-catalogue-and-test)
- [Step 13: Clean up](#step-13-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

All instructions at a glance:

| Instruction | Runs / used at | One line |
|---|---|---|
| `FROM` | Build | Base image (Day 47) |
| `RUN` | Build | Install / configure (Day 47) |
| `CMD` | Start | Default start command, easy to override (Day 47) |
| `EXPOSE` | Info only | Says which port the app uses |
| `ENV` | Build + container | Variables the app can read |
| `COPY` | Build | Copy local files into the image |
| `ADD` | Build | COPY + download from a URL + auto-extract tar |
| `ENTRYPOINT` | Start | Fixed start command; run arguments are added to it |
| `USER` | Build + start | Which user the next steps and the container run as |
| `WORKDIR` | Build + start | Change folder (and create it) |
| `ARG` | Build only | Variables only during `docker build` |
| `ONBUILD` | When someone builds **from** our image | Steps that run in **their** build |

## 1. EXPOSE

**Definition:** `EXPOSE` tells people **which port the app inside the container listens on**. It is **only documentation**: it does **not** open or publish the port. To reach the app from outside, you still need `-p` in `docker run`.

```dockerfile
EXPOSE 80
```

- Anyone can see it with `docker inspect` (`ExposedPorts`), so they know to use `-p <any>:80`.
- Without `-p`, the port is not reachable from outside the server, even with `EXPOSE`.

> **One-liner:** EXPOSE documents the container port; `-p` actually publishes it.

## 2. ENV

**Definition:** `ENV` sets **environment variables** as `key=value` pairs. They're stored in the image, so they're available while building **and** inside every container made from it. Apps read settings like the database address from them, for example `MONGO_URL=mongodb://mongodb:27017/catalogue`.

```dockerfile
ENV COURSE="DevOps" \
    DURATION="120hrs"
```

- The `\` lets you write many variables in one instruction (one layer instead of many).
- You can change a value at run time: `docker run -e COURSE=Docker ...`.
- **This replaces the `Environment=` line of a systemd service file** we wrote on VMs.

> **One-liner:** ENV gives the container its settings as key=value variables.

## 3. COPY

**Definition:** `COPY` copies **files or folders from your build folder (local) into the image**. It's how app code and config files get into the image.

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

- The source path is relative to the build folder (the `.` in `docker build -t name .`).
- It only copies; it doesn't download or extract anything.

> **One-liner:** COPY puts local files into the image.

## 4. ADD

**Definition:** `ADD` also copies files from local into the image, but it has **2 extra powers**: it can **download a file from the internet** directly, and it **auto-extracts a local tar file** into the image.

```dockerfile
ADD https://example.com/app.zip /tmp/      # 1. download from a URL
ADD site.tar.gz /usr/share/nginx/html/      # 2. local tar is extracted
```

| | COPY | ADD |
|---|---|---|
| Copy local files | ✅ | ✅ |
| Download from a URL | ❌ | ✅ (saved as is, not extracted) |
| Auto-extract a local `.tar` / `.tar.gz` | ❌ | ✅ |
| `.zip` files | Copied as is | Copied as is (ADD doesn't unzip) |

**Which one to use?** Prefer **COPY**: it does only what it says. Use ADD only when you need the tar extraction or URL download.

> **One-liner:** ADD = COPY + download from URL + auto-untar; use COPY unless you need those.

## 5. ENTRYPOINT

**Definition:** `ENTRYPOINT` also sets the command that **starts the container**, like `CMD`. The difference: it's **fixed**. Anything you type after the image name in `docker run` is **added to the end** of it instead of replacing it.

```dockerfile
ENTRYPOINT ["ping", "-c", "3"]
CMD ["yahoo.com"]
```

- `docker run ping:v1` → runs `ping -c 3 yahoo.com`
- `docker run ping:v1 facebook.com` → runs `ping -c 3 facebook.com`

> **One-liner:** ENTRYPOINT is the fixed command; run arguments are appended to it.

## 6. CMD vs ENTRYPOINT

**Definition:** Both decide what runs when a container starts. **CMD can be replaced** from `docker run`; **ENTRYPOINT can't**, because what you type is **appended** to it.

Say the image starts with `ping yahoo.com`, and you run `docker run <image> ping facebook.com`:

| Dockerfile has | What actually runs | Why |
|---|---|---|
| `CMD ["ping", "yahoo.com"]` | `ping facebook.com` ✅ | CMD is **replaced** |
| `ENTRYPOINT ["ping", "yahoo.com"]` | `ping yahoo.com ping facebook.com` ❌ | ENTRYPOINT is **appended to** |
| `ENTRYPOINT ["ping"]` + `CMD ["yahoo.com"]` | `docker run <image> facebook.com` → `ping facebook.com` ✅ | CMD gives the **default argument** |

1. **CMD** can be overridden.
2. **ENTRYPOINT** can't be overridden; run arguments are appended to it.
3. **CMD can supply default arguments to ENTRYPOINT.**

So the best way is to **use both together**: ENTRYPOINT = the fixed program, CMD = its default argument, which the user can change.

```
ENTRYPOINT ["ping"]  +  CMD ["yahoo.com"]
docker run img              → ping yahoo.com      (default)
docker run img facebook.com → ping facebook.com   (CMD replaced)
```

> If you really must replace an ENTRYPOINT, there is a flag for it: `docker run --entrypoint <cmd> ...`. Plain run arguments never replace it.

**Real-life analogy:** ENTRYPOINT = a coffee machine (always makes coffee); CMD = the default size button (medium), which you can change to large.

> **One-liner:** CMD is replaceable, ENTRYPOINT is fixed and gets arguments appended; together, ENTRYPOINT is the program and CMD its default argument.

## 7. USER

**Definition:** `USER` sets **which Linux user** runs the next `RUN` steps and the **container's main process**. By default containers run as **root**, which is unsafe; we create a normal user and switch to it.

```dockerfile
RUN useradd roboshop
USER roboshop
```

- Same idea as `User=roboshop` in the systemd service file on VMs.
- Put `USER` **after** steps that need root (like `dnf install`), because the next `RUN` lines will run as that user.
- This is the main fix for "containers have less isolation" from Day 47.

> **One-liner:** USER makes the container run as a normal user instead of root.

## 8. WORKDIR

**Definition:** `WORKDIR` **changes the current folder** inside the image (and **creates it** if it doesn't exist). All the next `RUN`, `COPY`, `CMD` and `ENTRYPOINT` steps work from there, and the container starts there.

```dockerfile
WORKDIR /app
```

**Why not `RUN cd /app`?** Every `RUN` is a **fresh shell**. The `cd` works only inside that one RUN line; the next line is back in the old folder.

```dockerfile
RUN cd /tmp      # changes folder only for this line
RUN pwd          # prints /  (not /tmp)  ❌

WORKDIR /tmp
RUN pwd          # prints /tmp ✅
```

> **One-liner:** `cd` doesn't carry between RUN lines; WORKDIR changes the folder for all next steps.

## 9. ARG

**Definition:** `ARG` sets a **variable used only while building the image**. You can give it a default and change it with `docker build --build-arg KEY=value`. ARG values are **not** available inside the running container.

```dockerfile
ARG VERSION=9                 # before FROM: only FROM can use it
FROM almalinux:${VERSION}
ARG VERSION                   # declare again to use it after FROM
ARG COURSE="DevOps"
RUN echo "Building ${COURSE} on AlmaLinux ${VERSION}"
```

- **ARG is the only instruction allowed before FROM.** It's used to pick the base image version.
- An ARG declared **before FROM can't be used after FROM**, unless you write `ARG VERSION` again after it.
- Need the value in the container too? Copy it into an ENV: `ENV COURSE=${COURSE}`.

> **One-liner:** ARG is a build-time variable; it can feed FROM, but it's gone once the container runs.

## 10. ARG vs ENV

**Definition:** Both are variables, but **ARG lives only during the build**, while **ENV stays in the image** and is available in the container.

| | ARG | ENV |
|---|---|---|
| Available during `docker build` | ✅ | ✅ |
| Available in the running container | ❌ | ✅ |
| Can be used before FROM | ✅ | ❌ |
| Change it with | `docker build --build-arg K=v` | `docker run -e K=v` |
| Typical use | Base image version, package version | App settings like `MONGO_URL` |

> **One-liner:** ARG is for building the image; ENV is for the app running in the container.

## 11. ONBUILD

**Definition:** `ONBUILD` adds a step that does **not** run when **we** build our image. It runs later, when **someone else uses our image as their base** (`FROM our-image`). It lets us set rules (conditions) for the people who use our image.

```dockerfile
# our base image
FROM nginx
RUN rm -f /usr/share/nginx/html/index.html
ONBUILD COPY index.html /usr/share/nginx/html/index.html
```

- When a team writes `FROM onbuild:v1`, Docker first runs our `COPY index.html ...` in **their** build.
- If they don't have an `index.html` in their folder, their build **fails**. That's the condition: "you must bring your own index.html".

```
we build onbuild:v1  →  ONBUILD step is only saved
they build FROM onbuild:v1  →  ONBUILD step runs now, in their build
```

> **One-liner:** ONBUILD steps run in the child image's build, not in ours.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Server** | The same kind of EC2 server as [Day 47](../day-47-docker-intro-images-containers-dockerfile/README.md#lab-setup), with Docker installed (Day 47 Steps 1–2) |
| **Security group** | Inbound **22**, **80** and **8080** from your IP |
| **Folders** | One folder per image under `~/docker/` |

```bash
ssh ec2-user@<public-ip>
```

---

## Step 1: EXPOSE and ENV

Make a folder and create the Dockerfile:

```bash
mkdir -p ~/docker/env && cd ~/docker/env
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
ENV COURSE="DevOps" \
    DURATION="120hrs"
EXPOSE 80
```

Build the image:

```bash
docker build -t env:v1 .
```

Print the container's environment variables:

```bash
docker run --rm env:v1 env
```

**Expected:** `COURSE=DevOps` and `DURATION=120hrs` in the list ✅.

Change a value at run time:

```bash
docker run --rm -e COURSE=Docker env:v1 env
```

**Expected:** `COURSE=Docker` ✅.

See the exposed port in the image details:

```bash
docker inspect env:v1 | grep -A 2 ExposedPorts
```

**Expected:** `"80/tcp": {}` ✅. It's only information; nothing is published.

---

## Step 2: COPY

Make a folder and a web page:

```bash
mkdir -p ~/docker/copy && cd ~/docker/copy
```

```bash
echo "<h1>Hello from COPY</h1>" > index.html
```

```bash
vim Dockerfile
```

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Build and run it on port 80:

```bash
docker build -t copy:v1 .
```

```bash
docker run -d -p 80:80 --name copy copy:v1
```

```bash
curl localhost
```

**Expected:** `<h1>Hello from COPY</h1>` ✅. Remove it before the next step:

```bash
docker rm -f copy
```

---

## Step 3: ADD

Make a folder and pack a small site into a tar file:

```bash
mkdir -p ~/docker/add/site && cd ~/docker/add
```

```bash
echo "<h1>Hello from ADD</h1>" > site/index.html
```

```bash
tar -czf site.tar.gz site
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
ADD site.tar.gz /tmp/
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip /tmp/
```

Build it:

```bash
docker build -t add:v1 .
```

List what landed in `/tmp`:

```bash
docker run --rm add:v1 ls -R /tmp
```

**Expected:** ✅
- `/tmp/site/index.html` → the **tar was extracted** automatically.
- `/tmp/catalogue-v4.zip` → the **URL was downloaded**, but stays a zip (not extracted).

---

## Step 4: CMD vs ENTRYPOINT

### 4a: CMD can be replaced

```bash
mkdir -p ~/docker/cmd-ping && cd ~/docker/cmd-ping
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN dnf install -y iputils
CMD ["ping", "-c", "3", "yahoo.com"]
```

```bash
docker build -t cmd-ping:v1 .
```

Run it with no arguments (uses the CMD):

```bash
docker run --rm cmd-ping:v1
```

**Expected:** pings `yahoo.com` 3 times ✅.

Run it with a new command; it **replaces** the CMD:

```bash
docker run --rm cmd-ping:v1 ping -c 3 facebook.com
```

**Expected:** pings `facebook.com` ✅.

### 4b: ENTRYPOINT gets arguments appended

```bash
mkdir -p ~/docker/entrypoint && cd ~/docker/entrypoint
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN dnf install -y iputils
ENTRYPOINT ["ping", "-c", "3", "yahoo.com"]
```

```bash
docker build -t entrypoint:v1 .
```

Try to replace it the same way:

```bash
docker run --rm entrypoint:v1 ping -c 3 facebook.com
```

**Expected:** an error like `ping: facebook.com: ...` or a usage message. The real command was `ping -c 3 yahoo.com ping -c 3 facebook.com`: the arguments were **appended**, not replaced ❌ (this is the point of the demo).

### 4c: Both together (the best way)

Change the Dockerfile so ENTRYPOINT is the program and CMD is the default argument:

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN dnf install -y iputils
ENTRYPOINT ["ping", "-c", "3"]
CMD ["yahoo.com"]
```

```bash
docker build -t entrypoint:v2 .
```

Run with the default:

```bash
docker run --rm entrypoint:v2
```

**Expected:** pings `yahoo.com` ✅.

Run with only a new argument:

```bash
docker run --rm entrypoint:v2 facebook.com
```

**Expected:** pings `facebook.com` ✅ (CMD replaced, ENTRYPOINT kept).

---

## Step 5: USER and WORKDIR

```bash
mkdir -p ~/docker/user && cd ~/docker/user
```

```bash
vim Dockerfile
```

```dockerfile
FROM almalinux:9
RUN useradd roboshop
RUN cd /tmp
RUN pwd
WORKDIR /app
RUN pwd
USER roboshop
CMD ["sh", "-c", "whoami; pwd"]
```

Build it with plain output, so we can see what each `RUN pwd` prints:

```bash
docker build --progress=plain --no-cache -t user:v1 . 2>&1 | grep -A1 "RUN pwd"
```

**Expected:** the first `RUN pwd` prints `/` (the `cd /tmp` was lost), the second prints `/app` ✅.

Start a container and see who runs it and where:

```bash
docker run --rm user:v1
```

**Expected:** ✅
```
roboshop
/app
```

---

## Step 6: ARG

```bash
mkdir -p ~/docker/arg && cd ~/docker/arg
```

```bash
vim Dockerfile
```

```dockerfile
ARG VERSION=9
FROM almalinux:${VERSION}
ARG VERSION
ARG COURSE="DevOps"
RUN echo "Building ${COURSE} on AlmaLinux ${VERSION}"
```

Build with the default values:

```bash
docker build --progress=plain --no-cache -t arg:v1 . 2>&1 | grep Building
```

**Expected:** `Building DevOps on AlmaLinux 9` ✅.

Build again with a different base version and course:

```bash
docker build --progress=plain --no-cache --build-arg VERSION=8 --build-arg COURSE=Docker -t arg:v2 . 2>&1 | grep Building
```

**Expected:** `Building Docker on AlmaLinux 8` ✅.

Check whether the ARG is inside the container:

```bash
docker run --rm arg:v1 env | grep COURSE
```

**Expected:** **nothing printed** ✅. ARG exists only during the build.

---

## Step 7: ONBUILD

Build **our** base image with an ONBUILD rule:

```bash
mkdir -p ~/docker/onbuild && cd ~/docker/onbuild
```

```bash
vim Dockerfile
```

```dockerfile
FROM nginx
RUN rm -f /usr/share/nginx/html/index.html
ONBUILD COPY index.html /usr/share/nginx/html/index.html
```

```bash
docker build -t onbuild:v1 .
```

**Expected:** builds fine without any `index.html`: the ONBUILD step is only saved ✅.

Now act as **another team** that uses our image. First try **without** an `index.html`:

```bash
mkdir -p ~/docker/onbuild-user && cd ~/docker/onbuild-user
```

```bash
echo "FROM onbuild:v1" > Dockerfile
```

```bash
docker build -t onbuild-user:v1 .
```

**Expected:** fails with `"/index.html": not found` ❌. Our rule forces them to bring an `index.html`.

Add the page and build again:

```bash
echo "<h1>Built with ONBUILD</h1>" > index.html
```

```bash
docker build -t onbuild-user:v1 .
```

```bash
docker run -d -p 80:80 --name onbuild onbuild-user:v1
```

```bash
curl localhost
```

**Expected:** `<h1>Built with ONBUILD</h1>` ✅. Remove it:

```bash
docker rm -f onbuild
```

---

# Part 3: RoboShop in containers

## 12. Official image vs build your own

**Definition:** An **official image** is an image made and maintained by the software's own team (or Docker), published on Docker Hub, like `mongo`, `nginx`, `node`. For a database like MongoDB we have 2 choices:

| | 1. Build our own | 2. Use the official image ✅ |
|---|---|---|
| How | Take a base OS, install MongoDB, write all its configs ourselves | `docker run mongo:7` |
| Effort | High; we maintain it | Low; ready to use |
| Security updates | We do them | The MongoDB team does them |
| Config like listening on `0.0.0.0` | We set it | Already done |

**In real projects:** use official images for databases and tools (MongoDB, Redis, MySQL, RabbitMQ, nginx). Write your own Dockerfile only for **your app code** (catalogue, cart, user…), usually **on top of** an official runtime image like `node`.

> **One-liner:** Use official images for databases and tools; build your own only for your app, on top of an official base.

## 13. From VM steps to a Dockerfile

**Definition:** Each manual step we did on a VM to set up catalogue maps to one Dockerfile instruction. The Dockerfile is the same setup, written once and repeatable.

| # | On a VM ([catalogue setup](../../roboshop-docs/05-catalogue.md)) | In the Dockerfile |
|---|---|---|
| 1 | Install Node.js (`dnf module enable nodejs:24`) | `FROM node:24-alpine` (Node.js comes with the base) |
| 2 | Create the `roboshop` user | `RUN addgroup -S roboshop && adduser -S roboshop -G roboshop` |
| 3 | Create the `/app` folder | `WORKDIR /app` |
| 4 | Download the code | `COPY . .` (code downloaded into the build folder first) |
| 5 | Install dependencies (`npm install`) | `RUN npm install` |
| 6 | Write the systemd service file with `Environment=MONGO_URL=...` | `ENV MONGO_URL=...` (no systemd in containers) |
| 7 | Start the service (`systemctl start catalogue`) | `USER roboshop` + `CMD ["node", "server.js"]` |

> **One-liner:** A Dockerfile is the VM setup steps written as instructions: install → user → folder → code → dependencies → config → start.

## 14. Container names as DNS: why we need our own network

![Default bridge vs custom network](images/01-default-vs-custom-network.svg)

**Definition:** A **Docker network** connects containers on the same server. Every container gets a private IP on it. On a **network we create ourselves**, Docker also runs a small **DNS**, so containers can reach each other **by container name** (for example `mongodb` → `172.18.0.2`).

- **Default network (`bridge`, `172.17.0.0/16`):** gateway `172.17.0.1`, mongodb gets `172.17.0.4`, catalogue `172.17.0.5`. Containers can talk by **IP only**. The name `mongodb` **doesn't resolve**.
- **Why IPs are a problem:** a container gets a new IP whenever it's recreated, so a hard-coded IP breaks.
- **Our own network (`roboshop`, `172.18.0.0/16`):** gateway `172.18.0.1`, and `mongodb` resolves by name. So catalogue uses `MONGO_URL=mongodb://mongodb:27017/catalogue` and it always works.

**Real-life analogy:** default network = a building where you can only call people by their room number, and rooms change; own network = the building has a reception desk that knows everyone by name.

| | Default `bridge` | Own network (`docker network create`) |
|---|---|---|
| Containers talk by IP | ✅ | ✅ |
| Containers talk by **name** | ❌ | ✅ |
| Docker recommends it | ❌ | ✅ |

> **One-liner:** On the default bridge, containers can't find each other by name; create your own network so container names work as DNS.

---

## Step 8: See the default network fail

Run MongoDB on the default network:

```bash
docker run -d --name mongodb mongo:7
```

Try to reach it by name from another container on the default network:

```bash
docker run --rm alpine ping -c 2 mongodb
```

**Expected:** `ping: bad address 'mongodb'` ❌. No name lookup on the default network.

See the IP it got (by IP, it would work):

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mongodb
```

**Expected:** something like `172.17.0.2`. Remove it:

```bash
docker rm -f mongodb
```

---

## Step 9: Create the roboshop network

Create our own network:

```bash
docker network create roboshop
```

List networks:

```bash
docker network ls
```

**Expected:** `bridge`, `host`, `none` and our `roboshop` ✅.

---

## Step 10: Run MongoDB

Run the official MongoDB image on the `roboshop` network, named `mongodb`:

```bash
docker run -d --name mongodb --network roboshop mongo:7
```

Check that the name now resolves:

```bash
docker run --rm --network roboshop alpine ping -c 2 mongodb
```

**Expected:** replies from `172.18.0.2` ✅.

---

## Step 11: Build the catalogue image

Make a folder and download the catalogue code into it:

```bash
mkdir -p ~/docker/roboshop/catalogue && cd ~/docker/roboshop/catalogue
```

```bash
curl -L -o /tmp/catalogue.zip https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip
```

```bash
unzip -o /tmp/catalogue.zip
```

```bash
ls
```

**Expected:** `server.js`, `package.json`, `db/` ✅.

Write the Dockerfile:

```bash
vim Dockerfile
```

```dockerfile
FROM node:24-alpine
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
EXPOSE 8080
USER roboshop
CMD ["node", "server.js"]
```

| Line | Meaning |
|---|---|
| `FROM node:24-alpine` | Official Node.js 24 on tiny alpine Linux |
| `RUN addgroup ... adduser ...` | Create the `roboshop` system user (alpine's commands) |
| `WORKDIR /app` | Create `/app` and work there |
| `COPY package.json ./` + `RUN npm install` | Install the libraries first. If only code changes later, Docker reuses this step (faster builds) |
| `COPY . .` | Copy the rest of the code into `/app` |
| `ENV MONGO_URL=...` | MongoDB address, **by container name** `mongodb` |
| `EXPOSE 8080` | Document that catalogue listens on 8080 |
| `USER roboshop` | Don't run as root |
| `CMD ["node", "server.js"]` | Start the app in the foreground |

Build it:

```bash
docker build -t catalogue:v1 .
```

---

## Step 12: Run catalogue and test

Load the product list into MongoDB (the `db/master-data.js` file comes with the code):

```bash
docker exec -i mongodb mongosh < db/master-data.js
```

Run catalogue on the same network, published on port 8080:

```bash
docker run -d --name catalogue --network roboshop -p 8080:8080 catalogue:v1
```

Check the health endpoint:

```bash
curl localhost:8080/health
```

**Expected:** `{"app":"OK","mongo":true}` ✅. Catalogue found MongoDB **by name**.

List the products:

```bash
curl localhost:8080/products
```

**Expected:** a JSON list of products ✅.

See both containers and their IPs on the network:

```bash
docker network inspect roboshop | grep -E '"Name"|IPv4'
```

**Expected:** `mongodb` → `172.18.0.2/16`, `catalogue` → `172.18.0.3/16` ✅.

---

## Step 13: Clean up

Delete all containers:

```bash
docker rm -f $(docker ps -a -q)
```

Delete the network:

```bash
docker network rm roboshop
```

Delete all images (or keep them for the next lab):

```bash
docker rmi -f $(docker images -q)
```

Then **terminate the EC2 instance** if you're done for the day.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `bad address 'mongodb'` / `getaddrinfo ENOTFOUND mongodb` | Containers are on the default `bridge` network, or on different networks | Run both with `--network roboshop` |
| `/health` shows `"mongo":false` | MongoDB not running, or wrong `MONGO_URL` | `docker ps`; check `docker logs catalogue`; name in the URL must match `--name mongodb` |
| `curl localhost:8080` refused, but `EXPOSE 8080` is in the Dockerfile | EXPOSE doesn't publish | Add `-p 8080:8080` to `docker run` |
| `ONBUILD` child build: `"/index.html": not found` | The child folder has no `index.html` | Add the file the ONBUILD rule needs |
| ENTRYPOINT image ignores my command | Run arguments are appended to ENTRYPOINT | Pass only arguments, or use `--entrypoint` |
| `RUN echo` output doesn't show in the build | BuildKit folds the output | `docker build --progress=plain --no-cache ...` |
| `ping: command not found` in almalinux | The base image is minimal | `RUN dnf install -y iputils` |

## What I learned

| Topic | One line |
|---|---|
| EXPOSE | Documents the port only; `-p` publishes it |
| ENV | key=value variables in the image and the container |
| COPY / ADD | Both copy local files; ADD also downloads URLs and extracts tars |
| CMD vs ENTRYPOINT | CMD is replaced, ENTRYPOINT is appended to; use both together |
| USER | Run as a normal user, not root |
| WORKDIR | `cd` doesn't stick between RUN lines; WORKDIR does |
| ARG vs ENV | ARG = build only (can feed FROM); ENV = container too |
| ONBUILD | Runs in the child image's build |
| Official images | Use them for databases and tools; own Dockerfile for app code |
| Docker network | Own network = container names work as DNS |

```
docker network create roboshop
        │
   ┌────┴─────────────────────────────┐
   │ mongodb (mongo:7)  ◄── catalogue │  MONGO_URL=mongodb://mongodb:27017
   └──────────────────────────────────┘
                              │ -p 8080:8080
                       curl localhost:8080/health
```

---

## Interview questions

### Other Questions

1. **What is the difference between CMD and ENTRYPOINT?**
   CMD sets a default command that `docker run` arguments replace. ENTRYPOINT is fixed and run arguments are appended to it. Used together, ENTRYPOINT is the program and CMD its default arguments.

2. **What is the difference between COPY and ADD?**
   Both copy local files into the image. ADD can also download from a URL and auto-extract local tar files. Prefer COPY unless you need those extras.

3. **What is the difference between ARG and ENV?**
   ARG is only available while building the image and can be used before FROM. ENV is stored in the image and available inside the container.

4. **Does EXPOSE open a port?**
   No. It only documents which port the app listens on. You publish it with `-p host:container` in `docker run`.

5. **Why doesn't `RUN cd /app` work?**
   Each RUN runs in a new shell, so the folder change is lost after that line. Use `WORKDIR`.

6. **Why use the USER instruction?**
   Containers run as root by default. Running as a normal user limits the damage if the app is attacked.

7. **What is ONBUILD?**
   An instruction that runs only when another image is built FROM ours. It lets the base image owner set steps or rules for the images built on top of it.

8. **Can ARG come before FROM?**
   Yes, it's the only instruction allowed before FROM, and it's used to choose the base image version. To use it after FROM, declare it again.

9. **How do containers talk to each other by name?**
   Put them on a user-created network (`docker network create`). Docker's built-in DNS resolves container names there. The default bridge network has no name resolution.

10. **Would you build your own MongoDB image or use the official one?**
    The official one: it's maintained, patched and configured by the MongoDB team. I'd write my own Dockerfiles only for our application services.

11. **How do you pass the database address to a container?**
    As an environment variable: `ENV MONGO_URL=...` in the Dockerfile as a default, or `docker run -e MONGO_URL=...` to set it per environment.
