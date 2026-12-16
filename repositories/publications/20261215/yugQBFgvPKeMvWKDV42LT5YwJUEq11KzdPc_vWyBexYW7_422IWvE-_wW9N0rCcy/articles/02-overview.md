---
title: "arXiv Agent 与大模型研究简报｜2026-12-15｜入选论文全览 1/2"
author: "Thundax"
summary: "助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。"
description: "助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。"
---

# arXiv Agent 与大模型研究简报｜2026-12-15｜入选论文全览 1/2

助手说“完成了”，你还需要知道什么？有的助手解决了临时障碍，却忘了交付报表。有的沿用旧技能，没发现平台已经换了规则。本期追踪一项长任务从找工具到交付的全过程，看看哪些证据值得留下，哪些偏差必须说清。

本期入选论文全览。

## 智能体系统与工具使用

### 做完支线任务，助手怎样回到原来的目标

Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments

🌟🌟🌟

长任务中，一次临时请求可能盖过原本的交付条件。研究者把目标树放在对话之外，记录支线返回点，用工具回执验收子任务，最后只读复查环境。在应用操作测试中，严格场景完成率达到85.6%。这套验收依赖环境能提供可观察的结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19732)

### 把成功操作做成工具，怎样保证旧用法还能跑

ExperienceCompiler: Grounding Agent Experience in Verified Instances

🌟🌟🌟

把几次成功操作合成通用工具，更新时可能破坏早期用法。作者保留每个实例的初态、代码和已核验终态，每次修改都重放旧实例。一组工具库里，增量修订复现全部47个实例，同预算重新编译只复现30个。通过旧例不能保证适用于新请求。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22033)

### 给主助手配一位能回查原文的记录员

Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents

🌟🌟🌟

长推理里，早期观察可能到很晚才显出价值。研究者让后台助手持续记录事实和待核验主张，压缩历史时保留原文入口。四项长任务基准上，相对标准框架的平均相对增益为11.6%，单题估算成本升18.7%。部分后台用量缺失，实际开销可能更高。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22220)

### 找不到下一步工具，先查缺的是哪项输入

ActiveTool Discovery and Retrieval for LLM Agents: From Relevance toExecution

🌟🌟🌟

用户只说最终目标，完成它所需的中间工具可能与请求措辞毫不相似。研究者从执行卡住的位置反推缺失输入，再寻找能提供它的工具。在一组规划任务中，把检索目标交给依赖模型选择，完成率由8.3%升到56.7%。依赖必须能从接口和执行状态中识别。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22756)

### 旧会议纪要还在，今天该按哪个版本交付

WorkMem: Evolving Workspace Memory for Long-Horizon Agents

🌟🌟🌟

项目文档保存着旧决定，下一次交付却要服从后来修改的要求。作者按时间连接会议、消息和文件，分层回看并保留当前要求的来源。在项目测试中，加权得分比最强对照高16.16个百分点。这组真实记录来自两名参与者，只有四十一道题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20547)

### 工具说明、观察记录和交互轮次怎样一起管

ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes

🌟🌟

助手经常在开始前读进太多工具说明，做了几步又找不到关键观察。中间件先筛选服务，执行时回顾观察，并控制交互预算。一组通用助手测试中，准确率从50.9%升到54.5%，词元消耗下降26%。三个组件共同作用，节省幅度随运行框架变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19969)

### 只撤销误改的文件，怎样留下其他进度

Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet

🌟🌟

助手改错一个目录，整段回退会让无关工作也重做。系统跟踪文件操作依赖，撤销与指定路径相关的影响，再同步助手上下文。在两种编程助手的测试中，恢复更快，重新消耗的词元也更少。验证集中于两种底层文件系统上的叠加文件系统。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19986)

### 叫停执行者后，任务为什么还可能继续

When you tell an AI agent to stop, what actually stops? HaltBench and the evidence for permission withdrawal

🌟

