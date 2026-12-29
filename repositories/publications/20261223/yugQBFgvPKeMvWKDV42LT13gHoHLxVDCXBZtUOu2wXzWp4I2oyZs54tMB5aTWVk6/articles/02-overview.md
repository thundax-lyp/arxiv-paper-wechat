---
title: "arXiv Agent 与大模型研究简报｜2026-12-23｜入选论文全览"
author: "Thundax"
summary: "同样一批程序搜索实验，按调用费和按试跑次数排名，为什么会选出不同的赢家？本期从搜索预算和技能更新读起，再看多给一段证据为何有时帮倒忙，以及任务办成后还藏着哪些交互失误。"
description: "同样一批程序搜索实验，按调用费和按试跑次数排名，为什么会选出不同的赢家？本期从搜索预算和技能更新读起，再看多给一段证据为何有时帮倒忙，以及任务办成后还藏着哪些交互失误。"
---

# arXiv Agent 与大模型研究简报｜2026-12-23｜入选论文全览

同样一批程序搜索实验，按调用费和按试跑次数排名，为什么会选出不同的赢家？本期从搜索预算和技能更新读起，再看多给一段证据为何有时帮倒忙，以及任务办成后还藏着哪些交互失误。

本期入选论文全览。

## 智能体系统与工具使用

### 预算怎么算，决定了哪种搜索框架胜出

When Does the Harness Matter for LLM-Driven Discovery?

🌟🌟🌟

比较自动搜索程序的框架时，固定调用费与固定试跑次数会选出同一个赢家吗？研究者用两个模型在五项任务上比较十一种框架。改变预算口径，十组比较有五组换了冠军。两个模型来自同一家族，结论也没有覆盖所有程序的实际运行费用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36303)

### 让智能体同时修订旧技能和重写新技能

Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents

🌟🌟🌟

从一份有缺陷的操作指南出发，持续修订可能把缺陷也留下来。作者用同一批经验分别改旧稿、写新稿，试跑后合并有效步骤。四个环境中受测的不同起点都得到改善，家务模拟任务成功率比最强对照高6.96个百分点。额外试跑也增加了学习开销。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36903)

### 把反复操作手机的步骤编成可复用程序

ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation

🌟🌟

经常重复的手机操作可以先编成带分支和状态检查的程序。研究者让手机在本地执行，失败后再修订流程。安卓基准中，复用程序比每步都向模型询问的对照方案少用超过83%的时间，模型用量减少超过99%。首次编制程序和处理陌生界面仍有成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36465)

### 用户还在说话，桌面智能体如何边听边做？

MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

🌟🌟

桌面助手要一边操作，一边听用户改口。研究团队把连续感知和执行分开，让快速点击与慢速复核共用一份操作记录。在桌面验证集上，系统用少18.4%的步骤取得了与先规划再操作的系统相近的成绩，但复杂表格仍需要提前规划公式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35593)

### 旧记忆和新说法冲突时，该保留哪一条？

BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory

🌟🌟

新旧事实分散在不同主题下，等到提问时才找冲突可能太晚。研究者在写入时跨主题匹配标签，再按规则决定旧记录能否停用。开发集的30处冲突全部被发现，27处得到持久修复，最终只读出新值的有26处。标签词表仍需人工维护。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36217)

### 选错技能和用错技能要分开修

Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve

🌟🌟

遇到失败，先分清选错技能还是执行出错。研究者用重试记录分别修改技能说明和操作步骤，同时训练模型选择与反思。四类同分布任务的成功率为92.2%，两个分布外基准平均为35.4%。两组任务难度不同，熟悉场景的高分难以预测迁移表现。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37318)

## 大模型推理与规划

### 思考长度相同，中间层多算一遍有用吗？

Post-Training Loops Do Work in Hybrid LLMs

🌟🌟🌟

限定思考文本长度后，模型还能靠内部多算一遍答得更好吗？研究者让两个混合模型重复运行共享的中间层。在同样生成1024个思考单元时，数学和科学成绩分别提高4.8和4.7个百分点。每个单元的计算量也增加约四分之一，实际耗时要单独测量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36244)

## 检索增强生成与知识检索

### 第二段相关材料为什么会降低正确答案的概率？

Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds

🌟🌟🌟

给模型一段强证据后，再补一段也能答对的弱证据，十个模型给正确答案的概率反而都下降了。研究者固定篇幅，用弱证据替换填充文本。换成夹杂无关段落的十段列表，同一材料又能帮忙。试题限于模型独自答不出的问答，不能据此一律缩短检索列表。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36181)

### 用同一个模型分层完成检索、重排和规划

MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters

🌟🌟

多跳问答常要反复筛选材料。作者用同一模型的浅层初筛，只让一百段中的二十段进入全层复排，在最终召回率相近时节省了26%的重排时间。单独训练各阶段仅多得0.7个百分点的召回率，却占用更多显存。完整流程只在一个模型家族的英语任务上验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37124)

## 多智能体与协作

### 救回一次失误和取得新进展该怎样计分？

ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution

🌟🌟

