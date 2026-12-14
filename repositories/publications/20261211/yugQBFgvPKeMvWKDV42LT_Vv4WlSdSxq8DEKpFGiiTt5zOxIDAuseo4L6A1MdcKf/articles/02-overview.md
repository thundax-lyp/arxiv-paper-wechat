---
title: "arXiv Agent 与大模型研究简报｜2026-12-11｜入选论文全览 1/2"
author: "Thundax"
summary: "把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。"
description: "把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。"
---

# arXiv Agent 与大模型研究简报｜2026-12-11｜入选论文全览 1/2

把工具清单放进提示，助手还会编造名称吗？笔记记得住旧答案，条件改了还能重算吗？本期从这两类失误出发，看看如何追踪技能说明对动作的影响，以及怎样把网页搜索的波动和模型能力分开测量。

本期入选论文全览。

## 智能体系统与工具使用

### 让主模型直接读取其他智能体的推理轨迹

Harness/Model Co-Design at the Architectural Level via Programmable Latent Context

🌟🌟🌟

只交最终答案会丢掉判断解法优劣的线索。作者冻结主模型，训练编码器把轨迹写入模型内部表示。在只有部分解法正确的数学题上，选对率达百分之八十六点六，文本汇总最高为百分之七十七点二。需要访问模型内部接口。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15697)

### 技能文档里哪一段让智能体走错了路

Agentic Skill Attribution via Causal Graph Discovery

🌟🌟🌟

删掉一句说明可能改变工具选择，进而改变任务结果。研究者分别干预文档片段和执行行为，用因果图追踪影响。按诊断删除有害片段后，成功率平均提高百分之二十点三。归因需要额外试跑，结论取决于采集到的行为。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15898)

### 旧答案记得住，前提改了还能重算吗

Revision-Ready Memory: What a Note Must Keep So That a Changed Premise Can Be Recomputed

🌟🌟🌟

压缩笔记常把推理规则和中间量一起删掉。研究者在四个领域修改前提，再用隐藏测试检查模型是否沿用原规则。三十二字符摘要保留了百分之九十八的回忆准确率，重算准确率却从百分之九十一降到五十七。构造题的规则范围有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16362)

### 数据助手学会旧流程后，还能认出新口径吗

From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents

🌟🌟🌟

连续查表时，复用经验可以省钱，也可能沿用过期条件。作者将七百四十二条查询编成连续任务，分别测流程复用、业务理解和变化适应。完整测试中复用流程减少八成以上工具调用，数据变化后却常用错经验。材料依据企业反馈用公开数据构建。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16865)

### 智能体改进后，第一次遇见新题也能做得更好吗

HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing

🌟🌟🌟

重复尝试同一道题容易夸大经验迁移。系统按任务组合执行模型和流程组件，轮次之间只保留通过执行验证的修改。在家务模拟中，已完成运行的新题首次成功率比冻结对照高八点六个百分点。模型选择和流程调整共同影响结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16328)

### 先判断当前处境，再决定技能该用哪几步

B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents

🌟🌟🌟

检索到的操作手册可能包含已经做完或眼下无法做的步骤。助手根据动作与观察更新文字记录，逐条判断技能是否适用并改写指导。在家务和购物模拟中，成功率最高且平均环境步数最少。仅测试文字环境，步数也未计入内部推理开销。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16400)

### 智能体改代码时，怎样保住已经做对的题

Better at Tasks, Better at Self-Improvement? Controlling Collateral Regressions in Recursive Self-Improvement via Error Books

🌟🌟🌟

新版本多解出几题，也可能弄丢更多旧答案。作者分开记录新增成功和退步，针对退步修一次，再按原版本自身波动筛选。数学阅卷测试中，十次比较对贪心选择取得八胜两平。固定控制器下的任务进步不能证明改进程序本身变强。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16674)

### 编程助手怎样排除看起来更快的无效补丁

StackEvolve: Autonomous Optimization of AI Systems with Coding Agents

🌟🌟🌟

共享机器的负载波动会制造虚假加速。研究者让助手独立改代码，在同一节点交替运行新旧版本，并核对数值和整步表现。配对实验中，一套编程强化学习系统整步速度达到原来的二点三二倍。跨时间快照测出的倍数不能与配对结果混用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16914)

### 用轻量裁判挑出值得复核的工具计划

Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents

🌟🌟🌟

每一步都请大模型复核既费钱，又可能改坏正确计划。小模型先写明数据来源和返回类型，轻量裁判标出疑点后才请大模型介入。离线函数调用测试中，相关性得分接近逐次复核方案，复核调用约为其九点五分之一。阈值影响漏检和成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17231)

