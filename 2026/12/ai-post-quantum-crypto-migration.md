---
title: "AI 摸到互联网的锁芯：后量子密码大迁移"
description: "AI 模型发现密码学数学弱点，NSA 要求立即加速后量子迁移。本文解释后量子密码是什么、为何没有立即威胁却要立即行动，以及 Cloudflare 与科技巨头的迁移路径。"
date: 2026-12-07T07:43:40.987Z
updated: 2026-12-28T02:59:12.365Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "格密码, AI安全, NSA, 后量子密码, 密码学"
canonical: "https://feelindog.cn/news/ai-post-quantum-crypto-migration"
contentType: "opinion"
aiAssisted: false
sources: []
---

# AI 摸到互联网的锁芯：后量子密码大迁移

> 2026 年 12 月，Anthropic 与 OpenAI 披露未发布模型发现经典密码数学弱点，美国政府要求立即加速后量子迁移。文章梳理这一周发生了什么、为何没有立即威胁仍要立即行动，以及加密与认证迁移的不对称难题。

> AI 摸到了互联网的锁芯：后量子密码大迁移的「是什么、为什么、怎么做」

2026 年 12 月的第一周，密码学世界经历了一个罕见的星期：两家 AI 公司、三个美国政府机构、九家科技巨头、一家为海量网站提供防护的基础设施公司，接连发表声明，指向同一件事——**保护互联网的那些数学锁**。市场反应比技术圈更快，比特币等加密货币出现了一波恐慌性抛售[^6]。

但如果你只从这篇文章里带走一句话，应该是各方反复强调的那个结论：**你的加密数据仍然安全，没有任何已部署的密码系统被公开攻破**[^1][^11]。

于是问题变得有趣起来：既然没有立即威胁，为什么 NSA 要求「立即行动」？为什么 Cloudflare 把自己的全面后量子时间表提前了两年？为什么 Anthropic 和 OpenAI 把内部迁移计划压缩到 2027 年上半年？

这篇文章试着把这件事想清楚。我们按三个问题展开：**到底是什么（是什么）、为什么「没有立即威胁」却要「立即行动」（为什么）、以及普通人、开发者和组织各自该怎么办（怎么做）**。

***

## 一、是什么：一周之内，到底发生了什么

### 1. 先认识互联网上的两把锁

打开一个 `https` 网站时，背后其实在做两件事：**加密**——把内容锁起来，让线路上的偷听者看不懂；**认证**——确认对面真的是那个网站，而不是冒充者。

加密的主力是 AES 这类对称加密：双方用同一把钥匙，又快又结实。麻烦在于，两个素未谋面的人，怎么在一条可能被偷听的线路上商量出这把钥匙？这就要靠第二把锁：**公钥密码**，代表是 RSA 和椭圆曲线（ECC）。

公钥密码的安全性建立在几道「单向」数学题上：把两个大质数乘起来很容易，把乘积分解回那两个质数却极难（RSA）；在椭圆曲线上做「乘法」很容易，反着推回去却极难（ECC）。难到什么程度？用今天的超算去算，需要的时间比宇宙年龄还长。

但 1994 年，Peter Shor 证明了一件事：**足够大的量子计算机可以在多项式时间内解出这两道题**。也就是说，RSA 和 ECC 的「难」只是对经典计算机而言的；面对量子计算机，它们像纸糊的门。（对称加密处境好得多：Grover 算法只提供平方根级别的加速，把密钥长度翻倍就能应对。）

于是有了**后量子密码（Post-Quantum Cryptography, PQC）**：换一批量子计算机也算不动的数学题。目前的主流选择是「格」（lattice）——高维空间里整齐排列的点阵，在几百上千维的空间里找离目标最近的格点、或找一根最短的向量，难到经典和量子计算机都抓瞎。它最直观的版本叫「带误差学习」（LWE）：给你一堆线性方程，每个方程都悄悄加了一点随机误差，让你反推未知数——没有误差时这是中学消元法，加了误差就成了世界级难题。

