---
title: "arXiv Agent 与大模型研究简报｜2026-12-17｜入选论文全览 1/2"
author: "Thundax"
summary: "两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。"
description: "两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。"
---

# arXiv Agent 与大模型研究简报｜2026-12-17｜入选论文全览 1/2

两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。

本期入选论文全览。

## 智能体系统与工具使用

### 两个人都说我妈妈，助手会记成同一个人吗

My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory

🌟🌟🌟

同一称谓会随说话人改变含义。研究者在共享对话里把相对称谓换成带姓名的称谓，分别核查存储和回答。一套图记忆系统在两种措辞下分别有39段和3段对话出现错存或误合并，每组各120段。显式版本还重复了姓名，差异不能全归因于代词。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25673)

### 私人助手为什么找不到几个月前的关键记录

LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation

🌟🌟🌟

私人委托常省略查找线索。研究者在连续生活委托中分别增强检索、提供对话历史或直接给出来源记录。在六十个未提示回查的长程任务上，直接给出一两条记录后，四个模型的成功率区间从13.3%至35.0%升至61.7%至86.7%。模拟器使用结构化工具，主榜会恢复标准初始状态。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26010)

### 让智能体同时改进多个目标

NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

🌟🌟

单个总分会掩盖多目标冲突。研究者沿当前帕累托前沿寻找薄弱目标，把历次成败按目标整理成可复用的修改经验。四个基准、五个底座的等词元预算比较中，最佳方案总分与前沿覆盖均有提升。换用真实时间或服务费用计价时，搜索优势仍须复测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25663)

### 智能体修补流程时，先试哪一步

PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis

🌟🌟🌟

小模型不善于解释自身失败。研究者让示范生成的程序执行常规动作，用回合成败训练两个探针给修补方案排序。冻结策略后，在模拟家务任务上解出95%的测试题，按结果分配责任比让模型口述病因更快找到修复。科学实验环境的解题率只有59%，任务间差距明显。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25716)

### 上下文压缩后，工具返回值能否复用

Recovering Tool Caches from Mutable Contexts via Projection Steering

🌟🌟🌟

重复返回内容会带着旧前缀的信息。研究者沿表征方向修正历史前缀的影响，仅重算少量位置以恢复缓存和循环状态。在代码与搜索任务中，长工具结果重新适配上下文的速度达到对照的1.46倍，平均准确率接近完整重算。收益取决于长结果重复出现的频率和底座结构。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25827)

### 手机助手如何缩短每一步的等待

BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents

🌟🌟

端侧助手每步都要处理大量画面信息。研究者按无障碍树中的控件归并视觉词元，只保留少量代表信息。一款旗舰手机上的三个基准中，平均每步推理2.05秒，速度是最快基线的2.2倍。无障碍树不完整的应用和低端设备需要单独测量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26032)

### 修代码先改可疑行，测试不过再重写

Remask to Repair: Efficient Test-Gated Edit-First Code Repair for Diffusion and Autoregressive Models

🌟🌟🌟

整段重写会浪费已有的正确实现。研究者先局部填补代码，用测试决定是否升级为整段函数重写。一组函数修复题中，局部优先把每题耗时从14.9秒降到5.7秒，修复率从93.3%变为93.9%。测试覆盖不足时，过早接受局部补丁可能留下隐患。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26721)

### 开放网页助手怎样练习长程操作

MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning

🌟🌟

长流程网页操作难以稳定完成。研究者从监督示范到强化学习分阶段比较训练数据与浏览器操作策略。最大版本在一套在线网页测试达到75.3%，另一套长程测试中完全解决46.0%的任务。网页内容会随时间和地区变化，两个测试的分数无法直接相减。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27067)

### 用下一批反馈检验智能体的自我修改

RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams

🌟🌟

日常反馈有噪声。研究者把本批反馈提出的修改留到后续批次检验，避免用同一批噪声自证。在工业故障分析和公开持续学习测试中，带噪反馈下的留出成绩领先参评基线。持续出现的系统性偏差仍可能通过后续验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25282)

### 自动实验怎样用好失败记录

Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions

🌟🌟

