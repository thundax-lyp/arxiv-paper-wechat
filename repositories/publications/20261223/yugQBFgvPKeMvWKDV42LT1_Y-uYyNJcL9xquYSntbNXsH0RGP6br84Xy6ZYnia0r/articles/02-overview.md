---
title: "arXiv Agent 与大模型研究简报｜2026-12-23｜入选论文全览"
author: "Thundax"
summary: "助手最后办成了事，中途却可能忽略了用户的一句“先等等”。本期从这类过程错误出发，看怎样衡量每一步的贡献、让助手及时停手，以及怎样在漫长对话中留住关键证据。"
description: "助手最后办成了事，中途却可能忽略了用户的一句“先等等”。本期从这类过程错误出发，看怎样衡量每一步的贡献、让助手及时停手，以及怎样在漫长对话中留住关键证据。"
---

# arXiv Agent 与大模型研究简报｜2026-12-23｜入选论文全览

助手最后办成了事，中途却可能忽略了用户的一句“先等等”。本期从这类过程错误出发，看怎样衡量每一步的贡献、让助手及时停手，以及怎样在漫长对话中留住关键证据。

本期入选论文全览。

## 智能体系统与工具使用

### 桌面助手边听边做，用户还能随时打断

MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

🌟🌟🌟

将连续视听感知与动作执行分开，快慢决策共享上下文。免训练，滑动窗口按需回查原始交互。桌面验证集上表现接近深思型助手，步骤少18.4%。实时测试仅含十三项受控任务，仍落后于闭源对手。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35593)

### 让模型认出看似相关却办不了事的工具

Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling

🌟🌟🌟

先让模型推理筛出正确调用，仅回放调用输出，再用功能相似却不适用的工具构造拒调样本。从工具数据集取2500条训练样本，比较低秩与全参数微调。三十亿参数模型的单轮调用准确率从原始模型的62.6%升到75.0%。原始模型对照包含全部训练收益，多轮纠错仍需验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35696)

### 手机助手把重复操作编成可复用程序

ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation

🌟🌟🌟

根据界面状态调用已有程序，执行失败再纠错重编。安卓环境对照逐步推理助手。复用程序时延迟降低超过83%，词元消耗减少超过99%。首次编译和界面变化带来的成本要另计。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36465)

### 视频助手先准备提醒，也可以临时取消

Prepare to Commit: Four-State On-Policy Self-Distillation for Proactive Video Response Timing

🌟🌟

把等待、准备、取消和发出提醒分为四种状态。用在线自蒸馏对照继续监督微调。八项时机指标都提高，配合压缩和直接解码后控制器中位延迟降低31.7%。延迟对照使用完整窗口，不能把提速单独归给蒸馏。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36752)

### 更新技能库时怎样保住过去的好做法

Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents

🌟🌟

根据轨迹偏好评估候选程序，重组新旧技能。冻结模型，在四种交互与表格环境改变初始技能。各组初始技能均有稳定增益，最终测试超过对照方法。轨迹偏好覆盖不到的旧技能仍有退化风险。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36903)

### 重试成功后该换技能还是换用法

Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve

🌟🌟🌟

保存失败、诊断和恢复过程，分开更新案例与技能。冻结两套库迁移给七个模型。七个模型的技能命中率都提高，两个分布外测试平均任务成功率为35.4%。选对技能仍可能执行失败。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37318)

### 新事实推翻旧记忆时，谁来决定作废

BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory

🌟🌟

在提问前检查跨主题冲突，记录裁决再停用旧事实。对比人工决定与主题负责人决定。二十个双人冲突中两种方案分别答对二十和十九题。样本很小，更多参与者的分歧尚未覆盖。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36217)

### 游戏输了，先验证教训再写进记忆

A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents

🌟

反事实重跑可疑决策，筛选可复用经验。在对抗游戏中迭代搜索策略程序。吹牛骰子任务最佳程序分数提高，掼蛋主线策略击败十个参赛程序。共同演化也改变对手，排名不能单独证明记忆贡献。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36782)

