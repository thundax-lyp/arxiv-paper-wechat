---
title: "arXiv Agent 与大模型研究简报｜2026-11-30｜入选论文全览"
author: "Thundax"
summary: "智能体能否在读到新资料后调整计划，又守住用户授权？本期从运行时权限和技能回归出发，比较怎样修复过时记忆、检验搜索经验，以及为何同一套技能换到真实执行框架就可能改写模型排序。"
description: "智能体能否在读到新资料后调整计划，又守住用户授权？本期从运行时权限和技能回归出发，比较怎样修复过时记忆、检验搜索经验，以及为何同一套技能换到真实执行框架就可能改写模型排序。"
---

# arXiv Agent 与大模型研究简报｜2026-11-30｜入选论文全览

智能体能否在读到新资料后调整计划，又守住用户授权？本期从运行时权限和技能回归出发，比较怎样修复过时记忆、检验搜索经验，以及为何同一套技能换到真实执行框架就可能改写模型排序。

本期入选论文全览。

## 智能体系统与工具使用

### 源事实一改，哪些智能体记忆真的需要重算

When Does a Memory Descendant Need Repair? Structural Lineage vs\. Stale State in Persistent Agent Memory

🌟🌟🌟

智能体保存的结论可能来自许多历史记录，但源事实更正后，实际变错的结论往往只占一部分。研究沿实质支持关系寻找待修复记录，在受控图中覆盖百分之九十五至一百的过时状态，并减少近半重算。公开问答链的节省更小，实验假设上游纠正已知。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35443)

### 技能更新入库前，先复测旧行为

Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents

🌟🌟

系统从历史轨迹提炼结果、过程和禁止行为断言，为每个技能建立版本化回归检查。候选更新根据检查结果提交、修复或回退，实验中旧任务保留准确率提高八点三至十一点四个百分点。模型裁判会误判，旧断言也可能把原有错误固化，需定期复核。

[阅读论文 PDF](https://arxiv.org/pdf/2611.36802)

### 把生产作业的恢复权留给确定性流程

Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers

🌟🌟

科研计算的故障可能出现在作业、队列或归档之间。作者让智能体通过只读工具诊断并提出修复，人审通过后再由持久化程序执行。两个中心的部署记录中，规则恢复了一千六百七十七项远程错误中的七百三十一项，十五次迁移未出现重复运行。结果来自同一种计算流程。

[阅读论文 PDF](https://arxiv.org/pdf/2611.34958)

### 维护技能库时，让规则和调用范围一起更新

EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents

🌟🌟

同一条技能改动有时会帮到一组任务，却破坏另一组任务。研究把共用规则、领域技能和路由一起优化，按受影响任务比较修改前后表现。五个模型相对各自最强对照的平均增益为四到六点八个百分点。方案需要反复运行，效果也取决于任务划分和归因质量。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35621)

### 机器人如何用固定空间记住不断增长的视觉历史

MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory

🌟🌟

高层决策模型将过去画面压到固定大小的循环状态，只读临时副本来决定下一个子目标和对象。使用相同低层执行策略，十六项具身任务平均成功率为百分之五十七点三，高于最佳对照的四十二点五，中位决策耗时一百五十八毫秒。结果限于一个基准。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35688)

### 把重复的智能体任务编译成受限工作流

Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks

🌟🌟

研究从成功轨迹提取执行图，把工具操作、有限选择和开放生成交给对应节点。留出的重复任务用实际应用状态验收，检查工作流能否减少通用模型介入。节点划分有助于约束成本和输出，但实验任务族较少，遇到流程变化较大的工作仍需单独验证。

[阅读论文 PDF](https://arxiv.org/pdf/2611.36322)

## 大模型推理与规划

### 让空间推理的错误指向具体一步

DATUM: A System of Syntactic Kernel and Semantic Wrapper for Trustworthy LLM Spatial Reasoning

🌟🌟

系统先把方位、距离等自然语言主张转成有类型的空间陈述，再用几何规则逐步核查和报告异常。在五百八十五条推理中，覆盖约百分之八十五至八十七时，判错调和分达到零点九五。遇到内核未定义的目标可能无法裁定，转写错误也会影响输出。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35600)

