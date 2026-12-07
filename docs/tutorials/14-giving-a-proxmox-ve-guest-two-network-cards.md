# Give a Proxmox VE guest two network cards on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Add a second network card on another VLAN to a guest, and add the source-based route that the guest needs so that the second card answers from other subnets.

By the end, the guest `pve-vlan200` has `eth0` on VLAN 200 and `eth1` on VLAN 300. Both addresses answer pings from the VPC, including from a subnet that the card is not in.

![A guest with two network cards on two VLANs. Flow: Guest in the second subnet to VLAN interface for eth1 (ping eth1); VLAN interface for eth1 to Guest pve-vlan200; Guest pve-vlan200 to Source-based route. Numbered items: 1, A second VLAN interface and VNI serve the second card; 2, The guest has two cards; 3, A source-based route sends each reply out of the card it came in on.](../images/14-giving-a-proxmox-ve-guest-two-network-cards.drawio.svg)

[Download the diagram](../images/14-giving-a-proxmox-ve-guest-two-network-cards.drawio.svg) to open and edit it in draw.io.

The diagram shows a guest with eth0 on VLAN 200 and eth1 on VLAN 300, each with its own VLAN interface, and the source-based route for replies. Bold items are what this page creates; grey items are what is already in place.

1. A second VLAN interface and VNI serve the second card
2. The guest has two cards
3. A source-based route sends each reply out of the card it came in on

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Source-based route**: a Linux routing rule that picks the route by the packet's source address, set with `ip rule` and a separate routing table.
- **Asymmetric path**: a request that arrives on one network card and a reply that leaves on another.

## Before you begin

- Complete [Put Proxmox VE guests on more VLANs and subnets on IBM VPC](13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.md). It leaves the guest `pve-vlan200` (VM 9201) on VLAN 200 at `10.250.4.215`, the guest `pve-vlan300` at `10.250.8.10`, and VLANs 100, 200 and 300 open on the bridge.
- Set `BM_ID`, `SG_GUEST` and `Z1B_SUBNET_ID` on your workstation.

## Step 1: Create a VLAN interface for the second card

Run on your workstation. Each card needs a VLAN interface of its own, with its own VNI and reserved IP. The second card is on VLAN 300 in the second subnet, at `10.250.8.11`.

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" --interface-type vlan --vlan 300 \
  --name pve-spike-vlan300b --vni-name pve-spike-vlan300b-vni --vni-subnet "$Z1B_SUBNET_ID" \
  --vni-rip-address 10.250.8.11 --vni-rip-name pve-spike-vlan300b-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" --allow-to-float false
ibmcloud is virtual-network-interface pve-spike-vlan300b-vni --output json | jq -r .mac_address
```

The MAC address was `02:00:02:DE:19:C7`. Use the one your command prints in the next step. The Networking tab of the server lists the new interface next to the other guests' interfaces.

![The Networking tab of pve-spike-bm-01 in the IBM Cloud console: nine network attachments, including pve-spike-vlan300b on VLAN 300 in pve-spike-subnet-eu-de-1b at 10.250.8.11](../images/console/ibm-bare-metal-networking-vlan300b.jpg)

*Figure 1. The interface for the second card.*

## Step 2: Add the card to the VM

Run on the host as `root`. The card uses the VNI's MAC address, the bridge `vmbr0` and VLAN tag 300. Cloud-init gives it the address and no gateway, because the guest already has a default route through `eth0`. A restart is needed before the guest has the card: `qm reboot` was not enough, so stop and start the VM.

```sh
qm set 9201 --net1 virtio=02:00:02:DE:19:C7,bridge=vmbr0,tag=300 --ipconfig1 ip=10.250.8.11/24
qm stop 9201
qm start 9201
```

In the Proxmox VE web interface, the Hardware page of VM 9201 lists `net0` with the tag 200 and `net1` with the tag 300.

![The Proxmox VE Hardware page of VM 9201 pve-vlan200: network device net0 with MAC 02:00:1E:DE:13:FC on vmbr0 with VLAN tag 200 and network device net1 with MAC 02:00:02:DE:19:C7 on vmbr0 with VLAN tag 300](../images/console/proxmox-vm-9201-hardware-two-cards.jpg)

*Figure 2. The two network cards of the guest.*

Log in to the guest with `ssh debian@10.250.4.215` and run `ip -4 -br addr show; ip route`. The output lists `eth0` with `10.250.4.215/24` and `eth1` with `10.250.8.11/24`, and one default route, `via 10.250.4.1 dev eth0`. <!-- ev: two-cards-up -->

## Step 3: Test the second card

Run on a guest in the second subnet (`10.250.8.10`) and on a VSI in the first subnet (`<client-address>`):

```sh
ping -c2 -W2 -q 10.250.8.11
```

The guest in the same subnet reached the card, with 1 of 2 pings answered, because the first packet waited for ARP. The VSI in the other subnet reached `10.250.4.215`, 2 of 2, and did not reach `10.250.8.11`: 0 of 2. A `tcpdump -ni any icmp` on the guest showed the request arriving on `eth1` and the reply leaving on `eth0` with the source address `10.250.8.11`. The guest has one default route, through `eth0`. The VPC drops a packet whose source address is not the address of the interface it leaves by, while IP spoofing is off. <!-- ev: two-cards-asymmetric -->

## Step 4: Send the replies out of the card they came in on

Run on the guest, with `sudo`. The commands add a routing table with a default route through `eth1`, and a rule that uses it for packets with the source address `10.250.8.11`:

```sh
sudo ip route add default via 10.250.8.1 dev eth1 table 100
sudo ip route add 10.250.8.0/24 dev eth1 src 10.250.8.11 table 100
sudo ip rule add from 10.250.8.11 table 100
ip rule show
```

The last command lists `32765: from 10.250.8.11 lookup 100`. The ping from the VSI in the first subnet to `10.250.8.11` then answered 3 of 3, with an average round-trip time of 0.70 ms. The commands are not saved across a restart of the guest. <!-- ev: two-cards-fixed -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Delete the VLAN interface `pve-spike-vlan300b` when you finish.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
