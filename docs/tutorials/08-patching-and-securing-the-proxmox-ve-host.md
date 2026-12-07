# Patch and secure the Proxmox VE host on IBM Cloud VPC

<!-- evidence: executed where=a lab account date=2026-11-19 -->

Patch a Proxmox VE host on VPC bare metal, reboot it, limit SSH to keys, add a second factor to a user and limit port 8006 with a security group.

By the end, the host runs pve-manager 9.2.31 with kernel 7.0.14-30-pve, accepts only key logins over SSH, and a user with a second factor needs a code to sign in. The reboot took about 4 minutes.

![A patched Proxmox VE host with limited management access. Flow: Workstation to Security group (TCP 22 and 8006); Security group to Proxmox VE host; Proxmox VE host to SSH keys only (accepts); Proxmox VE host to TOTP second factor (asks for). Numbered items: 1, The security group limits port 8006; 2, The host runs the upgraded packages after a reboot; 3, SSH accepts keys only; 4, A user signs in with a TOTP code.](../images/08-patching-and-securing-the-proxmox-ve-host.drawio.svg)

[Download the diagram](../images/08-patching-and-securing-the-proxmox-ve-host.drawio.svg) to open and edit it in draw.io.

The diagram shows the four controls added to the host: package upgrade, key-only SSH, a second factor and a security group rule for port 8006. Bold items are what this page creates; grey items are what is already in place.

1. The security group limits port 8006
2. The host runs the upgraded packages after a reboot
3. SSH accepts keys only
4. A user signs in with a TOTP code

## Terms used in this page

Terms such as security group and VLAN interface are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Host**: the bare metal server that runs Proxmox VE.
- **Guest**: a VM that runs on the host.
- **TOTP**: time-based one-time password. A six-digit code that an authenticator app computes from a shared secret and the current time, and that changes every 30 seconds.
- **`pvesh`**: the Proxmox VE shell command that calls the Proxmox VE API on the host.
- **Revert timer**: a background command that restores a configuration file after a set time, unless you cancel it. It protects you from locking yourself out.

## Before you begin

- Complete [Install Proxmox VE on VPC bare metal, part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md), Steps 1 to 4. Part 2 leaves the host at `10.250.4.200`, the host's VLAN 100 interface `vmbr0.100` at `10.250.4.212`, and the guest `pve-test-01`.
- Optional: complete [Add more Proxmox VE guests on IBM Cloud VPC bare metal](06-adding-more-proxmox-ve-guests-on-vpc.md). The test that this page records had two guests, `9100` and `9101`, both with the option `onboot=1`.
- Run the host commands as `root` in an SSH session: `ssh -i state/pve-spike-rsa root@10.250.4.200`. Keep a second session open for the checks.
- Placeholders used on this page: `<veeam-address>` is the private address of the Veeam server.

## Step 1: Upgrade the packages

Run on the host. Before the upgrade, the host ran pve-manager 9.2.2 with kernel 7.0.2-6-pve, and 213 packages were upgradable. The first command refreshes the package lists. The second upgrades every package. The options keep the existing version of any configuration file that you changed, and stop apt from asking questions. <!-- ev: patch-upgrade -->

```sh
apt update
DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold full-upgrade
```

The upgrade finished with no half-installed packages.

In the Proxmox VE web interface, select the host and open Updates, then History. The list shows the upgrade as one transaction.

![The Proxmox VE Updates History page of host pve-spike-01: one apt-get transaction that took 1 minute 18 seconds, with 2 installed and 213 upgraded packages, status OK](../images/console/proxmox-node-updates-history.jpg)

Figure 1. The upgrade in the host's update history.

## Step 2: Reboot the host

Run on the host. The command restarts the host so that it runs the new kernel. <!-- ev: patch-reboot -->

```sh
reboot
```

SSH answered again about 4 minutes after the reboot was sent.

After the reboot the host ran pve-manager 9.2.31 with kernel 7.0.14-30-pve. These parts of the setup survived:

- The interface `vmbr0.100` was up at `10.250.4.212/24`, and the routing rule `from 10.250.4.212 lookup 100` was present.
- The guests `9100` and `9101`, both with `onboot=1`, were running.
- The ZFS pool was healthy.
- The guest `pve-test-02` was reachable through its floating IP.

## Step 3: Limit SSH to keys

Before the change, `sshd -T` showed `permitrootlogin yes` and `passwordauthentication yes`, so SSH accepted password logins for `root`. Run on the host. The first command writes the two settings in a separate file. The second command starts a revert timer: after 180 seconds it removes that file and reloads SSH, unless the file `/root/keep-ssh` exists. <!-- ev: ssh-hardening -->

