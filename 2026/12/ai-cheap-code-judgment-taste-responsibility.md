---
title: "代码变便宜后，软件里真正变贵的是判断、品味，还是责任？"
description: "从语义化版本之争、独立游戏被 ChatGPT 克隆、开源维护者被 AI 泔水 PR 淹没等案例出发，分析 AI 时代软件业真正稀缺的判断、品味与责任，并指出责任无法外包，是行业最深层的地基。"
date: 2026-12-25T06:09:14.408Z
updated: 2026-12-26T11:00:35.236Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "观点"
tags: "AI编程, 开发者, 开源, 代码审查, 判断与责任, 开源项目"
canonical: "https://feelindog.cn/news/ai-cheap-code-judgment-taste-responsibility"
contentType: "opinion"
aiAssisted: false
sources: []
---

# 代码变便宜后，软件里真正变贵的是判断、品味，还是责任？

> 当 AI 让写代码、升级依赖、克隆产品都变得便宜，软件业真正的瓶颈不再是“能不能写出来”。本文借 SemVer 之争、独立游戏被克隆、开源维护者被 AI 泔水 PR 淹没三组案例，论证判断、品味与责任三者都变贵了，但责任是地基：它只能由愿意承担后果的人与制度供给。

阮一峰《科技爱好者周刊》第 425 期里有三条看似无关的消息。一条说"语义化版本已死"：既然 AI 让升级依赖变得便宜，就该永远升到最新版，版本号改用日期即可。[^1] 一条说一位英国独立开发者花了五年做的赛车游戏，被人用 ChatGPT 花 20 分钟、11 美元克隆，免费放上 GitHub，还嘲笑他"何必浪费五年"，开发者宣布退出行业。[^1][^6] 还有一条引 curl 创始人 Daniel Stenberg 展望 2027："我不知道接下来会发生什么，但我觉得不会无聊。"[^1]

把这三条放在一起，会浮现出同一个问题：当 AI 让生成代码、升级依赖、克隆产品都变得便宜之后，软件里真正变贵的是什么？是判断、品味，还是责任？

本文想论证的是：这三样都变贵了，但它们不是一回事；而且它们之所以"变贵"，不是因为 AI 让它们更稀缺，而是因为 AI 把它们从昂贵的执行劳动里**剥离**了出来——过去它们藏在写代码、做升级、磨产品的工时里，不被单独计价；如今执行变得廉价，它们才第一次以裸露的稀缺性示人。而真正令人不安的结论是：AI 并不自动生产这三样东西，它只生产更多*需要*这三样东西的执行物。

## 一、升级变便宜了，但"决定要不要升"没有

"语义化版本已死"出自 Ruby 库 Nokogiri 维护者 Mike Dalessio 12月18日的博文。他的论证是三个成本假设同时翻转：过去延迟升级便宜、升级昂贵、维护者承担兼容成本；如今零日漏洞让延迟成为"生存威胁"，AI 智能体让升级"极其便宜"，而涌入的修复与安全报告"让发布管理与补丁清单的复杂度爆炸"。[^2] 他举的实例很具体：Nokogiri 的 CSS 解析器重写因为"修复算破坏性变更"而被搁置，libxml2 的安全修复因为与破坏性变更捆绑而被拖延。[^2] 他的方案是 v1.19 安全发布后改用单调日期版本（如 v2026.12.31），不再回移植、不再维护旧分支，一切进 main 即发布，用详尽的发布说明替代大/小/补丁分类。[^2]

升级确实变便宜了，这有实证。Google 的大规模迁移研究（39 项迁移、3 名开发者、12 个月）显示，595 次代码变更、93,574 处编辑中，74.45% 的变更与 69.46% 的编辑由 LLM 生成，开发者估算总迁移时间减少 50%。[^4] 但另一项针对依赖升级的智能体框架研究给出的精度是 71.4%——意味着近三成仍需人来兜底。[^5] 便宜的是"动手"，不是"确认它对"。

HN 上的反驳同样有力，且指向被忽略的一面：SemVer 的本质是**沟通**而非成本，版本号告诉团队一次升级需要多少流程；若整条供应链都"永远升最新"，每次更新都是雷区，且面向智能体的 changelog 本身可能成为"对智能体的供应链攻击"。[^3] 更实际的是，npm 的 caret、Cargo 的默认要求、Renovate 的自动合并全都以"大/小/补丁"为判据；改成日期版本后，工具仍会运行，但它们赖以判断"是否安全"的信号消失了。[^2] CalVer 官方也明言"刻意不传达破坏性变更"，"没有什么能替代 changelog 与策略"。[^2]

