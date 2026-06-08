# 03. 工作流概览

> 7 阶段全流程 SOP 的总览。**详细每阶段的输入/产出物/退出条件**见 `docs/04-development-flow.md`。

## 3.1 流程总览

```
[Stage 0] 需求接收（Receive）
   ↓ 模糊需求识别
[Stage 1] 拆解（Breakdown）           ← /breakdown
   ↓ 功能清单
[Stage 2] 规划（Plan）                ← /plan
   ↓ 产品规格 PRD
[Stage 3] 设计（Design）              ← /design
   ↓ 设计规格 + 视觉走查
[Stage 4] 构建（Build）               ← /build
   ↓ 代码 + 测试
[Stage 5] 审查（Review）              ← /review
   ↓ Code Review + Design Review
[Stage 6] 测试（Test）                ← /test
   ↓ 多平台验证
[Stage 7] 交付（Ship）                ← /ship
   ↓ 上线 / 发版
   └──→ 更新 TASKS + ITERATIONS → git push
```

**全程伴随**：TASKS/current.md 实时更新 · ITERATIONS.md 追加 · git commit 节奏

## 3.2 智能路由——AI 自动判断，无需用户记命令

| 需求场景 | 处理方式 | 示例 |
|----------|----------|------|
| **模糊需求**：有想法，不确定做哪些功能 | 先拆解 → 确认 → 逐个设计 | "我想做技能系统" |
| **明确功能**：知道要做什么 | 评估影响 → 直接开发 | "加一个角色收藏功能" |
| **已有设计，要写代码** | 查设计规格 → 生成代码 | "把对话气泡做出来" |
| **小改动**：改颜色、改文案 | 直接改代码，无需走流程 | "搭档背景色改深一点" |
| **Bug / 问题** | 定位 → 修复 → 回归验证 | "对话气泡不消失" |
| **查进度** | 读 TASKS/current.md 汇报 | "还有什么没做" |
| **页面复刻**（URL / 图片 / 外部项目） | 读 RECIPES/CLONE-PAGE.md 走 SOP | "照这个网站做" |
| **跨仓库边界**（auth、状态同步） | 先检查各端职责是否一致 | 多端项目同步 |
| **要研究方法论** | /distill 深度蒸馏 | "研究一下 Anthropic 的 long-running agent 实践" |
| **要写设计规格但已有产品 PRD** | /design 跳 Stage 2 | "按这个 PRD 出设计" |

## 3.3 引导模式

对复杂需求，AI 使用引导模式——评估当前状态，推荐完整流程，用户确认后逐步执行：

```
用户：我想重构记忆系统

AI：当前记忆系统的状况：关键词匹配召回，无语义检索，提取依赖 LLM。

    推荐流程：
    1. 确认目标（想解决什么问题？召回精度？性能？扩展性？）
    2. 技术方案评估（向量化 vs 改进关键词 vs 混合）
    3. 后端改动（service + infrastructure）
    4. 前端适配（如有 UI 变化）
    5. 测试验证

    先聊聊你想解决的核心问题？
```

## 3.4 流程配套机制

### 节奏控制（Kairos 应用）

- **静默阶段**：用户没明确推进时不主动开工——观察优先
- **主动阶段**：用户明确推进时，按 7 阶段全流程推进
- **快慢切换**：
  - 小改动 / Bug fix → 可合并 2-3 个阶段直接干
  - 大功能 / 复杂需求 → 严格走 7 阶段
  - 模糊探索 → 多花时间在 Stage 0-1，少写代码

### 阶段产物追踪

| 阶段 | 产出物 | 存放位置 |
|------|--------|----------|
| Stage 0 接收 | 意图书 | `docs/intent/{name}.md` |
| Stage 1 拆解 | 功能清单 | `TASKS/current.md` |
| Stage 2 规划 | PRD | `specs/product/{name}_prd.md` |
| Stage 3 设计 | 设计规格 | `specs/design/{name}_design.md` |
| Stage 4 构建 | 代码 + 测试 | `src/`, `test/` |
| Stage 5 审查 | Review 记录 | PR / MR 评论 |
| Stage 6 测试 | 测试报告 | `docs/test-reports/{date}.md` |
| Stage 7 交付 | Release / Changelog | `CHANGELOG.md`, `git tag` |

### 阶段门禁（Go/No-Go）

| 阶段 | Go 条件 | No-Go 处理 |
|------|---------|------------|
| 0→1 | 用户确认意图 | 回去澄清 |
| 1→2 | 用户确认拆解 | 重新拆解 |
| 2→3 | G0 通过 | 回去补 PRD |
| 3→4 | G1 通过 | 回去改设计 |
| 4→5 | G2 通过 | 回去修代码 |
| 5→6 | Review 通过 | 回去改 |
| 6→7 | G3 通过 | 回去修 |
| 7→下一迭代 | 上线无异常 | 进入下一轮 |

## 3.5 相关引用

- 详细 7 阶段 SOP → `docs/04-development-flow.md`
- 质量门控 → `docs/05-quality-gates.md`
- 会话协议 → `docs/06-session-protocol.md`
- Skills 总览 → `docs/12-skills-and-agents.md`
