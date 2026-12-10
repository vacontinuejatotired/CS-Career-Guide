# 2026 年登录门槛改动与验证记录

原始章节来自[现行文档](../authentication-gate.md)，记录的是当时的变更及验收。

## 本次文件范围

后端：

- `backend/cs_career_guide/middleware.py`：新增统一 API 门禁与普通 Django 视图用户注入。
- `backend/cs_career_guide/settings.py`：注册中间件，DRF 默认权限改为 `IsAuthenticated`。
- `backend/users/views.py`：登录、注册显式不校验旧 Token。
- `backend/company_reviews/views.py`：企业、企业信息、招聘会启用 Token 认证与登录权限。
- `backend/career_evaluation/views.py`：计算机职业接口取消匿名权限。
- `backend/ai_integration/langgraph_views.py`、`optimized_views.py`、`career_report_views.py`：AI 函数视图改为登录权限。

前端：

- `frontend/src/auth/session.js`：统一清理会话、安全回跳、401 跳转及过期请求保护。
- `frontend/src/api/transport.js`、`frontend/src/api/index.js`：主 API、企业 API 共用 Axios 认证策略；新增 apiFetch，保留原始流式 Response。
- `frontend/src/router/guard.js`、`frontend/src/router/index.js`：默认拦截所有业务页，并在进入前校验 Token。
- `frontend/src/App.vue`、`frontend/src/components/Navbar.vue`：公开页隐藏 AI 浮窗并避免旧 Token 资料请求；退出统一清理。
- `frontend/src/views/auth/Login.vue`、`Register.vue`：安全回跳，登录与注册相互切换时保留目标。
- `frontend/src/views/interview/Index.vue`、`frontend/src/views/company-reviews/Index.vue`：业务 fetch 统一附带 Token 和处理 401。
- `frontend/src/views/career-paths/SelfIntroduction.vue`：提交前必须完成已登录用户资料更新。
- `frontend/src/views/users/Index.vue`：移除重复的局部 401 跳转，交由统一处理保留原目标。

上述文件中的原有配置、AI 和向量相关改动均保留，不能将整个工作区 diff 都归为本次鉴权工作。

## 验证记录

- 后端 `tests/test_auth.py`：14 项通过。包括 16 个路径 × 6 种 HTTP 方法 × 6 种缺失或错误认证头，共 576 个拒绝场景。
- 使用真实用户与 DRF Token 模型验证登录、注册、登出、禁用用户、撤销 Token、Django/DRF 用户身份传递及默认权限。
- 验证未来 API 即使显式允许匿名也会被中间件拦截，认证白名单不能通过附加路径绕过。
- 验证真实聊天函数在模型边界 Mock 后能返回惰性 StreamingHttpResponse；不迭代付费模型生成器。同时通过无付费依赖的流式探针检查中间件不提前消费内容。
- 前端 `tests/auth.test.mjs`：13 项通过，覆盖真实 Vue Router 内存导航、失效凭据、回跳、安全路径、两套 Axios、fetch 与流式 Response。
- 已有后端配置测试 16 项、前端配置测试 6 项通过。
- 前端 Vite 生产模式编译通过，输出到忽略目录 `frontend/.runtime/auth-build`。验证时禁用真实 dotenv 读取，同时保留项目 Tailwind 配置加载；未使用发布配置。
- Playwright 浏览器验证：六个主要业务入口匿名跳转、注册表单提交 201 后回跳、旧 Token 登录 200 且不发送旧认证头、真实 profile 身份确认、伪造 Token 清理、登出 200 后重新拦截、公开页没有 AI 浮窗。浏览器和临时测试服务均已关闭。
- `git diff --check` 和本次后端 Python 编译检查通过。

后端隔离测试从 `backend` 目录运行：

```powershell
..\.venv\Scripts\python.exe -m django test tests.test_auth --settings=tests.auth_settings --verbosity=1
```

前端鉴权测试从 `frontend` 目录运行：

```powershell
node --test tests/auth.test.mjs
```

`tests/auth_settings.py` 禁止加载真实 .env，使用内存 SQLite，不加载 AI 应用，不连接 MySQL 或 LanceDB。新增 `tests/__init__.py`、`auth_urls.py` 支持隔离执行。浏览器验证也使用同一隔离配置与内存数据库。

本地虚拟环境补充了仓库现有锁定版本 `djangorestframework==3.14.0`、`django-cors-headers==4.3.0`，未修改依赖清单或升级 Django。
