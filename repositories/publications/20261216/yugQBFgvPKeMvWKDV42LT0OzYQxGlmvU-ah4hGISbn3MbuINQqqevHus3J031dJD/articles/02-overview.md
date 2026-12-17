---
title: "arXiv Agent 与大模型研究简报｜2026-12-16｜入选论文全览 1/2"
author: "Thundax"
summary: "这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。"
description: "这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。"
---

# arXiv Agent 与大模型研究简报｜2026-12-16｜入选论文全览 1/2

这期沿着两条线看智能体的可靠性。一条从运行日志出发，研究怎样修订技能、恢复中断和控制执行。另一条从证据出发，检查谁掌握关键事实、长期记忆何时可以下结论，以及科研发现如何交给独立审计。

本期入选论文全览。

## 智能体系统与工具使用

### 用已有运行记录修订智能体技能

SkillRefiner: Offline Skill Refinement from Historical Agent Traces

🌟🌟🌟

旧任务无法重跑时，团队仍可用历史记录修订智能体技能。研究先按结果将轨迹分组，再找出反复出现的行为并核验失败原因。表格、数学和代码评审共八种设置中，修订效果均达到或并列最佳。评审以开发者后续改动为参照，可能漏掉他们未采纳的有效意见。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22969)

### 当记忆相互冲突，让智能体明确哪些答案仍然确定

CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

🌟🌟🌟

长期记忆里，冲突事实可能各自来自不同来源，强行覆盖会掩盖不确定性。研究保存带时间与可信顺序的多个版本，只对所有优先解释都同意的内容作答。与读取全部上下文相比，这样可以节省数倍词元。系统仍依靠模型抽取正确事实和查询条件。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24625)

### 从失败轨迹定位优化智能体的哪个运行环节

AnchorOpt: Structured Runtime Optimization in Agent Harnesses

🌟🌟🌟

智能体失败可能源于一次过早的调用，或该暂停时继续写入状态。研究从失败轨迹往前找决策点，只用当时可见的信号和可执行动作设计规则，再配对检验增量收益。匹配优化预算时六项比较赢了五项。可优化的范围依赖适配器开放的接口。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25069)

### 让硬件代码智能体从波形定位修复

VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation

🌟

硬件描述代码通过语法检查后，仍可能在某个时钟周期行为错误。框架把仿真波形中的信号差异转成诊断证据，用分层记忆避开重复修复。两套基准的功能通过率为百分之九十七点四和八十八。功耗、面积和工业项目集成尚未充分检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23601)

### 从原始尝试里归纳可以复用的技能

In-Context Skill Libraries \(ICSL\): A Framework Study for Training-Free Skill Learning from Raw Experiences

🌟🌟

一次失败也可以变成下一次执行的经验。研究比较逐步归纳和由模型自主挑选轨迹片段两条途径，把经验写成带适用情境的技能。在文字家务环境中，最好配置提高二十六个百分点，但多跳问答几乎没有收益。流程相似、动作可复用的任务更接近本研究的有效条件。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23799)

### 生产记录变动时，求解器必须能交回控制

Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift

🌟🌟

当企业系统记录落后于现场，算出正确的旧计划也可能出错。在模拟工厂里，仅把求解器当顾问几乎无益，把执行交给它使平均分从五十八点五提高到七十四点五。运行途中记录改变时，表现取决于能否暂停并交回控制。证据主要来自仿真与小规模试点。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23805)

### 从用户手册生成可运行的企业训练环境

From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents

🌟🌟

闭源企业应用往往不允许智能体在生产环境反复试错。研究从手册提取流程、接口和数据实体，生成带初始数据的可执行仿真。训练后结合流程图提示，八十亿参数模型的任务正确率从百分之三十一达到四十七。手册没写出的业务规则仍可能成为迁移缺口。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23819)

### 把日常电脑操作拆成可重用的示范片段

WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval

🌟🌟

