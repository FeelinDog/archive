---
title: "Anthropic格密码研究不威胁后量子加密安全"
description: "Anthropic发布基于格密码学的数学论文与Lean形式化，提出理论量子求解器。Cloudflare分析称该研究纯属理论，需数十亿量子比特且复杂度指数级，不影响ML-KEM和ML-DSA部署安全，后量子迁移继续推进。"
date: 2026-12-02T01:31:08.159Z
updated: 2026-12-09T06:21:22.521Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "格密码, 形式化证明, 后量子密码, Anthropic, AI科研"
canonical: "https://feelindog.cn/news/anthropic-lattice-crypto-post-quantum-safety"
contentType: "curated"
aiAssisted: false
sources: [{"title":"Post-quantum cryptography is still safe","url":"https://blog.cloudflare.com/pq-is-still-safe/","publisher":"cloudflare","accessedAt":"2026-12-01"}]
---

# Anthropic格密码研究不威胁后量子加密安全

> Anthropic发表四篇基于格密码学的数学论文及Lean形式化，提出针对Module-LWE与Module-SIS的理论量子算法。Cloudflare分析指出，该攻击需要数十亿逻辑量子比特且运行复杂度呈指数级，远超现实资源，不影响ML-KEM与ML-DSA部署安全性，73%人类流量仍受后量子加密保护。

