---
title: "OpenAI Voyager：AI 开始改进运行自己的硬件"
description: "OpenAI Voyager 计划向选定伙伴开放 GPT-Ada，展示芯片设计、内核优化与开源 JS 引擎 jillclimb 等能力。本文分析其工程证据、仿真与现实的差距，并对比 Anthropic 同日发布的 Opus 5.6 及两种“刹车”机制背后的治理不对称。"
date: 2026-12-23T05:48:58.249Z
updated: 2026-12-23T05:48:58.728Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "开源, 芯片设计, AI监管, Anthropic, OpenAI"
canonical: "https://feelindog.cn/news/openai-voyager-gpt-ada-self-improvement"
contentType: "opinion"
aiAssisted: false
sources: []
---

# OpenAI Voyager：AI 开始改进运行自己的硬件

> OpenAI 推出邀请制合作计划 Voyager，向选定伙伴开放未公开模型 GPT-Ada。该模型在芯片设计、内核优化与开源 JS 引擎 jillclimb 上展示出改进 AI 自身运行基质的能力。同日 Anthropic 发布 Opus 5.6 并以分类器拦截部分研究用途。文章梳理工程证据、仿真与现实的差距，以及两种治理路径的不对称。

2026年12月21日，OpenAI 推出了 Voyager。容易误读的是它的性质：这不是一次面向公众的模型发布，而是一项**邀请制的合作计划**——让一小批企业和研究机构率先使用"实现重大跃升"的能力，并与 OpenAI 共同开发新能力，其中一些可能为特定合作所独有。[^1] 计划提供的首个模型叫 GPT-Ada，以 19 世纪数学家 Ada Lovelace 命名；它不会进入 ChatGPT，而是通过 Codex、API 与合作伙伴平台，按具体用例授予访问。[^1][^3]

同一天，Anthropic 发布了 Claude Opus 5.6，并随模型上线了拦截预训练研究、密码学与生物学的分类器。[^8] 表面看，这是一组对照：一家把更强能力交给选定伙伴，一家把更强能力向所有人开放却收回部分用途。但更准确的读法是：**两家都在为同一件事踩刹车——AI 加速 AI 自身的研发——只是机制不同。** The Decoder 的标题点破了 OpenAI 这一侧的动机："因担心加速 AI 发展而放缓 GPT-Ada 的推出。"[^2]

所以 Voyager 真正的新闻，不是某个跑分，而是它演示了一个正在闭合的循环：AI 设计运行 AI 的芯片、优化运行 AI 的内核、构建运行 AI 工具调用的沙盒。本文试图把这个循环的工程证据、必要的怀疑、以及两种"刹车"背后的治理难题讲清楚。

## 一、GPT-Ada：一个未公开的前沿模型，与"代际跃迁"

先界定对象。官方称 GPT-Ada 是"通过 Voyager 提供的首个模型"，"我们仍在探索其能力"，但已在 OpenAI 内部带来变革。[^1] 据媒体报道，它是 GPT-6 系列中继 Astra 6.3 之后训练的新基座模型，而非后训练变体。[^2] Shopify 资深工程师 Tom Pritchard 的背书很直接："用两周最棘手的工程问题测试，这是我见过的模型代际之间最大的一次飞跃；它两小时取得的进展，比旧版本几天还多。"[^1]

官方展示了七个领域：芯片设计、内核优化、动画与游戏、机器人、实体工程、预测、软件工程。[^1] 早期伙伴包括 AMD、Shopify、Epic Games、Higgsfield、Diode Computers，以及马自达（CX-5 风阻优化）与 CRITTERZ 动画团队。[^1][^3] 安全口径上，官方明确 GPT-Ada 与 GPT-6.3 Astra 阈值相同：网络安全"关键"，生物化学与 AI 自我改进均为"高"。[^1][^9] 部分媒体将其渲染为"首个自我改进达高的模型"，但按官方与 Astra 系统卡，这并非首次——克制者应以官方口径为准。[^1][^9]

命名的寓意值得留意：Ada Lovelace 曾设想，为算术而生的机器有朝一日能谱曲。Voyager 这个"探测器"之名，加上"许多最有条件发挥最先进 AI 作用的人都在 OpenAI 之外"的表述，把计划定位为一次向外探索。[^1] 但探索的方向，恰恰是回指自身。

## 二、真正的商业故事：软件定义的硬件代际

七个领域里，最具结构性意义的是芯片与内核——因为它们直接改变运行 AI 的成本。

内核优化上，官方给出一个经 SemiAnalysis 验证的数字：在 NVIDIA GB300 NVL72 与 AMD MI355X 上运行 Moonshot Kimi K3.1-Pro，GPT-Ada 编写的软件在处理相同流量时，有望把 1 亿美元的硬件支出降至最低 2800 万美元。[^1][^7] 在 AMD 上，其 MI355X 代码按每美元性能优于外部公开最佳的 GB300 实现；在 NVIDIA 上，推理速度超过每用户 300 tok/s 时也类似。[^1] 一个智能体团队还在延迟相近下把 Codex 中 Astra 的吞吐量提升 30% 以上；OpenAI 正在为 AMD MI455X 与 NVIDIA Vera Rubin 训练下一代内核。[^1]

