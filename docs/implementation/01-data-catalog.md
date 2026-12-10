# 成员1：岗位、企业和题库数据

## 接线

`backend/career_platform/catalog/` 负责来源校验、目录服务和仓储；`models/catalog.py` 定义托管数据，`views/catalog.py` 接入 HTTP，目录页为 `frontend/src/views/career-platform/Catalog.vue`。旧 Company/Job 记录保持既有 ID，JD 优先 `description`，回退 `requirements`，不读取旧备份表。

## 数据与导入

- 目录和正式检索使用允许的来源。记录来源、授权状态、采集时间与去重键。授权证据按[导入交接](01-data-catalog-import-handover.md)管理，来源展示缩写不变更授权判断。
- 现有导入支持 companies/jobs/questions，staff 权限，默认 dry-run，整批校验后事务写入，以去重键幂等。API、管理命令、签收和回滚见[导入交接](01-data-catalog-import-handover.md)，数据文件及核验脚本见[数据说明](../../data/career-platform/README.md)。
- 943 道授权题、团队自编待审题、测试 fixture 与页面内置自练各有用途。演示记录有明确标记，待审题须复核后方可纳入正式检索。列表字段与筛选见 [App API](../app-api.md#5-岗位企业和题库目录)。
- 目录变化会影响 RAG 候选集和评估对照。冻结语料的键与哈希按[评估说明](02-evaluation.md)核对。

## 验证

`python ci/project_acceptance.py --stage complete --module catalog`。导入专项参见 `backend/tests/test_catalog_import.py`，覆盖授权来源、dry-run、批事务、重复输入和本地隔离数据。

## 历史与验收记录

[旧版与验收取证入口](../archive/2026-implementation-baseline.md)。以下为此路径保留的最新结构化记录。

```acceptance-record
{
  "commit": "0003ecc + dirty",
  "command": "python -m django test career_platform.evaluation career_platform.rag career_platform.records tests.test_catalog_import --settings=career_platform.test_settings; python -m unittest backend.tests.test_text_retrieval; python -m unittest discover -s backend/tests -p test_rag*.py; python ci/project_acceptance.py --stage complete --module all; node --test frontend/tests/*.test.mjs; npm run build --prefix frontend",
  "result": "passed",
  "environment": "2026-11-16；Windows；隔离SQLite；离线模型替身",
  "scope": "943条展示来源缩写；规范分类大小写不敏感、mysql关键词兜底；本地真实导入943题后检索与回执创建练习通过。 文本检索20项、RAG纯函数24项、目录/评估/反馈/记录组合31项、固定五模块17项、前端116项及构建通过。",
  "limitations": "本轮尚未发布新代码；仍为词法检索，未启用Embedding/LanceDB；真实模型、MySQL、镜像和线上验收分别记录。冻结v1评估语料未修改。",
  "evidence": "backend/tests/test_text_retrieval.py; backend/tests/test_catalog_import.py; output/mysql-rag-complete.json; output/mysql-bm25-comparison.json"
}
```
