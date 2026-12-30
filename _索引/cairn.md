# Cairn 全量代码分类索引

- **源目录**：`自研-春袋/6767-机制代码/cairn`（排除根 `README.md`）
- **文件总数**：`63`（已全部精确归入 12 个非空分类；0 漏、0 重、0 哈希偏差）
- **目标路径规则**：`全量代码分类/<分类目录>/cairn/<相对路径>`
- **无文件分类**：`08_流量代理与证据链`、`11_原子能力工具与MCP执行端`（Cairn 不自建流量代理或工具/MCP Server，直接复用容器/宿主机 CLI Agent 与 Kali 镜像预装工具）

| 分类目录 | 文件数 |
|---|---:|
| `01_数据库与Schema迁移` | 1 |
| `02_图设计与状态演化` | 3 |
| `03_持久化快照与归档恢复` | 1 |
| `04_引擎调度与目标生命周期` | 15 |
| `05_跨Worker协作与通信协议` | 2 |
| `06_发散反思假设与验证闭环` | 3 |
| `07_上下文管理记忆与旁路` | 1 |
| `08_流量代理与证据链` | 0 |
| `09_护栏审批隔离与安全门控` | 7 |
| `10_LLM接入池化重试与计量` | 11 |
| `11_原子能力工具与MCP执行端` | 0 |
| `12_报告通知与平台服务API` | 6 |
| `13_Prompt与角色协议` | 12 |
| `14_知识库与内置Skills资产` | 1 |
| **合计** | **63** |

---

## 01_数据库与Schema迁移（1）

- `cairn/src/cairn/server/db.py`：管理 SQLite WAL 连接、外键约束、8 张表（`settings`/`projects`/`facts`/`intents`/`intent_sources`/`hints`/`counters`/`scoped_counters`）SCHEMA 初始化，以及 `projects.bootstrap_enabled` 兼容列迁移（旧字段 `bootstrap_mode` 自动转换）。

## 02_图设计与状态演化（3）

- `cairn/src/cairn/server/models.py`：定义 `Fact`、`Intent`、`Hint`、`ProjectMeta`/`ProjectReason`/`ProjectSummary`/`ProjectDetail` 及全部请求/响应 Pydantic 模型与非空/ID 校验规则（跨类复用：`12_报告通知与平台服务API`、`05_跨Worker协作与通信协议`）。
- `cairn/src/cairn/server/services.py`：提供项目/Fact/Intent/Hint 自增 ID 生成、图前置校验（禁用 `goal` 作源点、校验源 Fact 存在、校验 `creator`/`worker` 一致）、项目状态检查及 Intent/Reason 心跳租约超时回收服务（跨类复用：`05_跨Worker协作与通信协议` 租约过期回收）。
- `cairn/src/cairn/server/routers/intents.py`：暴露 Fact-Graph 边（Intent）的创建、心跳认领、释放与 `conclude` 产出新 Fact 的 REST 路由（跨类复用：`05_跨Worker协作与通信协议` 心跳认领/释放）。

## 03_持久化快照与归档恢复（1）

- `cairn/src/cairn/server/routers/export.py`：按项目导出结构化图 YAML 快照及按时间排序的 `timeline` 文本（跨类复用：`07_上下文管理记忆与旁路`——YAML 快照被 Dispatcher 拉取并落盘喂给 `reason`/`explore`；`12_报告通知与平台服务API`——对外导出端点）。

## 04_引擎调度与目标生命周期（15）