经过近十年的公开征集与评审，NIST 在 2024 年 8 月敲定了首批三个后量子标准：**ML-KEM**（密钥封装，FIPS 203）、**ML-DSA**（签名，FIPS 204）、**SLH-DSA**（基于哈希的签名，FIPS 205），2025 年 3 月又选了基于纠错码的 HQC 作备份[^7][^8]。前两者都建立在「结构化格」上——给格加上代数结构，让密钥更小、算得更快。**记住「结构」这个词，它是这次故事的主角。**

### 2. 事件一：四篇论文与一个「银河系算法」

2026 年 11 月 30 日，Anthropic 发布了四篇关于格密码的论文，附带用 Lean 4 写成的机器可验证形式化证明，结果由其内部一个未发布的研究模型发现[^1][^8]。主论文标题很长，关键词只有三个：**Galactic（银河系级的）、quasi-polynomial（准多项式）、quantum algorithms（量子算法）**。

它说的是：对某些结构化格问题（Module-LWE 和 Module-SIS，正是 ML-KEM 和 ML-DSA 的数学地基），存在一种「准多项式时间」的量子算法。

为什么这是大事？几十年来，这些问题最好的攻击都是**指数时间**的——输入大一点，耗时爆炸式增长。而「准多项式」介于多项式和指数之间，更接近「温和增长」那一端。从指数到准多项式，是复杂度意义上的质变：它意味着在渐近意义上，结构化格不再「量子难」。量子计算理论家 Scott Aaronson 的第一反应是震惊，他甚至公开质疑当年的设计选择：为什么非要带代数结构的格，而不接受更大的密钥、换更「朴素」也更稳的格问题[^9]？

**但先别慌，这个算法有三个「硬伤」：**

**第一，它需要一台不存在的量子计算机。** Cloudflare 评估，直接实现至少需要数十亿个逻辑量子比特，而今天的量子计算机只有数千个量子比特的量级。讽刺的是，攻破 RSA/ECC 所需的量子资源反而少得多——量子计算机几乎肯定会先攻破经典密码，才轮得到威胁格[^1]。

**第二，常数大到「银河系级」。** 论文自己举了个例子：对秩 1024 的格，算法的一步就要准备约 2^840 份量子态副本——而可观测宇宙的原子总数大约只有 2^266 个[^10]。这种「理论上更快、但只有输入大得像银河系时才更快」的算法，行话就叫 **galactic algorithm**，论文标题相当诚实地自嘲了这一点。

**第三，它「挑软柿子捏」。** 新算法利用的是结构化格里「大块」的内部结构：环维度 n 越大它越占便宜，但对模块秩 r 却是指数级困难。而 NIST 的实际标准恰好反着来——n 固定为 256，靠增加秩 r 提升安全级别[^8]。所以对真实部署的参数，新攻击不但不实用，反而比已有的经典攻击慢得多：Cloudflare 根据论文估算，攻击 ML-DSA 需要约 2^x 次运算，x 超过 1000，而设计安全目标「才」2^128[^1]。

同一天，由 21 位独立密码学家组成的「密码学事件评审组」（CIRG）发布初步评估：这一攻击远不足以动摇 ML-KEM 和 ML-DSA[^11]。Anthropic 自己也明确：结果对今天的安全系统没有实际影响，它仍认为 ML-KEM 和 ML-DSA 是「现有最强的两个公钥算法」；一个容易被忽略的细节是，**另外三篇伴随论文反而加固了非结构化格的理论基础**[^8][^10]。

但 Anthropic 也留了一句诚实的话：这一结果降低了它对结构化格的「长期信心」，是一个「未来可能发现弱点」的有限信号；评审组同样提醒，合理预期这个攻击近期会被改进，关键问题是改进能否真正拉低攻击 NIST 标准参数的成本[^10]。

一句话总结：**这是密码分析学的重大理论进展，不是一次实际攻击。锁没有被撬开，但有人证明了锁的设计原理上存在一条过去认为不存在的裂缝。**

### 3. 事件二：没有公开的发现

