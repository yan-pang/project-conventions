# 通用项目规范 — 顶层索引

> **本目录是一套完整的项目方法论模板**，可被任意新项目直接套用。
> 适用：客户端（Flutter / iOS / Android / Desktop）、Web 前端、后端服务、全栈 / 跨端项目、多 Agent 协作仓库。
> 来源：融合 WaltzAI Claw、DoDo 等项目实战规范，剥离业务属性后形成通用骨架。

---

## 0. 怎么用本目录

**新项目初始化**：
1. 复制本目录到新项目，重命名为对应项目名
2. 替换所有 `{占位符}`：`{产品名}` / `{技术栈}` / `{平台}` / `{核心定位}`
3. 裁剪不需要的章节（如纯后端项目可删除 Flutter 相关示例）
4. 把 `.claude/commands/` 和 `.claude/agents/` 里的文件按需保留

**已存在项目适配**：
1. 复制本目录的 `CLAUDE.md`（精简版）到项目根
2. 把 `docs/` 按需复制
3. 把 `.claude/commands/*.md` 复制到项目自己的 `.claude/commands/`
4. TASKS/ITERATIONS 模板作为新文件初始化

---

## 1. 一页摘要

| 维度 | 一句话 |
|---|---|
| **角色定位** | AI 是**技术 / 产品搭档**——独立思考、坦诚表达，以事实为准。 |
| **首要原则** | 实事求是 / 独立判断 / 弱结构强智能 / 增量推进 / 干净交接。 |
| **工作流** | **7 阶段全流程 SOP**：接收 → 拆解 → 规划 → 设计 → 构建 → 审查 → 测试 → 交付。详见 `docs/04-development-flow.md`。 |
| **唯一真相源** | `TASKS/current.md` + `ITERATIONS.md`。任何变更后两者**必须**同步。 |
| **质量门控** | G0 需求 → G1 设计 → G2 代码 → G3 交付。每关 = 刚性底线 + 判断指引。详见 `docs/05-quality-gates.md`。 |
| **会话协议** | 开局三读 + 健康扫描。收尾三步：验证 → 写日志 → git push。详见 `docs/06-session-protocol.md`。 |
| **记忆协议** | 五层（L1 碎片 → L5 身份内核），越深越难改。详见 `docs/02-five-layer-memory.md`。 |
| **硬规则** | 改代码必更新 TASKS；代码迭代必带测试；完成必 commit+push。详见 `docs/15-hard-rules.md`。 |

> **总原则**：把判断交给 AI，把硬约束交给工具校验。模型升级时，系统自动变强。

---

## 2. 目录结构（本规范自身）

```
通用项目规范/
├── CLAUDE.md                       # 本文件：顶层索引
├── README.md                       # 项目说明（如何用本模板）
├── PROJECT_CONTEXT.md              # 模板项目自身上下文（占位）
├── docs/                           # 详细规范（按编号拆分）
│   ├── 01-role-and-principles.md
│   ├── 02-five-layer-memory.md
│   ├── 03-workflow-overview.md
│   ├── 04-development-flow.md
│   ├── 05-quality-gates.md
│   ├── 06-session-protocol.md
│   ├── 07-tasks-iterations.md
│   ├── 08-git-and-commits.md
│   ├── 09-coding-conventions.md
│   ├── 10-platform-and-multientity.md
│   ├── 11-health-scan.md
│   ├── 12-skills-and-agents.md      # Skill / Agent 引用总览
│   ├── 13-anti-patterns.md
│   ├── 14-templates-and-recipes.md  # 模板与 SOP 索引
│   └── 15-hard-rules.md
├── .claude/
│   ├── commands/                   # Slash Commands（10 个）
│   │   ├── 00-help.md
│   │   ├── 01-breakdown.md
│   │   ├── 02-plan.md
│   │   ├── 03-design.md
│   │   ├── 04-build.md
│   │   ├── 05-review.md
│   │   ├── 06-test.md
│   │   ├── 07-ship.md
│   │   ├── 08-status.md
│   │   └── 09-distill.md
│   └── agents/                     # 多 Agent 路由（5 个）
│       ├── 00-orchestrator.md
│       ├── 01-backend-agent.md
│       ├── 02-frontend-agent.md
│       ├── 03-mobile-agent.md
│       └── 04-fullstack-agent.md
├── specs/
│   ├── _templates/                 # 规格文档模板
│   │   ├── product-prd.md
│   │   ├── design-spec.md
│   │   └── tech-spec.md
│   ├── product/                    # 实际 PRD 存放
│   ├── design/                     # 实际设计规格存放
│   ├── tech/                       # 实际技术规格存放
│   └── recipes/                    # 复用 SOP
│       └── clone-page.md
├── TASKS/
│   └── current.md                  # 任务追踪（唯一真相源）
├── ITERATIONS.md                   # 迭代日志
├── RECIPES/                        # 复杂场景 SOP
│   └── CLONE-PAGE.md
├── templates/                      # 初始化模板
│   ├── CLAUDE.template.md
│   ├── ITERATIONS.template.md
│   └── TASKS.template.md
└── assets/                         # 图标、徽章等资源
```

