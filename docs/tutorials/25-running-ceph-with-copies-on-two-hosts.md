# Restart Ceph guests after a Proxmox VE host fails

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Store a high-availability guest on a Ceph pool that keeps two copies on two hosts, power off one host, and set what keeps the data available.

By the end, a Ceph guest restarts on another host about 3 minutes after its host is powered off, and you know three settings that decide whether it does.

![A Ceph guest that restarts on another host. Flow: Proxmox VE host 1 to Pool with two copies (copy 1); Proxmox VE host 3 to Pool with two copies (copy 2); HA guest to Pool with two copies (disk). Numbered items: 1, The pool keeps two copies on two hosts; 2, One host is powered off; 3, The HA guest restarts on another host after about 3 minutes.](../images/25-running-ceph-with-copies-on-two-hosts.drawio.svg)

[Download the diagram](../images/25-running-ceph-with-copies-on-two-hosts.drawio.svg) to open and edit it in draw.io.

The diagram shows a guest on a Ceph pool with copies on two hosts, and the host that is powered off. Bold items are what this page creates; grey items are what is already in place.

1. The pool keeps two copies on two hosts
2. One host is powered off
3. The HA guest restarts on another host after about 3 minutes

## Terms used in this page

Ceph terms such as OSD, pool, `size`, `min_size` and failure domain are defined in [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md). This page also uses:

- **Placement group (PG)**: the unit Ceph uses to place data. Each PG lives on as many OSDs as the pool's `size`. A PG with fewer than `min_size` copies stops serving reads and writes.
- **Fencing**: the wait of the cluster before it restarts a guest from a host it can no longer reach, to be sure that host has stopped it.

## Before you begin

- Complete [Add a third host and three Ceph monitors](24-adding-a-third-host-and-three-ceph-monitors.md). Hosts 2 and 3 are in eu-de-2 and hold the OSDs (3 and 4). Host 1 holds none.
- Complete [Run Proxmox VE high availability across two VPC zones](23-running-high-availability-across-two-vpc-zones.md). The guest 9501 is a high-availability resource.
- Two pools exist: `rbd-host` (failure domain *host*, storage `ceph-host`) and `rbd-osd` (failure domain *osd*, `size 3`, `min_size 2`).

## Step 1: Measure the pool from the host without OSDs

Run on host 1. The pool `rbd-host` has `size 2`, so each write goes to one OSD on host 2 and one on host 3:

```sh
rbd create rbd-host/bench2 --size 2G
rbd bench rbd-host/bench2 --io-type write --io-size 4M --io-total 1G --io-pattern seq
rbd bench rbd-host/bench2 --io-type write --io-size 4K --io-total 64M --io-pattern rand
```

Writes of 4 MiB ran at 1.9 GiB/s. Random writes of 4 KiB ran at 65,276 operations per second (255 MiB/s), compared with 34,566 for the pool with three copies on one host in tutorial 21. Moving the 10 GB disk of guest 9501 to the pool with `qm disk move 9501 scsi0 ceph-host` took 5 seconds. <!-- ev: two-host-speed -->

## Step 2: Make the monitors notice a failed host

Power off host 3 (`ibmcloud is bare-metal-server-stop <id> --type hard`) and watch `ceph osd tree`. With only host 2 left holding OSDs, Ceph did not mark the 4 OSDs of host 3 as down for several minutes, and 59 placement groups stayed in `peering` with slow operations.

The cause is that the monitors mark an OSD down only after reports from OSDs on at least two different hosts (`mon_osd_min_down_reporters` is 2, counted per host). With one host left, no second reporter exists. Allow one reporter:

```sh
ceph config set mon mon_osd_min_down_reporters 1
```

After the change the OSDs of the stopped host showed as `down` within 5 seconds. <!-- ev: reporters -->

## Step 3: Set `min_size` for the loss of one host

Run on host 1, with host 3 still off. The pool `rbd-host` has two copies. With `min_size 2`, one lost host leaves one copy, which is fewer than the minimum, so the PGs stop serving I/O. A guest on that pool, writing one synchronised line per second, stopped for 42 seconds while `min_size` was 2. With `min_size 1` it kept writing, with a lag of 1 second:

```sh
ceph osd pool set rbd-host min_size 1
```

`min_size 1` lets Ceph accept writes with a single copy, so a second failure before recovery loses data. Three copies with `min_size 2` need three OSD hosts, as a pool of three copies on two hosts cannot spread its copies. Start host 3 again: Ceph returned to `256 active+clean` and one `active+clean+remapped` in about 25 seconds. <!-- ev: min-size -->

## Step 4: Keep every drive of a guest on a pool that survives one host

Power off host 2 while the high-availability guest 9501 runs on it. The disk of 9501 is on `ceph-host`. Its cloud-init drive was on `rbd-osd`, whose three copies sit on three disks and can include all of host 2's disks.

The guest did not restart. The cluster marked the guest for fencing about 90 seconds after the power-off and then tried the start on host 3, but the start stayed in `starting` for more than 9 minutes: 44 PGs of `rbd-osd` were inactive, because the pool places its three copies on any three of the seven disks, so some PGs had two of their copies on host 2's disks and had fewer copies than `min_size` 2. The start finished only after host 2 was started again.

Move the cloud-init drive to the pool that spreads copies by host, run on host 3:

```sh
qm set 9501 --delete ide2
qm set 9501 --ide2 ceph-host:cloudinit
ha-manager migrate vm:9501 pve-spike-02
```

Power off host 2 again. The cluster fenced the host, the guest started on host 3 and `ha-manager status` showed `vm:9501 (pve-spike-03, started)` after 3 minutes and 9 seconds. Ceph stayed `HEALTH_WARN` with `Degraded data redundancy` until host 2 came back. <!-- ev: ha-ceph -->

![The HA page of the Proxmox VE Datacenter after the failover: quorum OK, vm:9501 started on pve-spike-03, three hosts reporting; the task list shows the start of VM 9501 on pve-spike-03 at 14:03:49 after the shutdown of pve-spike-02 at 14:01:29](../images/console/proxmox-ha-ceph-after-failover.jpg)

*Figure 1. The Ceph guest after the restart on host 3.*

## Clean-up

Start host 2 again if it is off, and wait for `256 active+clean`. The settings `mon_osd_min_down_reporters 1` and `min_size 1` stay until you remove the pools; set them back with `ceph config rm mon mon_osd_min_down_reporters` and `ceph osd pool set rbd-host min_size 2` if you keep the cluster.

## Next steps

- [Run Proxmox VE high availability across two VPC zones](23-running-high-availability-across-two-vpc-zones.md)
- For three copies that survive the loss of a host, a third host with OSDs is needed in a third zone or in the same zone as the others; then use `size 3`, `min_size 2` and the failure domain *host*.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
