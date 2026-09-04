# 快速开始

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

后端运行 `converter/app.py`。前端在 `frontend` 目录执行：

```bash
npm run dev
```

前端使用 Vite，后端使用 FastAPI + Uvicorn，生产构建由 FastAPI 从 `converter/static` 提供。

界面右上角可切换亮色与暗色主题。未手动选择时首次访问跟随系统配色，手动选择后会保存在浏览器中并在后续访问时恢复。主题颜色使用统一的过渡动画；系统启用“减少动态效果”时会自动取消动画。

## 运行测试

```powershell
cd converter
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

前端构建验证：

```bash
cd frontend
npm run build
```