On November 30, [<u>Anthropic published</u>](https://github.com/anthropics/formal-math/tree/main/lattices) four math papers about [<u>lattice-based cryptography</u>](https://blog.cloudflare.com/lattice-crypto-primer/)<u>,</u> along with their Lean formalization. The main paper uncovers new strategies that may help tackle the lattice-based math problems that underpin widely used post-quantum cryptography algorithms, ML-DSA and ML-KEM. This research is purely theoretical, and does not impact the security of deployed cryptosystems. Your encrypted data and Internet connections are still safe, and so is your infrastructure protected by Cloudflare.
11 月 30 日，Anthropic 发表了四篇关于基于格的密码学的数学论文，以及这些论文的 Lean 形式化。主论文揭示了新的策略，可能有助于解决支撑广泛使用的后量子密码算法 ML-DSA 和 ML-KEM 的基于格的数学问题。这项研究纯属理论性质，不会影响已部署密码系统的安全性。你的加密数据和互联网连接仍然安全，受 Cloudflare 保护的基础设施也同样安全。

We remain committed to [<u>swiftly upgrading</u>](https://blog.cloudflare.com/post-quantum-roadmap/) the Internet to post-quantum cryptography: we began our [<u>migration</u>](https://blog.cloudflare.com/towards-post-quantum-cryptography-in-tls/) in 2019, enabled post-quantum encryption for [<u>all websites</u>](https://blog.cloudflare.com/post-quantum-for-all/) and APIs in 2022, and as of the date of this post, [<u>73% of human traffic</u>](https://radar.cloudflare.com/post-quantum?cf_page=pq-is-still-safe%2F) to Cloudflare is post-quantum encrypted.
我们始终致力于迅速将互联网升级到后量子密码学：我们于 2019 年开始迁移，2022 年为所有网站和 API 启用了后量子加密，截至本文发布之日，Cloudflare 上 73%的人类流量已采用后量子加密。



Anthropic’s research comes amidst a flurry of rumors around the reliability of virtually all cryptography we depend on, from RSA to elliptic curve cryptography to lattices. However, nothing indicates a practical threat. Anthropic's cryptanalysis work is part of a longstanding tradition of research that strengthens confidence in cryptographic systems.
Anthropic 的这项研究正值围绕我们赖以使用的几乎所有密码学（从 RSA 到椭圆曲线密码学再到格密码）可靠性的谣言四起之际。然而，没有任何迹象表明存在实际威胁。Anthropic 的密码分析工作是长期研究传统的一部分，这类研究增强了对密码系统的信心。

AI-assisted research accelerates the rate at which we find attacks. New, AI-assisted methods in cryptographic research, when paired with responsible disclosure, helps the industry find and address potential risks faster than malicious actors.
AI 辅助研究加快了我们发现攻击的速度。密码学研究中的新型 AI 辅助方法，配合负责任的披露，有助于业界比恶意行为者更快地发现和应对潜在风险。

In today’s post, we’ll dig into what we know so far about the results and explain why we remain confident that the core mathematical techniques behind lattice-based, post-quantum cryptography standards remain robust. 
在今天的文章中，我们将深入探讨目前对相关结果的了解，并解释为什么我们仍然确信，基于格的抗量子密码标准背后的核心数学技术依然稳健。

[Copy link](https://blog.cloudflare.com/pq-is-still-safe/#the-main-result-theoretical-quantum-solvers-of-lattice-problems)The main result: theoretical quantum solvers of lattice problems 
主要结果：格问题的理论量子求解器
----------------

Anthropic's research describes quantum algorithms for solving problems behind the ML-KEM encryption and ML-DSA signature scheme’s security, namely Module-LWE ([<u>learning with errors</u>](https://en.wikipedia.org/wiki/Learning_with_errors)) and Module-SIS ([<u>short integer solutions</u>](https://en.wikipedia.org/wiki/Short_integer_solution_problem)). These are computational problems over math structures called lattices, which you can learn more about [<u>in our beginner’s guide</u>](https://blog.cloudflare.com/lattice-crypto-primer/). An efficient solver for Module-LWE or Module-SIS would undermine ML-DSA’s security, while ML-KEM only relies on Module-LWE.
Anthropic 的研究描述了用于求解 ML-KEM 加密和 ML-DSA 签名方案安全性背后问题的量子算法，即 Module-LWE（带误差学习）和 Module-SIS（短整数解）。这些是定义在称为格（lattice）的数学结构上的计算问题，你可以在我们的入门指南中了解更多相关内容。一个高效的 Module-LWE 或 Module-SIS 求解器会削弱 ML-DSA 的安全性，而 ML-KEM 仅依赖于 Module-LWE。

Anthropic’s research tackles the core lattice problems that mathematicians and cryptographers have been studying for decades. But there are two things that make these quantum attacks impractical, and of little relevance from a risk perspective.
Anthropic 的研究针对的是数学家和密码学家数十年来一直在研究的核心格问题。但有两个因素使这些量子攻击不切实际，从风险角度来看也几乎无关紧要。

First, *the* **hardware** does not exist. The algorithms require a quantum computer of humongous size, with at least billions of logical quantum bits (qubits) for a straightforward implementation. In comparison, today’s quantum computers have of the order of thousands of qubits, and a 10× to 100× scaling is necessary to break classical cryptography. Which means quantum computers are far more likely to break elliptic curves and RSA before lattices.
首先，硬件并不存在。这些算法需要一台规模极其庞大的量子计算机，仅直接实现就至少需要数十亿个逻辑量子比特（qubit）。相比之下，当今的量子计算机只有数千个量子比特的量级，而攻破经典密码学需要 10 倍到 100 倍的规模扩展。这意味着量子计算机攻破椭圆曲线和 RSA 的可能性远高于攻破格密码。

Second, the computational **runtime** is difficult to fathom. Although it appears somewhat efficient from a theoretical angle, the actual speed-up only materializes at a very large scale, or asymptotically, and is impractical for realistic instances. This is known as a *galactic algorithm*. In the present case, executing the algorithm on parameters deployed in practice would require more resources than are available in our galaxy. It isn’t even really quasi-polynomial, but exponential, when scaling up the security level of ML-KEM and ML-DSA.
其次，计算运行时间难以估量。尽管从理论角度看它似乎有些高效，但实际的加速只有在非常大的规模下或渐近意义上才会体现出来，对于现实中的实例并不实用。这被称为银河算法。在当前情况下，在实际部署的参数上执行该算法所需的资源将超过我们银河系中可用的资源。当提升 ML-KEM 和 ML-DSA 的安全级别时，它甚至并不是真正的准多项式，而是指数级的。

Specifically, attacking ML-DSA or ML-KEM using the new attack would be orders of magnitude slower than with the best known classical (non-quantum) attacks. Based on the paper’s estimates, the actual complexity to attack ML-DSA would be of the order of 2<sup>*x*</sup>, for values of *x* greater than a thousand, whereas the target security level is 2<sup>128</sup> for the smaller ML-DSA instance. 
具体而言，使用这种新攻击来攻击 ML-DSA 或 ML-KEM 会比使用已知最好的经典（非量子）攻击慢上几个数量级。根据该论文的估计，攻击 ML-DSA 的实际复杂度大约为 2 <sup>*x*</sup> ，其中 x 的值大于一千，而较小的 ML-DSA 实例的目标安全级别是 2 <sup>128</sup> 。

From a broader perspective, the results of this paper are exciting for their novel mathematical techniques, which apply techniques from different fields in a new context. It could mark the start of a wave of AI-assisted research into applying quantum algorithms towards  lattice problems, and may eventually drive implementation-level optimizations similar to the semi-autonomous advances [<u>on discrete logarithm</u>](https://ecdsa.fail/) circuits (the hard problem underlying elliptic curve cryptography).
从更广阔的视角来看，这篇论文的结果因其新颖的数学技术而令人兴奋，这些技术将来自不同领域的方法应用到了新的情境中。它可能标志着 AI 辅助研究浪潮的开端，即把量子算法应用于格问题，并最终可能推动实现层面的优化，类似于离散对数电路（椭圆曲线密码学背后的难题）上的半自主进展。

[Copy link](https://blog.cloudflare.com/pq-is-still-safe/#understanding-the-impact-of-ai-on-cryptography)Understanding the impact of AI on cryptography
理解 AI 对密码学的影响
-------------

One way to think of modern AI systems is as aggregators of human knowledge. From [<u>Navier-Stokes</u>](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_equations) to the [<u>Riemann Hypothesis</u>](https://en.wikipedia.org/wiki/Riemann_hypothesis), what we have seen AI do best is connect dots between different research communities. No human can read every math or cryptography paper, but AI can; and this will allow us to uncover ideas we didn't know were there.
可以将现代 AI 系统理解为人类知识的聚合器。从纳维-斯托克斯方程到黎曼猜想，我们看到 AI 最擅长的是在不同研究群体之间建立联系。没有人能读完每一篇数学或密码学论文，但 AI 可以；这将使我们能够发现此前未知的想法。

AI-assisted research will push the state of the art in cryptanalysis, improving known attacks and discovering new ones. Over time, more research reinforces the confidence in our  cryptosystems. But unlike in software security, the adage “it will get worse before it gets better” may not apply.
AI 辅助研究将推动密码分析领域的最先进水平，改进已知攻击并发现新的攻击。随着时间推移，更多研究将增强我们对密码系统的信心。但与软件安全不同，“情况会先恶化再好转”这句老话可能并不适用。

We believe there *are* computationally hard problems that we can rely on to build cryptography out of reach by any attacker, quantum or not. In particular, Anthropic's results don't indicate a fundamental flaw in ML-KEM or ML-DSA. AI-assisted cryptanalysis may shave off a bit of security, but standards are deliberately chosen with security margins to withstand the test of time and improved attacks. If a cryptosystem is fundamentally secure, no AI or quantum computer will ever break it.
我们相信，存在一些计算上困难的问题，我们可以依托它们来构建任何攻击者——无论是否拥有量子计算机——都无法企及的密码学。特别是，Anthropic 的研究结果并不表明 ML-KEM 或 ML-DSA 存在根本性缺陷。AI 辅助的密码分析可能会略微削减一点安全性，但标准在制定时特意留出了安全裕度，以经受时间的考验和攻击的改进。如果一个密码系统在根本上是安全的，那么任何 AI 或量子计算机都永远无法攻破它。

AI doesn’t change whether a cryptographic system is secure. It changes how quickly we understand its exact security level, against classical and quantum attacks. 
AI 不会改变一个密码系统是否安全，它改变的是我们理解其确切安全水平的速度——无论面对经典攻击还是量子攻击。
