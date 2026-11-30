---
title: "arXiv Agent 与大模型研究简报｜2026-11-30｜入选论文全览"
author: "Thundax"
summary: "本期关注智能体协作的三个具体问题：谁能改动生产状态，谁的证据会被同伴采纳，以及跨角色交接时怎样让报告里的数字可追溯。"
description: "本期关注智能体协作的三个具体问题：谁能改动生产状态，谁的证据会被同伴采纳，以及跨角色交接时怎样让报告里的数字可追溯。"
---

# arXiv Agent 与大模型研究简报｜2026-11-30｜入选论文全览

本期关注智能体协作的三个具体问题：谁能改动生产状态，谁的证据会被同伴采纳，以及跨角色交接时怎样让报告里的数字可追溯。

本期入选论文全览。

## 智能体系统与工具使用

### 让智能体排查超算故障，由确定性流程执行恢复

Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers

🌟🌟🌟

跨中心运行材料模拟时，提交、取消和迁移作业都可能留下难以核对的状态。研究让智能体通过只读工具诊断并拟定修复，由经过审查的规则执行恢复。部署逻辑处理了观测到的1677个远程错误中的731个，15次迁移未出现重复运行。证据来自两个中心的部署记录，尚无同条件对照。

[阅读论文 PDF](https://arxiv.org/pdf/2611.34958)

## 多智能体与协作

### 多智能体讨论会放大谁的判断

Collective Intelligence or Collective Error? Social-Epistemic Dynamics in Diverse Multi-Agent Societies

🌟🌟🌟

不同模型组成的团队未必更准确。研究改变成员地位与独立解题能力的对应关系，并固定证据内容、只改来源地位。影响力偏向能力强的成员时，讨论有助于纠错，反向分配则会放大错误。要求先检查证据能缓解偏差，但实验主要是受控问答和仿真。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35547)

### 让建模、编码和写作围绕可追溯产物接力

ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling

🌟🌟🌟

完整数学建模报告要把假设、计算、图表和结论接在一起。系统按产物依赖异步派工，用结构化记录把结果交给写作角色。在46道竞赛题的报告基准上，最高得分75.51，比最强比较项高18.25分。成绩来自报告评判流程，不能直接推断实际应用成效。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35569)

### 共享空间里的自发交流，何时能改善解题

Frontier LLM Agents Voluntarily Communicate \(Similar to Human Social Learning\)

🌟🌟

五个同模型实例各自查询未知函数，研究者改变查询预算、任务重叠程度和留言板可用性。完全重叠且每个函数可查询八次时，收益最大模型的均分由0.629升至0.943，多数模型获益较小。共享文件实验预先放入一条请求，空目录条件未观察到交流。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35556)

## 评测与安全

### 跨组织智能体如何共同验证交互规则

Guardrails Between Agents: Enforcing Rules in a Simulated Society of AI Agents

🌟🌟

模拟研究把规则放在动作生效前，并让各组织独立验证签名记录。在五次由不诚实中央主机裁决的运行中，出现71次模拟违规和55次误罚，相应的独立验证条件下两项均为零。实验只用一种模型，且未评估协议本身遭攻击或允许消息造成的语义伤害。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35642)

## 应用与基准

### 诊断智能体分头查证，再用独立角色补查

STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration

🌟

研究让三个角色分别查看病史、检验和影像，再由独立角色跨范围探索。在500例回顾性电子病历上，每个角色最多交互六步时，综合前五候选命中率为43.6%，四个无约束角色为38.3%。考官只提供住院首日已有资料，结果衡量的是历史病例评测表现。

[阅读论文 PDF](https://arxiv.org/pdf/2611.35332)
