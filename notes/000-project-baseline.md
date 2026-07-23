# Project Baseline

## Goal

Record the starting point before modifying either machine.

## Home server candidate

* Apple MacBook Pro A1708
* 13-inch model without Touch Bar
* Non-functional internal display
* Currently running macOS Ventura
* External display available through a USB-C hub
* Planned operating system: Ubuntu Server
* Planned role: always-available infrastructure node

## Workstation

* AMD Ryzen 5 9600X
* AMD Radeon RX 9060 XT
* 32 GB RAM
* 1 TB SSD
* Currently running Windows
* Planned operating system: Fedora Linux
* Planned role: workstation and compute node

## Network

* BSNL internet connection
* Syrotech `SY-GPON-2010-WADONT`
* TP-Link Archer AX10
* MacBook server IP reservation planned as `192.168.1.50`
* Cloudflare Tunnel planned for public website access

## First milestone

Move the existing Next.js and Tailwind portfolio website from Hostinger to the MacBook home server.

## Constraints

* The MacBook internal display does not work.
* Ubuntu installation must be completed using an external display.
* Bootable USB detection through the USB-C hub may be unreliable.
* The desktop will not remain powered on continuously.
* No service should depend on the desktop for basic website availability.
* Credentials and private network information must not be committed to GitHub.
