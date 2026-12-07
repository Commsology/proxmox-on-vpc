# Which Proxmox VE features work on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Which Proxmox VE features worked on an IBM Cloud VPC bare metal server in this lab, which were not tested, and why VPC changes some of them.

Proxmox VE is a Linux host that runs virtual machines (VMs) and containers and manages them from a web interface. On a VPC bare metal server, the host sees only the physical server. The VPC knows the server's network interfaces and nothing about the VMs behind them. That one fact explains most of the entries in the next table.

![Which Proxmox VE features run on IBM Cloud VPC. Flow: Guest VMs and to VLAN interfaces (guest address); Cluster, live migration, to File shares (shared storage); Backup with Veeam or to Security groups (ports). Numbered items: 1, Guests and containers run on the host and use VLAN interfaces for VPC addresses; 2, Clustering features work across two zones with limits; 3, Backup works with Veeam and with Proxmox Backup Server.](../images/05-proxmox-ve-features-on-ibm-cloud-vpc.drawio.svg)

[Download the diagram](../images/05-proxmox-ve-features-on-ibm-cloud-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows the features of Proxmox VE and the VPC objects that each one depends on. Bold items are the parts this page describes; grey items are the surrounding context.

1. Guests and containers run on the host and use VLAN interfaces for VPC addresses
2. Clustering features work across two zones with limits
3. Backup works with Veeam and with Proxmox Backup Server

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page uses **tested** for a feature that was run in the lab and checked, and **not tested** for one that was not run. A feature is not marked as working or failing unless it was tested.

## The features, one by one

| Feature | What it gives you | Status in the lab | What to know on VPC |
|---|---|---|---|
| Install from the official ISO | A supported Proxmox VE host | Tested | Boots over IBM's network boot with an answer file. See [Install, part 1](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md). |
| Linux VMs (KVM) with cloud-init | VMs that set their own name, address and keys | Tested | A guest needs its own VLAN interface in the VPC and the interface's MAC address. See [Add more guests](../tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md). |
| Windows VMs with VirtIO drivers | Windows Server on the host | Tested | No cloud-init, so the address is set inside Windows. The QEMU guest agent did not start. See [Add a Windows guest](../tutorials/09-adding-a-windows-guest-to-proxmox-ve-on-vpc.md). |
| Storage on the host's disk | Directory and ZFS storage | Tested | One NVMe disk: `local` (files, QCOW2 disks) and `local-zfs`. See [Why does Proxmox local storage reject VM disks?](../troubleshooting/03-why-proxmox-local-storage-rejects-vm-disks.md). |
| Guest networking with VLANs | Guests on their own VPC addresses | Tested | One VLAN interface, reserved IP and security group per guest. DHCP answers only for the interface's own MAC address. |
| Guest reachable from the internet | A guest with a public address | Tested | A floating IP on the guest's VLAN interface, and an inbound rule limited to one address. See [Reach a guest from the internet](../tutorials/07-reaching-a-proxmox-ve-guest-from-the-internet.md). |
| Web interface and API hardening | Key-only SSH, a second factor, fewer open ports | Tested | See [Patch and secure the host](../tutorials/08-patching-and-securing-the-proxmox-ve-host.md). |
| Patching | Package upgrade and reboot | Tested | The `pve-no-subscription` repository was used. A reboot returned all guests with `onboot` set. |
| Backup and restore with Veeam | Full and incremental backups, whole-VM restore, file restore, Instant Recovery | Tested | Veeam logs in over SSH and runs a worker VM on the host. See [Back up with Veeam](../tutorials/03-backing-up-proxmox-ve-on-vpc-with-veeam.md) and [Restore with Veeam](../tutorials/04-restoring-a-proxmox-ve-vm-with-veeam.md). |
| Replication between hosts | Copies of a guest's disk on another host | Tested | ZFS replication across zones, with online and offline moves. See [Replicate guests with ZFS](../tutorials/20-replicating-proxmox-ve-guests-between-vpc-zones-with-zfs.md). |
| Backup of a cluster with Veeam | Backups of guests on several hosts | Tested | Each host needs its own worker. Veeam did not follow a guest that moved hosts. See [Back up a two-host cluster](../tutorials/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md) and [Why does Veeam fail for a Proxmox guest that moved hosts?](../troubleshooting/04-why-veeam-fails-for-a-proxmox-guest-that-moved-hosts.md). |
| Proxmox host firewall | A firewall on the host | Tested | It blocked a port that the VPC security group allowed, and needs the datacenter option on. See [Use the Proxmox VE firewall](../tutorials/30-using-the-proxmox-ve-firewall-on-a-vpc-bare-metal-host.md). |

## More features

| Feature | What it gives you | Status in the lab | What to know on VPC |
|---|---|---|---|
| Proxmox VM snapshots | Point-in-time copies kept by Proxmox | Tested | A snapshot took 0.5 s on ZFS and 10.6 s on a file share. A memory snapshot on a file share lost the memory file. See [Use snapshots, templates and clones](../tutorials/28-using-snapshots-templates-and-clones-on-proxmox-ve.md). |
| Proxmox Backup Server | Proxmox's own backup tool | Tested | Installed on a VSI in the VPC. A second backup of a 30 GiB guest took 2 seconds. See [Back up guests with Proxmox Backup Server](../tutorials/27-backing-up-proxmox-ve-guests-with-proxmox-backup-server.md). |
| Cluster of two or more hosts | One management view of several servers | Tested | Three hosts in two zones with quorum, a QDevice for two hosts, and removing and joining a host. See [Build a two-host cluster](../tutorials/11-building-a-two-host-proxmox-ve-cluster-on-vpc.md), [Check the network and firewall](../tutorials/22-checking-the-network-and-firewall-of-a-two-zone-cluster.md) and [Remove a host and join it again](../tutorials/26-removing-a-host-from-a-proxmox-ve-cluster-and-joining-it-again.md). The cluster-capacity failure of the first attempt is in [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md). |
| Live migration and high availability | Move or restart a VM on another host | Tested | An online move between zones took 7 to 8 seconds. Whether a guest keeps its address depends on its network. A host failure needs three votes to restart guests. See [Stretch guest networks across zones](../tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md), [Run high availability](../tutorials/23-running-high-availability-across-two-vpc-zones.md) and [Restart Ceph guests after a host fails](../tutorials/25-running-ceph-with-copies-on-two-hosts.md). |
| Shared storage (NFS, Ceph) | Disks that more than one host can reach | Tested | A VPC file share as NFS, and Ceph on the NVMe disks of two hosts, with its limits. See [Use VPC file shares as storage](../tutorials/18-using-vpc-file-shares-as-proxmox-ve-storage.md), [Run Ceph](../tutorials/21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md) and [Add a third host and three Ceph monitors](../tutorials/24-adding-a-third-host-and-three-ceph-monitors.md). |
| Containers (LXC) | Light Linux containers | Tested | A running container cannot move online: a restart move took 9 s with about 6.6 s without ping. See [Run LXC containers](../tutorials/29-running-containers-on-proxmox-ve-on-vpc-bare-metal.md). |
| Software-defined networking (SDN) | Virtual networks managed by Proxmox | Tested | A simple zone with NAT, a VLAN zone and a VXLAN network across zones. See [Use SDN](../tutorials/15-using-proxmox-ve-sdn-on-vpc-bare-metal.md). |
| VM templates and clones | Fast creation of similar VMs | Tested | A full clone of a 10 GB disk took 5 s and a linked clone 1.6 s, on ZFS, Ceph and a file share. See [Use snapshots, templates and clones](../tutorials/28-using-snapshots-templates-and-clones-on-proxmox-ve.md). |

## What the web interface shows

The storage list of the Datacenter has two entries: `local`, a directory, and `local-zfs`, a ZFS pool. Both are local to the one server, and neither is shared.

![The Proxmox VE Datacenter Storage page listing local (Directory, shared No) and local-zfs (ZFS, shared No)](../images/console/proxmox-datacenter-storage.jpg)

Figure 1. The storage of the lab host, as it was at the single-host stage.

The Cluster page says the host is a standalone node. Create Cluster and Join Cluster are the buttons that start a cluster. They were not used.

![The Proxmox VE Datacenter Cluster page with the text Standalone node - no cluster defined and an empty list of cluster nodes](../images/console/proxmox-datacenter-cluster-standalone.jpg)

Figure 2. The host as a standalone node, before the cluster was built.

## What this means for a design

- **One host works today.** A single server runs Linux and Windows guests that have their own VPC addresses, can be reached from the internet, and are protected by Veeam.
- **Each guest costs a VLAN interface.** The IBM Cloud console showed "Using 6 of 256 available network attachments" for the lab server, so one server can hold up to 256 attachments, which include the host's own interface. Plan the number of guests against that figure.
- **Clustering works, with limits.** Live migration, high availability, replication and shared storage were tested on three hosts in two zones. Whether a guest keeps its address across a move depends on its network (see tutorial 16); two hosts cannot restart guests after a failure without a third vote; and Ceph with copies on two hosts needs `min_size 1` to keep running through the loss of a host.

## Next steps

- [How the virtualisation platforms differ on VPC](04-how-the-virtualisation-platforms-differ.md)
- [Architecture of Proxmox VE on IBM Cloud VPC bare metal](02-architecture-of-proxmox-ve-on-vpc-bare-metal.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Proxmox VE administration guide: containers](https://pve.proxmox.com/pve-docs/chapter-pct.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
