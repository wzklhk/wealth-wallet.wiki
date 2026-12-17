# 系统架构与运行模式

Wealth Wallet 采用**模块化单体 + 统一存储适配器（Repository Adapter）**架构，使同一套 Vue 3 业务界面能够在服务端（双后端）、浏览器纯离线环境、Android 原生应用及 Google Colab 中共享一致的数据校验与财务计算语义。

---

## 1. 整体分层架构

```mermaid
flowchart TB
    subgraph UI["Vue 3 前端界面层（frontend/src/views & components）"]
        V1[总览 / 财务分析 / 账本 / 账户 / 快照 / 财务记录 / 设置]
        S1[Pinia Store & Services]
    end

    subgraph ADAPTER["编译期适配器（#wallet-adapter → repositories/）"]
        A1[api.ts<br/>HTTP Axios 会话]
        A2[local.ts<br/>内存模型 + XLSX / IndexedDB]
        A3[android.ts<br/>Capacitor WalletPlugin / 原生 HTTPS]
    end

    subgraph SHARED["共享领域层（shared/）"]
        D1[domain/numeric.js & currencies.json<br/>384位 Decimal / 306币种]
        D2[domain/report-engine.js & workbook-format.js<br/>估值/报表/XLSX v2]
        D3[contracts/openapi.json & schemas/database.json<br/>41路径58接口 / 0008版本]
    end

    subgraph BACKEND["双对等 HTTP 后端（任选其一）"]
        B1[Python: FastAPI + SQLAlchemy + Alembic + openpyxl]
        B2[Node.js: Fastify + Knex + Zod + ExcelJS]
    end

    subgraph STORAGE["持久化存储"]
        ST1[(SQLite / SQLCipher 4)]
        ST2[(MySQL 8+ / PostgreSQL)]
        ST3[(本地明文/加密 .xlsx<br/>或浏览器 IndexedDB)]
        ST4[(Android 私有 SQLite<br/>wallet.db)]
    end

    UI --> S1 --> ADAPTER
    A1 -->|/api 同源代理| BACKEND
    A2 --> ST3
    A3 -->|Local 模式| ST4
    A3 -->|Remote 模式| BACKEND
    BACKEND --> ST1
    BACKEND --> ST2
    A2 -.共用.-> SHARED
    B2 -.直接依赖.-> SHARED
    B1 -.遵循同一规范.-> SHARED
```

---

## 2. 技术栈与目录结构

| 层级 | 技术栈 | 核心目录 |
| --- | --- | --- |
| **前端 UI** | Vue 3、TypeScript、Pinia、Vue Router、Vue I18n、Element Plus、ECharts、Vite | `frontend/src/` |
| **共享领域层** | ESM 纯 JS、decimal.js、JSON Schema、OpenAPI 3.1 | `shared/domain/`, `shared/contracts/`, `shared/schemas/` |
| **Python 后端** | FastAPI、SQLAlchemy 2、Pydantic v2、Alembic、Argon2、sqlcipher3、openpyxl、Babel | `backend/python/` |
| **Node.js 后端** | Fastify、Knex、Zod、Argon2、better-sqlite3-multiple-ciphers、ExcelJS、csv-parse | `backend/node/` |
| **Android 壳工程** | Capacitor 8.7.1、Android Gradle Plugin 8.13、Kotlin、OkHttp、SQLiteOpenHelper | `frontend/android/` |
| **Colab 运行时** | Python 运维脚本、SQLite Backup API、Google Drive 版本归档、共享前端查询桥接 | `colab/`, `colab.ipynb` |
| **统一启动与测试** | Node.js 启动器、前后端契约测试与浏览器 E2E 测试 | `scripts/`, `run.sh`, `run.ps1` |

### 关键架构设计原则
1. **构建期静态隔离**：根启动器 `scripts/run.mjs` 通过 `frontend/mode.mjs` 解析 `.env`，Vite 构建时仅白名单注入 `WALLET_LOCAL`、`WALLET_STORAGE`、`WALLET_ANDROID` 等非敏感开关，并将 `#wallet-adapter` 静态解析至 `api.ts`、`local.ts` 或 `android.ts`，**绝不将数据库密码或服务端环境变量泄露给前端**。
2. **双后端零耦合但严格契约对等**：Python 与 Node.js 后端互不导入、互不调用，但共享：
   - 相同的 7 张核心业务表与 2 张运行表；
   - 相同的 `alembic_version`（当前 `0008`）与 SQLCipher 4 数据库格式（停服后可仅改 `BACKEND_TYPE` 无缝互切）；
   - 相同的 OpenAPI 契约（`shared/contracts/openapi.json`），通过 `scripts/contract-test.mjs` 自动化验证两端双向切换与响应一致性。
3. **前端独立静态服务与同源代理**：生产服务模式下，`frontend/run.mjs`（或 Nginx）独立托管 `dist/server`，并将 `/api` 透明代理至后端，浏览器仅与同源通信。

---

## 3. 五种运行模式对比

