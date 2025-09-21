# Kubernetes Pod Creation Demo

This guide shows how to create and manage a simple **nginx Pod** in Kubernetes.

## Prerequisites

* A running Kubernetes cluster
* `kubectl` installed and configured

## 1. Verify Nodes

```bash
kubectl get nodes
```

Example:

```
NAME   STATUS   ROLES           AGE   VERSION
cp     Ready    control-plane   17h   v1.31.13
w1     Ready    worker          56m   v1.31.13
w2     Ready    worker          57m   v1.31.13
```

## 2. Create a Pod

```bash
kubectl run nginx --image=nginx
```

## 3. Check Pod Status (command use to check pod)

```bash
kubectl get pod
```

Example:

```
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          71s
```

## 4. Describe Pod (for details)

```bash
kubectl describe pod nginx
```

## 5. Test Connectivity (from control plane or worker node)

```bash
ping <POD_IP>
```

Example:

```bash
ping 10.10.240.1
```

 Pod is running successfully!




