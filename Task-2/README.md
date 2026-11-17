# Task 2 — FastAPI + MySQL with ConfigMap, Secret and Ingress

## Status and recovery

This stack was deployed and verified on Kube-Labs. After the session ended, the student reported that the VMs and volumes were no longer available. This directory reconstructs the submission locally from the deployment commands, the course starter source, two original screenshots and the terminal results recorded during the lab.

**The recovered files have not been redeployed to a replacement cluster.** Screenshots and results below describe the original lab, not a currently running service. The database volume itself was not recovered. Pod-restart persistence does not protect data when the hosting VM or its disk is deleted.

## Environment and course differences

| Item | Lab configuration |
|---|---|
| Platform | Kube-Labs |
| Kubernetes | v1.37.2, as reported by the lab |
| Runtime | containerd 2.2.1 |
| Control plane | `cplane-01` |
| Worker | `node-01` |
| Development VM | `dev-machine`, separate from the Kubernetes nodes |
| Namespace | `webapp-stack` |

The assignment specifies a three-node minikube cluster. This lab used **two Kubernetes nodes**, not three; the development VM is not a Kubernetes node. Instructor approval is needed for this deviation. The PV uses `node-01` rather than `minikube-m02`, and images were imported with containerd rather than `minikube image load`.

## Source and files

The `webapp/` and `mysql/` folders were restored from the [course starter files](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-2). Application source was not intentionally modified. The initialization script is non-executable, as required by the course. Manifests were reconstructed from the commands used during the lab; the Helm values file records the controller setting used at installation.

| File | Purpose |
|---|---|
| `02-namespace.yaml` | Namespace |
| `03-secret.yaml` | Course database credentials |
| `04-configmap.yaml` | Five application settings |
| `05-storage.yaml` | PV and PVC |
| `06-mysql.yaml` | MySQL Deployment and Service |
| `07-webapp.yaml` | Two app replicas and their Service |
| `08-ingress-controller-values.yaml` | Helm values; **not** a Kubernetes manifest |
| `09-ingress.yaml` | Ingress routing `/` to `webapp-api:80` |
| `screenshots/` | Original screenshots preserved from the lab |

## Architecture

Browser/curl → NGINX Ingress controller → `webapp-ingress` → `webapp-api` Service (80 → 8000) → two FastAPI Pods.

The app connects to the `mysql` Service on port 3306. MySQL mounts `mysql-pvc` at `/var/lib/mysql`.

- PV/PVC: 2Gi, `ReadWriteOnce`, storage class `manual`.
- PV host path: `/data/webapp-mysql`, `DirectoryOrCreate`.
- PV node affinity: `node-01`; reclaim policy: `Retain`.
- MySQL: one replica, `Recreate` strategy.
- Images: `webapp-api:task2`, `webapp-mysql:task2`, both `IfNotPresent`.
- App: all ConfigMap settings via `envFrom`; credentials via `secretKeyRef`.
- Probes: MySQL uses `mysqladmin ping`; the app uses `/health`.

## Reproduce on a replacement lab

These commands assume Docker on the development machine, kubectl configured for the replacement cluster, Helm, and access to a worker's containerd runtime. Do not run them against an unrelated cluster.

**Before applying:** check `kubectl get nodes -L kubernetes.io/hostname`. Change the hostname in `05-storage.yaml` if the replacement worker is not named `node-01`. Load both application images on every node eligible to run the app; in the original lab all workloads ran on its single worker. Existing database passwords must match the Secret: changing the Secret does not update users in an already-initialized MySQL volume.

### 1. Build and export images

From `Task-2/` on the development machine:

```bash
chmod -x mysql/initdb/01-setup.sh
docker build -t webapp-api:task2 ./webapp
docker build -t webapp-mysql:task2 ./mysql
docker image ls
docker save -o /tmp/task2-images.tar webapp-api:task2 webapp-mysql:task2
```

Transfer the archive to `/tmp/task2-images.tar` on the worker using the replacement lab's supported transfer method. Then, as root on that worker:

```bash
ctr --namespace k8s.io images import /tmp/task2-images.tar
ctr --namespace k8s.io images ls | grep -E 'webapp-api|webapp-mysql'
```

Building images on the development machine alone does not make them available to Kubernetes.

### 2. Apply the application manifests

Back on the development machine, from `Task-2/`:

```bash
kubectl apply -f 02-namespace.yaml
kubectl apply -f 03-secret.yaml
kubectl apply -f 04-configmap.yaml
kubectl apply -f 05-storage.yaml
kubectl apply -f 06-mysql.yaml
kubectl rollout status deployment/mysql -n webapp-stack --timeout=180s
kubectl apply -f 07-webapp.yaml
kubectl rollout status deployment/webapp-api -n webapp-stack --timeout=180s
```

