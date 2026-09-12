# Cocreation Framework: 共创思考框架

> **Core Philosophy**: **Human Intent leads AI Thinking.**
> **核心哲学**：**人类意图引领 AI 思考。**

**Cocreation Framework（共创思考框架）** 是一套**面向所有创造者的结构化思考系统**。
无论你是要写代码、写文章、做策划还是定计划，它帮助你利用 AI，将脑海里模糊的 **“想法” (Intent)**，层层转化为手里确定的 **“现实” (Reality)**。

---

## 1. 为什么需要它？

在使用 AI 时，大多数问题源于**“意图的耗散”**：
*   你想做一个“很酷的网站” (L1)，AI 给你写了一堆平庸的代码 (L4)。中间缺了什么？
*   缺了 **L2 (思考)** 和 **L3 (决策)**。

Cocreation Framework 强制引入**“思考层”**。它不让 AI 直接动手，而是先理解意图、分析方案、锁定决策，再进入执行阶段。

---

## 2. 核心工作流 (The Workflow)

我们将所有创造性工作映射到四个递进层级：

| 层级 | 状态 | 含义 | 关键动作 (Action) |
| :--- | :--- | :--- | :--- |
| **L1** | **Intent** | **意图/愿景** | 澄清目标、背景和约束。 |
| **L2** | **Analysis** | **思考/推演** | 列出方案、分析利弊、形成推荐。 |
| **L3** | **Decision** | **决策/锁定** | 确认方案、记录决策、更新贡献日志。 |
| **L4** | **Execution** | **执行/交付** | 执行方案、验证结果、归档产出。 |

---

## 3. 如何使用 (How to Use)

### 方式 A：手动模式 (Manual)
复制本项目的目录结构（尤其是 `templates/`）到你的工作区。
遵循 **Contribution Log** 模板，在每次决策时记录：
> “我决定了什么 (Human Intent)” vs “AI 做了什么 (Workload)”

### 方式 B：AI 助理模式 (The Skill)
本项目提供标准 Skill。你可以将 `.agent/skills/cocreation/SKILL.md` 的内容作为 System Prompt 投喂给 AI 来激活它。

**1. 启动创造: Cocreation**
> *当你想要从零开始做一个新任务时。*
> **Prompt**: “启动共创模式。我想做一个…… ”
> **效果**: AI 会加载 L1-L4 工作流，先进行思考推演，再执行。

**2. 结束归档: Cocreation Archivist**
> *当你聊了一段内容，想要整理保存时。*
> **Prompt**: “启动共创归档模式，帮我归档刚才的讨论。”
> **效果**: AI 会扫描上下文，提取关键决策和产出，整理为文件并更新 Log。

---

## 4. 关键操作：如何记录？

Cocreation Framework 最重要的不仅是“做完了什么”，而是“为什么这样做”。

### 4.1 记录思考 (Recording Thinking / L2)
当 AI 给出一个复杂的分析（比如技术选型对比、文章大纲推演）时，不要让它只活在对话框里。
**Action**:
> “这个方案对比很有价值。请把它保存为 `2_analysis/2024-xx-xx_方案名.md`。”

### 4.2 记录贡献 (Contribution Log)
这是你的**“决策账本”**。每次做完一个重要阶段，都要更新它。

**Action**:
> “请更新 `3_standards/CONTRIBUTION_LOG.md`，记录我刚才做的决定 (Human) 和你做的工作 (AI)。”

**Log 格式示例**:
| 日期 | 任务/产出 | 意图主导 (Intent) | 执行承担 (Workload) | Human Prompt Summary (关键意图) | 贡献详情 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01-31 | 网站重构 | Human | AI | 我决定放弃 React 改用 Vue…… | 重写了所有组件。 |

---

## 5. 目录结构推荐

为了抵抗熵增（混乱），建议在复杂项目中使用以下结构：

```text
/
├── 1_concepts/    # L1: 想法、灵感、素材
├── 2_analysis/    # L2: 方案推演、可行性分析
├── 3_standards/   # L3: 确定的文档、SOP、API 定义
├── 4_reality/     # L4: (或 src/) 最终产出
└── templates/     # 工具箱 (Log, Checklist)
```

---

> **Cocreation Framework**
> *Using AI Thinking to turn Intent into Reality.*
