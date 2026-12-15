---
title: "arXiv Agent 与大模型研究简报｜2026-12-14｜入选论文全览 1/2"
author: "Thundax"
summary: "用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。"
description: "用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。"
---

# arXiv Agent 与大模型研究简报｜2026-12-14｜入选论文全览 1/2

用户把车票改到周五，助手该跟着改酒店吗？本期从一次改口追到整条执行链，看看助手怎样保留有效信息、试写外部服务，以及遇到疑点时怎样联系到人。还有一个反直觉的发现，正确工具总排第一，竟让一组小模型考得更差。

本期入选论文全览。

## 智能体系统与工具使用

### 让智能体试写后读到变化，又不改动线上数据

ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents

🌟🌟🌟

智能体试建一条记录后，下一次读取应该看到什么？系统把写入暂存在会话日志里，读取时再将变化合入实时结果。模型调优的任务通过率从模拟工具组的66.7%升至83.3%。搜索排序等隐藏逻辑很难仅凭接口还原。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17637)

### 用户改了车票日期，酒店日期该不该跟着改

Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision

🌟🌟🌟

用户改口会牵动先前复制过来的多个字段。研究者让模型只提取本轮改动，由台账维护字段之间的依据关系，负责撤销与恢复。两款模型能在74%至81%的样本中找到新值，完整状态正确率却只有9%至11%。台账的优势很依赖预先给对的关联。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18963)

### 智能体何时值得为重复任务造工具

When Should Agents Build Reusable Tools?

🌟🌟🌟

一次修补很便宜，写成通用工具要多久才能回本？控制器估计同类任务重现的频率，同时考虑工具能否通过验收和再次奏效。在两百条长尾接口迁移序列中，建模成本比首次见到就建工具低6.7%。实验没有计入长期维护。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17463)

### 工具检索和描述改写，哪一步值得调

Selective Tool-Context Calibration for MCP Agents

🌟🌟

工具库变大后，检索方式、候选数量和描述措辞都能调整。研究者在八个小模型上用留出样本检查每项调整能否稳定提高准确率。用正确工具召回率挑选检索器通过检验，依赖生成结果选择候选数量和措辞则未通过。判断标准只考虑准确率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17474)

### 给工具训练环境补上隐藏的业务规则

MetaEnv: Scaling World Complexity in Tool Environment Synthesis

🌟🌟

接口文档往往没写明不同记录之间怎样相互约束。研究者让智能体推断隐藏状态和规则，再按服务特点组织多个助手，合成779个环境。三个底座在四项有状态工具测试上的平均成绩均比最强合成基线高至少11.4分。推断出的规则仍可能偏离真实服务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17495)

### 让视觉助手随任务进度整理记忆

ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents

🌟🌟

长任务中，每一步都保留旧画面会拖累后续计算。作者先示范怎样操作和归档，再用任务成功与累计词元消耗共同训练记忆决策。一项测试上，九十亿参数模型准确率达48%，高于另一种经过训练的记忆方法的42%。取舍会随计算成本的权重变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18158)

### 只在拿不准时先试写，再决定要不要调用工具

Adaptive-TIR: Mitigating Tool Overuse in Tool-Integrated Reasoning through Latent Knowledge Probing

🌟🌟🌟

检索或计算有时会把原本能答对的问题带偏。作者先用冻结模型的内部状态估计独立作答能力，仅对中间区间试写短稿。十六种设置中十三种的准确率点估计持平或更高，有害调用率平均从16.6%降到6.6%。分流器需要按模型采集独立作答结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18312)

### 智能体委托任务回来后要记住多少状态

How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?

🌟🌟

助手把任务交出去再收回，怎样分清已花掉的配额和临时限制？研究者按返回后仍能执行的操作，推导交接记录必须区分的状态数。四个接收方的例子中，后续操作从零步增加到四步，最少状态从5个增至626个。推导假定双方无法回查历史且配额独立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18401)

### 让助手同时记住声音和画面

OmniMemory: Towards Unified Omnimodal Memory for Long-Horizon Interactive Assistants

🌟🌟

转写文字会丢掉声音与画面的关联。研究者用统一的多模态表示持续更新视听记忆，让后续提问复用过去的观察。机器人和网页两组记忆测试的得分分别达到56.7%和71.5%。重复提问时的成本优势取决于同一段经历能被复用多少次。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17453)