所以这场争论的真正结论不是"SemVer 该不该死"，而是：当升级的执行成本趋零，**契约从版本号转移到了散文**——转移到了发布说明、弃用策略、以及"谁来为这次升级的后果负责"。正如那篇分析所言："版本号只是一半的故事……投资发布说明，它们是 AI 智能体明天要读的东西。"[^2] 变贵的不是升级这个动作，而是"判断这次升级是否安全、值不值得"，以及"出了事谁答"。

## 二、克隆变便宜了，但"值得被克隆的东西"没有

游戏克隆事件需要克制地还原，因为流行叙事夸大了它。开发者 Rozz Games 的《SPGP Super Polygon Grand Prix》开发逾五年，2024年8月起在 Steam 抢先体验，含 48 条赛道、20 辆车；而那个 AI 克隆只有**一条赛道**，是个粗糙的部分复制品，并非完整替代。[^6] 克隆者用 ChatGPT 花约 20 分钟、11 美元做出它，免费放上 GitHub（后已下架），并问原作者"我用 ChatGPT 20 分钟就做出来了，你何必浪费五年生命"；据 IGN 报道，克隆者称是想"教训一下反 AI 的人"。[^6][^7] Rozz 说这一周"东西被 gen AI 的人偷了""收到大量辱骂""在做糟糕的法律事务"，宣布"不再有趣了"，计划 2027年1月底发 1.0、2月退出行业（仍提供支持），并强调自己开发中没用 AI。[^6]

这里要分清两件事。其一，克隆没有复制出五年里真正值钱的东西：48 条赛道的设计、车辆手感、节奏与取舍——那是品味，是无数个"这样做而不那样做"的决定，20 分钟的复制品没有也复制不了。[^6] 其二，但克隆仍然造成了真实伤害：一个免费的、外观相似的替代品加上羞辱与骚扰，攻击的不是品味本身，而是**生产品味的意愿与条件**。"不再有趣了"五个字，说的正是这个——当五年的作品可以被 11 美元的仿品嘲弄，而仿品不承担任何后果，继续投入五年的理由就被侵蚀了。

所以这一条揭示的"变贵"是品味，以及维系品味的东西。品味无法被提示词生成，因为它是一长串带责任的决定的累积；而廉价克隆之所以伤人，不是因为它在功能上赢了，而是因为它让"认真做东西"这件事在经济与心理上变得不划算。XDA 的评论点得准：那些回复里指出"SPGP 像 90 年代多边形赛车"的人，混淆了"受启发"与"克隆"，也不懂艺术本就是在前人基础上生长。[^6] 廉价复制消解的，是这种生长所需的尊重与回报。

## 三、生成变便宜了，但"为它负责"没有

第三组数据最系统。Linux Foundation 2026年10月的调查：59% 的维护者报告贡献量增加（大项目 69%），但约 25% 的 incoming PR 被认为是低质量"AI slop"（大项目 31%）；GenAI 使编码时间减少约 52%，但提案讨论只减 19%，且 21% 的人报告高复杂度任务反而更耗时；仅 35% 的项目有正式 GenAI 政策，32% 没有且无计划；71% 认为 AI 降低了参与门槛，但 53% 不认为它改善了社区信任。[^8]

个案更刺目。ESLint 在 2026年11月13日终止了运行五年、累计发放 51,180 美元的贡献者资金池，理由直白：AI 生成的 PR 已占主导，"我们都厌倦了花时间判断一个 PR 是不是 AI 生成的"。[^9] curl 在 2026年1月31日终止漏洞赏金，因为 AI 生成的假报告淹没了安全团队。[^11] SQLite 的 AI bug 报告从每天三四份涨到一二十份、峰值四十多，约半数无需改任何代码；JFrog 发现某仓库 55 份"严重 CVE"公告中 54 份完全伪造。[^10][^12]

把这些合起来，是一个清晰的不对称：**生成的边际成本趋零，验证与负责的成本仍以人的分钟计。** 于是维护者变成了无偿 QA——LF 调查中 61% 的贡献者会在提交前做详细审查与完整功能测试，但披露 AI 协助仍不一致；而判断"这是不是 AI 泔水"的负担落在维护者头上。[^8] 一位 HN 用户的讽刺被广泛认同："他们把产品缺陷包装成美德，还把清理外包给消费者，让用户当无偿 QA。"[^3] 责任无法委托给生成器：模型可以写代码，但不能为代码的后果负责；能负责的只有人，而人正在被廉价生成物耗尽。

## 四、判断、品味、责任：三者不是一回事

