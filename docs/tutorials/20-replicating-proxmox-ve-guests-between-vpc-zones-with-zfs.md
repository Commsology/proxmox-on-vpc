# Replicate Proxmox VE guests between two VPC zones with ZFS

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Replicate a guest's local ZFS disk to a host in another zone every minute, and move the guest between the hosts online and offline using the replicated disk.

By the end, a guest whose disk is on each host's local ZFS storage has a copy on the other host that is at most one minute old, and moves between the zones in 6 seconds offline or in 13 seconds online.

![ZFS replication of Proxmox VE guests between two zones. Flow: Guest on local ZFS to Replica of the disk (replication job, every minute); Replica of the disk to Proxmox VE host 2 (online or offline move). Numbered items: 1, The guest disk is on local ZFS storage; 2, The replica is at most one minute old; 3, The replication job copies the disk every minute.](../images/20-replicating-proxmox-ve-guests-between-vpc-zones-with-zfs.drawio.svg)

[Download the diagram](../images/20-replicating-proxmox-ve-guests-between-vpc-zones-with-zfs.drawio.svg) to open and edit it in draw.io.

The diagram shows a guest on local ZFS in zone 1 and its replica on the host in zone 2, refreshed every minute. Bold items are what this page creates; grey items are what is already in place.

1. The guest disk is on local ZFS storage
2. The replica is at most one minute old
3. The replication job copies the disk every minute

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Storage replication**: a Proxmox VE job that copies a guest's ZFS disk snapshots to another host on a schedule. The first run sends the whole disk. Later runs send the changes since the last snapshot.
- **Replication job**: one scheduled copy of one guest's disks to one target host.
- **Local storage**: storage that only one host holds. The storage `local-zfs` is a ZFS pool on the host's NVMe disk.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md) and [Stretch Proxmox VE guest networks across two IBM VPC zones](16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md). Replication needs a ZFS storage with the same name on both hosts. The install tutorial's answer file makes `local-zfs` on each host.

## Step 1: Create a guest on local ZFS storage

Run on the first host as `root`. The guest 9402 has its disk and its cloud-init drive on `local-zfs`, and its network on the VXLAN network `vx1`, so that its address stays the same on either host.

```sh
qm create 9402 --name pve-repl-02 --memory 1024 --cores 1 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vx1 --serial0 socket --vga serial0 --agent 0
qm importdisk 9402 /root/debian-13-genericcloud-amd64.qcow2 local-zfs
qm set 9402 --scsi0 local-zfs:vm-9402-disk-0 --boot order=scsi0 --ide2 local-zfs:cloudinit \
  --ciuser debian --sshkeys /root/mig-key.pub --ipconfig0 ip=192.168.88.22/24
qm resize 9402 scsi0 10G
qm start 9402
```

## Step 2: Create the replication job

Run on the first host. The job `9402-0` copies disk 0 of guest 9402 to the second host every minute:

```sh
pvesr create-local-job 9402-0 pve-spike-02 --schedule "*/1"
pvesr status
```

After about a minute, `pvesr status` listed the job as `OK` with a fail count of 0 and a duration of 3.0 seconds. The job log `/var/log/pve/replicate/9402-0` showed `full send ... estimated size is 940M`, and `679M` sent after one second. The Replication page of the Datacenter in the web interface lists the job. The run listed the earlier guest 9401 as well.

![The Replication page of the Proxmox VE Datacenter: jobs for guests 9401 and 9402 with target pve-spike-02 and the schedule */1, and in the task list below a failed start of VM 9402 on pve-spike-02](../images/console/proxmox-replication-jobs.jpg)

*Figure 1. The replication jobs. The red task in the list is the failed start of Step 5.* <!-- ev: repl-job -->

## Step 3: Change data and watch the next run

Run on the first host. Write 200 MB of random data in the guest and note its checksum. The second command lists the next run.

```sh
ssh debian@192.168.88.22 'dd if=/dev/urandom of=/home/debian/data bs=1M count=200; sync; sha256sum /home/debian/data'
tail -8 /var/log/pve/replicate/9402-0
```

The next run printed `incremental sync` with `estimated size is 209M`, finished in 1.9 seconds, and deleted the previous replication snapshot. Only the changed blocks were sent. <!-- ev: repl-incremental -->

## Step 4: Move the guest online

A move of a running guest with a local disk needs the option `--with-local-disks`. Run on the first host. The first command, without the option, was refused:

```sh
qm migrate 9402 pve-spike-02 --online
qm migrate 9402 pve-spike-02 --online --with-local-disks
```

The first command ended with `can't live migrate attached local disks without with-local-disks option`. The second finished in 13 seconds with a downtime of 6 ms. Its storage migration transferred 192 KiB of the disk, because the disk was already on the target, and `471.2 MiB VM-state` of memory. The guest was `running` on the second host with the same boot time and the same checksum. The replication job then listed `pve-spike-01` as its target: the direction reversed. <!-- ev: repl-online -->

## Step 5: Move the guest offline

Run on the second host. Shut the guest down and move it back. The move first ran a replication, `incremental sync ... estimated size is 3.37M`, and then moved the guest in 5.7 seconds in total:

```sh
qm shutdown 9402 --timeout 40
qm migrate 9402 pve-spike-01
```

The guest's configuration moves with the migration, so `qm start 9402` on the second host failed with `Configuration file 'nodes/pve-spike-02/qemu-server/9402.conf' does not exist`. Start the guest on the first host. <!-- ev: repl-offline -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Remove the replication jobs 9401-0 and 9402-0 and the guests when you finish. A replication job keeps a snapshot on the target for each disk.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: storage replication](https://pve.proxmox.com/pve-docs/chapter-pvesr.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
