# 2026-11-01 独立交付历史证据

原始章节来自[现行文档](../split-delivery.md)，记录的是当时的变更及验收。

### 2026-11-01 早期 Actions 阶段证据（历史）

修复网关临时目录后的 `a1ea092` 已在 push 运行 41301386969 与 PR 运行 41301390611 通过两端代码测试、各自实际构建/无发布归档验证、实际 Dockerignore scratch 导出探针，以及完整 gateway/Django/SQLite 联调。合成上游的 headers/query、static/media、无缓冲 SSE、两端强制 IP 变更也通过。

上述运行的总结果仍为 failure：SQLite/MySQL 的原完整业务验收因现有 501 骨架失败，release-summary 正确报告业务门禁失败，两个 publisher/deploy 均 skipped。该记录不能覆盖后续补丁；最终结果见下方“最终交付证据”。

首次维护任务使用 30 分钟预算，SSH 子进程最多 20 分钟；runner 仅输出不含连接信息的阶段码。2026-11-01 未压缩传输曾达到旧的 12 分钟上限而取消；独立 audit 确认原应用容器和旧入口未变，不能将该次任务记为安装成功。

网关跨 Docker 引擎校验使用不可变 RepoDigest、RootFS 内容层和 Entrypoint/Cmd/User/平台指纹。classic 与 containerd 引擎的本地 `.Id` 表示可能不同，不将本地 ID 相等作为跨引擎内容身份条件。runner 原镜像与镜像仓库取回镜像、服务器拉取镜像的指纹必须一致；缺少内容层或 digest 不匹配时拒绝安装。

### 2026-11-01 最终交付证据

最终交付修复 PR Actions 41312995286 整体成功；89 项离线工具测试、双端镜像、完整真实网关/持久化/合成 SSE/IP 和首次切换通过。服务器安装 41313632683 与独立 audit 41313707147 成功，单独重建 frontend 后 backend/gateway 和真实环境文件不变。开关已恢复 true，Watchtower 停止；本轮仅发布/部署新 frontend，保留原 backend，没有迁移或真实模型/浏览器验收。正式记录见[当前部署状态](../deployment-status.md)和[脱敏证据](../releases/2026-11-01-split-delivery.json)。

本次安装的单组件回滚工具位于部署目录 `.split-backup-20261101T135651-j2dtgkzq/tools/ci/`。在实际部署目录执行下面的命令，镜像引用必须替换为已核验、兼容新拓扑的目标组件 digest；当前只形成一个新纯静态前端检查点，旧内置代理前端不能直接作为新拓扑下的回滚版本。

```bash
python3 .split-backup-20261101T135651-j2dtgkzq/tools/ci/deploy_component.py \
  --env-path "$PWD/.env" --component frontend \
  --image 'registry.example/demo/cs-career-guide-frontend@sha256:<64位digest>'
```

回滚前按前述流程关闭目标分端开关并等待已有任务退出；切勿为了前端回滚运行 backend 或 gateway 的 recreate。后端回滚另行核对 schema 兼容；本轮没有在真实服务器演练 backend 重建或 digest 回退。
