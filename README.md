# DeepSeek Harness — macOS DMG Download Guide

Language / 语言切换：点击下方对应标题展开英文或中文版本。English 默认展开，中文折叠于其后。

<details open>
<summary><strong>English</strong></summary>

This document is for end users. It explains how to obtain and install the macOS desktop package (`.dmg`) of DeepSeek Harness on Apple Silicon Macs. Developers who want to build from source should refer to the main repo docs `README.md` and `PACKAGING.md`.


1. Project Overview

DeepSeek Harness (command-line name: `dsh`) is an open-source agent harness developed by DeepSeek AI. It adopts an "everything is a plugin" architecture, powered by Cordis.

This project provides a macOS desktop distribution of the framework: the complete runtime (bundled Node.js + prebuilt app closure) is packaged into a native `.app`, and installed graphically via a `.dmg` image by "dragging into Applications". After installation, a double-click launches the local Web UI — no manual Node.js setup and no command-line operations required.

License: MIT
Current version: 0.1.0-rc.7 (developer preview; breaking changes may occur)
Supported platform: macOS on Apple Silicon only (M-series chips)


2. Core Difference in Installation (Upstream CLI vs. This Graphical Build)

The most important improvement of this build is replacing the command-line-based installation flow with a purely graphical, double-click-to-install experience. The core differences are as follows:

Upstream DeepSeek Harness (official source method):
Installation and launch must be done through the command line. The typical flow is: install a Node.js environment first, then run `git clone` to clone the repo, then `pnpm install` to install dependencies, `pnpm run build` to build the project, and finally start the service via `pnpm dsh web` or `npx @deepseek-ai/dsh web`. The whole process depends on terminal commands and requires the user to have basic development environment configuration skills.

This build (macOS graphical DMG):
No command-line operations at all. The user only needs to download the `.dmg` package, double-click to mount it, and drag `DeepSeekHarness.app` into "Applications" to finish installation. The first launch is guided by the system's graphical interface to manually approve once; afterwards, double-clicking the app opens the Web UI directly in the browser. The entire installation process is identical to any ordinary macOS app, aimed at general users who do not know the command line.

In one sentence:
The upstream targets developers and installs via typed commands; this build targets all Mac users and installs via drag-and-drop and double-click. This is the core value that makes the installation flow simpler and more intuitive.


3. Feature Description

Local Web UI: After installation and launch, the default browser automatically opens http://127.0.0.1:3080, the graphical operation interface of DeepSeek Harness; quitting the app closes the local service.

Zero environment dependency: The package bundles the official Node.js runtime and the full dependency closure, so users need not pre-install Node.js or pnpm, nor open a terminal.

Native macOS experience: Exists as a standard `.app`, supporting drag-to-install, Spotlight search, and automatic cleanup of the local service process on app quit.

Plugin architecture: Inherits the upstream "everything is a plugin" capability; agent behavior can be extended via plugins (advanced usage, see upstream docs).

Developer preview note: DeepSeek Harness is currently in a rapidly iterating developer preview stage; future versions may include breaking, incompatible changes. Please watch the version notes in Releases.


4. System Requirements

Chip: Apple Silicon (M1 / M2 / M3 / M4 and later)
Operating system: macOS 13 (Ventura) or later
Architecture: arm64 (Intel-based Macs are not supported)
Disk space: About 1.4 GB after installation (runtime closure)
Network: No internet needed for first install; internet required when using DeepSeek-related online capabilities


5. Installation Steps

Step 1: Download the DMG

Go to this repository's GitHub Releases page to get the package:

DeepSeek Harness Releases
https://github.com/dcnmdv9dkm-source/DeepSeekHarness_Desktop_For_Mac/releases

In the Assets list of the latest version, download the file named like:

DeepSeekHarness-0.1.0-rc.7-macOS-arm64.dmg

Note: 0.1.0-rc.7 in the file name is the version number, and macOS-arm64 means it is for Apple Silicon macOS. Always download the latest version's Assets.

Step 2: Mount and Install

Double-click the downloaded `.dmg` file; the system mounts the image and shows an installation window.
Drag `DeepSeekHarness.app` into the "Applications" folder.
After dragging, you can find `DeepSeekHarness` in Finder's Applications, and you may eject the `.dmg`.

Step 3: First Launch (Manual Approval)

Because this build uses ad-hoc signing (not notarized by Apple), macOS Gatekeeper blocks it on first open. This is normal. Approve it once by either method below, and it will be permanently trusted:

Method A: Right-click `DeepSeekHarness` in Applications → select "Open" → click "Open" in the pop-up dialog.
Method B: After a blocked double-click launch, open "System Settings → Privacy & Security", and click "Open Anyway" in the Security section.

After approval, subsequent launches will no longer prompt.

Step 4: Usage

After launching `DeepSeekHarness`, the app automatically opens the Web UI in the default browser:

http://127.0.0.1:3080

Quitting the app (Cmd+Q or right-click quit) automatically closes the local service.


6. Download Links Summary

