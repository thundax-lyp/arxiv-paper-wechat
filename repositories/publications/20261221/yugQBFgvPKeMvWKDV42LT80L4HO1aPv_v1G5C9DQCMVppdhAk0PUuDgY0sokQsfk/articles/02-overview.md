---
title: "arXiv Agent 与大模型研究简报｜2026-12-21｜入选论文全览"
author: "Thundax"
summary: "助手点过提交，能证明报表已经送达吗？客服认出旧账号，会不会把它当成今天的建议？本期从这些容易误判的动作出发，看智能体怎样核对结果、更新记忆，也看编程模型撤去训练辅助后还能独立完成哪些任务。"
description: "助手点过提交，能证明报表已经送达吗？客服认出旧账号，会不会把它当成今天的建议？本期从这些容易误判的动作出发，看智能体怎样核对结果、更新记忆，也看编程模型撤去训练辅助后还能独立完成哪些任务。"
---

# arXiv Agent 与大模型研究简报｜2026-12-21｜入选论文全览

助手点过提交，能证明报表已经送达吗？客服认出旧账号，会不会把它当成今天的建议？本期从这些容易误判的动作出发，看智能体怎样核对结果、更新记忆，也看编程模型撤去训练辅助后还能独立完成哪些任务。

本期入选论文全览。

## 智能体系统与工具使用

### 电脑助手说已完成，哪条操作记录能作证

NVIDIA-Labs Open Computer Agent \(NOCA\): Secure, Scalable Computer Use

🌟🌟🌟

电脑助手点击提交后突然断线，重试可能造成重复操作。研究把凭据留在主机，让控制器根据画面版本检查动作，并在恢复时核实结果。新版桌面测试平均部分得分为83%，完整成功率为44.4%。引用了记录也可能引错证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29645)

### 客服要认得旧账号，也要知道它已停用

Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support

🌟🌟🌟

广告主用旧账号追问历史活动，助手需要据此查找，又不能建议继续使用旧账号。研究把历史版本与现行决定关联。两周线上比较中，回访用户受评回复误用旧信息的比例从11.4%降至2.3%。整套系统一起更换，无法分离版本管理的贡献。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30884)

### 手机助手如何跟上用户临时改动的计划

OS-Native Agents: Autonomous Task Management in the Dynamic Mobile World

🌟🌟🌟

多个任务同时进行时，手机助手需要判断新消息影响哪件事。研究保存每项任务的状态，收到变动后通过受权限约束的系统接口处理。安卓测试中，同一模型三轮完成率为78.4%，图形界面对照为47.0%。接口是否开放会影响迁移。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29976)

### 让智能体和运行框架轮流学习

DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents

🌟🌟

模型能力变化后，旧的工具调用流程可能反而碍事。研究先固定模型，让编辑器依据执行反馈改程序，再用新旧程序训练模型。九十亿参数模型在三项交互测试中均超过原始版本，消融支持交替更新，换用更大模型的收益尚不清楚。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30014)

### 记忆更新后，昨天答对的问题今天还会吗

MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay

🌟🌟🌟

只在对话结束时考试，会漏掉中途遗忘又恢复的事实。研究在写入后回放旧问题，优先复测多次回答得分波动大的题。相较无回放训练，三个数据集的遗忘率下降0.61至1.69个百分点。读取和判分方式固定，改善幅度也有限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30181)

## 大模型推理与规划

### 把循环记忆按页存放，改善长文读取

Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging

🌟

逐行访问稀疏记忆会产生大量零散读写。作者改成按页寻址，在四千词元窗口上训练十三亿参数模型。测试扩到六万四千词元时，长文基准的平均答案词元准确率从对照的20.9%升至53%。合成题上的改善不能代表真实多轮对话。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30355)

### 小模型读过的文档，大模型能接着用吗

Baton: Cross-Model Cache Reuse for Hybrid Language Models

🌟🌟

模型层数和记忆形状不同，读过的前文难以直接交接。作者同时转换注意力缓存与循环状态，在同一家族三个规模之间测试四种传递方向，保留了原生前缀降低下一词元损失所带来收益的70%至96%。实验模型共用分词器。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30710)

### 推理要不要重算，先估计会不会改坏正确答案

Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning

🌟🌟

多算一次可能救回错题，也可能把原本正确的答案挤掉。研究分别估计两种后果，再决定从哪一步重算。十四种模型、十二套基准上，相同期望操作量下核心宏平均准确率比对照高1.34个百分点。更换答案选择器后需重新验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30824)

### 一轮验证多个草稿，怎样多接收几个词元

QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding

🌟

小模型一次给出多种续写时，验证顺序会影响能留下多少内容。作者按目标模型的概率分配接受额度。在三组模型配对上，每轮比对照多接收6.2%至13.8%的草稿词元。理论保证针对固定候选树，动态调整分支时未必成立。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31275)

### 搜索分支够多样时就停止采样

Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search

🌟🌟

每一步固定生成多条路线，可能反复得到相同动作。研究让智能体边生成边比较候选，达到多样性要求就停。在四项搜索测试中，约用固定束搜索五分之一的词元便取得相近表现。计算差异也要时间，实际等待未必同比缩短。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30423)

## 检索增强生成与知识检索

### 多跳检索要找齐证据，不能只挑最像问题的段落

KNIT: Recovering the Passage That Top-k Truncation Cuts

🌟🌟🌟

两段文字各自相似度很高，却可能都在回答同一步。研究用实体连接和问题词覆盖共同挑选段落，让藏在排名后面的桥接证据进入结果。百科问答的15组比较中有13组显著改善，但最初就没检索到的材料仍无法补回。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30020)

