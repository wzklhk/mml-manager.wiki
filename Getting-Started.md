# 快速开始

当前主仓库为 Flask + SQLite，采用 `backend/src/app` 可安装包与独立 Vue/Vite 前端。FastAPI 分支未在本次目录重构中合并。

## 环境

Python 3.10+、Node.js 和 npm。Python 依赖声明在 `backend/pyproject.toml`，测试依赖为 `test` extra；前端依赖及锁文件在 `frontend/`。

## 一键启动

仓库根目录：

```bash
./run.sh
```

Windows PowerShell：

```powershell
.\run.ps1
```

根目录入口转发到 `scripts/run.sh` / `scripts/run.ps1`。无参数时安装缺失的前端依赖、构建 `frontend/dist`、创建 `backend/.venv`、安装后端可编辑包并启动。访问 `http://localhost:5000`。

| 参数 | 行为 |
| --- | --- |
| `build` | 仅构建前端 |
| `start` | 安装后端包并启动，要求已有 `frontend/dist/index.html` |
| `dev` | 启动后端与 Vite，前端访问 `http://localhost:8080/static/` |
| `help` | 查看帮助 |

后端包每次启动时执行安装检查，不再使用 `.deps_installed` 标记。前端仍仅在缺少 node_modules 时安装；依赖声明或锁文件变化后执行 `npm ci`。前端未改动可使用 `start` 跳过打包。

## 后端独立启动

```bash
cd backend
python -m venv .venv
```

Linux/macOS：

```bash
source .venv/bin/activate
```

Windows PowerShell：

```powershell
.\.venv\Scripts\Activate.ps1
```

安装并启动：

```bash
python -m pip install -e ".[test]"
python -m app.main
```

也可运行安装后提供的 `mml-manager` 命令。安装完成后不依赖当前目录查找 Python 包。默认数据库为仓库 `data/mml_config.db`，源码资源中不保存数据库。

## 前端独立开发与构建

在另一个终端：

```bash
cd frontend
npm ci
npm run dev
```

Vite 默认端口 8080，保留 `/static/` 基址，`/api` 代理到后端 5000 端口。生产构建：

```bash
npm run build
```

产物写入 `frontend/dist`，后端同时提供首页、静态文件及 API；健康检查为 `http://localhost:5000/api/health`。

## CLI 与测试

后端安装到当前 Python 环境后，可从任意目录执行：

```bash
python -m app.cli.to_json input.mml -o output.json
python -m app.cli.to_sql input.mml -o output.sql
python -m app.cli.to_xls input.mml --both
python -m app.cli.to_mml input.json -o output.mml
```

对应命令为 `mml-to-json`、`mml-to-sql`、`mml-to-xls`、`mml-to-mml`。CLI 用户指定输入输出路径仍按 shell 当前目录解释，这是命令行文件参数的原有行为。

在 backend 运行：

```bash
python -m pytest tests -q
```

Windows 若共享临时目录有权限冲突，可用 `--basetemp=../data/pytest-local` 指定专用测试目录（pytest 会清空该目录，勿指定业务数据目录）。

Web 导入仍仅接受 `.mml`、按 UTF-8 逐行读取并追加至 SQLite；对比支持的编码/跨行能力与导入不同。详见 [HTTP API](HTTP-API) 和 [MML 配置对比](MML-Comparison)。
