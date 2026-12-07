# Install Proxmox VE on VPC bare metal, part 1: the server

<!-- evidence: executed where=a lab account date=2026-11-18 -->

Part 1 of 2: create the VPC subnet, security groups and helper VSI, then order a bare metal server and install Proxmox VE 9.2 on it over the network.

![Proxmox VE on a VPC bare metal server with a helper and a Veeam server. Flow: Helper VSI to Proxmox VE host (Flow 1); Guest VM to Veeam server (Flow 2); Veeam worker VM to Host VLAN 100 (Flow 3); Veeam worker VM to Veeam server (Flow 4); Operator to Proxmox VE host (SSH, web). Numbered items: 1, The helper VSI serves the boot files, ISO and answer file; 2, The bare metal server runs Proxmox VE; 3, The guest VM has its own VLAN attachment and VPC address; 4, The host has its own VLAN 100 interface that the worker calls; 5, The Veeam worker VM moves backup data.](../images/proxmox-vpc-architecture.drawio.svg)

[Download the diagram](../images/proxmox-vpc-architecture.drawio.svg) to open and edit it in draw.io.

The diagram shows the resources of the install and four traffic flows, labelled Flow 1 to Flow 4. Bold items are the parts this page describes; grey items are the surrounding context.

1. The helper VSI serves the boot files, ISO and answer file
2. The bare metal server runs Proxmox VE
3. The guest VM has its own VLAN attachment and VPC address
4. The host has its own VLAN 100 interface that the worker calls
5. The Veeam worker VM moves backup data

- Flow 1: the server loads the Proxmox kernel, installer and answer file from the helper VSI on TCP 8080.
- Flow 2: the guest VM connects to the Veeam server on TCP 443, 2500, 6160 and 10001.
- Flow 3: the Veeam worker calls the Proxmox API on the host VLAN 100 address, TCP 8006.
- Flow 4: the Veeam worker sends backup data to the Veeam server.

