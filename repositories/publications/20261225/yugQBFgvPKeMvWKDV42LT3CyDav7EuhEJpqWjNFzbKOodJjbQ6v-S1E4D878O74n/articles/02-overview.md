---
title: "arXiv Agent 与大模型研究简报｜2026-12-25｜入选论文全览"
author: "Thundax"
summary: "一份交接摘要写全了主题，接手的智能体却换了决定。一个城市名已经删干净，助手仍能猜出它。本期追踪信息从哪里来、经过怎样的改写，又凭什么成为下一步行动的依据。"
description: "一份交接摘要写全了主题，接手的智能体却换了决定。一个城市名已经删干净，助手仍能猜出它。本期追踪信息从哪里来、经过怎样的改写，又凭什么成为下一步行动的依据。"
---

# arXiv Agent 与大模型研究简报｜2026-12-25｜入选论文全览

一份交接摘要写全了主题，接手的智能体却换了决定。一个城市名已经删干净，助手仍能猜出它。本期追踪信息从哪里来、经过怎样的改写，又凭什么成为下一步行动的依据。

本期入选论文全览。

## 智能体系统与工具使用

### 报告里有三十五处算错，指出位置为什么没用

From Flags to Fixes: What Should Verifiers Tell LLM Writing Agents?

🌟🌟🌟

面对同一批排放报告，核验器只指出错误并给修改建议时，写作智能体没改对任何一处。单给计算结果修好了33处，两种信息一起给则修好全部35处。实验覆盖十二份报告，还无法说明这种反馈能改善开放式判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40515)

### 删掉城市名，助手为什么还猜得出你住哪

Decomposing the Residue of Deletion Requests in Agent Memory

🌟🌟🌟

研究者为两百位虚构用户设置不同线索。清除完整派生链后，没有其他依据时模型未能恢复目标值。只保留一条指向著名地标的记录，城市恢复率却达98.5%。地标经过刻意挑选，不能把这个比例当作日常删除失败率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41075)

### 智能体改写自己的执行框架，新题上还管用吗

RSIBench: Can AI Agents Improve Their Own Harnesses?

🌟🌟🌟

研究者冻结模型权重，允许智能体依据运行记录反复改写自己的执行框架。留出任务上，一个模型提高8.33个百分点，另一个只提高0.55个百分点。实验能衡量最终版本的迁移效果，还不能分清是提案能力提高还是多轮搜索奏效。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41450)

### 手机上的助手可以先记原话，等提问时再整理

HandyMem: A Live Conversational Memory System for Edge Devices

🌟🌟🌟

手机一边回答一边生成记忆摘要，两件事会争用电量和算力。研究者改为直接存下原话，用规则处理相对日期，回答前再重排。两套测试中，它超过十一种本地配置中的至少九种。旧版开发时接触过部分测试数据，独立留出结果更值得关注。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39825)

### 旅行助手出了错，团队改的是代码还是提示词

Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent

🌟🌟🌟

一家旅行平台让模型理解需求和组织回复，程序负责币种、总价和筛选条件。内部试点的308次行为修复中，八成只改代码。模拟用户测试又产生223条告警，人工确认121条。分工会影响修复比例，不能据此给其他产品规定配额。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40356)

### 说话、听人插话和操作电脑能共用一个模型吗

DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy

🌟🌟

研究者用约457万条配对轨迹，把倾听、说话、委派和操作放进同一套策略。允许双方随时插话时，模型完成了55.7%的任务。但它每秒只选一种控制模式，同一时间片内仍无法一边说话一边发出工具调用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40869)

### 编程助手先自己试，失败后再翻旧记录

Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

🌟🌟🌟

旧补丁可能带偏一次本能成功的修复。研究者只在常规尝试失败后提供记录，并预留可能损失。在由十六个函数构成的四百条回放序列中，预算设为五时，最大净损失从30.8降到四个函数当量。这一保证依赖可靠终审和任务独立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41406)

## 检索增强生成与知识检索

### 搜索找到的数字，可能是智能体先猜的

A Good Hunch: Search Agents Write Part of the Answer Before They See a Result

🌟🌟🌟

研究者追查四个模型的1499次搜索。首次查询里，符合参考答案的数字有99%在首批结果中重现，其他数字也有92%重新出现。看到数字被搜回来，很难判断检索贡献了多少新信息。该分析只追踪数字，复杂论断还要另查来源。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40000)

### 对话记忆窗口变大，候选内容却不够了

What Matters Under a Token Budget? An Empirical Study of Conversational Memory Retrieval

🌟🌟

历史只能放入512个词元时，重排前五十条候选让两组问答准确率分别提高22.6和11个百分点。预算放宽后，一组实验连窗口都填不满，扩大候选池才带来改善。后一个发现来自事后分析，适合用来排查瓶颈。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40094)

