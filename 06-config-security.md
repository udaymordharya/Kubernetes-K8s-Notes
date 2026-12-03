# 06. Configuration & Security

## ConfigMap

Non-sensitive configuration, as key/value pairs or whole files.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: info
  app.properties: |
    mode=prod
```

Use it as env vars or mounted files:

```yaml
containers:
  - name: app
    image: myapp
    envFrom:
      - configMapRef: { name: app-config }
    volumeMounts:
      - name: cfg
        mountPath: /etc/app
volumes:
  - name: cfg
    configMap:
      name: app-config
```

- Env vars are read at container start (no live update). Mounted files update eventually (not when using `subPath`).

## Secret

For passwords, tokens, keys. Same usage pattern as ConfigMap.

```bash
kubectl create secret generic db-creds --from-literal=password='S3cret!'
kubectl create secret tls example-tls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred --docker-server=... --docker-username=... --docker-password=...
```

- Values are **base64 encoded, not encrypted**. Anyone who can read the Secret can decode it.
- Improve it with: etcd encryption at rest, tight RBAC, external managers (AWS Secrets Manager, Vault, External Secrets Operator, Sealed Secrets).
- **Never commit Secrets to GitHub.**

## RBAC (Role-Based Access Control)

| Object | Scope | Purpose |
|--------|-------|---------|
| **Role** | Namespace | Set of permissions (verbs on resources) |
| **ClusterRole** | Cluster | Same, cluster-wide or for non-namespaced resources |
| **RoleBinding** | Namespace | Gives a Role/ClusterRole to a user, group or ServiceAccount |
| **ClusterRoleBinding** | Cluster | Same, cluster-wide |

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
  - kind: User
    name: asha
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl auth can-i delete pods -n dev --as asha
```

## Authentication vs authorization vs admission

1. **Authentication**: who are you? (certs, tokens, OIDC)
2. **Authorization**: are you allowed? (RBAC)
3. **Admission control**: should this object be accepted or modified? (ResourceQuota, LimitRanger, Pod Security, validating/mutating webhooks, Kyverno/OPA Gatekeeper)

## ServiceAccount

Identity for Pods talking to the API server. Each namespace has a `default` one. Create dedicated ServiceAccounts with minimal RBAC per app. On cloud, link to cloud IAM (IRSA on EKS, Workload Identity on AKS/GKE).

## Pod security

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

**Pod Security Standards** (enforced by the Pod Security Admission via namespace labels): `privileged`, `baseline`, `restricted`.

## Quotas and limits per namespace

- **ResourceQuota**: caps total CPU/memory/object counts in a namespace
- **LimitRange**: default and min/max requests/limits per container

## Security checklist

- [ ] Least-privilege RBAC, no cluster-admin for apps
- [ ] Non-root containers, read-only filesystem
- [ ] NetworkPolicies (default deny)
- [ ] Image scanning, pinned image tags/digests, trusted registry
- [ ] Secrets outside Git, encryption at rest
- [ ] Keep Kubernetes version up to date