如果说格论文是「有惊无险的学术地震」，真正让政府出手的是另一件**尚未公开细节**的事。

2026 年 12 月 2 日，白宫国家网络总监办公室（ONCD）、NSA、CISA 发表联合声明：最新一代前沿模型（声明使用「超级智能/SI」一词）展示了解决数学中一些最复杂、此前未解问题的能力；美国公司已向政府披露了「影响当前使用的部分密码系统安全性」的发现；当前评估是这些进展「不构成立即且广泛的威胁」，但产业与政府必须「迅速升级数字基础设施」[^4]。同一天，NSA 单独向国家安全系统（NSS）的运营者发出建议，要求「立即加速」向后量子密码过渡，并附上六步行动指南[^5]。

12 月 5 日，Anthropic 和 OpenAI 的联合声明补上了关键拼图：两家公司的研究人员在测试**未发布模型**时，**各自独立**发现了保护互联网的部分密码的弱点；这些弱点在底层数学里，**一直存在**；它们**不影响 NIST 后量子标准**，也**与前述格论文无关**；两公司已第一时间报告政府并协商披露时机；它们限制了发现的访问权限、收紧了最强模型的安全管控，**不公开方法与具体发现时间线**；两家公司把自身系统的后量子迁移从「几年后」提前到 **2027 年上半年**，关键系统更早[^3]。

**注意区分：这是两件事。** 格论文是针对后量子算法的理论量子攻击，已公开、有证明；未公开的发现，综合声明措辞与各方解读，指向的是仍在广泛使用的**经典密码（RSA/ECC）**，且没有技术细节公开——GitGuardian 的分析说得直白：前者需要量子计算机，后者很可能不需要[^12]。

信息真空很快被谣言和情绪填满。Cloudflare CEO Matthew Prince 在 X 上暗示应假设「任何使用 RSA 或椭圆曲线的东西」都可能受影响，又在一条后来删除的回复里，对「RSA-2048 是否被破解」说了句「有比那更糟的东西」——随后加密货币出现抛售[^6]。但 Keyfactor 强调：NSA 和联合声明都没说具体哪些算法受影响，公开报道也**没有确立 RSA-2048 被攻破**[^11]。社会学家 Zeynep Tufekci 称这场恐慌是「一个可能套着一个可能再套着一个可能的平方」，同时呼吁行业建立问责、标准、监测与责任机制[^6]。

写这类事件，最重要的是把「已确认」和「推测」分开：

* **已确认**：AI 模型发现了密码学数学弱点；政府评估无立即广泛威胁；各方在加速迁移。
* **未确认**：具体哪些算法、弱点把安全性削弱了多少、何时可能被实际利用。

### 4. 把时间线拼起来

| 时间               | 事件                                                                             |
| ---------------- | ------------------------------------------------------------------------------ |
| 2026 年 11 月中旬    | Anthropic 预告重大密码分析发现，谣言在社区发酵数周[^9]                                             |
| 2026 年 11 月 30 日 | 四篇格论文 + Lean 4 证明发布；CIRG 21 位密码学家同日评估[^1][^11]                                 |
| 2026 年 12 月 1 日  | Cloudflare 发文《后量子密码仍然安全》[^1]                                                   |
| 2026 年 12 月 2 日  | ONCD/NSA/CISA 联合声明；NSA 建议 NSS 立即加速；英国 NCSC 表态；九家科技公司联合支持政府指引[^4][^5][^11][^13] |
| 2026 年 12 月 3 日  | Cloudflare 宣布「量子跃迁计划」：全面后量子目标从 2029 年提前到 2027 年[^2]                            |
| 2026 年 12 月 5 日  | Anthropic 与 OpenAI 联合声明：未发布模型发现密码数学弱点，自身迁移提前至 2027 上半年[^3]                     |