## 大模型推理与规划

### 把完整历史留在主存，显卡只取当前需要的部分

DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving

🌟🌟🌟

将词义与位置分开路由，显存保留索引和热点，缺页时按需读取主存。冻结底座，按层分配检索预算，以均值补偿未选内容。四张高端加速卡上，五项基准宏平均准确率持平，达标请求容量最高为纯显存方案的1.81倍。依赖主存带宽与访问局部性，平均分无法保证罕见证据都能找回。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35756)

### 验证草稿的同时训练下一轮起草器

Just-in-Time Speculative Decoding

🌟🌟

复用目标模型验证时产生的特征，边生成边学习预测后续词元。无需离线训练，覆盖七个模型和十个数据集。生成速度达到原来的2至2.7倍。硬件、采样方式与生成长度都会改变在线学习成本占比。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35758)

### 压缩长上下文时留住连接两条线索的句子

BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression

🌟🌟🌟

从提示末尾双向追踪关联分句，逐个替换低分缓存项。免训练，覆盖三个模型与四种压缩器。约一万六千词元的五跳实体召回提高9.66个百分点。首词延迟增加3.30%，实体找回不等同于答案正确。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36074)

### 中间层再跑一遍，同样篇幅能推得更准吗

Post-Training Loops Do Work in Hybrid LLMs

🌟🌟

让中间层共享权重并用门控传递首遍信息。冻结外围层，对九十亿和二百七十亿参数混合模型后训练。固定1024个思考词元时两种规模都优于单遍对照。词元数相同仍需多算一遍中间层。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36244)

### 候选越多，择优效果可能反复转向

Nonmonotone Scaling of Best-of-N under Reward Misalignment

🌟🌟

分析代理评分与真实回报错位时的择优曲线。理论分析配合两项开放任务的模型裁判实验。观察到含两个转折点的曲线。裁判评分仍是替代指标，不能当作人类偏好的实测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37479)

### 先搜索策略描述，再写成程序

Think in Language, Act in Code: Searching Programmatic Policies via Natural Language

🌟

将自然语言策略搜索与可执行程序合成分开。在迷宫、探索与即时战略游戏中评估。搜索效率与所得策略质量均有提高。游戏可重复试错，未覆盖真实任务的执行代价。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35844)

### 让智能体按设备实测挑压缩方案

Agentic Optimization for Hardware-Aware Large Language Model Compression

🌟

批量评估量化、缓存降秩与稀疏注意力组合。每次规划评估四组配置。在两百亿参数模型的长输入测试中预填充耗时下降29.9%，满足留出集精度要求。搜索也耗费显卡时间，换设备需重测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36110)

### 只保留五分之一视听输入还有多少推理能力

OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning

🌟🌟

通过策略优化和自蒸馏筛选推理所需视听信息。多项全模态推理测试。保留两成词元时预填充加速至2.79倍，保留原准确率的91.8%。输入阶段提速伴随精度损失，不能当作全程加速。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36580)

### 多想几层能否让信心更可信

Looping Can Improve LLM Self-Assessment

🌟

对比内部循环计算和延长显式推理。以可变循环模型为主要实验对象。写得更长会同时抬高正误答案信心，循环通常更划算。结果依赖支持循环的架构。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36998)

### 让语言模型给程序搜索分配预算

Bias-Optimal Neural Universal Search With Large Language Models

🌟

按模型预测给程序前缀分配搜索时间并回溯。代码与谜题使用相同词元预算对照。成功率超过同模型常规解码。依赖快速验证，词元预算未计验证时间。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37003)

## 检索增强生成与知识检索

### 多跳检索把绕经实体的路径提前算好

HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval

🌟🌟

把经实体中转的随机游走编译成段落间连接。合并三个测试集构建较大语料池。在合并语料上检索速度超过最快图基线的550倍。只计检索环节，建图更新与生成耗时另算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36907)

