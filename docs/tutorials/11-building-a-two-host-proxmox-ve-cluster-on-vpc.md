# Build a two-host Proxmox VE cluster on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Join a second Proxmox VE host in another zone to the first, share a VPC file share as storage, and live-migrate a running guest between the zones.

By the end, two hosts in `eu-de-1` and `eu-de-2` form one Proxmox VE cluster. A test guest whose disk is on a VPC file share moves from one host to the other while it runs, with 8 ms of downtime, and moves back.

![A two-host Proxmox VE cluster with a shared file share. Flow: Proxmox VE host 1 to Proxmox VE host 2 (cluster link); Proxmox VE host 1 to VPC file share (NFS); Proxmox VE host 2 to VPC file share (NFS); VPC file share to Guest on shared storage (disk). Numbered items: 1, The VPC file share holds the guest disk for both hosts; 2, A guest moves between the zones while it runs; 3, The second host in zone eu-de-2 joins the cluster.](../images/11-building-a-two-host-proxmox-ve-cluster-on-vpc.drawio.svg)

[Download the diagram](../images/11-building-a-two-host-proxmox-ve-cluster-on-vpc.drawio.svg) to open and edit it in draw.io.

The diagram shows two hosts in two zones, the cluster link between them and the VPC file share that both hosts use as storage. Bold items are what this page creates; grey items are what is already in place.

1. The VPC file share holds the guest disk for both hosts
2. A guest moves between the zones while it runs
3. The second host in zone eu-de-2 joins the cluster

## Terms used in this page

Terms such as bridge, VNI and reserved IP are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Cluster**: two or more Proxmox VE hosts that share one configuration and one web interface.
- **Corosync**: the service that keeps the hosts' view of the cluster in agreement and decides whether the cluster has a quorum.
- **Quorum**: the number of hosts that must be reachable for the cluster to accept changes. In a two-host cluster the quorum is 2.
- **Live migration**: moving a running guest to another host without stopping it.
- **File share**: an NFS storage volume that a VPC provides. This page uses the `dp2` profile, which is zonal.
- **Root squash**: the file share's rule that treats the host's `root` user as an ordinary user with ID 65534.
- **Helper**: the VSI from part 1 of the install that serves the boot files.

## Before you begin

- Complete [Install Proxmox VE on VPC bare metal, part 1: the server](01-installing-proxmox-ve-on-vpc-bare-metal.md). It leaves the host `pve-spike-01` at `10.250.4.200` in `eu-de-1`, the helper, and the security groups.
- Set `VPC_ID`, `KEY_ID`, `SG_HOST`, `SG_HELPER` and `HELPER_IP` on your workstation, as part 1 does. The steps use these values.

| Value | Example |
|---|---|
| First host, zone | `pve-spike-01`, `eu-de-1`, `10.250.4.200` |
| Second host, zone, subnet | `pve-spike-02`, `eu-de-2`, `10.250.5.0/24` |
| Second host address | `10.250.5.200` |
| File share, mount target address | `pve-spike-share`, `10.250.4.221` |
| Server profile | `mx3d-metal-16x128` for the second host |

The second host bills by the hour from the moment its order is accepted. The profile `mx3d-metal-16x128` costs about 4.26 USD an hour.
- Placeholders used on this page: `<resource-group>` is your resource group.

## Step 1: Create the subnet in the second zone

Run on your workstation. A subnet lies in one zone, so the second zone needs its own address prefix, subnet and public gateway. The gateway gives the host outbound internet access for packages. The last command lets the second host's address reach the helper on port 8080, where the installer fetches its answer file.

```sh
ibmcloud is vpc-address-prefix-create pve-spike-prefix-eu-de-2 "$VPC_ID" eu-de-2 10.250.5.0/24
Z2_SUBNET_ID=$(ibmcloud is subnet-create pve-spike-subnet-eu-de-2 "$VPC_ID" --zone eu-de-2 \
  --ipv4-cidr-block 10.250.5.0/24 --resource-group-name <resource-group> --output json | jq -r .id)
PGW2_ID=$(ibmcloud is public-gateway-create pve-spike-pgw-eu-de-2 "$VPC_ID" eu-de-2 \
  --resource-group-name <resource-group> --output json | jq -r .id)
ibmcloud is subnet-update "$Z2_SUBNET_ID" --pgw "$PGW2_ID" --output json | jq -c '{name,pgw:.public_gateway.name}'
ibmcloud is security-group-rule-add "$SG_HELPER" inbound tcp --remote 10.250.5.200 --port-min 8080 --port-max 8080
```

The `jq` command prints `{"name":"pve-spike-subnet-eu-de-2","pgw":"pve-spike-pgw-eu-de-2"}`.

## Step 2: Order the second server

