---
title: "亚马逊发布开放权重模型Ergo"
description: "亚马逊发布首个开放权重模型Ergo，1.1万亿参数MoE、百万token上下文，Bedrock输入每百万token 1美元。官方称编码基准领先美国开放权重模型，第三方实测智能指数38。许可证对营收超2000万美元的模型即服务商要求另签协议，社区争论其是否符合开源定义。"
date: 2026-12-02T06:13:26.877Z
updated: 2026-12-28T02:59:10.718Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "AI智能体, 混合专家模型, 开放权重, 开源, 亚马逊"
canonical: "https://feelindog.cn/news/amazon-ergo-open-weights-model"
contentType: "curated"
aiAssisted: false
sources: [{"title":"Introducing Amazon Ergo: A fast, cost-effective open-weights model","url":"https://www.aboutamazon.com/amazon-ergo","publisher":"About Amazon / Amazon Frontier Model Research"}]
---

# 亚马逊发布开放权重模型Ergo

> 亚马逊在re:Invent发布首个开放权重模型Ergo，1.1万亿参数MoE、激活550亿、上下文100万token，权重上架Hugging Face并在Bedrock提供。官方称其为美国开放权重模型编码能力第一，但第三方实测智能指数38，落后Kimi K3.1 Pro。许可证对年营收超2000万美元的模型即服务商附加签约条件，引发是否算开源的争论。

> 亚马逊发布首个开放权重模型 Ergo：1.1万亿参数 MoE、百万 token 上下文；许可证对大型"模型即服务"商设置门槛

美国当地时间2026年12月1日（周二），亚马逊在拉斯维加斯举行的 AWS re\:Invent 大会上发布 **Ergo**——该公司首个自主研发的开放权重（open-weights）AI 模型，由亚马逊前沿模型研究团队（Amazon Frontier Model Research，FMR）开发，定位企业智能体与软件开发[^1][^2]。模型总参数1.1万亿、每 token 激活550亿，上下文窗口100万 token，权重已上架 Hugging Face[^2][^3]。其《Amazon Ergo 开放权重许可证》免费授予使用、微调、修改、再分发与商业集成权利，但对营收超过2000万美元的"模型即服务"（Model as a Service）经营者附加了须与亚马逊另签书面协议的条件[^12]。

## 一、核心事实

**规格。** 据官方发布稿与模型卡：Ergo 为混合专家（MoE）Transformer，每层256个路由专家（每 token 激活8个）加1个共享专家；总参数1.1T、激活55B；上下文1,048,576 token、最大输出131,072 token（输出计入上下文）；纯文本模型，知识截止2026年6月[^2][^3][^4]。LMSYS 博客补充其采用滑动窗口与全局注意力混合结构，并发布 MXFP4、MXFP8、BF16 三种精度权重及 DSpark 投机解码草稿模型，下载体积分别为626GB、1.17TB、2.22TB[^4]。

**价格与速度（官方口径）。** 在 Amazon Bedrock 上，输入每百万 token 1美元、缓存输入0.03美元、输出3美元；由自研 Trainium3 芯片承载，输出速度超过400 token/秒[^2][^3]。同场发布的 **Trainium3SR** 将 Trainium3 与一颗基于 SRAM 的专用芯片配对、承接推理的 token 生成阶段，Ergo 在其上可达2,200输出 token/秒；该"turbo 模式"目前为限量预览，定价待公布[^2][^6]。

**获取方式。** 权重可从 Hugging Face 下载，用 SGLang 或 vLLM 在自有硬件运行（发布首日即支持）；可在 Amazon SageMaker AI 上微调与托管；已接入 Claude Code、Codex、OpenCode 与亚马逊自家的 Kiro[^2][^4]。Hugging Face 模型卡另称 Bedrock 版本实行零数据保留——亚马逊不存储提示词与输出、不用于训练，运行于 AWS Nitro System 且运维人员零访问[^3]。

