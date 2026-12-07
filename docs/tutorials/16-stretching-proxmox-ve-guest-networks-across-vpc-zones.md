# Stretch Proxmox VE guest networks across two IBM VPC zones

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Join guests on hosts in two zones with a VXLAN network, and see what happens to a guest's address when it moves zones with NAT, a VPC address or a route.

By the end, two guests in two zones share one layer 2 network and keep talking while one of them moves, and you know which guest network follows a guest to another zone and which does not.

![A VXLAN guest network across two VPC zones. Flow: Guest in zone 1 to VXLAN zone (UDP tunnel); Guest in zone 2 to VXLAN zone (UDP tunnel). Numbered items: 1, A guest in the first zone; 2, The VXLAN zone joins both guests in one layer 2 network; 3, A guest in the second zone, which moves while it talks.](../images/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.drawio.svg)

[Download the diagram](../images/16-stretching-proxmox-ve-guest-networks-across-vpc-zones.drawio.svg) to open and edit it in draw.io.

The diagram shows two guests on one VXLAN network that spans the two hosts, and the move of a guest between the zones. Bold items are what this page creates; grey items are what is already in place.

1. A guest in the first zone
2. The VXLAN zone joins both guests in one layer 2 network
3. A guest in the second zone, which moves while it talks

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **VXLAN**: a tunnel that carries a guest's layer 2 frames inside UDP packets on port 4789, so that hosts in different places share one virtual network.
- **Zone (SDN)**: the kind of network that Proxmox SDN builds. A *VXLAN* zone joins VNets on several hosts. See [Use Proxmox VE SDN for guest networks on IBM Cloud VPC](15-using-proxmox-ve-sdn-on-vpc-bare-metal.md).
- **Zone (VPC)**: a data centre of the region. This page writes *the other zone* for the zone that the guest moves to.
- **Next hop**: the address that a VPC route sends packets to.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md), [Connect Proxmox VE guests with NAT or routes on IBM Cloud VPC](12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.md) and [Use Proxmox VE SDN for guest networks on IBM Cloud VPC](15-using-proxmox-ve-sdn-on-vpc-bare-metal.md). The steps use the cluster, the storage `pve-share`, the VM 9203 on the simple-zone network, the VM 9201 on VLAN 200 and the routing table `pve-spike-rt`.

| Value | Example |
|---|---|
| Hosts, zones | `pve-spike-01` (`10.250.4.200`, `eu-de-1`), `pve-spike-02` (`10.250.5.200`, `eu-de-2`) |
| VXLAN network | VNet `vx1`, VXLAN ID 1000, `192.168.88.0/24` |
| Guests on it | VM 9301 at `192.168.88.11`, VM 9302 at `192.168.88.12` |

## Step 1: Create the VXLAN zone

Run on the first host as `root`. The zone lists the address of each host as a peer. The peers send each other the VXLAN packets, so the security group of the hosts must allow UDP port 4789 between them. The group `pve-spike-sg-host` allows all traffic from itself, which covers it.

```sh
pvesh create /cluster/sdn/zones --zone vxz --type vxlan --peers 10.250.4.200,10.250.5.200
pvesh create /cluster/sdn/vnets --vnet vx1 --zone vxz --tag 1000
pvesh create /cluster/sdn/vnets/vx1/subnets --subnet 192.168.88.0/24 --type subnet --gateway 192.168.88.1
pvesh set /cluster/sdn
ip -d link show vx1 | grep -o "mtu [0-9]*"
```

The last command prints `mtu 1450`. The host's network port has an MTU of 1500, and VXLAN adds 50 bytes. The VNets page of the web interface lists `vx1` in the zone `vxz` with the tag 1000. <!-- ev: vxlan-zone -->

![The SDN VNets page of the Proxmox VE Datacenter: vnet1 in zone simple1, vnet200 in zone vlanz with tag 200 and vx1 in zone vxz with tag 1000](../images/console/proxmox-sdn-vnets-vxlan.jpg)

*Figure 1. The VNet `vx1` in the VXLAN zone.*

## Step 2: Create a guest in each zone

Run on the first host. Both guests are on the VNet `vx1` with a fixed address, and their disks are on the shared storage. Run the block with `9301`, `pve-vx-01` and `192.168.88.11` and start the VM. Run it again with `9302`, `pve-vx-02` and `192.168.88.12`, move that VM to the second host with `qm migrate 9302 pve-spike-02`, and start it there.

```sh
qm create 9301 --name pve-vx-01 --memory 1024 --cores 1 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vx1 --serial0 socket --vga serial0 --agent 0
qm importdisk 9301 /root/debian-13-genericcloud-amd64.qcow2 pve-share --format qcow2
qm set 9301 --scsi0 pve-share:9301/vm-9301-disk-0.qcow2 --boot order=scsi0 --ide2 pve-share:cloudinit \
  --ciuser debian --sshkeys /root/mig-key.pub --ipconfig0 ip=192.168.88.11/24
qm resize 9301 scsi0 10G
qm start 9301
```