同一种桌面操作在真实工作里常有不同走法。研究把日常示范拆成可复用片段，保留替代路径，再由智能体根据当前画面和子目标组合。两套基准中，成功率最高提升十三点二个百分点。收益仍取决于示范覆盖的应用范围及界面状态识别质量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24260)

### 选工具之前先补齐前置依赖

ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure

🌟🌟

按语义相关性挑一组工具，可能选中业务动作却漏掉必需的授权或准备步骤。研究先建模共同和替代前置条件，再在上下文预算内挑出依赖完整、风险较低的集合。测试中应用任务由零完成提升到约百分之九至三十。保证依赖工具目录准确声明前置条件。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24421)

### 检索到操作经验后，再判断该不该用

T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents

🌟🌟

相似题目用过的一条检索经验，也可能把智能体引向错误材料。研究从有无经验卡的成对运行中学习预期收益和风险，每次最多注入一条。七十亿参数模型的多跳精确匹配从百分之三十二点五提高到三十八点一。每个模型版本都需要自己的离线拟合。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24730)

### 记忆有没有丢，先和宿主转录本做对账

Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory

🌟🌟

宿主会重放或重试消息，记忆插件的存储条数也就不能靠召回榜单判断。研究用消息出现契约逐条和宿主记录核对，并发现公开评测走的是未压缩的检索路径。审计能支持特定版本的保留行为，真实宿主的重启和合并仍需现场验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.25039)

## 大模型推理与规划

### 让证明卡住的地方指引语义补全

Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging

🌟🌟

自然语言转成形式表达后，两个含义相近的谓词可能再也连不上。研究保留符号与原文的对应关系，等求解器遇到证明缺口才请模型判断应补哪条关系。四种底座相对各自最强基线提升约四到六个百分点。证明能否用于实际文本，仍取决于补入的语义关系是否成立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22994)

### 复用稀疏注意力路线，无需全块重算

Rebase, Don't Re-Anchor: Exact Route Reuse for Long-Context Decoding without Full Rescoring

🌟

长上下文解码时，稀疏注意力需要不断重选该看哪些块。研究用查询变化的上界沿用旧分数，只重算可能进入候选的块。在十二万八千词元设置下，每步从两千零四十八块中实际打分七十二块，解码快约四成八。精确性针对同一种稀疏路由。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23896)

### 混合语言模型会先递归计算，再从缓存取回

Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models

🌟

混合模型的最终递归状态里读不出证据，可能是因为证据已经写进注意力缓存。研究在预填和读出阶段分别替换状态，发现仅保留修改后的缓存仍能保留七到九成多的预测变化。这一通路在受控文本上有支持，在未整理的开放文档上尚未检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23920)

### 让神经草稿找到上下文中的可复用片段

DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding

🌟

代码修改常复制输入中的长段落，但几个新词就能打断精确匹配。研究用神经草稿先跨过新词，再在上下文里找后续片段，并把候选一起交给目标模型验证。二十个代码设置均加速，最高达原方法的约三点八倍。通用评测里的收益明显较小。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23924)

### 用随机抽查给稀疏注意力设误差上限

Randomized Spot Checks Certify Sparse Attention on Any Prompt Stream

🌟

离线校准的稀疏注意力遇到新分布，原来的误差保证可能失效。研究先固定掩码，再随机精算每块少量行，在线累计误差上界并调节策略。切换领域和模型的评测中，观测峰值为百分之四点四。证书约束的是行级度量，下游答题仍需另测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23953)

### 能读出规划信号，行动却可能由习惯主导

Measurable planning signals rarely govern action in chain-of-thought language agents

🌟🌟

在隐藏层读到对未来的预测，仍要验证行动是否遵循它。研究让习惯、近期回报和前瞻规划在两步决策里给出不同动作，再看模型如何选择。开启思维链后，策略冲突中由规划改变的决定仍少于百分之五。结果限于所测的漂移任务与行为拟合方式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24075)

## 检索增强生成与知识检索

