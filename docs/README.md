# Run Proxmox VE on IBM Cloud VPC bare metal servers

These pages explain how Proxmox VE runs on an IBM Cloud VPC bare metal server and how the install was done, for a reader who is new to both Proxmox VE and VPC.

![The Proxmox VE on IBM Cloud VPC series in reading order. Flow: Concepts 1 to 6 to Tutorials 1 to 10; Tutorials 1 to 10 to Tutorials 11 to 26; Tutorials 11 to 26 to Tutorials 27 to 30; Tutorials 27 to 30 to Troubleshooting 1 to 4. Numbered items: 1, Concepts explain the terms, the architecture, the speeds and the guest network choices; 2, Tutorials 1 to 10 build and protect one host and tear the lab down; 3, Tutorials 11 to 26 build a cluster across zones; 4, Tutorials 27 to 30 add backup, snapshots, containers and the firewall.](images/proxmox-series-reading-order.drawio.svg)

[Download the diagram](images/proxmox-series-reading-order.drawio.svg) to open and edit it in draw.io.

The diagram shows the pages in reading order: concepts, then one host, then the cluster, then more features, with troubleshooting pages for common faults. Bold items are the parts this page describes; grey items are the surrounding context.

1. Concepts explain the terms, the architecture, the speeds and the guest network choices
2. Tutorials 1 to 10 build and protect one host and tear the lab down
3. Tutorials 11 to 26 build a cluster across zones
4. Tutorials 27 to 30 add backup, snapshots, containers and the firewall

## Concepts

- [Understanding Proxmox VE on IBM Cloud VPC bare metal](concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md): the terms and the design idea.
- [Architecture of Proxmox VE on IBM Cloud VPC bare metal](concepts/02-architecture-of-proxmox-ve-on-vpc-bare-metal.md): the resources, the diagram and the traffic flows.
- [Measured speeds of Proxmox VE on IBM Cloud VPC bare metal](concepts/03-measured-speeds-of-proxmox-ve-on-vpc-bare-metal.md): network, disk, CPU and memory figures from one guest, and what they do not show.
- [How the virtualisation platforms differ on VPC](concepts/04-how-the-virtualisation-platforms-differ.md): Platform9, Proxmox VE and OpenShift Virtualization side by side.
- [Which Proxmox VE features work on IBM Cloud VPC](concepts/05-proxmox-ve-features-on-ibm-cloud-vpc.md): each feature, and whether it was tested.
- [Choose a guest network for Proxmox VE on IBM Cloud VPC](concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md): every way to connect a guest, and which ones have been run.

## Tutorials for one host (in the order to follow them)

1. [Install Proxmox VE on VPC bare metal, part 1: the server](tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md): the subnet, security groups, helper and install, with every command.
2. [Install Proxmox VE on VPC bare metal, part 2: guest VMs](tutorials/02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md): the VLAN-aware bridge, a guest VM, the host's VLAN 100 interface and the network check.
3. [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](tutorials/03-backing-up-proxmox-ve-on-vpc-with-veeam.md): add the host and the worker, create the job, run a full backup and two incremental backups.
4. [Restore a Proxmox VE VM with Veeam on IBM Cloud VPC](tutorials/04-restoring-a-proxmox-ve-vm-with-veeam.md): restore to a new VM and to the original, restore one file, and an Instant Recovery that failed.
6. [Add more Proxmox VE guests on IBM Cloud VPC bare metal](tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md): the steps for guest 2 and every later guest.
7. [Reach a Proxmox VE guest from the internet on IBM Cloud VPC](tutorials/07-reaching-a-proxmox-ve-guest-from-the-internet.md): a floating IP and an inbound rule limited to one address.
8. [Patch and secure the Proxmox VE host on IBM Cloud VPC](tutorials/08-patching-and-securing-the-proxmox-ve-host.md): package upgrade, reboot, key-only SSH, a second factor and port 8006.
9. [Add a Windows guest to Proxmox VE and back it up](tutorials/09-adding-a-windows-guest-to-proxmox-ve-on-vpc.md): an unattended Windows Server 2022 install, a Veeam backup and a restore to a new VM.
10. [Tear down the Proxmox VE lab on IBM Cloud VPC](tutorials/10-tearing-down-the-proxmox-ve-lab-on-vpc.md): the order that removed every lab resource, including the cluster, and the searches that prove nothing is left.

## Tutorials for a cluster and more features