### 初次见面，助手该问用户什么

Learning How to Ask: Closing the User Information Gap through Multi-Turn Interactions

🌟🌟

新用户没有历史记录，问得多也未必能问到关键偏好。作者用不同交流风格的模拟用户训练助手，在三类预测任务中学习追问。小规模真人试验中，图书评分预测改善，对话没有变长。真人证据集中在图书场景，其他任务仍依赖模拟。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17625)

### 画图时让模型引用数字，省去逐格抄写

RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents

🌟🌟

让模型把表格数字重新写进图表代码，既占上下文又容易抄错。研究者让模型写声明式规格，用引用指向数据，由编译器绑定真实数值。四个领域的48项任务中，数值精确保真率达97.9%。绑定能减少转写错误，选错列仍会产生误导。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18054)

### 用超图把多次任务里的经验连起来

HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

🌟🌟

孤立的经验片段很难表达多个条件共同成立时才适用的做法。研究者用超图关联经验，让固定参数的执行模型在医学、化学和法律任务中调用。与不提供记忆相比，平均准确率从29.3%升至54.0%。主要比较只用了三套生成随机种子，部分对照仅运行一次。

[阅读论文 PDF](https://arxiv.org/pdf/2612.19018)

## 大模型推理与规划

### 用户中途改口，模型怎样保留仍然有效的推理

Learning to Revise When Updates Arrive Mid-Reasoning

🌟🌟🌟

推理进行到一半时改条件，模型容易沿用旧值，也可能误改正确步骤。研究者合成中断样本，分别奖励修正失效内容和保留有效内容。训练域外的新数据集上，准确率提高4.1至8.6个百分点。测试假定更新本身应被接受。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17973)

### 长文缓存多留一点，还是分得更准

FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference

🌟🌟

不同输入需要的缓存大小相差很远。作者按提示末尾各次查询对注意位置的一致程度分配缓存，并和固定预算比较。十二种设置中十种胜出，但实际保留了提示的65%至87%，固定保留两千零四十八个词元已能逼近。英语小模型上的收益难归因于分配信号本身。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17470)

### 少排几次选项，能否减轻顺序偏差

EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations

🌟🌟🌟

同一个决策换个选项顺序就可能变样，遍历排列又太贵。作者构造二进制平衡排列，跨排列复用部分缓存，省去重新训练。在十六个模型和十八项基准的比较中，准确率超过既有方案，后者延迟为新方法的1.3至3.8倍。近似复用仍需检查残留偏差。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17597)

### 共享题干时怎样隔离选项之间的影响

Removing Position Bias in Decision Models

🌟🌟

混合模型里，遮住其他选项的注意力仍挡不住循环状态传递。作者把题干放在共享前缀树上，每条选项路径从独立状态出发，并微调决策模型。在指定软硬件上，改变选项顺序得到逐位一致的结果。顺序稳定不能保证选对答案。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17970)

### 多循环几层为何仍接不上两条事实

Depth Without Composition: Why Pretrained Looped Language Models Fail Latent Two-Hop Reasoning

🌟🌟

模型单独知道两条事实，却未必能在一次前向计算中连起来。研究者比较循环加深和普通网络的两跳问答，再干预内部表示。反复执行共享层仍未消除组合推理差距。实验针对没有写出中间答案的情形，不能据此判断显式分步推理的效果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17704)

### 稀疏注意力怎样省下筛选开销

Accelerating Learned Sparse Attention via Low-bit Indexing with Grouped Execution and Refinement

🌟

长上下文只读取少量位置，找出这些位置本身却要消耗大量计算。研究者用低精度打分并让多次查询分组处理，减少筛选阶段的重复工作。实验观察到提示预处理与后续解码均有提速。迁移时还需检查近似筛选保留了多少原有位置。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17562)

### 在一次验证前再延伸一轮草稿

PivotDraft: Redrafting Beyond the First Tree in Speculative Decoding

🌟

推测解码的候选树越宽，留给每条路径的深度就越少。作者让低精度代理共享前缀缓存，预判落点再续写一轮。五个数据集上，吞吐量比调优后的最快直接建树方案高9.28%至13.87%。评测集中在同一系列的两个模型和贪心解码。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18073)

### 扩散语言模型先并行起草，再修正相互依赖的词

DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models

🌟