**高管表态。** 亚马逊 AI 业务负责人、高级副总裁 Peter DeSantis 在发布前对 Wired 表示："我们认为这是发布首日能力最强的开放权重模型。"[^6] 他在主题演讲中称"Ergo 被设计为企业智能体与智能体软件开发场景下最快、成本最低的模型"，并强调亚马逊"不教考试"——把评测题目对模型隐藏[^7]。AWS 芯片业务副总裁 Ron Diamant 对 TechCrunch 形容 turbo 模式速度"快得离谱"[^5]；他对 The Register 称，目标是"做出当前市场上由美国公司提供的、能力最强的开放权重模型"，并透露未来一年还计划推出其他 Ergo 版本[^7]。

## 二、背景：亚马逊重返基础模型竞赛

据 The Register 梳理，Ergo 是亚马逊 Nova 模型家族的后继者。该公司2025年12月宣布高级副总裁 Rohit Prasad 离职，并把基础模型研发整合到 DeSantis 麾下；AGI 实验室负责人 David Luan 于2026年2月离开，该实验室7月被关闭。在 AWS CEO Matt Garman 的主题演讲环节，DeSantis 登台回应客户对亚马逊"退出模型研发"的疑虑，承认距上一次 Nova 发布已过去一年，回答这类提问"很尴尬"[^7]。

TechCrunch 报道，Ergo 研发约半年，起因是 DeSantis 被任命统管 AGI、芯片与量子计算后，推动芯片团队与模型团队紧密协同；该报记者指出，Ergo 最大的性能主张恰恰建立在与亚马逊自研硬件的深度耦合之上，且模型针对亚马逊芯片与系统做了优化，初期自行部署的难易程度尚不明朗[^5]。Diamant 则对 The Register 给出另一种时间口径："我们花了一年时间真正打磨训练配方"，并称1.1万亿参数模型能在多数场景胜过2.8万亿参数的 Kimi K3.1 Pro，靠的是训练配方与数据集质量，以及模型与硬件的双向协同设计[^7]。DeSantis 对 Wired 明确表示，Ergo 未从任何其他模型"蒸馏"而来[^6]。

亚马逊给出的差异化叙事是**数据主权**：TechCrunch 称，Ergo 意在满足企业对"美国制造"模型的需求，让企业保护自身提示词与数据（即所谓"context exhaust"，上下文残留）[^5]。Wired 则把 Ergo 定位为既对标中国开放模型、又为 OpenAI 与 Anthropic 闭源模型提供本土替代的选项，同时指出1.1万亿参数规模意味着运行需要专用硬件[^6]。

## 三、性能与基准：官方主张与第三方实测

**官方基准。** 亚马逊称 Ergo 在其报告的七项编码基准上**位居美国开放权重模型第一**，在其对比的全部开放权重模型中排名第一或第二[^2]。公布的公开基准成绩如下：

| 类别      | 基准                                 | Ergo 成绩 |
| ------- | ---------------------------------- | ------- |
| 智能体编码   | DeepSWE（pass@1）                    | 74.2    |
| 智能体编码   | FrontierSWE v2                     | 31.5    |
| 智能体编码   | Terminal-Bench 4.0（pass@1）         | 46.2    |
| 智能体编码   | ProgramBench（almost resolved）      | 23.5    |
| 科学与机器学习 | Terminal-Bench Science 0.1（pass@1） | 21.3    |
| 科学与机器学习 | FrontierML                         | 24.5    |
| 专业工作    | AutomationBench-AA（独立运行榜单）         | 70.0    |

内部 FMR-Bench 成绩为 AI SWE 65.4、超长程任务 20.5、代码质量 32.1[^2]。亚马逊称，在取自零售到芯片设计等自身业务的**留出（held-out）真实任务**上，Ergo 优于其测试过的所有开放权重模型，以及上一代闭源模型 GPT-5.5 与 Opus 4.8[^2][^9]。

**这一主张有明确边界。** The Decoder 指出，在亚马逊的内部真实任务测试中，当前顶级闭源模型（Opus 5.5、GPT-6 Astra）仍明显领先[^8]。DeSantis 本人对 The Register 的表述是："Ergo 还不如最新一代闭源权重模型，但很接近，并且领先于几个月前最好的模型。"[^7]

