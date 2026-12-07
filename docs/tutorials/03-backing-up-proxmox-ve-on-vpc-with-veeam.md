# Back up a Proxmox VE VM with Veeam on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Part 1 of 2: add a Proxmox VE host and a worker to Veeam Backup & Replication 13.1, create a backup job, and run a full backup and two incremental backups.

By the end of this part, the Veeam console lists a backup job for the VM `pve-test-01` with a full backup and two incremental backups that finished with the status `Success`. Part 2 restores the VM from them.

![A Veeam backup job for a Proxmox VE guest. Flow: Veeam server to Proxmox VE host (Proxmox API); Veeam worker to Guest VM (HotAdd read); Veeam worker to Repository (backup data); Veeam server to Veeam worker (job control). Numbered items: 1, The backup job is created in the Veeam console; 2, The Proxmox VE host is added to Veeam; 3, The worker VM reads the guest disks with HotAdd.](../images/03-backing-up-proxmox-ve-on-vpc-with-veeam.drawio.svg)

[Download the diagram](../images/03-backing-up-proxmox-ve-on-vpc-with-veeam.drawio.svg) to open and edit it in draw.io.

The diagram shows the Veeam server, the worker VM on the host and the repository that a backup of pve-test-01 passes through. Bold items are what this page creates; grey items are what is already in place.

1. The backup job is created in the Veeam console
2. The Proxmox VE host is added to Veeam
3. The worker VM reads the guest disks with HotAdd

## Terms used in this page

Terms are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Veeam console**: the Veeam Backup & Replication desktop application on the Veeam server. Every step on this page is done in it.
- **Worker**: a small VM that Veeam deploys on the Proxmox host. It reads the disks of the VM being backed up and sends the data to the repository.
- **Repository**: the storage where Veeam keeps backup files. The test used `<veeam-repository>`.
- **HotAdd**: the mode in which the worker attaches the disks of the VM being backed up to itself and reads them directly.
- **Full backup**: a backup of all the data that the VM's disks hold.
- **Incremental backup**: a backup of only the disk blocks that changed since the previous backup.
- **CBT**: changed block tracking. The record of which disk blocks changed since the last backup, so an incremental backup reads only those blocks.
- **Proxmox plug-in**: the Veeam component that talks to the Proxmox API. The Veeam server in the install had version 13.4.1.3.
- **Console clock**: the clock of the Veeam server, shown in the Veeam console. It was six hours behind UTC, so 05:37 on the console clock is 11:37 UTC.

## Before you begin

- Complete [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md) and [part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md), Steps 1 to 4. Together they leave a Proxmox VE 9.2 host at `10.250.4.200`, a guest VM `pve-test-01` at `10.250.4.210` on VLAN 100, and the host's own VLAN 100 interface at `10.250.4.212`.
- A Veeam Backup & Replication 13.1 server in the VPC with a backup repository. The test used version 13.1.2.57, the server `<veeam-server>` at `<veeam-address>`, and the repository `<veeam-repository>`.
- Test data in the guest, so that the backups have content to compare. The guest in the install held a 4 GB random file, a 4 GB text file and a small `marker.txt` in `/data`.
- Veeam 13.1.2.57 has no PowerShell cmdlets and no REST endpoints for Proxmox, so every step on this page is done in the Veeam console. <!-- ev: console-only -->

The steps use these values. Replace them with your own.

| Value | Example |
|---|---|
| Proxmox host | `10.250.4.200` |
| Worker name and address | `pve-spike-worker`, `10.250.4.211` |
| Worker network | `255.255.255.0`, gateway `10.250.4.1`, VLAN ID `100` |
| Job name, VM and repository | `pve-spike-job`, `pve-test-01`, `<veeam-repository>` |
- Placeholders used on this page: `<veeam-repository>` is the name of a Veeam backup repository; `<veeam-server>` is the name of your Veeam Backup & Replication server; `<veeam-address>` is the private address of the Veeam server.

## Step 1: Add the Proxmox host

In the Veeam console, open Backup Infrastructure, select Managed Servers, then Proxmox VE, and click Add Server. Veeam connects to the host over SSH, so it needs an account with root privileges on the host and the host's SSH key fingerprint. <!-- ev: veeam-add-host -->

1. On the Name page, type the host address `10.250.4.200` in DNS name or IP address, and click Next.
2. On the Credentials page, select a saved credential for the user `root` from the Credentials list, or click Add to save one. The screenshot shows the saved credential selected. Veeam never shows the password. Click Next.
3. Veeam shows the SSH key fingerprint that it obtained from `10.250.4.200` and asks "Do you trust this server?". Click Yes.
4. Follow the Snapshot Storage, Apply and Summary pages, and click Finish.

![The Credentials page of the New Proxmox VE Server wizard with the saved credential root, pve-spike root, selected in the Credentials list](../images/veeam/veeam-add-server-credentials.png)

Figure 1. The Credentials page with the saved `root` credential selected.

