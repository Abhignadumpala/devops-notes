# SSH into Private Servers Through a Bastion Host (and SSM)

[← AWS Networking](../README.md) · [All notes](../../README.md)

> **In short:** Private servers have no public IP, so we can't SSH to them from our laptop. We SSH into a **bastion host** in the public subnet first, then jump from it to the private server's **private IP**. With `ssh -J` it's one command, and the key never leaves the laptop. Many companies now use **SSM Session Manager** instead: no port 22, no keys.

## Table of Contents

1. [What is a bastion host?](#1-what-is-a-bastion-host)
2. [Security groups](#2-security-groups)
3. [Way 1: two hops](#3-way-1-two-hops)
4. [Way 2: one command with -J (ProxyJump)](#4-way-2-one-command-with--j-proxyjump)
5. [With a key pair: never copy the key to the bastion](#5-with-a-key-pair-never-copy-the-key-to-the-bastion)
6. [Shortcut: ~/.ssh/config](#6-shortcut-sshconfig)
7. [The modern way: SSM Session Manager](#7-the-modern-way-ssm-session-manager)
8. [Troubleshooting](#troubleshooting)
9. [Interview questions](#interview-questions)

---

## 1. What is a bastion host?

![SSH through a bastion host](images/01-bastion-ssh.svg)

**Definition:** A **bastion host** (also called a **jump server**) is a small, hardened EC2 server in the **public subnet**. It's the only server that accepts SSH from outside, and only from trusted IPs. Admins SSH into it first, then from it into private servers using their private IPs. Example: bastion `54.12.34.56` (public) → catalogue `10.0.11.25` (private).

- Private servers have no public IP, so the laptop can't reach them directly.
- The bastion is in the same VPC, so it **can** reach their private IPs.
- So: laptop → bastion (public IP) → private server (private IP).

**Real-life analogy:** a building's reception desk. Visitors can't walk straight into an office; they sign in at reception, and from there they're taken to the office.

```
 Laptop ──ssh (public IP)──► Bastion (public subnet)
                                │
                                └──ssh (private IP)──► app / DB server (private subnet)
```

> **One-liner:** A bastion is a jump server in the public subnet; we SSH to it, then to private servers by their private IPs.

## 2. Security groups

**Definition:** Two rules make the bastion safe: only **your IP** can reach the bastion, and private servers accept SSH **only from the bastion's security group**.

| Security group | Inbound rule |
|---|---|
| `bastion-sg` | 22 from **your IP only** (`<your-ip>/32`), never `0.0.0.0/0` |
| `private-server-sg` | 22 from **`bastion-sg`** (SG ID, not an IP range) |

## 3. Way 1: two hops

**Definition:** The simple way: open an SSH session on the bastion, then open a second SSH session from there.

SSH into the bastion with its public IP:

```bash
ssh ec2-user@<bastion-public-ip>
```

From the bastion, SSH into the private server with its private IP:

```bash
ssh ec2-user@<private-ip>
```

**Expected:** the prompt changes to the private server's hostname ✅. If your image uses password login, you type the password twice (once per hop).

## 4. Way 2: one command with -J (ProxyJump)

**Definition:** `-J` (ProxyJump) tells SSH to go through the bastion automatically. You type one command on your laptop and land straight on the private server.

Jump through the bastion to the private server in one command:

```bash
ssh -J ec2-user@<bastion-public-ip> ec2-user@<private-ip>
```

| Part | Meaning |
|---|---|
| `-J ec2-user@<bastion-public-ip>` | First hop: the bastion |
| `ec2-user@<private-ip>` | Final target, reached from the bastion |

> **One-liner:** `ssh -J bastion target` jumps through the bastion in one command.

## 5. With a key pair: never copy the key to the bastion

**Definition:** Real projects log in with **key pairs**, not passwords. **Never copy your `.pem` key onto the bastion**: if the bastion is hacked, the attacker gets the key to every server. Keep the key on your laptop and use one of these two ways.

**Option A: ProxyJump** (the key stays on your laptop)

Add the key to your laptop's SSH agent, so both hops can use it:

```bash
ssh-add mykey.pem
```

Jump to the private server through the bastion:

```bash
ssh -J ec2-user@<bastion-public-ip> ec2-user@<private-ip>
```

**Option B: agent forwarding** (`-A`)

Add the key to your laptop's SSH agent:

```bash
ssh-add mykey.pem
```

SSH into the bastion and let it borrow your key for the next hop:

```bash
ssh -A ec2-user@<bastion-public-ip>
```

From the bastion, SSH into the private server (it uses your laptop's key):

```bash
ssh ec2-user@<private-ip>
```

| | Copy `.pem` to bastion ❌ | ProxyJump ✅ | Agent forwarding (`-A`) |
|---|---|---|---|
| Key on bastion disk | Yes | No | No |
| If bastion is hacked | Attacker has your key | Safe | Attacker can use your agent only while you're logged in |
| Best choice | Never | **Yes** | OK |

## 6. Shortcut: ~/.ssh/config

**Definition:** `~/.ssh/config` on your laptop saves the hosts, users and jump settings, so you type a short name instead of the full command.

Open the SSH config file:

```bash
vim ~/.ssh/config
```

```
Host bastion
    HostName <bastion-public-ip>
    User ec2-user

Host catalogue
    HostName <catalogue-private-ip>
    User ec2-user
    ProxyJump bastion
```

SSH into the private catalogue server through the bastion:

```bash
ssh catalogue
```

## 7. The modern way: SSM Session Manager

**Definition:** **AWS Systems Manager (SSM) Session Manager** opens a shell on an EC2 server through AWS itself. The **SSM agent** on the server connects out to AWS, so you need **no bastion, no port 22 and no keys**. Who can log in is controlled by **IAM**, and every session can be logged.

- Give the instance an IAM role with the `AmazonSSMManagedInstanceCore` policy.
- The server needs outbound HTTPS (NAT Gateway or VPC endpoints for SSM).
- Install the Session Manager plugin for the AWS CLI on your laptop.

Open a shell on the private server by its instance ID:

```bash
aws ssm start-session --target <instance-id>
```

| | Bastion host | SSM Session Manager |
|---|---|---|
| Extra server | Yes (cost + patching) | No ✅ |
| Port 22 open | Yes, from your IP | No ✅ |
| Keys to manage | Yes | No, IAM ✅ |
| Session logs | Manual | Built in (CloudWatch / S3) ✅ |
| Works without AWS CLI/IAM | ✅ Plain SSH | Needs IAM + plugin |

> **One-liner:** SSM Session Manager replaces the bastion: no open ports, no keys, IAM-controlled and logged.

---

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `Connection timed out` to the bastion | `bastion-sg` doesn't allow 22 from your current IP (home IP changed) | Update the rule to your current `<your-ip>/32` |
| `Connection timed out` from bastion to private server | `private-server-sg` doesn't allow 22 from `bastion-sg` | Add inbound 22 with source = `bastion-sg` |
| `Permission denied (publickey)` on the second hop | Key not in the agent, or wrong key | `ssh-add mykey.pem`, check with `ssh-add -l` |
| `UNPROTECTED PRIVATE KEY FILE!` | `.pem` permissions too open | `chmod 400 mykey.pem` |
| SSM: `TargetNotConnected` | No IAM role, or no outbound HTTPS from the server | Attach `AmazonSSMManagedInstanceCore`, check NAT / VPC endpoints |

---

## Interview questions

### ⭐ Very Important

1. **How do you connect to a server in a private subnet?**
   Through a bastion host in the public subnet. The bastion allows SSH only from our office/VPN IP; private servers allow SSH only from the bastion's security group. We use `ssh -J ec2-user@bastion ec2-user@private-ip`, so the key never leaves our laptop. Many teams now use SSM Session Manager instead: no port 22, no keys, IAM access and full session logs.

### Other Questions

1. **What is a bastion host?**
   A small, hardened server in the public subnet that is the only SSH entry point into the VPC; from it you SSH to private servers by private IP.

2. **Why shouldn't you copy your private key to the bastion?**
   If the bastion is hacked, the attacker gets the key to every server. Use ProxyJump (`-J`) or agent forwarding (`-A`) instead.

3. **What does `ssh -J` do?**
   It jumps through one server (the bastion) to reach another in one command, with the key staying on your laptop.

4. **Bastion vs SSM Session Manager?**
   Bastion = extra server, port 22 open, keys to manage. SSM = no extra server, no open ports, IAM-controlled and logged. SSM is the modern default on AWS.
