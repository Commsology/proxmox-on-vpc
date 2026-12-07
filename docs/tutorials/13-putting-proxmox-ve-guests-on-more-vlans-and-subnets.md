# Put Proxmox VE guests on more VLANs and subnets on IBM VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Put guests on a second VLAN in the same VPC subnet and on a third VLAN in a different subnet, and open the VLANs on the host's bridge and PCI interface.

By the end, three guests on VLANs 100, 200 and 300 reach each other and the VPC over two subnets, and the guests on VLANs 200 and 300 reach the internet through the same public gateway.

![Guests on VLAN 200 and VLAN 300 in two subnets. Flow: pve-vlan200 to Subnet 10.250.4.0/24 (VLAN interface); pve-vlan300 to Second subnet (VLAN interface); Bridge vmbr0 to pve-vlan200; Bridge vmbr0 to pve-vlan300. Numbered items: 1, VLAN 200 shares the first subnet; 2, A second subnet holds the VLAN 300 guest; 3, A guest on VLAN 200; 4, A guest on VLAN 300; 5, The bridge and PCI interface carry the three VLANs.](../images/13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.drawio.svg)

[Download the diagram](../images/13-putting-proxmox-ve-guests-on-more-vlans-and-subnets.drawio.svg) to open and edit it in draw.io.

The diagram shows two new guests on VLAN 200 and VLAN 300 and the VLAN interfaces and subnets that give them VPC addresses. Bold items are what this page creates; grey items are what is already in place.

1. VLAN 200 shares the first subnet
2. A second subnet holds the VLAN 300 guest
3. A guest on VLAN 200
4. A guest on VLAN 300
5. The bridge and PCI interface carry the three VLANs

## Terms used in this page

Terms such as bridge, VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Allowed VLANs**: the list of VLAN IDs on the server's PCI interface that the VPC delivers to VLAN interfaces.
- **Bridge VLAN IDs**: the VLAN IDs that the host's bridge `vmbr0` carries on its physical port.

## Before you begin

- Complete [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md). It leaves a VLAN-aware bridge `vmbr0` with the bridge VLAN ID 100 and the guest `pve-test-02` on VLAN 100.
- Set `VPC_ID`, `BM_ID`, `SG_GUEST`, `Z1_SUBNET_ID` and `PVE_RG` on your workstation, as in the earlier tutorials. The key `/root/mig-key.pub` and the image `/root/debian-13-genericcloud-amd64.qcow2` exist on the host.

| Value | Guest on VLAN 200 | Guest on VLAN 300 |
|---|---|---|
| Subnet | `pve-spike-subnet-eu-de-1`, `10.250.4.0/24` | `pve-spike-subnet-eu-de-1b`, `10.250.8.0/24` |
| Reserved IP | `10.250.4.215` | `10.250.8.10` |
| VM number | 9201 | 9202 |

`<client-address>` in Step 6 is the address of any VSI in the first subnet, for example the client VSI of tutorial 12.

## Step 1: Allow the VLANs on the PCI interface

Run on your workstation. The server's PCI interface lists the VLAN IDs that the VPC delivers to the server. The install allowed only 100. Add 200 and 300:

```sh
PCI_ID=$(ibmcloud is bare-metal-server-network-attachments "$BM_ID" --output json | jq -r '.[]|select(.name=="pci1-mgmt")|.id')
ibmcloud is bare-metal-server-network-attachment-update "$BM_ID" "$PCI_ID" --name pci1-mgmt --allowed-vlans 100,200,300 --output json | jq -c '{name,allowed_vlans}'
```

The output is `{"name":"pci1-mgmt","allowed_vlans":[100,200,300]}`.

## Step 2: Create the second subnet

Run on your workstation. A subnet lies in an address prefix of its zone. The range `10.250.6.0/24` was in use by another resource in the VPC, and both the prefix and the subnet commands returned `cidr_conflict` for it. List the prefixes with `ibmcloud is vpc-address-prefixes "$VPC_ID"` and choose a free range. The test used `10.250.8.0/24`. <!-- ev: cidr-conflict -->

```sh
ibmcloud is vpc-address-prefix-create pve-spike-prefix-eu-de-1b "$VPC_ID" eu-de-1 10.250.8.0/24
Z1B_SUBNET_ID=$(ibmcloud is subnet-create pve-spike-subnet-eu-de-1b "$VPC_ID" --zone eu-de-1 \
  --ipv4-cidr-block 10.250.8.0/24 --resource-group-name "$PVE_RG" --output json | jq -r .id)
```

## Step 3: Create the two VLAN interfaces

Run on your workstation. Each guest gets a VLAN interface with the options of the earlier guests. The first is on VLAN 200 in the first subnet, and the second is on VLAN 300 in the second subnet.

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" --interface-type vlan --vlan 200 \
  --name pve-spike-vlan200 --vni-name pve-spike-vlan200-vni --vni-subnet "$Z1_SUBNET_ID" \
  --vni-rip-address 10.250.4.215 --vni-rip-name pve-spike-vlan200-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" --allow-to-float false
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" --interface-type vlan --vlan 300 \
  --name pve-spike-vlan300 --vni-name pve-spike-vlan300-vni --vni-subnet "$Z1B_SUBNET_ID" \
  --vni-rip-address 10.250.8.10 --vni-rip-name pve-spike-vlan300-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" --allow-to-float false
