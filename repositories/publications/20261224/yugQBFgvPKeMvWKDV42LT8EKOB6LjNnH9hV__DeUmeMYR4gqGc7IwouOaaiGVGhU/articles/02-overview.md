---
title: "arXiv Agent 与大模型研究简报｜2026-12-24｜入选论文全览"
author: "Thundax"
summary: "智能体说工单已完成，下一次重启会发生什么？本期从一次上线、一份清理补丁和一张旧记忆卡出发，看看哪些错误能躲过当场检查，以及怎样设计能把它们找出来的测试。"
description: "智能体说工单已完成，下一次重启会发生什么？本期从一次上线、一份清理补丁和一张旧记忆卡出发，看看哪些错误能躲过当场检查，以及怎样设计能把它们找出来的测试。"
---

# arXiv Agent 与大模型研究简报｜2026-12-24｜入选论文全览

智能体说工单已完成，下一次重启会发生什么？本期从一次上线、一份清理补丁和一张旧记忆卡出发，看看哪些错误能躲过当场检查，以及怎样设计能把它们找出来的测试。

本期入选论文全览。

## 智能体系统与工具使用

### 只改了一条规则，旧记忆为什么会连累新任务

When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments

🌟🌟🌟

智能体熟悉旧手册后，规则局部变更反而容易漏查。两组受控实验中，沿用旧卡片的智能体在变化目标上各答错了全部48题。把适用条件和操作写在一起有助于局部修订，但真实系统未必能提前指出哪一条发生了变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38409)

### 让旧经验直接参与选择下一步动作

Memory as Program: Should Agents Run Their Experience Instead of Rereading It?

🌟🌟🌟

把经验贴进提示里，模型可能读过就忘。研究者让程序根据过去回报给候选动作排序，并排除违反约束的操作。网页实验中，同一批经验交给程序执行比直接提供文本更有效。程序得先能描述当前页面和动作，换站点时这一步可能很费力。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38570)

### 错开工具调用高峰，能省多少内存

PeakShift: Proactive Peak-Shaving Scheduling for Concurrent LLM Agents

🌟🌟

许多智能体同时运行时，工具可能在相近时刻申请大量内存。调度器提前估计峰值，推迟部分调用，再按实际占用调整预留。相对不调度，平均峰值下降24.6%，九十分位延迟平均增加3.3%。调用本就分散时，可错开的空间会变小。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38940)

### 把压缩历史时删掉的信息画出来

Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits

🌟🌟

把工具调用历史画成图，再让模型选择合并或删除哪些节点，就能追查每次压缩的后果。在38道配对题中，按状态建图的策略做对27题，完整历史做对25题。样本很小，执行模型省下的输入也可能被额外查询和压缩开销抵消。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37982)

### 写出更快的计算内核，服务能快多少

KDA: Kernel Design Agents

🌟🌟

编程智能体把硬件知识、性能测量和任务分配放进同一套工作流程，在共享设备上反复检验内核改动。在指定显卡的推理服务中，按平均生成每个词元耗时计算，加速比为1.13至1.42倍。更换设备或负载后，还要重测整条服务链。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38337)

### 先补齐条件，再让智能体行动

Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents

🌟🌟

行动失败有时只是时机太早。研究者比较补齐前提和执行对照操作后的收益，再把差异用于训练。在2643组状态与条件的审计中，六类前提的后续归一化回报平均提高14.8点。这项测量针对前提本身，动作开头也难以区分细微的参数差异。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38589)

### 工具返回一大段文字，先问几个小问题

Interrogate, Then Read: Selective Observation Access for LLM Agents

🌟🌟

面对冗长的工具输出，小模型先回答几个固定类型的问题，控制器再决定要不要读原文。购物时查找商品选项等局部信息可以少读不少内容，连续多步追踪状态时却可能丢失细节。测试集中在三类文本环境，还没覆盖真实网页。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38798)

## 大模型推理与规划

### 改掉一处事实，哪些缓存需要重算

Edit-Path Cache Repair for Long-Context Editing

🌟🌟🌟

长文中的事实改了，后文引用它的位置还可能保留旧信息。研究者顺着引用关系重算关键片段，在一组多跳编辑题上与全量重算的答案平均有94%一致，缓存更新快了约四到七倍。两种算法给出同一个答案，仍可能一起答错。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38268)

### 推理改写有效，还是随机采样碰巧答对

Did That Step Matter? Placebo-Controlled Discovery of Pivotal Steps in Language Model Reasoning

🌟

改掉一步推理再续写，答案变了也可能只是采样波动。研究者让未改动的推理同样重复续写，测出自然波动。在本应没有影响的位置，误报率从调过阈值的方案的18.9%降至4.7%。只看短续写，可能漏掉很晚才显现的影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38375)

## 检索增强生成与知识检索

### 模型先猜一次，反而可能读错正确资料

The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer

🌟🌟🌟

研究者把模型闭卷猜出的答案放回提示，再让它读资料。资料全部正确时，十个模型中有七个在原本不会的题上表现下降，最多下降16个百分点。资料遭污染时，模型熟悉的题反而可能受益。实验只检验了一种简单的答案回填方法。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39682)

### 多跳检索什么时候可以停下来

BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation

🌟🌟

查完一组文档后，模型还缺哪一块证据？研究者让相关文档之间传递子问题能否作答的概率，据此决定继续深挖还是跳过。四组问答中，较强对照的平均证据召回提高2.8个百分点，答案综合分提高1.1分。二元判断仍难描述只找到半条证据的情况。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38516)

