# Add more Proxmox VE guests on IBM Cloud VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Add guest number 2 and later guests to a Proxmox VE host on VPC bare metal: each guest gets a VLAN interface, a reserved IP, a MAC address and a VM.

By the end, a second guest, `pve-test-02`, answers SSH on its own VPC address `10.250.4.213`. The same four steps add guest 3 and every later guest. Only the numbers in the table of values change.

![A second guest with its own VPC address. Flow: Workstation to VLAN interface (ibmcloud CLI); VLAN interface to Reserved IP; Reserved IP to Guest VM; Guest VM to Proxmox VE host (runs on). Numbered items: 1, A VLAN interface and VNI hold the guest address; 2, A reserved IP fixes the address; 3, The VM uses the MAC address of the VNI.](../images/06-adding-more-proxmox-ve-guests-on-vpc.drawio.svg)

[Download the diagram](../images/06-adding-more-proxmox-ve-guests-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows the objects created for guest 2: a VLAN interface, a VNI with a reserved IP, and a VM that uses the VNI MAC address. Bold items are what this page creates; grey items are what is already in place.

1. A VLAN interface and VNI hold the guest address
2. A reserved IP fixes the address
3. The VM uses the MAC address of the VNI

## Terms used in this page

Terms such as bridge, VLAN, VLAN interface, VNI, reserved IP, IP spoofing and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Workstation**: the computer from which you run the `ibmcloud` commands.
- **Host**: the bare metal server that runs Proxmox VE.
- **Guest N**: the Nth guest VM on the host. Guest 1 is `pve-test-01`, from part 2 of the install. This page adds guest 2.

## Before you begin

- Complete [Install Proxmox VE on VPC bare metal, part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md), Steps 1 to 4. Part 2 leaves a VLAN-aware bridge `vmbr0`, the guest `pve-test-01` at `10.250.4.210`, the host's VLAN 100 interface at `10.250.4.212`, and the file `/root/debian-13-genericcloud-amd64.qcow2` on the host.
- Set the variables `BM_ID`, `SUBNET_ID` and `SG_GUEST` on your workstation. The block under "Before you begin" in part 2 sets them. They exist only in the shell where you set them.
- Run the workstation commands from the same directory as in part 1, because the host steps use the key `state/pve-spike-rsa`.

The commands in this page create guest 2. To create guest N, change the values in the table of values. Each guest needs its own row, because a VLAN interface, a reserved IP and a VM number can each belong to one guest only.

| Value | Guest 2 (this page) | Guest N |
|---|---|---|
| Attachment name | `pve-spike-guest2` | `pve-spike-guestN` |
| VNI name | `pve-spike-guest2-vni` | `pve-spike-guestN-vni` |
| Reserved IP name | `pve-spike-guest2-rip` | `pve-spike-guestN-rip` |
| Reserved IP address | `10.250.4.213` | An unused address in the subnet `10.250.4.0/24` |
| VM number | `9101` | An unused VM number |
| VM name | `pve-test-02` | A name of your choice |
| MAC address | `02:00:06:DE:13:FC` | The MAC address that Step 2 prints |

## Step 1: Create the guest's VLAN interface and reserved IP

Run on your workstation. The command creates a VLAN interface on VLAN 100 on the bare metal server. The interface has its own VNI and its own reserved IP, IP spoofing off and the guest security group. The VPC delivers traffic for `10.250.4.213` to this interface. <!-- ev: guest2-attachment -->

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" \
  --interface-type vlan --vlan 100 --name pve-spike-guest2 \
  --vni-name pve-spike-guest2-vni --vni-subnet "$SUBNET_ID" \
  --vni-rip-address 10.250.4.213 --vni-rip-name pve-spike-guest2-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" \
  --allow-to-float false --output json
```

The attachment was created with VLAN 100, IP spoofing off (`ais false`), infrastructure NAT on (`ein true`), `allow-to-float false` and the security group `pve-spike-sg-guest`. The options are the same as in part 2, Step 2.

In the IBM Cloud console, open Bare metal servers, select the server and open the Networking tab. The page lists the PCI interface of the host and one VLAN (100) interface for each guest, each with its reserved IP address. A guest that you added earlier is in the list as well. The page also shows how many network attachments the server can hold: this server showed "Using 6 of 256 available network attachments".

![The IBM Cloud Networking tab of the bare metal server pve-spike-bm-01 with six network attachments: the PCI interface pci1-mgmt at 10.250.4.200 and VLAN 100 interfaces for guest2 (10.250.4.213, floating IP 203.0.113.70), guest3, hostvlan, testvm and worker, with the text Using 6 of 256 available network attachments](../images/console/ibm-bare-metal-networking-six-attachments.jpg)

Figure 1. The network attachments of the server.

## Step 2: Read the MAC address of the VNI

Run on your workstation. The VPC gives every VNI a MAC address. The guest's network card must use that MAC address, so read it before you create the VM. <!-- ev: guest2-mac -->

```sh
ibmcloud is virtual-network-interface pve-spike-guest2-vni --output json | jq -r '"\(.name) \(.mac_address) \(.primary_ip.address)"'
```

The command prints the VNI name, its MAC address and `10.250.4.213`. The MAC address of `pve-spike-guest2-vni` was `02:00:06:DE:13:FC`. Your MAC address differs. Use the one your command prints in the next step.

## Step 3: Create the VM with that MAC address

Run on the host, as `root`, from an SSH session: `ssh -i state/pve-spike-rsa root@10.250.4.200`. The VM uses the same Debian 13 cloud image as guest 1. The disk is a QCOW2 file on `local`, resized to 30 GB. The network card uses the VNI's MAC address, the bridge `vmbr0` and VLAN tag 100. Cloud-init, which configures the guest at its first boot, sets the guest's address to the reserved IP. <!-- ev: guest2-vm -->

```sh
MAC=02:00:06:DE:13:FC
qm create 9101 --name pve-test-02 --memory 2048 --cores 2 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio=$MAC,bridge=vmbr0,tag=100 --agent enabled=1 --serial0 socket --vga serial0
qm importdisk 9101 /root/debian-13-genericcloud-amd64.qcow2 local --format qcow2
qm set 9101 --scsi0 local:9101/vm-9101-disk-0.qcow2 --boot order=scsi0 --ide2 local:cloudinit
qm resize 9101 scsi0 30G
qm set 9101 --ciuser debian --sshkeys /root/.ssh/authorized_keys \
  --ipconfig0 ip=10.250.4.213/24,gw=10.250.4.1 --nameserver 161.26.0.7
qm start 9101
```

`10.250.4.213` is the reserved IP from Step 1 and `10.250.4.1` is the subnet's gateway. `161.26.0.7` is the DNS server that part 2 used. The VM `pve-test-02` was created and started.

To start the guest again whenever the host boots, set the VM's `onboot` option. The guests `9100` and `9101` had `onboot=1` when the host was patched and restarted in [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md). <!-- ev: guest2-onboot -->

```sh
qm set 9101 --onboot 1
```

In the Proxmox VE web interface, select the VM `9101 (pve-test-02)` and open Hardware. The page lists the disk, the cloud-init drive and the network card with the VNI's MAC address and the VLAN tag 100.

![The Proxmox VE Hardware page of VM 9101 pve-test-02: 2 GiB memory, 2 cores, a cloud-init drive, a 30 GB disk and a VirtIO network device with the MAC address 02:00:06:DE:13:FC on vmbr0 with VLAN tag 100](../images/console/proxmox-vm-9101-hardware.jpg)

Figure 2. The hardware of guest 2.

## Step 4: Check the guest

Run on your workstation, connected to the VPC (the test used the VPN). The command logs in as `debian` and prints the guest's host name, address and default route. <!-- ev: guest2-check -->

```sh
ssh -i state/pve-spike-rsa debian@10.250.4.213 'hostname; ip -4 -br addr show; ip route | head -2'
```

The output shows the host name `pve-test-02`, `eth0` with `10.250.4.213/24` and the default route `via 10.250.4.1`.

## Next steps

- [Reach a Proxmox VE guest from the internet](07-reaching-a-proxmox-ve-guest-from-the-internet.md): give the guest a floating IP and limit access to one address.
- [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md)
- [Back up a Proxmox VE VM with Veeam on VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md)
- Clean up: on the host, `qm stop 9101 && qm destroy 9101`. On your workstation, `ibmcloud is bare-metal-server-network-attachment-delete "$BM_ID" pve-spike-guest2 -f`; the VNI and reserved IP go with it because the attachment was created with auto-delete. [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) lists every resource of the series. The server bills by the hour until you delete it.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [About IP spoofing checks](https://cloud.ibm.com/docs/vpc?topic=vpc-ip-spoofing-about)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
