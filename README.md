<!--
  OpenWrt Build Scripts
  Documentation: English
-->

<div align="center">

# OpenWrt Build Scripts

**A practical toolkit for OpenWrt / ImmortalWrt development, builds, and firmware maintenance.**

<p>
  <a href="https://github.com/MinimaxFlora/build-scripts/actions/workflows/pages.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/MinimaxFlora/build-scripts/pages.yml?branch=master&style=flat-square&label=Pages%20Deployment" alt="Pages Deployment">
  </a>
  <a href="https://github.com/MinimaxFlora/build-scripts/blob/master/LICENSE">
    <img src="https://img.shields.io/github/license/MinimaxFlora/build-scripts?style=flat-square" alt="License">
  </a>
  <a href="https://github.com/MinimaxFlora/build-scripts">
    <img src="https://img.shields.io/github/last-commit/MinimaxFlora/build-scripts?style=flat-square" alt="Last Commit">
  </a>
  <a href="https://github.com/MinimaxFlora/build-scripts">
    <img src="https://img.shields.io/github/repo-size/MinimaxFlora/build-scripts?style=flat-square" alt="Repository Size">
  </a>
</p>

[简体中文](README_zh.md) · English · [Script catalog](#script-catalog) · [Getting started](#getting-started)

</div>

---

### Overview

**OpenWrt Build Scripts** is a collection of shell utilities for OpenWrt / ImmortalWrt development and firmware maintenance. It brings together common tasks such as build-host preparation, LuCI application development, release tag generation, firmware filesystem operations, and device troubleshooting.

The scripts are maintained as standalone tools. Use only what you need, or integrate them into your own firmware development workflow to reduce repetitive work.

### Script Catalog

| Script | Description | Typical use |
| --- | --- | --- |
| [`init_build_environment.sh`](./init_build_environment.sh) | Prepares an OpenWrt build host by configuring package sources and installing build dependencies, toolchains, and utilities. | Debian / Ubuntu x86_64 build hosts |
| [`create_acl_for_luci.sh`](./create_acl_for_luci.sh) | Generates rpcd ACL permission descriptors for LuCI applications, with automatic and manual modes. | LuCI application development |
| [`create_ucitrack_for_luci.sh`](./create_ucitrack_for_luci.sh) | Generates ucitrack configuration from UCI config files and init.d service scripts. | LuCI configuration reload handling |
| [`convert_translation.sh`](./convert_translation.sh) | Converts Simplified Chinese LuCI translation identifiers, directory names, and file names. | LuCI localization maintenance |
| [`maketag.sh`](./maketag.sh) | Updates release metadata, feed revisions, and download URLs, then creates a version Git tag. | ImmortalWrt / LEDE releases |
| [`modify-firmware.sh`](./modify-firmware.sh) | Extracts the kernel and SquashFS filesystem from a firmware image and rebuilds the image after modifications. | Firmware inspection and customization |
| [`xiaomi_ssh_calc_pwd.sh`](./xiaomi_ssh_calc_pwd.sh) | Calculates SSH passwords for the Xiaomi devices supported by the script, based on the device serial number. | Device troubleshooting and maintenance |

### Requirements

- A Linux environment; requirements vary by script.
- Review each script before running it, especially its target directory and system-level operations.
- `init_build_environment.sh` currently targets **x86_64** build hosts and must be run as **root**. It selects package sources and toolchain versions based on the detected distribution release.
- Firmware operations require the relevant SquashFS, fakeroot, and firmware utilities to be installed.

### Getting Started

Clone the repository:

```bash
git clone https://github.com/MinimaxFlora/build-scripts.git
cd build-scripts
```

The scripts can be executed directly or invoked with Bash. The examples below show common entry points. Check each script's usage output or source before running it.

#### 1. Prepare a build environment

> **Warning:** This script requires root privileges. It changes APT repositories, performs a system upgrade, and installs a large set of build dependencies. Use a dedicated build machine or a clean virtual machine; do not run it on a production server without reviewing its effects.

```bash
sudo bash init_build_environment.sh
```

#### 2. Generate LuCI ACL files

Automatically scan applications:

```bash
bash create_acl_for_luci.sh -a
```

Manually specify the LuCI application and UCI config name:

```bash
bash create_acl_for_luci.sh -m -l luci-app-example -n example
```

Clear generated status files:

```bash
bash create_acl_for_luci.sh -c
```

#### 3. Generate LuCI ucitrack files

Automatically scan applications:

```bash
bash create_ucitrack_for_luci.sh -a
```

Manually specify the application, config name, and init.d service:

```bash
bash create_ucitrack_for_luci.sh -m -l luci-app-example -n example -i example
```

#### 4. Convert LuCI Chinese translations

Run the script from the root of the LuCI source tree you want to process:

```bash
bash /path/to/build-scripts/convert_translation.sh
```

Commit or back up your working tree first. The script renames files and directories and edits translation files and Makefile references in place.

#### 5. Create an ImmortalWrt / LEDE release tag

Run the script from the root of a supported source branch. The current branch name is expected to end with the matching major and minor version, for example `openwrt-24.10`:

```bash
/path/to/build-scripts/maketag.sh -v 24.10.0
```

Optional arguments allow you to override the Git author, email, GPG signing settings, and download base URL. Before running it, review `feeds.conf.default`, ensure the Git working tree is in the expected state, and verify the current branch. The script modifies source files and creates Git commits and a tag.

#### 6. Extract and rebuild firmware

Run the extraction command in a prepared working directory:

```bash
bash modify-firmware.sh extract firmware.bin
```

The script creates `kernel.bin` and `squashfs-root/`. After modifying the root filesystem, rebuild the image:

```bash
bash modify-firmware.sh create new-firmware.bin
```

Use tools compatible with the target image format and keep an untouched copy of the original firmware. Partition layouts and image formats vary by device, so validate the rebuilt image before use.

#### 7. Calculate a Xiaomi device SSH password

Enter the serial number interactively:

```bash
bash xiaomi_ssh_calc_pwd.sh
```

Or pass the serial number as an argument:

```bash
bash xiaomi_ssh_calc_pwd.sh '<device-serial-number>'
```

The script implements a specific built-in calculation method. Its applicability is limited to the devices and formats supported by that implementation. Use it only on devices you own or are authorized to administer.

### Notes

- **Back up before execution.** Some scripts modify system package sources, source files, directory names, or firmware images in place.
- Behavior may vary across OpenWrt / ImmortalWrt branches, Linux distributions, and firmware formats. Validate the result in your own environment.
- Review generated ACL, ucitrack, and translation files before committing them.
- This repository does not guarantee compatibility with every device, firmware image, or build environment.

### License

This project is distributed under the **GNU General Public License v2.0 (GPL-2.0)**. See [LICENSE](./LICENSE) for the full license text.

---

<div align="center">

**OpenWrt Build Scripts** · Built for practical firmware development

</div>
