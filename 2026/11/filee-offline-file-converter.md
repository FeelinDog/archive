---
title: "Filee：离线开源拖拽式文件转换工具"
description: "Filee 是一款完全本地运行的开源文件转换器，支持 270 多种格式，包括 HEIC、HWP、OFD、CAD、PSD 等。通过拖拽“甜甜圈”菜单智能识别格式，基于 .NET 10 与 Avalonia UI 跨平台构建，提供命令行工具，注重隐私安全。"
date: 2026-11-26T07:23:07.650Z
updated: 2026-12-28T02:58:54.445Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "GitHub优质项目"
tags: "跨平台, 离线工具, 文件转换, 开源软件, 格式兼容"
canonical: "https://feelindog.cn/news/filee-offline-file-converter"
contentType: "original"
aiAssisted: false
sources: []
---

# Filee：离线开源拖拽式文件转换工具

> Filee 是一款完全离线运行的开源文件转换工具，支持 270 多种格式，涵盖 HEIC、HWP、OFD、CAD、PSD 等小众类型。它通过“甜甜圈”拖拽菜单实现智能识别与快速转换，基于 .NET 10 和 Avalonia UI 构建，提供 GUI 与命令行两种用法，注重隐私且无需上传文件。

一句话简介

一款主打“拖拽即用”、支持 270+ 种格式且完全离线的开源文件转换工具。

### 项目概览

