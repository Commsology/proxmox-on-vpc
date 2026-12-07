# Remove a host from a Proxmox VE cluster and join it again

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Remove the third host of a Proxmox VE cluster with Ceph, see why Proxmox VE refuses to join it again, separate it, and join it again with its Ceph disks.

By the end, the host has left and rejoined the cluster, the cluster has three votes again, and Ceph has three monitors and seven OSDs.

![Removing a Proxmox VE host and joining it again. Flow: Move Ceph data off, to Power off the host; Power off the host to Separate the host (join); Separate the host to Create the monitor. Numbered items: 1, Ceph data leaves the host and its OSDs and monitor are destroyed; 2, The host is powered off and the node deleted; 3, The host is separated from the old cluster and joins again; 4, The monitor and the OSDs are created again.](../images/26-removing-a-host-from-a-proxmox-ve-cluster-and-joining-it-again.drawio.svg)

[Download the diagram](../images/26-removing-a-host-from-a-proxmox-ve-cluster-and-joining-it-again.drawio.svg) to open and edit it in draw.io.

The diagram shows the order of the removal: Ceph data off the host, the monitor and OSDs destroyed, the node deleted, then separate and join again. Bold items are what this page creates; grey items are what is already in place.

1. Ceph data leaves the host and its OSDs and monitor are destroyed
2. The host is powered off and the node deleted
3. The host is separated from the old cluster and joins again
4. The monitor and the OSDs are created again

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). Ceph terms are defined in [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md). This page also uses:

- **Cluster configuration**: the files `corosync.conf` and `/etc/corosync/*` that make a host a member of a cluster, and the shared file system `/etc/pve` that holds the guests' and the other hosts' records.
- **Local mode**: a start of the cluster file system `pmxcfs` that ignores the cluster, so that you can change `/etc/pve` on one host.

## Before you begin

- Complete [Add a third host and three Ceph monitors](24-adding-a-third-host-and-three-ceph-monitors.md). The cluster `pve-spike` has `pve-spike-01`, `pve-spike-02` and `pve-spike-03`, with OSDs on hosts 2 and 3.
- The host you remove must have no guests of its own and no HA resources. Here, host 3 had the HA guest 9501, which `ha-manager migrate vm:9501 pve-spike-01` moved to host 1 within a minute. The guest's disk is on Ceph, so no data moved.
- The cluster has only two hosts while host 3 is away, and both must run: the quorum is 2 of 2.

## Step 1: Move the Ceph data off the host

Run on host 1. Mark each OSD of host 3 `out`, so that Ceph moves its data to other disks:

```sh
for i in 3 4 5 6; do ceph osd out $i; done
ceph pg stat
```

Within 20 seconds the status settled at `129 active+clean+remapped, 128 active+clean`. The 129 groups belong to the pool `rbd-host`, whose two copies must be on different hosts. With only host 2 left, the second copy has no other host to go to, so those groups kept their copy on host 3 and stayed `remapped`. The pool `rbd-osd` spreads its copies by disk, so its groups moved to host 2's three disks. <!-- ev: osd-out -->

## Step 2: Destroy the OSDs and the monitor of the host

Run on host 3. `--cleanup` wipes the disk, so the disk is free for a new OSD:

```sh
for i in 3 4 5 6; do systemctl stop ceph-osd@$i; pveceph osd destroy $i --cleanup; done
pveceph mon destroy pve-spike-03
```

Each disk ended with `Labels on physical volume ... successfully wiped`. Ceph then showed `mon: 2 daemons, quorum pve-spike-01,pve-spike-02` and `osd: 3 osds`. The `rbd-host` pool had 80 groups `active+undersized+degraded`, which means one copy and still usable with `min_size 1`. The copies on host 3 are gone, so this step reduces the pool to one copy until the host returns. <!-- ev: destroy -->

## Step 3: Power off the host and delete the node

Run `poweroff` on host 3, then run on host 1:

