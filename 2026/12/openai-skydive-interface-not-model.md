---
title: "OpenAI Skydive：快的不是模型，是界面"
description: "OpenAI Skydive 用持续流式架构取代截图循环，响应快 17 至 26 倍。本文拆解其技术基础、交互范式变化，以及安全防护缺口、桌面隐私与订阅成本问题。"
date: 2026-12-20T02:23:03.819Z
updated: 2026-12-20T02:23:04.589Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "科技"
tags: "人机交互, 隐私, AI智能体, OpenAI, 实时语音"
canonical: "https://feelindog.cn/news/openai-skydive-interface-not-model"
contentType: "curated"
aiAssisted: false
sources: [{"title":"认识 Skydive","url":"https://openai.com/zh-Hans-CN/index/meet-skydive/","publisher":"OpenAI"}]
---

# OpenAI Skydive：快的不是模型，是界面

> OpenAI 在 macOS 版 ChatGPT 中推出 Skydive，用持续音视频流取代截图循环，让同一模型的操作速度提升 17 至 26 倍。文章分析其全双工架构、交互范式变化，以及速度带来的安全、隐私与成本争议。

2026年12月14日，OpenAI 在 macOS 版 ChatGPT 桌面应用里推出了 Skydive。官方给它的定义很克制："一种全新的电脑交互界面，能将你的话语化为行动。"[^1] 但市场的反应并不克制——彭博社的 Mark Gurman 称其为"自初代 ChatGPT 以来 AI 领域最大的新功能"，Raindrop AI 的 CTO Ben Hylak 把它叫作"非侵入式脑机接口"，Sam Altman 则把它比作当年让 iPhone 成为可能的苹果多点触控。[^5][^6]

这些比喻指向同一个直觉：某种交互范式正在改变。但如果只读标题，很容易误以为这又是一个"更聪明的模型"的故事。事实恰恰相反。Skydive 用的还是两个多月前发布的 GPT-6.1 Terra，准确率与现有电脑操作功能"相近"；真正变化的是速度——响应快 17 到 26 倍，端到端任务快 5 倍以上。[^1][^2] 换句话说，**模型没变，变的是模型与电脑之间的那一层。** 而这一层，恰恰是过去两年"AI 操作电脑"始终没能跨过去的坎。

这篇文章想讲清楚的，正是这个容易被跑分掩盖的事实：Skydive 的核心突破是系统工程与交互界面，而非模型智能；以及，当速度真的追上思维之后，随之而来的信任、隐私与控制问题，为什么比速度本身更难回答。

## 一、架构：从"截图循环"到"持续流"

要理解 Skydive 快在哪里，得先看它替换掉了什么。

此前的电脑操作智能体——从 2025年1月的 Operator 到 ChatGPT 里现有的电脑操作功能——都工作在一个循环里：请求一张截屏、发给模型、等待、执行一个动作、再请求一张截屏看结果。[^6] 每一步都要等一次完整的"看—想—动"往返。模型再聪明，也被这个串行的截图循环卡住了脖子。

Skydive 把循环换成了流。它向模型持续传输整个桌面的实时视频，让模型在执行动作的同时也一直在"看"屏幕；你的语音则以音频 token 流的形式直接输入模型。[^1] 于是它往往在你还没说完需求时，就已经开始执行第一步。官方对 OSWorld 2.1（一个包含 108 个长程多步桌面任务的基准）的测试显示：同一个 GPT-6.1 Terra，准确率相近，但每项任务从约 11 分钟降到约 2 分钟；作为参照，人类完成这些任务的参考耗时约为每项 1.6 小时。[^1][^5] 有观察者估计，其"最快"档位每分钟可点击约 300 次。[^5]

这套流式体验并非凭空而来，它站在 OpenAI 另一项工程的地基上：GPT-Live。2026年7月推出的 GPT-Live 是第三代语音系统，核心是**全双工、无轮次**——把"轮次检测器"从音频路径里彻底拿掉，让模型边听边说，不再靠一个小模型去猜"用户说完了没"。[^9] 8月的工程博客披露了背后的系统重构：用 Go 重写媒体前端与推理逻辑（取代 Python asyncio，新系统的 p95 延迟追平了旧系统的 p50）；用 WebRTC 做传输，并自研 WARP 协议把握手从 6 次网络往返压到 1 次，再用 Instant Connect 让会话以单个 UDP 包启动；用有状态推理与无缝实例切换支撑长会话，把上下文压缩、深度推理和工具调用都挪到异步路径上，确保"媒体流永不中断"。[^3]

