# API：估值报表与分析模板

涵盖资产负债表时点估值、财富总览与财务分析复合查询接口，以及用户级分析模板集合读写接口（共 5 个接口）。

> 写操作 `PUT /api/analysis-templates` 同样须携带 `X-Wealth-Request: 1` 请求头。

---

## 一、估值与财务分析报表（3 个接口）

### 1. `GET /api/analytics/balance-sheet`
- **权限**：Auth（按成员关系筛选账本；未指定 `ledger_id` 时默认取当前用户 `include_in_total=true` 的未归档账本）
- **说明**：计算指定日期的资产负债表时点估值。历史日期使用**当天**的汇率报价，估值日为今天时使用截至当天的最近有效报价。
- **查询参数**：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `ledger_id` | int[]（可重复传参） | 自动选择 | 如 `?ledger_id=1&ledger_id=2` |
| `day` | `YYYY-MM-DD` | 今天 | 估值日，不可晚于今天 |
| `currency` | string | 单选账本时取该账本币种，否则取用户 `base_currency` | 目标折算币种 |

- **响应 `200`（`BalanceView`）**：包含 `date`、`currency`、`assets`、`liabilities`、`net_worth`、`investable_assets`、`known_assets`、`known_liabilities`、`known_net_worth`、`complete`、`ledgers[]`、`accounts[]`、`issues[]`。

---

### 2. `GET /api/dashboard` 与 `GET /api/analytics`
- **权限**：Auth（两者共享后端实现，服务于「财富总览」与「财务分析」两页）
- **查询参数**：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `ledger_id` | int[]（可重复） | 自动选择 | 筛选一个或多个有权限的账本 |
| `day` | `YYYY-MM-DD` | 今天 | 查询终止日期，不可晚于今天 |
| `start` | `YYYY-MM-DD` | `day` 往前推 5 个月月初 | 查询起始日期；须满足 `start <= day` 且 `day - start <= 1840` 天（约 5 年） |
| `currency` | string | 账本或用户默认币种 | 目标折算币种 |
| `ledger_type` | string | - | 按账本类型过滤 |
| `account_type` | string | - | 按账户类型过滤 |
| `account_id` | int | - | 聚焦单个账户（自动验证账户权限） |
| `granularity` | enum | `"month"` | 历史趋势时间粒度：`day` / `week` / `month` / `quarter` / `year` |
| `include_allocation_history` | boolean | `false` | 为 `true` 时，在 `history[]` 的每个时间点额外返回 `allocations`（含金额与占比 `share`），用于百分比堆积面积图 |

### 核心估值与计算规则
1. **快照状态判定**：
   - `UPDATED`：当日存在实录快照；
   - `CARRIED_FORWARD`：当日无实录，沿用更早最近一笔快照；
   - `MISSING`：截至估值日无任何快照，原币按 `"0"` 计入，不触发缺失汇率。
2. **汇率路径与历史估算**：
   - 总览/分析中每个估值点优先使用截至该估值日当天或更早的最近有效报价；
   - 若历史某期无可用报价路径，自动回退使用截至终止日 `day` 的最近有效报价进行估算，并在该期对象及对应账本对象上标记 **`estimated: true`**；
   - 账户明细返回完整 `rate_path[]`（含每跳 `id`, `rate_date`, `source`, `base_currency`, `quote_currency`, `rate`, `inverse`）。
3. **不完整汇总处理**：
   - 任一非零账户缺少可用汇率路径时，`complete: false`，主汇总字段（`assets`/`liabilities`/`net_worth`）返回 `null`，但 `known_assets`、`known_liabilities`、`known_net_worth` 仍返回已成功折算部分的合计；缺失明细记录在 `issues[]` 与 `missing_rates[]`。
4. **基期变化与增长率**：
   - 显式传入 `start` 时基期为 `start - 1 天`，未传 `start` 时为 `day` 所在月的上月月末；
   - `net_worth_change = current_net_worth - baseline_net_worth`；当基期净值 $> 0$ 时计算 `growth_rate = change / baseline`（保留 4 位小数）。

