# API：币种、汇率与财务记录

涵盖 ISO 4217 币种目录、共享汇率查询/录入/修订、联网参考汇率以及财务逐笔流水与月度汇总共 **9 个接口**。

> 所有 `POST`、`PUT`、`DELETE` 请求均须附带请求头 `X-Wealth-Request: 1`。

---

## 一、币种目录（Currencies）

### `GET /api/currencies`
- **权限**：Auth
- **说明**：返回按字母排序的全部 306 种受支持 ISO 4217 币种代码列表。
- **响应 `200`**：`["AED", "AFN", ..., "CNY", ..., "USD", ..., "ZWL"]`。

### `GET /api/currencies/names`
- **权限**：Public（供登录前初始化及下拉搜索复用）
- **说明**：返回各币种的中英文显示名称映射（由 Babel / `Intl.DisplayNames` 提供）。
- **响应 `200`**：
```json
{
  "CNY": { "en": "Chinese Yuan", "zh-CN": "人民币" },
  "USD": { "en": "US Dollar", "zh-CN": "美元" }
}
```

---

## 二、共享汇率（Exchange Rates）

### 汇率响应对象（`QuoteView`）
```json
{
  "id": 15,
  "base_currency": "USD",
  "quote_currency": "CNY",
  "rate": "7.245",
  "rate_date": "2026-12-01",
  "source": "Frankfurter",
  "supersedes_id": null,
  "created_at": "2026-12-01T12:00:00",
  "is_current": true
}
```
> 含义为 `1 base_currency = rate quote_currency`。列表接口额外包含 `is_current` 标识是否已被更新修订替代。

### `GET /api/exchange-rates`
- **权限**：Auth（汇率全局共享）
- **查询参数**：
  - `day`（`YYYY-MM-DD`，可选）：精确匹配报价日期
  - `currency`（3 位币种代码，可选）：匹配 `base_currency` 或 `quote_currency`
  - `offset`（int，默认 `0`）、`limit`（int，默认 `100`，上限 `500`）
- **排序**：按 `rate_date DESC, id DESC`。
- **响应 `200`**：`QuoteView[]`。

### `POST /api/exchange-rates`
- **权限**：
  - 新增报价（`correct_id` 为 `null`）：**任意已登录用户（Auth）**；
  - 修正已有报价（`correct_id` 非空）：**仅系统管理员（Admin）**，普通用户返回 `403`。
- **请求体（`RateData`）**：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `base_currency` | string | 是 | - | 基准币种（不可与 `quote_currency` 相同） |
| `quote_currency` | string | 是 | - | 目标币种 |
| `rate` | string \| number | 是 | - | $10^{-16} \le r < 10^{14}$，最多 14 位整数 / 16 位小数 |
| `rate_date` | `YYYY-MM-DD` | 是 | - | 报价日期 |
| `source` | string | 是 | - | 来源名称（1–120 字符，如 `Manual`、`Frankfurter`） |
| `correct_id` | int \| null | 否 | `null` | 修正时须填入该币种对当日当前生效记录的 `id` |
| `confirm_history_change` | boolean | 否 | `false` | 修正时必须为 `true`，确认历史报表将重算 |

- **去重与冲突规则**：
  - 同一币种对（不论正反方向，如 `USD/CNY` 与 `CNY/USD`）在同一天仅允许一条当前生效报价；
  - 新增时若已存在完全一致的报价则幂等返回，否则返回 `409`；
  - 修正时原记录保留在库中，新记录通过 `supersedes_id` 指向旧记录。
- **响应 `201`**：`QuoteView`。

### `GET /api/exchange-rates/quote`
- **权限**：Auth
- **查询参数**：
  - `base_currency`（string，必填）
  - `quote_currency`（string，必填，不可与 `base_currency` 相同）
  - `day`（`YYYY-MM-DD`，必填，不可晚于今天）