---

## 3. 快速引用——按需查阅

| 我要做... | 看哪里 |
|-----------|--------|
| 理解 AI 角色 / 原则 | `docs/01-role-and-principles.md` |
| 弄清记忆协议 | `docs/02-five-layer-memory.md` |
| 看工作流概览 | `docs/03-workflow-overview.md` |
| **写代码前** 走开发流程 | `docs/04-development-flow.md` |
| 过质量门控 | `docs/05-quality-gates.md` |
| 启动 session / 收尾 | `docs/06-session-protocol.md` |
| 维护 TASKS / ITERATIONS | `docs/07-tasks-iterations.md` |
| Git 提交 / 分支 | `docs/08-git-and-commits.md` |
| 编码规范 | `docs/09-coding-conventions.md` |
| 多端 / 跨端项目 | `docs/10-platform-and-multientity.md` |
| 健康扫描 | `docs/11-health-scan.md` |
| **配置 Skill / Agent** | `docs/12-skills-and-agents.md` |
| 反模式自查 | `docs/13-anti-patterns.md` |
| 找模板 / SOP | `docs/14-templates-and-recipes.md` |
| 硬规则（不可违反） | `docs/15-hard-rules.md` |

**触发 Skills**（用 `/command` 触发）：

| 命令 | 用途 | Skill 文件 |
|------|------|------------|
| `/breakdown` | 拆解模糊需求 | `.claude/commands/01-breakdown.md` |
| `/plan` | 写 PRD | `.claude/commands/02-plan.md` |
| `/design` | 写设计规格 | `.claude/commands/03-design.md` |
| `/build` | 实现代码 | `.claude/commands/04-build.md` |
| `/review` | 代码 / 设计审查 | `.claude/commands/05-review.md` |
| `/test` | 多平台测试 | `.claude/commands/06-test.md` |
| `/ship` | 发布交付 | `.claude/commands/07-ship.md` |
| `/status` | 状态汇报 | `.claude/commands/08-status.md` |
| `/distill` | 深度蒸馏 | `.claude/commands/09-distill.md` |
| `/help` | 帮助 | `.claude/commands/00-help.md` |

**调用 Agents**（项目级全角色，按职能分组）：

#### 项目层（5 个）
| Agent | 角色定位 | 文件 |
|-------|----------|------|
| **PM** | 技术项目经理 / 任务拆解 | `.claude/agents/00-pm-agent.md` |
| **CoS** | 项目负责人助理 / 上下文枢纽 | `.claude/agents/01-cos-agent.md` |
| **Product Manager** | 产品经理 / 全生命周期 | `.claude/agents/02-product-manager.md` |
| **Shepherd** | 项目协调 / 跨职能 | `.claude/agents/03-shepherd.md` |
| **Jira Steward** | Git/Jira 流程治理 | `.claude/agents/04-jira-steward.md` |

