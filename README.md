# devops-notes
day to day devops notes of my learning

## Notes

Notes are grouped by topic. Each topic is a folder, with one subfolder per day.

### [DevOps Basics](devops-basics/README.md)

- [Day 1 - SDLC, Waterfall, Agile & Why DevOps](devops-basics/day-01-sdlc-agile-devops/README.md)

### [Linux](linux/README.md)

- [Day 2 - Cloud, AWS & Linux Introduction](linux/day-02-cloud-aws-linux-intro/README.md)
- [Day 3 - Linux Basics & Commands](linux/day-03-linux-basics/README.md)
- [Day 4 - Vim, User Management, Permissions & Sudo](linux/day-04-vim-users-permissions/README.md)
- [Day 5 - Key-Based Auth, Offboarding, Packages, Services, Network & Processes](linux/day-05-users-packages-services-processes/README.md)
- [Day 13 - Disk Management, Inodes & the Linux Directory Layout](linux/day-13-disk-management-inodes-linux-layout/README.md)

### [Web Architecture: 3-Tier Apps, Nginx, DNS & Databases](web-architecture/README.md)

- [Day 6 - 3-Tier Architecture & Databases](web-architecture/day-06-3-tier-architecture-databases/README.md)
- [Day 7 - Expense Project: Database, Backend & Frontend](web-architecture/day-07-3tier-nodejs-expense-app/README.md)
- [Day 8 - Nginx, Reverse Proxy, REST API, API Testing & HTTP Status Codes](web-architecture/day-08-nginx-proxy-api-status-codes/README.md)
- [Day 9 - DNS: Domains, Registrars & Route 53](web-architecture/day-09-dns-domains/README.md)
- [Day 10 - Databases: SQL, NoSQL, Caching & Message Queues](web-architecture/day-10-databases-sql-nosql-cache-queues/README.md)
- [Day 11 - Backend Deployment: Node.js vs Java vs Python vs Go](web-architecture/day-11-backend-deployment-languages/README.md)
- [Day 12 - Nginx: Reverse Proxy for a Multi-Service Backend](web-architecture/day-12-nginx-multi-service-reverse-proxy/README.md)

### [Shell Scripting](shell-scripting/README.md)

- [Day 14 - Shell Scripting and Version Control Basics](shell-scripting/day-14-shell-scripting-git-basics/README.md)
- [Day 15 - Shell Loops, Error Handling & AWS CLI](shell-scripting/day-15-shell-loops-error-handling-aws-cli/README.md)
- [Day 16 - RoboShop with Shell Scripts](shell-scripting/day-16-roboshop-shell-scripts/README.md)
- [Day 17 - RoboShop v2: Shared Code in common.sh](shell-scripting/day-17-roboshop-v2-common-functions/README.md)
- [Day 18 - Shell Script: Log Cleanup, Backup, Crontab & Disk Usage Alert](shell-scripting/day-18-shell-script-delete-old-logs/README.md)

### [Ansible](ansible/README.md)

- [Day 19 - Shell Script Disadvantages & Ansible Introduction](ansible/day-19-shell-disadvantages-ansible-intro/README.md)
- [Day 20 - Ansible Basics: How Ansible Works, Modules, Inventory, Playbooks & Variables](ansible/day-20-ansible-data-formats-yaml/README.md)
- [Day 21 - Ansible Facts, Config Order, Data Types, Conditions, Loops, Filters & Error Handling](ansible/day-21-ansible-facts-conditions-loops-filters/README.md)
- [Day 22 - Ansible vs Shell Script, command vs shell, and Creating EC2 + Route 53 Records with Ansible](ansible/day-22-ansible-shell-vs-ansible-aws-ec2-route53/README.md)
- [Day 23 - Ansible AWS Access, unarchive remote_src, App Deployment Steps & Managing Java Versions](ansible/day-23-ansible-aws-access-remote-src-deployment-java/README.md)
- [Day 24 - Background Jobs (nohup), Ansible Tags, Python venv & Ansible Roles](ansible/day-24-nohup-tags-venv-ansible-roles/README.md)
- [Day 25 - Ansible Vault & Handlers: Encrypting RoboShop V2 Secrets](ansible/day-25-ansible-vault-roboshop-v2/README.md)
- [Day 26 - Roles Recap, AWS Secrets Manager, include_role vs import_role, Dynamic Inventory & Parallelism (forks, serial)](ansible/day-26-secrets-manager-include-import-dynamic-inventory-parallelism/README.md)
- [Day 27 - Dynamic Inventory Recap](ansible/day-27-dynamic-inventory-recap/README.md)

