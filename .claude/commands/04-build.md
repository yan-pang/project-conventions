---
name: build
description: 按设计规格实现代码 + 测试
trigger:
  - "做出来"
  - "实现..."
  - "写代码"
  - "开始开发"
  - "build"
---

# /build — 实现代码

## 目标

把设计规格翻译成"能跑、能测、能上线"的代码。**代码 + 测试同步**。

## 何时触发

- `/design` 完成后，设计规格通过 G1
- 用户说"实现 X 功能"
- 用户说"开始写 X 的代码"

## 执行步骤

### Step 1: 拉取规格三件套

- `specs/product/{name}_prd.md`（PRD）
- `specs/design/{name}_design.md`（设计规格）
- `specs/tech/{name}_tech.md`（技术规格，如有）

如无技术规格，先用 `specs/_templates/tech-spec.md` 创建。

### Step 2: 准备

```bash
# 1. 创建功能分支
git checkout -b feature/IT-xxx-{slug}

# 2. 拉规格三件套
# 已在 Step 1 完成

# 3. 检查依赖
# 跑项目的基础检查：flutter analyze / go build / npm run build
# 确认环境就绪
```

### Step 3: 按技术栈实现

**前端（React / Vue / Web）**：
1. 写失败测试（jest / vitest）—— 红
2. 写最小实现让测试通过 —— 绿
3. 重构（不破坏测试）—— 优化
4. 跑全套测试 + lint
5. 跑构建（npm run build）确认产物 OK
6. 浏览器 / Storybook 手动验证

**后端（Go / Node / Python）**：
1. 写接口契约（OpenAPI / Proto / TypeScript 类型）
2. 写 Handler（仅做请求解析 + 响应）
3. 写 Service（业务逻辑）
4. 写 Repository（数据访问）
5. 写失败用例（无 DB / 无网络 / 异常输入）
6. 跑 go build / npm run build / pytest
7. 手动 curl / Postman 验证核心路径

**移动端（Flutter / RN / Native）**：
1. 写 Widget/View 失败测试
2. 写 View 层（UI）
3. 写 ViewModel/Provider/Controller（状态）
4. 接 Service/Repository（业务/数据）
5. iOS + Android 双平台跑通
6. 性能 profile（启动 <2s、滚动 60fps、内存不暴涨）

**AI 集成项目**：
1. 写 Prompt 模板 + 边界用例
2. 写 Provider 抽象（隔离具体模型）
3. 写 Context Engine 管线
4. 写评测用例（典型 query + 期望行为）
5. 跑评测，确认 ≥ 阈值
6. 降级 / 兜底（rate limit / token 超限 / 异常响应）

### Step 4: 验证清单

| 验证项 | 工具/方式 | 通过标准 |
|--------|-----------|----------|
| 类型检查 | tsc / flutter analyze | 0 error |
| Lint | ESLint / golangci-lint | 0 error / 0 warning |
| 单元测试 | jest / go test / flutter test | 100% 通过 |
| 集成测试 | API 端到端 | 100% 通过 |
| 构建产物 | npm run build / go build | 成功 |
| 安全扫描 | npm audit / gosec | 无高危漏洞 |
| 手动验证 | 浏览器 / 真机 / Postman | 核心路径走通 |

### Step 5: G2 自检

走 `docs/05-quality-gates.md` 第 5.3 节 G2 清单。

### Step 6: 更新文档（如有 API 变更）

- 更新 `SPEC.md`（接口契约）
- 更新 `README.md`（如功能对用户可见）
- 更新 ADR（如有架构决策变更）—— `docs/adr/ADR-xxx.md`

### Step 7: 更新 TASKS + ITERATIONS

`TASKS/current.md`：
- F-xxx 状态 → "开发中" → "已完成"（待 Review）
- "最近动态"追加 IT 记录

`ITERATIONS.md`：追加 IT-xxx 记录：

```markdown
### IT-xxx | {一句话标题} | {日期}

- **类型**：feat / fix / refactor / docs / test / chore
- **关联功能**：#F-xxx {功能名}
- **改动范围**：{涉及的模块/目录}
- **改动说明**：
  - {改动点 1}
  - {改动点 2}
- **验证状态**：通过 / 不适用 + 验证方式
- **Git Commit**：{待回填}
- **下一步**：{建议}
```

### Step 8: 准备 commit

```bash
git add .
git status  # 确认改动范围
```

### Step 9: 汇报

输出格式：

```
🔨 实现完成

新增 / 修改：
  - {文件 1}
  - {文件 2}
  - {测试文件}

验证结果：
  - 类型检查：✅
  - Lint：✅
  - 单元测试：{N} 个，新增 {M} 个
  - 构建：✅

下一步：git commit + push（按 /ship 流程或手动）
```

## 输入
- 设计规格 + PRD
- 现有代码库

## 输出
- 源码（含测试）
- TASKS / ITERATIONS 更新
- 文档更新（API / SPEC / README）

## 检查清单
- [ ] 编译 / 构建无 error
- [ ] 测试覆盖核心逻辑且全部通过
- [ ] 无硬编码魔法值
- [ ] 状态管理使用项目指定方案
- [ ] 错误正确传播
- [ ] 无引入新安全漏洞
- [ ] TASKS / ITERATIONS 同步更新
- [ ] commit 准备就绪

## 退出条件
- G2 通过
- 测试全部通过
- 准备 commit

## 反模式
- ❌ 不写测试直接提交 → ✅ 必带测试
- ❌ 顺手"优化"邻近代码 → ✅ 严格最小改动
- ❌ 一个 commit 塞所有改动 → ✅ 按功能点拆 commit
- ❌ 在 main / dev 直接提交 → ✅ 走功能分支
- ❌ 静默吞错 → ✅ 错误必须传播
- ❌ 硬编码敏感信息 → ✅ 走环境变量

## 引用
- 7 阶段 SOP：`docs/04-development-flow.md` 第 4.6 节
- 质量门控 G2：`docs/05-quality-gates.md` 第 5.3 节
- 编码规范：`docs/09-coding-conventions.md`
- Git 规范：`docs/08-git-and-commits.md`
- Karpathy 四准则：`docs/01-role-and-principles.md` 第 1.3 节
