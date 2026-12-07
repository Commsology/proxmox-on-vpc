# Measured speeds of Proxmox VE on IBM Cloud VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Network, disk, CPU and memory speeds measured in one 2 vCPU guest on Proxmox VE on VPC bare metal, the test conditions and what the numbers do not show.

![Where the speeds of Proxmox VE on VPC bare metal were measured. Flow: Guest VM to Helper VSI (iperf3 across two zones); Guest VM to Proxmox VE host (fio disk test). Numbered items: 1, The host stores the guest disk on ZFS, which has its own cache; 2, The guest ran every test: network, disk, CPU and memory.](../images/03-measured-speeds-of-proxmox-ve-on-vpc-bare-metal.drawio.svg)

[Download the diagram](../images/03-measured-speeds-of-proxmox-ve-on-vpc-bare-metal.drawio.svg) to open and edit it in draw.io.

The diagram shows the path of each measurement: a 2 vCPU guest on the host, a peer VSI in another zone for the network test, and the host disk for the disk test. Bold items are the parts this page describes; grey items are the surrounding context.

1. The host stores the guest disk on ZFS, which has its own cache
2. The guest ran every test: network, disk, CPU and memory

## Terms used in this page

Terms are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **iperf3**: a tool that measures the TCP throughput between two computers.
- **fio**: a tool that measures the speed of reads and writes to a disk.
- **sysbench**: a tool that measures CPU speed and memory speed.
- **IOPS**: input/output operations per second.
- **Direct I/O**: a read or write that bypasses the guest's own file cache.
- **ZFS cache**: the memory that ZFS, the file system of the host's disks, uses to keep recently read data.

## Test conditions

All tests ran inside the guest `pve-test-02` on the host `pve-spike-bm-01`, a `mx3-metal-16x128` bare metal server. <!-- ev: sizing-conditions -->

- The guest had 2 vCPUs and 2 GiB of memory.
- Its disk was a 30 GB QCOW2 file on the host's `local` directory, which sits on ZFS.
- The other guest, `pve-test-01`, was idle.
- Each test ran once.
- The network peer was the helper VSI at `<helper-address>` in zone `eu-de-3`. The guest runs in zone `eu-de-1`, so the traffic crossed zones.

## Measured figures

Table 1 lists the figures from each run.

| Test | Conditions | Result |
|---|---|---|
| Network, 1 stream | `iperf3`, 20 seconds, guest to helper | 3150 Mbit/s sent, 3149 Mbit/s received |
| Network, 4 streams | `iperf3`, 20 seconds, guest to helper | 2999 Mbit/s sent, 2995 Mbit/s received, in total |
| Disk, sequential write, 1 MiB blocks | `fio`, 2 GiB file, direct I/O, queue depth 8, 30 seconds | 389 MiB/s (408 MB/s), 388 IOPS |
| Disk, sequential read, 1 MiB blocks | `fio`, 2 GiB file, direct I/O, queue depth 8, 30 seconds | 1308 MiB/s (1372 MB/s), 1308 IOPS |
| Disk, random write, 4 KiB blocks | `fio`, 2 GiB file, direct I/O, queue depth 32, 30 seconds | 10.8 MiB/s (11.4 MB/s), 2772 IOPS |
| Disk, random read, 4 KiB blocks | `fio`, 2 GiB file, direct I/O, queue depth 32, 30 seconds | 54.5 MiB/s (57.1 MB/s), 13.9k IOPS |
| CPU, 1 thread | `sysbench`, 10 seconds | 3469.82 events per second |
| CPU, 2 threads | `sysbench`, 10 seconds | 6729.06 events per second |
| Memory | `sysbench`, 10 seconds | 4891.19 MiB/s |

Table 1. Speeds measured in the guest `pve-test-02`.

<!-- ev: sizing-network -->
<!-- ev: sizing-disk -->
<!-- ev: sizing-cpu-memory -->

The commands were `fio --name=<test> --filename=/root/fio.dat --size=2G --rw=<write|read|randwrite|randread> --bs=<1M|4k> --iodepth=<8|32> --ioengine=libaio --direct=1 --runtime=30 --time_based --group_reporting`, `iperf3 -c <helper-address> -t 20` with and without `-P 4`, `sysbench cpu --threads=<1|2> --time=10 run` and `sysbench memory --threads=2 --time=10 run`. For the small-block rows the bandwidth divided by the IOPS is about 4 KiB per operation.

## What the numbers do not show

- **The sequential read of 1308 MiB/s is not a measured disk speed.** The guest used direct I/O, which bypasses the guest's own cache. The host's ZFS cache can still answer the read from memory, so the figure can be the speed of that cache. The test did not check which. <!-- ev: sizing-read-cache -->
- **Each test ran once.** The record has no spread between runs, so the figures show one result, not a typical value.
- **The tests used one guest and an idle neighbour.** A busy neighbour guest, or several guests that use the same disk, can give different figures. They were not tested.
- **The network figure is for a path across two zones** with the helper VSI as the peer. The figure for a peer in the same zone, or for the internet, was not measured.
- **The 4-stream total was lower than the single stream.** The test did not look for a reason.
- **The CPU and memory figures show no comparison** with another server, so they do not rank this server.

## Backup speeds

Veeam processing rates for full and incremental backups of `pve-test-01` are in [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](../tutorials/03-backing-up-proxmox-ve-on-vpc-with-veeam.md).

## Next steps

- [Architecture of Proxmox VE on IBM Cloud VPC bare metal](02-architecture-of-proxmox-ve-on-vpc-bare-metal.md)
- [Add more Proxmox VE guests on IBM Cloud VPC bare metal](../tutorials/06-adding-more-proxmox-ve-guests-on-vpc.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
