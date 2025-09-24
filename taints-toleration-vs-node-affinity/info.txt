
# Kubernetes: Taints, Tolerations, and Node Affinity


---

## 🚫 Taints and Tolerations

### Concept
- **Taint (on node):** Repels pods from being scheduled on the node.  
- **Toleration (on pod):** Allows the pod to be scheduled on a tainted node.  
- ❌ Pods **without a matching toleration** will **not** be scheduled on a tainted node.  
- ✅ Pods **with a toleration** are allowed, but not guaranteed, to run there.

### Example

#### Add a taint to a node
```bash
kubectl taint nodes node1 dedicated=blue:NoSchedule
````

This means: *Only pods that tolerate `dedicated=blue` can run on this node.*

#### Pod manifest with toleration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: toleration-pod
spec:
  containers:
  - name: nginx
    image: nginx
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
```

---

## 🎯 Labels and Node Affinity

### Concept

* **Labels (on node):** Key-value pairs used to describe node properties.
* **NodeSelector (simple):** Pods are scheduled only on nodes with matching labels.
* **NodeAffinity (advanced):** Provides more expressive rules for scheduling.
* ✅ Ensures pods run **only on specific nodes**.

### Example

#### Label a node

```bash
kubectl label node node1 color=blue
```

#### Pod manifest with NodeAffinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
spec:
  containers:
  - name: nginx
    image: nginx
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

---

## 🛡️ Combined Approach: Taints + Tolerations + Node Affinity

Sometimes you want **full control**:

* Ensure the pod **can only** run on your chosen node(s).
* Prevent **other pods** from being scheduled there.

This is achieved by combining **taints, tolerations, and node affinity**.

### Steps

#### 1. Label the node

```bash
kubectl label node node1 role=blue
```

#### 2. Taint the node

```bash
kubectl taint nodes node1 dedicated=blue:NoSchedule
```

#### 3. Pod manifest with toleration + nodeAffinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: strict-pod
spec:
  containers:
  - name: nginx
    image: nginx
  tolerations:                     # Tolerate the node’s taint
  - key: "dedicated"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
  affinity:                         # Match the node’s label
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: role
            operator: In
            values:
            - blue
```

✅ Now:

* Only nodes labeled `role=blue` are eligible.
* Only pods with the toleration can run there.
* Unwanted pods are repelled by the taint.


## ✅ Summary

* **Taints & Tolerations:**

  * *"Don’t schedule here unless allowed."*

* **Labels + Node Affinity:**

  * *"Only schedule here."*

* **Combined:**

  * *"Only my pod can run here, nothing else."*

👉 Use the combined method when you need **strict workload isolation**.

