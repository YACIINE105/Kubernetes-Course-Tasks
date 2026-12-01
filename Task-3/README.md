# Task 3 and 4 - MySQL replication, RBAC, NetworkPolicy and Helm

The Task 2 app now sends writes to `mysql-write` and serves reads through `mysql-read`. Both read pods replicate the writer independently. The app, database and ingress manifests are based on this repository's Task-2 folder. The two image build contexts come from the course's task-session-3 folder.

## Lab deployment

The Kube Labs machine is a single-node K3s cluster with Traefik and K3s network-policy enforcement. The PV is pinned to its hostname, `task3-kubernetes`. On another cluster, override `storage.node` and `ingressClass`. The writer mounts the PVC's `write` directory and each reader mounts its own directory under `read`.

From this folder on the K3s node, build and import the images:

```bash
docker build -t webapp-api:task3 webapp
docker build -t webapp-mysql:task3 mysql
docker save webapp-api:task3 webapp-mysql:task3 | k3s ctr images import -
```

With the admin kubeconfig active on a fresh cluster, run the bootstrap once. It issues a client certificate and saves the developer kubeconfig under the current user's private home directory. The developer has namespace permissions in webapp-stack and the course-required cluster-wide persistent volume permission. The chart uses the course's example database credentials for this disposable lab.

```bash
bash bootstrap.sh
export KUBECONFIG="$HOME/.task3/dev.conf"
kubectl auth whoami
helm lint webapp-stack
helm template webapp ./webapp-stack -n webapp-stack >/dev/null
helm install webapp ./webapp-stack -n webapp-stack --wait
kubectl get deploy,svc,pvc,ingress,networkpolicy
```

## Verification

The deployed release runs two API pods, one writer and two readers. The developer can create ingresses in the application namespace and persistent volumes, and cannot read nodes or list pods in the default namespace.

![Kube Labs terminal showing the release and deployment status](screenshots/release.png)

Both readers reported running replication I/O and SQL threads. A direct CREATE DATABASE on a reader returned MySQL error 1290 because super-read-only is enabled.

![Database routing and replication in the lab](screenshots/replication.png)

Posting a message through Traefik returned the writer's pod name. Reading it back returned the same message from a reader. An API pod connected to port 3306. A separate BusyBox pod without an allowed label could not connect.

![Write, read and network policy checks](screenshots/network.png)

```bash
curl -s localhost/api/info
curl -s -X POST localhost/api/messages -H 'Content-Type: application/json' -d '{"author":"student","content":"hello"}'
curl -s localhost/api/messages
helm upgrade webapp ./webapp-stack --set app.replicaCount=3 --wait
kubectl get deployment webapp-api
helm rollback webapp 1 --wait
```
