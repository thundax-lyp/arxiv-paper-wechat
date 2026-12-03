---
title: "arXiv Agent 与大模型研究简报｜2026-12-01｜入选论文全览"
author: "Thundax"
summary: "本期从编码智能体的逐功能验收谈起，看看怎样判断一次工具操作、编辑提交或客服答复是否真正完成了任务。全览还收入了决策模型委派、证据核验、长上下文记忆和推理缓存等研究。"
description: "本期从编码智能体的逐功能验收谈起，看看怎样判断一次工具操作、编辑提交或客服答复是否真正完成了任务。全览还收入了决策模型委派、证据核验、长上下文记忆和推理缓存等研究。"
---

# arXiv Agent 与大模型研究简报｜2026-12-01｜入选论文全览

本期从编码智能体的逐功能验收谈起，看看怎样判断一次工具操作、编辑提交或客服答复是否真正完成了任务。全览还收入了决策模型委派、证据核验、长上下文记忆和推理缓存等研究。

本期入选论文全览。

## 智能体系统与工具使用

### 用最终状态训练长程工具智能体

StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision

🌟🌟🌟

长流程里每次工具调用都成功，智能体仍可能改错对象。作者先在可执行环境中跑通一个目标，再把最终状态差异用于验收各种执行路径和训练反馈。四十亿参数模型在一项客服工具基准的宏平均成功率为百分之九十一点一七。方法依赖环境能记录并比较关键状态。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38108)

### 让文档智能体只提交已预览的版本

RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing

🌟🌟🌟

当共享文档在读写之间发生变化，原先批准的编辑可能落到错误版本。作者让模型先提出绑定版本的编辑合约，再由事务层确认提交与预览一致。在一百四十四个主要实验片段中，注入的故障无一被提交。实验针对局部排版文档编辑，能说明写入约束的效果，语义和事实仍须另外核查。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40161)

### 让智能体在执行中按需查找技能

Skill-Venus: Towards Agent-Oriented Skill Search

🌟🌟🌟

用户一开始提出的请求往往不足以确定整个流程需要哪些技能。作者让智能体在任务中途依当前阶段提出查询，再从执行轨迹学习什么样的技能实际有用。三个智能体模型平均任务分数相对提高百分之六点三，搜索次数减少百分之二十六点四。合成任务由既有技能反推，真实任务仍需单独验证。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38132)

### 小决策模型何时适合接手智能体判断

When Jev Helps and Hurts: Delegating High-Level Decisions in LLM Agent Workflows

🌟🌟🌟

规划和核验往往消耗大量词元，但其中部分判断只有几个可能选项。作者在三个基准中对六个宿主试做决策委派，发现同一委派点可能帮到一个宿主，却拖累另一个，增加委派也未必省词元。试验使用人工指定的节点，结论适合指导逐点对照，尚不能直接决定新流程的委派策略。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39088)

### 先读预览再决定长文哪些段落值得重读

Preview-Guided Memory: Learning to Reread for Long-Context Reasoning

🌟🌟

单次读长文时，智能体要在还没看到后文的情况下决定记住什么。作者先为各段写预览，再结合问题挑选精读段落，按原文次序更新记忆。七十亿参数方案在两项长文基准中取得论文比较组内最好表现，同时减少推理词元。全篇预览仍有成本，收益来自避免部分精读。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39321)

## 大模型推理与规划

### 证据被撤回后模型往往改错答案

Do Language Models Rethink After Retraction? Characterizing Belief Revision Under Support Withdrawal

🌟

撤掉一条证据后，还有其他依据时应继续保留原结论。作者将该情况和确实需要改答案的情况成对测试。简单选择题中，两类撤回后的准确率分别为百分之四十六点七和九十三点一。定向训练能改善同域表现，跨域提升有限，不能由简单逻辑题推断真实流程中的纠错能力。

[阅读论文 PDF](https://arxiv.org/pdf/2611.37980)

### 在稀疏解码最不确定时刷新缓存

Sparse Attention with Entropy-Triggered KV Refresh

🌟🌟

稀疏解码漏看的内容可能污染后续持续复用的缓存。研究用下一词元预测的不确定性挑选关键时刻，重新计算完整缓存。相比一种稀疏基线，准确率最多提高十八个百分点。采用专门优化实现时，八十七道长生成数学题比全量解码快百分之二十三点六，延迟收益仍待跨负载验证。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38285)

### 分别对比指令和证据以提高上下文忠实度

Two Views, Two Strengths: Factorized Contrastive Decoding for Context-Faithful Large Language Models

🌟

材料和模型记住的事实冲突时，可以比较提示正文和变体对预测的不同影响。作者将“替换证据”和“替换指令”做成两个可独立调节的对照。六个模型在反事实段落上的准确率比普通采样高七点二分，普通段落表现保持。证据散在多轮对话中时，仍得重新设计对照输入。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38311)

