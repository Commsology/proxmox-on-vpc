# Understanding Proxmox VE on IBM Cloud VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-18 -->

Proxmox VE runs on an IBM Cloud VPC bare metal server with its own VPC address, and its guest VMs get VPC addresses through VLAN interfaces.

![How a Proxmox VE guest gets a VPC address. Flow: Helper VSI to Proxmox VE host (iPXE install); Proxmox VE host to Bridge vmbr0; Bridge vmbr0 to Guest VM (VLAN tag); VLAN interface to Guest VM (MAC address); VLAN interface to Subnet (VPC address). Numbered items: 1, The host runs Proxmox VE on a bare metal server and has its own VPC address on the PCI interface; 2, The bridge connects the PCI interface and the guests and carries VLAN tags; 3, The guest VM sends its traffic into the bridge; 4, The VLAN interface and VNI give the guest its VPC address.](../images/01-understanding-proxmox-ve-on-ibm-cloud-vpc.drawio.svg)

[Download the diagram](../images/01-understanding-proxmox-ve-on-ibm-cloud-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows a Proxmox VE host on a VPC bare metal server, the VLAN interface and VNI that give each guest a VPC address, and the helper server that installs the host. Bold items are the parts this page describes; grey items are the surrounding context.

1. The host runs Proxmox VE on a bare metal server and has its own VPC address on the PCI interface
2. The bridge connects the PCI interface and the guests and carries VLAN tags
3. The guest VM sends its traffic into the bridge
4. The VLAN interface and VNI give the guest its VPC address

## Terms used in this page

- **Proxmox VE (PVE)**: Proxmox Virtual Environment. A platform for running virtual machines and containers. It is based on Debian GNU/Linux, is completely open source, and has a web interface on TCP port 8006. <!-- ev: pve-what -->
- **Hypervisor**: software that runs virtual machines on a physical server.
- **KVM and LXC**: the two virtualization technologies of Proxmox VE. KVM (Kernel-based Virtual Machine) runs virtual machines, and LXC (Linux Containers) runs containers. <!-- ev: pve-what -->
- **VM**: virtual machine. One guest operating system that the hypervisor runs. In this page, **guest** means a VM.
- **Bridge**: a virtual network switch inside the host. Proxmox VE connects the physical network card and the guests to a bridge named `vmbr0`.
- **VLAN**: virtual LAN. A tag, a number, added to network frames so that several separate networks share one cable.
- **ZFS**: a file system and volume manager. The Proxmox VE installer can put the host's operating system on ZFS.
- **VPC**: Virtual Private Cloud. A private network in IBM Cloud, made of subnets in zones.
- **Zone**: an availability zone inside an IBM Cloud region. The region `eu-de` has the zones `eu-de-1`, `eu-de-2` and `eu-de-3`.
- **Address prefix**: an address range that a VPC allows in one zone. You create a subnet inside one of the address prefixes of its zone. <!-- ev: prefix-per-zone -->
- **Subnet**: a range of addresses inside one zone of a VPC.
- **Bare metal server for VPC**: a dedicated physical server on your own software-defined private cloud. You choose it over a virtual server instance when you need to install a hypervisor. <!-- ev: bm-what -->
- **PCI interface**: a physical network interface of a bare metal server. <!-- ev: pci-vlan -->
- **VLAN interface**: a virtual network interface that is associated with a PCI interface through the VLAN ID. It tags the traffic that goes through it with the VLAN ID, and it keeps its own security group rules. <!-- ev: pci-vlan -->
- **VNI**: virtual network interface. The VPC object behind a network interface. It holds the MAC address, the IP address, the security groups and the IP spoofing setting.
- **Reserved IP**: an address in a subnet that you fix in advance and bind to a VNI.
- **IP spoofing**: a VNI setting. When it is off, VPC drops a packet whose source IP address is not the IP address of the interface. <!-- ev: spoofing -->
- **Security group**: a stateful firewall that is attached to a VNI.
- **Public gateway**: a VPC resource that gives the resources of one subnet outbound access to the internet.
- **Profile**: the size of a server, for example `mx3-metal-16x128`: 8 cores, 128 GB memory, one 480 GB NVMe disk.
- **User data**: text that you give IBM Cloud when you create a server. For an iPXE server it is the iPXE script.
- **The install**: the lab install that [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md) records.
- **Operator**: the person at the workstation that connects over the VPN.
- **iPXE**: a network boot program. IBM's iPXE image runs a script that you pass as user data.
- **Answer file**: a TOML file that holds every choice the Proxmox VE installer needs, so the installer asks no questions.

## What Proxmox VE is

Proxmox VE is based on Debian GNU/Linux. KVM runs the VMs and LXC runs containers. A web interface on TCP port 8006 and a set of command line tools (`qm` for VMs, `pvesm` for storage, `pveversion` for the version) manage them. After an install, you log in to the web interface as `root` with realm `PAM` and the password chosen during the install. <!-- ev: pve-what -->

The installer puts the host operating system on one or more disks. On a server with one NVMe disk, the ZFS option with a single-disk layout (`raid0`) puts the host system on a ZFS pool named `rpool`. The install in [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md) produced two storage entries: `local`, a directory on the root file system for ISO files, backups and QCOW2 disk files, and `local-zfs`, a ZFS pool for VM disks. <!-- ev: storage -->

## What a bare metal server for VPC is

A bare metal server for VPC is a dedicated physical server that sits in a subnet of one zone of a VPC. IBM names bare metal as the choice when you need to install a hypervisor. You choose a profile, such as `mx3-metal-16x128` (8 cores, 128 GB memory, one 480 GB NVMe disk), and an image. <!-- ev: bm-what -->

The server in the install was a Lenovo ThinkSystem SR630 V3. Linux drove its network card with the `ionic` driver, and the interface was named `enp173s0np0`. <!-- ev: hardware -->

Billing for a bare metal server accrues from provision to cancellation, and it continues while the server is stopped. <!-- ev: billing -->

## How a guest VM gets a VPC address

With IP spoofing off, the VPC drops a packet whose source IP address is not the IP address of the interface it leaves by. A guest VM sends packets with its own address, so the guest needs a VNI of its own, and that VNI holds the address. In the install, a guest address that had no VNI got no replies. <!-- ev: spoofing --> <!-- ev: mac-learning -->

The design that follows from this has three parts:

1. The server has one PCI interface. Its VNI holds the host's address, and the host bridge `vmbr0` uses it.
2. For each guest, you create one VLAN interface on the server in the VPC. It has a VLAN ID, its own reserved IP address and its own security group. The VPC shows its MAC address.
3. You put the guest's virtual network card on the bridge with the same VLAN tag, and give the guest the reserved IP address. A guest with the VNI's MAC address got that address by DHCP. A guest with another MAC address got no DHCP answer, and with the reserved address set statically it worked. <!-- ev: mac-learning -->

The VLAN ID must be listed as an allowed VLAN on the PCI interface. In the install, the allowed VLAN was `100`. The guest reached the Veeam server on its backup ports, and it was reachable from the operator's network, with no address translation in between. <!-- ev: guest-network -->

## How the installer runs over the network

The install in this repository boots the server over the network with IBM's iPXE image. The iPXE script, passed as user data, loads the Proxmox kernel and installer from a web server in the VPC. The installer then asks the same web server for its answer file, installs to the disk, and calls a web address when it finishes. <!-- ev: ipxe-install -->

## Who supports what

> **Important:** IBM runs the infrastructure. You install, configure and patch Proxmox VE, and ticket support for Proxmox VE comes from Proxmox with a subscription.

The table lists each layer, who is responsible for it, and what that covers. IBM's published table for infrastructure-as-a-service products, which includes bare metal servers, is the basis for the IBM rows. <!-- ev: support-ibm-table -->

| Layer | Who is responsible | What that covers |
|---|---|---|
| Data centres, physical servers, memory, storage and network devices | IBM | IBM manages them. For physical servers and memory, identity and access and security compliance are shared. |
| The bare metal server and the VPC network (subnets, security groups, VNIs) | IBM and you, shared | You do all the configuration, and IBM does all the underlying management. |
| Proxmox VE and the Debian system under it | You | You install, configure, update and secure it. IBM's table lists the operating system as the customer's in every category. |
| Proxmox VE product support | Proxmox | Ticket support comes from the Proxmox enterprise support team under a Proxmox plan. The Community plan has no ticket support and gets help from the public Proxmox community forum. |
| Backup of Proxmox VMs with Veeam | Veeam publishes the supported combination | Proxmox VE 8.2 to 9.2, installed with the official Proxmox ISO. |
| The design in these pages: network boot, answer file, bridge, VLAN interfaces, guests, storage and updates | You | You build and run it. |

Details behind the rows:

- IBM defines the operating system as "The operating system software and configuration that are deployed in virtual or bare metal servers, such as Linux, Windows, or similar to the ones provided in stock images." Proxmox VE is Debian Linux with a hypervisor added, so it is an operating system that you deploy. <!-- ev: support-ibm-table -->
- IBM states that "You are responsible for security on your bare metal server. That means upgrading or patching the operating system as needed to make sure that vulnerabilities are addressed in a timely manner." <!-- ev: support-ibm-security -->
- IBM names bare metal as the choice "if you need to install a hypervisor". On a bare metal server, you install the hypervisor yourself. <!-- ev: support-ibm-hypervisor -->
- The install used the `pve-no-subscription` repository and no subscription, so it had no ticket support. <!-- ev: support-proxmox -->
- Veeam states that the plug-in "supports Proxmox Virtual Environment versions 8.2–9.2 installed using the official ISO image provided by Proxmox". The install used the official ISO `proxmox-ve_9.2-1.iso`. <!-- ev: support-veeam -->
- A powered-off bare metal server keeps billing: "the data on it is preserved, and you continue to be billed." <!-- ev: billing -->

## Next steps

- [Architecture of Proxmox VE on IBM Cloud VPC bare metal](02-architecture-of-proxmox-ve-on-vpc-bare-metal.md)
- [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md)
- [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md)
- [Why does a VPC server have no internet access?](../troubleshooting/02-why-a-vpc-server-has-no-internet-access.md)
- [Why does Proxmox local storage reject VM disks?](../troubleshooting/03-why-proxmox-local-storage-rejects-vm-disks.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Proxmox VE administration guide: containers](https://pve.proxmox.com/pve-docs/chapter-pct.html)
- [About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