```sh
cat > /etc/ssh/sshd_config.d/99-hardening.conf <<'EOT'
PermitRootLogin prohibit-password
PasswordAuthentication no
EOT
(sleep 180; [ -f /root/keep-ssh ] || { rm /etc/ssh/sshd_config.d/99-hardening.conf; systemctl reload ssh; }) >/dev/null 2>&1 &
sshd -t
systemctl reload ssh
sshd -T | grep -E 'permitrootlogin|passwordauthentication'
```

`sshd -t` passed. `sshd -T` then showed `permitrootlogin without-password` and `passwordauthentication no`. `without-password` is the older name of `prohibit-password`.

> **Attention:** Veeam logs in to the host over SSH with a password, both from the Veeam server and from the worker VM. After this step, backups failed with `Failed to reach the hypervisor` and, in the plug-in log, `No suitable authentication method found (publickey)`. The host's SSH log showed the Veeam server and the worker (`10.250.4.211`) refused. Allow password login for root from those two addresses only. Run on the host. <!-- ev: veeam-ssh -->
>
> ```sh
> cat > /etc/ssh/sshd_config.d/99-veeam.conf <<'EOT'
> Match Address <veeam-address>,10.250.4.211
>     PasswordAuthentication yes
>     PermitRootLogin yes
> EOT
> sshd -t && systemctl reload ssh
> ```
>
> `sshd -T -C user=root,host=x,addr=10.250.4.211` showed `passwordauthentication yes`, and the same command with `addr=10.1.1.1` still showed `no`. The next backup log showed `Accepted password for root from <veeam-address>`.

From the workstation, a password login attempt returned `Permission denied (publickey)`, and the key login worked. After the key login worked, cancel the revert timer within 180 seconds:

```sh
touch /root/keep-ssh
```

## Step 4: Add a TOTP second factor to a user

The test used a temporary user and deleted it afterwards. Run on the host. <!-- ev: totp -->

Create the user:

```sh
pveum user add <user>@pve
```

Add the TOTP factor with `pvesh`. The `--totp` value is an `otpauth` URI that holds the shared secret in base32. `--value` is the current six-digit code. The authenticator app computes that code from the secret and the time. Replace `<base32>` with the secret and `<current-code>` with the code. <!-- ev: totp -->

```sh
pvesh create /access/tfa/<user>@pve --type totp --totp 'otpauth://totp/<user>@pve?secret=<base32>&issuer=PVE' --value <current-code>
```

The command returned a TFA id. `pvesh get /access/tfa` listed one entry of type `totp`.

After a password was set for the user, a POST to `/api2/json/access/ticket` with the user name and password returned a ticket that starts with `PVE:!tfa!`. That prefix means that the API still needs the second factor. Delete the temporary user when you are done:

```sh
pveum user delete <user>@pve
pveum user list
pvesh get /access/tfa
```

`pveum user list` showed no such user, and `pvesh get /access/tfa` returned `[]`.

## Step 5: Limit port 8006 with the security group

Before the changes in this page, the host listened on ports 22 (SSH), 111 (rpcbind), 3128 (spiceproxy), 8006 (pveproxy, the web interface and API) and 25 on localhost only. The host firewall `pve-firewall` was disabled. <!-- ev: host-ports -->

The VPC security group `pve-spike-sg-host` limits port 8006. Part 1 creates its rules: the only rule for `tcp 8006` allows the Veeam server `<veeam-address>` and your admin VPN address, written `<admin_vpn_address>/32`: the address your admin VPN gives your workstation. Check the rules, and add or remove a source with `ibmcloud is security-group-rule-add` and `security-group-rule-delete`:

```sh
ibmcloud is security-group-rules pve-spike-sg-host
```

The list shows `tcp 8006` only from those two sources. <!-- ev: sg-8006 -->

## Next steps

- [Reach a Proxmox VE guest from the internet](07-reaching-a-proxmox-ve-guest-from-the-internet.md)
- The Proxmox VE host firewall is covered in [Use the Proxmox VE firewall on a VPC bare metal host](30-using-the-proxmox-ve-firewall-on-a-vpc-bare-metal-host.md). <!-- ev: gap-host-firewall -->
- Clean up: the settings of this page stay on the host. To undo them, delete `/etc/ssh/sshd_config.d/99-hardening.conf` and `99-veeam.conf` and run `systemctl reload ssh`. [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) lists every resource.

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
