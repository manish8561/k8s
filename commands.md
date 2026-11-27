# minikube commands

- minicube start command

```bash
    minikube start --driver=docker
```

# kubectl commands:

- Deployment
```bash
kubectl get deployment

kubectl apply -f nginx-deployment.yaml
```
- command for status of deployment and also for debugging output in a file
    ```
    kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yaml
    ```

- Service 
```bash
kubectl get service

kubectl apply -f nginx-service.yaml

```

- Pods
```bash
kubectl get pod -n <namespace> or withount -n will be default namespace

kubectl get pod -o wide
```

- debugging log command
```
kubectl logs -f <PODNAME>
```
