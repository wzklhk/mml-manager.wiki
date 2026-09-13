# MML Manager Wiki

MML Manager 是一个面向核心网网元配置运维的本地 B/S 工具，用于整理、检索、转换和对比数量多、结构不统一的 MML 配置。

更新日期：2026-09-13。后端为 FastAPI，导入配置按网元/文件创建相互隔离的 SQLite 配置集；查询、编辑、删除和导出均操作当前配置集，服务重启后可以恢复。查询结果使用有容量上限的进程内 LRU 缓存加速，SQLite 始终是事实数据源。历史实现与演进见[项目进展](Project-Status)。

## 文档导航

- [项目进展](Project-Status)
- [快速开始](Getting-Started)
- [命令行转换](Command-Line-Conversion)
- [系统架构](Architecture)
- [目录迁移与验证](Directory-Refactoring)
- [配置与部署](Configuration-and-Deployment)
- [HTTP API](HTTP-API)
- [MML 配置对比](MML-Comparison)
- [项目路线图](Roadmap)

## 当前能力

- 通过后端[命令行工具](Command-Line-Conversion)将 MML 转换为 Excel/CSV 表格、JSON、SQL 或 SQLite 数据库
- 按命令字拆分为动态配置表
- Web 页面查询、按列筛选、排序、分页、编辑及 MML/CSV/Excel 导出；常用列可固定到表格左侧
- 导入多份配置为 SQLite 持久化配置集，并可切换或删除当前配置集
- 对两份 MML 文件执行新增、删除、修改和字段级差异分析
- 导入与双文件对比支持 `.mml`/`.txt`、UTF-8、UTF-8 BOM 和 GB18030
- 一键启动、开发模式及手动部署说明见[快速开始](Getting-Started)

> 文档约定：主仓库 `README.md` 只提供项目摘要和入口；架构、接口、部署及实现细节统一维护在本 Wiki。

- [前端工作台](Frontend-Workbench)
