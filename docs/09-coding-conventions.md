# 09. 编码约定

> 跨技术栈通用的编码原则。**语言特定的约定**（Go、TypeScript、Python 等）按需补 specs/tech/{name}_tech.md。

## 9.1 通用原则

- **DRY（不过度）**——为 3+ 次重复才抽象；不要为单次使用做抽象
- **KISS**——能用简单方案就别过度设计
- **YAGNI**——不写"以后可能用到"的代码
- **单一职责**——每个模块/类/函数只做一件事
- **可读性优先**——六个月后自己/他人能 30 秒内读懂
- **明确优于隐式**——命名/接口/类型要清晰，不靠注释猜

## 9.2 命名规范（按主流语言）

| 元素 | 规范 | 示例 |
|------|------|------|
| 文件名 | `snake_case` | `companion_view.dart` / `user_service.py` |
| 类名 | `PascalCase` | `CompanionView` / `UserService` |
| 变量 / 方法 | `camelCase` | `onTapCompanion` / `getUserById` |
| 常量 | `lowerCamelCase` 或 `SCREAMING_SNAKE` | `defaultAnimationDuration` / `MAX_RETRY_COUNT` |
| 数据库表 | `snake_case` 复数 | `users` / `order_items` |
| API 路径 | `kebab-case` 复数 | `/api/v1/order-items` |
| React 组件 | `PascalCase` + `.tsx` | `UserCard.tsx` |
| React Hook | `use` 前缀 + `camelCase` | `useUserData` |
| 布尔变量 | `is` / `has` / `can` 前缀 | `isActive` / `hasPermission` |
| 私有字段 | `_` 前缀（TS/JS）或 `m_`（C++） | `_internal` / `m_state` |

## 9.3 状态管理

- **全局状态**：用项目指定方案（Riverpod / Zustand / Redux / Pinia）
- **功能级状态**：各 feature 内部的 Provider / Notifier / Store
- **不在 Widget 中直接操作业务逻辑**（前端）
- **不混用多种状态管理**（同一项目内）

## 9.4 错误处理

- **不吞错误**——逐层返回带上下文的 error
- **关键路径有兜底**——空数据 / 网络失败 / 超时
- **用户可感知的错误**：友好提示 + 恢复路径
- **内部错误**：日志记录 + 错误码
- **统一响应格式**——如 `pkg/response`，不混用 `gin.H`

```go
// 正确示例
if err != nil {
    return fmt.Errorf("failed to query user %s: %w", userID, err)
}

// 错误示例
if err != nil {
    // 静默吞掉
}
```

## 9.5 注释与文档

- **注释解释"为什么"**，不解释"做什么"（代码本身就是做什么）
- **公共 API / 复杂算法 / 业务规则**必须有注释
- **模块/文件顶部**一句话说明职责
- **关键决策**记录在 ADR（架构决策记录）文件中
- **TODO 标记**带上负责人和日期：`// TODO(wangjq, 2026-06-15): 重构为 Provider 抽象`

## 9.6 安全规范

- **OWASP Top 10 必须防范**：注入、XSS、CSRF、敏感数据泄露、访问控制失效等
- **不硬编码密钥**——用环境变量 / Secrets 管理
- **不提交 `.env`**——提交 `.env.example`
- **输入校验**——所有外部输入必须校验
- **SQL 注入**——用参数化查询，不用字符串拼接
- **HTTPS**——生产环境强制
- **依赖审计**——定期 `npm audit` / `pip-audit` / `go list -m all | nancy`
- **敏感日志**——不打印密码、token、个人信息

## 9.7 性能原则

- **延迟加载**——大文件 / 大数据按需加载
- **缓存**——合理使用（不滥用），失效策略清晰
- **避免 N+1 查询**——批量查询优于循环单查
- **分页 / 游标**——列表必分页，不一次性加载
- **数据库索引**——查询字段必加索引，慢查询必优化
- **前端性能**——图片懒加载、代码分割、虚拟列表

## 9.8 国际化与本地化

- **不硬编码字符串**——走 i18n 资源文件
- **不硬编码日期 / 数字格式**——走 i18n 库
- **RTL 支持**——如有阿拉伯语 / 希伯来语用户

## 9.9 测试规范

- **核心逻辑必测**——覆盖率 ≥ 80%（核心模块）
- **测试命名**——`describe_函数_输入_期望输出` 风格
- **不只测 happy path**——必测空 / 异常 / 极端 / 边界
- **测试独立**——不依赖外部服务（用 mock / fixture）
- **测试稳定**——不依赖时序 / 网络 / 文件系统状态
- **测试快速**——单元测试 < 1s / 全套 < 5min

## 9.10 依赖管理

- **lockfile 必须提交**（package-lock.json / go.sum / pubspec.lock / requirements.txt）
- **依赖必选稳定版本**——不用 `latest` / `*` 模糊版本
- **依赖必审**——引入新库前评估：维护活跃度、安全性、bundle 体积
- **废弃依赖及时清理**——每季度 review 一次

---

## 9.11 相关引用

- 质量门控 → `docs/05-quality-gates.md`
- 反模式 → `docs/13-anti-patterns.md`
- 硬规则 → `docs/15-hard-rules.md`
