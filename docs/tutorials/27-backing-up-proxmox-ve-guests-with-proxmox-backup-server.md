# Back up Proxmox VE guests with Proxmox Backup Server

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Install Proxmox Backup Server on a VSI in the VPC, add it as storage to a Proxmox VE cluster, back up guests, restore one, and restore a single file.

By the end, a 30 GiB guest has a first backup (109 seconds in the test) and a second backup (2 seconds in the test), a restore to a new guest returns identical data, and you can compare the result with Veeam.

![Proxmox Backup Server for a Proxmox VE cluster. Flow: Guest, 30 GiB to Proxmox Backup Server (backup); Proxmox Backup Server to Datastore; Proxmox Backup Server to Restored guest (restore); Security group to Proxmox Backup Server (allows). Numbered items: 1, A restore to a new guest returns identical data; 2, The PBS server runs on a VSI in the VPC; 3, The datastore holds the backup chunks; 4, A rule opens the PBS port.](../images/27-backing-up-proxmox-ve-guests-with-proxmox-backup-server.drawio.svg)

[Download the diagram](../images/27-backing-up-proxmox-ve-guests-with-proxmox-backup-server.drawio.svg) to open and edit it in draw.io.

The diagram shows the Proxmox Backup Server on a VSI, the cluster that stores backups on it, and the restore to a new guest. Bold items are what this page creates; grey items are what is already in place.

1. A restore to a new guest returns identical data
2. The PBS server runs on a VSI in the VPC
3. The datastore holds the backup chunks
4. A rule opens the PBS port

## Terms used in this page

Terms such as bridge and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Proxmox Backup Server (PBS)**: Proxmox's own backup server. It stores backups in chunks and keeps only chunks it does not have yet.
- **Datastore**: the directory on the PBS server that holds the backups.
- **Dirty bitmap**: a record that QEMU keeps of the disk blocks that changed since the last backup, so that an incremental backup reads only those blocks.

## Before you begin

- Complete [Add a third host and three Ceph monitors](24-adding-a-third-host-and-three-ceph-monitors.md), or have any Proxmox VE 9 cluster with a guest to back up.
- A VSI in the same VPC as the hosts, with Debian 13, 4 GB of memory or more and enough free disk for your backups (the tested VSI had `bx2-2x8` and 89 GB free). The tested VSI already existed, so the only new IBM Cloud resource was one security group rule.
- On the VSI, a user with `sudo`. The tested VSI refused root login over SSH.
- The values that this page uses, each written in angle brackets in the commands. Decide them first:

| Placeholder | Meaning |
|---|---|
| `<pbs-address>` | The private address of the PBS VSI |
| `<vpc-range>` | The VPC address range that holds the hosts, for example `10.250.0.0/16` |
| `<helper-security-group>` | The security group of the PBS VSI |
| `<datastore>` | The datastore name on PBS, also used as the storage name in Proxmox VE (the test used `pbs-spike`) |
| `<guest-id>` | The ID of the guest to back up (the test used `9100`, a 30 GiB disk on local ZFS) |
| `<new-guest-id>` | An unused ID for the restored guest (the test used `9601`) |
| `<backup-time>` | The time stamp of the backup to restore, read from `pvesm list <datastore>` in Step 4 |
| `<fingerprint>` | The certificate fingerprint that Step 1 prints |

## Step 1: Install Proxmox Backup Server

