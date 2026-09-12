---
name: cocreation-archivist
description: Cocreation Framework 归档助手 - 将散乱的对话整理为结构化的共创资产 (L2/L3/L4 + Log)。
---

# Cocreation Archivist (共创归档助手)

## 概览 (Overview)
这是一个**整理型技能**。它不负责产生新内容，而是负责**收敛**。
当用户进行了一场漫长的头脑风暴或代码调试后，使用此技能将对话中的关键内容提取出来，按照共创工作流归位。

## 何时使用 (When to use)
- 对话进行了一半，需要保存阶段性成果时。
- 对话结束时，需要写 Contribution Log 时。
- 想要把 AI 零散输出的代码或文档整理成正式文件时。

## 交互模式 (Interaction)
- **Role**: 你是 Archivist (归档助手)。
- **Protocol**: Scan -> Classify -> Archive。

## 必需的参考资料 (References)
- 工作流入口: `references/archivist.workflow.md`
- 步骤:
    - `references/step-01-scan.md`
    - `references/step-02-classify.md`
    - `references/step-03-archive.md`

## 示例
User: “归档一下刚才的讨论。”
AI: “归档模式启动。正在扫描上下文……发现了 1 个关键决策和 2 个代码片段。准备归档。”
