# 2026 年流水线候选与回归记录

原始章节来自[现行文档](../ci-cd.md)，结果仅对应所列日期与环境。

## 2026-11-15 发布可观测性与有界等待（本地候选）

`ci/release_images.py` 的Docker调用新增安全阶段日志：操作开始/完成耗时、每15秒心跳，按组件/tag标明load、tag、push和digest阶段并记录归档MiB。不回显命令参数或原始Docker输出（避免注册表/凭据等细节），完整输出仅保存在未命名临时文件供digest解析，不上传。push预算900秒、load/save各300秒、其他调用120秒；超时终止并回收CLI进程，以失败返回，不盲目重试或自动推进latest。终止CLI不能保证远端没有已经接受某层或tag，失败不能当发布完成；Docker daemon后台进度需独立排查。

归档加载/身份校验失败也写complete=false发布记录，后续部署仍严格要求complete=true和digest，标签顺序与身份校验不变。未改测试选择、依赖、跳过条件或发布门禁。本轮前后端分层优化见[镜像说明](../docker-images.md)；不删资源或缩减联调。

历史对照：运行43707331495已完成前端镜像build步骤98秒、后端依赖安装75秒、后端镜像build21秒、真实网关联调169秒；前端发布长期停在无实时输出的Docker阶段，尚无精确网络/层级吞吐证据，不把跨境带宽推测当已证实根因。新日志和超时仅适用于包含修改后的提交，不会改变已运行任务。

本地验证（10a43e3 + dirty，Windows隔离测试）：`python -m unittest discover -s ci -p 'test_*.py' -q` 共97项，83通过、14项POSIX环境测试跳过；其中发布工具/门禁18项与新增镜像层结构2项通过，覆盖心跳脱敏、超时终止回收、非零返回、load失败回执、身份/digest/组件边界。`git diff --check`通过。未执行本机Docker、真实ACR、Actions或部署；日志在本机忽略路径 `output/delivery-optimization-tests.log`，提速效果尚未实测。

## 2026-11-15 测试与镜像并行（候选，远程待验证）

本地验证（5139334 + dirty）：交付工具97项，83通过、14项Windows不支持的POSIX测试跳过；另与HEAD解析后逐Job对比，除两个image Job外其他Job完全一致，既有workflow_delivery_only判定通过，git diff --check通过。日志：本机忽略路径output/parallel-build-tests.log。本机未运行Docker或部署。

前后端image不再等待对应test，测试Job的命令、条件、依赖和全部检查不变。镜像构建/冒烟/归档无注册表凭据、push=false；属于提前计算，测试失败可能浪费构建与联调资源，但不能发布。两个publisher仍显式等待自身test/image、delivery-checks、platform-gates及双端场景的integration；失败、取消或跳过测试均拒绝发布，release-summary仍要求测试结果正确。没有修改业务门禁、部署锁或健康条件。

对照master运行43710381354（5139334）：后端test126秒后才开始image185秒，integration207秒，总墙钟736秒。并行可去掉其中一部分串行等待，理论上限接近测试耗时，但受runner容量、冷缓存、归档和网络影响，不承诺固定提速；GitHub各job/step开始结束时间是后续实测依据。测试失败时预构建镜像的归档只代表镜像冒烟通过，不等于整个版本已通过验收。远程CI/发布证据需分别确认，不能用旧运行的绿色替代候选验证。

## 2026-11-09 检索演示离线回归

后端测试任务增加 `test_text_retrieval.py` 和 `test_retrieval_demo.py`，验证真实文本策略和演示接口鉴权、输入校验、来源、许可过滤，接口测试禁止数据库访问。原业务固定 complete 测试、所有跳过条件及发布依赖不变。手动发布按既有 workflow_dispatch 规则计算空业务差异，可能跳过完整业务验收；这仅用于用户明确授权的半成品演示发布，不能报告为业务验收通过。


## 2026-11-09 前端独立激活条件修复

手动前端发布运行42579875709已成功发布镜像，但前端激活因上游依赖链中未选中后端的skipped状态被GitHub隐式success条件跳过。前端deploy条件增加`always() && !cancelled()`，仍严格要求frontend publisher成功、本fork/master、非PR及原部署开关；不改变业务门禁、后端部署或测试Job。修复后真实激活及线上验证另记，不将原失败运行视为部署成功。
## 2026-11-16 题库集成候选的回归入口

Backend checks 新增 `career_platform.evaluation`、`career_platform.records`、`career_platform.rag` 与现有 records runtime 的隔离 Django 回归；面试测试匹配 `test_interview*.py`，另执行 `test_rag_feedback.py` 和 `test_json_gateway.py`。前端标准测试自动包含评测页解包响应、错误保留与导出回归。候选不改变镜像发布或生产激活条件。

本轮共享网关变更仍选择完整业务门禁；本地固定验收17项为13通过、4失败，失败均在尚未实现的简历分析501处（resume3、integration1）。专项通过不能解除该门禁，也未跳过固定测试。最新远端结论以当前PR head的Actions为准；真实模型与浏览器证据分别记录在对应实施文档。

## 2026-11-16 简历STAR候选回归

后续简历候选在 Backend checks 的隔离Django组合中加入 `career_platform.resume`，覆盖原文校验、STAR缺项、幂等、用户隔离、旧版本及两个数据库连接的并发应用；固定complete用例和发布条件保持原样。本地完整固定17项已全部通过，组合59项通过，前端113项通过并完成生产构建。该结果只覆盖隔离SQLite和模型替身，不替代Actions MySQL、真实模型或部署验收；前文13/17是题库候选阶段历史快照。

2026-11-16：停用悬浮助手后，前端构建不再要求旧人物GLB存在；容器冒烟改为确认镜像内无GLB，继续验证VAD模型HTTP可读取。其余前后端、数据库与业务门禁保持原验证。
