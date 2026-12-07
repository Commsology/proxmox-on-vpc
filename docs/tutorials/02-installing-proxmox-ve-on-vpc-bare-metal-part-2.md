# Install Proxmox VE on VPC bare metal, part 2: guest VMs

<!-- evidence: executed where=a lab account date=2026-11-18 -->

Part 2 of 2: make the bridge VLAN-aware, give a guest VM its own VPC address on VLAN 100, add the host's VLAN 100 interface and check the guest network.

![Proxmox VE on a VPC bare metal server with a helper and a Veeam server. Flow: Helper VSI to Proxmox VE host (Flow 1); Guest VM to Veeam server (Flow 2); Veeam worker VM to Host VLAN 100 (Flow 3); Veeam worker VM to Veeam server (Flow 4); Operator to Proxmox VE host (SSH, web). Numbered items: 1, The helper VSI serves the boot files, ISO and answer file; 2, The bare metal server runs Proxmox VE; 3, The guest VM has its own VLAN attachment and VPC address; 4, The host has its own VLAN 100 interface that the worker calls; 5, The Veeam worker VM moves backup data.](../images/proxmox-vpc-architecture.drawio.svg)

[Download the diagram](../images/proxmox-vpc-architecture.drawio.svg) to open and edit it in draw.io.

The diagram shows the resources of the install and four traffic flows, labelled Flow 1 to Flow 4. Bold items are the parts this page describes; grey items are the surrounding context.

1. The helper VSI serves the boot files, ISO and answer file
2. The bare metal server runs Proxmox VE
3. The guest VM has its own VLAN attachment and VPC address
4. The host has its own VLAN 100 interface that the worker calls
5. The Veeam worker VM moves backup data

- Flow 1: the server loads the Proxmox kernel, installer and answer file from the helper VSI on TCP 8080.
- Flow 2: the guest VM connects to the Veeam server on TCP 443, 2500, 6160 and 10001.
- Flow 3: the Veeam worker calls the Proxmox API on the host VLAN 100 address, TCP 8006.
- Flow 4: the Veeam worker sends backup data to the Veeam server.

