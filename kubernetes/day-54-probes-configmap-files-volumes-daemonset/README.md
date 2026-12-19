# Day 54 - Health Checks (Probes), Config Files from ConfigMaps, Volumes (EBS vs EFS vs S3, emptyDir, hostPath) & DaemonSet

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** Kubernetes can **check the health** of your app with 3 probes: **startup** (has it finished booting?), **readiness** (can it take traffic?) and **liveness** (is it still healthy, or should it be restarted?). A whole config file like `nginx.conf` can live in a **ConfigMap** and be mounted into the container as a **volume**. Pods are temporary, so their files disappear with them. Today we see the storage options (**EBS, EFS, S3**), the temporary volumes (**emptyDir**, **hostPath**) and the **DaemonSet**, which runs one pod on every node, mainly to collect logs.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Probes · config files from a ConfigMap · kubectx/kubens · why storage lives outside the cluster · EBS vs EFS vs S3 · ephemeral volumes (emptyDir, hostPath) · DaemonSet · permanent storage (PV, PVC, StorageClass) | Keep apps healthy, give them config files, and pick the right storage |
| **Part 2: Lab** | Connect → install kubectx/kubens → probes (break readiness, watch liveness restart) → nginx.conf from a ConfigMap → emptyDir shared by 2 containers → DaemonSet with read-only hostPath → clean up | Do each one on a real EKS cluster |

