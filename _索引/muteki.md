# muteki 全量代码分类索引

- 源目录：`自研-春袋/6767-机制代码/muteki`（排除根目录 `README.md`）
- 分类目标：`自研-春袋/6767-机制代码/核心代码实现/全量代码分类/<分类目录>/muteki/<原始相对路径>`
- 文件总数：**478**（核验：0 漏 / 0 重 / 0 多余 / 0 SHA256 偏差）

## 分类统计

| 分类目录 | 文件数 | 核心职责摘要 |
|---|---:|---|
| `01_数据库与Schema迁移` | 4 | SQLite 存储层、CAS 事务提交、迁移回执与游标 |
| `02_图设计与状态演化` | 15 | Shared Solve Graph、FGS 状态机、结果准入边界与投影 |
| `03_持久化快照与归档恢复` | 40 | 检查点、冻结、恢复、Outbox 回执、留存清理与归档迁移 |
| `04_引擎调度与目标生命周期` | 44 | 引擎引导、协调器、Worker/Run/Task/监控生命周期与调度 |
| `05_跨Worker协作与通信协议` | 79 | MTK1 通道、远程 Runner、黑板 IPC、子线程协同与前端事件归约 |
| `06_发散反思假设与验证闭环` | 32 | Pi Decide 规划器、评审/复核/复测闭环、去重陈旧度与静态研究分析 |
| `07_上下文管理记忆与旁路` | 19 | 上下文切片、旁路追问、Run 侧边对话、跨会话记忆与线程检索索引 |
| `08_流量代理与证据链` | 22 | 代理桥、出站网关、OAST、原始 HTTP、流量 FTS5 索引与证据链 |
| `09_护栏审批隔离与安全门控` | 33 | 执行护栏 Cronus、SSRF 防护、鉴权隔离、凭据存储/吊销与策略门控 |
| `10_LLM接入池化重试与计量` | 46 | 原生引擎驱动、会话池、模型目录、配额冷却/续跑、SDK 桥与用量计量 |
| `11_原子能力工具与MCP执行端` | 69 | Go runtime-agent、MCP 控制网关、扩展插件、容器/浏览器/终端/探针工具 |
| `12_报告通知与平台服务API` | 56 | 报告渲染导出、8 渠道通知、平台/工作台/运维 API、桌面端宿主与前端视图 |
| `13_Prompt与角色协议` | 6 | Worker/CTF/Pentest 系统提示词、容器环境准则与离线角色配置协议 |
| `14_知识库与内置Skills资产` | 13 | 内置 SKILL.md 资产、解题模板知识库、知识查询与漏洞情报匹配 |

## 01_数据库与Schema迁移 (4)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/operations_api/domain_events.rs` | 4009 | 领域记录、事件与回执单事务 CAS 提交原语 |
| `crates/server/src/runs/competition_api/projections.rs` | 22557 | 比赛 Schema 迁移回执、投影管理器与表重建支撑 |
| `crates/server/src/runs/src_api/cursors.rs` | 2568 | Task 作用域签名查询游标编码与校验 |
| `crates/server/src/store.rs` | 223146 | SQLite 核心存储层、文档事务、CAS 写与事件 Zstd 压缩持久化 |

## 02_图设计与状态演化 (15)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/control_state.rs` | 14202 | 持久化线程投影为规范控制状态与阻塞状态机 |
| `crates/server/src/runs/competition_api/sync_projection.rs` | 10055 | 远程快照单事务更新不可变题目修订与当前投影 |
| `crates/server/src/runs/competition_api/visit.rs` | 4833 | 持久题目访问记录计数与兼容投影模型 |
| `crates/server/src/runs/ctf/worker_result.rs` | 11383 | CTF Worker 结果准入规范化与图提交边界 |
| `crates/server/src/runs/graph.rs` | 143774 | Shared Solve Graph 核心事件存储、Fact/Intent/Route/Lock 与视图 |
| `crates/server/src/runs/graph_control.rs` | 9059 | 图事务内的决策结算与租约挂起/恢复控制 |
| `crates/server/src/runs/graph_dispatch.rs` | 4349 | 图上 Intent 认领与图压缩原子发布 |
| `crates/server/src/runs/graph_evidence.rs` | 8004 | Observation、准入 Fact 与关联链接单保存点写入 |
| `crates/server/src/runs/graph_result.rs` | 24026 | Worker 证据、报告与所有者栅栏化结论原子提交边界 |
| `crates/server/src/runs/pentest/worker_result.rs` | 17247 | Pentest Worker 结果准入规范化、报告暂存与图提交边界 |
| `crates/server/src/runs/src_api/domains/asset_query.rs` | 63751 | SRC 资产查询语法解析、修订版本与投影 |
| `crates/server/src/runs/src_api/domains/objects.rs` | 20988 | Task 作用域业务对象注册与栅栏化变异租约 |
| `crates/server/src/runs/src_api/domains/task_graph.rs` | 33154 | SRC 任务共享图提交、产物溯源校验与 Exchange 证据关联 |
| `crates/server/src/runs/src_api/run_projection.rs` | 24039 | 绑定 Run 事件流幂等投影回 SRC Task 记录流 |
| `crates/server/src/runs/worker_result.rs` | 17481 | 图原子 WorkerResult 提交前宿主侧证据校验与暂存边界 |

## 03_持久化快照与归档恢复 (40)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `apps/frontend/lib/agentCollaborationReplay.ts` | 15118 | 前端协作事件回放时间轴、里程碑与截断边界计算 |
| `crates/desktop/src/storage.rs` | 8122 | 桌面端持久化存储目录接管、目录摘要与回滚记录 |
| `crates/server/src/checkpoints.rs` | 17088 | 回合级 Git Tree 工作区检查点与 `refs/muteki/checkpoints` 恢复 |
| `crates/server/src/history_import.rs` | 18990 | 持久化历史 SQLite 快照与文件树只读导入迁移 |
| `crates/server/src/import.rs` | 13625 | 显式私有化持久化配置迁移导入 |
| `crates/server/src/legacy_chat_import.rs` | 17443 | 旧版 CHAT 只读快照元数据迁移与附件引用升级 |
| `crates/server/src/operations_api/command_journal.rs` | 6350 | 平台命令结果持久日志与崩溃后回执恢复 |
| `crates/server/src/operations_api/platform_effects.rs` | 27431 | 比赛域同步外部副作用持久回执与 Outbox 恢复 |
| `crates/server/src/provider_history_import.rs` | 37964 | Claude/Codex 历史会话被动只读导入复制 |
| `crates/server/src/runner_execution/recovery.rs` | 8309 | Runner 丢失后基于不可变容器身份的状态对账恢复 |
| `crates/server/src/runner_execution/retention.rs` | 3419 | 节点级 Worker 事件日志容量上限与过期清理回收 |
| `crates/server/src/runs/competition_api/archive_commands.rs` | 12022 | 比赛注销计划、本地归档结果与崩溃恢复 |
| `crates/server/src/runs/competition_api/binding_outbox.rs` | 57825 | RunBinding 持久 Outbox、回执与幂等投递恢复 |
| `crates/server/src/runs/competition_api/connection_outbox.rs` | 37523 | 连接探测与比赛同步 CommandAPI Outbox 与恢复 |
| `crates/server/src/runs/competition_api/connection_refs/archive.rs` | 6782 | 连接注销计划、本地归档与清理恢复 |
| `crates/server/src/runs/competition_api/connection_refs/lifecycle.rs` | 10411 | 连接命令计划、本地副作用日志与结果恢复 |
| `crates/server/src/runs/competition_api/gate_recovery.rs` | 8677 | 从持久 Run 与 SharedGraph 事实恢复 Gate 投影与事件尾修复 |
| `crates/server/src/runs/competition_api/submission_outbox.rs` | 88285 | 已批准比赛提交持久 Outbox 投递与启动对账 |
| `crates/server/src/runs/competition_api/submission_retry.rs` | 12731 | 人工触发提交重试回队列的持久命令与恢复 |
| `crates/server/src/runs/continuation.rs` | 2807 | 已完成 Run 追问用的宿主原生历史引用保存与加载 |
| `crates/server/src/runs/control_freeze.rs` | 25622 | 紧急冻结：挂起进程、图租约、对应时钟与恢复 |
| `crates/server/src/runs/control_journal.rs` | 28301 | 已确认控制副作用日志先行持久化、崩溃恢复与 Run 投影发布 |
| `crates/server/src/runs/control_recovery.rs` | 6589 | 持久化误报恢复命令入队与后台重试恢复 |
| `crates/server/src/runs/execution_budget.rs` | 10668 | 持久化 UTC 截止时间、剩余时间租约与预算检查点 |
| `crates/server/src/runs/graph_snapshot.rs` | 5410 | 单 SQLite 读事务一致快照与重放水位线读取 |
| `crates/server/src/runs/pentest/historical_graph.rs` | 44769 | 导入的旧版 CTF/Pentest Run 激活迁移至活体图状态 |
| `crates/server/src/runs/queued_restart.rs` | 5848 | 重启后恢复未越过外部准入边界的已保存 Coordinator 计划 |
| `crates/server/src/runs/restart_recovery.rs` | 19953 | Web 重启后孤儿 Run 对账、排空与 Coordinator 证据驱动重连 |
| `crates/server/src/runs/retention.rs` | 3822 | 按模式 Opt-in 基于最后事件时钟的数据保留与清理循环 |
| `crates/server/src/runs/runner_stop_recovery.rs` | 9760 | 原代际栅栏下重观测已受理停止命令并结算回执 |
| `crates/server/src/runs/src_api/domain_command/outbox.rs` | 4580 | SRC 领域独立 Outbox 与副作用投递日志 |
| `crates/server/src/runs/src_api/domains/artifact_destroy.rs` | 6927 | SRC Artifact 销毁幂等命令与处置记录 |
| `crates/server/src/runs/src_api/domains/asset_publication.rs` | 19459 | 资产快照发布记录、Artifact 钉扎与不可变版本 |
| `crates/server/src/runs/src_api/domains/connector_file_import.rs` | 10301 | SRC 连接器文件批次导入与不透明 Artifact 持久化 |
| `crates/server/src/runs/src_api/domains/handoff_archive.rs` | 28360 | 脱敏拓扑排序团队交接包 `.tar.zst/.tar.gz` 导入导出与安全校验 |
| `crates/server/src/runs/src_api/domains/publication.rs` | 2805 | Task 间不可变资产发布快照可见性与引用核验 |
| `crates/server/src/runs/src_api/domains/run_destroy.rs` | 10489 | SRC Run 受保护引用检查与阶段化销毁处置 |
| `crates/server/src/runs/src_api/domains/task_destroy.rs` | 17169 | SRC Task CAS 清理、受保护引用保留与销毁墓碑 |
| `crates/server/src/runs/worker_cli_checkpoint.rs` | 3664 | 原生 CLI 检查点会话 ID 追踪、续跑参数构造与收束提示 |
| `crates/server/src/runs/worker_clock.rs` | 1662 | Worker 执行/收束/等待退出/检查点共享预算时钟 |