The order for the profile `mx3-metal-16x128` in `eu-de-2` returned `failed` with the reason `cannot_start_capacity`. The profile `mx3d-metal-16x128` was accepted in `eu-de-2`. It has one 480 GB boot disk and four 7 TB data disks, and the installer of the install tutorial names the disk by device name. On this profile the installer used `nvme0n1`, a 7 TB data disk, and left the 480 GB boot disk `nvme4n1` unused. Name the disk with `disk-list`, and read the disk names with `lsblk` after the install if you want the boot disk instead. <!-- ev: bm02-order -->

Run on the helper. Create the answer file for the second host, named for the address that the server asks from. The helper's server script picks the answer file by the address of the server that asks. Copy the answer file from part 1, keep its password hash and key, and change four settings: `fqdn` becomes `pve-spike-02.lab.local`, the line `filter.DEVNAME` is deleted, the line `disk-list = ["nvme0n1"]` is added in the `[disk-setup]` section, and the web hook address ends in `/postinst-02` in place of `/postinst`.

```sh
cd /srv/pve
sudo cp answer.toml answer-10.250.5.200.toml
sudo nano answer-10.250.5.200.toml
sudo proxmox-auto-install-assistant validate-answer answer-10.250.5.200.toml
```

The validation prints `The answer file was parsed successfully, no errors found!`.

The script from part 1 serves only `answer.toml` and swaps only `boot.ipxe`. Change it so that it serves the answer file named for the client address when that file exists, and so that a post to `/postinst-02` swaps `boot-02.ipxe`. First create the boot file for the second host from the first host's file. Then replace the two blocks of the script's `do_POST` method and restart the script:

```sh
sudo cp /srv/pve/boot-install.ipxe /srv/pve/boot-02.ipxe
sudo python3 - <<'PYEOF'
p = "/root/pve-spike-server.py"
s = open(p).read()
s = s.replace('''        if self.path.startswith("/postinst"):
            shutil.copy(f"{ROOT}/boot-local.ipxe", f"{ROOT}/boot.ipxe")''', '''        if self.path.startswith("/postinst"):
            target = "boot-02.ipxe" if self.path.startswith("/postinst-02") else "boot.ipxe"
            shutil.copy(f"{ROOT}/boot-local.ipxe", f"{ROOT}/{target}")''')
s = s.replace('''        ans = f"{ROOT}/answer.toml"''', '''        ans = f"{ROOT}/answer-{self.client_address[0]}.toml"
        if not os.path.exists(ans):
            ans = f"{ROOT}/answer.toml"''')
open(p, "w").write(s)
PYEOF
sudo pkill -f pve-spike-server.py
sudo sh -c 'nohup python3 /root/pve-spike-server.py > /var/log/pve-spike/server.out 2>&1 < /dev/null &'
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/boot-02.ipxe
```

The last command prints `200`. The server now answers the second host with `answer-10.250.5.200.toml` and, when the installer posts to `/postinst-02`, switches `boot-02.ipxe` to `boot-local.ipxe`. Check the helper log after the order in the next block.

Run on your workstation. Order the server in `eu-de-2` with the reserved address `10.250.5.200`:

```sh
cat > user-data-02.ipxe <<EOF
#!ipxe
:retry_dhcp
dhcp || goto retry_dhcp
sleep 2
chain http://${HELPER_IP}:8080/boot-02.ipxe
EOF
BM2_ID=$(ibmcloud is bare-metal-server-create --name pve-spike-bm-02 --zone eu-de-2 \
  --profile mx3d-metal-16x128 --image ibm-ipxe-20240326-amd64-1 --keys "$KEY_ID" \
  --user-data @user-data-02.ipxe \
  --pnac-name pci1-mgmt --pnac-vni-name pve-spike-bm-02-pci1-vni \
  --pnac-vni-subnet "$Z2_SUBNET_ID" --pnac-vni-sgs "$SG_HOST" \
  --pnac-vni-rip-address 10.250.5.200 --pnac-vni-rip-name pve-spike-bm-02-pci1-rip \
  --pnac-vni-ais false --pnac-allowed-vlans 100 \
  --enable-secure-boot false --resource-group-name <resource-group> --output json | jq -r .id)
```

Read the status with `ibmcloud is bare-metal-server "$BM2_ID" --output json | jq -c '{status,status_reasons}'`. The status was `pending` after the order and `running` after about 14 minutes. The helper's log then showed the requests for the kernel, the initial RAM disk, the ISO, `POST /answer` and `POST /postinst-02`. Log in as `root` with the key from part 1 and read the disks and the version:

```sh
ssh -i state/pve-spike-rsa root@10.250.5.200 'pveversion; lsblk -d -o NAME,SIZE; ping -c2 -q 10.250.4.200 | tail -1'
```

