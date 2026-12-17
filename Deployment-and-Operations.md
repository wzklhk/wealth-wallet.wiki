# 部署、配置与运维指南

本页涵盖 Wealth Wallet 的环境要求、核心配置项、多形态启动与构建、Docker / Nginx 生产部署、SQLite 加密转换、灾备恢复与测试验证方法。

---

## 1. 环境要求与统一命令

- **Node.js 22.13+** 与 npm（推荐 Node 24）
- **Python 3.11+** 与 `venv`（仅 `BACKEND_TYPE=python` 或 Colab 维护工具需要）
- **JDK 21 + Android SDK**（Platform 36、Build Tools 35.0.0，仅 `APP_MODE=android` 构建需要）

根目录统一入口：Windows 使用 `.\run.ps1`，Linux / macOS 使用 `bash run.sh`（底层调用 `scripts/run.mjs`）：

| 命令 | 服务模式（`APP_MODE=server`） | 离线模式（`APP_MODE=standalone`） |
| --- | --- | --- |
| 无参数（默认） | 检查端口与依赖、执行迁移、构建并启动服务 | 构建单文件 HTML、检查并退出 |
| `prepare` | 准备前后端依赖 | 准备前端依赖 |
| `build` | 构建生产前端（`dist/server`） | 构建单文件 HTML（`dist/standalone/index.html`） |
| `start` | 使用已有构建启动前后端 | 同上 |
| `dev` | 启动 API 与 Vite 前端热更新（默认 `http://127.0.0.1:8888`） | 仅启动 Vite 热更新（无需后端） |
| `test` | 运行所选后端与前端单元测试 | 运行前端单元测试 |
| `migrate` / `demo` | 升级数据库 / 向已迁移空库显式生成演示数据（需设 `DEMO_PASSWORD`） | 拒绝数据库操作 |

---

## 2. 根目录 `.env` 核心配置项

首次安装可参考仓库根目录 `.env.example`；同名系统环境变量优先级高于 `.env`。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `APP_MODE` | `server` | `server`、`standalone` 或 `android` |
| `BACKEND_TYPE` | `python` | `python`（FastAPI）或 `node`（Fastify）；停服备份后可无缝互切 |
| `APP_ENV` | `production` | `production`、`development` 或 `server`（启用 `Secure` Cookie，须配 HTTPS） |
| `FRONTEND_HOST` / `FRONTEND_PORT` | `127.0.0.1` / `8888` | 前端监听地址与端口 |
| `BACKEND_HOST` / `BACKEND_PORT` | `127.0.0.1` / `8000` | API 监听地址与端口（不可与前端端口相同） |
| `API_BASE_URL` | `http://127.0.0.1:8000/api` | 前端代理指向的后端 `/api` 地址 |
| `DEFAULT_LANGUAGE` / `DEFAULT_CURRENCY` | `zh-CN` / `CNY` | 默认语言（`zh-CN`/`en`）与默认币种 |
| `DATABASE_URL` | `sqlite:///./data/wealth_wallet.db` | 支持 SQLite、MySQL 8+（`mysql://...`）与 PostgreSQL（`postgresql://...`） |
| `MIGRATION_DATABASE_URL` | 空 | 独立高权限迁移账号连接串（迁移完成后清除） |
| `SQLITE_ENCRYPTION` / `SQLITE_PASSWORD` | `true` / 空 | 默认 SQLCipher 4 加密；新库留空自动生成口令写入 `.env` |
| `ADMIN_PASSWORD` / `DEMO_PASSWORD` | 空 | 初始管理员或 `demo` 账号密码（8–128 字符） |
| `BACKUP_DIR` | `./backups` | SQLite 备份输出目录 |
| `STANDALONE_STORAGE` | `file` | 离线版存储后端：`file`（本地 `.xlsx`）或 `indexeddb` |
| `STANDALONE_OUTPUT_DIR` | `dist/standalone` | 单文件产物目录 |

---

## 3. 多场景部署方式

