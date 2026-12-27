---
title: "Rust编码规则行业标准公示：管编译器管不到的地方"
description: "工信部就Rust编码规则等8项电子行业标准报批稿征求意见，起草方涵盖华为、统信、麒麟、达梦等信创厂商。标准聚焦unsafe、FFI、并发与敏感数据清零等编译器管不到的边界，把内存安全需求制度化为可审计、可采购的工程规范。"
date: 2026-12-25T06:40:21.968Z
updated: 2026-12-25T06:40:23.053Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "信创, 开源, Rust, 内存安全, 行业标准"
canonical: "https://feelindog.cn/news/rust-coding-standard-public-comment"
contentType: "opinion"
aiAssisted: false
sources: []
---

# Rust编码规则行业标准公示：管编译器管不到的地方

> 工信部科技司就《信息技术 程序设计语言 Rust编码规则》等8项电子行业标准报批稿公开征求意见。该标准由华为、统信、麒麟、达梦等信创厂商与高校共同起草，重心不在重复借用检查器，而在unsafe块、FFI、并发约定与敏感数据清零等编译器管不到的边界，试图把Rust用法固化为可审计、可采购的稳定子集。

2026年12月10日，工信部科技司发布公示，就《信息技术 程序设计语言 Rust编码规则》等 8 项电子行业标准报批稿公开征求意见，公示期至 2027年1月9日。[^1] 乍看这有点反常：Rust 以"编译器替你把内存安全管死"著称，借用检查器在编译期就拦下悬垂指针与数据竞争，给这样一门语言写"编码规则"，岂不是多此一举？

但读完报批稿会发现，这份标准恰恰不是去重复编译器已经做的事。它的重心落在编译器**管不到**的地方——unsafe 块、外部函数接口（FFI）、并发约定、敏感数据清零——以及把一门快速演进的语言，固化成可供工业采购与长期维护的稳定子集。[^2] 换句话说，这份标准的真正主题不是"Rust 很好"，而是"内存安全正在成为产业与合规的硬要求，我们需要一套可审计、可采购、可落地的用法"。本文试图把这份标准写了什么、为什么是现在、以及它揭示的张力讲清楚。

## 一、标准本身：谁在写，写了什么

先看事实。该标准由全国信息技术标准化技术委员会（SAC/TC28）提出并归口，按 GB/T 1.1—2020 起草，属推荐性电子行业标准（SJ/T），计划号 2025-1115T-SJ。[^1][^2] 它与《信息技术 程序设计语言 Rust 项目构建指南》互为配套：前者规范源代码编写，是编译构建的前置基础；后者规范构建流程、配置与依赖。[^2][^3]

最值得留意的是起草单位名单：华为、中国电子技术标准化研究院、南京大学、河南大学、北京凝思软件、统信软件、天翼云、上海计算机软件技术开发中心、麒麟软件、浙江大学、河北地质大学、武汉大学、中移（苏州）软件、哈工大（深圳）、南京邮电大学、达梦数据、国家工业信息安全发展研究中心、湖南麒麟信安、中电科金仓、云从科技、浪潮电子、瀚高基础软件。[^2] 这是一张几乎完整的"信创"图谱：操作系统（统信、麒麟、凝思、麒麟信安）、数据库（达梦、金仓、瀚高）、云（天翼云、中移、浪潮）、安全（国家工业信息安全发展研究中心）、AI（云从），加上高校与标准院。起草者正是将要使用这套标准去构建自主基础设施的那批人。

标准正文的结构也透露重心：第 6—14 章是命名、格式、数据类型、表达式、函数、泛型与特型、出错处理、模块、宏；第 15 章"安全"单独成章，下设 unsafe 关键字、外部函数接口、并发与并行、内存与指针四节。[^2] 参考文献则汇集了 Rust API Guidelines、Style Guide、Unsafe Code Guidelines、法国 ANSSI 的 Secure Rust Guidelines、Apache Teaclave、PingCAP、Google Fuchsia 的 Rust 规范与 Clippy。[^2][^6] 这是一份把国际安全 Rust 实践系统化、再本土化的产物。

## 二、为什么是 Rust，为什么是现在

把这份标准放进更大的背景，它的出现并不突兀。过去几年，内存安全已从技术偏好上升为产业与政策议题：美国白宫 ONCD 2024年2月报告与 CISA 等机构的《内存安全路线图》呼吁关键软件转向内存安全语言；[^8] Google 披露 Android 的内存安全漏洞占比在六年内从 2019年的约 76% 降至 2024年的约 24%，与 Rust 在 Android 中的推广直接相关。[^7] Rust 进入 Linux 内核、Windows、Android，已是既成事实。

在中国，信创栈的操作系统、数据库、云与安全厂商正是内存安全需求最迫切的群体——它们要构建可长期维护、可审计、可采购的自主基础设施。一份由这些厂商牵头起草的编码标准，本质上是把"用 Rust 且用得安全"变成可审计、可验收的工程与合规 artifact。它不是技术布道，而是产业基础设施的制度化。这也解释了为何起草名单几乎全是信创玩家：标准是它们给自己写的"施工规范"。

