# AgentManage 长期记忆规则

适用范围：由 AgentManage 创建或部署，且提供 `remember_long_term_memory` 和 `search_long_term_memory` 的项目。来源：AgentManage 自定义 Agent 的记忆契约。其他宿主不使用本规则代替自己的记忆机制。

- SQLite：只有用户明确要求记住或确认保存，且内容对之后的会话有用，才调用 `remember_long_term_memory`。只记必要事实，例如已确认的长期偏好、稳定约束或复用决策。不保存普通聊天、临时任务、凭据或 Markdown 正文。不要把询问、推测或沉默当成同意。
- Markdown：`preferences.md`、`user-feedback.md` 和指定项目规则在会话上下文中加载。不自动复制到 SQLite。按项目规则维护文件。
- 召回：需要已保存的事实时按命名空间调用 `search_long_term_memory`。不要把恢复旧线程的 checkpoint 当作长期记忆，也不要假定此工具能搜索聊天全文。