## 04_引擎调度与目标生命周期 (44)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/business.rs` | 19911 | Chat/CTF/Pentest/SRC 四大业务模块独立可用性注册表与隔离恢复 |
| `crates/server/src/chat.rs` | 171924 | 会话线程引擎主状态机、运行时广播与 API 入口 |
| `crates/server/src/chat_core.rs` | 51877 | 会话消息折叠、附件内容组装与计划快照状态更新核心 |
| `crates/server/src/control_actions.rs` | 39411 | 固定控制契约下的线程生命周期与跨线程动作执行 |
| `crates/server/src/control_automation.rs` | 7544 | 基于宿主实际阻塞项的自动化线程结算轮询 Sweep |
| `crates/server/src/control_lifecycle.rs` | 25469 | 会话整理、结算、评审分诊、删除与设置变更逻辑 |
| `crates/server/src/engine.rs` | 20005 | HeadlessEngine 启动配置引导与离线导入入口 |
| `crates/server/src/lib.rs` | 15049 | `muteki-server` 根模块装配与全局导出 |
| `crates/server/src/lifecycle.rs` | 9756 | 服务激活恢复协调与存储维护后台循环调度 |
| `crates/server/src/main.rs` | 17735 | 服务二进制 CLI 参数解析、FD 提升与监听主入口 |
| `crates/server/src/native_chat.rs` | 179395 | 实时原生引擎会话回合调度、恢复游标与中断/回退状态机 |
| `crates/server/src/operations_api/run_commands.rs` | 46598 | Run 生命周期命令分发与控制日志/Outbox 协同 |
| `crates/server/src/operations_api/task_dispatch.rs` | 12875 | 共享平台 Task 聚合创建、查询与事件入口 |
| `crates/server/src/runner.rs` | 22846 | 本地 Runner 私有 Socket 进程边界与守护管理 |
| `crates/server/src/runner_execution.rs` | 35950 | Runner 进程拥有的类型化执行操作与对账协调 |
| `crates/server/src/runner_execution/limits.rs` | 5946 | 物理运行时选择前的自动资源配额解析与默认计算 |
| `crates/server/src/runner_resources.rs` | 35814 | 节点本地资源策略、并发推荐值与准入队列读取 |
| `crates/server/src/runner_resources/components.rs` | 2389 | 按 Run 代际预留受管组件内存与等待判定 |
| `crates/server/src/runs/competition_api/challenge_commands.rs` | 14024 | 比赛题目选择、入队与跳过状态迁移命令 |
| `crates/server/src/runs/competition_api/control_commands.rs` | 18734 | 比赛策略与调度器控制命令计划及本地副作用 |
| `crates/server/src/runs/competition_api/effect_control.rs` | 21474 | 比赛提交与 RunBinding 副作用的人工干预控制 |
| `crates/server/src/runs/competition_api/leases.rs` | 117605 | 动态靶机实例租约状态机、栅栏时钟与持久化副作用恢复 |
| `crates/server/src/runs/competition_api/scheduler.rs` | 66839 | 确定性比赛准入调度、预算结算与自动入队 |
| `crates/server/src/runs/coordinator.rs` | 31519 | CTF/Pentest 模式路由、共享调度数据结构与 Reason 提示/解析 |
| `crates/server/src/runs/ctf/coordinator.rs` | 65774 | 独立 CTF 协调器调度循环、并发派发与终态收尾 |
| `crates/server/src/runs/ctf/worker.rs` | 150175 | CTF Worker 生命周期、工作区编排与黑板协议 |
| `crates/server/src/runs/idle_ownership.rs` | 2867 | 已结束本地 Run 释放所有权锁 FD 并保留句柄与历史 |
| `crates/server/src/runs/launch_config.rs` | 13387 | 每 Run 单次解析、跨代际不可变的隔离启动配置 |
| `crates/server/src/runs/local_pi.rs` | 197952 | 本地 Pi 单会话解题执行器与内置 Skill 装配 |
| `crates/server/src/runs/mod.rs` | 348979 | 安全任务 Run 生命周期主控、事件流回放/SSE 与子模块编排 |
| `crates/server/src/runs/pentest.rs` | 220870 | 实时渗透测试契约、证据发现主模块与报告导出协调 |
| `crates/server/src/runs/pentest/coordinator.rs` | 102175 | 独立 Pentest 协调器调度、触发与终态收尾 |
| `crates/server/src/runs/pentest/worker.rs` | 188822 | Pentest Worker 生命周期、工作区编排与脱敏保险库封装 |
| `crates/server/src/runs/src_api/domain_command.rs` | 69280 | SRC 领域命令 accepted-event/outbox/result 协调引擎 |
| `crates/server/src/runs/src_api/domains/monitor_runtime.rs` | 90187 | 持久化作用域 SRC 持续监控运行器与周期调度 |
| `crates/server/src/runs/src_api/domains/monitor_runtime/generic.rs` | 45163 | SRC CycleRunner 资产查询连接器周期策略匹配契约 |
| `crates/server/src/runs/src_api/domains/monitor_runtime/lease.rs` | 6668 | SRC 监控运行器所有者与栅栏持久化租约 |
| `crates/server/src/runs/src_api/domains/run_lifecycle.rs` | 4553 | SRC Run 生命周期命令幂等执行 |
| `crates/server/src/runs/src_api/domains/task_lifecycle.rs` | 17494 | SRC Task 生命周期锁、停止绑定 Run 与委派子线程中断 |
| `crates/server/src/runs/src_api/task_creation.rs` | 5248 | 共享命令契约下的 SRC Task 创建与幂等键记录 |
| `crates/server/src/runs/terminal.rs` | 6803 | 执行代际栅栏下的 Run 终态判定、回执提交与发布对账 |
| `crates/server/src/runs/worker.rs` | 77682 | 本地单 Worker 执行器与 `muteki-blackboard-v2` 文件 IPC 排空 |
| `crates/server/src/runs/worker_restart.rs` | 3104 | 靶机故障重启私有回调绑定与幂等超时对账 |
| `crates/server/src/thread_move.rs` | 8960 | 线程跨项目/工作区迁移校验与状态变更 |

