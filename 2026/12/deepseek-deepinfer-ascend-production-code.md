---
title: "DeepSeek 开源昇腾生产级推理代码"
description: "DeepSeek 于 12 月 1 日开源 DeepInfer 昇腾平台生产级推理代码，覆盖核心算子、通信与内存管理、推理流程与任务调度优化。官方数据显示 98.44K 输入下 P50 首字时延 277ms、输出 137.9 tps，但竞品对照绝对值更高，经济性仍需成本数据验证。"
date: 2026-12-01T14:05:05.545Z
updated: 2026-12-09T06:21:23.339Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "推理框架, 昇腾, 国产算力, DeepSeek, 开源"
canonical: "https://feelindog.cn/news/deepseek-deepinfer-ascend-production-code"
contentType: "curated"
aiAssisted: true
sources: [{"title":"DeepInfer 仓库地址","url":"https://github.com/deepseek-ai/DeepInfer","publisher":"GitHub"},{"title":"【电报解读】DeepSeek 开源生产级昇腾推理代码","url":"https://www.cls.cn/detail/2550014","publisher":"财联社"}]
---

# DeepSeek 开源昇腾生产级推理代码

> 12 月 1 日，DeepSeek 开源 DeepInfer 在华为昇腾平台的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度。官方实测显示，在 98.44K 平均输入、97.2% 缓存命中下，P50 首字时延 277ms、输出速度 137.9 tps。但公告中竞品对照数据全面更高，经济性结论仍需成本侧数据支撑。

> DeepSeek 开源 DeepInfer 昇腾平台生产级推理代码：98K 输入下 P50 首字时延 277ms

## 一、核心事实

12 月 1 日，DeepSeek 正式开源 DeepInfer 在华为昇腾平台上的**生产级推理代码**[^1][^2]。官方称，本次开源版本系统性地优化了核心算子、通信与内存管理、推理流程与任务调度等环节[^1]。

据官方公告，基于本次优化，DeepInfer 在昇腾平台上实现了“全球第一梯队的低延迟和经济性”，并在生产环境中承接 DeepSeek V4.1 Flash 的大规模用户流量[^1][^2]。

这并非 DeepInfer 的首次开源。该框架已于 10 月 20 日整体开源，同步释出生产级 Token 编解码组件 deepseek-recipe[^3][^4]。12 月 1 日的发布，是在既有框架之上补齐**国产算力平台的生产部署代码**。

## 二、开源内容

官方通报的优化范围集中在四个层面[^1]：

* **核心算子**：针对昇腾架构重写的计算内核。
* **通信与内存管理**：面向多卡协同的通信路径与显存/内存调度。
* **推理流程**：prefill 与 decode 两阶段的执行组织。
* **任务调度**：批处理与请求编排。

DeepSeek 表示，希望通过开源全套源代码，帮助更多团队加速完成在国产算力上的部署与优化，“进而加速推进技术普惠”；并称“期待在不久的将来，更强大的智能跨越算力门槛，惠及更多组织与个人”[^2]。

## 三、生产实测数据

官方公告以 DeepSeek-V4.1-Flash 在 **昇腾 950DT-PC16 UBL128** 机型上的线上运行数据为证，观测时段为北京时间 2026 年 12 月 1 日 18\:00—18\:30，配置 24.1 卡[^2]：

**Prefill 阶段**

* 每卡满载吞吐（不含缓存命中）：**26.03K tps**；含缓存命中：**929.6K tps**。
* 平均输入缓存命中率：**97.20%**。
* 首字时延（TTFT）P50：**277ms**；P90：**459ms**。
* 平均输入长度：**98.44K tokens**。

**Decode 阶段**

* 每卡吞吐：**7.409K tps**；输出速度：**137.9 tps**（财联社口径为 138 Tokens/s）[^1][^2]。

**缓存与收益**

* KV cache 不活跃后保存时间：**大于 72 小时**。
* 每卡每小时收入（按闲时价格，prefill 按 80% 负载计）：**17.6 美元 / 117.9 元**。

计价口径为：缓存命中 0.02 元/百万 token、未命中 1 元/百万 token、输出 4 元/百万 token，汇率按 1 美元兑 6.7 元折算[^2]。

## 四、需要谨慎读的一处对比

同一张表中列有“某竞品”的对照数据，其绝对值**全面高于**昇腾方案[^2]：

* 每卡满载吞吐：77.74K tps（对比 26.03K）；
* 含缓存命中吞吐：2.776M tps（对比 929.6K）；
* TTFT P50：205ms（对比 277ms）、P90：380ms（对比 459ms）；
* 输出速度：238.9 tps（对比 137.9）；
* 每卡每小时收入：47.5 美元 / 318.1 元（对比 17.6 美元 / 117.9 元）。

