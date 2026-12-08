> 适用范围：LiteLLM AI Gateway 自托管形态的架构与配置模型——两形态边界、请求生命周期、config.yaml 五大块、YAML/DB 设置所有权、无 DB 与 DB 模式边界、DB 存储内容、四种配置方式。路由策略细节见 03，管理面操作见 04/05。
> 依据：官方 docs.litellm.ai（simple_proxy / quick_start / proxy/configs / proxy/configuration/overview / proxy/architecture / proxy/db_info，页面更新 2026-12-07）逐页核实；《01.个人网关部署》实测经验。抓取日期 2026-12-08。实测版本 1.110.2（2026-11-21，见《01》；本机当前无安装，未复验项见文末）。

# 两形态边界

| 形态 | 适用 | 特征 |
| :-- | :-- | :-- |
| Python SDK | 单个 Python 应用直连模型 | `litellm.completion()` 库调用，无服务进程 |
| **AI Gateway（本系列范围）** | 多应用/团队/用户/编码代理（Claude Code、Codex、Cursor）共享模型 | 自托管服务；虚拟 key、预算、spend 统计、路由与 fallback、guardrails；客户端只需改 base_url |

判断规则（官方）：多主体共享、需要 key/预算/统计、或客户端非 Python → 网关；单 Python 应用且无需这些控制 → SDK。网关与 SDK 用同一套 provider 翻译层，网关内部就是靠 `litellm.completion()` 调上游（见下文生命周期第 6 步）。

# 进程与请求生命周期

一次 `/chat/completions` 请求的完整路径（来源：proxy/architecture）：

1. 客户端带 `Authorization: Bearer <key>` 请求网关。
2. **虚拟 key 校验**：先查 Redis/内存缓存，未命中再查 DB；同时校验预算。
3. **限流检查**：parallel request limiter 依次查全局、key、user、team 的 rpm/tpm。
4. **`proxy_server.py` 端点层**：`/chat/completions`、`/embeddings` 等统一端点，转交 Router。
5. **Router**：负责负载均衡、fallback、retry（详见 03）。
6. **`litellm.completion()`**：SDK 统一函数完成 OpenAI 格式 → 各 provider 的翻译与真正调用。
7. **异步后处理**（响应返回客户端之后）：日志回调（Langfuse 等）、rpm/tpm 用量回写、spend/usage 写入 DB。

Router 内部三段包裹：`function_with_fallbacks`（跨模型组切换）→ `function_with_retries`（组内换 deployment 重试）→ 基础 `litellm.completion()`。**model_group = 共享同一 `model_name` 的一组 deployment**，负载均衡的基本单位。

关键解耦点：**DB 事务不挂在请求生命周期上**。只有 key 校验可能在请求路径读 DB（缓存未命中时）；其余 DB 写全部是后台异步任务。含义：DB 抖动主要影响管理面校验与统计，数据面调用不阻塞等 DB。

附带行为：目标 API 不接受图片 URL 时，网关自动下载转 base64（单图上限 50 MB，可调 `MAX_IMAGE_URL_DOWNLOAD_SIZE_MB`；内存缓存最近 10 张转换结果）。

# config.yaml 五大块

| 顶层键 | 归属层 | 典型内容 |
| :-- | :-- | :-- |
| `model_list` | 数据面模型 | deployment 列表（含 `litellm_params`、`model_info`）、`credential_list` 凭证 |
| `router_settings` | Router | `routing_strategy`、`allowed_fails`、`num_retries`、`timeout`、`model_group_alias`、多实例共享状态的 `redis_*` |
| `litellm_settings` | SDK 模块层 | `drop_params`、`success_callback`/`failure_callback`、`num_retries`、`request_timeout`、`fallbacks`、`context_window_fallbacks` |
| `general_settings` | 服务器/管理面 | `master_key`、`database_url` 及 DB 连接项、`alerting`、spend 日志开关 |
| `environment_variables` | 环境变量 | 如 `REDIS_HOST`/`REDIS_PORT`，替代 .env 注入 |

完整配置项清单：`proxy/config_settings`；网关运行中可在 API reference（`<proxy-url>/`，Scalar 页）搜 `config.yaml` 查看生效值。

## model_list 关键字段

```yaml
model_list:
  - model_name: gpt-6.1-sol        # 客户端请求用的名字（模型组名）
    litellm_params:                # 传给 litellm.completion() 的全部参数
      model: azure/gpt-6.1-sol-eu  # provider/模型串，决定翻译到哪家 API
      api_base: https://...        # 端点
      api_key: os.environ/AZURE_API_KEY_EU
      rpm: 6                       # deployment 级限速；simple-shuffle 下按 tpm/rpm 加权选路
      temperature: 0.2             # 也可固化请求参数（seed/max_tokens/extra_headers 等）
    model_info:                    # 元数据：version、access_groups、supported_environments 等
      version: 2
```

