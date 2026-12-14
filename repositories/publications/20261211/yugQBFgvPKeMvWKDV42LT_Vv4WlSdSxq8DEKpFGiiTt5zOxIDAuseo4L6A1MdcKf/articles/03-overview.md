---
title: "arXiv Agent 与大模型研究简报｜2026-12-11｜入选论文全览 2/2"
author: "Thundax"
summary: "把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。"
description: "把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。"
---

# arXiv Agent 与大模型研究简报｜2026-12-11｜入选论文全览 2/2

把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。

本期入选论文全览。

## 评测与安全

### 工具清单能减少误拒，为什么还会编造工具

A List a Model May Read Is Not a Lookup: In-Context Tool Registries Fix Over-Refusal but Not Fabrication

🌟🌟🌟

模型面对陌生工具名时，既可能拒绝真工具，也可能接受虚构名称。研究者在药物发现助手中列全四十一件工具，分开测两类错误。基础模型误拒率从百分之七十一降至零，虚构率没有显著下降。清单封闭，开放插件环境还需另测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15508)

### 网页助手掉分，究竟是推理失误还是搜索失灵

EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

🌟🌟🌟

在线搜索波动会让同一助手的成绩忽高忽低。作者冻结网页和工具返回，用数值规则核对一百二十道葡语题。离线与在线得分高度相关，但搜索服务退化曾让一个模型少得十五分。材料集中在巴西公共统计，开放写作难以照用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16826)

### 给出成功案例后，模型能自己归纳操作规则吗

ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience

🌟🌟🌟

即使检索找对了案例，模型也可能照搬错误动作。作者为虚构团队设计三百八十四对仅差一个条件的情境，对比案例和明文规则。同一模型读规则时成对答对百分之七十八点九，读案例时仅百分之三十四点六。只测试了一套提示模板。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16090)

### 同一批隐藏状态为何支持相反的结论

Probe Hygiene: Same Hidden States, Opposite Probe Conclusions

🌟🌟

从模型内部读出一个特征，结论可能取决于分析流程。研究者固定隐藏状态，更换探针和数据划分，并加入只看输出的对照。在未见提示上，内部信号对两个模型的排序指标一升一降。能读出信息也无法证明模型决策时用了它。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16903)

### 语音队友早先说错的话会影响后续安全

When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate

🌟🌟🌟

游戏里的智能队友可能在后续对话中延续先前不当承诺。作者审计韩语和英语线上交互，再重建历史让模型接话。历史中助手先前失误越多，安全回应越难维持，删去部分失误有帮助。重建对话不能直接预测线上玩家会如何反应。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17122)

### 让智能体从头训练语言模型，难在哪一步

Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

🌟🌟🌟

单独完成一次训练实验，距离交付下一阶段能用的模型还有多远。作者设计二十九项研究任务，部分任务串联起来传递产物。八个模型中，最佳单次尝试达标率仅百分之三点四。门槛由专家设定，成绩受单节点八卡预算约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17333)

### 怎样判断工具调用前的检查是否可靠

When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents

🌟🌟

同一项检查在不同执行框架中可能得到不同结果。研究者在六套框架中比较异常处理，并复查端到端评测的有效性。修正评测条件后，二十一个模型中有十到十四个排名改变。名次对运行环境敏感，跨版本比较应重新核对条件。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16477)

### 模型分数变了，先看评分标准改了多少

When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation

🌟🌟

后训练用的标签会随评分细则变化。作者固定样本比较不同版本的裁定，再分别微调同规模模型。七百六十组配对投票中，修改细则后有百分之四十六点八翻转。内部数据来自同一生产系统，分歧大小未必适用于其他团队。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16742)

### 金融问答的幻觉检测器怕长文吗

Faithfulness Under Pressure: Evaluating Hallucination Detectors for Financial RAG

🌟🌟

一份完整财报比截取的证据段落更考验核查工具。作者构造正负均衡的金融样本，改变材料长度和判定阈值。检测方法的排名会随测试集改变，部分方法在长输入上漏报严重。合成错误的比例与真实业务可能相差很大。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15528)
