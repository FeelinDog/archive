---
title: "ESLint 为何不重写成 Rust：维护者的成本核算"
description: "ESLint 创始人 Zakas 撰文解释为何不把 ESLint 重写成 Rust。本文还原其成本核算：JavaScript 性能优化路径、插件生态兼容边界、无全职维护者的团队与财务现实，并对照微软 TypeScript 移植 Go、Cloudflare 再移植 Rust 的三种选择。"
date: 2026-12-11T02:16:22.474Z
updated: 2026-12-11T02:16:23.424Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "JavaScript, 开源, ESLint, Rust, 维护成本"
canonical: "https://feelindog.cn/news/eslint-rewrite-rust-cost-accounting"
contentType: "original"
aiAssisted: false
sources: []
---

# ESLint 为何不重写成 Rust：维护者的成本核算

> ESLint 创始人 Zakas 回应“为何不重写成 Rust”：重写并非万能解药。文章梳理其成本核算——JavaScript 性能暗礁与已落地的多线程提速、插件生态的长尾边界、志愿者团队与财务健康，以及微软移植 Go、Cloudflare 再移植 Rust 的对照，说明约束决定语言选择。

2026年12月2日，ESLint 的创始人 Nicholas C. Zakas 在官方仓库发布了一份"现代化计划"，列出十项想做多年的改造：把 TypeScript 纳入底层工具链、让核心支持异步、按依赖关系缓存、让规则声明自己需要什么信息……[^2] 第二天，他又发了一篇长文，标题是一个他"过去几年被问过很多次"的问题：《为什么不把 ESLint 重写成 Rust？》[^1]

把这两份相隔一天的文档放在一起读，才能看清他真正在说什么。后者不是一篇"Rust 不好"的檄文，也不是一份性能军备竞赛的认输书。它是一个维护了十三年、没有任何全职成员、靠志愿者业余时间运转的项目，对"重写"这个被默认当成万能解药的提议，做的一次完整成本核算。核算的结论很克制：重写是错误的工程单位；真正该做的，是另一件事。

这篇文章试图还原这次核算的全部条目——性能的、生态的、人的、钱的——并把它放进 2026 年 JavaScript 工具链的整体图景里。因为 ESLint 的处境并不孤立，它只是把一个所有基础设施项目都要回答的问题，回答得格外诚实。

## 一、问题背后的问题

Zakas 对提问者的心理有一个精确的拆解："当有人问'为什么不把 ESLint 重写成 Rust'，他们真正在问的是'为什么 ESLint 不能更快'。"他的判断是，人们把 Rust 等同于快，于是跳过了真正的问题，直接奔向自己认定的答案：Rust 快，ESLint 不快，所以用 Rust 重写 ESLint 就是答案。[^1]

这是一个典型的 XY 问题：把手段当成了目的。作为用户，你本不该关心 ESLint 用什么语言写成，只要它在合理时间内干完活。而"JavaScript 慢"这个前提本身，在他看来就不成立——V8 快得离谱，会把 JavaScript 编译成机器码；Node.js 还能开启编译缓存，让没改动的代码不必重新编译。真正的瓶颈是 JavaScript 里那些"性能暗礁"：让 V8 放弃优化、退回解释执行的**去优化**（deoptimization）；每多创建一个对象就把你推向下一轮**垃圾回收**的内存压力；以及一不小心就选中的**慢路径**——比如用走迭代器协议的 `for-of` 遍历大数组，就比朴素 `for` 循环慢得多。[^1]

这套说法在评论区遭到一个技术性纠正：有用户指出 V8 的编译缓存缓存的是字节码，而非 JIT 编译后的机器码，因此别指望奇迹。[^1][^11] 这个细节很重要，它提醒我们"开启某个开关就能快"的叙事往往过于乐观。但 Zakas 的论点并不依赖那个开关，他给出的是已经落地的证据：2025年8月，ESLint 在 v9.34.0 引入多线程 linting，用 worker 线程并行处理多个文件，结束了长达十年的讨论，大型项目实测提速 30% 到 300% 以上[^6][^7]；他正在推进的一种新 AST 遍历方式，在他自己的测试里把大型代码库的运行时间降低了 9–10%[^1]。对应的 RFC 已在 2026年11月19日提交：用一组平行数组承载遍历步骤、配一个构建器，把每次访问节点时的对象分配压到最低，代价是一个面向大版本的破坏性变更[^4]。

