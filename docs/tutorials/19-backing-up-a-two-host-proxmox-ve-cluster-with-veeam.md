# Back up a two-host Proxmox VE cluster with Veeam

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Back up guests on both hosts of a Proxmox VE cluster with Veeam Backup & Replication 13.1, move a guest to the other host, and restore a guest.

By the end, you know what the Veeam console shows for a two-host cluster, that each host needs its own worker, that the job backed up guests on both hosts, that a guest that moved hosts was no longer found by the job, and that a restore returned the guest's data unchanged.

![A Veeam backup of a two-host Proxmox VE cluster. Flow: Veeam server to Proxmox VE host 2 (rescan); Worker on host 2 to Repository (backup data); Worker on host 2 to Guest that moved (HotAdd). Numbered items: 1, The second host is registered in Veeam; 2, A worker is deployed on the second host; 3, A guest that moved is backed up from its new host.](../images/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.drawio.svg)

[Download the diagram](../images/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.drawio.svg) to open and edit it in draw.io.

The diagram shows the Veeam server and repository, the second host with its worker, and a guest that moved to that host. Bold items are what this page creates; grey items are what is already in place.

1. The second host is registered in Veeam
2. A worker is deployed on the second host
3. A guest that moved is backed up from its new host

## Terms used in this page

Terms such as worker, repository, restore point and HotAdd are defined in [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md) and [Restore a Proxmox VE VM with Veeam on IBM Cloud VPC](04-restoring-a-proxmox-ve-vm-with-veeam.md). This page also uses:

- **Cluster node**: one Proxmox VE host that belongs to a cluster. The cluster `pve-spike` has two nodes, `pve-spike-01` and `pve-spike-02`.
- **Live migration**: moving a running guest to another node with `qm migrate --online`. The guest keeps running during the move.
- **Rescan**: the Veeam console action that reads the VM list of a registered Proxmox VE server again.
- **Console clock**: the clock of the Veeam server, shown in the Veeam console. It was six hours behind UTC, so 3:37 AM on the console clock is 09:37 UTC.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md). It leaves the cluster `pve-spike` with `pve-spike-01` at `10.250.4.200` in `eu-de-1` and `pve-spike-02` at `10.250.5.200` in `eu-de-2`, and the shared storage `pve-share`.
- Complete [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md), Steps 1 and 2. They register `10.250.4.200` in Veeam and create the worker `pve-spike-worker` on that host.
- Two guests, as in [Stretch Proxmox VE guest networks across two IBM VPC zones](16-stretching-proxmox-ve-guest-networks-across-vpc-zones.md) and the replication test: VM 9302 `pve-vx-02`, with its disk on `pve-share`, and VM 9401 `pve-repl-01`, with its disk on the host's `local-zfs` storage and storage replication to the other node. Both have a 10 GB disk and an address on `192.168.88.0/24`.
- Veeam 13.1.2.57 has no PowerShell cmdlets and no REST endpoints for Proxmox, so every Veeam step on this page is done in the Veeam console.

The steps use these values. Replace them with your own.

| Value | Example |
|---|---|
| Hosts | `10.250.4.200` (`pve-spike-01`), `10.250.5.200` (`pve-spike-02`) |
| Guests | VM 9302 `pve-vx-02`, VM 9401 `pve-repl-01` |
| Job and repository | `pve-cluster-job`, `<veeam-repository>` |
| Worker network on host 2 | `10.250.5.211`, host address `10.250.5.212`, VLAN 100 |
- Placeholders used on this page: `<veeam-repository>` is the name of a Veeam backup repository.

## Step 1: Put test data in both guests

Run on your workstation. Both guests ran on `pve-spike-01`, so the command reaches each guest through that host with `ssh -J`. It writes a 300 MB random file `rand.bin` and a small `marker.txt` into `/data` of each guest, and record their SHA-256 hashes in `SHA256SUMS`. The hashes let a restored guest be compared with the original. <!-- ev: testdata -->

```sh
ssh -J root@10.250.4.200 debian@192.168.88.12 'sudo mkdir -p /data; cd /data; sudo dd if=/dev/urandom of=rand.bin bs=1M count=300 status=none; echo "marker written before first backup on $(hostname) at $(date -u +%FT%TZ)" | sudo tee marker.txt; sudo sh -c "sha256sum rand.bin marker.txt > SHA256SUMS"; cat SHA256SUMS'
```

