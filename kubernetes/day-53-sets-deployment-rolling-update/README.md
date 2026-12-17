# Day 53 - Sets (ReplicaSet, Deployment, DaemonSet, StatefulSet), Deployment & Rolling Update

[← Kubernetes notes](../README.md) · [All notes](../../README.md)

> **In short:** Kubernetes has 4 **Sets**: objects that create and look after pods for you. Today we focus on the **Deployment**, which is how real apps run. You change the image, and the Deployment builds a **new ReplicaSet** and swaps pods **one at a time** (**rolling update**), so users never see downtime. If the new version is bad, one command **rolls back**.

## About this class

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | The 4 Sets · old way of deploying · Deployment · pod names · rolling update · rollback | How Kubernetes releases a new version with zero downtime |
| **Part 2: Lab** | Connect to EKS → create Deployment → read the names → update image → watch rolling update → history → rollback → bad image → scale → clean up | Do a real rolling update and rollback on EKS |

**Before this:** [Day 52: Pods, labels, resources, ConfigMap, Secret, Services, ReplicaSet](../day-52-pods-labels-resources-configmap-secret-services-replicaset/README.md)

## Table of Contents

**Part 1: Concepts**
1. [Sets (workload controllers)](#1-sets-workload-controllers)
2. [The old way of deploying (and its problem)](#2-the-old-way-of-deploying-and-its-problem)
3. [Deployment](#3-deployment)
4. [Pod names in a Deployment](#4-pod-names-in-a-deployment)
5. [Rolling update](#5-rolling-update)
6. [Rollback](#6-rollback)

**Part 2: Lab**
- [Lab setup](#lab-setup)
- [Step 1: Connect kubectl to the cluster](#step-1-connect-kubectl-to-the-cluster)
- [Step 2: Create a Deployment](#step-2-create-a-deployment)
- [Step 3: Read the names](#step-3-read-the-names)
- [Step 4: Update the image (rolling update)](#step-4-update-the-image-rolling-update)
- [Step 5: See the two ReplicaSets](#step-5-see-the-two-replicasets)
- [Step 6: Rollout history and rollback](#step-6-rollout-history-and-rollback)
- [Step 7: Bad image: the rollout stops safely](#step-7-bad-image-the-rollout-stops-safely)
- [Step 8: Scale and self-healing](#step-8-scale-and-self-healing)
- [Step 9: Clean up](#step-9-clean-up)

**Wrap-up**
- [Troubleshooting](#troubleshooting)
- [What I learned](#what-i-learned)
- [Interview questions](#interview-questions)

---

# Part 1: Concepts

## 1. Sets (workload controllers)

**Definition:** A **Set** is a Kubernetes object that **creates and manages pods for you**. You don't create pods by hand. You tell a Set what you want ("3 nginx pods"), and it keeps it that way.

- All Sets use a **pod template** and a **label selector**, like the ReplicaSet on Day 52.
- Each Set is made for a different kind of app.
- If a pod dies, the Set makes a new one (**self-healing**).

| Set | What it does | Example |
|---|---|---|
| **ReplicaSet** | Makes sure the **desired number of replicas** is running all the time | Keep 3 nginx pods |
| **Deployment** | Manages ReplicaSets; adds **rolling updates** and **rollback** | Frontend, catalogue, user, cart apps |
| **DaemonSet** | Runs **one pod on every node** | Log agent (Fluent Bit), monitoring agent |
| **StatefulSet** | Pods with a **fixed name and their own disk** | Databases: MongoDB, MySQL, Redis |

```
 Deployment ──manages──► ReplicaSet ──manages──► Pods
 DaemonSet  ──────────────────────────────────► 1 pod per node
 StatefulSet ─────────────────────────────────► pod-0, pod-1, pod-2 (+ own disk each)
```

**Real-life analogy:** different managers in a restaurant. One keeps 3 waiters on the floor (ReplicaSet), one changes the staff shift without closing the restaurant (Deployment), one puts a cleaner on every floor (DaemonSet), one gives each chef a fixed station with their own tools (StatefulSet).

> **One-liner:** Sets create and manage pods: ReplicaSet keeps the count, Deployment adds rolling updates, DaemonSet runs one pod per node, StatefulSet gives pods a fixed identity and their own storage.

---

## 2. The old way of deploying (and its problem)

**Definition:** Before Kubernetes, releasing a new version on a server (VM) meant **4 manual steps**, and the app was **down** while they ran.

1. **Stop** the server
2. **Remove** the old code
3. **Download** the new code
4. **Restart** the server

In Kubernetes the same 4 steps become:

| Old way (VM) | Kubernetes way |
|---|---|
| Stop the server | Terminate an old pod |
| Remove old code | Old **image** is no longer used |
| Download new code | Pull the new **image** |
| Restart the server | Start a new pod |
| ❌ App is **down** during these steps | ✅ Done **one pod at a time**, others keep serving → **no downtime** |
| ❌ Going back = repeat everything by hand | ✅ `kubectl rollout undo` |

> **One-liner:** The old way (stop, remove, download, restart) causes downtime; a Kubernetes Deployment does the same steps one pod at a time, so the app stays up.

---

## 3. Deployment

![Deployment, ReplicaSet and pods](images/01-deployment-replicaset-pods.svg)

**Definition:** A **Deployment** is the object we use to run an app in Kubernetes. It **creates a ReplicaSet**, the ReplicaSet creates the **pods**, and the Deployment handles **new versions** (rolling update) and **going back** (rollback).

- The YAML looks almost like a ReplicaSet: `kind: Deployment`, `replicas`, `selector`, `template`.
- You never touch the ReplicaSet yourself. The Deployment creates and changes it.
- Every time you change the **pod template** (like the image), the Deployment makes a **new ReplicaSet**.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.26
```

| ReplicaSet alone | Deployment |
|---|---|
| ✅ Keeps N pods running | ✅ Keeps N pods running (through a ReplicaSet) |
| ❌ Changing the image does **not** update running pods | ✅ Changing the image starts a **rolling update** |
| ❌ No history, no rollback | ✅ Keeps history; `rollout undo` |
| Used directly? Almost never | **Used for every stateless app** ✅ |

**Real-life analogy:** the ReplicaSet is a shift supervisor who keeps 3 waiters on the floor. The Deployment is the manager above them who swaps old staff for newly trained staff one by one, and can bring the old team back if the new one fails.

> **One-liner:** A Deployment manages ReplicaSets to run pods and adds rolling updates and rollbacks; it is the normal way to run stateless apps.

---

## 4. Pod names in a Deployment

**Definition:** A pod made by a Deployment has a name in **3 parts**: `<deployment-name>-<pod-template-hash>-<5 random characters>`.

```
 nginx  -  5755c69f54  -  87zpl
   │           │            │
   │           │            └─ random, different for every pod
   │           └─ pod-template-hash: same for all pods of ONE version (= the ReplicaSet)
   └─ Deployment name
```

- The ReplicaSet is named `<deployment-name>-<pod-template-hash>`, like `nginx-5755c69f54`.
- The hash comes from the pod template. **New image → new hash → new ReplicaSet**.
- So you can tell which version a pod belongs to just from its name.

| Object | Name example |
|---|---|
| Deployment | `nginx` |
| ReplicaSet | `nginx-5755c69f54` |
| Pod | `nginx-5755c69f54-87zpl` |

> **One-liner:** Deployment pod names are deployment-name, pod-template-hash and 5 random characters; the hash identifies the ReplicaSet (the version) the pod belongs to.

---

## 5. Rolling update

![Rolling update](images/02-rolling-update.svg)

**Definition:** A **rolling update** replaces old pods with new pods **a few at a time**, so some pods are always serving users. It is the **default strategy** of a Deployment.

When you change the image, the Deployment:

1. **Creates a new ReplicaSet** (new hash).
2. **1st new pod** comes up under the new ReplicaSet → when it is Ready, the **1st old pod is terminated** from the old ReplicaSet.
3. **2nd new pod** comes up → **2nd old pod** is terminated.
4. **3rd new pod** comes up → **3rd old pod** is terminated.
5. The new ReplicaSet now has 3 pods. The **old ReplicaSet stays with 0 pods**, kept for rollback.

- **No downtime:** a new pod must be **Ready** before an old one is removed.
- **Speed and safety** are set by `maxSurge` and `maxUnavailable` (defaults: 25% each).
- With `replicas: 3`: maxSurge 25% rounds **up** to 1, maxUnavailable 25% rounds **down** to 0. That is exactly "1 new up, then 1 old out".

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # max extra pods above replicas during the update
      maxUnavailable: 0    # never go below 3 ready pods
```

| Strategy | How | Downtime? | Use for |
|---|---|---|---|
| **RollingUpdate** (default) | Replace pods a few at a time | ✅ None | Almost every app |
| **Recreate** | Delete **all** old pods, then start new ones | ❌ Yes, short | Apps that can't run 2 versions at once |

**Real-life analogy:** changing the tyres of a bus one at a time while it stands on jacks, instead of taking all 4 off at once. The bus is never left with no wheels.

> **One-liner:** A rolling update creates a new ReplicaSet and swaps pods one by one (new pod Ready, then old pod removed), so the app has zero downtime; the old ReplicaSet is scaled to 0 and kept for rollback.

---

## 6. Rollback

**Definition:** A **rollback** takes the Deployment back to an **older version**. Because the old ReplicaSet is still there (with 0 pods), Kubernetes just scales it up again and scales the new one down, using the same rolling update.

- See versions: `kubectl rollout history deployment nginx`
- Go back one version: `kubectl rollout undo deployment nginx`
- Go to a version: `kubectl rollout undo deployment nginx --to-revision=1`
- Kubernetes keeps the last **10** old ReplicaSets (`revisionHistoryLimit: 10`).

```
 Before undo:  nginx-5755c69f54 (v1) = 0 pods   nginx-7c9d8b6f4d (v2) = 3 pods
 After undo:   nginx-5755c69f54 (v1) = 3 pods   nginx-7c9d8b6f4d (v2) = 0 pods
```

| | Lab | Production |
|---|---|---|
| Update | `kubectl set image` | CI/CD changes the image tag in YAML (Helm / Argo CD) |
| Rollback | `kubectl rollout undo` | `rollout undo`, or revert the Git commit (GitOps) |
| Image tag | `nginx:1.26`, `nginx:1.27` | Fixed version tags, never `latest` |

> **One-liner:** Rollback scales the old ReplicaSet back up with `kubectl rollout undo`; it works because the Deployment keeps old ReplicaSets at 0 replicas.

---

# Part 2: Lab

## Lab setup

| Item | Value |
|---|---|
| Cluster | EKS `roboshop-dev` in `us-east-1` (created with `eksctl` on Day 51) |
| Where | Workstation EC2 with `kubectl`, `eksctl`, AWS CLI |
| Images | `nginx:1.26` (v1) → `nginx:1.27` (v2) |

Tip: open **2 terminals** on the workstation. Use terminal 2 to watch pods live while you update in terminal 1.

---

## Step 1: Connect kubectl to the cluster

Write the cluster's login details into `~/.kube/config`:

```bash
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
```

**Expected:** `Updated context arn:aws:eks:us-east-1:…:cluster/roboshop-dev in /home/ec2-user/.kube/config`.

Check the worker nodes:

```bash
kubectl get nodes
```

**Expected:** the nodes with `STATUS` `Ready` ✅.

---

## Step 2: Create a Deployment

Create the Deployment file:

```bash
vim deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  annotations:
    kubernetes.io/change-cause: "v1 nginx:1.26"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.26
```

| Line | Meaning |
|---|---|
| `kind: Deployment` | A Deployment, in the `apps/v1` group |
| `kubernetes.io/change-cause` | Text shown in `rollout history` for this version |
| `replicas: 3` | Always keep 3 pods |
| `selector.matchLabels` | Which pods belong to it; must match the template labels |
| `image: nginx:1.26` | Version 1 of our app |

Create it:

```bash
kubectl apply -f deployment.yaml
```

Wait until all 3 pods are ready:

```bash
kubectl rollout status deployment nginx
```

**Expected:** `deployment "nginx" successfully rolled out` ✅.

---

## Step 3: Read the names

Show the Deployment, its ReplicaSet and its pods in one list:

```bash
kubectl get deploy,rs,pods -l app=nginx
```

**Expected** (your hash and random characters will differ):

```
NAME                    READY   UP-TO-DATE   AVAILABLE
deployment.apps/nginx   3/3     3            3

NAME                               DESIRED   CURRENT   READY
replicaset.apps/nginx-5755c69f54   3         3         3

NAME                         READY   STATUS
pod/nginx-5755c69f54-87zpl   1/1     Running
pod/nginx-5755c69f54-k9d2x   1/1     Running
pod/nginx-5755c69f54-q4w7m   1/1     Running
```

Show the `pod-template-hash` label that links pods to the ReplicaSet:

```bash
kubectl get pods -l app=nginx --show-labels
```

**Expected:** `app=nginx,pod-template-hash=5755c69f54` on every pod ✅. Same hash as in the ReplicaSet name.

---

## Step 4: Update the image (rolling update)

In **terminal 2**, watch the pods live:

```bash
kubectl get pods -l app=nginx -w
```

In **terminal 1**, change the image to version 2:

```bash
kubectl set image deployment/nginx nginx=nginx:1.27
```

Write the reason for this version, so it shows in the history:

```bash
kubectl annotate deployment nginx kubernetes.io/change-cause="v2 nginx:1.27" --overwrite
```

Follow the rollout until it finishes:

```bash
kubectl rollout status deployment nginx
```

**Expected** in terminal 2: pods with a **new hash** appear one by one. Each time a new pod becomes `Running`, one old pod goes `Terminating`. Three rounds, then only new pods are left ✅. Press `Ctrl+C` in terminal 2.

Check the pods now run the new image:

```bash
kubectl get pods -l app=nginx -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image
```

**Expected:** all 3 pods with `nginx:1.27` ✅.

---

## Step 5: See the two ReplicaSets

List the ReplicaSets:

```bash
kubectl get rs -l app=nginx
```

**Expected:**

```
NAME               DESIRED   CURRENT   READY
nginx-5755c69f54   0         0         0      ← old (v1), kept for rollback
nginx-7c9d8b6f4d   3         3         3      ← new (v2)
```

See the steps the Deployment took:

```bash
kubectl describe deployment nginx
```

**Expected:** in `Events`, lines like `Scaled up replica set nginx-7c9d8b6f4d to 1` → `Scaled down replica set nginx-5755c69f54 to 2` → … → new to 3, old to 0 ✅. That is the one-by-one swap.

---

## Step 6: Rollout history and rollback

List the versions:

```bash
kubectl rollout history deployment nginx
```

**Expected:**

```
REVISION  CHANGE-CAUSE
1         v1 nginx:1.26
2         v2 nginx:1.27
```

Go back to the previous version:

```bash
kubectl rollout undo deployment nginx
```

Wait for it to finish:

```bash
kubectl rollout status deployment nginx
```

Check the ReplicaSets again:

```bash
kubectl get rs -l app=nginx
```

**Expected:** the **old** ReplicaSet `nginx-5755c69f54` is back to 3, the v2 one is 0 ✅. No new ReplicaSet was made; the old one was reused.

Check the image:

```bash
kubectl get deployment nginx -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

**Expected:** `nginx:1.26` ✅.

---

## Step 7: Bad image: the rollout stops safely

Set an image tag that does not exist:

```bash
kubectl set image deployment/nginx nginx=nginx:9.99-wrong
```

Look at the pods:

```bash
kubectl get pods -l app=nginx
```

**Expected:** 1 new pod in `ErrImagePull` / `ImagePullBackOff`, and the **3 old pods still Running** ✅. The new pod never became Ready, so no old pod was removed. Users still get the app.

Roll back to the last good version:

```bash
kubectl rollout undo deployment nginx
```

**Expected:** the broken pod is removed, 3 healthy pods remain ✅.

---

## Step 8: Scale and self-healing

Scale the Deployment to 5 pods:

```bash
kubectl scale deployment nginx --replicas=5
```

**Expected:** `kubectl get pods -l app=nginx` shows 5 pods ✅.

Delete one pod (use one of your pod names):

```bash
kubectl delete pod nginx-5755c69f54-87zpl
```

List the pods again:

```bash
kubectl get pods -l app=nginx
```

**Expected:** still 5 pods; one is new with a few seconds `AGE` ✅. The ReplicaSet under the Deployment replaced it.

---

## Step 9: Clean up

Delete the Deployment. Its ReplicaSets and pods are deleted with it:

```bash
kubectl delete -f deployment.yaml
```

Check nothing is left except the built-in `kubernetes` service:

```bash
kubectl get all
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
| `ErrImagePull` / `ImagePullBackOff` | Wrong image name or tag | `kubectl describe pod <name>` → Events; fix the tag or `kubectl rollout undo` |
| `rollout status` waits forever | New pods never become Ready (bad image, crash, failing probe) | Check the new pods; `kubectl rollout undo deployment nginx` |
| `selector does not match template labels` | `matchLabels` and `template.metadata.labels` differ | Make them the same |
| `field is immutable` on `selector` | You changed the selector of an existing Deployment | Delete and recreate the Deployment (selector can't change) |
| `CHANGE-CAUSE` shows `<none>` | No `kubernetes.io/change-cause` annotation | Add it with `kubectl annotate … --overwrite` after each change |
| Changed a ReplicaSet's image but pods didn't change | ReplicaSet doesn't do rolling updates | Use a Deployment |

## What I learned

| Topic | One line |
|---|---|
| Sets | ReplicaSet (count), Deployment (updates), DaemonSet (1 per node), StatefulSet (fixed identity + disk) |
| Old way | Stop → remove → download → restart = downtime |
| Deployment | Manages ReplicaSets; rolling update + rollback |
| Pod names | `deployment-hash-random`, like `nginx-5755c69f54-87zpl` |
| Rolling update | New ReplicaSet; 1 new pod up → 1 old pod out, repeat |
| Old ReplicaSet | Scaled to 0, kept for rollback |
| Rollback | `kubectl rollout undo` scales the old ReplicaSet back up |
| Bad image | Rollout stops; old pods keep serving |

```
 kubectl set image ─► Deployment nginx
                         │
          ┌──────────────┴──────────────┐
  Old RS nginx-5755c69f54        New RS nginx-7c9d8b6f4d
  3 → 2 → 1 → 0 (kept)            0 → 1 → 2 → 3
                         │
              rollout undo = reverse it
```

---

## Interview questions

### Other Questions

1. **What is a Deployment? Why not use a ReplicaSet directly?**
   A Deployment manages ReplicaSets and adds rolling updates and rollback. A ReplicaSet only keeps the pod count; if you change its image, running pods don't change. So we always use a Deployment for stateless apps.

2. **Explain the different Sets in Kubernetes.**
   ReplicaSet keeps the desired number of pods. Deployment manages ReplicaSets for updates and rollback. DaemonSet runs one pod on every node (log/monitoring agents). StatefulSet gives each pod a fixed name and its own disk (databases).

3. **What happens when you change the image of a Deployment?**
   The pod template changes, so a new pod-template-hash and a new ReplicaSet are created. The Deployment scales the new ReplicaSet up and the old one down, one pod at a time. The old ReplicaSet stays at 0 for rollback.

4. **How does a rolling update give zero downtime?**
   A new pod must be Ready before an old pod is removed, so there are always enough pods serving traffic. `maxUnavailable` limits how many can be down and `maxSurge` how many extra can be created.

5. **What are maxSurge and maxUnavailable?**
   maxSurge = how many extra pods above `replicas` may exist during the update. maxUnavailable = how many pods may be not ready. Both default to 25%. With 3 replicas that means 1 extra pod and 0 unavailable.

6. **RollingUpdate vs Recreate?**
   RollingUpdate replaces pods a few at a time with no downtime (default). Recreate deletes all old pods first, then starts new ones, so there is short downtime; used when two versions can't run together.

7. **How do you roll back a Deployment?**
   `kubectl rollout history deployment <name>` to see versions, then `kubectl rollout undo deployment <name>` (or `--to-revision=N`). It scales the old ReplicaSet back up.

8. **Why are old ReplicaSets kept with 0 replicas?**
   So rollback is fast: Kubernetes only has to scale the old ReplicaSet back up. `revisionHistoryLimit` (default 10) sets how many are kept.

9. **Explain a pod name like `nginx-5755c69f54-87zpl`.**
   `nginx` is the Deployment name, `5755c69f54` is the pod-template-hash (the ReplicaSet / version) and `87zpl` is random for each pod.

10. **You deployed a wrong image tag. What happens to users?**
    Nothing bad: the new pod fails with `ImagePullBackOff` and never becomes Ready, so the rollout stops and the old pods keep serving. Fix it with `kubectl rollout undo`.

11. **How do you check if a rollout finished?**
    `kubectl rollout status deployment <name>`. It waits and prints `successfully rolled out`, or keeps waiting if new pods are not becoming Ready.

12. **Why not use the `latest` tag in a Deployment?**
    The pod template doesn't change when `latest` points to a new image, so no rolling update starts, and you can't tell which version is running or roll back to it. Use fixed version tags.
