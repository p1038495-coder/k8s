# Scheduler Profiles — Simple examples & implementation plan

This repository shows **simple, copy-pasteable examples** to help you understand Kubernetes **scheduler profiles** and how to run separate schedulers (multi-scheduler). It includes:

* small `KubeSchedulerConfiguration` YAML examples
* manifests to run an additional scheduler as a Deployment (ConfigMap + SA + RBAC + Deployment)
* a test Pod that uses the custom scheduler
* step-by-step implementation plan and Git commands

> ⚠️ These examples are educational/demo: replace placeholders (image tags, cluster names, RBAC scope) before using in production. Use least privilege for RBAC in production.

---

## Repo structure (what to commit)

```
scheduler-profiles/
├─ configs/
│  ├─ my-scheduler-2-config.yaml
│  └─ my-scheduler-3-config.yaml
├─ manifests/
│  ├─ sa-my-scheduler-2.yaml
│  ├─ crb-my-scheduler-2.yaml
│  ├─ cm-my-scheduler-2.yaml
│  ├─ deploy-my-scheduler-2.yaml
│  └─ test-pod-my-scheduler-2.yaml
└─ README.md
```

---

## 1) Simple scheduler config examples (configs/*.yaml)

### a) `configs/my-scheduler-2-config.yaml`

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: my-scheduler-2
    plugins:
      # Example: disable the default TaintToleration score plugin and enable two custom plugins
      score:
        disabled:
          - name: TaintToleration
        enabled:
          - name: MyCustomPluginA
          - name: MyCustomPluginB
```

### b) `configs/my-scheduler-3-config.yaml` (example disabling all preScore/score plugins)

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: my-scheduler-3
    plugins:
      preScore:
        disabled:
          - name: "*"
      score:
        disabled:
          - name: "*"
```

These files are minimal: they declare a `schedulerName` and a small `plugins` configuration. In real clusters you may need more fields (leader election, client connection, etc.).

---

## 2) Run a custom scheduler using those configs (manifests/)

Below are the manifests (one can keep them in `manifests/`), but the README contains them for quick understanding.

### a) ServiceAccount for the scheduler (`manifests/sa-my-scheduler-2.yaml`)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-scheduler-2
  namespace: kube-system
```

### b) ClusterRoleBinding (demo: cluster-admin) (`manifests/crb-my-scheduler-2.yaml`)

> Demo convenience: binds the SA to `cluster-admin` so the scheduler can watch pods/nodes. **Replace with least privilege in production.**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: my-scheduler-2-cluster-admin
subjects:
  - kind: ServiceAccount
    name: my-scheduler-2
    namespace: kube-system
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

### c) ConfigMap containing the scheduler configuration (`manifests/cm-my-scheduler-2.yaml`)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-scheduler-2-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler-2
        plugins:
          score:
            disabled:
              - name: TaintToleration
            enabled:
              - name: MyCustomPluginA
              - name: MyCustomPluginB
```

### d) Deployment to run the custom scheduler (`manifests/deploy-my-scheduler-2.yaml`)

* It mounts the `ConfigMap` as `/etc/kubernetes/config/config.yaml` and passes `--config`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler-2
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-scheduler-2
  template:
    metadata:
      labels:
        app: my-scheduler-2
    spec:
      serviceAccountName: my-scheduler-2
      containers:
        - name: kube-scheduler
          # replace <KUBE_SCHEDULER_IMAGE> with appropriate image like k8s.gcr.io/kube-scheduler:<VERSION>
          image: <KUBE_SCHEDULER_IMAGE>
          command:
            - /usr/local/bin/kube-scheduler
          args:
            - --config=/etc/kubernetes/config/config.yaml
            - --v=2
          volumeMounts:
            - name: config
              mountPath: /etc/kubernetes/config
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: my-scheduler-2-config
```

> Note: In some distros the kube-scheduler binary path or image entrypoint may differ — adapt as needed.

### e) Test pod that asks to be scheduled by `my-scheduler-2` (`manifests/test-pod-my-scheduler-2.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-my-scheduler-2
spec:
  schedulerName: my-scheduler-2
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
```

---

## 3) Step-by-step implementation plan

1. Create the repo and files locally (see structure above).
2. Replace placeholders:

   * `<KUBE_SCHEDULER_IMAGE>` → your kube-scheduler image (match your cluster version)
   * Audit RBAC and replace `cluster-admin` with least privilege rules if needed
3. Commit files to Git (commands below).
4. Apply manifests to the cluster (ConfigMap, SA, CRB, Deployment):

```bash
# from repo root
kubectl apply -f manifests/sa-my-scheduler-2.yaml
kubectl apply -f manifests/crb-my-scheduler-2.yaml
kubectl apply -f manifests/cm-my-scheduler-2.yaml
kubectl apply -f manifests/deploy-my-scheduler-2.yaml
```

(Or apply the whole folder at once: `kubectl apply -f manifests/`)

5. Wait until the deployment is ready:

```bash
kubectl -n kube-system rollout status deployment/my-scheduler-2
kubectl -n kube-system get pods -l app=my-scheduler-2
```

6. Test scheduling a Pod using your scheduler:

```bash
kubectl apply -f manifests/test-pod-my-scheduler-2.yaml
kubectl get pods -o wide
# check where the pod landed, check events if pending
kubectl describe pod nginx-my-scheduler-2
```

7. Inspect scheduler logs for debugging:

```bash
# find the pod name first
kubectl -n kube-system get pods -l app=my-scheduler-2
kubectl -n kube-system logs <my-scheduler-2-pod-name>
```

8. Iterate: edit `configs/my-scheduler-2-config.yaml`, then update the ConfigMap and rollout restart deployment:

```bash
kubectl create configmap my-scheduler-2-config -n kube-system --from-file=config.yaml=configs/my-scheduler-2-config.yaml --dry-run=client -o yaml | kubectl apply -f -
kubectl -n kube-system rollout restart deployment/my-scheduler-2
```

---

## 4) Git workflow (one-time example)

```bash
git init
git add .
git commit -m "Add scheduler profile examples and manifests"
# create repo on GitHub/GitLab and then
git remote add origin <YOUR_REMOTE_URL>
git branch -M main
git push -u origin main
```

---

## 5) Notes & troubleshooting

* Make sure the scheduler container image matches your Kubernetes control plane version. The scheduler code interacts with cluster API; a large version skew might cause problems.
* If pods remain `Pending`, check `kubectl describe pod` and the scheduler logs.
* For production, create RBAC rules granting only the minimal verbs required (watch/list/get on pods/nodes/namespaces/events, etc.).
* You can run multiple schedulers at once — each listens for pods that specify its `schedulerName`. The default scheduler continues to place pods that do not specify a `schedulerName`.

---

## 6) Next steps / expansions (ideas)

* Add health/readiness probes to the scheduler Deployment.
* Use a DaemonSet or static pod on control plane node(s) if preferred.
* Add `pluginConfig` sections to pass plugin-specific arguments.
* Add CI that validates the YAMLs (kubeval, kubeconform) before pushing.

---