### 一个月的数学研究如何在换路后接着做

SEEK-MATH: Engineering Long-Term Mathematical Research with Humans and AI

🌟🌟

证明路线走不通时，旧工作里可能还有可复用的引理。系统分别保存命题、定义与假设、想法和证明尝试，并记录依赖。作者报告智能体在三十二天项目中切换路线、复用结果并完成证明。缺少受控消融，自动核验也不能代替独立审稿。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16233)

### 把待办清单按状态分组，能少翻多少旧页

State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification

🌟🌟🌟

清空工具历史后，智能体往往重新阅读查过的页面。作者保留相同事实，把按编号排列的清单改为按处理状态分组。随后二十次调用中，平均重复读取从十点二一次降到四点七三次。只测一个模型，额外完成的任务多来自模拟发票。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16239)

### 工具正常返回后，任务结果还要再验一次

Reliability Must Be A Protocol-Level Requirement of the Agentic Web

🌟🌟

调用顺利结束时，内容仍有可能出错。作者在会话层保留上下文和错误信息，提交前用可执行条件验收。四项受控测试中，通过验收的结果没有违反执行判据。被拒绝的任务仍可能没有完成，开放对话也缺少同样明确的判据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16953)

### 用纯文本文件给智能体减轻记忆负担

SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents

🌟🌟

反复调用记忆工具会消耗大量上下文。作者用纯文本文件配合三种操作管理长期记录。两套基准上，记忆表现改善，部分设置下用量约减半。关键词检索仍容易漏掉措辞不同的同义记录。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15525)

## 大模型推理与规划

### 把解题计划蒸馏成能跨步保留的视觉记忆

Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles

🌟🌟

画面消失后，解谜助手还得记住先前看过的牌面。训练时用求解器计划指导内部表示，再让这些表示随动作传递。记忆谜题中，相同训练下的成功率从百分之三十四升至七十二。真实场景未必有求解器提供完整计划。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15943)

### 数学草稿要从哪一步开始改

GUIDE: Error-Guided Masking for Diffusion Refinement of Autoregressive Drafts

🌟🌟

修改一个正确步骤可能破坏整道题。作者固定起草和编辑模型，让裁判决定是否修改以及遮住哪些位置。在一千三百一十九道小学数学题上，准确率从对照的百分之五十五升至六十二点三。调用裁判的成本要另外计算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16051)

### 扩散生成越长越容易重复，怎样控制落词顺序

Lost in the Canvas: Suppress-Release Decoding Against Length-Induced Degeneration in Diffusion Language Models

🌟🌟

预留篇幅增加后，扩散模型更容易生成退化文本。作者跟踪最左侧未填位置，暂时压低远处位置的优先级再逐步释放。两个模型的四项开放测试中，多数设置的退化最少，长输出改善更明显。结果针对按置信度解码的模型。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16437)

### 草稿模型压缩后，推测解码真的更快吗

Outlier-Preserved Quantization for Speculative Decoding

🌟🌟

小模型起草更快，主模型却可能拒收更多词。作者保留异常值，并用完整精度草稿作参照挑选量化配置。在一套二百七十亿参数模型服务配置中，速度比默认方案快百分之十一点四。换硬件后应同时复测接收长度和执行开销。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16478)

## 检索增强生成与知识检索

### 多跳检索每一步都有依据，为何最后仍会答偏

HopAlign: Test-Time Alignment of Intermediate Executions with Question Structure for Multi-Hop Question Answering

🌟🌟

中间答案有出处，却可能没有解决原问题需要的关系。作者用问题结构核对查询、证据和答案之间的衔接，推理时调整执行路径。多个底座模型的最终答题表现改善。诊断部分使用标准答案导出的结构条件，线上难以直接取得。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16573)

### 多跳问答不用每轮都写一段推理

MAGNET: Accurate and Efficient Multi-Hop Question Answering via Evidence-Conditioned State Tracking

🌟🌟

每找一条证据就生成解释，容易拖慢连续查询。作者随已读证据更新状态，直接重排后续候选材料。四个模型和两套问答测试中，端到端延迟较交替生成与检索的对照降低百分之五十五点七。单独报告的服务加速未计入问题分解。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16618)

### 跨期问答要先找齐每个时间点的证据

ChronoRAG-G: Slot-Grounded Temporal Evidence Resolution With Ordered Obligations Over a Graph-Structured Context Corpus

🌟🌟

