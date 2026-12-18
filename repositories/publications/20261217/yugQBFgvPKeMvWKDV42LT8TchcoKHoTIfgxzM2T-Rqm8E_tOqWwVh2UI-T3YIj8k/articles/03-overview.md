---
title: "arXiv Agent 与大模型研究简报｜2026-12-17｜入选论文全览 2/2"
author: "Thundax"
summary: "两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。"
description: "两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。"
---

# arXiv Agent 与大模型研究简报｜2026-12-17｜入选论文全览 2/2

两个人都说“我妈妈”，助手会把她们记成一个人吗？授权已经过期，裁判还会给同样的操作打高分吗？本期从几组成对实验出发，看智能体在哪一步弄错了人、漏查了记录，或忘了最初的委托。

本期入选论文全览。

## 评测与安全

### 授权过期后，模型裁判会改判吗

C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing

🌟🌟🌟

规则会在执行途中失效。研究者保留操作，只改变决定规则是否生效的一项状态，要求裁判两边都判对。四个领域中，最佳单项准确率达81%，对照组两边都判对的最高平均比例仅18.6%。两项最佳成绩来自不同模型，对照子集也比一般样本更有针对性。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25888)

### 智能体偏离委托时，为什么看起来仍很自信

Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents

🌟🌟🌟

助手可能坚定地执行错误要求。研究者让助手按三项要求选酒店，比较答案分歧与逐项核对委托的监测能力。受到第三方文字干扰时，两种模型的语义熵识别表现接近或低于随机，看到原要求的裁判明显更好。合成任务只需输出酒店名，长文本中的语义聚类尚未检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26947)

### 校准题混入训练后，九成覆盖还能兑现吗

Conformal Prediction Under Calibration Data Leakage in Language Models

🌟🌟🌟

校准样本可能被模型提前见过。研究者冻结模型和测试题，只切换校准样本是否参与微调。一个十五亿参数模型在三组选择题上用答案字母训练两轮后，平均覆盖率从90.0%掉到59.1%。主动重复训练的影响不能外推到预训练偶然看过一次的情形。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27189)

### 智能体防护测试是否也奖励正确放行

Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation

🌟🌟🌟

只看拦截率会纵容一律拒绝。研究者逐项检查一百五十套测试是否有授权动作、正常对照与足够长的交互。只有六十套含正常对照，四十一套给授权动作计分，过度阻拦容易被忽略。综述统计的是评测覆盖，无法直接推算部署事故率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26529)

### 手机助手应该先查、先等，还是现在提醒

ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?

🌟🌟

主动提醒要有依据也要赶上时机。研究者在373段可回放场景中同时核对需求、介入时机以及行动前实际取得的证据。去掉持久状态后，四个模型的长期证据综合分相对下降63.9%至78.2%。人工标定的提醒窗口未必符合每位用户的偏好。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26541)

### 代码跑通后，统计结论有依据吗

StatValidBench: Benchmarking Statistical Conclusion Support in Data Analysis Agents

🌟🌟🌟

统计答案需要满足研究设计。研究者先重建统计目标，执行分析并记录关键证据，交付前逐条核对结论。在七十二道模拟题和二十道公开数据题中，四个模型搭配这一流程时的结论支持度均领先参评方案。研究条件与答案可事先核验，开放探索还需另测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26972)

### 复现实验的评分表也能从验证结果中学习

A Self-Improving Rubric-Generation Agent for Machine Learning Paper Reproduction

🌟🌟

自动评分缺少专家细则。研究者用开发集筛选评分规则生成器的改动，冻结后再评未参与优化的论文。在固定的二十篇论文划分上，三十轮只接受四次改动，留出提交的平均绝对误差从0.1276降到0.0943。所有获选方案均为单阶段生成，复杂评审流程的成本仍待比较。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25198)

### 模型说不知道，也可能因为名字太冷门

Does a Language Model Say "I Don't Know" Because It Lacks the Fact, or Because the Entity Is Obscure?

🌟🌟

拒答未必反映知识缺失。研究者按事实类型和实体热度分层，对照知识测试与拒答行为。一个八十亿参数模型对已掌握的冷门事实有61%拒答，对未掌握的热门事实仅18%拒答。真实实体的热度与知识暴露纠缠，难以判明因果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26014)

### 后果越严重，模型会答得更准吗

Beyond Confidence: Consequences Shift Decision Thresholds in Large Language Models

🌟🌟

风险措辞可能只改变出手意愿。研究者对四个模型保持问题可比，观察后果变化怎样影响提交答案的门槛。高风险描述让模型更少行动，却没有提高准确率或区分对错的能力。真实效用还取决于答错和放弃各自的成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26552)

### 用户中途改主意，界面助手能否接着做

DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents

🌟🌟

用户会在任务执行中改变优先级。研究者让网页、手机和桌面任务在执行中接收新指令，检查改道与恢复。模型既会漏掉必要干预，也会多问，处理优先事项后还可能忘记原任务。预设中断情境只能覆盖真实沟通的一部分。

[阅读论文 PDF](https://arxiv.org/pdf/2612.26760)

## 应用与基准

### 给电路板设计助手配上单元测试

Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design

🌟🌟

几何规则难以覆盖元件电气限制。研究者按仿真任务分配助手，从元件手册提取限值，再交给仿真器判断。十五块开源板上，检查到的元件数是使用相同资料和仿真器的普通助手的2.8倍。设计图上的占位器件可能与最终装配不符，仿真结论仍需实物核对。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27211)
