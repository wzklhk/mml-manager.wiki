# HTTP API

本文对应 `main`（2026-09-13）的 FastAPI API。所有业务接口使用 `/api` 前缀，并提供 `/docs` 和 `/openapi.json`。

## 基础接口

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查 |
| GET | `/api/snapshots` | 获取持久化配置集列表及活动配置集 ID |
| POST | `/api/snapshots/{id}/activate` | 切换活动配置集 |
| DELETE | `/api/snapshots/{id}` | 删除配置集 |
| POST | `/api/snapshots/{id}/delete` | 删除配置集（前端兼容入口） |
| GET | `/api/cache/stats` | 获取查询缓存容量与当前占用 |
| GET | `/api/tables` | 获取当前配置集的配置表概览 |
| GET | `/api/configs` | 分页查询配置 |
| GET | `/api/configs/{id}` | 查询单条配置 |
| POST | `/api/configs` | 新增配置 |
| PUT | `/api/configs/{id}` | 更新配置 |
| DELETE | `/api/configs/{id}` | 删除配置 |
| POST | `/api/configs/batch-delete` | 批量删除配置 |
| POST | `/api/import-mml` | 解析 MML 并创建、激活配置集 |
| POST | `/api/export-mml` | 导出 MML（JSON 响应） |
| POST | `/api/export` | 导出 MML、CSV 或 Excel 文件 |
| POST | `/api/compare-mml` | 对比两份 MML 文件 |

`POST /api/import-mml` 使用 `multipart/form-data` 的 `file` 字段，并可传 `network_element`。接口接受 `.mml` 和 `.txt`（扩展名检查不区分大小写），支持 UTF-8、UTF-8 BOM 和 GB18030。内容会流式解析，在一个事务中创建并激活 SQLite 配置集；普通导入目前未设置与对比接口相同的 20 MB 限制。

单条 GET/DELETE 通过查询参数传入 `table_name`；新增/更新 JSON 使用 `table_name` 与 `config_data`。批量删除 JSON 使用 `table_name` 与 `ids`。`POST /api/export-mml` 可传 `table_name` 及 `ids` 并返回 JSON；`POST /api/export` 还接受 `format`（`mml`、`csv` 或 `xlsx`），以附件形式返回文件。

## 分页查询

`GET /api/configs` 支持以下查询参数：

- `table_name`：命令表名称。
- `page`：页码，默认 1。
- `page_size`：每页记录数，默认 20，最大值由 `cache.max_page_size` 控制。
- `sort_by`：排序字段。
- `sort_order`：`asc` 或 `desc`。
- `filters`：JSON 对象字符串，例如 `{"NAME":"MSC","STATUS":"ACTIVE"}`。

未显式指定排序字段时，系统优先使用 `ID`、`INDEX`、`SEQ`、`SEQUENCE`、`NAME`、`MOID`、`DN` 或 `OBJECTID`。

筛选只接受当前表中存在的字段；空值和未知字段会被忽略。多个字段之间使用 AND，同一字段执行不区分大小写的包含匹配；`%`、`_` 和反斜杠按普通字符处理。筛选后的 `total` 和分页页数会按匹配结果重新计算。

## 导出接口

`POST /api/export` 请求示例：

```json
{
  "format": "xlsx",
  "table_name": "ADD CELL",
  "ids": [1, 2, 3]
}
```

`format` 必填。`table_name` 省略时导出当前配置集的全部命令表；`ids` 省略时导出指定表的全部记录。响应通过 `Content-Disposition` 提供 UTF-8 文件名，并通过 `X-Export-Count` 返回导出记录数。

## 对比接口

`POST /api/compare-mml` 使用 `multipart/form-data`：

- `baseline`：基线 `.mml` 文件。
- `target`：目标 `.mml` 文件。

单个文件最大 20 MB。返回值包含全局汇总、各命令表使用的匹配字段、表级汇总及字段级差异。上传文件只用于本次内存计算，不会创建配置集或写入数据库。数据生命周期和部署限制见[系统架构](Architecture)。
