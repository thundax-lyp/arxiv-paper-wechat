---
title: "arXiv Agent 与大模型研究简报｜2026-12-22｜入选论文全览"
author: "Thundax"
summary: "助手还在查票，你临时改了出发日期。新消息能赶在出票前生效吗？出了错，把快照恢复到昨天就够了吗？本期从执行、恢复和审计三个环节看智能体如何处理变化，也追问它从一次成功中学到了什么。"
description: "助手还在查票，你临时改了出发日期。新消息能赶在出票前生效吗？出了错，把快照恢复到昨天就够了吗？本期从执行、恢复和审计三个环节看智能体如何处理变化，也追问它从一次成功中学到了什么。"
---

# arXiv Agent 与大模型研究简报｜2026-12-22｜入选论文全览

助手还在查票，你临时改了出发日期。新消息能赶在出票前生效吗？出了错，把快照恢复到昨天就够了吗？本期从执行、恢复和审计三个环节看智能体如何处理变化，也追问它从一次成功中学到了什么。

本期入选论文全览。

## 智能体系统与工具使用

### 智能体记住的经验，会不会只是一次好运

Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents

🌟🌟🌟

同一个助手做同一百道题，三次得分相差最多7.7个百分点。作者要求每次改动指出失败案例，通过初筛后再复测。两个多模态工具基准上的测试准确率比起点高4.8至10个百分点。这种筛选依赖带答案的验证集，也要多付试跑成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32088)

### 后台任务还没做完，用户改主意来得及吗

O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence

🌟🌟🌟

助手在共享快照上并行处理请求，把尚可撤回的变更合并，提交前检查操作顺序会不会改变结果。相较排队，短请求延迟缩至约十一分之一到十八分之一。两千个模拟世界中仍有平均0.14%的提交违规率，不能承诺绝无冲突。

[阅读论文 PDF](https://arxiv.org/pdf/2612.34304)

### 一次修复，何时才值得变成长期规则

CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

🌟🌟🌟

助手从几道错题学到的规则也会改坏旧答案。研究先比较修好和改坏的数量，再用未参与修改的题检查能否普遍启用。九项测试平均得分77.11，最强对照为68.35。方法依赖可验证结果，整体提升仍可能掩盖部分题型的退步。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35114)

### 推理吞吐接近翻倍，自动优化贡献了多少

Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput

🌟🌟

助手提出改动，独立程序复测速度和质量。单张显卡上的离线吞吐达到初始配置的1.92倍，其中大部分收益来自用户提交的两项改动。前7.9小时里，自动循环本身确认的增幅是13.3%，这段记录还不能说明长期无人值守效果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31832)

### 编程助手跑偏后，改执行记录还要恢复文件

Runtime Intervention for Reliable Coding Agents

🌟🌟

助手已经改动代码时，只提醒它回到原目标，工作区可能还留着错误改动。研究用三个监控助手处理重复探索、目标偏移和未经验证的提交，同步修正执行历史与文件。两套修复测试中解决率相对提升5.73%至17.39%，其他故障仍可能漏过。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32257)

### 一万份技能说明，谁来替执行助手挑选

S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed

🌟🌟

技能库太大时，助手连目录都读不完。研究让独立模型在主对话外筛选候选，只把选中的说明交给执行者。在87项任务中，每次提供一项技能时，两个模型比自行搜索多获18%和23%的奖励。任务奖励与总等待时间仍要分开衡量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.33864)

## 检索增强生成与知识检索

### 检索训练里的错误段落，也许同样能回答问题

ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation

🌟🌟

从一段材料出题后，附近的相似段落也可能支持答案。研究先找出这些近邻，再要求题目能区分它们，让检索和回答模型共用同一组样本。三个专业测试上的表现接近或超过人工监督，但唯一性只在检查过的近邻中成立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32148)

### 只看图谱预览，如何避免把部分当成全部

ActView: Policy-Controlled Evidence Exposure for Knowledge Graph Agents

🌟🌟

关系太多时，助手可能把屏幕上显示的几条当成全部。新方法允许它分步查看关系，后端始终对完整结果执行操作。与固定视图相比，两套测试的精确匹配成绩提高13.1和17.5个百分点。前提是后端能保留并处理完整的中间结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.33402)

### 模型盯着一段话看，回答时真的用上了吗

Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution

🌟🌟

反复出现问题关键词的段落容易获得高注意力。研究比较模型看到和没看到材料时的内部状态，按段落对回答方向的贡献重新排序。通用检索集上，前十排序指标比注意力对照最多高4.1分。方法需要访问内部状态，还要生成短答。

