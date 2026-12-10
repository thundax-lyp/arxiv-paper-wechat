---
title: "arXiv Agent 与大模型研究简报｜2026-12-08｜入选论文全览"
author: "Thundax"
summary: "本期从智能体的执行过程入手。我们关注工具失败怎样留下可查的证据，服务能力怎样通过委托交给客户端，以及经验库为何需要定期修订。另有两组成本对照，分别测量多轮工具训练能否复用既有轨迹，以及优化编码技能前为何要先测无技能基线。"
description: "本期从智能体的执行过程入手。我们关注工具失败怎样留下可查的证据，服务能力怎样通过委托交给客户端，以及经验库为何需要定期修订。另有两组成本对照，分别测量多轮工具训练能否复用既有轨迹，以及优化编码技能前为何要先测无技能基线。"
---

# arXiv Agent 与大模型研究简报｜2026-12-08｜入选论文全览

本期从智能体的执行过程入手。我们关注工具失败怎样留下可查的证据，服务能力怎样通过委托交给客户端，以及经验库为何需要定期修订。另有两组成本对照，分别测量多轮工具训练能否复用既有轨迹，以及优化编码技能前为何要先测无技能基线。

本期入选论文全览。

## 智能体系统与工具使用

### 统一维护智能体工具、技能与记忆的生命周期

When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents

🌟🌟🌟

将工具、技能和记忆不断追加到经验库，会积累重复和误导。研究让执行者调用资产，评审者追踪贡献，管理者按使用记录修补、合并或淘汰。在应用操作基准上，管理后的资产池约为只增不减方案的五分之一，完成效果更好。效果依赖评审与检索质量，继续演化的收益也会递减。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08291)

### 把单次请求变成可以检查和局部重试的程序

Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs

🌟🌟🌟

模型把有明确约束的一次请求写成短程序，让代码执行确定步骤，并在需要语义判断时调用模型。程序自带检查项，失败时可以重做局部。在七项指令跟随基准上，两种规模的模型均有提升。检查项也由模型生成，隐含要求或缺少可靠验证依据时，程序通过仍不能保证回答满足用户意图。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08326)

### 服务商何时该把多个工具封装成一个委托入口

Agent-as-a-Tool for Service Providers: Capability Transfer and Token Savings at Scale

🌟🌟🌟

服务商可以向客户端逐个开放工具，也可以将它们放在一个代办智能体后面。文档任务的受控实验显示，后者可将服务端强模型的执行能力交给较弱客户端。工具目录较大时还可节省客户端输入，目录较小时却会增加开销。实验任务必须能一次交代清楚，也无需穿插调用其他服务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08227)

### 深度研究代理会反复读取和写出同一段内容

Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference

🌟🌟

深度研究智能体会在检索、整理和写稿之间重复传递已有段落。研究预测每次调用的复制程度，据此选择哪些已有词元需要重算，以及用哪个小模型起草。实测比对应场景的最强既有方案节省百分之十七至二十三点八的时间，收益受研究流程和硬件影响。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09298)

### 按部署任务清理很少使用的编码工具

Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents

🌟🌟

编码智能体通常会收到很多在当前工作负载里用不到的工具描述。研究按任务和历史调用删减工具，并保留必要依赖。五十项终端任务的记录费用下降百分之二十四点二，两种配置的完成率同为百分之七十八；换到较新的代码库任务后，成本差异仍有较大不确定性。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08852)

## 检索增强生成与知识检索

### 研究简报的引文受模型找到及读到的文本影响

Large language models cite what they can find and read

🌟🌟

政策简报的引文偏差可能发生在检索，也可能发生在阅读后选材。研究统一候选、标题与网页摘要，只拿走其中一份来源的长摘录，该来源被选中的概率下降近二十到约四十个百分点。实验固定候选和选取数量，能说明可读性会影响选择，尚不能据此推断报告事实错误有多少。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08965)

### 搜索过程可能改变原本要查证的命题

Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems

🌟🌟

事实核查时，检索和重写可能悄悄丢掉原命题的时间、数量或比较范围。研究先约束多个分解器达成一致并冻结核查对象，再让智能体灵活取证。对照中冻结使准确率提高一点六到三点二个百分点。若初始拆解就理解错了，冻结只会将错误保留下来。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09804)

### 个人助理需要在多年记录中拼出多条证据

Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool

🌟🌟

个人助理可能要把照片、邮件和录音中的线索合在一起。研究让智能体用经过优化的检索器找到单条证据，再按问题重组事件。在难组的三十一个多证据问题上，强模型的评审得分从三十二点八升到四十九点八。样本小且评分来自模型，无法替代真实用户效果验证。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09750)

## 大模型训练与对齐

