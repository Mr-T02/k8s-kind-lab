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

## What I learned

- Pods without a manager do not come back after delete.
- Service and ReplicaSet find Pods by labels.
- Rolling update replaces Pods one by one, and `kubectl rollout undo` goes back.
- PVC delete with `Retain` keeps the data.
