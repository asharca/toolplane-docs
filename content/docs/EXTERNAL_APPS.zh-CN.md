# 外部应用与网页悬浮助手（External Apps）

> 适用范围：ToolPlane 开发分支（对应 External Apps 服务端接口与零后端网页悬浮助手实现）。文档随开发分支演进，不代表线上稳定版承诺；接入前请以目标运行实例的 `/docs-api` 和 `/api/v1/openapi.json` 为准。

External Apps 用于把工作区中**一个**已配置的助手（Assistant）或 Pi 智能体（Agent）接入到外部业务系统或网站。同一个 External App 支持两种接入方式，可按需单独启用或同时使用：

| 接入方式 | 适合场景 | 接入方需要做的事 | 认证与隔离 |
| --- | --- | --- | --- |
| **服务端 API（OpenAI 兼容）** | 自研 Web/App、SaaS、客服后台等有自有账号体系的系统 | 业务后端使用官方 OpenAI SDK 或 HTTP 调用 `/api/openai/v1/*` | 服务端密钥 `tp_app_...` + 必填 `X-ToolPlane-End-User`；拒绝带浏览器 `Origin` 的请求 |
| **网页悬浮助手（零后端 Widget）** | 官网、文档站、帮助中心等公开页面 | 在网页中插入一行 `<script src=".../embed/widget.js" data-app="tpw_..." async></script>` | 域名白名单（`CSP frame-ancestors`）+ HMAC 签名匿名访客令牌 `tpv1.*`；不读取控制台 Cookie |

```mermaid
flowchart LR
  subgraph S["服务端接入（有自有登录态）"]
    Biz["业务后端"] -->|"Bearer tp_app_... + X-ToolPlane-End-User"| OpenAI["/api/openai/v1/*<br/>responses · conversations · files · models"]
  end
  subgraph W["公开网页悬浮助手（零后端）"]
    Host["第三方网页<br/>widget.js (Shadow DOM)"] -->|"iframe (CSP frame-ancestors)"| Page["/embed/apps/&lt;publicId&gt;"]
    Page -->|"同源 Bearer tpv1.*"| Embed["/api/embed/apps/&lt;publicId&gt;/*<br/>session · responses · items · cancel"]
  end
  OpenAI --> Target["Assistant 或 Pi Agent<br/>（隔离会话与独立配额）"]
  Embed --> Target
```

旧版公开 Agent Endpoint 执行接口已退役，见 [Agent 公共 API（已退役）](./AGENT_PUBLIC_API.zh-CN.md)。

---

## 一、服务端接入（OpenAI 兼容 API）

适合业务后端代为管理终端用户身份、代理或编排对话与文件的场景。

### 1. 创建应用与服务端密钥

1. 在控制台进入 **工作区 → 外部应用（`/app/<workspace>/external-apps`）**。
2. 新建应用，选择回答目标：一个 **Assistant** 或一个 **Pi Agent**（创建后目标类型固定）。选择目标时会直接列出其绑定的 MCP 连接与默认身份策略，可在创建阶段一次性确认哪些连接开启 **共用工作区账号（`shared`）** 以及是否启用 **缺少用户令牌时拒绝请求（`requireUserMcpTokens`）**。
3. 在应用详情页的 **密钥（Keys）** 区域创建密钥：
   - 密钥前缀为 `tp_app_`，仅在创建时显示一次，数据库仅保存 SHA-256 哈希。
   - 每个应用最多保留 **10 个**活跃密钥，可按调用方分别命名并单独撤销。
4. 记录接口地址 `https://<ToolPlane域名>/api/openai/v1`。

### 2. 认证与终端用户隔离

- **仅限服务端调用**：携带 `Authorization: Bearer tp_app_...`。任何携带浏览器 `Origin` 头的请求都会被直接拒绝（HTTP `401`），不要把 `tp_app_` 密钥嵌入前端 JS 或客户端安装包。
- **必填用户标识**：除 `GET /models` 外，所有接口都必须在服务端注入 `X-ToolPlane-End-User` 请求头（最长 200 字符），填入业务系统当前的稳定用户 ID，不要直接使用浏览器传来的未校验值。
- **严格数据隔离**：ToolPlane 会用 `AUTH_SECRET` 对 `(appId, endUser)` 做 HMAC-SHA256 哈希作为 `subjectHash`，不会落盘原始用户 ID，也不会跨应用关联。会话、响应与文件全部按 `(appId, subjectHash)` 隔离，且**不会**出现在控制台普通会话、搜索、导出或文件列表中。

