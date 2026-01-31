---
name: step-02-classify
description: 分类与起草
next_step: references/step-03-archive.md
previous_step: references/step-01-scan.md
---

# Step 2: Classify & Draft (分类与起草)

## 目标
将提取的信号转化为具体的文件路径和内容草稿。

## 动作
1.  **Draft L2**: 如果有分析过程，建议创建 `2_analysis/YYYY-MM-DD_{topic}.md`。
2.  **Draft L4**: 确认代码/文档应存放的位置 (e.g., `src/` 或 `4_reality/`)。
3.  **Draft Log**: 准备 Contribution Log 的条目数据。
    *   `Intent`: 总结用户的关键 prompts。
    *   `Workload`: 总结 AI 的思考和执行。

## 交互示例
AI: "基于刚才的扫描，我建议生成以下文件：
1. `2_analysis/db_index_opt.md` (记录刚才的索引分析)
2. `src/migrations/001_add_index.sql` (结果)

同时准备在 Log 中记录：
- Intent: 优化 DB 性能，采用复合索引。
- Workload: 分析执行计划，编写 SQL。
是否执行写入？"
