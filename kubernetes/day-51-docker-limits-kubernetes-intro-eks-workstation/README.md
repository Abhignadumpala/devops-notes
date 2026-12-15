# Day 51 - Docker's Limits, Why Kubernetes, EKS Workstation Setup, Spot Instances & Namespaces

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** Docker is great for **building** images and running them on **one server**. But one server can crash, and Docker alone has no autoscaling, no load balancing, no secrets store and no networking across many servers. **Kubernetes** solves all of that. Today we see why, then set up a **workstation** (Docker, `kubectl`, `eksctl`, AWS CLI), create our first **EKS cluster on Spot instances** with one YAML file, create a **namespace**, and delete everything.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Docker's limits · Kubernetes and what it adds · workstation · On-Demand vs Spot · objects, `apiVersion` · namespaces | Why we move from Docker to Kubernetes, and the first Kubernetes words |
| **Part 2: Lab** | Extend disk → install Docker, `eksctl`, `kubectl` → `aws configure` → create EKS with `eksctl` → namespace → delete | Build a real EKS cluster from a workstation |

**Before this:** [Docker notes (Day 47–50)](../../docker/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Docker's limits](#1-dockers-limits)
2. [Kubernetes: what it adds](#2-kubernetes-what-it-adds)
3. [Docker + Kubernetes together](#3-docker--kubernetes-together)
4. [The workstation](#4-the-workstation)
5. [On-Demand vs Spot instances](#5-on-demand-vs-spot-instances)
6. [Objects (resources) and apiVersion](#6-objects-resources-and-apiversion)
7. [Namespaces](#7-namespaces)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Extend the disk](#step-1-extend-the-disk)
- [Step 2: Install Docker](#step-2-install-docker)
- [Step 3: Install eksctl](#step-3-install-eksctl)
- [Step 4: Install kubectl](#step-4-install-kubectl)
- [Step 5: Configure AWS credentials](#step-5-configure-aws-credentials)
- [Step 6: Write the cluster file](#step-6-write-the-cluster-file)
- [Step 7: Create the EKS cluster](#step-7-create-the-eks-cluster)
- [Step 8: Check the nodes](#step-8-check-the-nodes)
- [Step 9: Create a namespace](#step-9-create-a-namespace)
- [Step 10: Delete the cluster](#step-10-delete-the-cluster)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Docker's limits

![Docker on one host vs Kubernetes cluster](images/01-docker-vs-kubernetes.svg)

**Definition:** Docker runs containers on **one server (host)**. It builds and runs images very well, but it doesn't manage **many servers** together. So when the app grows, or the server dies, Docker alone can't help.

| # | Problem with Docker alone | What it means |
|---|---|---|
| 1 | **Single host** | If that server crashes, every container on it is down |
| 2 | **No orchestrator** | With many servers, someone must decide which container runs where. Docker doesn't |
| 3 | **No secrets management** | Passwords end up in env vars or files |
| 4 | **No autoscaling** | Traffic doubles, but the number of containers stays the same |
| 5 | **Poor networking across hosts** | Containers on server A can't easily reach containers on server B |
| 6 | **Volumes aren't safe** | Data lives on that one server's disk; server gone = data gone |
| 7 | **No load balancing** | Nothing spreads traffic over many copies of the app |

**Orchestrator** = a tool that manages containers across many servers: where to run them, restarting them, scaling them. **Docker Swarm** is Docker's own orchestrator, but almost all real projects use **Kubernetes**.

**Real-life analogy:** Docker is one good cook in one kitchen. If the cook is sick, no food. A restaurant chain needs a **manager** who has many kitchens, moves work when a kitchen closes, and hires more cooks on busy days. That manager is Kubernetes.

> **One-liner:** Docker runs containers on one host; it has no self-healing, autoscaling, load balancing, secrets or cross-host networking, so we need an orchestrator like Kubernetes.

## 2. Kubernetes: what it adds

**Definition:** **Kubernetes (K8s)** is an open-source **container orchestrator**. It joins many servers into one **cluster** and runs your containers on them, keeping them healthy, scaled and reachable. Google built it; today the **CNCF** (Cloud Native Computing Foundation) maintains it.

| Docker problem | Kubernetes answer |
|---|---|
| Single host crashes | **Self-healing:** a crashed container is restarted; if a whole node dies, its containers move to another node |
| No orchestrator | Kubernetes **is** the orchestrator |
| No secrets | **Secrets** object |
| No autoscaling | **Autoscaling** of pods (and nodes) |
| Poor networking | Built-in **cluster networking**: every pod can reach every other pod |
| No load balancing | **Services** spread traffic over all copies |
| Risky deploys | **Rolling update**, **blue-green**, **canary** deployments |

It also has a **big ecosystem**: Helm (package manager), Argo CD (GitOps), service mesh (Istio) and more.

**Node** = one server in the cluster. **Pod** = the smallest thing Kubernetes runs; it wraps one (or more) containers.

> **One-liner:** Kubernetes turns many servers into one cluster and gives self-healing, autoscaling, load balancing, secrets, networking and safe deployments.

## 3. Docker + Kubernetes together

**Definition:** Kubernetes doesn't replace Docker in our workflow. We still use **Docker to build images**, and **Kubernetes to run them** at scale.

```
 Dockerfile ──docker build──► image ──docker push──► registry (ECR / Docker Hub)
                                                         │
                                           Kubernetes pulls and runs it
                                                         ▼
                                           ┌────── EKS cluster ──────┐
                                           │ node 1   node 2   node 3 │
                                           │  pod      pod      pod   │
                                           └─────────────────────────┘
```

> **One-liner:** Docker builds the image; Kubernetes runs it.

## 4. The workstation

**Definition:** A **workstation** is one small EC2 server we use as our **control point**. We install all the tools there and run every command from it, so our laptop stays clean and the same setup works for anyone.

| Tool | Why we need it |
|---|---|
| **Docker** | Build and push images |
| **AWS CLI** + `aws configure` | Give the tools AWS access (access key) |
| **eksctl** | Create and delete an EKS cluster from one YAML file |
| **kubectl** | Talk to the cluster: create and see Kubernetes objects |

**EKS (Elastic Kubernetes Service)** = Kubernetes managed by AWS. AWS runs the **control plane** (the brain of the cluster) for us; we only run the worker nodes. That's why Kubernetes on a cloud feels like a **PaaS**: we get a ready platform and just deploy apps on it.

```
 laptop ──ssh──► workstation (EC2)
                 docker · aws · eksctl · kubectl
                        │
                        │ eksctl create cluster  /  kubectl apply
                        ▼
                 ┌──────── AWS ────────┐
                 │ EKS control plane   │  (AWS runs this)
                 │ node  node  node    │  (EC2, Spot)
                 └─────────────────────┘
```

> **One-liner:** A workstation is one EC2 server with Docker, AWS CLI, eksctl and kubectl, from where we create and manage the cluster.

## 5. On-Demand vs Spot instances

![On-Demand vs Spot](images/02-on-demand-vs-spot.svg)

**Definition:** **On-Demand** instances are normal EC2 servers: you pay the full price per second and AWS never takes them back. **Spot** instances use AWS's **spare capacity**: the same servers at a **70–90% discount**, but AWS can take them back with a **2-minute warning** when it needs the capacity.

- Example: an AWS host has 100 GB RAM and 50 CPUs. Customers use 80 GB and 40 CPUs. The spare 20 GB and 10 CPUs are sold cheap as **Spot**.
- When On-Demand customers need that capacity back, AWS sends a 2-minute notice and stops your Spot server.
- Kubernetes self-heals, so it moves the pods to other nodes. That's why Spot is a good fit for Kubernetes nodes.

**Real-life analogy:** a standby airline ticket. Very cheap, but if a full-price passenger shows up, you lose your seat.

| | On-Demand | Spot |
|---|---|---|
| Price | Full price | **70–90% cheaper** ✅ |
| Can AWS take it back? | No ✅ | Yes, with a **2-minute** notice ❌ |
| This lab | | ✅ Cheap practice cluster |
| Production | Databases, critical apps | Stateless apps, batch jobs, dev/test clusters |

`t3.medium` (2 CPU, 4 GB RAM) is the **smallest practical size** for an EKS node; smaller nodes run out of memory just running the system pods.

> **One-liner:** Spot instances are AWS's spare capacity at up to 90% off, but AWS can reclaim them with 2 minutes' notice; Kubernetes reschedules the pods, so Spot works well for nodes.

## 6. Objects (resources) and apiVersion

**Definition:** Everything you create in Kubernetes (a namespace, a pod, a service) is called an **object** or **resource**. You describe each one in a YAML file, and Kubernetes makes it real. Resources are grouped into **API groups** and **versioned** (`v1`, `v1beta1`), so Kubernetes can improve them without breaking old files.

Every Kubernetes YAML has the same 4 parts:

```yaml
apiVersion: v1        # group/version (core group has no name, so just v1)
kind: Namespace       # what type of object
metadata:
  name: roboshop      # its name (and labels)
spec:                 # what you want (the desired state); Namespace has none
```

| `apiVersion` | Group | Example kinds |
|---|---|---|
| `v1` | core (no name) | `Namespace`, `Pod`, `Service`, `Secret` |
| `apps/v1` | `apps` | `Deployment`, `StatefulSet` |
| `batch/v1` | `batch` | `Job`, `CronJob` |

> **One-liner:** Everything in Kubernetes is an object, written as YAML with apiVersion (group/version), kind, metadata and spec.

## 7. Namespaces

**Definition:** A **namespace** is an isolated project space inside one cluster. Each project or team creates its resources in its own namespace, so names don't clash and access and limits can be set per project. Example: the `roboshop` namespace holds only RoboShop's pods and services.

- Every cluster has a `default` namespace; objects go there if you don't name one.
- `kube-system` holds Kubernetes' own pods (DNS, networking).
- Two namespaces can each have a pod called `catalogue` without a clash.

**Real-life analogy:** folders on one laptop. One disk, but `projects/roboshop` and `projects/expense` keep files apart.

```
 ┌──────────────── EKS cluster ────────────────┐
 │  default     kube-system     roboshop       │
 │  (unused)    (K8s itself)    catalogue pod  │
 │                              mongodb pod    │
 └─────────────────────────────────────────────┘
```

> **One-liner:** A namespace is an isolated project space in a cluster; resources go in `default` unless you choose one.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Workstation** | 1 EC2 instance, **RHEL 9** family, `t3.micro`, **50 GB** disk |
| **Security group** | Inbound **22** from your IP |
| **AWS access** | An IAM user with an access key that can create EKS, EC2, VPC, IAM and CloudFormation resources (admin for a practice account) |
| **Region** | `us-east-1` in my case; use your own |
| **Cost** | EKS control plane **$0.10/hour** + Spot nodes. Delete the cluster the same day |

Log in to the workstation:

```bash
ssh ec2-user@<workstation-public-ip>
```

---

## Step 1: Extend the disk

My RHEL image uses **LVM**: the 50 GB disk is there, but `/var` (where Docker keeps images) is small. We grow it by 30 GB. If `lsblk` shows no `RootVG`, your image has no LVM, so skip this step.

See the disk, its partitions and the LVM volumes:

```bash
lsblk
```

**Expected:** disk `nvme0n1` is 50G, partition `nvme0n1p4` holds `RootVG-…` volumes.

Grow partition 4 to fill the whole disk:

```bash
sudo growpart /dev/nvme0n1 4
```

Add 30 GB to the `/var` volume and resize its filesystem at the same time:

```bash
sudo lvextend -r -L +30G /dev/mapper/RootVG-varVol
```

| Part | Meaning |
|---|---|
| `-L +30G` | Add 30 GB to the volume |
| `-r` | Also resize the filesystem, so a separate `xfs_growfs /var` isn't needed |

Check the new size of `/var`:

```bash
df -hT /var
```

**Expected:** `/var` is about 30 GB bigger ✅.

---

## Step 2: Install Docker

Install Docker and run it without `sudo` exactly as in [Day 47 Steps 1–2](../../docker/day-47-docker-intro-images-containers-dockerfile/README.md#step-1-install-docker) (`dnf-plugins-core` → Docker repo → `docker-ce` → `systemctl enable --now docker` → `usermod -aG docker ec2-user`). Log out and back in, then check:

```bash
docker version
```

**Expected:** both **Client** and **Server** sections ✅.

---

## Step 3: Install eksctl

Save your CPU type in the name eksctl uses (`amd64` or `arm64`):

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/' | sed 's/aarch64/arm64/')
```

Build the platform name, like `Linux_amd64`:

```bash
PLATFORM=$(uname -s)_$ARCH
```

Download the latest eksctl release:

```bash
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
```

Unpack it into `/tmp` and delete the archive:

```bash
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
```

Install it into `/usr/local/bin` so every user can run it:

```bash
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl
```

Check it works:

```bash
eksctl version
```

---

## Step 4: Install kubectl

Download kubectl from AWS (pick the version matching your cluster; 1.36 here):

```bash
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.36.2/2026-07-05/bin/linux/amd64/kubectl
```

Make it executable:

```bash
chmod +x ./kubectl
```

Move it into the PATH:

```bash
sudo mv kubectl /usr/local/bin/kubectl
```

Check it works:

```bash
kubectl version --client
```

> kubectl should be within **one minor version** of the cluster (1.35–1.37 for a 1.36 cluster).

---

## Step 5: Configure AWS credentials

Give the AWS CLI your access key. Run it as **`ec2-user`, not root**: the keys are saved in `~/.aws/` of the user who runs it, and eksctl and kubectl read them from the same user's home.

```bash
aws configure
```

**Enter:** access key ID, secret access key, region `us-east-1`, output `json`.

Check who you are logged in as:

```bash
aws sts get-caller-identity
```

**Expected:** your account ID and IAM user ARN ✅.

---

## Step 6: Write the cluster file

Create the eksctl config file:

```bash
vim eksctl.yaml
```

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: roboshop
  region: us-east-1
  version: "1.36"

managedNodeGroups:
  - name: spot-nodes
    instanceTypes: ["t3.medium", "t3a.medium"]
    spot: true
    desiredCapacity: 3
    minSize: 1
    maxSize: 3
```

| Line | Meaning |
|---|---|
| `metadata.name` / `region` / `version` | Cluster name, AWS region, Kubernetes version |
| `managedNodeGroups` | Worker nodes that AWS creates and updates for us |
| `instanceTypes` | Two similar types, so AWS has more Spot capacity to pick from |
| `spot: true` | Use Spot instances (70–90% cheaper) |
| `desiredCapacity: 3` | Start with 3 nodes |

---

## Step 7: Create the EKS cluster

Create the cluster from the file:

```bash
eksctl create cluster --config-file=eksctl.yaml
```

**What it does:** eksctl creates CloudFormation stacks for the VPC, subnets, IAM roles, the EKS control plane and the node group. When done, it writes `~/.kube/config`, so kubectl can reach the cluster.

**Expected:** after about **15 minutes**, `EKS cluster "roboshop" in "us-east-1" region is ready` ✅.

---

## Step 8: Check the nodes

See how many nodes the cluster has:

```bash
kubectl get nodes
```

**Expected:** 3 nodes, `STATUS` `Ready` ✅.

Show whether each node is Spot or On-Demand:

```bash
kubectl get nodes -L eks.amazonaws.com/capacityType
```

**Expected:** `CAPACITYTYPE` column shows `SPOT` ✅.

---

## Step 9: Create a namespace

List the namespaces that already exist:

```bash
kubectl get namespaces
```

**Expected:** `default`, `kube-system`, `kube-public`, `kube-node-lease`.

Create a YAML file for our namespace:

```bash
vim namespace.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: roboshop
```

Send the file to the cluster:

```bash
kubectl apply -f namespace.yaml
```

**Expected:** `namespace/roboshop created`.

Check the new namespace is there:

```bash
kubectl get namespaces
```

**Expected:** `roboshop` `Active` ✅.

---

## Step 10: Delete the cluster

Delete the cluster and everything eksctl created (nodes, VPC, roles):

```bash
eksctl delete cluster --config-file=eksctl.yaml
```

**Expected:** after about 10 minutes, all CloudFormation stacks are gone. Check the **CloudFormation** and **EC2** consoles to be sure, then stop or terminate the workstation.

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `growpart: NOCHANGE: partition 4 is size …` | The disk is already full size (EBS wasn't made bigger) | Launch with a 50 GB disk, or grow the EBS volume first |
| `Unable to locate credentials` | `aws configure` was run as root, not `ec2-user` | Run `aws configure` again as `ec2-user` |
| `kubectl: the server has asked for the client to provide credentials` | kubeconfig is for a different user or cluster | `aws eks update-kubeconfig --name roboshop --region us-east-1` |
| `couldn't get current server API group list … connection refused` | No cluster yet, or `~/.kube/config` missing | Wait for `eksctl create` to finish |
| `eksctl create` fails, stack `ROLLBACK_COMPLETE` | Missing IAM permissions, or a service limit | Read the CloudFormation **Events** tab; delete the stack and retry |
| Nodes `NotReady` / pods `Pending` with `t3.micro` | Node too small for system pods | Use `t3.medium` or bigger |

## What I learned

| Topic | One line |
|---|---|
| Docker limits | One host, no orchestrator, no autoscaling, no LB, no secrets, weak networking and volumes |
| Kubernetes | Orchestrator from Google, now CNCF: self-healing, autoscaling, LB, secrets, rollouts |
| Together | Docker builds images; Kubernetes runs them |
| Workstation | EC2 with Docker, AWS CLI, eksctl, kubectl; `aws configure` as the normal user |
| Spot | 70–90% cheaper, 2-minute reclaim notice; fine for K8s nodes |
| Objects | Everything is an object: `apiVersion`, `kind`, `metadata`, `spec` |
| Namespace | Isolated project space; `default` if you don't choose |

```
 workstation ──eksctl create cluster──► EKS (Spot nodes)
      │
      └──kubectl apply -f namespace.yaml──► namespace/roboshop
      │
      └──eksctl delete cluster──► all gone, no bill
```

---

## Interview questions

### Other Questions

1. **What are the limitations of Docker? Why do we need Kubernetes?**
   Docker runs containers on one host, so a host crash takes everything down. It has no orchestrator for many hosts, no autoscaling, no load balancing, no secrets store, weak networking across hosts and volumes tied to one server. Kubernetes adds self-healing, autoscaling, load balancing, secrets, cluster networking and rolling/canary deployments.

2. **Does Kubernetes replace Docker?**
   No. We use Docker (or any OCI tool) to build and push images, and Kubernetes to run them across a cluster.

3. **What is self-healing in Kubernetes?**
   If a container crashes, Kubernetes restarts it. If a whole node dies, Kubernetes runs its pods on other nodes, so the app keeps the number of copies we asked for.

4. **What is EKS?**
   AWS's managed Kubernetes. AWS runs and patches the control plane; we run the worker nodes (or let AWS manage them as managed node groups).

5. **What is the difference between On-Demand and Spot instances?**
   On-Demand is full price and never taken back. Spot is spare AWS capacity at 70–90% off, but AWS can reclaim it with a 2-minute notice. Kubernetes reschedules pods, so Spot is good for stateless workloads and dev clusters.

6. **What is a namespace?**
   An isolated space inside a cluster for one project or team. Names only need to be unique inside a namespace, and access and quotas can be set per namespace. Objects go to `default` if no namespace is given.

7. **What does `apiVersion` mean in a Kubernetes YAML?**
   It is `group/version` of the resource, like `apps/v1` for a Deployment. Core resources (Pod, Service, Namespace) have no group, so they use just `v1`.

8. **Why run `aws configure` as the normal user, not root?**
   Credentials are saved in the home folder of whoever runs it (`~/.aws/`). If root saves them, `ec2-user` running eksctl and kubectl has no credentials.
