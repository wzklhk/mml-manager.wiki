# 配置与部署

本文对应 2026-09-11 的 `codex/fastapi-backend` 分支。后端为 FastAPI + Uvicorn，生产前端由 FastAPI 提供；根目录没有 Docker 配置。

## 配置

配置文件查找顺序如下：

1. 环境变量 `MML_CONFIG_PATH` 指向的 YAML。
2. `converter/config.yaml`。
3. `~/.mml-manager/config.yaml`。
4. 代码默认值。

默认配置为监听 `0.0.0.0:5000`、debug=true、日志级别 INFO，并保留 `database.path: mml_config.db`。相对数据库路径以实际 YAML 所在目录为基准；加载配置时会创建其父目录。

```yaml
server:
  host: 127.0.0.1
  port: 5000
  debug: false
database:
  path: mml_config.db
logging:
  level: INFO
```

`database.path` 当前不会被 Web 导入、查询、编辑或删除接口使用。它仍可供 SQLite 转换工具使用，也是未来持久化接入的预留配置；数据库文件存在并不代表 Web 快照已经落盘。

## 数据生命周期

上传内容直接读入进程内存，不写临时上传文件。成功导入后，解析结果保存为 `MemoryConfigStore` 中的内存快照；查询、编辑、删除和导出均操作当前活动快照。

- 服务重启、崩溃或重新部署后，全部快照及编辑结果丢失。
- 同一进程内的请求共享活动快照，没有用户或会话隔离。
- 多个 Uvicorn worker 各有独立数据，当前部署应保持单 worker。
- 重启前如需保留数据，应先导出 MML，重启后重新导入；目前没有自动备份和恢复。

## 启动与构建

在项目根目录运行 `./run.sh` 或 `.\run.ps1` 会安装缺失依赖、将前端构建到 `converter/static`，随后通过 `python -m converter.main` 启动 Uvicorn。`build` 仅构建前端，`start` 跳过构建并启动已有产物，`dev` 同时启动后端和 Vite 开发服务器。

生产入口是 `converter.main:app`，也可安装根目录项目后使用 `mml-manager` 命令。当前不要配置多 worker；进程管理器重启服务时也应预期内存数据被清空。

应用注册顺序固定为 API、`/static` 静态挂载、SPA 通配兜底路由。通配路由必须最后注册，否则 JavaScript 和 CSS 请求会错误返回 `index.html`，浏览器将无法加载页面。

## GitHub Actions

工作流在 `main` push 或手动触发时构建前端、安装后端依赖并打包 `converter` 与启动脚本。配置 `DEPLOY_HOST`、`DEPLOY_USER`、`DEPLOY_SSH_KEY` 后可通过 SSH 部署并重启 systemd/supervisor 服务；未配置主机时跳过部署。部署重启会清空当前内存快照。
