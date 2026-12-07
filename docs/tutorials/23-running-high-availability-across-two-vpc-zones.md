# Run Proxmox VE high availability across two VPC zones

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Make guests high-availability resources on a two-host Proxmox VE cluster in two zones, power off a host with two votes and with three, and see what restarts.

By the end, you know why a two-host cluster does not recover its guests, how a third vote on a small VSI fixes that, and which data and which guests the recovery loses.

![High availability with two and three votes across two zones. Flow: Proxmox VE host 1 to Proxmox VE host 2 (two votes); Helper VSI to Proxmox VE host 2 (third vote). Numbered items: 1, Guests are HA resources; 2, The second host is powered off in the test; 3, The QDevice adds the third vote.](../images/23-running-high-availability-across-two-vpc-zones.drawio.svg)

[Download the diagram](../images/23-running-high-availability-across-two-vpc-zones.drawio.svg) to open and edit it in draw.io.

The diagram shows two hosts and a QDevice on the helper VSI that gives the cluster a third vote. Bold items are what this page creates; grey items are what is already in place.

1. Guests are HA resources
2. The second host is powered off in the test
3. The QDevice adds the third vote

## Terms used in this page

Terms such as VNI and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **High availability (HA)**: the Proxmox VE service that restarts a guest on another host when its host fails. A guest under this service is an **HA resource**.
- **Quorum**: the number of votes that a part of the cluster needs before it may change anything. Two hosts have two votes, so the quorum is 2.
- **QDevice**: a small outside service that adds one vote to the cluster. This page runs it on the helper VSI with the package `corosync-qnetd`.
- **Fencing**: making sure that a failed host no longer runs its guests before the guests start elsewhere. A host that is cut off from the quorum is fenced by its watchdog, and the other hosts wait for that.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md), [Stretch Proxmox VE guest networks across two IBM VPC zones](16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md), [Replicate Proxmox VE guests between two VPC zones with ZFS](20-replicating-proxmox-ve-guests-between-vpc-zones-with-zfs.md) and [Run Ceph on the NVMe disks of Proxmox VE hosts on VPC](21-running-ceph-on-proxmox-ve-hosts-on-vpc-bare-metal.md). The test uses three guests: VM 9302 on the shared storage, VM 9402 on replicated ZFS storage and VM 9501 on Ceph.
- `<helper-address>` is the address of the helper VSI from part 1 of the install; it runs the QDevice service.
- The test powers off the second host with the IBM Cloud CLI. Guests that are not HA resources and run on the first host keep running. Do not run the test on a cluster whose guests matter.

## Step 1: Make the guests HA resources

Run on the first host as `root`. The guests must run on the host that the test powers off, so move `9402` and `9501` to the second host first, as in the earlier tutorials. Then add the resources from the second host:

```sh
qm migrate 9402 pve-spike-02 --online --with-local-disks
qm migrate 9501 pve-spike-02 --online
for id in 9302 9402 9501; do ha-manager add vm:$id --state started --max_restart 1 --max_relocate 1; done
ha-manager status
```

The status listed `quorum OK`, `fencing armed (CRM watchdog active)`, the services `vm:9302`, `vm:9402` and `vm:9501` as `started` on `pve-spike-02`, and the first host as `idle, watchdog standby`. A host with no HA resource keeps its watchdog off, so it cannot reset itself when it loses the quorum. <!-- ev: ha-add -->

## Step 2: Power off the second host with two votes

Run on your workstation. The second command reads the first host's view:

```sh
ibmcloud is bare-metal-server-stop "$BM2_ID" --type hard -f
ssh root@10.250.4.200 'pvecm status | grep -E "Nodes|Quorate|Activity"; ha-manager status'
```

Thirty-four seconds after the stop, the first host reported `Nodes: 1`, `Quorate: No` and `Quorum: 2 Activity blocked`, and `ha-manager` reported `No quorum on node 'pve-spike-01'!`. The three services stayed `started` on the powered-off host for the whole 5 minutes and 21 seconds of the observation, and nothing restarted. The guests on the first host that are not HA resources kept running. When the second host was started again, the cluster was quorate within a few seconds and the HA resources came back on it. <!-- ev: ha-two-votes -->

