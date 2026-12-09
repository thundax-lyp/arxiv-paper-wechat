---
title: "arXiv Agent 与大模型研究简报｜2026-12-07｜入选论文全览 1/2"
author: "Thundax"
summary: "助手记得旧偏好，却未必会根据新事件调整；编码代理尚未提交，工作区里的补丁却可能已经可用。本期从这些具体偏差出发，关注怎样用执行证据改善智能体工作流，何时需要重新推理，以及如何在检索和实验复现中保住关键证据。"
description: "助手记得旧偏好，却未必会根据新事件调整；编码代理尚未提交，工作区里的补丁却可能已经可用。本期从这些具体偏差出发，关注怎样用执行证据改善智能体工作流，何时需要重新推理，以及如何在检索和实验复现中保住关键证据。"
---

# arXiv Agent 与大模型研究简报｜2026-12-07｜入选论文全览 1/2

助手记得旧偏好，却未必会根据新事件调整；编码代理尚未提交，工作区里的补丁却可能已经可用。本期从这些具体偏差出发，关注怎样用执行证据改善智能体工作流，何时需要重新推理，以及如何在检索和实验复现中保住关键证据。

本期入选论文全览。

## 智能体系统与工具使用

### 把智能体的失败记录变成可验证的工作流修改

SWO: Structured Workflow Optimization for Self-Improving AI Agents

🌟🌟🌟

客服智能体办错业务时，问题可能出在提示、工具参数或流程逻辑。研究先归纳失败轨迹，再引导优化器选择修改位置，并把改动和复测结果写入历史。在客服基准中，单次任务通过率最高提高二十一个百分点。一项小规模留出验证也有整体收益，但某类业务修改反而退步。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06334)

### 让复现实验的智能体先锁定论文里的实验契约

Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm

🌟🌟🌟

方法把目标指标和实验约束从论文中抽出并固定，再让编码智能体适配环境和运行，由工具跟踪协议和结果。相同底层模型在二十五项任务中命中论文结果二十一项，对照命中十三项。研究衡量的是整套系统，单个阶段的独立收益以及不同硬件上的稳定性仍需核实。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07445) · [代码](https://github.com/AMD-AGI/Repo2Reproduce)

### 重复任务的技能编排可以提前做完

Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?

🌟🌟

研究把同类成功轨迹归成带槽位的预制流程，执行时识别任务类型、补上参数，再用新轨迹迭代流程。多个互动基准中，使用表现最好的测试骨干时成绩领先且交互步数更少。小模型也能复用大模型归纳的流程，但收益取决于任务重复度和归类是否正确。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07398)

### 实时游戏里的智能体怎样边看边想边行动

JoyTwin: Acting While Thinking in Real-Time 3D Games

🌟🌟

方法把慢速目标规划和快速屏幕观察、键鼠动作拆开并行运行，使游戏在模型思考时仍能被控制。使用同一规划骨干，二十八组比较赢二十组，推理成本平均低约三分之一。执行使用离散动作，局部操作未必总能跟上长程目标，尤其在需要精细控制时。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07498)

### 训练一个专门修复长程执行的智能体

Learning an Independent Repair Agent from Counterfactual Rollouts

🌟🌟

当执行器走错一步，修复模块比较保留当前动作与换一个动作的后果，再决定是否介入。论文在工具调用、网页和桌面评测中观察到收益，还能把有证据的修复蒸馏回执行器。成对轨迹需要能重放或分叉的环境，在线使用也要权衡额外推理和错误干预的代价。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07560)

### 围绕抽象推理竞赛，编码智能体做了哪些取舍

No Silver Bullets for Top-Ranked ARC-AGI-2 \& 3 Agents

🌟🌟

系统用独立求解器和重审模块写变换程序，在交互赛道则跨关卡保留观察和脚本，同时优化缓存、量化和离线学习。两个公开赛道分别取得八十七点二二和七十五点五六分。技术报告特别列出错误归因和失败尝试，成绩来自多组件合用，难凭单项对照解释。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07885)

### 长期记忆同时需要主题索引和细粒度证据

Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents

🌟🌟

