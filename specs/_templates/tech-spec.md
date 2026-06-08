# {功能名} — 技术规格

> 使用本模板：复制到 `specs/tech/{name}_tech.md` 后填入实际内容。
> 必须与对应 PRD + 设计规格一致。

## 1. 架构概览

#### 1.1 模块定位

{这个模块在整个架构中的位置}

#### 1.2 整体设计

```
{用 ASCII 图 / Mermaid 描述架构}
例：

Client (Web / Mobile)
   ↓ HTTPS / WebSocket
API Gateway
   ↓
[本模块] Service
   ↓
Domain Model
   ↓
Repository
   ↓
Database (PostgreSQL / MongoDB)
```

#### 1.3 技术选型

| 维度 | 选型 | 原因 |
|------|------|------|
| 语言 | {xxx} | {为什么} |
| 框架 | {xxx} | {为什么} |
| 数据库 | {xxx} | {为什么} |
| 缓存 | {xxx} | {为什么} |
| 消息队列 | {xxx} | {为什么} |
| 第三方库 | {xxx} | {为什么} |

## 2. 模块划分

| 模块 | 职责 | 文件路径 |
|------|------|----------|
| Controller / Handler | 请求解析 + 响应 | {路径} |
| Service | 业务逻辑 | {路径} |
| Repository / DAO | 数据访问 | {路径} |
| Model / Entity | 数据模型 | {路径} |
| Util | 工具函数 | {路径} |

## 3. 数据模型

#### 3.1 数据库表 / 集合

```sql
-- 示例：PostgreSQL
CREATE TABLE {table_name} (
    id BIGSERIAL PRIMARY KEY,
    {field_1} VARCHAR(255) NOT NULL,
    {field_2} TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_{table_name}_{field} ON {table_name}({field});
```

#### 3.2 实体关系

```
{用 Mermaid / ASCII 描述 ER}
例：
User 1---N Order
Order N---1 Product
```

#### 3.3 关键字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| {field} | {type} | {描述、约束、索引} |

## 4. API / 接口契约

#### 4.1 新增端点

```
POST /api/v1/{resource}
Request:
{
    "field_1": "xxx",
    "field_2": 123
}

Response (200):
{
    "code": 0,
    "message": "success",
    "data": { ... }
}

Response (4xx/5xx):
{
    "code": {error_code},
    "message": "error message",
    "data": null
}
```

#### 4.2 修改端点

```
PUT /api/v1/{resource}/{id}
Request: { ... }
Response: { ... }
```

#### 4.3 错误码

| 错误码 | 含义 | HTTP Status |
|--------|------|-------------|
| 0 | 成功 | 200 |
| 1001 | 参数错误 | 400 |
| 1002 | 未授权 | 401 |
| 1003 | 无权限 | 403 |
| 1004 | 资源不存在 | 404 |
| 1005 | 内部错误 | 500 |

## 5. 依赖与配置

#### 5.1 第三方库

```yaml
# pubspec.yaml / package.json / go.mod
dependencies:
  {lib_name}: ^{version}
```

#### 5.2 环境变量

```bash
# .env.example
{KEY_1}=value
{KEY_2}=value
```

#### 5.3 配置文件

```json
// config.json
{
    "{section}": {
        "{key}": "{value}"
    }
}
```

## 6. 性能与可扩展性

- **并发量**：{预计 QPS}
- **响应时间**：{P50 / P95 / P99}
- **数据量**：{单表 / 总数据}
- **缓存策略**：{Redis 缓存 / CDN / 浏览器缓存}
- **数据库优化**：{索引 / 分区 / 读写分离}

## 7. 安全

- [ ] 输入校验（{前端 + 后端}）
- [ ] 权限控制（{RBAC / ABAC}）
- [ ] 敏感数据加密（{字段级 / 传输级}）
- [ ] 限流防刷（{令牌桶 / 滑动窗口}）
- [ ] 审计日志（{操作记录}）
- [ ] OWASP Top 10 防范

## 8. 风险与权衡

| 风险 | 概率 | 影响 | 应对 |
|------|------|------|------|
| {xxx} | 高/中/低 | 高/中/低 | {方案} |

## 9. 实施步骤

#### 9.1 准备

- [ ] 创建分支
- [ ] 拉规格
- [ ] 检查依赖

#### 9.2 实现

- [ ] 写接口契约
- [ ] 写 Handler
- [ ] 写 Service
- [ ] 写 Repository
- [ ] 写测试

#### 9.3 验证

- [ ] 单元测试
- [ ] 集成测试
- [ ] 手动验证
- [ ] 性能测试（如适用）
- [ ] 安全扫描

## 10. G2 自检清单

- [ ] 编译 / 构建无 error
- [ ] 测试覆盖核心逻辑
- [ ] 无硬编码魔法值
- [ ] 状态管理使用项目指定方案
- [ ] 错误正确传播，不静默吞掉
- [ ] 无引入新安全漏洞

## 11. 关联引用

- 产品规格：`specs/product/{name}_prd.md`
- 设计规格：`specs/design/{name}_design.md`
- 关联功能：TASKS/current.md F-xxx
- 相关迭代：ITERATIONS.md IT-xxx
- 决策记录：docs/adr/ADR-xxx.md
- SPEC.md（接口契约）：根目录 `SPEC.md`
