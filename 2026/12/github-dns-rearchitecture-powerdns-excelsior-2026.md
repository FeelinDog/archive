---
title: "GitHub 重构内部 DNS：三套系统合并为 PowerDNS 的 Excelsior"
description: "GitHub 内部 DNS 从 Unbound、NSD、PowerDNS 三套系统合并到 PowerDNS Excelsior：放弃区域传送，Lightning Stream 同步 LMDB，Zone Updater 对齐转发区域，dnstap 影子流量验证后接管。"
date: 2026-12-31T04:22:58.426Z
updated: 2026-12-31T04:22:59.007Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "软件工程, DNS, 基础设施, 开源"
canonical: "https://feelindog.cn/news/github-dns-rearchitecture-powerdns-excelsior-2026"
contentType: "curated"
editorialType: "analysis"
aiAssisted: false
sources: [{"title":"Re-architecting GitHub's DNS: Building a simpler, more resilient stack","url":"https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/","publisher":"GitHub Blog","accessedAt":"2026-12-31"}]
---

# GitHub 重构内部 DNS：三套系统合并为 PowerDNS 的 Excelsior

> GitHub 边缘基础团队复盘内部 DNS 重构：旧架构一次查询要经过 Unbound、NSD 与 PowerDNS 三套系统，故障症状相似、归因困难。新架构 Excelsior 统一到 PowerDNS 生态，放弃 AXFR/IXFR 区域传送，改用 Lightning Stream 经 Azure Blob Storage 同步权威数据库，并以 dnstap 影子流量在接管生产前完成验证。

一次内部 DNS 查询失败，问题究竟出在哪里？在 GitHub 的旧架构里，答案并不总是容易确定：递归解析器、权威服务器或记录同步系统出现异常，表面症状可能十分相似，排查与恢复因此被不必要地拉长。GitHub 边缘基础团队（Edge Foundation）12 月 28 日在官方博客复盘了这次重构：他们把内部 DNS 的三套系统合并到 PowerDNS 生态之下，新架构代号 Excelsior，取自同名星舰级别。[^1]

## 背景：一次查询，三次交接

GitHub 的基础设施从少量裸金属数据中心扩展到 Azure，规模与复杂度同步上升。旧架构中，一次内部查询可能依次依赖三套各自独立运维的系统：Unbound 负责递归解析与缓存，NSD 作为中间层权威服务器应答已配置的区域，PowerDNS 则是隐藏主服务器，保存权威数据的源头。[^1]

![GitHub 旧 DNS 架构：Unbound、NSD 与 PowerDNS 三套系统](https://media.feelindog.cn/image/2026/12/24e720b5-62f9-4489-90ff-eef9dd9f1cbc.webp)

面向公网的 DNS 又多了一层：GitHub 同时使用 Amazon Route 53 与 NS1 两家外部权威服务商，两者各自有独立的 API、配置模型、传播行为与监控面，记录同步与变更验证因此更难。团队的判断是，问题不在任何单一系统，而在系统之间的交接——缓存、中间服务层、权威源或同步路径都可能成为故障点，定位故障需要同时理解三套系统的行为与配置。[^1]

## 做法：统一到 PowerDNS，并放弃区域传送

Excelsior 将整套内部 DNS 标准化到 PowerDNS：PowerDNS Recursor 取代 Unbound 承担递归解析与缓存，PowerDNS Authoritative Server 取代 NSD 与原有的权威层，同时获得 dnsdist 这一 DNS 感知的流量管理层。三套分别运维的系统由此收敛为一个连贯平台，每次部署的占用也降到一台机器。[^1]

更关键的取舍在状态分发。传统 DNS 复制依赖 AXFR、IXFR 区域传送，把数据从主权威服务器复制到从服务器。团队明确没有把区域传送作为 Excelsior 的基础，理由是它会保留他们试图消除的主从层级：传送权限、通知、序列号协调，以及“谁拥有、谁消费哪个区域”的显式知识，都会让状态分发继续绑定在指定权威主机的可用性与连通性上，且缺乏可观测性——他们无从知道哪些区域是最新的。[^1]

替代方案是让每台 Excelsior 主机运行相同的权威栈、接收相同的复制状态，任何主机都能就地应答，无需先定位主服务器或请求传送。状态同步使用开源工具 Lightning Stream，它通过共享对象存储同步 PowerDNS Authoritative 的 LMDB 数据库，多写者模型允许任意实例发布变更，所有实例最终收敛到一致的全局视图。由于 Lightning Stream 原本围绕 S3 兼容存储构建、而 Excelsior 需要 Azure Blob Storage，团队为 PowerDNS 的 Go 存储抽象库 Simpleblob 贡献了 Azure 后端并集成进 Lightning Stream，避免了长期维护内部 fork，也让其他用户获得了同样的存储选项。Blob Storage 只是耐久的协调点，不在查询路径上：每台主机从本地数据库应答，存储短暂中断时仍可继续服务，DNSSEC 密钥等权威状态随数据库一同迁移。[^1]

复制数据库只解决一半问题，递归解析器还须知道哪些区域在本地可用、应转发给本地权威服务。为此团队自建了 Zone Updater：它轮询 PowerDNS Authoritative 的 REST API，比对可用区域与解析器当前配置，区域集合变化时重写解析器的 forward-zones 配置并定向重载。Lightning Stream 负责分发区域数据，Zone Updater 让数据进入查询路径，两项职责分离，比用区域传送同时承担状态移动与服务器协调更可观测、更可控。[^1]

## 验证：先影子流量，后正式接管

切换之前，团队用 dnstap 的影子（shadowing）能力复制真实生产 DNS 查询，一份发给新 PowerDNS 栈，旧栈继续返回面向客户端的应答；影子应答从不返回请求方，因此可以在不危及可用性的前提下，用有代表性的生产流量演练 Excelsior，比较新旧路径的应答差异，并观察真实负载下的延迟与资源占用。[^1]

## 影响：更少的交接，更清楚的恢复

按团队的总结，Excelsior 的收益集中在运维面：递归、权威与流量管理角色收敛到同一生态，每次查询涉及的系统与交接减少；放弃区域传送解除了主从服务器之间的运维耦合；Lightning Stream 与 Azure Blob Storage 提供了耐久、贴合 Azure 的复制路径；Zone Updater 让解析器路由与每台主机上的区域保持一致。整套栈因此更容易部署、验证、观测与恢复，常规变更与故障处置需要协调的专用组件也随之减少。[^1]

这篇文章值得注意的地方，不在于“换了一个 DNS 软件”，而在于它把可靠性问题重新表述为交接次数问题：每多一次跨系统交接，就多一个症状相似、归因困难的故障面。GitHub 的解法不是给旧链条加更多监控，而是直接删掉链条——让每台主机自带完整状态、就地应答。这对任何在多套历史系统之间维护同步路径的团队，都是一个可对照的样本。

[^1]: [GitHub Blog: Re-architecting GitHub's DNS — Building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)
