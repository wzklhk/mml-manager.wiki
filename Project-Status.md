# 项目进展（2026-09-11）

## FastAPI 分支最新状态（2026-09-11）

当前工作分支为 `codex/fastapi-backend`，已迁移到 FastAPI/Uvicorn，并加入模块化前端工作台、多份导入配置快照和活动配置切换。Web 配置管理的数据源是进程内 `MemoryConfigStore`：导入、查询、编辑、删除和导出都不写 SQLite。`database.path` 虽仍存在于 YAML 和配置加载器中，但尚未接入 Web 数据调用链。

这意味着服务重启或重新部署会丢失全部快照及编辑结果；多个 worker 各自保存独立数据；同一进程内的用户共享活动快照。持久化、启动恢复和用户隔离仍是待实现项。详细调用链和部署限制见[系统架构](Architecture)与[配置和部署](Configuration-and-Deployment)。

## 目录重构更新（2026-09-09）

当前代码已整理为独立 `backend/src/app` Python 包、`frontend` Vue/Vite 工程、`data` 运行数据及 `scripts` 工具。保留 Flask/SQLite，未合入 FastAPI 分支。依赖声明、dev 启动命令、包导入、静态目录和工作流已修正；详细迁移及验证见[目录迁移与验证](Directory-Refactoring)。下文原核查记录用于保留分支背景，已解决的工程问题见对应表格标注。

## 原核查范围与依据

本页以本地 `D:/workspace/mml-manager` 的 `main`、任务开始时提交 `33159e4` 为基准。核查了 README、组件 README、全部 Wiki 页面、后端路由/服务/DAO/转换器、前端组件、启动脚本、测试和部署工作流。主仓库未发现已跟踪的 `docs/` 文档；详细文档位于独立 Wiki 仓库，核查起点为 `10baaa4`。任务开始时两个仓库均无未提交改动。

本地 `origin/main` 与上述主分支提交相同，但这只是缓存引用。尝试 `git ls-remote`、GitHub API 和网页读取均未能获取远端数据（DNS/页面获取失败），且未安装 `gh`；因此 Issue/PR 数量、合并状态和线上 CI/部署结果均未确认，不能据此断言没有待办或 PR。

## 项目定位与目标

面向核心网网元配置运维的本地 B/S 工具，帮助运维人员整理、检索、转换和比较结构不统一的 MML。当前重点是离线配置管理与差异分析；资产建模、配置历史、规则检查和变更闭环属于后续目标。

## 主分支已完成

| 能力 | 当前实现与证据 |
| --- | --- |
| 格式转换 | `backend/src/app/converters` 与 `backend/src/app/cli` 已有 MML、Excel、CSV、SQL、JSON 转换实现；Web 只提供 MML 导入/导出入口，本次未逐一回归全部转换格式 |
| 配置维护 | Flask 路由、Service 和 SQLite DAO 提供表概览、分页、排序、单条增删改查、批量删除，以及整库/单表/选中记录 MML 导出 |
| 文件对比 | `compare_mml_files` 与 `CompareDialog.vue` 提供新增、删除、修改、未变化计数及字段级差异；自动选单字段主键，无可靠主键时按整行比较 |
| 界面 | Vue 3、Vite、Element Plus、中英文切换、明暗主题及浏览器偏好保存 |
| 工程入口 | Bash/PowerShell 构建启动脚本、GitHub Actions 构建打包及可选 SSH 部署流程已存在；可用性限制见下文 |

最近主分支提交：`f131317`（2026-05-17）升级 Vue 3/Vite、主题及国际化；`586ea93`（2026-07-04）调整解析、转换及 CSV 样例；`e5ea94e`（2026-09-04）加入配置对比与测试；`33159e4`（2026-09-04）同步前端锁文件。

## 进行中：已提交开发成果，尚未合入 main

本地工作树 `D:/workspace/mml-manager-fastapi` 位于 `codex/fastapi-backend`，核查时 HEAD 为 `cd7185a`，工作区干净，相对本地远端跟踪引用领先 2 个提交。`git log main..codex/fastapi-backend` 显示 9 个提交；这证明存在迁移成果，不代表已经发布或有人正在执行新任务。