争议恰恰在这个 9–10% 上爆发。Hacker News 上有人直言：从 ESLint/Prettier 迁到 oxlint/oxfmt 后，原本 20 秒的任务降到"大约 1 秒甚至更少"；ESLint 的路线图是百分之十的改良，而 Rust 替代品带来的是 95–98% 的改善。[^8] 另一位有 Rust 重写经验的评论者补充了更结构性的理由：在 Rust 里做到零分配几乎不费力，想要显式 SIMD 也顺手，还有真正的线程；而在 JavaScript 里，同样的结果要付出大得多的努力，且存在天花板。[^8]

这些反驳在算术上是对的，Zakas 也没有否认绝对差距。分歧在于"谁的账本"：那些 95% 的收益，属于配置恰好能被 oxlint 跑起来的人；而 ESLint 团队要服务的，是剩下那些跑不起来的人。这就引出了第二笔账。

## 二、真正的护城河：插件，以及边界的代价

ESLint 的整个生态——自定义规则、解析器、插件、处理器——都是 JavaScript 写的。Zakas 的判断是：除非打算彻底抛弃这个生态，否则 Rust 重写就必须想办法运行人们依赖的所有现存 npm 包；而搞定 Rust 与 JavaScript 的交互"绝非小事"，这正是 Rust 系 linter 的 JavaScript 插件支持姗姗来迟的原因。"技术上可行，但要回到我们已经拥有的基线，本身就是一项技术挑战。"[^1]

这不是推测，Rust 阵营自己的数据就是证据。oxlint 在 2025年6月发布 1.0 时，宣称比 ESLint 快 50–100 倍[^10]；但那个数字对应的是用 Rust 原生实现的规则。到了 2026年3月 JS 插件进入 alpha，oxlint 团队自己公布的 Node.js 仓库基准给出了另一幅图景：6298 个文件、98 条以 JavaScript 运行的规则（75 条来自插件、23 条自定义），ESLint 耗时 1分43秒，oxlint 21秒——4.8 倍。[^9] 仍是可观的提速，但离 100 倍很远。原因他们自己说得很坦白：跨 Rust/JS 边界来回传数据的成本，可能高到抵消原生代码的优势；他们为此造了一套叫"raw transfer"的低层通信机制，把搬运成本压到接近零，才让原生核心与 JS 插件真正协同。[^9]

更关键的是那句常被忽略的提醒："oxlint 快，不只是因为它是 Rust 写的，也因为它在设计上处处为性能考量。"插件代码本身不在 oxlint 控制之内——一个算法低效、频繁读写文件系统的插件，在 ESLint 里慢，在 oxlint 里照样慢。"oxlint 能提供闪电般的解析器和高效 API，但没法把慢的 JavaScript 魔法般变快。"[^9] 换句话说，一旦你的自定义规则进入运行，决定速度的是规则本身，而不是核心用什么语言。这恰好是 Zakas 论点的镜像验证。

兼容性这一侧，oxlint 做得相当扎实：其 JS 插件层跑通了 ESLint 自身 33,006 条内置规则测试的 100%，React hooks、Testing Library 等主流插件也接近全过[^9]。但缺口仍在：Vue/Svelte/Angular 的自定义文件格式、自定义类型感知规则尚不支持，Windows 上还有内存问题[^9]。另一条路线 Biome 则干脆不兼容 ESLint 插件——它的 JS 插件跑在 boa 运行时里、走自己的 CST，官方直言这是"与 ESLint、oxlint 等完全不同的模型"，迁移工具只搬它已实现的规则。[^11]

于是格局清楚了：Rust 系工具的速度优势真实存在，但它的边界正好落在生态的长尾上。谁能被原生规则覆盖，谁就能拿走大部分红利；谁的配置就是他的框架（自定义解析器、内部插件、类型感知规则），谁就仍被钉在 JavaScript 这一侧。ESLint 的护城河不是代码，是这片长尾。