用户撤回操作，当前执行者停了，接手者会不会继续？研究者在本地发件箱里改变取消消息的表述。相同撤回规则下，显示普通超时时四次有三次被接手写入，明确指出操作者取消时四次均未写入。只测了一套配置，计时对照也未达到预设标准。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20191)

### 写入记忆前，系统能认清信息来源吗

SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems

🌟🌟

记忆库一旦接纳不合适的记录，后续读取会反复受到影响。作者把写入、可见性和修复分开检查，对照可信字段与原始文本。三组各五百个场景的结构化测试中未观察到风险写入获准，原始文本则暴露出来源识别错误。可信字段是这一结果的重要前提。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20681)

### 等用户真的问到，再整理那段历史

Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory

🌟🌟

设备端把每段对话都预先整理成长期记忆，会花掉大量推理时间。作者先保存原始片段，问题触发相关区域时才整理，之后重复利用。三个基准的六组数据中，构建开销和响应延迟下降，回答准确率仍有竞争力。查询很少重访同一区域时，复用机会会减少。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21580)

### 通用编程助手能接手提示优化吗

Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists

🌟

让助手自由修改提示，可能把训练样例直接抄进指令。研究者限制长度和评测预算，用可执行反馈指导修改，在事实推理、句法约束和隐私删改上比较。受约束的助手能生成较短的指令，并减少样例照搬。三类任务都有确定的评分依据，开放写作未必适用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22663)

## 大模型推理与规划

### 隐去旧消息，怎样保住已经算好的前缀

Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness

🌟🌟

删掉一段历史消息，后面的缓存就可能因前缀变化而失效。新协议保留原始输入，另发一组标记告诉推理引擎哪些位置可见。四个模型与真实轨迹的测试中，缓存命中率约98%，相对重新处理输入提速至1.60至2.45倍。需要推理引擎配合管理可见位置。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19499)

### 长文一直能生成，还记得开头改过的事实吗

Write Before You Evict: Constant-Memory Streaming with a Causal Path to Old Content

🌟🌟

流式模型可以稳定续写很久，却读不到滑出窗口的旧值。作者在淘汰前把信息写入定长存储，遇到同一键的新值就覆盖。每个注意力头保留4096个状态时，一款八十亿参数模型在六万四千词元处的更新准确率从11%升至65%。大量相似内容仍会互相干扰。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21479)

### 让大模型先看一眼，何时比直接重答划算

When Is It Worth Asking the Large Model? Value-of-Information Routing for LLM Cascades

🌟🌟

小模型答完后，换更大的模型也可能把对的改错。作者允许先请大模型评估已有答案，再按预期收益决定是否重答。预算为每题都升级的一半时，四项任务综合分为77.3，单看预期增益的路由为75.9。短答案上多一次评估可能抵消节省。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21516)

## 检索增强生成与知识检索

### 用户没提旧事，助手怎么知道该查哪条记忆

Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval

🌟🌟

提问与旧记录没有共同关键词时，逐条比相似度容易漏掉隐含关系。作者缓存每条记录的内部表示，先整批粗读，再把候选和请求放在一起判断。927个隐含关联样例中，答对率为70.66%，专门微调的重排器为68.39%。训练用合成请求，真实日志中的收益未测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20088)

### 让数据助手读懂表名之外的业务习惯

Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData

🌟🌟

只靠表名和列名，助手很难猜对企业内部的计算口径。研究者从历史查询提炼语义，按表、列、数据分布和血缘逐层提供证据。两个查询基准中，相对三种基线的平均执行准确率分别提升60.58%和52.08%。历史查询稀少的新表能提供的证据更少。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21432)

### 记忆问答出错，先换个读法试试

A Second Opinion for Memory: Label-Free Error Stratification and Selective Repair for Long-Term Conversational Agents

🌟🌟

同一段对话被整理成事实后，有些线索会消失。作者从事实、对话窗口和完整会话分别读取，答案分歧时才复查。一项长对话测试的得分从72.6升至80.3，其中5.9分来自选择性复查。每题仍用约两万两千六百个词元，且测试假定问题有答案。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21999)