### 复用教师轨迹为每个词元提供训练信号

Off-Policy Hindsight Distillation

🌟🌟🌟

多轮工具任务只给最终结果打分，模型很难知道中间哪些词元值得强化。研究让训练中的教师先走一段，再用较新检查点给旧轨迹逐词元反馈，学生只需回放。八十亿参数模型的多领域准确率提高三点二个百分点，耗时为基础训练的一点一五倍。证据仍集中在可自动核验的任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08251)

### 从同一任务的配对执行中学习给不同模型编写技能

B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating

🌟🌟

同一技能对不同执行模型可能产生相反效果。研究先教生成器根据任务和轨迹写技能，再用有无候选技能的配对执行结果调整训练目标。室内交互和购物等任务上，生成的技能改善了多个评估模型。方法依赖可比较的重复试验，不能据此断言技能能迁移到任意任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09352)

## 评测与安全

### 用执行轨迹发现最终结果掩盖的工具故障

TraceGate: Cross-Runtime Trace Normalization and Layered Quality Gates for Local Agents

🌟🌟🌟

智能体显示任务完成时，工具可能已经失败。研究将本地事件统一成带来源的轨迹，检查调用与返回能否正确配对。在由一台工作站的轨迹衍生的故障中，图结构检查召回率达百分之九十三点七，明显高于单看终态。若工具正常返回了错误内容，仍需从外部核实。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08011)

### 先用无技能基线检验技能优化值不值得做

Do Agents Need Optimized Skills? Simple Rewriting Beats Agentic Optimizers for Coding Agents

🌟🌟🌟

研究从空白或含错误规则的技能起步，比较无技能、一次改写和反复搜索优化。四个任务的实验中，无技能在留出样例上通过百分之九十七，两种改写通过百分之九十三和八十三，三种搜索均为百分之五十三。强模型和少量任务令无技能基线已近饱和，结果主要适用于类似设置。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08318)

### 把跨应用办公的副作用和时间预算纳入评测

DeepWork: A Four-Tier Live-Browser Enterprise Benchmark and Forkable RL Gym

🌟🌟

真实办公常要在多个应用里完成联动操作，还要保护无关数据。这个基准用隔离浏览器、可分叉状态和确定性验收复现这些难点。十三个模型在最高难度的三十九次运行全部失败。最高推理档的单次采样成本高，结果也会受界面摩擦与生成预算影响，需要结合轨迹判断失败来源。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08483)

### 小模型收到工具错误后会重试、机械重复还是放弃

Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails

🌟🌟

工具失败后，直接保留完整记录未必能让小模型改正。研究固定任务并改动反馈呈现，发现不该原样重试的错误重复率随模型从零到百分之七十，而值得重试的短暂故障只有百分之二十二点四得到重试。删除失败历史虽平均减少循环，却会使部分模型更常重复。

[阅读论文 PDF](https://arxiv.org/pdf/2612.08648)

### 缩短训练用推理轨迹未必优于直接提示简洁作答

Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models

🌟🌟

为了减少小模型推理开销，可以用压缩过的推理过程做微调。三个小模型的实验发现，这比用原始轨迹训练更省词元，却没有达到替换简洁提示基线的预定条件。人工复核还发现规则评分器会不成比例地拒绝基线的正确答案。结论来自一种改写方式，长度与表达变化尚未分离。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09347)

### 编码代理是否真的查明了环境的隐藏机制

Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth

🌟🌟

完成任务可以靠试错拿分，理解机制则要求预测新情形。研究在六个仅公开部分规则的环境中，要求编码智能体同时提交解法和机制预测器。最强智能体在一小时内识别出四个环境几乎全部隐藏机制，禁止交互则理解分普遍较低。环境仍是确定性的合成任务。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09581)

### 把构建和演化科研代理运行框架本身变成测量对象

HER-Bench: Can Agents Build and Evolve a Research Agent Harness?

🌟🌟

科研智能体的执行框架也可以作为独立评测对象。研究让构建者按规格写框架，在开发任务上迭代，并用来自不同论文的留出任务复测。七个构建者自选版本均提高留出表现，四分制均值由零点五四升至二点零八。部分评分依赖模型评审，任务范围也限于重建的论文实验。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09903)

### 同一个模型换运行框架后安全行为可能明显变化

More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety

🌟🌟

只换智能体的运行框架，同一模型就可能表现出不同的安全行为。研究在五类评测中比较开源框架和厂商入口，发现所有模型和设置里均有相差至少十个百分点的实例。提示与工具的影响方向随任务和模型改变，部署评估应使用实际组合并说明所测的行为。

[阅读论文 PDF](https://arxiv.org/pdf/2612.09954)
