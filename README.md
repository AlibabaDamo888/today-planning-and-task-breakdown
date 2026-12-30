# today-planning-and-task-breakdown

```yaml
skill: planning-and-task-breakdown
repo: https://github.com/AlibabaDamo888/today-planning-and-task-breakdown
for: Today (todayai.cn) local skill
category: productivity
what: "把需求或规格拆成有顺序、有验收标准的小任务，每个任务小到能一口气做完并验证，还标出可并行的部分。"
use_when:
  - "有 spec 但不知道怎么下手"
  - "任务大到不想开工"
  - "要估工期、分派或并行"
not_for:
  - "写需求规格（用 spec-driven-development）"
  - "单步小改动"
triggers:
  - "帮我把这个拆成任务"
  - "这活从哪开始"
  - "做个实施计划"
  - "拆一下步骤"
skill_path: ~/.today/skills/user/planning-and-task-breakdown/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-planning-and-task-breakdown.git ~/.today/skills/user/planning-and-task-breakdown
commands:
  - "读 references/upstream-skill.md 的完整流程（addyosmani/agent-skills）"
input: "需求说明、spec 或一句话目标"
output: "分任务计划（含验收标准、依赖、检查点）"
runtime: "纯提示词"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-planning-and-task-breakdown.git ~/.today/skills/user/planning-and-task-breakdown
```

把需求贴过来说「拆成能做的任务」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
references/shared/definition-of-done.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
