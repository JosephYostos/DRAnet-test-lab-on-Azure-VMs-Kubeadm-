# DRAnet Test Lab on Azure (VMs + kubeadm)

This guide walks you through provisioning Azure infrastructure, setting up a Kubernetes cluster with **Cilium** (primary CNI) and **NRI**, deploying the **DRAnet** driver, and running a demo pod to claim DRAnet network resources.

> **Current date:** 2026-02-11

---

## Table of Contents

1. [Provision Azure Infrastructure](#1-provision-azure-infrastructure)  
2. [OS & Kubernetes Prerequisites (All Nodes)](#2-os--kubernetes-prerequisites-all-nodes)  
3. [Initialize Control Plane (Control Plane Node Only)](#3-initialize-control-plane-control-plane-node-only)  
4. [Install Cilium (Primary CNI)](#4-install-cilium-primary-cni)  
5. [Join Worker Nodes](#5-join-worker-nodes)  
6. [Configure NRI Plugin (Each Node)](#6-configure-nri-plugin-each-node)  
7. [Deploy DRAnet Driver](#7-deploy-dranet-driver)  
8. [Verify SliceResources](#8-verify-sliceresources)  
9. [Create DeviceClass](#9-create-deviceclass)  
10. [Create ResourceClaimTemplate](#10-create-resourceclaimtemplate)  
11. [Create Demo Pod](#11-create-demo-pod)  

---

## 1️⃣ Provision Azure Infrastructure

### 1.1 Create Resource Group

```bash
az group create --name Joe-RG --location westeurope
```

### 1.2 Create VNet and Subnets

```bash
# Management subnet
az network vnet create \
  --resource-group Joe-RG \
  --name vnet-k8s \
  --address-prefix 192.168.0.0/16 \
  --subnet-name subnet-mgmt \
  --subnet-prefix 192.168.1.0/24

# Data subnet
az network vnet subnet create \
  --resource-group Joe-RG \
  --vnet-name vnet-k8s \
  --name subnet-data \
  --address-prefix 192.168.2.0/24
```

### 1.3 Create NSG (SSH only)

```bash
az network nsg create --resource-group Joe-RG --name nsg-k8s

az network nsg rule create \
  --resource-group Joe-RG \
  --nsg-name nsg-k8s \
  --name AllowSSH \
  --priority 101 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --destination-port-ranges 22
```

### 1.4 Create NICs

```bash
# Control plane
az network nic create \
  --resource-group Joe-RG \
  --name nic-cp \
  --vnet-name vnet-k8s \
  --subnet subnet-mgmt \
  --network-security-group nsg-k8s

# Worker 1
az network nic create \
  --resource-group Joe-RG \
  --name nic-w1-mgmt \
  --vnet-name vnet-k8s \
  --subnet subnet-mgmt \
  --network-security-group nsg-k8s

az network nic create \
  --resource-group Joe-RG \
  --name nic-w1-data \
  --vnet-name vnet-k8s \
  --subnet subnet-data

# Worker 2
az network nic create \
  --resource-group Joe-RG \
  --name nic-w2-mgmt \
  --vnet-name vnet-k8s \
  --subnet subnet-mgmt \
  --network-security-group nsg-k8s

az network nic create \
  --resource-group Joe-RG \
  --name nic-w2-data \
  --vnet-name vnet-k8s \
  --subnet subnet-data
```

### 1.5 Create VMs

```bash
# Control plane
az vm create \
  --resource-group Joe-RG \
  --name k8s-cp-01 \
  --image Ubuntu2404 \
  --size Standard_D4s_v6 \
  --nics nic-cp \
  --admin-username azureuser \
  --generate-ssh-keys

# Worker 1
az vm create \
  --resource-group Joe-RG \
  --name k8s-worker-01 \
  --image Ubuntu2404 \
  --size Standard_D4s_v6 \
  --nics nic-w1-mgmt nic-w1-data \
  --admin-username azureuser \
  --generate-ssh-keys

# Worker 2
az vm create \
  --resource-group Joe-RG \
  --name k8s-worker-02 \
  --image Ubuntu2404 \
  --size Standard_D4s_v6 \
  --nics nic-w2-mgmt nic-w2-data \
  --admin-username azureuser \
  --generate-ssh-keys
```

**Note:** Assign public IPs and enable **JIT** in the Azure Portal for SSH access.

---

## 2️⃣ OS & Kubernetes Prerequisites (All Nodes)

### 2.1 Update OS and install dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https curl containerd
```

### 2.2 Configure containerd for systemd cgroups

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### 2.3 Install Kubernetes packages (v1.34)

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### 2.4 Configure kernel & sysctl

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

---

## 3️⃣ Initialize Control Plane (Control Plane Node Only)

```bash
sudo kubeadm init --pod-network-cidr=10.0.0.0/8

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Save the `kubeadm join ...` command for worker nodes.

---

## 4️⃣ Install Cilium (Primary CNI)

### 4.1 Install Cilium CLI

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi

curl -L --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```

### 4.2 Install Cilium v1.18.5 (non-exclusive CNI)

```bash
cilium install --version 1.18.5 --set cni.exclusive=false
```

### 4.3 Validate installation

```bash
cilium status --wait
cilium connectivity test
kubectl get nodes -o wide
```

---

## 5️⃣ Join Worker Nodes

Run the saved `kubeadm join ...` command on **each** worker node.

---

## 6️⃣ Configure NRI Plugin (Each Node)

```bash
sudo cp /etc/containerd/config.toml /tmp

sudo bash -c 'cat << EOF >> /etc/containerd/config.toml
[plugins."io.containerd.nri.v1.nri"]
  disable = false
  disable_connections = false
  plugin_config_path = "/etc/nri/conf.d"
  plugin_path = "/opt/nri/plugins"
  plugin_registration_timeout = "5s"
  plugin_request_timeout = "2s"
  socket_path = "/var/run/nri/nri.sock"
EOF'

sudo systemctl restart containerd
```

---

## 7️⃣ Deploy DRAnet Driver

```bash
kubectl apply -f https://raw.githubusercontent.com/google/dranet/refs/heads/main/install.yaml
```

---

## 8️⃣ Verify SliceResources

```bash
kubectl get resourceslice
```

Expected output:

```text
NAME                          NODE            DRIVER    POOL            AGE
k8s-cp-01-dra.net-clbhp       k8s-cp-01       dra.net   k8s-cp-01       74s
k8s-worker-01-dra.net-rqqxf   k8s-worker-01   dra.net   k8s-worker-01   74s
k8s-worker-02-dra.net-6ms8x   k8s-worker-02   dra.net   k8s-worker-02   74s
```

---

## 9️⃣ Create DeviceClass

Create `deviceclass.yaml`:

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: dranet-eth
spec:
  selectors:
    - cel:
        expression: device.attributes["dra.net"].alias == "Network Device"
```

Apply it:

```bash
kubectl apply -f deviceclass.yaml
```

---

## 🔟 Create ResourceClaimTemplate

Create `resourceclaimtemplate.yaml`:

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: dranet-eth-claim
spec:
  spec:
    devices:
      requests:
      - name: reapply-interfaces-template
        exactly:
          deviceClassName: dranet-eth
```

Apply it:

```bash
kubectl apply -f resourceclaimtemplate.yaml
```

---

## 1️⃣1️⃣ Create Demo Pod

Create `demo-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dra-net-demo
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    resources:
      claims:
      - name: net
  resourceClaims:
  - name: net
    resourceClaimTemplateName: dranet-eth-claim
```

Deploy and verify:

```bash
kubectl apply -f demo-pod.yaml
kubectl get pods -o wide
kubectl describe pod dra-net-demo
```
