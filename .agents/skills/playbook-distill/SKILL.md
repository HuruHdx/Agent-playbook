---
name: playbook-distill
description: >-
  Distills raw notes from Inbox/ or cross-project evolution logs into reusable,
  project-agnostic engineering patterns inside the Agent-playbook knowledge base.
  Use this skill when the user asks to distill Inbox notes, extract reusable Agent
  knowledge from a project's evolution log, update or merge new lessons into
  Agent-playbook, or organize personal AI engineering notes.
  Do NOT use this skill for updating project-specific maps or project-specific
  bug/progress ledgers (use project-docs-sync inside that project instead).
---

# Playbook Distill · 个人知识库蒸馏器

将 `Inbox/` 中的零散素材或外部业务项目的演进日志，去重提炼为**跨项目通用的工程方法论**，安全合并进 `Agent-playbook` 现有专题。

## 执行步骤

### 1. 读取规范与总索引
- 先读本仓根目录的 `AGENTS.md` 与 `00-Agent架构选型总地图.md`，确认现有专题目录（`00`～`09`）与写作骨架，避免新建重复主题文件。

### 2. 定位素材来源（严禁凭空编造）
按以下优先级查找待蒸馏素材：
1. **检查 `Inbox/`**：扫描 `Inbox/` 下除 `README.md` 外的所有 `.md` / `.txt` 文件；
2. **检查用户指定的项目日志**：若用户明确指定了外部项目路径或项目演进日志（如 `docs/演进与复盘日志.md`、`docs/20-AI架构演进与评测台账.md`），读取对应文件并与现有专题比对，仅挑出**本知识库尚未收录的新模式、新数据规律或新反模式**；
3. **无素材则主动询问**：如果 `Inbox/` 为空、且用户未指定外部项目文档或口述新知识点，**立即停止并询问用户**：“当前 `Inbox/` 为空，请告诉我需要读取哪个项目的演进日志，或直接口述这次想沉淀的知识点？”

### 3. 提炼与脱敏合并（守住通用性）
对每条有效新知识执行三步过滤：
1. **剥离业务耦合**：把具体业务实体、表名、私有路由抽象成跨项目通用概念（如“腰伤排深蹲”→“底库安全标签偏低导致前筛漏网”）；
2. **就地归位去重**：优先合并到现有专题（`01`～`09`）的「方案横评表」「核心机制」「高频反模式」章节中；不要把同一观点重复写多遍；
3. **实战锚点折进篇尾**：若该经验来自真实项目且带有珍贵的量化数字或踩坑背景，浓缩成 2～3 行追加到目标专题底部的 `<details>` 实战锚点块中。

### 4. 同步索引与日期
- 更新所有被修改专题顶部的 `updated: YYYY-MM-DD`；
- 若新增了新的痛点触发项或专题，同步更新 `00-Agent架构选型总地图.md` 的「痛点触发雷达表」与「专题目录」。

### 5. 展示摘要并经确认后再清理 `Inbox/`
- 向用户列出简明改动清单（修改了哪几篇、新增了哪些要点、丢弃了哪些重复/过细业务内容）；
- **严禁未经确认直接删除 `Inbox/` 里的原始文件**：必须询问用户“以上蒸馏内容确认无误吗？确认后我帮你清理已消化的 `Inbox/` 碎片并提交推送到 Git。”

## 验收自检清单（Validation）
- [ ] 正文是否保持业务中立，无大段具体项目表名/代码残留？
- [ ] 是否未新建平行重复的 `.md` 专题文件？
- [ ] 新增 Mermaid 图是否所有含括号/冒号的节点标签都加了双引号？
- [ ] 所有被改文件的 `updated` 日期与 `00-Agent架构选型总地图.md` 索引是否一致？
- [ ] `Inbox/` 原始文件是否在等待用户确认前保持完好？
