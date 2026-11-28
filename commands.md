# minikube commands

- minicube start command

    ```bash
        minikube start --driver=docker
    ```

- minicube assign ip to k8s service
    ```bash
        minikube service mongo-express-service
    ```

- minicube command to enable ingress
    ```bash
    minikube addons enable ingress
    ```

---

## kubectl commands:

- Secret
    ```bash
    kubectl apply -f mongo-secret.yaml

    kubectl get secret
    ```
    - command to view the secert in kubectl
    ```bash
    kubectl get secret <secret-name> -o yaml
    ```


- Deployment:
    ```bash
    kubectl get deployment

    kubectl apply -f nginx-deployment.yaml
    ```

    - command for status of deployment and also for debugging output in a file:
        ```
        kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yaml
        ```

- Delete the deployment:
    ```bash
    kubectl delete -f nginx-deployment.yaml

    kubectl delete nginx-deployment
    ```

- Service:
    ```bash
    kubectl get service

    kubectl apply -f nginx-service.yaml
    ```

- Pod:
    ```bash
    kubectl get pod -n <namespace> or withount -n will be default namespace

    kubectl get pod -o wide
    ```

- Namespace:
    ```bash
    kubectl get namespace

    kubectl create namespace my-namespace
    ```
- Ingress:
    ```bash
    kubectl get ingress

    kubectl get ingress -n kubernetes-dashboard --watch
    ```
    - command to check the defautl backend of the kubernetes-dashboard
        ```
        kubectl describe ingress dashboard-ingress -n kubernetes-dashboard
        ```

- debugging log command
    ```bash
    kubectl logs -f <PODNAME>
    ```

---
- bash command to create secert with base64
    ```bash
    echo -n 'username' | base64
    echo -n 'password' | base64
    ```

- bash command to decode base64 string
    ```bash
    echo dXNlcm5hbWU= | base64 -d
    ```

---

# Helm and Helm chart
Helm is the package manager for kubernetes.

- commands:
    ```
    helm install <chartname>
    helm upgrade <chartname>
    helm rollback <chartname>
    helm get <chartname>
    ```