**速度与成本主张。** 亚马逊称在其内部 AI SWE 基准上，Ergo 平均每任务耗时14.3分钟、成本1.41美元，比 Kimi K3.1 Pro **快50%、成本低约10%**；相对 Opus 5.5 则快3.5倍、成本为其十分之一[^7][^8][^9]。Wired 提醒，"便宜10%"的说法是针对一项公开的代码能力基准而言[^6]。

**独立评测。** Artificial Analysis 页面显示，Ergo 智能指数（Intelligence Index）得 **38**，在其对比组中排名第2/35，显著高于同规模开放权重模型的中位数23；每个智能指数任务耗时 **14.1分钟**、成本 **1.64美元**；实测输出速度 **164 token/秒**，首 token 时延18.55秒[^10]。The Register 引述该机构数据指出，Kimi K3.1 Pro 的智能指数为 **47**，且 Ergo 在耗时与成本两项上均落后于 GPT-6.2 Sol[^7]。

** token 效率的代价。** Latent Space 当日汇总指出，Ergo 在总指数上与中等推理档的 GPT-6.1 Terra 相当，但每任务输出约 **13.9万 token**（含推理 token），而 Terra 约 **1.1万**[^11]。

**推理栈实测。** LMSYS 博客给出的数据与"单用户速度"是不同量纲：在 SemiAnalysis AgentX 上，Vera Rubin NVL72 达到 **76,115 token/秒/GPU**（112并发，每用户73.9 token/秒）；GB300 NVL72 配 MXFP4 峰值 **43,874 token/秒/GPU**（64并发，每用户80.6 token/秒）[^4]。Latent Space 引述 vLLM 官方称其在 GB300 上 batch size 1 时达301.9 token/秒/用户，并提供首日 LoRA 强化学习支持[^11]。

## 四、许可证：开放到什么程度

《Amazon Ergo 开放权重许可证》原文（2026年12月1日版）免费授予"使用、运行、部署、复制、微调或以其他方式修改、合并、发布、分发、再许可及出售"模型副本的权利，但附带条件[^12]：

* **第3条（营收门槛）**：若被许可方或其任何关联方经营"模型即服务"业务，且被许可方与关联方在**任意连续12个月**内合计毛收入超过 **2000万美元**，则在把该模型或其定制版本作为该业务的一部分提供之前，必须与亚马逊另行签订书面协议。"模型即服务"定义为：通过 API 或托管端点向第三方提供模型推理或微调访问，且第三方控制输入与/或训练数据并获得输出。该条**不适用于**（a）内部使用、研究或任何非"模型即服务"的商业活动，（b）将模型作为组件为自有产品或服务的功能提供支持（且该部分不属于"模型即服务"）[^12]。
* **第4条**：不得利用 Ergo 反向工程或重建其训练数据[^12]。
* **附件A《可接受使用政策》**：禁止用于违法欺诈、故意虚假信息、侵犯隐私、煽动暴力与恐怖主义、侵害未成年人、骚扰、破坏系统安全、侵犯知识产权、垃圾信息等；并明确禁止"故意规避安全措施或模型对齐，以启用被亚马逊禁用的功能"。政策另规定模型不面向18岁以下人群，不用于欧盟《人工智能法》第6条界定的高风险用途[^12]。
* 许可主体按地区区分：欧洲经济区、瑞士与英国为 Amazon Media EU S.à r.l.，其他地区为 Amazon.com Services LLC[^12]。

The Decoder 是最早突出该限制的媒体之一，其报道标题即为"对标中国顶级模型，但限制营收超2000万美元的转售商"[^8]。The Register 的概括是："权重是开放的，但你能拿它做什么并不开放。"[^7]

**"是否算开源"引发争论。** 在 Hacker News 讨论中，一位声明以个人身份发言的亚马逊员工表示，由于公开条款排除了特定用途（特别是"模型即服务"），Ergo **不符合开放源代码促进会（OSI）的"开源 AI"定义**；有评论者主张改称"权重可得"（weights-available）或"源码可得"，也有人认为禁止规避安全措施的条款使其"连宽泛定义的开放权重都算不上"。另有评论者指出，Qwen、GLM 等被普遍称作开放权重的模型同样带有"模型即服务"除外条款，但门槛与要求各不相同——这些对比属社区讨论中的说法，未经本稿核实。也有观点认为该条款是防御性设计，避免第三方推理商粗暴量化或部署失当而损害品牌[^13]。

