# 模块化工作台

本文对应 2026-09-13 的 `main`。前端使用 Vue 3、Vite、Element Plus 和 vue-i18n。

## 页面与路由

- `/`：工作台，按配置管理、网络规划、网络资源、运维工具、系统管理分组展示模块。
- `/mml`：重定向到 `/mml/query`。
- `/mml/query`：MML 配置管理页，提供查询、排序、分页、筛选、编辑、删除、导入、导出、文件对比及配置集切换。
- 未知非 API 路径返回工作台；未实现模块没有可点击链接或业务页面。

顶部九宫格切换器可以返回工作台。模块侧栏只展示当前模块功能；MML 表列表与字段列表仍作为内容内的数据导航。查询历史等尚未实现的入口保持禁用。

## 配置浏览与操作

加载配置后，表概览与左侧表列表共用客户端分页，默认每页 20 张表，可切换为 10、20、50 或 100 张。搜索先过滤全部表再分页；搜索、导入和切换配置集会把表分页重置或修正到有效页码。表内配置行使用服务端分页，两套页码互不影响。

配置明细的每个字段标题下方都有筛选输入框。输入停止 300 ms 后请求后端执行不区分大小写的包含匹配；多个字段同时填写时按 AND 组合，并自动回到第一页。字段标题旁的图钉可将常用列固定并移动到表格左侧，切换命令表时会重置筛选与固定状态。

配置集选择器用于切换或删除已导入配置。选中行、当前命令表或全部配置可导出为 MML、CSV 或 Excel；新增、编辑、单条删除和批量删除均写入当前 SQLite 配置集。

## 前端组织

- `App.vue`：路由缓存及全局主题、语言偏好，Element Plus 组件语言同步。
- `layouts/HomeLayout.vue`、`layouts/ModuleLayout.vue`：工作台与模块布局，共用 `GlobalHeader`。
- `components/layout`：模块切换器、模块侧栏和面包屑。
- `views/Home/HomeView.vue`：按注册表展示模块卡片。
- `views/Mml/MmlQueryView.vue`：MML 查询页状态与 API 编排。
- `components/TableDetail.vue`：配置明细、列筛选、固定列及行操作。
- `modules/registry.js`：模块、菜单和路由注册。

KeepAlive 在工作台与模块之间保留当前查询、选中表及分页等本地状态；刷新浏览器会重新加载页面状态，但后端配置集保存在 SQLite 中，不会因服务重启丢失。主题和语言偏好保存在 `localStorage`。

## 添加模块

1. 添加 `modules/<id>/menu.js`，只为已实现页面配置可用菜单。
2. 添加 `modules/<id>/routes.js` 与对应视图，采用相对 child path。
3. 在 `registry.js` 注册模块、路径、菜单和路由并设置 `enabled: true`。
4. 同时在 `i18n/zh.json` 和 `i18n/en.json` 添加一致的翻译键。

不要为占位模块设置 `enabled: true`。模块路径、ID 和路由名称须保持唯一。

## 启动与部署

在 `frontend` 执行 `npm install`、`npm run build`，构建产物输出到 `backend/src/app/static`。Vite 开发服务器使用 `http://localhost:8080`，并将 `/api` 代理到 `http://localhost:5000`。

Vue Router 使用 HTML5 history，应用根为 `/`，生产资源基址为 `/static/`。FastAPI 的非 API 回退路由返回 `backend/src/app/static/index.html`，因此直接打开或刷新 `/mml/query` 无需额外配置；部署到独立静态服务器时，需要为非资源、非 API 请求配置 `index.html` 回退。

## 界面约定

- 模块工具栏左侧显示表概览、配置集选择和当前表名，右侧放置配置对比与导入。
- 内容工具栏左侧显示搜索或选中提示，右侧依次放置批量删除、导出和新增。
- 导入、新增、保存、执行对比使用绿色主操作；删除使用红色危险操作；其他操作使用中性按钮。
- 明暗主题统一使用项目主题变量，窄窗口允许工具栏换行，表格只在内容区域横向滚动。