## Step 3: Test the stretched network

A VXLAN zone gives the host no address on the VNet. The `vx1` interface of the host listed only an IPv6 link-local address, and `ping` from the host to the guests failed, 0 of 1 for each. Give the first host an address on the VNet so that it can log in to the guests:

```sh
ip addr add 192.168.88.101/24 dev vx1
ssh debian@192.168.88.11 'ping -c3 -W2 -q 192.168.88.12; ping -c2 -W2 -M do -s 1422 -q 192.168.88.12; ping -c2 -W2 -M do -s 1423 192.168.88.12'
```

The guest in `eu-de-1` reached the guest in `eu-de-2`, 3 of 3 pings, with an average round-trip time of 1.9 ms. A packet with 1422 bytes of data passed, 2 of 2. A packet with 1423 bytes was refused with an error, because 1422 plus 28 bytes of headers is the VNet's MTU of 1450. <!-- ev: vxlan-ping -->

## Step 4: Move a guest between the zones while it talks

Run on the first host. Start a ping inside the guest 9301 every 0.2 seconds, move the guest to the second host, and read the ping summary from the second host:

```sh
ssh debian@192.168.88.11 'nohup ping -i 0.2 192.168.88.12 > /home/debian/ping.log 2>&1 &'
qm migrate 9301 pve-spike-02 --online
```

The migration reported `downtime 4 ms` and `duration 00:00:38`. After the move, `sudo pkill -INT ping` inside the guest and `tail -4 /home/debian/ping.log` showed `215 packets transmitted, 215 received, 0% packet loss`, and the round-trip time had fallen to 0.28 ms at the minimum, because both guests were then on one host. The guest kept its address `192.168.88.11` and its network. <!-- ev: vxlan-migrate -->

## Step 5: Compare the other guest networks

The same move for the other networks of this series gave different results.

**NAT guest.** The guest 9203 on the simple-zone network moved with `qm migrate 9203 pve-spike-02 --online` with a downtime of 22 ms. It kept `172.16.10.10`. The address it showed to the internet changed from the public address of the first zone's gateway to the public address of the gateway of the second zone. <!-- ev: nat-migrate -->

**Guest with its own VPC address.** The guest 9201 on VLAN 200 has its address on a VLAN interface of the first host. It moved with `qm migrate 9201 pve-spike-02 --online --with-local-disks --targetstorage pve-share` in 1 minute 2 seconds, because its disk was on the local storage. After the move, pings from a VSI in the VPC to `10.250.4.215` failed, 0 of 3, because the VPC still delivers that address to the first host. Moving it back with `--targetstorage local` took 37 seconds and the pings were answered again, 3 of 3. <!-- ev: vpc-address-migrate -->

**Floating VLAN interface.** The IBM documentation says that a floatable VLAN interface supports moving a VM between bare metal servers on a VMware-compatible network, and that VLAN interfaces with the same VLAN ID belong in the same subnet ([Networking overview for Bare Metal Servers on VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)). A floatable interface was created on the first host with `--allow-to-float true`. Creating a VLAN interface on the second host with the same VNI returned `bad_field` with the message that the VNI "has been attached to target" the first interface. <!-- ev: float-fails -->

**Route with a next hop in the other zone.** A route for `192.168.99.0/24` in the routing table `pve-spike-rt`, zone `eu-de-1`, accepted the second host's address `10.250.5.200` as the next hop. The routing table page of the console lists it with the action Deliver.

![The routing table pve-spike-rt in the IBM Cloud console with two routes: pve-spike-route-77 for 192.168.77.0/24 with next hop 10.250.4.200 and pve-spike-route-cross for 192.168.99.0/24 with next hop 10.250.5.200, both in zone eu-de-1](../images/console/ibm-routing-table-cross-zone-route.jpg)

*Figure 2. The route whose next hop is in the other zone.*

With the address `192.168.99.1` on the second host's loopback, pings from the VSI in `eu-de-1` failed, 0 of 3, while IP spoofing was off on the second host's interface. After IP spoofing was turned on for that interface, they were answered, 3 of 3, in about 1 ms. <!-- ev: cross-zone-route -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Delete the guests 9301 and 9302, the VXLAN zone and VNet, the route `pve-spike-route-cross` and the floating interface `pve-spike-float` when you finish. Turn IP spoofing back off on the second host's interface.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: software-defined network](https://pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- [About custom routes](https://cloud.ibm.com/docs/vpc?topic=vpc-about-custom-routes)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