11. [Build a two-host Proxmox VE cluster on IBM Cloud VPC](tutorials/11-building-a-two-host-proxmox-ve-cluster-on-vpc.md): a second host in another zone, a VPC file share as shared storage and a live migration between the zones.
12. [Connect Proxmox VE guests with NAT or routes on IBM Cloud VPC](tutorials/12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.md): outbound NAT, a forwarded port and a routed network that uses a VPC route.
13. [Put Proxmox VE guests on more VLANs and subnets on IBM VPC](tutorials/13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.md): a second VLAN, a second subnet and the bridge setting that both need.
14. [Give a Proxmox VE guest two network cards on IBM Cloud VPC](tutorials/14-giving-a-proxmox-ve-guest-two-network-cards.md): a second card on another VLAN and the source-based route that it needs.
15. [Use Proxmox VE SDN for guest networks on IBM Cloud VPC](tutorials/15-using-proxmox-ve-sdn-on-vpc-bare-metal.md): a simple zone with NAT and a VLAN zone on two hosts.
16. [Stretch Proxmox VE guest networks across two IBM VPC zones](tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md): a VXLAN network across zones and what a move does to NAT, VPC-addressed and routed guests.
17. [Use jumbo frames, IPv6 and bonding on VPC bare metal](tutorials/17-using-jumbo-frames-ipv6-and-bonding-on-vpc-bare-metal.md): packets up to 8972 bytes, what IPv6 does on a VPC and why a bond of PCI interfaces does not fail over.
18. [Use VPC file shares as storage for Proxmox VE hosts](tutorials/18-using-vpc-file-shares-as-proxmox-ve-storage.md): share speed by IOPS setting, from both zones, and why block volumes do not attach.
19. [Back up a two-host Proxmox VE cluster with Veeam](tutorials/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md): the cluster in the Veeam console, a guest that moved hosts, and a restore with a data check.
20. [Replicate Proxmox VE guests between two VPC zones with ZFS](tutorials/20-replicating-proxmox-ve-guests-between-vpc-zones-with-zfs.md): a replication job across zones and online and offline moves that use it.
21. [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](tutorials/21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md): monitors, OSDs, two pools and a guest on Ceph, and why one host holds all the copies.
22. [Check the network and firewall of a Proxmox VE cluster](tutorials/22-checking-the-network-and-firewall-of-a-two-zone-cluster.md): the cluster link, and a datacenter firewall rule that blocks one source.
23. [Run Proxmox VE high availability across two VPC zones](tutorials/23-running-high-availability-across-two-vpc-zones.md): a host failure with two votes and with three, and what the recovery loses.
24. [Add a third host and three Ceph monitors to Proxmox VE](tutorials/24-adding-a-third-host-and-three-ceph-monitors.md): order a third server, join it, remove the QDevice and give Ceph seven OSDs.
25. [Restart Ceph guests after a Proxmox VE host fails](tutorials/25-running-ceph-with-copies-on-two-hosts.md): a pool with copies on two hosts, the settings that keep it running and a guest that restarts on another host.
26. [Remove a host from a Proxmox VE cluster and join it again](tutorials/26-removing-a-host-from-a-proxmox-ve-cluster-and-joining-it-again.md): take a host with Ceph out, why the join is refused, and how to separate the host and rebuild.
27. [Back up Proxmox VE guests with Proxmox Backup Server](tutorials/27-backing-up-proxmox-ve-guests-with-proxmox-backup-server.md): install PBS on a VSI, back up and restore guests, restore one file, and a comparison with Veeam.
28. [Use snapshots, templates and clones on Proxmox VE storage](tutorials/28-using-snapshots-templates-and-clones-on-proxmox-ve.md): snapshot and rollback times on ZFS, Ceph and a file share, memory snapshots, templates, and full and linked clones.
29. [Run LXC containers on Proxmox VE on VPC bare metal](tutorials/29-running-containers-on-proxmox-ve-on-vpc-bare-metal.md): a container on the guest network, snapshots, restart moves between zones, and a container under high availability on Ceph.
30. [Use the Proxmox VE firewall on a VPC bare metal host](tutorials/30-using-the-proxmox-ve-firewall-on-a-vpc-bare-metal-host.md): host and guest rules, what they block that a security group allows, and a safety timer against lock-out.

## Troubleshooting

- [Why does a VPC bare metal order fail for capacity?](troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md)
- [Why does a VPC server have no internet access?](troubleshooting/02-why-a-vpc-server-has-no-internet-access.md)
- [Why does Proxmox local storage reject VM disks?](troubleshooting/03-why-proxmox-local-storage-rejects-vm-disks.md)
- [Why does Veeam fail for a Proxmox guest that moved hosts?](troubleshooting/04-why-veeam-fails-for-a-proxmox-guest-that-moved-hosts.md)
