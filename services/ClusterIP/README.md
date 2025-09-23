# Kubernetes Service - ClusterIP Example

This guide demonstrates how to create and test a **ClusterIP** service in Kubernetes.

---

## 1. Service Definition (`svc.yml`)

```yaml
apiVersion: v1
kind: Service 
metadata:
  name: clusterip
spec:
  type: ClusterIP
  selector:
    app: myapp
    type: front-end
  ports:
  - targetPort: 80
    port: 80
````

---

## 2. Apply the Service

```bash
kubectl apply -f svc.yml
```

**Output:**

```
service/clusterip created
```

---

## 3. Verify the Service

```bash
kubectl get svc
```

**Output:**

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
clusterip    ClusterIP   10.97.140.207   <none>        80/TCP    7s
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   3d4h
```

---

## 4. Check Pods with Labels

```bash
kubectl get pods --show-labels
```

**Output:**

```
NAME                                READY   STATUS    RESTARTS   AGE     LABELS
myapp-deployment-7fcbcb694f-c67fv   1/1     Running   1          6h48m   app=myapp,pod-template-hash=7fcbcb694f,type=front-end
myapp-deployment-7fcbcb694f-gl2fb   1/1     Running   1          6h48m   app=myapp,pod-template-hash=7fcbcb694f,type=front-end
myapp-deployment-7fcbcb694f-jlc2s   1/1     Running   1          6h48m   app=myapp,pod-template-hash=7fcbcb694f,type=front-end
myapp-deployment-7fcbcb694f-ngc4j   1/1     Running   1          6h48m   app=myapp,pod-template-hash=7fcbcb694f,type=front-end
myapp-deployment-7fcbcb694f-zwv4h   1/1     Running   1          6h48m   app=myapp,pod-template-hash=7fcbcb694f,type=front-end
```

---

## 5. Show Service with Labels

```bash
kubectl get svc --show-labels
```

**Output:**

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE    LABELS
clusterip    ClusterIP   10.97.140.207   <none>        80/TCP    36s    <none>
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   3d4h   component=apiserver,provider=kubernetes
```

---

## 6. Show Service with Wide Output

```bash
kubectl get svc -o wide
```

**Output:**

```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE    SELECTOR
clusterip    ClusterIP   10.97.140.207   <none>        80/TCP    45s    app=myapp,type=front-end
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   3d4h   <none>
```

---

## 7. Check Pod Details with Wide Output

```bash
kubectl get pods -o wide
```

**Output:**

```
NAME                                READY   STATUS    RESTARTS   AGE     IP            NODE   NOMINATED NODE   READINESS GATES
myapp-deployment-7fcbcb694f-c67fv   1/1     Running   1          6h49m   10.10.192.4   w2     <none>           <none>
myapp-deployment-7fcbcb694f-gl2fb   1/1     Running   1          6h49m   10.10.192.3   w2     <none>           <none>
myapp-deployment-7fcbcb694f-jlc2s   1/1     Running   1          6h49m   10.10.240.1   w1     <none>           <none>
myapp-deployment-7fcbcb694f-ngc4j   1/1     Running   1          6h49m   10.10.192.2   w2     <none>           <none>
myapp-deployment-7fcbcb694f-zwv4h   1/1     Running   1          6h49m   10.10.240.4   w1     <none>           <none>
```

---

## 8. Test the ClusterIP Service

```bash
curl 10.97.140.207:80
```

**Output (nginx default page):**

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>
</html>
```

---

✅ **ClusterIP service successfully created and tested!**

```

Do you want me to also include a **diagram (YAML + pods + ClusterIP)** in the README to visually explain how the service routes traffic?
```

