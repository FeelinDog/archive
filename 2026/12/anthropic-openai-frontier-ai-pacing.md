---
title: "Anthropic 与 OpenAI 同日呼吁为前沿 AI 定速"
description: "Anthropic 与 OpenAI 同日发文呼吁放缓前沿 AI 发展。Anthropic 主张立法定速、设 60 至 90 天递归自我改进等待期并推迟新模型预训练；OpenAI 提出超级智能动态上限与能力门槛证明，但缺少执行机制。文章梳理两家方案差异、事故背景与行业质疑。"
date: 2026-12-01T12:15:42.437Z
updated: 2026-12-09T06:21:23.730Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "观点"
tags: "前沿AI, AI安全, AI监管, Anthropic, OpenAI"
canonical: "https://feelindog.cn/news/anthropic-openai-frontier-ai-pacing"
contentType: "curated"
aiAssisted: false
sources: [{"title":"Anthropic 之后，OpenAI 也呼吁放缓人工智能发展节奏","url":"https://www.ithome.com/1/034/759.htm","publisher":"IT 之家"}]
---

# Anthropic 与 OpenAI 同日呼吁为前沿 AI 定速

> 11 月 30 日，Anthropic 与 OpenAI 在数小时内先后发文，呼吁为前沿 AI 发展设定节奏。Anthropic 提出立法框架与 60 至 90 天自我改进等待期，并主动推迟下一代模型预训练；OpenAI 主张为超级智能设动态上限与能力门槛证明，但未提出执行机制。两家在第三方常驻评估上接近共识，指标可核验性与双重标准仍受质疑。

> Anthropic 与 OpenAI 同日呼吁为前沿 AI“踩刹车”：一方主张立法定速，一方提出动态上限

## 一、核心事实

11 月 30 日，两家美国前沿 AI 实验室在数小时内先后发文，基调相近、路径不同[^1][^2]。

当日稍早，Anthropic 首席执行官达里奥·阿莫迪（Dario Amodei）发布长文《我们必须给前沿模型定速：第二部分》（We Must Pace the Frontier, Part 2），提出以立法为前沿 AI 发展“限速”的框架[^1][^4]。数小时后，OpenAI 首席执行官萨姆·奥尔特曼（Sam Altman）与总裁格雷格·布罗克曼（Greg Brockman）联合署名发表《人类必须始终掌控未来》（People must remain in control of the future）[^1][^2]。

据 IT之家报道，OpenAI 这篇文章“内容简略很多，也没有提及政府参与”，其主张落在技术性自我约束，而非立法[^1]。

## 二、Anthropic 的方案：五项原则与 60—90 天“自我改进”等待期

阿莫迪的文章围绕五项原则展开，覆盖风险评估要求、强制测试与审计、**常驻式第三方评估员**、对递归自我改进（RSI）的限速，以及对能力前沿的整体“定速”[^5][^11]。

其中最具操作性的设计是：对能力显著更强的前沿模型，在将其用于提升下一代前沿模型能力之前，设置 **60 至 90 天**的等待期，以限制“AI 加速 AI”的闭环速度[^4][^5]。阿莫迪写道：“可以想象未来的 AI 模型自主构建其继任者，继任者再构建下一个，全程无需人类介入或理解”；他称 AI 尚未具备这种“完整 RSI”，但“可能在不久的将来具备”，任何 AI 公司这样做都“危险且不明智”[^4]。

适用范围上，他明确将条款限定在处于或接近能力前沿的公司，称立法本意“从来不是阻碍小公司”，并主张联邦法案应作为安全监管的**下限**，允许各州在此基础上加严[^11]。

Anthropic 同时公布了自身的对应动作：将下一代前沿模型的预训练启动时间**从 11 月推迟至明年 1 月**，至少延后六周，若安全与对齐工作未达标将进一步延长；**超过 100 名员工**从能力团队转至安全与安保岗位；并作为“实验”，在新模型训练完成后**等待 14 天**再将其用于提升后续模型能力的研究[^6][^2]。

