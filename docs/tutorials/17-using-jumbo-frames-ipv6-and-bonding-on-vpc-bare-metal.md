# Use jumbo frames, IPv6 and bonding on VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Raise the packet size between two Proxmox VE hosts in two zones, find where IPv6 works on a VPC, and test a Linux bond of two PCI interfaces.

By the end, 8972-byte packets pass between the hosts, you know that the VPC refuses an IPv6 address range and that IPv6 link-local traffic works inside a stretched network, and you know that a bond of two PCI interfaces does not fail over the address of one of them.

![Jumbo frames, IPv6 and a bond between two VPC zones. Flow: Proxmox VE host 1 to Proxmox VE host 2 (8972-byte packets); PCI interface 1 to Linux bond; PCI interface 2 to Linux bond. Numbered items: 1, Packets of 8972 bytes pass between the hosts; 2, A bond joins two PCI interfaces.](../images/17-using-jumbo-frames-ipv6-and-bonding-on-vpc-bare-metal.drawio.svg)

[Download the diagram](../images/17-using-jumbo-frames-ipv6-and-bonding-on-vpc-bare-metal.drawio.svg) to open and edit it in draw.io.

The diagram shows the two hosts, the large-packet path between them and the two PCI interfaces of the bond. Bold items are what this page creates; grey items are what is already in place.

1. Packets of 8972 bytes pass between the hosts
2. A bond joins two PCI interfaces

## Terms used in this page

Terms such as bridge, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **MTU**: maximum transmission unit. The largest packet that a network interface sends without splitting it, in bytes.
- **Jumbo frame**: a packet larger than the standard MTU of 1500 bytes, up to 9000 bytes here.
- **Link-local address**: an IPv6 address that begins with `fe80::` and works on one network segment only.
- **Bond**: a Linux interface that combines two physical ports. In *active-backup* mode only one port carries traffic, and the other takes over when it fails.
- **PCI interface**: the physical network interface of a bare metal server in the VPC. Each PCI interface has its own VNI and its own port on the server.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md) and [Stretch Proxmox VE guest networks across two IBM VPC zones](16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md). The steps use the hosts `pve-spike-01` and `pve-spike-02` and the VXLAN guests 9301 and 9302.
- The jumbo frame test changes the MTU of the hosts' network ports. Without a console, a wrong value can cut off the host. The commands in Step 1 return the ports to 1500 by themselves after 90 seconds.

## Step 1: Test jumbo frames between the hosts

Run on the first host as `root`. The port `enp173s0np0` of both hosts reported a maximum MTU of 9144 bytes and an MTU of 1500 (`ip -d link show enp173s0np0`). A ping with the flag `-M do` forbids splitting, so it shows the largest packet that passes. The first block tests at 1500:

```sh
ping -c2 -W2 -M do -s 1472 -q 10.250.5.200
ping -c1 -W2 -M do -s 1473 10.250.5.200
```

The packet with 1472 bytes of data (1500 bytes with headers) passed, 2 of 2. The packet with 1473 bytes failed with an error. Run the second block on both hosts. It sets 9000 on the port and the bridge, and sets 1500 again after 90 seconds:

```sh
nohup sh -c "ip link set enp173s0np0 mtu 9000; ip link set vmbr0 mtu 9000; sleep 90; ip link set vmbr0 mtu 1500; ip link set enp173s0np0 mtu 1500" >/dev/null 2>&1 &
```

Within the 90 seconds, run on the first host:

```sh
ping -c3 -W2 -M do -s 8972 -q 10.250.5.200
```

The packets with 8972 bytes of data passed between `eu-de-1` and `eu-de-2`, 3 of 3, with a round-trip time of 1.09 ms on average. Packets of 4000 and 1800 bytes passed as well. Both hosts were back at 1500 afterwards. <!-- ev: jumbo -->

## Step 2: Try IPv6

Run on your workstation. A VPC subnet lies in an address prefix of its zone. The prefix command returned an error for an IPv6 range, and `ibmcloud is subnet-create --help` listed no option for an IPv6 subnet:

```sh
ibmcloud is vpc-address-prefix-create pve-spike-prefix-v6 "$VPC_ID" eu-de-1 fd00:10:250::/64
```

The output was `Error code: bad_field` with the message `Validation Failure for field: cidr`. Guests therefore have no IPv6 address from the VPC. Inside a stretched network, IPv6 link-local addresses work, because the VXLAN network carries ordinary layer 2 frames. Run on the second host:

