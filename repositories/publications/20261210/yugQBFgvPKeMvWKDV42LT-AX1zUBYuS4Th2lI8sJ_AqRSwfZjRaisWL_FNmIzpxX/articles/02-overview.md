---
title: "arXiv Agent 与大模型研究简报｜2026-12-10｜入选论文全览 1/2"
author: "Thundax"
summary: "本期从证据与协作两条线看智能体：它怎样读到正确记录、保住完整证据链，也怎样在共享工作区提交结果，在办公室里问对人、等到答复。还有一项跨模型复测提醒我们，旧版本上成立的失败模式值得定期重新测量。"
description: "本期从证据与协作两条线看智能体：它怎样读到正确记录、保住完整证据链，也怎样在共享工作区提交结果，在办公室里问对人、等到答复。还有一项跨模型复测提醒我们，旧版本上成立的失败模式值得定期重新测量。"
---

# arXiv Agent 与大模型研究简报｜2026-12-10｜入选论文全览 1/2

本期从证据与协作两条线看智能体：它怎样读到正确记录、保住完整证据链，也怎样在共享工作区提交结果，在办公室里问对人、等到答复。还有一项跨模型复测提醒我们，旧版本上成立的失败模式值得定期重新测量。

本期入选论文全览。

## 智能体系统与工具使用

### 长期记忆的关键是把原始证据送到模型眼前

SeaMem: Structured Evidence Access for Long-Term Agent Memory

🌟🌟🌟

模型即使看过全部历史，也可能答错已在上下文里的问题。研究将原始记录按来源分组，有线索时追索，无线索时为各组分配阅读预算。在一个长历史基准上，它约用全量阅读一半的词元并提高四点一分，但侦探推理和部分总结任务仍落后。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13756)

### 共享工作区里的智能体怎样安全并行

TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed

🌟🌟🌟

两个智能体各自在副本上工作，直接合并结果仍可能掩盖执行期间的冲突。研究在汇合时核对并重放各分支的工具动作，只在模型输入有变化时重新请求。在五个基准的四十组任务上，系统平均比串行快百分之三十二，保证依赖工具操作能被隔离和重放。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14219)

### 网页搜索智能体的改进能力没有稳定逐代增长

Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?

🌟🌟

作者让创建者和执行者共同演进，再给每一代创建者相同的起点和任务，检验它改进搜索框架的能力。三个模型和三个基准上，一些后代超过初代，但改进能力没有稳定累积。该结果取决于所测的搜索任务和演进预算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14010)

### 在搜索路径中学习何时停止

ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts

🌟🌟

搜索智能体常在证据已够用后继续查找，也可能被后续材料带偏。研究从同一路径找更合适的停止点，把这些轨迹和自然采样一起用于训练。在四个多跳问答基准上，答案更准且调用更省，开放式调查是否能同样判断证据已足够仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14034)

### 按时间邻近性组织对话记忆

Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents

🌟🌟

对话记忆如果先拆成孤立事实，再重建关系，写入会增加开销。研究把邻近发言归进局部树，命中摘要就纳入相关子事实，同时保留跨段检索。在三个基准上，这样以较少写入词元取得较高模型评分，但还不能推及真实的持续交互。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14626)

### 给智能体软件接口加入可核验的提交状态

A2SI: Designing Agent-to-Software Interfaces

🌟🌟

工具调用超时后，智能体往往无法判断应用已提交还是仍在处理。研究将应用可确认的提交状态纳入接口，并让系统按状态决定是否重试或交给人工。带事务记录的测试四百六十五次未重复执行，证据来自隔离环境，外部并发编辑仍有限制。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14773)

### 冻结模型权重也能改进开放网页搜索

Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement

🌟🌟

网页搜索的表现会受到查询、证据核验和汇总规则影响。作者冻结基础模型，分层改进搜索框架并定位失败原因。在所测设置中，部分任务较最强外部基线提高十分以上，部分设置的总成本降低过半。证据主要来自文本网页任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15230)

### 先预测智能体框架改动的长期收益再实测

HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses

🌟

每次改动智能体框架都跑一轮真实任务，迭代成本很快上升。研究先预测连续改动会造成什么行为变化，挑出更有希望的路径再实测，并把结果用于更新预测。在两个环境中，计分执行减少六成以上，跨环境应用取决于预测是否仍准确。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15249)

