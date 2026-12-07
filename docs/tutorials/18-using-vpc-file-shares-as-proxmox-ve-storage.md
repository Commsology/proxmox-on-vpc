# Use VPC file shares as storage for Proxmox VE hosts

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Size a VPC file share for Proxmox VE VM disks, measure its speed from hosts in two zones, and check whether block volumes attach to the bare metal servers.

By the end, you know how the share's IOPS setting sets its speed, that the zone of the host does not change that speed, and that the bare metal profiles of the lab accept no block volume.

![VPC file shares as storage for Proxmox VE hosts. Flow: Proxmox VE host 1 to pve-spike-share (NFS); Proxmox VE host 2 to pve-spike-share-fast (NFS); Proxmox VE host 1 to pve-spike-share-fast (NFS); Proxmox VE host 2 to pve-spike-share (NFS). Numbered items: 1, A share with a higher IOPS setting; 2, A block volume was checked and does not attach to the bare metal profile.](../images/18-using-vpc-file-shares-as-proxmox-ve-storage.drawio.svg)

[Download the diagram](../images/18-using-vpc-file-shares-as-proxmox-ve-storage.drawio.svg) to open and edit it in draw.io.

The diagram shows two file shares with different IOPS settings, the hosts in two zones that mount them and the block volume check. Bold items are what this page creates; grey items are what is already in place.

1. A share with a higher IOPS setting
2. A block volume was checked and does not attach to the bare metal profile

## Terms used in this page

Terms such as VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **File share**: an NFS storage volume that a VPC provides. The `dp2` profile has a size and an IOPS setting that you choose.
- **IOPS**: input and output operations per second. The share limits the number of operations per second, and the speed follows from the size of each operation.
- **Block volume**: a VPC disk that attaches to a server as a block device.
- **Mount target**: the VNI through which hosts mount a share.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md). It creates the first share `pve-spike-share`, with 600 IOPS, in `eu-de-1`. The steps below use it and add a second share.
- Set `SG_SHARE`, `Z1_SUBNET_ID` and `PVE_RG` on your workstation as in that tutorial.

## Step 1: Create a share with a higher IOPS setting

Run on your workstation. The command creates a share of 100 GB with 3000 IOPS in `eu-de-1`, with the owner `65534:65534` that tutorial 11 explains, and a mount target at `10.250.4.222`.

```sh
SHARE3_ID=$(ibmcloud is share-create --name pve-spike-share-fast --zone eu-de-1 --profile dp2 --size 100 --iops 3000 \
  --initial-owner-uid 65534 --initial-owner-gid 65534 --resource-group-name "$PVE_RG" --output json | jq -r .id)
ibmcloud is share-mount-target-create "$SHARE3_ID" --transit-encryption none --access-protocol nfs4 \
  --subnet "$Z1_SUBNET_ID" --vni-name pve-spike-share3-vni --vni-auto-delete true \
  --vni-rip-address 10.250.4.222 --vni-rip-auto-delete true --vni-rip-name pve-spike-share3-rip \
  --vni-sgs "$SG_SHARE" --name pve-spike-share3-mt --resource-group-name "$PVE_RG" --output json | jq -r .id
```

The share details page in the IBM Cloud console shows the profile `dp2`, the size 100 GB, the maximum IOPS 3000 and the allowed encryption in transit modes IPsec and None.

![The details page of the file share pve-spike-share-fast in the IBM Cloud console: location eu-de-1, profile dp2, size 100 GB, maximum IOPS 3000, allowed encryption in transit modes IPsec and None](../images/console/ibm-file-share-details-3000-iops.jpg)

*Figure 1. The share with 3000 IOPS.*

## Step 2: Measure both shares from both zones

Run on the host. Read the mount path with `ibmcloud is share-mount-target "$SHARE3_ID" <mount-target-id> --output json | jq -r .mount_path`. Mount the new share by hand, write and read 1 GiB with direct I/O, and unmount it. Run the same two `dd` commands on the existing mount `/mnt/pve/pve-share`. Run the whole step on both hosts.

```sh
mkdir -p /mnt/fast
mount -t nfs4 -o vers=4.1 10.250.4.222:/<share-path> /mnt/fast
dd if=/dev/zero of=/mnt/fast/speed.bin bs=1M count=1024 oflag=direct
dd if=/mnt/fast/speed.bin of=/dev/null bs=1M iflag=direct
umount /mnt/fast
```

The mount used the default read and write size of 65536 bytes. Table 1 lists the results.

| Share | IOPS setting | Host zone | Write | Read |
|---|---|---|---|---|
| `pve-spike-share` | 600 | `eu-de-1` | 39.8 MB/s | 39.0 MB/s |
| `pve-spike-share` | 600 | `eu-de-2` | 39.7 MB/s | 39.1 MB/s |
| `pve-spike-share-fast` | 3000 | `eu-de-1` | 216 MB/s | 196 MB/s |
| `pve-spike-share-fast` | 3000 | `eu-de-2` | 216 MB/s | 197 MB/s |

*Table 1. Speed of 1 MiB direct writes and reads on each share, from each zone.*

The speed rose with the IOPS setting and was the same from both zones. The round-trip time from the host in `eu-de-2` to the mount target in `eu-de-1` was about 1 ms. Writes of 4 KiB with direct I/O on the 3000 IOPS share ran at 9.1 MB/s, which is 3000 writes in 1.36 seconds. <!-- ev: share-speed -->

## Step 3: Check block volumes for the bare metal servers

Run on your workstation. A block volume attaches to a server through a volume attachment. The profile of a bare metal server lists the protocols that it accepts for volume attachments:

```sh
ibmcloud is bare-metal-server-profile mx3d-metal-16x128 --output json | jq -c '{name,supported_volume_attachment_protocols}'
ibmcloud is bare-metal-server-profile mx3-metal-16x128 --output json | jq -c '{name,supported_volume_attachment_protocols}'
```

Both profiles printed `"supported_volume_attachment_protocols":null`, and the CLI listed no command that attaches a volume to a bare metal server. Neither server profile accepts a block volume, so a file share or the server's own NVMe disks are the storage choices on these servers. <!-- ev: no-block-volumes -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- The shares bill by size and IOPS. Delete the second share and its mount target when you finish.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [About file shares for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-about)
