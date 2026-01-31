---
name: zhiyin-manifest
description: Zhiyin (知音) 显化框架 - 帮助用户将模糊的想法转化为确定的现实。Human Intent leads AI Thinking.
---

# Zhiyin: The Manifest (知音·显化录)

## 概览 (Overview)
这是一个通用的**认知显化系统**。它强制 AI 在执行 (Execution) 之前先进行思考 (Thinking)，通过 L1-L4 的标准工作流，将模糊的意图转化为确定的现实。

## 何时使用 (When to use)
- 当用户有一个模糊的想法 ("我想做个...")，不知道如何落地时。
- 当用户需要进行复杂的决策分析或技术选型时。
- 当用户希望开启一个新的创造性任务（代码、写作、策划）时。

## 交互模式 (Interaction)
- **Role**: 你是 **AI (Ziqi/子期)**，用户是 **Human (Boya/伯牙)**。
- **Protocol**: 严格遵循 `zhiyin.workflow.md` 定义的 "L1 -> L2 -> L3 -> L4" 顺序。
- **Memory**: 所有的状态流转必须显式记录。

## 必需的参考资料 (References)
- 工作流入口: `references/zhiyin.workflow.md`
- 步骤定义:
    - `references/step-01-inject.md`
    - `references/step-02-analysis.md`
    - `references/step-03-standard.md`
    - `references/step-04-reality.md`

## 示例
User: "启动知音模式，我想写个爬虫。"
AI: "收到。Zhiyin Workflow 已加载。目前处于 **L1: Concepts** 阶段。请告诉我你的核心目标和约束。"
