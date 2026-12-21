# Day 55 - Persistent Storage: PV, PVC, StorageClass, EBS (Static & Dynamic) and EFS

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** Pods are temporary, so real data lives on a disk outside the cluster: **EBS** or **EFS**. Kubernetes admins aren't storage experts, so Kubernetes wraps storage in 3 objects: a **PV** (the disk), a **PVC** (a pod's request for a disk) and a **StorageClass** (which creates disks automatically). Today we connect an existing EBS disk (**static provisioning**), let Kubernetes create one (**dynamic provisioning**), and share one EFS file system between pods on different nodes.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | ConfigMaps and Secrets as volumes · the storage team · PV, PVC, StorageClass · static vs dynamic · access modes · reclaim policy · CSI drivers · namespace vs cluster access · Deployment vs StatefulSet | How pods get a real disk, and who does what |
| **Part 2: Lab** | Connect → IAM permission → EBS CSI driver → EBS static → EBS dynamic → EFS CSI driver → EFS static (shared by 2 pods) → clean up | Attach EBS and EFS storage to pods on EKS |

**Before this:** [Day 54: probes, ConfigMap files, volumes, DaemonSet](../day-54-probes-configmap-files-volumes-daemonset/README.md) (probes, emptyDir, hostPath and EBS vs EFS vs S3 are explained there).

## Table of Contents

