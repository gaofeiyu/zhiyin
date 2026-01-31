---
name: step-03-archive
description: 执行归档
previous_step: references/step-02-classify.md
---

# Step 3: Archive (执行归档)

## 目标
落盘。将草稿写入文件系统。

## 动作
1.  **Write Files**: 使用 `write_to_file` 工具创建所有 L2/L4 文件。
2.  **Update Log**: 使用 `replace_file_content` (或其他编辑工具) 将新条目追加到 `3_standards/CONTRIBUTION_LOG.md` 表格中。
    *   **Format**: `| 日期 | 任务/产出 | Intent | Workload | Summary | Detail |`

## 交互示例
AI: "所有文件已写入。Contribution Log 已更新。
本次会话已从 Short-term Memory 转化为 Long-term Asset。
是否还有其他需要整理的？"