The diagram, in words, is in [Architecture of Proxmox VE on IBM Cloud VPC bare metal](../concepts/02-architecture-of-proxmox-ve-on-vpc-bare-metal.md#the-architecture).

## Terms used in this page

Terms such as VPC, subnet, security group, VNI, iPXE and answer file are defined in [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md). This page also uses:

- **Helper VSI**: a small virtual server instance in the VPC. It builds the Proxmox network boot files and serves them over HTTP.
- **VSI**: virtual server instance. An IBM Cloud VPC virtual machine.
- **Workstation**: the computer from which you run the `ibmcloud` commands.
- **Host**: the bare metal server that runs Proxmox VE.

## Before you begin

- An IBM Cloud account with the IBM Cloud CLI (`ibmcloud`) and its `vpc-infrastructure` plug-in. The install used CLI 2.48.1 and plug-in 17.4.0. Also install `jq`, `ssh` and `nc`.
- A VPC with a subnet in a zone, an IAM role that can create bare metal servers and security groups in the resource group, and a VPN or other route from your workstation to the VPC. The **operator** is the person at the workstation. The VPN in the install changed the workstation's address, so the VPC saw the operator as the address your admin VPN gives your workstation. This page writes that address as `<admin_vpn_address>`. Put your own admin VPN address there.
- A subnet for the helper VSI with a public gateway, so that the helper can download packages and the ISO. The subnet `<helper-subnet-name>` already had one. Without a gateway, see [Why does a VPC server have no internet access?](../troubleshooting/02-why-a-vpc-server-has-no-internet-access.md).
- A Veeam Backup & Replication server (the **Veeam server**) in the VPC, for the optional rules in Step 2 and for part 2 of this series. The install used a Veeam server at `<veeam-address>` and a Linux **mount server** at `<mount-server-address>` that Veeam uses for file restores. Put your own addresses in `VBR_IP` and `MOUNT_IP` in Step 2. Skip these parts if you have no Veeam server; in part 2, test against any other server in the VPC instead.
- Read [Understanding Proxmox VE on IBM Cloud VPC bare metal](../concepts/01-understanding-proxmox-ve-on-ibm-cloud-vpc.md) and [Architecture of Proxmox VE on IBM Cloud VPC bare metal](../concepts/02-architecture-of-proxmox-ve-on-vpc-bare-metal.md).

The steps use these values. Replace them with your own.

| Value | Example |
|---|---|
| Region, resource group | `eu-de`, `<resource-group>` |
| VPC | `<vpc-name>` |
| Server zone and subnet | `eu-de-1`, `pve-spike-subnet-eu-de-1`, `10.250.4.0/24` |
| Helper VSI zone and subnet | `eu-de-3`, `<helper-subnet-name>` |
| Server address | `10.250.4.200` |
| Operator address as the VPC sees it | `<admin_vpn_address>/32` |

Each step says where to run its commands: on your **workstation**, on the **helper** (the VSI from Step 3) or on the **host** (the bare metal server from Step 5). Run the workstation commands from one directory, because the steps use relative paths such as `state/`. Variables such as `VPC_ID` exist only in the shell where you set them, so keep that shell open.

Run on your workstation. Create the working folder, log in, and target the region and resource group:

```sh
mkdir -p state
RG=<resource-group>              # your resource group
VPC_NAME=<vpc-name>       # your VPC
HELPER_SUBNET=<helper-subnet-name>   # your existing subnet that has a public gateway
SERVER_CIDR=10.250.4.0/24            # a free range for the server's new subnet
SERVER_IP=10.250.4.200               # a free address inside that range
ibmcloud target -r eu-de -g "$RG"
VPC_ID=$(ibmcloud is vpc "$VPC_NAME" --output json | jq -r .id)
```

The first five lines set the values from the table of values for this page. Change them to your own names and addresses before you run the block.
- Placeholders used on this page: `<helper-subnet-name>` is your existing subnet that has a public gateway; `<veeam-address>` is the private address of the Veeam server; `<mount-server-address>` is the private address of a Linux mount server for Veeam; `<resource-group>` is your resource group; `<vpc-name>` is your VPC name.

## Step 1: Create the subnet and the public gateway

Run on your workstation. A subnet must lie inside an address prefix of its zone. The VPC in the install had a prefix only in `eu-de-3`, so the first command adds a prefix in `eu-de-1`. The public gateway gives the subnet outbound internet access, which the host needs for packages and images. <!-- ev: prefix-per-zone --> <!-- ev: internet-egress -->

```sh
ibmcloud is vpc-address-prefix-create pve-spike-prefix-eu-de-1 "$VPC_ID" eu-de-1 "$SERVER_CIDR"
SUBNET_ID=$(ibmcloud is subnet-create pve-spike-subnet-eu-de-1 "$VPC_ID" --zone eu-de-1 \
  --ipv4-cidr-block "$SERVER_CIDR" --resource-group-name "$RG" --output json | jq -r .id)
PGW_ID=$(ibmcloud is public-gateway-create pve-spike-pgw-eu-de-1 "$VPC_ID" eu-de-1 \
  --resource-group-name "$RG" --output json | jq -r .id)
ibmcloud is subnet-update "$SUBNET_ID" --pgw "$PGW_ID" --output json | jq -c '{name,pgw:.public_gateway.name}'
```

The last command prints `{"name":"pve-spike-subnet-eu-de-1","pgw":"pve-spike-pgw-eu-de-1"}`.

The subnet details page in the IBM Cloud console shows the result. <!-- ev: console-views -->

![The Subnet details page of pve-spike-subnet-eu-de-1 in the IBM Cloud console: status Available, location eu-de-1, IP range 10.250.4.0/24, 247 available addresses and a public gateway attached](../images/console/ibm-subnet-details.png)

*Figure 1. The subnet `pve-spike-subnet-eu-de-1` with the range `10.250.4.0/24` and its public gateway.*

## Step 2: Create the security groups

Run on your workstation. Each security group is a stateful firewall. A new group has no inbound rules and, in the install, no outbound rule either, so every group needs an outbound rule. Create the three groups and the host group's rules first. <!-- ev: sg-outbound -->

```sh
mksg() { ibmcloud is security-group-create "$1" "$VPC_ID" --resource-group-name "$RG" --output json | jq -r .id; }
SG_HOST=$(mksg pve-spike-sg-host)
SG_GUEST=$(mksg pve-spike-sg-guest)
SG_HELPER=$(mksg pve-spike-sg-helper)
OPERATOR_CIDR=<admin_vpn_address>/32
for p in 22 8006; do
  ibmcloud is security-group-rule-add "$SG_HOST" inbound tcp --remote "$OPERATOR_CIDR" --port-min $p --port-max $p
done
ibmcloud is security-group-rule-add "$SG_HOST" inbound icmp --remote "$OPERATOR_CIDR"
ibmcloud is security-group-rule-add "$SG_HOST" inbound all --remote "$SG_GUEST"
ibmcloud is security-group-rule-add "$SG_HOST" inbound all --remote "$SG_HOST"
```

Add the guest and helper rules, then an outbound rule on all three groups:

```sh
ibmcloud is security-group-rule-add "$SG_GUEST" inbound tcp --remote "$OPERATOR_CIDR" --port-min 22 --port-max 22
ibmcloud is security-group-rule-add "$SG_GUEST" inbound icmp --remote "$OPERATOR_CIDR"
ibmcloud is security-group-rule-add "$SG_GUEST" inbound all --remote "$SG_HOST"
ibmcloud is security-group-rule-add "$SG_GUEST" inbound all --remote "$SG_GUEST"
ibmcloud is security-group-rule-add "$SG_HELPER" inbound tcp --remote "$OPERATOR_CIDR" --port-min 22 --port-max 22
ibmcloud is security-group-rule-add "$SG_HELPER" inbound tcp --remote "$SERVER_IP" --port-min 8080 --port-max 8080
for sg in "$SG_HOST" "$SG_GUEST" "$SG_HELPER"; do
  ibmcloud is security-group-rule-add "$sg" outbound all --remote 0.0.0.0/0
done
```

Add the rules for the Veeam server and its mount server. The Veeam server may open SSH, the web interface and ping on the host, and may open all TCP ports on the guests. The mount server may open all TCP ports on the guests. <!-- ev: sg-vbr-rules -->

```sh
VBR_IP=<veeam-address>      # your Veeam server
MOUNT_IP=<mount-server-address>    # your Veeam mount server
for p in 22 8006; do
  ibmcloud is security-group-rule-add "$SG_HOST" inbound tcp --remote "$VBR_IP" --port-min $p --port-max $p
done
ibmcloud is security-group-rule-add "$SG_HOST" inbound icmp --remote "$VBR_IP"
ibmcloud is security-group-rule-add "$SG_GUEST" inbound tcp --remote "$VBR_IP" --port-min 1 --port-max 65535
ibmcloud is security-group-rule-add "$SG_GUEST" inbound icmp --remote "$VBR_IP"
ibmcloud is security-group-rule-add "$SG_GUEST" inbound tcp --remote "$MOUNT_IP" --port-min 1 --port-max 65535
```

> **Attention:** a rule whose `--remote` value is empty opens that rule to `0.0.0.0/0`. In the install, an unset `OPERATOR_CIDR` created SSH, web and ping rules open to the internet on all three groups. Check that the variable has a value before the loop, and list the rules with `ibmcloud is security-group-rules` afterwards. <!-- ev: empty-remote -->

The Rules tab of the host security group in the IBM Cloud console lists the inbound rules. <!-- ev: console-views -->

![The Rules tab of the security group pve-spike-sg-host with eight inbound rules: TCP ports 22 and 8006 and ICMP from <veeam-address>, TCP ports 22 and 8006 and ICMP from the admin VPN address, and all traffic from the groups pve-spike-guest and pve-spike-host](../images/console/ibm-security-group-rules.png)

*Figure 2. The eight inbound rules of `pve-spike-sg-host`.*

## Step 3: Create the SSH key and the helper VSI

Run on your workstation. The helper VSI builds and serves the boot files. The first command makes an RSA key because `ibmcloud is key-create` rejected an ed25519 key with the error `public key provided is not of type rsa`. A VSI created with no key cannot be logged in to. <!-- ev: rsa-key -->

```sh
ssh-keygen -t rsa -b 4096 -N '' -f state/pve-spike-rsa -C pve-spike
KEY_ID=$(ibmcloud is key-create pve-spike-key @state/pve-spike-rsa.pub \
  --resource-group-name "$RG" --output json | jq -r .id)
HELPER_SUBNET_ID=$(ibmcloud is subnet "$HELPER_SUBNET" --output json | jq -r .id)
HELPER_ID=$(ibmcloud is instance-create pve-spike-helper "$VPC_ID" eu-de-3 bx2-2x8 "$HELPER_SUBNET_ID" \
  --image ibm-debian-13-7-minimal-amd64-1 --keys "$KEY_ID" --sgs "$SG_HELPER" \
  --resource-group-name "$RG" --output json | jq -r .id)
```

Wait until the instance is `running`, read its address and log in. The login user of the IBM Debian 13 image is `vpcuser`, not `root`, and `vpcuser` has passwordless `sudo`. <!-- ev: vpcuser -->

```sh
until [ "$(ibmcloud is instance "$HELPER_ID" --output json | jq -r .status)" = running ]; do sleep 10; done
HELPER_IP=$(ibmcloud is instance "$HELPER_ID" --output json | jq -r '.primary_network_interface.primary_ip.address')
ssh -i state/pve-spike-rsa vpcuser@"$HELPER_IP" 'id -un; sudo -n true && echo sudo-ok'
```

The output is `vpcuser` and `sudo-ok`. In the install the helper's address was `10.250.0.119`.

## Step 4: Build the network boot files on the helper

Run on the helper. Open an interactive session with `ssh -i state/pve-spike-rsa vpcuser@"$HELPER_IP"` from your workstation and keep it open for this step. Install the Proxmox tools, download the ISO and check it. The `proxmox-auto-install-assistant` package comes from the Proxmox `pve-no-subscription` repository, which needs no subscription. <!-- ev: iso-build -->

```sh
sudo apt-get update -qq && sudo apt-get install -y -qq wget curl xorriso whois python3 gnupg openssl
sudo wget -q https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg \
  -O /usr/share/keyrings/proxmox-archive-keyring.gpg
sudo tee /etc/apt/sources.list.d/pve-install-repo.sources >/dev/null <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
sudo apt-get update -qq && sudo apt-get install -y -qq proxmox-auto-install-assistant
sudo mkdir -p /srv/pve/pxe /var/log/pve-spike && cd /srv/pve
sudo wget -q -c https://enterprise.proxmox.com/iso/proxmox-ve_9.2-1.iso
curl -sL https://enterprise.proxmox.com/iso/SHA256SUMS | grep proxmox-ve_9.2-1.iso | (cd /srv/pve && sha256sum -c -)
```

The last command prints `proxmox-ve_9.2-1.iso: OK`.

Create the answer file. It sets the disk layout (ZFS on the NVMe disk), takes the network address from DHCP, and names a web address that the installer calls when it finishes. The root password is random and is stored hashed in the answer file. The clear password stays in `/root/pve-root.secret` on the helper, where only root reads it (`sudo cat /root/pve-root.secret`). Set `HELPER_IP` to the helper's address, and replace `SSH_PUBLIC_KEY` with the one line of `state/pve-spike-rsa.pub` on your workstation. <!-- ev: answer-file -->

```sh
HELPER_IP=<helper_address>   # the address you read in Step 3
SSH_PUBLIC_KEY="ssh-rsa AAAAB3Nza...your-key pve-spike"   # the one line in state/pve-spike-rsa.pub on your workstation
sudo sh -c 'umask 077; openssl rand -base64 18 > /root/pve-root.secret'
HASH=$(sudo sh -c 'mkpasswd -m yescrypt --stdin < /root/pve-root.secret')
sudo tee /srv/pve/answer.toml >/dev/null <<EOF
[global]
keyboard = "en-us"
country = "de"
fqdn = "pve-spike-01.lab.local"
mailto = "pve-spike@example.invalid"
timezone = "Europe/Berlin"
root-password-hashed = "${HASH}"
root-ssh-keys = ["${SSH_PUBLIC_KEY}"]
reboot-on-error = false
reboot-mode = "reboot"

[network]
source = "from-dhcp"

[disk-setup]
filesystem = "zfs"
zfs.raid = "raid0"
zfs.arc-max = 4096
filter.DEVNAME = "/dev/nvme*n1"

[post-installation-webhook]
url = "http://${HELPER_IP}:8080/postinst"
EOF
sudo proxmox-auto-install-assistant validate-answer /srv/pve/answer.toml
```

The validation prints `The answer file was parsed successfully, no errors found!`.

Three answer file settings depend on the server. `filter.DEVNAME = "/dev/nvme*n1"` selects the install disk by device name, so change it if your profile's disk has another name. `zfs.arc-max = 4096` limits the ZFS read cache to 4096 MiB. `reboot-on-error = false` keeps the installer on its error screen instead of rebooting, so the console shows the error. <!-- ev: gap-answer-keys -->

Split the ISO into a kernel and an initial RAM disk for network boot. The installer fetches the answer file from the web address you give with `--url`.

```sh
sudo proxmox-auto-install-assistant prepare-iso /srv/pve/proxmox-ve_9.2-1.iso \
  --fetch-from http --url "http://${HELPER_IP}:8080/answer" \
  --pxe --pxe-loader ipxe --output /srv/pve/pxe/
```

The tool writes `vmlinuz`, `initrd.img`, a modified ISO named `proxmox-ve_9.2-1-auto-from-http-url.iso` and a `boot.ipxe` menu in `/srv/pve/pxe/`. The tool's `boot.ipxe` is a menu. Its automated entry loads the kernel with the options `ramdisk_size=16777216 rw quiet initrd=initrd.img splash=silent proxmox-start-auto-installer`, then loads `initrd.img` and the modified ISO as a second initial RAM disk named `proxmox.iso`. The script `boot-install.ipxe` repeats those lines with full web addresses, so the iPXE client needs no menu. The script that the server first loads installs; after the install, the helper swaps it for a script that boots the disk. <!-- ev: ipxe-install -->

```sh
sudo sh -c "cat > /srv/pve/boot-install.ipxe" <<EOF
#!ipxe
kernel http://${HELPER_IP}:8080/pxe/vmlinuz ramdisk_size=16777216 rw quiet initrd=initrd.img splash=silent proxmox-start-auto-installer
initrd http://${HELPER_IP}:8080/pxe/initrd.img
initrd http://${HELPER_IP}:8080/pxe/proxmox-ve_9.2-1-auto-from-http-url.iso proxmox.iso
boot
EOF
printf '#!ipxe\nexit\n' | sudo tee /srv/pve/boot-local.ipxe >/dev/null
sudo cp /srv/pve/boot-install.ipxe /srv/pve/boot.ipxe
sudo chmod 644 /srv/pve/*.ipxe /srv/pve/pxe/*
```

The installer sends an HTTP POST to `/answer` and expects the answer file back, so a plain file server is not enough. Save this script as `/root/pve-spike-server.py` and start it. The `sudo tee` command writes the file, and the `sudo sh -c` command starts the server. It serves the files, returns the answer file, logs each POST body, and swaps `boot.ipxe` for `boot-local.ipxe` when the installer posts to `/postinst`. <!-- ev: helper-server -->

```sh
sudo tee /root/pve-spike-server.py >/dev/null <<'PYEOF'
#!/usr/bin/env python3
import http.server, os, shutil, time
ROOT, LOG = "/srv/pve", "/var/log/pve-spike"
class H(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *a, **k): super().__init__(*a, directory=ROOT, **k)
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        tag = self.path.strip("/").replace("/", "_") or "root"
        open(f"{LOG}/{time.strftime('%Y%m%dT%H%M%S')}-{tag}.json", "wb").write(body)
        if self.path.startswith("/postinst"):
            shutil.copy(f"{ROOT}/boot-local.ipxe", f"{ROOT}/boot.ipxe")
            self.send_response(200); self.end_headers(); return
        ans = f"{ROOT}/answer.toml"
        if os.path.exists(ans):
            data = open(ans, "rb").read()
            self.send_response(200); self.send_header("Content-Type", "text/plain")
            self.send_header("Content-Length", str(len(data))); self.end_headers(); self.wfile.write(data)
        else:
            self.send_response(404); self.end_headers()
http.server.ThreadingHTTPServer(("0.0.0.0", 8080), H).serve_forever()
PYEOF
sudo sh -c 'nohup python3 /root/pve-spike-server.py > /var/log/pve-spike/server.out 2>&1 < /dev/null &'
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/boot.ipxe
```

The `curl` command prints `200`.

## Step 5: Order the bare metal server

Run on your workstation. The iPXE user data retries DHCP until it gets a lease, then loads the script from the helper. Write it and create the server with a reserved IP address, a security group and VLAN 100 allowed on the PCI interface. <!-- ev: bm-create -->

```sh
cat > user-data.ipxe <<EOF
#!ipxe
:retry_dhcp
dhcp || goto retry_dhcp
sleep 2
chain http://${HELPER_IP}:8080/boot.ipxe
EOF
ibmcloud is bare-metal-server-create --name pve-spike-bm-01 --zone eu-de-1 \
  --profile mx3-metal-16x128 --image ibm-ipxe-20240326-amd64-1 --keys "$KEY_ID" \
  --user-data @user-data.ipxe \
  --pnac-name pci1-mgmt --pnac-vni-name pve-spike-bm-01-pci1-vni \
  --pnac-vni-subnet "$SUBNET_ID" --pnac-vni-sgs "$SG_HOST" \
  --pnac-vni-rip-address "$SERVER_IP" --pnac-vni-rip-name pve-spike-bm-01-pci1-rip \
  --pnac-vni-ais false --pnac-allowed-vlans 100 \
  --enable-secure-boot false --resource-group-name "$RG" --output json > bm-create.json
BM_ID=$(jq -r .id bm-create.json)
```

The options mean: `--image` is IBM's iPXE image (list the names with `ibmcloud is images --visibility public --status available` and pick the one whose operating system is `generic-operating-system-amd64-ipxe`); `--pnac-*` options describe the primary network attachment, the PCI interface, and its VNI; `--pnac-vni-ais false` turns IP spoofing off; `--pnac-vni-rip-*` reserves the address 10.250.4.200 for the VNI; `--pnac-allowed-vlans 100` allows VLAN 100 on the interface. The command requires `--keys`, and it printed `option for --keys is required` when the option was missing. The server bills by the hour from this point until you delete it.

Read the status after about 20 seconds. If it shows `failed` with the reason `cannot_start_capacity`, the zone has no capacity for the profile: see [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md). Check the server's network interface:

```sh
ibmcloud is bare-metal-server "$BM_ID" --output json | jq -c '{status,status_reasons}'
VNI=$(ibmcloud is bare-metal-server-network-attachments "$BM_ID" --output json | jq -r '.[0].virtual_network_interface.id')
ibmcloud is virtual-network-interface "$VNI" --output json | jq -c '{allow_ip_spoofing,mac_address,ip:.primary_ip.address,sgs:[.security_groups[].name]}'
```

The second output shows `"allow_ip_spoofing":false`, the address `10.250.4.200` and the group `pve-spike-sg-host`. <!-- ev: bm-vni -->

The bare metal server's overview page in the IBM Cloud console shows the server once it runs. <!-- ev: console-views -->

![The Overview page of the bare metal server pve-spike-bm-01 in the IBM Cloud console: status Running, location eu-de-1, resource group <resource-group> and the image ibm-ipxe-20240326-amd64-1](../images/console/ibm-bare-metal-overview.png)

*Figure 3. The server `pve-spike-bm-01` with the status Running and the image `ibm-ipxe-20240326-amd64-1`.*

## Step 6: Watch the install and log in

Run the first command on the helper and the second on your workstation. The server log shows the boot sequence. The install ran in this order, and the installer finished 4 minutes 31 seconds after its first request. <!-- ev: install-sequence -->

```sh
sudo tail -n 8 /var/log/pve-spike/server.out
```

The log lines from the install, where `10.250.4.200` is the example server address:

```text
10.250.4.200 - - "GET /boot.ipxe HTTP/1.1" 200 -
10.250.4.200 - - "GET /pxe/vmlinuz HTTP/1.1" 200 -
10.250.4.200 - - "GET /pxe/initrd.img HTTP/1.1" 200 -
10.250.4.200 - - "GET /pxe/proxmox-ve_9.2-1-auto-from-http-url.iso HTTP/1.1" 200 -
10.250.4.200 - - "POST /answer HTTP/1.1" 200 -
10.250.4.200 - - "POST /postinst HTTP/1.1" 200 -
```

The server then reboots from its disk. Wait until SSH answers, log in as `root` with the key from the answer file, and read the version:

```sh
until nc -z -w 3 "$SERVER_IP" 22; do sleep 15; done
ssh -i state/pve-spike-rsa root@"$SERVER_IP" 'pveversion; lsblk -d -o NAME,SIZE,MODEL; zpool status -x; ip -br addr'
```

The output shows `pve-manager/9.2.2/b9984c6d90a4bd80 (running kernel: 7.0.2-6-pve)`, the disk `nvme0n1` of 447.1 GB, `all pools are healthy`, and the address `10.250.4.200/24` on `vmbr0` with `enp173s0np0` as its port. The web interface answers on `https://10.250.4.200:8006`. <!-- ev: host-installed -->

## Next steps

- [Install Proxmox VE on VPC bare metal, part 2: guest VMs](02-installing-proxmox-ve-on-vpc-bare-metal-part-2.md): continue on the host that this part installed.
- Clean up when you finish the series: the server and the helper VSI bill by the hour until you delete them. [Tear down the Proxmox VE lab on VPC](10-tearing-down-the-proxmox-ve-lab-on-vpc.md) lists every resource this page creates and the commands that remove them.
- [Why does a VPC bare metal order fail for capacity?](../troubleshooting/01-why-a-vpc-bare-metal-order-fails-for-capacity.md)
- [Why does a VPC server have no internet access?](../troubleshooting/02-why-a-vpc-server-has-no-internet-access.md)

## Where these come from

The vendor pages that define the products, objects and settings this page uses:

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [About bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-about-bare-metal-servers)
- [Veeam Backup & Replication: system requirements for Proxmox VE](https://helpcenter.veeam.com/docs/vbr/userguide/pve_system_requirements.html)
- [Using security groups](https://cloud.ibm.com/docs/vpc?topic=vpc-using-security-groups)
- [Network interfaces of bare metal servers for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-bare-metal-servers-network)
- [About virtual network interfaces](https://cloud.ibm.com/docs/vpc?topic=vpc-vni-about)
- [About public gateways](https://cloud.ibm.com/docs/vpc?topic=vpc-about-public-gateways)