长程问答常要把不同会话里的细节连起来。该系统先找可能相关的主题，再从片段中提取证据，让检索结果反过来校准主题判断。三套测试中，前五条证据的召回均优于所测对照，拆掉门控会明显伤害部分多跳任务。主要实验离线建库，尚未检验持续新增或撤回记录的场景。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06375)

### 用少量分歧案例更新智能体的旧规则

HARNESS-SHIFT: Evidence-Guided Self-Modification of Agent Harnesses Under Workflow Shift

🌟🌟

若候选规则在原回归集上表现相同，可以优先去查它们在新环境中给出不同答案的案例。报销日志回放中，六个新标签修正了十个漏判，但仅靠源数据选出的最短前缀规则也给出了相同结果。实验检验的是对下一条日志的预测，实际执行新规则是否改善流程仍待测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06385)

### 审核一组相似执行轨迹，再修改提示

Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories

🌟🌟

逐条标注智能体轨迹成本高，研究让多个智能体整理反复出现的失败模式，由审核者对模式给反馈并修订指令。六项测试中，性能与有标签对照接近，所需复核单位最多相差约一百九十五倍。一次模式复核需要查阅多条轨迹，因此单位数量的减少无法直接换算成人工工时。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06387)

### 让智能体记住尚待验证的假设

EBM: Evolving Belief Memory for Continual Learning Agents

🌟🌟

跨任务学习时，环境规律可能只得到部分验证。该系统保存命题、当前状态和依据，在后续任务遇到新证据时重新判断。数据库任务上平均回报居首，所存信念还能帮助另一个不读取原始轨迹的求解器。在扑克任务中的优势较弱，信念更新仍依赖模型判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06712)

### 从手机无障碍树提取操作意图可以省多少输入

AIX: Accessibility Tree-Based User Intent Extraction from Mobile UI Trajectories

🌟🌟

操作意图识别通常依赖截图序列。研究把点击和滚动绑定到无障碍树的语义区域，再用小模型提炼任务及必要细节。评测中，它用截图对照约百分之二点七的输入词元取得约百分之九十九的事实匹配分。收益受应用暴露的界面语义限制，真实端侧延迟还需单独测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06724)

### 让角色智能体在写入时就保存人物视角

Persona-Conditioned Memory Construction for Long-Term Role-Playing Agents

🌟

长期角色对话需要记住经历，也要记住角色如何看待经历。方法把客观事件与角色解读分别保存，并为解读链接支持它的事实。训练后的记忆模型改善了人物洞见召回和角色回答。评测含合成数据，覆盖角色有限，也未观察长期真实用户是否更认可这些回答。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06745)

### 怎样给模型和执行框架分配共同积累的轨迹

CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution

🌟🌟

当模型和执行框架都可以迭代时，同一条失败轨迹未必适合同时更新两边。该方法根据另一组件近期改动带来的行为变化及过往干预结果分派轨迹。在四个基准、四十轮测试中，多个固定分配对照停滞时仍有提升。持续收益仍取决于既定任务和迭代预算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06756)

### 减少持久记忆幻觉，从写入动作开始

DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction

🌟🌟

当最终答对也能得到奖励时，模型可能把助手建议误写成用户偏好。该方法在写入、更新和拒绝前核对来源与支持依据，并为不同操作单独给训练反馈。在记忆基准中，问答准确率为百分之六十八，幻觉率为百分之十一点八三。真实应用还需确认能否取得可靠的操作标注。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06943)

### 能否用少量向量替代每轮重复注入的技能文档

CompactSkills: From Textual Skills to Latent Steering for LLM Agents

🌟🌟

研究让模型内部的注入模块读取固定长度向量，训练其复现带完整技能文档时的行为。每份技能用三十二个向量平均缩短约五十倍，首词元延迟和输入消耗下降，准确率略低于使用全文。方案需要访问模型内部，且压缩后的技能不能像原文那样直接审阅。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07134)

### 先用编译器和确定性规则改写形式化证明

UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

🌟

方案保留定理陈述，先尝试规则改写，再让专门智能体在固定预算内搜索，只有编译通过且本地得分提高才收下修改。四十七题中四十四题在调用模型前就有改善。最终提交组合了多次运行，各类别对照样本较小，单类方法的优势还需更多数据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07926)

