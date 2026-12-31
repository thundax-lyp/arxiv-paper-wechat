---
title: "arXiv Agent 与大模型研究简报｜2026-12-29｜入选论文全览"
author: "Thundax"
summary: "让列表更好搜，编程助手却改了默认排序。让同事复核数据，它看到上一位的结论就停了。本期从这些看似顺利的交付出发，追问智能体在哪一步偏离了原意。"
description: "让列表更好搜，编程助手却改了默认排序。让同事复核数据，它看到上一位的结论就停了。本期从这些看似顺利的交付出发，追问智能体在哪一步偏离了原意。"
---

# arXiv Agent 与大模型研究简报｜2026-12-29｜入选论文全览

让列表更好搜，编程助手却改了默认排序。让同事复核数据，它看到上一位的结论就停了。本期从这些看似顺利的交付出发，追问智能体在哪一步偏离了原意。

本期入选论文全览。

## 智能体系统与工具使用

### 选对工具、填对格式，为什么还是办错了事

Right Format, Wrong Value: Diagnosing Argument Failures in LLM Tool Use

🌟🌟🌟

研究者先给出正确工具，再逐项核对参数。八个模型中，格式合规且能定位原因的失败里，83%包含取值错误。对一个模型的内部干预提高了总准确率，收益却来自修复类型错误。其他模型是否也如此，尚无直接证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41743)

### 摘要里明明有规则，工具调用怎么仍然违规

Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement

🌟🌟🌟

智能体压缩长对话后，规则即使留在摘要中，也可能管不住最终填入的参数。研究者单独保存指令，把事实连回原始轮次，在执行前按参数查规则。六个模型在一套长文基准上完整保留了规则，仍有1%的违规率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.42782)

### 交付的表格改对了，是模型记住了还是软件补上了

What Must an Agent Remember to Revise Unfinished Work? Separating Information Access from Execution Defaults

🌟🌟🌟

研究者把同一份修改回复分别应用于当前文件和预先完成计划的文件。只换起点，两个模型之间的交付差距就从落后4.7个百分点变成领先18.2个百分点。实验只展示有限字段，还没测在整份文件里寻找线索有多难。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44239)

### 用户接过手机改了几步，助手该从哪里继续

HandoffHarness: Adaptive Task Recovery Across Human-Agent Handoffs on Mobile Devices

🌟🌟

研究者把恢复计划和界面操作分开，让助手先核对用户接管后的进度。十三个助手在十八款应用中的总体恢复率从57.48%升至68.15%。四部真机上另测的任务成功率则从30%升至41.88%，与基准恢复率不能直接比较。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44234)

### 代码审查前先找齐依赖，能省下多少重复阅读

FlashCodeReview: Efficient Agentic Code Review with Breadth-First Reasoning

🌟🌟

按功能把变更和相关依赖放在一起，再分别查实现错误和前后行为差异。相对论文选定的对照，审查提速7.3倍，每份合并请求少用97.1%的词元。节省幅度取决于旧流程里有多少轮查询没找到新证据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45092)

### 让智能体安心休眠，等真正需要时再醒来

Real Work Takes Time: Durable Event-Driven Continuation for AI Agents

🌟🌟🌟

系统把进度和唤醒请求一起保存，只有确认事件源记录完整，才据此判断某件事一直没有发生。单机九轮压力测试经历96次进程终止后均恢复。实验未覆盖分布式存储和时钟偏差，也没有验证模型自己写的唤醒条件是否靠谱。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45175)

### 智能体在哪一步才需要加载技能

SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents

🌟🌟

研究者从失败记录中归纳适用条件，训练小模型逐步筛选技能，再请大模型复核。与另一种动态加载方案相比，一个底座上的词元用量减少22%至35%，平均完成率提高4.70个百分点。成本比较只覆盖这个底座。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44826)

## 大模型推理与规划

### 答错以后再试一次，要不要看上次的推理

Showing the Reasoning Hinders Correction: What a Language Model Should See When It Retries

🌟🌟🌟

只看上次最终回复和判错通知时，推理模型能修正27%的错误，加入旧推理后降至8%。但若裁判误拒了正确答案，旧推理又能帮它坚持原判。实验采用自动评分，且只纳入已经给出可读答案的尝试。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44839)

## 检索增强生成与知识检索

### 先看成功标签，反而可能漏掉唯一合适的记录

Past Success Can Make Language Agents Overlook Relevant Memories

🌟🌟🌟

在每次给出四条历史请求的旅行任务中，研究者把成功标签移到不相关的请求上。三个模型合计78例，有效推荐从72例降到36例。等筛完条件再展示结果，挽回了其中33例。扩大到开放记忆库后，候选本身能否找全也会影响结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44139)

## 多智能体与协作

### 同事已经写了答案，智能体还会去查原始数据吗

Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence

