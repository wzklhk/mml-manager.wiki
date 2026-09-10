# 系统架构

默认对应 2026-09-09 目录重构后的主仓库，分支进度见[项目进展](Project-Status)。

## 总体结构

```text
Vue 3 + Element Plus / Vite
        │ HTTP / JSON
Flask Blueprint
        │
Service 业务层
        │
DAO ── SQLite 动态表与 _mml_meta
```

Flask 提供 API 与生产前端静态资源。Web 导入先将上传文件写到数据库目录下的临时文件，再按 UTF-8 逐行解析 SET/ADD 命令，经 DAO 追加到 SQLite；请求结束时清理临时文件。查询、编辑和导出依赖 SQLite。双文件对比独立读取两份临时文件，在内存中计算差异，不写数据库。

## 目录职责

- `frontend/src/components`：概览、明细、编辑、上传及对比界面。
- `backend/src/app/api`：Flask 路由、输入检查及请求响应。
- `backend/src/app/service`：导入导出、排序、CRUD 与对比。
- `backend/src/app/repository`：SQLite 数据访问。
- `backend/src/app/converters`、`backend/src/app/utils`、`backend/src/app/cli`：格式转换、解析辅助与命令行入口。
- `backend/tests`：对比、接口契约、包导入、配置路径及 CLI/表格读写测试。

`backend/src/app/core` 集中配置；`resources` 包含默认 YAML；`data` 存放运行时数据库；`scripts` 包含启动、初始化和旧库复制工具。前端生产输出到 `frontend/dist`，包内不保存构建产物。没有 ORM/Pydantic/Vue Router/Pinia 实现，因此未创建相应空目录。完整迁移表见[目录迁移与验证](Directory-Refactoring)。

## 当前数据模型与限制

每个命令名对应 SQLite 表，参数映射为列，记录由 SQLite rowid 标识。`_mml_meta` 保存命令表名称、字段列表及创建/更新时间。数据保留在数据库中，不随服务重启自动清空。

导入会向已有命令表追加记录，尚无按文件或网元隔离的快照。缺少来源文件、采集时间和版本维度，也没有导入去重和整次导入事务。动态 SQL 标识符尚未统一引用与转义，含空格的命令名存在建表失败风险。

## 开发分支架构（尚未合入 main）

`codex/fastapi-backend`（`cd7185a`）改用 FastAPI Router + Uvicorn，统一解析器支持 TXT 接入和内存处理。上传文件按文件名形成多份进程内快照，可切换当前配置；日常 CRUD/导出不依赖 SQLite，DAO 代码仍保留。主分支不具备这些行为。

该存储在进程重启后清空，活动配置为进程内共享状态，不具备用户隔离；多个 worker 各有独立内存，不能直接用多 worker 获得一致的配置视图。合并前需明确持久化、会话隔离和部署策略。

## 后续模型方向

建议引入四个稳定概念：

1. 网元：厂商、网元类型、局点和管理地址等资产信息。
2. 配置快照：来源文件、采集时间、版本及校验值。
3. 配置对象：命令字、业务主键和标准化参数。
4. 关联规则：跨命令表的引用字段及业务语义。

通过快照模型，可以实现历史趋势、版本回退、基线审计和多个网元之间的横向对比。

## FastAPI 分支工作台（2026-09-11）

FastAPI 分支已接入模块化工作台及 /mml/query 路由；范围、模块接入方式和部署说明见[前端工作台](Frontend-Workbench)。main 的默认行为不受影响。
