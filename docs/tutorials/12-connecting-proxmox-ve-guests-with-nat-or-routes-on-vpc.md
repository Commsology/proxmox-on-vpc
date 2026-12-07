# Connect Proxmox VE guests with NAT or routes on IBM VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Give a Proxmox VE guest a network with no VPC address of its own: NAT for outbound and forwarded inbound traffic, or a routed network that uses a VPC route.

By the end, a guest on an internal bridge reaches the internet through its host, accepts an SSH connection on a forwarded port, and answers pings from a VSI in the VPC through a VPC route. Neither network uses a VLAN interface, so neither counts against the host's 256 network attachments.

![Guests behind NAT or a VPC route on Proxmox VE. Flow: Guest on the to Proxmox VE host (NAT); Guest on the to Proxmox VE host (routed); Proxmox VE host to Public gateway (outbound); VSI in the VPC to VPC route to (ping); VPC route to to Proxmox VE host (next hop). Numbered items: 1, The NAT guest reaches the internet through the host; 2, The routed guest answers through a VPC route.](../images/12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.drawio.svg)

[Download the diagram](../images/12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows a NAT guest and a routed guest on internal bridges, the host between them and the VPC, and the VPC route to the routed network. Bold items are what this page creates; grey items are what is already in place.

1. The NAT guest reaches the internet through the host
2. The routed guest answers through a VPC route

## Terms used in this page

Terms such as bridge, VNI, reserved IP and IP spoofing are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **NAT**: network address translation. The host rewrites the guest's address to its own address on packets that leave.
- **Port forward**: a NAT rule that sends packets for one port of the host to a port of a guest.
- **Routed network**: a network inside the host that the host forwards packets to and from, without rewriting addresses.
- **Custom route**: a route in a VPC routing table that sends packets for a destination range to a next-hop address.
- **Routing table**: the list of routes that the subnets attached to it use.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md), Step 6. It leaves the internal bridge `vmbr1` at `192.168.77.1` on the host `pve-spike-01` and the guest `9200` at `192.168.77.10` on that bridge.
- Set `VPC_ID`, `KEY_ID`, `SG_GUEST`, `SG_HOST`, `SG_HELPER`, `Z1_SUBNET_ID` and `BM_ID` on your workstation, as in the earlier tutorials.

The guest `9200` and the bridge `vmbr1` have no VLAN interface and no VPC address. The three steps give them a path to the VPC.
- Placeholders used on this page: `<resource-group>` is your resource group.

## Step 1: Let the guest reach the internet through the host

Run on the host as `root`. The host's own address `10.250.4.200` is a VPC address, and the subnet has a public gateway, so packets that leave with the host's address reach the internet. The first command turns on forwarding between bridges. The second rewrites the guest's address to the host's address on packets that leave through `vmbr0`.

```sh
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 192.168.77.0/24 -o vmbr0 -j MASQUERADE
iptables -t nat -S POSTROUTING
```

The last command lists `-A POSTROUTING -s 192.168.77.0/24 -o vmbr0 -j MASQUERADE`. Give the guest a gateway and a DNS server, and restart it so that cloud-init applies them:

```sh
qm set 9200 --ipconfig0 ip=192.168.77.10/24,gw=192.168.77.1 --nameserver 161.26.0.10
qm reboot 9200
qm status 9200
```

In the test, `qm status` printed `stopped` after the reboot, and `qm start 9200` started the guest. Log in to the guest from the host with `ssh debian@192.168.77.10` and run:

```sh
curl -s -m 8 https://api.ipify.org; echo
curl -s -m 15 -o /dev/null -w "http %{http_code}\n" http://download.proxmox.com/debian/pve/dists/trixie/Release
```

The first command prints the public address of the subnet's public gateway `pve-spike-pgw-eu-de-1`. The second prints `http 200`. <!-- ev: nat-outbound -->

## Step 2: Forward a port of the host to the guest

Run on the host. A packet for `10.250.4.200` on port 2222 is sent to port 22 of the guest. The host's security group admits only listed sources, so run the second block on your workstation to admit the helper VSI on port 2222.

```sh
iptables -t nat -A PREROUTING -d 10.250.4.200 -p tcp --dport 2222 -j DNAT --to-destination 192.168.77.10:22
```

```sh
ibmcloud is security-group-rule-add "$SG_HOST" inbound tcp --remote "$SG_HELPER" --port-min 2222 --port-max 2222
```

Run on the helper VSI. The first attempt, before the rule existed, ended with `Connection timed out`. After the rule, the command connects to the guest through the host:

```sh
ssh -p 2222 debian@10.250.4.200 'hostname; ip -br addr show scope global'
```

