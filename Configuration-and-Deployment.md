# 配置与部署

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

推荐从仓库根目录执行 `./run.sh`，Windows PowerShell 执行 `.\run.ps1`。脚本会完成前端构建和后端依赖准备。手动部署时，先在 `frontend` 中执行 `npm install` 和 `npm run build`，再进入 `converter` 安装 Python 依赖并运行 `python app.py`。该入口按配置启动 Uvicorn。前端产物生成到 `converter/static`，由同一个 FastAPI 进程提供，因此不需要单独部署 Web 服务器。

FastAPI 自动提供 `/docs`（Swagger UI）和 `/openapi.json`，便于开发环境调试接口。生产环境需要多进程部署时，可直接使用 `uvicorn app:app --host 0.0.0.0 --port 5000 --workers 2`；此时应关闭 `server.debug`。

生产使用时建议：

- 将 `server.debug` 设为 `false`。
- 将监听地址限制在运维终端或受控管理网。
- 启用 SQLite 持久化时定期备份数据库；默认内存快照会在进程重启后清空。
- 不要把包含敏感配置的数据库和原始网元文件提交到 Git。
- 对外提供服务前增加身份认证、访问审计和 HTTPS。