for v in pve-spike-vlan200-vni pve-spike-vlan300-vni; do
  ibmcloud is virtual-network-interface "$v" --output json | jq -r '"\(.name) \(.mac_address) \(.primary_ip.address)"'
done
```

The last loop prints `pve-spike-vlan200-vni 02:00:1E:DE:13:FC 10.250.4.215` and `pve-spike-vlan300-vni 02:00:01:DE:19:C7 10.250.8.10`. The Networking tab of the server in the IBM Cloud console lists both interfaces, and the PCI interface shows the allowed VLANs 100, 200 and 300.

![The Networking tab of pve-spike-bm-01 in the IBM Cloud console: eight network attachments, among them pve-spike-vlan200 on VLAN 200 in pve-spike-subnet-eu-de-1 at 10.250.4.215 and pve-spike-vlan300 on VLAN 300 in pve-spike-subnet-eu-de-1b at 10.250.8.10, and the PCI interface with allowed VLANs 100, 200, 300](../images/console/ibm-bare-metal-networking-vlans-200-300.jpg)

*Figure 1. The two new VLAN interfaces and the allowed VLANs.*

## Step 4: Create the guests

Run on the host as `root`. Each VM uses its VNI's MAC address, the bridge `vmbr0` and its VLAN tag, with the address and gateway of its subnet. This block creates the guest on VLAN 200. Run it again with `9202`, `pve-vlan300`, `02:00:01:DE:19:C7`, tag `300`, address `10.250.8.10/24` and gateway `10.250.8.1`.

```sh
qm create 9201 --name pve-vlan200 --memory 1024 --cores 1 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio=02:00:1E:DE:13:FC,bridge=vmbr0,tag=200 --serial0 socket --vga serial0
qm importdisk 9201 /root/debian-13-genericcloud-amd64.qcow2 local --format qcow2
qm set 9201 --scsi0 local:9201/vm-9201-disk-0.qcow2 --boot order=scsi0 --ide2 local:cloudinit \
  --ciuser debian --sshkeys /root/mig-key.pub --ipconfig0 ip=10.250.4.215/24,gw=10.250.4.1 --nameserver 161.26.0.10
qm resize 9201 scsi0 10G
qm start 9201
```

In the Proxmox VE web interface, the Hardware page of VM 9202 lists the network device with the VNI's MAC address on `vmbr0` with the VLAN tag 300.

![The Proxmox VE Hardware page of VM 9202 pve-vlan300: 1 GiB memory, 1 core, a cloud-init drive, a 10 GB disk and a VirtIO network device with the MAC address 02:00:01:DE:19:C7 on vmbr0 with VLAN tag 300](../images/console/proxmox-vm-9202-hardware-vlan-300.jpg)

*Figure 2. The hardware of the guest on VLAN 300.*

## Step 5: Open the VLANs on the bridge

Run on the host. After the guests booted, the guest on VLAN 200 sent ARP requests for its gateway `10.250.4.1` and got no answer, and `ping` from a VSI in the VPC failed for both guests. `bridge vlan show dev enp173s0np0` listed only VLAN 100 on the bridge's physical port, because the bridge was set up with `bridge-vids 100`. Add the VLANs on the port and in the file, so they stay after a restart: <!-- ev: bridge-vids -->

```sh
bridge vlan add vid 200 dev enp173s0np0
bridge vlan add vid 300 dev enp173s0np0
sed -i 's/^\tbridge-vids 100$/\tbridge-vids 100 200 300/' /etc/network/interfaces
bridge vlan show dev enp173s0np0
```

The last command lists the VLANs 100, 200 and 300 on `enp173s0np0`. Five seconds later, pings from a VSI in the VPC to `10.250.4.215` and `10.250.8.10` were answered, 2 of 2 each.

## Step 6: Check the guests

Run on your workstation, connected to the VPC (the test used the VPN). The command logs in to each guest and pings the others:

```sh
ssh debian@10.250.4.215 'hostname; ip -4 -br addr show eth0; for t in <client-address> 10.250.4.213 10.250.8.10; do ping -c2 -W2 -q $t | grep -o "[0-9]* received"; done; curl -s -m 6 https://api.ipify.org'
```

Each guest reached the VSI in the first subnet, the guest on VLAN 100 and the guest on the other VLAN, with 2 of 2 pings answered. The guest on VLAN 200 printed the public address the gateway's public address. The guest on VLAN 300 printed nothing, because the second subnet had no public gateway. Attach the gateway of the first subnet to the second subnet:

```sh
PGW_ID=$(ibmcloud is public-gateways --output json | jq -r '.[]|select(.name=="pve-spike-pgw-eu-de-1")|.id')
ibmcloud is subnet-update "$Z1B_SUBNET_ID" --pgw "$PGW_ID" --output json | jq -c '{name,pgw:.public_gateway.name}'
```

The output is `{"name":"pve-spike-subnet-eu-de-1b","pgw":"pve-spike-pgw-eu-de-1"}`, and eight seconds later the guest on VLAN 300 printed the gateway's public address. <!-- ev: vlan-guests -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Each VLAN interface bills nothing by itself but counts against the 256 network attachments of the server. Delete the guests, the two VLAN interfaces and the second subnet and its address prefix when you finish.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Configuring address prefixes](https://cloud.ibm.com/docs/vpc?topic=vpc-configuring-address-prefixes)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