## 大模型推理与规划

### 分词更昂贵的语言反而会压缩推理过程

High-Fertility Languages Reason in Compressed, Load-Bearing Chains

🌟🌟

同一段意思用不同语言表达，分词开销可能相差很多，但模型推理链的长度并未同比增加。截断和往返翻译对照支持内容也发生了压缩。回译轨迹能教会学生写出更短的英文推理，但五百题比较未显示它优于未微调模型的效率与准确率折中。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13913)

### 在长上下文预填充之前拼出互补证据

AtFree: Evidence Selection Before Prefill for Long-Context LLM Inference

🌟🌟

长材料送进语言模型后，生成前的预填充已经付出了主要的读入成本。研究先筛候选，再按已选内容补充互补片段。在十七组模型与任务组合中都找到了保留至少全量输入百分之九十五分数的配置，十五组取得对照方案中最大的首词元加速。换任务仍需校准。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14279)

### 给离散解码保留备选词元的一点信息

Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement

🌟🌟

自回归解码每轮只留下一个词元，其他高概率选择随即消失。研究将备选分布的信号作为小幅修正加回已选表示，在三种模型的竞赛数学测试中提高八次采样通过率约七至十个百分点。调节系数经开发集选择，服务开销和迁移效果需单独验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14564)

### 让扩散语言模型按输入挑选解码调度器

From Coupling to Adaptation: Proxy Guided Test-Time Decoding for Masked Diffusion Language Models

🌟

掩码扩散语言模型要决定每一步先揭开哪些词元。研究发现调度器的优劣随模型、任务和步数改变，早期解码信号可用来挑选调度器，找回相较随机选择的大部分收益，且省去运行全部候选的算力。评测的生成长度最多五百一十二词元。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14222)

### 把循环语言模型的退出层当作概率混合

Direct Mixture Optimization: Your Looped Language Model is Secretly a Finite Mixture Model

🌟

循环语言模型可以让不同词元经过不同轮数。研究把各深度的输出看成概率混合，直接优化混合似然，再研究提前退出后的缓存补全。两种小型骨干更能适应不同深度，且在浅层缓存复用时维持较高生成保真度，大模型和长续写尚未验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14712)

## 检索增强生成与知识检索

### 多跳问答的缓存压缩要按完整证据链保留

ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA

🌟🌟🌟

多跳问答常需几个事实同时成立，缓存保住多数证据词元也可能漏掉决定答案的一环。研究先用可复用索引组合证据链，再把符合预算的片段交给模型。一个五百题留出集上，完整链保留率由百分之二十七升到四十六，仍有超过半数的题未保全。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14415)

### 知识库更新后可复用完全相同的生成请求

Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation

🌟🌟

知识库内容更新后，有些问题发给模型的完整请求其实没变。研究复用这类请求的旧输出，继续以新参考答案核对。软件文档回放省掉约一半生成并重现全部十一项已知退化，另一套任务的复用率不足一成，节省空间取决于检索稳定性。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14597)

### 让分布式检索按分片负载和查询难度分配算力

Aldebaran: Algorithm-system Co-design via Micro-cluster Balancing and Adaptive Query Searching for Retrieval-Augmented Generation

🌟

分布式向量检索会被慢分片拖住，也会把过多算力花在简单问题上。研究将语义簇细分后再均衡放置，并按查询难度预测搜索深度。与最强分布式对照相比，检索最高加速一点六一倍，难查询召回也有提升，实际收益仍取决于硬件和索引布局。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13965)

### 把日志模板变成自然语言可搜的故障线索

ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis

🌟

值班人员常知道故障现象，却不知道日志用什么字面表达。研究以模板为单位建索引，再训练编码器把自然语言问题和相关模板拉近。自然语言查询的平均倒数排名提高到零点三八，跨行业部署仍会遇到日志字段和记录习惯变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14245)

### 给多轮图检索维护一张可追踪的证据图

CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval

🌟

多跳图检索容易在几轮之后丢掉先前的依据，也可能反复搜索同一关系。研究持续更新一张查询专属证据图，再以这张图决定后续重点。在三项多跳问答上，它压缩了历史并优于所比较的基线，效果仍取决于底层关系图的质量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14996)

### 让关系查询贯穿多跳证据检索

ROPE: Relational Orchestration of Parallel Evidence for Multi-Hop RAG

🌟

