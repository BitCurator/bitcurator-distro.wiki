**Looking for past releases? Scroll down to "Release Notes" for all available versions**. If you can't find the information about the BitCurator software you need on this page, contact us via the [BitCurator Users Group](//groups.google.com/forum/?fromgroups#!forum/bitcurator-users).

## [Current Release](#current-release)

The current release is **4.0.0**.

You can install BitCurator on a dedicated host by following the instructions in the README at the link below:

[**BitCurator Distro**](https://github.com/bitcurator/bitcurator-salt) 

Our latest installer conveniently configures any stock Ubuntu 22.04LTS or 20.04LTS install to operate as a BitCurator environment. Need help installing Ubuntu before getting started? You can find detailed instructions in the [**Install Ubuntu Desktop**](https://ubuntu.com/tutorials/tutorial-install-ubuntu-desktop#1-overview) tutorial.

***

## [Pre-Built VirtualBox VM](#prebuilt-vm)

Pre-built virtual machines are available for some past releases. Note that VMs may not always be available for the current release. VMs for some recent releases can be downloaded using the links in the "Release Notes" section below. 

VMs will autologin by default when started. The default user and password are both **bcadmin**.

***

## [Quickstart Guide](#quickstart-guide)

[**BitCurator 4.0.0 Quickstart Guide**](http://distro.ibiblio.org/bitcurator/docs/BitCurator-Quickstart-v4.0.0.pdf) (current)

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

Past releases of the virtual machine and installation ISO are listed here, with abbreviated release notes for major milestones. Some releases are not distributed as an ISO, but any release can be installed using the installer linked in each section below.

**Ubuntu 22.04LTS (Jammy) and 20.04LTS (Focal) combined releases:**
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

* [2.2.16 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (August 10, 2021)
  * Package install fixes

* [2.2.14 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (July 20, 2021)
  * Fixed install procedure for bulk extractor
  * Updated siegfried install to point to new repo

* [2.2.12 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (March 31, 2021)
  * Hardware compatibility updates and bugfixes via latest Ubuntu kernel and package updates
  * Fixed an issue with pytsk install, now uses PyPI package
  * Updated Sleuthkit (4.10.2)

* [2.2.10 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (September 11, 2020)
  * Hardware compatibility updates and bugfixes via latest Ubuntu kernel and package updates
  * Updated Sleuthkit (4.10.0) and regripper

* [2.2.8 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (May 26, 2020)
  * Hardware compatibility updates and bugfixes via latest Ubuntu kernel and package updates
  * Reinstated DKMS package

* [2.2.6 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (Feb 14, 2020)
  * Hardware compatibility updates and bugfixes via Ubuntu 18.04.4LTS
  * Removed some unused materials

* [2.2.4 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (Feb 14, 2020)
  * Hardware compatibility updates and bugfixes via Ubuntu 18.04.4LTS
  * Added hashrat

* [2.2.2 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (Feb 9, 2020)
  * Install logging improvements, bitcurator-install.log moved to /var/log
  * Fixed TSK to a release for stability
  * Reinstated ficlam support materials not included in TSK releases
  * Package cleanup

* [2.2.0 Installer](https://github.com/bitcurator/bitcurator-distro-installer) (Feb 5, 2020)
  * Core OS and security updates
  * VirtualBox 6.1.2 guest additions in VM
  * First release of new installer; BitCurator no longer distributed as ISO respin
  * Dropped all Python 2 packages, tools, and libraries with Python 2 dependencies (including legacy respin tools)
  * Dropped pyExifToolGUI (see discontinued notice at https://github.com/hvdwolf/pyExifToolGUI)
  * Dropped fslint (Python 2 dependency; still available from Ubuntu software center)
  * Dropped cifs-utils (Python 2 dependency; still available from Ubuntu software center)
  * Change language used in Guymager to reflect cultural heritage terminology (see https://github.com/BitCurator/bitcurator-distro-salt/pull/2)
  * PyICU now installed via pip3
  * Now log version info of git-retrieved software during install (see https://github.com/BitCurator/bitcurator-distro-bootstrap/issues/2)

* 2.0.16 VM and ISO (July 3, 2019)
  * Core OS, and security updates
  * VirtualBox 6.0.8 guest additions
* 2.0.14 VM and ISO (February 16, 2019)
  * HWE updates via Ubuntu, kernel to 4.18
  * Core OS, and security updates
  * VirtualBox 6.0.4 guest additions
* 2.0.12 VM and ISO (December 29, 2018)
  * Reverted nsrllookup to compatible version
  * Kernel, core OS, and security updates
  * VirtualBox 6.0.0 guest additions
* 2.0.10 VM and ISO (December 13, 2018)
  * Reinstated ficlam script location for local user
  * Kernel, core OS, and security updates
  * Added command line reference sheet to documentation
* 2.0.8 VM and ISO (November 13, 2018)
  * Sleuthkit to v4.6.4
  * VirtualBox additions in VM to 5.2.22
  * Kernel and package updates in base OS
* 2.0.6 VM and ISO (August 3, 2018)
  * Fixes fstab rewrite issue encountered during boots with read-only device mount management enabled
  * Read-only mount management now limited to USB devices
* 2.0.2 VM and ISO (July 27, 2018)
  * Fixes an issue related to DFXML toolset installs
* 2.0.0 VM and ISO (July 20, 2018)
  * First full 18.04LTS-based release
  * Read-only mount mechanism now disabled on boot; automounts still disabled by default
  * VM packaged with VirtualBox 5.2.16 guest extensions
  * Various support library updates
* 2.0.0-RC3 VM and ISO (July 6, 2018)
* 2.0.0-RC2 VM and ISO (June 20, 2018)
* 2.0.0-RC1 VM and ISO (June 18, 2018)

**Ubuntu 16.04LTS (Xenial) based releases: [deprecated / unsupported / no longer distributed]**

* 1.8.26 VM and ISO (June 2, 2018)
* 1.8.22 VM and ISO (April 15, 2018)
* 1.8.16 VM and ISO (January 26, 2018)
  * BitCurator reporting tool fix to eliminate "endless spinning" when processing disk images containing files with unrecognized Unicode characters
  * Updated xlsx outputs, now tracking current API for OpenPyXL 2.5.0
  * Updated Bagger to 2.7.7
  * Kernel updates and security patches tracking Ubuntu 16.04.3
  * Support library version updates
* 1.8.12 VM and ISO (August 25th, 2017)
  * Updates to core Ubuntu 16.04.3 (final Ubuntu 16.04LTS point release)
  * Support library version updates
* 1.8.10 VM and ISO (August 3rd, 2017)
* 1.8.6 VM and ISO (July 20th, 2017)
* 1.8.2 VM and ISO (May 12th, 2017)
* 1.8.0 VM and ISO (March 17th, 2017)
  * Launchers for Timothy Ryan Walsh's Brunnhilde and Richard Lehane's Siegfried (along with the tools themselves) are now included by default. They can be found in the "Forensics and Reporting" folder on the Desktop, or invoked directly from a terminal.
  * HFSExplorer updated to latest pre-release for Brunnhilde compatibility
  * Desktop folders have been renamed to more appropriately reflect the tools they encompass. "Imaging Tools" is now "Imaging and Recovery". "Forensics Tools" is now "Forensics and Reporting". "Accession Tools" is now "Packaging and Transfer".
  * nwipe (via DBAN) now included to simplify secure erasure of attached media
  * Updated Quickstart guide to reflect recent changes and tool organization. Legacy screenshots updated.
  * VirtualBox guest additions updated to 5.1.18 (VM only)
  * Various support library updates
* 1.7.112 VM and ISO (March 16th, 2017)
* 1.7.108 VM and ISO (March 11th, 2017)
* 1.7.106 VM and ISO (March 10th, 2017)
* 1.7.104 VM and ISO (February 25th, 2017)
* 1.7.102 VM and ISO (January 28th, 2017)
* 1.7.98 VM and ISO (December 22nd, 2016)
* 1.7.92 VM and ISO (November 30th, 2016)
* 1.7.90 VM and ISO (November 26th, 2016)
* 1.7.84 VM and ISO (November 14th, 2016)
* 1.7.82 VM and ISO (November 12th, 2016)
* 1.7.74 VM and ISO (November 6th, 2016)
* 1.7.62 VM and ISO (October 25th, 2016)
* 1.7.40 VM and ISO] (October 5th, 2016)
* 1.7.34 VM and ISO (August 27th, 2016)
* 1.7.32 VM and ISO (August 26th, 2016)
* 1.7.30 VM and ISO (August 17th, 2016)
* 1.7.28 VM and ISO (August 5th, 2016)
* 1.7.26 VM and ISO (July 23rd, 2016)
* 1.7.22 VM and ISO (July 14th, 2016)
  * First 16.04LTS-based release
  * Improved support for modern storage devices (including SSDs)
  * Bagger to version 2.7.1
  * FITS updated to 0.10.2
  * FIDO updated to 1.3.4
  * Updated VirtualBox Guest Additions to most recent (5.1.0)

**Ubuntu 16.04LTS (Xenial) based testing/pre-releases: [deprecated / unsupported / no longer distributed]**

* 1.7.16 VM and ISO (July 5th, 2016)
* 1.7.14 VM and ISO (June 23rd, 2016)
* 1.7.10 VM and ISO (June 22nd, 2016)
* 1.7.6 VM and ISO (June 12th, 2016)
* 1.7.4-Beta VM and ISO (June 9th, 2016)
* 1.7.2-Beta VM and ISO (April 11th, 2016)
* 1.7.0-Beta VM and ISO (April 5th, 2016)

**Ubuntu 14.04LTS (Trusty) based releases: [deprecated / unsupported / no longer distributed]**

* 1.6.22 VM and ISO (July 5th, 2016)
* 1.6.18 VM and ISO (June 23rd, 2016)
  * Fixes an issue with read-only drive mounting where certain floppy and SCSI drives were not remounted properly
  * Now includes "dumpfloppy" (https://offog.org/code/dumpfloppy/) in "Imaging Tools"
  * Latest version of bagit-python (using GitHub sources) included
  * The Sleuth Kit (TSK) libraries updated to improve NTFS volume handling, among many other fixes
  * Ubuntu "hardinfo" package now linked in "Additional Tools" (appears as "System Profiler and Benchmark") to assist in responding to problems and bug 
* 1.6.12 VM and ISO (June 12th, 2016)
* 1.6.10 VM and ISO (April 30th, 2016)
* 1.6.8 VM and ISO (April 20th, 2016)
* 1.6.6 VM and ISO (April 14th, 2016)
* 1.6.4 VM and ISO (April 11th, 2016)
* 1.6.2 VM and ISO (April 5th, 2016)
* 1.6.0 VM and ISO (January 23rd, 2016)
* 1.5.18 VM and ISO (December 24th, 2015)
* 1.5.16 VM and ISO (December 12th, 2015)
* 1.5.14 VM and ISO (November 23rd, 2015)
* 1.5.12 VM and ISO (October 26th, 2015)
* 1.5.11 VM and ISO (October 17th, 2015)
* 1.5.9 VM and ISO (September 9th, 2015)
* 1.5.8 VM and ISO (August 25th, 2015)
* 1.5.7 VM and ISO (August 14th, 2015)
* 1.5.5 VM and ISO (August 7th, 2015)
* 1.5.1 VM and ISO (July 21, 2015)
* 1.3.7 VM and ISO (May 31, 2015)
* 1.3.5 VM and ISO (May 17, 2015)
* 1.3.3 VM and ISO (April 1, 2015)
* 1.3.1 VM and ISO (March 24, 2015)
* 1.2.1 VM and ISO (December 31, 2014)
  * USB 3.0 device access (when installed as the host OS) restored
  * Startup services cleaned up
  * bulk_extractor rebuilt to accommodate Java update
* 1.2.0 VM and ISO (December 28, 2014)
  * Weekly fstrim cron job disabled to prevent unwanted changes to the contents of SSDs
  * Devices are now mounted with the loop option by default
  * VirtualBox 4.3.20 updates
  * PREMIS report generation updates (improved event support and vocab fixes) in BitCurator reporting tool
  * ssdeep updated to 2.12 (corrects bugs in signature generation code and other updates from 2.10)
  * hashdb updated to 1.1.2
  * XlsxWriter updated to 0.6.4
  * Guymager updated to latest build of 0.7.4
  * DFXML libraries updated to latest GitHub sources
  * Removed unneeded OpenCL library preventing BitCurator from booting on certain systems
  * fixed a minor application launch issue with BEViewer
  * disktype added with patches for E01 and other disk image formats
  * Ubuntu core and kernel updates
* 1.1.0 VM and ISO (October 30, 2014)
  * BitCurator Reporting Tool directory selection dialogue updated in Run All to prevent crash on first run
  * objectIdentifierType / Value entries in BitCurator PREMIS output fixed
  * VirtualBox guest additions updated to 4.3.18
  * FITS updated to 0.8.3
  * gnome-sushi included to preview various file formats (left-click on file and hit the space bar; preview pops up)
  * VLC newly included to play and examine metadata in A/V media files
  * TestDisk newly included (damaged/lost partition recovery)
  * PhotoRec newly included (damaged/lost file recovery)
  * Minor updates to Nautilus scripts (typo fixes)
* 1.0.0 VM and ISO (September 23, 2014)
  * Improved version of the BitCurator Disk Image Access tool.
* 0.9.22 VM and ISO (September 20, 2014)
* 0.9.21 VM and ISO (September 16, 2014)
* 0.9.20 VM and ISO (September 5, 2014)
* 0.9.19 VM and ISO (August 28, 2014)
* 0.9.18 VM and ISO (August 24, 2014)
* 0.9.16 VM and ISO (August 3, 2014)
* 0.9.13 VM and ISO (June 30, 2014)
* 0.9.12 VM and ISO (June 11, 2014)
* 0.9.9 VM and ISO (May 28, 2014)
* 0.9.8 VM and ISO (May 21, 2014)
* 0.9.7 VM and ISO (May 20, 2014)
* 0.9.6 VM and ISO (May 17, 2014)
* 0.9.4 VM and ISO (May 15, 2014)

**Ubuntu 12.04LTS (Precise) based releases: [No longer available / supported]**

* 0.8.4 VM and ISO (April 17, 2014) 
* 0.8.0 VM and ISO (March 19, 2014) 
* 0.7.6 VM and ISO (February 21, 2014) 
* 0.7.4 VM and ISO (February 15, 2014) 
* 0.7.0 VM and ISO (February 2, 2014) 
* 0.6.4 VM and ISO (January 24, 2014) 
* 0.6.2 VM and ISO (January 18, 2014) 
* 0.5.8 VM and ISO (December 20, 2013) 
* 0.5.6 VM and ISO (December 13, 2013) 
* 0.5.0 VM and ISO (December 6, 2013) 
* 0.4.4 VM and ISO (October 25, 2013) 
* 0.4.2 VM and ISO (October 18, 2013) 
* 0.4.0 VM and ISO (October 11, 2013) 
* 0.3.5 VM and ISO (September 10, 2013) 
* 0.3.4 VM and ISO (September 9, 2013)
* 0.3.0 VM and ISO (July 23, 2013)
* 0.3.0 VM and ISO Prerelease (July 19, 2013)
* 0.2.7 VM and ISO (June 22, 2013)
* 0.2.4 VM and ISO (May 10, 2013)
* 0.2.3 VM and ISO (March 22, 2013)
* 0.2.2 VM and ISO (March 19, 2013)

(Pre-0.2.2 releases not shown)
