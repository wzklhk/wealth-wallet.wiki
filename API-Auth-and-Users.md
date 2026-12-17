# API：认证与用户管理

涵盖系统健康检查、登录会话生命周期、个人资料与偏好设置，以及系统管理员的用户开户、账本授权和启停用接口（共 15 个接口）。

> 所有 `POST`、`PUT`、`PATCH` 请求均须附带请求头 `X-Wealth-Request: 1`。

---

## 通用对象：`PublicUser`

```json
{
  "id": 1,
  "username": "admin",
  "display_name": "Administrator",
  "base_currency": "CNY",
  "language": "zh-CN",
  "is_admin": true,
  "is_active": true
}
```

---

## 1. 健康检查与认证状态

### `GET /api/health`
- **权限**：Public
- **说明**：校验数据库连接及 `alembic_version` 可读性。
- **响应 `200`**：
```json
{ "status": "ok" }
```
- **异常**：数据库不可用或未迁移返回 `503`。

### `GET /api/auth/status`
- **权限**：Public
- **说明**：查询实例是否已初始化管理员、默认币种/语言及是否支持在线 SQLite 备份。
- **响应 `200`**：
```json
{
  "initialized": true,
  "default_currency": "CNY",
  "default_language": "zh-CN",
  "sqlite_backups_available": true
}
```

---

## 2. 登录与登出

### `POST /api/auth/login`
- **权限**：Public（需 `X-Wealth-Request: 1`）
- **限流**：5 分钟滚动窗口内，单 IP 最多 30 次、单用户名最多 8 次；超限返回 `429` 及 `Retry-After` 头。
- **请求体（`Credentials`）**：
  - `username`（必填，`^[a-zA-Z0-9_.-]{3,64}$`，服务端自动转小写）
  - `password`（必填，1–128 字符）
- **响应 `200`**：返回 `PublicUser`，并通过 `Set-Cookie` 签发 `wealth_session`（HttpOnly、SameSite=Strict、7 天有效）。
- **错误**：账号不存在、密码错误或账号已禁用统一返回 `401`。

### `POST /api/auth/logout`
- **权限**：Public（需 `X-Wealth-Request: 1`）
- **说明**：删除当前 Cookie 对应的服务端会话记录并清除浏览器 `wealth_session` Cookie。
- **响应 `204`**：无响应体。

---

## 3. 当前用户资料与偏好

### `GET /api/users/me` 与 `GET /api/settings`
- **权限**：Auth
- **说明**：两者语义等价，均返回当前已登录用户的 `PublicUser` 信息。
- **响应 `200`**：`PublicUser`。

### `PUT /api/users/me`
- **权限**：Auth（需 `X-Wealth-Request: 1`）
- **请求体（`Profile`）**：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `display_name` | string | 是 | - | 1–120 字符（去首尾空白） |
| `base_currency` | string | 否 | `DEFAULT_CURRENCY` | 3 位 ISO 4217 货币代码 |
| `language` | `"zh-CN" \| "en"` | 否 | `DEFAULT_LANGUAGE` | 界面语言 |

- **响应 `200`**：更新后的 `PublicUser`。

### `PATCH /api/users/me/language`
- **权限**：Auth（需 `X-Wealth-Request: 1`）
- **说明**：快捷切换当前账户的界面语言偏好（页首语言下拉框调用）。
- **请求体**：`{ "language": "zh-CN" | "en" }`
- **响应 `204`**：无响应体。

### `PUT /api/users/me/password`
- **权限**：Auth（需 `X-Wealth-Request: 1`）
- **说明**：验证原密码并更新为 Argon2id 新哈希；**自动吊销该用户的全部历史会话**并签发新会话 Cookie。
- **请求体（`PasswordChange`）**：
  - `current_password`（必填，1–128 字符）
  - `new_password`（必填，8–128 字符）
- **响应 `204`**：无响应体。
- **错误**：原密码不正确返回 `400`。

---

## 4. 系统管理员：用户与账本批量授权

> 以下 6 个接口均要求当前登录用户为系统管理员（`is_admin = true`），普通用户访问返回 `403`。

### `GET /api/users`
- **查询参数**：`offset`（int，默认 `0`）、`limit`（int，默认 `100`，上限 `200`）
- **排序**：按 `username` 升序。
- **响应 `200`**：`PublicUser[]`。

### `POST /api/users`
- **说明**：创建普通账号（不允许创建第二个 `admin`），可在同一事务中一并授予初始账本角色。
- **请求体（`NewUser`）**：
```json
{
  "username": "alice",
  "password": "StrongPassword123",
  "display_name": "Alice",
  "base_currency": "CNY",
  "language": "zh-CN",
  "ledger_access": [
    { "ledger_id": 1, "role": "EDITOR" },
    { "ledger_id": 2, "role": "VIEWER" }
  ]
}
```
- **校验规则**：`password` 需 8–128 字符；`ledger_access` 中同一 `ledger_id` 不可重复，`role` 为 `OWNER` / `EDITOR` / `VIEWER`。
- **响应 `201`**：新创建的 `PublicUser`。
- **错误**：用户名已存在返回 `409`；引用的账本不存在返回 `404`。

### `GET /api/users/ledger-options`
- **说明**：获取系统中全部账本的基础下拉选项（含已归档账本），供管理员分配权限使用。
- **响应 `200`**：
```json
[
  { "id": 1, "name": "家庭主账本", "is_archived": false }
]
```

### `GET /api/users/{user_id}/ledger-access`
- **路径参数**：`user_id`（int）
- **响应 `200`**：
```json
{
  "ledger_access": [
    { "ledger_id": 1, "role": "EDITOR" }
  ]
}
```
- **错误**：用户不存在返回 `404`。

### `PUT /api/users/{user_id}/ledger-access`
- **说明**：以全量替换方式更新指定**已启用**用户的账本授权；提交空数组 `[]` 会撤销该用户全部可撤销的账本授权。
- **请求体（`LedgerAccessData`）**：`{ "ledger_access": [{ "ledger_id": 1, "role": "OWNER" }] }`
- **约束**：若某账本失去最后一位已启用 `OWNER`，整批回滚并返回 `409`。
- **响应 `204`**：无响应体。

### `PATCH /api/users/{user_id}/active`
- **路径参数**：`user_id`（int）
- **查询参数**：`active`（boolean，必填）
- **说明**：启用或停用指定用户。停用时会同步清理该用户的所有活跃会话。
- **约束（违反返回 `409`）**：
  - 不可停用当前操作的管理员自身；
  - 不可停用内置 `admin` 账号；
  - 不可停用系统最后一位已启用的管理员；
  - 若该用户是某账本唯一的已启用 `OWNER`，须先为该账本指派其他所有者。
- **响应 `200`**：更新后的 `PublicUser`。
