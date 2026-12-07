# Run LXC containers on Proxmox VE on VPC bare metal

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Create LXC containers on a Proxmox VE host on VPC bare metal, snapshot them, move them between hosts, and put one under high availability on Ceph.

By the end, a container reaches the internet through the host's NAT, a restart move between zones takes about 9 seconds with about 6.6 seconds without ping, and you know that a running container cannot move online.

![LXC containers on Proxmox VE hosts in two zones. Flow: LXC container to Proxmox VE host 2 (restart move); LXC container to Ceph pool (root disk). Numbered items: 1, An LXC container runs on the guest network; 2, A container is under HA on Ceph.](../images/29-running-containers-on-proxmox-ve-on-vpc-bare-metal.drawio.svg)

[Download the diagram](../images/29-running-containers-on-proxmox-ve-on-vpc-bare-metal.drawio.svg) to open and edit it in draw.io.

The diagram shows a container on the guest network, its move between the hosts and the container under high availability on Ceph. Bold items are what this page creates; grey items are what is already in place.

1. An LXC container runs on the guest network
2. A container is under HA on Ceph

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **LXC container**: a Linux environment that shares the kernel of the host instead of running its own, so it starts in about a second and uses less memory than a VM.
- **Unprivileged container**: a container whose root user is mapped to an ordinary user of the host.
- **Restart migration**: a move in which the container stops on one host and starts on the other.

## Before you begin

- Complete [Stretch Proxmox VE guest networks across two VPC zones](16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md). The network `vx1` is a VXLAN network on 192.168.88.0/24 across the hosts, and the guests reach the internet through NAT on host 1.
- The gateway address 192.168.88.1 must exist on the bridge `vx1` of host 1. In the test it was missing, so `ip addr add 192.168.88.1/24 dev vx1` and a `MASQUERADE` rule for 192.168.88.0/24 were added by hand. Neither survives a reboot.

## Step 1: Download a template and create a container

Run on host 1:

```sh
pveam update
pveam download local debian-13-standard_13.6-1_amd64.tar.zst
pct create 9721 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst --hostname pve-ct-01 \
  --unprivileged 1 --memory 512 --swap 0 --cores 1 --rootfs local-zfs:4 \
  --net0 name=eth0,bridge=vx1,ip=192.168.88.81/24,gw=192.168.88.1 --ssh-public-keys /root/mig-key.pub
pct start 9721
```

`pct create` took 2.6 seconds and `pct start` 1.6 seconds. Both printed `WARN: Systemd 257 detected. You may need to enable nesting.` and `Task finished with 1 warning(s)`, so the web interface shows the tasks in yellow. The container still works; add `--features nesting=1` if you want the warning gone. <!-- ev: ct-create -->

## Step 2: Check the network and install a package

```sh
pct exec 9721 -- ip -br addr
pct exec 9721 -- ping -c2 192.168.88.1
pct exec 9721 -- ping -c2 deb.debian.org
pct exec 9721 -- apt-get install -y jq
```

The container had `192.168.88.81/24`, reached the gateway in under 0.1 ms and the internet in about 1.8 ms, and installed `jq` 1.7. <!-- ev: ct-network -->

![The Summary tab of container 9721 pve-ct-01 in the Proxmox VE web interface: running, unprivileged, 512 MiB memory, 4 GiB boot disk, address 192.168.88.81](../images/console/proxmox-container-summary.jpg)

*Figure 1. The container.*

## Step 3: Snapshot

```sh
pct snapshot 9721 snap1
pct rollback 9721 snap1
```

The snapshot took 0.6 seconds and the rollback 1.8 seconds. The marker file written before the snapshot came back. <!-- ev: ct-snapshot -->

## Step 4: Move a container between hosts

Run `pct migrate` on the host that owns the container:

```sh
pct migrate 9721 pve-spike-02
pct migrate 9721 pve-spike-02 --online
pct migrate 9721 pve-spike-02 --restart --target-storage local-zfs
```

The three answers:

- Without an option: `can't migrate running container without --online or --restart`.
- With `--online`: `lxc live migration is currently not implemented`. A running container cannot move without a stop.
- With `--restart`: it worked in 8 to 9 seconds, between all three hosts in both directions. Both hosts have a pool `local-zfs`, so the disk moved as a ZFS stream.

A ping from host 1 every 0.2 seconds lost 32 to 33 probes during each restart move, which is about 6.6 seconds. A VM moves online in 7 to 8 seconds with no gap, as in tutorial 16. <!-- ev: ct-migrate -->

## Step 5: Put a container on Ceph and under HA

Container 9722 has its root disk on `ceph-host`, and `ha-manager add ct:9722` makes it an HA resource:

```sh
pct create 9722 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst --hostname pve-ct-02 \
  --unprivileged 1 --memory 512 --swap 0 --rootfs ceph-host:4 \
  --net0 name=eth0,bridge=vx1,ip=192.168.88.82/24,gw=192.168.88.1
ha-manager add ct:9722
ha-manager migrate ct:9722 pve-spike-02
```

The HA moves took 41 seconds to host 2, 23 seconds to host 3 and 32 seconds back to host 1, with ping gaps of 16.4, 11.4 and 16.4 seconds. They are slower than the restart move of a local container because the HA manager stops the container, waits for the scheduler and starts it again. The disk did not move.

`pct migrate 9722 --restart` on an HA container does not run a restart move: it prints `Requesting HA migration for CT 9722 to node pve-spike-02` and hands the move to the HA manager. <!-- ev: ct-ha -->

## Clean-up

Remove the HA resource first: `ha-manager remove ct:9722`. Then run `pct destroy 9722` and `pct destroy 9721`.

## Next steps

- [Run Proxmox VE high availability across two VPC zones](23-running-high-availability-across-two-vpc-zones.md)
- [Use snapshots, templates and clones on Proxmox VE](28-using-snapshots-templates-and-clones-on-proxmox-ve.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: containers](https://pve.proxmox.com/pve-docs/chapter-pct.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [Proxmox VE administration guide: high availability](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