## 三、人、钱与健康

第三笔账最容易被技术讨论忽略，却最沉重。

Zakas 写道：ESLint 团队"每个人都是志愿者，在业余时间工作"，项目"没有、也从未有过全职维护者"，最高产的成员一周可能投入十小时，多数人更少。[^1] 这话需要和财务数据并读才准确。ESLint 的 2025 年度回顾显示，项目当年收入 204,451.97 美元、支出 262,150.09 美元，净亏 57,698.12 美元（2024 年亏 59,705.24 美元），钱花在了维护、开发、*triage* 和新增的四名团队成员上。[^7] 也就是说，项目确实有钱、也确实付钱给人干活，但没有人是全职，且长期靠消耗储备金维持。Hacker News 上有人以"每年有十万美元捐给 ESLint"质疑"全员志愿者"的说法，随即有人反驳"十万 barely 够雇一个全职开发者"。[^8] 对照官方账本，前一个数字偏低，后一个判断大致成立——这正是"有收入"与"养得起全职团队"之间的鸿沟。

还有一个更具体的注脚。2026年11月13日，ESLint 宣布终止运行五年的"贡献者资金池"：五年累计向外部的贡献者支付了 51,180 美元（2025 年一年 24,680 美元），本被视为成功；但 AI 生成的 issue 和 PR 开始主导项目，团队"都厌倦了花时间判断一个 PR 是不是 AI 生成的"，于是决定立即关停。Zakas 的解释很直白：把 token 对准 ESLint 说"修这个""实现那个"，不是这个资金池想吸引的那种贡献——"我们乐意收到贡献，但那不像有人花了很多时间去了解 ESLint 如何工作再来贡献。"[^12]

健康是另一笔无法外包的账。在回答"为什么不干脆另起一个新项目"时，Zakas 罕见地袒露：维护 ESLint 十三年后，他"再也无法从零启动一个雄心勃勃的新项目"；十多年的慢性健康问题让他"连一份全职薪水的稳定都没有，更别说过上正常生活"，而从头开始需要全职的精力和全职的经济支持，"这两样我现在都没有"。[^1] 评论区有人引用这段话后只问了一句："为什么在 2026 年还得是这样？"[^8]

把这些放在一起，"重写"的成本就不再是抽象的工程估算。它意味着让一群靠业余时间、以写 JavaScript 为乐、深度熟悉 JS/TS 的人去学 Rust；意味着失去"用 ESLint 检查 ESLint 自身"这条天然的质量回路——Zakas 强调，团队正是靠这条回路感受着每一个用户的痛点，许多 bug 报告和功能请求都源于成员维护时的真实遭遇。[^1] 对一个没有全职带宽的团队，这不是"难"，是"不可能同时做"。

## 四、忒修斯之船：重写之后还是 ESLint 吗

Zakas 把问题推到了哲学层面：如果重写，意味着不同的团队（他不确定现有成员会留下多少）、不同的核心（未经多年测试与信任的新代码）、以及生态的动荡。"做了所有这些改变之后，我们还能管这个项目叫 ESLint 吗？这个名字对人们意味着什么，如果我们如此显著地改变了它的含义，还应该继续用这个名字吗？"[^1]

这不是修辞。ESLint 刚刚为"生态动荡"付过一笔真实的学费。2025年5月的 v9 回顾里，团队复盘了 flat config 的迁移：从 RFC 到正式发布跨越近五年，CLI 预览提前了 20 个月，即便如此，生态适配仍慢于预期，发布初期舆论大面积负面，用户说它"没准备好""弄坏了生态"。最大的教训是"一次塞进太多破坏性变更"，以及"文档太多、工具太少"——有用户的话被原样记下："我没有多余的两小时读完所有文档搞懂怎么升级我的配置，直接替我自动做好。"[^6] 一个配置系统的更换尚且如此，一次语言与核心的整体重写会怎样，不难推算。HN 上有人精准地指出这一点：读过 v9 回顾就知道，团队"对任何会再次引发生态动荡的事都没有野心"。[^8]

