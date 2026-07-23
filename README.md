# Practical Homelab

A documented homelab built using an older MacBook and a Ryzen desktop.

The project focuses on practical Linux administration, networking, containers, self-hosting and infrastructure architecture.

## Current hardware

### Home server

* Apple MacBook Pro A1708
* 13-inch model without Touch Bar
* Non-functional internal display
* macOS Ventura at the start of the project
* Planned Ubuntu Server installation
* Intended to run lightweight, always-available services

### Workstation and compute node

* AMD Ryzen 5 9600X
* AMD Radeon RX 9060 XT
* 32 GB RAM
* 1 TB SSD
* Planned Fedora Linux workstation
* Intended for development, gaming and compute-intensive workloads

## First milestone

Migrate an existing Next.js and Tailwind portfolio website from Hostinger to the home server.

The deployment should:

* remain accessible through the existing domain;
* avoid directly exposing router ports;
* be reproducible from version-controlled configuration;
* remain available when the Ryzen desktop is switched off;
* provide a safe rollback path during migration.

## Repository structure

```text
practical-homelab/
├── notes/       # Engineering implementation notes
├── decisions/   # Architecture Decision Records
├── configs/     # Sanitised configuration examples
├── scripts/     # Reusable automation and verification scripts
└── diagrams/    # Architecture diagrams
```

## Principles

* Reuse existing hardware where practical.
* Understand a problem before automating it.
* Include security in the initial design.
* Keep configuration reproducible.
* Document important decisions and trade-offs.
* Avoid unnecessary complexity.
* Never commit credentials or private infrastructure details.

## Progress

* [x] Create the project repository
* [ ] Record the initial technical baseline
* [ ] Install Ubuntu Server on the MacBook
* [ ] Configure secure remote administration
* [ ] Install the container runtime
* [ ] Deploy the portfolio locally
* [ ] Configure secure public access
* [ ] Migrate the domain
* [ ] Add monitoring and backups
