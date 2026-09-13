# 配置与部署

本文对应 2026-09-13 的 `main`。后端为 FastAPI + Uvicorn，生产前端由 FastAPI 提供；根目录没有 Docker 配置。

## 配置

配置文件查找顺序如下：

1. 环境变量 `MML_CONFIG_PATH` 指向的 YAML。
2. `backend/src/app/resources/config.yaml`。
3. `~/.mml-manager/config.yaml`。
4. 代码默认值。

代码默认监听 `0.0.0.0:5000`、debug=true、日志级别 INFO；仓库内置 YAML 将主机覆盖为 `localhost`。数据库默认写入项目根目录 `data/mml_config.db`。相对数据库路径以实际 YAML 所在目录为基准；加载配置时会创建其父目录。

```yaml
server:
  host: localhost
  port: 5000
  debug: true
database:
  path: ../../../../data/mml_config.db
cache:
  max_entries: 512
  max_bytes: 67108864
  max_value_bytes: 2097152
  max_page_size: 500
logging:
  level: INFO
```

`cache.max_entries`、`cache.max_bytes` 和 `cache.max_value_bytes` 分别限制缓存条目数、总容量和单项容量；`cache.max_page_size` 限制服务端允许返回的单页最大行数。完整配置集不进入缓存，数据库始终是事实数据源。

## 数据生命周期

上传内容不写临时上传文件。成功导入后，解析结果在一个事务中写入 SQLite；查询、编辑、删除和导出均操作当前活动配置集。

- 服务重启后会从数据库恢复配置集及当前活动配置集。
- 同一实例的请求共享活动配置集，没有用户或会话隔离。
- 建议本地单实例、单 worker 部署；多进程会各自维护查询缓存，并增加 SQLite 写入竞争。
- 备份或迁移时应停止写入并复制 `data/mml_config.db`；仍建议在重要修改前导出 MML/CSV/Excel 作为可读备份。

## 启动与构建

在项目根目录运行 `./run.sh` 或 `.\run.ps1` 会安装缺失依赖、将前端构建到 `backend/src/app/static`，随后从 `backend` 目录通过 `python -m app.main` 启动 Uvicorn。`build` 仅构建前端，`start` 跳过构建并启动已有产物，`dev` 同时启动后端和 Vite 开发服务器。

ASGI 入口是 `app.main:app`。配置集会跨重启保留，但当前仍建议单 worker，以避免全局活动配置与各进程缓存带来的行为差异。

应用注册顺序固定为 API、`/static` 静态挂载、SPA 通配兜底路由。通配路由必须最后注册，否则 JavaScript 和 CSS 请求会错误返回 `index.html`，浏览器将无法加载页面。

## GitHub Actions

工作流在 `main` push 或手动触发时构建前端、安装后端依赖并打包 `backend` 与根目录启动脚本。配置 `DEPLOY_HOST`、`DEPLOY_USER`、`DEPLOY_SSH_KEY` 后可通过 SSH 部署并重启 systemd/supervisor 服务；未配置主机时跳过部署。部署时应将生产数据库放在不会被发布包覆盖的位置，并通过 `MML_CONFIG_PATH` 指向相应配置。
