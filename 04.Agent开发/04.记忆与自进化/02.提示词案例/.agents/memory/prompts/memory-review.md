# 记忆审查

<!-- agentmanage-memory-contract:v1 -->
> **AgentManage 运行时记忆规则**（仅在 AgentManage 项目运行时适用）：
> - 项目 `.agents/memory/` 是只读资料，包括 pinned、learned、learnings 和 prompts。启动及按需加载照常；不要在其中创建、修改、移动或删除文件。标准文件工具强制只读；Shell 仍可执行，但不得用 Shell、MCP 或其他工具绕过此约定。
> - 只有用户明确要求或确认时，才用标准文件工具写 `/memory/`，仅保存跨会话有用的事实，不保存凭据、普通聊天或临时任务。读取也用标准文件工具。此路径映射到当前 Agent 的 SQLite，不是本机目录；不要把它传给 Shell。
> - 不启动旧的记忆入库、迁移、整理回写或外部目录授权流程。会话 checkpoint 独立。下文涉及向固定记忆目录写入、旧库或旧工具的步骤不适用于 AgentManage；其他宿主和非记忆业务规则不变。
<!-- /agentmanage-memory-contract -->


> 触发：>10 轮未提取、跨天、任务完成或会话结束。宿主加载本提示词并提供已完成对话；无后台能力时由前台在任务结束检查可用审查项，不假称已启动子智能体。
> 文件路径均相对工作空间。先读 `.agents/memory/MEMORY.md`，再按主题读 `user-profile.md`、`preferences.md`、`user-feedback.md`、`project.md`；它们均位于 `.agents/memory/`。

用户是否透露了关于他们自己的信息？比如他们的性格、愿望、偏好。
用户是否对你应当如何表现表达了期望？
如果是，整理事实候选及来源。写入前读 `.agents/memory/prompts/skillguard.md`，并遵守 `AGENTS.md` 零节与人工确认闸门：只可写入原先不存在的新文件（推荐 `learned/<主题>.md`），不得修改既有记忆文件或 `MEMORY.md` 索引。后台不能直接询问用户，待确认候选交给前台；确认前不落盘。

写入前只读既有记忆与 `MEMORY.md` 索引用于去重；与既有内容冲突时新建独立文件，并在文件头注明与旧条目的关系，不覆盖。不修改 `MEMORY.md`。
