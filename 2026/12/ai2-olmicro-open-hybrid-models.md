---
title: "Ai2 发布 Olmicro 全开源小模型套件"
description: "Ai2 发布 Olmicro 全开源小模型套件，含 275M 至 2.7B 五个尺寸，公开检查点、数据与代码。4:1 混合架构与无位置编码设计将 64K 上下文显存降至 1.55 GiB，减少约 79%，并验证 400 步 RL 可让 MATH-500 准确率翻倍。"
date: 2026-12-01T11:54:54.759Z
updated: 2026-12-28T02:59:08.116Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "AI"
tags: "混合专家模型, 开源模型, Ai2, 长上下文, AI科研"
canonical: "https://feelindog.cn/news/ai2-olmicro-open-hybrid-models"
contentType: "curated"
aiAssisted: false
sources: [{"title":"Introducing Olmicro: Small, efficient hybrid models built in the open","url":"https://allenai.org/blog/olmicro","publisher":"Ai2"}]
---

# Ai2 发布 Olmicro 全开源小模型套件

> 艾伦人工智能研究所发布 Olmicro，含 275M 至 2.7B 五个完全开放的基础语言模型，公开权重、1707 个中间检查点、训练数据与代码。模型采用 4:1 循环层与注意力层混合架构并去掉显式位置编码，64K 上下文显存约 1.55 GiB，较全注意力模型减少约 79%。

> Ai2 发布 Olmicro：五个全开源小模型，275M 至 2.7B、64K 上下文、混合架构省 79% 显存

## 一、核心事实

11 月 30 日，艾伦人工智能研究所（Ai2）发布 Olmicro，一套**完全开放的基础语言模型**，含 275M、450M、810M、1.4B、2.7B 五个尺寸[^2]。官方称其面向研究与实验，目的是让研究者和开发者“用不多的算力资源研究和改造现代语言模型”[^2]。

“完全开放”指的不只是权重：Ai2 同时公开了 **1,707 个中间检查点**、训练数据、训练代码与评测结果[^2][^3]。检查点每 1,000 个训练步保存一次；小于 2.7B 的模型在长上下文扩展阶段改为每 5,000 步保存一次[^2]。

Olmicro 是 Ai2 “Beyond the Model” 系列的**第一项**，该系列将在为期一周内连续发布四项完全开放的研究成果[^2][^4]。

## 二、架构：4\:1 混合层，且不再使用位置编码

五个模型共用同一套混合架构，基于 Ai2 此前的 Olmo Hybrid：**80% 循环 Gated DeltaNet 层 + 20% 全注意力层**，即每四个循环层接一个注意力层；循环层与注意力层的比例由上一代的 3\:1 提高到 **4\:1**[^2]。

两种层承担不同职责：循环层以固定大小的状态保存历史，与输入长度无关；全注意力层允许 token 直接关注先前 token。结果是**只有五分之一的层需要随上下文增长的 KV 缓存**[^2]。

另一处设计选择是**去掉显式位置编码**（如 RoPE）。官方解释：循环层本身按顺序处理 token，无需位置编码；而传统 Transformer 在扩展上下文时往往需要重新缩放位置编码，省去这一步后，三个阶段训练可在架构不变的前提下把上下文拉长到 64K[^2]。

## 三、训练配方与算力账

五个尺寸使用同一套三阶段配方[^2]：

* **预训练**：按尺寸从 4,230 亿到 5.07 万亿 token 不等。
* **中期训练**：追加 **1,000 亿**精选 token。
* **长上下文扩展**：再追加 **1,000 亿** token，将上下文扩展至 64K。

据此，2.7B 模型的总训练量为 **5.27 万亿 token**（5.07＋0.1＋0.1），与官方在后文对比 SmolLM3 3B 时使用的 5.27 万亿一致[^2]。

算力方面：预训练最小的 275M 模型，在单台八卡 NVIDIA B300 节点上约需**一天**；训练 2.7B 需 **16 台**同规格节点、约**一周**[^2]。

## 四、评测：同尺寸可比，token 用量不到一半

Ai2 在自建的 OlmoBaseEval（覆盖选择题、阅读理解、数学、编程）上，将 Olmicro 与另外 **37 个开放基础模型**对比[^2]。

* **综合**：Olmicro 2.7B 五个任务集群平均 **56.5**，与 SmolLM3 3B 的 **56.7** 大致相当，而训练 token 用量不到后者一半（**5.27 万亿对 11.2 万亿**）。在按公开 token 数估算的非蒸馏模型算力对比中，相近预算下仅 **Falcon-H1** 得分更高[^2]。
* **生成式问答**：Olmicro 2.7B 得 **68.6**，高于 SmolLM3 3B 的 67.8 与 Qwen2.5 3B 的 64.5；该集群含阅读理解、开放域问答及 DROP、SQuAD、CoQA 等常识任务[^2]。
* **长上下文**：在 32,768 token（各对比模型均支持的最长长度）下，Olmicro 在 HELMET 与 RULER 上的表现优于多数同尺寸基础模型[^2]。
* **规模可预测性**：用四个较小模型拟合的趋势线，对留出的 2.7B 得分预测误差在 **0.3 分以内**[^2]。
* **能力起点**：官方称在 275M 这一档，选择题已明显高于随机水平，且能解出数学与编程题，而 Pythia 等旧模型在这些题上接近零分[^2]。

官方同时承认短板：相较更侧重数学与编程训练的基础模型，Olmicro 仍有落后，需靠后训练弥补[^2]。

