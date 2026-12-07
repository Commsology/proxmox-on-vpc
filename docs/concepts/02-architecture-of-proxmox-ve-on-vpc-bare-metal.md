# Architecture of Proxmox VE on IBM Cloud VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-18 -->

Proxmox VE runs on one VPC bare metal server in zone eu-de-1, installed over the network from a helper server, with guests on VLAN 100 and a Veeam server.

## Terms used in this page

Terms are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Helper VSI**: a small virtual server instance in the VPC. It builds the Proxmox network boot files and serves them over HTTP.
- **VSI**: virtual server instance. An IBM Cloud VPC virtual machine.
- **Veeam server**: the Veeam Backup & Replication server of the lab, a Windows VSI. Guests send backup data to it.
- **Mount server**: a Linux server that the Veeam server uses to mount backups for file restores.
- **Veeam worker**: a small VM that Veeam deploys on a Proxmox VE host to move disk data to the backup repository. This design reserves a VLAN interface for it.
- **The install**: the lab install that [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md) records. The addresses and names on this page come from it.
- **Operator**: the person at the workstation that connects over the VPN.

## The architecture

![Proxmox VE on a VPC bare metal server with a helper and a Veeam server. Flow: Helper VSI to Proxmox VE host (Flow 1); Guest VM to Veeam server (Flow 2); Veeam worker VM to Host VLAN 100 (Flow 3); Veeam worker VM to Veeam server (Flow 4); Operator to Proxmox VE host (SSH, web). Numbered items: 1, The helper VSI serves the boot files, ISO and answer file; 2, The bare metal server runs Proxmox VE; 3, The guest VM has its own VLAN attachment and VPC address; 4, The host has its own VLAN 100 interface that the worker calls; 5, The Veeam worker VM moves backup data.](../images/proxmox-vpc-architecture.drawio.svg)

[Download the diagram](../images/proxmox-vpc-architecture.drawio.svg) to open and edit it in draw.io.

The diagram shows the resources of the install and four traffic flows, labelled Flow 1 to Flow 4. Bold items are the parts this page describes; grey items are the surrounding context.

1. The helper VSI serves the boot files, ISO and answer file
2. The bare metal server runs Proxmox VE
3. The guest VM has its own VLAN attachment and VPC address
4. The host has its own VLAN 100 interface that the worker calls
5. The Veeam worker VM moves backup data

The diagram, in words: your VPC in region eu-de has two subnets in two zones. The subnet `10.250.4.0/24` in zone `eu-de-1` holds the bare metal server `pve-spike-bm-01`, which runs Proxmox VE. The server's PCI interface has the host address `10.250.4.200`, untagged. Inside the server, the VLAN-aware bridge `vmbr0` carries VLAN 100 for three users: the host's own VLAN 100 interface at `10.250.4.212`, the Veeam worker VM at `10.250.4.211` and the guest VM `pve-test-01` at `10.250.4.210`. Each of the three has its own VLAN attachment and virtual network interface (VNI) in the VPC. The security group `pve-spike-sg-host` covers the PCI interface and the host's VLAN attachment, and `pve-spike-sg-guest` covers the worker's and the guest's attachments. A public gateway on the `eu-de-1` subnet gives outbound internet access. The subnet `10.250.0.0/24` in zone `eu-de-3` holds the helper VSI `pve-spike-helper` at `<helper-address>` with its security group `pve-spike-sg-helper`, the Veeam server `<veeam-server>` at `<veeam-address>` with the backup repository, and the Linux mount server at `<mount-server-address>`. The operator connects from the enterprise network through a VPN gateway to the host on SSH (TCP 22) and the web interface (TCP 8006); this is the dashed line. Four numbered flows run in the diagram: 1, the server loads boot files from the helper VSI; 2, the guest sends traffic into the VPC through its own VLAN attachment; 3, the Veeam worker calls the Proxmox API on the host's VLAN 100 address; 4, the worker sends backup data through its VLAN attachment to the Veeam server.

