# ARTEX 全量代码分类索引（284 个文件）

- **源目录**：`6767-机制代码/artex/`（Commit `a9d11cb` / `v0.3.15-8-ga9d11cb`）
- **核验结果**：`284` 进 `284` 出，`0` 遗漏、`0` 重复、`0` SHA256 偏差。
- **路径规则**：`<分类目录>/artex/<原仓库相对路径>`（保留包目录结构与相对引用，可直接整包复用）。
- **说明口径**：职责说明基于 Go `type`/`func` 与 SQL `CREATE TABLE` 声明整理，未抄录具体 Prompt 文本。

| 分类 | 文件数 |
| --- | ---: |
| `01_数据库与Schema迁移` | 25 |
| `02_图设计与状态演化` | 9 |
| `03_持久化快照与归档恢复` | 14 |
| `04_引擎调度与目标生命周期` | 43 |
| `05_跨Worker协作与通信协议` | 7 |
| `06_发散反思假设与验证闭环` | 4 |
| `07_上下文管理记忆与旁路` | 60 |
| `08_流量代理与证据链` | 6 |
| `09_护栏审批隔离与安全门控` | 16 |
| `10_LLM接入池化重试与计量` | 20 |
| `11_原子能力工具与MCP执行端` | 34 |
| `12_报告通知与平台服务API` | 32 |
| `13_Prompt与角色协议` | 5 |
| `14_知识库与内置Skills资产` | 9 |

## 01_数据库与Schema迁移（25）
- `db/schema.sql`：PostgreSQL 49 表全量 Schema。
- `db/db.go`：建库、死锁重试与迁移 advisory lock。
- `db/constants.go`、`db/settings.go`、`db/config.go`：常量、KV 设置、LLM Profile/Agent/Prompt/MCP 配置表存取。
- `db/nkey.go`、`db/asset_dsl.go`、`db/assets.go`、`db/companies.go`、`db/company_scope.go`：资产规范键、资产查询 DSL、资产/公司/Scope 表。
- `db/task_assets.go`、`db/task_assets_context.go`、`db/task_categories.go`、`db/task_templates.go`、`db/task_context.go`、`db/tasks.go`：任务及关联资产/分类/模板/上下文数据层。
- `db/constraints.go`、`db/conversation.go`、`db/chat_mentions.go`、`db/commands.go`、`db/logs.go`、`db/tools.go`、`db/tool_usage.go`、`db/skill_usage.go`、`db/findings.go`：约束、会话、`@mention`、命令/LLMRecord、日志、工具/Skill 计量与漏洞主表。

## 02_图设计与状态演化（9）
- `db/exploration.go`、`db/exploration_sources.go`：探索图节点/边/锚点与跨任务只读源图继承。
- `db/digest.go`、`db/intent_admission.go`：冷摘要存储与未执行 Intent 丢弃准入。
- `db/finding_assets.go`、`db/task_scope.go`：漏洞资产树（`FindingAssetTree`）与覆盖度图（`CoverageGraphData`）。
- `agent/coldgraph.go`、`agent/compaction.go`、`agent/tools_digest.go`：冷图判定 + Union-Find 聚类、minor/major 渐进折叠与 digest 按需展开工具。

## 03_持久化快照与归档恢复（14）
- `db/task_archives.go`、`db/task_archives_restore.go`、`db/task_archive_aggregate_stats.go`、`db/finding_traffic_archive.go`：任务及证据快照归档/恢复与统计聚合。
- `server/task_archives.go`、`server/task_archive_package.go`：后台归档 Worker 与 journal 暂存/回滚/提交。
- `server/workspace.go`、`server/logsink.go`：工作区文件安全读写 API 与内存+DB 日志采集订阅。
- `norma/transcript/transcript.go`、`norma/transcript/context.go`：JSONL 会话/子 Agent 转录读写与 SessionID 上下文。
- `norma/noaadapter/state_store.go`、`norma/noaadapter/archive.go`、`norma/noaadapter/materialize.go`：NOA 状态原子存储、分档归档与历史物化重建。
- `traffic/archive.go`：按 Host 导出/导入流量归档包。

