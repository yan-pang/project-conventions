# 10. 平台兼容与多端项目

> 当项目涉及多个平台、多个端、多个 Agent 协作时，本章提供协作框架。

## 10.1 平台兼容矩阵（模板）

V1 阶段：只做核心平台；V2 阶段扩展。

| 功能 | iOS | Android | Web | macOS | Windows | Linux |
|------|-----|---------|-----|-------|---------|-------|
| {核心功能 1} | V1 | V1 | V1 | V2 | V2 | V2 |
| {核心功能 2} | V1 | V1 | V2 | V2 | V2 | — |
| ... | | | | | | |

#### WaltzAI Claw 的真实案例

| 功能 | iOS | Android | macOS | Windows |
|------|-----|---------|-------|---------|
| 搭档渲染 + 动画 | V1 | V1 | V2 | V2 |
| 对话交互（浮动气泡） | V1 | V1 | V2 | V2 |
| 技能系统 | V1 | V1 | V2 | V2 |
| 外部服务集成 | V1 | V1 | V2 | V2 |
| 新手引导（性格生成） | V1 | V1 | V2 | V2 |
| 口袋/工作台 | V1 | V1 | V2 | V2 |
| 定时任务 | V1 | V1 | V2 | V2 |
| Widget | V2 | V2 | — | — |
| 悬浮窗 | — | — | V2 | V2 |
| 灵动岛 | V2 | — | — | — |

## 10.2 多端项目原则

- **修改代码前先明确属于哪个 app**——默认只改对应 app 目录
- **跨边界改动需明确说明**原因和影响范围
- **接口契约以 `SPEC.md` 为准**（前后端 / 跨端 API 唯一真相源）
- **不抢非主线需求**——近期优先级以 TASKS/current.md 为准
- **不越权调用**其他端的内部接口或本地地址
- **视觉/主题/架构**两端独立时，各自保留原有风格（多品牌线产品）

## 10.3 多 Agent 角色定义

| 角色 | 职责范围 | 验证要求 |
|------|----------|----------|
| 后端 Agent | `backend/` / `server/` | `go build` / `npm run build` 通过 |
| 前端 Agent | `frontend/` / `web/` | `npm run build` 通过 |
| 移动端 Agent | `mobile/` / `ios/` / `android/` | 对应平台编译通过 |
| 全栈 Agent | 跨端联动功能 | 两端都通过，接口契约一致 |
| 设计 Agent | 视觉 / 交互 | 设计走查 / 组件库规范 |
| 桌面端 Agent | `desktop/` / `pc/` | 对应平台编译通过 |
| AI Agent | AI 服务 / Prompt / 评测 | 评测 ≥ 阈值、降级兜底验证 |

#### 详细 Agent 配置（项目级全 23 个 Agent 见 `.claude/agents/`）

##### 项目层（5 个）
- **PM** → `.claude/agents/00-pm-agent.md`
- **CoS** → `.claude/agents/01-cos-agent.md`
- **Product Manager** → `.claude/agents/02-product-manager.md`
- **Shepherd** → `.claude/agents/03-shepherd.md`
- **Jira Steward** → `.claude/agents/04-jira-steward.md`

##### 技术端（5 个）
- **Orchestrator** → `.claude/agents/06-orchestrator.md`
- **Backend** → `.claude/agents/07-backend-agent.md`
- **Frontend** → `.claude/agents/08-frontend-agent.md`
- **Mobile** → `.claude/agents/09-mobile-agent.md`
- **Fullstack** → `.claude/agents/10-fullstack-agent.md`

##### 专项职能（13 个）
- **QA** / **Reality Checker** / **Performance** / **Accessibility**
- **DevOps** / **SRE** / **Security** / **Code Reviewer**
- **UX Researcher** / **UI Designer** / **Brand Guardian**
- **Growth** / **Support`

完整表格与文件清单见 `docs/12-skills-and-agents.md`。

## 10.4 职责边界

- 每个 Agent 只改自己职责范围内的代码
- 跨边界改动需要明确说明原因和影响范围
- 接口契约以 SPEC.md 为准
- 发现 SPEC.md 与实现不一致时，先确认哪个是正确的，再统一

## 10.5 交接协议

每次工作结束时，TASKS/current.md 必须包含：

- 已完成了什么
- 改动了哪些文件
- 下一步该做什么
- 有无阻塞或风险

## 10.6 Monorepo 共享包模式（参考 WaltzAI Claw / WaltZai）

```
monorepo/
├── apps/                          # 应用（每端一个）
│   ├── pc/                       # 桌面端
│   ├── mobile/                   # 移动端
│   └── web/                      # Web 端
├── packages/                      # 共享包
│   ├── core/                     # 实体模型、枚举、常量
│   ├── network/                  # API 客户端、Token、错误类型
│   ├── auth/                     # 认证仓储
│   ├── services/                 # 业务仓储 + Mock
│   └── ui/                       # 跨端共享组件
└── tools/                         # 工具
```

**规则**：
- apps 依赖 packages，禁止反向依赖
- packages 内不允许依赖 apps
- 跨包改动需更新所有引用方

## 10.7 端独立架构模式

某些场景下各端需要保持独立（如多品牌线产品），可走端独立架构：

| 模式 | 适用 | 特点 |
|------|------|------|
| **Package-backed**（推荐） | 端间有共享业务 | 共享包 + 端 UI |
| **Self-contained** | 端有专属领域逻辑 | 端内含完整 4 层 |
| **UI Shell** | 纯展示壳层 | 仅 presentation 层 |

## 10.8 相关引用

- Skills / Agents 详细配置 → `docs/12-skills-and-agents.md`
- Git 跨仓库规范 → `docs/08-git-and-commits.md`
- 硬规则 → `docs/15-hard-rules.md`
