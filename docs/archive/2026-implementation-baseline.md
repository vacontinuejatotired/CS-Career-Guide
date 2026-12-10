# 六份实施文档的旧版与验收证据

现行实施文档保留业务边界、接线、专项测试及最后一份结构化验收。早期实验参数、迁移推演、逐次验收命令、结果及限制，可从本地 Git 的固定提交读取完整原文。

```powershell
$baseline = 'e6a263032271f2f8fb1b6bcd99df2fa6315145e4'
$path = 'docs/implementation/04-interview-rag.md'
git show "${baseline}:$path"
```

替换文件名即可查对应模块。在浅克隆中需先取得该提交的历史。常见定位线索：

| 旧版文件 | 查找关键词 |
| --- | --- |
| `00-shared-contracts.md` | 公共接口演进、组装、共享验收 |
| `01-data-catalog.md` | 批量导入、来源、943 题跨模块消费 |
| `02-evaluation.md` | 943 题冻结评测、策略对照、来源哈希 |
| `03-resume-optimization.md` | STAR、线上验收、冲突合并门禁 |
| `04-interview-rag.md` | 纯内存文本检索基线、反馈校验、前端交付 |
| `05-practice-records.md` | 记录迁移、回执、快照、失败重试 |

已独立整理的[跨模块验收](2026-course-acceptance.md)、[网关记录](2026-11-01-gateway-delivery.md)和[部署历史](2026-deployment-history.md)可直接阅读。按原日期、环境和范围解读历史结果。

## App 接入历史

同一基线的 `docs/app-api.md` 第 1.1 节保留 2026-11-12 的公网端口、鉴权探针和目录 501 快照。
