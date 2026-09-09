# 快速开始

本文默认对应 main（2026-09-09 核查），后端为 Flask；迁移分支说明见[项目进展](Project-Status)。

## 环境要求

- Python 3.10 或更高版本
- Node.js 和 npm

## 启动限制与临时处理

当前 `converter/requirements.txt` 的 `pandas>=` 是无效依赖声明，首次安装会失败。修复前如需本地试用，可先在自己的工作副本将该行临时改为 `pandas`，再安装依赖；这只是取消无效版本限定，尚无经过完整兼容性验证的版本组合。本次文档更新没有修改依赖文件。

`run.sh dev` 与 `run.ps1 dev` 仍调用已不存在的 `npm run serve`。开发时使用下文两个终端的手动启动步骤。已有环境不会自动刷新依赖：脚本仅在缺少 node_modules 或 `.deps_installed` 标记时安装相应依赖，依赖变更后需手动重新安装。

## 一键启动

Linux/macOS：

```bash
./run.sh
```

Windows PowerShell：

```powershell
.\run.ps1
```

启动完成后访问 `http://localhost:5000`。

脚本无参数时先构建前端（无 node_modules 时安装前端依赖），随后按需创建 Python 虚拟环境、安装后端依赖并启动 Flask。即使已有构建产物，每次无参数启动仍会重新构建。后续可使用以下子命令：

| 命令 | Windows PowerShell | Linux/macOS | 说明 |
| --- | --- | --- | --- |
| 完整启动 | `.\run.ps1` | `./run.sh` | 构建前端并启动后端 |
| 仅构建 | `.\run.ps1 build` | `./run.sh build` | 生成 `converter/static` |
| 仅启动 | `.\run.ps1 start` | `./run.sh start` | 使用已有前端构建启动后端 |
| 开发模式 | `.\run.ps1 dev` | `./run.sh dev` | 当前命令失配，请使用下方手动开发步骤 |

开发模式访问 `http://localhost:8080`，Vite 会把 `/api` 转发到 `http://localhost:5000`。

- 前端没有变化时，使用 `start` 复用已有的 `converter/static`，跳过打包。
- 日常前端开发手动执行 `npm run dev`，Vite 会按源码变化热更新，不执行生产构建。
- 准备部署最新前端时，使用无参数完整启动或先执行 `build`。

## 手动启动

```bash
cd frontend
npm install
npm run build

cd ../converter
python -m venv .venv
```

Linux/macOS 激活环境：

```bash
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Windows PowerShell 激活环境：

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

## 开发模式

也可以分别启动后端和前端。后端在 `converter` 目录运行：

```bash
python app.py
```

前端在 `frontend` 目录运行：

```bash
npm run dev
```

前端使用 Vite，后端使用 Flask，生产构建由 Flask 从 `converter/static` 提供。

API 健康检查位于 `http://localhost:5000/api/health`。main 没有自动生成的 `/docs` 或 `/openapi.json`；接口见 [HTTP API](HTTP-API)。

Web 导入仅接受 `.mml`，当前导入界面要求小写扩展名。文件按 UTF-8 逐行解析后追加至 SQLite，重复导入可能累积重复记录；没有多份配置切换。双文件对比的编码和跨行兼容性不等同于导入兼容性。

界面右上角可切换中英文和明暗主题，并保存到浏览器 localStorage。跟随系统主题及统一动画的改进属于迁移分支。

## 运行测试

```bash
cd converter
python -m pytest tests -q
```

前端构建验证：

```bash
cd frontend
npm run build
```
