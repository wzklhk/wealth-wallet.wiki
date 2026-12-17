# API：账本与账户管理

涵盖账本 CRUD、个人偏好设置、归档与成员角色管理，以及账户 CRUD、归档与删除接口（共 16 个接口）。

> 所有 `POST`、`PUT`、`DELETE` 请求均须附带请求头 `X-Wealth-Request: 1`。

---

## 一、账本接口（Ledgers）

### 账本响应对象（`LedgerView`）
```json
{
  "id": 1,
  "name": "家庭主账本",
  "type": "family",
  "description": "日常收支与储蓄",
  "base_currency": "CNY",
  "icon": "🏠",
  "color": "#5b48e6",
  "is_archived": false,
  "archived_at": null,
  "created_at": "2026-01-01T00:00:00",
  "updated_at": "2026-01-01T00:00:00",
  "role": "OWNER",
  "include_in_total": true,
  "is_hidden": false,
  "sort_order": 0,
  "member_count": 2,
  "account_count": 5
}
```

### `GET /api/ledgers`
- **权限**：Auth（仅返回当前用户有成员关系的账本）
- **查询参数**：`include_archived`（boolean，默认 `false`）
- **排序**：按当前成员的 `sort_order`、`name`、`id` 升序。
- **响应 `200`**：`LedgerView[]`。

### `POST /api/ledgers`
- **权限**：Auth（创建者自动成为该账本 `OWNER`）
- **请求体（`LedgerData`）**：

| 字段 | 类型 | 必填 | 默认值 | 校验规则 |
| --- | --- | --- | --- | --- |
| `name` | string | 是 | - | 1–120 字符 |
| `type` | string | 否 | `""` | ≤ 120 字符 |
| `description` | string | 否 | `""` | ≤ 2000 字符 |
| `base_currency` | string | 否 | `"CNY"` | 3 位 ISO 4217 币种代码 |
| `icon` | string | 否 | `""` | ≤ 120 字符（支持 Emoji / Unicode，空串恢复默认图标） |
| `color` | string | 否 | `"#5b48e6"` | `^(#[0-9a-fA-F]{6})?$` |

- **响应 `201`**：新创建的 `LedgerView`。

### `GET /api/ledgers/{ledger_id}`
- **权限**：账本成员（`VIEWER`+）
- **响应 `200`**：`LedgerView`；无权访问返回 `404`。

### `PUT /api/ledgers/{ledger_id}`
- **权限**：`OWNER`
- **请求体**：`LedgerData`
- **响应 `200`**：更新后的 `LedgerView`。

### `PUT /api/ledgers/{ledger_id}/preferences`
- **权限**：账本成员（`VIEWER`+，仅修改本人偏好）
- **请求体（`LedgerPreferences`）**：
  - `include_in_total`（boolean，必填）
  - `is_hidden`（boolean，默认 `false`）
  - `sort_order`（int，默认 `0`，范围 `-32768` 至 `32767`）
- **响应 `200`**：更新后的 `LedgerView`。

### `POST /api/ledgers/{ledger_id}/archive`
- **权限**：`OWNER`
- **请求体（`Archive`）**：`{ "confirm_nonzero": false }`
- **说明**：将账本标记为已归档并记录 `archived_at = 今天`。若账本下存在未归档且最新余额非零的账户，且 `confirm_nonzero` 为 `false`，返回 `409` 提示显式确认。已归档账本重复调用为幂等返回。
- **响应 `200`**：`LedgerView`。

### `DELETE /api/ledgers/{ledger_id}`
- **权限**：`OWNER`（支持删除已归档账本）
- **级联影响**：在同一数据库事务中删除该账本下的所有**余额快照、财务记录、账户、成员关系及账本本身**。
- **响应 `204`**：无响应体。

---

## 二、账本成员管理接口（Ledger Members）

### `GET /api/ledgers/{ledger_id}/members`
- **权限**：账本成员（`VIEWER`+）
- **排序**：按 `username` 升序。
- **响应 `200`**：
```json
[
  { "username": "admin", "display_name": "Administrator", "role": "OWNER", "is_active": true },
  { "username": "alice", "display_name": "Alice", "role": "EDITOR", "is_active": true }
]
```

