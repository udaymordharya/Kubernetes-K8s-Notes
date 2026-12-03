# 02. Cluster Types & Setup

## Cluster types

| Type | Examples | Control plane managed by | Use for |
|------|----------|--------------------------|---------|
| **Local / dev** | minikube, kind, k3d, Docker Desktop, MicroK8s | You (single machine) | Learning, testing manifests, CI |
| **Lightweight** | k3s, k0s | You | Edge, IoT, Raspberry Pi, small servers |
| **Self-managed** | kubeadm, kops, Kubespray | You | Full control, on-prem, learning internals |
| **Managed** | EKS (AWS), AKS (Azure), GKE (Google) | Cloud provider | Production without running etcd and the control plane |
| **Serverless nodes** | EKS Fargate, GKE Autopilot, AKS virtual nodes | Provider (including nodes) | Don't want to manage nodes at all |

### Single-node vs multi-node vs HA

- **Single node**: control plane and workloads on one machine. Dev only.
- **Multi-node**: one control plane node plus several workers. Fine for test environments.
- **HA control plane**: 3+ control plane nodes behind a load balancer, with etcd either stacked on them or external. Needed for production.

### Managed vs self-managed

| | Managed (EKS/AKS/GKE) | Self-managed (kubeadm) |
|---|---|---|
| Control plane upgrades and patching | Provider | You |
| etcd backups | Provider | You |
| Cost | Control plane fee (EKS) plus nodes | Just the machines |
| Control | Limited | Full |
| Good for | Most production workloads | Learning, on-prem, special requirements |

## Namespaces

Logical partitions inside one cluster, used for teams, environments or apps.

- Default ones: `default`, `kube-system`, `kube-public`, `kube-node-lease`
- Names of resources must be unique **within** a namespace, not across the cluster
- Used to apply **ResourceQuotas**, **LimitRanges**, **RBAC** and **NetworkPolicies** per group
- Not namespaced: Nodes, PersistentVolumes, StorageClasses, ClusterRoles, Namespaces themselves

```bash
kubectl create namespace dev
kubectl get pods -n dev
kubectl get pods -A          # all namespaces
```

## Contexts and kubeconfig

A **context** = cluster + user + namespace. Stored in `~/.kube/config` (override with `KUBECONFIG`).

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <name>
kubectl config set-context --current --namespace=dev   # set default namespace
```

Helper tools: `kubectx` (switch context), `kubens` (switch namespace), `k9s` (terminal UI).

## Quick start options

```bash
# kind (Kubernetes in Docker), good since I already use Docker
kind create cluster --name learn
kubectl cluster-info --context kind-learn

# minikube
minikube start
minikube dashboard

# kubeadm (self-managed, outline)
kubeadm init --pod-network-cidr=10.244.0.0/16
# install a CNI, then on workers:
kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>

# managed
eksctl create cluster --name demo --region ap-south-1 --nodes 2
az aks create --resource-group rg --name demo --node-count 2
az aks get-credentials --resource-group rg --name demo
```

## Upgrades (concept)

- Upgrade one minor version at a time (1.29 to 1.30, never skip)
- Order: control plane first, then nodes
- Nodes: `kubectl drain <node> --ignore-daemonsets`, upgrade, then `kubectl uncordon <node>`
- Use PodDisruptionBudgets so draining doesn't take down every replica