The numbered flows in the diagram:

1. During the install, the server loads the Proxmox kernel, installer and answer file from the helper VSI on TCP 8080 (iPXE boot). <!-- ev: ipxe-flow -->
2. The guest VM connects to the Veeam server through its own VLAN attachment, on TCP ports 443, 2500, 6160 and 10001. The traffic stays inside the VPC, and no address translation changes the guest's address. <!-- ev: guest-to-vbr -->
3. The Veeam worker calls the Proxmox API on TCP 8006 at the host's VLAN 100 address, `10.250.4.212`.
4. The Veeam worker sends backup data to the Veeam server and its repository on TCP 2500-3300, 6160, 10001-10006 and 443.

The operator's access over the VPN is not numbered. The VPC sees the operator's traffic as coming from the address your admin VPN gives your workstation. <!-- ev: operator-access --> The host also downloads packages and images through the public gateway. <!-- ev: internet-egress -->

## Components

The table lists each resource, where it is and what it does.

| Component | Where | Address | What it does |
|---|---|---|---|
| Bare metal server `pve-spike-bm-01` | Zone eu-de-1 | 10.250.4.200 | Runs Proxmox VE 9.2.2 and the guests |
| Helper VSI `pve-spike-helper` | Zone eu-de-3 | <helper-address> | Serves the network boot files, the ISO and the answer file |
| Guest VM `pve-test-01` | On the server, VLAN 100 | 10.250.4.210 | Test guest with its own VPC address |
| VLAN interface `pve-spike-testvm` | Server, VLAN 100 | 10.250.4.210 | Gives the guest its VPC identity |
| VLAN interface `pve-spike-worker` | Server, VLAN 100 | 10.250.4.211 | Reserved for a Veeam worker VM |
| Public gateway `pve-spike-pgw-eu-de-1` | Zone eu-de-1 | None | Outbound internet access for the subnet |
| Veeam server | Zone eu-de-3 | The address of your Veeam server | Receives backup traffic from guests |

## Security groups

The install created three security groups. Each is attached to the VNIs of one kind of resource, and each also allows all outbound traffic. <!-- ev: sg-outbound -->

| Group | Attached to | Allows inbound |
|---|---|---|
| `pve-spike-sg-host` | The server's PCI interface | TCP 22 and 8006 and ping from the operator and the Veeam server; all traffic from itself and the guest group |
| `pve-spike-sg-guest` | Each guest's VLAN interface | TCP 22 and ping from the operator; all TCP from the Veeam server and its mount server; all traffic from itself and the host group |
| `pve-spike-sg-helper` | The helper VSI | TCP 22 from the operator; TCP 8080 from the server's address |

The Veeam server's own security group needed four more inbound rules, for the subnet in zone `eu-de-1`: TCP 2500-3300, 6160-6170, 10001-10006 and 443. <!-- ev: vbr-sg -->

## Requirements of this design

The table lists what the design needs and where each requirement came from.

| Requirement | Why |
|---|---|
| Bare metal capacity in the zone | A server order fails at once with `cannot_start_capacity` when the zone has none. See [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md). |
| An address prefix and a subnet in the server's zone | A subnet must lie inside an address prefix of its zone. The VPC had a prefix only in `eu-de-3`, so the install added `10.250.4.0/24` in `eu-de-1`. |
| IP spoofing off on every VNI | Each guest has its own VNI, so the VPC needs no spoofing exception. |
| The VLAN ID listed on the PCI interface | The server's PCI interface listed VLAN 100 as allowed when the server was created. |
| A security group on every VNI, set when it is created | The install passed the security group in the command that created each VNI. |
| An outbound rule and a public gateway | The helper VSI had no internet access until its security group got an outbound rule, and the subnet in `eu-de-1` had none until a public gateway was attached. See [Why does a VPC server have no internet access?](../troubleshooting/02-why-a-vpc-server-has-no-internet-access.md). |

## Next steps

- [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
