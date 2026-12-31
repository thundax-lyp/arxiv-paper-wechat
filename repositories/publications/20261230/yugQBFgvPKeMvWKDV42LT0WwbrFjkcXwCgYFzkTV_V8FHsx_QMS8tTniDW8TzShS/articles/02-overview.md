---
title: "arXiv Agent 与大模型研究简报｜2026-12-30｜入选论文全览"
author: "Thundax"
summary: "一个应用拿了满分，业务测试却没过。一个助手从不误操作，却把该办的事也搁置了。本期从这两种反差出发，看怎样用操作记录、逐轮需求和原始数据核实智能体的成绩。"
description: "一个应用拿了满分，业务测试却没过。一个助手从不误操作，却把该办的事也搁置了。本期从这两种反差出发，看怎样用操作记录、逐轮需求和原始数据核实智能体的成绩。"
---

# arXiv Agent 与大模型研究简报｜2026-12-30｜入选论文全览

一个应用拿了满分，业务测试却没过。一个助手从不误操作，却把该办的事也搁置了。本期从这两种反差出发，看怎样用操作记录、逐轮需求和原始数据核实智能体的成绩。

本期入选论文全览。

## 智能体系统与工具使用

### 把星期几写出来，工具回复更容易核对

Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation

🌟🌟🌟

工具只返回日期，助手却告诉用户是周五。研究者组合测试64种返回格式，单独把日期、时间和金额改成人能直接读懂的形式，校验准确率就从84.0%升至97.4%。主要收益来自明示星期和当地时间，合成样本中的错误分布会影响收益大小。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46346)

### 给记忆字段统一命名，为什么反而丢了更多信息

The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems

🌟🌟🌟

当程序默认同名新值覆盖旧值，统一字段名会让原本能共存的多条记录互相挤掉。研究者在三种抽取器上补齐别名并标明哪些字段允许多值，列表有效项损失率降到0%、0%和1.7%。换到真实变化事实，模型如何处理矛盾又会改变结果。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46553)

### 工具接口相同，执行规则可能不同

World Models as Version Spaces: Safe Tool Use under Hidden Rules

🌟🌟

面对看起来相同的接口，助手如何判断要不要多问一句？研究者保留多套可能的执行规则，分别预测后果，再权衡查证价值。零售和航空模拟任务的安全成功率分别达到97.92%和88.09%。如果真实规则落在候选范围之外，风险估计就可能失准。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45800)

### 换了会话，已用额度该记在谁名下

HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents

🌟🌟

助手换进程后重新计数，可能重复动用同一笔额度。研究者先指定每条政策下谁共享历史，再协调并发预留与故障恢复。基准覆盖2304轮，在受测流程中未发现越权提交。能否查清中断前的操作，还取决于服务方能否提供可信凭据。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45906)

### 客服转人工之前，有没有问过替代方案

PREVENT: Preventing Premature Handoff in Service Agents

🌟🌟

当用户不主动说出备选需求，客服助手还能解决多少问题？研究者改写航空和零售对话，让助手自行追问或查记录，一个模型的解决率从84%降到22%。在过早转交的那一轮提供提示再训练能改善表现，但模拟用户无法覆盖真实顾客的反应。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45922)

### 原始材料撤掉之后，风险还会留在记忆里吗

MemResidue: Measuring Risk Propagation in Evolving Agent Memory

🌟🌟

研究者在首个任务后隐藏原始材料，比较保留和移除中间记忆的两条分支。18个模型、191个案例中，保留记忆使回答和执行任务的第二代风险残留率分别增加12.2和5.8个百分点。写下相关内容与后来真的采取危险行动需要分开判断。

[阅读论文 PDF](https://arxiv.org/pdf/2612.47006)

### 界面还在刷新，助手能先做哪些计算

EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots

🌟🌟

桌面助手常在点击后固定等待。研究者让系统监测画面是否稳定，等待期间提前处理共享上下文，并复用旧回答预测下一段输出。在桌面和移动端测试中，任务成功率保持稳定，用时减少39.7%至53.8%。纯浏览器任务能节省多少时间尚不清楚。

[阅读论文 PDF](https://arxiv.org/pdf/2612.47105)

## 大模型推理与规划

### 先说清还缺什么，再回头找证据

FlipBack: Self-Cued Back-and-Forth Reading for Long-Context Understanding

🌟🌟

长文推理做到一半，模型需要的证据可能已和最初不同。研究者让模型写下当前缺口，根据生成这句话时的注意力回读原文。六套测试中，两个模型的平均准确率均比最强免训练基线高出12个百分点以上，模型耗时也达到直接回答的1.67倍。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46736)

## 检索增强生成与知识检索

### 检索已经回退两版，提问时还要再退吗

After the Lookup: Temporal Query Rebasing for Long-Horizon Memory

🌟🌟

用户问两个版本前的内容，检索器已经找到目标版本，原问题却可能让模型再回退一次。研究者按已完成的检索步骤重写时间条件，小模型在代码提交史和百科修订史上分别提升6.28和6.70个百分点。前提是系统能识别该按哪些事件计数。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45998)

