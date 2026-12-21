# AWS Production Architecture End to End: From the Browser to Monitoring

[← AWS Architecture](../README.md) · [All notes](../../README.md)

> **In short:** A real app on AWS is not one server. It is a chain of services, each doing one job: **Route 53** finds the address, **CloudFront** serves the website fast from nearby, **WAF** blocks attacks, **ACM** gives HTTPS, a **load balancer** lets API calls into a private **VPC**, the **backend** runs on EC2/ECS/EKS/Lambda, data lives in **RDS / DynamoDB / ElastiCache / S3**, slow work goes to **SQS / SNS / EventBridge**, code ships through **CI/CD**, infrastructure is built with **Terraform**, and **CloudWatch, X-Ray, CloudTrail and Config** watch everything.

Example used everywhere in these notes: an online shop at `shop.example.com`. A user in **India** opens it; the app runs in a **US region**.

## Table of Contents

1. [The big picture](#1-the-big-picture)
2. [Route 53: finding the address (DNS)](#2-route-53-finding-the-address-dns)
3. [S3 + CloudFront: serving the website fast (CDN)](#3-s3--cloudfront-serving-the-website-fast-cdn)
4. [ACM: HTTPS certificates](#4-acm-https-certificates)
5. [WAF: blocking attacks at the door](#5-waf-blocking-attacks-at-the-door)
6. [Two paths: website path vs API path](#6-two-paths-website-path-vs-api-path)
7. [VPC: public and private subnets, NAT, security groups](#7-vpc-public-and-private-subnets-nat-security-groups)
8. [IAM roles and Secrets Manager](#8-iam-roles-and-secrets-manager)
9. [Entry point: ALB vs NLB vs API Gateway](#9-entry-point-alb-vs-nlb-vs-api-gateway)
10. [Compute: EC2 vs ECS/Fargate vs EKS vs Lambda](#10-compute-ec2-vs-ecsfargate-vs-eks-vs-lambda)
11. [Databases: RDS/Aurora vs DynamoDB](#11-databases-rdsaurora-vs-dynamodb)
12. [ElastiCache: an in-memory cache](#12-elasticache-an-in-memory-cache)
13. [Files: S3 (not the database)](#13-files-s3-not-the-database)
14. [Storage: S3 vs EBS vs EFS](#14-storage-s3-vs-ebs-vs-efs)
15. [Async work: SQS, SNS, EventBridge, Step Functions](#15-async-work-sqs-sns-eventbridge-step-functions)
16. [AI layer (optional): Bedrock and SageMaker](#16-ai-layer-optional-bedrock-and-sagemaker)
17. [CI/CD: from git push to running containers](#17-cicd-from-git-push-to-running-containers)
18. [Infrastructure as Code: Terraform / CloudFormation](#18-infrastructure-as-code-terraform--cloudformation)
19. [Monitoring: CloudWatch, X-Ray, CloudTrail, Config](#19-monitoring-cloudwatch-x-ray-cloudtrail-config)
20. [One order, end to end](#20-one-order-end-to-end)
21. [Interview questions](#interview-questions)

---

## 1. The big picture

**Definition:** A production architecture is the set of services a request passes through, from the user's browser to the data, plus the tools that build, ship and watch the app. AWS splits it into **layers**, and each layer has a few service choices.

![The layers of an AWS production architecture](images/01-big-picture.png)

To see how one request moves through these layers, see the full flow picture in [section 20](#20-one-order-end-to-end).

```
 LAYER            SERVICES
 ─────            ────────
 EDGE        Users ─► Route 53 ─► CloudFront + WAF (+ ACM for HTTPS)
                                     │                │
 ENTRY                        S3 (website)     ALB / NLB / API Gateway
                                                      │
 COMPUTE                          EC2   ECS/Fargate   EKS   Lambda
                                                      │
 DATA                       RDS/Aurora  DynamoDB  ElastiCache  S3 files
                                                      │
 ASYNC                          SQS   SNS   EventBridge   Step Functions

 AROUND IT ALL:  IAM + Secrets Manager (security)
                 CI/CD + Terraform (build and ship)
                 CloudWatch + X-Ray + CloudTrail + Config (watch)
```

**Analogy: a big shopping mall.**

| Mall | AWS |
|---|---|
| Google Maps giving the mall's address | Route 53 |
| Small branch shops in every city with popular items | CloudFront edge locations |
| Security guard at the gate | WAF |
| Official seal that the mall is genuine | ACM certificate (HTTPS) |
| Reception desk that sends you to the right shop | Load balancer |
| Shop staff doing the work | Compute (EC2/ECS/EKS/Lambda) |
| Store room, ledger, quick-access shelf | S3, database, cache |
| "We'll deliver it later" token | SQS queue |
| CCTV and visitor register | CloudWatch, X-Ray, CloudTrail |

> **One-liner:** Production on AWS = edge (Route 53, CloudFront, WAF) → entry (load balancer) → compute → data, with security, CI/CD, IaC and monitoring around it.

---

## 2. Route 53: finding the address (DNS)

**Definition:** **Route 53** is AWS's DNS service. It turns a name like `shop.example.com` into the address where the app lives.

- The browser asks: "where is `shop.example.com`?"
- Route 53 answers with the address. For this shop it is an **alias record** pointing to the CloudFront distribution.
- Only now does the browser know where to send the request.

```
 Browser ── "shop.example.com?" ──► Route 53
 Browser ◄── "go to CloudFront (d123.cloudfront.net)" ──
```

> **One-liner:** Route 53 is the phone book: name in, address out.

---

## 3. S3 + CloudFront: serving the website fast (CDN)

### The problem: distance

The website files (HTML, CSS, JavaScript, images) sit in an **S3 bucket in the US**. A user in India must fetch every file from the other side of the world, so the page loads slowly.

```
 India: Browser ◄────────── long trip (~250 ms per round trip) ────────── US: S3 bucket
```

### The fix: a CDN

**Definition:** **CloudFront** is AWS's **CDN (Content Delivery Network)**: a network of **edge locations** (small data centres in hundreds of cities) that keep **copies (cache)** of your files close to users.

- The first user in India asks the **nearby edge** (for example, Mumbai). The edge doesn't have the file yet, so it **fetches it once** from S3 (the **origin**) and keeps a copy.
- Every next user near Mumbai gets the file **straight from the edge**: fast.
- S3 stays private; only CloudFront is allowed to read it (Origin Access Control).

```
                     nearby (fast)              fetch once (cache miss)
 India: Browser ◄──────────────► CloudFront edge ◄──────────────► US: S3 bucket
                                 (Mumbai)                          (origin)
                                 keeps copies:
                                 HTML CSS JS images
```

| Without CloudFront | With CloudFront |
|---|---|
| Every request crosses the world | Most requests stop at a nearby edge |
| Slow pages far from the region | Fast everywhere |
| S3 handles all traffic | S3 is hit only on cache misses |

> **One-liner:** CloudFront caches static files at edge locations near users, so a user in India doesn't wait for a bucket in the US.

---

## 4. ACM: HTTPS certificates

**Definition:** **ACM (AWS Certificate Manager)** gives free **SSL/TLS certificates** and renews them automatically. A certificate lets the browser use **HTTPS**: the padlock 🔒, encrypted traffic, and proof that the site is really `shop.example.com`.

- You attach the certificate to **CloudFront** (and to the ALB for the API).
- HTTPS ends at CloudFront: browser ⇄ edge is encrypted.
- ⚠️ A certificate for CloudFront must be created in **us-east-1**, whatever region your app is in.

```
                 🔒 HTTPS
 Browser ◄──────────────────► CloudFront edge
                                   ▲
                                   │ SSL certificate
                                  ACM
```

> **One-liner:** ACM provides and auto-renews the certificate that gives the site HTTPS; attach it to CloudFront and the ALB.

---

## 5. WAF: blocking attacks at the door

**Definition:** **WAF (Web Application Firewall)** checks every web request against **rules** and blocks bad ones **before** they reach your app. It attaches to CloudFront, an ALB or API Gateway.

| WAF blocks | Example |
|---|---|
| **SQL injection** | `?id=1' OR '1'='1` trying to dump the database |
| **Bot traffic** | Scrapers and fake sign-ups |
| **Bad IP ranges** | Known attacker IPs, or whole countries you don't serve |
| **Floods** | Rate-based rule: one IP sending 2,000 requests in 5 minutes |

```
 Browser ──► WAF ──► CloudFront ──► S3
             ✋ SQLi, bots, bad IPs stop here
```

Security groups (section 7) work on **IP and port**. WAF reads the **content** of the HTTP request (URL, headers, body). You need both.

> **One-liner:** WAF is a firewall for HTTP: it reads each request and blocks SQL injection, bots and bad IPs before they reach the app.

---

## 6. Two paths: website path vs API path

**Definition:** A modern shop has **two kinds of traffic**:

| Path | What travels | Goes to |
|---|---|---|
| **Website path** | Static files: HTML, CSS, JS, images | CloudFront → S3 |
| **API path** | Actions with data: "place order", "show my cart" | Load balancer → backend in the VPC |

```
 Browser ─► WAF ─► CloudFront ─► S3         (website path: the page itself)
    │
    └── click "Place Order" ── API request ──► Backend   (API path: real work)
```

The page is the same for everybody, so it can be cached. An order is personal and changes data, so it must reach the **backend**. The rest of these notes follows the API path.

> **One-liner:** Static files take the website path (CloudFront + S3); actions take the API path (load balancer + backend).

---

## 7. VPC: public and private subnets, NAT, security groups

**Definition:** A **VPC** is your own private network inside AWS. It is split into **public subnets** (reachable from the internet) and **private subnets** (not reachable). The VPC's two jobs: **organize resources** and **control who talks to what**.

```
 ┌────────────────────────────── VPC ───────────────────────────────┐
 │  Public subnet                     Private subnet                 │
 │  ┌──────────────────┐             ┌─────────────────────────────┐ │
 │  │ Load Balancer    │──────────►  │ Backend servers ──► Database │ │
 │  │                  │             │        │                     │ │
 │  │ NAT Gateway ◄────┼─────────────┼────────┘ (outbound only)     │ │
 │  └────────┬─────────┘             └─────────────────────────────┘ │
 └───────────┼──────────────────────────────────────────────────────┘
             ▼
          Internet   (internet ──► NAT ✖ cannot start a connection in)
```

- **Load balancer** sits in the **public** subnet: the only door for users.
- **Backend and database** sit in the **private** subnet: no public IP.
- **NAT Gateway** lets private servers go **out** (download packages, call a payment API). The internet **cannot** start a connection in through it.
- **Security groups** are per-resource firewalls that **chain** the tiers:

| Security group | Allows in |
|---|---|
| `alb-sg` | 443 from `0.0.0.0/0` |
| `backend-sg` | 8080 **only from `alb-sg`** |
| `db-sg` | 3306 **only from `backend-sg`** |

Deep dive: [Public traffic to private apps](../../aws-networking/01-public-traffic-to-private-apps/README.md).

> **One-liner:** Only the load balancer is public; backend and database stay private, NAT gives them outbound internet, and security groups allow each tier to talk only to the next.

---

## 8. IAM roles and Secrets Manager

### IAM role: permission without keys

**Definition:** An **IAM role** is a set of permissions that an AWS resource (EC2, a pod, a Lambda) **wears**. The backend gets temporary credentials automatically, so **no access keys are stored in the code**.

- Example: the backend's role allows `s3:PutObject` on `shop-uploads` only. It can write files there and nothing else (**least privilege**).

### Secrets Manager: passwords fetched at runtime

**Definition:** **AWS Secrets Manager** stores secrets (database passwords, API keys) encrypted, and the app **fetches them when it starts or runs**. It can also **rotate** them automatically.

```
              IAM role (permission)
                     │
                     ▼
            Backend servers ──── write files ────► S3 bucket
                     │
                     └─ fetch at runtime ─► Secrets Manager
                                            (DB password, API keys)
```

| ❌ Bad | ✅ Good |
|---|---|
| Access keys in code or `.env` | IAM role on the server |
| DB password in Git | Password in Secrets Manager, fetched at runtime |

> **One-liner:** IAM roles give the backend permissions without keys, and Secrets Manager hands it passwords at runtime, so no secret lives in code.

---

## 9. Entry point: ALB vs NLB vs API Gateway

**Definition:** The **entry point** is the first thing an API request hits inside AWS. There are three choices.

### ALB: Application Load Balancer (Layer 7)

- Understands **HTTP**: it reads the **URL path, host and headers**.
- Routes by content: `/api/orders` → Order service, `/api/products` → Product service.
- **Most web apps use an ALB.**

```
                        ┌─► /api/products ─► Product Service
 Browser ─► ALB ────────┤
   (reads the URL path) └─► /api/orders ───► Order Service
```

### NLB: Network Load Balancer (Layer 4)

- Sees only **IP address and port**, not the URL.
- Handles **TCP/UDP**, non-HTTP protocols (game servers, MQTT, databases), millions of requests per second, and gives a **static IP**.

### API Gateway: a managed front door for APIs

- Built-in **authentication, rate limiting, throttling, API versioning** and integration with Lambda. Nothing to build yourself.
- Pay per request; great for serverless APIs.

| | ALB | NLB | API Gateway |
|---|---|---|---|
| OSI layer | 7 (HTTP) | 4 (TCP/UDP) | 7 (managed API) |
| Routes by | Path, host, headers | IP + port | Route + method |
| Best for | **Most web apps**, microservices, EKS Ingress | Non-HTTP, extreme speed, static IP | Serverless/Lambda APIs needing auth and rate limits |
| Extras | Health checks, WAF, ACM | Very low latency | Auth, throttling, versions |

> **One-liner:** ALB for HTTP routing (most apps), NLB for TCP/UDP at layer 4, API Gateway when you want auth, rate limiting and versioning built in.

---

## 10. Compute: EC2 vs ECS/Fargate vs EKS vs Lambda

**Definition:** **Compute** is where your backend code actually runs. The four choices trade **control** for **less to manage**.

```
 More control ◄───────────────────────────────────────────► Less to manage
     EC2            ECS (+Fargate)          EKS               Lambda
  your VM         AWS runs your          managed            just a function,
  you do all      containers             Kubernetes         runs on events
```

| | EC2 | ECS + Fargate | EKS | Lambda |
|---|---|---|---|---|
| What it is | A virtual machine | AWS's own container orchestrator; Fargate = no servers to manage | Managed **Kubernetes** | Runs a **function** when an event comes |
| You manage | Size, OS, runtime, patches, scaling: **everything** | The Docker image and task settings | Kubernetes YAML, nodes (or Fargate), add-ons | Only the code |
| Pay for | The VM, running or idle | The containers' CPU and memory | Cluster fee + nodes | **Only while it runs** |
| Choose when | You need full machine control | You want containers, simply | You need Kubernetes features or portability | Event-driven, spiky, short jobs |

**Lambda triggers:** an API request, a file uploaded to S3, a message arriving in a queue.

There's no single best one. **It depends on your requirements**: team skills, traffic shape, how much control you need.

> **One-liner:** EC2 = full control, ECS/Fargate = simple managed containers, EKS = managed Kubernetes, Lambda = event-driven functions you pay for only while they run.

---

## 11. Databases: RDS/Aurora vs DynamoDB

### Relational data → RDS or Aurora

**Definition:** **Relational** data is data with **links between tables**: a user **places** orders, an order **has** order items, an order **is paid with** a payment. It needs SQL, joins and transactions.

```
 Users ──places──► Orders ──has──► Order Items
                     │
                  paid with
                     ▼
                  Payments
```

| | RDS | Aurora |
|---|---|---|
| What | Managed relational database: PostgreSQL, MySQL and others | AWS-built database, **PostgreSQL- or MySQL-compatible** |
| Why | AWS handles backups, patches, Multi-AZ failover | **Better performance and availability** (6 copies across 3 AZs, fast failover) |
| Cost | Lower | Higher |

Choose by **performance, availability and cost**.

### Simple key lookups → DynamoDB

**Definition:** **DynamoDB** is a serverless **NoSQL key-value** database: give it a **key**, get the item back in milliseconds at any scale.

```
 Shopping cart:  key "user-123" ──► [ shoes x1, socks x2 ] ──► DynamoDB
```

| Use RDS/Aurora when | Use DynamoDB when |
|---|---|
| Data has relationships (orders, payments) | You always look up by a key (cart, session) |
| You need joins and transactions | You need massive scale, no joins |

> **One-liner:** RDS/Aurora for relational data with joins (orders, payments); DynamoDB for fast key lookups at any scale (cart, sessions).

---

## 12. ElastiCache: an in-memory cache

**Definition:** **ElastiCache** is a managed **in-memory cache** (Redis OSS, Valkey or Memcached). Reading from memory takes about a millisecond, much faster than asking the database.

```
                                 ┌─► ElastiCache (memory, ~1 ms)  price: $20  ◄ old!
 Thousands of users ─► App ──────┤
                                 └─► Database (disk, slower)      price: $25  ◄ true
```

- **Cache hit:** the data is in the cache, so it's returned instantly.
- **Cache miss:** the app reads the database, then saves the result in the cache for next time.
- **The big problem, cache invalidation:** the price changed to $25 in the database, but the cache still says $20. Users see old data.
- **The fix, TTL (time to live):** each cached item **expires after a set time** (for example, 60 seconds), or the app deletes the cached key when it updates the database.

> **One-liner:** ElastiCache keeps hot data in memory to protect the database; use a TTL (or delete keys on update) so users don't see stale data.

---

## 13. Files: S3 (not the database)

**Definition:** Files (product images, user uploads, invoices) are **binary data**. Don't put them in the database: it gets huge, slow and expensive. Store files in **S3** and keep only a **reference** (the file's path) in the database.

```
 Product images ┐                          Database row:
 User uploads   ├──► S3  ◄── reference ─── image = "s3://shop/shoe.jpg"
 Documents      ┘     ▲
                      └── Frontend loads the file from S3 (via CloudFront)
```

How access is controlled (**bucket permissions + application design**):

| File type | Access |
|---|---|
| Product images | **Publicly readable**, best served through CloudFront |
| A user's invoice | Private; the app gives a **temporary signed URL** (pre-signed URL, valid for a few minutes) |
| Internal documents | **Secured entirely**; only the backend's IAM role can read them |

> **One-liner:** Files go to S3, the database stores only the S3 path, and access is public, pre-signed or fully private depending on the file.

---

## 14. Storage: S3 vs EBS vs EFS

| | S3 | EBS | EFS |
|---|---|---|---|
| Type | **Object** storage (files over HTTP/API) | **Block** storage, a disk | **Shared file** system (NFS) |
| Attached to | Nothing; any app with permission | **One** EC2 instance (one AZ) | **Many** servers at once, across AZs |
| Use for | Images, uploads, backups, static websites | OS disk, database disk | Shared files for many app servers |

```
 S3:   App ─API─► bucket          EBS:  EC2 ═attach═ disk         EFS:  App1 ┐
                                       (reads and writes)              App2 ├─► same file system
                                                                       App3 ┘
```

Kubernetes view of the same choice: [Day 54, EBS vs EFS vs S3](../../kubernetes/day-54-probes-configmap-files-volumes-daemonset/README.md).

> **One-liner:** S3 for objects and files, EBS for a disk attached to one server, EFS for one file system shared by many servers.

---

## 15. Async work: SQS, SNS, EventBridge, Step Functions

### The problem: should the user wait?

![Async work: SQS fan-out with DLQ, EventBridge rules, Step Functions workflow](images/03-async.png)

After an order is saved, the backend must also **send an email, notify the warehouse and update inventory**. If the user waits for all of that, they stare at a loading screen, and if the email service is down, the order fails. **Of course not.**

### SQS: a queue for background work

**Definition:** **SQS (Simple Queue Service)** is a message queue. The backend saves the order, drops **tasks** into the queue, and **answers the user at once**. **Workers** pick tasks from the queue and do them in the background, **not inside the request**.

```
 User ─order─► Backend ─► Database
 User ◄─"Order confirmed ✅"─┘
                  │ tasks
                  ▼
                 SQS ──► Worker (email)
                     ──► Worker (warehouse)
                     ──► Worker (inventory)
```

Two things to handle:

- **Duplicates:** a **Standard** queue may deliver the **same message twice**. Workers must be **idempotent**: before sending, check "did I already email this order ID?" If yes, skip it. (A **FIFO** queue gives exactly-once processing, but it's slower.)
- **Poison messages:** a message that **keeps failing** gets retried forever and wastes workers. Set a **Dead Letter Queue (DLQ)**: after **N failures** the message moves there automatically, so you can inspect it later.

```
 SQS ──► Workers
  │ after N failures
  ▼
 Dead Letter Queue  (check later, fix, replay)
```

### SNS: one publish, many receivers

**Definition:** **SNS (Simple Notification Service)** is **pub/sub**. The order service **publishes once** ("order placed"), and every subscriber (inventory, email, warehouse, analytics…) gets a copy. This is called **fan-out**.

```
                       ┌─► Inventory
 Order placed ─► SNS ──┼─► Email
   (publish once)      ├─► Warehouse
                       └─► Analytics ...
```

Common pattern: **SNS → one SQS queue per service**, so each service gets a copy and processes it at its own speed.

### EventBridge: event routing by rules

**Definition:** **EventBridge** is an **event bus**. Services send events, and **rules** decide who gets which event (for example, "orders over $500 → fraud service"). Senders don't know who listens: the services are **loosely coupled**.

### Step Functions: multi-step workflows

**Definition:** **Step Functions** runs a **workflow** of steps with **retries, branches and error handling** defined outside your code.

```
 Validate Order ─► Charge Payment ──success──► Ship Order
                        ▲    │
                        │  failure
                     retry   ▼
                        └─ Handle Error
```

| Service | Pattern | Example |
|---|---|---|
| **SQS** | Queue: one message → one worker | Send the order email |
| **SNS** | Pub/sub: one message → many subscribers | "Order placed" to 5 services |
| **EventBridge** | Event bus with routing rules | Route events by content |
| **Step Functions** | Workflow with steps and retries | Validate → pay → ship |

> **One-liner:** Don't make users wait: SQS queues background tasks (idempotent workers + DLQ), SNS fans one event out to many, EventBridge routes events by rules, and Step Functions runs multi-step workflows with retries.

---

## 16. AI layer (optional): Bedrock and SageMaker

### Bedrock: use ready-made models

![AI layer: the app checks auth and runs tools; Bedrock only suggests](images/06-ai-layer.png)

**Definition:** **Amazon Bedrock** gives API access to **foundation models** (for example, Claude) without running any ML servers. Use case: a support chat where users type "Where is my order?" or "Change my address."

```
 User ─► Your Application (orchestration layer) ─┬─► Bedrock: understands what the user wants
                                                 └─► Database: the app makes the change
                        Bedrock ──✖──► Database   (the model changes nothing on its own)
```

The safe design (an **agent setup**):

1. Bedrock only **interprets the user's intent** ("they want to change their address").
2. **Your application** checks: is the user **authenticated** (logged in)? Is the user **authorized** (allowed to change *this* order)?
3. Only then does the **app** apply the change. The model can use **only the tools your app exposes**; it never touches the database directly.

### SageMaker: build and train your own models

**Definition:** **SageMaker** is for when you **build, train and deploy your own ML model** on your own data, for example a recommendation engine on user data or fraud detection on transactions. You get full control over the training pipeline.

| | Bedrock | SageMaker |
|---|---|---|
| Model | Ready-made foundation models | Your own model |
| Effort | Call an API | Build → train → deploy |
| Example | Support chat | Fraud detection |

The whole AI layer is **optional**; most apps don't need it.

> **One-liner:** Bedrock = call ready-made models through an API; SageMaker = build and train your own. The app stays in control: it checks auth and makes the changes, never the model.

---

## 17. CI/CD: from git push to running containers

### The old way

![CI/CD pipeline from git push to ECS/EKS, and Terraform for infrastructure](images/04-cicd-iac.png)

A developer pushes code, **builds the Docker image by hand**, and **restarts containers on each server one by one**. It's slow and error-prone: one server gets forgotten and keeps running **old code**.

### The CI/CD way

**Definition:** **CI/CD** automates it: every push is **tested, built, stored and deployed** by a pipeline, the same way every time.

```
 Developer ─► Git ─► CI pipeline ─► Run tests ─► Build Docker image
                                                       │
                     Deploy to ECS / EKS ◄── ECR ◄─────┘
                                    (image registry: "like GitHub, for Docker images")
```

| Step | AWS tool | Other choice |
|---|---|---|
| Pipeline (orchestrates the steps) | **CodePipeline** | **GitHub Actions**, Jenkins |
| Build and test | **CodeBuild** | GitHub Actions runners |
| Store images | **ECR** | Docker Hub |
| Run | **ECS / EKS** | — |

> **One-liner:** CI/CD turns every git push into tested, versioned Docker images in ECR that are deployed to ECS or EKS automatically, so no server runs old code.

---

## 18. Infrastructure as Code: Terraform / CloudFormation

Picture: part B of the diagram in [section 17](#17-cicd-from-git-push-to-running-containers).

### The problem

Someone created the VPC, security groups and database **by clicking in the console**. **Who created it? What changed last week? Can you recreate it if it breaks?** Nobody knows.

### The fix

**Definition:** **Infrastructure as Code (IaC)** means describing infrastructure in code files (**Terraform** or **CloudFormation**), storing them in **Git** and changing them through **pull requests**.

```
 Terraform / CloudFormation code ─► Git ─► Pull Request (review) ─► VPC, security groups, database
                                     │
                                     └─ history: exactly what changed, when, and by whom
```

| Console clicks ❌ | Infrastructure as Code ✅ |
|---|---|
| No history | Git shows every change and who made it |
| Hard to repeat | Same code builds dev, test and prod |
| Lost if deleted | `terraform apply` rebuilds it |
| No review | Changes are reviewed in a PR |

> **One-liner:** IaC puts infrastructure in Git, so every change is reviewed, tracked and repeatable, and a broken environment can be rebuilt from code.

---

## 19. Monitoring: CloudWatch, X-Ray, CloudTrail, Config

### The problem

![CloudWatch alarms, X-Ray trace, CloudTrail and Config](images/05-monitoring.png)

The target is 300 ms, but an order actually takes **5 seconds**. The order service calls the database, a queue and a payment API. **Where is the slowdown?**

### CloudWatch: metrics, logs and alarms

**Definition:** **CloudWatch** collects **metrics** (numbers over time) and **logs** from everything, and raises **alarms**.

- **Key metrics:** request latency, error rate, CPU usage, queue depth.
- **Alarm example:** `error rate > 1% for 5 minutes` → **alert sent** (SNS → email, Slack, PagerDuty). You find the problem **before users complain**.
- Metrics tell you **something is slow**. They don't tell you **which part** is slow.

### X-Ray: tracing one request across services

**Definition:** **X-Ray** follows **one request through every service** and shows a **timeline** of how long each step took.

```
 Load Balancer ─► Order Service ─┬─► Product Service   120 ms
                                 ├─► Payment Service 4,100 ms  ◄── the slowdown!
                                 ├─► Database           30 ms
                                 └─► Queue               5 ms
```

### CloudTrail: who did what in the account

**Definition:** **CloudTrail** is the **audit log of your AWS account**. It records every API call: **who** (user or role), **what** (for example, `DeleteBucket`), **when** and **from which IP**.

### AWS Config: is everything set up correctly?

**Definition:** **AWS Config** records **how each resource is configured over time** and **checks it against rules**, for example "Is every S3 bucket private?" or "Are all databases encrypted?" Anything that breaks a rule is flagged as non-compliant.

| Tool | Answers | Example |
|---|---|---|
| **CloudWatch** | Is something wrong? | Error rate jumped to 3% |
| **X-Ray** | Where is it slow? | Payment service takes 4.1 s |
| **CloudTrail** | Who changed it? | `alice` deleted a security group rule at 14:02 |
| **Config** | Is the setup compliant? | Bucket `shop-logs` is public ❌ |

> **One-liner:** CloudWatch says something is wrong, X-Ray shows where, CloudTrail shows who changed what, and Config checks resources against rules.

---

## 20. One order, end to end

A user in India buys shoes:

![One request end to end: Route 53, CloudFront, ALB, Fargate, cache, DB, SQS, worker](images/02-request-flow.png)

1. **Route 53:** `shop.example.com` resolves to CloudFront.
2. **CloudFront + WAF + ACM:** the nearby edge serves the page over HTTPS from cache; WAF has already dropped bots and SQL injection.
3. The user clicks **Place Order**, and an API request goes to `/api/orders`.
4. **ALB** (public subnet) reads the path and sends it to the **Order service** (private subnet, on ECS or EKS).
5. The Order service uses its **IAM role**, fetches the DB password from **Secrets Manager**, checks the cart in **DynamoDB**, reads prices via **ElastiCache**, and saves the order in **Aurora**.
6. It publishes **"order placed"** to **SNS**, which fans out to **SQS** queues. The user immediately sees **"Order confirmed ✅"**.
7. **Workers** send the email, notify the warehouse and update inventory; failures go to the **DLQ**. The invoice PDF goes to **S3**, and its path is stored in the database.
8. All of this code was shipped by **CI/CD** (GitHub Actions → ECR → EKS) on infrastructure built with **Terraform**.
9. **CloudWatch** watches latency and errors, **X-Ray** traces slow orders, **CloudTrail** logs every change, and **Config** checks compliance.

```
 EDGE      Users ─► Route 53 ─► CloudFront + WAF (ACM) ──► S3 website
                                     │ /api
 ENTRY                              ALB (public subnet)
                                     │
 COMPUTE                     Order service (ECS / EKS, private subnet)
                                     │
 DATA          Aurora   DynamoDB   ElastiCache   S3 files
                                     │
 ASYNC                    SNS ─► SQS ─► workers (DLQ)
```

> **One-liner:** Data stores and services are matched to each access pattern: cache for hot reads, DynamoDB for keys, Aurora for relations, S3 for files, queues for slow work.

---

## Interview questions

### Other Questions

1. **Walk me through what happens when a user opens your website on AWS.**
   Route 53 resolves the domain to CloudFront. CloudFront, with WAF and an ACM certificate, serves the static files over HTTPS from the nearest edge (fetching from S3 on a miss). API calls go to an ALB in a public subnet, which routes by path to backend services in private subnets, which use RDS/DynamoDB/ElastiCache/S3 and push slow work to SQS.

2. **What is a CDN and why use CloudFront?**
   A network of edge locations that cache content near users. It cuts latency for far-away users and takes load off the origin (S3 or the ALB).

3. **Security group vs WAF?**
   A security group filters by IP, port and protocol (layer 3/4). WAF reads HTTP requests (layer 7) and blocks SQL injection, XSS, bots and floods. Use both.

4. **ALB vs NLB vs API Gateway?**
   ALB is layer 7 and routes HTTP by path/host (most web apps). NLB is layer 4 for TCP/UDP, extreme performance and static IPs. API Gateway is a managed API front door with auth, throttling and versioning, often with Lambda.

5. **How does a private server download updates if it has no public IP?**
   Through a NAT Gateway in a public subnet. It allows outbound connections only; the internet can't start a connection in.

6. **How should the backend get database passwords and AWS access?**
   An IAM role for AWS permissions (no access keys), and Secrets Manager for passwords, fetched at runtime with rotation.

7. **EC2 vs ECS/Fargate vs EKS vs Lambda: how do you choose?**
   By control vs management: EC2 for full control, ECS/Fargate for simple managed containers, EKS when you need Kubernetes, Lambda for event-driven short jobs where you pay only while code runs.

8. **RDS vs Aurora vs DynamoDB?**
   RDS: managed relational DB (MySQL/PostgreSQL). Aurora: AWS's MySQL/PostgreSQL-compatible engine with better performance and availability. DynamoDB: NoSQL key-value at any scale with no joins.

9. **What is cache invalidation and how do you handle it?**
   The cache holds old data after the database changes. Handle it with a TTL so entries expire, and by deleting or updating the cache key when the data is written.

10. **Why not store images in the database?**
    Binary files bloat the database and slow backups and queries. Store them in S3 and keep only the path in the database; serve public files through CloudFront and private ones with pre-signed URLs.

11. **SQS standard queue delivered a message twice. How do you avoid sending two emails?**
    Make the worker idempotent: record processed order IDs and skip ones already done. Or use a FIFO queue if exactly-once processing is required.

12. **What is a Dead Letter Queue?**
    A separate queue where messages go after failing N times, so one bad message doesn't block workers and can be inspected and replayed later.

13. **SQS vs SNS vs EventBridge?**
    SQS: queue, one message to one consumer. SNS: pub/sub, one message to many subscribers (fan-out). EventBridge: event bus that routes events to targets by rules.

14. **How do you safely add an AI chat that can change a user's address?**
    The model (Bedrock) only interprets intent. The application checks authentication and authorization and makes the change through a limited set of exposed tools; the model never writes to the database directly.

15. **Describe a CI/CD pipeline for containers on AWS.**
    Push to Git → pipeline (GitHub Actions or CodePipeline) runs tests → builds a Docker image (CodeBuild) → pushes to ECR with a version tag → deploys to ECS/EKS with a rolling update.

16. **Why Infrastructure as Code?**
    Changes are reviewed in PRs, tracked in Git, repeatable across environments and recoverable: you can rebuild everything from code.

17. **CloudWatch vs X-Ray vs CloudTrail vs Config?**
    CloudWatch: metrics, logs and alarms. X-Ray: traces one request across services to find the slow part. CloudTrail: audit log of API calls (who did what). Config: resource configuration history and compliance rules.

18. **Orders take 5 seconds instead of 300 ms. How do you find the cause?**
    Check CloudWatch for latency, errors, CPU and queue depth to confirm the problem, then use X-Ray traces to see which downstream call (for example, the payment API) takes most of the time, then read that service's logs.
