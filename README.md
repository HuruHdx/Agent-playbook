# AI Agent 工程实战手册（Agent-playbook）

一份**脱离具体业务、跨项目可复用**的 AI Agent 工程个人知识库，也是跨项目复用工作流 Skill 的母仓。  
不写大而全教科书，只沉淀真实工程中经验证的 **架构选型对照、0→1 痛点触发升级雷达、模块组合拳与避坑红线**，方便做新项目、方案评审与复盘时 30 秒速查。

---

## 快速入口

- **总指挥部**：[`00-Agent架构选型总地图.md`](00-Agent架构选型总地图.md)（6 大编排范式 + 0→1 痛点触发雷达 + 全部专题索引）
- **AI 维护宪章**：[`AGENTS.md`](AGENTS.md)（任何 AI 工具接手本仓均遵循同一写作与蒸馏规范）
- **随缘碎片箱**：[`Inbox/README.md`](Inbox/README.md)（刷到好文章、好架构图或零散灵感先扔进去，有空让 AI 一键蒸馏）

---

## 内置 Skills 速查（企业级仓库内管理，不污染全局）

| Skill 名称 | 存放位置 | 干什么 | 平时怎么用 |
|---|---|---|---|
| **`playbook-distill`** | `.agents/skills/playbook-distill/` | 扫描 `Inbox/` 或指定项目的演进日志，去重提炼跨项目通用经验合并进本知识库 | 在本仓库打开 AI，直接说：**「帮我蒸馏一下 Inbox」** 或 **「读一下某项目的演进日志，把通用经验补进知识库」** |
| **`project-docs-sync`** | `skills-library/project-docs-sync/`（母版） | 给业务项目维护「项目地图（现状覆盖更新）」+「演进与复盘日志（按日期追加踩坑/思考/Before→After 量化指标）」 | **新项目复用**：把 `skills-library/project-docs-sync/` 拷进新项目的 `.agents/skills/`；在新项目里直接说：**「初始化项目地图和演进日志」** 或 **「把这轮踩坑和跑分记进演进日志」** |

---

## Obsidian 与双机同步建议

1. **打开方式**：直接用 Obsidian 将本文件夹打开为 Vault，所有 `[[双向链接]]` 与 Mermaid 图表原生渲染。
2. **双机同步**：`.gitignore` 已忽略 `.obsidian/workspace*.json` 本地窗口状态，搭配 Obsidian 插件 **`Obsidian Git`** 即可在公司/家里电脑间无冲突自动同步。
3. **日常零负担节奏**：写项目时专注维护各项目自己的演进日志，不必频繁切来切去；每做完一个大阶段或攒了 `Inbox/` 碎片，再在本仓唤起 `playbook-distill` 一键蒸馏吸收。