单独看起来相关的文本，放在一起未必能组成答案。研究将问题拆成有依赖的关系查询，并行检索后按需要组装短证据包。在统一编码与回答模型时，三项多跳问答的平均准确率比最强基线高百分之四点七，单跳任务上的成本与收益未验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15038)

## 多智能体与协作

### 多智能体递归训练主要改善信息共享

Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

🌟

一个团队答对更多问题，可能是成员把原先藏在各自手里的信息说了出来。作者分开测量信息分享与拿到信息后的推断表现，观察到多轮递归首先改善分享，更换成旧讨论训练会损失收益。这个结论来自一种模型和四人协议。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15369)

### 让协作智能体用对话经验发展共享语言

Dial2Lang: Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs

🌟

共享语言能否交给新成员，取决于可以传递多少有效经验。研究把对话总结为按角色保存的语言规则，在指称游戏和协作任务中提高成功率，个别迁移设置几乎省去重学开销。实验多用固定角色，复杂团队是否仍能形成稳定约定有待验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.13755)

## 大模型训练与对齐

### 复用有用的搜索轨迹前缀来训练长程智能体

Scaling Trajectory Evolution for Long-Horizon Search Agents

🌟🌟

长程搜索训练往往反复从头采样，再丢弃大量失败轨迹。研究把已有搜索经验组织成图，在合适位置复用前缀并探索新动作。相近合成开销下，正确新增轨迹约为独立采样的一点九倍，训练后的五项搜索均分提高。开放任务还需解决轨迹判定问题。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14636)

### 训练时先给困难轨迹一次自我提示

One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning

🌟🌟

当同组训练轨迹全部失败，组内相对奖励就无法指出哪条更好。研究让部分轨迹先试拟下一步，以增加得到有效反馈的机会，推理仍是单次行动。多个工具调用分组的成功率提高，但训练时的额外草拟会占用算力，是否省时依赖任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14890)

### 把人工智能论文变成研究决策的训练题

Training LLMs to Guide Research by Studying AI Research Papers

🌟

研究智能体提出一个方案后，往往要过很久才知道选择是否有效。作者从现有论文提取中间研究决策，为它们编写可评分任务。训练改善多种留出设置下的研究建议，并有实施后超过所复现实验的案例，但代理评分无法替代大规模执行验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15445)

### 给递归自博弈保留已经掌握的任务原则

Preserving Task Principles in Recursive Self-Play

🌟

模型自博弈后整体正确率可能上升，却更常违反此前遵守的规则。研究以可自动核验的旧任务约束学习，并在能力变化时刷新任务库。一个工具调用任务提升四点六一个百分点，调用协议也得到较好保留，方法依赖能清楚写成检查条件的规则。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14114)

### 模型的情绪方向可以跨语言迁移

Emotion Activation Steering Across Languages: Shared Geometry, Coherence, Transfer and Side Effects

🌟

六种语言的情绪表达在模型内部是否共享结构，可以用跨语言干预来检验。五个开放权重模型中，外语提取的方向往往也能改变目标语言输出的情绪，孟加拉语和斯瓦希里语的方向则较不一致。故事由模型生成，迁移证据主要来自这套生成与判读协议。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14333)

### 让界面智能体在困难状态探索不同屏幕位置

SG-GRPO: Spatially Guided Group-Relative Policy Optimization for GUI Agents

🌟

界面智能体在同一困难截图上反复尝试近似位置，训练就很难分辨更好的策略。研究把空间前缀引入采样，并降低重复失败区域的训练权重。两个移动界面基准上的动作精确匹配领先对照，是否会带来真实应用中的长程完成率提升仍待验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14921)

### 用双视角监督教个性化智能体写记忆

OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision

🌟

个性化助理需要边对话边写记忆，训练时直接给它理想的历史会掩盖积累误差。研究让教师用双向信息监督学生自己生成的轨迹，并在线重放重建记忆。在两个基准上总体表现改善，但加入示例对不同上下文长度的效果并不一致。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14993)

## 评测与安全

### 压缩模型缓存时保住指令优先级

AuthorityKV: Preventing Authority Reversals in KV-Cache Compression

🌟🌟🌟

缓存压缩可能让语言模型违背原先遵循的高优先级指令。研究在压缩前利用应用已有的角色和来源标记保护关键内容，保持原缓存预算。在三种模型与三种压缩器的对照中，仅用角色和来源就消除了约九成已观察到的反转，效果依赖元数据可信。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14376)

