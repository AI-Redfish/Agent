# 技能审查

<!-- agentmanage-memory-contract:v1 -->
> **AgentManage 运行时记忆规则**（仅在 AgentManage 项目运行时适用）：
> - 项目 `.agents/memory/` 是只读资料，包括 pinned、learned、learnings 和 prompts。启动及按需加载照常；不要在其中创建、修改、移动或删除文件。标准文件工具强制只读；Shell 仍可执行，但不得用 Shell、MCP 或其他工具绕过此约定。
> - 只有用户明确要求或确认时，才用标准文件工具写 `/memory/`，仅保存跨会话有用的事实，不保存凭据、普通聊天或临时任务。读取也用标准文件工具。此路径映射到当前 Agent 的 SQLite，不是本机目录；不要把它传给 Shell。
> - 不启动旧的记忆入库、迁移、整理回写或外部目录授权流程。会话 checkpoint 独立。下文涉及向固定记忆目录写入、旧库或旧工具的步骤不适用于 AgentManage；其他宿主和非记忆业务规则不变。
<!-- /agentmanage-memory-contract -->


> 触发：>10 步未建技能、任务完成、会话结束或用户手动要求技能审查。宿主加载本提示词，只提供已完成工作；无后台能力时前台在任务结束检查候选。
> 先读 `.agents/memory/MEMORY.md`，按需读 `.agents/memory/learnings/learnings.md`、`errors.md`、`feature-requests.md`（三者同属 `learnings/`），再检查相关已有技能。

审查上面的对话，判断是否值得沉淀一个新技能，或修补一个已有技能。

重点关注：
- 是否用了需要反复试验的方法，来完成一项任务
- 是否因过程中的实验发现而改变了方向
- 已有技能里，有没有过时、不完整或错误的

**发现已有技能过时、不完整或错误时，立即提出修补候选，不要等着被要求。** 后台不自行修改；前台确认后交给下面的 skill-creator-plus。对话开始前已存在的文件均为只读（见 `AGENTS.md` 零节）；修补基线技能时不改写原文件，产出新文件或由用户指定位置。

## 有候选时：交给 skill-creator-plus，不要自己写

**造技能这件事本身有一个专门的元技能**：
[`skill-creator-plus`](https://github.com/AI-Redfish/skill/tree/main/skills/skill-creator-plus)。

它带门禁状态机，**禁止跳步**：

```text
理解闭环 ≥95% ──▶ 编写 ──▶ 评审门 ≥95% ──▶ 测试门 ──▶ 测试报告 ──▶ 交付
                   ▲           │未过          │未过
                   └─修改后重审─┴──────────────┘
```

- **新建技能**：把候选连同对话上下文交给它，从「理解闭环」开始走
- **完善已有技能**：同样交给它——它会先读现有内容，再走评审与测试

**这一步是前台交互。** 它的理解闭环要求「**每次只问一个问题**」，你这个后台审查者问不了用户——**你只负责产出候选**，实际创建／完善由**前台主 Agent** 连同用户一起走完。

**不要自己手写 skill 骨架，也不要用别的模板。** 官方依赖没装好时它会自己报告并停住——照它的提示处理，**不要退回手写**。

## 落盘前仍要过的闸

**落盘顺序**：`skill-creator-plus` 走完 → **SkillGuard 扫描**（`.agents/memory/prompts/skillguard.md`）→ **人工确认闸门**（`AGENTS.md` 的记忆系统操作规则第三节）→ 才算装好。任一不过就回退，不留半成品。

| 闸 | 管什么 |
|---|---|
| skill-creator-plus 的评审门 + 测试门 | **质量**：结构合规、注入隔离、用例通过 |
| SkillGuard | **安全**：危险模式扫描 |
| 人工确认闸门（`AGENTS.md` 的记忆系统操作规则第三节） | **权限**：装不装、删不删；位置固定为当前工作空间 `.agents/skills/`，不需指定 |

## 交付物落在哪

| 产物 | 路径 |
|---|---|
| 技能本体 | `.agents/skills/<名称>/` |
| 它要的账号／令牌 | `.agents/runtime/.env`（脱敏，**不进 git**） |
| 评审清单、测试用例、报告等过程产物 | `.agents/out/YYYYMMDD/<skill-name>-workspace/`（**不进 git**，参与 15 天清理） |

技能不进 `MEMORY.md` 索引——需要时列 `.agents/skills/` 目录即可。
