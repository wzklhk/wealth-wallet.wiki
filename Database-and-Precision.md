# 数据库设计与数值精度规范

Wealth Wallet 的 Python 与 Node.js 后端共享完全一致的关系模型、版本表（`alembic_version`）和数值精度规范，支持 **SQLite / SQLCipher 4**、**MySQL 8.0.17+** 与 **PostgreSQL** 三种数据库引擎。

---

## 1. 实体关系图（ER Diagram）

系统由 **7 张核心业务表**与 **2 张认证运行表**组成（共 9 张业务/运行表 + `alembic_version`）：

```mermaid
erDiagram
    users ||--o{ user_ledgers : "joins"
    ledgers ||--|{ user_ledgers : "has members"
    ledgers ||--o{ accounts : "contains"
    accounts ||--o{ account_snapshots : "records"
    ledgers ||--o{ financial_records : "contains"
    accounts o|--o{ financial_records : "optional ref"
    users ||--o{ sessions : "owns"
    exchange_rates o|--o| exchange_rates : "supersedes"
```

---

## 2. 数据表详细说明

| 表名 | 分类 | 核心字段与关键约束 |
| --- | --- | --- |
| **`users`** | 核心业务 | `id`（PK）、`username`（唯一，小写）、`password_hash`（Argon2id）、`display_name`、`base_currency`、`language`、`is_active`、`is_admin`、`analysis_json`（可空，存用户分析模板集合）、`created_at`、`updated_at` |
| **`ledgers`** | 核心业务 | `id`（PK，SQLite 自增不复用）、`name`、`type`、`description`、`base_currency`、`icon`（Unicode/Emoji）、`color`、`is_archived`、`archived_at`、`created_at`、`updated_at` |
| **`user_ledgers`** | 核心业务 | 联合主键 `(user_id, ledger_id)`、`role`（`OWNER`/`EDITOR`/`VIEWER`）、`include_in_total`、`is_hidden`、`sort_order`、`created_at`。业务约束：每个账本至少保留一位已启用的 `OWNER` |
| **`accounts`** | 核心业务 | `id`（PK，SQLite 自增不复用）、`ledger_id`（FK）、`name`、`currency`（新增快照默认币种）、`type`、`institution`、`description`、`icon`、`color`、`sort_order`、`is_investable`、`is_archived`、`opened_on`、`archived_at`、`created_at`、`updated_at` |
| **`account_snapshots`** | 核心业务 | `id`（PK，SQLite 自增不复用）、`account_id`（FK）、`snapshot_date`、`balance`（**有符号整数最小货币单位**，负数表示负债）、`currency`（实录币种）、`notes`、`created_by`（FK）、`created_at`、`updated_at`。唯一约束：`(account_id, snapshot_date)` |
| **`exchange_rates`** | 核心业务 | `id`（PK）、`base_currency`、`quote_currency`、`rate`（**十进制文本**）、`rate_date`、`source`、`supersedes_id`（自引用 FK，指向被修正的旧记录）、`created_at` |
| **`financial_records`** | 核心业务 | `id`（PK）、`ledger_id`（FK）、`account_id`（可空 FK）、`record_date`、`record_type`、`category`、`amount`（**有符号整数最小货币单位**）、`currency`、`granularity`（`TRANSACTION`/`MONTHLY`）、`period_start`、`period_end`、`description`、`created_by`（FK）、`created_at`、`updated_at`、`voided_at`（软删除时间戳） |
| **`sessions`** | 认证运行 | `token_hash`（SHA-256 摘要，PK）、`user_id`（FK）、`expires_at`、`created_at` |
| **`login_limits`** | 认证运行 | `key`（`address:<ip>` 或 `username:<name>`，PK）、`attempts`、`reset_at` |

---

## 3. 数据库迁移与并发事务策略

