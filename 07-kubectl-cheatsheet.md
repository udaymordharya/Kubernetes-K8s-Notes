# 07. kubectl Cheat Sheet

## Setup

```bash
alias k=kubectl                          # Linux/macOS
Set-Alias -Name k -Value kubectl         # Windows PowerShell
source <(kubectl completion bash)        # tab completion
```

## Cluster and contexts

```bash
kubectl cluster-info
kubectl config get-clusters
kubectl config get-contexts
kubectl config current-context
kubectl config use-context docker-desktop
kubectl config set-context --current --namespace=my-namespace
```

A context is cluster + namespace + user. Tools: `kubectx`, `kubens`.

## Get

```bash
kubectl get all
kubectl get namespaces
kubectl get nodes
kubectl get pods
kubectl get rs
kubectl get svc
kubectl get configmaps
kubectl get endpoints kuard
```

Useful switches: `-o wide` (more info), `-w` (watch), `-n <ns>`, `-A` (all namespaces), `-o yaml`, `-o json`, `-o jsonpath='{.items[*].metadata.name}'`.

## Labels

```bash
kubectl get pods --show-labels
kubectl get pods -l environment=production,tier!=frontend
kubectl get pods -l 'environment in (production,test),tier notin (frontend,backend)'
kubectl label pod web env=dev
kubectl label pod web env-             # remove label
```

## Describe and delete

```bash
kubectl describe pod <name>
kubectl describe node <name>
kubectl delete pod <name>
kubectl delete -f file.yaml
kubectl delete pod <name> --grace-period=0 --force    # skip graceful shutdown (last resort)
```

## create vs apply

- `kubectl create`: imperative, fails if it already exists
- `kubectl apply`: declarative, creates or updates and preserves fields changed elsewhere (like replica count set by HPA)
- `-R` / `--recursive`: process a directory of YAML files

> **Updated from the original cheat sheet.** The flags `--generator`, `--export` and `--record` have been removed from modern kubectl, and `kubectl run` now only creates Pods. Use the forms below.

## Generate YAML

```bash
# Pod
kubectl run kuard --image=gcr.io/kuar-demo/kuard-amd64:1 --dry-run=client -o yaml > kuard-pod.yaml

# Deployment
kubectl create deployment kuard --image=gcr.io/kuar-demo/kuard-amd64:1 --replicas=3 --dry-run=client -o yaml > kuard-deploy.yaml

# Service
kubectl expose deployment kuard --port=8080 --target-port=8080 --dry-run=client -o yaml > kuard-svc.yaml

kubectl apply -f kuard-pod.yaml

# Existing object (then delete status/uid/resourceVersion fields before reusing)
kubectl get deployment my-app -o yaml > my-app.yaml
```

To record why a change happened, use `kubectl annotate deployment my-app kubernetes.io/change-cause="upgrade to v2"`.

## Run, exec, debug

```bash
kubectl run tmp --rm -it --image=busybox -- sh
kubectl exec -it <pod> -- sh
kubectl exec -it <pod> -c <container> -- sh
kubectl debug -it <pod> --image=busybox --target=<container>
kubectl debug node/<node> -it --image=ubuntu
```

## Logs

```bash
kubectl logs <pod>
kubectl logs -l app=kuard                 # by label
kubectl logs <pod> -c <container>
kubectl logs <pod> --previous             # last crashed container
kubectl logs -f <pod>                     # follow
kubectl logs <pod> --tail=100 --since=1h
kubectl attach <pod>
kubectl cp <pod>:/var/log ./logs          # needs tar in the container
```

Tool: `kail`, `stern` for multi-pod logs.

## Port forward and proxy

```bash
kubectl port-forward deployment/kuard 8080:8080
kubectl port-forward svc/kuard 8080:8080
kubectl proxy                              # API on localhost:8001
```

## Scale and autoscale

```bash
kubectl scale deployment nginx-deployment --replicas=10
kubectl autoscale deployment nginx-deployment --min=10 --max=15 --cpu-percent=80
kubectl get hpa
```

## Rollouts

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.27
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment --revision=2
kubectl rollout undo deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment --to-revision=2
kubectl rollout pause deployment/nginx-deployment
kubectl rollout resume deployment/nginx-deployment
kubectl rollout restart deployment/nginx-deployment
```

## Node maintenance

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
kubectl top nodes
kubectl top pods
```

## Handy extras

```bash
kubectl explain pod.spec.containers          # built-in docs for any field
kubectl api-resources                        # all resource types and short names
kubectl diff -f file.yaml                    # preview changes
kubectl apply -f file.yaml --dry-run=server
kubectl get events --sort-by=.metadata.creationTimestamp
```

Short names: `po` pods, `svc` services, `deploy` deployments, `rs` replicasets, `ns` namespaces, `cm` configmaps, `pv`, `pvc`, `sa` serviceaccounts, `ing` ingresses.

## Azure Kubernetes Service (AKS)

```bash
az aks get-credentials --resource-group <RG> --name <AKS>
az aks browse --resource-group <RG> --name <AKS>
az aks get-upgrades --resource-group <RG> --name <AKS>
```

Note: the Kubernetes Dashboard add-on is retired on AKS, so prefer the Azure portal, or tools like k9s and Headlamp.

## Manifest templates

See [03-workloads.md](03-workloads.md) for Pod and Deployment examples (including the GPU `nodeSelector` pattern and `matchLabels` selector rules).

Common mistakes seen in older examples: `labels` and `annotations` are **maps** (`environment: production`), not lists with dashes, and values must not have trailing commas.
