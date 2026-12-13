# Agent 消息平台

本文按应用 main（0.39.0）的代码契约整理，覆盖运行中追问与工具短码审批；旧部署不因文档发布自动获得能力，也不代表真实平台投递已验收。Work 侧其他操作见[Agent 工作台与工具](./AGENT_WORKBENCH.zh-CN.md)。

## 频道管理

每个 Agent 设置中的“频道”默认展示全部已添加连接，以名称、平台、运行状态和开关为主。上方平台标签仅筛选列表；“添加频道”先选择平台，再创建连接并展开配置。工作区设置不再重复提供频道入口。Feishu、Telegram、QQ、WeChat、Discord、Slack 按相同顺序展示。

点击连接行的“配置”在原行下展开，同时只展开一个连接；设置只保留“基础”和“权限”两个标签，其他连接仍保留在列表中。基础管理名称、绑定、凭据与会话隔离；权限集中管理开放范围、管理员、白名单、陌生发送人处理及配对批准。“收起”返回紧凑列表；迁移和删除位于“更多操作”，确认仍在当前连接行内完成，不额外叠加弹窗。次要凭据和命令说明收在“高级设置”。桌面名称与绑定字段并排，窄屏自动改为单列。基础配置通过“保存设置”提交。

凭据编辑、访问权限、日志、对话记录、迁移和删除确认都在当前频道面板内切换，不再额外叠加弹窗；顶部“返回”回到原平台的连接列表，外层设置保持打开。原有字段失焦自动保存与即时开关行为不变。

添加频道会自动绑定当前管理账户作为执行身份，无需到 A2A 接入页面另行授权，也不要求开启 A2A 入站协作。微信绑定 Agent 后，扫码确认并保存凭据即自动启动；直接提供完整凭据添加微信时也自动启动。原有缺少执行身份的连接，在管理员重新启动、配对或保存配置时自动补齐身份，不会擅自使用工作区所有者。

频道可以先创建为未绑定的草稿。绑定 Agent 之后才能启动 runner。删除 Agent 不会连带删除
频道，频道可以重新绑定；删除频道会停止 runner，但保留会话历史。服务器启动时会恢复之
前标记为 running 或 starting 的已绑定频道；已停止的频道和不完整的草稿保持停止。
ToolPlane 保留自己的工作区鉴权和 Agent 沙箱执行模型，不引入 Cherry Studio 的 Electron
IPC 或宿主机目录访问。

管理接口为 `GET/POST /api/v1/workspaces/[slug]/agent-channels`，支持账户 Bearer token
或会话 Cookie；所有 POST 管理动作仅允许工作区所有者或管理员。POST 动作包括 `create`、`update`、`delete`、`start`、`stop`、`pair`、
`check`、`apply`、`move`、`approvePairing`、`dismissPairing`、`allowSender`、`revokeSender`、`upgradeConversations`。`GET ?logs=[connectionId]` 在工作区鉴权后返回内存中最近 200
行日志；`GET ?access=[connectionId]` 仅所有者或管理员可读，返回待审配对、已批准发送人和最近 7 天被拒发送人。已知密钥会脱敏，任何管理响应都不包含 runner 或入站 token。非密钥配置值可读可
清空。密钥字段留空表示保留已加密存储的原值。编辑运行中的连接会将其重启。

频道会话按连接 ID 和上游 chat 共同键控，绑定同一 Agent 的两个机器人不会意外共享历史。适配器上报 `dm`、`group`、`channel`、`thread` 四类会话来源：私聊每个 chat 一个会话；群组和频道默认按成员分会话；线程默认由成员共享。连接设置中的“群聊按成员分会话”“线程按成员分会话”可调整这一规则。已有会话不会改键：没有新键会话时，普通消息继续使用旧键下的最新会话；显式 `/new` 按当前规则新建。