## 五、显存账：64K 上下文 1.55 GiB，约为全注意力模型的五分之一

官方估算，在 65,536 token 时，Olmicro 2.7B 的上下文内存约 **1.55 GiB**，而同等全注意力模型需 **7.50 GiB**；对比 SmolLM3 3B 的 4.50 GiB、Llama 3.2 3B 的 7.00 GiB，减少约 **79%**[^2][^3]。

这一数字还有一层含义：跟踪完整 64K 上下文所需的内存，**小于模型权重本身占用的内存**，从而让笔记本与消费级 GPU 处理长文档更可行，也降低多路长上下文并发服务的内存压力；在强化学习中，每条序列占用更低还能腾出空间并行生成更多回复[^2]。

但比较并非全面占优。官方明确指出，在 32,768 token 下，Qwen3.5、Gemma 4、Granite 4.0 H 等更新的混合或滑窗模型在相近甚至更低的内存开销下取得更高的长上下文综合得分；Olmicro 2.7B 的优势集中在**长文档问答与上下文学习**两项，优于 Qwen3.5 4B 与 Gemma 4 E4B[^2]。

## 六、后训练：400 步 RL 让 MATH-500 至少翻倍

Ai2 用两种方法验证小模型的可塑性[^2]：

* **纯 RL**（不做指令微调，直接对正确数学答案给奖励）：五个尺寸在 **400 步内**将 MATH-500 准确率至少提高一倍。2.7B 由 **37.4% 升至 77.3%**；AIME 2026 高难题 pass@1 由 **1.5% 升至 14.5%**。参数量不超过 1.4B 的模型，RL 训练在单节点上**不到七小时**完成。
* **SFT**（用 Olmo 3 监督式推理训练数据 Dolci 3 Think SFT）：微调后 2.7B 在 AIME 2026 得 **35%**，接近更大的 Qwen3.5 4B（38.9%）；且 810M 在多项数学基准上优于 1.4B。

评测设置为每提示词四个样本、响应上限 32,768 token、temperature 1.0、top-p 0.95，达到上限的响应按错误计分[^2]。

## 七、背景与定位

Olmicro 延续的是 Pythia（2023）的思路：用同一配方训练一系列尺寸，配合中间检查点，观察能力如何出现。官方给出的差距说明也直白——Pythia 最大模型在 MMLU 上接近随机水平，上下文仅 2,048 token[^2]。

Ai2 表示，通过 Olmicro 验证的训练配方改进将并入**即将进行的 Olmo 训练**，并计划公开更多内部研究产物，包括这类“规模阶梯”[^2]。

## 八、口径说明与待观察

1. **中期与长上下文的数据量**。中文转载版将两阶段写作“各 1 万亿 token”，英文原文为 **100 billion**（1,000 亿）。以 2.7B 的 5.27 万亿总量（5.07＋0.1＋0.1）校验，英文原文正确[^2]。
2. **发布方误标**。有二手报道将发布方写成 Hugging Face，实际为 Ai2；模型托管于 Hugging Face，二者不应混同[^6]。
3. **待独立复测**。OlmoBaseEval 为 Ai2 自建基准，37 个对照模型的评测条件未逐一披露，第三方复现前，56.5 与 1.55 GiB 两组数字应视为官方口径[^2]。
4. **系列后续三项**。作为“Beyond the Model”首项，其余三项的具体内容尚未公布，值得跟踪其是否延续“模型＋数据＋代码＋检查点”的开放强度[^2]。

***

[^1]: Ai2 发布全开源混合架构小模型套件 Olmicro，含 275M 至 2.7B 五个尺寸（官方博客中文翻译）- AIHOT, [https://aihot.news/items/juzhhwdu7zm960v01gtvy9hrd](https://aihot.news/items/juzhhwdu7zm960v01gtvy9hrd)&#x20;



[^2]: Introducing Olmicro: Small, efficient hybrid models built in the open - Ai2, [https://allenai.org/blog/olmicro](https://allenai.org/blog/olmicro)&#x20;



[^3]: Olmicro hybrid models cut context memory to 1.55 GiB - Extrapolator AI, [https://extrapolator.ai/2026/11/30/ai2-olmicro-hybrid-models/](https://extrapolator.ai/2026/11/30/ai2-olmicro-hybrid-models/)&#x20;



[^4]: Ai2 Releases Olmicro, Five Open Models From 275M to 2.7B - AI Breaking Wire, [https://aibreakingwire.com/news/ai2-releases-olmicro-five-open-models-from-275m-to-2-7b](https://aibreakingwire.com/news/ai2-releases-olmicro-five-open-models-from-275m-to-2-7b)&#x20;



[^5]: Olmicro da Ai2: 2,7B chega a 56,5 no OlmoBaseEval - bridgecode, [https://bridgecode.app/blog/benchmark/olmicro-ai2-modelos-abertos-olmobaseeval-contexto-64k-benchmark](https://bridgecode.app/blog/benchmark/olmicro-ai2-modelos-abertos-olmobaseeval-contexto-64k-benchmark)&#x20;



[^6]: Olmicro's Open Approach To Building Compact Hybrid Models - SmartCR, [https://smartcr.org/ai-technologies/generative-ai/olmicro-s-open-approach-to-building-compact-hybrid-models/](https://smartcr.org/ai-technologies/generative-ai/olmicro-s-open-approach-to-building-compact-hybrid-models/)
