# How the virtualisation platforms differ on VPC

Platform9, Proxmox VE and OpenShift Virtualization run VMs on KVM. The layer that manages the VMs decides how you network, store and back them up on VPC.

| | Platform9 Private Cloud Director | Proxmox VE | OpenShift Virtualization (KubeVirt) |
|---|---|---|---|
| Management layer | OpenStack: Nova for compute, Neutron for networks, Cinder for volumes, Glance for images | A Debian Linux host with its own cluster software and web interface (no Kubernetes, no OpenStack) | Kubernetes: the KubeVirt operator runs each VM inside a pod |
| What a VM is | A Nova instance, a QEMU process on a hypervisor host | A QEMU process managed by Proxmox (containers use LXC) | A QEMU process inside a `virt-launcher` pod, described by a `VirtualMachine` object |
| Disks | Cinder volumes on a backend (the Platform9 lab used an NFS file share) | Storage definitions on the host: local, NFS, Ceph and others. The lab used the local disks, as `local` (directory) and `local-zfs` | Persistent volume claims from a CSI storage class |
| Networks | Neutron networks, here a VLAN network on the host | Linux bridges and VLANs on the host. The lab used one VLAN-aware bridge, `vmbr0`, with VLAN 100 for guests | The cluster network (OVN-Kubernetes), with extra networks for VM-style addressing |
| Who runs the management layer | Platform9. The lab ran the free Community Edition on one VSI | You, on the host | On IBM Cloud, Red Hat OpenShift Virtualization Service (ROVS) is managed for you |
| Veeam route | Plug-in for the Universal Hypervisor API: an appliance VM and worker VMs run inside Platform9 | Veeam's Proxmox plug-in. Veeam logs in to the host over SSH and starts a worker VM on the host | Veeam's plug-in for KubeVirt and OpenShift Virtualization |

![Where each virtualisation platform runs on IBM Cloud VPC. Flow: Platform9 Private Cloud Director to VNI and VLAN interfaces; Proxmox VE host to VNI and VLAN interfaces; OpenShift Virtualization to VNI and VLAN interfaces. Numbered items: 1, Platform9 Private Cloud Director runs on its own bare metal host; 2, Proxmox VE runs on a bare metal host; 3, OpenShift Virtualization runs VMs on an OpenShift bare metal worker.](../images/04-how-the-virtualisation-platforms-differ.drawio.svg)

[Download the diagram](../images/04-how-the-virtualisation-platforms-differ.drawio.svg) to open and edit it in draw.io.

The diagram shows where Platform9, Proxmox VE and OpenShift Virtualization run: all three need a VPC bare metal server. Bold items are the parts this page describes; grey items are the surrounding context.

1. Platform9 Private Cloud Director runs on its own bare metal host
2. Proxmox VE runs on a bare metal host
3. OpenShift Virtualization runs VMs on an OpenShift bare metal worker

## Terms used in this page

- **KVM**: Kernel-based Virtual Machine, the Linux feature that lets a host run virtual machines at near hardware speed.
- **QEMU**: the program that emulates a VM's hardware and runs each guest on a KVM host.
- **VNI**: virtual network interface, the VPC object that gives a guest its own address, security group and MAC address. [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md) defines it in full.
- **OpenStack**: an open source cloud platform. Nova runs compute, Neutron runs networks, Cinder runs volumes and Glance stores images.
- **KubeVirt**: the Kubernetes add-on that runs each VM inside a pod. OpenShift Virtualization is Red Hat's product built on it.
- **LXC**: Linux containers, which Proxmox VE runs next to VMs.
- **CSI storage class**: the Kubernetes setting that tells the cluster which storage driver creates a volume.

## What this means on VPC bare metal

- A VPC knows a bare metal host and the network interfaces you attach to it. It does not know the virtual machines behind the host. Whatever manages the VMs must hand each guest an address that VPC will deliver to.
- For Proxmox VE that means one VLAN interface per guest on the host's network interface, each with its own VNI and reserved IP, and the VNI's MAC address on the guest's network card. [Add more Proxmox VE guests on IBM Cloud VPC bare metal](../tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md) shows the steps.
- The Veeam worker VM needs its own VLAN interface and the host needs one too, so that the worker and the Veeam server can reach each other. [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](../tutorials/03-backing-up-proxmox-ve-on-vpc-with-veeam.md) shows the route.
- Backup tools talk to the management layer, not to the hypervisor alone. For Proxmox VE, Veeam logs in to the host over SSH. A host setting that stops that login also stops the backup.

## Next steps

- [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md)
- [Architecture of Proxmox VE on IBM Cloud VPC bare metal](02-architecture-of-proxmox-ve-on-vpc-bare-metal.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: containers](https://pve.proxmox.com/pve-docs/chapter-pct.html)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