### 3. 支持的接口（`/api/openai/v1`）

| 路径 | 方法 | 说明 |
| --- | --- | --- |
| `/responses` | `POST` | 发起对话，支持 `stream`（SSE 流式）、`background`（后台运行，客户端断开不取消）、`Idempotency-Key` 幂等键、`conversation` 或 `previous_response_id` 续聊 |
| `/responses/{response_id}` | `GET` | 查询或断线重连响应；传 `stream=true` 和 `starting_after` 可续读事件 |
| `/responses/{response_id}/cancel` | `POST` | 请求停止正在执行的响应 |
| `/conversations` | `POST` | 创建多轮会话（支持最多 16 项短键值 `metadata`） |
| `/conversations/{conversation_id}` | `GET` / `POST` / `DELETE` | 读取、更新 `metadata` 或删除会话（级联清理其响应与关联文件） |
| `/conversations/{conversation_id}/items` | `GET` | 分页列出消息（支持 `limit`、`order`、`after`） |
| `/files` | `GET` / `POST` | 列出或上传文件（`multipart/form-data`，`purpose` 为 `user_data`、`assistants` 或 `vision`，上限 50 MiB 或管理员配置的更小上限） |
| `/files/{file_id}` | `GET` / `DELETE` | 读取元数据或删除已上传文件（已被会话引用的副本不受影响） |
| `/files/{file_id}/content` | `GET` | 下载上传的文件或 Agent 交付的产物文件 |
| `/models` | `GET` | 固定返回 `default`（由密钥决定回答目标） |

注意事项：

- `POST /api/openai/v1/chat/completions` 已退役并返回 HTTP `410`。
- 提示词、工具和采样参数由绑定的 Assistant 或 Agent 自身决定；请求中传入 `instructions`、`temperature` 等不受支持的参数会返回 `unsupported_parameter`。
- 响应中的工具调用以 `mcp_call` 条目呈现，不包含工具入参和出参原文；Agent 生成的文件以 `file_path` 注解返回，需再通过 Files API 下载。
- 输入中最多携带 5 个文件（`file_id` 或内联 base64），服务端不会抓取外部 URL。

### 4. 官方 OpenAI SDK 示例

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.TOOLPLANE_EXTERNAL_APP_KEY, // tp_app_...
  baseURL: "https://toolplane.example.com/api/openai/v1",
  defaultHeaders: {
    // 必须由业务后端从自身登录态写入，绝不要透传未经校验的前端输入
    "X-ToolPlane-End-User": currentUser.id,
  },
});

const stream = await client.responses.create({
  model: "default",
  input: "帮我总结本周工单趋势",
  stream: true,
});

