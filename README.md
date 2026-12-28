# 自定义新会话

面向模型的 DSH Host 工具插件，包名为 `@xie/new-session`，bundle/ID 为 `dsh-plugin-new-session`；不添加 Web UI。兼容 DSH 0.3.0 及以上（0.3.0 下未提供权限档位服务时自动降级，仅模型与工作目录参数可用）。

## 工具

- `new_session_models`：列出模型 provider、模型及支持的思考强度（`reasoning.efforts` / `defaultEffort`）、当前默认模型；在支持权限档位的 DSH 版本还返回 `permissions` 目录。
- `new_session_create`：参数
  - `cwd`（必填，绝对路径）；
  - `provider` + `model`（可选，须同时提供，省略则用当前默认模型）；
  - `reasoningEffort`（可选，按模型能力校验，省略时用模型默认强度）；
  - `permissionPreset`（可选，按当前权限档位目录校验；仅在 DSH 提供 `permissionPresets` 服务时可用）。

创建流程：已存在目录登记为工作区并加入会话 → `sessionController.create` 创建会话 → `agent.model.select` 仅设置本会话模型（不改全局默认）→ 如指定档位则 `permissionPresets.setPreset` 仅写入本会话权限事件。返回 `{ sessionId, cwd, model, defaultModelUnchanged, permissionPreset?, workspaceId?, workspaceNote? }`。

## 权限档位

DSH 0.4.0-rc.1 当前目录为 `read-only`、`workspace-write`、`danger-full-access`（默认 `workspace-write`）以及 `auto`。请以 `new_session_models` 返回的 `permissions.options` 为准。

## 兼容性

`engines.dsh: >=0.3.0`。0.3.0 与 0.4.0 均使用 `ctx.tools`、`ctx.sessionController`、`ctx.workspaceController`、`ctx.llm`、`ctx.agentDefaultModel`；`modelController.catalog()` 与 `permissionPresets` 仅在运行时存在时启用，否则自动回退到 `ctx.llm.listProviders/listModels` 并拒绝 `permissionPreset` 参数。