### 检索、重排和规划共用一套参数

MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters

🌟🌟

用输入和计算深度区分多跳搜索的三个阶段。比较共享权重与单独任务适配器。分开训练适配器仅多召回0.7个百分点，合并推理时显存峰值从13.7升至20.9吉字节。结论取决于适配器部署方式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37124)

### 适配器权重记住措辞，回答却跟着事实走

What the Weights Say and What the Model Knows

🌟🌟

分别改写文档措辞或单个事实，对比权重距离与回答分布。冻结二十亿参数底座，用超网络生成低秩适配器。权重更接近只改事实的版本，回答却更接近同义改写版。受控属性问答的收益约为直接放入原文的一半。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35664)

### 记忆已经入选，为何回答还会漏证据

TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval

🌟🌟

保留交互原文，按人物、时间和原因等标签逐层记录筛选过程。对照扁平索引与不同排序。扁平索引可复现候选集合，部分条件下上层标签改善排序。检查的失败多在入选之后，建层级本身不能保证读到证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36145)

### 建知识图时同时奖励覆盖与精简

CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction

🌟🌟

逐段给抽取器提供覆盖度和紧凑度信号。在索引构建阶段训练抽取模型。所测问答准确率提高，图索引也更小。奖励偏好精简时仍需检查低频关系是否遗漏。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36662)

## 多智能体与协作

### 给每次任务交接计分，改进智能体分工

ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution

🌟🌟🌟

比较交接前后的任务状态，用清单核验进度。合并步骤反馈和终局监督训练编排器。三个评测子集平均准确率72.76%，最高基线为67.47%。清单能否覆盖开放任务仍有疑问。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36225)

### 对手可能在误导，规划时保留多种解释

OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information

🌟🌟

维护多个隐藏偏好假设，按各动作最差结果决策。免训练，比较普通与策略性误导环境。两类条件下均超过最强对照，消融支持信念和规划的作用。假设集合若遗漏真实偏好，保守选择仍可能失效。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36504)

### 智能体交接消息时按接收方需要传缓存

AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

🌟🌟

考虑接收方上下文，选择性复用发送方的消息缓存。同底座测试数学、知识和代码任务。消息缓存减半，约万词元任务准确率从77.10%变为76.95%。跨任务最大降幅达3.56个百分点，共享底座是前提。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37607)

### 多种游戏混合训练能否改善合作

Social Deduction Games for LLM Social Skills Improvement

🌟

让较弱模型与强伙伴跨游戏互动。三种游戏混合做群体相对策略优化。在未见说服与协作任务上比单游戏训练迁移更稳定。游戏种类有限，真实协商仍缺证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36107)

## 大模型训练与对齐

### 安全训练从危险决定发生的那一步开始

HILT: Hazard-Informed Localized Teaching for Safer Language Models

🌟🌟🌟

定位危险决策，让教师依据后续危害证据指导学生从该处重新作答。五个模型用自身采样续写做在线自蒸馏。相对整条轨迹蒸馏，五组误拒率均下降，降幅为6.09至23.60个百分点。训练依赖核验器定位，未识别的危害可能缺少监督。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35995)

### 用正确和错误答案给推理前缀定基准

CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards

🌟🌟

比较推理前缀对正误答案的支持程度，调整步骤奖励基线。两个模型家族，无需额外采样或训练奖励模型。单步耗时近似不变，达到对照终点表现的训练时间缩短约四分之一。依赖可核验答案，开放式生成较难照搬。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36549)

### 规划专家合并还是联合训练

Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning

🌟🌟

对比单领域专家、跨专家蒸馏和多域联合强化学习。控制更新次数，测试更大任务与未见领域。蒸馏保留较短推理过程，联合训练在新领域泛化更好。更新次数相同不保证总训练成本相同。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36734)

### 只有最终行程单也能训练工具规划