| 能力维度 | Server 模式（Python / Node） | Standalone 文件版（`file`） | Standalone 浏览器版（`indexeddb`） | Android Local / Remote | Colab 运行环境 |
| --- | --- | --- | --- | --- | --- |
| **典型入口** | `bash run.sh` / Docker | 双击 `dist/standalone/index.html` 或 GitHub Pages | 双击 `dist/standalone/index.html` | Android 13+ APK / AAB | `colab.ipynb` |
| **7 大业务页面与图表** | 完整支持 | 完整支持 | 完整支持 | 完整支持 | 完整支持 + Notebook API |
| **数据存储** | SQLCipher / SQLite / MySQL / PostgreSQL | 本地明文或 Agile 加密 `.xlsx` | 浏览器 IndexedDB（按路径隔离） | 私有 `wallet.db` / 远程服务器 | 本地 SQLCipher + 可选 Drive 备份 |
| **多用户、RBAC 共享、审计** | 支持 | 隐藏（单钱包） | 隐藏（单钱包） | Local 隐藏 / Remote 支持 | 支持 |
| **归档历史与汇率修订链** | 支持 | 不保留（修正覆盖） | 不保留（修正覆盖） | Local 不保留 / Remote 支持 | 支持 |
| **联网参考汇率** | 支持（Frankfurter） | 不支持（纯离线） | 不支持（纯离线） | Local 不支持 / Remote 支持 | 支持 |
| **分析模板持久化** | `users.analysis_json` | 随 `.xlsx` 保存 | IndexedDB 事务存储 | `wallet.db` v2 / 远程用户表 | `users.analysis_json` |
| **数据规模建议** | 无硬限制（支持大库） | 单表 ≤ 5000 行，文件 ≤ 5 MB | 单表 ≤ 5000 行 | Local ≤ 5000 行 / Remote 无限制 | 个人与家庭规模 |
| **备份与灾备** | SQLite 加密备份 / DB 原生工具 + XLSX/JSON | 加密 `.xlsx` 文件副本 | 导出加密 `.xlsx` | XLSX v2 跨端交换 | SQLite Backup API + Drive SHA-256 校验 |

---

## 4. 关键运行形态实现细节

### 4.1 浏览器离线单文件模式（Standalone）
- `frontend/single-file.ts` 在 Vite 构建阶段将所有动态导入合并为单个 IIFE，内联全部 CSS 与 JS，生成零外部依赖的单一 HTML（使用 Hash 路由 `file:///.../index.html#/`）。
- **事务级内存模型**：`excel/session.ts` 与 `excel/requests.ts` 在内存副本中执行完整校验与批量计算，全部通过后才原子替换当前状态；IndexedDB 模式使用修订号乐观锁防止多标签页写覆盖。
- **Office Agile Encryption**：`excel/fileCrypto.ts` 与 `excel/crypto.worker.ts` 在 Web Worker 中基于 Web Crypto API 实现符合 MS-OFFCRYPTO 规范的 AES-256-CBC + SHA-512（100,000 次迭代）加密与解密，产物可直接在 Microsoft Excel 中凭密码打开。

### 4.2 Android 13+ 双模式架构
- 工程位于 `frontend/android`（minSdk 33，targetSdk 36），复用了根前端 `package-lock.json` 与离线 Decimal 报表引擎。
- **Local 模式**：所有写入经 Capacitor `WalletPlugin` 原子提交至应用私有 `wallet.db`（禁用 Android 系统备份与设备迁移），使用系统文档选择器导入/导出，经 `FileProvider` 分享。
- **Remote 模式**：仅接受受系统信任证书的 **HTTPS** 站点根地址（拒绝明文 HTTP 与重定向）；通过原生 **OkHttp** 直接请求 `/api`，规避 WebView 跨域 Cookie 限制，会话 Cookie 使用 **Android Keystore AES-GCM** 密钥按站点加密存储，不持久化明文密码。

### 4.3 安全与认证架构（Server 模式）
- **密码存储**：Argon2id 哈希；登录校验不存在用户时执行 `DUMMY_HASH` 恒定耗时验证，抵御用户名枚举时间侧信道。
- **登录限流**：基于 `login_limits` 持久化窗口（5 分钟滚动窗口），限制单 IP 最多 30 次、单用户名最多 8 次尝试，超限返回 `429 Too Many Requests` 与 `Retry-After` 头。
- **会话管理**：生成 32 字节随机令牌，服务端仅存储其 **SHA-256 摘要**（有效期 7 天）；浏览器通过 `wealth_session` Cookie 携带，强制 `HttpOnly`、`SameSite=Strict`，生产环境（`APP_ENV=server`）强制 `Secure`。
- **CSRF 与安全响应头**：
  - 所有 `/api/*` 写请求（`POST`/`PUT`/`PATCH`/`DELETE`）必须携带 `X-Wealth-Request: 1`，否则直接返回 `403`。
  - 统一附加 `X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Referrer-Policy: no-referrer`；API 响应强制 `Cache-Control: no-store`；HTML 入口附加严格 `Content-Security-Policy`。