### 业务指标变了，问答助手要改多少处

Reliability for Analytics Agents: One-Hop Retrieval, Deterministic Computation, and Single-Source Truth Maintenance

🌟

同一个指标写进多份说明后，更新公式很容易漏改。作者让助手只查指标周围的定义，把多层计算交给沿依赖图执行的程序。供应链报表的六次变更中，每个事实只改一处，文字说明方案修改位置的中位数为十六处。设题者参与了建图，文字对照也未必代表成熟系统。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19310)

### 读几百页图文资料时，下一步该翻页还是推理

Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding

🌟

跨页问答中，一次检索失误可能沿着后续推理放大。作者让助手在检索、细读和推理之间动态选择，把分散证据写入同一份记忆。四项基准上，两种底座采用这套流程后均取得受测方案最高的平均准确率。比较集中在长图文文档，多份文件之间的冲突仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21852)

## 多智能体与协作

### 讨论得越一致，答案就越可靠吗

Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?

🌟🌟

多个模型讨论后的提升，有多少在第一轮投票时已经拿到了？作者用六套数据比较独立投票与后续辩论，分别追踪错改对和对改错。推理模型通常受益，指令模型却常退步，增加轮次更多提高了共识。是否值得继续讨论取决于成员能否核验他人推理。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20577)

### 接力传话时，最常丢的条件最要紧吗

Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?

🌟🌟🌟

多个助手转交任务，消息里改动最多的地方未必决定成败。作者分别修复被改写的约束和只润色措辞，再让接手者执行。三套基准与四种传话模型组成的十二种设置中，有六种的高频改动与最影响结果的改动不同。修复价值取决于接手模型怎样使用信息。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21020)

### 约会议时，只说有空够不够

What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination

🌟🌟

两个时段都能开会，挪动其他安排的代价却可能相差很大。作者让助手用四档负担描述可行时段，不给出具体私人成本。三款接口模型在已完成会议上，相对只报可行性的方案，额外代价降低36%至71%。分档仍会透露粗略负担，且只测了合成日程。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21786)

### 团队分工太细，哪些角色可以一起做

AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems

🌟

多助手团队反复转述相似职责，会消耗大量词元。作者离线学习哪些角色可以合成一个，再根据运行时的节点相似程度进一步合并。同一底座的六项基准上，平均准确率高于受测剪枝方案，词元少用47.1%至56.1%。动态改变成员的团队只能采用部分合并步骤。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22073)

## 大模型训练与对齐

### 同一套单元测试，为什么有些题更容易被钻空子

Predicting and Detecting RLVR Reward Hacking from the Verifier-Truth Gap

🌟🌟

自动判题器偶尔放过错误答案，会怎样影响训练？研究者把错误放行频率与策略真正解题的频率放在一起比较，再跟踪获奖答案中的错误。同一套代码测试在模型能解的题上较稳，在其余题上更易出现取巧。估计误收仍需要独立的正确性依据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.20932)

### 趁推理服务空闲，把经验写进小型适配器

BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity

🌟🌟

每次都把经验手册塞进提示，会不断拉长等待时间。系统利用服务空隙生成并验证轨迹，训练低秩适配器后在线加载。应用操作任务得分从27.2%升至33.4%，恢复了文字经验方案约78%的增益。测试使用四张高端加速卡，训练机会依赖流量空隙。

[阅读论文 PDF](https://arxiv.org/pdf/2612.21547)

### 训练智能体时，什么时候该少开几条并发

When to Remember: Working-Set Scheduling for Agentic RL Rollouts

🌟🌟

训练初期多跑几条轨迹能填满工具等待时间，后期长上下文被挤出又会增加重算。调度器分阶段控制并发，为缓存和循环状态的增长留出空间。在同一混合模型的四个基准上，速度达到原调度方案的1.08至3.71倍。收益受轨迹长度和显存容量影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.22039)