### 3.1 Docker Compose + Nginx 生产部署
仓库内置 `deploy/Dockerfile`、`deploy/nginx.conf` 与 `docker-compose.yml`：
- 容器默认运行 Node.js 后端并绑定至宿主机回环地址，通过外部 **HTTPS 反向代理（Nginx）** 对外暴露；
- 生产环境务必设置 `APP_ENV=server` 以启用 `Secure` Cookie；
- Nginx 需配置静态资源回退至 `index.html`，将 `/api/` 原样转发至后端，**保留 `Cookie` 与 `X-Wealth-Request` 头**并限制上传体积；
- 持久化挂载数据卷与备份卷，妥善另行保管 `SQLITE_PASSWORD`。

### 3.2 GitHub Pages 静态文件版
- 仓库 `Settings → Pages` 选择 **GitHub Actions** 作为发布源；
- 手动触发 `Actions → Deploy standalone wallet → Run workflow`（`.github/workflows/pages.yml`），自动测试并构建 `STANDALONE_STORAGE=file` 单文件版发布至 GitHub Pages，纯本地处理工作簿不上传数据。

### 3.3 Android 13+ 构建
设置 `APP_MODE=android`，配合 `ANDROID_BUILD_TYPE`（`debug` / `release`）与 `ANDROID_OUTPUT`（`apk` / `aab` / `both`）执行 `node scripts/run.mjs build`：
- 产物收集至 `dist/android/wealth-wallet-{debug|release}.{apk|aab}`；
- Release 构建需配置 `ANDROID_APPLICATION_ID`、`ANDROID_VERSION_CODE` 及签名参数（`ANDROID_KEYSTORE_PATH`、`ANDROID_KEY_ALIAS`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_PASSWORD`）。

### 3.4 Google Colab 运行
直接打开 `colab.ipynb`（CPU 运行时），按顺序运行单元格：
- 支持 Python 或 Node 后端，本地运行 SQLCipher 数据库，可选挂载 Google Drive 定期备份（通过 SQLite Backup API + SHA-256 校验，含父备份分叉冲突检测）；
- 可在 Notebook 内通过 `client.templates()`、`client.report()`、`client.exchange()` 进行财务分析与 Excel 交换，结束前务必调用 `wallet.stop()` 完成备份。

---

## 4. SQLite 加密转换、备份与恢复

> 执行转换或恢复前**务必先停止服务**并单独备份原数据库和 `SQLITE_PASSWORD`。

### 加密与解密转换（不修改源文件，生成校验通过的新文件）
```bash
# Node.js CLI（仓库根目录执行）
node --experimental-strip-types backend/node/src/cli.js encrypt ./data/wallet-encrypted.db
node --experimental-strip-types backend/node/src/cli.js decrypt ./data/wallet-plaintext.db

# Python CLI（仓库根目录执行）
.venv/bin/python -m backend.python.app.maintenance encrypt ./data/wallet-encrypted.db
.venv/bin/python -m backend.python.app.maintenance decrypt ./data/wallet-plaintext.db
```

### 全量备份与恢复
```bash
# 命令行备份（与线上保持相同 SQLCipher 加密模式）
node --experimental-strip-types backend/node/src/cli.js backup
.venv/bin/python -m backend.python.app.maintenance backup

# 停服恢复（先自动创建恢复前副本、校验完整性与迁移版本并清除会话）
node --experimental-strip-types backend/node/src/cli.js restore /abs/path/to/backup.db --confirm
.venv/bin/python -m backend.python.app.maintenance restore /abs/path/to/backup.db --confirm
```
MySQL / PostgreSQL 实例请使用数据库原生工具（`mysqldump`、`pg_dump`）做全库灾备。

---

## 5. 开发与契约测试验证

1. **单模式单元与接口测试**：
   ```bash
   bash run.sh test          # 测试当前所选后端 + 前端
   npm --prefix backend/node test   # Node 后端测试（可配 WEALTH_WALLET_TEST_DATABASE_URL 测 MySQL/PG）
   ```
2. **双后端跨契约一致性测试**：
   分别通过 Python 与 Node 测试并构建一次服务前端后，运行：
   ```bash
   node scripts/contract-test.mjs
   ```
   该套件使用临时 SQLite 与随机密码，自动校验两套后端全部 58 个方法/路径签名、会话安全、错误码、CRUD、Decimal 精度、报表结果及**双后端双向热切换**的一致性。
