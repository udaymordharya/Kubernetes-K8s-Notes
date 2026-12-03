# 03. Workloads

## Pod

Smallest deployable unit. One or more containers that share a network namespace (same IP, `localhost`) and can share volumes. Pods are **ephemeral**: when they die they are replaced, not repaired, and the new one gets a new IP.

Multi-container patterns: **sidecar** (log shipper, proxy), **init container** (runs to completion before the app starts), **ambassador**, **adapter**.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Pod lifecycle phases: `Pending` → `Running` → `Succeeded` / `Failed` (plus `Unknown`).

## Controllers

| Object | Purpose | Notes |
|--------|---------|-------|
| **ReplicaSet** | Keeps N identical Pods running | You rarely create it directly |
| **Deployment** | Manages ReplicaSets; rolling updates and rollback | Default for stateless apps |
| **StatefulSet** | Stable identity (`db-0`, `db-1`), stable storage, ordered start/stop | Databases, Kafka, etc. Needs a headless Service |
| **DaemonSet** | One Pod per node (or matching nodes) | Log agents, monitoring, CNI |
| **Job** | Run to completion | Batch tasks, `backoffLimit`, `completions` |
| **CronJob** | Job on a schedule | Cron syntax |

## Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web          # must match template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 250m, memory: 256Mi }
          readinessProbe:
            httpGet: { path: /, port: 80 }
          livenessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 10
```

- **RollingUpdate**: replace Pods gradually (default). **Recreate**: kill all, then start new (downtime).
- Rollback: `kubectl rollout undo deployment/web`

## Probes

| Probe | Question | On failure |
|-------|----------|-----------|
| **startupProbe** | Has the app finished starting? | Keeps restarting; disables the other probes until it passes |
| **readinessProbe** | Can it serve traffic now? | Removed from Service endpoints (not restarted) |
| **livenessProbe** | Is it stuck or dead? | Container is restarted |

Methods: `httpGet`, `tcpSocket`, `exec`, `grpc`.

## Resource requests and limits

- **requests**: what the scheduler reserves for placement
- **limits**: the hard cap. Exceeding memory limit means **OOMKilled**; exceeding CPU limit means throttling
- QoS classes: **Guaranteed** (requests = limits), **Burstable**, **BestEffort** (none set; first to be evicted)
- CPU units: `1000m` = 1 core

## Autoscaling

| Type | Scales | Based on |
|------|--------|----------|
| **HPA** (Horizontal Pod Autoscaler) | Number of Pods | CPU, memory, custom metrics (needs Metrics Server) |
| **VPA** | Pod requests/limits | Observed usage |
| **Cluster Autoscaler / Karpenter** | Number of nodes | Pending Pods |

```bash
kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=80
```

## Scheduling controls

| Mechanism | What it does |
|-----------|--------------|
| `nodeSelector` | Simple label match on nodes |
| **Node affinity** | Richer rules (required/preferred) |
| **Pod affinity / anti-affinity** | Place near or away from other Pods (spread replicas across nodes) |
| **Taints** (on node) and **tolerations** (on Pod) | Node repels Pods unless they tolerate the taint |
| `topologySpreadConstraints` | Spread evenly across zones/nodes |
| `priorityClassName` | Who gets evicted or preempted first |

```bash
kubectl taint nodes node1 dedicated=gpu:NoSchedule
kubectl cordon node1       # mark unschedulable
kubectl drain node1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon node1
```

## Labels, selectors, annotations

- **Labels**: key/value used for selection (`app=web`, `env=prod`)
- **Annotations**: non-identifying metadata (tool hints, build info)
- Selectors: equality (`-l app=web`) and set-based (`-l 'env in (prod,test)'`)