- `cairn/pyproject.toml`：声明 `cairn` 包元数据、运行时依赖（FastAPI/Uvicorn/Click/PyYAML/Docker/Requests）及 CLI 入口脚本 `cairn.cli:main`。
- `Dockerfile`：构建 `cairn-server` 与 `cairn-dispatcher` 共用的控制面容器镜像（`uv` + Python 3.13）。
- `docker-compose.yaml`：编排 `cairn-server`（数据卷持久化与健康检查）与 `cairn-dispatcher`（挂载 `/var/run/docker.sock` 与 `dispatch.yaml`）双服务（跨类复用：`09_护栏审批隔离与安全门控` 容器操控边界）。
- `dispatch.example.yaml`：容器模式 Dispatcher 示例配置，涵盖并发上限、任务主阶段/收口超时、镜像参数及多类型 LLM Worker 池（跨类复用：`09_护栏审批隔离与安全门控`、`10_LLM接入池化重试与计量`）。
- `dispatch.local.example.yaml`：宿主机本地模式 Dispatcher 示例配置，无沙箱直接复用宿主机已登录 CLI（跨类复用：`09_护栏审批隔离与安全门控`、`10_LLM接入池化重试与计量`）。
- `dispatch_mock.yaml`：Mock 仿真模式 Dispatcher 配置，声明各阶段概率分布、延迟区间与规则覆盖参数（跨类复用：`10_LLM接入池化重试与计量`）。
- `cairn/src/cairn/__init__.py`：定义 `cairn` 包版本号 `__version__ = "0.2.1"`（跨类复用：`12_报告通知与平台服务API`）。
- `cairn/src/cairn/cli.py`：Click CLI 入口，提供 `cairn serve`（初始化 SQLite 并启动 Uvicorn）与 `cairn dispatch`（启动调度循环或仅执行启动健康检查）。
- `cairn/src/cairn/dispatcher/config.py`：基于 Pydantic 校验调度配置、合并 `common_env`、区分 `container`/`local` 双模式必填项、校验 Prompt 占位符完整性并解析 Mock 概率行为规则（跨类复用：`10_LLM接入池化重试与计量`、`13_Prompt与角色协议`）。
- `cairn/src/cairn/dispatcher/logging.py`：实现剥离 `cairn.dispatcher.` 前缀的精简日志格式化器，并将 `requests`/`urllib3` 降噪为 `WARNING`。
- `cairn/src/cairn/dispatcher/models.py`：定义调度器内存态 dataclass——`RunningTask`（追踪运行任务与取消句柄）与 `ReasonCheckpoint`（记录上次成功反思时的图计数快照）。
- `cairn/src/cairn/dispatcher/scheduler/loop.py`：核心 `DispatcherLoop` 主循环，负责项目轮询调度（运行中项目优先 + 游标公平轮转）、`bootstrap`/`reason`/`explore` 分发、`ReasonCheckpoint` 变更触发、不健康/拒绝冷却、失活项目取消与容器异步清理。
- `cairn/src/cairn/dispatcher/tasks/bootstrap.py`：执行初始直解 `bootstrap` 任务（可直通 `complete`），在主阶段超时或输出解析失败时触发同会话 `bootstrap_conclude` 回退并仅写回客观 `fact`。
- `cairn/src/cairn/dispatcher/tasks/explore.py`：执行单条未认领 Intent 探索任务，在超时或输出解析失败时触发同会话 `explore_conclude` 回退并写回增量 `fact`。
- `cairn/src/cairn/dispatcher/tasks/common.py`：封装任务共享原语——进程托管启动、图 YAML 落盘引用写入、超时/取消判定、`conclude` 写回与 `best_effort_release*`（跨类复用：`07_上下文管理记忆与旁路` 图快照落盘外置、`05_跨Worker协作与通信协议` 释放契约）。

## 05_跨Worker协作与通信协议（2）

- `cairn/src/cairn/dispatcher/protocol/client.py`：`CairnClient` 线程本地 HTTP 连接池客户端，封装项目查询、图 YAML 导出以及 Intent/Reason 的 `claim`/`heartbeat`/`release`/`conclude`/`complete` 全量协议调用。
- `cairn/src/cairn/dispatcher/runtime/heartbeat.py`：`HeartbeatLease` 守护线程定期为 Intent 或 Reason 续租，允许瞬时故障在 `2×interval` 宽限窗内重试，遇到 `403`/`409` 或超宽限即强杀 Worker 进程防止脑裂。

## 06_发散反思假设与验证闭环（3）

- `cairn/src/cairn/dispatcher/tasks/reason.py`：执行 `reason` 反思规划任务，基于最新图 YAML、合法 `fact_ids` 与 `open_intents` 判定项目是否 `complete`、产出 ≤`max_intents` 条新 Intent 或保持 `noop`。
- `cairn/src/cairn/dispatcher/contracts.py`：校验 `reason`/`bootstrap`/`bootstrap_conclude`/`explore` 阶段的结构化 JSON 契约（支持 `accepted` 包裹及裸数据兼容、`complete`/`intents` 互斥、单数 `intent` 兼容与 `max_intents` 截断）（跨类复用：`04_引擎调度与目标生命周期`）。
- `cairn/src/cairn/dispatcher/output_parser.py`：从 LLM 自由文本及 Markdown 代码围栏中通过 `JSONDecoder.raw_decode` 容错提取首个 JSON 对象（跨类复用：`10_LLM接入池化重试与计量`）。

## 07_上下文管理记忆与旁路（1）

- `cairn/src/cairn/server/routers/hints.py`：提供 `POST /projects/{project_id}/hints` 旁路线索注入接口，允许在 `active`/`stopped`/`completed` 任意状态下追加人工/外部提示以触发后续 `reason` 并注入 `bootstrap`/导出图上下文（跨类复用：`02_图设计与状态演化`、`12_报告通知与平台服务API`）。