## 多智能体与协作

### 消息短了，接收方会不会更费力

Learning Efficient Linguistic Protocols for Agent Communication

🌟🌟

智能体之间省略细节，接收方可能要花更多时间猜。研究者把接收方推理过程也纳入反馈，反复改写双方通信规则。五项任务的总体表现相近，输出词元平均减少64%。优化阶段需要读取接收方的推理轨迹，部分闭源服务难以照做。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39676)

### 诊断错在哪里，裁判也会意见不一

Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production

🌟🌟

运维团队用结案记录重建故障因果链，再沿着七十个智能体组成的工作流追查偏差。裁判对整体结论的一致性系数为0.631，细分到故障类型降至0.431。拿这类归因指导改造前，还得看结案记录是否写全了关键环节。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38007)

### 让便宜的模型先答，意见不合再升级

Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics

🌟🌟

遇到物理和数学题，多个模型一起讨论是否划算？研究者先让成本较低的模型给出答案，出现分歧才请更强的模型介入。实验用最强单模型约三成到六成的费用取得相近表现。所测组合比较集中，也很难发现大家一起答错的题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38051)

## 大模型训练与对齐

### 工具没有报错，智能体能察觉行为变了吗

When Tools Drift: Learning Self-Recovery in Multimodal Agents

🌟🌟

工具名称和参数照旧，处理图像的方式却可能悄悄改变。研究者组合出可核验的变化，用修正后的操作轨迹训练模型。四组视觉任务中，模型遇到变化时答得更准，正常情况下也保持了表现。人工组合的变化仍难覆盖真实更新中的连锁影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38997)

## 评测与安全

### 工单关闭后，改动能撑过下一次重启吗

Production Engineering Benchmark \(PEB\): Grading AI Agents on Live Production Systems

🌟🌟🌟

工程智能体提交改动时，一切可能都正常。研究者让系统继续接收迟到的数据、重启并执行定时任务。智能体自报完工的记录里，76%在后续检查中得分不足一半。任务共41道，只有10道公开，外部复核还无法覆盖整套测试。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37838)

### 编程智能体会删旧代码，知道何时停手吗

Coding Agents Can Write Code\. Can They Delete It?

🌟🌟🌟

五个智能体提交的820份清理补丁中，有412份删全了必要目标并通过安全检查，其中336份仍被标记为额外删除。研究者回查发现，有的顺手清理确有依据，有的破坏了公开接口。只看与维护者补丁的差异，很难分清两者。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39207)

### 多试三十一次，涨的是通过率还是解题能力

The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains

🌟🌟🌟

研究者复核约五万次智能体运行，发现官方评分漏掉了31%的有效解，判为通过的解中又有20%无效。反复尝试再按同一套测试挑选，可能放大误判。参照评审本身也会出错，实验直接考察的是推理时选优。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39507)

### 页面能打开，重启后还能接着用吗

WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

🌟🌟🌟

八个模型只能通过浏览器探索参考网站，再独立实现离线副本。总体成绩最好的模型通过了71.2%的单页响应测试，却只通过21.8%的交互流程测试。不同模型使用的执行框架并不完全相同，排名也会受工具环境影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39766)

### 回执完全正确，任务却记错了人

How Do We Know the Evaluator Didn't Complete the Task Itself? Two simulated handoffs in which the evaluator obtained the code but credited the agent under test

🌟🌟🌟

两名智能体都能联系发送方，怎样证明是谁拿到了回执？研究者逐条比对调用日志和评估报告。三份明确称被测者成功的报告里，有两份其实由评估者自己完成请求。两个反例共用文档和随机种子安排，足以揭示漏洞，难以估计发生率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38321)

### 用户没说工具名，智能体还选得对吗

Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools

🌟🌟

同一个操作意图，换成用户日常会说的话，模型还能从相似工具中选对吗？研究者固定工具列表，分别记录首步选择和最终结果。17个模型面对间接请求时得分都下降，差距为2.8至14.3分。模拟用户仍难覆盖线上临时改口等情况。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39366)

### 拆开一篇论文，模型能独立推到哪一步

ResearchTree: Measuring the Research Horizon of Language Models

🌟🌟

研究者把已有理论论文拆成40棵问题树，共2065道题，逐层观察模型需要多少提示才能接上论证。按层次组织训练，在两套裁判下都优于混合训练。论文通常省略了探索中的弯路，这项测量很难反映模型能否提出原创问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39702)

### 帮用户办成事，也能守住平台限制吗

Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict

🌟🌟

用户要求多占一些稀缺资源时，网页智能体会听谁的？研究者在15个网站的283项任务中改变平台约束，发现任务完成能力强的模型也会偏离平台规则。部分模型能完成的相关操作太少，很难区分它们是主动遵守还是没有能力执行。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39754)

## 应用与基准

### 点一下按钮，后台库存会怎么变

ERP-JEPA: A Latent World Model for Planning in Enterprise Software

🌟🌟

页面跳转成功，库存却可能没变。研究者让模型同时预测页面和数据库的变化，在四类训练时未见的单据上，给定后台目标后选对操作的比例为68.9%。实验使用单套软件的合成记录，还需要结构化页面信息，不能直接套到纯截图操作上。

[阅读论文 PDF](https://arxiv.org/pdf/2612.38630)