### 很多大模型研究结论随模型换代而减弱

The Shelf Life of LLM Findings

🌟🌟🌟

用旧模型发现的失误，在新模型上可能已经减弱。研究复现原始测试并在二十个模型上追踪效应量，五十条结论中二十二条达到过期判据，十七条减弱。结论样本偏向能靠提示词和简单评分复测的工作，估计时长只适用于已达到过期判据的条目。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14811)

### 办公智能体的难点是知道何时问、等和告知

Cooperation Bench: Tools Are Easy, People Are Hard

🌟🌟🌟

工具操作正确也可能把一项办公任务做坏。作者在模拟物业公司安排可互动的同事，让智能体处理需要询问、等待批准与发送通知的工作。七十五项任务各跑三次，最好的模型可靠通过率只有百分之三十八点七。真实团队的行为可能更复杂。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15271)

### 金融对话查数最容易漏掉的动作是澄清

FINCH 2\.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL

🌟🌟

金融查数对话的难点包括知道什么时候应先问清楚。基准先确定每轮应采取的动作，再生成话术并验证查询。三个开放权重模型的拒答召回接近或超过九成，但只识别约三成半到近六成需要澄清的轮次。对话脚本固定，未测真实用户如何回应。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14463)

### 运行监视器能用不等于换模型后也能用

Monitorability Is Not Portability: Directed Evidence for Runtime Monitor Reuse

🌟🌟

更换智能体的模型和工具后，旧监视器识别故障的能力可能一起改变。研究把可检测、可迁移和来得及干预分开测试，发现某些跨配置迁移接近随机，且事后检出未必来得及阻止动作。所测模型组合有限，无法推出通用的能力曲线。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14846)

### 多轮自训练的平均收益没有显示加速

Recursive Self-Improvement of Large Language Models: A Meta-Analysis

🌟🌟

语言模型在自己产生的数据上连续训练，有时能提高成绩。作者汇总可比较的研究，发现报告三轮的序列中平均边际收益缩小，没有看到加速，而且预测区间容许负收益。由于算力匹配对照罕见，当前汇总难以判断提升有多少来自新能力。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14864)

### 擦掉图例后，模型仍会给出精确数字

ChartEvidence: When a Chart No Longer Determines the Answer

🌟🌟

柱高还能读出时，模型可能忽略图例已经无法说明柱子属于哪个系列。作者对同一问题分别删掉柱形和必要图例，在合成图的通过读取检查样本中，擦掉必要证据后仍有约八成半给出具体答案。实图选择偏向可编辑图例和清晰标记。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14930)

### 多用户智能体口头拒绝后仍可能泄露信息

Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents

🌟🌟

一个助手服务多人时，用户过去获准访问的资料可能在权限变更后继续影响回答。研究以可信来源和当前授权控制历史信息的贡献。长历史基准中，指定敏感内容泄露减少，授权任务仍能完成。数据来源标记和基准中预定义的泄露范围限制了结论。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15113)

### 数据智能体反复试验时会忘记控制多重比较

Multiplicity Amnesia and Paralysis in LLM Data Agents

🌟

数据助理测试了很多子群后，最显眼的结果可能只是碰巧。研究在预注册的合成仓库试验中观察到多重比较失控，也看到部分模型在提示约束后不愿报告。结构化统计提示贡献了主要保护效果，会话记账是否额外有用尚无明确证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15333)

### 长程智能体要同时记住状态和下一步动作依据

CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents

🌟

长程任务中的关键证据往往在后来才显得重要。作者延后给出请求，再分开检查证据有无保留、能否读出和能否决定下一步。某些结构化记忆已恢复正确状态，却无法支持正确动作。受控对照便于定位问题，真实长期任务的错误分布仍不清楚。

[阅读论文 PDF](https://arxiv.org/pdf/2612.15367)

### 用模拟密室分辨机器人的规划错和执行错

RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs

🌟

具身智能体失败时，总成功率无法说明是计划不合适还是动作没做好。作者在模拟密室中逐侧替换规划器和执行器。即使用参考执行器，最佳规划器也只在部分场景完成任务，学习执行器的单项成功率也有限。结论受谜题类型和机器人形态约束。

[阅读论文 PDF](https://arxiv.org/pdf/2612.14646)
