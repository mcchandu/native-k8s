# ArgoCD Installation

## 1. Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 2. Wait for pods to be ready

```bash
kubectl wait --for=condition=available --timeout=120s deployment/argocd-server -n argocd
```

## 3. Expose ArgoCD UI via NodePort

By default ArgoCD server uses a ClusterIP. Patch it to NodePort:

```bash
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "NodePort", "ports": [{"port": 443, "nodePort": 30443}]}}'
```

Access UI at: https://<NODE_IP>:30443

## 4. Get the initial admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

Login: admin / <password from above>

## 5. Apply the Application manifest

```bash
kubectl apply -f argocd/app.yaml
```

ArgoCD will sync and deploy the sample-app automatically.
