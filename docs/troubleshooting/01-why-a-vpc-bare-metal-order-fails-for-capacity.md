# Why does a VPC bare metal order fail for capacity?

<!-- evidence: executed where=a lab account date=2026-11-18 -->

A bare metal server for VPC shows status failed with cannot_start_capacity because the zone has no free servers of that profile. Order in another zone.

![A bare metal order that fails for capacity in one zone. Flow: Bare metal order to Same profile ordered (order in another zone). Numbered items: 1, The order fails because the zone has no free servers of that profile; 2, The same profile ordered in another zone starts.](../images/01-why-a-vpc-bare-metal-order-fails-for-capacity.drawio.svg)

[Download the diagram](../images/01-why-a-vpc-bare-metal-order-fails-for-capacity.drawio.svg) to open and edit it in draw.io.

The diagram shows an order that fails in a zone with no free servers of the profile and the order that works in another zone. Bold items are the parts this page describes; grey items are the surrounding context.

1. The order fails because the zone has no free servers of that profile
2. The same profile ordered in another zone starts

## What's happening

`ibmcloud is bare-metal-server-create` accepts the order and returns a server with status `pending`. Within about 20 seconds the status changes to `failed`. <!-- ev: capacity-fail -->

The status reasons show:

> `cannot_start_capacity`: Insufficient capacity within the selected zone

## Why it's happening

The zone has no free physical servers of the profile you ordered. In the install, zone `eu-de-3` returned this error for nine profiles, from `mx3-metal-16x128` at 2.504 USD per hour to `mx3-metal-64x512` at 4.557 USD per hour. A larger or dearer profile did not help. <!-- ev: capacity-fail -->

## How to fix it

1. Read the status and its reason. `BM_ID` is the server id that Step 5 of the install page saved:

   ```sh
   ibmcloud is bare-metal-server "$BM_ID" --output json | jq '{status,status_reasons}'
   ```

2. Delete the failed order, so that its name and reserved IP address are free for the next order. <!-- ev: capacity-fail -->

   ```sh
   ibmcloud is bare-metal-server-delete "$BM_ID" --force
   ```

3. Order in another zone of the region. The zone needs an address prefix and a subnet first; see Step 1 of [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md). The same order for `mx3-metal-16x128` was accepted in zone `eu-de-1` and the server reached status `running`. <!-- ev: capacity-ok -->

If the server is in a different zone from your other resources, traffic between them crosses zones inside the VPC.

## Next steps

- [Installing Proxmox VE on IBM Cloud VPC bare metal](../tutorials/01-installing-proxmox-ve-on-vpc-bare-metal.md)
- [Why does a VPC server have no internet access?](02-why-a-vpc-server-has-no-internet-access.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
