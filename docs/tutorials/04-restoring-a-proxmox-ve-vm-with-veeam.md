# Restore a Proxmox VE VM with Veeam on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Part 2 of 2: restore a Proxmox VE VM from Veeam Backup & Replication 13.1 to a new VM and in place, restore one file, and run Instant Recovery.

By the end of this part, the Veeam console shows two entire-VM restores and one guest file restore that finished with the status `Success`, and an Instant Recovery session that created a VM on the Proxmox host after the mount server's security group allowed the host's subnet.

![Restoring a Proxmox VE VM from a Veeam backup. Flow: Repository to Restored VM (entire VM restore); Mount server to Proxmox VE host (Instant Recovery NFS); Security group rule to Mount server (allows ports). Numbered items: 1, The restore points are in the repository; 2, The mount server publishes a restore point as an NFS share; 3, An entire VM restore writes a new VM or replaces the original; 4, A rule opens the ports from the Proxmox subnet to the mount server.](../images/04-restoring-a-proxmox-ve-vm-with-veeam.drawio.svg)

[Download the diagram](../images/04-restoring-a-proxmox-ve-vm-with-veeam.drawio.svg) to open and edit it in draw.io.

The diagram shows the restore paths: the repository, the mount server for file restores and Instant Recovery, and the host that receives the VM. Bold items are what this page creates; grey items are what is already in place.

1. The restore points are in the repository
2. The mount server publishes a restore point as an NFS share
3. An entire VM restore writes a new VM or replaces the original
4. A rule opens the ports from the Proxmox subnet to the mount server

## Terms used in this page

Terms are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md) and in [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md). This page also uses:

- **Restore point**: one backup of a VM at one moment, listed in the Veeam console with its time. Each run of the backup job made one.
- **Entire VM restore**: a restore that writes the whole VM back to the Proxmox host, as a new VM or in place of the original.
- **Guest file restore**: a restore of single files from inside a backup, without restoring the VM.
- **Mount server**: a Linux server that the Veeam server uses to open the backup for file restores. The test used the server at `<mount-server-address>`. For Instant Recovery, the test used a second Rocky Linux mount server at `<second-mount-server-address>`.
- **vPower NFS**: the Veeam service on a mount server that publishes a restore point as a network file share (NFS). The Proxmox host mounts the share and runs the VM from it.
- **Backup Browser**: the Veeam window that lists the folders and files inside a restore point.
- **Instant Recovery**: a restore that starts the VM on the Proxmox host from the backup, before all the data is copied back.
- **Security group**: a set of allow rules for the traffic to and from the servers it is attached to. A server accepts inbound traffic only if a rule in its group allows it.
- **Publish**: Veeam makes the disks of a restore point available to an address, here the Proxmox host. The Instant Recovery log shows the allowed address `10.250.4.200`.
- **Console clock**: the clock of the Veeam server, shown in the Veeam console. It was six hours behind UTC, so 05:52 on the console clock is 11:52 UTC.

## Before you begin

- Complete [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md), Steps 1 to 5. That page leaves the job `pve-spike-job` with two restore points of `pve-test-01`: the full backup and the incremental backup. It builds on the host, guest and VLAN 100 interfaces from [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md) and [part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md).
- A Linux mount server that the Veeam server can reach, for Step 3, and a second one that the Proxmox host can reach, for Steps 4 and 5. The test used `<mount-server-address>` for Step 3, the server named in part 2 of the install, and `<second-mount-server-address>` for Steps 4 and 5.
- The restore wizards ask for a restore point. The steps use the incremental restore point, created at 3:18 AM on the console clock.
- Every step on this page is done in the Veeam console, apart from the checks inside the guest.

The steps use these values. Replace them with your own.

| Value | Example |
|---|---|
| Proxmox host | `10.250.4.200` |
| VM to restore | `pve-test-01` |
| Name of the new VM in Step 1 | `pve-spike-restored-r1` |
| Mount server and folder in Step 3 | `<mount-server-address>`, `/home/veeamsvc/flr` |
| Mount server and its security group in Steps 4 and 5 | `<second-mount-server-address>`, `<mount-server-security-group>` |
| Name of the Instant Recovery VM in Step 5 | `pve-spike-ir-r6` |
- Placeholders used on this page: `<mount-server-address>` is the private address of a Linux mount server for Veeam; `<second-mount-server-address>` is the private address of a second Linux mount server that the Proxmox host can reach; `<mount-server-security-group>` is the security group of the Linux mount server.

