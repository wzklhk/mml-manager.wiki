# 命令行转换

后端提供独立的命令行工具，无需启动 Web 服务即可将 MML 文件转换为 Excel/CSV 表格、JSON、SQL 脚本或 SQLite 数据库。

## 准备环境

首次使用时，在项目根目录创建后端环境并安装依赖：

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
```

Linux/macOS 使用以下激活命令：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

以下命令均在 `backend` 目录中执行。输入文件默认按 UTF-8 读取；GB18030/GBK 文件请显式添加 `--encoding gb18030` 或 `--encoding gbk`。

## 转换为表格

默认生成同名 Excel 文件，每种 MML 命令表对应一个工作表：

```powershell
python -m app.cli.to_xls ..\data\config.mml
```

也可以只生成 CSV，或同时生成 Excel 和 CSV：

```powershell
python -m app.cli.to_xls ..\data\config.mml --csv
python -m app.cli.to_xls ..\data\config.mml --both -o ..\data\config-table
```

`--csv` 会创建 `<输出名>_csv` 目录，并按命令表分别写入 CSV 文件。`-o` 指定输出基础路径，不需要添加 `.xlsx` 后缀。

## 转换为 JSON

```powershell
python -m app.cli.to_json ..\data\config.mml -o ..\data\config.json
```

省略 `-o` 时，JSON 文件与输入文件同目录、同名，扩展名改为 `.json`。输出包含来源、生成时间、配置总数，以及按命令表分组的配置记录。

## 转换为 SQLite 数据库

```powershell
python -m app.cli.to_sql ..\data\config.mml -o ..\data\config.sql -d config.db
```

该命令会同时生成 `config.sql` 和 `config.db`。`-d` 的相对路径以 SQL 输出文件所在目录为基准；每种 MML 命令表会转换为一个 SQLite 表。

只需要 SQL 脚本时：

```powershell
python -m app.cli.to_sql ..\data\config.mml -o ..\data\config.sql --sql-only
```

转换前查看命令类型及数量，不生成文件：

```powershell
python -m app.cli.to_sql ..\data\config.mml --list-commands
```

## 常用参数

| 参数 | 说明 |
| --- | --- |
| `input_file` | 必填，输入 MML 文件路径 |
| `-o, --output` | 输出文件或输出基础路径 |
| `--encoding` | 输入文件编码，默认 `utf-8` |
| `--excel` | 生成 Excel（表格转换的默认行为） |
| `--csv` | 只生成 CSV |
| `--both` | 同时生成 Excel 和 CSV |
| `-d, --database` | 在 SQL 输出目录中同时生成 SQLite 数据库 |
| `--sql-only` | 只生成 SQL 脚本 |
| `--list-commands` | 只显示命令类型统计 |

可随时添加 `--help` 查看对应工具的完整参数，例如：

```powershell
python -m app.cli.to_sql --help
```
