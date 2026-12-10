# 成员2：评估与参数调优

## 接线与边界

`backend/career_platform/evaluation/` 负责数据集、指标、策略、运行和导出；`views/evaluation.py` 限 staff。评估页 `Evaluation.vue` 保留结果、错误和导出入口。当前 question 评估使用独立文本策略，job/resume 的实际接线以 `strategies.py`、`service.py` 与[客户端约定](../app-api.md#112-模型检索评估)为准。用户练习记录不作为默认评估数据。

## 冻结语料与对照

- `datasets/` 保留版本化语料、dev/test 标注和实验结果。用 dev 选参，同分保留基线，test 只作报告。记录策略参数、Top-K、数据版本、指标和范围。
- `build_xiaolin.py` 校验授权题源文件哈希。只兼容已登记的来源展示变体，还原后再次验原哈希。更新题文需要另立语料版本，冻结 v1 保持可复现。
- `metrics.py` 计算命中率、MRR、Precision、Recall 和 F1。离线 coverage/balanced 与生产字段加权 BM25 分开报告。v1 的 K=5 对照中 dev/test 均由 7/8 命中升至 8/8，test MRR 由 0.729 降至 0.698，无关查询仍误召。小规模单锚题标签未经独立复核。
- 复算入口为 `python -m career_platform.evaluation.benchmark`（在 backend 目录），逐例证据见 `datasets/xiaolin-experiment-v1.json`；普通开发按字段读取。

## 验证

`python ci/project_acceptance.py --stage complete --module evaluation`。专项见 evaluation 下的 `tests_metrics.py`、`tests_xiaolin.py` 和 `frontend/tests/evaluation-page.test.mjs`。

## 历史与验收记录

[旧版与验收取证入口](../archive/2026-implementation-baseline.md)。以下为此路径保留的最新结构化记录。

```acceptance-record
{
  "commit": "0003ecc + dirty",
  "command": "python -m django test career_platform.evaluation career_platform.rag career_platform.records tests.test_catalog_import --settings=career_platform.test_settings; python -m unittest backend.tests.test_text_retrieval; python -m unittest discover -s backend/tests -p test_rag*.py; python ci/project_acceptance.py --stage complete --module all; node --test frontend/tests/*.test.mjs; npm run build --prefix frontend",
  "result": "passed",
  "environment": "2026-11-16；Windows；隔离SQLite；固定943题v1语料；无模型调用",
  "scope": "冻结重建和篡改拒绝、指标与目录/RAG/记录组合31项通过；固定五模块17项通过；默认BM25和coverage离线K=5对照已运行。",
  "limitations": "非穷尽相关性标注，无关查询仍误召；test排序MRR下降已如实记录；不据test反向调参。生产发布与真实语义模型另验收。",
  "evidence": "backend/career_platform/evaluation/build_xiaolin.py; backend/career_platform/evaluation/tests_xiaolin.py; output/mysql-bm25-comparison.json; output/mysql-rag-complete.json"
}
```