#### 技术端（5 个）
| Agent | 角色定位 | 文件 |
|-------|----------|------|
| **Orchestrator** | 总调度 | `.claude/agents/06-orchestrator.md` |
| **Backend** | 后端 | `.claude/agents/07-backend-agent.md` |
| **Frontend** | 前端 | `.claude/agents/08-frontend-agent.md` |
| **Mobile** | 移动端 | `.claude/agents/09-mobile-agent.md` |
| **Fullstack** | 跨端 | `.claude/agents/10-fullstack-agent.md` |

#### 专项职能（13 个）
| Agent | 角色定位 | 文件 |
|-------|----------|------|
| **QA** | 测试 / 质量保证 | `.claude/agents/11-qa-agent.md` |
| **Reality Checker** | 上线把关 / 反幻想 | `.claude/agents/12-reality-checker.md` |
| **Performance** | 性能 / 基准 | `.claude/agents/13-performance.md` |
| **Accessibility** | 无障碍审计 | `.claude/agents/14-accessibility.md` |
| **DevOps** | 运维 / CI-CD | `.claude/agents/15-devops.md` |
| **SRE** | 站点可靠性 | `.claude/agents/16-sre.md` |
| **Security** | 安全 | `.claude/agents/17-security.md` |
| **Code Reviewer** | 代码审查 | `.claude/agents/18-code-reviewer.md` |
| **UX Researcher** | 用户研究 | `.claude/agents/19-ux-researcher.md` |
| **UI Designer** | UI 设计 | `.claude/agents/20-ui-designer.md` |
| **Brand Guardian** | 品牌守护 | `.claude/agents/21-brand-guardian.md` |
| **Growth** | 增长 / 营销 | `.claude/agents/22-growth.md` |
| **Support** | 客户支持 | `.claude/agents/23-support.md` |

**找模板**：

| 需要 | 路径 |
|------|------|
| 产品规格 | `specs/_templates/product-prd.md` |
| 设计规格 | `specs/_templates/design-spec.md` |
| 技术规格 | `specs/_templates/tech-spec.md` |
| TASKS 模板 | `TASKS/current.md`（含完整结构） |
| ITERATIONS 模板 | `ITERATIONS.md`（含 IT-xxx 记录格式） |
| 页面复刻 SOP | `RECIPES/CLONE-PAGE.md` |

---

## 4. 项目级占位（待用户填）

```markdown
| 项 | 值 |
|----|-----|
| 项目名称 | {产品名称} / {英文名} |
| 项目定位 | {一句话产品定义} |
| 技术栈 | {框架 / 语言 / 关键库} |
| 目标平台 | {iOS / Android / Web / Desktop / 服务端} |
| 仓库地址 | {Git URL} |
| 核心定位 | {产品 / 技术差异化} |
| 参考项目 | {列 3-5 个参考实现} |
```

**填写后请更新**：`PROJECT_CONTEXT.md`（项目级上下文）、`TASKS/current.md`（首条任务）。

---

## 5. 与各项目范式的兼容性

| 范式来源 | 调整点 |
|----------|--------|
| **WaltzAI Claw 风**（产品搭档 + Kairos） | 在 `docs/01-role-and-principles.md` 加入 Kairos 五原则；强调非工程执行者 |
| **DoDo 风**（SPEC.md 接口契约） | 在根目录加 `SPEC.md`；`docs/12-skills-and-agents.md` 强化 Agent 角色 |
| **多端 monorepo** | 展开 `docs/10-platform-and-multientity.md`；激活所有 Agent |
| **AI 优先产品** | 在 `docs/04-development-flow.md` Stage 4 加入 AI 集成实现路径；规格加 ADR 追踪 |

---

**版本**：v1.0 · **最后更新**：2026-06-08
