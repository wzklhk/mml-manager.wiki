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
进程内配置快照 ── 可选持久化 ── SQLite
```

前端负责配置概览、明细操作、文件上传和差异呈现。FastAPI 提供 REST API、OpenAPI 文档和生产环境静态资源，Uvicorn 作为 ASGI 服务器。Service 层负责 MML 解析、转换、排序与对比；上传内容直接读入进程内存，当前配置保存在内存快照中，查看、编辑、导出和文件对比不依赖临时文件或 SQLite。DAO 层只负责可选的 SQLite 持久化。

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

导入 `.mml` 或 `.txt` 文件时，系统会解析所有以 `ADD` 或 `SET` 开头、以引号外分号结束的命令，并按上传文件名新增一份内存配置快照。命令名允许包含空格；参数值支持单引号或双引号，且引号内允许空格、逗号、等号和分号。用户可在页面顶部切换已导入的配置；进程重启后全部内存快照会清空。

需要持久化时，`_mml_meta` 保存命令表名称、字段列表和时间信息。每个 MML 命令字对应一张 SQLite 动态表，参数名称映射为列，记录使用 SQLite `rowid` 标识。

命令名和参数名作为 SQLite 动态标识符时统一使用双引号引用并转义，因此支持 `NAT SWITCH`、`SFTP SERVER USER` 等包含空格的命令名。

SQLite 模型目前没有网元、文件来源、采集时间和配置版本维度，因此只作为可选持久化基础，不参与日常查看或双文件对比。

## 后续模型方向

建议引入四个稳定概念：

1. 网元：厂商、网元类型、局点和管理地址等资产信息。
2. 配置快照：来源文件、采集时间、版本及校验值。
3. 配置对象：命令字、业务主键和标准化参数。
4. 关联规则：跨命令表的引用字段及业务语义。

通过快照模型，可以实现历史趋势、版本回退、基线审计和多个网元之间的横向对比。