for await (const event of stream) {
  if (event.type === "response.output_text.delta") {
    process.stdout.write(event.delta);
  }
}
```

当目标绑定了需要用户认证的远程 MCP 时，推荐直接用远程 MCP 地址（`server_url`）匹配并注入当前用户令牌，无需硬编码控制台内部连接 ID：

```ts
const response = await client.responses.create({
  model: "default",
  input: "帮我查询当前用户的待办工单",
  tools: [
    {
      type: "mcp",
      server_label: "crm",
      server_url: "https://crm.example.com/mcp",
      authorization: currentUserMcpToken,
    },
  ],
});
```

### 5. MCP 账号身份策略

在创建弹窗及应用详情页的 **MCP 账号** 列表中，每条绑定在目标上的 MCP 连接遵循以下身份规则：

| 身份类型 | 行为 |
| --- | --- |
| `anonymous`（无需账号） | 免认证的远程 MCP，直接调用 |
| `user`（默认，需用户令牌） | 带认证的远程 MCP 默认**不会**回退使用工作区凭据。通过 `tools` 数组传入 `type: "mcp"`、`authorization` 或 `headers` 时，支持按 **`server_label`（部署 ID）** 匹配，或按唯一规范化后的 **`server_url`** 匹配（此时可省略 `server_label` 或传入任意显示标签）。若两者同时传入且 `server_label` 命中部署 ID，`server_url` 仍须与该连接地址一致；若多个绑定连接共享同一 URL，返回 `mcp_server_ambiguous` 并列出冲突连接。凭据仅在当前回合驻留内存，不落盘、不写日志 |
| `shared`（共用工作区账号） | 在创建时或详情页显式开启共用开关后（写入 `sharedMcpIds`），所有终端用户共用该连接在工作区的账号 |
| `refused`（不可用） | 非远程 MCP 或未开启共用的工作区凭据连接，默认失败关闭并排除在本轮可用工具之外 |

**缺少用户令牌时的行为（`requireUserMcpTokens`）**：

- **默认关闭（按需跳过）**：本轮未提供凭据的 `user` MCP 和未共用的 `refused` MCP 仅在本轮从可用工具列表中排除（不预热、不暴露给模型），普通对话及其他免认证、已共用或已传入凭据的 MCP 仍可正常工作，且绝不会回退到工作区凭据。
- **开启后（严格校验）**：在发起回合前校验所有 `user` 策略连接，只要缺少任一令牌即返回 `400 mcp_token_required`。

### 6. 配额与授权成员接管

- 每个应用可独立配置 **每分钟请求数（`rpmLimit`）**、**每日消息数（`dailyTurnLimit`）** 与 **同时运行数（`maxConcurrent`）**。
- 应用按创建（或最近接管保存）该应用的成员权限运行。若原成员失去工作区访问权限，应用会立即停止接收请求并返回 `app_disabled`；其他有权限的成员在详情页保存设置即可接管授权。

---

## 二、公开网页悬浮助手（零后端 `<script>` 嵌入 Widget）

适合官网、文档站、帮助中心等只需要嵌入一行 JS、不希望接入方自建代理或登录态接口的场景。

### 1. 工作原理

- ToolPlane 提供静态、零依赖的加载脚本 `GET /embed/widget.js`，使用 **Shadow DOM** 在宿主页面渲染悬浮球或内联容器，避免 CSS 相互污染。
- 聊天界面运行在 ToolPlane 同源托管的独立页面 `/embed/apps/<publicId>`（`iframe`），默认在**首次点击悬浮球时懒加载**（内联模式或设置 `data-open="true"` 时立即加载）。
- 聊天请求只走同源接口 `/api/embed/apps/<publicId>/*`，不依赖第三方 Cookie，不受 Safari ITP 阻止跨站 Cookie 的影响。

### 2. 控制台配置步骤

进入 **外部应用 → 对应应用 → 网页悬浮助手**：

1. **开启开关**（默认关闭；无需先创建 `tp_app_` 服务端密钥）。
2. **填写允许嵌入的域名（必填）**：
   - 每行一个完整源地址（如 `https://example.com` 或 `https://docs.example.com`），最多 **20 条**。
   - 只接受 `http://` 或 `https://` 协议，**禁止**通配符 `*`、账号密码、路径、查询参数或片段。
   - ToolPlane 会为 `/embed/apps/<publicId>` 动态下发 `Content-Security-Policy: frame-ancestors 'self' <允许的源列表>`，并省略 `X-Frame-Options`；非白名单站点会被浏览器直接拦截。
3. **外观与引导**（均可选）：
   - 显示标题（最多 60 字符，默认使用应用名称）
   - 欢迎语（最多 400 字符）
   - 输入框提示语（最多 120 字符）
   - 快捷提问（每行一条，最多 4 条，每条最多 120 字符）
   - 悬浮位置（`bottom-right` / `bottom-left`）
   - 主题（`auto` 跟随系统 / `light` / `dark`）
   - 主色调（`#RRGGBB` 6 位十六进制颜色）
4. **访客限流与并发上限**：
   - 单访客每分钟请求数（`visitorRpm`，1–120，默认 `10`）
   - 单访客每日消息数（`visitorDaily`，1–5000，默认 `50`）
   - 组件同时运行数（`maxConcurrent`，Assistant 为 1–20，默认 `2`）
5. **Pi Agent 专项护栏**：
   - 为 **Pi Agent** 启用公开网页组件时，必须显式勾选风险确认（`confirmPublicAgent`），且组件同时运行数**硬上限为 2**，避免匿名流量耗尽宿主机沙箱资源。
   - 关闭开关后重新启用时，需要重新勾选确认。
6. 点击 **保存组件设置**，即可复制生成的 `<script>` 代码或点击 **预览** 在新窗口测试内联页面。

### 3. 嵌入代码与参数

#### 悬浮球模式（默认）

控制台复制出的脚本会自动带上非默认的 `data-position`、`data-theme` 和 `data-accent`：

```html
<script
  src="https://toolplane.example.com/embed/widget.js"
  data-app="tpw_xxxxxxxxxxxxxxxxxxxxxxxx"
  async
></script>
```

#### 内联容器模式

指定 `data-container` 选择器后，聊天窗口会直接挂载到目标容器内，不显示右下角悬浮球：

```html
<div id="ai-chat" style="height: 600px;"></div>
<script
  src="https://toolplane.example.com/embed/widget.js"
  data-app="tpw_xxxxxxxxxxxxxxxxxxxxxxxx"
  data-container="#ai-chat"
  async
></script>
```

#### 支持的 `data-*` 属性

| 属性 | 可选值 / 说明 |
| --- | --- |
| `data-app` | 必填，公开组件 ID（`tpw_` + 24 位 Base64URL 字符） |
| `data-position` | `bottom-right`（默认）或 `bottom-left` |
| `data-theme` | `auto`（默认，跟随访客系统配色）、`light` 或 `dark` |
| `data-accent` | `#RRGGBB` 6 位十六进制主色（留空使用默认配色） |
| `data-container` | CSS 选择器；传入后切换为内联挂载模式（无效选择器会静默跳过） |
| `data-label` | 悬浮按钮与面板的无障碍标签（默认 `Open chat`；iframe 就绪后会被显示标题覆盖） |
| `data-open` | 设为 `true` 时，悬浮模式页面加载后自动展开面板 |

#### 页面脚本控制 API

`widget.js` 加载后会在 `window.ToolPlaneWidget` 暴露控制方法，方便绑定自有按钮或 SPA 路由切换时清理：

- `window.ToolPlaneWidget.open()`：展开面板（首次调用时懒加载 iframe）
- `window.ToolPlaneWidget.close()`：收起面板（内联模式下无操作）
- `window.ToolPlaneWidget.toggle()`：切换展开/收起状态
- `window.ToolPlaneWidget.destroy()`：移除挂载节点与 `message` 监听

`widget.js` 与 `iframe` 之间的 `postMessage` 会严格校验 `event.origin` 与 `event.source === iframe.contentWindow`。

### 4. 安全与防刷边界

- **匿名会话令牌（`tpv1.*`）**：访客首次打开时，iframe 向同源 `POST /api/embed/apps/<publicId>/session` 申请由 `AUTH_SECRET` HMAC 签名的 24 小时令牌，缓存在 iframe 自身 `localStorage`（隐私模式不可用时自动退化为内存）。过期前续签会复用原 `visitorId`，避免通过刷新令牌重置每日配额。
- **不混用控制台身份**：`/api/embed/apps/<publicId>/*` **绝不**读取控制台 `mcp_session` 登录 Cookie，也不接受服务端 `tp_app_` 密钥。
- **不缓存与防索引**：`/embed/apps/<publicId>` 返回 `Cache-Control: private, no-store` 与 `X-Robots-Tag: noindex, nofollow`。
- **能力收敛**：
  - 匿名请求默认禁用文件上传，禁止传入 `tools` 自定义凭据。
  - 强制前台流式（`background: false`），访客断开连接即停止该回合。
  - 单条消息输入上限为 8000 字符。
  - 仅可使用 `anonymous` 或在控制台显式加入 `sharedMcpIds` 的远程 MCP；默认情况下，未共享的 `user` / `refused` 连接会在匿名访客会话中被跳过。若开启了严格校验（`requireUserMcpTokens`）且仍存在未共享的 `user` 连接，访客请求会被拒绝并返回 `mcp_token_required`。
- **三层原子限流**：
  - 每日轮次与每分钟请求均按 **单访客 →（可选）IP → 应用总桶** 顺序在单个数据库事务内原子扣减。某个访客触达自身上限时事务回滚，**不会**消耗应用总配额。
  - 同时校验组件并发上限（`widgetMaxConcurrent`）与应用总并发上限（`maxConcurrent`）。
  - 按 IP 的限流（如单 IP 每分钟签发 20 次会话、每应用每天最多创建 60 个新访客会话、以及 `max(visitorRpm × 3, 30)` 的 IP 分钟请求桶）仅在可信反向代理后设置 `AGENT_API_TRUST_PROXY_HEADERS=true` 时生效。
- **一键熔断与独立隔离**：
  - 停用网页组件开关或点击 **重置公开 ID** 会立即让旧嵌入代码与访客令牌失效，并只中断正在运行的组件会话，**不影响**同应用的服务端 `tp_app_` API 流量。
  - 若目标的 `actorId` 失去工作区权限，或停用整个 External App，服务端与组件会同时立即停止。

---

## 三、常见错误码与排查

| 错误码 | HTTP | 常见原因与处理 |
| --- | --- | --- |
| `invalid_api_key` | `401` | 密钥无效/已撤销、在浏览器端带 `Origin` 调用了服务端 API，或 `tpv1.*` 访客令牌已篡改/过期 |
| `origin_not_allowed` | `403` | 对 `/api/embed/apps/<publicId>/*` 发起了跨源请求（该接口仅允许 iframe 同源调用） |
| `app_disabled` | `403` | 应用已停用，或原授权成员已失去工作区访问权限（需在控制台重新保存以接管） |
| `widget_not_found` | `404` | 组件未启用、公开 ID 已重置、允许嵌入的域名列表为空，或授权成员权限失效 |
| `mcp_server_not_found` | `400` | `tools` 中的条目未能匹配该应用已绑定的 MCP 连接（既未命中部署 ID，也未命中规范化后的远程 `server_url`，或同时传入时两者不一致） |
| `mcp_server_ambiguous` | `400` | 传入的 `server_url` 命中了多个已绑定的远程 MCP 连接；请改用或补充控制台显示的部署 ID（`server_label`）消除歧义 |
| `mcp_token_required` | `400` | 已开启严格令牌校验（`requireUserMcpTokens`），且存在未开启共用也未传入令牌的 `user` MCP（服务端需在 `tools` 传入用户令牌；匿名网页组件无法使用，请关闭严格校验、移除该连接或显式开启共用） |
| `unsupported_parameter` | `400` | 请求包含由 Assistant/Agent 托管的参数（如 `instructions`、`temperature`）或组件端传入了多余字段（如 `tools`） |
| `rate_limited` | `429` | 触发访客、IP 或应用级的 RPM / 每日配额限制（按响应头 `Retry-After` 退避） |
| `concurrency_limited` | `429` | 活跃回合数已达组件并发上限（Pi Agent 固定不超过 2）或应用总并发上限 |
| `conversation_busy` | `409` | 同一会话仍有未结束的回复，等待完成或先调用取消接口 |
| `target_unavailable` | `409` | 绑定的 Assistant 或 Pi Agent 尚未配置好模型、未发布修订或当前不可用 |

### 相关文档

- 历史公开接口说明：[Agent 公共 API（已退役）](./AGENT_PUBLIC_API.zh-CN.md)
- 日志、审计与诊断：[日志与审计](./OBSERVABILITY.zh-CN.md)
- 单所有者与反向代理运维：[升级与恢复](./RUNTIME_OPERATIONS.zh-CN.md)
- 在线 OpenAPI Schema：运行中实例的 `/docs-api` 与 `/api/v1/openapi.json`
