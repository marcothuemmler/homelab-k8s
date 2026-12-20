# Homelab K8s Infrastructure

![Proxmox VE](https://img.shields.io/badge/Proxmox%20VE-9.0.11-FF0000?logo=proxmox&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-1.14-623CE6?logo=terraform&logoColor=white)
![ansible-core](https://img.shields.io/badge/ansible--core-2.20+-EE0000?logo=ansible&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.35+-326CE5?logo=kubernetes&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange?logo=ubuntu&logoColor=white)

This repository contains the Infrastructure as Code that powers
my personal Kubernetes homelab on Proxmox VE.

Originally built as a disposable learning environment for my CKAD
preparation, it has since evolved into the foundation of my
day-to-day homelab.

The primary goal is to make Kubernetes infrastructure easy to
rebuild, experiment with, upgrade and tear down.

## Design Goals

- Rebuild the entire cluster with minimal manual intervention
- Tear down infrastructure just as easily
- Understand Kubernetes from the operating system upwards
- Keep infrastructure and platform services separate
- Prefer simplicity over unnecessary abstraction

## Non-Goals

- A universal Kubernetes deployment framework
- Support for multiple infrastructure providers
- Highly available control plane
- Production-grade multi-tenancy

---

## Project Structure

```
.
├── Makefile            # Automation commands
├── terraform/          # VM provisioning
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── README.md
└── ansible/            # K8s cluster configuration
    ├── cluster.yml     # Initial deployment
    ├── upgrade.yml     # Version upgrades
    ├── requirements.yml
    ├── preflight.yml
    ├── inventory.ini.example
    ├── roles/
    └── README.md
```

---

## Quick Start

After [initial setup](#initial-setup), run:

```bash
make all           # Provision VMs + deploy K8s cluster
```

Or run individual steps:

```bash
make plan          # Preview VM changes
make apply         # Provision VMs
make preflight     # Check SSH and wait for cloud-init
make deploy        # Deploy K8s cluster
make upgrade       # Upgrade K8s cluster to newer version
make clean         # Destroy all Terraform-managed VMs
```

> **Warning:** `make all`, `make apply` and `make clean` use `-auto-approve`. `make clean` deletes all managed VMs and their local data.

## Initial Setup

1. [Create the Proxmox template](terraform/README.md#template-creation).
2. [Configure `terraform.tfvars`](terraform/README.md#configuration).
3. [Set up Ansible and `inventory.ini`](ansible/README.md#setup).
4. Run `make init` from the repository root.

---

## Architecture

```
Template creation (qm)
  ↓
Terraform provisions VMs from template
  ↓
cloud-init (SSH keys, network config, user setup)
  ↓
Ansible configures all nodes (swap, kernel modules, containerd)
  ↓
kubeadm init on control plane
  ↓
CNI deployment
  ↓
Token-based worker join
  ↓
Kubelet CSR approver and Metrics Server
```

**Infrastructure:** 1 control plane node + N worker nodes on Proxmox VE. VMs cloned from Ubuntu 24.04 cloud-init template with Terraform, configured via Ansible roles.

---

## Design Decisions

**Ubuntu over Talos**: Direct experience with K8s components (kubeadm, kubelet, containerd), kernel tuning, and troubleshooting at the OS level. Talos abstracts these away.

**Infrastructure-only scope**: Covers Kubernetes nodes, pod networking and resource metrics. Clean separation of infrastructure and platform layers.

**Manual template creation**: One-time setup doesn't warrant automation complexity.
