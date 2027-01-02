# k8s-kind-lab

Hands-on Kubernetes practice on a local Kind cluster (1 control-plane + 2 workers), running on WSL Ubuntu. Every YAML file here was written by hand.

## Setup

kind create cluster --name k8s-lab --config kind/kind-config.yaml

## What is inside

| Folder | Topic |
|---|---|
| kind | Cluster config |
| 01-pods | Pod |
| 02-replicaset | ReplicaSet and self-healing |
| 03-deployment | Deployment, rolling update, rollback |
| 04-services | ClusterIP and headless Service |
| 05-namespaces | Namespace |
| 06-storage | PV, PVC, Retain policy |
| 07-project | ConfigMap, Secret, PVC, Deployment, Service together |
| 08-ingress | Ingress: path-based and host-based routing |
| 09-statefulset | StatefulSet and headless Service |
| 10-taints | Taints and tolerations |
| 11-autoscaling | HPA with metrics-server |
| 12-daemonset | DaemonSet |
| 13-jobs | Job, parallel Job, backoffLimit, CronJob |
| 14-probes | Liveness and readiness probes |
| 15-rbac | ServiceAccount, Role/ClusterRole, RoleBinding/ClusterRoleBinding | 
## What I learned

- Pods without a manager do not come back after delete.
- Service and ReplicaSet find Pods by labels.
- Rolling update replaces Pods one by one, and `kubectl rollout undo` goes back.
- PVC delete with `Retain` keeps the data.

## Project: demo-shop (07-project)

A small app that uses everything above in one namespace (`demo`): ConfigMap, Secret, PVC, Deployment (2 replicas) and a NodePort Service.

### How to run

kubectl apply -f 07-project/namespace.yaml
kubectl apply -f 07-project/configmap.yaml
kubectl create secret generic app-secret --from-literal=DB_PASSWORD=<your-password> -n demo
kubectl apply -f 07-project/pvc.yaml
kubectl apply -f 07-project/deployment.yaml
kubectl apply -f 07-project/service.yaml

### What I learned

- A Secret created with `kubectl create` does not leave the password in `last-applied-configuration`, and its YAML never goes to Git.
- Changing a ConfigMap does not change running Pods. A `rollout restart` is needed.
- Data in a PVC survives a rollout restart, because it lives outside the Pod.
## Ingress (08-ingress)

Path-based and host-based routing to two small apps, on a separate Kind cluster (`ingress-lab`).

### How to run

kind create cluster --name ingress-lab --config 08-ingress/kind-ingress.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl apply -f 08-ingress/app1.yaml -f 08-ingress/app2.yaml
kubectl apply -f 08-ingress/ingress.yaml
curl http://localhost:8080/app1

### Notes

- Ingress needs a controller. ingress-nginx is retired, so this is for learning only. Gateway API is the newer way.
- Kind needs `extraPortMappings` and the `ingress-ready=true` label for this to work on localhost.
- The Ingress class name must match the controller (`nginx`), or no controller picks up the rule.
## StatefulSet (09-statefulset)

Three Pods with fixed names (`db-0`, `db-1`, `db-2`), each with its own PVC from `volumeClaimTemplates`, behind a headless Service.

### How to run

kubectl apply -f 09-statefulset/headless-svc.yaml
kubectl apply -f 09-statefulset/statefulset.yaml

### What I learned

- Pods start one by one in order, and a deleted Pod comes back with the same name and the same data.
- Deleting a StatefulSet does not delete its PVCs. Delete them separately.
- A headless Service gives each Pod its own DNS name, like `db-1.db-svc`.
## Taints and tolerations (10-taints)

kubectl taint nodes <node> dedicated=special:NoSchedule
kubectl apply -f 10-taints/taint-demo.yaml

- A taint is on the node, a toleration is on the Pod. A toleration only allows a Pod to land there, it does not force it.
- NoSchedule blocks new Pods. NoExecute also removes running Pods.
- Remove a taint with the same command and a `-` at the end.

## HPA (11-autoscaling)

Install metrics-server first. On Kind it needs the `--kubelet-insecure-tls` flag (local practice only).

kubectl apply -f 11-autoscaling/hpa-app.yaml
kubectl apply -f 11-autoscaling/hpa.yaml
kubectl get hpa php-apache --watch

- HPA needs `resources.requests.cpu` on the Pods, because utilization is measured against requests.
- Scale-up is fast, scale-down waits about 5 minutes.
- `maxReplicas` is a hard ceiling.
## DaemonSet (12-daemonset)

kubectl apply -f 12-daemonset/daemonset.yaml

- A DaemonSet runs one Pod on every node, and adds one when a new node joins.
- There is no `replicas` field.
- The control-plane node has a taint, so a toleration is needed to run there too.
