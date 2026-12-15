---
title: "arXiv Agent 与大模型研究简报｜2026-12-14｜入选论文全览 2/2"
author: "Thundax"
summary: "用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。"
description: "用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。"
---

# arXiv Agent 与大模型研究简报｜2026-12-14｜入选论文全览 2/2

用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。

本期入选论文全览。

## 评测与安全

### 正确工具放在首位，小模型反而更容易选错

The Answer Is Always First, and That Is Where Small Models Are Weakest: Position Bias in LLM Tool Selection on MetaTool Task2

🌟🌟🌟

把正确选项固定在第一位，会让工具选择测验变简单吗？作者让同一工具轮流占据十个位置，在四个小模型上分别自由作答和限制选项。八种组合中七种移出首位后准确率提高，最大增幅为23.3个百分点。样本只含有正确工具的英语请求。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17348)

### 给编程助手一个上报入口，多少问题会被说出来

Flag or Proceed -- Investigating When AI Agents Reach Out to Humans

🌟🌟🌟

编程助手遇到疑点后，联系人的方式会改变它的选择吗？研究者在两个环境中切换留言板、邮件和专用工具等渠道。提供专用入口后，未联系任何人就结束工作的比例从57%降到25%。实验停在发出消息这一步，没有模拟人如何回复。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18640)

### 工具调用成功，目标却已无法完成

When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models

🌟🌟

连续几步操作成功后，助手会不会忽略缺失的最后一步？研究者故意移除必要操作，或保留能运行却无法达成目标的动作，观察五个模型何时停止。局部进展容易诱发提前宣告完成。受控接口对缺失能力的提示程度会影响判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17897)

### 找齐多模态证据之后，助手还会答错吗

Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents

🌟🌟

长期对话里的答案可能分散在视频、图片和多页文件中。作者把检索、推理与记忆管理拆成十一项任务，单独核对相关证据是否全部可见。各系统平均有七成机会拿齐证据，回答仍有损失。人工构造的干扰项和会话分布会影响这个差距。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18117)

### 删掉一句原文，模型内部能看出哪段答案失去依据吗

Token-Level Evidential Support Is Linearly Decodable from the Residual Stream

🌟🌟

同一回答里可能只有一部分得到材料支持。作者替换财报中的证据句，在模型中间层训练线性探针，比较有据与缺据两段的词元得分。在493份回答上，排序曲线下面积达0.862。预先登记的局部性检验失败，分数不能当成每个词独立的真实性概率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18702)

### 找到标注证据就能解释模型的回答吗

Text-Enhanced Mask Probability Optimization for Long-Horizon Span-to-Span Attribution

🌟🌟

长文回答可能依赖很早出现的一段话。作者在黑盒条件下优化遮盖概率，观察删去前文片段怎样改变指定回答的生成概率。强化文字匹配能找回更多标注证据，删除测试的曲线下面积却下降。这种干预只能说明固定答案对输入的敏感性。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17469)

### 不同路径得到同一答案时，怎样估计不确定性

PMI-OE: Propagating Decision Uncertainty to Final Outcomes in Multi-Step LLM Systems

🌟🌟

多步决策中，路径分歧有时并不改变结局。作者采样完整轨迹，按最终结果分组，再把中途选择的不稳定性传给各组，给未见结局留下概率。三项基准上的组件对照支持合并两类信号。结果如何分组仍要按任务定义。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17799)

### 用户补充条件后，生成的界面能跟着改吗

REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces

🌟🌟

新条件有时要求推翻原方案，有时只需保留现状。作者设计五十对相反情形，让助手先追问再改界面，同时核对计划和界面的一致性。六个模型家族在修订阶段的通过率仅为18%至43%，常见问题是漏掉关键约束。成对设计难以覆盖任意需求变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18589)

### 用可控文档拆开解析与问答错误

SynthDocQA: Infinite Ground Truth for File-Grounded Enterprise LLM Evaluation

🌟

文件问答出错，原因可能藏在文档解析环节。研究者先生成带有标准答案的结构化文档，再分别提供原始文件和正确解析的文本。十四个模型中，即便拿到标准文本，最高平均问答准确率也只有55.4%。合成文档的难度由生成配置决定。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17476)

### 多轮医疗办公对话怎样暴露隐私风险

Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions

🌟

单轮问题合规，接上前几轮信息后仍可能越界。作者构造覆盖十类医疗办公流程的495段合成对话，按预设规则分层交给人工和自动评审。两名盲评者在38段抽查中一致率为86.8%。这衡量评审一致性，场景真实性尚未由医疗专业人员评估。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18852)

## 应用与基准

### 从物理定律回到实验步骤

Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?

🌟🌟

会解物理题的智能体能否自己完成实验？研究者重建五个领域的110项基础实验，让九种模型与执行框架组合在约束下操作。即使表现最好的组合也未能完成全部实验，操作失误后未及时纠正是一个障碍。重建实验与直接操作真实仪器仍有距离。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17605)