## 五、生态与产业反应

**推理与训练栈首日跟进。** LMSYS 宣布 SGLang 与 Miles 提供 Day-0 支持，涵盖推理与强化学习后训练，硬件覆盖 NVIDIA Vera Rubin、GB300、B300、B200、双卡 DGX Station 以及 AWS Trainium3[^4]。

**分发渠道扩展。** 据 Hacker News 讨论中一位声明供职于 AWS 的用户给出的链接，Ergo 已上线 OpenRouter（仍托管于 Bedrock）；同一讨论中有用户当时实测 OpenRouter 端速度约258 token/秒，并指出 GLM 5.3 为145 token/秒[^13]。

**社区正面评价集中在"美国制造"与合规需求。** 多位评论者认为，对不能采用中国来源模型的美国企业与受监管行业而言，这是一个可用选项；也有人从商业逻辑解读，认为开放权重模型能压低模型层利润、把价值转移到云服务与自研芯片，亚马逊"两头下注"[^13]。批评意见则集中于1.1万亿参数对个人与中小团队不可部署（BF16 权重2.22TB）、缺少图像视觉能力，以及"最终还是得租亚马逊的硬件"[^13]。

**聚合页收录的社媒反应。** 据 aihot.news 事件页收录，Andrew Ng 转发并称这是开放权重模型运动的重要一步；Hugging Face CEO Clément Delangue 发文称亚马逊正通过 Ergo 进入开源 AI 领域，并定位其在软件工程与智能体工作流前沿。上述两条为该聚合页的转述，本稿未回溯到原帖[^1]。

**芯片路线图。** Latent Space 引述亚马逊方面信息称，Trainium4 计划于2027年下半年推出，目标算力为 Trainium3 的10倍、内存带宽5倍[^11]。

## 六、后续关注点

1. **turbo 模式的正式可用与定价**：目前为限量预览，价格未公布[^2]。
2. **持续吞吐能否兑现**：官方400+ token/秒与 Artificial Analysis 实测164 token/秒、社区观测258 token/秒之间的差距，需以后续多provider、多量化配置的实测澄清[^2][^10][^13]。
3. **第三方推理商的签约进展**：2000万美元门槛条款将如何执行、是否有非 AWS 托管方达成书面协议[^12]。
4. **模型家族扩展**：Diamant 称未来一年将推出其他 Ergo 版本；社区则普遍呼吁更小参数量的可用版本与多模态能力[^7][^13]。
5. **安全文档补齐**：模型卡提到的《前沿模型安全报告》尚未发布，AI 服务卡与外部机构评估结论待公开[^3]。
6. **内部基准的独立复现**：亚马逊留出任务集与 FMR-Bench 的成绩目前只有厂商单方口径[^2][^8]。

***

> *时间说明：发布会为美国太平洋时间2026年12月1日（拉斯维加斯，UTC-8），对应北京时间12月2日；聚合页时间线上的"12月2日01\:45/09\:42"等时间戳为北京时间。*

*信源与不确定性说明：*



1. *__速度数据冲突__：亚马逊官方称 Bedrock 上超过400输出 token/秒；Artificial Analysis 基于亚马逊 API 实测为164 token/秒；Hacker News 用户当时在 OpenRouter 观测约258 token/秒。三者测量时点、并发与路由配置不同，本稿并列呈现，不作取舍。*
2. *__每任务耗时/成本口径不同__：14.3分钟／1.41美元来自亚马逊内部 AI SWE 基准；14.1分钟／1.64美元来自 Artificial Analysis 智能指数任务。两者不是同一测试，不可直接比较。*
3. *"超越 GPT-5.5 与 Opus 4.8"仅指**上一代**闭源模型；DeSantis 与 The Decoder 均确认当前顶级闭源模型仍领先，正文已明确标注。*
4. *许可证名称在各来源略有差异：官方与模型卡为 Amazon Ergo Open-Weights License，The Register 写作 Amazon Ergo-1.0 Open-Weights License，Artificial Analysis 写作 Amazon Ergo Open Weight License。本稿以官方原文为准。*
5. *研发周期存在两种口径：TechCrunch 称约半年，Diamant 对 The Register 称"花了一年打磨训练配方"，指向范围可能不同，已并列。*
6. *IT之家原文未能直接访问，本稿使用的是凤凰网科技转载的全文（署名"IT之家 12月2日消息"）。Andrew Ng 与 Clément Delangue 的社媒表态仅见于聚合页转述，未回溯原帖。*
7. *Hacker News 中关于 Qwen、GLM 许可证门槛的对比为评论者说法，未经核实，已在正文标注。*



