# Proxmox VE on IBM Cloud VPC bare metal

Guides and step-by-step tutorials that show how Proxmox VE runs on an IBM Cloud VPC bare metal server: how a guest gets a VPC address, how fast it runs, how to build a cluster, and how to back it up.

This is documentation, not software. It is not an IBM product, and IBM does not support, review or publish it. It is the work of one author, who publishes it under the Apache-2.0 licence. Proxmox VE and Veeam are products of their own vendors.

## Status

- Every tutorial was run on a lab account in the `eu-de` region in November 2026. Each page says what was run and what was observed, including the steps that failed.
- Proxmox VE is not an IBM-supported hypervisor on VPC. Treat the pages as a record of one tested setup, not as a supported design.
- The pages carry no support and no service level. Prices, plans and product versions can have changed since the tests.

## What is here

- `docs/concepts/`: six pages on the terms, the architecture, the measured speeds, how the platforms differ, which features work, and how to choose a guest network.
- `docs/tutorials/`: 29 numbered tutorials. Tutorials 1 to 10 build and protect one host, tutorials 11 to 26 build a cluster across zones, and tutorials 27 to 30 add backup, snapshots, containers and the firewall. The series has no tutorial 5.
- `docs/troubleshooting/`: four pages on faults that came up in the tests.
- `docs/images/`: the screenshots and the draw.io diagrams that the pages use.

`docs/README.md` lists every page in reading order.

## Requirements

- An IBM Cloud account that can order VPC bare metal servers. Bare metal bills by the hour, so the last tutorial of the first series tears everything down.
- The `ibmcloud` CLI with the VPC plug-in, and a workstation with `ssh`.
- For the backup tutorials, a Veeam Backup & Replication 13.1 server in the VPC.

## Use

Read the pages as Markdown in this repository, or on the site. Start at `docs/README.md`, then follow the numbered order. Values in angle brackets, such as `<resource-group>`, are placeholders to replace with your own. The addresses in the examples (the `10.250.x.x` and `192.168.x.x` ranges) are example values.

## Read it on the site

The same pages, with the diagrams and screenshots in place, are at [www.commsology.com/platforms/proxmox](https://www.commsology.com/platforms/proxmox/) (tutorials) and [www.commsology.com/guides/proxmox](https://www.commsology.com/guides/proxmox/) (concepts and troubleshooting).

## Contributions

This repository does not accept pull requests or issues. It is published from a private source repository, and each publish replaces the files here, so a change made here would be overwritten. Use the contact details on the site for corrections.

## Licence

Apache-2.0. See `LICENSE`.
