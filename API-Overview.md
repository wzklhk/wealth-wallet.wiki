# HTTP API 总览与通用约定

Wealth Wallet 的 Python（FastAPI）与 Node.js（Fastify）后端对外提供完全一致的 RESTful HTTP API，统一遵守 [`shared/contracts/openapi.json`](https://github.com/wzklhk/wealth-wallet/blob/main/shared/contracts/openapi.json) 基线，覆盖 **41 条路径、58 个方法与路径组合**。

- **API 前缀**：`/api`（默认服务监听 `http://127.0.0.1:8000/api`，前端独立代理同源 `/api`）
- **在线交互文档**：服务启动后可直接访问后端 `/docs`（Swagger UI）与 `/openapi.json`

---

## 1. 认证、会话与同源安全头

### 会话 Cookie
- 通过 `POST /api/auth/login` 登录成功后，服务端下发 `wealth_session` Cookie：
  - `HttpOnly`、`SameSite=Strict`、`Path=/`、有效期 **7 天**；
  - `APP_ENV=server` 时自动开启 `Secure`，须经 HTTPS 访问；
  - 服务端数据库仅保存令牌的 SHA-256 摘要，修改密码或账号被禁用时自动吊销关联会话。
- 公开免登录端点仅 5 个：`GET /api/health`、`GET /api/auth/status`、`POST /api/auth/login`、`POST /api/auth/logout`、`GET /api/currencies/names`。其余所有端点均需有效登录会话。

### 写请求 CSRF 防护头
- 所有针对 `/api/*` 的写请求（**`POST`、`PUT`、`PATCH`、`DELETE`**，含登录与登出）**必须携带请求头**：
  ```http
  X-Wealth-Request: 1
  ```
- 缺失或值不为 `1` 时，中间件直接返回 `403 Forbidden`。

### 统一安全响应头
所有 API 响应自动附加：
```http
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
Cache-Control: no-store
```

---

## 2. 权限模型（RBAC）

| 权限级别 | 标识 | 适用范围 |
| --- | --- | --- |
| **公开（Public）** | `Public` | 健康检查、登录状态、登录/登出、币种名称表 |
| **已登录用户（User）** | `Auth` | 个人资料、密码、语言、新建账本、手动/联网查汇率、本人分析模板、查看/导出有权限的账本 |
| **账本查看者（Viewer）** | `VIEWER` | 只读查询所属账本及其账户、快照、财务记录、报表与导出 |
| **账本编辑者（Editor）** | `EDITOR` | `VIEWER` 全部权限 + 读写账户、归档/删除账户、读写/删除快照与财务记录、导入到该账本 |
| **账本所有者（Owner）** | `OWNER` | `EDITOR` 全部权限 + 编辑/归档/删除账本、管理本账本成员及其角色 |
| **系统管理员（Admin）** | `Admin` | 用户管理与批量账本授权、修正已有共享汇率、批量导入共享汇率、跨账本读写删任意快照、SQLite 全量备份 |

> 不可见的资源（用户无权访问的账本、账户、快照或财务记录）统一返回 **`404`**，避免暴露资源 ID 存在性。

---

## 3. 状态码、错误格式与数据约定

### HTTP 状态码约定
- `200 OK`：查询、更新、归档、批量快照提交/预览、导入预览/提交、导出
- `201 Created`：创建用户、账本、账户、单笔快照、汇率、财务记录
- `204 No Content`：登出、修改语言/密码、更新用户账本授权、删除资源（账本/账户/成员/快照/财务记录）
- `400 Bad Request`：业务校验失败（如修改密码时原密码错误）
- `401 Unauthorized`：未登录、会话过期或登录凭证无效
- `403 Forbidden`：缺少 `X-Wealth-Request: 1` 头或角色权限不足
- `404 Not Found`：资源不存在或当前用户无访问权限
- `409 Conflict`：唯一键/业务状态冲突（如重名用户、归档非零账户未确认、覆盖快照未确认、模板 `revision` 过期、撤权最后一位账本所有者）
- `413 Payload Too Large`：上传文件超过 5 MB 限制
- `422 Unprocessable Entity`：请求参数或字段校验失败
- `429 Too Many Requests`：登录触发限流（附带 `Retry-After` 响应头，单位秒）
- `503 Service Unavailable`：数据库不可用或未完成迁移

### 统一错误响应结构
```json
// 常规业务错误
{
  "detail": "Insufficient ledger permissions"
}

// 422 参数校验错误
{
  "detail": [
    {
      "loc": ["body", "balance"],
      "msg": "Value error, ...",
      "type": "value_error"
    }
  ]
}
```

### 数据格式与分页约定
- **日期**：`YYYY-MM-DD`（本地日历日期）。
- **审计时间戳**：UTC 无时区后缀的 ISO-8601 字符串（分析模板内时间戳为带 `Z` 后缀的 UTC ISO-8601）。
- **金额与汇率**：请求体**强烈建议传输十进制字符串**（如 `"1234.56"`、`"-500.00"`，亦兼容未加引号的 JSON 数值，后端按原文解析）；响应中财务金额均以定长十进制字符串或 `null` 返回。
- **分页**：`offset` 从 `0` 起；`limit` 常规默认 `100`、上限 `500`（`/api/accounts` 默认 `500`、上限 `500`；`/api/users` 默认 `100`、上限 `200`）。

---

## 4. 全部 58 个 API 接口索引

| 模块 | 方法与路径 | 权限 | 详情页面 |
| --- | --- | --- | --- |
| **健康检查** | `GET /api/health` | Public | [API：认证与用户管理\](API-Auth-and-Users) |
| **认证与用户** | `GET /api/auth/status` | Public | [API：认证与用户管理\](API-Auth-and-Users) |
| | `POST /api/auth/login` | Public | 同上 |
| | `POST /api/auth/logout` | Public | 同上 |
| | `GET /api/users/me` · `PUT /api/users/me` · `GET /api/settings` | Auth | 同上 |
| | `PATCH /api/users/me/language` · `PUT /api/users/me/password` | Auth | 同上 |
| | `GET /api/users` · `POST /api/users` · `GET /api/users/ledger-options` | Admin | 同上 |
| | `GET /api/users/{user_id}/ledger-access` · `PUT /api/users/{user_id}/ledger-access` | Admin | 同上 |
| | `PATCH /api/users/{user_id}/active` | Admin | 同上 |
| **账本管理** | `GET /api/ledgers` · `POST /api/ledgers` | Auth | [API：账本与账户管理\](API-Ledgers-and-Accounts) |
| | `GET /api/ledgers/{ledger_id}` · `PUT /api/ledgers/{ledger_id}/preferences` | VIEWER | 同上 |
| | `PUT /api/ledgers/{ledger_id}` · `DELETE /api/ledgers/{ledger_id}` · `POST /api/ledgers/{ledger_id}/archive` | OWNER | 同上 |
| | `GET /api/ledgers/{ledger_id}/members` | VIEWER | 同上 |
| | `PUT /api/ledgers/{ledger_id}/members/{username}` · `DELETE /api/ledgers/{ledger_id}/members/{username}` | OWNER | 同上 |
| **账户管理** | `GET /api/accounts` · `GET /api/accounts/{account_id}` | VIEWER | [API：账本与账户管理\](API-Ledgers-and-Accounts) |
| | `POST /api/accounts` · `PUT /api/accounts/{account_id}` · `DELETE /api/accounts/{account_id}` · `POST /api/accounts/{account_id}/archive` | EDITOR / OWNER | 同上 |
| **余额快照** | `GET /api/snapshots/accounts` · `GET /api/snapshots` · `GET /api/snapshots/{snapshot_id}` | VIEWER / Admin | [API：余额快照管理\](API-Snapshots) |
| | `GET /api/snapshots/draft` | EDITOR+ / Admin | 同上 |
| | `POST /api/snapshots` · `PUT /api/snapshots/{snapshot_id}` · `DELETE /api/snapshots/{snapshot_id}` | EDITOR+ / Admin | 同上 |
| | `POST /api/snapshots/preview` · `POST /api/snapshots/batch` | EDITOR+ / Admin | 同上 |
| **币种与汇率** | `GET /api/currencies/names` | Public | [API：币种、汇率与财务记录\](API-Rates-and-Finance) |
| | `GET /api/currencies` · `GET /api/exchange-rates` · `GET /api/exchange-rates/quote` | Auth | 同上 |
| | `POST /api/exchange-rates`（修正已有记录需 `Admin`） | Auth / Admin | 同上 |
| **财务记录** | `GET /api/financial-records` | VIEWER | [API：币种、汇率与财务记录\](API-Rates-and-Finance) |
| | `POST /api/financial-records` · `PUT /api/financial-records/{record_id}` · `DELETE /api/financial-records/{record_id}` | EDITOR+ | 同上 |
| **报表与模板** | `GET /api/analytics/balance-sheet` · `GET /api/dashboard` · `GET /api/analytics` | VIEWER | [API：估值报表与分析模板\](API-Reports-and-Templates) |
| | `GET /api/analysis-templates` · `PUT /api/analysis-templates` | Auth | 同上 |
| **导入导出备份** | `GET /api/imports/template` · `GET /api/exports/{format}` | Auth / VIEWER | [API：导入导出与数据库备份\](API-Import-Export-and-Backup) |
| | `POST /api/imports` | Auth（按目标账本/汇率校验） | 同上 |
| | `POST /api/backups` | Admin（仅 SQLite） | 同上 |
