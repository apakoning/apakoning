# Alain A.P. Koningverdraag

**Linux systems administration · Infrastructure troubleshooting · Bash and Python automation**

IT professional with 26+ years of hands-on experience across Linux, FreeBSD, Windows and macOS. My work includes workstation deployment, networking, infrastructure support and solving practical system problems.

I use this GitHub to document tools built from real administration and troubleshooting needs, while developing my cloud and automation skills.

## Featured projects

| Project | What it does | Skills demonstrated |
| --- | --- | --- |
| [GNS3 for RHEL](https://github.com/apakoning/gns3-rhel) | Sets up a virtual networking lab on Red Hat Enterprise Linux so you can build and test networks without physical routers or switches. Automates installation and supporting tools. GNS3 tested successfully on bare-metal RHEL 9.3, 9.8, 9.9 and 10.3 systems. Installer also validated on RHEL 9.9 VMs. RHEL 10.3 installer support is in a [draft PR](https://github.com/apakoning/gns3-rhel/pull/1), pending a clean-install test. | Bash, Python, RHEL, dependency management, KVM/QEMU, networking, regression testing, GitHub Actions |
| [Linux System Inventory](https://github.com/apakoning/linux-system-inventory) | Creates a searchable report of a Linux computer's hardware, installed software, storage, networking and services, making it easier to document systems and investigate problems. | Bash, Linux diagnostics, RHEL/DNF, system documentation |
| [Network Analyzer](https://github.com/apakoning/network-analyzer) | Measures internet speed and connection responsiveness over time, then creates graphs and summaries to help spot performance problems. | Python, Bash, CSV processing, pandas, matplotlib, networking |
| [Termcap Auto Wizard](https://github.com/apakoning/TermcapAutoWizard) | Makes Linux help manuals easier to read by adding colour to headings and highlighted text, with themes suited to your terminal. | Bash, terminal capabilities, interactive CLI design |
| [DaVinci Resolve Setup for RHEL](https://github.com/apakoning/Handy-Scripts/blob/main/video/davinci_resolve_rhel95_setup.sh) | Helps take the hassle out of getting DaVinci Resolve running on RHEL. Checks and installs supporting libraries, with optional NVIDIA setup, so you can spend less time chasing dependencies and more time editing. Resolve tested successfully on bare-metal RHEL 9.3, 9.8, 9.9 and 10.3. The RHEL 10.3 setup required a zlib package-check workaround; the published helper is still being updated for EL10. | Bash, RHEL/DNF, dependency management, NVIDIA/CUDA, GPU diagnostics |
| [Handy-Scripts](https://github.com/apakoning/Handy-Scripts) | A collection of practical tools for checking Linux systems, troubleshooting problems, testing networks, managing local services and preparing backups. | Linux administration, troubleshooting, automation |

## RHEL 9 vs. RHEL 10.3 — notes from the workstation

Both GNS3 and DaVinci Resolve have been run successfully on bare-metal RHEL 9.3, 9.8, 9.9 and 10.3. The RHEL 9 upgrades did not disrupt either application in my setup. Moving to RHEL 10.3 took a little more hands-on work, but the newer platform has some welcome advantages.

| | RHEL 9 series | RHEL 10.3 |
| --- | --- | --- |
| DaVinci Resolve | Established dependency packages and Xorg support made setup more straightforward. | The zlib-compatible library was already present, but Resolve's installer did not recognise its new package name. Bypassing that package check after verifying the library resolved the installation blocker. |
| GNS3 | Mature setup using Python 3.11 in a dedicated environment, with QEMU/KVM and established desktop integration. | Newer system Python (3.12) is a useful starting point, but Python environment, Qt and desktop integration required additional attention. |
| Overall experience | Fewer surprises with existing third-party applications and installation scripts. | A more modern foundation, with some extra work adapting to changed packaging and the Wayland-based desktop. |

RHEL 10.3 is not necessarily missing more dependencies; sometimes the functionality is already there under a different package name or implementation. Knowing that distinction can save a surprising amount of troubleshooting time.

These are practical observations from my workstation, not formal benchmarks or a guarantee of compatibility on every hardware configuration. Clean-install validation of the updated EL10 automation remains separate from successful application testing.

## Technical foundation

Linux and FreeBSD · RHEL · Bash · TCP/IP and networking · System administration · Hardware diagnostics · Root cause analysis · Technical support

## Current study and development

- Working toward RHCSA certification and strengthening enterprise Linux administration.
- Developing Python automation and practical AWS knowledge.
- Studying Ansible and Terraform for repeatable infrastructure management.
- Exploring the deployment and operation of local AI systems.

Projects distinguish working functionality from environment-specific experiments. New work will be added as it is built and documented.

## Connect

[LinkedIn](https://www.linkedin.com/in/alain-koningverdraag/)