For `pve-vx-02`, the output shows the marker line and these hashes:

```
marker written before first backup on pve-vx-02 at 2026-11-20T09:16:23Z
2755427a98d46ae6100ac9669bb8ae87a242eea667eddd8cfa18281587137136  rand.bin
6271bfa9a9d6a8c561efde793e44d2be6b4573acf636690c073c64f13a4a51aa  marker.txt
```

Run the same command with `192.168.88.21` for `pve-repl-01`.

## Step 2: Register the second host in Veeam

In the Veeam console, open Backup Infrastructure, select Managed Servers, then Proxmox VE, and click Add Server. The wizard asks for the "DNS name or IP address of Proxmox VE standalone host or cluster node". <!-- ev: register-host2 -->

1. On the Name page, type `10.250.5.200` and click Next.
2. On the Credentials page, select the saved credential `root (pve-spike root)`, the one that registered `10.250.4.200`, and click Next.
3. Veeam shows the SSH key fingerprint that it obtained from `10.250.5.200` and asks "Do you trust this server?". The fingerprint, shown on screen, equals the output of `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the second host. Click Yes.

![The SSH key fingerprint prompt for 10.250.5.200 with Yes and No buttons](../images/veeam/veeam-cluster-host2-registered-fingerprint.png)

Figure 1. The fingerprint prompt for the second host.

The first try was refused. The wizard stayed on the Credentials page and showed the error `Permission denied (password).` The root password of the second host differed from the saved credential, and the second host was not registered. After the root password of the second host was set to the value of the first host, the same steps succeeded. <!-- ev: register-refused -->

![The Credentials page of the New Proxmox VE Server wizard with the error Permission denied (password)](../images/veeam/veeam-cluster-host2-permission-denied.png)

Figure 2. The error of the first try.

The Apply page lists "Successfully registered the Proxmox VE node" after 9 seconds and "Successfully refreshed Proxmox VE node entities" after 13 seconds.

![The Apply page of the New Proxmox VE Server wizard with two green ticks: Successfully registered the Proxmox VE node and Successfully refreshed Proxmox VE node entities](../images/veeam/veeam-cluster-host2-registered.png)

Figure 3. The registration of the second host.

The Proxmox VE server list then holds two entries: `10.250.4.200`, of type Proxmox VE node, and `pve-spike`, of type Proxmox VE cluster. In the worker and job dialogs, the cluster `pve-spike` holds the node `10.250.5.200`, and `10.250.4.200` stays a separate entry. <!-- ev: two-entries -->

![The Proxmox VE server list with two rows: 10.250.4.200 of type Proxmox VE node and pve-spike of type Proxmox VE cluster](../images/veeam/veeam-cluster-server-list-two-entries.png)

Figure 4. The server list after the second host was added.

## Step 3: Prepare the second host and deploy a worker

Each host that Veeam backs up needs its own worker on VLAN 100, as [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md), Step 2, explains for the first host. This step builds the same network path for the second host: two VPC interfaces, rules for the Veeam server and a Linux bridge. <!-- ev: host2-network -->

Run the first block on your workstation, with `VBR_SG_ID` set to the id of the Veeam server's security group. It creates a VLAN 100 interface for the worker at `10.250.5.211`, and one for the host itself at `10.250.5.212`, on the second host. It then opens the ports that the worker uses to reach the Veeam server, for the second host's subnet, in the Veeam server's security group. The group is shared, so the commands add rules and change no other rule.

```sh
for spec in "pve-spike-worker2:10.250.5.211:$SG_GUEST" "pve-spike-hostvlan2:10.250.5.212:$SG_HOST"; do
  IFS=: read n ip sg <<<"$spec"
  ibmcloud is bare-metal-server-network-attachment-create "$BM2_ID" --interface-type vlan --vlan 100 --name $n \
    --vni-name $n-vni --vni-subnet "$Z2_SUBNET_ID" --vni-rip-address $ip --vni-rip-name $n-rip \
    --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$sg" --allow-to-float false --output json
