# 项目文档索引

先按任务选一行，从对应入口定位源码与测试。协作规则见 [AGENTS.md](AGENTS.md)。

| 任务 | 首读 | 源码与验证入口 |
| --- | --- | --- |
| 本地开发、页面小修 | [启动](README.md#-快速开始)、[代码定位](docs/development.md#代码定位) | `frontend/src/router/index.js`、`frontend/src/views/`、`frontend/tests/` |
| 分支、提交与 PR | [Git 规范](docs/git-workflow.md) | 规范中的文档更新表 |
| 登录、鉴权与配置 | [登录门槛](docs/authentication-gate.md)、[环境变量](docs/environment.md) | `frontend/src/auth/`、`backend/cs_career_guide/`、`backend/tests/test_auth.py` |
| 自由模拟面试、SSE、语音 | [面试重构](docs/interview-refactor.md) | `frontend/src/features/interview/`、`backend/ai_integration/interview/`、`backend/asr/` |
| 课程平台需求、分工和公共变更 | [当前需求方案](docs/career_platform_plan.md)、[公共约定](docs/implementation/00-shared-contracts.md) | `backend/career_platform/`、`frontend/src/features/career-platform/`、`ci/project_acceptance.py` |
| 岗位、企业、正式题库 | [数据目录](docs/implementation/01-data-catalog.md)、[导入交接](docs/implementation/01-data-catalog-import-handover.md) | `backend/career_platform/catalog/`、`data/career-platform/README.md` |
| 评估与调优 | [评估调优](docs/implementation/02-evaluation.md) | `backend/career_platform/evaluation/` |
| 简历分析与应用 | [简历优化](docs/implementation/03-resume-optimization.md) | `backend/career_platform/resume/`、`frontend/src/views/resume/` |
| 题库检索、逐题反馈 | [面试 RAG](docs/implementation/04-interview-rag.md) | `backend/career_platform/rag/`、`frontend/src/views/career-platform/Practice.vue` |
| 练习记录、结束与重试 | [练习记录](docs/implementation/05-practice-records.md)、[练习 API](docs/app-api.md#6-正式题库练习与记录) | `backend/career_platform/records/`、`frontend/tests/practice.test.mjs` |
| Android 接入 | [Android README](migration-to-anroid/README.md)、[App API 目录](docs/app-api.md#目录) | `migration-to-anroid/app/src/` |
| CI、部署和回滚 | [CI/CD](docs/ci-cd.md)、[运维文档索引](docs/deployment.md#文档索引)、[部署状态](docs/deployment-status.md) | `.github/workflows/`、`ci/`、`deploy/` |

[历史归档](docs/archive/README.md)按主题查阅。[精简审计与结果](docs/2026-12-10-repository-context-audit.md)记录整理范围和缩减数据。需求、当前实现与带日期的验收分别核对。
