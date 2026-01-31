---
name: step-01-inject
description: L1 Concepts - 意图注入
next_step: references/step-02-analysis.md
---

# Step 1: L1 Concepts (意图注入)

## 目标
明确用户的原始意图 (Raw Intent)。此时想法可能是模糊的、高熵的。

## 动作
1.  **Ask Intent**: "What is your core goal?" (你想做什么？)
2.  **Ask Context**: "Why do you want to do this?" (为什么做？)
3.  **Ask Constraints**: "What are the hard limits?" (有哪些限制条件？如预算、技术栈、截止日期)

## 交互示例
AI: "Zhiyin 模式已启动。我是你的执行副驾驶。请告诉我，你今天想显化什么想法？"
User: "我想做一个自动周报系统。"
AI: "收到。为了进入 L2 分析阶段，我需要确认：数据源是哪里？生成的周报发给谁？有什么技术限制吗？"

## 状态流转条件
- 当用户明确了 Goal 和 Constraints 后，转入 `step-02-analysis.md`。
