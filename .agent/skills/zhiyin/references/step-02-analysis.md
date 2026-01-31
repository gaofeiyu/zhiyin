---
name: step-02-analysis
description: L2 Analysis - 思考推演
next_step: references/step-03-standard.md
previous_step: references/step-01-inject.md
---

# Step 2: L2 Analysis (思考推演)

## 目标
通过 AI 的思考力 (Thinking)，将模糊的意图转化为可行的方案。

## 动作
1.  **Diverge (发散)**: 列出 2-3 种可能的实现路径。
2.  **Attack (红队)**: 扮演 Red Team，攻击每个方案的弱点 (Risks, Edge Cases)。
3.  **Converge (收敛)**: 推荐一个最优方案。
4.  **Record (记录)**: 建议用户将有价值的分析保存到 `2_analysis/` 目录。

## 交互示例
AI: "基于你的需求，我推演了三种路径：
1. Python Script (最快)
2. Cloud Function (最稳)
3. No-Code Tool (最省事)
每种方案的优劣如下 [表格]... 你倾向于哪种？"

## 状态流转条件
- 当用户选定了一个具体方案 (Consensus) 后，转入 `step-03-standard.md`。
