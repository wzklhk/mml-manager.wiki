# 系统架构

本页对应 2026-09-11 的 `codex/fastapi-backend` 分支。历史 Flask/SQLite 主线状态见[项目进展](Project-Status)。

## 总体结构

```text
Vue 3 + Element Plus / Vite
        │ HTTP / JSON
FastAPI Router / Uvicorn
        │
Service 业务层
        │
MemoryConfigStore ── 进程内多配置快照
```

FastAPI 提供 API 与生产前端静态资源。Web 上传内容直接读入内存，解析 `SET`/`ADD` 命令后创建一份命名快照并设为当前活动配置。查询、编辑、删除和导出均操作活动快照；双文件对比也只在内存中计算差异，不创建快照。

## 目录职责

- `frontend/src/components`：概览、明细、编辑、上传及对比界面。
- `converter/api`：FastAPI 路由、输入检查及请求响应。
- `converter/services`：导入导出、排序、CRUD 与对比等应用业务。
- `converter/repositories`：可替换的数据访问实现；当前保留 SQLite 工具实现。
- `converter/core`：配置等跨层基础能力。
- `converter/converters`、`converter/utils`：格式转换与解析辅助。
- `converter/tests`：内存导入、快照切换、对比及转换回归测试。

`converter/main.py` 提供应用工厂、ASGI `app` 和开发服务器入口，`converter/config.yaml` 提供服务、数据库路径和日志配置，前端生产构建输出到 `converter/static`。后端已成为可安装 Python 包，内部统一使用包相对导入，启动不再修改 `sys.path`。其中数据库路径目前只会被配置加载器解析并确保父目录存在，并未接入 Web 导入、查询或 CRUD 调用链。

## 当前数据模型与限制

`MemoryConfigStore` 用 Python 字典保存所有快照。每次成功导入生成 UUID 快照 ID、文件名、加载时间、命令表及递增行 ID，并自动激活新快照；新增、修改和删除只更新活动快照。

当前没有落盘、启动恢复或自动保存机制。因此：

- 服务正常重启、崩溃或重新部署都会丢失全部导入和编辑结果。
- 活动快照由同一进程内的所有请求共享，没有按用户或会话隔离。
- 每个 Uvicorn worker 拥有独立存储，快照列表与活动配置可能不一致，当前应使用单 worker。
- `database.path` 以及 SQLite 转换工具不等于 Web 数据持久化；转换器可生成 SQLite/SQL 输出，但导入接口不会调用它们。

## 后续模型方向

建议引入四个稳定概念：

1. 网元：厂商、网元类型、局点和管理地址等资产信息。
2. 配置快照：来源文件、采集时间、版本及校验值。
3. 配置对象：命令字、业务主键和标准化参数。
4. 关联规则：跨命令表的引用字段及业务语义。

通过快照模型，可以实现历史趋势、版本回退、基线审计和多个网元之间的横向对比。

## FastAPI 分支工作台（2026-09-11）

FastAPI 分支已接入模块化工作台及 /mml/query 路由；范围、模块接入方式和部署说明见[前端工作台](Frontend-Workbench)。main 的默认行为不受影响。
