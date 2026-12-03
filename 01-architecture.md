# 01. Kubernetes Architecture

Kubernetes (K8s) is a container orchestrator. You declare the **desired state** (for example "run 3 copies of this app"), and Kubernetes keeps working to make the **actual state** match it.

## Big picture

```
                    ┌────────────────────── Control Plane ──────────────────────┐
 kubectl / CI  ───► │  kube-apiserver ◄──► etcd                                   │
                    │       ▲                                                     │
                    │       ├── kube-scheduler                                    │
                    │       ├── kube-controller-manager                           │
                    │       └── cloud-controller-manager (cloud only)             │
                    └───────────────────────────┬─────────────────────────────────┘
                                                │
              ┌─────────────────────────────────┼──────────────────────────┐
              ▼                                 ▼                          ▼
      ┌──── Worker Node 1 ────┐        ┌──── Worker Node 2 ────┐     ┌── Node N ──┐
      │ kubelet               │        │ kubelet               │     │    ...     │
      │ kube-proxy            │        │ kube-proxy            │     │            │
      │ container runtime     │        │ container runtime     │     │            │
      │ [Pod] [Pod] [Pod]     │        │ [Pod] [Pod]           │     │            │
      └───────────────────────┘        └───────────────────────┘     └────────────┘
```

## Control plane components

| Component | Role |
|-----------|------|
| **kube-apiserver** | Front door of the cluster. Every request (kubectl, kubelet, controllers) goes through it. Handles authentication, authorization, admission control and validation. The only component that talks to etcd. |
| **etcd** | Distributed key-value store holding all cluster state. If you lose etcd you lose the cluster, so back it up. Uses the Raft consensus algorithm, so run 3 or 5 members for HA. |
| **kube-scheduler** | Watches for Pods with no node assigned and picks a node. Two phases: **filter** (nodes that can run it: resources, taints, affinity) then **score** (rank the remaining nodes). |
| **kube-controller-manager** | Runs control loops: Node, Deployment/ReplicaSet, Job, EndpointSlice, ServiceAccount controllers etc. Each loop compares desired vs actual and corrects. |
| **cloud-controller-manager** | Integrates with the cloud provider: creates load balancers, manages node lifecycle, routes. Absent on bare metal and local clusters. |

## Worker node components

| Component | Role |
|-----------|------|
| **kubelet** | Agent on every node. Registers the node, watches the API server for Pods assigned to it, tells the container runtime to start/stop containers, runs liveness/readiness/startup probes, and reports Pod and node status back. It manages only containers created through Kubernetes. |
| **kube-proxy** | Maintains network rules (iptables or IPVS) so traffic to a Service IP reaches a healthy backend Pod. Some CNIs (Cilium) can replace it. |
| **Container runtime** | Actually runs containers. Must implement the **CRI** (Container Runtime Interface): containerd or CRI-O. Docker Engine as a runtime was removed in v1.24 (dockershim). Docker-built images still work fine because they follow the OCI image standard. |

### What the kubelet does, step by step

1. Registers the node with the API server.
2. Watches for Pod specs assigned to its node.
3. Calls the runtime over CRI to pull images and start containers.
4. Mounts volumes (through CSI) and injects ConfigMaps/Secrets.
5. Runs probes and restarts containers per the Pod's `restartPolicy`.
6. Sends heartbeats (node `Lease` objects) and status updates.
7. Evicts Pods if the node is under resource pressure.

**Static Pods:** kubelet can run Pods directly from manifest files in `/etc/kubernetes/manifests`. kubeadm uses this to run the control plane components themselves.

## Add-ons (usually installed alongside)

- **CoreDNS**: cluster DNS
- **CNI plugin**: Pod networking (Calico, Cilium, Flannel)
- **Metrics Server**: resource metrics for `kubectl top` and HPA
- **Ingress controller**: for example NGINX
- **Dashboard**, logging and monitoring agents

## Request flow: `kubectl apply -f deployment.yaml`

1. kubectl sends the manifest to the **API server** (authN, authZ, admission, validation).
2. API server stores the Deployment in **etcd**.
3. **Deployment controller** creates a ReplicaSet; **ReplicaSet controller** creates Pod objects (unscheduled).
4. **Scheduler** assigns each Pod to a node.
5. **kubelet** on that node sees the Pod, asks the runtime to pull the image and start containers.
6. kubelet reports status; API server updates etcd.
7. **Endpoint controller** adds ready Pods behind the Service; **kube-proxy** updates rules.

## Key ideas

- **Declarative**: you describe what you want in YAML; controllers reconcile.
- **API-driven**: everything is an API object (Pod, Service, Deployment, ...).
- **Watch-based**: components watch the API server instead of polling each other.
- **Labels and selectors** link objects together (Service to Pods, ReplicaSet to Pods).
- **Every object** has `apiVersion`, `kind`, `metadata`, `spec` (desired) and `status` (actual).