- **说明**：后端释放数据库连接后通过 HTTPS 向 [Frankfurter API](https://frankfurter.dev/) 查询参考汇率，**仅拉取不自动落库**，返回实际报价日期（遇节假日可能为前一个交易日）供前端核对后手动提交保存。
- **响应 `200`**：
```json
{
  "base_currency": "USD",
  "quote_currency": "CNY",
  "rate": "7.245",
  "rate_date": "2026-12-01",
  "source": "Frankfurter"
}
```

---

## 三、财务记录（Financial Records）

### 财务记录响应对象（`FinancialRecordView`）
```json
{
  "id": 42,
  "ledger_id": 1,
  "account_id": null,
  "record_date": "2026-11-30",
  "record_type": "INCOME",
  "category": "工资",
  "amount": "25000.00",
  "currency": "CNY",
  "granularity": "MONTHLY",
  "period_start": "2026-11-01",
  "period_end": "2026-11-30",
  "description": "11 月税后薪资",
  "created_by": 1,
  "created_at": "2026-12-01T08:00:00",
  "updated_at": "2026-12-01T08:00:00",
  "voided_at": null
}
```

### `GET /api/financial-records`
- **权限**：Auth（仅返回当前用户有成员关系账本中**未作废**的记录）
- **查询参数**：
  - `ledger_id`（int，可选）：指定账本筛选
  - `start` / `end`（`YYYY-MM-DD`，可选）：按 `record_date` 闭区间筛选
  - `offset`（int，默认 `0`）、`limit`（int，默认 `100`，上限 `500`）
- **排序**：按 `record_date DESC, id DESC`。
- **响应 `200`**：`FinancialRecordView[]`。

### 请求体：`RecordData`
| 字段 | 类型 | 必填 | 默认值 | 校验规则 |
| --- | --- | --- | --- | --- |
| `ledger_id` | int (>0) | 是 | - | 须具有该账本 `OWNER` / `EDITOR` 权限 |
| `account_id` | int \| null | 否 | `null` | `TRANSACTION` 可选同账本账户；**`MONTHLY` 必须为 `null`** |
| `record_date` | `YYYY-MM-DD` | 是 | - | 须早于账本归档日；`MONTHLY` 会自动归一化至该月月末 |
| `record_type` | enum | 是 | - | `INCOME`、`EXPENSE`、`INVESTMENT_GAIN`、`INVESTMENT_LOSS`、`TRANSFER_IN`、`TRANSFER_OUT`、`ADJUSTMENT` |
| `category` | string | 否 | `""` | 分类名称（≤ 120 字符）；月度汇总留空代表该月全分类总汇总 |
| `amount` | string \| number | 是 | - | 除 `ADJUSTMENT` 外均须 $\ge 0$，精度匹配 `currency` |
| `currency` | string | 是 | - | 3 位 ISO 4217 币种代码 |
| `granularity` | enum | 否 | `"MONTHLY"` | `"TRANSACTION"`（逐笔）或 `"MONTHLY"`（月度汇总） |
| `description` | string | 否 | `""` | ≤ 2000 字符 |

### `POST /api/financial-records`
- **权限**：目标账本 `OWNER` / `EDITOR`
- **月度汇总冲突与幂等规则**：
  - 当 `granularity = "MONTHLY"` 时，后端自动计算该月首尾日（`period_start`、`period_end`）并将 `record_date` 设为 `period_end`（若 `period_end >= ledger.archived_at` 返回 `409`）；
  - 同一账本、同一月份、同类型、同币种下，若已存在相同分类（或任一方分类为空）的未作废月度汇总：字段完全一致时幂等返回原记录，否则返回 `409`；
  - 报表统计时，月度汇总按上述键自动覆盖同条件的逐笔明细，且**不会修改账户快照**。
- **响应 `201`**：`FinancialRecordView`。

### `PUT /api/financial-records/{record_id}`
- **权限**：原账本 `OWNER` / `EDITOR`
- **约束**：不允许跨账本移动记录（`item.ledger_id != row.ledger_id` 返回 `422`）；已作废记录返回 `404`。
- **响应 `200`**：更新后的 `FinancialRecordView`。

### `DELETE /api/financial-records/{record_id}`
- **权限**：原账本 `OWNER` / `EDITOR`
- **说明**：执行**软删除**，写入 `voided_at = 当前 UTC 时间`，从查询、报表与导出中移除但保留数据库审计记录。
- **响应 `204`**：无响应体。