并行填词时，各处单独看都合理，拼起来却可能冲突。研究者把计算分给起草和多轮修订，在修订时考虑位置间的依赖。固定九十六次前向计算的续写测试中，评审更偏爱修订稿。换成贪心数学推理，按置信度解码的方案明显更好。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18366)

## 检索增强生成与知识检索

### 统计回答中的每个数字能否单独核验

Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements

🌟🌟

引用官方统计时，一句话里可能既有原值又有推算值。研究者让模型为声明附上记录和计算关系，由程序逐条检查。两类统计来源的实验中，所定义的关系能表达自由回答里约九成依赖记录的陈述。通过核验只表示计算有据，选取的数据仍可能答非所问。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18116)

### 搜到相关材料后，还要判断它能证明什么

Relevance Is Not Admissibility: When Does Source Conditioning Help Web Fact Verification?

🌟🌟

网页与问题高度相关，仍可能只是重复了待核查的说法。研究者为每条材料补充来源类别、泄漏风险与证据角色，再与只给原文的条件比较。四项数据集上完整描述表现最强。测试没有完全隔离注册域名，面对陌生来源的表现仍不确定。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17649)

### 按执行依赖缩小知识库检索范围

DAG-KBQA: Generating and Retrieving Logical Forms for Knowledge Base Question Answering via Directed Acyclic Graph Topology

🌟

知识库问答生成逻辑表达式后，逐项匹配实体与关系很耗时。研究者把运算依赖组织成有向无环图，根据连接方向限制候选关系。在一个常用问答集上，检索时间从两小时缩至两分钟。这是检索环节的耗时，整条问答流程还要生成并执行表达式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17493)

## 多智能体与协作

### 多个助手接力出错，何时报警，回查哪一步

FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems

🌟🌟

关键失误发生时，证据可能还没出现。研究者先按不断增长的执行记录判断何时报警，再向前回查责任步骤。在两千条轨迹基准上，相比七十亿参数的对照系统，精确定位的综合得分提高7.89分。报警时点仍决定了回查能看到多少证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17924)

### 多智能体复核时，审核者看得见哪些证据

Policy Placement and Evidence Access in Multi-Agent EHR Workflows

🌟🌟

把病历阅读、操作和审核交给不同助手，可能让审核者看不到漏掉的动作。研究者在150项写入任务中改变规则位置与审核可见信息。调整复核后流水线得分从81.7升到91.3，仍低于单助手加审核的95.3。这是基准得分，不能解释成临床获益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17996)

## 大模型训练与对齐

### 由任务成败决定世界模型该预测什么

CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information

🌟🌟

预测下一步观察越详细，对行动决策就越有用吗？研究者在同一底座联合训练智能体和世界模型，用最终任务结果塑造预测内容和表达形式。四项交互测试中，预测形式随任务变化，受测小模型超过对照方法。任务得分高仍不能保证预测忠实还原环境。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18226)

### 草稿模型训练怎样减少等待

Millrace: Efficient Pipelined Training for Speculative Decoding

🌟🌟

推测解码要先训练负责起草的小模型，提前准备特征容易挤占显存。系统按后续批次的需求安排特征生成、暂存与交付。在八十亿参数模型的测试中，特征准备和草稿训练合计用时比最快基线缩短40.5%至57.6%。这段节省不能直接折算成线上生成提速。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17468)

### 让做对的题帮助模型重试错题

HARVEST: Harnessing Analogical Rescue from Verified Experience for Self-Training Language Agents

🌟🌟

自训练只保留成功记录，难题就容易一直缺席。作者从已验证的成功轨迹中寻找相似案例，引导智能体再次尝试失败的问题，再用通过验证的路径训练。在工具问答、数学和数据库等五项任务中，首次作答表现均有提升。没有可靠判题器时难以筛除错误示范。

[阅读论文 PDF](https://arxiv.org/pdf/2612.17878)

### 把经验是否有用变成训练信号

VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents

🌟🌟

智能体写下的经验看似合理，换一道题可能就失效。作者把经验学习纳入强化学习，用后续任务可检验的表现判断经验价值。扫雷、推箱子等四项测试中，方法超过多种强化学习和经验学习基线。这些环境有明确输赢条件，开放任务很难给出同样清晰的反馈。

[阅读论文 PDF](https://arxiv.org/pdf/2612.18128)
