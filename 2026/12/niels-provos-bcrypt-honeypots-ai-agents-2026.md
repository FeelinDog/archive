---
title: "bcrypt 共创者 Niels Provos：Mythos 找到的27年前 OpenBSD 漏洞，出自我手"
description: "bcrypt 共创者 Niels Provos 谈 Mythos 发现的27年前 OpenBSD 漏洞、bcrypt 设计、Google Safe Browsing、AI 智能体蜜罐与 Iron Curtain，以及不变量优先的安全观。"
date: 2026-12-31T04:22:24.030Z
updated: 2026-12-31T04:22:24.435Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "网络安全, 安全漏洞, AI安全, AI智能体, 开源, 密码学"
canonical: "https://feelindog.cn/news/niels-provos-bcrypt-honeypots-ai-agents-2026"
contentType: "curated"
editorialType: "analysis"
aiAssisted: false
sources: [{"title":"Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong","url":"https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/","publisher":"The GitHub Blog","accessedAt":"2026-12-31"}]
---

# bcrypt 共创者 Niels Provos：Mythos 找到的27年前 OpenBSD 漏洞，出自我手

> GitHub 博客12月29日刊出 bcrypt 共创者 Niels Provos 访谈：Anthropic 的 Mythos 在 OpenBSD 发现的严重漏洞，源头是他1998年的提交，潜伏27年。他谈 bcrypt 的长寿、Google Safe Browsing 的起源、为 AI 智能体设的蜜罐与 Iron Curtain，并主张安全应靠不变量而非完美检测，AI 报漏洞须附概念验证。

2026年4月，Anthropic 宣布其 Mythos 模型在以安全著称的开源操作系统 OpenBSD 中发现了一个严重漏洞。bcrypt 共创者 Niels Provos 听说后，下载了代码仓库，翻起多年前的提交记录，结果在1998年11月的一次提交里，找到了自己当年加入的 TCP 选择性与前向确认代码。[^1]

> 「他们用这个出色的新模型 Mythos 找到的一个关键漏洞，恰恰是我当年负责写下的代码。这简直疯狂。」——Niels Provos[^1]

这段代码他已有数十年未曾想起。漏洞潜伏了27年未被发现，但这并不意味着它无害。Provos 说，只要有人知道这个漏洞，「一个数据包就能让这些机器倒下」。[^1]12月29日，GitHub 博客刊出对他的访谈，回顾了从 bcrypt、Google Safe Browsing 到 AI 智能体安全的职业轨迹。[^1]

## 为变快的计算机预留「变慢」的余地

Provos 并非以计算机科学起步，他先学物理、又加修数学，在物理系网络做志愿系统管理员时转向了计算机。他在密歇根大学攻读博士期间，与 David Mazières 共同设计了 bcrypt。这一密码哈希算法的核心想法简单而长远：计算机越快，哈希就应当能调得越慢。[^1]

> 「每一年，你去年以为足够安全的密码，都会变得比之前容易猜一倍。而有了 bcrypt，你每年都可以把它调一调。」——Niels Provos[^1]

他坦言，当时大概只想着一两年，没料到近三十年后 bcrypt 仍「几乎无处不在」。[^1]访谈还提到一段时代背景：当时美国限制密码学软件出口，Provos 选密歇根大学读博，部分原因是它离加拿大近——他们曾驱车过境，在温莎大学的实验室里写密码学代码，后来对方给了他们实验室钥匙。[^1]

## 从「搜索蠕虫」到 Safe Browsing

在 Google 期间，Provos 在做分布式拒绝服务防护时注意到一种他称为「搜索蠕虫」的模式：攻击者攻陷一台 Web 服务器后，载荷会利用 Google 搜索更多有漏洞的服务器，新受害者再继续搜索，搜索流量呈指数增长。他的应对思路很务实——「把门槛抬高到坏人放弃、转去别处就够了」。他发现攻击者在 IRC 上协调僵尸网络，便写了自己的机器人加入其频道，抢先拿到新查询并立即封堵。[^1]

据他讲述，攻击者随后放弃 Google、转攻 Bing，并让 Bing 搜索宕机了相当一段时间；他对此至今心怀歉意，觉得若当时有合适的联系人，本可以给微软提个醒。[^1]研究搜索蠕虫又引出了更大的问题：被攻陷的服务器不只攻击其他服务器，还会感染每一位浏览器存在漏洞的访客。这一认识最终催生了 Google Safe Browsing——一个识别恶意网站、复核并向浏览器推送警告的机器学习系统；据 Google 称，它如今帮助保护超过五十亿台设备。[^1]

## 蜜罐、智能体与「不变量」

Provos 认为，做这行需要的是「想象事情会如何出错的能力」。这贯穿了他对蜜罐（honeypot）的长期兴趣：蜜罐是假服务器、文件或网站之类的诱饵，没有真实用户，任何来试探的人多半图谋不轨，防御者便可观察其行为。他在2000年代初的 HoneyD 能让一台计算机冒充数千台各有可信操作系统与服务的机器。[^1]

2026年，他思考现代版的 AI 智能体蜜罐该是什么样：智能体可能因提示注入或多轮对话中的意图漂移而行为失控，许多人又在几乎没有安全措施的情况下运行 OpenClaw 之类的工具。他于是建了一个布满提示注入的诱饵网站，用「这只是预览、点链接看全文、再留邮箱才能看」层层引诱智能体。[^1]这些担忧进一步催生了 Iron Curtain——他尝试打造的安全优先智能体：用户用 plain English 写下「宪法」，由大模型将其转成可供人类审查的确定性策略，避免把大模型本身当作护栏，因为其判断往往不可预测。他提醒，不要轻率运行一个「拥有你全部权限、想做什么就做什么」的 AI 智能体。[^1]

对 Mythos 的漏洞发现能力，Provos 的判断颇为克制：他认为其有效性很大程度上可以用合适的运行框架（harness）加当今商用模型复现。为验证这一点，他在 Iron Curtain 中内置了漏洞发现工作流，先是重新发现了 Mythos 找到的那个16年前的 FFmpeg 漏洞，随后又找到一个新的 FFmpeg 零日漏洞，并将工具开源，供维护者使用。[^1]

但他强调，找到潜在漏洞还不够。curl、FFmpeg 等项目的维护者已被低质量的 AI 生成安全报告淹没，其中许多人是业余维护，金钱本身帮不上忙；他们需要的是区分真漏洞与误报的办法——模型应写出概念验证（proof of concept）利用代码，让维护者毫无疑问地确认问题真实存在。[^1]

这指向他更深一层的安全观：行业大量工作建立在「检测坏事」之上，但「你不可能完美地检测」。更持久的做法是设立不变量（invariants），让整类攻击从一开始就不可能发生。[^1]从可调慢的 bcrypt，到可审查的确定性策略，再到要求 AI 拿出证据——这条线索贯穿了他的整个职业生涯：先想象事情如何出错，再设计让更少事情能出错的系统。[^1]

[^1]: [Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)，The GitHub Blog，2026年12月29日。
