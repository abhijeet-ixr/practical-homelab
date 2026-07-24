# Project Baseline

## Goal

Build a practical two-node homelab using hardware that is already available.

The first milestone is to migrate an existing Next.js and Tailwind portfolio website from Hostinger to the home server.

## Hardware

### Home server candidate

* Apple MacBook Pro A1708
* 13-inch model without Touch Bar
* Internal display is not functional so will convert it to headless
* Currently running macOS Ventura
* Planned operating system: Ubuntu Server 26.04 LTS
* Planned role: host lightweight services that need steady availability

### Workstation and compute node

* AMD Ryzen 5 9600X
* AMD Radeon RX 9060 XT
* 32 GB RAM
* 1 TB SSD
* Currently running Windows
* Planned operating system: Fedora Linux
* Planned role: development, occasional gaming and compute-intensive workloads

## Initial architecture

The MacBook will be the always-available infrastructure node.

The Ryzen desktop will provide additional CPU, memory and GPU capacity when it is switched on. The portfolio must not depend on the desktop being available.

## First milestone

Migrate the existing portfolio website to the MacBook while preserving:

* the existing domain;
* HTTPS access;
* a safe rollback path;
* repeatable deployment;
* secure public access without direct router port forwarding.

## Constraints

* The MacBook installation must be completed using an external display.
* Bootable USB detection through the USB-C hub may be unreliable.
* The Ryzen desktop will not remain switched on continuously.
* The current website should remain on Hostinger until the new deployment is tested.
* Credentials and private infrastructure details must not be committed to this repository.

## Next step

Prepare the headless MacBook, back up any required macOS data and install Ubuntu Server.
