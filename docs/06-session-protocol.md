# 06. 会话协议（Session Protocol）

> 每次 session 的开局 / 收尾动作规范。确保**干净交接**和**状态可恢复**。

## 6.1 每次 Session 开始

#### 三读

| 顺序 | 文件 | 目的 |
|------|------|------|
| 1 | `AGENTS.md` / `CLAUDE.md`（项目主控） | 了解项目角色 / 原则 / 工作流 |
| 2 | `PROJECT_CONTEXT.md` | 了解项目级技术决策 / 约束 / 主线 |
| 3 | `TASKS/current.md` | 了解当前任务与最近 5 条动态 |
| 4 | `ITERATIONS.md`（最近 3 条） | 了解项目演进脉络 |

#### 基础检查

| 技术栈 | 命令 |
|--------|------|
| Flutter | `flutter analyze` + `flutter test` |
| Go | `go build ./...` + `go test ./...` |
| React/Node | `npm run build` + `npm run test` |
| Python | `pytest` + `ruff` |
| Rust | `cargo build` + `cargo test` |

#### 健康扫描

按 `docs/11-health-scan.md` 跑轻量健康检查。

#### 启动清单

- [ ] 三读完成
- [ ] 基础检查通过 / 失败已识别
- [ ] 健康扫描已跑
- [ ] 选择**一个**功能推进（不贪多）
- [ ] 若用户给 URL / 图片 / 外部项目路径并要求"复刻 / 参考 / 迁移"，读 `RECIPES/CLONE-PAGE.md` 全文后再动手

---

## 6.2 每次迭代完成后（硬规则，三步缺一不可）

#### 第一步：验证

| 场景 | 验证方式 |
|------|----------|
| **代码迭代** | 对应构建/编译 + 测试通过 |
| **UI 变更** | 加 Widget 测试或可视化验证 |
| **跨模块** | 加集成测试 |
| **API 变更** | 手动验证核心路径 |
| **文档/规划** | 标注"验证不适用"，需在 ITERATIONS.md 说明原因 |

#### 第二步：更新迭代日志 + TASKS

- 在 `ITERATIONS.md` 追加新记录（编号递增 **IT-xxx**）
- 更新 `TASKS/current.md`（功能状态、本次更新记录）
- 两个文件都更新完才能进入下一步

#### 第三步：Git 提交并推送

- `git add` 所有变更文件（包括 `ITERATIONS.md`、`TASKS/current.md`、测试用例）
- commit message 格式（详见 `docs/08-git-and-commits.md`）：
  ```
  [{类型}] {一句话摘要}

  迭代编号：IT-{xxx}
  关联功能：#{功能编号} {功能名}
  改动范围：{涉及的模块/目录}
  验证状态：{通过/不适用}

  详细说明：
  - {改动点 1}
  - {改动点 2}
  - {改动点 3}
  ```
- 类型取值：`feat` / `fix` / `refactor` / `docs` / `test` / `chore`
- 推送：常规开发分支用 `git push origin {branch}`
- 推送成功后，将 **commit hash** 回填到 `ITERATIONS.md` 对应记录的 `Git Commit` 字段

---

## 6.3 每次 Session 结束

#### 收尾清单

- [ ] 上述三步已完成
- [ ] 确认无遗留问题，留给下一个 session **干净的交接状态**
- [ ] 告知用户：**本次迭代编号**、**commit hash**、**下一步建议**

#### 交接给下一 session 的状态

| 资产 | 状态要求 |
|------|----------|
| 代码 | 可构建、可运行、无未提交改动 |
| 测试 | 全部通过或显式标注 skip |
| 文档 | 与代码同步（API / SPEC / README） |
| TASKS | 已更新、状态字段准确 |
| ITERATIONS | 追加完成、commit hash 已回填 |
| 分支 | 推送到远程、无残留未跟踪文件 |
| 环境 | `.env` / 依赖 / 数据库迁移就绪 |

---

## 6.4 失败模式与应对

| 失败模式 | 应对 |
|----------|------|
| session 中途发现项目跑不起来 | 优先修复环境，再继续；不写新代码 |
| 跨 session 后发现 TASKS 与代码不同步 | 先同步 TASKS，再评估是否需要回滚代码 |
| 用户给出与 TASKS 冲突的需求 | 以用户最新意图为准，但需更新 TASKS 显式记录变更 |
| session 中途 session 崩溃 / 中断 | 下个 session 启动时必走三读 + 健康扫描 |

---

## 6.5 多 session 协作

- **不抢非主线需求**——以 TASKS/current.md 为准
- **不修改其他 session 正在改的功能**——除非显式说明
- **每个 session 收尾时**做一次"假设明天有人接手"的检查

---

## 6.6 相关引用

- TASKS / ITERATIONS 维护 → `docs/07-tasks-iterations.md`
- 健康扫描 → `docs/11-health-scan.md`
- Git 规范 → `docs/08-git-and-commits.md`
- 硬规则 → `docs/15-hard-rules.md`
