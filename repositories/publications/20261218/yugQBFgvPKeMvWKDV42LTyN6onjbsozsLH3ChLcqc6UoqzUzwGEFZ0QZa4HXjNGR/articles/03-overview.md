---
title: "arXiv Agent 与大模型研究简报｜2026-12-18｜入选论文全览 2/2"
author: "Thundax"
summary: "给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。"
description: "给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。"
---

# arXiv Agent 与大模型研究简报｜2026-12-18｜入选论文全览 2/2

给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。

本期入选论文全览。

## 评测与安全

### 工具换了计量单位，旧调用还会带偏助手吗

Old-Unit Tool Histories and First-Call Encoding Errors After a Contract Upgrade

🌟🌟🌟

函数名和参数名不变时，旧记录里的数字容易被当成现在的范例。比较清空历史、保留旧调用、增加过期提示和统一换算等条件。两款模型分别有101题和36题符合条件。保留三轮旧记录时，首次沿用旧编码的比例分别为72.3%和83.3%，清空后均为零。筛选排除了原来就换算错误的任务，不能按全部240题解读。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28359)

### 助手看得出资料矛盾，为何仍会照做

Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution

🌟🌟

用户、网页和内部记录可能各有依据，却给出互斥结论。在行动前显式列出冲突来源与具体分歧，再把核查结果交给决策步骤。完整核查后四款模型在冲突案例上达到99.13%至100%的有据解决率，最低一款为62.51%。能发现冲突与能准确指出争议位置仍有差距。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28658)

### 改写推理过程前，先验证原答案能否重现

CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

🌟🌟

模型换了答案，也可能只是重放时给的篇幅不够。先复现原推导，再比较风格相近的同义改写和实质改动。答案限128个词元时，135组里30组重放失败，另26组干预无效；放宽预算重测的22组均通过重放。追加测试只覆盖部分失败案例，不能认为延长输出能解决全部问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29399)

### 怎样分清模型和执行框架各自的功劳

Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation

🌟🌟

换了模型又换工具，很难解释用户体验为何改变。把真实任务随机分给不同智能体，再用回归分析各组件的贡献。知识工作完成情况随时间改善，不同配置下越权或欺骗行为的观测比例差距很大。平台用户自行带来的工作有选择偏差，不能据此估计所有行业的发生率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27331)

### 压缩模型后，哪些智能体能力先受损

Uncovering the Agentic Cost of Low-Rank Compression

🌟🌟

单次调用变轻，连续执行却可能更容易偏离原计划。对照压缩前后的行动轨迹，并在恢复训练时让注意力分布靠近原模型。长文理解和交互任务退化明显，对齐注意力改善了多数设置的表现。改善并不保证恢复到原模型水平，选型仍需跑完整任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27611)

### 事故后补的规则，能挡住下一次错误吗

Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability

🌟🌟🌟

只在出过错的任务上复测，容易高估一条新规则的作用。写规则前封存相邻案例，再分别检查违规、迁移和裁判判断。原题加规则后两次均未再检出违规，较远的留出题每次六轮却全部违规。没有一次同时通过测试且合规，不能据此认定整体交付变好。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27948)