## 05_跨Worker协作与通信协议 (79)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `apps/frontend/lib/channelClient.ts` | 27113 | 前端 MTP1 二进制协议通道与多路复用客户端 |
| `apps/frontend/lib/events.ts` | 2481 | 前端运行事件与 Swarm 选择器统一导出入口 |
| `apps/frontend/lib/run-events/helpers.ts` | 14279 | 运行事件归约辅助：任务契约视图、Flag 状态与 Lane 身份解析 |
| `apps/frontend/lib/run-events/hitl.ts` | 7972 | 运行事件 HITL 人工介入请求分类、分组与 URL 提取 |
| `apps/frontend/lib/run-events/projection-limits.ts` | 674 | 黑板视图条目上限常量与截断标记辅助 |
| `apps/frontend/lib/run-events/reduce.ts` | 4084 | 前端 Run 事件流总归约入口 |
| `apps/frontend/lib/run-events/reducers/blackboard.ts` | 1569 | 黑板事件归约分发器 |
| `apps/frontend/lib/run-events/reducers/blackboard-context.ts` | 299 | 黑板归约器共享上下文接口定义 |
| `apps/frontend/lib/run-events/reducers/blackboard-control.ts` | 7325 | 黑板操作员指令、评审发现与资源锁事件归约 |
| `apps/frontend/lib/run-events/reducers/blackboard-knowledge.ts` | 30673 | 黑板 Fact、死胡同、抑制路线与证据溯源事件归约 |
| `apps/frontend/lib/run-events/reducers/blackboard-results.ts` | 12081 | 黑板 PoC、门控发现与平台 Flag 确认状态归约 |
| `apps/frontend/lib/run-events/reducers/blackboard-runtime.ts` | 14124 | 黑板 Challenger/Worker 运行态与角色切换事件归约 |
| `apps/frontend/lib/run-events/reducers/completion.ts` | 19657 | Run 结束与后续追问进度事件归约 |
| `apps/frontend/lib/run-events/reducers/control.ts` | 15139 | 控制命令与待人工处理状态同步事件归约 |
| `apps/frontend/lib/run-events/reducers/conversation.ts` | 11361 | 会话消息流与终态摘要事件归约 |
| `apps/frontend/lib/run-events/reducers/graph.ts` | 1908 | 求解图变更事件归约 |
| `apps/frontend/lib/run-events/reducers/guard.ts` | 19113 | 生产护栏指标、Cronus 评估与审批状态归约 |
| `apps/frontend/lib/run-events/reducers/lifecycle.ts` | 13148 | Run 生命周期事件归约 |
| `apps/frontend/lib/run-events/reducers/runner.ts` | 3873 | Runner 状态事件归约 |
| `apps/frontend/lib/run-events/reducers/worker-prompts.ts` | 2241 | Worker 提示记录与本地 Pi 主线程追问事件归约 |
| `apps/frontend/lib/run-events/selectors.ts` | 11376 | Solver/Review/Verifier/Race Lane 状态选择器 |
| `apps/frontend/lib/run-events/state.ts` | 1857 | 前端空 DeckState 初始化工厂 |
| `apps/frontend/lib/run-events/types.ts` | 24665 | MutekiEvent 与黑板/图/Worker 视图全量类型定义 |
| `crates/channel/src/client.rs` | 41706 | MTK1 通道客户端配置、多路复用状态与请求/双工流 |
| `crates/channel/src/codec.rs` | 2031 | MTK1 帧与 Preface 异步编解码器 |
| `crates/channel/src/error.rs` | 1202 | MTK1 通道重置错误码与 ChannelError 定义 |
| `crates/channel/src/headers.rs` | 9726 | MTK1 静态头字典、路径前缀压缩与变长整数编码 |
| `crates/channel/src/lib.rs` | 1639 | muteki-channel 根模块与 ByteStream 抽象 |
| `crates/channel/src/mux.rs` | 50538 | MTK1 多路复用核心、背压队列、心跳与统计计数器 |
| `crates/channel/src/server.rs` | 34928 | MTK1 通道服务端处理器抽象与多路复用状态机 |
| `crates/channel/src/transport/mod.rs` | 3727 | 通道传输层统一连接选项与端点分发 |
| `crates/channel/src/transport/pipe.rs` | 1146 | 进程内 DuplexStream 双向管道传输 |
| `crates/channel/src/transport/quic.rs` | 6073 | 基于 quinn 的 QUIC 通道传输实现 |
| `crates/channel/src/transport/tcp.rs` | 1063 | TCP 通道连接与监听器 |
| `crates/channel/src/transport/tls.rs` | 9940 | rustls 证书加载生成与 SHA256 指纹钉扎校验 |
| `crates/channel/src/transport/unix.rs` | 1246 | Unix Domain Socket 通道连接与监听器 |
| `crates/channel/src/transport/uri.rs` | 9997 | ChannelEndpoint URI 解析、指纹编码与 WS 目标构造 |
| `crates/channel/src/transport/ws.rs` | 9568 | WebSocket 通道帧适配层 |
| `crates/channel/src/wire.rs` | 21046 | MTK1 协议常量、标志位与 Zstd 压缩线协议定义 |
| `crates/desktop/src/connections.rs` | 38214 | 桌面端本地/远程 Channel 连接注册表与端点认证状态 |
| `crates/server/src/channel_server.rs` | 60861 | 远程 Channel 监听配置、配对 URI 与会话上下文 |
| `crates/server/src/chat/live.rs` | 11233 | 会话实时订阅注册表、视图选择槽位与浏览器流推送 |
| `crates/server/src/chat_subagents.rs` | 111256 | Muteki 自管子对话线程创建、等待与协作管理 |
| `crates/server/src/control_contract.rs` | 1246 | 控制契约参数与运行时变更操作枚举定义 |
| `crates/server/src/control_native_agents.rs` | 35078 | 原生 Provider 委派子 Agent 转录只读镜像与 LRU 缓存 |
| `crates/server/src/control_operate.rs` | 73483 | `muteki-control` 子 Agent 结构化报告、跨线程与定时消息协作 |
| `crates/server/src/control_subagents.rs` | 25910 | 应用自管子线程报告义务、投递状态与取消语义 |
| `crates/server/src/native_control_receipts.rs` | 12496 | 原生控制投递回执暂存、结算与崩溃后恢复 |
| `crates/server/src/operations_api/platform_events.rs` | 20202 | 带签名聚合域事件分页查询与有界等待接口 |
| `crates/server/src/runner_remote.rs` | 7999 | 远程 Runner 节点控制平面根模块 |
| `crates/server/src/runner_remote/broker.rs` | 7257 | 远程节点有界实时命令投递与 Broker 注册表 |
| `crates/server/src/runner_remote/client.rs` | 26297 | 远程 Runner 出站认证连接、Scoped 命令与文件任务客户端 |
| `crates/server/src/runner_remote/client/credentials.rs` | 32845 | 远程 Runner 凭据 HTTPS/私有文件投影与刷新 |
| `crates/server/src/runner_remote/client/transfer.rs` | 15194 | 远程 Runner 断点续传文件传输任务状态机与对账 |
| `crates/server/src/runner_remote/client/transfer/upload.rs` | 5853 | 远程 Runner 文件分片上传执行器 |
| `crates/server/src/runner_remote/commands.rs` | 30324 | 节点侧命令鉴权、持久回执与资源快照查询处理器 |
| `crates/server/src/runner_remote/controller.rs` | 79373 | 远程 Run 适配器：控制端持元数据、节点端持执行与输出 |
| `crates/server/src/runner_remote/credentials.rs` | 21332 | 远程节点作用域凭据 Vault 元数据与私有版本文件管理 |
| `crates/server/src/runner_remote/credentials/api.rs` | 8790 | 远程节点凭据更新/查询/签发 HTTP API |
| `crates/server/src/runner_remote/files.rs` | 10533 | 远程节点文件分片暂存与配额校验路由 |
| `crates/server/src/runner_remote/files/artifacts.rs` | 11917 | 远程节点 Artifact 授权校验与上传提交路由 |
| `crates/server/src/runner_remote/identity.rs` | 15909 | 远程节点持久身份注册、租约与密钥哈希存储 |
| `crates/server/src/runner_remote/listener.rs` | 6846 | 远程 Runner 设置托管 TLS 监听端点启停管理 |
| `crates/server/src/runner_remote/tls.rs` | 6481 | 远程 Runner 私有 CA 与服务器证书签发及 SHA256 指纹钉扎 |
| `crates/server/src/runner_remote/transfers.rs` | 15996 | 可恢复作用域文件暂存清单与分块元数据管理 |
| `crates/server/src/runner_remote/transfers/secure.rs` | 7572 | 远程传输路径安全校验与受保护原子落盘安装 |
| `crates/server/src/runner_remote/transfers/snapshot.rs` | 4399 | 节点所属工作区不可变 Artifact 安全快照暂存 |
| `crates/server/src/runner_remote/transport.rs` | 13555 | 远程节点专用 TLS 监听器与并发握手限制 |
| `crates/server/src/runner_remote/workspace.rs` | 8623 | 小控制文件作用域化工作区 RPC 读写接口 |
| `crates/server/src/runs/blackboard.py` | 45627 | Worker 侧黑板 SQLite/IPC 读写客户端脚本 |
| `crates/server/src/runs/competition_api/messages.rs` | 23223 | 比赛消息命令幂等键、语义指纹与事务回执 |
| `crates/server/src/runs/control_decisions.rs` | 2952 | 人工决策答复/驳回向活体 Worker 投递或转为延续引导 |
| `crates/server/src/runs/pentest/pi_extensions/muteki_blackboard_ipc.ts` | 5966 | Pi 扩展：黑板 IPC 工具注册与异步请求封装 |
| `crates/server/src/runs/shared_pools.rs` | 15040 | 共享容器池 Run 目录隔离与工作区归属映射 |
| `crates/server/src/runs/src_api/domains/coordination.rs` | 99727 | SRC SuperAgent 主线程协调、幂等唤醒合并与决策溯源 |
| `crates/server/src/runs/src_api/domains/external_events.rs` | 8530 | 外部连接器与导入入站事件持久化接收 |
| `crates/server/src/runs/supervisor_stream.rs` | 4507 | 有界 Worker 输出帧流通道与传输故障保留槽位 |
| `docker/worker/blackboard.py` | 42423 | 容器内 Worker 黑板 SQLite/CLI 协作客户端 |
| `docker/worker/browser_coord.py` | 15769 | 多 Worker 共享无头浏览器标签页租约与截图协调脚本 |

