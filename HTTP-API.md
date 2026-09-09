# HTTP API

本文对应 main（2026-09-09 核查）的 Flask API。所有业务接口使用 `/api` 前缀；main 没有自动 OpenAPI 文档。

目录重构后路由定义位于 `backend/src/app/api/mml_controller.py`。接口 URL、方法、参数和响应保持不变，回归基线覆盖全部 11 个业务接口及 SQLite schema；详见[目录迁移与验证](Directory-Refactoring)。

## 基础接口

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查 |
| GET | `/api/tables` | 获取配置表概览 |
| GET | `/api/configs` | 分页查询配置 |
| GET | `/api/configs/{id}` | 查询单条配置 |
| POST | `/api/configs` | 新增配置 |
| PUT | `/api/configs/{id}` | 更新配置 |
| DELETE | `/api/configs/{id}` | 删除配置 |
| POST | `/api/configs/batch-delete` | 批量删除配置 |
| POST | `/api/import-mml` | 解析 MML 并追加到 SQLite |
| POST | `/api/export-mml` | 导出 MML |
| POST | `/api/compare-mml` | 对比两份 MML 文件 |

`POST /api/import-mml` 使用 `multipart/form-data` 的 `file` 字段，只接受 `.mml`（后端扩展名检查不区分大小写），按 UTF-8 逐行读取，写入 SQLite 后清理临时文件。不支持 TXT 或配置快照切换；普通导入未设置与对比相同的 20 MB 限制。

单条 GET/DELETE 通过查询参数传入 `table_name`；新增/更新 JSON 使用 `table_name` 与 `config_data`。批量删除 JSON 使用 `table_name` 与 `ids`。导出 JSON 可传 `table_name` 及 `ids`，响应为 JSON，由前端处理下载。

## 分页查询

`GET /api/configs` 支持以下查询参数：

- `table_name`：命令表名称。
- `page`：页码，默认 1。
- `page_size`：每页记录数，默认 20。
- `sort_by`：排序字段。
- `sort_order`：`asc` 或 `desc`。

未显式指定排序字段时，系统优先使用 `ID`、`INDEX`、`SEQ`、`SEQUENCE`、`NAME`、`MOID`、`DN` 或 `OBJECTID`。

## 对比接口

`POST /api/compare-mml` 使用 `multipart/form-data`：

- `baseline`：基线 `.mml` 文件。
- `target`：目标 `.mml` 文件。

单个文件最大 20 MB。返回值包含全局汇总、各命令表使用的匹配字段、表级汇总及字段级差异。上传文件只用于本次计算，完成后删除，不会导入数据库。

## 开发分支接口（尚未合入 main）

`codex/fastapi-backend` 提供 FastAPI `/docs`、`/openapi.json`，并增加 `GET /api/snapshots` 与 `POST /api/snapshots/{id}/activate`。导入与对比可接收 `.mml`/`.txt`，上传在内存处理，导入新增并激活一份内存配置。此接口契约依赖迁移分支，不适用于 main；生命周期风险见[系统架构](Architecture)。