两端共同维护 [`shared/schemas/database.json`](https://github.com/wzklhk/wealth-wallet/blob/main/shared/schemas/database.json)，当前最新版本为 **`0008`**。Python 通过 Alembic、Node.js 通过 `backend/node/src/migrate.js` 执行完全等价的升级：

| 版本 | 变更摘要 |
| --- | --- |
| `0001` – `0002` | 初始核心表结构与基础约束建立 |
| `0003` | 移除旧版账户 `currency` 列，保留快照独立币种（SQLite ≥ 3.35，不可逆） |
| `0004` | 将旧负债账户历史余额转为负数并移除 `balance_type` 列，实现正负统一建模（不可逆） |
| `0005` | 标记 `admin` 为系统管理员、更新默认显示名为 `Administrator`，SQLite 快照主键改为 `AUTOINCREMENT` |
| `0006` | 为 `accounts` 新增 `currency` 列作为新增快照默认币种，按最近快照或账本币种回填 |
| `0007` | SQLite 账本与账户主键改为 `AUTOINCREMENT`，避免删除后复用旧 ID |
| `0008` | 在 `users` 表新增可空 `analysis_json` 列，实现服务端跨设备持久化分析模板 |

### 事务隔离与写锁机制
- **SQLite / SQLCipher 4**：默认开启外键约束；在每次写事务起始处对 `alembic_version` 执行无变更 `UPDATE` 以优先获取写锁，避免读写并发升级死锁。
- **MySQL 8+ / PostgreSQL**：写事务开头锁定 `alembic_version` 版本行以串行化 API 写事务，读请求采用可重复读（Repeatable Read）获取一致视图。MySQL 应用表强制 `InnoDB`、`utf8mb4` 与区分大小写的二进制排序规则。
- **独立迁移账号**：支持在应用账号仅有 DML 权限时，临时配置 `MIGRATION_DATABASE_URL` 单独执行表结构迁移。

---

## 4. 财务数值精度规范

配置定义于 [`shared/domain/numeric.json`](https://github.com/wzklhk/wealth-wallet/blob/main/shared/domain/numeric.json) 与 [`shared/domain/currencies.json`](https://github.com/wzklhk/wealth-wallet/blob/main/shared/domain/currencies.json)（覆盖 **306 种 ISO 4217 货币**，小数位 $d \in \{0, 2, 3, 4\}$）。JS/TS 端统一使用 `shared/domain/numeric.js`，Python 端使用 `backend/python/app/numeric.py`。

### 4.1 字段范围与存储规则

| 字段类别 | 整数位 / 小数位上限 | 符号与空值规则 | 持久化与接口传输 |
| --- | --- | --- | --- |
| **余额、负债、调整额** | 13 位整数 / $\min(6, d)$ 位小数 | 可正、可负、可零、必填 | 存 64 位有符号整数最小单位（$\|x \cdot 10^d\| \le 9223372036854775807$）；输出定长 $d$ 位十进制字符串 |
| **收支、投资损益、划转** | 13 位整数 / $\min(6, d)$ 位小数 | 非负、可零、必填（方向由 `record_type` 决定） | 同上 |
| **汇率（`rate`）** | 14 位整数 / 16 位小数 | 必须满足 $10^{-16} \le r < 10^{14}$，必填 | 存去尾零十进制文本，禁止字典序比较 |
| **派生汇总金额**（总资产、负债、净值、收支合计） | 受计算精度限制 / $d$ 位小数 | 资产/负债非负，净值/损益可负；估值不完整时为 `null` | 不回写原表，按目标币种 $d$ 位输出 |
| **增长率、储蓄率** | 派生 / 4 位小数 | 可负可零；基数非正或数据不完整时为 `null` | 按比例传输（如 `"0.1250"`），前端百分比展示至多 1 位小数 |
| **资产占比（`share`）** | 1 位整数 / 12 位小数 | $[0, 1]$；分母非正或当期存在缺失汇率的正资产时为 `null` | 按比例字符串输出 |

### 4.2 运算、舍入与尾差保护
- **运算精度**：常规金额算术采用 **384 位有效数字**，汇率倒数与多跳路径乘积采用 **64 位有效数字**，统一采用银行家舍入（**`ROUND_HALF_EVEN`**）。
- **先折算后汇总**：每笔账户余额或流水先折算至目标币种并按目标币种小数位舍入，再进行加总。
- **拒绝隐式舍入与安全尾差修正**：
  - 文本输入（API 字符串、CSV、XLSX 文本单元格）超出币种小数位时**直接返回 422 拒绝**，不做静默截断。
  - API 请求推荐始终使用**十进制字符串**；两端后端对 JSON 原生数字（`balance`/`amount`/`rate`）均保留原始词法（Node 经 `secure-json-parse` 的 `context.source`，Python 经 `DecimalRoute` 的 `NumberToken`），避免 IEEE 754 二进制浮点破坏低位精度。
  - 仅对来自外部数值类型（JSON 数字或 Excel 数值单元格）且出现 16–17 位有效数字二进制尾差的值（如 Excel 浮点 `3704.099999999999`），按严格三重要求校验 15 位有效数字候选值（误差不超过 $\min(10^{-9},\ |v|\times 8.881784197001252\times 10^{-16},\ \text{step}/2)$），通过后方可归一化。