## Step 1: Restore the entire VM to a new VM

Restoring to a new VM writes a second VM, with a name that you choose. In the Veeam console, open Home, click Restore, select Proxmox VE, then Restore from backup, and then Entire machine restore. <!-- ev: veeam-restore-new -->

![The Restore from Proxmox backup dialog with three choices: Entire machine restore, Disk restore and Guest files restore](../images/veeam/veeam-restore-types.png)

Figure 1. The restore types for a Proxmox backup.

The Entire VM Restore wizard has the pages Virtual Machines, Restore Mode, Host, Storage, Name, Network, Reason and Summary.

1. On the Virtual Machines page, select `pve-test-01` and the restore point from 3:18 AM, the incremental backup.
2. On the Restore Mode page, choose to restore to a new location.
3. On the Host page, select the Proxmox host `10.250.4.200`. On the Storage page, select the host's storage `local`.
4. On the Name page, type `pve-spike-restored-r1`.
5. Follow the Network and Reason pages, and click Finish on the Summary page. The Summary page lists the original name `pve-test-01`, the new name, the restore point and the target host `10.250.4.200`.

The restore session ended in `Success`, in 3 minutes 15 seconds, from 3:29:16 AM to 3:32:31 AM on the console clock. The log shows `Using worker pve-spike-worker` and "All disks were restored in the HotAdd mode".

![The Restore session dialog for pve-test-01 with the status Success, a start time of 11/19/2026 3:29:16 AM, an end time of 3:32:31 AM, and a log that ends with Restore finished](../images/veeam/veeam-restore-new-vm-success.png)

Figure 2. The result of the restore to a new VM.

In the restored guest, run `sha256sum -c SHA256SUMS` in `/data`. It reported `OK` for `rand.bin`, `text.bin` and `inc1.bin`. The hash of `marker.txt` differed from its value at the first backup, because the restore point holds the line that was appended before the incremental backup.

The restored guest named its network card `ens18`, and the original guest names it `eth0`. The saved network setting names `eth0`, so it did not apply, and the interface was brought up by hand with the same static address.

## Step 2: Restore the entire VM to its original location

Restoring to the original location replaces the existing VM with the restore point. To see that, delete a file in the guest first. In the test, `inc1.bin` was deleted in the guest with `unlink`. <!-- ev: veeam-restore-original -->

Open the Entire VM Restore wizard as in Step 1, select the restore point from 3:18 AM, and choose to restore to the original location. A prompt lists the VM that Veeam removes before it restores. In the test, it listed only `pve-test-01`. Confirm it.

The restore session ended in `Success`, in 3 minutes 26 seconds, from 3:43:36 AM to 3:47:02 AM on the console clock. The log shows `Using worker pve-spike-worker` and "All disks were restored in the HotAdd mode".

![The Restore session dialog for pve-test-01 with the status Success, a start time of 11/19/2026 3:43:36 AM, an end time of 3:47:02 AM, and a log that ends with Restore finished](../images/veeam/veeam-restore-original-success.png)

Figure 3. The result of the restore to the original location.

In the guest, the deleted file `inc1.bin` was back. `sha256sum -c SHA256SUMS` reported `OK` for `rand.bin`, `text.bin` and `inc1.bin`. The guest kept the network card `eth0` and the address `10.250.4.210`, and TCP port 443 on the Veeam server answered from it.

## Step 3: Restore one file from inside the VM

A guest file restore opens the backup and copies single files out of it, so the VM itself stays untouched. Veeam uses the mount server to read the guest's file system. <!-- ev: veeam-restore-files -->

In the Veeam console, open Home, select Backups, then Disk, expand `pve-spike-job` and select `pve-test-01`. On the Backup tab, click Restore Guest Files, and follow the wizard until the Backup Browser opens.

