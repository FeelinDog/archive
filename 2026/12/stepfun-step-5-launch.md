---
title: "阶跃星辰发布 Step 5 旗舰模型"
description: "阶跃星辰发布旗舰模型 Step 5，600B 总参、27B 激活稀疏 MoE，1M 上下文，支持文本图像视频输入，AA 智能指数 40 分，单任务输出 token 减少 53%，官方确认 HungerG 为其早期版本，开放权重即将发布。"
date: 2026-12-01T11:45:18.202Z
updated: 2026-12-28T02:59:07.635Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "智能体, 混合专家模型, AI编程, 开源模型"
canonical: "https://feelindog.cn/news/stepfun-step-5-launch"
contentType: "curated"
aiAssisted: false
sources: [{"title":"StepFun Open Platform 首页","url":"https://platform.stepfun.ai/","publisher":"阶跃星辰"}]
---

# 阶跃星辰发布 Step 5 旗舰模型

> 阶跃星辰发布旗舰模型 Step 5，采用 600B 总参、27B 激活的稀疏 MoE 架构，支持 1M 上下文与文本、图像、视频输入。官方称其 Artificial Analysis 智能指数达 40 分，单任务输出 token 减少 53%，并确认匿名模型 HungerG 即其早期版本。权重尚未开放。

> 阶跃星辰发布旗舰模型 Step 5：600B 稀疏 MoE、1M 上下文，AA 智能指数 40 分

## 一、核心事实

12 月 1 日，阶跃星辰（StepFun）正式发布新一代旗舰模型 Step 5，官方定位为“面向智能体（Agentic）工作的旗舰模型，为日常生产力提供前沿智能”[^1]。官方同时确认，此前在开发者社区引发猜测的匿名模型 **HungerG** 即 Step 5 的早期构建版本[^1][^4]。

模型已在阶跃星辰开放平台（platform.stepfun.ai）提供 API 调用，支持 Chat Completions、Messages、Responses 三种接口，分别兼容 OpenAI、Anthropic 与 OpenAI Responses 规范[^2]。官方称“开放权重即将发布”，即本次发布时权重尚未开放[^1]。

## 二、规格：600B 总参、27B 激活、1M 上下文、文本＋图像＋视频输入

据官方文档，Step 5 的关键参数如下[^2]：

* **模型 ID**：`step-5`；上下文窗口 **1M tokens**，最大输出 **64K tokens**。
* **输入**：文本、图像、视频；**输出**：文本。
* **图像**：支持 URL 或 Base64，格式含 JPG/JPEG、PNG、WebP、静态 GIF，单次请求最多 **60 张**，支持 low/high 两档细节。
* **视频**：支持 URL、Base64 或 Files API 的 `stepfile://` 引用，格式含 MP4、QuickTime、Matroska；单个 MP4 不超过 **128MB**，建议时长 5 分钟以内。
* **能力项**：流式输出、工具调用、结构化输出（JSON Mode／JSON Schema）、提示缓存；`reasoning_effort` 支持 low／medium／high／xhigh／max 五档。

架构沿袭 Step 5 Preview：稀疏 MoE，**总参数 600B、每 token 激活 27B**（约 4.5% 稀疏度）[^1][^4]。第三方技术资料给出的实现细节为 92 层“窄而深”结构、8/352 路由专家加 1 个共享专家、混合注意力（3 层滑窗＋1 层稀疏）、3 层多 token 预测（MTP）用于投机解码[^10]。

## 三、效率：智能指数 40 分，单任务输出 token 减少 53%

官方公布的核心对比数据如下[^1]：

* **Artificial Analysis 智能指数**：Step 5 得 **40 分**，Step 5 Preview 为 **29 分**；同时平均每项任务输出 token 数**减少 53%**。
* **FrontierCode-AA 2.0**：得分由 **11.6% 提升至 25.1%**（翻倍以上），平均每任务输出 token 减少 **44%**。

中文媒体补充了两组口径：Step 5 完成评测任务所需加权平均输出 token 降至约 **53K**（较 Preview 减少 53%），单任务加权平均 API 成本**降低 36%**；在 AA 的智能水平—token 消耗二维比较中进入“高智能、低消耗”象限[^6]。

排名方面，据智东西报道，40 分位列 AA 榜单第 14 名，超越 Claude Haiku 5.5（max），次于 Muse Wonder（max）与 Qwen4 Max 等，并在**已知参数规模低于 1 万亿的参评模型中位居全球第一**[^4]。

能力侧重上，官方称本次更重视“交互式应用的视觉设计”，并在科学推理、网络安全与 AI 研究任务上取得提升；文档列出的场景包括跨语言编码与调试、落地页／数据可视化／3D 场景与交互原型的构建、工具驱动的长任务（如报告撰写）、以及跨长文档、图像、视频的问答与分析[^1][^2]。

## 四、HungerG：一周匿名内测，单日 token 用量破万亿

据腾讯新闻梳理，11 月 24 日凌晨，HungerG 突然出现在阿里旗下 AI 编程工具 Qoder 与开源编程工具 OpenCode 上，限时免费，既无技术报告也未公布厂商；有开发者通过“罕见 token 复述”比对分词器差异，线索逐步指向 Step 5 Preview[^5]。

