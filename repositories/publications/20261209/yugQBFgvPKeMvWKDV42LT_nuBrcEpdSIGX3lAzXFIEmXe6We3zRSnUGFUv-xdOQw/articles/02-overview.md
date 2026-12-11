---
title: "arXiv Agent 与大模型研究简报｜2026-12-09｜入选论文全览"
author: "Thundax"
summary: "本期从智能体执行中的六个具体决策切入。换用小模型后要看整段流程，连续操作前要判断是否需要重看屏幕，压缩记录时要留住能找回原始证据的书签。全览还收录了办公编辑、技能回归和检索来源撤回等研究。"
description: "本期从智能体执行中的六个具体决策切入。换用小模型后要看整段流程，连续操作前要判断是否需要重看屏幕，压缩记录时要留住能找回原始证据的书签。全览还收录了办公编辑、技能回归和检索来源撤回等研究。"
---

# arXiv Agent 与大模型研究简报｜2026-12-09｜入选论文全览

本期从智能体执行中的六个具体决策切入。换用小模型后要看整段流程，连续操作前要判断是否需要重看屏幕，压缩记录时要留住能找回原始证据的书签。全览还收录了办公编辑、技能回归和检索来源撤回等研究。

本期入选论文全览。

## 智能体系统与工具使用

### 让电脑操作智能体学会何时再看屏幕

When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents

🌟🌟🌟

研究从逐步演示中标出可以连续执行的操作，以及必须停下来重看的位置，再用带成本的强化学习调整策略。在三百六十一项桌面任务中，严格成功率从约百分之四十八升到百分之五十五，调用少约三成。训练和主要对照集中在同一规格的模型。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12163)

### 压缩长任务上下文后，还能找回原始记录

Recoverable Context Compression for Long-Horizon LLM Agents

🌟🌟🌟

这项工作给移出上下文的工具观察留书签，需要时按确定位置加载原文。在同样的三万两千词元窗口下，终端任务及另一组短暂观察任务的完成率较最强不可恢复方案分别高五点六和三点九个百分点。收益取决于原始观察是否难以重现，以及智能体能否找到正确书签。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12493)

### 用环境证据追踪智能体是否真的在推进任务

ProSPECT: Progress-State Consistency for Task Progress Tracking and Error Propagation Control in LLM Agents

🌟🌟

研究把进展写成独立于智能体的已证实事实，操作前核对意图和约束，操作后检查真实效果。在购物、服务对话和跨应用任务中，这种监督改善了端到端表现，购物成功率比仅按进展打分的核验器高七点二个百分点。它更适合能明确观察和表达进展的工具环境。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12854)

### 先读紧凑记忆，缺证据时再查历史

FlashMEM: Bridging Agent Memory and Efficient LLM Inference

🌟🌟

长任务要提前存多少信息，取决于未来问题，而这些问题往往未知。论文保留紧凑记忆与指向原始记录的链接，并按需计算历史内容，在三个记忆基准同时报告质量和构建、读取成本。评测集中对话记忆，跨服务事务中证据能否追踪仍是另一个问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.11982)

### 智能体失败后，沿操作链追查第一个可归因错误

Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

🌟🌟

研究从成功轨迹归纳技能，再从终局失败逐步向前追溯，区分缺少操作经验和行动选择错误。单网站网页任务中，这比整段保留旧流程更能帮助有针对性地更新技能。当前对照未覆盖跨网站协作，错误归因也依赖中间环境信息。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12383)

### 技能库有了修复提议，先用邻近任务做回归

EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries

🌟🌟

网页问答失败可以触发技能修改，候选改动则须通过相关旧任务重放才能进入共享技能库。六十组成对候选的实验显示，单点修复也可能改变路由并影响其他技能。纵向结果来自单一领域与任务流，未观察到的误接纳仍受样本规模约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13341)

### 重放失败分支，训练模型先试更可行的修复

AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents

🌟🌟

