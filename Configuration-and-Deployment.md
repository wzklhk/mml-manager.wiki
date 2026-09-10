# 配置与部署

当前后端为 Flask + SQLite。后端包与前端构建独立，根目录没有 Docker 配置，本次未新增容器方案。

## 配置位置及优先级

1. `MML_CONFIG_PATH` 指定的 YAML 文件。
2. 项目 `backend/config.yaml`（本地文件，Git 忽略）。
3. `~/.mml-manager/config.yaml`。
4. 包内 `backend/src/app/resources/config.yaml` 和代码默认值。

内置默认监听 `0.0.0.0:5000`，debug=true，日志级别 INFO；数据库默认在项目 `data/mml_config.db`。不再从 shell 当前目录隐式查找配置或决定运行数据位置。

外部 YAML 示例：

```yaml
server:
  host: 127.0.0.1
  port: 5000
  debug: false
database:
  path: ../data/mml_config.db
logging:
  level: INFO
```

此例保存为 `backend/config.yaml`。显式 YAML 的相对数据库路径仍以 YAML 所在目录为基准；原有绝对数据库路径仍然有效。配置加载会创建数据库父目录。

| 环境变量 | 用途 |
| --- | --- |
| `MML_PROJECT_ROOT` | 项目根目录；源码可编辑安装时默认从配置模块位置计算，安装 wheel 到其他目录时必须显式设置 |
| `MML_DATA_DIR` | 默认数据库所属目录，默认 `data` |
| `MML_DATABASE_PATH` | 优先于 YAML 的数据库路径 |
| `MML_STATIC_DIR` | 前端构建目录，默认 `frontend/dist` |
| `MML_CONFIG_PATH` | 外部配置文件路径 |

上述相对路径环境变量（除显式根目录本身）均按项目根目录解析。`backend/.env.example` 提供变量示例；应用不自动读取 `.env`，请由 shell 或进程管理器设置环境变量，不增加 dotenv 依赖。

上传与对比临时文件仍位于配置的数据库父目录，请求结束后清理。默认情况下它们都位于 `data/`。导出响应仍直接返回 JSON，CLI 的输出位置由用户参数决定，未引入新的日志/上传/导出持久化功能。

前端 `frontend/.env.example` 提供 `VITE_API_BASE_URL=/api`；Axios 和上传组件共享该值。默认经同源 `/api` 通信，Vite 代理目的地集中在 `frontend/vite.config.js`。跨域部署可在前端构建时指定后端完整 API 基址，Flask 原有 CORS 行为保持不变。

## 本地运行与 WSGI

根目录 `./run.sh` / `.\run.ps1` 完成构建和启动；独立启动见[快速开始](Getting-Started)。`python -m app.main` 初始化元数据并启动 Flask 内置服务器。应用对象位于 `app.main:app`，不是 ASGI 对象，不使用 Uvicorn 命令。

独立 WSGI 服务仍需显式初始化数据库：安装 backend 包后运行 `python scripts/init_db.py`，再由所选 WSGI 服务加载 `app.main:app`。本次没有引入新的服务器依赖。

## 旧部署升级

先停止旧写入进程并保留回退副本，随后迁移数据库：

```bash
python scripts/migrate_legacy_db.py converter/mml_config.db data/mml_config.db
```

该脚本使用 SQLite backup API 一致性复制、执行 integrity_check，并保留原文件；目标已存在时拒绝覆盖。自定义数据库请传入实际源路径。自定义旧 YAML 需保留服务器等设置，放到 `backend/config.yaml` 或继续设置 `MML_CONFIG_PATH`，并检查其中相对数据库路径的基准目录变化。

systemd/supervisor 的工作目录应改为 `backend`，解释器改为 `backend/.venv`，入口改为 `python -m app.main`；WSGI 更新为 `app.main:app`。旧版本的源码和虚拟环境不可代替新包安装。数据备份确认后再清理旧发布目录。

## GitHub Actions

工作流使用前端 `npm ci`、构建，后端 `pip install -e ".[test]"` 和 pytest，随后打包 backend、frontend/dist、scripts 和根目录兼容入口。虚拟环境与运行数据不打包。配置 Secrets 后仍执行原有 SSH 上传与服务管理器重启流程。

旧部署首次升级时，如果仅旧默认数据库存在，工作流停止识别到的服务管理器进程后复制到 data，保留旧文件；已有目标库时不覆盖。随后 migrate_legacy_config.py 在 backend/config.yaml 不存在时保留旧 YAML，默认已迁移数据库指向 data，自定义相对数据库路径改为指向原文件的绝对路径，保留服务器设置。自定义数据库、环境变量和手动启动进程必须按前述升级步骤处理。首次目录切换需要同步修改服务器上的服务定义；本次没有访问远端服务器执行升级。

保留原有 `DEPLOY_HOST`、`DEPLOY_USER`、`DEPLOY_SSH_KEY` 和可选的 `DEPLOY_PORT`、`DEPLOY_PATH`。未配置主机时跳过部署。实际线上 CI/部署未在本地验证。

## FastAPI 分支工作台（2026-09-11）

FastAPI 分支已接入模块化工作台及 /mml/query 路由；范围、模块接入方式和部署说明见[前端工作台](Frontend-Workbench)。main 的默认行为不受影响。
