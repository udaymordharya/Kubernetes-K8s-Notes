# 05. Storage

Container filesystems are ephemeral, so data disappears when the container restarts. Kubernetes volumes fix that.

## Volume types (in a Pod spec)

| Type | Lifetime | Use |
|------|----------|-----|
| **emptyDir** | Pod lifetime | Scratch space, sharing files between containers in a Pod |
| **hostPath** | Node | Reads node files. Avoid except for node agents; security risk |
| **configMap / secret** | Object | Mount config/credentials as files |
| **projected** | Pod | Combine several sources (service account token etc.) |
| **persistentVolumeClaim** | Beyond Pod | Durable storage (below) |

Docker comparison: `emptyDir` is like an anonymous volume, `hostPath` is like a bind mount, a PVC is like a named volume managed by the platform.

## Persistent storage: PV, PVC, StorageClass

```
Pod ──uses──► PVC ──binds to──► PV ──backed by──► real disk (EBS, Azure Disk, NFS, ...)
                       ▲
          StorageClass creates PVs on demand (dynamic provisioning)
```

| Object | Who creates it | Meaning |
|--------|----------------|---------|
| **PersistentVolume (PV)** | Admin, or provisioner automatically | A piece of storage in the cluster. Cluster-scoped |
| **PersistentVolumeClaim (PVC)** | Developer | A request for storage (size, access mode, class). Namespaced |
| **StorageClass** | Admin | Defines *how* to provision (provisioner, disk type, reclaim policy) |

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: standard
  resources:
    requests:
      storage: 5Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```

### Access modes

| Mode | Meaning |
|------|---------|
| **ReadWriteOnce (RWO)** | Read-write by one node (most block disks) |
| **ReadOnlyMany (ROX)** | Read-only by many nodes |
| **ReadWriteMany (RWX)** | Read-write by many nodes (NFS, EFS, Azure Files, CephFS) |
| **ReadWriteOncePod (RWOP)** | Read-write by a single Pod |

### Reclaim policy (what happens when the PVC is deleted)

- **Delete**: underlying disk is deleted (default for dynamic provisioning)
- **Retain**: PV and data are kept for manual recovery

### Volume binding

`volumeBindingMode: WaitForFirstConsumer` delays provisioning until a Pod is scheduled, so the disk is created in the same zone as the Pod.

## CSI (Container Storage Interface)

Standard plugin interface for storage vendors. Cloud and storage drivers (AWS EBS CSI, Azure Disk CSI, Ceph, Longhorn) install as CSI drivers. kubelet and the CSI driver handle attach, mount and unmount.

## StatefulSet storage

Use `volumeClaimTemplates` so each replica gets its own PVC (`data-db-0`, `data-db-1`). PVCs are **not** deleted when the StatefulSet is scaled down or deleted.

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests:
          storage: 10Gi
```

## Extras

- **VolumeSnapshot**: point-in-time snapshots through CSI
- **Volume expansion**: increase PVC size if the StorageClass has `allowVolumeExpansion: true`
- **Ephemeral generic volumes** and **CSI ephemeral volumes** for per-Pod provisioned scratch space
- Backup tools: Velero (cluster resources plus volumes)

## Commands

```bash
kubectl get pv,pvc
kubectl get storageclass
kubectl describe pvc data
```
