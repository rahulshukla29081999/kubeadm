# 🚀 Kubernetes Cluster Setup on AWS using kubeadm

This guide provides step-by-step instructions to set up a Kubernetes cluster on AWS EC2 instances using kubeadm.

---

## 📌 Prerequisites

- Ubuntu OS (Xenial or later)
- sudo privileges
- Internet access
- AWS EC2 instance type: **t2.medium or higher**
- All instances must be in the same Security Group

---

# ☁️ AWS Setup

## 🔐 Security Group Configuration

Ensure the following ports are allowed:

- **Port 22** → SSH Access  
- **Port 6443** → Kubernetes API Server  

---

## 🖥️ EC2 Instance Setup

Perform the following steps on **BOTH Master & Worker Nodes**

---

## 1️⃣ Disable Swap

```bash
sudo swapoff -a
```

---

## 2️⃣ Load Required Kernel Modules

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

---

## 3️⃣ Configure Sysctl Parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

```bash
sudo sysctl --system
```

### ✅ Verify

```bash
lsmod | grep br_netfilter
lsmod | grep overlay
```

---

# 📦 Install Containerd (Container Runtime)

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```bash
sudo apt-get update
sudo apt-get install -y containerd.io
```

## Generate Default Configuration

```bash
containerd config default | sed -e 's/SystemdCgroup = false/SystemdCgroup = true/' \
-e 's/sandbox_image = "registry.k8s.io/pause:3.6"/sandbox_image = "registry.k8s.io/pause:3.9"/' \
| sudo tee /etc/containerd/config.toml
```

```bash
sudo systemctl restart containerd
sudo systemctl status containerd
```

---

# ☸️ Install Kubernetes Components

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

# 🎯 Master Node Setup (Execute ONLY on Master)

## 1️⃣ Initialize the Cluster

```bash
sudo kubeadm init
```

---

## 2️⃣ Configure kubeconfig

```bash
mkdir -p "$HOME"/.kube
sudo cp -i /etc/kubernetes/admin.conf "$HOME"/.kube/config
sudo chown "$(id -u)":"$(id -g)" "$HOME"/.kube/config
```

---

## 3️⃣ Install Network Plugin (Calico)

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calico.yaml
```

---

## 4️⃣ Generate Join Command

```bash
kubeadm token create --print-join-command
```

Copy the generated command.

---

# 👷 Worker Node Setup

## 1️⃣ Reset (If Needed)

```bash
sudo kubeadm reset
```

---

## 2️⃣ Join the Cluster

Example format:

```bash
sudo kubeadm join <MASTER_PRIVATE_IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH> \
--cri-socket "unix:///run/containerd/containerd.sock" \
--v=5
```

---

# ✅ Verify Cluster

On Master Node:

```bash
kubectl get nodes
```

Expected Output:

- Master → Ready  
- Worker → Ready  

---

# 📌 Important Notes

- Ensure all nodes can communicate internally.
- Security group must allow port 6443.
- Always use t2.medium or higher.
- Swap must remain disabled.

If any issue occurs:

```bash
journalctl -xeu kubelet
```

---

# 🎉 Kubernetes Cluster Setup Completed

You now have:

- 1 Master Node  
- Multiple Worker Nodes  
- Calico Networking  
- Containerd Runtime  
- kubeadm Managed Cluster  

Happy Learning 🚀
