# 系统架构

本文对应 2026-09-13 的 `main`。历史实现与演进见[项目进展](Project-Status)。

## 总体结构

```text
Vue 3 + Element Plus / Vite
        │ HTTP / JSON
FastAPI Router / Uvicorn
        │
Service 业务层
        │
配置存储门面 ── 有界 LRU 缓存
        │
SQLite 持久化配置集
```

FastAPI 提供 API 与生产前端静态资源。Web 上传内容流式解析 `SET`/`ADD` 命令，在一个事务中写入 SQLite 配置集并设为当前活动配置。查询、编辑、删除和导出均操作活动配置集；双文件对比只在内存中计算差异，不创建配置集。

## 目录职责

- `frontend/src/components`：概览、明细、编辑、上传及对比界面。
- `backend/src/app/api`：FastAPI 路由、输入检查及请求响应。
- `backend/src/app/services`：导入导出、排序、筛选、CRUD 与对比等应用业务。
- `backend/src/app/repositories`：SQLite 配置集、表元数据及配置行的数据访问。
- `backend/src/app/core`：配置等跨层基础能力。
- `backend/src/app/converters`、`backend/src/app/cli`：格式转换及命令行入口。
- `backend/tests`：持久化、缓存、API、对比及转换回归测试。

`backend/src/app/main.py` 提供应用工厂、ASGI `app` 和开发服务器入口，`backend/src/app/resources/config.yaml` 提供服务、数据库、缓存和日志配置，前端生产构建输出到 `backend/src/app/static`。应用启动时初始化配置集表结构，后端作为可安装 Python 包从 `backend` 目录以 `python -m app.main` 启动。

## 当前数据模型与缓存

每次成功导入生成 UUID 配置集 ID，并保存文件名、网元名称、加载时间、命令表、字段列表和配置行；新增、修改和删除直接写入当前配置集。当前活动配置集 ID 也保存在 SQLite 中，删除活动配置集后会自动选择最近导入的剩余配置集。

表摘要、分页和单行查询可进入线程安全的有界 LRU 缓存；缓存受条目数、总字节数和单值字节数限制。缓存未命中时读取 SQLite，写操作提交后会失效相关表及配置集缓存，完整导出始终直接读取数据库。

## 当前限制

- 活动配置集仍是全局状态，没有按用户或会话隔离；多个用户切换配置集会互相影响。
- SQLite 适合本地单实例使用；多进程或高并发部署需要额外评估写锁、活动配置共享和缓存一致性。
- 双文件对比只用于当次请求，不持久化比较结果。

## 后续模型方向

建议逐步完善四个稳定概念：

1. 网元：厂商、网元类型、局点和管理地址等资产信息。
2. 配置快照：来源文件、采集时间、版本及校验值。
3. 配置对象：命令字、业务主键和标准化参数。
4. 关联规则：跨命令表的引用字段及业务语义。

在当前持久化配置集基础上，可以继续实现历史趋势、版本回退、基线审计和多个网元之间的横向对比。

## 模块化工作台

主分支已接入模块化工作台及 `/mml/query` 路由；范围、模块接入方式和部署说明见[前端工作台](Frontend-Workbench)。
