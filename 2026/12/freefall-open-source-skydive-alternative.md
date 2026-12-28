---
title: "Freefall：macOS 开源语音与屏幕智能体"
description: "解析开源项目 Freefall：macOS 语音与屏幕智能体，OpenAI Skydive 的开源替代品。介绍其无框交互、Python Brain 与原生 API 架构、多模型适配（OpenAI、Claude、Gemini、Ollama）、MCP Server 与安全网关，以及源码构建和 Homebrew 安装方式。"
date: 2026-12-20T04:47:47.904Z
updated: 2026-12-28T02:58:46.994Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "MCP协议, AI智能体, macOS, 开源, 本地优先"
canonical: "https://feelindog.cn/news/freefall-open-source-skydive-alternative"
contentType: "curated"
aiAssisted: false
sources: [{"title":"freefall","url":"https://github.com/walidboulanouar/freefall","publisher":"GitHub"}]
---

# Freefall：macOS 开源语音与屏幕智能体

> Freefall 是开发者 Walid Boulanouar 开源的 macOS 语音与屏幕智能体，被视为 OpenAI Skydive 的头号开源替代品。它采用 Python Brain 与 macOS 原生 API 协同架构，支持全局无框语音交互、听写模式与 MCP Server，并兼容 OpenAI、Claude、Gemini 及本地 Ollama 模型，MIT 协议开源。

**📌 项目信息卡片**

