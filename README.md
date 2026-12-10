<!--
  OpenWrt Build Scripts
  Documentation: 简体中文 / English
-->

<div align="center">

# OpenWrt Build Scripts

**面向 OpenWrt / ImmortalWrt 开发、构建与固件维护的实用脚本集**  
*A practical toolkit for OpenWrt / ImmortalWrt development, builds, and firmware maintenance.*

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

[简体中文](#简体中文) · [English](#english) · [脚本目录](#脚本一览) · [使用说明](#使用说明)

</div>

---

## 简体中文

### 项目简介

**OpenWrt Build Scripts** 是一组用于 OpenWrt / ImmortalWrt 开发与固件维护的 Shell 工具脚本，覆盖构建环境初始化、LuCI 应用开发辅助、版本标签生成、固件文件系统处理，以及设备调试等常见任务。

仓库以独立脚本为组织方式。你可以按需选用其中的工具，也可以将它们集成到自己的固件开发流程中，减少重复操作。

### 脚本一览

| 脚本 | 功能 | 适用场景 |
| --- | --- | --- |
| [`init_build_environment.sh`](./init_build_environment.sh) | 初始化 OpenWrt 编译环境，配置软件源并安装编译依赖、工具链及辅助工具。 | Debian / Ubuntu x86_64 构建主机 |
| [`create_acl_for_luci.sh`](./create_acl_for_luci.sh) | 为 LuCI 应用生成 rpcd ACL 权限描述文件，支持自动扫描和手动指定。 | LuCI 应用开发 |
| [`create_ucitrack_for_luci.sh`](./create_ucitrack_for_luci.sh) | 根据 UCI 配置和 init.d 服务生成 ucitrack 配置。 | LuCI 配置变更与服务重载 |
| [`convert_translation.sh`](./convert_translation.sh) | 批量转换 LuCI 简体中文翻译文件的语言标识、目录及文件命名。 | LuCI 中文本地化维护 |
| [`maketag.sh`](./maketag.sh) | 更新发布版本信息、feeds 锁定信息及下载地址，并创建版本 Git 标签。 | ImmortalWrt / LEDE 版本发布 |
| [`modify-firmware.sh`](./modify-firmware.sh) | 提取固件内核和 SquashFS 文件系统，支持修改后重新打包。 | 固件分析与定制 |
| [`xiaomi_ssh_calc_pwd.sh`](./xiaomi_ssh_calc_pwd.sh) | 根据设备序列号计算脚本支持的小米设备 SSH 密码。 | 设备调试与维护 |

### 环境要求

- Linux 环境；具体依赖以所使用的脚本为准。
- 建议在执行前阅读脚本内容，确认目标目录、系统版本及操作影响。
- `init_build_environment.sh` 当前面向 **x86_64** 构建主机，要求以 **root** 身份运行，并根据系统发行版代号选择软件源和工具链。
- 固件处理脚本需要相应的 SquashFS、fakeroot 和固件工具；请先确认本机已安装所需命令。

### 使用说明

先克隆仓库：

```bash
git clone https://github.com/MinimaxFlora/build-scripts.git
cd build-scripts
```

脚本可直接执行，也可以通过 Bash 调用。以下示例展示常见入口；执行前请先查看对应脚本的帮助信息或源码。

#### 1. 初始化编译环境

> **注意：** 此脚本需要 root 权限，会调整 APT 软件源、执行系统升级并安装大量编译依赖。建议在专用构建机或干净的虚拟机中运行，不要在不了解影响的生产服务器上直接执行。

```bash
sudo bash init_build_environment.sh
```

#### 2. 生成 LuCI ACL 文件

自动扫描并生成：

```bash
bash create_acl_for_luci.sh -a
```

手动指定 LuCI 应用名和 UCI 配置名：

```bash
bash create_acl_for_luci.sh -m -l luci-app-example -n example
```

清理脚本生成的状态记录：

```bash
bash create_acl_for_luci.sh -c
```

#### 3. 生成 LuCI ucitrack 文件

自动扫描：

```bash
bash create_ucitrack_for_luci.sh -a
```

手动指定应用、配置名和 init.d 服务名：

```bash
bash create_ucitrack_for_luci.sh -m -l luci-app-example -n example -i example
```

#### 4. 转换 LuCI 中文翻译文件

在需要处理的 LuCI 源码树根目录中运行脚本：

```bash
bash /path/to/build-scripts/convert_translation.sh
```

建议先提交或备份当前工作区。该脚本会直接重命名文件和目录，并修改翻译文件及 Makefile 内容。

#### 5. 创建 ImmortalWrt / LEDE 版本标签

在符合脚本要求的源码分支根目录中运行。当前分支名称需要以对应版本号的主次版本结尾，例如 `openwrt-24.10`：

```bash
/path/to/build-scripts/maketag.sh -v 24.10.0
```

脚本还支持自定义 Git 作者、邮箱、GPG 签名参数和下载基础地址。执行前请检查 `feeds.conf.default`、Git 工作区状态及当前分支；脚本会修改多个源码文件并创建 Git 提交和标签。

#### 6. 解包与重新打包固件

在准备好的工作目录中执行：

```bash
bash modify-firmware.sh extract firmware.bin
```

解包后会生成 `kernel.bin` 和 `squashfs-root/`。完成根文件系统修改后，重新打包：

```bash
bash modify-firmware.sh create new-firmware.bin
```

请使用与目标固件格式匹配的工具链，并保留原始固件备份。不同设备的分区布局和镜像格式可能不同，重打包结果需要自行验证。

#### 7. 计算小米设备 SSH 密码

交互式输入序列号：

```bash
bash xiaomi_ssh_calc_pwd.sh
```

也可以直接传入序列号：

```bash
bash xiaomi_ssh_calc_pwd.sh '<device-serial-number>'
```

该脚本按其内置算法计算密码，适用范围以脚本实现为准。请仅用于你拥有或获准管理的设备。

### 注意事项

- **先备份，再执行。** 部分脚本会直接修改系统软件源、源码文件、目录结构或固件镜像。
- 不同 OpenWrt / ImmortalWrt 分支、Linux 发行版和固件格式可能存在差异，请在实际环境中验证。
- 自动生成的 ACL、ucitrack 和翻译文件结果应在提交前人工检查。
- 本仓库脚本不保证适用于所有设备、所有固件或所有构建环境。

### 许可证

本项目采用 **GNU General Public License v2.0（GPL-2.0）** 发布，详情请查看 [LICENSE](./LICENSE)。

---

## English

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
