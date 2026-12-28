---
title: "Cursor 更名 Grok Build，SpaceX 整合 AI 编程业务"
description: "SpaceX 将 Cursor 更名为 Grok Build 桌面应用，Agents Window 从零重写，界面响应提升约 3 倍，新增 Projects 多人协作、Apps 部署与 Agents SDK，12 月 7 日起调用改用 @Build。"
date: 2026-12-01T12:05:15.256Z
updated: 2026-12-28T02:59:08.355Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "智能体, SpaceX, AI编程, 开源模型, 科技巨头"
canonical: "https://feelindog.cn/news/cursor-renamed-grok-build-spacex-ai-coding"
contentType: "curated"
aiAssisted: false
sources: [{"title":"Cursor is now Grok Build","url":"https://grok.com/news/cursor-is-now-grok-build","publisher":"Grok News"}]
---

# Cursor 更名 Grok Build，SpaceX 整合 AI 编程业务

> SpaceX 旗下 SpaceXSI 宣布将 Cursor 更名为 Grok Build 桌面应用，原终端产品保留 Grok Build 界面并换用改进版 Cursor agent harness。Agents Window 从零重写，不再基于 VS Code 内部架构，界面响应提升约 3 倍。桌面端新增 Projects 多人协作、Apps 部署与 Agents SDK，12 月 7 日起调用需改用 @Build。

> Cursor 更名 Grok Build：SpaceX 整合 AI 编程业务，Agents Window 从零重写

## 一、核心事实

11 月 30 日，SpaceX 旗下 AI 业务部门 SpaceXSI（原 xAI）宣布，将 SpaceXSI 与 Cursor 的 AI 编程产品统一到同一品牌之下：**Cursor 成为 Grok Build 桌面应用**，原 Grok Build TUI 则作为配套终端产品[^1][^3]。

官方公告以“Today, Cursor becomes Grok Build.”开篇，并称产品已“从零重写”，速度提升至原来的 **3 至 10 倍**，内存占用更低[^4][^6]。原 Cursor 的官方 X 账号已改名为 @build，但头像保留原 Cursor 标识[^6]。

官方强调，核心使用体验不变：**IDE、既有智能体会话、第三方模型均照常可用**[^3][^5]。

## 二、产品分工：桌面端承接 Cursor，终端承接 Grok Build

整合后的产品线分为两层[^3]：

* **桌面应用**：原 Cursor 更名而来，保留原有 IDE 形态，并在性能与团队协作能力上做增量。
* **终端产品（TUI）**：保留 Grok Build 原有界面，底层换用**改进版 Cursor agent harness**，并原生支持第三方模型。

换言之，Cursor 提供桌面端与智能体编排框架，Grok Build 提供终端交互形态，两者在品牌层面合并、在能力层面互补[^1][^5]。

## 三、最大的技术变化：Agents Window 摆脱 VS Code 内部架构

本次更新最实质的改动，是重写用户与编程智能体交互的主界面 Agents Window[^3]。

官方给出的三项指标与两项架构说明为：

* **加载更快、内存占用更低，响应速度为原来的 3 倍**；过去在不同长对话智能体会话间切换需数秒，现“几乎即时”。
* **不再基于 IDE 的 VS Code 内部结构**，而是为“数十甚至数百个智能体并行工作”这一场景从底层重新设计。
* 计算密集任务移至独立工作线程处理，界面得以在后台任务持续运行时保持响应。
* **网页版采用同一套底座**，云端智能体与 Projects 在浏览器中与桌面端表现一致。

需要说明的是，“3 倍”指的是**界面响应速度**，官方并未给出模型写代码速度的对应数字[^9]；而“3–10 倍”来自官方社交账号的整体表述，两者口径不同[^4]。

## 四、协作与平台化：Projects 多人共享、可部署应用、开放 SDK

除界面重写外，桌面端还新增数项面向团队的能力[^3]：

* **Projects 多人化重构**：多名成员可在同一共享空间中与智能体协作，共享上下文，用于交付复杂功能或大规模迁移。
* **Apps**：把构建结果部署为托管应用，并以链接分享。
* **Agents SDK**：开发者可在驱动 Grok Build 的同一套 harness 上自建智能体与应用。
* **Computer use**：智能体可操作桌面应用并检查 UI 成果，运行在本机或云端虚拟机。
* **SSH 场景延续**：通过 SSH 运行的智能体在笔记本合盖后仍可继续工作。

官方透露，此次重写本身即借助 Grok Build 的 Projects 完成：由工程师、产品经理与设计师组成的小团队，在共享项目空间调用多个智能体协同开发，把原预计数月的工期压缩到数周[^4][^5]。

## 五、终端侧：第三方模型与迁移入口

对原 Cursor CLI 用户，新版 TUI 在保留 Grok Build 界面的同时，补齐了以下能力[^3]：

* **第三方模型**：可直接在终端使用 Anthropic、Google 及开放模型。
* **Code mode 与 workflows**：把大任务拆分、分发至数百个智能体并行执行并统一校验，最终汇总为一份报告。
* **动态记忆**：智能体可继承此前会话经验。
* **智能体互信**：子智能体之间可直接协调、相互解阻，用户可随时介入引导。
* **远程控制**：在笔记本上启动会话，用 Grok Build 移动应用继续操控；命令、文件编辑与测试仍在本机执行。
* **迁移工具**：`/import-claude` 导入 Claude Code 配置，`/resume-claude`、`/resume-codex` 接续历史会话。