> * **项目名称**：Freefall
> * **GitHub 仓库**：[https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)
> * **官方网站**：[https://freefall.run/](https://freefall.run/)
> * **核心定位**：开源 Voice + Screen Agent（语音与屏幕智能体），OpenAI Skydive 的头号开源替代品
> * **技术栈**：Python (Core Brain)、macOS Native APIs、Swift/Objective-C (UI Wrapper)
> * **支持平台**：macOS 14+ (Apple Silicon)，Windows/Linux (预览中)
> * **开源协议**：MIT License

***

## 一、 引言：当开源社区以“光速”回应 AI 巨头

2026 年 12 月中旬，OpenAI 发布了令人瞩目的桌面级智能体 **Skydive**，展示了 AI 直接接管操作系统、通过视觉理解屏幕并执行复杂 UI 交互的未来。然而，就在 Skydive 发布后的极短时间内，开发者 **Walid Boulanouar** 便在 GitHub 上开源了 **Freefall** 项目。



Freefall 被社区誉为“**The #1 open-source alternative to OpenAI Skydive**”（OpenAI Skydive 的头号开源替代品）。它不仅在短短几天内斩获了超过 10,000+ 的 GitHub Stars，更以其 MIT 协议、无厂商锁定的多模型支持以及极致的 macOS 原生体验，迅速成为了极客与开发者们构建本地自动化工作流的首选引擎。

***

## 二、 核心特性：打破 GUI 边界的“言出法随”

Freefall 的设计哲学极其纯粹：**Talk, it clicks.（你说，它点）**。它彻底摒弃了传统的“聊天框（Chatbox）”交互模式，将 AI 代理无缝融入操作系统的底层工作流中。

### 1. 全局无框交互 (No-Chatbox Interface)

用户无需打开任何特定的应用窗口。只需按住全局快捷键 `Control+Space`，即可直接唤醒 Freefall 进行语音指令输入。无论是管理 Mail 中的邮件、在 Calendar 中安排会议，还是在 Figma 中调整图层，Freefall 都能通过屏幕感知直接执行操作。

### 2. 智能听写与语言感知 (Dictation Mode)

除了 Agent 模式，Freefall 还内置了独立的 **Dictation Mode（听写模式）**。它并非简单的语音转文字（STT），而是具备**语言感知清理（Language-aware cleanup）** 和**口语化标点符号处理**能力，能够直接将自然口语转化为符合书面规范的文本，并模拟键盘输入到当前焦点应用中。

### 3. MCP Server 与安全网关 (Safety Gate)

作为一个现代化的 AI 基础设施，Freefall 原生支持 **Model Context Protocol (MCP)**，允许其作为 Server 被其他 AI 编码助手或终端工具调用。同时，针对 AI 接管鼠标和键盘可能带来的风险，Freefall 在架构中硬编码了 **Safety Gate（安全网关）**，对高危的破坏性操作（如删除文件、执行不可逆的 UI 点击）进行二次拦截与确认。

***

## 三、 技术架构剖析：Python Brain 与 macOS 原生 API 的协同

Freefall 的架构设计非常巧妙地平衡了“AI 推理的复杂性”与“系统交互的低延迟”。其核心由一个运行在虚拟环境中的 **Python Brain（Python 大脑）** 与一个轻量级的 macOS 原生壳（Native Shell）组成。

```mermaid
sequenceDiagram
    participant User as 用户 (Voice)
    participant Mac as macOS Native Shell
    participant Brain as Python Brain (.venv)
    participant VLM as 视觉语言模型 (VLM)
    participant OS as macOS Accessibility API

    User->>Mac: 按住 Control+Space 说话
    Mac->>Brain: 传输音频流 & 触发屏幕截图
    Brain->>Brain: 本地 VAD (语音活动检测) & 屏幕解析
    Brain->>VLM: 发送多模态 Prompt (指令 + 截图 + UI 树)
    VLM-->>Brain: 返回结构化动作 (Action JSON)
    Brain->>OS: 解析 JSON 并调用 CGEvent / AXUIElement
    OS-->>Mac: 执行鼠标点击 / 键盘输入
    Mac-->>User: 视觉与听觉反馈
```

### 架构亮点：

1. **Python Brain 隔离运行**：Freefall 的核心逻辑（包括屏幕捕获、VLM 提示词工程、MCP Server 路由）全部封装在一个独立的 `.venv` 虚拟环境中。这确保了复杂的 Python 依赖（如 `pyautogui`, `fastapi`, `transformers`）不会污染用户的系统环境。
2. **底层事件注入**：与依赖 AppleScript 的传统自动化工具不同，Freefall 直接调用 macOS 的 `CoreGraphics (CGEvent)` 和 `Accessibility (AXUIElement)` API，这意味着它可以操作那些未提供标准 API 的自定义 UI 控件（如 Electron 应用或游戏引擎）。
3. **后台输入模式 (Background Type)**：通过监听 `pid-events`，Freefall 能够在后台静默完成文本注入，而不会抢占用户当前的前台焦点窗口。

***

## 四、 多模型适配：拒绝厂商锁定的 Agnostic 设计

OpenAI Skydive 最大的争议在于其深度的 OpenAI 生态绑定。而 Freefall 的核心竞争力在于其 **Model Agnostic（模型无关）** 的架构设计。开发者可以在 Freefall 的设置面板中无缝切换底层驱动模型：

* **云端商业模型**：原生支持 OpenAI (GPT-4o)、Anthropic (Claude 3.5/4 Sonnet)、Google Gemini。
* **路由聚合器**：支持 OpenRouter，方便开发者根据任务复杂度动态路由到最具性价比的模型。
* **本地隐私模型 (Ollama)**：对于对数据隐私极度敏感的企业用户或开发者，Freefall 完美兼容本地部署的 Ollama（如 Llama 3.1, Qwen2-VL），实现完全离线的视觉屏幕交互。

*注：在切换模型（如从 Ollama 切换到 Anthropic）时，Freefall 的 Brain 进程会自动重启并重新初始化 API 密钥上下文，确保会话状态的纯净。*

***

## 五、 快速上手：从源码构建到一键部署

Freefall 提供了极其友好的安装链路，无论你是喜欢折腾源码的极客，还是追求效率的终端用户，都能在 1 分钟内跑通第一个 Agent 任务。

### 1. 开发者模式（源码构建）

如果你想深入研究其 Python Brain 的实现，或者参与贡献，可以使用 `make` 命令一键构建：

```bash
# 克隆仓库
git clone https://github.com/walidboulanouar/freefall
cd freefall

# 一键构建 Python 虚拟环境并打包 Freefall.app
make app

# 启动应用
open app/build/Freefall.app
```

*执行 `make app` 后，系统会自动拉取 Python 依赖，并在 `app/build/` 目录下生成一个可直接拖入“应用程序”文件夹的 `.app` 包。*

### 2. Homebrew 安装（推荐 macOS 用户）

对于日常使用，官方维护了 Homebrew Cask，这是最干净的安装方式：

```bash
brew install --cask walidboulanouar/freefall/freefall
```

### 3. 一键脚本安装 (cURL)

如果你不想安装 Homebrew，可以使用官方提供的带 SHA-256 校验的安装脚本，它会自动跳过 macOS 的首次打开安全警告：

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

***

## 六、 Freefall vs OpenAI Skydive：工程视角的对比

| 对比维度      | Freefall (开源)                                   | OpenAI Skydive (闭源)  |
| :-------- | :---------------------------------------------- | :------------------- |
| **开源协议**  | MIT License，代码完全公开                              | 闭源商业软件               |
| **模型支持**  | **多模型兼容** (OpenAI, Claude, Gemini, Ollama 本地模型) | 强绑定 OpenAI 专有模型      |
| **交互唤醒**  | 全局 `Control+Space` 快捷键，无 UI 遮挡                  | 依赖特定悬浮窗或 UI 组件       |
| **数据隐私**  | 支持纯本地 VLM 运行，**数据不出本机**                         | 必须上传屏幕截图至 OpenAI 云端  |
| **系统兼容性** | 深度优化 macOS (Apple Silicon)，Win/Linux 预览中        | 跨平台支持，但 macOS 体验存在差异 |
| **扩展性**   | 原生内置 **MCP Server**，可被 CLI 或 IDE 调用             | 封闭生态，依赖官方插件市场        |

***

## 七、 总结

**Freefall** 的出现，不仅是对 OpenAI Skydive 的一次快速“像素级”致敬，更是开源社区对 **“桌面级 AI 代理控制权”** 的一次成功夺回。



它证明了构建一个高性能的 Voice + Screen Agent 并不需要封闭的黑盒。通过 Python Brain 与 macOS 原生 Accessibility API 的精妙结合，Freefall 为开发者提供了一个高度可定制、支持本地私有化部署、且完全免费的操作系统级 AI 引擎。



如果你是一名热衷于自动化工作流的 macOS 用户，或者正在寻找一个能够接入本地 LLM 的视觉交互框架，Freefall 绝对是你目前能找到的最优雅、最硬核的开源选择。



**立即体验：**

* 🚀 **GitHub 仓库**：[https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)
* 🌐 **官方网站**：[https://freefall.run/](https://freefall.run/)

***

> *免责声明：由于 Freefall 具备直接控制鼠标与键盘的底层权限，建议在初次使用时开启其内置的 Safety Gate（安全网关），并避免在涉及敏感财务操作的界面直接使用 Agent 模式。*