| 属性              | 详情                                                                 |
| :-------------- | :----------------------------------------------------------------- |
| **项目名称**        | Filee                                                              |
| **作者/组织**       | Myeonggu Kim (KnifeLemon)                                          |
| **主要语言**        | C# (98.6%), PowerShell, Python                                     |
| **开源协议**        | MIT                                                                |
| **Star / Fork** | 31.3k / 1.8k (截至查看时)                                               |
| **最近更新时间**      | 2026年11月25日 (极度活跃)                                                 |
| **仓库地址**        | [github.com/KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) |
| **官网**          | [filee.sh](https://filee.sh)                                       |

### 背景与痛点

在日常办公和开发中，我们经常遇到各种“反人类”的文件格式：iPhone 拍出的 HEIC 图片、韩国客户发来的 HWP 文档、设计师给的 CDR/SVG 矢量图、或者是各种奇怪的 CAD 和 3D 模型。

面对这些格式，传统的解决方案通常有三个痛点：

1. **在线转换工具**：需要把文件上传到第三方服务器，存在严重的**隐私泄露风险**，且受限于网络速度和文件大小。
2. **老牌转换软件（如格式工厂）**：界面老旧，捆绑广告，且转换质量参差不齐。
3. **安装专业软件**：为了转个文档要装几百兆的 Office/LibreOffice，为了转个图要装 Photoshop，过于臃肿。

**Filee** 正是为了解决这些痛点而诞生的。它是一款完全本地运行、无需上传、无需安装庞大依赖库的现代文件转换器。

### 核心功能

1. **独创的“甜甜圈”交互 (Donut UI)**
   这是 Filee 最惊艳的设计。你不需要先打开软件窗口，只需按住 `Ctrl`（macOS 上是 `Option`）键，将文件拖拽到桌面任意位置，鼠标指针旁就会直接弹出一个“甜甜圈”形状的菜单。菜单会**智能识别**你拖拽的文件类型，只显示能转换的目标格式。松开鼠标，转换即刻开始。
2. **270+ 格式，真正的“全能王”**
   不仅支持常规的 JPG/PNG/MP4/PDF，还覆盖了：
   * **文档类**：Word/Excel/PPT、PDF、Markdown，甚至包括韩国国民文档 **HWP/HWPX** 和中国的 **OFD**（电子发票格式）。
   * **设计类**：PSD、AI、CDR、SVG、GIMP 的 XCF，甚至 Valve 引擎的 VTF 纹理。
   * **工程类**：CAD (DWG/DXF)、Gerber PCB 层、3D 打印机 G-code、3D 模型 (GLB/OBJ)。
   * **地理与科学数据**：Shapefile、GeoJSON、NEXUS/FASTA（生物序列比对）。
3. **按需加载，拒绝臃肿**
   核心转换引擎（如 Magick.NET, PDFium）内置在软件中。对于需要庞大底层库的格式（如依赖 LibreOffice 的老旧文档、依赖 FFmpeg 的音视频、依赖 Pandoc 的标记语言），Filee 采用**按需下载**策略，只有你第一次转换该格式时才会下载对应的引擎，并校验 SHA-256 确保的安全。
4. **极客专属的 CLI 与自动化**
   除了 GUI，Filee 提供了强大的命令行工具 `filee`。你可以用它编写批处理脚本，或者使用 `watch` 命令监控某个文件夹，只要新文件丢进去，就自动转换为指定格式。
5. **预设画廊 (Preset Gallery)**
   用户可以导出自己精心调整的转换参数（如压缩率、DPI、裁剪比例），并在社区画廊中分享和导入别人的预设。

### 技术架构/实现原理

* **跨平台 UI 框架**：项目基于 **.NET 10** 和 **Avalonia UI** 构建。这使得 Filee 能够用一套 C# 代码编译出 Windows、macOS 和 Linux 的原生体验应用，且支持高 DPI 和深色模式。
* **引擎聚合架构**：Filee 本身是一个“调度器”。它内置了 `rhwp`（用于解析 HWP 格式）、Magick.NET（图像处理）等轻量级库，同时通过标准化的接口调用外部的 FFmpeg、Ghostscript 和 LibreOffice。
* **自研安装程序**：为了摆脱对第三方打包工具（如 Inno Setup）的依赖并实现更好的 UI 统一性，作者用 Avalonia 自己写了一个安装程序 (`Filee.Setup`)，支持静默安装和 ARM64 原生架构。
* **更新机制**：采用了 **Velopack** 框架，实现极速的应用内增量更新。

### 快速上手

**方式一：Windows 用户 (推荐)**
如果你使用 Windows，可以直接通过包管理器安装：

```bash
winget install KnifeLemon.Filee
```

或者前往 GitHub Releases 页面下载 `Filee-<version>-win-Setup.exe`。

**方式二：命令行转换**
安装后，可以在终端中直接使用 `filee` 命令：

```bash
# 将单张图片转换为 JPG
filee convert photo.heic --to jpg

# 批量将当前目录下所有 PNG 转为 WebP，质量 80，输出到 converted 文件夹
filee convert *.png --to webp --quality 80 -o converted

# 监控 D:\Inbox 文件夹，新文件自动转为 PDF 并移走原文件
filee watch D:\Inbox --to pdf --move-originals
```

### 适用场景

* **日常办公人员**：快速将 HEIC 照片转为 JPG，将多个 PDF 合并，或将扫描件 OCR 提取文字。
* **设计师与工程师**：无需打开庞大的 AutoCAD 或 Illustrator，直接预览和转换 DWG、SVG、PSD 文件。
* **跨境电商/出海团队**：处理韩国客户的 HWP 文档，或批量压缩产品视频。
* **注重隐私的用户**：处理包含敏感信息的财务报表、合同文档时，断网状态下也能安全转换。

### 优缺点分析

**亮点：**

* **交互体验极佳**：“甜甜圈”拖拽菜单彻底改变了文件转换的交互逻辑，非常符合直觉。
* **隐私绝对安全**：完全本地运行，无 telemetry（遥测）数据收集，断网可用。
* **格式覆盖极广**：对小众格式（如 HWP、OFD、CAD、生物序列）的支持在同类开源软件中罕见。

**局限（个人观点/项目声明）：**

* **macOS 未公证**：目前 macOS 版本为 ad-hoc 签名，未通过 Apple 公证（Notarized），首次打开需要在“系统设置 -> 隐私与安全性”中手动允许运行。
* **部分高级格式依赖外部引擎**：虽然软件会自动下载，但在转换某些老旧文档（如 .doc, .ppt）时，仍需在后台下载 LibreOffice 核心，这会占用一定的磁盘空间和初始化时间。
* **Wayland 限制**：在 Linux Wayland 环境下，由于协议限制，拖拽手势可能受限，需使用右键菜单或拖拽区。

### 同类项目对比

| 项目                        | 特点                  | 差异与局限                                                         |
| :------------------------ | :------------------ | :------------------------------------------------------------ |
| **FormatFactory (格式工厂)**  | 老牌免费软件，知名度高         | 闭源，广告多，界面老旧，主要偏向音视频，文档处理能力弱。                                  |
| **CloudConvert / Zamzar** | 在线转换，无需安装           | 需上传文件（隐私风险），受限于网络速度和免费额度。                                     |
| **File Converter**        | GitHub 上另一款知名开源转换工具 | 仅支持 Windows，主要通过右键菜单触发，支持格式较少（约几十种），无 Filee 的“甜甜圈”智能识别和跨平台能力。 |

### 项目活跃度与社区

截至查看时，项目拥有高达 **31.3k Star** 和 **1.8k Fork**，贡献者达 **77 人**。最近一次代码提交仅在几小时前，Issue 处理迅速。作者 KnifeLemon 对项目倾注了大量心血，不仅完善了多语言（支持简中、繁中、韩文、日文等 20+ 种语言），还编写了极其详尽的 README 和文档。这是一个处于高速发展期、极具潜力的明星开源项目。

### 总结

Filee 是一款将“极简交互”与“硬核技术”完美结合的工具。它用 C# 和 Avalonia 打造了一个现代化的跨平台外壳，内部却聚合了极其强大的转换引擎矩阵。如果你厌倦了广告弹窗和繁琐的操作流程，Filee 绝对值得成为你电脑里的常驻软件。强烈推荐！

### 相关链接

* **GitHub 仓库**：[https://github.com/KnifeLemon/Filee](https://github.com/KnifeLemon/Filee)
* **官方网站**：[https://filee.sh](https://filee.sh)
* **预设画廊**：[https://filee.sh/presets](https://filee.sh/presets)