## 六、关键时间点：12 月 7 日起改用 @Build

官方给出的唯一硬性期限在编辑器之外：**自 12 月 7 日起**，在 Slack、GitHub、Linear、Jira 等应用中调用编程智能体，需将 **@Cursor 换成 @Build**；而以 `agent` 命令调用的命令行与 API 自动化不受影响，可照原样运行[^3][^9]。

新版 Agents Window 已于 11 月 30 日进入公开测试，未来数周扩大推送[^3]。

## 七、背景：从 600 亿美元收购到品牌统一

品牌整合的起点是并购。据公开记录，SpaceX 于 2026 年 4 月 21 日宣布与 Cursor 达成协议，取得以 **600 亿美元**收购该公司的权利（或支付 100 亿美元开展联合工作）；6 月 16 日行使收购权，以全股票方式收购 Cursor 母公司 Anysphere；交易于 **8 月 14 日**完成，Anysphere 流通股折算为 389,289,254 股 SpaceX A 类普通股，对应隐含股权价值 600 亿美元，Cursor 作为全资子公司并入 SpaceXAI 团队[^8]。

中文媒体援引 SpaceX 向美国证券交易委员会提交的文件称，换股比例即以 600 亿美元隐含估值为基础确定[^7]。此前，Cursor 于 2025 年 11 月完成 23 亿美元 D 轮融资，投资方包括 Accel、Thrive Capital、a16z、Coatue、英伟达与谷歌[^6]。

并购后双方已陆续完成产品团队与机器学习团队整合，本次更名是**首次品牌层面的统一**[^5][^7]。

## 八、影响与待观察

1. **品牌资产的取舍。** Cursor 在过去两年几乎是“AI 编程”的代名词，改名意味着放弃这一认知资产；官方以“产品更好”作为回应，原 Cursor 工程负责人 Andrew Milich 称合并团队“不只是改名”，原 CEO Michael Truell 则主推新界面[^7]。市场是否接受，需看后续留存数据而非发布话术。
2. **第三方模型的持续性。** “继续支持 Anthropic、Google 与开放模型”是本次安抚用户的核心承诺，但模型供给取决于商业协议。参考案例：OpenAI 曾在 11 月 12 日表示已临时延长 Cursor 的模型访问期，却未给出新的截止日期[^9]。承诺的稳定性应视为有条件。
3. **与 Grok 生态的绑定程度。** 产品已进入 X 订阅捆绑，官方同时提供 Agents SDK 与 Apps 部署，路径指向“平台化”而非“编辑器”。这会改变开发者的迁移成本结构[^9][^3]。
4. **口径需谨慎。** “3 倍”“3–10 倍”分别指界面响应与整体体验，官方未披露编码速度或任务完成时间的对照数据，第三方基准出来前不宜合并引用[^3][^9]。

***

[^1]: Cursor 并入 Grok Build：xAI 统一编程产品品牌（官方公告摘要）- AIHOT, [https://aihot.news/items/d5k1tq2gbskrefb6s5d7lhfrc](https://aihot.news/items/d5k1tq2gbskrefb6s5d7lhfrc)&#x20;



[^2]: Cursor is now Grok Build（官方公告页，内容以 Cursor 官方论坛同文为准）- Grok News, [https://grok.com/news/cursor-is-now-grok-build](https://grok.com/news/cursor-is-now-grok-build)&#x20;



[^3]: Cursor is now Grok Build（官方公告全文）- Cursor Community Forum, [https://forum.cursor.com/t/cursor-is-now-grok-build/179623](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)&#x20;



[^4]: 马斯克出手整合 AI 编程业务：Cursor 正式更名 Grok Build 速度最高提升 10 倍 - 东方财富网, [https://finance.eastmoney.com/a/202612013943402528.html](https://finance.eastmoney.com/a/202612013943402528.html)&#x20;



[^5]: 再见了 Cursor，AI 创业的草莽时代结束了 - 36氪, [https://36kr.com/p/4092896745882120](https://36kr.com/p/4092896745882120)&#x20;



[^6]: Cursor 已死 - 新浪财经, [https://finance.sina.com.cn/wm/2026-12-01/doc-inkaqzyh7529370.shtml](https://finance.sina.com.cn/wm/2026-12-01/doc-inkaqzyh7529370.shtml)&#x20;



[^7]: Cursor 改名 Grok Build，SpaceX 整合 AI 编程 - 新浪财经, [https://cj.sina.com.cn/articles/view/5953189932/162d6782c067055gnp](https://cj.sina.com.cn/articles/view/5953189932/162d6782c067055gnp)&#x20;



[^8]: Cursor (company)（并购与换股条款）- Wikipedia, [http://www.shturl.cc/d67b7ec2b189e39935cc9718d8c23e1d](http://www.shturl.cc/d67b7ec2b189e39935cc9718d8c23e1d)&#x20;



[^9]: Cursor becomes Grok Build, with a December 7 change for teams - Tech My Money, [https://techmymoney.com/2026/12/01/cursor-grok-build/?amp\=1](https://techmymoney.com/2026/12/01/cursor-grok-build/?amp=1)
