# Day 49 - Dockerfile Recap & LABEL, Docker Networks (bridge, host, overlay), Volumes & Docker Compose

[← Docker notes](../README.md) · [All notes](../../README.md)

> **In short:** A quick recap of every Dockerfile instruction, plus one new one, `LABEL` (metadata). Then three things every real Docker setup needs. **Networks:** `bridge` (default, and the user-defined bridge we prefer), `host` (the container uses the server's network directly) and `overlay` (across many servers). **Volumes:** containers lose their data when removed, so stateful apps like MongoDB keep data in a volume, and **named volumes** are preferred. **Docker Compose:** one YAML file that defines all containers, networks and volumes, so one command builds and runs the whole app.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Dockerfile recap · LABEL · network types · stateless vs stateful · volumes · Docker Compose | How containers connect, keep data, and run together |
| **Part 2: Lab** | LABEL → bridge and host networks → data loss → unnamed and named volumes | See each concept on a real server |
| **Part 3: Compose lab** | RoboShop MongoDB + catalogue in one `compose.yaml`, with a network and a named volume | Run a multi-container app with one command |

**Before this:** [Day 47 - Docker Intro](../day-47-docker-intro-images-containers-dockerfile/README.md) · [Day 48 - Dockerfile Instructions & RoboShop on a Docker Network](../day-48-dockerfile-instructions-roboshop-containers/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Dockerfile recap](#1-dockerfile-recap)
2. [LABEL](#2-label)
3. [Docker networks](#3-docker-networks)
4. [Stateless vs stateful: containers are ephemeral](#4-stateless-vs-stateful-containers-are-ephemeral)
5. [Volumes: unnamed vs named](#5-volumes-unnamed-vs-named)
6. [Docker Compose](#6-docker-compose)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Add metadata with LABEL](#step-1-add-metadata-with-label)
- [Step 2: Look at the default bridge network](#step-2-look-at-the-default-bridge-network)
- [Step 3: Run a container on the host network](#step-3-run-a-container-on-the-host-network)
- [Step 4: See a container lose its data](#step-4-see-a-container-lose-its-data)
- [Step 5: Keep data with an unnamed volume (host folder)](#step-5-keep-data-with-an-unnamed-volume-host-folder)
- [Step 6: Keep MongoDB data with a named volume](#step-6-keep-mongodb-data-with-a-named-volume)

**Part 3: Compose lab**
- [Step 7: Prepare the RoboShop project folder](#step-7-prepare-the-roboshop-project-folder)
- [Step 8: Write compose.yaml](#step-8-write-composeyaml)
- [Step 9: Build and start everything](#step-9-build-and-start-everything)
- [Step 10: Load data and test catalogue](#step-10-load-data-and-test-catalogue)
- [Step 11: Stop and start again: the data stays](#step-11-stop-and-start-again-the-data-stays)
- [Step 12: Clean up](#step-12-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Dockerfile recap

**Definition:** Working with Docker is always 2 steps: **build** the image from a Dockerfile (`docker build`), then **run** the image as a container (`docker run`). These are all the Dockerfile instructions from [Day 47](../day-47-docker-intro-images-containers-dockerfile/README.md) and [Day 48](../day-48-dockerfile-instructions-roboshop-containers/README.md), plus `LABEL`:

| Instruction | What it does |
|---|---|
| `FROM` | Must be the first instruction; the base OS/image |
| `RUN` | Installs or configures things at **build** time |
| `CMD` | Starts the container; can be overridden from `docker run` |
| `ENTRYPOINT` | Starts the container, but can't be overridden (arguments are appended); combine with CMD |
| `LABEL` | **New:** adds metadata (key=value) to the image |
| `EXPOSE` | Documents which ports the container uses; doesn't open them |
| `ENV` | key=value variables for the container |
| `COPY` | Copies local files into the image |
| `ADD` | Like COPY, plus 2 extras: downloads from a URL and auto-extracts tar files |
| `ARG` | Build-time variables; can come before FROM to pick the base image version |
| `WORKDIR` | Sets the folder in the image and the container |
| `USER` | Sets the user the container runs as |
| `ONBUILD` | Sets steps (conditions) that run when someone uses our image as their base |

Build and push commands:

| Command | What it does |
|---|---|
| `docker build -t <registry>/<image>:<version> .` | Build the image from the Dockerfile in this folder |
| `docker push <registry>/<image>:<version>` | Upload it to the registry (Docker Hub if no registry is given) |

**Why containers, even when many apps share one VM?** It's the same idea as a Python **venv**: on one VM, each Python app gets its own venv folder so their libraries don't clash. A container goes further: it isolates the **whole app** (OS files, runtime, libraries), not only the Python packages.

## 2. LABEL

**Definition:** `LABEL` adds **metadata** to an image as `key=value` pairs, such as who owns it, its version or the project name. It doesn't change how the app runs; it helps people and tools find and filter images (`docker images --filter label=project=roboshop`).

```dockerfile
LABEL author="Abhigna" \
      project="roboshop" \
      component="catalogue"
```

> **One-liner:** LABEL stores information about the image (owner, project, version) as key=value metadata.

## 3. Docker networks

![Bridge vs host network](images/01-bridge-vs-host-network.svg)

**Definition:** A **Docker network** decides how a container gets its IP address and how it talks to other containers and to the outside world. You choose it with `docker run --network <name>`. There are 3 main types:

| Type | What it is | Containers talk by name? | Used for |
|---|---|---|---|
| **bridge** (default) | When Docker is installed it creates a **virtual network interface** (`docker0`, `172.17.0.0/16`). Containers get an IP from it | ❌ IP only | Quick tests |
| **user-defined bridge** | A bridge network **we create** (`docker network create roboshop`) | ✅ container name = DNS | ✅ Normal single-server apps (Docker recommends it) |
| **host** | No separate network: the container uses the **server's network and ports directly** | Not needed (all on `localhost`) | Rare: special performance or networking tools |
| **overlay** | One network **across many servers** (Docker Swarm), so containers on different hosts can talk | ✅ | Multi-server clusters |

**bridge, in 3 bullets:**
- Each container gets its own IP, like `172.17.0.2`.
- On the **default** bridge, containers can talk only by **IP**, and the IP **changes** each time a container is recreated.
- So Docker recommends a **user-defined bridge**, where the **container name works as DNS** (we did this on [Day 48](../day-48-dockerfile-instructions-roboshop-containers/README.md#14-container-names-as-dns-why-we-need-our-own-network)).

**host, in 3 bullets:**
- The container has **no IP of its own**; it uses the server's IP.
- nginx listening on port 80 inside is **directly** on the server's port 80. `-p` isn't needed (it's ignored).
- Risk: **no network isolation**, and two containers (or the server and a container) can't both use the same port.

**Real-life analogy:** bridge = flats in an apartment block with their own flat numbers, behind one main gate (`-p` is the gate pass). host = living in the owner's own house: no gate, same address, but you share every room.

> **One-liner:** bridge gives containers their own private network (use your own bridge for name-based DNS), host shares the server's network directly, and overlay spans many servers.

## 4. Stateless vs stateful: containers are ephemeral

**Definition:** **Ephemeral** means short-lived: when a container is **removed**, everything written inside it is **lost**. That's fine for **stateless** apps, which keep no data of their own (catalogue, nginx: any copy is as good as another). **Stateful** apps keep data that must survive (MongoDB, MySQL, Redis with persistence), so their data must live **outside** the container, in a **volume**.

| | Stateless | Stateful |
|---|---|---|
| Keeps its own data? | ❌ No | ✅ Yes |
| RoboShop examples | catalogue, cart, user, frontend | MongoDB, MySQL, RabbitMQ |
| Container removed → | Nothing lost; start a new one | ❌ Data lost, **unless** it's in a volume |
| Good fit for containers? | ✅ Ideal | ✅ Only with volumes |

> **One-liner:** Containers are ephemeral; stateless apps are fine, stateful apps need volumes to keep their data.

## 5. Volumes: unnamed vs named

![Volumes](images/02-volumes.svg)

**Definition:** A **volume** is storage that lives **outside the container**, on the server, and is mounted into a folder inside the container (`-v <source>:<path-in-container>`). The container writes to that folder as usual, but the data stays on the server, so a new container can pick it up.

| | Unnamed volume (host folder) | Named volume ✅ |
|---|---|---|
| Example | `-v /home/ec2-user/mongo-data:/data/db` | `-v mongodb-data:/data/db` |
| Who creates the folder | **We** do (`mkdir`), and we manage permissions and backups | **Docker** creates and manages it |
| Where the data is | The folder we chose | `/var/lib/docker/volumes/mongodb-data/_data` |
| Manage it with | Normal Linux commands | `docker volume ls / inspect / rm` |
| Prefer it? | When you need a specific server folder (e.g. config files) | ✅ Yes, for app data like databases |

> In the official Docker docs, a host-folder mount is called a **bind mount**, and an **anonymous volume** is a volume Docker creates with a random name. Same idea as the table: who creates and names the storage.

**Real-life analogy:** a container is a hotel room: you check out and the room is cleaned. A volume is your locker at the hotel. An unnamed (host-folder) volume is a locker you bring and fix up yourself; a named volume is the hotel's locker service, which labels and looks after it for you.

> **One-liner:** Volumes keep data outside the container; prefer named volumes, which Docker creates and manages.

## 6. Docker Compose

**Definition:** **Docker Compose** lets us define **several containers (services), their networks and volumes in one YAML file** (`compose.yaml`). Instead of many long `docker build`, `docker network create`, `docker volume create` and `docker run` commands, one `docker compose up` builds and starts everything. It's **declarative**: we write what we want, and Compose creates it.

- Each container is a **service** in the file.
- We can set **dependencies** (`depends_on`), so MongoDB starts before catalogue.
- One command each to build all images, start, stop, restart and remove all containers.

**Every `docker run` option has a Compose key:**

| `docker run` option | `compose.yaml` key |
|---|---|
| image name `mongo:7` | `image: mongo:7` |
| `docker build -t catalogue:v1 ./catalogue` | `build: ./catalogue` + `image: catalogue:v1` |
| `-d` (detached) | `docker compose up -d` |
| `--name catalogue` | `container_name: catalogue` |
| `--network roboshop` | `networks: [roboshop]` |
| `-p 8080:8080` | `ports: ["8080:8080"]` |
| `-e MONGO_URL=...` | `environment:` |
| `-v mongodb-data:/data/db` | `volumes: [mongodb-data:/data/db]` |
| start this after that | `depends_on: [mongodb]` |

**Compose commands** (run in the folder with `compose.yaml`):

| Command | What it does |
|---|---|
| `docker compose up -d --build` | Build images, create network/volumes, start all containers |
| `docker compose ps` | List this project's containers |
| `docker compose logs catalogue` | Show one service's logs |
| `docker compose stop` / `start` / `restart` | Stop, start or restart all services |
| `docker compose down` | Remove containers and network (**volumes stay**) |
| `docker compose down -v` | Remove containers, network **and volumes** (data gone) |

```
compose.yaml ──docker compose up──► network roboshop
                                     ├── mongodb   (volume mongodb-data)
                                     └── catalogue (built from ./catalogue, -p 8080)
```

> **One-liner:** Docker Compose defines a multi-container app in one YAML file and runs it with one command.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Server** | An EC2 server with Docker installed, as in [Day 47 Steps 1–2](../day-47-docker-intro-images-containers-dockerfile/README.md#step-1-install-docker). The `docker compose` plugin was installed there too |
| **Security group** | Inbound **22**, **80**, **8080** and **8081** from your IP |
| **Cost** | One small server; terminate it at the end |

```bash
ssh ec2-user@<public-ip>
```

Check that the Compose plugin is there:

```bash
docker compose version
```

**Expected:** `Docker Compose version v2.x` ✅.

---

## Step 1: Add metadata with LABEL

```bash
mkdir -p ~/docker/label && cd ~/docker/label
```

```bash
vim Dockerfile
```

```dockerfile
FROM nginx
LABEL author="Abhigna" \
      project="roboshop" \
      component="frontend"
```

Build the image:

```bash
docker build -t label:v1 .
```

Show the labels stored in the image:

```bash
docker inspect -f '{{json .Config.Labels}}' label:v1
```

**Expected:** `{"author":"Abhigna","component":"frontend","project":"roboshop", ...}` ✅ (nginx's own `maintainer` label may be there too).

Find images by label:

```bash
docker images --filter label=project=roboshop
```

**Expected:** only `label:v1` ✅.

---

## Step 2: Look at the default bridge network

List Docker's networks:

```bash
docker network ls
```

**Expected:** `bridge`, `host` and `none` ✅. These are created when Docker is installed.

See the virtual network interface Docker created on the server:

```bash
ip a show docker0
```

**Expected:** `inet 172.17.0.1/16`: the gateway of the default bridge ✅.

Run nginx on the default bridge and see its IP:

```bash
docker run -d --name web-bridge -p 8081:80 nginx
```

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-bridge
```

**Expected:** a private IP like `172.17.0.2` ✅. From outside you reach it through the mapped port, `http://<public-ip>:8081`.

```bash
docker rm -f web-bridge
```

---

## Step 3: Run a container on the host network

Run nginx on the **host** network, with no `-p`:

```bash
docker run -d --name web-host --network host nginx
```

```bash
curl -s localhost | grep title
```

**Expected:** `<title>Welcome to nginx!</title>` ✅. nginx is on the server's port 80 directly; open `http://<public-ip>` too.

See that the container has no IP of its own:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}[{{.IPAddress}}]{{end}}' web-host
```

**Expected:** `[]` (empty): it uses the server's IP ✅.

```bash
docker rm -f web-host
```

> Overlay networks need Docker Swarm across several servers, so we don't run one here. In Kubernetes, the cluster network (CNI) does this job.

---

## Step 4: See a container lose its data

Run nginx and change its web page **inside** the container:

```bash
docker run -d --name web -p 8081:80 nginx
```

```bash
docker exec web sh -c 'echo "<h1>My changes</h1>" > /usr/share/nginx/html/index.html'
```

```bash
curl localhost:8081
```

**Expected:** `<h1>My changes</h1>` ✅.

Remove the container and start a fresh one:

```bash
docker rm -f web
```

```bash
docker run -d --name web -p 8081:80 nginx
```

```bash
curl -s localhost:8081 | grep title
```

**Expected:** `Welcome to nginx!` again: **our change is gone** ❌. Containers are ephemeral.

```bash
docker rm -f web
```

---

## Step 5: Keep data with an unnamed volume (host folder)

Create the folder ourselves and put a page in it:

```bash
mkdir -p ~/nginx-html
```

```bash
echo "<h1>Saved on the server</h1>" > ~/nginx-html/index.html
```

Mount the folder into the container's web folder:

```bash
docker run -d --name web -p 8081:80 -v /home/ec2-user/nginx-html:/usr/share/nginx/html nginx
```

```bash
curl localhost:8081
```

**Expected:** `<h1>Saved on the server</h1>` ✅.

Remove the container, start a new one with the same folder:

```bash
docker rm -f web
```

```bash
docker run -d --name web -p 8081:80 -v /home/ec2-user/nginx-html:/usr/share/nginx/html nginx
```

```bash
curl localhost:8081
```

**Expected:** still `<h1>Saved on the server</h1>` ✅. The data lives in our folder, not in the container.

```bash
docker rm -f web
```

---

## Step 6: Keep MongoDB data with a named volume

Create a named volume (Docker makes and manages the folder):

```bash
docker volume create mongodb-data
```

See where Docker keeps it:

```bash
docker volume inspect mongodb-data
```

**Expected:** `"Mountpoint": "/var/lib/docker/volumes/mongodb-data/_data"` ✅.

Run MongoDB with its data folder `/data/db` on the volume:

```bash
docker run -d --name mongodb -v mongodb-data:/data/db mongo:7
```

Save one record:

```bash
docker exec mongodb mongosh --quiet --eval 'db.getSiblingDB("school").students.insertOne({name: "Ravi"})'
```

Remove the container completely:

```bash
docker rm -f mongodb
```

Start a **new** MongoDB container on the same volume:

```bash
docker run -d --name mongodb -v mongodb-data:/data/db mongo:7
```

Read the record back (give MongoDB a few seconds to start first):

```bash
docker exec mongodb mongosh --quiet --eval 'db.getSiblingDB("school").students.find()'
```

**Expected:** `[ { _id: ObjectId(...), name: 'Ravi' } ]` ✅. The data survived the container.

Clean up this step:

```bash
docker rm -f mongodb
```

```bash
docker volume rm mongodb-data
```

---

# Part 3: Compose lab

We run the same two services as [Day 48](../day-48-dockerfile-instructions-roboshop-containers/README.md#step-9-create-the-roboshop-network), but from one file, and now MongoDB keeps its data in a named volume.

## Step 7: Prepare the RoboShop project folder

Make the project folder with a `catalogue` subfolder:

```bash
mkdir -p ~/docker/roboshop-compose/catalogue && cd ~/docker/roboshop-compose
```

Download and unzip the catalogue code into `catalogue/`:

```bash
curl -L -o /tmp/catalogue.zip https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip
```

```bash
unzip -o /tmp/catalogue.zip -d catalogue
```

Write the catalogue Dockerfile (the same one as [Day 48 Step 11](../day-48-dockerfile-instructions-roboshop-containers/README.md#step-11-build-the-catalogue-image)):

```bash
vim catalogue/Dockerfile
```

```dockerfile
FROM node:24-alpine
LABEL project="roboshop" component="catalogue"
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

The folder now looks like this:

```
roboshop-compose/
├── compose.yaml        ← next step
└── catalogue/
    ├── Dockerfile
    ├── package.json
    ├── server.js
    └── db/master-data.js
```

---

## Step 8: Write compose.yaml

```bash
vim compose.yaml
```

```yaml
networks:
  roboshop:

volumes:
  mongodb-data:

services:
  mongodb:
    image: mongo:7
    container_name: mongodb
    networks:
      - roboshop
    volumes:
      - mongodb-data:/data/db

  catalogue:
    build: ./catalogue
    image: catalogue:v1
    container_name: catalogue
    environment:
      MONGO_URL: "mongodb://mongodb:27017/catalogue"
    ports:
      - "8080:8080"
    networks:
      - roboshop
    depends_on:
      - mongodb
```

| Part | Meaning |
|---|---|
| `networks: roboshop:` | Create a user-defined bridge, so `mongodb` works as a DNS name |
| `volumes: mongodb-data:` | Create a named volume for MongoDB's data |
| `mongodb` → `image: mongo:7` | Use the official image (no build) |
| `mongodb` → `volumes:` | Keep `/data/db` on the named volume |
| `catalogue` → `build: ./catalogue` | Build the image from `catalogue/Dockerfile`, tag it `catalogue:v1` |
| `environment:` | Same as `docker run -e`; overrides the Dockerfile's ENV |
| `ports:` | Same as `-p 8080:8080` |
| `depends_on: mongodb` | Start MongoDB first. It only controls start **order**; it doesn't wait for MongoDB to be ready |

---

## Step 9: Build and start everything

Build the catalogue image and start both containers, the network and the volume:

```bash
docker compose up -d --build
```

**Expected:** lines like `Network roboshop-compose_roboshop Created`, `Volume "roboshop-compose_mongodb-data" Created`, `Container mongodb Started`, `Container catalogue Started` ✅. Compose adds the folder name as a prefix to the network and volume names.

List the project's containers:

```bash
docker compose ps
```

**Expected:** `mongodb` and `catalogue`, both `Up` (or `running`) ✅.

---

## Step 10: Load data and test catalogue

Load the product list into MongoDB:

```bash
docker compose exec -T mongodb mongosh < catalogue/db/master-data.js
```

Check catalogue's health:

```bash
curl localhost:8080/health
```

**Expected:** `{"app":"OK","mongo":true}` ✅.

List the products:

```bash
curl localhost:8080/products
```

**Expected:** a JSON list of products ✅.

---

## Step 11: Stop and start again: the data stays

Remove the containers and network (the volume stays):

```bash
docker compose down
```

```bash
docker volume ls
```

**Expected:** `roboshop-compose_mongodb-data` is still there ✅.

Start everything again:

```bash
docker compose up -d
```

```bash
curl localhost:8080/products
```

**Expected:** the same products, **without loading the data again** ✅. MongoDB found its data on the volume.

> If you get `"mongo":false` right after starting, wait a few seconds and try again: `depends_on` doesn't wait for MongoDB to be ready.

---

## Step 12: Clean up

Remove the containers, network **and** the volume:

```bash
docker compose down -v
```

Remove the leftover containers and images from Part 2:

```bash
docker rm -f $(docker ps -a -q)
```

```bash
docker rmi -f $(docker images -q)
```

Then **terminate the EC2 instance**.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `docker: 'compose' is not a docker command` | The Compose plugin isn't installed | `sudo dnf install -y docker-compose-plugin` |
| `no configuration file provided: not found` | You're not in the folder with `compose.yaml` | `cd ~/docker/roboshop-compose` |
| `Bind for 0.0.0.0:80 failed: port is already allocated` (host network or `-p`) | Another container or the server already uses that port | Remove the other container, or use another port |
| `/health` shows `"mongo":false` | MongoDB is still starting, or not on the same network | Wait and retry; check both services are under the same `networks:` |
| Data gone after `docker compose down` | You ran `down -v`, which deletes volumes | Use plain `docker compose down` to keep data |
| `Permission denied` writing to a host-folder volume | The container user can't write to our folder | Fix the folder's owner/permissions, or use a named volume |
| `mongosh` in Step 6 says it can't connect | MongoDB needs a few seconds to start | Wait and run it again |

## What I learned

| Topic | One line |
|---|---|
| Docker workflow | `docker build` → `docker run` (or `docker push` to share) |
| LABEL | key=value metadata on the image |
| bridge | Default network; IP only. User-defined bridge = names work as DNS ✅ |
| host | Container uses the server's network and ports; no isolation |
| overlay | One network across many servers (Swarm) |
| Ephemeral | Removing a container removes its data |
| Stateless vs stateful | Stateless apps fit containers as is; stateful apps need volumes |
| Volumes | Unnamed = our own server folder; named = Docker-managed ✅ preferred |
| Docker Compose | All containers, networks and volumes in one YAML; `up -d --build` / `down` |

```
compose.yaml
   │ docker compose up -d --build
   ▼
network roboshop ── mongodb  ◄── catalogue :8080
                       │
              volume mongodb-data  (survives "down", gone with "down -v")
```

---

## Interview questions

### Other Questions

1. **What network types does Docker have?**
   bridge (default, private IPs, IP-only on the default one), user-defined bridge (container names work as DNS), host (container uses the server's network directly), overlay (one network across many servers), and none (no network).

2. **Why does Docker recommend a user-defined bridge network?**
   On the default bridge, containers can only reach each other by IP, and IPs change when containers are recreated. A user-defined bridge has built-in DNS, so the container name works as the address.

3. **What is the host network, and when would you avoid it?**
   The container shares the server's network and ports, so no `-p` is needed. Avoid it in most cases: there's no network isolation and ports can clash.

4. **What does "containers are ephemeral" mean?**
   When a container is removed, the data written inside it is lost. Data that must survive goes in a volume.

5. **What is the difference between stateless and stateful applications?**
   A stateless app keeps no data of its own (catalogue, nginx), so any copy can replace another. A stateful app keeps data (MongoDB, MySQL), so its data must be on a volume.

6. **Named volume vs host-folder (bind mount) volume?**
   With a host folder, we create and manage the folder ourselves. A named volume is created and managed by Docker under `/var/lib/docker/volumes`, and is the preferred way to keep app data.

7. **What is Docker Compose?**
   A tool to define several containers, their networks and volumes in one YAML file, and build, start, stop or remove them all with one command. It's declarative.

8. **Does `depends_on` wait until the database is ready?**
   No, it only controls start order. To wait for readiness, add a `healthcheck` to the database and use `depends_on` with `condition: service_healthy`, or make the app retry.

9. **What's the difference between `docker compose down` and `docker compose down -v`?**
   `down` removes the containers and network but keeps volumes; `down -v` also deletes the volumes, so the data is lost.

10. **What is LABEL used for?**
    Adding metadata like owner, project or version to an image, which you can see with `docker inspect` and filter with `docker images --filter label=...`.