而"那为什么不另起炉灶"这个问题，答案的一半是 Zakas 的健康与精力，另一半是：炉灶已经有人起了。oxlint、Biome 就是那些新项目。HN 上一条评论把这个逻辑收得很漂亮："把 ESLint 重写成 Rust，至多产出 1 个 Rust 写的 JavaScript linter；而不重写，已经产出了不止 1 个，而且数量还会继续增加。所以双方的需求，恰恰都由'不重写'更好地满足了。"[^8] 另一条评论借用了"pip 的忒修斯之船"：Astral 没有去要求 pip 的作者用 Rust 重写一个叫 pip 的东西，而是自己做了 uv——"那个名字已经有主了，做你自己的去。"[^8]

这背后是一个常被忽视的事实：开源项目的身份不等于代码。它是团队、生态、信任与名字的总和。换掉全部代码而保留名字，得到的可能是一具借壳的陌生人；而保留团队与生态、渐进替换内部，才是"同一个项目"的延续。Zakas 的选择，本质上是拒绝用名字去给一次实质上的新项目背书。

## 五、不重写，那做什么

拒绝重写不等于拒绝改变。把 12月2日的现代化计划摊开，会发现它几乎是一份"如何在 JavaScript 内部把性能问题逐条拆掉"的施工图：让核心支持异步，把昂贵操作推迟到真正需要时；让解析可以异步调用外部更快的程序；跟随导入、理解项目整体形状，从而更高效地实现 import 类检查；按依赖而非单文件做缓存，解决 import 插件和类型感知结果无法缓存的痼疾；让规则声明自己用什么，不需要类型信息的规则就不必等类型信息，没人要的东西（作用域、代码路径、类型）干脆不算。[^2][^3] 他把"性能提升"单列一条，理由朴素："如果它慢，其余一切都不重要。"[^2]

Rust 也没有被关在门外，只是被放在了战略性的位置：通过 napi-rs 做原生 Node.js 模块，而不是重写整体。正在推进的新 TypeScript 解析器同时用 TypeScript 和 Rust 各写一份，用来判断 Rust 版本是否真带来额外收益；Zakas 的逻辑是，写解析器是个已解决的问题、没人爱手写，让 AI 生成一个 Rust 版本正好是一块低风险的试验田。[^1][^5] 这份解析器 RFC 的评审记录里，能看到 oxlint 与 typescript-eslint 的核心成员都在参与，也能看到团队对"引入原生二进制意味着平台矩阵、构建管线和一类全新的安装失败"的清醒——设计上让原生包可选、缺了就软回退，"除了速度，什么都不依赖它"。[^5]

AI 在这份计划里扮演的是"放大器"而非"救世主"。Zakas 写道，多亏了 AI，团队"能稍微伸展一下、多做成一些事"；但紧接着补了一句："即便有 AI，这仍然是大量工作，很可能要花上一段时间。"[^2] 这与他在 Rust 长文里的判断一致——"无论目标语言是什么，完整重写都是大量工作，即便用上 AI"。[^1] 他甚至会在讨论里直接回绝一条 AI 味十足的评论："你的评论和你贴的文档看起来都是 AI 写的，所以很难搞清楚到底在说什么。"[^2] 一个被 AI 生成 PR 淹没、刚为此关掉贡献者资金池的项目，对"AI 能让重写变便宜"的说法保持警惕，并不令人意外。

## 六、三个团队，三种答案

把 ESLint 放进 2026 年的工具链版图，会发现"用什么语言"这个问题，已经被三个处境不同的团队各自回答了一遍，而答案的差异恰好印证了 Zakas 的核心论点：约束决定选择，没有放之四海皆准的"正确语言"。

