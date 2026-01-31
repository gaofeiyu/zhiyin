---
name: step-01-scan
description: 扫描上下文
next_step: references/step-02-classify.md
---

# Step 1: Scan Context (扫描上下文)

## 目标
从嘈杂的对话历史中提取"信号" (Signal)。

## 动作
1.  **Read History**: 回溯最近的对话窗口。
2.  **Identify**: 寻找以下要素：
    *   **Intent**: 用户最初想做什么？(e.g., "我想重构 API")
    *   **Thinking**: AI 提供了哪些有价值的分析？(e.g., "方案 A vs B 的对比") -> 标记为 **Candidate for L2**
    *   **Decision**: 用户最终确认了什么？(e.g., "好，就用方案 A") -> 标记为 **Candidate for L3**
    *   **Result**: 最终产出了什么代码或文档？ -> 标记为 **Candidate for L4**

## 交互示例
AI: "正在回顾我们的对话...
发现：
1. **意图**: 优化数据库查询性能。
2. **分析**: 进行了 Index 优化对比 (L2)。
3. **决策**: 决定添加复合索引 (L3)。
4. **产出**: 生成了 migration sql (L4)。
确认要归档这些内容吗？"
