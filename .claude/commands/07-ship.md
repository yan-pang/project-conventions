---
name: ship
description: 发布交付（版本号 / Changelog / 部署 / 监控）
trigger:
  - "准备发布"
  - "打包..."
  - "上线"
  - "发布"
  - "ship"
  - "部署"
---

# /ship — 发布交付

## 目标

把验证通过的功能**安全、稳定、可追溯**地送到用户手上。

## 何时触发

- `/test` 通过，G3 自检全绿
- 用户说"准备发布"
- 用户说"打包 X"

## 执行步骤

### Step 1: 确认 G3 通过

- 读最近一次 `docs/test-reports/{date}.md`
- 确认无 P0 / P1 未修 Bug
- 确认性能 / 安全 / 兼容性达标

### Step 2: 准备发布材料

#### 版本号（semver）

按 semver 规则：`v{主}.{次}.{修订}`

- **主版本**：不兼容的 API 变更
- **次版本**：向后兼容的功能新增
- **修订号**：向后兼容的问题修复

#### Changelog

`CHANGELOG.md` 新增条目：

```markdown
## [{版本号}] - {日期}

### Added
- {新功能 1}
- {新功能 2}

### Changed
- {变更 1}

### Fixed
- {修复 1}

### Removed
- {废弃 1}
```

#### Release Notes（用户视角）

`docs/releases/{version}.md`：

```markdown
# {产品名} v{版本号} 发布

## 这次更新了什么？

### 新功能
- ✨ {功能 1：一句话说清用户能做什么}

### 改进
- 🚀 {改进 1}

### 修复
- 🐛 {修复 1}

## 升级指南
{如有破坏性变更，列出升级步骤}
```

### Step 3: 打 tag

```bash
git tag -a v{版本号} -m "Release v{版本号}: {一句话}"
git push origin v{版本号}
```

### Step 4: 合并到主干

```bash
# dev → main 模式
git checkout main
git merge dev
git push origin main

# 或 main + 功能分支模式
git checkout main
git merge --no-ff feature/IT-xxx-{slug}
git push origin main
```

### Step 5: 打包 / 构建

| 平台 | 命令 |
|------|------|
| iOS | `flutter build ipa` / `xcodebuild archive` |
| Android | `flutter build apk --release` / `gradle bundleRelease` |
| Web | `npm run build` → 静态资源 |
| macOS | `flutter build macos` / `electron-builder --mac` |
| Windows | `flutter build windows` / `electron-builder --win` |
| Linux | `flutter build linux` / `electron-builder --linux` |
| Docker | `docker build` / `docker push` |
| Backend | `go build` → 二进制 / `docker build` |

### Step 6: 部署

按部署策略选择：

| 策略 | 适用 | 风险 |
|------|------|------|
| **全量发布** | 小版本、Bug fix | 中 |
| **灰度发布** | 新功能、大版本 | 低 |
| **蓝绿部署** | 后端服务 | 极低 |
| **Feature Flag** | 实验性功能 | 低 |
| **金丝雀** | 关键服务 | 低 |

```bash
# 部署命令（项目特定）
kubectl apply -f deploy/
# 或
docker-compose up -d
# 或
./scripts/deploy.sh production
```

### Step 7: 配置监控

- [ ] 错误率告警（< 0.1%）
- [ ] 性能告警（启动 / 帧率 / 接口）
- [ ] 业务指标告警
- [ ] 用户反馈通道
- [ ] 日志聚合

### Step 8: 准备回滚

**回滚预案**：

```bash
# 代码回滚
git revert <commit-hash>
# 或
git checkout v{上一稳定版本}

# 部署回滚
kubectl rollout undo deployment/{name}
# 或
docker-compose down && docker-compose up -d --force-recreate
```

**回滚触发条件**：
- 错误率 > 1%
- 启动崩溃率 > 5%
- 核心功能不可用
- P0 安全漏洞

**回滚时限**：5 分钟内

### Step 9: 通知

- [ ] 团队内部（Slack / 飞书 / 邮件）
- [ ] 用户（公告 / Release Notes）
- [ ] 文档（CHANGELOG / README / API 文档）

### Step 10: 更新 TASKS + ITERATIONS

`TASKS/current.md`：
- F-xxx 状态 → "已完成"
- "最近动态"追加 IT 记录
- 写"本次更新"

`ITERATIONS.md`：
- IT-xxx 记录中 Git Commit 字段回填 hash
- 添加"上线时间"和"部署版本"字段

### Step 11: 复盘（可选）

存到 `docs/retrospectives/{date}.md`：

```markdown
# {日期} 发布复盘

## 发布信息
- 版本：v{xxx}
- 上线时间：{datetime}
- 部署策略：{灰度/全量}
- 影响用户：{N}

## 做得好的
- {xxx}

## 做得不好的
- {xxx}

## 改进建议
- {xxx}

## 下一个迭代方向
- {xxx}
```

### Step 12: 汇报

输出格式：

```
🚀 发布完成

版本：v{xxx}
策略：{全量 / 灰度 / 蓝绿}
上线时间：{datetime}
监控：已配置
回滚预案：就绪

下一步：
- {建议监控 24h 关键指标}
- {建议下一个迭代方向}
```

## 输入
- G3 通过的测试报告
- 当前版本号
- 发布策略

## 输出
- `CHANGELOG.md` 更新
- `docs/releases/{version}.md` 创建
- git tag
- 部署产物
- 监控配置
- 通知发出
- `TASKS/current.md` + `ITERATIONS.md` 更新

## 检查清单
- [ ] G3 确认通过
- [ ] 版本号按 semver
- [ ] Changelog 已更新
- [ ] Release Notes 已写
- [ ] git tag 已打
- [ ] 合并到主干
- [ ] 部署成功
- [ ] 监控告警已配置
- [ ] 回滚预案已就绪
- [ ] 团队 / 用户已通知
- [ ] TASKS / ITERATIONS 同步更新

## 退出条件
- 部署成功
- 监控无异常
- 上线 24 小时核心指标稳定

## 反模式
- ❌ 周末 / 深夜上线 → ✅ 业务低峰期
- ❌ 没有回滚方案 → ✅ 必留退路
- ❌ 上线后无人盯 → ✅ 至少 24h 监控
- ❌ 跳过 Changelog → ✅ 文档与代码同等重要
- ❌ 主版本直接跳（如 v1 直接到 v3） → ✅ 显式说明原因
- ❌ 通知缺失 → ✅ 团队 / 用户 / 文档三处都通知

## 引用
- 7 阶段 SOP：`docs/04-development-flow.md` 第 4.9 节
- 质量门控 G3：`docs/05-quality-gates.md` 第 5.4 节
- Git 规范：`docs/08-git-and-commits.md`
- 部署策略：`docs/10-platform-and-multientity.md`
