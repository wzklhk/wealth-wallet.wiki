# API：导入导出与数据库备份

涵盖 XLSX v2 模板下载、分模块事务导入（预览/提交）、XLSX 与 JSON 数据导出以及 SQLite 全量在线备份共 **4 个接口**。

> 所有 `POST` 请求均须附带请求头 `X-Wealth-Request: 1`。

---

## 1. 下载导入模板

### `GET /api/imports/template`
- **权限**：Auth
- **查询参数**：`ledger_id`（int > 0，可选）
- **说明**：生成按当前用户界面语言（`zh-CN` / `en`）本地化列标题的 `Wealth Wallet v2` 空白 `.xlsx` 模板。若传入 `ledger_id`（需具备该账本读权限），模板中会自动预填该账本及下属账户定义与快照矩阵列标题。
- **响应 `200`**：
  - `Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
  - `Content-Disposition: attachment; filename="wealth-wallet-template.xlsx"`

---

## 2. 导出数据（XLSX / JSON）

### `GET /api/exports/{format}`
- **权限**：Auth（按成员关系过滤可访问账本）
- **路径参数**：`format` — 仅支持 `"xlsx"` 或 `"json"`（其他值返回 `404`）
- **查询参数**：
  - `ledger_id`（int[]，可重复）：仅导出指定账本；省略时导出当前用户全部有权限的账本
  - `scope`（string，默认 `"all"`）：模块范围（用于 XLSX 导出）：

| `scope` 值 | 导出工作表内容 |
| --- | --- |
| `all` | 全量业务表（`Metadata`、`Ledgers`、`Accounts`、`Account Snapshots`、`Exchange Rates`、`Financial Records`、`FinancialAnalysisTemplates`）+ 只读计算表（`Monthly Summary`、`Balance Sheet`、`Net Worth History`）。若指定了部分 `ledger_id`，自动排除个人模板 |
| `catalog` | `Metadata` + `Ledgers` + `Accounts` |
| `snapshots` | `Metadata` + `Ledgers` + `Accounts` + `Account Snapshots` |
| `records` | `Metadata` + `Ledgers` + `Accounts` + `Financial Records` |
| `rates` | `Metadata` + `Exchange Rates` |
| `templates` | `Metadata` + `FinancialAnalysisTemplates` + 仅包含模板所引用的 `Ledgers` 与 `Accounts` 定义 |

- **响应 `200`**：
  - `format=xlsx`：返回二进制 Excel 文件（`wealth-wallet-YYYY-MM-DD.xlsx`），工作簿 `subject` 标记为 `Wealth Wallet v2`，所有金额与汇率以十进制文本输出；
  - `format=json`：返回完整 JSON 附件（`wealth-wallet-YYYY-MM-DD.json`）。
- **安全边界**：导出文件为明文，绝不包含用户密码哈希、会话令牌、签名材料、成员权限、归档审计历史或作废流水。

---

## 3. 批量导入数据（预览与提交）

### `POST /api/imports`
- **权限**：Auth（按目标账本写权限逐条校验；**批量新增共享汇率需要系统管理员权限**）
- **请求格式**：`multipart/form-data`

| 表单字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `file` | binary | 是 | - | 明文 `.xlsx` 或 `.csv`（UTF-8 / UTF-8 BOM / GB18030/GBK），大小上限 **5 MB**（超限返回 `413`），ZIP 解压声明上限 **25 MB** |
| `scope` | string | 否 | `"all"` | 选择导入模块：`all` / `catalog` / `snapshots` / `records` / `rates` / `templates` |
| `preview` | boolean | 否 | `true` | **`true` 时在事务内执行全部校验与模拟写入后回滚**；`false` 时真正落库 |
| `mapping` | string（JSON） | 否 | `"{}"` | 自定义列标题映射 JSON 对象，以标准字段名为键，如 `{"Ledgers":{"name":"我的账本名"}}` |
| `ledger_id` | int (>0) | 否 | `null` | 上传独立快照 CSV / 矩阵表时指定的目标账本 ID |

### 核心校验与事务机制
- **工作簿版本与规模**：兼容 `Wealth Wallet v2`、`v1` 及未标记旧表，拒绝未知版本；单张业务表上限 **5000 行**（快照按余额单元格条数计）；严格拒绝公式与错误单元格。
- **日期矩阵与明细双格式**：`Account Snapshots` 支持日期横表（空白跳过、`0` 实录、负数负债、支持 `-100.25 USD` 与换行备注）与旧版逐笔明细表。
- **模板切片重组**：`FinancialAnalysisTemplates` 按每片最多 15,000 Unicode 码点切片存储（`id`, `part`, `parts`, `config_json`），导入时校验连续性、映射 `ledger_key`/`account_key` 至目标 ID，同名或同 ID 但内容冲突时报错。
- **整批原子回滚**：预览模式始终回滚；提交模式下**只要存在任意一行校验/权限/冲突错误，整批全部回滚**，`saved` 返回 `false`。

### 响应 `200`（`ImportResult`）
```json
{
  "saved": false,
  "preview": true,
  "counts": {
    "ledgers": 1,
    "accounts": 4,
    "snapshots": 20,
    "rates": 2,
    "records": 6,
    "templates": 1
  },
  "errors": [
    {
      "sheet": "Account Snapshots",
      "row": 5,
      "field": "balance",
      "cell": "C5",
      "message": "..."
    }
  ]
}
```

---

## 4. SQLite 全量在线备份

### `POST /api/backups`
- **权限**：**仅系统管理员（Admin）**
- **前提**：仅当后端连接 SQLite / SQLCipher 数据库时可用；若为 MySQL 或 PostgreSQL，返回 `409` 提示使用数据库原生工具（`mysqldump` / `pg_dump`）。
- **实现机制**：
  - 释放当前只读事务后，调用 SQLite Online Backup API 在 `BACKUP_DIR` 生成一致性快照；
  - 保持与线上一致的加密模式（SQLCipher 4 加密库生成的备份同样受当前 `SQLITE_PASSWORD` 保护）；
  - 通过数据库完整性校验后直接作为文件流返回下载。
- **响应 `200`**：
  - `Content-Type: application/vnd.sqlite3`
  - `Content-Disposition: attachment; filename="wealth-wallet-....db"`
- **恢复说明**：恢复会替换整个实例全部用户数据，出于安全原因不提供 HTTP 恢复接口，须停服后通过 CLI 维护命令（带 `--confirm`）执行，详见 [部署、配置与运维指南\](Deployment-and-Operations)。
