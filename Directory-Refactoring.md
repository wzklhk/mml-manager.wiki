# 目录迁移与验证

## FastAPI 分支整理（2026-09-11）

FastAPI 工作区已将原先依赖工作目录的 `converter/app.py`、`controller`、`service`、`dao` 和 `config.py` 整理为可安装的 `converter` Python 包：入口为 `converter/main.py`，分层目录依次为 `api`、`services`、`repositories` 与 `core`。转换器、CLI 和工具模块统一改用包内相对导入，根启动脚本统一执行 `python -m converter.main`。

根 `pyproject.toml` 现包含项目元数据、运行依赖、测试可选依赖、包发现、pytest 配置及 `mml-manager` 命令入口。HTTP 路由、请求与响应契约、内存快照行为和前端构建目录保持不变；迁移后后端回归测试为 15 passed。

2026-09-09，基于当前主仓库执行工程化目录整理。实际框架为 Flask，依照“不更换现有框架”的约束保留 Flask；另一个 FastAPI 工作区未修改。

## 主要目录

```text
mml-manager/
├── backend/
│   ├── src/app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── api/mml_controller.py
│   │   ├── service/mml_service.py
│   │   ├── repository/mml_dao.py
│   │   ├── core/config.py
│   │   ├── resources/config.yaml
│   │   ├── converters/
│   │   ├── utils/ (包含恢复的 tabular.py)
│   │   └── cli/
│   ├── tests/
│   │   ├── test_compare.py
│   │   ├── test_packaging.py
│   │   ├── contract_probe.py
│   │   └── fixtures/ (MML、CSV 样例及原接口基线)
│   ├── pyproject.toml
│   ├── .env.example
│   └── README.md
├── frontend/
│   ├── src/
│   │   ├── api/client.js
│   │   ├── components/
│   │   ├── i18n/
│   │   ├── styles/
│   │   ├── App.vue
│   │   └── main.js
│   ├── public/
│   ├── dist/ (生成、忽略)
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── .env.example
│   └── README.md
├── data/ (仅 .gitkeep 跟踪)
├── scripts/
│   ├── run.ps1
│   ├── run.sh
│   ├── init_db.py
│   ├── migrate_legacy_db.py
│   └── migrate_legacy_config.py
├── .github/workflows/deploy.yml
├── .gitignore
├── run.ps1 / run.sh (兼容入口)
└── README.md
```

现有模型是动态 SQLite 表和普通 Python 对象，不使用 ORM/Pydantic；前端也没有 Vue Router/Pinia，因此没有增加 models/schemas/router/stores 等空目录。仓库原无 Docker 文件，本次未引入 Docker。

## 文件迁移表

| 旧路径 | 新路径 |
| --- | --- |
| `converter/.gitignore` | `.gitignore（合并）` |
| `converter/README.md` | `backend/README.md（Wiki 链接）` |
| `converter/app.py` | `backend/src/app/main.py` |
| `converter/cli/__init__.py` | `backend/src/app/cli/__init__.py` |
| `converter/cli/to_json.py` | `backend/src/app/cli/to_json.py` |
| `converter/cli/to_mml.py` | `backend/src/app/cli/to_mml.py` |
| `converter/cli/to_sql.py` | `backend/src/app/cli/to_sql.py` |
| `converter/cli/to_xls.py` | `backend/src/app/cli/to_xls.py` |
| `converter/cli/utils.py` | `backend/src/app/cli/utils.py` |
| `converter/config.py` | `backend/src/app/core/config.py` |
| `converter/config.yaml` | `backend/src/app/resources/config.yaml` |
| `converter/controller/__init__.py` | `backend/src/app/api/__init__.py` |
| `converter/controller/mml_controller.py` | `backend/src/app/api/mml_controller.py` |
| `converter/converters/__init__.py` | `backend/src/app/converters/__init__.py` |
| `converter/converters/combo.py` | `backend/src/app/converters/combo.py` |
| `converter/converters/csv_to_mml.py` | `backend/src/app/converters/csv_to_mml.py` |
| `converter/converters/json_to_mml.py` | `backend/src/app/converters/json_to_mml.py` |
| `converter/converters/mml_to_json.py` | `backend/src/app/converters/mml_to_json.py` |
| `converter/converters/mml_to_sql.py` | `backend/src/app/converters/mml_to_sql.py` |
| `converter/converters/mml_to_tabular.py` | `backend/src/app/converters/mml_to_tabular.py` |
| `converter/converters/mml_to_xls.py` | `backend/src/app/converters/mml_to_xls.py` |
| `converter/converters/sql_to_mml.py` | `backend/src/app/converters/sql_to_mml.py` |
| `converter/converters/tabular_to_mml.py` | `backend/src/app/converters/tabular_to_mml.py` |
| `converter/converters/xls_to_mml.py` | `backend/src/app/converters/xls_to_mml.py` |
| `converter/dao/__init__.py` | `backend/src/app/repository/__init__.py` |
| `converter/dao/mml_dao.py` | `backend/src/app/repository/mml_dao.py` |
| `converter/requirements.txt` | `backend/pyproject.toml（合并）` |
| `converter/service/__init__.py` | `backend/src/app/service/__init__.py` |
| `converter/service/mml_service.py` | `backend/src/app/service/mml_service.py` |
| `converter/tests/test_compare.py` | `backend/tests/test_compare.py` |
| `converter/utils/__init__.py` | `backend/src/app/utils/__init__.py` |
| `converter/utils/io_handler.py` | `backend/src/app/utils/io_handler.py` |
| `converter/utils/mml.py` | `backend/src/app/utils/mml.py` |
| `converter/utils/parse.py` | `backend/src/app/utils/parse.py` |
| `converter/utils/sort.py` | `backend/src/app/utils/sort.py` |
| `converter/utils/table.py` | `backend/src/app/utils/table.py` |
| `pyproject.toml` | `backend/pyproject.toml（合并）` |
| `run.ps1` | `scripts/run.ps1（根目录保留兼容入口）` |
| `run.sh` | `scripts/run.sh（根目录保留兼容入口）` |
| `test_sample.mml` | `backend/tests/fixtures/test_sample.mml` |
| `test_sample_csv/BOARD.csv` | `backend/tests/fixtures/test_sample_csv/BOARD.csv` |
| `test_sample_csv/CELLPARAM.csv` | `backend/tests/fixtures/test_sample_csv/CELLPARAM.csv` |
| `test_sample_csv/DM ACTION.csv` | `backend/tests/fixtures/test_sample_csv/DM ACTION.csv` |
| `test_sample_csv/LTE_CELL.csv` | `backend/tests/fixtures/test_sample_csv/LTE_CELL.csv` |
| `test_sample_csv/NBRRELATION.csv` | `backend/tests/fixtures/test_sample_csv/NBRRELATION.csv` |
| `test_sample_csv/SUBRACK.csv` | `backend/tests/fixtures/test_sample_csv/SUBRACK.csv` |
| `converter/mml_config.db`（本地未跟踪数据） | `data/mml_config.db` |
| `converter/static/`（构建产物） | `frontend/dist/`（重新构建） |
| 历史 `bac220a^:converter/tabular.py` | `backend/src/app/utils/tabular.py`（恢复原实现） |

