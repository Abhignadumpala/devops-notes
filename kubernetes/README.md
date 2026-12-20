# Kubernetes

[← All notes](../README.md)

Kubernetes notes, day by day. Each day is its own folder with a README, diagrams in `images/`, a hands-on lab and interview questions.

| Day | Topic |
|---|---|
| [Day 51](day-51-docker-limits-kubernetes-intro-eks-workstation/README.md) | Docker's limits · why Kubernetes · workstation (Docker, eksctl, kubectl, AWS CLI) · On-Demand vs Spot · first EKS cluster with `eksctl` · objects, `apiVersion` · namespaces |
| [Day 52](day-52-pods-labels-resources-configmap-secret-services-replicaset/README.md) | Pods · multi-container (sidecar) · labels & annotations · requests & limits · ConfigMap · Secret (encoding vs encryption) · Services (ClusterIP, NodePort, LoadBalancer) · ReplicaSet |
| [Day 53](day-53-sets-deployment-rolling-update/README.md) | Sets (ReplicaSet, Deployment, DaemonSet, StatefulSet) · old way of deploying vs Deployment · pod names · rolling update · rollback |
| [Day 54](day-54-probes-configmap-files-volumes-daemonset/README.md) | Health checks: startup, readiness, liveness probes · nginx.conf from a ConfigMap (volume + volumeMount) · kubectx & kubens · EBS vs EFS vs S3 · emptyDir · hostPath · DaemonSet · PV, PVC, StorageClass (intro) |
| [Day 55](day-55-persistent-storage-pv-pvc-storageclass-ebs-efs/README.md) | Secrets as volumes · storage team · PV, PVC, StorageClass · static vs dynamic provisioning · access modes · reclaim policy · EBS & EFS CSI drivers · EBS static & dynamic · EFS shared by pods · Deployment vs StatefulSet |
| [Day 56](day-56-statefulset-headless-service-hpa/README.md) | Why DB copies need their own disk · StatefulSet (fixed names, PVC per pod, ordered) · headless Service · Deployment vs StatefulSet · vertical vs horizontal scaling · HPA (metrics server, requests, probes) · k9s |