## 06_发散反思假设与验证闭环 (32)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/runs/competition_api/advisor.rs` | 13243 | 基于外部 Agent 会话的只读比赛策略顾问 |
| `crates/server/src/runs/competition_api/advisor/executor.rs` | 13757 | 比赛策略顾问原生/扩展 Agent 执行器 |
| `crates/server/src/runs/competition_api/submission_outbox/wrong_binding.rs` | 9777 | 远程判定 wrong 后恢复原比赛 Run 继续反思求解 |
| `crates/server/src/runs/ctf/planner.rs` | 48546 | CTF Pi Decide 规划触发、工作区视图与草稿校验 |
| `crates/server/src/runs/ctf/planner_runtime.rs` | 9124 | CTF Planner 与 Challenger 反思入口及系统约束装配 |
| `crates/server/src/runs/graph_review.rs` | 54767 | 自动/人工评审提案状态机、标记归一化与 Fact 审查 |
| `crates/server/src/runs/graph_review_context.rs` | 11902 | 面向 Review 角色的共享 FGS 证据只读投影 |
| `crates/server/src/runs/pentest/pi_extensions/muteki_fgs_review.ts` | 2259 | Pi 扩展：严格只读 Review 评审角色工具集 |
| `crates/server/src/runs/pentest/pi_extensions/muteki_fgs_verifier.ts` | 1643 | Pi 扩展：PoC 复核 Verifier 角色工具集 |
| `crates/server/src/runs/pentest/pi_extensions/muteki_fgs_worker.ts` | 3081 | Pi 扩展：FGS Worker 观察暂存与步骤提交工具集 |
| `crates/server/src/runs/pentest/planner.rs` | 50686 | Pentest Reason Step 规划草稿校验与图操作生成 |
| `crates/server/src/runs/pentest/planner_runtime.rs` | 8509 | Pentest Planner 与 Challenger 反思入口 |
| `crates/server/src/runs/planner_artifacts.rs` | 6281 | 投影历史 Run ArtifactStore 字节供 Pi Decide peek 使用 |
| `crates/server/src/runs/planner_extension.ts` | 68540 | Pi Decide 规划扩展：FGS 图预览、窥探与草稿提交通道 |
| `crates/server/src/runs/planner_transport.rs` | 80662 | 在 Worker 容器内驱动 Pi Decide 规划扩展并校验图操作草稿 |
| `crates/server/src/runs/src_api/domains/coverage.rs` | 35194 | Task 级测试覆盖率声明、尝试记录与证据审计 |
| `crates/server/src/runs/src_api/domains/finding.rs` | 49629 | 版本化 SRC 漏洞声明、证据链复核与依赖快照 |
| `crates/server/src/runs/src_api/domains/finding/cvss.rs` | 12802 | CVSS 3.1 基础/时序/环境向量解析与评分 |
| `crates/server/src/runs/src_api/domains/finding/dedup.rs` | 12181 | 基于冻结报告历史强签名与路由归一化的漏洞去重 |
| `crates/server/src/runs/src_api/domains/finding/staleness.rs` | 8945 | 基于结构化版本快照的漏洞依赖陈旧度刷新判定 |
| `crates/server/src/runs/src_api/domains/graphql_grpc.rs` | 10190 | GraphQL/gRPC Schema 摄取与 BFLA 多角色越权矩阵建模 |
| `crates/server/src/runs/src_api/domains/local_parity.rs` | 3256 | 资产版本对比、活跃资产去重与报告差异比对 |
| `crates/server/src/runs/src_api/domains/research_business.rs` | 14610 | SRC 业务模型构建与派生上下文版本 |
| `crates/server/src/runs/src_api/domains/research_ingest.rs` | 4401 | 静态源码研究分析入口及 skill_material 读取 |
| `crates/server/src/runs/src_api/domains/research_ingest/javascript.rs` | 84955 | JS 词法分析、接口提取与 SourceMap 解包研究记录 |
| `crates/server/src/runs/src_api/domains/research_ingest/openapi.rs` | 26399 | OpenAPI 静态规范解析与接口声明提取 |
| `crates/server/src/runs/src_api/domains/research_ingest/openapi_compare.rs` | 26675 | OpenAPI 声明与实测 HTTP 报文 Schema 差异比对 |
| `crates/server/src/runs/src_api/domains/research_observations.rs` | 8706 | SRC 运行时观察与数据流假设记录 |
| `crates/server/src/runs/src_api/domains/research_page_action.rs` | 6600 | 页面交互动作与 Exchange 请求参数观察登记 |
| `crates/server/src/runs/src_api/domains/research_views.rs` | 6544 | 研究待办积压与按时间序历史投影视图 |
| `crates/server/src/runs/src_api/domains/research_workflow.rs` | 13965 | 研究问题、对照实验、能力链与前置条件验证工作流 |
| `crates/server/src/runs/src_api/domains/retest.rs` | 21260 | 绑定冻结报告与原 Run 的漏洞复测派发与裁定闭环 |

## 07_上下文管理记忆与旁路 (19)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/assets/pi-workspace-files.ts` | 848 | Pi 扩展：回合开始前注入工作区上传附件路径上下文 |
| `crates/server/src/chat/run_side.rs` | 107909 | CTF/Pentest Run 侧边对话：继承 Worker/Agent 上下文与图投影 |
| `crates/server/src/composer.rs` | 108103 | Composer `/`、`@`、`$` 能力发现与显式上下文引用解析 |
| `crates/server/src/control_content.rs` | 44199 | 锚点化线程索引、密钥脱敏与 `<quoted_thread_data>` 防注入围栏 |
| `crates/server/src/control_index.rs` | 189 | 上游 `EventLog` 与线程索引预算裁剪重导出 |
| `crates/server/src/control_log.rs` | 12877 | Muteki 事件流适配到控制索引与搜索摘要加载 |
| `crates/server/src/control_reader.rs` | 20978 | 有界线程内容读取、上下文窗口与锚点格式化 |
| `crates/server/src/control_search_text.rs` | 4863 | 控制搜索命中文本窗口摘要提取 |
| `crates/server/src/memory_api.rs` | 19829 | 显式同意、线程作用域的不可变记忆管理 API |
| `crates/server/src/runs/board_context.rs` | 27355 | 黑板只读上下文交付、字节预算分页与投递投影 |
| `crates/server/src/runs/control_context.rs` | 25484 | Run 控制命令携带的持久操作员上下文/引导与过期管理 |
| `crates/server/src/runs/ctf/context.rs` | 10095 | CTF 模型文本/YAML 共享图只读投影上下文渲染 |
| `crates/server/src/runs/followup.rs` | 38009 | 零容器、只读辅助追问/旁路分析持久任务 |
| `crates/server/src/runs/followup/readonly.rs` | 13064 | 旁路追问只读工具 Schema 与文件/记录分页查询 |
| `crates/server/src/runs/followup/readonly.ts` | 1281 | 旁路追问 Pi 只读扩展注册脚本 |
| `crates/server/src/runs/followup/transport.rs` | 27043 | 旁路追问模型传输桥接与角色系统提示分发 |
| `crates/server/src/runs/pentest/context.rs` | 30622 | Pentest 规划器与 Worker 共享图只读投影上下文 |
| `crates/server/src/runs/src_api/composer_refs.rs` | 7499 | 在对话绑定 SRC Task 内解析工作台显式上下文引用 |
| `crates/server/src/runs/src_api/domains/workbench_records.rs` | 73885 | SRC 工作台 TODO/历史/草稿/建议与 PROJECT_MEMORY 跨会话记忆同步 |