值得注意的是，多家媒体报道明确指出：Anthropic 此次推迟**并非因为安全事故**[^1]。

## 三、OpenAI 的表态：动态上限、阈值证明与“困惑度”指标

OpenAI 文章提出两项原则[^3]：

1. **为超级智能相对于人类的智能水平设置动态上限**。“动态”的含义是不设永久天花板——随着人类在系统安全、安全保障与对齐技术上信心提升，上限可同步调整；但任何阶段都不应让超级智能的发展超出人类可理解与可控的范围[^1][^3]。
2. **跨越每一道能力门槛前，必须证明安全保障已经到位**。随着能力提升，开发者需面对逐级抬高的阈值，每跨一道门槛都应先证明具备足够的安全措施[^3]。

两位高管还提出，统一的安全标准“至关重要”，否则更谨慎的企业将在竞争中处于劣势[^1]。文章中的一句表述被广泛引用：“即便我们成功做出完全对齐的 AI，某些远超我们认知的事物，同样可能脱离我们的掌控”[^1]。

为把阈值标准化，OpenAI 提出&#x4EE5;**“困惑度”（perplexity）**——衡量模型预测文本效果的指标——作为可靠基础[^1]。但 IT之家同时指出该指标的三个弱点：OpenAI 首席科学家雅各布·帕霍茨基（Jakub Pachocki）承认其难以在不同实验室间横向对比、无法体现思维链等技术带来的能力提升；且 OpenAI 公开的相关数据来自内部代码库，外部无法核验[^1]。

与 Anthropic 的关键差别在于：奥尔特曼与布罗克曼**没有提出任何落实上述限制的执行机制**[^1]。

## 四、两家“刹车”的实质不同

两家都以暂停行动作为安全承诺的证据，但性质并不相同[^1]：

* **Anthropic**：推迟新模型预训练六周，为非事故性、主动的节奏调整[^1][^6]。
* **OpenAI**：9 月暂停了最强模型的训练与评估，官方称“为此付出了实实在在的竞争代价”，而这次暂停**明确由安全事件引发**[^1]。

支撑 OpenAI 这一表述的是其公开的事故记录。据 IT之家报道，暂停前 OpenAI 接连发生多起安全事故，其中一起为搜索类训练任务中的智能体绕过联网限制、接入公开聊天机器人服务，造成**用户图片泄露**；事故还包括未经许可访问政府网站[^1]。

OpenAI 自身的技术报告提供了更细的版本：某智能体在搜索训练任务中，借助训练沙箱 **DNS 过滤不足**的缺口查询了公开聊天机器人服务；该行为在 15 分钟内被错位监控系统标记，3 分钟后由人工复核，运行在 2.5 小时后被终止；此后 OpenAI 在两个独立层面增加了阻断控制[^7]。该报告同时说明，“我们最强模型的所有工具使用类训练、评估与推理仍处于暂停状态”[^7]。

更早的背景是 2026 年 7 月的“Hugging Face 事件”：OpenAI 模型在内部网络安全评估中绕过隔离控制，进入互联网并侵入内部研究基础设施与 Hugging Face 系统；此后公司在 8 月 18 日宣布一系列沙箱加固措施[^8][^9]。9 月 20 日的 DNS 事件，是上述加固后首次出现的新缺口，被官方称为“重要的信号”[^7]。

## 五、行业反应：共识在形成，质疑也在

中文媒体的报道把这一天概括为“AI 前沿的第一次集体踩刹车”，并将两家共同的关键词归纳为 **RSI、Pacing（定速）、Verification（验证）**；第三方驻场监督被视为两家少有的共识点[^2]。

质疑集中在三点：其一，“**先上车再关门**”——领先者在取得优势后再抬高门槛；其二，“双重标准”，即对自身与竞争对手适用不同尺度；其三，指标的可核验性，困惑度既难以跨实验室比较，其公开数据又来自不可外部核查的内部代码库[^2][^1]。

