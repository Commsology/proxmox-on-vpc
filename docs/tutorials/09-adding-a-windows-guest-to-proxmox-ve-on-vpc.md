# Add a Windows guest to Proxmox VE and back it up

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Install Windows Server 2022 on the Proxmox VE host with an answer file, give it its own VPC address, back it up with Veeam and restore it to a new VM.

By the end, the guest `pve-test-win` answers on `10.250.4.214`, Veeam holds a full backup of it, and a restored copy boots to the Windows sign-in screen.

![A Windows guest on Proxmox VE protected by Veeam. Flow: VLAN interface to Windows Server 2022; Veeam server to Windows Server 2022 (backup); Veeam server to Restored copy (restore to a new VM). Numbered items: 1, Veeam holds a full backup of the guest; 2, The guest has its own VLAN interface; 3, The guest installs unattended from an answer file; 4, A restored copy boots to the sign-in screen.](../images/09-adding-a-windows-guest-to-proxmox-ve-on-vpc.drawio.svg)

[Download the diagram](../images/09-adding-a-windows-guest-to-proxmox-ve-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows the Windows guest, its VLAN interface, and the Veeam backup and restore path. Bold items are what this page creates; grey items are what is already in place.

1. Veeam holds a full backup of the guest
2. The guest has its own VLAN interface
3. The guest installs unattended from an answer file
4. A restored copy boots to the sign-in screen

## Terms used in this page

Terms such as VLAN interface, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Host**: the bare metal server that runs Proxmox VE.
- **Answer file**: an `Autounattend.xml` file that Windows Setup reads from a CD-ROM drive and uses instead of asking questions.
- **VirtIO drivers**: the drivers that let Windows use the host's virtual disk and network card. They come on the `virtio-win.iso` image.

## Before you begin

- Complete [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md) and [Back up a Proxmox VE VM with Veeam on IBM Cloud VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md).
- Put a Windows Server 2022 evaluation ISO and the VirtIO ISO in `/var/lib/vz/template/iso/` on the host. The install used `Win2022_SERVER_EVAL_x64FRE_en-us.iso` (4.7 GB) and `virtio-win.iso` (877 MB). Microsoft's evaluation download needs its own licence terms, so get the file yourself.
- Allow the Veeam server and the Veeam worker to log in to the host (see [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md), Step 3).

| Value | This page |
|---|---|
| Attachment, VNI, reserved IP names | `pve-spike-guest3`, `pve-spike-guest3-vni`, `pve-spike-guest3-rip` |
| Reserved IP address | `10.250.4.214` |
| VM number and name | `9102`, `pve-test-win` |
| MAC address | `02:00:0F:DE:13:FC` (the VNI's; yours differs) |

## Step 1: Create the guest's VLAN interface and read its MAC address

Run on your workstation. These are the commands of tutorial 06, Steps 1 and 2, with the values of the table. <!-- ev: win-attachment -->

```sh
ibmcloud is bare-metal-server-network-attachment-create "$BM_ID" \
  --interface-type vlan --vlan 100 --name pve-spike-guest3 \
  --vni-name pve-spike-guest3-vni --vni-subnet "$SUBNET_ID" \
  --vni-rip-address 10.250.4.214 --vni-rip-name pve-spike-guest3-rip \
  --vni-ais false --vni-ein true --vni-auto-delete true --vni-sgs "$SG_GUEST" \
  --allow-to-float false --output json
ibmcloud is virtual-network-interface pve-spike-guest3-vni --output json | jq -r '"\(.name) \(.mac_address) \(.primary_ip.address)"'
```

## Step 2: Write the answer file

Windows cannot install without a keyboard unless you give it an answer file. Create a file `Autounattend.xml` that:

- loads the VirtIO storage driver from the VirtIO ISO (`vioscsi\2k22\amd64`), so Setup can see the virtual disk, and the network driver (`NetKVM\2k22\amd64`);
- partitions the disk (100 MB system partition, the rest for `C:`) and installs the image named `Windows Server 2022 SERVERSTANDARD`, which is the edition with the desktop;
- sets the computer name and the Administrator password;
- at the first sign-in, installs the VirtIO tools from `virtio-win-gt-x64.msi`, sets the static address `10.250.4.214/24` with gateway `10.250.4.1` and DNS `161.26.0.7` on the interface named `Ethernet`, and turns on Remote Desktop.

Put a strong password in the file and keep a copy outside the file. Windows has no cloud-init, so the guest needs the static address from the file. Write the file with a text editor, or with Microsoft's Windows System Image Manager, from [the unattend reference for Windows Setup](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/); the settings that the test file used are the four above, and the file itself was not kept. Save it as `/root/ans/Autounattend.xml` on the host. <!-- ev: win-answer-file -->

Run on the host. Build an ISO from the folder that holds the file:

```sh
mkdir -p /root/ans
genisoimage -quiet -J -r -V ANSWER -o /var/lib/vz/template/iso/win-answer.iso /root/ans
```

> **Attention:** the answer file holds the Administrator password in plain text. Delete the file and the ISO after the install (Step 4).

## Step 3: Create the VM and install Windows

Run on the host. The VM uses the BIOS firmware (`seabios`), a 60 GB VirtIO SCSI disk, 8 GiB of memory and 4 cores. The network card uses the MAC address of Step 1. The Windows ISO, the VirtIO ISO and the answer ISO are three CD-ROM drives. <!-- ev: win-vm -->

```sh
qm create 9102 --name pve-test-win --memory 8192 --cores 4 --cpu x86-64-v2-AES --ostype win11 \
  --machine pc --bios seabios --scsihw virtio-scsi-single \
  --net0 virtio=02:00:0F:DE:13:FC,bridge=vmbr0,tag=100 --agent enabled=1 --vga std \
  --scsi0 local:60,format=qcow2 \
  --ide2 local:iso/Win2022_SERVER_EVAL_x64FRE_en-us.iso,media=cdrom \
  --ide3 local:iso/virtio-win.iso,media=cdrom \
  --sata0 local:iso/win-answer.iso,media=cdrom --boot "order=ide2;scsi0"
qm start 9102
```

Setup ran without input. The guest answered ping on `10.250.4.214` about 9 minutes after the start, and port 3389 (Remote Desktop) was open. <!-- ev: win-install -->

To watch the screen, run `echo "screendump /tmp/s.ppm" | qm monitor 9102` on the host and open the file.

## Step 4: Remove the install media

Remove the answer ISO first, because it holds the password. Then remove the other two. Power-cycle the VM after you detach a drive: a running VM keeps a drive that it had at start, even after you delete the file behind it. Veeam asks the host for the VM's drives, and a deleted file makes the backup fail with `Failed to map disks` (Step 5). <!-- ev: win-media -->

```sh
qm set 9102 --boot order=scsi0 --delete ide2,ide3,sata0 --onboot 1
qm stop 9102 && qm start 9102
unlink /var/lib/vz/template/iso/win-answer.iso
unlink /root/ans/Autounattend.xml
```

In the web interface, the Hardware page of VM `9102 (pve-test-win)` then lists one disk and one network card, and no CD-ROM drive.

![The Proxmox VE Hardware page of VM 9102 pve-test-win: 8 GiB memory, 4 cores, SeaBIOS, a VirtIO SCSI single controller, a 60 GB disk on local and a VirtIO network device with VLAN tag 100](../images/console/proxmox-vm-9102-hardware.jpg)

Figure 1. The hardware of the Windows guest after Step 4.

`qm shutdown` timed out because the QEMU guest agent was not running in the guest (see Limits at the end of this page), so the test used `qm stop`.

## Step 5: Back up the guest with Veeam

In the Veeam console, open the job `pve-spike-job`, choose Edit, and on the Virtual Machines page click Add and pick `pve-test-win`. Keep the other pages as they are and click Finish. Then select the job and click Start. The first run of the new VM is a full backup. <!-- ev: win-backup -->

The job finished with `Success` in 3 minutes 3 seconds. The Windows guest was a full backup: 9.4 GB of its 60 GB disk was read, at 290 MB/s, through the worker in HotAdd mode. The slowest part was the target, the NFS repository. The session transferred 5.7 GB for both VMs.

![The Veeam job list with pve-spike-job selected and the finished session: 90 GB processed, 9.6 GB read, 5.7 GB transferred, Success 2](../images/veeam/veeam-windows-backup-success.png)

Figure 2. The session of the first backup that included the Windows guest.

![The Veeam statistics window for pve-test-win showing the full backup and its load figures](../images/veeam/veeam-windows-per-vm-statistics.png)

Figure 3. The statistics of `pve-test-win`.

Two earlier runs failed for reasons on the host:

- `No suitable authentication method found (publickey)`: the Veeam server and the worker log in to the host with a password, and the key-only SSH setting of the patching tutorial blocked them. The cause was found in the plug-in log. See Step 3 of the patching tutorial for the fix. <!-- ev: win-ssh -->
- `Failed to map disks`: the running VM still had the deleted answer ISO attached (Step 4). A power cycle fixed it. <!-- ev: win-map-disks -->

## Step 6: Restore the guest to a new VM

In the Veeam console, open Home, Backups, Disk, right-click `pve-test-win`, and choose Restore entire VM. Restore to a new location: host `10.250.4.200`, storage `local`, name `pve-test-win-r1`. Leave "Power on target VM after restoring" clear: the copy would otherwise start with the same address as the original. <!-- ev: win-restore -->

The restore finished with `Success` in 2 minutes 27 seconds, in HotAdd mode. The host created VM 102 with a new MAC address and no VLAN tag, so it cannot reach the VPC network until you set them.

![The Veeam restore session of pve-test-win, finished with Success](../images/veeam/veeam-windows-restore-success.png)

Figure 4. The restore session.

Run on the host. Start the copy, wait about 100 seconds, and take a screenshot. <!-- ev: win-restore-boot -->

```sh
qm start 102
```

The copy booted to the Windows sign-in screen.

![The Windows Server sign-in screen of the restored VM, with the text Press Ctrl+Alt+Delete to unlock](../images/proxmox-windows-restored-lock-screen.png)

Figure 5. The restored VM.

## Limits

- The Summary page of the VM shows no addresses under IPs, because Proxmox VE reads them through the guest agent.

  ![The Proxmox VE Summary page of VM 9102 pve-test-win: status running, 4 CPUs, 60 GiB boot disk and an empty IPs entry](../images/console/proxmox-vm-9102-summary.jpg)

  Figure 6. The Summary page of the Windows guest, with no IPs.

- The QEMU guest agent never ran in the guest, even after installing the VirtIO tools and restarting. Veeam backed the guest up without it, so the backup is not application-consistent. The cause is not known. <!-- ev: gap-win-agent -->
- Instant Recovery and a file restore of the Windows guest were not tested.
- The evaluation licence of Windows Server 2022 lasts 180 days.

## Next steps

- [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md)
- [Back up a Proxmox VE VM with Veeam on VPC](03-backing-up-proxmox-ve-on-vpc-with-veeam.md)
- Clean up: `qm stop 9102 && qm destroy 9102`, delete the restored VM with `qm destroy 102`, and delete the attachment with `ibmcloud is bare-metal-server-network-attachment-delete "$BM_ID" pve-spike-guest3 -f`. Remove the evaluation ISO if you no longer need it. The server bills by the hour until you delete it.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
