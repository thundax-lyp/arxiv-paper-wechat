---
title: "arXiv Agent 与大模型研究简报｜2026-12-18｜入选论文全览 1/2"
author: "Thundax"
summary: "给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。"
description: "给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。"
---

# arXiv Agent 与大模型研究简报｜2026-12-18｜入选论文全览 1/2

给助手加一份操作指南，它会打开吗？删掉旧日志，为什么输入费反而上涨？本期从日常使用中的几个选择出发，看看哪些改动让助手更可靠，哪些只是把成本挪到了别处。

本期入选论文全览。

## 智能体系统与工具使用

### 给编程助手写好技能，它会主动用吗

acumen: optimizing package-specific agentic skills

🌟🌟🌟

把操作说明放进仓库后，助手仍可能根本没有打开它。根据失败轨迹反复修订说明，用验证题选版本，另测加载和完成情况。在一个科学计算包上，七款助手的平均技能加载率从初稿的45%升到85%，任务成功率从未提供技能时的54%升到93%。换一个模型负责修订，成功率只有62%。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27552)

### 删掉旧工具结果，输入账单为什么反而更高

Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents

🌟🌟🌟

改动历史前半段会让后续缓存失效。先标出不用的内容，等反复读取它的累计费用抵得上重算开销时再集中删除。在7215段会话中，回放成本与事后最优方案相差不超过6.8%，在线立即清理的输入费达到延迟清理的1.6至2.3倍。共享设备内存紧张时，早清理可能更划算。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28038)

### 长任务断线后，怎样让助手接着做

Ageval: Composable and Durable Framework for Evaluating Long-Running Agents

🌟🌟🌟

只保存对话，恢复后文件可能仍停在另一时刻。把操作日志与文件快照配对，恢复到同一进度再继续执行。九个自建任务各跑五次，请求故障概率为10%时，恢复组完成率75.6%，两种从头重跑方案分别为33.3%和37.8%。文件快照覆盖不了外部服务已经发生的变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28044)

### 撤回一份资料，哪些记忆应该留下

Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems

🌟🌟🌟

多个来源写进同一份摘要，按文档删除可能既漏删又误删。分别追踪每项事实有哪些独立依据，撤回时只去掉失效的支持。一套系统共享摘要仍含独有信息，另一套会丢掉仍有依据的事实，补充逐项来源有助于减少误删。实验预先知道支持关系，真实资料还需正确提取。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28144)

### 旧经验和当前任务相关，就该插手吗

VERGE-Mem: Counterfactual Policy Learning for Action-Conditioned Memory Intervention

🌟🌟

一条确实有效的旧经验，也可能打断本来正确的动作。用失败记录提出检查点，小型控制器决定是否只读核查、是否改动原方案。在模拟家务、购物、科学实验和搜索问答中，平均表现提高4.6个百分点，推理词元平均减少37%。候选修复要能重放验证，偶发故障很难提供同等证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27839)

### 工具调用能合并到哪一步

ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents

🌟🌟🌟

每执行几行就停下来询问模型很贵，提前决定后续动作又可能用错证据。把能预先写清处理逻辑的操作合并，必须看过结果才能判断时再暂停。相对普通逐步执行减少27%至78%的步骤，多数设置下单题成本最多减半。部分设置有准确率损失，不能单凭步骤数选择策略。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28010)

### 新承诺已经写入，助手为何还在引用旧约定

Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations

🌟🌟

旧承诺即使被撤回，原句仍可能与查询高度相似。用成对对话逐步检查修订有没有被识别、写入和用于回答。一组快照实验中，37段每处更新都有标记的对话仅2段答对。限定规则下显式维护当前值能解决问题，不能据此推断开放对话的错误率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28115)

### 技能文件变短，为什么账单不一定下降

SkillZip Pro Max: Bridging the Last Gap from Skill Compression to Real Billing Cost Savings for Self-Evolving Agents

