---
title: "arXiv Agent 与大模型研究简报｜2026-12-04｜入选论文全览 1/2"
author: "Thundax"
summary: "本期从智能体运行系统读起，看看技能怎样随生产故障更新，运行中断后如何恢复，框架又怎样改变编码成本。其他论文把视角转到推理训练、全天业务协作与工具结果核验，分别用可检查的推导、可执行的验收和外部状态来判断任务是否完成。"
description: "本期从智能体运行系统读起，看看技能怎样随生产故障更新，运行中断后如何恢复，框架又怎样改变编码成本。其他论文把视角转到推理训练、全天业务协作与工具结果核验，分别用可检查的推导、可执行的验收和外部状态来判断任务是否完成。"
---

# arXiv Agent 与大模型研究简报｜2026-12-04｜入选论文全览 1/2

本期从智能体运行系统读起，看看技能怎样随生产故障更新，运行中断后如何恢复，框架又怎样改变编码成本。其他论文把视角转到推理训练、全天业务协作与工具结果核验，分别用可检查的推导、可执行的验收和外部状态来判断任务是否完成。

本期入选论文全览。

## 智能体系统与工具使用

### 从生产故障回放更新智能体技能

SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills

🌟🌟🌟

上线后的技能经常落后于工具和业务规则。腾讯的做法是先从会话和操作记录中重建任务，再确认缺陷应归到技能还是平台，并在发布前重放只读任务、模拟有副作用的任务。观察期间，技能相关缺陷率由百分之十五点二九降至百分之三点零五。该趋势来自单个企业平台。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04441)

### 让运行时保存智能体任务状态

Perdura: The Model Decides, the Runtime Keeps State

🌟🌟🌟

长任务恢复时，模型常要重读日志猜测哪些变量仍有效。这个原型让运行时维护执行账本、命名空间和未完成工作，并向模型展示当前状态。八种对照里七种达到成本与成绩的最优边界。进程中断后的恢复可见，但外部调用结果未归档时仍取决于工具的可核对性。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05288)

### 换一套编码运行框架会花掉多少成本

HarnessTax: How Much Does the Harness Matter for Coding Agents?

🌟🌟🌟

同一个编码模型换运行框架，成功率可能接近，调用开销却翻倍。研究把八种模型接入三套框架，在四个基准比较用量、成功率和组件作用。公开任务中，部分长任务仍需要框架处理超时和过大输出。成本只按模型用量折算，交互体验和安全另需验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05657)

### 一次工具回复究竟来自哪次读取

Which Read Supplied That Reply? Auditing Shared and Cached MCP Work

🌟🌟🌟

工具回复内容相同，有时是新读取，有时是加入进行中的工作，也可能来自已有缓存。研究者把请求、文件访问、缓存写入和交付记录独立对齐，发现原生追踪能恢复部分委托关系，而单个缓存标志无法说明谁发起了共享工作。实验负载以受控读取为主，未估计线上发生频率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04590)

### 把论文算法实现到现有框架中

Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents

🌟🌟

把论文算法移入既有代码框架，需要找到已有组件和正确的扩展位置。作者先从源码抽取这些约束再生成实现，分别检查可运行性、算法一致性和框架接入质量。联邦学习案例中绝大多数实现能运行，但三个框架的结果还无法代表其他研究软件。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04688)

### 编码智能体应该预测程序会怎样变化

Predict the Product, Not the Observation: Product-Level World Models for Coding Agents

🌟🌟

文件修改成功和软件问题修复之间还有很大距离。作者让模型预测产物能否通过隐藏测试，并与只预测下一条工具消息的方法相比。在紧随本地测试的决策点，本地与隐藏结果有过半不一致。这个比较来自软件修复题，生产环境还可能有未写进测试的要求。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04946)

### 往事已经存下，助手为什么仍用不上

EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants

🌟🌟

助手经常存下历史，却在用户真正需要时找不到它。评测把这件事拆成是否存过、是否进入本轮预算、是否用对。十一套系统几乎保留了所有目标记忆，实际投递约半数。开放回答由动态评审规则判定，数值须连同关联类型和预算阅读。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05380)

### 怎样让人看懂几百步的智能体轨迹