财报问答只要漏掉一个季度就可能比错数字。作者把实体、指标和时期列为必查项，再沿图逐项补证。在一千零五道电话会议问题上，经审核的答案准确率为百分之八十点七。金融材料之外的日期表达仍可能改变效果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15511)

## 多智能体与协作

### 多人讨论既要纠错，也要保住原本的正确答案

Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems

🌟🌟

最终得分看不出讨论中谁改对了、谁又被带偏。作者逐步统计保留正确答案和修正错误的比例，组合表现互补的通信结构。十二套数据上的实验支持用两种变化挑选协作方式。完整轨迹在执行前不可见，在线选择要考虑试跑成本。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16188)

### 让少数派证据有机会纠正辩论结果

Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty

🌟🌟

多名智能体可能很早就同意一个错误答案。作者逐个移除成员的意见，估计各自对共识的贡献，动态汇总证据。六项测试中平均准确率提高约百分之四，部分早期错误多数得到纠正。增加参与者的额外收益有限，调用成本却会上升。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15896)

### 多个助手合作后，记忆该归谁保管

RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

🌟🌟

一份团队总结容易抹去每个角色掌握的证据。作者让各角色保存自己的执行片段，沿协作关系提供相关信息。两套基准综合得分比最强对照高五点六九分，九组跨框架测试中八组领先。分工经常变化时，记录归属需要重新判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17124)

### 多语言指令数据怎样补齐遗漏的领域

M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration

🌟🌟

直接从种子例子扩写容易反复覆盖熟悉的话题。四个智能体分工生成、检查并退回修订，合成九种语言的两万七千条样本。领域覆盖得分从百分之五十八点三升至八十九点七九。覆盖更广仍不能保证每个文化细节自然准确。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16525)

## 大模型训练与对齐

### 数据有限时，反复读同一批文本还能学到什么

Language Denoising Objectives Extend the Value of Limited Data

🌟🌟

语料用完后继续预测下一词，模型容易过拟合。作者把随机遮盖片段再复原的目标混入常规训练。重复使用领域语料时，混合训练能承受更多轮次，数学题峰值准确率也更高。结论针对数据紧缺，不能据此忽略额外计算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16107)

### 让扩散语言模型学会把字段留空

Teaching Masked Diffusion Language Models to Say Nothing

🌟🌟

固定模板里有些位置根本没有对应内容，强制填满容易添错信息。作者在训练时允许模型对单个位置放弃填词。语义角色抽取中，一步填表就能完全符合格式要求。格式正确仍可能填错角色，同步生成也看不到相邻位置当步的决定。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16095)

### 奖励模型偏爱好文风时，纠偏也有代价

When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models

🌟🌟

行文流畅可能让错误答案获得更高奖励。研究者控制答案风格，再用两种事后干预加强正确性信号。一项设置中，困难组提高约二十九个百分点，简单组却下降近同样幅度。只报告困难组会高估整体收益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16238)

### 在离散填词之间保留连续的修改空间

Into the Continuum: Efficient Semi-Continuous Diffusion LLMs

🌟🌟

扩散模型一旦把中间结果定成词，后续修订余地就会变小。作者从遮盖状态出发，在中间步骤随机细化连续表示。七十亿参数版本在两套代码测试上同时提高得分和吞吐量。加速幅度随测试集变化，不能直接换算成线上响应时间。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16310)

### 给同一道题的不同解法发探索奖励

Context-Aware Intrinsic Reward for LLM Exploration

🌟🌟

强化学习可能让模型越来越依赖一种解题路径。作者让辅助模型比较同题的多份回答，按上下文评估思路新颖性。竞赛编程测试中，十六次尝试至少成功一次的指标提高百分之十五。多次采样的收益不能照搬到单次作答。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16560)

### 专家选错了，还是选中的专家做错了

CF-MoE: Decision-Aligned Credit Factorization for Mixture-of-Experts Agents

🌟🌟

混合专家智能体收到一个最终奖励后，很难判断该改哪项决策。作者在相近交互条件下比较专家选择，再分配执行贡献。九组模型与任务搭配均超过对照。一组训练测得显卡总时数增加约百分之五点六。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16587)

### 修改多语知识时，怎样少改到无关事实

SLEA: Shared Locality-Preserving Editing for All Languages

🌟🌟

更新一种语言的事实可能干扰其他语言的知识。作者把跨语言共享信息和各语言特有的索引分开处理，联合写入修改。四个模型上的多语事实测试显示，无关内容保留得更好。批量事实编辑的结论尚难推广到开放式长文。

[阅读论文 PDF](https://arxiv.org/pdf/2612.16371)
