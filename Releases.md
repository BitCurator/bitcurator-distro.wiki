**Looking for past releases? Scroll down to "Release Notes" for all available versions**. If you can't find the information about the BitCurator software you need on this page, contact us via the [BitCurator Users Group](//groups.google.com/forum/?fromgroups#!forum/bitcurator-users).

## [Current Release](#current-release)

The current release is **4.2.1**.

You can install BitCurator on a dedicated host by following the instructions in the README at the link below:

[**BitCurator Saltstack Repository**](https://github.com/bitcurator/bitcurator-salt) 

Our latest installer conveniently configures any stock Ubuntu 22.04LTS or 20.04LTS install to operate as a BitCurator environment. Need help installing Ubuntu before getting started? You can find detailed instructions in the [**Install Ubuntu Desktop**](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop#1-overview) tutorial.

***

## [Pre-Built VirtualBox VM](#prebuilt-vm)

Pre-built virtual machines are available for some past releases. Note that VMs may not always be available for the current release. VMs for some recent releases can be downloaded using the links in the "Release Notes" section below. 

VMs will autologin by default when started. The default user and password are both **bcadmin**.

***

## [Quickstart Guide](#quickstart-guide)

[**BitCurator 4.x.x Quickstart Guide**](http://distro.ibiblio.org/bitcurator/docs/BitCurator-Quickstart-v4.x.x.pdf) (current)

The Quickstart Guide includes instructions to assist you in deploying BitCurator to a current (22.04 or 20.04) LTS release of Ubuntu. This document is undergoing maintenance, and additional instruction on included tools will be added over time.

[**BitCurator 2.2.x Quickstart Guide**](http://distro.ibiblio.org/bitcurator/docs/BitCurator-Quickstart-v2.2.pdf) (legacy)

The legacy Quickstart Guide includes detailed instructions to assist you in setting up the VM (and/or installing the environment on a dedicated host) and help you get started with common tools in the environment. Please note that the BitCurator 2.x branch is no longer actively maintained.

## [Technical Requirements](#technical-requirements)

**The BitCurator environment will run on most modern Intel- or AMD-based hardware. BitCurator cannot currently be deployed on Apple hardware using Apple silicon (M1 or later). Using BitCurator in a production environment? Many of the tools included with BitCurator are computationally intensive. We recommend running BitCurator on a machine with an Intel Core i7 (11th gen or newer) or AMD Ryzen 7 (5th gen or newer) processor, 32GB RAM, and the primary OS installed on an NVMe SSD.**

For large disk images, data-intensive tasks, and workflows that require the use of hardware write-blockers, the environment should be installed on the host machine as a dedicated operating system.

## [Support and End of Life](#support-eol)

BitCurator tracks the lifecycle of Ubuntu LTS releases. Each LTS release has a lifespan of five years, after which security and package updates are no longer available for the core operating system. BitCurator-specific installers and tools are community supported; additional details on support mechanisms can be found on the BitCurator Consortium (https://bitcuratorconsortium.org/) site.

* BitCurator 4.x (when deployed on Ubuntu 22.04LTS): End of life on April 30, 2027
* BitCurator 3.x (when deployed on Ubuntu 20.04LTS): End of life on April 30, 2025
* BitCurator 2.x (Ubuntu 18.04LTS-based) releases: End of life on April 30, 2023.
* BitCurator 1.x (Ubuntu 16.04LTS-based) releases: End of life on April 30, 2021.

## [Release Notes](#release-notes)

Past releases of the virtual machine and installation ISO are listed here, with abbreviated release notes for major milestones. See the [Release History](https://github.com/BitCurator/bitcurator-distro/wiki/Release-History) page for notes on past releases and changes over time.

**Ubuntu 22.04LTS (Jammy) and 20.04LTS (Focal) combined releases:**
* [4.2.1](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.2.1) (October 6, 2022). See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Theme and terminal color palettes updated
  * Desktop icon adjustments for consistency between 20.04 and 22.04 deployments
  * Removed some outdated docs

* [4.2.0](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.2.0) (September 26, 2022). See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Updated BitCurator Mounter and Policyapp scripts
  * Updated identify_filenames.py for compatibility
  * Theme configuration and terminal theme updated

* [4.1.0](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.1.0) (September 25, 2022). See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Reinstated ewftools apt package
  * Updates for nsrllookup build/install support

* [4.0.0](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.0.0) (September 25, 2022). See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.

**Ubuntu 20.04LTS (Focal) based releases:**
* Interim (3.0.0 and 3.0.1 releases) not currently linked. Additional information on request.

**Ubuntu 18.04LTS (Bionic) based releases:**
* [2.2.24 VM](https://distro.ibiblio.org/bitcurator/BitCurator-2.2.24.tar.gz) [[**SHA256**]](https://distro.ibiblio.org/bitcurator/BitCurator-2.2.24.tar.gz.sha256) and [Installer](https://github.com/bitcurator/bitcurator-distro-installer) (January 11, 2022)
  * Fixed a mount handling bug in fmount
  * Updated source checkouts for lightgrep and dumpfloppy
  * Ubuntu kernel and security updates

* [2.2.20 VM](https://distro.ibiblio.org/bitcurator/BitCurator-2.2.20.tar.gz) and [Installer](https://github.com/bitcurator/bitcurator-distro-installer) (November 23, 2021)
  * Sleuthkit to 4.11.1
  * Ubuntu kernel and security updates

* [2.2.18 VM](https://distro.ibiblio.org/bitcurator/BitCurator-2.2.18.tar.gz) and [Installer](https://github.com/bitcurator/bitcurator-distro-installer) (November 3, 2021)
  * Default user part of vboxsf group again in pre-built VM
  * Sleuthkit to 4.11.0
  * Fixed a recent matplotlib install dependency issue