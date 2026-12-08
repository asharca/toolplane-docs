# 原生 A2A 内部协作


控制台提供显式的 A2A 协作开关、连接信息与本地任务调试，见[A2A 接入指南](A2A_CONSOLE.zh-CN.md)。下面的 Bearer API 保持不变；普通聊天、Work、Control MCP 和频道使用通用 Agent 执行核心，不需要启用 A2A。

本文供维护 Agent 配置、原生执行器和任务调度的开发者使用。A2A 协议 Handler 负责网络请求、认证与协议投影，`src/lib/agents/execution/` 负责通用准入、调度、固定修订、工具与审批；普通入口不再调用 A2A Handler。内部执行仍复用既有 Task、Context、去重和事件存储；官方 `@a2a-js/sdk@1.2.0` 的网络类型与状态保持不变。

## 边界与入口

本地 Context 使用 `targetKind=local`、工作区、Agent、调用用户和配置指纹；不创建虚假的
Endpoint、API 客户端或私人 Conversation。公开 Context 保留发布修订与客户端隔离。
公共凭据不能访问本地入口，公共执行服务也不能取得私人 Agent 的权限。

本地可执行目标仅为 Pi SDK 1.5.2，兼容记录 0.87.1 的修订、会话和捕获包；其他运行时历史只读。使用已应用修订中的模型、MCP、Skill、能力包及沙箱环境，具体规则见[版本与修订兼容](RUNTIME_OPERATIONS.zh-CN.md#不可变-pi-sdk-修订)。
`Context.id` 绑定独立原生上下文；没有绑定会话的 Context 拥有自己的 gVisor 会话沙箱，绑定在会话上的 Context 与该会话共用沙箱。同一上下文串行，不同会话之间不共享 HOME 或可写卷。

新链路直接接原生沙箱执行端口，不调用旧 `runAgentTurn`、旧协作 Worker、Responses API
或 `runDedicatedSandboxTurn`。受支持运行时的经典聊天、Work、Control MCP 和显式授权渠道
现在通过[统一入口与原生 Pi 交互](A2A_INGRESS_APPROVALS.zh-CN.md)使用同一核心；历史数据不自动重放。[A2A 接入页面](A2A_CONSOLE.zh-CN.md)提供开关、连接示例和任务树。

## 显式启用和调用

先配置调用方与目标的模型、联网 Docker 沙箱及工具，在调用方已有的“子智能体”设置
中选择允许的目标。这些有向关联只表示委派范围，不自动开放整个工作区。

入站 `a2aInboundEnabled` 与出站 `a2aOutboundEnabled` 独立且默认关闭。委派由调用方
的出站策略和有向关联授权，目标无需开放入站；入站只控制 A2A 接口与任务控制台的直接
调用。普通聊天、Work、control 发起方无需开放自己的入站；账户令牌根入口另需 `a2aInternalEnabled`。
工作区所有者或管理员可通过下列入口配置：

```bash
curl -X PUT "$TOOLPLANE_URL/api/v1/workspaces/$WORKSPACE/agents/$AGENT_ID/a2a/local" \
  -H "Authorization: Bearer $ACCOUNT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"enabled":true,"inboundEnabled":true}'
```

用同一入口的 `GET` 获取标准 Agent Card，`POST` 发送 A2A 1.0 JSON-RPC。
普通成员可以调用已明确开启的本地 Agent，但不能启用它。管理写入会在事务中重新检查
管理员身份并写审计。仅接受有效的账户级 Bearer；Cookie、Toolkit Token、公共服务密钥、
运行凭据和带 Origin 的浏览器请求不能作为该入口的身份。

同一管理员 PUT 接受 `outboundEnabled` 和严格的 `policy`（`schemaVersion: 1`、`targets`）。
每个目标包含 `kind`、`targetId`、`capabilityIds`、`maxCalls`、`maxDepth`、`maxConcurrent`、
`timeoutSeconds`、`maxInputBytes`、`dataAllowance: "text_only"`。可选 `budget` 包含
`currency`、`maxAuthorizedCostMicros`、`authorizedCostPerCallMicros`；这是授权预留，
不是供应商实际费用。每次新调用/续写均消耗单次预留，失败或结果未知不退回；相同消息重试
不重复消费。严格策略拒绝测量账单硬上限和 token 限额，不能假装对端提供了费用证明。
策略不匹配、次数/费用耗尽时，运行工具持久化 INPUT_REQUIRED 并返回 `approvalRequired`，
不创建子任务、不发送数据。模型不能批准；已批准范围内的确认可恢复原上下文，扩大权限
需管理员修改策略并创建新任务/修订，不能用一句回复扩大历史上下文。固定修订与实时授权的交集见[原生 Pi SDK](AGENT_RUNTIMES.zh-CN.md)。

遵循 [A2A 1.0 AgentCard 语义](https://a2a-protocol.org/v1.0.0/specification/#441-agentcard)，
卡片的 `description` 返回 Agent 配置的简介，并去掉首尾空白；未填写或只有空白时，
兜底为 `Explicitly enabled workspace-local Agent.`。`skills` 列出 Agent 直接关联或通过 Toolkit
关联、且允许 Agent 调用的已安装 Skill，按已安装 Skill ID 去重；名称和说明来自已安装
Skill/目录元数据，禁止 Agent 调用的 Skill 不返回。没有符合条件的 Skill 时返回空列表。
卡片不包含私有系统提示词或 Skill 正文。修改简介不改变执行配置指纹，也不会使已有任务授权失效。

```bash
curl "$TOOLPLANE_URL/api/v1/workspaces/$WORKSPACE/agents/$AGENT_ID/a2a/local" \
  -H "Authorization: Bearer $ACCOUNT_TOKEN" \
  -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{
    "message":{"messageId":"review-001","role":"ROLE_USER","parts":[{"text":"分别委派代码审查与测试，汇总结果。"}]},
    "configuration":{"returnImmediately":true,"historyLength":0}
  }}'
```

后续查询、订阅、取消及输入补充仍使用标准 `GetTask`、`SubscribeToTask`、`CancelTask`、
`SendMessage`。同一消息 ID 只可重试完全相同的内容。`taskId` 用于尚未终结且需要输入的
任务；已终结任务需要创建新任务。原生 RPC 和返回状态不增加自定义的委派方法或等待状态。

### 在同一 Context 中继续

已终结任务的后续问题可以放进原来的会话：新的 `SendMessage` 不带 `taskId`，在
`message.contextId` 填原任务的 Context，并可用 `referenceTaskIds` 引用前一个任务。接收方
在同一原生会话里执行新任务，能看到之前的对话。规则如下：

- 同一 Context 同时只能有一个执行中的任务，前一个任务未终结时提交会被拒绝。
- 同时提供 `taskId` 与 `contextId` 时二者必须属于同一 Context，否则请求无效。
- `referenceTaskIds` 只能引用调用方自己可见的任务，只作为上下文提示，不授予权限。
- Context 固定创建时的 Agent 修订。目标 Agent 应用新修订后，旧 Context 不能继续，需要新建任务。
- Context 自创建起按授权中的保留天数到期（最长 30 天），到期或被清理后再引用返回 `TaskNotFound`。

## 运行时协作工具

Pi 执行中的协作工具如下，没有出站授权时不提供 `pi_a2a_*`。它们调用同一任务核心，
不是另外一套 A2A 网络协议或独立的任务存储；目标统一写成 `agent:<Agent ID>`（本工作区
Agent）或 `remote:<连接 ID>`（已注册的远程 A2A Agent）。

| 工具 | 作用 |
| --- | --- |
| `pi_a2a_peers` | 返回当前 Agent 已获准调用的本地与远程目标 |
| `pi_a2a_submit` | 委派一条请求，默认最多等待约 4.5 分钟并返回结果与文件；仍在运行时返回 `pending: true`。`wait: false` 可先发起多个子任务；`files` 附带沙箱文件；`taskId` 继续之前的子任务（见下文） |
| `pi_a2a_status` | 查询直接子任务的状态、结果和已接收文件；`retryFiles` 只重试文件接收，不重跑任务 |
| `pi_a2a_cancel` | 请求取消直接子任务及其后代，是否已停止仍需确认 |
| `a2a_publish_artifact` | 向当前任务发布不可变的文本、JSON 或任务文件交付物 |

`messageId` 由模型为每次提交生成；相同 ID 与相同内容的重试返回已接受的任务，不会重复委派。

### 继续同一个子任务会话

`pi_a2a_submit` 的 `taskId` 填同一父任务之前委派给**同一目标**的直接子任务 ID：

- 该子任务正在追问（INPUT_REQUIRED）时，本条消息作为对追问的回答，继续原子任务。
- 该子任务已终结时，创建一个新的子任务并加入原来的 Context，子 Agent 在同一原生会话里
  继续，能看到之前的对话；前一个子任务作为 `referenceTaskIds` 引用。
- 不传 `taskId` 时每次委派都开始新的 Context，子 Agent 看不到之前的对话。

`taskId` 不是当前父任务的直接子任务时调用失败；Context 的归属、目标绑定和修订会在提交时
再次校验，上一节的 Context 规则同样适用。远程目标的续接方式见
[远程 A2A Agent](A2A_REMOTE_AGENTS.zh-CN.md#继续同一远端会话)。

模型不能提供调用用户、父任务、根任务、委派深度、截止时间或授权凭据来覆盖服务端状态。
签名运行凭据同时绑定任务与本轮执行租约，不能拿普通模型代理 Token 委派任务。
进入等待、追问或终态后，该轮凭据立即失效；恢复时重新签发。模型与 MCP 代理也检查这一
租约，而不只是协作接口检查。账户 Token 不投影到沙箱中。

## 等待、追问和恢复

`pi_a2a_submit` 默认在工具内等待子任务，最长约 4.5 分钟。仍未完成，或用 `wait: false`
发起后，父 Agent 可以继续其他工作、稍后用 `pi_a2a_status` 查询；如果本轮**正常结束**时
仍有未终结的直接子任务，核心记录等待条件、回收执行租约和沙箱写入槽，父 Task 对外仍为
`TASK_STATE_WORKING`。内部 `phase` 区分 queued、executing、waiting、resumable、paused、
done，不把这些作为 A2A 枚举发送。

等待的子任务全部完成、失败、取消或需要输入/授权时，父任务进入可恢复阶段。领取动作
在事务与租约控制下只发生一次；父任务在原 Context 获得一条用户角色的结果通知并继续。
子任务内容是**不可信任务数据**，不是系统指令或权限。结果过大时只附 ID，调用方通过
查询工具取回，不把无限文本塞进上下文。

子任务追问会唤醒父任务。父任务用 `pi_a2a_submit` 的 `taskId` 回答该子任务，再次等待；
无法回答时可向自己的调用者追问。不能通过崩溃或超时把任务伪装成一次成功暂停。

根任务取消、失败或授权失效会传播至后代。运行中的任务先收到取消请求，执行器真正
停止后才确认取消；已经发生的外部操作不会回滚。服务重启保留持久等待/可恢复记录，但
原先正在执行且结果不确定的任务失败终结，不自动重放其副作用。

## 交付物

本地输入与输出支持标准 A2A 1.0 文件 Part（`raw` 或 `url`，并声明 filename 和 mediaType）；
接收完成后才能执行。远端还必须在 Card 中声明对应 MIME。文件支持不会扩大公共端点能力；当前没有公共执行适配器。

运行中的本地 Agent 可调用 `a2a_publish_artifact`：

```json
{
  "artifactId": "review-v1",
  "name": "review.json",
  "parts": [{ "data": { "approved": false, "findings": [] }, "mediaType": "application/json" }]
}
```

内联 Part 使用标准 A2A 的 `text`、`data` 或规范 Base64 `raw`；文本及结构化交付内容合计仍受 32 KiB 交付物预算约束。内联文件 `raw` 单独使用管理员设置的 A2A 内联文件上限，默认 32 KiB，可配置为 1–10240 KiB（包括 512 KiB）。远端自身的 32 KiB 上限不会随本平台设置改变。
发布工具还接受当前任务的 `fileId` 或允许的沙箱文件 `path`，不能借此读取任意宿主路径。
文件写入不可变任务存储后，持久化交付物只保留所属任务的文件句柄，不保存 Base64 或远端签名 URL。
文件发布与接收保留协议中的原始文件名（含中文），仅磁盘存储路径使用安全名称；下载响应通过 UTF-8 `filename*` 保留原名。历史记录中已被改写的文件名不会自动恢复。
单文件下载与存储默认最多 10 MiB，管理员可配置为 1–100 MiB；沙箱文件回传与 MCP 结果文件使用同一上限，已接收的任务文件按实际大小完整暂存进沙箱。每任务文件数默认 20 个、每任务输入合计默认 100 MiB、工作区合计默认 1 GiB，均可在「系统设置 → HTTP 调试与 A2A 文件」调整，范围见[运维设置](RUNTIME_OPERATIONS.zh-CN.md#管理员传输调试设置)。发布的输出文件不计入任务输入合计，仍占文件数和工作区容量。文件保留七天，下载仍需任务权限；新操作读取当前上限，进行中的传输保留已预留配额，降低设置不影响已完成文件的授权读取。输入超限时拒绝接纳或以具体原因结束文件接收任务，不等到截止时间才报告。
任务文件列表、读取与沙箱暂存沿用任务及每级祖先 grant 的固定 Agent 修订，不因 Agent 发布新默认修订而切换目标指纹；无附件的 Work 也会经过该授权检查。固定修订不会绕过当前成员身份、方向性委派开关或父子绑定撤销，撤销后仍拒绝读取；真实文件落盘失败仍保留显式文件阶段重试语义。

输入接收或沙箱落盘失败时，显式重试只恢复文件阶段，不追加业务消息、不重放模型或 MCP 调用。
远端已返回终态但文件接收失败时，保留观察到的终态，待文件恢复完成才结束任务并唤醒等待方；不会再次 SendMessage。

同一任务内 artifactId 不可覆盖：相同内容重试不新增事件，不同内容需使用新 ID。最多发布
十五个显式交付物，为最终结果预留一个位置；还受快照、事件记录与工作区限额约束。
发布不代表任务完成。只有尚在执行、授权有效、未取消或暂停的当轮租约才能发布。

会检查 `acceptedOutputModes`。要求 JSON 时，Agent 必须显式发布 JSON 交付物；不能把
最后一段普通文本猜成 JSON 并伪报格式满足。交付内容始终是任务数据，不是新权限。

交付物附平台生成的 `toolplane.dev/provenance`：来源任务/上下文、目标身份、内容字节数
和规范化持久化 parts 的 SHA-256（对象键排序，数组保序，算法名
`sha256-canonical-parts-json`）。本地发布的文件 Part 按实际文件大小计入字节数；摘要覆盖不可变文件句柄，而非下载 URL。
摘要不是授权或可信证明，访问仍受任务权限约束；产物 URL 不会被自动访问。

## 调度与限制

任务根链最多 16 个任务、3 条委派边；父任务最多恢复 16 次。后代共享根截止时间，最长
840 秒，补充消息不能延长。每工作区的未结束本地/远端任务总数不超过管理员配置的
平台执行上限加 16 个排队名额；排队名额不会增加实际执行并发。每个调用身份最多保留
256 个任务；Context 最多 128 个任务。输入、输出、快照和消息数量沿用原生核心限制。
工作区用户入口每分钟最多 120 次请求；受限运行时入口也有独立请求限制。

整个核心仍只有一个运行时所有者。本地沙箱任务统一遵守管理员的单 Agent 和平台并发
限额；每个会话/context 使用独立沙箱，同一会话仍串行。原有四槽池仅限制公共端点与
远端执行，不再额外限制本地 Pi SDK。等待中的
父任务释放执行名额；忙碌的根任务保持排队，嵌套子任务遇满额立即失败，避免相互等待。

这些不是金额或精确 Token 预算。聚合准入计数见[资源限额](A2A_RESOURCE_LIMITS.zh-CN.md)。
大文件/二进制输入、自动历史记忆迁移和分布式执行仍未支持。原生扩展交互与 Web 展示限制见[专门说明](A2A_INGRESS_APPROVALS.zh-CN.md)。

## 迁移与验证

应用 `20260922010000_a2a_local_collaboration` 并重新生成 Prisma Client；已有原生核心
迁移必须先应用。本迁移为已有公开 Context 回填工作区并保留发布修订、身份和任务快照，
增加本地目标约束与调度字段，不迁移、重放或删除旧聊天/协作数据。

```bash
pnpm exec prisma generate
pnpm vitest run tests/integration/a2a-local.test.ts tests/integration/a2a-native.test.ts
pnpm exec tsc --noEmit
```

当前集成测试使用隔离 PostgreSQL，运行前生成 Prisma Client 并应用迁移。数据库与替身模型测试不能替代真实 Pi 沙箱的原生工具及父子任务验收；需另行核对实际输入、结果和授权边界。此处列出验证入口，不声明已执行当前版本的端到端验收或官方 A2A TCK 认证。

本版还需应用 `20260923050000_a2a_storage_accounting`，参见[资源限额与迁移](A2A_RESOURCE_LIMITS.zh-CN.md)。

文件交付还需应用 `20261029010000_a2a_task_files`，重新生成 Prisma Client 并重启开发服务。

内部任务现在可通过[远程 Agent 注册与委派](A2A_REMOTE_AGENTS.zh-CN.md)调用经过单独批准的外部 A2A 服务。部署来源白名单、工作区注册和发起方 Agent 授权都必须显式配置；不自动开放私人资源。

### 子智能体委派的验收边界

历史迁移 `20261102040000_agent_subagent_modes_coexist` 保留于迁移链；它不表示当前仍支持 OMP 执行。
Agent `/chat` 与 Pi Work 均通过统一任务准入、Context、执行租约和 `toolplane-runtime` 入口提供平台委派。Work coordinator 只负责观察及保存本轮回复；子 Agent 使用自己的固定修订、实时授权和 Agent 专属可写卷。可选 `task` 子任务的操作边界见[工作台指南](AGENT_WORKBENCH.zh-CN.md)。

Work 保留原 Conversation 的原生会话 ID、活动消息（含已有附件与引用）、工作目录、推理设置和 slash 命令；固定资源还要与 Work 创建时的资源快照及当前授权取交集。任务身份不是新增授权：没有固定出站权限时不提供平台委派工具，撤销有向关联或出站权限仍立即收窄后续调用。子任务开始与结果进入同一 Work 子任务活动，流式父输出、用量、命令结果、原生对话与本轮唯一回复仍由原有界面展示和持久化。

明确取消 Work 时，控制面只允许取消该 Work 操作人、修订和入口绑定所属的根任务，并级联取消后代；已设置取消标记不会被当成恢复执行授权。普通观察断开不取消已接纳的任务。历史上没有执行操作人或固定修订的 Work 不推断身份，也不通过当前默认权限恢复。

任务 `COMPLETED` 只证明终态，不证明交付内容正确。验收应分别从 `/chat` 和 Work 发起委派，核对独立子执行的预定文本或文件，以及父回复确实采用该结果；同时覆盖权限收窄、取消后代、失败工具不误报整轮失败和保留会话继续执行。复用沙箱时 Conversation 与 Context 必须绑定同一授权环境，不能为修复映射而放宽模型代理权限。旧 OMP 的验收记录不是当前 Pi 执行证据。