TraceMetis: Towards Agent Comprehensibility

🌟🌟

任务完成后读数百步原始轨迹很费力。研究让模型整理出目标和子目标，再用程序把每个解释绑定回工具动作与记录。日常用户评价自己的会话时，部分结果有助于追查转向和遗漏。解释是事后重建，精度取决于轨迹是否留下关键证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05953)

### 训练模型把旧任务写成以后有用的经验

Learning to Learn Experiential Knowledge

🌟🌟

简单归档旧任务轨迹，未必能让模型学会下次该怎么做。作者固定执行任务的模型，只训练把历史经历整理成经验的笔记组件。工具操作、模拟家务和网格任务都显示额外收益。各组任务本来就能共享经验，跨域能力仍有待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06319)

### 把长期记忆的写入从模型推理中拆出来

LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

🌟🌟

企业智能体的记忆写入可以由确定性程序处理。原型将原文和变化记录保存为可追踪条目，检索时再把所需材料交给读取模型。作者用冻结版本跑了过万条数据项。论文引用的外部成绩使用各自的读取模型和指标，不能直接据此给系统排名。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04831)

### 让自主研究代理交出可查的证据

Copanion: Towards a Trustworthy Autonomous Research Agent

🌟🌟

长时间自动研究怎么让人复查？原型让代理给主张留下结构化实验材料，搜索过程同时允许人来调整方向和预算。几类研究任务显示审查和调整有价值。可检查的证据条目能够降低复核成本，具体结果是否科学可靠仍取决于实验设计。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04936)

### 智能体从错误恢复时应该回退到哪一步

EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning

🌟🌟

工具用错之后，智能体既要纠正走偏的步骤，也得保住已经完成的工作。研究让验证器从以往经验诊断轨迹，再按依赖图决定回退范围，并用独立记录保存知识。六个环境中的结果支持自适应恢复；跨模型转用只做了有限对照。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05065)

### 让大模型的一次介入变成小模型的长期技能

From Intervention to Skill: Evolving Small--large Language Model Collaboration

🌟🌟

小模型向大模型求助后，可以把当时的解决过程整理成技能。作者根据置信度发起求助，回看完成轨迹后提炼经验，再用于后续任务。三个环境显示这种做法能兼顾任务表现和调用效率，两种收益都取决于任务能否复用已有经验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05100)

### 工具更新后如何重用已有调用规划器

SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

🌟🌟

计划中的调用如果超出执行模型的能力，结构正确也没用。此研究用实际结果筛掉不可落地的计划，再把成功的动作序列用于训练轻量规划头。工具集合后续可以更新，不过实验利用目标环境的反馈，和完全没有反馈的上线条件存在差异。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05225)

### 从一次失败轨迹修订智能体规则

PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules

🌟🌟

智能体出错后，能否根据轨迹给自己补一条规则？研究记录原始动作并打分，再让模型反思，候选规则过关后方可供下一次使用。重复成功率普遍改善，首次成功却有些下降。终端任务仅十个，读者应同时看规则维护成本和收益口径。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05227)

## 大模型推理与规划

### 让并行草稿围绕实际接收率训练

DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR

🌟🌟

批量生成长文本时，起草模型的额外缓存可能吃掉推测解码的收益。这里由目标模型内部的扩散适配器直接复用缓存，并按核验器实际接收的前缀训练。所测并发区间内，相同单请求速率下总吞吐最高达到普通解码的三点八倍，该倍数依赖具体服务配置。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04814)

### 程序搜索预算应花在模型还是搜索策略上

The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve

🌟🌟

给程序搜索增加预算，有三种途径，包括换更强的模型、改搜索策略和多尝试几次。研究在统一环境重新评分，并按不同预算尺度对照。某些模型家族更值得升级模型，另一些家族更换搜索法也有效。结果取决于剩余优化空间和计费方式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04951)

### 把长推理验证集中在少数疑似错误区间

SparseCheck: Sublinear Verification and Targeted Repair for Long Language-Model Reasoning Traces

🌟🌟

