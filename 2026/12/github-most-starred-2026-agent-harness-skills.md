---
title: "2026 GitHub 星标榜：开发者把星投给了智能体的脚手架"
description: "解读 MostStarred 2026 GitHub 年度增星榜：rea、openclaw、skills、superpowers、ECC、deepseek-harness 等项目霸榜，反映智能体基础设施、技能生态与 harness 竞争的趋势。"
date: 2026-12-29T07:27:20.998Z
updated: 2026-12-29T07:27:21.311Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "AI Agent"
canonical: "https://feelindog.cn/news/github-most-starred-2026-agent-harness-skills"
contentType: "original"
editorialType: "analysis"
aiAssisted: false
sources: [{"title":"MostStarred 2026 年度增星榜","url":"https://moststarred.com/trending/year"}]
---

# 2026 GitHub 星标榜：开发者把星投给了智能体的脚手架

> MostStarred 的 2026 年度增星榜显示，前十名几乎全部与 AI 智能体有关：逆向工程工具 rea 以约 51.4 万增星居首，openclaw、mattpocock/skills、superpowers、ECC、deepseek-harness、hermes-agent 紧随其后。星标流向说明，开发者的注意力正从模型本身转向让智能体可靠工作的脚手架、技能与记忆层。

如果只看一张榜单来判断 2026 年开发者在关心什么，MostStarred 的年度增星榜足够说明问题：前十名里，几乎找不到与 AI 智能体无关的项目。[^1]

榜首是 morluto/rea，一年增星约 51.4 万，定位是把逆向工程从应用行为做到原生二进制。第二名 openclaw 约 39.8 万，口号是「真正做事的 AI」。第三名 mattpocock/skills 约 36.0 万，第四名 obra/superpowers 约 33.4 万，第五名 affaan-m/ECC 约 33.2 万，第六名 deepseek-ai/deepseek-harness 约 30.2 万，第七名 NousResearch/hermes-agent 约 27.8 万。往后还有 andrej-karpathy-skills、ponytail、orca、opencode、anthropics/skills，增星都在 18 万以上。[^1]

这不是一份「最受欢迎的开源软件」榜单，而是一份注意力流向图。它记录的不是谁的存量最大，而是这一年里，开发者愿意把星——一种近乎零成本的公开表态——投给什么。答案高度集中：投给让智能体能干活的那一层。

## 模型退后，脚手架向前

榜单最值得注意的，不是智能体项目多，而是智能体项目里「模型本身」很少。排在前列的，多数不是新模型，而是围绕模型的工程层：skills 是可复用的行为规范，harness 是运行与编排的框架，ECC 自称「agent harness 性能优化系统」，deepseek-harness 的口号是「一切皆插件」。[^1]

这反映了一个朴素的事实：模型能力在过去几年快速商品化，真正拉开差距的，是模型被放进什么样的工作环境里。同一个模型，配上不同的工具、记忆、权限与流程，产出质量可以差出一个数量级。开发者用星标投票，投的正是这一层——谁能把智能体从演示变成日常工具。

rea 登顶也符合这个逻辑。它做的不是聊天，而是逆向工程：从应用行为到原生二进制。这种「让智能体去啃硬骨头」的工具，恰好是脚手架价值的极端形态——把原本需要专家经验的流程，封装成智能体可执行的路径。

## Skills 成为新的分发单位

榜单里 skills 类项目密度惊人：mattpocock/skills、superpowers、andrej-karpathy-skills、anthropics/skills、ui-ux-pro-max-skill、taste-skill、agent-skills、humanizer……从工程规范到设计品味，从 Karpathy 的编码避坑清单到「去掉 AI 味」的写作技能，几乎每个工种都在把自己的经验写成一份可被智能体加载的文件。[^1]

这意味着软件分发的单位正在变化。过去分发的是库和框架，开发者把代码集成进自己的项目；现在分发的是行为——一份 Markdown、一套流程、一组约束，智能体读完就能照着做。Anthropic 官方的 skills 仓库增星约 18.4 万，说明平台方也在把这种格式标准化。[^1]

Skills 生态的繁荣有两面。一面是经验的民主化：一个资深工程师的判断力可以被复制给成千上万个智能体。另一面是质量的参差：星标高不等于可靠，技能文件里写错的流程会被智能体一丝不苟地执行。2026 年的榜单奖励的是「写下来」这个动作本身，至于写得对不对，要靠之后的使用来筛选。

## Harness 竞争：谁来管智能体

另一条主线是 harness——智能体的运行框架。openclaw、hermes-agent、opencode、ECC、deepseek-harness、cc-switch、orca、paperclip……它们竞争的不是模型智商，而是编排能力：多智能体调度、记忆持久化、工具接入、权限控制、成本管理。榜单中段的 claude-mem（跨会话记忆）、headroom 与 rtk（压缩 token 消耗）、firecrawl（给智能体接上网络）都是同一逻辑的配件。[^1]

这场竞争的形态，很像移动互联网早期的应用商店之争：谁掌握分发与运行环境，谁就掌握生态。区别在于，harness 层目前高度开源、高度碎片化，没有一家能像平台那样收租。DeepSeek 把 harness 做成插件化架构并开源，Nous Research 让 hermes-agent 主打「与你一起成长」，都是在用开放换生态位。

值得留意的是中国项目在榜单中的位置：deepseek-harness 第六，MoneyPrinterTurbo、Scrapling、MiroFish、daily_stock_analysis、hello-agents 等也在前列。智能体基础设施不是硅谷的独角戏，开源社区的参与是全球性的。[^1]

## 星标的泡沫与信号

当然，星标有泡沫成分。增星 51 万意味着什么？它不等于 51 万用户，更不等于 51 万生产环境部署。榜单里也有 awesome、public-apis、build-your-own-x 这类长期收藏型项目，增星来自新一波开发者涌入 GitHub 本身。把星标当作使用量，是误读；把它当作注意力的温度计，则大体准确。

温度计显示的趋势是清楚的：2026 年，开发者的集体注意力从「模型有多聪明」转向「智能体有多可靠」。Skills 解决行为规范，harness 解决运行编排，记忆与压缩解决成本与连续性。模型层的大厂竞争仍在继续，但开源社区的创造力，已经主要花在模型之外的那一圈。

这对普通开发者的含义也很直接：下一轮技能溢价，可能不来自会不会调模型，而来自能不能把自己的经验写成智能体可执行的规范，并把它放进一个可靠的运行框架里。榜单前十名，恰好就是这两种能力的货架。

[^1]: [MostStarred：2026 年 GitHub 年度增星榜](https://moststarred.com/trending/year)，数据为 2026 年 12 月 29 日抓取的年度增星数。
