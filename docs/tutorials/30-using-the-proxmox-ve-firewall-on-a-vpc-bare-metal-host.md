# Use the Proxmox VE firewall on a VPC bare metal host

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Turn on the Proxmox VE firewall for one host and one guest, allow only the traffic you need, and see what it blocks that a VPC security group allows.

By the end, port 9999 on a host is blocked although the security group allows it, SSH and the web interface still work, the cluster stays quorate, and a guest has its own rules for ping and SSH.

![The Proxmox VE firewall on a VPC bare metal host. Flow: Workstation to VPC security group (port 9999); VPC security group to Proxmox VE firewall; Proxmox VE firewall to Proxmox VE host; Proxmox VE host to Guest with its own. Numbered items: 1, Host rules block port 9999 though the security group allows it; 2, A guest has its own rules.](../images/30-using-the-proxmox-ve-firewall-on-a-vpc-bare-metal-host.drawio.svg)

[Download the diagram](../images/30-using-the-proxmox-ve-firewall-on-a-vpc-bare-metal-host.drawio.svg) to open and edit it in draw.io.

The diagram shows the VPC security group in front of the host, and the Proxmox VE firewall rules on the host and on a guest. Bold items are what this page creates; grey items are what is already in place.

1. Host rules block port 9999 though the security group allows it
2. A guest has its own rules

## Terms used in this page

Terms such as security group and VNI are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Datacenter firewall option**: the cluster-wide switch for the Proxmox VE firewall, kept in `/etc/pve/firewall/cluster.fw`. Nothing is filtered while it is off.
- **Host firewall**: the rules for traffic to one host, kept in `/etc/pve/nodes/<host>/host.fw`.
- **Guest firewall**: the rules for one guest, kept in `/etc/pve/firewall/<id>.fw`.

## Before you begin

- Complete [Check the network and firewall of a Proxmox VE cluster](22-checking-the-network-and-firewall-of-a-two-zone-cluster.md). It leaves the datacenter firewall off, with one rule disabled.
- A wrong rule can lock you out of the host, because the host has no console in the VPC. Test on one host only. Before you turn the firewall on, start a timer on that host that turns it off again:

```sh
NODE=$(hostname)
systemd-run --unit=fw-safety --on-active=600 sh -c "pve-firewall stop; sed -i 's/^enable: 1/enable: 0/' /etc/pve/nodes/$NODE/host.fw"
```

`NODE` is the host's name in the cluster. The test used the third host of the cluster built in [tutorial 11](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md) and extended in [tutorial 24](24-adding-a-third-host-and-three-ceph-monitors.md).

The timer runs once, after 10 minutes. Stop it with `systemctl stop fw-safety.timer` when the test works.

## Step 1: Write the host rules

Run on the host you test on. Open the host's rule file with `nano /etc/pve/nodes/$NODE/host.fw` and enter the rules in the next code block. Replace `<vpc_cidr>` with the address range of your VPC, and `<host1_address>,<host2_address>` with the addresses of the other cluster hosts. The test used `10.250.0.0/16` for the VPC and `10.250.4.200` and `10.250.5.200` for the other two hosts. The host option comes first and the rules follow. The last rule is the default, because a policy for input is a datacenter setting, and a datacenter policy of `DROP` would also apply to the hosts that have no rules:

```text
[OPTIONS]
enable: 1

[RULES]
IN ACCEPT -source <admin_vpn_address> -p tcp -dport 22,8006 -log nolog # workstation, as the VPC sees the VPN address
IN ACCEPT -source <vpc_cidr> -p tcp -dport 22,8006 -log nolog # VPC addresses: SSH and web interface
IN ACCEPT -source <host1_address> -p tcp -dport 22,8006 -log nolog # host 1
IN ACCEPT -source <vpc_cidr> -p icmp -log nolog # ping from the VPC
IN ACCEPT -source <host1_address>,<host2_address> -p udp -dport 5405:5412 -log nolog # corosync
IN ACCEPT -source <host1_address>,<host2_address> -p tcp -dport 3300,6789,6800:7300 -log nolog # Ceph monitors and daemons
IN ACCEPT -source <host1_address>,<host2_address> -p tcp -dport 60000:60050 -log nolog # migration
IN ACCEPT -source <host1_address>,<host2_address> -p udp -dport 4789 -log nolog # VXLAN
IN DROP -log nolog # default for input on this host
```

