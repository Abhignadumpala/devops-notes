# Public Traffic to Private Apps: ALB in Public Subnets, Apps and DBs in Private Subnets

[← AWS Networking](../README.md) · [All notes](../../README.md)

> **In short:** In real projects, app servers and databases sit in **private subnets** with no public IP. Only the **ALB** (and the NAT Gateway) sit in **public subnets**. Users reach the ALB, and the ALB forwards the request to the apps' **private IPs**. This is the standard production design on AWS.

## Table of Contents

1. [Public subnet vs private subnet](#1-public-subnet-vs-private-subnet)
2. [Why keep apps private?](#2-why-keep-apps-private)
3. [How public traffic reaches a private app](#3-how-public-traffic-reaches-a-private-app)
4. [What goes where](#4-what-goes-where)
5. [Security groups: chain the tiers](#5-security-groups-chain-the-tiers)
6. [ALB in vs NAT out](#6-alb-in-vs-nat-out)
7. [The setup, step by step](#7-the-setup-step-by-step)
8. [My RoboShop lab vs production](#8-my-roboshop-lab-vs-production)
9. [Interview questions](#interview-questions)

---

## 1. Public subnet vs private subnet

**Definition:** A **public subnet** is a subnet whose route table sends internet traffic (`0.0.0.0/0`) to an **Internet Gateway**, so its servers can have public IPs and be reached from the internet. A **private subnet** has **no route to the Internet Gateway**, so nobody on the internet can reach its servers, even if they know the IP. Example: ALB in `10.0.1.0/24` (public), catalogue server `10.0.11.25` in `10.0.11.0/24` (private).

| | Public subnet | Private subnet |
|---|---|---|
| Route `0.0.0.0/0` → | Internet Gateway | NAT Gateway (outbound only) |
| Public IP | Yes | No |
| Reachable from internet | ✅ Yes | ❌ No |

> **One-liner:** The route table decides it: a route to the Internet Gateway makes a subnet public; no such route makes it private.

## 2. Why keep apps private?

**Definition:** Users need to reach the **app**, not the **servers** it runs on. Every server with a public IP is a door that bots can scan and attack. So we keep servers private and give users **one guarded entry point**: the load balancer.

- Bots start scanning and brute-forcing new public IPs within minutes.
- One wrong security group rule (like `3306` open to `0.0.0.0/0`) would expose a public database.
- In a private subnet there's no route from the internet at all, so even a wrong rule doesn't expose it.

**Real-life analogy:** a bank. Customers come in through **one front door** with a guard (the ALB). The vault and back offices (apps and DB) have **no door to the street**.

| Apps in public subnet ❌ | Apps in private subnet ✅ |
|---|---|
| Every server can be scanned | Only the ALB faces the internet |
| 10 servers = 10 doors to guard | One door: add WAF, HTTPS and logs on the ALB |
| One SG mistake exposes a server | No internet route, so two layers of protection |
| Fails compliance checks (PCI-DSS: no internet-facing DB) | Meets them |

What the ALB adds on top of security:

| Benefit | Meaning |
|---|---|
| **Load balancing** | Spreads users over many private servers |
| **Health checks** | A dead server stops getting traffic |
| **Autoscaling** | New servers join the target group automatically |
| **HTTPS in one place** | Certificate (ACM) lives on the ALB only |

> **One-liner:** Users need the app, not the servers; keep servers private and expose only the ALB.

## 3. How public traffic reaches a private app

![Public traffic to private apps](images/01-public-traffic-to-private-apps.svg)

**Definition:** An **internet-facing ALB** lives in the public subnets and has a public DNS name. Its **target group** holds the **private IPs** of the app servers. The ALB receives the user's request and forwards it to one healthy target inside the VPC.

```
 User ──► Route 53 (abhignadevops.store, Alias record)
             │
             ▼
 ┌──────────── Public subnets ─────────────┐
 │  Internet-facing ALB       NAT Gateway  │
 └──────┬──────────────────────────────────┘
        │ target group = frontend private IPs
 ┌──────▼──────── Private app subnets ──────────┐
 │  frontend (nginx)                            │
 │     │ /api/*                                 │
 │     ▼                                        │
 │  internal ALB ──► catalogue · user · cart …  │
 └──────┬───────────────────────────────────────┘
        ▼
 ┌────────────── Private DB subnets ────────────┐
 │  MongoDB · MySQL · Redis · RabbitMQ          │
 └──────────────────────────────────────────────┘
```

**Internal ALB** = an ALB with no public access, living in private subnets. Services inside the VPC use it to talk to each other with load balancing (frontend → backends).

> **One-liner:** The internet-facing ALB in the public subnets forwards requests to a target group of private IPs.

## 4. What goes where

**Definition:** Put a resource in a public subnet **only if it must talk to the internet directly**. Everything else goes private.

| Public subnets | Private app subnets | Private DB subnets |
|---|---|---|
| Internet-facing **ALB** | Frontend (Nginx) | MongoDB, MySQL (or RDS) |
| **NAT Gateway** | Backend apps (catalogue, user, cart…) | Redis (or ElastiCache) |
| **Bastion host** (optional) | Internal ALB | RabbitMQ |
| | EKS worker nodes | |

> Even the frontend (Nginx) is private. Only the ALB faces users.

## 5. Security groups: chain the tiers

**Definition:** Each tier's security group allows traffic **only from the security group of the tier in front of it**, not from IP ranges. So if one tier is attacked, the attacker still can't jump straight to the database.

| Security group | Inbound rule |
|---|---|
| `alb-sg` | 443 (and 80) from `0.0.0.0/0` |
| `frontend-sg` | 80 from `alb-sg` only |
| `backend-sg` | 8080 from `frontend-sg` / internal ALB SG only |
| `db-sg` | 27017 / 3306 / 6379 from `backend-sg` only |

```
 internet ─443─► alb-sg ─80─► frontend-sg ─8080─► backend-sg ─3306─► db-sg
```

> **One-liner:** Chain security groups by SG ID: ALB → frontend → backend → DB.

## 6. ALB in vs NAT out

**Definition:** The **ALB** lets traffic **in** from the internet to private apps. The **NAT Gateway** lets private servers go **out** to the internet (updates, packages, external APIs) but never lets anyone come in. People often mix them up.

| | ALB | NAT Gateway |
|---|---|---|
| Direction | Internet → **into** private | Private → **out to** internet |
| Who starts the connection | The user | The private server |
| Used for | Serving the app | `dnf install`, pulling images, calling APIs |
| Lives in | Public subnets | Public subnet |

> **One-liner:** ALB brings users in; NAT lets private servers go out; neither lets the internet reach a server directly.

## 7. The setup, step by step

**Definition:** The order in which we build this on AWS (by console, Terraform or CloudFormation).

| # | Step | Detail |
|---|---|---|
| 1 | Create the **VPC** | e.g. `10.0.0.0/16` |
| 2 | Create subnets in **2 AZs** | 2 public, 2 private app, 2 private DB (ALB needs at least 2 AZs) |
| 3 | Attach an **Internet Gateway** | Public route table: `0.0.0.0/0 → IGW` |
| 4 | Create a **NAT Gateway** in a public subnet | Private route table: `0.0.0.0/0 → NAT` |
| 5 | Launch servers in **private subnets**, no public IP | Usually through an **Auto Scaling Group** |
| 6 | Create a **target group** | Register the private instances (ASG does it automatically) |
| 7 | Create the **internet-facing ALB** in the public subnets | HTTPS listener with an ACM certificate → target group |
| 8 | Set the **security groups** | Chain them as in section 5 |
| 9 | **Route 53** | Alias record for the domain → ALB (never a server IP) |

## 8. My RoboShop lab vs production

In my RoboShop labs (shell script and Ansible), I created servers with no `--subnet-id`, so AWS used the **default VPC**, whose subnets are all **public**. Every server had a public IP. Only the DNS records were different: the domain pointed to the frontend's **public IP**, and backends and DBs pointed to **private IPs**. Security groups did all the protecting.

| | My RoboShop lab | Production |
|---|---|---|
| VPC | Default VPC | Custom VPC |
| Frontend | Public subnet, public IP | Private subnet, behind the ALB |
| Backends + DBs | Public subnet, public IP (SG protected) | Private subnets, no public IP |
| Entry point | Frontend's public IP in Route 53 | ALB (Alias record) |
| Frontend → backends | Nginx `proxy_pass` to private IPs (reverse proxy) ✅ same idea | Nginx → internal ALB |
| Admin SSH | Public IP of each server | [Bastion or SSM](../02-ssh-private-servers-via-bastion/README.md) |
| Protection layers | 1 (security groups) | 2 (no internet route + security groups) |

---

## Interview questions

### ⭐ Very Important

1. **How do you send public traffic to apps running in a private subnet?** *(mock interview)*
   We don't expose private servers directly. We put an **internet-facing ALB in the public subnets** and register the private instances in a **target group**. The ALB takes the user's request and forwards it to their private IPs. The app SG allows traffic only from the ALB's SG, and the DB SG only from the app SG. For outbound traffic like package updates, private servers use a **NAT Gateway**. For admin access we use a **bastion or SSM**. In my RoboShop lab, the frontend Nginx did the same job as a reverse proxy, forwarding `/api/*` to the backends' private IPs.

2. **Why put apps in private subnets at all?**
   Users need the app, not the servers. Private servers can't be scanned or reached from the internet, so the only public thing is the ALB. There we add HTTPS, WAF and logs, and we also get load balancing, health checks and autoscaling.

### Other Questions

1. **What makes a subnet public or private?**
   Its route table: a `0.0.0.0/0` route to an Internet Gateway makes it public. Private subnets route `0.0.0.0/0` to a NAT Gateway (outbound only) or nowhere.

2. **What sits in a public subnet in production?**
   Only the internet-facing ALB, the NAT Gateway, and optionally a bastion host. Apps, frontend and databases are private.

3. **ALB vs NAT Gateway?**
   ALB = inbound, users → private apps. NAT = outbound, private servers → internet. NAT never lets a connection in.

4. **What is an internal ALB?**
   An ALB with no public access, in private subnets, used by services inside the VPC to call each other with load balancing.

5. **Why do we need subnets in at least 2 AZs?**
   An ALB needs 2 AZs, and if one AZ goes down, servers in the other AZ keep the app running.