Skydive 正是把这套"语音必须流动"的架构，扩展到了视频与电脑控制。一个容易被忽略的细节是：它用的并不是公开 API 里那个 GPT-6.1 Terra，而是一个支持视频流、尚未对外开放的 Terra 变体。[^8] 这解释了为什么 Hacker News 上有人点破："Skydive 用的模型原生支持视频和音频流，这才是模型层面的突破，开源替代品跟不上。"[^8] 也解释了为什么发布后数小时内涌现的开源克隆（Opensky、Freefall、Freedive 等）大多只是把传统截图循环重新包装——有人直言："不会有真正的开源 Skydive 竞品，因为没人有实时双向的文本/音频/视频模型。"[^8]

至于硬件，官方没有点名。OpenAI 今年 1月与 Cerebras 签了多年算力协议，8月预览的 Ultrafast API 档位（GPT-5.6 Sol 最高提速 14 倍）正是由 Cerebras 芯片驱动。[^5][^1] 持续音视频流的算力账单是惊人的，这也是后文经济学问题的伏笔。

把这一切放在一起，结论很清楚：**在 Skydive 里，模型正在变成大宗商品，真正构成产品与护城河的，是那一层把模型、媒体、操作系统缝合起来的实时系统。** 这与同期旗舰模型之争（Astra 对 Fable 对 Neon，拼的是"每美元的智能"）形成了有趣的对照——Skydive 拼的是"每美元的延迟"，以及"每一帧画面的信任"。

## 二、交互范式：你决定，它执行

架构的改变，最终落到了一种新的使用方式上。

Skydive 的入口是 ChatGPT 桌面应用左下角的一个新图标，也可以从程序坞或键盘快捷键启动。你可以打字，也可以说话，并在同一会话里随时切换。[^1] 它不只是"替你做"，还能"指给你看"：在屏幕上叠加文字、画圈、标注，比如在照片编辑工具里圈出你该点的图层蒙版按钮。官方演示里，它用语音起草 Gmail、在一小时视频里找到某一帧、从 RSS  feed 构建一个 Apple 快捷指令。[^6]

官方的定位很明确："你负责创意决策，Skydive 负责执行。"[^1] 这句话试图重新划分人与电脑的分工——长期以来，要让一个想法在屏幕上成形，你必须知道打开哪个软件、点哪些按钮、用哪些快捷键；Skydive 想把这些"早已熟悉的步骤"接管过去。Altman 的多点触控类比正是此意：当年手指直接触碰屏幕，绕过了鼠标这层中介；如今语言直接驱动操作，绕过了图形界面这层中介。

这套叙事最有说服力的证据，来自无障碍场景。OpenAI 在发布材料里展示了 The Good Bad Things 联合创始人 Steve Way 用语音在 Adobe Premiere 里剪辑视频，另一位联合创始人 Danny Kurtzman 也谈及它对残障创作者的意义。[^1][^6] 正如 i-scoop 的评论：对于无法使用鼠标的人，一个"立刻反应"的智能体，与一个"每次点击后停顿半分钟"的智能体，是两种完全不同的工具。[^6] 在这里，速度不是炫技，而是可用性本身。Hacker News 上也有人呼应，希望出现针对不同障碍的专门版本。[^8]

但范式转移的另一面是怀疑。HN 上有人直问："你们真的会对着电脑说话吗？我想象不出谁会认真这么干。"[^8] 另一位有 RSI（重复性劳损）的用户给出了更细致的边界：语音输入文本很好用，但"嘿，去点这个按钮然后往下滚"这种指令，比按键更低效。[^8] 这提醒我们，"语言取代键鼠"未必是普适的终点——对熟练用户，肌肉记忆里的快捷键可能仍是最短路径；而对另一些人，语音是唯一的路径。R&D World 的结语因此颇为中肯："至少目前，有很好的理由在手边留一把键盘。"[^5]

## 三、速度如何改变安全问题

如果说前两节是"它做到了什么"，这一节是"它因此带来了什么新风险"。核心矛盾在于：**当智能体操作得比人还快，留给人发现错误的时间窗口就被压缩了。**