**Part 1: Concepts**
1. [ConfigMaps and Secrets as volumes (keeping config outside the image)](#1-configmaps-and-secrets-as-volumes-keeping-config-outside-the-image)
2. [Who owns storage in a company](#2-who-owns-storage-in-a-company)
3. [PV, PVC and StorageClass](#3-pv-pvc-and-storageclass)
   - [3.1 StorageClass in detail](#31-storageclass-in-detail)
   - [3.2 PV is a record of the disk, not the disk](#32-pv-is-a-record-of-the-disk-not-the-disk)
   - [3.3 PVC size vs disk size (no slicing)](#33-pvc-size-vs-disk-size-no-slicing)
4. [Static vs dynamic provisioning](#4-static-vs-dynamic-provisioning)
   - [4.1 Static provisioning](#41-static-provisioning-you-create-the-disk-yourself)
   - [4.2 Dynamic provisioning](#42-dynamic-provisioning-kubernetes-creates-the-disk-for-you)
5. [Access modes](#5-access-modes)
   - [5.1 Can many pods share one EBS volume?](#51-can-many-pods-share-one-ebs-volume)
6. [Reclaim policy](#6-reclaim-policy)
7. [CSI drivers and IAM permission](#7-csi-drivers-and-iam-permission)
8. [EBS is tied to one AZ](#8-ebs-is-tied-to-one-az)
9. [Namespace-level vs cluster-level access](#9-namespace-level-vs-cluster-level-access)
10. [Deployment vs StatefulSet](#10-deployment-vs-statefulset)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Connect kubectl and find your nodes' AZs](#step-1-connect-kubectl-and-find-your-nodes-azs)
- [Step 2: Give the nodes EBS and EFS permissions](#step-2-give-the-nodes-ebs-and-efs-permissions)
- [Step 3: Install the EBS CSI driver](#step-3-install-the-ebs-csi-driver)
- [Step 4: EBS static provisioning](#step-4-ebs-static-provisioning)
- [Step 5: EBS dynamic provisioning](#step-5-ebs-dynamic-provisioning)
- [Step 6: Install the EFS CSI driver](#step-6-install-the-efs-csi-driver)
- [Step 7: Create the EFS file system](#step-7-create-the-efs-file-system)
- [Step 8: EFS static provisioning (shared by pods)](#step-8-efs-static-provisioning-shared-by-pods)
- [Step 9: Clean up](#step-9-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. ConfigMaps and Secrets as volumes (keeping config outside the image)

**What is a ConfigMap?** A Kubernetes object that stores an app's **normal (non-secret) settings** as key-value pairs or whole files: `DB_HOST`, `LOG_LEVEL`, a full `nginx.conf`.

**What is a Secret?** A Kubernetes object that stores **private data**: passwords, API keys, TLS certificates. It looks like a ConfigMap, but the values are base64-encoded, Kubernetes keeps it separate so access can be limited with RBAC, and mounted Secret files sit in **memory** on the node, not on disk.

| | ConfigMap | Secret |
|---|---|---|
| Holds | Normal settings | Passwords, keys, certificates |
| Example | `nginx.conf`, `LOG_LEVEL=info` | `DB_PASSWORD`, `tls.crt`, `tls.key` |
| Stored as | Plain text | base64 (encoded, **not** encrypted by default) |
| Who can read | Most of the team | Only people/apps allowed by RBAC |

**The idea, "we keep the app's settings outside the image"** (called **externalized configuration**, one of the 12-Factor App rules):

1. **The problem:** if we put files like `nginx.conf` or passwords **inside the Docker image**, every small change means **building a new image**. We'd also need a **different image for dev, test and prod**. And anyone who downloads the image can **see the passwords**.
2. **The solution:** we store the settings in Kubernetes instead:
   - normal settings (like `nginx.conf`) in a **ConfigMap**
   - private things (passwords, TLS certificates) in a **Secret**
3. **How the app gets them:** we attach the ConfigMap or Secret to the pod as a **volume** (`volumes`) and mount it into the container (`volumeMounts`). Kubernetes then puts them **inside the container as normal files**, for example at `/etc/nginx/nginx.conf`. The app just reads the file and doesn't know it came from Kubernetes.
4. **What we get:**
   - ✅ **One image for every environment**: only the ConfigMap changes between dev, test and prod.
   - ✅ **Change settings without rebuilding**: edit the ConfigMap and restart the pod.
   - ✅ **Passwords stay out of the image**: they're added only when the pod runs.

```
 Docker image (same everywhere)  +  ConfigMap / Secret (different per environment)
        nginx app                         nginx.conf, password, certificate
             └──────────── put together when the pod starts ────────────┘
                                   ▼
                  Running container reads /etc/nginx/nginx.conf
```

**Analogy:** the image is a **new phone**, the same model for everyone. The ConfigMap is your **settings** and the Secret is your **saved passwords**. You load them onto the phone when you start using it, so you don't buy a new phone to change a setting.

**Example: a Secret mounted as files** (each key becomes one file; the ConfigMap version for `nginx.conf` is in [Day 54, Step 5](../day-54-probes-configmap-files-volumes-daemonset/README.md#step-5-nginxconf-from-a-configmap)):

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: db-secret
          mountPath: /etc/secrets   # each key becomes a file, e.g. /etc/secrets/password
          readOnly: true
  volumes:
    - name: db-secret
      secret:
        secretName: db-secret
```

| | Environment variable | Volume (file) ✅ |
|---|---|---|
| Good for | Small values: `DB_HOST`, `LOG_LEVEL` | Whole files: `nginx.conf`, certificates, key files |
| Updates without a pod restart | ❌ No | ✅ Yes, within about a minute (not with `subPath`) |
| Can leak in logs / `env` output | ⚠️ Yes, easily | Less likely |

> **One-liner:** "Instead of putting config files and passwords inside the image, we keep them in a ConfigMap or Secret and mount them into the container as files. That way one image works everywhere, settings change without a rebuild, and passwords never sit inside the image."

## 2. Who owns storage in a company

**Definition:** In big companies a separate **storage team** owns all disks. Kubernetes admins **request** disks; they don't create them.

**The storage team's jobs:** daily backups · restores · disaster recovery · archival · data replication · securing the data.

**How you get a disk (static way):**

```
 You raise a ticket ──► team lead approves ──► storage team lead / manager approves
  (project code, app,        │                          │
   20 GB, us-east-1a, gp3)   ▼                          ▼
                       storage team creates the disk ──► gives you the volume ID (vol-091abe…)
                                                              │
                                                              ▼
                                         you create a PV for it in Kubernetes
```

| Ticket field | Example |
|---|---|
| Project code / app | roboshop / mysql |
| Size | 20 GB |
| AZ | us-east-1a (must match your nodes) |
| Type | gp3 |

> **One-liner:** In big companies the storage team creates and backs up disks; we raise a ticket, get a volume ID and connect it to Kubernetes with a PV.

## 3. PV, PVC and StorageClass

**Definition:** Kubernetes admins don't need to know storage technology, so Kubernetes **wraps** storage in 3 objects.

| Object | Simple meaning | Created by | Scope |
|---|---|---|---|
| **PersistentVolume (PV)** | Kubernetes' **record of the real disk** (it points to the disk by its volume ID) | Admin (static) or StorageClass (dynamic) | Cluster |
| **PersistentVolumeClaim (PVC)** | A **request**: "I need 20 Gi, ReadWriteOnce" | App team, in the app's YAML | Namespace |
| **StorageClass** | A **recipe** that **creates the disk and its PV automatically** | Admin, once | Cluster |

- The **pod never talks to the disk**. It uses a **PVC**, the PVC is **bound** to a PV, and the PV points to the real disk.
- A PV and PVC bind one-to-one.

**Analogy (family wallet):**

```
 Static:   Son/Daughter ──► Mother ──► Father ──► Wallet
             (Pod)          (PVC)       (PV)      (Disk)

 Dynamic:  Son/Daughter ──► Mother ──► UPI wallet (pays on demand)
             (Pod)          (PVC)      (StorageClass creates disk + PV)
```

The child (pod) never touches the money (disk) directly; it asks the mother (PVC), who gets it from the father (PV), who holds the wallet (disk). With **dynamic** provisioning, the mother just pays by UPI: the StorageClass creates the money (disk) when it's needed.

> **One-liner:** The pod uses a PVC, the PVC binds to a PV, and the PV represents the real disk; a StorageClass creates the disk and PV automatically.

### 3.1 StorageClass in detail

**Definition:** A **StorageClass** is a Kubernetes object that describes a **type of storage** (for example "EBS gp3 disks") and **creates the disk automatically** when a pod asks for storage through a PVC. In simple words, it's a **recipe for making disks**.

- Without a StorageClass, someone must **create the disk and the PV by hand** for every app (static provisioning, the ticket to the storage team).
- With a StorageClass, the app team only writes a **PVC** that names it, and the **disk and PV are created automatically** (dynamic provisioning).
- One cluster can have **several StorageClasses**, for example `ebs-gp3` (normal), `ebs-io2` (very fast, for databases) and `efs` (shared).

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com              # WHO creates the disk (the EBS CSI driver)
parameters:
  type: gp3                               # WHAT kind of disk
reclaimPolicy: Delete                     # what happens to the disk when the PVC is deleted
volumeBindingMode: WaitForFirstConsumer   # WHEN to create it (after the pod is placed, in its AZ)
allowVolumeExpansion: true                # can the disk be made bigger later
```

| Field | Simple meaning |
|---|---|
| `provisioner` | **Who** makes the disk: the EBS or EFS CSI driver |
| `parameters` | **What kind** of disk: gp3, io2, encrypted… |
| `reclaimPolicy` | Delete or keep the disk when the PVC is deleted |
| `volumeBindingMode` | **When** to make the disk (`WaitForFirstConsumer` = in the pod's AZ) |
| `allowVolumeExpansion` | Can the disk be grown later |

```
 App team writes PVC: "10Gi, storageClassName: ebs-gp3"
            │
            ▼
 StorageClass ebs-gp3 (the recipe)
            │ tells the EBS CSI driver
            ▼
 AWS creates a 10 GB gp3 EBS disk ──► Kubernetes creates a PV ──► PV binds to the PVC ──► Pod uses it ✅
```

**Analogy:** a StorageClass is like a **food delivery app menu**. The menu item ("medium pizza, thin crust") is the StorageClass, placing an order is the PVC, and the kitchen makes the pizza (disk + PV) on demand. No need to call the kitchen staff each time (no ticket to the storage team).

| | Without a StorageClass (static) | With a StorageClass (dynamic) ✅ |
|---|---|---|
| Who creates the disk | Storage team / admin, by hand | Created automatically |
| Who creates the PV | Admin, by hand | Created automatically |
| Time | Hours or days (ticket, approvals) | Seconds |
| Used in production | Rarely | **Most clusters** |

> **One-liner:** A StorageClass is a recipe for storage: it names the provisioner (the EBS CSI driver), the disk type (gp3) and the reclaim policy, and when a PVC asks for it, Kubernetes creates the disk and PV automatically (dynamic provisioning).

### 3.2 PV is a record of the disk, not the disk

**Definition:** The **EBS volume** in AWS is the real, physical disk. The **PV** is a Kubernetes object that **represents** it: it holds the disk's ID (`volumeHandle`), size and AZ, so the cluster knows the disk exists.

```
 AWS (real world)              KUBERNETES (cluster's view)
 ────────────────              ───────────────────────────
 EBS disk vol-0abc… ◄──points──  PV  (volumeHandle: vol-0abc…)
   (physical disk)                ▲
                                  │ binds
                                 PVC ◄── Pod
```

**Analogy:** the EBS disk is a **house**; the PV is its **property card** in the city records (address, size, location). The card is not the house.

| You delete… | The real EBS disk… |
|---|---|
| A PV with `Retain` | **Stays** in AWS with its data (only the record is gone) |
| A PVC whose PV has `Delete` | Is **deleted** by the driver too |
| The EBS disk directly in AWS | Is gone; the PV still exists but mounts fail |

> **One-liner:** A PV is the Kubernetes object that represents real storage such as an EBS volume; it points to the disk through `volumeHandle`.

### 3.3 PVC size vs disk size (no slicing)

**Question:** I have a 30 GB EBS disk and a PVC asks for 10Gi. Does the PV give only 10Gi of it?

**No.** Kubernetes **never cuts a disk into pieces**.

- A PVC binds to **one whole PV** (1:1). It picks a PV whose size is **at least** what it asks for (10Gi ≤ 30Gi ✅).
- The pod gets the **full 30 GB**, because the whole disk is formatted and mounted. The `10Gi` in the PVC is only used to **find a matching PV**.
- The other 20 GB **can't be given to another PVC**. That PV is taken, so the space is wasted.

```
 PVC asks 10Gi ──binds──► PV (30Gi) ──► EBS 30 GB
                                         ████████████████████  pod sees all 30 GB
                                         no other PVC can use the rest
```

| Case | Result |
|---|---|
| Static: PVC 10Gi, PV 30Gi | Binds; pod gets **30 GB**; 20 GB "wasted" |
| Static: PVC 40Gi, PV 30Gi | **No bind**, PVC stays `Pending` (PV too small) |
| Dynamic: PVC 10Gi | Driver creates **exactly 10 GB**, no waste ✅ |

> **One-liner:** One PVC binds to one whole PV; the PVC size is a minimum used for matching, not a slice. Dynamic provisioning creates a disk of exactly the size asked, so nothing is wasted.

## 4. Static vs dynamic provisioning

**Provisioning** = getting a disk ready for a pod to use. Kubernetes can do it in two ways: **static** (you create the disk yourself) or **dynamic** (Kubernetes creates it for you).

### 4.1 Static provisioning: you create the disk yourself

**Definition:** The admin creates the real disk and the PV **by hand, before** anyone asks for storage. The PVC then binds to that ready PV.

- **You** create the EBS volume in AWS and copy its volume ID (`vol-0abc…`).
- **You** write a **PV** with that ID (`volumeHandle`) and the disk's AZ (`nodeAffinity`).
- **You** write a **PVC** that asks for it. Kubernetes binds them, and the pod uses the PVC.

```
 YOU                            KUBERNETES
 ───                            ──────────
 1. Create EBS disk in AWS ──┐
 2. Write PV (vol-0abc…) ────┼──►  PV exists, Available
 3. Write PVC  ──────────────┘      PVC ──binds──► PV
 4. Write Pod (uses PVC)            Pod ──mounts──► disk
```

### 4.2 Dynamic provisioning: Kubernetes creates the disk for you

**Definition:** You write only a **StorageClass** and a **PVC**. When the PVC asks for storage, the **EBS CSI driver** creates the real EBS disk **and** the PV on its own.

- **StorageClass** = the recipe: which driver (`ebs.csi.aws.com`) and which disk type (`gp3`).
- **PVC** = the order: "I need 10Gi, use StorageClass `ebs-gp3`."
- **Pod** uses the PVC. The driver calls AWS, creates the disk, creates the PV, binds it and attaches the disk to the node.

```
 YOU                       KUBERNETES + EBS CSI DRIVER
 ───                       ───────────────────────────
 1. Write StorageClass ──►  recipe saved
 2. Write PVC (10Gi) ────►  PVC = Pending (waits for a pod)
 3. Write Pod (uses PVC) ►  Scheduler puts pod on a node in us-east-1a
                            Driver ──► AWS: "create 10Gi gp3 in us-east-1a"
                            AWS creates vol-0xyz…
                            Driver creates the PV (pvc-…) automatically
                            PVC ──binds──► PV ──attach──► node
                            Pod Running, disk mounted ✅
```

**Why does the PVC wait for the pod?** The StorageClass has `volumeBindingMode: WaitForFirstConsumer`. EBS works in **one AZ only**, so the driver waits until it knows which node (and AZ) the pod runs on, then creates the disk **in that AZ**. Without it, the disk could be made in `us-east-1a` while the pod lands in `us-east-1b`, and the pod would never start.

### 4.3 Analogy: a hotel

- **Static:** the hotel builds 10 rooms in advance. Guests pick from what exists. No fitting room means the guest waits.
- **Dynamic:** the guest says "I need a room for 2," and the hotel builds exactly that room on the spot, in the building where the guest is.

### 4.4 Static vs dynamic

| | Static | Dynamic ✅ |
|---|---|---|
| Who creates the EBS disk | Storage team / admin, **first**, by hand | EBS CSI driver, automatically |
| Who creates the PV | Admin, by hand (YAML with `volumeHandle`) | Driver, automatically (`pvc-…`) |
| What you write | PV + PVC + Pod | StorageClass + PVC + Pod |
| Disk AZ | You must match it (`nodeAffinity`) | Picked for you (`WaitForFirstConsumer`) |
| Speed | Slow (ticket, approvals) | Instant, self-service |
| Used for | Reusing an existing disk with data, strict companies | New apps, **most production clusters** |

```
 STATIC:   disk (vol-…) ─► PV (by hand) ◄─binds─ PVC ◄─ Pod
 DYNAMIC:  StorageClass ─creates─► disk + PV ◄─binds─ PVC ◄─ Pod
```

> **One-liner:** In static provisioning, an admin creates the disk and the PV by hand and the PVC binds to it. In dynamic provisioning, we create only a StorageClass and a PVC, and the CSI driver creates the disk and PV automatically when a pod needs it. In production we mostly use dynamic with `WaitForFirstConsumer`, so the EBS disk is created in the same AZ as the pod.

## 5. Access modes

**Definition:** The **access mode** says **how many nodes/pods** can use a volume at once, and whether they can write.

| Access mode | Short | Meaning | EBS | EFS |
|---|---|---|---|---|
| **ReadWriteOnce** | RWO | Read-write by **one node** at a time (several pods **on that node** can share it) | ✅ | ✅ |
| **ReadOnlyMany** | ROX | **Many nodes**, read only | ❌ | ✅ |
| **ReadWriteMany** | RWX | **Many nodes** read and write at the same time | ❌ | ✅ |
| **ReadWriteOncePod** | RWOP | Only **one pod** in the whole cluster can read-write | ✅ | ❌ |

> **One-liner:** EBS supports ReadWriteOnce (one node at a time); for ReadWriteMany across nodes we use EFS.

### 5.1 Can many pods share one EBS volume?

**Short answer:** Yes, but **only pods on the same node**. EBS attaches to a **node**, not to a pod.

- **Pods on the node the disk is attached to:** they can all mount the same PVC ✅.
- **When you scale up:** the scheduler places new pods by free CPU and memory, **not** by where the disk is. Pods that land on another node get stuck in `ContainerCreating` with a **Multi-Attach error** ❌.
- **Another node in a different AZ:** the disk can never attach there (EBS = one AZ).

```
   Node A (us-east-1a)              Node B (us-east-1b)
 ┌─────────────────────┐         ┌─────────────────────┐
 │ Pod 1 ✅  Pod 2 ✅  │         │ Pod 4 ❌  Pod 5 ❌  │
 │ Pod 3 ✅            │         │ Multi-Attach error  │
 │       EBS           │         │                     │
 └─────────────────────┘         └─────────────────────┘
```

⚠️ Even on one node, many pods writing the **same files** at once can corrupt data (for example, a database).

| Need | Use |
|---|---|
| Many pods on many nodes share files | **EFS** (RWX) |
| Each pod needs its own disk (databases) | **StatefulSet** (one EBS per pod) |
| App doesn't need a disk | No volume; store data in a DB or S3 |

> **One-liner:** ReadWriteOnce means one node, not one pod. Pods on that node can share the EBS volume, but scaled pods on other nodes fail with Multi-Attach, so for shared storage we use EFS and for databases a StatefulSet.

## 6. Reclaim policy

**Definition:** The **reclaim policy** says what happens to the **disk and its data when the PVC is deleted**.

| Policy | Data | Disk | Use |
|---|---|---|---|
| **Retain** ✅ | **Kept** | Kept; the PV becomes `Released` and an admin cleans it up | Production databases, static PVs |
| **Delete** | Deleted | **Disk deleted too** | Default for dynamic StorageClasses; dev/test |
| **Recycle** ⚠️ | Wiped (`rm -rf`) | Kept for reuse | **Deprecated**; don't use |

> **One-liner:** Retain keeps the disk and data after the PVC is deleted, Delete removes the disk too, and Recycle (wipe and reuse) is deprecated.

## 7. CSI drivers and IAM permission

**Definition:** A **CSI (Container Storage Interface) driver** is a plugin that lets Kubernetes **create, attach and mount** a storage system's disks. AWS has an **EBS CSI driver** and an **EFS CSI driver**.

Before any pod can use EBS or EFS, **two things** are needed:

| # | What | Why |
|---|---|---|
| 1 | **IAM permission**: `AmazonEBSCSIDriverPolicy` / `AmazonEFSCSIDriverPolicy` | The driver calls AWS to create, attach, read and write volumes |
| 2 | **Install the CSI driver** in the cluster | Kubernetes itself doesn't know how to talk to EBS or EFS |

For **EFS** also: **open port 2049 (NFS)** on the EFS security group so the nodes can connect.

| | Lab (today) | Production ✅ |
|---|---|---|
| Install | `kubectl apply -k` / `kubectl kustomize` from GitHub | **EKS add-on** (`aws-ebs-csi-driver`, `aws-efs-csi-driver`) |
| IAM | Policy attached to the **node role** (every pod on the node gets it) | **Pod Identity / IRSA**: only the driver's ServiceAccount gets it |

> **One-liner:** The CSI driver lets Kubernetes create and mount EBS/EFS volumes; it needs the AWS IAM policy, and EFS also needs port 2049 open.

## 8. EBS is tied to one AZ

**Definition:** An EBS volume lives in **one AZ** and can attach only to a node **in the same AZ**.

- If the disk is in `us-east-1f`, the pod must run on a node in `us-east-1f`.
- Static PV: add a **`nodeAffinity`** on the zone label `topology.kubernetes.io/zone=us-east-1f`, so the scheduler places the pod there.
- Dynamic: use **`volumeBindingMode: WaitForFirstConsumer`**, so the disk is created **after** the pod is scheduled, in the **pod's** AZ.

```
 us-east-1b                      us-east-1f
 ┌───────────┐                   ┌───────────┐
 │ node-1    │  ✗ can't attach   │ node-2    │◄── EBS vol-… (us-east-1f) ✅
 └───────────┘                   └───────────┘
```

> **One-liner:** EBS is zonal, so the pod must run in the disk's AZ: nodeAffinity on static PVs, WaitForFirstConsumer on StorageClasses.

## 9. Namespace-level vs cluster-level access

**Definition:** Some Kubernetes objects belong to a **namespace**, others to the **whole cluster**, and teams get access to match.

| Level | Objects | Who manages them |
|---|---|---|
| **Cluster** | PV, StorageClass, nodes, namespaces | **EKS administrators**: full cluster access |
| **Namespace** | PVC, pods, Deployments, Services, Secrets | **App teams**: access only to their namespace |

So the **admin** creates StorageClasses and PVs, and the **app team** only writes PVCs in its namespace. (RBAC controls this; covered later.)

> **One-liner:** PVs and StorageClasses are cluster-level (admins), PVCs are namespace-level (app teams).

## 10. Deployment vs StatefulSet

| | Deployment | StatefulSet |
|---|---|---|
| For | **Stateless** apps (frontend, cart, catalogue) | **Stateful** apps (MySQL, MongoDB, Redis) |
| Pod names | Random (`web-5755c69f54-87zpl`) | Fixed, in order (`mysql-0`, `mysql-1`) |
| Storage | Usually none, or one shared PVC | **Each pod gets its own PVC and disk** (`volumeClaimTemplates`) |

StatefulSet in detail comes in the next class.

> **One-liner:** Deployments are for stateless apps; StatefulSets give each pod a fixed name and its own disk, for databases.

---

# Part 2: Lab

## Lab setup

| Item | Value |
|---|---|
| Cluster | EKS `roboshop-dev` in `us-east-1` (created with `eksctl`, Day 51) |
| Where | Workstation EC2 with `kubectl`, `eksctl`, AWS CLI |
| Drivers | EBS CSI `release-1.70`, EFS CSI `release-3.6` |

---

## Step 1: Connect kubectl and find your nodes' AZs

Write the cluster's login details into `~/.kube/config`:

```bash
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
```

Show each node with its AZ:

```bash
kubectl get nodes -L topology.kubernetes.io/zone
```

**Expected:** a `ZONE` column, for example nodes in `us-east-1b` and `us-east-1f`. **Pick one of these AZs** for the EBS disk in Step 4.

---

## Step 2: Give the nodes EBS and EFS permissions

Find the IAM role used by the worker nodes:

```bash
aws eks describe-nodegroup --cluster-name roboshop-dev --nodegroup-name spot-nodes \
  --query nodegroup.nodeRole --output text
```

**Expected:** an ARN like `arn:aws:iam::<ACCOUNT_ID>:role/eksctl-roboshop-dev-nodegroup-…-NodeInstanceRole-…`. Save the part after `role/` in a variable:

```bash
NODE_ROLE=<role-name-from-above>
```

Attach the EBS CSI policy to the node role:

```bash
aws iam attach-role-policy --role-name $NODE_ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
```

Attach the EFS CSI policy to the node role:

```bash
aws iam attach-role-policy --role-name $NODE_ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEFSCSIDriverPolicy
```

**Expected:** no output means success. You can also do this in the console: IAM → Roles → the node role → Add permissions.

---

## Step 3: Install the EBS CSI driver

Install the driver from its GitHub release:

```bash
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.70"
```

Check that the driver pods are running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

**Expected:** 2 `ebs-csi-controller` pods and one `ebs-csi-node` pod per node (a DaemonSet), all `Running` ✅.

---

## Step 4: EBS static provisioning

In my case the "storage team" is me, so I create the disk myself. In a company you'd raise a ticket and get the volume ID back.

Create a 20 GB gp3 disk in one of your nodes' AZs (from Step 1):

```bash
aws ec2 create-volume --availability-zone us-east-1f --size 20 --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=ebs-static}]' \
  --query VolumeId --output text
```

**Expected:** a volume ID like `vol-091abe7fc11f02de2`. Copy it.

Create the PV, PVC and a pod that uses it:

```bash
vim ebs-static.yaml
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ebs-static
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""                 # static: no StorageClass
  csi:
    driver: ebs.csi.aws.com
    volumeHandle: vol-091abe7fc11f02de2  # your volume ID
    fsType: ext4
  nodeAffinity:                        # the disk is only in this AZ
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values:
                - us-east-1f
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-static
spec:
  storageClassName: ""
  volumeName: ebs-static               # bind to exactly this PV
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: ebs-static-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: ebs-static
```

| Part | Meaning |
|---|---|
| `volumeHandle` | The real EBS disk |
| `nodeAffinity` zone | Forces the pod onto a node in the disk's AZ |
| `Retain` | Deleting the PVC keeps the disk and data |
| `volumeName` in the PVC | Binds the PVC to this exact PV |

Create the PV, PVC and pod:

```bash
kubectl apply -f ebs-static.yaml
```

Check that the PVC is bound to the PV:

```bash
kubectl get pv,pvc
```

**Expected:** both `STATUS Bound` ✅.

Check which node the pod landed on:

```bash
kubectl get pod ebs-static-pod -o wide
```

**Expected:** `Running`, on the node in `us-east-1f`.

Write a page onto the EBS disk:

```bash
kubectl exec ebs-static-pod -- sh -c 'echo "Hello from EBS" > /usr/share/nginx/html/index.html'
```

Delete the pod:

```bash
kubectl delete pod ebs-static-pod
```

Create it again:

```bash
kubectl apply -f ebs-static.yaml
```

Read the page from the new pod:

```bash
kubectl exec ebs-static-pod -- cat /usr/share/nginx/html/index.html
```

**Expected:** `Hello from EBS` ✅. The pod was new, but the **data survived on the EBS disk**.

---

## Step 5: EBS dynamic provisioning

Create a StorageClass, a PVC and a pod; the disk and PV are created for you (how it works: [section 4.2](#42-dynamic-provisioning-kubernetes-creates-the-disk-for-you)).

Open a new file for the three objects:

```bash
vim ebs-dynamic.yaml
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com           # the EBS CSI driver creates the disks
parameters:
  type: gp3
reclaimPolicy: Delete                  # delete the disk when the PVC is deleted
volumeBindingMode: WaitForFirstConsumer  # create the disk in the pod's AZ
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-dynamic
spec:
  storageClassName: ebs-gp3
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: ebs-dynamic-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: ebs-dynamic
```

| Part | Meaning |
|---|---|
| `provisioner` | Which driver creates the disks |
| `type: gp3` | EBS volume type |
| `WaitForFirstConsumer` | Wait for the pod to be scheduled, then create the disk in **its** AZ |
| `allowVolumeExpansion` | You can grow the PVC later |

Create the StorageClass, PVC and pod:

```bash
kubectl apply -f ebs-dynamic.yaml
```

Watch the PVC go from `Pending` to `Bound`:

```bash
kubectl get pvc ebs-dynamic -w
```

**Expected:** `Pending` for a few seconds (waiting for the pod), then `Bound` ✅. Press Ctrl+C.

See the PV that the StorageClass created:

```bash
kubectl get pv
```

**Expected:** a new PV named `pvc-…`, 10Gi, `RECLAIM POLICY Delete`, `STORAGECLASS ebs-gp3`.

Get the EBS volume ID behind that PV and save it:

```bash
VOL=$(kubectl get pv $(kubectl get pvc ebs-dynamic -o jsonpath='{.spec.volumeName}') -o jsonpath='{.spec.csi.volumeHandle}')
```

See the real disk in AWS:

```bash
aws ec2 describe-volumes --volume-ids $VOL \
  --query 'Volumes[].[VolumeId,AvailabilityZone,Size,VolumeType]' --output table
```

**Expected:** a 10 GB gp3 volume in the same AZ as the pod. Nobody raised a ticket ✅.

---

## Step 6: Install the EFS CSI driver

Download the driver's YAML into a file:

```bash
kubectl kustomize "github.com/kubernetes-sigs/aws-efs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-3.6" > public-ecr-driver.yaml
```

Install the driver:

```bash
kubectl apply -f public-ecr-driver.yaml
```

Check that the driver pods are running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-efs-csi-driver
```

**Expected:** `efs-csi-controller` pods and one `efs-csi-node` pod per node, all `Running` ✅.

---

## Step 7: Create the EFS file system

Get the cluster's VPC ID and save it in a variable:

```bash
VPC_ID=$(aws eks describe-cluster --name roboshop-dev --query cluster.resourcesVpcConfig.vpcId --output text)
```

Get the VPC's CIDR range and save it:

```bash
VPC_CIDR=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID --query 'Vpcs[0].CidrBlock' --output text)
```

Create a security group for EFS:

```bash
EFS_SG=$(aws ec2 create-security-group --group-name efs-sg --description "EFS NFS from EKS nodes" \
  --vpc-id $VPC_ID --query GroupId --output text)
```

Allow NFS (port 2049) from inside the VPC:

```bash
aws ec2 authorize-security-group-ingress --group-id $EFS_SG --protocol tcp --port 2049 --cidr $VPC_CIDR
```

Now create the file system in the console (easiest way to add mount targets):

1. **EFS → Create file system → Customize**.
2. Name: `roboshop-efs`. Next.
3. **Network:** VPC = the `eksctl-roboshop-dev-cluster` VPC. For **every AZ** where you have nodes, pick that AZ's subnet and replace the default security group with **`efs-sg`**.
4. Next → Next → **Create**.

**Expected:** a file system ID like `fs-0c7652fb364e86dc8`; wait until the mount targets show **Available**.

> Create **one EFS file system per project**, not one per app.

---

## Step 8: EFS static provisioning (shared by pods)

Create the PV, PVC and a Deployment with 2 pods that share the same EFS:

```bash
vim efs-static.yaml
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: efs-static
spec:
  capacity:
    storage: 5Gi                       # EFS has no size limit; required field only
  accessModes:
    - ReadWriteMany                    # many nodes read and write
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-0c7652fb364e86dc8  # your file system ID
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-static
spec:
  storageClassName: ""
  volumeName: efs-static
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: efs-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: efs-app
  template:
    metadata:
      labels:
        app: efs-app
    spec:
      containers:
        - name: writer
          image: busybox:1.36
          command: ["sh", "-c", "while true; do echo \"$(date) from $(hostname)\" >> /data/shared.log; sleep 5; done"]
          volumeMounts:
            - name: shared
              mountPath: /data
      volumes:
        - name: shared
          persistentVolumeClaim:
            claimName: efs-static
```

| Part | Meaning |
|---|---|
| `ReadWriteMany` | Both pods write at the same time, even on different nodes |
| `volumeHandle: fs-…` | The EFS file system |
| `writer` | Each pod adds a line with its own name every 5 seconds |

Create the PV, PVC and Deployment:

```bash
kubectl apply -f efs-static.yaml
```

Check that the 2 pods are on different nodes:

```bash
kubectl get pods -l app=efs-app -o wide
```

**Expected:** 2 pods `Running`, usually on different `NODE`s.

Save one pod's name in a variable:

```bash
POD=$(kubectl get pods -l app=efs-app -o jsonpath='{.items[0].metadata.name}')
```

Read the shared file from that one pod:

```bash
kubectl exec $POD -- tail -6 /data/shared.log
```

**Expected:** lines from **both** pod names ✅. Two pods on different nodes write to the same file on EFS, which EBS can't do.

---

## Step 9: Clean up

Delete the EFS app, PVC and PV:

```bash
kubectl delete -f efs-static.yaml
```

Delete the dynamic EBS pod, PVC and StorageClass (the disk is deleted automatically: `Delete` policy):

```bash
kubectl delete -f ebs-dynamic.yaml
```

Delete the static EBS pod, PVC and PV:

```bash
kubectl delete -f ebs-static.yaml
```

The static disk is **still there** (`Retain`). Delete it by hand:

```bash
aws ec2 delete-volume --volume-id vol-091abe7fc11f02de2
```

Delete the EFS file system in the console: **EFS → roboshop-efs → Delete**. Then delete the security group:

```bash
aws ec2 delete-security-group --group-id $EFS_SG
```

If you're done for the day, delete the cluster:

```bash
eksctl delete cluster --config-file=eksctl.yaml
```

> 💰 Delete the EBS volumes and EFS **before** deleting the cluster; they are not removed with it and keep costing money.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| PVC stays `Pending` (dynamic) | Normal with `WaitForFirstConsumer` until a pod uses it | Create the pod |
| PVC `Pending`: `no persistent volumes available` (static) | `storageClassName`, size or access mode don't match the PV | Make the PVC match the PV; set `storageClassName: ""` on both |
| Pod `Pending`: `volume node affinity conflict` | No node in the EBS disk's AZ | Use the AZ of an existing node, or add a node in that AZ |
| `UnauthorizedOperation` / `AccessDenied` in driver logs | IAM policy missing | Attach `AmazonEBSCSIDriverPolicy` / `AmazonEFSCSIDriverPolicy` to the node role |
| `FailedAttachVolume: … already attached` | EBS (RWO) still attached to another node | Wait for the old pod to finish, or use EFS for sharing |
| EFS pod stuck `ContainerCreating`: `mount.nfs: Connection timed out` | Port 2049 not open, or no mount target in that AZ | Add the 2049 inbound rule; add a mount target in every node AZ |
| Static disk still in AWS after cleanup | `Retain` policy | Delete it with `aws ec2 delete-volume` |
| `kubectl delete pvc` hangs | A pod still uses it (protection finalizer) | Delete the pod first |

## What I learned

| Topic | One line |
|---|---|
| ConfigMap / Secret as volume | Settings and passwords live outside the image and appear as files at runtime; one image for every environment |
| Storage team | Creates, backs up and secures disks; we raise a ticket |
| PV / PVC / StorageClass | Disk / request / recipe that auto-creates disk + PV |
| Static vs dynamic | Disk + PV by hand vs created on demand |
| Access modes | RWO (one node), ROX, RWX (many nodes, EFS), RWOP (one pod) |
| Reclaim policy | Retain keeps data, Delete removes the disk, Recycle deprecated |
| CSI driver | Needs IAM policy + install; EFS also needs port 2049 |
| EBS AZ | Pod must be in the disk's AZ: nodeAffinity / WaitForFirstConsumer |
| Access levels | PV, StorageClass = cluster (admins); PVC = namespace (app teams) |
| Deployment vs StatefulSet | Stateless vs stateful with a disk per pod |

```
 STATIC:   vol-… / fs-… ─► PV ◄─ PVC ◄─ Pod
 DYNAMIC:  StorageClass (ebs-gp3) ─creates─► EBS disk + PV ◄─ PVC ◄─ Pod
 EFS:      one fs-… ◄── pod on node-1 + pod on node-2 (ReadWriteMany)
```

---

## Interview questions

### Other Questions

1. **What are PV, PVC and StorageClass?**
   PV is the disk as Kubernetes sees it (cluster-level). PVC is a pod's request for storage (namespace-level). StorageClass is a recipe that creates the disk and PV automatically.

2. **Static vs dynamic provisioning?**
   Static: the disk and PV are created first by hand and the PVC binds to them. Dynamic: the PVC names a StorageClass, which creates the disk and PV on demand. Dynamic is the normal way.

3. **Explain the access modes.**
   ReadWriteOnce: one node read-write (pods on that node can share). ReadOnlyMany: many nodes read-only. ReadWriteMany: many nodes read-write (EFS). ReadWriteOncePod: one pod only.

4. **What reclaim policies exist?**
   Retain keeps the disk and data after the PVC is deleted. Delete removes the disk too (default for dynamic). Recycle wipes the data and reuses the volume, and is deprecated.

5. **Which reclaim policy for a production database? Why?**
   Retain, so deleting a PVC by mistake doesn't delete the data. The disk can be reattached or backed up first.

6. **Why does a pod with an EBS volume stay Pending with a node affinity conflict?**
   EBS lives in one AZ and attaches only to nodes in that AZ. If no node is in that AZ, the pod can't be scheduled.

7. **What does `volumeBindingMode: WaitForFirstConsumer` do?**
   It delays creating the disk until a pod using the PVC is scheduled, so the disk is created in the pod's AZ.

8. **What is a CSI driver? What does it need on EKS?**
   A plugin that lets Kubernetes create, attach and mount external storage. The EBS/EFS driver needs its IAM policy (via Pod Identity/IRSA in production) and must be installed, best as an EKS add-on.

9. **EBS or EFS for pods on different nodes that share files?**
   EFS: it supports ReadWriteMany across nodes and AZs. EBS is ReadWriteOnce and one AZ.

10. **What extra step does EFS need?**
    Mount targets in every AZ with nodes, and the EFS security group must allow inbound NFS port 2049 from the nodes.

11. **Who creates PVs and who creates PVCs?**
    Cluster admins create StorageClasses and static PVs (cluster-level). App teams create PVCs in their own namespace.

12. **You deleted a PVC with a Retain PV. What happens?**
    The PV becomes `Released` and the disk and data stay. An admin must clean the PV's claim reference or create a new PV for the disk to reuse it.

13. **Deployment vs StatefulSet?**
    Deployment for stateless apps with random pod names. StatefulSet for stateful apps: fixed pod names (`mysql-0`) and a separate PVC and disk for each pod.

14. **How do you mount a Secret as a file?**
    Add a `secret` volume with `secretName` in the pod and a `volumeMount` in the container; each key becomes a file under the mount path.

15. **What are ConfigMaps and Secrets, and why mount them as volumes?**
    A ConfigMap stores normal settings and a Secret stores passwords and certificates. Mounting them as volumes puts them inside the container as files at runtime, so one image works in every environment, config changes don't need a rebuild, and passwords never sit inside the image.

16. **What is a StorageClass? What fields does it have?**
    A recipe for creating storage automatically. `provisioner` says which driver makes the disk (ebs.csi.aws.com), `parameters` the disk type (gp3), `reclaimPolicy` whether the disk is deleted with the PVC, `volumeBindingMode` when it's created (WaitForFirstConsumer = in the pod's AZ), and `allowVolumeExpansion` whether it can grow.

17. **Walk me through what happens when you apply a PVC with an EBS StorageClass.**
    The PVC stays `Pending` until a pod uses it (`WaitForFirstConsumer`). The scheduler places the pod on a node, the EBS CSI driver creates a gp3 disk in that node's AZ, creates a PV for it, binds the PVC to the PV and attaches the disk to the node. Then the kubelet mounts it into the pod.

18. **Two pods on one node use an EBS PVC. You scale to 5 pods. What happens?**
    Pods placed on the same node can mount it, because ReadWriteOnce means one node. Pods placed on other nodes stay in `ContainerCreating` with a Multi-Attach error. For shared files across nodes use EFS (RWX); for databases use a StatefulSet with one EBS volume per pod.

19. **Is a PV the disk itself?**
    No. The EBS volume is the real disk; the PV is the Kubernetes object that represents it and points to it with `volumeHandle`. Deleting a Retain PV leaves the disk and data in AWS.

20. **A PV is 30Gi and a PVC asks for 10Gi. What happens?**
    They bind (the PV is big enough) and the pod gets the whole 30 GB. A PV is never split, so the extra 20 GB can't be used by another PVC. Dynamic provisioning avoids this by creating exactly 10Gi.
