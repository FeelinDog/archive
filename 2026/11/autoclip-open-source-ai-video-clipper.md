---
title: "AutoClip 本地优先的开源 AI 长视频切片工具"
description: "AutoClip 是本地优先的开源 AI 视频切片工具，支持长视频与直播回放自动转录、高光识别、9:16 竖屏裁剪、字幕封面生成及多平台一键分发，可离线运行并接入 MCP 智能体，替代按分钟收费的商业 SaaS。"
date: 2026-11-26T07:44:44.432Z
updated: 2026-12-28T02:58:56.647Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "GitHub优质项目"
tags: "开源工具, AI视频切片, 多平台分发, 直播回放, 本地优先"
canonical: "https://feelindog.cn/news/autoclip-open-source-ai-video-clipper"
contentType: "original"
aiAssisted: false
sources: []
---

# AutoClip 本地优先的开源 AI 长视频切片工具

> AutoClip 是一款本地优先的开源 AI 视频切片工具，可将长视频、链接或直播回放自动转录、识别高光时刻，裁剪为 9:16 竖屏短视频，并自动生成字幕、封面与文案，一键适配抖音、小红书、B站、TikTok 等平台。支持离线模型、OBS 直播集成与 MCP 智能体调用。

### 一句话简介

将长视频、链接或直播回放自动剪辑成短视频并分发到各大平台的开源 AI 工具。

### 项目概览

| 属性              | 详情                                                                       |
| :-------------- | :----------------------------------------------------------------------- |
| **项目名称**        | AutoClip                                                                 |
| **作者/组织**       | zhouxiaoka                                                               |
| **主要语言**        | Python (69.3%), TypeScript (13.7%), JavaScript (12.2%), Rust (Tauri)     |
| **开源协议**        | MIT                                                                      |
| **Star / Fork** | 16.3k / 2.3k (截至查看时)                                                     |
| **最近更新时间**      | 2026年11月25日 (极度活跃)                                                       |
| **仓库地址**        | [github.com/zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) |

### 背景与痛点

在短视频时代，播客、访谈、课程和游戏直播等长视频内容，是极佳的“素材库”。但要把一两个小时的长视频剪辑成适合抖音、小红书、TikTok 或 YouTube Shorts 的几十秒高光短视频，需要耗费大量人工：找高光时刻、裁剪画面比例（9\:16）、追踪说话人、加字幕、做封面、写文案……



市面上的商业 SaaS 工具（如 Opus Clip）虽然好用，但**价格昂贵、按分钟收费**，且需要将未公开的视频素材上传到第三方云端，存在**隐私泄露风险**。



**AutoClip** 正是为解决这些痛点而生的开源“平替”。它主打**本地优先（Local-first）**，将 AI 识别、FFmpeg 剪辑、字幕生成和封面包装全部集成在一个自动化流水线中，让你在自己的电脑上零月费、安全地“量产”短视频。