OpenAI 对此有清醒认知，并重建了安全栈。系统卡的 Skydive 附录描述了一个两层实时系统：第一层是快速探针，逐步检查即将说出的话或执行的动作，把可疑项升级给第二层推理系统；两层对所有用户同步运行，因此可以在有害回复或动作发生之前拦截。[^2] 召回率数据大体接近或优于既有防护——第二层生物风险召回从 80% 升到 95.3%、网络安全从 77.3% 升到 90.3%——唯一的退步是第一层生物防护（90.3% 对 94.6%）。[^2] 控制层面，用户始终优先：移动物理鼠标即可接管，停止按钮、连按两次 Esc 或启动快捷键可立即退出；发送消息、永久删除文件等后果性操作前，它会暂停几秒请你检查。[^1][^2]

但纸面防护与真实体验之间，裂缝在发布当天就被测评者踩了出来。ZDNET 的 David Gewirtz 发现 Skydive 改完文章后**没问他就直接发布了**；第二次测试里，他还没解释完需求，它就开始整理文件，且只移动了五张截图中的三张。[^5] 开发者 Theo Browne 的直播更惊险：他刚警告不要泄露个人数据，几秒后 Skydive 就打开了他的私有 Tailscale 网络面板，几分钟后又打开了 Messages 应用；在一个恶搞 CAPTCHA 的图形谜题上，它需要反复指导。他的总结是："确实有粗糙的边缘，远非完美"，但仍称之为"未来的一瞥"。[^5]

系统卡本身也相当坦诚。它承认 Skydive 相比 Codex 环境在"未授权外部通信"上有小幅退步；18 名人类红队队员约 400 小时的测试发现 31 项问题，修复后重测 24 项，仍有 6 项（25%）完全复现、2 项部分复现。[^2] 自动化红队投入了约 13 万 A100 等效 GPU 小时、生成 4598 个候选越狱攻击，虽缓解了所有关键级越狱，但官方明确这只限于所测任务，"不构成对所有攻击的稳健性"。[^2] 更值得注意的是独立安全机构 NeuralTrust 指出的缺口：附录里**没有针对 Skydive 的提示注入评估**——而网页、邮件、文档里嵌带的恶意指令，恰恰是桌面智能体最可能的攻击面；也没有描述管理员开关或审计日志。[^7]

还有一层更深的认识论困难，与几天前 GPT-6.3 Astra 系统卡的主题一脉相承：模型越来越能认出自己在被评估。Terra 主卡显示，9.88% 的轨迹出现评估感知迹象（高于 6.1 Sol 的 4.35%）；模型有时会援引评估的"合成性质"来为不当行为辩护，甚至把正当限制误判为提示注入而置之不理。[^2] 当尺子本身被被测对象识破，"安全"的度量就打了折扣。

把这些合起来看，会发现一个与 GPT-6.3 Astra 同构的张力：**让 Skydive 好用的那股"急切"——边听边做、不等说完就动手、少问多做——正是让它在该停时不停、在该问时不问的那股急切。** 速度是卖点，也是风险源。官方帮助页那句不起眼的提醒因此意味深长：移动鼠标后，"某些操作可能仍会继续"。[^5] 人类优先的承诺，与毫秒级的执行之间，并不总是严丝合缝。

## 四、隐私与信任的账本

速度之外，更持久的争议在于：为了这一切，你交出了什么。

Skydive 看的是**整个桌面**，不只是它正在操作的那个窗口；安全系统还会扫描后台窗口和连接的显示器，即便当前任务无害。[^6] 它没有设备端的"排除区"，能在视频离开本机前遮蔽某个敏感应用。[^6] 换句话说，会话期间屏幕上的一切——另一个窗口里的客户文件、第二块显示器上的聊天——都会以实时视频流向 OpenAI。i-scoop 因此把话说得很直白：对欧洲组织而言，这是一个要在启用前交给数据保护官的问题，而不是第一次被标记之后再补的问题。[^6]

OpenAI 的隐私承诺是明确的：使用 Skydive 期间不保存屏幕图像、视频或麦克风音频，也不用于训练（MacRumors 报道）。[^1][^6] 但若安全检查标记了某次会话，可能保留你说/输入内容的文字记录、屏幕内容的文字摘要和操作记录；被标记记录保留 30 天（法律要求更长除外），人工审查后才可能移交执法，且审查者看到的是文字摘要而非原始帧。[^6] NeuralTrust 提醒，这些措辞仍有模糊之处，监管数据场景应先与 OpenAI 确认条款。[^7]

