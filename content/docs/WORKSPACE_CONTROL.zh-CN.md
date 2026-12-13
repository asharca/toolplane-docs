# 工作区控制（Workspace Control）

> 适用范围：ToolPlane 开发版本（对应主仓库 commit `9a1ff6d3af`）。

ToolPlane 提供统一的工作区控制面，支持以编程或 AI 方式管理工作区内的全部资源（Agent 创建/配置/修订发布与回滚、Model Providers、MCP Deployments、Plugins、Skills、Sandboxes、Knowledge Bases、Chat Assistants、触发器、消息渠道与运行日志）。

控制面提供两类入口，共享同一套动作注册表（[`registry.ts`](../src/lib/control/registry.ts)）、Zod 参数校验、工作区权限检查与审计日志：

1. **ToolPlane 内部 Agent 原生能力**：通过默认关闭的可选内置工具 `workspace_control` 在宿主控制面执行，**不向沙箱注入用户级 API Token**。
2. **外部工具与接口**：通过 REST API（`/api/v1/workspaces/<slug>/control` 及各资源端点）与 `@toolplane/cli`（`tp` CLI / `tp mcp-server`）调用。

关于仅创建草稿的轻量协议入口，另见 [Agent Control MCP](./AGENT_CONTROL_MCP.zh-CN.md)。

---

## 一、TP 内部 Agent 使用（`workspace_control`）

运行在 ToolPlane gVisor 沙箱中的 Pi SDK Agent 不能持有个人 API Token，也不能直连数据库。需要让某个 Agent 管理当前工作区（例如创建、配置并直接发布其他 Agent 或维护 MCP/技能/知识库）时，使用受控内置工具 `workspace_control`。

### 1. 开启方式

1. 进入目标 Agent 的 **设置（Settings） → 内置功能（Features）**。
2. 打开 **工作区控制（Workspace control）** 开关（默认关闭）。
3. **发布新的 Revision** 使配置生效。

也可以通过外部 CLI 为目标 Agent 开启并立即发布：

```bash
pnpm tp agents tools-set <agentId> --tools workspace_control --publish
```

### 2. 工具调用方式

开启并发布后，Agent 在对话中可直接调用内置工具 `workspace_control`（定义见 [`tool-schema.ts`](../src/lib/control/tool-schema.ts)，执行入口见 [`runtime-tool.ts`](../src/lib/control/runtime-tool.ts)）：

- **自省可用动作与输入 Schema**（`mode: "catalog"`，可按 `domain` 过滤）：

```json
{
  "mode": "catalog",
  "domain": "agents"
}
```

- **执行动作**（`mode: "execute"`，例如创建并直接发布新 Agent）：

```json
{
  "mode": "execute",
  "action": "agents.create",
  "input": {
    "name": "Code Reviewer",
    "providerId": "<providerId>",
    "model": "<modelId>",
    "systemPrompt": "Review PR diffs for correctness and security.",
    "publish": true
  }
}
```

推荐内部 Agent 按以下顺序操作：

1. 先调用 `mode: "execute", action: "workspace.resources"` 获取当前工作区有效的 Provider、MCP、Skill、Toolkit、外挂沙箱、Knowledge Base 与 Pi Package ID。
2. 需要确认参数结构时，调用 `mode: "catalog"` 并指定 `domain`。
3. 执行创建或修改动作；设置 `publish: true` 可在同一次操作中发布新 Revision 使其立即可用，也可分步调用 `agents.revisions.preview` 与 `agents.revisions.publish`。

### 3. 安全边界与限制

- **零 Token 进沙箱**：`workspace_control` 在宿主控制面进程内执行，通过活跃任务租约（`assertLocalRuntimeToken`）鉴权，Agent 容器内没有任何用户级 ToolPlane Token 或数据库凭据。
- **实时吊销**：每次调用同时检查 Agent 的实时配置（`live.optionalBuiltinTools`）与当前会话固定的 Revision（`revision.config.optionalBuiltinTools`）。在控制台关闭开关后立即失效，无需等待会话结束。
- **工作区与防自毁隔离**：
  - 作用域锁定在当前 Agent 所属工作区，无法跨工作区读写或列出其他工作区。
  - 禁止内部 Agent 删除自身（调用 `agents.delete` 删除自己时返回 `403`）。
  - 禁止内部 Agent 重命名工作区或操作成员与邀请（`workspace.members.*`、`workspace.invitations.*` 仅对外部调用方开放）。
- **防泄密**：所有读接口不返回 Provider API Key、MCP 加密环境变量或渠道凭据；`workspace_control` 的入参不会写入 A2A 事件日志。

---

## 二、外部使用（CLI / stdio MCP / REST API）

### 1. 认证要求

