# Task 4: Kubernetes, run the whole web application on a cluster

The Docker image from task 3 is deployed to a Kubernetes cluster (k3s, single node on an AWS server) with 2 replicas, health probes, secrets, a database and a NodePort Service. Then the app is scaled, a pod is killed to show self-healing, a new image version is rolled out without downtime, and a broken release is rolled out to see how the cluster protects the running site.

## Manifests

| File | What it creates |
|---|---|
| [`k8s/00-namespace.yaml`](k8s/00-namespace.yaml) | Namespace `webapp` |
| [`k8s/10-postgres-external.yaml`](k8s/10-postgres-external.yaml) | Service `postgres` + Endpoints pointing at the database (used, see troubleshooting) |
| [`k8s/10-postgres-in-cluster.yaml`](k8s/10-postgres-in-cluster.yaml) | PostgreSQL as a pod with a persistent volume (the first attempt, see troubleshooting) |
| [`k8s/20-webapp.yaml`](k8s/20-webapp.yaml) | Deployment (2 replicas, rolling update, readiness + liveness probes, resource limits, secrets from a Kubernetes Secret) and the NodePort Service on port 30080 |

**Why PostgreSQL and not SQLite:** with several replicas, each pod would get its own private SQLite file, so every replica would show different data. All replicas need one shared database.

**Secrets** are created with `kubectl create secret` and are not stored in the repository.

## 1. Cluster

k3s was installed on the server (`curl -sfL https://get.k3s.io | sh -`), then kubectl was pointed at a readable copy of the config:

```bash
mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config
export KUBECONFIG=~/.kube/config
kubectl get nodes
```

![k3s running](screenshots/01-k3s-running.jpg)

## 2. Namespace, secrets, manifests

```bash
git pull                                  # k8s/ comes from the merged pull request
sed -i 's|<dockerhub-user>|hemanth1092004|' k8s/20-webapp.yaml
kubectl apply -f k8s/00-namespace.yaml
kubectl -n webapp create secret generic webapp-secrets \
  --from-literal=SECRET_KEY="$(openssl rand -hex 32)" \
  --from-literal=ADMIN_PASSWORD='<strong-password>' \
  --from-literal=DB_PASSWORD="$(openssl rand -hex 16)"
```

![Node ready and secrets](screenshots/03-node-ready-and-secrets.jpg)
![Manifests pulled](screenshots/04-manifests-pulled.jpg)
![Merged pull request](screenshots/18-merged-pull-request.jpg)

## 3. Database and application

```bash
kubectl apply -f k8s/10-postgres-external.yaml    # see troubleshooting
kubectl apply -f k8s/20-webapp.yaml
kubectl -n webapp rollout status deploy/webapp
kubectl -n webapp get pods,svc
kubectl -n webapp exec deploy/webapp -- python -c "from modules import database; database.seed_demo()"
```

The demo data is loaded with one command instead of at start-up, because two replicas starting together could both try to insert it.

![Database service and endpoint](screenshots/05-database-service-endpoint.jpg)
![Pods and service](screenshots/06-app-pods-and-service.jpg)

The application answers on the Service link `http://<server-ip>:30080`:

![Site](screenshots/07-site-nodeport.jpg)
![Admin login](screenshots/08-admin-login.jpg)
![Dashboard](screenshots/09-admin-dashboard.jpg)

## 4. Scaling and self-healing

```bash
kubectl -n webapp scale deploy/webapp --replicas=3
kubectl -n webapp delete pod <one-pod>      # a replacement starts by itself
```

![Scale to 3](screenshots/10-scale-to-3.jpg)
![Self-healing](screenshots/11-self-healing.jpg)

## 5. Rolling update to version 2.0

A new image tag was built and pushed, then the Deployment was switched to it. Meanwhile a loop requested the site twice a second:

```bash
docker build -t <dockerhub-user>/webapp:2.0 . && docker push <dockerhub-user>/webapp:2.0
kubectl -n webapp set image deploy/webapp webapp=<dockerhub-user>/webapp:2.0
kubectl -n webapp rollout status deploy/webapp
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:30080/; sleep 0.5; done
```

Kubernetes started one new pod, waited until it was ready, removed an old one, and repeated (`maxSurge: 1`, `maxUnavailable: 0`). The status check printed only `200` the whole time: no downtime.

Honest note: the 2.0 image was built from the same code as 1.0 (the content change was not part of that build), so the page looks the same after the update. What the screenshots show is the rollout itself: a new ReplicaSet, two new pods, old pods retired.

![Push 2.0](screenshots/12-push-image-2-0.jpg)
![Rolling update](screenshots/13-rolling-update.jpg)
![Zero downtime](screenshots/14-zero-downtime-200s.jpg)

## 6. A failed release

A release pointing at an image tag that does not exist (`9.9`) was rolled out:

```bash
kubectl -n webapp set image deploy/webapp webapp=<dockerhub-user>/webapp:9.9
kubectl -n webapp get pods
```

The new pod sits in `ImagePullBackOff`, but because of `maxUnavailable: 0` the two healthy pods of the previous version were never removed: the Deployment still shows `2/2` ready and available, and the site kept answering. A broken release does not take the application down.

The way back to the last good version is one command, `kubectl -n webapp rollout undo deploy/webapp`; the revision history (`kubectl rollout history`) is in the screenshots. I did not run the undo in this lab run, so there is no screenshot of it.

![Failed release](screenshots/15-failed-release.jpg)
![State and history](screenshots/16-failed-release-state.jpg)
![All resources](screenshots/17-all-resources.jpg)

## Troubleshooting log

1. **`kubectl` permission denied on `/etc/rancher/k3s/k3s.yaml`:** copied the file to `~/.kube/config` and set `KUBECONFIG`.
2. **API timeouts (`TLS handshake timeout`), slow everything:** the server had 1 GB RAM and was swapping. Added a swap file, then resized the instance to 2 GB.
3. **The PostgreSQL pod never became ready.** Its startup process (`gosu … docker-entrypoint.sh`) used about 99% CPU and printed no logs, with both the `postgres:16-alpine` and `postgres:16` images, and after lowering the open-file limit. The same `postgres:16` image started normally in plain Docker (`--ulimit nofile=65536`) within seconds. I did not find the root cause. Workaround: run PostgreSQL as a Docker container on the same node and expose it to the cluster as the Service `postgres` through a manual Endpoints object (`10-postgres-external.yaml`), so the application manifest stays unchanged. In a real environment I would use a managed database (for example Amazon RDS) instead.
4. **Port 30080 unreachable from the browser:** the firewall rule had been created with an IPv6 source; replaced it with an IPv4 `My IP` rule.

## What this shows

- Deployment with replicas, probes, resource limits and a rolling-update strategy
- Secrets as Kubernetes objects, not in Git
- Service link (NodePort), scaling, self-healing
- Zero-downtime image update, and a failed release contained by the rollout strategy
- Systematic troubleshooting, including a problem I could contain but not fully explain

Public IPs, account details and the application's brand name are hidden in the screenshots.