## 09_护栏审批隔离与安全门控（7）

- `container/Dockerfile`：构建单项目隔离的 Kali Worker 执行镜像，预装渗透/云/域工具、漏洞知识库（PayloadsAllTheThings/InternalAllTheThings/HackTricks）、PoC 仓库、Claude Code/Codex/Pi CLI 及 `.agents`/`AGENTS.md` 规范文件（跨类复用：`11_原子能力工具与MCP执行端`、`14_知识库与内置Skills资产`）。
- `cairn/src/cairn/dispatcher/runtime/backend.py`：定义 `ExecutionBackend` Protocol，抽象项目运行基底（`ensure_running`/`build_exec_process`/`write_text_file`/清理），使容器与宿主机模式可无感切换。
- `cairn/src/cairn/dispatcher/runtime/containers.py`：`ContainerManager` 实现每项目一容器生命周期管理（并发建容加锁、409 冲突复用、`stop`/`remove`/孤儿清理、`tar` 流注入文本文件及 `timeout -k` 包装执行）。
- `cairn/src/cairn/dispatcher/runtime/local_backend.py`：`LocalBackend` 实现无容器宿主机执行基底，为每个项目分配独立工作目录并继承宿主机环境变量（无沙箱隔离，仅用于授权环境）。
- `cairn/src/cairn/dispatcher/runtime/process.py`：定义 `ExecProcess` Protocol、`ProcessResult` 与容器内 `ManagedProcess`（Docker `exec_create`/`exec_start` 流式 demux 读取、超时与 `kill -KILL` 强杀）（跨类复用：`11_原子能力工具与MCP执行端`）。
- `cairn/src/cairn/dispatcher/runtime/local_process.py`：`LocalProcess` 实现宿主机子进程托管，使用独立进程组（`start_new_session=True`）、Python 超时控制及 `SIGTERM→grace→SIGKILL` 优雅终止（跨类复用：`11_原子能力工具与MCP执行端`）。
- `cairn/src/cairn/dispatcher/runtime/cancellation.py`：`TaskCancellation` 线程安全取消令牌，绑定当前活动 `ExecProcess` 以在项目停用/完成/删除时立即传播终止信号（跨类复用：`04_引擎调度与目标生命周期`）。

## 10_LLM接入池化重试与计量（11）

- `cairn/src/cairn/dispatcher/scheduler/worker_select.py`：按 `(priority 升序, 当前并发数升序, 随机打散)` 对候选 LLM Worker 池进行排序选路（跨类复用：`04_引擎调度与目标生命周期`）。
- `cairn/src/cairn/dispatcher/runtime/startup_healthcheck.py`：使用线程池并发探测所有配置 Worker 的 LLM 端点可用性，并打印格式化健康状态表与端点明细（跨类复用：`04_引擎调度与目标生命周期`）。
- `cairn/src/cairn/dispatcher/workers/__init__.py`：重导出驱动工厂函数 `get_driver`。
- `cairn/src/cairn/dispatcher/workers/base.py`：定义 `DriverResult`、`WorkerDriver` 抽象基类及 `SeedSessionDriver`（预生成 UUID 会话）、`RegexSessionDriver`（从 stderr 正则提取会话 ID）。
- `cairn/src/cairn/dispatcher/workers/health.py`：提供 `HealthResult`、`http_ping`（进程内极简 POST 探活）与 `proxies_from_env`（透传 Worker 出站代理）。
- `cairn/src/cairn/dispatcher/workers/registry.py`：维护容器模式 `DRIVERS` 与本地模式 `LOCAL_DRIVERS` 映射表，按 `(name, execution)` 返回对应驱动实例。
- `cairn/src/cairn/dispatcher/workers/adapters/__init__.py`：聚合导出 `ClaudeCodeDriver`、`CodexDriver`、`PiDriver`、`MockDriver`。
- `cairn/src/cairn/dispatcher/workers/adapters/claudecode.py`：Claude Code CLI 驱动，实现 `/v1/messages` 探活、UUID 会话启动及 `-r <session>` 同会话收口命令构建。
- `cairn/src/cairn/dispatcher/workers/adapters/codex.py`：Codex CLI 驱动，支持容器模式动态注入 `model_providers.cairn`（`/responses`）与本地原生模式，通过 stderr 正则续接 `exec resume` 会话。
- `cairn/src/cairn/dispatcher/workers/adapters/pi.py`：Pi Coding Agent CLI 驱动，支持 `anthropic`/`responses`/`openai-completions` 三类探活、容器模式写入临时 `models.json`、JSONL 事件流解析会话与最终文本。
- `cairn/src/cairn/dispatcher/workers/adapters/mock.py`：Mock 仿真驱动，内嵌 Python 概率状态机脚本按权重/条件规则输出合法或异常 JSON/退出码以测试调度容错。

