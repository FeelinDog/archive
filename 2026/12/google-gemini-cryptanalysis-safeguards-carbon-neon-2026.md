---
title: "Google为Gemini上线密码分析防护：禁止削弱广泛使用的密码学，Carbon与Neon先行"
description: "DeepMind为Gemini Carbon与Neon分批上线密码分析防护，并更新禁用政策；后量子迁移与防御研究不受影响，承认可能误拒。"
date: 2026-12-28T02:51:40.800Z
updated: 2026-12-28T02:58:31.689Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "Gemini, AI安全, 后量子密码, 密码学, Google"
canonical: "https://feelindog.cn/news/google-gemini-cryptanalysis-safeguards-carbon-neon-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Dedicated cryptanalysis safeguards for Gemini","url":"https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/","publisher":"Google DeepMind","accessedAt":"2026-12-28"},{"title":"Google 为 Gemini 增加防护限制，禁止削弱密码学","url":"https://aihot.news/items/jdq7m4m0dkv35ctkidn630a75","publisher":"TechCrunch（AIHOT 转载）","accessedAt":"2026-12-28"}]
---

# Google为Gemini上线密码分析防护：禁止削弱广泛使用的密码学，Carbon与Neon先行

> Google DeepMind12月27日宣布为最新Gemini模型上线密码分析防护，Carbon与Neon先行，并将更新《生成式AI禁用政策》，明确禁止用模型削弱广泛使用的密码学安全性。防护拦截破解常用密码方案、削弱难度假设等请求；后量子迁移、防御加固、教学研究与数学证明不受影响，公司承认可能偶尔误拒合法请求。

Google DeepMind 12 月 27 日宣布，为最新 Gemini 模型上线专门的密码分析防护，并将更新《生成式 AI 禁用政策》，明确禁止使用其模型削弱广泛使用的密码学安全性。防护已开始在 Carbon 与 Neon 两款模型上分批推出。[^1][^2]

## 防护拦什么

DeepMind 在博客中把拦截范围写成三类：用 Gemini 破解广泛使用的密码方案；削弱密码学所依赖的难度假设；以及以影响密码学的方式缩小计算复杂度类之间的差距。换言之，被拦的不只是「帮我攻破某个具体系统」这类实操请求，也包括旨在动摇密码学理论根基的研究方向。[^1]

公司给出的理由是，近期密码分析的进展显示，一些广泛部署的密码方案在面对使用 AI 或量子计算机的攻击者时，可能没有此前认为的那么安全，而 AI 参与密码分析正在加速这一风险。DeepMind 还提到，美国国家安全局、网络安全和基础设施安全局与国家网络总监办公室已于 12 月 2 日发布建议，敦促加速向后量子加密迁移；Google 与另外七家 AI 实验室和互联网公司共同承诺支持这一过渡。此次政策与防护调整，DeepMind 称是在与防御方广泛讨论、并与美国政府沟通之后作出的，与其既有的网络攻击及 CBRN 滥用限制保持一致。[^1][^2]

## 什么仍然可以用

DeepMind 强调，护栏预计只影响数量有限的特定请求，防御、教育和其他科学用途尽量不受干扰。具体而言，网络安全防御人员仍可用 Gemini 把代码迁移到后量子密码学、用密码库加固软件，也可继续做安全审查、为增强安全性重写系统部件、执行防御性安全操作；学术方面，密码学与密码分析算法的教材式教学和研究仍受支持，生成和检验数学证明也不受影响，DeepMind 以其用 AlphaProof Code 形式化验证 Signal 协议的工作为例。[^1]

公司同时承认，这类双用途操作的 AI 护栏偶尔会误拒合法请求，并表示正持续改进以减少误报。[^1][^2]

## 边界在哪里

这条边界的难点在于，密码分析本身是双用途的：同一套攻击研究，既是破解的工具，也是评估方案强度、推动迁移的依据。DeepMind 的划分方式是按目的与对象切分——针对广泛部署方案的削弱被禁止，防御性迁移与教学研究被保留——但博客没有公布护栏如何判定请求意图、误拒率是多少，也没有说明研究者被拒后是否有申诉或豁免通道；防护目前也只点名 Carbon 与 Neon，旧模型是否跟进未予说明。[^1][^2]

值得注意的是，公告并未宣称 Gemini 已经破解了某种广泛使用的加密，也没有披露新的具体弱点；它更像是在风险被公开证实之前，先把「不许用前沿模型削弱现行密码体系」写成政策并落到模型层。对依赖现行密码学的系统而言，真正的时间表仍取决于后量子迁移的速度——护栏能延缓滥用，却不能替代迁移本身。[^1][^2]

[^1]: [Google DeepMind：Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)
[^2]: [TechCrunch：Google 为 Gemini 增加防护限制，禁止削弱密码学（AIHOT 转载）](https://aihot.news/items/jdq7m4m0dkv35ctkidn630a75)