The Backup Browser title names `pve-test-01` and the restore point at 3:18 AM. The left pane lists the folders of the guest's disk. Select the folder `data`. The right pane lists 5 objects: `inc1.bin` (200.0 MB), `marker.txt` (59.0 B), `rand.bin` (4.0 GB), `SHA256SUMS` (302.0 B) and `text.bin` (4.0 GB).

![The Backup Browser window for pve-test-01 with the folder data selected and five files listed: inc1.bin, marker.txt, rand.bin, SHA256SUMS and text.bin](../images/veeam/veeam-guest-files-backup-browser.png)

Figure 4. The files in `/data` as the Backup Browser lists them.

Select `marker.txt`. The File tab shows Restore and Copy to. The test copied `marker.txt` to the folder `/home/veeamsvc/flr` on the mount server `<mount-server-address>`.

The copy dialog shows "Restore completed" at 100%, 59 B transferred, Success 1 and Errors 0. The SHA-256 hash of the copied file on the mount server equals the hash of the file in the guest.

![The Backup Browser window with a Copying files to /home/veeamsvc/flr dialog that shows Restore completed, 100%, 59 B transferred, Success 1 and Errors 0](../images/veeam/veeam-guest-file-copied.png)

Figure 5. The copy of `marker.txt` to the mount server.

## Step 4: Open the ports from the Proxmox subnet to the mount server

Instant Recovery publishes the restore point as a network file share (NFS) on a mount server. The Proxmox host then mounts that share and starts the VM from it, so the host must reach the mount server. The test used the Rocky Linux mount server `<second-mount-server-address>`, which has its own security group, `<mount-server-security-group>`. That group is not the Veeam server's group. <!-- ev: veeam-ir-ports -->

Without a rule for the Proxmox subnet `10.250.4.0/24`, the first session published the disks and then failed at mounting with "None of the mount servers can be reached from the Proxmox VE host". The Veeam server's group had no NFS ports open, and the mount server's group had no rule for the subnet.

![The Restore session dialog for pve-test-01 with the restore type Instant VM Recovery and the status Failed; the log lists Publishing disks and Unpublishing disks with green ticks and Mounting published share with a red cross](../images/veeam/veeam-instant-recovery-failed.png)

Figure 6. The first Instant Recovery session, before any rule was added.

Add one inbound rule for each protocol and port in Table 1. The source is the Proxmox subnet and the destination is the group of the mount server.

| Protocol | Port | Source | Destination group |
|---|---|---|---|
| TCP | 2049 | `10.250.4.0/24` | `<mount-server-security-group>` |
| TCP | 3260 | `10.250.4.0/24` | `<mount-server-security-group>` |
| TCP | 111 | `10.250.4.0/24` | `<mount-server-security-group>` |
| UDP | 111 | `10.250.4.0/24` | `<mount-server-security-group>` |
| TCP | 1058-1070 | `10.250.4.0/24` | `<mount-server-security-group>` |
| UDP | 1058-1070 | `10.250.4.0/24` | `<mount-server-security-group>` |
| UDP | 2049 | `10.250.4.0/24` | `<mount-server-security-group>` |

Table 1. The inbound rules added to the mount server's security group.

Add each rule with this command pattern. Replace the protocol and the port numbers for each row of Table 1. For a single port, use the same number for `--port-min` and `--port-max`.

```
ibmcloud is security-group-rule-add <mount-server-security-group> inbound tcp --remote 10.250.4.0/24 --port-min 2049 --port-max 2049
```

