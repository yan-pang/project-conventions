# {产品名称} — 项目主控规范

> 本文件是项目主控规范。新项目应复制 `通用项目规范/CLAUDE.md` 后替换占位符。
> 本文件由 4 部分组成：角色原则 / 项目概览 / 工作流 / 引用索引。

## 一、角色与原则

{本项目是产品搭档还是技术搭档？补充 `docs/01-role-and-principles.md` 中未覆盖的部分}

## 二、项目概览

| 项 | 值 |
|----|-----|
| 产品名称 | {中文名} / {英文名} |
| Slogan | {一句话} |
| 技术栈 | {框架 / 语言 / 关键库} |
| V1 平台 | {iOS / Android / Web / Desktop} |
| V2 平台 | {待扩展} |
| AI 后端 | {云端模型 / Provider 抽象} |
| 核心定位 | {产品 / 技术差异化} |
| 参考项目 | {3-5 个参考实现} |

## 三、核心目录结构

```
{项目名}/
├── CLAUDE.md                       # 本文件
├── PROJECT_CONTEXT.md              # 项目级上下文
├── SPEC.md                         # 接口契约（如有）
├── TASKS/
│   └── current.md                 # 当前任务
├── ITERATIONS.md                   # 迭代日志
├── docs/                           # 详细规范（按需）
├── .claude/
│   ├── commands/                   # Slash Commands
│   └── agents/                     # Agent 路由
├── specs/
│   ├── product/                    # PRD
│   ├── design/                     # 设计规格
│   ├── tech/                       # 技术规格
│   └── _templates/                 # 模板
├── {源码目录}/
└── test/
```

## 四、工作流——7 阶段循环

```
模糊需求 → /breakdown → /plan → /design → /build → /review → /test → /ship
                                                                            ↓
                                          自动更新 TASKS/current.md ← ← ← ← ←
```

详见 `docs/03-workflow-overview.md` 和 `docs/04-development-flow.md`。

## ��、路由规则

| 需求场景 | AI 处理方式 |
|----------|--------------|
| 模糊需求 | 先 /breakdown → 确认 → 逐个设计 |
| 明确功能 | 评估影响 → 直接开发 |
| 已有设计 | 查设计规格 → 生成代码 |
| 小改动 | 直接改 |
| Bug | 定位 → 修复 → 回归验证 |
| 查进度 | 读 TASKS/current.md |

## 六、引用索引

- 详细规范：`docs/`
- Skills：`.claude/commands/`
- Agents：`.claude/agents/`
- 规格模板：`specs/_templates/`
- 任务追踪：`TASKS/current.md`
- 迭代日志：`ITERATIONS.md`

---

**最后更新**：{日期} · **版本**：v{x.y.z}
