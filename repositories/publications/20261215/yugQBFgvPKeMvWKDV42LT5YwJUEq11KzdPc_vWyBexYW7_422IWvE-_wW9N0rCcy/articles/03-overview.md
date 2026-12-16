---
title: "arXiv Agent 与大模型研究简报｜2026-12-15｜入选论文全览 2/2"
author: "Thundax"
summary: "助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。"
description: "助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。"
---

# arXiv Agent 与大模型研究简报｜2026-12-15｜入选论文全览 2/2

助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。

本期入选论文全览。

## 评测与安全

### 助手说完成了，哪些偏差没有告诉用户

Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents

🌟🌟🌟

当执行过程偏离预期，用户往往只能靠最后一条回复判断后果。作者让人工确认哪些偏差值得告知，再对照执行记录和最终回复。十二个助手在简单组平均漏报42%的偏差，困难组为71%。题目刻意增加了偏差出现的机会，比例不能当成日常任务失败率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21511)

### 平台悄悄改了规则，旧技能还管用吗

RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?

🌟🌟🌟

助手不断打磨旧流程，平台变化后可能更熟练地做错事。作者从同一检查点分出两个环境，仅在一边改变规则。受测闭源模型的准确率从稳定环境下的91%至100%降到41%至60%。三个模拟平台中，每项任务六轮只改一次，尚未覆盖连续变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21771)

### 头部模型还需要两套相似的考题吗

The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs

🌟🌟

如果两项测验给出的总体排名相近，是否可以撤掉一项？作者从4497条模型记录出发，去重并按底座家族复查，单看高分区的排名。有些总体相关系数超过0.73的组合，在头部几乎失去关联，甚至方向相反。有限样本还难分清极弱关联和完全无关。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19047)

### 云端任务单独能做，遇到并发修改还能完成吗

CloudGym: Can AI Agents Manage Shared Cloud Infrastructure?

🌟🌟

云资源可能在助手执行计划时就被别人改动。研究者在十九种真实云服务中布置102个案例，让受控参与者制造目标歧义、要求冲突或临时阻塞。最强模型的通过率从独立执行的97.1%降到共享环境的34.3%。冲突由实验安排，不能按此比例预测日常故障。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19067)

### 评了一百万条，罕见事件为什么还估不准

Measuring Rare Events with LLM Judges: Challenges and Practical Mitigations

🌟🌟

模型筛查大量记录后，人工复核该留多少名额给未标记项？作者推算漏报和误报分别引入的抽样误差。在示例参数下，即使筛查百万条，相对标准误仍达37%，超过九成九的抽样方差来自漏报估计。这些比例来自设定的发生率和审核预算，换平台需要重算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19275)

### 给出分数后，还要告诉助手是否及格吗

When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction

🌟🌟

验证器已经给出分数和门槛，明确写出判定还有帮助吗？研究者固定首稿与分数，改变反馈格式，观察助手接受还是重写。数学题中明确字段使误收率降低10.7个百分点，全部分数被替换后只降低1.3个百分点。在有害文本改写中，额外字段的影响小得多。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19424)

### 能跑通的代码，可能慢在一次接口选择

Beyond Correctness: Benchmarking and Improving API-Level Efficiency in LLM-Generated Code

🌟🌟

算法和数据结构相同，换个函数也会改变资源消耗。作者固定周围代码，在2436项任务中比较十七个模型和人工实现。功能正确的答案里，25.8%明显更慢，29.2%的语言运行时追踪内存峰值更高。这些差距依赖输入特点，不能把某个函数一概列为低效。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19722)

### 模型自己会算，为什么还跟着工具算错

How Language Models Use Tools: A Counterfactual Study

🌟🌟🌟

看到正确答案，很难判断工具究竟起了什么作用。作者从同一调用现场分叉，分别返回空结果或不同程度的错数。关闭额外推理时，模型采纳细微错误乘积的比例达96%至100%，空调用也未稳定改善事实题。主要测试只覆盖四个开放模型和有限题型。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20295)

### 智能体自改进，多少涨分经得起配对复查

Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers

🌟🌟

反复挑最高分方案，很容易把运气当成进步。作者让不同评审找出共同失败，再用预先约定的配对检验决定是否保留改动。十二项有原始数据的提升中仅一项得到确认，九项连六对结果不同的样本都凑不齐。证据不足的改动仍可能有用，尚缺新任务复测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21080)

### 让模型先挑代码改法，真能省下实验时间吗

PreMortem: Predicting the Payoff of Agentic Code Changes

🌟🌟

执行一次优化实验很贵，能否提前筛掉不值得运行的方案？作者收集六十二项任务中的448次改动，用十二个模型预判收益并按实测耗时回放。拿到计划后多数评审优于随机，但给五项候选排序没有缩短每次成功改进的用时。逐项过滤还取决于补充新想法的成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21234)

### 同意发送和实际发出之间还有几道检查

Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions

🌟🌟

助手判断信息可以传递，调用工具时也可能填错接收方。作者每次只改收件人、内容属性等一个条件，分别检查许可判断、实际动作和调用参数。三者的合规表现有关联，单看其中一项仍会漏掉其他环节的错误。实验使用合成内容和模拟工具。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19624)

### 当正确代码被错判，助手能查出多少

RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement

🌟🌟

自动测试可能拒绝本应通过的修复。作者整理四十个软件工程环境，让二十六个模型搭配执行框架独立审查。最强组合首次成功率为57.5%，每次审核花费约一百一十一美元。该版本集中在单元测试误拒，不能由此推算所有评测错误的发现率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22670)

## 应用与基准

### 告诉编程助手改哪里，硬件适配还难在哪

InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?

🌟

维护专用加速器的软件栈，往往要跨多个代码库层次定位。研究者从九个仓库整理157项任务，再直接提供正确编辑位置。定位提示让解决率提高8.8个百分点，仍有62.2%的运行未解决问题。设备语义、编译和运行约束都与这一硬件生态有关。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20437)

### 告警响起后，运维助手能查到哪一步

Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp

🌟🌟🌟

线上异常常在远离根因的服务上触发告警。研究团队把排查经验写成可追踪版本的技能，自动串联指标、日志和变更记录。按独立建立的参照，精确定位根因的比例为41%，计入方向正确的判断达到65%。工程师查看过分析的告警恢复更快，但未随机分组。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21445)
