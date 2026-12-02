# 文字实验室

一个中文文本分析小工具：输入一段中文，获得全文拼音及情感倾向评分，并按访客会话保存分析历史。不同浏览器会话的历史记录相互隔离。

本项目是「零到全栈」课程的贯穿练习，现已完成第 7.5 节的存储升级：数据存储已从 SQLite 迁移至 PostgreSQL 16。

> 本 README 按课程 7.5 要求整理，并适配当前阿里云 Ubuntu 用户 `admin` 及 HTTP 访问环境（`http://101.132.189.39`）。

## 技术栈

- 前端：Next.js（静态导出）+ React
- 后端：FastAPI + Uvicorn + psycopg
- 中文分析：pypinyin（拼音）+ SnowNLP（情感）
- 数据存储：PostgreSQL 16；通过会话 Cookie 区分不同访客
- 部署：Ubuntu 24.04 + Nginx（静态文件及 `/api/` 反向代理）+ systemd（服务管理）

## 项目结构

| 路径 | 内容 |
| --- | --- |
| `app/`、`components/` | 页面和 React 组件 |
| `css/`、`data/` | 样式和静态数据 |
| `backend/main.py` | 分析和历史记录 API |
| `backend/storage.py` | PostgreSQL 连接、建表和读写 |
| `backend/migrate.py` | SQLite 历史数据迁移至 PostgreSQL 的一次性脚本 |
| `backend/requirements.txt` | 后端 Python 依赖 |

## 功能与接口

- 首页：通过 `GET /api/profile` 获取展示内容。
- 文字实验室：通过 `POST /api/analyze` 生成文本分析结果并写入 PostgreSQL。
- 历史记录：通过 `GET /api/history` 查看当前会话的历史。
- 开发文档：FastAPI 本地提供 `/docs`；生产环境 Nginx 只代理 `/api/`，不对公网转发 `/docs`。

## 准备环境和配置

要求：Node.js 18.18+、Python 3.10+、PostgreSQL 16。

### 1. 准备 PostgreSQL 16 用户和库

先启动 PostgreSQL 16 服务，以超级用户 `postgres` 连接后创建项目专属用户和数据库（必须指定 `OWNER`，避免 PostgreSQL 15+ 建表时报 `permission denied for schema public`）：

```sql
CREATE USER textlab_backend;
CREATE DATABASE textlab OWNER textlab_backend;
```

在同一个 `psql` 会话里为项目用户设置密码（避免明文密码留进历史记录）：

```sql
\password textlab_backend
```

### 2. 环境变量说明

实际配置文件不纳入 Git，请参考根目录 `.env.example` 与 `backend/.env.example` 创建。

| 配置项 | 所在文件 | 本地开发 | 当前生产环境 |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | `.env.local` / `.env.production` | `http://localhost:8000` | 留空，浏览器使用同源相对路径 `/api/` |
| `ALLOWED_ORIGINS` | `backend/.env` | `http://localhost:3000` | `http://101.132.189.39` |
| `DATABASE_URL` | `backend/.env` | `postgresql://textlab_backend:本地密码@localhost:5432/textlab` | `postgresql://textlab_backend:服务器密码@localhost:5432/textlab` |

> 注意：`NEXT_PUBLIC_` 前缀变量会打包进浏览器端代码，绝不能放密码或密钥；后端 `backend/.env` 含数据库密码，线上应执行 `chmod 600 .env` 收紧权限。

## 本地运行

在项目根目录打开两个终端：

**1. 启动后端（终端 1）**

Windows（PowerShell）：

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
fastapi dev
```

macOS / Ubuntu：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
fastapi dev
```

后端默认监听 `http://localhost:8000`（首次启动会自动创建 `history` 表与索引）。

**2. 启动前端（终端 2）**

```bash
npm install
npm run dev
```

浏览器打开 `http://localhost:3000`。

## 部署到服务器

以下针对当前阿里云 Ubuntu 24.04 环境（用户 `admin`，目录 `/home/admin/zero-to-tech`）：

1. **PostgreSQL 16**：使用 `apt` 安装并启用 `postgresql` 服务，按上文创建 `textlab_backend` 用户与 `textlab` 库（`OWNER textlab_backend`），仅允许本机 `localhost:5432` 访问。
2. **前端**：在项目根目录准备 `.env.production`（`NEXT_PUBLIC_API_BASE_URL=` 留空，确认无 `.env.local` 覆盖），执行 `npm install && npm run build`，产物输出至 `out/`。
3. **后端**：在 `backend/` 激活 `.venv` 安装 `requirements.txt`，配置 `backend/.env`（并 `chmod 600 .env`），由 `/etc/systemd/system/zero-backend.service` 托管运行：

```ini
[Unit]
Description=zero-to-tech backend

[Service]
User=admin
WorkingDirectory=/home/admin/zero-to-tech/backend
ExecStart=/home/admin/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
Restart=always

[Install]
WantedBy=multi-user.target
```

4. **Nginx**：根目录指向 `/home/admin/zero-to-tech/out`，页面路由使用 `try_files $uri $uri.html $uri/ =404;`，`/api/` 反向代理至 `http://127.0.0.1:8000`（不加尾部 `/`）。
5. **防火墙**：公网仅开放 TCP `22`（SSH）和 `80`（HTTP；后续启用 HTTPS 时再开 `443`）。**绝不对公网开放 `8000`（后端）和 `5432`（PostgreSQL）端口。**

## 日常发布

```bash
cd ~/zero-to-tech
git pull

# 改动前端代码或配置时
npm run build

# 改动后端依赖时（在 backend/.venv 激活状态下）
pip install -r backend/requirements.txt

# 改动后端代码或配置时
sudo systemctl restart zero-backend
```

## 常用运维命令

```bash
# 后端进程与日志
sudo systemctl status zero-backend
sudo systemctl restart zero-backend
sudo journalctl -u zero-backend -n 50

# PostgreSQL 服务与连库检查
sudo systemctl status postgresql
psql -h localhost -p 5432 -U textlab_backend -d textlab

# Nginx 检查与重载
sudo nginx -t
sudo systemctl reload nginx

# 服务器内存与高占用进程排查
free -h
ps aux --sort=-%mem | head -n 10
```

## 课程参考

- [零到全栈：7.1 先上线](https://xn--ygr25xpohxwz.com/zero-to-fullstack/lessons/module-7-1/)
- [零到全栈：7.2 systemd 与 Nginx 反向代理](https://xn--ygr25xpohxwz.com/zero-to-fullstack/lessons/module-7-2/)
- [零到全栈：7.5 把存储从 SQLite 切换到 PostgreSQL](https://xn--ygr25xpohxwz.com/zero-to-fullstack/lessons/module-7-5/)
- [老师的 GitHub 配套代码仓库](https://github.com/joylibo/zero-to-tech-demos)