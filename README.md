# Kubernetes Notes

My study notes on Kubernetes: architecture, workloads, networking, storage, security and day-to-day `kubectl`. Written while learning, kept as a reference for building with Kubernetes.

## Contents

| # | Topic | What's inside |
|---|-------|---------------|
| 01 | [Architecture](01-architecture.md) | Control plane, worker node, kubelet, kube-proxy, how a request flows |
| 02 | [Cluster types & setup](02-cluster-types.md) | Local, self-managed, managed (EKS/AKS/GKE), HA, namespaces, contexts |
| 03 | [Workloads](03-workloads.md) | Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, probes, scheduling |
| 04 | [Networking](04-networking.md) | Pod network, Services, DNS, Ingress, NetworkPolicy, CNI |
| 05 | [Storage](05-storage.md) | Volumes, PV, PVC, StorageClass, StatefulSet storage |
| 06 | [Config & Security](06-config-security.md) | ConfigMap, Secret, RBAC, ServiceAccount, resource limits |
| 07 | [kubectl cheat sheet](07-kubectl-cheatsheet.md) | Commands, with outdated flags corrected |
| 08 | [Troubleshooting](08-troubleshooting.md) | Common pod states and debug flow |
| 09 | [Commands reference](09-commands-reference.md) | Every command by stage (set up, deploy, operate, troubleshoot, administer) with descriptions |

## Learning path

1. Docker basics (images, containers, volumes, networking)
2. Kubernetes architecture, Pods, Deployments, Services
3. ConfigMaps, Secrets, volumes, Ingress
4. RBAC, probes, resource limits, autoscaling
5. Helm, CI/CD, monitoring (next)

## Hands-on practice

- [ ] Local cluster with kind or minikube
- [ ] Deploy nginx with a Deployment and expose it with a Service
- [ ] Rolling update and rollback
- [ ] ConfigMap and Secret injected into a Pod
- [ ] PVC mounted into a Pod, data survives Pod deletion
- [ ] Ingress with path-based routing
- [ ] NetworkPolicy to block traffic between namespaces
- [ ] HPA scaling under load

Add links to your YAML files and screenshots here as you finish each one. That is what turns notes into proof of work.