所有外部控制面接口仅接受**账号级鉴权**（个人 API Token `Authorization: Bearer <token>` 或同源 Session Cookie），拒绝 Toolkit 安装 Token。个人 API Token 在账户设置中创建。

### 2. `tp` CLI 与 stdio MCP Server

`@toolplane/cli`（[`packages/cli/README.md`](../packages/cli/README.md)）提供命令行与 stdio MCP 两种模式：

```bash
# 登录并保存本地配置（~/.config/toolplane/config.json，权限 0600）
pnpm tp login \
  --url https://toolplane.example \
  --token <personal-api-token> \
  --workspace <workspace-slug>

# 查看动作目录、资源 ID、创建并发布 Agent
pnpm tp catalog
pnpm tp workspace resources
pnpm tp agents create --name "Ops Assistant" --provider "<providerId>" --model "<modelId>" --publish

# 万能调用任意控制面动作
pnpm tp call agents.revisions.publish --input '{"agentId":"<agentId>"}'
```

在 Claude Code、Cursor、OMP 等支持 stdio MCP 的客户端中可直接挂载 `tp mcp-server`：

```json
{
  "mcpServers": {
    "toolplane": {
      "command": "node",
      "args": ["packages/cli/bin/tp.mjs", "mcp-server"],
      "env": {
        "TOOLPLANE_URL": "https://toolplane.example",
        "TOOLPLANE_TOKEN": "<personal-api-token>",
        "TOOLPLANE_WORKSPACE": "<workspace-slug>"
      }
    }
  }
}
```

### 3. REST API 端点

- 工作区列表：`GET /api/v1/workspaces`
- 统一动作目录与执行：
  - `GET /api/v1/workspaces/<slug>/control[?domain=<domain>]`
  - `POST /api/v1/workspaces/<slug>/control`（`{ "action": "...", "input": { ... } }`）
- 标准资源端点：
  - `GET / POST /api/v1/workspaces/<slug>/agents`
  - `GET / PATCH / DELETE /api/v1/workspaces/<slug>/agents/<agentId>`
  - `POST /api/v1/workspaces/<slug>/agents/<agentId>/clone`
  - `POST /api/v1/workspaces/<slug>/agents/<agentId>/revisions/{preview,publish,rollback}`
  - `GET / POST /api/v1/workspaces/<slug>/providers`、`GET / PATCH / DELETE .../providers/<providerId>`
  - `GET / POST /api/v1/workspaces/<slug>/mcp`、`GET / PATCH / DELETE .../mcp/<deploymentId>`、`POST .../mcp/<deploymentId]/lifecycle`
  - `GET / POST /api/v1/workspaces/<slug>/skills`、`GET / PATCH / DELETE .../skills/<installId>`
  - `GET /api/v1/workspaces/<slug>/sandboxes`、`GET / PATCH / DELETE .../sandboxes/<sandboxId>`

---

## 三、能力域与权限速查

| 域 (`domain`) | 代表动作 | 所需权限 (`capability`) | 内部 Agent 可用 |
| --- | --- | --- | --- |
| `workspace` | `workspace.get`, `workspace.resources`, `workspace.update` | `read` / `resources` | 是（禁止重命名与成员管理） |
| `workspace`（成员） | `workspace.members.*`, `workspace.invitations.revoke` | `read` / `resources`（Owner） | 否 |
| `agents` | `agents.list/get/create/update/clone/delete`, `agents.revisions.{list,preview,publish,rollback}`, `instructions`, `optional_builtin_tools`, `stream_rules`, `subagents`, `computer`, `desktop`, `budget`, `memories`, `triggers`, `channels`, `chat.send` | `read` / `agents` | 是（禁止自删） |
| `providers` | `providers.list/get/create/update/delete`, `providers.models.{set,add,update,delete}` | `read` / `resources` | 是 |
| `mcp` | `mcp.list/get/inspect_tools/create/rename/lifecycle/set_env/set_tool_exposure/set_sandbox_placement/call_tool/delete` | `read` / `resources` | 是 |
| `plugins` | `plugins.sources.*`, `plugins.catalog.list`, `plugins.installs.{list,install,update,set_env,remove}` | `read` / `plugins` | 是 |
| `skills` | `skills.list/get/create/update/import_github/delete` | `read` / `resources` | 是 |
| `sandboxes` | `sandboxes.list/get/rename/lifecycle/delete` | `read` / `resources` | 是 |
| `knowledge` | `knowledge.list/get/create/update/delete`, `knowledge.documents.{add_text,delete}`, `knowledge.agents.set`, `knowledge.search` | `read` / `resources` | 是 |
| `assistants` | `assistants.list/create/update/delete` | `read` / `agents` | 是 |
| `logs` | `logs.agent_runs`, `logs.mcp_calls` | `read` | 是 |