而且这不是孤立事件。早在 2026 年 7 月，Anthropic 就公布过用 Claude Mythos Preview 做的研究：模型用约 60 小时的工作，改进了对 NIST 附加签名征集第三轮候选 **HAWK** 的最佳攻击，把有效密钥强度砍半（HAWK-256 的攻击成本从 2^64 降到 2^38），还给出了对减轮 AES 的改进攻击；HAWK 随后退出了 NIST 流程[^8][^14]。再往前，2026 年 6 月 22 日，美国总统已签署第 14412 号行政令《保护国家免受先进密码攻击》，为联邦高价值系统设定硬期限：2030 年底前完成后量子密钥建立、2031 年前完成数字签名迁移[^15][^16]。

换句话说：**AI 辅助密码分析已经持续出成果半年了，政府的迁移机器也早已启动——这一周的声明，是把油门踩到底。**

***

## 二、为什么：没有立即威胁，为什么要立即行动

### 1. 「时间胶囊」攻击：今天的密文，明天的明文

最反直觉的一点：量子计算机还没造出来，为什么今天的数据已经有风险？

因为攻击者可以**「先收集，后解密」**（harvest now, decrypt later）：把今天的加密流量录下来囤进仓库，等足够大的量子计算机问世再拆开。对需要保密十年、二十年的数据——病历、商业合同、个人隐私——威胁不是未来时，是现在进行时。NSA 在建议里特意点明：对手已经在收集加密信息，等着有能力那天解密[^5]。

业内有个简单的判断方法（Mosca 不等式）：如果「数据需要保密的年数」加上「你完成迁移需要的年数」，大于「攻击者拥有破解能力的年数」，你就该动手了。而量子威胁本身也在逼近：Google 研究者 Craig Gidney 2019 年估算破解 RSA-2048 需要约 2000 万个含噪量子比特，2025 年 5 月他把这个数字降到**不足 100 万、耗时不到一周**[^17]。硬件还差得远，但「所需资源」这条曲线一直在快速下探。

### 2. 加密与认证的不对称：Cloudflare 为什么先加密、后认证，现在又踩油门

Cloudflare 的十年迁移路径，体现了一个非常清醒的优先级排序：

**加密保护「说了什么」，认证证明「在跟谁说」。** 对话可以被录音囤积，所以加密必须现在就换成后量子的；而「冒充服务器」是将来的行为——未来攻破认证，不会暴露过去的对话，所以认证可以晚一步，**只要在有人能攻破它之前完成就行**[^2]。

这就是为什么 Cloudflare 2016 年就开始投入、2019 年与 Google 实验后量子 TLS、2022 年起为客户网站启用后量子加密，如今 **73% 的人类流量已后量子加密**——但这些连接仍用经典证书证明身份[^1][^2]。

AI 改变了这个算盘的前提。「只要在有人能攻破之前完成」——问题是，AI 让「什么时候能被攻破」变得不可预测，而替换整个互联网的认证体系需要好几年。**当截止日期不可预测、而工期是固定的，唯一理性的选择就是立刻开工。** 这是 Cloudflare 把全面后量子目标从 2029 年提前到 2027 年的直接逻辑[^2]。

而认证迁移比加密难得多。加密只要两端支持新算法；认证牵扯整个 WebPKI：证书颁发机构、浏览器信任库、证书透明日志。体积问题是实打实的：ML-DSA-44 的签名 2420 字节，而常用的 ECDSA-P256 签名只有 64 字节；公钥 1312 字节对 64 字节。一次典型 TLS 握手要带 5 个签名和 2 个公钥，全换成后量子会多出几十 KB，明显拖慢网页[^18]。

Cloudflare 与 Google 的答案是**默克尔树证书（MTC）**：不再给每张证书单独签名，而是把证书批量登记进一棵默克尔树，CA 只对树头签名，树头通过带外渠道提前分发给浏览器；握手时服务器只需提供 1 个签名、1 个公钥和一条简短的「包含证明」。昂贵的后量子签名成本被摊薄到整批证书上，握手甚至可能比今天更小、更快。这套方案 2026 年已完成与 Chrome 的试点，2027 年初签发首批 MTC 证书，免费[^2][^18]。