🌟🌟

改写常用开头会让多条请求失去缓存优惠。按完整请求核算构建、读取和重新处理费用，把私有分支共用的说明放在前面。缓存读取按原价一成计费时，回放平均比只看词元数省23%，在线输入量减少6.2%至23.5%。在线输入降幅不能直接当作账单降幅。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28833)

### 编程技能怎样跟着仓库演进，又不污染其他项目

History-Aware and Scope-Constrained Skill Evolution for Coding Agents

🌟🌟🌟

某个项目有效的修补经验，放进通用说明后可能误导别的仓库。记录技能历次改动与派生关系，按仓库范围限制检索和改写。对不同基线，四款模型的平均解决率相对提高6.90%至14.04%。仓库边界未必等同于知识适用边界，跨项目共享仍要判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28888)

### 让编程助手从搜索结果直接跳到定义

SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents

🌟🌟🌟

按行读文件经常截断函数，助手不得不来回搜索。在终端输出里附上符号标识，复用语言服务器查完整定义和引用。维持任务表现时，两组接口成本分别下降10.1%至21.3%和19.8%至29.6%。依赖可用的符号索引，动态生成的引用未必都找得到。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29124)

### 智能体进步了，还是改进它的办法进步了

Recurva: Explicit Recursive Self-Improvement via Nested Loops

🌟🌟

同一批反馈既用于修改又用于验收，很难判断是否过拟合。外层每次修改改进算法后重跑内层，隔离可见反馈与封存测试。能得到明确在线判定且有提升空间时表现改善，另一项缺少即时反馈的任务没有显著收益。可见成绩的细小差异可能落在测量噪声内。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29132)

### 长任务中让模型自己决定何时翻回原文

Penro Loop: The Endless Ascent Inside a Finite Context Window

🌟

一直保留全文会挤占窗口，一次压成摘要又可能丢失细节。模型按任务和开销维护多层摘要目录，需要时再调回原记录。一组补充实验中，调高整理阈值后三次运行平均答对题数从55.7增至58.3，成本下降24%。默认阈值反而落后，主要配置缺少重复运行。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27532)

### 先看数据和指标，再选分析技能

PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents

🌟🌟

同样是预测任务，数据结构和评分方式会改变方案。先提取任务特征，再从4421项整理过的技能中检索适用方法。相同预算下，获得奖牌的任务比例为52.94%，对照中最好为35.29%。知识库围绕一种编程生态建设，换工具链需要重建部分分类与说明。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27692)

### 让搜索助手给自己出下一轮难题

Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

🌟🌟

固定题库会随搜索能力提升逐渐失去挑战。根据上一轮搜索结果重组证据和问题，先扩大题量，再加强核验。在一项复杂网页查找测试中，单体得分85.6%，多体配置达到89.1%。增加协作也改变推理预算，两者差距不能全部归给出题方法。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28290)

### 长期记忆管理能否少写几套场景提示

MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management

🌟

每换一类资料就重写存储与检索流程，维护负担很重。训练路由器根据当前实例在共享流程中选择记忆操作。十类来源中七类领先，宏平均分为0.450，比复现的最强系统高17.5个百分点。样本少且动作空间预先限定，新增资料类型仍要检查覆盖。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29028)

### 深度搜索助手需要多少条示范轨迹

daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently

🌟🌟

长搜索记录可能只是重复查询，把它们全拿来训练会浪费样本。合成多步问题，再用单轮最长推理长度筛除疑似循环的示范。超过两千条轨迹后继续增加样本没有稳定收益，大模型在六项研究任务上的宏平均为62.8%。长度只间接反映重复行为，也可能误删真正困难的推理。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29038)

### 一条记忆值不值得取，先看过去有没有帮上忙

From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents

🌟

