---
title: "Vercel 回应 NSA 后量子指南：混合密钥交换已默认开启"
description: "Vercel 更新对 NSA 后量子密码学指南的回应：12月30日五部门跟进声明提出两项优先事项，Vercel 的 TLS 1.3 与托管运行时已默认 X25519MLKEM768，证书切换 ECDSA P-384，OIDC 令牌迁移 ML-DSA。"
date: 2026-12-31T04:22:15.074Z
updated: 2026-12-31T04:23:22.156Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "网络安全, NSA, 后量子密码, 密码学"
canonical: "https://feelindog.cn/news/vercel-nsa-post-quantum-response-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Vercel’s response to the NSA guidance on post-quantum cryptography","url":"https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography","publisher":"Vercel","accessedAt":"2026-12-31"}]
---

# Vercel 回应 NSA 后量子指南：混合密钥交换已默认开启

> 12月30日，ODNI、ONCD、NSA、CISA 与 NIST 发布后量子密码学跟进声明，提出立即缓解遗留算法、从 P-256 与 Ed25519 等椭圆曲线迁移两项优先事项。Vercel 更新回应称，其入站 TLS 1.3 与托管 Node.js、Python 运行时已默认使用 X25519MLKEM768 混合后量子密钥交换，托管证书已切换至 ECDSA P-384，OIDC 令牌正从 RS256 迁移至 ML-DSA。

12月30日，美国国家情报总监办公室（ODNI）、国家网络总监办公室（ONCD）、国家安全局（NSA）、网络安全和基础设施安全局（CISA）与国家标准与技术研究院（NIST）发布跟进声明，回应其12月2日的后量子密码学指南。Vercel随即更新了此前对NSA指南的回应文章，称威胁评估没有改变，但五部门明确了两项优先事项；Vercel已满足其中优先标准。[^1]

## 五部门的两个优先事项

跟进声明提出的两项优先工作是：立即缓解DSA等遗留算法和已弃用的Diffie-Hellman群组带来的风险；以及从P-256、Ed25519等椭圆曲线迁移出去。[^1]

12月2日，NSA发布指南，呼吁全行业加速转向后量子密码学。Vercel转述称，该通知是对人工智能在数学与密码学能力方面近期进展的回应；美国机构同时强调，目前不存在迫在眉睫的大范围威胁。[^1]这一表述划定了事件的性质：这是提前迁移的部署要求，而不是对已发生大规模破解的通报。

## 入站流量：混合密钥交换已是默认

Vercel称，托管在其平台上的域名入站TLS 1.3连接已默认使用混合后量子密钥交换X25519MLKEM768，该功能自2025年11月7日起默认启用；平台优先TLS 1.3，并要求TLS 1.2或更高版本。X25519MLKEM768将经典算法与后量子算法配对，攻击者须同时攻破两者；Chrome、Firefox与Safari等现代浏览器现已自动使用它。[^1]

证书层面仍处于过渡期。12月30日的更新称，Vercel托管的TLS证书已于12月4日切换至ECDSA P-384，作为后量子证书可用之前的获批临时步骤。文章正文同时说明，目前尚无公开可信的后量子证书，更广泛的可用性预计在2027年到来；待证书颁发机构与浏览器采用新标准后，Vercel将自动推出，无需客户操作。[^1]

## 出站连接与身份令牌

出站方向，Vercel Functions在全部托管的Node.js与Python运行时上，默认支持X25519MLKEM768混合后量子密钥交换。Vercel称，Node.js 22与24的早期版本曾需要更新，平台已为客户完成；仍在运行Node.js 20或更早版本的应用，被建议升级至Node.js 24或更高版本。平台也提醒，若工作负载连接Vercel之外的服务，还须确认对方是否支持后量子TLS，因为保护取决于连接双方。[^1]

身份验证方面，Vercel正在把其密钥管理服务签发的OIDC令牌从目前的RS256迁移至ML-DSA等后量子算法。公司称生态系统的验证支持已经较强，但后量子签名明显大于经典签名，因此会谨慎推出以避免中断。许多应用内部使用的、由共享密钥对称算法签名的JSON Web Token（JWT）则不受NSA指南影响，无需更改。[^1]

## 迁移的边界

Vercel的结论是，其平台工作负载已遵循NSA当下的最佳实践，后量子密钥交换已在2025年为全部客户部署，后续平台与运行时升级将尽量自动完成。但它也承认，走向后量子网络仍需浏览器、证书颁发机构与云平台协同推进。[^1]

对开发者而言，这篇文章真正可执行的要点并不复杂：保持运行时更新，核查所依赖的外部端点是否支持后量子TLS，并留意OIDC令牌签名算法的迁移。后量子迁移的难点从来不只是换一个算法，而是让链路上的每一端在同一时间说同一种新语言——Vercel的回应显示，至少在托管平台这一端，默认开启已经先于指南到来。

[^1]: [Vercel’s response to the NSA guidance on post-quantum cryptography](https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography)，Vercel Blog，2026年12月3日发布、12月30日更新。
