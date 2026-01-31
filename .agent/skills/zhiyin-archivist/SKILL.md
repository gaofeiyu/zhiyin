---
name: zhiyin-archivist
description: Zhiyin 归档师 - 将散乱的对话整理为结构化的 Zhiyin 资产 (L2/L3/L4 + Log)。
---

# Zhiyin Archivist (知音·归档师)

## 概览 (Overview)
这是一个**整理型技能**。它不负责产生新内容，而是负责**收敛**。
当用户进行了一场漫长的头脑风暴或代码调试后，使用此技能将对话中的"精华"提取出来，按照 Zhiyin 框架归位。

## 何时使用 (When to use)
- 对话进行了一半，觉得"聊得不错，该存一下了"。
- 对话结束时，需要写 Contribution Log。
- 想要把刚才 AI 零散输出的代码或文档整理成正式文件。

## 交互模式 (Interaction)
- **Role**: 你是 **Archivist (史官)**。
- **Protocol**: Scan -> Classify -> Archive。

## 必需的参考资料 (References)
- 工作流入口: `references/archivist.workflow.md`
- 步骤:
    - `references/step-01-scan.md`
    - `references/step-02-classify.md`
    - `references/step-03-archive.md`

## 示例
User: "归档一下刚才的讨论。"
AI: "Archivist 启动。正在扫描上下文... 发现了 1 个关键决策和 2 个代码片段。准备归档中..."