自动试验常重复失败路线。研究者按算法方向归档试验，把改动意图、实现和成绩关联起来，再决定下一轮查哪些代码。三个底座的工程实验显示累积记录有助于选择方案，减少每轮并行尝试却可能增加总词元消耗。比较需要同时计入规划与执行费用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26017)

### 助手再问一句的代价会累积吗

The Price of Asking Again: Optimal Clarification by AI Assistants When Unneeded Questions Accumulate Annoyance

🌟

连续追问会消耗用户耐心。研究者用马尔可夫决策过程描述多余追问如何影响用户下一轮的耐心。在假设的厌烦动态下，约六至八成模拟场景中静态策略与最优值相差不超过万分之一。真实用户的耐心变化没有通过该模拟得到验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26901)

## 大模型推理与规划

### 模型如何学会跳过思考或提前收尾

SkipStop: Self-Distilling Whether and How Long to Think without a Verifier

🌟🌟🌟

统一推理预算浪费简单题的等待时间。研究者冻结原模型观察答案分布何时稳定，分别蒸馏是否思考和何时停止。数学、代码、科学与函数调用联合训练后，生成词元约少四成，准确率接近持续思考模式。教师也会稳定地答错，各领域停止阈值仍需设定。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25461)

### 没有专项后训练，模型也能学会形式规划吗

Can LLMs Plan Without PDDL Post-Training?

🌟🌟

规划进步可能源于同格式训练。研究者审计公开训练语料，在同一规划任务比较基础、直接回答与推理版本。七十亿参数模型的平均解题率依次为零、0.4%和21.9%，推理训练的收益无需大量同格式样本也能出现。审计覆盖公开阶段，无法排除预训练接触过相关知识。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25471)

### 被挤出窗口的信息如何留在快权重里

Fast Weight External Memory

🌟🌟

长文窗口会淘汰早期线索。研究者先训练外部神经记忆重建段落，再让固定窗口模型读取写入的快权重。流式长文和移出文档测试表明，无需在推理时求梯度也能找回早先信息。固定内存有容量边界，不能据此假定逐字无损。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27029)

### 推测解码能否捡回被丢弃的兄弟分支

ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference

🌟

推测失败会浪费已算出的候选。研究者重用目标模型已打分的分支，按历史匹配情况分配候选预算。消融显示恢复兄弟分支能提速，较大树预算下相对优势更明显。低重复输入上构树成本可能吃掉接受长度的收益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26034)

### 文本插删后，扩散模型怎样更新缓存

TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models

🌟

插删会让旧位置编码失效。研究者重新旋转位置发生变化的键，并刷新受双向上下文影响较大的表征。迭代编辑阶段的计算量降至完整重算的约四分之一，得分损失最多1.1分。浮点运算减少幅度不能直接换算成实际延迟。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26137)

### 循环深度模型只为关键位置补足计算

SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language ModelsZuowei Zhang, Xiaotian Li, Siyuan Li, Te Sun, Shipeng Luo, Chenghao Sun, Hanbo Song

🌟

循环计算放大长文预填充开销。研究者开头四个位置保留完整深度，背景缓存跨层映射，按问题再加深重点位置。四个模型节省约六成前缀缓存与预填充计算，多跳问答表现接近完整计算。部分配置与消融使用相同诊断提示，需另测自由生成。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26528)

## 检索增强生成与知识检索

### 相近问题的旧答案何时可以复用

AstralCache: Semantic Caching via Answer Selection and Trusted Reuse with Adaptive Learning

🌟🌟

最相近的问题也可能需要不同答案。研究者汇总相邻答案之间的一致与冲突，再独立判断复用风险。七个文本基准的离线回放中，同等错误预算下，正确复用率相对最强基线最多提高24.47个百分点。线上问题分布漂移会改变邻近样本的参考价值。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26411)

### 压缩检索材料后，哪些论断还有证据

TRIDENT: Post-Selection Evidence Accountability for Token-Efficient RAG

🌟🌟

材料压缩会改变证据选择偏差。研究者固定检索和选择策略，逐项记录段落支持的条件，证据不足时放弃认证。三个多跳问答集上，严格模式控制误认证，放宽认证的选段模式改善了相同预算下的问答表现。选段收益不能沿用严格模式的统计保证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25259)

