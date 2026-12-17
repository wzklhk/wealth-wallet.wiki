# API：余额快照管理

余额快照是 Wealth Wallet 估值体系的数据底座。本模块包含账户范围查询、批量草稿、历史分页查询、单笔 CRUD、事务试算预览及批量提交共 **9 个接口**。

> **权限说明**：普通用户按账本角色校验（`VIEWER` 只读，`EDITOR`/`OWNER` 可写）；**系统管理员（`is_admin = true`）可跨账本读取、新增、修改与删除任意账本（含归档账本有效日期内）的快照**。  
> 所有 `POST`、`PUT`、`DELETE` 请求均须附带请求头 `X-Wealth-Request: 1`。

---

## 通用对象：`SnapshotView`

```json
{
  "id": 102,
  "account_id": 10,
  "snapshot_date": "2026-12-01",
  "balance": "-500.00",
  "currency": "CNY",
  "notes": "信用卡账单",
  "created_by": 1,
  "created_at": "2026-12-01T10:00:00",
  "updated_at": "2026-12-01T10:00:00"
}
```
> 余额以定长十进制字符串返回，负数表示负债，`"0.00"` 表示实录零余额。

---

## 1. 账户范围与批量登记草稿

### `GET /api/snapshots/accounts`
- **权限**：Auth（管理员返回全部账户，普通用户返回所属账本账户）
- **说明**：返回快照页面可用的账户下拉列表及其写权限、生命周期起止日。
- **响应 `200`**：
```json
[
  {
    "id": 10,
    "name": "招商银行储蓄卡",
    "ledger_id": 1,
    "ledger_name": "家庭主账本",
    "currency": "CNY",
    "ledger_base_currency": "CNY",
    "can_write": true,
    "opened_on": "2024-01-01",
    "archived_at": null,
    "ledger_archived_at": null
  }
]
```

### `GET /api/snapshots/draft`
- **权限**：Auth（仅返回可写账户；管理员含全部符合日期范围的账户）
- **查询参数**：`day`（`YYYY-MM-DD`，必填，不可晚于今天）
- **说明**：加载指定日期处于生命周期内（`opened_on <= day` 且账户和账本均未在 `day` 及之前归档）的所有可写账户，并附带每个账户当日已录快照 `current` 与 `day` 之前最近一笔快照 `previous`，供「批量登记余额」表单初始化。
- **响应 `200`**：`Draft[]`（账户字段 + `ledger_name`、`ledger_base_currency`、`current`、`previous`）。

---

## 2. 快照列表查询与按日期分页

### `GET /api/snapshots`
- **权限**：Auth（按成员关系或管理员范围过滤）
- **查询参数**：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `account_id` | int | - | 按单个账户筛选（无权访问返回 `404`） |
| `ledger_id` | int | - | 按单个账本筛选（无权访问返回 `404`） |
| `start` | `YYYY-MM-DD` | - | 起始日期（含） |
| `end` | `YYYY-MM-DD` | - | 终止日期（含） |
| `offset` | int (≥0) | `0` | 偏移量 |
| `limit` | int (1–500) | `100` | 返回条数（或日期数）上限 |
| `paginate_by_date` | boolean | `false` | **`true` 时按筛选后的不同日期分页**，返回选中日期内的全部可见记录，保证同日卡片完整 |

- **排序**：按 `snapshot_date DESC, id DESC`。
- **响应 `200`**：`SnapshotView[]`。

---

## 3. 单笔快照 CRUD

### 请求体：`SnapshotData`
| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `account_id` | int (>0) | 是 | 目标账户 ID |
| `snapshot_date` | `YYYY-MM-DD` | 是 | 快照日期，须在 `[opened_on, today]` 内且早于账户/账本归档日 |
| `balance` | string \| number | 是 | 有符号十进制数，精度须匹配 `currency` |
| `currency` | string | 是 | 3 位 ISO 4217 币种代码 |
| `notes` | string | 否 | 备注，≤ 2000 字符 |

### `POST /api/snapshots`
- **权限**：目标账户写权限（`EDITOR`/`OWNER`/`Admin`）
- **说明**：创建单笔快照。同一 `(account_id, snapshot_date)` 已存在时触发唯一约束冲突返回 `409`。
- **响应 `201`**：`SnapshotView`。

### `GET /api/snapshots/{snapshot_id}`
- **权限**：目标账户读权限或 `Admin`
- **说明**：获取单笔快照详情，额外包含创建人显示名 `creator_name`。
- **响应 `200`**：`{ ...SnapshotView, "creator_name": "Administrator" }`。

### `PUT /api/snapshots/{snapshot_id}`
- **权限**：原账户与目标账户均需写权限（或 `Admin`）
- **说明**：修改快照的账户、日期、余额、币种或备注。
  - 若保持 `(account_id, snapshot_date)` 不变，允许修正已归档日当天遗留的历史快照余额与备注；
  - 若变更账户或日期，须满足目标账户的生命周期及唯一约束。
- **响应 `200`**：更新后的 `SnapshotView`。

### `DELETE /api/snapshots/{snapshot_id}`
- **权限**：目标账户写权限或 `Admin`
- **说明**：物理删除快照；删除后历史估值自动回退沿用更早一笔有效快照（无更早快照时按 `0` / `MISSING` 计入）。
- **响应 `204`**：无响应体。

---

## 4. 批量预览与批量提交

### 请求体：`SnapshotBatch`
```json
{
  "items": [
    {
      "account_id": 10,
      "snapshot_date": "2026-12-15",
      "balance": "15200.50",
      "currency": "CNY",
      "notes": "月度盘点"
    },
    {
      "account_id": 11,
      "snapshot_date": "2026-12-15",
      "balance": "-1800.00",
      "currency": "CNY",
      "notes": ""
    }
  ],
  "confirm_changes": false
}
```
- `items`：长度 **1–500**，每笔均须提供 `currency`。

### `POST /api/snapshots/preview`
- **权限**：所有涉及账户的写权限或 `Admin`
- **约束**：预览要求 `items` 中所有记录为**同一日期**且 `account_id` 互不重复（否则 `422`）。
- **实现机制**：在数据库嵌套事务（Savepoint）内写入试算，计算每个账户较上一笔快照的原币差额及各涉及账本当日估值后**回滚 Savepoint**，不落库。
- **差额规则**：
  - 无更早快照时：`change = 当前余额`（即从 `0` 计算）；
  - 与上一笔快照同币种时：`change = 当前余额 - 上笔余额`；
  - 跨币种时：`change = null`。
- **响应 `200`**：
```json
{
  "ledgers": [
    {
      "id": 1,
      "name": "家庭主账本",
      "currency": "CNY",
      "assets": "15200.50",
      "liabilities": "1800.00",
      "net_worth": "13400.50",
      "complete": true,
      "accounts": []
    }
  ],
  "changes": [
    { "id": 10, "change": "2700.50" },
    { "id": 11, "change": "-300.00" }
  ]
}
```

### `POST /api/snapshots/batch`
- **权限**：所有涉及账户的写权限或 `Admin`
- **说明**：在同一事务中批量创建或更新快照。
  - 批内出现重复 `(account_id, snapshot_date)` 返回 `422`；
  - 若目标账户当日已存在值不同的快照且 `confirm_changes=false`，**整批回滚**并返回 `409`；值完全相同时幂等跳过；
  - 任一条校验或权限失败时整批原子回滚。
- **响应 `200`**：`SnapshotView[]`。