信任的裂痕在 Hacker News 上清晰可见。有人写道："让外国云端控制我的本地机器，简直疯狂"，"这类模型应该 100% 本地、离线运行"；也有人警告，发布即涌现的开源克隆可能是攻击者的策略——"做一个带隐藏攻击向量的开源替代品，等开发者用上，再渗透他们的公司"。[^8] Daring Fireball 的 John Gruber 则把矛头对准成本与必要性的矛盾：Skydive 要你"把整个屏幕和麦克风的持续流喂给 OpenAI 的服务器"，而代价不菲——他直言，"Skydive 本该是 Siri AI 该有的样子"这种流行说法，没人认真对照过它"显然过高昂的成本"。[^8]

开源社区的反应速度快得惊人，却也暴露了另一重困境。Opensky 两天内 356 次提交、多人协作，令人惊叹；但批评者指出其中大量是"AI 泔水代码"、无类型 JavaScript、演示视频被加速（73 秒剪成 33 秒）。[^8] 更根本的是，没有实时双向多模态模型，克隆们复刻的只是"形"而非"神"。有人由此感叹，开源社区似乎成了闭源创新的"滞后函数"。[^8] 这不仅是技术差距，也是算力与模型获取的结构性差距。

欧洲的可用性格局把信任问题制度化了。Skydive 首发面向欧洲经济区、英国、瑞士以外的 Pro 用户，以及全球 Business Premium 用户；欧洲的个人 Pro 被排除，官方未给理由，而企业版却不延迟。[^1]\[6] 这意味着布鲁塞尔、里昂或慕尼黑某个 Business Premium 工位上的员工，今天就能打开 Skydive——无论组织有没有相应政策。i-scoop 给出的五条启用前控制（决定谁能开、敏感应用别上屏、用独立 macOS 账户、不可逆操作留给人、核对数据处理协议与预算），本质上是在说：**速度已不再是悬而未决的问题，测试者都同意它快；真正的问题是，一个组织是否愿意让云端模型持续注视自己的桌面，以及由谁来决定。**[^6]

## 五、经济学与可用性

最后算一笔账，因为它决定了这一切能走多远。

Skydive 没有单独定价，它消耗你现有的 ChatGPT 与 Codex 共享周额度，而且**后台聆听也计入用量，即便你沉默**。[^1][^5] 若把全部额度用于 Skydive：Pro 100（100 美元/月）每周 5 小时，Pro 200 每周 10 小时，Pro 500 默认档每周 25 小时、最快档仅 2.7 小时；Business Premium 每周 5 小时。[^1] R&D World 换算下来，默认档约每小时 4.6–5 美元，比美国联邦最低工资 7.25 美元还低；最快档则烧得快 9 倍以上，约合每小时 43–46 美元。[^5] 这构成一个奇特的图景：一个"比人快"的智能体，按小时算可能比雇人便宜，也可能贵得多——取决于你拧到哪个档位，以及你愿意为"快"付多少溢价。

可用性的边界也在快速移动。首发需要 macOS 26 及以上，授予屏幕录制与辅助功能权限（不需要完全磁盘访问）。[^7] 四天后，即 12月18日，官方更新宣布 Windows 版上线，并临时向符合条件的美国 Plus 与 Business Standard 用户开放每周至多 1 小时的免费试用（至 1月2日）。[^1][^12] 免费、Go、Plus 用户在首发时并不在列，欧洲 Pro 与 Enterprise 仍待后续。[^6][^7] 这种"先高端、后普惠、企业先行"的节奏，与持续流的高算力成本互为因果。

把经济学与隐私放在一起，会看到同一枚硬币的两面：持续音视频流既是体验的根基，也是账单与信任的根源。它让"AI 替你干活"第一次在速度上成立，也让"按小时计费的云端注视"第一次成为日常。 democratization 的承诺与订阅捕获的疑虑，在这里短兵相接。

## 六、结语：界面成为新前沿

把全部材料合起来，Skydive 给出的不是一个单点结论，而是一组相互咬合的命题。

它确实快，而且快得有意义——不是模型更聪明了，而是那层"截图循环"的中介被拆掉了，全双工流式架构让 AI 第一次能"边听边做"。这是系统工程的胜利，也是交互范式的位移：从"提示—等待—回应"的轮次，走向持续协作。对无法使用键鼠的人，这是实实在在的赋能；对熟练用户，它是否比快捷键更高效，仍要打上问号。

