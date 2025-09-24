# Kubernetes Namespaces Demo

This guide shows how to work with Kubernetes namespaces, create them using commands and manifests, deploy resources inside them, and set a default namespace context.

---

## 1. Check Existing Namespaces
```bash
kubectl get ns
````

---

## 2. Create a Namespace (Imperative)

```bash
kubectl create namespace dev
kubectl get ns
```

---

## 3. Create a Namespace using Manifest

```bash
root@cp:~/k8s/namespaces# cat namespace.yml 
apiVersion: v1
kind: Namespace
metadata:
  name: dev1
```

### Apply the manifest

```bash
root@cp:~/k8s/namespaces# kubectl create -f namespace.yml 
namespace/dev1 created
```

### Verify

```bash
root@cp:~/k8s/namespaces# kubectl get ns
NAME                   STATUS   AGE
default                Active   3d20h
dev                    Active   3m55s
dev1                   Active   4s
kube-node-lease        Active   3d20h
kube-public            Active   3d20h
kube-system            Active   3d20h
kubernetes-dashboard   Active   39h
```

✅ Now `dev1` namespace is available.

---

## 4. Deploy a Pod in Namespace

### Pod manifest

```bash
root@cp:~/k8s/namespaces# cat pod-defination.yml 
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: dev
  labels:
    environment: dev
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 8080
```

### Apply the Pod

```bash
root@cp:~/k8s/namespaces# kubectl apply -f pod-defination.yml 
Error from server (NotFound): error when creating "pod-defination.yml": namespaces "dev" not found
```

### Create the namespace first

```bash
root@cp:~/k8s/namespaces# kubectl create ns dev
namespace/dev created
```

### Apply again

```bash
root@cp:~/k8s/namespaces# kubectl apply -f pod-defination.yml 
pod/nginx-pod created
```

### Verify pod

```bash
root@cp:~/k8s/namespaces# kubectl get pod -n dev
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          7s
```

---

## 5. Switch Context to a Namespace

Set the default namespace so you don’t need `-n` each time.

```bash
root@cp:~/k8s/namespaces# kubectl config set-context $(kubectl config current-context) --namespace=dev1
Context "kubernetes-admin@kubernetes" modified.
root@cp:~/k8s/namespaces#
```

✅ Now all `kubectl` commands will default to **`dev1`** namespace.

---

# Summary

* Created namespaces using both command and manifest
* Deployed a pod inside a namespace
* Handled the "namespace not found" error
* Switched default context to `dev1` namespace