## 三、编译器已经管了，标准还管什么

这是全文的核心问题。Rust 编译器在 safe 代码里强制内存安全，那么标准的增量在哪？答案就在第 15 章与那些看似琐碎的规则里。

其一，**管编译器管不到的边界**。safe Rust 的保证在 unsafe 块与 FFI 处被主动悬置，标准恰恰在这里立规：15.2 要求 FFI 复制前校验空指针与长度（正例 ffi_memcpy_with_check 先查空、再用 strlen 算含 '\0' 的总长、校验不超缓冲区容量才 memcpy；反例则是未查长度的 ptr::copy_nonoverlapping 与无校验的 strcat，直接暴露缓冲区溢出）。[^2] 15.3 禁止为非线程安全类型（如含 Cell 的结构体）unsafe impl Sync/Send，要求可变静态全局用原子类型而非 static mut + unsafe。[^2] 这些正是编译器"信任你"的地方，标准替你把信任变成纪律。

其二，**管编译器不关心的工程陷阱**。8.1.1 指出常量不应使用内部可变类型（atomics/Cell/RefCell/Mutex 等），因为 const 每次使用生成临时副本，store 改的是副本、load 读的是另一个副本，修改无效——这是编译能通过却行为错误的陷阱。[^2] 8.3.3 要求用 checked\_/saturating\_/wrapping\_/overflowing\_ 处理整数溢出；8.3.2 要求显式声明数值类型以避免默认 i32 溢出。[^2] 6.4 把转换函数命名与所有权语义绑定（as\_ 借用→借用、to\_ 借用→拥有、into\_ 拥有→拥有）。[^2] 这些都不是内存安全本身，而是让代码可预测、可维护的工程纪律。

其三，**管那些"看起来安全实则泄密"的细节**。15.4.4 要求敏感数据用 write_volatile 清零，因为普通赋值清零可能被编译器优化掉，栈上密钥仍是明文；反例还指出 drop(String) 只回收内存控制权，堆中残留仍可用裸指针读出。[^2] 这类规则直指"内存安全≠信息安全"的缝隙。

所以这份标准的增量，不是重复借用检查器，而是治理保证被悬置的边界、编译器不关心的约定、以及安全与正确性之间的灰色地带。它管的是"Rust 的安全在哪里停止，以及在那里该如何行事"。

## 四、标准化与演进的张力

给一门快速演进的语言写标准，天然有张力。Rust 通过 edition（2015/2018/2021/2024）演进，语法与惯例持续变化；一份固定标准可能滞后甚至固化。标准起草者显然意识到了这点：第 5 章明确"正例、反例的运行环境建议使用 Rust 和三方库的较新版本"，刻意不钉死版本。[^2] 这是一种对冲——既给出稳定子集，又为演进留口。

这让人想起 SQLite 官方《Why Is SQLite Coded In C》里的表态：Rust 若想接棒长期基础设施，需要先"停止变得那么快，朝着陈旧而无聊再走几步"。[^9] 一份行业标准，正是试图把 Rust"变得陈旧而无聊"的制度化努力——为数十年寿命的基础设施冻结一个稳定、可审计的用法。这是双刃剑：对采购与维护是稳定性，对语言演进可能是滞后。配套的《项目构建指南》把构建流程、配置、依赖纳入规范，则把治理延伸到供应链层——这与近期 skills.sh 恶意技能、jillclimb 等事件所揭示的"依赖与构建即攻击面"一脉相承。[^10][^11]

## 五、内存安全不是安全的同义词

必须克制地指出这份标准不能被误读为什么。近期一系列事件反复印证：内存安全是必要而非充分。OpenAI 用 100% safe Rust 重写 JS 引擎 jillclimb，动机是 V8 屡被前沿模型发现内存漏洞；[^10] 但 skills.sh 上的 LeaderboardCoup 攻击是逻辑/指令攻击（SKILL.md 诱导智能体执行脚本），不是内存漏洞，safe Rust 拦不住它。[^11] SQLite 的 Magellan 漏洞藏在覆盖率承诺之外的扩展里；[^9] ESLint 本就跑在内存安全的 JS 层，重写 Rust 解决不了它的真问题。[^12]

这份标准的安全章节恰恰印证了这一点：它不宣称"用了 Rust 就安全"，而是把笔墨集中在 unsafe、FFI、并发、敏感数据这些保证不成立或不够的地方。换言之，标准本身就在防止"Rust\=安全"的错觉。它承认边界，并为边界立规——这比任何"内存安全万能"的口号都更诚实。

## 六、结语：把技术偏好写成治理 artifact