The workstation address is the one the VPC shows for your admin VPN, written `<admin_vpn_address>` in the first rule (use your own), which is outside your VPC range. Leave it out and you lose SSH from your laptop. <!-- ev: fw-rules -->

![The Firewall page of the node pve-spike-03: nine rules: eight accepting SSH and the web interface from the workstation, the VPC and host 1, ping, corosync, Ceph, migration and VXLAN, and a last rule that drops everything else](../images/console/proxmox-host-firewall-rules.jpg)

*Figure 1. The host rules. The screenshot was taken after the test, with the firewall off again.*

## Step 2: Turn it on and test

With `enable: 1` in `host.fw`, nothing changed: the status stayed `disabled` and port 9999 on the host stayed open. The host firewall needs the datacenter option too:

```sh
pvesh set /cluster/firewall/options --enable 1 --policy_in ACCEPT
pve-firewall status
```

The status changed to `enabled/running`. The datacenter option also started the firewall on hosts 1 and 2, which have no rules and so accept everything. Start `nc -l 9999` on the host and test from another cluster host and from the workstation:

| Test | Result |
|---|---|
| SSH and port 8006 from host 1 and the workstation | open |
| Ping from host 1 | 3 of 3, 1.1 ms |
| Ceph ports 3300 and 6789 from host 1 | open |
| Port 9999, which has a listener, from host 1 and from the workstation | timed out |
| Quorum of the cluster after about a minute | 3 of 3 |
| `pve-firewall status` after `systemctl restart pve-firewall` | enabled |

The security group of the hosts, `pve-spike-sg-host`, allows all traffic from the host and guest groups, so it would have allowed port 9999. The Proxmox firewall blocked it. The two layers add up: a packet must pass the VPC security group and then the Proxmox firewall. <!-- ev: fw-host -->

## Step 3: Add rules to a guest

Run on the host that runs the guest. Set `firewall=1` on the guest's network card (`qm set <guest_id> --net0 <existing net0 value>,firewall=1`; read the existing value with `qm config <guest_id>`), and write the rules for it in `/etc/pve/firewall/<guest_id>.fw`. Replace `<other_guest_1_address>` and `<other_guest_2_address>` with the addresses of two other guests. In the test, guest 9703 had these rules, with 9711 at `192.168.88.71` and 9712 at `192.168.88.72`:

```text
[OPTIONS]
enable: 1
policy_in: ACCEPT

[RULES]
IN DROP -source <other_guest_1_address> -p icmp -log nolog # drop ping from the first guest
IN DROP -source <other_guest_2_address> -p tcp -dport 22 -log nolog # drop SSH from the second guest
```

From guest 9711, ping to 9703 got 0 of 3 replies, and from 9712 it got 3 of 3. SSH from 9712 timed out, and SSH from 9711 connected. <!-- ev: fw-guest -->

## Step 4: Turn it off again

Run on the host. Stop the firewall, set `enable: 0` in the host file and the guest file, and set the datacenter option off, then stop the safety timer:

```sh
pve-firewall stop
sed -i 's/^enable: 1/enable: 0/' /etc/pve/nodes/$NODE/host.fw /etc/pve/firewall/<guest_id>.fw
pvesh set /cluster/firewall/options --enable 0
systemctl stop fw-safety.timer
pve-firewall status
```

The status shows `disabled/running`. In the test all three hosts then showed `disabled/running`, and SSH and the cluster were unchanged. The files stay in place with the firewall off. The setting `firewall=1` on the card of 9703 stays too. <!-- ev: fw-revert -->

## Next steps

- Clean up: Step 4 turned the firewall off and removed nothing else. Delete the rule files with `rm /etc/pve/nodes/$NODE/host.fw /etc/pve/firewall/<guest_id>.fw` if you do not want them kept.
- [Check the network and firewall of a Proxmox VE cluster](22-checking-the-network-and-firewall-of-a-two-zone-cluster.md)
- [Patch and secure the Proxmox VE host](08-patching-and-securing-the-proxmox-ve-host.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [Proxmox VE administration guide: firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
- [Proxmox VE administration guide: Ceph](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
