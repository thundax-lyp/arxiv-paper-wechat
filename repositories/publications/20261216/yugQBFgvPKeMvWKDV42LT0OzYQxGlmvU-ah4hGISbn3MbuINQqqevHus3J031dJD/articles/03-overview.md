---
title: "arXiv Agent 与大模型研究简报｜2026-12-16｜入选论文全览 2/2"
author: "Thundax"
summary: "这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。"
description: "这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。"
---

# arXiv Agent 与大模型研究简报｜2026-12-16｜入选论文全览 2/2

这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。

本期入选论文全览。

## 评测与安全

### 科研智能体能查出多少误导性实验结论

FalseLead: Auditing Research Records for Reliable AI Self-Improvement

🌟🌟🌟

旧实验记录里的错误结论会把后续研究引向歧路。研究重建三十三个真实项目切片，要求智能体只使用当时可查的证据。最强系统每轮平均找到百分之三十八点九的参照问题，合并多系统结果才覆盖更多。参考问题和自动判定部分依赖模型，排序仍受评估口径影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23467)

### 让独立审计决定哪些智能体发现值得报告

Controlling False Discoveries via Auditing Scientific Agents

🌟🌟🌟

科研智能体可以快速试验大量假设，最后挑出的结果却容易带有筛选偏差。研究在独立留出数据上重新核验探索日志中的候选，将五个系统的观察误发现率从百分之十八至六十六压到最高百分之一点三。四个系统也因此少报告了一些真发现，真实数据部分只得到专家可信度评价。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23740)

### 同一任务换个界面，电脑智能体的排名就变了

Beyond Getting It Done: Decoupling What Agents Achieve from How They See and Act

🌟🌟

让模型在屏幕上操作和让它通过文字发指令，测到的能力不同。研究把九十个游戏任务做成两种接口，共享规则和验收逻辑。图形条件下最高模型完成率为百分之六十八点九，换成文本后模型排名出现逆转。样本只有一名人类，文字接口也提供了更明确的对象标识。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22981)

### 更依赖思维链，监控也可能更难

Chain-of-Thought Reliance does not Guarantee Monitorability

🌟🌟

更难的题目让模型更依赖推理过程，但也可能让监督者更难判断它用了什么信息。研究分别检查偏置提示和隐藏副任务。前一类评测的监控表现最多下降三十个百分点，缩短送审的推理记录可追回部分差距。结果来自受控任务，部署中仍应单独验证监控效果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22997)

### 用会话上下文判断智能体消息是否违规

Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic

🌟

一条智能体消息是否违规，有时要看此前承诺和对方权限。研究为逐轮会话标注十七种检查，并训练可适配规则的守卫。在封存测试中，大模型将干净消息的误报控制在百分之二以下。对话来自合成英语样例，实际流量的违规分布仍需重新校准。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23324)

### 用隔离评分比较长程科研智能体

RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement

🌟

科研和工程智能体常在不同硬件、依赖与时限下接受评测。研究把一百零四个任务包装成统一接口，在隔离容器给冻结结果评分。总分接近的系统仍可能在单项评测相差三十到五十分。每个系统在每题只跑一次，相近总分难以建立稳定排序。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23623)

### 在同一指令下检验技能的适用条件

SkillSkepticBench: Auditing Skill Applicability and Precondition Gating via Counterfactual Pairs

🌟🌟

只在技能已经适用的环境测试，无法区分模型先检查过还是碰巧照做。研究用相同指令构造成对工作区，只改变技能的前置条件。预注册实验未证实独立探测优于执行脚手架，修复序列化与预算记录问题后，一项探索性增益也未复现。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23635)

### 核对事实之外，还要核对事实间关系

RelGraph-Judge: Verifying Inter-Claim Relations for Long-Form Factuality Evaluation

🌟🌟

两个事实都是真的，也可能被错误地连成因果链。研究把长答案拆成事实和关系两种核验单元，再检查找到的材料是否也覆盖相邻命题。在关系扰动测试中，成对判断准确率约为百分之八十四；与逐条独立检索相比，搜索少约百分之二十八。自然回答里的关系识别仍可能出错。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23642)

### 怎样脱敏，才能保留智能体出错的证据

When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces

🌟🌟

客服智能体可能用电话号码末几位来核对身份。全换成通用占位符会切断这条线索。研究让完整号码与其片段共享匿名标识，在七十九次留出错误中，定位数从十五次升到二十七次。增益要求识别器先发现大部分完整号码，且样本主要来自同一个智能体。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23685)

### 模型自己的分数能判断哪步推理有用吗

CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?

🌟🌟

数学推理训练常用模型自己的不确定性作为逐步反馈。研究从同一前缀续写不同步骤，比较它们带来的答对概率。最好的内部信号与实测收益的相关性也只有约零点二五。这提示训练效果和信用归因准确度需要分开检查，当前证据限于两种模型和数学题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23691)

### 改过表格后，模型是在读文档还是纠正它

Repair or Recall? Measuring Document Faithfulness with Counterfactual PDF Perturbations

🌟

把文档表格里的答案换掉，模型有时仍会答出旧值。研究同时测闭卷回忆，发现在模型想不起原事实时，仍有约两成的拼写扰动被自动修回；能回忆时接近四成。提高图像分辨率只在一个模型上测试，检验对象限于维基表格。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24622)

### 数据分析问题的口径不清时，模型会主动识别吗

DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics

🌟🌟

问利润涨了多少，毛利和净利可能给出相反答案。研究给同一个数据问题标注多个合理口径，分别考察模型得到条件后会不会算以及能否自己发现歧义。只看答案，提示歧义后的平均召回约百分之七十五，开放条件约百分之四十六。实际产品还可以澄清后再计算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24662)

### 用少量人审选出可自动接受的模型评分

Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search

🌟🌟

模型给出两个看似同样自信的评分，和人类的偏差却可能不同。研究用隐藏表征估计误差，再抽取随机样本由人审，选出可接受的评分批次。在指定平均误差限下，未抽检记录的接受率约百分之四十一。这个保证针对固定批次的均值，不能给单条评分背书。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24822)

### 模型裁判的误判会改写评测结论

From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics

🌟🌟

模型裁判把合格错标为不合格的比例，可能和反方向不同。研究用人工核验估计两种错误，再校正事件率并传播不确定性。一个安全基准的估计从百分之三十四降到二十七，可信区间也明显变宽。该校正不能弥补评测样本没有覆盖的行为。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25066)
