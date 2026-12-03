# 08. Troubleshooting

## Debug flow

```
kubectl get pods            → what state?
kubectl describe pod <name> → check Events at the bottom
kubectl logs <name>         → app output (add --previous if crashing)
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl exec -it <name> -- sh
```

## Common Pod states

| State | Meaning | Check |
|-------|---------|-------|
| **Pending** | Not scheduled yet | `describe`: insufficient CPU/memory, taints, unbound PVC, nodeSelector mismatch |
| **ContainerCreating** | Image pulling or volume mounting | Slow pull, CSI mount errors, missing ConfigMap/Secret |
| **ImagePullBackOff / ErrImagePull** | Can't pull image | Typo in image/tag, private registry needs `imagePullSecrets` |
| **CrashLoopBackOff** | Container keeps crashing | `logs --previous`, bad command/config, failing liveness probe |
| **OOMKilled** (in `describe`) | Exceeded memory limit | Raise limit or fix memory leak |
| **Running but not Ready** | Readiness probe failing | Probe path/port, app startup time |
| **Error / CreateContainerConfigError** | Bad config | Missing ConfigMap key or Secret |
| **Terminating (stuck)** | Won't shut down | Finalizers, node down; last resort `--grace-period=0 --force` |
| **Evicted** | Node resource pressure | `describe node`, set requests/limits |

## Service not working

1. `kubectl get endpoints <svc>`. If empty, the selector doesn't match Pod labels, or Pods aren't Ready.
2. Check `port` vs `targetPort`.
3. Test from inside: `kubectl run tmp --rm -it --image=busybox -- wget -qO- http://<svc>:<port>`
4. DNS: `nslookup <svc>`; check CoreDNS Pods in `kube-system`.
5. NetworkPolicy blocking traffic?
6. `kubectl port-forward svc/<svc> 8080:80` to isolate Service vs Ingress problems.

## Node problems

```bash
kubectl get nodes                    # NotReady?
kubectl describe node <node>         # conditions: MemoryPressure, DiskPressure, PIDPressure
journalctl -u kubelet -f             # on the node
systemctl status containerd
```

## Control plane problems (kubeadm clusters)

- Static Pod manifests: `/etc/kubernetes/manifests`
- Logs: `kubectl logs -n kube-system kube-apiserver-<node>` or `crictl logs <id>` on the node
- Certificates expiring: `kubeadm certs check-expiration`

See [09-commands-reference.md](09-commands-reference.md#stage-12-troubleshooting-in-order-of-use) for the full symptom-to-command table.
