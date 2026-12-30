---
title: "谷歌披露圣诞期间入侵：攻击者窃取Gemini 4 Hydrogen与Carbon代码副本"
description: "谷歌12月29日披露，攻击者12月24至25日利用员工凭据相关漏洞进入独立云端测试环境，窃取Gemini 4 Hydrogen与Carbon代码副本；未见用户或训练数据被访问。"
date: 2026-12-30T02:04:35.841Z
updated: 2026-12-30T02:04:36.286Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "Gemini, 网络安全, AI安全, Google"
canonical: "https://feelindog.cn/news/google-gemini-4-code-stolen-testing-environment-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Unauthorized exfiltration from a testing environment","url":"https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/","publisher":"Google 官方博客","accessedAt":"2026-12-30"},{"title":"Google suffers 'cyber intrusion': Gemini Carbon code stolen","url":"https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/","publisher":"9to5Google","accessedAt":"2026-12-30"}]
---

# 谷歌披露圣诞期间入侵：攻击者窃取Gemini 4 Hydrogen与Carbon代码副本

> 谷歌12月29日披露，12月24日至25日其托管Gemini模型的独立云端测试环境遭网络入侵，攻击者利用涉及员工凭据的漏洞，获取了Gemini 4 Hydrogen与Gemini 4 Carbon两个已广泛可用模型某些版本的代码副本。谷歌称安全团队已阻断攻击者访问，未发现模型被篡改、内部人员参与，或客户、用户、训练数据被未经授权访问的迹象，也未见其他模型包括未发布的下一代产品被访问。公司正与执法部门合作调查。

谷歌 12 月 29 日发布安全披露称，12 月 24 日至 25 日，公司一处托管 Gemini 模型的独立云端测试环境遭到网络入侵，攻击者获取了两个模型某些版本的代码副本。[^1][^2] 这是谷歌首次以官方博客形式确认此次事件；披露未说明攻击者身份、被窃代码的具体规模，也未说明是否涉及模型权重。

## 入侵路径与被窃内容

谷歌称，攻击者利用了一个「涉及员工凭据的漏洞」，进入这处独立的云端测试环境，并取得了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 两个「已广泛可用」模型某些版本的代码副本。[^1] 9to5Google 的报道与官方披露一致，并补充了两个模型的时间线：Carbon 于 10 月 28 日宣布、11 月 10 日开始向消费者推出，官方仍是谷歌最高端的模型；Hydrogen 于 11 月 12 日发布，其后已被 Helium 取代。[^2] 换言之，被窃代码对应的是已经公开推出的模型版本，而非尚未发布的产品。

谷歌表示，安全团队已阻断攻击者对该测试环境的访问，公司产品与运营继续正常运行，并正与执法部门合作调查、识别攻击者。[^1][^2]

## 影响边界：谷歌的说法

在影响范围上，谷歌给出了明确的否定清单：没有模型被篡改的迹象，没有内部人员参与的迹象，也没有客户、用户或训练数据被未经授权访问的迹象；同时未见攻击者访问其他模型的迹象，包括未发布的下一代产品。[^1][^2]

需要留意的是，这份清单回答的是「什么没有发生」，而非「代码被拿走多少、能被用来做什么」。官方披露没有交代漏洞的具体形态、员工凭据在攻击链中的确切作用，也没有说明代码副本是否包含权重、训练配方或推理基础设施细节。上述空白决定了外界目前无法独立评估此次窃取的实际价值，相关判断只能等待调查或后续披露。

## 背景：针对前沿实验室的窃取尝试

谷歌在披露中把事件置于更广泛的攻击图景之下：公司称已见过多起试图访问、蒸馏或窃取谷歌及其他 AI 公司模型代码的尝试，并以自动化检测、反蒸馏采样、快速账户处置，结合其「安全 AI 框架」（SAIF）的分层控制加以应对。[^1] 谷歌同时呼吁行业集体防御，包括共享威胁情报、与合作伙伴协调、限制滥用并强化防御。[^1][^2]

前沿模型的代码与权重已成为高价值目标，测试环境、员工凭据等「外围」环节因此成为防御短板。此次事件中，独立测试环境本应与生产系统隔离，隔离确实限制了损失范围；但凭据相关漏洞仍让攻击者走到了模型代码面前。谷歌后续是否公布漏洞成因与整改措施，将是观察其安全框架成色的关键。[^1]

[^1]: [Google 官方博客：Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
[^2]: [9to5Google：Google suffers 'cyber intrusion': Gemini Carbon code stolen](https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/)