## Step 3: Add a third vote

Run on the helper VSI. The package `corosync-qnetd` is the outside voter. The hosts reach it on TCP port 5403, and the setup logs in over SSH, so the helper's security group needs both ports from the hosts' security group, and the helper needs the hosts' root keys in `/root/.ssh/authorized_keys`.

```sh
sudo apt-get install -y corosync-qnetd
```

Run on your workstation to open the ports:

```sh
for p in 5403 22; do
  ibmcloud is security-group-rule-add "$SG_HELPER" inbound tcp --remote "$SG_HOST" --port-min $p --port-max $p
done
```

Run on both hosts to install the QDevice package. The first attempt of the setup without it ended with `corosync-qdevice-net-certutil: command not found`:

```sh
apt-get install -y corosync-qdevice
```

Run on the first host. The helper's SSH host key must be in the host's known hosts first, because the first attempt ended with `Host key verification failed.`

```sh
ssh-keyscan -t ed25519,rsa <helper-address> >> /root/.ssh/known_hosts
pvecm qdevice setup <helper-address>
pvecm status | grep -E "Nodes|Quorate|Expected|Total votes|Flags"
```

The status showed `Expected votes: 3`, `Total votes: 3` and the flags `Quorate Qdevice`. A part of the cluster now needs 2 of 3 votes. <!-- ev: ha-qdevice -->

## Step 4: Power off the second host with three votes

Run the same stop command and the same two reads as in Step 2. Before it, write a marker line into the guest 9402, wait for a replication run, and write a second line a second before the stop:

```sh
ssh debian@192.168.88.22 'echo marker-A-$(date +%s) | sudo tee /home/debian/marker; sync'
ssh debian@192.168.88.22 'echo marker-B-$(date +%s) | sudo tee -a /home/debian/marker; sync'
```

After the host was stopped, 32 seconds later the first host reported `Nodes: 1`, `Quorate: Yes`, `Total votes: 2` and the flags `Quorate Qdevice`. At 1 minute 36 seconds the three services were in the state `fence`. At 2 minutes 40 seconds the services `vm:9302` and `vm:9402` were running on the first host, and the guest 9402 had booted 2 minutes 24 seconds after the stop. The Datacenter's HA page shows the services on `pve-spike-01`, with the Ceph guest after the second host returned.

![The HA page of the Proxmox VE Datacenter: quorum OK, fencing armed, master pve-spike-01, and the resources vm:9302, vm:9402 and vm:9501 started on pve-spike-01; failed starts of VM 9501 in the task list below](../images/console/proxmox-ha-resources-after-failover.jpg)

*Figure 1. The HA resources after the failover. The red tasks are the failed starts of the Ceph guest.* <!-- ev: ha-three-votes -->

## Step 5: Check what the recovery lost

Run on the first host:

```sh
ssh debian@192.168.88.22 'cat /home/debian/marker; uptime -s'
```

The file held `marker-A` only. The line `marker-B`, written about a second before the stop, was missing, because the guest restarted from the copy that the last replication run made. The replication job showed `Connection timed out` to the powered-off host and a growing fail count until the host returned. <!-- ev: ha-data-loss -->

The guest 9501 on Ceph did not start. Its OSDs ran on the powered-off host, and the first host had one of the two Ceph monitors, so Ceph had no quorum and `ceph -s` did not answer. HA tried and reported the errors `rbd create 'vm-9501-c...` at 10:43:20 and 10:49:30, and the service stayed `starting`. It started at 10:56:07, 22 seconds after the second host was back. <!-- ev: ha-ceph -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- Remove the HA resources with `ha-manager remove vm:<id>` and the QDevice with `pvecm qdevice remove` when you finish, and delete the two security group rules and the added keys on the helper.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