The output is `pve-mig-01` and `eth0 UP 192.168.77.10/24`. <!-- ev: nat-inbound -->

## Step 3: Reach the guest through a VPC route

A routed network sends packets to the guest with their real addresses. The VPC needs a route that names the host as the next hop, and a VSI that uses that route.

Run on your workstation. Create a client VSI in the host's subnet, a routing table of its own and the route. A routing table of its own keeps the route out of the VPC's default table, which other resources in the VPC use. The route is created in `eu-de-1` with the action `deliver`, and the subnet is attached to the new table.

```sh
CLIENT_ID=$(ibmcloud is instance-create pve-spike-client-1 "$VPC_ID" eu-de-1 bx2-2x8 "$Z1_SUBNET_ID" \
  --image ibm-debian-13-7-minimal-amd64-1 --keys "$KEY_ID" --sgs "$SG_GUEST" \
  --resource-group-name <resource-group> --output json | jq -r .id)
RT_ID=$(ibmcloud is vpc-routing-table-create "$VPC_ID" --name pve-spike-rt --output json | jq -r .id)
ibmcloud is vpc-routing-table-route-create "$VPC_ID" "$RT_ID" --zone eu-de-1 \
  --destination 192.168.77.0/24 --action deliver --next-hop 10.250.4.200 --name pve-spike-route-77
ibmcloud is subnet-update "$Z1_SUBNET_ID" --rt "$RT_ID" --output json | jq -c '{name,rt:.routing_table.name}'
```

The last command prints `{"name":"pve-spike-subnet-eu-de-1","rt":"pve-spike-rt"}`. The routing table page in the IBM Cloud console lists the route with the action Deliver and the next hop `10.250.4.200`.

![The routing table pve-spike-rt in the IBM Cloud console with one route: pve-spike-route-77, destination 192.168.77.0/24, zone eu-de-1, action Deliver, next hop 10.250.4.200](../images/console/ibm-routing-table-route-77.jpg)

*Figure 1. The route `pve-spike-route-77` in the routing table `pve-spike-rt`.*

Run on the host. A routed network sends packets to the guest with their real addresses, so NAT must not rewrite the replies to the VPC. Replace the NAT rule of Step 1 with one that applies only to destinations outside the VPC:

```sh
iptables -t nat -D POSTROUTING -s 192.168.77.0/24 -o vmbr0 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 192.168.77.0/24 ! -d 10.250.0.0/16 -o vmbr0 -j MASQUERADE
```

Run on the client VSI. Its address in the test was `10.250.4.4`; the output in this step uses it as `<client-address>`:

```sh
ip route get 192.168.77.10 | head -1
ping -c3 -W2 192.168.77.10
```

The route lookup printed `192.168.77.10 via 10.250.4.1 dev ens3 src <client-address>`, and the ping reported `100% packet loss`. A `tcpdump -ni vmbr0 icmp` on the host showed the requests arriving and the guest's replies leaving with the source address `192.168.77.10`. The VPC drops a packet whose source address is not the address of the interface that it leaves by, while IP spoofing is off, so the replies never reached the client. <!-- ev: routed-fails -->

Run on your workstation. Allow IP spoofing on the host's network interface. The interface is the VNI of the host's PCI attachment `pci1-mgmt`. The console shows the setting as Allow IP spoofing: Enabled.

```sh
VNI=$(ibmcloud is bare-metal-server-network-attachments "$BM_ID" --output json \
  | jq -r '.[]|select(.name=="pci1-mgmt")|.virtual_network_interface.id')
ibmcloud is virtual-network-interface-update "$VNI" --allow-ip-spoofing true --output json | jq -c '{name,allow_ip_spoofing}'
```

The output is `{"name":"pve-spike-bm-01-pci1-vni","allow_ip_spoofing":true}`.

![The details page of the network interface pve-spike-bm-01-pci1-vni in the IBM Cloud console: Allow IP spoofing Enabled, Infrastructure NAT Enabled, primary IP 10.250.4.200, allowed VLAN 100](../images/console/ibm-host-vni-ip-spoofing-enabled.jpg)

*Figure 2. The host's network interface with IP spoofing enabled.*

Run the ping on the client VSI again. Five seconds after the change, `ping -c3 -W2 192.168.77.10` reported `3 received, 0% packet loss` with a round-trip time of 0.67 ms on average. <!-- ev: routed-works -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- The client VSI, the routing table and the route bill or stay until you delete them. Delete the route, the routing table (after attaching the subnet to the default table), the client VSI and the security group rule for port 2222 when you finish. Turn IP spoofing back off on the host's interface if no routed network needs it.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About custom routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- [About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