## 08_流量代理与证据链 (22)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/image_validation.rs` | 4621 | 光栅图像证据 MIME 解码校验与内容摘要核验 |
| `crates/server/src/network_proxy.rs` | 25673 | 全局出站网络代理配置、认证文件与连通性探测 API |
| `crates/server/src/runs/competition_api/artifacts.rs` | 15547 | 比赛附件字节核验、封印引用与 Run 本地暂存 |
| `crates/server/src/runs/competition_api/platform_http.rs` | 3059 | 平台连接短期会话密钥、条件 HTTP 缓存与传输错误语义 |
| `crates/server/src/runs/evidence.rs` | 8322 | Artifact 对象 ID 独立字节/摘要完整性核验与图片证据读取 |
| `crates/server/src/runs/src_api/domains/egress.rs` | 106642 | 审批门控、任务作用域结构化 HTTP 出站网关 |
| `crates/server/src/runs/src_api/domains/exchange_queries.rs` | 50661 | Task 级 HTTP Exchange 报文解析、过滤查询与导出 |
| `crates/server/src/runs/src_api/domains/exchange_queries/diff.rs` | 10311 | HTTP 报文行级对齐 Unified Diff 与 JSON 结构差分 |
| `crates/server/src/runs/src_api/domains/inspection.rs` | 40344 | 任务浏览器与 Worker 网关 HTTP 抓包检查与缓存读取 |
| `crates/server/src/runs/src_api/domains/oast.rs` | 31906 | 本地 OAST 带外回调分配、HMAC 令牌签发与不可变证据 |
| `crates/server/src/runs/src_api/domains/oast_receiver.rs` | 8902 | 原始 HTTP OAST 回调监听与无归一化请求字节留存 |
| `crates/server/src/runs/src_api/domains/protocol_stream.rs` | 53664 | 受政策与审批校验的实时 WebSocket/SSE 会话与帧证据捕获 |
| `crates/server/src/runs/src_api/domains/proxy_bridge.rs` | 52381 | 宿主侧小程序/桌面微信/移动端 HTTP CONNECT+MITM 代理桥与会话捕获 |
| `crates/server/src/runs/src_api/domains/proxypool.rs` | 18706 | 上游代理池轮询配置、凭据间接引用与熔断器状态 |
| `crates/server/src/runs/src_api/domains/raw_http.rs` | 16089 | 原始 HTTP/1 单次交互收发完整字节与分帧留存 |
| `crates/server/src/runs/src_api/domains/traffic_index.rs` | 28048 | 每任务 SQLite FTS5 trigram 索引与 256KiB 不可变 CAS 流量库 |
| `crates/server/src/runs/src_api/domains/worker_gateway.rs` | 14658 | SRC Worker Run 配套 Docker 出站策略网关编排与健康校验 |
| `crates/server/src/runs/worker_poc.rs` | 8768 | 双 Worker 协议共享的不可变 PoC 内容寻址存储与验证 |
| `crates/server/src/workspace_browser_proxy.rs` | 23956 | 工作区回环地址浏览器 HMAC 票据反向代理 |
| `docker/src-egress/gateway.py` | 13105 | SRC 出站网关策略校验、目标解析与代理进程监管 |
| `docker/src-egress/http_proxy.py` | 51804 | SRC 出站检查 HTTP/HTTPS 透明/显式代理核心实现 |
| `docker/src-egress/proxy_process.py` | 1136 | SRC 出站代理进程信号重载与健康文件管理 |

## 09_护栏审批隔离与安全门控 (33)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `apps/frontend/lib/controlGrants.ts` | 26248 | 前端控制权限等级、作用域与子 Agent 授权策略类型 |
| `crates/desktop/src/browser_policy.rs` | 3364 | 桌面端自开发浏览器访问源站精确白名单与受保护端口策略 |
| `crates/desktop/src/policy.rs` | 56977 | 桌面端原生桥接错误码、能力清单、参数校验与路径遏制规则 |
| `crates/server/assets/computer_confirmation.md` | 1274 | Computer Use 审批模式与用户授权作用域说明 |
| `crates/server/src/access_api.rs` | 47476 | 服务密码认证、audience 绑定会话鉴权中间件与一次性流票据 |
| `crates/server/src/account_material.rs` | 11738 | 账号凭据代际原子发布、树摘要校验与崩溃回收 |
| `crates/server/src/control.rs` | 89864 | `muteki-control` 项目级 Grant 授权与子线程访问隔离 |
| `crates/server/src/conversation_policy.rs` | 2315 | 会话引擎与安全工作台解耦的 RunBridge/Policy 访问控制契约 |
| `crates/server/src/host_import.rs` | 17023 | 宿主 CLI 登录认证文件安全拷贝导入为存储账号 |
| `crates/server/src/operations_api/platform_auth.rs` | 2081 | Agent Actor 线程路由网关鉴权校验 |
| `crates/server/src/private_files.rs` | 22944 | 基于目录描述符的 `0700/0600` 私有文件安全写入原语 |
| `crates/server/src/runs/competition_api/connection_refs.rs` | 901 | 消费不透明 SecretStore 引用的连接操作入口 |
| `crates/server/src/runs/competition_api/connection_refs/credential.rs` | 11519 | 连接凭据引用关联、吊销与清理对账 |
| `crates/server/src/runs/competition_api/manual_override.rs` | 29678 | 人工提交覆盖计划、候选索引与本地 Outbox 授权 |
| `crates/server/src/runs/control_contract.rs` | 10693 | 直连与统一 Run 控制路由共享准入契约与校验规则 |
| `crates/server/src/runs/credential_revocation.rs` | 2091 | 凭据账号删除时精确追踪并终止持有副本的 Worker |
| `crates/server/src/runs/execution_guard/cronus.rs` | 37319 | 生产护栏 Cronus 风险与授权范围自动评估器 |
| `crates/server/src/runs/execution_guard/ipc.rs` | 26547 | 执行护栏 Worker IPC 桥接、等待暂停计时与请求脱敏 |
| `crates/server/src/runs/execution_guard/mod.rs` | 23673 | 执行护栏主模块、路由与 Worker 守护线程生成 |
| `crates/server/src/runs/execution_guard/settings.rs` | 6838 | 执行护栏配置加载、合并、校验与 API 读写 |
| `crates/server/src/runs/execution_guard/store.rs` | 21550 | 执行护栏 SQLite 审批状态、拒绝指纹与暂停账本 |
| `crates/server/src/runs/pentest/pi_extensions/muteki_guard.ts` | 12467 | Pi 扩展：工作区读边界守卫与审批决策轮询拦截 |
| `crates/server/src/runs/readiness.rs` | 13764 | Run 准入前真实 CLI 请求/凭据/网络身份预检缓存 |
| `crates/server/src/runs/src_api/control_command.rs` | 22273 | SRC 策略更新、授权续期与 Grant 吊销确认副作用 |
| `crates/server/src/runs/src_api/domains/credential_store.rs` | 16374 | 任务/项目作用域连接器凭据引用与私有磁盘隔离存储 |
| `crates/server/src/runs/src_api/domains/guardrails.rs` | 13407 | SRC 结构护栏、授权摘要横幅、单次拒绝澄清与覆盖率门控 |
| `crates/server/src/runs/src_api/domains/identity.rs` | 72291 | 任务身份映射、证据验证与受管 LoginRecipe 续期 |
| `crates/server/src/runs/src_api/domains/net_guard.rs` | 4566 | 拨号时 SSRF 防护：DNS 预解析、禁私网、禁重定向与 IP 钉扎 |
| `crates/server/src/runs/src_api/execution_policy.rs` | 28487 | 预览与实时受管执行统一范围规则与排除/熔断评估器 |
| `crates/server/src/runs/src_api/execution_runtime.rs` | 27783 | 能力网关/原生钩子/透明检查共享持久执行准入与审批消费 |
| `crates/server/src/runs/src_api/native_policy.rs` | 8435 | SRC 原生 CLI 适配器覆盖率与协调者/Worker 策略指令注入 |
| `crates/server/src/runtime_guardian.rs` | 17736 | 原生引擎进程组看门狗、PID 身份校验与持久归属账本 |
| `crates/server/src/src_native_hook.rs` | 1495 | Claude fail-closed 原生命令安全钩子二进制入口 |

