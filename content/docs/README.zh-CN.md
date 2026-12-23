# ToolPlane 文档

先按[应用仓库的当前快速开始](https://github.com/asharca/ToolPlane#快速开始)部署，再阅读[Agent 工作台与工具](./AGENT_WORKBENCH.zh-CN.md)。本站的[迁移时项目介绍](../README.md)是历史快照，不作为当前安装与配置依据。

## 文档网站

访问 [ToolPlane 中文开发文档](https://asharca.github.io/toolplane-docs/docs/zh/)；英文入口为 `/toolplane-docs/docs/en/`，只有真实英文原文，不生成占位翻译。站点无需登录，独立于应用部署。当前内容对应开发分支，不代表线上稳定版；阅读前核对所用代码版本。中文站按以下分类组织：

本轮整理对照 ToolPlane **0.39.0** 的代码基线 [`9c6f9d8`](https://github.com/asharca/ToolPlane/commit/9c6f9d8487850979465fa10b80b33717a1599b43)。这是源码对应关系，不代表任一实例已经升级或完成运行验收。

- **用户文档**：安装、配置、集成与日常运维。
- **开发者文档**：架构、运行时实现、贡献与发布维护。
- **API 文档**：协议与接入说明。独立文档站不再提供交互式 API 参考页；运行中应用的 `/docs-api` 和 `/api/v1/openapi.json` 描述该实例自身版本。

网站采用 Fumadocs 官方布局与 MDX 编译，渲染 Markdown、代码和 Mermaid；静态搜索索引由浏览器本地检索。相对 Markdown 链接保留目标文档的语言，其他应用源码链接指向 GitHub。站点实现与维护流程见[文档编写指南](./DOCS_AUTHORING.zh-CN.mdx)和[文档仓库说明](https://github.com/asharca/toolplane-docs#readme)。

公开文档的唯一维护源是 [`asharca/toolplane-docs`](https://github.com/asharca/toolplane-docs) 的 `content/`。主题放在 `content/docs/`，图片与示例配置一并维护；不再编辑 ToolPlane 主仓库中的旧文档正文。迁入的项目 README 与 CHANGELOG 是带来源记录的历史快照，不会自动同步；应用仓库根 README 和自动生成的 CHANGELOG 仍在应用仓库维护。

`source.config.ts` 在构建时完成分类与语言识别：`.en.md` 为英文，`.zh-CN.md` 为中文，无语言后缀时按首个标题识别。路径为 `/toolplane-docs/docs/{语言}/{分类}/{原主题路径}`，去掉文件名语言后缀。新增主题应检查分类、相对链接、搜索和语言切换；不发布 Agent 指令、内部计划、隐藏文件、环境文件或私有运维数据。

合并文档 PR 到 `main` 后，GitHub Actions 使用 pnpm 和 Fumadocs 构建静态 HTML、搜索索引与资源并发布到 GitHub Pages。站点不依赖应用数据库、Node 常驻服务或运行时凭据。原应用的文档入口切换只在应用升级后生效，不能仅靠发布文档改变旧应用。

## 架构与运行时

| 文档 | 内容 |
|---|---|
| [原生 Pi SDK](./AGENT_RUNTIMES.zh-CN.md) | Pi-only 执行、不可变修订、能力 receipt/CAS 与安全边界 |

## 使用与集成

| 文档 | 内容 |
|---|---|
| [Agent 工作台与工具](./AGENT_WORKBENCH.zh-CN.md) | 插话/追问、编辑/重试/分支、导出、diff、Agent 引用、工具审批、可选工具与上下文维护；随对应应用 PR 合入后的版本生效 |
| [远程 MCP HTTP](./REMOTE_MCP_HTTP.zh-CN.md) | HTTP/HTTPS 端点、明文传输确认与能力指纹 |
| [沙箱与连接器](./SANDBOXES.zh-CN.md) | Docker、默认沙箱镜像、可选工具依赖、网络、设备连接、终端与屏幕 |
| [Agent Control MCP](./AGENT_CONTROL_MCP.zh-CN.md) | 从 MCP 客户端创建 Pi 草稿和调用 Agent |
| [外部应用与网页悬浮助手](./EXTERNAL_APPS.zh-CN.md) | 服务端 OpenAI Responses/Conversations/Files API、零后端 `<script>` 网页悬浮助手、域名白名单与多层配额 |
| [公共 Agent API](./AGENT_PUBLIC_API.zh-CN.md) | 保留的鉴权、限额、历史与当前执行限制 |
| [A2A 控制台接入](./A2A_CONSOLE.zh-CN.md) | 连接示例、凭据与本地任务调试 |
| [A2A MCP 适配](./A2A_MCP_BRIDGE.zh-CN.md) | 外部 MCP 客户端的原生任务协议 |
| [A2A 资源限额](./A2A_RESOURCE_LIMITS.zh-CN.md) | 载荷存储、输出预留与迁移 |
| [远程 A2A Agent](./A2A_REMOTE_AGENTS.zh-CN.md) | 注册、出站授权、远程委派与恢复 |
| [原生 A2A 1.0](./A2A_NATIVE.zh-CN.md) | 标准任务、事件订阅与发布授权 |
| [A2A 内部协作](./A2A_LOCAL_COLLABORATION.zh-CN.md) | 本地身份、原生委派、父任务等待与恢复 |
| [统一入口与原生 Pi 交互](./A2A_INGRESS_APPROVALS.zh-CN.md) | 普通入口准入、任务与会话映射、工具审批与原生对话边界 |
| [消息渠道](./AGENT_MESSAGING_PLATFORMS.zh-CN.md) | Telegram、飞书、QQ、微信、Discord、Slack；频道短码审批与运行中追问 |

## 部署与维护

| 文档 | 内容 |
|---|---|
| [升级与恢复](./RUNTIME_OPERATIONS.zh-CN.md) | Agent 默认/LSP/debugpy 镜像部署、GitHub 插件来源、v3 格式、自动跟随审核、受控切换与单所有者恢复 |
| [日志与审计](./OBSERVABILITY.zh-CN.md) | 日志模型、诊断抓取与保留策略 |
| [版本发布](./RELEASES.zh-CN.md) | release-please 发布流程与 GitHub 配置 |
| [共享 UI](./UI_LIBRARY.zh-CN.md) | 原版 beUI Registry 源码接入 |
| [文档编写与类型选择](./DOCS_AUTHORING.zh-CN.mdx) | 唯一正文来源、适用版本、链接与 MDX 组件 |

## 维护约定

- 每个主题维护唯一内容来源，并在本索引登记；其他位置链接到现存文档，不恢复已删除的旧专题或翻译副本。
- 行为以代码为准；跨仓库的功能变更应关联代码 PR 与文档 PR，并说明适用版本。结构图和流程图优先使用 Mermaid。
- 新专题放在 `content/docs/`，中文使用 `TOPIC_NAME.zh-CN.md`，开头说明用途与读者。