Learning to Surpass: Training Tool-Using Agents with Anchored Feedback

🌟🌟🌟

让智能体直接与参考结果比较，无需补写示范步骤。在行程规划中用锚定反馈优化策略。最终成功率80.1%，模仿补写轨迹为43.7%，换裁判仍见增益。行程约束便于核对，主观偏好仍靠模型判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36912)

### 训练具身推理要遮住动作之后的信息

Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents

🌟🌟

让演示推理只依据决策时可见的画面和历史。比较游戏模仿学习与在线强化学习。在线训练后具身任务成功率从35.1%升到44.5%。收益集中在游戏环境，离线训练提升较小。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36183)

### 按照推理依赖分配进度奖励

RLPgR: Reinforcement Learning from Dependency-Aware Progress Rewards

🌟🌟

以依赖图调整各段对结果的贡献。用专有模型初始化开放进度标注器。五项数学测试可与强结果奖励和过程奖励基线竞争。标注质量影响归因，优势未必跨领域保持。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36261)

### 退火阶段何时加入领域语料

ADIS-Law: Unified Scaling Laws for Annealing-Phase Domain Injection in Large Language Models

🌟

拟合注入时间、混合比例和学习率与损失的关系。用训练轨迹预测候选策略排名。预测与实测排名平均相关系数为0.936。损失排序未必能预测实际任务收益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36285)

### 表格算对了，还要核对取数位置

Provenance-Verified Training Signals for Executable Table Reasoning

🌟🌟

检查程序执行用到的表格证据，在正确答案之间建立偏好。多套可执行表格推理数据训练。加入证据来源监督后答案准确率持续改善。多条合法取数路径可能令偏好判断产生歧义。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37298)

## 评测与安全

### 能找出失误步骤，就能给训练打分吗

Counterfactual Ground Truth for Credit Assignment in Agent Trajectories

🌟🌟🌟

回放工具调用轨迹，在相邻步骤后分别分支续跑，用成功率差估计动作贡献。三个任务集共980条轨迹、2589步，对比十二种归因方法。已知结局时最佳裁判在愿意判断的关键步骤上有77%至79%判对方向，却无法可靠估计贡献大小。续跑估计依赖当前策略，有限采样也会引入误差。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35807)

### 用户中途改主意，助手还能按新要求办事吗

Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents

🌟🌟🌟

让用户改条件、暂缓授权或要求核实，逐轮对照工具状态检查行为。用动态对话轨迹监督微调，对照普通对话训练。动态任务单次成功率提高6.49至8.80个百分点，局部失败相对减少23.5%至33.9%。模拟行为覆盖有限，最终成功仍可能掩盖过程错误。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36176)

### 跨语言安全评测还要看拒答之外的行为

Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior

🌟🌟🌟

对照英语与印地语下相同请求的回答类型。用404个有害请求比较激活干预和提示提醒。安全提示对部分模型提升拒答更多，也增加无害请求误拒。两种语言的差距无法直接解释其他语种的失效机制。

[阅读论文 PDF](https://arxiv.org/pdf/2612.35721)

### 限制激活干预对正常回答的影响

RidgeSteer: Ridge-Regularized Activation Steering for Large Language Models

🌟🌟

用岭正则软约束干预方向，避免强制投影。对比不同模型的防护和数学表现。选定强度下各模型平均防护率均超过94%，完全误拒率未超过原模型。数学准确率仍有至多1.8个百分点差距，工作点会影响结论。

[阅读论文 PDF](https://arxiv.org/pdf/2612.36331)

### 智能体还在行动时就检查目标偏离

Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment

🌟🌟

让监督模型只看截至当前的行动前缀，逐步判断风险。利用教师逐步解释训练开放权重监督器。部分低成本监督器可与更昂贵模型竞争，剩余错误常源于证据权衡不当。只观察动作难以提前发现尚未外显的偏离。

[阅读论文 PDF](https://arxiv.org/pdf/2612.37493)
