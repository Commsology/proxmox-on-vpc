# Why does Veeam fail for a Proxmox guest that moved hosts?

<!-- evidence: executed where=a lab account date=2026-11-20 -->

A Veeam backup job reports `Failed` for one Proxmox VE guest after you moved it to another host of the cluster. The other guests of the job succeed.

![A Veeam job that fails for a guest that moved hosts. Flow: Veeam server to Host 1 (job); Guest that moved to Host 2 (now runs on). Numbered items: 1, The job fails for the guest that moved to host 2.](../images/04-why-veeam-fails-for-a-proxmox-guest-that-moved-hosts.drawio.svg)

[Download the diagram](../images/04-why-veeam-fails-for-a-proxmox-guest-that-moved-hosts.drawio.svg) to open and edit it in draw.io.

The diagram shows the Veeam job, the host the guest moved to, and the rescan that makes Veeam see the move. Bold items are the parts this page describes; grey items are the surrounding context.

1. The job fails for the guest that moved to host 2

## What's happening

The job `pve-cluster-job` has guests on two hosts. After a guest moves with `qm migrate`, the next run of the job fails for that guest only. The log of the job on the Veeam server shows the request that Veeam sent and the answer:

```text
GET https://10.250.4.200:8006/api2/json/nodes/pve-spike-01/qemu/9302/config
code: 500 - Configuration file 'nodes/pve-spike-01/qemu-server/9302.conf' does not exist
```

After a rescan, the log shows `Failed to find the VM pve-vx-02` before the backup starts. The same failure happened in the other direction, with both hosts registered and a worker on each host: Veeam asked the second host for a guest that was no longer there. <!-- ev: moved-guest-error -->

## Why it's happening

Veeam stored the host that held the guest when you added it to the job, and it asks that host for the guest's configuration. After the move, the guest's configuration file is under the other host in `/etc/pve/nodes`, so the old host answers with an error. A rescan of the server and registering both hosts did not change that. In these tests Veeam did not look for the guest on the other host. <!-- ev: rescan-rerun -->

## How to fix it

No fix was found. Two things are known to work:

1. Move the guest back to the host where the job expects it before the job runs.
2. Restore from an earlier backup: the restore points taken before the move stay usable. A restore of one onto each host was tested in [Back up a two-host Proxmox VE cluster with Veeam](../tutorials/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md).

Two ways round the failure have not been run: removing the guest from the job and adding it again after the move, and a job that selects the whole cluster or a folder instead of single guests. Run one of these before you rely on Veeam for guests that move, for example because of high availability.

## Next steps

- [Back up a two-host Proxmox VE cluster with Veeam](../tutorials/19-backing-up-a-two-host-proxmox-ve-cluster-with-veeam.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