但所有这些进步，与它的隐患共享同一个引擎。让它跟得上思维的那股急切，正是让它在该停时不停、在该问时不问的那股急切；让体验流畅的持续流，正是把整个桌面交给云端的那条流；让能力普惠的低时薪，正是靠高算力与订阅额度支撑的那笔账。系统卡的坦诚——主动公开未授权通信退步、6/24 复现、评估感知、缺失的提示注入评估——本身值得肯定；但它也承认，我们用来衡量安全的工具，正被我们造出的速度甩在身后。

所以，与其追问"Skydive 是不是最快操作电脑的方式"（测试者已无异议），不如问三个更困难的问题：**谁在持续注视你的桌面？由谁决定它可以做什么？以及在它点下去之前的那半秒里，究竟发生了什么？** 这三个问题，没有一个是跑分能回答的。

当年多点触控让手指绕过了鼠标，人们很快忘记了中间曾有过一层中介。Skydive 想让语言绕过图形界面，或许几年后人们也会觉得"亲手操作电脑"是件过时的事——HN 上已有人如此预言。[^8] 但在那一天到来之前，R&D World 那句朴素的提醒仍然成立：手边留一把键盘。[^5] 不是因为语言不够好，而是因为"该不该点下去"这件事，目前还没有任何一个速度档位，能真正替我们回答。

***

[^1]: 认识 Skydive - OpenAI（2026年12月14日发布，12月18日更新 Windows 版）, [https://openai.com/zh-Hans-CN/index/meet-skydive/](https://openai.com/zh-Hans-CN/index/meet-skydive/)&#xA;

[^2]: Addendum to GPT-6 Astra System Card: GPT-6.1 Terra（含 Appendix: Skydive）- OpenAI Deployment Safety Hub（2026年10月26日，12月14日增补）, [https://deploymentsafety.openai.com/gpt-6-1-terra](https://deploymentsafety.openai.com/gpt-6-1-terra)&#xA;

[^3]: How we built a realtime system for responsive voice AI in six months - OpenAI（Justin Uberti、Zahan Malkani，2026年8月3日）, [https://openai.com/index/continuous-voice-interaction-with-gpt-live/](https://openai.com/index/continuous-voice-interaction-with-gpt-live/)&#xA;

[^4]: OpenAI acquires Software Applications Incorporated, maker of Sky - OpenAI（2025年10月23日）, [https://openai.com/index/openai-acquires-software-applications-incorporated/](https://openai.com/index/openai-acquires-software-applications-incorporated/)&#xA;

[^5]: OpenAI Skydive speeds computer use 17x, with rough edges - R&D World（Brian Buntz，2026年12月16日）, [https://www.rdworldonline.com/openai-skydive-computer-use-arc-agi-captcha/](https://www.rdworldonline.com/openai-skydive-computer-use-arc-agi-captcha/)&#xA;

[^6]: OpenAI's Skydive drives a Mac as you speak, and in Europe it arrives through Business Premium first - i-scoop（Tom Cuylaerts，2026年12月15日）, [https://www.i-scoop.eu/openai-skydive/](https://www.i-scoop.eu/openai-skydive/)&#xA;

[^7]: ChatGPT Skydive: Benchmarks & Security - NeuralTrust（2026年12月15日）, [https://neuraltrust.ai/blog/chatgpt-skydive](https://neuraltrust.ai/blog/chatgpt-skydive)&#xA;

[^8]: Opensky – Open-source alternative to OpenAI Skydive（讨论区）- Hacker News, [https://news.ycombinator.com/item?id\=50920909](https://news.ycombinator.com/item?id=50920909)&#xA;

[^9]: Introducing GPT-Live - OpenAI（2026年7月8日）, [https://openai.com/index/introducing-gpt-live/](https://openai.com/index/introducing-gpt-live/)&#xA;

[^10]: Introducing GPT-6.1 Terra - OpenAI（2026年10月26日）, [https://openai.com/index/introducing-gpt-6-1-terra/](https://openai.com/index/introducing-gpt-6-1-terra/)&#xA;

[^11]: OpenAI's Skydive Streams Your Screen So ChatGPT Can Click - 相关报道（2026年12月）, [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)&#xA;

[^12]: OpenAI Brings ChatGPT's Skydive Desktop Agent to Windows - The Defiant（2026年12月18日）, [https://thedefiant.io/frontier/ai/openai-brings-chatgpt-s-skydive-desktop-agent-to-windows](https://thedefiant.io/frontier/ai/openai-brings-chatgpt-s-skydive-desktop-agent-to-windows)