- `model_name` 是对外别名，`litellm_params.model` 是翻译层模型串，两者解耦：多个 deployment 同名即组成模型组参与负载均衡。
- `os.environ/<VAR>` 语法适用于 **config.yaml 的任何值**，不限于 key。
- `model_name: "*"` + `model: "*"`：放行所有未声明模型，走 provider 默认凭证（`.env`）；`model: openai/*` 通配 provider 全部模型，多 org 列表会自动展开为多个 deployment（`/v1/model/info` 可验证）。
- `credential_list`（顶层）：凭证集中定义、按 `litellm_credential_name` 引用，便于换 key 不改模型；YAML 内声明的凭证只能在 YAML 改（API PATCH/DELETE 返回 405），仅 `display_name` 可经 UI 改。

## general_settings 的 DB 连接项（生产要点）

- 连接池按 **worker 进程**计：`database_connection_pool_limit = MAX_DB_CONNECTIONS ÷ (实例数 × 每实例 worker 数)`，向下取整留余量（默认 10，建议 10–20）。
- 空闲连接堆积：`database_socket_timeout`；连接建立慢：`database_connect_timeout`；慢语句/锁等待：`database_statement_timeout` / `database_lock_timeout`（经 libpq options 下发，不作用于迁移连接）。
- PgBouncer 事务池或滚动迁移遇 prepared statement 报错：`database_disable_prepared_statements: true`。

# YAML 与 DB 的设置所有权（v1.103.0+）

`store_model_in_db` 开启后，Admin UI 与 `/config/update` API 的写入进 `LiteLLM_Config` 表。两类资源的合并规则不同：

| 资源 | 归属规则 |
| :-- | :-- |
| `general_settings` / `router_settings` / `litellm_settings` / `environment_variables` | **按 key 归属**：config.yaml 声明的 key 永远以文件为准，UI/API 改它返回 400（错误信息指明 key、所属段、被忽略的 DB 值）；文件未声明的 key 归 DB 所有。想交给 UI 管：从 YAML 删掉该 key |
| `model_list` | **并存不合并**：UI/API 建的模型存 `LiteLLM_ProxyModelTable`，与 YAML 模型一起服务；同名时 DB 模型是**额外 deployment** 参与负载均衡，不替换 YAML 条目 |

- `store_model_in_db` 关闭时完全不读 DB 配置，config.yaml 全权。
- **v1.103.0 之前优先级相反**（DB 深合并覆盖 YAML），旧版本要在 UI（或删 `LiteLLM_Config` 行）里改，不能改文件。

# 无 DB 与 DB 模式

| 能力 | 无 DB | DB 模式 |
| :-- | :-: | :-: |
| 路由/负载均衡/fallback/重试 | ✓ | ✓ |
| 虚拟 key、预算、限流、spend 统计 | ✗ | ✓ |
| Admin UI、Management API、Terraform | ✗ | ✓ |
| guardrails（YAML 声明式） | ✓ | ✓ |

管理数据库仅支持 **Postgres-wire 协议**（Prisma 限制；SQLite/MySQL 不可用，实测结论见《01》）。本机个人方案：pgserver 内嵌 Postgres（pip 包，数据目录即普通文件夹）。

# DB 存什么

| 类别 | 表 | 写入频率 |
| :-- | :-- | :-- |
| 组织结构 | Organization/Team/User/EndUser/Membership/Invitation | 低 |
| 认证 | `LiteLLM_VerificationToken`（虚拟 key 及其预算/限流/模型访问） | 中 |
| 模型 | `LiteLLM_ProxyModelTable`（`STORE_MODEL_IN_DB` 开启时 UI/API 建的模型） | 低 |
| 预算 | `LiteLLM_BudgetTable`（max/soft budget、TPM/RPM、重置周期） | 低 |
| 统计 | `LiteLLM_SpendLogs`（逐请求，批量间隔写）；`Daily*Spend` 系列（按天预聚合，Usage 页读这里）；`DailyGatewayRequests`（ASGI 边缘成败计数） | 中/低 |
| 审计 | `LiteLLM_AuditLog`（Enterprise 默认开，否则关） | 每次实体变更 |

- 控制日志表膨胀：`disable_spend_logs` / `disable_error_logs`（丢 UI 逐请求明细/Errors 视图）；`disable_pre_routing_error_logs: True` 只拦「选路前被拒」的请求（无效 key、超额、无权限等）不写表，provider 错误与限流错误照记。
- 迁移数据库必拷表：`VerificationToken`、`UserTable`、`TeamTable`、`TeamMembership`、`BudgetTable`（保 key 与预算可用）；Org/ProxyModel/SpendLogs 等按需。
- 逻辑复制下游需要旧值时：`LITELLM_SET_REPLICA_IDENTITY_FULL=True`（迁移末尾对所有 LiteLLM 表执行 `REPLICA IDENTITY FULL`；增大 WAL，无消费方就别开）。