频道会话出现在 Work 侧栏 Channels 分组中对应 Agent 之下。它们是普通的
`Conversation`/`Message` 历史，不是 Work 会话。选中会话会跳转到
`/app/[workspace]/work?agent=[agentId]&c=[conversationId]`，复用现有 Work 界面及其侧
栏、搜索和沙箱工具。`/app/[workspace]/chat` 保留给助手使用；旧的 Agent chat 路由重定
向到 Work。频道对话只读观察通过 SSE 展示本轮文本、执行阶段与实际工具活动，结束落库后切换为历史消息；同一页面持续接收后续回合，无需手动刷新。观察不会提交任务、授予工具权限或重放执行；原生对话回答仍只允许执行所属账户。迁移后旧历史仍归原 Agent。

频道消息直接进入通用 Agent 执行核心，普通执行不依赖 A2A 开关。上游正常收到实际结果，而不是逐条“已接受”回执；执行失败会在会话保存安全的失败消息并回传提示，不自动重放。执行中的回复按工具调用分段：每次工具调用前的文字单独成为一条消息（Discord、Slack、飞书先流式编辑再定稿，其他平台直接发送），之后的文字另起新消息，最终回复只发送尚未发出的部分。同一会话执行中收到的普通文字消息直接插入当前上下文（Pi steer）：在当前工具调用结束后、下一次模型请求前送达，不等整轮结束；命令和带附件的消息仍按序在下一轮处理。Pi 扩展需要原生确认、选择或文本输入时，频道发送会话 Work 链接；绑定的执行账户登录后回应原生对话，不需要进入 A2A 设置。此类原生对话与下面的频道工具审批不同：交互通知发送失败不自行中断已有任务，工具审批通知发送失败则拒绝对应工具，不自动放行。最终回复投递失败不会制造第二条执行失败回复。会话执行状态、原生 dialog 和 todo 投影通过 `/api/v1/agents/{agentId}/conversations/{conversationId}/execution` 读取，POST 接受原生 `extension_ui_response`；只接受同源登录态及该执行的所属账户，并拒绝过期或重复回答。持久化回复不代表上游已确认投递，不承诺跨重启 exactly-once。

连接行的“查看频道观测”打开工作区日志中的频道视图（`/app/[workspace]/observability?tab=channels&channelId=[connectionId]&agentId=[agentId]`），集中查看对话记录和连接运行日志，不再放在设置标签中。对话记录每五秒增量读取已持久化的新消息，按会话显示最新消息和已加载数量；首次读取最近 100 条，可继续加载更早记录。通过会话链接进入 Work 查看完整历史、正在执行的文本和工具过程。运行日志支持暂停、筛选和复制；两类视图均不提供发送、编辑、重试或删除消息操作。

读取接口为 `GET /api/v1/workspaces/[slug]/agent-channels?history=[connectionId]`，可用 `after=[messageId]` 增量读取或 `before=[messageId]` 向前分页。每页最多 100 条，仅投影用户／智能体消息的文本，不返回工具内部数据或频道凭据。每次请求检查工作区成员身份、连接归属及游标所属频道；迁移后只读取连接当前 Agent 的记录，原 Agent 历史仍保留在其已有会话中。

实时观察接口为 `GET /api/v1/agents/{agentId}/conversations/{conversationId}/events`，只接受同源浏览器登录态。服务端校验工作区、Agent、会话与任务绑定，持续重查权限并在撤权时清空输出、关闭订阅。普通频道输出对所属工作区成员可见，不等于获得原生交互的回答权限。连接恢复读取最新快照，不重放任务；进程重启后已持久化的最终活动仍可恢复，执行中的内存片段不保证跨重启保留。

飞书/Lark 注册使用扫码设备流程，自动保存返回的 App ID 和 App Secret。微信使用现有的
iLink 配对流程。轮询在完成、过期、失败或关闭编辑器时停止。主要凭据字段与参考实现一致；
ToolPlane 额外策略和微信手动凭据保留在 Advanced 之下。