## 10_LLM接入池化重试与计量 (46)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/agent_runtime/access.rs` | 14409 | 四级会话访问模式到各引擎原生审批权限映射策略 |
| `crates/server/src/agent_runtime/binaries.rs` | 12937 | Agent CLI 二进制多路径探测、劣质包装过滤与可执行缓存 |
| `crates/server/src/agent_runtime/catalog.rs` | 58541 | 原生引擎与 ACP CLI 模型目录解析与变体标签归一化 |
| `crates/server/src/agent_runtime/credentials.rs` | 55377 | 会话启动边界凭据选择、配额冷却与未钉扎故障切换 |
| `crates/server/src/agent_runtime/descriptors.json` | 86347 | 多 Agent 引擎静态能力描述符 JSON |
| `crates/server/src/agent_runtime/descriptors.rs` | 17208 | Agent 引擎描述符加载与当前构建能力差异叠加 |
| `crates/server/src/agent_runtime/host_login.rs` | 13302 | 宿主各引擎 CLI 登录态只读检测与缓存 |
| `crates/server/src/agent_runtime/ledger.rs` | 5916 | 线程与原生引擎会话映射账本及恢复游标持久化 |
| `crates/server/src/agent_runtime/minimum_versions.json` | 258 | 服务端 Agent CLI 最低支持版本基线配置 |
| `crates/server/src/agent_runtime/mod.rs` | 2687 | 原生 Agent Runtime 根模块装配 |
| `crates/server/src/agent_runtime/native_drivers.rs` | 103954 | Droid RPC、Kimi 本地服务、OMP 与 Droid MCP 桥原生驱动 |
| `crates/server/src/agent_runtime/native_drivers/agy.rs` | 159333 | AGY 原生订阅流与 ACP 配置协同驱动 |
| `crates/server/src/agent_runtime/native_drivers/agy_children.rs` | 50477 | AGY 委派子对话原生状态订阅与渲染块投影 |
| `crates/server/src/agent_runtime/native_drivers/cursor_sdk.rs` | 89538 | Cursor SDK Worker 探测、RPC 客户端与进程生命周期驱动 |
| `crates/server/src/agent_runtime/native_drivers/droid_events.rs` | 13435 | Droid 事件流转换、用量统计与审批映射 |
| `crates/server/src/agent_runtime/native_drivers/kimi.rs` | 61411 | Kimi Local Server REST 命令与持久 WebSocket 事件驱动 |
| `crates/server/src/agent_runtime/native_drivers/omp_events.rs` | 13705 | OMP 控制帧与委派子 Agent 事件投影 |
| `crates/server/src/agent_runtime/native_drivers/opencode.rs` | 31227 | OpenCode 2 原生 HTTP/SSE 服务托管与日志采集驱动 |
| `crates/server/src/agent_runtime/native_drivers/opencode_session.rs` | 49781 | OpenCode 2 事件流与历史回填统一状态投影 |
| `crates/server/src/agent_runtime/pool.rs` | 46767 | 每会话线程唯一活体引擎会话池与指令投递 |
| `crates/server/src/agent_runtime/translate.rs` | 127012 | 实时引擎事件到会话文档与 `core.*` UI 事件的统一翻译器 |
| `crates/server/src/agent_runtime/version_check.rs` | 17049 | 已安装引擎 CLI 只读最新版本元数据核验 |
| `crates/server/src/agent_runtime/version_policy.rs` | 37390 | 跨模式与出战 Worker 最低 CLI 版本准入策略 |
| `crates/server/src/chat/extension_chat.rs` | 60614 | 外部扩展 Agent 聊天适配器执行计划与调用桥接 |
| `crates/server/src/chat/extension_chat/event_contract.rs` | 24929 | 扩展 AgentEvent 契约字段校验与敏感信息脱敏 |
| `crates/server/src/model_evidence.rs` | 3742 | 绑定凭据修订号的真实模型回合成功证据记录 |
| `crates/server/src/model_settings_api.rs` | 56132 | 模型连通性测试、发现与配置 HTTP API |
| `crates/server/src/model_settings_api/draft_native_catalog.rs` | 25592 | 未保存官方 Pi 连接的隔离环境模型探测 |
| `crates/server/src/model_settings_api/pi_rpc_catalog.rs` | 7737 | Pi RPC 模型清单与思考等级发现 |
| `crates/server/src/native_credentials.rs` | 36442 | 原生引擎凭据管理、健康并发探测与参考模型清单 API |
| `crates/server/src/native_operations.rs` | 7109 | Provider 原生操作（compact/session/stats）分发至活体 Actor |
| `crates/server/src/provider.rs` | 14673 | 仅服务端 HTTP LLM Provider 解析与公开目录脱敏投影 |
| `crates/server/src/quota.rs` | 59287 | 多引擎订阅用量窗口无模型回合探测与快照缓存 |
| `crates/server/src/quota/cursor_account.rs` | 24072 | Cursor DashboardService 订阅用量读取与缓存 |
| `crates/server/src/quota_resume.rs` | 18044 | 配额耗尽挂起检测与额度重置后自动恢复调度 |
| `crates/server/src/runs/pentest/report_model/endpoint.rs` | 15991 | 报告模型调用边界解析 Planner HTTP 凭据与计量包装 |
| `crates/server/src/runs/usage.rs` | 20738 | Run 调用/回合级 Token 用量观察、定价快照冻结与费用估算 |
| `crates/server/src/runs/worker_models.manual.json` | 8430 | 手工维护的各引擎支持模型基线目录 JSON |
| `crates/server/src/usage_history.rs` | 36702 | 持久化数值 Token 用量历史导入与归一化账本 |
| `docker/worker/engines.json` | 1092 | 容器镜像内预装 LLM CLI 引擎基线清单 |
| `docker/worker/minimum_versions.json` | 258 | 容器端各引擎 CLI 最低支持版本配置 JSON |
| `docker/worker/offline_acp_bridge.py` | 14669 | 离线 Worker 模式 ACP 协议模型/权限桥接脚本 |
| `docker/worker-common/pi_model_catalog.mjs` | 3568 | Worker 端 Pi 模型清单探测脚本 |
| `packages/cursor-sdk-worker/scripts/patch-sdk.mjs` | 9685 | Cursor SDK 补丁应用与校验脚本 |
| `packages/cursor-sdk-worker/src/outbound-http.mjs` | 6774 | Cursor SDK Worker 出站 HTTP/1、超时与异常保护补丁 |
| `packages/cursor-sdk-worker/src/worker.mjs` | 23305 | Cursor SDK Node Worker NDJSON RPC 桥接进程 |

