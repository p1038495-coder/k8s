# Kubernetes: Imperative vs Declarative

This document explains the difference between **Imperative** and **Declarative** approaches in Kubernetes using `kubectl` commands.

---

## Imperative Commands

Imperative commands tell Kubernetes *exactly what to do* step by step. They are quick for testing but not ideal for long-term management.

### Examples:

```bash
# Create a Pod with an NGINX image
kubectl run --image=nginx nginx

# Expose the deployment on port 80
kubectl expose deployment nginx --port 80

# Scale the deployment to 5 replicas
kubectl scale deployment nginx --replicas=5

# Create resources from a YAML file
kubectl create -f nginx.yaml

# Delete resources from a YAML file
kubectl delete -f nginx.yaml

# Create a deployment with an image
kubectl create deployment --image=nginx nginx

# Edit an existing deployment
kubectl edit deployment nginx

# Update image of a deployment
kubectl set image deployment nginx nginx=nginx:1.18

# Replace resources from a YAML file
kubectl replace -f nginx.yaml
````

---

## Declarative Commands

Declarative commands define the *desired state* in a YAML manifest. Kubernetes ensures that the cluster matches this state.

### Example:

```bash
# Apply changes defined in the YAML file
kubectl apply -f nginx.yaml
```

---

## Key Differences

| Aspect              | Imperative                         | Declarative                         |
| ------------------- | ---------------------------------- | ----------------------------------- |
| **Approach**        | Direct commands to perform actions | Define the desired state in YAML    |
| **Use case**        | Quick tasks, testing, debugging    | Production, long-term management    |
| **Reproducibility** | Harder to reproduce consistently   | Easy to version control and reapply |
| **Best practice**   | Not recommended for production     | Recommended for production          |

---

## Summary

* **Imperative:** Good for quick testing and one-time changes.
* **Declarative:** Best for consistent, repeatable, and production-ready workflows.

👉 Always prefer **Declarative (`kubectl apply -f`)** for managing Kubernetes workloads.

