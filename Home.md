# MML Manager Wiki

MML Manager 是一个面向核心网网元配置运维的本地 B/S 工具，用于整理、检索、转换和对比数量多、结构不统一的 MML 配置。

核查日期：2026-09-11。当前文档以正在开发的 `codex/fastapi-backend` 分支为准：后端为 FastAPI，导入配置以多快照形式保存在进程内存中，Web 导入和 CRUD 暂未接入 SQLite。服务重启会清空全部快照，多 worker 之间也不共享数据。历史 Flask/SQLite 主线状态见[项目进展](Project-Status)。

## 文档导航

- [项目进展](Project-Status)
- [快速开始](Getting-Started)
- [系统架构](Architecture)
- [目录迁移与验证](Directory-Refactoring)
- [配置与部署](Configuration-and-Deployment)
- [HTTP API](HTTP-API)
- [MML 配置对比](MML-Comparison)
- [项目路线图](Roadmap)

## 当前能力

- MML 与 Excel、CSV、SQL、JSON 相互转换
- 按命令字拆分为动态配置表
- Web 页面查询、排序、分页、编辑及导出配置
- 导入多份配置为内存快照，并可切换当前活动配置
- 对两份 MML 文件执行新增、删除、修改和字段级差异分析
- 导入与双文件对比支持 `.mml`/`.txt`、UTF-8、UTF-8 BOM 和 GB18030
- 一键启动、开发模式及手动部署说明见[快速开始](Getting-Started)

> 文档约定：主仓库 `README.md` 只提供项目摘要和入口；架构、接口、部署及实现细节统一维护在本 Wiki。

- [前端工作台（FastAPI 分支）](Frontend-Workbench)