```sh
ssh debian@192.168.88.11 'ping -6 -c3 -W2 -q fe80::be24:11ff:fe90:b333%eth0'
```

The guest 9301 in `eu-de-1` reached the link-local address of the guest 9302 in `eu-de-2`, 3 of 3, in 1.55 ms on average, and a ping to a public IPv6 address printed `Network is unreachable`. The address `fe80::be24:11ff:fe90:b333` is the link-local address of 9302 and differs on your guests. <!-- ev: ipv6 -->

## Step 3: Add PCI interfaces to the second host

A host sees one network port for its PCI interface. IBM states that every interface of a bare metal server is backed by two redundant physical ports and that IBM manages the aggregation, so that more PCI interfaces are not needed for redundancy ([Networking overview for Bare Metal Servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)). To test a bond, the host needs more ports. PCI interfaces can be added only while the server is stopped.

Run on your workstation. Stop the server (no guest runs on it), add two PCI interfaces, each with its own VNI and reserved IP, and start it:

```sh
ibmcloud is bare-metal-server-stop "$BM2_ID" --type soft -f
ibmcloud is bare-metal-server-network-attachment-create "$BM2_ID" --interface-type pci --name pci2-bond --allowed-vlans 100 \
  --vni-name pve-spike-bm-02-pci2-vni --vni-subnet "$Z2_SUBNET_ID" --vni-rip-address 10.250.5.201 \
  --vni-rip-name pve-spike-bm-02-pci2-rip --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_HOST"
ibmcloud is bare-metal-server-network-attachment-create "$BM2_ID" --interface-type pci --name pci3-bond --allowed-vlans 100 \
  --vni-name pve-spike-bm-02-pci3-vni --vni-subnet "$Z2_SUBNET_ID" --vni-rip-address 10.250.5.202 \
  --vni-rip-name pve-spike-bm-02-pci3-rip --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_HOST"
ibmcloud is bare-metal-server-start "$BM2_ID"
```

The server needed about six minutes to boot, and `ip -br link show` then listed `enp173s0np0` (up) and `enp174s0np0` and `enp175s0np0` (down), each with the MAC address of its own VNI. The Networking tab of the server in the IBM Cloud console lists the three PCI interfaces.

![The Networking tab of pve-spike-bm-02 in the IBM Cloud console: three PCI interfaces, pci1-mgmt at 10.250.5.200, pci2-bond at 10.250.5.201 and pci3-bond at 10.250.5.202, all in pve-spike-subnet-eu-de-2](../images/console/ibm-bare-metal-three-pci-interfaces.jpg)

*Figure 1. The three PCI interfaces of the second host.*

## Step 4: Bond two PCI interfaces and fail one

Run on the second host. The bond uses the two new ports, in active-backup mode, with the address `10.250.5.201` of the second port's VNI. A second routing table sends replies for that address out of the bond, so that they do not leave through `vmbr0`.

```sh
ip link add bond0 type bond mode active-backup miimon 100 primary enp174s0np0
ip link set enp174s0np0 down; ip link set enp175s0np0 down
ip link set enp174s0np0 master bond0; ip link set enp175s0np0 master bond0
ip link set bond0 up
ip addr add 10.250.5.201/24 dev bond0
ip route add default via 10.250.5.1 dev bond0 table 101
ip rule add from 10.250.5.201 table 101
grep -E "Bonding Mode|Currently Active Slave" /proc/net/bonding/bond0
```

The output shows `fault-tolerance (active-backup)` and `Currently Active Slave: enp174s0np0`. Pings to `10.250.5.201` from the first host and from a VSI in `eu-de-1` were answered, 3 of 3 each.

Run the ping on the first host, and take the active port down on the second host five seconds into it:

```sh
ping -i 0.2 -c 100 -W1 -q 10.250.5.201
ip link set enp174s0np0 down
```

The bond switched to `enp175s0np0`, and only 26 of 100 pings were answered, all of them from before the failure. The VPC delivers the address `10.250.5.201` to the VNI of the second port. After IP spoofing was turned on for the VNIs of both ports, the result was the same: 51 of 100 pings were answered, and none while the second port was the active port. The pings resumed when the first port came back. A bond of PCI interfaces therefore did not move the address of one VNI to the other port. <!-- ev: bond -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Delete the interfaces `pci2-bond` and `pci3-bond` (the server must be stopped) and remove `bond0` when you finish. Turn IP spoofing back off on the VNIs.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