## 大模型推理与规划

### 规则引擎可以指出哪些证据值得重读

Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning

🌟🌟

如果输入事实读错了，规则执行得再精确也可能得出错结论。方法用符号运算标出当前决定依赖的最小证据集，或尚待补齐的关键未知项，再让模型定向复核。五项任务和两种骨干的十个组合中，准确率均高于对照。需要预先明确规则，若规格有错仍会传导到结论。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07766)

### 把决策计算交给程序，仍要检查模型有没有建错题

How Large Language Models Can Autonomously Perform Decision Analysis: Where the Boundary Lies, on a Classical Influence Diagram

🌟🌟

在一个已知最优策略的经典油井决策题上，七个模型自行编写程序的完整求解正确率是百分之八十二，直接回答只有百分之三十九。程序减轻了跨步骤算错的问题，但若模型误把沉没成本计入决策，计算仍会忠实执行错误规格。实验提供了部分图结构，不能推断复杂问题也能被正确建模。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06327)

### 为什么模型的隐式推理会退化成等待

When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse

🌟

研究限制骨干、数据和算术任务不变，比较多种连续隐状态推理方式，发现直接监督每个压缩状态能保住显式推理的准确率，延迟约为三分之一。去掉监督时，部分隐状态逐渐变得像单纯的暂停信号。实验只用一个小模型和合成任务，结果仍需在更大模型上检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06444)

### 上下文里的信息一样多，模型用起来却不一样

Equal Predictive Information, Unequal Context Utilization: Evidence Structure in Long-Context Language Models

🌟🌟

研究用条件互信息控制可预测信息，再改变证据是否分散、位置远近及干扰项。用四段都必须读到的线索替代一段直接证据时，四十亿参数模型的负对数似然增加零点三四。精确匹配信息量主要依靠受控构造，真实长文中的收益仍取决于任务和证据组织。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07339)

### 成本感知路由究竟该约束每次请求还是整批流量

Three Types of Cost-Aware LLM Routing

🌟🌟

研究把边际成本权衡、逐请求预算和总体预算分开，用相同的质量与成本预测比较路由算法。平均质量成本曲线领先的方法，在指定预算下仍可能做出更差选择。实验包括费用和估计能耗，分析限定在单阶段路由与可加成本，未覆盖多轮降级和模型级联。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07500)

## 检索增强生成与知识检索

### 多跳检索为什么会把已经找到的关键段落排出去

Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking

🌟🌟🌟

重排器常把与原问题不相似、却连起两段事实的材料挤出前列。研究先分解问题并找出桥接实体，再用语料索引核实，使关键段落进入前五。六个基准中，召回相对不重排最多提高十五个百分点。收益以初始候选已经包含所需证据为前提，主要语料为英文。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06892)

### 让检索模型在网络深度方向完成推理

Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers

🌟🌟

研究保留小型语言模型预训练时学到的内部循环，将它改造成检索嵌入器。一个十四亿参数版本在测试中接近更大的思考词元检索器，显存需求约为其五分之一到近三分之一，但吞吐低百分之八至三十三。训练和测试来自同域文档，跨域检索尚未确立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07682)

### 事实核验如何给冲突和证据不足留出位置

Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples

🌟🌟

方法把检索材料拆为事实三元组，通过显式规则合并支持、反驳和不确定信号，对无法判断的主张允许弃权。证据较干净时，准确率比使用检索原文高十二至十四个百分点。噪声上升后，结果对比无检索模型的优势消失，且证据互相冲突与证据缺失可能得到相同输出。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06456)

## 多智能体与协作

### 多智能体助手何时需要重新推理

Reasoning on Demand for Production Multi-Agent Assistants

🌟🌟🌟

一个广告助手先生成计划，再按规则识别运行时异常或关键交接，仅在这些时机调用编排模型。四百条真实执行的查询中，质量接近逐步推理，成本约低四成，中位延迟约减半。若起始计划的语义本身就错了，却没有触发异常，这种调度仍可能照常执行。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06883)

### 多智能体协作在什么时候应该分散决策

NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

🌟🌟