### 3. Install the controller and apply the Ingress

The course-required ingress-nginx controller was retired in March 2026 and no longer receives fixes. This configuration is retained for course reproducibility only, not recommended for production. The original chart version was not recorded; the unpinned command below can resolve a different version on a future run.

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  -f 08-ingress-controller-values.yaml \
  --wait --timeout 5m

kubectl apply -f 09-ingress.yaml
kubectl get pods -n ingress-nginx
kubectl get ingressclass
kubectl get ingress webapp-ingress -n webapp-stack
```

Do not run `kubectl apply -f .`: the directory includes Helm values and application source, not just Kubernetes manifests.

### 4. Access and verify

Leave this running on the development machine:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

In another terminal on the same development machine:

```bash
curl --fail http://localhost:8080/api/info
curl --fail http://localhost:8080/api/messages
curl --fail -X POST http://localhost:8080/api/messages \
  -H 'Content-Type: application/json' \
  -d '{"author":"student","content":"hello"}'
curl --fail http://localhost:8080/api/messages
```

Here `localhost` means the development machine, not the student's laptop. Browser access from a laptop requires the lab's port-forwarding/preview mechanism or a separate tunnel.

```bash
kubectl get secret mysql-secret -n webapp-stack
kubectl get configmap webapp-config -n webapp-stack
kubectl get pv mysql-pv
kubectl get pvc mysql-pvc -n webapp-stack
kubectl get deployments -n webapp-stack
kubectl get pods -n webapp-stack -o wide
kubectl get endpointslices -n webapp-stack \
  -l kubernetes.io/service-name=webapp-api
```

To verify persistence across Pod replacement (brief database downtime):

```bash
kubectl delete pod -n webapp-stack -l app=mysql
kubectl rollout status deployment/mysql -n webapp-stack --timeout=180s
kubectl get pods -n webapp-stack -l app=mysql -o wide
curl --fail http://localhost:8080/api/messages
```

## Original verification results

| Check | Observed result | Evidence |
|---|---|---|
| Secret / ConfigMap | 3 credential keys / 5 settings | Screenshot 1 |
| PV / PVC | Both Bound, 2Gi, manual class | Screenshot 1 |
| Deployments | MySQL 1/1; app 2/2 | Screenshot 1 |
| Scheduling | All three workload Pods on node-01 | Screenshot 1 |
| Ingress | nginx class; address populated | Screenshot 1 |
| App environment | Correct title, dev, mysql, port 3306, database webapp, user webapp | Screenshot 2 |
| App Service | Two endpoints on port 8000 | Terminal output recorded during lab |
| API info | version task2; expected title/environment; database host mysql | Terminal output recorded during lab |
| Initial data | Two default messages | Terminal output recorded during lab |
| Write | ID 3, author student, content hello | Terminal output recorded during lab |
| Persistence | ID 3 survived replacement of the MySQL Pod | Terminal output recorded during lab |

The persistence test replaced `mysql-775dd8f6cd-57m5l` with `mysql-775dd8f6cd-k4l84` on `node-01`. The subsequent GET response was served by the new MySQL Pod and still included message ID 3. These API/persistence results were recorded as terminal text; neither retained screenshot captures that test.

### Screenshot 1 — resources and Ingress

![Secret and ConfigMap counts, bound storage, ready workloads and nginx Ingress](screenshots/01-resources.png)

### Screenshot 2 — app environment

![Application environment variables without passwords](screenshots/02-environment.png)

## Security and cleanup

`03-secret.yaml` deliberately contains the public credentials specified by the course. They must never be reused outside this lab. Kubernetes Secret base64 encoding is not encryption. No GitHub tokens or kubeconfigs belong in this repository.

The previous lab's database volume is unavailable; its contents are not backed up here. To continue Task 3, recreate the stack and initialize new data. The image archive is excluded from Git. Screenshots prove the previous checks, not that a replacement deployment is running.

## Offline recovery validation

The recovered YAML was parsed locally: 10 Kubernetes resources plus the Helm values file. Static checks covered Service/Pod selectors, ports, Secret and ConfigMap references, PV/PVC binding configuration, application probes and the Ingress backend. Both screenshot links resolve, both images match the original local files byte-for-byte, and the recovered application source matches the downloaded course source. These are static recovery checks, not a new cluster deployment or Kubernetes API admission validation.