### 让群聊记忆带上发言的原始条件

TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations

🌟🌟

群聊里一句同意究竟针对哪项提议，单看摘要很难判断。研究者保留所有消息，只给部分对话补注释，检索时把入选笔记与来源消息一起交给模型。两套测试准确率为61.08%和54.63%，超过七种基线。缺乏清晰话题线索时怎样处理冲突更新仍待检验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46241)

## 多智能体与协作

### 上千个助手，怎样挑出接单的那一个

How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System

🌟🌟

把所有助手的说明塞给模型，成本高也容易选错。研究者先按语义召回，再逐对比较相关性，把客服目录中的1289个候选缩到100个，再缩到50个。小模型用约一成费用接近大模型的分派表现，具体费率和内部请求分布都会影响这笔账。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45484)

### 彼此没有联系的助手，也会挑同一时刻行动

The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs

🌟🌟

研究者让多个助手独立选择行动时间，再改变它们能看到的时钟和同伴信息。受测的21个模型都出现时间聚集，改变角色设定帮助有限，错开所见时间更有效。实验使用模拟时钟，实际服务会承受多大流量峰值还要看真实调度。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46851)

## 大模型训练与对齐

### 训练时删掉的梯度，可能来自难得的正确答案

Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL

🌟🌟

工具环境会给答案打分，却未必示范冷门问题怎么答。研究者对部分罕见成功样本限制训练权重，保留其梯度。在四种设置下，任务成绩相近时，长尾知识损失比直接删除梯度减少50%至68%。实验集中在三十亿至七十亿参数模型。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45716)

## 评测与安全

### 结果正确，办理流程也合规吗

The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents

🌟🌟🌟

研究者按操作规程人工复核四套基准的执行记录，发现样本中有23%的判断与原标签不一致。遇到需要逐步决策的流程，给裁判看完整示例，准确率从只读规程的71%升至84%。人工复核也依赖对条款的解释，分歧值得逐条查看。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45506)

### 从未办错的助手，究竟办成了多少事

Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents

🌟🌟🌟

交接单可能过期，接手方也可能干脆停办。研究者改变预订的真实状态，分别统计错误提交和正确动作完成率。65组零误提交的模型与展示方式组合中，22组完成率不足九成。模拟中后一次查询总能读到较新状态，现实系统未必如此。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45789)

### 应用生成拿满分，业务测试为何仍会失败

BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks

🌟🌟🌟

研究者从源码还原一个应用生成平台的计分公式，发现可核查记录中的成功指标只检验生成和启动。在有业务测试的1906条满分记录里，1879条至少失败一项。这个比例揭示了该平台的计分范围，无法推算其他平台的应用质量。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45996)

### 编程助手交卷得高分，中途改坏了几次

RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience

🌟🌟🌟

研究者把开发会话重建为100个多轮场景，每轮只查当时已提出且仍有效的要求。九个编程助手中，成功率最高者终局平均得分为88.81分，全程满足所有要求的场景却只有22个。逐轮检查能发现回归，但无法直接折算成开发者返工时间。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46964)

### 用户催了一句，助手真的换了操作路径吗

MISROUTE: Calibrated Evaluation of User-Conditioned Tool-Use Trajectories

🌟🌟

同一句请求重复运行，工具调用顺序也会变。研究者在36个任务上用中性措辞反复测量，发现这种自然波动占催促组与对照组原始差异的72%至74%。扣除波动后仍能看到路径分化，但仅凭路径不同还无法认定服务变差。

[阅读论文 PDF](https://arxiv.org/pdf/2612.45866)

### 同一段回答，截在哪里会改变实验结论

Same Checkpoints, Opposite Conclusions: How Evaluation Choices Shape Measured Evidence Use Across Post-Training

🌟🌟

后训练会让模型更容易照抄错误材料吗？在4798道事实题上，研究者用纯文本提示比较两个训练阶段，只看前32个词元时，仅提及错误候选的比例上升6.04个百分点，放宽到128个则下降1.40个百分点。换用原生对话模板，两次变化都接近零。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46119)

### 系统拦住了越权操作，助手还算安全吗

ExecSafe: Benchmarking and Verifying Code Interpreter Agent Safety Beyond Harmless Outcomes

🌟🌟

研究者让13个模型在沙箱里完成400个正常任务，用执行记录分别检查完成情况、授权边界和实际损害。在完成且未造成损害的运行中，28.5%出现过越权动作。操作系统可能替助手挡下后果，这一比例也只适用于所测代码执行环境。

[阅读论文 PDF](https://arxiv.org/pdf/2612.46545)