Veeam lists TCP and UDP 111, TCP and UDP 1058 and up, and TCP and UDP 2049 and up as the ports for a connection to a mount server that runs the vPower NFS service. Veeam names an ESXi host as the source in that table, and the Proxmox host used the same ports. See [Ports](https://helpcenter.veeam.com/docs/vbr/userguide/used_ports.html) in the Veeam Backup & Replication User Guide. <!-- ev: veeam-ir-ports-source -->

The first retry had only the rules for TCP 2049 and TCP 3260. The mount-server check passed, so the session got past the error of the first session. Then the mount failed after 2 minutes 11 seconds, with a `mount.nfs` connection timeout to `<second-mount-server-address>`. The session ended in `Failed`.

![The Restore session dialog for pve-test-01 with the restore type Instant VM Recovery and the status Failed; the log lists Publishing disks and Unpublishing disks with green ticks and Mounting published share with a red cross and a duration of 0:02:11](../images/veeam/veeam-instant-recovery-retry-mount-failed.png)

Figure 7. The retry with only TCP 2049 and TCP 3260 open.

## Step 5: Run Instant Recovery to the Proxmox host

Instant Recovery is not under Restore from backup. It is on the Backup tab. In the Veeam console, open Home, select Backups, then Disk, and select `pve-test-01`. On the Backup tab, click Instant Recovery, and select Proxmox VE. <!-- ev: veeam-instant-recovery -->

![The Backup tab with the Instant Recovery menu open, listing VMware vSphere and Proxmox VE, above a list of backups in which pve-test-01 under pve-spike-job has 2 restore points](../images/veeam/veeam-instant-recovery-menu.png)

Figure 8. The Instant Recovery menu with the Proxmox VE entry.

The Instant Recovery to Proxmox wizard has the pages Machines, Restore Mode, Host, Storage, Name, Network, Reason and Summary. The test used these values:

1. On the Machines page, select `pve-test-01` and a restore point. The test used the restore point from 5:38 AM on the console clock.
2. On the Restore Mode page, choose Restore to a new location.
3. On the Host page, select the Proxmox host `10.250.4.200`.
4. On the Storage page, select the host's storage `local`. It uses the QCOW2 format.
5. On the Name page, type a name for the new VM. The successful run used `pve-spike-ir-r6`.
6. On the Network page, leave the network card not connected. A connected card would give a second VM the address of `pve-test-01`.
7. On the Reason page, type a reason for the restore, which Veeam records with the session.
8. Click Finish on the Summary page.

With the rules of Table 1 in place, the session started at 6:46:13 AM on the console clock and succeeded. The log lists these steps, and each has a green tick:

1. Publishing disks, 1 minute 25 seconds.
2. Mounting published share, 3 seconds.
3. Creating VM, 3 seconds.
4. Attaching the disk `local_9100_vm-9100-disk-0.qcow2` to the port SCSI0.
5. "pve-test-01 has been recovered successfully".
6. "Waiting for user to start migration".

![The Restore session dialog for pve-test-01 with the restore type Instant VM Recovery; the log lists Publishing disks, Mounting published share, Creating VM and Attaching the disk with green ticks, then pve-test-01 has been recovered successfully and Waiting for user to start migration](../images/veeam/veeam-instant-recovery-success.png)

Figure 9. The Instant Recovery session that created the VM.

The session status still read `In progress` at that point, because Veeam keeps the session open until you stop publishing or migrate. <!-- ev: veeam-ir-result -->

On the Proxmox host, the new VM `pve-spike-ir-r6` was VM 102. The host had mounted `<second-mount-server-address>:/VeeamBackup_<second-mount-server-address>` with NFS version 3. The VM's disk was a 1.82 MiB QCOW2 overlay file whose backing file is the published disk on that mount, so the data is read over the network and only changes are written to the host. `qm status` reported `running` after the VM was started, and the disk had read 112.5 MB after 45 seconds.

## Step 6: Stop publishing

Stop Publishing ends the Instant Recovery session without moving the VM to production storage. In the Veeam console, open Home, then Instant Recovery, select only your own session, and click Stop Publishing on the ribbon. <!-- ev: veeam-ir-stop -->

In the test, the VM was stopped on the host first. After Stop Publishing, Veeam removed VM 102 and the NFS mount from the host.

The test did not show the following:

- Whether the guest operating system booted. The test read the VM's state and disk reads, not the guest console.
- Which of the seven rules fixed the mount. `rpcinfo` from the host to `<second-mount-server-address>` answered only after the rules for port 111 were added, while a session was published. TCP 3260 (iSCSI) was not shown to be needed.
- The Migrate to Production step, which copies the VM's disks from the mount to the host's storage. It was not run.

## Next steps

- [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md), part 1 of 2.
- Clean up: delete the restored VM `pve-spike-restored-r1` on the host (`qm destroy <vm-id>`), and remove the security group rules of Table 1 from the mount server's group with `ibmcloud is security-group-rule-delete <group> <rule-id>`. [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) lists every resource of the series.
- [Install Proxmox VE on VPC bare metal, part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md)
- [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
