# Kubernetes Dashboard Setup with Helm

## Overview

This document provides step-by-step instructions to install and access the Kubernetes Dashboard using Helm, including setting up a ServiceAccount and generating a bearer token.

## Prerequisites

* Kubernetes cluster up and running
* kubectl installed and configured
* curl installed
* Access to the cluster as a user with sufficient privileges

## 1. Install Helm

Run the following command to install Helm:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify Helm installation:

```bash
helm version
```

## 2. Add Kubernetes Dashboard Helm Repository

```bash
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm repo update
```

## 3. Deploy Kubernetes Dashboard

```bash
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard \
  --create-namespace --namespace kubernetes-dashboard
```

Verify pods:

```bash
kubectl get pods -n kubernetes-dashboard
```

## 4. Expose the Dashboard

### Option A: NodePort (Edited Service)

After deployment, you can edit the `kubernetes-dashboard-kong-proxy` service to change it from ClusterIP to NodePort, making it accessible from the node IP:

```bash
kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard-kong-proxy
```

* Change `type: ClusterIP` to `type: NodePort`
* Save the file

Check the assigned NodePort:

```bash
kubectl -n kubernetes-dashboard get svc kubernetes-dashboard-kong-proxy
```

Example output:

```
kubernetes-dashboard-kong-proxy   NodePort   10.108.234.134   <none>        443:31872/TCP
```

Access the Dashboard via:

```
https://<node-ip>:31872
```

### Option B: Port-forward

```bash
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443 --address=0.0.0.0
```

Access via:

```
https://<node-ip>:8443
```

## 5. Create ServiceAccount and ClusterRoleBinding

### ServiceAccount

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
EOF
```

### ClusterRoleBinding

```bash
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
EOF
```

## 6. Generate Bearer Token

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

Copy the token and use it to login to the Dashboard under **Token** authentication.

## 7. Notes

* The Dashboard uses a self-signed certificate; your browser may show a warning.
* For production, use a ServiceAccount with minimal permissions instead of cluster-admin.
* If you prefer, clean up the temporary ServiceAccount and binding after use:

```bash
kubectl -n kubernetes-dashboard delete sa admin-user
kubectl delete clusterrolebinding admin-user-binding
```