各平台的接入方式没有统一 URL。每个生态有自己的配置界面：bot token 表单、Socket Mode
应用、扫码、本地 daemon、邮箱收件箱或公开 webhook 回调。

ToolPlane 平台负责原生频道工作和 Agent 执行。一个频道连接属于一个 Agent，代表一个配
置好的外部生态入口。

## 发送人准入

准入在 Agent 执行之前检查，包括 HTTP 交接边界这一层。未配置白名单时默认拒绝；连接设置中的“对所有人开放”允许任何人（控制台会显示警告）。判定顺序：平台私聊／群组策略为 `disabled` 时拒绝；chat／频道白名单；频道管理员；Discord 角色白名单；最后是开放、平台 `*_ALLOWED_USERS` 或已批准发送人之一。频道管理员只跳过用户和角色白名单，不跳过 chat 白名单。

陌生私聊按连接设置处理：`pair` 回复 8 位配对码（1 小时过期、每连接最多 3 个待审、同一发送人一小时内只回复一次），由工作区所有者或管理员在频道的访问管理中批准；`ignore` 静默；`decline` 回复一次后静默 24 小时。群组、频道和线程中的拒绝始终静默。平台策略为 `allowlist` 时按 `ignore` 处理，为 `pairing` 时按 `pair` 处理。每次拒绝记录 `channel.sender_rejected`（同一发送人与规则每分钟最多一次，不含配对码），访问管理中可一键允许。

升级前的连接沿用原有效行为：服务启动时把“白名单为空即放行”的旧连接显式写为“对所有人开放”，并移除已废弃的 `*_ALLOW_ALL_USERS` 凭据项；托管 runner 连接保持按 chat 共享会话。

## 频道工具审批