# 四种配置方式

| 方式 | 适合 | 存储 | 生效 |
| :-- | :-- | :-- | :-- |
| YAML | 部署即代码、进版本控制 | 文件 | 启动加载/重载 |
| Admin UI | 浏览器内加模型、建 key/团队、看用量 | DB | `store_model_in_db` 开启后可用；改不了 YAML 声明的 key |
| Management API | 内部平台集成（HTTP 注册模型/发 key/改权限） | DB | 同上 |
| Terraform | 资源即代码，plan/apply 走网关 API | DB | 同上 |

混用原则（官方）：部署设置放 YAML、资源管理走 UI/API/Terraform 可以共存，但**每个 setting/资源只选一个维护点**；所有权规则见上节。

# 启动与端点

```shell
litellm --config /path/to/config.yaml            # 带 config 启动（默认 0.0.0.0:4000）
litellm --model gpt-6-luna                       # 极简启动，单模型无 config
litellm --config config.yaml --detailed_debug    # 详细调试
```

- 日志级别环境变量 `LITELLM_LOG` = `DEBUG/INFO/WARNING/ERROR/CRITICAL`。
- 配置文件路径可交给环境变量：`CONFIG_FILE_PATH=/path/to/config.yaml` 后裸 `litellm` 启动（容器部署常用）。
- 无法挂载文件时（Fargate 等）：`LITELLM_CONFIG_BUCKET_TYPE=gcs|s3` + `LITELLM_CONFIG_BUCKET_NAME` + `LITELLM_CONFIG_BUCKET_OBJECT_KEY`，启动时从对象存储拉 config。
- 收紧 API 文档暴露（生产/气隙）：`NO_DOCS=True`、`NO_OPENAPI=True`（v1.111.1 另有 `NO_REDOC`/`OPENAPI_URL` 等）。

核心端点：`POST /chat/completions`、`POST /completions`、`POST /embeddings`、`GET /models`、`POST /key/generate`；完整见 `<proxy-url>/` API reference。

# 最小可执行配置

模式已在《01》全链路实测（1.110.2，pip + pgserver）。最小化重述（本机复验步骤附后）：

```yaml
model_list:
  - model_name: smart                    # 客户端请求名
    litellm_params:
      model: openai/<上游模型A>
      api_base: https://<上游A>/v1
      api_key: os.environ/UPSTREAM_A_KEY
      weight: 2
  - model_name: smart                    # 同名即成组，参与负载均衡
    litellm_params:
      model: openai/<上游模型B>
      api_base: https://<上游B>/v1
      api_key: os.environ/UPSTREAM_B_KEY
      weight: 1

litellm_settings:
  drop_params: True                      # 上游不支持的 OpenAI 参数直接丢弃，不报错

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

```shell
# 无 DATABASE_URL → 无 DB 模式启动（路由可用，管理面不可用）
litellm --config config.yaml --host 127.0.0.1 --port 15002

curl http://127.0.0.1:15002/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"smart","messages":[{"role":"user","content":"hi"}]}'
```

# 参考来源

- docs.litellm.ai/docs/simple_proxy：网关定位、能力清单、网关 vs SDK 判断规则
- docs.litellm.ai/docs/proxy/quick_start：CLI 启动、Python 版本要求（1.84.0+ 需 3.10+）、端点、无 DB 限制
- docs.litellm.ai/docs/proxy/configs：五大块、model_list 写法、os.environ/ 语法、credential_list、YAML vs DB 所有权（v1.103.0+）、DB 连接项、CONFIG_FILE_PATH/S3/GCS、NO_DOCS
- docs.litellm.ai/docs/proxy/configuration/overview：四种配置方式与混用原则
- docs.litellm.ai/docs/proxy/architecture：请求生命周期七步、Router 三段包裹、DB 解耦 FAQ、图片 URL 转换
- docs.litellm.ai/docs/proxy/db_info：DB 表清单、spend 日志开关、迁移必拷表、REPLICA IDENTITY FULL

# 未验证项

- 本机当前无 litellm 安装（《01》实测环境已不在本机）；配置所有权 400 行为、credential_list、S3/GCS 拉取均按文档推定，未复验。复验路径：按《01》安装（锁 Python 3.11）后启动无 DB 模式跑上方最小配置。
- 文档页面更新时间 2026-12-07，与本机 1.110.2（2026-11 安装）之间可能存在小版本行为差异；所有权特性 v1.103.0+ 在 1.110.2 覆盖范围内。
