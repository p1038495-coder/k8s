
```markdown
# Kubernetes NodePort Service & Deployment Example

This repository demonstrates a Kubernetes **Deployment** running NGINX pods and a **NodePort Service** exposing them externally.

---

## Directory Structure

```

k8s/
├── deployments/
│   └── deployment.yaml
├── services/
│   └── NodePort/
│       └── svc.yml
├── pod/
├── replicaset/
├── replication-controller/
├── k8s-installation/
└── k8s-ui/

````

---

## 1. Deployment: `myapp-deployment`

**File:** `deployments/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: myapp-deployment-label
    type: front-end
spec:
  replicas: 5
  selector:
    matchLabels:
      type: front-end
  template:
    metadata:
      name: nginx-pod
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
````

**Explanation:**

* **replicas: 5** → 5 pods will run simultaneously.
* **selector.matchLabels** → Deployment manages pods labeled `type: front-end`.
* **Pod template labels** → Must match the selector for proper management.
* **Container** → Runs NGINX version 1.14.2.

---

## 2. NodePort Service: `node-port-service-name`

**File:** `services/NodePort/svc.yml`

```yaml
apiVersion: v1
kind: Service 
metadata:
  name: node-port-service-name
spec:
  type: NodePort
  selector:
    app: myapp
    type: front-end
  ports:
  - targetPort: 80
    port: 80
    nodePort: 30008
```

**Explanation:**

* **type: NodePort** → Exposes the service externally on a node IP.
* **selector** → Routes traffic to pods labeled `app: myapp` and `type: front-end`.
* **ports:**

  * `targetPort: 80` → Port inside the pod.
  * `port: 80` → Port inside the cluster.
  * `nodePort: 30008` → External port accessible on any node IP.

---

## 3. Cluster Nodes

Check nodes using:

```bash
kubectl get nodes -o wide
```

Example output:

```
NAME   STATUS   ROLES           INTERNAL-IP
cp     Ready    control-plane   192.168.122.53
w1     Ready    worker          192.168.122.135
w2     Ready    worker          192.168.122.215
```

---

## 4. Verify Pods & Service

**Check pods:**

```bash
kubectl get pod -o wide
```

**Check services:**

```bash
kubectl get svc -o wide
```

Example output:

```
NAME                     TYPE        CLUSTER-IP      PORT(S)        SELECTOR
node-port-service-name   NodePort    10.102.132.61   80:30008/TCP   app=myapp,type=front-end
```

---

## 5. Access NGINX

**Direct pod access:**

```bash
curl <pod-ip>
```

**External access via NodePort:**

```bash
curl http://<node-ip>:30008
```

Example:

```bash
curl http://192.168.122.215:30008
```

You should see the NGINX default welcome page:

```
Welcome to nginx!
```

---

## 6. Summary

* Deployment ensures **5 NGINX pods** are running and managed automatically.
* NodePort Service exposes pods externally for access outside the cluster.
* Labels and selectors ensure the Service targets the correct pods.
* NodePort is suitable for **development and testing environments**.


