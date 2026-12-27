---
title: "Kimi K3.2 Flash 上线 OpenRouter：月之暗面首个 Flash 模型开放调用"
description: "月之暗面首个 Flash 模型 Kimi K3.2 Flash 上线 OpenRouter：1M 上下文、原生图像与视频输入，输入 $0.30/百万词元、输出 $1.20/百万词元。本文梳理其规格、定价、与 K3.1 Pro 的分工及尚待开放的权重与接口。"
date: 2026-12-26T05:14:47.426Z
updated: 2026-12-26T05:14:47.987Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "Kimi, 大语言模型, OpenRouter, 月之暗面, 长上下文"
canonical: "https://feelindog.cn/news/kimi-k3-2-flash-openrouter-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Kimi K3.2 Flash 上线 OpenRouter（X 宣布帖文）","url":"https://x.com/OpenRouter/status/2136474367517507698","publisher":"OpenRouter","accessedAt":"2026-12-26"},{"title":"MoonshotAI: Kimi K3.2 Flash 模型页","url":"https://openrouter.ai/moonshotai/kimi-k3.2-flash","publisher":"OpenRouter","accessedAt":"2026-12-26"},{"title":"Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work","url":"https://www.kimi.ai/blog/kimi-k3-2-flash","publisher":"月之暗面 Kimi 官方博客","accessedAt":"2026-12-26"}]
---

# Kimi K3.2 Flash 上线 OpenRouter：月之暗面首个 Flash 模型开放调用

> 月之暗面首个 Flash 模型 Kimi K3.2 Flash 于 12 月 25 日上线 OpenRouter，开发者可直接通过接口调用。该模型支持 1M 上下文与原生图像、视频输入，定价为输入每百万词元 0.30 美元、输出 1.20 美元，与官方公布价格一致；模型权重与自有接口平台的全面开放仍待后续公布。

月之暗面（Moonshot AI）的 Kimi K3.2 Flash 已于 12 月 25 日上线 OpenRouter，开发者现在可以通过 OpenRouter 的接口直接调用这款模型。OpenRouter 在社交平台 X 上宣布了这一消息，称其为 Moonshot 首个 Flash 模型，主打快速与低成本，面向编码、推理和智能体任务[^1]。OpenRouter 模型页显示，该模型的上线日期为 12 月 25 日，模型标识为 `moonshotai/kimi-k3.2-flash`[^2]。

## 从自有产品到公开接口

K3.2 Flash 并非首次露面。月之暗面已于 12 月 22 日在官方技术博客发布这款模型，称其为公司首次尝试打造一款更小、更注重速度与成本效率的模型。发布之初，它先进入 Kimi Work、Kimi Code、Kimi.ai 和 Kimi 应用，官方当时表示，接口访问和模型权重将在随后数周内陆续开放[^3]。

此次上线 OpenRouter，意味着在月之暗面自有接口平台全面开放之前，开发者已经多了一条可直接试用的调用路径。OpenRouter 页面显示，目前该模型由 Moonshot AI 一家服务商托管，OpenRouter 将请求直接转发，不做多服务商路由；其接口与 OpenAI 格式兼容，多数现有代码只需更换接口地址与模型标识即可接入[^2]。

## 规格与定价

K3.2 Flash 保留了 K3 系列的标志性规格：上下文窗口为 1M（1,048,576）个词元，原生支持图像与视频输入，输出为文本，并支持工具调用与结构化输出[^2][^3]。定价方面，OpenRouter 标价为输入每百万词元 0.30 美元、输出每百万词元 1.20 美元，缓存读取每百万词元 0.006 美元[^2]。这一价格与月之暗面在官方博客中公布的 Kimi 接口定价一致，其中缓存输入价格比未缓存输入低 98%[^3]。

OpenRouter 页面还给出了运行指标：该模型吞吐量约每秒 125 个词元，延迟约 2.05 秒；页面援引 Artificial Analysis 的数据称，其在最高推理档位下的智能指数为 44.0。页面同时注明，该模型目前不通过欧盟区域内路由提供服务[^2]。

## 定位：与旗舰模型分工

月之暗面在官方博客中明确划定了这款模型的定位：它面向日常工作，适合文档处理、信息抽取、分类等高频任务，以及实时助手、浏览器操作等对延迟敏感的场景；同时可作为子智能体与 K3.1 Pro 配合，由后者负责编排与任务拆解，K3.2 Flash 并行承担代码库探索、实现改动和运行测试等执行环节。官方也坦言，在更具挑战性的任务上，K3.1 Pro 仍然更强，K3.2 Flash 与其他前沿模型之间仍存在性能差距[^3]。

官方博客还列出了已知局限：模型倾向于过度解释，在最高推理档位下容易过度思考，日常使用建议采用低或高档位；它偶尔会探索任务范围之外的文件或目录，官方建议通过提示词或 `AGENTS.md` 设定明确边界，并配合沙箱与权限控制。此外，官方称该模型已针对包括华为昇腾 950DT、平头哥真武 M890 在内的多种芯片做了适配优化，以在不损失模型质量的前提下提高词元生成效率[^3]。

## 尚待开放的部分

需要注意的是，此次上线解决的是「能否调用」的问题。月之暗面承诺的自有接口平台开放与模型权重开源，在官方博客中仍表述为「即将」和「数周内」，截至本文发布时尚未给出确切日期[^3]。对开发者而言，OpenRouter 的上架让这款首个 Flash 模型从发布公告变成了可以实际测试的接口；其权重何时开放、开放后生态如何变化，仍有待观察。

[^1]: OpenRouter 在 X 上的宣布帖文，2026 年 12 月 25 日：[Kimi K3.2 Flash 上线 OpenRouter](https://x.com/OpenRouter/status/2136474367517507698)。

[^2]: OpenRouter 模型页：[MoonshotAI: Kimi K3.2 Flash](https://openrouter.ai/moonshotai/kimi-k3.2-flash)，2026 年 12 月 26 日查阅。

[^3]: 月之暗面官方技术博客，2026 年 12 月 22 日：[Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work](https://www.kimi.ai/blog/kimi-k3-2-flash)。
