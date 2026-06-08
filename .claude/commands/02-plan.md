---
name: plan
description: 为功能点写产品规格（PRD）
trigger:
  - "我想做..."
  - "需要规划..."
  - "新功能"
  - "写PRD"
  - "做规划"
  - "分析一下这个功能"
---

# /plan — 写产品规格（PRD）

## 目标

把功能点翻译成"可验证的产品规格"——有用户故事、功能/非功能需求、业务规则、边界条件、平台差异、范围外。

## 何时触发

- `/breakdown` 完成后，下一步是规划
- 用户说"我要做 X，先写个 PRD"
- 用户说"帮我规划一下 X 功能"

## 执行步骤

### Step 1: 拉取功能点信息

- 从 `TASKS/current.md` 读待规划的功能 F-xxx
- 读 `docs/intent/{feature}_intent.md`（如有）
- 如无则引导用户用 1-2 句话说清需求

### Step 2: 选模板

复制 `specs/_templates/product-prd.md` 到 `specs/product/{name}_prd.md`。

### Step 3: 填入内容

按 PRD 模板逐节填入：

| 节 | 内容 | 输出 |
|----|------|------|
| 1. 目标与背景 | 解决什么问题、为什么做、不做会怎样 | 一段话 |
| 2. 用户故事 | UC-001..N | 每条独立 |
| 3. 功能需求 | FR-001..N + 验收标准 | 每条独立 |
| 4. 非功能需求 | NFR 性能/安全/可用/可维护 | 量化指标 |
| 5. 业务规则 | RUL-001..N | 强制规则 |
| 6. 边界与异常 | 空/加载/异常/极端 | 每种状态 |
| 7. 平台差异 | iOS/Android/Web/Desktop | 各自说明 |
| 8. 数据/API 变更 | 新增/修改/废弃 | 具体列表 |
| 9. 范围外 | In/Out/Defer | 显式声明 |
| 10. 风险与依赖 | 风险/依赖 | 标注 |

### Step 4: G0 自检

走 `docs/05-quality-gates.md` 第 5.1 节 G0 清单：

- [ ] 所有需求有可验证的验收标准
- [ ] 数据 / API 变更已明确
- [ ] 平台差异已标注
- [ ] 范围外已声明
- [ ] 不与已确认决策冲突

### Step 5: 编码分配与锁定

按 `docs/14-templates-and-recipes.md` 的编码规范分配：
- FR-xxx（功能需求）
- NFR-xxx（非功能需求）
- UC-xxx（用例）
- RUL-xxx（业务规则）
- ADR-xxx（架构决策，如有）

**编码锁定**：一经分配，含义不改。需求变更时废弃旧编码、分配新编码。

### Step 6: 更新 TASKS

`TASKS/current.md` 中 F-xxx 状态从 "未规划" → "需求中" → "设计中"（待 /design 完成后）。

"最近动态"追加：
```
| {日期} | IT-xxx | 写 PRD：{feature} | 产出 {N} FR / {M} NFR |
```

### Step 7: 同步 SPEC.md（如有 API 变更）

如 PRD 涉及 API 变更，同步更新项目根目录的 `SPEC.md`：
- 新增 / 修改 / 废弃的端点
- 请求 / 响应格式
- 错误码

### Step 8: 汇报

输出格式：

```
📝 PRD 完成：specs/product/{name}_prd.md

需求规模：
  - 用户故事：{N} 条
  - 功能需求：{N} 条
  - 非功能需求：{N} 条
  - 业务规则：{N} 条

G0 自检：{通过 / 待修}
下一步：走 /design 写设计规格

是否同意？需要调整哪里？
```

## 输入
- 功能点（来自 TASKS F-xxx）
- 用户补充信息

## 输出
- `specs/product/{name}_prd.md`（新建）
- `SPEC.md` 更新（如适用）
- `TASKS/current.md` 更新

## 检查清单
- [ ] PRD 文件已创建
- [ ] G0 自检通过
- [ ] TASKS 状态已更新
- [ ] SPEC.md 已同步（如有 API 变更）
- [ ] 用户审阅通过

## 退出条件
- G0 通过
- 用户审阅通过
- 进入 Stage 3 准备（/design）

## 反模式
- ❌ PRD 写成"用户友好"散文 → ✅ 结构化、可勾选
- ❌ 验收标准模糊（"快"、"好用"） → ✅ 量化
- ❌ 跳过 G0 直接开发 → ✅ G0 是必须门
- ❌ 范围蔓延到 V2 → ✅ 显式声明 Defer

## 引用
- 7 阶段 SOP：`docs/04-development-flow.md` 第 4.4 节
- 质量门控 G0：`docs/05-quality-gates.md` 第 5.1 节
- PRD 模板：`specs/_templates/product-prd.md`
- 编码规范：`docs/14-templates-and-recipes.md`
