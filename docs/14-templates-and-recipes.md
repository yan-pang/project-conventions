# 14. 模板与 SOP 索引

> 本规范自带的模板和 SOP 全部按用途组织。**复用本规范的项目**直接复制即可。

## 14.1 规格模板（`specs/_templates/`）

| 模板 | 用途 | 路径 |
|------|------|------|
| **产品 PRD** | 产品规格 / 需求定义 | `specs/_templates/product-prd.md` |
| **设计规格** | UI/UX 设计 / 交互 | `specs/_templates/design-spec.md` |
| **技术规格** | 架构 / 接口 / 数据 | `specs/_templates/tech-spec.md` |

#### 需求追踪编码

| 编码前缀 | 类型 | 示例 |
|----------|------|------|
| `FR-` | 功能需求 | FR-001 用户可以纠正搭档记忆 |
| `NFR-` | 非功能需求 | NFR-001 记忆搜索延迟 < 200ms |
| `UC-` | 用例 | UC-001 用户通过语音与搭档交互 |
| `RUL-` | 业务规则 | RUL-001 L3 操作必须用户确认 |
| `ADR-` | 架构决策 | ADR-005 选用 Riverpod 作为状态管理 |

**编码锁定原则**：编码一经分配，含义不可修改。需求变更时废弃旧编码、分配新编码。

## 14.2 任务模板

| 模板 | 用途 | 路径 |
|------|------|------|
| **TASKS 模板** | 初始化 `TASKS/current.md` | `TASKS/current.md`（首条任务） |
| **ITERATIONS 模板** | 初始化 `ITERATIONS.md` | `ITERATIONS.md`（表头） |
| **项目 CLAUDE 模板** | 初始化 `CLAUDE.md` | `templates/CLAUDE.template.md` |

## 14.3 流程 SOP（`RECIPES/`）

| SOP | 触发条件 | 路径 |
|------|----------|------|
| **页面复刻** | URL / 图片 / 外部项目 + "复刻 / 参考 / 迁移" | `RECIPES/CLONE-PAGE.md` |
| **specs/recipes/** | 复用 SOP 的子目录 | `specs/recipes/` |

## 14.4 实际产物存放

| 类型 | 路径 |
|------|------|
| 实际 PRD | `specs/product/{name}_prd.md` |
| 实际设计规格 | `specs/design/{name}_design.md` |
| 实际技术规格 | `specs/tech/{name}_tech.md` |
| 项目文档 | `docs/` |
| ADR | `docs/adr/ADR-{xxx}-{title}.md` |
| 测试报告 | `docs/test-reports/{date}.md` |

## 14.5 复用流程

#### 新项目初始化

```
1. 复制 通用项目规范/ 到新项目
2. 替换 CLAUDE.md 中 {占位符}
3. 替换 PROJECT_CONTEXT.md 中项目级信息
4. 把 .claude/commands/ 和 .claude/agents/ 复制到新项目
5. 在新项目创建 TASKS/current.md，添加首条任务
6. 在新项目创建 ITERATIONS.md
7. 跑一次 init.sh（项目自身有的）
8. 写 IT-001 = "初始化项目"
9. commit + push
```

#### 已有项目引入规范

```
1. 复制 CLAUDE.md（精简版）到项目根
2. 按需复制 docs/ 子文件
3. 把 .claude/commands/*.md 复制到项目 .claude/commands/
4. 把 .claude/agents/*.md 复制到项目 .claude/agents/
5. 创建 TASKS/current.md 反映当前状态
6. 创建 ITERATIONS.md 记录最近 3-5 次迭代
7. 在 README.md 引用 CLAUDE.md
```

## 14.6 模板维护

- 模板变更需走 `/plan` 流程（写提案 → 用户确认 → 实施）
- 模板演进也更新 `TASKS/current.md` + `ITERATIONS.md`
- 模板不应绑死具体技术栈——所有占位符清晰

## 14.7 相关引用

- Skills → `docs/12-skills-and-agents.md`
- TASKS / ITERATIONS → `docs/07-tasks-iterations.md`
- RECIPES → `RECIPES/CLONE-PAGE.md`
