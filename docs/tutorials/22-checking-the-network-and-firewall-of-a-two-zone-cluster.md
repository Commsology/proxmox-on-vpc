# Check the network and firewall of a Proxmox VE cluster

<!-- evidence: executed where=a lab account date=2026-11-20 -->

Read the cluster link between two Proxmox VE hosts in two VPC zones, and turn on the datacenter firewall with a rule that blocks one source.

By the end, you know the round-trip time and packet size of the cluster link, and the cluster firewall blocks pings from one VSI while the cluster stays in quorum.

![The cluster link and datacenter firewall of two hosts. Flow: Test VSI to Datacenter firewall (ping blocked); Datacenter firewall to Proxmox VE host 1; Proxmox VE host 1 to Proxmox VE host 2 (cluster link). Numbered items: 1, A datacenter firewall rule blocks one source.](../images/22-checking-the-network-and-firewall-of-a-two-zone-cluster.drawio.svg)

[Download the diagram](../images/22-checking-the-network-and-firewall-of-a-two-zone-cluster.drawio.svg) to open and edit it in draw.io.

The diagram shows the cluster link between two hosts and a datacenter firewall rule that blocks pings from one VSI. Bold items are what this page creates; grey items are what is already in place.

1. A datacenter firewall rule blocks one source

## Terms used in this page

Terms such as VNI and security group are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Corosync**: the service that keeps the cluster's hosts in agreement. It sends its messages over a **link** between the hosts.
- **knet**: the transport that Corosync uses. A knet link is a UDP connection between two hosts.
- **Datacenter firewall**: the Proxmox VE firewall settings and rules that apply to every host of the cluster.
- **Policy**: the action for traffic that no rule matches, `ACCEPT` or `DROP`.

## Before you begin

- Complete [Build a two-host Proxmox VE cluster on IBM Cloud VPC](11-building-a-two-host-proxmox-ve-cluster-on-vpc.md). The steps use the hosts `pve-spike-01` and `pve-spike-02` and the VSI `pve-spike-client-1` from [Connect Proxmox VE guests with NAT or routes on IBM Cloud VPC](12-connecting-proxmox-ve-guests-with-nat-or-routes-on-vpc.md). `<client-address>` is that VSI's address.

## Step 1: Read the cluster link

Run on the first host as `root`:

```sh
corosync-cfgtool -n
ping -c10 -q 10.250.5.200
grep -E "ring0_addr|name:|config_version" /etc/pve/corosync.conf
```

The first command listed the node 2 as `reachable` on `LINK: 0 udp (10.250.4.200->10.250.5.200) enabled connected mtu: 1397`. Ten pings from the first host to the second host, in the other zone, had no loss and a round-trip time between 0.84 and 1.09 ms, 0.99 ms on average. The configuration listed each host by its address in its own subnet: `10.250.4.200` and `10.250.5.200`. The link carries Corosync's messages in packets of up to 1397 bytes, which fit the 1500-byte MTU of the hosts' ports. <!-- ev: cluster-link -->

## Step 2: Turn on the datacenter firewall with a blocking rule

Run on the first host. The first command turns the firewall on for the cluster with the policy `ACCEPT` for incoming traffic, so that no source is cut off. The second adds a rule that drops ICMP from a VSI in the first subnet:

```sh
pvesh set /cluster/firewall/options --enable 1 --policy_in ACCEPT
pvesh create /cluster/firewall/rules --type in --action DROP --source <client-address> --proto icmp --enable 1 --comment "drop ping from the client VSI"
pve-firewall status
pvecm status | grep -E "Nodes|Quorate"
```

`pve-firewall status` printed `Status: enabled/running` on the first host. The command `iptables -S PVEFW-HOST-IN` listed `-A PVEFW-HOST-IN -s <client-address>/32 -p icmp -j DROP`. The cluster stayed at `Nodes: 2` and `Quorate: Yes`. The Firewall page of the Datacenter in the web interface lists the rule.

![The Firewall page of the Proxmox VE Datacenter: one rule, direction in, action DROP, protocol icmp, source <client-address>, comment drop ping from the client VSI](../images/console/proxmox-datacenter-firewall-rule.jpg)

*Figure 1. The datacenter firewall rule.*

## Step 3: Test the rule

Run on a VSI in the first subnet:

```sh
ping -c3 -W2 -q 10.250.4.200
nc -zv -w3 10.250.4.200 22
```

The ping failed with `100% packet loss`, and the connection to port 22 succeeded. Both the VPC security group of the host and the Proxmox firewall filter the traffic: the security group admits the VSI, and the Proxmox firewall dropped the ICMP. <!-- ev: firewall-rule -->

## Step 4: Turn the firewall off again

Run on the first host. The first command switches the rule off, and the second switches the firewall off:

```sh
pvesh set /cluster/firewall/rules/0 --enable 0
pvesh set /cluster/firewall/options --enable 0
```

After 15 seconds `pve-firewall status` printed `Status: disabled/running` and the ping from the VSI to the host was answered, 3 of 3. <!-- ev: firewall-off -->

## Next steps

- [Choose a guest network for Proxmox VE on IBM Cloud VPC](../concepts/06-choosing-a-guest-network-for-proxmox-ve-on-vpc.md)
- The rule stays in the cluster configuration, switched off. Delete it when you finish.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE administration guide: cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
- [Proxmox VE administration guide: firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