先在 Agent 设置中配置 `toolApproval`，经现有草稿、准备、权限审核和应用修订流程生效；旧会话须显式升级。模式与工具分类见[工具审批](./AGENT_WORKBENCH.zh-CN.md#工具审批)。该策略作用于普通频道根回合；A2A 根任务、委派后代和触发器不弹人工审批，即使 deny 覆盖也自动放行并记录审计，不要把它当作无人值守 deny 安全闸。

需要询问时，当前 adapter 把工具名、脱敏参数摘要、10 位短码与到期说明发到原 chat/thread。原发起者在同一位置回复：

```text
/approve <10位短码>
/deny <10位短码>
```

命令大小写不敏感。短码不是授权凭据；回复者除须仍通过发送人白名单/配对/角色等准入，还必须是原发起者，platform、chatType、chat 和 thread 均匹配。管理员身份不会自动代替原发起者。待审批最长 120 秒，任务/租约截止可能更短；过期、重复决定、错路由和已撤权都不生效。

审批回复在入站队列/会话运行锁之前截获，不会排在正在等待它的回合后；审批及格式错误的审批命令不进入模型历史。控制台只展示只读频道卡片，不能用 Work 的控制台审批接口绕过频道发送者授权。adapter 不可用、通知发送失败或缺少可信原始路由时拒绝执行，不猜测授权或自动批准。

批准只绑定一次精确工具名/参数，宿主仍须在有效租约下单次消费；无“本会话总是允许”。拒绝、超时或通道故障产生失败工具结果，模型可继续回答，不自动把整轮判失败。扩展任意 Node/文件/网络代码不被此审批隔离。


## 会话操作

一般频道命令与同一 chat 的传入消息按序处理，命令输出不进入模型上下文；工具审批回复按上节在队列前截获。频道配置面板列出可用命令。

| 命令 | 谁可用 | 作用 |
| --- | --- | --- |
| `/help`、`/whoami` | 已准入发送人 | 列出命令；返回上游 ID 与角色（管理员／用户） |
| `/status` | 已准入发送人 | 当前会话、固定修订与当前修订、模型（含会话覆盖标记）、角色和分会话方式 |
| `/new` | 已准入发送人 | 新会话，使用当前已发布修订；旧历史保留但不带入 |
| `/resume [n]` | 已准入发送人 | 列出同一路由键下最近 10 个会话；带序号时切换到该会话 |
| `/compact [focus]`、`/handoff [focus]` 等 Pi SDK 命令 | 已准入发送人 | 在固定修订的原生会话中执行；handoff 是交接式压缩，不是新任务或权限授予 |
| `/upgrade` | 频道管理员 | 把当前会话原地升级到当前修订，保留历史和会话模型覆盖 |
| `/model [list｜<provider:model>｜<model>｜reset]` | 频道管理员 | 仅修改当前会话的模型；`reset` 恢复固定修订的模型 |
| `/approve <短码>`、`/deny <短码>` | 仍获准入的原发起者，原 chat/thread | 决定当前有效的单次工具审批，不进入模型历史 |

频道管理员是连接设置中填写的平台用户 ID。`/new` 和 `/upgrade` 需要确认：Discord 与 Telegram 显示原生按钮，其他平台回复 `/new now` 等文本确认；确认 2 分钟内有效，带 `now`、`--yes` 或 `-y` 可跳过。`/new` 仅频道可用；新工作会话通过智能体侧栏的新建工作入口创建。

`/model` 的会话覆盖只能选择本工作区模型提供商已列出的模型，执行前实时校验；覆盖不改变智能体默认模型和固定修订，`/new` 新建的会话不带覆盖。提供商或模型被移除后，该会话的轮次以 `MODEL_OVERRIDE_UNAVAILABLE` 失败，需发送 `/model reset` 或换选模型。

控制台的频道连接行显示仍使用旧修订的频道会话数量，可一键升级空闲会话；执行中的会话跳过。Work 中选中的频道会话同样显示修订更新提示。

入站消息在准入后先持久化再处理：按 chat／线程串行、90 秒租约、最多 3 次尝试，重启后恢复未完成事件；同一平台消息 ID 重复投递不会产生第二轮执行。每连接最多积压 200 条，超出时记录错误并丢弃；已完成和失败的事件保留 7 天。最终回复在崩溃窗口内可能重复投递，不承诺跨重启 exactly-once。

同一正在执行会话收到新的普通文本时，会再次检查 sender/chat/role、执行身份、连接与沙箱绑定，并作为当前原生回合的 `steer` 插话：在当前工具调用结束后、下一次模型请求前送达，继承该准入任务的模型、修订、权限、预算与剩余时限；不是独立并发任务。命令和附件仍走已有路径，现有原生入站只支持文本，不由此新增附件支持。

已接收但未消费的入站行保持 queued，消费时与用户 transcript 在同一数据库事务中完成；控制重发按持久消息身份去重。回合已结束、队列满或不支持排队时，保留持久行并回落到回合结束后的普通执行。控制台清空原生队列也不会删除这些 durable ingress，稍后仍可执行，不等于撤销已经接受的频道消息。最终聚合回答仍发送到原回合回复位置，不为每条追问建立独立 reply-to。Pi 文件与平台数据库仍存在跨系统崩溃窗口，不承诺极端情况下 exactly-once。

智能体侧栏保留 New work 控件。操作绝不会把控制台文本作为频道消息发出，也不会把
用户带进助手界面。

Work 输入框在 `+` 和 `/` 之间共享一个五项菜单：附件、已存 prompt 管理、MCP prompts、
MCP resources、用户可调用的已绑定 skills。菜单和固定工具栏均不再提供“新任务”。
`@` 在当前沙箱中搜索文件和会话（包括频道历史），排除当前会话，也可从已授权的 Agent 分组选择本地/远端委派目标。引用读取校验工作区、Agent、固定修订和实时权限；Agent 引用本身不启动任务或授予协作权，详见[工作台指南的 Agent 引用说明](./AGENT_WORKBENCH.zh-CN.md)。选中的引用以可移除 chip 呈现，作为带引用元数据的 text part 持久化，并进入 runtime 上下文。Prompt 模板按 Agent 存储，不存浏览器。菜单的 **Customize
toolbar** 项可以固定/取消固定动作、拖拽按钮排序、恢复默认。固定的动作离开根菜单；
工具栏偏好在本浏览器内跨 Work 会话持久化。

`/` 列出当前 Pi SDK 支持的原生命令（而非额外的 `+` 工具），包括 `/compact [focus]` 和 `/handoff [focus]`。选中即插入命令，提交即执行；不支持的命令绝不会变成普通模型 prompt。handoff 在空闲非空会话中生成交接文档并作为原生 compaction summary 提交，不依赖 checkpoint/rewind 可选工具，不回退文件；详见[工作台指南](./AGENT_WORKBENCH.zh-CN.md)。历史非 Pi 运行时命令记录仍可读取，不恢复旧命令执行。

命令通过固定修订的原生 SDK 执行，不在宿主机侧模拟。Work 命令与普通轮次使用相同的协调器、实时授权和独立会话沙箱；原生 daemon 在轮次间保留会话状态，恢复以原生会话文件为准。压缩改变该原生会话的活动上下文，`/new` 另起一个会话；不重放旧平台历史来恢复执行。命令输出作为普通助手回复存储和渲染，支持复制（包括旧命令记录）；控制类读数不进入模型上下文。

## 触发器结果投递

定时或 Webhook 触发器可选择“将结果发送到频道”：目标是同一 Agent 已绑定的原生频道连接（飞书、Telegram、QQ、微信、Discord、Slack）中的一个 Chat ID。表单列出该连接最近频道会话中的目标供选择，也可手动填写；在目标会话发送 `/whoami` 可查看 Chat ID。保存时校验连接属于同一工作区、绑定到该 Agent 且支持原生传输，否则返回 `INVALID_TRIGGER_DELIVERY`。配置与手动运行仍限工作区所有者或管理员；保存成功不证明上游 Chat ID 可达。

运行结算后，最终回复（失败时为 `Trigger "<名称>" failed (<错误码>).`）通过正在运行的频道连接主动发出；空回复或静默回复记为“已跳过”。频道不可用时由每 15 秒运行的调度器重新尝试，等待达到 10 分钟后记为 `CHANNEL_UNAVAILABLE`；已尝试发送但平台报错记为 `TRIGGER_DELIVERY_FAILED`，不自动重试以避免重复消息。发送时连接已删除、改绑或不再支持原生传输记为 `TRIGGER_DELIVERY_TARGET_INVALID`；重启恢复发现停留在发送中则记为 `TRIGGER_DELIVERY_INTERRUPTED`。投递状态独立于运行状态，投递失败不会把运行标记为失败，也不承诺跨重启 exactly-once。

每次获准创建的触发器运行新建会话，Work 侧栏把它们收进各 Agent 下默认折叠的“触发器”文件夹，可在现有会话权限范围内继续追问。投递记录保存的是触发器最近一次运行的状态，不是逐条消息的持久发件箱；较早运行迟到的结算不能覆盖最新运行的结果或投递。

## 订阅外部动态

触发器类型还包括三种订阅，按自己的 Cron 和时区轮询，新建时默认每 15 分钟：

| 类型 | 配置 | 凭据 |
|---|---|---|
| GitHub 通知 | 通知原因（默认“请求我评审”“提及我”），可选 `owner/repo` 列表 | 能读取通知的 GitHub 令牌 |
| X 提及 | 数字用户 ID | 用户自己 API 套餐的 Bearer Token |
| YouTube 频道 | `UC…` 频道 ID | 无，读取公开视频 Feed |

令牌加密保存，只写不读，接口和提示词中都不出现；编辑时留空即保留原令牌。配置或凭据无效返回 `INVALID_TRIGGER_SOURCE`。

每条订阅首次成功同步时只记录现有内容作为基线，不运行 Agent。之后每次轮询只把未见过的条目作为一个 JSON 数组填入 `{{payload}}` 并运行一次；没有新条目时不运行、不发送。去重按条目 ID 和版本：GitHub 使用通知线程的 `updated_at`，因此同一线程出现新动态会再次通知，重复轮询和重启则不会。条目在运行准入前记为已处理，运行失败会在触发器上显示失败，但不会在下次轮询时重发。

提示词前会自动加入说明：条目来自外部，只作为数据处理；不要引用私有仓库内容；YouTube 只依据标题和简介分析，不等于看过视频。新建表单预填的提示词要求 Agent 写明原因、原文链接和建议操作，没有值得关注的内容时只回复 `[silent]`，此时按静默回复跳过投递。订阅只读取，不评论或发帖。

触发器卡片显示上次同步时间和结果。平台限流记为“已限流”，按平台给出的重置时间重试，没有时按 1、2、4…分钟退避，最长 1 小时；其他失败（`SUBSCRIPTION_AUTH_FAILED`、`SUBSCRIPTION_SOURCE_NOT_FOUND`、`SUBSCRIPTION_FETCH_FAILED`、`SUBSCRIPTION_RESPONSE_INVALID`）使用同样的退避。“立即运行”立刻同步一次。暂停开关停止轮询。

## 职责划分

平台频道层负责：

- 原生应用创建、OAuth、bot token、扫码配对或 daemon 会话
- 签名校验和 challenge 握手
- 平台白名单和频道/用户策略
- 轮询、WebSocket、webhook、IMAP 或 bridge 事件接收
- 文件/媒体下载与上传
- 通过平台 SDK 完成最终回复投递

Agent runtime 负责：

- 工作区和 API token 鉴权
- Agent 模型/工具/skill/沙箱解析
- 会话与消息持久化
- 从来源元数据派生稳定的 `sessionKey`
- 有意静默（intentional silence）处理

## 原生传输

频道适配器改编自 Cherry Studio 的 Node 频道实现，对应 revision
c03519c028cfe25e32060ad7dcdeea531f22fd46。见 `src/lib/agents/channels/NOTICE` 和保留
的 AGPL 许可证。Electron IPC、宿主目录凭据存储和 Cherry 的 Agent 执行器不在其中。

| 平台 | 原生传输 | 凭据 |
| --- | --- | --- |
| Telegram | grammY Bot API 轮询 | Bot token |
| 飞书 / Lark | 官方 Lark Node SDK WebSocket | App ID 和 secret |
| QQ | 官方机器人 REST API 和 WebSocket 网关 | App ID 和 secret |
| 微信 | 腾讯 iLink 轮询与加密媒体 | 扫码签发的 token 和账户 ID |
| Discord | REST API 和 Gateway WebSocket | Bot token |
| Slack | REST API 和 Socket Mode | Bot token 和 app token |

`channel-runtime.ts` 在常驻 Node 服务器中管理这些适配器。入站消息直接调用
`runAgentChannelMessage`，回复使用同一适配器。频道层没有 Python 平台导入或外部运行时 checkout 路径；Agent 执行统一使用固定修订的 Pi SDK，频道传输从不选择或替换 Agent runtime。企业微信（WeCom）和钉钉的旧记录保留，其旧托管启动器不可用；回调集成保持独立，且必须对交接进行鉴权。

## 归属与迁移

频道属于 Agent，只能在 Agent 设置的**频道**中创建和管理；沙箱详情页不再提供频道入口。创建
请求必须带 `agentId`，缺少时返回 400。`AgentChannelConnection.sandboxId` 由 Agent 的默认
沙箱自动填入，调用方不能指定。托管公网端点沙箱除外。

工作区级管理 API 保留，但工作区设置不再提供全频道列表入口。`GET ?agentId=...` 只返回该
Agent 的频道。`POST { action: "move", connectionId, sandboxId }` 把频道移动到同一工作区的
另一个沙箱。移动前先停止旧适配器并中止进行中的轮次再重新绑定。凭据、配对状态、连接
ID 和入站 token 保持不变，因此迁移不需要重新扫码。活跃频道会对目标 Agent 重启。没有
Agent 的目标收到一个停止的草稿。重启失败会回滚原绑定。

历史仍归原 Agent；目标 Agent 开启自己的会话。调用方不能复用原 Agent 的会话 ID。已排
队的旧消息和迟到的适配器事件在移动后不能再回复。Runtime 轮次会显式收到频道的沙箱 ID。

入站事件已持久化（见上文队列说明），但适配器连接状态仍是单进程的；日志在内存中保留最近
200 行。要用同一套 bot 凭据运行多个应用副本，请先引入适配器的分布式归属。

## 接入流程类型

平台目录在 `src/lib/agents/platforms.ts`。每个条目包含 `setupFlow`、凭据字段、配置步
骤、连接模式，以及是否真的需要公网回调 URL。

以下为平台目录的流程描述，**不是当前原生适配器支持清单**。当前内置运行仅支持上文六种平台；其他条目、别名及历史配对契约不表示存在可启动的 runner，自定义集成须另行实现并鉴权。

| 平台 | 流程 | 用户第一步 | 需要公网回调？ |
| --- | --- | --- | --- |
| Telegram | Bot Token | 粘贴 BotFather token 和允许的 Telegram ID | 否 |
| 企业微信 | 扫码 | 扫企业微信二维码；回退为 Bot ID + Secret | 否 |
| 微信 | 扫码 | 扫微信二维码进行 iLink 登录 | 否 |
| Slack | Socket Mode | 粘贴 `xoxb-` bot token 和 `xapp-` app token | 否 |
| Discord | Gateway Bot | 粘贴 bot token 并启用 privileged intents | 否 |
| WhatsApp Cloud | Cloud Webhook | 配置 Meta 应用凭据和回调 URL | 是 |
| 企业微信回调 | Webhook Callback | 创建自建应用和加密回调 | 是 |
| LINE | Webhook Callback | 配置 Messaging API 频道 webhook | 是 |
| SimpleX | 本地 Daemon | 把平台 worker 指向 `simplex-chat` WebSocket daemon | 否 |
| ntfy | Topic Subscribe | 让平台 worker 订阅一个 topic | 否 |

## 扫码与配对流程

有些平台不能只靠静态 token 表单配置：

- 企业微信 AI Bot 设置显示二维码；扫码返回 Bot ID 和 Secret。
- 微信/iLink 登录显示二维码；扫码返回账户/会话数据。
- WhatsApp bridge 设置显示必须在手机 App 中扫描的配对二维码。
- Signal 链接以 `signal-cli link` URI 开始，应渲染为二维码。

ToolPlane 把这些建模为两阶段频道连接：

```text
create channel -> request QR -> user scans -> poll provider -> save credentials -> stopped -> running
```

对支持扫码的平台，UI 不要求用户粘贴二维码载荷。ToolPlane 主动调用平台设置端点，把
短期配对会话存进频道配置，渲染返回的二维码内容，并轮询平台等待扫码完成。提供方返回
凭据后，ToolPlane 将其加密存到频道上。

保留的扫码端点契约如下（企业微信旧配对代码不代表当前原生 runner 可启动；当前飞书设备扫码流程见上文）：

| 平台 | 二维码请求 | 轮询结果 | 保存的凭据 |
| --- | --- | --- | --- |
| 企业微信 | `work.weixin.qq.com/ai/qc/generate` | `work.weixin.qq.com/ai/qc/query_result` | `WECOM_BOT_ID`、`WECOM_SECRET` |
| 微信 | `ilink/bot/get_bot_qrcode` | `ilink/bot/get_qrcode_status` | `WEIXIN_ACCOUNT_ID`、`WEIXIN_TOKEN`、`WEIXIN_BASE_URL` |

WhatsApp、Signal、元宝等 bridge 平台的目录描述仍需额外集成实现，当前应用没有为其提供可启动的原生 bridge runner。`requiredAt: "start"` 仅表示目录凭据的阶段要求，不能据此推断已具备接收消息、配对或投递能力。

## 端点

每个 Agent 仍暴露一个通用内部端点：

```text
POST /api/v1/agents/:agentId/messages
```

配置好的频道使用按连接的端点：

```text
POST /api/v1/agent-channels/:connectionId/events
```

该端点在用户于 Agent UI 中创建频道连接时生成。它是原生平台处理与 ToolPlane Agent
runtime 之间的边界。例如：

- Telegram 设置从 `TELEGRAM_BOT_TOKEN` 开始；托管 runner 随后接收 Telegram 更新并调用
  ToolPlane。
- Slack 设置从 Socket Mode token 开始；Slack 事件经平台持有的 WebSocket 到达。
- 微信设置从扫码开始；原生传输长轮询 iLink。
- WhatsApp Cloud 确实需要公网 HTTPS 回调，因为 Meta 通过 webhook 投递消息。

频道交接端点要求生成的频道 token：

```text
Authorization: Bearer <toolplane-channel-token>
```

对无法发送自定义 Authorization 头的 webhook 产品，频道端点也接受 query token：

```text
POST /api/v1/agent-channels/:connectionId/events?token=<toolplane-channel-token>
```

通用 API token 供内部服务和自定义集成经 `/api/v1/agents/:agentId/messages` 使用，不
是常规的原生频道路径。

## 归一化交接格式

托管 runner 和回调处理器可以在 ToolPlane 有归一化器时向频道端点发送原生载荷，也可以
直接发送归一化格式：

```json
{
  "message": "hello",
  "source": {
    "platform": "slack",
    "chatType": "channel",
    "chatId": "C123",
    "userId": "U123",
    "threadId": "1720000000.000100",
    "messageId": "1720000000.000200"
  }
}
```

## 响应契约

托管 runner 和回调处理器按 `delivery` 字段分支。

```json
{
  "agentId": "agent-id",
  "conversationId": "conversation-id",
  "delivery": "message",
  "message": "Reply to send back to the platform.",
  "rawMessage": "Reply to send back to the platform.",
  "sessionKey": "msg:slack:channel:C123:1720000000.000100",
  "source": {
    "platform": "slack",
    "chatType": "channel",
    "chatId": "C123",
    "userId": "U123",
    "threadId": "1720000000.000100"
  }
}
```

如果 Agent 最终回复恰好是 `[SILENT]`、`SILENT`、`NO_REPLY` 或 `NO REPLY`，ToolPlane
返回：

```json
{
  "delivery": "silent",
  "message": "",
  "rawMessage": "NO_REPLY"
}
```

该助手轮次仍会持久化在会话记录中。

## 平台目录 slug（不等于原生运行支持）

- `api`
- `webhooks`
- `open_webui`
- `telegram`
- `discord`
- `slack`
- `google_chat`
- `whatsapp`
- `whatsapp_cloud`
- `signal`
- `sms`
- `email`
- `homeassistant`
- `mattermost`
- `matrix`
- `dingtalk`
- `feishu`
- `wecom`
- `wecom_callback`
- `weixin`
- `bluebubbles`
- `qqbot`
- `yuanbao`
- `teams`
- `teams_meetings`
- `msgraph_webhook`
- `line`
- `ntfy`
- `raft`
- `irc`
- `simplex`
- `photon`

连字符别名也被接受，如 `whatsapp-cloud`、`wecom-callback`、
`teams-meetings`、`msgraph-webhook`、`open-webui`。
