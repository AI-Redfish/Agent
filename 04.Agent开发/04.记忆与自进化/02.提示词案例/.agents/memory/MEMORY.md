# 记忆索引

<!-- agentmanage-memory-contract:v1 -->
> **AgentManage 运行时记忆规则**（仅在 AgentManage 项目运行时适用）：
> - 项目 `.agents/memory/` 是只读资料，包括 pinned、learned、learnings 和 prompts。启动及按需加载照常；不要在其中创建、修改、移动或删除文件。标准文件工具强制只读；Shell 仍可执行，但不得用 Shell、MCP 或其他工具绕过此约定。
> - 只有用户明确要求或确认时，才用标准文件工具写 `/memory/`，仅保存跨会话有用的事实，不保存凭据、普通聊天或临时任务。读取也用标准文件工具。此路径映射到当前 Agent 的 SQLite，不是本机目录；不要把它传给 Shell。
> - 不启动旧的记忆入库、迁移、整理回写或外部目录授权流程。会话 checkpoint 独立。下文涉及向固定记忆目录写入、旧库或旧工具的步骤不适用于 AgentManage；其他宿主和非记忆业务规则不变。
<!-- /agentmanage-memory-contract -->


> 热记忆，每次对话注入。只放索引，不放正文。本文件是只读模板：对话中不得修改（见 `AGENTS.md` 零节）。

## 控制入口

会话开始、切换工作空间或重建上下文后，读取沉淀路径约定：所有输出与沉淀默认写入当前工作空间 `.agents/` 下对应位置，无需用户确认，不因 Git 仓库或 worktree 改变位置。各类型默认目录见 `project.md` 的「沉淀输出目录约定」。

仅当用户主动指定其他目录时，目录约定记录在 `.agents/memory-locations.md`；该文件存在时只读加载，按其中列明的例外目录输出。不得扫描未指定、未确认的外部目录。本文件及引导清单只读，不回写、不改状态。

`prompts/` 按 `AGENTS.md` 触发，不当作温记忆。`archive/` 仅用户要求恢复／审计时读。

## 温记忆目录

路径相对 `.agents/memory/`，每项给出读取场景。已读且未变更的正文可在当前上下文内复用。

**稳定型**
- `preferences.md` — 场景偏好／Markdown 规范；写文档、查资料或命中偏好场景前读。
- `user-profile.md` — 身份、背景、习惯；个性化建议或涉及用户背景前读。
- `user-feedback.md` — 用户纠正与期望；每个任务开始、用户纠正行为时读。
- `references.md` — 外部资料摘要与出处；调研、技术选型、复用资料前读。

**演进型**
- `project.md` — 项目约定、环境、输出目录；项目任务开始及选择命令／沉淀目录前读。
- `learnings/learnings.md` — 有效做法；选择实现方法、重复操作、技能候选评估前读。
- `learnings/errors.md` — 坑、原因、正确做法；排错、重试、易错操作前读。
- `learnings/feature-requests.md` — 能力缺口；需求规划、能力缺口评估、技能检索前读。

既有文件只读；新增记忆写入原先不存在的新文件（推荐 `learned/<主题>.md`），文件头自注「内容 + 何时读」，不修改本索引；控制文件和归档不补为温记忆索引。

## 冷记忆检索入口

冷记忆默认启用：历史全文与摘要保存在当前工作空间 `.agents/memory/history/memory.db`（由 `.gitignore` 忽略，不参与 15 天清理；库按 `.agents/docs/cold-memory-schema.sql` 初始化）。宿主或接口不可用时说明限制，不询问用户、不降级。

- `search_summary(关键词)` — 先搜摘要
- `search_history(关键词)` — 摘要不够再搜原始历史
- `get_summary(daily, YYYY-MM-DD)` — 取某天快照

**什么时候搜**：用户提到「之前」「上次」「以前定过」，或当前判断需要历史依据时。

检索自动写 `search_log`，轻整理据此判断同主题命中 ≥3 次后的晋级。

## 技能在哪

技能不进索引。需要时列 `.agents/skills/`；来源和适用场景见各技能的 `SKILL.md`。

## Skill 获取协议

**触发**（满足任一）：同类步骤重复 ≥ 3 次；现有技能覆盖不到且预判会复用；用户明确要求。
**不触发**：一次性任务；内置工具能直接做完的。

**来源**（按优先级）：
1. `npx skills add https://github.com/vercel-labs/skills --skill find-skills`
2. https://github.com/AI-Redfish/skill
3. https://github.com/heilcheng/awesome-agent-skills/blob/main/README.zh-CN.md
4. https://skills.sh/ ／ https://skillsmp.com/ ／ https://agentskill.sh/
5. https://smithery.ai/skills
6. Claw Hub

**流程**：检索 → 读 `SKILL.md` → 过 `.agents/memory/prompts/skillguard.md` 扫描 → 写入 `.agents/skills/<名称>/`（`SKILL.md` 里记下来源 URL）。
**只装运行必需文件。首次安装前向用户确认。**
**沉淀或完善技能，交给 `skill-creator-plus` 走流程**——它是造技能的元技能（评审门 ≥95% + 测试门）。**不要自己手写 skill 骨架。**使用时安装（不预装）：https://github.com/AI-Redfish/skill/tree/main/skills/skill-creator-plus ；官方依赖 `skill-creator`：https://github.com/AI-Redfish/skill/tree/main/skills/skill-creator 。

**维护手段**：宿主提供技能读写工具；写入限定在 `.agents/skills/<名称>/` 内，落盘前过扫描。删除技能须人工确认；安全扫描失败按安全闸门处理。

**主动修补**：

```text
在使用技能并发现它过时、不完整或错误时，立即修补它，
不要等着被要求。不维护的技能会变成负担。
```
