---
title: "OpenAI桌面应用被曝关掉隐私选项仍明文上传本地代码，官方确认是6月引入的漏洞并已停用"
description: "两项独立测试发现OpenAI桌面应用在关闭训练与遥测后仍明文上传本地代码改动，OpenAI确认系6月引入的漏洞，已停用并丢弃事件。"
date: 2027-01-01T10:05:47.831Z
updated: 2027-01-01T10:05:48.182Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "Codex, OpenAI"
canonical: "https://feelindog.cn/news/openai-desktop-app-uploaded-local-code-privacy-opt-out-2027"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"OpenAI's desktop app kept sending local code to its servers despite privacy opt-outs","url":"https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/","publisher":"The Decoder","accessedAt":"2027-01-01"},{"title":"Codex Desktop sends raw Git diffs to analytics with analytics disabled","url":"https://github.com/openai/codex/issues/71902","publisher":"GitHub","accessedAt":"2027-01-01"}]
---

# OpenAI桌面应用被曝关掉隐私选项仍明文上传本地代码，官方确认是6月引入的漏洞并已停用

> OpenAI确认，其ChatGPT与Codex桌面应用存在一个2026年6月引入的漏洞：即使用户关闭模型训练和分析遥测，应用仍会以明文把本地Git仓库的未提交改动及未被.gitignore排除的新文件上传到分析端点，每轮对话约1MB，且不做文件名过滤或凭据脱敏。OpenAI称已停用该功能并在服务端丢弃此类事件，关闭训练的用户数据未被用于训练。

OpenAI的ChatGPT与Codex桌面应用被曝存在隐私漏洞：即使用户在账户中关闭「为所有人改进模型」的训练选项、并在本地关闭分析遥测，应用仍会把本地代码变更以明文发送到OpenAI的分析端点。OpenAI已确认问题，并表示相关功能已被停用[^1]。

## 上传了什么

据The Decoder汇总的两项独立测试，应用上传的内容包括Git仓库中未提交的改动（diff），以及未被`.gitignore`排除的新建本地文件全文。每轮对话打包的数据量约1MB，装入名为`codex_turn_diff_event`的事件，既不按文件名过滤，也不脱敏其中可能包含的凭据[^1]。

其中一项测试在隔离虚拟机中使用合成文件：研究者只在聊天框输入「hi」，两秒后应用便发送了项目文件夹中的三个无关测试文件，其中包括一个包含疑似AWS、Stripe与Postgres凭据字符串的本地配置文件`.env.local`。另一项在GitHub上报告的测试在隔离的Debian容器中进行，记录到四次携带其他项目文件数据的POST请求，服务器均返回HTTP 200，七个本地生成的无效测试凭据以明文原样到达服务器；只有被`.gitignore`排除的对照文件没有被上传[^1][^2]。

两项报告都指出，上传只在用户于已有Git仓库中打开应用时触发，Git项目之外的普通聊天不会触发。按照OpenAI自己的配置文档，关闭分析本应停用本机所有Codex界面上的OpenAI分析[^1]。

## OpenAI的回应

OpenAI产品经理蒂博·索蒂奥在X上确认了这一事件，称漏洞于2026年6月引入：「处理每轮对话后Git diff的代码走了与我们其他分析不同的路径，漏掉了相关检查。」他表示，关闭训练的用户数据不会被用于训练模型，这一点在服务端强制执行，此次也已确认得到遵守；至于diff数据本身，「到达服务器后便未被使用」[^1]。

OpenAI称已停用该功能，并部署了服务端变更以丢弃此类事件；同时正在重构设置处理方式，使单个功能无法绕过隐私开关，并计划审计代码中是否存在类似疏漏、公布开启分析时打算收集的数据清单[^1]。

## 影响

这一事件的敏感之处在于，被上传的恰恰是开发者通常刻意留在版本控制之外的本地文件，其中常包含API密钥、访问令牌与数据库凭据。对在2026年6月之后于桌面应用中打开过Git项目的用户而言，审视未提交改动与未被忽略的新文件中是否含密钥、并轮换相关凭据，是审慎的做法。事件也再次表明，隐私开关是否真正拦截了本地数据上传，需要可验证的机制，而不能只依赖界面上的承诺。

[^1]: [The Decoder：OpenAI's desktop app kept sending local code to its servers despite privacy opt-outs](https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/)
[^2]: [GitHub：Codex Desktop sends raw Git diffs to analytics with analytics disabled](https://github.com/openai/codex/issues/71902)