### 跨层共享词元表示缓解循环模型的缓存膨胀

Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents

🌟

循环架构复用模型层来增加深度，却可能为每轮迭代单独保存缓存。作者把基础词元表示在层间共享，只为各轮补上紧凑的独有表示。等词元训练时，缓存约为常规循环模型的十二分之一，训练计算减少百分之二十八点四。实际服务端的峰值显存和延迟仍取决于具体实现。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39694)

### 调快循环记忆的遗忘率可以缩短部分模型的思考

Forget Faster, Think Shorter: Efficient Reasoning from Recurrent Memory in Hybrid Language Models

🌟

有循环记忆的推理模型可以不重训，直接调整已有的衰减参数。作者提高遗忘速度后，留出的五百道数学题上思考长度减少百分之十一点七至十八点六，未检测到准确率下降。测试只覆盖一个参数规模不超过九十亿的模型家族，部分收益来自更多回答能在预算内完成。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40077)

### 统一词元预算后短程修订胜过大型档案

Is Evolution Worth Its Tokens? A Token-Fair Study of LLM Program Search

🌟🌟

用语言模型搜索优化程序时，维护候选档案会占用反复输入的上下文。作者统一计算每题的词元开销，比较档案搜索、独立采样和根据公开测试反复修订。四十道主要实验题上，短程修订在六十万词元预算内取得更高分。优势随基准变化，保留当前最佳程序作为起点也未带来稳定的额外收益。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40326)

### 让小模型在潜空间学习下一步推理

StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Latent Reasoning in Language Models

🌟🌟

语言模型可以尝试直接预测下一步的压缩表示，减少逐字写出推理的负担。作者用分段的逻辑轨迹监督状态迁移，并让模型自行决定何时停下。最小模型在受控演绎任务上达百分之九十九点二五，部分对照接近随机。训练依赖步骤监督，验证仍以小模型和结构化任务为主。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40377)

### 通过共享方向预测缓存该保留哪些词元

A Shared Future-Attention Direction in Key Space for KV Cache Eviction

🌟

预测哪些历史词元对后续回答重要，可以避免缓存淘汰时留下无关内容。作者为每层每个头离线学习一个代表未来注意力的共享方向，服务时只用一次投影评分。三类长上下文评测中表现最好或接近最好。共享方向覆盖不了所有输入模式，换模型检查点也要重新标定。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40486)

## 检索增强生成与知识检索

### 多条引用可能只有一个上游来源

LaunderBench: A Controlled Diagnostic of Provenance Use and Handoffs in LLM Research Agents

🌟🌟

几份网页可能都在复述同一个薄弱出处。作者用虚构实体构造同源页面，并以有独立一手记录的案例作对照。一个误采信较多的模型拿到引用关系图后仍采信三十例中的二十二例；拿到正确的来源核验结论后未再采信。开放网页上能否先可靠获得这一结论，仍需另测。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38579)

### 工具预算有限时如何挑选图文证据

ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning

🌟

多模态智能体只能调用有限工具，选错材料就可能用掉后续检查机会。作者让智能体先找图文记录，再细查局部证据。八十亿参数版本比匹配的一次检索系统平均多答对十三点六个百分点，证据召回高二十点二个百分点。训练只用成功的教师轨迹，困难场景的覆盖还有限。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39967)

### 时间敏感问答需要识别证据对应哪一天

Adaptive Temporal Retrieval for Time-Sensitive Question Answering

🌟

回答带时间条件的问题时，语义最相似的材料可能年份不对。研究先识别查询是否需要检索及其时间要求，再筛选实体、日期范围和关键句。真实问答样本上相对强时间对照的提升不显著，重复检查只增加延迟。实验检索库限定为关联页面，规模明显小于开放搜索。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39979)

## 多智能体与协作

### 多智能体故障需要跨层修复

Multi-Agent Harness Optimization Across Node, Edge, and Graph

🌟🌟

多智能体的单点失误，有时来自消息没有把决策必需的信息送到下游。作者沿个体、消息传递和整体结构回溯失败，合并重复诊断后协调修改各层约束。四种基准、四类拓扑中均超过所比较的优化方法。收益取决于框架允许改哪些约束，以及能否用执行结果定位信息缺口。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38998)

## 大模型训练与对齐

### 目标模型微调前就能预估哪些原文会被记住

Predicting Memorization Before Fine-Tuning Language Models

🌟

要判断敏感文本会不会被微调后的模型原样复述，作者用基座信号和文本压缩特征训练分类器。三类模型、六种数据的大多数测试中，区分能力的曲线下面积达到零点九。实验将记忆定义为精确续写，覆盖的是语言建模微调，对近义复述和其他训练目标的结论尚待验证。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38437)

### 用低概率故障约束工具智能体的训练

TAP: Learning to Execute Real-World Tasks Safely through Tail-Aware Post-training