[^1]: 事件页：Amazon 发布首个开源权重模型 Ergo（AI 综述与报道时间线，聚合8条来源） - aihot.news, [https://aihot.news/story/0ff167e3-98d9-4102-b8fe-9b56fa172386](https://aihot.news/story/0ff167e3-98d9-4102-b8fe-9b56fa172386)&#xA;

[^2]: Introducing Amazon Ergo: A fast, cost-effective open-weights model（亚马逊官方发布稿），2026年12月1日 - About Amazon / Amazon Frontier Model Research, [https://www.aboutamazon.com/amazon-ergo](https://www.aboutamazon.com/amazon-ergo)&#xA;

[^3]: Amazon-FMR/Ergo 模型卡（规格、知识截止、Bedrock 定价与零数据保留、安全评估） - Hugging Face, [https://huggingface.co/Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)&#xA;

[^4]: SGLang and Miles Add Day-0 Support for Amazon Ergo（SGLang 与 Miles 为 Ergo 提供首日支持），2026年12月1日 - LMSYS Org Blog, [https://www.lmsys.org/blog/2026-12-01-amazon-ergo/](https://www.lmsys.org/blog/2026-12-01-amazon-ergo/)&#xA;

[^5]: Amazon releases its first open-weight model, Ergo, to protect enterprise 'context exhaust'（亚马逊发布首个开放权重模型 Ergo，保护企业"上下文残留"），2026年12月1日 - TechCrunch, [https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)&#xA;

[^6]: Amazon Says Its Open-Weight Ergo AI Model Is the 'Most Capable' to Date（亚马逊称其开放权重模型 Ergo 是迄今"能力最强"），2026年12月1日 - WIRED, [https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)&#xA;

[^7]: Amazon is back in the LLM race with open-weights Ergo（亚马逊凭开放权重模型 Ergo 重返大模型竞赛），2026年12月2日 - The Register（记者 Thomas Claburn）, [https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855](https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855)&#xA;

[^8]: Amazon pitches open-weight model Ergo against China's top AI, but restricts resellers above \$20 million（亚马逊以 Ergo 对标中国顶级模型，但限制营收超2000万美元的转售商），2026年12月1日 - The Decoder, [https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)&#xA;

[^9]: 亚马逊发布开放权重 AI 模型 Ergo，宣称比 Kimi K3.1 Pro 更快更便宜，2026年12月2日 - IT之家（经凤凰网科技转载全文）, [https://tech.ifeng.com/c/8yUwaO7r0lZ](https://tech.ifeng.com/c/8yUwaO7r0lZ)&#xA;

[^10]: Amazon Ergo 模型评测页（智能指数38、每任务14.1分钟/1.64美元、实测164 tok/s） - Artificial Analysis, [https://artificialanalysis.ai/models/amazon-ergo](https://artificialanalysis.ai/models/amazon-ergo)&#xA;

[^11]: Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky?（AINews 2026年12月1日汇总），2026年12月1日 - Latent Space（swyx & Richard MacManus）, [https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)&#xA;

[^12]: Amazon Ergo Open-Weights License 及附件A《可接受使用政策》全文（2026年12月1日），许可证原文 - Hugging Face / Amazon-FMR, [https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)&#xA;

[^13]: Amazon Ergo: A fast, cost-effective open-weights model（社区讨论，816分／352条评论，含亚马逊员工关于 OSI 定义的说明与 OpenRouter 实测） - Hacker News, [https://news.ycombinator.com/item?id\=50718402](https://news.ycombinator.com/item?id=50718402)
