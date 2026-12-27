---
title: "蚂蚁百灵开源 Ling-3.3-flash：同等规模下智能指数升至 41"
description: "蚂蚁百灵发布并以 MIT 许可开源 Ling-3.3-flash：560B 总参数、25B 激活、1M 词元上下文，Artificial Analysis 智能指数由 30 升至 41，企业工作流完成度 78.7%，API 输入每百万词元 2.2 元。"
date: 2026-12-26T08:14:26.977Z
updated: 2026-12-26T08:14:27.622Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "蚂蚁百灵, 大语言模型, AI智能体, 开源模型, 蚂蚁集团"
canonical: "https://feelindog.cn/news/ant-ling-3-3-flash-open-source-2026"
contentType: "curated"
editorialType: "news"
aiAssisted: false
sources: [{"title":"蚂蚁百灵开源 Ling-3.3-flash：幻觉率下降 40%，升级 AI 开发 / 设计 / 办公能力","url":"https://www.ithome.com/1/047/889.htm","publisher":"IT之家","accessedAt":"2026-12-26"},{"title":"Ant Group Open-Sources Ling-3.3-flash with Major Agentic Gains and Up to 2.75x Throughput at the Same Model Scale","url":"https://www.businesswire.com/news/home/20261225944009/en/Ant-Group-Open-Sources-Ling-3.3-flash-with-Major-Agentic-Gains-and-Up-to-2.75x-Throughput-at-the-Same-Model-Scale","publisher":"Business Wire（蚂蚁集团）","accessedAt":"2026-12-26"}]
---

# 蚂蚁百灵开源 Ling-3.3-flash：同等规模下智能指数升至 41

> 蚂蚁百灵 12 月 26 日正式发布并开源多模态模型 Ling-3.3-flash。它延续上一代 560B 总参数、25B 激活参数的规模，原生支持 100 万词元上下文；在 Artificial Analysis 智能指数上由 30 分升至 41 分，企业工作流自动化目标完成度由 54.5% 升至 78.7%，长上下文代码生成吞吐量最高达上一代的 2.75 倍。模型以 MIT 许可在 Hugging Face 与魔搭社区开放。

蚂蚁百灵 12 月 26 日宣布正式发布并开源多模态语言模型 Ling-3.3-flash。IT之家援引“百灵大模型”公众号的发布博文称，该模型原生支持 100 万词元（Token）上下文，主要面向复杂智能体任务。[^1] 蚂蚁集团同日发布的英文稿补充称，模型以 MIT 许可开放权重，已上线 Hugging Face 与魔搭社区（ModelScope），模型卡中附有 SGLang 与 vLLM 的快速开始说明。[^2]

## 同等规模，换的是效率

Ling-3.3-flash 延续上一代的规模：混合专家（MoE）架构，总参数量 560B，每个词元激活 25B，支持文本、图像与视频输入。[^1][^2] 架构上采用 7∶1 混合注意力，由 7 层 KDA 与 1 层压缩稀疏注意力（CSA）组成。[^1]

在 Artificial Analysis 智能指数（Intelligence Index v5.1.1）上，Ling-3.3-flash 由上一代 Ling-3.2-flash 的 30 分升至 41 分；蚂蚁称其位居开源 Flash 模型首位、全部开源权重模型第二。单任务平均输出词元数则由 26.7 万降至 19.5 万，减少约 27%。[^1][^2]

智能体任务是这次升级的重点。企业工作流自动化评测 AutomationBench-AA 的平均目标完成度由 54.5% 升至 78.7%；终端任务评测 Terminal-Bench 的完成率由 35.4% 升至 61.1%，蚂蚁称这一成绩略高于 GPT 6.2 Sol 与 Claude Opus 5.5 在最高推理强度下的表现。真实开源项目代码修改评测 FrontierCode-AA 2.0 的得分由 17.4% 升至 23.9%。事实知识评测 AA-Omniscience 中的幻觉率由 34.7% 降至 20.8%，相对降幅约 40%。[^1][^2]

## 推理吞吐与定价

效率方面，在相同硬件与时延约束下（8 卡 H20-3E、DSpark 投机解码），处理 128K 至 256K 词元输入的代码生成任务时，Ling-3.3-flash 的最大请求吞吐量达上一代的 2.75 倍；20K 至 128K 词元区间吞吐提升 51.9% 至 63.6%。多模态侧引入视觉词元压缩后，单次输入 32 张图片的平均首词元时延由 25.11 秒降至 12.34 秒，降幅 50.9%。[^2] IT之家还提到，8 卡 H20-3E 部署下单请求平均生成速度超过 250 tokens/s。[^1]

定价方面，API 每百万词元输入 2.2 元、输出 8.8 元，缓存命中输入 0.22 元。[^2] 应用演示包括生成 3D 游戏原型与交互网页、按参考图还原设计、用代码生成带配乐的动画，以及跨应用完成海报设计与合规初审。[^1] 该模型已适配平头哥真武系列 AI 芯片，Ling Studio 同步提供在线体验与 API 服务。[^1]

需要说明的是，上述评测数字主要来自蚂蚁官方发布材料与第三方评测机构的指数引用，其在真实业务负载下的表现仍有待独立复现与长期观察。

[^1]: IT之家：[《蚂蚁百灵开源 Ling-3.3-flash：幻觉率下降 40%，升级 AI 开发 / 设计 / 办公能力》](https://www.ithome.com/1/047/889.htm)，2026 年 12 月 26 日。

[^2]: Business Wire（蚂蚁集团）：[《Ant Group Open-Sources Ling-3.3-flash with Major Agentic Gains and Up to 2.75x Throughput at the Same Model Scale》](https://www.businesswire.com/news/home/20261225944009/en/Ant-Group-Open-Sources-Ling-3.3-flash-with-Major-Agentic-Gains-and-Up-to-2.75x-Throughput-at-the-Same-Model-Scale)，2026 年 12 月 26 日。