Run on the VSI. Add the Proxmox repository `pbs-no-subscription` for Debian `trixie`, with the archive keyring, then install the package. Take the keyring address and its checksum from the "Package Repositories" page of the [Proxmox Backup Server documentation](https://pbs.proxmox.com/docs/), and compare the checksum before you trust the key:

```sh
sudo wget https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg -O /usr/share/keyrings/proxmox-archive-keyring.gpg
sha256sum /usr/share/keyrings/proxmox-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/proxmox-archive-keyring.gpg] http://download.proxmox.com/debian/pbs trixie pbs-no-subscription" | sudo tee /etc/apt/sources.list.d/pbs.list
sudo apt update
sudo apt install proxmox-backup-server
```

The install takes about 2 minutes. The tested version was 4.2.14-1, with about 5 GB of dependencies. PBS checks the login `root@pam` against the root account of the VSI. Give that account a long random password and keep it in a password store; for more than a lab, create a separate PBS user instead.

Create the datastore on the root disk:

```sh
sudo proxmox-backup-manager datastore create <datastore> /var/lib/<datastore>-store
sudo proxmox-backup-manager cert info | grep -i fingerprint
```

The second command prints the fingerprint of the server certificate, which the hosts need in Step 3. Copy it as `<fingerprint>`. <!-- ev: pbs-install -->

## Step 2: Open the PBS port

The hosts reach PBS on TCP port 8007. Add an inbound rule to the VSI's security group, limited to the VPC range that holds the hosts:

```sh
ibmcloud is security-group-rule-add <helper-security-group> inbound tcp --port-min 8007 --port-max 8007 --remote <vpc-range>
```

The security group of the hosts must allow outbound traffic to the PBS address. The tested group allowed all outbound traffic.

To open the PBS web interface from your workstation, add a second rule for the address that the VPC shows for your admin VPN, written `<admin_vpn_address>` here (use your own), which is outside `<vpc-range>`. Without it the browser reports that the site cannot be reached, while the hosts still back up. <!-- ev: pbs-rule -->

![The rules of the security group pve-spike-sg-helper in the IBM Cloud console: inbound TCP rules for ports 8080, 5403 and 22, and two rules for port 8007, one from 10.250.0.0/16 and one from the admin VPN address; one outbound rule that allows all traffic](../images/console/ibm-helper-security-group-rules.jpg)

*Figure 1. The rules of the PBS server's security group.*

## Step 3: Add PBS as storage

Run on one host. The storage entry is stored in the cluster configuration, so all hosts see it:

```sh
pvesm add pbs <datastore> --server <pbs-address> --datastore <datastore> \
  --username root@pam --password <password> --fingerprint <fingerprint>
pvesm status
```

`pvesm status` lists `<datastore>` as `pbs` and `active`, with the size of the VSI disk. <!-- ev: pbs-storage -->

## Step 4: Back up guests

Run on the host that holds the guest. Run the backup twice, to see the first full read and then the incremental one:

```sh
vzdump <guest-id> --storage <datastore> --mode snapshot
vzdump <guest-id> --storage <datastore> --mode snapshot
```

In the test, the first run read 30 GiB, found that 20.12 GiB (67%) were zeroes and reused 24.15 GiB (80%) of the chunks that PBS already had. It transferred the guest in 108 seconds, at 284 MiB/s. The second run used the dirty bitmap, read 52 MiB and finished in 2 seconds, with 99% of the data reused. A 10 GiB guest on Ceph took 6 seconds the first time and 2 seconds the second time. List the backups and note the time stamp of the second one:

```sh
pvesm list <datastore>
``` <!-- ev: pbs-backup -->

![The Backups tab of the storage pbs-spike in the Proxmox VE web interface: five backups of the guests 9101, 9501 and 9100, format pbs-vm, none encrypted, verify state None](../images/console/proxmox-pbs-backups.jpg)

*Figure 2. The five backups in the PBS storage, seen from Proxmox VE.*

![The Content tab of the datastore pbs-spike in the Proxmox Backup Server web interface: the groups vm/9100 with 2 backups, vm/9101 with 1 and vm/9501 with 2, owner root@pam, not encrypted](../images/console/pbs-datastore-content.jpg)

*Figure 3. The same backups in the PBS web interface.*

## Step 5: Restore to a new guest

Restore the second backup of the guest to a new guest and take its network card out, so that it cannot clash with the address of the running guest. Use the storage that holds the guest disks (the test used `local-zfs`):

```sh
qmrestore <datastore>:backup/vm/<guest-id>/<backup-time> <new-guest-id> --storage local-zfs --unique 1
qm set <new-guest-id> --name pbs-restored --delete net0,ipconfig0 --onboot 0
```

In the test the disk image restored in 40.3 seconds, at 762 MB/s, and the guest stayed stopped. To compare the data without starting it, mount the guest's first partition read-only on the host, as in [Back up a two-host Proxmox VE cluster with Veeam](19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md), and compare the SHA-256 hashes of a few files (for example `/etc/os-release` and a marker file that you wrote before the second backup) with the same files in the running guest. The test hashes were identical. <!-- ev: pbs-restore -->

## Step 6: Restore one file

Run on the host. `proxmox-file-restore` lists and extracts files from a VM backup without restoring the guest:

```sh
proxmox-file-restore list vm/<guest-id>/<backup-time> /root --repository root@pam@<pbs-address>:<datastore>
proxmox-file-restore extract vm/<guest-id>/<backup-time> /root/<file> /tmp/restored --repository root@pam@<pbs-address>:<datastore>
```

The listing of the guest's partitions and of `/root` took about 2 seconds in the test. The extracted file had the same hash as the original. Use a file that exists in the guest. The target `/tmp/restored` is a directory that holds the file. The command `proxmox-backup-client catalog` does not apply to VM backups. <!-- ev: pbs-file-restore -->

## Step 7: Measure the client

Run on a host:

```sh
proxmox-backup-client benchmark --repository root@pam@<pbs-address>:<datastore>
```

In the test the upload over TLS from a host in `eu-de-1` to the VSI ran at 448.72 MB/s. Hashing ran at 1931 MB/s, compression at 583 MB/s, decompression at 908 MB/s, verification at 639 MB/s and AES-256-GCM at 11,344 MB/s. The upload is the limit for the first backup of a guest that is mostly data. <!-- ev: pbs-benchmark -->

## Compare with Veeam

| | Proxmox Backup Server | Veeam, tutorials 3 and 19 |
|---|---|---|
| Servers needed | The VSI that runs PBS | A Windows server with Veeam, and a worker VM on every host |
| Install | One package from the Proxmox repository, about 8 steps | The Veeam server, the Proxmox plug-in, a worker per host and security group rules |
| Start a backup | `vzdump` or the Proxmox web interface | The Veeam console or its job schedule |
| Second backup of an idle guest | 2 seconds, from the dirty bitmap | 2 minutes 37 seconds for 200 MB of new data in tutorial 3 |
| File restore | `proxmox-file-restore`, 2 seconds to list | The Veeam file restore wizard |
| Guest that moves hosts | Not tested | Failed in tutorial 19 |

The two tools were tested on different disks and sizes, so the times show the way each tool works and not a fair race.

## Next steps

- [Back up a two-host Proxmox VE cluster with Veeam](19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md)
- The PBS server, its datastore, the security group rules and the restored guest occupy resources. Remove them when you finish: `qm destroy <new-guest-id>`, the storage with `pvesm remove <datastore>`, the package on the VSI (`sudo apt purge proxmox-backup-server`) and the datastore directory, and each security group rule with `ibmcloud is security-group-rule-delete <group> <rule-id>`.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox Backup Server documentation](https://pbs.proxmox.com/docs/)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
