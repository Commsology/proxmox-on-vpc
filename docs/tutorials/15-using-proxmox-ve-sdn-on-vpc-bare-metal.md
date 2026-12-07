# Use Proxmox VE SDN for guest networks on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Create a Proxmox VE SDN simple zone with NAT and a VLAN zone on two VPC bare metal hosts, and attach guests to the virtual networks that SDN creates.

By the end, a guest on the simple-zone network reaches the internet through its host, the same virtual network exists on both hosts, and a guest on the VLAN-zone network still answers on its VPC address.

![Proxmox VE SDN zones on two VPC bare metal hosts. Flow: Simple zone with NAT to Proxmox VE host 1 (VNet); Proxmox VE host 1 to Proxmox VE host 2 (same VNets); VLAN zone to Guest on the VNet (VLAN zone). Numbered items: 1, A simple zone with NAT gives guests a private network; 2, A VLAN zone keeps guests on their VPC addresses; 3, A guest attaches to the virtual network.](../images/15-using-proxmox-ve-sdn-on-vpc-bare-metal.drawio.svg)

[Download the diagram](../images/15-using-proxmox-ve-sdn-on-vpc-bare-metal.drawio.svg) to open and edit it in draw.io.

The diagram shows a simple zone with NAT and a VLAN zone defined once in the datacenter, and the guest on a VNet of host 1. Bold items are what this page creates; grey items are what is already in place.

1. A simple zone with NAT gives guests a private network
2. A VLAN zone keeps guests on their VPC addresses
3. A guest attaches to the virtual network

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **SDN**: software-defined networking. The Proxmox VE feature that defines virtual networks once for the whole cluster and creates them on every host.
- **Zone**: the kind of network that SDN builds. A *simple* zone is an isolated bridge on each host. A *VLAN* zone puts VLAN-tagged traffic on an existing bridge.
- **VNet**: a virtual network inside a zone. Each VNet is a bridge on every host that a guest can use as its network.
- **Subnet**: an address range of a VNet, with a gateway and an optional NAT setting.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md) and [Put Proxmox VE guests on more VLANs and subnets on IBM VPC](13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.md). The steps use the cluster, the storage `pve-share`, the guest `pve-vlan200` (VM 9201) on VLAN 200 and the bridge `vmbr0` with VLANs 100, 200 and 300.

## Step 1: Create a simple zone with NAT

Run on the first host as `root`. An SDN object is created once and applies to every host in the cluster. The first three commands create the zone `simple1`, the VNet `vnet1` and the subnet `172.16.10.0/24` with NAT turned on. The fourth applies the SDN configuration.

```sh
pvesh create /cluster/sdn/zones --zone simple1 --type simple
pvesh create /cluster/sdn/vnets --vnet vnet1 --zone simple1
pvesh create /cluster/sdn/vnets/vnet1/subnets --subnet 172.16.10.0/24 --type subnet --gateway 172.16.10.1 --snat 1
pvesh set /cluster/sdn
```

After a few seconds, `ip -br addr show vnet1` on the first host lists `vnet1` with `172.16.10.1/24`, and `iptables -t nat -S` lists `-A POSTROUTING -s 172.16.10.0/24 -o vmbr0 -j SNAT --to-source 10.250.4.200`. The same two commands on the second host list the same address and the rule with `--to-source 10.250.5.200`. The NAT rule uses each host's own VPC address. <!-- ev: sdn-simple -->

The Zones page and the VNets page of the Datacenter in the web interface list `simple1`, `vlanz` (created in Step 3) and the VNets.

![The SDN Zones page of the Proxmox VE Datacenter: zone simple1 of type simple and zone vlanz of type vlan](../images/console/proxmox-sdn-zones.jpg)

*Figure 1. The two SDN zones.*

![The SDN VNets page of the Proxmox VE Datacenter: vnet1 in zone simple1 and vnet200 in zone vlanz with tag 200](../images/console/proxmox-sdn-vnets.jpg)

*Figure 2. The two VNets.*

## Step 2: Put a guest on the VNet

Run on the first host. The guest uses the VNet's bridge, `vnet1`, a fixed address in the subnet, and the VNet's gateway. The disk is on the shared storage, so the guest can later run on either host.

```sh
qm create 9203 --name pve-sdn-01 --memory 1024 --cores 1 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vnet1 --serial0 socket --vga serial0 --agent 0
qm importdisk 9203 /root/debian-13-genericcloud-amd64.qcow2 pve-share --format qcow2
qm set 9203 --scsi0 pve-share:9203/vm-9203-disk-0.qcow2 --boot order=scsi0 --ide2 pve-share:cloudinit \
  --ciuser debian --sshkeys /root/mig-key.pub --ipconfig0 ip=172.16.10.10/24,gw=172.16.10.1 --nameserver 161.26.0.10
qm resize 9203 scsi0 10G
qm start 9203
```

From the first host, log in with `ssh debian@172.16.10.10` and run `curl -s https://api.ipify.org`. The guest printed the public address of the subnet's public gateway, and a download from `download.proxmox.com` returned `http 200`. <!-- ev: sdn-guest -->

## Step 3: Create a VLAN zone

Run on the first host. A VLAN zone uses an existing bridge and puts a VLAN tag on the traffic of its VNets. The VNet `vnet200` has the tag 200, which is the VLAN of the guest `pve-vlan200`. The VPC side is unchanged: the VLAN interface of the guest stays as it was.

```sh
pvesh create /cluster/sdn/zones --zone vlanz --type vlan --bridge vmbr0
pvesh create /cluster/sdn/vnets --vnet vnet200 --zone vlanz --tag 200
pvesh set /cluster/sdn
qm set 9201 --net0 virtio=02:00:1E:DE:13:FC,bridge=vnet200
```

The guest's network card now names the VNet in place of the bridge and the tag. After the change, three pings from a VSI in the first subnet to the guest at `10.250.4.215` were answered, 3 of 3. <!-- ev: sdn-vlan -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Delete the guest 9203, the VNets, the zones and the subnet when you finish, and apply the SDN configuration again.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: software-defined network](https://pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
