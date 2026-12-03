# 09. Complete Command Reference (by stage)

Every command with what it does. Follow the stages in order: **set up → inspect → deploy → configure → network → storage → update/scale → operate → secure → troubleshoot → administer the cluster**.

Conventions: `<name>` = replace with your value, `-n <ns>` = namespace (omit to use the context's default namespace), `-A` = all namespaces. `k` is the alias for `kubectl`.

---

## Stage 1. Setup, versions and kubeconfig

| Command | What it does |
|---|---|
| `kubectl version` | Shows client and server (cluster) versions. Client should be within one minor version of the server |
| `kubectl version --client` | Shows only the local kubectl version |
| `alias k=kubectl` | Shortcut so you can type `k get pods` |
| `source <(kubectl completion bash)` | Enables tab completion (zsh: `kubectl completion zsh`) |
| `complete -o default -F __start_kubectl k` | Makes tab completion work with the `k` alias |
| `kubectl config view` | Prints your merged kubeconfig (secrets are hidden) |
| `kubectl config view --minify` | Shows only the config for the current context |
| `kubectl config get-clusters` | Lists clusters in kubeconfig |
| `kubectl config get-contexts` | Lists contexts (cluster + user + namespace). `*` marks the current one |
| `kubectl config current-context` | Shows the active context |
| `kubectl config use-context <ctx>` | Switches to another cluster/context |
| `kubectl config set-context --current --namespace=<ns>` | Sets the default namespace so you can drop `-n` |
| `kubectl config rename-context <old> <new>` | Renames a context to something readable |
| `kubectl config delete-context <ctx>` | Removes a context entry |
| `export KUBECONFIG=~/.kube/config:~/.kube/other` | Merges several kubeconfig files |
| `kubectl auth whoami` | Shows which user/groups the cluster sees you as (recent versions) |

---

## Stage 2. Inspect the cluster

| Command | What it does |
|---|---|
| `kubectl cluster-info` | Shows API server and CoreDNS endpoints |
| `kubectl cluster-info dump` | Dumps cluster state for deep debugging (very large) |
| `kubectl get nodes` | Lists nodes and their Ready status |
| `kubectl get nodes -o wide` | Adds IPs, OS, kernel and container runtime |
| `kubectl describe node <node>` | Capacity, allocatable resources, conditions (MemoryPressure, DiskPressure), taints, running Pods |
| `kubectl top nodes` | Live CPU/memory per node (needs Metrics Server) |
| `kubectl get --raw /healthz` | Checks API server health |
| `kubectl get --raw /readyz?verbose` | Detailed readiness checks of the API server |
| `kubectl get pods -n kube-system` | Checks control plane and add-on Pods (CoreDNS, kube-proxy, CNI) |
| `kubectl api-resources` | Lists every resource type, short names, whether namespaced |
| `kubectl api-resources --namespaced=false` | Lists cluster-scoped resources only |
| `kubectl api-versions` | Lists API groups/versions the cluster supports |
| `kubectl explain pod.spec.containers` | Built-in documentation for any field |
| `kubectl explain deployment --recursive` | Shows the whole field tree of an object |

---

## Stage 3. Namespaces

| Command | What it does |
|---|---|
| `kubectl get namespaces` (`ns`) | Lists namespaces |
| `kubectl create namespace <ns>` | Creates a namespace |
| `kubectl describe namespace <ns>` | Shows quotas and limit ranges applied to it |
| `kubectl delete namespace <ns>` | Deletes the namespace **and everything inside it** |
| `kubectl get all -n <ns>` | Lists common workload resources in it (not ConfigMaps, Secrets, PVCs, Ingress) |
| `kubectl get pods -A` | Pods from every namespace |
| `kubectl create quota <name> --hard=cpu=4,memory=8Gi,pods=20 -n <ns>` | Caps total resources in a namespace |
| `kubectl get resourcequota -n <ns>` | Shows quota usage |
| `kubectl get limitrange -n <ns>` | Shows default and min/max container limits |

---

## Stage 4. Viewing and querying resources (use these constantly)

| Command | What it does |
|---|---|
| `kubectl get <type>` | Lists resources. Types: `pods`, `deploy`, `rs`, `sts`, `ds`, `svc`, `ing`, `cm`, `secret`, `pv`, `pvc`, `sc`, `jobs`, `cronjobs`, `hpa`, `sa`, `netpol`, `events` |
| `kubectl get <type> <name>` | Gets one resource |
| `kubectl get <type1>,<type2>` | Several types at once: `kubectl get deploy,svc,pods` |
| `-o wide` | More columns (node, Pod IP) |
| `-o yaml` / `-o json` | Full object as stored. Includes `status` |
| `-o name` | Just `type/name`. Good for scripting |
| `-o jsonpath='{.items[*].metadata.name}'` | Extracts specific fields |
| `-o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName` | Builds your own table |
| `-w` / `--watch` | Streams changes live |
| `--show-labels` | Shows labels column |
| `-l app=web` | Filters by label. Also `-l 'env in (prod,test)'` and `-l tier!=frontend` |
| `--field-selector status.phase=Running` | Filters by field. Another: `spec.nodeName=node1` |
| `--sort-by=.metadata.creationTimestamp` | Sorts output by a field |
| `kubectl get pods --field-selector=status.phase!=Running -A` | Finds all unhealthy Pods across the cluster |
| `kubectl describe <type> <name>` | Human-readable detail plus **Events** (first place to look when something fails) |
| `kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'` | Shows images used by a Pod |
| `kubectl get secret <name> -o jsonpath='{.data.password}' \| base64 -d` | Decodes a Secret value |
| `kubectl get pods -o json \| jq '.items[].metadata.name'` | Uses jq for advanced filtering |

---

## Stage 5. Deploying

### Create resources

| Command | What it does |
|---|---|
| `kubectl apply -f file.yaml` | **Main deploy command.** Creates or updates from a manifest (declarative) |
| `kubectl apply -f dir/` | Applies all manifests in a folder |
| `kubectl apply -R -f dir/` | Same, recursively |
| `kubectl apply -f https://example.com/file.yaml` | Applies from a URL |
| `kubectl apply -k <dir>` | Applies a Kustomize overlay |
| `kubectl kustomize <dir>` | Previews rendered Kustomize output |
| `kubectl create -f file.yaml` | Creates only; errors if it exists |
| `kubectl replace -f file.yaml` | Replaces an existing object entirely |
| `kubectl replace --force -f file.yaml` | Deletes and recreates (for immutable field changes) |
| `kubectl delete -f file.yaml` | Deletes everything defined in the file |

### Imperative commands (fast for testing and for generating YAML)

| Command | What it does |
|---|---|
| `kubectl run web --image=nginx:1.27` | Creates a single Pod |
| `kubectl run web --image=nginx --port=80 --labels=app=web` | Pod with port and labels |
| `kubectl run tmp --rm -it --image=busybox -- sh` | Temporary Pod with a shell. Deleted on exit |
| `kubectl create deployment web --image=nginx:1.27 --replicas=3` | Creates a Deployment |
| `kubectl expose deployment web --port=80 --target-port=8080` | Creates a ClusterIP Service for it |
| `kubectl expose deployment web --type=NodePort --port=80` | Exposes on a node port |
| `kubectl expose deployment web --type=LoadBalancer --port=80` | Requests a cloud load balancer |
| `kubectl create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(100)'` | Runs a one-off Job |
| `kubectl create cronjob backup --image=busybox --schedule="0 2 * * *" -- echo hi` | Creates a CronJob |
| `kubectl create job manual-run --from=cronjob/backup` | Triggers a CronJob right now |

### Generate YAML instead of creating (save time writing manifests)

| Command | What it does |
|---|---|
| `kubectl run web --image=nginx --dry-run=client -o yaml > pod.yaml` | Writes Pod YAML without creating anything |
| `kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml` | Deployment YAML |
| `kubectl expose deployment web --port=80 --dry-run=client -o yaml > svc.yaml` | Service YAML |
| `kubectl create configmap app --from-literal=A=1 --dry-run=client -o yaml` | ConfigMap YAML |
| `kubectl apply -f file.yaml --dry-run=client` | Validates locally |
| `kubectl apply -f file.yaml --dry-run=server` | Validates on the server (admission webhooks, quotas) |
| `kubectl diff -f file.yaml` | Shows what would change versus the live object |

### Waiting and verifying

| Command | What it does |
|---|---|
| `kubectl rollout status deployment/web` | Blocks until rollout completes or fails |
| `kubectl wait --for=condition=available deployment/web --timeout=120s` | Waits for a Deployment to be available (useful in CI) |
| `kubectl wait --for=condition=Ready pod -l app=web --timeout=60s` | Waits for Pods to be Ready |
| `kubectl wait --for=condition=complete job/pi --timeout=120s` | Waits for a Job to finish |
| `kubectl get pods -w` | Watches Pods start up |

---

## Stage 6. Configuration: ConfigMaps and Secrets

| Command | What it does |
|---|---|
| `kubectl create configmap app --from-literal=LOG_LEVEL=info` | ConfigMap from key/value |
| `kubectl create configmap app --from-file=app.properties` | ConfigMap from a file (filename becomes key) |
| `kubectl create configmap app --from-env-file=.env` | ConfigMap from a `.env` file |
| `kubectl get configmap app -o yaml` | Views contents |
| `kubectl edit configmap app` | Edits live in your `$EDITOR` |
| `kubectl create secret generic db --from-literal=password='S3cret'` | Opaque Secret |
| `kubectl create secret generic db --from-file=./password.txt` | Secret from file |
| `kubectl create secret tls site-tls --cert=tls.crt --key=tls.key` | TLS Secret for Ingress |
| `kubectl create secret docker-registry regcred --docker-server=<s> --docker-username=<u> --docker-password=<p>` | Registry credentials (use with `imagePullSecrets`) |
| `kubectl get secret db -o yaml` | Shows base64 data (not encrypted) |
| `kubectl set env deployment/web LOG_LEVEL=debug` | Adds/changes an env var (triggers a rollout) |
| `kubectl set env deployment/web --list` | Lists env vars on the Deployment |
| `kubectl set env deployment/web --from=configmap/app` | Loads all keys from a ConfigMap |
| `kubectl rollout restart deployment/web` | Restarts Pods to pick up changed ConfigMap/Secret env values |

---

## Stage 7. Networking: Services, DNS, Ingress, policies

| Command | What it does |
|---|---|
| `kubectl get svc` | Lists Services, types and cluster IPs |
| `kubectl describe svc web` | Shows selector, ports, endpoints |
| `kubectl get endpoints web` | Pod IPs behind a Service. **Empty = selector mismatch or no Ready Pods** |
| `kubectl get endpointslices -l kubernetes.io/service-name=web` | Modern equivalent of endpoints |
| `kubectl port-forward svc/web 8080:80` | Local port 8080 to Service port 80 (testing from your laptop) |
| `kubectl port-forward pod/<pod> 8080:80` | Forward to a specific Pod |
| `kubectl port-forward deployment/web 8080:80` | Forward to a Pod of the Deployment |
| `kubectl port-forward --address 0.0.0.0 svc/web 8080:80` | Listen on all local interfaces |
| `kubectl proxy` | Opens API proxy at `localhost:8001` |
| `kubectl create ingress web --rule="example.com/=web:80" --class=nginx` | Quick Ingress |
| `kubectl get ingress` | Lists Ingress rules and addresses |
| `kubectl describe ingress web` | Shows rules, backends and events |
| `kubectl get ingressclass` | Lists available Ingress controllers |
| `kubectl get netpol` | Lists NetworkPolicies |
| `kubectl describe netpol <name>` | Shows what a policy allows/blocks |
| `kubectl run tmp --rm -it --image=busybox -- nslookup web` | DNS test from inside the cluster |
| `kubectl run tmp --rm -it --image=busybox -- wget -qO- http://web:80` | HTTP test to a Service |
| `kubectl run net --rm -it --image=nicolaka/netshoot -- bash` | Pod with curl, dig, tcpdump, traceroute etc. |
| `kubectl exec <pod> -- cat /etc/resolv.conf` | Checks Pod DNS configuration |
| `kubectl get pods -n kube-system -l k8s-app=kube-dns` | Checks CoreDNS Pods |
| `kubectl logs -n kube-system -l k8s-app=kube-dns` | CoreDNS logs |

---

## Stage 8. Storage

| Command | What it does |
|---|---|
| `kubectl get storageclass` (`sc`) | Lists StorageClasses. `(default)` marks the default |
| `kubectl get pv` | Lists PersistentVolumes and their status (`Available`, `Bound`, `Released`) |
| `kubectl get pvc -n <ns>` | Lists claims. `Pending` means no PV or provisioner yet |
| `kubectl describe pvc <name>` | Shows why a claim is Pending (events) |
| `kubectl describe pv <name>` | Shows backing disk, reclaim policy, claim |
| `kubectl patch pvc <name> -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'` | Expands a PVC (StorageClass needs `allowVolumeExpansion`) |
| `kubectl patch pv <name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'` | Keeps data after the claim is deleted |
| `kubectl patch storageclass <name> -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'` | Sets the default StorageClass |
| `kubectl delete pvc <name>` | Deletes claim (data is deleted too if reclaim policy is `Delete`) |
| `kubectl get volumesnapshot` | Lists CSI snapshots |
| `kubectl exec <pod> -- df -h` | Shows mounted volume usage inside a Pod |
| `kubectl exec <pod> -- ls /data` | Verifies the volume content |
| `kubectl cp <pod>:/data ./backup` | Copies data out of a Pod (needs `tar` in container) |
| `kubectl cp ./file <pod>:/data/file` | Copies a file into a Pod |

---

## Stage 9. Updating, scaling and rolling back

| Command | What it does |
|---|---|
| `kubectl set image deployment/web nginx=nginx:1.28` | Updates container image (`container=image`), starting a rolling update |
| `kubectl set resources deployment/web --requests=cpu=100m,memory=128Mi --limits=cpu=250m,memory=256Mi` | Changes requests/limits |
| `kubectl edit deployment web` | Edits the live object in your editor |
| `kubectl patch deployment web -p '{"spec":{"replicas":5}}'` | Small JSON patch |
| `kubectl annotate deployment web kubernetes.io/change-cause="upgrade to 1.28"` | Records why for rollout history |
| `kubectl rollout status deployment/web` | Watches the rollout |
| `kubectl rollout history deployment/web` | Lists revisions |
| `kubectl rollout history deployment/web --revision=2` | Details of one revision |
| `kubectl rollout undo deployment/web` | Rolls back to the previous revision |
| `kubectl rollout undo deployment/web --to-revision=2` | Rolls back to a specific revision |
| `kubectl rollout pause deployment/web` | Pauses (batch several changes) |
| `kubectl rollout resume deployment/web` | Resumes |
| `kubectl rollout restart deployment/web` | Restarts all Pods gradually without changing the spec |
| `kubectl scale deployment web --replicas=5` | Manual scaling |
| `kubectl scale deployment web --replicas=0` | Stops all Pods but keeps the Deployment |
| `kubectl scale --replicas=3 statefulset/db` | Scales a StatefulSet |
| `kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=80` | Creates an HPA |
| `kubectl get hpa` | Shows current/target utilization and replicas |
| `kubectl describe hpa web` | Why it is or isn't scaling |
| `kubectl top pods` | Pod CPU/memory (HPA needs this) |
| `kubectl top pods --containers` | Per-container usage |
| `kubectl top pods --sort-by=memory` | Heaviest consumers first |

---

## Stage 10. Day-to-day operations

### Interacting with Pods

| Command | What it does |
|---|---|
| `kubectl logs <pod>` | Container logs |
| `kubectl logs <pod> -c <container>` | Logs of a specific container in a multi-container Pod |
| `kubectl logs <pod> --previous` | Logs of the last crashed container (**key for CrashLoopBackOff**) |
| `kubectl logs -f <pod>` | Follows logs live |
| `kubectl logs <pod> --tail=100 --since=1h` | Last 100 lines from the past hour |
| `kubectl logs -l app=web --all-containers` | Logs from all Pods with a label |
| `kubectl logs deployment/web` | Logs from one Pod of the Deployment |
| `kubectl logs <pod> --timestamps` | Adds timestamps |
| `kubectl logs <pod> -c <init-container>` | Init container logs |
| `kubectl exec -it <pod> -- sh` | Interactive shell inside a Pod (`bash` if present) |
| `kubectl exec <pod> -- <cmd>` | Runs one command, e.g. `env`, `ls /app`, `curl localhost` |
| `kubectl exec -it <pod> -c <container> -- sh` | Shell in a specific container |
| `kubectl attach <pod>` | Attaches to the main process's stdout |
| `kubectl cp <pod>:/path ./local` | Pod to local |
| `kubectl cp ./local <pod>:/path` | Local to Pod |
| `kubectl debug -it <pod> --image=busybox --target=<container>` | Ephemeral debug container in a running Pod (works with distroless images) |
| `kubectl debug <pod> -it --copy-to=debug-pod --container=app -- sh` | Debug a copy of a Pod |
| `kubectl debug node/<node> -it --image=ubuntu` | Shell on a node (host filesystem at `/host`) |

### Jobs and CronJobs

| Command | What it does |
|---|---|
| `kubectl get jobs` / `kubectl get cronjobs` | Status and schedule |
| `kubectl logs job/<job>` | Output of a Job |
| `kubectl patch cronjob backup -p '{"spec":{"suspend":true}}'` | Pauses a CronJob |
| `kubectl delete job <job>` | Removes Job and its Pods |

### Labels, annotations, taints

| Command | What it does |
|---|---|
| `kubectl label pod web env=dev` | Adds a label |
| `kubectl label pod web env=prod --overwrite` | Changes a label |
| `kubectl label pod web env-` | Removes a label (trailing `-`) |
| `kubectl label node node1 disk=ssd` | Labels a node (for `nodeSelector`/affinity) |
| `kubectl annotate pod web owner=team-a` | Adds an annotation |
| `kubectl taint nodes node1 dedicated=gpu:NoSchedule` | Adds a taint (repels Pods without a toleration) |
| `kubectl taint nodes node1 dedicated=gpu:NoSchedule-` | Removes the taint |

### Deleting

| Command | What it does |
|---|---|
| `kubectl delete pod <pod>` | Deletes a Pod (its controller recreates it) |
| `kubectl delete deployment <name>` | Deletes the Deployment and its Pods |
| `kubectl delete pods -l app=web` | Deletes by label |
| `kubectl delete pods --all -n <ns>` | Deletes all Pods in a namespace |
| `kubectl delete all --all -n <ns>` | Deletes common workload resources in a namespace |
| `kubectl delete pod <pod> --grace-period=0 --force` | Force-delete a stuck Pod (last resort; skips graceful shutdown) |
| `kubectl delete pod <pod> --wait=false` | Returns immediately |
| `kubectl patch pod <pod> -p '{"metadata":{"finalizers":null}}'` | Removes finalizers on an object stuck in Terminating |

### Node maintenance

| Command | What it does |
|---|---|
| `kubectl cordon <node>` | Marks node unschedulable (existing Pods keep running) |
| `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` | Evicts Pods safely so you can patch/reboot the node |
| `kubectl uncordon <node>` | Makes the node schedulable again |
| `kubectl delete node <node>` | Removes the node object from the cluster |
| `kubectl get pods -A --field-selector spec.nodeName=<node>` | Lists Pods on a node |
| `kubectl get pdb -A` | Checks PodDisruptionBudgets that may block a drain |

---

## Stage 11. Security: RBAC, ServiceAccounts, access

| Command | What it does |
|---|---|
| `kubectl auth can-i create deployments -n dev` | Checks whether **you** can do something |
| `kubectl auth can-i delete pods -n dev --as asha` | Checks for another user (impersonation) |
| `kubectl auth can-i --list -n dev` | Lists everything you can do in a namespace |
| `kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev` | Namespaced Role |
| `kubectl create rolebinding read-pods --role=pod-reader --user=asha -n dev` | Binds role to a user |
| `kubectl create clusterrole node-reader --verb=get,list --resource=nodes` | Cluster-wide role |
| `kubectl create clusterrolebinding read-nodes --clusterrole=node-reader --user=asha` | Binds cluster-wide |
| `kubectl create serviceaccount app-sa -n dev` | Creates a ServiceAccount |
| `kubectl create rolebinding app-sa-view --clusterrole=view --serviceaccount=dev:app-sa -n dev` | Gives the ServiceAccount read access |
| `kubectl create token app-sa -n dev` | Short-lived token for the ServiceAccount |
| `kubectl get roles,rolebindings -n dev` | Lists RBAC objects in a namespace |
| `kubectl get clusterrolebindings` | Lists cluster-wide bindings (check who is cluster-admin) |
| `kubectl describe clusterrole cluster-admin` | Views a role's permissions |
| `kubectl get csr` | Lists certificate signing requests |
| `kubectl certificate approve <csr>` | Approves a CSR (e.g. for new user certs) |
| `kubectl get pods -o jsonpath='{.items[*].spec.serviceAccountName}'` | Which ServiceAccounts Pods use |

---

## Stage 12. Troubleshooting (in order of use)

### 12.1 First look

| Command | What it tells you |
|---|---|
| `kubectl get pods -o wide` | Status, restarts, node and IP |
| `kubectl get pods -A --field-selector=status.phase!=Running` | Everything unhealthy in the cluster |
| `kubectl describe pod <pod>` | **Events at the bottom** explain Pending, ImagePull, probe and scheduling failures. Also shows `Last State`, exit code and `OOMKilled` |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Recent cluster events in time order |
| `kubectl get events --field-selector type=Warning -A` | Only warnings |
| `kubectl events --for pod/<pod>` | Events for one object (recent versions) |
| `kubectl get <obj> <name> -o yaml` | Full spec and `status` section |

### 12.2 By symptom

| Symptom | Commands to run | Typical cause |
|---|---|---|
| **Pending** | `kubectl describe pod <pod>` then `kubectl describe node <node>`, `kubectl get pvc`, `kubectl top nodes` | Not enough CPU/memory, taints with no toleration, unbound PVC, nodeSelector mismatch |
| **ImagePullBackOff** | `kubectl describe pod <pod>`; `kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'` | Wrong image name/tag, private registry without `imagePullSecrets` |
| **CrashLoopBackOff** | `kubectl logs <pod> --previous`; `kubectl describe pod <pod>` (exit code) | App error, missing env/config, failing liveness probe, wrong command |
| **OOMKilled / exit 137** | `kubectl describe pod <pod>`; `kubectl top pod <pod>` | Memory limit too low |
| **CreateContainerConfigError** | `kubectl describe pod <pod>` | Missing ConfigMap/Secret or key |
| **Running but not Ready** | `kubectl describe pod <pod>` (probe failures); `kubectl exec <pod> -- curl -s localhost:<port>/<path>` | Wrong readiness path/port, slow startup |
| **Terminating forever** | `kubectl get pod <pod> -o yaml \| grep -A3 finalizers`; `kubectl describe node` | Finalizer stuck, node NotReady, volume detach issue |
| **Evicted** | `kubectl describe pod <pod>`; `kubectl describe node <node>` | Node disk/memory pressure |
| **Service has no traffic** | `kubectl get endpoints <svc>`; `kubectl get pods --show-labels`; `kubectl describe svc <svc>` | Selector doesn't match labels, Pods not Ready, wrong `targetPort` |
| **Can't resolve names** | `kubectl run tmp --rm -it --image=busybox -- nslookup <svc>`; `kubectl get pods -n kube-system -l k8s-app=kube-dns` | CoreDNS down, wrong namespace in name |
| **Ingress 404/502/503** | `kubectl describe ingress <name>`; `kubectl logs -n <ingress-ns> <controller-pod>`; `kubectl get endpoints <svc>` | Wrong path/host/class, backend not Ready, controller missing |
| **Pod can't reach another Pod** | `kubectl get netpol -A`; `kubectl exec <pod> -- nc -zv <ip> <port>` | NetworkPolicy blocking, CNI issue |
| **PVC Pending** | `kubectl describe pvc <pvc>`; `kubectl get sc` | No default StorageClass, no provisioner, zone mismatch |
| **Node NotReady** | `kubectl describe node <node>`; on the node: `systemctl status kubelet`, `journalctl -u kubelet -f`, `systemctl status containerd` | kubelet stopped, network, disk full, runtime down |
| **Forbidden / permission errors** | `kubectl auth can-i <verb> <resource> --as <user-or-sa>`; `kubectl get rolebindings,clusterrolebindings -A` | Missing RBAC permission |
| **Rollout stuck** | `kubectl rollout status deploy/<name>`; `kubectl describe deploy <name>`; `kubectl get rs` | New Pods failing readiness or image pull; `kubectl rollout undo` to recover |
| **HPA not scaling** | `kubectl describe hpa <name>`; `kubectl top pods` | Metrics Server missing, no `requests` set on Pods |

### 12.3 Inside the Pod and network

| Command | What it does |
|---|---|
| `kubectl exec -it <pod> -- sh` | Look around: config files, env, processes |
| `kubectl exec <pod> -- env` | Shows environment variables as the app sees them |
| `kubectl exec <pod> -- cat /etc/hosts` | Shows hosts file |
| `kubectl exec <pod> -- wget -qO- http://<svc>:<port>` | Tests Service from inside |
| `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>` | Add a toolbox container to a minimal image |
| `kubectl port-forward <pod> 8080:<port>` | Test the Pod directly from your machine, bypassing Service/Ingress |
| `kubectl run net --rm -it --image=nicolaka/netshoot -- bash` | Standalone network debugging Pod |

### 12.4 Control plane and node level (on the node via SSH)

| Command | What it does |
|---|---|
| `systemctl status kubelet` | Is kubelet running? |
| `journalctl -u kubelet -f` | Live kubelet logs |
| `journalctl -u kubelet --since "10 min ago"` | Recent kubelet logs |
| `systemctl status containerd` | Is the runtime running? |
| `crictl ps` | Containers running on the node (CRI view, even when API is down) |
| `crictl ps -a` | Including exited containers |
| `crictl logs <container-id>` | Container logs without the API server |
| `crictl images` | Images cached on the node |
| `crictl pods` | Pod sandboxes on the node |
| `ls /etc/kubernetes/manifests` | Static Pod manifests (apiserver, etcd, scheduler, controller-manager on kubeadm) |
| `kubectl logs -n kube-system kube-apiserver-<node>` | API server logs |
| `kubectl logs -n kube-system kube-scheduler-<node>` | Scheduler logs (why Pods aren't scheduled) |
| `kubectl logs -n kube-system kube-controller-manager-<node>` | Controller logs |
| `kubectl logs -n kube-system -l k8s-app=kube-proxy` | kube-proxy logs |
| `df -h`, `free -m`, `top` | Basic node disk/memory/CPU checks |
| `iptables -t nat -L KUBE-SERVICES -n` | Service rules that kube-proxy programmed (iptables mode) |

---

## Stage 13. Cluster administration

### kubeadm (self-managed clusters)

| Command | What it does |
|---|---|
| `kubeadm init --pod-network-cidr=10.244.0.0/16` | Bootstraps the control plane |
| `kubeadm token create --print-join-command` | Generates a fresh `kubeadm join` command for workers |
| `kubeadm join <ip>:6443 --token <t> --discovery-token-ca-cert-hash sha256:<h>` | Joins a worker node |
| `kubeadm reset` | Wipes a node's Kubernetes state (to rejoin or rebuild) |
| `kubeadm upgrade plan` | Shows available upgrade versions |
| `kubeadm upgrade apply v1.xx.y` | Upgrades the first control plane node |
| `kubeadm upgrade node` | Upgrades other control plane / worker nodes |
| `kubeadm certs check-expiration` | Shows certificate expiry dates |
| `kubeadm certs renew all` | Renews all control plane certificates |
| `kubectl apply -f <cni-manifest.yaml>` | Installs the Pod network add-on after `init` |

Upgrade flow per node: `kubectl drain` → upgrade `kubeadm` → `kubeadm upgrade` → upgrade `kubelet`/`kubectl` → `systemctl daemon-reload && systemctl restart kubelet` → `kubectl uncordon`.

### etcd backup and restore

| Command | What it does |
|---|---|
| `ETCDCTL_API=3 etcdctl snapshot save backup.db --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key` | Saves a snapshot of all cluster state |
| `etcdctl snapshot status backup.db -w table` | Verifies a snapshot |
| `etcdctl snapshot restore backup.db --data-dir=/var/lib/etcd-restore` | Restores into a new data directory (then point the etcd static Pod at it) |
| `etcdctl member list ...` | Lists etcd members (same cert flags) |

### Local clusters

| Command | What it does |
|---|---|
| `kind create cluster --name learn` | Creates a Kubernetes-in-Docker cluster |
| `kind create cluster --config kind.yaml` | Multi-node cluster from config |
| `kind get clusters` | Lists kind clusters |
| `kind load docker-image myapp:1.0 --name learn` | Loads a local image into the cluster (no registry needed) |
| `kind delete cluster --name learn` | Removes the cluster |
| `minikube start` | Starts a local cluster |
| `minikube start --nodes 3 --driver=docker` | Multi-node on Docker |
| `minikube status` | Shows cluster state |
| `minikube dashboard` | Opens the web dashboard |
| `minikube service web --url` | URL for a NodePort Service |
| `minikube tunnel` | Gives LoadBalancer Services an IP |
| `minikube addons enable ingress` | Enables NGINX ingress (also `metrics-server`) |
| `minikube image load myapp:1.0` | Loads a local image |
| `minikube stop` / `minikube delete` | Stop / destroy the cluster |

### Cloud clusters

| Command | What it does |
|---|---|
| `eksctl create cluster --name demo --region ap-south-1 --nodes 2` | Creates an EKS cluster |
| `aws eks update-kubeconfig --name demo --region ap-south-1` | Adds an EKS cluster to kubeconfig |
| `eksctl delete cluster --name demo --region ap-south-1` | Deletes it (avoid surprise bills) |
| `az aks create --resource-group <rg> --name <aks> --node-count 2` | Creates an AKS cluster |
| `az aks get-credentials --resource-group <rg> --name <aks>` | Adds AKS to kubeconfig |
| `az aks get-upgrades --resource-group <rg> --name <aks>` | Shows available versions |
| `az aks upgrade --resource-group <rg> --name <aks> --kubernetes-version <v>` | Upgrades the cluster |
| `az aks scale --resource-group <rg> --name <aks> --node-count 3` | Scales node pool |
| `az aks delete --resource-group <rg> --name <aks>` | Deletes it |
| `gcloud container clusters create demo --num-nodes=2` | Creates a GKE cluster |
| `gcloud container clusters get-credentials demo` | Adds GKE to kubeconfig |

---

## Stage 14. Helm (package manager for Kubernetes)

| Command | What it does |
|---|---|
| `helm repo add bitnami https://charts.bitnami.com/bitnami` | Adds a chart repository |
| `helm repo update` | Refreshes repo indexes |
| `helm search repo nginx` | Searches charts |
| `helm show values bitnami/nginx` | Shows configurable values |
| `helm install web bitnami/nginx -n dev --create-namespace` | Installs a chart as release `web` |
| `helm install web ./mychart -f values.yaml --set replicaCount=3` | Installs a local chart with overrides |
| `helm upgrade --install web ./mychart -n dev` | Installs or upgrades (idempotent, good for CI) |
| `helm list -A` | Lists releases in all namespaces |
| `helm status web -n dev` | Release status and notes |
| `helm get values web -n dev` | Values used by a release |
| `helm history web -n dev` | Release revisions |
| `helm rollback web 1 -n dev` | Rolls back to revision 1 |
| `helm uninstall web -n dev` | Removes the release |
| `helm template web ./mychart` | Renders YAML locally without installing |
| `helm lint ./mychart` | Checks chart for errors |
| `helm create mychart` | Scaffolds a new chart |
| `helm install web ./mychart --dry-run --debug` | Simulates install and prints output |

---

## Stage 15. Docker to Kubernetes quick map

| Docker | Kubernetes |
|---|---|
| `docker ps` | `kubectl get pods` |
| `docker run nginx` | `kubectl run web --image=nginx` |
| `docker logs <c>` | `kubectl logs <pod>` |
| `docker exec -it <c> sh` | `kubectl exec -it <pod> -- sh` |
| `docker cp` | `kubectl cp` |
| `docker inspect <c>` | `kubectl describe pod <pod>` / `kubectl get pod <pod> -o yaml` |
| `docker stats` | `kubectl top pods` |
| `docker stop` / `docker rm` | `kubectl delete pod <pod>` |
| `docker run -p 8080:80` | `kubectl port-forward pod/<pod> 8080:80` or a Service |
| `docker volume create` | PersistentVolumeClaim |
| `docker compose up` | `kubectl apply -f` (or Helm / Kustomize) |
| `docker network` | Services and NetworkPolicies |

---

## Speed tips (also useful for CKA/CKAD exams)

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"      # then: k run web --image=nginx $do > pod.yaml
export now="--grace-period=0 --force"      # then: k delete pod web $now
k explain pod.spec --recursive | less
k config set-context --current --namespace=dev
```

- Generate YAML with `--dry-run=client -o yaml`, edit it, then `apply`. Faster and less error-prone than writing from scratch.
- Use `kubectl explain` instead of searching docs for field names.
- When something is broken: **`get` → `describe` (Events) → `logs` (`--previous`) → `exec`**.
