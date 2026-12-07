# Why does Proxmox local storage reject VM disks?

<!-- evidence: executed where=a lab account date=2026-11-18 -->

Proxmox VE reports that storage local does not support VM images because the storage does not list images as content. Add images to its content types.

![Proxmox local storage and the content types it allows. Flow: VM disk to Storage local (rejected without images). Numbered items: 1, Storage local rejects VM disks unless images is a content type.](../images/03-why-proxmox-local-storage-rejects-vm-disks.drawio.svg)

[Download the diagram](../images/03-why-proxmox-local-storage-rejects-vm-disks.drawio.svg) to open and edit it in draw.io.

The diagram shows the storage called local, its content types and the VM disk that needs the images type. Bold items are the parts this page describes; grey items are the surrounding context.

1. Storage local rejects VM disks unless images is a content type

## What's happening

`qm importdisk` fails on a fresh Proxmox VE 9.2 install with the message:

> storage local does not support vm images

The next command, `qm set` with the new disk, then reports `volume 'local:9100/vm-9100-disk-0.qcow2' does not exist`. <!-- ev: local-images -->

## Why it's happening

The `local` storage of a fresh install is a directory (`/var/lib/vz`). Its content types do not include `images`, which is the type for VM disks. <!-- ev: local-images -->

## How to fix it

1. Delete the half-created VM. It holds no data yet:

   ```sh
   qm stop 9100; qm destroy 9100 --purge
   ```

2. Set the content types of `local`, including `images`:

   ```sh
   pvesm set local --content backup,iso,images,import,vztmpl
   grep -A3 '^dir: local' /etc/pve/storage.cfg
   ```

   The output shows `content backup,iso,images,import,vztmpl`. <!-- ev: local-images -->

3. Create the VM again and run `qm importdisk`. It prints `unused0: successfully imported disk 'local:9100/vm-9100-disk-0.qcow2'`.

## Next steps

- [Install Proxmox VE on VPC bare metal, part 2: guest VMs](../tutorials/02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md)
- [Why does Veeam fail for a Proxmox guest that moved hosts?](04-why-veeam-fails-for-a-proxmox-guest-that-moved-hosts.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