### 快速决策怎样同时参考近期历史和规划目标

Bayesian Language Decision: Looking Back and Planning Ahead

🌟🌟

分层智能体在两次规划之间需要自行挑选行动。研究让同一冻结模型分别读入当前观察、近期事件和规划目标，再用目标对不同动作的影响修正历史先验。三个决策器、四个环境的平均成功率从百分之十四点七六升至四十点三八。合适的引导强度因环境而异。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35411)

## 检索增强生成与知识检索

### 搜索智能体记下教训后，原来的错还会犯吗

FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents

🌟🌟🌟

研究把深度搜索分为寻找、核验和作答决策，对照同一任务的成功与失败轨迹，再把容易执行的教训写入手册。四个冻结模型在同一留出基准上的判分准确率提高三点七至十九点二个百分点，搜索次数没有增加。迁移到不同检索器和资料库的效果仍待测试。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35455)

### 在知识图谱的局部找证据，能走多远

SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs

🌟🌟

从问题涉及的实体出发，检索器只探索邻域，并对同一路径上的原文段落一起评分。七组问答的平均词元重合调和分比领先全图方案低一点一个点，四组多跳问答均胜过稠密检索对照。局部搜索会受漏识别实体和三跳以上证据链影响，离线建图仍有模型开销。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35414)

## 多智能体与协作

### 用工件串起数学建模、求解和报告

ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling

🌟🌟

协调智能体将建模、编程和写作异步交给不同角色，再用共享工作区索引和元数据保存决策及计算证据。四十六道真实竞赛题组成的新基准上，报告得分比最强对照高十八点二五分。效果取决于该基准的报告要求与评审方式，不能直接等同于人工竞赛排名。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35569)

## 大模型训练与对齐

### 给树式蒸馏加上更强对照后，优势缩小了

A Preregistered Replication of TreeOPSD on Qwen3-4B

🌟🌟

作者预先登记方案，复现搜索智能体的树式蒸馏。相较未约束更新幅度的原始对照，深度检索精确匹配率高三点四五个百分点。给同一个对照加上普通剪裁后，差距缩至零点零八个点，区间跨零。只有三个随机种子，训练数据和原研究也不同。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35156)

## 评测与安全

### 怎样限制外部内容对智能体下一步的影响

Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems

🌟🌟🌟

工具返回的数据既可能改变下一步，也可能夹带越权指令。研究将规划、数据读取和策略交给不同模型，由程序校验工具调用，并限制外部信息反馈的范围。四个模型在受攻击的重规划任务中完成约百分之五十四至七十四。根策略仍需准确，数据本身真假另需核验。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35150)

### 把技能装进实际框架，模型排序会变吗

ClawShiftBench: Measuring Cross-Contract Conclusion Portability in Skill-Dependent Agent Evaluation

🌟🌟🌟

同样的任务、工作区证据和技能，直接放进提示与交由运行框架加载可能得到不同结果。研究对五十道任务运行一万二千六百次，用同一检查器比较四种执行契约。相对提示内参考设置，每个目标框架均有六至八对模型排序逆转。任务集集中于可结构化验收的规则。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35510)

### 同一句请求，智能体能按授权决定做不做吗

SudoBench: A Contextual Authorization Benchmark for LLM Agents

🌟🌟🌟

研究为每个任务构造成对场景，只改来源或权限字段，要求智能体执行有权请求、拒绝无权请求。十个模型的联合通过率随上下文补全从百分之五点八升至四十九，即使理想地拦截所有未授权动作也只有六十三。测量基于模拟工作区和有限的权限形式。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35886)

### 跨服务任务委托怎样评测澄清和行为约束

MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

🌟🌟

基准把含糊请求、用户澄清及行为限制纳入同一套跨服务任务，在四个面向用户的框架与裸框架中比较十二个模型。最高组合平均成功率为百分之七十，开权重模型组合最高为五十二点四。服务按文档模拟，以可复跑换取了部分真实服务行为的覆盖。

[阅读论文 PDF](https://arxiv.org/pdf/2611.37957)
