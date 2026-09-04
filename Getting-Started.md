# 快速开始

## 环境要求

- Python 3.10 或更高版本
- Node.js 和 npm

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

脚本无参数时会依次创建 Python 虚拟环境、安装后端依赖、安装前端依赖、执行 `npm run build` 重新打包前端，然后启动 FastAPI。即使已有构建产物，每次无参数启动仍会重新构建。后续可使用以下子命令：

| 命令 | Windows PowerShell | Linux/macOS | 说明 |
| --- | --- | --- | --- |
| 完整启动 | `.\run.ps1` | `./run.sh` | 构建前端并启动后端 |
| 仅构建 | `.\run.ps1 build` | `./run.sh build` | 生成 `converter/static` |
| 仅启动 | `.\run.ps1 start` | `./run.sh start` | 使用已有前端构建启动后端 |
| 开发模式 | `.\run.ps1 dev` | `./run.sh dev` | 同时启动 Vite 与 FastAPI |

开发模式访问 `http://localhost:8080`，Vite 会把 `/api` 转发到 `http://localhost:5000`。

- 前端没有变化时，使用 `start` 复用已有的 `converter/static`，跳过打包。
- 日常前端开发使用 `dev`，Vite 会按源码变化热更新，不执行生产构建。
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

前端使用 Vite，后端使用 FastAPI + Uvicorn，生产构建由 FastAPI 从 `converter/static` 提供。

API 健康检查位于 `http://localhost:5000/api/health`，交互式接口文档位于 `http://localhost:5000/docs`。

每次导入 `.mml` 或 `.txt` 文件都会新增一份以内存保存的配置，页面顶部可按文件名切换。后端进程重启后这些配置会全部清空，需要重新导入。

界面右上角可切换亮色与暗色主题。未手动选择时首次访问跟随系统配色，手动选择后会保存在浏览器中并在后续访问时恢复。主题颜色使用统一的过渡动画；系统启用“减少动态效果”时会自动取消动画。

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
