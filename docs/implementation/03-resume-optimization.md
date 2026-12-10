# 成员3：简历 NLP 与有依据的建议

## 行为与接线

- `/resume?tab=optimize` 通过 `frontend/src/features/career-platform/resume-optimization.js` 调用分析、历史、详情与确认。数据来自已保存的当前账号简历，预览版本变化时提示重新确认。通用优化默认无 JD，岗位定向需要 JD 或允许的岗位；无岗位输入时空缺项表示未匹配。
- `backend/career_platform/resume/` 管分析服务、匹配、验证；复用共享 JSON 网关。分析前后核对简历版本，模型调用在事务外。输入快照排除姓名、电话、邮箱、地址、头像及上传文件内容和 URL。
- 写回仅支持有原文证据的技能和自评。STAR 严格摘录项目或工作原文，缺项提示用户补充，子记录由用户自行编辑。结果校验证据路径、原文、事实和数字。
- 确认时锁定当前用户 Resume，校验分析版本、基线和接受集合，编辑文本重新验证。内容、版本和回执原子提交；重放复用回执，异参同键或过期版本返回冲突。
- 上传简历用于显式选择的面试上下文。练习快照和平台简历优化仍各自遵循原有来源约定。请求字段和错误见 [App API](../app-api.md#10-简历-ai-分析与确认应用) 与[面试简历来源](../interview-refactor.md#2026-11-22-面试简历来源选择)。

## 验证

`python ci/project_acceptance.py --stage complete --module resume`。专项见 `backend/career_platform/resume/tests.py` 与 `frontend/tests/resume-optimization.test.mjs`。真实模型和浏览器证据见[部署状态](../deployment-status.md)。

## 历史与验收记录

[旧版与验收取证入口](../archive/2026-implementation-baseline.md)。以下为此路径保留的最新结构化记录。

```acceptance-record
{
  "commit": "2793067 + dirty",
  "command": "python -m unittest discover -s ci -p 'test_project*.py' -v; python ci/project_acceptance.py --stage scaffold --output .runtime/docs-implementation-merge/scaffold.json; python ci/project_acceptance.py --stage complete --module all --output .runtime/docs-implementation-merge/all.json; git diff --check",
  "result": "passed",
  "environment": "2026-11-23；Windows；隔离内存 SQLite；离线 Gateway；不调用真实模型",
  "scope": "9份实施文档逐一比较，master门禁章节全部保留；文档门禁单测11/11、骨架7/7、完整业务17/17及全部文档结构对比通过。",
  "limitations": "仅本地离线门禁；未运行MySQL、真实模型、浏览器、远端CI或部署。文档改动尚未提交，不代表发布或线上验收。",
  "evidence": ".runtime/docs-implementation-merge/scaffold.json; .runtime/docs-implementation-merge/all.json; ci/test_project_changes.py; docs/implementation/"
}
```