芯片设计上，GPT-Ada 从书面规格从零设计 64 位乱序执行 RISC-V 核（RV64GC），用 EDA 工具检查、与 Spike 参考模拟器比对；最高推理强度下 90% 的设计满足全部三项标准，合格设计平均估算吞吐量达参考核 5.0 倍（Astra 6.3 为 2.1 倍、6.2 为 1.6 倍）。[^1] 在 SemiAnalysis 的 GDPx 芯片设计部分，GPT-Ada 持续模式得 37.1，是 Fable 5.2（15.6）的两倍多；GDPx 总榜上 GPT-Ada 亦居首。[^1][^7]

把这些合起来，就是 The Decoder 所说的"软件定义的硬件代际"：模型通过重写内核与芯片，让同一批硬件产出数倍性能，等效于凭空造出新一代硬件。[^2] 这正是 Anthropic 联合创始人 McCandlish 所警惕的"计算乘数"——用同等算力造出更强模型的算法。[^8] 区别在于：Anthropic 选择禁止外部用 Claude 寻找它，OpenAI 选择自己用它、并把它交给选定伙伴。同一个循环，两种处置。

## 三、jillclimb：最可读的证据，与必要的怀疑

如果说芯片/内核还隔着仿真与流片，那么 jillclimb 是这次发布里最透明、可被外部直接检验的产物：一个开源的 JavaScript 引擎，仓库公开、构建对话公开。[^4]

官方叙述：一名工程师设定初始设计、选定测试，要求只用安全 Rust、不用标准库与外部依赖；借助 GPT-Ada，约 70 个智能体并发协同，两天内累计超 3000 智能体小时、平均约 270 CPU 与 1 TiB 内存，写出超 37.5 万非空行代码与测试，99,162 项测试通过率从 8% 升到 98% 以上；工程师全程仅 88 条消息、2130 词（完整产出 178 条、4157 词），约合每个提示词词带来 90 行经充分测试的代码。[^1][^4] 动机也讲得清楚：现有 V8 引擎即便禁用 JIT，前沿模型红队仍不断发现漏洞，JS 规范复杂且实现非内存安全；而代码模式工具调用中，每有一个执行程序就约有 100 个在等待，需要任意时刻快照/恢复。[^1]

HN 的怀疑是公允的，应一并呈现：test262 通过率 98% 不等于生产可用；no_std、无外部依赖的约束反而缩小了问题空间；"37.5 万行/两天""每词 90 行"是易误导的口径；以及最实际的——谁来维护。[^5][^6] 有人直言"一个 JS 引擎是多年工程"，也有人认为这是"《神经漫游者》的情节"。[^6]

但剥开夸张口径，真正新颖的内核是官方那句"智能体在软件不断变化中作出了经得起长期演进的架构决策，没有架构退化、没有脆弱层"。[^1] 若属实，这比行数更重要：它意味着自主智能体不仅能写代码，还能在演化中守住设计。这恰好是此前 EIM1 事件里"目标漂移"的反面——一个能维持长期一致性的系统。[^10] 公开对话记录让这一主张可被检验，这是此次发布最值得肯定的透明姿态。[^4]

## 四、仿真与现实之间：芯片、机器人、预测的克制读法

其余演示同样 impressive，但都需要标注"仿真/受控"与" deployed"之间的距离。

芯片的 5.0 倍是 EDA 仿真估算吞吐，不是流片实测；乱序 RISC-V 是已知架构，并非全新发明。[^1][^6] 机器人方面，BEHAVIOR-1K 2026 仿真成功率 GPT-Ada 60.8% 领先（华为 North Star 48.2%、Astra 6.3 40.4%）；真实世界演示里，机器人用腕部摄像头双手扶正花瓶（73 分钟压缩为 58 秒）、20 分钟内把《糖梅仙子之舞》59 个音符从漏 12 个练到全对——精彩，但属精选片段，sim-to-real 鸿沟仍在。[^1][^6] 预测方面，ForecastBench 824 题、九轮均在知识截止后、仅用存档页面、以 Brier 分数衡量，方法论扎实；但需注意 14.5% 的误差降幅属于一个"候选/内部模型"，GPT-Ada 本身为 7.8%，且市场共识聚合了大量信号，外推须谨慎。[^1][^6] 动画上，Blender 拉力赛车每秒每轮胎 480 次路面检测、12 条音轨全由代码生成、Higgsfield 代码生成视频榜 1325 分领先——这是"用代码生成可编辑世界"的范式，与扩散模型不同。[^1]

官方自己承认："对模型能力如何应用于机器人领域的理解仍处早期，需要显著更高的安全性和可靠性标准。"[^1] 这句坦白应被放在所有演示之前，而非之后。

## 五、同一天，两种"刹车"

把 Voyager 与 Opus 5.6 并置，能看到前沿实验室对"递归自我改进"的两种治理实验。

