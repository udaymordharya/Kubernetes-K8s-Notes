# 04. Networking

## The four rules of the Kubernetes network model

1. Every Pod gets its own IP.
2. Pods can reach all other Pods **without NAT**, across nodes.
3. Agents on a node (kubelet) can reach all Pods on that node.
4. Containers in the same Pod share the network namespace (talk over `localhost`).

The **CNI plugin** implements this.

## CNI plugins

| Plugin | Notes |
|--------|-------|
| **Flannel** | Simple overlay (VXLAN). No NetworkPolicy support |
| **Calico** | Routing (BGP) or overlay; strong NetworkPolicy support |
| **Cilium** | eBPF based; policies, observability, can replace kube-proxy |
| **AWS VPC CNI** | Pods get real VPC IPs (EKS) |
| **Azure CNI** | Pods get VNet IPs (AKS) |

## Types of communication

| Traffic | How |
|---------|-----|
| Container to container (same Pod) | `localhost` |
| Pod to Pod | Pod IP (but IPs change, so don't use directly) |
| Pod to Service | Service ClusterIP or DNS name |
| External to Service | NodePort, LoadBalancer, Ingress / Gateway API |

## Services

A Service gives a **stable virtual IP and DNS name** to a changing set of Pods chosen by a label selector. Only **ready** Pods receive traffic.

| Type | Reachable from | Notes |
|------|----------------|-------|
| **ClusterIP** (default) | Inside the cluster | Internal services |
| **NodePort** | `<NodeIP>:<30000-32767>` | Opens a port on every node. Mostly for testing |
| **LoadBalancer** | Internet via cloud LB | Builds on NodePort; one LB per Service (costly) |
| **ExternalName** | Inside cluster | DNS CNAME to an external hostname |
| **Headless** (`clusterIP: None`) | Inside cluster | No virtual IP; DNS returns Pod IPs. Used by StatefulSets |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80          # Service port
      targetPort: 80    # container port
```

How it works: Service selector → **EndpointSlices** (list of ready Pod IPs) → **kube-proxy** programs iptables/IPVS rules on each node that load-balance the ClusterIP to those Pods.

## DNS (CoreDNS)

- Service: `<svc>.<namespace>.svc.cluster.local` (within the same namespace just `<svc>`)
- Headless StatefulSet Pod: `<pod>.<svc>.<namespace>.svc.cluster.local`
- Debug: `kubectl run tmp --rm -it --image=busybox -- nslookup web`

## Ingress

Layer 7 (HTTP/HTTPS) routing from outside to Services. Needs an **Ingress controller** (NGINX, Traefik, HAProxy, cloud ALB) because the Ingress object alone does nothing. One load balancer can serve many hosts and paths, and can terminate TLS.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  tls:
    - hosts: [example.com]
      secretName: example-tls
  rules:
    - host: example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service: { name: api, port: { number: 80 } }
          - path: /
            pathType: Prefix
            backend:
              service: { name: web, port: { number: 80 } }
```

**Gateway API** is the newer, more expressive successor to Ingress (Gateway, HTTPRoute objects, role-oriented).

## NetworkPolicy

By default all Pods can talk to all Pods. A NetworkPolicy restricts that (needs a CNI that enforces it, such as Calico or Cilium).

```yaml
# Default deny all ingress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
# Allow only frontend Pods to reach the db on 5432
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-db
spec:
  podSelector:
    matchLabels: { app: db }
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: frontend }
      ports:
        - port: 5432
```

## Service mesh (awareness)

Istio, Linkerd: sidecar or ambient proxies giving mTLS, retries, traffic splitting and observability between services. Learn after the basics.

## Port forwarding for debugging

```bash
kubectl port-forward svc/web 8080:80
kubectl port-forward pod/web-abc 8080:80
```
