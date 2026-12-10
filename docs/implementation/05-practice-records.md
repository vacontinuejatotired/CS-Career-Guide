# 成员5：练习记录、结束总结与历史

## 按操作实现

| 操作 | 服务端约定 |
| --- | --- |
| 创建 | 按用户校验岗位、允许来源、题目和检索回执，保存岗位、题目、简历和检索证据快照。同键重放先读取原结果，回执过期不影响已有会话。 |
| 回答 | 锁会话并校验 active 和已下发题目。先保存答案再生成反馈，同题异键冲突，同键同输入复用。 |
| 反馈重试 | 以新键认领原回答的失败或超时尝试，原地更新；旧键或迟到结果不得覆盖。结束后的反馈重试不自动刷新已有总结。 |
| 结束与总结 | 会话先转 ended，模型在锁外执行；总结状态独立。空会话结束为 NO_ANSWERS，无模型调用。明确重试可认领失败或超时任务，普通重复结束复用现有状态。 |
| 历史 | 按当前用户过滤，稳定分页，越权 404。详情读取保存时快照，源岗位或题目删除后仍可回看。 |

## 接线和运行边界

- `records/repository.py` 管 ORM、归属锁和尝试日志，`records/service.py` 管总结。RAG 通过 `record_answer`、`begin_feedback_retry`、`record_feedback` 接入。认领布尔值和内部尝试键由服务间传递，客户端不指定 owner 或 status。
- 快照只保存业务所需信息，总结输入不含简历快照。旧复盘表、内置自练和正式逐题记录各自独立。
- `PRACTICE_*` 的试次数、宽限和回执配置见[环境说明](../environment.md)。默认回执缓存不跨进程，数据库锁与迁移须分环境验证。接口、创建幂等、重试与分页见[练习 API](../app-api.md#6-正式题库练习与记录)。
- `0003_practice_records_runtime` 引入题目唯一键。历史重复数据需先核对，迁移不自动合并，MySQL 变更前需备份与核验迁移状态。

## 验证

`python ci/project_acceptance.py --stage complete --module records`。专项见 `backend/career_platform/records/tests_catalog.py`、`backend/career_platform/tests/test_records_runtime.py` 与 `frontend/tests/practice.test.mjs`。验证状态、数据库记录及模型替身调用次数。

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
