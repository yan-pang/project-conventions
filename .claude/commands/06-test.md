---
name: test
description: 多平台 / 多层次测试验证
trigger:
  - "测试..."
  - "验证..."
  - "跑一下"
  - "test"
  - "自动化测试"
  - "手动验证"
---

# /test — 多平台测试验证

## 目标

在真实环境中验证功能**正确、可用、稳健、可发布**。

## 何时触发

- `/review` 通过后，代码已合并
- 用户说"跑一下测试"
- 用户说"验证 X 功能"

## 执行步骤

### Step 1: 确认测试范围

- 新功能（走全部 7 个层次）
- Bug 修复（重点回归）
- 重构（重点回归 + 性能对比）
- 性能优化（重点性能测试）

### Step 2: 跑自动化测试

#### 单元测试
```bash
# Flutter
flutter test

# Go
go test ./...

# Node/React
npm run test

# Python
pytest
```

通过标准：
- 100% 通过
- 覆盖率 ≥ 80%（核心模块）
- 无 skip（除非显式说明）

#### 集成测试
```bash
# API 端到端
go test ./integration/...
# 或
npm run test:e2e
```

#### E2E 测试
```bash
# Web
npm run test:e2e  # Cypress / Playwright

# Mobile
detox test
# 或
flutter test integration_test/
```

### Step 3: 多平台编译验证

| 平台 | 命令 |
|------|------|
| iOS | `flutter build ios` / `xcodebuild` |
| Android | `flutter build apk` / `gradle build` |
| Web | `npm run build` |
| Desktop | `flutter build macos` / `electron build` |
| Backend | `go build` / `npm run build` |

通过标准：所有目标平台编译成功。

### Step 4: 手动冒烟测试

按关键路径走一遍真实环境：

- [ ] 启动 / 登录 / 主流程
- [ ] 新功能的核心交互
- [ ] 边界场景（空 / 异常 / 极端）
- [ ] 性能基线（启动 < 2s / 接口 < 200ms / 60fps）

### Step 5: 性能测试（如适用）

| 项 | 工具 | 指标 |
|----|------|------|
| 接口响应 | k6 / ab | P50 / P95 / P99 |
| 启动时间 | Xcode / Android Studio Profiler | 冷启动 < 2s |
| 渲染帧率 | Flutter DevTools / Chrome DevTools | 60fps |
| 内存 | Profiler | 无泄漏 |
| 包大小 | 平台工具 | < 阈值 |

### Step 6: 安全扫描

```bash
# JS/TS
npm audit
# 或
npx snyk test

# Python
pip-audit

# Go
go list -m all | nancy
# 或
gosec ./...

# 依赖漏洞
snyk test
```

通过标准：无高危漏洞。

### Step 7: 兼容性测试（视产品）

- 移动端：iOS 多版本 + Android 多版本矩阵
- Web：Chrome / Safari / Firefox / Edge
- Desktop：macOS / Windows / Linux

### Step 8: 写测试报告

存到 `docs/test-reports/{date}.md`：

```markdown
# {日期} 测试报告

## 范围
{测了什么}

## 结果

| 层次 | 通过 | 失败 | 跳过 | 覆盖率 |
|------|------|------|------|--------|
| 单元测试 | {N} | {N} | {N} | {%} |
| 集成测试 | {N} | {N} | {N} | - |
| E2E 测试 | {N} | {N} | {N} | - |
| 手动冒烟 | ✅ | - | - | - |
| 性能 | ✅ | - | - | 达标 |
| 安全 | ✅ | - | - | 0 高危 |

## 平台编译

| 平台 | 状态 |
|------|------|
| iOS | ✅ |
| Android | ✅ |
| Web | ✅ |

## Bug 列表

### 已修
- {bug 1}

### 已知问题
- {bug 1：影响、是否阻塞}

## G3 评估
- ✅ 通过，可进入 /ship
- ⚠️ 需修 {N} 个 P1
- ❌ 不通过，需回到 /build
```

### Step 9: 更新 TASKS

`TASKS/current.md` 中 F-xxx 状态确认（如已完成则保持 "已完成"）。

## 输入
- 已合并的代码
- 关联的 PRD / 设计规格

## 输出
- 测试报告：`docs/test-reports/{date}.md`
- `TASKS/current.md` 更新

## 检查清单
- [ ] 单元测试全部通过
- [ ] 集成测试全部通过
- [ ] E2E 测试通过
- [ ] 多平台编译成功
- [ ] 手动冒烟通过
- [ ] 性能达标
- [ ] 无高危安全漏洞
- [ ] 测试报告已写

## 退出条件
- G3 通过
- 测试报告已写
- 进入 Stage 7 准备（/ship）

## 反模式
- ❌ 只测 happy path → ✅ 必测空 / 异常 / 极端
- ❌ 跳过性能测试 → ✅ 性能是体验的一部分
- ❌ 自动化测试通过就当线上 OK → ✅ 必走真实环境冒烟
- ❌ 跳过多平台验证 → ✅ 跨端产品必走

## 引用
- 7 阶段 SOP：`docs/04-development-flow.md` 第 4.8 节
- 质量门控 G3：`docs/05-quality-gates.md` 第 5.4 节
- 编码规范（测试）：`docs/09-coding-conventions.md` 第 9.9 节
