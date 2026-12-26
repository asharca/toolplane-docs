# 发布

本文描述 [ToolPlane #472](https://github.com/asharca/ToolPlane/issues/472) 对应的开发分支流程。已发布版本以 [GitHub Releases](https://github.com/asharca/ToolPlane/releases) 为准。

## 版本与兼容性

从 `v0.x` 升级到[日历版本](https://calver.org/overview_zhcn.html)后，版本格式为 `YYYY.MM.MICRO`。按 UTC 取年和月，月份不补零。每月首版的 `MICRO` 为 0，同月每发布一次加 1，同一天也可以多次发布。例如 `v2026.12.0` → `v2026.12.1` → `v2027.1.0`。比较版本时按三段数字排序，避免将 `2026.10.0` 排在 `2026.9.0` 之前。

- Git 标签与 GitHub Release 带 `v`，如 `v2027.1.0`。`package.json`、发布清单与应用镜像使用 `2027.1.0`。应用镜像另有 `2027.1`、`2027` 和 `latest` 浮动标签。
- 旧标签、制品与镜像保留。使用 `0` 或 `0.x` 镜像标签的部署请改为目标版本，例如 `ghcr.io/asharca/toolplane:2027.1.0`。自动化脚本应接受四位年份和一至两位月份。版本格式本身不要求迁移数据库。
- 年月和序号不表示兼容性。升级前查看当版说明中的 `BREAKING CHANGES` 与 `Migrations`，按对应步骤备份、调整配置和迁移数据。

## 准备与发布

1. 功能 PR 使用 **Squash and merge** 合并到 `main`。在最终提交中用 `BREAKING CHANGE: 影响范围和迁移步骤` 页脚描述不兼容变更。单独的迁移事项用 `migration: 操作步骤` 提交。CI 据此生成变更日志和发布说明，不要手改 `CHANGELOG.md`。
2. 在 GitHub Actions 手动运行 [`release-please`](../.github/workflows/release-please.yml)，保持 `target_branch=main`。CI 根据目标分支的已发布清单计算下一版本，传给 release-please 创建或更新同一个发布 PR。重复准备不会消耗新序号。其他分支可以准备发布 PR，只有 `main` 的推送能自动触发分支发布。
3. 合并前核对 PR 标题、`package.json`、`.release-please-manifest.json` 与 `CHANGELOG.md` 的首个版本，确认不兼容变更和迁移要求完整。等待元数据检查、完整测试和仓库要求的审查通过。如果准备后跨了 UTC 月份，先重新运行上一步刷新 PR，再合并。
4. 合并发布 PR 后，工作流核对版本和提交，创建 Git 标签及 GitHub Release 草稿，构建应用、LSP 工具和独立版本的 Pi 运行时镜像。上传 runtime 压缩包及 SHA-256 后才公开 Release，供在线更新使用。Agent 默认沙箱镜像由独立的 `sandbox-image` 工作流发布，参见[工具镜像部署](./RUNTIME_OPERATIONS.zh-CN.md#agent-工具镜像部署)。

常规发布无需手改版本或推送标签。显式推送 `vYYYY.MM.MICRO` 标签时，标签、包版本、清单和生成的变更日志必须一致，并符合当前应发布的版本。已公开的版本会跳过。草稿创建后构建失败时，重跑原工作流可继续同一版本，即使已跨月。先完成本次发布，再准备下一版。

## GitHub 配置与 CI

建议为准备发布的账号配置 `RELEASE_PLEASE_TOKEN` 仓库 secret，授予 release-please 所需的 contents、issues 和 pull requests 权限，以便创建的 PR 触发正常 `pull_request` 事件。未配置时工作流会回退到 `GITHUB_TOKEN`。发布工作使用 `GITHUB_TOKEN` 创建标签、登录 GHCR 和上传制品，避免标签再次触发发布。

[`ci.yml`](../.github/workflows/ci.yml) 监听 `pull_request`、指定的 `pull_request_target` 事件和 `workflow_dispatch`。普通 PR 运行授权、MCP 和会话边界测试以及 `pnpm check`。发布 PR 的 `pull_request` 检查改为运行三个分片的完整测试，`validate` 等待这些测试通过。

同仓库 `release-please--branches--` 分支还会触发 `pull_request_target` 的 `validate`。它仅运行基准分支的受信脚本，校验发布版本和三份文件的范围，不执行 PR 代码。单独通过元数据检查不能证明完整测试通过。

手动运行 `ci` 并设置 `full=true` 还可验证应用构建、runtime 制品和 Linux、macOS、Windows Connector。完整测试使用一次性 pgvector PostgreSQL 和 Docker，分片内串行。请勿连接业务数据库运行测试。完整 CI 不替代已授权的 SSH 实机或真实模型验收。
