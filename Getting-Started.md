# 快速开始

本文对应 2026-09-11 的 `codex/fastapi-backend` 分支。

## 环境要求

- Python 3
- Node.js 与 npm

Python 依赖位于 `converter/requirements.txt`，前端依赖位于 `frontend/package.json`。

## 一键启动

在项目根目录执行：

```powershell
.\run.ps1
```

Linux/macOS：

```bash
chmod +x run.sh
./run.sh
```

无参数运行会安装缺失依赖、执行前端生产构建，然后启动后端。访问 `http://localhost:5000`；健康检查为 `http://localhost:5000/api/health`，OpenAPI 页面为 `http://localhost:5000/docs`。

## 运行模式

| 参数 | 行为 |
| --- | --- |
| 无参数 | 构建前端并启动后端 |
| `build` | 仅构建前端到 `converter/static` |
| `start` | 使用已有前端构建产物启动后端 |
| `dev` | 启动后端与 Vite 开发服务器 |
| `help` | 显示帮助 |

开发模式下前端为 `http://localhost:8080`，后端为 `http://localhost:5000`，Vite 将 `/api` 代理到后端。

## 数据注意事项

Web 导入接受 `.mml` 和 `.txt`，支持 UTF-8、UTF-8 BOM 与 GB18030。导入会创建可切换的进程内快照，不写 SQLite。服务重启会清空所有导入和编辑结果；需要保留时请在重启前导出 MML。详见 [系统架构](Architecture)和[配置与部署](Configuration-and-Deployment)。