### [Terraform](terraform/README.md)

- [Day 28 - Ansible vs Terraform & Terraform Intro](terraform/day-28-ansible-vs-terraform-terraform-intro/README.md)

### [Docker](docker/README.md)

- [Day 47 - Docker Intro: Bare Metal → VMs → Containers, Images, Containers & Dockerfile (FROM, RUN, CMD)](docker/day-47-docker-intro-images-containers-dockerfile/README.md)
- [Day 48 - Dockerfile Instructions (EXPOSE, ENV, COPY, ADD, ENTRYPOINT, USER, WORKDIR, ARG, ONBUILD) & RoboShop MongoDB + Catalogue on a Docker Network](docker/day-48-dockerfile-instructions-roboshop-containers/README.md)
- [Day 49 - Dockerfile Recap & LABEL, Docker Networks (bridge, host, overlay), Volumes & Docker Compose](docker/day-49-docker-networks-compose-volumes/README.md)
- [Day 50 - Docker Best Practices (Multi-Stage Builds, Non-Root User, Layer Caching, .dockerignore) & Docker Architecture](docker/day-50-docker-best-practices-multi-stage-architecture/README.md)

### [Kubernetes](kubernetes/README.md)

- [Day 51 - Docker's Limits, Why Kubernetes, EKS Workstation Setup, Spot Instances & Namespaces](kubernetes/day-51-docker-limits-kubernetes-intro-eks-workstation/README.md)
- [Day 52 - Pods, Labels & Annotations, Resource Limits, ConfigMaps & Secrets, Services, ReplicaSet](kubernetes/day-52-pods-labels-resources-configmap-secret-services-replicaset/README.md)
- [Day 53 - Sets (ReplicaSet, Deployment, DaemonSet, StatefulSet), Deployment & Rolling Update](kubernetes/day-53-sets-deployment-rolling-update/README.md)
- [Day 54 - Health Checks (Probes), Config Files from ConfigMaps, Volumes (EBS vs EFS vs S3, emptyDir, hostPath) & DaemonSet](kubernetes/day-54-probes-configmap-files-volumes-daemonset/README.md)
- [Day 55 - Persistent Storage: PV, PVC, StorageClass, EBS (Static & Dynamic) and EFS](kubernetes/day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md)
- [Day 56 - StatefulSet, Headless Service, Vertical vs Horizontal Scaling & HPA](kubernetes/day-56-statefulset-headless-service-hpa/README.md)

### [AWS Networking](aws-networking/README.md)

- [Public Traffic to Private Apps: ALB in Public Subnets, Apps and DBs in Private Subnets](aws-networking/01-public-traffic-to-private-apps/README.md)
- [SSH into Private Servers Through a Bastion Host (and SSM)](aws-networking/02-ssh-private-servers-via-bastion/README.md)

### [AWS Architecture](aws-architecture/README.md)

- [AWS Production Architecture End to End: From the Browser to Monitoring](aws-architecture/01-browser-to-production-monitoring/README.md)

## Projects

- [Ansible Lab - control node + 2 managed nodes on AWS, SSH keys & ansible.cfg, step by step from an empty account](ansible-lab-control-node-managed-nodes/README.md)
- [RoboShop - 3 tier microservices setup (MongoDB, Redis, MySQL, RabbitMQ, Nginx)](roboshop-docs/README.md)
- [RoboShop with Shell Scripts - project repo (AWS CLI + Bash automation)](https://github.com/Abhignadumpala/shellscript-roboshop-v1)
- [RoboShop Debugging Guide - which error → what to check (with diagrams)](roboshop-debugging-guide/README.md)
- [RoboShop Journey - manual → shell scripts → Git + CI/CD, every error and fix as one story](roboshop-journey/README.md)
- [RoboShop Traffic Flow - incoming & outgoing: which address goes in which file, SG rules, side by side for every server](roboshop-traffic-flow-incoming-outgoing/README.md)
- [Connection Check Commands - systemctl, ss -lntp, telnet, nc, curl -v, dig, journalctl: where to run each, what it checks, what each output means](connection-check-commands/README.md)
- [Network Commands - caller vs target, ss -lntp vs telnet side by side, ss -lntp vs ss -tnp, ip a / ip r / private vs public IP, old vs new commands, journalctl vs log files](network-commands/README.md)
