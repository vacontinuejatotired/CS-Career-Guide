# 成员4：题库检索与逐题反馈

## 正式检索、演示与自由面试

- `backend/career_platform/rag/retrieval.py` 的 Django 检索器对允许来源使用字段加权 BM25。规范知识点严格匹配分类，自由输入关键词需匹配全部分词。仅有岗位时可浏览稳定顺序的候选，score=0 表示未作文本排序。评估的 coverage 基线独立保留。相关度用于候选排序。
- `rag/service.py` 编排检索与反馈。检索回执按登录用户绑定并带 TTL。正式练习可选择候选后创建会话；内置自练和只读演示与正式记录分离。
- 自由面试技术追问按既有接线使用同一可信题库，首轮、项目追问与复盘应保留原流程。调用失败或无命中仍可继续 legacy，对生成内容按实际来源标注。当前默认检索为词法方案。

## 逐题反馈交接

只用该会话已下发的服务端快照和用户真实回答。通过 [PracticeStore](05-practice-records.md) 先保存回答，再由获得认领权的执行者调用模型。校验引用片段、题目来源、字段路径和真实作答文本，未验证内容不可作为证据。模型失败保留原回答；显式重试更新同一记录，旧尝试结果不得覆盖。字段见[练习 API](../app-api.md#6-正式题库练习与记录)。

## 验证

`python ci/project_acceptance.py --stage complete --module rag`。专项见 `backend/career_platform/rag/tests_feedback.py`、`backend/tests/test_text_retrieval.py`、`test_interview_catalog.py` 和 `frontend/tests/practice.test.mjs`。

## 历史与验收记录

[旧版与验收取证入口](../archive/2026-implementation-baseline.md)。以下为此路径保留的最新结构化记录。

```acceptance-record
{
  "commit": "0003ecc + dirty",
  "command": "python -m django test career_platform.evaluation career_platform.rag career_platform.records tests.test_catalog_import --settings=career_platform.test_settings; python -m unittest backend.tests.test_text_retrieval; python -m unittest discover -s backend/tests -p test_rag*.py; python ci/project_acceptance.py --stage complete --module all; node --test frontend/tests/*.test.mjs; npm run build --prefix frontend",
  "result": "passed",
  "environment": "2026-11-16；Windows；隔离SQLite；离线模型替身",
  "scope": "正式检索切换字段加权BM25；只按岗位浏览可选题；关键词知识点需匹配所有分词；题目原分类、来源和练习回执保持可追溯。 文本检索20项、RAG纯函数24项、目录/评估/反馈/记录组合31项、固定五模块17项、前端116项及构建通过。",
  "limitations": "本轮尚未发布新代码；仍为词法检索，未启用Embedding/LanceDB；真实模型、MySQL、镜像和线上验收分别记录。冻结v1评估语料未修改。",
  "evidence": "backend/tests/test_text_retrieval.py; backend/tests/test_catalog_import.py; output/mysql-rag-complete.json; output/mysql-bm25-comparison.json"
}
```