## 多智能体与协作

### 交接摘要写全了主题，为什么接手者仍会改主意

State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs

🌟🌟🌟

研究者让智能体分别阅读完整记录和交接文本。即使三个被问到的主题都能找回，仍有32.7%的决定发生变化。交接中，一条待核实的判断可能变成结论。实验只提供三个行动选项，有时多个选项都合理，不能把变化全算成错误。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40097)

### 多请一个模型复核，还是直接让它回答

A Cost Audit of Model Calls, Consensus and Review in an Open-Source Agent System

🌟🌟🌟

在960道选择题上，加入强模型复核后，正确率从80%升至87.7%。让复核者独自作答也有87.3%。研究者沿着最终提示检查每次调用究竟贡献了什么。题目不需要工具，难以据此判断成员各有独家信息时的协作价值。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40969)

### 多个智能体讨论一轮，能发现异常成员吗

Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems

🌟🌟

先观察正常协作，再用把握较大的异常判断训练检测器。研究者在十二种情景中隔离被标记的成员，受干扰任务的准确率由73.4%升至84.3%。这套方法需要一段有代表性的正常记录，还假设每项任务里正常成员占多数。

[阅读论文 PDF](https://arxiv.org/pdf/2612.39801)

## 大模型训练与对齐

### 自己教自己推理，多给参考答案就够了吗

What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast

🌟🌟

研究者构造八种额外上下文，比较同一模型担任教师和学生时的反思程度，再据此调整训练。三个模型家族的六个模型在所测配置下，域内外平均成绩都有改善。均分掩盖了任务差异，不能推断每类问题都能从额外提示中受益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40749)

### 把不同执行框架里的成功经验教给同一个模型

RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

🌟🌟

保留主循环，分别调整计划、工具和记忆等模块，再把表现好的轨迹用于训练。三个基准上，模型平均得分为64.93，静态框架尝试四次的对照为56.55。训练时能覆盖更多难题，因而很难把差异全归于某个模块。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41368)

## 评测与安全

### 一次答对了无解，足以教会智能体停手吗

Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools

🌟🌟🌟

研究者保留智能体看过的所有工具结果，只改一条没查过的返回值，再检查任务是否有解。十五次成功里，六次能找到让判断翻转的情形。这个办法可以指出还缺哪次查询，但只在可枚举的合成环境里验证过。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40487)

### 智能体记得收件地址，就能直接发送吗

Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory

🌟🌟🌟

系统把历史信息和用户委托分开，执行前逐个检查敏感参数是否有有效授权。十组实验中，未授权调用平均成功率为0.84%，正常任务成功率为95.56%。模拟用户澄清偏乐观，真实部署还要处理撤权通知迟到的问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40629)

### 测智能体要跑多少题，先定能接受多大误差

Titrate: Evaluating LLM agents with fewer executions

🌟🌟

用已有智能体的完整成绩回放抽题过程，可以估计何时停测。允许误差为四个百分点时，六个基准在随机切分下的实际覆盖率为91%至97%，目标是95%。部分基准仅有十余个历史智能体，换一批新模型后仍有偏离风险。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40453)

### 用户中途换方向，研究助手能放下旧要求吗

EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?

🌟🌟🌟

研究者给五个模型相同的多轮请求，把543轮报告按继续有效、新增和范围限制分别打分。任务转向时，模型尤其容易写进已不需要的内容，原本满足的要求也会丢失。预先写好的用户请求有利于比较，却无法模拟读完报告才改变想法的过程。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41016)

### 数据库查出的行都对，筛选规则也可能错

Right Rows, Wrong Rule? Testing Text-to-SQL Filters by Recombining Observed Values

🌟🌟

原表恰好没有反例，漏写条件也能选对每一行。研究者重组各列已有取值，专门补测条件边界，在一组答案和选中行都正确的预测中发现348处差异。最少补多少行的证明仅适用于多个区间条件同时成立的查询。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41206)

### 只抽查最可疑的操作，会漏掉哪类违规

Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It

🌟🌟🌟

研究者按违规类型拆开10800次决策，发现按风险排序时，有一类违规在所有测试预算下都比随机抽查更难被发现。兼顾最弱类别能改善覆盖，但需要校准标签，优势也主要出现在漏查特别严重的配置里。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41276)

### 听见警报，语音助手就该打断用户吗

AAC-BENCH: Benchmarking Audio as Context for Proactive Voice Agents

🌟🌟

同一场景换成文字描述或真实声音输入，两个模型的综合分分别从79.7降至55.6、从82.9降至45.8。研究还加入了事先通知过的警报测试，发现识别出声音也未必选对动作。受控场景只能覆盖现实环境的一部分干扰。

[阅读论文 PDF](https://arxiv.org/pdf/2612.40235)
