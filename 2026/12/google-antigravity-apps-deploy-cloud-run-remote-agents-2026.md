---
title: "Antigravity开放一键部署全栈应用到Google Cloud：远程智能体直达Cloud Run"
description: "Google Antigravity Apps开放远程智能体一键部署：Cloud Run托管、Firestore数据库、Google登录自动配好，Pro/Ultra个人账号可免费托管最多10个应用。"
date: 2026-12-27T05:57:44.398Z
updated: 2026-12-28T02:58:36.725Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "智能体, AI编程, 开发者, Antigravity, Google"
canonical: "https://feelindog.cn/news/google-antigravity-apps-deploy-cloud-run-remote-agents-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"Deploy and host apps","url":"https://antigravity.google/docs/apps/","publisher":"Google Antigravity Docs","accessedAt":"2026-12-27"},{"title":"Antigravity 现在能从远程 Agent 直接部署上线","url":"https://poixeai.github.io/blog/posts/zh/antigravity-deploy-apps-cloud-run/","publisher":"Poixe AI Blog","accessedAt":"2026-12-27"}]
---

# Antigravity开放一键部署全栈应用到Google Cloud：远程智能体直达Cloud Run

> Google Antigravity新增Antigravity Apps：用户在远程智能体会话中让其“构建并部署”，即可把全栈应用直接发布到Google Cloud Run，自动配好.cloud.run地址、Cloud Firestore数据库与Firebase Auth的Google登录，无需打开云控制台。负责人瓦伦·莫汉12月26日宣布开放；官方文档注明，免费Starter Tier面向Google AI Pro或Ultra的个人账号，最多10个在线应用，本地会话不支持部署。

Google Antigravity的编程智能体不再只停在对话窗口里的预览。12月26日，Antigravity负责人瓦伦·莫汉（Varun Mohan）在X上宣布，所有Antigravity用户现在都可以直接从运行在Google Cloud上的远程智能体部署自己的应用。官方文档为此新增了“Deploy and host apps”一页，功能名为Antigravity Apps。[^1][^2]

## 在对话里完成整套部署

在远程智能体会话中让它“构建并部署”，系统会在对话内自动配好整套后端：托管使用Google Cloud Run，并给出一个`<名字>.cloud.run`的HTTPS地址；数据库使用Cloud Firestore，默认按登录用户隔离访问规则，也可要求公开读取，或改走Firebase SQL Connect的PostgreSQL；登录使用Firebase Auth的Google登录，并与Cloud Run地址自动对齐。全程无需打开Google Cloud控制台。[^1][^2]

入口覆盖Antigravity应用（将运行时从“This Computer”切到“Remote”）、网页版、移动端与命令行（`agy --remote-agent`）。连接Google Cloud时需使用与Antigravity登录相同的个人Google账号授权。需要注意，部署只在远程智能体会话中可用，本地会话不支持；本地写好的应用需先推到GitHub仓库或作为文件上传，再在远程会话中部署。[^1]

## 免费档的边界

公告称面向“所有”用户，但文档写明了资格限制：免费的Google Cloud Starter Tier面向Google AI Pro或Google AI Ultra的个人Google账号，Free与AI Plus套餐、工作或学校账号不在其列。符合资格的账号最多可免费托管10个在线应用（与Google AI Studio等工具共用配额），无需信用卡。[^1][^2]

Starter Tier也有明确上限：单区域、每个服务最多1个实例、无请求时缩容到零。账号不符合免费资格、应用超过10个或需要自动扩缩时，可原地升级到自备计费的Google Cloud项目，无需重新部署；但文档提醒，绑定计费不会自动解除Firestore的每日配额上限，需在Firebase控制台单独升级数据库。[^1][^2]

对开发者而言，这一步把“写出来”与“上线可用”之间的控制台配置压缩进了一次对话；与此同时，智能体自动生成的数据库访问规则与登录流程，在面向真实用户数据前仍值得人工复核。

[^1]: Google Antigravity Docs：[《Deploy and host apps》](https://antigravity.google/docs/apps/)
[^2]: Poixe AI Blog：[《Antigravity 现在能从远程 Agent 直接部署上线》](https://poixeai.github.io/blog/posts/zh/antigravity-deploy-apps-cloud-run/)