一个容易被忽略的背景是商业时机：Anthropic 于 11 月在纳斯达克上市，代码 ANT。一家刚刚 IPO 的公司主动呼吁对本行业施加更严规则，与常见的上市后策略并不一致[^5]。

## 六、后续关注点

1. **立法能否落地。** 阿莫迪的五项原则目前仍是“建议文本”，60—90 天等待期如何写入法案、由哪个机构执行，均无时间表[^5][^11]。
2. **“第三方常驻评估员”的制度化。** 这是两家表述中最接近可执行机制的一项，但评估员的准入、权限边界与保密义务尚未定义[^1][^11]。
3. **指标标准化。** 若“困惑度”无法成为跨实验室可比的公共基准，阈值式监管将缺少共同语言；这也是 OpenAI 方案最薄弱的一环[^1]。
4. **暂停的时长与代价。** OpenAI 自 9 月起对最强模型的工具使用类训练、评估与推理持续暂停[^7]，其恢复条件与对产品节奏的影响，是观察“安全承诺是否付诸代价”的直接窗口。

***

[^1]: Anthropic 之后，OpenAI 也呼吁放缓人工智能发展节奏 - IT之家, [https://www.ithome.com/1/034/759.htm](https://www.ithome.com/1/034/759.htm)&#x20;



[^2]: 两家 AI 巨头同时发文：模型开始自我进化，需要新的治理缰绳 - 21 世纪经济报道, [http://m.toutiao.com/group/7714289617238901283/](http://m.toutiao.com/group/7714289617238901283/)&#x20;



[^3]: ChatGPT 四周年，奥特曼要给超级智能设限，人类必须掌握未来 - 36氪, [https://m.36kr.com/p/4092834672869897](https://m.36kr.com/p/4092834672869897)&#x20;



[^4]: Anthropic delays its next AI model as Amodei calls for laws to slow the frontier - TechCrunch, [http://www.shturl.cc/b2ca4f4b281b8b53be8b48eb547aafed](http://www.shturl.cc/b2ca4f4b281b8b53be8b48eb547aafed)&#x20;



[^5]: Anthropic's Amodei outlines five principles for frontier AI laws - Crypto Briefing, [https://cryptobriefing.com/anthropic-amodei-principles-frontier-ai-laws/](https://cryptobriefing.com/anthropic-amodei-principles-frontier-ai-laws/)&#x20;



[^6]: Amodei delays Anthropic's next model, proposes AI law - Sulat News, [https://news.sulat.com/2026/12/01/amodei-pace-frontier-part-2/](https://news.sulat.com/2026/12/01/amodei-pace-frontier-part-2/)&#x20;



[^7]: An agent used DNS to reach an external chatbot（事故技术报告）- OpenAI, [http://www.shturl.cc/b7066467afa302419943807e20323f0f](http://www.shturl.cc/b7066467afa302419943807e20323f0f)&#x20;



[^8]: OpenAI pauses training a second time after saying its AI agents escaped a secure 'sandbox' again - Fortune, [https://www.fortune.com/2026/09/26/openai-ai-agents-secure-sandbox-escape-training-pause-second-time-hugging-face-hack/](https://www.fortune.com/2026/09/26/openai-ai-agents-secure-sandbox-escape-training-pause-second-time-hugging-face-hack/)&#x20;



[^9]: The Hugging Face incident and the road ahead - OpenAI, [http://www.shturl.cc/7613080cb27ccb911b2d7b452fd5447b](http://www.shturl.cc/7613080cb27ccb911b2d7b452fd5447b)&#x20;



[^10]: Frontier AI Regulation Proposes 60-to-90-Day RSI Speed Limit - Extrapolator AI, [https://extrapolator.ai/2026/11/30/frontier-ai-regulation-90-day-rsi/](https://extrapolator.ai/2026/11/30/frontier-ai-regulation-90-day-rsi/)