### `PUT /api/ledgers/{ledger_id}/members/{username}`
- **权限**：`OWNER`
- **说明**：为已启用的目标用户新增或调整在该账本的角色。不可将账本最后一位已启用 `OWNER` 降级（否则返回 `409`）。
- **请求体（`MemberData`）**：`{ "role": "OWNER" | "EDITOR" | "VIEWER" }`
- **响应 `200`**：`{ "username": "alice", "role": "EDITOR" }`
- **错误**：目标用户不存在或未启用返回 `404`。

### `DELETE /api/ledgers/{ledger_id}/members/{username}`
- **权限**：`OWNER`
- **说明**：移除成员。不可移除账本最后一位已启用 `OWNER`（返回 `409`）。
- **响应 `204`**：无响应体。

---

## 三、账户接口（Accounts）

### 账户响应对象（`AccountView`）
```json
{
  "id": 10,
  "ledger_id": 1,
  "name": "招商银行储蓄卡",
  "currency": "CNY",
  "type": "cash",
  "institution": "招商银行",
  "description": "工资卡",
  "icon": "",
  "color": "",
  "sort_order": 0,
  "is_investable": true,
  "is_archived": false,
  "opened_on": "2024-01-01",
  "archived_at": null,
  "created_at": "2026-01-01T00:00:00",
  "updated_at": "2026-01-01T00:00:00",
  "role": "OWNER",
  "latest": {
    "id": 102,
    "account_id": 10,
    "snapshot_date": "2026-12-01",
    "balance": "12500.00",
    "currency": "CNY",
    "notes": ""
  }
}
```
> 若账户尚无任何快照，`latest` 为 `null`。

### `GET /api/accounts`
- **权限**：Auth（仅返回所属账本内的账户）
- **查询参数**：
  - `ledger_id`（int，可选）：指定账本筛选（无权访问返回 `404`）
  - `include_archived`（boolean，默认 `false`）：为 `false` 时同时排除已归档账户及已归档账本下的账户
  - `offset`（int，默认 `0`）、`limit`（int，默认 `500`，上限 `500`）
- **排序**：按 `ledger_id`、`sort_order`、`id` 升序。
- **响应 `200`**：`AccountView[]`。

### `POST /api/accounts`
- **权限**：目标账本的 `OWNER` 或 `EDITOR`
- **请求体（`NewAccount`）**：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `ledger_id` | int (>0) | 是 | - | 所属账本 ID（归档账本返回 `409`） |
| `name` | string | 是 | - | 1–120 字符 |
| `currency` | string \| null | 否 | 所属账本币种 | 3 位 ISO 币种，新增快照默认币种 |
| `type` | string | 否 | `""` | 账户类型（如 `cash`、`investment`、`credit_card` 等） |
| `institution` | string | 否 | `""` | 金融机构 |
| `description` | string | 否 | `""` | ≤ 2000 字符 |
| `icon` / `color` | string | 否 | `""` | 图标与 `#RRGGBB` 颜色 |
| `sort_order` | int | 否 | `0` | `-32768` 至 `32767` |
| `is_investable` | boolean | 否 | `false` | 是否计入可投资资产 |
| `opened_on` | string \| null | 否 | `null` | 开户日期 `YYYY-MM-DD`，不可晚于今天 |

- **响应 `201`**：`AccountView`。

### `GET /api/accounts/{account_id}`
- **权限**：账本成员（`VIEWER`+）
- **响应 `200`**：`AccountView`。

### `PUT /api/accounts/{account_id}`
- **权限**：`OWNER` 或 `EDITOR`
- **请求体**：`AccountData`（同 `NewAccount`，不含 `ledger_id`）
- **业务规则**：
  - 已归档账户不允许编辑（返回 `409`）；
  - 省略 `currency` 或传 `null` 时沿用当前账户币种，修改币种**不影响历史快照**；
  - `opened_on` 不可晚于今天，也不可晚于该账户已存在的最早快照日期（否则返回 `422`）。
- **响应 `200`**：`AccountView`。

### `POST /api/accounts/{account_id}/archive`
- **权限**：`OWNER` 或 `EDITOR`
- **请求体（`Archive`）**：`{ "confirm_nonzero": false }`
- **说明**：最新余额非零且未确认时返回 `409`；归档后记录 `archived_at = 今天`，历史估值保留至归档日前一日。
- **响应 `200`**：`AccountView`。

### `DELETE /api/accounts/{account_id}`
- **权限**：`OWNER` 或 `EDITOR`（支持删除已归档账户）
- **级联影响**：在同一事务内**删除该账户的全部余额快照**，并**保留原账本中的财务记录（将其 `account_id` 置为 `null`）**。
- **响应 `204`**：无响应体。