微软对 TypeScript 的回答是**移植到 Go，而非用 Rust 重写**。2025年3月的公告目标是 10 倍提速、编辑器加载从 9.6 秒降到 1.2 秒、内存减半，并明确这是"对现有代码库的移植"。[^14] 在官方 FAQ 里，Anders Hejlsberg 把理由说得透彻：这不是从零设计，而是"一个沉淀了 100 人年投资的现有代码库的移植"；现有代码"全是函数和数据结构，没有类"，而地道的 Go"看起来就和我们的代码库一样"，于是移植被大大简化；Go 的垃圾回收免去了整个代码库持续操心内存管理，而编译器里大量的图遍历在 Go 里写起来很顺手。他特意强调："如果是一片空地，这会是完全不同的对话。但这不是空地。"[^15] ——这几乎是 ESLint 论证的逐句回声：团队的知识、既有代码的结构、生态的兼容，比语言的理想特性更决定成败。

Cloudflare/VoidZero 的回答则是**把 Go 再移植成 Rust**。2026年6月4日，Cloudflare 收购了 Vite、Oxc、oxlint 背后的公司 VoidZero，承诺项目保持开源、厂商中立，并拿出 100 万美元设立 Vite 生态基金；公告里 Vite 周下载约 1.29 亿次，并直言"AI 发生了"——代理（agent）正在像人一样使用 dev server、linter、formatter，而且迭代得更频繁。[^17] 到了 10月，Cloudflare 与 VoidZero 宣布把 TypeScript 移植成 Rust（tsrs）；11月，oxlint 接入 tsrs 做类型感知 linting，官方数据是相比 typescript-eslint 最高快 98 倍、峰值内存降 82%，若把类型检查与 lint 合在一次分析里，相比分开跑 typescript-eslint 加 tsc 最高快 122 倍。[^16] 同一个 TypeScript，微软为了"可移植性"选 Go，Cloudflare 为了"极致性能与深度整合"再选 Rust——两次都合理，因为两次的约束不同。

ESLint 的回答是**留在 JavaScript，战略性地引入原生模块**。它没有全职工程师、没有收购方、没有 1.29 亿周下载的资本叙事，只有一群业余维护者和一片必须伺候好的插件长尾。于是它选了第三条路。值得注意的是，Cloudflare 在收购公告里把"代理是工具的新用户"当成核心论据，oxlint 也把"为开发者和代理做到最好"写进目标[^16][^17]——这确实改变了性能的计算方式：当代理不停地重跑 lint 来验证自己的产出，快反馈循环的价值被放大了。这是 favor 原生工具的真实力量，Zakas 并未否认；他只是指出，这股力量再大，也绕不开"谁来维护、生态怎么办"这两笔账。

顺带一提，这种"维护者亲自下场解释为什么不重写"的姿态，在 2026年12月并非孤例。几乎同一周，SQLite 的作者 Richard Hipp 也在访谈和官方文档里回应了"为什么不用 Rust 重写 SQLite"，给出的理由——重写引入的 bug 会比修掉的多、团队与既有测试资产的不可替代——与 Zakas 如出一辙。[^20] 两个被无数人依赖的基础设施项目，在同一时间窗口里，各自把"重写"这本账算了一遍。这本身就是一个值得记录的时刻。

## 七、社区的喧嚷，与一个成熟的结局

围绕这篇长文的讨论，比长文本身更能说明问题。Hacker News 上 271 分、276 条评论里，最被置顶的是一位 Rust 项目成员的恳求："请不要去纠缠你所用项目的维护者，让他们用 Rust 重写。"他说，项目迁到 Rust 是好事，但被人天天喊"RIIR"（Rewrite It In Rust）不是。[^8] 另一位日常使用 Rust 的开发者附和：真正写 Rust 的人大多不干这事，喊得最响的往往是玩梗的人和故意引战的 troll。[^8]

也有严肃的反方。有人用"创新者的窘境"来定性：眼看 oxlint、Biome 这些新贵蚕食份额，却因为既有的一切把自己固化在老路上，"领导层本该狠心按下按钮、哪怕疏远所有人"。[^8] 有人断言"ESLint 会死，只是时间问题，它慢得离谱"。[^8] 还有人抓住"即便用 AI 也是大量工作"这句，认为这是"没怎么用过最先进 AI 的人的判断"。[^8] 这些声音不该被简单归为噪音——它们指向真实的张力：用户关心的是能用的工具，而不是维护者的乐趣；当有资本加持的工具把体验拉开差距，迁移就会发生。一位评论者的总结很冷静："维护者说他们在业余时间做有趣的事，用户则知道自己在用免费的东西；然后某个有资金的工具彻底碾压，人们就切换了。归根结底，我最在乎的是能用的工具。"[^8]

