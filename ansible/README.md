# Kubernetes Cluster Setup

`cluster.yml` installs containerd and Kubernetes on Ubuntu VMs, initializes the control plane and joins the workers.

---

## Prerequisites

- ansible-core 2.20+
- Ubuntu 24.04 VMs (provisioned via Terraform - see `../terraform/`)
- SSH access with sudo privileges

---

## Setup

Install missing Ansible collections if needed:

```bash
ansible-galaxy collection install -r requirements.yml
```

1. Copy the example inventory:

    ```bash
    cp inventory.ini.example inventory.ini
    ```

2. Update `inventory.ini` with your VM hostnames, IP addresses and SSH user.

---

## Usage

Skip preflight and deployment if you already ran `make all`.

Run preflight checks to verify connectivity:

```bash
ansible-playbook preflight.yml
```

Deploy the cluster:

```bash
ansible-playbook cluster.yml
```

Upgrade Kubernetes:

```bash
# Update k8s_version in group_vars/all.yml first
ansible-playbook upgrade.yml
```

Verify deployment:

```bash
kubectl get nodes
kubectl top nodes
```

---

## Playbook Structure

### cluster.yml - Initial Deployment

Applies these roles in sequence:

**All nodes:**
- `common` - Disables swap and configures system settings
- `containerd` - Installs and configures container runtime
- `k8s_prereqs` - Installs kubeadm, kubelet, kubectl

**Control plane:**
- `k8s_master` - Runs kubeadm init and sets up pod network

**Worker nodes:**
- `k8s_worker` - Installs `nfs-common` for NFS volumes and joins workers to the cluster

**Control plane after worker join:**
- `kubelet_csr_approver` - Approves kubelet serving certificates using inventory node names and IPv4 addresses
- `metrics_server` - Installs Metrics Server and waits for the Metrics API

Use the Kubernetes node names as inventory names and static IPv4 addresses for `ansible_host`. The approver uses these entries as pod host aliases.

`kubeadm init` enables `serverTLSBootstrap` on new clusters. Running `make deploy` on an existing cluster applies both deployments but leaves the kubelet configuration unchanged.

### upgrade.yml - Version Upgrades

Applies these roles in sequence (one node at a time):

**Control plane:**
- `upgrade_control_plane` - Upgrades kubeadm, applies the upgrade, drains the node, updates kubelet and kubectl, then uncordons the node

**Worker nodes:**
- `upgrade_worker` - Drains node, upgrades kubeadm/kubelet/kubectl, applies node upgrade, uncordons

## Configuration

**Key variables** (`group_vars/all.yml`):
- `k8s_version` - Kubernetes version (e.g., "1.35")
- `k8s_repo_url` - APT repository URL for K8s packages
- `pod_network_cidr` - Pod network CIDR (example: `10.244.0.0/16`)
- `cni_manifest_url` - CNI manifest URL
- `kubelet_csr_approver_version` - Controller image and RBAC release
- `metrics_server_manifest_url` - Metrics Server manifest URL