和问题相似的旧记录未必能改变最终决策。从执行日志估计某条提示对结果的边际贡献，同时检查历史证据是否足够。随着同类轨迹积累，按贡献选择的实际效用逐步提高。若日志只记录采取的动作，最后一步很难区分看过提示和真正受益。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29081)

### 首尾版本都通过，中间有没有丢过能力

Executable contracts and version selection govern capability retention in artificial intelligence agents

🌟

两次验收结果相同，可能掩盖中途一度无法完成任务的版本。把程序适用条件写成可执行约束，每次交接都检查是否允许选用或回退。3770个首尾通过的任务中，中途丢失能力的情况从419例减少到7例。改变运行提示之间的关联后，调度收益反转，版本治理不能替代物理建模。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29296)

## 大模型推理与规划

### 逐字照抄也会被分词方式拦住

Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding

🌟🌟

同一段原文放在不同位置，模型可能把它切成不同的小块。按字节建立可复制片段索引，允许同一原文有多种合法切法。依据原文生成的测试分数提高12.2分，但只标出引用范围就能取得全部增益。强制约束保证字面一致，无法单靠它证明引用支持观点。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28536)

### 给不同输入分配不同的压缩额度

DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression

🌟🌟

统一压缩比例往往受最难压缩的少数输入牵制。先预测不同保留长度的风险和代价，再为每条输入选择预算。同样把有害变化率限制在10%时，任务模型平均节省的词元从3.61%增至12.14%。选择目标尚未计入压缩器实际运行费用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28907)

### 推理还没结束，怎样利用多次试答纠偏

Inference Scaling

🌟

等整段回答写完才评分，早期走错的路线已经耗掉预算。冻结权重，从中间位置向后试答，用多个结果比较哪段开头更值得继续。仅用模型内部信号时，竞赛数学准确率最大提升18.3个百分点。额外试答也要花算力，单看最终答案长度会低估代价。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27736)

### 混合模型怎样记住开头指定的回答语言

How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory

🌟

长文末尾还记得事实，不代表能保留最初的输出要求。分别替换注意力缓存和循环状态，观察不同记忆通道怎样影响回答。只用末尾5%的提示重建循环状态，部分模型忘了指定语言，另一些仍能保持。清零本身会扰乱行为，解释干预结果需要真实上下文对照。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28608)

## 检索增强生成与知识检索

### 图里没写出的例外，检索系统怎样找回来

CWAGraph: Retrieving What Was Never Explicitly Identified in Graph-Based RAG

🌟🌟

手册常用“除某项外全部适用”来界定范围，逐条列关系容易漏掉其余对象。把局部完整规则单独建图，查询时与普通关系证据合并。在两个领域的493道题上，表现优于按文本块或普通图结构查找的基线。只处理单句明确界定范围的情形，多条规定联合生效仍难处理。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27273)

### 对话检索只剩很短的窗口，该留哪些原话

Selecting Conversational History for Retrieval under Tight Context Budgets with ROCC

🌟

追问需要早先的线索，单留最近几轮常常截错位置。用标注片段训练小模型，按当前问题挑选原话，再比较直接检索与改写。一套测试在64个词元下挽回最近截断所损失的七成以上平均倒数排名。另一套数据直接检索更强，改写并非必经步骤。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28417)

## 多智能体与协作

### 多加几个智能体，究竟买到了什么

What Do Additional Agents Buy? A Controlled Comparison of Single- \& Multi-Agent Systems

🌟🌟🌟

团队方案往往同时增加预算、改变流程并隔离上下文。让单体复用团队的工作步骤，并在相同调用额度下比较。四种底座中，在较新的两款模型上，优化后的单体追平或超过团队，文档并查却能缩短最慢一批请求的等待。较弱模型仍可能受益于重新开辟上下文。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28759)

### 多个助手一起做实验，怎样避免重复试同一条路

Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE

🌟🌟

