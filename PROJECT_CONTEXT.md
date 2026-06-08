# Project Context

> 这是模板项目自身的上下文说明。**新项目应复制本文件并替换为实际内容**。

## 模板项目说明

本目录（`通用项目规范/`）是项目方法论模板，自身**不承载任何具体业务**。

| 项 | 值 |
|----|-----|
| 项目名称 | 通用项目规范 / Universal Project Specification |
| 项目定位 | 项目方法论模板库（与具体业务解耦） |
| 技术栈 | Markdown 文档体系 + 多文件目录结构 |
| 目标平台 | 任意（适用客户端/Web/后端/全栈/多 Agent） |
| 仓库地址 | {用户实际填写} |
| 核心定位 | 任何新项目可直接套用的规范骨架 |
| 参考项目 | WaltzAI Claw、DoDo、~/.claude/templates/ |

## 共享结构

本模板由 4 层组成：

1. **入口层**——`CLAUDE.md`（顶层索引）+ `README.md`（使用说明）
2. **规范层**——`docs/`（15 个详细规范文件）
3. **能力层**——`.claude/commands/`（Skills）+ `.claude/agents/`（Agents）
4. **资产层**——`specs/_templates/`（规格模板）+ `TASKS/` `ITERATIONS.md`（追踪模板）

## 当前主线

- 模板本身的**完整性**——每个章节引用都能在 `docs/` 找到对应文件
- **可被新项目直接套用**——不绑死具体技术栈，所有占位符清晰
- **演进方式**——本模板也用本规范维护：变更需更新 `TASKS/current.md` + `ITERATIONS.md`

## 执行原则

- 修改模板前先确认是否对所有项目都通用
- 单项目专有的内容**不应**进模板（写到具体项目的 `docs/` 子文件）
- 模板演进走 `/plan` 流程：先写提案，再实施

## 当前约束

- 本模板不直接生产代码——只规范代码生产方式
- 单文件不应超过 800 行——超长则拆分
- 所有跨文件引用用相对路径——`./docs/xxx.md` 格式

---

**填写示例**（实际项目用）：

```markdown
| 项 | 值 |
|----|-----|
| 项目名称 | 我在 / WaltzAI Claw |
| 项目定位 | 超级入口——AI 搭档，不是助手/秘书/宠物 |
| 技术栈 | Flutter (Dart) + 平台原生 (Swift/Kotlin) |
| 目标平台 | iOS + Android（V1） / macOS + Windows（V2） |
| 仓库地址 | https://github.com/xxx/waltzai-claw |
| 核心定位 | AI 搭档（Slogan：AI只是旁观者） |
| 参考项目 | OpenClaw、Clawith、Hermes Agent、LobeHub、Impeccable |
```