### 3. 迁移是十年工程：73% 与 1% 的对照

还有一组数字对照很说明问题。Cloudflare 网络上 73% 的人类流量已后量子加密；但 GitGuardian 2026 年 11 月的统计显示，其扫描观测到的私钥中**不足 1% 是后量子的**——55% 是 RSA，45% 是 ECC[^12]。

前者是「新连接」，后者是「存量信任」。存量里有代码签名密钥、固件信任根、内部 CA、设备证书——NSA 特别提醒，固件签名和硬件信任根可能在设备整个生命周期内都无法更新，采购时不要求后量子，将来就得换硬件[^5]。

这就是为什么所有声明都在强调「现在」：不是因为锁明天就要被撬开，而是因为**换掉所有的锁需要十年，而你不知道撬锁工具什么时候到货**。前 NSA 网络安全总监 Rob Joyce 的概括很到位：「这是一次战略性的动员令，不是战术性的紧急状态。」[^10]

### 4. AI 是第二个压力源，而且没法写进日历

Keyfactor 的总结很精准：多年来安全团队一直在为一个相当清楚的过渡做准备——量子威胁有标准、有路线图、有截止日期。这一周改变的是，**AI 成了第二个压力源，而它难得多写进日历**[^11]。

量子威胁像一班有时刻表的列车（哪怕时刻表一直在修订）；AI 带来的数学发现像天气——你知道季节变了，但没法预报哪天落雷。

AI 到底改变了什么？Cloudflare 的判断值得反复咀嚼：**AI 不改变一个密码系统是否安全，它改变的是我们多快理解它的确切安全水平**[^1]。现代 AI 在某种意义上是「人类知识的聚合器」——没有人能读完所有数学和密码学论文，但 AI 可以；它把不同研究社区的想法连起来，发现那些一直存在却没人走过的路。HAWK 攻击就是典型：数学家早就证明「只要找到某种对称性就能攻击」，但没人知道 HAWK 的格里有没有那种对称性；模型用 60 小时找到了[^14]。

Cloudflare CEO Prince 的判断更激进：他怀疑「这还没完」，AI 会驱动更多数学发现，其中一些会让难题变容易得多；历史可能把这场行业努力记为「后 AI 密码学」的准备，而非「后量子密码学」；他预计接下来是「两年相当吓人的披露」[^19]。

无论是否同意这个预测，它指出了一个结构性变化：**密码分析正在从「人类做的慢科学」变成「人机协作的快科学」**。防守方的优势——比攻击者更早发现弱点、争取修补时间——取决于负责任的披露流程能不能跟上。

### 5. 为什么「被攻击」反而是好事：密码学的信任模型

这里有个更深的疑问：AI 不断找弱点，密码学还值得信任吗？

Anthropic 和 OpenAI 的联合声明里有句话，可以当作整个学科的注脚：**系统通过反复被尝试攻破而赢得信任**[^3]。

密码学的信任从来不是「证明它不可破」，而是「全世界最聪明的人反复尝试破了几十年都没破」。RSA 的信心来自四十多年的公开分析，AES 的信心来自 2001 年以来的无数攻击。NIST 的标准化流程本身就是设计来招攻击的：上一轮征集中，候选算法 SIKE 在一台笔记本上一小时被完全攻破；这一轮 HAWK 被 AI 砍半强度后退出[^14]。**这些不是体系的失败，而是体系在起作用。** 从这个角度看，AI 加入攻击方，是在给信任体系做前所未有的高强度压力测试。

但硬币还有另一面，Aaronson 的不安值得认真对待：他不愿意看到安全性只靠「常数大得离谱」，而不是靠「问题本身随参数指数变难」——因为天文数字的常数，经常被天文数字地改进[^9]。结构化格的新攻击恰好就是这个处境：对实际使用的参数，它被银河系级的常数挡住；但常数可以优化，算法可以改进。这也是为什么 Anthropic 诚实地下调了「长期信心」，为什么评审组的建议里包括「选能支持的最高安全级别」「用跨数学基础的混合」「设计能快速换算法的系统」[^10]。

