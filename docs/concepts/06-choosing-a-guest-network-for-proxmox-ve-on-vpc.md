# Choose a guest network for Proxmox VE on IBM Cloud VPC

<!-- evidence: none -->

The ways a Proxmox VE guest can connect to an IBM Cloud VPC network, what each one costs in VPC resources, and which ones the lab has run.

A VPC knows the network interfaces of a bare metal server and nothing about the virtual machines (VMs) behind them. Every guest network is therefore a choice about how the guest's traffic leaves the server and which VPC resource carries it. This page lists the choices, in two groups: those on one server, and those that use servers in two zones.

![The ways a Proxmox VE guest connects to VPC. Flow: Guest on a VLAN to VLAN interface (own VPC address); Guest behind NAT to Host address (translated); Guest on a to VPC route to (routed). Numbered items: 1, A guest with a VLAN interface has its own VPC address; 2, A NAT guest shares the host address and costs no VPC resource; 3, A routed guest needs a VPC route that points at the host.](../images/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.drawio.svg)

[Download the diagram](../images/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows three guest networks on one host: a VLAN interface with a VPC address, NAT behind the host and a routed network that needs a VPC route. Bold items are the parts this page describes; grey items are the surrounding context.

1. A guest with a VLAN interface has its own VPC address
2. A NAT guest shares the host address and costs no VPC resource
3. A routed guest needs a VPC route that points at the host

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). The other terms are:

- **NAT**: network address translation. The host replaces the guest's address with its own address on outgoing packets, so the VPC sees only the host.
- **Routed network**: a network that exists only inside the host. The host forwards packets between it and the VPC, and the VPC needs a route to reach it.
- **SDN**: software-defined networking. Proxmox VE's feature that creates virtual networks (zones and VNets) across hosts from the Datacenter view.
- **VXLAN**: a tunnel that carries a guest's layer 2 network inside UDP packets, so that two hosts can share one virtual network.
- **Stretched network**: one guest network that spans servers in more than one zone.
- **Network attachment**: the link between a bare metal server and a VNI. Each server allows up to 256 attachments.

## The options on one server

Each option is a way to connect a guest to the server's bridge. The first two are the ones in the tutorials.

| Option | What the guest gets | VPC resources it uses | Where it is covered |
|---|---|---|---|
| Own VPC address on a VLAN | A reserved IP in the VPC subnet, reachable by every VPC resource that the security group allows | One VLAN interface, one VNI, one reserved IP | [Add more guests](../tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md) |
| Own VPC address and a floating IP | The same, and a public address | The above and one floating IP | [Reach a guest from the internet](../tutorials/07-reaching-a-proxmox-ve-guest-from-the-internet.md) |
| NAT behind the host | An address that only the host knows, and outbound access through the host | None for the guest | [Connect guests with NAT or routes](../tutorials/12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.md) |
| Routed network | An address on a network inside the host, reached through a VPC route | A route in the VPC and IP spoofing allowed on the host's interface, none per guest | [Connect guests with NAT or routes](../tutorials/12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.md) |
| Second VLAN or second subnet | A guest on another VLAN ID, or in another VPC subnet | One VLAN interface per guest, the VLAN ID listed on the PCI interface and on the bridge | [Put guests on more VLANs and subnets](../tutorials/13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.md) |
| Several network cards | A guest with a card on each of two networks | One VLAN interface per card | [Give a guest two network cards](../tutorials/14-giving-a-proxmox-ve-guest-two-network-cards.md) |
| Proxmox SDN zone | A virtual network that Proxmox manages | None for a simple zone with NAT; the VLAN interface of the guest for a VLAN zone | [Use SDN](../tutorials/15-using-proxmox-ve-sdn-on-vpc-bare-metal.md) |

*Table 1. Guest network options on one server.*

The first two options exist because of how the VPC checks packets. With IP spoofing off, the VPC drops a packet whose source address is not the address of the interface that it leaves by. A guest that sends packets with its own address therefore needs a VNI of its own. A NAT network avoids that need, because every packet leaves with the host's own address.

Each VLAN interface counts against the 256 network attachments of the server. A NAT or routed network adds none, so it suits many guests that need no VPC address of their own.

## The options across two zones

A subnet in the VPC belongs to one zone. The lab has the subnet `10.250.4.0/24` in `eu-de-1` and the subnet `10.250.5.0/24` in `eu-de-2`. A guest's VNI holds its VPC address, and the VNI is created in one subnet. These facts decide what can follow a guest from one zone to the other.

| Option | What it would give the guest | Where it is covered |
|---|---|---|
| Guest moves to a host in the other zone and takes a new VPC address | A running guest in either zone, with an address that changes | [Stretch guest networks across zones](../tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md) |
| Guest moves and keeps its address through a NAT or routed network | A running guest in either zone with one address | [Stretch guest networks across zones](../tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md) |
| VXLAN between the two hosts | One layer 2 network for guests on both hosts | [Stretch guest networks across zones](../tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md) |
| Routed networks between the zones | Guests on each host in their own networks, joined by routes | [Stretch guest networks across zones](../tutorials/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md) |

*Table 2. Guest network options across two zones.*

IPv6, larger packet sizes and bonded ports apply to every option above and are covered in [Use jumbo frames, IPv6 and bonding on VPC bare metal](../tutorials/17-using-jumbo-frames-ipv6-and-bonding-on-vpc-bare-metal.md).

Storage, high availability and backup for the two hosts are covered in [Use VPC file shares as Proxmox VE storage](../tutorials/18-using-vpc-file-shares-as-proxmox-ve-storage.md), [Run Ceph on Proxmox VE hosts](../tutorials/21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md), [Run high availability across two VPC zones](../tutorials/23-running-high-availability-across-two-vpc-zones.md) and [Back up a two-host Proxmox VE cluster with Veeam](../tutorials/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md).

## Next steps

- [Which Proxmox VE features work on IBM Cloud VPC](05-proxmox-ve-features-on-ibm-cloud-vpc.md)
- [Add more Proxmox VE guests on IBM Cloud VPC bare metal](../tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [About custom routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- [Proxmox VE administration guide: software-defined network](https://pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- [About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