All packages are distributed via GitHub Releases; no third-party download page is used.

Latest DMG (Apple Silicon): Releases page → the `DeepSeekHarness-<version>-macOS-arm64.dmg` in the latest version's Assets
Historical versions: Same Releases page, scroll down to choose the corresponding version
Verification and release notes: The Release Notes of each Release

Direct download address example (use the actual Latest version on the Releases page):
https://github.com/dcnmdv9dkm-source/DeepSeekHarness_Desktop_For_Mac/releases/download/v0.1.0-rc.7/DeepSeekHarness-0.1.0-rc.7-macOS-arm64.dmg


7. Frequently Asked Questions (FAQ)

Q: Can I install it on an Intel-chip Mac?
A: No. This build only provides an arm64 build and does not support Intel-based Macs. Please use it on Apple Silicon devices.

Q: What if it says "cannot verify the developer" on launch?
A: This is expected behavior caused by ad-hoc signing without notarization. Just manually approve once as described in "Installation Steps → Step 3 (First Launch Manual Approval)". It is completely legal and compliant.

Q: Do I need to re-approve every version update?
A: Yes. Ad-hoc signing generates a different identity each time the package is rebuilt, so for every newly downloaded version, the first open needs re-approval once. To achieve "anyone double-clicks to open, zero prompt", the publisher must sign with a Developer ID certificate and complete Apple notarization (see PACKAGING.md).

Q: The installation takes a lot of disk space?
A: The package bundles the complete Node.js runtime and dependency closure (about 1.4 GB). This is a trade-off made to guarantee "zero environment dependency, out-of-the-box".

Q: Launch fails because port 3080 is occupied?
A: It uses 127.0.0.1:3080 by default. If that port is occupied by another program, launch fails. Quit the program occupying the port and retry.


8. Related Resources

Project homepage and source code: deepseek-ai/deepseek-harness
https://github.com/deepseek-ai/deepseek-harness

Upstream usage docs: `docs/` directory (Web UI guide, development guide, architecture docs)
Packaging and signing plan: PACKAGING.md
License: MIT (third-party dependency licenses, see THIRD_PARTY_NOTICES.md)


This guide only describes the distribution and installation of the macOS package. DeepSeek Harness is an open-source project; trademarks and attribution related to the distribution method are subject to the official repository.

</details>


<details>
<summary><strong>中文</strong></summary>

DeepSeek Harness — macOS 安装包（DMG）下载指南

本文件面向终端用户，仅说明如何在 macOS（Apple Silicon）上获取并安装 DeepSeek Harness 的桌面安装包（.dmg）。开发者如需自行从源码构建，请参见仓库主文档 README.md 与 PACKAGING.md。


1. 项目简介

DeepSeek Harness（命令行名 dsh）是由 DeepSeek AI 开发的开源智能体运行框架，采用「一切皆插件（everything is a plugin）」的架构，底层由 Cordis 驱动。

本项目提供的是该框架的 macOS 桌面分发版：将完整的运行时（内嵌 Node.js + 已构建的应用闭包）打包为一个原生 .app，并通过 .dmg 镜像以「拖拽到「应用程序」」的图形化方式安装。安装后双击即可在本地启动 Web UI，无需用户自行配置 Node.js 环境，也无需任何命令行操作。

开源协议：MIT
当前版本：0.1.0-rc.7（开发者预览版，可能存在不兼容的变更）
支持平台：仅 Apple Silicon（M 系列芯片）的 macOS


2. 安装方式的核心区别（原版命令行 vs 本版图形化）

本版本最重要的改进，是把原本需要命令行操作的安装流程，改造成了纯图形化、双击即装的体验。两者在安装方式上的核心区别如下：

原版 DeepSeek Harness（官方源码方式）：
需要通过命令行完成安装与启动。典型流程为：先安装 Node.js 环境，再执行 git clone 克隆仓库，接着运行 pnpm install 安装依赖、pnpm run build 构建项目，最后通过 pnpm dsh web 或 npx @deepseek-ai/dsh web 启动服务。整个过程依赖终端命令，且要求用户具备基本的开发环境配置能力。

此版本（macOS 图形化 DMG）：
无需任何命令行操作。用户只需下载 .dmg 安装包，双击挂载后将 DeepSeekHarness.app 拖入「应用程序」即可完成安装；首次启动由系统图形化界面引导手动放行一次，随后双击应用就能直接在浏览器打开 Web UI。整个安装过程与普通 macOS 软件完全一致，面向不懂命令行的普通用户。

一句话概括：
原版面向开发者，安装靠敲命令；本版面向所有 Mac 用户，安装靠拖拽与双击。这正是本版本让安装流程更加简便、直观的核心价值。


3. 功能说明

本地 Web UI：安装并启动后，自动在默认浏览器打开 http://127.0.0.1:3080，即 DeepSeek Harness 的图形操作界面；退出应用即关闭本地服务。

零环境依赖：安装包已内嵌官方 Node.js 运行时与全部依赖闭包，用户无需预先安装 Node.js 或 pnpm，也无需打开终端。

