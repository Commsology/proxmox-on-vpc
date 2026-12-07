# Tear down the Proxmox VE lab on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Remove every resource of the Proxmox VE lab, from three bare metal servers to the last security group, in an order VPC accepts, and prove none is left.

By the end, an account search for the lab prefix finds nothing, the Veeam server holds no object of the lab, and the shared security groups have lost the 15 rules that the lab added. The test took about an hour, and about 4 minutes of that was the VPC deleting servers.

> **Attention:** these commands delete servers, file shares and networks, and a deleted bare metal server cannot be recovered. Run each command on a list you have read first, and compare the list with the ledger.

![The order that removes every Proxmox VE lab resource. Flow: Workstation to Veeam objects (ibmcloud CLI); Veeam objects to VSIs and file shares; VSIs and file shares to Bare metal servers; Bare metal servers to Network, security groups,; Network, security groups, to ibmcloud resource search (finds nothing). Numbered items: 1, Veeam objects and added security group rules are removed; 2, VSIs and file shares are deleted; 3, Bare metal servers are stopped and deleted; 4, The network, security groups, key and prefixes are deleted.](../images/10-tearing-down-the-proxmox-ve-lab-on-vpc.drawio.svg)

[Download the diagram](../images/10-tearing-down-the-proxmox-ve-lab-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows the six removal stages, in order, and the account search that proves nothing is left. Bold items are what this page creates; grey items are what is already in place.

1. Veeam objects and added security group rules are removed
2. VSIs and file shares are deleted
3. Bare metal servers are stopped and deleted
4. The network, security groups, key and prefixes are deleted

## Terms used in this page

Terms such as VNI, reserved IP and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Ledger**: the file `state/ledger.tsv`. Each line holds the type, name, id and time of a resource at the moment the lab created it.
- **Lab prefix**: `pve-spike`. Every resource that the lab created has a name that starts with it.
- **Shared object**: an object that other people use and that the lab only added to, such as the Veeam server's security group.
- **Account search**: the command `ibmcloud resource search`, which lists resources of all types by name in one call.

## Before you begin

- Save what you need. Deleting the servers deletes every guest on them and their disks, including the Ceph data. The lab kept its evidence in the repository, so nothing else was copied.
- Set the account, region and resource group, and check them. A wrong target deletes the wrong resources.

  ```sh
  ibmcloud target -r eu-de -g <resource-group>
  ibmcloud target
  ```

- Delete only what the ledger and the lab prefix list. Never delete an object with another prefix.
- Ask the other teams that use the Veeam server, and any other project in the VPC, for permission before you start, and tell them when you are done. In the test, one project said that its subnets used one of the lab's public gateways. It removed them first, and the API then showed only the lab's subnets on the gateway before the gateway was deleted.
- Write down the account search of the resources before you delete anything:

  ```sh
  ibmcloud resource search 'name:pve-spike*' --output json | jq -r '.items[]|.type+" "+.name' | sort
  ```

  The lab had 39 resources: 3 bare metal servers, 2 VSIs, 2 file shares, 3 subnets, 2 public gateways, 3 floating IPs, 18 virtual network interfaces, 4 security groups, 1 routing table and 1 key. The search does not list address prefixes, and the run found 3 more of those in Step 6. <!-- ev: inventory -->
- Placeholders used on this page: `<resource-group>` is your resource group; `<veeam-server-security-group>` is the security group of the Veeam server; `<mount-server-security-group>` is the security group of the Linux mount server.

## Step 1: Remove the lab's objects from Veeam

Do this first, while the hosts still exist, because Veeam deletes its worker VMs through the hosts. The console showed these objects with the filter `pve-`:

![The Veeam console job list filtered by pve-: the jobs pve-cluster-job and pve-spike-job, both Proxmox VE Backup, stopped](../images/veeam/veeam-teardown-before.png)

*Figure 1. The lab's jobs before the clean-up.*

In the Veeam console:

1. Open Home, Jobs, Backup. Delete the jobs `pve-cluster-job` and `pve-spike-job`.
2. Open Home, Backups, Disk and Disk (Orphaned). Right-click each backup of the lab and choose Delete from disk. They were `pve-test-01`, `pve-test-win`, `pve-repl-01`, `pve-vx-01` and `pve-vx-02`, with 9 restore points. The backups of `pve-cluster-job` sat under Disk (Orphaned) after the job was deleted.
3. Open Backup Infrastructure, Backup Proxies. Remove the workers `pve-spike-worker` and `pve-cluster-worker2`. On the hosts, `qm list` then no longer listed VMs 100 and 104.
4. Open Backup Infrastructure, Managed Servers, Proxmox VE. Remove the cluster `pve-spike` and the host `10.250.4.200`. Each removal ended with `Successfully removed the Proxmox VE node`.
5. Open the credentials list. Remove the saved credential `root` that is described "pve-spike root". The 11 other credentials stayed.

Leave every object of another project alone. After the clean-up, a read-only PowerShell query found no job, backup, restore point, worker, server or credential of the lab, and the objects of the other sessions were unchanged.

![The Veeam console job list filtered by pve: no job is listed](../images/veeam/veeam-teardown-after.png)

*Figure 2. The same filter after the clean-up.*

One failure happened. After the last worker was removed, the Inventory view of the Proxmox cluster in the console showed `Index was outside the bounds of the array` and then looped on `Server not found`. Restarting the console client only, with the Veeam services untouched, cleared it, and the servers were then removed in Managed Servers without an error. Remove the servers in Managed Servers, not in the Inventory view. <!-- ev: veeam -->

## Step 2: Remove the rules that the lab added to shared security groups

The lab added inbound rules to the Veeam server's group `<veeam-server-security-group>` (eight rules for the subnets `10.250.4.0/24` and `10.250.5.0/24`) and to the mount server's group `<mount-server-security-group>` (seven rules for NFS and Veeam mount ports). List the rules, compare them with the ledger ids and delete only the ids that match:

```sh
ibmcloud is security-group-rules <veeam-server-security-group>
ibmcloud is security-group-rule-delete <veeam-server-security-group> <rule-id> -f
ibmcloud is security-group-rule-delete <mount-server-security-group> <rule-id> -f
```

The live rules that had a lab address as their source and a ledger id were exactly 15, and each delete printed `Rule ... is deleted`. After that the five Veeam groups had no rule from the lab's ranges, and the rules of other projects were unchanged. <!-- ev: shared-rules -->

## Step 3: Delete the VSIs and the file shares

```sh
ibmcloud is instance-delete pve-spike-client-1 -f
ibmcloud is instance-delete pve-spike-helper -f
ibmcloud is share-mount-target-delete pve-spike-share-fast <target-id> -f
ibmcloud is share-delete pve-spike-share-fast -f
```

Each VSI deletion was accepted at once, and the VSIs were gone within a minute. Delete the mount target of each share before the share, and run the same two commands for `pve-spike-share-test`. <!-- ev: vsi-shares -->

## Step 4: Stop and delete the bare metal servers

A server bills until it is deleted, and a stopped server still bills. The first `bare-metal-server-delete` failed with `server_status_conflict: The bare metal server is not in STOPPED status`, so stop each server first with a hard stop and delete it when it shows `stopped`:

```sh
ibmcloud is bare-metal-server-stop <server-id> --type hard -f
ibmcloud is bare-metal-server-delete <server-id> -f
```

All three servers were `stopped` after about 40 seconds and showed `deleting` straight after the delete. The last one disappeared about 4 minutes after the first stop request. The network attachments went with the servers, and so did their VNIs, because the lab created them with automatic deletion. <!-- ev: servers -->

![The IBM Cloud console list of bare metal servers for VPC after the teardown: only two servers of another project remain](../images/console/ibm-bare-metal-after-teardown.jpg)

*Figure 3. The list of bare metal servers after the teardown. The lab's three servers are gone.*

## Step 5: Delete the network

Release the floating IP first, then delete one virtual network interface that did not delete automatically, the public gateways and the subnets:

```sh
ibmcloud is floating-ip-release pve-spike-guest2-fip -f
ibmcloud is virtual-network-interface-delete <vni-id> -f
ibmcloud is subnet-public-gateway-detach <subnet> -f
ibmcloud is public-gateway-delete <gateway> -f
ibmcloud is subnet-delete <subnet> -f
ibmcloud is vpc-routing-table-delete <vpc> <routing-table> -f
```

Three things were different from the plan:

- The floating IPs of the two public gateways were deleted together with the gateways. The account search found no floating IP afterwards.
- The first `subnet-delete` of the subnet `pve-spike-subnet-eu-de-1b` failed with `subnet_in_use_vni_exists`. A VNI named `pve-spike-float-vni` that the lab had created without automatic deletion was left in it. The paged list `ibmcloud is virtual-network-interfaces` did not show it, but the account search did, and its id came from there.
- The other two subnets deleted without a wait for the hardware quarantine of the deleted servers, about a minute after the last server was gone.

The routing table `pve-spike-rt` deleted without an error after its subnet was gone. The shared default routing table of the VPC held no route of the lab. <!-- ev: network -->

## Step 6: Delete the security groups, the key and the address prefixes

```sh
ibmcloud is security-group-rule-delete <group> <rule-id> -f
ibmcloud is security-group-delete <group> -f
ibmcloud is key-delete pve-spike-key -f
ibmcloud is vpc-address-prefix-delete <vpc> <prefix> -f
```

The groups `pve-spike-sg-host`, `-guest` and `-helper` referred to each other, and the delete failed with `This security group is referenced by another security group`. Delete the rules that name another lab group first, then the groups. `pve-spike-sg-guest` also failed once because of the leftover VNI of Step 5. The group `pve-spike-sg-share` deleted at once.

The account search does not list address prefixes. Three prefixes `pve-spike-prefix-eu-de-1`, `-eu-de-2` and `-eu-de-1b` were still in the VPC after everything else was gone, and `ibmcloud is vpc-address-prefixes` found them. <!-- ev: groups-prefixes -->

## Step 7: Prove that nothing is left

```sh
ibmcloud resource search 'name:pve*' --output json | jq '.items|length'
ibmcloud is vpc-address-prefixes <vpc> --output json | jq -r '.[]|select(.name|startswith("pve"))|.name'
ibmcloud is vpc-routing-tables <vpc>
```

The search printed `0`, the address prefix query printed nothing, and the VPC had only its default routing table. A second set of checks listed the servers, VSIs, shares, volumes, floating IPs, subnets, security groups, keys, public gateways, virtual network interfaces and images and found no name with `pve` in any of them. Last, the five Veeam security groups held no rule from `10.250.4.0/24` or `10.250.5.0/24`. <!-- ev: proof -->

## Clean up your workstation

The lab left files with secrets in the `state` folder of the repository: the root passwords of the hosts, the Windows administrator password, the PBS password and the lab SSH keys. They open nothing now, because the servers are gone. Delete them with `rm` when you no longer need them.

## Next steps

- [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md)
- Tell the other teams that use the Veeam server that you have finished.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
- [About file shares for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-about)