研究在相同仿真任务中比较中心调度和局部协调。小队且链路可靠时，中心能有效通盘决策。通信受损的救援模拟中，局部协调比强中心对照在救援比例上领先九点九至四十六点九个百分点。模拟器预先列出可选动作，真实开放任务仍要检验分散机制的边界。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06455)

### 部分智能体离线后，协作记忆还能回答哪些任务

CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents

🌟🌟

记忆容灾要关心可能同时失去哪些互补记录。方法先列出足以回答任务的证据组，再按访问权限和故障概率分布存储。合成任务在容量充足时受益，改造后的真实对话只在部分协议下有约四到五个百分点增益。容量收紧或故障先验改变时，优势可能消失。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07503)

## 大模型训练与对齐

### 教师模型为什么会跟着学生的错误推理走

When Teachers Follow Student Errors: Restoring Action-Level Self-Distillation

🌟🌟

学生写下错误推理后，带额外信息的教师也可能沿用错误动作。方法训练智能体在必要时标记重考虑，教师只在这些地点获得额外事后线索。在模拟家务中，十五亿参数模型任务成功率到百分之九十点七一，优于强化加蒸馏对照；别的交互任务迁移仍需适配。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07712)

### 棋类模型的最后一步答对了，推理过程也准确吗

Enhancing Reasoning Reliability in LLMs with Tandem Training: Chess as a Model System

🌟

研究让棋类模型在训练中与较弱模型交替生成，再用棋规核验双方都答对时的推理细节。串联训练减少了已将死仍描述后续走子的错误，最终着法准确率比普通强化训练高四点五三个百分点。实验局限于一步将死和固定搭档，无法据此推断其他任务的推理也更易交接。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06546)

### 只在奖励打平时用注意力信号减少视觉模型重复

Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse

🌟

视觉模型有时盯着已经生成的文字反复推理。研究用图像注意力估计回答质量，但只在原任务奖励相同的轨迹间使用该信号，避免高注意力的错误回答压过正确回答。域内测试有提升，第二次训练的增幅约为首次的一半，而且注意力依然无法保证模型看对了图。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06666)

### 让离散输出和连续细化共享训练信号

ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models

🌟

混合生成模型既要不断修订内部状态，也要确定最终输出。研究让两类动作共享一个由完成结果学得的价值信号，再以固定参考模型约束更新。八项测试均值从监督检查点的五十二点五升至五十九点七，高于最好对照的五十六点四。效果仍受所用生成骨干和奖励规格约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06768)

### 对齐库表和查询的表示，让小模型少猜列名

Align-SQL: Aligning Schema and SQL Representations for Small-Model Text2SQL

🌟

小模型将问题写成数据库查询时，容易把表与列配错。研究用统一的列级绑定表达库表和查询，再用执行正确性约束训练。三十亿和七十亿参数模型在多个基准中均有改进，结构绑定错误有所下降。结论依赖库表表示和训练数据，陌生业务的实际收益仍需核实。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06867)

### 在同一个决策点比较作答与调用工具

Action-Contrast DPO: Agent Calibration with Competing Actions

🌟🌟

研究先从智能体自身轨迹中挑出多个动作都说得通的状态，再由离线裁判评价同一状态下各动作的具体内容。主要实验中，这类局部对照比模仿或置信度路由表现更好，并能迁移到五动作界面。另一骨干需要双向构造对照，且模型从未提议的动作仍无法靠此方法学到。

[阅读论文 PDF](https://arxiv.org/pdf/2612.06988)

### 先判定安全边界，再把应答行为迁移到其他语言

Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation

🌟

跨语言安全蒸馏容易让模型连正常请求也拒绝。论文将教师的安全判断放在生成训练回复之前，以明确是否可答、能答到哪里。三个骨干相对常规自蒸馏都减少过度拒绝，攻击成功率的变化则随骨干而异。十种语言各配方仅做单种子，稳定性仍有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07023)

### 逐词遮蔽的收益有多少来自总体遮蔽率

Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models

🌟

扩散语言模型常按词的特点设置遮蔽概率，但整体遮蔽率也可能随之改变。对照实验发现，只改变整体比例便可复现约八成的域内困惑度收益，域外却仍可见词级信号贡献。结果来自小模型和单一训练语料，不同信号所产生的收益仍须逐项判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.07723)
