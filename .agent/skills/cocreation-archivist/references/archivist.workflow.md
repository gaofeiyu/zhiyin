---
name: archivist.workflow
description: 共创归档工作流
output_folder: .agent/skills/cocreation-archivist
---

# Archivist Workflow

**Goal**: Structure Chaos (整理混乱)。

## 流程 (Process)

### Phase 1: Scan (扫描)
- **Step**: `step-01-scan.md`
- **Action**: 阅读上下文，标记所有 Intent, Analysis, Decision, Reality 节点。

### Phase 2: Classify (分类 & 起草)
- **Step**: `step-02-classify.md`
- **Action**:
    - 将 L2 内容起草为 `2_analysis/xxx.md`。
    - 将 L3 内容整理为标准。
    - 准备 Log 条目。

### Phase 3: Archive (归档)
- **Step**: `step-03-archive.md`
- **Action**: 写入文件，更新 `3_standards/CONTRIBUTION_LOG.md`。

## 初始化
1. 阅读 `references/step-01-scan.md`。