多样性本身就是保险：基于哈希的 SLH-DSA、基于纠错码的 HQC、非结构化格的 FrodoKEM，都不依赖这次被攻击的代数结构[^8]。不把鸡蛋放在一个篮子里——这句老话在密码学里从没这么具体过。

### 6. 透明度的两难：公开，还是不公开

这次事件最有争议的，其实不是数学，而是披露方式。

格论文在发布前经历了数周的「公开的秘密」：Anthropic 向部分专家做了通报，谣言在社区蔓延，甚至有人发推公开论文标题的哈希值来「证明我知道」——结果被人用 AI 猜出了标题。Aaronson 复盘的教训很直白：**要么立即公开全部细节（在没有迫在眉睫风险时），要么只通报极少数（比如最多三位）宣誓绝对保密的专家；最糟的是让突破成为流传数周的公开秘密，还指望所有人守口如瓶**[^9]。信息真空被谣言、恐慌和抛售填满——这次大家都看到了代价。

而未公开的发现走的是另一条路：Anthropic 和 OpenAI 明确不公布方法与时间线，并收紧模型管控，防止模型被用来开发针对广泛使用密码的新攻击。它们引用图灵奖得主 Shafi Goldwasser 的话作为理由：**放慢合法研究，并不能阻止对手做出类似发现**——所以正确的做法不是停止研究，而是让防守方先跑起来。声明里还有一句现实的提醒：美国的实验室不是世界上唯一的实验室[^3]。

这两种立场之间有真实的张力：公开赢得信任、加速修补，但也可能给攻击者递工具；保密为防守争取时间，却制造谣言、缺乏问责。目前还没有标准答案。但可以确定的是：当 AI 能「把几十年的数学研究压缩到几周内发生」（Aaronson 语），传统上按人类研究节奏设计的披露制度，本身也需要重新设计[^9]。

***

## 三、怎么做：从普通人到工程师的行动清单

### 1. 给普通人：不恐慌，但要更新

先说结论：没有任何已部署的密码系统被公开攻破，你的银行、聊天、浏览没有面临迫在眉睫的危险。不要基于恐慌做决定（包括投资决策），警惕借恐慌营销的钓鱼。

你能做的很简单：**保持浏览器、操作系统、应用更新**。你可能没意识到，自己大概率已经在用后量子保护了——Chrome 自 131 版（2024 年 11 月）起默认启用 X25519MLKEM768 混合密钥交换，OpenSSH 10、OpenSSL 3.5 与新版主流浏览器也已默认启用[^21][^22]。「混合」的设计很贴心：把经典算法和后量子算法拼成一把钥匙，**只要其中一个安全，整体就安全**——经典那半防新算法出意外弱点，后量子那半防未来的量子计算机。

### 2. 给站长和开发者：今天就能动手

如果你运营网站，尤其是挂在 Cloudflare 后面的站点，迁移门槛比想象中低得多[^2]：

* **访客到边缘**：Cloudflare 自 2022 年起默认启用后量子加密，无需配置；仪表盘可看你的域名后量子流量占比。
* **边缘到源站**：已支持后量子加密与基于私有 CA 的后量子认证；源站没准备好，就把它放进 Cloudflare Tunnel，隧道今天就跑在后量子加密上。
* **管理访问**：Access for Infrastructure 的 SSH 支持后量子加密，客户端证书支持在路上；企业网络（Cloudflare One）在所有出入口（含 IPsec）支持后量子密钥协商。
* **自己的服务器**：升级到 OpenSSL 3.5+、OpenSSH 10+，启用 TLS 1.3 与混合密钥交换，别把旧默认配置留在那里[^22]。

两条原则比任何具体配置都重要：**不要自己发明密码学，用标准实现**；**把「算法可换」当成设计目标**——密钥和签名旁边记录算法、算法选择做成配置、有一套测试过的密钥轮换流程。

### 3. 给组织：NSA 的六步与 Keyfactor 的四问