The diagram, in words, is in [Architecture of Proxmox VE on IBM Cloud VPC bare metal](../concepts/02-architecture-of-proxmox-ve-on-vpc-bare-metal.md#the-architecture).

## Terms used in this page

Terms such as bridge, VLAN, VLAN interface, VNI, reserved IP, IP spoofing and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Workstation**: the computer from which you run the `ibmcloud` commands.
- **Host**: the bare metal server that runs Proxmox VE.
- **Guest**: a VM that runs on the host. In this page the guest is `pve-test-01`.
- **Veeam server**: the Veeam Backup & Replication server in the VPC. The install used `<veeam-server>` at `<veeam-address>`.
- **Mount server**: a Linux server at `<mount-server-address>` that the Veeam server uses for file restores.
- **Veeam worker**: a small VM that Veeam deploys on the host to move disk data to the backup repository.

## Before you begin

- Complete [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md), Steps 1 to 6. Part 1 leaves a Proxmox VE 9.2 host at `10.250.4.200` that answers SSH as `root` with the key `state/pve-spike-rsa`.
- Run the workstation commands from the same directory as in part 1, because the steps use the relative path `state/`. That directory holds `state/pve-spike-rsa`.
- A Veeam Backup & Replication server (the **Veeam server**) in the VPC, for the rules and the last part of Step 4. The install used `<veeam-server>` at `<veeam-address>`. Skip those parts if you have no Veeam server; test against any other server in the VPC instead.
- The steps use the variables `BM_ID`, `SUBNET_ID`, `SG_HOST` and `SG_GUEST`. Part 1 sets them in its shell, and they exist only in that shell. If you closed the shell, run this on your workstation to set them again. It targets the region and resource group and then reads each id by the name that part 1 gave the resource:

```sh
ibmcloud target -r eu-de -g <resource-group>
BM_ID=$(ibmcloud is bare-metal-servers --output json | jq -r '.[] | select(.name=="pve-spike-bm-01") | .id')
SUBNET_ID=$(ibmcloud is subnet pve-spike-subnet-eu-de-1 --output json | jq -r .id)
SG_HOST=$(ibmcloud is security-group pve-spike-sg-host --output json | jq -r .id)
SG_GUEST=$(ibmcloud is security-group pve-spike-sg-guest --output json | jq -r .id)
```

The steps use these values. Replace them with your own.

| Value | Example |
|---|---|
| Server zone and subnet | `eu-de-1`, `pve-spike-subnet-eu-de-1`, `10.250.4.0/24` |
| Server name | `pve-spike-bm-01` |
| Server address | `10.250.4.200` |

Each step says where to run its commands: on your **workstation** or on the **host** (the bare metal server from part 1).
- Placeholders used on this page: `<veeam-server>` is the name of your Veeam Backup & Replication server; `<veeam-address>` is the private address of the Veeam server; `<mount-server-address>` is the private address of a Linux mount server for Veeam; `<resource-group>` is your resource group; `<veeam-security-group-id>` is the ID of the Veeam server's security group.

## Step 1: Make the bridge VLAN-aware

Run on the host, as `root`, from an SSH session: `ssh -i state/pve-spike-rsa root@10.250.4.200`. Guests use VLAN 100, so the bridge must carry that tag. The installer wrote this `vmbr0` section, and the commands add two lines to it. <!-- ev: vlan-bridge -->

```text
auto vmbr0
iface vmbr0 inet static
	address 10.250.4.200/24
	gateway 10.250.4.1
	bridge-ports enp173s0np0
	bridge-stp off
	bridge-fd 0
```

A mistake here cuts off your SSH session, so the first two commands copy the file and schedule an automatic revert after 120 seconds. Run the whole block, open a second SSH session to check, and run `touch /root/keep-net` from either session, all within the 120 seconds. If the `sed` command matches nothing, because your file has other spacing, the `bridge vlan show` check shows no VLAN `100` and nothing has changed.

```sh
cp /etc/network/interfaces /root/interfaces.orig
(sleep 120; [ -f /root/keep-net ] || { cp /root/interfaces.orig /etc/network/interfaces; ifreload -a; }) >/dev/null 2>&1 &
sed -i 's/^\tbridge-fd 0$/\tbridge-fd 0\n\tbridge-vlan-aware yes\n\tbridge-vids 100/' /etc/network/interfaces
ifreload -a
bridge vlan show | head -6
```

The output lists VLAN `100` on `enp173s0np0`. Open a second SSH session. If it connects, cancel the revert:

```sh
touch /root/keep-net
```

Enable disk images on the `local` storage. The `local` storage in the install did not allow VM disk images: see [Why does Proxmox local storage reject VM disks?](../troubleshooting/03-why-proxmox-local-storage-rejects-vm-disks.md).

```sh
pvesm set local --content backup,iso,images,import,vztmpl
```

The Network page of the node in the Proxmox VE web interface shows the bridge. <!-- ev: console-views -->

![The Network page of the node pve-spike-01 in the Proxmox VE web interface: the Linux bridge vmbr0 with VLAN aware set to Yes, address 10.250.4.200/24 and gateway 10.250.4.1](../images/console/proxmox-node-network.png)

*Figure 1. The bridge `vmbr0` with VLAN aware set to Yes.*

## Step 2: Create the guest's VLAN interface and the guest VM

Run the first block on your workstation and the second on the host. Create the guest's VPC network interface first. It is a VLAN interface on VLAN 100 with a reserved address, IP spoofing off and the guest security group. <!-- ev: vlan-attachment -->

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" \
  --interface-type vlan --vlan 100 --name pve-spike-testvm \
  --vni-name pve-spike-testvm-vni --vni-subnet "$SUBNET_ID" \
  --vni-rip-address 10.250.4.210 --vni-rip-name pve-spike-testvm-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" \
  --allow-to-float false --output json
ibmcloud is virtual-network-interface pve-spike-testvm-vni --output json | jq -r '"\(.name) \(.mac_address) \(.primary_ip.address)"'
```

The last command prints the interface name, its MAC address and `10.250.4.210`. The install printed `02:00:02:DE:13:FC`. Use the MAC address that your command prints in the `MAC=` line of the `qm create` block. DHCP answers only for that MAC address. In the install, a guest with another MAC address and the same static address also worked. <!-- ev: mac-learning --> The options mean: `--vni-ein true` keeps infrastructure NAT enabled, the VPC feature that maps a public gateway address onto the interface; `--vni-auto-delete true` deletes the VNI when the attachment is deleted; `--allow-to-float false` keeps the interface on this server. <!-- ev: gap-vlan-flags -->

Create a second VLAN interface the same way for a Veeam worker VM that [Back up a Proxmox VE VM with Veeam on VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md) deploys. Use the name `pve-spike-worker`, the address `10.250.4.211` and the same options. <!-- ev: worker-attachment -->

On the host, download the Debian 13 cloud image, check it, and create the VM. The guest's network card uses the VPC interface's MAC address, the bridge `vmbr0` and VLAN tag 100. The disk is a QCOW2 file on `local`. <!-- ev: test-vm -->

```sh
cd /root
wget -q -c https://cloud.debian.org/images/cloud/trixie/latest/debian-13-genericcloud-amd64.qcow2
curl -sL https://cloud.debian.org/images/cloud/trixie/latest/SHA512SUMS | grep genericcloud-amd64.qcow2 | sha512sum -c -
MAC=02:00:02:DE:13:FC
qm create 9100 --name pve-test-01 --memory 2048 --cores 2 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio=$MAC,bridge=vmbr0,tag=100 --agent enabled=1 --serial0 socket --vga serial0
qm importdisk 9100 /root/debian-13-genericcloud-amd64.qcow2 local --format qcow2
qm set 9100 --scsi0 local:9100/vm-9100-disk-0.qcow2 --boot order=scsi0 --ide2 local:cloudinit
qm resize 9100 scsi0 30G
qm set 9100 --ciuser debian --sshkeys /root/.ssh/authorized_keys \
  --ipconfig0 ip=10.250.4.210/24,gw=10.250.4.1 --nameserver 161.26.0.7
qm start 9100
```

`9100` is any VM number that is not in use. The guest address `10.250.4.210` is the reserved address of its VLAN interface, `10.250.4.1` is the subnet's gateway, and `161.26.0.7` is a DNS server that the helper VSI also used.

The `sha512sum` command prints `debian-13-genericcloud-amd64.qcow2: OK`, and `qm status 9100` prints `status: running`.

The Hardware page of the guest in the Proxmox VE web interface shows its network device. <!-- ev: console-views -->

![The Hardware page of VM 9100 pve-test-01 in the Proxmox VE web interface: 2 GiB memory, a 30 GB disk on local storage and the network device on bridge vmbr0 with VLAN tag 100](../images/console/proxmox-vm-hardware.png)

*Figure 2. The guest `pve-test-01` on bridge `vmbr0` with VLAN tag 100.*

## Step 3: Give the host its own VLAN 100 interface

The Veeam worker VM calls the Proxmox API on port 8006 at the host's address. The host address `10.250.4.200` is on the untagged network, and the worker is on VLAN 100, so the worker's traffic to that address is dropped. The first Veeam backup failed for this reason: the worker test timed out after 300 seconds. The fix is a third VLAN interface for the host itself, and a matching interface on the bridge. <!-- ev: host-vlan -->

Run the first command on your workstation and the rest on the host. The address `10.250.4.212` is the host's VLAN 100 address.

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" \
  --interface-type vlan --vlan 100 --name pve-spike-hostvlan \
  --vni-name pve-spike-hostvlan-vni --vni-subnet "$SUBNET_ID" \
  --vni-rip-address 10.250.4.212 --vni-rip-name pve-spike-hostvlan-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_HOST" \
  --allow-to-float false --output json
```

On the host, write the interface and a separate routing table, so replies to `10.250.4.212` leave on VLAN 100 and the main default route stays on the untagged network. The `/32` routes keep the guest addresses `10.250.4.210` and `10.250.4.211` on VLAN 100.

```sh
cat > /etc/network/interfaces.d/vmbr0-100 <<'EOT'
auto vmbr0.100
iface vmbr0.100 inet static
    address 10.250.4.212/24
    post-up ip route del 10.250.4.0/24 dev vmbr0.100 || true
    post-up ip route add 10.250.4.0/24 dev vmbr0.100 src 10.250.4.212 table 100
    post-up ip route add default via 10.250.4.1 dev vmbr0.100 table 100
    post-up ip rule add from 10.250.4.212 table 100
    post-up ip route add 10.250.4.210/32 dev vmbr0.100
    post-up ip route add 10.250.4.211/32 dev vmbr0.100
EOT
ifreload -a
ip -br addr show vmbr0.100
```

The output shows `vmbr0.100` with `10.250.4.212/24`. After this change the worker test passed and the backup ran.

The Networking tab of the server in the IBM Cloud console lists the four network attachments. <!-- ev: console-views -->

![The Networking tab of pve-spike-bm-01 in the IBM Cloud console: the PCI attachment at 10.250.4.200 and the VLAN 100 attachments pve-spike-hostvlan at 10.250.4.212, pve-spike-testvm at 10.250.4.210 and pve-spike-worker at 10.250.4.211, all with status Stable](../images/console/ibm-bare-metal-network-attachments.png)

*Figure 3. The four network attachments of `pve-spike-bm-01`.*

## Step 4: Check the guest's network

Run on your workstation. If you use a Veeam server, add four inbound rules for the new subnet to the security group of the Veeam server first. They match the rules that the Veeam server already had for its own subnet. The Veeam server's group is shared, so list its rules and change nothing else. <!-- ev: vbr-sg -->

```sh
VBR_SG_ID=<veeam-security-group-id>   # the id of the Veeam server's group; replace it with yours
for r in 2500-3300 6160-6170 10001-10006 443-443; do
  ibmcloud is security-group-rule-add "$VBR_SG_ID" inbound tcp --remote 10.250.4.0/24 --port-min ${r%-*} --port-max ${r#*-}
done
```

Ping the guest and log in as `debian`. The guest's own address answers, which shows that the VPC delivers traffic to the VLAN interface. <!-- ev: guest-network -->

```sh
ping -c2 10.250.4.210
ssh -i state/pve-spike-rsa debian@10.250.4.210 'ip -4 -br addr show; ip route | head -2'
```

The output shows `eth0` with `10.250.4.210/24` and the default route `via 10.250.4.1`. Then test a TCP port on a server in another subnet of the VPC. The install used the Veeam server:

```sh
ssh -i state/pve-spike-rsa debian@10.250.4.210 \
  'for p in 443 2500 6160 10001; do timeout 4 bash -c "echo > /dev/tcp/<veeam-address>/$p" 2>/dev/null && echo "VBR:$p open" || echo "VBR:$p closed/filtered"; done'
```

The output is `VBR:443 open`, `VBR:2500 open`, `VBR:6160 open` and `VBR:10001 open`. <!-- ev: guest-to-vbr -->

## Next steps

- [Back up a Proxmox VE VM with Veeam on VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md), then [restore it](04-restoring-a-proxmox-ve-vm-with-veeam.md)
- [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md)
- The server bills by the hour until you delete it, and so does the helper VSI from part 1.
- [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md)
- [Why does Proxmox local storage reject VM disks?](../troubleshooting/03-why-proxmox-local-storage-rejects-vm-disks.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