### 响应示例（核心结构）
```json
{
  "date": "2026-12-15",
  "currency": "CNY",
  "assets": "520000.00",
  "liabilities": "15000.00",
  "net_worth": "505000.00",
  "investable_assets": "380000.00",
  "known_assets": "520000.00",
  "known_liabilities": "15000.00",
  "known_net_worth": "505000.00",
  "complete": true,
  "history_granularity": "month",
  "change_from": "2026-11-30",
  "net_worth_change": "12500.00",
  "growth_rate": "0.0254",
  "recorded_income": "25000.00",
  "recorded_expense": "8200.00",
  "recorded_investment_pl": "1200.00",
  "recorded_savings": "16800.00",
  "savings_rate": "0.6720",
  "estimated_expense": null,
  "unexplained_difference": null,
  "by_category": [
    { "record_type": "INCOME", "category": "工资", "amount": "25000.00" }
  ],
  "allocations": {
    "account_type": [{ "name": "cash", "amount": "140000.00" }],
    "ledger": [],
    "ledger_type": [],
    "account": [],
    "currency": [],
    "institution": [],
    "investable": []
  },
  "ledgers": [],
  "accounts": [],
  "history": [
    {
      "date": "2026-11-30",
      "assets": "507500.00",
      "liabilities": "15000.00",
      "net_worth": "492500.00",
      "complete": true,
      "known_assets": "507500.00",
      "known_liabilities": "15000.00",
      "known_net_worth": "492500.00",
      "account_count": 5,
      "valued_account_count": 5,
      "estimated": false,
      "recorded_income": "25000.00",
      "recorded_expense": "7900.00",
      "ledgers": [],
      "allocations": {
        "account_type": [{ "name": "cash", "amount": "135000.00", "share": "0.266009852217" }]
      }
    }
  ],
  "issues": [],
  "missing_rates": []
}
```

---

## 二、分析模板管理（2 个接口）

模板按登录用户隔离保存在 `users.analysis_json`，采用**整体有序集合 + 乐观锁版本号（`revision`）**模型。

### `GET /api/analysis-templates`
- **权限**：Auth
- **响应 `200`**：首次读取返回 `{ "revision": 0, "items": [] }`。

### `PUT /api/analysis-templates`
- **权限**：Auth（需 `X-Wealth-Request: 1`）
- **并发与校验规则**：
  - 提交的 `revision` 必须等于服务端当前版本号，否则返回 **`409`**（客户端需刷新重编）；保存成功后服务端自动返回 `revision + 1`；
  - 校验所有引用的 `query.ledgerIds` 与 `query.accountId` 存在且当前用户有读权限；
  - 模板 `id`（`^[a-zA-Z0-9_-]{1,80}$`）与 `name`（不区分大小写、去首尾空白）在集合内均须唯一；
  - 单用户上限 **5000 个模板**，JSON UTF-16 字节长度不超过 **3,000,000 字节**（约 150 万字符）。

### 请求与响应体结构示例
```json
{
  "revision": 2,
  "items": [
    {
      "id": "tpl_monthly_overview",
      "name": "年度月报",
      "description": "近 12 个月资产净值与结构趋势",
      "schema_version": 1,
      "created_at": "2026-12-01T08:00:00Z",
      "updated_at": "2026-12-15T09:30:00Z",
      "query": {
        "period": "recent",
        "recent": { "unit": "months", "count": 12 },
        "granularity": "month",
        "ledgerIds": [1],
        "accountId": null,
        "ledgerType": "",
        "accountType": "",
        "currency": "CNY"
      },
      "workspace": {
        "layout": 2,
        "charts": [
          {
            "id": 1,
            "title": "净资产走势",
            "type": "line",
            "metric": "balance",
            "dimension": "account_type",
            "indicators": ["assets", "liabilities", "net_worth"],
            "showLegend": true
          }
        ]
      }
    }
  ]
}
```

### 字段枚举约束速查
- **`query.period`**：`"recent"` | `"custom"` | `6` | `12` | `36`
  - `"custom"`：必填 `start` 和 `day`（跨度 `0–1840` 天），`recent` 须为空；
  - `"recent"`：必填 `recent`（`unit` 与上限：`days ≤ 1841`、`weeks ≤ 263`、`months ≤ 60`、`quarters ≤ 20`、`years ≤ 5`），`start`/`day` 须为空；
  - `6` / `12` / `36`：`start`、`day`、`recent` 均须为空。
- **`chart.type`**：`bar` | `line` | `pie` | `area` | `share` | `treemap`
- **`chart.metric`**：`balance` | `ledgers` | `cash` | `assets`
- **`chart.dimension`**：`account_type` | `ledger` | `ledger_type` | `account` | `currency` | `institution` | `investable`
- **`chart.indicators[]`**：`assets` | `liabilities` | `net_worth` | `recorded_income` | `recorded_expense`
- **`workspace.layout`**：`1` | `2` | `3`