## 11_原子能力工具与MCP执行端 (69)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `cmd/runtime-agent/env.go` | 2287 | runtime-agent 环境变量基础构造、覆盖合并与 Token 文件注入 |
| `cmd/runtime-agent/go.mod` | 51 | runtime-agent Go 模块定义 |
| `cmd/runtime-agent/kimi_usage.go` | 4877 | runtime-agent Kimi 会话用量检查点读取与帧封装 |
| `cmd/runtime-agent/lease.go` | 1256 | runtime-agent 执行租约初始化、过期判定与续期 |
| `cmd/runtime-agent/main.go` | 19059 | runtime-agent 宿主监督进程主入口与 Worker 调度协议 |
| `cmd/runtime-agent/memory.go` | 1183 | runtime-agent 宿主内存读取与解析 |
| `cmd/runtime-agent/oom.go` | 1370 | runtime-agent OOM 观测追踪与归因判定 |
| `cmd/runtime-agent/protocol.go` | 3323 | runtime-agent Hello/Request/WorkerSpec/Frame 协议结构 |
| `cmd/runtime-agent/reaper.go` | 746 | runtime-agent 子进程收割器接口定义 |
| `cmd/runtime-agent/reaper_linux.go` | 1523 | runtime-agent Linux 直接子进程 PID 扫描与孤儿收割 |
| `cmd/runtime-agent/reaper_other.go` | 77 | runtime-agent 非 Linux 平台空收割桩实现 |
| `cmd/runtime-agent/scope.go` | 8487 | runtime-agent 按 Run 作用域管理临时目录、转发与停止控制 |
| `cmd/runtime-agent/scope_linux.go` | 2596 | runtime-agent Linux subreaper 启用与后代进程树清理 |
| `cmd/runtime-agent/scope_other.go` | 344 | runtime-agent 非 Linux 平台 subreaper 不可用桩实现 |
| `cmd/runtime-agent/util.go` | 273 | runtime-agent 字符串转换与短随机 ID 辅助 |
| `cmd/runtime-agent/worker.go` | 17263 | runtime-agent Worker 进程启动、ANSI 剥离与输出环形缓冲核验 |
| `crates/server/assets/computer_bootstrap.js` | 5180 | Computer Use `@oai/cua` 引导注入与截图拦截封装 |
| `crates/server/src/attachment_delivery.rs` | 6244 | 普通上传文件验证并交付为原生 Agent 工作区文件 |
| `crates/server/src/browser.rs` | 83527 | 会话浏览器工具路由与多宿主（桌面预览/无头/iframe）绑定 |
| `crates/server/src/browser_headless.rs` | 70923 | 自管后台无头 Chrome 进程、CDP 管道与多上下文复用 |
| `crates/server/src/capabilities.rs` | 77312 | 平台能力启用策略、控制网关工具目录与会话绑定/授权管理 |
| `crates/server/src/capability_catalog_source.json` | 368950 | 能力网关平台控制工具源定义与 JSON Schema |
| `crates/server/src/capability_gateway.rs` | 93329 | `/api/capability` MCP 控制网关与渐进式披露 discover/call 服务 |
| `crates/server/src/chat_computer.rs` | 55983 | 线程级 macOS Computer Use / CUA MCP 生命周期与分页输出 |
| `crates/server/src/control_catalog.rs` | 27663 | `tcode_control` MCP 工具目录与 Schema 生成 |
| `crates/server/src/control_git.rs` | 10485 | 受控 Git 读写操作封装与拒绝规则 |
| `crates/server/src/control_observe.rs` | 14066 | `muteki-control` 只读 Observe 工具集：引用/Git/PR/终端检查 |
| `crates/server/src/control_pr.rs` | 35630 | Pull Request 关联、Forge 读取与监听封装 |
| `crates/server/src/control_terminal.rs` | 5462 | 基于实时 PTY 的数字终端 ID 列表/控制/读取接口 |
| `crates/server/src/control_tools.rs` | 49469 | 规范控制工具注册、调用分发、事件监听与报告工具入口 |
| `crates/server/src/extensions.rs` | 2943 | 任务扩展宿主根模块与错误类型定义 |
| `crates/server/src/extensions/api.rs` | 72685 | 任务扩展安装、预览、状态持久化与管理 API |
| `crates/server/src/extensions/capabilities.rs` | 12588 | 已启用任务扩展运行时能力注册表与调用分发 |
| `crates/server/src/extensions/manifest.rs` | 23211 | 任务扩展清单 Schema、命名规范与 SemVer 范围校验 |
| `crates/server/src/extensions/runtime.rs` | 30147 | 任务扩展隔离进程宿主与 JSON-RPC 生命周期管理 |
| `crates/server/src/extensions/source.rs` | 32371 | 任务扩展来源下载、归档解压、拷贝与 SHA256 校验 |
| `crates/server/src/files.rs` | 44450 | 会话上传文件与导出字节读写/图片上限校验 |
| `crates/server/src/git_process.rs` | 5557 | 固定 Git 工作流子进程执行器与远程凭据脱敏 |
| `crates/server/src/host_process.rs` | 4780 | 宿主子进程统一启动器、内置 Node 解析与 Shell 环境刷新 |
| `crates/server/src/operations_api/capability_tools.rs` | 5788 | 目录化能力工具向授权产品入口的类型化分发 |
| `crates/server/src/plugins/api.rs` | 14071 | `/api/chat-plugins` 托管 Agent 扩展包管理 API |
| `crates/server/src/plugins/inspect.rs` | 44384 | 扩展包清单、Skills、MCP 声明检查与引擎兼容性评估 |
| `crates/server/src/plugins/mcp_client.rs` | 45586 | 扩展包最小 MCP 客户端（stdio/Streamable HTTP/SSE） |
| `crates/server/src/plugins/mod.rs` | 49294 | 托管 Agent 扩展包不可变快照注册表根模块 |
| `crates/server/src/plugins/runtime.rs` | 28551 | 扩展包 MCP 服务实时连接池、熔断与工具目录构建 |
| `crates/server/src/plugins/sources.rs` | 15265 | 扩展包本地/归档/Git 来源获取与无符号链接归一化 |
| `crates/server/src/plugins/visualize.rs` | 19186 | 消息所属 `muteki-visualize` 可视化回复不可变快照发布 |
| `crates/server/src/plugins/worker_staging.rs` | 4280 | 按模式授权将扩展包快照暂存至 Worker 运行时 |
| `crates/server/src/runs/competition_api/extension_adapter.rs` | 23302 | 比赛平台外部扩展适配器调用与字段净化 |
| `crates/server/src/runs/container_exec.rs` | 199255 | Docker 容器 Worker 执行、RCP 接收端、镜像检查与资源限制 |
| `crates/server/src/runs/image_capabilities.rs` | 4424 | 无入口点执行读取 Worker 镜像构建期能力清单与缓存 |
| `crates/server/src/runs/pentest/pi_extensions/mod.rs` | 3594 | 按受保护 Pi 角色物化黑板/FGS/护栏扩展包 |
| `crates/server/src/runs/planner_plugins.rs` | 3406 | 规划器单次调用认证 MCP 桥接服务 |
| `crates/server/src/runs/src_api/domains/browser_runtime.rs` | 71674 | 任务级隔离浏览器容器与 Docker 出站网关编排 |
| `crates/server/src/runs/src_api/domains/connector_config.rs` | 56971 | SRC 连接器配置清单、状态与项目级授权管理 |
| `crates/server/src/runs/src_api/domains/connector_manifests.json` | 24633 | 内置云/资产连接器元数据与字段映射清单 |
| `crates/server/src/runs/src_api/domains/connector_query.rs` | 42095 | 连接器目录作用域化在线分页查询适配器 |
| `crates/server/src/runs/src_api/domains/connector_source.rs` | 10518 | 连接器源数据契约解析（HAR/Raw HTTP/Burp 等） |
| `crates/server/src/runs/src_api/domains/connectors_online.rs` | 17824 | 受范围与审批门控的公开代码仓库在线获取 |
| `crates/server/src/runs/src_api/domains/import_formats.rs` | 26630 | SRC 摄取与连接器源文件格式归一化解析器 |
| `crates/server/src/runs/src_api/domains/ingestion.rs` | 32668 | 数据摄取流水线、行级结果追踪与重试提交 |
| `crates/server/src/runs/src_api/domains/race_probe.rs` | 10650 | 一次性人工审批并发 HTTP 竞态条件探测工具（N<=20） |
| `crates/server/src/runs/src_api/domains/request_mutator.rs` | 16703 | 声明式 HMAC/MD5/SHA256 签名与沙箱化纯 JS 请求变异器 |
| `crates/server/src/runs/src_api/domains/workspace_explorer.rs` | 11487 | 任务/Run 工作区只读 SQLite 探索器与附件自动绑定 |
| `crates/server/src/runs/worker_mcp.rs` | 5247 | 黑板 MCP 工具共享托管注册表与持久外部调用准入分发 |
| `crates/server/src/src_resources.rs` | 5255 | 内置 src-egress/src-browser 构建上下文释放与激活锁 |
| `crates/server/src/terminal.rs` | 39367 | 会话交互式 PTY 终端管理、历史缓冲与 WebSocket 流 |
| `crates/server/src/tool_resources.rs` | 24517 | 工具输出中的工作区/图片/Artifact 资源引用提取与归档 |
| `docker/worker/capabilities.py` | 5053 | 容器内预装引擎二进制与版本能力探测脚本 |