[视频](https://zhouxiaoka.github.io/autoclip_intro/assets/video/autoclip-promo-en-1080p.webm)



### 核心功能

1. **全链路自动化切片**
   丢入一个本地视频、YouTube/B站链接，甚至是一场直播回放。AutoClip 会自动下载、转录语音、通过 AI 识别出最具传播力的“高光时刻”，并自动裁剪成短视频。
2. **本地优先与离线支持**
   核心切割和渲染全在本地运行。你可以接入自己的云端大模型 API，也可以**100% 离线运行**（使用 Ollama/LM Studio 跑本地 LLM，配合 Whisper/SenseVoice 做本地语音识别），彻底告别隐私焦虑和 API 月费。
3. **直播回放与 OBS 深度集成 (v1.6 新增)**
   支持 6 种直播回放源（Twitch, YouTube, Kick, Discord 等）。最硬核的是支持 **OBS Studio WebSocket 直连**，直播一结束，AutoClip 就能无损提取录制文件并自动排队剪辑，游戏主播的福音。
4. **智能重构与包装**
   * **画面追踪**：自动识别说话人并裁剪为 9\:16 竖屏。
   * **字幕与封面**：自动烧录多语言字幕，利用 AI 生成吸引眼球的封面图和发布文案。
   * **游戏高光**：针对低对话流的游戏直播，支持调用视觉模型识别“8秒以上的独立高光操作”。
5. **一键多平台分发 (One-Click Repurpose)**
   统一的卡片式管理，同一个切片可以一键切换目标平台（抖音、小红书、B站、TikTok、Shorts），自动适配各平台的时长和比例限制，无需重复导出。
6. **拥抱 AI Agent (MCP 支持)**
   提供 CLI 工具和 MCP Server，可以直接作为工具接入 Claude Code、Cursor 等 AI 智能体中，通过自然语言指令完成视频切片任务。

### 技术架构/实现原理

* **桌面端架构**：采用 **Tauri (Rust)** 作为外壳，结合 React/TypeScript 构建前端 UI。这使得桌面安装包体积极小，且内存占用远低于传统的 Electron 应用。
* **后端引擎**：核心调度由 **Python (FastAPI)** 完成，深度集成了 `yt-dlp`（视频下载）、`FFmpeg`（无损裁剪与重编码）以及各类 AI 模型的 SDK。
* **AI 识别层**：语音转写支持阿里云百炼等云端 ASR，或本地的 Whisper/FunASR；高光片段筛选和文案生成则通过 Prompt 工程调用各类 LLM（支持 qwen-plus, GPT 等）。

### 快速上手

**方式一：桌面应用 (推荐普通用户)**
前往 GitHub Releases 页面下载对应系统的安装包（macOS `.dmg` 或 Windows `-setup.exe`）。

1. 安装并打开 AutoClip。
2. 在 Settings 中配置你的 LLM API Key（或选择本地 Ollama 模型）。
3. 在 Home 页面粘贴视频链接、拖入本地文件或连接 OBS，点击 Generate 即可。

**方式二：CLI 与 MCP (适合开发者与极客)**

```bash
# 使用 uvx 快速运行 MCP Server
uvx autoclip-mcp

# 或者使用命令行直接处理视频
autoclip produce talk.mp4 --srt talk.srt --platform tiktok --portrait-style podcast --json
```

**方式三：Docker 自托管 (适合 NAS 或服务器)**

```bash
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
```

启动后访问 `http://localhost:3000` 即可使用 Web UI。

### 适用场景

* **短视频矩阵运营**：批量导入竞品或素材库的长视频，自动洗稿、切片、生成文案，快速铺量。
* **播客/自媒体创作者**：将每周一期的长播客/访谈，自动拆解成 10+ 个短视频分发到各大社交平台，增加长尾流量。
* **游戏主播**：挂机录制直播，利用 AI 视觉模型自动提取“五杀”、“神操作”等高光时刻，自动生成切片投稿。

### 优缺点分析

**亮点：**

* **真正的“本地优先”**：在数据隐私日益敏感的今天，不强制上传云端、支持纯离线模型运行，是其对比商业 SaaS 最大的护城河。
* **工作流极其完整**：从下载、转录、找高光、裁剪、加字幕到生成封面，一气呵成，省去了在多个软件间倒腾素材的痛苦。
* **Tauri 架构轻量**：桌面端体验流畅，没有传统 Python GUI 工具的笨重感。

**局限（个人观点/项目声明）：**

* **本地算力门槛**：如果为了完全免费和隐私选择“纯本地离线模式”，对电脑的 CPU/GPU 算力（尤其是跑 Whisper 和视觉模型时）要求较高，处理长视频时耗时较长。
* **AI 识别的“抽卡”概率**：高光时刻的提取高度依赖 LLM 的理解能力和 Prompt 的调优。对于非常垂直或小众的领域，可能需要手动微调配置或提示词才能达到最佳效果。

### 同类项目对比

| 项目                     | 特点               | 差异与局限                                                                  |
| :--------------------- | :--------------- | :--------------------------------------------------------------------- |
| **Opus Clip / Vizard** | 商业 SaaS，云端 AI 切片 | 体验极佳，但**按分钟收费，价格昂贵**，且必须将视频上传至其服务器，存在版权和隐私风险。                          |
| **剪映 (CapCut) 桌面版**    | 国民级剪辑软件          | 具备“长视频转短视频”功能，但仍需**大量人工干预**（手动选区、调字幕），无法实现 AutoClip 这种“丢进去就不管”的自动化流水线。 |
| **yt-dlp + FFmpeg 脚本** | 极客命令行工具          | 只能实现下载和基础裁剪，**缺乏 AI 语义理解**，无法自动判断哪里是“高光时刻”，也无法自动生成封面和文案。               |

### 项目活跃度与社区

截至查看时，项目拥有 **16.3k Star** 和 **2.3k Fork**。最近一次代码提交仅在十几小时前，Release 已经迭代了 23 个版本（最新为 v1.6.1）。项目在 GitHub Discussions 中拥有活跃的社区，作者对 Issue 的响应速度很快，并且紧跟 AI 前沿（如迅速支持了 MCP 协议和最新的视觉模型），是一个处于爆发期的优质开源项目。

### 总结

AutoClip 是一款将“AI 语义理解”与“传统视频工程”完美结合的开源利器。它精准切中了内容创作者“时间不够用”的痛点，用本地优先的架构守住了隐私底线。如果你手头有大量的长视频素材需要盘活，或者想搭建自己的短视频自动化流水线，这款工具绝对值得你立刻下载体验。强烈推荐！

### 相关链接

* **GitHub 仓库**：[https://github.com/zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)
* **官方文档与 Showcase**：[https://zhouxiaoka.github.io/autoclip_intro/](https://zhouxiaoka.github.io/autoclip_intro/)
