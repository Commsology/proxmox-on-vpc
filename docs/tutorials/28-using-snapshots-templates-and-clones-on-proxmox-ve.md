# Use snapshots, templates and clones on Proxmox VE storage

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Take snapshots of guests on local ZFS, a VPC file share and Ceph, roll them back, turn a guest into a template, and make full and linked clones.

By the end, you know how long a snapshot and a rollback take on each storage type, which storage supports linked clones, and what stops a guest from becoming a template.

![Snapshots, templates and clones on three storage types. Flow: Local ZFS to Guest; Guest to Snapshot; Snapshot to Template; Template to Full and linked. Numbered items: 1, A snapshot is taken and rolled back; 2, A guest becomes a template; 3, Full and linked clones come from the template.](../images/28-using-snapshots-templates-and-clones-on-proxmox-ve.drawio.svg)

[Download the diagram](../images/28-using-snapshots-templates-and-clones-on-proxmox-ve.drawio.svg) to open and edit it in draw.io.

The diagram shows a guest with a snapshot, the template made from it and the clones, on local ZFS, a file share and Ceph. Bold items are what this page creates; grey items are what is already in place.

1. A snapshot is taken and rolled back
2. A guest becomes a template
3. Full and linked clones come from the template

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Snapshot**: the state of a guest's disks, and optionally its memory, at one moment, kept on the guest's own storage.
- **Template**: a guest that cannot start and serves as the source for clones.
- **Full clone**: a copy of all of a template's disks.
- **Linked clone**: a clone that shares the template's disk and stores only its own changes.

## Before you begin

- Complete [Add a third host and three Ceph monitors](24-adding-a-third-host-and-three-ceph-monitors.md). The storages are `local-zfs` (ZFS on host 1), `pve-share` (a VPC file share mounted as NFS, tutorial 18) and `ceph-host` (Ceph, tutorial 21).
- A Debian cloud image, as in [Add more Proxmox VE guests](06-adding-more-proxmox-ve-guests-on-vpc.md). The three guests 9701, 9702 and 9703 were created from it, one per storage, on the network `vx1`, and each held a marker file.

## Step 1: Snapshot and roll back

Run on host 1. Take a snapshot, change the marker file, roll back, and read the file again:

```sh
qm snapshot 9701 snap1
qm rollback 9701 snap1
```

The marker file was back after every rollback. A snapshot without memory leaves the guest stopped after the rollback, so run `qm start` again. The times:

| Storage | Guest | Snapshot | Rollback |
|---|---|---|---|
| Local ZFS | 9701 | 0.5 s | 0.7 s |
| Ceph (`ceph-host`) | 9703 | 1.4 s | 1.9 s |
| VPC file share (qcow2) | 9702 | 10.6 s | 10.9 s |

ZFS and Ceph snapshot at the storage layer. On the file share, Proxmox VE makes an internal qcow2 snapshot, so the time grows with the disk. <!-- ev: snap-basic -->

![The Snapshots tab of VM 9702 in the Proxmox VE web interface: snap1 without RAM, snap-ram and snap-ram2 with RAM, and NOW below them](../images/console/proxmox-vm-snapshots-tab.jpg)

*Figure 1. The snapshots of a guest on the file share. The column RAM tells which snapshots hold memory.*

## Step 2: Snapshot with memory

Add `--vmstate 1` to keep the memory. Write a file under `/dev/shm`, which exists only in memory, take the snapshot, delete the file, and roll back:

```sh
qm snapshot 9701 snap-ram --vmstate 1
qm rollback 9701 snap-ram
```

On ZFS the snapshot took 2.6 seconds and the rollback 1.7 seconds. On Ceph they took 2.2 and 3.5 seconds. The guests kept running without a restart: the uptime did not change and the file in `/dev/shm` came back. <!-- ev: snap-ram -->

On the file share, the snapshot took 37.6 seconds and the rollback 37.7 seconds, and the file in `/dev/shm` was missing after the rollback. A second try gave the same result. The cause was not found. Do not rely on memory snapshots on a file share.

## Step 3: Make a template

Stop the guest and make it a template:

```sh
qm shutdown 9701
qm template 9701
```

The first attempt ended with `unable to create template, because VM contains snapshots`. After `qm delsnapshot 9701 snap1` and the same for `snap-ram`, the template took 0.5 seconds. On the file share, `qm template` printed `chattr +i ... Operation not supported`, which does not stop it: the template exists. <!-- ev: snap-template -->

## Step 4: Clone

Run on host 1:

```sh
qm clone 9701 9711 --name pve-snap-full --full 1
qm clone 9701 9712 --name pve-snap-linked --full 0
qm clone 9701 9718 --name full-cross-ceph --full 1 --storage ceph-host
```

The full clone on ZFS took 5.0 seconds for a 10 GB disk, and the full clone to another storage, Ceph, took 2.9 seconds. The linked clone took 1.6 seconds. Its disk is `local-zfs:base-9701-disk-0/vm-9712-disk-0`, a layer on top of the template's disk. Both clones booted with the marker file. <!-- ev: snap-clone -->

![The Hardware tab of VM 9712 pve-snap-linked: the hard disk scsi0 is local-zfs:base-9701-disk-0/vm-9712-disk-0, size 10G](../images/console/proxmox-linked-clone-hardware.jpg)

*Figure 2. The disk of a linked clone points at the template's disk.*

Three limits showed up:

- A linked clone of a guest that is not a template fails with `Linked clone feature is not supported for 'local-zfs:vm-9701-disk-0'`.
- `--storage` with a linked clone fails with `parameter 'storage' not allowed for linked clones`. A linked clone stays on the template's storage.
- Linked clones work on ZFS (0.6 s), Ceph (0.8 s) and the file share (20.7 s, with an empty 1 GB disk). The time on the file share shows that it is not a good storage for clones. <!-- ev: snap-linked -->

## Clean-up

Snapshots keep growing with the changes of the guest, so delete the ones you do not need with `qm delsnapshot`. A template with linked clones cannot be deleted until the clones are. Delete the test guests 9701 to 9718 with `qm destroy <id>` when you finish.

## Next steps

- [Back up Proxmox VE guests with Proxmox Backup Server](27-backing-up-proxmox-ve-guests-with-proxmox-backup-server.md)
- [Use VPC file shares as storage for Proxmox VE hosts](18-using-vpc-file-shares-as-proxmox-ve-storage.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [About file shares for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-about)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
