# 配置与部署

本文对应 main 的 Flask + SQLite。核查日期：2026-09-09；启动阻塞见[快速开始](Getting-Started)，分支状态见[项目进展](Project-Status)。

## 配置文件

默认配置位于 `converter/config.yaml`：

```yaml
server:
  host: 0.0.0.0
  port: 5000
  debug: true

database:
  path: mml_config.db

logging:
  level: INFO
```

相对数据库路径以配置文件所在目录为基准。程序会自动创建数据库目录。

## 配置查找顺序

1. 环境变量 `MML_CONFIG_PATH` 指定的文件。
2. `converter/config.yaml`。
3. 用户目录下的 `.mml-manager/config.yaml`。
4. 内置默认值。

## 本地生产运行

推荐从仓库根目录执行 `./run.sh`，Windows PowerShell 执行 `.\run.ps1`。脚本会完成前端构建和后端依赖准备。手动部署时，先在 `frontend` 中执行 `npm install` 和 `npm run build`，再进入 `converter` 安装 Python 依赖并运行 `python app.py`。该入口初始化 SQLite 并按配置启动 Flask 内置服务器。前端产物生成到 `converter/static`，由同一个 Flask 进程提供，因此不需要单独部署 Web 服务器。

`python app.py` 是本地运行入口，不代表已完成生产服务配置。若使用独立 WSGI 服务，需要另行安装和配置，并显式处理数据库初始化（当前初始化位于 `__main__` 分支）。不要对 main 使用 Uvicorn/FastAPI 部署命令。

迁移分支使用 FastAPI/Uvicorn，但内存配置不能在多个 worker 间共享，评估迁移时应先按单进程验证。原文多 worker 建议不适用于该内存模型。

生产使用时建议：

- 将 `server.debug` 设为 `false`。
- 将监听地址限制在运维终端或受控管理网。
- 定期备份 SQLite 数据库；main 的导入和编辑默认持久化。
- 不要把包含敏感配置的数据库和原始网元文件提交到 Git。
- 对外提供服务前增加身份认证、访问审计和 HTTPS。

## 现有自动部署流程

`.github/workflows/deploy.yml` 在 main push 或手动触发时执行前端 `npm ci`、构建、后端依赖安装和打包；配置 `DEPLOY_HOST` 后执行 SSH 上传、解压和服务重启。需准备 `DEPLOY_USER`、`DEPLOY_SSH_KEY`，可配置 `DEPLOY_PORT`、`DEPLOY_PATH`。未配置主机时跳过部署，服务管理器不存在时仅提示手动启动。

当前流程没有后端测试步骤，且无效 `pandas>=` 会阻塞依赖安装；不能仅凭工作流存在认定部署成功。本次无法联网核实 CI、Secrets 配置或服务器状态。
