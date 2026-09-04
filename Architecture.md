# 系统架构

## 总体结构

MML Manager 采用本地 B/S 架构：

```text
Vue 3 + Element Plus
        │ HTTP / JSON
FastAPI Router
        │
Service 业务层
        │
DAO 数据访问层
        │
SQLite + 动态配置表
```

前端负责配置概览、明细操作、文件上传和差异呈现。FastAPI 提供 REST API、OpenAPI 文档和生产环境静态资源，Uvicorn 作为 ASGI 服务器。Service 层负责 MML 解析、转换、排序与对比，DAO 层集中处理 SQLite。

## 目录职责

- `frontend/src/components`：Web 界面组件。
- `converter/controller`：FastAPI 路由和请求校验。
- `converter/service`：业务规则。
- `converter/dao`：数据库操作。
- `converter/converters`：MML、表格、SQL、JSON 转换器。
- `converter/utils`：解析、格式化和排序等公共逻辑。
- `converter/cli`：命令行入口。
- `converter/tests`：后端自动化测试。

## 当前数据模型

`_mml_meta` 保存命令表名称、字段列表和时间信息。每个 MML 命令字对应一张 SQLite 动态表，参数名称映射为列，记录使用 SQLite `rowid` 标识。

命令名和参数名作为 SQLite 动态标识符时统一使用双引号引用并转义，因此支持 `NAT SWITCH`、`SFTP SERVER USER` 等包含空格的命令名。

该模型便于快速导入和展示，但目前没有网元、文件来源、采集时间和配置版本维度。重复导入会追加到同一动态表，因此不适合作为长期配置历史模型。双文件对比功能不写入数据库，以避免污染现有数据。

## 后续模型方向

建议引入四个稳定概念：

1. 网元：厂商、网元类型、局点和管理地址等资产信息。
2. 配置快照：来源文件、采集时间、版本及校验值。
3. 配置对象：命令字、业务主键和标准化参数。
4. 关联规则：跨命令表的引用字段及业务语义。

通过快照模型，可以实现历史趋势、版本回退、基线审计和多个网元之间的横向对比。