![A dialog that shows an SSH key fingerprint obtained from 10.250.4.200 and asks Do you trust this server, with Yes and No buttons](../images/veeam/veeam-add-server-ssh-fingerprint.png)

Figure 2. The SSH key fingerprint prompt for `10.250.4.200`.

The Apply page lists "Successfully registered the Proxmox VE node" and "Successfully refreshed Proxmox VE node entities". The Proxmox VE server list shows the node `10.250.4.200` with the type Proxmox VE node.

![The Proxmox VE Server list in the Backup Infrastructure view with one row, 10.250.4.200, of type Proxmox VE node](../images/veeam/veeam-proxmox-ve-server-list.png)

Figure 3. The Proxmox VE server list after the host was added.

## Step 2: Add the Veeam worker

Veeam moves disk data through a worker VM that it deploys on the host. The worker has its own address on VLAN 100, and it must reach the Proxmox API at `10.250.4.212:8006`. The host therefore needs its own VLAN 100 interface, which [part 2 of the install](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md), Step 3, creates. Without that interface, the worker test timed out after 300 seconds and the first backup failed with `No available worker was found`. <!-- ev: worker-api-vlan -->

In the Veeam console, open Backup Infrastructure, select Backup Proxies, and click Add Proxy. <!-- ev: veeam-worker -->

![The Add Backup Proxy dialog with five types, including Platform9 worker and Proxmox VE worker, which is described as Add a worker for Proxmox VE backups](../images/veeam/veeam-add-proxy-types.png)

Figure 4. The Add Backup Proxy dialog, with the type Proxmox VE worker.

1. Select Proxmox VE worker. The New Proxmox VE Worker wizard opens with the pages Virtual Machine, Networks and Summary.
2. On the Virtual Machine page, the Host field shows `10.250.4.200`. Type `pve-spike-worker` in Name. In Storage, click Choose and select `local-zfs`, the ZFS storage that holds the worker's 100 GB disk. Leave Max concurrent tasks at 4. Click Next.
3. On the Networks page, the list holds one row, `vmbr0`, with the address mode DHCP. Select the row and click Edit.
4. In the Network Settings dialog, select the VLAN ID check box and type `100`. Select Use the following IP address and type the address `10.250.4.211`, the subnet mask `255.255.255.0` and the default gateway `10.250.4.1`. Click OK. The screenshot shows the dialog before any value is typed.
5. Click Apply, then Finish. The Summary page has the check box "Test the worker configuration when I click Finish" selected, so the test starts.

![The Virtual Machine page of the New Proxmox VE Worker wizard with the Host 10.250.4.200, the Name pve-spike-worker, a Storage field and Max concurrent tasks set to 4](../images/veeam/veeam-worker-virtual-machine-page.png)

Figure 5. The Virtual Machine page of the worker wizard.

![The Network Settings dialog with a Network list set to vmbr0, an unchecked VLAN ID box, the option Obtain an IP address automatically selected, and empty IP address, Subnet mask and Default gateway fields](../images/veeam/veeam-worker-network-settings.png)

Figure 6. The Network Settings dialog before the VLAN ID and the static address are typed.

The test dialog lists each check with a green tick: the worker VM was deployed, powered on, and "The following IP address was successfully obtained: 10.250.4.211". The worker summary lists the worker `pve-spike-worker` with the address `10.250.4.211`, the gateway `10.250.4.1`, the subnet mask `255.255.255.0` and the VLAN ID `100`.

![The Testing worker pve-spike-worker dialog with a list of checks marked with green ticks, including the worker VM was deployed successfully and the IP address 10.250.4.211 was successfully obtained](../images/veeam/veeam-worker-test-log.png)

Figure 7. The worker test log.

## Step 3: Create the backup job

A job names the VMs to protect, the repository that stores the backups, and the schedule. In the Veeam console, open Home, click Backup Job, select Virtual machine, then Proxmox VE. <!-- ev: veeam-job -->

![The Backup Job menu open on Virtual machine, with the entries VMware vSphere, Red Hat OpenShift Virtualization, Platform9 and Proxmox VE, and a tooltip Creates a new Proxmox VE backup job](../images/veeam/veeam-new-proxmox-backup-job-menu.png)

Figure 8. The Backup Job menu with the Proxmox VE entry.

The New Backup Job wizard has the pages Name, Virtual Machines, Storage, Guest Processing, Schedule and Summary. The screenshots of this step show the finished job opened with Edit, which has the same pages.

1. On the Name page, type `pve-spike-job` and click Next.
2. On the Virtual Machines page, click Add, select `pve-test-01` and click Next. The list shows `pve-test-01`, type Virtual machine, size 30.0 GB.
3. On the Storage page, select the repository `<veeam-repository>` and set the retention policy to 7 days. Click Next.
4. On the Guest Processing page, leave both check boxes clear: application-aware processing and guest file system indexing. Click Next.
5. On the Schedule page, leave "Run the job automatically" clear, so the job runs only when you start it. Click Next.
6. On the Summary page, clear "Run the job when I click Finish" and click Finish.