```sh
pvecm nodes
pvecm delnode pve-spike-03
pvecm status | grep -E "Nodes|Expected votes|Total votes|Quorum"
rm -r /etc/pve/nodes/pve-spike-03
```

`pvecm delnode` printed `Killing node 3` and `Could not kill node (error = CS_ERR_NOT_EXIST)`, because the node was already off, and it still removed the node. The status shows `Nodes: 2`, `Expected votes: 2`, `Total votes: 2` and `Quorum: 2`. The directory `/etc/pve/nodes/pve-spike-03` stayed on host 1 until `rm -r` removed it. <!-- ev: delnode -->

The IBM Cloud console and the CLI reported the server as `running` while its operating system shut down and `stopped` about 6 minutes later. Wait for `stopped` before you start it again with `ibmcloud is bare-metal-server-start`.

## Step 4: Try to join without cleaning the host

Start the host and run on host 3:

```sh
pvecm status
pvecm add 10.250.4.200 --use_ssh --link0 10.250.5.203
```

The host still believed it was in the old cluster: `Nodes: 1`, `Quorate: No`, `Expected votes: 3`. The join failed with three reasons:

```text
* cluster config '/etc/pve/corosync.conf' already exists
* this host already contains virtual guests
* corosync is already running, is this node already in a cluster?!
Check if node may join a cluster failed!
```

The host held no guests. The second message refers to the records of the other hosts' guests in `/etc/pve/nodes`. <!-- ev: join-refused -->

## Step 5: Separate the host and join again

Run on host 3 only. Check `hostname` first: these commands delete the cluster configuration.

```sh
systemctl stop pve-cluster corosync
pmxcfs -l
rm /etc/pve/corosync.conf
rm -r /etc/corosync/*
killall pmxcfs
systemctl start pve-cluster
rm -r /etc/pve/nodes/pve-spike-01 /etc/pve/nodes/pve-spike-02
pvecm add 10.250.4.200 --use_ssh --link0 10.250.5.203
```

`pmxcfs -l` printed `forcing local mode (although corosync.conf exists)`. After the clean-up, `pvecm status` said `Corosync config '/etc/pve/corosync.conf' does not exist`, so the host was standalone. The join then ended with `successfully added node 'pve-spike-03' to cluster.` and the status showed `Nodes: 3`, `Expected votes: 3`, `Quorum: 2` and `Quorate: Yes`. <!-- ev: separate-join -->

![The Cluster page of the Proxmox VE Datacenter: cluster pve-spike with 3 nodes, pve-spike-01, pve-spike-02 and pve-spike-03 with one vote each; the task list shows the creation of the Ceph monitor and the four OSDs on pve-spike-03](../images/console/proxmox-cluster-host-rejoined.jpg)

*Figure 1. The cluster after the host joined again and Ceph was rebuilt on it.*

## Step 6: Create the monitor and the OSDs again

Run on host 3. The disk names change between boots: on this boot the system disk was `nvme3n1` and the 7 TB disks were `nvme0n1`, `nvme1n1`, `nvme2n1` and `nvme4n1`. List the disks by size, as the loop does:

```sh
pveceph mon create --mon-address 10.250.5.203
for d in $(lsblk -dn -o NAME,SIZE | awk '$2 ~ /^7/ {print $1}'); do pveceph osd create /dev/$d; done
ceph pg stat
```

Every disk ended with `ceph-volume lvm create successful`. Ceph showed `mon: 3 daemons` and `osd: 7 osds: 7 up`, and one minute later `256 active+clean, 1 active+clean+remapped`. The pools, their settings and the storage entries came back with the cluster configuration. <!-- ev: ceph-again -->

## Next steps

- [Restart Ceph guests after a Proxmox VE host fails](25-running-ceph-with-copies-on-two-hosts.md)
- Move the HA guest back to host 3 if you want the earlier layout: `ha-manager migrate vm:9501 pve-spike-03`.
- Clean up: if you do not need the third host, delete the server, its virtual network interface and its reserved IPs after Step 3, because it bills by the hour.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