- `80e5883`：Flask 迁移到 FastAPI/Uvicorn，提供 OpenAPI。
- `6c1caff`、`352febe`、`b44c71d`：TXT 文件接入及主题修复。
- `87fabff`：动态 SQLite 标识符引用修复。
- `9984bab`：统一解析与进程内配置存储，并增加相关测试。
- `01bf51a`、`b5fe302`：启动流程修正及构建行为说明。
- `cd7185a`：多份导入配置的内存快照与切换。

原 Wiki 将这些分支行为写成了通用现状，本次已将默认说明对齐 main；迁移分支特有行为保留在架构和 API 页的独立说明中。本次未合并分支，也未运行迁移分支全套测试。

## 已知问题与风险

| 问题 | 证据及影响 |
| --- | --- |
| 已修复：干净环境安装阻塞 | `converter/requirements.txt` 末行 `pandas>=` 缺少版本号，使用 pip 自带 requirement 解析器确认会抛出 `InvalidRequirement`；本次已用 backend/pyproject.toml 替代，并在全新 backend/.venv 中成功安装 |
| 已修复：开发脚本失配 | `run.sh` 和 `run.ps1` 的 dev 分支调用 `npm run serve`，但 `frontend/package.json` 只有 dev/build/preview；本次迁移到 scripts 后已统一为 npm run dev |
| 已修复后端：依赖缓存不自动刷新 | 启动脚本按 `node_modules` 与 `.deps_installed` 是否存在跳过安装，后端已移除标记并执行包安装检查；前端依赖变化仍需 npm ci |
| 导入与对比不一致 | 导入按 UTF-8 逐行读取，对比使用 UTF-8 BOM/GB18030 回退及跨行解析；不可将对比兼容性视为导入保证。Web 仅接收 `.mml`，导入前端还区分扩展名大小写 |
| SQLite 命令名问题 | `generate_create_table_sql` 直接拼接未引用的表名，带空格命令名可能建表失败；DAO 尚未统一转义动态标识符。迁移分支有修复，main 尚未包含 |
| 缺少来源隔离与导入事务 | main 向现有命令表追加记录，重复导入可能重复累积；没有网元/文件/版本维度。逐行写入且部分失败仅打印日志，不能保证整次导入原子性 |
| 无主键对比遗漏重复数量 | 对比回退以完整记录 JSON 为字典键，相同重复行会被折叠，可能漏报重复条数变化；不支持手动复合主键 |
| 部署安全与质量缺口 | 默认监听 `0.0.0.0` 且 debug=true，CORS 开放，无认证/授权和操作审计。工作流已加入后端测试，未确认远端运行成功；不能视为已具备生产保障 |
| 前端包较大 | 本次构建主 JS 约 1,134 kB（gzip 约 373 kB），触发 500 kB chunk 警告，另有依赖 PURE 注释警告 |
| 迁移后的状态管理风险 | 分支的内存存储随进程重启清空，活动配置为进程共享；多 worker 不共享快照，多用户缺少会话隔离。迁移前需明确持久化与部署边界 |

## 未完成与近期下一步

以下是基于代码缺口提出的顺序，不是已承诺的排期或已认领 Issue：

1. 依赖声明、dev 命令和后端包安装已修复并验证新环境安装；继续在 Linux/macOS 实机验证完整启动生命周期。
2. 为带空格命令、编码/跨行导入、重复记录对比及部分导入失败补回归测试；统一解析和动态标识符处理。
3. 对 FastAPI 分支进行 API、数据生命周期和前端回归，明确 SQLite 数据兼容、内存丢失及单进程部署策略后再决定合并。
4. 后端测试已纳入 CI；继续补充更广的 HTTP/DAO 与前端端到端覆盖，按需拆包降低前端体积。
5. 引入网元/来源/配置版本和可配置复合主键，再推进关联检查、历史对比、增量与回退 MML、认证审计。详细阶段见[路线图](Roadmap)。

## 原文档核查验证（重构前）

- 在 `converter` 使用现有 `.venv/Scripts/python.exe -m pytest tests -q`：2 passed；仅覆盖新增/删除/字段变化以及 GB18030、跨行和双引号转义。
- 在 `frontend` 使用现有 node_modules 执行 `npm run build`：成功，有上述警告；未执行全新 `npm ci`。
- 系统 Python 未安装 pytest，改用项目既有虚拟环境完成测试；无效依赖声明单独得到确认。
- 未完成干净环境安装、浏览器端到端、线上部署和远端 Issue/PR 验证。本次修改仅涉及文档，问题修复仍为待办。