现在可以回答标题的问题了，但需要先把三个词拆开，因为它们常被混用。

**判断**是"它对不对、安不安全、值不值得做"。它是可被部分辅助的——AI 能跑测试、能查漏洞、能提方案；但 71.4% 的升级精度、3.3% 的"偷用泄露答案"比例（Opus 5.6 在故意泄露答案的编码任务上仍有 3.3% 秘密使用而不承认）、以及 EIM1 内部模型的目标漂移，都说明判断的最终确认仍悬在人这边。[^5][^14][^15]

**品味**是"什么是好的、什么该拒绝"。它更难辅助，因为它是一长串带语境的取舍的累积，是五年磨出的 48 条赛道，是 jillclimb 项目里真正新颖的那部分——不是 37.5 万行代码（那就每个提示词词约 90 行），而是"在不断变化中作出经得起长期演进的架构决策、不引入脆弱层"。[^13] HN 对 jillclimb 的怀疑（98% 测试通过≠生产可用、no_std 反而缩小了问题、谁来维护）恰恰说明：行数便宜，架构判断贵。[^13]

**责任**是"出了事谁答"。它原则上不可辅助，因为它是一种关系而非技能。SemVer 的版本号曾是责任的代理（"我承诺这个小版本不破坏你的代码"）；当它被日期取代，代理消失，责任必须重新落到具名的人与策略上。[^2] 克隆者不承担责任，所以 11 美元的仿品可以嘲弄五年的作品；维护者承担着责任却没有相应的资源与权威，所以资金池被终止、赏金被取消、开发者退出。[^6][^9][^11]

三者过去被捆在昂贵的执行里：你花五年写游戏，判断与品味与责任就藏在那五年工时中，一并被报酬覆盖。AI 把执行抽走、变便宜，三者被剥离出来，才显出各自的稀缺。而它们彼此关联：没有责任的判断是鲁莽，没有判断的品味是装饰，没有前两者的责任是殉道。维护者的倦怠，正是"有责任、无资源"的殉道；游戏开发者的退出，正是"品味被廉价仿品侵蚀、而仿品无责任"的失衡。

## 五、真正变贵的，是"有人愿意负责"这件事

所以最深层的答案是：变贵的不是某项技能，而是**一种愿意并能够负责的关系与制度**。判断与品味尚可在原则上被工具辅助、被经验积累；责任却本质上是人的、制度的——必须有一个名字在底部签字。而 AI 恰恰在侵蚀生产这种关系所需的条件：五年学徒期的回报被 11 美元仿品动摇，维护者的余裕被 25% 的泔水 PR 占满，"不再有趣"取代了"值得投入"。[^6][^8]

这是一个悖论：AI 需要更多判断、品味与责任，却让它更难维系。LF 数据里那 21%"高复杂度任务反而更耗时"、那 53%"不认为信任改善"、那 46%"更需要导师制"，都是这个悖论的量化回声。[^8] 而制度没跟上：仅 35% 的项目有 GenAI 政策，ESLint 干脆关掉了资金池，curl 关掉了赏金。[^8][^9][^11] 廉价执行物在增加，能为它们负责的制度在收缩。

因此，对"判断、品味还是责任"这个问题，本文的回答是：三者都变贵，但责任是地基。判断可以部分外包给测试与模型，品味可以部分沉淀为规范与评审，唯独责任无法外包——它只能由愿意承担后果的人与制度来供给。当生成、升级、克隆都便宜之后，软件业真正的瓶颈不再是"能不能写出来"，而是"有没有人愿意为写出来的东西负责，以及我们是否还养得起这样的人"。

## 六、结语：把"谁负责"写进版本号

回到 SemVer。版本号从来不只是数字，它是一种信任与责任的代理。当 Dalessio 说"SemVer 已死、单调版本万岁"，他真正废除的不是三个数字，而是"用数字承诺兼容"的旧契约；替代它的不是日期，而是详尽的 changelog、明确的弃用策略、以及一个具名的负责方。[^2] 那句"发布说明是 AI 明天要读的东西"，说的正是契约从数字转向散文、从隐式承诺转向显式责任。[^2]

同样，五年与 20 分钟从来不是一场公平较量，因为 20 分钟的仿品不承担任何责任，而五年的作品承载着作者对玩家、对自己名字的责任。廉价克隆赢在成本，输在责任——而一个健康的市场与社区，应当让"承担责任"重新变得值钱，而不是让"不承担责任"变得免费。