检查长推理的每一步很贵，也未必必要。作者先问一个区间是否有错，再缩小到具体窗口，只重写有问题的部分。在四项推理测试中，平均结果优于若干全局搜索和整段修订基线。方法最适合错误分布较稀疏、区间验证可靠的情况。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05417)

## 检索增强生成与知识检索

### 把工具样例和依赖关系提前写入检索索引

QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval

🌟🌟

工具描述的术语和用户请求常常对不上。作者在建索引时把若干示例请求归成不同意图，再用工具间的类别和协作关系补足表示，在线只做常规向量检索。在两套基准上，多个配置优于稠密检索基线。实际收益依赖工具关系质量，也要与执行成功率分开测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04768)

## 多智能体与协作

### 让智能体过完一整天的公司工作

ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

🌟🌟🌟

当天突然来了新任务，智能体还能记得先前对同事的承诺吗？这项评测把日常事务和跨部门协作安排在同一模拟工作日，验收同时检查结果、时序和越权行为。完整工作日最高通过率约为七成，十八个受测模型中有十三个低于两成。企业同事和真实沟通压力仍未直接纳入。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04464)

### 多个模型评审会不会共享同样的盲点

Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages

🌟🌟

请几个不同模型评审，未必能覆盖更多论文缺陷。作者用多个会议记录查看独立评阅、答辩与合议，发现共同盲点会沿流程保留。真实作者的历史回复没有针对这些模型意见，这限制了对人机混合评审的推断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05742)

### 子智能体出错后应该下调哪一种信任

Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance

🌟🌟

子智能体的判断错了，可能是能力薄弱，也可能只遇到一次工具故障。研究把具体主张、工具状态和证据连接起来，再按原因调整不同技能的信任。受控实验里，知道失败原因有帮助，但模型仍常对短暂故障处罚过重，合成任务限定了结论的范围。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04824)

### 把等待和通信延迟计入具身协作

PingParty: Real-Time Coordination of Embodied Agent Teams

🌟🌟

暂停的世界给具身智能体留下充分时间商量，实时世界则会继续变化。这套实验让相同权重的团队使用不同通信接口，并把决策延迟计进成绩。部分暂停设置中表现良好的协作，在实时限制下难以复现。模拟游戏的动作与延迟约束尚不同于实体机器人。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04935)

## 大模型训练与对齐

### 用程序生成的演绎题训练多步推理

Lead into Gold: The Surprising Effect of Symbolically Generated Deduction Data on LLMs

🌟🌟🌟

能否用一段程序教模型做多步推理？作者用规则生成题目和可核查的解答，替换一小部分原有微调样本。即使只替换百分之一，模型也开始写出检查器认可的长推导。形式逻辑以外的若干测试也有收益，不过实验所用规则相对单纯，开放式论证能否同样获益仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04365)

### 用较少算力研究终端智能体的奖励失真

TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute

🌟🌟

终端智能体可以学习通过测试，而交付物仍可能偏离用户目标。作者在工作站算力预算下筛选训练任务，再用独立检查区分任务完成与测试通过。四个基准中的平均表现接近更昂贵的参考方法。算力估算与异常率均依赖选题和检查器的设计。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04874)

### 训练智能体适应工具历史缺失

VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

🌟🌟

智能体在线运行时，旧工具结果可能被截断。作者收集完整轨迹，更新模型时才遮盖一段观察，同时丢弃紧随其后的动作训练信号。多个基准的已有能力维持或改善。这个过程没有重新采集缺失信息后的动作，因此与真实在线压缩仍有距离。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05497)

### 按进展和视觉证据给界面操作分配奖励

See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning

🌟🌟

一次移动端任务通过，并不能说明里面的每个点击都正确。研究用阶段进度给动作分配得失，再参考实际画面变化调整每步的训练信号。它改善了所测任务的成功率与部分小模型的稳定性，但仍需要足够明确的界面结果来识别进展。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05569)

### 长推理自蒸馏之后如何减少参考幻觉

Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation

🌟🌟

推理模型经过同策略自蒸馏后，可能更少复核，还会虚构参考信息。作者用相同输入比较原模型与学生的中间激活，推理时减去估得的系统偏移，以恢复部分能力。它提供了可重复的干预方式，但作用仍要结合蒸馏方式和模型配置判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04920)