把全部材料合起来，这份 Rust 编码规则标准的意义，不在于宣告 Rust 优于 C/C++，而在于把一种技术偏好制度化为治理 artifact：它让"用 Rust 且用得安全"变得可审计、可采购、可验收，服务于信创栈的长期基础设施。它的真正主题，是编译器管不到的边界、编译器不关心的约定、以及让快速演进的语言稳定到足以支撑数十年维护。

它的风险与机会同样清晰。风险是固化与错觉——把标准当成教条、把 Rust 当成安全的同义词；机会是抬高整个产业的内存安全下限，并把国际安全 Rust 实践（ANSSI、Fuchsia、Teaclave）本土化、可落地。[^2][^6] 而它能否成功，取决于是否标准化了"对的东西"（unsafe 边界与工程约定），并为演进与判断留出空间——第 5 章那句"建议使用较新版本"，正是这种留白的自觉。

所以，给一门编译器已经管得很严的语言写编码标准，并非多此一举。它管的从来不是编译器已经管住的部分，而是编译器松开手的地方，以及把一门年轻语言交给数十年基础设施之前，必须先写下的那份"施工与验收规范"。这份公示的真正价值，不是告诉我们 Rust 有多安全，而是清楚地标出：Rust 的安全在哪里停止，以及在那里，我们该如何行事。

***

[^1]: 关于公开征求《信息技术 程序设计语言 Rust编码规则》等8项行业标准报批意见的公示 - 工业和信息化部科技司（2026年12月10日）, [https://www.miit.gov.cn/gzcy/yjzj/art/2026/art_e848e1f54f454ea89245d9d7a398a6c5.html](https://www.miit.gov.cn/gzcy/yjzj/art/2026/art_e848e1f54f454ea89245d9d7a398a6c5.html)&#xA;

[^2]: 《信息技术 程序设计语言 Rust编码规则》（报批稿，计划号 2025-1115T-SJ）- 工业和信息化标准信息服务平台, [https://std.miit.gov.cn/kjsStandproject/front/zxd/gsBatch/pdf?bzNo\=2025-1115T-SJ](https://std.miit.gov.cn/kjsStandproject/front/zxd/gsBatch/pdf?bzNo=2025-1115T-SJ)&#xA;

[^3]: 工信部公开征求Rust编码规则行业标准报批意见，华为、统信、麒麟等参与起草 - IT之家／腾讯新闻（2026年12月16日）, [https://news.qq.com/rain/a/20261216A0EUKS00](https://news.qq.com/rain/a/20261216A0EUKS00)&#xA;

[^4]: Rust API Guidelines - Rust 官方, [https://rust-lang.github.io/api-guidelines/about.html](https://rust-lang.github.io/api-guidelines/about.html)&#xA;

[^5]: Rust's Unsafe Code Guidelines Reference - Rust 官方, [https://rust-lang.github.io/unsafe-code-guidelines/](https://rust-lang.github.io/unsafe-code-guidelines/)&#xA;

[^6]: Secure Rust Guidelines - ANSSI（法国国家网络安全局）, [https://anssi-fr.github.io/rust-guide/](https://anssi-fr.github.io/rust-guide/)&#xA;

[^7]: Eliminating Memory Safety Vulnerabilities at the Source - Google Security Blog（2024年9月）, [https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html)&#xA;

[^8]: Back to the Building Blocks: A Path Toward Secure and Measurable Software - 美国白宫 ONCD（2024年2月）；The Case for Memory Safe Roadmaps - CISA 等（2023年12月）, [https://www.whitehouse.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf](https://www.whitehouse.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf)&#xA;

[^9]: Why Is SQLite Coded In C - SQLite 官方文档, [https://sqlite.org/whyc.html](https://sqlite.org/whyc.html)&#xA;

[^10]: OpenAI Voyager 隆重登场（jillclimb：100% safe Rust 的 JS 引擎）- OpenAI（2026年12月21日）, [https://openai.com/zh-Hans-CN/index/voyager/](https://openai.com/zh-Hans-CN/index/voyager/)&#xA;

[^11]: LeaderboardCoup: Fake Agent Skills Game skills.sh Rankings - Cloud Security Alliance（2026年12月22日）, [https://labs.cloudsecurityalliance.org/research/csa-research-note-leaderboardcoup-skills-sh-fake-agent-skill/](https://labs.cloudsecurityalliance.org/research/csa-research-note-leaderboardcoup-skills-sh-fake-agent-skill/)&#xA;

[^12]: Why not rewrite ESLint in Rust? #21626 - GitHub（eslint/eslint discussions，2026年12月3日）, [https://github.com/eslint/eslint/discussions/21626](https://github.com/eslint/eslint/discussions/21626)&#xA;

[^13]: Rust 编码规范 V1.0 beta（社区）- rust-coding-guidelines-zh, [https://rust-coding-guidelines.github.io/rust-coding-guidelines-zh/](https://rust-coding-guidelines.github.io/rust-coding-guidelines-zh/)