但把这些张力放回工程现实，会发现一个比"谁取代谁"更成熟的结局正在成形。oxlint 官方就建议渐进迁移：用 `eslint-plugin-oxlint` 关掉 oxlint 已覆盖的规则，然后 `oxlint && eslint` 串起来跑——便宜的检查交给 Rust，剩下的长尾交给 ESLint。[^9][^11] 多位实践者也是这么做的：把慢的部分挪到 CI，或让两个工具各司其职。dev.to 上一篇对比文章的结论颇有代表性："让一个志愿者团队去造第二个 oxlint，才是坏主意。把只有 ESLint 能跑的规则留给 ESLint，其余交给 oxlint。"[^11] 这不是零和，是分工。Zakas 的"不重写"，恰恰让这种分工成为可能——ESLint 不必变成 oxlint，oxlint 也不必背上 ESLint 的全部包袱。

## 结语：代码便宜了，照管没有

把整本账合上，会发现"为什么不重写成 Rust"这个问题，从头到尾都不真正关于 Rust。它关于谁来做这份工作、谁来承担成本、以及"一个项目"究竟是什么。Zakas 的回答之所以有分量，不是因为他论证了 JavaScript 比 Rust 快——他没有，绝对差距就摆在那里——而是因为他把被语言叙事遮蔽的东西重新摊开：性能是设计与约束的产物，不全是语言的产物；项目的本体是团队、生态与信任，不是代码；而重写，对一个没有全职带宽的志愿者团队，是错误的工程单位。

这件事在 2026 年格外有深意，因为 AI 正在改写成本的分布。生成代码、生成 PR、生成一份看起来像模像样的补丁，边际成本都在坍缩——ESLint 为此关掉了贡献者资金池，SQLite 为此被 bug 报告淹没。但坍缩的只是"写"的成本；协调、判断、验证、照管、以及"为它负责到 2050 年或更久"的承诺，这些成本一分没降，反而因为生成物的洪水而上升。Zakas 那句"即便有 AI，这仍然是大量工作"，和 Hipp 那句"我仍然评估它、我仍然为它负责"，说的是同一件事：当代码变得便宜，稀缺的不再是代码，而是愿意长期照管它的人。

所以这份账本的最后一行，也许该这样写：ESLint 不会重写成 Rust，但它会变快——以一种属于它自己的、渐进的、不抛弃任何人的方式。而那个被反复追问的"快"，最终会被两种工具共同满足：一个负责把常见路径跑到极致，一个负责把长尾稳稳托住。对一个健康的基础设施生态来说，这比"谁重写了谁"要好得多。

毕竟，正如 Zakas 在计划里写的：如果它慢，其余一切都不重要。[^2] 但同样真实的是下半句——如果它不再是你的工具，再快也不重要。

***

[^1]: Why not rewrite ESLint in Rust? #21626 - GitHub（eslint/eslint discussions，Nicholas C. Zakas，2026年12月3日）, [https://github.com/eslint/eslint/discussions/21626](https://github.com/eslint/eslint/discussions/21626)&#xA;

[^2]: ESLint Modernization Plan #21623 - GitHub（eslint/eslint discussions，2026年12月2日）, [https://github.com/eslint/eslint/discussions/21623](https://github.com/eslint/eslint/discussions/21623)&#xA;

[^3]: Modernization Plan #21654（跟踪 issue）- GitHub（eslint/eslint）, [https://github.com/eslint/eslint/issues/21654](https://github.com/eslint/eslint/issues/21654)&#xA;

[^4]: feat: Reduce SourceCode#traverse() allocations #156 - GitHub（eslint/rfcs，2026年11月19日）, [https://github.com/eslint/rfcs/pull/156](https://github.com/eslint/rfcs/pull/156)&#xA;