done
for r in 2500-3300 6160-6170 10001-10006 443-443; do
  ibmcloud is security-group-rule-add "$VBR_SG_ID" inbound tcp --remote 10.250.5.0/24 --port-min ${r%-*} --port-max ${r#*-}
done
```

Both interfaces reached the state `stable`. The Networking tab of the second host in the IBM Cloud console lists them with the type VLAN (100).

![The Networking tab of pve-spike-bm-02 in the IBM Cloud console: three PCI attachments and the VLAN 100 attachments pve-spike-hostvlan2 at 10.250.5.212 and pve-spike-worker2 at 10.250.5.211, all Stable](../images/console/ibm-bare-metal-02-worker-vlan-attachments.jpg)

Figure 5. The two new VLAN interfaces of `pve-spike-bm-02`.

On the second host, the bridge `vmbr0` is not VLAN-aware, and it carries the host's management address. The steps leave it unchanged and add a second bridge, `vmbrv100`, whose port is the VLAN 100 sub-interface of the same network card. The bridge holds the host's VLAN 100 address `10.250.5.212` and a separate routing table, as on the first host. Write the bridge into `/etc/network/interfaces`. Proxmox VE lists only the bridges of that file in its network API, and the Veeam worker wizard reads that list. In the test, the bridge was first written to a file in `/etc/network/interfaces.d`; it worked as a bridge, and the wizard's Network list showed `vnet1`, `vnet200`, `vx1`, `vmbr1` and `vmbr0`, but not `vmbrv100`. <!-- ev: bridge-in-interfaces -->

A change to the network file can cut the host off, so the commands copy the file first and start a timer that restores it after 150 seconds.

```sh
cp -a /etc/network/interfaces /root/interfaces.bak-veeam-cluster
nohup sh -c "sleep 150; cp /root/interfaces.bak-veeam-cluster /etc/network/interfaces; ifreload -a" >/root/revert.log 2>&1 &
echo $! > /root/revert.pid
cat >> /etc/network/interfaces <<'EOT'

auto vmbrv100
iface vmbrv100 inet static
	address 10.250.5.212/24
	bridge-ports enp173s0np0.100
	bridge-stp off
	bridge-fd 0
	post-up ip route del 10.250.5.0/24 dev vmbrv100 || true
	post-up ip route add 10.250.5.0/24 dev vmbrv100 src 10.250.5.212 table 100
	post-up ip route add default via 10.250.5.1 dev vmbrv100 table 100
	post-up ip rule add from 10.250.5.212 table 100
	post-up ip route add 10.250.5.211/32 dev vmbrv100
EOT
ifreload -a
ip -br addr show vmbrv100
```

The last command printed `vmbrv100         UP             10.250.5.212/24`. A new SSH session to the host and a ping from `10.250.5.212` to `10.250.5.1` still worked. Cancel the timer by stopping the shell that runs it, with `kill $(cat /root/revert.pid)`. In the test, killing only the `sleep` process first made the shell continue, and it ran the restore at once. <!-- ev: revert-timer -->

From the Veeam server, `Test-NetConnection 10.250.5.212 -Port 8006` printed `TcpTestSucceeded : True` after the bridge had been up for a few minutes. With the second host not yet registered, the worker wizard's Choose Host dialog listed only `10.250.4.200`, so a worker could not be created for the second host before Step 2. <!-- ev: worker-host-list -->

With the second host registered, deploy the worker. In the Veeam console, open Backup Infrastructure, Backup Proxies, Add Proxy, Proxmox VE worker. <!-- ev: worker2 -->

1. Click Choose next to Host. The dialog lists `10.250.4.200` and the cluster `pve-spike`. Expand the cluster and select `10.250.5.200`.
2. Type the name `pve-cluster-worker2`. Click Choose next to Storage, expand `10.250.5.200` and select `local-zfs`.
3. On the Networks page, select the row `vmbr0` and click Edit. In Network, select `vmbrv100`, leave VLAN ID clear, select Use the following IP address and type `10.250.5.211`, `255.255.255.0` and the gateway `10.250.5.1`.
4. Click Apply. The first try ended with the error `Specify DNS server addresses to proceed.` Click DNS server addresses, select Use the following DNS server addresses and type `161.26.0.7` and `161.26.0.8`. Click OK, Apply and Finish.

![The Choose Host dialog of the Proxmox VE worker wizard with 10.250.4.200 and the cluster pve-spike that holds the node 10.250.5.200](../images/veeam/veeam-cluster-worker2-choose-host.png)

Figure 6. The hosts that the worker wizard offers after the second registration.

![The Network Settings dialog with the network vmbrv100 and the address 10.250.5.211, mask 255.255.255.0 and gateway 10.250.5.1](../images/veeam/veeam-cluster-worker2-network-settings.png)

Figure 7. The worker's network settings.

The test dialog lists the worker VM as deployed after 1 minute 24 seconds and powered on on `pve-spike-02`. It also lists "The following IP address was successfully obtained: 10.250.5.211" and "Connection to the worker service was established successfully". On the second host, `qm list` showed VM 104 `pve-cluster-worker2` running with the network card on the bridge `vmbrv100`.

![The test log of the worker pve-cluster-worker2 with green ticks, including the worker VM was deployed successfully, the worker VM was powered on successfully on the host pve-spike-02 and the IP address 10.250.5.211 was successfully obtained](../images/veeam/veeam-cluster-worker2-test-log.png)

Figure 8. The worker test log.

## Step 4: Create the backup job

In the Veeam console, open Home, click Backup Job, select Virtual machine, then Proxmox VE. The wizard has the pages Name, Virtual Machines, Storage, Guest Processing, Schedule and Summary. <!-- ev: cluster-job -->

1. On the Name page, type `pve-cluster-job`.
2. On the Virtual Machines page, click Add. The list under Hosts and Clusters has one host, `10.250.4.200`. Expand it. It listed 13 VMs, including `pve-vx-02` and `pve-repl-01`, which are the VMs of the cluster that ran on the first host. Select `pve-repl-01` and click OK, then click Add again and select `pve-vx-02`.
3. On the Storage page, the repository `<veeam-repository>` and the retention of 7 days were already selected.
4. Leave application-aware processing off, leave the schedule off, and clear "Run the job when I click Finish" on the Summary page. Click Finish.

![The Add Objects dialog with Hosts and Clusters, the host 10.250.4.200 expanded and a list of VMs that includes pve-repl-01 and pve-vx-02](../images/veeam/veeam-cluster-job-add-objects.png)

Figure 9. The VM list under the cluster's one entry.

![The Virtual Machines page of the backup job wizard listing pve-repl-01 and pve-vx-02, each 10.0 GB, with a total size of 20.0 GB](../images/veeam/veeam-cluster-job-virtual-machines.png)

Figure 10. The two VMs in the job.

![The Summary page of the backup job wizard: name pve-cluster-job, destination <veeam-repository>, protected resources pve-repl-01 and pve-vx-02](../images/veeam/veeam-cluster-job-summary.png)

Figure 11. The job summary.

For the run with guests on both hosts, move VM 9301 `pve-vx-01` to the second host with `qm migrate 9301 pve-spike-02 --online`, then edit the job: on the Virtual Machines page click Add, click the refresh icon, expand the cluster `pve-spike` and its node `10.250.5.200`, and select `pve-vx-01`. The node lists only that guest. The job then held `pve-repl-01` and `pve-vx-02` on the first host and `pve-vx-01` on the second host. <!-- ev: job-both-hosts -->

![The Add Objects dialog with the cluster pve-spike, its node 10.250.5.200 expanded and the VM pve-vx-01 under it](../images/veeam/veeam-cluster-job-add-objects-host2.png)

Figure 12. The guest of the second host in the Add Objects dialog.

![The Virtual Machines page of the edit job wizard listing pve-repl-01, pve-vx-02 and pve-vx-01, each 10.0 GB, with a total size of 30.0 GB](../images/veeam/veeam-cluster-job-three-vms.png)

Figure 13. The three VMs in the job.

## Step 5: Run a full backup

In the Veeam console, open Home, select Jobs, then Backup, select `pve-cluster-job` and click Start. The first run of a job is a full backup. <!-- ev: full-backup -->

The session ended in `Success` for both VMs, from 3:37:38 AM to 3:50:55 AM on the console clock, 13 minutes 16 seconds. The statistics show 20 GB processed, 18.2 GB read and 1.6 GB transferred, at 73 MB/s, with the source as the bottleneck. The log shows that both VMs were backed up in the HotAdd mode, by the worker `pve-spike-worker` on `10.250.4.200`. <!-- ev: full-backup-worker -->

![The Veeam job list with pve-cluster-job selected and its session summary: duration 13:16, processing rate 73 MB/s, bottleneck Source, 20 GB processed, 18.2 GB read, 1.6 GB transferred, Success 2, and a log that ends with Job finished at 11/20/2026 3:50:55 AM](../images/veeam/veeam-cluster-full-backup-success.png)

Figure 14. The result of the full backup.

With the three VMs on both hosts, the job ended in `Success` for all three, from 5:39:54 AM to 5:53:53 AM, 13 minutes 59 seconds. The statistics show 30 GB processed, 16.5 GB read and 706.5 MB transferred, with the source as the bottleneck. The job log names the worker of each VM: `Using worker pve-spike-worker` for `pve-repl-01` and `pve-vx-02`, which ran on the first host, and `Using worker pve-cluster-worker2` for `pve-vx-01`, which ran on the second host. <!-- ev: both-hosts-backup -->

![The Veeam job list with pve-cluster-job selected and its session summary: duration 13:59, processing rate 36 MB/s, bottleneck Source, 30 GB processed, 16.5 GB read, 706.5 MB transferred, Success 3, and a log that ends with Job finished at 11/20/2026 5:53:53 AM](../images/veeam/veeam-cluster-both-hosts-backup-success.png)

Figure 15. The result of the backup with guests on both hosts.

## Step 6: Move a guest and run an incremental backup

The first move was made while only the first host was registered in Veeam. Run on the first host. Add 100 MB of new data to each guest, so that the next backup has changes to send. Then move VM 9302 to the second host while it runs. <!-- ev: move-incremental -->

```sh
qm migrate 9302 pve-spike-02 --online
```

The output ended with `migration finished successfully (duration 00:00:36)`. On the second host, `qm list` listed `9302 pve-vx-02 running`. The Proxmox VE web interface shows the guest under `pve-spike-02`.

![The Search view of the node pve-spike-02 in the Proxmox VE web interface with the VM 9302 pve-vx-02 running and the storages local, local-zfs, pve-share and rbd-osd](../images/console/proxmox-node-02-guest-9302-after-move.jpg)

Figure 16. VM 9302 on the second node.

In the Veeam console, select `pve-cluster-job` and click Start. The session started at 3:52:49 AM and ended in `Failed` at 3:56:47 AM, 3 minutes 57 seconds. `pve-repl-01`, which stayed on the first host, ended in `Success` with 117 MB read and 101.9 MB transferred. `pve-vx-02` failed. The log of the job on the Veeam server records the request that Veeam sent to the Proxmox VE API and the answer: <!-- ev: moved-guest-error -->

```
GET https://10.250.4.200:8006/api2/json/nodes/pve-spike-01/qemu/9302/config
code: 500 - Configuration file 'nodes/pve-spike-01/qemu-server/9302.conf' does not exist
```

Veeam asked for the guest on the node `pve-spike-01`, where it was registered at the time of the first backup. The guest was on `pve-spike-02`.

![The Veeam job list with pve-cluster-job stopped and its last result Failed, a summary with 10 GB processed, 117 MB read, 101.9 MB transferred, Success 1, and a log line from pve-vx-02 that starts Configuration file nodes/pve-spike-01/qemu-server/9302.conf](../images/veeam/veeam-cluster-incremental-after-move-failed.png)

Figure 17. The incremental backup after the move.

## Step 7: Rescan the server and run the job again

A rescan makes Veeam read the VM list of the server again. In the Veeam console, open Backup Infrastructure, Managed Servers, Proxmox VE, select `10.250.4.200` and click Rescan on the ribbon. Then start `pve-cluster-job` again, as in Step 5. <!-- ev: rescan-rerun -->

The session started at 4:01:16 AM and ended in `Failed` at 4:05:19 AM. The log now shows the line `Failed to find the VM pve-vx-02` before the backup starts. `pve-repl-01` ended in `Success` with 21 MB read and 2.3 MB transferred. The job did not follow the guest to the second host, and the guest was not backed up after the move.

![The Veeam job list with pve-cluster-job stopped and its last result Failed, a summary with 10 GB processed, 21 MB read, 2.3 MB transferred, Success 1, and a log that ends with Job finished with error at 11/20/2026 4:05:19 AM](../images/veeam/veeam-cluster-after-rescan-failed.png)

Figure 18. The job after the rescan.

With both hosts registered, the move was repeated. After the run of the previous step, VM 9301 `pve-vx-01` was moved from the second host back to the first host with `qm migrate 9301 pve-spike-01 --online`, which finished in 37 seconds, and 50 MB of new data was written in it. The job started at 5:55:54 AM and ended in `Failed` at 6:00:08 AM, 4 minutes 14 seconds. `pve-repl-01` and `pve-vx-02` ended in `Success`, and `pve-vx-01` failed. The job log shows that Veeam asked the second host, where it had last backed up the guest, for a guest that was no longer there: <!-- ev: both-registered-move -->

```
GET https://10.250.5.200:8006/api2/json/nodes/pve-spike-02/qemu/9301/config
code: 500 - Configuration file 'nodes/pve-spike-02/qemu-server/9301.conf' does not exist
```

![The Veeam job list with pve-cluster-job stopped and its last result Failed, a summary with 20 GB processed, 370 MB read, 1.9 MB transferred, Success 2, and a log line from pve-vx-01 that starts Configuration file nodes/pve-spike-02/qemu-server/9301.conf](../images/veeam/veeam-cluster-both-hosts-moved-guest-failed.png)

Figure 19. The job after the guest moved back to the first host.

Registering both hosts and deploying a worker on each did not change the result: the job followed neither move.

## Step 8: Restore the guest to the first host

In the Veeam console, open Home, click Restore, select Proxmox VE, then Restore from backup, then Entire machine restore, then Entire VM restore. The restore wizard has the pages Virtual Machines, Restore Mode, Host, Storage, Name, Network, Reason and Summary. <!-- ev: cluster-restore -->

1. On the Virtual Machines page, click Add, search for `pve-vx-02` and add it. The VM has one restore point, the one from the full backup at 3:43 AM on the console clock. The restore point was taken while the guest ran on the first host.
2. On the Restore Mode page, choose "Restore to a new location, or with different settings".
3. On the Host page, the host is `10.250.4.200`. The Choose Host dialog lists only that host.
4. On the Storage page, the disk goes to `pve-share`. On the Name page, type `pve-cluster-restored-vx02`.
5. On the Network page, the card `vx1` is "Not connected". Leave it, because a connected copy would take the address `192.168.88.12` of the running guest. On the Summary page, leave "Power on target VM after restoring" clear, and click Finish.

![The Choose Host dialog of the restore wizard with one entry, 10.250.4.200, under Hosts and Clusters](../images/veeam/veeam-cluster-restore-choose-host.png)

Figure 20. The only host that the restore wizard offered.

![The Summary page of the Entire VM Restore wizard: original name pve-vx-02, new name pve-cluster-restored-vx02, restore point 11/20/2026 3:43:04 AM, target cluster 10.250.4.200, storage pve-share, network vx1 Not connected](../images/veeam/veeam-cluster-restore-summary.png)

Figure 21. The restore summary.

The session ended in `Success`, in 3 minutes 7 seconds, from 4:13:37 AM to 4:16:44 AM on the console clock. The log shows `Using worker pve-spike-worker` and "All disks were restored in the HotAdd mode". Proxmox VE created VM 103 `pve-cluster-restored-vx02` on `pve-spike-01`, with its disk `pve-share:103/vm-103-disk-0.qcow2`, and the VM stayed stopped.

![The Restore session dialog for pve-vx-02 with the status Success, a start time of 11/20/2026 4:13:37 AM, an end time of 4:16:44 AM, and a log that ends with Restore finished](../images/veeam/veeam-cluster-restore-success.png)

Figure 22. The result of the restore.

To compare the data without starting the VM, run on the first host. The commands attach the restored disk read-only as a network block device, mount its root partition read-only, print the hashes and detach the disk.

```sh
modprobe nbd max_part=8
qemu-nbd --read-only --connect=/dev/nbd0 /mnt/pve/pve-share/images/103/vm-103-disk-0.qcow2
mkdir -p /mnt/chk103; mount -o ro,noload /dev/nbd0p1 /mnt/chk103
cd /mnt/chk103/data; ls; cat marker.txt; sha256sum rand.bin marker.txt
cd /; umount /mnt/chk103; qemu-nbd --disconnect /dev/nbd0
```

The output listed `marker.txt`, `rand.bin` and `SHA256SUMS`, and no `inc1.bin`, because the restore point is older than that file. The hashes equal the values of Step 1:

```
2755427a98d46ae6100ac9669bb8ae87a242eea667eddd8cfa18281587137136  rand.bin
6271bfa9a9d6a8c561efde793e44d2be6b4573acf636690c073c64f13a4a51aa  marker.txt
```

## Step 9: Restore a guest to the second host

The second host needs its worker running, and the worker `pve-cluster-worker2` was stopped after the host was powered off earlier. Start it on the second host and wait until the worker answers on its ports 6162 and 443 (it does not answer ping):

```sh
qm start 104
```

Run the restore wizard as in Step 8, with the guest `pve-vx-01`, which was backed up on the second host. Its restore point is the one from the full backup job at 5:42 AM on the console clock. <!-- ev: cluster-restore-host2 -->

1. On the Host page, the wizard offered the first host `10.250.4.200` and the cluster `pve-spike` with the second host `10.250.5.200`. Choose `10.250.5.200`.
2. On the Storage page, `pve-share` was offered and kept. On the Name page, type `pve-cluster-restored-vx01-h2`.
3. On the Network page, leave the card `vx1` as "Not connected", because the original guest keeps the address `192.168.88.11`. Leave "Power on target VM after restoring" clear, and click Finish.

![The Choose Host dialog of the restore wizard: Hosts and Clusters lists 10.250.4.200 and the cluster pve-spike with 10.250.5.200 selected](../images/veeam/veeam-cluster-restore-host2-choose-host.png)

Figure 23. The wizard offers both hosts, and the second is selected.

The session ended in `Success`, in 5 minutes 14 seconds, from 10:25:00 AM to 10:30:14 AM on the console clock. The log shows `Using worker pve-cluster-worker2` and "All disks were restored in the HotAdd mode". Proxmox VE created VM 105 `pve-cluster-restored-vx01-h2` on `pve-spike-02`, with its disk `pve-share:105/vm-105-disk-0.qcow2`, and the VM stayed stopped. Veeam powered the worker off again after the restore.

![The Restore session dialog for pve-vx-01 with the status Success, start time 10:25:00 AM and end time 10:30:14 AM, and a log that names the worker pve-cluster-worker2 and ends with Restore finished](../images/veeam/veeam-cluster-restore-host2-success.png)

Figure 24. The result of the restore on the second host.

Compare the data without starting the VM, with the commands of Step 8 on the second host and the disk `/mnt/pve/pve-share/images/105/vm-105-disk-0.qcow2`. The directory listed `marker.txt`, `rand.bin` and `SHA256SUMS`, and no `inc1.bin`, because the restore point is older than that file. The hashes equal the file `SHA256SUMS` in the disk and the values of Step 1 for this guest:

```
a109d5c142ac766e9829d26ffb525bc9d6ca05f5654e14d36db204695c0da5f8  rand.bin
6703f54d59384a806e66ab25730a1dfa99abf5a5dbaa31f066ad1adf925c6ccd  marker.txt
```

## Next steps

- The Veeam job, its backups, the restored VMs 103 and 105 and the worker interfaces and bridge of Step 3 bill or occupy resources. Remove them when you finish: the job and its backups in the Veeam console, VM 103 with `qm destroy 103` and VM 105 with `qm destroy 105` on the second host, and the two VLAN interfaces and the four security group rules with the `ibmcloud is` commands that created them.
- [Restore a Proxmox VE VM with Veeam on IBM Cloud VPC](04-restoring-a-proxmox-ve-vm-with-veeam.md)
- [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md)
- [Tear down the Proxmox VE lab on IBM Cloud VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