**Before this:** [Day 53: Sets, Deployment, rolling update](../day-53-sets-deployment-rolling-update/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Health checks (probes)](#1-health-checks-probes)
2. [Config files from a ConfigMap (volume + volumeMount)](#2-config-files-from-a-configmap-volume--volumemount)
3. [kubectx and kubens](#3-kubectx-and-kubens)
4. [Why storage lives outside the cluster](#4-why-storage-lives-outside-the-cluster)
5. [EBS vs EFS vs S3](#5-ebs-vs-efs-vs-s3)
   - [5.1 What the filesystem does on EBS](#51-what-the-filesystem-does-on-ebs)
   - [5.2 EBS vs EFS: when to use which in production](#52-ebs-vs-efs-when-to-use-which-in-production)
6. [Ephemeral volumes: emptyDir and hostPath](#6-ephemeral-volumes-emptydir-and-hostpath)
7. [DaemonSet](#7-daemonset)
8. [Permanent storage: PV, PVC, StorageClass](#8-permanent-storage-pv-pvc-storageclass)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Connect kubectl to the cluster](#step-1-connect-kubectl-to-the-cluster)
- [Step 2: Install kubectx and kubens](#step-2-install-kubectx-and-kubens)
- [Step 3: Deployment with all 3 probes](#step-3-deployment-with-all-3-probes)
- [Step 4: Break the app: readiness, then liveness](#step-4-break-the-app-readiness-then-liveness)
- [Step 5: nginx.conf from a ConfigMap](#step-5-nginxconf-from-a-configmap)
- [Step 6: emptyDir shared by two containers](#step-6-emptydir-shared-by-two-containers)
- [Step 7: DaemonSet with a read-only hostPath](#step-7-daemonset-with-a-read-only-hostpath)
- [Step 8: Clean up](#step-8-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Health checks (probes)

**Definition:** A **probe** is a regular health check that the **kubelet** runs on a container. Based on the answer, Kubernetes waits, stops sending traffic, or restarts the container.

| Probe | Question it asks | When it runs | If it fails |
|---|---|---|---|
| **Startup** | "Has the app **finished booting**?" | Only at the start, until it passes once | Keeps waiting; after too many failures, restarts the container |
| **Readiness** | "Is the app **ready to take traffic**?" | All the time | Pod is **removed from the Service endpoints** (no traffic), **not restarted** |
| **Liveness** | "Is the app **still healthy**?" | All the time | Container is **restarted** |

- **Startup** protects slow apps: liveness and readiness wait until startup passes, so a slow-booting Java app isn't killed while it starts.
- **Readiness** is for apps that need time or other services: loading big data, waiting for the database. Traffic goes only to ready pods.
- **Liveness** catches an app that is running but stuck (hung, deadlocked). A restart usually fixes it.

**Analogy:** a new shop worker. **Startup** = has the worker arrived and set up the counter? **Readiness** = is the counter open for customers right now (they may be on a break)? **Liveness** = has the worker fainted? Then call for help (restart).

```
 container starts
       │
  STARTUP probe ──fails──► wait (restart after failureThreshold)
       │ passes once
       ▼
  ┌──────────────── runs all the time ────────────────┐
  │ READINESS fails → remove from Service (no traffic)│
  │ LIVENESS  fails → restart the container           │
  └───────────────────────────────────────────────────┘
```

**3 ways to check:**

| Type | Checks | Example |
|---|---|---|
| `httpGet` | HTTP status 200–399 = healthy | `GET /healthz` on port 80 |
| `tcpSocket` | Port accepts a connection | Port 3306 for MySQL |
| `exec` | Command exits with 0 | `cat /tmp/healthy` |

**Main settings:** `periodSeconds` (how often), `failureThreshold` (how many failures in a row before acting), `initialDelaySeconds` (wait before the first check).

| | Without probes | With probes ✅ |
|---|---|---|
| Pod starting | Gets traffic before it's ready → errors | Traffic only after readiness passes |
| App hangs | Stays broken until someone notices | Liveness restarts it automatically |
| Slow startup | Liveness might kill it during boot | Startup probe gives it time |

> **One-liner:** Startup waits for the app to boot, readiness controls whether a pod gets traffic, and liveness restarts a stuck container.

## 2. Config files from a ConfigMap (volume + volumeMount)

**Definition:** A ConfigMap can hold a **whole config file** (like `nginx.conf`), and Kubernetes can put that file **inside the container** using a **volume** and a **volumeMount**.

- On Day 52 we used ConfigMap values as **environment variables**. Here the ConfigMap holds a **file**.
- `volumes` (pod level) says **which** ConfigMap to use.
- `volumeMounts` (container level) says **where** the file appears inside the container, e.g. `/etc/nginx/nginx.conf`.

```yaml
data:
  nginx.conf: |            # key = file name, | = the multi-line file content follows
    <entire configuration>
```

```
ConfigMap nginx-conf            Pod
┌──────────────────┐   volumes:      ┌──────────────────────────────┐
│ nginx.conf: |    │──► nginx-conf ─►│ volumeMounts:                │
│   events {}      │                 │  /etc/nginx/nginx.conf  ✅    │
│   http { ... }   │                 │  (nginx reads it at start)   │
└──────────────────┘                 └──────────────────────────────┘
```

**Analogy:** the image is a **new phone**; the ConfigMap is your **settings backup**. Same phone, different settings per environment, without rebuilding the phone.

| | Config baked into the image | Config from a ConfigMap ✅ |
|---|---|---|
| Change config | Rebuild + push the image | Edit the ConfigMap, restart the pods |
| Same image for dev/prod | ❌ | ✅ |

> **One-liner:** We store `nginx.conf` in a ConfigMap and mount it with volumes + volumeMounts, so the same image works with different configs.

## 3. kubectx and kubens

**Definition:** **kubectx** switches between **clusters** (kubeconfig contexts) and **kubens** switches the **default namespace**, each with one short command.

| Without | With |
|---|---|
| `kubectl config use-context arn:aws:eks:...:cluster/roboshop-dev` | `kubectx roboshop-dev` |
| `kubectl get pods -n roboshop` every time | `kubens roboshop` once, then `kubectl get pods` |

> **One-liner:** kubectx switches clusters and kubens switches the default namespace, so we don't type `--context` or `-n` every time.

## 4. Why storage lives outside the cluster

**Definition:** **Ephemeral** means temporary. **Containers, pods and nodes are all ephemeral**: they can be deleted or replaced at any time.

- A pod's files live in the container's own filesystem. **Delete the pod and the files are gone.**
- Example: nginx writes `/var/log/nginx/access.log`. When the pod is deleted, that log file is deleted too.
- Nodes are replaced too (Spot nodes, upgrades, scaling). So important data must live **outside the cluster**: EBS, EFS or S3.

**Analogy:** a pod is a **hotel room**. Anything you leave in the room is cleared at checkout. Your valuables go in a **bank locker** (EBS/EFS/S3).

> **One-liner:** Pods and nodes are temporary, so we keep important data in storage outside the cluster (EBS, EFS, S3).

## 5. EBS vs EFS vs S3

**Definitions:**
- **EBS (Elastic Block Store)** = a **virtual hard disk** for one EC2 instance. Data is stored in fixed-size **blocks**; you format it with a filesystem and mount it.
- **EFS (Elastic File System)** = a **shared network folder**. The filesystem is already set (**NFS**, Network File System), and many servers can mount it at the same time.
- **S3 (Simple Storage Service)** = **object storage** over **HTTPS**. Every file is an **object** in a **bucket**; there's no disk or filesystem to manage.

```
EBS: 1 disk ── 1 server              EFS: 1 shared folder ── many servers       S3: bucket ◄─HTTPS─ apps, anywhere
     (same AZ only)                       (across AZs, over NFS)                    (objects: videos, images, backups)
```

| | EBS | EFS | S3 |
|---|---|---|---|
| Type | Block storage (hard disk) | File storage (NFS share) | Object storage |
| Setup | Format → create filesystem → mount | Filesystem is fixed (NFS); just mount | Nothing to mount; use the API / HTTPS |
| Attach to | **One** instance at a time (normally) | **Many** instances at once | Any app with access |
| AZ | **Same AZ** as the instance | Works across AZs in a region | Regional, available everywhere |
| Speed | **Fastest** | Slower than EBS | Slowest for small files, great at scale |
| Used for | OS disk, **databases** (MySQL, MongoDB) | Shared files: uploads, PDFs, images | Videos, images, **backups**, logs, static websites |

- EBS is like a **hard disk**: if the instance is in `us-east-1a`, the EBS volume must also be in `us-east-1a`.
- Streaming platforms keep videos and images in S3. AWS itself stores **database and disk backups (snapshots)** in S3.

**Analogy:** EBS = your **laptop's own hard disk**. EFS = a **shared office drive**. S3 = **Google Drive in the cloud**.

> **One-liner:** EBS is a fast block disk for one instance in one AZ (databases), EFS is a shared NFS filesystem for many instances, and S3 is object storage over HTTPS for files and backups.

### 5.1 What the filesystem does on EBS

**Definition:** A **filesystem** (ext4, xfs) is the software layer that turns an EBS volume's raw **blocks** into **files and folders**, and keeps track of which blocks belong to which file.

- An EBS volume alone is just a row of numbered blocks. It doesn't know what a "file" or "folder" is.
- The filesystem keeps a **catalogue**: file name → which blocks, plus size, owner, permissions and time.
- Every create, read, update and delete (CRUD) goes through the filesystem.

| Job | Simple meaning |
|---|---|
| **Create** | Picks free blocks for a new file and writes the data |
| **Read** | Finds which blocks hold `app.log` and joins them back into the file |
| **Update** | Changes the right blocks, or adds blocks when the file grows |
| **Delete** | Marks the file's blocks as free again |
| **Folders** | Builds the tree: `/data/mysql/...` |
| **Safety (journaling)** | Writes a small log first, so a crash doesn't corrupt files |

**Analogy:** EBS is an **empty library** with numbered shelves (blocks). The filesystem is the **librarian and the catalogue**: it decides which shelf each book goes on and finds it again when you ask by name.

```
 App:   "open /data/app.log"
          │
          ▼
 FILESYSTEM (ext4 / xfs)
   catalogue: app.log → blocks 12, 13, 57
          │
          ▼
 EBS VOLUME (raw blocks)
 [0][1]...[12][13]...[57]...   ← just numbered blocks, no file names
```

**That's why a new EBS volume needs 3 steps before use:**

See the new disk (no filesystem yet):

```bash
lsblk
```

Create a filesystem on it:

```bash
sudo mkfs -t xfs /dev/nvme1n1
```

Make a folder to use as the mount point:

```bash
sudo mkdir -p /data
```

Mount the disk on that folder so apps can use it:

```bash
sudo mount /dev/nvme1n1 /data
```

| Step | Meaning |
|---|---|
| Format (`mkfs`) | Put a filesystem on the raw blocks |
| Mount | Connect it to a folder (`/data`) so apps can read and write files |

> In EKS you don't run these. The **EBS CSI driver** formats and mounts the disk for the pod automatically when a PVC uses it.

| | EBS | EFS |
|---|---|---|
| Filesystem | **You choose** and create it (ext4, xfs) | **Already there** (NFS); no choice |
| Who manages the blocks | Your server's filesystem | AWS |

> **One-liner:** EBS only gives raw blocks; the filesystem (ext4/xfs) turns them into files and folders and handles create, read, update and delete, so a new EBS volume must be formatted and mounted first.

### 5.2 EBS vs EFS: when to use which in production

**Rule:** use **EBS by default**. Switch to **EFS only when many pods must read and write the same files at the same time**. Put big files that apps share over the internet (images, videos, backups) in **S3**.

| Ask this | If yes → |
|---|---|
| Is it a **database** or one app that needs **fast** disk? | **EBS** |
| Must **many pods / servers share the same files** at once? | **EFS** |
| Must pods move between **AZs** and keep the same data? | **EFS** (EBS is stuck in one AZ) |
| Are they files users upload/download (images, videos, PDFs) or backups? | **S3** |

| | EBS | EFS |
|---|---|---|
| Speed | ✅ **Fastest**, low latency | Slower (network filesystem) |
| Sharing | ❌ One instance / one pod at a time (`ReadWriteOnce`) | ✅ Many at once (`ReadWriteMany`) |
| AZ | ❌ Locked to one AZ | ✅ All AZs in the region |
| Cost | ✅ **Cheaper**, pay for the size you create | ~3× more per GB, pay for what you use |
| Size | Fixed (you can grow it) | Grows and shrinks automatically |
| Best for | Databases, OS disks, Kafka, Elasticsearch | Shared uploads, CMS (WordPress), shared config/ML data |

**Real examples (RoboShop):**

| Component | Storage | Why |
|---|---|---|
| MySQL, MongoDB, Redis (StatefulSet) | **EBS** gp3 | Fast, each pod has its own disk |
| Frontend / cart / catalogue (Deployment) | **None** (stateless) | No data stored in the pod |
| Product images uploaded by admins, shared by all pods | **S3** (or EFS) | Shared across pods and AZs |
| Database backups | **S3** | Cheap, durable |

**Which do DevOps engineers use most?**
- **EBS by far**: almost every EKS cluster uses **EBS (gp3) through the EBS CSI driver** for StatefulSets and databases. It's the default storage.
- **EFS sometimes**: only when shared `ReadWriteMany` storage is really needed.
- **Even better for databases in production:** a managed service like **Amazon RDS** or **DocumentDB**, so the data doesn't live inside the cluster at all. EBS in the cluster is common for dev, test and self-managed databases.

**Analogy:** EBS = your **own laptop's SSD** (fast, only yours). EFS = the **office shared drive** (everyone can use it, a bit slower, costs more).

> **One-liner:** EBS is the default for production apps and databases because it's fast and cheap but tied to one pod and one AZ; we use EFS only when many pods need to share the same files across AZs, and S3 for user files and backups.

## 6. Ephemeral volumes: emptyDir and hostPath

**Definition:** A **volume** is a folder that a pod can mount into its containers. **Ephemeral volumes** live only as long as the pod (or node). **Persistent volumes** keep data after the pod is gone (section 8).

| Volume | Where the data is | Lives until | Use |
|---|---|---|---|
| **emptyDir** | An empty folder on the node, created for the pod | The **pod is deleted** | Share files between containers in one pod (app + log sidecar), temp/cache |
| **hostPath** | A real folder **on the node** (e.g. `/var/log`) | The **node** is gone | Read node files, mainly **log collection** in a DaemonSet |

**emptyDir:**
- Created **empty** when the pod starts; deleted when the pod is deleted.
- Survives a **container restart** (the pod is still there).
- Every container in the pod can mount it, so it's how a sidecar reads the app's files.

**hostPath (be careful):**
- The pod gets **direct access to the node's disk**, so a bad or hacked pod could read or change node files.
- It's **generally not recommended**. The main exception is a **DaemonSet that ships log files** to outside storage, and then we mount it **read-only** (`readOnly: true`).

```
 NODE
 ├── /var/log  ◄──────────── hostPath (read-only) ── log-agent pod (DaemonSet)
 │
 └── pod "web"
       emptyDir "logs" (deleted with the pod)
        ├─ nginx      writes  /var/log/nginx/access.log
        └─ log-reader reads   /logs/access.log
```

| | emptyDir | hostPath | PV (EBS/EFS) ✅ for real data |
|---|---|---|---|
| Survives pod delete | ❌ | ✅ (on that node only) | ✅ |
| Safe | ✅ | ⚠️ node access | ✅ |
| Production use | Sidecars, cache | Log agents (read-only) | Databases, uploads |

> **One-liner:** emptyDir is a temporary folder shared by the containers of one pod; hostPath mounts a node folder and is used read-only by log-collecting DaemonSets.

## 7. DaemonSet

**Definition:** A **DaemonSet** makes sure **one pod runs on every node**. When a node is added, it gets the pod automatically; when a node is removed, its pod is removed.

- No `replicas` field: the number of pods = the number of nodes.
- Mostly used for **log collection** (Fluent Bit, Fluentd): each node's agent reads that node's log files through a read-only hostPath and ships them out (CloudWatch, Elasticsearch).
- Also for monitoring agents (node-exporter) and networking (`aws-node`, `kube-proxy` on EKS are DaemonSets).

```
 Node 1             Node 2             Node 3 (new)
 [log-agent]        [log-agent]        [log-agent]  ← added automatically
     │                  │                  │
     └────── ship logs ─┴──────────────────┴──► CloudWatch / Elasticsearch
```

| | Deployment | DaemonSet |
|---|---|---|
| How many pods | `replicas: N`, any nodes | **One per node** |
| Used for | Apps (frontend, cart) | Node agents (logs, monitoring, network) |

> **One-liner:** A DaemonSet runs one pod on every node, mainly for log and monitoring agents.

## 8. Permanent storage: PV, PVC, StorageClass

**Definition:** **Permanent (persistent) storage** keeps data after a pod is deleted. On EKS it's an **EBS** or **EFS** volume, connected to pods through 3 objects:

| Object | Simple meaning | Who creates it |
|---|---|---|
| **PersistentVolume (PV)** | The actual disk (EBS/EFS) as seen by Kubernetes | Admin, or automatically |
| **PersistentVolumeClaim (PVC)** | A pod's **request**: "I need 10 GB" | Developer, in the app YAML |
| **StorageClass** | The **recipe** for making new disks (type gp3, EBS CSI driver) | Admin, once |

| Provisioning | How | Used |
|---|---|---|
| **Static** | Admin creates the EBS volume + PV first; the PVC binds to it | Rarely; existing disks |
| **Dynamic** ✅ | The PVC names a StorageClass, and the disk is **created automatically** | Normal way in production |

```
 Pod ──uses──► PVC "I need 10Gi" ──StorageClass gp3──► PV ──► EBS disk (created automatically)
```

A **StatefulSet** gives each database pod its own PVC and disk. We do PV, PVC, StorageClass and StatefulSet hands-on in the next class.

> **One-liner:** A PVC requests storage, a StorageClass creates the disk automatically (dynamic provisioning), and the PV is the EBS/EFS disk that keeps data after the pod is gone.

---

# Part 2: Lab

## Lab setup

| Item | Value |
|---|---|
| Cluster | EKS `roboshop-dev` in `us-east-1` (created with `eksctl` on Day 51) |
| Where | Workstation EC2 with `kubectl`, `eksctl`, AWS CLI |
| Image | `nginx:1.27`, `busybox:1.36` |

Tip: open **2 terminals** on the workstation. Use terminal 2 to watch pods live.

---

## Step 1: Connect kubectl to the cluster

Write the cluster's login details into `~/.kube/config`:

```bash
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
```

**Expected:** `Updated context arn:aws:eks:us-east-1:…:cluster/roboshop-dev`.

Check the worker nodes:

```bash
kubectl get nodes
```

**Expected:** the nodes with `STATUS` `Ready` ✅.

---

## Step 2: Install kubectx and kubens

Install git if it isn't there:

```bash
sudo dnf install -y git
```

Download kubectx and kubens into `/opt/kubectx`:

```bash
sudo git clone https://github.com/ahmetb/kubectx /opt/kubectx
```

Make `kubens` available as a command everywhere:

```bash
sudo ln -s /opt/kubectx/kubens /usr/local/bin/kubens
```

Make `kubectx` available as a command everywhere:

```bash
sudo ln -s /opt/kubectx/kubectx /usr/local/bin/kubectx
```

List your clusters (the current one is highlighted):

```bash
kubectx
```

List the namespaces:

```bash
kubens
```

Set `default` as the namespace for the rest of the lab:

```bash
kubens default
```

**Expected:** `Active namespace is "default"`.

---

## Step 3: Deployment with all 3 probes

Create the Deployment and Service file:

```bash
vim probes.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          startupProbe:           # has nginx finished booting?
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
            failureThreshold: 30  # up to 60 seconds to start
          readinessProbe:         # can it take traffic?
            httpGet:
              path: /index.html
              port: 80
            periodSeconds: 5
            failureThreshold: 1   # 1 failure → no traffic
          livenessProbe:          # is it still healthy?
            httpGet:
              path: /index.html
              port: 80
            periodSeconds: 10
            failureThreshold: 3   # 3 failures (~30 s) → restart
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

| Probe | Settings | Meaning |
|---|---|---|
| startup | every 2 s, 30 tries | Gives nginx up to 60 s to boot |
| readiness | every 5 s, 1 failure | Quickly stops traffic when the page is missing |
| liveness | every 10 s, 3 failures | Restarts only if the problem lasts ~30 s |

Create the Deployment and Service:

```bash
kubectl apply -f probes.yaml
```

Check the pods:

```bash
kubectl get pods -l app=web
```

**Expected:** 2 pods, `READY 1/1`, `STATUS Running`, `RESTARTS 0`.

See the probes on one pod:

```bash
kubectl describe pod -l app=web | grep -E "Startup|Readiness|Liveness"
```

**Expected:** 3 lines showing `http-get http://:80/...` with your settings.

---

## Step 4: Break the app: readiness, then liveness

In **terminal 2**, watch the pods live:

```bash
kubectl get pods -l app=web -w
```

In **terminal 1**, save the first pod's name in a variable:

```bash
POD=$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
```

See the Service's pod IPs (2 endpoints):

```bash
kubectl get endpoints web
```

Delete the web page inside that pod, so `/index.html` returns 404:

```bash
kubectl exec $POD -- rm /usr/share/nginx/html/index.html
```

**Expected (terminal 2), within ~5 s:** the pod shows `READY 0/1` (readiness failed).

Check the Service again:

```bash
kubectl get endpoints web
```

**Expected:** only **1 IP** now. The broken pod was **removed from the Service**, so users don't hit it, but it was **not restarted** yet.

**Expected (terminal 2), after ~30 s:** `RESTARTS 1`, then `READY 1/1` again. Liveness failed 3 times, so the kubelet **restarted the container**. The new container starts from the image, which still has `index.html`, so the app is healthy again ✅.

See what happened in the pod's events:

```bash
kubectl describe pod $POD | tail -10
```

**Expected:** `Readiness probe failed: HTTP probe failed with statuscode: 404`, then `Liveness probe failed ...` and `Container nginx failed liveness probe, will be restarted`.

---

## Step 5: nginx.conf from a ConfigMap

Create a ConfigMap that holds a full `nginx.conf` with an extra `/healthz` page:

```bash
vim nginx-conf.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-conf
data:
  nginx.conf: |
    events {}
    http {
      server {
        listen 80;
        location / {
          root  /usr/share/nginx/html;
          index index.html;
        }
        location /healthz {
          return 200 "healthy\n";
        }
      }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx-custom
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: conf                    # which volume (below)
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf           # mount just this one file, not a whole folder
      livenessProbe:
        httpGet:
          path: /healthz                # the page from our config
          port: 80
  volumes:
    - name: conf
      configMap:
        name: nginx-conf                # the ConfigMap above
```

| Part | Meaning |
|---|---|
| `nginx.conf: \|` | Key = file name; the whole file follows |
| `volumes.configMap` | Turns the ConfigMap into a volume |
| `mountPath` + `subPath` | Places only `nginx.conf` at `/etc/nginx/nginx.conf`, keeping the other files in `/etc/nginx` |
| `livenessProbe /healthz` | Uses the health page our config added |

Create the ConfigMap and the pod:

```bash
kubectl apply -f nginx-conf.yaml
```

See the config file inside the container:

```bash
kubectl exec nginx-custom -- cat /etc/nginx/nginx.conf
```

**Expected:** your config, including `location /healthz`.

In **terminal 2**, forward port 8080 on the workstation to the pod's port 80:

```bash
kubectl port-forward pod/nginx-custom 8080:80
```

In **terminal 1**, call the new health page:

```bash
curl http://localhost:8080/healthz
```

**Expected:** `healthy` ✅. The config came from the ConfigMap, not from the image. Stop the port-forward with Ctrl+C.

> With `subPath`, edits to the ConfigMap don't reach a running pod. Restart the pod (or `kubectl rollout restart` for a Deployment) after changing the config.

---

## Step 6: emptyDir shared by two containers

Create a pod where nginx writes its logs into an emptyDir and a sidecar reads them:

```bash
vim emptydir.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: logs-demo
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx     # nginx writes access.log here
    - name: log-reader
      image: busybox:1.36
      command: ["sh", "-c", "touch /logs/access.log; tail -f /logs/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs              # same volume, different path
  volumes:
    - name: logs
      emptyDir: {}                      # empty folder, lives as long as the pod
```

Create the pod:

```bash
kubectl apply -f emptydir.yaml
```

**Expected:** `kubectl get pod logs-demo` shows `READY 2/2`.

Send 3 requests to nginx from the sidecar (containers in a pod share `localhost`):

```bash
for i in 1 2 3; do kubectl exec logs-demo -c log-reader -- wget -qO- http://localhost > /dev/null; done
```

Read the sidecar's output:

```bash
kubectl logs logs-demo -c log-reader
```

**Expected:** 3 `GET / HTTP/1.1" 200` lines. nginx wrote them; the sidecar read them through the **shared emptyDir** ✅.

See where the volume lives on the node:

```bash
kubectl get pod logs-demo -o wide
```

**Expected:** the pod's node. The emptyDir is a folder on that node, and it's **deleted when the pod is deleted**: run `kubectl delete pod logs-demo` + `kubectl apply -f emptydir.yaml` and the log starts empty again.

---

## Step 7: DaemonSet with a read-only hostPath

Create a DaemonSet that runs one "log agent" on every node and reads the node's logs:

```bash
vim daemonset.yaml
```

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
        - name: agent
          image: busybox:1.36
          command: ["sh", "-c", "sleep 3600"]
          volumeMounts:
            - name: node-logs
              mountPath: /host/var/log
              readOnly: true            # read only: the pod can't change node files
      volumes:
        - name: node-logs
          hostPath:
            path: /var/log              # the node's own log folder
```

| Part | Meaning |
|---|---|
| `kind: DaemonSet` | One pod per node; no `replicas` field |
| `hostPath: /var/log` | The node's real log folder |
| `readOnly: true` | Safe: the agent can read logs but not change them |

Create the DaemonSet:

```bash
kubectl apply -f daemonset.yaml
```

Check that there's one pod on each node:

```bash
kubectl get pods -l app=log-agent -o wide
```

**Expected:** the number of pods = the number of nodes (`kubectl get nodes`), each on a different `NODE` ✅.

Save one agent pod's name in a variable:

```bash
AGENT=$(kubectl get pods -l app=log-agent -o jsonpath='{.items[0].metadata.name}')
```

List the container log files of that node:

```bash
kubectl exec $AGENT -- ls /host/var/log/containers | head
```

**Expected:** files like `web-…_default_nginx-….log`: the logs of every pod on that node. A real agent (Fluent Bit) ships these to CloudWatch or Elasticsearch.

Try to write to the node's log folder:

```bash
kubectl exec $AGENT -- touch /host/var/log/test
```

**Expected:** `Read-only file system` ✅. The pod can read but not change the node.

---

## Step 8: Clean up

Delete everything from today's lab:

```bash
kubectl delete -f probes.yaml -f nginx-conf.yaml -f emptydir.yaml -f daemonset.yaml
```

**Expected:** all deployments, pods, the Service, the ConfigMap and the DaemonSet are deleted.

If you're done for the day, delete the cluster as on Day 51:

```bash
eksctl delete cluster --config-file=eksctl.yaml
```

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| Pod `Running` but `READY 0/1` | Readiness probe failing | `kubectl describe pod` → Events; fix the path/port or the app |
| `RESTARTS` keeps growing | Liveness probe failing (or too strict) | Check the probe path; raise `failureThreshold` or add a startup probe |
| Slow app restarts during boot | Liveness starts before the app is up | Add a `startupProbe` |
| `CreateContainerConfigError` | ConfigMap name in `volumes` doesn't exist | `kubectl get configmap`; fix the name |
| nginx `CrashLoopBackOff` after a config change | Syntax error in `nginx.conf` | `kubectl logs <pod>`; fix the ConfigMap |
| Config change not picked up | `subPath` mounts don't update live | Restart the pod / `kubectl rollout restart` |
| Sidecar log is empty | Volumes mounted at different volume names | Both containers must use the same `name:` |
| `Read-only file system` | hostPath mounted with `readOnly: true` | Expected for log agents |
| `kubens: command not found` | Symlink missing | `sudo ln -s /opt/kubectx/kubens /usr/local/bin/kubens` |

## What I learned

| Topic | One line |
|---|---|
| Startup probe | Waits for the app to boot; other probes start after it passes |
| Readiness probe | Fails → pod removed from Service endpoints, not restarted |
| Liveness probe | Fails → container restarted |
| Config file in ConfigMap | `key: \|` file → `volumes` + `volumeMounts` (+ `subPath`) |
| kubectx / kubens | Switch cluster / default namespace quickly |
| Ephemeral | Pods, containers, nodes are temporary; keep data outside |
| EBS / EFS / S3 | Block disk (1 instance, 1 AZ) / shared NFS (many) / objects over HTTPS |
| Filesystem on EBS | ext4/xfs turns raw blocks into files and folders; format + mount first |
| EBS vs EFS in prod | EBS by default (fast, cheap); EFS only for shared ReadWriteMany |
| emptyDir | Temp folder shared by the pod's containers; dies with the pod |
| hostPath | Node folder; read-only for log agents only |
| DaemonSet | One pod per node; log and monitoring agents |
| PV / PVC / StorageClass | Disk / request / recipe; dynamic provisioning is the normal way |

```
 Probes:   startup ✅ ─► readiness (traffic on/off) + liveness (restart)
 Config:   ConfigMap nginx.conf ─► volume ─► volumeMount /etc/nginx/nginx.conf
 Storage:  emptyDir (pod) · hostPath (node) · PV → EBS/EFS (permanent) · S3 (objects)
 DaemonSet: node1 [agent]  node2 [agent]  node3 [agent] ─► ship logs out
```

---

## Interview questions

### Other Questions

1. **What are the 3 probes in Kubernetes?**
   Startup checks whether the app finished booting (runs only at start). Readiness checks whether it can take traffic; if it fails, the pod is removed from the Service. Liveness checks whether it's still healthy; if it fails, the container is restarted.

2. **Readiness vs liveness: what's the difference?**
   A failed readiness probe stops traffic to the pod but doesn't restart it. A failed liveness probe restarts the container. Use readiness for "not ready yet / dependency down", liveness for "stuck, needs a restart".

3. **Why do we need a startup probe?**
   For slow-starting apps. Without it, the liveness probe may fail during boot and restart the app forever. The startup probe holds liveness and readiness until the app is up.

4. **What probe types are there?**
   `httpGet` (status 200–399), `tcpSocket` (port accepts a connection) and `exec` (command exits 0).

5. **What happens to a pod whose readiness probe fails?**
   It stays running but becomes `READY 0/1`, and its IP is removed from the Service's endpoints, so no traffic is sent to it until it passes again.

6. **How do you give nginx a custom `nginx.conf` without rebuilding the image?**
   Store the file in a ConfigMap, add it as a `configMap` volume and mount it at `/etc/nginx/nginx.conf` with `subPath: nginx.conf`.

7. **volumes vs volumeMounts?**
   `volumes` (pod level) defines the storage source: ConfigMap, emptyDir, hostPath, PVC. `volumeMounts` (container level) says where that volume appears inside a container.

8. **Why shouldn't we store data inside a pod?**
   Pods, containers and nodes are ephemeral. When a pod is deleted or moved, its files are gone. Data goes to EBS, EFS or S3.

9. **EBS vs EFS vs S3?**
   EBS is a fast block disk attached to one instance in one AZ (OS, databases). EFS is a shared NFS filesystem many instances mount at once (shared files). S3 is object storage over HTTPS (videos, images, backups).

10. **Can one EBS volume be attached to two EC2 instances?**
    Normally no: one instance at a time, in the same AZ. (Only io1/io2 support Multi-Attach, for special cluster-aware apps.) For sharing, use EFS.

11. **What is emptyDir? When is it deleted?**
    A temporary folder created empty when the pod starts and shared by all its containers. It survives container restarts but is deleted with the pod. Used for sidecars and cache.

12. **Why is hostPath not recommended?**
    It gives the pod direct access to the node's filesystem, which is a security risk, and the data is tied to one node. Exception: log-collecting DaemonSets mount node log folders read-only.

13. **What is a DaemonSet? Give examples.**
    A controller that runs one pod on every node, adding pods to new nodes automatically. Examples: Fluent Bit/Fluentd log agents, node-exporter, and on EKS `aws-node` and `kube-proxy`.

14. **Static vs dynamic provisioning?**
    Static: an admin creates the disk and PV first, and the PVC binds to it. Dynamic: the PVC names a StorageClass and the disk is created automatically. Dynamic is the normal way.

15. **What are PV, PVC and StorageClass?**
    PV is the actual disk in Kubernetes. PVC is a pod's request for storage ("10 Gi"). StorageClass is the recipe used to create disks automatically (for example EBS gp3 through the EBS CSI driver).

16. **What is the role of the filesystem on an EBS volume?**
    EBS gives only raw blocks. The filesystem (ext4, xfs) organises them into files and folders, keeps the map of which blocks belong to which file, and handles create, read, update and delete. That's why a new volume is formatted (`mkfs`) and mounted before use.

17. **EBS or EFS for a production database on EKS? Why?**
    EBS (gp3) through the EBS CSI driver: it's faster and cheaper, and each database pod in a StatefulSet gets its own disk. EFS is a network filesystem, slower, and meant for sharing. Even better in production is a managed database like RDS.

18. **When would you choose EFS over EBS?**
    When many pods must read and write the same files at the same time (`ReadWriteMany`), or pods move across AZs and need the same data, for example shared uploads or WordPress content.

19. **A pod with an EBS volume moved to a node in another AZ and is stuck Pending. Why?**
    An EBS volume can attach only to a node in its own AZ. Fix it by keeping the pod in that AZ (the StorageClass uses `WaitForFirstConsumer` and the scheduler respects the volume's zone), or use EFS if the data must be available in every AZ.