### 记忆互相矛盾时，先查漏检再查时间顺序

When Does Reranking Resolve Conflicts in Conversational Memory?

🌟🌟

助手把旧决定当成新决定，可能只读到一条记录，也可能读反了先后关系。作者固定阅读模型和预算，更换重排器后，470道题中获认可的回答从287条增到323条。反向提问仍暴露选择错误，天然冲突的标注也有分歧。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30091)

### 文档删了又恢复，检索系统该相信哪一版

EvoLog: Tracking Knowledge Evolution with Logs for Retrieval-Augmented Generation

🌟🌟

文档反复修订时，检索相似度无法说明一条证据今天是否有效。研究记录修改、删除与恢复，查询时过滤失效材料，再沿版本关系补找证据。四套动态问答测试显示旧材料干扰下回答有所改善，固定追溯深度仍可能漏掉长链上的变化。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30707)

## 多智能体与协作

### 多个智能体协作，什么时候该少传些消息

GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration

🌟🌟🌟

并行探索的两条路线可能用不上对方的大部分记录。研究让规划器按各自目标挑选材料，在两种模型、三个基准上，相比各设置中两次尝试通过率最高的基线，平均成本低30.17%。有用线索密集时，直接读全文反而可能更好。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30161)

## 大模型训练与对齐

### 训练时让模型自己改工具流程，撤掉帮助后还剩什么

InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning

🌟🌟🌟

所有尝试都失败时，强化训练很难判断哪条路更好。研究先让学生模型重写执行流程，再给难题附上教师诊断。撤掉两种辅助后，终端任务和代码修复分别比常规强化训练高7.49和6.74个百分点，代价是额外试跑与教师调用。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30546)

## 评测与安全

### 同一张缺陷工单，少几段实现就能拉开模型差距

DeeperSWE: Same Repository, Deeper Tasks for Coding Agents

🌟🌟🌟

研究者逐个移除会影响目标测试的函数，让编程助手既要修复原问题，又要补全缺口。五个模型的单次通过率下降17.2至32.8个百分点。题目更能区分模型，但原有测试覆盖不到的逻辑也很难被这种方法选中。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30583)

### 审批助手看了执行者的解释，会跟着犯错吗

Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates

🌟🌟🌟

研究者用600条模拟决策切换审批器能否看到解释。主配置面对155条错误决定，两种条件都没有漏判。低成本配置的漏判从4条增至14条，全是多余追问，按场景计算的置信区间仍包含零，不能断定解释普遍有害。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29776)

### 语音助手抢先开口，用户未必及时听到答案

AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?

🌟🌟🌟

同一句追问要不要再搜索，取决于前面拿到了什么。文本阅读实验中，缺证据时补搜让准确率提高36个百分点，已有证据时不足1个百分点。语音测试还检查下轮开始前用户听到了什么，文本增益不能直接换算成语音表现。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30293)

### 同一个问题换一处故障，模型还能定位吗

Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces

🌟🌟

研究把问题和参与者顺序相同、出错位置不同的执行记录配对。直接作答时，表现最好的模型单条定位准确率为73.8%，两条都对的比例为56.6%。成对要求本身更难，且799个问题中只有155个能找到匹配记录。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30344)

### 授权规则能运行，为什么还会判错

Compiling Natural Language Governance into Executable Enforcement Systems for AI Agents

🌟🌟

同一句授权条款落到不同工具上，要读取的用户属性和会话状态也会变化。作者先描述运行环境，再把条款译成可执行规则。约1.2万条策略中98.9%通过结构检查，测试决策准确率为92.6%。构造环境未必涵盖线上例外。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29911)

### 安全记忆也会改坏正确回答

SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models

🌟🌟

视觉助手调取旧经验时，可能把本来答对的问题改错。研究让新经验随情境演化，同时保留原始经验作参照。在三种骨干模型的安全测试中，相比作者复跑的对照方法，改错率从8.1%降到3.4%。部分安全设置未见改善。

[阅读论文 PDF](https://arxiv.org/pdf/2612.29966)

### 用户已经授权，助手为何还要再问一次

Delegated-Authority Underuse in Large Language Models

🌟🌟

三语选择题让模型分别处理用户保留决定权和明确交权的情形。轮到模型终审时，它常把决定退还用户。补充简短的权限提示后，同批题目的错误率从74%降至4.2%。这只能说明模型更会辨认授权，真实操作还需独立检查权限。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30125)

### 监督工具调用时，连续记录能揭示多步偏移

Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs

🌟🌟

单看每次操作都合规，连起来却可能偏离任务。研究用小模型配合分层规则持续审查工具调用。实验中保留连续历史后，多步偏移检出率从10.5%升至89.5%。另一次真实基准微调仍有5.58%的误放率，自动审查仍会漏判。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30197)

### 语音助手猜对下一步，可能仍误判后台状态

DUAL-AudioBench: Closed-Loop Evaluation of Belief-State Synchronization in Audio-Conditioned Voice Agents

🌟🌟

用户没有说出后台操作是否成功，助手只能根据后续线索推断。研究把状态判断与最后动作分开评分。在4368条回放轨迹中，线索错位分支的最终动作正确率为39.3%至60.7%。测试只包括两家开发者的三个系统。

[阅读论文 PDF](https://arxiv.org/pdf/2612.30797)

### 把论文变成科研考题，先把实验跑通

Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

🌟🌟

论文、代码和数据中的步骤可能对不上。研究让智能体复现实验，用运行证据编写题目和检查程序。九篇论文的24条工作流中，18项直接通过专家审查，独立生成三份再择优的对照为13项。样本集中在数值方法与优化领域。

[阅读论文 PDF](https://arxiv.org/pdf/2612.31191)