[阅读论文 PDF](https://arxiv.org/pdf/2612.34997)

### 要列出所有相关往事，怎样少漏几条

RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

🌟🌟

询问一段时间内的全部活动时，最相似的几条记录可能漏掉关键事件。研究在写入时建立会话索引，查询时把范围转成逻辑条件，再与原检索结果合并。三套记忆基准上覆盖和回答质量改善，但范围理解错了仍会漏项。

[阅读论文 PDF](https://arxiv.org/pdf/2612.34253)

### 语音助手可以边听边搜，也可以不等结果

SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs

🌟🌟

研究训练语音模型在问题说完前发起检索，随后判断是否需要等待。两套口语问答测试中，19%至34%的问题不用等检索。在额外加入三秒搜索延迟时，平均首词等待最多缩短1.15秒。实验只用了合成语音和单跳问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35317)

## 多智能体与协作

### 智能体团队能否自己决定谁加入、谁暂停

Self-Managing Agent Teams Achieve Collective Intelligence

🌟🌟🌟

研究让每个成员都有权调整团队和整理共享记录，任务推进时可临时增减人手。在一套程序实现基准上，动态团队比固定32名成员的团队高8.9分，成本低43%。评测集中在软件工程，工作能否拆分会影响这种组织方式的价值。

[阅读论文 PDF](https://arxiv.org/pdf/2612.34628)

### 协作时交出文件写权限，原持有者还能改吗

Linden: Linear-Typed Agent Collaboration

🌟🌟🌟

多个助手轮流编辑文件时，旧成员可能继续写入。研究把更新权设计为不可复制、可以转交的资源，允许其他成员保留只读视图。终端测试中，支持委派的系统比普通沙箱高8.1个百分点。证明只覆盖纳入规则的资源和操作。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32083)

### 答案已经有了，还值得请另一位助手吗

MARGENT: Measuring the Marginal Value of Delegation in Agentic Systems

🌟🌟🌟

研究从同一份候选答案出发，分别直接提交和请助手参与，再用最短成功分支教管理模型何时停手。四类选择题中，每题平均求助0.53次，准确率比委派前高17.1个百分点。实验只涉及同一管理模型家族和三种固定助手。

[阅读论文 PDF](https://arxiv.org/pdf/2612.33775)

### 小模型团队怎样接力处理长任务

Scaling Up While Scaling Down: Enabling Coordination for Teams of Smaller Open-Weight Agents

🌟🌟

小模型用满上下文或退出后，谁来接手？研究让成员并行工作，用仓库和消息交接，再补入新成员。八项任务中有六项随团队扩大而改善。128个成员通过了文档转换程序53%的隐藏测试，但与单个大模型比较时还要考虑总开销。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31619)

## 大模型训练与对齐

### 没有标注任务，模型能否自己出题和评卷

RIPPLE: Recursive Parametric Improvement by Proposing, Learning and Judging without Supervision

🌟🌟🌟

同一个基础模型分头出题、解题和评判进度，出题者因题目难度接近解题者的能力边界而获奖。无需人工标注，购物模拟成功率从2.2%升至69.5%。环境差异很大，科学模拟的成功率则从17%升到32.4%。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31742)

### 公开技能说明能变成智能体练习题吗

Skill2Env: Reinforcing Agents with Collective Skills

🌟🌟

研究者把约3400份公开技能转成约8000个可执行终端环境，既用程序检查产物，也对照流程要求评估行为。经过150步强化训练，模型在终端基准上提高9个百分点。通过程序检查仍可能绕开原技能要求的操作步骤。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31936)

### 哪些外部记忆值得写进模型参数

Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents

🌟🌟

一条提示能救回当前任务，撤掉后未必还有效。研究对比保留与移除记忆时的学习方向，挑选有利于独立执行的经验。购物模拟中，无记忆测试分数比常规组内强化学习最高提高12.7%。这是不同规模中的最大相对增幅。

[阅读论文 PDF](https://arxiv.org/pdf/2612.33999)

## 评测与安全

### 智能体恢复快照后，还有多少损害没有消失

Prompt Injection That Survives Recovery in LLM Agents

🌟🌟🌟

助手恢复了本地记录，外部收件人却可能早已拿到消息。作者在40对模拟任务中比较四种恢复方式，并把时钟向前拨。即使还原完整快照，三种模型遭遇的成功攻击中仍有24%至34%留下损害。主实验假设每起事件都能被发现。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31782)

### 让助手在看实验数据前先锁定上线条件

Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests

🌟🌟🌟

每天都查看实验面板，偶然出现的好结果就可能被当成上线理由。研究先让模型提取计划，再由程序强制检查主指标和样本分配等条件。在630项模拟实验中，各模型对陷阱案例的误放率降至0至0.6%。计划本身仍可能被读错。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31884)

### 审计智能体，给对证据比多给日志更有用

AuditTraceBench: What Evidence Does an Auditor Need from an Agent Trace?

🌟🌟🌟

审计者需要判断某个动作是否合规，只有工具名和时间往往不够。研究按问题挑选记录，在125项断言上只用了通用元数据方案41.5%的字节，有依据的回答从66.7%增到85.2%。这一比较使用了手写模板，尚未覆盖真实线上审计。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32716)

### 自主训练的成绩，交给隐藏任务再测一次

Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers

🌟🌟🌟

五个助手在限时限费条件下训练模型，交出最后版本后再用未见任务评分。20次运行中，只有4次提升的置信区间排除零，其中3次集中在同一任务。凡是自行估计提升至少5个百分点的7次运行，独立测得的增幅都更小。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32598)

### 共享记忆没有越权，主人却找不回自己的笔记

Measuring Trust in Persistent AI Memory: Access, Currency, Recall, and Private Memory for Teams of People and Agents

🌟🌟🌟

研究把权限和找回能力分开测。一个产品在370个访问问题中没有返回越权记录，但70道本人查询中只有57道每轮都能找回私密笔记。按照摘要或原始事件分配检索名额，整理记忆的收益还会反转。产品与合成测试由同一团队开发。

[阅读论文 PDF](https://arxiv.org/pdf/2612.32428)

### 有限的人工复核名额应该留给哪些动作

TRIPWIRE: Risk-Calibrated Commitment for Tool-Using Agents

🌟🌟

一次低概率错误也可能无法撤回。研究综合估计出错概率、后果和人工接管后仍失败的风险，优先拦下可避免损失大的操作。相同接管预算下，不可逆损失低于只看不确定性的策略。收益仍取决于能否识别失败和合理估计代价。

[阅读论文 PDF](https://arxiv.org/pdf/2612.33776)
