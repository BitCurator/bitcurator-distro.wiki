**Looking for past releases? Scroll down to "Release Notes" for all available versions**. If you can't find the information about the BitCurator software you need on this page, contact us via the [BitCurator Users Group](//groups.google.com/forum/?fromgroups#!forum/bitcurator-users).

## [Current Release](#current-release)

**NOTICE: Due to a recent repository migration of the 3rd party configuration tooling used by BitCurator, install attempts will fail. We are working quickly to address the problem, and expect to have a new installer and updated release available soon.**

The current release is **4.5.0**.

Install BitCurator on a dedicated host or in your own VM by following the instructions in the README at the link below:

[**Install BitCurator using our Saltstack repository**](https://github.com/bitcurator/bitcurator-salt) 

Our installer configures any stock Ubuntu 24.04LTS, 22.04LTS, or 20.04LTS OS to operate as a BitCurator environment. Need help installing Ubuntu before getting started? You can find detailed instructions in the [**Install Ubuntu Desktop**](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop#1-overview) tutorial. 

You can also find detailed installation instructions on both the installation process and using the Virtual Appliance in our Quick Start Guide, below.

***

## [Quick Start Guide](#quick-start-guide)

[**BitCurator Quick Start Guide (Current)**](https://github.com/BitCurator/bitcurator-distro/wiki/BitCurator-Quick-Start-Guide)

The Quick Start Guide includes instructions to assist you in deploying BitCurator to a current (24.04, 22.04 or 20.04) LTS release of Ubuntu. This document is undergoing maintenance, and additional instruction on included tools will be added over time. Quick Start Guides for earlier major releases of BitCurator are listed below:

* [**BitCurator Quick Start Guide (4.x.x)**](https://github.com/BitCurator/bitcurator-distro/wiki/BitCurator-Quick-Start-Guide-(4.x.x))

## [System Requirements](#system-requirements)

The BitCurator environment will run on most modern Intel- or AMD-based hardware that meets Ubuntu's minimum system requirements (https://help.ubuntu.com/community/Installation/SystemRequirements). BitCurator cannot currently be deployed on Apple hardware using Apple silicon (M1 or later). 

Many of the included tools are computationally intensive. For large disk images, data-intensive tasks, and workflows that require the use of hardware write-blockers, the environment should be installed on a host machine as a dedicated operating system, rather than as a VM.

## [Support and End of Life](#support-eol)

BitCurator tracks the lifecycle of Ubuntu LTS releases. Each LTS release has a lifespan of five years, after which security and package updates are no longer available for the core operating system. BitCurator-specific installers and tools are community supported; additional details on support mechanisms can be found on the BitCurator Consortium (https://bitcuratorconsortium.org/) site.

* BitCurator 5.x (when deployed on Ubuntu 24.04LTS): End of life on April 20, 2029
* BitCurator 4.x (when deployed on Ubuntu 22.04LTS): End of life on April 20, 2027
* BitCurator 3.x (when deployed on Ubuntu 20.04LTS): End of life on April 20, 2025

## [Release Notes](#release-notes)

Abbreviated release notes for major milestones can be found on the the [Release History](https://github.com/BitCurator/bitcurator-distro/wiki/Release-History) page.