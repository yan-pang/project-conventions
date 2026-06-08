# 12. Skills 与 Agents 总览

> 本规范不仅是文档，还**自带可执行的 Skills 和 Agent 路由**。
> 复用本规范的项目，把 `.claude/commands/` 和 `.claude/agents/` 复制到项目自己的 `.claude/` 即可。

## 12.1 Skills（Slash Commands）

#### 概念

Skills 是 **预定义的 AI 工作流触发器**。每个 Skill 是一个 `.md` 文件，描述：
- **何时触发**（自动关键词 / 手动 `/command`）
- **执行什么**（完整 SOP + 模板 + 检查清单）
- **产出什么**（写到哪里 / 改哪些文件）
- **何时结束**（退出条件）

#### 本规范自带的 10 个 Skills

| 命令 | 用途 | 对应文件 | 触发关键词 |
|------|------|----------|------------|
| `/help` | 帮助 / 列出所有命令 | `.claude/commands/00-help.md` | "帮助"、"help" |
| `/breakdown` | 拆解模糊需求 | `.claude/commands/01-breakdown.md` | "拆解"、"不知道做哪些"、"分析需求" |
| `/plan` | 写 PRD / 产品规格 | `.claude/commands/02-plan.md` | "我想做..."、"需要规划..."、"新功能" |
| `/design` | 写设计规格 | `.claude/commands/03-design.md` | "设计一下..."、"界面应该..."、"交互" |
| `/build` | 实现代码 | `.claude/commands/04-build.md` | "做出来"、"实现..."、"写代码" |
| `/review` | 代码 / 设计审查 | `.claude/commands/05-review.md` | "review"、"检查..."、"审查" |
| `/test` | 多平台测试 | `.claude/commands/06-test.md` | "测试..."、"验证..."、"跑一下" |
| `/ship` | 发布交付 | `.claude/commands/07-ship.md` | "准备发布"、"打包..."、"上线" |
| `/status` | 状态汇报 | `.claude/commands/08-status.md` | "进度"、"还有什么"、"状态" |
| `/distill` | 深度蒸馏 | `.claude/commands/09-distill.md` | "蒸馏"、"研究...的思维"、"提炼方法论" |

#### Skill 文件结构（标准模板）

每个 Skill 是一份**可被 AI 完整执行的 SOP**：

```markdown
---
name: {skill-name}
description: {一句话描述}
trigger: {自动触发关键词}
---

# {Skill 标题}

## 目标
{这个 Skill 要达到什么}

## 何时触发
- 自动：{关键词列表}
- 手动：`/{command}`

## 执行步骤

### Step 1: {步骤名}
{详细动作}

### Step 2: {步骤名}
{详细动作}

## 输入
- {从用户/上下文获取什么}

## 输出
- {产出哪些文件 / 改哪些状态}

## 检查清单
- [ ] {必做项 1}
- [ ] {必做项 2}

## 退出条件
- [ ] {完成标志 1}
- [ ] {完成标志 2}

## 引用
- {相关规范 / 模板 / 其他 Skill}
```

## 12.2 Agents（多 Agent 路由）

#### 概念

Agent 是**有明确职责边界的 AI 角色**。每个 Agent 是一份 `.md` 文件，描述：
- **角色定位**——这个 Agent 是什么身份
- **职责范围**——能动什么、不能动什么
- **验证要求**——完成时必须满足什么
- **交接协议**——与其他 Agent 如何协作

#### 本规范自带的 23 个 Agents（按职能分组）

##### 项目层（5 个）
| Agent | 角色定位 | 职责 | 文件 |
|-------|----------|------|------|
| **PM** | 技术项目经理 | 任务拆解、范围控制、节奏管理 | `.claude/agents/00-pm-agent.md` |
| **CoS** | 项目负责人助理 | 上下文枢纽、决策记录、流程一致性 | `.claude/agents/01-cos-agent.md` |
| **Product Manager** | 产品经理 | 产品全生命周期、用户价值、业务目标 | `.claude/agents/02-product-manager.md` |
| **Shepherd** | 项目协调者 | 跨职能协调、资源、时间线 | `.claude/agents/03-shepherd.md` |
| **Jira Steward** | 流程治理 | Git/Jira 合规、PR 流程、release 管理 | `.claude/agents/04-jira-steward.md` |

