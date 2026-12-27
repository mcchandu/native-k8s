# native-k8s

GitOps repository for a bare-metal Kubernetes cluster (1 master + 1 worker).

## Stack

| Component   | Access                          | Port  |
|-------------|---------------------------------|-------|
| Prometheus  | `http://<NODE_IP>:30090`        | 30090 |
| Grafana     | `http://<NODE_IP>:30300`        | 30300 |
| Sample App  | `http://<NODE_IP>:30080`        | 30080 |
| ArgoCD UI   | `https://<NODE_IP>:30443`       | 30443 |

Replace `<NODE_IP>` with your worker node IP (`kubectl get nodes -o wide`).

---

## Deploy Order

### 1. Monitoring (Prometheus + Grafana)

```bash
kubectl apply -f monitoring/namespace.yaml
kubectl apply -f monitoring/prometheus/rbac.yaml
kubectl apply -f monitoring/prometheus/configmap.yaml
kubectl apply -f monitoring/prometheus/deployment.yaml
kubectl apply -f monitoring/prometheus/service.yaml
kubectl apply -f monitoring/grafana/datasource-configmap.yaml
kubectl apply -f monitoring/grafana/deployment.yaml
kubectl apply -f monitoring/grafana/service.yaml
```

Verify:

```bash
kubectl get pods -n monitoring
```

### 2. ArgoCD

Follow [argocd/install-notes.md](argocd/install-notes.md).

After ArgoCD is running, edit `argocd/app.yaml` and set your repo URL, then:

```bash
kubectl apply -f argocd/app.yaml
```

ArgoCD will deploy `sample-app/` automatically and keep it in sync.

### 3. Sample App (manual fallback, skip if using ArgoCD)

```bash
kubectl apply -f sample-app/namespace.yaml
kubectl apply -f sample-app/deployment.yaml
kubectl apply -f sample-app/service.yaml
```

---

## Grafana Setup

1. Open `http://<NODE_IP>:30300`
2. Login: **admin / admin123** (change after first login)
3. Prometheus datasource is pre-configured — go to **Explore** to query metrics immediately.
4. Import dashboards from grafana.com:
   - **Node Exporter Full** → ID `1860` (requires node-exporter, see note below)
   - **Kubernetes cluster monitoring** → ID `6417`
   - **Pod resource usage** → ID `747`

> **Note:** To get node-level CPU/memory metrics (dashboard 1860), deploy node-exporter:
> ```bash
> kubectl apply -f https://raw.githubusercontent.com/prometheus/node_exporter/master/examples/systemd/node-exporter.service
> ```
> Or use the community DaemonSet:
> ```bash
> kubectl apply -f https://raw.githubusercontent.com/bibinwilson/kubernetes-node-exporter/master/daemonset.yaml
> ```

---

## Repo Structure

```
native-k8s/
├── monitoring/
│   ├── namespace.yaml
│   ├── prometheus/
│   │   ├── rbac.yaml
│   │   ├── configmap.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── grafana/
│       ├── datasource-configmap.yaml
│       ├── deployment.yaml
│       └── service.yaml
├── argocd/
│   ├── install-notes.md
│   └── app.yaml
├── sample-app/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── README.md
```