![The Virtual Machines page of the backup job wizard listing pve-test-01, type Virtual machine, size 30.0 GB, with a total size of 30.0 GB](../images/veeam/veeam-job-virtual-machines.png)

Figure 9. The Virtual Machines page with `pve-test-01`.

![The Storage page of the backup job wizard with the backup repository <veeam-repository> and a retention policy of 7 days](../images/veeam/veeam-job-storage.png)

Figure 10. The Storage page with the repository and the 7-day retention.

![The Guest Processing page of the backup job wizard with the application-aware processing and guest file system indexing check boxes both clear](../images/veeam/veeam-job-guest-processing.png)

Figure 11. The Guest Processing page with both options off.

The Summary page lists the name `pve-spike-job`, the destination `<veeam-repository>` and the protected resource `pve-test-01`. In the job list, the Next Run column of the new job shows `<Not scheduled>`.

## Step 4: Run a full backup

In the Veeam console, open Home, select Jobs, then Backup. Select `pve-spike-job` in the job list, and on the Job tab click Start. The first run of a job is a full backup. <!-- ev: veeam-full-backup -->

The session ended in `Success`. The statistics show 30 GB processed, 9.5 GB read and 4.7 GB transferred, in 6 minutes 13 seconds at 236 MB/s, with the target as the bottleneck. The session log shows that all disks were backed up in the HotAdd mode. The session started at 3:07:15 AM and finished at 3:13:29 AM on the console clock.

![The Veeam job list with pve-spike-job selected and its session summary: duration 06:13, processing rate 236 MB/s, bottleneck Target, 30 GB processed, 9.5 GB read, 4.7 GB transferred, Success 1, and a log that ends with Job finished at 11/19/2026 3:13:29 AM](../images/veeam/veeam-full-backup-success.png)

Figure 12. The result of the full backup.

## Step 5: Run an incremental backup

An incremental backup reads and sends only the disk blocks that changed since the previous backup. To see that, change the data in the guest first. In the guest, add 200 MB of new data to `/data`, and append a line to `marker.txt`. The test wrote a 200 MB file named `inc1.bin`. <!-- ev: veeam-incremental -->

In the Veeam console, select `pve-spike-job` as in Step 4, and click Start.

The session ended in `Success`: 601 MB read and 201.8 MB transferred, in 2 minutes 37 seconds at 45 MB/s, with the source as the bottleneck. The transferred size is close to the 200 MB added, so the job sent only changed blocks. The session started at 3:17:47 AM and finished at 3:20:24 AM on the console clock.

![The Veeam job list with pve-spike-job selected and the Job tab open with Start available, and its session summary: duration 02:37, processing rate 45 MB/s, bottleneck Source, 30 GB processed, 601 MB read, 201.8 MB transferred, Success 1](../images/veeam/veeam-incremental-backup-success.png)

Figure 13. The result of the incremental backup.

The Veeam server keeps a log for each backup session. The log of this incremental session names changed block tracking. It contains the lines `IsCbtAvailable = true` and `Find previous CBT tag`. <!-- ev: veeam-cbt-log -->

## Step 6: Run an incremental backup after a power cycle

A power cycle is a shutdown followed by a start of the VM. This step checks whether the next incremental backup still reads only changed blocks. <!-- ev: veeam-power-cycle -->

1. In the guest, add 100 MB of new data to `/data`. The test wrote a file named `inc2.bin`.
2. Shut down the VM `pve-test-01` and start it again.
3. In the Veeam console, select `pve-spike-job` as in Step 4, and click Start.

The session ended in `Success`: 104.1 MB transferred for the 100 MB added, in 3 minutes 7 seconds at 449 MB/s, with the source as the bottleneck. The transferred size matches the added data. The read size was 9.8 GB, which is the used size of the disk, and not about 100 MB. The log again shows `IsCbtAvailable = true` and a previous CBT tag. After the power cycle, the incremental run read the whole used disk. The cause is not confirmed. The session started at 5:37:32 AM and finished at 5:40:40 AM on the console clock.

![The Veeam job list with pve-spike-job selected and its session summary: duration 03:07, processing rate 449 MB/s, bottleneck Source, 30 GB processed, 9.8 GB read, 104.1 MB transferred, Success 1, and a log that ends with Job finished at 11/19/2026 5:40:40 AM](../images/veeam/veeam-incremental-after-power-cycle.png)

Figure 14. The result of the incremental backup after the power cycle.

## Next steps

- Clean up: the job, the backups and the worker this page creates stay in Veeam. [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md), Step 1, deletes them in the Veeam console.
- [Restore a Proxmox VE VM with Veeam on IBM Cloud VPC](04-restoring-a-proxmox-ve-vm-with-veeam.md), part 2 of 2.
- [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md)
- [Install Proxmox VE on VPC bare metal, part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