## 多智能体与协作

### 少数智能体答对时，怎样让团队改主意

ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning

🌟🌟

多数票可能淹没正确的少数意见。研究者让各方先密封下注，再依据价格调整判断，减少公开讨论中的跟风。一组高难题上，找回少数正确答案的比例从讨论法的47.1%升至53.9%，推翻正确多数的比例也下降。不同底座组合优于同一模型重复采样，部署成本需另算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26870)

### 多智能体出错，谁先走错了哪一步

ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems

🌟🌟

多人接力会传播早期错误。研究者从轨迹提取角色、动作与状态，用构建好的模型定位最早的决定性失误。一个底座上责任角色命中率为68.37%，精确定位回合只有37.77%，比逐步询问模型更省词元。定位到角色仍不足以自动回滚具体一步。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26013)

## 大模型训练与对齐

### 科学智能体在哪一步选错了方法

Aligning scientific language-model agents at methodological decision points

🌟🌟🌟

科学软件能跑完也可能选错工具。研究者把文献中的方法要求写成可执行检查，在选错方法的分支重新采样训练。九条工作流中存在看似合理的替代工具，按决策点纠偏比等轨迹和等更新步数的拒绝采样微调更有效。迁移到有争议的科学问题前，先要确定哪些规范能写成检查。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25625)

### 直接改权重带来的涨分有多少来自格式

Can Weight-Space Programming Replace GRPO for LLM Post-Training?

🌟🌟🌟

严格判分把格式错误也算作推理失败。研究者把严格判分拆成格式与内容两部分，再用限制解码做对照。部分权重编辑主要改变结束标记和答案标签，无需训练的解码约束也能取得相近收益。跨任务迁移较弱，严格得分上涨不足以证明推理能力提高。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25872)

### 数学草稿作废后，错误还会影响下一步吗

When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning

🌟🌟

模型可能继续依赖已作废的推导。研究者固定后续解题状态，对比同题和异题错稿，再用成对续写训练策略。一组数学题上，同题错稿条件比常规组内强化学习高12.70个百分点，异题仅高0.40个百分点。换到公开数学题后，整体准确率提高但草稿影响反而扩大。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26098)

### 蒸馏时分别挑选正向和负向修正

Direction-Stratified Distillation: Directional Supervision and Gradient Concentration in On-Policy Distillation

🌟

绝对误差排序偏爱负向信号。研究者按教师与学生的对数概率差分组，在两组内分别保留相同比例的强信号。论文的两组消融中，保留四成位置取得最高平均成绩，避免绝对值排序过多选中负向修正。最优保留比例仍取决于师生差异。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26111)

### 用神经网络学习子词边界

Implicit Neural Tokenizers

🌟

传统切词难与模型联合学习。研究者从字节预测分词边界，再结合语言建模损失与压缩奖励训练。在两个小型语言模型上，替换原分词器后的平均边界综合分达99.6%，每字节编码位数仍高0.6%。复现已有切分的精度不能证明端到端训练必然更好。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26601)

### 用布尔逻辑门预训练语言模型

Towards Pretraining and Scaling Pure Boolean Language Models

🌟

浮点参数占用训练内存。研究者在主干中以四输入逻辑门替代稠密线性层，直接修改连线和真值表。从头训练至两千万词元时，可学习电路优于冻结电路，扩大电路仍有收益。这一规模尚难说明大模型训练的实际吞吐。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25444)

### 语音助手用少量会话参数记住语气

Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models

🌟

语音偏好很难逐轮明确表达。研究者每轮让短窗口学生模仿读取全部历史的冻结教师，把偏好写进会话快权重。两个底座上的人评与模型评审都观察到情绪、韵律和偏好控制改善。逐字回忆仍需历史文本辅助。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25816)

### 一段训练文本能否同时练习多种遮盖方式

Fast Block Diffusion Training via Multi-Mask Context Sharing

🌟

重复编码上下文拖慢块扩散训练。研究者用稀疏注意力共享原文上下文，让不同掩码片段彼此隔离。相同计算预算下，块扩散预训练虽然见到的不同样本更少，表现仍有改善。适配实验按训练步数对齐，比较时要区分两种预算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26899)