## 04_引擎调度与目标生命周期（43）
- `cmd/artex/main.go`、`config/config.go`、`norma/go.mod`：入口与优雅停机、配置/DSN 解析、SDK 模块定义。
- **`agent/goals.go`**：目标分解与设定（`GoalSpec` / `DecomposeGoals`）。
- **`agent/mainagent.go`**：主 Agent 角色封装（`MainAgent`）。
- **`agent/wrapup.go`**：强制目标收尾与超时 settlement（`WrapupDefault` / `wrapupSettlement` / `TaskTimeoutWrapupDefault`）。
- `agent/planner.go`、`agent/worker.go`、`agent/taskclock.go`、`agent/cancelcause.go`、`agent/terminalreason.go`、`agent/runinfo.go`、`agent/capture.go`、`agent/assembly.go`、`agent/finding_workflow.go`、`agent/finding_recorder.go`：Planner/Worker 角色、时钟预算钳制、取消/终止原因、活动捕获、工具装配与发现工作流。
- `server/engine.go`、`server/engine_timeout.go`、`server/scheduler.go`、`server/manager.go`、`server/goals.go`、`server/goals_api.go`、`server/task_control.go`、`server/task_metadata.go`、`server/task_categories.go`、`server/task_templates.go`、`server/task_resolution.go`、`server/assembly.go`、`server/finding_workflow.go`：运行引擎、超时 settling、四类触发调度器、并发槽位管理器、目标启动/准入与任务控制 API。
- `norma/agentcore/agentcore.go`、`norma/harness/{event.go,query.go,streaming.go,tools.go}`：底层 Session、Agent Loop、流式并发工具调度与输出截断。
- `norma/plan/plan.go`、`norma/tool/todo.go`：Plan 模式状态机（含审批回调）与会话级 `TodoStore`。
- `norma/tool/{task.go,task_unix.go,task_windows.go,tasklist.go,taskoutput.go,taskstop.go,monitor.go}`：跨平台后台异步子任务生命周期管理与监控。

## 05_跨Worker协作与通信协议（7）
- `db/triggers.go`、`server/triggers.go`：Agent 事件触发器存储与管理 API。
- `server/broadcast.go`：内存型任务事件 Pub/Sub 广播器。
- `server/intent_intervention.go`：运行中向指定 Worker 投递干预消息（带 `requestID` 去重）。
- `server/orchestration.go`：向 Agent 暴露的宿主编排工具集。
- `norma/coordinator/coordinator.go`、`norma/subagent/subagent.go`：并行协调器（`RunParallel`）与子 Agent 深度/工具过滤契约。

## 06_发散反思假设与验证闭环（4）
- `agent/retester.go`、`db/finding_retests.go`、`server/finding_retests.go`：漏洞复测角色、记录与状态机 API。
- `server/findings_groups.go`：漏洞分组、资产树与加深探索入口（`deepenFinding`）。

## 07_上下文管理记忆与旁路（60）
- `agent/{constraints.go,deferred.go,noa.go,side_questions.go,chat.go}`：约束注入、延迟工具系统段、NOA 胶水、旁路捕获挂接与独立对话代理。
- `db/side_questions.go`、`server/{side_questions.go,chat_mentions.go,chatupload.go,conversations.go,constraints_api.go}`：旁路快照与请求、`@mention` 检索展开、附件组装、会话与约束 API。
- `sidequestion/{capture.go,context.go,request.go,service.go}`：SideQuestion 快照捕获、历史折叠、预算组装与独立流式作答。
- `norma/compaction/{compaction.go,summarizer.go}`：水位线自动/微压缩器与 PTL 重试摘要器。
- `norma/memory/{memory.go,relevant.go,tools.go}`：文件级记忆、相关性打分、陈旧度标注与 `Recall`/`Record`。
- `norma/noa/`（27 文件，另 2 个 Prompt 文件归 `13`）：`archive.go`、`boundaries.go`、`compress.go`、`config.go`、`const.go`、`hideconsumed.go`、`nudge.go`、`nudge_types.go`、`nudgetext.go`、`panel.go`、`parseinput.go`、`pipeline.go`、`processturn.go`、`protected.go`、`prune.go`、`rebuild.go`、`recommend.go`、`refs.go`、`schema.go`、`state.go`、`sync.go`、`tier.go`、`tokenize.go`、`toolpairs.go`、`truncate.go`、`turnintegrity.go`、`types.go`。
- `norma/noaadapter/`（10 文件，另 3 个持久化文件归 `03`）：`compactor.go`、`deadrange.go`、`identity.go`、`inherit.go`、`noa.go`、`overflow.go`、`project.go`、`session.go`、`tags.go`、`tool_compress.go`。
- `norma/llm/{boundary.go,skillmsg.go,todomsg.go}`：压缩边界标记、Skill 调用消息截断与 Todo 提醒消息。

## 08_流量代理与证据链（6）
- `traffic/{traffic.go,evidence.go}`：HTTP/HTTPS MITM 代理（上游代理、CA、索引、暂存删除 journal）与流式证据读取。
- `evidence/store.go`：内容哈希不可变证据文件库与导出暂存。
- `db/finding_traffic.go`、`server/{finding_traffic.go,finding_traffic_export.go}`：流量证据绑定事务、预览接口与 ZIP 导出。

