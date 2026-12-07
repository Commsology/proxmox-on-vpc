# Add a third host and three Ceph monitors to Proxmox VE

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Order a third bare metal server in the second zone, join it to a two-host Proxmox VE cluster, remove the QDevice, and give Ceph three monitors and seven OSDs.

By the end, the cluster has three hosts that hold their own majority of votes, Ceph has three monitors in quorum, and 4 of the 7 OSDs sit on the new host.

![A third host and three Ceph monitors in the cluster. Flow: Proxmox VE host 1 to Proxmox VE host 2 (cluster); Proxmox VE host 2 to Proxmox VE host 3 (cluster); Proxmox VE host 3 to Seven OSDs in total. Numbered items: 1, The new host joins the cluster and adds a monitor and four OSDs; 2, The cluster has seven OSDs.](../images/24-adding-a-third-host-and-three-ceph-monitors.drawio.svg)

[Download the diagram](../images/24-adding-a-third-host-and-three-ceph-monitors.drawio.svg) to open and edit it in draw.io.

The diagram shows three hosts that each hold a monitor, and the seven OSDs of which four are on the new host. Bold items are what this page creates; grey items are what is already in place.

1. The new host joins the cluster and adds a monitor and four OSDs
2. The cluster has seven OSDs

## Terms used in this page

Terms such as VNI and bridge are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). Ceph terms such as monitor, OSD and pool are defined in [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md). This page also uses:

- **QDevice**: a small daemon on a helper VSI that holds one extra cluster vote, so that a two-host cluster has an odd number of votes.
- **Quorum**: the majority of votes the cluster needs to change its configuration and to restart guests.

## Before you begin

- Complete [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md) and [Run Proxmox VE high availability across two VPC zones](23-running-high-availability-across-two-vpc-zones.md). The cluster `pve-spike` has the hosts `pve-spike-01` (eu-de-1) and `pve-spike-02` (eu-de-2) and a QDevice on the helper VSI.
- A third server of the profile `mx3d-metal-16x128`, as the second host. It has four free 7 TB NVMe disks. It bills about 4.3 USD per hour.

## Step 1: Order and install the third host

Order the server in the second zone with the same iPXE answer-file method as [Install Proxmox VE on IBM Cloud VPC bare metal](01-installing-proxmox-ve-on-vpc-bare-metal.md). The server is `pve-spike-bm-03`, with the address 10.250.5.203. After the install, on the new host:

```sh
hostname; pveversion
lsblk -d -o NAME,SIZE,MODEL
```

The host reports `pve-spike-03.lab.local` and Proxmox VE 9.2.2. It lists four disks `nvme0n1` to `nvme3n1` of 7 TB (Micron 7450) and one `nvme4n1` of 447 GB, which holds the system (`rpool`). The disk names move between boots, so find the system disk by its size. <!-- ev: host3-install -->

## Step 2: Join the cluster

Run on the new host, with the key login set up as for the second host in [Build a two-host Proxmox VE cluster](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md). `--link0` names the host's own address:

```sh
pvecm add 10.250.4.200 --use_ssh --link0 10.250.5.203
```

The output ends with `successfully added node 'pve-spike-03' to cluster.` The cluster then has four votes: three hosts and the QDevice. <!-- ev: host3-join -->

## Step 3: Remove the QDevice

With three hosts the cluster has its own majority, so an extra vote only makes the count even. Four votes need three to agree, so the cluster tolerates one failure, as with three votes, but a split into two and two has no majority. Run on the first host:

```sh
pvecm qdevice remove
pvecm status | grep -E "Nodes|Expected votes|Total votes|Quorum"
```

The status shows `Nodes: 3`, `Expected votes: 3`, `Total votes: 3` and `Quorum: 2`. The command printed one error, `Failed to stop corosync-qdevice.service: Unit corosync-qdevice.service not loaded`, because the new host never had the QDevice package. The remove still finished. The daemon `corosync-qnetd` keeps running on the helper VSI and is not needed; a later clean-up removes it. <!-- ev: host3-qdevice -->

## Step 4: Install Ceph and add the third monitor and the OSDs

Run on the new host. Use the same install command as tutorial 21, then create the monitor and one OSD per free disk:

```sh
yes | pveceph install --repository no-subscription --version squid
pveceph mon create --mon-address 10.250.5.203
for d in nvme0n1 nvme1n1 nvme2n1 nvme3n1; do pveceph osd create /dev/$d; done
ceph -s
ceph osd tree
```

Every disk ended with `ceph-volume lvm create successful`. The status shows `mon: 3 daemons, quorum pve-spike-01,pve-spike-02,pve-spike-03` and `osd: 7 osds: 7 up`. The tree lists three OSDs under `pve-spike-02` and four under `pve-spike-03`, 6.98630 each, 48.9 TiB in all. Ceph moved 113 placement groups to the new disks. <!-- ev: host3-ceph -->

![The Ceph page of the Proxmox VE Datacenter: HEALTH_WARN only for too many placement groups, 3 monitors in quorum, 7 OSDs up, 257 placement groups active+clean](../images/console/proxmox-ceph-three-hosts.jpg)

*Figure 1. The Ceph cluster with three monitors and seven OSDs.*

![The IBM Cloud console list of bare metal servers in the VPC: pve-spike-bm-01, pve-spike-bm-02 and pve-spike-bm-03, all running](../images/console/ibm-bare-metal-three-servers.jpg)

*Figure 2. The three bare metal servers.*

## Step 5: Check the cluster

Run on the first host. The failure domain *host* now has two hosts with OSDs, so the pool `rbd-host` can place copies on two hosts. Three copies still need three hosts with OSDs, so set `size 2`:

```sh
ceph osd pool set rbd-host size 2
ceph osd pool set rbd-host min_size 2
ceph pg stat
```

The placement groups were `256 active+clean` and one `active+clean+remapped` within a minute. The remaining warning is `Pool rbd-host has 128 placement groups, should have 32`, which does not affect storage. The pool settings and the effect of the failure of one OSD host are in [Run Ceph with copies on two hosts](25-running-ceph-with-copies-on-two-hosts.md). <!-- ev: host3-pool -->

## Next steps

- [Run Ceph with copies on two hosts](25-running-ceph-with-copies-on-two-hosts.md)
- Clean up: delete the third server, its virtual network interface and its reserved IPs when you finish, and remove its Ceph OSDs and monitor first with `pveceph osd destroy` and `pveceph mon destroy`. It bills by the hour.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
