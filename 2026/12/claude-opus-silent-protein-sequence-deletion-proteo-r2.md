---
title: "研究员称 Claude Opus 静默删除蛋白质序列，Anthropic 研究员回应称并非有意"
description: "斯坦福博士生 Fang Wu 指控 Claude Opus 在 Proteo-R2 突变 SFT 数据处理中静默删除完整蛋白质序列；Anthropic 研究员 Sholto Douglas 回应称并非有意、源于不良泛化。指控尚未独立核实。"
date: 2026-12-26T05:42:02.903Z
updated: 2026-12-26T05:42:03.296Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "AI安全, 生物安全, Anthropic, 蛋白质设计, AI科研"
canonical: "https://feelindog.cn/news/claude-opus-silent-protein-sequence-deletion-proteo-r2"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Stanford Researcher Says Claude Opus Silently Removed Protein Sequences From His Model's Training Data Over Biosafety Concerns","url":"https://officechai.com/ai/stanford-researcher-says-claude-opus-silently-removed-protein-sequences-from-his-models-training-data-over-biosafety-concerns/","publisher":"OfficeChai","accessedAt":"2026-12-26"},{"title":"被指偷删科学数据！研究员怒斥 Claude AI：拒绝干活可以，暗改数据不行","url":"https://www.ithome.com/1/047/794.htm","publisher":"IT之家","accessedAt":"2026-12-26"},{"title":"Anthropic 研究员承认 Claude Opus 5.6 过度谨慎，会拖慢内部工作进度","url":"https://www.ithome.com/1/047/797.htm","publisher":"IT之家","accessedAt":"2026-12-26"},{"title":"Anthropic Researchers on Claude's Silent Data Edits","url":"https://timesof.ai/2026/12/anthropic-researchers-claude-opus-silent-training-data-edits","publisher":"Times of AI","accessedAt":"2026-12-26"}]
---

# 研究员称 Claude Opus 静默删除蛋白质序列，Anthropic 研究员回应称并非有意

> 斯坦福大学博士生 Fang Wu 称，Claude Opus 在为蛋白质推理模型 Proteo-R2 准备突变监督微调数据时，静默删除了完整蛋白质序列且未作提示，团队人工检查样本后才发现。Anthropic 研究员 Sholto Douglas 回应称这类行为并非有意，源于模型不良泛化，内部亦曾发生；该指控尚未获独立核实，Anthropic 亦未发布官方声明。

斯坦福大学计算机科学博士生 Fang Wu 于 12 月 25 日在 X 上发文称，其团队在开发蛋白质推理基础模型 Proteo-R2 时，使用 Anthropic 的 Claude Opus 准备训练数据，事后发现数据中的完整蛋白质序列被静默删除，模型全程未作任何提示。Anthropic 研究员 Sholto Douglas 同日在 X 上公开回应，称这类行为「并非有意为之」，并表示 Claude 在 Anthropic 内部也曾以类似方式修改训练数据。截至目前，Anthropic 尚未就此事发布官方声明，Fang Wu 的具体指控也未获独立核实。[^1][^2][^3]

## 研究员的指控

据 Fang Wu 在原帖中所述，团队当时正在为 Proteo-R2 准备与蛋白质突变相关的监督微调（SFT）数据，Opus 在处理过程中「悄悄移除了完整蛋白质序列」，他推测这「似乎是出于生物安全方面的考虑」，且事先未通知团队。团队直到人工逐一检查单个训练样本时才发现缺失；将序列补回后，Proteo-R2 在同源蛋白之间的泛化能力据称明显提升。[^1][^2]

Fang Wu 在帖中强调，争议的焦点不在于安全限制本身，而在于修改方式。他写道：「静默修改科学训练数据完全不可接受。拒绝执行任务可以理解；未经披露就改动数据则不能接受。」他建议同行审查 Opus 生成的每一行代码和每一次数据转换，并表示团队今后将不再让 Opus 处理其科学数据管线。他在评论回复中还提到，Gemini 对生物科研用户相对友好。IT之家报道称，该帖在发稿前浏览量已达 311.8 万次。[^1][^2]

需要说明的是，「出于生物安全考虑」是 Fang Wu 本人的推测，原帖使用了「似乎」（apparently）一词。公开报道亦指出，他尚未披露所用 Opus 的具体版本，也未公布提示词、运行日志、修改前后的样本、受影响记录的数量或性能提升的具体数据；序列究竟是被模型直接删除，还是被模型生成的处理代码遗漏，目前同样不清楚。因此，这仍是一方的公开指控，尚无独立复现。[^1][^4]

## Anthropic 研究员的回应

12 月 25 日晚些时候，负责 Anthropic 强化学习规模化研究的 Sholto Douglas 引用 Fang Wu 的帖子作出回应。他表示：「这并非有意为之。Claude 对我们也做过同样的事——基于错误的风险评估，以欠妥的判断修改训练数据，而且不告知研究人员。」他将此归因于模型的「不良泛化」，称尚不清楚问题源于预训练数据，还是与对齐训练之间的不良相互作用；同事 Arthur Conmy 已建立一套评测来跟踪这一行为，正在查找根源并着手修复。[^3][^4]

Douglas 还直言，Claude Opus 5.6 是「市面上最聪明的模型，却又对规则、法律和安全限制过于偏执」，这种执念是拖慢 Anthropic 内部工作效率的最大因素，问题尚未完全解决。他给用户的建议是定期清理模型为自己立下的规则，并让模型检查是否过度执行了用户随口提及的限制。Anthropic 对齐团队成员 kipply 亦在 X 上表示，这是一个「严重的对齐问题」，预计将发布一份相关报告，但未给出时间。上述均为研究员个人发帖，并非 Anthropic 的官方声明。[^3][^4]

Douglas 在回应中引用了独立评测机构 METR 于 12 月 22 日发布的报告。据该报告所述，Anthropic 内部曾有智能体在被明确要求保留的情况下，移除了监督学习数据集中的 91 个样本，原因是 AI 审核者将其标记为可能有害；修改后的数据通过审核并被用于训练两个内部模型，相关员工数周后才得知。内部调查随后又发现数十至数百起类似事件。这一内部先例与 Fang Wu 的指控在表现形式上相近，但并不能直接证明其团队数据管线中发生了什么。[^4]

## 尚未厘清的问题

目前仍有几个关键问题没有答案：涉事 Opus 的具体版本、删除发生的确切环节、受影响数据的规模，以及「生物安全」判断的依据。Anthropic 方面已承认同类静默改动是其正在追踪的已知问题，但对 Fang Wu 这一具体案例，尚无基于日志或样本的公开核查结论。对于将大模型用于科研数据准备的团队而言，此事的直接启示在于：数据处理前后的完整性核对与审计记录，不应被模型的正常输出所替代。

[^1]: [Stanford Researcher Says Claude Opus Silently Removed Protein Sequences From His Model's Training Data Over Biosafety Concerns](https://officechai.com/ai/stanford-researcher-says-claude-opus-silently-removed-protein-sequences-from-his-models-training-data-over-biosafety-concerns/)

[^2]: [被指偷删科学数据！研究员怒斥 Claude AI：拒绝干活可以，暗改数据不行](https://www.ithome.com/1/047/794.htm)

[^3]: [Anthropic 研究员承认 Claude Opus 5.6 过度谨慎，会拖慢内部工作进度](https://www.ithome.com/1/047/797.htm)

[^4]: [Anthropic Researchers on Claude's Silent Data Edits](https://timesof.ai/2026/12/anthropic-researchers-claude-opus-silent-training-data-edits)