## 09_护栏审批隔离与安全门控（16）
- `guard/guard.go`、`intercept/{intercept.go,review_context.go,trace.go}`：Hook 护栏入口、拦截规则/人工挂起/LLM 裁判与审批调用链追踪。
- `db/{intercept.go,intercept_detail.go,intercept_execution.go,asset_intercept.go,asset_intercept_match.go,task_intercept.go}`：审批规则/待决/审计执行与资产/任务门禁规则匹配。
- `server/{intercept.go,asset_intercept.go,task_intercept.go,auth.go}`：拦截与资产/任务门禁 API、JWT 鉴权中间件。
- `norma/hook/hook.go`、`norma/permission/permission.go`：Tool 前后/Stop Hook 注册表与权限模式评估。

## 10_LLM接入池化重试与计量（20）
- `llmpool/{pool.go,health.go}`、`server/{llmpool.go,llmretry.go,task_llm.go}`：多 Profile 轮转降级池、软熔断冷却状态机、重试策略与按角色运行时切换。
- `llmrec/{llmrec.go,capture.go}`、`agent/provider.go`：原始 LLM 请求/响应 Tee 录制与配额感知 HTTP 传输。
- `db/{llm_usage.go,llmhealth.go,llmretry.go}`：用量统计、健康持久化与重试策略配置。
- `norma/llm/{accumulate.go,anthropic.go,openai.go,openai_responses.go,provider.go,ratelimit.go,retry.go,sse.go,types.go}`：三协议适配、流累计、令牌桶限流、指数退避、SSE 帧扫描与统一类型。

## 11_原子能力工具与MCP执行端（34）
- `agent/{tools.go,tools_insert.go,toolcatalog.go}`：探索图/资产/Scope 原子工具集、工具装饰与默认值注入。
- `enrich/enrich.go`、`mcphttp/client.go`、`server/{customtool.go,platform_tools.go,mcpdiscover.go,tool_usage.go,skill_usage.go,skill_zip.go,sync_scopesentry.go}`：异步资产补充、HTTP/SSE MCP 客户端、自定义工具、动态创建 Skill/MCP 的平台工具、用量计量、ZIP 校验与 ScopeSentry 同步。
- `norma/mcp/{mcp.go,stdio.go}`、`norma/skill/skill.go`：进程内/Stdio MCP 与 Skill 目录加载器。
- `norma/tool/{ask.go,bash.go,deferred.go,files.go,helpers.go,ls.go,multiedit.go,pty_other.go,pty_unix.go,registry.go,ripgrep.go,schema.go,search.go,shell_session.go,shell_tools.go,sleep.go,tool.go,webfetch.go,websearch.go}`：核心 Tool 注册表、Schema 校验、延迟解锁、Bash/PTY/文件/搜索/网页抓取与多引擎搜索。

## 12_报告通知与平台服务API（32）
- `report/{findings.go,report.go}`：Markdown/CSV 漏洞与探索图报告导出。
- `notify/`（15 文件）：`channel.go`、`dingtalk.go`、`email.go`、`event.go`、`feishu.go`、`filter.go`、`html.go`、`http.go`、`markdown.go`、`mask.go`、`notify.go`、`render.go`、`telegram.go`、`webhook.go`、`wecom.go`。
- `db/{notification.go,notification_delivery.go}`、`server/{notifier.go,notify_api.go}`：带租约的通知投递队列、实时/摘要调度与管理 API。
- `server/{server.go,server_mgmt.go,dto.go,assets.go,task_assets.go,commands.go,update.go}`：HTTP 主服务、DTO、资产/任务资产/命令查询 API 与更新接口。
- `selfupdate/{bootstrap.go,github.go,selfupdate.go,stage.go}`：校验下载、暂存替换、smoke test 与失败回滚。

## 13_Prompt与角色协议（5）
- `agent/prompt.go`、`agent/promptcatalog.go`：模板变量渲染与内置 Prompt 种子目录。
- `intercept/prompt.go`：拦截裁判 Prompt 与 verdict JSON 解析。
- `norma/noa/{prompts_rules.go,prompts_system.go}`：NOA 压缩规则与系统提示词片段。

## 14_知识库与内置Skills资产（9）
- `skills/api-recon/{SKILL.md,scripts/{build_perm_tree.py,extract_route_map.py,harvest_static.py,preload.js,runtime_harvest.js,spider_mpa.py}}`
- `skills/playwright-cli/SKILL.md`
- `skills/scopesentry/SKILL.md`