🌟🌟

智能体处理正常任务时也可能撞上少见的危险状态，平均奖励容易淡化这部分损失。作者在训练时提高后果最差轨迹的权重。三种开放模型在两个基准中均减少了危害，任务完成率大体保留。测试中的风险可通过工具检查揭示，部署时还需确认风险是否可观测。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39004)

### 多款决策模型共享一种常量权重效应

One Offset, Many Models: A Weight-Space Audit of Decision Models

🌟🌟

不同团队训练的小决策模型可能共享一部分能力来源。作者把矩阵更新拆成不随输入变化的平均偏移与依赖输入的剩余部分，将平均偏移加回三个未经训练的基座后，决策指数提升八点八至十点五分。效果来自特定检查点和指数，尚不足以说明换任务也能保留同等增益。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39674)

### 遗忘后能重新学回的知识可能仍在

Suppressed or Absent? A Statistical Test for Language Model Unlearning

🌟

遗忘后的模型已经答不出某些事实，但少量重新训练可能把相关知识带回来。作者只给出少部分被遗忘事实，测其余事实是否超出保留数据能解释的机会率。合成事实和维基数据实验均在受测遗忘模型中发现残留信息。自然事实的机会率较难估计，因此检验的解释依赖参照模型。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40372)

## 评测与安全

### 逐项验收揭示整库生成的交付缺口

NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature

🌟🌟🌟

编码智能体从零写出一个库，测试大多通过时，究竟有多少功能真的能交付？作者从五种语言的真实仓库抽取一百五十个任务，按依赖关系组织需求，逐功能使用原仓库测试验收。最强系统通过百分之八十七点二的测试，功能验收率只有百分之六十一点七。测试覆盖情况仍决定了验收能发现哪些缺口。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38050)

### 客服智能体已有规则也可能执行错

Context2Agent Bench: Can an AI Agent Learn and Adapt to Changing Business Context?

🌟🌟🌟

企业客服智能体要从零散文档和聊天中建立规则，还要随业务变化更新。作者用六个规则阶段和六百六十八张工单分开检查构建与运行。在一万五千余段对话中，多数失败发生在运行期，包括规则已经写入系统的情况。环境是模拟的，结论最适合用来拆解客服验收项目。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40555)

### 拒答退化后模型仍可能识别有害请求

Harmfulness Remains Linearly Decodable While Refusal Behavior Degrades under Benign Fine-Tuning

🌟

良性数据微调也可能削弱拒答。作者将训练好的风险读出固定，比较原模型和一百三十八个微调版本，发现请求末位仍能区分风险，变化更多出现在生成答案之前。该位置偏移与违规应答同时增大。违规标签采用两个模型裁判，探针的相关性也不足以证明它控制了拒答。

[阅读论文 PDF](https://arxiv.org/pdf/2611.38620)

### 用录屏构建可验证的电脑操作评测

Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks

🌟🌟

拿不到原版软件时，能否从录屏重建足够真实的交互环境？作者让多个智能体根据视频重建程序，并生成可执行任务和规则化检查。在三套模拟医疗应用中，最强配置较直接生成赢得七十二项指标比较中的七十一项。录屏之外的状态和真实生产应用的复杂性仍缺乏直接证据。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39246)

### 编码智能体的提交必须能在真实宿主里运行

GameSWE: Evaluating Coding Agents in Live Game Runtimes

🌟🌟

代码能编译还可能无法接入真实宿主。研究用十二款游戏的开源扩展构建百五十项任务，把提交实际加载到游戏或服务器，再运行验收。七种模型中最高解决率为百分之六十九，七成未解决尝试仍提交为完成。游戏生命周期和接口错误尤其常见，具体分数仍适用于所测扩展环境。

[阅读论文 PDF](https://arxiv.org/pdf/2611.39516)

### 缩减多语评测时如何保留模型弱项

Beyond Scores and Rankings: Diagnostic Fidelity for Efficient Multilingual Evaluation

🌟

抽样评测可以保留模型排名，却不一定指出模型具体在哪些能力上最弱。作者按能力组挑锚点题，并根据少量回答校准整套能力画像。百分之五和百分之十的预算下，找回最弱三项的比例比最强对照分别高三点九和九个百分点。能力分组和全量题库本身会影响诊断。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40346)

### 追加消息可能让审批模型采信未经核验的说法

The Follow-Up Effect: LLM Approval Reviewers Can Favor Unverified Claims Sent Separately

🌟

同一句未经核验的说法，放在原申请里和放在后续消息里，可能得到不同的审批结果。作者用配对场景固定规则、事实单和说法，仅改变到达轮次。七个测试设置中六个更常同意跟进请求，复验在四个设置重现。评审只能读文字事实单，无法直接代表可主动核验的系统。

[阅读论文 PDF](https://arxiv.org/pdf/2611.40519)
