# Run Ceph on the NVMe disks of Proxmox VE hosts on VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Install Ceph on a two-host Proxmox VE cluster on VPC bare metal, put the OSDs on the host with spare disks, and use the pool as VM storage from both zones.

By the end, a Ceph pool on three 7 TB NVMe disks of one host holds a guest's disk, and the guest moves between the zones online in 7 to 8 seconds. All copies of the data are on one host, so the pool does not protect against the loss of that host.

![Ceph on the NVMe disks of a two-host Proxmox VE cluster. Flow: Three OSDs to Ceph pool; Guest on the pool to Ceph pool (RBD); Proxmox VE host 1 to Proxmox VE host 2 (monitors). Numbered items: 1, The OSDs sit on the host with spare disks; 2, The pool holds all copies on one host; 3, The second host has a monitor and uses the pool; 4, A guest uses the pool and moves between zones.](../images/21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.drawio.svg)

[Download the diagram](../images/21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.drawio.svg) to open and edit it in draw.io.

The diagram shows monitors on both hosts, the OSDs on the host with spare disks and the pool that holds the guest disk. Bold items are what this page creates; grey items are what is already in place.

1. The OSDs sit on the host with spare disks
2. The pool holds all copies on one host
3. The second host has a monitor and uses the pool
4. A guest uses the pool and moves between zones

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Ceph**: a storage system that keeps copies of data on several disks of several hosts and presents them as block devices to guests.
- **Monitor**: a Ceph daemon that keeps the map of the cluster. The monitors need a majority to run.
- **OSD**: object storage daemon. One OSD manages one disk.
- **Pool**: a set of Ceph data with one rule for where its copies go. `size` is the number of copies and `min_size` is the number that must be present for the data to be usable.
- **Failure domain**: the unit that holds at most one copy of the data. With the failure domain *host*, each copy is on another host. With *osd*, each copy is on another disk.
- **RBD**: the Ceph block device that Proxmox VE uses for guest disks.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md). The first host `pve-spike-01` has one NVMe disk of 447 GB, which holds its system. The second host `pve-spike-02` has the disk `nvme0n1` for its system and the free disks `nvme1n1`, `nvme2n1` and `nvme3n1` of 7 TB each. Ceph storage needs a free disk on each host that holds copies, so the first host cannot hold any.

## Step 1: Install Ceph on both hosts

Run on both hosts as `root`. The command asks for confirmation, so `yes` answers it. The first attempt without `yes` ended with `Abort.` and `apt failed during ceph installation (256)`.

```sh
yes | pveceph install --repository no-subscription --version squid
```

The output ends with `installed Ceph 19.2 Squid successfully!` on both hosts. The Ceph page of the web interface later showed the version 19.2.7.

## Step 2: Create the Ceph cluster and the monitors

Run the first command on the first host and the second on both hosts. The public network is the range that holds both hosts' addresses. The hosts have several addresses in that range, so `pveceph mon create` asks for the address to use. The first attempt without it ended with `use 'mon-address' to specify one of them.`

```sh
pveceph init --network 10.250.0.0/16
pveceph mon create --mon-address 10.250.4.200      # on the first host
pveceph mon create --mon-address 10.250.5.200      # on the second host
ceph -s
```

The status shows `health: HEALTH_OK` and `mon: 2 daemons, quorum pve-spike-01,pve-spike-02`. Two monitors need both to run, so one failing host stops the Ceph cluster. <!-- ev: ceph-mon -->

## Step 3: Create the OSDs

Run on the second host. One OSD per free disk:

```sh
for d in nvme1n1 nvme2n1 nvme3n1; do pveceph osd create /dev/$d; done
ceph osd tree
```

The tree lists `osd.0`, `osd.1` and `osd.2` as `up` under `host pve-spike-02`, with a weight of 6.98630 each. <!-- ev: ceph-osd -->

## Step 4: Create a pool and see the failure domain

Run on the second host. A pool with three copies and the default failure domain *host* needs three hosts with OSDs. The pool `rbd-host` was created with `size 3` and `min_size 2`, and all its 129 placement groups stayed `undersized+peered` and inactive, because only one host has OSDs. A second rule with the failure domain *osd* places the three copies on three disks. The pool `rbd-osd` uses it:

```sh
pveceph pool create rbd-host --size 3 --min_size 2 --add_storages 0
ceph osd crush rule create-replicated rep_osd default osd
pveceph pool create rbd-osd --size 3 --min_size 2 --crush_rule rep_osd --add_storages 1
ceph pg stat
```

The last command printed `128 active+clean, 129 undersized+peered`. The Ceph page of the web interface shows the status `HEALTH_WARN`, the three OSDs, the two monitors and the placement groups, and the reasons `Reduced data availability: 129 pgs inactive` and `Degraded data redundancy: 129 pgs undersized`.

![The Ceph page of the Proxmox VE Datacenter: status HEALTH_WARN, 3 OSDs up, 128 placement groups active+clean and 129 undersized+peered, monitors on pve-spike-01 and pve-spike-02, Ceph version 19.2.7](../images/console/proxmox-ceph-health-warn.jpg)

*Figure 1. The Ceph cluster with the two pools.* <!-- ev: ceph-pool -->

## Step 5: Measure the pool from both zones

Run `rbd bench` on the second host, which has the OSDs, and on the first host, which has none. Create an image first:

```sh
rbd create rbd-osd/bench1 --size 2G
rbd bench rbd-osd/bench1 --io-type write --io-size 4M --io-total 1G --io-pattern seq
rbd bench rbd-osd/bench1 --io-type write --io-size 4K --io-total 64M --io-pattern rand
```

Writes of 4 MiB ran at 1.8 GiB/s on the second host and 1.7 GiB/s on the first host, in the other zone. Random writes of 4 KiB ran at 34,566 operations per second (135 MiB/s) on the first host. <!-- ev: ceph-speed -->

## Step 6: Run a guest from the pool and move it

Run on the first host. The guest 9501 has its disk and its cloud-init drive on `rbd-osd`:

```sh
qm create 9501 --name pve-ceph-01 --memory 1024 --cores 1 --ostype l26 --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vx1 --serial0 socket --vga serial0 --agent 0
qm importdisk 9501 /root/debian-13-genericcloud-amd64.qcow2 rbd-osd
qm set 9501 --scsi0 rbd-osd:vm-9501-disk-0 --boot order=scsi0 --ide2 rbd-osd:cloudinit \
  --ciuser debian --sshkeys /root/mig-key.pub --ipconfig0 ip=192.168.88.31/24
qm resize 9501 scsi0 10G
qm start 9501
qm migrate 9501 pve-spike-02 --online
```

The import of the 3 GiB image into the pool took 2.2 seconds. The move to the second host finished in 8 seconds with a downtime of 49 ms, and the move back in 7 seconds with a downtime of 6 ms. The move needed no storage migration, because both hosts reach the pool. <!-- ev: ceph-guest -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- To hold copies on two hosts, the first host would need free disks, and Ceph needs three monitors for a safe majority. The pools, the OSDs and the monitors bill with the servers; delete the pools before the OSDs.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
