# HTTP API

所有业务接口使用 `/api` 前缀。FastAPI 还提供 `/docs` 交互式接口文档和 `/openapi.json` 规范文件。

## 基础接口

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查 |
| GET | `/api/tables` | 获取配置表概览 |
| GET | `/api/snapshots` | 获取已导入配置及当前配置 |
| POST | `/api/snapshots/{id}/activate` | 切换当前配置 |
| GET | `/api/configs` | 分页查询配置 |
| GET | `/api/configs/{id}` | 查询单条配置 |
| POST | `/api/configs` | 新增配置 |
| PUT | `/api/configs/{id}` | 更新配置 |
| DELETE | `/api/configs/{id}` | 删除配置 |
| POST | `/api/configs/batch-delete` | 批量删除配置 |
| POST | `/api/import-mml` | 解析 MML 到进程内存 |
| POST | `/api/export-mml` | 导出 MML |
| POST | `/api/compare-mml` | 对比两份 MML 文件 |

`POST /api/import-mml` 使用 `multipart/form-data` 的 `file` 字段上传文本配置，接受 `.mml` 和 `.txt` 扩展名（扩展名不区分大小写）。文件内容均按 MML 文本解析，成功后以文件名新增内存配置并自动切换到该配置，不写入 SQLite。`GET /api/snapshots` 返回配置的 ID、文件名、导入时间、命令表数和命令数。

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

- `baseline`：基线 `.mml` 或 `.txt` 文件。
- `target`：目标 `.mml` 或 `.txt` 文件。

单个文件最大 20 MB。返回值包含全局汇总、各命令表使用的匹配字段、表级汇总及字段级差异。上传文件只用于本次计算，完成后删除，不会导入数据库。