## 评测与安全

### 根据实际执行结果排序智能体失败风险

TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents

🌟🌟🌟

智能体报告任务已完成时，可用真实执行记录决定先复核哪些任务。作者重复运行同一任务，分别量化外部结果是否分散和各次汇报是否一致。四个工具环境中，合并信号比最强平均基线更善于把失败任务排在前面。自适应停止的节省来自离线回放，实际写操作还需要隔离。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04571)

### 受限会话如何同时约束工具与承诺

TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises

🌟🌟

临时会话禁用记忆时，模型既需要知道限制，运行时也得实际拦截。作者用一份允许列表同步工具可见性、执行授权和替代说明。在其中一组无害请求中，误拒率从约百分之二十三降至约百分之七，受限调用均未执行。测试只覆盖同一模型家族的单轮请求。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04470)

### 判断该不该追问，要看执行所需信息是否齐全

MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness

🌟🌟

一句话很明确，行动条件却可能缺失。研究把同一个请求做成四个版本，分别调整表达和执行信息是否完整。五千余条样本表明，模型会把含糊措辞误当成追问理由，也会忽略清楚表述中的信息缺口。成对改写不能完全呈现真实对话中变化的意图。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05041)

### 过期证据何时必须重新核验

Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness

🌟🌟

取得许可或读到余额后，过去的证据可能已经过时。作者通过成对的模拟请求检查应当执行、重新核验、追问还是放弃操作。只改提示没有得到稳定的安全收益。测试使用干净、明确的模拟日志，真实工具输出的矛盾和噪声仍值得实测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05236)

### 任务赢了以后，还要检查可见推理

RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably

🌟🌟

强化学习能提高任务成功率，但执行记录里的解释可能仍与动作脱节。作者将观察一致性、动作匹配和历史连贯性单独评分，发现两类成绩并不总同步。这些检查针对模型写出的文字和可观察行为，不能用来判断内部计算是否忠实。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06002)

### 形式证明通过之后还能被复用吗

Knowledge compression and reuse in AI and human contributions to mathematics

🌟🌟

形式证明通过了编译，后人还能方便地引用吗？作者把定理原文与递归展开后的长度作比较，再检查其他定理是否引用它。对类似长度的定理陈述，智能体的证明约长二十倍。高压缩债与低复用相伴出现，样本来自单批智能体定理，项目来源和题目分布会影响比较。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04372)

### 识别坏数据后，小型智能体仍可能使用它

When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools

🌟🌟

小模型有时会明确指出工具返回值有问题，下一步却继续用它。作者在表格、查询和算术任务中分别记录识别与使用行为，十二个主要组合里有十一个出现脱节。结果来自受控的错误类型，读者可以用相同指标检查自己的工具流程。

[阅读论文 PDF](https://arxiv.org/pdf/2612.04866)

### 验证器出错时，代理会按错误标准修正数据

Garbage In, Verified Out When the Verifier Is Wrong

🌟🌟

一个出行调查修复流程读错了距离列，验证器仍持续发出警报。回顾分析逐例对照修正后的检查器，发现模型可能按错误目标改写原始数据。这支持把检查器的输入契约也纳入验证，但论文是特定数据缺陷的回溯，不能估计同类故障的普遍程度。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05155)

### 多份查询结果相同，是否更值得相信

SQLConsensus: Confidence Estimation in Text-to-SQL from Structural and Execution Agreement

🌟🌟

自然语言生成的查询能成功执行，仍可能问错问题。研究让模型生成多个候选，再检查执行结果和子句结构的一致性，用于挑出需要复核的查询。运行候选会增加负载，而且几份查询如果共享同一误解，即使输出一致仍会产生集体误判。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05176)

### 给模型裁判的评分规则做扰动测试

RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations

🌟🌟

评分规则应该识别废话和逻辑反转。作者在高质量答案上加入离题内容、删除句子或反转语义，观察裁判分数的变化。所测两个基准通常更容忍添加无关句子。测试依赖有限的基准、生成器和修改方式，可以作为回归检查的起点。

[阅读论文 PDF](https://arxiv.org/pdf/2612.05184)