The output lists five NVMe disks and shows a round-trip time of about 1.1 ms to the first host. <!-- ev: bm02-install -->

The bare metal server list in the IBM Cloud console shows both hosts.

![The Bare metal servers list in the IBM Cloud console: pve-spike-bm-02, Running, profile mx3d-metal-16x128, reserved IP 10.250.5.200, and pve-spike-bm-01, Running, profile mx3-metal-16x128](../images/console/ibm-bare-metal-servers-two-hosts.jpg)

*Figure 1. The two hosts of the cluster in the IBM Cloud console.*

## Step 3: Bring the second host to the first host's version

Run on the second host as `root`. The ISO installs the version it was built with, and the first host had been upgraded since. A cluster expects the same version on every host. The host has only the enterprise repositories, which need a subscription, so enable the `pve-no-subscription` repository as on the first host, disable the enterprise ones and upgrade.

```sh
cat > /etc/apt/sources.list.d/pve-no-subscription.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
for f in ceph pve-enterprise; do echo "Enabled: no" >> /etc/apt/sources.list.d/$f.sources; done
apt-get update -qq && DEBIAN_FRONTEND=noninteractive apt-get -y -qq dist-upgrade -o Dpkg::Options::=--force-confold
pveversion
```

The version before the upgrade was `pve-manager/9.2.2`, and after it `pve-manager/9.2.32`. The first host ran `9.2.31`. <!-- ev: bm02-upgrade -->

## Step 4: Create the cluster and join the second host

Run the first command on the first host. It creates a cluster named `pve-spike` and sets the cluster link to the host's address in the VPC.

```sh
pvecm create pve-spike --link0 10.250.4.200
```

The command prints `Writing corosync config to /etc/pve/corosync.conf`. The first `pvecm status` right after it printed `Cannot initialize CMAP service`, and eight seconds later it showed `Nodes: 1` and `Quorate: Yes`.

The join logs in to the first host over SSH. Password login is off on the first host after the hardening tutorial, so the join needs a key. Run on the second host. Create a key, and on the first host add its public key to `/root/.ssh/authorized_keys`. Then join:

```sh
ssh-keygen -q -t ed25519 -N '' -f /root/.ssh/id_ed25519
cat /root/.ssh/id_ed25519.pub        # append this line to /root/.ssh/authorized_keys on the first host
pvecm add 10.250.4.200 --use_ssh --link0 10.250.5.200
```

Without a key stored on the second host, the first attempt of `pvecm add` ended with `unable to copy ssh ID: exit code 1`. With the key, the command ends with `successfully added node 'pve-spike-02' to cluster.` Check the cluster on either host:

```sh
pvecm status | grep -E 'Nodes|Quorate|Expected'
corosync-cfgtool -n | head -8
```

The output shows `Nodes: 2`, `Quorate: Yes`, `Expected votes: 2`, and the link from `10.250.4.200` to `10.250.5.200` as `connected` with an MTU of 1397. A two-host cluster has a quorum of 2, so it stops accepting changes when either host is down. <!-- ev: cluster-join -->

In the Proxmox VE web interface, the Cluster page of the Datacenter lists both nodes with one vote each and their cluster link addresses.

![The Cluster page of the Proxmox VE Datacenter: cluster name pve-spike, 2 nodes, pve-spike-01 with link 10.250.4.200 and pve-spike-02 with link 10.250.5.200](../images/console/proxmox-cluster-two-nodes.jpg)

*Figure 2. The cluster `pve-spike` with its two nodes.*

## Step 5: Create the file share and add it as storage

Run on your workstation. The security group lets the hosts reach the share on NFS port 2049. A VPC file share applies root squash: the host's `root` writes as the user with ID 65534. A share created with the default owner `root` refused every write from the host with `Permission denied`, and the same share created with the owner `65534:65534` accepted them. Create the share with that owner. The `dp2` profile is zonal, so the share lies in `eu-de-1`. <!-- ev: share-squash -->

```sh
SG_SHARE=$(ibmcloud is security-group-create pve-spike-sg-share "$VPC_ID" \
  --resource-group-name <resource-group> --output json | jq -r .id)
ibmcloud is security-group-rule-add "$SG_SHARE" inbound tcp --remote "$SG_HOST" --port-min 2049 --port-max 2049
ibmcloud is security-group-rule-add "$SG_SHARE" outbound all --remote 0.0.0.0/0
SHARE_ID=$(ibmcloud is share-create --name pve-spike-share --zone eu-de-1 --profile dp2 \
  --size 100 --iops 600 --initial-owner-uid 65534 --initial-owner-gid 65534 \
  --resource-group-name <resource-group> --output json | jq -r .id)
ibmcloud is share-mount-target-create "$SHARE_ID" --transit-encryption none --access-protocol nfs4 \
  --subnet "$Z1_SUBNET_ID" --vni-name pve-spike-share-vni --vni-auto-delete true \
  --vni-rip-address 10.250.4.221 --vni-rip-auto-delete true --vni-rip-name pve-spike-share-rip \
  --vni-sgs "$SG_SHARE" --name pve-spike-share-mt --resource-group-name <resource-group> \
  --output json | jq -r .id
```