原生 macOS 体验：以标准 .app 形式存在，支持拖拽安装、Spotlight 搜索、随系统退出清理本地服务进程。

插件化架构：继承上游「一切皆插件」能力，可通过插件扩展智能体行为（高级用法见上游文档）。

开发者预览提示：DeepSeek Harness 目前处于快速迭代的开发者预览阶段，后续版本可能包含不兼容的破坏性变更。请留意 Releases 中的版本说明。


4. 系统要求

芯片：Apple Silicon（M1 / M2 / M3 / M4 及后续系列）
操作系统：macOS 13 (Ventura) 或更高版本
架构：arm64（不支持 Intel 芯片 Mac）
磁盘空间：安装后约占用 1.4 GB（运行时闭包）
网络：首次安装无需联网；使用 DeepSeek 相关在线能力时需联网


5. 安装步骤

步骤一：下载 DMG

前往本仓库的 GitHub Releases 页面获取安装包：

DeepSeek Harness Releases
https://github.com/dcnmdv9dkm-source/DeepSeekHarness_Desktop_For_Mac/releases

在最新版本的 Assets（资产）列表中，下载文件名形如：

DeepSeekHarness-0.1.0-rc.7-macOS-arm64.dmg

说明：文件名中的 0.1.0-rc.7 为版本号，macOS-arm64 表示适用于 Apple Silicon 的 macOS。请始终下载最新版本的 Assets。

步骤二：挂载并安装

双击下载的 .dmg 文件，系统会挂载该镜像并弹出安装窗口。
将 DeepSeekHarness.app 拖拽到「应用程序（Applications）」文件夹。
拖拽完成后，可在访达的「应用程序」中找到 DeepSeekHarness，并可将 .dmg 弹出卸载。

步骤三：首次启动（手动放行）

由于本发行版采用 ad-hoc 签名（未经过 Apple 公证），macOS Gatekeeper 在首次打开时会进行安全拦截。这是正常现象，按以下任一方式放行一次即可永久信任该应用：

方式 A：在「应用程序」中右键点击 DeepSeekHarness → 选择「打开」→ 在弹出的对话框中点击「打开」。
方式 B：双击启动被拦截后，打开「系统设置 → 隐私与安全性」，在「安全性」区域点击「仍要打开」。

放行后，后续启动将不再提示。

步骤四：使用

启动 DeepSeekHarness 后，应用会自动在默认浏览器中打开 Web UI：

http://127.0.0.1:3080

退出应用（Cmd+Q 或右键退出）即自动关闭本地服务。


6. 下载链接汇总

所有安装包均通过 GitHub Releases 分发，未使用任何第三方下载页面。

最新版 DMG（Apple Silicon）：Releases 页面 → 最新版本 Assets 中的 DeepSeekHarness-<版本>-macOS-arm64.dmg
历史版本：同一 Releases 页面，向下滚动选择对应版本
校验与发布说明：每个 Release 的 Release Notes

直接下载地址示例（请以 Releases 页面实际 Latest 版本为准）：
https://github.com/dcnmdv9dkm-source/DeepSeekHarness_Desktop_For_Mac/releases/download/v0.1.0-rc.7/DeepSeekHarness-0.1.0-rc.7-macOS-arm64.dmg


7. 常见问题（FAQ）

Q：我的 Mac 是 Intel 芯片，能装吗？
A：不能。本发行版仅提供 arm64 构建，不支持 Intel 架构 Mac。请在 Apple Silicon 设备上使用。

Q：启动时提示「无法验证开发者」怎么办？
A：这是 ad-hoc 签名未公证导致的预期行为。请按上文「安装步骤 → 步骤三（首次启动手动放行）」手动放行一次即可，完全合法合规。

Q：每次更新版本都要重新放行吗？
A：是的。ad-hoc 签名每次重新打包都会生成不同身份，因此每下载一个新版本，首次打开需再放行一次。若希望「任何人双击即开、零提示」，需由发布方使用 Developer ID 证书签名并完成 Apple 公证（详见 PACKAGING.md）。

Q：安装后占用空间很大？
A：安装包内嵌了完整的 Node.js 运行时与依赖闭包（约 1.4 GB）。这是为保证「零环境依赖、开箱即用」所做的取舍。

Q：端口 3080 被占用导致启动失败？
A：默认使用 127.0.0.1:3080。若该端口被其它程序占用，启动会失败。可退出占用端口的程序后重试。


8. 相关资源

项目主页与源码：deepseek-ai/deepseek-harness
https://github.com/deepseek-ai/deepseek-harness

上游使用文档：docs/ 目录（Web UI 指南、开发指南、架构文档）
打包与签名方案：PACKAGING.md
开源协议：MIT（第三方依赖许可证见 THIRD_PARTY_NOTICES.md）


本指南仅描述 macOS 安装包的分发与安装方式。DeepSeek Harness 为开源项目，与分发方式相关的商标与归属以官方仓库为准。

</details>
