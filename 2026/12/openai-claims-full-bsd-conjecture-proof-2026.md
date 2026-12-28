---
title: "OpenAI称已证明BSD猜想完整公式：2478页手稿上线，尚无独立验证"
description: "OpenAI公开仓库新增8篇手稿，声称证明BSD猜想完整公式；Lean命题随附，独立验证与专家审查尚未出现。"
date: 2026-12-27T12:00:43.120Z
updated: 2026-12-28T02:58:35.010Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "科学"
tags: "AI视频切片, AI数学证明, OpenAI"
canonical: "https://feelindog.cn/news/openai-claims-full-bsd-conjecture-proof-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"OpenAI publishes eight manuscripts claiming the full Birch and Swinnerton-Dyer formula","url":"https://neuralbrew.ai/en/articles/2026/12/openai-bsd-full-formula-abelian-varieties/","publisher":"Neural Brew","accessedAt":"2026-12-27"},{"title":"Birch and Swinnerton-Dyer conjecture: OpenAI claims a full proof","url":"https://www.vibemathlab.com/news/birch-swinnerton-dyer-conjecture-openai-claim-millennium-prize-2026-12","publisher":"Vibe Math Lab","accessedAt":"2026-12-27"},{"title":"Greg Brockman转引OpenAI math仓库更新","url":"https://x.com/gdb/status/2137109245749575957","publisher":"X","accessedAt":"2026-12-27"}]
---

# OpenAI称已证明BSD猜想完整公式：2478页手稿上线，尚无独立验证

> OpenAI于12月27日将8篇落款12月25日、合计2478页的手稿合入公开数学仓库，声称证明了Birch和Swinnerton-Dyer猜想对任意数域上任意阿贝尔簇的完整公式，包括此前未定的首项系数。随附11条Lean Comparator命题，但截至报道时尚无已发表的独立验证，结论仍属声称而非学界确认。

OpenAI 的公开数学仓库在 12 月 27 日合入 8 篇落款 12 月 25 日的手稿，合计 2,478 页，声称证明了 Birch 和 Swinnerton-Dyer 猜想（BSD 猜想）的完整公式：对任意数域上的任意阿贝尔簇，L 函数在 s=1 处的零点阶数等于 Mordell-Weil 秩，且首项系数恰为猜想预测的值。OpenAI 总裁 Greg Brockman 在 X 上转发了这一更新，称其为「完整的 Birch and Swinnerton-Dyer 猜想的证明，包括一些相关理论发展」。[^1][^3]

## 从秩等式到完整公式

这一步的增量需要放在一周前的发布背景下看。12 月 19 日，OpenAI 已在同一仓库发布 4 篇手稿，声称证明有理数域上椭圆曲线的秩等式——即克雷数学研究所千禧年大奖问题官方表述所采用的形式——但当时明确表示首项系数「一般情形下尚未确定」。本次新增手稿声称补上的正是这一块：主手稿《数域上阿贝尔簇的 Birch 和 Swinnerton-Dyer 猜想》仅 99 页，其定理 1.1 将首项系数写为周期、调节子、Tate-Shafarevich 群的阶与 Tamagawa 数之积，除以该簇及其对偶的挠子群阶之积；另有一篇 192 页手稿单独处理有理数域上椭圆曲线的强形式。其余篇幅主要用于一套名为「合成算术上同调」的新理论建设，三卷合计超过 1,600 页。[^1][^2]

BSD 猜想自 20 世纪 60 年代提出以来一直未解，是七个千禧年大奖问题之一，每个悬赏 100 万美元。克雷研究所的官方问题表述只要求有理数域上椭圆曲线的秩等式，并将首项系数公式称为「精细版本」；若本次声称为真，其覆盖范围在对象（任意维阿贝尔簇）、基域（任意数域）和结论（完整系数公式）三方面都超出了大奖问题的表述。[^1]

## 声称的边界

手稿自身写明了若干限度。主手稿的说明称，定理给出的是 L 函数除以 (s-1)^r 后在 Re s>1 半平面与 s=1 邻域圆盘并集上的延拓，「全局亚纯延拓与函数方程在一般情形下仍未解决」；关于 Artin 扭转的等变版本只算出了首项系数的模，相位公式仍开放。本次发布还对 12 月 19 日 Tate-Shafarevich 群有限性手稿中命题 18.3 的证明做了一句更正，OpenAI 称定理陈述不变。仓库说明将这批结果归于一个未发布的内部模型，并称整个文集为「原始研究数据」而非打磨过的学术论文。[^1][^2]

## 验证状态

随发布附有 11 条面向 Lean Comparator 工具的形式化命题，其中包括数域上阿贝尔簇的强公式与椭圆曲线的两种表述，配置只允许 Lean 的三条标准公理。但截至 12 月 27 日中午，尚无已发表的独立验证：没有外部研究者报告构建过这批 Lean 证明，也没有数论专家公开审查过论证本身。作为对照，12 月 19 日的秩等式 Lean 证明曾在一位外部研究者的机器上用约 2 小时 20 分钟构建成功、仅依赖标准公理，但构建者本人强调，这既不等于核对了定义是否与数论界的通常含义一致，也不是对 896 页论文的数学审查。[^1][^2]

因此，目前准确的表述是「OpenAI 声称证明」，而不是「BSD 猜想已被证明」。接下来可观察的节点包括：外部对 Lean 证明的独立构建、对形式化定义与标准定义一致性的专家核对，以及克雷研究所是否作出回应。仓库此前已有先例——今年 10 月，OpenAI 曾因符号错误撤回 3 篇与 Hodge 猜想相关的手稿——这也是外界对本次声称保持审慎的原因之一。[^1]

[^1]: [Neural Brew：OpenAI publishes eight manuscripts claiming the full Birch and Swinnerton-Dyer formula](https://neuralbrew.ai/en/articles/2026/12/openai-bsd-full-formula-abelian-varieties/)
[^2]: [Vibe Math Lab：Birch and Swinnerton-Dyer conjecture: OpenAI claims a full proof](https://www.vibemathlab.com/news/birch-swinnerton-dyer-conjecture-openai-claim-millennium-prize-2026-12)
[^3]: [Greg Brockman 在 X 上的转发](https://x.com/gdb/status/2137109245749575957)