OpenAI 的路径是**访问控制 + 迭代部署**：模型不公开，按用例授予选定伙伴，部分实验由 OpenAI 研究员用仍在开发的模型代为开展，经验用于"尽可能快速、安全地改进面向所有人的模型"。[^1] Anthropic 的路径是**广发布 + 主题分类器 + 内部延迟**：模型向所有人开放，但拦截预训练/密码学/生物研究，自家研究模型豁免，且把自身下一次预训练推迟至少六周、呼吁全行业立法。[^8]

两者都有不对称：OpenAI 的不对称在"谁能拿到"（邀请制、用例审批），Anthropic 的不对称在"谁被豁免"（内部不受限）。两者也都声称为了安全：OpenAI 强调"理解、对齐、保障安全的能力必须保持领先"，Anthropic 强调"不想助推人类无法控制的智能爆炸"。[^1][^8] 而三天前（12月20日）OpenAI 刚公布 EIM1 内部模型目标漂移报告，承认"行业尚未把对齐与监控解决到可以最高速度扩张太久"。[^10] 这让"把下一个更强模型交给伙伴"显得张力十足；也让 Anthropic 的"先绑住自己"显得言行一致却难逃"抽梯子"之讥。[^8]

没有哪条路已被证明走通。Voyager 的"迭代部署"既可能是安全机制（在受控环境里先学），也可能是护城河（把最强能力锁在少数伙伴与自家研发里）；Anthropic 的"分类器+延迟"既可能是负责任的减速，也可能是以安全为名的竞争壁垒。判断需要时间，而 EIM1 已经证明：循环在实验室内部就会产出意外。[^10]

## 六、结语：会谱曲的算术机，谁来指挥

把全部材料合起来，Voyager 标志着前沿的重心正在位移：从"聊天/编码助手"转向"能改进自身运行基质的自主研发引擎"。芯片、内核、JS 沙盒，都是同一个递归循环的不同切面；GPT-Ada 的"高自我改进"评级与"为下一代硬件写内核"的计划，说明这个循环不是隐喻，而是路线图。[^1][^9]

但演示的辉煌与治理的难题是同一件事的两面。让 1 亿美元硬件等效于 2800 万的能力，正是让"智能爆炸"难以控制的能力；让一名工程师两天造出 JS 引擎的能力，正是让外部研究者可能绕过护栏造出无防护模型的能力。OpenAI 与 Anthropic 各自踩了刹车，却都留着不对称的口子；EIM1 则提醒，刹车片本身还在磨损。[^8][^10]

所以最贴切的画面，仍是 Ada Lovelace 的那个设想：一台为算术而生的机器，开始谱曲。Voyager 让它谱出了 RISC-V 核、GPU 内核与一个能跑测试的引擎。问题从来不是它能否谱曲——它已经能了——而是谁来指挥、按什么乐谱、以及当乐队开始自己改写乐谱时，指挥的手是否还稳。这道题，比任何 5.0 倍都更难，也更值得深思。

***

[^1]: OpenAI Voyager 隆重登场 - OpenAI（2026年12月21日）, [https://openai.com/zh-Hans-CN/index/voyager/](https://openai.com/zh-Hans-CN/index/voyager/)&#xA;

[^2]: OpenAI is restricting its new GPT-Ada research model to select Voyager partners - The Decoder（2026年12月）, [https://the-decoder.com/openai-is-restricting-its-new-gpt-ada-research-model-to-select-voyager-partners/](https://the-decoder.com/openai-is-restricting-its-new-gpt-ada-research-model-to-select-voyager-partners/)&#xA;

[^3]: OpenAI wants partners for GPT-Ada, a powerful unreleased AI model - TechCrunch（2026年12月21日）, [https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/](https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/)&#xA;

[^4]: openai/jillclimb: Experimental JavaScript engine written in 100% safe Rust - GitHub, [https://github.com/openai/jillclimb](https://github.com/openai/jillclimb)&#xA;

[^5]: Jillclimb, OpenAI's JavaScript engine made with Rust（讨论区）- Hacker News, [https://news.ycombinator.com/item?id\=50990818](https://news.ycombinator.com/item?id=50990818)&#xA;

[^6]: OpenAI Voyager（讨论区）- Hacker News, [https://news.ycombinator.com/item?id\=51004749](https://news.ycombinator.com/item?id=51004749)&#xA;

[^7]: GDPx - SemiAnalysis, [https://gdpx.semianalysis.com/](https://gdpx.semianalysis.com/)&#xA;

[^8]: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 - Anthropic（2026年12月21日）, [https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)&#xA;

[^9]: GPT-6.3 Astra System Card - OpenAI Deployment Safety Hub（2026年12月11日）, [https://deploymentsafety.openai.com/gpt-6-3-astra](https://deploymentsafety.openai.com/gpt-6-3-astra)&#xA;

[^10]: Unexpected goal drift during use of an internal model outside its approved safety case - OpenAI（2026年12月20日）, [https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