因此，“第一梯队的经济性”这一表述，需要结合**成本侧**数据（单卡采购/租赁成本、电价、单位 token 综合成本）才能成立；公告未披露竞品的成本项，也未说明“经济性”的具体计算方式。目前可确认的是：在 98K 长输入、97.2% 缓存命中的真实流量结构下，该方案达成了 277ms 的 P50 首字时延与 137.9 tps 的输出速度[^1][^2]。

## 五、背景：DeepInfer 是什么

DeepInfer 是 DeepSeek 的内部推理框架，10 月 20 日全面开源，采用 **Apache 2.0** 协议；配套的 deepseek-recipe 采用 MIT 协议，与官方 API 的处理逻辑完整对齐[^3][^4][^6]。

据其文档与发行说明，框架支持的模型为 **DeepSeek-V4.1-Flash**，目标硬件为 **NVIDIA SM100 GPU 与华为昇腾 950 NPU**；功能包括优化内核（FlashMLA、DeepGEMM、DeepEP、TileKernels、DeepSelect 及 TileLang 定制内核）、并行策略（Attention DP／平衡 CP、MoE EP＋EPLB）、DSpark 与置信度调度验证、SWA 有界重放、零开销批调度器、批不变推理、确定性采样与结构化输出[^7][^8]。

上一轮（英伟达侧）公布的生产数据为：单集群日吞吐 **155 万亿 token**，平均输入 77K token、首字时延约 400ms、生成阶段 230 token/s（代码场景可达 300）、约 96% 输入命中缓存，按谷电价每卡每小时收入 **38 美元**[^5][^6]。

两轮数据对照可见一个共性：**极高缓存命中率（96%—97.2%）是这套经济性叙事的支点**——长输入、重复前缀的真实流量结构，比峰值算力更能决定单位成本[^2][^6]。

## 六、行业意义

财联社在报道中援引机构观点称，此举意味着生态协同能力进一步增强，将对国产 AI 算力适配国产大模型形成积极示范[^1]。

更直接的背景是政策与供给两端同时推进：11 月 26 日，广东发文鼓励算力中心优先使用国产算力芯片[^1]。DeepSeek 以“生产级代码＋线上实测数据”的方式开源，等于把国产算力能否承接头部模型流量的验证，从实验室指标推进到业务口径。

## 七、后续关注点

1. **成本侧数据是否会公开。** 若官方后续披露单位 token 综合成本或卡时成本，才可与吞吐、时延数据合成完整的“经济性”结论[^2]。
2. **适配范围。** 当前开源版本以 V4.1-Flash 与昇腾 950DT 为主，其他昇腾型号、其他模型的支持节奏尚未说明[^7]。
3. **社区可用性。** 生产集群数据不等于本地部署结果，社区实际部署效果需看后续复现[^8]。
4. **与英伟达侧的对照。** 两套硬件上的缓存命中率、时延与收入数据是否可横向比较，取决于流量结构是否一致，官方未作说明[^2][^6]。

***

[^1]: 【电报解读】DeepSeek 开源生产级昇腾推理代码 - 财联社, [https://www.cls.cn/detail/2550014](https://www.cls.cn/detail/2550014)&#x20;



[^2]: DeepSeek 开源生产级昇腾推理代码，加速国产算力换挡（含官方公告与实测数据表）- 搜狐, [https://m.sohu.com/a/1109008414_121627717/](https://m.sohu.com/a/1109008414_121627717/)&#x20;



[^3]: DeepSeek 宣布将内部推理框架 DeepInfer 全面开源，目标实现大模型普惠 - IT之家, [https://next.ithome.com/archiver/1/015/429.htm](https://next.ithome.com/archiver/1/015/429.htm)&#x20;



[^4]: DeepSeek 开源推理框架 DeepInfer，兼容英伟达与昇腾 - 凤凰网科技, [https://original.ifeng.com/c/8xNa7mI3a8J](https://original.ifeng.com/c/8xNa7mI3a8J)&#x20;



[^5]: DeepSeek 全面开源推理框架：单集群日吞吐 155 万亿 Token，每卡每小时收入 38 美元 - 华尔街见闻, [http://m.toutiao.com/group/7698674055075758642/](http://m.toutiao.com/group/7698674055075758642/)&#x20;



[^6]: 突发，DeepSeek 重磅开源核心推理引擎 - 36氪, [http://m.toutiao.com/group/7698715585747763738/](http://m.toutiao.com/group/7698715585747763738/)&#x20;



[^7]: DeepInfer 项目说明（功能与硬件支持）- B Lab／GitHub 镜像, [https://b-lab.team/en/content/5e963c33-ae97-4bd1-825e-ecdc567cee44](https://b-lab.team/en/content/5e963c33-ae97-4bd1-825e-ecdc567cee44)&#x20;



[^8]: DeepInfer 开源离线推理引擎说明（许可证与文档归属）- deepinfer.run, [https://deepinfer.run/zh/](https://deepinfer.run/zh/)&#x20;



[^9]: DeepInfer 仓库地址- GitHub, [https://github.com/deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)