[^5]: RFC: Updated JS/TS parser #153 - GitHub（eslint/rfcs）, [https://github.com/eslint/rfcs/pull/153](https://github.com/eslint/rfcs/pull/153)&#xA;

[^6]: New in ESLint v9.34.0: Multithread Linting - ESLint Blog（2025年8月22日）, [https://eslint.org/blog/2025/08/multithread-linting/](https://eslint.org/blog/2025/08/multithread-linting/)&#xA;

[^7]: ESLint's 2025 year in review - ESLint Blog（2026年1月16日）, [https://eslint.org/blog/2026/01/eslint-2025-year-review/](https://eslint.org/blog/2026/01/eslint-2025-year-review/)&#xA;

[^8]: Why not rewrite ESLint in Rust?（讨论区）- Hacker News, [https://news.ycombinator.com/item?id\=50773224](https://news.ycombinator.com/item?id=50773224)&#xA;

[^9]: Oxlint JS Plugins Alpha - Oxc Blog（2026年3月10日）, [https://oxc.rs/blog/2026-03-11-oxlint-js-plugins-alpha.html](https://oxc.rs/blog/2026-03-11-oxlint-js-plugins-alpha.html)&#xA;

[^10]: Announcing Oxlint 1.0 - VoidZero（2025年6月9日）, [https://voidzero.dev/posts/announcing-oxlint-1-stable](https://voidzero.dev/posts/announcing-oxlint-1-stable)&#xA;

[^11]: ESLint vs Oxlint vs Biome: Oxlint's 50-100x Drops to 4.8x With JS Plugins - dev.to（Alan West，2026年12月6日）, [https://dev.to/alanwest/eslint-vs-oxlint-vs-biome-oxlints-50-100x-drops-to-48x-with-js-plugins-3n8m](https://dev.to/alanwest/eslint-vs-oxlint-vs-biome-oxlints-50-100x-drops-to-48x-with-js-plugins-3n8m)&#xA;

[^12]: Retiring the contributor pool - ESLint Blog（2026年11月13日）, [https://eslint.org/blog/2026/11/retiring-contributor-pool/](https://eslint.org/blog/2026/11/retiring-contributor-pool/)&#xA;

[^13]: ESLint v9.0.0: A retrospective - ESLint Blog（2025年5月21日）, [https://eslint.org/blog/2025/05/eslint-v9.0.0-retrospective/](https://eslint.org/blog/2025/05/eslint-v9.0.0-retrospective/)&#xA;

[^14]: A 10x Faster TypeScript - Microsoft TypeScript Blog（Anders Hejlsberg，2025年3月11日）, [https://devblogs.microsoft.com/typescript/typescript-native-port/](https://devblogs.microsoft.com/typescript/typescript-native-port/)&#xA;

[^15]: Why Go? #411 - GitHub（microsoft/typescript-go discussions，Ryan Cavanaugh 与 Anders Hejlsberg，2025年3月）, [https://github.com/microsoft/typescript-go/discussions/411](https://github.com/microsoft/typescript-go/discussions/411)&#xA;

[^16]: Faster type-aware linting with tsrs - Oxc Blog（2026年11月16日）, [https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs](https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs)&#xA;

[^17]: VoidZero is joining Cloudflare - Cloudflare Blog（Evan You、Steve Faulkner，2026年6月4日）, [https://blog.cloudflare.com/voidzero-joins-cloudflare/](https://blog.cloudflare.com/voidzero-joins-cloudflare/)&#xA;

[^18]: ESLint v10.0.0 released - ESLint Blog（2026年2月6日）, [https://eslint.org/blog/2026/02/eslint-v10.0.0-released/](https://eslint.org/blog/2026/02/eslint-v10.0.0-released/)&#xA;

[^19]: Announcing Oxlint JavaScript Plugin Support - VoidZero（2025年10月19日）, [https://voidzero.dev/posts/announcing-oxlint-js-plugins](https://voidzero.dev/posts/announcing-oxlint-js-plugins)&#xA;

[^20]: Why Is SQLite Coded In C - SQLite 官方文档, [https://sqlite.org/whyc.html](https://sqlite.org/whyc.html)