## 12_报告通知与平台服务API (56)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `apps/frontend/lib/agentCollaboration.ts` | 63846 | 前端多 Agent 协作关系、角色身份与指标投影模型 |
| `apps/frontend/lib/controlClient.ts` | 979 | 前端决策控制操作 clientCommandId 生成辅助 |
| `apps/frontend/lib/conversationStreamReducer.ts` | 7666 | 前端会话实时流事件窗口化状态归约器 |
| `apps/frontend/lib/swarmProjection.ts` | 1142 | 前端 CTF/Pentest Swarm 画布模式与子目标状态投影 |
| `crates/desktop/src/backend.rs` | 18537 | 桌面端嵌入式引擎托管、本地管道与退出任务检查 |
| `crates/desktop/src/bridge.js` | 60736 | 桌面端页面桥接脚本与 ChannelEventSource 实现 |
| `crates/desktop/src/bridge.rs` | 142868 | 桌面端原生桥接 RPC、流合并通知与主线程事件循环 |
| `crates/desktop/src/shell_env.rs` | 23460 | 桌面端登录 Shell 环境变量探测、缓存与线程安全存储 |
| `crates/server/src/activity.rs` | 17271 | 会话当前回合浏览器/桌面实时活动截图 Dock 中心 |
| `crates/server/src/chat_history_api.rs` | 22435 | 聊天历史只读搜索、过程回放与上下文记录 API |
| `crates/server/src/chat_metadata.rs` | 14338 | 聊天标题/元数据异步生成任务队列与修订号校验 |
| `crates/server/src/chat_preflight_api.rs` | 11999 | 重试/编辑重发/分叉/回退只读影响预览 API |
| `crates/server/src/compat.rs` | 62435 | 兼容层健康检查、命令回执与会话偏好 API 路由 |
| `crates/server/src/control_api.rs` | 22666 | `tcode_control` 边界接口、参数解码与输出脱敏 |
| `crates/server/src/control_lifecycle_api.rs` | 7036 | 侧边栏用户驱动线程生命周期与注释查询 API |
| `crates/server/src/control_observer.rs` | 34692 | 基于宿主真实状态的 `tcode_control` 只读投影查询 |
| `crates/server/src/control_settings_api.rs` | 16380 | 共享结算规则、代码托管凭据与线程 PR 设置 API |
| `crates/server/src/conversation_view.rs` | 22822 | 当前会话与导入历史的公开视图投影与流快照压缩 |
| `crates/server/src/git_api.rs` | 33325 | 工作区手动 Git 操作 HTTP API 路由 |
| `crates/server/src/github_pr.rs` | 44489 | 工作区 GitHub Pull Request 操作 HTTP API 路由 |
| `crates/server/src/history_api.rs` | 88337 | 历史只读视图与本地工作台 UI 状态叠加 API |
| `crates/server/src/operations_api.rs` | 148409 | 运维总览、维护诊断、域模块注册与通用 Command/Query 入口 |
| `crates/server/src/operations_api/agent_dispatch.rs` | 27533 | 共享 Command/Query API 下项目/会话/Profile 分发器 |
| `crates/server/src/operations_api/outbox_view.rs` | 12744 | 平台与比赛 Outbox/Effect 日志只读运维投影 |
| `crates/server/src/operations_api/run_queries.rs` | 16449 | 共享 Command/Query API 的 Run 列表/快照/图只读查询 |
| `crates/server/src/operations_api/settings_dispatch.rs` | 6919 | Worker 设置与安全文件导入命令分发器 |
| `crates/server/src/operations_api/src_queries.rs` | 23303 | SRC Task 作用域只读 QueryAPI 路由与权限校验 |
| `crates/server/src/operations_api/workbench_dispatch.rs` | 82548 | 工作台设置/模型/Runtime/扩展/能力安全命令查询分发器 |
| `crates/server/src/runner_resources/metrics.rs` | 11741 | 物理容器资源实测采样、平滑推荐与监控快照 |
| `crates/server/src/runs/competition_api.rs` | 288945 | 比赛与平台实时运维 HTTP API 主模块 |
| `crates/server/src/runs/competition_api/connection_refs/commands.rs` | 32205 | 平台连接创建与浏览器会话管理命令 |
| `crates/server/src/runs/competition_api/gateway.rs` | 22410 | 共享 Command/Query HTTP 信封的比赛域路由网关 |
| `crates/server/src/runs/competition_api/submission_commands.rs` | 35606 | Flag 候选登记与审批命令计划及本地副作用 |
| `crates/server/src/runs/competition_api/versioned_routes.rs` | 19434 | 直连 HTTP 写操作共享命令锁与聚合版本推进路由 |
| `crates/server/src/runs/pentest/report_model.rs` | 27231 | 评估模型报告散文生成与复核流程 |
| `crates/server/src/runs/progress.rs` | 15867 | 持久化 Run 事件投影生成自动/按需进度卡片 |
| `crates/server/src/runs/reports.rs` | 96490 | Run 关联 Writeup/报告持久记录、文件夹与模板管理 |
| `crates/server/src/runs/settings.rs` | 34742 | Worker 模型目录、Profile 健康预检、探测与镜像状态 API |
| `crates/server/src/runs/src_api.rs` | 208403 | SRC Task 实时业务主模块与路由装配 |
| `crates/server/src/runs/src_api/debug_logs.rs` | 48609 | SRC 调试日志打包导出与流量/事件截断脱敏 |
| `crates/server/src/runs/src_api/domains.rs` | 315111 | SRC 研究/资产/连接器与报告子域主聚合模块 |
| `crates/server/src/runs/src_api/domains/notify_gateway.rs` | 28044 | 8 渠道告警通知网关（钉钉/飞书/企微/TG/SMTP/Slack/Discord/Webhook） |
| `crates/server/src/runs/src_api/domains/report_export.rs` | 47740 | SRC 冻结报告脱敏导出（Raw HTTP/HAR/JSONL/Artifact） |
| `crates/server/src/runs/src_api/domains/report_render.rs` | 22661 | 确定性零 AI 味中/英/双语 SRC 冻结报告渲染引擎 |
| `crates/server/src/runs/src_api/domains/report_rules.rs` | 15179 | SRC 报告文档规范、范围/证据契约与 GREEN 评审规则 |
| `crates/server/src/runs/src_api/operation_contracts.json` | 202041 | 固定源 SRC 业务操作参数 JSON Schema 契约表 |
| `crates/server/src/runs/src_api/operation_contracts.rs` | 5886 | SRC 命令与查询参数契约校验与自动载荷折叠器 |
| `crates/server/src/runs/titler.rs` | 21912 | Run 自动标题生成、解析与思考块剥离 |
| `crates/server/src/runtime_api.rs` | 112064 | Agent Runtime 实例配置、健康探测、描述符与原生模型目录 API |
| `crates/server/src/shares.rs` | 24477 | 本地会话只读分享快照创建、预览与撤销 API |
| `crates/server/src/system_api.rs` | 17604 | 服务就绪探针、桌面端排水门控与托管更新 API |
| `crates/server/src/system_api/managed_update.rs` | 53206 | 托管 Web/CLI 发行版安装与回滚运维实现 |
| `crates/server/src/web.rs` | 11774 | Web 静态资源、品牌图标/Manifest 与 UI 中间件 |
| `crates/server/src/workbench_settings.rs` | 8192 | 工作台聚合设置读写代理与请求脱敏 |
| `crates/server/src/workspace_read_api.rs` | 51085 | 注册工作区只读文件浏览、预览与全文搜索 API |
| `crates/server/src/workspaces.rs` | 102252 | 项目/工作区绑定、侧栏组织与 Git Worktree 管理 API |

## 13_Prompt与角色协议 (6)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/src/runs/ctf/prompts.rs` | 6919 | CTF Worker 角色协议与解题系统提示词 |
| `crates/server/src/runs/pentest/prompts.rs` | 7635 | Pentest Worker 角色契约与授权渗透提示词 |
| `docker/worker/AGENTS.curated.md` | 2456 | 精选 Kali Worker 容器环境说明与角色行为准则 |
| `docker/worker/grok_offline_agent.md` | 608 | Grok 离线 Worker 禁网工具角色配置协议 |
| `docker/worker/kimi_offline_agent.md` | 179 | Kimi 离线 Worker 禁网工具角色配置协议 |
| `docker/worker/omp_offline_config.yml` | 85 | OMP 离线禁网/禁浏览器配置协议 |

## 14_知识库与内置Skills资产 (13)

| 相对路径 | 大小 (B) | 职责说明 |
|---|---:|---|
| `crates/server/assets/skills/muteki-control/pi-extension.ts` | 6995 | 内置 muteki-control Skill 配套 Pi MCP 扩展注册脚本 |
| `crates/server/assets/skills/muteki-control/references/workflows.md` | 8009 | 内置 muteki-control Skill 工作流与工具参考文档 |
| `crates/server/assets/skills/muteki-control/scripts/muteki_client.py` | 2766 | 内置 muteki-control Skill Python 能力网关客户端脚本 |
| `crates/server/assets/skills/muteki-control/SKILL.md` | 8163 | 内置 muteki-control 平台操作 Skill 清单与规范 |
| `crates/server/assets/skills/muteki-secops/SKILL.md` | 3612 | 内置 muteki-secops 安全平台调度 Skill 清单 |
| `crates/server/assets/skills/muteki-src/SKILL.md` | 9572 | 内置 muteki-src SRC 赏金研究协作手册 Skill 清单 |
| `crates/server/assets/skills/muteki-workbench/SKILL.md` | 7004 | 内置 muteki-workbench 工作台全量配置控制 Skill 清单 |
| `crates/server/src/runs/knowledge.rs` | 4490 | CTF Run 成功后持久化证据支撑的解题模板知识资产 |
| `crates/server/src/runs/SKILL.md` | 10434 | 内置 `muteki-blackboard` Skill 文档资产 |
| `crates/server/src/runs/src_api/domains/knowledge_queries.rs` | 7995 | 知识库候选、钉扎证据与版本历史只读投影查询 |
| `crates/server/src/runs/src_api/domains/vuln_intel.rs` | 15023 | 确定性 SemVer 漏洞情报导入与 Run 组件版本精确匹配 |
| `docker/worker/agent-browser.SKILL.md` | 1639 | 内置容器 agent-browser Skill 文档资产 |
| `docker/worker/blackboard.SKILL.md` | 10434 | 内置容器 muteki-blackboard Skill 文档资产 |