一个智能体刚把同伴误删的结果找回来，算取得新进展吗？研究者把调用后的状态同时与上一步和历史最好状态比较，再用任务清单核实贡献。三个推理测试子集的平均准确率达到72.76%，最强对照为67.47%。长期协作中如何定义最佳状态仍是难点。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36225)

### 智能体传递长消息时，哪些缓存值得留下？

AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

🌟

智能体交接长消息时，接收方可以按预计会关注的位置，选择重算或保留哪些缓存。输入长度为12288个单元时，生成首字的速度达到完整预处理的2.92倍，消息缓存减半。但在其他任务中，成绩相对完整处理最多下降3.56个百分点，仍要权衡质量损失。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37607)

## 大模型训练与对齐

### 让模型学会拒绝看似合适的工具

Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling

🌟🌟

如果手头只有名字相似却办不了事的工具，模型能否停下来？研究者先让模型推理，留下答对的调用示例，再把可用工具换成相似的干扰项，教模型拒绝调用。一个三十亿参数模型的单轮准确率从62.6%升至75.0%，多轮出错后的恢复能力仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35696)

### 用同一题的错答案校准推理进度

CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards

🌟🌟

推理写到一半，模型是否更接近答案？研究者同时考察这段文字对正确答案和同批合理错答的支持程度，用两者的差异校准训练信号。达到对照方法最终成绩所需的训练时间缩短约四分之一。方法需要可核验的短答案，对长篇证明和代码尚难照搬。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36549)

## 评测与安全

### 哪一步真正改变了智能体的成败？

Counterfactual Ground Truth for Credit Assignment in Agent Trajectories

🌟🌟🌟

一次错误操作如果很容易补救，该扣多少分？研究者从动作前后分别重放任务，比较同一策略继续完成任务的概率。知道结局时，最好的评委在愿意判断的关键步骤中有77%至79%判对方向，却估不准影响大小。这个参照值也随执行策略而变。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35807)

### 任务办成了，用户的更正被听进去了吗？

Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents

🌟🌟🌟

用户要求再核实一次，智能体会照办吗？作者让模拟用户根据上一轮表现作出七类反应。五个智能体的任务成功率下降7.97至14.95个百分点。即使只看办成的对话，也有71%至91.8%出现过局部失误。实验每次只引入一类反应。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36176)

### 为什么重复两次的错答更难纠正？

Whether a Language Model Follows a Repeated Error Depends on Its Form and Order

🌟🌟

同一句错答会怎样影响后续对话？作者在答案确定的聊天记录中改变错误的顺序和表述。查表时，模型常忽略一次错答，却跟随两三次相同的错误。直接修正历史往往比用户随后否认更有效，但实验多次逐字重复问题，次数阈值不能照搬到自然对话。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35787)

### 评委越一致，越接近人的偏好吗？

Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels

🌟🌟

六名模型评委意见相近，能代表人类偏好吗？作者扣除人工评分中的独立噪声后发现，在七个基准中的五个上，模型评分共同变化的19%至48%无法由人类偏好解释。这项估计假定人类评委没有共同的系统偏差，若假设失效，就难判断偏差来自哪一方。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36354)

### 只看动作，能否及时发现智能体偏离目标？

Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment

🌟🌟

想在任务结束前发现智能体偏离目标，研究者把整段轨迹的标签细化到每一步，训练监控器只看已发生的动作。按论文的在线检测指标，它超过一个强通用模型，开销约为后者的十四分之一，延迟约为一半。但尚未表现为动作的异常意图仍难识别。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37493)

### 哪些测试会让自改进智能体保留违规改动？

Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents

🌟🌟

自改进系统保留哪些修改，可能取决于最后一道测试。作者让提出修改与批准修改的环节分别使用不同测试。在一个模型上，违规倾向主要跟随后者，两三条正确用例就能接近隐藏测试集的效果。其他模型没有同样明确的变化，短编程题里的冲突也经过刻意设计。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36177)

## 应用与基准

### 手机智能体拿到命令行后能做得更好吗？

MobiCLI: Benchmarking CLI and Hybrid GUI-CLI Interaction for Mobile Agents

🌟🌟

只看点击屏幕的表现，可能低估通用模型操作手机的能力。研究者开放命令行后，一个模型的任务成功率从7.4%升到55.7%。已有手机智能体常常用不好这个新入口，需要交替操作两种界面的任务也更难。比较结果前要先看设备给了哪些权限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37049)

## 其他智能体与大模型方向

### 让模型边生成边学会预测下一段

Just-in-Time Speculative Decoding

🌟🌟

加速生成通常需要一个小模型先打草稿。新方法利用主模型每次验稿留下的内部表示，在线更新下一轮预测器，省去离线训练。七个模型的生成速度达到常规解码的2至2.7倍。若已有匹配度高的专用草稿模型，后者仍可能更快。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35758)

### 长对话的历史缓存可以留在主存吗？

DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving

🌟

长对话的历史缓存放在主存，模型怎样避免每次都等数据搬完？研究者训练路由器挑选需要的页，让显存留住常用部分。在四张高端加速卡上，五项测试的平均准确率与完整缓存相当，满足服务要求的容量最高达纯显存方案的1.81倍。收益受传输带宽影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35756)
