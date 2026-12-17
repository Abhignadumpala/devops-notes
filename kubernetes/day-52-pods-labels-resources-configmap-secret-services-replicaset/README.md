# Day 52 - Pods, Labels & Annotations, Resource Limits, ConfigMaps & Secrets, Services, ReplicaSet

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** A **Pod** is the smallest thing Kubernetes runs. Today we create pods (one container and two containers), tag them with **labels** and **annotations**, cap their CPU and memory with **requests and limits**, give them settings from a **ConfigMap** and passwords from a **Secret**, reach them through a **Service** (ClusterIP, NodePort, LoadBalancer), and keep 3 copies alive with a **ReplicaSet**.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | Pod · multi-container pod · labels · annotations · requests & limits · ConfigMap · Secret · Service types · ReplicaSet | The basic Kubernetes objects every app uses |
| **Part 2: Lab** | Connect to EKS → pod → sidecar pod → labels → limits → ConfigMap → Secret → ClusterIP → NodePort → LoadBalancer → ReplicaSet → clean up | Create and test each object on a real EKS cluster |

**Before this:** [Day 51: Kubernetes intro, workstation and first EKS cluster](../day-51-docker-limits-kubernetes-intro-eks-workstation/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Pod](#1-pod)
2. [Multi-container pod (sidecar)](#2-multi-container-pod-sidecar)
3. [Labels](#3-labels)
4. [Annotations](#4-annotations)
5. [Resources: requests and limits](#5-resources-requests-and-limits)
6. [ConfigMap](#6-configmap)
7. [Secret (encoding vs encryption)](#7-secret-encoding-vs-encryption)
8. [Service](#8-service)
   - [8.1 How pod IPs get added to a Service (Endpoints)](#81-how-pod-ips-get-added-to-a-service-endpoints)
9. [ReplicaSet](#9-replicaset)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Connect kubectl to the cluster](#step-1-connect-kubectl-to-the-cluster)
- [Step 2: Create a pod](#step-2-create-a-pod)
- [Step 3: Create a multi-container pod](#step-3-create-a-multi-container-pod)
- [Step 4: Labels and annotations](#step-4-labels-and-annotations)
- [Step 5: Requests and limits](#step-5-requests-and-limits)
- [Step 6: ConfigMap](#step-6-configmap)
- [Step 7: Secret](#step-7-secret)
- [Step 8: ClusterIP service](#step-8-clusterip-service)
- [Step 9: NodePort service](#step-9-nodeport-service)
- [Step 10: LoadBalancer service](#step-10-loadbalancer-service)
- [Step 11: ReplicaSet](#step-11-replicaset)
- [Step 12: Clean up](#step-12-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Pod

**Definition:** A **Pod** is the **smallest unit you can deploy** in Kubernetes. Kubernetes never runs a container on its own; it always wraps it in a pod. A pod holds one container (most common) or a few containers that must live together, and it gets its own IP, like `192.168.12.40`.

- You write a pod in YAML: `kind: Pod`, a name, and the list of containers (name + image).
- Kubernetes picks a node and starts the pod there.
- Pods are **ephemeral** (short-lived): if a pod dies, the new one gets a **new IP**.

**Real-life analogy:** a container is a person; a pod is the flat they live in. The flat has one address (IP), and everyone inside shares the kitchen (storage).

```
 ┌──────── Pod: nginx ────────┐
 │  IP 192.168.12.40          │
 │  ┌──────────────────────┐  │
 │  │ container: nginx :80 │  │
 │  └──────────────────────┘  │
 └────────────────────────────┘
```

The smallest pod YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
```

| Docker | Kubernetes |
|---|---|
| `docker run nginx` → a container | `kubectl apply -f pod.yaml` → a pod with a container inside |
| Smallest unit: container | Smallest unit: **pod** |

> **One-liner:** A pod is the smallest deployable unit in Kubernetes: one or more containers that share one IP and the same storage.

## 2. Multi-container pod (sidecar)

![A Pod with two containers](images/01-pod-multi-container.svg)

**Definition:** A **multi-container pod** runs two or more containers in the same pod. They share the **same network** (one IP, they talk on `localhost`) and can share **storage** (volumes). The helper container next to the main app is called a **sidecar**.

- The main container runs the app (nginx).
- The sidecar does a side job: ships logs to external storage (ELK, CloudWatch), acts as a **proxy** (Istio's Envoy), or refreshes certificates.
- Both start and stop together and always run on the same node.

**Real-life analogy:** a shop owner (main app) and an assistant (sidecar) in the same shop. The assistant doesn't sell anything; they carry the daily sales book (logs) to the head office.

| Use case | Sidecar does |
|---|---|
| Logging | Reads the app's log files and pushes them to external log storage |
| Proxy / service mesh | Handles all traffic in and out of the app (Envoy) |
| Config / certs | Downloads new config or certificates for the app |

| One container per pod | Many containers per pod |
|---|---|
| ✅ The normal case: one app per pod | ✅ Only when containers **must** share network/storage |
| Scale each app on its own | ❌ Don't put frontend + database in one pod: they can't scale separately |

> **One-liner:** Containers in the same pod share one network (localhost) and volumes; we use that for sidecars like log shippers and proxies.

## 3. Labels

**Definition:** **Labels** are **key-value pairs** you put on any object (`app: nginx`, `env: dev`). They add metadata, and more importantly they are used as **selectors**: other objects find pods by their labels. For example, a Service sends traffic to every pod with `app: nginx`.

- You add them under `metadata.labels`.
- A Service, ReplicaSet or Deployment has a **selector** that matches labels.
- You can filter with kubectl: `kubectl get pods -l app=nginx`.

**Real-life analogy:** coloured stickers on boxes in a warehouse. "Send all boxes with a red sticker to truck 2." The truck doesn't care about box names, only stickers.

```
 Service (selector app=nginx)
        │ finds by label
   ┌────┴──────┬──────────────┐
 Pod app=nginx  Pod app=nginx  Pod app=redis  ← not selected
```

```yaml
metadata:
  name: nginx
  labels:
    app: nginx
    env: dev
    team: roboshop
```

> **One-liner:** Labels are key-value tags on objects; selectors use them to connect Services and ReplicaSets to their pods.

## 4. Annotations

**Definition:** **Annotations** are also **key-value metadata**, but they are **not used for selecting**. They hold extra information for **people and tools outside the pod's selection logic**: the Jenkins build URL, the Git commit, the owner's email, or settings that tools like the AWS Load Balancer Controller read.

- Values can be long and can have special characters (`/`, `:`, `@`, URLs).
- Kubernetes doesn't filter on them; `kubectl get -l` doesn't work with annotations.
- You see them with `kubectl describe`.

**Real-life analogy:** labels are the sticker on the box (used for sorting); annotations are the delivery note taped inside (read by people, not used for sorting).

```yaml
metadata:
  annotations:
    jenkins_url: "https://jenkins.example.com/job/nginx/42/"
    git_commit: "a1b2c3d"
    owner: "devops-team@example.com"
```

| | Labels | Annotations |
|---|---|---|
| Used as selectors | ✅ | ❌ |
| Special characters / long values | ❌ Limited (short, simple) | ✅ |
| Typical use | `app`, `env`, `tier` | build URL, commit ID, tool settings |

> **One-liner:** Labels identify and select objects; annotations store extra non-identifying info for people and external tools.

## 5. Resources: requests and limits

**Definition:** By default a pod can use as much CPU and memory as the node has. If one pod goes wrong (memory leak, infinite loop), it can eat the **whole node** and starve every other pod. **Requests** and **limits** fix this: a request is the **minimum** reserved for the container (soft limit), a limit is the **maximum** it may use (hard limit).

- **requests** = "I need at least this". The scheduler only places the pod on a node that has this much free.
- **limits** = "never more than this". Over the CPU limit → the container is slowed down (throttled). Over the memory limit → the container is killed (**OOMKilled**) and restarted.
- Units: CPU `100m` = 100 **millicores** = 0.1 CPU core. Memory `64Mi` = 64 mebibytes.

**Real-life analogy:** a hotel room. The request is the room you booked (always yours). The limit is the most the hotel lets you use, so one guest can't take the whole floor.

```yaml
resources:
  requests:      # soft: reserved, used for scheduling
    cpu: "100m"
    memory: "64Mi"
  limits:        # hard: never above this
    cpu: "200m"
    memory: "128Mi"
```

```
 Node: 2 CPU, 4 GiB
 ┌───────────────────────────────────────────┐
 │ pod A  request 100m ███  limit 200m ██████ │
 │ pod B  request 100m ███  limit 200m ██████ │
 │ no limits?  pod C ████████████████████████ │ ← eats the whole node ❌
 └───────────────────────────────────────────┘
```

| Without requests/limits | With requests/limits |
|---|---|
| ❌ One bad pod can use the whole node | ✅ Each pod capped |
| ❌ Scheduler can't plan; nodes get overloaded | ✅ Pods go to nodes with real free space |
| ❌ Other pods slow down or crash | ✅ Only the bad container is throttled or OOMKilled |

Rule: **request ≤ limit**.

> **One-liner:** Requests are the guaranteed minimum used for scheduling; limits are the hard maximum: CPU above it is throttled, memory above it is OOMKilled.

## 6. ConfigMap

**Definition:** A **ConfigMap** stores **non-confidential configuration** as key-value pairs (`DB_HOST=mongodb`, `LOG_LEVEL=info`) or as **whole files** (a full `nginx.conf`). Pods read it as **environment variables** or as **files** mounted in a folder. So the same image runs in dev and prod with different config.

- Config lives outside the image: change config without rebuilding the image.
- Use it for **non-secret** values only.
- Passwords and keys go in a **Secret** instead.

**Real-life analogy:** the same car (image) with a different settings card (ConfigMap) for each driver: seat position, radio station.

```
 ConfigMap app-config            Pod
 ┌──────────────────────┐       ┌────────────────────────┐
 │ DB_HOST: mongodb     │──env─►│ $DB_HOST = mongodb     │
 │ LOG_LEVEL: info      │       │ $LOG_LEVEL = info      │
 │ nginx.conf: |  ...   │─file─►│ /etc/nginx/nginx.conf  │
 └──────────────────────┘       └────────────────────────┘
```

| Type of config | Where it goes |
|---|---|
| Not confidential (hosts, ports, log level, `nginx.conf`) | **ConfigMap** |
| Confidential (passwords, API keys, tokens) | **Secret** |

> **One-liner:** A ConfigMap holds non-secret config as key-values or files and injects it into pods as env vars or mounted files, so images stay the same across environments.

## 7. Secret (encoding vs encryption)

**Definition:** A **Secret** stores **confidential data** (passwords, tokens, keys). It looks like a ConfigMap, but values are written in **base64**, Kubernetes keeps it separate so access can be restricted with RBAC, and pods read it as env vars or files.

- **Encoding** (base64) just changes the format. Anyone can **decode** it back with one command. It is **not security**.
- **Encryption** needs a **key**; without the key you can't read it (`roboshop123` → `fgdf743458…`).
- So a Kubernetes Secret is only **encoded** by default. In production, turn on **encryption at rest** (EKS with KMS) and/or keep secrets in **AWS Secrets Manager**.

**Real-life analogy:** encoding is writing a letter in another alphabet: anyone who knows the alphabet reads it. Encryption is locking the letter in a box: only the person with the key reads it.

```
 Encoding (base64)              Encryption
 roboshop123                    roboshop123
     │ base64                       │ + secret KEY
     ▼                              ▼
 cm9ib3Nob3AxMjM=               fgdf743458a9c...
     │ base64 -d (no key!)          │ only with the KEY
     ▼                              ▼
 roboshop123 ❌ anyone can read  roboshop123 ✅ protected
```

| | Encoding | Encryption |
|---|---|---|
| Needs a key | ❌ | ✅ |
| Anyone can reverse it | ✅ | ❌ |
| Purpose | Safe format for data | Keep data secret |
| Example | base64 in a Kubernetes Secret | KMS, AWS Secrets Manager |

> **One-liner:** Kubernetes Secrets are only base64-encoded, not encrypted; in production enable KMS encryption at rest or use an external store like AWS Secrets Manager.

## 8. Service

![Service types](images/02-service-types.svg)

**Definition:** A **Service** gives a group of pods **one fixed name and IP** and **load-balances** traffic across them. Pods are ephemeral, so their IPs change on every restart; other pods can't rely on a pod IP. They call the Service name instead (`http://nginx`), and the Service finds the current pods by **label**.

- Solves 2 problems: **pod-to-pod communication** and **load balancing**.
- To be reachable, a pod must be **attached to a Service** (its labels match the Service's selector).
- 3 main types, each builds on the one before:

| Type | Who can reach it | Example address |
|---|---|---|
| **ClusterIP** (default) | Only inside the cluster | `http://nginx` → `10.100.45.12:80` |
| **NodePort** | Outside, via any node's IP + a port 30000–32767 | `http://18.206.92.38:30007` |
| **LoadBalancer** | Internet, via a cloud load balancer | `http://a1b2c3….elb.amazonaws.com` |

How a LoadBalancer Service works on AWS:

```
 User ─► Classic LB ─► NodePort (30xxx on each node) ─► ClusterIP ─► Pod
```

**Real-life analogy:** a company's reception desk phone number. Employees (pods) change desks and extensions every day, but you always call reception (Service), and reception connects you to someone free.

| | Lab (today) | Production |
|---|---|---|
| Internal apps (catalogue, mongodb) | ClusterIP ✅ | ClusterIP ✅ |
| Open to users | NodePort / LoadBalancer | **Ingress + ALB** (one LB for many apps) ✅ |
| NodePort | Quick test ✅ | ❌ Only for debugging; opens ports on every node |

> **One-liner:** A Service gives pods a stable name and load-balances to them by label; ClusterIP is internal, NodePort opens a port on every node, LoadBalancer creates a cloud load balancer on top of NodePort.

### 8.1 How pod IPs get added to a Service (Endpoints)

**Definition:** **Endpoints** are the list of pod IPs that a Service sends traffic to. The **EndpointSlice controller** builds this list automatically. It picks every pod whose labels match the Service's selector and that is **Ready**.

- **Who does the work:** not the Service itself. A Service is only a saved rule (selector + ports). The **EndpointSlice controller** inside **kube-controller-manager** on the control plane does the matching.
- **How it knows:** it does not scan the cluster again and again. It **watches** the **kube-apiserver**, and the API server tells it right away when a pod is created, deleted, changes labels or becomes ready / not ready.
- **Where the IPs are kept:** in a **separate object** called **EndpointSlice** (older name: Endpoints), linked to the Service by the label `kubernetes.io/service-name=<service>`. The Service object itself has **no pod IPs**.

Step by step:

```
1. You create a Service with  selector: app=nginx
2. EndpointSlice controller asks the API server:
   "which pods have label app=nginx AND are Ready?"
3. It writes their IPs into an EndpointSlice (through the API server → saved in etcd)
4. kube-proxy on every worker node watches the API server, sees the EndpointSlice,
   and sets network rules (iptables)
5. Traffic to the Service IP → sent to one of those pod IPs
```

Where everything lives:

```
            CONTROL PLANE
 ┌──────────────────────────────────────┐
 │  etcd  ◄────►  kube-apiserver         │
 │ (database)       ▲       ▲            │
 │                  │ watch │            │
 │   kube-controller-manager             │
 │   (EndpointSlice controller)          │
 └──────────────────────────┼────────────┘
                            │ watch
             ┌──────────────┴──────────────┐
        WORKER NODE 1                 WORKER NODE 2
        kube-proxy (iptables)         kube-proxy (iptables)
```

How the Service and its IPs are linked:

```
Service "nginx"                  EndpointSlice "nginx-abc12"
 selector: app=nginx   ◄──────    label: kubernetes.io/service-name=nginx
 port: 80                         endpoints:
 clusterIP: 10.100.5.20             - 10.0.1.5  (ready) ✅
 (no pod IPs here)                  - 10.0.1.6  (ready) ✅

 Pod app=web 10.0.1.7  ❌ not added (label doesn't match)
 Pod app=nginx 10.0.1.8 but readiness failing ❌ not added (not Ready)
```

`kubectl describe svc nginx` reads **both** objects and shows them on one screen, so the endpoints look like part of the Service:

```
Name:        nginx
Selector:    app=nginx                    ← from the Service
Type:        ClusterIP                    ← from the Service
IP:          10.100.5.20                  ← from the Service
Port:        80/TCP                       ← from the Service
Endpoints:   10.0.1.5:80,10.0.1.6:80      ← read from the EndpointSlice
```

| Situation | What happens to the endpoints list |
|---|---|
| New pod with matching label becomes Ready | IP **added** within seconds |
| Pod deleted | IP **removed** |
| Label removed from a pod | IP **removed** (pod still runs) |
| Readiness probe fails | IP **removed** until it is Ready again |
| Service has **no selector** | No endpoints made; you fill them yourself |
| `Endpoints: <none>` | Selector doesn't match any pod, or the pods aren't Ready |

**Real-life analogy:** the reception desk (Service) has a staff list on the wall (EndpointSlice). The HR office (EndpointSlice controller) updates that list the moment someone joins, leaves or goes on break. The receptionist never searches the building; they just read the list.

> **One-liner:** A Service finds pods by label selector; the EndpointSlice controller in kube-controller-manager watches the API server and keeps the ready, matching pod IPs in a separate EndpointSlice object, and kube-proxy on each node routes Service traffic to those IPs.

## 9. ReplicaSet

![ReplicaSet](images/03-replicaset.svg)

**Definition:** A **ReplicaSet** keeps the **desired number of identical pods** running at all times. You say `replicas: 3`; if a pod is deleted or its node dies, the ReplicaSet creates a new one at once. It finds "its" pods by **label selector**.

- You give a **pod template** (the same pod YAML) + `replicas` + `selector`.
- Pod names: `<replicaset-name>-<5 random characters>`, like `frontend-469fp`.
- Count too low → creates pods. Count too high → deletes pods.

**Real-life analogy:** a manager told "always have 3 cashiers on the floor". One goes home sick, the manager calls in another right away.

| Plain Pod | ReplicaSet |
|---|---|
| ❌ Deleted = gone for good | ✅ Recreated automatically |
| ❌ One copy only | ✅ Many copies (scale up/down) |

In real projects we create a **Deployment**, which creates and manages the ReplicaSet for us and adds rolling updates.

> **One-liner:** A ReplicaSet keeps the desired number of pod replicas running by watching pods with its label selector and replacing any that disappear.

---

# Part 2: Lab

## Lab setup

| What | Details |
|---|---|
| **Workstation** | The EC2 workstation from [Day 51](../day-51-docker-limits-kubernetes-intro-eks-workstation/README.md#lab-setup) with `kubectl`, `eksctl` and AWS CLI |
| **Cluster** | An EKS cluster made with `eksctl` (Day 51 Steps 6–7). Mine is called `roboshop-dev` in `us-east-1` |
| **Namespace** | `default`, to keep the commands short |
| **Cost** | EKS **$0.10/hour** + Spot nodes + the Classic LB in Step 10. Clean up the same day |

If you deleted your cluster after Day 51, create it again with `eksctl create cluster --config-file=eksctl.yaml` (set `metadata.name: roboshop-dev`).

---

## Step 1: Connect kubectl to the cluster

`eksctl create` writes `~/.kube/config` for you. On a new workstation, or for a cluster someone else created, write it yourself.

Point kubectl at the `roboshop-dev` cluster:

```bash
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
```

**What it does:** adds the cluster's address and login method to `~/.kube/config` and makes it the current context.

**Expected:** `Added new context arn:aws:eks:us-east-1:…:cluster/roboshop-dev to /home/ec2-user/.kube/config`.

Check the nodes are there:

```bash
kubectl get nodes
```

**Expected:** your nodes with `STATUS` `Ready` ✅.

List the namespaces:

```bash
kubectl get namespace
```

**Expected:** `default`, `kube-system`, `kube-public`, `kube-node-lease` ✅.

---

## Step 2: Create a pod

Create the pod file:

```bash
vim pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
```

Create the pod:

```bash
kubectl apply -f pod.yaml
```

**Expected:** `pod/nginx created`.

See the pod, its IP and node:

```bash
kubectl get pods -o wide
```

**Expected:** `nginx` `1/1` `Running`, with an IP like `192.168.12.40` ✅.

Open a shell inside the container:

```bash
kubectl exec -it nginx -- bash
```

**What it does:** like `docker exec -it`. Type `exit` to leave.

---

## Step 3: Create a multi-container pod

The nginx container writes its logs to a shared volume; a `busybox` sidecar reads the same file.

Create the file:

```bash
vim multi-container.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-sidecar
spec:
  volumes:
  - name: logs
    emptyDir: {}
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  - name: log-reader
    image: busybox
    command: ["sh", "-c", "touch /logs/access.log; tail -f /logs/access.log"]
    volumeMounts:
    - name: logs
      mountPath: /logs
```

| Line | Meaning |
|---|---|
| `emptyDir: {}` | An empty folder that lives as long as the pod, shared by its containers |
| nginx `mountPath: /var/log/nginx` | nginx writes `access.log` into the shared folder |
| log-reader `mountPath: /logs` | Same folder, seen at `/logs` in the sidecar |
| `tail -f` | Keeps printing new log lines (a real sidecar would ship them out) |

Create the pod:

```bash
kubectl apply -f multi-container.yaml
```

Check both containers are running:

```bash
kubectl get pod nginx-sidecar
```

**Expected:** `READY` `2/2` ✅.

Call nginx from inside the **sidecar** on `localhost`, to prove they share one network:

```bash
kubectl exec nginx-sidecar -c log-reader -- wget -qO- localhost
```

**Expected:** the `Welcome to nginx!` HTML ✅. (`-c` picks the container.)

Read the sidecar's output, to prove they share storage:

```bash
kubectl logs nginx-sidecar -c log-reader
```

**Expected:** one access log line like `127.0.0.1 - - [...] "GET / HTTP/1.1" 200 …` ✅.

---

## Step 4: Labels and annotations

Add labels and annotations to the pod from Step 2:

```bash
vim pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: nginx
    env: dev
  annotations:
    jenkins_url: "https://jenkins.example.com/job/nginx/42/"
    owner: "devops-team@example.com"
spec:
  containers:
  - name: nginx
    image: nginx
```

Apply the change:

```bash
kubectl apply -f pod.yaml
```

**Expected:** `pod/nginx configured`.

Show the labels of every pod:

```bash
kubectl get pods --show-labels
```

Select only pods with the label `app=nginx`:

```bash
kubectl get pods -l app=nginx
```

**Expected:** only `nginx` is listed, not `nginx-sidecar` (it has no labels) ✅.

See the annotations:

```bash
kubectl describe pod nginx
```

**Expected:** an `Annotations:` line with `jenkins_url` and `owner` ✅.

---

## Step 5: Requests and limits

Create a pod with requests and limits:

```bash
vim resources.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-resources
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
      limits:
        cpu: "200m"
        memory: "128Mi"
```

Create the pod:

```bash
kubectl apply -f resources.yaml
```

Check the limits were applied:

```bash
kubectl describe pod nginx-resources
```

**Expected:** a `Limits:` block (cpu 200m, memory 128Mi), a `Requests:` block (cpu 100m, memory 64Mi), and `QoS Class: Burstable` ✅.

---

## Step 6: ConfigMap

Create the ConfigMap file:

```bash
vim configmap.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: mongodb
  LOG_LEVEL: info
```

Create the ConfigMap:

```bash
kubectl apply -f configmap.yaml
```

See what it holds:

```bash
kubectl describe configmap app-config
```

Create a pod that loads every key as an environment variable:

```bash
vim pod-configmap.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-config
spec:
  containers:
  - name: nginx
    image: nginx
    envFrom:
    - configMapRef:
        name: app-config
```

Create the pod:

```bash
kubectl apply -f pod-configmap.yaml
```

Print the variables inside the container:

```bash
kubectl exec nginx-config -- env
```

**Expected:** `DB_HOST=mongodb` and `LOG_LEVEL=info` in the list ✅.

---

## Step 7: Secret

Encode the password in base64:

```bash
echo -n 'roboshop123' | base64
```

**Expected:** `cm9ib3Nob3AxMjM=`. (`-n` stops `echo` adding a newline into the value.)

Create the Secret file:

```bash
vim secret.yaml
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_PASSWORD: cm9ib3Nob3AxMjM=
```

Create the Secret:

```bash
kubectl apply -f secret.yaml
```

Create a pod that reads it as an env variable:

```bash
vim pod-secret.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-secret
spec:
  containers:
  - name: nginx
    image: nginx
    envFrom:
    - secretRef:
        name: db-secret
```

Create the pod:

```bash
kubectl apply -f pod-secret.yaml
```

Check the pod sees the real (decoded) value:

```bash
kubectl exec nginx-secret -- env
```

**Expected:** `DB_PASSWORD=roboshop123` ✅.

Now see why base64 is not security. Read the stored value back from the cluster:

```bash
kubectl get secret db-secret -o jsonpath='{.data.DB_PASSWORD}'
```

Decode it, no key needed:

```bash
echo 'cm9ib3Nob3AxMjM=' | base64 -d
```

**Expected:** `roboshop123`. Anyone who can read the Secret can read the password, so limit access with RBAC and use encryption (KMS / Secrets Manager) in real projects.

---

## Step 8: ClusterIP service

Our `nginx` pod has the label `app: nginx` from Step 4. Create a Service that selects it:

```bash
vim service-clusterip.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

| Line | Meaning |
|---|---|
| `selector: app: nginx` | Send traffic to pods with this label |
| `port: 80` | Port of the Service |
| `targetPort: 80` | Port of the container |
| no `type:` | Means `ClusterIP` (the default) |

Create the Service:

```bash
kubectl apply -f service-clusterip.yaml
```

See its fixed cluster IP:

```bash
kubectl get svc nginx
```

**Expected:** `TYPE` `ClusterIP`, `CLUSTER-IP` like `10.100.45.12` ✅.

Check the Service found the pod:

```bash
kubectl get endpoints nginx
```

**Expected:** the pod IP with `:80`. If it says `<none>`, the selector doesn't match the pod's labels.

See the separate EndpointSlice object that really holds the pod IPs:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=nginx
```

**Expected:** one slice named like `nginx-abc12` with the pod IP ✅.

Compare with the pod's own IP and labels:

```bash
kubectl get pods -o wide --show-labels
```

**Expected:** the `nginx` pod IP is the same IP shown in the endpoints ✅.

Remove the `app` label from the pod (the `-` at the end means "remove"):

```bash
kubectl label pod nginx app-
```

Check the endpoints again:

```bash
kubectl get endpoints nginx
```

**Expected:** `<none>`. The pod is still running, but it left the Service because its label no longer matches.

Put the label back:

```bash
kubectl label pod nginx app=nginx
```

**Expected:** `kubectl get endpoints nginx` shows the pod IP again within seconds ✅.

Call the Service by its name from another pod (`nginx-sidecar` has `wget` in its sidecar):

```bash
kubectl exec nginx-sidecar -c log-reader -- wget -qO- http://nginx
```

**Expected:** the `Welcome to nginx!` HTML ✅. Pod-to-pod by name works.

---

## Step 9: NodePort service

Create a NodePort Service on port 30007:

```bash
vim service-nodeport.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30007
```

Create the Service:

```bash
kubectl apply -f service-nodeport.yaml
```

Get the nodes' public IPs:

```bash
kubectl get nodes -o wide
```

**Expected:** an `EXTERNAL-IP` column, like `18.206.92.38`.

Open the port: in the **EC2 console**, find the security group of the worker nodes (name like `eks-cluster-sg-roboshop-dev-…`) and add an inbound rule **Custom TCP 30007** from **My IP**.

Open in your browser:

```
http://<node-external-ip>:30007
```

**Expected:** the nginx welcome page ✅. Traffic goes node:30007 → Service → pod.

---

## Step 10: LoadBalancer service

Create a LoadBalancer Service:

```bash
vim service-lb.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

Create the Service:

```bash
kubectl apply -f service-lb.yaml
```

Watch until AWS gives it an address:

```bash
kubectl get svc nginx-lb -w
```

**Expected:** after 1–2 minutes `EXTERNAL-IP` changes from `<pending>` to `a1b2c3….us-east-1.elb.amazonaws.com`. Press `Ctrl+C`.

Open in your browser (wait 2–3 more minutes for DNS):

```
http://<external-ip-hostname>
```

**Expected:** the nginx welcome page ✅. In the EC2 console, **Load Balancers** shows a new Classic LB. Flow: Classic LB → NodePort → ClusterIP → pod.

---

## Step 11: ReplicaSet

Create a ReplicaSet with 3 nginx pods:

```bash
vim replicaset.yaml
```

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: nginx
        image: nginx
```

| Line | Meaning |
|---|---|
| `apiVersion: apps/v1` | ReplicaSet is in the `apps` group |
| `replicas: 3` | Always keep 3 pods |
| `selector.matchLabels` | Which pods belong to this ReplicaSet |
| `template` | The pod to create; its labels **must** match the selector |

Create the ReplicaSet:

```bash
kubectl apply -f replicaset.yaml
```

See the ReplicaSet and its pods:

```bash
kubectl get rs frontend
```

```bash
kubectl get pods -l app=frontend
```

**Expected:** `DESIRED 3 CURRENT 3 READY 3`, and pods named like `frontend-469fp` ✅.

Delete one pod (use one of your pod names):

```bash
kubectl delete pod frontend-469fp
```

List the pods again:

```bash
kubectl get pods -l app=frontend
```

**Expected:** still 3 pods; one is new with a few seconds `AGE` ✅. That's self-healing.

Scale to 5:

```bash
kubectl scale rs frontend --replicas=5
```

**Expected:** `kubectl get pods -l app=frontend` shows 5 pods ✅.

---

## Step 12: Clean up

Delete the LoadBalancer Service **first**, so AWS removes the Classic LB (otherwise it keeps billing and can block the cluster delete):

```bash
kubectl delete svc nginx-lb
```

Delete everything else we created:

```bash
kubectl delete -f replicaset.yaml -f service-nodeport.yaml -f service-clusterip.yaml -f pod-secret.yaml -f secret.yaml -f pod-configmap.yaml -f configmap.yaml -f resources.yaml -f multi-container.yaml -f pod.yaml
```

Check nothing is left except the built-in `kubernetes` service:

```bash
kubectl get all
```

Remove the **30007** inbound rule from the node security group. If you're done for the day, delete the cluster:

```bash
eksctl delete cluster --config-file=eksctl.yaml
```

---

# Wrap-up

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `error: You must be logged in to the server (Unauthorized)` | kubeconfig points to a cluster your IAM user has no access to | Use the same IAM user that created the cluster; run `aws eks update-kubeconfig` again |
| `No cluster found for name: roboshop-dev` | Wrong name or region | `aws eks list-clusters --region us-east-1` |
| Pod `Pending` | Not enough free CPU/memory for its **requests** | `kubectl describe pod <name>` → Events; lower requests or add nodes |
| Pod `OOMKilled` / restarting | Used more memory than its **limit** | Raise `limits.memory` or fix the memory leak |
| `CreateContainerConfigError` | The ConfigMap or Secret it uses doesn't exist | Create the ConfigMap/Secret first, then the pod |
| `kubectl get endpoints` shows `<none>` | Service selector doesn't match pod labels | Make labels and selector the same (`app: nginx`) |
| NodePort page doesn't open | Port 30007 not open in the node security group | Add inbound Custom TCP 30007 from your IP |
| LB `EXTERNAL-IP` stays `<pending>` | Subnets missing the `kubernetes.io/role/elb` tag (eksctl adds it) | Check public subnet tags; `kubectl describe svc nginx-lb` → Events |
| ReplicaSet error `selector does not match template labels` | `matchLabels` and `template.metadata.labels` differ | Make them the same |

## What I learned

| Topic | One line |
|---|---|
| Pod | Smallest deployable unit; one or more containers with one IP |
| Multi-container | Same network (localhost) and volumes; used for sidecars (logs, proxy) |
| Labels | Key-value tags used as selectors |
| Annotations | Key-value info for people and tools; not for selecting |
| Requests / limits | Minimum reserved (scheduling) / hard maximum (throttle CPU, OOMKill memory) |
| ConfigMap | Non-secret config as key-values or files |
| Secret | Confidential data, only base64-**encoded**, not encrypted |
| Service | Stable name + load balancing; ClusterIP → NodePort → LoadBalancer |
| ReplicaSet | Keeps N identical pods running; names `rs-name-xxxxx` |

```
 ConfigMap + Secret ──env──► Pods (labels app=nginx, requests/limits)
                                ▲            ▲
                     ReplicaSet │            │ selector app=nginx
                    keeps 3 alive            │
 User ─► LoadBalancer ─► NodePort ─► ClusterIP Service
```

---

## Interview questions

### Other Questions

1. **What is a pod? Why not run containers directly?**
   A pod is the smallest deployable unit in Kubernetes. It wraps one or more containers and gives them one IP and shared volumes, so Kubernetes can schedule, restart and network them as one unit.

2. **When would you run more than one container in a pod?**
   Only when containers must share network or storage, like a sidecar that ships logs, a proxy (Envoy) or a helper that refreshes config. Separate apps (frontend, database) go in separate pods so they scale on their own.

3. **How do containers in the same pod talk to each other?**
   Over `localhost`, because they share one network namespace (one IP). They can also share files through a volume like `emptyDir`.

4. **What is the difference between labels and annotations?**
   Labels are key-value tags used by selectors (Services, ReplicaSets) to find objects. Annotations are key-value metadata for people and tools (build URL, commit, controller settings) and can't be used to select.

5. **What are requests and limits? What happens when a container goes over its limit?**
   Requests are the guaranteed minimum CPU/memory and are used by the scheduler to place the pod. Limits are the hard maximum. Over the CPU limit the container is throttled; over the memory limit it is OOMKilled and restarted.

6. **What does `100m` CPU mean?**
   100 millicores = 0.1 of one CPU core.

7. **ConfigMap vs Secret?**
   Both hold config for pods as env vars or files. ConfigMap is for non-confidential values; Secret is for passwords and keys, stored base64-encoded and kept separate so access can be limited.

8. **Are Kubernetes Secrets encrypted?**
   Not by default. They are only base64-encoded, which anyone can decode. In production enable encryption at rest (EKS with KMS), restrict access with RBAC, or keep secrets in AWS Secrets Manager.

9. **What is the difference between encoding and encryption?**
   Encoding changes the format and can be reversed by anyone (base64). Encryption needs a key to read the data back.

10. **Why do we need a Service? Why not use the pod IP?**
    Pods are ephemeral and get a new IP when recreated. A Service gives a stable name/IP and load-balances across all pods that match its label selector.

11. **Explain ClusterIP, NodePort and LoadBalancer.**
    ClusterIP (default) is reachable only inside the cluster. NodePort opens a port (30000–32767) on every node for outside access. LoadBalancer creates a cloud load balancer that sends traffic to the NodePort, then to the pods. In production we usually expose apps with Ingress + ALB.

12. **What is a ReplicaSet? How are its pods named?**
    It keeps the desired number of identical pods running, recreating any that are deleted or lost, using a label selector. Pods are named `<replicaset-name>-<5 random characters>`, like `frontend-469fp`. In practice we create a Deployment, which manages ReplicaSets for us.

13. **How do pod IPs get added under a Service?**
    The EndpointSlice controller in kube-controller-manager watches the API server for pods and Services. It finds pods whose labels match the Service selector and that are Ready, and writes their IPs into an EndpointSlice linked to the Service. kube-proxy on each node reads it and routes traffic to those IPs.

14. **Does the Service check the cluster all the time to find pods?**
    No. The Service is only a saved rule. The controller uses a **watch** on the API server, so it is told about every pod change right away instead of polling.

15. **Where are the endpoint IPs stored? Inside the Service?**
    No. They are in a separate EndpointSlice object (label `kubernetes.io/service-name=<svc>`), saved in etcd. `kubectl describe svc` just shows both together.

16. **A Service shows `Endpoints: <none>`. What do you check?**
    First, does the Service selector match the pod labels (`kubectl get pods --show-labels`)? Second, are the pods Ready (readiness probe passing)? Also check `targetPort` matches the container port.
