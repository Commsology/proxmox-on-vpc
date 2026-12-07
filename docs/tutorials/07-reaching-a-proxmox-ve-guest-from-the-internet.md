# Reach a Proxmox VE guest from the internet on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Reserve a floating IP on a guest's VNI and limit inbound SSH to one public address, so a Proxmox VE guest on VPC bare metal is reachable from the internet.

A floating IP gives the guest a public IPv4 address, so the guest is exposed to the internet. The inbound rule on the guest security group limits that exposure to one address.

![A guest reachable from the internet through a floating IP. Flow: Workstation to Public internet (SSH); Public internet to Floating IP (TCP 22); Floating IP to Security group; Security group to Guest VM. Numbered items: 1, A floating IP is reserved on the guest VNI; 2, An inbound rule allows TCP 22 from one /32 address.](../images/07-reaching-a-proxmox-ve-guest-from-the-internet.drawio.svg)

[Download the diagram](../images/07-reaching-a-proxmox-ve-guest-from-the-internet.drawio.svg) to open and edit it in draw.io.

The diagram shows the path from your workstation across the internet to the floating IP, the VNI and the guest. Bold items are what this page creates; grey items are what is already in place.

1. A floating IP is reserved on the guest VNI
2. An inbound rule allows TCP 22 from one /32 address

## Terms used in this page

Terms such as VNI and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Floating IP**: a public IPv4 address that IBM Cloud VPC maps to one network interface. Traffic from the internet to the floating IP reaches the guest, and the guest's outgoing traffic leaves with that address.
- **/32**: an address range that holds exactly one IPv4 address.

## Before you begin

- Complete [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md), Steps 1 to 4. That page leaves the guest `pve-test-02` at `10.250.4.213` on the VNI `pve-spike-guest2-vni`, with the security group `pve-spike-sg-guest`. The same steps work for any guest created the same way.
- Set the variable `SG_GUEST` on your workstation. The block under "Before you begin" in [part 2 of the install](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md) sets it.
- Know the public IPv4 address of your workstation. The inbound rule uses it in Step 2.

## Step 1: Reserve a floating IP on the guest's VNI

Run on your workstation. The command reserves a floating IP and binds it to the VNI of the guest, so the guest's own network interface carries the public address. <!-- ev: fip-reserve -->

```sh
ibmcloud is floating-ip-reserve pve-spike-guest2-fip --vni pve-spike-guest2-vni
```

The command reserved the floating IP `pve-spike-guest2-fip` with the address `<floating-ip>`. Your address differs. Use the address your command prints in the following steps.

In the IBM Cloud console, open Floating IPs for VPC. The new floating IP is `Bound`, and the target is the bare metal server (the lab's list is filtered to the name `pve-spike`; the other entry is the lab's public gateway).

![The IBM Cloud Floating IPs for VPC list filtered on pve-spike: pve-spike-guest2-fip, Bound, <floating-ip>, target pve-spike-bm-01 (bare metal server), and pve-spike-pgw-eu-de-1, Bound, target a public gateway](../images/console/ibm-floating-ips.jpg)

Figure 1. The floating IP of guest 2.

## Step 2: Allow inbound SSH from one address

Run on your workstation. This command adds a rule to the guest security group that allows TCP port 22 from one `/32` address only. Replace `<your-public-ip>` with the public IPv4 address of your workstation. <!-- ev: fip-rule -->

```sh
ibmcloud is security-group-rule-add "$SG_GUEST" inbound tcp --remote "<your-public-ip>/32" --port-min 22 --port-max 22
```

The rule was added to `pve-spike-sg-guest`.

## Step 3: Log in to the guest through the floating IP

Run on your workstation. The `-4` option makes SSH use IPv4. <!-- ev: fip-ssh -->

```sh
ssh -4 debian@<floating-ip>
```

The guest answered. It showed the host name `pve-test-02` and `eth0` with `10.250.4.213/24`.

## Step 4: Check the guest's outgoing address and ICMP

Inside the guest, ask an internet service which address the request came from. <!-- ev: fip-egress -->

```sh
curl https://ifconfig.me
```

The command printed `<floating-ip>`, so the guest's outgoing traffic uses the floating IP.

From your workstation, a ping to `<floating-ip>` lost 100% of its packets. The guest security group has no inbound ICMP rule for that address, so the group blocks it. <!-- ev: fip-icmp -->

## Next steps

- [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md)
- [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md)
- Clean up: [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) releases the floating IP with `ibmcloud is floating-ip-release` (Step 5) and deletes the guest security group, with the SSH rule this page adds, in Step 6. <!-- ev: gap-fip-release -->

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About floating IPs](https://cloud.ibm.com/docs/vpc?topic=vpc-fip-about)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
