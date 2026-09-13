# 快速开始

本文对应 2026-09-13 的 `main`。

## 环境要求

- Python 3
- Node.js 与 npm

Python 项目与依赖声明位于 `backend/pyproject.toml`，前端依赖位于 `frontend/package.json`。

## 一键启动

在项目根目录执行：

```powershell
.\run.ps1
```

Linux/macOS：

```bash
chmod +x run.sh
./run.sh
```

无参数运行会创建后端虚拟环境、安装缺失依赖、执行前端生产构建，然后启动后端。访问 `http://localhost:5000`；健康检查为 `http://localhost:5000/api/health`，OpenAPI 页面为 `http://localhost:5000/docs`。

## 运行模式

| 参数 | 行为 |
| --- | --- |
| 无参数 | 构建前端并启动后端 |
| `build` | 仅构建前端到 `backend/src/app/static` |
| `start` | 使用已有前端构建产物启动后端 |
| `dev` | 启动后端与 Vite 开发服务器 |
| `help` | 显示帮助 |

开发模式下前端为 `http://localhost:8080`，后端为 `http://localhost:5000`，Vite 将 `/api` 代理到后端。

## 数据注意事项

Web 导入接受 `.mml` 和 `.txt`，支持 UTF-8、UTF-8 BOM 与 GB18030。导入会按网元/文件创建可切换的 SQLite 配置集，配置集及其编辑结果会在服务重启后恢复。数据库默认位于项目根目录 `data/mml_config.db`；备份或迁移前请停止写入并复制该文件。详见[系统架构](Architecture)和[配置与部署](Configuration-and-Deployment)。

## 不启动 Web 服务直接转换

后端还提供独立命令行模式，可直接把 MML 文件转换为 Excel/CSV 表格、JSON、SQL 脚本或 SQLite 数据库。安装后端依赖后即可使用，无需启动 FastAPI 或构建前端。命令、参数和输出规则见[命令行转换](Command-Line-Conversion)。
