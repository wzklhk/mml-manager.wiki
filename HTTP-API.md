# HTTP API

本文对应 `codex/fastapi-backend`（2026-09-11）的 FastAPI API。所有业务接口使用 `/api` 前缀，并提供 `/docs` 和 `/openapi.json`。

## 基础接口

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查 |
| GET | `/api/snapshots` | 获取内存配置快照列表及活动快照 ID |
| POST | `/api/snapshots/{id}/activate` | 切换活动快照 |
| GET | `/api/tables` | 获取配置表概览 |
| GET | `/api/configs` | 分页查询配置 |
| GET | `/api/configs/{id}` | 查询单条配置 |
| POST | `/api/configs` | 新增配置 |
| PUT | `/api/configs/{id}` | 更新配置 |
| DELETE | `/api/configs/{id}` | 删除配置 |
| POST | `/api/configs/batch-delete` | 批量删除配置 |
| POST | `/api/import-mml` | 解析 MML 并创建、激活内存快照 |
| POST | `/api/export-mml` | 导出 MML |
| POST | `/api/compare-mml` | 对比两份 MML 文件 |

`POST /api/import-mml` 使用 `multipart/form-data` 的 `file` 字段，接受 `.mml` 和 `.txt`（扩展名检查不区分大小写），支持 UTF-8、UTF-8 BOM 和 GB18030。上传内容读入内存，解析成功后创建并激活快照，不写 SQLite；普通导入目前未设置与对比接口相同的 20 MB 限制。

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

单个文件最大 20 MB。返回值包含全局汇总、各命令表使用的匹配字段、表级汇总及字段级差异。上传文件只用于本次内存计算，不会创建配置快照或写入数据库。数据生命周期和多 worker 限制见[系统架构](Architecture)。
