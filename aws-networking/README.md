# AWS Networking

[← All notes](../README.md)

How traffic moves in and out of private subnets on AWS: the production setup and how admins reach private servers.

| # | Topic |
|---|---|
| [01](01-public-traffic-to-private-apps/README.md) | Public traffic to private apps: ALB in public subnets, apps and DBs in private subnets, SG chaining, ALB vs NAT, RoboShop lab vs production |
| [02](02-ssh-private-servers-via-bastion/README.md) | SSH into private servers through a bastion host: two hops, `ssh -J`, keys without copying, `~/.ssh/config`, SSM Session Manager |