## 12_报告通知与平台服务API（6）

- `cairn/src/cairn/server/__init__.py`：服务端包标识文件。
- `cairn/src/cairn/server/app.py`：FastAPI 应用入口，lifespan 中初始化 SQLite、挂载 5 个业务路由、提供根路径 `index.html` 与 `/static` 静态资源服务。
- `cairn/src/cairn/server/routers/__init__.py`：API 路由子包空占位文件。
- `cairn/src/cairn/server/routers/projects.py`：项目 CRUD、标题/状态变更（停止时清空未结 Intent 认领与 Reason 锁）、`reason/claim|heartbeat|release` 互斥租约、`complete` 完结及 `reopen`（删除完成边并插入 `external_feedback` 事实重开）REST 路由（跨类复用：`02_图设计与状态演化`、`05_跨Worker协作与通信协议`）。
- `cairn/src/cairn/server/routers/settings.py`：提供 `GET/PUT /settings` 读写全局 `intent_timeout` 与 `reason_timeout` 租约超时配置（跨类复用：`05_跨Worker协作与通信协议`）。
- `cairn/src/cairn/server/static/index.html`：单文件 Web 控制台（Tailwind + Alpine.js + Cytoscape.js/Dagre/Klay/ELK 图可视化），集成项目列表、图谱交互、Intent 认领/释放/完结、Hint 注入、Reopen、导出预览与超时设置界面。

## 13_Prompt与角色协议（12）

- `cairn/src/cairn/dispatcher/prompting.py`：基于 `importlib.resources` 加载指定 `prompt_group` 模板，执行 `{key}` 替换并将 `fact_ids`/`open_intents`/`hints` 格式化为 JSON 块（跨类复用：`07_上下文管理记忆与旁路`）。
- `cairn/src/cairn/dispatcher/prompts/default/bootstrap.md`：初始直解默认 Prompt，约束仅确认达成 `Goal` 才输出 `fact`+`complete` JSON，并声明可被同会话 conclude 指令覆写。
- `cairn/src/cairn/dispatcher/prompts/default/bootstrap_conclude.md`：初始直解回退收口默认 Prompt，覆写继续探索指令，要求立即停止工具调用并仅汇总已确认 `fact` JSON（禁出 `complete`）。
- `cairn/src/cairn/dispatcher/prompts/default/explore.md`：Intent 探索默认 Prompt，要求基于图 YAML 快照引用围绕指定 Intent 输出增量客观事实 JSON。
- `cairn/src/cairn/dispatcher/prompts/default/explore_conclude.md`：Intent 探索回退收口默认 Prompt，强制终止继续动作并立即以增量 `description` JSON 总结已确认结论。
- `cairn/src/cairn/dispatcher/prompts/default/reason.md`：反思规划默认 Prompt，要求判断 `Goal` 是否达成，否则纠偏并提出 ≤`max_intents` 条正交且独立可并行的探索 Intent。
- `cairn/src/cairn/dispatcher/prompts/mock/bootstrap.md`：Mock `bootstrap` 阶段结构化 JSON 载荷模板。
- `cairn/src/cairn/dispatcher/prompts/mock/bootstrap_conclude.md`：Mock `bootstrap_conclude` 阶段结构化 JSON 载荷模板。
- `cairn/src/cairn/dispatcher/prompts/mock/explore.md`：Mock `explore_execute` 阶段结构化 JSON 载荷模板。
- `cairn/src/cairn/dispatcher/prompts/mock/explore_conclude.md`：Mock `explore_conclude` 阶段结构化 JSON 载荷模板。
- `cairn/src/cairn/dispatcher/prompts/mock/reason.md`：Mock `reason` 阶段结构化 JSON 载荷模板。
- `container/AGENTS.md`：预置到 Worker 工作区（镜像内同时复制为 `CLAUDE.md`）的环境说明、level 1–4 题目分级策略、知识库/PoC 路径指引、OOB IP 占位说明及 `tmux` 长会话规范。

## 14_知识库与内置Skills资产（1）

- `container/.agents/skills/tsec-actions/SKILL.md`：内置进 Worker 容器 `.agents` 与 `.claude` 的 `tsec-actions` Skill，规范高置信度提交 `flag{...}` 的 `curl` 接口调用及禁爆破规则。
