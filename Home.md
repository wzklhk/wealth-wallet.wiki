# 财富钱包（Wealth Wallet）Wiki

欢迎来到 **Wealth Wallet（财富钱包）** 项目 Wiki。

Wealth Wallet 是一套以**余额快照为核心**的多币种个人与家庭资产负债管理系统。同一套 Vue 3 前端代码无缝运行在 **FastAPI（Python）**、**Fastify（Node.js）**、**浏览器单文件离线 HTML**、**Android 13+ 原生应用** 以及 **Google Colab** 五种场景中，全面支持多账本协作、资产负债估值、历史净值趋势、收支汇总与自定义财务分析工作台。

---

## 核心特性一览

- **快照驱动估值**：以各账户历史余额快照为基准，精确区分**实录（`UPDATED`）**、**沿用（`CARRIED_FORWARD`）**与**缺失（`MISSING`）**三种状态；负余额统一表示负债（如信用卡欠款、贷款）。
- **高精度多币种引擎**：内置 **306 种 ISO 4217 货币**（支持 0–4 位小数），数据库以最小货币单位整数持久化，计算全程使用 `Decimal` 与银行家舍入（`ROUND_HALF_EVEN`），支持多跳最短路径汇率折算与历史汇率修订追踪。
- **双后端契约对等**：提供 Python FastAPI 与 Node.js Fastify 两套独立后端，共享 7 张核心业务表、同一数据库迁移版本（`alembic_version = 0008`）、同一精度规范与 41 条路径 / 58 个操作的 OpenAPI 契约。
- **多端与离线优先**：支持服务端（SQLite/SQLCipher、MySQL 8+、PostgreSQL）、浏览器离线文件版（支持 Office Agile AES-256-CBC 加密 `.xlsx`）、浏览器 IndexedDB 版、Android 13+（本地 SQLite / 远程 HTTPS 双数据源）及 Google Colab Notebook。
- **灵活的财务分析工作台**：支持按日/周/月/季度/年粒度分析资产负债、各账本净资产、收支与多维度资产构成；支持将查询条件、图表列表与列布局保存为可复用的分析模板。
- **完善的数据交换与安全体系**：基于 `Wealth Wallet v2` Excel 规范实现全量或分模块导入导出；服务端采用 Argon2id 密码哈希、SHA-256 会话摘要、HttpOnly Cookie、同源 CSRF 校验头及基于账本角色的 RBAC 权限模型。

---

## Wiki 文档导航

### 一、项目功能与架构
| 文档 | 内容说明 |
| --- | --- |
| [项目功能详解\](Features) | 覆盖七大业务页面、账本权限、快照机制、收支规则、财务分析工作台、模板与离线能力 |
| [系统架构与运行模式\](Architecture-and-Modes) | 前后端分层架构、双后端对等设计、Server/Standalone/Android/Colab 能力对比矩阵 |
| [数据库设计与数值精度规范\](Database-and-Precision) | ER 关系图、9 张数据库表结构、迁移演进（0001–0008）及 Decimal 财务精度规范 |

### 二、HTTP API 参考手册（41 路径 / 58 接口）
| 文档 | 覆盖模块 |
| --- | --- |
| [API 总览与通用约定\](API-Overview) | 基址、认证 Cookie、`X-Wealth-Request` 头、RBAC 权限、错误码、分页与完整接口索引 |
| [API：认证与用户管理\](API-Auth-and-Users) | 健康检查、登录/登出/限流、个人资料、语言、密码、管理员用户与账本批量授权 |
| [API：账本与账户管理\](API-Ledgers-and-Accounts) | 账本 CRUD、个人偏好、归档与成员角色管理；账户 CRUD、归档与级联删除规则 |
| [API：余额快照管理\](API-Snapshots) | 快照账户列表、批量草稿、按日期分页、单笔 CRUD、批量预览（事务回滚）与批量提交 |
| [API：币种、汇率与财务记录\](API-Rates-and-Finance) | ISO 币种与双语名称、共享汇率与修订链、Frankfurter 联网报价、逐笔流水与月度汇总 |
| [API：估值报表与分析模板\](API-Reports-and-Templates) | 资产负债表、总览与财务分析接口、历史估值与资产占比计算、分析模板乐观锁 Schema |
| [API：导入导出与数据库备份\](API-Import-Export-and-Backup) | XLSX 模板、分模块导入导出（preview/mapping/scope）、SQLite 全量备份 |

### 三、部署与运维
| 文档 | 内容说明 |
| --- | --- |
| [部署、配置与运维指南\](Deployment-and-Operations) | 环境变量详解、本地启动、Docker/Nginx、GitHub Pages、Android 构建、Colab 与灾备恢复 |

---

## 快速链接

- **主仓库**：[wzklhk/wealth-wallet](https://github.com/wzklhk/wealth-wallet)
- **在线体验（浏览器纯本地文件版）**：[https://wzklhk.github.io/wealth-wallet/](https://wzklhk.github.io/wealth-wallet/)
- **离线单文件 HTML 下载**：[Latest Release](https://github.com/wzklhk/wealth-wallet/releases/latest/download/wealth-wallet.html)
- **OpenAPI 契约基线**：[`shared/contracts/openapi.json`](https://github.com/wzklhk/wealth-wallet/blob/main/shared/contracts/openapi.json)
