---
name: planning-and-task-breakdown
description: "把需求或规格拆成有顺序、有验收标准的小任务，每个任务小到能一口气做完并验证，还标出可并行的部分。用户说「帮我把这个拆成任务」时用。"
metadata:
  version: "today.1"
  today:
    category: productivity
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# planning-and-task-breakdown（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：有 spec 但不知道怎么下手
- **用**：任务大到不想开工
- **用**：要估工期、分派或并行
- **不用**：写需求规格（用 spec-driven-development）
- **不用**：单步小改动

## 怎么做

1. 先读需求/spec；缺关键信息先列出来问。
2. 切成任务：每个任务写标题、要做什么、验收标准、涉及文件、预估大小。
3. 排顺序，标依赖关系，标出可并行项。
4. 设检查点（如完成前 3 个任务后复盘一次），输出计划文档。

## 规则

- 每个任务必须可单独验证，验收标准要能判定真假。
- 任务过大（超过一次会话）就再拆。
- 不确定的地方写进「待确认」，不擅自补需求。