只奖励最后提交的人会削弱共享中间发现的动力。让系统根据进展调整提案、分享和分配贡献的规则，保持工作者角色不变。调整协作规则后，方案多样性和排名改善，撤去这层规则时增加成员反而拖累表现。与外部已发表系统的配置没有完全对齐，应优先看内部对照。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28492)

### 智能体传递了内部状态，对方读懂了吗

Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs

🌟🌟

信息完整传到下一个模型，不保证它能利用这些数值。打乱或移除通信内容，并检查接收端能否解码、是否关注。在七项任务中，免训练通道被打乱后准确率几乎不变，训练过的通道才在部分条件下有帮助。接收者还需要确实缺少对方掌握的信息。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28783)

## 大模型训练与对齐

### 三条测试能给代码模型几种不同的反馈

Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback

🌟🌟🌟

测试条数相同，能分辨的程序错误可能完全不同。让同一批候选程序跑过所有测试，按通过与失败的组合分组。在1907个留出任务上，三条测试从同组改为跨三组抽取，首次通过率从9.5%升到11.0%，二十次内通过率仅变动0.4个百分点。证据来自生成的测试集，真实仓库和更多测试条数仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29096)

### 数学题全答错时，怎样继续训练

Forging Obstacles into Reasoning via Guided Exploration

🌟🌟

一组解答全错时，按组内相对成绩分配奖励难以区分优劣。让同一模型从失败推导里找出卡点，改成中间问题再重试原题。七套数学评测中，相比官方后训练版本，首次答对和三十二次内答对分别提高5.05和12.18个百分点。依赖失败过程已包含可利用的数学进展。

[阅读论文 PDF](https://arxiv.org/pdf/2612.27975)

### 多位教师能否从中间层一起教学生

A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth

🌟

只模仿最后答案会错过专家模型形成判断的过程。按学生需要融合各层预测，训练时动态选择误差较大的层。在两个模型家族的实验中，动态选层优于每层都教的方案，训练计算量还少39.7%。教师共享基础模型，异构网络之间如何对齐仍需另测。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28238)

### 让助手预测环境，为什么动作反而学差了

When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents

🌟🌟

环境反馈比动作长得多，把所有词元混着平均会稀释动作训练。分别计算动作和观测的平均损失，再检查反馈是否对应真实执行的动作。科学模拟中混合平均使成功率降低14.05个百分点，陌生数据库中对应反馈比错配高4.48个百分点。另三组比较没有显著差异，不能把结论推广到所有环境。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28456)

### 程序还没写完，能否提前判断哪里要改

Generative Verification of Evolving Code States for Early Feedback and RL Rewards

🌟🌟

尚未成形的代码很难靠完整测试持续提供反馈。从执行结果学习成败，从后来成功的补丁学习定位，用不同训练信号预测两项结论。在一组竞赛题的残留错误上，九十亿参数模型判断一次达到追加八条测试的效果。比较针对特定错误集，实际交付仍需运行项目测试。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29253)

### 一条指令没满足，责任落在哪几个字上

Do LLMs Know Where Constraints Bite? Towards Fine-Grained Reward Signals for Instruction Following

🌟🌟

把多条约束合成一个奖励，模型难知道哪里违反了要求。移除单条约束观察生成概率变化，找出相关位置，全部尝试失败时再用最小改写示范。在八项指令测试中，按约束定位训练信号改善了多项要求的执行。模型尚不会完成的约束很难靠概率差定位，仍依赖示范质量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28233)

### 多位专家的权重何时合并更合算

Merge Once, Then Distill: Rethinking When to Use Expert Weights in Multi-Teacher On-Policy Distillation

🌟

学生已经超过某位教师时，持续模仿可能拖累原有长处。先合并专家权重初始化学生，再用合并结果指导后续蒸馏。同一起点下，平均能力恢复率比常规多教师蒸馏提高6.38和4.30个百分点。恢复率以专家表现为参照，超过百分之百不代表所有题都答对。

[阅读论文 PDF](https://arxiv.org/pdf/2612.28478)