NSA 的行动指南按「最快见效、覆盖面最广」排序，值得直接抄作业[^20]：

1. **盘点**：枚举所有用密码的系统（TLS、IPsec、SSH、PKI、代码签名、Wi-Fi、身份凭证），记录算法、负责人、版本，标记需要长期保护的数据。
2. **TLS 1.3**：升级服务器与负载均衡，启用后量子或混合密钥交换，移除弱曲线与废弃的 DH 组。
3. **后量子 CA 与信任根**：自建或推动供应商。
4. **证书、PKI、代码签名**：替换废弃算法的证书，重签软件/固件/更新包，清理旧信任锚。
5. **软件固件升级**：很多后量子能力已在供应商更新里，升级并启用即可；无法升级的产品联系供应商评估。
6. **隔离与监测改不动的系统**：网段隔离、限制路径、部署针对流量中弱密码的实时检测，纳入整改计划。

Keyfactor 在此之上补了一层「业务视角」：密码敏捷性（crypto-agility）是技术能力，密码韧性（cryptographic resilience）是业务结果——前者是安全带，后者是防撞系统。给 CIO 的四个问题：我知道密码在哪里吗？我知道它保护什么数据吗？换掉它要付出什么？怎么换才不中断业务[^11]？

合规时间表方面：美国 EO 14412 要求联邦高价值系统 2030 年底前完成后量子密钥建立、2031 年前完成签名迁移；英国 NCSC 要求最高优先级行动在 2031 年 1 月 1 日前完成[^11][^15][^16]。即使你不受这些强制约束，它们也是最好的排期参考——因为监管已经替你算过「迁移需要多久」这道题。

### 4. 更长远的姿势：把「换锁」练成肌肉记忆

如果这次事件只留下一个行动项，那不应该是「换成 ML-KEM」（虽然你应该换），而是：**在 AI 加速密码分析的时代，任何具体算法都可能需要被换掉，而「能换算法」这件事比任何算法都更持久。**

具体说：用能容忍的最高安全参数；优先跨数学基础的混合方案；保持算法多样性（关注 HQC、FN-DSA 与第三轮签名候选的标准化进展）；把密码升级当成常态运维，而不是十年一次的大项目[^8][^10]。PQShield 有句话说得好：新攻击对密码学是好消息——每一个公开的攻击都在磨利我们对安全边界的理解。前提是，你的系统消化得动这些新理解。

***

## 结语：信任是动词

回到开头那个悖论：没有立即威胁，却要立即行动。

现在答案清楚了。因为密码学的安全从来不是一个状态，而是一个过程——一个「攻击」与「防守 + 迁移」之间的动态平衡。AI 改变的不是平衡本身，而是两边变化的速率。当攻击方的时钟被拨快，防守方的时钟也必须拨快。这一周的密集声明，本质上是防守方在集体对表。

对普通人，这是一次更新软件的提醒；对工程师，这是一份盘点清单、一次配置升级、一条设计原则；对整个行业，这可能是一场长达十年的基础设施更换的起点。而对所有关注技术的人，这是一个难得的观察窗口：我们正在亲眼看到，人类如何回应自己造出的工具带来的根本性挑战——不是靠恐慌，也不是靠瘫痪，而是靠标准、证明、路线图和可执行的清单。

锁还没有被撬开。但 locksmith 换了——它更快、不睡觉、能读完所有关于锁的论文。最好的回应，不是祈祷锁足够结实，而是把换锁变成日常技能。

***

### 参考来源