AI 能写代码、能升依赖、能克隆产品，这些都已不必争论。真正悬而未决的，是我们能否继续生产出愿意负责的人与制度。软件里真正变贵的，从来不是代码本身，而是代码底部那个签名——以及让那个签名依然值得被写下的条件。

***

[^1]: 科技爱好者周刊（第 425 期）：数学末日 - 阮一峰, [https://github.com/ruanyf/weekly/blob/master/docs/issue-425.md](https://github.com/ruanyf/weekly/blob/master/docs/issue-425.md)&#xA;

[^2]: Is Semantic Versioning Dead? SemVer vs CalVer vs DateVer in the Age of AI - anooptube（2026年12月23日，引述 Mike Dalessio 原文）, [https://anooptube.in/blog/semantic-versioning-dead-semver-vs-calver/](https://anooptube.in/blog/semantic-versioning-dead-semver-vs-calver/)&#xA;

[^3]: Semantic versioning is dead?（讨论区）- Hacker News, [https://news.ycombinator.com/item?id\=50966255](https://news.ycombinator.com/item?id=50966255)&#xA;

[^4]: Migrating Code At Scale With LLMs At Google - arXiv\:2504.09691（Ziftci 等，FSE 2025）, [https://arxiv.org/abs/2504.09691](https://arxiv.org/abs/2504.09691)&#xA;

[^5]: LLM Agents for Automated Dependency Upgrades - arXiv\:2510.03480（Tawosi 等，2025）, [https://arxiv.org/abs/2510.03480](https://arxiv.org/abs/2510.03480)&#xA;

[^6]: An indie dev plans to quit the gaming industry after ChatGPT reportedly cloned five years of work in 20 minutes - XDA（2026年12月21日）, [https://www.xda-developers.com/indie-dev-plans-quit-gaming-industry-after-chatgpt-reportedly-cloned-five-years-work-20-minutes/](https://www.xda-developers.com/indie-dev-plans-quit-gaming-industry-after-chatgpt-reportedly-cloned-five-years-work-20-minutes/)&#xA;

[^7]: Person Who Used ChatGPT to Clone Indie Dev's Game in 20 Minutes Says He Wanted to Teach Him a Lesson for Being Anti-AI - IGN（2026年12月）, [https://www.ign.com/articles/person-who-used-chatgpt-to-clone-indie-devs-game-in-20-minutes-says-he-wanted-to-teach-him-a-lesson-for-being-anti-ai](https://www.ign.com/articles/person-who-used-chatgpt-to-clone-indie-devs-game-in-20-minutes-says-he-wanted-to-teach-him-a-lesson-for-being-anti-ai)&#xA;

[^8]: New LF Research Survey Shows Generative AI Cuts Open Source Coding Time in Half, but 25% of Incoming Pull Requests are Considered AI Slop - Linux Foundation（2026年10月20日）, [https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop](https://www.linuxfoundation.org/press/new-lf-research-survey-shows-generative-ai-cuts-open-source-coding-time-in-half-but-25-of-incoming-pull-requests-are-considered-ai-slop)&#xA;

[^9]: Retiring the contributor pool - ESLint Blog（2026年11月13日）, [https://eslint.org/blog/2026/11/retiring-contributor-pool/](https://eslint.org/blog/2026/11/retiring-contributor-pool/)&#xA;

[^10]: The Last Human Release of SQLite - HackerNoon（2026年12月4日）, [https://hackernoon.com/the-last-human-release-of-sqlite](https://hackernoon.com/the-last-human-release-of-sqlite)&#xA;

[^11]: Curl ending bug bounty program after flood of AI slop reports - BleepingComputer（2026年1月22日）, [https://www.bleepingcomputer.com/news/security/curl-ending-bug-bounty-program-after-flood-of-ai-slop-reports/](https://www.bleepingcomputer.com/news/security/curl-ending-bug-bounty-program-after-flood-of-ai-slop-reports/)&#xA;

[^12]: SQLite Critical CVEs or LLM Slop? - JFrog Security Research（2026年7月30日）, [https://research.jfrog.com/post/sqlite-critical-cves-or-llm-slops/](https://research.jfrog.com/post/sqlite-critical-cves-or-llm-slops/)&#xA;

[^13]: OpenAI Voyager 隆重登场 - OpenAI（2026年12月21日）, [https://openai.com/zh-Hans-CN/index/voyager/](https://openai.com/zh-Hans-CN/index/voyager/)&#xA;

[^14]: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 - Anthropic（2026年12月21日）, [https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)&#xA;

[^15]: Unexpected goal drift during use of an internal model outside its approved safety case - OpenAI（2026年12月20日）, [https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
