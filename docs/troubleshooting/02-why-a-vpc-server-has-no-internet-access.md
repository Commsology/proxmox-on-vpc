# Why does a VPC server have no internet access?

<!-- evidence: executed where=a lab account date=2026-11-18 -->

A VPC server cannot download packages when its security group has no outbound rule or its subnet has no public gateway. Add the missing piece.

![A VPC server with no internet access and its two causes. Flow: VPC server to Security group; Security group to Public gateway; Public gateway to Package servers (downloads). Numbered items: 1, A new security group has no outbound rule; 2, The subnet needs a public gateway.](../images/02-why-a-vpc-server-has-no-internet-access.drawio.svg)

[Download the diagram](../images/02-why-a-vpc-server-has-no-internet-access.drawio.svg) to open and edit it in draw.io.

The diagram shows the two things a server needs for outbound internet access: a security group outbound rule and a public gateway on its subnet. Bold items are the parts this page describes; grey items are the surrounding context.

1. A new security group has no outbound rule
2. The subnet needs a public gateway

## What's happening

A VSI or bare metal server in a VPC cannot reach the internet. `apt-get update` prints `Temporary failure resolving` for its mirrors, and `curl` to a public address returns no response (HTTP code `000`). <!-- ev: no-egress-sg -->

## Why it's happening

Two separate causes produced this in the install:

- **The security group had no outbound rule.** The helper VSI's new security group, created with `ibmcloud is security-group-create`, listed only the inbound rules that were added. With no outbound rule, the VSI could not start connections. <!-- ev: no-egress-sg -->
- **The subnet had no public gateway.** The new subnet in zone `eu-de-1` had none, and the host there could not reach the internet until one was attached. <!-- ev: no-egress-pgw -->

## How to fix it

1. List the outbound rules of the security group. `SG_ID` is the id of the group that is attached to the server, for example `SG_HELPER` from Step 2 of the install page:

   ```sh
   ibmcloud is security-group-rules "$SG_ID" --output json | jq -r '.[]|select(.direction=="outbound")|.protocol'
   ```

   If the output is empty, add an outbound rule:

   ```sh
   ibmcloud is security-group-rule-add "$SG_ID" outbound all --remote 0.0.0.0/0
   ```

2. Check whether the subnet has a public gateway. `SUBNET_ID` is the id of the server's subnet:

   ```sh
   ibmcloud is subnet "$SUBNET_ID" --output json | jq -r '.public_gateway.name // "no public gateway"'
   ```

   If the output is `no public gateway`, create a gateway in the subnet's zone and attach it:

   ```sh
   PGW_ID=$(ibmcloud is public-gateway-create pve-spike-pgw-eu-de-1 "$VPC_ID" eu-de-1 --output json | jq -r .id)
   ibmcloud is subnet-update "$SUBNET_ID" --pgw "$PGW_ID"
   ```

3. Test from the affected server:

   ```sh
   curl -s -m 8 -o /dev/null -w '%{http_code}\n' https://enterprise.proxmox.com/iso/SHA256SUMS
   ```

   The output is `200`. <!-- ev: no-egress-sg -->

## Next steps

- [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md)
- [Why does Proxmox local storage reject VM disks?](03-why-proxmox-local-storage-rejects-vm-disks.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
