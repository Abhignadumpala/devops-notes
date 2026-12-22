# Day 56 - StatefulSet, Headless Service, Vertical vs Horizontal Scaling & HPA

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** Databases can't share one disk between all their copies, so each copy keeps **its own disk** and sends its changes to the others. A **StatefulSet** is built for this: every pod gets a **fixed name** (`mysql-0`, `mysql-1`), **its own PVC and disk**, and is created **in order**. A **headless Service** lets the pods find each other's real IPs. Then we scale apps **horizontally** with the **Horizontal Pod Autoscaler (HPA)**: when average CPU goes above the target, Kubernetes adds pods.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Storage recap · why databases need their own disk per copy · Deployment vs StatefulSet · headless Service · pod and PVC names · vertical vs horizontal scaling · HPA and its 3 requirements · k9s | Run stateful apps safely and scale apps automatically |
| **Part 2: Lab** | Connect → StorageClass → headless Service + StatefulSet → per-pod data, order, DNS → metrics server → Deployment with requests + probes → HPA → load test → k9s → clean up | Do both on a real EKS cluster |

**Before this:** [Day 55: PV, PVC, StorageClass, EBS and EFS](../day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Storage recap](#1-storage-recap)
2. [Why database copies can't share one disk](#2-why-database-copies-cant-share-one-disk)
3. [StatefulSet](#3-statefulset)
4. [Headless Service](#4-headless-service)
   - [4.1 ClusterIP vs headless: how traffic really reaches a pod](#41-clusterip-vs-headless-how-traffic-really-reaches-a-pod)
   - [4.2 Is it safe to connect to a pod IP directly?](#42-is-it-safe-to-connect-to-a-pod-ip-directly)
   - [4.3 In real setups: two Services for one database](#43-in-real-setups-two-services-for-one-database)
5. [Deployment vs StatefulSet](#5-deployment-vs-statefulset)
6. [Vertical vs horizontal scaling](#6-vertical-vs-horizontal-scaling)
7. [Horizontal Pod Autoscaler (HPA)](#7-horizontal-pod-autoscaler-hpa)
8. [k9s](#8-k9s)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Connect kubectl and check the EBS driver](#step-1-connect-kubectl-and-check-the-ebs-driver)
- [Step 2: Create the StorageClass](#step-2-create-the-storageclass)
- [Step 3: Create a headless Service and a StatefulSet](#step-3-create-a-headless-service-and-a-statefulset)
- [Step 4: See the order, names and PVCs](#step-4-see-the-order-names-and-pvcs)
- [Step 5: Each pod keeps its own data](#step-5-each-pod-keeps-its-own-data)
- [Step 6: Headless DNS: find each pod](#step-6-headless-dns-find-each-pod)
- [Step 7: Scale down: reverse order, PVCs stay](#step-7-scale-down-reverse-order-pvcs-stay)
- [Step 8: Install the metrics server](#step-8-install-the-metrics-server)
- [Step 9: Deployment with requests, limits and probes](#step-9-deployment-with-requests-limits-and-probes)
- [Step 10: Create the HPA](#step-10-create-the-hpa)
- [Step 11: Generate load and watch it scale](#step-11-generate-load-and-watch-it-scale)
- [Step 12: Install k9s](#step-12-install-k9s)
- [Step 13: Clean up](#step-13-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Storage recap

| Object | One line | Level |
|---|---|---|
| **PV** | The physical representation of a disk | Cluster |
| **PVC** | A claim (request) for storage from one namespace | Namespace |
| **StorageClass** | Creates the disk and PV automatically (dynamic provisioning) | Cluster |

| Step | Dynamic provisioning | Static provisioning |
|---|---|---|
| 1 | Add the CSI IAM policy to the node role | Same |
| 2 | Install the CSI driver | Same |
| 3 | Create a **StorageClass** + **PVC** | Create the **disk** (EBS: in the **same AZ as a node**) |
| 4 | Pod uses the PVC | Create **PV + PVC + Pod** |

Full steps: [Day 55 lab](../day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md#part-2-lab).

## 2. Why database copies can't share one disk

**Definition:** A **database cluster** is several copies (nodes) of the same database working together, so one can fail without losing service.

- **If all copies shared one disk:** when NODE-A writes, it must **lock** the data so no other copy reads or writes it at the same time. NODE-B then has to **wait** for NODE-A to finish, and there's no point in having a cluster.
- **So each database copy has its own storage.** When NODE-A changes its data, it **sends (replicates) the change** to the other copies, often asynchronously.
- To do that, each copy must **know the other copies' addresses**.

```
 ❌ Shared disk                          ✅ Own disk per copy (real DB clusters)
 NODE-A ─┐                              NODE-A [disk-A] ──replicate──► NODE-B [disk-B]
 NODE-B ─┼─► one disk (locked, others       │                              │
 NODE-C ─┘   wait)                          └────────replicate──────► NODE-C [disk-C]
```

**Analogy:** 3 accountants sharing **one notebook** take turns, and two of them always wait. If each has **their own notebook** and they phone each other with updates, all three work at the same time.

> **One-liner:** Database copies don't share one disk because locking would make them wait for each other; each copy has its own disk and replicates changes to its peers.

## 3. StatefulSet

**Definition:** A **StatefulSet** runs **stateful** apps (databases like MySQL, MongoDB, Redis, RabbitMQ). Each pod gets a **fixed name**, **its own PVC and disk**, and a **stable DNS name**, and pods are created and deleted **in order**.

- **Fixed names:** `mysql-0`, `mysql-1`, `mysql-2`. A pod's name is its **identity**.
- **Own storage:** `volumeClaimTemplates` creates one PVC per pod, named **`<template-name>-<pod-name>`**, e.g. `data-mysql-0`. If `mysql-0` restarts, the new `mysql-0` finds **the same PVC by its name** and reattaches **the same disk**.
- **Order:** created `-0 → -1 → -2` (each waits for the previous one to be Ready); deleted in **reverse** `-2 → -1 → -0`.

```
 StatefulSet mysql (serviceName: mysql-headless)
 ┌──────────┐   ┌──────────┐   ┌──────────┐
 │ mysql-0  │   │ mysql-1  │   │ mysql-2  │     created 0 → 1 → 2
 └────┬─────┘   └────┬─────┘   └────┬─────┘     deleted 2 → 1 → 0
 data-mysql-0   data-mysql-1   data-mysql-2     (one PVC + EBS disk each)
```

**Analogy:** a Deployment's pods are **hotel guests**: any room will do and nobody remembers them. StatefulSet pods are **employees with a fixed desk and locker**: `mysql-0` always comes back to locker `data-mysql-0`.

> **One-liner:** A StatefulSet gives each pod a fixed name, its own PVC and disk (`<template>-<pod>`), a stable DNS name and ordered start/stop, for databases.

## 4. Headless Service

**Definition:** A **headless Service** is a Service with **`clusterIP: None`**. It has no virtual IP; DNS returns the **real IPs of the pods** instead, and gives each StatefulSet pod its own DNS name.

**Why is it called "headless"?** A normal Service has a **"head"**: one front door (the ClusterIP) that stands in front of all the pods and spreads traffic across them. Remove that front door and the Service is **headless**: there's no single IP and no load balancing, so clients go straight to the pods.

```
 NORMAL SERVICE (has a head)              HEADLESS SERVICE (no head)

     [ ClusterIP 10.100.5.20 ]  ← head        (no front door)
       /        |           pod-1      pod-2     pod-3            mysql-0   mysql-1   mysql-2
                                            ▲         ▲         ▲
                                  each pod reached directly by its own DNS name
```

It is still a **real Service object**; only the IP is missing:

| | Normal Service | Headless Service |
|---|---|---|
| Name | ✅ | ✅ |
| Selector (picks pods by label) | ✅ | ✅ |
| Keeps a list of ready pod IPs | ✅ | ✅ |
| DNS name | ✅ returns the ClusterIP | ✅ returns the **pod IPs** |
| Per-pod DNS names (`mysql-0.mysql-headless`) | ❌ | ✅ (with a StatefulSet) |
| ClusterIP | ✅ | ❌ `None` |
| kube-proxy load balancing | ✅ | ❌ |

One line in the YAML makes a Service headless:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
spec:
  clusterIP: None        # ← this line makes it headless
  selector:
    app: mysql
  ports:
    - port: 3306
```

> **One-liner:** A headless Service is a normal Service minus the ClusterIP. It has no front-door IP and no load balancing; it acts as a DNS helper that returns the pods' own IPs and gives each StatefulSet pod a fixed name.

**Why do we set `clusterIP: None`?** Because **we don't want Kubernetes to pick the pod for us**. For a database, **we** must choose the exact pod.

If we keep a ClusterIP, DNS returns **only that one IP** (you never learn the pod IPs), and kube-proxy sends each connection to a **random pod**:

```
 app ─► "mysql" ─DNS─► 10.100.5.20 (ClusterIP) ─kube-proxy─► random pod
                                                              mysql-0? mysql-1? mysql-2?
```

For a database, a random pod is wrong:

| Need | Why a random pod breaks it |
|---|---|
| **Writes must go to the primary** (`mysql-0`) | A write could land on `mysql-2`, a read-only replica |
| **Replicas copy data from the primary** | `mysql-1` must reach **exactly** `mysql-0`, not "any MySQL pod" |
| **DB pods must know all members** (MongoDB, Kafka, Cassandra) | They need the full list of peers; a ClusterIP gives only one IP |

Setting `clusterIP: None` tells Kubernetes three things:

1. **Don't create** a virtual IP for this Service.
2. **Don't set up** kube-proxy load balancing for it.
3. **Put the real pod IPs into DNS** instead, plus one DNS name per StatefulSet pod.

```
 app     ─► "mysql-0.mysql-headless" ─DNS─► mysql-0's IP   (exactly the primary)
 mysql-1 ─► "mysql-0.mysql-headless"        (replica finds the primary to copy data)
 "mysql-headless" ─DNS─► IPs of mysql-0, mysql-1, mysql-2   (full member list)
```

Kubernetes creates the per-pod DNS names **only** when the StatefulSet's Service is headless. That's why `serviceName` must point to a headless Service.

**Analogy:** a ClusterIP is a bank's **customer-care number**: any free agent answers, which is fine for general questions (stateless apps). Headless is your **branch manager's direct number**: you need that one person because they hold *your* account (the primary holds the data).

> **One-liner:** We set `clusterIP: None` so Kubernetes doesn't put a load-balancing virtual IP in front of the pods. DNS then returns each pod's real IP and gives each StatefulSet pod a fixed name, so apps and replicas reach the exact pod they need.

- **The problem:** a DB pod that gets a write must send the change to its **peers**, so it needs their IPs. A normal Service puts the pods behind **one ClusterIP**: ask DNS for the Service and you get the Service's IP, not the pods'.
- **The fix:** with `clusterIP: None`, DNS returns **all pod IPs**, and each pod gets a stable name: **`<pod>.<service>.<namespace>.svc.cluster.local`**, e.g. `mysql-1.mysql-headless.default.svc.cluster.local`.
- A StatefulSet **must** name its headless Service in `serviceName`.

```
 Normal Service (ClusterIP)                  Headless Service (clusterIP: None)
 nslookup cart ─► 10.100.12.5 (one VIP)      nslookup mysql-headless ─► 192.168.1.10
                    │ load-balances                                     192.168.2.20
                    ▼                                                    192.168.3.30
              any pod (random)               nslookup mysql-1.mysql-headless ─► 192.168.2.20 only
```

| | Normal Service | Headless Service |
|---|---|---|
| `clusterIP` | A virtual IP | `None` |
| DNS returns | The Service IP | **Each pod's IP** |
| Per-pod DNS name | ❌ | ✅ `mysql-0.mysql-headless` |
| Used for | Sending traffic to any pod (frontend, cart) | **Pods finding each other** (DB replication) |

> **One-liner:** A headless Service (`clusterIP: None`) returns the pods' real IPs and gives each StatefulSet pod a stable DNS name, so database peers can find each other.

### 4.1 ClusterIP vs headless: how traffic really reaches a pod

**Definition:** Both kinds of Service give you a **fixed name**, because pod IPs keep changing. The difference is where the name leads: a **ClusterIP** Service leads to **any** healthy pod; a **headless** Service gives **each pod its own name** that leads to **that exact pod**.

**Deployment + ClusterIP Service (stateless apps)**

- Deployment pods are **ephemeral**: a restarted pod gets a **new IP**, so the app can't use pod IPs.
- The Service gives one **fixed name** (`cart`) and one **fixed virtual IP** (the ClusterIP).
- The ClusterIP belongs to no machine. **kube-proxy** on every node swaps it for the IP of one **ready** pod, so you also get load balancing.
- A random pod is fine because all Deployment pods are the same.

**StatefulSet + headless Service (databases)**

- `clusterIP: None` means **the Service** has no IP. **The pods still have their own IPs.**
- Each pod gets a **fixed DNS name**: `mysql-0.mysql-headless`, `mysql-1.mysql-headless`.
- The app uses the **DNS name**. DNS turns it into the pod's **current IP**, and the packets go **straight to that pod**. There is no virtual IP and no kube-proxy swap.
- If `mysql-0` restarts, it gets a **new IP** but keeps the **same name**, and DNS updates to the new IP. The app never notices.
- You need one **exact** pod because StatefulSet pods are **not the same**: `mysql-0` is the primary (it takes writes), the others are replicas, and each has its own disk.

```
 DEPLOYMENT + ClusterIP Service
 app ─► "cart" ──DNS──► 10.100.5.20 (ClusterIP) ──kube-proxy──► any ready pod IP
        fixed name      fixed virtual IP                         (changes; random pick)

 STATEFULSET + Headless Service
 app ─► "mysql-0.mysql-headless" ──DNS──► 192.168.1.10 (mysql-0's pod IP)
        fixed name for ONE pod            no virtual IP, no kube-proxy
                                          mysql-0 restarts → new IP, same name,
                                          DNS updates
```

**Analogy:**

- **ClusterIP** = a company's **reception phone number**. You call one number and any free person answers.
- **Headless** = each person's **direct extension**. You call `mysql-0` and you always reach the manager (the primary). If they move desks (new IP), their extension stays the same.

| | ClusterIP Service | Headless Service |
|---|---|---|
| Used with | Deployment (stateless) | StatefulSet (stateful) |
| Fixed name | One name for the Service | **One name per pod** |
| Service IP | ✅ ClusterIP (virtual) | ❌ `None` |
| DNS returns | The ClusterIP | The pod's real IP |
| Who picks the pod | kube-proxy (any ready pod) | **You**, by the pod's name |
| Pods | All the same | Each one different (primary, replicas) |

> **One-liner:** A ClusterIP Service maps a fixed name and virtual IP to any healthy pod, while a headless Service gives each pod its own fixed DNS name that resolves straight to that pod's current IP.

### 4.2 Is it safe to connect to a pod IP directly?

**Yes.** A normal Service never hid the pod IPs; the connection **ends at a pod IP in both cases**. The ClusterIP is for **load balancing and one fixed address**, not for security.

- Pod IPs and ClusterIPs are both **private**: nothing on the internet can reach them. On EKS, pod IPs come from your **private subnets**.
- Even with a normal Service, **any pod in the cluster** can reach the DB through the Service IP. Hiding an IP is not protection.
- Real protection comes from the layers below.

| Layer | What protects the DB |
|---|---|
| Network | Private subnets, no public IP |
| Kubernetes | **NetworkPolicy**: "only pods labelled `app=backend` can reach port 3306" |
| AWS (EKS) | Security groups |
| Database | Username and password (from a Secret), TLS |

> **One-liner:** Connecting to a pod IP is safe because pod IPs are private and a ClusterIP ends at a pod IP anyway; security comes from private subnets, NetworkPolicy, security groups and DB authentication.

### 4.3 In real setups: two Services for one database

```
                     ┌── mysql-headless (clusterIP: None)
 backend WRITES ────►│     mysql-0.mysql-headless ─► primary only
                     │     (replicas also use these names to copy data)
                     │
 backend READS  ────►└── mysql-read (normal ClusterIP)
                           load-balanced across mysql-0, mysql-1, mysql-2
```

- **Headless Service:** writes go to the **primary** by name, and the DB pods find each other for replication.
- **Normal ClusterIP Service:** reads are spread across all replicas.

> **One-liner:** Databases often use two Services: a headless one to reach the primary and let peers find each other, and a normal ClusterIP one to spread reads across replicas.

## 5. Deployment vs StatefulSet

| | Deployment | StatefulSet |
|---|---|---|
| For | **Stateless** apps (frontend, backend APIs) | **Stateful** apps (databases, queues) |
| Storage | All replicas share the same volume (or none) | **Each replica gets its own PVC + disk** (`volumeClaimTemplates`) |
| Service | Normal ClusterIP | **Headless Service required** (`serviceName`) |
| Pod names | Random: `<deployment>-<pod-template-hash>-<5 random chars>`, e.g. `web-5755c69f54-87zpl` | Fixed: `mysql-0`, `mysql-1`, `mysql-2` |
| Order | All pods at once, any order | Created `0 → 1 → 2`, deleted `2 → 1 → 0` |
| Pod restart | New random name, any disk | **Same name, same PVC, same disk** |
| ReplicaSet | ✅ Creates a ReplicaSet | ❌ No ReplicaSet; manages pods directly |
| Scale down | Removes any pods | Removes the highest number first; **PVCs are kept** |

> **One-liner:** Deployments are for stateless apps with random pod names and shared or no storage; StatefulSets are for stateful apps with fixed names, a disk per pod, a headless Service and ordered start/stop.

## 6. Vertical vs horizontal scaling

| | Vertical scaling (scale up) | Horizontal scaling (scale out) ✅ |
|---|---|---|
| What | Give the **same server more** CPU/RAM | Add **more servers / pods** |
| Example | t3.medium → t3.xlarge | 2 pods → 5 pods |
| Downtime | ⚠️ Usually (restart to resize) | ✅ None |
| Limit | The biggest machine size | Practically none |
| In Kubernetes | VPA (Vertical Pod Autoscaler) | **HPA** (Horizontal Pod Autoscaler) |

**Analogy:** a busy shop. **Vertical** = make the one cashier work faster (and close the counter while you train them). **Horizontal** = open more counters.

> **One-liner:** Vertical scaling adds CPU/RAM to the same server and usually needs downtime; horizontal scaling adds more servers or pods with no downtime, which is what the HPA does.

## 7. Horizontal Pod Autoscaler (HPA)

**Definition:** The **HPA** adds or removes pods of a Deployment (or StatefulSet) automatically based on a metric, usually **average CPU utilization**. Example: if average CPU goes **above 75%**, add replicas.

**It uses the average across all pods:**

| Pod | CPU |
|---|---|
| pod-1 | 80% |
| pod-2 | 90% |
| pod-3 | 10% |
| **Average** | **(80 + 90 + 10) ÷ 3 = 60%** → below 75%, **no scaling** |

**How many pods it wants:** `desired = ceil(current pods × current average ÷ target)`

- 3 pods at 60%, target 75 → `ceil(3 × 60 ÷ 75) = ceil(2.4) = 3` → stays 3.
- 3 pods at 90%, target 75 → `ceil(3 × 90 ÷ 75) = ceil(3.6) = 4` → **adds 1 pod**.

**CPU % is measured against the pod's `requests`:** a pod with `requests.cpu: 100m` using `20m` is at **20%**.

**The 3 things HPA needs:**

| # | Requirement | Why |
|---|---|---|
| 1 | **Resource requests** (and limits) on the container, e.g. `cpu: 100m` | % is calculated from the request; without it the HPA shows `<unknown>` |
| 2 | **Metrics server** installed in the cluster | The HPA reads pod CPU/memory from it (`kubectl top`) |
| 3 | **All probes** (startup, readiness, liveness) | New pods get traffic only when they're really ready |

```
 metrics server ──CPU per pod──► HPA (target 75%) ──"need 4"──► Deployment replicas 3 → 4
        ▲                                                              │
        └─────────────────────── pods report usage ◄───────────────────┘
```

- Scaling **up** happens within about 15–30 seconds; scaling **down** waits about **5 minutes** (stabilization window) to avoid flapping.
- The HPA adds **pods**. If the nodes are full, new pods stay `Pending` until a node autoscaler (Cluster Autoscaler / Karpenter) adds nodes.

> **One-liner:** The HPA compares the pods' average CPU (as % of their requests) to a target and adds or removes replicas; it needs resource requests, the metrics server and probes.

## 8. k9s

**Definition:** **k9s** is a terminal dashboard for Kubernetes: you see pods, logs and events live, and move around with the keyboard instead of typing `kubectl` commands.

| Key | Does |
|---|---|
| `:pods`, `:svc`, `:hpa` | Switch to that resource |
| `l` | Logs of the selected pod |
| `d` | Describe |
| `s` | Shell into the container |
| `Ctrl+d` | Delete |
| `:q` | Quit |

> **One-liner:** k9s is a keyboard-driven terminal UI for watching and managing Kubernetes resources live.

---

# Part 2: Lab

## Lab setup

| Item | Value |
|---|---|
| Cluster | EKS `roboshop-dev` in `us-east-1` (created with `eksctl`, Day 51) |
| Where | Workstation EC2 with `kubectl`, `eksctl`, AWS CLI |
| Needs | EBS CSI driver + IAM policy from [Day 55 Steps 2–3](../day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md#step-2-give-the-nodes-ebs-and-efs-permissions) |

Tip: open **2 terminals** on the workstation. Use terminal 2 to watch.

---

## Step 1: Connect kubectl and check the EBS driver

Write the cluster's login details into `~/.kube/config`:

```bash
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
```

Check that the EBS CSI driver is running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

**Expected:** `ebs-csi-controller` and `ebs-csi-node` pods `Running`. If there are none (for example you recreated the cluster), do [Day 55 Steps 2–3](../day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md#step-2-give-the-nodes-ebs-and-efs-permissions) first.

---

## Step 2: Create the StorageClass

Create the StorageClass that the StatefulSet's PVCs will use:

```bash
vim sc.yaml
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

Create it:

```bash
kubectl apply -f sc.yaml
```

**Expected:** `storageclass.storage.k8s.io/ebs-gp3 created`.

---

## Step 3: Create a headless Service and a StatefulSet

Create the file:

```bash
vim statefulset.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None                 # headless: no virtual IP, DNS returns pod IPs
  selector:
    app: web
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web-headless       # required: the headless Service above
  replicas: 3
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
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:           # one PVC per pod: www-web-0, www-web-1, www-web-2
    - metadata:
        name: www
      spec:
        storageClassName: ebs-gp3
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
```

| Part | Meaning |
|---|---|
| `clusterIP: None` | Makes the Service headless |
| `serviceName` | Links the StatefulSet to the headless Service (gives per-pod DNS names) |
| `volumeClaimTemplates` | A PVC **template**: Kubernetes makes one PVC + EBS disk **per pod** |

In **terminal 2**, watch the pods appear:

```bash
kubectl get pods -l app=web -w
```

In **terminal 1**, create the Service and StatefulSet:

```bash
kubectl apply -f statefulset.yaml
```

**Expected (terminal 2):** `web-0` becomes `Running` **first**, then `web-1`, then `web-2`, one after another, not all at once ✅.

---

## Step 4: See the order, names and PVCs

List the PVCs:

```bash
kubectl get pvc
```

**Expected:** `www-web-0`, `www-web-1`, `www-web-2`, all `Bound`: the **`<template>-<pod>`** pattern, one disk per pod.

Look for a ReplicaSet:

```bash
kubectl get rs
```

**Expected:** no ReplicaSet for `web`. A StatefulSet manages its pods directly.

---

## Step 5: Each pod keeps its own data

Write each pod's own name into its own disk:

```bash
for i in 0 1 2; do kubectl exec web-$i -- sh -c 'echo "I am $(hostname)" > /usr/share/nginx/html/index.html'; done
```

Read the page from `web-1`:

```bash
kubectl exec web-1 -- cat /usr/share/nginx/html/index.html
```

**Expected:** `I am web-1`.

Delete `web-1`:

```bash
kubectl delete pod web-1
```

Check the pods again:

```bash
kubectl get pods -l app=web
```

**Expected:** a **new** pod called **`web-1`** again (same name, not a random one).

Read the page from the new `web-1`:

```bash
kubectl exec web-1 -- cat /usr/share/nginx/html/index.html
```

**Expected:** `I am web-1` ✅. The new pod found PVC `www-web-1` **by its name** and got the **same disk** back.

---

## Step 6: Headless DNS: find each pod

Start a temporary pod with DNS tools and look up the headless Service:

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-headless
```

**Expected:** **3 addresses**, one for each pod (compare with `kubectl get pods -l app=web -o wide`). A normal Service would return one ClusterIP.

Look up one pod by its own DNS name:

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-0.web-headless
```

**Expected:** **only `web-0`'s IP** ✅. This is how database pods find their peers.

---

## Step 7: Scale down: reverse order, PVCs stay

In **terminal 2**, watch the pods:

```bash
kubectl get pods -l app=web -w
```

In **terminal 1**, scale down to 1 pod:

```bash
kubectl scale statefulset web --replicas=1
```

**Expected (terminal 2):** `web-2` is deleted **first**, then `web-1` (reverse order). `web-0` stays.

Check the PVCs:

```bash
kubectl get pvc
```

**Expected:** **all 3 PVCs are still there** ✅. StatefulSets never delete data when scaling down; scale back up and `web-1`, `web-2` get their old disks.

---

## Step 8: Install the metrics server

Install the metrics server (HPA requirement 2):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

After about a minute, check that it works:

```bash
kubectl top nodes
```

**Expected:** CPU and memory for each node. If you see `Metrics API not available`, wait another minute.

---

## Step 9: Deployment with requests, limits and probes

Create a Deployment with a CPU-heavy test app (HPA requirements 1 and 3) and its Service:

```bash
vim hpa-app.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example   # does heavy CPU work on every request
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m                        # HPA % is calculated from this
            limits:
              cpu: 500m
          startupProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache
  ports:
    - port: 80
```

Create the Deployment and Service:

```bash
kubectl apply -f hpa-app.yaml
```

Check the pod's current CPU use:

```bash
kubectl top pods -l app=php-apache
```

**Expected:** 1 pod using very little CPU (for example `1m`).

---

## Step 10: Create the HPA

Create the HPA (1 to 5 pods, target 75% average CPU):

```bash
vim hpa.yaml
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:                # what to scale
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 75   # add pods when average CPU > 75% of requests
```

Create it:

```bash
kubectl apply -f hpa.yaml
```

Check the HPA:

```bash
kubectl get hpa
```

**Expected:** `TARGETS cpu: 0%/75%` (or `<unknown>` for the first minute), `REPLICAS 1`.

---

## Step 11: Generate load and watch it scale

In **terminal 2**, watch the HPA:

```bash
kubectl get hpa php-apache -w
```

In **terminal 1**, start a pod that calls the app non-stop:

```bash
kubectl run -i --tty load-generator --rm --image=busybox:1.36 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"
```

**Expected (terminal 2):** within 1–2 minutes `TARGETS` goes far above 75% (for example `250%/75%`), and `REPLICAS` grows `1 → 4 → 5` ✅.

> In RoboShop the same test hits the catalogue service in the `roboshop` namespace: `kubectl run -i --tty load-generator --rm --image=busybox:1.36 --restart=Never -n roboshop -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://catalogue:8080/health; done"`.

Stop the load in terminal 1 with **Ctrl+C**.

**Expected (terminal 2):** CPU drops to `0%`, and after about **5 minutes** the replicas go back down to `1`.

See why the HPA scaled:

```bash
kubectl describe hpa php-apache | tail -8
```

**Expected:** events like `New size: 4; reason: cpu resource utilization (percentage of request) above target`.

---

## Step 12: Install k9s

Install k9s:

```bash
curl -sS https://webinstall.dev/k9s | bash
```

Load the new PATH in this terminal:

```bash
source ~/.config/envman/PATH.env
```

Open the dashboard:

```bash
k9s
```

**Expected:** a live list of pods. Type `:hpa` to see the HPA, `:pods` to go back, `:q` to quit.

---

## Step 13: Clean up

Delete the HPA, the test app and the StatefulSet with its Service:

```bash
kubectl delete -f hpa.yaml -f hpa-app.yaml -f statefulset.yaml
```

The StatefulSet's PVCs are **not** deleted automatically. Delete them (this also deletes their EBS disks, `Delete` policy):

```bash
kubectl delete pvc www-web-0 www-web-1 www-web-2
```

Delete the StorageClass:

```bash
kubectl delete -f sc.yaml
```

If you're done for the day, delete the cluster:

```bash
eksctl delete cluster --config-file=eksctl.yaml
```

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `web-0` stuck `Pending`, PVC `Pending` | No StorageClass `ebs-gp3`, or EBS CSI driver missing | `kubectl get sc`; do Step 2 / Day 55 Steps 2–3 |
| Only `web-0` exists, `web-1` never starts | `web-0` isn't Ready (StatefulSet waits in order) | `kubectl describe pod web-0` |
| `nslookup web-0.web-headless` fails | `serviceName` doesn't match the headless Service name | Make `serviceName` = the Service `metadata.name` |
| Old data comes back after recreating the StatefulSet | PVCs were kept on purpose | Delete the PVCs if you want fresh disks |
| HPA `TARGETS <unknown>/75%` | No metrics server, or no CPU `requests` on the container | Install the metrics server; add `resources.requests.cpu` |
| `kubectl top`: `Metrics API not available` | Metrics server still starting | Wait 1–2 min; `kubectl get pods -n kube-system -l k8s-app=metrics-server` |
| HPA scaled but new pods `Pending` | Nodes are full | Add nodes (node group size, Cluster Autoscaler / Karpenter) |
| Replicas don't go down right away | 5-minute scale-down stabilization window | Wait; it's on purpose |
| `k9s: command not found` | PATH not reloaded | `source ~/.config/envman/PATH.env` or open a new terminal |

## What I learned

| Topic | One line |
|---|---|
| DB storage | Each DB copy has its own disk and replicates to peers; a shared disk means locking and waiting |
| StatefulSet | Fixed names `-0 -1 -2`, own PVC per pod, ordered start and reverse-order stop, no ReplicaSet |
| PVC name | `<volumeClaimTemplate>-<pod>`, e.g. `www-web-1`; how a restarted pod finds its disk |
| Headless Service | `clusterIP: None`; DNS returns pod IPs; `web-0.web-headless` per pod |
| Deployment vs StatefulSet | Stateless, random names, ReplicaSet vs stateful, fixed identity, disk per pod |
| Vertical vs horizontal | Bigger server (downtime) vs more pods (no downtime) |
| HPA | Average CPU vs target → `ceil(pods × current ÷ target)` |
| HPA needs | Requests/limits, metrics server, probes |
| k9s | Terminal dashboard for the cluster |

```
 StatefulSet web ─► web-0 → web-1 → web-2      (ordered)
                     │       │       │
                www-web-0 www-web-1 www-web-2  (own EBS disk each)
 web-headless (clusterIP: None) ─► web-0.web-headless, web-1.web-headless …

 metrics server ─► HPA (avg CPU > 75%) ─► Deployment 1 → 5 pods ─► load gone ─► back to 1
```

---

## Interview questions

### Other Questions

1. **Deployment vs StatefulSet?**
   Deployment is for stateless apps: random pod names, pods created in any order, shared or no storage, managed through a ReplicaSet. StatefulSet is for stateful apps: fixed names (`-0`, `-1`), its own PVC and disk per pod, a headless Service, ordered creation and reverse-order deletion, and no ReplicaSet.

2. **Why can't database replicas share one disk?**
   Every write would need a lock, so the other replicas would wait and the cluster would gain nothing. Each replica keeps its own disk and replicates changes to its peers.

3. **What is a headless Service? Why does a StatefulSet need one?**
   A Service with `clusterIP: None`. DNS returns the pods' real IPs and gives each pod a stable name like `mysql-0.mysql-headless`, so database peers can find and talk to each other directly.

4. **How does a restarted StatefulSet pod get its old data back?**
   The pod comes back with the same name, and its PVC is named `<template>-<pod>` (e.g. `data-mysql-0`), so it finds the same PVC and reattaches the same disk.

5. **In what order are StatefulSet pods created and deleted?**
   Created `0 → 1 → 2`, each waiting for the previous one to be Ready; deleted or scaled down in reverse, `2 → 1 → 0`.

6. **What happens to PVCs when you scale down or delete a StatefulSet?**
   They're kept by default, so data isn't lost. You delete them by hand when you really want the data gone.

7. **Does a StatefulSet create a ReplicaSet?**
   No. It manages its pods directly (it keeps its history in ControllerRevisions).

8. **Explain the pod name `web-5755c69f54-87zpl`.**
   `web` is the Deployment, `5755c69f54` is the pod-template-hash (the ReplicaSet / version), and `87zpl` is 5 random characters for that pod.

9. **Vertical vs horizontal scaling?**
   Vertical adds CPU/RAM to the same server and usually needs a restart (downtime). Horizontal adds more servers or pods with no downtime. Kubernetes does horizontal scaling with the HPA.

10. **How does the HPA decide how many pods to run?**
    It takes the average CPU of all pods as a percentage of their requests and calculates `ceil(current pods × current average ÷ target)`. For example 3 pods at 90% with a 75% target gives 4 pods.

11. **3 pods at 80%, 90% and 10% CPU, target 75%. Does the HPA scale?**
    No. The average is 60%, below 75%, so the replica count stays the same.

12. **What does the HPA need to work?**
    CPU (and memory) requests on the containers, the metrics server installed, and probes so new pods get traffic only when ready.

13. **Why does the HPA show `<unknown>` for CPU?**
    The metrics server isn't installed or running yet, or the containers have no CPU requests to calculate a percentage from.

14. **Why does scale-down take about 5 minutes?**
    The HPA's scale-down stabilization window waits to make sure the load really dropped, so pods aren't removed and added again over and over (flapping).

15. **The HPA added pods but they are Pending. Why?**
    The nodes have no free CPU/memory. The HPA only scales pods; a node autoscaler (Cluster Autoscaler or Karpenter) must add nodes.

16. **A headless Service has no IP. How does the backend reach the database?**
    It uses the pod's DNS name, e.g. `mysql-0.mysql-headless.default.svc.cluster.local`. DNS returns that pod's current IP and the backend connects to it directly. If the pod restarts, the IP changes but the name stays, and DNS updates.

17. **Is connecting directly to a pod IP unsafe compared to a ClusterIP?**
    No. A ClusterIP is a virtual IP that kube-proxy swaps for a pod IP, so traffic ends at a pod IP either way. Both are private. Security comes from private subnets, NetworkPolicy, security groups and DB authentication.

18. **Why can't a StatefulSet database just use a normal ClusterIP Service?**
    A ClusterIP sends each connection to a random pod, but writes must reach the primary (`mysql-0`) and replicas must find specific peers. Many setups use both: headless for writes and replication, ClusterIP for load-balanced reads.

19. **Why is it called a "headless" Service? Does it have no IP?**
    The ClusterIP is the Service's "head": one front-door IP with load balancing. A headless Service (`clusterIP: None`) has no such IP, so DNS returns the pods' own IPs instead. It still has a name, a selector and a list of ready pods.

20. **Why do we set `clusterIP: None` for a StatefulSet's Service?**
    With a ClusterIP, DNS returns one virtual IP and kube-proxy picks a random pod, but databases need exact pods: writes go to the primary, replicas copy from the primary, and cluster members need the full peer list. `None` skips the virtual IP and load balancing, so DNS returns the pod IPs and creates per-pod names like `mysql-0.mysql-headless`.
