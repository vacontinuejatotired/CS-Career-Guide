# 五人实施公共约定

需求与分工见[当前需求方案](../career_platform_plan.md)。客户端字段、分页、错误和 SSE 以 [App API](../app-api.md) 为入口，修改前核对视图、序列化器和契约测试。

## 接线与归属

- Vue 页面经 `frontend/src/features/career-platform/api.js` 调用 Django 视图。视图负责鉴权、校验与 HTTP 映射，应用服务负责业务；ORM、检索和模型调用在适配器中。
- `backend/career_platform/contracts.py` 定义端口，`composition.py:build_services()` 统一组装生产依赖。测试通过构造器注入替身。开发与生产组装使用真实适配器。
- [模块归属映射](../../ci/project_modules.json)决定验收范围。共享契约、组装、迁移、前端公共入口或验收工具变更，由集成人核对调用方并同步公共说明和五份模块说明。
- 自由面试继续使用 legacy 与共享 SSE；正式题库练习使用独立会话。内置自练只保留页面状态，不写入正式记录。文件简历上传与自由面试来源见[面试说明](../interview-refactor.md)。

## 公共数据边界

- `/api/career-platform/` 使用登录身份决定归属。私有记录按 owner 过滤，越权与不存在均为 404；导入、评估等管理操作要求 staff。拒绝客户端指定 user/owner 及未知字段。
- 私有新记录用 UUID，旧 Company、Job 和 Resume 用整数 ID。时间用 UTC ISO 8601，分页排序须稳定。用户输入、供应商异常和凭据按公开响应白名单处理。
- 同幂等键同输入复用结果，不同输入返回 409。分析、创建会话和评估按用户区分，回答按会话区分。业务服务负责事务与认领，模型调用放在锁外，迟到结果按尝试键拒绝。
- 目录提供可信来源。记录保存服务端构造的岗位、题目、检索证据与必要简历快照。相关度仅代表检索；生成追问必须标注来源类型。反馈与总结依赖真实回答，模型文字以纯文本呈现。
- 简历写入检查 `edit_revision`，原子保存新版本和操作回执。简历子记录、批量修改与旧保存入口均须遵循版本维护约定。

## 验收命令与门禁

```powershell
python ci/project_acceptance.py --stage scaffold
python ci/project_acceptance.py --stage complete --module all
python -m unittest discover -s ci -p 'test_project*.py'
node --test frontend/tests/*.test.mjs
```

单模块把 `all` 换成 [归属映射](../../ci/project_modules.json) 中的模块名。共享业务改动运行全部模块和集成。业务 PR 的六份文档按门禁保留真实更新的最后一个 `acceptance-record`，字段与作用域见 [CI/CD](../ci-cd.md#业务门禁)。本地隔离 SQLite、runner MySQL、真实模型、发布与浏览器证据分别记录。

## 历史与验收记录

[旧版与验收取证入口](../archive/2026-implementation-baseline.md)。以下为此路径保留的最新结构化记录。

```acceptance-record
{
  "commit": "434a7d9293e3ceff99a31b61ed0bdd9a981a58ac + dirty",
  "command": "node --test frontend/tests/*.test.mjs; python -m django test career_platform.resume --settings=career_platform.test_settings; python ci/project_acceptance.py --stage complete --module all --output output/resume-general-complete.json; npm run build --prefix frontend",
  "result": "passed",
  "environment": "2026-11-16；Windows；离线隔离SQLite；Chromium使用临时账号、真实候选API和离线模型替身",
  "scope": "简历分析共享输入允许省略JD；前端默认通用优化，可选岗位定向。前端116项、简历专项18项、固定五模块complete17项及生产构建通过；浏览器验证空JD分析、模式切换与历史、草稿隔离、伪造编辑拒绝和确认写回，1440/390px无溢出或运行时异常。",
  "limitations": "本地模型为替身，不代表真实模型质量；尚未在本轮运行Actions、发布或部署，后续证据另记deployment-status.md。保守改写仍限技能/自评；STAR仅原文预览，不自动写回子项。无新增迁移。",
  "evidence": "backend/career_platform/resume/tests.py; frontend/tests/resume-optimization.test.mjs; output/resume-general-complete.json; output/playwright/resume-general-check.js（output为本机产物）"
}
```