##### 技术端（5 个）
| Agent | 角色定位 | 职责 | 文件 |
|-------|----------|------|------|
| **Orchestrator** | 总调度 | 拆解跨端任务、调度其他 Agent、合并验证 | `.claude/agents/06-orchestrator.md` |
| **Backend** | 后端工程师 | 后端代码、API、数据库 | `.claude/agents/07-backend-agent.md` |
| **Frontend** | 前端工程师 | Web 前端、UI 组件、状态管理 | `.claude/agents/08-frontend-agent.md` |
| **Mobile** | 移动端工程师 | iOS / Android 端、Flutter / RN / Native | `.claude/agents/09-mobile-agent.md` |
| **Fullstack** | 全栈工程师 | 跨端联动、端到端功能 | `.claude/agents/10-fullstack-agent.md` |

##### 专项职能（13 个）
| Agent | 角色定位 | 职责 | 文件 |
|-------|----------|------|------|
| **QA** | 测试 | 多层次测试、证据收集、Bug 追踪 | `.claude/agents/11-qa-agent.md` |
| **Reality Checker** | 上线把关 | 反幻想、生产就绪认证、风险评估 | `.claude/agents/12-reality-checker.md` |
| **Performance** | 性能 | 性能基线、回归对比、瓶颈定位 | `.claude/agents/13-performance.md` |
| **Accessibility** | 无障碍 | WCAG 合规、屏幕阅读器、键盘可访问 | `.claude/agents/14-accessibility.md` |
| **DevOps** | 运维 | CI/CD、部署、基础设施、自动化 | `.claude/agents/15-devops.md` |
| **SRE** | 站点可靠性 | SLO、错误预算、事故响应、减 toil | `.claude/agents/16-sre.md` |
| **Security** | 安全 | OWASP、威胁建模、漏洞修复、合规 | `.claude/agents/17-security.md` |
| **Code Reviewer** | 代码审查 | 9 维审查、PR review、改进建议 | `.claude/agents/18-code-reviewer.md` |
| **UX Researcher** | 用户研究 | 用户访谈、可用性测试、行为分析 | `.claude/agents/19-ux-researcher.md` |
| **UI Designer** | UI 设计 | 视觉系统、组件库、设计规格 | `.claude/agents/20-ui-designer.md` |
| **Brand Guardian** | 品牌守护 | 品牌战略、一致性、调性 | `.claude/agents/21-brand-guardian.md` |
| **Growth** | 增长 / 营销 | AARRR 漏斗、增长实验、SEO/ASO | `.claude/agents/22-growth.md` |
| **Support** | 客户支持 | 工单响应、用户声音、客服话术 | `.claude/agents/23-support.md` |

#### Agent 文件结构（标准模板）

```markdown
---
name: {agent-name}
role: {一句话身份}
scope: {目录 / 模块}
verify: {验证命令}
---

# {Agent} Agent

## 身份
{这个 Agent 是什么、不是什么}

## 职责范围
- {能动什么}
- {不能动什么}
- {需要与其他 Agent 协调时如何做}

## 验证要求
- 完成后必跑：{命令}
- 通过标准：{具体指标}

## 协作协议
- 输入：{从上游接什么}
- 输出：{给下游交什么}
- 交接时必更新：{哪些文件}

## 反模式
- ❌ {不能做的事}
- ✅ {应该怎么做}

## 引用
- {相关规范 / Skill / 其他 Agent}
```

## 12.3 Skills 与 Agents 的配合

```
用户需求
  ↓
[Skill 触发] /breakdown /plan /design /build ...
  ↓
[Agent 路由] 涉及后端 → Backend Agent
  ↓
[执行] 走 7 阶段 SOP，更新 TASKS / ITERATIONS
  ↓
[验证] 跑 Agent 的验证要求
  ↓
[交付] 提交、推送、汇报
```

## 12.4 扩展建议

按项目需求扩展：

- **AI 优先产品**——加 `05-ai-agent.md`（Prompt 工程师 / 评测）
- **DevOps 项目**——加 `06-devops-agent.md`（CI/CD / 部署）
- **数据项目**——加 `07-data-agent.md`（ETL / 建模）
- **更多 Skill**——如 `/refactor`（重构）、`/debug`（调试）、`/migrate`（迁移）

## 12.5 相关引用

- 7 阶段流程 → `docs/04-development-flow.md`
- 多端项目 → `docs/10-platform-and-multientity.md`
- 模板与 SOP → `docs/14-templates-and-recipes.md`
