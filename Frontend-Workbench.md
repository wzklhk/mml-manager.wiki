# 模块化工作台（FastAPI 分支）

适用于 D:/workspace/mml-manager-fastapi 的 codex/fastapi-backend 分支，未合入 main。后端及 API 协议保持不变。

## 页面与路由

- /：工作台，按配置管理、网络规划、网络资源、运维工具、系统管理分组展示模块。
- /mml：重定向到 /mml/query。
- /mml/query：原 MML 页面。查询、排序、分页、编辑、删除、批量删除/导出、MML/TXT 导入、文件对比与快照切换保留。
- 未知路径返回工作台；未实现模块没有可点击链接或业务页面。

顶部九宫格切换器可以返回工作台。模块侧栏只展示当前模块功能；MML 表列表/字段列表仍为内容内的数据导航。对比、导入及批量操作继续使用查询页面现有入口，查询历史显示开发中。

加载配置后，表概览与左侧表列表共用客户端分页，默认每页 20 张表，可切换为 10、20、50 或 100 张。搜索按全部表过滤后再分页；搜索、导入和切换配置会把表分页重置或修正到有效页码。表内配置行继续使用原有服务端分页，两套页码互不影响。

工作台与切换器共用 modules/registry.js。IP 地址规划、LLD、网络拓扑、网元资源、站点、配置模板/生成、系统级工具等均为开发中；全局搜索和设置也为禁用占位。MML 内已有的同类操作仍可使用。

## 前端组织

App.vue 承载路由缓存及全局主题、语言偏好，并通过 Element Plus ConfigProvider 同步内置组件语言。layouts/HomeLayout.vue 与 ModuleLayout.vue 共用 GlobalHeader。
components/layout 包含 ModuleSwitcher、ModuleSidebar、Breadcrumb。
views/Home/HomeView.vue 读取注册表展示卡片；views/Mml/MmlQueryView.vue 从原 App.vue 搬迁，保留 Options API 业务。
新增导航组件采用 Vue 3 Composition API，项目继续使用 JavaScript、Element Plus、vue-i18n，无 Pinia 或第二套 UI 库。
styles/workspace.css 使用现有主题变量，模块侧栏可折叠，表格在内容区域滚动。

KeepAlive 在工作台与模块之间保留当前查询、选中表及分页等本地状态；刷新浏览器仍会重新加载。后端快照仍为原有进程内共享状态，重启后消失，不改变原数据生命周期。
编辑弹窗改用 Vue 3 v-model 和 footer 插槽，导入开始事件由 beforeUpload 发出。

## 添加模块

1. 添加 modules/<id>/menu.js：仅为已实现页面配置可用菜单；开发中项不提供跳转。
2. 添加 modules/<id>/routes.js 与对应 views，采用相对 child path。
3. 在 registry.js 注册模块、路径、菜单和路由并设 enabled: true。
4. 路由入口自动装配启用模块；首页、切换器和 ModuleLayout 不需要新增分支逻辑。

不要为占位模块设置 enabled: true。模块路径、id 和路由名称须保持唯一。

## 启动与部署

在 frontend 执行 npm ci、npm run build。此分支构建产物仍输出 converter/static，不应套用 main 的 frontend/dist 文档。
Vue Router 使用 HTML5 history，应用根为 /；静态资源地址仍为 /static/。
现有 FastAPI 的非 API 回退路由返回 converter/static/index.html，因此直接打开或刷新 /mml/query 无需修改后端。
如部署到独立静态服务器，需要对非资源、非 API 请求配置 index.html 回退。

Vite 开发模式用根路径 / 提供页面，生产资源基址保留 /static/。API 代理仍指向原有 localhost:5000。

## 本地验证（2026-09-11）

- npm ci --offline --no-audit --no-fund 成功；修正了分支原锁文件仍包含 Vue 2/Element UI 的失配。
- npm run build 成功，MML 页面按路由拆分；主 bundle 仍有超过 500 kB 的体积提示。
- 现有 converter/tests：15 passed。测试使用独立临时目录，避开机器既有 pytest 临时目录权限问题。
- 在单独启动的本地 FastAPI 进程（5187）验证工作台进入 MML、/mml/query 刷新、真实测试数据查询、编辑保存、返回工作台后保留选中表、对比弹窗、禁用入口。
- 1920×1080、1600×900、1366×768 下 MML 与工作台页面整体无水平溢出；700px 宽度首页卡片正常换行。最终浏览器 error 日志为空。
- FastAPI TestClient 验证 /、/mml、/mml/query 均返回 HTML，引用的 /static/ 资源均返回 200。
- 后端源码与 API 协议无改动；未执行远端部署。本次浏览器使用临时测试配置，未改动用户已有服务数据。


## 全局偏好入口（2026-09-11）

中英文切换、Light/Dark 切换及 GitHub 项目链接统一位于 GlobalHeader，工作台和模块页面均可使用，窄窗口也保留这些入口。MML 工具栏仅保留表概览、快照切换、对比及导入等业务操作。

主题状态由应用层提供，避免缓存的模块页面覆盖全局设置；保留主题动画和 localStorage 偏好保存。语言切换复用现有 vue-i18n，Element Plus 内置组件文案同步更新。工作台、模块卡片、分组、全局导航、菜单、面包屑与浏览器标题均已接入中英文翻译，点击语言按钮立即更新。

验证：npm run build 成功（仍有原有大包提示）；浏览器验证首页操作、进入 MML 后的主题与语言、刷新后偏好保持、MML 无重复入口，error 日志为空。


## 工作台语言切换修复（2026-09-11）

先前语言按钮只改变 locale，新增工作台文案仍硬编码中文，导致首页看起来没有变化。现将这些文案统一纳入 i18n/zh.json 和 en.json 的 workspace 字典。模块注册表中的 name、description、group，以及菜单/路由 title 均保存翻译键，由视图响应式调用 t()，避免缓存翻译结果。添加新模块时须同时添加两种语言的字典键。应用监听语言和路由，同步 document.title 与 html lang。

验证：构建成功；两种语言字典键一致，模块和路由翻译引用完整；浏览器确认首页、切换器和 MML 导航即时切换，刷新保持英文，切回中文后 Element Plus 文案同步更新。


## MML 操作布局统一（2026-09-11）

- 模块工具栏：左侧表概览、快照选择和当前表名；右侧配置对比、导入。
- 内容工具栏：左侧搜索或选中提示；右侧操作组。批量删除、导出、新增固定顺序，空间不足时换行。
- 绿色实心用于导入、新增、保存、执行对比；中性按钮用于刷新、查看、编辑、取消和打开对比；删除统一红色描边。
- 工具栏与弹窗按钮统一 32px 高度、8px 间距；表格行操作使用 28px 紧凑按钮，固定在右侧操作列。
- 样式集中在 styles/mml.css，覆盖 MML 页面及弹窗；禁用态使用主题变量，避免明暗主题颜色混用。清理旧的橙色编辑、自定义绿色导出和透明导入样式。

验证：npm run build 成功；浏览器检查真实测试表明细、编辑弹窗、明暗主题、按钮尺寸/颜色，以及 1920、1600、1366、900px 页面宽度，无整体横向溢出。API 和业务事件未修改。