使用侧数据同样醒目：OpenCode 数据显示，11 月 24 日至 26 日，HungerG 连续三天单日 token 使用量超过 **1 万亿**，进入平台日榜前三，仅次于 DeepSeek V4.1 Flash 与腾讯混元 Hy4 Flash，随后登上周榜第三[^5]。开发者反馈其生成速度快，完成复杂编程任务时较少出现长时“过度思考”[^5]。

这段“先匿名上阵、后正式认领”的路径，使 Step 5 在发布前已获得真实调用数据与口碑样本，也成为本次发布传播的主线之一[^4][^5]。

## 五、与 Preview 的关系：同架构，不同档位

Step 5 Preview 于 2026 年 9 月 20 日发布，官方称其为面向真实 Agentic 任务的旗舰基座模型，同为 600B 总参／27B 激活、1M 上下文、原生文本与视觉输入，并宣布于 10 月中旬以开放权重形式释出[^7][^8]。

本次 Step 5 延续同一架构，官方表述的变化集中在“效率”——同样完成任务所需 token 与成本显著下降，同时扩展至视频输入[^1][^2]。换言之，Preview 解决“能力是否到位”，Step 5 解决“单位任务成本是否可接受”。

## 六、需要标注的口径差异

发布信息在三个点上存在不一致，均按来源并列呈现：

1. **Preview 的 AA 分数**：阶跃官方 9 月发布稿称 Preview 取得 **44 分**、位居全球开源模型前三[^7]；Artificial Analysis 当前模型页显示 Preview 为 **29 分**[^8]，本次官方对比亦采用 29 分基线[^1]。差异可能源于榜单版本与方法更新，官方未作说明。
2. **开放权重状态**：Step 5 官方仅称“即将发布”[^1]；有第三方报道标题直接表述为“暂时闭源”[^9]。二者一致之处在于——本次发布时权重未开。
3. **平台首页展示**：截至发稿，platform.stepfun.ai 首页主视觉仍为“Step 5 Preview”，而文档站已上线 `step-5` 模型页[^2][^3]。首页素材未同步更新，不代表模型未上线，但对外呈现存在时间差。

## 七、后续关注点

1. **权重与许可**。Preview 采用 StepFun Model License／社区许可，Step 5 的开放时间与许可条款尚未公布，这直接决定其在开源生态中的可用性[^1][^8]。
2. **第三方复测**。40 分与“token 减少 53%”目前主要来自官方与 AA 口径，独立评测（尤其长时 Agent 任务与视频理解）尚待补齐[^1][^6]。
3. **定价与产能**。文档称按输入／输出 token 计费，具体价格与速率限制另页说明；商业化落地价格将直接影响其“低成本”叙事的说服力[^2]。
4. **视频输入的实测边界**。128MB／5 分钟的输入上限，对长视频理解场景构成硬约束，实际可用性需看产品侧封装[^2]。

***

[^1]: 阶跃星辰发布 Step 5 旗舰模型，600B 参数 Sparse MoE 架构（含 @StepFun_ai 帖文全文翻译）- AIHOT, [https://aihot.news/items/v3h3v8b98rs158cldei2dgxf4](https://aihot.news/items/v3h3v8b98rs158cldei2dgxf4)&#x20;



[^2]: Step 5 - StepFun Documentation, [https://platform.stepfun.ai/docs/en/guides/models/step-5](https://platform.stepfun.ai/docs/en/guides/models/step-5)&#x20;



[^3]: StepFun Open Platform 首页 - 阶跃星辰, [https://platform.stepfun.ai/](https://platform.stepfun.ai/)&#x20;



[^4]: 国模认领匿名 HungerG，万亿参数内 AA 榜全球第一，Token 用量爆砍 53% - 智东西（36氪转载）, [http://m.toutiao.com/group/7714291323678769700/](http://m.toutiao.com/group/7714291323678769700/)&#x20;



[^5]: 阶跃 Step 5 发布，重新审视“思考”的成本 - 腾讯新闻, [http://news.qq.com/rain/a/20261201A075VV00](http://news.qq.com/rain/a/20261201A075VV00)&#x20;



[^6]: 阶跃发布全新旗舰 Step 5，1T 以下全球第一 - 腾讯新闻, [https://news.qq.com/rain/a/20261201A0CFLE00](https://news.qq.com/rain/a/20261201A0CFLE00)&#x20;



[^7]: 阶跃发布旗舰模型 Step 5 Preview：向前一步，智能效率的新一代“帕累托前沿” - 阶跃星辰, [https://www.stepfun.com/news/step-5-preview](https://www.stepfun.com/news/step-5-preview)&#x20;



[^8]: Step 5 Preview - Intelligence, Performance & Price Analysis - Artificial Analysis, [https://artificialanalysis.ai/models/step-5-preview](https://artificialanalysis.ai/models/step-5-preview)&#x20;



[^9]: StepFun Step 5 Scores 40 on Artificial Analysis - Times of AI, [https://timesof.ai/2026/12/stepfun-step-5-launch-artificial-analysis-index-40-closed-weights-for-now](https://timesof.ai/2026/12/stepfun-step-5-launch-artificial-analysis-index-40-closed-weights-for-now)&#x20;



[^10]: Step 5 Preview: Day-0 Inference and RL Support with SGLang and Miles - SGLang Blog, [https://www.sglang.io/blog/step-5-preview-day0-support](https://www.sglang.io/blog/step-5-preview-day0-support)
