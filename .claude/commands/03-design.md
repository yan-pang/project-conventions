---
name: design
description: 为功能写设计规格（UI/UX）
trigger:
  - "设计一下..."
  - "界面应该..."
  - "交互"
  - "画个原型"
  - "写设计规格"
---

# /design — 写设计规格

## 目标

把产品规格翻译成"用户能看见、能用上"的视觉与交互规格。产出可被 `/build` 阶段直接对照实现的设计稿。

## 何时触发

- `/plan` 完成后，PRD 通过 G0
- 用户说"帮我设计 X 界面"
- 用户说"出 X 的设计稿"

## 执行步骤

### Step 1: 拉取 PRD

- 读 `specs/product/{name}_prd.md`
- 重点关注：用户故事、功能需求、边界与异常、平台差异

### Step 2: 选模板

复制 `specs/_templates/design-spec.md` 到 `specs/design/{name}_design.md`。

### Step 3: 填入内容

按设计规格模板逐节填入：

| 节 | 内容 | 输出 |
|----|------|------|
| 1. 设计目标 | 核心目标 + 设计原则 + 与产品定位的一致性 | 段落 |
| 2. 关键页面 / 状态 | 正常 / 异常 / 边界 / 加载 / 空 | 列表 |
| 3. 视觉系统 | 色彩 Token / 字体 / 间距 / 圆角 / 阴影 | 表格 |
| 4. 交互细节 | 动效 / 反馈 / 手势 | 列表 |
| 5. 组件清单 | 复用已有 / 新建 | 表格 |
| 6. 无障碍 | 触控目标 / 对比度 / 键盘 / 屏幕阅读器 | 清单 |
| 7. 设计反模式自查 | 7 项 | 清单 |
| 8. 变体对比 | 2-3 个变体 | 表格 |

### Step 4: 关键页面原型

为每个关键页面：
- **正常态**：标注布局、组件、信息层级
- **交互态**：hover / press / focus / disabled
- **异常态**：空 / 加载 / 错误

**推荐使用 AskUserQuestion 提供 2-3 个变体**（保守 / 平衡 / 新颖），让用户选。

### Step 5: 视觉走查 checklist

| 项 | 标准 |
|----|------|
| 核心元素主角化 | 面积占比 > 50% / 视觉焦点 |
| 色彩用 Token | 不硬编码色值 |
| 间距用网格 | 4pt / 8pt 基准 |
| 触控目标 | ≥ 44×44px |
| 对比度 | ≥ 4.5:1（正文） |
| 字体 | 品牌字体，非系统默认 |
| 无装饰堆砌 | 无大面积渐变、无 emoji 装饰 |

### Step 6: G1 自检

走 `docs/05-quality-gates.md` 第 5.2 节 G1 清单。

### Step 7: 产出物落盘

- `specs/design/{name}_design.md`（创建）
- 设计稿（图片 / Figma 链接）—— 嵌入或附路径
- `docs/visual-walkthrough/{name}.md`（如有视觉走查 checklist）

### Step 8: 更新 TASKS

`TASKS/current.md` 中 F-xxx 状态 → "设计中" → "待开发"。

"最近动态"追加：
```
| {日期} | IT-xxx | 写设计规格：{feature} | G1 通过 |
```

### Step 9: 汇报

输出格式：

```
🎨 设计规格完成：specs/design/{name}_design.md

设计规模：
  - 关键页面：{N} 个
  - 变体：{M} 套
  - 视觉 Token：{覆盖} 项

G1 自检：{通过 / 待修}
下一步：走 /build 实现代码

是否同意此设计？需要调整哪里？
```

## 输入
- PRD（来自 specs/product/{name}_prd.md）
- 用户对视觉的偏好（如有）

## 输出
- `specs/design/{name}_design.md`（创建）
- 设计稿 / 走查 checklist
- `TASKS/current.md` 更新

## 检查清单
- [ ] 设计规格文件已创建
- [ ] 关键页面已覆盖（正常 + 异常 + 边界）
- [ ] 视觉系统引用 Token
- [ ] 无障碍清单已走
- [ ] 反模式自查已走
- [ ] 变体对比已提供（如适用）
- [ ] G1 自检通过
- [ ] 用户 / 设计师审阅通过

## 退出条件
- G1 通过
- 用户审阅通过
- 进入 Stage 4 准备（/build）

## 反模式
- ❌ 设计稿只画 happy path → ✅ 异常态同样画
- ❌ 直接套"通用模板" → ✅ 匹配产品视觉语言
- ❌ AI 凭想象补填充文案 → ✅ 留空或与用户确认
- ❌ 套用烂俗字体（Inter / Roboto） → ✅ 用品牌字体

## 引用
- 7 阶段 SOP：`docs/04-development-flow.md` 第 4.5 节
- 质量门控 G1：`docs/05-quality-gates.md` 第 5.2 节
- 设计模板：`specs/_templates/design-spec.md`
- 设计系统（项目内）：`docs/design-system.md`（如有）