### 让模型决定何时停下记忆搜索

MemForage: Learning to Forage in Structured Memory via Reinforcement Learning

🌟

面对几千轮对话，一次检索容易漏掉跨段线索。研究按对话片段、事件和情节保存原文，训练智能体整理证据、避免重复搜索并决定何时作答。长对话主基准的词元重合得分提高四点八四。语义准确率由模型裁判参与评定，外推到开放式协作仍有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23512)

### 拉丁转写让多语检索掉点，忠实度指标却不敏感

Faithful but Wrong: Romanized Code-Mixed Queries Break Retrieval While Faithfulness Metrics Barely Move

🌟🌟

把泰米尔语、泰卢固语和印地语混写成拉丁字母后，检索更容易漏掉真正含答案的资料。四百二十一道人工核验问题中，答案正确率下降二十一点六个百分点，两种忠实度指标下降较小。指标只对照已召回内容，评判模型的跨语能力也可能放大这种差距。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23682)

### 检索智能体可以写图，答案仍要回到原文

GraphWrite-RL: Writable Graph Control with Source-Admissible Reinforcement Learning

🌟🌟

多跳查询需要用刚发现的关系找到下一份材料。研究训练智能体为每道题创建一张临时图，并把最终答复的证据限制在真正读过的原文。受控消融显示，跨步保留关系让词元重合得分提高十点四三。单跳题上方法落后，完整引用支持率也仍有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23703)

## 多智能体与协作

### 智能体越多，独家线索越容易被淹没

More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

🌟🌟🌟

多组智能体各自检索后，共享信息会反复出现，少数成员独有的关键线索反而被淹没。研究先交换事实指纹，再发送接收方还不知道的证据。一个底座的准确率从百分之三十提高到九十三点八。开放文本中的同义事实和来源可靠性仍需额外处理。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24280)

## 大模型训练与对齐

### 从出错前开始练习，减少智能体重复走旧路

PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

🌟🌟

智能体可以在出错前的状态重新练习，省去反复生成前半段的开销。研究先按近期错误率变化分配练习，再选与当前策略相近的历史前缀。四十亿参数模型在文字家务环境的成功率达到百分之九十二点一五。进展慢的错误可能长期排不到局部练习。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23090)

### 用成对轨迹训练工具中断恢复

Training LLM Agents to Recover from Tool-Response Interruptions

🌟🌟

工具已正确调用，超时或格式错误仍可能打断任务。研究从能成功的轨迹中替换一条工具应答，让模型在相同历史上练习恢复，并保留正常执行样本。三个模型规模的平均成绩都超过常规训练对照。实验只处理单次短暂中断，无法据此判断连续故障时的表现。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23508)

### 把终端智能体常犯的错误变成训练环境

TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents

🌟🌟

智能体宣告完成前忘了检查产物，这类错误会跨任务反复出现。研究从失败轨迹中找出决策缺口，在独立任务里用最小修改重现该情境，沿用原验证器作为奖励。主测试成功率从百分之四十八点八升到五十六点二。可合成的训练任务仍受到验证器和运行环境约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23755)

### 从上下文压缩点重新评估后续决策

Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries

🌟🌟

软件智能体压缩上下文后失手，问题可能出在历史描述，也可能出在后续动作。研究从同一份压缩前历史采样多条续程，用它们的成败和动作数分配训练信号。三个软件基准的成功率均提高，两种方法都解出的任务中，环境动作减少约三至四成。失败任务的代价不能由此推算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.23859)

### 从同一张图生成越来越难的可验证问题

VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images

🌟

模型已经答会一张图上的固定问题，仍可以用这张图训练更复杂的推理。研究把带标注的原子问题串成可验证程序，再根据当前表现调整组合难度。八十亿参数视觉模型的留出准确率提高十七点九个百分点。能生成的题型仍取决于原图标注和操作规则。

[阅读论文 PDF](https://arxiv.org/pdf/2612.24740)