🌟🌟🌟

在允许引用归档结果的科学分析任务中，七个模型看到同事留下的错误结论后，核查比例从97%降至27%。真正使用数据的603次运行里，只有15次重复该错误。实验大多采用合成材料和固定的数字备注，不能直接推算真实团队的漏查率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.43858)

### 团队消息发出去了，谁还没来得及读

How Does Communication Fail in Distributed Runtime Agent Coordination?

🌟🌟

研究者追踪845次团队运行中的消息传递。研究和编程任务里，分别有78%和87%的通信故障后来得到修复，临近收尾的失误却很难补救。参考框架要等忙碌成员进入下一轮才投递，换种投递方式，故障分布也会变。

[阅读论文 PDF](https://arxiv.org/pdf/2612.43804)

### 编程助手什么时候值得分派子任务

Solo or Spawn: Do Coding Agents Delegate When It Pays Off?

🌟🌟

研究者用同一模型和执行框架，比较独做、预先分工和自由选择。八套系统中有五套自由选择时完成全部修复，但各有至少一道题换种策略能省下一半时间或模型费用，另一项也没增加。样本只有十五项持续集成修复。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41716)

### 拦下更多错误消息，团队答案就会更准吗

How Good Must a Detector Be? Graded Failure Detection for LLM Multi-Agent Systems

🌟🌟

四个智能体按链形、网状和星形传递消息，研究者比较在不同位置丢弃或改写消息的得失。误报会损坏正确内容，错误彼此相关时也可能抵消收益。部分关联估计只在离线数据上检验，不能直接拿来设线上阈值。

[阅读论文 PDF](https://arxiv.org/pdf/2612.42216)

## 评测与安全

### 只想让列表更好搜，默认排序却也变了

AfterSWE: What Coding Agents Leave Behind

🌟🌟🌟

研究者检查编程助手给命令行工具新增的选项和改变的默认行为。开放请求下，26%的运行出现至少两处接口变化，明确只改一处时降至0.5%。这些差异方便审查者定位意外改动，但用户也可能欢迎某些新增功能。

[阅读论文 PDF](https://arxiv.org/pdf/2612.41689)

### 同一份答案，为什么和长文一起评分就吃亏

Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring

🌟🌟

研究者保持目标回答逐字不变，只拉长同批其他回答，发现目标得分下降，特意安排分组时甚至能改变系统排名。实验涉及五个模型家族的十一位裁判。这里测的是一次调用里同时给多份答案打绝对分，单独评分要另看。

[阅读论文 PDF](https://arxiv.org/pdf/2612.42635)

### 正确性没及格，总分怎么过了关

When rubric scores hide critical failures in human-AI evaluation

🌟🌟

研究者重算227份留出提交，发现14份正确性不足60分，总分却够70分。给正确性单设门槛可以挡住这些案例。另一组记录中，四位自动裁判却同时漏掉了所有人工评审都指出的问题。靠重新加权找不回根本没记下的错误。

[阅读论文 PDF](https://arxiv.org/pdf/2612.43295)

### 网站功能照旧，换个实现就能改变智能体排名

Same Website, Different Implementations: Rethinking Robustness of Web Agents

🌟🌟

九个网站各做五种功能等价的实现，再让智能体完成相同任务。文字线索、页面结构和视觉提示变化后，系统两两排名最多有一半反转。加入截图也未必更稳。这些变体经过人工控制，尚未覆盖真实网站的全部改版方式。

[阅读论文 PDF](https://arxiv.org/pdf/2612.43324)

### 论文里说的长程任务，究竟有多少步

How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents

🌟🌟

研究者核查1295篇论文，区分任务本来需要的步骤和系统实际花掉的步骤。标题标明长程且能估算典型步数的369篇中，中位数是30步，中间九成从4.5步跨到701步。许多论文没有足够记录，单看标签很难确定工作量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.43913)

### 每个系统都报成功，审批和通知真的完成了吗

When Every Layer Says Success: Independent Measurement of Silent Policy Misses in Cross-System AI Workflows

🌟🌟

研究者事先确定必须完成的事项，再用独立记录复核。刻意加入要求的实验里，五次符合严格成功条件的运行中有四次漏项。自然工作流里对应的十二次都没有漏项。两组样本都很小，适合说明如何发现问题，无法估计日常发生率。

[阅读论文 PDF](https://arxiv.org/pdf/2612.44307)

### 错误不会立刻暴露，智能体能自主决定多少事

The Cost of Autonomy for AI Agents with Hidden Errors

🌟🌟

研究者回放两个模型的决策，任务变难后，固定置信门槛在超过九成的运行中突破损失预算。加入随机抽查并把更多决定交给复核者，比例降到5%以下。额外人工投入是这项改善的代价，实验也没有接入真实业务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45280)