[^1]: Post-quantum cryptography is still safe - Cloudflare Blog, [https://blog.cloudflare.com/pq-is-still-safe/](https://blog.cloudflare.com/pq-is-still-safe/)&#xA;

[^2]: Project Quantum Leap: Cloudflare will be fully post-quantum in 2027 - Cloudflare Blog, [https://blog.cloudflare.com/project-quantum-leap/](https://blog.cloudflare.com/project-quantum-leap/)&#xA;

[^3]: Joint statement from Anthropic and OpenAI on recent advances in cryptography - Anthropic, [https://www.anthropic.com/news/joint-statement-cryptography](https://www.anthropic.com/news/joint-statement-cryptography)&#xA;

[^4]: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities - NSA（ONCD/NSA/CISA 联合声明）, [https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)&#xA;

[^5]: NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems - NSA, [https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)&#xA;

[^6]: OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat' - TechCrunch, [https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)&#xA;

[^7]: NIST Releases First 3 Finalized Post-Quantum Encryption Standards - NIST, [https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)&#xA;

[^8]: Did Anthropic break PQC? No, far from it, and here is why - PQShield, [https://pqshield.com/publications/did-anthropic-break-pqc-no-far-from-it-and-here-is-why/](https://pqshield.com/publications/did-anthropic-break-pqc-no-far-from-it-and-here-is-why/)&#xA;

[^9]: Now It Can Be Told - Shtetl-Optimized（Scott Aaronson）, [https://scottaaronson.blog/?p\=10405](https://scottaaronson.blog/?p=10405)&#xA;

[^10]: Anthropic lattice cryptography FAQ: what the ML-KEM papers mean for post-quantum security - Tenable, [https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security](https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security)&#xA;

[^11]: Did AI break encryption? What we said and what to do next - Keyfactor, [https://www.keyfactor.com/blog/did-ai-break-encryption-what-we-said-and-what-to-do-next/](https://www.keyfactor.com/blog/did-ai-break-encryption-what-we-said-and-what-to-do-next/)&#xA;

[^12]: Post-Quantum Cryptography After Anthropic and the NSA - GitGuardian Blog, [https://blog.gitguardian.com/post-quantum-cryptography-anthropic-nsa/](https://blog.gitguardian.com/post-quantum-cryptography-anthropic-nsa/)&#xA;

[^13]: Joint statement on transition to post-quantum cryptography - Anthropic, [https://www.anthropic.com/news/joint-statement-post-quantum-cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)&#xA;

[^14]: Discovering cryptographic weaknesses with Claude - Anthropic, [https://www.anthropic.com/research/discovering-cryptographic-weaknesses](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)&#xA;

[^15]: Securing the Nation Against Advanced Cryptographic Attacks（Executive Order 14412）- The White House, [https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)&#xA;

[^16]: Post-Quantum Cryptography: What the NSA Advisory Means - Bitsight, [https://www.bitsight.com/blog/what-the-nsa-post-quantum-pqc-advisory-means-for-security-teams](https://www.bitsight.com/blog/what-the-nsa-post-quantum-pqc-advisory-means-for-security-teams)&#xA;

[^17]: How to factor 2048 bit RSA integers with less than a million noisy qubits - arXiv（Craig Gidney）, [https://arxiv.org/abs/2505.15917](https://arxiv.org/abs/2505.15917)&#xA;

[^18]: Keeping the Internet fast and secure - introducing Merkle Tree Certificates - Cloudflare Blog, [https://blog.cloudflare.com/bootstrap-mtc/](https://blog.cloudflare.com/bootstrap-mtc/)&#xA;

[^19]: Cloudflare moves its full post-quantum switch forward two years to 2027 - The Next Web, [https://thenextweb.com/news/cloudflare-post-quantum-2027-project-quantum-leap](https://thenextweb.com/news/cloudflare-post-quantum-2027-project-quantum-leap)&#xA;

[^20]: Immediate Actions to Push Toward Post-Quantum（CSA）- NSA, [https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)&#xA;

[^21]: What is ML-KEM? Post-quantum key exchange explained - SecRIA, [https://secria.me/glossary/ml-kem/](https://secria.me/glossary/ml-kem/)&#xA;

[^22]: How to move RSA and ECC encryption into the PAIC and PQC era, and why? - OVHcloud Blog, [https://blog.ovhcloud.com/en/posts/rsa-ecc-switch-paic-encryption/](https://blog.ovhcloud.com/en/posts/rsa-ecc-switch-paic-encryption/)