## 变更说明

- Python 裸 import 统一改为 app 绝对包引用，移除入口和 CLI 的 sys.path 注入。函数、业务类及数据库字段保留原名。
- 后端依赖、包发现、资源声明、CLI 入口和测试配置合并进 backend/pyproject.toml。无效 pandas>= 改为 pandas；未引入新的运行时依赖类别。
- 资源 YAML 不再把数据库默认放到源码旁边。项目根目录与环境变量决定默认 data 和 frontend/dist 路径；外部 YAML 中显式数据库路径保持相对于 YAML 的原有语义。
- 前端保留原组件结构和 /static/ URL 基址，仅独立构建产物位置并统一 Axios/上传 URL 配置。
- 启动、初始化、旧库复制工具集中 scripts；根目录脚本用于原命令兼容。构建/安装失败会中止 PowerShell 流程，开发命令使用 npm run dev。
- 恢复历史 tabular.py 原始实现以修复已缺失的 import，旧 cli_common 引用改到现有 app.cli.utils；没有重新实现表格算法。
- CI 改用 backend 包安装与 pytest，发布包包含 frontend/dist；旧默认数据库升级复制有目标存在保护，旧 YAML 的服务器设置和自定义数据库路径同步保留。

## 保持不变

29 个已迁移业务模块的语法树（排除 import、文档字符串及移除的 sys.path 注入）与重构前一致，包括路由函数、Service、DAO、已有转换器和 CLI 分派逻辑。11 个业务接口的 URL、HTTP 方法、请求参数及响应字段不变。SQLite 建表语句、动态表、元数据表和数据访问逻辑不变；没有 schema migration。

Web 导入依然按 UTF-8 逐行解析并追加记录；双文件对比、排序、分页、编辑和导出算法保持原样。Vue 页面、交互、语言和主题保留。

## 验证记录

- 重构前原有测试：2 passed。
- 新建 backend/.venv 后成功执行 pip install -e ./backend[test]。
- 后端测试：10 passed。包含原有两项测试，以及接口/SQL 基线、仓库外模块导入、默认/外部配置路径、四个 CLI 入口、恢复的 Excel/CSV 读写、旧库复制、旧 YAML 路径迁移及覆盖保护。
- 接口基线由原 HEAD 代码在临时数据库上生成：完整路由表、20 次请求状态与响应、SQLite schema 及最终记录，与重构后逐项一致。仅归一化响应时间戳及导出文件名时间戳。此基线不等于覆盖所有异常输入。
- npm run build 成功：frontend/dist 输出正常；保留原有第三方 PURE 注释与大 chunk 警告。
- 实际以 python -m app.main 从源码目录外启动，验证 HTTP 健康、空库查询、首页、3 项静态资源、favicon 及 Vite /api 代理；使用临时数据库，进程已停止。
- PowerShell 与 Git Bash 入口帮助及语法检查通过。backend wheel 构建成功，验证含 app/main.py、恢复的 tabular.py 及 resources/config.yaml，不含数据库或测试文件。

本地用户数据库迁移前先用 SQLite backup API 备份。原文件与迁移后文件的 SHA-256 均为 `7dad179f78528a51ca330d63de8d751d7454d9db132b9e41adea29331f64a0fb`；基线包含 219 张表、4,899 行（包含 SQLite 内部表）。备份文件为 data/mml_config.pre-refactor.db，清单为 data/migration-baseline.json，均被 Git 忽略。

## 启动与边界

标准命令见[快速开始](Getting-Started)，配置、数据升级和 WSGI 入口见[配置与部署](Configuration-and-Deployment)。

未执行远端部署、Linux/macOS 完整进程生命周期或所有前端点击场景。wheel 安装到其他目录时必须显式设置 MML_PROJECT_ROOT；独立 WSGI 启动仍需显式初始化元数据。历史导入解析、动态 SQL 标识符和 CLI 分派中的业务缺陷不在本次目录整理范围，详见[项目进展](Project-Status)。
