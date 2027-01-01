---
title: "AI先证明了黎曼假设？Anthropic与OpenAI先后给出证明，数学家称方法「完全陌生」"
description: "Anthropic研究员与Claude合作证明黎曼假设，OpenAI以算术张量几何推广至所有数域，Lean核查通过，数学家称方法完全陌生。"
date: 2027-01-01T02:07:14.938Z
updated: 2027-01-01T02:07:15.302Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "科学"
tags: "数学, 黎曼假设, Anthropic, OpenAI"
canonical: "https://feelindog.cn/news/ai-riemann-hypothesis-proof-anthropic-openai-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"AI is coming up with math that even experts find strange","url":"https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/","publisher":"TechCrunch","accessedAt":"2027-01-01"},{"title":"A Machine-Checked Proof of the Riemann Hypothesis","url":"https://destbreso.com/blog/machine-checked-proof-riemann-hypothesis-2026","publisher":"destbreso.com","accessedAt":"2027-01-01"},{"title":"Reading OpenAI's Proof of the Extended Riemann Hypothesis","url":"https://hexagonmath.org/pdf/2612.01637v1","publisher":"Hexagon Math","accessedAt":"2027-01-01"}]
---

# AI先证明了黎曼假设？Anthropic与OpenAI先后给出证明，数学家称方法「完全陌生」

> 2026年秋，AI先后攻克了被称为数学最大未解难题的黎曼假设。11月20日，Anthropic数学家Levent Alpöge发布与Claude合作的证明，覆盖黎曼假设及Dirichlet L函数的广义黎曼假设，并附Lean形式化代码；12月12日，OpenAI发布145页手稿，以源自芯片逻辑电路问题的「算术张量几何」证明所有数域Dedekind zeta函数的扩张黎曼假设。牛津数论学家James Maynard称这些系统开始构建真正的理论，而数学在他看来「完全陌生」。

2026 年秋天，数学界最大的未解难题被 AI 连续攻克了两次。《纽约时报》12 月 31 日的报道经 TechCrunch 转述称，OpenAI 今秋让其 AI 智能体搜寻数学与计算机科学的突破，以一种被称为「张量几何」的混合方法破解了黎曼假设——这套方法源自 AI 处理芯片内部逻辑电路问题的工作，随后被用于一个重要的代数问题，最终用于黎曼假设本身。[^1]

## 两条路径，三周之隔

OpenAI 并非第一家。TechCrunch 指出，Anthropic 的一位研究员三周前已宣布一项证明，以完全不同的路径使用该公司的 Claude 软件，双方还就功劳归属有过口头交锋；同一天，斯坦福研究者 Alessandro Masullo 的一项证明也出现，斯坦福一位教授称其完全没有 AI 参与。[^1]

更具体的记录显示，11 月 20 日，Anthropic 数学家 Levent Alpöge 发布了一份四页说明及约 1700 万行、分布在 175187 个文件中的 Lean 代码库，称自己与 Claude 合作发现了黎曼假设的证明，方法可推广至广义黎曼假设。[^2] 次日，维护 Lean 证明检查器与 Mathlib 数学库的 Lean Focused Research Organization 与 Mathlib Initiative 发表联合声明，确认黎曼假设的陈述与证明均正确。[^2] 该证明覆盖黎曼假设及 Dirichlet L 函数的广义黎曼假设，但不包括所有数域的 Dedekind zeta 函数等更广情形。[^2]

12 月 12 日，OpenAI 发布了一份 145 页手稿，宣称证明了所有数域 Dedekind zeta 函数的扩张黎曼假设，并附 Lean 形式化；有理数域的情形即经典黎曼假设。[^3] 这一框架被称为「算术张量几何」：张量被赋予几何位置，乘积公式把局部整除性与全局大小联系起来，把假设中多余的素数转化为信息增益的上界，而独立的几何构造又迫使同一增益必须很大。[^3]

## 「数学看起来完全陌生」

《纽约时报》着力呈现的是，连顶尖数学家也表示尚未完全理解这套新方法。牛津数论学家、曾经的怀疑者 James Maynard 说，这些系统开始构建真正的理论，而数学在他看来「完全陌生」。[^1] 这一转变来得很快：就在 2026 年 1 月，加州大学洛杉矶分校数学家陶哲轩还把最新的 AI 模型比作一个为考试背下了一切、却没有真正理解概念的聪明学生。[^1]

需要分清的是核查的层次。外部核查通过的是 Lean 形式化——即代码中的陈述被机器检查无误；145 页手稿的数学论述本身尚未完成同行评审，形式化陈述是否完整对应手稿主张，也是独立的问题。[^3] Alpöge 的证明同样以 Lean 代码库为核心证据，人类可读的短证明仍在被整理和缩减之中。[^2]

## 新想法，还是旧想法的重组

AI 是否真的在产生新想法，仍有争论。现就职于 Google Gemini Notebook 的作家 Steven Johnson 对《纽约时报》表示，多数想法都是旧想法的重组：古腾堡发明印刷机，借用了葡萄园酿酒的螺旋压榨机，并把这项来自完全不同领域的技术加以改造；他的观点是，即便是重组的想法也可以是新的，如果这种重组有用，「就必须把它视为一个新想法」。[^1]

TechCrunch 还提醒了两条边界：大问题仍是人类提出的；物理与生物学对 AI 会更难，因为那里的新想法必须在真实世界中检验。[^1] 但无论功劳如何分配，2026 年 11 至 12 月的这一连串证明已经改变了数学研究的默认假设——AI 不再只是辅助计算和检索的工具，它开始给出人类专家需要重新学习的证明路径。接下来几个月，数学界对这两套证明的消化、简化和推广，将决定这究竟是一次孤立的轰动，还是一个新时代的起点。

[^1]: [TechCrunch：AI is coming up with math that even experts find strange](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/)
[^2]: [A Machine-Checked Proof of the Riemann Hypothesis: What Was Proved and What Is Still Missing](https://destbreso.com/blog/machine-checked-proof-riemann-hypothesis-2026)
[^3]: [Hexagon Math：Reading OpenAI's Proof of the Extended Riemann Hypothesis](https://hexagonmath.org/pdf/2612.01637v1)
