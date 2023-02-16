**Looking for past releases? Scroll down to "Release Notes" for all available versions**. If you can't find the information about the BitCurator software you need on this page, contact us via the [BitCurator Users Group](//groups.google.com/forum/?fromgroups#!forum/bitcurator-users).

## [Current Release](#current-release)

The current release is **4.4.1**.

You can try BitCurator in VirtualBox using our pre-built Virtual Appliance (OVF 1.0) file:

[**Download the BitCurator 4.4.1 virtual appliance**](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.1.ova) [(SHA256)](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.1.ova.sha256)

You can install BitCurator on a dedicated host or in your own VM by following the instructions in the README at the link below:

[**Install BitCurator using our Saltstack repository**](https://github.com/bitcurator/bitcurator-salt) 

Our latest installer conveniently configures any stock Ubuntu 22.04LTS or 20.04LTS install to operate as a BitCurator environment. Need help installing Ubuntu before getting started? You can find detailed instructions in the [**Install Ubuntu Desktop**](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop#1-overview) tutorial. 

You can also find detailed installation instructions on both the installation process and using the Virtual Appliance in our Quickstart Guide, below.

***

## [Quickstart Guide](#quickstart-guide)

[**BitCurator 4.x.x Quickstart Guide**](http://distro.ibiblio.org/bitcurator/docs/BitCurator-Quickstart-v4.x.x.pdf) **(current)**

The Quickstart Guide includes instructions to assist you in deploying BitCurator to a current (22.04 or 20.04) LTS release of Ubuntu. This document is undergoing maintenance, and additional instruction on included tools will be added over time.

Quickstart Guides are also available for some of our legacy releases. Please note that legacy releases are not actively maintained.

* [BitCurator 2.2.x Quickstart Guide](http://distro.ibiblio.org/bitcurator/docs/BitCurator-Quickstart-v2.2.pdf) (legacy)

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
* [4.4.1](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.4.1) and [4.4.1 Virtual Appliance](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.1.ova) [(SHA256)](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.1.ova.sha256) (February 16, 2023).  See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Fixes the Kitware key issue identified in https://github.com/BitCurator/bitcurator-salt/issues/29
  * Use xdg-user-dir to determine Desktop path, see https://github.com/BitCurator/bitcurator-salt/pull/28

* [4.4.0](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.4.0) and [4.4.0 Virtual Appliance](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.0.ova) [(SHA256)](https://distro.ibiblio.org/bitcurator/BitCurator-4.4.0.ova.sha256) (November 4, 2022).  See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Fixes the user/group issue identified in https://github.com/BitCurator/bitcurator-salt/issues/25
  * Adds a workflow to monitor updates for bulk-reviewer
  * Updates repo configs in preparation for the deprecation of apt-key

* [4.3.0](https://github.com/BitCurator/bitcurator-salt/releases/tag/v4.3.0) and [4.3.0 Virtual Appliance](https://distro.ibiblio.org/bitcurator/BitCurator-4.3.0.ova) [(SHA256)](https://distro.ibiblio.org/bitcurator/BitCurator-4.3.0.ova.sha256) (October 25, 2022). See README at https://github.com/bitcurator/bitcurator-salt for instructions on deploying release using bitcurator-cli.
  * Added Bulk Reviewer as a default tool in the environment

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