# Kubernetes Learning

Hands-on Kubernetes examples using **Minikube**: Deployments, Services, Secrets, and ConfigMaps.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

```bash
minikube start --driver=docker
```

## Repo structure

```
.
├── commands.md                 # Useful minikube & kubectl commands
├── notes.md                    # Quick notes from practice
├── nginx-example/              # Simple nginx Deployment + Service
└── mongo-configurations/       # MongoDB + mongo-express stack
    ├── mongo-secret.yaml
    ├── mongo-configmap.yaml
    ├── mongo.yaml
    └── mongo-express.yaml
```

## Nginx example

Basic Deployment (2 replicas) and ClusterIP Service.

```bash
cd nginx-example
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl get pods,svc
```

## MongoDB + mongo-express

Deploys MongoDB (internal ClusterIP) and mongo-express (LoadBalancer UI) on Minikube.

### Architecture

```
Browser → mongo-express-service (LoadBalancer / NodePort 30000)
                ↓
         mongo-express pod
                ↓
         mongodb-service (ClusterIP :27017)
                ↓
           mongodb pod
```

### Apply order

Secrets and ConfigMaps must exist before the Deployments that reference them.

```bash
cd mongo-configurations

kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-configmap.yaml
kubectl apply -f mongo.yaml
kubectl apply -f mongo-express.yaml
```

### Open the UI (Minikube)

```bash
minikube service mongo-express-service
```

Browser basic auth (from the Secret):

| Field    | Value    |
|----------|----------|
| Username | `admin`  |
| Password | `pass`   |

MongoDB root credentials in the Secret are base64-encoded `username` / `password` (demo only — do not use in production).

### Check status

```bash
kubectl get pods,svc,secret,configmap
kubectl logs -f deployment/mongo-express-deployment
kubectl logs -f deployment/mongodb-deployment
```

### Clean up

```bash
kubectl delete -f mongo-express.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-configmap.yaml
kubectl delete -f mongo-secret.yaml
```

## Concepts covered

| Resource    | Purpose |
|-------------|---------|
| Deployment  | Run and scale pods (nginx, MongoDB, mongo-express) |
| Service     | Stable networking — ClusterIP (internal) / LoadBalancer (external) |
| Secret      | Credentials for MongoDB and mongo-express basic auth |
| ConfigMap   | Non-sensitive config (`database_url` → `mongodb-service`) |

## Notes

- Env var values in YAML must be **strings** (quote numbers, e.g. `value: "27017"`).
- Service `type` belongs under `spec`, not under `selector`.
- `nodePort` is only valid with `type: NodePort` or `type: LoadBalancer`.
- Minikube is for local learning. Production uses managed clusters (EKS, GKE, AKS) or self-managed Kubernetes.

More commands: see [`commands.md`](./commands.md).

Reference Video: https://www.youtube.com/watch?v=X48VuDVv0do