Set `Z1_SUBNET_ID` to the ID of `pve-spike-subnet-eu-de-1` before the last command. Read the mount path after about 20 seconds:

```sh
ibmcloud is share-mount-target "$SHARE_ID" <mount-target-id> --output json | jq -r .mount_path
```

The output has the form `10.250.4.221:/<share-path>`. Run on the first host. Add the share as cluster storage. A storage definition applies to every host in the cluster:

```sh
pvesm add nfs pve-share --server 10.250.4.221 --export /<share-path> \
  --content images,rootdir,iso --options vers=4.1
pvesm status
```

The status lists `pve-share` as `nfs` and `active`, with 100 GB. Both hosts mounted it, including the host in `eu-de-2`, and a 500 MiB write with `dd ... oflag=direct` ran at 40.8 MB/s on the first host and 40.7 MB/s on the second. <!-- ev: share-cross-zone -->

The Storage page of the Datacenter lists `pve-share` as shared NFS storage next to the two local storages.

![The Storage page of the Proxmox VE Datacenter: local (Directory, shared No), local-zfs (ZFS, shared No) and pve-share (NFS, shared Yes, path /mnt/pve/pve-share)](../images/console/proxmox-datacenter-storage-pve-share.jpg)

*Figure 3. The shared storage `pve-share`.*

## Step 6: Create a guest on the shared storage

Run on both hosts. The test guest is reached through an internal bridge, `vmbr1`, that exists on each host and has no physical port. The bridge keeps the test free of VPC addresses. Give the first host `192.168.77.1` and the second host `192.168.77.2`:

```sh
printf '\nauto vmbr1\niface vmbr1 inet static\n\taddress 192.168.77.1/24\n\tbridge-ports none\n\tbridge-stp off\n\tbridge-fd 0\n' >> /etc/network/interfaces
ifreload -a
```

Run on the first host. Import the Debian cloud image to the share, add a cloud-init drive that sets the user, the key and a fixed address, and start the guest. The image `/root/debian-13-genericcloud-amd64.qcow2` is the one that the guest tutorials use.

```sh
qm create 9200 --name pve-mig-01 --memory 1024 --cores 1 --net0 virtio,bridge=vmbr1 \
  --scsihw virtio-scsi-pci --serial0 socket --ostype l26 --agent 0
qm importdisk 9200 /root/debian-13-genericcloud-amd64.qcow2 pve-share --format qcow2
qm set 9200 --scsi0 pve-share:9200/vm-9200-disk-0.qcow2 --boot order=scsi0 \
  --ide2 pve-share:cloudinit --ciuser debian --sshkeys /root/mig-key.pub \
  --ipconfig0 ip=192.168.77.10/24
qm resize 9200 scsi0 10G
qm start 9200
```

The file `/root/mig-key.pub` holds your public SSH key. After about a minute the guest answers SSH from the first host on `192.168.77.10`. Start a counter inside the guest that writes the time every second, and note the boot time:

```sh
ssh debian@192.168.77.10 'nohup sh -c "while true; do date +%s >> /home/debian/tick; sleep 1; done" >/dev/null 2>&1 & uptime -s'
```

## Step 7: Move the guest between the zones

Run on the first host. The guest's disk is on the share that both hosts mount, so the migration sends only the guest's memory and device state:

```sh
qm migrate 9200 pve-spike-02 --online
```

The output ended with `average migration speed: 1.0 GiB/s - downtime 8 ms`, `migration finished successfully (duration 00:00:37)`, and `296.2 MiB VM-state` transferred. Check the guest from the second host:

```sh
qm list | grep 9200
ssh debian@192.168.77.10 'uptime -s; wc -l < /home/debian/tick'
```

The guest was `running` on the second host and reported the same boot time as before the move. The counter file had no gap longer than one second. Move it back from the second host with `qm migrate 9200 pve-spike-01 --online`. The return trip had a downtime of 5 ms and took 37 seconds. <!-- ev: live-migration -->

The guest in this page has no VPC address. A guest with its own VPC address, which is the pattern in the guest tutorials, keeps its address in the subnet of the zone where its VNI was created, so the address does not follow the guest to the other zone.

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- The second host bills by the hour, as does the file share. [Tear down the Proxmox VE lab on IBM Cloud VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) lists the resources in order; delete the second host, its VNI, the file share, its mount target and the second zone's subnet and gateway as well.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [About file shares for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-about)
- [Proxmox VE administration guide: virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