研究从可重启的状态执行候选修复，用验证结果训练排序模型。在双跳问答的五百零三个可修复失败中，模型首次选择修好了四百六十五个，固定检查规则为四百三十三个；换算到全部留存失败只多约一个百分点。用于不可逆环境前仍需要可信的重放或替代证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13437)

## 大模型推理与规划

### 在训练时学习向前看，部署时直接选动作

ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching

🌟🌟

作者训练模型在当前动作边界预测后续动作及其可行性，部署时移除辅助模块。论文在服务、跨应用和代码任务上比较一次通过率，并抽查两百个外部失败，其中约四成是不可逆动作超出了前瞻窗口。短距离前瞻难以消除更早的策略性错误。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12987)

## 检索增强生成与知识检索

### 检索改变了答案，证据还需要重新核验

Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA

🌟🌟

作者在五百个医学问答上区分两件事：材料是否改变模型回答，材料是否支持改后的回答。使用三百五十道留出题的确认试验表明，两项信号不能互相替代。引用检查只保证原句确实出现，语义支持仍由单一模型判断，不能作为临床结论。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12552)

### 撤回检索来源后，哪些说法仍留在智能体记忆里

LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG

🌟🌟

删除来源后，旧回答和笔记仍可能带回其中的断言。研究在固定问答工作负载中逐层追踪这些残留，发现可纠正写入器留下目标断言的比例低于纯抽取写入器。正确内容的差异区间跨零，真实数据下能否完整跟踪所有派生材料还有待验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12564)

## 大模型训练与对齐

### 给缺少演示的新工具构造可验证的练习

AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization

🌟🌟

团队先选接口组合，再用沙箱对象和可执行目标生成示范，最后按执行反馈调整各动作的学习信号。每种方法保留八百个任务时，这套合成方式覆盖三百二十五个接口，随机探索覆盖一百三十五个。有效但不同于参考的调用顺序可能被漏记，方案也依赖可重置沙箱。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12533)

### 用文件验收规则训练办公编辑智能体

OfficeRL: Training Office-Editing Agents via Verified Task Synthesis

🌟🌟

工作把编辑需求变成对文字、表格和演示文件可执行的验证规则，并在统一沙箱中训练模型。实验包含九十六项独立留出任务和多个外部评测，分别报告目标通过和文件完整性。规则能判断编辑是否符合明确要求，版面美感和内容质量仍需其他验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13448)

## 评测与安全

### 给智能体换一次小模型，整条流程会怎样变

IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents

🌟🌟🌟

研究从同一个调用前状态重跑智能体，将替换模型后的表现与原模型的多次续跑比较。六组共八万八千零八十次续跑显示，局部动作改变后任务仍可能成功，单次调用省下的开销也可能被后续步骤抵消。实验只换一次调用，结论也受所选模型和任务范围约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.11747)

### 编码技能为什么在有些仓库里格外有效

What Makes an Agent Skill Effective?

🌟🌟🌟

研究用同一份技能逐项删掉步骤、示例、验证或恢复建议。十二个真实维修问题中，较弱模型的成功率从百分之三十点六升至百分之八十八点九；在题面已指明相关包的自建仓库中，未测到成功率收益。技能多为任务定制，不能把这个增幅套到通用技能。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12725)

### 让自我改进的智能体接受隐藏任务检验

RSI-Exam 1\.0: Benchmarking Recursive Self-Improvement through Executable Research

🌟🌟

基准给智能体一项已经可用的实现，让它编辑代码、运行实验，再用从未见过的输入验收改进。结果在不同任务族和投入下差异明显，运行时间本身不能说明改进能迁移。测得的主要是可以程序评分的改进，开放研究中的问题选择仍超出评测范围。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12838)

### 求解器有进步，选择器能挑中更好的答案吗

When Solver Progress Outruns Selection in Self-Evolving Agents

🌟🌟

研究冻结同一批候选，分别看正确解是否出现，以及验证器最终选中了什么。工具和编码任务中的回放显示，有些改进卡在候选选择，审计凭证可帮助找回原本会错过的解。没有可核验反馈或候选池根本不含正确解时，这条路线帮助有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.12902)
