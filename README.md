---

````markdown
# Quickly Set Up a Multi-Node Kubernetes Cluster on Ubuntu

This guide walks you through setting up a Kubernetes cluster on **Ubuntu 24.04** using **kubeadm**, **containerd** as the container runtime, and **Weave Net** as the networking plugin.  

We’ll build a **3-node cluster**:
- 1 Control Plane (master)
- 2 Worker Nodes

---

## 📋 Prerequisites

- **OS**: Ubuntu 24.04  
- **CPU**: 2 vCPUs  
- **RAM**: 2 GB  
- **Disk**: 20 GB  
- All nodes must communicate over the same network.  

---

## 🪜 Steps

### Step 1: Enable IPv4 Packet Forwarding
```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
````

### Step 2: Disable Swap

```bash
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
```

### Step 3: Install containerd

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y containerd.io
```

Configure containerd:

```bash
sudo nano /etc/containerd/config.toml
# (replace content with recommended config.toml)
sudo systemctl restart containerd
```

### Step 4: Install Kubernetes Components

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Step 5: Initialize the Control Plane

Create `kubeadm-config.yaml`:

```yaml
kind: ClusterConfiguration
apiVersion: kubeadm.k8s.io/v1beta4
kubernetesVersion: v1.31.1
networking:
  podSubnet: 10.10.0.0/16
controlPlaneEndpoint: "192.168.30.20:6443"
---
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
cgroupDriver: systemd
```

Run init:

```bash
sudo kubeadm init --config kubeadm-config.yaml
```

Set up kubeconfig:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Step 6: Install Weave Net

```bash
curl -fsSL https://reweave.azurewebsites.net/k8s/v1.31/net.yaml -o weave-net.yaml
```

Edit `weave-net.yaml` → set pod subnet:

```yaml
- name: IPALLOC_RANGE
  value: 10.10.0.0/16
```

Apply:

```bash
kubectl apply -f weave-net.yaml
```

### Step 7: Join Worker Nodes

On each worker, repeat **Steps 1–4**, then run the join command from control plane:

```bash
sudo kubeadm join 192.168.30.20:6443 --token <token> \
 --discovery-token-ca-cert-hash sha256:<hash>
```

Retrieve join command if needed:

```bash
sudo kubeadm token create --print-join-command
```

### Step 8: Verify Cluster

```bash
kubectl get nodes
```

Expected output:

```
NAME     STATUS   ROLES           AGE   VERSION
cp       Ready    control-plane   7m    v1.31.1
w1       Ready    <none>          60s   v1.31.1
w2       Ready    <none>          50s   v1.31.1
```

---


---

```

---

```

